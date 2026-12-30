# Manual review and corrections · 人工复核与校正

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m1/album_review.py</code></summary>

````python
"""Review one indexed photo by content ID without initializing the library or modifying source files."""
from contextlib import closing
from datetime import datetime
import json
from pathlib import Path
import re
import sqlite3
import stat
from uuid import uuid4

from .reader import verify_chain


class ReviewError(ValueError):
    pass


def _latest(db):
    """Offer undo only if exclusion is still the latest edit. Later manual changes take precedence."""
    if not db.execute("SELECT 1 FROM sqlite_master WHERE type='table' AND name='edits'").fetchone():
        return None
    return db.execute("""SELECT e.id,e.pid,p.hash,e.changes FROM edits e JOIN photos p ON p.id=e.pid
        WHERE e.changes LIKE '%"albumReject"%' AND p.manual='其他' AND p.manual_pick=0
        AND NOT EXISTS(SELECT 1 FROM edits n WHERE n.pid=e.pid AND n.id>e.id)
        ORDER BY e.id DESC LIMIT 1""").fetchone()


def latest_reject(db):
    row = _latest(db)
    return (row[0], row[2]) if row else None


def _old(db, pid, manual, pick, favorite, curated):
    reviewed = False
    for (raw,) in db.execute('SELECT changes FROM edits WHERE pid=? ORDER BY id DESC', (pid,)):
        change = json.loads(raw)
        if 'manual' in change:
            reviewed = change['manual'] == manual and change.get('review') is True
            break
    active = curated and bool(db.execute("""SELECT 1 FROM curation_override c JOIN photos p ON p.id=c.pid
        WHERE c.pid=? AND c.digest=p.hash AND c.kind=p.manual""", (pid,)).fetchone())
    return dict(label=manual, pick=pick, favorite=favorite, reviewed=reviewed, active=active)


def _elect(db, group):
    # Follow Library.elect's group preference order without loading models or starting the import
    # queue.
    top = db.execute("""SELECT id FROM library WHERE sim=? ORDER BY
         (kind IN ('风景照','单人照') AND manual_pick IS NOT 0) DESC,
         chosen DESC,(manual_pick IS 1) DESC,favorite DESC,stars DESC,picked DESC,
         score DESC,coalesce(json_extract(meta,'$.width')*json_extract(meta,'$.height'),0) DESC,
         id ASC LIMIT 1""", (group,)).fetchone()
    if top:
        db.execute('UPDATE photos SET best=(id=?) WHERE sim=?', (top[0],group))


def _backup(path):
    folder = path.parent/'backups'
    folder.mkdir(exist_ok=True)
    verify_chain(folder)
    target = folder / ('旅行相册复核前_' + datetime.now().strftime('%Y%m%d_%H%M%S_') + uuid4().hex[:10]+'.sqlite3')
    with target.open('xb'):
        pass
    # The caller holds a write transaction. Back up the committed WAL snapshot over a separate read-
    # only connection.
    with closing(sqlite3.connect(path.as_uri()+'?mode=ro', uri=True,timeout=3)) as src, \
         closing(sqlite3.connect(target.as_uri()+'?mode=rw',uri=True)) as dest:
        src.backup(dest)
        if (dest.execute('PRAGMA quick_check').fetchone()[0] != 'ok'
                or dest.execute('SELECT count(*) FROM photos').fetchone() !=
                src.execute('SELECT count(*) FROM photos').fetchone()):
            raise ReviewError('备份校验没有通过，照片库未更改。')
    return target


def _identity(path):
    info = verify_chain(path)
    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1:
        raise ReviewError('索引文件不可用。')
    for ext in ('-wal', '-shm', '-journal'):
        try:
            side = verify_chain(Path(str(path)+ext))
            if not stat.S_ISREG(side.st_mode) or side.st_nlink != 1:
                raise ReviewError('索引文件不可用。')
        except FileNotFoundError:
            continue
    return info.st_dev, info.st_ino


def display_state(db, digest, tables):
    """Store automatic visibility decisions separately for places, the library and the review panel."""
    state = {}
    for table, columns, name in (
            ('travel_frozen', 'kind,selected', 'frozen'),
            ('travel_groups', 'cluster,priority', 'group'),
            ('travel_scope', 'source,reason', 'scope')):
        if table in tables:
            record = db.execute(f'SELECT {columns} FROM {table} WHERE digest=?', (digest,)).fetchone()
            state[name] = list(record) if record else None
    return state


def _place_state(db, digest, tables):
    """Keep only the previous state needed for review. Omit images, locations and paths."""
    row = db.execute("""SELECT id,kind,selected,manual,manual_pick,favorite,last_edit
                        FROM library WHERE hash=?""", (digest,)).fetchone()
    if not row:
        raise ReviewError('照片已变动，请刷新地图。')
    pid, kind, selected, manual, pick, favorite, stamp = row
    state = _old(db, pid, manual, pick, favorite, 'curation_override' in tables)
    state.update(kind=kind, selected=selected, stamp=stamp)
    state.update(display_state(db, digest, tables))
    return pid, state


def pin_include(db, digest, state, kind):
    # Review triggers update locked photos individually. Detach only newly selected hidden variants.
    # Keep a visible representative in its group when relabeling it, so no sibling becomes selected by
    # accident.
    # 已经展示的代表改分类须留在原组，以免未点选的其他同组照片被自动补进精选。
    if state.get('frozen'):
        return
    if not state['selected'] and state.get('group'):
        db.execute('DELETE FROM travel_groups WHERE digest=?', (digest,))
    if 'frozen' in state:
        db.execute("""INSERT INTO travel_frozen(digest,original_kind,original_pick,kind,selected)
                      VALUES(?,?,?,?,1)""", (digest, state['kind'], state['selected'], kind))
    elif state.get('scope') and state['scope'][1]:
        db.execute("UPDATE travel_scope SET reason='' WHERE digest=?", (digest,))


def undo_pin(db, digest, state):
    from . import frozen
    if state.get('frozen'):
        frozen.restore(db, digest, state['frozen'])
        return
    if 'frozen' in state:
        db.execute('DELETE FROM travel_frozen WHERE digest=?', (digest,))
    elif state.get('scope') and state['scope'][1]:
        db.execute('UPDATE travel_scope SET reason=? WHERE digest=?', (state['scope'][1], digest))
    if not state['selected'] and state.get('group'):
        cluster, priority = state['group']
        if type(cluster) is not int or type(priority) is not int:
            raise ReviewError('分组记录无效，操作已回退。')
        db.execute('INSERT INTO travel_groups(digest,cluster,priority) VALUES(?,?,?)',
                   (digest, cluster, priority))


class AlbumReview:
    def __init__(self, home):
        self.path = home / 'travel.sqlite3'
        self.protected = None

    def reject(self, digest):
        self._update(digest, None)

    def restore(self, ticket):
        if not ticket:
            raise ReviewError('没有可以撤销的不收录操作。')
        self._update(ticket[1], ticket)

    def include(self, digest, kind):
        """Include the photo shown in the place viewer and return an undo token for the local backend."""
        if kind not in ('单人照', '风景照'):
            raise ReviewError('请选择单人照或风景照。')
        return self._place_change(digest, kind, None)

    def undo_include(self, ticket):
        if (not isinstance(ticket, tuple) or len(ticket) != 2
                or type(ticket[0]) is not int or not 0 < ticket[0] < 2**63):
            raise ReviewError('没有可以撤销的收录操作。')
        self._place_change(ticket[1], None, ticket[0])

    def _place_change(self, digest, kind, edit):
        if not isinstance(digest, str) or not re.fullmatch('[0-9a-f]{64}', digest):
            raise ReviewError('无效的照片标识。')
        try:
            identity = _identity(self.path)
            with closing(sqlite3.connect(self.path.as_uri()+'?mode=rw', uri=True, timeout=4)) as db, db:
                db.execute('PRAGMA trusted_schema=OFF')
                db.execute('PRAGMA foreign_keys=ON')
                db.execute('BEGIN IMMEDIATE')
                if (_identity(self.path) != identity
                        or db.execute('PRAGMA user_version').fetchone()[0] not in (1, 2)):
                    raise ReviewError('照片库已变化，请刷新地图。')
                tables = {r[0] for r in db.execute("SELECT name FROM sqlite_master WHERE type='table'")}
                pid, state = _place_state(db, digest, tables)
                if edit is None:
                    if state['selected']:
                        raise ReviewError('这张照片已收录，请刷新地图。')
                    if state['pick'] == 0 or state['label'] not in (None, '风景照', '单人照'):
                        raise ReviewError('这张照片已手动排除，请刷新地图。')
                    label, pick, reviewed = kind, 1, True
                    event = dict(placeInclude=state)
                else:
                    latest = db.execute('SELECT id,changes FROM edits WHERE pid=? ORDER BY id DESC LIMIT 1',
                                        (pid,)).fetchone()
                    change = json.loads(latest[1]) if latest and latest[0] == edit else {}
                    if (not state['selected'] or change.get('placeAfter') != state
                            or 'placeInclude' not in change):
                        raise ReviewError('这张照片已有其他修改，请刷新地图。')
                    old = change['placeInclude']
                    label, pick, reviewed = old['label'], old['pick'], old['reviewed']
                    if (label not in (None,'风景照','单人照','多人照','待确认','文档','截图','其他','低质量')
                            or pick not in (None, 0, 1) or type(reviewed) is not bool or old['selected']):
                        raise ReviewError('原收录记录异常，已保留当前状态。')
                    event = dict(placeUndo=edit)
                if self.protected != identity:
                    _backup(self.path)
                    self.protected = identity

                def others():
                    return db.execute("""SELECT id,hash,kind,selected,manual,manual_pick,favorite,stars,note,
                                        last_edit,sim,burst,best,chosen FROM library WHERE id<>? ORDER BY id""",
                                      (pid,)).fetchall()

                before = others()
                at = datetime.now().isoformat(timespec='microseconds')
                if edit is None:
                    pin_include(db, digest, state, kind)
                db.execute('UPDATE photos SET manual=?,manual_pick=?,last_edit=? WHERE id=? AND hash=?',
                           (label, pick, at, pid, digest))
                if edit is not None:
                    undo_pin(db, digest, old)
                    if 'curation_override' in tables and not old['active']:
                        db.execute('DELETE FROM curation_override WHERE pid=?', (pid,))
                # Record only this photo's manual edit. Leave group preferences and learning
                # untouched.
                event.update(manual=label, manual_pick=pick, review=reviewed)
                _, after = _place_state(db, digest, tables)
                after['reviewed'] = reviewed
                if edit is None:
                    event['placeAfter'] = after
                    valid = after['kind'] == kind and after['selected'] == 1
                else:
                    valid = after == dict(old, stamp=at)
                if not valid or others() != before:
                    raise ReviewError('收录结果或分组已变化，操作已回退。')
                record = db.execute('INSERT INTO edits(pid,changes,stamp) VALUES(?,?,?)',
                                    (pid, json.dumps(event,ensure_ascii=False,separators=(',',':')), at))
                return record.lastrowid, digest
        except ReviewError:
            raise
        except (OSError, sqlite3.Error, TypeError, KeyError, ValueError, AttributeError, IndexError) as exc:
            raise ReviewError('未能保存本次收录修改，请刷新照片库后重试。') from exc

    def _update(self, digest, ticket):
        from . import frozen, recent
        identity = _identity(self.path)
        with closing(sqlite3.connect(self.path.as_uri()+'?mode=rw',uri=True,timeout=4)) as db, db:
            db.execute('PRAGMA trusted_schema=OFF')
            db.execute('PRAGMA foreign_keys=ON')
            db.execute('BEGIN IMMEDIATE')
            if db.execute('PRAGMA user_version').fetchone()[0] not in (1,2) or not db.execute(
                    "SELECT 1 FROM sqlite_master WHERE type='view' AND name='library'").fetchone():
                raise ReviewError('照片库版本不匹配，未执行操作。')
            row = db.execute("""SELECT id,manual,manual_pick,favorite,sim,selected,kind FROM library
                                WHERE hash=?""", (digest,)).fetchone()
            if not row or (not ticket and (not row[5] or row[6] not in ('风景照','单人照'))):
                raise ReviewError('这张照片已不在精选中，请刷新。')
            pid, manual, pick, favorite, group, _, _ = row
            curated = bool(db.execute("SELECT 1 FROM sqlite_master WHERE name='curation_override' AND type='table'").fetchone())
            if ticket:
                latest = _latest(db)
                if not latest or (latest[0],latest[2]) != ticket or latest[1] != pid:
                    raise ReviewError('照片已经在别处编辑，请刷新后再试。')
                old = json.loads(latest[3])['albumReject']
                label, choice, star, reviewed = old['label'], old['pick'], old['favorite'], old['reviewed']
                if (label not in (None,'风景照','单人照') or choice not in (0,1,None)
                        or star not in (0,1) or type(reviewed) is not bool or type(old['active']) is not bool):
                    raise ReviewError('原分类记录无效，未做修改。')
                event = dict(albumRestore=latest[0])
            else:
                label, choice, star, reviewed = '其他', 0, 0, True
                event = dict(albumReject=_old(db,pid,manual,pick,favorite,curated),
                             recentFrom=dict(kind=row[6],favorite=favorite))
                protected=frozen.old(db,digest)
                if protected:
                    event['albumReject']['frozen']=protected
            if self.protected != identity:
                _backup(self.path)
                self.protected = identity
            at = datetime.now().isoformat(timespec='seconds')
            db.execute('UPDATE photos SET manual=?,manual_pick=?,favorite=?,last_edit=? WHERE id=? AND hash=?',
                       (label,choice,star,at,pid,digest))
            if ticket:
                frozen.restore(db,digest,old.get('frozen'))
            if ticket and curated and not old['active'] and not reviewed:
                db.execute('DELETE FROM curation_override WHERE pid=?', (pid,))
            if group is not None:
                _elect(db, group)
            event.update(manual=label,manual_pick=choice,favorite=star,review=reviewed)
            if not ticket:
                recent.mark_release(db,event,pid,digest,at)
            db.execute('INSERT INTO edits(pid,changes,stamp) VALUES(?,?,?)',
                       (pid,json.dumps(event,ensure_ascii=False,separators=(',',':')),at))
            selected = db.execute('SELECT selected FROM library WHERE id=?',(pid,)).fetchone()
            if not selected or bool(selected[0]) != bool(ticket):
                raise ReviewError('照片分组或精选结果已变化，操作已回退。请到照片库人工复核。')
