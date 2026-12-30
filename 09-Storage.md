# Originals, backups and migration · 原片管理、备份与迁移

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m7/__init__.py</code></summary>

````python

````

</details>

<details>
<summary><code>m7/archives.py</code></summary>

````python
"""Accept native picker locations only. Authorize backup and activation separately from storing
originals."""
from contextlib import closing
from datetime import date
import os
from pathlib import Path
import re
import sqlite3
from uuid import uuid4

from m1.reader import verify_chain
from . import backup, switch


def _folder_id(folder):
    stat = verify_chain(backup._directory(backup._root(folder)))
    if not stat.st_ino:
        raise ValueError("无法识别该备份盘，请改选本地目录。")
    return f"{stat.st_dev}-{stat.st_ino}"


def _destination(private, chosen):
    if not chosen:
        raise ValueError("请先选择本地目录。")
    path = backup._root(chosen)
    identity = _folder_id(path)
    backup._separate(private, path)
    # Exclude legacy libraries, pending activation folders and application assets inside the
    # repository.
    if path.is_relative_to(private.parent) and path != private.parent:
        first = path.relative_to(private.parent).parts[0].lower()
        if first.startswith(".") or first in ("dist", "geo"):
            raise ValueError("请使用程序和数据目录以外的独立文件夹。")
    file = private / "m1" / "travel.sqlite3"
    backup._file(file)
    with closing(sqlite3.connect(file.as_uri() + "?mode=ro", uri=True)) as db:
        db.execute("PRAGMA query_only=ON")
        db.execute("PRAGMA trusted_schema=OFF")
        for raw, in db.execute("SELECT root FROM sources WHERE kind!='files'"):
            source = Path(raw)
            if source.is_absolute() and path.is_relative_to(source):
                raise ValueError("请选择照片来源以外的位置，以免重复导入。")
    return path, identity


def _different(left, right):
    if left.is_relative_to(right) or right.is_relative_to(left):
        raise ValueError("请将迁移或恢复副本保存在备份目录以外。")


class Archives:
    def _repo(self):
        cfg = self._config()
        if not cfg["repo"]:
            raise ValueError("请先选择一个备份目录。")
        repo, identity = _destination(self.private, cfg["repo"])
        if cfg.get("folder_id") != identity:
            raise ValueError("目录或磁盘已更换，请重新选择备份位置。")
        return repo

    def _history(self):
        if self.busy or not self._config()["repo"]:
            return
        try:
            self.snapshots = backup.list_snapshots(self._repo(), private=self.private)
            self.repo_notice = ""
        except (OSError, ValueError, sqlite3.Error):
            self.snapshots = []
            self.repo_notice = "备份目录不可用或已更换，请重新连接或选择目录。"

    def _select(self, chosen):
        repo, identity = _destination(self.private, chosen)
        snapshots = backup.list_snapshots(repo, private=self.private)
        self._update(repo=str(repo), folder_id=identity, auto=False, last="")
        self.snapshots = snapshots
        self.repo_notice = self.notice = ""
        self.job = dict(mode="", state="idle", done=0, total=0, message="备份目录已就绪。")

    def _archive_request(self, p, chosen):
        op = p["op"]
        if (op == "configure" and set(p) == {"op", "key", "value", "confirm"}
                and p["key"] == "auto" and type(p["value"]) is bool):
            if p["value"]:
                backup.list_snapshots(self._repo(), private=self.private)
            self._update(auto=p["value"])
            self.retry = 0
            return
        mode = p.get("mode")
        need_id = mode in ("check", "restore", "activate")
        keys = {"op", "mode", "confirm"} | ({"id"} if need_id else set())
        if (op != "start" or set(p) != keys or not (need_id or mode in ("migration", "full", "incremental"))
                or need_id and (not isinstance(p["id"], str) or not re.fullmatch("[0-9a-f]{32}", p["id"]))):
            raise ValueError("无效的备份请求。")
        options = {}
        if mode != "migration":
            self._repo()
        if need_id:
            options["snapshot_id"] = p["id"]
        if mode in ("restore", "migration"):
            folder, identity = _destination(self.private, chosen)
            if next(folder.iterdir(), None) is not None:
                raise ValueError("请选择一个全新的空文件夹。")
            if self.cfg["repo"]:
                _different(Path(self.cfg["repo"]), folder)
            options.update(folder=folder, identity=identity)
        self._start(mode, **options)

    def _backup_due(self):
        cfg = self._config()
        if cfg["auto"] and cfg["last"] != date.today().isoformat():
            self._start("incremental", automatic=True)

    def _archive(self, mode, options):
        folder = options.get("folder")
        if folder and (_folder_id(folder) != options["identity"] or next(folder.iterdir(), None) is not None):
            raise ValueError("目标目录已变化，请重新选择。")
        kwargs = dict(progress=self._progress, cancelled=self._cancelled)
        repo = folder if mode == "migration" else self._repo()
        sid = options.get("snapshot_id")
        if mode == "check":
            meta = backup.verify(repo, sid, **kwargs)
            text = f"已校验 {meta['count']} 份文件。"
        elif mode == "restore":
            staged = folder / (".private-restore-" + uuid4().hex)
            meta = backup.restore(repo, sid, staged, private=self.private, **kwargs)
            switch.pause_watches(staged)
            dest = folder / ".private"
            if _folder_id(folder) != options["identity"] or os.path.lexists(dest):
                raise ValueError("恢复目标已变化，已保留校验过的副本。")
            backup._publish_directory(staged, dest)
            text = f"已恢复到 {dest}。当前图库未变，恢复副本已暂停来源监看。"
        elif mode == "activate":
            meta = switch.prepare(self.private, repo, sid, **kwargs)
            text = "已核验切换副本。请退出软件并重新打开主程序，届时再次确认是否启用。"
        else:
            meta = backup.create(self.private, repo, full=mode != "incremental", **kwargs)
            if mode == "migration":
                text = f"迁移副本已生成。请完整保留 {folder}，在新电脑上选择该目录恢复。"
            else:
                with self.lock:
                    self._update(last=meta["at"][:10])
                    self.snapshots = backup.list_snapshots(repo, private=self.private)
                    self.repo_notice = ""
                kind = "完整" if meta["full"] else "增量"
                text = f"{kind}备份已完成，新增 {meta['written']} 份，复用 {meta['reused']} 份。"
        text += f"含 {meta['stored']} 张受管原片。"
        if meta.get("personalReferences"):
            text += "包含本人参考照片，请妥善保管。"
        if "references" in meta:
            if meta["references"]:
                text += f"包含 {meta['references']} 张私人参考照片，请妥善保管。"
            else:
                text += "未包含本人参考照片，恢复后需重新设置才能开启人物精选。"
        if meta["missing"]:
            text += f"有 {meta['missing']} 张已收录照片的原片未包含在内。"
        return text
````

</details>

<details>
<summary><code>m7/backup.py</code></summary>

````python
"""Each full backup starts a set. Incremental backups reuse its objects, and each manifest supports
independent restore.

离线备份与迁移。一个完整备份建立一组，增量复用同组对象，每份清单都可独立还原。"""
from contextlib import ExitStack, closing, nullcontext
from datetime import datetime
from hashlib import sha256
import json
import os
from pathlib import Path
import re
from secrets import token_hex
import shutil
import sqlite3
import stat
import time
from tempfile import TemporaryDirectory

from m1 import trash
from m1.reader import EXT, MAX_BYTES, verify_chain


# Back up required indexes, settings, protected themes and previews. Never recursively collect the
# private directory.
_M1 = "m1/travel.sqlite3"
_M2 = "m2/journeys.sqlite3"
_PERSONAL_REFERENCES = "m1/camera-references.zip"
_PROFILE = "m9/profile.json"
_REFERENCE = re.compile(r"m9/refs/([0-9a-f]{64})\.jpg")
_EDITION = "亲友版与个人版不能混用备份，请另选对应版本的目录。"
_DATABASES = {_M1, _M2, *("m1/" + key + ".sqlite3" for key in (
    "secondlook", "travel_views", "scenes", "subject_scores", "cloud_scene"))}
_BOOKS = {f"{folder}/{key}.json" for folder, keys in {
    "m1": "trash recent-history rotations portrait-order selection-preferences",
    "m3": "covers",
    "m4": ("albums stories themes times time_corrections theme_lights theme_reviewed theme_guard theme_baseline "
           "theme_baseline_v2 landscapes theme_signals terrain_signals spark_signals folk_signals folk_context"),
    "m6": "collection cover_choices",
}.items() for key in keys.split()}
_CACHES = ("m1/thumbs", "m1/preview")
_HASH = re.compile("[0-9a-f]{64}")
_ID = re.compile("[0-9a-f]{32}")
_POINT = re.compile(r"([0-9a-f]{32})-([0-9a-f]{64})\.json")
_VAULT = re.compile(r"m7/originals/([0-9a-f]{2})/([0-9a-f]{64})(\.[a-z0-9]+)")
_MARKER = ".shanhe-backup-v1"
_MAGIC = b"ShanheShiguang/Backup/1\n"
_MAX_FILES = 500_000
_MAX_INDEX = 128 * 1024**2
_MAX_SIZE = 8 * 1024**4
_BAD = "备份清单或文件校验失败，请检查备份或改用其他版本。"
_CHANGED = "备份期间资料已变化，本次未发布。请等待导入、编辑或分类完成后重试。"
_UNSAFE = "请使用本机独立目录，避开链接、云占位符和不受支持的文件。"
_FIELDS = {"at", "full", "count", "bytes", "selected", "saved", "stored", "missing", "watches"}


def _root(path):
    p = Path(path)
    if (not p.is_absolute() or p == Path(p.anchor) or p.anchor.startswith("\\\\")
            or any(k in (".", "..") or k.endswith((".", " ")) or ":" in k
                   for k in p.parts[1:])):
        raise ValueError(_UNSAFE)
    if os.name == "nt":
        import ctypes
        # Allow local drives and selected removable backup disks. Reject mapped network drives and
        # device paths.
        if ctypes.windll.kernel32.GetDriveTypeW(p.anchor) not in (2, 3):
            raise ValueError(_UNSAFE)
    return p


def _directory(path, *, create=False):
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        if not create:
            raise
        verify_chain(path.parent)
        path.mkdir()
        info = verify_chain(path)
    if not stat.S_ISDIR(info.st_mode):
        raise ValueError(_UNSAFE)
    return path


def _separate(a, b):
    p, q = a.resolve(), b.resolve()
    if p.is_relative_to(q) or q.is_relative_to(p):
        raise ValueError("备份、图库与恢复目录不能重叠。")


def _file(path):
    info = verify_chain(path)
    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1:
        raise ValueError(_UNSAFE)
    return info


def _stamp(path):
    s = _file(path)
    return s.st_dev, s.st_ino, s.st_size, s.st_mtime_ns


def _friends(private):
    try:
        _directory(private / "m9")
    except FileNotFoundError:
        return False
    try:
        _file(private / _PROFILE)
    except FileNotFoundError as exc:
        raise ValueError("缺少亲友版的精选设置，请检查后再备份或恢复。") from exc
    return True


def _require_edition(private, meta):
    if private is not None and _friends(private) != ("references" in meta):
        raise ValueError(_EDITION)


def _size_limit(key):
    if key == _PERSONAL_REFERENCES:
        return 512 * 1024**2
    if key == _PROFILE:
        return 8192
    if _REFERENCE.fullmatch(key):
        return 2 * 1024**2
    if key in _DATABASES:
        return 64 * 1024**3
    if key in _BOOKS:
        return 256 * 1024**2
    if re.fullmatch(r"m1/(thumbs|preview)/[0-9a-f]{64}\.jpg", key):
        return MAX_BYTES
    original = _VAULT.fullmatch(key)
    if original and original[1] == original[2][:2] and original[3] in EXT:
        return MAX_BYTES
    raise ValueError(_BAD)


def _check(cancelled):
    if cancelled and cancelled():
        raise InterruptedError("已停止，本次不会发布新的备份或恢复目录。")


