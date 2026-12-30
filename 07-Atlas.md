# Map, albums and landscape topics · 地图、相册与风景图鉴

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m3/__init__.py</code></summary>

````python
"""Shanhe Shiguang travel map of China."""
__version__ = "0.4.0"
````

</details>

<details>
<summary><code>m3/albums.py</code></summary>

````python
"""Store map album preferences separately from both indexes, linking picks by content ID."""
from __future__ import annotations

import json
import os
import re
import stat
import tempfile

from m1.reader import verify_chain


_MAX_BYTES = 32_000_000
_DIGEST = re.compile('[a-f0-9]{64}')
_SCOPE = ('province', 'city', 'year')
_DEVICE = re.compile(
    r'(?:(?:Apple )?iPhone (?:\d{1,2}|X[RS]?|SE)(?: Pro Max| Pro| Plus| mini| Max)?'
    r'|(?:HUAWEI |HONOR )?[A-Z]{3,4}-[A-Z]{1,3}\d{1,3}[A-Z]?'
    r'|(?:HUAWEI |HONOR )(?:Mate |Pura |P|nova )?\d{1,3}(?: Pro\+?| Plus| Ultra)?'
    r'|(?:SAMSUNG )?SM-[A-Z]\d{3,4}[A-Z]{0,2}'
    r'|(?:Canon EOS |NIKON |SONY |ILCE-|FUJIFILM |Pixel |DJI )[A-Z0-9-]{1,10}(?: Mark [IV]+)?)',
    re.I | re.ASCII)


class AlbumError(ValueError):
    pass


def camera_info(meta):
    """Send only the recognized device model and dimensions after rotation. Omit raw EXIF."""
    model = meta.get('model')
    model = model.strip() if isinstance(model, str) else ''
    w, h = meta.get('width'), meta.get('height')
    if type(w) is not int or type(h) is not int or min(w, h) <= 0 or w*h > 64_000_000:
        w = h = 0
    elif meta.get('orientation') in (5, 6, 7, 8):
        w, h = h, w
    return dict(w=w, h=h, device=model if _DEVICE.fullmatch(model) else '')


def _note(text):
    return (isinstance(text, str) and len(text) <= 500
            and not re.search(r'[\x00-\x08\x0b\x0c\x0e-\x1f\ud800-\udfff]', text))


def _digest(value):
    return isinstance(value, str) and _DIGEST.fullmatch(value) is not None


def _attrs(attrs):
    return (isinstance(attrs, dict) and bool(attrs)
            and not (attrs.keys() - {'favorite', 'rating', 'note'})
            and type(attrs.get('favorite', False)) is bool
            and type(attrs.get('rating', 0)) is int and 0 <= attrs.get('rating', 0) <= 5
            and _note(attrs.get('note', '')))


def _scope(row):
    if not isinstance(row, dict) or any(
            not isinstance(row.get(k), str) or len(row[k]) > 120 for k in _SCOPE):
        raise AlbumError('请选择相册地区和年份。')
    province, city, year = (row[k] for k in _SCOPE)
    if ((city and not province) or (year not in ('', '时间未知')
                                   and not re.fullmatch('[0-9]{4}', year))):
        raise AlbumError('请选择相册地区和年份。')
    return province, city, year


def _scopes(photo):
    province, city = photo['province'], photo['city']
    for year in ('', (photo['captureDay'] or photo.get('confirmedTime',''))[:4] or '时间未知'):
        yield '', '', year
        if province:
            yield province, '', year
            if city:
                yield province, city, year


class Albums:
    """The caller holds the map window lock during updates. Snapshots and first visits without
    edits create no files.
    """

    def __init__(self):
        self.photos = {}
        self.albums = {}
        self.report = None

    @classmethod
    def read(cls, path):
        book = cls()
        try:
            info = verify_chain(path)
        except FileNotFoundError:
            return book
        invalid = AlbumError('相册设置文件异常，已停止写入，请先检查本机备份。')
        if not stat.S_ISREG(info.st_mode) or not 0 < info.st_size <= _MAX_BYTES:
            raise invalid
        try:
            with path.open('rb') as f:
                data = json.loads(f.read(info.st_size + 1))
            if (not isinstance(data, dict) or set(data) != {'version','photos','albums','report'}
                    or type(data['version']) is not int or data['version'] != 1
                    or not isinstance(data['photos'], dict) or not isinstance(data['albums'], list)
                    or any(not _digest(h) or not _attrs(v) for h, v in data['photos'].items())):
                raise invalid
            book.photos = data['photos']
            for row in data['albums']:
                key = _scope(row)
                if (set(row) != {*_SCOPE, 'cover', 'note'} or key in book.albums
                        or not _note(row['note'])
                        or row['cover'] is not None and not _digest(row['cover'])):
                    raise invalid
                book.albums[key] = row
            report = data['report']
            if report is not None and (not isinstance(report, list)
                                       or not all(_digest(h) for h in report)):
                raise invalid
            book.report = report
        except (ValueError, RecursionError):
            raise AlbumError(str(invalid)) from None
        return book

    def write(self, path):
        buf = json.dumps(dict(version=1, photos=self.photos, albums=list(self.albums.values()),
                              report=self.report), ensure_ascii=False, separators=(',', ':')).encode()
        if len(buf) > _MAX_BYTES:
            raise AlbumError('相册设置超过当前容量，请先备份。')
        verify_chain(path.parent.parent)
        path.parent.mkdir(exist_ok=True)
        verify_chain(path.parent)
        with tempfile.NamedTemporaryFile(dir=path.parent, delete=False, prefix='album-', suffix='.tmp') as f:
            try:
                f.write(buf)
                f.flush()
                os.fsync(f.fileno())
                f.close()
                os.replace(f.name, path)
            finally:
                f.close()
                try:
                    os.unlink(f.name)
                except FileNotFoundError:
                    pass

    def annotate(self, photo, media):
        photo.update(favorite='favorite' in media.keys() and media['favorite'] == 1,
                     rating=(media['stars'] or 0) if 'stars' in media.keys() else 0, note='')
        photo.update(self.photos.get(media['hash'], {}))

    def settings(self, photos, index):
        if not self.albums:
            return []
        # Show a cover only in its original scope. Keep the preference if a photo leaves the
        # selection or its location changes.
        visible = {}
        for p in photos:
            for key in _scopes(p):
                if key in self.albums:
                    setting = self.albums[key]
                    visible.setdefault(key, dict(setting, cover=None))
                    if setting['cover'] == index[p['id']][0]:
                        visible[key]['cover'] = p['id']
        return list(visible.values())

    def edit(self, digest, attrs):
        if not _attrs(attrs):
            raise AlbumError('请核对收藏、星级和备注，备注最多 500 字。')
        self.photos.setdefault(digest, {}).update(attrs)

    def save_scope(self, payload, photos, index):
        key = _scope(payload)
        fields = payload.keys() - set(_SCOPE)
        if not fields or fields - {'cover', 'note'} or not _note(payload.get('note', '')):
            raise AlbumError('请核对相册封面和随笔，随笔最多 500 字。')
        ids = {p['id'] for p in photos if key in _scopes(p)}
        if not ids:
            raise AlbumError('当前相册没有精选，请刷新地图。')
        row = self.albums.get(key, dict(zip(_SCOPE, key), cover=None, note=''))
        if 'cover' in fields:
            pid = payload['cover']
            if pid is not None and (type(pid) is not int or pid not in ids):
                raise AlbumError('请选择本相册内的精选作为封面。')
            row['cover'] = index[pid][0] if pid is not None else None
        if 'note' in fields:
            row['note'] = payload['note']
        if row['cover'] is None and not row['note']:
            self.albums.pop(key, None)
        else:
            self.albums[key] = row

    def changes(self, photos, index):
        first = self.report is None
        previous = set(self.report or ())
        added = [] if first else [p['id'] for p in photos if index[p['id']][0] not in previous]
        self.report = [index[p['id']][0] for p in photos]
        return dict(first=first, added=added, total=len(photos))
````

</details>

<details>
<summary><code>m3/backend.py</code></summary>

````python
"""Browse committed picks only. Route exclusion and undo through the library's single-photo
review API.
"""
from __future__ import annotations

import base64
from contextlib import closing
import ctypes
from hashlib import sha256
import io
import json
import math
import os
from pathlib import Path
import re
import sqlite3
import stat
import tempfile
import threading

import geo
from m1.reader import Reader, StopWork, jpeg, verify_chain
from m1 import rotation, trash
from m2.atlas import Atlas
from m2.backend import MANUAL, NAMES, TYPES, UNKNOWN, SPECIAL
from m2.places import regions, _SINGLE_LEVEL
from m2.grouping import _transit
from m2.candidates import file_dates, for_map
from m2.visit_time import capture_day, visit_time
from m3.albums import AlbumError, Albums, camera_info
from m1.album_review import AlbumReview, ReviewError, latest_reject
from m3 import theme_guard, theme_settings, time_notes
from m3.themes import assign_themes
from m3.terrain_context import get_relief
from m3.terrain import refine_terrain
from m3.theme_baseline import apply_baseline
from m3.hydro import load_water
from m3.landscapes import tags_for
from m3.stories import Stories, StoryError

HEX = re.compile('[0-9a-f]{64}')
PICKS = "selected=1 AND kind IN ('风景照','单人照')"
LABELS = ('province', 'city', 'area', 'spot', 'source', 'confidence')


class Problem(ValueError):
    pass


def library_running():
    """Require both the M1 mutex and a main window in this session. Minimized windows still
    count.
    """
    if os.name != 'nt':
        return False
    try:
        kernel = ctypes.WinDLL('kernel32')
        user = ctypes.WinDLL('user32')
        kernel.OpenMutexW.argtypes = (ctypes.c_ulong, ctypes.c_int, ctypes.c_wchar_p)
        kernel.OpenMutexW.restype = ctypes.c_void_p
        kernel.CloseHandle.argtypes = (ctypes.c_void_p,)
        user.FindWindowW.argtypes = (ctypes.c_wchar_p, ctypes.c_wchar_p)
        user.FindWindowW.restype = ctypes.c_void_p
        handle = kernel.OpenMutexW(0x00100000, False, r'Local\ShanheShiguangM1')
        if not handle:
            return False
        try:
            return bool(user.FindWindowW(None, '山河拾光'))
        finally:
            # Release only handles acquired by this query. Do not acquire, wait for or alter the M1
            # mutex.
            kernel.CloseHandle(handle)
    except (AttributeError, OSError):
        return False


def read_db(path):
    """Use short-lived read connections and close them even on failure. Avoid immutable mode so
    WAL changes remain visible.
    """
    if not stat.S_ISREG(verify_chain(path).st_mode):
        raise Problem('索引文件不可用。')
    db = sqlite3.connect(path.as_uri() + '?mode=ro', uri=True, isolation_level=None, timeout=2)
    try:
        db.row_factory = sqlite3.Row
        db.execute('PRAGMA query_only=ON')
        db.execute('PRAGMA trusted_schema=OFF')
        return db
    except Exception:
        db.close()
        raise


def number(x):
    return type(x) in (int, float) and math.isfinite(x)


def china(lon, lat):
    return number(lon) and number(lat) and 73 < lon < 136 and 3 < lat < 54


def city_at_coast(lon, lat, province=''):
    """Check the prefecture layer independently where provincial coastlines are simplified.
    Accept only a unique, uncontradicted city match.

    省级海岸线简化时，独立复核地级图层。仅接收显示点唯一命中且无相反证据的市。
    """
    if not china(lon,lat) or province in _SINGLE_LEVEL:
        return None
    x,y = geo._display_point(lon,lat)
    parents = {code:name for _,_,code,name in geo._index().get(100000,())
               if name not in _SINGLE_LEVEL and (not province or name==province)}
    hits = {(parent,name) for parent in parents for _,name in geo._hits(parent,x,y)}
    if len(hits)!=1:
        return None
    parent,city = next(iter(hits))
    if any(code!=parent for a,b in ((lon,lat),(x,y)) for code,_ in geo._hits(100000,a,b)):
        return None
    if any((p,name)!=(parent,city) for p in parents for _,name in geo._hits(p,lon,lat)):
        return None
    return dict(province=parents[parent], city=city, lon=x, lat=y)


def photo_place(row, media, atlas, water=None, *, terrain_root=None):
    """Prefer confirmed coordinates or raw GPS. For city-only records, let the UI place a pin
    without saving coordinates.
    """
    raw = json.loads(row['raw']) if row else {}
    lon,lat,alt = raw.get('lon'),raw.get('lat'),raw.get('alt')
    if 'meta' in media.keys():
        meta = json.loads(media['meta'])
        if raw.get('linkedGPS') and not meta.get('linkedGPS'):
            lon=lat=None
        alt = meta.get('alt',alt)
        gps = meta.get('gps')
        if isinstance(gps,list) and len(gps)==2 and china(*gps):
            lon,lat = gps
    if row and row['manual']:
        point = json.loads(row['manual'])
        # A manually confirmed region alone must not erase a valid capture point.
        if china(point.get('lon'),point.get('lat')):
            lon,lat = point['lon'],point['lat']
    elif china(lon,lat):
        point = raw.get('choice') if (lon,lat)==(raw.get('lon'),raw.get('lat')) else None
        point = point or dict(atlas.locate(lon,lat), source='GPS原始定位')
    else:
        point = (json.loads(row['auto']) if row else None) or UNKNOWN
    info = {k: point.get(k) or UNKNOWN[k] for k in LABELS}
    info.update(lon=None, lat=None, alt=alt if number(alt) else None, cityCenter=False)
    if china(lon,lat) and info['source'] in ('GPS原始定位',MANUAL):
        try:
            display = geo.locate(lon,lat)
            if not display or not display['city'] and display['province'] not in _SINGLE_LEVEL:
                refined = city_at_coast(lon,lat,info['province'])
                if refined:
                    display = refined
                    if info['source'] != MANUAL:
                        info.update(province=refined['province'],city=refined['city'],confidence='中')
        except (OSError,ValueError):
            display = None
        if display and display['province']==info['province'] and (
                not info['city'] or not display['city'] or info['city']==display['city']):
            info.update(lon=display['lon'],lat=display['lat'])
            if terrain_root and info['province']:
                info['_terrainPoint'] = (lon,lat)
                info['_relief'] = get_relief(terrain_root,lon,lat)
            # Require a precise capture or corrected point compatible with the known region. Store
            # only water clues and never query water features with display coordinates.
            # 原始拍摄点或手动纠正的精确点须与已知行政区相容。只存水体线索，绝不拿显示坐标查水系。
            if water is not None and info['province']:
                scene = water.locate(lon, lat)
                if info['source'] == MANUAL and (info['area'] or info['spot']):
                    scene.pop('scenePlace', None)
                info.update(scene)
        elif info['source']==MANUAL and info['province'] and not display:
            # Keep island, river and border captures at their true positions even outside a polygon.
            # Do not snap to the center.
            x,y = (lon,lat) if info['province'] in ('台湾省','香港特别行政区','澳门特别行政区') else geo._display_point(lon,lat)
            info.update(lon=x,lat=y)
    elif info['source']==MANUAL:
        info['cityCenter'] = bool(info['city'] or info['province'] in SPECIAL)
    return info


def confirmed_place(info, catalog):
    """Decide whether to highlight a region. Manual selections need no coordinates, but inference
    cannot substitute for raw GPS.

    可在行政区上着色的证据。人工选择不要求填坐标，推断不能替代原始定位。
    """
    province, city = info['province'], info['city']
    if province not in catalog or (city and city != province and city not in catalog[province]):
        return False
    if info['source'] == MANUAL:
        return True
    return bool(info['source'] == 'GPS原始定位' and info['lon'] is not None
                and (province in _SINGLE_LEVEL or city and city != province)
                and not _transit(info))


def location_key(photo):
    """Group named places by province, city and name. Group unnamed points on a roughly 100 m
    grid.
    """
    if not photo['province']:
        return ''
    group = [photo[k] for k in NAMES]
    if not (photo['area'] or photo['spot']):
        if photo['lon'] is None:
            return ''
        group.extend(round(photo[k], 3) for k in ('lon', 'lat'))
    return sha256(json.dumps(group, ensure_ascii=False).encode('utf8')).hexdigest()[:24]


def jpg_url(data):
    return 'data:image/jpeg;base64,' + base64.b64encode(data).decode('ascii') if data else ''


def cache(path, edge, angle=0):
    """Accept only app-generated thumbnails. Reject linked directories, unexpected dimensions and
    files with location metadata.
    """
    from PIL import Image
    try:
        info = verify_chain(path)
        if not stat.S_ISREG(info.st_mode) or not 0 < info.st_size <= (512_000 if edge == 312 else 4_000_000):
            return ''
        with path.open('rb') as f:
            data = f.read(info.st_size + 1)
        if len(data) != info.st_size:
            return ''
        with Image.open(io.BytesIO(data), formats=['JPEG']) as im:
            if max(im.size) > edge:
                return ''
            if any(k not in ('jfif', 'jfif_version', 'jfif_unit', 'jfif_density', 'dpi') for k in im.info):
                im.info.clear()
                data = jpeg(im, edge, 87)
        return jpg_url(rotation.render(data,angle,edge))
    except (OSError, ValueError, Image.DecompressionBombError):
        return ''


