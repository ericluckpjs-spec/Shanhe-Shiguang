# Trip grouping and locations · 行程归组与地点判断

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m2/__init__.py</code></summary>

````python
"""Shanhe Shiguang places and trips."""
__version__ = "0.3.0"
````

</details>

<details>
<summary><code>m2/atlas.py</code></summary>

````python
"""Read the verified local cache of public landmarks, falling back to built-in points when
missing.
"""
from collections import defaultdict
from hashlib import sha256
from math import floor
from pathlib import Path
import json
from . import places

EXPECTED='14d711e3c17a2118785e223b6d65e101d9eb88eb06fa73310d489ac7d47da1a6'


class Atlas:
    def __init__(self,project):
        self.cells=defaultdict(list)
        self.version='m2-a'
        self.count=len(places.LANDMARKS)
        self.warning=''
        path=Path(project)/'.local'/'m2'/'wikidata_landmarks.json'
        try:
            if path.is_symlink() or path.stat().st_size>3_000_000:
                raise ValueError()
            raw=path.read_bytes()
            if sha256(raw).hexdigest()!=EXPECTED:
                raise ValueError()
            items=json.loads(raw)['items']
            extra=[places.Landmark(*(p[k] for k in places.Landmark._fields)) for p in items]
        except (ValueError,KeyError,TypeError,OSError):
            self.warning='未加载扩展景点，仅使用内置参考点。'
            return
        for p in extra:
            self.cells[(floor(p.lon*100),floor(p.lat*100))].append(p)
        self.version+='-'+EXPECTED[:16]
        self.count+=len(extra)

    def locate(self,lon,lat):
        # At the supported latitudes, the eight neighboring 0.01-degree cells cover all search radii
        # up to 200 m.
        # 0.01 度网格的相邻八格已覆盖现有纬度范围内所有不大于 200 米的提示半径。
        x,y=floor(lon*100),floor(lat*100)
        extra=[p for i in range(x-1,x+2) for j in range(y-1,y+2)
               for p in self.cells.get((i,j),())]
        return places.resolve(lon,lat,extra=extra) if extra else places.resolve(lon,lat)
````

</details>

<details>
<summary><code>m2/backend.py</code></summary>

````python
"""Local M2 trip service. Confirm photo locations and visits separately."""
from __future__ import annotations
from collections import defaultdict, Counter
from datetime import date
import json
import math
from pathlib import Path
import sqlite3
import threading
import uuid

from m1 import trash
from .store import Store,pack,stamp
from . import places
from .atlas import Atlas
from .grouping import infer,describe
from .visit_time import annotate_group,capture_day,valid_when,visit_time
from .candidates import file_dates,proposals

TYPES=('实际旅游','长期居住','工作出差','探亲访友','短暂停留','机场或车站中转','非旅行','计划前往','尚未到访')
SPECIAL=('北京市','天津市','上海市','重庆市','香港特别行政区','澳门特别行政区')
NAMES=('province','city','area','spot')
EMPTY=dict.fromkeys(NAMES,'')
UNKNOWN=dict(**EMPTY,source='位置未知',confidence='未知',reason='没有可靠的位置依据')
MANUAL='用户手动确认'


class Problem(ValueError):
    pass


def clean(text,n=100):
    if text is None:
        return ''
    if not isinstance(text,str) or len(text)>n or '\0' in text:
        raise Problem('输入过长或格式无效，请检查。')
    return text.strip()


def iso(text):
    s=clean(text,10)
    if not s:
        return ''
    try:
        if date.fromisoformat(s).isoformat()!=s:
            raise ValueError()
        return s
    except ValueError:
        raise Problem('日期需要使用有效的年、月、日。')


def coordinate(lon,lat,manual=False):
    if lon in (None,'') and lat in (None,''):
        return None,None
    try:
        x,y=float(lon),float(lat)
        if (not isinstance(lon,bool) and not isinstance(lat,bool) and
                math.isfinite(x) and math.isfinite(y) and -180<=x<=180 and -90<=y<=90 and (x or y)):
            if not manual or (73<x<136 and 3<y<54):
                return x,y
    except (ValueError,TypeError):
        pass
    if manual:
        raise Problem('经度与纬度需同时填写，使用有效的中国境内 WGS84 坐标，或两项都留空。')
    return None,None


def valid_ids(values):
    if (not isinstance(values,list) or not values or len(values)>20000 or
            any(type(i) is not int or i<1 for i in values)):
        raise Problem('请先选择照片。')
    return list(dict.fromkeys(values))


def title_place(p):
    return p['city'] or p['province']


def primary(p):
    return p['city'] or (p['province'] if p['province'] in SPECIAL else '')


def route_of(rows):
    result=[]
    for p in rows:
        name=title_place(p)
        point=p['spot'] or p['area']
        if name and point:
            name+=' · '+point
        if name and (not result or name!=result[-1]):
            result.append(name)
    return result


def dominant(rows):
    if not rows:
        return EMPTY.copy()
    provinces=Counter(p['province'] for p in rows if p['province'])
    if not provinces:
        return EMPTY.copy()
    prov=provinces.most_common(1)[0][0]
    cities=Counter(p['city'] for p in rows if p['province']==prov and p['city'])
    city=cities.most_common(1)[0][0] if cities else ''
    # A single landmark along the route need not be the trip destination.
    return dict(EMPTY,province=prov,city=city)


def default_trip():
    return dict(EMPTY,name='',start='',end='',kind='',counted=False,important=False,note='',
                reflection='',cover=None,reason='',local=False)