def _tick(progress, done, total):
    if progress:
        progress(dict(done=done, total=total))


def _space(path, required):
    if shutil.disk_usage(path).free < required + 16 * 1024**2:
        raise ValueError("目标磁盘空间不足，请释放空间或选择其他位置。")


def _bounded(path, limit):
    if not 0 < _file(path).st_size <= limit:
        raise ValueError(_BAD)
    with path.open("rb") as f:
        data = f.read(limit + 1)
    if len(data) > limit:
        raise ValueError(_BAD)
    return data


def _publish(file, raw):
    with file.open("xb") as stream:
        stream.write(raw)
        stream.flush()
        os.fsync(stream.fileno())


def _publish_directory(source, target):
    # Windows may briefly retain a handle. Retry only if the directory identity is unchanged and the
    # target is absent.
    origin = verify_chain(source)
    parent = verify_chain(target.parent)
    for wait in (0, .08, .2, .45, .9):
        if wait:
            time.sleep(wait)
        if (os.path.lexists(target) or not os.path.samestat(parent, verify_chain(target.parent))
                or not os.path.samestat(origin, verify_chain(source))):
            raise ValueError(_CHANGED)
        try:
            source.rename(target)
            return
        except PermissionError:
            if os.name != "nt" or wait == .9:
                raise


def _check_length(path):
    if os.name == "nt" and len(str(path).encode("utf-16-le")) >= 520:
        raise ValueError("文件夹路径过长，建议改用靠近盘符的较短目录。")


def _repository(repo, *, create=False):
    path = _root(repo)
    if create:
        _check_length(path / ("set-" + "0"*16) / "points" / ("0"*32 + "-" + "0"*64 + ".json"))
    _directory(path, create=create)
    flag = path / _MARKER
    if create and next(path.iterdir(), None) is None:
        _publish(flag, _MAGIC)
    try:
        if _bounded(flag, 64) != _MAGIC:
            raise ValueError(_BAD)
    except FileNotFoundError as exc:
        raise ValueError("请选择空的专用目录或已有的山河拾光备份目录。") from exc
    return path


def _transfer(path, size, cancelled, dest=None):
    """Stream and hash the transferred bytes. Never overwrite an existing destination."""
    before = _stamp(path)
    if before[2] != size:
        raise ValueError(_BAD)
    digest = sha256()
    left = size
    with path.open("rb") as src, (dest.open("xb") if dest else nullcontext()) as out:
        while left:
            _check(cancelled)
            block = src.read(min(left, 1024**2))
            if not block:
                raise ValueError(_BAD)
            digest.update(block)
            if out:
                out.write(block)
            left -= len(block)
        if src.read(1):
            raise ValueError(_BAD)
        if out:
            out.flush()
            os.fsync(out.fileno())
    if _stamp(path) != before:
        raise ValueError(_CHANGED)
    return digest.hexdigest()


def _read_db(path, *, snapshot=False):
    _file(path)
    if not snapshot:
        for ext in ("-wal", "-shm", "-journal"):
            try:
                _file(Path(str(path) + ext))
            except FileNotFoundError:
                pass
    uri = path.as_uri() + "?mode=ro" + ("&immutable=1" if snapshot else "")
    db = sqlite3.connect(uri, uri=True, timeout=3, isolation_level=None)
    try:
        db.execute("PRAGMA query_only=ON")
        db.execute("PRAGMA trusted_schema=OFF")
        return db
    except BaseException:
        db.close()
        raise


def _validate_database(path, name, cancelled, *, friends=None):
    """Validate completed SQLite snapshots only. Never run SQL supplied by a backup."""
    with closing(_read_db(path, snapshot=True)) as db:
        if cancelled:
            db.set_progress_handler(lambda: int(bool(cancelled())), 50000)
        try:
            version = db.execute("PRAGMA user_version").fetchone()[0]
            tables = {k for k, in db.execute("SELECT name FROM sqlite_master WHERE type='table'")}
            if name == _M1 and friends is not None:
                if friends != ("m9_people" in tables):
                    raise ValueError(_EDITION)
                if friends and (version != 2 or "m9_results" not in tables or db.execute(
                        "SELECT 1 FROM sources WHERE kind NOT IN ('files','folder') LIMIT 1").fetchone()):
                    raise ValueError("该备份中的照片索引与亲友版不兼容。")
            if name == _M1 and (version not in (1, 2) or
                                not {"photos", "locations", "settings", "sources", "edits"} <= tables):
                raise ValueError(_BAD)
            if name == _M2 and (version != 1 or not {"images", "trips", "members", "history", "changes"} <= tables):
                raise ValueError(_BAD)
            for kind, key, sql in db.execute("SELECT type,name,sql FROM sqlite_master"):
                if (kind == "trigger" and (name != _M1 or key not in {"curation_manual", "travel_frozen_manual"})
                        or kind == "view" and (name != _M1 or key not in {"library", "curated", "curated_rank"})
                        or sql and "CREATE VIRTUAL TABLE" in sql.upper()):
                    raise ValueError(_BAD)
            if db.execute("PRAGMA quick_check(1)").fetchone() != ("ok",):
                raise ValueError(_BAD)
            if db.execute("PRAGMA foreign_key_check").fetchone() is not None:
                raise ValueError(_BAD)
            if name == _M1:
                selected = {k for k, in db.execute(
                    "SELECT hash FROM library WHERE selected=1 AND kind IN ('风景照','单人照')")}
                if any(not isinstance(k, str) or not _HASH.fullmatch(k) for k in selected):
                    raise ValueError(_BAD)
                watches = bool(db.execute("SELECT 1 FROM settings WHERE k GLOB 'watch_*' AND v='1'").fetchone())
                return selected, watches
        except sqlite3.Error as exc:
            _check(cancelled)
            raise ValueError(_BAD) from exc


def _profile(path):
    from m9.profile import validate
    try:
        obj = json.loads(_bounded(path, _size_limit(_PROFILE)), object_pairs_hook=trash._unique)
        return validate(obj)
    except (TypeError, ValueError, RecursionError) as exc:
        raise ValueError("亲友版精选设置校验失败，请检查备份或本机资料。") from exc


def _reference_names(profile):
    return {f"m9/refs/{digest}.jpg" for digest in profile["refs"]}


def _check_reference(path, digest, key):
    from io import BytesIO
    from PIL import Image

    raw = _bounded(path, _size_limit(key))
    try:
        with Image.open(BytesIO(raw), formats=["JPEG"]) as image:
            if (max(image.size) > 960 or image.mode != "RGB"
                    or any(k in image.info for k in ("exif", "xmp", "icc_profile", "comment"))
                    or _REFERENCE.fullmatch(key)[1] != digest or sha256(raw).hexdigest() != digest):
                raise ValueError
            image.load()
    except (OSError, SyntaxError, ValueError, Image.DecompressionBombError) as exc:
        raise ValueError("本人参考照片校验失败，请核对相应备份或重新设置本人识别。") from exc


def _check_personal_references(path):
    from m1.reference_store import validate

    try:
        count = validate(path)
        if type(count) is not int or count <= 0:
            raise ValueError
    except (ValueError, OSError) as exc:
        raise ValueError("个人版本人参考照片校验失败，请检查参考副本或改用其他备份。") from exc


def _inventory(private, cancelled, *, references=False):
    from .vault import iter_originals

    rows = {}
    # Each personal edition snapshot stores camera references like previews. Allow only the fixed
    # relative path.
    for name in sorted(_DATABASES | _BOOKS | {_PERSONAL_REFERENCES}):
        try:
            rows[name] = _stamp(private / name)
        except FileNotFoundError:
            continue
    if _M1 not in rows:
        raise ValueError("找不到本机照片索引，未保存备份。")
    if _friends(private):
        if _PERSONAL_REFERENCES in rows:
            raise ValueError(_EDITION)
        rows[_PROFILE] = _stamp(private / _PROFILE)
        if references:
            # Process only the reference photos selected in current settings. Do not enumerate older
            # references or private files.
            for key in _reference_names(_profile(private / _PROFILE)):
                try:
                    rows[key] = _stamp(private / key)
                except FileNotFoundError as exc:
                    raise ValueError("本人参考照片缺失，请重新设置后再做完整备份。") from exc
    for prefix in _CACHES:
        folder = private / prefix
        try:
            _directory(folder)
        except FileNotFoundError:
            continue
        for file in folder.iterdir():
            _check(cancelled)
            if re.fullmatch(r"[0-9a-f]{64}\.jpg", file.name):
                rows[prefix + "/" + file.name] = _stamp(file)
    for path, digest in iter_originals(private):
        _check(cancelled)
        name = path.relative_to(private).as_posix()
        match = _VAULT.fullmatch(name)
        if not match or digest != match[2]:
            raise ValueError(_UNSAFE)
        rows[name] = _stamp(path)
    if len(rows) > _MAX_FILES:
        raise ValueError("文件数量超过单次备份上限。")
    for name, stamp in rows.items():
        if not 0 < stamp[2] <= _size_limit(name):
            raise ValueError(_BAD)
    return rows


def _version(db):
    return db.execute("PRAGMA data_version").fetchone()[0]


def _freeze(stack, private, rows, work, cancelled):
    """Snapshot each live database separately. Abort publication if any commit occurs during the read
    window.

    每库单独取得在线快照。任何提交介入这段读取窗口，放弃本次发布。"""
    states = {}
    for name in sorted(rows.keys() & _DATABASES):
        db = stack.enter_context(closing(_read_db(private / name)))
        states[name] = db, _version(db)
    _space(work, sum(rows[k][2] for k in states))
    selected = watches = None
    for name, (db, _) in states.items():
        _check(cancelled)
        target = work / Path(name).name
        db.execute("BEGIN")
        try:
            db.execute("SELECT count(*) FROM sqlite_master").fetchone()
            with closing(sqlite3.connect(target)) as out:
                db.backup(out, pages=256, progress=lambda *_: _check(cancelled))
        finally:
            db.rollback()
        result = _validate_database(target, name, cancelled, friends=_PROFILE in rows)
        if result:
            selected, watches = result
    return states, selected, watches


def _describe(entries, selected, watches, full):
    originals = {digest for key, digest, _ in entries if key.startswith("m7/")}
    return dict(count=len(entries), bytes=sum(r[2] for r in entries), selected=len(selected),
                saved=len(selected & originals), stored=len(originals), missing=len(selected - originals),
                watches=watches, full=full)


def _validate_manifest(data, sid):
    if (not isinstance(data, dict) or set(data) != _FIELDS | {"entries", "id", "version"}
            or type(data.get("version")) is not int or data["version"] not in (1, 2) or data.get("id") != sid
            or type(data["full"]) is not bool or type(data["watches"]) is not bool
            or any(type(data[k]) is not int or data[k] < 0 for k in _FIELDS - {"at", "full", "watches"})
            or not isinstance(data["at"], str) or not isinstance(data["entries"], list)
            or len(data["entries"]) > _MAX_FILES or data["count"] != len(data["entries"])
            or data["selected"] != data["saved"] + data["missing"] or data["saved"] > data["stored"]):
        raise ValueError(_BAD)
    if datetime.fromisoformat(data["at"]).isoformat(timespec="microseconds") != data["at"]:
        raise ValueError(_BAD)
    files, originals = set(), set()
    total = 0
    for row in data["entries"]:
        if not isinstance(row, list) or len(row) != 3:
            raise ValueError(_BAD)
        key, digest, size = row
        if (not isinstance(key, str) or not isinstance(digest, str) or not _HASH.fullmatch(digest)
                or key in files or type(size) is not int or not 0 < size <= _size_limit(key)):
            raise ValueError(_BAD)
        if key.startswith("m7/"):
            if digest in originals or _VAULT.fullmatch(key)[2] != digest:
                raise ValueError(_BAD)
            originals.add(digest)
        if key.startswith("m9/refs/") and _REFERENCE.fullmatch(key)[1] != digest:
            raise ValueError(_BAD)
        files.add(key)
        total += size
    if (total != data["bytes"] or total > _MAX_SIZE or _M1 not in files
            or len(originals) != data["stored"]):
        raise ValueError(_BAD)
    meta = {k: data[k] for k in _FIELDS | {"id"}}
    references = sum(key.startswith("m9/refs/") for key in files)
    if ((_PROFILE in files) != (data["version"] == 2)
            or references and (_PROFILE not in files or not data["full"] or not 5 <= references <= 10)):
        raise ValueError(_BAD)
    if _PROFILE in files:
        if _PERSONAL_REFERENCES in files:
            raise ValueError(_EDITION)
        meta["references"] = references
    elif _PERSONAL_REFERENCES in files:
        # Derive this from the manifest for compatibility. Keep it separate from the Friends Edition
        # references flag.
        meta["personalReferences"] = True
    return meta, data["entries"]