````

</details>

<details>
<summary><code>m1/photo_editor.py</code></summary>

````python
"""Review one travel album photo through the review panel's write path without importing or scanning."""
from contextlib import closing
import json
import re
from uuid import uuid4

from .album_review import ReviewError
from .reviewdesk import ReviewDesk, FIELDS, CHOICES, _db, locate_all
from m3.time_notes import TimeError


def _row(desk, digest):
    with closing(_db(desk.media)) as db:
        row = db.execute("""SELECT id,hash,taken,kind,meta,score AS rank FROM library
                            WHERE hash=? AND selected=1 AND kind IN ('单人照','风景照')""",
                         (digest,)).fetchone()
        group=False
        if desk.friend and row and row['kind']=='单人照':
            from m9.library import GROUP
            group=bool(db.execute('SELECT 1 FROM library WHERE hash=? AND '+GROUP, (digest,)).fetchone())
    if not row:
        raise ReviewError('这张照片已不在旅行精选，请刷新。')
    return dict(row, meta=json.loads(row['meta']), pick=True, albumKind=row['kind'], group=group)


def _manual(desk, digest):
    if desk.travel.is_file():
        with closing(_db(desk.travel)) as db:
            row = db.execute('SELECT manual FROM images WHERE hash=?', (digest,)).fetchone()
            return row[0] if row else None
    return None


class PhotoEditor:
    def __init__(self, private):
        self.desk = ReviewDesk(private)
        self.ticket = None

    def close(self):
        self.desk.close()

    def begin(self, digest, field):
        self.ticket = None
        if field not in ('time', 'place', 'choice'):
            raise ReviewError('请选择要修改的项目。')
        desk = self.desk
        row = _row(desk, digest)
        result = dict(token=uuid4().hex)
        if field == 'time':
            try:
                desk.times.load()
                desk.times.describe(row)
            except TimeError as exc:
                raise ReviewError(str(exc)) from exc
            desk.times.remember(row)
            result.update(confirmedTime=row['confirmedTime'], taken=row['taken'],
                          previousTime=row['previousTime'], timeOverride=row['timeOverride'])
        elif field == 'place':
            row['albumPlace'] = _manual(desk, digest)
            result.update(provinces=desk.catalog)
        else:
            result.update(kind='合照' if row['group'] else row['kind'])
        self.ticket = (result['token'], field, row)
        return result

    def save(self, digest, token, field, value):
        if not self.ticket or self.ticket[:2] != (token, field) or self.ticket[2]['hash'] != digest:
            raise ReviewError('请重新打开这张照片的修改窗口。')
        desk, row = self.desk, self.ticket[2]
        live = _row(desk, digest)
        if any(live[k] != row[k] for k in live):
            raise ReviewError('照片已更新，请刷新后重试。')
        if field == 'choice':
            choices=('me','nature','group') if desk.friend else ('me','nature')
            current='group' if row['group'] else 'me' if row['kind']=='单人照' else 'nature'
            if value not in choices or value==current:
                raise ReviewError('请选择要改成的照片类型。')
        elif field == 'time':
            if (not isinstance(value, dict) or value.get('mode') not in ('confirm','reset')
                    or value.get('mode') == 'reset' and not (row['timeOverride'] or row['confirmedTime'])):
                raise ReviewError('请填写拍摄时间。')
        elif field == 'place':
            if (not isinstance(value, dict) or set(value) != set(FIELDS)
                    or any(not isinstance(t, str) or len(t)>120 or re.search(r'[\x00-\x1f/\\]|^\s*[a-zA-Z]:', t)
                           for t in value.values())
                    or value['province'] not in desk.catalog
                    or value['city'] and value['city'] not in desk.catalog[value['province']]):
                raise ReviewError('请检查省市和地点名称。')
            desk.geo = locate_all([row],general=True) if desk.friend else locate_all([row])
        desk.data = {row['id']:row}
        reply = desk.call('edit', {'ids':[row['id']], field:value})
        if not reply['ok']:
            raise ReviewError(reply['error'])
        self.ticket = None
````

</details>

<details>
<summary><code>m1/place_review.py</code></summary>

````python
"""Review locations from metadata alone. Never read images, write the database or infer coordinates."""
from __future__ import annotations

from bisect import bisect_left
from collections import defaultdict
from datetime import date, datetime
from functools import lru_cache
from math import cos, inf, radians, sqrt
import re
import unicodedata

import geo
from m2 import grouping, places


_DALIAN = ('辽宁省', '大连市')
_NAMES = re.compile(
    r'大连(?!路|街|道|巷|银行|大学)|旅顺口|金石滩|棒棰岛|棒槌岛|星海广场|老虎滩海洋公园|周水子机场'
    r'|(?<![a-z])da[ _-]?lian(?![a-z])', re.I)
_DATE = re.compile(
    r'^(?:(?:IMG|PXL|MVIMG|DSC|VID|mmexport)[ _-]*)?((?:19|20)\d\d)[_.-]?'
    r'(0[1-9]|1[012])[_.-]?([0-3]\d)(?!\d{7})', re.I)


def _names(values):
    if isinstance(values, str):
        values = [values]
    return [unicodedata.normalize('NFKC', re.split(r'[/\\]', n)[-1])
            for n in (values or ()) if isinstance(n, str)]


def _file_days(names):
    # Filename dates support review only. Leave capture times unchanged.
    days = set()
    for name in names:
        match = _DATE.match(name)
        if match:
            try:
                days.add(date(*map(int, match.groups())).isoformat())
            except ValueError:
                continue
    return days


def _filename_hint(lookup, names, named):
    hint, conflict = lookup(' '.join(names))
    if named:
        if hint and (hint['province'] != _DALIAN[0] or hint['city'] not in ('', _DALIAN[1])):
            conflict = True
        hint = dict(province=_DALIAN[0], city=_DALIAN[1])
    return hint, conflict


def _border(lon, lat):
    """A point lies within the Dalian shape but failed joint province and city validation. Leave
    it unconfirmed.
    """
    if not places._valid_point(lon, lat):
        return False
    try:
        return any('大连市' == name for xy in ((lon, lat), geo._display_point(lon, lat))
                   for _, name in geo._hits(210000, *xy))
    except (OSError, ValueError):
        return False


def _result(province='', city='', source='', *, gps=False, suggested=False,
            dalian=False, area='', spot=''):
    return dict(province=province, city=city, area=area, spot=spot, source=source,
                gps=gps, suggested=suggested, dalian=dalian or (province, city) == _DALIAN)


def _point(meta):
    point = meta.get('gps')
    if isinstance(point, (tuple, list)) and len(point) == 2 and places._valid_point(*point):
        return tuple(point)
    return None


def locate_all(rows, *, general=False):
    """Return location evidence and review flags per photo. A Dalian search hint alone cannot
    establish a visit.
    """
    out, days, pending = {}, defaultdict(set), []
    catalog = places.regions()
    lookup = grouping._gazetteer(catalog)
    timed = defaultdict(lambda: defaultdict(list))
    # Cache only during this review. Never anchor another photo to a filename or an unlocated
    # candidate.
    # 缓存仅在本次复核期间存在。无地点的候选和文件名永远不作为别的照片的定位依据。
    resolve = lru_cache(maxsize=4096)(places.resolve)
    for row in rows:
        pid = row['id']
        meta = row.get('meta') or {}
        names = _names(row.get('names'))
        named = not general and any(_NAMES.search(name) for name in names)
        clock = grouping._clock(row)
        day = clock[2] if clock else ''
        point = _point(meta)
        device = str(meta.get('model') or '').strip()
        if point:
            match = resolve(*point)
            province, city = match['province'], match['city']
            if province and (city or province in places._SINGLE_LEVEL):
                where = province, city
                source = '原片 GPS 匹配到行政区'
                if named and where != _DALIAN:
                    source = 'GPS 与大连文件名线索不符，请核对'
                out[pid] = _result(*where, source, gps=True, dalian=named,
                                   area=match['area'], spot=match['spot'])
                if day:
                    days[day].add(where)
                    if clock[0] != 'date':
                        timed[clock[0], day][clock[1]].append(dict(
                            id=pid, province=province, city=city, lon=point[0], lat=point[1],
                            device=device, source=grouping.GPS))
                continue
        pending.append((pid, names, named, clock, device, point, meta.get('gps') is not None))

    # Reuse trip checks for time, distance, device and simultaneous conflicts, then split by capture
    # day.
    axes = grouping._window_anchors(timed)
    for pid, names, named, clock, device, point, has_gps in pending:
        day = clock[2] if clock else ''
        today = days.get(day, set())
        same_day = not general and _DALIAN in today
        filename_day = not general and not day and any(_DALIAN in days.get(t, ()) for t in _file_days(names))
        dalian = named or same_day or filename_day
        if has_gps:
            match = resolve(*point) if point else {}
            province = match.get('province', '')
            border = bool(not general and point and _border(*point))
            reason = 'GPS 靠近大连边界，行政区未核实' if border else 'GPS 未能核实完整省市'
            if named and not border:
                reason += '，文件名有大连线索'
            elif same_day and not border:
                reason += '，同日有大连照片'
            out[pid] = _result(province, source=reason, dalian=dalian or border)
            continue
        near = None
        disputed = False
        if clock and clock[0] != 'date':
            axis = (clock[0], day)
            near, disputed = grouping._nearby({'device': device}, (axis, clock[1], day), axes)
            if near and len(today) > 1 and near['confidence'] != '中':
                near, disputed = None, True
        # An ambiguous name such as Dalian Road alone does not suggest Dalian.
        hint, conflict = _filename_hint(lookup, names, named)
        if near and hint and (near['province'] != hint['province'] or
                              hint['city'] and near['city'] != hint['city']):
            conflict = True
        if conflict or disputed:
            reason = '大连线索与其他地点或时间依据有冲突' if dalian else '地点依据有冲突，请人工核对'
            out[pid] = _result(source=reason, dalian=dalian)
        elif near:
            reason = ('前后定位一致，沿用省市建议' if near['confidence'] == '中'
                      else '同一时刻或同设备十分钟内有定位，待核对')
            where = near['province'], near['city']
            if same_day and where != _DALIAN:
                reason += '，同日另有大连照片'
            out[pid] = _result(*where, reason, suggested=True, dalian=dalian)
        elif hint:
            where = hint['province'], hint['city']
            if today and not any(p == where[0] and (not where[1] or c == where[1]) for p, c in today):
                out[pid] = _result(source='文件名与同日定位不一致，请核对', dalian=dalian)
            else:
                out[pid] = _result(*where, '仅文件名有地名线索，请核对', suggested=True, dalian=dalian)
        elif same_day:
            reason = ('同日有大连及其他城市的定位，需逐张核对' if len(today) > 1
                      else '同日有大连定位，当前照片地点待核对')
            out[pid] = _result(source=reason, dalian=True)
        elif filename_day:
            out[pid] = _result(source='文件名日期与大连照片同日，拍摄时间和地点待核对', dalian=True)
        else:
            out[pid] = _result()
    return out


_FILE_TIME = re.compile(
    r'^[T _.-]?(\d\d)([_.:-]?)(\d\d)\2(\d\d)(?:[_.-]\d{3})?'
    r'(?:[_ -](?:HDR|PANO|BURST\d{1,4}))?(?:\.[a-z0-9]{2,5})?$', re.I)


def _when(row):
    """Treat local times in filenames as weak evidence. Never override capture dates or combine
    timelines with different offsets.
    """
    clock = grouping._clock(row)
    if clock:
        return clock, False
    names = [n for n in _names(row.get('names'))
             if not re.match(r'^\d{13}(?:\.|$)', n)]  # A 13-digit number often represents a timestamp. Do not parse it as calendar fields.
    days = _file_days(names)
    if len(days) != 1:
        return None, False
    day = days.pop()
    times = set()
    for name in names:
        match = _DATE.match(name)
        if not match:
            continue
        tail = name[match.end():]
        if t := _FILE_TIME.match(tail):
            try:
                times.add(datetime.fromisoformat(day+'T'+':'.join(t.group(1, 3, 4))))
            except ValueError:
                return None, False
        elif re.match(r'^[T _.-]?\d{4}', tail):
            # Malformed time-like filenames cannot supply reliable dates.
            return None, False
    if len(times) > 1:
        return None, False
    if len(times) == 1:
        return ('local', times.pop(), day), True
    return ('date', datetime.fromisoformat(day), day), True


