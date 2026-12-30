# Import, portrait matching and selection · 亲友版导入、人物匹配与精选

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m9/__init__.py</code></summary>

````python
"""Shanhe Shiguang, Friends Edition. Start with an independent empty library and use local resources
only."""
VERSION = "0.14.0"
````

</details>

<details>
<summary><code>m9/assets.py</code></summary>

````python
"""Offline asset manifest for the Friends Edition. Bundle only verified general resources."""
ASSETS = {
    '.models/clip-vision.onnx': '583fd1110a514667812fee7d684952aaf82a99b959760c8d7dca7e0ab9839299',
    '.models/cloud_scene.npz': '6d14e7b603b37b34baf56e464f8236d2e76f223c8fcea0f2cd19e03a585cef4d',
    '.models/field.npz': 'e85a8a629e6b4258e25e33df6d465cbcbac48106731aca462fc065f2a7f919c5',
    '.models/folk-context.npz': 'b80c38110d487e1aeae6a5925a335d2885ec7f82d9cf43a566b7bfcdfd3b0aa5',
    '.models/folk-scenes.npz': 'd8568d50140edf31e7a8d4d446093b0e3c3be725b29f28d172deac4d1c47cf92',
    '.models/framing.npz': '5dbc066f95e99c6b1559fddad8fe9a559b6de654e05ea0b04de18ffb31223ac2',
    '.models/landscapes.npz': 'cdeb14c33cc28bd326f7ddf39646fc91a95adba44a1c55ef014485279c710b79',
    '.models/nanodet.onnx': '4b82da9944b88577175ee23a459dce2e26e6e4be573def65b1055dc2d9720186',
    '.models/outdoors.npz': '146780a66aa7e686b97206e511c21566aff2626a8a72fcf8199fbec5233de4bd',
    '.models/prompts.npz': '11f0cfe3390c79446b9ea7a85244531daa124221c2699649dbe943d840033746',
    '.models/rainbow.npz': '7b66dcab82f6b4a212fb7ee4247101595bb2dadd11577fc380a6a9e0ace1c00e',
    '.models/scenic.npz': '5c46cfdbaaa3660d029fc87c2d4839b9511d8fb7ab275f900e522af99ab57f6e',
    '.models/sface.onnx': '0ba9fbfa01b5270c96627c4ef784da859931e02f04419c829e83484087c34e79',
    '.models/spark-scenes.npz': '6a91a39eeb43f0953498dcfa35840c42b5a38de53b3d2aa0f9d5e60902d85f2b',
    '.models/terrain-scenes.npz': '11c96c478fbac797849323c826c232ce7417102e03dd6c50d997590fdb2f645e',
    '.models/theme-scenes.npz': '2db89b92fffadfa48d1213de9589f5f8553a0d6d51216d2531c2e1e8ee06b146',
    '.models/travel_check.npz': '7003d7bbe25ef15e7eb9d10baa4ab9392389e85338677b4d526623d631dd17a7',
    '.models/travel.npz': '63aa03d6938785e3a7e1aa9f8ccddb986e4ea4e4a89d82eb371fff9014cabc12',
    '.models/yunet.onnx': '8f2383e4dd3cfbb4553ea8718107fc0423210dc964f9f4280604804ed2552fa4',
    'geo/100000_full.json': '99adfeded5223848bbe37a0a12f8023e11ee12161c7800521c27db42fdeac275',
    'geo/100000_full_city.json': 'a268d74d3fba89bcc35f9febd8843a9cb77792a3690044dc8b26f21e8acf1bcd',
    '.local/m2/wikidata_landmarks.json': '14d711e3c17a2118785e223b6d65e101d9eb88eb06fa73310d489ac7d47da1a6',
    '.local/m3/elevation.png': '17be84ca5e509a39aedcd098322aa38239fff20f6b6b04d2cc479071d726999f',
    '.local/m3/geometry-v1.gz': '4dddbc6382a7d1548611f127e9f68dea5a84bf7cafaa734a1651429f0d0dfcfe',
    '.local/m3/relief.webp': 'a9ce3863cf25d3c03b3dfe9bd319f6fb8a179133a00f9bd2e59290da87d2dc65',
    '.local/m3/water-v1.json': '383eca1abe5ab36a1af1cbeda34f681d4b3603b52e7e1b942af7b04c13e1e92a',
}
````

</details>

<details>
<summary><code>m9/backend.py</code></summary>

````python
"""Import user-selected local photos together. Do not start intake tasks or folder watchers."""
from pathlib import Path
import os
import shutil
import threading
import time

from m1.backend import Backend
from m1.library import backup
from m1.reader import StopWork
from . import profile, selection
from .library import FriendLibrary

RESERVE = 256 * 1024**2