def _load(file):
    mark = _POINT.fullmatch(file.name)
    if not mark or file.parent.parent.name != "set-" + mark[1][:16]:
        raise ValueError(_BAD)
    raw = _bounded(file, _MAX_INDEX)
    if sha256(raw).hexdigest() != mark[2]:
        raise ValueError(_BAD)
    try:
        return _validate_manifest(json.loads(raw), mark[1])
    except (TypeError, ValueError, OverflowError, RecursionError) as exc:
        raise ValueError(_BAD) from exc


def _lookup(repo, sid):
    if not isinstance(sid, str) or not _ID.fullmatch(sid):
        raise ValueError(_BAD)
    group = _directory(repo / ("set-" + sid[:16]))
    points = _directory(group / "points")
    matches = list(points.glob(sid + "-*.json"))
    if len(matches) != 1:
        raise ValueError(_BAD)
    meta, entries = _load(matches[0])
    return group, meta, entries


def list_snapshots(repo, *, private=None):
    """Ignore uncommitted work directories. A corrupt manifest must not hide other restore points."""
    root = _root(repo)
    try:
        _directory(root)
    except FileNotFoundError:
        return []
    if next(root.iterdir(), None) is None:
        return []
    _repository(root)
    snapshots = []
    friends = _friends(private) if private is not None else None
    for group in root.glob("set-*"):
        if not re.fullmatch("set-[a-f0-9]{16}", group.name):
            continue
        try:
            points = list(_directory(group / "points").glob("*.json"))
        except (OSError, ValueError):
            continue
        seen = set()
        for point in points:
            try:
                meta, _ = _load(point)
            except (OSError, ValueError):
                continue
            if meta["id"] in seen:
                raise ValueError(_BAD)
            if friends is not None and friends != ("references" in meta):
                raise ValueError(_EDITION)
            seen.add(meta["id"])
            snapshots.append(meta)
    return sorted(snapshots, key=lambda x: x["at"], reverse=True)


def _object(group, digest):
    return group / "objects" / digest[:2] / digest


def _save(group, work, path, size, incoming, cancelled):
    digest = _transfer(path, size, cancelled)
    if digest in incoming:
        return digest
    obj = _object(group, digest)
    try:
        _file(obj)
    except FileNotFoundError:
        _space(work, size)
        temp = work / digest
        if (_transfer(path, size, cancelled, temp) != digest
                or _transfer(temp, size, cancelled) != digest):
            raise ValueError(_CHANGED)
        incoming[digest] = temp
        return digest
    if _transfer(obj, size, cancelled) != digest:
        raise ValueError("历史备份中的文件已损坏。请另建完整备份，原有历史保持不变。")
    return digest


def create(private, repo, *, full=False, progress=None, cancelled=None):
    """Store the initial backup independently. Later backups can reuse it. Include portrait references
    only for explicit full backups.

    首次备份独立保存，后续可复用。亲友版仅明确指定 full 时添加本人参考照。"""
    _check(cancelled)
    private = _directory(_root(private))
    repo = _root(repo)
    _directory(repo.parent)
    _separate(private, repo)
    if type(full) is not bool:
        raise ValueError(_BAD)
    rows = _inventory(private, cancelled, references=full)
    _repository(repo, create=True)
    snapshots = list_snapshots(repo, private=private)
    # A first incremental backup creates its own object set. That does not authorize copying private
    # portrait references.
    new_group = full or not snapshots
    if _PROFILE not in rows:
        full = new_group
    gid = token_hex(8) if new_group else snapshots[0]["id"][:16]
    sid = gid + token_hex(8)
    final = repo / ("set-" + gid)
    with TemporaryDirectory(dir=repo, prefix=".stage-") as stage, ExitStack() as stack:
        work = Path(stage)
        group = work / "set" if new_group else final
        _directory(group, create=new_group)
        _directory(group / "objects", create=new_group)
        _directory(group / "points", create=new_group)
        total = len(rows)
        _tick(progress, 0, total)
        states, selected, watches = _freeze(stack, private, rows, work, cancelled)
        selected -= set(trash.read(private / "m1"))
        entries, incoming = [], {}
        for i, key in enumerate(sorted(rows), 1):
            _check(cancelled)
            path = work / Path(key).name if key in states else private / key
            if key == _PROFILE:
                profile = _profile(path)
                if not full and profile["refs"]:
                    # Disable automatic portrait selection and clear reference pointers. Keep past
                    # selections and manual choices.
                    from m9.profile import empty
                    profile = empty()
                    path = work / "profile.json"
                    _publish(path, json.dumps(profile, separators=(",", ":")).encode("ascii"))
                if _reference_names(profile) != {k for k in rows if k.startswith("m9/refs/")}:
                    raise ValueError(_CHANGED)
            size = _file(path).st_size
            digest = _save(group, work, path, size, incoming, cancelled)
            if key.startswith("m7/") and digest != _VAULT.fullmatch(key)[2]:
                raise ValueError("独立照片库中存在损坏的原片，请先检查。")
            if key == _PERSONAL_REFERENCES:
                # Verify every object the manifest will reference, including reused photos in
                # incremental backups.
                _check_personal_references(incoming.get(digest, _object(group, digest)))
            if key.startswith("m9/refs/"):
                _check_reference(path, digest, key)
            if key in _BOOKS:
                _json_file(path, size, key)
            entries.append([key, digest, size])
            _tick(progress, i, total)
        if (_inventory(private, cancelled, references=full) != rows
                or any(_version(d) != v for d, v in states.values())):
            raise ValueError(_CHANGED)
        meta = dict(_describe(entries, selected, watches, full), id=sid,
                    at=datetime.now().isoformat(timespec="microseconds"))
        data = dict(meta, version=2 if _PROFILE in rows else 1, entries=entries)
        meta, _ = _validate_manifest(data, sid)
        raw = json.dumps(data, separators=(",", ":")).encode("ascii")
        if len(raw) > _MAX_INDEX:
            raise ValueError("备份清单过大，未提交。")
        filename = sid + "-" + sha256(raw).hexdigest() + ".json"
        temp = work / "manifest"
        _publish(temp, raw)
        if _bounded(temp, _MAX_INDEX) != raw:
            raise ValueError(_BAD)
        _check(cancelled)
        # Check cancellation and consistency before publishing objects. Publish the manifest last so
        # no snapshot can reference unfinished data.
        # 取消和一致性检查通过后才发布新增对象，清单最后可见。旧清单永远不会引用半成品。
        for digest, item in incoming.items():
            obj = _object(group, digest)
            _directory(obj.parent, create=True)
            if os.path.lexists(obj):
                raise ValueError(_CHANGED)
            item.rename(obj)
        _directory(group / "points")
        temp.rename(group / "points" / filename)
        if new_group:
            _directory(repo)
            _publish_directory(group, final)
    return dict(meta, written=len(incoming), reused=total - len(incoming))


def _json_file(path, size, key):
    try:
        if key == "m4/theme_guard.json":
            from m3.theme_guard import _read
            if not _read(path):
                raise ValueError(_BAD)
            return
        if key == "m1/trash.json":
            obj = json.loads(_bounded(path, min(size, 16 * 1024**2)), object_pairs_hook=trash._unique)
            return trash.validate(obj)
        return json.loads(_bounded(path, size))
    except (TypeError, ValueError, RecursionError) as exc:
        raise ValueError(_BAD) from exc


def _walk(group, meta, entries, progress, cancelled, stage=None):
    selected, watches, removed = None, None, set()
    _tick(progress, 0, len(entries))
    for i, (key, digest, size) in enumerate(entries, 1):
        _check(cancelled)
        src = _object(group, digest)
        out = None
        if stage:
            out = stage / key
            for parent in reversed(out.relative_to(stage).parents):
                _directory(stage / parent, create=True)
        if _transfer(src, size, cancelled, out) != digest:
            raise ValueError(_BAD)
        if out and _transfer(out, size, cancelled) != digest:
            raise ValueError(_BAD)
        path = out or src
        if key in _DATABASES:
            result = _validate_database(path, key, cancelled, friends="references" in meta)
            if result:
                selected, watches = result
        elif key == _PERSONAL_REFERENCES:
            _check_personal_references(path)
        elif key == _PROFILE:
            if _reference_names(_profile(path)) != {k for k, _, _ in entries if k.startswith("m9/refs/")}:
                raise ValueError(_BAD)
        elif key.startswith("m9/refs/"):
            _check_reference(path, digest, key)
        elif key in _BOOKS:
            book = _json_file(path, size, key)
            if key == "m1/trash.json":
                removed = set(book["items"])
        _tick(progress, i, len(entries))
    _check(cancelled)
    if stage and removed != set(trash.read(stage / "m1")):
        raise ValueError(_BAD)
    if selected is None or any(meta[k] != v for k, v in
                               _describe(entries, selected - removed, watches, meta["full"]).items()):
        raise ValueError(_BAD)
    return meta


def verify(repo, snapshot_id, *, progress=None, cancelled=None):
    _check(cancelled)
    group, meta, entries = _lookup(_repository(repo), snapshot_id)
    return _walk(group, meta, entries, progress, cancelled)


def restore(repo, snapshot_id, dest, *, progress=None, cancelled=None, private=None):
    """Validate in a fresh temporary directory on the target volume and publish a new directory. Never
    overwrite the active library.

    在目标同盘的全新临时目录验证，再发布为新目录。绝不覆盖当前图库。"""
    _check(cancelled)
    repo = _repository(repo)
    dest = _root(dest)
    _directory(dest.parent)
    _separate(repo, dest)
    if os.path.lexists(dest):
        raise ValueError("恢复目录已存在，请选择新的空位置。")
    group, meta, entries = _lookup(repo, snapshot_id)
    _require_edition(private, meta)
    for key, _, _ in entries:
        _check_length(dest / key)
        _check_length(dest.parent / ".restore-00000000" / "data" / key)
    _space(dest.parent, meta["bytes"] + meta["count"] * 4096)
    with TemporaryDirectory(dir=dest.parent, prefix=".restore-") as temp:
        stage = _directory(Path(temp) / "data", create=True)
        _walk(group, meta, entries, progress, cancelled, stage)
        if os.path.lexists(dest):
            raise ValueError("恢复目录已被占用，未覆盖。")
        _directory(dest.parent)
        _publish_directory(stage, dest)
    return meta
````

</details>

<details>
<summary><code>m7/cleanup.py</code></summary>

````python
"""Process redundant copies for current removals. Track status separately from the library, selection
rules and backups."""
from contextlib import contextmanager
from hashlib import sha256
import os
from pathlib import Path
import tempfile
import time

from m1 import copy_guard
from . import release_file, vault

GRACE_MS = 30 * 60 * 1000
_RECHECK_MS = 30_000
_TERMINAL = {'protected', 'none', 'removed'}
_HINTS = {
    'waiting': '恢复收录会停止计时。到期后仅清理另有完整源文件的副本。',
    'retained': '这条记录未开启自动清理。',
    'protected': '未能核实另一份完整原片，已保护图库副本。可在接回来源后重新核验。',
    'removed': '清理时已核实源文件完整一致，图库副本已清理。',
    'none': '没有可清理的图库副本。',
}


def _wall_ms():
    return time.time_ns() // 1_000_000


def _mono_ms():
    return time.monotonic_ns() // 1_000_000