def _distance(poly, x, y, scale):
    """Approximate the shortest distance to a polygon in kilometers over short ranges. Exclude
    interior holes.

    短距离等距近似，计算到多边形的最短距离（公里）。内环空洞不算命中。
    """
    if geo._contains(poly[0], x, y) and not any(geo._contains(r, x, y) for r in poly[1:]):
        return 0.
    best = inf
    for ring in poly:
        ax, ay = ring[-1]
        ax, ay = (ax-x)*scale, (ay-y)*111.2
        for lon, lat in ring:
            bx, by = (lon-x)*scale, (lat-y)*111.2
            dx, dy = bx-ax, by-ay
            length = dx*dx+dy*dy
            t = max(0., min(1., -(ax*dx+ay*dy)/length)) if length else 0.
            best = min(best, (ax+t*dx)**2+(ay+t*dy)**2)
            ax, ay = bx, by
    return sqrt(best)


def _boundary_distances(point, catalog):
    """Keep distances for both raw and displayed points to avoid favoring one result."""
    try:
        index = geo._index()
    except (OSError, ValueError):
        return {}
    provinces = {code: name for _, _, code, name in index.get(100000, ()) if name in catalog}
    scores = {}
    scale = 111.2*cos(radians(point[1]))
    dx, dy = 35/scale, 35/111.2  # Include candidates and competing adjacent regions.
    shifted = geo._display_point(*point)
    for parent in (100000, *provinces):
        for (left, bottom, right, top), poly, code, name in index.get(parent, ()):
            if parent == 100000:
                if name not in catalog:
                    continue
                key = name, ''
            else:
                province = provinces[parent]
                if name not in catalog[province]:
                    continue
                key = province, name
            display = point if code in geo._SPECIAL else shifted
            for i, (x, y) in enumerate((point, display)):
                if left-dx <= x <= right+dx and bottom-dy <= y <= top+dy:
                    pair = scores.setdefault(key, [inf, inf])
                    if pair[i]:
                        pair[i] = min(pair[i], _distance(poly, x, y, scale))
    return scores


def _unique_nearest(scores):
    if not scores:
        return None
    best = min(scores, key=lambda k: max(scores[k]))
    distance = max(scores[best])
    # Other candidates must be clearly farther in both coordinate systems. If cities disagree, suggest
    # only the province.
    # 无论采用哪套坐标，其他候选都要明显更远。两侧分别落入不同市时只建议省。
    if any(min(pair) <= distance+max(.6, .4*distance)
           for key, pair in scores.items() if key != best):
        return None
    return best, distance


def _suggest(where, reason, strength='低'):
    return dict(province=where[0], city=where[1], source=reason, confidence=strength)


def _conflict(a, b):
    return a[0] != b[0] or bool(a[1] and b[1] and a[1] != b[1])


def _model(row):
    value = grouping._s(row.get('meta') or {}, 'model').casefold()
    return '' if value in ('未知', '未知设备', 'unknown', 'n/a', 'none', '无', '0') else value


def _border_guess(scores, known, context):
    # Find one unambiguous province before testing simplified city boundaries. Never substitute a city
    # center.
    regions = {}
    for (p, _), pair in scores.items():
        old = regions.get(p, (inf, inf))
        regions[p] = min(old[0], pair[0]), min(old[1], pair[1])
    closest = _unique_nearest(regions)
    if known:
        province, distance = known, 0.
    elif closest:
        province, distance = closest
    else:
        return None
    city = ''
    cities = {c: v for (p, c), v in scores.items() if p == province and c}
    choice = _unique_nearest(cities)
    if choice and context and context['city'] and choice[0] != context['city']:
        return None
    # Areas missing city polygons may report directly to the province. Never assign the nearest city
    # by default.
    if (choice and (not known or min(cities[choice[0]]) == 0)
            and choice[1] <= (20 if context and choice[0] == context['city'] else 5)):
        city, distance = choice
    if context and _conflict((province, city), grouping._where(context)):
        return None
    agreed = context and (not city or city == context['city'])
    if distance > (20 if agreed else 5):
        return None
    if known and not city:
        return _suggest((known, ''), 'GPS 仅能核实省级范围，地级区域请手动核对', '中')
    subject = '该市' if city else '该省级区域'
    gap = '不足 1 公里' if distance < 1 else f'约 {distance:.1f} 公里'
    reason = f'GPS 在离线图边界附近，距{subject}范围{gap}'
    if agreed:
        reason += '。'+context['source']
    else:
        reason += '，请核对实际拍摄地'
    return _suggest((province, city), reason, '中' if distance < 1 else '低')


def _bracket(clock, device, from_name, days, spans):
    """Check only trusted neighbors. Across adjacent dates require the same device model and city,
    with no conflicting locations.

    只看紧邻的两张可信照片。跨日须同型号、相邻日期、两端同城且无异地记录。
    """
    axis, stamp, day = clock
    if axis not in spans:
        return None
    stamps, values = spans[axis]
    pos = bisect_left(stamps, stamp)
    if pos == 0 or pos == len(stamps) or stamps[pos] == stamp:
        return None
    left, right = values[pos-1], values[pos]
    if not left or not right or grouping._where(left) != grouping._where(right):
        return None
    where = grouping._where(left)
    if not where[1] and where[0] not in places._SINGLE_LEVEL:
        return None
    if (grouping._distance(left, right) or 0.) > 15:
        return None
    if not left['device'] or left['device'] != right['device'] or device and device != left['device']:
        return None
    dates = {left['day'], day, right['day']}
    if len(dates) == 1:
        if max(stamp-stamps[pos-1], stamps[pos]-stamp).total_seconds() > 3*3600:
            return None
        reason = '同日前后相邻的已定位照片同城'
    else:
        if not device or (stamps[pos]-stamps[pos-1]).total_seconds() > 36*3600:
            return None
        if any(abs((date.fromisoformat(d)-date.fromisoformat(day)).days) > 1 for d in dates):
            return None
        if any(grouping._where(a) != where for d in dates for a in days.get(d, ())):
            return None
        reason = '相邻日期同型号设备的前后照片均在同一城市'
    if from_name:
        reason = '按文件名时刻推测，'+reason
    return _suggest(where, reason+'，请核对')


def _timeline(row, clock, from_name, days, axes, spans):
    """Return this pass's evidence and type. Separate two-sided agreement from one-sided hints
    using structured fields.
    """
    if not clock:
        return None, None
    axis, stamp, day = clock
    anchors = days.get(day, ())
    where = {grouping._where(a) for a in anchors}
    device = _model(row)
    prefix = '文件名日期' if from_name else '拍摄日期'
    if axis != 'date':
        near, disputed = grouping._nearby(dict(device=device), ((axis, day), stamp, day), axes)
        if disputed:
            return None, 'conflict'
        if not near or near['confidence'] != '中':
            pair = _bracket(clock, device, from_name, days, spans)
            if pair:
                return pair, 'paired'
            # Do not ignore a nearby conflicting city simply because the clock crossed midnight.
            across, disputed = grouping._nearby(dict(device=device), clock, spans)
            if disputed or (across and len(where) == 1 and grouping._where(across) not in where):
                return None, 'conflict'
        if near and (len(where) == 1 or near['confidence'] == '中'):
            bracket = near['confidence'] == '中'
            reason = ('前后照片的已知省市一致' if bracket else '同一时刻或同型号设备十分钟内有已知地点')
            if from_name:
                reason = '按文件名时刻推测，'+reason
            return _suggest(grouping._where(near), reason+'，请核对',
                            '低' if from_name or not bracket else '中'), 'paired' if bracket else 'single'
    compatible = [a for a in anchors if not (device and a['device'] and a['device'] != device)
                  and (axis == 'date' or a['axis'] in ('date', axis))]
    if not compatible:
        return None, None
    if len(where) > 1:
        # For several cities, suggest only their shared province and only with actual capture times in
        # at least two cities.
        provinces = {province for province, _ in where}
        cities = {a['city'] for a in compatible if a['axis'] != 'date' and a['city']}
        if len(provinces) != 1 or len(cities) < 2:
            return None, None
        if any(None in axes.get((kind, day), ((), ()))[1] for kind in ('local', 'offset')):
            return None, 'conflict'
        reason = prefix+'相同，多地定位均在同一省级区域，仅建议省份，城市请手动核对'
        return _suggest((provinces.pop(), ''), reason), 'province'
    if any(a['from_name'] for a in compatible):
        prefix = '按文件名比对日期'
    else:
        prefix += '相同'
    ref = {grouping.USER: '人工地点', grouping.GPS: 'GPS 定位'}
    evidence = '和'.join(label for key, label in ref.items() if any(a['source'] == key for a in compatible))
    model = '，有同型号设备拍摄的照片' if device and any(a['device'] == device for a in compatible) else ''
    reason = f'{prefix}{model}，当日{evidence}仅指向这一行政区，请核对'
    return _suggest(next(iter(where)), reason), 'day'


def suggest_places(rows, base, confirmed, targets=None):
    """Suggest provinces and cities for unlocated photos without modifying inputs. targets limits
    output only. Use all anchors.

    base comes from locate_all. confirmed maps photo IDs to manually confirmed locations.
    Return only province, city, source and confidence per photo. Omit IDs without reliable
    evidence.
    """
    targets = None if targets is None else set(targets)
    if targets is not None and not targets:
        return {}
    catalog = places.regions()
    lookup = grouping._gazetteer(catalog)
    days = defaultdict(list)
    timed = defaultdict(lambda: defaultdict(list))
    chronology = defaultdict(lambda: defaultdict(list))
    pending = []
    for row in rows:
        pid = row['id']
        found = base.get(pid) or {}
        point = _point(row.get('meta') or {})
        manual = confirmed.get(pid)
        if not manual and not found.get('gps'):
            if targets is None or pid in targets:
                pending.append((row, found, point))
            continue
        loc = manual or found
        province, city = grouping._where(loc)
        if (loc.get('suggested') or province not in catalog or (city and city not in catalog[province])
                or not manual and point is None):
            continue
        if not manual:
            names = _names(row.get('names'))
            hint, ambiguous = _filename_hint(lookup, names, any(_NAMES.search(n) for n in names))
            if ambiguous or (hint and _conflict((province, city), grouping._where(hint))):
                continue
        clock, from_name = _when(row)
        if not clock:
            continue
        axis, stamp, day = clock
        # An anchor without an actual capture time offers only weak same-day evidence and cannot
        # bracket a photo.
        if from_name:
            axis = 'date'
        anchor = dict(id=pid, province=province, city=city, axis=axis, day=day, from_name=from_name,
                      device=_model(row),
                      source=grouping.USER if manual else grouping.GPS)
        if not manual:
            anchor.update(lon=point[0], lat=point[1])
        days[day].append(anchor)
        if axis != 'date':
            timed[axis, day][stamp].append(anchor)
            chronology[axis][stamp].append(anchor)
    axes = grouping._window_anchors(timed)
    spans = grouping._window_anchors(chronology)
    boundaries = lru_cache(maxsize=256)(lambda xy: _boundary_distances(xy, catalog))
    result = {}
    for row, found, point in pending:
        clock, from_name = _when(row)
        context, evidence = _timeline(row, clock, from_name, days, axes, spans)
        if evidence == 'conflict':
            continue
        names = _names(row.get('names'))
        hint, ambiguous = _filename_hint(lookup, names, any(_NAMES.search(n) for n in names))
        if ambiguous:
            continue
        if (row.get('meta') or {}).get('gps') is not None:
            if not point:
                continue
            proposal = _border_guess(boundaries(point), found.get('province'), context)
        elif context:
            # Only agreement from both rechecked neighbors may override a prior time-based hint for
            # another city.
            if (evidence != 'paired' and found.get('suggested')
                    and _conflict(grouping._where(found), grouping._where(context))):
                continue
            proposal = context
        elif hint:
            where = grouping._where(hint)
            today = days.get(clock[2], ()) if clock else ()
            if any(_conflict(where, grouping._where(a)) for a in today):
                continue
            proposal = _suggest(where, '仅文件名有地名线索，请核对')
        else:
            # Old time-based suggestions may depend on rejected GPS data or revised anchors. Never
            # reuse them as evidence.
            continue
        if proposal and not (hint and _conflict(grouping._where(hint), grouping._where(proposal))):
            result[row['id']] = proposal
    return result
````

</details>

<details>
<summary><code>m1/time_review.py</code></summary>

````python
"""Suggest albums from the map's read-only snapshot. Save explicit choices separately."""
from contextlib import closing
from datetime import date
import json
import math
import re

from m2.visit_time import capture_day
from m3 import time_notes as notes
from m3.backend import Backend as MapData, read_db
from m3.stories import city_key
from .reader import verify_chain


def _signature(path):
    try:
        st=verify_chain(path)
        return st.st_mtime_ns,st.st_size,st.st_ino
    except FileNotFoundError:
        return None


def _where(p):
    return ' · '.join(dict.fromkeys(city_key(p) or ()))


def _period(p):
    return p['captureDay'] or p.get('confirmedTime','')


def _describe(story, rows):
    towns=list(dict.fromkeys(p['city'] or p['province'] for p in rows if p['province']))
    places=[p.get('spot') or p.get('area') or p.get('scenePlace') for p in rows]
    place=next((s for s in places if s and places.count(s)>len(rows)/2),'')
    title=story['name'] or story.get('displayName') or ' · '.join(towns[:2]+([place] if place else [])) or '旅行故事'
    ds=sorted(set(filter(None,map(_period,rows))))
    dates=(ds[0]+(' — '+ds[-1] if len(ds)>1 else '')) if ds else '时间待定'
    return title,dates