class FriendBackend(Backend):
    friend = True
    library_type = FriendLibrary

    def __init__(self, app_dir, data_dir):
        self.private = Path(data_dir).absolute().parent
        self.prefs = profile.load(self.private)
        self.saving_profile = False
        self.warn = ''
        self.estimate = 0
        self.progress = None
        super().__init__(app_dir, data_dir)

    def storage_idle(self):
        return not self.saving_profile and super().storage_idle()

    def _check_watch(self):
        return

    def _space(self, upcoming=0):
        free = shutil.disk_usage(self.home).free
        if free < RESERVE+upcoming:
            self.warn = '图库空间不足，已保留进度。请腾出空间后继续。'
            return False
        if self.estimate and free<self.estimate+RESERVE:
            self.warn = '若本批照片全部入选，磁盘空间可能不足。请在导入后核对独立原片保存结果。'
        elif free < 2*1024**3:
            self.warn = '图库所在磁盘剩余空间低于 2 GiB，请关注原片保存结果。'
        else:
            self.warn = ''
        return True

    def _status(self):
        status = super()._status()
        if not self.thread or not self.thread.is_alive():
            self._space()
        cfg = self.prefs
        status['friend'] = dict(cfg, refs=len(cfg['refs']), spaceWarning=self.warn)
        if self.progress and self.curation_running and status['job'] and status['job']['state']=='处理中':
            done,total,step,elapsed = self.progress
            status['job'].update(current=step, done=done, total=total,
                                 remaining=round(elapsed*(total-done)/done) if 0<done<total else None)
        return status

    def _begin(self, action, p):
        if self.saving_profile or not self.prefs['ready']:
            raise ValueError('请先设置本人参考照片，或选择仅精选风景照。')
        if action not in ('import','resume','retry'):
            raise ValueError('亲友版只导入主动选择的照片和文件夹。')
        if not self._space():
            raise ValueError(self.warn)
        if self.prefs['single'] or self.prefs['group']:
            try:
                profile.pictures(self.private,self.prefs)
            except (OSError,ValueError) as exc:
                raise ValueError('本人参考照不可用。请重新选择参考照或先关闭人物精选。') from exc
        self._check_paths(p.get('paths', []))
        self.curation_note=''
        return super()._begin(action,p)

    def _check_paths(self, paths):
        if not isinstance(paths,list):
            raise ValueError('请选择本地照片。')
        for raw in paths:
            if not isinstance(raw,str) or not raw or '\x00' in raw:
                raise ValueError('请选择本地照片。')
            path = Path(os.path.normpath(raw))
            if (not path.is_absolute() or path==Path(path.anchor) or path.anchor.startswith('\\\\')
                    or ':' in str(path)[2:] or path.is_relative_to(self.private)
                    or self.private.is_relative_to(path)
                    or any(part.casefold() in ('.private','.models','.local','.shanhe-backup-v1')
                           for part in path.parts)):
                raise ValueError('请选择具体的本地相册，不能选择整盘、程序资料或图库目录。')

    def _inventory(self,reader,jid,part,plan):
        ready=super()._inventory(reader,jid,part,plan)
        with self.lock:
            self.estimate=self.db.execute('SELECT coalesce(sum(size),0) FROM queue WHERE job=?',(jid,)).fetchone()[0]
        return ready

    def _one(self, reader, item, part):
        if not self._space(item['size']):
            raise StopWork()
        return super()._one(reader,item,part)

    def _finish_batch(self, jid):
        # Compare sources only after registering the entire batch. Preserve the batch and queue across
        # pauses or unexpected exits.
        # 所有来源完成登记后统一比较。暂停/意外退出保留同一批次及队列，恢复时继续。
        with self.lock,self.db:
            self.db.execute("UPDATE jobs SET state='处理中',current='旅行精选' WHERE id=?",(jid,))
        if self.stop.is_set():
            raise StopWork()
        try:
            self._select(jid)
        except (InterruptedError,StopWork) as exc:
            self.curation_note=self.warn or '已暂停精选，继续后从已登记照片接着处理。'
            raise StopWork() from exc
        except Exception as exc:
            self.curation_note='已暂停精选。请检查本地模型、原片和空间，再点击继续。'
            raise StopWork() from exc

    def _after_import(self):
        # _finish_batch already applied the Friends Edition selection rules to this queue.
        self.estimate=0

    def _select(self, jid):
        start = time.monotonic()
        def progress(done,total,step):
            self.progress = done,total,step,time.monotonic()-start
            self.curation_note = f'{step} · {done} / {total}'
        with self._review_gate, self.lock:
            self.curation_running = True
            self.curation_note = '正在准备精选'
        try:
            if not self._space():
                raise InterruptedError()
            processed,kept,missing = selection.run(self.home,self.app,self.prefs,self.stop.is_set,progress,
                                           reselect=jid is None, job=jid)
            self.curation_note = f'已核对 {processed} 张，精选 {kept} 张。'
            if missing:
                self.curation_note+=f'另有 {missing} 张原片和预览不可用，原决定不变。'
        except Exception:
            self.curation_note = '本轮精选未完成，已保留此前的结果。'
            raise
        finally:
            with self.lock:
                self.progress = None
                self.curation_running = False
                self.lib.touch()

    def _retry_all(self):
        try:
            self._select(None)
        except Exception:
            self.curation_note = '重新精选未完成，请检查可用预览、原片和本机资源。原决定保持不变。'

    def _configure(self, action, p):
        with self.lock:
            job = self._last()
            if (self.closed or not self.storage_idle() or (self.storage and self.storage.busy)
                    or job and job['state']=='已暂停'):
                raise ValueError('请在导入、精选、复核和备份完成后调整。')
            cfg = self.prefs
            if action == 'friendReselect':
                if not cfg['ready'] or set(p)!={'confirm'} or p['confirm'] is not True:
                    raise ValueError('请确认按已保存的偏好重新精选。')
                backup(self.db,self.home)
                self.stop.clear()
                self.thread=threading.Thread(target=self._retry_all,daemon=True,name='按偏好重新精选')
                self.thread.start()
                return dict(ok=True)
            self.saving_profile=True
        try:
            images = None
            if action=='friendRefs' and set(p)=={'paths'}:
                self._check_paths(p['paths'])
                from .portrait import prepare
                images=prepare(self.app,p['paths'])
                enable=not cfg['refs']
                new=dict(cfg,ready=True,refs=list(images),
                         single=enable or cfg['single'],group=enable or cfg['group'])
            elif action=='friendPrefs' and set(p)==set(profile.SWITCHES):
                if any(type(v) is not bool for v in p.values()):
                    raise ValueError('请检查偏好选项。')
                if (p['single'] or p['group']) and not cfg['refs']:
                    raise ValueError('开启人物精选前，请先提供 5～10 张本人参考照。')
                new=dict(cfg,ready=True,**p)
            else:
                raise ValueError('请检查精选设置。')
            with self.lock:
                if self.closed or self.exit_watch.is_set():
                    raise ValueError('窗口已关闭。')
                profile.save(self.private,cfg,new,images)
                self.prefs=new
                self.lib.touch()
                return dict(ok=True)
        finally:
            self.saving_profile=False

    def call(self, action, payload=None):
        if action in ('friendRefs','friendPrefs','friendReselect'):
            try:
                if not isinstance(payload,dict):
                    raise ValueError('请检查精选设置。')
                return self._configure(action,payload)
            except ValueError as exc:
                return dict(ok=False,error=str(exc))
            except Exception:
                return dict(ok=False,error='设置未完成，请检查参考照片、离线模型和磁盘空间。')
        if action in ('watch','curate','scan','relink','backup'):
            return dict(ok=False,error='亲友版不支持该操作。')
        if action=='edit' and isinstance(payload,dict) and {'label','pick'} & payload.keys():
            return dict(ok=False,error='请用单人照、合照、风景照或不收录进行复核。')
        return super().call(action,payload)