class Backend:
    def __init__(self, private):
        base = Path(private).absolute()
        self.media = base / 'm1'
        self.m1 = self.media / 'travel.sqlite3'
        self.m2 = base / 'm2' / 'journeys.sqlite3'
        self.prefs = base / 'm3' / 'covers.json'
        self.album_file = base / 'm4' / 'albums.json'
        self.story_file = base / 'm4' / 'stories.json'
        self.theme_file = base / 'm4' / 'themes.json'
        self.time_file = base / 'm4' / time_notes.FILE
        self.review = AlbumReview(self.media)
        self.editor = None
        self.restore_ticket = None
        self.lock = threading.RLock()
        self.preview_lock = threading.Lock()
        self.stopped = threading.Event()
        self.atlas = Atlas(base.parent)
        self.water = load_water(base.parent)
        self.terrain_root = base.parent
        self.friend = (base/'m9'/'profile.json').is_file()
        self.regions = regions()
        self.revision = 0
        self.ids = {}
        self.index = {}
        self.hidden = frozenset()
        self.selected_digests = frozenset()
        self.points = {}
        self.last = None

    def close(self):
        self.stopped.set()
        with self.lock:
            if self.editor:
                self.editor.close()

    def _receiving(self):
        """Follow M1's batch accounting. Query the index without listing source files or
        triggering scans.
        """
        status = dict(watching=False, processed=0, expected=0, state='', errors=0)
        try:
            with closing(read_db(self.m1)) as db:
                db.execute('BEGIN')
                if db.execute("SELECT 1 FROM sqlite_master WHERE type='table' AND name='jobs'").fetchone():
                    job = db.execute('SELECT state,errors FROM jobs ORDER BY id DESC LIMIT 1').fetchone()
                    if job and job['state'] in ('扫描中', '处理中', '已暂停', '已完成', '已取消', '等待重连', '有失败'):
                        status.update(state=job['state'], errors=max(0, int(job['errors'] or 0)))
                src = db.execute("""SELECT id,root FROM sources WHERE kind='cloud'
                                    ORDER BY id LIMIT 1""").fetchone()
                if src:
                    watch = 'watch_' + str(src['id'])
                    cfg = dict(db.execute("SELECT k,v FROM settings WHERE k IN ('incoming',?)", (watch,)))
                    status['watching'] = cfg.get(watch) == '1'
                    incoming = json.loads(cfg.get('incoming', '{}'))
                    folder, expected = incoming['folder'], incoming['expected']
                    root = Path(src['root'])
                    if (isinstance(folder, str) and folder not in ('', '.', '..')
                            and Path(folder).name == folder and (root / folder).parent == root
                            and type(expected) is int and 0 < expected <= 1_000_000):
                        prefix = os.path.normcase(os.path.normpath(root / folder)) + os.sep
                        count = db.execute("""SELECT count(*) FROM locations WHERE sid=?
                              AND substr(locator,1,?)=? AND state='可用'""",
                                           (src['id'], len(prefix), prefix)).fetchone()[0]
                        status.update(processed=count, expected=expected)
        except (OSError, sqlite3.Error, KeyError, TypeError, ValueError, OverflowError):
            # Keep known values for missing files, old indexes or unregistered sources. An unknown
            # count does not mean completion.
            pass
        return dict(status, running=library_running())

    def _preferences(self):
        try:
            info = verify_chain(self.prefs)
        except FileNotFoundError:
            return {}
        if not stat.S_ISREG(info.st_mode) or info.st_size > 12_000_000:
            raise Problem('地点封面设置异常，请先检查。')
        try:
            result = json.loads(self.prefs.read_text(encoding='utf8'))
            if (isinstance(result, dict) and
                    all(re.fullmatch('[0-9a-f]{24}', k) and isinstance(v, str) and HEX.fullmatch(v)
                        for k, v in result.items())):
                return result
        except ValueError:
            pass
        raise Problem('地点封面设置异常，请先检查。')

    def _save(self, selected):
        directory = self.prefs.parent
        directory.mkdir(exist_ok=True)
        verify_chain(directory)
        buf = json.dumps(selected, separators=(',', ':')).encode()
        if len(buf) > 12_000_000:
            raise Problem('地点封面数量超过当前容量。')
        # Atomically replace a separate temporary file without modifying M1 or M2.
        with tempfile.NamedTemporaryFile(dir=directory, delete=False, prefix='covers-', suffix='.tmp') as f:
            tmp = Path(f.name)
            try:
                f.write(buf)
                f.flush()
                os.fsync(f.fileno())
                f.close()
                tmp.replace(self.prefs)
            finally:
                f.close()
                tmp.unlink(missing_ok=True)

    def hidden_photos(self):
        """Keep display state separate from library decisions. Never show everything when the
        manifest is invalid.
        """
        try:
            return frozenset(trash.read(self.media))
        except (OSError, ValueError, RecursionError) as exc:
            raise Problem('回收站记录暂时无法读取，请检查照片库后刷新。') from exc

    def _check_visibility(self):
        if self.hidden != self.hidden_photos():
            raise Problem('回收站已更新，请刷新地图后再试。')

    def _journeys(self, notices, hidden=frozenset()):
        links, trips = {}, {}
        self.home_provinces=[]
        if not self.m2.is_file():
            return links, trips
        with closing(read_db(self.m2)) as db:
            if db.execute('PRAGMA user_version').fetchone()[0] != 1:
                raise Problem('请使用与行程库匹配的地图版本。')
            db.execute('BEGIN')
            config=db.execute("SELECT v FROM settings WHERE k='home'").fetchone()
            if config:
                self.home_provinces=json.loads(config[0])
            for r in db.execute('SELECT id,fields FROM trips WHERE archived_into IS NULL'):
                src = json.loads(r['fields'])
                # Suggestions, inferred locations, historical hints, archives, plans and unvisited
                # places cannot establish a visit.
                # 自动建议、地点推断、历史线索、归档、未到访或计划都不是到访凭据。
                if (src.get('counted') is not True or src.get('kind') not in TYPES[:-2]
                        or src.get('province') not in self.regions):
                    continue
                t = {k: src.get(k) or '' for k in ('name', 'start', 'end', 'kind', *NAMES)}
                t.update(id=r['id'], important=src.get('important') is True, cover=src.get('cover'))
                if 'manualWhen' in src:
                    t['manualWhen'] = src['manualWhen']
                trips[t['id']] = t
            times = {tid: [] for tid in trips}
            for row in db.execute("""SELECT i.*,m.trip FROM images i
                                     LEFT JOIN members m ON i.id=m.pid ORDER BY i.id"""):
                links[row['hash']] = row
                if row['visible'] and row['trip'] in times and row['hash'] not in hidden:
                    times[row['trip']].append(row['taken'])
            db.rollback()
        # Use the same committed membership snapshot as the trip view. Filtering the map to picks
        # does not change visit dates.
        for tid, t in trips.items():
            t.update(visit_time(times[tid], t))
            t.pop('manualWhen', None)
        return links, trips

    def _snapshot(self, *, rejected=None, restored=False):
        notices = []
        hidden = self.hidden_photos()
        links, trips = self._journeys(notices, hidden)
        dates={}
        suggestions = {}
        restore_ticket=None
        groups=set()
        if self.m1.is_file():
            with closing(read_db(self.m1)) as db:
                db.execute('BEGIN')
                if self.friend:
                    from m9.library import group_keys
                    groups=group_keys(db)
                columns = {r[1] for r in db.execute('PRAGMA table_info(library)')}
                extras = ''.join(',' + k for k in ('favorite', 'stars') if k in columns)
                rows = db.execute(f"""SELECT hash,taken,score,kind,meta{extras} FROM library
                                      WHERE {PICKS} ORDER BY id""").fetchall()
                # Read selections and themes in one read-only transaction. Fall back to existing
                # gallery rules for missing legacy tables.
                fields = {r[1] for r in db.execute('PRAGMA table_info(travel_themes)')}
                if {'digest', 'theme', 'detail'} <= fields:
                    suggestions = {h: (theme, detail) for h, theme, detail in db.execute(
                        'SELECT digest,theme,detail FROM travel_themes')}
                restore_ticket = latest_reject(db)
                # Resume history only on first open or explicit undo. Refreshing must never redirect
                # a button to another photo.
                if rejected is not None:
                    if restore_ticket and restore_ticket[1] != rejected:
                        restore_ticket = None
                elif self.last is not None and not restored and restore_ticket != self.restore_ticket:
                    restore_ticket = None
                if any(not r['taken'] for r in rows):
                    dates=file_dates(db)
        else:
            notices.append('照片库暂不可用，仅显示行程库上次同步的精选。')
            rows = [r for r in links.values() if r['visible'] and r['selected']
                    and r['kind'] in ('风景照', '单人照')]

        photos, index, covers, trip_covers, points = [], {}, {}, {}, {}
        rotations = rotation.current(self.media)
        pending = 0
        try:
            selected = self._preferences()
        except (Problem, OSError):
            notices.append('地点封面设置不可用，暂时使用自动封面。')
            selected = {}
        try:
            albums = Albums.read(self.album_file)
        except (ValueError, OSError):
            notices.append('旅行相册设置不可用，暂时显示默认值。请检查本机备份。')
            albums = Albums()
        for media in rows:
            digest = media['hash']
            if not isinstance(digest, str) or not HEX.fullmatch(digest):
                raise Problem('照片库中的内容标识异常，请先核对。')
            pid = self.ids.setdefault(digest, len(self.ids) + 1)
            if pid in index:
                continue
            row = links.get(digest)
            fresh = not row or not row['visible'] or not row['selected']
            pending += int(fresh)
            tid = row['trip'] if row and row['trip'] in trips else ''
            if tid and trips[tid]['cover'] == row['id']:
                trip_covers[tid] = pid
            # Reuse results keyed by content and three kinds of M2 location evidence. Cache only
            # picks still visible.
            location_row = row if row and (row['visible'] or row['manual']) else None
            fields = ((location_row['raw'], location_row['manual'], location_row['auto'],
                       media['meta'] if 'meta' in media.keys() else None)
                      if location_row else (media['meta'],))
            evidence = (digest, *fields)
            if evidence in self.points:
                points[evidence] = self.points[evidence]
            else:
                point = photo_place(location_row, media, self.atlas, self.water, terrain_root=self.terrain_root)
                metadata=json.loads(media['meta']) if 'meta' in media.keys() else {}
                point.update(camera_info(metadata))
                if metadata.get('linkedTime'):
                    point['linkedTime']=True
                if metadata.get('linkedGPS') and point['source']!=MANUAL:
                    point['linkedGPS']=True
                points[evidence] = point
            p = dict(points[evidence])
            albums.annotate(p, media)
            if digest in rotations:
                p['rotation'] = rotations[digest]
                if p['rotation'] in (90,270):
                    p['w'], p['h'] = p['h'], p['w']
            # Recheck membership and inclusion in statistics on every pass. Both can change
            # independently of cached coordinates.
            excluded = row and row['trip'] and not tid
            p['lightsPlace'] = not excluded and confirmed_place(p, self.regions)
            p.update(id=pid, kind=media['kind'], score=media['score'], taken=media['taken'] or '',
                     captureDay=capture_day(media['taken']), trip=tid, pending=fresh)
            if self.friend:
                p['group'] = media['kind']=='单人照' and digest in groups
            p['key'] = key = location_key(p)
            if key and selected.get(key) == digest:
                covers[key] = pid
            index[pid] = (digest, key)
            photos.append(p)
        for tid, t in trips.items():
            t['cover'] = trip_covers.get(tid)
        try:
            times = time_notes.read(self.time_file)
        except (OSError, ValueError):
            notices.append('时间核对记录不可用，已保留原文件。')
            times = {}
        time_notes.prepare(photos,index,times,dates)
        photos.sort(key=lambda p: (p.get('confirmedTime') or p['taken'], p['id']), reverse=True)
        visits = sorted(trips.values(), key=lambda t: (t['visitLast'], t['lastPhotoDay'], t['id']), reverse=True)
        try:
            stories = Stories.read(self.story_file)
        except (ValueError, OSError):
            notices.append('旅行故事设置不可用，暂时按地点和拍摄日分组。请检查本机备份。')
            stories = Stories()
        settings_error = False
        try:
            manual_themes = theme_settings.read(self.theme_file)
        except (ValueError, OSError, RecursionError):
            settings_error = True
            notices.append('图鉴主类设置不可用，暂时使用自动判断。')
            manual_themes = {}
        try:
            lights = theme_settings.read_lights(self.theme_file, manual_themes)
        except (ValueError, OSError, RecursionError):
            settings_error = True
            notices.append('人工光影记录暂不可用，已保留主类。请检查本机备份。')
            lights = {}
        try:
            fixed = (theme_guard.active(self.theme_file.parent) if settings_error
                     else theme_guard.active(self.theme_file.parent,manual_themes,lights))
        except (ValueError, OSError, RecursionError) as exc:
            raise Problem('图鉴定版记录无法核对，请检查本机备份。') from exc
        free = []
        for p in photos:
            item = fixed.get(index[p['id']][0])
            if item:
                theme_guard.restore(p,item)
            else:
                free.append(p)
        tags, landscape_pending = tags_for(self.media.parent, index, free) if free else ({},0)
        for p in free:
            p['tags'] = tags.get(p['id'], [])
        assign_themes(photos,
                      {pid:manual_themes[h] for pid,(h,_) in index.items() if h in manual_themes},
                      {pid:suggestions[h] for pid,(h,_) in index.items() if h in suggestions},
                      manual_lights={pid:lights[h] for pid,(h,_) in index.items() if h in lights})
        try:
            apply_baseline(self.theme_file.parent, free, index)
        except (ValueError, OSError, RecursionError):
            notices.append('原图鉴保护记录暂不可用，保留人工指定并使用当前自动判断。')
        refine_terrain(photos)
        try:
            corrections = time_notes.read(self.time_file.with_name(time_notes.CORRECTIONS))
        except (OSError, ValueError):
            notices.append('时间校正记录不可用，已保留原文件。')
        else:
            time_notes.apply_corrections(photos, index, corrections)
        for p in photos:
            p.pop('waterContext', None)
        # Run the existing date and theme logic on all selected photos so removing one does not alter
        # its peers' themes.
        # 所有已收录照片完整经过原有时间与图鉴流程，避免挪走一张后影响同组题材。
        # Filter removals only from the output. Keep the database, locked classifications, manual
        # covers and story files intact.
        selected_digests = frozenset(h for h, _ in index.values())
        if hidden:
            index = {pid: pair for pid, pair in index.items() if pair[0] not in hidden}
            photos = [p for p in photos if p['id'] in index]
            for p in photos:
                if 'timeTargets' in p:
                    p['timeTargets'] = [i for i in p['timeTargets'] if i in index]
            pending = sum(p['pending'] for p in photos)
            covers = {k: pid for k, pid in covers.items() if pid in index}
            for t in visits:
                if t.get('cover') not in index:
                    t['cover'] = None
            if restore_ticket and restore_ticket[1] in hidden:
                restore_ticket = None
        suggested = for_map(links, self.home_provinces, [dict(t,counted=True) for t in visits],
                            {h:i for i,(h,_) in index.items()}, dates)
        self.restore_ticket = restore_ticket
        result = dict(photos=photos, trips=visits, suggestions=suggested, pending=pending, covers=covers,
                      albumSettings=albums.settings(photos, index), notice=' '.join(notices),
                      landscapePending=landscape_pending, canRestorePhoto=bool(restore_ticket), **stories.view(photos, index))
        if self.friend:
            result['friend']=True
        self.index, self.points = index, points
        self.selected_digests = selected_digests
        if result != self.last or hidden != self.hidden:
            self.hidden = hidden
            self.last = result
            self.revision += 1
        return dict(result, revision=self.revision)

    def _photo(self, pid):
        if type(pid) is not int or pid not in self.index:
            raise Problem('照片已变动，请刷新地图。')
        return self.index[pid]

    def _edit_photo(self, action, payload):
        from m1.photo_editor import PhotoEditor
        fields = {'id', 'field', 'revision'}
        if action == 'photoSave':
            fields.update(('token', 'value'))
        if set(payload) != fields or type(payload['revision']) is not int or payload['revision'] != self.revision:
            raise Problem('照片已更新，请刷新后重试。')
        digest, _ = self._photo(payload['id'])
        if self.editor is None:
            self.editor = PhotoEditor(self.media.parent)
        if action == 'photoEditor':
            return self.editor.begin(digest, payload['field'])
        self.editor.save(digest, payload['token'], payload['field'], payload['value'])
        return self._snapshot()

    def _photo_action(self, action, payload):
        if not self.m1.is_file():
            raise Problem('请先连接照片库。')
        rejected = None
        if action == 'photoRestore':
            if payload:
                raise Problem('只能撤销最近一次不收录操作。')
            self.review.restore(self.restore_ticket)
        elif action == 'photoReject' and set(payload) == {'id'}:
            rejected, _ = self._photo(payload['id'])
            self.review.reject(rejected)
        elif action == 'themeSet' and set(payload) in ({'id','theme'}, {'id','theme','detail'}):
            digest,_ = self._photo(payload['id'])
            with closing(read_db(self.m1)) as db:
                if not db.execute(f'SELECT 1 FROM library WHERE hash=? AND {PICKS}', (digest,)).fetchone():
                    raise Problem('照片已不在精选中，请刷新。')
            choice = theme_settings.encode(payload['theme'], payload.get('detail',''))
            theme_settings.change(self.theme_file,digest,choice)
        else:
            raise Problem('请只选择一张精选照片。')
        return self._snapshot(rejected=rejected, restored=action == 'photoRestore')

    def _album(self, action, payload):
        if not self.m1.is_file():
            raise Problem('照片库暂不可用，未保存相册更改。')
        book = Albums.read(self.album_file)
        result = {}
        if action == 'albumEdit':
            digest, _ = self._photo(payload['id'])
            # Avoid rebuilding all places for one favorite. Still use the latest committed selection.
            with closing(read_db(self.m1)) as db:
                if not db.execute(f'SELECT 1 FROM library WHERE hash=? AND {PICKS}',
                                  (digest,)).fetchone():
                    raise Problem('照片已不在精选中，请刷新地图。')
            book.edit(digest, {k: v for k, v in payload.items() if k != 'id'})
        elif action == 'albumSave':
            book.save_scope(payload, self._snapshot()['photos'], self.index)
        else:
            if payload:
                raise Problem('请直接打开新增报告。')
            result = book.changes(self._snapshot()['photos'], self.index)
        book.write(self.album_file)
        return result

    def _cover(self, payload):
        key, pid = payload['key'], payload['id']
        if not isinstance(key, str) or not re.fullmatch('[0-9a-f]{24}', key):
            raise Problem('请选择一个有效地点。')
        self._snapshot()
        if not any(group == key for _, group in self.index.values()):
            raise Problem('地点已变动，请刷新地图。')
        selected = self._preferences()
        if pid is None:
            selected.pop(key, None)
        else:
            digest, group = self._photo(pid)
            if group != key:
                raise Problem('请从同一地点选择封面。')
            selected[key] = digest
        self._save(selected)
        state = self._snapshot()
        return dict(covers=state['covers'], revision=self.revision)

    def _story(self, action, payload):
        if not self.m1.is_file():
            raise Problem('照片库暂不可用，未保存故事更改。')
        # Import, reselection and location edits may invalidate old page IDs. Check membership
        # against the current snapshot.
        photos = self._snapshot()['photos']
        stories = Stories.read(self.story_file)
        stories.apply(action, payload, photos, self.index)
        stories.write(self.story_file)
        return stories.view(photos, self.index)

    def _thumbs(self, payload):
        ids = payload['ids']
        if not isinstance(ids, list) or len(ids) > 32:
            raise Problem('每次最多读取 32 张图片。')
        images = {}
        rotations = rotation.current(self.media)
        for pid in ids:
            digest, _ = self._photo(pid)
            if str(pid) not in images:
                images[str(pid)] = cache(self.media / 'thumbs' / (digest + '.jpg'), 312, rotations.get(digest))
        return dict(images=images)

    def _originals(self, digest):
        if not self.m1.is_file():
            return []
        with closing(read_db(self.m1)) as db:
            try:
                items = db.execute(f"""SELECT l.path,s.root FROM locations l JOIN sources s ON l.sid=s.id
                    JOIN (SELECT id FROM library WHERE hash=? AND {PICKS}) p ON l.pid=p.id WHERE
                    l.state='可用' AND s.state!='离线' ORDER BY (s.kind='phone') DESC,l.id LIMIT 3""", (digest,)).fetchall()
            except sqlite3.OperationalError:
                return []
        from m7.vault import original
        saved = original(self.media.parent, digest)
        result = [str(saved)] if saved else []
        for path, root in items:
            item, folder = Path(path), Path(root)
            if (item.is_absolute() and folder.is_absolute() and not item.anchor.startswith('\\\\')
                    and '..' not in item.parts and '..' not in folder.parts and folder != Path(folder.anchor)
                    and item.is_relative_to(folder)):
                result.append(path)
        return result

    def _preview(self, payload):
        with self.lock:
            self._check_visibility()
            digest, _ = self._photo(payload['id'])
        angle = rotation.current(self.media).get(digest)
        cached = cache(self.media / 'preview' / (digest + '.jpg'), 960, angle)
        if payload.get('full') is True or not cached:
            with self.preview_lock, Reader(self.stopped.is_set) as reader:
                for path in self._originals(digest):
                    try:
                        # The worker verifies the source digest, caps bytes and pixels, rotates the
                        # image and strips metadata.
                        data = reader.ask('preview', (path, digest, True), timeout=8)
                        if len(data) > 5_000_000:
                            from PIL import Image
                            with Image.open(io.BytesIO(data), formats=['JPEG']) as image:
                                data = jpeg(image, 1920, 91)
                        return dict(image=jpg_url(rotation.render(data,angle)), quality='原片预览')
                    except TimeoutError:
                        break
                    except (OSError, ValueError):
                        continue
        if cached:
            return dict(image=cached, quality='缓存预览')
        thumb = cache(self.media / 'thumbs' / (digest + '.jpg'), 312, angle)
        return dict(image=thumb, quality='缩略图' if thumb else '')

    def call(self, action, payload=None):
        try:
            if self.stopped.is_set():
                raise Problem('窗口已关闭。')
            if payload is None:
                payload = {}
            if not isinstance(payload, dict) or not isinstance(action, str):
                raise Problem('参数格式无效。')
            if action == 'preview':
                result = self._preview(payload)
            elif action == 'receiving':
                result = self._receiving()
            else:
                with self.lock:
                    if action != 'snapshot':
                        self._check_visibility()
                    if action == 'snapshot':
                        result = self._snapshot()
                    elif action == 'cover':
                        result = self._cover(payload)
                    elif action in ('photoEditor','photoSave'):
                        result = self._edit_photo(action, payload)
                    elif action in ('themeSet','photoReject','photoRestore'):
                        result = self._photo_action(action,payload)
                    elif action in ('albumEdit', 'albumSave', 'albumReport'):
                        result = self._album(action, payload)
                    elif action in ('storySave', 'storyMerge', 'storySplit', 'storyUndo'):
                        result = self._story(action, payload)
                    elif action == 'thumbs':
                        result = self._thumbs(payload)
                    else:
                        raise Problem('不支持该操作。')
            return dict(ok=True, **result)
        except (Problem, AlbumError, StoryError, ReviewError) as exc:
            return dict(ok=False, error=str(exc))
        except (KeyError, ValueError, TypeError, OverflowError):
            return dict(ok=False, error='请检查所选照片、地点和本机索引。')
        except (OSError, sqlite3.Error, StopWork):
            return dict(ok=False, error='暂时无法读取照片或保存设置，请稍后刷新。')
        except Exception:
            return dict(ok=False, error='地图数据暂时不可用，请检查本机项目。')
````

</details>

<details>
<summary><code>m3/folk_context.py</code></summary>

````python
"""Use independent framing cues to distinguish cultural close-ups from wide landscapes with
foreground prayer flags.
"""
from . import theme_signals
from .themes import LAND, MOUNTAIN, WATER

GROUPS = ('stone','detail','mountain','water','land','other')
FILE = 'folk-context.npz'
CACHE = 'folk_context.json'
SHA = 'b80c38110d487e1aeae6a5925a335d2885ec7f82d9cf43a566b7bfcdfd3b0aa5'
RULE = 'folk-context-1-' + SHA
scores = theme_signals.scores


def data(folder):
    return theme_signals._data(folder,FILE,SHA)


def vectors(buf):
    return theme_signals._vectors(buf,GROUPS)


def read(path, stamp):
    return theme_signals._read(path,stamp,RULE,GROUPS)


def composition(subject, framing, scene, raw):
    """Return cultural cues and any independently supported landscape. Compare near and far views
    only for stationary cultural objects.
    """
    if subject and subject not in ('经幡','转经筒','经文石'):
        return subject,''
    if not framing:
        return subject,''
    stone,detail,mountain,water,land,other,_ = framing
    # Painted prayer stones in close-up must clearly outscore road signs, ordinary inscriptions and
    # casual stone piles.
    if not subject and stone>=290 and stone>=max(detail+12,other+18):
        subject='经文石'
    if not subject:
        return '',''
    # Prayer flags do not rule out a scenic background. Wide framing and general scene cues must
    # independently support the same landscape.
    # 有经幡并不能否定背景。全景构图与通用场景必须独立支持同一种风景。
    # Compare framing scores only within a single photo. They are not probabilities.
    def support(key, labels):
        value=scene.get(key,0)
        return (value>=238 and value>=max(scene.get(k,0) for k in ('peak','water','land'))-4
                or value>=225 and any(t in raw for t in labels))

    subject_score=max(stone,detail,other)
    if (water>=265 and water>=max(subject_score+12,mountain+6,land+6)
            and support('water',('湖泊河流','海洋海岸'))):
        return subject,WATER
    if (mountain>=275 and mountain>=max(subject_score+12,water+6,land+6)
            and support('peak',('山川峡谷','雪山冰川'))):
        return subject,MOUNTAIN
    if (land>=265 and land>=max(subject_score+12,mountain+6,water+6)
            and support('land',('草原森林','花海田园','沙漠戈壁'))):
        return subject,LAND
    if subject=='经文石' and stone<max(mountain,water,land)+12:
        return '',''
    return subject,''
````

</details>

<details>
<summary><code>m3/folk_signals.py</code></summary>

````python
"""Independent evidence for folk events, local traditions and highway markers in the general
scene model format.
"""
from . import theme_signals
from .themes import ROAD_MARKER

GROUPS = ('flags','wheel','parade','show','marker','land','building','display','ordinary','night')
FILE = 'folk-scenes.npz'
CACHE = 'folk_signals.json'
SHA = 'd8568d50140edf31e7a8d4d446093b0e3c3be725b29f28d172deac4d1c47cf92'
RULE = 'folk-1-' + SHA

def flag_evidence(image):
    """Check central coverage to exclude distant stripes or those along the lower edge. Color
    alone cannot identify a folk scene.
    """
    import numpy as np
    with image.resize((160,160)) as small, small.convert('RGB') as rgb:
        r,g,b = np.asarray(rgb,dtype=np.int16).transpose(2,0,1)
    red = (r>75) & (r-g>32) & (r-b>26)
    yellow = (r>110) & (g>75) & (r-b>55) & (g-b>19)
    warm = red | yellow
    return int(red.sum()>=80 and yellow.sum()>=50 and warm[24:136,20:140].sum()>=150
               and warm[:115,:].sum()>=60)


def scores(matrix, encoded, image):
    values = theme_signals.scores(matrix,encoded,image)
    return values + [flag_evidence(image) if values[0]>=295 else 0]