def _near(a,b):
    if (a.get('cityCenter') or b.get('cityCenter')
        or any(p.get(k) is None for p in (a,b) for k in ('lon','lat'))):
        return False
    # Use nearby projected points for suggestions only. A city center cannot establish where a photo
    # was taken.
    # 同一显示投影下的近邻距离只做推荐，不把市中心当拍摄点。
    return 111.2*math.hypot((a['lon']-b['lon'])*math.cos(math.radians(a['lat'])),a['lat']-b['lat'])<=2


def _rank(targets, refs, fingerprints):
    signals={}
    def mark(reason, weight):
        signals[reason]=signals.get(reason,0)+weight
    for photo in targets:
        hint=photo.get('dateHint')
        if hint:
            day=date.fromisoformat(hint)
            distance=min((abs((date.fromisoformat(q['captureDay'])-day).days)
                          for q in refs if q['captureDay'][:4]==hint[:4]),default=1000)
            if distance==0:
                mark('文件名日期与拍摄日相同',100)
            elif distance<=7:
                mark('文件名日期相隔不超过 7 天',60)
        if any(_near(photo,q) for q in refs):
            mark('实拍点相距 2 公里内',22)
        code=fingerprints.get(photo['id'])
        if code is not None and any((code^fingerprints[q['id']]).bit_count()<=10 for q in refs if q['id'] in fingerprints):
            mark('画面特征相近',16)
        elif photo.get('theme') and any(photo['theme']==q.get('theme') for q in refs):
            mark('景观主题相同',4)
    return sum(signals.values()),' · '.join(sorted(signals,key=signals.get,reverse=True)[:3]) or '同城的其他旅行故事'


class TimeReview:
    def __init__(self, private):
        self.path=private/'m4'/notes.FILE
        self.private=private
        self.mapper=None
        self.generation=None
        self.corrections=self.path.with_name(notes.CORRECTIONS)
        self.overrides={}
        self.shown={}
        self.records={}
        self.seen={}

    def close(self):
        if self.mapper:
            self.mapper.close()
            self.mapper=None
        self.generation=None

    def refresh(self):
        if self.mapper is None:
            self.mapper=MapData(self.private)
        a=self.mapper
        stamp=tuple(_signature(path) for path in (a.m1,a.m2,a.story_file,a.theme_file,a.album_file,
            a.theme_file.with_name('theme_lights.json'),a.theme_file.with_name('theme_reviewed.json'),
            self.path,self.corrections,self.path.parent/'landscapes.json',self.path.parent/'theme_signals.json',
            self.path.parent/'terrain_signals.json',self.path.parent/'spark_signals.json',
            self.path.parent/'folk_signals.json',self.path.parent/'folk_context.json',
            self.path.parent/'theme_guard.json',
            self.path.parent/'theme_baseline.json',self.path.parent/'theme_baseline_v2.json',
            a.m1.with_name(a.m1.name+'-wal'),a.m2.with_name(a.m2.name+'-wal')))
        if stamp==self.generation:
            return
        snap=a.call('snapshot')
        if not snap['ok']:
            raise notes.TimeError(snap['error'])
        self.books={}
        self.by_hash={}
        self.photos={}
        self.owner={}
        self.digests={pid:h for pid,(h,_) in a.index.items()}
        for p in snap['photos']:
            self.photos[p['id']]=p
            self.by_hash[self.digests[p['id']]]=p
        for story in snap['stories']:
            rows=[self.photos[i] for i in story['ids']]
            self.books[story['id']]=(story,rows,_describe(story,rows))
            for pid in story['ids']:
                self.owner[pid]=story['id']
        self.fingerprints={}
        with closing(read_db(a.m1)) as db:
            if any(r[1]=='analysis' for r in db.execute('PRAGMA table_info(library)')):
                for h,raw in db.execute("SELECT hash,analysis FROM library WHERE selected=1"):
                    if h not in self.by_hash:
                        continue
                    try:
                        code=json.loads(raw).get('phash')
                        if isinstance(code,str) and re.fullmatch('[0-9a-fA-F]{16}',code):
                            self.fingerprints[self.by_hash[h]['id']]=int(code,16)
                    except (AttributeError,TypeError,ValueError):
                        continue
        self.generation=stamp

    def load(self, detailed=False):
        self.records=notes.read(self.path)
        self.overrides=notes.read(self.corrections)
        if detailed:
            self.refresh()

    def describe(self,r,detailed=False):
        h=r['hash']
        eligible=bool(r['pick'] and r['kind'] in ('风景照','单人照') and not capture_day(r['taken']))
        item=self.records.get(h,{}) if eligible else {}
        previous=item.get('value') or r['taken'] or ''
        override=h in self.overrides
        if override:
            item=self.overrides[h]
        r.update(timeEditable=True,timeOverride=override,previousTime=previous)
        eligible=eligible and not override
        status=notes.STATUS.get(item.get('mode'),'pending') if eligible or override else ''
        r.update(timeEligible=eligible,timeStatus=status,confirmedTime=item.get('value',''),
                 dateHint='',albumTitle='',timeCity='',timeAt=(item.get('at',''),0))
        if eligible and detailed:
            p=self.by_hash.get(h)
            if not p:
                return
            title,dates=self.books[self.owner[p['id']]][2]
            r.update(timeCity=_where(p),dateHint=p.get('dateHint',''),timeStatus=p.get('timeStatus',status),
                     albumTitle=title+' · '+dates)
        if r['confirmedTime']:
            r['year']=r['confirmedTime'][:4]

    def _selection(self, rows):
        self.refresh()
        if not rows or len(rows)>48:
            raise notes.TimeError('请先选择照片。')
        photos=[self.by_hash.get(r['hash']) for r in rows]
        if any(not p or p.get('timeOverride') or not p.get('timeStatus') for p in photos):
            raise notes.TimeError('所选照片已变动或已有拍摄时间，请刷新。')
        if len(photos)>1 and (not city_key(photos[0]) or len(set(map(city_key,photos)))!=1):
            raise notes.TimeError('批量确认请选同一城市的照片。')
        return photos

    def _choices(self, photos):
        city=city_key(photos[0])
        chosen={p['id'] for p in photos}
        if not city:
            return
        for sid,(story,items,desc) in self.books.items():
            refs=[p for p in items if p['id'] not in chosen and p['captureDay'] and city_key(p)==city]
            if refs:
                yield sid,story,items,refs,desc

    def options(self, rows, image):
        photos=self._selection(rows)
        if len(rows)==1:
            self.remember(rows[0])
        albums=[]
        for sid,story,items,refs,(title,dates) in self._choices(photos):
            weight,reason=_rank(photos,refs,self.fingerprints)
            current=all(self.owner[p['id']]==sid for p in photos)
            cover=story['cover'] or max(refs,key=lambda p:(p['kind']=='风景照',p['score']))['id']
            albums.append((weight,dates,dict(id=sid,title=title,dates=dates,count=len(items),
                reason=reason,current=current,thumb=image(dict(hash=self.digests[cover])))))
        albums.sort(key=lambda row:row[:2],reverse=True)
        self.seen[tuple(r['hash'] for r in rows)]={row[2]['id'] for row in albums}
        return dict(city=_where(photos[0]),albums=[a[2] for a in albums])

    def expand(self, rows, sid, page, image):
        if type(page) is not int or not 1<=page<=100000:
            raise notes.TimeError('请核对页码。')
        for key,_,items,_,_ in self._choices(self._selection(rows)):
            if key==sid:
                block=items[(page-1)*12:page*12]
                return dict(total=len(items),size=12,items=[dict(id=p['id'],taken=p['taken'],
                    confirmedTime=p.get('confirmedTime',''),thumb=image(dict(hash=self.digests[p['id']]))) for p in block])
        raise notes.TimeError('相册已变化，请重新打开。')

    def remember(self,r):
        h=r['hash']
        self.shown[h]=(self.records.get(h),self.overrides.get(h),r.get('taken') or '',r['pick'])

    def _correct(self,r,change):
        from datetime import datetime
        h=r['hash']
        if h not in self.shown:
            raise notes.TimeError('请先打开单张照片，再校正时间。')
        base,prior,taken,picked=self.shown[h]
        if change=={'mode':'reset'} and prior:
            row=None
        elif (isinstance(change,dict) and set(change)=={'mode','value'} and change['mode']=='confirm'
              and notes.valid_correction(change['value'])):
            row=dict(change,at=datetime.now().isoformat(timespec='microseconds'))
        else:
            raise notes.TimeError('请输入有效且不晚于现在的拍摄时间。')
        with closing(read_db(self.private/'m1'/'travel.sqlite3')) as db:
            live=db.execute('SELECT hash,taken,selected FROM library WHERE id=?',(r['id'],)).fetchone()
        if not live or (live[0],live[1] or '',bool(live[2]))!=(h,taken,picked):
            raise notes.TimeError('照片已变动，请重新打开。')
        old,new,peer={h:prior},{h:row},{h:base}
        notes.replace(self.corrections,old,new,companion=peer)
        self._saved(new,True)
        return old,new,peer

    def edit(self,rows,change):
        if len(rows)==1 and (not rows[0].get('timeEligible') or
                isinstance(change,dict) and 'T' in str(change.get('value',''))):
            return self._correct(rows[0],change)
        photos=self._selection(rows)
        keys=tuple(r['hash'] for r in rows)
        anchors=[]
        if isinstance(change,dict) and change.get('mode')=='assign':
            sid=change.get('album')
            if isinstance(sid,str) and sid in self.seen.get(keys,set()):
                for key,_,_,refs,_ in self._choices(photos):
                    if key==sid:
                        anchors=[self.digests[p['id']] for p in refs]
            if not anchors:
                raise notes.TimeError('请刷新并选择仍有效的同城相册。')
        row=notes.new_record(change,anchors)
        # Avoid reporting spurious moves after the user manually merges or splits stories.
        if row and row['mode'] in ('assign','separate'):
            for p in photos:
                sid=self.owner[p['id']]
                story,items,_=self.books[sid]
                if story['manual'] and (sid!=change.get('album') if row['mode']=='assign' else len(items)>1):
                    raise notes.TimeError('照片已在旅行故事中手动编组，请先在那里拆分或合并。仍可在这里确认时间。')
        old={h:self.records.get(h) for h in keys}
        new={h:row for h in keys}
        notes.replace(self.path,old,new,companion={h:None for h in keys})
        self._saved(new)
        return old,new

    def _saved(self, changes, override=False):
        target=self.overrides if override else self.records
        for h,value in changes.items():
            self.shown.pop(h,None)
            if value is None:
                target.pop(h,None)
            else:
                target[h]=value
        self.generation=None
        self.seen.clear()

    def undo(self, rows, changes):
        old,new=changes[:2]
        if {r['hash'] for r in rows}!=set(new):
            raise notes.TimeError('照片已变化，无法撤销。')
        override=len(changes)==3
        notes.replace(self.corrections if override else self.path,new,old,
                      companion=changes[2] if override else {h:None for h in new})
        self._saved(old,override)
````

</details>

<details>
<summary><code>m1/reviewdesk.py</code></summary>

````python
"""Browse the registered index and metadata-free previews. Confirm classifications and locations
separately.
"""
from collections import Counter, defaultdict, namedtuple
from contextlib import closing
from pathlib import Path
from types import SimpleNamespace
from uuid import uuid4
import json
import re
import sqlite3
import threading

from .reader import verify_chain
from . import recent,rotation,trash
from .time_review import TimeReview
from m3 import theme_settings
from m3.albums import AlbumError
from m3.landscapes import PORTRAIT
from m3.themes import THEMES, MOUNTAIN, OLD_MOUNTAIN, _DETAILS, missing_detail, needs_theme
from m3.time_notes import TimeError
from .review_order import read_order
from .album_review import display_state,pin_include,undo_pin
from .curation import manual_history
from .library import Library,backup,stamp,dumps,url
from .place_review import locate_all,_file_days,suggest_places
from m2.places import regions
from m2.backend import Backend as Journeys, MANUAL, Problem

CHOICES={'me':('单人照',1),'nature':('风景照',1),'exclude':('其他',0),'auto':(None,None)}
VIEWS=('portrait','likely','landscape','place','time','theme','selected','done','all')
PENDING_VIEWS=('portrait','landscape','place','time','theme')
DONE_FOLDERS={'me':'portrait','nature':'landscape','exclude':'excluded'}
OLD={'2015','2016','2017'}
FIELDS=('province','city','area','spot')
FRAMING_REVIEW='他拍待核对 · '
FRAMING_LIKELY=FRAMING_REVIEW+'本人相似'
FRAMING_LANDSCAPE='风景待核对 · '
_ChoiceChange=namedtuple('_ChoiceChange','original after reviewed override edit_id favorite saved_favorite protected before expected old_group', defaults=(None,))


def _db(path,write=False):
    verify_chain(path)
    db=sqlite3.connect(path.as_uri()+('?mode=rw' if write else '?mode=ro'),uri=True,timeout=8)
    db.row_factory=sqlite3.Row
    db.execute('pragma trusted_schema=off')
    db.execute('pragma foreign_keys=on')
    if not write:
        db.execute('pragma query_only=on')
    return db


def _year(taken,names):
    if taken:
        return taken[:4]
    options={s[:4] for s in _file_days(names)}
    if not options:
        options={y for n in names for y in re.findall(r'(?<!\d)(20[012]\d)(?=\D|[01]\d[0-3]\d)',n)}
    return next(iter(options)) if len(options)==1 else ''


def _decision(row):
    """Count only active manual decisions. Automatic picks and location reviews do not constitute
    manual labels.
    """
    if row['manual_pick']==0:
        return 'exclude'
    label=row['manual'] or (row['kind'] if row['manual_pick']==1 else None)
    return {'单人照':'me','风景照':'nature'}.get(label,'')