````

</details>

<details>
<summary><code>m9/library.py</code></summary>

````python
"""Keep the Friends Edition distinction between solo and group photos separate from the shared landscape
and portrait labels."""
from contextlib import closing
from pathlib import Path
import sqlite3

from m1 import curation
from m1.library import Library
from m1.reader import verify_chain

GROUP = "(hash IN (SELECT digest FROM m9_people WHERE coalesce(manual_group,auto_group)=1))"


def is_friend(db):
    return bool(db.execute("SELECT 1 FROM sqlite_master WHERE name='m9_people' AND type='table'").fetchone())


def group_keys(db):
    if not is_friend(db):
        return set()
    return {h for h, in db.execute("SELECT digest FROM m9_people WHERE coalesce(manual_group,auto_group)=1")}


def verify_database(path):
    info = verify_chain(path)
    if info.st_nlink != 1:
        raise ValueError('请检查亲友版照片库位置。')
    with closing(sqlite3.connect(path.as_uri()+'?mode=ro', uri=True)) as db:
        db.execute('PRAGMA query_only=ON')
        db.execute('PRAGMA trusted_schema=OFF')
        if (not is_friend(db) or db.execute('PRAGMA user_version').fetchone()[0] != 2
                or db.execute("SELECT 1 FROM sources WHERE kind NOT IN ('files','folder')").fetchone()):
            raise ValueError('此目录不是可用的亲友版图库。')