def identify(values, scene, raw):
    """Add only dominant themes supported by the image. National highway signs also need road
    evidence.
    """
    if not isinstance(values,list) or len(values)!=len(GROUPS)+2:
        return ''
    ranked = sorted(zip(GROUPS,values),key=lambda x:x[1],reverse=True)
    (key,peak),(_,runner) = ranked[:2]
    gap = peak-runner
    if key=='flags' and peak>=295 and gap>=10 and values[-1]==1:
        if scene.get('transit',0)<260:
            return '经幡'
    # An isolated stele can resemble a prayer wheel. Require a clear margin over both architecture
    # and exhibit scores.
    if key=='wheel' and peak>=310 and gap>=8 and peak-max(values[6:8])>=45:
        return '转经筒'
    if key=='parade' and peak>=285 and gap>=16:
        return '民俗表演'
    if key=='show' and peak>=265 and gap>=16 and 20<=values[-2]<=90:
        return '民俗火艺'
    if key=='marker' and peak>=300 and gap>=6 and '公路旅途' in raw and scene.get('road',0)>=240:
        return ROAD_MARKER
    return ''


def data(folder):
    return theme_signals._data(folder, FILE, SHA)


def vectors(buf):
    return theme_signals._vectors(buf, GROUPS)


def read(path, stamp):
    items = theme_signals._read(path, stamp, RULE, (*GROUPS,'fabric'))
    return {h:item for h,item in items.items() if 0<=item[1][-2]<=255 and item[1][-1] in (0,1)}
````

</details>

<details>
<summary><code>m3/geometry.py</code></summary>

````python
"""M3 local test map. Read only two verified offline layers without accessing photos or
databases.
"""
from __future__ import annotations

import hashlib
import json
import re
from functools import lru_cache
from pathlib import Path

import geo


def _short(name: str) -> str:
    """Use short names for labels and full names or codes for location data, associations and
    statistics.
    """
    name = re.sub(r"(维吾尔|壮族|回族)?自治区$|特别行政区$|[省市]$", "", name)
    if name.endswith("自治州"):
        name = re.sub(r"(?:蒙古族?|哈萨克|柯尔克孜|"
                      r"(?:土家|傈僳|布依|朝鲜|景颇|哈尼|[苗藏羌彝侗壮傣白回])族)+自治州$", "州", name)
    return name


def _polys(feature: dict) -> list:
    geom = feature["geometry"]
    if geom["type"] == "Polygon":
        return [geom["coordinates"]]
    if geom["type"] == "MultiPolygon":
        return geom["coordinates"]
    raise ValueError("非预期面类型")


def _inside_point(point, polys):
    """Require centers and centroids to lie strictly inside the region. Reject boundaries, holes
    and nonnumeric coordinates.

    中心和质心都须严格在本行政区内。边界、孔洞及非数值坐标不作示意点。
    """
    if not (isinstance(point, list) and len(point) == 2
            and all(type(n) in (int, float) for n in point)):
        return None
    x, y = point
    if not (-180 <= x <= 180 and -90 <= y <= 90):
        return None
    for exterior, *holes in polys:
        if geo._contains(exterior, x, y) and all(
                geo._contains(hole, x, y) is False for hole in holes):
            return point
    return None


def _region(feature: dict) -> dict:
    props = feature["properties"]
    polys = _polys(feature)
    # Outer rings define the bounding box. Preserve all islands and inner rings for even-odd
    # rendering and hit testing.
    xs, ys = zip(*(point for poly in polys for point in poly[0]))
    # Use the centroid for labels and the layer center for city pins. Neither is a capture point.
    anchor = _inside_point(props.get("centroid"), polys)
    center = _inside_point(props.get("center"), polys)
    if not (anchor or center):
        raise ValueError("行政区缺少有效中心和质心")
    return dict(code=props["adcode"], parent=props["parent"]["adcode"],
                name=props["name"], short=_short(props["name"]),
                anchor=anchor or center, center=center or anchor,
                box=[min(xs), min(ys), max(xs), max(ys)], polys=polys)


def _verified(root: Path, name: str) -> bytes:
    path = root / "geo" / name
    if path.is_symlink() or path.resolve() != path or path.stat().st_size > 5 * 1024**2:
        raise ValueError("异常图层")
    data = path.read_bytes()
    if hashlib.sha256(data).hexdigest() != geo._LAYERS[name]:
        raise ValueError("底图版本不符")
    return data


@lru_cache(maxsize=1)
def _parse(provincial: bytes, prefectural: bytes):
    """Cache only verified content. Reject stale layers even if the file path has not changed."""
    provinces, cities, jd = [], [], []
    for feature in json.loads(provincial)["features"]:
        props = feature["properties"]
        if props.get("level") == "province":
            provinces.append(_region(feature))
        elif props["adcode"] == "100000_JD":
            jd = _polys(feature)
    for feature in json.loads(prefectural)["features"]:
        props = feature["properties"]
        # Exclude municipal districts and county codes tagged as cities from the prefecture layer.
        if props.get("level") == "city" and props["adcode"] % 100 == 0:
            cities.append(_region(feature))
    codes = {p["code"] for p in provinces}
    if (len(codes) != 34 or len(provinces) != 34 or len(jd) != 10 or len(cities) != 333
            or len({c["code"] for c in cities}) != 333
            or any(c["parent"] not in codes for c in cities)):
        raise ValueError("验证图层结构异常")
    return provinces, cities, jd, codes


def layers(root: Path, level: str = "all", parent: int | None = None) -> dict:
    """Serialize read-only map data for desktop. The national view omits city geometry and cities
    returns prefectures by province.
    """
    if level not in ("all", "national", "cities") or (
            level == "cities" and type(parent) is not int):
        return dict(ok=False, error="地图层级或省级行政代码无效。")
    try:
        root = Path(root).resolve()
        provinces, cities, jd, codes = _parse(
            _verified(root, "100000_full.json"),
            _verified(root, "100000_full_city.json"))
    except FileNotFoundError:
        return dict(ok=False, error="缺少离线底图，请检查项目 geo 目录和底图说明。")
    except (OSError, ValueError, KeyError, TypeError, IndexError, RuntimeError):
        return dict(ok=False, error="离线底图校验失败，请对照 geo/README.md 核对版本。")
    if level == "cities":
        if parent not in codes:
            return dict(ok=False, error="省级行政代码无效。")
        cities = [c for c in cities if c["parent"] == parent]
        provinces, jd = [], []
    elif level == "national":
        cities = [{k: v for k, v in c.items() if k != "polys"} for c in cities]
    return dict(ok=True, crs="GCJ-02", provinces=provinces, cities=cities, jd=jd)


def packed_layers(root: Path):
    """Check both the map and its fixed rendering copy. On failure, reparse through the original
    entry point and discard invalid layers.
    """
    import base64
    import stat
    from m1.reader import verify_chain
    try:
        root = Path(root).resolve()
        filename = root / '.local' / 'm3' / 'geometry-v1.gz'
        info = verify_chain(filename)
        if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1 or info.st_size != 1280681:
            return None
        for name in ('100000_full.json', '100000_full_city.json'):
            _verified(root, name)
        with filename.open('rb') as stream:
            compressed = stream.read(info.st_size + 1)
        if hashlib.sha256(compressed).hexdigest() == '4dddbc6382a7d1548611f127e9f68dea5a84bf7cafaa734a1651429f0d0dfcfe':
            return dict(ok=True, gzip=base64.b64encode(compressed).decode('ascii'))
    except (ValueError, OSError, RuntimeError, KeyError):
        pass
    return None
````

</details>

<details>
<summary><code>m3/hydro.py</code></summary>

````python
"""M4 offline water cues. Accept verified WGS84 capture points only, never pin coordinates."""
from collections import defaultdict
from functools import lru_cache
from hashlib import sha256
import json
from math import cos, floor, hypot, radians
import stat

from geo import _contains
from m1.reader import verify_chain

WATER_FILE = 'water-v1.json'
DIGEST = '383eca1abe5ab36a1af1cbeda34f681d4b3603b52e7e1b942af7b04c13e1e92a'
KM = 111.195


def _distance(path, x, y, scale):
    """Approximate local point-to-segment distance in kilometers, accounting for the shrinking
    length of a degree of longitude.
    """
    u, v = path[0]
    best = float('inf')
    for a, b in path[1:]:
        dx, dy = (a-u)*scale, b-v
        px, py = (x-u)*scale, y-v
        t = max(0., min(1., (px*dx+py*dy) / (dx*dx+dy*dy or 1.)))
        best = min(best, hypot(px-t*dx, py-t*dy))
        u, v = a, b
    return KM * best


def _grid(items, margin):
    grid = defaultdict(list)
    for line, details in items:
        x, y = zip(*line)
        # Allow a margin based on a minimum of roughly 65 km per degree of longitude at these
        # latitudes.
        west, east = min(x)-margin/60, max(x)+margin/60
        south, north = min(y)-margin/110, max(y)+margin/110
        row = west, east, south, north, line, details
        for i in range(floor(west), floor(east)+1):
            for j in range(floor(south), floor(north)+1):
                grid[i, j].append(row)
    return grid


def _segments(lines):
    for line in lines:
        for i in range(0, len(line)-1, 16):
            yield line[i:i+17], None


def _lakes(bodies):
    for name, ring in bodies:
        x, y = ring[0]
        twice = sum((a-x)*(d-y)-(c-x)*(b-y) for (a,b),(c,d) in zip(ring,ring[1:]))
        area = abs(twice)*.5*KM**2*cos(radians(y))
        # Buildings near small lakes often dominate the shot. Use the lake cue only at close range.
        rim = 1.0 if area >= 100 else .45 if area >= 20 else .2
        yield ring, (name, rim)


class WaterIndex:
    def __init__(self, data):
        self.lakes = _grid(_lakes(data['lakes']), 3)
        self.sea = _grid(_segments(data['coast']), 50)
        self.rivers = _grid(_segments(data['rivers']), 2)

    def locate(self, x, y):
        if not all(type(q) in (int, float) for q in (x, y)) or not (73 < x < 136 and 3 < y < 54):
            return {}
        cell = floor(x), floor(y)
        scale = cos(radians(y))

        def nearby(grid):
            for w, e, s, n, line, meta in grid.get(cell, ()):
                if w <= x <= e and s <= y <= n:
                    yield line, meta

        def nearest(grid):
            return min((_distance(line, x, y, scale) for line, _ in nearby(grid)), default=float('inf'))

        choices = []
        for ring, (name, rim) in nearby(self.lakes):
            d = 0. if _contains(ring, x, y) else _distance(ring, x, y, scale)
            if d <= 3*rim:
                choices.append((d, name, rim))
        shore = nearest(self.sea)
        if choices:
            d, name, rim = min(choices)
            # Near two types of coastal water, do not let a coarse shoreline override the image
            # result.
            # 沿海同时靠近两种水体时，不以粗略岸线覆盖图像结果。
            if d <= rim and (d == 0 or shore > max(2., d+1.)):
                result = {'waterContext': 'lake'}
                if name and sum(t[0] <= d+.15 for t in choices) == 1:
                    result['scenePlace'] = name
                return result
            if shore > 10:
                return {'waterContext': 'lakeNearby'}
        if shore > 10 and nearest(self.rivers) <= 2:
            return {'waterContext': 'river'}
        return {'waterContext': 'inland' if shore > 50 else 'coast'}


@lru_cache(maxsize=1)
def load_water(root):
    """If the layer is missing or invalid, use only image results without making network
    requests.
    """
    path = root / '.local' / 'm3' / WATER_FILE
    try:
        info = verify_chain(path)
        if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1 or not 0 < info.st_size < 8_000_000:
            return None
        with path.open('rb') as f:
            data = f.read(info.st_size+1)
        if sha256(data).hexdigest() == DIGEST:
            return WaterIndex(json.loads(data))
    except (ValueError, OSError):
        pass
    return None
````

</details>

<details>
<summary><code>m3/landscapes.py</code></summary>

````python
"""Travel album theme index. The map loads no vision models, reads no originals and writes no
cache entries.
"""
from __future__ import annotations

from hashlib import sha256
import json
from pathlib import Path
import re
import stat

from m1.reader import safe_stat, verify_chain
from . import terrain_signals, theme_signals, spark_signals, folk_signals, folk_context


LANDSCAPES = ('雪山冰川', '山川峡谷', '海洋海岸', '湖泊河流', '草原森林', '沙漠戈壁',
              '日出日落', '古镇人文', '城市风光', '公路旅途', '花海田园')
PORTRAIT = '山河与我'
RAINBOW = '彩虹'
# Check rainbows only on previews. Preserve the order of all 11 gallery vector groups and the
# existing visual cache.
RAINBOW_FILE = 'rainbow.npz'
RAINBOW_SHA = '7b66dcab82f6b4a212fb7ee4247101595bb2dadd11577fc380a6a9e0ace1c00e'
RAINBOW_RULE = 'arc-clip-1-' + RAINBOW_SHA
REVISION = 'clip-landscape-2'
WEIGHTS = {
    'clip-vision.onnx': '583fd1110a514667812fee7d684952aaf82a99b959760c8d7dca7e0ab9839299',
    'landscapes.npz': 'cdeb14c33cc28bd326f7ddf39646fc91a95adba44a1c55ef014485279c710b79',
}
MAX_CACHE = 48_000_000
MAX_PREVIEW = 4_000_000
DIGEST = re.compile('[0-9a-f]{64}')
CACHE = 'landscapes.json'
_HINTS = {
    '雪山冰川': '雪山|雪峰|冰川|冰帽',
    '山川峡谷': '山脉|山顶|山峰|雪山|峡谷|大峡|峭壁|山谷|山景|山风景|山景区',
    '海洋海岸': '海滨|海水浴场|海湾|海岸|沙滩|海滩|海边|滨海|海岛|灯塔',
    '湖泊河流': '湖畔|湖区|湿地|湖景|湖公园|湖风景|湖景区|瀑布|江畔|河畔|水库|湖$',
    '草原森林': '草原|草甸|草场|牧场|森林|林场|林海|林区|山林',
    '沙漠戈壁': '沙漠|戈壁|沙丘|雅丹|沙海',
    '日出日落': '日出|日落|落日|夕阳|朝霞|晚霞',
    '古镇人文': '古城|古镇|古村|古街|老街|长城|寺院|遗址|寺庙|博物馆|纪念馆|寺$|古塔|故宫',
    '城市风光': '天际线|城市广场|中心广场|电视塔|市民广场|商业街|步行街|都市',
    '公路旅途': '公路|国道|省道|高速|隧道|盘山路|自驾',
    '花海田园': '花田|花海|花园|樱花|油菜花|梯田|田园|农田|稻田|茶园',
}


def valid_digest(value):
    return isinstance(value, str) and DIGEST.fullmatch(value) is not None


def file_stamp(info):
    return f'{info.st_size}.{info.st_mtime_ns}.{info.st_ino}'


def rainbow_data(folder):
    """Read the optional local rainbow vocabulary only after verifying its size, type and digest."""
    try:
        path = folder / RAINBOW_FILE
        info = verify_chain(path)
        if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1 or not 0 < info.st_size < 256_000:
            return b''
        with path.open('rb') as f:
            data = f.read(info.st_size+1)
        if sha256(data).hexdigest() == RAINBOW_SHA:
            return data
    except (OSError, ValueError):
        pass
    return b''


def model_stamp(folder):
    """Check model status at startup. The separate loader verifies each file's digest when
    opening it.
    """
    h = sha256(REVISION.encode())
    try:
        verify_chain(folder)
        for name, digest in WEIGHTS.items():
            info = safe_stat(folder / name)
            if not stat.S_ISREG(info.st_mode) or not 0 < info.st_size < 100_000_000:
                return ''
            h.update((digest + file_stamp(info)).encode())
    except (OSError, ValueError):
        return ''
    return h.hexdigest()


def preview_stamp(folder, digest):
    """The caller verifies the root once and then checks each photo's files against their
    digests.
    """
    if not valid_digest(digest):
        return ''
    try:
        info = safe_stat(folder / (digest + '.jpg'))
        if (stat.S_ISREG(info.st_mode) and info.st_nlink == 1
                and 0 < info.st_size <= MAX_PREVIEW):
            return file_stamp(info)
    except OSError:
        pass
    return ''


def read_cache(base):
    path = base / 'm4' / CACHE
    try:
        info = verify_chain(path)
        if (not stat.S_ISREG(info.st_mode) or info.st_nlink != 1
                or not 0 < info.st_size <= MAX_CACHE):
            return '', {}
        with path.open('rb') as f:
            data = json.loads(f.read(info.st_size+1))
        if (not isinstance(data, dict) or data.get('rule') != REVISION
                or not valid_digest(data.get('models')) or not isinstance(data.get('items'), dict)):
            return '', {}
        def valid(entry):
            return (isinstance(entry, list) and len(entry) == 3
                    and isinstance(entry[0], str) and len(entry[0]) <= 84
                    and valid_digest(entry[1]) and isinstance(entry[2], list)
                    and len(entry[2]) <= 3 and all(t in LANDSCAPES for t in entry[2]))
        items = {h: v for h,v in data['items'].items() if valid_digest(h) and valid(v)}
        # Keep legacy triples on disk and verify rainbows separately. A fourth in-memory field
        # distinguishes unchecked photos from negative results.
        checks = data.get('rainbow')
        if data.get('rainbowRule') == RAINBOW_RULE and isinstance(checks,dict):
            for h, value in checks.items():
                if h in items and type(value) is bool:
                    items[h].append(value)
        return data['models'], items
    except (OSError, ValueError, RecursionError):
        return '', {}


def fallback(photo):
    """Without a classification, use specific place terms only. Province and city names do not
    identify the scene.
    """
    names = [str(photo.get(k) or '')[:160] for k in ('area', 'spot')]
    return [k for k, pattern in _HINTS.items() if any(re.search(pattern, s) for s in names)][:3]


def correct_water(photo, labels):
    """Refine water labels using capture points without changing the vision cache or library
    selections.
    """
    context = photo.get('waterContext')
    if photo.get('cityCenter') or not context:
        return list(labels)
    sea, lake = '海洋海岸', '湖泊河流'
    if context == 'lake':
        # Keep lakeside mountain scenes and portraits, but show only the lake among mutually
        # exclusive water labels.
        return [lake] + [t for t in labels if t not in (sea, lake)]
    if context in ('lakeNearby', 'river') and sea in labels:
        return list(dict.fromkeys(lake if t == sea else t for t in labels))
    if context == 'inland':
        return [t for t in labels if t != sea]
    return list(labels)


def tags_for(base, index, photos):
    """Return themes by current photo ID and the number pending incremental processing. Always
    respect the user's solo portrait classification.
    """
    base = Path(base).absolute()
    saved_models, cached = read_cache(base)
    current = model_stamp(base.parent / '.models')
    check_rainbow = bool(current and rainbow_data(base.parent / '.models'))
    check_signals = bool(current and theme_signals.data(base.parent / '.models'))
    evidence = theme_signals.read(base / 'm4' / theme_signals.CACHE, saved_models)
    check_terrain = bool(current and terrain_signals.data(base.parent / '.models'))
    check_sparks = bool(current and spark_signals.data(base.parent / '.models'))
    sparks = (spark_signals.read(base / 'm4' / spark_signals.CACHE, saved_models)
              if check_sparks or not current else {})
    check_folk = bool(current and folk_signals.data(base.parent / '.models'))
    folk = (folk_signals.read(base / 'm4' / folk_signals.CACHE, saved_models)
            if check_folk or not current else {})
    check_context = check_folk and bool(folk_context.data(base.parent / '.models'))
    contexts = (folk_context.read(base / 'm4' / folk_context.CACHE,saved_models)
                if check_context or not current else {})
    # An offline index alone can reuse a verified archive. When models are installed, also verify the
    # terrain vocabulary.
    terrain = (terrain_signals.read(base / 'm4' / terrain_signals.CACHE, saved_models)
               if check_terrain or not current else {})
    if current and current != saved_models:
        cached = {}
    previews = base / 'm1' / 'preview'
    try:
        ready = stat.S_ISDIR(verify_chain(previews).st_mode)
    except (OSError, ValueError):
        ready = False
    tags, pending = {}, 0
    for p in photos:
        pid = p['id']
        h = index.get(pid, ('', ''))[0]
        entry = cached.get(h)
        stamp = preview_stamp(previews, h) if ready else ''
        p.pop('_signals', None)
        p.pop('_terrain', None)
        p.pop('_foreground', None)
        p.pop('_panorama',None)
        if stamp and (not entry or stamp != entry[0]):
            pending += bool(current)
            entry = None
        scores = evidence.get(h)
        if entry and scores and scores[0] == entry[1]:
            p['_signals'] = dict(zip((*theme_signals.GROUPS,'brightness'), scores[1]))
        terrain_item = terrain.get(h)
        if entry and terrain_item and terrain_item[0] == entry[1] and (stamp or not current):
            groups = terrain_signals.GROUPS
            p['_terrain'] = dict(zip(groups,terrain_item[1]))
            if len(terrain_item[1]) > len(groups):
                p['_foreground'] = dict(zip(groups,terrain_item[1][len(groups):]))
        item = sparks.get(h)
        matched = entry and item and item[0] == entry[1] and (stamp or not current)
        local = folk.get(h)
        local_match = entry and local and local[0] == entry[1] and (stamp or not current)
        context = contexts.get(h)
        context_match = entry and context and context[0]==entry[1] and (stamp or not current)
        if stamp and entry and ((check_signals and '_signals' not in p)
                                or (check_sparks and not matched)
                                or (check_folk and not local_match)
                                or (check_context and not context_match)
                                or (check_terrain and '_terrain' not in p)
                                or (check_rainbow and len(entry)==3)):
            pending += 1
        # Apply GPS corrections after reading cached predictions so location edits take effect
        # immediately.
        raw = entry[2] if entry else fallback(p)
        labels = correct_water(p, raw)
        # GPS can correct a water name. Proximity to a lake alone cannot make water the subject.
        # GPS 可纠正水域名称，但在湖边不能凭空为画面增加水体主体。
        p['_visual'] = list(raw) if entry else []
        if entry and p.get('waterContext') and not p.get('cityCenter'):
            p['_visual'] = [t for t in labels if t != '湖泊河流' or {'海洋海岸','湖泊河流'}.intersection(raw)]
        subject = spark_signals.identify(item[1]) if matched else ''
        if local_match and not subject:
            subject = folk_signals.identify(local[1],p.get('_signals',{}),raw)
            if context_match:
                subject,panorama = folk_context.composition(subject,context[1],p.get('_signals',{}),raw)
                if panorama:
                    p['_panorama']=panorama
        if subject:
            labels.insert(0,subject)
            p['_visual'].insert(0,subject)
        if entry and len(entry)==4 and entry[3]:
            labels.insert(0,RAINBOW)
        if p.get('kind') == '单人照':
            labels.append(PORTRAIT)
        tags[pid] = labels
    return tags, pending