def _theme_info(photo):
    name=photo.get('theme') or ''
    detail=photo.get('themeDetail') or ''
    pending=bool(photo.get('themePending') or needs_theme(photo))
    if pending and photo.get('terrainPending'):
        # Keep the lighting album while asking the user to distinguish mountains from open land first.
        name,detail='',''
    elif pending:
        # Lighting may appear in both albums. Show the theme awaiting refinement first.
        if child_of:=missing_detail(photo):
            name,detail=child_of,''
        elif name not in THEMES:
            name,detail='',''
    return dict(theme=name,themeDetail=detail,themeManual=bool(photo.get('themeManual')),
                manualLight=photo.get('manualLight',''),
                themePending=pending,terrainPending=bool(photo.get('terrainPending')))


def _classification_times(db):
    # Favorites, stars and notes also affect last_edit. Use only classification and selection events.
    times={}
    for pid,at,eid,raw in db.execute("""SELECT e.pid,e.stamp,e.id,e.changes FROM edits e
            JOIN photos p ON e.pid=p.id WHERE p.manual IS NOT NULL OR p.manual_pick IS NOT NULL
            ORDER BY e.id DESC"""):
        if pid in times:
            continue
        try:
            change=json.loads(raw)
        except (TypeError,ValueError):
            continue
        if isinstance(change,dict) and ('manual' in change or 'manual_pick' in change):
            times[pid]=(at,eid)
    return times


def _location_times(db,images):
    # M2 uses its own IDs. Find the local record first and join to M1 by digest.
    times={}
    lookup={r['id']:r['hash'] for r in images}
    if not lookup:
        return times
    for action,at,eid,raw in db.execute("""SELECT action,stamp,id,detail FROM changes
            WHERE action IN ('复核台地点修改','地点确认') ORDER BY id DESC"""):
        try:
            detail=json.loads(raw)
            ids=([detail['id']] if action=='复核台地点修改' else [v[0] for v in detail['before']])
        except (TypeError,KeyError,ValueError,IndexError):
            continue
        for pid in ids:
            if type(pid) is int and pid in lookup:
                times.setdefault(lookup[pid],(at,eid))
    return times


def candidate(r,ev):
    """Include more small figures near the edges and unclear poses. Keep automatic curation independent."""
    if r['kind']=='单人照':
        if not r.get('matched'):
            return 'portrait','单人照候选，需本人判断'
        return 'portrait','通过人物比对，可能与入选照片相近'
    if r['kind']=='风景照':
        return 'landscape','风景候选，可能与入选照片相近'
    if ev and ev['kind'] in ('portrait','landscape'):
        return ev['kind'],ev['reason']
    if r['reason'].startswith(('分区复检','人脸不清晰','与跨日参考')) and r['ai'].get('people')==1:
        return 'portrait',r['reason']
    if r['reason'].startswith(('可能含有人物','分区复检')) and r['ai'].get('scene')=='风景照':
        return 'landscape',r['reason']
    return '',''


def _framed_representatives(rows,available):
    """Prefer selected shots. Suggest similar images, bursts and color variants of one view only once."""
    sim={r['sim'] for r in rows if r['selected'] and r['sim'] is not None}
    burst={r['burst'] for r in rows if r['selected'] and r['burst'] is not None}
    moments={r['moment'] for r in rows if r['selected'] and r['moment'] is not None}
    pending=(r for r in rows if r['id'] in available and not r['selected']
             and r['manual'] is None and r['manual_pick'] is None
             and r['kind']=='待确认'
             and r['reason'].startswith((FRAMING_REVIEW,FRAMING_LANDSCAPE)))
    rank=lambda r: (not r['reason'].startswith(FRAMING_LIKELY),-r['score'],r['id'])
    representatives={}
    for r in sorted(pending,key=rank):
        if r['sim'] in sim or r['burst'] in burst or r['moment'] in moments:
            continue
        representatives[r['id']]=len(representatives)
        if r['sim'] is not None:
            sim.add(r['sim'])
        if r['burst'] is not None:
            burst.add(r['burst'])
        if r['moment'] is not None:
            moments.add(r['moment'])
    return representatives