class Cleanup:
    def __init__(self, private):
        self.private = Path(private).absolute()
        self.home = self.private / 'm1'
        self.directory = self.private / 'm7' / 'release-status'
        self.revision = 0
        self._sample = None
        self._next = 0
        # Use actual elapsed time within the process. Moving the system clock forward cannot shorten
        # the grace period.
        # 进程内只允许按实际经过的时间前进，手动快拨系统时钟不提前到期。
        self._anchor = _wall_ms() - _mono_ms()

    def _clock(self):
        return min(_wall_ms(), self._anchor + _mono_ms())

    def _path(self, digest, event):
        token = sha256(f'{digest}:{event.edit}:{event.since}'.encode('ascii')).hexdigest()
        return self.directory / (token + '.txt')

    def _read(self, digest, event):
        target = self._path(digest, event)
        try:
            info = vault._file(target)
        except FileNotFoundError:
            return ''
        if info.st_size > 16:
            raise ValueError('副本状态异常，已暂停清理。')
        value = target.read_text(encoding='ascii')
        if value not in _TERMINAL:
            raise ValueError('副本状态异常，已暂停清理。')
        return value

    def _write(self, item, state):
        if state not in _TERMINAL:
            raise ValueError('副本状态未确认。')
        vault._directory(self.directory, create=True)
        target = self._path(item.digest, item.removal)
        stream = tempfile.NamedTemporaryFile(dir=self.directory, delete=False)
        tmp = Path(stream.name)
        try:
            with stream:
                stream.write(state.encode('ascii'))
                stream.flush()
                os.fsync(stream.fileno())
            if os.path.lexists(target):
                vault._file(target)
            os.replace(tmp, target)
        finally:
            tmp.unlink(missing_ok=True)
        self.revision += 1

    def status(self, digest, event):
        due = event.since + GRACE_MS if event.since else 0
        if not due:
            state = 'retained'
        else:
            try:
                state = self._read(digest, event) or 'waiting'
                if state == 'waiting' and vault.original(self.private, digest) is None:
                    folder = self.private / 'm7' / 'originals' / digest[:2]
                    if not vault._directory(folder) or not any(p.stem == digest for p in folder.iterdir()):
                        state = 'none'
            except (ValueError, OSError):
                state = 'protected'
        return dict(state=state, due=due, reason=_HINTS[state])

    def ready(self, stamp):
        return self._sample != stamp or self._clock() >= self._next

    def _check(self, item, cancelled, retry=False):
        event = item.removal
        due = event.since + GRACE_MS
        expected = 'protected' if retry else ''
        if (not event.since or self._clock() < due or cancelled()
                or self._read(item.digest, event) != expected):
            return 'changed'

        @contextmanager
        def guard():
            with copy_guard.unchanged(self.home, item) as same:
                yield (same and not cancelled() and self._clock() >= due
                       and self._read(item.digest, event) == expected)

        outcome = release_file.release(self.private, item.digest, item.size,
                                       item.sources, guard, cancelled)
        if outcome in _TERMINAL:
            self._write(item, outcome)
        return outcome

    def sweep(self, stamp, cancelled):
        now = self._clock()
        deadline = now + _RECHECK_MS
        if vault._directory(self.private / 'm7' / 'originals'):
            for item in copy_guard.pending(self.home):
                if cancelled():
                    return
                due = item.removal.since + GRACE_MS
                if now < due:
                    deadline = min(deadline, due)
                else:
                    try:
                        if not self._read(item.digest, item.removal):
                            outcome = self._check(item, cancelled)
                            if outcome in ('changed', 'cancelled'):
                                deadline = now
                    except (OSError, ValueError):
                        # Retain the affected copy if its status is corrupt and continue checking the
                        # others.
                        continue
        self._sample, self._next = stamp, deadline

    def retry(self, pid, due, cancelled):
        items = copy_guard.pending(self.home, pid)
        if (len(items) != 1 or items[0].removal.since + GRACE_MS != due
                or self._check(items[0], cancelled, retry=True) not in _TERMINAL):
            raise ValueError('照片或保存状态已变化，请刷新后重试。')
        return self.status(items[0].digest, items[0].removal)
````

</details>

<details>
<summary><code>m7/install_copy.py</code></summary>

````python
"""After the installer closes the old app, publish only a fresh local library. Retain the old library and
migration backup."""
from contextlib import closing
from pathlib import Path
import shutil
from uuid import uuid4

from m1 import trash
from m3 import theme_guard, theme_settings
from . import backup, service, switch, vault


_SPACE = "安装位置空间不足，需同时容纳完整迁移备份和恢复副本。请腾出空间后重试。"
_CHANGED = "迁移期间目录或原库内容发生变化，已停止发布。请关闭旧程序后另选安装目录重试。"
_OCCUPIED = "安装位置已有图库、恢复任务或迁移备份。请另选空目录，原有资料不会被覆盖。"
_THEMES = "有收录照片缺少有效的题材保护或人工确认。请先在原库核对题材，未改写任何分类。"
_ORIGINALS = "收录原片缺失或校验不符，请先在原程序的照片存储中核对并补存原片。"


class _Stop(Exception):
    """Carry only fixed messages suitable for display."""


def _require(ok, reason=_CHANGED):
    if not ok:
        raise _Stop(reason)


def _snapshot(private):
    files = backup._inventory(private, None)
    # Reserve space for committed journal pages in online SQLite backups. Read-only access may create
    # empty journals.
    for key in backup._DATABASES.intersection(files):
        try:
            wal = backup._stamp(private / (key + "-wal"))
        except FileNotFoundError:
            continue
        if wal[2]:
            files[key + "-wal"] = wal
    return files


def _check_destination(private, dest, cfg):
    _require(not any(p.name.casefold().startswith(".private") for p in dest.iterdir()), _OCCUPIED)
    roots = {cfg["repo"]} if cfg["repo"] else set()
    with closing(backup._read_db(private / backup._M1)) as db:
        roots.update(p for p, in db.execute("SELECT root FROM sources WHERE kind!='files'"))
    # Compare registered paths as strings. Do not probe old sources, external drives or scheduled
    # backup locations.
    for raw in roots:
        folder = Path(raw)
        if folder.is_absolute():
            _require(not (dest.is_relative_to(folder) or folder.is_relative_to(dest)),
                     "安装位置与照片来源或已有备份重叠，请改选独立目录。")


def _coverage(stage, expected, meta):
    with closing(backup._read_db(stage / backup._M1, snapshot=True)) as db:
        hidden = trash.read(stage / "m1")
        selected = {digest: size for digest, size in db.execute(
            "SELECT hash,bytes FROM library WHERE selected=1 AND kind IN ('风景照','单人照')")
                    if digest not in hidden}
    # _fingerprint checks the file digests. Also match each managed original to its selection record.
    saved = {digest: size for key, (digest, size) in expected.items() if key.startswith("m7/originals/")}
    _require(len(saved) == meta["stored"] and len(selected) == meta["selected"]
             and all(saved.get(h) == n for h, n in selected.items()), _ORIGINALS)
    folder = stage / "m4"
    manual = theme_settings.read(folder / "themes.json")
    active = theme_guard.active(folder, manual)
    # Manual corrections invalidate old theme snapshots. Never let earlier decisions override user
    # choices.
    _require(selected.keys() <= (active.keys() | manual.keys()), _THEMES)
    return len(selected), len(saved)


def transfer(source: Path, dest: Path) -> dict:
    """Both arguments are existing project roots. Report failures with a path-free ValueError."""
    phase = "请使用互不重叠的本机项目目录，避开链接、云占位符和过长路径。"
    try:
        source, dest = backup._root(source), backup._root(dest)
        private = vault._private(switch._base(source / ".private"))
        _require(not backup._friends(private), backup._EDITION)
        target = switch._base(dest / ".private")
        vault._private(dest)
        backup._separate(source, dest)
        roots = (source, private, dest)
        before = tuple(map(switch._identity, roots))
        repo = dest / "迁移备份"
        stage = dest / (".private-restore-" + uuid4().hex)
        _require(not switch._exists(repo), _OCCUPIED)
        pending = (source / switch._ACTIVE, source / switch._PENDING)
        _require(not any(map(switch._exists, pending)),
                 "原库有尚未完成的恢复任务，请先打开原程序处理。")
        cfg = service.load(private)
        _check_destination(private, dest, cfg)
        phase = "请核对原程序的照片索引、设置和原片库，确保资料完整且不含链接。"
        files = _snapshot(private)
        for key in files:
            backup._check_length(stage / key)
        backup._check_length(repo / ("set-" + "0" * 16) / "points" / ("0" * 97 + ".json"))
        required = 2 * (sum(row[2] for row in files.values()) + 4096 * len(files))
        _require(shutil.disk_usage(dest).free >= required + 16 * 1024**2, _SPACE)
        _require(tuple(map(switch._identity, roots)) == before)
        phase = "无法创建完整迁移备份，请检查安装位置、剩余空间和原片完整性。"
        repo.mkdir()
        repo_id = switch._identity(repo)
        created = backup.create(private, repo, full=True)
        phase = "迁移备份校验失败，未发布图库。请保留原库并检查磁盘。"
        sid = created["id"]
        meta = backup.verify(repo, sid)
        _require(meta["full"] and all(created[k] == v for k, v in meta.items()))
        _require(not meta["missing"] and meta["selected"] == meta["saved"], _ORIGINALS)
        _, checked, entries = backup._lookup(repo, sid)
        _require(checked == meta and switch._identity(repo) == repo_id)
        expected = {key: (digest, size) for key, digest, size in entries}
        phase = "恢复副本校验失败，迁移备份已保留。请检查空间或另选安装目录。"
        _require(tuple(map(switch._identity, roots)) == before and not switch._exists(target))
        _require(backup.restore(repo, sid, stage) == meta)
        staged = switch._identity(stage)
        index = stage / backup._M1
        _require(switch._checked_file(index, None) == expected[backup._M1])
        switch.pause_watches(stage)
        expected[backup._M1] = switch._checked_file(index, None)
        prepared = switch._tree(stage)
        switch._fingerprint(stage, expected)
        phase = _THEMES
        protected, verified = _coverage(stage, expected, meta)
        phase = "无法核实新旧图库或保存设置，未发布图库。完整迁移备份已保留。"
        _require(tuple(map(switch._identity, roots)) == before and switch._identity(stage) == staged)
        _require(service.load(private) == cfg and _snapshot(private) == files)
        _require(not any(map(switch._exists, pending)) and switch._tree(stage) == prepared)
        clean = service.defaults()
        if cfg["enabled"]:
            service.save(stage, clean, dict(clean, authorized=True, enabled=True))
            clean.update(authorized=True, enabled=True)
        _require(service.load(stage) == clean and switch._identity(repo) == repo_id)
        _require(switch._identity(dest) == before[-1] and switch._identity(stage) == staged)
        _require(not switch._exists(target), _OCCUPIED)
        backup._publish_directory(stage, target)
        return dict(selected=meta["selected"], saved=meta["saved"], stored=meta["stored"],
                    verified=verified, protected=protected, enabled=clean["enabled"],
                    count=meta["count"], bytes=meta["bytes"])
    except _Stop as exc:
        raise ValueError(str(exc)) from None
    except OSError as exc:
        if exc.errno == 28 or getattr(exc, "winerror", None) == 112:
            raise ValueError(_SPACE) from None
        raise ValueError(phase) from None
    except Exception:
        raise ValueError(phase) from None
````

</details>

<details>
<summary><code>m7/release_file.py</code></summary>

````python
"""Release only redundant managed copies. Hold the source and its ancestors open until the copy handle
closes."""
from contextlib import ExitStack
from hashlib import sha256
import os
from pathlib import Path
import stat

from m1.reader import EXT, FLAGS, MAX_BYTES, verify_chain
from . import vault