````

</details>

<details>
<summary><code>m3/rainbow.py</code></summary>

````python
"""Detect spectral bands in the offline classifier, then verify the surrounding scene with image
embeddings.
"""
from __future__ import annotations


RAIN = (
    'a photograph of a rainbow in the sky',
    'a scenic photograph of a beautiful rainbow after the rain',
    'a panoramic view of a rainbow arching across the sky',
    'a landscape photograph with a faint rainbow against dark clouds',
    'a photograph of a double rainbow in the sky',
    'a distant rainbow over a green field after a rainstorm',
    'a view of a rainbow over mountains',
    'a travel photograph of a rainbow above a lake',
    'a small part of a rainbow shining in the cloudy sky',
    'a photograph of the end of a rainbow on the horizon',
    'a view of a waterfall with a rainbow in the mist',
    'a traveler posing with a rainbow in the background',
    'a photograph of a rainbow over a city skyline',
    'a rainbow seen from the road after a storm',
    'a photograph of a rainbow over the ocean',
    'a pale rainbow over a wide open landscape',
)
SKY = (
    'a photograph of blue sky and white clouds',
    'a scenic photograph of a landscape after the rain',
    'a panoramic view of the sky at dusk',
    'a landscape photograph of dark clouds before a storm',
    'a photograph of an orange sunset in the sky',
    'a distant storm over a green field',
    'a view of clouds over mountains',
    'a travel photograph of the sky above a lake',
    'the sun shining through clouds in the sky',
    'a photograph of the sun setting on the horizon',
    'a view of a waterfall in the mist',
    'a traveler posing with mountains in the background',
    'a photograph of clouds over a city skyline',
    'a cloudy sky seen from the road after a storm',
    'a photograph of the sun over the ocean',
    'the northern lights over a wide open landscape',
)
OBJECTS = (
    'a photograph of a rainbow striped umbrella',
    'a view of colorful umbrellas hanging in the sky',
    'a rainbow flag waving in the wind',
    'a photograph of a multicolored balloon in the sky',
    'a photograph of a colorful arch bridge',
    'a rainbow painted on a wall',
    'a person wearing rainbow colored clothing',
    'a photograph of rainbow painted steps',
    'a photograph of multicolored prayer flags',
    'a view of a brightly colored amusement park',
    'a photograph of a colorful neon sign at night',
    'a photograph of a field of colorful flowers',
    'a colorful rainbow illustration',
    'a rainbow gradient background',
    'a photograph with a colorful lens flare',
    'a rainbow reflection on a glass window',
)
WORDS = RAIN + SKY + OBJECTS


def arc_quality(image):
    """Scan rows and columns for continuous red-green-blue transitions in the sky, including full
    and partial rainbows.
    """
    from PIL import Image, ImageFilter
    import numpy as np

    w,h = image.size
    scale = min(1,224/max(w,h))
    size = round(scale*w), round(scale*h)
    if min(size)<36:
        return 0
    small = image.resize(size, Image.Resampling.BILINEAR).filter(ImageFilter.GaussianBlur(.65))
    r,g,b = np.asarray(small,dtype=np.int16).transpose(2,0,1)
    # Measure local red-blue differences to tolerate blue clouds. Green should peak between the two
    # ends.
    rb,green = r-b, 2*g-r-b
    strength = 0
    for axis in (0,1):
        lines,mid,light = [(a.T if axis else a)[::2] for a in (rb,green,g)]
        for d in (2,4,7,11):
            if lines.shape[1] <= 4*d:
                break
            far_l,lo,c,hi,far_h = [slice(i*d,None if i==4 else (i-4)*d) for i in range(5)]
            l,r = lines[:,lo],lines[:,hi]
            slope = l-r
            hump = 2*mid[:,c]-mid[:,lo]-mid[:,hi]
            # Require a drop outside the band to exclude monotone gradients and boundaries such as
            # blue sky meeting trees.
            left, right = l-lines[:,far_l], lines[:,far_h]-r
            mask = ((np.abs(slope)>=10)&(hump>=9)&(light[:,c]>49)&
                    (np.abs(light[:,lo]-light[:,hi])<78)&
                    (((slope>0)&(left>=2)&(right>=2))|((slope<0)&(left<=-2)&(right<=-2))))
            if mask.sum()<9:
                continue
            value = np.abs(slope)+hump
            for sign in (1,-1):
                valid = mask & (sign*slope>0)
                # Keep only local peaks per row. Link each peak to the nearest one on the adjacent
                # scan line to trace a continuous band.
                # 每行仅保留局部峰值。按相邻扫描行的最近峰串起连续的色带。
                rows,cols = np.nonzero(valid & (value>=np.roll(value,1,axis=1)) &
                                      (value>np.roll(value,-1,axis=1)))
                if len(rows)<8 or len(rows)>900:
                    continue
                paths,active = [],[]
                for i,j in zip(rows.tolist(),cols.tolist()):
                    active = [p for p in active if i-p[-1][0]<=2]
                    live = [p for p in active if 0<i-p[-1][0]<=2 and abs(j-p[-1][1])<=3*(i-p[-1][0])]
                    if live:
                        target = min(live,key=lambda p:abs(j-p[-1][1])+(i-p[-1][0]))
                        target.append((i,j))
                    else:
                        paths.append([(i,j)])
                        active.append(paths[-1])
                for p in paths:
                    if len(p)<8:
                        continue
                    t,x=np.asarray(p,dtype=float).T
                    if np.ptp(x)<2.:
                        continue
                    t=2*(t-t[0])/(t[-1]-t[0])-1
                    fit=np.stack((t*t,t,np.ones_like(t)),axis=1)
                    coef=np.linalg.lstsq(fit,x,rcond=None)[0]
                    if np.mean(np.abs(x-fit@coef))>1.6:
                        continue
                    # An arc bending toward blue is strong evidence. Nearly straight cropped segments
                    # require stronger scene support.
                    # 弯向蓝侧的弧形为强证据。裁切后近似直线的小段依赖更严格的场景验证。
                    bend=sign*coef[0]
                    if len(p)>=13 and bend>=.75:
                        return 2
                    if bend>=-.4:
                        strength=1
    return strength

def vectors(blob):
    """Use private text embeddings with verified digests. Keep existing classifications if the
    optional file is missing.
    """
    if not blob:
        return None
    import io
    import numpy as np

    with np.load(io.BytesIO(blob),allow_pickle=False) as data:
        v=data['vectors']
        if (tuple(data['words'])!=WORDS or v.shape!=(len(WORDS),512)
                or not np.isfinite(v).all() or not np.allclose(np.linalg.norm(v,axis=1),1.,atol=.001)):
            raise ValueError('彩虹识别向量异常')
    return v


def matches(quality, encoded, words):
    """Take each prompt group's top three similarities. Require stronger visual support for
    partial rainbows.
    """
    if not quality:
        return False
    import numpy as np
    sim=np.einsum('ij,j->i',words,encoded)
    rain,sky,object_score=np.sort(sim.reshape(3,-1),axis=1)[:,-3:].mean(axis=1)
    if quality==2:
        return bool(rain>=.210 and rain>=max(sky-.003,object_score-.002))
    return bool(rain>=.223 and rain>=max(sky+.013,object_score+.012))
````

</details>

<details>
<summary><code>m3/spark_signals.py</code></summary>

````python
"""Offline cues for fireworks and molten iron displays. The map reads only integer scores."""
from hashlib import sha256
import io
import json
import stat

from m1.reader import verify_chain


GROUPS = ('fireworks', 'iron', 'city', 'stage', 'welding', 'fire', 'night', 'lights', 'other','heritage')
FEATURES = ('brightness', 'points', 'spread', 'gold')
PER_GROUP = 6
FILE = 'spark-scenes.npz'
CACHE = 'spark_signals.json'
SHA = '6a91a39eeb43f0953498dcfa35840c42b5a38de53b3d2aa0f9d5e60902d85f2b'
RULE = 'spark-1-' + SHA


def data(folder):
    path = folder / FILE
    try:
        info = verify_chain(path)
        if stat.S_ISREG(info.st_mode) and info.st_nlink == 1 and 0 < info.st_size < 512_000:
            with path.open('rb') as stream:
                raw = stream.read(info.st_size + 1)
            if sha256(raw).hexdigest() == SHA:
                return raw
    except (ValueError, OSError):
        pass
    return b''


def vectors(buf):
    if not buf:
        return None
    import numpy as np
    with np.load(io.BytesIO(buf), allow_pickle=False) as pack:
        matrix = pack['vectors']
        if (matrix.shape != (PER_GROUP * len(GROUPS), 512) or not np.isfinite(matrix).all()
                or not np.allclose(np.linalg.norm(matrix, axis=1), 1., atol=.001)):
            raise ValueError('烟花提示向量无效')
        return matrix