class FriendLibrary(Library):
    friend = True

    def __init__(self, home):
        path = Path(home).absolute()/'travel.sqlite3'
        verify_chain(path.parent.parent)
        if path.parent.exists():
            verify_chain(path.parent)
        fresh = not path.exists()
        if not fresh:
            verify_database(path)
        super().__init__(home)
        if fresh:
            try:
                with self.db as db:
                    db.execute('BEGIN IMMEDIATE')
                    if db.execute('SELECT 1 FROM photos').fetchone():
                        raise ValueError('亲友版只初始化空图库。')
                    db.execute('DROP VIEW library')
                    for stmt in curation.CREATE[:4]:
                        db.execute(stmt)
                    db.execute("""CREATE TABLE m9_people(
                        digest TEXT PRIMARY KEY REFERENCES photos(hash),
                        auto_group INTEGER NOT NULL DEFAULT 0 CHECK(auto_group IN (0,1)),
                        manual_group INTEGER CHECK(manual_group IN (0,1)))""")
                    db.execute("""CREATE TABLE m9_results(
                        pid INTEGER PRIMARY KEY REFERENCES photos(id), winner INTEGER NOT NULL,
                        mode TEXT NOT NULL)""")
                    db.execute("CREATE TABLE travel_themes(digest TEXT PRIMARY KEY,theme TEXT,detail TEXT)")
                    # Save automatic decisions only for new photos or explicit reselection. Preference
                    # changes alone leave the library intact.
                    # 与库内偏好变化解耦。只有新片、或用户主动重新精选时才写自动决定。
                    db.execute("CREATE VIEW curated_rank AS SELECT pid AS id,1 AS rank FROM m9_results WHERE winner=1")
                    db.execute(curation.CREATE[-1])
                    db.execute("INSERT INTO settings VALUES('travel_framing','v1')")
            except Exception:
                self.db.close()
                raise
        self._group_revision = None

    def save(self, sid, path, size, mtime, digest, info=None, cached=False):
        if info is not None and self.db.execute('SELECT 1 FROM photos WHERE hash=?',(digest,)).fetchone():
            # Preserve the original decision and evidence when a file moves or a preview is restored.
            info = None
        return super().save(sid, path, size, mtime, digest, info, cached)

    def _groups(self):
        if self._group_revision != self.display_revision:
            self._group_keys = group_keys(self.db)
            self._group_revision = self.display_revision
        return self._group_keys

    def photo(self, r):
        result = super().photo(r)
        if r['hash'] in self._groups():
            for key in ('label','recentKind'):
                if result[key] == '单人照':
                    result[key] = '合照'
        return result

    def groups(self):
        counts = super().groups().copy()
        if getattr(self,'_split_revision',None) != self.display_revision:
            self._groups()
            self._split = self.db.execute(f"""SELECT count(*),count(CASE WHEN selected=1 THEN 1 END)
                FROM library WHERE kind='单人照' AND m1_trashed_at(hash) IS NULL AND {GROUP}""").fetchone()
            self._split_revision = self.display_revision
        counts['group'], counts['picks_group'] = self._split
        counts['portrait'] -= counts['group']
        counts['picks_portrait'] -= counts['picks_group']
        return counts
````

</details>

<details>
<summary><code>m9/portrait.py</code></summary>

````python
"""Use metadata-free previews as references. Keep match features in memory for this run only.

亲友版专用。参考图为去除元数据的预览，比对特征只在本轮内存中。"""
from __future__ import annotations

import hashlib
import io
from pathlib import Path

import numpy as np
from PIL import Image

from m1 import ownmatch, ranking, travel_scene
from m1.framing import Evidence
from m1.reader import Reader
from m1.travel_figure import rear_candidate
from vision.detection import faces, people
from vision.model_files import RUNTIME, session, verified


_COUNT = '请选择 5～10 张不同的本人清晰单人照。'
_INVALID = '请更换为五官清晰、无遮挡、画面中只有本人的照片。'


def _load(models, name, digest):
    path = models / name
    if not verified(path, digest):
        raise ValueError('本机人物识别组件缺失或校验不符，请检查离线资源。')
    return session(path)


def _image(data):
    """Decode only EXIF-corrected M1 previews. Process external reference originals in a Reader child
    process."""
    if not isinstance(data, bytes) or not 0 < len(data) <= 2 * 1024**2:
        raise ValueError('预览不可用。')
    with Image.open(io.BytesIO(data), formats=['JPEG']) as raw:
        if max(raw.size) > 960 or raw.mode != 'RGB':
            raise ValueError('预览尺寸或颜色格式不符。')
        return raw.convert('RGB')


def _vector(image, detector, model, reference):
    points = ownmatch._landmarks(image, detector)
    if points is None:
        return None
    crop = ownmatch._aligned(image, points, reference)
    if crop is None:
        return None
    with crop:
        return ownmatch._feature(crop, model)