if os.name == "nt":
    import ctypes as ct
    from ctypes import wintypes as wt

    class _Info(ct.Structure):
        _fields_ = [
            ("attributes", wt.DWORD), ("created", wt.FILETIME),
            ("accessed", wt.FILETIME), ("written", wt.FILETIME),
            ("volume", wt.DWORD), ("size_hi", wt.DWORD), ("size", wt.DWORD),
            ("links", wt.DWORD), ("index_hi", wt.DWORD), ("index", wt.DWORD),
        ]

    _kernel = ct.WinDLL("kernel32", use_last_error=True)

    def _bind(name, out, *args):
        fn = getattr(_kernel, name)
        fn.argtypes, fn.restype = args, out
        return fn

    _open = _bind("CreateFileW", wt.HANDLE, wt.LPCWSTR, wt.DWORD, wt.DWORD,
                  wt.LPVOID, wt.DWORD, wt.DWORD, wt.HANDLE)
    _close = _bind("CloseHandle", wt.BOOL, wt.HANDLE)
    _info = _bind("GetFileInformationByHandle", wt.BOOL, wt.HANDLE, ct.POINTER(_Info))
    _name = _bind("GetFinalPathNameByHandleW", wt.DWORD, wt.HANDLE, wt.LPWSTR,
                  wt.DWORD, wt.DWORD)
    _read = _bind("ReadFile", wt.BOOL, wt.HANDLE, wt.LPVOID, wt.DWORD,
                  ct.POINTER(wt.DWORD), wt.LPVOID)
    _set = _bind("SetFileInformationByHandle", wt.BOOL, wt.HANDLE, ct.c_int,
                 wt.LPVOID, wt.DWORD)

    _READ = 0x80000000
    _DELETE = 0x10000
    _DIR_ACCESS = 0x81  # FILE_LIST_DIRECTORY | FILE_READ_ATTRIBUTES
    _OPEN_EXISTING = 3
    _NO_FOLLOW = 0x00200000  # FILE_FLAG_OPEN_REPARSE_POINT
    _DIRECTORY = 0x02000000  # FILE_FLAG_BACKUP_SEMANTICS
    _SHARE_READ, _SHARE_WRITE = 1, 2
    _FILE_DISPOSITION_INFO = 4


class _Cancelled(Exception):
    pass


def _check(condition):
    if not condition:
        raise ValueError("不能确认存在安全、独立的原片，保留受管副本。")


def _not_stopped(cancelled):
    if cancelled and cancelled():
        raise _Cancelled


def _local(path):
    _check(vault._local(path) and not path.is_reserved() and "\x00" not in str(path))


def _outside_archives(path, *, directory=False):
    # Exclude historical libraries, restore staging and trash. Other application data cannot serve as
    # an independent source.
    _check(not any(p.lower().startswith(".private") or p.lower() in (
        ".shanhe-backup-v1", "$recycle.bin") for p in path.parts))
    for parent in ((path, *path.parents) if directory else path.parents):
        _check(not (parent.name.lower() == "originals" and parent.parent.name.lower() == "m7"))
        try:
            (parent / ".shanhe-backup-v1").lstat()
        except FileNotFoundError:
            continue
        raise ValueError("不能使用备份内的文件。")


class _Handle:
    def __init__(self, stack, path, *, directory=False, managed=False):
        self.path = path
        desired = _DIR_ACCESS if directory else (_READ | _DELETE if managed else _READ)
        # Prevent directory moves. Share sources for reading only and open the copy exclusively for
        # deletion on close.
        share = (_SHARE_READ | _SHARE_WRITE) if directory else (0 if managed else _SHARE_READ)
        flags = _NO_FOLLOW | (_DIRECTORY if directory else 0)
        handle = _open(str(path), desired, share, None, _OPEN_EXISTING, flags, None)
        if handle in (None, wt.HANDLE(-1).value):
            raise ct.WinError(ct.get_last_error())
        self.raw = handle
        stack.callback(self.close)
        self.directory = directory
        self.managed = managed
        self.before = self.identity()

    def close(self):
        if self.raw is not None:
            ok = _close(self.raw)
            self.raw = None
            _check(ok)

    def identity(self):
        actual = ct.create_unicode_buffer(32768)
        count = _name(self.raw, actual, len(actual), 0)
        _check(0 < count < len(actual) and actual.value.startswith("\\\\?\\")
               and Path(actual.value[4:]) == self.path)
        info = _Info()
        _check(_info(self.raw, ct.byref(info)))
        _check(not info.attributes & FLAGS and
               bool(info.attributes & stat.FILE_ATTRIBUTE_DIRECTORY) == self.directory)
        if not self.directory:
            _check(info.links == 1 and (info.index_hi or info.index))
        return (info.volume, info.index_hi, info.index, info.size_hi << 32 | info.size,
                info.written.dwHighDateTime, info.written.dwLowDateTime)

    def verify(self, size, digest, cancelled):
        _check(self.before[3] == size)
        actual = sha256()
        block = ct.create_string_buffer(min(size, 1024**2))
        count = wt.DWORD()
        done = 0
        while True:
            _not_stopped(cancelled)
            _check(_read(self.raw, block, len(block), ct.byref(count), None))
            if not count.value:
                break
            done += count.value
            _check(done <= size)
            actual.update(block[:count.value])
        _check(done == size and actual.hexdigest() == digest and self.identity() == self.before)

    def release_copy(self):
        # Mark only the verified handle of the managed copy for deletion. Never reopen or fall back to
        # deleting by path.
        # 只在受管副本的已验证句柄上设置删除标记，绝不按文件路径重开或回退删除。
        _check(self.managed and not self.directory)
        delete = ct.c_ubyte(1)
        _check(_set(self.raw, _FILE_DISPOSITION_INFO, ct.byref(delete), ct.sizeof(delete)))
        self.close()


def _pin_parents(stack, path):
    # Validate and hold directories from the root through the immediate parent to prevent ancestor
    # replacement.
    for directory in reversed(path.parents):
        if directory != Path(path.anchor):
            _Handle(stack, directory, directory=True)


def _source(stack, private, sources, size, digest, cancelled):
    for name, root in sources:
        _not_stopped(cancelled)
        try:
            path, folder = Path(name), Path(root)
            _local(path)
            _local(folder)
            _check(path.suffix.lower() in EXT and path.is_relative_to(folder)
                   and not path.is_relative_to(private))
            with ExitStack() as trial:
                _pin_parents(trial, path)
                _outside_archives(path)
                _check(stat.S_ISREG(verify_chain(path).st_mode))
                source = _Handle(trial, path)
                source.verify(size, digest, cancelled)
                stack.enter_context(trial.pop_all())
                return source
        except (OSError, ValueError, TypeError):
            continue
    return None


def release(private, digest, size, sources, guard, cancelled):
    """Release a copy only inside a transaction that reconfirms removal. Keep it on other platforms or on
    error.

    仅在调用方重新确认取消记录的事务内释放副本；其他平台和异常均默认保留。"""
    if os.name != "nt":
        return "protected"
    try:
        _not_stopped(cancelled)
        private = Path(private)
        _local(private)
        _check(private.name == ".private" and private.parent != Path(private.anchor))
        _check(type(digest) is str and vault._HASH.fullmatch(digest) and
               type(size) is int and 0 < size <= MAX_BYTES)
        _check(vault._private(private) == private)
        with ExitStack() as stack:
            _pin_parents(stack, private / "m7")
            _outside_archives(private.parent, directory=True)
            bucket = private / "m7" / "originals" / digest[:2]
            if not vault._directory(bucket):
                return "none"
            for directory in (private / "m7", bucket.parent, bucket):
                _Handle(stack, directory, directory=True)
            target = vault.original(private, digest)
            if target is None:
                if any(p.stem == digest for p in bucket.iterdir()):
                    return "protected"
                return "none"
            _check(target.parent == bucket and target.stem == digest and target.suffix in EXT)
            copy = _Handle(stack, target, managed=True)
            copy.verify(size, digest, cancelled)
            source = _source(stack, private, sources, size, digest, cancelled)
            if source is None or source.before[:3] == copy.before[:3]:
                return "protected"
            _not_stopped(cancelled)
            with guard() as allowed:
                if not allowed:
                    return "changed"
                _outside_archives(private.parent, directory=True)
                _outside_archives(source.path)
                _check(source.identity() == source.before and copy.identity() == copy.before)
                _not_stopped(cancelled)
                copy.release_copy()
                return "removed"
    except _Cancelled:
        return "cancelled"
    except (OSError, ValueError, TypeError):
        return "protected"
````

</details>

<details>
<summary><code>m7/service.py</code></summary>

````python
"""Serialize tasks for managed originals. Keep authorization independent of selection, imports and
themes."""
import json
import os
from pathlib import Path
import stat
import tempfile
import threading
import time

from m1.reader import verify_chain
from . import vault
from .archives import Archives
from .cleanup import Cleanup


def defaults():
    return dict(version=1, authorized=False, enabled=False, repo="", folder_id="", auto=False, last="")


def _valid(cfg):
    return (type(cfg) is dict and cfg.keys() == defaults().keys() and type(cfg["version"]) is int
            and cfg["version"] == 1 and all(type(cfg[k]) is bool for k in ("authorized", "enabled", "auto"))
            and all(type(cfg[k]) is str for k in ("repo", "last", "folder_id"))
            and (not cfg["enabled"] or cfg["authorized"]) and (not cfg["auto"] or cfg["repo"]))


def load(private):
    path = private / "m7" / "settings.json"
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        return defaults()
    if stat.S_ISREG(info.st_mode) and info.st_nlink == 1 and 0 < info.st_size <= 32768:
        with path.open("rb") as f:
            cfg = json.loads(f.read(32769))
        if type(cfg) is dict and cfg.get("repo") == "" and "folder_id" not in cfg:
            cfg["folder_id"] = ""  # Legacy permission to store originals must never enable backups.
        if _valid(cfg):
            return cfg
    raise ValueError("存储设置异常，已暂停自动任务。请检查本机设置。")


def save(private, before, cfg):
    if not _valid(cfg):
        raise ValueError("存储设置格式不正确。")
    folder = private / "m7"
    verify_chain(private)
    folder.mkdir(exist_ok=True)
    verify_chain(folder)
    fd, name = tempfile.mkstemp(dir=folder, prefix=".settings-")
    try:
        with os.fdopen(fd, "wb") as f:
            f.write(json.dumps(cfg, ensure_ascii=False).encode())
            f.flush()
            os.fsync(f.fileno())
        if load(private) != before:
            raise ValueError("其他窗口已更新设置，请重新打开照片库。")
        os.replace(name, folder / "settings.json")
    finally:
        Path(name).unlink(missing_ok=True)


def _error(exc):
    if isinstance(exc, ValueError) and str(exc)[:1] > "\u3000":
        return str(exc)
    if isinstance(exc, OSError) and (exc.errno == 28 or getattr(exc, "winerror", 0) == 112):
        return "存储空间不足，请腾出空间后再试。"
    return "本机存储暂不可用，请检查目录、磁盘空间及文件权限。"