class ReviewDesk:
    def __init__(self,private):
        self.private=Path(private)
        self.times=TimeReview(self.private)
        self.home=self.private/'m1'
        self.friend=(self.private/'m9'/'profile.json').is_file()
        self.group_keys=set()
        self._rotations=rotation.current(self.home)
        self.media=self.home/'travel.sqlite3'
        self.travel=self.private/'m2'/'journeys.sqlite3'
        self.data={}
        self.geo={}
        self.estimates={}
        self.estimate_inputs=None
        self.catalog=regions()
        self.saved=set()
        self.generation=None
        self.attention={}
        self.groups={}
        self.batch_ids=None
        self.theme_seen={}
        self.reviewing_themes=False
        self.framing=False
        self.last=None
        self.quick=None
        self.trashed={}
        self.lock=threading.RLock()
        self.closed=False
        self.pending_sync=False

    def close(self):
        with self.lock:
            self.closed=True
            self.times.close()
            self.data.clear()
            self.geo.clear()
            self.estimates.clear()
            self.estimate_inputs=None
            self.groups.clear()
            self.theme_seen.clear()
            self.attention.clear()
            self.generation=None
            self.last=None
            self.quick=None

    def _initial(self,locations,original):
        source=defaultdict(list)
        for r in locations:
            source[r[0]].append((r[1],r[2] if r[2] in ('phone','cloud') else 'local'))
        data={}
        for r in original:
            pid=r['id']
            if not source[pid]:
                continue
            names=[n for n,_ in source[pid]]
            src={s for _,s in source[pid]}
            y=_year(r['taken'],names)
            data[pid]=dict(r,names=names,src=src,name=names[0],year=y,meta=json.loads(r['meta']),
                ai=json.loads(r['ai']),sources=' · '.join(
                    t for key,t in (('phone','Camera'),('cloud','百度网盘'),('local','本地导入')) if key in src))
        self.geo=locate_all(list(data.values()),general=True) if self.friend else locate_all(list(data.values()))
        self.estimate_inputs=None
        self.data=data

    def _visibility(self):
        removed=trash.read(self.home)
        if removed!=self.trashed:
            self.trashed=removed
            self.times.generation=None
            if self.last and any(self.data.get(i,{}).get('hash') in removed for i in self.last[1]):
                self.last=None
            if self.quick and any(r['hash'] in removed for r in self.quick[1]):
                self.quick=None

    def _reload(self,*,history=False,details=False):
        self._visibility()
        self.times.load(details)
        with closing(_db(self.media)) as db:
            db.execute('BEGIN')
            curated=bool(db.execute("SELECT 1 FROM sqlite_master WHERE type='table' AND name='curation'").fetchone())
            self.framing=curated and bool(db.execute(
                "SELECT 1 FROM settings WHERE k='travel_framing' AND v='v1'").fetchone())
            # The main library can review an imported local photo even before automatic curation is
            # enabled.
            locations=db.execute("""SELECT pid,l.name,s.kind FROM locations l JOIN sources s ON s.id=l.sid
                    WHERE s.kind IN ('cloud','phone','files','folder','local')
                    ORDER BY l.id""").fetchall()
            original=db.execute('SELECT id,hash,taken,meta,ai FROM library ORDER BY id').fetchall()
            extra='(SELECT moment FROM curated WHERE curated.id=library.id)' if self.framing else 'NULL'
            rows=db.execute(f"""SELECT id,hash,kind,reason,selected,manual,manual_pick,score,sim,burst,
                {extra} AS moment FROM library ORDER BY id""").fetchall()
            if self.friend:
                from m9.library import group_keys
                self.group_keys=group_keys(db)
            classification_times=_classification_times(db) if history else {}
        # Adding sources for known content or reparsing timestamps may leave photo counts unchanged.
        # Rebuild nearby locations only when original evidence changes. Refresh labels, extra picks
        # and manual locations each time.
        if self.generation!=(locations,original):
            self._initial(locations,original)
            self.generation=(locations,original)
        representatives=_framed_representatives(rows,self.data) if self.framing else {}
        selected=Counter(r['moment'] for r in rows if r['selected'] and r['moment'] is not None)
        ev={}
        self.attention={}
        scene=self.home/'secondlook.sqlite3'
        if not self.framing and scene.is_file():
            with closing(_db(scene)) as db:
                db.execute('BEGIN')
                ev={r['digest']:dict(r) for r in db.execute('SELECT digest,kind,reason,score FROM evidence')}
                if db.execute("select 1 from sqlite_master where type='table' and name='attention'").fetchone():
                    self.attention=dict(db.execute('select digest,reason from attention'))
        manual={}
        location_times={}
        if self.travel.is_file():
            with closing(_db(self.travel)) as db:
                db.execute('BEGIN')
                images=db.execute('select id,hash,manual from images where manual is not null').fetchall()
                manual={r['hash']:json.loads(r['manual']) for r in images}
                if history:
                    location_times=_location_times(db,images)
        # Use only original GPS or confirmed locations as anchors. Estimates never feed back into the
        # source table or future guesses.
        # 只用原始定位和明确人工结论作锚点。估计不进入原定位表，也不成为下一次的依据。
        targets=frozenset(r['id'] for r in rows if r['selected'] and r['id'] in self.geo
                          and not self.geo[r['id']]['gps'] and not manual.get(r['hash']))
        if self.estimate_inputs!=(targets,manual):
            confirmed={r['id']:manual[r['hash']] for r in rows if manual.get(r['hash'])}
            self.estimates=suggest_places(list(self.data.values()),self.geo,confirmed,targets=targets)
            self.estimate_inputs=(targets,manual)
        self.groups={k:[] for k in VIEWS}
        for row in rows:
            r=self.data.get(row['id'])
            if not r or r['hash']!=row['hash']:
                continue
            before=self.geo[r['id']]
            place=manual.get(r['hash'])
            r['confidence']=''
            r.update(before)
            r.update(kind=row['kind'],pick=bool(row['selected']),reason=row['reason'],
                     theme=PORTRAIT if row['selected'] and row['kind']=='单人照' else '',
                     themeDetail='',manualLight='',themePending=False,terrainPending=False,themeManual=False,themeAt=('',0),
                     classifiedAt=classification_times.get(r['id'],('',0)),
                     locatedAt=location_times.get(r['hash'],('',0)),
                     decision=_decision(row),manualKind=row['manual'] or '',
                     manual=row['manual'] is not None or row['manual_pick'] is not None,
                     manualPlace=bool(place),clearable=bool(place and
                         str(place.get('reason','')).startswith('复核台手动确认地点')),rank=row['score'])
            if self.friend and r['hash'] in self.group_keys:
                if r['decision']=='me':
                    r.update(decision='group',manualKind='合照')
            if place:
                r.update({k:place.get(k,'') for k in FIELDS})
                r.update(source='已手动确认地点',suggested=False)
            elif r['id'] in self.estimates and not before['gps']:
                r.update(self.estimates[r['id']],suggested=True,area='',spot='')
            elif r['id'] in targets and before['suggested']:
                r.update(province='',city='',area='',spot='',suggested=False,
                         source='原地点线索不足或有冲突，请手动核对')
            r['matched']=curated and not r['manual'] and r['kind']=='单人照'
            if self.framing:
                # Include only photos explicitly flagged this round. Earlier candidates and group
                # members remain searchable in All Photos.
                bucket,hint='',''
                likely=r['id'] in representatives and row['reason'].startswith(FRAMING_LIKELY)
                if r['id'] in representatives:
                    if row['reason'].startswith(FRAMING_LANDSCAPE):
                        bucket='landscape'
                    else:
                        bucket,hint='portrait',row['reason'][len(FRAMING_REVIEW):]
                        if not likely and r['ai'].get('faces')==0:
                            hint='未检出清晰人脸，仅供手动核对。'+hint
            else:
                bucket,hint=candidate(r,ev.get(r['hash']))
                likely=r['hash'] in self.attention or r['matched']
                if r['hash'] in self.attention and not r['pick'] and not r['manual']:
                    bucket,hint='portrait',self.attention[r['hash']]
            if r['manual']:
                r['reason']='手动分类 · '+('不收录' if r['decision']=='exclude' else r['manualKind'] or row['kind'])
                if row['manual_pick']==1 and not r['pick'] and r['decision'] in ('me','nature'):
                    r['reason']+=' · 已标记未收录'
                if r['pick'] and selected[row['moment']]>1:
                    r['reason']+=' · 相似画面已手动保留多张'
            elif hint and not r['pick'] and r['id'] not in representatives:
                r['reason']=hint+'。原依据为'+row['reason']
            r['year']=_year(r['taken'],r['names'])
            self.times.describe(r,details)
            if not r['taken'] and r['year'] and not r['confirmedTime']:
                r['reason']+='。年份来自文件名，拍摄日期未核实'
            r['person']=hint if bucket=='portrait' else ''
            if not self.framing and bucket=='portrait' and not r['manual'] and not r['pick']:
                if r['kind']!='单人照' and r['ai'].get('faces')==0:
                    r['person']='人物不清、背影或远景，需本人判断'
                if r['ai'].get('people',0)>1:
                    r['person']='可能有路人，请核对是否单人'
            # Record only whether the reference comparison passed. Image quality does not measure
            # identity similarity.
            r['likely']=bucket=='portrait' and likely and not r['manual'] and not r['pick']
            # Same-day context, aliases, boundaries and older evidence aid search only. Keep manual
            # decisions authoritative.
            r['search']=' '.join([*r['names'],r['taken'],r['year'],self._display_kind(r),r['reason'],r['person'],
                r['source'],*(r[k] for k in FIELDS),'大连' if not self.friend and before['dalian'] else '',
                row['reason'] if r['manual'] else '']).casefold()
            if r['timeEligible'] or r['confirmedTime']:
                r['search']+=' '+' '.join([r['confirmedTime'],r['dateHint'],r['timeCity'],r['albumTitle']]).casefold()
            # Preserve original evidence and order. Filter user-trashed items just before display.
            if r['hash'] in self.trashed:
                continue
            if r['timeEligible'] and r['timeStatus'] in ('pending','auto','defer'):
                self.groups['time'].append(r)
            self.groups['all'].append(r)
            if r['pick']:
                self.groups['selected'].append(r)
                if not r['manualPlace'] and not r['gps']:
                    self.groups['place'].append(r)
            elif bucket and not r['manual']:
                self.groups[bucket].append(r)
            if r['manual'] or r['manualPlace'] or r['timeAt'][0]:
                self.groups['done'].append(r)
        for key,items in self.groups.items():
            if self.framing and key in ('portrait','landscape'):
                items.sort(key=lambda r: representatives[r['id']])
            elif key in ('portrait','landscape','place'):
                items.sort(key=lambda r: (not r['likely'] if key=='portrait' else False,
                    r['hash'] not in self.attention and r['kind']!='单人照',
                    not self.friend and r['year'] not in OLD,
                    r['kind'] not in ('风景照','单人照'),
                    not (r['ai'].get('faces')==1 and r['ai'].get('people')==1) if key=='portrait' else False,
                    'phone' not in r['src'],not r['taken'],r['taken'],r['id']))
            else:
                items.sort(key=lambda r:(r['confirmedTime'] or r['taken'],r['id']),reverse=True)
        if self.framing:
            order=read_order(self.home)
            # Rank only verified candidates. Keep stable ordering where scores are unavailable.
            self.groups['portrait'].sort(key=lambda r: (not r['likely'],
                order.get(r['hash'],len(order)) if r['likely'] else 0))
        priority={'pending':0,'defer':1,'auto':2}
        self.groups['time'].sort(key=lambda r:(priority[r['timeStatus']],r['timeCity'],r['dateHint'],r['id']))
        self.groups['place'].sort(key=lambda r: (not r['suggested'],
            {'较高':0,'中':1,'低':2}.get(r['confidence'],3)))
        # For legacy callers, merge and order before deriving subsets to avoid counting sources or
        # evidence twice.
        self.groups['likely']=[r for r in self.groups['portrait'] if r['likely']]

    def search_ids(self,q,*,removed=False):
        """Read review hints from the index without loading previews, syncing or touching undo history."""
        term=str(q or '').strip()[:150].casefold()
        if not term:
            return []
        with self.lock:
            if self.closed:
                raise Problem('窗口已关闭')
            self._reload()
            if removed:
                return [r['id'] for r in self.data.values() if self.trashed.get(r['hash']) not in (None,trash.PURGED) and term in r['search']]
            return [r['id'] for r in self.groups['all'] if term in r['search']]

    def _img(self,r,large=False):
        if not re.fullmatch('[a-f0-9]{64}',r['hash']):
            return ''
        for sub in (('preview','thumbs') if large else ('thumbs',)):
            path=self.home/sub/(r['hash']+'.jpg')
            try:
                if verify_chain(path).st_size<=12*1024**2:
                    return url(rotation.render(path.read_bytes(),self._rotations.get(r['hash']),960))
            except OSError:
                continue
        return ''

    def _display_kind(self,r):
        return '合照' if r['kind']=='单人照' and r['hash'] in self.group_keys else r['kind']

    def _item(self,r):
        return dict({k:r[k] for k in ('id','name','taken','year','sources','kind','pick','reason','person',
                *FIELDS,'source','confidence','gps','suggested','manualPlace','clearable','manual',
                'manualKind','decision','theme','themeDetail','manualLight','themeManual','themePending','terrainPending',
                'confirmedTime','timeStatus','albumTitle','timeCity','dateHint',
                'timeEligible','timeEditable','timeOverride','previousTime')},kind=self._display_kind(r),thumb=self._img(r))

    def _theme_list(self,required,*,reviewed=False,history=False):
        """Use the time review map snapshot. Match by digest because temporary map IDs differ from
        library IDs.
        """
        self.theme_seen={}
        self.reviewing_themes=reviewed
        rows=[r for r in self.groups['selected'] if r['kind'] in ('风景照','单人照')]
        if not rows:
            return
        try:
            self.times.refresh()
            lookup=self.times.by_hash
            # An open WAL file's modification time may lag behind ongoing imports.
            if any(lookup.get(r['hash'],{}).get('kind')!=r['kind'] for r in rows):
                self.times.generation=None
                self.times.refresh()
                lookup=self.times.by_hash
                if required and any(lookup.get(r['hash'],{}).get('kind')!=r['kind'] for r in rows):
                    raise Problem('照片库和图鉴正在更新，请稍后刷新题材确认')
            manual=theme_settings.read(self.times.mapper.theme_file)
            times=theme_settings.history(self.times.mapper.theme_file,manual) if history else {}
        except (OSError,ValueError,sqlite3.Error,TimeError,KeyError,RuntimeError):
            self.times.generation=None
            if required:
                raise Problem('暂时无法读取风景图鉴，请刷新后重试')
            return
        done={r['id'] for r in self.groups['done']}
        order={h:i for i,h in enumerate(manual,1)}
        for r in rows:
            p=lookup.get(r['hash'])
            if not p or p['kind']!=r['kind']:
                continue
            r.update(_theme_info(p))
            r['search']+=' '+r['theme']+' '+r['themeDetail']
            if r['manualLight']:
                r['search']+=' 光影旅途 '+r['manualLight']
            if r['theme']==MOUNTAIN:
                r['search']+=' '+OLD_MOUNTAIN
            if r['themePending']:
                self.theme_seen[r['hash']]=manual.get(r['hash'],'')
                self.groups['theme'].append(r)
            elif r['themeManual'] and r['hash'] in manual and r['theme'] in THEMES:
                # A photo may need classification, location and time review. Count it only once in the
                # overview.
                h=r['hash']
                r['themeAt']=(times.get(h,''),order[h])
                if r['id'] not in done:
                    self.groups['done'].append(r)
                    done.add(r['id'])
                if reviewed:
                    self.theme_seen[h]=manual[h]

    def _theme_edit(self,rows,theme='',detail='',undo=None):
        if undo is None:
            if theme not in THEMES:
                raise Problem('请选择有效的风景题材')
            if detail not in _DETAILS.get(theme,('',)):
                raise Problem('请选择该题材对应的子类')
            value=theme_settings.encode(theme,detail)
        # Recheck before saving in case another window moved, relabeled or classified the photo.
        self.times.generation=None
        self.times.refresh()
        path=self.times.mapper.theme_file
        manual=theme_settings.read(path)
        changes={}
        expected={}
        previous={}
        for r in rows:
            digest=r['hash']
            p=self.times.by_hash.get(digest)
            if not p or not r['pick'] or p['kind']!=r['kind'] or p['kind'] not in ('风景照','单人照'):
                raise Problem('所选照片的收录状态或分类已变化，请刷新')
            expected[digest]=manual.get(digest,'')
            if undo is None:
                previous[digest]=_theme_info(p)
                if self.reviewing_themes:
                    if not previous[digest]['themeManual'] or previous[digest]['themePending']:
                        raise Problem('题材复核状态已变化，请刷新')
                elif not previous[digest]['themePending']:
                    raise Problem('请在已复核的题材目录或风景图鉴中修改')
                if self.theme_seen.get(digest)!=expected[digest]:
                    raise Problem('题材已在其他位置修改，请刷新')
                changes[digest]=value
            else:
                original,applied,display,old_times=undo
                if digest not in applied or expected[digest]!=applied[digest]:
                    raise Problem('题材已在其他位置修改，请刷新')
                changes[digest]=original[digest]
        with closing(_db(self.media)) as db:
            db.execute('BEGIN')
            ids=[r['id'] for r in rows]
            query='SELECT id,hash,kind FROM library WHERE selected=1 AND id IN ('+','.join('?' for _ in ids)+')'
            current={i:(digest,kind) for i,digest,kind in db.execute(query,ids)}
            if current!={r['id']:(r['hash'],r['kind']) for r in rows}:
                raise Problem('所选照片已变化，请刷新')
            prior_times=theme_settings.change_many(path,changes,expected,
                restore_times=old_times if undo is not None else None)
        self.times.generation=None
        for r in rows:
            if undo is not None:
                r.update(display[r['hash']])
                self.theme_seen[r['hash']]=original[r['hash']]
            else:
                r.update(theme=theme,themeDetail=detail,manualLight='',themeManual=True,themePending=False,terrainPending=False)
                self.theme_seen.pop(r['hash'],None)
        return expected,changes,previous,prior_times

    def _batch_members(self,batch):
        if type(batch) is not int or not 0<batch<2**53:
            raise Problem('请核对导入批次')
        with closing(_db(self.media)) as db:
            db.execute('BEGIN')
            if not db.execute('SELECT 1 FROM jobs WHERE id=?',(batch,)).fetchone():
                raise Problem('导入批次不存在，请返回导入记录刷新')
            return frozenset(row[0] for row in db.execute('SELECT pid FROM job_photos WHERE job=?',(batch,)))

    def batch_pending(self,batch_id):
        """Count unique photos by existing review groups in a read-only session isolated from
        active edits and undo history.
        """
        members=self._batch_members(batch_id)
        if not members:
            return 0
        with closing(ReviewDesk(self.private)) as desk:
            desk._reload()
            desk._theme_list(True)
            return len({r['id'] for key in PENDING_VIEWS for r in desk.groups[key] if r['id'] in members})

    def _list(self,p):
        view=p.get('view','portrait')
        status=p.get('timeFilter','')
        if status not in ('','pending','auto','defer') or (status and view!='time'):
            raise Problem('请检查时间筛选项')
        folders=dict(DONE_FOLDERS,group='group') if self.friend else DONE_FOLDERS
        folder=p.get('folder','')
        source=p.get('source','')
        year=p.get('year','')
        if (view not in VIEWS or source not in ('','cloud','phone','local')
                or folder not in ('','place','time','theme',*folders.values()) or folder and view!='done'):
            raise Problem('请检查筛选项')
        # Retain all candidates, place and subject evidence. The batch limits only visibility and
        # available actions.
        members=self._batch_members(p['batch']) if 'batch' in p else None
        self._reload(history=view=='done',details=view=='time' or folder=='time')
        self._theme_list(view=='theme' or folder=='theme',reviewed=folder=='theme',history=view=='done')
        self.batch_ids=members
        groups=self.groups if members is None else {
            k:[r for r in rows if r['id'] in members] for k,rows in self.groups.items()}
        pool=groups[view]
        time_counts={}
        if view=='time':
            time_counts=dict(Counter(r['timeStatus'] for r in pool))
            if status:
                pool=[r for r in pool if r['timeStatus']==status]
        counts={}
        if view=='done':
            # Count each photo once in the overview. Sort selection and place reviews independently by
            # their respective edit times.
            buckets={k:[] for k in (*folders.values(),'place','time','theme')}
            for r in pool:
                if r['decision']:
                    buckets[folders[r['decision']]].append(r)
                if r['manualPlace']:
                    buckets['place'].append(r)
                if r['timeAt'][0]:
                    buckets['time'].append(r)
                if r['themeAt'][1]:
                    buckets['theme'].append(r)
            counts={k:len(v) for k,v in buckets.items()}
            if folder:
                pool=buckets[folder]
            def when(r):
                if folder=='theme':
                    return r['themeAt']
                if folder=='time':
                    return r['timeAt']
                if folder=='place':
                    return r['locatedAt']
                if folder:
                    return r['classifiedAt']
                return max(r['classifiedAt'],r['locatedAt'],r['timeAt'],r['themeAt'])
            pool.sort(key=lambda r:(when(r),r['id']),reverse=True)
        q=str(p.get('q','')).strip().casefold()[:100]
        matches=[r for r in pool if (not source or source in r['src']) and
            (not year or r['year']==year or (year=='unknown' and not r['year']) or
            (year=='old' and r['year'] in OLD)) and (not q or q in r['search'])]
        size=max(1,min(48,int(p.get('size',30))))
        start=(max(1,int(p.get('page',1)))-1)*size
        items=[]
        for r in matches[start:start+size]:
            item=self._item(r)
            if view=='done':
                item['reviewedAt']=when(r)[0]
            items.append(item)
        return dict(items=items,total=len(matches),framing=self.framing,doneCounts=counts,timeCounts=time_counts,
            counts={key:len(v) for key,v in groups.items()},provinces=self.catalog,
            years=sorted({r['year'] for r in groups['all'] if r['year']}),
            undo=bool(self.last and (members is None or members.issuperset(self.last[1]))))

    def _verify(self,ids):
        if not isinstance(ids,list) or not 1<=len(ids)<=48 or not all(
                type(k)==int and k in self.data for k in ids) or len(set(ids))!=len(ids):
            raise Problem('请选择本页中的照片')
        if self.batch_ids is not None and not self.batch_ids.issuperset(ids):
            raise Problem('请选择当前批次中的照片')
        rows=[self.data[k] for k in ids]
        if any(r['hash'] in self.trashed for r in rows):
            raise Problem('照片已移至回收站，请先恢复。')
        return rows

    def _protect(self):
        for file in (self.media,self.travel):
            if file in self.saved or (file==self.travel and not file.is_file()):
                continue
            with closing(_db(file)) as db:
                backup(db,file.parent)
            self.saved.add(file)

    def _classify(self,rows,choice,undo=None,*,selected=None):
        from . import frozen
        changes=[]
        with closing(_db(self.media,True)) as db,db:
            db.execute('BEGIN IMMEDIATE')
            groups=set()
            ids=[r['id'] for r in rows]
            history=manual_history(db,ids)
            tables={t[0] for t in db.execute("SELECT name FROM sqlite_master WHERE type='table'")}
            active='curation_override' in tables
            friend=self.friend and 'm9_people' in tables
            group_choice=choice=='group'
            if group_choice:
                if not friend:
                    raise Problem('当前图库不支持合照')
                choice='me'
            include=not undo and choice in ('me','nature')
            restoring=bool(undo and undo[0].before is not None)
            # Snapshot the batch before editing so one change cannot alter a later group member's
            # visibility.
            # 先快照整批，避免前一项改判临时改变同组后一项的展示状态。
            query='SELECT id,kind,selected FROM library WHERE id IN ('+','.join('?' for _ in ids)+')'
            tracking=include or (not undo and choice=='exclude')
            snapshot={pid:(kind,pick) for pid,kind,pick in db.execute(query,ids)} if tracking else {}
            if tracking and len(snapshot)!=len(ids):
                raise Problem('照片已变化，请刷新')
            for i,r in enumerate(rows):
                if 'albumKind' in r and snapshot.get(r['id'])!=(r['albumKind'],1):
                    raise Problem('照片类型或收录状态已更新，请刷新')
                args=r['id'],r['hash']
                old=db.execute('SELECT manual,manual_pick,sim,favorite FROM photos WHERE id=? AND hash=?',args).fetchone()
                eid,kind,reviewed=history.get(r['id'],(None,None,False))
                saved=undo[i] if undo else None
                if old is None or (saved and (old[:2]!=saved.after or eid!=saved.edit_id)):
                    raise Problem('分类已变动，请刷新')
                quick=selected is not None
                # Quick undo restores favorites. Review undo restores only classification and keeps
                # later notes, favorites and stars.
                if quick and saved and (old['favorite']!=saved.saved_favorite or db.execute(
                        'SELECT 1 FROM edits WHERE pid=? AND id>? LIMIT 1',(r['id'],eid)).fetchone()):
                    raise Problem('照片已在其他位置修改，不能覆盖后续操作')
                if restoring and not quick:
                    for (raw,) in db.execute('SELECT changes FROM edits WHERE pid=? AND id>?',(r['id'],eid)):
                        patch=json.loads(raw)
                        if not isinstance(patch,dict) or set(patch)-{'favorite','stars','note'}:
                            raise Problem('照片已在其他位置修改，不能覆盖后续操作')
                if old['sim'] is not None and not (include or restoring):
                    groups.add(old['sim'])
                reviewed=reviewed and kind==old['manual']
                override=active and bool(db.execute("""SELECT 1 FROM curation_override
                    WHERE pid=? AND digest=? AND kind=?""",(*args,old['manual'])).fetchone())
                after=saved.original if saved else CHOICES[choice]
                protected=frozen.old(db,r['hash'])
                before=None
                if include:
                    before=display_state(db,r['hash'],tables)
                    before['kind'],before['selected']=snapshot[r['id']]
                    pin_include(db,r['hash'],before,after[0])
                if restoring and display_state(db,r['hash'],tables)!=saved.expected:
                    raise Problem('精选分组或范围已更新，未覆盖后续修改')
                moment=stamp()
                favorite=old['favorite']
                if quick:
                    favorite=saved.favorite if saved else (0 if choice=='exclude' else favorite)
                db.execute('UPDATE photos SET manual=?,manual_pick=?,favorite=?,last_edit=? WHERE id=? AND hash=?',
                           (*after,favorite,moment,*args))
                old_group=None
                if friend:
                    entry=db.execute('SELECT manual_group FROM m9_people WHERE digest=?',(r['hash'],)).fetchone()
                    old_group=entry[0] if entry else None
                    # Preserve the portrait subtype on manual exclusion so the recent exclusions view
                    # can restore it.
                    if saved or choice in ('me','auto'):
                        group_value=saved.old_group if saved else None if choice=='auto' else int(group_choice)
                        db.execute('''INSERT INTO m9_people(digest,manual_group) VALUES(?,?)
                            ON CONFLICT(digest) DO UPDATE SET manual_group=excluded.manual_group''',
                            (r['hash'],group_value))
                if restoring:
                    undo_pin(db,r['hash'],saved.before)
                elif saved:
                    frozen.restore(db,r['hash'],saved.protected)
                # Keep label provenance on undo. An UPDATE trigger must not turn an old generic label
                # into identity confirmation.
                # 撤销时保留原分类的来源。不能因 UPDATE 触发器把旧普通标签变成本人确认。
                review=saved.reviewed if saved else True
                if saved and active and not review and not saved.override:
                    db.execute('DELETE FROM curation_override WHERE pid=?',(r['id'],))
                event=dict(manual=after[0],manual_pick=after[1],review=review)
                if saved:
                    event['choiceUndo']=saved.edit_id
                elif choice=='exclude':
                    event['recentFrom']=recent.origin(*snapshot[r['id']],old['favorite'])
                    recent.mark_release(db,event,r['id'],r['hash'],moment)
                if quick:
                    event.update(favorite=favorite,quick=True)
                change=dumps(event)
                edit=db.execute('INSERT INTO edits(pid,changes,stamp) VALUES(?,?,?)',
                                (r['id'],change,moment))
                expected=display_state(db,r['hash'],tables) if include else None
                changes.append(_ChoiceChange(old[:2],after,reviewed,override,edit.lastrowid,
                                             old['favorite'],favorite,protected,before,expected,old_group))
            # Reuse M1 group preferences without constructing Library, which would alter import jobs.
            for group in groups:
                Library.elect(SimpleNamespace(db=db),group)
            if selected is not None or include or restoring:
                result={pid:(kind,pick) for pid,kind,pick in db.execute(query,ids)}
                if include and any(result.get(pid)!=CHOICES[choice] for pid in ids):
                    raise Problem('本次收录未能全部生效，已回退')
                if restoring and any(result.get(pid)!=(s.before['kind'],s.before['selected'])
                                     for pid,s in zip(ids,undo)):
                    raise Problem('分组或分类已变更，撤销已回退')
                if selected is not None:
                    selected.extend(pid for pid,(_,pick) in result.items() if pick)
        self.pending_sync=True
        return changes

    def _quick_choice(self,action,p):
        """Allow bulk edits from the viewer or current page without opening review. Retain one
        separate undo record.
        """
        selected=[]
        result=dict(ok=True,selected=selected)
        if action=='quickUndo':
            if not self.quick or self.quick[0]!=p.get('token'):
                raise Problem('撤销提示已失效')
            _,rows,changes=self.quick
            self._classify(rows,None,changes,selected=selected)
            self.quick=None
        else:
            ids=p['ids']
            if (not isinstance(ids,list) or not 1<=len(ids)<=36
                    or any(type(i) is not int or i<=0 for i in ids)
                    or (p['choice'] not in ('me','nature','exclude') and not (self.friend and p['choice']=='group'))):
                raise Problem('请选择要分类的照片')
            with closing(_db(self.media)) as db:
                rows=db.execute('SELECT id,hash FROM photos WHERE id IN ('+
                                ','.join('?' for _ in ids)+')',ids).fetchall()
            if len(rows)!=len(ids):
                raise Problem('照片已变化，请刷新')
            if any(r['hash'] in self.trashed for r in rows):
                raise Problem('照片已移至回收站，请先恢复。')
            self._protect()
            token=uuid4().hex
            changes=self._classify(rows,p['choice'],selected=selected)
            self.quick=(token,rows,changes)
            result['token']=token
            if self.last and self.last[0]=='choice' and set(self.last[1]).intersection(ids):
                self.last=None
        try:
            self._sync()
        except Exception:
            # M1 has committed. Keep the undo token and retry sync when the review panel opens.
            result['notice']='分类已保存，地点索引将在下次复核时重试同步。'
        return result

    def _sync(self):
        if self.pending_sync and self.travel.is_file():
            with closing(Journeys(self.private)) as service:
                service._refresh()
                if service.notice:
                    raise Problem('分类已保存，行程库暂时无法更新。请刷新重试')
        self.pending_sync=False

    def _place(self,rows,place,undo=None):
        if place is not None and not undo:
            if not isinstance(place,dict) or not set(place)<=set(FIELDS):
                raise Problem('请检查核对地点')
            place={k:str(place.get(k,'')).strip() for k in FIELDS}
            if (any(len(s)>120 or '\0' in s for s in place.values()) or
                    place['province'] not in self.catalog or
                    place['city'] and place['city'] not in self.catalog[place['province']]):
                raise Problem('请核对省市和地点名称')
        if not self.travel.is_file():
            if undo or place is None:
                raise Problem('没有可撤销或清除的地点记录')
            # Create the trip database only when saving the first valid location. Browsing and
            # labeling need no M2 database.
            verify_chain(self.private)
            if self.travel.parent.exists() or self.travel.parent.is_symlink():
                verify_chain(self.travel.parent)
            if self.travel.is_symlink():
                raise Problem('行程库路径无效')
            with closing(Journeys(self.private)) as service:
                service._refresh()
                if service.notice:
                    raise Problem('行程库暂时无法更新，请刷新重试')
            self._protect()
        changes=[]
        with closing(_db(self.travel,True)) as db,db:
            db.execute('BEGIN IMMEDIATE')
            for i,r in enumerate(rows):
                digest=r['hash']
                old=db.execute('SELECT id,manual FROM images WHERE hash=?',(digest,)).fetchone()
                if 'albumPlace' in r and (old[1] if old else None)!=r['albumPlace']:
                    raise Problem('照片地点已更新，请刷新')
                if not old:
                    if undo:
                        raise Problem('照片已变动，请刷新')
                    # Create hidden records for unselected photos. Normal M2 sync adds location
                    # evidence and restores visibility.
                    db.execute("""INSERT INTO images(hash,taken,kind,score,selected,raw,visible)
                        VALUES(?,?,?,?,0,'{}',0)""",(digest,r['taken'],r['kind'],r['rank']))
                    old=db.execute('SELECT id,manual FROM images WHERE hash=?',(digest,)).fetchone()
                if undo:
                    if old[1]!=undo[i][1]:
                        raise Problem('地点已变动，请刷新')
                    after=undo[i][0]
                elif place is None:
                    if old[1] and not str(json.loads(old[1]).get('reason','')).startswith('复核台手动确认地点'):
                        raise Problem('请在行程与地点中清除其他窗口确认的地点')
                    after=None
                else:
                    original=self.geo[r['id']]
                    xy=r['meta'].get('gps')
                    keep=original['gps'] and all(original[k]==place[k] for k in ('province','city'))
                    x,y=xy if xy and keep else (None,None)
                    after=dumps(dict(**place,lon=x,lat=y,source=MANUAL,confidence='高',
                                     reason='复核台手动确认地点，不自动计入旅行'))
                db.execute('UPDATE images SET manual=? WHERE id=?',(after,old[0]))
                db.execute('INSERT INTO changes(action,stamp,detail) VALUES(?,?,?)',
                    ('复核台地点修改',stamp(),dumps(dict(id=old[0],before=old[1],after=after))))
                changes.append((old[1],after))
        return changes

    def call(self,action,payload=None):
        with self.lock:
            try:
                p={} if payload is None else payload
                if self.closed or not isinstance(p,dict):
                    raise Problem('窗口已关闭或输入有误')
                if action!='list':
                    self._visibility()
                if action in ('list','detail','timeOptions','timePhotos'):
                    self._rotations=rotation.current(self.home)
                if action in ('quickClassify','quickUndo'):
                    return self._quick_choice(action,p)
                if action=='list':
                    self._sync()
                    return dict(ok=True,**self._list(p))
                if action=='detail':
                    r=self._verify([p['id']])[0]
                    detailed=bool(r.get('timeEligible'))
                    self.times.load(detailed)
                    self.times.describe(r,detailed)
                    self.times.remember(r)
                    return dict(ok=True,item=self._item(r),preview=self._img(r,True))
                if action=='timeOptions' and set(p)=={'ids'}:
                    return dict(ok=True,**self.times.options(self._verify(p['ids']),self._img))
                if action=='timePhotos' and set(p)=={'ids','album','page'}:
                    return dict(ok=True,**self.times.expand(self._verify(p['ids']),p['album'],p['page'],self._img))
                if action=='edit':
                    rows=self._verify(p['ids'])
                    if set(p) in ({'ids','theme'},{'ids','theme','detail'}):
                        changes=self._theme_edit(rows,p['theme'],p.get('detail',''))
                        kind='theme'
                    elif set(p)=={'ids','time'}:
                        changes=self.times.edit(rows,p['time'])
                        kind='time'
                    elif set(p)=={'ids','choice'} and (p['choice'] in CHOICES or (self.friend and p['choice']=='group')):
                        self._protect()
                        changes=self._classify(rows,p['choice'])
                        kind='choice'
                    elif set(p)=={'ids','place'}:
                        self._protect()
                        changes=self._place(rows,p['place'])
                        kind='place'
                    else:
                        raise Problem('请选择分类或地点操作')
                    self.last=(kind,p['ids'][:],changes)
                elif action=='undo' and self.last:
                    kind,ids,changes=self.last
                    rows=self._verify(ids)
                    if kind=='theme':
                        self._theme_edit(rows,undo=changes)
                    elif kind=='time':
                        self.times.undo(rows,changes)
                    elif kind=='place':
                        self._place(rows,None,changes)
                    else:
                        self._classify(rows,None,changes)
                    self.last=None
                else:
                    raise Problem('不支持此操作')
                self._sync()
                return dict(ok=True)
            except (Problem,TimeError,AlbumError) as exc:
                return dict(ok=False,error=str(exc))
            except Exception:
                return dict(ok=False,error='操作未完成。请刷新并检查本机图库或磁盘空间')