def _references(photos, detector, body, model):
    """Give each chosen reference equal weight. Never supplement references from candidates, inferred
    dates or similar bursts.

    明确指定的参考每张等权。禁止用候选、日期猜测或相似连拍补足参考。"""
    if not 5 <= len(photos) <= 10:
        raise ValueError(_COUNT)
    descriptors = []
    vectors = np.empty((len(photos), 128), dtype=np.float32)
    try:
        for i, data in enumerate(photos):
            try:
                with _image(data) as image:
                    desc = ranking.analyze(image, {'subjects': 1})
                    if any(ranking.similar(desc, past) for past in descriptors):
                        raise ValueError('请换掉重复或几乎相同的参考图。')
                    descriptors.append(desc)
                    if len(people(image, body)) > 1:
                        raise ValueError(_INVALID)
                    feature = _vector(image, detector, model, True)
                    if feature is None:
                        raise ValueError(_INVALID)
                    try:
                        vectors[i] = feature
                    finally:
                        feature.fill(0)
            except (OSError, ValueError, Image.DecompressionBombError) as exc:
                reason = str(exc) if isinstance(exc, ValueError) else _INVALID
                raise ValueError(f'第 {i + 1} 张参考照片无法使用。{reason}') from None
        # Require a single consistent set. Each reference must directly resemble more than half of the
        # other photos.
        # 单一参考集合才可启用。每张都须与其余照片中过半数直接相似。
        support = (vectors @ vectors.T >= .45).sum(axis=1) - 1
        if np.any(support <= (len(photos) - 1) / 2):
            raise ValueError('参考照片中的人物相似度不足，请确认都是本人，尽量选择清晰的正脸或轻微侧脸。')
        return vectors
    except BaseException:
        vectors.fill(0)
        raise


def prepare(root: Path, paths: list[str]) -> dict[str, bytes]:
    """Read only explicitly selected originals. Return sanitized copies after validating the entire set."""
    if (not isinstance(paths, list) or not 5 <= len(paths) <= 10 or
            not all(isinstance(p, str) and p and '..' not in Path(p).parts
                    and Path(p).is_absolute() for p in paths) or
            len({Path(p) for p in paths}) != len(paths)):
        raise ValueError(_COUNT)
    copies = {}
    with Reader() as reader:
        for i, path in enumerate(paths, 1):
            try:
                reader.ask('hash', (path, None, None))
                _, data, _ = reader.ask('decode', timeout=25)
            except OSError:
                raise ValueError(f'第 {i} 张无法读取，请选择可用的本机照片。') from None
            digest = hashlib.sha256(data).hexdigest()
            if digest in copies:
                raise ValueError(f'第 {i} 张与之前的参考照片重复。')
            copies[digest] = data
    models = Path(root) / '.models'
    detector = _load(models, 'yunet.onnx', RUNTIME['yunet.onnx'][1])
    body = _load(models, 'nanodet.onnx', RUNTIME['nanodet.onnx'][1])
    model = _load(models, 'sface.onnx', ownmatch.SFACE)
    _references(list(copies.values()), detector, body, model).fill(0)
    return copies


def _main(boxes, floor):
    """Use area, edge proximity and relative scale together to exclude small background passersby.

    面积、边缘位置和相对大小同时判断，排除背景小路人。"""
    if not boxes:
        return []
    return [box for box in boxes
            if box[0] >= max(floor * (1 + abs(box[1] - .5)), boxes[0][0] * .27)]


def _pair(heads, bodies):
    """A group photo needs a matching face and an independent person. Multiple tentative body boxes are
    insufficient.

    至少要有相符的人脸与独立人体，不能只靠多个疑似人体框认定合照。"""
    if not heads or len(heads) != len(bodies):
        return False
    available = list(bodies)
    for _, x, _, top, _, bottom in heads:
        candidates = [b for b in available
                      if b[2] <= x <= b[4] and b[3] - .04 <= top <= b[3] + .40 * (b[5] - b[3])
                      and bottom <= b[5]]
        if not candidates:
            return False
        available.remove(min(candidates, key=lambda item: abs(item[1] - x)))
    return True


def _environment(scores, heads, front, selfie):
    """Check travel context and counterexamples. The selfie setting admits travel selfies only, excluding
    ordinary close-ups."""
    scenery, gap, work, _ = travel_scene.signals(scores)
    if scenery < .203 or work < -.013 or gap < -.024:
        return '其他'
    if heads and (heads[0][0] >= .12 or heads[0][5] - heads[0][3] > .45):
        return '其他'
    near = heads and (heads[0][0] >= .025 or heads[0][5] - heads[0][3] >= .195)
    portrait = max(scores['posed'], scores['figure'], scores['group'] if len(heads) > 1 else 0)
    if not selfie and (front or near or scores['selfie'] > portrait + .008):
        return '其他'
    if scenery < .225 or gap < .003 or work < .009:
        return '待确认'
    if len(heads) > 1 and scores['group'] < .225:
        return '待确认'
    return ''