class Backend:
    def __init__(self,private):
        self.lock=threading.RLock()
        self.store=Store(private)
        self.db=self.store.db
        self.regions=places.regions()
        self.atlas=Atlas(self.store.home.parents[1])
        self.layers=any(self.regions.values())
        self.notice=''
        self.revision=0
        self.hints={}
        self.file_days={}
        self.removed=frozenset()
        self._version=None
        self.closed=False
        self.dirty=True

    def close(self):
        with self.lock:
            if not self.closed:
                self.store.close()
                self.closed=True

    def _location(self,p):
        d={k:clean(p.get(k,''),120) for k in NAMES}
        if not d['province'] or d['province'] not in self.regions:
            raise Problem('请先选择省级行政区。')
        if d['city']==d['province'] and d['province'] in SPECIAL:
            d['city']=''
        if d['city'] and d['city'] not in self.regions[d['province']]:
            raise Problem('所选城市和省份不匹配，请从地级列表中选择。')
        return d

    def _snapshot(self,force):
        try:
            snap=self.store.snapshot(force)
        except (sqlite3.Error,OSError):
            if not self.notice:
                self.notice='照片库暂不可用，已保留上次同步的地点与行程。'
                self.dirty=True
            return
        if snap is None:
            return
        generation,rows=snap
        old={r['hash']:r for r in self.db.execute('SELECT * FROM images')}
        hints={}
        file_days=file_dates(self.store.reader) if any(not r['taken'] and r['selected'] for r in rows) else {}
        seen=set()
        changed=[]
        for r in rows:
            h=r['hash']
            meta=json.loads(r['meta'])
            path=Path(r['hint'] or '')
            hints[h]=(path.parent.name+' '+path.stem)[:500]
            seen.add(h)
            gps=meta.get('gps')
            lon,lat=coordinate(*gps) if isinstance(gps,list) and len(gps)==2 else (None,None)
            raw=dict(lon=lon,lat=lat,alt=meta.get('alt'),device=str(meta.get('model') or ''))
            if meta.get('linkedGPS'):
                raw['linkedGPS']=True
            if meta.get('linkedTime'):
                raw['linkedTime']=True
            prev=old.get(h)
            known=json.loads(prev['raw']) if prev else {}
            if lon is not None:
                same=(lon,lat)==(known.get('lon'),known.get('lat')) and known.get('choice')
                raw['atlas']=self.atlas.version if self.layers else ''
                if same and (not self.layers or not force and known.get('atlas')==self.atlas.version):
                    raw['choice']=known['choice']
                    raw['atlas']=known.get('atlas','')
                else:
                    match=self.atlas.locate(lon,lat) or {}
                    raw['choice']={**UNKNOWN,**match,'source':'GPS原始定位'}
            values=(r['taken'],r['kind'],r['score'],r['selected'],pack(raw))
            if not prev or not prev['visible'] or values!=tuple(prev[k] for k in ('taken','kind','score','selected','raw')):
                changed.append((h,*values))
        hidden=[(r['id'],) for h,r in old.items() if h not in seen and r['visible']]
        if changed or hidden:
            with self.db:
                self.db.executemany("""INSERT INTO images(hash,taken,kind,score,selected,raw) VALUES(?,?,?,?,?,?)
                    ON CONFLICT(hash) DO UPDATE SET taken=excluded.taken,kind=excluded.kind,score=excluded.score,
                    selected=excluded.selected,raw=excluded.raw,visible=1""",changed)
                self.db.executemany('UPDATE images SET visible=0 WHERE id=?',hidden)
        self.dirty=self.dirty or force or bool(changed or hidden) or hints!=self.hints or bool(self.notice)
        self.dirty=self.dirty or file_days!=self.file_days
        self.hints=hints
        self.file_days=file_days
        self.store.generation=generation
        self.notice=''

    def _refresh(self,force=False,removed=frozenset()):
        version=self.db.execute('PRAGMA data_version').fetchone()[0]
        self._snapshot(force)
        if self._version!=version:
            self.dirty=True
        if not self.dirty:
            return
        db=self.db
        conf=db.execute("SELECT v FROM settings WHERE k='home'").fetchone()
        home=json.loads(conf[0]) if conf else []
        self.saved={r['id']:dict(default_trip(),**json.loads(r['fields'])) for r in
                    db.execute('SELECT id,fields FROM trips WHERE archived_into IS NULL')}
        full={}
        old={}
        for r in db.execute("""SELECT i.*,coalesce(m.trip,'') AS trip FROM images i
                LEFT JOIN members m ON i.id=m.pid WHERE visible=1 ORDER BY taken,id"""):
            raw=json.loads(r['raw'])
            point=json.loads(r['manual']) if r['manual'] else raw.get('choice',UNKNOWN)
            pid=r['id']
            name=self.saved.get(r['trip'],{}).get('name','')
            item=dict(id=pid,hash=r['hash'],score=r['score'],selected=bool(r['selected']),label=r['kind'],
                      taken=r['taken'],trip=r['trip'],tripName=name,hint=self.hints.get(r['hash'],''),
                      lon=raw['lon'],lat=raw['lat'],alt=raw['alt'],device=raw['device'],gps=raw['lon'] is not None,
                      rawLon=raw['lon'],rawLat=raw['lat'])
            item.update(point)
            item['fileDay']=self.file_days.get(r['hash'],'')
            full[pid]=item
            old[pid]=r['auto']
        guessed=infer(list(full.values()),self.regions)
        updates=[]
        for pid,item in full.items():
            guess={}
            if item['source']=='位置未知' and not item['gps']:
                guess=guessed.get(pid,{})
                if self.notice and not guess:
                    guess=json.loads(old[pid])
                confirmed=self.saved.get(item['trip'])
                if not confirmed and guess.get('source')=='根据同一行程推断':
                    guess={}
                if not guess and confirmed and confirmed['kind'] not in TYPES[-2:]:
                    guess=dict(EMPTY,province=confirmed['province'],city=confirmed['city'],
                               source='根据同一行程推断',confidence='低',reason='仅参考所属行程主目的地，具体拍摄地待核对。')
                item.update(guess)
            encoded=pack(guess)
            if encoded!=old[pid]:
                updates.append((encoded,pid))
        if updates:
            with db:
                db.executemany('UPDATE images SET auto=? WHERE id=?',updates)
        self.full=full
        self.home=home
        self._version=version
        self._visible(removed)
        self.dirty=False

    def _visible(self,removed):
        # Trash only filters the view. Removing or restoring an item leaves images.visible and
        # location estimates intact.
        self.index={pid:p for pid,p in self.full.items() if p['hash'] not in removed}
        self.by_trip=defaultdict(list)
        for item in self.index.values():
            self.by_trip[item['trip']].append(item)
        candidates=[p for p in self.by_trip[''] if p['selected']]
        self.auto={}
        # Recompute display dates from current membership without rewriting saved records when a
        # window opens.
        self.times={tid:visit_time((p['taken'] for p in self.by_trip[tid]),record)
                    for tid,record in self.saved.items()}
        self.confirmed=[dict(t,**self.times[tid]) for tid,t in self.saved.items()
                        if t['counted'] and t['kind'] in TYPES[:-2]]
        result=proposals(candidates,self.home,self.confirmed)
        self.loose=set(result['loose'])
        self.group_counts=result['counts']
        for suggestion in result['groups']:
            group=[self.index[i] for i in suggestion['ids']]
            key=suggestion['id']
            self.auto[key]={**default_trip(),**dominant(group),**suggestion}
            self.by_trip[key]=group
        self.removed=removed
        self.revision+=1

    def _view(self,tid,d,compact=False):
        rows=self.by_trip[tid]
        start,end=d['start'],d['end']
        # For legacy clients, report days only for explicit date ranges. Gaps between photos do not
        # measure trip length.
        days=None
        if tid in self.saved:
            when=self.times[tid]
            d=dict(d,**when)
            if when['visitSource']=='photo':
                d.update(start=when['firstPhotoDay'],end=when['lastPhotoDay'])
            elif when['visitSource']=='legacy' and start and end:
                days=(date.fromisoformat(end)-date.fromisoformat(start)).days+1
        cover=d['cover']
        ids=[p['id'] for p in rows]
        if cover not in ids:
            cover=max(rows,key=lambda p:(p['selected'],p['score']),default={}).get('id')
        route=route_of(rows)
        if not route and title_place(d):
            route=route_of([d])
        return dict(d,id=tid,ids=ids,count=len(ids),cover=cover,days=days,route=route,
                    thumb=self.store.cache(self.index[cover]['hash']) if cover and not compact else '',
                    landscape=sum(p['label']=='风景照' and p['selected'] for p in rows),
                    portrait=sum(p['label']=='单人照' and p['selected'] for p in rows))

    def _overview(self,compact=False):
        photos=list(self.index.values())
        counts=dict(all=len(photos),picks=sum(p['selected'] for p in photos),gps=sum(p['gps'] for p in photos),
            located=sum(bool(p['province']) for p in photos),manual=sum(p['source']==MANUAL for p in photos),
            unknown=sum(not p['province'] for p in photos),
            inferred=sum('推断' in p['source'] for p in photos))
        saved=[self._view(t,d,compact) for t,d in self.saved.items()]
        saved.sort(key=lambda d:(d['important'],d['visitLast'],d['lastPhotoDay'],d['name']),reverse=True)
        visits=defaultdict(list)
        for d in sorted(saved,key=lambda p:(p['visitFirst'] or '9999',p['firstPhotoDay'])):
            if d['counted'] and primary(d):
                visits[(d['province'],primary(d))].append(d['name'])
        repeats=[dict(place=k[1],count=len(names),names=names) for k,names in visits.items() if len(names)>1]
        repeats.sort(key=lambda d:-d['count'])
        counts.update(trips=sum(t['counted'] for t in saved),cities=len(visits),
            revisits=sum(it['count']-1 for it in repeats))
        suggestions=[self._view(k,v,compact) for k,v in self.auto.items()]
        counts.update(loose=len(self.loose),grouped=sum(len(t['ids']) for t in suggestions))
        history=[dict(json.loads(r['data']),id=r['id']) for r in
                 self.db.execute('SELECT * FROM history WHERE trip IS NULL ORDER BY id')]
        note=' '.join(v for v in [self.notice, self.atlas.warning,
            '' if self.layers else '本机行政区数据缺失，请在原项目中打开行程程序。'] if v)
        return dict(revision=self.revision,regions=self.regions,types=list(TYPES),counts=counts,landmarks=self.atlas.count,
                    suggestions=suggestions,groupCounts=self.group_counts,trips=saved,history=history,revisits=repeats,notice=note)

    def _photo(self,p):
        result={k:v for k,v in p.items() if k not in ('hash','hint','device')}
        return dict(result,captureDay=capture_day(p['taken']),thumb=self.store.cache(p['hash']))

    def _photos(self,p):
        tid=p.get('trip') or ''
        if tid and tid not in self.saved and tid not in self.auto:
            raise Problem('该分组已更新，请返回列表刷新。')
        view=p.get('view') or 'all'
        q=clean(p.get('q'),160).casefold()
        page=max(1,int(p.get('page',1)))
        size=max(1,min(60,int(p.get('size',36))))
        checks={'all':lambda x:True,'picks':lambda x:x['selected'],'unknown':lambda x:not x['province'],
                'inferred':lambda x:'推断' in x['source'],'gps':lambda x:x['gps'],
                'manual':lambda x:x['source']==MANUAL,'unassigned':lambda x:not x['trip'] and x['selected']}
        checks['loose']=lambda x:x['id'] in self.loose
        rows=self.by_trip[tid] if tid else reversed(list(self.index.values()))
        result=[v for v in rows if checks[view](v) and (not q or any(q in v[k].casefold()
                for k in (*NAMES,'taken','tripName','label','hint')))]
        return dict(total=len(result),items=[self._photo(v) for v in result[(page-1)*size:page*size]])

    def _ids(self,p):
        ids=valid_ids(p.get('ids'))
        if any(pid not in self.index for pid in ids):
            raise Problem('所选照片已变动，请先同步。')
        return ids

    def _unassigned(self,p):
        ids=self._ids(p)
        if any(self.index[i]['trip'] or not self.index[i]['selected'] for i in ids):
            raise Problem('只可选择尚未归档的精选，请刷新后再试。')
        return ids

    def _describe(self,p):
        if self.notice:
            raise Problem('暂时无法核对精选状态，请在照片库恢复后刷新。')
        photos=[self.index[i] for i in self._unassigned(p)]
        group=describe(photos,self.home,self.confirmed)
        group['count']=len(photos)
        return dict(group=annotate_group(group,photos))

    def _place(self,p):
        ids=self._ids(p)
        point=None
        if not p.get('reset'):
            location=self._location(p)
            lon,lat=coordinate(p.get('lon'),p.get('lat'),True)
            if lon is not None:
                area=places.resolve(lon,lat) or {}
                if any(area.get(k) and location[k] and area[k]!=location[k] for k in ('province','city')):
                    raise Problem('坐标和所选地区存在冲突，请核对经纬度或留空。')
            point=dict(location,source=MANUAL,confidence='高',reason='本人已确认地点。未自动计入旅行。',lon=lon,lat=lat)
        old=[(pid,self.db.execute('SELECT manual FROM images WHERE id=?',(pid,)).fetchone()[0]) for pid in ids]
        self.db.executemany('UPDATE images SET manual=? WHERE id=?',[(pack(point) if point else None,pid) for pid in ids])
        self.store.change('地点确认' if point else '恢复自动定位',dict(before=old,after=point))
        return dict(changed=len(ids))

    def _existing(self,tid):
        if tid not in self.saved:
            raise Problem('请先保存行程，或刷新行程列表。')
        return self.saved[tid]

    def _write(self,tid,d):
        now=stamp()
        self.db.execute("""INSERT INTO trips(id,fields,created,modified) VALUES(?,?,?,?)
            ON CONFLICT(id) DO UPDATE SET fields=excluded.fields,modified=excluded.modified""",
            (tid,pack(d),now,now))

    def _save(self,p):
        tid=p.get('id') or ''
        suggested=tid in self.auto
        if (suggested or (not tid and 'ids' in p)) and self.notice:
            raise Problem('暂时无法核对精选状态，请在照片库恢复后刷新。')
        if isinstance(tid,str) and tid.startswith('auto-') and not suggested:
            raise Problem('候选行程已有变化，请刷新后重新核对。')
        if tid and not suggested:
            self._existing(tid)
        fields=default_trip()
        base=self.auto.get(tid) or self.saved.get(tid) or {}
        data={**base,**p}
        fields.update(self._location(data))
        name=clean(data.get('name'),160)
        if not name or (suggested and 'name' not in p and title_place(fields)!=title_place(base)):
            name=fields['spot'] or fields['area'] or title_place(fields)
        kind=data.get('kind')
        if kind not in TYPES:
            raise Problem('请选择本次到访类型。')
        # Keep explicit legacy dates. Never promote suggested dates to confirmed departure or return
        # dates.
        prior=self.saved.get(tid,{})
        start=iso(p.get('start',prior.get('start')))
        end=iso(p.get('end',prior.get('end')))
        if end and (not start or end<start):
            raise Problem('请先填开始日期，结束日期不能早于开始日期。')
        counted=base.get('counted') if kind==base.get('kind') else kind==TYPES[0]
        fields.update(name=name,kind=kind,start=start,end=end,counted=kind not in TYPES[-2:] and
                      p.get('counted',counted) is True,important=data.get('important') is True,
                      note=clean(data.get('note'),8000),reflection=clean(data.get('reflection'),8000))
        owner=tid or None
        members=self.by_trip.get(owner,[])
        ids=[item['id'] for item in members]
        if not tid and 'ids' in p:
            ids=self._unassigned(p)
        if 'manualWhen' in prior:
            fields['manualWhen']=prior['manualWhen']
        if 'manualWhen' in p:
            value=clean(p['manualWhen'],7)
            if value and not valid_when(value):
                raise Problem('请填写四位年份或年月，例如 2016、2016-08。')
            if value and any(capture_day(self.index[i]['taken']) for i in ids):
                raise Problem('已有拍摄日期，时间会自动整理，请刷新后重试。')
            if value or 'manualWhen' in prior:
                fields['manualWhen']=value
        cover=data.get('cover')
        if 'cover' not in p and cover not in ids:
            cover=None
        if cover not in (None,'',0):
            if int(cover) not in ids:
                raise Problem('请从本次行程中选择封面照片。')
            fields['cover']=int(cover)
        # Keep the selected cover when saving unrelated edits while it is in the trash.
        if 'cover' not in p and prior.get('cover') in self.full and prior['cover'] not in self.index:
            fields['cover']=prior['cover']
        if suggested and not ids:
            raise Problem('待审核照片已经变动，请刷新。')
        creating=not tid or suggested
        if creating:
            tid='trip-'+uuid.uuid4().hex
        hid=p.get('historyId')
        if hid:
            record=self.db.execute('SELECT trip FROM history WHERE id=?',(int(hid),)).fetchone()
            if not record or record['trip'] not in (None,tid):
                raise Problem('此线索已补录，请在我的行程中查看。')
        self._write(tid,fields)
        if hid:
            self.db.execute('UPDATE history SET trip=? WHERE id=?',(tid,int(hid)))
        if creating and ids:
            self.db.executemany('INSERT INTO members(pid,trip) VALUES(?,?)',[(i,tid) for i in ids])
        self.store.change('保存行程',dict(id=tid,before=self.saved.get(tid),after=fields,ids=ids))
        return dict(id=tid)

    def _assign(self,p):
        tid=p.get('id') or ''
        if tid:
            self._existing(tid)
        ids=self._ids(p)
        before=[(pid,self.index[pid]['trip']) for pid in ids]
        if tid:
            self.db.executemany("""INSERT INTO members(pid,trip) VALUES(?,?)
                ON CONFLICT(pid) DO UPDATE SET trip=excluded.trip""",[(pid,tid) for pid in ids])
        else:
            self.db.executemany('DELETE FROM members WHERE pid=?',[(pid,) for pid in ids])
        for previous in {old for pid,old in before if old and old!=tid}:
            fields=self.saved[previous]
            if fields['cover'] in ids:
                self._write(previous,dict(fields,cover=None))
        self.store.change('调整行程照片',dict(before=before,target=tid))
        return dict(id=tid,changed=len(ids))

    def _merge(self,p):
        target,other=p.get('target'),p.get('other')
        a,b=self._existing(target),self._existing(other)
        if target==other:
            raise Problem('请选择两个不同的行程。')
        result=dict(a)
        dates=[d for d in (a['start'],b['start']) if d]
        ends=[d for d in (a['end'],b['end']) if d]
        result.update(start=min(dates,default=''),end=max(ends+dates) if ends else '',
                      cover=a['cover'] or b['cover'],important=a['important'] or b['important'])
        if not a.get('manualWhen') and not a['start'] and b.get('manualWhen'):
            result['manualWhen']=b['manualWhen']
        # Retain the second trip's destination and notes, then archive the original separately. Use
        # the target trip's main destination and counting preference.
        origin=' · '.join(x for x in (b['name'],*dict.fromkeys(b[k] for k in NAMES)) if x)
        result['note']='\n\n'.join(x for x in (a['note'],'合并自 '+origin,b['note']) if x)
        result['reflection']='\n\n'.join(x for x in (a['reflection'],b['reflection']) if x)
        if max(len(result['note']),len(result['reflection']))>8000:
            raise Problem('合并后的文字超过长度限制，请先精简备注。')
        self._write(target,result)
        self.db.execute('UPDATE members SET trip=? WHERE trip=?',(target,other))
        self.db.execute('UPDATE history SET trip=? WHERE trip=?',(target,other))
        self.db.execute('UPDATE trips SET archived_into=?,modified=? WHERE id=?',(target,stamp(),other))
        self.store.change('合并行程',dict(target=target,other=other,before=a,ids=[p['id'] for p in self.by_trip[other]]))
        return dict(id=target)

    def _split(self,p):
        tid=p.get('id')
        old=self._existing(tid)
        ids=set(self._ids(p))
        group=self.by_trip[tid]
        chosen=[v for v in group if v['id'] in ids]
        left=[v for v in group if v['id'] not in ids]
        if len(chosen)!=len(ids) or not left:
            raise Problem('请选择行程内部分照片，两边都需要保留照片。')
        second=dict(old,name=old['name'][:152]+' · 拆分',counted=False,note='',reflection='',
                    cover=old['cover'] if old['cover'] in ids else None,start='',end='')
        second.pop('manualWhen',None)
        place=dominant(chosen)
        if place['province']:
            second.update(place)
        first=dict(old,cover=None if old['cover'] in ids else old['cover'])
        # Manual dates stay on the original record. Compute the split group's dates independently.
        other='trip-'+uuid.uuid4().hex
        self._write(tid,first)
        self._write(other,second)
        self.db.executemany('UPDATE members SET trip=? WHERE pid=?',[(other,n) for n in ids])
        self.store.change('拆分行程',dict(id=tid,before=old,new=other,ids=sorted(ids)))
        return dict(id=other)

    def call(self,action,payload=None):
        p=payload if payload is not None else {}
        try:
            if not isinstance(p,dict) or not isinstance(action,str):
                raise Problem('参数格式无效。')
            with self.lock:
                if self.closed:
                    raise Problem('窗口已关闭。')
                if action=='backup':
                    return dict(ok=True,path=self.store.backup())
                try:
                    removed=frozenset(trash.read(self.store.media))
                except (ValueError,OSError,RecursionError) as exc:
                    raise Problem('回收站记录暂时无法读取，请检查照片库后刷新。') from exc
                if not self.revision or self.dirty or action in ('sync','overview','describe','save','merge','split','assign','place'):
                    self._refresh(action=='sync',removed)
                if removed!=self.removed:
                    self._visible(removed)
                if action in ('sync','overview'):
                    result=self._overview(bool(p.get('compact')))
                elif action=='describe':
                    result=self._describe(p)
                elif action=='covers':
                    ids=p.get('ids') or []
                    if not isinstance(ids,list) or len(ids)>24 or any(type(i) is not int for i in ids):
                        raise Problem('每次最多读取 24 张封面。')
                    result=dict(images={str(i):self.store.cache(self.index[i]['hash']) for i in ids if i in self.index})
                elif action=='photos':
                    result=self._photos(p)
                elif action=='photo':
                    row=self.index[int(p['id'])]
                    result=dict(photo=self._photo(row),preview=self.store.cache(row['hash'],large=True))
                elif action in ('save','merge','split','assign','place'):
                    if action in ('merge','split'):
                        self.store.backup()
                    operation={'place':self._place,'save':self._save,'assign':self._assign,
                               'merge':self._merge,'split':self._split}[action]
                    with self.db:
                        result=operation(p)
                    self.dirty=True
                else:
                    raise Problem('不支持该操作。')
                return dict(ok=True,**result)
        except Problem as exc:
            return dict(ok=False,error=str(exc))
        except (KeyError,TypeError,ValueError,IndexError,OverflowError):
            return dict(ok=False,error='所选项目或输入无效，请刷新后再试。')
        except Exception as exc:
            return dict(ok=False,error='未能完成操作，请检查本机数据与磁盘。'+type(exc).__name__)