````

</details>

<details>
<summary><code>m1/review_order.py</code></summary>

````python
"""Local review order stores existing candidate digests only. Exclude face features and similarity scores."""
import json
from pathlib import Path
import re
from tempfile import NamedTemporaryFile

from .reader import verify_chain

FILENAME='portrait-order.json'


def read_order(home):
    path=home/FILENAME
    try:
        if verify_chain(path).st_size>4*1024**2:
            return {}
        values=json.loads(path.read_bytes())
        if isinstance(values,list) and all(isinstance(k,str) and re.fullmatch('[a-f0-9]{64}',k) for k in values):
            return {key:i for i,key in enumerate(values)}
    except (OSError,ValueError,RecursionError):
        pass
    return {}


def write_order(home,keys):
    if not keys:
        return
    verify_chain(home)
    path=home/FILENAME
    if path.exists() or path.is_symlink():
        verify_chain(path)
    with NamedTemporaryFile(dir=home,delete=False) as f:
        tmp=Path(f.name)
        f.write(json.dumps(keys).encode('ascii'))
    try:
        tmp.replace(path)
    finally:
        tmp.unlink(missing_ok=True)
````

</details>

<details>
<summary><code>m1/rotation.py</code></summary>

````python
"""Rotate display clockwise from the EXIF-corrected preview. Preserve originals and the analysis cache."""
import base64
import io
import json
import os
from pathlib import Path
import re
import stat
import tempfile
import threading