class Storage(Archives):
    def __init__(self, private, idle=lambda: True):
        self.private = Path(private).absolute()
        self.folder = self.private / "m7" / "originals"
        self.idle = idle
        self.lock = threading.RLock()
        self.stop = threading.Event()
        self.abort = threading.Event()
        self.thread = self.timer = None
        self.cfg = None
        self.stats = {}
        self.damaged = set()
        self.summary_stamp = self.last_sync = None
        self.job = dict(mode="", state="idle", done=0, total=0, message="")
        self.notice = ""
        self.snapshots = []
        self.repo_notice = ""
        self.retry = self.checked_at = 0
        self.cleanup = Cleanup(self.private)
        self._cleaning = False
        self._cleanup_retry = 0

    def _config(self):
        if self.cfg is None:
            self.cfg = load(self.private)
        return self.cfg

    def _update(self, **values):
        old = self._config()
        cfg = dict(old, **values)
        if old != cfg:
            save(self.private, old, cfg)
            self.cfg = cfg

    def _stamp(self):
        items = []
        for name in ("travel.sqlite3", "travel.sqlite3-wal", "trash.json"):
            try:
                f = verify_chain(self.private / "m1" / name)
                items.append((f.st_ino, f.st_size, f.st_mtime_ns))
            except FileNotFoundError:
                items.append(None)
        return tuple(items)

    @property
    def busy(self):
        return self._cleaning or self.job["state"] == "working"

    def start(self):
        with self.lock:
            if self.timer is not None or self.stop.is_set():
                return
            self.timer = threading.Thread(target=self._listen, daemon=True, name="本机照片存储")
            self.timer.start()

    def _listen(self):
        while not self.stop.wait(8):
            try:
                self.tick()
            except Exception as exc:
                with self.lock:
                    self.retry = time.monotonic() + 300
                    self.notice = _error(exc)

    def _cleanup(self, request=None):
        def cancelled():
            return self.stop.is_set() or not self.idle()

        with self.lock:
            if self.busy or cancelled():
                if request:
                    raise ValueError("正在处理其他任务，请稍后再核验。")
                return
            if not request and time.monotonic() < self._cleanup_retry:
                return
            self._config()
            stamp = self._stamp()
            if not request and not self.cleanup.ready(stamp):
                return
            self._cleaning = True
            revision = self.cleanup.revision
        try:
            if request:
                return self.cleanup.retry(*request, cancelled)
            self.cleanup.sweep(stamp, cancelled)
        finally:
            with self.lock:
                self._cleaning = False
                if self.cleanup.revision != revision:
                    self.summary_stamp = None
                    self.stats = {}

    def retry_cleanup(self, pid, due):
        return self._cleanup((pid, due))

    def tick(self):
        # Process confirmed M1 removals separately from saves and backups. Leave the automatic save
        # switch untouched.
        try:
            self._cleanup()
        except Exception:
            with self.lock:
                self.notice = "暂时无法核实副本状态，稍后再试。"
                self._cleanup_retry = time.monotonic() + 60
        # Do not trigger imports, cloud intake or reselection.
        with self.lock:
            if self.busy or self.stop.is_set() or time.monotonic() < self.retry:
                return
            cfg = self._config()
            if not (cfg["enabled"] or cfg["auto"]) or not self.idle():
                return
            # Windows may defer timestamp changes until a handle closes. Periodically recheck the
            # actual list.
            if cfg["enabled"] and (self._stamp() != self.last_sync or time.monotonic() - self.checked_at >= 180):
                self._start("sync", automatic=True)
                return
            self._backup_due()

    def close(self):
        self.stop.set()
        self.abort.set()
        for thread in (self.timer, self.thread):
            if thread and thread is not threading.current_thread():
                thread.join(5)

    def _view(self):
        cfg = self._config()
        if not self.busy and (not self.stats or self.summary_stamp != self._stamp()):
            self.summary_stamp = self._stamp()
            try:
                self.stats = vault.summary(self.private, self.damaged)
            except Exception:
                self.summary_stamp = None
                raise
        return dict(ok=True, location=str(self.folder), authorized=cfg["authorized"],
                    enabled=cfg["enabled"], repo=cfg["repo"], auto=cfg["auto"],
                    stats=self.stats.copy(), job=self.job.copy(),
                    notice=" ".join(filter(None, (self.notice, self.repo_notice))),
                    snapshots=list(self.snapshots))

    def call(self, p, chosen=None):
        try:
            with self.lock:
                if self.stop.is_set():
                    raise ValueError("程序正在关闭。")
                op = p.get("op")
                if op == "status" and set(p) == {"op"}:
                    self._config()
                    self._history()
                    return self._view()
                if op == "cancel" and set(p) == {"op"}:
                    self.abort.set()
                    return self._view()
                if self.busy:
                    raise ValueError("请等待当前存储任务完成。")
                if op == "gaps" and set(p) == {"op", "page"}:
                    return dict(ok=True, **vault.gaps(self.private, p["page"], self.damaged))
                if op == "choose" and set(p) == {"op"}:
                    self._select(chosen)
                    return self._view()
                if p.get("confirm") is not True:
                    raise ValueError("请先确认本次操作。")
                if (op == "configure" and set(p) == {"op", "key", "value", "confirm"}
                        and p["key"] == "enabled" and type(p["value"]) is bool):
                    if p["value"] and not self._config()["authorized"]:
                        raise ValueError("请先确认保存原片，再开启自动保存。")
                    self._update(enabled=p["value"])
                    self.last_sync = None
                elif (op == "start" and set(p) == {"op", "mode", "confirm", "keepAuto"}
                      and p["mode"] == "sync" and p["keepAuto"] is True):
                    self._start("sync", keep_auto=True)
                elif (op == "start" and set(p) == {"op", "mode", "confirm"}
                      and p["mode"] in ("audit", "sync", "verify")):
                    self._start(p["mode"])
                else:
                    self._archive_request(p, chosen)
                return self._view()
        except Exception as exc:
            return dict(ok=False, error=_error(exc))

    def _start(self, mode, automatic=False, **options):
        if not self.idle():
            raise ValueError("请等当前导入、精选或复核保存结束。")
        self._config()
        stamp = self._stamp()
        if not self.stats:
            self.stats = vault.summary(self.private, self.damaged)
            self.summary_stamp = stamp
        self.abort.clear()
        self.notice = ""
        self.job = dict(mode=mode, state="working", done=0, total=0, message="正在准备…")
        self.thread = threading.Thread(target=self._run, args=(mode, stamp, automatic, options),
                                       daemon=True, name="山河拾光存储任务")
        self.thread.start()

    def _progress(self, info):
        with self.lock:
            self.job.update(done=info["done"], total=info["total"], message="")
            if "selected" in info and self.job["mode"] in ("audit", "sync", "verify"):
                self.stats = info.copy()

    def _cancelled(self):
        return self.stop.is_set() or self.abort.is_set()

    def _run(self, mode, stamp, automatic, options):
        result = "done"
        try:
            if mode in ("audit", "sync", "verify"):
                message = self._vault(mode, stamp, automatic, **options)
            else:
                message = self._archive(mode, options)
        except InterruptedError:
            result, message = "cancelled", "已停止。已完成的文件保留，可再次开始。"
            with self.lock:
                if automatic and mode == "incremental":
                    try:
                        self._update(auto=False)
                        message += " 每日备份已关闭。"
                    except Exception as exc:
                        result, message = "error", _error(exc)
                if mode == "sync":
                    self.last_sync = stamp
                    self.checked_at = time.monotonic()
                    if automatic:
                        try:
                            self._update(enabled=False)
                            message += " 自动保存已关闭。"
                        except Exception as exc:
                            message = _error(exc)
                            result = "error"
        except Exception as exc:
            result, message = "error", _error(exc)
        finally:
            with self.lock:
                if result != "done":
                    self.retry = time.monotonic() + 300
                    self.summary_stamp = None
                else:
                    self.retry = 0
                self.job.update(state=result, message=message)

    def _vault(self, mode, stamp, automatic, keep_auto=False):
        damaged = set()
        report = vault.run(self.private, mode, progress=self._progress,
                           cancelled=self._cancelled, incremental=automatic, damaged=damaged,
                           known_damaged=self.damaged)
        if report.get("cancelled"):
            raise InterruptedError
        with self.lock:
            self.summary_stamp = stamp
            self.damaged = damaged
            self.stats = report
            if mode == "sync":
                if not automatic:
                    if keep_auto:
                        self._update(authorized=True)
                    else:
                        self._update(authorized=True, enabled=True)
                self.last_sync = stamp
                self.checked_at = time.monotonic()
            if mode == "verify" and report["missing"] and not report["damaged"]:
                self.notice = "仍有收录原片未保存，可点补存原片。"
            elif report["missing"] or report["damaged"]:
                self.notice = "有原片不可用或损坏，未覆盖现有文件。请连接原来源后重新核对。"
        if mode == "audit":
            return f"原片核对完成，可用 {report['available']} 张，未找到 {report['missing']} 张。"
        if mode == "verify":
            return f"已校验 {report['verified']} 张，损坏 {report['damaged']} 张，缺少 {report['missing']} 张。"
        return f"新增保存 {report['copied']} 张，已保存当前收录的 {report['saved']} 张。"
````

</details>

<details>
<summary><code>m7/setup_entry.py</code></summary>

````python
"""Only the local installer calls this after confirmation. Keep migration out of the browser bridge and
normal startup."""
from pathlib import Path
import re
import sys

from . import backup

FLAG = '.shanhe-install-v1'
MAGIC = b'ShanheShiguang/Install/1\n'


def installed(root):
    try:
        if backup._bounded(root / FLAG, 64) != MAGIC:
            return False
        private = root / '.private'
        return not backup._friends(private) and backup._file(private / backup._M1).st_size > 0
    except (ValueError, OSError):
        return False


def entry(argv):
    from .install_copy import transfer
    if (not getattr(sys, 'frozen', False) or len(argv) != 3 or argv[0] != '--setup-transfer'
            or not re.fullmatch('[a-f0-9]{32}', argv[2])):
        return 2
    exe = Path(sys.executable).absolute()
    root = exe.parents[2]
    if (not re.fullmatch(r'山河拾光-v\d+\.\d+\.\d+', exe.parent.name)
            or exe.parents[1].name != 'dist' or exe.resolve() != exe):
        return 2
    token = root / ('.install-' + argv[2])
    try:
        if (backup._bounded(token, 64) != MAGIC or (root / FLAG).exists()
                or (root / '.private').exists()):
            return 2
        try:
            transfer(Path(argv[1]), root)
        except ValueError as exc:
            with token.with_suffix('.error').open('x', encoding='utf8') as report:
                report.write(str(exc))
            return 3
        return 0
    except (OSError, ValueError):
        return 2
````

</details>

<details>
<summary><code>m7/switch.py</code></summary>

````python
"""Switch before opening the library under the main process's exclusive lock. Always keep the old
directory."""
from contextlib import closing, contextmanager
import ctypes
import hashlib
import json
import os
from pathlib import Path
import re
import sqlite3
import stat
from uuid import uuid4

from m1.reader import verify_chain
from . import backup


_PENDING = ".private-switch.pending"
_ACTIVE = ".private-switch.active"
_UNSAFE = "恢复副本或切换申请未通过核对，已停止切换。"
_BUSY = "照片库、行程、复核或分类助手仍在运行。请关闭其他窗口后重新打开山河拾光。"
_INTERRUPTED = "上次切换中断，无法自动确认原库的位置。已停止启动，请保留项目下全部 .private 开头的目录。"


class _Busy(Exception):
    pass


def _require(ok):
    if not ok:
        raise ValueError(_UNSAFE)


def _exists(path):
    try:
        path.lstat()
    except FileNotFoundError:
        return False
    return True


def _identity(folder):
    info = verify_chain(folder)
    _require(stat.S_ISDIR(info.st_mode) and info.st_ino)
    return [info.st_dev, info.st_ino]


def _base(private):
    private = backup._root(private)
    _require(private.name == ".private" and private.parent != Path(private.anchor))
    backup._directory(private.parent)
    _require(private.parent.resolve(strict=True) == private.parent)
    return private


def _checked_file(path, cancelled):
    info = backup._file(path)
    return backup._transfer(path, info.st_size, cancelled), info.st_size


def pause_watches(dest):
    """Modify only the inactive, newly restored copy. Disable watchers from the previous computer without
    changing photos."""
    dest = backup._root(dest)
    _require(re.fullmatch(r"\.private-restore-[a-f0-9]{32}", dest.name))
    backup._directory(dest)
    path = dest / backup._M1
    for suffix in ("-wal", "-shm", "-journal"):
        _require(not _exists(Path(str(path) + suffix)))
    backup._file(path)
    friends = backup._friends(dest)
    selected, _ = backup._validate_database(path, backup._M1, None, friends=friends)
    with closing(sqlite3.connect(path.as_uri() + "?mode=rw", uri=True)) as db, db:
        db.execute("PRAGMA trusted_schema=OFF")
        # Restrict write targets so even triggers in legacy databases cannot alter classifications or
        # selections.
        def allowed(action, table, column, schema, source):
            ok = (not source and (action == sqlite3.SQLITE_TRANSACTION
                  or table == "settings" and schema == "main" and (
                      action in (sqlite3.SQLITE_READ, sqlite3.SQLITE_DELETE)
                      or action == sqlite3.SQLITE_UPDATE and column == "v")
                  or action == sqlite3.SQLITE_FUNCTION and column == "glob"))
            return sqlite3.SQLITE_OK if ok else sqlite3.SQLITE_DENY
        db.set_authorizer(allowed)
        db.execute("UPDATE settings SET v='0' WHERE k GLOB 'watch_*' AND v!='0'")
        db.execute("DELETE FROM settings WHERE k='incoming'")
    _require(backup._validate_database(path, backup._M1, None, friends=friends) == (selected, False))