````

</details>

<details>
<summary><code>m2/candidates.py</code></summary>

````python
"""Share pending groups between the trip view and map. Read in-memory records without creating
visits.
"""
import hashlib
import json

from .grouping import summarize
from .visit_time import annotate_group


def file_dates(db):
    """Select only picks without a capture date. A local cloud download path may omit the
    original filename.
    """
    from m1.place_review import _when
    columns={r[1] for r in db.execute('PRAGMA table_info(locations)')}
    if not {'pid','path'}<=columns:
        return {}
    field="coalesce(nullif(l.name,''),l.path)" if 'name' in columns else 'l.path'
    names={}
    for digest,name in db.execute(f"""SELECT p.hash,{field} FROM library p JOIN locations l ON l.pid=p.id
            WHERE p.selected=1 AND p.taken='' AND p.kind IN ('风景照','单人照')"""):
        if name:
            names.setdefault(digest,[]).append(name)
    result={}
    for digest,items in names.items():
        clock,from_name=_when(dict(taken='',names=items))
        if clock and from_name:
            result[digest]=clock[2]
    return result


def proposals(rows, home, confirmed):
    result = summarize(rows, home_provinces=home, confirmed=confirmed)
    photos = {p['id']: p for p in rows}
    for group in result['groups']:
        annotate_group(group, (photos[pid] for pid in group['ids']))
        # Pass only stable group IDs across windows. The UI cannot set paths, choose arbitrary photos
        # or assume a visit.
        ids = json.dumps(group['ids'], separators=(',', ':')).encode()
        group['id'] = 'auto-' + hashlib.sha256(ids).hexdigest()[:24]
    return result


