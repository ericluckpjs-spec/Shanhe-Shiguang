# Vision models and topic classification · 视觉识别与题材分类

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>vision/__init__.py</code></summary>

````python
"""Offline classification checks for Shanhe Shiguang (M0). All results await human review."""

import numpy as np
from PIL import Image, ImageOps

from .detection import people, faces
from .model_files import MODELS, RUNTIME, session, verified
from .prompts import PROMPTS


def _primary_count(detections, floor):
    """Count primary subjects by area and horizontal centering. Track much smaller background passersby
    separately.

    按面积与水平方向的居中程度计数，远小于主体的背景路人另计。"""
    largest = detections[0][0] if detections else 0
    return sum(
        area >= max(min(largest * 0.18, 2 * floor), floor * (1 + abs(x - 0.5)))
        for area, x in detections
    )


def _decide(scene, similarity, margin, subjects, detections, faint, portrait):
    if faint:
        return "待确认"
    if scene in ("截图", "文档"):
        if subjects and (margin < 0.018 or similarity < 0.22):
            return "单人照" if subjects == 1 and portrait and detections <= 3 else "待确认"
        return scene if margin >= 0.008 else "待确认"
    if subjects >= 2:
        return "多人照"
    if scene == "多人照":
        return "多人照" if margin >= 0.016 and detections >= 2 else "待确认"
    if scene == "其他" and margin >= 0.016:
        return "其他"
    if subjects == 1:
        return "单人照" if scene in ("风景照", "单人照") and detections <= 4 else "待确认"
    if scene == "风景照" and margin >= 0.012 and similarity >= 0.21 and detections <= 3:
        return "风景照"
    return "待确认"


class Classifier:
    def __init__(self, model_dir=MODELS, threads=2):
        from pathlib import Path
        model_dir = Path(model_dir)
        for name, (_, digest) in RUNTIME.items():
            if not verified(model_dir / name, digest):
                raise RuntimeError(f"缺少模型或校验不符 {name}，请先运行 python -m vision.prepare")
        with np.load(model_dir / "prompts.npz", allow_pickle=False) as cache:
            self.vectors = cache["vectors"]
            prompts = [p for group in PROMPTS.values() for p in group]
            if prompts != cache["prompts"].tolist() or self.vectors.shape != (len(prompts), 512):
                raise RuntimeError("通用提示与缓存不匹配，请重新运行 python -m vision.prepare")
        self.clip = session(model_dir / "clip-vision.onnx", threads)
        self.body = session(model_dir / "nanodet.onnx", threads)
        self.face = session(model_dir / "yunet.onnx", threads)

    def _scene(self, image):
        crop = ImageOps.fit(image, (224, 224), Image.Resampling.BICUBIC)
        pixels = np.asarray(crop, dtype=np.float32) / 255
        pixels -= [0.48145466, 0.4578275, 0.40821073]
        pixels /= [0.26862954, 0.26130258, 0.27577711]
        emb = self.clip.run(None, {"pixel_values": pixels.transpose(2, 0, 1)[None]})[0][0]
        similarities = self.vectors @ (emb / np.linalg.norm(emb))
        scores = {}
        start = 0
        for label, texts in PROMPTS.items():
            end = start + len(texts)
            scores[label] = float(similarities[start:end].max())
            start = end
        top, second = sorted(scores, key=scores.get, reverse=True)[:2]
        return top, scores[top], scores[top] - scores[second]

    def predict(self, image):
        """Accept an EXIF-corrected PIL image and return JSON-serializable classification suggestions."""
        if image.mode != "RGB":
            image = image.convert("RGB")
        bodies = people(image, self.body)
        heads = faces(image, self.face)
        subjects = max(_primary_count(bodies, 0.025), _primary_count(heads, 0.004))
        detected = max(len(bodies), len(heads))
        scene, similarity, margin = self._scene(image)
        low_contrast = np.asarray(image.resize((48, 48)).convert("L")).std() < 4
        portrait = bool(bodies and heads and bodies[0][0] >= 0.18 and heads[0][0] >= 0.005)
        label = _decide(scene, similarity, margin, subjects, detected, low_contrast, portrait)
        return {
            "label": label,
            "people": detected,
            "bodies": len(bodies),
            "faces": len(heads),
            "subjects": subjects,
            "scene": scene,
            "similarity": round(similarity, 4),
            "margin": round(margin, 4),
        }