def _features(image):
    """Check the spread of local highlights on dark backgrounds. Molten iron displays also
    require enough golden sparks.
    """
    import numpy as np
    with image.resize((144, 144)) as small:
        with small.convert('RGB') as rgb:
            pixels = np.asarray(rgb, dtype=np.int16)
    # Compare four neighbors to exclude contiguous bright areas such as illuminated walls or the
    # solar disk. Ignore the outermost pixels.
    high = pixels.max(axis=2)
    center = high[2:-2, 2:-2]
    ring = high[:-4, 2:-2] + high[4:, 2:-2] + high[2:-2, :-4] + high[2:-2, 4:]
    sparks = (center >= 108) & (4 * center - ring >= 240)
    count = int(sparks.sum())
    # Use 10 × 10 cells so scattered noise or a small isolated light cannot establish a performance.
    spread = int((sparks.reshape(14, 10, 14, 10).sum(axis=(1, 3)) >= 2).sum())
    r, g, b = pixels[2:-2, 2:-2][sparks].T
    gold = int(((r > g + 8) & (g >= 45) & (g > b + 18)).sum())
    return [int(pixels.mean()), min(count, 1000), spread, 1000 * gold // max(count, 1)]


def scores(matrix, encoded, image):
    """Weight the top two of six similarities per group. Store four additional image statistics
    without photos or embeddings.
    """
    import numpy as np
    ranked = np.sort(np.einsum('ij,j->i', matrix, encoded).reshape(-1, PER_GROUP), axis=1)
    values = np.rint(650 * ranked[:, -1] + 350 * ranked[:, -2]).astype(int).tolist()
    return values + _features(image)


def _valid(values):
    return (isinstance(values, list) and len(values) == len(GROUPS) + len(FEATURES)
            and all(type(x) is int and -1000 <= x <= 1000 for x in values)
            and min(values[-4:]) >= 0 and values[-4] <= 255 and values[-2] <= 196
            and values[-3] >= 2 * values[-2])


def identify(values):
    """Return only clear lighting effects. Leave weak scores, close negative matches and scenes
    without visible sparks unclassified.
    """
    if not _valid(values):
        return ''
    fireworks, iron = values[:2]
    negative = max(values[2:len(GROUPS)])
    brightness, points, spread, gold = values[-4:]
    if brightness > 80 or points < 32 or spread < 6:
        return ''
    # Shows can also have stage lights. Relax the margin over stage lighting when both performance
    # groups score high and highlights are dense.
    stage = GROUPS.index('stage')
    if (min(fireworks,iron) >= 275 and points >= 225 and spread >= 45
            and values[stage] == negative):
        negative = max(negative - 6, *(v for k,v in enumerate(values[2:len(GROUPS)],2) if k!=stage))
    if iron >= max(238, negative + 12, fireworks + 4) and gold >= 180:
        return '打铁花'
    if fireworks >= max(240, negative + 12, iron + 4):
        return '烟花'
    return ''


def needs_detail(values):
    """Recheck the upper and central areas when stage, bridge lighting and spark scores are
    close.
    """
    if not _valid(values) or identify(values):
        return False
    positive = max(values[:2])
    brightness, points, spread, _ = values[-4:]
    return (brightness <= 80 and points >= 100 and spread >= 20 and positive >= 250
            and positive >= max(values[2:len(GROUPS)]) - 12)


def refine(values, matrix, engine, image):
    """Require agreement between the whole image and a crop. An unrelated light in a crop cannot
    introduce a new subject.

    只接纳整图和局部同时支持的候选，不把无关局部的亮灯当作新主体。
    """
    if not needs_detail(values):
        return values
    w,h = image.size
    for box in ((0,0,w,max(1,round(h*2/3))),
                (int(.15*w),int(.15*h),round(.85*w),round(.85*h))):
        with image.crop(box) as region:
            detail = scores(matrix,engine.embed(region),region)
        if (identify(detail) and max(detail[:2]) >= 270
                and min(detail[:2]) >= 240 and detail[-2] >= 25):
            return detail
    return values


def read(path, stamp):
    from .landscapes import MAX_CACHE, valid_digest
    if not valid_digest(stamp):
        return {}
    try:
        info = verify_chain(path)
        if not (stat.S_ISREG(info.st_mode) and info.st_nlink == 1 and 0 < info.st_size <= MAX_CACHE):
            return {}
        with path.open('rb') as stream:
            doc = json.loads(stream.read(info.st_size + 1))
        if (not isinstance(doc, dict) or doc.get('rule') != RULE or doc.get('models') != stamp
                or not isinstance(doc.get('items'), dict)):
            return {}
        return {h: v for h, v in doc['items'].items()
                if valid_digest(h) and isinstance(v, list) and len(v) == 2
                and valid_digest(v[0]) and _valid(v[1])}
    except (OSError, ValueError, RecursionError):
        return {}
````

</details>

<details>
<summary><code>m3/stories.py</code></summary>

````python
"""Travel stories follow the current selection. Manual edits store photo content IDs without
creating trips.
"""
from __future__ import annotations

from bisect import bisect_left, bisect_right
from collections import defaultdict
from datetime import datetime, date, timedelta
from hashlib import sha256
import json
import os
from pathlib import Path
import re
import stat
import tempfile
from uuid import uuid4

from m1.reader import verify_chain
from m2.backend import SPECIAL
from m2.grouping import GPS, _anchor, _distance
from m3.albums import _digest, _note
from m3.story_titles import assign_titles


_LIMIT = 32_000_000
_STEPS = 20
_ID = re.compile('[am][0-9a-f]{24}')
_DEFAULTS = dict(name='', favorite=False, cover=None, note='', manual=False)


class StoryError(ValueError):
    pass


def _name(value):
    return _note(value) and len(value) <= 80 and not re.search(r'[\t\r\n]', value)


def _focus(value):
    return (isinstance(value, list) and len(value) == 2
            and all(type(n) is int and 0 <= n <= 100 for n in value))


def _valid(row):
    # Legacy stories lack framing settings. Save a focal point only with its manual cover and never
    # reuse it on another photo.
    return (isinstance(row, dict) and row.keys() - {'coverFocus'} == _DEFAULTS.keys() | {'members'}
            and ('coverFocus' not in row or row['cover'] is not None and _focus(row['coverFocus']))
            and _name(row['name']) and _note(row['note'])
            and type(row['favorite']) is bool and type(row['manual']) is bool
            and isinstance(row['members'], list) and bool(row['members'])
            and all(_digest(h) for h in row['members'])
            and (row['cover'] is None or row['cover'] in row['members']))


def _check(records):
    seen = set()
    for sid, row in records.items():
        if not _ID.fullmatch(sid) or not _valid(row):
            raise StoryError('故事设置无效。')
        size = len(seen)
        seen.update(row['members'])
        if len(seen) != size + len(row['members']):
            raise StoryError('故事中出现重复照片。')


def _restore(records, previous):
    for sid, value in previous.items():
        if value is None:
            records.pop(sid, None)
        else:
            records[sid] = value


def _join_nearby(components, by_hash, clock):
    """Use capture order only to group same-day photos missing a city. Do not fill in locations
    or create visit evidence.

    同日缺市的照片仅借用拍摄序列归册，不补地点或生成到访证据。
    """
    sequences = defaultdict(list)
    for root, members in components.items():
        for h in members:
            p = by_hash[h]
            taken = (p.get('taken') or '').strip()
            if (not p['captureDay'] or p.get('confirmedTime') or len(taken) < 16
                    or p.get('timeStatus') == 'separate'):
                continue
            # Keep local clocks and different time zones separate. Filename dates cannot supply hours
            # or minutes.
            axis = p['captureDay'], datetime.fromisoformat(taken).utcoffset()
            sequences[axis].append((clock[h], h, root, city_key(p)))
    window = timedelta(hours=2)
    for sequence in sequences.values():
        sequence.sort()
        marks = [row for row in sequence if row[3]]
        times = [row[0] for row in marks]
        starts = []
        for i, (_, _, key, _) in enumerate(marks):
            starts.append(starts[-1] if i and marks[i-1][2] == key else i)
        run = None
        for now, h, _, city in sequence:
            if city:
                run = None
                continue
            p = by_hash[h]
            hint = p['province'], p['city']
            if not times:
                left = right = 0
            else:
                left = 0 if now-times[0] <= window else bisect_left(times, now-window)
                right = len(times) if times[-1]-now <= window else bisect_right(times, now+window)
            if left < right:
                run = None
                # Keep a separate story when nearby captures span two places, conflict with existing
                # clues or are far apart.
                if starts[right-1] > left:
                    continue
                pos = bisect_left(times, now, left, right)
                refs = marks[max(left, pos-1):min(right, pos+1)]
                _, near, target, location = min(refs, key=lambda r: abs(now-r[0]))
                if any(a and a != b for a, b in zip(hint, location)):
                    continue
                # A single timestamp on the hour may be a batch import default.
                if not any(hint) and not (now.minute or now.second) and times[left] == now == times[right-1]:
                    continue
                if p.get('source') == GPS and by_hash[near].get('source') == GPS:
                    distance = _distance(p, by_hash[near])
                    if distance is not None and distance > 30:
                        continue
                components[target].extend(components.pop(h))
            elif any(hint) or p.get('source') == GPS:
                run = None
            elif run is None or now - clock[run] > timedelta(minutes=90):
                # Limit unlocated sequences from the first capture. Do not chain short gaps across a
                # whole day.
                # 无地点线索的连续拍摄按首张限时，禁止接力跨越整天。
                run = h
            else:
                components[run].extend(components.pop(h))


def _components(by_hash, clock):
    """Group by trusted city and calendar date first, then handle scattered photos with actual
    capture times.
    """
    last, components = {}, {}
    for h in sorted(by_hash, key=clock.get):
        p = by_hash[h]
        day, province = p['captureDay'], p['province']
        town = province if province in SPECIAL else p['city']
        if (not day or not _anchor(p) or not town
                or town == province and province not in SPECIAL):
            components[h] = [h]
            continue
        key = province, town, day[:4]
        ordinal = clock[h].toordinal()
        if key not in last or ordinal - last[key][0] > 7:
            components[h] = []
            start = h
        else:
            start = last[key][1]
        components[start].append(h)
        last[key] = ordinal, start
    _join_nearby(components, by_hash, clock)
    return components


def _attach(group, owner, clock):
    """After a merge or split, assign new photos to the nearest grouped capture in the same city
    and session. Keep ties separate.

    合并、拆分后的新照片跟随同城同次拍摄中时间最近的已分组照片。等距时单独保留。
    """
    marks = defaultdict(set)
    for h in group:
        if h in owner:
            marks[clock[h]].add(owner[h])
    if not marks:
        return
    times = sorted(marks)
    for h in group:
        if h in owner:
            continue
        now = clock[h]
        pos = bisect_left(times, now)
        nearby = times[max(0, pos - 1):pos + 1]
        distance = min(abs(now - t) for t in nearby)
        choices = set().union(*(marks[t] for t in nearby if abs(now - t) == distance))
        if len(choices) == 1:
            owner[h] = next(iter(choices))


def city_key(p):
    province=p['province']
    if not _anchor(p):
        return None
    if province in SPECIAL:
        return province,province
    if p.get('city') and p['city']!=province:
        return province,p['city']
    return None


def _match(hint, books):
    """Prefer the same date. A match within seven days must be unique and in the same year. Weak
    clues never anchor other photos.

    同日优先。同年七日内必须唯一，弱线索永远不能当作其他照片的时间锚点。
    """
    if not hint:
        return None
    if len(hint)<10:
        found=[sid for sid,ds in books.items() if any(d.startswith(hint) for d in ds)]
    else:
        found=[sid for sid,ds in books.items() if hint in ds]
        if not found:
            day=date.fromisoformat(hint)
            found=[sid for sid,ds in books.items() if any(
                d[:4]==hint[:4] and abs((day-date.fromisoformat(d)).days)<=7 for d in ds)]
    return found[0] if len(found)==1 else None


def _undated(groups, photos, order):
    """Build dated stories before assigning undated photos. Group only photos known to share a
    city.
    """
    anchors=defaultdict(lambda:defaultdict(set))
    owners={}
    loose=[]
    for sid,group in groups.items():
        for h in group['members']:
            p=photos[h]
            city=city_key(p)
            if city and p['captureDay']:
                anchors[city][sid].add(p['captureDay'])
                owners[p['id']]=(city,sid)
            elif not p['captureDay']:
                if group['manual']:
                    # Keep manual story merges and splits.
                    continue
                loose.append((h,sid,city))
    buckets={}
    for h,sid,city in sorted(loose,key=lambda t:order[t[0]]):
        p=photos[h]
        mode=p.get('timeStatus','pending')
        if mode=='separate':
            continue
        dest=None
        if mode=='assigned':
            dest=next((owners[k][1] for k in p.get('timeTargets',[])
                       if k in owners and owners[k][0]==city),None)
            if not dest:
                p['timeStatus']='pending'
        elif mode!='defer' and city:
            dest=_match(p.get('confirmedTime') or p.get('dateHint'),anchors[city])
            if mode in ('pending','auto'):
                p['timeStatus']='auto' if dest else 'pending'
        if not dest and city:
            # Preserve year or month precision and keep these records separate from wholly undated
            # photos.
            key=city,p.get('confirmedTime','')
            dest=buckets.setdefault(key,sid)
        if not dest or dest==sid:
            continue
        old=groups[sid]
        target=groups[dest]
        if len(old['members'])==1:
            if old['favorite']:
                target['favorite']=True
            for key in ('name','cover','note'):
                if old[key] and not target[key]:
                    target[key]=old[key]
                    if key=='cover' and 'coverFocus' in old:
                        target['coverFocus']=old['coverFocus']
        target['members'].append(h)
        old['members'].remove(h)
        if not old['members']:
            del groups[sid]
    return groups


def _groups(records, photos, index):
    by_hash = {index[p['id']][0]: p for p in photos}
    order = {h: n for n, (h, _) in enumerate(index.values())}
    clock = {h: datetime.fromisoformat(p.get('confirmedTime') or p['taken'].strip()).replace(tzinfo=None) if p['captureDay']
             else datetime.max for h, p in by_hash.items()}
    components = _components(by_hash, clock)
    component = {h: root for root, group in components.items() for h in group}
    owner = {}
    for sid, row in records.items():
        # Only merges and splits may cross regions. Renamed or favorited automatic stories still
        # follow location edits.
        active = [h for h in row['members'] if h in by_hash]
        for h in active:
            if row['manual'] or component[h] == component[active[0]]:
                owner[h] = sid
    assigned = defaultdict(list)
    for group in components.values():
        _attach(group, owner, clock)
        free = [h for h in group if h not in owner]
        # Do not let manually split photos bridge ambiguous new captures far apart in time.
        clusters = [group] if len(group) == len(free) else _components({h: by_hash[h] for h in free}, clock).values()
        for cluster in clusters:
            # Anchor the ID to the first imported photo so adding an earlier capture cannot change
            # it.
            # 首次入库的照片作为锚点。新导入一张更早拍摄的照片也不会让已有编号改变。
            seed = min(cluster, key=order.get)
            sid = 'a' + sha256(('story:' + seed).encode()).hexdigest()[:24]
            while sid in records or sid in assigned:
                sid = 'a' + sha256(sid.encode()).hexdigest()[:24]
            for h in cluster:
                owner[h] = sid
        for h in group:
            assigned[owner[h]].append(h)
    groups = {}
    for sid, members in assigned.items():
        members.sort(key=lambda h: (clock[h], order[h]))
        groups[sid] = dict(records.get(sid, _DEFAULTS), members=members)
    return _undated(groups,by_hash,order)


def _lookup(groups, sid):
    if not isinstance(sid, str) or sid not in groups:
        raise StoryError('故事已变动，请刷新后重新选择。')
    return groups[sid]


def _edit(payload, group, index):
    updates = {k: v for k, v in payload.items() if k != 'id'}
    if not updates or updates.keys() - {'name', 'favorite', 'note', 'cover', 'coverFocus'}:
        raise StoryError('请选择要修改的故事内容。')
    if 'coverFocus' in updates and (updates.get('cover') is None or not _focus(updates['coverFocus'])):
        raise StoryError('请选择本故事的封面及画面位置。')
    if 'cover' in updates and updates['cover'] is not None:
        pid = updates['cover']
        if type(pid) is not int or pid not in index or index[pid][0] not in group['members']:
            raise StoryError('封面必须是这本故事中的精选。')
        updates['cover'] = index[pid][0]
    if (not _name(updates.get('name', '')) or not _note(updates.get('note', ''))
            or type(updates.get('favorite', False)) is not bool):
        raise StoryError('请检查收藏和文字。名称限 80 字，随笔限 500 字。')
    if 'name' in updates:
        updates['name'] = updates['name'].strip()
    result = dict(group, **updates)
    if 'coverFocus' not in updates and result['cover'] != group['cover']:
        result.pop('coverFocus', None)
    return result


def _merge(payload, groups):
    ids = payload.get('ids')
    if (set(payload) != {'ids'} or not isinstance(ids, list) or not 2 <= len(ids) <= len(groups)
            or not all(isinstance(s, str) for s in ids) or len(set(ids)) != len(ids)):
        raise StoryError('请选择至少两本不同的故事。')
    rows = [_lookup(groups, sid) for sid in ids]
    note = '\n\n'.join(dict.fromkeys(row['note'] for row in rows if row['note']))
    if not _note(note):
        raise StoryError('合并后的随笔超过 500 字，请先整理随笔，原故事已保留。')
    lead = next((row for row in rows if row['cover']), {})
    return dict(members=[h for row in rows for h in row['members']], manual=True,
                favorite=any(row['favorite'] for row in rows), note=note,
                name=next((row['name'] for row in rows if row['name']), ''),
                cover=lead.get('cover'), **({'coverFocus':lead['coverFocus']} if 'coverFocus' in lead else {}))


def _split(payload, group, index):
    ids = payload.get('ids')
    if (set(payload) != {'id', 'ids'} or not isinstance(ids, list)
            or not 0 < len(ids) < len(group['members'])
            or not all(type(pid) is int and pid in index for pid in ids)):
        raise StoryError('请保留至少一张照片，并选出要另成一本的照片。')
    chosen = {index[pid][0] for pid in ids}
    if len(chosen) != len(ids) or chosen.difference(group['members']):
        raise StoryError('只能选择本故事内的不同照片。')
    original = dict(group, manual=True, members=[h for h in group['members'] if h not in chosen])
    child = dict(_DEFAULTS, manual=True, members=[h for h in group['members'] if h in chosen])
    if original['cover'] in chosen:
        child['cover'], original['cover'] = original['cover'], None
        if 'coverFocus' in original:
            child['coverFocus'] = original.pop('coverFocus')
    return original, child


class Stories:
    """Save only manually adjusted stories. Keep prior records per action and account for new
    photos again after undo.
    """
    def __init__(self):
        self.records = {}
        self.history = []

    @classmethod
    def read(cls, path):
        book = cls()
        try:
            info = verify_chain(path)
        except FileNotFoundError:
            return book
        message = '旅行故事设置异常，已停止写入，请检查备份。'
        if not stat.S_ISREG(info.st_mode) or not 0 < info.st_size <= _LIMIT:
            raise StoryError(message)
        try:
            with path.open('rb') as f:
                data = json.loads(f.read(info.st_size + 1))
            if (not isinstance(data, dict) or set(data) != {'version', 'records', 'history'}
                    or type(data['version']) is not int or data['version'] != 1
                    or not isinstance(data['records'], dict) or not isinstance(data['history'], list)
                    or len(data['history']) > _STEPS):
                raise StoryError(message)
            book.records, book.history = data['records'], data['history']
            restored = book.records.copy()
            _check(restored)
            for previous in reversed(book.history):
                if not isinstance(previous, dict) or not previous or not all(map(_ID.fullmatch, previous)):
                    raise StoryError(message)
                _restore(restored, previous)
                _check(restored)
        except (ValueError, RecursionError):
            raise StoryError(message) from None
        return book

    def write(self, path):
        raw = json.dumps(dict(version=1, records=self.records, history=self.history),
                         separators=(',', ':'), ensure_ascii=False).encode()
        if len(raw) > _LIMIT:
            raise StoryError('故事设置超出当前容量，请先备份。')
        verify_chain(path.parent.parent)
        path.parent.mkdir(exist_ok=True)
        verify_chain(path.parent)
        with tempfile.NamedTemporaryFile(dir=path.parent, delete=False, prefix='story-', suffix='.tmp') as f:
            try:
                f.write(raw)
                f.flush()
                os.fsync(f.fileno())
                f.close()
                os.replace(f.name, path)
            finally:
                f.close()
                Path(f.name).unlink(missing_ok=True)

    def view(self, photos, index):
        pids = {h: pid for pid, (h, _) in index.items()}
        groups = _groups(self.records, photos, index)
        result = []
        for sid, row in groups.items():
            result.append(dict(id=sid, ids=[pids[h] for h in row['members']], name=row['name'],
                               favorite=row['favorite'], note=row['note'], manual=row['manual'],
                               cover=pids[row['cover']] if row['cover'] in row['members'] else None))
            if result[-1]['cover'] is not None and 'coverFocus' in row:
                result[-1]['coverFocus'] = list(row['coverFocus'])
        # Sort snapshot photos by descending capture time and place undated stories last.
        rank = {p['id']: n for n, p in enumerate(photos) if p['captureDay'] or p.get('confirmedTime')}
        result.sort(key=lambda story: min(rank.get(pid, len(photos)) for pid in story['ids']))
        assign_titles(result, photos)
        return dict(stories=result, canUndoStory=bool(self.history))

    def apply(self, action, payload, photos, index):
        if action == 'storyUndo':
            if payload or not self.history:
                raise StoryError('没有可撤销的故事调整。')
            _restore(self.records, self.history.pop())
            return
        groups = _groups(self.records, photos, index)
        if action == 'storyMerge':
            combined = _merge(payload, groups)
            affected = payload['ids']
            replacements = {affected[0]: combined}
        else:
            sid = payload.get('id')
            group = _lookup(groups, sid)
            affected = [sid]
            if action == 'storySave':
                updated = _edit(payload, group, index)
                if updated == group:
                    return
                replacements = {sid: updated}
            elif action == 'storySplit':
                original, child = _split(payload, group, index)
                replacements = {sid: original, 'm' + uuid4().hex[:24]: child}
            else:
                raise StoryError('故事操作无效。')

        before = self.records.copy()
        visible = {h for h, _ in index.values()}
        target = replacements[affected[0]]
        for sid in affected:
            prior = self.records.pop(sid, None)
            if prior:
                target['members'].extend(h for h in prior['members'] if h not in visible)
        if target['cover'] not in target['members']:
            # A cover reassigned to a different city can no longer represent this album.
            target['cover'] = None
            target.pop('coverFocus', None)
        # A location edit can move a photo to another automatic story. Update its old assignment only
        # on explicit save.
        moved = {h for row in replacements.values() for h in row['members']}
        for sid, row in list(self.records.items()):
            if not moved.isdisjoint(row['members']):
                members = [h for h in row['members'] if h not in moved]
                if not members:
                    if not row['manual']:
                        del self.records[sid]
                        continue
                    raise StoryError('照片归属已变化，请刷新后再试。')
                self.records[sid] = dict(row, members=members,
                                         cover=row['cover'] if row['cover'] in members else None)
                if self.records[sid]['cover'] is None:
                    self.records[sid].pop('coverFocus', None)
        self.records.update(replacements)
        _check(self.records)
        delta = {k: before.get(k) for k in self.records.keys() | before.keys()
                 if self.records.get(k) != before.get(k)}
        if delta:
            self.history = [*self.history, delta][-_STEPS:]
````

</details>

<details>
<summary><code>m3/story_titles.py</code></summary>

````python
"""Generate display titles from the current story snapshot without changing user titles,
grouping, dates or locations.
"""
from __future__ import annotations

from collections import Counter, defaultdict
from datetime import date, datetime, timedelta
import re
from unicodedata import normalize

from m2.grouping import GPS, USER, _short


_SCENES = {
    '峰峦奇境': ('山色', '群山之间'), '山川峡谷': ('山色', '山川入镜'),
    '雪山冰川': ('雪线', '雪山远影'), '溶洞': ('洞中奇景', '岩洞深处'),
    '江河湖海': ('水色', '水岸风景'), '湖泊河流': ('水岸', '水边一刻'),
    '海洋海岸': ('海岸线', '海边时光'), '旷野大地': ('原野', '大地的颜色'),
    '草原森林': ('草木之间', '原野林间'), '花海田园': ('田园风光', '田野一隅'),
    '沙漠戈壁': ('沙石旷野', '荒漠远景'), '公路旅途': ('沿途风光', '公路一隅'),
    '城市万象': ('城市侧影', '城中一隅'), '交通地标': ('城市脉络', '往来之间'),
    '城市风光': ('城市剪影', '城中风景'), '城市建筑': ('建筑剪影', '城市轮廓'),
    '人文印记': ('人文掠影', '时光印记'), '民俗文化': ('乡俗一瞥', '风物人情'),
    '民俗风物': ('一方风物', '乡俗拾影'),
    '雕塑石刻': ('雕刻之美', '雕刻的线条'), '古镇人文': ('古镇一隅', '旧时风貌'),
    '古城古迹': ('古迹寻踪', '旧时风貌'), '文博展品': ('馆藏一瞥', '展柜里的时光'),
    '草木生灵': ('自然小景', '万物入镜'), '植物': ('草木小景', '草木之间'),
    '动物': ('动物身影', '镜头里的生灵'), '光影旅途': ('光影', '光与影之间'),
    '日出日落': ('天边霞光', '晨昏之间'), '彩虹': ('彩虹', '天边的彩虹'),
    '天空云海': ('天际风景', '望向天空'), '天空云朵': ('天上的云', '云的形状'),
    '云海雾景': ('云雾之间', '云雾漫漫'), '星空月色': ('夜空', '夜幕之上'),
    '夜空': ('夜空', '夜色入镜'), '星空银河': ('星空', '繁星之间'), '月色': ('月色', '一轮月'),
    '奇幻光影': ('光影片刻', '奇妙光影'), '特殊光影': ('光与影', '光影交错'),
    '雷电': ('闪电', '天际的闪电'),
}
_ALIASES = {'山川雪峰':'峰峦奇境', '古迹古镇':'古城古迹', '博物馆展品':'文博展品', '花草植物':'植物', '野生动物':'动物'}
_FINE = {'峰峦奇境': ('雪山冰川', '山川峡谷', '溶洞'),
         '江河湖海': ('湖泊河流', '海洋海岸'),
         '旷野大地': ('草原森林', '沙漠戈壁', '花海田园', '公路旅途'),
         '城市万象': ('城市风光', '城市建筑', '交通地标'),
         '人文印记': ('古城古迹', '古镇人文', '文博展品', '民俗文化', '民俗风物', '雕塑石刻'),
         '草木生灵': ('植物', '动物'),
         '光影旅途': ('日出日落', '天空云海', '星空月色', '奇幻光影', '彩虹', '天空云朵',
                      '云海雾景', '夜空', '星空银河', '月色', '特殊光影', '雷电')}
_LIGHT_TAGS = {'天空云海': ('天空云朵', '云海雾景'), '星空月色': ('夜空', '星空银河', '月色'),
               '奇幻光影': ('彩虹', '雷电', '特殊光影')}
_MONTHS = '一 二 三 四 五 六 七 八 九 十 十一 十二'.split()
_EMPTY = {'未知', '位置未知', '地点未知', '待确认', '未定位', '其他', '市辖区', '市区', '城区'}
# Vary wording for common subjects. Describe only visible details without assuming activities,
# lighting or building types.
_ANGLES = {
    '城市万象': ('{}的轮廓', '镜头里的{}', '{}的城市印象', '{}，城中一景',
                 '看见{}的侧面', '一座城的模样 · {}', '{}一隅', '{}的风景'),
    '人文印记': ('{}的人文片段', '{}，时光印记', '在{}看见的故事', '{}的文化印象',
                 '{}的风物', '镜头里的{}', '{}的人文侧影', '一方风物 · {}'),
    '城市建筑': ('{}的建筑印象', '{}的空间与线条', '{}的一角', '看见{}的轮廓',
                 '{}，城中一景', '建筑里的{}', '{}的线条', '一座城的侧面 · {}'),
    '城市风光': ('{}的轮廓', '镜头下的{}', '{}一隅', '关于{}的片段'),
    '雪山冰川': ('{}的雪山', '雪色里的{}', '在{}看雪峰', '{}的山与雪',
                 '雪线入镜 · {}', '{}，山间雪色', '雪峰剪影 · {}'),
    '古城古迹': ('{}的旧时光', '在{}访古', '{}，时光印记', '古迹里的{}',
                 '{}的岁月痕迹', '寻迹{}', '旧影新看 · {}'),
    '海洋海岸': ('{}的海', '在{}看海', '海边的{}', '{}，面向大海'),
    '湖泊河流': ('{}水色', '水岸边的{}', '{}，临水一刻'),
    '植物': ('{}的草木', '草木里的{}', '{}，一枝一叶'),
}


def _place(p):
    # Do not derive landmark names from neighboring photos, filenames or city center pins.
    source = p.get('source')
    if (source not in (GPS, USER) and (source or not p.get('lightsPlace'))) or p.get('lightsPlace') is False:
        return '', ''

    def label(key):
        text = (p.get(key) or '').strip()
        if text in _EMPTY or len(text) > 16 or re.search(r'[\x00-\x1f/\\]', text):
            return ''
        return text

    province, city, district = label('province'), label('city'), ''
    if province in ('北京市','上海市','重庆市','天津市','香港特别行政区','澳门特别行政区'):
        if city.endswith(('区', '县')) and city != province:
            district = city
        city = province
    town = _short(city or province)
    for key in ('spot', 'scenePlace', 'area'):
        if p.get('cityCenter') and (key == 'scenePlace' or source != USER):
            continue
        site = label(key)
        if site and len(site) <= 11 and _short(site) not in (town, _short(province)):
            return town, site
    return town, district


def _subject(p):
    tags = tuple(_ALIASES.get(t,t) for t in p.get('tags') or ())
    theme = p.get('theme')
    if p.get('themePending') and not theme:
        # If the main category is unclear, do not present the first weak cue as a definite story
        # theme.
        return ''
    if not p.get('themeManual') and '彩虹' in tags:
        return '彩虹'
    detail = p.get('themeDetail') or (p.get('themeDetails') or {}).get(theme)
    detail = _ALIASES.get(detail, detail)
    theme = _ALIASES.get(theme,theme)
    if theme == '城市人文':
        # Support legacy snapshot titles using their existing subcategories or visual cues. Leave
        # classifications intact.
        theme = '人文印记' if any(t in _FINE['人文印记'] for t in (detail, *tags)) else '城市万象'
    elif theme == '动植物':
        theme = '草木生灵'
    if theme == '光影旅途' and detail in _LIGHT_TAGS:
        return next((tag for tag in tags if tag in _LIGHT_TAGS[detail]), detail)
    if theme == '人文印记' and detail == '文博展品' and '雕塑石刻' in tags:
        return '雕塑石刻'
    fine = _FINE.get(theme, () if theme else _SCENES)
    for tag in (detail, *tags):
        if tag in fine:
            return tag
    return theme if theme in _SCENES else ''


def _time(p):
    # Keep the confirmed month or year precision. Never infer a specific day from a filename or
    # album.
    stamp = (p.get('confirmedTime') or p.get('captureDay') or p.get('taken') or '')[:10]
    try:
        if re.fullmatch(r'\d{4}(-\d\d)?', stamp):
            date.fromisoformat(stamp + ('-01' if len(stamp) == 7 else '-01-01'))
            return stamp, ''
        day = date.fromisoformat(stamp)
    except ValueError:
        return '', ''
    taken = p.get('confirmedTime') or p.get('taken') or ''
    part = ''
    if len(taken) >= 16 and taken[:10] == stamp:
        try:
            hour = datetime.fromisoformat(taken).hour
            part = ('清晨' if 5 <= hour < 9 else '上午' if 9 <= hour < 12 else
                    '午后' if 12 <= hour < 17 else '傍晚' if 17 <= hour < 20 else '夜晚')
        except ValueError:
            pass
    return day.isoformat(), part


def _rank(values):
    # Favor explicit covers and favorites when evidence ties. Use lexical ordering to break ties
    # independently of list order.
    scores = Counter()
    for value, weight in values:
        if value:
            scores[value] += weight
    return sorted(scores, key=lambda v: (-scores[v], v))


def _describe(book, rows):
    weighted = [(p, 1 + (p['id'] == book.get('cover')) * 2 + bool(p.get('favorite'))) for p in rows]
    places = [(*_place(p), weight) for p, weight in weighted]
    towns = _rank((city, w) for city, _, w in places)
    sites = _rank((site, w) for _, site, w in places)
    topics = _rank((_subject(p), w) for p, w in weighted)
    times = [_time(p) for p in rows]
    dates = sorted(d for d, _ in times if d)
    months = {d[5:7] for d in dates}
    month = int(next(iter(months))) if len(months) == 1 and '' not in months else None
    season = ('冬天', '春天', '夏天', '秋天')[month % 12 // 3] if month else ''
    parts = {part for _, part in times if part}
    part = next(iter(parts)) if len(parts) == 1 else ''
    portrait = bool(rows) and sum(p.get('kind') == '单人照' for p in rows) * 2 > len(rows)
    return towns, sites, topics, dates, month, season, part, portrait


def _names(book, description, revisit):
    towns, sites, topics, dates, month, season, part, portrait = description
    town = towns[0] if towns else ''
    site = sites[0] if sites else ''
    place = site or town
    focus, image = _SCENES[topics[0]] if topics else ('', '')
    single = len(book['ids']) == 1
    if len(towns) > 1:
        pair = '与'.join(sorted(towns[:2]))
        yield pair
        if season:
            yield pair + '的' + season
        if focus:
            yield pair + ' · ' + focus
    if place:
        if revisit:
            if site and town not in site:
                yield '再到' + town + ' · ' + site
            if focus:
                yield '又见' + town + ' · ' + focus
            yield '再到' + town
        if portrait:
            yield '我在' + place
            yield place + '与我'
        if focus == '彩虹':
            yield place + '的彩虹'
        if part and (site or not focus) and part in ('清晨','傍晚','夜晚'):
            yield part + '的' + place
        if site and season:
            yield place + '的' + season
        if season and focus in ('水岸','山色','海岸线','建筑剪影','城市剪影','草木之间'):
            yield season[0] + '日' + place + ' · ' + focus
        if focus and focus not in place:
            yield place + ' · ' + focus
            if season:
                yield season + '的' + place + ' · ' + focus
        if site and town and town not in site:
            yield town + ' · ' + site
        if len(topics) > 1:
            second = _SCENES[topics[1]][0]
            if second != focus:
                yield place + ' · ' + focus + '与' + second
        if topics:
            for form in _ANGLES.get(topics[0], ()):
                yield form.format(place)
        if season:
            yield place + '的' + season
        if part:
            yield place + '的' + part
        if month:
            yield _MONTHS[month-1] + '月的' + place
        if image:
            yield place + ' · ' + image
        if len(sites) > 1:
            yield '与'.join(sites[:2])
        if len(topics) > 1:
            yield place + ' · ' + _SCENES[topics[1]][0]
        yield ('一帧' if single else '镜头里的') + place
        yield '在' + place
    else:
        if image:
            yield (season + ' · ' if season else '') + image
            if part:
                yield part + ' · ' + focus
            yield focus
        if portrait:
            yield '镜头里的我'
        if season:
            yield season + ('的一帧' if single else '的片段')
        if part:
            yield part + '一刻'
        if book.get('favorite'):
            yield '珍藏的一刻' if single else '心里的风景'
        yield '定格一瞬' if single else '沿途片段'
        yield '一帧风景' if single else '镜头里的远方'
    if dates:
        yield dates[0][:4] + '年' + (season or '') + ' · ' + (place or image or '旅途片段')
        if len(dates[0]) == 10:
            d = date.fromisoformat(dates[0])
            yield f'{d.month}月{d.day}日 · ' + (place or image or '这一刻')


def _key(title):
    return ''.join(normalize('NFKC', title).split()).casefold()


def _echo(title):
    # Inspect only the joins in candidate titles, leaving real place names intact.
    text = _key(title)
    return bool(re.search(r'([\u3400-\u9fff]{2,6})(?:的|·|与|，|,)\1', text)
                or re.search(r'([山湖海江河])的\1$', text))


def _pattern(shape):
    # Treat adjacent titles that differ only by season or time of day as the same wording.
    return re.sub(r'春天|夏天|秋天|冬天|[春夏秋冬]日|清晨|上午|午后|傍晚|夜晚|[一二三四五六七八九十]+月', '时', shape)


def _varied(names, details, styles, previous):
    """Count a repeated pattern across different places as a duplicate and prefer less frequent
    wording.
    """
    towns, sites, topics, dates, *_ = details
    places = sorted(set(towns[:2]+sites[:2]), key=lambda t: (-len(t), t))
    for order, name in enumerate(names):
        shape = name
        for place in places:
            shape = shape.replace(place, '◇')
        penalty = 0
        if dates and name.startswith((dates[0][:4]+'年', str(int(dates[0][5:7] or '0'))+'月')):
            penalty = 1000  # Exclude fallback dates from title pattern rotation.
        elif topics and shape in ('一帧◇','镜头里的◇','在◇'):
            penalty = 50
        elif len(towns)>1 and shape.count('◇')<2:
            penalty = 60
        elif '彩虹' in name or name.startswith(('我在','再到','又见')):
            penalty = -4
        # A seasonal prefix and a return-visit prefix can still sound alike when the location and
        # subject match.
        ending = shape.rpartition(' · ')[2] if ' · ' in shape else ''
        if ending and '◇' not in ending:
            penalty += styles[('ending', ending)] * 4
        if previous and _pattern(shape) == previous:
            penalty += 80
        yield order + styles[shape]*8 + penalty, order, name, shape


def assign_titles(stories, photos):
    """Run once for the full story collection. Avoid duplicate automatic titles across years
    while preserving identical manual titles.
    """
    by_id = {p['id']: p for p in photos}
    entries, used = [], set()
    for book in stories:
        if book.get('name'):
            used.add(_key(book['name']))
        details = _describe(book, [by_id[i] for i in book['ids'] if i in by_id])
        dates = details[3]
        entries.append(((dates or ['~'])[0], str(book['id']), book, details))
    seen, suffixes, styles = {}, defaultdict(int), Counter()
    previous = ''
    for _, _, book, details in sorted(entries, key=lambda e: e[:2]):
        towns, _, _, dates = details[:4]
        revisit = False
        if len(towns) == 1 and dates and all(len(d) == 10 for d in dates):
            # Splitting one day does not imply a repeat visit. Use return-visit wording only for
            # confirmed gaps over a week.
            # 同日拆分不代表重游。只有可确认间隔超过一周才使用重游措辞。
            town = towns[0]
            revisit = town in seen and date.fromisoformat(dates[0]) - seen[town] > timedelta(days=7)
            seen[town] = max(date.fromisoformat(dates[-1]), seen.get(town, date.min))
        names = list(dict.fromkeys(s for s in _names(book, details, revisit)
                                   if 0 < len(s) <= 16 and not _echo(s)))
        base = names[0] if names else '一帧风景'
        options = (item for item in _varied(names, details, styles, previous) if _key(item[2]) not in used)
        _, _, candidate, shape = min(options, default=(0,0,base,''))
        if not book.get('name'):
            previous = _pattern(shape)
            styles[shape] += 1
            if ' · ' in shape:
                styles[('ending', shape.rpartition(' · ')[2])] += 1
        while _key(candidate) in used:
            # Number parts only when dates, places and themes cannot distinguish them. Never invent
            # dates, places or visit counts.
            suffixes[base] += 1
            candidate = base + ' · 篇' + str(suffixes[base]+1)
        used.add(_key(candidate))
        book['autoName'] = candidate
        book['displayName'] = book.get('name') or candidate
````

</details>

<details>
<summary><code>m3/terrain.py</code></summary>

````python
"""Distinguish mountains from open landscapes. Location and neighboring photos alone cannot
determine the subject.
"""
from collections import Counter
from typing import NamedTuple

from .themes import MOUNTAIN, LAND, LIGHT, ROAD_MARKER, _clock, _close, _places, _position, needs_theme

PAIR = (MOUNTAIN, LAND)
_PEAKS = {'peak':'山体轮廓', 'snow':'雪峰冰川', 'canyon':'峡谷绝壁', 'rock':'岩层奇峰', 'cave':'自然溶洞'}
_OPEN = {'pasture':'草原缓坡', 'forest':'成片林木', 'desert':'沙丘戈壁', 'field':'田园花海', 'road':'旷野公路'}


class _Evidence(NamedTuple):
    margin: float
    group: str
    subject: str
    weak: bool


def _evidence(scores):
    mountain = max(_PEAKS, key=scores.get)
    land = max(_OPEN, key=scores.get)
    m, l = scores[mountain], scores[land]
    # Compare prompt similarities within each image, keeping water and other subjects in contention.
    weak = max(m,l) < 226 or max(scores['water'],scores['other']) > max(m,l)+5
    group = MOUNTAIN if m > l else LAND
    return _Evidence(m-l, group, _PEAKS[mountain] if m>l else _OPEN[land], weak)


def _trusted(p):
    point = p.get('_terrainPoint')
    if point and _position(p):
        x,y = point
        if 73 < x < 136 and 3 < y < 54:
            return point
    return None


def _judge(p):
    whole = _evidence(p['_terrain'])
    if whole.weak:
        return 0, '山体或开阔地的画面依据不足'
    reasons = ['全图 · '+whole.subject]
    margin = max(-32,min(32,whole.margin))
    fg = p.get('_foreground')
    if fg:
        front = _evidence(fg)
        if not front.weak:
            # Reduce the influence of distant snow peaks when grassland, forest or a road dominates
            # the foreground.
            near = max(-25,min(25,front.margin))
            if abs(near)>=5:
                reasons.append('前景 · '+front.subject)
            if near*margin<0 and abs(near)>=11 and abs(margin)>=13:
                return 0, '全图与前景的主体不同，请确认山体或旷野'
            margin += near * .72
    # Large landscape features need visual evidence. Terrain contributes relative relief only, never
    # absolute elevation.
    # 大面积景物需要画面支持。地形只提供相对起伏，海拔高低不参与投票。
    if abs(margin)<3:
        return 0, '峰峦与旷野的画面线索接近'
    if _trusted(p):
        place = _places(p)
        if place in PAIR:
            margin += 4 if place==MOUNTAIN else -4
            reasons.append('拍摄地名称辅助')
        relief = p.get('_relief')
        if relief in ('rugged','flat'):
            margin += 2 if relief=='rugged' else -2
            reasons.append('周边起伏较大' if relief=='rugged' else '周边地势平缓')
    if abs(margin)<3:
        return 0, '画面与地点线索不一致'
    return margin, ' · '.join(reasons)


def _adjacent(photos, votes):
    """Check both directions independently. Only reinforce near-threshold images, respecting day,
    time zone, city and same-second burst boundaries.

    双向独立验证。邻片只是补强接近门槛的画面，不跨日、时区、城市或同秒连拍。
    """
    frames = []
    for p in photos:
        stamp = _clock(p)
        if stamp:
            frames.append((stamp.replace(tzinfo=None),stamp.utcoffset(),p))
    frames.sort(key=lambda f:f[0])
    counts = Counter(t for t,_,_ in frames)
    support = set()
    for i in range(1,len(frames)-1):
        t,zone,p = frames[i]
        margin = votes.get(p['id'],(0,''))[0]
        xy = _trusted(p)
        if not xy or not 3<=abs(margin)<7 or counts[t]!=1:
            continue
        for other_t,offset,other in (frames[i-1],frames[i+1]):
            pt = _trusted(other)
            if (not pt or counts[other_t]!=1 or offset!=zone or t.date()!=other_t.date()
                    or not 0<abs((other_t-t).total_seconds())<=240 or not _close(xy,pt)
                    or p.get('city')!=other.get('city') or p.get('province')!=other.get('province')):
                break
            other_margin = votes.get(other['id'],(0,''))[0]
            if abs(other_margin)<10 or other_margin*margin<=0:
                break
        else:
            support.add(p['id'])
    return support


def refine_terrain(photos, *, revisit=()):
    """Use legacy protection records to select candidates first. Only a one-time migration may
    explicitly allow reclassification of manual choices.
    """
    votes = {}
    for p in photos:
        scene = next((t for t in p['themes'] if t!=LIGHT),'')
        # Do not infer a portrait background from conflicting terrain clues. Send missing themes for
        # review.
        if scene not in PAIR and not (not scene and p.get('_terrainPair') and p.get('kind')!='单人照'):
            continue
        if p.get('_pinned') and not p['themeManual']:
            continue
        if p['themeManual'] and p['id'] not in revisit:
            votes[p['id']] = (20 if scene==MOUNTAIN else -20,'')
        elif scene==p.get('_panorama') or scene==LAND and ROAD_MARKER in p.get('tags',()):
            # Do not reverse a subject based on terrain when framing agrees with the scene or
            # independent road evidence exists.
            continue
        elif p.get('_terrain'):
            votes[p['id']] = _judge(p)
    support = _adjacent(photos,votes) if votes else set()
    for p in photos:
        for key in ('_terrain','_foreground','_relief','_terrainPoint','_terrainPair','_panorama'):
            p.pop(key,None)
        pid = p['id']
        if p.pop('_pinned',False) or pid not in votes or p['themeManual'] and pid not in revisit:
            continue
        margin,reason = votes[pid]
        if pid in support:
            reason += ' · 前后同地照片吻合'
        label = (MOUNTAIN if margin>0 else LAND) if abs(margin)>=7 or pid in support else ''
        if p['themeManual'] and label==p['theme']:
            continue
        # The original photo type controls the portrait album. Keep lighting and its subcategories
        # visible while the main subject awaits review.
        names = [label if t in PAIR else t for t in p['themes']]
        if label and label not in names:
            names.append(label)
        names = [t for t in names if t]
        primary = names[0] if names else ''
        if not label and margin:
            reason = '峰峦与旷野难以区分，请确认画面主体'
        if not label:
            p['terrainPending'] = True
        p.update(theme=primary,themes=names,themeManual=False,themeReason=reason,
                 themeDetail=p['themeDetails'].get(primary,''))
        p['themePending'] = needs_theme(p)
````

</details>

<details>
<summary><code>m3/terrain_context.py</code></summary>

````python
"""Estimate local relief around trusted WGS84 capture points from the on-device terrain grid."""
from functools import lru_cache
from hashlib import sha256
from io import BytesIO
from math import cos, degrees, floor, radians, sin, sqrt
from pathlib import Path
import stat

from m1.reader import verify_chain


# Match the Albers projection, grid edges, orientation and quantization in
# tools.prepare_elevation.project.
_DIGEST = '17be84ca5e509a39aedcd098322aa38239fff20f6b6b04d2cc479071d726999f'
_WIDTH, _HEIGHT = 2400, 2160
_N = (sin(radians(25)) + sin(radians(47))) / 2
_C = cos(radians(25))**2 + 2*_N*sin(radians(25))
_R0 = sqrt(_C - 2*_N*sin(radians(35))) / _N


@lru_cache(maxsize=2)
def _grid(root):
    """Cache the public grid only, never photo coordinates. Disable this cue for missing or
    invalid grids.
    """
    from PIL import Image

    path = root / '.local' / 'm3' / 'elevation.png'
    try:
        st = verify_chain(path)
        if not (stat.S_ISREG(st.st_mode) and st.st_nlink == 1 and 0 < st.st_size <= 5*1024**2):
            return None
        with path.open('rb') as f:
            data = f.read(st.st_size + 1)
        if len(data) != st.st_size or sha256(data).hexdigest() != _DIGEST:
            return None
        with Image.open(BytesIO(data), formats=['PNG']) as image:
            if image.size != (_WIDTH, _HEIGHT) or image.mode != 'L' or image.info or image.is_animated:
                return None
            return image.tobytes()
    except (OSError, ValueError, SyntaxError, Image.DecompressionBombError):
        return None


def _cell(lon, lat):
    angle = _N * radians(lon - 105)
    r = sqrt(_C - 2*_N*sin(radians(lat))) / _N
    return (floor((degrees(r*sin(angle)) + 32)*37.5),
            floor((degrees(r*cos(angle) - _R0) + 24)*37.5))


def _span(grid, x, y, radius):
    """Each cell spans about 3 km. Exclude underwater and invalid pixels and trim roughly 10%
    from each tail.
    """
    width = 2*radius + 1
    values = []
    for row in range(y-radius, y+radius+1):
        start = row*_WIDTH + x-radius
        values.extend(v for v in grid[start:start+width] if v)
    if len(values)*5 < width*width*4:
        return None
    values.sort()
    trim = len(values)//10
    return (values[-trim-1] - values[trim])*32


def get_relief(project_path, lon, lat):
    """Use a weak cue only when nearby and wider relief agree. It cannot classify a subject or
    measure elevation.

    仅在近处与周围两种尺度证据一致时提供弱线索，不能据此决定题材或测高。
    """
    if (not project_path or type(lon) not in (int,float) or type(lat) not in (int,float)
            or not (73 < lon < 136 and 3 < lat < 54)):
        return ''
    x, y = _cell(lon, lat)
    if not (4 <= x < _WIDTH-4 and 4 <= y < _HEIGHT-4):
        return ''
    grid = _grid(Path(project_path))
    if not grid or not grid[y*_WIDTH+x]:
        return ''
    local = _span(grid, x, y, 2)
    wider = _span(grid, x, y, 4)
    if local is None or wider is None:
        return ''
    if local >= 320 and wider >= 640:
        return 'rugged'
    if local <= 64 and wider <= 160:
        return 'flat'
    return ''
````

</details>

<details>
<summary><code>m3/terrain_signals.py</code></summary>

````python
"""Offline cues for mountains and open landscapes. The map reads only preview checksums and
scores.
"""
from hashlib import sha256
import io
import json
import stat

from m1.reader import verify_chain

GROUPS = ('peak','snow','canyon','rock','cave','pasture','forest','desert','field','road','water','other')
PER_GROUP = 6
FILE = 'terrain-scenes.npz'
CACHE = 'terrain_signals.json'
SHA = '11c96c478fbac797849323c826c232ce7417102e03dd6c50d997590fdb2f645e'
RULE = 'terrain-2-' + SHA


def data(folder):
    path = folder / FILE
    try:
        st = verify_chain(path)
        if stat.S_ISREG(st.st_mode) and st.st_nlink==1 and 0 < st.st_size < 512_000:
            with path.open('rb') as stream:
                raw = stream.read(st.st_size+1)
            if sha256(raw).hexdigest() == SHA:
                return raw
    except (OSError, ValueError):
        pass
    return b''


def vectors(buf):
    if not buf:
        return None
    import numpy as np
    with np.load(io.BytesIO(buf),allow_pickle=False) as archive:
        a = archive['vectors']
        if (a.shape != (PER_GROUP*len(GROUPS),512) or not np.isfinite(a).all()
                or not np.allclose(np.linalg.norm(a,axis=1), 1., atol=.001)):
            raise ValueError('地貌提示向量无效')
        return a


def scores(matrix, encoded, image=None):
    """Use the theme score scale. Keep only the weighted mean of each group's top two
    similarities. Scores are not probabilities.
    """
    import numpy as np
    ranked = np.sort(np.einsum('ij,j->i',matrix,encoded).reshape(-1,PER_GROUP),axis=1)
    return np.rint(650*ranked[:,-1]+350*ranked[:,-2]).astype(int).tolist()


def needs_crop(scores):
    """Recheck the lower center for dominant snowy peaks or a close category tie with landscape
    evidence in the full image.
    """
    peak = max(scores[:5])
    land = max(scores[5:10])
    best = max(peak,land)
    return (best >= 224 and best >= max(scores[10:12])-10
            and (abs(peak-land) <= 18 or scores[1] == best))


def crop(image):
    """Retain open land, foreground and roads in the lower center while reducing the effect of
    distant mountains and sky.
    """
    w,h = image.size
    return image.crop((round(w*.05),round(h*.32),round(w*.95),round(h*.94)))


def read(path, stamp):
    from .landscapes import MAX_CACHE, valid_digest
    if not valid_digest(stamp):
        return {}
    try:
        st = verify_chain(path)
        if not (stat.S_ISREG(st.st_mode) and st.st_nlink==1 and 0 < st.st_size <= MAX_CACHE):
            return {}
        with path.open('rb') as stream:
            doc = json.loads(stream.read(st.st_size+1))
        if (not isinstance(doc,dict) or doc.get('rule') != RULE or doc.get('models') != stamp
                or not isinstance(doc.get('items'),dict)):
            return {}
        return {h:v for h,v in doc['items'].items()
                if valid_digest(h) and isinstance(v,list) and len(v)==2 and valid_digest(v[0])
                and isinstance(v[1],list) and len(v[1]) in (len(GROUPS),2*len(GROUPS))
                and all(type(x) is int and -1000 <= x <= 1000 for x in v[1])
                and len(v[1])==len(GROUPS)*(2 if needs_crop(v[1]) else 1)}
    except (OSError, ValueError, RecursionError):
        return {}
````

</details>

<details>
<summary><code>m3/theme_baseline.py</code></summary>

````python
"""Historical automatic classifications. The map reads them without writing. Only explicit
protection requests create records.
"""
from __future__ import annotations

from hashlib import sha256
import json
import os
import stat
from tempfile import NamedTemporaryFile

from m1.reader import verify_chain
from m3 import landscapes, theme_settings
from m3.themes import THEMES, LIGHT, MOUNTAIN, OLD_MOUNTAIN, FOLK_TAGS, ROAD_MARKER, _DETAILS, needs_theme


# Keep the old five-category file separate so it cannot override newer urban, cultural or lighting
# categories.
_VERSION = 2
FILE = 'theme_baseline_v2.json'
_MAX = 32_000_000
_TAGS = frozenset((
    *landscapes.LANDSCAPES, landscapes.RAINBOW,
    *(detail for group in _DETAILS.values() for detail in group),
    '天空云朵', '云海雾景', '夜空', '星空银河', '月色', '特殊光影', '雷电',
    '交通地标', '雕塑石刻', *FOLK_TAGS, ROAD_MARKER,
))
_LOCATION = ('province','city','area','spot','scenePlace','lon','lat','cityCenter')


def _place(photo):
    # Detect location changes without storing coordinates or place names.
    values = [photo.get(key) for key in _LOCATION]
    return sha256(json.dumps(values, separators=(',',':'), allow_nan=False).encode()).hexdigest()


def _valid(item):
    if not isinstance(item, dict) or item.keys() != {'place','themes','themeDetails','themeReason','tags'}:
        return False
    return landscapes.valid_digest(item['place']) and valid_content(item)


def valid_content(item):
    names, details, reason, tags = (item[k] for k in ('themes','themeDetails','themeReason','tags'))
    return (isinstance(names, list) and 1 <= len(names) <= 2 and all(n in (*THEMES,OLD_MOUNTAIN) for n in names)
            and len(set(names)) == len(names) and (len(names) < 2 or LIGHT in names)
            and isinstance(details, dict) and all(n in names and v in _DETAILS.get(n, ()) for n,v in details.items())
            and isinstance(reason, str) and len(reason) <= 180
            and isinstance(tags, list) and len(tags) <= len(_TAGS)
            and all(isinstance(t, str) and t in _TAGS for t in tags))


def _read(path):
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        return {}
    if stat.S_ISREG(info.st_mode) and info.st_nlink == 1 and 0 < info.st_size <= _MAX:
        with path.open('rb') as stream:
            data = json.loads(stream.read(info.st_size + 1))
        if isinstance(data,dict) and data.get('version') == _VERSION and isinstance(data.get('items'),dict):
            items = data['items']
            if all(landscapes.valid_digest(h) and _valid(item) for h,item in items.items()):
                return items
    raise ValueError('原图鉴保护记录无效')


def apply_baseline(folder, photos, index):
    """Give manual themes and corrected locations priority. The current photo type still
    determines portrait inclusion.
    """
    if not photos:
        return
    items = _read(folder / FILE)
    if not items:
        return
    for p in photos:
        item = items.get(index[p['id']][0])
        if not item or p['themeManual'] or _place(p) != item['place']:
            continue
        # Older snapshots lack a folk category. Never revert a recognized performance to a night
        # cityscape or special lighting effect.
        if any(t in (*FOLK_TAGS,ROAD_MARKER) for t in p.get('tags',())):
            continue
        names = [MOUNTAIN if t==OLD_MOUNTAIN else t for t in item['themes']]
        title = names[0]
        tags = item['tags'] + ([landscapes.PORTRAIT] if p['kind'] == '单人照' else [])
        p.update(theme=title, themes=names, themeReason=item['themeReason'].replace(OLD_MOUNTAIN,MOUNTAIN), tags=tags,
                 themeDetails=item['themeDetails'], themeDetail=item['themeDetails'].get(title,''))
        p['themePending'] = needs_theme(p)


def _save(path, items):
    raw = json.dumps(dict(version=_VERSION,items=items),ensure_ascii=False,sort_keys=True,
                     separators=(',',':')).encode('utf8')
    if len(raw) > _MAX:
        raise ValueError('图鉴保护记录超过容量')
    verify_chain(path.parent.parent)
    path.parent.mkdir(exist_ok=True)
    verify_chain(path.parent)
    with NamedTemporaryFile(dir=path.parent, prefix='baseline-',suffix='.tmp',delete=False) as f:
        try:
            f.write(raw)
            f.flush()
            os.fsync(f.fileno())
            f.close()
            os.replace(f.name, path)
        finally:
            f.close()
            try:
                os.unlink(f.name)
            except FileNotFoundError:
                pass


def create_baseline(backend):
    """Run explicitly from the local maintenance tool after classification. Require two matching
    map snapshots and skip incomplete caches.

    Repeated calls preserve protection for older photos removed from the selection. Return
    counts without photo IDs.
    """
    with backend.lock:
        snap = backend.call('snapshot')
        if not snap.get('ok') or snap['landscapePending']:
            raise ValueError('请等图鉴分类完成后再建立保护记录')
        result = dict(total=len(snap['photos']), manual=0, protected=0, skipped=0, saved=0)
        if not result['total']:
            return result
        path = backend.theme_file.parent / FILE
        saved = _read(path)
        items = saved.copy()
        manual = theme_settings.read(backend.theme_file)
        base = backend.media.parent
        stamp, cache = landscapes.read_cache(base)
        models = base.parent / '.models'
        if not stamp or stamp != landscapes.model_stamp(models):
            cache = {}
        rainbow = bool(landscapes.rainbow_data(models))
        previews = backend.media / 'preview'
        if cache:
            try:
                verify_chain(previews)
            except FileNotFoundError:
                cache = {}
        for p in snap['photos']:
            digest = backend.index[p['id']][0]
            if digest in manual or p['themeManual']:
                result['manual'] += 1
                continue
            entry = cache.get(digest)
            if (p.get('themePending') or not p.get('themes')
                    or not entry or (rainbow and len(entry) != 4) or not entry[0]
                    or landscapes.preview_stamp(previews,digest) != entry[0]):
                result['skipped'] += 1
                continue
            item = dict(place=_place(p), themes=p['themes'], themeReason=p['themeReason'],
                        themeDetails=p['themeDetails'], tags=[t for t in p['tags'] if t != landscapes.PORTRAIT])
            if not _valid(item):
                raise ValueError('当前图鉴的分类记录格式不兼容')
            items[digest] = item
            result['protected'] += 1
        check = backend.call('snapshot')
        if not check.get('ok') or check['revision'] != snap['revision'] or check['landscapePending']:
            raise ValueError('图鉴仍在变化，请稳定后重试')
        if items != saved:
            _save(path, items)
        result['saved'] = len(items)
        return result
````

</details>

<details>
<summary><code>m3/theme_guard.py</code></summary>

````python
"""Locked theme snapshots. Only explicit maintenance creates them. Reads never backfill records
or rerun selection.
"""
from __future__ import annotations

import json
import stat

from m1.reader import verify_chain
from . import landscapes, theme_baseline, theme_settings
from .themes import LIGHT, _DETAILS, needs_theme

FILE = 'theme_guard.json'
_KEYS = {'themes','themeDetails','themeReason','tags','manual','at','light'}


def _valid(item):
    return (isinstance(item,dict) and item.keys()==_KEYS
            and theme_baseline.valid_content(item) and not needs_theme(item)
            and theme_settings._valid(item['manual'])
            and isinstance(item['at'],str) and len(item['at']) in (0,26)
            and (bool(item['manual']) or not item['at'] and not item['light'])
            and (item['light']=='' or item['light'] in _DETAILS[LIGHT]
                 and item['themeDetails'].get(LIGHT)==item['light']))


def _read(path):
    try:
        st = verify_chain(path)
    except FileNotFoundError:
        return {}
    if stat.S_ISREG(st.st_mode) and st.st_nlink==1 and 0 < st.st_size <= 16_000_000:
        with path.open('rb') as stream:
            data = json.loads(stream.read(st.st_size+1))
        if (isinstance(data,dict) and data.get('version')==1
                and isinstance(data.get('items'),dict) and data['items']
                and all(landscapes.valid_digest(h) and _valid(v) for h,v in data['items'].items())):
            return data['items']
    raise ValueError('图鉴定版记录异常，请检查本机备份。')


def active(folder, manual=None, lights=None):
    """Later manual edits take precedence. Undoing an edit restores the earlier review timestamp
    and reactivates the original record.

    后来的手动修改优先。撤销并恢复原复核时间后，原记录再次生效。
    """
    items = _read(folder/FILE)
    if not items:
        return {}
    path = folder/'themes.json'
    if manual is None:
        manual = theme_settings.read(path)
    if lights is None:
        lights = theme_settings.read_lights(path,manual)
    times = theme_settings.history(path,manual)
    return {h:item for h,item in items.items()
            if item['manual']==manual.get(h,'') and item['at']==times.get(h,'')
            and item['light']==lights.get(h,'')}


def restore(photo, item):
    primary = item['themes'][0]
    tags = list(item['tags'])
    if photo['kind']=='单人照':
        tags.append(landscapes.PORTRAIT)
    photo.update(_pinned=True,themeManual=bool(item['manual']),theme=primary,
                 themes=list(item['themes']),themeDetails=dict(item['themeDetails']),
                 themeReason=item['themeReason'],tags=tags)
    if item['light']:
        photo['manualLight'] = item['light']


def capture(folder, photos):
    """Save complete, verified results only on request. Append new entries without refreshing or
    replacing old ones.
    """
    verify_chain(folder)
    path = folder/'themes.json'
    manual = theme_settings.read(path)
    lights = theme_settings.read_lights(path,manual)
    times = theme_settings.history(path,manual)
    items = {}
    for h,p in photos.items():
        item = dict(themes=p['themes'],themeDetails=p['themeDetails'],themeReason=p['themeReason'],
                    tags=[t for t in p['tags'] if t!=landscapes.PORTRAIT],
                    manual=manual.get(h,''),at=times.get(h,''),light=lights.get(h,''))
        if (not landscapes.valid_digest(h) or not _valid(item) or p['themePending']
                or p['theme']!=item['themes'][0] or p['themeManual']!=bool(item['manual'])
                or (p.get('manualLight') or '')!=item['light']):
            raise ValueError('请先核对图鉴结果与复核记录。')
        items[h]=item
    buf = json.dumps(dict(version=1,items=items),ensure_ascii=False,separators=(',',':')).encode()
    if not items or len(buf)>16_000_000:
        raise ValueError('图鉴记录数量或容量异常。')
    with (folder/FILE).open('xb') as out:
        out.write(buf)
    if active(folder)!=items:
        raise ValueError('图鉴定版核对失败，请检查备份。')
    return len(items)
````

</details>

<details>
<summary><code>m3/theme_settings.py</code></summary>

````python
"""Store manual category corrections locally by content ID, independent of temporary photo IDs."""
from datetime import datetime, timedelta
import json
import os
import stat
from tempfile import NamedTemporaryFile

from m1.reader import verify_chain
from .albums import AlbumError, _digest
from .themes import THEMES, LIFE, LIGHT, OLD_MOUNTAIN, _DETAILS
from .time_notes import TimeError, edit_lock


def encode(theme, detail=''):
    if (not isinstance(theme,str) or theme not in ('', *THEMES)
            or not isinstance(detail,str) or detail and detail not in _DETAILS.get(theme,())):
        raise AlbumError('请核对题材和二级分类。')
    return theme + ('/' + detail if detail else '')


def _valid(value):
    # Keep legacy categories readable and restore them exactly on batch undo.
    if not isinstance(value,str):
        return False
    if value in ('', '城市人文', OLD_MOUNTAIN, *THEMES):
        return True
    name, _, detail = value.partition('/')
    return detail in _DETAILS.get(name,())


def read(path):
    try:
        st = verify_chain(path)
    except FileNotFoundError:
        return {}
    if stat.S_ISREG(st.st_mode) and st.st_nlink == 1 and 0 < st.st_size <= 16_000_000:
        with path.open('rb') as f:
            data = json.loads(f.read(st.st_size+1))
        if isinstance(data,dict) and all(_digest(h) and (v=='动植物' or v and _valid(v)) for h,v in data.items()):
            return {h:LIFE if v=='动植物' else v for h,v in data.items()}
    raise AlbumError('相册主类设置异常，已停止写入。')


def change(path, digest, theme):
    if not _digest(digest) or not _valid(theme):
        raise AlbumError('请选择有效的风景类别。')
    change_many(path, {digest:theme}, {digest:read(path).get(digest,'')})


def history(path, manual):
    """Add review times only. Do not infer dates for older manual records or change their saved
    themes.
    """
    file = path.with_name('theme_reviewed.json')
    try:
        st = verify_chain(file)
        if not (stat.S_ISREG(st.st_mode) and st.st_nlink==1 and 0 < st.st_size <= 16_000_000):
            return {}
        with file.open('rb') as f:
            items = json.loads(f.read(st.st_size+1))
        if not isinstance(items,dict):
            return {}
        result = {}
        for h, item in items.items():
            if (h in manual and isinstance(item,list) and len(item)==2
                    and item[0]==manual[h] and isinstance(item[1],str) and len(item[1])==26
                    and datetime.fromisoformat(item[1]).isoformat(timespec='microseconds')==item[1]):
                result[h]=item[1]
        return result
    except (OSError, ValueError, RecursionError):
        return {}


LIGHT_FILE = 'theme_lights.json'


def _light_records(path):
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        return {}
    if stat.S_ISREG(info.st_mode) and info.st_nlink == 1 and 0 < info.st_size <= 16_000_000:
        with path.open('rb') as stream:
            items = json.loads(stream.read(info.st_size+1))
        if isinstance(items,dict) and all(
            _digest(h) and isinstance(v,list) and len(v)==3 and _valid(v[0])
            and v[0].partition('/')[0] in THEMES[:-1]
            and isinstance(v[1],str) and len(v[1])==26 and v[2] in _DETAILS[LIGHT]
            for h,v in items.items()
        ):
            return items
    raise AlbumError('人工光影记录异常，请检查备份。')


def read_lights(path, manual):
    """Additional lighting belongs to the same review only. A later single choice invalidates it
    until undo restores the review timestamp.

    仅同一笔复核可带附加光影。重新选单项时失效，撤销恢复原复核时间后重新生效。
    """
    items = _light_records(path.with_name(LIGHT_FILE))
    if not items:
        return {}
    times = history(path, manual)
    return {h:detail for h,(main,at,detail) in items.items()
            if manual.get(h)==main and times.get(h)==at}


def change_many(path, changes, expected, *, restore_times=None, lights=None):
    """Share primary categories between map and review views. Validate the whole batch before one
    write. Undo must preserve later actions.
    """
    if (not isinstance(changes,dict) or not isinstance(expected,dict)
            or not 1 <= len(changes) <= 48 or changes.keys() != expected.keys()
            or any(not _digest(h) or not _valid(t) or not _valid(expected[h])
                   for h,t in changes.items())):
        raise AlbumError('请核对选中的照片与风景类别。')
    if lights is not None and (not isinstance(lights,dict) or restore_times is not None
            or any(h not in changes or changes[h].partition('/')[0] not in THEMES[:-1]
                   or child not in _DETAILS[LIGHT] for h,child in lights.items())):
        raise AlbumError('请核对附加光影与主类。')
    try:
        with edit_lock(path.parent, theme=True):
            data = read(path)
            if any(data.get(h,'') != old for h,old in expected.items()):
                raise AlbumError('题材已在其他窗口更新，请刷新后重试。')
            times = history(path, data)
            previous = {h:times.get(h,'') for h in changes}
            stamp = datetime.now()
            while stamp.isoformat(timespec='microseconds') in previous.values():
                stamp += timedelta(microseconds=1)
            now = stamp.isoformat(timespec='microseconds')
            original = data.copy()
            for h,theme in changes.items():
                if theme:
                    data[h] = theme
                    times[h] = now if restore_times is None else restore_times.get(h,'')
                else:
                    data.pop(h,None)
                    times.pop(h,None)
            file = path.with_name('theme_reviewed.json')
            stamps = {h:[data[h],at] for h,at in times.items() if at}
            supplement = path.with_name(LIGHT_FILE)
            before = _light_records(supplement)
            if lights or before.keys() & changes.keys():
                # Preserve backward compatibility of the primary category file. Commit review
                # timestamps last to activate lighting together.
                records = {**before, **{h:[data[h],now,child] for h,child in (lights or {}).items()}}
                try:
                    st = verify_chain(file)
                    if not stat.S_ISREG(st.st_mode) or st.st_nlink != 1:
                        raise AlbumError('复核时间记录路径异常。')
                except FileNotFoundError:
                    pass
                if lights:
                    _save(supplement,records)
                try:
                    _save(path,data)
                    try:
                        _save(file,stamps)
                    except (OSError,ValueError):
                        _save(path,original)
                        raise
                except (OSError,ValueError):
                    if lights:
                        _save(supplement,before)
                    raise
                return previous
            _save(path, data)
            # Support older theme-only files. A successful manual choice survives even if ordering
            # metadata cannot be written.
            try:
                try:
                    st = verify_chain(file)
                    if not stat.S_ISREG(st.st_mode) or st.st_nlink != 1:
                        return previous
                except FileNotFoundError:
                    pass
                _save(file,stamps)
            except (AlbumError, OSError, ValueError):
                pass
            return previous
    except (TimeError, OSError) as exc:
        raise AlbumError('未能保存本次题材修改，请检查本机相册。') from exc


def _save(path, data):
    buf = json.dumps(data,ensure_ascii=False,separators=(',',':')).encode()
    if len(buf)>16_000_000:
        raise AlbumError('分类设置过大，请先备份。')
    with NamedTemporaryFile(dir=path.parent, delete=False, prefix='themes-', suffix='.tmp') as f:
        try:
            f.write(buf)
            f.flush()
            os.fsync(f.fileno())
            f.close()
            os.replace(f.name, path)
        finally:
            f.close()
            try:
                os.unlink(f.name)
            except FileNotFoundError:
                pass
````

</details>

<details>
<summary><code>m3/theme_signals.py</code></summary>

````python
"""Additional visual cues for eight gallery categories. The map reads scores without an inference
framework.
"""
from hashlib import sha256
import io
import json
import stat

from m1.reader import verify_chain

GROUPS = ('peak','water','land','road','city','transit','ancient','exhibit','plant','animal',
          'cloud','night','sun','rays','other')
FILE = 'theme-scenes.npz'
CACHE = 'theme_signals.json'
SHA = '2db89b92fffadfa48d1213de9589f5f8553a0d6d51216d2531c2e1e8ee06b146'
RULE = 'scenes-1-' + SHA


def data(folder):
    return _data(folder, FILE, SHA)


def _data(folder, filename, digest):
    try:
        path = folder / filename
        info = verify_chain(path)
        if stat.S_ISREG(info.st_mode) and info.st_nlink == 1 and 0 < info.st_size < 512000:
            with path.open('rb') as f:
                buf = f.read(info.st_size+1)
            if sha256(buf).hexdigest() == digest:
                return buf
    except (ValueError, OSError):
        pass
    return b''


def vectors(buf):
    return _vectors(buf,GROUPS)


def _vectors(buf,groups):
    if not buf:
        return None
    import numpy as np
    with np.load(io.BytesIO(buf), allow_pickle=False) as pack:
        matrix = pack['vectors']
        if matrix.shape != (6*len(groups),512) or not np.isfinite(matrix).all():
            raise ValueError('题材提示文件异常')
        return matrix


def scores(matrix, encoded, image):
    """Record brightness and the weighted average of the two best similarities per group on a
    1,000-point scale. Discard image embeddings.
    """
    import numpy as np
    matches = np.sort(np.einsum('ij,j->i', matrix, encoded).reshape(-1,6),axis=1)
    result = np.rint(650*matches[:,-1]+350*matches[:,-2]).astype(int).tolist()
    with image.resize((48,48)) as small:
        rgb = np.asarray(small).astype(float)
        result.append(int(np.mean(rgb)))
    return result


def read(path, stamp):
    return _read(path,stamp,RULE,GROUPS)


def _read(path, stamp, rule, groups):
    from .landscapes import MAX_CACHE, valid_digest
    try:
        info = verify_chain(path)
        if not (stat.S_ISREG(info.st_mode) and info.st_nlink == 1 and 0 < info.st_size <= MAX_CACHE):
            return {}
        with path.open('rb') as f:
            doc = json.loads(f.read(info.st_size+1))
        if (not isinstance(doc,dict) or doc.get('rule') != rule or doc.get('models') != stamp
                or not isinstance(doc.get('items'),dict)):
            return {}
        return {h:v for h,v in doc['items'].items()
                if valid_digest(h) and isinstance(v,list) and len(v)==2 and valid_digest(v[0])
                and isinstance(v[1],list) and len(v[1])==len(groups)+1
                and all(type(x) is int and -1000 <= x <= 1000 for x in v[1])}
    except (OSError, ValueError, RecursionError):
        return {}
````

</details>

<details>
<summary><code>m3/themes.py</code></summary>

````python
"""The six main albums are mutually exclusive. Lighting and solo portraits are independent.
Convert legacy themes only when reading.

六个主体相册互斥，光影和单人可独立归册。旧版题材只在读取时转换。
"""
from __future__ import annotations

from calendar import isleap
from collections import Counter
from datetime import datetime, timedelta
from math import asin, cos, degrees, hypot, pi, radians, sin
import re
from typing import NamedTuple


OLD_MOUNTAIN = '山川雪峰'
THEMES = ('峰峦奇境', '江河湖海', '旷野大地', '城市万象', '人文印记', '草木生灵', '光影旅途')
MOUNTAIN, WATER, LAND, CITY, CULTURE, LIFE, LIGHT = THEMES
FOLK = '民俗风物'
PERFORMANCES = ('烟花','焰火','打铁花','火壶','火龙表演','火舞','民俗火艺')
FOLK_TAGS = (*PERFORMANCES,'经幡','转经筒','经文石','舞龙舞狮','民俗表演','民俗文化',FOLK)
ROAD_MARKER = '公路与里程标志'
_DETAILS = {CULTURE: ('古城古迹', '文博展品', FOLK), LIFE: ('植物', '动物'),
            LIGHT: ('日出日落', '天空云海', '星空月色', '奇幻光影')}
_DETAIL = {
    '古迹古镇':'古城古迹', '古镇人文':'古城古迹', '古建筑':'古城古迹', '石窟':'古城古迹',
    '寺庙':'古城古迹', '城墙':'古城古迹', '博物馆展品':'文博展品', '雕塑石刻':'文博展品',
    '雕塑':'文博展品', '纪念碑':'文博展品', '石像':'文博展品',
    '花草植物':'植物', '野生动物':'动物', '古树':'植物', '昆虫':'动物',
    '天空云朵':'天空云海', '云海雾景':'天空云海', '云海':'天空云海', '云朵':'天空云海',
    '夜空':'星空月色', '星空银河':'星空月色', '月色':'星空月色', '星空':'星空月色',
    '彩虹':'奇幻光影', '特殊光影':'奇幻光影', '雷电':'奇幻光影',
    **{tag:FOLK for tag in FOLK_TAGS},
}
_CLASS = {
    '雪山冰川': MOUNTAIN, '山川峡谷': MOUNTAIN, '溶洞': MOUNTAIN, OLD_MOUNTAIN: MOUNTAIN,
    '海洋海岸': WATER, '湖泊河流': WATER, '瀑布': WATER, '湖面倒影': WATER,
    '草原森林': LAND, '沙漠戈壁': LAND, '花海田园': LAND, '公路旅途': LAND,
    '城市风光': CITY, '城市建筑': CITY, '建筑街景': CITY, '交通地标': CITY,
    '口岸大厅': CITY, '城市道路': CITY, '城市夜景': CITY, '桥梁': CITY,
    '动植物': LIFE, **{x:x for x in THEMES},
    **{name:group for group, names in _DETAILS.items() for name in names}
}
_PLACES = {
    MOUNTAIN: r'雪山|冰川|山峰|山脉|峡谷|山顶|雪峰|峭壁|山谷|溶洞|丹霞|石林|岩峰|绝壁',
    WATER: r'湖畔|湖滨|湖区|湖景|湖风景|湖$|海岸|海滨|海滩|瀑布|水库|河畔|江畔',
    LAND: r'草原|草甸|牧场|森林|林场|戈壁|沙漠|沙丘|花海|梯田|茶园|稻田|盘山路|公路|国道|省道|高速路',
    CITY: r'步行街|电视塔|口岸|航站楼|机场|车站|高铁站|大桥|立交|市民广场',
    CULTURE: r'古城|古镇|古村|古街|老街|古迹|古塔|佛塔|故宫|遗址|长城|寺庙|寺院|宫殿|石窟|城墙|[宫殿寺阁]$',
}
_GROUPS = {'peak':MOUNTAIN, 'water':WATER, 'land':LAND, 'road':LAND,
           'city':CITY, 'transit':CITY, 'ancient':CULTURE, 'exhibit':CULTURE,
           'plant':LIFE, 'animal':LIFE}
_SUBJECTS = {'ancient':'古城古迹', 'exhibit':'文博展品', 'plant':'植物', 'animal':'动物'}
_LIGHTS = {'cloud':'天空云海','night':'星空月色','sun':'日出日落','rays':'奇幻光影'}
_MEASURED = ('GPS原始定位', '用户手动确认')


def missing_detail(photo):
    """Return the first theme missing a valid subcategory. Older snapshots may contain only one
    primary and one secondary category.
    """
    primary = photo.get('theme')
    details = photo.get('themeDetails') or {}
    for title in photo.get('themes') or (primary,):
        if title in _DETAILS:
            detail = details.get(title, photo.get('themeDetail') if title == primary else None)
            if detail not in _DETAILS[title]:
                return title
    return ''


def needs_theme(photo):
    """The portrait album indicates photo type without confirming the subject."""
    names = photo.get('themes', [photo.get('theme')])
    return bool(photo.get('terrainPending') or not names
                or any(name not in THEMES and name != OLD_MOUNTAIN for name in names)
                or missing_detail(photo))


class _Choice(NamedTuple):
    title: str
    reason: str
    # Use adjacent photos only to break ties. An empty set means the individual image has no usable
    # cues.
    # 候选并列时才允许前后照片消歧。空集合表示没有可用的单张线索。
    candidates: tuple[str, ...]


class _Frame(NamedTuple):
    time: datetime
    offset: timedelta | None
    xy: tuple[float, float] | None
    choice: _Choice
    photo: dict


def _position(p):
    if p.get('cityCenter') or p.get('source') not in _MEASURED:
        return None
    x, y = p.get('lon'), p.get('lat')
    if type(x) in (int, float) and type(y) in (int, float) and 73 < x < 136 and 3 < y < 54:
        return x, y
    return None


def _clock(p):
    stamp = p.get('taken')
    if isinstance(stamp, str) and re.match(r'^\d{4}-\d\d-\d\d[T ]\d\d:\d\d', stamp):
        try:
            return datetime.fromisoformat(stamp)
        except ValueError:
            pass
    return None


def _sun_angle(t, xy):
    """Use NOAA's approximate solar elevation only to check sunrise and sunset. Assume UTC+8 for
    Chinese captures without a time zone.

    https://gml.noaa.gov/grad/solcalc/solareqns.PDF
    """
    lon, lat = xy
    hour = t.hour + t.minute/60 + t.second/3600
    offset = t.utcoffset()
    zone = offset.total_seconds()/3600 if offset is not None else 8
    gamma = 2*pi*(t.timetuple().tm_yday-1 + (hour-12)/24)/(366 if isleap(t.year) else 365)
    correction = 229.18*(.000075 + .001868*cos(gamma) - .032077*sin(gamma)
                         - .014615*cos(2*gamma) - .040849*sin(2*gamma))
    decl = (.006918 - .399912*cos(gamma) + .070257*sin(gamma)
            - .006758*cos(2*gamma) + .000907*sin(2*gamma)
            - .002697*cos(3*gamma) + .00148*sin(3*gamma))
    angle = radians((hour-zone)*15 + lon + correction/4 - 180)
    phi = radians(lat)
    vertical = sin(phi)*sin(decl) + cos(phi)*cos(decl)*cos(angle)
    return degrees(asin(max(-1., min(1., vertical))))


def _places(p):
    # Never substitute regions, notes, estimates or city centers for capture points. Proximity to a
    # museum does not imply an exhibit photo.
    if p.get('source') not in _MEASURED or p.get('cityCenter'):
        return ''
    for key in ('spot', 'area'):
        name = (p.get(key) or '')[:160]
        if re.search(r'博物[馆院]|纪念馆|美术馆', name):
            return ''
        matches = [theme for theme, pattern in _PLACES.items() if re.search(pattern, name)]
        if matches:
            return matches[0] if len(matches) == 1 else ''
    return ''


def _normalize(name, detail=''):
    detail = _DETAIL.get(detail, detail)
    if name == OLD_MOUNTAIN:
        name = MOUNTAIN
    if name == '动植物':
        name = LIFE
    if name == '城市人文':
        name = CULTURE if detail in _DETAILS[CULTURE] else CITY if detail == '城市建筑' else ''
    if name not in THEMES:
        return '', ''
    return name, detail if detail in _DETAILS.get(name, ()) else ''


def _lighting(p, tags, clock, xy, manual):
    """Daylight is only a cross-check. Sky or lighting must dominate the image. Time alone cannot
    establish a city night scene.
    """
    scores = p.get('_signals', {})
    angle = _sun_angle(clock,xy) if clock and xy else None
    near = angle is not None and -10 <= angle <= 12
    sunset = angle is None or -18 <= angle <= 25
    if '彩虹' in tags:
        return '奇幻光影', '彩虹 · 画面色带与自然彩虹特征吻合', True
    for i, t in enumerate(tags):
        label = _DETAIL.get(t,t)
        if label not in _DETAILS[LIGHT]:
            continue
        if label == '日出日落':
            if not sunset or (scores and not near and scores['sun'] < max(scores[k] for k in (*_GROUPS,*_LIGHTS))-15):
                continue
            if near:
                return label, '日出日落 · 拍摄时太阳接近地平线', True
        return label, t, i == 0
    if not scores:
        return '', '', False
    top = max(_LIGHTS,key=scores.get)
    value = scores[top]
    other = max(scores[k] for k in (*_GROUPS,'other'))
    if top == 'night' and (scores['brightness'] > 93 or angle is not None and angle > 5):
        return '', '', False
    if top == 'sun' and not sunset:
        return '', '', False
    gap = {'night':6, 'cloud':4, 'sun':-5 if near else 5, 'rays':10}[top]
    threshold = {'night':245, 'cloud':245, 'sun':240, 'rays':255}[top]
    if manual:
        gap, threshold = 2, 240
    if value < threshold or value-other < gap:
        return '', '', False
    title = _LIGHTS[top]
    return title, title + ' · 画面光影特征' + ('与太阳高度吻合' if top=='sun' and near else ''), value > other


def _scene(p, tags, hint, xy, legacy):
    """Score old subcategories, photo library subject cues, current visual scores and geographic
    evidence separately.
    """
    context = p.get('waterContext') if xy else None
    place = _places(p)
    s = p.get('_signals', {})
    votes, reasons, subs = {}, {}, {}
    def vote(name, weight, reason, sub=''):
        if legacy and name not in (CITY,CULTURE):
            return
        votes[name] = votes.get(name,0)+weight
        reasons.setdefault(name,[]).append(reason)
        if sub in _DETAILS.get(name,()):
            subs.setdefault(name,Counter())[sub] += weight

    ranked = []
    for tag in p.get('_visual', tags):
        sub = _DETAIL.get(tag,tag)
        title = _CLASS.get(sub)
        if not title or title == LIGHT or tag == '海洋海岸' and context == 'inland':
            continue
        if title in ranked or tag == '动植物' and any(_CLASS.get(t)==LAND for t in tags):
            continue
        vote(title, (10,7,5)[min(len(ranked),2)], tag, sub)
        ranked.append(title)
    name, sub = hint
    if name and name != LIGHT:
        # Legacy urban architecture suggestions often misclassify landscapes and monuments. Keep
        # stronger subject evidence.
        weight = 24 if not s and name == LIFE else 15 if not s or name == LIFE else 6 if name == CITY else 10
        vote(name, weight, '照片库主体判断', sub)
    if s:
        best = max(_GROUPS,key=s.get)
        peak = s[best]
        # Take the strongest cue per main category. Similarity compares candidates within one photo
        # and does not imply probability.
        # 每个主类只取最有力的一项。相似度用于比较这张照片的候选，不是置信概率。
        # When stars, clouds or light fill the frame, do not promote weak residual matches to
        # independent landscapes.
        if peak >= max(223,s['other']+3,max(s[k] for k in _LIGHTS)-16):
            strongest = {}
            for key, group in _GROUPS.items():
                if group not in strongest or s[key] > s[strongest[group]]:
                    strongest[group] = key
            runner = max(s[k] for k in strongest.values() if _GROUPS[best]!=_GROUPS[k])
            for group, key in strongest.items():
                delta = peak - s[key]
                if delta > 12 or s[key] < 219:
                    continue
                # Weight the two leading groups equally within two points so vocabulary order cannot
                # break a tie.
                # 前两组只差两分以内时等权，避免词表顺序决定归属。
                weight = 11 if peak-runner<=2 and delta<=2 else (
                    14+min(9,(peak-runner)//2) if key == best else max(1,11-delta))
                if key == best and peak < 234 and peak-runner < 7:
                    weight = 6
                reason = {'road':'旷野公路','transit':'交通与公共建筑'}.get(key, _SUBJECTS.get(key,group))
                vote(group,weight,'画面主体 · '+reason,_SUBJECTS.get(key,''))
    if not votes and place and not s and '_visual' not in p:
        vote(place, 6, '依据具体景点名称', '古城古迹' if place==CULTURE else '')
    elif place in votes:
        vote(place, 6, '景点名称吻合', '古城古迹' if place==CULTURE else '')
    elif place == CULTURE and CITY in votes and not s and not name:
        vote(CULTURE, 15, '历史建筑景点与建筑画面吻合', '古城古迹')
    if context in ('lake','lakeNearby','river') and WATER in votes:
        vote(WATER, 11 if context=='lake' else 5, '拍摄点附近有水系')
    if not votes:
        return _Choice('', '暂未判断出主要景观', ()), ''
    winner = max(votes,key=votes.get)
    # Use the visual ranking of legacy tags to distinguish distant livestock, flower fields and
    # plants as subjects.
    if not s and not name and ranked and ranked[0] in (LAND,LIFE) and winner in (LAND,LIFE):
        winner = ranked[0]
    candidates = tuple(k for k in votes if votes[winner]-votes[k] <= 4)
    tied = len(candidates)>1
    if (s and (votes[winner] < 12 or tied and votes[winner]-max(v for k,v in votes.items() if k!=winner)<4)
            or not s and tied and set(candidates) in ({CITY,CULTURE}, {MOUNTAIN,WATER}) and not context):
        return _Choice('', '主体线索接近，待确认' if tied else '画面主体不明确', candidates if tied else ()), ''
    options = subs.get(winner,Counter()).most_common()
    detail = options[0][0] if options and (len(options)==1 or options[0][1]-options[1][1]>=4) else ''
    return _Choice(winner,' · '.join(reasons[winner]),candidates), detail


def _close(a, b):
    x, y = a
    return 111195*hypot((x-b[0])*cos(radians(y)), y-b[1]) <= 150


def assign_themes(photos, overrides, suggestions=None, *, manual_lights=None):
    """Change only gallery membership. The library's solo portrait selection still determines the
    portrait album independently.
    """
    frames = []
    for p in photos:
        pid = p['id']
        clock, xy = _clock(p), _position(p)
        if p.get('_pinned'):
            if clock:
                saved = _Choice(p['theme'],p['themeReason'],(p['theme'],))
                frames.append(_Frame(clock.replace(tzinfo=None),clock.utcoffset(),xy,saved,p))
            continue
        raw = overrides.get(pid,'')
        original, _, detail = raw.partition('/')
        manual, sub = _normalize(original,detail)
        legacy = original == '城市人文'
        p['themeManual'] = bool(manual or legacy)
        hint = _normalize(*(suggestions or {}).get(pid, ('','')))
        tags = p.get('tags') or ()
        visual = p.get('_visual',tags)
        light, why, dominant = _lighting(p, ['彩虹'] if '彩虹' in tags else visual, clock, xy, manual==LIGHT)
        choice, child = _scene(p, tags, hint, xy, legacy)
        # Require visual evidence of a performance. Place names, notes and nighttime timestamps
        # cannot establish one.
        folk = next((tag for tag in FOLK_TAGS if tag in tags), '')
        panorama=p.get('_panorama')
        if panorama in (MOUNTAIN,WATER,LAND) and folk in ('经幡','转经筒','经文石') and not legacy:
            choice,child=_Choice(panorama,'自然全景清晰 · '+folk+'作为前景',(panorama,)),''
        elif folk:
            choice, child = _Choice(CULTURE,'画面主体 · '+folk,(CULTURE,)), FOLK
        elif ROAD_MARKER in tags and not legacy:
            choice, child = _Choice(LAND,ROAD_MARKER,(LAND,)), ''
        if not p['themeManual'] and p.get('_terrain') and set(choice.candidates)=={MOUNTAIN,LAND}:
            p['_terrainPair'] = True
        if not light and hint[0]==LIGHT and hint[1]:
            light, why = hint[1], '照片库光影判断'
        if folk in PERFORMANCES:
            light = ''
        if manual:
            if not sub:
                if manual == LIGHT:
                    sub = light
                elif choice.title == manual:
                    sub = child
                elif hint[0]==manual:
                    sub = hint[1]
            choice, child = _Choice(manual, '手动指定', (manual,)), sub
        elif legacy:
            choice = _Choice(choice.title,'原手动城市人文 · '+choice.reason,choice.candidates)
        memberships = [choice.title] if choice.title else []
        details = {choice.title:child} if choice.title and child else {}
        p.pop('manualLight',None)
        extra = (manual_lights or {}).get(pid)
        if manual and manual != LIGHT and extra in _DETAILS[LIGHT]:
            memberships.append(LIGHT)
            details[LIGHT] = p['manualLight'] = extra
        elif light and not p['themeManual']:
            memberships.insert(0 if dominant else len(memberships), LIGHT)
            details[LIGHT] = light
            if memberships[0] == LIGHT:
                choice = _Choice(LIGHT,why,(LIGHT,))
        p.update(theme=choice.title, themeReason=choice.reason, themes=memberships, themeDetails=details)
        p.pop('_signals', None)
        p.pop('_visual', None)
        if clock:
            frames.append(_Frame(clock.replace(tzinfo=None), clock.utcoffset(), xy, choice, p))

    # Require both surrounding frames to agree within four minutes and 150 m in the same city. Never
    # propagate inferred results.
    # 同城、四分钟内且相距不超过 150 米的前后两帧同时支持时才辅助判断，不能级联。
    frames.sort(key=lambda f: f.time)
    count = Counter(f.time for f in frames)
    for i in range(1,len(frames)-1):
        now, zone, xy, own, p = frames[i]
        if not xy or p['themeManual'] or len(own.candidates)==1 or LIGHT in p['themes']:
            continue
        left, right = frames[i-1], frames[i+1]
        match = left.choice.title
        if (not match or match in (LIFE,LIGHT) or match!=right.choice.title
                or own.candidates and match not in own.candidates):
            continue
        if not all(pos and count[t]==1 and t.date()==now.date() and offset==zone
                   and 0 < abs((now-t).total_seconds()) <= 240
                   and len(vote.candidates)==1 and _close(xy,pos)
                   and other.get('province')==p.get('province') and other.get('city')==p.get('city')
                   for t, offset, pos, vote, other in (left,right)):
            continue
        if match != p['theme']:
            p['themeDetails'] = {}
        p.update(theme=match,themes=[match],themeReason='前后同地拍摄的两张照片主题一致')
    for p in photos:
        p['themeDetail'] = p['themeDetails'].get(p['theme'],'')
        p['themePending'] = needs_theme(p)
````

</details>

<details>
<summary><code>m3/time_notes.py</code></summary>

````python
"""Store only explicitly chosen date precision or membership. Preserve original timestamps and
filename clues.
"""
from contextlib import contextmanager
from datetime import date, datetime
import json
import os
from pathlib import Path
import re
import stat
import tempfile

from m1.reader import verify_chain
from m3.albums import _digest

FILE = 'times.json'
CORRECTIONS = 'time_corrections.json'
_LIMIT = 16_000_000
STATUS = {'assign':'assigned', 'confirm':'confirmed', 'separate':'separate', 'defer':'defer'}


class TimeError(ValueError):
    pass


def valid_time(v, *, check_future=True):
    if not isinstance(v,str) or not re.fullmatch(r'[0-9]{4}(?:-[0-9]{2}(?:-[0-9]{2})?)?',v):
        return False
    try:
        # Check calendar validity without generating or saving missing months or days.
        if int(v[:4]) < 1900 or len(v)>=7 and not 1<=int(v[5:7])<=12:
            return False
        if len(v)==10:
            date.fromisoformat(v)
        return not check_future or v <= date.today().isoformat()[:len(v)]
    except ValueError:
        return False


def valid_correction(v, *, check_future=True):
    if valid_time(v,check_future=check_future):
        return True
    if not isinstance(v,str) or not re.fullmatch(r'[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}(?::[0-9]{2})?',v):
        return False
    try:
        stamp=datetime.fromisoformat(v)
    except ValueError:
        return False
    return stamp.year>=1900 and (not check_future or stamp<=datetime.now())


def _valid(r,correction=False):
    if not isinstance(r,dict) or not isinstance(r.get('at'),str) or len(r['at'])>40:
        return False
    if correction:
        return (set(r)=={'mode','at','value'} and r['mode']=='confirm'
                and valid_correction(r['value'],check_future=False))
    if r.get('mode')=='assign':
        return (set(r)=={'mode','at','anchors'} and isinstance(r['anchors'],list)
                and 1<=len(r['anchors'])<=12 and all(map(_digest,r['anchors'])))
    if r.get('mode')=='confirm':
        return set(r)=={'mode','at','value'} and valid_time(r['value'],check_future=False)
    return r.get('mode') in ('separate','defer') and set(r)=={'mode','at'}


def read(path):
    try:
        info=verify_chain(path)
    except FileNotFoundError:
        return {}
    error='时间核对记录异常，已保留原记录，请先检查本机备份。'
    if not stat.S_ISREG(info.st_mode) or info.st_nlink!=1 or not 0<info.st_size<=_LIMIT:
        raise TimeError(error)
    try:
        with path.open('rb') as f:
            data=json.loads(f.read(info.st_size+1))
        if isinstance(data,dict) and all(_digest(h) and _valid(row,path.name==CORRECTIONS) for h,row in data.items()):
            return data
    except (RecursionError, ValueError):
        pass
    raise TimeError(error)


def effective(path):
    """Use these values only for display and search. Selection continues to read the original
    dates.
    """
    records=read(path)
    records.update({h:dict(row,override=True) for h,row in read(path.with_name(CORRECTIONS)).items()})
    return records


def apply_corrections(photos,index,records):
    """Apply manual time corrections after locked theme calculations. Never use a manual date as
    capture evidence.
    """
    if not records:
        return
    for p in photos:
        row=records.get(index[p['id']][0])
        if not row:
            continue
        value=row['value']
        p.update(originalTaken=p['taken'],taken='',confirmedTime=value,timeOverride=True,
                 timeStatus='confirmed',captureDay=value[:10] if len(value)>=10 else '',dateHint='')
        p.pop('linkedTime',None)
        p.pop('timeTargets',None)
    photos.sort(key=lambda p:(p.get('confirmedTime') or p['taken'],p['id']),reverse=True)


@contextmanager
def edit_lock(folder, *, theme=False):
    """Serialize theme and time writes across windows to prevent conflicting updates."""
    verify_chain(folder.parent)
    folder.mkdir(exist_ok=True)
    verify_chain(folder)
    path=folder/('theme-edit.lock' if theme else 'time-edit.lock')
    try:
        st=verify_chain(path)
        if not stat.S_ISREG(st.st_mode) or st.st_nlink!=1:
            raise TimeError('记录锁异常。')
    except FileNotFoundError:
        pass
    with path.open('a+b') as lock:
        lock.seek(0)
        if os.name=='nt':
            import msvcrt
            msvcrt.locking(lock.fileno(),msvcrt.LK_NBLCK,1)
        else:
            import fcntl
            fcntl.flock(lock,fcntl.LOCK_EX|fcntl.LOCK_NB)
        yield


def replace(path, before, after, *, companion=None):
    if (not before or set(before)!=set(after) or len(after)>48
            or any(not _digest(h) or r is not None and not _valid(r,path.name==CORRECTIONS) for h,r in after.items())):
        raise TimeError('请核对选中的照片和时间。')
    with edit_lock(path.parent):
        if companion is not None:
            peer=read(path.with_name(FILE if path.name==CORRECTIONS else CORRECTIONS))
            if any(peer.get(h)!=prev for h,prev in companion.items()):
                raise TimeError('已在其他窗口修改，请刷新后重试。')
        book=read(path)
        if any(book.get(h)!=prev for h,prev in before.items()):
            raise TimeError('已在其他窗口修改，请刷新后重试。')
        for h,r in after.items():
            if r is None:
                book.pop(h,None)
            else:
                book[h]=r
        buf=json.dumps(book,ensure_ascii=False,separators=(',',':')).encode()
        if len(buf)>_LIMIT:
            raise TimeError('时间记录过大，请先备份。')
        with tempfile.NamedTemporaryFile(dir=path.parent,prefix='time-',delete=False) as f:
            try:
                f.write(buf)
                f.flush()
                os.fsync(f.fileno())
                f.close()
                os.replace(f.name,path)
            finally:
                f.close()
                Path(f.name).unlink(missing_ok=True)


def prepare(photos, index, records, dates):
    """Use only complete manual dates for daily grouping. For album-only choices, pass just an
    in-process anchor ID.

    只有完整的人工日历日参与按日分组。只选相册时仅传进程内锚点编号。
    """
    ids={h:i for i,(h,_) in index.items()}
    for p in photos:
        if p['captureDay']:
            continue
        h=index[p['id']][0]
        row=records.get(h,{})
        value=row.get('value','')
        hint=dates.get(h,'')
        p.update(timeStatus=STATUS.get(row.get('mode'),'pending'),confirmedTime=value,
                 dateHint=hint if valid_time(hint) else '')
        if len(value)==10:
            p['captureDay']=value
        if 'anchors' in row:
            p['timeTargets']=[ids[a] for a in row['anchors'] if a in ids]


def new_record(change, anchors=()):
    if isinstance(change,dict):
        mode=change.get('mode')
        at=datetime.now().isoformat(timespec='microseconds')
        if set(change)=={'mode'}:
            if mode=='reset':
                return None
            if mode in ('separate','defer'):
                return dict(mode=mode,at=at)
        elif mode=='confirm' and set(change)=={'mode','value'} and valid_time(change['value']):
            return dict(mode=mode,at=at,value=change['value'])
        elif mode=='assign' and set(change)=={'mode','album'} and anchors:
            return dict(mode=mode,at=at,anchors=list(anchors)[:12])
    raise TimeError('请选择同城相册，或填写有效且不晚于今天的年、年月或日期。')
````

</details>

<details>
<summary><code>m3/water_layer.py</code></summary>

````python
"""Map water features. Read only approved lake polygons and river lines. Omit lake names,
coastlines and other properties.
"""
from base64 import b64encode
from hashlib import sha256
import json
from pathlib import Path
import stat
import struct

from geo import _display_point
from m1.reader import verify_chain
from m3.hydro import DIGEST, WATER_FILE


_MAX_BYTES = 8_000_000
_MAX_POINTS = 250_000
_MAX_SHAPES = 4096
_POINT = struct.Struct('<ff')


def _encode(data):
    """Little-endian WTR1 header with lake ring and river line counts. Each record holds a point
    count and float32 longitude-latitude pairs.
    """
    lakes, rivers = data['lakes'], data['rivers']
    if not isinstance(lakes, list) or not isinstance(rivers, list) or len(lakes)+len(rivers) > _MAX_SHAPES:
        raise ValueError('水系图层结构异常')
    counts = [0, 0]
    buf = bytearray(12)
    total = 0
    for kind, shapes in enumerate((lakes, rivers)):
        for item in shapes:
            if not kind:
                _, path = item
            else:
                path = item
            if (not isinstance(path, list) or len(path) < (2 if kind else 4)
                    or not kind and path[0] != path[-1]):
                raise ValueError('水系几何异常')
            total += len(path)
            if total > _MAX_POINTS:
                raise ValueError('水系超出容量')
            for x, y in path:
                if not (type(x) in (int, float) and type(y) in (int, float) and 70 < x < 142 and 0 < y < 57):
                    raise ValueError('水系坐标异常')
            xs, ys = zip(*path)
            # Discard geometry far outside the map. Keep cross-border rivers continuous until
            # clipping them to administrative polygons.
            if max(xs) < 73 or min(xs) > 136 or max(ys) < 2 or min(ys) > 54:
                continue
            counts[kind] += 1
            buf.extend(struct.pack('<I', len(path)))
            # The pinned water index has no vertices in Hong Kong, Macao or Taiwan. Inland features
            # use the same display coordinates as mainland photos.
            for x, y in path:
                buf.extend(_POINT.pack(*_display_point(x, y)))
    if not any(counts):
        return ''
    struct.pack_into('<4sII', buf, 0, b'WTR1', *counts)
    return b64encode(buf).decode('ascii')


def water_layer(root):
    """Only accept a project root supplied by the host. Keep other layers visible when water data
    is missing or invalid.
    """
    try:
        path = Path(root).absolute() / '.local' / 'm3' / WATER_FILE
        info = verify_chain(path)
        if stat.S_ISREG(info.st_mode) and info.st_nlink == 1 and 0 < info.st_size < _MAX_BYTES:
            with path.open('rb') as f:
                raw = f.read(info.st_size+1)
            if len(raw) == info.st_size and sha256(raw).hexdigest() == DIGEST:
                return dict(ok=True, data=_encode(json.loads(raw)))
    except (OSError, ValueError, KeyError, TypeError, OverflowError, RecursionError):
        pass
    return dict(ok=True, data='')
````

</details>