def for_map(links, home, confirmed, display, dates):
    """Group by the trip database's original time and location evidence. Return temporary map IDs
    without raw locations or filenames.
    """
    records = []
    screen = {}
    for digest, row in links.items():
        if (digest not in display or row['trip'] or not row['visible'] or not row['selected']):
            continue
        raw = json.loads(row['raw'])
        loc = json.loads(row['manual']) if row['manual'] else raw.get('choice') or {}
        pid = row['id']
        screen[pid] = display[digest]
        records.append(dict(id=pid, taken=row['taken'], score=row['score'], label=row['kind'],
                            fileDay=dates.get(digest,''), selected=True, source=loc.get('source',''),
                            province=loc.get('province',''), city=loc.get('city',''),
                            area=loc.get('area',''), spot=loc.get('spot',''),
                            lon=loc.get('lon') if row['manual'] else raw.get('lon'),
                            lat=loc.get('lat') if row['manual'] else raw.get('lat')))
    summary = proposals(records, home, confirmed)
    groups = []
    for g in summary['groups']:
        out = {k:g[k] for k in ('id','name','province','city','via','flags','priority','category',
                                 'revisit','start','end','dateUncertain','visitLabel','visitSource',
                                 'visitMonths','visitYears','visitFirst','visitLast')}
        out.update(ids=[screen[i] for i in g['ids']], cover=screen[g['cover']],
                   timeline=[dict(day=t['day'], places=t['places'], ids=[screen[i] for i in t['ids']])
                             for t in g['timeline']])
        groups.append(out)
    return groups
````

</details>

<details>
<summary><code>m2/grouping.py</code></summary>

````python
"""M2 local trip suggestions. Read the supplied values without filling in source metadata."""
from __future__ import annotations

from bisect import bisect_left, bisect_right
from collections import defaultdict
from datetime import date, datetime, timezone
from math import asin, cos, radians, sin, sqrt
import re


GPS = 'GPS原始定位'
USER = '用户手动确认'
TIME = '根据相邻照片推断'
FILE = '根据文件名称推断'
_MUNICIPAL = {'北京', '天津', '上海', '重庆', '香港', '澳门'}
_SUFFIX = re.compile(r'(壮族自治区|回族自治区|维吾尔自治区|自治区|特别行政区|省|市)$')
_TRANSIT = re.compile(r'机场|航站楼|高铁站|火车站|客运站|收费站|高速公路|服务区|中转')


def _s(p, key):
    return str(p.get(key) or '').strip()


def _short(name):
    return _SUFFIX.sub('', name)


def _clock(p):
    """Separate timestamps with and without UTC offsets. Preserve the calendar date at the
    capture location.

    按是否有 UTC 偏移分轴，保留原始拍摄地的日历日期。
    """
    value = _s(p, 'taken')
    if not re.match(r'^\d{4}-\d\d-\d\d(?:[T ]\d\d:\d\d|$)', value):
        return None
    try:
        dt = datetime.fromisoformat(value)
        if len(value) == 10:
            return 'date', dt, value
        if dt.tzinfo is not None:
            return 'offset', dt.astimezone(timezone.utc).replace(tzinfo=None), value[:10]
        return 'local', dt, value[:10]
    except (ValueError, OverflowError):
        return None


def _point(p):
    try:
        x, y = float(p['lon']), float(p['lat'])
        if -180 <= x <= 180 and -90 <= y <= 90 and (x or y):
            return radians(x), radians(y)
    except (KeyError, ValueError, TypeError, OverflowError):
        pass
    return None


def _distance(a, b):
    pa, pb = _point(a), _point(b)
    if not pa or not pb:
        return None
    x, y = pa
    u, v = pb
    z = sin((v-y)/2)**2 + cos(y)*cos(v)*sin((u-x)/2)**2
    return 12742 * asin(sqrt(min(1., max(0., z))))


def _where(p):
    return _s(p, 'province'), _s(p, 'city')


def _anchor(p):
    province, city = _where(p)
    return bool(province and (city or _short(province) in _MUNICIPAL) and
                (p.get('source') == USER or (p.get('source') == GPS and _point(p))))


def _suggest(province, city, source, confidence, reason, area='', spot=''):
    return dict(province=province, city=city, area=area, spot=spot, source=source,
                confidence=confidence, reason=reason)


def _gazetteer(regions):
    """Match only names in the supplied directory. Leave ambiguous names and regional conflicts
    unresolved.
    """
    table = defaultdict(set)
    for province, cities in regions.items():
        for name in (province, _short(province)):
            if len(name) >= 2:
                table[name].add((province, ''))
        for city in cities or ():
            if not city or _short(province) == _short(city):
                continue
            for name in (city, city.removesuffix('市')):
                if len(name) >= 2:
                    table[name].add((province, city))
    if not table:
        return lambda hint: (None, False)
    pattern = re.compile('|'.join(re.escape(n) for n in sorted(table, key=lambda x: (-len(x), x))))

    def find(hint):
        provs, cities = set(), set()
        for match in pattern.finditer(hint):
            name = match.group()
            # Avoid treating Nanjing Road or Peking University as city names.
            tail = hint[match.end():]
            if (name == _short(name) and re.match('[一-龥]', tail)
                    and not re.match('之旅|旅行|旅游|风景|照片|游记|游玩|相册|行程|出游|打卡', tail)):
                continue
            places = table[name]
            if len(places) != 1:
                return None, True
            province, city = next(iter(places))
            provs.add(province)
            if city:
                cities.add(city)
        if len(provs) > 1 or len(cities) > 1:
            return None, True
        if not provs:
            return None, False
        return _suggest(next(iter(provs)), next(iter(cities), ''), FILE, '低',
                        '文件或目录中有唯一匹配的行政区名称，请核对。'), False
    return find


def _window_anchors(timed):
    """Keep a gap when sources disagree at the same instant. Do not propagate location across it.

    同一时刻的多条依据若冲突，保留空位作边界，禁止越过该处传递。
    """
    axes = {}
    for axis, by_time in timed.items():
        stamps = sorted(by_time)
        values = []
        for t in stamps:
            values_at_t = by_time[t]
            first = min(values_at_t, key=lambda p:p['id'])
            if any(_where(p) != _where(first) or (_distance(p, first) or 0) > 15
                   for p in values_at_t):
                values.append(None)
            elif len(values_at_t) == 1:
                values.append(first)
            else:
                # For captures in the same second, keep only the agreed region and avoid suggesting a
                # specific landmark.
                devices = {_s(p, 'device') for p in values_at_t}
                values.append(dict(first, area='', spot='', device=devices.pop() if len(devices) == 1 else ''))
        axes[axis] = stamps, values
    return axes


def _nearby(p, clock, axes):
    if not clock or clock[0] not in axes:
        return None, False
    axis, t, _ = clock
    stamps, values = axes[axis]
    left, right = bisect_left(stamps,t), bisect_right(stamps,t)
    indices = [left] if left < right else [left-1, right]
    near = []
    device = _s(p, 'device')
    for i in indices:
        if not 0 <= i < len(stamps):
            continue
        gap = abs((t-stamps[i]).total_seconds())
        if gap > 5400:
            continue
        q = values[i]
        if q is None:
            return None, True
        other = _s(q,'device')
        if device and other and device != other:
            continue
        near.append((q,gap))
    if len(near) == 2:
        a, b = near[0][0], near[1][0]
        dist = _distance(a,b)
        if _where(a) != _where(b) or (dist is not None and dist > 15):
            return None, True
        if _s(a,'device') and _s(b,'device') and _s(a,'device') != _s(b,'device'):
            return None, False
        area = spot = ''
        if dist is not None and dist <= 3 and max(x[1] for x in near) <= 1800:
            if _s(a,'area') == _s(b,'area'):
                area = _s(a,'area')
                if dist <= .6 and _s(a,'spot') == _s(b,'spot'):
                    spot = _s(a,'spot')
        return _suggest(*_where(a), TIME, '中', '前后照片的行政区一致，建议核对同一时段。', area, spot), False
    if len(near) == 1:
        q, gap = near[0]
        if gap <= 600 and (gap == 0 or (device and device == _s(q,'device'))):
            return _suggest(*_where(q), TIME, '低', '仅一侧或同一时刻有定位依据，地点待核对。'), False
    return None, False