def _tree(folder, cancelled=None):
    """Reject directory links. Enforce relative backup names even for empty directories."""
    pending = [folder]
    inventory = {}
    while pending:
        parent = pending.pop()
        backup._directory(parent)
        for path in parent.iterdir():
            backup._check(cancelled)
            key = path.relative_to(folder).as_posix()
            if stat.S_ISDIR(verify_chain(path).st_mode):
                _require(re.fullmatch(r"m[1234679]|m9/refs|m1/(?:preview|thumbs)|m7/originals(?:/[0-9a-f]{2})?", key))
                pending.append(path)
                inventory[key] = _identity(path)
            else:
                stamp = backup._stamp(path)
                _require(0 < stamp[2] <= backup._size_limit(key))
                inventory[key] = stamp
            _require(len(inventory) <= backup._MAX_FILES + 268)
    return inventory


def _fingerprint(folder, expected=None, cancelled=None):
    inventory = _tree(folder, cancelled)
    signature = hashlib.sha256()
    count = 0
    for key, stamp in sorted(inventory.items()):
        backup._check(cancelled)
        row = [key]
        if len(stamp) == 4:
            size = stamp[2]
            digest = backup._transfer(folder / key, size, cancelled)
            if expected is not None:
                _require(expected.get(key) == (digest, size))
            row = [key, digest, size]
            count += 1
        signature.update(json.dumps(row, ensure_ascii=True).encode("ascii") + b"\n")
    _require(count > 0 and (expected is None or count == len(expected)))
    # Recheck directory identity, timestamps and files after potentially long reads.
    _require(_tree(folder, cancelled) == inventory)
    return [count, signature.hexdigest()]


class _Blob(ctypes.Structure):
    _fields_ = [("size", ctypes.c_uint32), ("data", ctypes.c_void_p)]


def _protect(raw, *, read=False):
    """Protect switch requests under the current Windows user. Do not migrate requests with backups."""
    if os.name != "nt":
        raise ValueError("离线切换需要 Windows 本机用户确认。")
    crypt = ctypes.WinDLL("crypt32", use_last_error=True)
    free = ctypes.WinDLL("kernel32", use_last_error=True).LocalFree
    free.argtypes = [ctypes.c_void_p]
    free.restype = ctypes.c_void_p
    value = ctypes.create_string_buffer(raw)
    src = _Blob(len(raw), ctypes.addressof(value))
    out = _Blob()
    call = crypt.CryptUnprotectData if read else crypt.CryptProtectData
    call.argtypes = [ctypes.POINTER(_Blob), ctypes.c_void_p, ctypes.c_void_p, ctypes.c_void_p,
                     ctypes.c_void_p, ctypes.c_uint32, ctypes.POINTER(_Blob)]
    if not call(ctypes.byref(src), None, None, None, None, 1, ctypes.byref(out)):
        raise ValueError(_UNSAFE)
    try:
        _require(0 < out.size <= 65536)
        return ctypes.string_at(out.data, out.size)
    finally:
        free(out.data)


def _rename(source, target):
    # Windows only. Path.rename will not replace an existing destination on this platform.
    _require(source.parent == target.parent and not _exists(target))
    if stat.S_ISDIR(verify_chain(source).st_mode):
        backup._publish_directory(source, target)
    else:
        source.rename(target)


def _request(private, path):
    raw = _protect(backup._bounded(path, 65536), read=True)
    note = json.loads(raw)
    _require(isinstance(note, dict) and note.get("format") == "shanhe-switch-1"
             and note.get("root") == str(private.parent) and note.get("parent") == _identity(private.parent)
             and isinstance(note.get("token"), str) and re.fullmatch("[0-9a-f]{32}", note["token"]))
    return note


def _paths(private, token):
    return (private.with_name(".private-restore-" + token),
            private.with_name(".private-previous-" + token),
            private.with_name(".private-switch-finished-" + token))


def prepare(private, repo, snapshot_id, *, progress=None, cancelled=None):
    """While running, validate and stage a fresh copy and a pending request. Leave the active library
    untouched."""
    private = _base(private)
    old = _identity(private)
    pending = private.with_name(_PENDING)
    if _exists(pending) or _exists(private.with_name(_ACTIVE)):
        raise ValueError("已有待处理的恢复申请，请先重新打开山河拾光。")
    token = uuid4().hex
    stage, retained, finished = _paths(private, token)
    _require(not any(_exists(x) for x in (stage, retained, finished)))
    repo = backup._repository(repo)
    backup._separate(private, repo)
    _, meta, entries = backup._lookup(repo, snapshot_id)
    backup._require_edition(private, meta)
    if os.name == "nt" and any(len(str(stage / key).encode("utf-16-le")) >= 520 for key, _, _ in entries):
        raise ValueError("项目目录过长，可能无法完整切换。请先将备份恢复到路径较短的新位置。")
    restored = backup.restore(repo, snapshot_id, stage, private=private, progress=progress, cancelled=cancelled)
    _require(restored == meta)
    backup._check(cancelled)
    staged = _identity(stage)
    expected = {key: (digest, size) for key, digest, size in entries}
    path = stage / backup._M1
    _require(_checked_file(path, cancelled) == expected[backup._M1])
    pause_watches(stage)
    expected[backup._M1] = _checked_file(path, cancelled)
    fingerprint = _fingerprint(stage, expected, cancelled)
    note = dict(format="shanhe-switch-1", root=str(private.parent), parent=_identity(private.parent),
                token=token, old=old, staged=staged, fingerprint=fingerprint, at=meta["at"],
                selected=meta["selected"], saved=meta["saved"], missing=meta["missing"])
    if "references" in meta:
        note["references"] = meta["references"]
    _require(_identity(stage) == staged and _identity(private) == old and old != staged)
    backup._check(cancelled)
    temp = private.with_name(".private-switch-" + token + ".part")
    backup._publish(temp, _protect(json.dumps(note).encode("ascii")))
    _require(_request(private, temp) == note)
    backup._check(cancelled)
    _rename(temp, pending)
    return dict(restored, path=str(stage))


@contextmanager
def _locks(private):
    if os.name != "nt":
        raise _Busy()
    kernel = ctypes.WinDLL("kernel32", use_last_error=True)
    kernel.CreateMutexW.argtypes = [ctypes.c_void_p, ctypes.c_int, ctypes.c_wchar_p]
    kernel.CreateMutexW.restype = ctypes.c_void_p
    kernel.CloseHandle.argtypes = [ctypes.c_void_p]
    helper = private.parent / "dist" / "山河拾光分类" / "山河拾光分类.exe"
    token = hashlib.sha256(os.fsencode(str(helper).casefold())).hexdigest()[:24]
    handles = []
    try:
        for part in ("ShanheShiguangM1", "ShanheJourneys", "ShanheShiguangReview",
                     "ShanheLandscapes-" + token):
            ctypes.set_last_error(0)
            handle = kernel.CreateMutexW(None, False, "Local\\" + part)
            exists = ctypes.get_last_error() == 183
            if handle:
                handles.append(handle)
            if not handle or exists:
                raise _Busy()
        # The standalone classifier holds only this lock. Probe the existing lock file without
        # creating it.
        lock = private / "m4" / "landscapes.lock"
        if _exists(lock):
            import msvcrt
            backup._file(lock)
            try:
                with lock.open("r+b") as stream:
                    msvcrt.locking(stream.fileno(), msvcrt.LK_NBLCK, 1)
            except OSError as exc:
                raise _Busy() from exc
        yield
    finally:
        for handle in reversed(handles):
            kernel.CloseHandle(handle)


def _rollback(private, active, note):
    """Recover interrupted switches under lock using actual directory identities. Never guess, overwrite
    or delete data.

    持锁处理断电窗口。只按真实目录身份回退，绝不猜测、覆盖或删除资料。"""
    stage, previous, finished = _paths(private, note["token"])
    _require(_request(private, active) == note and not _exists(finished))
    if _exists(previous):
        _require(_identity(previous) == note["old"])
        if _exists(private):
            _require(_identity(private) == note["staged"] and not _exists(stage))
            _rename(private, stage)
        _rename(previous, private)
    _require(_identity(private) == note["old"])
    _rename(active, finished)


def _activate(private, pending, active, note):
    stage, previous, finished = _paths(private, note["token"])
    _require(_request(private, pending) == note and not _exists(previous) and not _exists(finished))
    _require(_identity(private) == note["old"] and _identity(stage) == note["staged"])
    backup._require_edition(private, note)
    backup._require_edition(stage, note)
    _require(_fingerprint(stage) == note["fingerprint"])
    _require(_identity(private) == note["old"] and _identity(stage) == note["staged"])
    _rename(pending, active)
    try:
        _rename(private, previous)
        _rename(stage, private)
        _require(_identity(previous) == note["old"] and _identity(private) == note["staged"])
        _rename(active, finished)
    except Exception:
        _rollback(private, active, note)
        return "未能切换，已保留原图库。恢复副本未删除。"
    notice = ("收录原片自动保存已开启，每日备份已关闭。" if "references" in note
              else "自动接收、原片自动保存和自动备份均已关闭。")
    return f"已切换至恢复副本。原图库完整保存在 {previous}。{notice}"


def apply_pending(private, confirm):
    """Call under the main startup lock. If recovery remains unresolved, refuse to create or open an
    ambiguous library."""
    private = _base(private)
    pending = private.with_name(_PENDING)
    active = private.with_name(_ACTIVE)
    if _exists(active):
        try:
            with _locks(private):
                _rollback(private, active, _request(private, active))
        except Exception as exc:
            raise ValueError(_INTERRUPTED) from exc
        return "检测到上次切换中断，已恢复原图库。恢复副本保留在项目目录中。"
    if not _exists(pending):
        return ""
    try:
        note = _request(private, pending)
        stage, previous, finished = _paths(private, note["token"])
        _require(_identity(private) == note["old"] and _identity(stage) == note["staged"])
        _require(not _exists(finished) and not _exists(previous))
        notice = "自动接收、自动保存和自动备份保持关闭。"
        if "references" in note:
            notice = ("收录原片自动保存将开启，每日备份保持关闭。\n" +
                      (f"将恢复 {note['references']} 张私人参考照片。" if note["references"]
                       else "该备份不含本人参考照片，人物精选需重新设置。"))
        question = (
            f"要切换到 {note['at'][:19].replace('T', ' ')} 的备份吗？\n\n"
            f"收录 {note['selected']} 张，其中 {note['saved']} 张有独立原片，"
            f"{note['missing']} 张仍需原来源才能查看高清原片。\n"
            f"切换后将使用备份时的记录，之后的修改不会合并。{notice}\n\n"
            f"原图库将完整保留在\n{previous}\n\n"
            f"选择“否”会取消申请，继续使用原库，保留以下恢复副本\n{stage}\n\n"
            "请选择是否切换。确认后将重新核验所有文件，可能需要几分钟。")
        if confirm(question) is not True:
            _require(_request(private, pending) == note)
            _rename(pending, finished)
            return "已取消切换，继续使用原图库。恢复副本已保留。"
        with _locks(private):
            return _activate(private, pending, active, note)
    except _Busy:
        return _BUSY
    except Exception as exc:
        if _exists(active) or not _exists(private):
            raise ValueError(_INTERRUPTED) from exc
        return _UNSAFE
````

</details>

<details>
<summary><code>m7/vault.py</code></summary>