class Matcher:
    """Build once per import or explicit reselection. Call close at the end to clear the arrays."""

    def __init__(self, root: Path, photos: list[bytes], *, evidence=None):
        if not 5 <= len(photos) <= 10:
            raise ValueError(_COUNT)
        models = Path(root) / '.models'
        self._model = _load(models, 'sface.onnx', ownmatch.SFACE)
        self.evidence = evidence if evidence is not None else Evidence(models)
        engine = self.evidence.engine
        self._vectors = _references(photos, engine.face, engine.body, self._model)

    def close(self):
        if self._vectors is not None:
            self._vectors.fill(0)
        self._vectors = self._model = self.evidence = None

    def __enter__(self):
        return self

    def __exit__(self, *_):
        self.close()

    def _match(self, image, head):
        """Align each primary subject within its own box so a distant reference match cannot qualify a
        group portrait.

        在主角各自的框内对齐，避免把远处的本人当成合照主体。"""
        _, _, left, top, right, bottom = head
        w, h = image.size
        dx, dy = (right - left) * .45, (bottom - top) * .45
        rect = (max(0, round((left - dx) * w)), max(0, round((top - dy) * h)),
                min(w, round((right + dx) * w)), min(h, round((bottom + dy) * h)))
        with image.crop(rect) as region:
            query = _vector(region, self.evidence.engine.face, self._model, False)
        if query is None:
            return None
        try:
            # Each distinct reference casts one vote. Reference copies contain no date or location.
            if ownmatch._support(query, self._vectors, range(len(self._vectors))) is not None:
                return True
            if max(self._vectors @ query) < .28:
                return False
            return None
        finally:
            query.fill(0)

    def classify(self, preview: bytes, ai: dict, analysis: dict, prefs: dict) -> str:
        """An empty string delegates to landscape rules. Other results apply only to this photo and omit
        faces and similarity scores."""
        if self._vectors is None:
            raise RuntimeError('本次人物比对已结束。')
        if ai.get('label') in ('截图', '文档') or ai.get('scene') in ('截图', '文档'):
            return '其他'
        if ai.get('people') == 0 and ai.get('subjects') == 0:
            return ''
        if not prefs.get('single') and not prefs.get('group'):
            return '其他' if ai.get('subjects') else ''
        try:
            image = _image(preview)
        except (OSError, ValueError, Image.DecompressionBombError):
            return '待确认'
        with image:
            engine = self.evidence.engine
            bodies = people(image, engine.body, bounds=True)
            major = _main(bodies, .025)
            heads = _main(faces(image, engine.face, bounds=True), .0015 if major else .004)
            scores = travel_scene.score(self.evidence, image)
            if not major and not heads:
                if not ai.get('faces') and len(bodies) == 1 and rear_candidate(bodies[0], scores):
                    return '待确认' if prefs.get('single') else '其他'
                return '待确认' if ai.get('subjects') else ''
            vote = _environment(scores, heads, analysis.get('front_lens'), prefs.get('selfie'))
            if vote:
                return vote
            if not _pair(heads, major):
                return '待确认'
            group = len(heads) >= 2
            if not prefs.get('group' if group else 'single'):
                return '其他'
            metrics = analysis.get('metrics', {})
            if (analysis.get('score', 0) < 40 or metrics.get('sharpness', 0) < 16
                    or metrics.get('clipped', 1) > .52 or len(heads) > 12):
                return '待确认'
            decisions = [self._match(image, head) for head in heads]
            if decisions.count(True) == 1:
                return '合照' if group else '单人照'
            if None in decisions or True in decisions:
                return '待确认'
            return '其他'
````

</details>

<details>
<summary><code>m9/profile.py</code></summary>

````python
"""Store preferences and verified local reference images without feature vectors."""
import hashlib
import json
import os
from pathlib import Path
import re
import stat
import tempfile

from m1.reader import verify_chain

SWITCHES = ('single', 'group', 'selfie')
MAX_REF = 4 * 1024**2


def empty():
    return dict(version=1, ready=False, single=False, group=False, selfie=False, refs=[])


def validate(obj):
    error = '亲友版精选设置异常，请从完整备份恢复。'
    if (type(obj) is not dict or obj.keys() != empty().keys()
            or type(obj['version']) is not int or obj['version'] != 1
            or any(type(obj[k]) is not bool for k in (*SWITCHES, 'ready'))
            or type(obj['refs']) is not list):
        raise ValueError(error)
    refs = obj['refs']
    if (any(not isinstance(h, str) or not re.fullmatch('[0-9a-f]{64}', h) for h in refs)
            or len(set(refs)) != len(refs) or (refs and not 5 <= len(refs) <= 10)
            or (obj['single'] or obj['group']) and not (obj['ready'] and refs)
            or obj['selfie'] and not (obj['single'] or obj['group'])):
        raise ValueError(error)
    return obj


def _read(path, limit):
    info = verify_chain(path)
    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1 or not 0 < info.st_size <= limit:
        raise ValueError('本地参考资料不可用，请检查备份。')
    with path.open('rb') as stream:
        data = stream.read(limit + 1)
    if len(data) != info.st_size:
        raise ValueError('资料正在变化，请稍后重试。')
    return data


def load(private):
    return validate(json.loads(_read(private/'m9'/'profile.json', 8192)))


def _atomic(path, data):
    verify_chain(path.parent)
    fd, name = tempfile.mkstemp(dir=path.parent, prefix='.tmp-')
    try:
        with os.fdopen(fd, 'wb') as stream:
            stream.write(data)
            stream.flush()
            os.fsync(stream.fileno())
        os.replace(name, path)
    finally:
        Path(name).unlink(missing_ok=True)