def infer(photos, regions):
    """Suggest locations for photos without valid GPS or manual confirmation. Keep input and
    output independent.
    """
    rows = list(photos)
    timed = defaultdict(lambda: defaultdict(list))
    for p in rows:
        clock = _clock(p)
        if clock and clock[0] != 'date' and _anchor(p):
            timed[clock[0]][clock[1]].append(p)
    axes = _window_anchors(timed)
    lookup = _gazetteer(regions)
    result = {}
    for p in sorted(rows, key=lambda p:p['id']):
        if _point(p) or p.get('source') in (GPS, USER):
            continue
        named, conflict = lookup(_s(p, 'hint'))
        timed_guess, disputed = _nearby(p, _clock(p), axes)
        if conflict or disputed:
            continue
        if named and timed_guess and (named['province'] != timed_guess['province'] or
           (named['city'] and named['city'] != timed_guess['city'])):
            continue
        guess = timed_guess or named
        if guess:
            result[p['id']] = guess
    return result


def _transit(p):
    return bool(_TRANSIT.search(_s(p,'area') + ' ' + _s(p,'spot')))


def _gap(before, current):
    """Return the reason for the split and whether to flag unusually fast travel."""
    axis, t, day, a, home = before
    axis2, t2, day2, b, home2 = current
    if axis != axis2:
        return '时间精度或时区信息不同', False
    if day[:4] != day2[:4]:
        return '跨年记录分开核对', False
    if home != home2:
        return '常住区域变化', False
    if _transit(a) != _transit(b):
        return '交通节点单独核对', False
    same = _where(a) == _where(b)
    if axis == 'date' and (day != day2 or not same):
        return '只有日期，按天和城市分组', False
    hours = (t2-t).total_seconds()/3600
    if (home and day != day2) or hours > 36:
        return '拍摄日期或间隔变化', False
    distance = _distance(a,b)
    if distance is not None and distance > 60 and distance / max(hours, .05) > 240:
        return '地点变化过快，请排查中转或时间误差', True
    if not same:
        if distance is not None and distance > 600:
            return '拍摄位置相距较远', False
        if hours > 16 or distance is None or home:
            return '城市变化，连续性不足', False
    return '', False


def _divide(rows, strict=False):
    rows.sort(key=lambda r:(r[0],r[1],r[3]['id']))
    groups = []
    for row in rows:
        boundary, fast = _gap(groups[-1][0][-1],row) if groups else ('首组有时间地点依据的照片',False)
        if strict and groups and _improbable(groups[-1][0][-1], row):
            boundary, fast = '时间与地点需要复核', True
        if boundary:
            if fast:
                groups[-1][2] = True
            groups.append([[row],boundary,fast])
        else:
            groups[-1][0].append(row)
    return groups


def _homes(home_provinces):
    if isinstance(home_provinces,str):
        home_provinces = (home_provinces,)
    return {_short(n) for n in (home_provinces or ()) if n}


def segment(photos, home_provinces=()):
    """Group photos with verifiable times and places without confirming trips, plotting routes or
    counting visits.
    """
    home = _homes(home_provinces)
    rows = []
    for p in photos:
        clock = _clock(p)
        if not clock or not _anchor(p):
            continue
        rows.append((*clock, p, _short(_s(p,'province')) in home))

    result = []
    for group, first_reason, fast in _divide(rows):
        start, end = min(r[2] for r in group), max(r[2] for r in group)
        entries = [r[3] for r in group]
        local = group[0][4]
        names = list(dict.fromkeys(_s(p,'city') or _s(p,'province') for p in entries))
        visible = '、'.join(names[:2]) + ('等' if len(names)>2 else '')
        tags = []
        if local:
            tags.append('常住区域，可能是日常生活或工作')
        if fast:
            tags.append('地点变化过快，核对中转或时间误差')
        if any(_transit(p) for p in entries):
            tags.append('交通节点，可能只是经过或换乘')
        if group[0][0] == 'date':
            tags.append('仅有日期，日内顺序未知')
        elif (group[-1][1]-group[0][1]).total_seconds() < 1800:
            tags.append('停留依据少，需排查路过')
        if not fast:
            tags.append(first_reason)
        tags.append('仅为候选，未计入旅行')
        def rank(p):
            return -int(p.get('score') or 0), p['id']
        cover = min(entries, key=rank)['id']
        result.append(dict(ids=[p['id'] for p in entries], start=start, end=end, cover=cover,
                           name=f'{start} · {visible}' + (' · 常住地待核' if local else ' · 待核对'),
                           reason='。'.join(tags)+'。', local=local))
    return sorted(result, key=lambda g:g['start'])


_CATEGORIES = ('travel', 'short', 'transit', 'local', 'suspect', 'fragment')


def _day(value):
    try:
        return value if date.fromisoformat(value).isoformat() == value else ''
    except (TypeError, ValueError):
        return ''


def _place(p):
    """Count only reliable provinces and cities as destinations. Filename hints and inferred
    locations cannot establish a visit.

    统计目的地只用可靠的省市。文件名地名、推测位置均不能证明旅行。
    """
    province, city = _where(p)
    if not province or p.get('suggested'):
        return '', ''
    if p.get('source') == GPS:
        if (not _anchor(p) or isinstance(p.get('lon'),bool) or isinstance(p.get('lat'),bool)
                or not (73 < float(p['lon']) < 136 and 3 < float(p['lat']) < 54)):
            return '', ''
    elif p.get('source') != USER:
        return '', ''
    return province, '' if province == city else city


def _city(place):
    province, city = place
    return city or (province if _short(province) in _MUNICIPAL else '')


def _entries(photos, home, automatic):
    seen = set()
    for p in photos:
        if automatic and (p.get('trip') or not p.get('selected',True) or not p.get('visible',True)):
            continue
        pid = p.get('id')
        if type(pid) is not int or pid <= 0 or pid in seen:
            raise ValueError('照片编号无效或重复，请刷新后重新选择')
        seen.add(pid)
        clock = _clock(p)
        if not clock:
            day = _day(_s(p,'fileDay')) if not _s(p,'taken') else ''
            clock = ('file' if day else 'unknown', None, day)
        yield (*clock, p, _short(_place(p)[0]) in home)


def _improbable(a, b):
    if a[0] != b[0] or a[0] not in ('local','offset'):
        return False
    hours = abs((a[1]-b[1]).total_seconds())/3600
    distance = _distance(a[3],b[3])
    if hours == 0 and (_place(a[3]) != _place(b[3]) or (distance or 0) > 15):
        return True
    return distance is not None and distance > 60 and distance / max(hours,.05) > 240


def _earlier(confirmed):
    """Mark a return only if an earlier visit to the main destination is supported. Exclude
    same-day splits, plans and pending groups.
    """
    result = {}
    for trip in confirmed:
        place = _where(trip)
        if place[0] == place[1]:
            place = place[0], ''
        if (trip.get('counted') is not True or trip.get('archived_into') or not _city(place)
                or trip.get('kind') in ('计划前往','尚未到访')):
            continue
        if 'visitLast' in trip:
            # A partial date can support a return only after its year or month ends. Compare exact
            # capture days within the same month when available.
            # 只补到年或月的记录，在该年或月过去后才足以提示重游。同月有实拍日则按日比较。
            latest = _day(_s(trip, 'lastPhotoDay')) or _s(trip, 'visitLast')
            if latest:
                bound = latest.ljust(10, '~')
                result[place] = min(bound, result.get(place, bound))
            continue
        start = _day(_s(trip,'start'))
        end = _day(_s(trip,'end') or start)
        if start and end and start <= end:
            result[place] = min(end,result.get(place,end))
    return result