````

</details>

<details>
<summary><code>vision/detection.py</code></summary>

````python
"""Count subjects in the current photo using body and face detections. Retain no face images, features or
identities."""

import numpy as np
from PIL import Image


def letterbox(image, side):
    ratio = side / max(image.size)
    width, height = [max(1, round(i * ratio)) for i in image.size]
    dx, dy = (side - width) // 2, (side - height) // 2
    canvas = Image.new("RGB", (side, side))
    canvas.paste(image.resize((width, height), Image.Resampling.BILINEAR), (dx, dy))
    return np.asarray(canvas, dtype=np.float32), (dx, dy, width, height)


def keep_boxes(batches, geometry, threshold, *, bounds=False):
    """Remove padding, normalize detection coordinates and suppress duplicate boxes by intersection over
    union.

    剔除补边，将检测坐标转成相对比例，按 IoU 抑制重复框。"""
    if not batches:
        return []
    dx, dy, width, height = geometry
    data = np.concatenate(batches)
    boxes = data[:, :4]
    boxes -= [dx, dy, dx, dy]
    boxes /= [width, height, width, height]
    np.clip(boxes, 0, 1, out=boxes)
    areas = (boxes[:, 2] - boxes[:, 0]) * (boxes[:, 3] - boxes[:, 1])
    active = np.argsort(-data[:, 4])
    active = active[areas[active] > 0]
    chosen = []
    while active.size:
        i, others = active[0], active[1:]
        item = (float(areas[i]), float((boxes[i, 0] + boxes[i, 2]) / 2))
        # Keep relative bounds only while reviewing this image's framing. Preserve the existing count
        # interface.
        chosen.append(item + tuple(map(float, boxes[i])) if bounds else item)
        lo = np.maximum(boxes[i, :2], boxes[others, :2])
        hi = np.minimum(boxes[i, 2:], boxes[others, 2:])
        overlap = np.maximum(0, hi - lo).prod(axis=1)
        iou = overlap / (areas[i] + areas[others] - overlap)
        active = others[iou < threshold]
    return sorted(chosen, reverse=True)