def _photo(private, digest):
    data = _read(private/'m9'/'refs'/(digest+'.jpg'), MAX_REF)
    if hashlib.sha256(data).hexdigest() != digest:
        raise ValueError('本人参考照片校验失败，请重新选择。')
    return data


def pictures(private, cfg):
    return [_photo(private, key) for key in validate(cfg)['refs']]


def save(private, before, cfg, images=None):
    validate(cfg)
    folder = private/'m9'
    verify_chain(private)
    folder.mkdir(exist_ok=True)
    verify_chain(folder)
    if before is None:
        if (folder/'profile.json').exists():
            raise ValueError('资料目录已在使用。')
    elif load(private) != before:
        raise ValueError('精选设置已发生变化，请刷新。')
    if images is not None:
        if set(cfg['refs']) != images.keys():
            raise ValueError('请重新选择本人参考照片。')
        target = folder/'refs'
        target.mkdir(exist_ok=True)
        verify_chain(target)
        for key, data in images.items():
            if not 0 < len(data) <= MAX_REF or hashlib.sha256(data).hexdigest() != key:
                raise ValueError('参考照片校验失败。')
            _atomic(target/(key+'.jpg'), data)
    if cfg['single'] or cfg['group']:
        pictures(private, cfg)
    _atomic(folder/'profile.json', json.dumps(cfg).encode('utf8'))
    # Remove only verifiable old copies made by this module. Never follow paths back to the selected
    # originals.
    for key in set((before or empty())['refs']) - set(cfg['refs']):
        try:
            _photo(private, key)
            (folder/'refs'/(key+'.jpg')).unlink()
        except (ValueError, OSError):
            pass
````

</details>

<details>
<summary><code>m9/selection.py</code></summary>

````python
"""Apply shared scenery and near-duplicate rules, then check people against this user's current
references."""
from collections import defaultdict
from contextlib import ExitStack, closing
import io
import json

from m1 import curation, travel_select, triprule, trash
from m1.reader import verify_chain
from m1.rescreen import connect, local_previews, preview
from m1.variant import build_groups
from . import profile
from .portrait import Matcher


class Session(triprule.Run):
    def match(self, r, im, ai, *, full_check=True):
        # General scene checks ignore personal edition Camera references. Only Matcher makes the final
        # portrait decision.
        # 通用景物判据不使用个人版的 Camera 参考。最终人物判定只经 Matcher。
        return dict(match=False, reason='按本次明确指定的本人参考另行比对')


def _bytes(home, digest):
    path = home/'preview'/(digest+'.jpg')
    try:
        if verify_chain(path).st_size > 12*1024**2:
            raise ValueError('预览文件异常')
        return path.read_bytes()
    except FileNotFoundError:
        with preview(home, digest) as im:
            stream = io.BytesIO()
            im.save(stream, 'JPEG', quality=90)
            return stream.getvalue()


def _base(engine, row, cfg, matcher):
    ai = json.loads(row['ai'])
    if not any(ai.get(k) for k in ('people','subjects','bodies','faces')):
        return engine.classify(row, False), ''
    verdict = ''
    if matcher and row['label'] != '低质量':
        analysis = json.loads(row['analysis'])
        analysis['front_lens'] = json.loads(row['meta']).get('front_lens') is True
        verdict = matcher.classify(_bytes(engine.home,row['hash']), ai, analysis, cfg)
    if verdict in ('单人照','合照') and row['score'] >= 40:
        return ('单人照','人物精选 · 旅行环境与本人参考相符，'+verdict,row['score']), verdict
    if verdict == '待确认':
        return ('待确认',triprule.CHECK+'旅行人物不够清楚，请核对是否有本人及同伴',0), verdict
    # Let the existing scene rules assess landscapes with a few passersby, sculptures or exhibits.
    return ('其他','人物过滤 · 缺少足够的本人或旅行环境依据',0), verdict


def _decide(engine, cfg, matcher, progress):
    base, roles = [], {}
    for pos, r in enumerate(engine.rows):
        if engine.stopped():
            raise InterruptedError()
        (kind, reason, quality), roles[r['id']] = _base(engine, r, cfg, matcher)
        base.append((r['id'], r['hash'], r['version'], r['ai'], kind, reason, quality))
        progress(pos+1, len(engine.rows), '核对画面')
    prepared, plan = travel_select.prepare(engine, base)
    decisions = []
    for row, first, item in zip(engine.rows,base,prepared,strict=True):
        pid, key, version, ai, kind, reason, quality = item
        role = roles[pid]
        if kind == '单人照' and (role not in ('单人照','合照') or first[4]!='单人照'):
            # Rear views and similar clothing require user review. Nearby photos cannot override
            # disabled portrait selection.
            # 背影或衣着相似只能交给用户核对，关闭人物时也不能通过邻照补选。
            kind, reason, quality = ('待确认', triprule.CHECK+'请核对是否本人', 0) if (
                role != '其他' and (cfg['single'] or cfg['group'])) else ('其他','未入选人物精选',0)
        if kind == '待确认' and reason.startswith(triprule.CHECK) and not (cfg['single'] or cfg['group']):
            kind, reason = '其他','已关闭人物精选'
        decisions.append((pid, key, version, ai, kind, reason, quality, plan['moments'].get(pid)))
    return decisions, roles, plan['themes']