def _destination(rows):
    # Compare distinct dated GPS captures and time periods first. A burst does not indicate a longer
    # stay.
    support = defaultdict(list)
    for row in rows:
        place = _place(row[3])
        if place[0]:
            support[place].append(row)
    def weight(place):
        entries = support[place]
        dates = {r[2] for r in entries if r[2]}
        periods = {(r[0],r[2],r[1].hour,r[1].minute//30) for r in entries
                   if r[0] in ('local','offset')}
        return (any(not _transit(r[3]) for r in entries), bool(_city(place)),
                len(dates),len(periods),len(entries))
    return max(support, key=weight, default=('', ''))


def _describe(rows, earlier, suspect=False, separated=False):
    if not rows:
        raise ValueError('请选择至少一张照片')
    # Manual groups can span dates and precisions. Only dates supplied by the photos belong on the
    # timeline.
    rows = sorted(rows,key=lambda r:(not r[2],r[2],r[0],r[1],r[3]['id']))
    main = _destination(rows)
    name = _city(main) or main[0] or '地点待核'
    days, via = {}, []
    for axis, _, day, p, _ in rows:
        block = days.setdefault(day,dict(day=day,places=[],ids=[]))
        block['ids'].append(p['id'])
        place = _place(p)
        label = _city(place) or place[0]
        if label and (not block['places'] or block['places'][-1] != label):
            block['places'].append(label)
        if _city(place) and place != main and label not in via:
            via.append(label)
    dates = [d for d in days if d]
    start, end = (dates[0], dates[-1]) if dates else ('','')
    axes = {r[0] for r in rows}
    uncertain = bool(axes & {'date','file','unknown'})
    local = any(r[4] for r in rows)
    transit = any(_transit(r[3]) for r in rows)
    short = (len(rows) > 1 and not uncertain and len(axes) == 1
             and (max(r[1] for r in rows)-min(r[1] for r in rows)).total_seconds() < 1800)
    revisit = bool(not uncertain and main in earlier and earlier[main] < start)
    flags = []
    if 'file' in axes:
        flags.append('文件名日期待核')
    if 'unknown' in axes:
        flags.append('存在无拍摄日期的照片')
    if 'date' in axes:
        flags.append('仅有日期，日内顺序未知')
    if len(axes)>1:
        flags.append('时间精度或时区不同，请核对先后顺序')
    if any(not _place(r[3])[0] for r in rows):
        flags.append('部分照片缺少可靠地点')
    if main[0] and not _city(main):
        flags.append('只确认到省级区域，城市待核')
    if suspect:
        flags.append('地点变化过快或同刻异地，请检查定位和时间')
    if separated:
        flags.append('所选照片跨越不同的时间或地点分组，请核对是否同一趟行程')
    if transit:
        flags.append('包含交通节点，可能只是中转')
    if local:
        flags.append('常住区域，需区分省内旅行、日常和工作')
    if len(rows)==1:
        flags.append('仅一张照片，无法判断停留时间')
    elif short:
        flags.append('拍摄跨度不足 30 分钟，请核对是否短停')
    if revisit:
        flags.append('曾有较早的已计入行程，可能重游')
    if suspect:
        category, priority = 'suspect', 3
    elif transit:
        category, priority = 'transit', 3
    elif uncertain or separated or not _city(main):
        category, priority = 'fragment', 3
    elif local:
        category, priority = 'local', 3 if short or len(rows)==1 else 1
    elif len(rows)==1 or short:
        category, priority = 'fragment' if len(rows)==1 else 'short', 2
    else:
        category, priority = 'travel', 0 if len(dates)>1 or len(rows)>=3 else 1
    if via:
        name += '、'+via[0]+('等地' if len(via)>1 else '')
    if category == 'travel':
        flags.append('多张照片提供连续线索，旅行目的待确认')
    cover = max((r[3] for r in rows),key=lambda p:(bool(p.get('selected',True)),p.get('score') or 0,-p['id']))
    return dict(ids=[r[3]['id'] for r in rows], start=start, end=end, cover=cover['id'],
                province=main[0],city=main[1],name=name,local=local,via=via,timeline=list(days.values()),
                category=category,priority=priority,revisit=revisit,shortStay=short,transit=transit,
                dateUncertain=uncertain,flags=flags,counted=False,
                reason='。'.join([*flags,'仅为候选，未计入旅行。']))


def describe(photos, home_provinces=(), confirmed=()):
    """Suggest a group for the user's selected photos. Preserve IDs, assignments and counting
    preferences.
    """
    rows = list(_entries(photos,_homes(home_provinces),False))
    timed = sorted((r for r in rows if r[0] in ('local','offset') and _place(r[3])[0]),
                   key=lambda r:(r[0],r[1],r[3]['id']))
    suspect = any(_improbable(a,b) for a,b in zip(timed,timed[1:]))
    separated = any(_gap(a,b)[0] for a,b in zip(timed,timed[1:]))
    return _describe(rows,_earlier(confirmed),suspect,separated)


def summarize(photos, home_provinces=(), confirmed=()):
    """Suggest groups only for unassigned picks. List photos without a date or trusted location
    separately and never count them as visits.

    fileDay accepts dates validated by the caller. Group them separately from capture times
    and manual province records.

    Among saved trips in confirmed, only earlier, counted, unarchived trips can suggest a
    repeat visit.
    """
    timed, separate, loose = [], defaultdict(list), []
    earlier = _earlier(confirmed)
    for row in _entries(photos,_homes(home_provinces),True):
        axis, _, day, p, _ = row
        place = _place(p)
        if not day or not place[0]:
            loose.append(p['id'])
        elif axis in ('date','file') or not _city(place):
            separate[axis,day,place,_transit(p)].append(row)
        else:
            timed.append(row)
    groups = [_describe(group,earlier,fast) for group,_,fast in _divide(timed,strict=True)]
    groups.extend(_describe(group,earlier) for group in separate.values())
    groups.sort(key=lambda g:(g['priority'],-date.fromisoformat(g['start']).toordinal(),g['ids'][0]))
    counts = {key:sum(g['category']==key for g in groups) for key in _CATEGORIES}
    counts.update(groups=len(groups),photos=sum(len(g['ids']) for g in groups),loose=len(loose),
                  revisit=sum(g['revisit'] for g in groups))
    return dict(groups=groups,loose=sorted(loose),counts=counts)
````

</details>

<details>
<summary><code>m2/handoff.py</code></summary>

````python
"""Short-lived, single-use map requests can open a suggestion but cannot save or confirm it."""
from pathlib import Path
import os
import re
import tempfile
import time
from m1.reader import verify_chain


def _file(root):
    return Path(root)/'.private'/'m3'/'open-journey.txt'


def send(root, candidate):
    if not isinstance(candidate,str) or not re.fullmatch(r'auto-[a-f0-9]{24}',candidate):
        raise ValueError('无效行程')
    target=_file(root)
    verify_chain(target.parent.parent)
    target.parent.mkdir(exist_ok=True)
    verify_chain(target.parent)
    with tempfile.NamedTemporaryFile(dir=target.parent,delete=False,mode='w',encoding='ascii') as f:
        tmp=Path(f.name)
        f.write(candidate)
    try:
        os.replace(tmp,target)
    finally:
        tmp.unlink(missing_ok=True)


def receive(root):
    target=_file(root)
    try:
        if not target.is_file():
            return ''
        info=verify_chain(target)
        if info.st_size!=29:
            return ''
        key=target.read_text(encoding='ascii')
        if not re.fullmatch(r'auto-[a-f0-9]{24}',key):
            return ''
        if not os.path.samestat(info, target.stat()):
            return ''
        target.unlink()
        return key if -1<=time.time()-info.st_mtime<60 else ''
    except (ValueError,OSError):
        return ''
````

</details>

<details>
<summary><code>m2/places.py</code></summary>

````python
"""Suggest regions and landmarks offline without confirming visits or trips."""
from __future__ import annotations

from itertools import chain
from math import asin, cos, radians, sin, sqrt
from typing import Iterable, NamedTuple

import geo


_PROVINCES = (
    "北京市 天津市 河北省 山西省 内蒙古自治区 辽宁省 吉林省 黑龙江省 上海市 "
    "江苏省 浙江省 安徽省 福建省 江西省 山东省 河南省 湖北省 湖南省 广东省 "
    "广西壮族自治区 海南省 重庆市 四川省 贵州省 云南省 西藏自治区 陕西省 "
    "甘肃省 青海省 宁夏回族自治区 新疆维吾尔自治区 台湾省 香港特别行政区 澳门特别行政区"
).split()
_SINGLE_LEVEL = {"北京市", "天津市", "上海市", "重庆市", "台湾省", "香港特别行政区", "澳门特别行政区"}


class Landmark(NamedTuple):
    """Use WGS84 coordinates and a radius in meters. Either the area or the landmark may be
    blank.
    """

    province: str
    city: str
    area: str
    spot: str
    lon: float
    lat: float
    radius: int


# See docs/M2_PLACES.md for public reference points and sources. Radii are conservative search
# limits.
LANDMARKS = (
    Landmark("北京市", "", "故宫博物院", "", 116.3908333, 39.9158333, 165),  # Q80290
    Landmark("北京市", "", "故宫博物院", "太和门", 116.3908333, 39.9138889, 60),  # Q3431717
    Landmark("北京市", "", "故宫博物院", "保和殿", 116.3906111, 39.9170278, 55),  # Q5642712
    Landmark("北京市", "", "颐和园", "", 116.2688889, 39.9975000, 145),  # Q4132
    Landmark("北京市", "", "颐和园", "佛香阁", 116.2738889, 39.9988889, 55),  # Q10886840
    Landmark("北京市", "", "八达岭长城", "中国长城博物馆", 116.0036194, 40.3567000, 50),  # Q19851728
    Landmark("北京市", "", "天坛公园", "", 116.4066111, 39.8821944, 150),  # Q125445
    Landmark("江苏省", "南京市", "钟山风景名胜区", "中山陵", 118.8483333, 32.0644444, 90),  # Q1338405
    Landmark("江苏省", "苏州市", "虎丘山风景名胜区", "虎丘塔", 120.5763056, 31.3379444, 50),  # Q1581102
    Landmark("浙江省", "杭州市", "杭州西湖风景名胜区", "雷峰塔", 120.1450000, 30.2338889, 65),  # Q1155765
    Landmark("河南省", "郑州市", "嵩山少林景区", "少林寺塔林", 112.9386111, 34.5052778, 75),  # Q1081096
    Landmark("广东省", "广州市", "", "广州塔", 113.3191472, 23.1092000, 80),  # Q168400
    Landmark("西藏自治区", "拉萨市", "布达拉宫", "", 91.1169444, 29.6577778, 105),  # Q25695515
    Landmark("西藏自治区", "拉萨市", "", "布达拉宫广场", 91.1170694, 29.6543306, 85),  # Q3390469
    Landmark("香港特别行政区", "", "", "天坛大佛", 113.9052778, 22.2541667, 50),  # Q528079
    Landmark("澳门特别行政区", "", "澳门历史城区", "大三巴牌坊", 113.5408600, 22.1974680, 40),  # Q1551411
    Landmark("台湾省", "", "", "台北101", 121.5647222, 25.0336111, 70),  # Q83101
)


def regions() -> dict[str, list[str]]:
    """Return editable province and city options. Provinces remain selectable without map layers."""
    out = {name: [] for name in _PROVINCES}
    try:
        index = geo._index()  # Reuse the checksum-verified geo index, which already excludes county codes.
    except (OSError, ValueError):
        return out
    for _, _, code, name in index.get(100000, ()):
        if name in out and name not in _SINGLE_LEVEL and not out[name]:
            cities = {c: n for _, _, c, n in index.get(code, ()) if n and n != name}
            out[name] = [cities[c] for c in sorted(cities)]
    return out


def _distance(lon: float, lat: float, point: Landmark) -> float:
    """Compute great-circle distance from the original coordinates."""
    u = sin(radians(point.lat - lat) / 2)
    v = sin(radians(point.lon - lon) / 2)
    h = u * u + cos(radians(lat)) * cos(radians(point.lat)) * v * v
    return 12_742_000 * asin(sqrt(min(1.0, h)))


def resolve(lon: float, lat: float, *, extra: Iterable[Landmark] = ()) -> dict:
    """Accept raw GPS longitude followed by latitude. Custom points apply only to this call and
    are never saved.
    """
    result = dict(province="", city="", area="", spot="", confidence="未知",
                  distance=None, reason="坐标无效或行政区不明确，请手动核对")
    if not _valid_point(lon, lat):
        return result
    try:
        region = geo.locate(lon, lat)
    except (OSError, ValueError):
        result["reason"] = "离线图层缺失或校验失败，请手动选择"
        return result
    if not region:
        return result

    province = region["province"]
    city = "" if province in _SINGLE_LEVEL else region["city"]
    result.update(province=province, city=city)
    if not city and province not in _SINGLE_LEVEL:
        result.update(confidence="低", reason="仅省级范围明确，地级区域待核对")
        return result

    nearby = {}
    for point in chain(LANDMARKS, extra):
        if (point.province != province or point.city != city
                or not (point.area or point.spot)
                or not _valid_point(point.lon, point.lat)
                or not 0 < point.radius <= 200):
            continue
        metres = _distance(lon, lat, point)
        if metres <= point.radius:
            key = point.area, point.spot
            nearby[key] = min(metres, nearby.get(key, metres))

    if not nearby:
        result.update(confidence="高", reason="仅有行政区候选，未匹配参考地标")
        return result
    # Prefer a specific landmark to its area's center. Leave competing landmarks unresolved instead
    # of choosing the closest.
    # 同景区的具体点优先于景区中心。多个不同点竞争时不猜最近的那个。
    areas = {area for area, _ in nearby}
    if len(areas) == 1:
        area = next(iter(areas))
        spots = {s for _, s in nearby if s}
        if len(spots) <= 1:
            spot = next(iter(spots), "")
            result.update(area=area, spot=spot, distance=round(nearby[area, spot]),
                          confidence="中", reason="靠近地标参考点，实际到访待核对")
            return result
        result["area"] = area
    result.update(confidence="低", reason="多个地标范围重叠，请手动核对")
    return result


def _valid_point(lon: float, lat: float) -> bool:
    return (type(lon) in (int, float) and type(lat) in (int, float)
            and 73 < lon < 136 and 3 < lat < 54)
````

</details>

<details>
<summary><code>m2/store.py</code></summary>

````python
"""Separate SQLite trip database. Read the existing photo library without opening a write
transaction there.
"""
from __future__ import annotations
import base64
from contextlib import closing
from datetime import datetime
import json
from pathlib import Path
import re
import sqlite3


def pack(data):
    return json.dumps(data,ensure_ascii=False,sort_keys=True,separators=(',',':'),allow_nan=False)


def stamp():
    return datetime.now().isoformat(timespec='seconds')


SCHEMA="""
BEGIN IMMEDIATE;
CREATE TABLE settings(k TEXT PRIMARY KEY,v TEXT NOT NULL);
CREATE TABLE images(
 id INTEGER PRIMARY KEY,hash TEXT UNIQUE NOT NULL CHECK(length(hash)=64),
 taken TEXT NOT NULL,kind TEXT NOT NULL,score INTEGER NOT NULL,selected INTEGER NOT NULL,
 raw TEXT NOT NULL,auto TEXT NOT NULL DEFAULT '{}',manual TEXT,
 visible INTEGER NOT NULL DEFAULT 1);
CREATE INDEX chronological ON images(visible,taken,id);
CREATE TABLE trips(
 id TEXT PRIMARY KEY,fields TEXT NOT NULL,created TEXT NOT NULL,modified TEXT NOT NULL,
 archived_into TEXT REFERENCES trips(id));
CREATE TABLE members(
 pid INTEGER PRIMARY KEY REFERENCES images(id),
 trip TEXT NOT NULL REFERENCES trips(id));
CREATE INDEX trip_members ON members(trip);
CREATE TABLE history(
 id INTEGER PRIMARY KEY, data TEXT UNIQUE NOT NULL,trip TEXT REFERENCES trips(id));
CREATE TABLE changes(
 id INTEGER PRIMARY KEY, action TEXT NOT NULL, stamp TEXT NOT NULL, detail TEXT NOT NULL);
PRAGMA user_version=1;
COMMIT;
"""


class Store:
    def __init__(self,private):
        self.home=Path(private)/'m2'
        self.home.mkdir(parents=True,exist_ok=True)
        self.media=self.home.parent/'m1'
        self.db=sqlite3.connect(self.home/'journeys.sqlite3',timeout=8,check_same_thread=False)
        self.db.row_factory=sqlite3.Row
        self.db.execute('PRAGMA foreign_keys=ON')
        self.db.execute('PRAGMA journal_mode=WAL')
        self.db.execute('PRAGMA synchronous=FULL')
        self.reader=None
        self.generation=None
        version=self.db.execute('PRAGMA user_version').fetchone()[0]
        if not version and not self.db.execute("SELECT 1 FROM sqlite_master WHERE type='table'").fetchone():
            self.db.executescript(SCHEMA)
        elif version!=1:
            self.db.close()
            raise ValueError('行程库版本不兼容，请先备份并使用对应版本。')

    def close(self):
        if self.reader:
            self.reader.close()
            self.reader=None
        self.db.close()

    def change(self,action,fields):
        self.db.execute('INSERT INTO changes(action,stamp,detail) VALUES(?,?,?)',
                        (action,stamp(),pack(fields)))

    def configure(self,home_provinces,history):
        """Accept hints only from the local private migration tool. Hints cannot create trips."""
        with self.db:
            self.db.execute("INSERT OR REPLACE INTO settings VALUES('home',?)",(pack(home_provinces),))
            self.db.executemany("INSERT OR IGNORE INTO history(data) VALUES(?)",[(pack(h),) for h in history])

    def backup(self):
        folder=self.home/'backups'
        folder.mkdir(exist_ok=True)
        out=folder/('行程备份_'+datetime.now().strftime('%Y%m%d_%H%M%S_%f')+'.sqlite3')
        with closing(sqlite3.connect(out)) as dest:
            self.db.backup(dest)
            if dest.execute('PRAGMA integrity_check').fetchone()[0]!='ok' or dest.execute('PRAGMA foreign_key_check').fetchone():
                raise ValueError('行程备份验证失败')
        return str(out)

    def snapshot(self,force=False):
        source=self.media/'travel.sqlite3'
        if not source.is_file():
            raise FileNotFoundError()
        if self.reader is None:
            # Close each read independently so a failed query cannot hide later downloads behind a
            # stale transaction.
            self.reader=sqlite3.connect(source.resolve().as_uri()+'?mode=ro',uri=True,timeout=3,
                                        isolation_level=None,check_same_thread=False)
            self.reader.row_factory=sqlite3.Row
            self.reader.execute('PRAGMA query_only=ON')
        con=self.reader
        generation=con.execute('PRAGMA data_version').fetchone()[0]
        if not force and generation==self.generation:
            return None
        # Use one SELECT snapshot of travel photo metadata. Keep source paths out of the trip
        # database.
        rows=con.execute("""SELECT p.hash,p.taken,p.kind,p.score,p.selected,p.meta,
            (SELECT l.path FROM locations l WHERE l.pid=p.id ORDER BY l.id LIMIT 1) hint
            FROM library p WHERE p.kind IN ('风景照','单人照') ORDER BY p.id""").fetchall()
        return generation,rows

    def cache(self,digest,large=False):
        if not re.fullmatch('[0-9a-f]{64}',digest):
            return ''
        for folder in (('preview','thumbs') if large else ('thumbs',)):
            path=self.media/folder/(digest+'.jpg')
            try:
                if path.is_symlink() or path.stat().st_size>4*1024*1024:
                    continue
                return 'data:image/jpeg;base64,'+base64.b64encode(path.read_bytes()).decode('ascii')
            except OSError:
                continue
        return ''
````

</details>

<details>
<summary><code>m2/visit_time.py</code></summary>

````python
"""Derive visit years and months for trips and the map from original capture dates and saved
manual records.
"""
from __future__ import annotations

import re

from .grouping import _clock


def capture_day(taken):
    """Group by the local capture date. Ignore filenames, download times and inferred locations."""
    clock = _clock({'taken': taken})
    return clock[2] if clock else ''


def valid_when(value):
    return (isinstance(value, str) and bool(re.fullmatch(r'[0-9]{4}(?:-(?:0[1-9]|1[0-2]))?', value))
            and value[:4] != '0000')


def label(value):
    return value[:4] + '年' + (str(int(value[5:])) + '月' if len(value) == 7 else '')


def _label(months):
    if not months:
        return '时间未知'
    if len(months) == 1:
        return label(months[0])
    # Do not fill months with no photos between two observed dates.
    if len(months) <= 2:
        return '、'.join(label(m) for m in months)
    return f'{label(months[0])}、{label(months[-1])}等{len(months)}个月'


def visit_time(taken, saved=None):
    """Preserve date precision. Never turn a missing month into January or a missing day into the
    first.

    年、月均只保留有证据的值。缺少月份时不补 1 月，缺少日时不补 1 日。
    """
    fields = saved or {}
    dates = {day for stamp in taken if (day := capture_day(stamp))}
    months = sorted({day[:7] for day in dates})
    manual = fields.get('manualWhen', '')
    if not valid_when(manual):
        manual = ''
    source = 'photo'
    if not months:
        if manual:
            months = [manual]
            source = 'manual'
        elif 'manualWhen' not in fields:
            # Preserve original start and end fields on confirmed legacy trips. Filename dates never
            # reach this branch.
            months = sorted({day[:7] for key in ('start', 'end')
                             if (day := capture_day(fields.get(key)))})
            source = 'legacy'
    return dict(firstPhotoDay=min(dates, default=''), lastPhotoDay=max(dates, default=''),
                visitLabel=_label(months), visitSource=source if months else 'unknown',
                visitYears=sorted({m[:4] for m in months}), visitMonths=months,
                visitFirst=months[0] if months else '', visitLast=months[-1] if months else '',
                manualWhen=manual)


def annotate_group(group, photos):
    """Suggested group dates are for review only and do not establish when the user visited."""
    group.update(visit_time(p.get('taken') for p in photos))
    return group
````

</details>

<details>
<summary><code>geo/__init__.py</code></summary>

````python
"""Shanhe Shiguang M0. Suggest places from raw GPS longitude and latitude without recording
visits.
"""
from __future__ import annotations

import hashlib
import json
from functools import lru_cache
from math import cos, degrees, isfinite, pi, radians, sin, sqrt
from pathlib import Path

_DATA = Path(__file__).resolve().parent
_LAYERS = {
    "100000_full.json": "99adfeded5223848bbe37a0a12f8023e11ee12161c7800521c27db42fdeac275",
    "100000_full_city.json": "a268d74d3fba89bcc35f9febd8843a9cb77792a3690044dc8b26f21e8acf1bcd",
}
_SPECIAL = {710000, 810000, 820000}


def _display_point(lon: float, lat: float) -> tuple[float, float]:
    """Approximate WGS84 to GCJ-02 conversion for display in mainland China. See NOTICE for
    coordtransform.
    """
    x, y = lon - 105, lat - 35
    u, v = x * pi, y * pi
    wave = (sin(6 * u) + sin(2 * u)) * (40 / 3)
    dx = 300 + x + 2*y + 0.1*x*(x+y) + 0.1*sqrt(abs(x)) + wave
    dy = -100 + 2*x + 3*y + 0.1*y*(x+2*y) + 0.2*sqrt(abs(x)) + wave
    dx += (20*sin(u) + 40*sin(u/3) + 150*sin(u/12) + 300*sin(u/30)) * (2/3)
    dy += (20*sin(v) + 40*sin(v/3) + 160*sin(v/12) + 320*sin(v/30)) * (2/3)
    phi = radians(lat)
    a, e2 = 6378245., 0.006693421622965943
    factor = 1 - e2 * sin(phi)**2
    n = a / sqrt(factor)
    return lon + degrees(dx / (n * cos(phi))), lat + degrees(dy * factor / (n * (1 - e2)))


def _contains(ring, x: float, y: float) -> bool | None:
    """Use the even-odd ray crossing rule. Return None on an exact boundary.

    射线交点奇偶规则，恰好在边界时返回 None。
    """
    inside = False
    x0, y0 = ring[-1]
    for x1, y1 in ring:
        if (y0 > y) != (y1 > y):
            cross = x0 + (x1 - x0) * (y - y0) / (y1 - y0)
            if x == cross:
                return None
            if x < cross:
                inside = not inside
        elif y0 == y1 == y and min(x0, x1) <= x <= max(x0, x1):
            return None
        x0, y0 = x1, y1
    return inside


@lru_cache(maxsize=1)
def _index():
    index = {}
    for name, digest in _LAYERS.items():
        raw = (_DATA / name).read_bytes()
        if hashlib.sha256(raw).hexdigest() != digest:
            raise ValueError(f"{name} 与已验证版本不一致，请核对 geo/README.md。")
        for feature in json.loads(raw)["features"]:
            info = feature["properties"]
            code = info["adcode"]
            if name == "100000_full.json" and info.get("level") == "province":
                parent = 100000
            elif (name == "100000_full_city.json" and info.get("level") == "city"
                  and code % 100 == 0):
                # Counties and districts within municipalities are not prefecture-level cities.
                parent = info["parent"]["adcode"]
            else:
                continue
            geom = feature["geometry"]
            polygons = geom["coordinates"]
            if geom["type"] == "Polygon":
                polygons = [polygons]
            for polygon in polygons:
                xs, ys = zip(*polygon[0])
                box = min(xs), min(ys), max(xs), max(ys)
                index.setdefault(parent, []).append((box, polygon, code, info["name"]))
    return index


def _hits(parent, x, y):
    found = set()
    for (left, bottom, right, top), poly, code, name in _index().get(parent, ()):
        if left < x < right and bottom < y < top and _contains(poly[0], x, y):
            if all(_contains(hole, x, y) is False for hole in poly[1:]):
                found.add((code, name))
    return found


def locate(lon: float, lat: float) -> dict | None:
    """Return a unique province and, if available, a prefecture. Use the returned coordinates
    only for map display.
    """
    if not all(isinstance(n, (int, float)) and not isinstance(n, bool)
               and isfinite(n) for n in (lon, lat)):
        return None
    if not (73 < lon < 136 and 3 < lat < 54):
        return None
    raw = _hits(100000, lon, lat)
    if len(raw) != 1:
        return None
    code, province = next(iter(raw))
    x, y = (lon, lat) if code in _SPECIAL else _display_point(lon, lat)
    # Reject uncertain coordinate systems, ambiguous borders and overlapping polygons. Never
    # substitute the nearest provincial capital.
    # 对坐标系存疑、近边界或多面重合的输入从严处理。绝不以最近省会代替。
    if raw != _hits(100000, x, y):
        return None
    cities = _hits(code, x, y)
    city = ""
    if len(cities) == 1 and cities == _hits(code, lon, lat):
        city = next(iter(cities))[1]
    return {"province": province, "city": city, "lon": x, "lat": y, "status": "待核对"}
````

</details>

<details>
<summary><code>scripts/__init__.py</code></summary>

````python
"""Local validation tools for Shanhe Shiguang (M0)."""
````

</details>

<details>
<summary><code>scripts/photo_metadata.py</code></summary>

````python
"""Read capture metadata independently of personal sampling scripts and source directories."""
from datetime import datetime
import math

def textval(v):
    return (v.decode('ascii','ignore') if isinstance(v, bytes) else str(v or '')).strip('\0 ')

def coordinate(vals, ref, signs, limit):
    ref = textval(ref).upper()
    if ref not in signs or len(ref) != 1:
        raise ValueError()
    d,m,s = map(float, vals)
    degrees = d + m/60 + s/3600
    if not (0 <= d <= limit and 0 <= m < 60 and 0 <= s < 60 and degrees <= limit):
        raise ValueError()
    return degrees if ref == signs[0] else -degrees

def metadata(img):
    data = dict(date=None, gps=None, alt=None)
    try:
        exif = img.getexif()
        sub = exif.get_ifd(34665)
        data['device'] = bool(textval(exif.get(272)))
        data['orientation'] = int(exif.get(274,1))
        date = textval(sub.get(36867) or exif.get(36867))
        try:
            taken = datetime.strptime(date,'%Y:%m:%d %H:%M:%S')
            if 1826 <= taken.year <= datetime.now().year:
                data['date'] = taken.isoformat()
        except ValueError:
            pass
        gps = exif.get_ifd(34853)
        try:
            lat = coordinate(gps[2], gps[1], 'NS', 90)
            lon = coordinate(gps[4], gps[3], 'EW', 180)
            if (lon,lat) != (0,0):
                data['gps'] = [lon,lat]
        except (KeyError, TypeError, ValueError, ArithmeticError):
            pass
        try:
            value, ref = float(gps[6]), gps[5]
            if isinstance(ref, bytes):
                ref = ref[0]
            if ref in (0,1) and math.isfinite(value) and value >= 0:
                data['alt'] = -value if ref else value
        except (KeyError, TypeError, IndexError, ValueError, ArithmeticError):
            pass
    except Exception as e:
        data['exif_error'] = type(e).__name__
    return data
````

</details>