def people(image, net, *, bounds=False):
    pixels, geometry = letterbox(image, 416)
    pixels -= [103.53, 116.28, 123.675]
    pixels /= [57.375, 57.12, 58.395]
    heads = net.run(None, {"input.1": pixels.transpose(2, 0, 1)[None]})
    batches = []
    for i, stride in enumerate((8, 16, 32)):
        scores = heads[i][0, :, 0]
        idx = np.flatnonzero(scores >= 0.35)
        if not idx.size:
            continue
        y, x = np.divmod(idx, 416 // stride)
        grid = np.column_stack([x, y, x, y]) * stride + (stride - 1) / 2
        logits = heads[i + 3][0, idx].reshape(-1, 4, 8)
        weights = np.exp(logits - logits.max(axis=2, keepdims=True))
        distances = (weights @ np.arange(8)) / weights.sum(axis=2)
        rects = grid + distances * stride * [-1, -1, 1, 1]
        batches.append(np.column_stack((rects, scores[idx])))
    return keep_boxes(batches, geometry, 0.42, bounds=bounds)


def faces(image, net, *, bounds=False):
    pixels, geometry = letterbox(image, 640)
    keys = [f"{kind}_{stride}" for kind in ("cls", "obj", "bbox") for stride in (8, 16, 32)]
    heads = net.run(keys, {"input": pixels[:, :, ::-1].transpose(2, 0, 1)[None]})
    batches = []
    for i, stride in enumerate((8, 16, 32)):
        scores = np.sqrt(np.clip(heads[i] * heads[i + 3], 0, 1))[0, :, 0]
        idx = np.flatnonzero(scores >= 0.82)
        if not idx.size:
            continue
        y, x = np.divmod(idx, 640 // stride)
        pred = heads[i + 6][0, idx]
        centers = (np.column_stack((x, y)) + pred[:, :2]) * stride
        radius = np.exp(pred[:, 2:]) * stride / 2
        batches.append(np.column_stack((centers - radius, centers + radius, scores[idx])))
    return keep_boxes(batches, geometry, 0.35, bounds=bounds)
````

</details>

<details>
<summary><code>vision/model_files.py</code></summary>

````python
"""Allowlisted models. Only an explicit run of prepare.py accesses the network."""

from hashlib import file_digest
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
MODELS = ROOT / ".models"
CLIP = "https://huggingface.co/Xenova/clip-vit-base-patch32/resolve/main/"
CV = "https://huggingface.co/opencv/"
RUNTIME = {
    "clip-vision.onnx": (
        CLIP + "onnx/vision_model_quantized.onnx",
        "583fd1110a514667812fee7d684952aaf82a99b959760c8d7dca7e0ab9839299",
    ),
    "nanodet.onnx": (
        CV + "object_detection_nanodet/resolve/main/object_detection_nanodet_2022nov.onnx",
        "4b82da9944b88577175ee23a459dce2e26e6e4be573def65b1055dc2d9720186",
    ),
    "yunet.onnx": (
        CV + "face_detection_yunet/resolve/main/face_detection_yunet_2023mar.onnx",
        "8f2383e4dd3cfbb4553ea8718107fc0423210dc964f9f4280604804ed2552fa4",
    ),
}
BUILD = {
    "text_model_quantized.onnx": (
        CLIP + "onnx/text_model_quantized.onnx",
        "73baab855d406190da9faa498cfedf65f15cf309f4cc7385b7b032e6d08e5c3a",
    ),
    "tokenizer.json": (
        CLIP + "tokenizer.json",
        "f7f3b7af117d467b58374797691a6438d3e6b9e9cef800dfd5dced7f697a90cd",
    ),
}


def verified(path, expected):
    if not path.is_file():
        return False
    with path.open("rb") as reader:
        return file_digest(reader, "sha256").hexdigest() == expected


def session(path, threads=2):
    import onnxruntime as ort

    options = ort.SessionOptions()
    options.log_severity_level = 3
    options.intra_op_num_threads = threads
    options.inter_op_num_threads = 1
    options.add_session_config_entry("session.intra_op.allow_spinning", "0")
    return ort.InferenceSession(str(path), options, providers=["CPUExecutionProvider"])
````

</details>

<details>
<summary><code>vision/prepare.py</code></summary>

````python
# Fetch public weights and prepare local text embeddings without accessing or sending photos.
"""联网准备公开权重与本地文本向量，绝不接触或上传照片。"""

import argparse
import json
import re
from tempfile import NamedTemporaryFile
from urllib.request import urlopen
from shutil import copyfileobj

import numpy as np

from .model_files import ROOT, MODELS, RUNTIME, BUILD, session, verified
from .prompts import PROMPTS


def ensure(path, source, digest, offline):
    if verified(path, digest):
        return
    if path.exists() or offline:
        raise RuntimeError(f"{path.name} 缺少或校验不符，请检查模型文件")
    temp = None
    try:
        with urlopen(source, timeout=60) as stream, NamedTemporaryFile(
            dir=path.parent, delete=False
        ) as target:
            temp = path.parent / target.name
            copyfileobj(stream, target, length=1024 * 1024)
        if not verified(temp, digest):
            raise ValueError(f"{path.name} 校验失败")
        temp.rename(path)
    finally:
        if temp is not None:
            temp.unlink(missing_ok=True)


def encode(text, vocab, ranks):
    """Merge tokens using CLIP's BPE table for the English prompts in this module only."""
    if not re.fullmatch("[a-z ]+", text):
        raise ValueError("此编码器只接受小写英文词组")
    ids = [vocab["<|startoftext|>"]]
    for word in text.split():
        tokens = list(word)
        tokens[-1] += "</w>"
        while len(tokens) > 1:
            pairs = list(zip(tokens, tokens[1:]))
            best = min(pairs, key=lambda p: ranks.get(p, float("inf")))
            if best not in ranks:
                break
            merged = []
            i = 0
            while i < len(tokens):
                if i < len(pairs) and pairs[i] == best:
                    merged.append("".join(best))
                    i += 2
                else:
                    merged.append(tokens[i])
                    i += 1
            tokens = merged
        ids.extend(vocab[token] for token in tokens)
    ids.append(vocab["<|endoftext|>"])
    return np.array([ids], dtype=np.int64)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--offline", action="store_true", help="仅读取已下载的权重")
    args = parser.parse_args()
    build = ROOT / ".ai-temp"
    for target, files in [(MODELS, RUNTIME), (build, BUILD)]:
        target.mkdir(exist_ok=True)
        for name, (url, digest) in files.items():
            ensure(target / name, url, digest, args.offline)
    tokenizer = json.loads((build / "tokenizer.json").read_text("utf-8"))["model"]
    ranks = {tuple(pair.split()): i for i, pair in enumerate(tokenizer["merges"])}
    model = session(build / "text_model_quantized.onnx")
    prompts = [p for group in PROMPTS.values() for p in group]
    vectors = []
    for prompt in prompts:
        tokens = encode(prompt, tokenizer["vocab"], ranks)
        vec = model.run(["text_embeds"], {"input_ids": tokens})[0][0]
        vectors.append(vec / np.linalg.norm(vec))
    np.savez(MODELS / "prompts.npz", prompts=prompts, vectors=vectors)
    print(f"已验证三个推理模型并生成 {len(prompts)} 个通用文本向量。")


if __name__ == "__main__":
    main()
````

</details>

<details>
<summary><code>vision/prompts.py</code></summary>

````python
"""Fixed general English concepts independent of personal photos and capture locations."""

PROMPTS = {
    "风景照": [
        "a beautiful landscape photograph of mountains and clouds",
        "a photograph of a snowy mountain range and glaciers",
        "a scenic view of a lake river or waterfall",
        "a photograph of a vast grassland valley or desert",
        "a scenic photograph of the beach and ocean",
        "a beautiful landscape photo of trees and forests",
        "a panoramic landscape photograph at sunset or sunrise",
        "a stunning photo of the night sky",
        "a beautiful photograph of a city skyline at night",
        "a scenic photograph of a bridge or a historic building",
        "a scenic photo of a temple monastery or palace",
        "a travel photograph of a street in an ancient town",
        "a scenic view of a tourist attraction with tiny distant people",
    ],
    "单人照": [
        "a portrait photo of one person",
        "a selfie of one person",
        "a photo of a single traveler posing in front of a scenic landscape",
        "a single person standing in front of a building",
        "a profile portrait of a person wearing sunglasses",
        "a photograph of one person seen from behind looking at the view",
    ],
    "多人照": [
        "a photo of two people posing together",
        "a group photo of several people posing for the camera",
        "a group selfie of friends",
        "a photo of a crowd of people",
        "a photograph of a meeting or party",
    ],
    "截图": [
        "a screenshot of a smartphone app",
        "a screenshot of a chat conversation",
        "a screenshot of a website on a computer screen",
        "a screenshot of a payment or shopping app",
    ],
    "文档": [
        "a photo of a page of a printed document",
        "a photo of an identity card or receipt",
        "a photo of a spreadsheet or a form",
        "a photo of a qr code",
        "a page of chinese text",
    ],
    "其他": [
        "a close up photograph of food or drinks",
        "a photograph of a meal on a dining table",
        "a close up photo of an everyday object",
        "a photo of an indoor room and furniture",
        "a photo of a computer or electronics",
        "a photograph of a product for sale",
        "a close up photo of a car or the inside of a car",
        "a photograph of a pet or an animal",
        "a cartoon meme or advertisement",
        "a blurry or accidental photo",
    ],
}
````

</details>

<details>
<summary><code>tools/landscapes.py</code></summary>

````python
"""Classify selections offline by digest. Read only project models, selected records, saved previews and
the private M4 cache."""
from __future__ import annotations

from collections import Counter
from contextlib import closing, contextmanager
from hashlib import file_digest, sha256
import io
import json
import os
from pathlib import Path
import sqlite3
import stat
from statistics import median
import sys
import tempfile

from m1.reader import verify_chain
from m3 import rainbow, terrain_signals, theme_signals, spark_signals, folk_signals, folk_context, theme_guard
from m3.landscapes import (CACHE, LANDSCAPES, MAX_CACHE, MAX_PREVIEW, PORTRAIT, RAINBOW,
                           RAINBOW_RULE, REVISION, WEIGHTS, model_stamp, preview_stamp,
                           rainbow_data, read_cache, valid_digest)


PROMPTS_PER_GROUP = 12
# For competing interpretations of a water body or open space, keep the strongest evidence.
ALTERNATIVES = ({'海洋海岸','湖泊河流'}, {'沙漠戈壁','草原森林','花海田园'})


def root():
    if getattr(sys, 'frozen', False):
        dist = Path(sys.executable).absolute().parent.parent
        if dist.name.lower() != 'dist':
            raise ValueError('请保留完整的程序目录')
        return dist.parent
    return Path(__file__).absolute().parents[1]


def selected(base):
    """Read committed selections and close the read-only connection before inference."""
    db_path = base / 'm1' / 'travel.sqlite3'
    for suffix in ('', '-wal', '-shm', '-journal'):
        try:
            info = verify_chain(Path(str(db_path)+suffix))
            if not stat.S_ISREG(info.st_mode):
                raise ValueError('索引文件无效')
        except FileNotFoundError:
            if not suffix:
                return {}
    with closing(sqlite3.connect(db_path.as_uri()+'?mode=ro', uri=True, timeout=3)) as db:
        db.execute('PRAGMA query_only=ON')
        db.execute('PRAGMA trusted_schema=OFF')
        rows = db.execute("""SELECT hash,kind FROM library
                             WHERE selected=1 AND kind IN ('风景照','单人照')""")
        return {digest:kind for digest,kind in rows if valid_digest(digest)}


def choose(scores, background=0.):
    """Compare similarity against both the no-scene prompt and this image's baseline. Apply stricter
    thresholds per additional label.

    相似度只作筛选参考。需胜过无景提示和本图的一般相似度，其他标签逐个收紧。"""
    ordered = sorted(scores, key=scores.get, reverse=True)
    best = scores[ordered[0]]
    baseline = median(scores.values())
    if best < max(.187, background+.003, baseline+.010):
        return []
    chosen = [ordered[0]]
    for name in ordered[1:]:
        if any(name in group and group.intersection(chosen) for group in ALTERNATIVES):
            continue
        if len(chosen) == 1:
            limit = max(.203, background+.011, baseline+.017,
                        best - (.010 if name == '日出日落' else .007))
        else:
            limit = max(.216, background+.017, baseline+.023, best-.004)
        if scores[name] >= limit:
            chosen.append(name)
        if len(chosen) == 3:
            break
    return chosen


class Classifier:
    def __init__(self, folder):
        import numpy as np
        import onnxruntime as ort

        if not model_stamp(folder):
            raise ValueError('本机模型未就绪')
        for name, expected in WEIGHTS.items():
            with (folder / name).open('rb') as f:
                if file_digest(f, 'sha256').hexdigest() != expected:
                    raise ValueError('本机模型校验不通过')
        with np.load(folder / 'landscapes.npz', allow_pickle=False) as data:
            a = data['vectors']
            if (a.shape != ((len(LANDSCAPES)+1)*PROMPTS_PER_GROUP,512)
                    or not np.isfinite(a).all()
                    or not np.allclose(np.linalg.norm(a,axis=1), 1., atol=.001)):
                raise ValueError('题材向量无效')
            self.vectors = a
        options = ort.SessionOptions()
        options.log_severity_level = 3
        options.intra_op_num_threads = 2
        options.inter_op_num_threads = 1
        options.add_session_config_entry('session.intra_op.allow_spinning', '0')
        self.model = ort.InferenceSession(str(folder/'clip-vision.onnx'), options,
                                          providers=['CPUExecutionProvider'])

    def embed(self, image):
        from PIL import Image
        import numpy as np
        # Keep the full orientation-corrected preview so portrait backgrounds can contribute to the
        # same multilabel checks.
        array = np.asarray(image.resize((224,224), Image.Resampling.BICUBIC), dtype=np.float32)/255
        array -= [.48145466,.4578275,.40821073]
        array /= [.26862954,.26130258,.27577711]
        vector = self.model.run(None, {'pixel_values':array.transpose(2,0,1)[None]})[0][0]
        norm = np.linalg.norm(vector)
        if not np.isfinite(norm) or norm < 1e-6:
            raise ValueError('画面向量无效')
        return vector/norm

    def predict(self, image, *, encoded=None):
        import numpy as np
        if encoded is None:
            encoded = self.embed(image)
        sim = np.einsum('ij,j->i', self.vectors, encoded)
        top = np.sort(sim.reshape(-1,PROMPTS_PER_GROUP), axis=1)[:,-3:]
        # Use equal prompt counts per group and consider the best match alongside other evidence. The
        # last group supplies exclusions only.
        # 每组同样多的提示，同时考虑最佳匹配和同组其他证据。最后一组仅用于排除。
        scores = (.58*top[:,-1]+.42*top.mean(axis=1)).tolist()
        return choose(dict(zip(LANDSCAPES,scores[:-1])), scores[-1])


def decode(data):
    from PIL import Image
    try:
        with Image.open(io.BytesIO(data), formats=['JPEG']) as image:
            if max(image.size) <= 960:
                return image.convert('RGB')
    except (OSError, ValueError, Image.DecompressionBombError):
        pass
    return None


def save(path, stamp, items):
    data = dict(rule=REVISION, models=stamp, items={h:item[:3] for h,item in items.items()})
    checks = {h:item[3] for h,item in items.items() if len(item)==4}
    if checks:
        data.update(rainbowRule=RAINBOW_RULE, rainbow=checks)
    _save_json(path, data)


def _save_json(path, data):
    payload = json.dumps(data,
                         ensure_ascii=False, separators=(',', ':')).encode('utf8')
    if len(payload) > MAX_CACHE:
        raise ValueError('题材缓存容量不足')
    verify_chain(path.parent)
    try:
        info = verify_chain(path)
        if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1:
            raise ValueError('题材缓存路径异常')
    except FileNotFoundError:
        pass
    with tempfile.NamedTemporaryFile(dir=path.parent, prefix='landscapes-', delete=False) as f:
        tmp = Path(f.name)
        try:
            f.write(payload)
            f.flush()
            os.fsync(f.fileno())
            f.close()
            tmp.replace(path)
        finally:
            f.close()
            tmp.unlink(missing_ok=True)


@contextmanager
def single_writer(folder):
    """Reserve the write lock for the standalone classifier. The OS releases it on abnormal exit."""
    verify_chain(folder.parent)
    folder.mkdir(exist_ok=True)
    verify_chain(folder)
    path = folder/'landscapes.lock'
    try:
        info = verify_chain(path)
        if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1:
            raise ValueError('题材锁文件异常')
    except FileNotFoundError:
        pass
    with path.open('a+b') as lock:
        lock.seek(0)
        if os.name == 'nt':
            import msvcrt
            msvcrt.locking(lock.fileno(), msvcrt.LK_NBLCK, 1)
        else:
            import fcntl
            fcntl.flock(lock.fileno(), fcntl.LOCK_EX | fcntl.LOCK_NB)
        yield


def report(*args):
    if sys.stdout is not None:
        print(*args, flush=True)


def _supplement(module, matrix, engine, encoded, image):
    values = module.scores(matrix,encoded,image)
    if module is spark_signals:
        return spark_signals.refine(values,matrix,engine,image)
    if module is terrain_signals and terrain_signals.needs_crop(values):
        # Check the foreground once more for ambiguous classes or dominant distant peaks. Keep crops
        # in memory.
        with terrain_signals.crop(image) as foreground:
            values = values + terrain_signals.scores(matrix,engine.embed(foreground),foreground)
    return values


def classify(base, stamps, picks, models):
    previews, target = base/'m1'/'preview', base/'m4'/CACHE
    previous, items = read_cache(base)
    if previous != stamps:
        items = {}
    engine, counts, result = None, Counter(), Counter()
    words = rainbow.vectors(rainbow_data(models))
    supplements = []
    for module, label in ((theme_signals,'题材补查'),(terrain_signals,'地貌补查'),
                          (spark_signals,'火花补查'),(folk_signals,'民俗补查'),
                          (folk_context,'取景补查')):
        matrix = module.vectors(module.data(models))
        if matrix is not None:
            cache = module.read(base/'m4'/module.CACHE, stamps)
            supplements.append((module,matrix,cache,label))
    dirty = set()

    def checkpoint():
        # Rechecking one new topic need not rewrite complete landscape, rainbow or other signal
        # indexes.
        batch = {d:items[d] for d in picks if d in items}
        if CACHE in dirty:
            save(target, stamps, batch)
        for module, _, cache, _ in supplements:
            if module.CACHE in dirty:
                _save_json(base/'m4'/module.CACHE, dict(rule=module.RULE, models=stamps,
                           items={h:cache[h] for h in batch if h in cache}))
        dirty.clear()

    changes = 0
    fixed = theme_guard.active(base/'m4')
    for digest,kind in picks.items():
        if kind == '单人照':
            result[PORTRAIT] += 1
        if digest in fixed:
            counts['已定版'] += 1
            continue
        stamp = preview_stamp(previews, digest)
        if not stamp:
            counts['缺少预览'] += 1
            continue
        try:
            with (previews/(digest+'.jpg')).open('rb') as f:
                raw = f.read(MAX_PREVIEW+1)
            if len(raw) > MAX_PREVIEW or preview_stamp(previews,digest) != stamp:
                continue
        except OSError:
            counts['暂不可读'] += 1
            continue
        token = sha256(raw).hexdigest()
        cached = items.get(digest)
        reuse = bool(cached and cached[:2] == [stamp,token])
        scan = words is not None and (not reuse or len(cached)==3)
        missing = [item for item in supplements
                   if digest not in item[2] or item[2][digest][0] != token]
        if reuse:
            counts['已复用'] += 1
        if not reuse or scan or missing:
            labels = cached[2] if reuse else []
            found = False
            image = decode(raw)
            if image is None:
                counts['无效预览'] += 1
            else:
                with image:
                    quality = rainbow.arc_quality(image) if scan else 0
                    # Share inference across extra checks. Compute each new image embedding only once.
                    if not reuse or quality or missing:
                        if engine is None:
                            engine = Classifier(models)
                        encoded = engine.embed(image) if quality or missing else None
                        for module,matrix,cache,label in missing:
                            cache[digest] = [token, _supplement(module,matrix,engine,encoded,image)]
                            dirty.add(module.CACHE)
                            counts[label] += 1
                        if not reuse:
                            labels = engine.predict(image,encoded=encoded)
                        if quality:
                            counts['彩虹候选'] += 1
                            found = rainbow.matches(quality,encoded,words)
            if not reuse or scan:
                items[digest] = [stamp,token,labels] + ([found] if scan else [])
                dirty.add(CACHE)
                counts['彩虹补查' if reuse else '已处理'] += 1
            changes += 1
            if changes % 32 == 0:
                checkpoint()
                report('本次已处理', changes)
        item = items[digest]
        labels = item[2]
        if len(item)==4 and item[3]:
            labels = [RAINBOW,*labels]
        result.update(labels)
        if not labels:
            counts['无明确景观'] += 1
    if dirty:
        checkpoint()
    return dict(counts), dict(result)


def run(project):
    base, models = project/'.private', project/'.models'
    picks = selected(base)
    if not picks:
        return {}, {}
    try:
        verify_chain(base/'m1'/'preview')
    except FileNotFoundError:
        return {'缺少预览':len(picks)}, {}
    stamp = model_stamp(models)
    if not stamp:
        raise ValueError('缺少离线模型')
    with single_writer(base/'m4'):
        return classify(base, stamp, picks, models)


def smoke(project):
    """Use only project models and in-memory synthetic images. Never open a photo library or
    classification cache."""
    from PIL import Image, ImageDraw
    with Image.new('RGB',(448,256),'#94d4f4') as image:
        draw = ImageDraw.Draw(image)
        draw.ellipse((300,40,362,102),fill='#ffdfa0')
        draw.polygon([(0,230),(140,72),(218,165),(280,124),(448,220),(448,256),(0,256)],fill='#305970')
        engine = Classifier(project/'.models')
        labels = engine.predict(image)
        for module in (theme_signals,terrain_signals,spark_signals,folk_signals,folk_context):
            matrix = module.vectors(module.data(project/'.models'))
            if matrix is not None:
                _supplement(module,matrix,engine,engine.embed(image),image)
        if any(label not in LANDSCAPES for label in labels):
            raise ValueError('合成分类结果异常')
        words = rainbow.vectors(rainbow_data(project/'.models'))
        if words is not None:
            # Test the frozen image processing and vector scoring dependencies with an additional
            # generated scene.
            for i,color in enumerate(('#ef684e','#ffaf55','#ffed83','#57cf88','#579be8','#7368db')):
                d = i*4
                draw.arc((30+d,20+d,418-d,410-d),180,360,fill=color,width=4)
            quality = rainbow.arc_quality(image)
            if not quality or not rainbow.matches(quality,engine.embed(image),words):
                raise ValueError('彩虹识别合成测试异常')
    report('本机离线题材模型合成测试通过')


def main():
    try:
        if sys.argv[1:] == ['--smoke']:
            smoke(root())
        elif not sys.argv[1:]:
            counts, totals = run(root())
            report('离线分类结束', counts, totals)
        else:
            return 2
    except Exception:
        # Suppress low-level exceptions that might contain local paths, digests or locations.
        report('离线分类暂不可用，请检查模型、依赖、缓存和其他分类进程。')
        return 1
    return 0


if __name__ == '__main__':
    raise SystemExit(main())
````

</details>

<details>
<summary><code>tools/prepare_scenic.py</code></summary>

````python
"""Run python -B -m tools.prepare_scenic on the development machine to generate general text embeddings
offline."""
import json
from tempfile import NamedTemporaryFile

import numpy as np

from m1.scenic import WORDS
from vision.model_files import ROOT, MODELS, BUILD, verified, session
from vision.prepare import encode


def generate(words, filename):
    build = ROOT / ".ai-temp"
    for name, (_, digest) in BUILD.items():
        if not verified(build / name, digest):
            raise RuntimeError("缺少已校验的离线文本模型或词表")
    vocab = json.loads((build / "tokenizer.json").read_text("utf8"))["model"]
    ranks = {tuple(p.split()): i for i, p in enumerate(vocab["merges"])}
    text = session(build / "text_model_quantized.onnx")
    vectors = []
    for prompt in words:
        tokens = encode(prompt, vocab["vocab"], ranks)
        embedding = text.run(["text_embeds"], {"input_ids": tokens})[0][0]
        vectors.append(embedding / np.linalg.norm(embedding))
    arr = np.asarray(vectors, dtype=np.float32)
    if arr.shape != (len(words), 512) or not np.isfinite(arr).all():
        raise ValueError("文本向量格式异常")
    MODELS.mkdir(exist_ok=True)
    with NamedTemporaryFile(dir=MODELS, suffix=".npz", delete=False) as f:
        np.savez(f, words=words, vectors=arr)
    (MODELS / f.name).replace(MODELS / filename)
    print(f"已离线生成 {len(words)} 条通用分类提示。")


def main():
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('--framing',action='store_true')
    parser.add_argument('--travel',action='store_true')
    args=parser.parse_args()
    if args.travel:
        from m1.travel_scene import WORDS as travel_words
        generate(travel_words,'travel.npz')
    elif args.framing:
        from m1.framing import WORDS as framing_words
        generate(framing_words, 'framing.npz')
    else:
        generate(WORDS, 'scenic.npz')


if __name__ == "__main__":
    main()
````

</details>