def _winners(engine, rows, selected, decisions):
    """Keep historical picks first. Compare edits, composition and quality only among new arrivals
    without reordering earlier selections.

    历史入选同图优先。新增照片之间才比较精修、构图、质量，不重排历史。"""
    targets = {d[0]:d[4] for d in decisions}
    records = []
    for r in rows:
        pid = r['id']
        kind = targets.get(pid, selected.get(pid))
        if kind in travel_select.PICK:
            records.append(dict(r,kind=kind,locked=pid not in targets,time=travel_select.stamp(r['taken'])))
    def load(key):
        if engine.stopped():
            raise InterruptedError()
        return preview(engine.home,key)
    if not records:
        return set()
    info = build_groups(records, load, engine.model.engine)
    groups = defaultdict(list)
    for r in records:
        pid = r['id']
        group, priority = info[pid]
        groups[group].append((r['locked'],priority,r['score'],-pid))
    return {-max(group)[-1] for group in groups.values()}


def _publish(home, snapshot, items, roles, themes, winners, cfg, stopped, hidden):
    mode = json.dumps({k:cfg[k] for k in profile.SWITCHES}, sort_keys=True)
    with closing(connect(home,write=True)) as db, db:
        db.execute('BEGIN IMMEDIATE')
        if (list(map(tuple,curation.guard(db))) != snapshot or profile.load(home.parent)!=cfg
                or trash.read(home)!=hidden):
            raise ValueError('照片或偏好已变化，未覆盖手动操作，请重试。')
        db.executemany('INSERT OR REPLACE INTO curation VALUES(?,?,?,?,?,?,?,?)',items)
        db.executemany('INSERT OR REPLACE INTO m9_results VALUES(?,?,?)',
                       ((d[0],int(d[0] in winners),mode) for d in items))
        db.executemany('''INSERT INTO m9_people(digest,auto_group) VALUES(?,?)
            ON CONFLICT(digest) DO UPDATE SET auto_group=excluded.auto_group''',
            ((d[1],int(d[4]=='单人照' and roles[d[0]]=='合照')) for d in items))
        db.executemany('DELETE FROM travel_themes WHERE digest=?', ((d[1],) for d in items))
        db.executemany('INSERT INTO travel_themes VALUES(?,?,?)', themes)
        if stopped():
            raise InterruptedError()
        return sum(d[0] in winners for d in items)


def run(home, resources, cfg, stopped, progress, *, reselect=False, job=None):
    with ExitStack() as stack:
        db = stack.enter_context(closing(connect(home)))
        db.execute('BEGIN')
        snapshot = list(map(tuple,curation.guard(db)))
        hidden = trash.read(home)
        rows = [dict(r) for r in triprule._rows(db) if r['hash'] not in hidden]
        selected = dict(db.execute('SELECT id,kind FROM library WHERE selected=1'))
        batch = {i for i, in db.execute('''SELECT pid FROM job_photos WHERE job=?
            UNION SELECT l.pid FROM queue q JOIN locations l ON q.sid=l.sid AND q.locator=l.locator
            WHERE q.job=? AND q.done=1 AND q.error='' AND l.state='可用' ''',(job,job))} if job else None
        pending = [dict(r,kind=None,reason=None,quality=None,moment=None) for r in rows
                   if (batch is None or r['id'] in batch) and (reselect or r['kind'] is None)
                   and r['manual'] is None and r['manual_pick'] is None]
        if not pending:
            return 0, 0, 0
        if not cfg['ready']:
            raise ValueError('请先设置精选偏好。')
        stack.enter_context(local_previews(home,stopped,include_imports=True))
        missing = 0
        if reselect:
            available = []
            for row in pending:
                if stopped():
                    raise InterruptedError()
                try:
                    with preview(home,row['hash']):
                        available.append(row)
                except (OSError, ValueError):
                    missing += 1
            pending = available
            if not pending:
                return 0,0,missing
        engine = Session(home,resources/'.models',None,pending,db,stack,stopped)
        matcher = None
        if cfg['single'] or cfg['group']:
            matcher = stack.enter_context(Matcher(resources,profile.pictures(home.parent,cfg),evidence=engine.model))
        items, roles, themes = _decide(engine,cfg,matcher,progress)
        progress(len(items),len(items),'比较相似画面')
        winners = _winners(engine,rows,selected,items)
    if stopped():
        raise InterruptedError()
    return len(items), _publish(home,snapshot,items,roles,themes,winners,cfg,stopped,hidden), missing
````

</details>