from PIL import Image
from .reader import verify_chain


FILE = 'rotations.json'
_MAX = 8 * 1024**2
_LOCK = threading.RLock()
_TURN = {90:Image.Transpose.ROTATE_270, 180:Image.Transpose.ROTATE_180, 270:Image.Transpose.ROTATE_90}
_JPEG = 'data:image/jpeg;base64,'


def _checked(items):
    if not isinstance(items, dict) or any(
            not isinstance(k, str) or not re.fullmatch('[0-9a-f]{64}', k)
            or type(v) is not int or v not in _TURN for k,v in items.items()):
        raise ValueError('照片方向记录格式异常，请检查本地备份。')
    return items


def read(home):
    """Map digests to display angles. Never replace damaged records with empty results."""
    path = Path(home).absolute() / FILE
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        return {}
    if not stat.S_ISREG(info.st_mode) or not 0 < info.st_size <= _MAX:
        raise ValueError('照片方向记录大小异常。')
    with path.open('rb') as f:
        raw = f.read(info.st_size + 1)
    if len(raw) != info.st_size:
        raise ValueError('照片方向记录已变化，请重试。')
    try:
        return _checked(json.loads(raw))
    except (RecursionError, UnicodeError, json.JSONDecodeError) as e:
        raise ValueError('照片方向记录无法读取，请检查本地备份。') from e


def current(home):
    """Allow browsing with a damaged orientation file. Validate writes strictly and keep the
    original record.
    """
    try:
        return read(home)
    except (ValueError, OSError):
        return {}


def write(home, values):
    """Atomically replace orientation records only inside an existing library directory."""
    data = json.dumps(_checked(values), sort_keys=True, separators=(',', ':')).encode('ascii')
    if len(data) > _MAX:
        raise ValueError('照片方向记录超出大小限制。')
    folder = Path(home).absolute()
    with _LOCK:
        verify_chain(folder)
        read(folder)
        with tempfile.NamedTemporaryFile(dir=folder, prefix='.rotations-', delete=False) as f:
            temp = Path(f.name)
            try:
                f.write(data)
                f.flush()
                os.fsync(f.fileno())
            except BaseException:
                f.close()
                temp.unlink(missing_ok=True)
                raise
        try:
            os.replace(temp, folder / FILE)
        finally:
            temp.unlink(missing_ok=True)


def turn(home, digest):
    """Rotate 90 degrees clockwise. Remove the entry when orientation returns to its starting position."""
    with _LOCK:
        values = read(home)
        angle = (values.pop(digest, 0) + 90) % 360
        if angle:
            values[digest] = angle
        write(home, values)
        return angle


def render(data, angle, edge=5000):
    """Process only generated JPEGs. Do not reapply original EXIF orientation or overwrite cached files."""
    if not data or not angle:
        return data
    try:
        with Image.open(io.BytesIO(data), formats=['JPEG']) as im:
            if max(im.size) > edge:
                return b''
            with im.transpose(_TURN[angle]) as view:
                out = io.BytesIO()
                view.save(out, 'JPEG', quality=94, exif=b'')
                return out.getvalue()
    except (OSError, ValueError, Image.DecompressionBombError):
        return b''


def _url(image, angle, edge):
    if not image or not angle or not image.startswith(_JPEG):
        return image
    raw = render(base64.b64decode(image[len(_JPEG):],validate=True), angle, edge)
    return _JPEG + base64.b64encode(raw).decode('ascii') if raw else ''


def library_images(home, db, result):
    """Correct only thumbnails, the current preview and burst members returned in this UI response."""
    selected = result.get('photo')
    photos = ([selected, *result['similar'], *result['burst']] if selected else result.get('items', []))
    if not photos:
        return
    values = current(home)
    if not values:
        return
    ids = list({p['id'] for p in photos})
    query = 'SELECT id,hash FROM photos WHERE id IN ('+','.join('?' for _ in ids)+')'
    angles = {i:values[h] for i,h in db.execute(query,ids) if h in values}
    for p in photos:
        if p['id'] in angles:
            angle = angles[p['id']]
            p['rotation'] = angle
            p['thumb'] = _url(p['thumb'], angle, 312)
    if selected and selected['id'] in angles:
        result['preview'] = _url(result['preview'], angles[selected['id']], 960)
````

</details>

<details>
<summary><code>m1/frozen.py</code></summary>

````python
"""Protect a reviewed batch once by content ID. Leave photos and edit history unchanged."""
from contextlib import closing
from pathlib import Path
import sqlite3


def active(db):
    return bool(db.execute("SELECT 1 FROM sqlite_master WHERE type='table' AND name='travel_frozen'").fetchone())


def read(db):
    """Return the effective classification and inclusion after a manual override."""
    if not active(db):
        return {}
    return {k: (kind, pick) for k, kind, pick in db.execute('SELECT digest,kind,selected FROM travel_frozen')}


def old(db, digest):
    if active(db):
        row = db.execute('SELECT kind,selected FROM travel_frozen WHERE digest=?', (digest,)).fetchone()
        if row:
            return tuple(row)


def restore(db, digest, previous):
    """Restore the original visibility on undo, including hidden group members with matching manual labels."""
    if previous is not None:
        kind, pick = previous
        db.execute('UPDATE travel_frozen SET kind=?,selected=? WHERE digest=?', (kind, pick, digest))


def ranking():
    from .curation import TRAVEL_RANK
    # Keep reviewed visibility for old photos. Rank new photos only where no older version represents
    # the same image.
    # 旧图直接沿用已核对的展示状态。仅新图参加竞选，已有旧图的同图组不再推举新版本。
    return TRAVEL_RANK.replace('AS\n    SELECT c.id,', """AS
        SELECT p.id,1 AS rank FROM photos p JOIN travel_frozen f ON f.digest=p.hash
            WHERE f.selected=1
        UNION ALL SELECT c.id,""") + """
        AND c.hash NOT IN (SELECT digest FROM travel_frozen)
        AND coalesce(g.cluster,-c.id) NOT IN (
            SELECT coalesce(t.cluster,-p.id) FROM travel_frozen f
            JOIN photos p ON p.hash=f.digest LEFT JOIN travel_groups t ON t.digest=f.digest)"""


def _curated():
    from .curation import CREATE
    return CREATE[3].replace('CASE WHEN p.manual NOT IN', '''CASE WHEN f.digest IS NOT NULL THEN f.kind
          WHEN p.manual NOT IN''') + '\n        LEFT JOIN travel_frozen f ON f.digest=p.hash'


def protect_plan(db, plan):
    """Reuse saved groups, representatives, themes and scope. Direct matches inherit their
    original group ID.
    """
    kept = {k: group for k, group in db.execute("""SELECT f.digest,coalesce(g.cluster,-p.id)
            FROM travel_frozen f JOIN photos p ON p.hash=f.digest
            LEFT JOIN travel_groups g ON g.digest=f.digest""")}
    if any(digest in kept for digest, _ in plan.get('reviews', ())):
        raise ValueError('锁定照片请通过人工复核修改')
    aliases = {}
    for digest, group, _ in plan['groups']:
        if digest in kept:
            aliases.setdefault(group, kept[digest])
    return dict(plan,
        groups=[(k, aliases.get(group, group), priority) for k, group, priority in plan['groups'] if k not in kept],
        themes=[r for r in plan['themes'] if r[0] not in kept],
        choices=[r for r in plan['choices'] if r[0] not in kept],
        scope=[r for r in plan.get('scope', ()) if r[0] not in kept],
        links=[r for r in plan.get('links', ()) if r[0] not in kept])


def _snapshot(db):
    return [tuple(r) for r in db.execute("""SELECT id,hash,kind,selected,score,reason,manual,manual_pick,
        favorite,stars,note,taken,meta,sim,burst,chosen,best FROM library ORDER BY id""")]


def _check(db):
    if (db.execute('PRAGMA integrity_check').fetchone()[0] != 'ok'
            or db.execute('PRAGMA foreign_key_check').fetchone()):
        raise ValueError('照片索引核验未通过')


def _install(db, before):
    from .curation import TRAVEL_VIEW, TRAVEL_RANK
    if not before or db.execute("SELECT sql FROM sqlite_master WHERE name='library'").fetchone()[0] != TRAVEL_VIEW:
        raise ValueError('请先完成旅行精选升级')
    if db.execute("SELECT sql FROM sqlite_master WHERE name='curated_rank'").fetchone()[0] != TRAVEL_RANK:
        raise ValueError('请核对当前精选版本')
    if db.execute("""SELECT 1 FROM photos p LEFT JOIN curation c ON c.pid=p.id AND c.digest=p.hash
                     AND c.version=p.version AND c.original_ai=p.ai WHERE c.pid IS NULL LIMIT 1""").fetchone():
        raise ValueError('还有未完成精选的照片，请先完成这一批导入')
    db.execute("""CREATE TABLE travel_frozen(
        digest TEXT PRIMARY KEY,original_kind TEXT NOT NULL,original_pick INTEGER NOT NULL,
        kind TEXT NOT NULL,selected INTEGER NOT NULL CHECK(selected IN (0,1)),
        CHECK(selected=0 OR kind IN ('单人照','风景照')))""")
    db.execute("""INSERT INTO travel_frozen
        SELECT hash,kind,selected,kind,selected FROM library""")
    # Preserve both manual fields and automatic decisions without recording either as a new edit.
    # Update only after manual relabeling or inclusion changes. Ignore favorites, ratings, group
    # preferences and source changes.
    db.execute("""CREATE TRIGGER travel_frozen_manual AFTER UPDATE OF manual,manual_pick ON photos
        WHEN NEW.manual IS NOT OLD.manual OR NEW.manual_pick IS NOT OLD.manual_pick
          OR NEW.manual_pick IS NOT NULL
        BEGIN
          UPDATE travel_frozen SET kind=coalesce(NEW.manual,original_kind),
            selected=CASE WHEN coalesce(NEW.manual,original_kind) NOT IN ('单人照','风景照')
                     THEN 0 ELSE coalesce(NEW.manual_pick,original_pick) END WHERE digest=NEW.hash;
        END""")
    db.execute('DROP VIEW library')
    db.execute('DROP VIEW curated_rank')
    db.execute('DROP VIEW curated')
    db.execute(_curated())
    db.execute(ranking())
    db.execute(TRAVEL_VIEW)
    if _snapshot(db) != before:
        raise RuntimeError('锁定前后照片状态不一致，已取消')
    _check(db)


def freeze(home, apply=False):
    """Dry-run in memory by default. Verify backup recovery before applying. Repeated runs
    preserve the protected set.
    """
    from .rescreen import connect
    from .library import backup
    home = Path(home).resolve()
    with closing(connect(home, write=apply)) as db, db:
        if apply:
            db.execute('BEGIN IMMEDIATE')
        if active(db):
            protected = read(db)
            return dict(total=len(protected), selected=sum(v[1] for v in protected.values()), applied=False)
        before = _snapshot(db)
        stats = dict(total=len(before), selected=sum(r[3] for r in before), applied=apply)
        with closing(sqlite3.connect(':memory:')) as trial:
            trial.execute('PRAGMA trusted_schema=OFF')
            if apply:
                with closing(connect(home)) as src:
                    path = Path(backup(src, home))
                with closing(sqlite3.connect(path.as_uri()+'?mode=ro', uri=True)) as saved:
                    saved.backup(trial)
                _check(trial)
                if _snapshot(trial) != before:
                    raise RuntimeError('备份恢复与锁定前不一致')
                stats['backup'] = path.name
            else:
                db.backup(trial)
            _install(trial, before)
        if apply:
            _install(db, before)
    return stats
````

</details>