````python
"""Read M1 selections without changing them. Create managed originals only on authorized sync and leave
sources untouched."""
from contextlib import closing
import hashlib
import os
from pathlib import Path
import re
import shutil
import sqlite3
import stat
import tempfile

from m1 import trash
from m1.reader import EXT, MAX_BYTES, verify_chain


_HASH = re.compile("[0-9a-f]{64}")
_RESERVE = 64 * 1024**2
_INVALID = "原片库目录或文件异常，请检查本机资料。"
_LOW = "原片库所在磁盘空间不足。请腾出空间后继续。"


class _Stopped(Exception):
    pass


def _check(cancelled):
    if cancelled and cancelled():
        raise _Stopped


def _local(path):
    if (not path.is_absolute() or path == Path(path.anchor) or path.anchor.startswith("\\\\")
            or any(part in ("..", ".") or part.endswith((" ", ".")) or ":" in part
                   for part in path.parts[1:])):
        return False
    if os.name == "nt":
        # Exclude mapped drives, legacy phone drive letters, removable drives and device paths to
        # prevent remote reads.
        import ctypes
        return ctypes.windll.kernel32.GetDriveTypeW(path.anchor) == 3
    return True


def _private(private):
    path = Path(private)
    if not _local(path) or not stat.S_ISDIR(verify_chain(path).st_mode):
        raise ValueError(_INVALID)
    return path


def _directory(path, create=False):
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        if not create:
            return False
        # Require a verified parent. Never create a library across missing or unchecked directories.
        path.mkdir(exist_ok=True)
        info = verify_chain(path)
    if not stat.S_ISDIR(info.st_mode):
        raise ValueError(_INVALID)
    return True


def _file(path):
    info = verify_chain(path)
    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1:
        raise ValueError(_INVALID)
    return info


def _filename(path, bucket):
    if (path.suffix not in EXT or not _HASH.fullmatch(path.stem)
            or path.stem[:2] != bucket):
        raise ValueError(_INVALID)
    return path.stem


def iter_originals(private):
    """Enumerate managed directories only. Callers verify the digest again when reading."""
    root = _private(private) / "m7" / "originals"
    if not _directory(root.parent) or not _directory(root):
        return
    seen = set()
    for folder in sorted(root.iterdir()):
        if not re.fullmatch("[0-9a-f]{2}", folder.name) or not _directory(folder):
            raise ValueError(_INVALID)
        for path in sorted(folder.iterdir()):
            digest = _filename(path, folder.name)
            if digest in seen:
                raise ValueError("同一份原片出现多个受管文件，请检查本机资料。")
            _file(path)
            seen.add(digest)
            yield path, digest


def original(private, digest):
    """Locate one copy. If unavailable, let the preview layer try registered sources. Reader verifies
    contents."""
    if not isinstance(digest, str) or not _HASH.fullmatch(digest):
        return None
    try:
        folder = _private(private) / "m7" / "originals" / digest[:2]
        if _directory(folder):
            matches = [p for p in folder.iterdir() if p.stem == digest]
            if len(matches) == 1:
                path = matches[0]
                _filename(path, folder.name)
                if 0 < _file(path).st_size <= MAX_BYTES:
                    return path
    except (ValueError, OSError):
        pass
    return None


def _selected(private, need_sources, labels=None):
    home = private / "m1"
    file = home / "travel.sqlite3"
    hidden = trash.read(home)
    _file(file)
    for suffix in ("-wal", "-shm", "-journal"):
        try:
            _file(Path(str(file) + suffix))
        except FileNotFoundError:
            pass
    picks = {}
    with closing(sqlite3.connect(file.as_uri() + "?mode=ro", uri=True, timeout=3)) as db:
        db.execute("PRAGMA query_only=ON")
        db.execute("PRAGMA trusted_schema=OFF")
        db.execute("BEGIN")
        for pid, digest, size in db.execute(
                """SELECT id,hash,bytes FROM library WHERE selected=1
                   AND kind IN ('单人照','风景照') ORDER BY id"""):
            if digest in hidden:
                continue
            if (not isinstance(digest, str) or not _HASH.fullmatch(digest)
                    or not isinstance(size, int) or not 0 < size <= MAX_BYTES):
                raise ValueError("原片登记信息不完整，未猜测文件内容。")
            picks[pid] = (digest, size, [])
        if need_sources and picks:
            for pid, name, root in db.execute(
                    """SELECT l.pid,l.path,s.root FROM locations l JOIN sources s ON s.id=l.sid
                       WHERE l.state='可用' AND s.state!='离线'
                       ORDER BY (s.kind='phone') DESC,l.id"""):
                if pid in picks and isinstance(name, str) and isinstance(root, str):
                    picks[pid][2].append((name, root))
        if labels is not None:
            for pid, name in db.execute("SELECT pid,name FROM locations ORDER BY id"):
                if pid in picks and isinstance(name, str) and name:
                    # Match names and photo IDs within the window. Keep paths and digests out of the
                    # page.
                    labels.setdefault(picks[pid][0], (pid, Path(name).name[:255]))
            for pid, (digest, _, _) in picks.items():
                labels.setdefault(digest, (pid, ''))
    return {digest: (size, paths) for digest, size, paths in picks.values()}


def _inventory(private, mode, labels=None):
    picks = _selected(private, mode in ("audit", "sync"), labels)
    stored = {}
    sizes = {}
    for path, digest in iter_originals(private):
        stored[digest] = path
        sizes[digest] = _file(path).st_size
    saved = {h for h, (n, _) in picks.items() if sizes.get(h) == n}
    report = dict(selected=len(picks), saved=len(saved), stored=len(stored),
                  bytes=sum(sizes.values()), free=shutil.disk_usage(private).free,
                  required=sum(n for h, (n, _) in picks.items() if h not in saved),
                  missing=0, damaged=0, copied=0, verified=0, available=0,
                  total=len(stored) if mode == "verify" else len(picks), done=0)
    return picks, stored, saved, report


def summary(private, damaged=()):
    """Quick counts check paths and lengths only. Leave verified at zero until a full integrity check.

    快速统计只比对路径与长度，verified 始终为零，不声称做过完整性校验。"""
    picks, stored, saved, report = _inventory(_private(private), "summary")
    # Refreshing or adding photos must not mark a known bad copy as saved just because the size
    # matches.
    failed = saved.intersection(damaged)
    report["saved"] -= len(failed)
    report["required"] += sum(picks[h][0] for h in failed)
    report["damaged"] = len(stored.keys() & set(damaged))
    return report


def gaps(private, page, damaged=()):
    """List missing selected originals using the last verification results. Do not access source files
    when opening the list."""
    if type(page) is not int or not 1 <= page <= 1000000:
        raise ValueError("请核对原片清单页码。")
    labels = {}
    picks, stored, saved, _ = _inventory(_private(private), "summary", labels)
    rows = []
    for digest in picks:
        if digest in saved and digest not in damaged:
            continue
        pid, name = labels[digest]
        issue = ("未存入" if digest not in stored else
                 "校验异常" if digest in damaged else "大小不符")
        rows.append(dict(id=pid, name=name, issue=issue))
    size = 8
    page = min(page, max(1, (len(rows)+size-1)//size))
    return dict(items=rows[(page-1)*size:page*size], total=len(rows), page=page, size=size)


def _read(path, digest, size, cancelled, retain=False):
    # Stage bytes for one original at a time during sync only. Audits create no temporary files,
    # caches or indexes.
    before = _file(path)
    if not 0 < before.st_size <= MAX_BYTES or (size is not None and before.st_size != size):
        raise ValueError("大小不一致")
    result = bytearray() if retain else None
    actual = hashlib.sha256()
    with path.open("rb") as source:
        if not os.path.samestat(before, os.fstat(source.fileno())):
            raise ValueError("读取期间文件变化")
        remaining = before.st_size
        while remaining:
            _check(cancelled)
            block = source.read(min(remaining, 1024**2))
            if not block:
                raise ValueError("文件不完整")
            remaining -= len(block)
            actual.update(block)
            if retain:
                result.extend(block)
        after = _file(path)
        if (source.read(1) or not os.path.samestat(before, after)
                or before.st_mtime_ns != after.st_mtime_ns or actual.hexdigest() != digest):
            raise ValueError("文件内容不一致")
    return result


def _source(private, sources, digest, size, cancelled, retain):
    for name, root in sources:
        _check(cancelled)
        try:
            path, folder = Path(name), Path(root)
            if (path.suffix.lower() not in EXT or not _local(path) or not _local(folder)
                    or not path.is_relative_to(folder) or path.is_relative_to(private)):
                continue
            return path.suffix.lower(), _read(path, digest, size, cancelled, retain)
        except (ValueError, OSError):
            continue
    return None


def _save(private, digest, suffix, data, cancelled):
    if shutil.disk_usage(private).free < len(data) + _RESERVE:
        raise ValueError(_LOW)
    base = private / "m7"
    bucket = base / "originals" / digest[:2]
    for folder in (base, bucket.parent, bucket):
        _directory(folder, create=True)
    target = bucket / (digest + suffix)
    fd, name = tempfile.mkstemp(dir=base, prefix=".原片-", suffix=".part")
    staging = Path(name)
    try:
        with os.fdopen(fd, "wb") as stream:
            stream.write(data)
            stream.flush()
            os.fsync(stream.fileno())
        _read(staging, digest, len(data), cancelled)
        _check(cancelled)
        if not _directory(bucket) or any(p.stem == digest for p in bucket.iterdir()):
            raise ValueError("原片库已更新，请重新检查。")
        # On Windows, rename on the same volume without overwriting. On other platforms, create an
        # exclusive hard link.
        if os.name == "nt":
            staging.rename(target)
        else:
            os.link(staging, target)
    finally:
        staging.unlink(missing_ok=True)


def run(private, mode, *, progress=None, cancelled=None, incremental=False, damaged=None,
        known_damaged=()):
    """Audit selected originals, verify all managed copies, or sync only missing originals. The caller
    handles authorization and serialization. Resume by calling again without rewriting existing
    copies. Only automatic incremental runs may skip equal-size files, which do not count as verified.

    audit 核实已收录原片，verify 校验全部受管副本，sync 仅复制缺少的原片。

    调用方负责授权和串行调度。中断后重新调用即可，不重写已有副本。仅自动增量
    允许跳过已有同尺寸内容，此时它们不计入 verified。
    """
    if mode not in ("audit", "sync", "verify") or (incremental and mode != "sync"):
        raise ValueError("原片库操作无效。")
    private = _private(private)
    picks, stored, saved, report = _inventory(private, mode)
    sync = mode == "sync"
    if sync and report["required"] and report["free"] < report["required"] + _RESERVE:
        raise ValueError(_LOW)
    if progress:
        progress(report.copy())
    try:
        for digest in stored if mode == "verify" else picks:
            _check(cancelled)
            size, sources = picks.get(digest, (None, []))
            path = stored.get(digest)
            intact = False
            if path:
                try:
                    if not (incremental and digest in saved and digest not in known_damaged):
                        _read(path, digest, size, cancelled)
                        report["verified"] += 1
                    intact = True
                except (ValueError, OSError):
                    report["damaged"] += 1
                    if damaged is not None:
                        damaged.add(digest)
                    if digest in saved:
                        report["saved"] -= 1
                        report["required"] += size
            if intact:
                report["available"] += int(digest in picks)
            elif mode != "verify":
                # Preserve existing corrupt copies. Resynchronization never authorizes an overwrite.
                found = _source(private, sources, digest, size, cancelled, sync and not path)
                if found is None:
                    report["missing"] += 1
                else:
                    report["available"] += 1
                    if sync and not path:
                        _save(private, digest, *found, cancelled)
                        report["saved"] += 1
                        report["stored"] += 1
                        report["bytes"] += size
                        report["required"] -= size
                        report["copied"] += 1
                        report["verified"] += 1
            report["done"] += 1
            if progress:
                progress(report.copy())
    except _Stopped:
        report["cancelled"] = True
    else:
        if mode == "verify":
            report["missing"] = len(picks.keys() - stored.keys())
    report["free"] = shutil.disk_usage(private).free
    return report
````

</details>
