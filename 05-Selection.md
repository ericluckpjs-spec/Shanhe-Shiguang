# Scenery, framing and duplicate detection · 风景筛选、构图与去重

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m1/cloud_scene.py</code></summary>

````python
"""Apply extra scene checks to older cloud photos only. Camera photos bypass this classifier."""
from collections import defaultdict,deque
import hashlib
from .field import collect

CUES={
    'valley': ('a panoramic landscape of green hills and a mountain valley covered in mist',
               'a scenic view of a village in a valley surrounded by mountains and clouds',
               'a travel landscape photograph of snow capped mountain peaks',
               'a dramatic mountain range above a river valley with a village in the distance'),
    'prairie': ('a wide panoramic landscape of grassy rolling hills on the steppe',
                'a beautiful travel view of grassland with blue sky and green pastures',
                'a panoramic photograph of a meadow with a forest on the hillside'),
    'turbines': ('a scenic view of a wind farm with wind turbines on a grassy plain',
                 'rows of windmills on distant green hills under blue skies'),
    'sand': ('a panoramic travel photograph of sand dunes in a desert',
             'a view of a vast desert landscape with rolling sand dunes'),
    'coast': ('a coastal landscape with an ancient fort on a rocky shore',
              'a travel view of the great wall of china and the sea',
              'old stone walls and towers overlooking the ocean',
              'a tourist photograph of a historic stone fortress by the water'),
    'building': ('an architectural photograph of the facade of a public building in a city',
                 'a centered view of the front of a large civic building in china',
                 'a travel photograph of a building with a symmetrical facade and entrance',
                 'a photograph of a famous tower or historic building in a public square'),
    'flower': ('a close up photograph of a single flower on a branch in a garden',
               'a detailed photograph of a blossom surrounded by green leaves',
               'a botanical photograph of an individual wild flower outdoors'),
    'activity': ('a tourist posing with an interactive optical illusion at a tourist attraction',
                 'a souvenir photograph of one visitor interacting with an exhibit in a museum',
                 'a person posing in a three dimensional trick art gallery',
                 'a visitor having fun with a wall painting inside an illusion museum'),
    'jump': ('a travel photo of one person jumping in the air in front of the city skyline',
             'a full body photo of a traveler posing with arms spread in front of a scenic view',
             'a tourist leaping with arms outstretched on a rooftop overlooking the city'),
    'walk': ('an ordinary snapshot of pedestrians on a tree lined sidewalk',
             'a casual photo of people walking past a gate and a parking barrier on a local street',
             'a snapshot of a bicycle and pedestrians on a path in a residential area',
             'a photograph of a campus walkway with people and parked bicycles'),
    'blocked': ('a casual snapshot of a snowy street with utility poles and power lines',
                'a snapshot of roadside shops and cars blocking a view of the mountains',
                'a photograph of the roofs of buildings below a snowy hillside',
                'a street snapshot through a car window with wires and buildings in the foreground'),
    'daily': ('a casual snapshot of an ordinary neighborhood with apartments and parked cars',
              'an everyday snapshot of a busy road with traffic and a bus stop',
              'a random snapshot of a street corner with signs and traffic',
              'a casual snapshot of the entrance to an apartment complex',
              'a close up of a sign in a residential neighborhood'),
    'report': ('a snapshot documenting a building under construction at a work site',
               'a road maintenance inspection with construction materials and machinery',
               'a photograph of an industrial facility and power transmission equipment',
               'a photograph documenting the condition of an unfinished street or building'),
    'sign': ('a detailed photograph of a document or a page of chinese text',
             'a photograph of a printed poster or sign full of chinese writing',
             'a photograph of a notice on a wall inside an office'),
}
WORDS=tuple(t for texts in CUES.values() for t in texts)
MODEL='cloud_scene.npz'
REVISION=hashlib.sha256(('cloud-1\n'+'\n'.join(WORDS)).encode()).hexdigest()


def scores(home,models,rows,stopped=lambda:False):
    return collect(home,models,rows,stopped,cues=CUES,filename=MODEL,
                   cache='cloud_scene.sqlite3',revision=REVISION)


def obstruction(c,s,ai):
    """Check residential areas, routine walkways and obstructed roadsides. Evaluate architecture
    separately.
    """
    scenic=max(c[k] for k in ('valley','prairie','turbines','sand','coast','flower'))
    street=max(c['blocked'],c['walk'],c['daily'])
    if c['report']>=274 and c['report']>=max(scenic,c['building'])-3:
        return '施工或现场记录特征明显'
    # Retain clear subjects such as historic paths, plaques and statues despite passersby or text.
    monument=(max(s['heritage'],s['statue'])>=max(275,s['urban'],s['nature'])
              or (not ai.get('people') and s['heritage']>=275 and c['coast']>=265))
    valley=(c['valley']>=277 and c['blocked']<=c['valley']+10 and
            s['nature']>=max(s['urban'],s['work']+44) and not ai.get('people'))
    if not (monument or valley) and street>=268 and street>=max(scenic+3,c['building']-3,c['activity']-5):
        return '前景以通行、沿街杂物或遮挡为主'
    if not monument and c['sign']>=276 and c['sign']>max(c['activity'],c['building'],scenic)+5:
        return '告示或文字为主'
    return ''


def focus(c,s,scene,risk,ai):
    """Require agreement with the general scene detector. Extra scene prompts alone cannot qualify
    a photo.

    双重核验。须与通用画面判断相符，不能单靠新的场景词接纳一张照片。
    """
    if not c or obstruction(c,s,ai):
        return ''
    contrast=max(c[k] for k in ('walk','blocked','daily','report','sign'))
    people=max(s['selfie'],s['group'])
    if scene<max(risk+9,people+10,s['work']+10) or max(s['text'],s['food'])>scene-9:
        return ''
    # Distinguish interactive exhibits from signs only when both the interaction and the exhibit are
    # clear.
    if (c['activity']>=286 and c['activity']>=contrast+19 and
            max(s['exhibit'],s['statue'])>=265 and scene>=s['text']+20
            and scene>=risk+21 and not any(ai.get(k) for k in ('people','bodies','faces','subjects'))):
        return '互动体验'
    if '文档' in (ai.get('scene'),ai.get('label')) or (ai.get('faces') or 0)>0:
        return ''
    if (c['building']>=290 and c['building']>=max(contrast+23,c['walk']+35) and
            max(s['urban'],s['heritage'])>=267 and scene>=risk+25 and scene>=s['work']+26):
        return '城市建筑'
    if (c['flower']>=274 and c['flower']>=contrast+26 and s['plant']==scene and
            scene>=265 and scene>=risk+25):
        return '花草植物'
    if (c['coast']>=278 and c['coast']>=contrast+31 and s['heritage']>=245
            and s['nature']>=245 and not ai.get('people') and not ai.get('bodies')):
        return '滨海古迹'
    if s['nature']<scene-3:
        return ''
    if c['turbines']>=295 and c['turbines']>=contrast+30 and scene>=244 and scene>=risk+14:
        return '草原风机'
    if c['prairie']>=286 and c['prairie']>=contrast+24 and scene>=266 and scene>=risk+23:
        return '草原全景'
    if c['valley']>=282 and c['valley']>=contrast+22 and scene>=262 and scene>=risk+26:
        return '山谷风光'
    return ''


def jump(c,s):
    # Use only after confirming a solo portrait taken by someone else. Never infer identity here.
    # 只能用于此前已通过本人他拍核验的单人照，绝不独立认人。
    return bool(c and c['jump']>=285 and c['jump']>=max(c['daily'],c['walk'],c['report'],c['blocked'])+28
                and s['portrait']>=245 and s['portrait']>=s['group']+14 and s['portrait']>=s['selfie']+9)


def mark_pairs(rows,distance):
    """Find possible bursts by scene and time. Local alignment in variant makes the final grouping
    decision.
    """
    recent=defaultdict(deque)
    for r in sorted((r for r in rows if r.get('cloud_only') and r['kind']=='风景照'
                     and r.get('cloud_scene') and r['time'] is not None and not r.get('limit')),
                    key=lambda r:r['time']):
        s=r['cloud_scene']
        family=max(s,key=s.get)
        if s[family]<260 or family in ('walk','report','blocked','daily','sign'):
            continue
        r['scene_family']=family
        queue=recent[family]
        while queue and r['time']-queue[0]['time']>420:
            queue.popleft()
        for o in queue:
            span=distance(r['gps'],o['gps'])
            # Distant grassland views allow wider GPS gaps. Verify the skyline and terrain afterward.
            open_view=family=='prairie' and min(s[family],o['cloud_scene'][family])>=290
            if span is None or span>(800 if open_view else 150):
                continue
            if sum(abs(x-o['cloud_scene'][k]) for k,x in s.items())<=(16 if open_view else 11)*len(s):
                r.setdefault('scene_pair_ids',set()).add(o['id'])
                if open_view and not any(p.get('initial',{}).get('people') for p in (r,o)):
                    r.setdefault('prairie_pair_ids',set()).add(o['id'])
        queue.append(r)


if __name__=='__main__':
    from tools.prepare_scenic import generate
    generate(WORDS,MODEL)
````

</details>

<details>
<summary><code>m1/curation.py</code></summary>

````python
"""Reversible curation for M1/M2/M3. Preserve original labels, edits, paths and queues."""
from contextlib import closing
from datetime import datetime
import json
import sqlite3

from .library import SCHEMA, backup
from .rescreen import connect
from . import frozen

# Use only known factory views and views defined here. Never run SQL text from the database.
ORIGINAL = 'CREATE VIEW library AS ' + SCHEMA.split('CREATE VIEW library AS ')[1].split(';')[0]
CREATE = (
    """CREATE TABLE curation(pid INTEGER PRIMARY KEY REFERENCES photos(id), digest TEXT NOT NULL,
        version TEXT NOT NULL, original_ai TEXT NOT NULL, kind TEXT NOT NULL,
        reason TEXT NOT NULL, quality INTEGER NOT NULL, moment INTEGER)""",
    """CREATE TABLE curation_override(pid INTEGER PRIMARY KEY REFERENCES photos(id),
        digest TEXT NOT NULL, kind TEXT NOT NULL)""",
    # Honor manual exclusions. Earlier solo labels cannot confirm the subject in a new review.
    # 既有手工排除继续生效。启用前的单人标签不能代替新一轮本人确认。
    """CREATE TRIGGER curation_manual AFTER UPDATE OF manual ON photos BEGIN
        DELETE FROM curation_override WHERE pid=NEW.id;
        INSERT INTO curation_override SELECT NEW.id,NEW.hash,NEW.manual
        WHERE NEW.manual IN ('风景照','单人照');
    END""",
    """CREATE VIEW curated AS SELECT
        p.id,p.hash,p.bytes,p.taken,p.meta,p.version,p.ai,p.analysis,p.label,
        CASE WHEN c.quality>0 THEN c.quality ELSE p.score END AS score,p.picked,
        coalesce(c.reason,'尚未完成风景复核，暂不加入精选') AS reason,
        p.cached,p.manual,p.manual_pick,p.favorite,p.stars,p.note,p.sim,p.burst,
        p.best,p.chosen,p.added,p.last_edit,
        CASE WHEN p.manual NOT IN ('风景照','单人照') THEN p.manual
          WHEN v.kind=p.manual THEN p.manual
          ELSE coalesce(c.kind,'待确认') END AS kind, c.moment AS moment
        FROM photos p LEFT JOIN curation c ON c.pid=p.id AND c.digest=p.hash
           AND c.version=p.version AND c.original_ai=p.ai
        LEFT JOIN curation_override v ON v.pid=p.id AND v.digest=p.hash""",
    # Exclude work scenes, unverified subjects and manual exclusions before ranking similar shots,
    # bursts and nearby frames.
    # 先排除工作场景、未比对人物和手工排除项，再依次从相似组、连拍、短间隔近景中选优。
    # Window functions need few columns. Group preferences during import need no ranks.
    """CREATE VIEW curated_rank AS WITH ranked AS (
        SELECT id,coalesce(sim,-id) AS variant,coalesce(burst,-id) AS series,
            coalesce(moment,-id) AS scene,
            coalesce(manual_pick,0) AS explicit, chosen, favorite, stars, score,
            (id=coalesce((SELECT cast(v AS INTEGER) FROM settings WHERE k='burst_'||burst),-1)) AS burst_pick
        FROM curated WHERE kind IN ('风景照','单人照') AND manual_pick IS NOT 0
    ), versions AS (
        SELECT *,row_number() OVER (PARTITION BY variant ORDER BY explicit DESC,
          chosen DESC,burst_pick DESC,favorite DESC,stars DESC,score DESC,id) AS a FROM ranked
    ), sequences AS (
        SELECT *,row_number() OVER (PARTITION BY series ORDER BY explicit DESC,
          burst_pick DESC,chosen DESC,favorite DESC,stars DESC,score DESC,id) AS b FROM versions WHERE a=1
    ) SELECT id,row_number() OVER (PARTITION BY scene ORDER BY explicit DESC,
        chosen DESC,burst_pick DESC,favorite DESC,stars DESC,score DESC,id) AS rank
        FROM sequences WHERE b=1""",
    """CREATE VIEW library AS SELECT
        id,hash,bytes,taken,meta,version,ai,analysis,label,score,picked,reason,cached,
        manual,manual_pick,favorite,stars,note,sim,burst,best,chosen,added,last_edit,kind,
        CASE WHEN kind NOT IN ('风景照','单人照') OR manual_pick IS 0 THEN 0
          WHEN manual_pick IS 1 THEN 1
          WHEN id IN (SELECT id FROM curated_rank WHERE rank=1) THEN 1 ELSE 0 END AS selected
        FROM curated"""
)
DROP = ('DROP VIEW library','DROP VIEW curated_rank','DROP VIEW curated',
        'DROP TRIGGER curation_manual','DROP TABLE curation_override','DROP TABLE curation')

TRAVEL_RANK = """CREATE VIEW curated_rank AS
    SELECT c.id,row_number() OVER (
        PARTITION BY coalesce(g.cluster,-c.id)
        ORDER BY (coalesce(s.source,'')='camera') DESC,
                 (c.id=coalesce((SELECT cast(v AS INTEGER) FROM settings
                  WHERE k='burst_'||c.burst),-1)) DESC,c.chosen DESC,
                 (coalesce(g.priority,0)>=3000) DESC,(coalesce(g.priority,0)>=1000) DESC,
                 coalesce(c.manual_pick,0) DESC,
                 c.favorite DESC,c.stars DESC,coalesce(g.priority,0) DESC,c.score DESC,c.id) AS rank
    FROM curated c LEFT JOIN travel_groups g ON g.digest=c.hash
    LEFT JOIN travel_scope s ON s.digest=c.hash
    WHERE c.kind IN ('单人照','风景照') AND c.manual_pick IS NOT 0
      AND coalesce(s.reason,'')=''"""
LEGACY_TRAVEL_VIEW = CREATE[-1].replace('WHEN manual_pick IS 1 THEN 1','')
# Fill gaps only for display. A fresh read of original metadata invalidates the old link.
TRAVEL_VIEW = LEGACY_TRAVEL_VIEW.replace(
    'bytes,taken,meta,version',
    """bytes,CASE WHEN taken='' THEN coalesce(link_time,taken) ELSE taken END AS taken,
        coalesce(link_meta,meta) AS meta,version""") + """
        LEFT JOIN travel_metadata ON camera_digest=hash
        AND original_meta=meta AND original_taken=taken"""


def _metadata(db,links,locked=False):
    db.execute("""CREATE TABLE IF NOT EXISTS travel_metadata(
        camera_digest TEXT PRIMARY KEY,cloud_digest TEXT NOT NULL,original_meta TEXT NOT NULL,
        original_taken TEXT NOT NULL,link_time TEXT NOT NULL,link_meta TEXT NOT NULL)""")
    db.execute('DELETE FROM travel_metadata' + (
        ' WHERE camera_digest NOT IN (SELECT digest FROM travel_frozen)' if locked else ''))
    for camera,cloud,taken,gps in links:
        raw,previous=db.execute('SELECT meta,taken FROM photos WHERE hash=?',(camera,)).fetchone()
        meta=json.loads(raw)
        origin,recorded=db.execute('SELECT meta,taken FROM photos WHERE hash=?',(cloud,)).fetchone()
        if taken and (previous or taken!=recorded):
            raise ValueError('同图拍摄时间与原始记录不一致')
        if gps:
            if meta.get('gps') or json.loads(origin).get('gps')!=json.loads(gps):
                raise ValueError('同图拍摄位置与原始记录不一致')
            meta['gps']=json.loads(gps)
        meta.update(linkedGPS=bool(gps),linkedTime=bool(taken))
        db.execute('INSERT INTO travel_metadata VALUES(?,?,?,?,?,?)',
                   (camera,cloud,raw,previous,taken,json.dumps(meta,ensure_ascii=False)))


def _selection_tables(db,plan):
    """Keep verified preferences with content. Replace only automatic display groups and the theme index."""
    db.execute("""CREATE TABLE IF NOT EXISTS travel_choices(
        digest TEXT PRIMARY KEY,kind TEXT NOT NULL,theme TEXT NOT NULL,
        detail TEXT NOT NULL,representative TEXT NOT NULL)""")
    db.execute("""CREATE TABLE IF NOT EXISTS travel_groups(
        digest TEXT PRIMARY KEY,cluster INTEGER NOT NULL,priority INTEGER NOT NULL)""")
    db.execute("""CREATE TABLE IF NOT EXISTS travel_themes(
        digest TEXT PRIMARY KEY,theme TEXT NOT NULL,detail TEXT NOT NULL)""")
    db.execute("""CREATE TABLE IF NOT EXISTS travel_scope(
        digest TEXT PRIMARY KEY,source TEXT NOT NULL,reason TEXT NOT NULL)""")
    locked=frozen.active(db)
    if locked:
        plan=frozen.protect_plan(db,plan)
    clear=' WHERE digest NOT IN (SELECT digest FROM travel_frozen)' if locked else ''
    db.execute('DELETE FROM travel_scope'+clear)
    db.executemany('INSERT INTO travel_scope VALUES(?,?,?)',plan.get('scope',()))
    _metadata(db,plan.get('links',()),locked)
    db.executemany('INSERT OR REPLACE INTO travel_choices VALUES(?,?,?,?,?)',plan['choices'])
    db.execute('DELETE FROM travel_groups'+clear)
    db.execute('DELETE FROM travel_themes'+clear)
    db.executemany('INSERT INTO travel_groups VALUES(?,?,?)',plan['groups'])
    db.executemany('INSERT INTO travel_themes VALUES(?,?,?)',plan['themes'])
    rank=frozen.ranking() if locked else TRAVEL_RANK
    if (db.execute("SELECT sql FROM sqlite_master WHERE name='library'").fetchone()[0]!=TRAVEL_VIEW
            or db.execute("SELECT sql FROM sqlite_master WHERE name='curated_rank'").fetchone()[0]!=rank):
        db.execute(DROP[0])
        db.execute(DROP[1])
        db.execute(rank)
        db.execute(TRAVEL_VIEW)


def guard(db):
    """Prevent a stale snapshot from overwriting manual edits during a long review."""
    return tuple(db.execute("""SELECT id,hash,manual,manual_pick,taken,chosen,favorite,stars,
        sim,burst,version,last_edit FROM photos ORDER BY id""").fetchall())


def _state(db):
    sql = db.execute("SELECT sql FROM sqlite_master WHERE name='library' AND type='view'").fetchone()
    if sql and sql[0] in (ORIGINAL,CREATE[-1],LEGACY_TRAVEL_VIEW,TRAVEL_VIEW):
        return sql[0] != ORIGINAL
    raise ValueError('照片库视图版本不同，请保留原库')


def manual_history(db,ids=None):
    """Read the last label and its origin in write order. Notes, favorites and picks do not change labels."""
    query='SELECT pid,id,changes FROM edits'
    if ids is not None:
        if not ids:
            return {}
        query+=' WHERE pid IN ('+','.join('?' for _ in ids)+')'
    latest={}
    for pid,eid,raw in db.execute(query+' ORDER BY id DESC',ids or ()):
        if pid in latest:
            continue
        try:
            change=json.loads(raw)
        except (TypeError,ValueError):
            change=None
        # An unreadable newer record must not revive earlier subject confirmation.
        if not isinstance(change,dict):
            latest[pid]=(eid,None,False)
        elif 'manual' in change:
            latest[pid]=(eid,change['manual'],change.get('review') is True)
    return latest


def _restore_reviewed(db):
    # Without curation_override, restore only positive review decisions matching the current manual
    # label.
    latest=manual_history(db)
    db.executemany("""INSERT OR IGNORE INTO curation_override(pid,digest,kind)
                    SELECT id,hash,manual FROM photos WHERE id=? AND manual=?""",
                   ((pid,kind) for pid,(_,kind,review) in latest.items()
                    if review and kind in ('风景照','单人照')))


def _near(a,b):
    # Apply only to this recommendation pass. Preserve content hashes and separate records.
    from .ranking import _read_cells
    import numpy as np
    try:
        if abs(a['aspect']-b['aspect'])>.06:
            return False
        if (int(a['phash'],16)^int(b['phash'],16)).bit_count()>13:
            return False
        delta=np.abs(_read_cells(a)-_read_cells(b))
        return bool(delta[:576].mean()<15 and delta[576:].mean()<14)
    except (ValueError,KeyError,TypeError):
        return False


def refine(db,findings,*,home=None,changed=None):
    """Flag nearby candidates for review during clusters of work photos only if times are reliable."""
    from .travel_check import STRONG
    indexed = {r[0]:r for r in findings}
    confirmed={pid for pid, in db.execute(
        "SELECT id FROM photos WHERE manual IN ('单人照','风景照') OR manual_pick=1")}
    times = []
    for pid,stamp,analysis in db.execute("SELECT id,taken,analysis FROM photos WHERE taken<>'' ORDER BY taken,id"):
        if pid not in indexed:
            continue
        try:
            dt = datetime.fromisoformat(stamp)
            if dt.tzinfo is None:
                times.append((dt,pid,analysis))
        except ValueError:
            continue
    groups = {}
    if changed is not None and _state(db):
        # Keep similar shots grouped when reclassifying a single landscape so other picks stay
        # together.
        groups.update(db.execute("""SELECT c.pid,c.moment FROM curation c JOIN photos p
            ON c.pid=p.id AND c.digest=p.hash AND c.original_ai=p.ai AND c.version=p.version
            WHERE c.moment IS NOT NULL"""))
    leaders = []
    originals = dict(indexed)
    for i,(dt,pid,analysis) in enumerate(times):
        d = indexed[pid]
        if d[4] not in ('风景照','单人照'):
            continue
        neighbors = [(abs((t-dt).total_seconds()),k) for t,k,_ in times[max(0,i-8):i+9]
                     if k!=pid and abs((t-dt).total_seconds())<=600]
        gaps = [gap for gap,k in neighbors if k not in confirmed and
                originals[k][5].startswith(('疑似工地','疑似设备','疑似会议','疑似工作记录'))]
        work=len(gaps)
        # Trips can include work photos. Question well-supported landscapes only amid dense work
        # sequences.
        conflict=work>=2 and work*3>=len(neighbors)
        if d[4]=='风景照' and d[5]==STRONG:
            conflict=conflict and (sum(gap<=90 for gap in gaps)>=2 or work*3>=len(neighbors)*2)
        if (changed is None or pid in changed) and conflict:
            why=('风景待核对 · 附近时段有多张工作照，请核对拍摄用途' if d[4]=='风景照' and home is not None
                 else '同一时段有多张疑似工作记录，暂不精选')
            indexed[pid]=(*d[:4],'待确认',why,0)
            continue
        leaders = [(t,k,a) for t,k,a in leaders if (dt-t).total_seconds()<=90]
        signature = json.loads(analysis)
        for _,k,base in leaders:
            if changed is not None and pid not in changed and k not in changed:
                continue
            if pid in groups and k in groups and groups[pid]!=groups[k]:
                continue
            if indexed[k][4]==d[4] and _near(signature,base):
                groups[k]=groups[pid]=groups.get(k,groups.get(pid,k))
                break
        else:
            leaders.append((dt,pid,signature))
    if home is not None:
        from .exposure import group_views
        group_views(db,home,indexed,groups)
    return [(*d,groups.get(pid)) for pid,d in indexed.items()]


def report(db):
    out = dict(db.execute("""SELECT kind,count(*) FROM library
                              WHERE selected=1 GROUP BY kind""").fetchall())
    out['合计'] = sum(out.values())
    out['按拍摄年份统计'] = dict(db.execute("""SELECT substr(taken,1,4),count(*)
        FROM library WHERE selected=1 AND substr(taken,1,4) IN ('2015','2016','2017')
        GROUP BY substr(taken,1,4)"""))
    return out


def install(db,items,undo=False,*,framing=False,plan=None):
    db.execute('PRAGMA foreign_keys=ON')
    with db:
        db.execute('BEGIN IMMEDIATE')
        active = _state(db)
        locked=frozen.read(db)
        if locked and undo:
            raise ValueError('已锁定人工核对结果，无法恢复旧版全库规则')
        if plan is not None and list(map(tuple,guard(db)))!=plan['snapshot']:
            raise RuntimeError('筛选期间照片或手动决定变化，请重新精选')
        # Write history only for explicit individual reviews. Routine selection and incremental
        # imports omit this option.
        if plan and not undo:
            for digest,kind in plan.get('reviews',()):
                if kind not in ('风景照','单人照') or not any(
                        c[0]==digest and c[1]==kind for c in plan['choices']):
                    raise ValueError('重新核对记录与本次选择不一致')
                at=datetime.now().isoformat(timespec='microseconds')
                changed_row=db.execute('UPDATE photos SET manual=?,manual_pick=1,last_edit=? WHERE hash=?',
                                       (kind,at,digest))
                if changed_row.rowcount!=1:
                    raise ValueError('重新核对的照片已变动')
                change=json.dumps(dict(manual=kind,manual_pick=1,review=True),ensure_ascii=False)
                db.execute('INSERT INTO edits(pid,changes,stamp) SELECT id,?,? FROM photos WHERE hash=?',
                           (change,at,digest))
        modern=active and db.execute("SELECT sql FROM sqlite_master WHERE name='library'").fetchone()[0] in (LEGACY_TRAVEL_VIEW,TRAVEL_VIEW)
        if framing and not undo:
            db.execute("INSERT OR REPLACE INTO settings(k,v) VALUES('travel_framing','v1')")
        else:
            db.execute("DELETE FROM settings WHERE k='travel_framing'")
        if undo:
            if not active:
                raise ValueError('尚未启用二次精选')
            for stmt in DROP:
                db.execute(stmt)
            db.execute(ORIGINAL)
            if modern:
                db.execute('DROP TABLE travel_groups')
                db.execute('DROP TABLE travel_themes')
                db.execute('DROP TABLE IF EXISTS travel_scope')
                db.execute('DROP TABLE IF EXISTS travel_metadata')
        else:
            if not items:
                raise ValueError('未得到有效复核结果')
            if not active:
                db.execute('DROP VIEW library')
                for stmt in CREATE:
                    db.execute(stmt)
            if not locked:
                _restore_reviewed(db)
            if plan is not None:
                _selection_tables(db,plan)
            elif modern:
                raise ValueError('缺少新版旅行题材模型，请先恢复模型文件')
            if locked:
                db.execute('DELETE FROM curation WHERE digest NOT IN (SELECT digest FROM travel_frozen)')
                items=[r for r in items if r[1] not in locked]
            else:
                db.execute('DELETE FROM curation')
            db.executemany('INSERT INTO curation VALUES(?,?,?,?,?,?,?,?)',items)
            if db.execute("""SELECT 1 FROM curation c LEFT JOIN photos p ON p.id=c.pid
                WHERE p.id IS NULL OR c.digest!=p.hash OR c.version!=p.version OR c.original_ai!=p.ai
                LIMIT 1""").fetchone():
                raise RuntimeError('分析期间索引发生变化，请重新复核')
            if db.execute("""SELECT 1 FROM library WHERE selected=1 AND
                (kind NOT IN ('风景照','单人照') OR manual_pick IS 0) LIMIT 1""").fetchone():
                raise RuntimeError('精选范围校验失败')
        stats = report(db)
        if db.execute('PRAGMA foreign_key_check').fetchone() or db.execute('PRAGMA quick_check').fetchone()[0]!='ok':
            raise RuntimeError('新视图或关联校验失败')
        return stats


def publish(home,findings,apply=False,undo=False,*,framing=False,changed=None,plan=None,validate=None):
    # Rehearse against a live copy before writing. Keep decoding, inference and backup outside the
    # transaction.
    with closing(connect(home,write=apply)) as source, closing(sqlite3.connect(':memory:')) as trial:
        _state(source)
        source.backup(trial)
        trial.execute('PRAGMA trusted_schema=OFF')
        if changed is not None and {r[0] for r in findings}!={r[0] for r in trial.execute('SELECT id FROM photos')}:
            raise RuntimeError('复查期间照片库有变动，请稍后重试')
        if plan is not None:
            items=[(*d,plan['moments'].get(d[0])) for d in findings]
        else:
            items = [] if undo else refine(trial,findings,home=home if framing else None,changed=changed)
        previous = report(trial)
        planned = install(trial,items,undo,framing=framing,plan=plan)
        if validate is not None:
            validate(trial)
        print('应用前',previous,'预计变更后',planned,flush=True)
        if not apply:
            return planned
        if not undo and not planned['合计'] and previous['合计']:
            raise RuntimeError('拒绝用空结果覆盖当前精选')
        _state(source)
        saved=backup(source,home)
        if plan is not None:
            with closing(sqlite3.connect(':memory:')) as restored, closing(sqlite3.connect(
                    home.joinpath(saved).as_uri()+'?mode=ro',uri=True)) as copy:
                copy.backup(restored)
                restored.execute('PRAGMA trusted_schema=OFF')
                if (restored.execute('PRAGMA integrity_check').fetchone()[0]!='ok'
                        or restored.execute('PRAGMA foreign_key_check').fetchone()
                        or report(restored)!=previous or list(map(tuple,guard(restored)))!=plan['snapshot']):
                    raise RuntimeError('备份恢复核对未通过，本次未应用')
        return install(source,items,undo,framing=framing,plan=plan)
````

</details>

<details>
<summary><code>m1/exposure.py</code></summary>

````python
"""Identify matching compositions across exposure or color changes. Only representative ranking changes."""
from collections import defaultdict
import json
import re

import numpy as np
from PIL import Image
from .ranking import _read_cells
from .reader import verify_chain


def _thumbnail(home,digest):
    if not re.fullmatch('[a-f0-9]{64}',digest):
        return None
    path=home/'thumbs'/(digest+'.jpg')
    try:
        if verify_chain(path).st_size>12*1024**2:
            return None
        with Image.open(path,formats=['JPEG']) as image:
            if max(image.size)>4096:
                return None
            with image.convert('RGB').resize((192,192)) as small:
                return np.asarray(small,dtype=np.float32)
    except (OSError,ValueError):
        return None


def _correlation(a,b):
    # Center each channel and normalize exposure. Mean brightness alone cannot group textureless
    # images.
    # 各通道去均值、校正曝光。没有纹理的画面不能靠平均亮度合组。
    def unit(x):
        return (x-x.mean(axis=(0,1)))/np.maximum(1,x.std(axis=(0,1)))
    return float(np.mean(unit(a)*unit(b)))


def same_view(a,b):
    if a is None or b is None or a.shape!=b.shape or _correlation(a,b)<.98:
        return False
    # Large areas like ridges and horizons can look alike. Check detail along both axes.
    return all(_correlation(np.diff(a,axis=k),np.diff(b,axis=k))>=.90 for k in (0,1))


def group_views(db,home,items,groups):
    """Compare each image directly with the group leader to avoid chaining unrelated shots.
    Timestamps are optional.

    只与组首直接比较，避免不同画面经中间片串联。缺少时间仍可检测。
    """
    bands=defaultdict(list)
    data={}
    for pid,raw,override in db.execute("""SELECT id,analysis,manual FROM photos ORDER BY id"""):
        if pid not in items:
            continue
        _,digest,_,_,kind,reason,_=items[pid]
        if override is not None:
            kind=override
        elif kind=='待确认':
            if reason.startswith('风景待核对 · '):
                kind='风景照'
            elif reason.startswith('他拍待核对 · '):
                kind='单人照'
        if kind not in ('风景照','单人照'):
            continue
        try:
            a=json.loads(raw)
            bits=int(a['phash'],16)
            ratio=float(a['aspect'])
            if not 0<ratio<100 or len(a['phash'])!=16:
                continue
            cells=_read_cells(a)
        except (TypeError,KeyError,ValueError):
            continue
        # At least one of five segments must match exactly to stay within four differing bits.
        keys=[(kind,i,(bits>>i)&8191) for i in range(0,64,13)]
        if cells[:576].std()<10:
            continue
        candidates=sorted({k for key in keys for k in bands[key]})
        for other in candidates:
            old,aspect,values=data[other]
            if (bits^old).bit_count()>4 or abs(ratio-aspect)>.025*min(ratio,aspect):
                continue
            if pid in groups and other in groups and groups[pid]!=groups[other]:
                continue
            diff=np.abs(cells-values)
            if diff[:576].mean()>9 or diff[576:].mean()>13 or diff[:576].max()>36:
                continue
            if same_view(_thumbnail(home,digest),_thumbnail(home,items[other][1])):
                groups[pid]=groups[other]=groups.get(other,groups.get(pid,other))
                break
        else:
            data[pid]=bits,ratio,cells
            for key in keys:
                bands[key].append(pid)
````

</details>

<details>
<summary><code>m1/field.py</code></summary>

````python
# Compare travel subjects offline. Cache group similarities only, without feature vectors or
# identity data.
"""旅行题材的离线对照。缓存仅含各组相似度，不保存特征向量或身份数据。"""
import hashlib
import json
from pathlib import Path
from contextlib import closing
from concurrent.futures import ThreadPoolExecutor
import sqlite3

import numpy as np
from PIL import Image
from vision.model_files import verified, session, RUNTIME
from .reader import verify_chain
from .rescreen import preview

CUES = {
    'nature': ('a scenic landscape of mountains in the distance', 'a snow covered mountain and blue sky',
               'a panoramic view of a river valley and dramatic cliffs', 'a travel photo of grassland and hills',
               'a landscape photograph of a desert or the countryside', 'a colorful sunset sky over the horizon',
               'a scenic view of a lake with mountains in the distance', 'a coastal landscape and the ocean',
               'a photograph of a waterfall in a green forest', 'a scenic photograph of a mountain road',
               'a panoramic landscape of a forest and a lake', 'a scenic view of a canyon on a hiking trip'),
    'urban': ('a city skyline on the waterfront photographed by a tourist',
              'a scenic photograph of an urban landmark in china', 'a city at night with illuminated buildings',
              'a scenic photograph of a bridge across a river', 'a travel photograph of a modern building in a plaza',
              'a tourist photograph of a lively city street in china', 'a travel view of a city park and a lake'),
    'heritage': ('a traditional chinese garden with pavilions and a pond', 'the architecture of an ancient chinese temple',
                 'a traditional chinese street in an old town', 'a famous historic landmark with stone steps',
                 'a travel view of ancient city walls and a pagoda'),
    'exhibit': ('a museum exhibit in a glass display case', 'a photograph of a cultural relic in a chinese museum',
                'a historic artifact on display in a museum', 'a travel photo of the gallery inside a museum',
                'a museum collection of antique porcelain or bronze objects', 'an ancient stone inscription on display',
                'an ancient painting or calligraphy on display at a museum'),
    'statue': ('a photograph of a statue at a tourist attraction', 'ancient stone carvings and sculptures',
               'a lifelike wax figure in a museum', 'a group of sculptures in a gallery', 'a bronze statue of a person',
               'a statue of a buddha inside a temple'),
    'cave': ('a scenic view of illuminated stalactites inside a limestone cave',
             'a tourist visiting a natural cave with rock formations', 'a photograph inside a colorful karst cavern'),
    'plant': ('a close up of colorful flowers blooming outdoors', 'a flowering tree branch in a park',
              'a wild flower in the mountains', 'a photograph of a beautiful old tree in nature',
              'a close up photograph of a green plant with leaves in the garden'),
    'animal': ('a wild animal in its natural habitat', 'a photograph of a wild bird outside',
               'a butterfly or insect in nature', 'wildlife photography of a mammal in the wild',
               'a photograph of animals at a zoo', 'fish swimming underwater at an aquarium',
               'a photograph of animals grazing in the mountains'),
    'pet': ('a photo of a pet cat indoors', 'a pet dog at home', 'a photo of a domestic cat on a bed'),
    'food': ('a close up photo of a meal at a restaurant', 'a photo of a plate of chinese food',
             'a close up photograph of snacks and drinks on a table'),
    'work': ('an engineer inspecting a construction project at work', 'a group of construction workers posing in hard hats',
             'a building site with construction machinery', 'a photo documenting progress on a road construction site',
             'a close up of damaged pavement or cracked concrete', 'a construction inspection with a timestamp on the photo',
             'an unfinished project with piles of building materials', 'a construction site with scaffolding and workers',
             'a group photograph of coworkers at a work meeting', 'a photo of an office desk and computer at work',
             'a routine work photo of industrial equipment and tools', 'an excavator working on a construction project',
             'a photo of industrial pipes and electric wires', 'a business training event in a meeting room'),
    'text': ('a screenshot from a mobile phone', 'a photo of a paper document or spreadsheet',
             'a photograph of a printed map', 'a photograph of an information board covered with text',
             'a photo of a museum label describing an exhibit', 'a photo of a ticket or receipt',
             'a large sign with instructions in chinese', 'a screenshot of a social media post'),
    'other': ('an ordinary snapshot of an indoor room or furniture', 'a photograph of a parked car or traffic',
              'a photograph inside a car with the dashboard', 'a photograph of a household object',
              'a close up of a product on a table', 'an accidental photo of a wall or the ground',
              'a computer generated drawing or illustration', 'a casual indoor photo at home'),
    'group': ('a posed group photograph of several people together', 'two people posing for a travel picture together',
              'a family group portrait', 'a group selfie with friends'),
    'selfie': ('a close up selfie with the face filling the frame', 'a selfie at arms length taken with a phone',
               'a close up portrait with very little background', 'a selfie indoors with no scenery'),
    'portrait': ('a photo of a traveler posing in front of a scenic view', 'one traveler standing by a landmark',
                 'a half body travel portrait with mountains in the background',
                 'a tourist posing outdoors with a famous attraction in the distance',
                 'a full body photograph of one person on vacation', 'a traveler posing in front of a lake or the ocean'),
    'back': ('a tourist seen from behind looking at the scenery', 'a lone hiker with a backpack on a mountain',
             'a traveler seen from the side admiring the view', 'a distant person posing against the landscape'),
}
WORDS = tuple(word for group in CUES.values() for word in group)
REVISION = hashlib.sha256(('field-1\n'+'\n'.join(WORDS)).encode()).hexdigest()
MODEL = 'field.npz'


class Subjects:
    def __init__(self, models, *, cues=CUES, filename=MODEL):
        models = Path(models)
        self.cues=cues
        words=tuple(word for group in cues.values() for word in group)
        path = models / 'clip-vision.onnx'
        if not verified(path,RUNTIME[path.name][1]):
            raise ValueError('旅行题材模型未通过校验')
        with np.load(models/filename,allow_pickle=False) as store:
            self.vectors = store['vectors']
            if (tuple(store['words']) != words or self.vectors.shape != (len(words),512)
                    or not np.allclose(np.linalg.norm(self.vectors,axis=1),1,atol=.001)):
                raise ValueError('旅行题材词表不匹配')
        self.clip = session(path,2)

    def vector(self, im):
        a = np.asarray(im.resize((224,224),Image.Resampling.BICUBIC),dtype=np.float32)/255
        a -= [.48145466,.4578275,.40821073]
        a /= [.26862954,.26130258,.27577711]
        emb = self.clip.run(None,{'pixel_values':a.transpose(2,0,1)[None]})[0][0]
        return emb / np.linalg.norm(emb)

    def measure(self, im):
        sim = self.vectors @ self.vector(im)
        scores = {}
        offset = 0
        for key, group in self.cues.items():
            best = np.sort(sim[offset:offset+len(group)])[-2:]
            scores[key] = round(float(.75*best[1]+.25*best[0])*1000)
            offset += len(group)
        return scores


def collect(home, models, rows, stopped=lambda:False, *, cues=CUES, filename=MODEL,
            cache='subject_scores.sqlite3', revision=REVISION):
    path = home/cache
    verify_chain(home)
    if path.exists() or path.is_symlink():
        verify_chain(path)
    with closing(sqlite3.connect(path,timeout=15)) as db:
        db.execute('PRAGMA trusted_schema=OFF')
        db.execute('CREATE TABLE IF NOT EXISTS scores(digest TEXT PRIMARY KEY,rule TEXT,data TEXT)')
        data = {}
        for key,raw in db.execute('SELECT digest,data FROM scores WHERE rule=?',(revision,)):
            try:
                d=json.loads(raw)
                if isinstance(d,dict) and d.keys()==cues.keys() and all(type(x) is int and abs(x)<=1000 for x in d.values()):
                    data[key]=d
            except (TypeError,ValueError):
                pass
        pending=[r['hash'] for r in rows if r['hash'] not in data]
        if not pending:
            return data
        net=Subjects(models,cues=cues,filename=filename)

        def measure(key):
            if stopped():
                raise InterruptedError()
            try:
                with preview(home,key) as im:
                    return key,net.measure(im)
            except (OSError,ValueError):
                return key,None

        # Workers read existing previews. The main thread schedules isolated decoding from registered
        # sources on cache misses.
        with ThreadPoolExecutor(max_workers=3) as pool:
            for pos in range(0,len(pending),72):
                batch=pending[pos:pos+72]
                entries=[]
                for key,d in pool.map(measure,batch):
                    if d is None:
                        key,d=measure(key)
                    if d is not None:
                        entries.append((key,revision,json.dumps(d,separators=(',',':'))))
                        data[key]=d
                with db:
                    db.executemany('INSERT OR REPLACE INTO scores VALUES(?,?,?)',entries)
                if pos%360==0 or pos+72>=len(pending):
                    print('离线题材复查',min(len(pending),pos+72),'/',len(pending),flush=True)
        return data


if __name__=='__main__':
    import argparse
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--prepare',action='store_true')
    parser.add_argument('--home',type=Path)
    parser.add_argument('--models',type=Path)
    args=parser.parse_args()
    if args.prepare:
        from tools.prepare_scenic import generate
        generate(WORDS,MODEL)
    if args.home and args.models:
        from .rescreen import connect
        with closing(connect(args.home)) as db:
            rows=db.execute('SELECT hash FROM photos ORDER BY id').fetchall()
        print('可用题材记录',len(collect(args.home,args.models,rows)))
````

</details>

<details>
<summary><code>m1/framing.py</code></summary>

````python
"""Evaluate solo travel portraits. Return framing quality and reasons, then discard bounding boxes."""
from pathlib import Path

import numpy as np
from vision.detection import faces, people
from .outdoors import Outdoors
from .scenic import Scenic

FRAMES = {
    'posed': (
        'a full body photograph of one tourist standing in a scenic landscape',
        'a travel photo taken from a distance of one person posing at a scenic spot',
        'one traveler posing for a photographer in front of a scenic landmark',
        'a full length vacation portrait with mountains in the background',
        'a person standing by the sea with their entire body in the picture',
        'a wide shot of a lone traveler standing in a beautiful landscape',
        'a full body picture of one tourist sitting in front of a scenic view',
        'a vacation picture of one person posing outdoors with their legs visible',
    ),
    'selfie': (
        'a close up selfie of a person with a scenic background',
        'a tourist taking a selfie with an outstretched arm',
        'a selfie with a smartphone held at arms length outdoors',
        'a selfie of a man wearing sunglasses on vacation',
        'a selfie taken with the front camera of a phone',
        'a wide angle travel selfie taken with a selfie stick',
        'a closeup portrait of a face filling the frame',
        'a head and shoulders portrait of one person outside',
        'a mirror selfie of one person holding a phone',
    )
}
WORDS = tuple(word for group in FRAMES.values() for word in group)


class Evidence:
    def __init__(self, models):
        self.folder = Path(models)
        self.engine = Scenic(models)
        self.outdoor = Outdoors(models, self.engine)
        with np.load(Path(models)/'framing.npz',allow_pickle=False) as f:
            v = f['vectors']
            if (tuple(f['words']) != WORDS or v.shape != (len(WORDS),512)
                    or not np.isfinite(v).all() or not np.allclose(np.linalg.norm(v,axis=1),1,atol=.001)):
                raise ValueError('他拍通用提示缺失或不匹配')
            self.vectors = v

    def measure(self, image, *, travel=False):
        bodies = people(image,self.engine.body,bounds=True)
        heads = faces(image,self.engine.face,bounds=True)
        if len(bodies) != 1 or len(heads) != 1:
            return None
        body,bx,x1,y1,x2,y2 = bodies[0]
        face,fx,left,top,right,bottom = heads[0]
        if abs(bx-fx)>.20 or not x1<=fx<=x2 or not y1-.04<=top<=y1+(y2-y1)*.48:
            return None
        if travel:
            from .travel_scene import score
            scores=score(self,image)
        else:
            scores = self.outdoor.score(image, extra=self.vectors)
            values = scores.pop('extra')
            n = len(FRAMES['posed'])
            scores.update(posed=float(max(values[:n])),selfie=float(max(values[n:])))
        return dict(face=face,body=body,height=bottom-top,width=right-left,ratio=(bottom-top)/max(.001,y2-y1),
                    base=y2,crop=x2-x1,edge=min(x1,1-x2),**scores)


def judge(m):
    """Combine geometric limits with negative semantic examples. Return reject, border or pass
    without guessing who took the photo.

    几何硬门槛与独立语义反例。返回 reject、border 或 pass，不推断实际拍摄者。
    """
    if not m:
        return 'reject','未检测到同一单人的脸部和身体'
    if (m['height']>=.195 or m['width']>=.19 or m['face']>=.025 or
            m['ratio']>=.295 or m['body']>=.405 or m['crop']>=.58):
        return 'reject','人物过近或头部占比过大'
    if m['base']>.97 and (m['ratio']>.255 or (m['edge']<.012 and m['crop']>.35)):
        return 'reject','近身裁切，疑似半身自拍'
    scene=max(m[k] for k in ('nature','heritage','water','sight'))
    negative=max(m[k] for k in ('office','site','equipment','daily','record','avoid'))
    lead=max(m['posed'],scene,m['travel'],m['solo'])
    advantage=m['posed']-m['selfie']
    if advantage<.004 or m['posed']<.232:
        return 'reject','疑似自拍或缺少他拍构图依据'
    if scene<.234 or scene-negative<.005 or lead-negative<.019:
        return 'reject','背景风景不足或疑似工作记录'
    if lead-m['group']<.014 or m['posed']-m['human']<.003:
        return 'reject','普通人像或存在合影线索'
    # Wide shots may pass with a smaller semantic margin if the head is small relative to the body and
    # both sides have space.
    distant=(m['ratio']<=.175 and m['height']<=.115 and m['body']<=.23
             and m['edge']>.05 and scene>=.25 and advantage>=.008)
    if not distant and (advantage<.012 or m['ratio']>.23 or scene<.245 or lead-negative<.025
            or m['body']>.34 or m['height']>.155):
        return 'border','风景与单人构图相符，需核对拍摄方式'
    return 'pass','单人中远景，环境清晰且构图符合他拍'
````

</details>

<details>
<summary><code>m1/outdoors.py</code></summary>

````python
"""Recheck watermarked travel shots and distant subjects. Exclude work scenes at every crop size."""
from pathlib import Path
import json
import numpy as np
from PIL import Image,ImageOps
from vision.model_files import BUILD,verified,session,ROOT,MODELS
from .scenic import Scenic,PROMPTS
from .ranking import _measure


EXTRA={
    'water':(
        'a landscape photograph of a rocky seashore and the ocean',
        'a scenic seascape with waves and the horizon',
        'a panoramic view of the sea and the coastline from above',
        'a scenic seaside park and the blue sea',
        'ocean waves crashing on the rocks at the beach',
        'a beautiful view of an empty beach on a summer day',
        'a landscape photo of the sunset over the sea',
        'a scenic view across water towards a distant island',
        'a coastal road cliffs and blue water',
        'a view of the sea from the deck of a ship',
        'a landscape photograph of the seaside skyline and a long bridge',
        'a distant view of the lighthouse at sea',
        'a wide scenic view of the bay and sailboats',
        'a photograph of a clear blue sky over the sea',
    ),
    'sight':(
        'a beautiful vacation photo of the landscape with a date stamp in the corner',
        'a travel photograph of a scenic park with mountains and trees',
        'a scenic view over the city from a mountain',
        'a landscape photo of a mountain road winding through a forest',
        'a scenic view from the mountain top above the clouds',
        'a travel photograph of a scenic lake surrounded by trees',
        'a photo of a scenic river valley in china',
        'a scenic park with gardens and a traditional chinese pavilion',
        'a wide angle photograph of a tourist attraction in china',
    ),
    'travel':(
        'one tourist posing on the beach with the sea behind them',
        'a person posing in front of a beautiful park and trees',
        'a souvenir photo of a traveler in front of a monument in china',
        'a portrait of one traveler posing outdoors with a scenic background',
        'one person posing for a photo in a mountain landscape',
        'a vacation photograph of a tourist standing next to a lake',
        'a selfie of a tourist with mountains and trees in the background',
        'a small figure standing in the distance enjoying the view',
    ),
    'avoid':(
        'a photograph of a worker at a construction site',
        'a photo documenting a work site with a timestamp and chinese writing',
        'a picture of a person working in uniform',
        'a photograph of a harbor construction project',
        'a person in front of a factory or industrial plant',
        'a technical screenshot with chinese writing',
        'a drawing of a building plan or a geographical map',
        'a business advertisement poster',
        'a close up of a sign board with chinese text',
        'a work selfie with a safety helmet',
    ),
}
TEXTS=tuple(t for group in EXTRA.values() for t in group)


def build():
    from vision.prepare import encode
    path=ROOT/'.ai-temp'
    if not all(verified(path/name,digest) for name,(_,digest) in BUILD.items()):
        raise ValueError('通用文本模型不可用')
    data=json.loads((path/'tokenizer.json').read_text(encoding='utf8'))['model']
    ranks={tuple(p.split()):i for i,p in enumerate(data['merges'])}
    text=session(path/'text_model_quantized.onnx')
    vectors=[]
    for word in TEXTS:
        embedding=text.run(['text_embeds'],{'input_ids':encode(word,data['vocab'],ranks)})[0][0]
        vectors.append(embedding/np.linalg.norm(embedding))
    np.savez(MODELS/'outdoors.npz',words=TEXTS,vectors=np.array(vectors,dtype=np.float32))


class Outdoors:
    def __init__(self,models:Path,engine=None):
        self.engine=engine or Scenic(models)
        with np.load(models/'outdoors.npz',allow_pickle=False) as f:
            if tuple(f['words'])!=TEXTS or f['vectors'].shape!=(len(TEXTS),512):
                raise ValueError('请重新生成本机风景提示')
            self.vectors=np.vstack([self.engine.vectors,f['vectors']])

    def score(self,image,extra=None):
        a=np.array(image.resize((224,224),Image.Resampling.BICUBIC),dtype=np.float32)/255
        a-=[.48145466,.4578275,.40821073]
        a/=[.26862954,.26130258,.27577711]
        z=self.engine.clip.run(None,{'pixel_values':a.transpose(2,0,1)[None]})[0][0]
        if not np.isfinite(z).all() or np.linalg.norm(z)<1e-6:
            raise ValueError('图像分析异常')
        vector=z/np.linalg.norm(z)
        values=self.vectors@vector
        scores={}
        pos=0
        for key,group in {**PROMPTS,**EXTRA}.items():
            scores[key]=float(max(values[pos:pos+len(group)]))
            pos+=len(group)
        if extra is not None:
            scores['extra']=extra@vector
        return scores

    def inspect(self,image,portrait=False):
        metrics,quality,issue=_measure(image.convert('L'))
        if issue or quality<50 or metrics['clipped']>.38 or metrics['sharpness']<25:
            return False
        w,h=image.size
        # Trim only a narrow border on each side to keep the scene and avoid treating a watermark as
        # the subject.
        views=[self.score(image),self.score(image.crop((round(.08*w),round(.08*h),round(.92*w),round(.88*h))))]
        return consensus(views,portrait)


def consensus(views,portrait):
    if len(views)<2:
        return False
    for v in views:
        scene=max(v[k] for k in ('water','nature','sight','heritage'))
        bad=max(v[k] for k in ('avoid','equipment','site','office','daily','record'))
        single=max(v['solo'],v['travel'])
        if portrait:
            if (scene<.20 or single<.235 or max(single,scene)-bad<.019 or
                    max(single,scene)-v['group']<.018 or single-v['human']<.008):
                return False
        elif (scene<.239 or scene-bad<.018 or
                scene-max(single,v['human'],v['group'])<.014):
            return False
    return True


if __name__=='__main__':
    build()
````

</details>

<details>
<summary><code>m1/ownmatch.py</code></summary>

````python
"""Compare recurring Camera subjects during one offline curation pass. Store no names or identity records."""

from collections import Counter
from datetime import date
from pathlib import Path

import numpy as np
from PIL import Image

from vision.detection import letterbox
from vision.model_files import RUNTIME, session, verified


SFACE = "0ba9fbfa01b5270c96627c4ef784da859931e02f04419c829e83484087c34e79"

# OpenCV FaceRecognizerSF 112-pixel alignment template. See the OpenCV Zoo SFace model documentation.
_TARGET = np.array([[38.2946, 51.6963], [73.5318, 51.5014], [56.0252, 71.7366],
                    [41.5493, 92.3655], [70.7299, 92.2041]])
_STRIDES = (8, 16, 32)
_HEADS = [f"{k}_{s}" for k in ("cls", "obj", "bbox", "kps") for s in _STRIDES]


def _day(taken):
    try:
        return date.fromisoformat(str(taken)[:10]).isoformat()
    except ValueError:
        return ""


def _solo(ai):
    return (isinstance(ai, dict) and ai.get("label") == "单人照"
            and ai.get("scene") in ("单人照", "风景照")
            and all(type(ai.get(k)) is int for k in ("people", "subjects", "faces", "bodies"))
            and ai["people"] == ai["subjects"] == ai["faces"] == 1 and ai["bodies"] in (0, 1))


def travel_candidate(ai):
    """Use only for a separate framing check. Small subjects below the initial area threshold
    cannot serve as references.
    """
    return (isinstance(ai, dict) and ai.get("label") in ("单人照", "风景照", "待确认", "其他")
            and ai.get("scene") in ("单人照", "风景照", "其他")
            and all(type(ai.get(k)) is int for k in ("people", "subjects", "faces", "bodies"))
            and ai["people"] == ai["faces"] == ai["bodies"] == 1 and ai["subjects"] in (0, 1))


def _landmarks(image, detector):
    """Decode YuNet detections. Use a lower threshold to reject extra faces than to accept the
    main subject.
    """
    pixels, (dx, dy, width, height) = letterbox(image, 640)
    heads = detector.run(_HEADS, {"input": pixels[:, :, ::-1].transpose(2, 0, 1)[None]})
    batches = []
    for i, stride in enumerate(_STRIDES):
        scores = np.sqrt(np.clip(heads[i] * heads[i + 3], 0, 1))[0, :, 0]
        indices = np.flatnonzero(scores >= .72)
        if not indices.size:
            continue
        y, x = np.divmod(indices, 640 // stride)
        grid = np.column_stack((x, y))
        boxes = heads[i + 6][0, indices]
        centers = (grid + boxes[:, :2]) * stride
        radius = np.exp(boxes[:, 2:]) * stride / 2
        points = (grid[:, None] + heads[i + 9][0, indices].reshape(-1, 5, 2)) * stride
        batches.append(np.column_stack((centers - radius, centers + radius,
                                        scores[indices], points.reshape(-1, 10))))
    if not batches:
        return None
    data = np.concatenate(batches)
    best = np.argmax(data[:, 4])
    if data[best, 4] < .88 or not np.isfinite(data).all():
        return None
    # Overlapping boxes usually describe one face. Reject a separate detection.
    areas = (data[:, 2] - data[:, 0]) * (data[:, 3] - data[:, 1])
    lo = np.maximum(data[best, :2], data[:, :2])
    hi = np.minimum(data[best, 2:4], data[:, 2:4])
    intersection = np.maximum(0, hi - lo).prod(axis=1)
    if np.any(intersection < .35 * (areas + areas[best] - intersection)):
        return None
    points = (data[best, 5:].reshape(5, 2) - [dx, dy]) / [width, height]
    if (points < 0).any() or (points > 1).any():
        return None
    return points * image.size


def _aligned(image, points, reference):
    """Fit a similarity transform from template to image, checking pose, scale and detail in key regions."""
    if np.linalg.norm(points[0] - points[1]) < (18 if reference else 14):
        return None
    # Express scale and rotation by complex multiplication to prevent reflection, shear or uneven
    # scaling.
    # 用复数乘法表达缩放和旋转，避免反射、剪切或非等比拉伸。
    target = _TARGET[:, 0] + 1j * _TARGET[:, 1]
    source = points[:, 0] + 1j * points[:, 1]
    base = target - target.mean()
    scale = np.vdot(base, source - source.mean()) / np.vdot(base, base)
    bias = source.mean() - target.mean() * scale
    if abs(scale) < .3 or abs(np.angle(scale)) > .65:
        return None
    if np.max(np.abs((source - bias) / scale - target)) > (6 if reference else 8):
        return None
    params = (scale.real, -scale.imag, bias.real, scale.imag, scale.real, bias.imag)
    crop = image.transform((112, 112), Image.Transform.AFFINE, params, Image.Resampling.BILINEAR)
    gray = np.asarray(crop.convert("L"), dtype=np.float32)
    core = gray[32:103, 24:88]
    lap = (core[:-2, 1:-1] + core[2:, 1:-1] + core[1:-1, :-2] + core[1:-1, 2:]
           - 4 * core[1:-1, 1:-1])
    if core.std() < 18 or lap.var() < (32 if reference else 20):
        return None
    # Check eye and mouth detail separately because detection confidence misses sunglasses, occlusion
    # and overexposure.
    for y, x in ((52, 38), (52, 74), (92, 56)):
        region = gray[y - 7:y + 7, x - 10:x + 10]
        if region.std() < 10 or np.mean((region < 15) | (region > 245)) > .35:
            return None
    return crop


def _feature(crop, model):
    pixels = np.asarray(crop, dtype=np.float32).transpose(2, 0, 1)[None]
    values = model.run(None, {model.get_inputs()[0].name: pixels})[0].reshape(-1)
    norm = np.linalg.norm(values)
    if values.size != 128 or not np.isfinite(norm) or norm <= 0:
        return None
    return values / norm


def _consensus(vectors, days):
    """Require a clear majority of direct neighbors. Give each date one vote so bursts cannot
    dominate.

    只接纳有明确多数优势的直接邻居。每个日期的权重为一，防连拍盖过其他日期。
    """
    _, groups, counts = np.unique(days, return_inverse=True, return_counts=True)
    weight = 1 / counts[groups]
    similarity = vectors @ vectors.T
    near = similarity >= .45
    support = near @ weight
    anchor = support.argmax()
    # Another frequent subject dissimilar to the main reference makes the match ambiguous.
    other = support[similarity[anchor] < .30].max(initial=0)
    if support[anchor] - other < .15 * counts.size:
        return np.array([], dtype=int)
    # Prevent one sample from bridging two people. Exclude the dates of the candidate and central
    # sample.
    # Each reference must still win a weighted majority covering at least three dates.
    direct = np.flatnonzero(near[anchor])
    reliable = []
    for i in direct:
        others = direct[(groups[direct] != groups[i]) & (groups[direct] != groups[anchor])]
        if (weight[others[near[i, others]]].sum() > .5 * weight[others].sum()
                and len(set(groups[direct[near[i, direct]]])) >= 3):
            reliable.append(i)
    if (len(reliable) < 5 or len(set(groups[reliable])) < 4
            or weight[reliable].sum() < .55 * counts.size):
        return np.array([], dtype=int)
    return np.array(reliable)


def _support(query, vectors, days):
    """Return cosine similarity to the day-balanced centroid only after checking consistency across dates."""
    if len(set(days)) < 2:
        return None
    _, groups, counts = np.unique(days, return_inverse=True, return_counts=True)
    scores = vectors @ query
    if len(set(groups[scores >= .50])) < 2:
        return None
    center = (1 / counts[groups]) @ vectors
    length = np.linalg.norm(center)
    if (length > 0 and center @ query >= .56 * length
            and np.median(np.bincount(groups, weights=scores) / counts) >= .39):
        return float((center @ query) / length)
    return None


def _consistent(query, vectors, days):
    return _support(query, vectors, days) is not None


class OwnMatch:
    """The caller limits references to the phone Camera. Add samples, call prepare, then match each image."""

    def __init__(self, models: Path, threads=2):
        models = Path(models)
        for name, digest in (("yunet.onnx", RUNTIME["yunet.onnx"][1]), ("sface.onnx", SFACE)):
            if not verified(models / name, digest):
                raise RuntimeError(f"缺少模型或校验不符 {name}")
        self._face = session(models / "yunet.onnx", threads)
        self._model = session(models / "sface.onnx", threads)
        self._samples = {}
        self._strength = {}
        self._counts = Counter()
        self._keys = self._days = self._vectors = None
        self._report = None

    def _extract(self, image, reference):
        if image.mode != "RGB":
            image = image.convert("RGB")
        points = _landmarks(image, self._face)
        if points is None:
            return None
        crop = _aligned(image, points, reference)
        return None if crop is None else _feature(crop, self._model)

    def add_reference(self, key: str, image: Image.Image, taken: str, ai: dict) -> bool:
        """Use clear, dated, deduplicated solo shots only. Accept up to four per day, preferably
        the best first.
        """
        if self._face is None or self._report is not None:
            raise RuntimeError("本轮参考已关闭")
        day = _day(taken)
        if (not day or not key or key in self._samples or self._counts[day] >= 4
                or len(self._samples) >= 1024 or not _solo(ai)):
            return False
        vector = self._extract(image, True)
        if vector is None:
            return False
        self._samples[key] = (day, vector)
        self._counts[day] += 1
        return True

    def _clear_samples(self):
        for _, vector in self._samples.values():
            vector.fill(0)
        self._samples.clear()
        self._counts.clear()

    def prepare(self) -> dict:
        """Report only counts and availability. Discard rejected references and never reuse
        candidates as references.
        """
        if self._face is None:
            raise RuntimeError("本轮参考已关闭")
        if self._report is not None:
            return self._report.copy()
        n, days = len(self._samples), len(self._counts)
        support = 0
        if n >= 5 and days >= 4:
            dates, features = zip(*self._samples.values())
            vectors = np.stack(features)
            try:
                selected = _consensus(vectors, dates)
                support = len(selected)
                if support:
                    self._days = np.asarray(dates)[selected]
                    self._keys = np.asarray(list(self._samples))[selected]
                    self._vectors = vectors[selected]
            finally:
                vectors.fill(0)
        self._clear_samples()
        self._report = {"ready": support > 0, "samples": n, "days": days, "support": support}
        return self._report.copy()

    def match(self, key: str, image: Image.Image, taken: str, ai: dict, *, rechecked=False) -> dict:
        """Suggest reversible matches for solo travel photos that passed scene review. Do not
        infer identity.
        """
        if self._vectors is None:
            return {"match": False, "reason": "跨日参考不足或主要人物不明确"}
        if not key or not (travel_candidate(ai) if rechecked else _solo(ai)):
            return {"match": False, "reason": "单人信息不明确"}
        query = self._extract(image, False)
        if query is None:
            return {"match": False, "reason": "人脸不清晰、疑似遮挡或人数不明确"}
        try:
            # Never use the candidate or same-day bursts as evidence for its own match.
            # 不能用候选本身或同日连拍为它作证。
            keep = (self._days != _day(taken)) & (self._keys != key)
            support = _support(query, self._vectors[keep], self._days[keep])
            if support is not None:
                if rechecked:
                    self._strength[key] = support
                return {"match": True, "reason": "与手机 Camera 多日常见人物相似，待核对"}
            return {"match": False, "reason": "与跨日参考的相似度不足"}
        finally:
            query.fill(0)

    def ordered(self, keys):
        """Rank only the supplied digests by similarity. Do not write scores, dates or features."""
        return sorted((k for k in keys if k in self._strength),key=lambda k:-self._strength[k])

    def close(self):
        self._clear_samples()
        self._strength.clear()
        if self._vectors is not None:
            self._vectors.fill(0)
        self._keys = self._days = self._vectors = self._report = None
        self._face = self._model = None

    def __enter__(self):
        return self

    def __exit__(self, *_):
        self.close()
````

</details>

<details>
<summary><code>m1/personal.py</code></summary>

````python
"""Compare solo photos from a selected local camera folder in memory only after explicit opt-in."""
from collections import Counter
from contextlib import closing
import json
import os
from pathlib import Path

from .ownmatch import OwnMatch, _solo
from .rescreen import snapshot, cache_open, preview, results, rules, token
from .regions import checks


def reference_rows(rows, camera):
    if not camera.is_absolute() or camera.name.casefold() != 'camera' or '..' in camera.parts:
        raise ValueError('需要明确指定本机 Camera 目录')
    prefix = os.path.normcase(os.path.normpath(str(camera))) + os.sep
    return sorted((r for r in rows if r['phone'] and r['taken'] and
        '..' not in Path(r['phone']).parts and os.path.normcase(r['phone']).startswith(prefix)
        and _solo(json.loads(r['ai']))), key=lambda r:(-r['score'],r['id']))


def references(matcher, home, rows, camera, stopped=lambda:False):
    seen_sim, seen_burst = set(),set()
    for r in reference_rows(rows,camera):
        if stopped():
            raise InterruptedError()
        if r['sim'] in seen_sim or r['burst'] in seen_burst:
            continue
        try:
            with preview(home,r['hash']) as im:
                good = matcher.add_reference(r['hash'],im,r['taken'],json.loads(r['ai']))
        except (OSError,ValueError):
            continue
        if good:
            if r['sim'] is not None:
                seen_sim.add(r['sim'])
            if r['burst'] is not None:
                seen_burst.add(r['burst'])
    return matcher.prepare()


def decide(matcher,home,r,scene):
    ident = (r['id'],r['hash'],r['version'],r['ai'])
    if not scene or scene[0] != token(r):
        return None
    _,kind,reason,score = scene
    label = '待确认'
    if kind == 'reject':
        label = r['label'] if r['label'] in ('低质量','多人照','截图','文档','其他') else '其他'
    elif kind == 'landscape':
        label = '风景照'
    elif kind == 'portrait':
        try:
            with preview(home,r['hash']) as im:
                decision = matcher.match(r['hash'],im,r['taken'],json.loads(r['ai']))
        except (OSError,ValueError):
            return None
        if decision['match']:
            label = '单人照'
        reason = decision['reason']
    return (*ident,label,reason,score)


def compare(home,models,camera,stopped=lambda:False):
    rows = snapshot(home)
    with closing(cache_open(home)) as cache:
        revision = rules(models)
        scenes = results(cache,revision)
        vetted = checks(cache,revision)
    with OwnMatch(models) as matcher:
        report = references(matcher,home,rows,camera,stopped)
        print('本机跨日参考',report,flush=True)
        findings = []
        for r in rows:
            if stopped():
                raise InterruptedError()
            scene = scenes.get(r['hash'])
            if scene and scene[1] in ('landscape','portrait'):
                if r['hash'] not in vetted:
                    continue
                if not vetted[r['hash']]:
                    scene = (scene[0],'review','分区复检疑似有人或人数不清',0)
            outcome = decide(matcher,home,r,scene)
            if outcome:
                findings.append(outcome)
    report['pending'] = len(rows)-len(findings)
    print('复筛候选',dict(Counter(d[4] for d in findings)),'待处理',len(rows)-len(findings),flush=True)
    print('单人复核',dict(Counter(d[5] for d in findings if scenes[d[1]][1]=='portrait')),flush=True)
    return findings,report
````

</details>

<details>
<summary><code>m1/preferences.py</code></summary>

````python
"""Calibrate local preferences from manual picks. Save shared coefficients only, without image
vectors or face templates.
"""
from __future__ import annotations
import json
import os
from pathlib import Path
import stat
import tempfile

import numpy as np
from PIL import Image

from .field import CUES, Subjects
from .reader import verify_chain

FILE = 'selection-preferences.json'
_METRICS = ('sharpness','exposure','contrast','framing','clipped')
_WIDTH = len(CUES) + 12 + len(_METRICS)
_SCHEMA = ['clip-vision-512-v1', *sorted(CUES), *_METRICS]


def features(row, s):
    """Use composition, subject and quality only. Exclude paths, years, locations, camera brands
    and selection status.
    """
    ai = row['initial']
    analysis = row['analysis']
    if isinstance(analysis, str):
        analysis = json.loads(analysis)
    metrics = analysis.get('metrics', {})
    scene = max(s[k] for k in ('urban','exhibit','heritage','statue','cave','animal','plant','nature'))
    risk = max(s[k] for k in ('work','food','pet','text','other'))
    human = max(s['back'],s['portrait'])
    people = ai.get('people') or 0
    return [*map(s.get, sorted(CUES)), scene, scene-risk, scene-human, human-s['selfie'],
            human-s['group'], s['text']-s['exhibit'], row['score'], min(2,people),
            min(2,ai.get('faces') or 0), min(2,ai.get('bodies') or 0), ai.get('subjects') or 0,
            max(0,min(3,people-1)), *(metrics.get(k,0) for k in _METRICS)]


def fit(samples):
    """Use explicit manual labels from this pass. Callers should remove unselected variants of the
    same shot first.
    """
    labels = np.array([item[0] for item in samples])
    if (not set(labels) <= {'其他','单人照','风景照'} or
            any((labels == label).sum() < 10 for label in ('其他','单人照','风景照'))):
        raise ValueError('需要足够的三类人工选择')
    visual = np.asarray([item[1] for item in samples], dtype=np.float64)
    attrs = np.asarray([item[2] for item in samples], dtype=np.float64)
    if visual.shape != (len(samples),512) or attrs.shape != (len(samples),_WIDTH):
        raise ValueError('偏好样本格式不正确')
    if (not np.isfinite(attrs).all() or not np.isfinite(visual).all()
            or not np.allclose(np.linalg.norm(visual,axis=1),1,atol=.002)):
        raise ValueError('偏好样本无效')
    # Score landscapes and people separately. Solo framing neither identifies a person nor lowers
    # scores for empty landscapes.
    # 风景和人物分开。单人构图得分不能判断身份，也不能压低无人风景的评分。
    result = {'schema':_SCHEMA}
    for key, label in [('scenery','风景照'),('portrait','单人照')]:
        use = labels != '单人照' if key == 'scenery' else np.ones(len(samples),bool)
        a = attrs[use]
        y = (labels[use] == label).astype(float)
        mu, sd = a.mean(axis=0), a.std(axis=0).clip(.01,None)
        z = np.column_stack((visual[use], .06*np.clip((a-mu)/sd,-3,3)))
        centered = z-z.mean(axis=0)
        w = np.linalg.solve(centered.T@centered+np.eye(z.shape[1]), centered.T@(y-y.mean()))
        result[key] = dict(center=mu.tolist(),scale=sd.tolist(),weights=w.tolist(),
                           intercept=float(y.mean()-z.mean(axis=0)@w))
    return result


def _parameters(profile):
    if profile.keys() != {'schema','scenery','portrait'} or profile['schema'] != _SCHEMA:
        raise ValueError('偏好记录不兼容')
    for key in ('scenery','portrait'):
        data = profile[key]
        params = [np.asarray(data[k],dtype=float) for k in ('center','scale','weights','intercept')]
        if (any(x.shape!=shape or not np.isfinite(x).all() for x,shape in
                zip(params,[(_WIDTH,),(_WIDTH,),(_WIDTH+512,),()])) or np.min(params[1]) < .01):
            raise ValueError('偏好记录无效')
        yield params


def save(home, profile):
    list(_parameters(profile))
    verify_chain(home)
    raw = json.dumps(profile,ensure_ascii=False,allow_nan=False,separators=(',',':')).encode()
    path = home/FILE
    if path.exists() or path.is_symlink():
        raise FileExistsError('请先保留原有偏好记录')
    with tempfile.NamedTemporaryFile(dir=home,delete=False,suffix='.tmp') as f:
        try:
            f.write(raw)
            f.close()
            os.rename(f.name,path)
        finally:
            if not f.closed:
                f.close()
            Path(f.name).unlink(missing_ok=True)


def load(home, models):
    path = home/FILE
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        return None
    if not stat.S_ISREG(info.st_mode) or not 0 < info.st_size <= 256000:
        raise ValueError('请检查本机偏好记录')
    try:
        with path.open('rb') as f:
            data = json.loads(f.read(info.st_size+1))
        return Predictor(data,models)
    except (ValueError,TypeError,AttributeError,KeyError,RecursionError,OverflowError):
        raise ValueError('请检查本机偏好记录') from None


class Predictor:
    def __init__(self, profile, models):
        self.params = list(_parameters(profile))
        self.models = models
        self.net = None

    def score(self, visual, attrs):
        values = []
        for mu,sd,w,b in self.params:
            z = np.concatenate((visual, .06*np.clip((attrs-mu)/sd,-3,3)))
            values.append(float(z@w+b))
        return tuple(values)

    def assess(self, row, s, home):
        if self.net is None:
            self.net = Subjects(self.models)
        path = home/'thumbs'/(row['hash']+'.jpg')
        try:
            if verify_chain(path).st_size > 12000000:
                return
            with Image.open(path) as im:
                if im.format != 'JPEG' or max(im.size)>4096:
                    return
                with im.convert('RGB') as rgb:
                    vec = self.net.vector(rgb)
        except (OSError,ValueError):
            return
        scene,solo = self.score(vec,features(row,s))
        row.update(tailored=True,embedding=vec,taste=scene,solo_hint=solo)


def scenery(row, s, verdict):
    """Use preferences only for borderline decisions and review routing. Hard limits on work,
    selfies, groups and years prevail.
    """
    if not row.get('tailored') or row.get('manual') or row.get('manual_pick') is not None:
        return verdict
    if row.get('limit') or row.get('camera_version') or row.get('front'):
        return verdict
    kind,reason,_ = verdict
    taste = row['taste']
    ai = row['initial']
    cloud = row.get('cloud_only')
    if kind == '风景照':
        if row['solo_hint'] >= .34 and any(ai.get(k) for k in ('faces','people','bodies')):
            return '待确认','偏好复核 · 人物可能是旅行主体，请核对是否本人',0
        if (taste < (.26 if cloud else .18) and row['solo_hint'] < .22
                and not any(ai.get(k) for k in ('people','faces','bodies'))):
            return '其他','偏好过滤 · 构图更接近日常杂拍或画面主体受遮挡',0
        if taste < (.46 if cloud else .30):
            return '待确认','偏好复核 · 风景主体或构图与保留样本差异较大',0
    elif (kind == '其他' and taste >= .76 and row['solo_hint'] < .20
          and reason.startswith('网盘精筛 · 旅行主体') and row['score']>=78
          and not any(ai.get(k) for k in ('people','faces','bodies'))
          and not {'文档','截图'} & {ai.get('label'),ai.get('scene')}):
        scene = max(s[k] for k in ('nature','urban','heritage','cave','plant','animal','exhibit','statue'))
        if scene>=max(260,max(s[k] for k in ('work','text','food','pet','other','selfie','group'))+24):
            return '风景照','偏好入选 · 构图与本人保留的旅行风景相符',row['score']
    return verdict
````

</details>

<details>
<summary><code>m1/ranking.py</code></summary>

````python
"""Curate from in-memory pixels alone, without reading original files, source locations or identity data."""
import base64
import binascii
import math

import numpy as np
from PIL import Image

VERSION = "1.0"
MAX_DISTANCE = 7
MIN_PICK_SCORE = 63
_TRAVEL = ("风景照", "单人照")
_NON_TRAVEL = ("文档", "截图", "多人照", "其他")
_SMOOTH = Image.Resampling.LANCZOS

# Compute only the required 8×8 low-frequency coefficients of the normalized DCT-II.
_DCT = np.cos((np.arange(32) + .5) * np.arange(8)[:, None] * (np.pi / 32)) / 4
_DCT[0] /= math.sqrt(2)


def _grid(im, n):
    return np.asarray(im.resize((n, n), _SMOOTH), dtype=np.uint8)


def _descriptor(rgb, gray):
    values = _DCT @ _grid(gray, 32) @ _DCT.T
    ac = values.ravel()[1:]  # Ignore brightness offsets when retrieving candidates.
    # Compression can flip signs of many near-zero coefficients in smooth skies and regular patterns.
    threshold = max(1.5, float(np.median(abs(ac))) * .15)
    bits = np.packbits(np.r_[False, ac > threshold])
    # Retain in the private index for local checks only. Never log, upload or expose through the UI.
    cells = _grid(gray, 24).tobytes() + _grid(rgb, 6).tobytes()
    return bits.tobytes().hex(), base64.b64encode(cells).decode("ascii")


def _read_cells(data):
    raw = base64.b64decode(data["signature"], validate=True)
    if len(raw) != 24 * 24 + 6 * 6 * 3:
        raise ValueError("无效的相似度签名")
    return np.frombuffer(raw, dtype=np.uint8).astype(np.float32)


def similar(a, b):
    """Return approximate matches only. Keep both records and use file hashes to test exact
    equality.

    只提供近似候选。必须保留两条记录，内容相同另由源文件哈希判断。
    """
    try:
        if a["version"] != VERSION or b["version"] != VERSION:
            return False
        if len(a["phash"]) != 16 or len(b["phash"]) != 16:
            return False
        distance = (int(a["phash"], 16) ^ int(b["phash"], 16)).bit_count()
        if distance > MAX_DISTANCE:
            return False
        # Allow slight integer scaling differences and reject obvious crops.
        if not (0 < min(a["aspect"], b["aspect"]) and
                max(a["aspect"], b["aspect"]) <= 1.025 * min(a["aspect"], b["aspect"])):
            return False
        count_changed = a["subjects"] != b["subjects"]
        x, y = _read_cells(a), _read_cells(b)
    except (KeyError, ValueError, TypeError, binascii.Error):
        return False

    # Similar distributions alone cannot group low-information images such as black frames or blank
    # pages.
    # 低信息画面（如全黑帧或纯白页面）不能仅凭分布相近分为一组。
    if min(x[:576].std(), y[:576].std()) < 5:
        return False
    delta = abs(x - y)
    luma, rgb = delta[:576], delta[576:]
    # Check color, global structure and local regions of concentrated change.
    if rgb.mean() > 6 or rgb.max() > 30 or luma.mean() > 4.5 or luma.max() > 43:
        return False
    block = luma.reshape(8, 3, 8, 3).mean(axis=(1, 3))
    if count_changed:
        # Scaling or compression can hide people or merge boxes. Then accept only nearly identical
        # frames.
        # 缩放、压缩可能导致人体漏检或框重叠。此时仅放行近乎同一画面的版本。
        return bool(distance <= 3 and rgb.mean() <= 2.25 and rgb.max() <= 10 and
                    luma.mean() <= 1.75 and luma.max() <= 16 and block.max() <= 5.5)
    return bool(block.max() <= 15)


def _bounded(x):
    return max(0., min(1., float(x)))


def _measure(gray):
    # Score at one scale to limit bias from resolution, cropping and sharpening.
    w, h = gray.size
    ratio = min(1., 320 / max(w, h))
    size = (max(1, round(w * ratio)), max(1, round(h * ratio)))
    im = gray.resize(size, _SMOOTH) if size != (w, h) else gray
    a = np.asarray(im, dtype=np.float32)
    dark = float(np.mean(a <= 5))
    light = float(np.mean(a >= 250))
    contrast = float(a.std())
    sharpness = framing = 0.
    blur = False
    if min(size) >= 10:
        # Measure gradients and the Laplacian inside the image. Cap the benefit of widespread high-
        # frequency noise.
        inner = a[1:-1, 1:-1]
        left, right = a[1:-1, :-2], a[1:-1, 2:]
        top, bottom = a[:-2, 1:-1], a[2:, 1:-1]
        edge = abs(right - left) + abs(top - bottom)
        lap = float((left + right + top + bottom - 4 * inner).var())
        texture = float(edge.mean())
        blur = lap < 2.1 and texture < 7.5
        sharpness = .72 * _bounded(math.log1p(lap) / 5.9) + .28 * _bounded(texture / 27)
        # Check only for detail concentrated at the edges to avoid rejecting unusual compositions on
        # aesthetic grounds.
        py, px = max(1, size[1] // 10), max(1, size[0] // 10)
        interior = float(edge[py:-py, px:-px].mean())
        framing = _bounded(interior / max(texture, .5))
    exposure = _bounded(1 - 1.7 * dark - 2.1 * light)
    tones = _bounded(contrast / 52)
    detail = _bounded(min(w, h) / 180)
    quality = round(100 * (.36 * sharpness + .24 * exposure + .18 * tones +
                           .12 * framing + .10 * detail))
    issue = ""
    if max(w, h) < 100 or min(w, h) < 50:
        issue = "可用像素过少"
    elif light > .88:
        issue = "大面积高光溢出"
    elif dark > .93:
        issue = "大面积暗部失去细节"
    elif contrast < 5.5:
        issue = "明暗变化过少"
    elif blur:
        issue = "细节很少，可能失焦"
    return {
        "sharpness": round(100 * sharpness),
        "exposure": round(100 * exposure),
        "contrast": round(100 * tones),
        "framing": round(100 * framing),
        "clipped": round(light + dark, 4),
    }, quality, issue


def _decision(p, issue):
    label, scene = p.get("label"), p.get("scene")
    subjects = int(p.get("subjects", 0))
    people = int(p.get("people", 0))
    if label in _NON_TRAVEL:
        return label, {
            "文档": "画面以文档或文字资料为主",
            "截图": "画面疑似应用或屏幕截图",
            "多人照": "检测到多名主体或群体场景",
            "其他": "画面可能以日常物品为主",
        }[label]
    if subjects >= 2:
        if label == "待确认":
            return "待确认", "可能有多名主体或检测框重叠，请复核"
        return "多人照", "检测到多名主要人物"
    if issue:
        return "低质量", issue
    if label not in _TRAVEL:
        return "待确认", "场景与人物检测结果不足以确定分类"
    if scene not in _TRAVEL:
        return "待确认", "人物或风景判断与画面内容存在分歧"
    similarity, margin = p.get("similarity", 0), p.get("margin", 0)
    if not (similarity >= .21 and margin >= (.012 if label == "风景照" else .005)):
        return "待确认", "画面类型区分度不足"
    if label == "风景照":
        if subjects != 0 or scene != "风景照" or people > 3:
            return "待确认", "需核对人物是否为画面主体"
        return label, "以环境为主，人物占比较小" if people else "自然或人文景观为主"
    if subjects != 1 or people > 4 or not (p.get("bodies") or p.get("faces")):
        return "待确认", "无法可靠确认单一人物主体"
    if not p.get("faces"):
        return label, "检测到单一人体主体，可保留背影或侧身"
    if scene == "风景照":
        return label, "风景中有一名主要人物"
    return label, "检测到一名主要人物"


def analyze(image, prediction):
    """image is an EXIF-corrected RGB preview. prediction comes from vision.Classifier."""
    rgb = image if image.mode == "RGB" else image.convert("RGB")
    gray = rgb.convert("L")
    phash, signature = _descriptor(rgb, gray)
    metrics, score, issue = _measure(gray)
    label, reason = _decision(prediction, issue)
    pick = label in _TRAVEL and score >= MIN_PICK_SCORE and metrics["clipped"] < .46
    if label in _TRAVEL:
        if metrics["clipped"] >= .46:
            reason += "，明暗损失较多"
        elif not pick:
            reason += "，细节或画质评分偏低"
        elif metrics["sharpness"] >= 70 and metrics["exposure"] >= 80:
            reason += "，清晰且曝光均衡"
        else:
            reason += "，画质达到推荐条件"
    return {
        "version": VERSION, "label": label, "score": score, "pick": pick,
        "reason": reason, "phash": phash, "signature": signature,
        "aspect": round(rgb.width / rgb.height, 6),
        "subjects": int(prediction.get("subjects", 0)), "metrics": metrics,
    }
````

</details>

<details>
<summary><code>m1/regions.py</code></summary>

````python
# Recheck small figures. Cache only the need for manual review, excluding locations and faces.
"""复查小人物。缓存仅保留是否需要人工复核，不保留位置和人脸。"""
from contextlib import closing
import time

from .rescreen import cache_open, results, rules, preview
from vision.detection import faces,people
from vision.model_files import RUNTIME,session,verified


def same_body(full,local,rect):
    """Compare visible body areas within regions. Nearby centers alone are insufficient.

    比较分区中实际可见的人体范围，不能仅因两个中心点接近而放行。
    """
    x,y,w,h=rect
    _,_,left,top,right,bottom=full
    a,b,c,d=max(left,x),max(top,y),min(right,x+w),min(bottom,y+h)
    if a>=c or b>=d or (c-a)*(d-b)<.30*full[0]:
        return False
    _,_,l,t,r,u=local
    l,t,r,u=x+l*w,y+t*h,x+r*w,y+u*h
    area=max(0,min(c,r)-max(a,l))*max(0,min(d,u)-max(b,t))
    return area>0 and area>=.65*((c-a)*(d-b)+(r-l)*(u-t)-area)


def clear_frame(image,body,face,portrait,*,reconcile=False):
    """Check edges with four overlapping crops. They may only veto the full-image decision.

    四块重叠取景复核画面边缘。只可否决全图结论。
    """
    w,h=image.size
    if max(w,h)<480:
        return True
    anchor=None
    if portrait:
        # An independent solo match must still pass. Here exclude only people clearly displaced
        # horizontally.
        heads=faces(image,face)
        if len(heads)!=1:
            return False
        anchor=heads[0][1]
    dw,dh=round(.63*w),round(.63*h)
    for x,y in ((0,0),(w-dw,0),(0,h-dh),(w-dw,h-dh)):
        with image.crop((x,y,x+dw,y+dh)) as region:
            for detect,net in ((people,body),(faces,face)):
                seen=detect(region,net)
                if len(seen)>1 or (seen and not portrait):
                    return False
                if seen and abs((x+seen[0][1]*dw)/w-anchor)>.22:
                    if reconcile and portrait and detect is people:
                        full=people(image,body,bounds=True)
                        local=people(region,body,bounds=True)
                        if (len(full)==len(local)==1 and full[0][2]<=anchor<=full[0][4]
                                and same_body(full[0],local[0],(x/w,y/h,dw/w,dh/h))):
                            continue
                    return False
    return True


def checks(cache,revision):
    cache.execute("""CREATE TABLE IF NOT EXISTS regions(
        digest TEXT PRIMARY KEY, revision TEXT NOT NULL, clear INTEGER NOT NULL)""")
    return dict(cache.execute("SELECT digest,clear FROM regions WHERE revision=?",('v1/'+revision,)))


def scan_regions(home,models,follow=0,stopped=lambda:False):
    revision=rules(models)
    for name in ('nanodet.onnx','yunet.onnx'):
        if not verified(models/name,RUNTIME[name][1]):
            raise ValueError('人员检测模型校验失败')
    body=session(models/'nanodet.onnx',2)
    face=session(models/'yunet.onnx',2)
    until=time.monotonic()+follow
    with closing(cache_open(home)) as cache:
        while True:
            old=checks(cache,revision)
            pending=[(key,value[1]) for key,value in results(cache,revision).items()
                     if value[1] in ('landscape','portrait') and key not in old]
            if pending:
                print('分区复核',len(pending),flush=True)
            for n,(key,kind) in enumerate(pending,1):
                if stopped():
                    return
                try:
                    with preview(home,key) as im:
                        clear=clear_frame(im,body,face,kind=='portrait')
                except (OSError,ValueError):
                    continue
                cache.execute("REPLACE INTO regions VALUES (?,?,?)",(key,'v1/'+revision,int(clear)))
                if n%16==0:
                    cache.commit()
                if n%200==0:
                    print('本轮已分区复核',n,flush=True)
            cache.commit()
            if pending:
                counts=checks(cache,revision)
                print('已复核',len(counts),'可能另有路人或人数不清',len(counts)-sum(counts.values()),flush=True)
            if stopped() or time.monotonic()>=until:
                break
            if len(pending)<20:
                time.sleep(12)


if __name__=='__main__':
    from pathlib import Path
    import argparse
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument('home',type=Path)
    parser.add_argument('--follow',type=int,default=0)
    args=parser.parse_args()
    scan_regions(args.home.absolute(),Path(__file__).resolve().parents[1]/'.models',args.follow)
````

</details>

<details>
<summary><code>m1/rescreen.py</code></summary>

````python
"""Read-only inputs and nonbiometric scene cache for a second selection pass over local M1 previews."""
from contextlib import closing, contextmanager
from contextvars import ContextVar
import io
import hashlib
import json
from pathlib import Path
import re
import sqlite3
import time

from PIL import Image
from .reader import Reader, verify_chain
from . import reference_store

_fallback = ContextVar('curation_reader',default=None)


@contextmanager
def local_previews(home,stopped=lambda:False,*,include_imports=False):
    """Decode an available registered original on demand only if the preview is missing and the
    digest matches.
    """
    with closing(connect(home)) as db, Reader(stopped) as reader, reference_store.open_store(home) as archive:
        active = _fallback.set((db,reader,include_imports,archive))
        try:
            yield
        finally:
            _fallback.reset(active)


def connect(home, write=False):
    path = home / 'travel.sqlite3'
    verify_chain(path)
    conn = sqlite3.connect(path.as_uri() + ('?mode=rw' if write else '?mode=ro'),
                           uri=True, timeout=15)
    conn.row_factory = sqlite3.Row
    conn.execute('PRAGMA trusted_schema=OFF')
    if not write:
        conn.execute('PRAGMA query_only=ON')
    if conn.execute('PRAGMA user_version').fetchone()[0] != 2:
        conn.close()
        raise ValueError('仅兼容照片库 v2')
    if not write:
        try:
            reference_store.bind_reference_rows(conn, home)
        except Exception:
            conn.close()
            raise
    return conn


def snapshot(home):
    # A year in the filename affects processing order only. Never filter cloud sources by folder name
    # or year.
    with closing(connect(home)) as db:
        return db.execute("""SELECT p.id,p.hash,p.ai,p.taken,p.label,p.score,p.sim,p.burst,
             p.version, max(CASE WHEN s.kind='phone' AND l.state='可用' THEN l.locator END) AS phone,
             max(s.kind='phone') AS camera_source,max(s.kind='cloud') AS cloud,
             max(substr(p.taken,1,4) IN ('2015','2016','2017') OR
                 l.name GLOB '*201[567]*') AS priority
          FROM photos p JOIN locations l ON p.id=l.pid JOIN sources s ON l.sid=s.id
          WHERE s.kind IN ('phone','cloud')
          GROUP BY p.id ORDER BY priority DESC,cloud DESC,p.id""").fetchall()


def preview(home, digest):
    if not re.fullmatch('[a-f0-9]{64}', digest):
        raise ValueError('无效的预览标识')
    fallback = _fallback.get()
    if fallback and fallback[3] is not None and digest in fallback[3].members:
        return fallback[3].image(digest)
    path = home / 'preview' / (digest + '.jpg')
    try:
        if verify_chain(path).st_size > 12 * 1024**2:
            raise ValueError('预览过大')
    except FileNotFoundError:
        if not fallback:
            with reference_store.open_store(home) as archive:
                if archive is not None and digest in archive.members:
                    return archive.image(digest)
            raise
        db,reader,include_imports,_ = fallback
        candidates = db.execute("""SELECT l.path FROM locations l JOIN photos p ON l.pid=p.id
            JOIN sources s ON s.id=l.sid WHERE p.hash=? AND
            (s.kind IN ('cloud','phone') OR (? AND s.kind IN ('folder','files')))
            AND l.state='可用' AND s.state!='离线' ORDER BY s.kind""",(digest,include_imports)).fetchall()
        if include_imports and (home.parent/'m9'/'profile.json').is_file():
            from m7.vault import original
            managed = original(home.parent, digest)
            if managed:
                candidates.insert(0,(str(managed),))
        for row in candidates:
            try:
                _,data,_ = reader.ask('preview',(row[0],digest,False),timeout=25)
                path = io.BytesIO(data)
                break
            except OSError:
                continue
        else:
            raise
    with Image.open(path, formats=['JPEG']) as im:
        if im.width * im.height > 4096**2:
            raise ValueError('预览尺寸异常')
        return im.convert('RGB')


def token(row):
    return hashlib.sha256((row['version'] + '\n' + row['ai']).encode()).hexdigest()


def cache_open(home):
    path = home / 'scenes.sqlite3'
    verify_chain(home)
    if path.exists() or path.is_symlink():
        verify_chain(path)
    cache = sqlite3.connect(path,timeout=15)
    cache.execute('PRAGMA trusted_schema=OFF')
    cache.execute("""CREATE TABLE IF NOT EXISTS scenes(
        digest TEXT PRIMARY KEY, input TEXT NOT NULL, rules TEXT NOT NULL,
        kind TEXT NOT NULL, reason TEXT NOT NULL, score INTEGER NOT NULL)""")
    return cache


def rules(models):
    h = hashlib.sha256()
    # Normalize Windows and Git line endings. Separate code and shared vectors with a blank line for
    # legacy cache compatibility.
    source = Path(__file__).with_name('scenic.py').read_text(encoding='utf8')
    h.update(source.rstrip().encode('utf8') + b'\n\n')
    h.update((models / 'scenic.npz').read_bytes())
    return h.hexdigest()


def results(cache, revision):
    return {r[0]:r[1:] for r in cache.execute(
        'SELECT digest,input,kind,reason,score FROM scenes WHERE rules=?', (revision,))}


def analyze(home, models, follow=0, stopped=lambda:False):
    from .scenic import Scenic, _initial
    revision = rules(models)
    engine = Scenic(models, threads=2)
    until = time.monotonic() + follow
    with closing(cache_open(home)) as cache:
        while True:
            old = results(cache,revision)
            rows = snapshot(home)
            pending = [r for r in rows if old.get(r['hash'], ('',))[0] != token(r)]
            if pending:
                print('待复筛',len(pending),'其中优先处理',sum(r['priority'] for r in pending),flush=True)
            missing = 0
            for n,r in enumerate(pending,1):
                if stopped():
                    raise InterruptedError()
                ai = json.loads(r['ai'])
                outcome = _initial(ai)
                if outcome is None:
                    try:
                        with preview(home,r['hash']) as im:
                            outcome = engine.classify(im,ai)
                    except (OSError, ValueError):
                        missing += 1
                        continue
                cache.execute('REPLACE INTO scenes VALUES (?,?,?,?,?,?)',
                              (r['hash'],token(r),revision,outcome['kind'],outcome['reason'],outcome['score']))
                if n % 40 == 0:
                    cache.commit()
                if n % 500 == 0:
                    print('已复筛',n,'预览异常',missing,flush=True)
            cache.commit()
            if pending:
                print('场景累计',dict(cache.execute(
                    'SELECT kind,count(*) FROM scenes WHERE rules=? GROUP BY kind',(revision,))),
                    '本轮未能复核',missing,flush=True)
            if time.monotonic() >= until:
                break
            if len(pending) - missing < 40:
                time.sleep(12)


if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser(description='预计算纯风景和单人风景候选，不启用身份比对')
    parser.add_argument('home',type=Path)
    parser.add_argument('--models',type=Path,default=Path(__file__).resolve().parents[1]/'.models')
    parser.add_argument('--follow',type=int,default=0,help='在指定秒数内继续处理新入库照片')
    args = parser.parse_args()
    analyze(args.home.absolute(),args.models,args.follow)
````

</details>

<details>
<summary><code>m1/scenery_cache.py</code></summary>

````python
# Cache travel framing checks only for candidates with no people detected on the first pass.
"""旅行风景取景复判缓存，仅用于初筛没有检测到人物的候选。"""
from collections import Counter
from contextlib import closing
import json
import sqlite3

from .reader import verify_chain
from .rescreen import connect,local_previews,preview,token
from .travel_scene import nature
from .framing import Evidence

REVISION='travel-view-1'


def eligible(ai):
    return (ai.get('label') in ('风景照','待确认','其他') and
            ai.get('scene') in ('风景照','单人照','其他') and
            all(type(ai.get(k)) is int and ai[k]==0 for k in ('subjects','people','faces','bodies')))


def open_cache(home):
    path=home/'travel_views.sqlite3'
    verify_chain(home)
    if path.is_symlink() or path.exists():
        verify_chain(path)
    db=sqlite3.connect(path,timeout=12)
    db.execute('pragma trusted_schema=off')
    db.execute("""CREATE TABLE IF NOT EXISTS travel_views(
              digest TEXT PRIMARY KEY,input TEXT NOT NULL,rule TEXT NOT NULL,
              kind TEXT NOT NULL,reason TEXT NOT NULL,quality INTEGER NOT NULL)""")
    return db


def classify(db,home,model,row,ai):
    key=(row['hash'],token(row),REVISION)
    result=db.execute("SELECT kind,reason,quality FROM travel_views WHERE digest=? AND input=? AND rule=?",key).fetchone()
    if result is None:
        with preview(home,row['hash']) as im:
            result=nature(model(),im,ai)
        with db:
            db.execute('INSERT OR REPLACE INTO travel_views VALUES(?,?,?,?,?,?)',(*key,*result))
    return result


def prepare(home,models):
    model=Evidence(models)
    with closing(connect(home)) as source,closing(open_cache(home)) as cache,local_previews(home,include_imports=True):
        stats=Counter()
        rows=source.execute("""SELECT p.hash,p.ai,p.version,c.kind FROM photos p
              LEFT JOIN curation c ON c.pid=p.id AND c.digest=p.hash AND c.version=p.version
              AND c.original_ai=p.ai ORDER BY p.id""").fetchall()
        for r in rows:
            ai=json.loads(r['ai'])
            if r['kind']=='风景照' or not eligible(ai):
                continue
            try:
                result=classify(cache,home,lambda:model,r,ai)
                stats[result[0]]+=1
            except OSError:
                stats['无法读取']+=1
            if sum(stats.values())%200==0:
                print('已读',sum(stats.values()),dict(stats),flush=True)
        print('旅行景观核对结束',dict(stats),flush=True)


if __name__=='__main__':
    from pathlib import Path
    import argparse,multiprocessing
    multiprocessing.freeze_support()
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument('home',type=Path)
    parser.add_argument('--models',type=Path,required=True)
    args=parser.parse_args()
    prepare(args.home,args.models)
````

</details>

<details>
<summary><code>m1/scenic.py</code></summary>

````python
"""Refine scene and person counts offline. A solo portrait still requires a separate reference match.

离线二次精选。只判断题材和人数，单人风景必须另行确认是否本人。"""
from pathlib import Path

import numpy as np
from PIL import Image, ImageOps

from m1.ranking import _measure
from vision.detection import faces, people
from vision.model_files import RUNTIME, session, verified


# Compare the closest concepts within each group. Scores are relative, and prompts contain no personal
# data.
# 每组只比较与画面最相近的概念，分数不作概率。通用文字不含任何私人照片信息。
PROMPTS = {
    "nature": (
        "a panoramic landscape photograph of a mountain range",
        "a scenic view of snow covered peaks and glaciers",
        "a beautiful landscape photograph of a valley and grassland",
        "a scenic view of a desert and sand dunes",
        "a landscape photo of a lake and the surrounding mountains",
        "a river flowing through a scenic canyon",
        "a scenic photograph of waterfalls in the wilderness",
        "a scenic view of islands and the ocean from the beach",
        "a landscape photograph of a forest or park with trees",
        "a beautiful natural landscape at sunrise or sunset",
        "a cloudscape above mountains in the distance",
        "a landscape photograph of the night sky and stars",
        "a landscape photograph of the countryside and fields",
        "a scenic winding road through mountains",
    ),
    "heritage": (
        "a scenic view of a historic landmark or famous tourist attraction",
        "a travel photograph of a temple or monastery",
        "a travel photograph of an ancient palace or pagoda",
        "a scenic view of a historic chinese village and houses",
        "a scenic photograph of a street in an ancient town",
        "a panoramic travel photo of a city skyline",
        "a beautiful cityscape at night with illuminated buildings",
        "a scenic view of a famous bridge across a river",
        "a scenic photograph of a traditional garden and pavilion",
    ),
    "solo": (
        "one traveler posing against a beautiful landscape",
        "one person with a mountain range in the background",
        "a single person posing in front of a scenic lake or ocean",
        "one tourist posing in front of a historic landmark",
        "a single person posing at a tourist attraction on vacation",
        "a travel selfie with beautiful scenery in the background",
        "one person seen from behind looking at the scenic view",
        "a lone hiker enjoying the mountain scenery",
    ),
    "human": (
        "a photo of a distant person in the landscape",
        "a portrait photograph of one person",
        "a close up photo of a face",
        "a pedestrian walking in the street",
        "a person standing outdoors",
        "a photo of a child playing outside",
        "a hand holding an object in front of the camera",
    ),
    "group": (
        "a group photograph of several people",
        "two people posing for a photo together",
        "a couple posing in front of a scenic view",
        "a group of tourists in a landscape",
        "a busy street with a crowd of people",
        "a group selfie of friends on holiday",
    ),
    "site": (
        "a construction site with cranes scaffolding and concrete",
        "a worksite with construction materials and tools",
        "an unfinished building under construction",
        "workers wearing safety helmets or reflective vests on site",
        "an engineer surveying a construction site",
        "a photo documenting work progress on a building site",
        "a road construction project in the mountains",
        "an unpaved road under construction with heavy machinery",
        "an excavation site with piles of dirt and trenches",
        "an industrial mining site or a quarry",
        "a construction site inside a tunnel",
        "a civil engineering project under construction",
        "a photo documenting pavement cracks or structural damage",
        "a building interior under renovation",
        "a worker in uniform on duty",
    ),
    "equipment": (
        "a close up photograph of machinery or industrial equipment",
        "a workbench with tools and parts",
        "a photograph of industrial pipes valves or electric cables",
        "a photograph of electrical cabinets and wiring",
        "a close up photograph of a measuring instrument",
        "a photo of a surveying instrument on a tripod",
        "a photograph of a factory production line",
        "an outdoor industrial facility with power lines or transmission towers",
        "a power plant or an industrial factory",
        "a photo of a warehouse or storage yard",
        "an excavator truck or bulldozer at work",
        "a photograph of a utility pole or communications tower",
    ),
    "office": (
        "a photo of an office desk and computer at work",
        "a work meeting in a conference room",
        "an office interior with chairs and tables",
        "a photograph of people working indoors",
        "a photograph of a person at work",
        "a business presentation on a projector screen",
        "a classroom training session",
        "a photo of a workplace event or ceremony",
        "a photo of a laboratory or workshop",
    ),
    "record": (
        "a photo of a document or work report",
        "a photograph of a form or spreadsheet",
        "a notebook with handwritten notes",
        "a photo of a technical drawing or blueprint",
        "a picture of a printed map",
        "a page of chinese text",
        "a photo of a receipt invoice or identification card",
        "a close up photograph of a sign with text",
        "a screenshot of a website or computer software",
        "a screenshot of a chat or mobile application",
        "a qr code on a screen",
        "a photograph with a prominent timestamp or location watermark",
        "a promotional poster with text",
    ),
    "daily": (
        "an everyday snapshot of an indoor room and furniture",
        "a close up photo of food or drinks",
        "a dinner party or a meal at a restaurant",
        "a photo of a person at home indoors",
        "a close up of a product or household object",
        "a close up photograph of a pet or an animal",
        "a close up photograph of a flower or a plant",
        "a photograph of a parked vehicle or traffic",
        "a photo of the inside of a car",
        "a photo through a car windshield with a dashboard",
        "a photograph of a parking lot or ordinary residential buildings",
        "a close up photograph of the ground or a wall",
        "a blurry accidental photograph",
        "a cartoon or illustration",
    ),
}
WORDS = tuple(word for group in PROMPTS.values() for word in group)

_EXCLUDE = {
    "site": "疑似工地、施工或现场工作记录",
    "equipment": "疑似设备、工业设施或工具记录",
    "office": "疑似会议、办公室或工作场景",
    "record": "疑似截图、文档、标牌或记录照",
    "daily": "疑似日常、室内或物品特写",
}


def _result(kind, reason, score=0):
    return {"kind": kind, "reason": reason, "score": max(0, min(100, round(score)))}


def _initial(ai):
    """Use prior results only for exclusions and cross-checks. A missing count cannot establish an empty
    scene.

    旧结果只用于否决和交叉核对。人数缺失时不得视为零人。"""
    if not isinstance(ai, dict):
        return _result("review", "缺少初筛信息")
    if ai.get("label") in ("文档", "截图", "多人照", "其他") or ai.get("scene") in (
        "文档", "截图", "多人照"
    ):
        return _result("reject", "初筛提示多人或非风景内容")
    counts = [ai.get(k) for k in ("people", "bodies", "faces", "subjects")]
    if any(type(n) is not int or n < 0 for n in counts):
        return _result("review", "缺少可靠的人数信息")
    if max(counts) > 1:
        return _result("reject", "疑似多人或另有路人")
    if ai.get("label") == "风景照" and ai.get("scene") == "风景照" and not max(counts):
        return None
    if (ai.get("label") == "单人照" and ai.get("scene") in ("单人照", "风景照")
            and ai["subjects"] == ai["people"] == max(ai["faces"], ai["bodies"]) == 1):
        return None
    return _result("review", "初筛题材或人数不明确")


def _assess(scores, portrait, quality):
    """Filter conservatively against the closest counterexample. Return a ranking score, not a
    probability.

    按最接近的反例保守过滤。结果是内部排序分，不是概率。"""
    scenic = max(scores["nature"], scores["heritage"])
    positive = max(scenic, scores["solo"]) if portrait else scenic
    exclude = max(_EXCLUDE, key=scores.get)
    gap = positive - scores[exclude]
    if gap <= .003:
        return _result("reject", _EXCLUDE[exclude])
    if gap < .018:
        return _result("review", _EXCLUDE[exclude] + "，风景依据不足")
    if positive < .22:
        return _result("review", "风景特征不足")
    if portrait:
        if scores["group"] > positive - .012:
            return _result("review", "疑似另有他人")
        if scores["human"] > positive - .008 or (scenic < .197 and scores["solo"] < .25):
            return _result("review", "普通人像或背景风景不明确")
    elif max(scores["human"], scores["group"], scores["solo"]) > scenic - .014:
        return _result("review", "可能含有人物，暂不作纯风景")
    rank = .55 * quality + 25 + min(20, gap * 320)
    if portrait:
        return _result("portrait", "单人风景候选，待确认是否本人", rank)
    return _result("landscape", "风景特征明显，未检测到人物", rank)


class Scenic:
    """Accept an orientation-corrected preview and the first-pass result from vision.Classifier."""

    def __init__(self, models: Path, threads=2):
        models = Path(models)
        for name, (_, digest) in RUNTIME.items():
            if not verified(models / name, digest):
                raise RuntimeError(f"缺少模型或校验不符 {name}")
        with np.load(models / "scenic.npz", allow_pickle=False) as cache:
            self.vectors = cache["vectors"]
            if (cache["words"].tolist() != list(WORDS)
                    or self.vectors.shape != (len(WORDS), 512)
                    or not np.isfinite(self.vectors).all()
                    or not np.allclose(np.linalg.norm(self.vectors, axis=1), 1., atol=.001)):
                raise RuntimeError("风景提示向量不匹配，请离线运行 python -m tools.prepare_scenic")
        self.clip = session(models / "clip-vision.onnx", threads)
        self.body = session(models / "nanodet.onnx", threads)
        self.face = session(models / "yunet.onnx", threads)

    def _scores(self, square):
        pixels = np.asarray(square, dtype=np.float32) / 255
        pixels -= [0.48145466, 0.4578275, 0.40821073]
        pixels /= [0.26862954, 0.26130258, 0.27577711]
        emb = self.clip.run(None, {"pixel_values": pixels.transpose(2, 0, 1)[None]})[0][0]
        norm = np.linalg.norm(emb)
        if not np.isfinite(norm) or norm <= 0:
            raise ValueError("画面向量异常")
        similarities = self.vectors @ (emb / norm)
        scores, start = {}, 0
        for label, texts in PROMPTS.items():
            end = start + len(texts)
            scores[label] = float(similarities[start:end].max())
            start = end
        return scores

    def classify(self, rgb_PIL_image, ai: dict) -> dict:
        initial = _initial(ai)
        if initial:
            return initial
        portrait = ai["label"] == "单人照"
        image = rgb_PIL_image.convert("RGB") if rgb_PIL_image.mode != "RGB" else rgb_PIL_image
        metrics, quality, issue = _measure(image.convert("L"))
        if issue:
            return _result("reject", issue)
        if quality < 50 or metrics["sharpness"] < 25 or metrics["clipped"] > .38:
            return _result("review", "清晰度或曝光不足")
        # Check the full frame for construction, equipment and passersby near the edges. Recheck the
        # subject in the center.
        # 保留完整视野检查边缘施工物、设备和路人，再用中心视野复核主体。
        full = image.resize((224, 224), Image.Resampling.BICUBIC)
        decision = _assess(self._scores(full), portrait, quality)
        if decision["kind"] in ("review", "reject"):
            return decision
        mirrored = ImageOps.mirror(image)
        bodies, heads = people(mirrored, self.body), faces(mirrored, self.face)
        if max(len(bodies), len(heads)) > 1:
            return _result("reject", "复检疑似多人或另有路人")
        if bool(bodies or heads) != portrait:
            return _result("review", "两次检测人数不一致")
        if bodies and heads and abs(bodies[0][1] - heads[0][1]) > .22:
            return _result("review", "人物位置不一致，可能另有他人")
        if image.width != image.height:
            center = ImageOps.fit(image, (224, 224), Image.Resampling.BICUBIC)
            check = _assess(self._scores(center), portrait, quality)
            if check["kind"] != decision["kind"]:
                return check
            decision["score"] = min(decision["score"], check["score"])
        return decision
````

</details>

<details>
<summary><code>m1/travel_check.py</code></summary>

````python
"""Recheck borderline travel photos. Cache only topic scores, quality and regional person counts."""
import json

import numpy as np
from PIL import ImageOps
from vision.detection import faces,people
from .ranking import _measure
from .rescreen import preview,token
from .travel_scene import signals,vectors as travel_vectors
from .framing import FRAMES

PROMPTS={
    'tour':(
        'travel photograph of a scenic skyline of high rise buildings from across the river',
        'a cityscape seen from an observation deck on a trip',
        'road trip scenery through a car window with hills and clouds',
        'a beautiful view out the window of an airplane on a flight',
        'a night view of a city street with shops and neon lights',
        'a travel photo of a city bridge reflected in water',
        'a photo of a historic temple, stone carvings or ancient architecture in china',
        'traditional chinese architecture in a public garden with a pond',
        'a vacation photograph of a statue at a tourist attraction',
        'a sightseeing photograph of a landmark building in a city square',
        'a panoramic mountain landscape or a distant view from a hiking trail',
        'a scenic picture of a lakeshore, beach and waves at sunset',
        'a view of a bay from a boat with islands and the sea in the distance',
        'a travel photograph of the open sea and sky',
        'a beautiful view across a field with villages on a hillside',
        'vacation scenery of a scenic rural road through trees',
        'a scenic travel photo of colorful flowers in a garden or park',
        'a natural landscape photograph of a forest, rocks and a stream',
        'a scenic view of the sunset and clouds in the sky',
        'a winter scene in a park with trees covered with snow',
    ),
    'industrial':(
        'a work progress report photo of an active civil engineering site',
        'a construction inspection photograph showing a concrete foundation and steel rebar',
        'an unfinished building with scaffolding, tower cranes and construction materials',
        'construction work on an unfinished road bridge with piers',
        'a photograph of road excavation, earth moving equipment and a dirt work site',
        'an engineering photo of a trench with pipes or utility cables',
        'a work photograph of equipment, machinery or industrial installations',
        'a construction project safety inspection photo stamped with time and location',
        'a work photo of construction workers wearing safety vests or hard hats',
        'a job site photo of dumped rubble, exposed soil or building debris',
        'a close up work record of damage to a road, retaining wall or concrete',
        'a photo documenting the condition of railway tracks or power lines',
        'a work record photograph of a reservoir construction project or a dam under construction',
        'a photograph of surveying work and a measuring device',
        'a work meeting photo or office training session',
    ),
    'object':(
        'a photo of a shop sign, a business notice or an advertisement',
        'a photo of a map or text on a sign board filling the frame',
        'a photograph of a receipt, a paper document or a computer screen',
        'a promotional graphic with large amounts of chinese text',
        'a close up of a meal, food or drink',
        'a photo inside a home, office or hotel room',
        'a close up of a single everyday object',
        'a routine photograph of a parked car or a license plate',
    )
}
WORDS=tuple(s.lower().replace(',','') for group in PROMPTS.values() for s in group)
REVISION='tour-check-1'
PENDING='风景待核对 · '
ACCEPT='旅行风景复查 · '
STRONG=ACCEPT+'多处景观特征明确，前景不支持工作记录'
FILTER='题材复查排除 · '
WORK='疑似工作记录 · '
CONTEXT=PENDING+'工作与旅行线索接近，请核对现场用途'
LEGACY=PENDING+'旧记录有工作线索'


def build():
    from vision.prepare import encode
    from vision.model_files import BUILD,verified,session,ROOT,MODELS
    path=ROOT/'.ai-temp'
    if not all(verified(path/name,digest) for name,(_,digest) in BUILD.items()):
        raise ValueError('通用文本模型不可用')
    data=json.loads((path/'tokenizer.json').read_text(encoding='utf8'))['model']
    ranks={tuple(p.split()):i for i,p in enumerate(data['merges'])}
    text=session(path/'text_model_quantized.onnx')
    vectors=[]
    for word in WORDS:
        embedding=text.run(['text_embeds'],{'input_ids':encode(word,data['vocab'],ranks)})[0][0]
        vectors.append(embedding/np.linalg.norm(embedding))
    np.savez(MODELS/'travel_check.npz',words=WORDS,vectors=np.array(vectors,dtype=np.float32))


def _scores(model,im):
    if not hasattr(model,'check_vectors'):
        with np.load(model.folder/'travel_check.npz',allow_pickle=False) as data:
            arr=data['vectors']
            if (tuple(data['words'])!=WORDS or arr.shape!=(len(WORDS),512)
                    or not np.isfinite(arr).all() or not np.allclose(np.linalg.norm(arr,axis=1),1,atol=.001)):
                raise ValueError('旅行风光复查提示不匹配')
            model.check_vectors=np.vstack((model.vectors,travel_vectors(model.folder),arr))
    from .travel_scene import THEMES
    values=model.outdoor.score(im,extra=model.check_vectors)
    extra=values.pop('extra')
    pos=0
    for name,group in {**FRAMES,**THEMES,**PROMPTS}.items():
        values[name]=float(extra[pos:pos+len(group)].max())
        pos+=len(group)
    scenic,_,_,person_gap=signals(values)
    return [max(scenic,values['tour']), max(values[k] for k in ('site','equipment','office','industrial')),
            max(values[k] for k in ('object','ordinary','daily','record','avoid')),scenic-person_gap,scenic]


def _people(engine,im,regions=None):
    """Map four overlapping crops and their reflections back to the frame. Retain support and area,
    discarding positions.

    把四块重叠分区与镜像映回整幅。只留下跨取景支持和面积，不保存位置。"""
    w,h=im.size
    dw,dh=round(.63*w),round(.63*h)
    hits=[]
    def add(region,rect,flip=False):
        x,y,width,height=rect
        for k,fn,net in ((0,people,engine.body),(1,faces,engine.face)):
            for area,cx,left,top,right,bottom in fn(region,net,bounds=True):
                center=1-cx if flip else cx
                hits.append((k,area*width*height,x+center*width,y+(top+bottom)*.5*height,rect))
                if regions is not None:
                    regions.append((area*width*height,x+center*width,y+(top+bottom)*.5*height,
                                    (right-left)*width,(bottom-top)*height))
    with ImageOps.mirror(im) as mirror:
        add(mirror,(0,0,1,1),True)
    if max(w,h)>=400:
        for x,y in ((0,0),(w-dw,0),(0,h-dh),(w-dw,h-dh)):
            with im.crop((x,y,x+dw,y+dh)) as tile:
                add(tile,(x/w,y/h,dw/w,dh/h))
    if not hits:
        return [0,0,0,False]
    # Check isolated corner detections against a wider crop.
    with im.crop((0,0,w,round(.9*h))) as wide:
        add(wide,(0,0,1,.9))
    repeat=any(a[4]!=b[4] and a[0]==b[0] and abs(a[2]-b[2])<.06 and abs(a[3]-b[3])<.08
               for i,a in enumerate(hits) for b in hits[:i])
    return [len(hits),max((a[1] for a in hits if not a[0]),default=0),
            max((a[1] for a in hits if a[0]),default=0),repeat]


def measure(model,im):
    w,h=im.size
    metrics,q,issue=_measure(im.convert('L'))
    evidence=[_scores(model,im)]
    for rect in ((.09,.09,.91,.87),(.025,.21,.975,.98)):
        with im.crop(tuple(round(t*n) for t,n in zip(rect,(w,h,w,h)))) as crop:
            evidence.append(_scores(model,crop))
    return dict(views=evidence,people=_people(model.engine,im),q=int(q),bad=bool(issue),
                clipped=float(metrics['clipped']),contrast=float(metrics['contrast']),size=max(w,h))


def details(cache,home,model,row):
    cache.execute("""CREATE TABLE IF NOT EXISTS landscape_check(
        digest TEXT PRIMARY KEY,input TEXT NOT NULL,rule TEXT NOT NULL,evidence TEXT NOT NULL)""")
    key=row['hash'],token(row),REVISION
    stored=cache.execute("SELECT evidence FROM landscape_check WHERE digest=? AND input=? AND rule=?",key).fetchone()
    if stored:
        return json.loads(stored[0])
    with preview(home,row['hash']) as im:
        value=measure(model(),im)
    with cache:
        cache.execute('INSERT OR REPLACE INTO landscape_check VALUES(?,?,?,?)',
                      (*key,json.dumps(value,allow_nan=False,separators=(',',':'))))
    return value


def _detail(model,im,data):
    """Inspect likely people and both lower corners. Keep positions, crops and feature vectors in memory
    only."""
    w,h=im.size
    corners=[]
    for lo,hi in ((0,.64),(.36,1)):
        with im.crop((round(w*lo),round(.23*h),round(w*hi),h)) as side:
            corners.append(_scores(model,side))
    verdict='无'
    if data['people'][0]:
        regions=[]
        _people(model.engine,im,regions)
        # One person may span several crops. Recheck only widely separated detection centers.
        # 同一人体可能跨多个分区。只复看相距较远的检测中心。
        inspected=[]
        verdict='未复现' if regions else '存疑'
        for _,cx,cy,bw,bh in sorted(regions,reverse=True):
            if any(abs(cx-x)<.05 and abs(cy-y)<.07 for x,y in inspected):
                continue
            if len(inspected)>=4:
                verdict='存疑'
                break
            inspected.append((cx,cy))
            radius=max(38,.83*max(bw*w,bh*h))
            left=max(0,round(w*cx-radius))
            top=max(0,round(h*cy-radius))
            with im.crop((left,top,min(w,round(w*cx+radius)),min(h,round(h*cy+radius)))) as box:
                heads=faces(box,model.engine.face)
                local=people(box,model.engine.body)
                with ImageOps.mirror(box) as mirror:
                    mirrored=people(mirror,model.engine.body)
                scenic,_,_,human,_=_scores(model,box)
                if heads or (local and mirrored and human>=scenic-.005):
                    verdict='有人'
                    break
                if local or mirrored or human>scenic+.006:
                    verdict='存疑'
    return dict(sides=corners,person=verdict)


def further(cache,home,model,row,data):
    cache.execute("""CREATE TABLE IF NOT EXISTS landscape_detail(
        digest TEXT PRIMARY KEY,input TEXT NOT NULL,rule TEXT NOT NULL,evidence TEXT NOT NULL)""")
    key=row['hash'],token(row),REVISION+'/local1'
    entry=cache.execute('SELECT evidence FROM landscape_detail WHERE digest=? AND input=? AND rule=?',key).fetchone()
    if entry:
        return json.loads(entry[0])
    with preview(home,row['hash']) as im:
        value=_detail(model(),im,data)
    with cache:
        cache.execute('INSERT OR REPLACE INTO landscape_detail VALUES(?,?,?,?)',
                      (*key,json.dumps(value,allow_nan=False,separators=(',',':'))))
    return value


def _inspect(model,im):
    """Check both wider and tighter crops before trusting a small bounding box."""
    regions=[]
    _people(model.engine,im,regions)
    w,h=im.size
    inspected=[]
    result='未复现' if regions else '存疑'
    for _,cx,cy,bw,bh in sorted(regions,reverse=True):
        if any(abs(cx-x)<.05 and abs(cy-y)<.07 for x,y in inspected):
            continue
        if len(inspected)>=4:
            return '存疑'
        inspected.append((cx,cy))
        matches=0
        gaps=[]
        for scale in (.62,1.28):
            radius=max(28,scale*max(bw*w,bh*h))
            rect=(max(0,round(cx*w-radius)),max(0,round(cy*h-radius)),
                  min(w,round(cx*w+radius)),min(h,round(cy*h+radius)))
            with im.crop(rect) as part:
                if faces(part,model.engine.face):
                    return '有人'
                with ImageOps.mirror(part) as mirror:
                    for source in (part,mirror):
                        matches+=int(bool(people(source,model.engine.body)))
                scene,_,_,person,_=_scores(model,part)
                gaps.append(scene-person)
        if matches>=3 and min(gaps)<.004 or matches>=2 and max(gaps)<-.01:
            return '有人'
        if matches or min(gaps)<.003 or max(gaps)<.011:
            result='存疑'
    return result


def inspect(cache,home,model,row):
    key=row['hash'],token(row),REVISION+'/scale1'
    cache.execute("""CREATE TABLE IF NOT EXISTS landscape_scale(
        digest TEXT PRIMARY KEY,input TEXT NOT NULL,rule TEXT NOT NULL,verdict TEXT NOT NULL)""")
    saved=cache.execute("SELECT verdict FROM landscape_scale WHERE digest=? AND input=? AND rule=?",key).fetchone()
    if saved:
        return saved[0]
    with preview(home,row['hash']) as im:
        verdict=_inspect(model(),im)
    with cache:
        cache.execute('INSERT OR REPLACE INTO landscape_scale VALUES(?,?,?,?)',(*key,verdict))
    return verdict


def accepted(votes,q):
    scene,work,other,human,_=votes.T
    if (min(scene-work)>=.012 and (scene-work).mean()>=.021 and min(scene-other)>=.003
            and min(scene-human)>=0 and scene.mean()>=.24):
        return '风景照',STRONG,q
    return '风景照',ACCEPT+'全景与局部支持旅行风光，未见明确人物或工作场景',q


def decide(data,*,work_hint=False,previously_rejected=False):
    """Assess subject and quality separately. A high landscape score cannot cancel clear people or work
    evidence.

    题材与画质分开判定。工作反例或明确人物不能由风景高分抵消。"""
    votes=np.asarray(data['views'],dtype=float)
    if votes.shape!=(3,5) or not np.isfinite(votes).all():
        raise ValueError('无效的风景复查数据')
    landscape,work,other,person,_=votes.T
    job=landscape-work
    ordinary=landscape-other
    subject=landscape-person
    n,body,face,repeated=data['people']
    q=max(1,min(100,int(data['q'])))
    # A worksite may have scenic surroundings. Give weight to work evidence in both foreground and
    # alternate views.
    if (sum(job<=-.006)>=2 or (job[2]<-.019 and job.mean()<.001) or
            (work_hint and job.mean()<=.004 and job.min()<0)):
        return '其他',WORK+'施工现场、设备或办公记录',0
    if (sum(ordinary<=-.012)>=2 and ordinary.mean()<=-.009) or landscape.max()<.214:
        return '其他',FILTER+'画面以物品、日常记录或文字为主',0
    if data['size']<100 or data['contrast']<9 or data['clipped']>.85:
        return '低质量',FILTER+'缺乏可辨认的风景信息',0
    if (repeated and (body>.018 or face>.0006)) or (n and subject.mean()<-.015):
        return '其他',FILTER+'多个取景确认人物或人物为主体，非纯风景',0
    if work_hint:
        safe_work=(job.mean()>=.016 and job.min()>=.004 and sum(job>=.013)>=2)
    else:
        safe_work=job.mean()>=.009 and job.min()>=-.004 and sum(job>=.006)>=2
    if not safe_work:
        if previously_rejected:
            return '其他',FILTER+'旅行依据不足或存在工作线索',0
        return '待确认',CONTEXT,q
    if previously_rejected:
        # Require strong independent evidence before reconsidering an earlier rejection.
        if (landscape.mean()<.242 or ordinary.mean()<.008 or job.mean()<.016
                or subject.mean()<.001 or n):
            return '其他',FILTER+'旅行风景依据不足',0
    if (landscape.mean()<.228 or sum(landscape>=.223)<2 or ordinary.mean()<.002
            or ordinary.min()<-.011 or sum(ordinary>=0)<2):
        return '待确认',PENDING+'景色与日常记录难区分，请核对题材',q
    # A weak detection in one crop may be a statue, tree or railing. Retain clear faces and repeated
    # detections.
    if n and (face or repeated or n>1 or body>.024 or subject.mean()<.002):
        return '待确认',PENDING+'画面中可能有人，请核对是否为纯风景',q
    if subject.mean()<-.008 or data['clipped']>.68 or data['size']<240:
        return '待确认',PENDING+'景物或拍摄主体不清晰',q
    return accepted(votes,q)


def resolve(data,detail,*,work_hint=False):
    """Relax only borderline framing and subject checks. Prioritize repeat detections, worksites and
    severe quality issues."""
    first=decide(data,work_hint=work_hint)
    if first[0] in ('低质量','其他'):
        return first
    n,body,face,repeated=data['people']
    person=detail['person']
    if person=='有人':
        return '其他',FILTER+'放大复查确认画面中有人，不收作纯风景',0
    votes=np.asarray(data['views']+detail['sides'],dtype=float)
    if votes.shape!=(5,5) or not np.isfinite(votes).all():
        raise ValueError('无效的风景局部复查数据')
    scene,work,objects,human,_=votes.T
    job=scene-work
    daily=scene-objects
    subject=scene-human
    q=first[2]
    if (sum(job<0)>=3 and job.mean()<-.001 and max(job[3:])<0
            or work_hint and sum(job<0)>=2 and job.mean()<.003):
        return '其他',WORK+'前景和周边取景均有工作现场线索',0
    if sum(daily<-.006)>=3 and daily.mean()<-.005:
        return '其他',FILTER+'多处取景以物品或日常记录为主',0
    def pending(why):
        return '待确认',(LEGACY+'，' if work_hint else PENDING)+why,q
    if n:
        # Reject a small faceless detection only if both the original and mirrored crops fail to
        # reproduce it.
        # 局部镜像和原图均未复现时，才允许撤销小幅、无脸的误检。
        clear=(person=='未复现' and not face and body<=.055 and subject[:3].mean()>=-.004
               and (not repeated or (body<.012 and subject.mean()>.004)))
        if not clear:
            return pending('疑似路人或雕像，请核对是否为纯风景')
        first=decide(dict(data,people=[0,0,0,False]),work_hint=work_hint)
    if min(job[3:])<-.013 and job[3:].mean()<-.005:
        return pending('前景有工作线索，请核对现场用途')
    if first[0]=='风景照':
        return accepted(votes,q)
    # Accept borderline subject or lighting when scenery dominates four views and both sides agree.
    safe=(job.mean()>=(.012 if work_hint else .007) and min(job[:3])>=(-.002 if work_hint else -.008)
          and min(job[3:])>=.004 and sum(job>0)>=4)
    if not safe:
        return pending('工作与旅行线索接近，请核对现场用途')
    if (scene.mean()>=.226 and sum(scene>.221)>=4 and daily.mean()>=.001
            and sum(daily>=0)>=3 and min(daily[:3])>=-.012 and subject.mean()>=-.005
            and data['clipped']<=.68 and data['size']>=240):
        return '风景照',ACCEPT+'多处取景支持旅行风光，未见明确人物或工作场景',q
    if first[1]==CONTEXT:
        return pending('景色与日常记录难区分，请核对题材')
    return pending(first[1].removeprefix(PENDING))


if __name__=='__main__':
    build()
````

</details>

<details>
<summary><code>m1/travel_figure.py</code></summary>

````python
"""Recheck solo travel portraits. Send distant, side or rear views for manual review only with enough
evidence."""
from PIL import ImageOps

from .travel_scene import score
from .framing import judge
from .ranking import _measure
from vision.detection import faces,people


def framing_vote(m):
    """Keep evidence of third-party framing and add landmark and distance cues without lowering the
    reference threshold."""
    level,why=judge(m)
    if not m or why.startswith(('人物过近','近身裁切')):
        return level,why
    scene=max(m[k] for k in ('nature','heritage','water','sight','view'))
    person=max(m['posed'],m['figure'])
    advantage=person-m['selfie']
    work=max(m[k] for k in ('office','equipment','site','avoid','ordinary','record','daily'))
    lead=max(person,scene)
    if level=='pass':
        return level,why
    # Distant full-body shots may use travel context, but still require independent identity and
    # headcount checks.
    if (m['ratio']<=.21 and m['height']<=.13 and m['body']<=.25
            and m['base']<.965 and m['edge']>.035 and scene>=.236 and scene-work>=.004
            and person>=.235 and lead-work>=.019 and lead-m['group']>=.016
            and person>=m['human']+.003 and advantage>=.008 and m['posed']>=m['selfie']+.002):
        return 'pass','单人全身远景，旅行环境明确'
    if (advantage<-.012 or m['selfie']>m['posed']+.017 or lead-work<.009
            or scene<.218 or lead-m['group']<.009 or person<.221):
        return ('reject','自拍、合影或旅行背景证据不足')
    if (advantage>=.006 and m['posed']>=m['selfie']+.002 and m['ratio']<=.25
            and m['height']<=.167 and m['body']<=.34 and scene>=.234
            and scene-work>=.003 and lead-work>=.018 and lead-m['group']>=.015
            and person>=.237 and person>m['human']+.002):
        return 'pass','有明确旅行环境与单人中远景构图'
    return 'border','请核对旅行背景或拍摄方式'


def confirm_framing(model,im,m):
    """Recheck borderline framing and surroundings when the reference matches and crops are clear."""
    if not m or m['ratio']>.25 or m['height']>.167 or m['body']>.34:
        return False

    def supported(s):
        scene=max(s[k] for k in ('nature','heritage','sight','water','view'))
        risk=max(s[k] for k in ('office','equipment','site','avoid','ordinary','record','daily'))
        person=max(s['posed'],s['figure'])
        return (scene>=.234 and scene-risk>=.006 and person-s['selfie']>=.008
                and max(scene,person)-s['group']>=.012 and s['posed']>=s['selfie'])

    if not supported(m):
        return False
    with ImageOps.mirror(im) as mirror:
        if framing_vote(model.measure(mirror,travel=True))[0]!='pass':
            return False
    w,h=im.size
    with im.crop((int(.06*w),int(.06*h),int(.94*w),int(.94*h))) as center:
        return supported(score(model,center))


def distant_vote(body,s):
    """Constrain size, position and scenery when frontal face detection fails. This alone cannot identify
    the subject.

    正面检测缺脸时，限制主体尺度、位置与风景证据。不得由此直接推断身份。"""
    area,bx,x1,y1,x2,y2=body
    if not (.009<=area<=.30 and .13<=y2-y1<=.94 and .035<x2-x1<.47 and .08<bx<.92):
        return False
    scenery=max(s[k] for k in ('nature','heritage','sight','water','view'))
    solo=max(s['figure'],s['posed'])
    bad=max(s[k] for k in ('site','equipment','office','avoid','ordinary','record','daily'))
    lead=max(scenery,solo)
    return (scenery>=.229 and solo>=.233 and solo-s['selfie']>=.009
            and solo-s['human']>=.002 and lead-s['group']>=.016
            and scenery-bad>=.003 and lead-bad>=.02 and solo>=scenery-.038)


def rear_candidate(body,s):
    """Scenery may dominate a rear view. Flag it for manual review only, never automatic selection.

    背向镜头时，人像语义常弱于风景。只召回供本人复核，不能自动收录。"""
    area,bx,x1,y1,x2,y2=body
    if not (.004<=area<=.35 and .095<=y2-y1<=.97 and .022<x2-x1<.54 and .055<bx<.945):
        return False
    scenery=max(s[k] for k in ('nature','heritage','sight','water','view'))
    person=max(s['figure'],s['posed'])
    bad=max(s[k] for k in ('site','equipment','office','avoid','ordinary','record','daily'))
    lead=max(scenery,person)
    if (scenery<.228 or person<.224 or person-s['selfie']<.006
            or lead-s['group']<.012 or scenery-bad<.001 or lead-bad<.016):
        return False
    return s['figure']>=s['human']-.003 or person>=s['human']+.002


def body_view(image,body):
    """Preserve the surroundings and recheck the local crop at original resolution."""
    _,x,left,top,right,bottom=body
    span=bottom-top
    half=max(.7*(right-left),.34*span*image.height/image.width)
    rect=(max(0,round((x-half)*image.width)),max(0,round((top-.06*span)*image.height)),
          min(image.width,round((x+half)*image.width)),min(image.height,round((bottom+.03*span)*image.height)))
    return image.crop(rect)


def distant(model,im):
    net=model.engine
    bodies=people(im,net.body,bounds=True)
    if len(bodies)!=1 or faces(im,net.face):
        return None
    body=bodies[0]
    scores=score(model,im)
    strong=distant_vote(body,scores)
    if not strong and not rear_candidate(body,scores):
        return None
    metrics,quality,issue=_measure(im.convert('L'))
    if issue or quality<44 or metrics['clipped']>.48:
        return None
    with ImageOps.mirror(im) as mirror:
        others=people(mirror,net.body)
        heads=faces(mirror,net.face)
    if (len(others)>1 or len(heads)>1 or
            any(abs(1-x-body[1])>.15 for _,x in others+heads)):
        return None
    if not strong and not others:
        # A smaller person must appear in a second view to rule out signs and tree trunks.
        with body_view(im,body) as region:
            local=people(region,net.body)
            if len(local)!=1 or abs(local[0][1]-.5)>.23 or len(faces(region,net.face))>1:
                return None
    return body,quality


def small_face(image,body,engine):
    """For a small subject, check only a single face above the same body."""
    with body_view(image,body) as region:
        heads=faces(region,engine.face,bounds=True)
        if len(heads)!=1:
            return False
        area,x,left,top,right,bottom=heads[0]
        return (.22<x<.78 and top<.35 and bottom<.54 and area<.10 and
                bottom-top<.29 and len(people(region,engine.body))<=1)
````

</details>

<details>
<summary><code>m1/travel_scene.py</code></summary>

````python
"""Local travel scene checks. Use the whole frame for context and crops for watermarks, worksites and
people."""
import numpy as np
from PIL import ImageOps

from vision.detection import people,faces
from .framing import FRAMES
from .ranking import _measure
from .regions import clear_frame

THEMES = {
    'view': (
        'a scenic photograph of traditional buildings in a Chinese old town',
        'a photograph of a famous historic monument at a tourist destination',
        'a travel photograph of stone steps and a pavilion in a Chinese garden',
        'a travel photograph of the Great Wall and surrounding mountains',
        'a view of a street lined with traditional shops and lanterns in an ancient town',
        'a travel photo of a famous square and historic city architecture',
        'a scenic view of a harbor with fishing boats and the coastline',
        'a panoramic view of a seaside city and a bay in China',
        'a photo of waves and rocks along the beach',
        'an illuminated waterfront skyline reflected in a river at night',
        'a scenic view of a bridge and distant city in the evening',
        'a view along a scenic mountain pass on a road trip',
        'a photo from a sightseeing trip of a cable car above a valley',
        'a beautiful view of farmland and terraced fields from a hillside',
        'a landscape photograph of clouds above mountains and a blue sky',
        'a scenic view of a valley in fog or rain',
        'a travel photo of a mountain peak covered with snow',
        'a scenic view of rocks and cliffs in a deep gorge',
        'a landscape photo of vast grassland and desert at the horizon',
        'a travel photograph of a lake or river wetland with reeds',
        'a beautiful landscape photo of a forest trail in autumn',
        'a scenic view of blooming trees and a river in a public park',
        'a photograph of a famous natural attraction on a cloudy day',
        'a view of a scenic attraction on a vacation with a date watermark',
    ),
    'figure': (
        'one traveler photographed from behind looking out at the distant mountains',
        'one person standing far away in front of a famous landmark',
        'a side view of a tourist posing for a photograph on the seashore',
        'one hiker with a backpack standing on a rock in the mountains',
        'one tourist seen from behind in front of a scenic attraction',
        'a full body photo of one person sitting outdoors on vacation',
    ),
    'ordinary': (
        'a construction progress photograph of road works and an unfinished bridge',
        'a photograph of an industrial yard with piles of construction material',
        'a routine work inspection of an outdoor construction project with a date stamp',
        'a phone photo of a damaged road surface or concrete wall',
        'a photo of utility pipes and construction equipment',
        'a close up picture of a plaque or price list with instructions',
        'an ordinary residential parking lot with traffic',
        'a photo of a hotel room or furniture indoors',
        'a photograph of a single object without a landscape background',
    )
}
WORDS=tuple(s.lower() for group in THEMES.values() for s in group)
CHECK='风景待核对 · '
REJECT=('其他','题材过滤 · 风景依据不足或偏向日常及工作记录',0)


def vectors(folder):
    with np.load(folder/'travel.npz',allow_pickle=False) as data:
        arr=data['vectors']
        if (tuple(data['words'])!=WORDS or arr.shape!=(len(WORDS),512)
                or not np.isfinite(arr).all() or not np.allclose(np.linalg.norm(arr,axis=1),1,atol=.001)):
            raise ValueError('旅行题材向量不匹配')
        return arr


def score(model,image):
    if not hasattr(model,'travel_vectors'):
        model.travel_vectors=np.vstack((model.vectors,vectors(model.folder)))
    s=model.outdoor.score(image,extra=model.travel_vectors)
    values=s.pop('extra')
    pos=0
    for name,group in {**FRAMES,**THEMES}.items():
        s[name]=float(values[pos:pos+len(group)].max())
        pos+=len(group)
    return s


def signals(s):
    landscape=max(s[k] for k in ('water','sight','view','nature','heritage'))
    work=max(s[k] for k in ('equipment','site','office','avoid'))
    nontravel=max(work,s['record'],s['daily'],s['ordinary'])
    person=max(s[k] for k in ('group','solo','travel','human','figure','posed','selfie'))
    return landscape,landscape-nontravel,landscape-work,landscape-person


def scene_vote(a,b):
    """Require both views to support the landscape. Route borderline cases to review to avoid selecting
    work photos.

    两个取景必须共同支持风景。临界值只提示复核，避免把工作照直接入选。"""
    low=[min(x,y) for x,y in zip(a,b)]
    avg=[(x+y)/2 for x,y in zip(a,b)]
    if low[0]<.208 or avg[0]<.226 or low[2]<-.009 or avg[2]<.002 or low[1]<-.021 or avg[1]<-.006:
        return 'reject'
    if low[3]<-.025 and avg[3]<-.014:
        return 'reject'
    if low[0]>=.227 and low[2]>=.012 and low[1]>=.005 and avg[1]>=.012 and low[3]>=.005 and avg[3]>=.010:
        return 'accept'
    return 'review'


def nature(model,im,ai):
    s=score(model,im)
    a=signals(s)
    if a[0]<.208 or a[2]<-.009 or a[1]<-.021:
        return REJECT
    w,h=im.size
    with im.crop((round(.09*w),round(.09*h),round(.91*w),round(.87*h))) as center:
        vote=scene_vote(a,signals(score(model,center)))
    if vote=='reject':
        return REJECT
    metrics,q,issue=_measure(im.convert('L'))
    if max(w,h)<100 or metrics['clipped']>.85 or metrics['contrast']<9:
        return ('低质量','过曝或缺少可用的风景信息',0)
    q=int(max(1,min(q,100)))
    # Skip reliable portraits. A person in a mirrored view or crop prevents automatic landscape
    # classification.
    engine=model.engine
    with ImageOps.mirror(im) as mirror:
        bodies=people(mirror,engine.body)
        heads=faces(mirror,engine.face)
    if len(bodies)>1 or len(heads)>1:
        return ('多人照','复核检测到多人',0)
    if bodies or heads:
        return ('待确认',CHECK+'可能有路人，请核对是否为纯风景',q)
    if vote=='review' or issue or q<38 or metrics['clipped']>.55 or max(w,h)<400:
        return ('待确认',CHECK+'有旅行风景线索，请核对题材或清晰度',q)
    if ai.get('scene') not in ('风景照','其他') or ai.get('label') not in ('风景照','待确认'):
        return ('待确认',CHECK+'全景与初筛题材不一致',q)
    if not clear_frame(im,engine.body,engine.face,False):
        return ('待确认',CHECK+'画面边缘可能有人，请核对风景',q)
    return ('风景照','旅行风景 · 全景与局部均有风光或景观特征，未检出人物',q)
````

</details>

<details>
<summary><code>m1/travel_select.py</code></summary>

````python
"""Keep per-image judgments separate from neighbor evidence. Never propagate an inferred identity to
another photo.

旅行精选。单张判断与相邻证据分离，禁止用本轮推测的人物连续推断其他照片。"""
from bisect import bisect_left, bisect_right
from collections import Counter, defaultdict
from datetime import datetime
import json
import math

import numpy as np

from .curation import guard
from . import cloud_scene, frozen, preferences
from .field import collect
from .rescreen import preview
from .variant import build_groups
from vision.detection import people, faces

PICK = ('风景照','单人照')
ART = '博物馆展品'
CITY = '城市人文'
LIFE = '动植物'
SUPPLEMENT_YEARS = {'2015','2016','2017'}


def source_limit(r,notes,years):
    """Use the capture year or explicit date and album choices. Ignore import dates and filenames."""
    if not r.get('cloud_only'):
        return ''
    record=notes.get(r['hash'],{})
    year=(r['taken'] or record.get('value',''))[:4]
    if year in SUPPLEMENT_YEARS:
        return ''
    if not year and record.get('mode')=='assign':
        # A manual album may establish the applicable range without assigning a missing capture date.
        anchors={years.get(d,'') for d in record.get('anchors',())}
        if anchors and anchors<=SUPPLEMENT_YEARS:
            return ''
    if not year:
        return '网盘补充 · 年份未确定，仅保留在全部照片'
    return '网盘补充 · 仅收录 2015～2017 年，其他年份以 Camera 为准'


def strict_cloud(r,s,verdict):
    """Each cloud supplement needs a clear travel subject. Time, GPS and adjacent photos alone cannot
    qualify it.

    网盘补充要求单张本身有清晰旅行主体。时间、GPS 或相邻照片均不能单独放行。"""
    if not r.get('cloud_only') or r.get('manual') or r.get('manual_pick') is not None:
        return verdict
    if r.get('limit'):
        return ('其他',r['limit'],0) if verdict[0] in (*PICK,'待确认') else verdict
    if r.get('camera_version'):
        return '其他','版本去重 · Camera 中已有同一画面的版本',0
    previous=verdict[1] or ''
    # Reassess landscapes rejected by older cloud rules. Retain exclusions for people, work and
    # selfies.
    retriable=verdict[0]=='其他' and previous.startswith(('网盘精筛 · 旅行主体','网盘精筛 · 说明牌',
                                                        '网盘精筛 · 人物与景观'))
    if verdict[0] not in PICK and not retriable:
        return verdict
    def reject(reason):
        return '其他','网盘精筛 · '+reason,0
    ai=r['initial']
    if not s or r['front'] or '截图' in (ai.get('label'),ai.get('scene')):
        return reject('缺少可靠的实拍旅行画面')
    metrics=json.loads(r['analysis']).get('metrics') or {}
    if (r['score']<68 or metrics.get('sharpness',100)<56 or metrics.get('exposure',100)<45
            or metrics.get('clipped',0)>.29):
        return reject('清晰度、曝光或构图不足')
    scene=subject(s)
    c=r.get('cloud_scene')
    if verdict[0]=='单人照':
        solo=max(s['portrait'],s['back'])
        active=cloud_scene.jump(c,s) or (r.get('solo_hint',0)>=.38 and solo>=s['selfie']+8
                                       and solo>=s['group']+8)
        if (solo<(245 if active else 249) or scene<234 or
                (not active and solo<max(s['group'],s['selfie'])+12) or max(scene,solo)<risk(s)+21):
            return reject('单人他拍或旅行环境不够明确')
        return verdict
    if c and (reason:=cloud_scene.obstruction(c,s,ai)):
        return reject(reason)
    detail=cloud_scene.focus(c,s,scene,risk(s),ai)
    if detail:
        r['focus']=detail
        return '风景照','网盘实景复核 · '+detail,r['score']
    if retriable:
        return verdict
    # Recheck older selections. Street records and everyday objects can resemble travel scenes or
    # exhibits.
    thresholds={'nature':(269,28),'cave':(268,23),'heritage':(274,31),'urban':(279,36),
                'exhibit':(276,26),'statue':(277,30),'plant':(272,32),'animal':(268,26)}
    topic=max(thresholds,key=s.get)
    minimum,margin=thresholds[topic]
    if scene<minimum or scene<risk(s)+margin or scene<s['work']+34:
        return reject('旅行主体不够突出，可能是日常或现场记录')
    if scene<max(s['portrait'],s['back'],s['selfie'],s['group'])+14:
        return reject('人物与景观主次不明确')
    if '文档' in (ai.get('label'),ai.get('scene')) and not (
            topic in ('statue','exhibit') and scene>=285 and scene>=s['text']+34):
        return reject('说明牌或文档特征明显')
    return verdict


def stamp(value):
    try:
        t=datetime.fromisoformat(value)
        if t.tzinfo is None and len(value)>=16:
            return (t-datetime(1970,1,1)).total_seconds()
    except (TypeError,ValueError):
        pass


def distance(a,b):
    if not (a and b):
        return None
    try:
        # Use longitude first for raw GPS, matching M1 metadata and M2/M3.
        lon,lat=map(float,a[:2])
        y,x=map(float,b[:2])
        if not (abs(lat)<=90 and abs(x)<=90 and abs(lon)<=180 and abs(y)<=180):
            return None
        return math.hypot((lat-x)*111195,(lon-y)*111195*math.cos(math.radians((lat+x)/2)))
    except (TypeError,ValueError,KeyError):
        return None


def nearby(a,b,person=False):
    if a['time'] is None or b['time'] is None:
        return False
    gap=abs(a['time']-b['time'])
    d=distance(a['gps'],b['gps'])
    if d is None:
        return gap<=(12 if person else 75)
    return gap<=(900 if person else 2400) and d<=(300 if person else 600)


def subject(s):
    return max(s['nature'],s['urban'],s['heritage'],s['cave'],s['exhibit'],s['statue'],s['plant'],s['animal'])


def risk(s):
    return max(s[k] for k in ('text','work','pet','other','food'))


def theme(s):
    """Override existing themes only with clear additional evidence. Preserve GPS water checks and
    rainbow detection."""
    scene=subject(s)
    if scene<235 or scene<risk(s)-3:
        return ('','')
    if max(s['exhibit'],s['statue'])==scene:
        return CITY, ART
    if s['animal']==scene and scene>=248 and scene>=s['pet']+9 and scene>=s['nature']+6:
        return LIFE, '野生动物'
    if s['plant']==scene and scene>=245 and scene>=s['nature']+5:
        return LIFE, '花草植物'
    if s['cave']==scene and scene>=252:
        return '山川雪峰','溶洞'
    if s['heritage']==scene and scene>=248:
        return CITY, '古迹古镇'
    if s['urban']==scene and scene>=250:
        return CITY, '城市建筑'
    return '',''


def check_scene(s,near,legacy,document=False):
    """Generic text scores support relative comparisons only. They do not measure accuracy."""
    scene=subject(s)
    art=max(s['exhibit'],s['statue'])
    exhibit=(art==scene and art>= (251 if near else 266) and art>=s['text']+10
             and art>=max(s['group'],s['portrait'],s['selfie'])+6)
    if document and not (exhibit and (near or art>=280)):
        return None
    if scene< (241 if near else 251) or scene<risk(s)+(5 if near else 13):
        return None
    if legacy and scene<s['work']+(16 if near else 28):
        return None
    if scene<s['food']+9 or scene<s['pet']+8 or scene<s['text']+8:
        return None
    if exhibit:
        return '展品'
    if s['group']>scene-5 or s['selfie']>scene-5:
        return None
    if scene in (s['plant'],s['animal']) and (not near and scene<273):
        return None
    if scene==art and not near and art<266:
        return None
    return '风景'


def travel_evidence(r,s,near,work,document,screenshot):
    """Relax borderline decisions only for camera sources. Check text, work, food and selfies
    independently."""
    camera=r.get('camera',False)
    captured=r.get('captured',False)
    context=near or camera
    scene=subject(s)
    built=max(s['urban'],s['heritage'],s['exhibit'],s['statue'])
    wild=r.get('wildlife',False)
    if screenshot and not (captured and (camera or near) and scene>=264):
        return None
    if (wild and r.get('wildlife_site') and not (document or screenshot or work)
            and s['animal']>=230 and s['animal']==scene and s['pet']<=scene+35
            and scene>=s['other']-5 and scene>=max(s['text'],s['work'],s['food'],
                s['group'],s['selfie'],s['portrait'])+6):
        return '动物'
    if scene<max(s['food']+9,s['group']+6,s['selfie']+8,s['other']+6):
        return None
    if scene<s['work']+(18 if work and context else 28 if work else 7):
        return None
    if wild and s['animal']>=245 and s['animal']>=scene-6 and s['animal']>=s['pet']-12 and scene>=s['text']+7:
        return '动物'
    if scene<s['pet']+8:
        return None
    if document or screenshot:
        # Device and location are hints. Filenames, album origin or GPS cannot qualify an information
        # sign.
        aerial=r.get('drone') and scene==s['nature']
        if not captured or scene<s['text']+(5 if aerial else 10) or scene< (264 if context else 279):
            return None
        if built!=scene and not aerial:
            return None
    elif scene<s['text']+(4 if camera and near else 8):
        return None
    if scene<(244 if camera and near else 252 if context else 267):
        return None
    if scene in (s['animal'],s['plant']) and not (near or wild or (camera and captured and scene>=259)):
        return None
    if scene in (s['exhibit'],s['statue']) and scene>=max(s['portrait'],s['group'])+10:
        return '展品'
    return '风景'


def incidental(bodies,heads,s):
    """Require scenery to outweigh portraits for distant crowds or passersby at the edge of a landmark."""
    if subject(s)<max(s['group']+17,s['portrait']+11,s['back']+9):
        return False
    if heads and heads[0][0]>=.0012:
        return False
    if not bodies:
        return True
    area,x=bodies[0][:2]
    return area<(.055 if x<.13 or x>.87 else .032) and sum(b[0] for b in bodies)<.105


def competing_subjects(bodies,heads):
    if len(heads)>1 and heads[1][0]>.25*heads[0][0]:
        return True
    for area,x,*_ in bodies[1:]:
        if area<=.28*bodies[0][0]:
            continue
        if (x<.09 or x>.91) and area<min(.052,.4*bodies[0][0]):
            continue
        return True
    return False


def _outfit(im,box):
    # Compare clothing only within this batch. Never cache crops or vectors or infer identity from
    # clothing alone.
    # 衣着只在本轮小范围内比较。不缓存裁片或向量，不把相似服装当作身份结论。
    _,_,l,t,r,b=box
    w,h=r-l,b-t
    rect=(int((l+.29*w)*im.width),int((t+.33*h)*im.height),
          int((r-.29*w)*im.width),int((t+.68*h)*im.height))
    if min(rect[2]-rect[0],rect[3]-rect[1])<8:
        return None
    with im.crop(rect) as top:
        return np.median(np.asarray(top).reshape(-1,3),axis=0)


def _same_outfit(im,box,anchors,engine):
    color=_outfit(im,box)
    if color is None:
        return False
    for other in anchors[:4]:
        try:
            with preview(engine.home,other['hash']) as ref:
                bodies=people(ref,engine.model.engine.body,bounds=True)
                if bodies:
                    c=_outfit(ref,bodies[0])
                    if c is not None and np.mean(np.abs(c-color))<23 and np.max(np.abs(c-color))<42:
                        return True
        except (OSError,ValueError):
            continue
    return False


def decide(engine,r,s,near,anchors):
    old=r['base']
    if (old[0]=='低质量' or r['score']<38
            or r['manual'] is not None or r['manual_pick'] is not None):
        return old
    if s['food']>=245 and s['food']>max(subject(s),s['portrait'])+8:
        return '其他','题材过滤 · 餐饮特写',0
    ai=r['initial']
    # Poses with statues, distant subjects and rear views can merit another identity check. Framing
    # alone proves nothing.
    portrait_hint=(r.get('solo_hint',0)>=.30 and any(ai.get(k) for k in ('people','bodies','faces'))
                   and s['selfie']<max(s['back'],s['portrait'])-4)
    if old[0] in PICK and not (portrait_hint and old[0]=='风景照'):
        return old
    screenshot='截图' in (old[0],ai.get('scene'),ai.get('label'))
    if r['front'] or (screenshot and not r.get('captured')):
        return old
    work=old[1].startswith(('疑似工作','疑似会议','疑似设备','疑似工地','同一时段','风景待核对 · 附近时段'))
    doc=old[0]=='文档' or '文档' in (ai.get('scene'),ai.get('label'))
    kind=None if screenshot else check_scene(s,near,work,doc)
    if not kind:
        kind=travel_evidence(r,s,near,work,doc,screenshot)
    solo=max(s['portrait'],s['back'])
    scenic=max(s['nature'],s['heritage'],s['urban'],s['cave'],s['statue'],s['exhibit'])
    if (doc or screenshot) and not kind:
        return old
    possible=(solo>=236 and scenic>=217 and solo>=s['selfie']+6
              and solo>=s['group']+8 and max(solo,scenic)>=risk(s)+(17 if work else 8))
    if portrait_hint and not work and not screenshot and not doc:
        possible=possible or (solo>=220 and scenic>=235 and solo>=s['group']+4
                              and max(solo,scenic)>=risk(s)+14)
    if kind is None and not possible:
        return old
    if kind=='展品' and not portrait_hint and (s['exhibit']>=s['portrait']+12 or s['statue']>=s['portrait']+13):
        if (ai.get('faces') or 0)>1 and max(s['exhibit'],s['statue'])<280 and not near:
            return old
        return '风景照','旅行风景 · 展品或雕塑特征明显，非人物合影',r['score']
    if not any(ai.get(k) for k in ('people','faces','bodies','subjects')):
        if kind and (near or subject(s)>solo+6 or kind=='动物') and (near or subject(s)>s['group']+14):
            if old[1].startswith('题材复查排除') and not near and not r.get('camera') and subject(s)<268:
                return old
            if kind=='动物':
                return '风景照','旅行风景 · 同场景连续拍摄的动物',r['score']
            if doc or screenshot:
                return '风景照','旅行风景 · 实拍景观明确，文字或编辑痕迹仅作辅助',r['score']
            return '风景照','旅行风景 · '+('附近旅行照片与画面相符' if near else '旅行景观明确'),r['score']
        return old
    try:
        with preview(engine.home,r['hash']) as im:
            net=engine.model.engine
            bodies=people(im,net.body,bounds=True)
            heads=faces(im,net.face,bounds=True)
            tiny=(not heads or heads[0][0]<.0012) and (not bodies or bodies[0][0]<.012)
            if kind and not portrait_hint and ((tiny and subject(s)>=solo+1) or incidental(bodies,heads,s)):
                return '风景照','旅行风景 · 风景为主体，远处人物不影响收录',r['score']
            if not bodies or not possible:
                return old
            box=bodies[0]
            area,x,left,top,right,bottom=box
            if (kind and s['cave']>=270 and s['cave']>=solo+25 and not heads
                    and area<.10 and (x<.13 or x>.87)):
                return '风景照','旅行风景 · 溶洞为主体，边缘人物不影响收录',r['score']
            if competing_subjects(bodies,heads):
                return old
            if area<.004 or area>.70 or not .045<x<.955 or bottom-top<.1:
                return old
            if heads and (heads[0][0]>.061 or heads[0][5]-heads[0][3]>.315):
                return old
            matched=False
            unclear=not heads
            if heads and left<=heads[0][1]<=right:
                check=dict(ai,label='单人照',scene='单人照',people=1,subjects=1,faces=1,bodies=1)
                result=engine.match(r,im,check,full_check=False)
                matched=result['match']
                unclear=result['reason'].startswith(('人脸不清晰','跨日参考不足'))
            if matched:
                return '单人照','他拍入选 · 旅行环境明确，单人构图与多日参考相似',r['score']
            if unclear and anchors and _same_outfit(im,box,anchors,engine):
                return '单人照','他拍入选 · 相邻已确认单人照的时间、位置及衣着相符',r['score']
            if (unclear and (near or r.get('camera')) and solo>=251 and solo>=risk(s)+17 and
                    solo>s['selfie']+11 and area>=.017 and len(bodies)==1):
                return '待确认','他拍待核对 · 侧身、背影或远景，请核对是否本人',r['score']
    except OSError:
        return old
    return old


def wildlife_series(data,evidence):
    """Require animal evidence at distinct times within one area, excluding same-second bursts and indoor
    pets."""
    sightings=[]
    for i,r in data.items():
        s=evidence.get(r['hash'])
        if not s or r['time'] is None or not r['gps'] or r['manual_pick']==0 or r['front']:
            continue
        if s['animal']>=252 and s['animal']>=max(s['pet']+10,risk(s)+6,s['portrait']+6,subject(s)-4):
            sightings.append((r['time'],i))
    sightings.sort()
    ticks=[v for v,_ in sightings]
    for i,r in data.items():
        s=evidence.get(r['hash'])
        t=r['time']
        if not s or s['animal']<230 or not r['gps'] or t is None:
            continue
        times=[]
        for time,j in sightings[bisect_left(ticks,t-2700):bisect_right(ticks,t+2700)]:
            if i==j or (times and time-times[-1]<20):
                continue
            meters=distance(r['gps'],data[j]['gps'])
            if meters is not None and meters<=900:
                times.append(time)
                if len(times)>=2:
                    r['wildlife']=True
                    break
        if r.get('wildlife'):
            for _,j in sightings[bisect_left(ticks,t-600):bisect_right(ticks,t+600)]:
                if i==j or not data[j].get('confirmed_animal'):
                    continue
                meters=distance(r['gps'],data[j]['gps'])
                if meters is not None and meters<=200:
                    r['wildlife_site']=True
                    break


def _contexts(data):
    sure=sorted((r['time'],i) for i,r in data.items() if r['time'] is not None
                and r['anchor'] in PICK and r['manual_pick']!=0)
    ticks=[t for t,_ in sure]
    for r in data.values():
        t=r['time']
        if t is None:
            yield r,False,[]
            continue
        lo,hi=bisect_left(ticks,t-2400),bisect_right(ticks,t+2400)
        matches=[data[i] for _,i in sure[lo:hi] if i!=r['id'] and nearby(r,data[i])]
        people_near=[m for m in matches if m['anchor']=='单人照' and m['confirmed'] and nearby(r,m,True)]
        yield r,bool(matches),sorted(people_near,key=lambda m:abs(m['time']-t))


def _groups(engine,data,feedback):
    eligible=[r for r in data.values() if not r.get('limit') and r['kind'] in PICK and r['manual_pick']!=0]
    def load(key):
        if engine.stopped():
            raise InterruptedError()
        return preview(engine.home,key)
    cloud_scene.mark_pairs(eligible,distance)
    groups=build_groups(eligible,load,engine.model.engine)
    ids={r['hash']:r['id'] for r in eligible}
    # Respect every explicit keep-separate choice. Automatic ranking still applies to undecided
    # members.
    # 多个“分别保留”的样例不得被同一自动组吞掉。没有明确选择的成员仍接受算法选优。
    signed=defaultdict(set)
    for key,pid in ids.items():
        if key in feedback:
            signed[groups[pid][0]].add(feedback[key][3] or key)
    for key,pid in ids.items():
        group,priority=groups[pid]
        if key in feedback:
            rep=feedback[key][3] or key
            if rep in ids:
                groups[pid]=(ids[rep],3000 if key==rep else 0)
        elif len(signed[group])==1:
            rep=next(iter(signed[group]))
            if rep in ids:
                groups[pid]=(ids[rep],priority)
    # Remember the camera group for older rejected cloud copies to prevent duplicates after manual
    # changes.
    for r in data.values():
        src=r.get('camera_version')
        if src in groups:
            groups[r['id']]=(groups[src][0],0)
    return [(data[i]['hash'],*group) for i,group in groups.items()]


def prepare(engine,decisions,feedback=(),incremental=False,*,reviews=()):
    db=engine.db
    snapshot=list(map(tuple,guard(db)))
    locked=frozen.read(db)
    predictor=preferences.load(engine.home,engine.models) if locked else None
    choices={}
    if db.execute("SELECT 1 FROM sqlite_master WHERE type='table' AND name='travel_choices'").fetchone():
        choices={r[0]:tuple(r[1:]) for r in db.execute(
            'SELECT digest,kind,theme,detail,representative FROM travel_choices')}
    for key,kind,tag,detail,rep in feedback:
        if kind not in (*PICK,'其他'):
            raise ValueError('未知的复核选择')
        choices[key]=(kind,tag,detail,rep)
    keys={r['hash'] for r in engine.rows}
    if any(k not in keys or (rep and rep not in keys) for k,_,_,_,rep in feedback):
        raise ValueError('核对照片与当前图库不匹配')
    revisions=dict(reviews)
    if any(k not in keys or kind not in PICK or choices.get(k,(None,))[0]!=kind
           for k,kind in revisions.items()):
        raise ValueError('重新确认的照片或分类不匹配')
    evidence=collect(engine.home,engine.models,[r for r in engine.rows if r['hash'] not in locked],engine.stopped)
    base={d[0]:d[4:] for d in decisions}
    data={}
    for row in engine.rows:
        r=dict(row)
        i=r['id']
        meta=json.loads(r['meta'])
        if r['hash'] in revisions:
            r.update(manual=revisions[r['hash']],manual_pick=1)
        camera=bool(r.get('camera_source') or r.get('phone'))
        r.update(camera=camera,cloud_only=bool(r.get('cloud_source') and not camera),
                 captured=bool(meta.get('model') and
                 (meta.get('device') or meta.get('date') or meta.get('gps'))),
                 drone='dji' in (str(meta.get('device',''))+' '+str(meta.get('model',''))).lower())
        r.update(initial=json.loads(r['ai']),gps=meta.get('gps'),time=stamp(r['taken']),
                 front=meta.get('front_lens') is True,base=base[i])
        pref=choices.get(r['hash'])
        r['confirmed_animal']=bool(pref and pref[:3]==('风景照',LIFE,'野生动物')
                                    and r['manual'] in (None,'风景照') and r['manual_pick']!=0)
        # Photos recovered from nearby times and places cannot serve as evidence for a later batch.
        # 上次依靠相邻时间和地点召回的照片不能再给下一批作证。
        propagated=base[i][1].startswith(('旅行风景 · 附近旅行照片','他拍入选 · 相邻已确认'))
        r['anchor']=r['manual'] or (pref[0] if pref else (None if propagated else base[i][0]))
        r['confirmed']=bool(r['manual'] or pref)
        if r['hash'] in locked:
            r['kind'],r['selected']=locked[r['hash']]
            r['anchor']=r['kind'] if r['selected'] else None
            r['locked']=True
        data[i]=r
    from m3 import time_notes
    notes=time_notes.read(engine.home.parent/'m4'/time_notes.FILE) if engine.home.name=='m1' else {}
    years={r['hash']:(r['taken'] or notes.get(r['hash'],{}).get('value',''))[:4] for r in data.values()}
    scope=[]
    for r in data.values():
        r['limit']='' if r.get('locked') else source_limit(r,notes,years)
        source='camera' if r['camera'] else 'cloud' if r['cloud_only'] else 'other'
        scope.append((r['hash'],source,r['limit']))
    from .metadata_links import camera_versions,build_links
    load=lambda key:preview(engine.home,key)
    versions=camera_versions({i:r for i,r in data.items() if not r.get('locked') or r['camera']},
                             load,engine.stopped)
    supplements=[r for r in data.values() if r['cloud_only'] and not r['limit'] and not r.get('locked')]
    extra=cloud_scene.scores(engine.home,engine.models,supplements,engine.stopped) if supplements else {}
    for r in data.values():
        if r.get('locked'):
            continue
        r['camera_version']=versions.get(r['id'])
        r['cloud_scene']=extra.get(r['hash']) if r['cloud_only'] and not r['limit'] else None
        if r['limit'] or (r['cloud_only'] and not r['confirmed'] and
                strict_cloud(r.copy(),evidence.get(r['hash']),r['base'])[0] not in PICK):
            r['anchor']=None
    wildlife_series({i:r for i,r in data.items() if not r['limit']},evidence)
    out=[]
    themes=[]
    counts=Counter()
    for r,near,anchors in _contexts(data):
        if engine.stopped():
            raise InterruptedError()
        i,key=r['id'],r['hash']
        if key in locked:
            out.append((i,key,r['version'],r['ai'],*base[i]))
            continue
        s=evidence.get(key)
        verdict=base[i]
        if (predictor and s and not r['limit'] and not r.get('camera_version') and
                not r['confirmed'] and r['manual_pick'] is None):
            predictor.assess(r,s,engine.home)
        if s and not r['limit'] and not r.get('camera_version') and not (incremental and r['kind'] is not None and not r.get('wildlife')):
            verdict=decide(engine,r,s,near,anchors)
        choice=choices.get(key)
        if not choice:
            verdict=strict_cloud(r,s,verdict)
            if s:
                verdict=preferences.scenery(r,s,verdict)
        tag,detail=theme(s) if s else ('','')
        if r.get('focus')=='城市建筑':
            tag,detail=CITY,'城市建筑'
        elif r.get('focus')=='互动体验':
            tag,detail=CITY,''
        elif r.get('focus')=='花草植物':
            tag,detail=LIFE,'花草植物'
        elif r.get('focus') in ('草原风机','草原全景'):
            tag,detail='旷野大地',''
        elif r.get('focus')=='滨海古迹':
            tag,detail=CITY,'古迹古镇'
        if s and r.get('wildlife') and s['animal']>=subject(s)-5 and (
                s['animal']>=s['pet']-12 or verdict[1]=='旅行风景 · 同场景连续拍摄的动物'):
            tag,detail=LIFE,'野生动物'
        if choice:
            kind,main,sub,rep=choice
            if main:
                tag,detail=main,sub
            if key in revisions or (not r['manual'] and r['manual_pick'] is None):
                verdict=(kind,'本人核对 · '+('同组优先展示另一版本' if rep and rep!=key else kind),r['score'])
        r['kind']=r['manual'] or verdict[0]
        if r['kind']!=r['base'][0]:
            counts[r['kind']]+=1
        if tag:
            themes.append((key,tag,detail))
        out.append((i,key,r['version'],r['ai'],*verdict))
    print('旅行题材复核',dict(counts),'未能读取的预览',len(keys-evidence.keys()),flush=True)
    groups=_groups(engine,data,choices)
    sizes=Counter(g for _,g,_ in groups)
    moments={r['hash']:r['id'] for r in data.values()}
    links=build_links({i:r for i,r in data.items() if not r.get('locked') or not r['camera']},
                      load,notes,engine.stopped)
    return out,dict(snapshot=snapshot,groups=groups,themes=themes,choices=list(feedback),reviews=reviews,scope=scope,links=links,
                    moments={moments[k]:g for k,g,_ in groups if sizes[g]>1})
````

</details>

<details>
<summary><code>m1/triprule.py</code></summary>

````python
# Use fixed local rules. Recompute only new arrivals and items whose supporting evidence changed.
"""本机固定规则。只有新入库和依据变化的项目参与增量计算。"""
from collections import Counter
from contextlib import ExitStack, closing
import io
import json
from pathlib import Path

from PIL import Image, ImageOps
from vision.detection import faces, people
from .curation import _state, publish, report
from .framing import Evidence
from . import frozen,scenery_cache,travel_check
from .travel_figure import framing_vote, confirm_framing, distant, small_face, body_view
from .ownmatch import OwnMatch, travel_candidate
from .personal import references
from .ranking import _measure
from .reader import Reader
from .review_order import write_order
from .regions import clear_frame
from .rescreen import connect, local_previews, preview
from .scenic import _initial

FILTER = '人像过滤 · '
CHECK = '他拍待核对 · '
ACCEPT = '他拍入选 · '
WORK_REVIEW = '风景待核对 · 旧记录有工作线索，请核对是否旅行风光'
WORK_PREFIX = ('同一时段','疑似工地','疑似设备','疑似会议',travel_check.LEGACY,travel_check.WORK)


def _rows(db):
    active = _state(db)
    # Consider only indexed photos. Manually added sources are eligible for selection but never supply
    # identity references.
    cols = ('c.kind,c.reason,c.quality,c.moment' if active else
            'NULL AS kind,NULL AS reason,NULL AS quality,NULL AS moment')
    join = ('''LEFT JOIN curation c ON c.pid=p.id AND c.digest=p.hash
            AND c.version=p.version AND c.original_ai=p.ai''' if active else '')
    return db.execute(f"""SELECT p.id,p.hash,p.version,p.ai,p.taken,p.label,p.score,p.sim,p.burst,
            p.meta,p.manual,p.manual_pick,p.analysis,max(l.name) AS name,{cols},
            max(CASE WHEN s.kind='phone' AND l.state='可用' THEN l.locator END) AS phone,
            max(s.kind='phone') AS camera_source,max(s.kind='cloud') AS cloud_source
          FROM photos p LEFT JOIN locations l ON p.id=l.pid LEFT JOIN sources s ON s.id=l.sid
          {join} GROUP BY p.id ORDER BY p.id""").fetchall()


def _original(db,reader,digest):
    # The isolated reader checks the digest first. On failure, ignore the file currently at that path.
    for path, in db.execute("""SELECT l.path FROM locations l JOIN sources s ON s.id=l.sid
            JOIN photos p ON p.id=l.pid WHERE s.kind IN ('cloud','phone','files','folder')
            AND p.hash=? AND l.state='可用' AND s.state!='离线' ORDER BY (s.kind='phone') DESC,l.id""",(digest,)):
        try:
            data=reader.ask('preview',(path,digest,True),timeout=25)
            with Image.open(io.BytesIO(data),formats=['JPEG']) as im:
                if max(im.size)<=5000:
                    return im.convert('RGB')
        except OSError:
            continue


def _filtered(reason):
    return ('其他',FILTER+reason,0)


def portrait_result(level,identity,quality):
    if identity.get('match'):
        if level=='pass':
            return ('单人照',ACCEPT+'单人中远景，风景明确，与 Camera 多日参考相似',quality)
        return ('待确认',CHECK+'本人相似，请核对是否为他拍中远景',quality)
    # Exclude clear mismatches, groups and selfies. Keep well-framed candidates with limited
    # references or clarity for review.
    if level in ('pass','unclear') and identity.get('reason','').startswith(('人脸不清晰','跨日参考不足')):
        return ('待确认',CHECK+'风景中远景，无法可靠判断是否本人',quality)
    return _filtered('本人或他拍证据不足')


class Run:
    def __init__(self,home,models,camera,rows,db,stack,stopped):
        self.home,self.models,self.camera=home,models,camera
        self.rows,self.db,self.stack=rows,db,stack
        self.stopped=stopped
        self._model=self._matcher=None
        self.cache=None
        self.reader=stack.enter_context(Reader(stopped))
        self.reference_missing=False

    @property
    def model(self):
        if self._model is None:
            self._model=Evidence(self.models)
        return self._model

    def match(self,r,im,ai,*,full_check=True):
        if self._matcher is None:
            self._matcher=self.stack.enter_context(OwnMatch(self.models))
            self.reference_missing=not (self.camera and references(
                self._matcher,self.home,self.rows,self.camera,self.stopped)['ready'])
        def check(image):
            return self._matcher.match(r['hash'],image,r['taken'],ai,rechecked=True)
        decision=check(im)
        if full_check and not decision['match'] and not self.reference_missing:
            full=_original(self.db,self.reader,r['hash'])
            if full is not None:
                with full:
                    if max(full.size)>max(im.size):
                        improved=check(full)
                        if not improved['reason'].startswith('人脸不清晰'):
                            decision=improved
                    # Full-frame resizing loses small faces. Inspect the same subject at native
                    # resolution with the original references.
                    if decision['reason'].startswith('人脸不清晰'):
                        net=self.model.engine
                        bodies=people(im,net.body,bounds=True)
                        if len(bodies)==1 and small_face(full,bodies[0],net):
                            with body_view(full,bodies[0]) as region:
                                decision=check(region)
        return decision

    def portrait(self,r,im,ai):
        evidence=self.model.measure(im,travel=True)
        level,why=framing_vote(evidence)
        if level=='reject':
            return _filtered(why)
        metrics,quality,issue=_measure(im.convert('L'))
        if issue or quality<40 or metrics['clipped']>.52 or metrics['sharpness']<16:
            return _filtered('画面清晰度或曝光不足')
        engine=self.model.engine
        with ImageOps.mirror(im) as mirror:
            heads=faces(mirror,engine.face)
            bodies=people(mirror,engine.body)
        if len(heads)>1 or len(bodies)>1 or (heads and bodies and abs(heads[0][1]-bodies[0][1])>.20):
            return _filtered('分区核对人数或主体不一致')
        if self.stopped():
            raise InterruptedError()
        clear=clear_frame(im,engine.body,engine.face,True,reconcile=True)
        consistent=bool(heads) and clear
        match=self.match(r,im,ai)
        if not consistent:
            if match.get('match'):
                if clear and bodies and level=='pass':
                    return ('待确认',CHECK+'本人相似，镜像中脸部不清晰，请核对',quality)
                return ('待确认',CHECK+'本人相似，请核对边缘是否有路人',quality)
            if clear and bodies and level=='pass':
                return portrait_result('unclear',match,quality)
            return _filtered('无法确定画面人数')
        if level=='border':
            if not match.get('match'):
                level='unclear'
            elif confirm_framing(self.model,im,evidence):
                level='pass'
        return portrait_result(level,match,max(1,min(100,round(quality))))

    def nature(self,r,ai):
        if self.cache is None:
            self.cache=self.stack.enter_context(closing(scenery_cache.open_cache(self.home)))
        result=scenery_cache.classify(self.cache,self.home,lambda:self.model,r,ai)
        work=bool(r['reason'] and r['reason'].startswith(WORK_PREFIX))
        if work and result[0]!='风景照' and not result[1].startswith(travel_check.PENDING):
            if r['reason'].startswith(('疑似工地','疑似设备','疑似会议')):
                return ('其他',r['reason'],0)
            return ('其他',travel_check.WORK+'现场记录，旅行线索不足',0)
        # If only the reflection reveals a person, apply the distant solo criteria and route the
        # result to manual review only.
        if (not work and result[1].startswith('风景待核对 · 可能有路人') and
                json.loads(r['meta']).get('front_lens') is not True):
            with preview(self.home,r['hash']) as im, ImageOps.mirror(im) as mirror:
                if not faces(im,self.model.engine.face) and not people(im,self.model.engine.body):
                    checked=self.distant(r,mirror,mirrored=True)
                    if checked[0]=='待确认':
                        return checked
        reconsider=result[0]=='其他' and result[1].startswith('题材过滤') and ai.get('scene')=='风景照'
        if work or result[1].startswith(travel_check.PENDING) or reconsider:
            if not scenery_cache.eligible(ai):
                return ('待确认',WORK_REVIEW,result[2]) if work else result
            evidence=travel_check.details(self.cache,self.home,lambda:self.model,r)
            verdict=travel_check.decide(evidence,work_hint=work,previously_rejected=reconsider)
            if not reconsider and (verdict[0]=='待确认' or evidence['people'][0] or work):
                detail=travel_check.further(self.cache,self.home,lambda:self.model,r,evidence)
                if detail['person']=='存疑' and verdict[0] in ('待确认','风景照') and not evidence['people'][2]:
                    checked=travel_check.inspect(self.cache,self.home,lambda:self.model,r)
                    detail=dict(detail,person=checked)
                return travel_check.resolve(evidence,detail,work_hint=work)
            return verdict
        return result

    def distant(self,r,im,*,mirrored=False):
        check=distant(self.model,im)
        if not check:
            return _filtered('远景人物或风景背景依据不足')
        body,quality=check
        # Crops can prompt review. A back view without an initially clear face cannot automatically
        # establish identity.
        # 局部复查只用于提示。初筛未检出清楚人脸时，不能将背影自动当作本人。
        detail=small_face(im,body,self.model.engine)
        if not detail and body[0]<.10:
            full=_original(self.db,self.reader,r['hash'])
            if full is not None:
                with full:
                    if mirrored and max(full.size)>max(im.size):
                        with ImageOps.mirror(full) as flipped:
                            detail=small_face(flipped,body,self.model.engine)
                    elif max(full.size)>max(im.size):
                        detail=small_face(full,body,self.model.engine)
        reason='远景人物较小，局部可见人脸，请核对是否本人' if detail else '疑似背影、侧身或远景，请确认是否本人单人风景'
        return ('待确认',CHECK+reason,quality)

    def classify(self,r,incremental):
        old=(r['kind'],r['reason'],r['quality'])
        if incremental and r['kind'] is not None:
            return old
        ai=json.loads(r['ai'])
        # Preserve verified landscapes and work exclusions. Keep earlier supplemental decisions in
        # force.
        if r['kind']=='风景照' and not any(ai.get(k) for k in ('people','subjects','faces','bodies')):
            return old
        if ai.get('people') or ai.get('faces') or ai.get('bodies') or ai.get('subjects'):
            if ai.get('label') in ('截图','文档','多人照'):
                return (ai['label'],FILTER+'多人、截图或文档',0)
            if max(ai.get(k) or 0 for k in ('people','subjects','faces','bodies'))>1:
                return ('多人照',FILTER+'检测到多人或路人',0)
            if json.loads(r['meta']).get('front_lens') is True:
                return _filtered('前置镜头拍摄')
            if r['kind'] and r['reason'].startswith(WORK_PREFIX):
                return old
            if ai.get('bodies')!=1 or ai.get('scene') not in ('单人照','风景照','其他'):
                return _filtered('缺少单人中远景依据')
            if ai.get('faces')==0 and ai.get('people')==1:
                with preview(self.home,r['hash']) as im:
                    return self.distant(r,im)
            if not travel_candidate(ai):
                return _filtered('缺少可靠单人信息')
            with preview(self.home,r['hash']) as im:
                return self.portrait(r,im,ai)
        if scenery_cache.eligible(ai) and r['label']!='低质量':
            return self.nature(r,ai)
        if r['kind'] and r['kind']!='单人照':
            return old
        outcome=_initial(ai)
        if outcome:
            label=r['label'] if r['label'] in ('截图','文档','其他','低质量','多人照') else '待确认'
            return (label,outcome['reason'],0)
        return ('低质量','画质不足，保留在全部照片',0)


def _candidate_order(engine,keys,*,recheck=False):
    """Reorder only pending possible matches. Leave categories and manual decisions untouched."""
    if recheck:
        for row in engine.rows:
            if row['hash'] not in keys:
                continue
            if engine.stopped():
                raise InterruptedError()
            try:
                with preview(engine.home,row['hash']) as im:
                    engine.match(row,im,json.loads(row['ai']))
            except (OSError,ValueError):
                continue
    return engine._matcher.ordered(keys) if engine._matcher else []


def refresh_order(home,models,camera):
    """Refresh only the review order on upgrade. Open the live library in read-only mode."""
    with ExitStack() as stack:
        db=stack.enter_context(closing(connect(home)))
        rows=_rows(db)
        active={r[0] for r in db.execute("""SELECT hash FROM library WHERE selected=0
            AND manual IS NULL AND manual_pick IS NULL AND kind='待确认'""")}
        keys=[r['hash'] for r in rows if r['hash'] in active and (r['reason'] or '').startswith(CHECK+'本人相似')]
        stack.enter_context(local_previews(home,include_imports=True))
        engine=Run(home,models,camera,rows,db,stack,lambda:False)
        order=_candidate_order(engine,keys,recheck=True)
    write_order(home,order)
    return {'待排序':len(keys),'已排序':len(order)}


def _landscape_target(r):
    if r['manual'] is not None or r['manual_pick'] is not None or not r['reason']:
        return False
    ai=json.loads(r['ai'])
    return scenery_cache.eligible(ai) and (
        (r['kind']=='待确认' and r['reason'].startswith(travel_check.PENDING))
        or (r['kind']=='其他' and r['reason'].startswith('题材过滤') and ai.get('scene')=='风景照'))


def run(home,models,camera,stopped=lambda:False,incremental=False,*,apply=True,landscapes=False,
        feedback=(),validate=None,reviews=()):
    home,models=Path(home),Path(models)
    decisions=[]
    counts=Counter()
    plan=None
    modern=(models/'field.npz').is_file()
    if (feedback or reviews) and not modern:
        raise ValueError('需要旅行题材模型才能应用个人核对结果')
    with ExitStack() as stack:
        db=stack.enter_context(closing(connect(home)))
        enabled=_state(db) and bool(db.execute(
            "SELECT 1 FROM settings WHERE k='travel_framing' AND v='v1'").fetchone())
        if (incremental or landscapes) and not enabled:
            raise ValueError('请先启用单人他拍规则')
        rows=_rows(db)
        locked=frozen.read(db)
        if locked and all(r['hash'] in locked for r in rows):
            return report(db)
        pending=any(r['kind'] is None and r['hash'] not in locked for r in rows)
        if landscapes and pending:
            raise ValueError('还有未完成初筛的照片，请先完成导入')
        changed=set() if landscapes or incremental else None
        if incremental and not feedback and not pending:
            return report(db)
        stack.enter_context(local_previews(home,stopped,include_imports=True))
        engine=Run(home,models,camera,rows,db,stack,stopped)
        for row in rows:
            if stopped():
                raise InterruptedError()
            if row['hash'] in locked and row['kind'] is None:
                # This image was kept manually before screening. Supply context without generating an
                # automatic verdict.
                decision=locked[row['hash']][0],'已锁定的人工核对结果',row['score']
            elif row['hash'] in locked or (landscapes and not _landscape_target(row)):
                decision=row['kind'],row['reason'],row['quality']
            else:
                decision=engine.classify(row,incremental or (modern and enabled))
                if changed is not None and (landscapes or row['kind'] is None):
                    changed.add(row['id'])
            decisions.append((row['id'],row['hash'],row['version'],row['ai'],*decision))
            reason=decision[1]
            if landscapes and row['id'] in changed:
                counts[decision[0]]+=1
            elif not landscapes and reason.startswith((FILTER,ACCEPT,CHECK)):
                counts[reason]+=1
        if modern:
            from .travel_select import prepare
            decisions,plan=prepare(engine,decisions,feedback,incremental,reviews=reviews)
        order=[]
        if apply and not landscapes:
            keys=[d[1] for d in decisions if d[1] not in locked and d[5].startswith(CHECK+'本人相似')]
            if not incremental or any(r['kind'] is None and r['hash'] in keys for r in rows):
                order=_candidate_order(engine,keys,recheck=incremental)
        missing=engine.reference_missing
    if stopped():
        raise InterruptedError()
    print('风景补筛汇总' if landscapes else '他拍筛选汇总',dict(counts),flush=True)
    result=publish(home,decisions,apply=apply,framing=True,changed=changed,plan=plan,validate=validate)
    if apply and order:
        try:
            write_order(home,order)
        except (OSError,ValueError):
            print('复核顺序未缓存，继续按本人相似候选优先显示。',flush=True)
    result['参考不足']=missing
    return result


if __name__=='__main__':
    import argparse
    import multiprocessing
    multiprocessing.freeze_support()
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument('home',type=Path)
    parser.add_argument('--models',type=Path,required=True)
    mode=parser.add_mutually_exclusive_group()
    mode.add_argument('--apply',action='store_true')
    mode.add_argument('--order-only',action='store_true',help='仅更新已通过本人比对的待核对照片顺序')
    parser.add_argument('--landscapes',action='store_true',help='只复查未手动决定的存疑风景和题材冲突照片')
    args=parser.parse_args()
    with closing(connect(args.home)) as source:
        row=source.execute("SELECT root FROM sources WHERE kind='phone'").fetchone()
        camera=Path(row[0]) if row else None
    if args.order_only:
        print(refresh_order(args.home,args.models,camera))
    else:
        print(run(args.home,args.models,camera,apply=args.apply,landscapes=args.landscapes))
````

</details>

<details>
<summary><code>m1/variant.py</code></summary>

````python
"""Group edits and bursts for display using existing previews. Keep source groups, manual choices and
files intact."""
from collections import defaultdict
from functools import lru_cache
import json
import re

import numpy as np
from PIL import Image

from vision.detection import people
from .ranking import VERSION, _read_cells, similar


# Dates may reflect export rather than capture. Use them as hints and verify the image itself.
_EDIT = re.compile(r'(?:^|[._ -])(?:meitu|snapseed|picsart|edit(?:ed)?|retouch(?:ed)?|'
                   r'修图|精修)(?=\d|[._ -]|$)|^IMG_E\d', re.I)
_FIELDS = ('sim', 'burst', 'moment')


def _descriptor(row):
    try:
        data = row['analysis']
        if not isinstance(data, dict):
            data = json.loads(data)
        if data['version'] != VERSION or not re.fullmatch('[0-9a-fA-F]{16}', data['phash']):
            return None
        ratio = float(data['aspect'])
        if not 0 < ratio < 100 or _read_cells(data)[:576].std() < 5:
            return None
        return int(data['phash'], 16), ratio, bool(_EDIT.search(row.get('name') or '')), data
    except (ValueError, TypeError, KeyError, OverflowError):
        return None


def _origin(row):
    if row.get('camera'):
        return 'camera'
    if row.get('cloud_only'):
        return 'cloud'


def _cloud_scene(a, b):
    """Extra landscape cues apply only to cloud supplements. Proximity in time or meaning alone cannot
    establish a duplicate.

    额外的风景配对线索只用于网盘补图。短时邻近与语义相似都不能独立认定重复。"""
    if not all(_origin(r) == 'cloud' and r['kind'] == '风景照' for r in (a, b)):
        return False
    if a['id'] in (b.get('scene_pair_ids') or ()) or b['id'] in (a.get('scene_pair_ids') or ()):
        return True
    if a.get('time') is None or b.get('time') is None:
        return False
    gap = abs(a['time'] - b['time'])
    return gap <= 12 or (gap <= 180 and bool(a.get('scene_family'))
                         and a['scene_family'] == b.get('scene_family'))


def _recent_scene(a, b):
    """Apply expanded comparisons only to landscape pairs that include a new photo. Leave old pairs
    unchanged."""
    if not (a.get('tailored') or b.get('tailored')) or a['kind'] != '风景照' or b['kind'] != '风景照':
        return False
    if a.get('time') is not None and b.get('time') is not None:
        return abs(a['time']-b['time']) <= 150
    return a.get('burst') is not None and a['burst'] == b.get('burst')


def _affinity(a, b):
    x, y = a.get('embedding'), b.get('embedding')
    if x is None or y is None:
        return None
    x, y = np.asarray(x), np.asarray(y)
    if x.shape != (512,) or y.shape != (512,):
        return None
    score = float(np.dot(x, y))
    return score if np.isfinite(score) else None


def _candidates(rows, descriptors):
    """Keep the original Camera range. Check cloud-only files for resaves and consecutive views of the
    same place."""
    buckets = defaultdict(list)
    source_bands = defaultdict(list)
    source_time = defaultdict(list)
    recent = defaultdict(list)
    # Accept one-way candidates. Ignore excluded records and invalid preview signatures.
    pairs = defaultdict(set)
    for i in descriptors:
        for j in rows[i].get('scene_pair_ids') or ():
            if i != j and j in descriptors and _cloud_scene(rows[i], rows[j]):
                pairs[max(i, j)].add(min(i, j))
    # Separate shots may lack a burst ID. Narrow the search by category, time and signature.
    by_time=defaultdict(list)
    for pid, (bits, ratio, edited, _) in descriptors.items():
        row = rows[pid]
        keys = [(row['kind'], k, row[k]) for k in _FIELDS if row.get(k) is not None]
        adjacent = {i for key in keys for i in buckets[key]}
        stamp=row.get('time')
        if stamp is not None:
            slot=int(stamp//12)
            for k in (slot-1,slot,slot+1):
                for other in by_time[row['kind'],k]:
                    if abs(stamp-rows[other]['time'])<=12:
                        adjacent.add(other)
            by_time[row['kind'],slot].append(pid)
            if row['kind']=='风景照':
                slot=int(stamp//150)
                tailored=bool(row.get('tailored'))
                for k in (slot-1,slot,slot+1):
                    for new in ((False,True) if tailored else (True,)):
                        for i in recent.get((k,new),()):
                            if _recent_scene(rows[i],row):
                                pairs[pid].add(i)
                recent[slot,tailored].append(pid)
        bands = [(row['kind'], k, bits >> k & 255) for k in range(0, 64, 8)]
        versions = {i for key in bands for i in buckets[key, True]}
        if edited:
            versions.update(i for key in bands for i in buckets[key, False])
        # Edited or shared copies can lose names, dates and group IDs. Use signatures to find
        # candidates, then verify visually.
        source = _origin(row)
        uploads = set()
        if source:
            for prior_source in (('cloud', 'camera') if source == 'cloud' else ('cloud',)):
                for _, k, byte in bands:
                    uploads.update(source_bands.get((prior_source, k, byte), ()))
                if stamp is not None:
                    slot = int(stamp // 180)
                    for k in (slot-1, slot, slot+1):
                        for other in source_time.get((prior_source, row['kind'], k), ()):
                            if abs(stamp-rows[other]['time']) <= 180:
                                adjacent.add(other)
            for _, k, byte in bands:
                source_bands[source, k, byte].append(pid)
            if stamp is not None:
                source_time[source, row['kind'], slot].append(pid)
        for i in sorted(adjacent | versions | uploads | pairs.get(pid, set())):
            prior, aspect = descriptors[i][:2]
            if max(ratio, aspect) > min(ratio, aspect) * 1.03:
                continue
            limit = 18 if i in adjacent else 7
            if i in uploads and row['kind'] == rows[i]['kind']:
                limit = max(limit, 12)
            # Motion and lighting affect low-frequency signatures. Align images only when there is
            # evidence of a burst.
            if (bits ^ prior).bit_count() <= limit or _cloud_scene(rows[i], row):
                yield i, pid
            elif _recent_scene(rows[i], row):
                affinity = _affinity(rows[i], row)
                if affinity is None or affinity >= .82:
                    yield i, pid
        for key in keys:
            buckets[key].append(pid)
        for key in bands:
            buckets[key, edited].append(pid)


def _corr(a, b):
    x, y = a - a.mean(), b - b.mean()
    return float((x * y).mean()) / max(1., float(x.std()) * float(y.std()))


def _replica(a, b):
    """Across categories or missing body boxes, merge only frames that agree almost pixel for pixel after
    resizing.

    跨分类或人体框缺失时，仅折叠压缩缩放后几乎逐像素一致的画面。"""
    if a is None or b is None or min(a[0].std(), b[0].std()) < 5:
        return False
    diff = np.abs(a[1]-b[1])
    return (diff.mean() <= 3 and diff.reshape(16, 5, 16, 5, 3).mean(axis=(1, 3)).max() <= 12
            and _corr(a[0], b[0]) >= .992)


def _features(im, portrait, engine):
    # Keep local detections and composition cues in memory for this comparison only. Persist no person
    # features.
    rgb = np.asarray(im.convert('RGB').resize((80, 80), Image.Resampling.LANCZOS),
                     dtype=np.float32)
    gray = np.asarray(im.convert('L').resize((80, 80), Image.Resampling.LANCZOS),
                      dtype=np.float32)
    box = subject = None
    if portrait and engine is not None:
        bodies = people(im, engine.body, bounds=True)
        if bodies and (len(bodies) == 1 or bodies[1][0] < .4 * bodies[0][0]):
            _, _, left, top, right, bottom = bodies[0]
            if (right-left)*im.width >= 10 and (bottom-top)*im.height >= 18:
                box = (left, top, right, bottom)
                rect = (left*im.width, top*im.height, right*im.width, bottom*im.height)
                with im.crop(rect) as crop:
                    subject = np.asarray(crop.convert('L').resize((40, 60)), dtype=np.float32)
    return gray, rgb, box, subject


def _same_pose(a, b):
    # Compare subject scale first, then body-aligned crops. Background similarity alone cannot settle
    # the match.
    # 先比较取景中的实际大小，再比较按人体框对齐的局部。不能只靠背景像素投票。
    x, y = a[2], b[2]
    if x is None or y is None:
        return False
    for k in (0, 1):
        u, v = x[k+2] - x[k], y[k+2] - y[k]
        if max(u, v) > 1.13 * min(u, v) or abs(x[k] + u/2 - y[k] - v/2) > .06:
            return False
    p, q = a[3], b[3]
    # Compare each body section so unchanged clothing, legs or backgrounds cannot hide a new
    # upper-body pose.
    if _corr(p, q) < .65:
        return False
    # Check each upper side separately for head turns or raised arms. Ignore areas with too little
    # texture.
    for left,right in ((3,20),(20,37)):
        head_arm=p[1:32,left:right]
        other=q[1:32,left:right]
        if min(head_arm.std(),other.std())>16 and _corr(head_arm,other)<.39:
            return False
    diff = np.abs((p - q) - np.median(p - q))
    if diff.reshape(6, 10, 4, 10).mean(axis=(1, 3)).max() > 58:
        return False
    for u, v in zip(np.split(p[:, 8:-8], 5), np.split(q[:, 8:-8], 5)):
        if min(u.std(), v.std()) > 9 and _corr(u, v) < .48:
            return False
    return True


def _aligned(a, b):
    """Compensate for hand shake with shifts of at most 5% per axis to preserve distinct compositions.

    补偿小幅手抖。为保留不同取景，只尝试横竖各 5% 以内的平移。"""
    anchor = a[0][4:76, 4:76]
    patches = np.lib.stride_tricks.sliding_window_view(b[0], anchor.shape)
    loss = np.abs(patches - anchor).mean(axis=(-2, -1))
    y, x = np.unravel_index(loss.argmin(), loss.shape)
    return anchor, patches[y, x], a[1][4:76, 4:76], b[1][y:y+72, x:x+72]


def _cloud_repeat(a, b):
    """For short landscape bursts, align by translation only. Zoom differences may represent separate
    compositions."""
    if a is None or b is None or min(a[0].std(), b[0].std()) < 5:
        return False
    # Estimate shifts on thumbnails and refine at comparison scale. Require at least 75% overlap.
    x, y = (v[0].reshape(40, 2, 40, 2).mean(axis=(1, 3)) for v in (a, b))
    anchor = x[5:35, 8:32]
    patches = np.lib.stride_tricks.sliding_window_view(y, anchor.shape)
    loss = np.minimum(np.abs(patches - anchor), 40).mean(axis=(-2, -1))
    top, left = np.unravel_index(loss.argmin(), loss.shape)
    dy, dx = 2*(top-5), 2*(left-8)
    focus = a[0][12:68, 18:62]
    region = b[0][10+dy:70+dy, 16+dx:64+dx]
    patches = np.lib.stride_tricks.sliding_window_view(region, focus.shape)
    loss = np.minimum(np.abs(patches - focus), 40).mean(axis=(-2, -1))
    top, left = np.unravel_index(loss.argmin(), loss.shape)
    dy, dx = dy+top-2, dx+left-2
    h, w = 80-abs(dy), 80-abs(dx)
    if h*w < 4800:
        return False
    # Compare the full overlap. Preserve changes in local detail, light or color even if a sky or
    # ridge matches.
    # 对齐整个重叠区，而非只比一段相似的天空或山脊。保留局部内容和光色明显不同的照片。
    def crop(im, top, left):
        t, l = max(top, 0), max(left, 0)
        return im[t:t+h, l:l+w]
    ga, gb = crop(a[0], -dy, -dx), crop(b[0], dy, dx)
    if _corr(ga, gb) < .72:
        return False
    diff = crop(a[1], -dy, -dx) - crop(b[1], dy, dx)
    def pool(im, size):
        t, l = h % size // 2, w % size // 2
        patch = im[t:t+h//size*size, l:l+w//size*size]
        return patch.reshape(h//size, size, w//size, size, *im.shape[2:]).mean(axis=(1, 3))
    colors = pool(diff, 8)
    if (np.abs(colors).mean() > 15 or np.abs(colors).max() > 66
            or np.ptp(colors, axis=2).max() > 34 or np.abs(diff).mean() > 24):
        return False
    # Sand, snow and sky may share colors. Verify finer contours as well.
    sa, sb = pool(ga, 4), pool(gb, 4)
    return (_corr(sa, sb) >= .90
            and _corr(np.concatenate([np.diff(sa, axis=k).ravel() for k in (0,1)]),
                      np.concatenate([np.diff(sb, axis=k).ravel() for k in (0,1)])) >= .60)


def _prairie_repeat(a,b):
    """Compare sky and grass coverage in successive distant views. Aspect ratios already separate
    panoramas."""
    if a is None or b is None or _corr(a[0],b[0])<.62:
        return False
    horizons=[]
    for rgb in (a[1],b[1]):
        sky=rgb[:,:,2]-rgb[:,:,0]>12
        grass=rgb[:,:,1]-rgb[:,:,2]>10
        if sky[:20].mean()<.66 or grass[-24:].mean()<.65:
            return False
        # Average small blocks to keep treetops and small clouds from skewing the overall outline.
        profile=(sky.astype(float)-grass).reshape(80,10,8).mean(2)
        horizons.append(np.cumsum(profile,axis=0).argmax(axis=0))
    delta=np.abs(horizons[0]-horizons[1])
    return bool(delta.mean()<=12 and delta.max()<=19 and
                np.abs(a[1]-b[1]).mean()<=44 and
                np.ptp((a[1]-b[1]).mean(axis=(0,1)))<24)


def _repeat_scene(a, b, affinity):
    """Compare scene contours for nearby shots. Allow brief local changes from fireworks and lasers at
    night."""
    if a is None or b is None or (affinity is not None and affinity < .82):
        return False
    dark = max(np.median(a[0]),np.median(b[0])) < 55
    # Limit night alignment to small shifts so isolated lights on dark backgrounds cannot match across
    # large distances.
    if not dark and _cloud_repeat(a,b):
        return True
    x, y, rgb, other = _aligned(a,b)
    if min(x.std(),y.std()) < 8:
        return False
    strong = affinity is not None and affinity >= .93
    delta = rgb-other
    if np.abs(delta).mean() > (22 if dark else 32) or np.ptp(delta.mean(axis=(0,1))) > 18:
        return False
    # Count only structured cells. Plain sky, dark areas and exhibition walls provide no useful
    # matching evidence.
    def cells(img):
        return img.reshape(8,9,8,9).transpose(0,2,1,3).reshape(8,8,-1)
    u, v = cells(x), cells(y)
    mean, other_mean = u.mean(2), v.mean(2)
    std, other_std = u.std(2), v.std(2)
    texture = np.maximum(std,other_std) > 9
    corr = ((u-mean[:,:,None])*(v-other_mean[:,:,None])).mean(2)/np.maximum(1,std*other_std)
    matched = texture & (corr>.56) & (np.abs(mean-other_mean)<25)
    n = matched.sum()
    if n < 8 or matched.any(0).sum()<4 or matched.any(1).sum()<2:
        return False
    ratio = n / texture.sum()
    if dark:
        # Light shows must share enough fixed scenery. A dark background alone cannot justify merging
        # frames.
        # 同场灯光秀须保留足够的固定实景，不能仅凭同一暗色背景折叠。
        return (ratio >= (.32 if strong else .46) and _corr(x,y) >= (.46 if strong else .63)
                and np.abs(mean-other_mean).mean()<16)
    colors = delta.reshape(8,9,8,9,3).mean(axis=(1,3))
    return (ratio >= (.41 if strong else .57) and _corr(x,y) >= (.62 if strong else .75)
            and _corr(mean,other_mean) >= (.86 if strong else .92)
            and np.abs(colors).mean() < 22 and np.percentile(np.abs(colors),95)<50)


def _same(a, b, portrait, version, strict):
    if a is None or b is None or min(a[0].std(), b[0].std()) < 5:
        return False
    # Keep strict color, brightness and regional checks for existing landscape groups. Check poses
    # separately.
    if not portrait and strict:
        # Preserve small fireworks and local light colors that global averages would hide.
        _,_,u,v=_aligned(a,b)
        shift=np.abs((u-v).reshape(12,6,12,6,3).mean(axis=(1,3)))
        return shift.max()<66 and shift.mean()<13
    # Allow overall color grading in edits while requiring very similar framing and edges.
    if version and _corr(a[0], b[0]) >= .972 and all(
            _corr(np.diff(a[0], axis=k), np.diff(b[0], axis=k)) >= .79 for k in (0, 1)):
        if not portrait or _same_pose(a, b):
            return True
        # If only one version shows a detected person, use pixel checks only for near-identical
        # images.
        if a[2] is None or b[2] is None:
            return np.abs(a[0]-b[0]).max() < 14
        return False
    if portrait and not _same_pose(a, b):
        return False
    x, y, rgb, other = _aligned(a, b)
    correlation = _corr(x, y)
    if correlation < .88:
        # Check coarse contours too, since foliage, ripples and night noise change fine textures.
        if correlation < .72 or _corr(x.reshape(24, 3, 24, 3).mean(axis=(1, 3)),
                                      y.reshape(24, 3, 24, 3).mean(axis=(1, 3))) < .94:
            return False
    # Preserve changes in architectural lighting, dawn or dusk colors, and distinct local details.
    delta = (rgb - other).reshape(6, 12, 6, 12, 3).mean(axis=(1, 3))
    if np.abs(delta).mean() > 13 or np.ptp(delta, axis=2).max() > 32:
        return False
    return np.abs(x-y).reshape(6, 12, 6, 12).mean(axis=(1, 3)).max() < 40


def _priority(row, box):
    quality = min(100, max(0, int(row.get('score') or 0)))
    # Apply small preference bonuses only to new arrivals. They must never outweigh a verified edit.
    taste = row.get('taste') if row.get('tailored') else None
    bonus = round((min(1.,max(0.,float(taste)))-.5)*80) if taste is not None else 0
    base = max(0, quality*8 + bonus)
    if box is None:
        return base
    left, top, right, bottom = box
    # Avoid clipping the subject first. Slightly favor centered or rule-of-thirds framing.
    gap = max(0., min(left, 1-right, top, 1-bottom))
    distance = min(abs((left + right) / 2 - x) for x in (1/3, .5, 2/3))
    return min(999, round(base + 130 * min(1., gap/.05) + 60 * max(0., 1-distance*5)))


def build_groups(rows, preview, engine):
    """Map photo ID to (lowest ID in the group, priority). Values of 1000 or more mark verified edits.
    For display only. Callers compare edit status first, then manual choices, favorites and
    composition scores.

    返回 {照片 id: (组内最小 id, 优先级)}。>=1000 表示核实匹配的修图版本。

    仅用于精选展示。由调用方先比较精修标志，再比较手动选择、收藏等偏好和构图分。
    """
    records = {r['id']: r for r in rows}
    result = {i: (i, 0) for i in records}
    descriptors = {}
    for pid in sorted(records):
        row = records[pid]
        if row['kind'] in ('单人照', '风景照') and row.get('manual_pick') != 0:
            data = _descriptor(row)
            if data is not None:
                descriptors[pid] = data

    priorities = {}

    @lru_cache(maxsize=64)
    def frame(i):
        try:
            with preview(records[i]['hash']) as im:
                features = _features(im, records[i]['kind'] == '单人照', engine)
                priorities[i] = _priority(records[i], features[2])
                return features
        except (OSError, ValueError):
            # Keep all variants visible when the cache is unavailable.
            return None

    # Build Camera groups first, add matching cloud copies, then group cloud-only bursts.
    # Process edits first at each step. Earlier cloud imports must not split existing Camera groups.
    matches = defaultdict(set)
    edges_by_stage = [[] for _ in range(6)]
    for i, j in _candidates(records, descriptors):
        if records[i].get('locked') and records[j].get('locked'):
            continue  # Existing groups are frozen. Do not decode or reorder pairs of old photos.
        sources = {_origin(records[i]), _origin(records[j])}
        stage = 0 if 'cloud' not in sources else 1 if 'camera' in sources else 2
        mixed = records[i]['kind'] != records[j]['kind']
        portrait = records[i]['kind'] == '单人照'
        strict = (not portrait and records[i].get('sim') is not None
                  and records[i]['sim'] == records[j].get('sim')
                  and similar(descriptors[i][3], descriptors[j][3]))
        a, b = frame(i), frame(j)
        if mixed:
            same = _replica(a, b)
        else:
            same = _same(a, b, portrait, descriptors[i][2] or descriptors[j][2], strict)
            if not same and _recent_scene(records[i],records[j]):
                same = _repeat_scene(a,b,_affinity(records[i],records[j]))
            elif not same and _cloud_scene(records[i], records[j]):
                same = _cloud_repeat(a, b)
                if not same and (i in records[j].get('prairie_pair_ids',())
                                 or j in records[i].get('prairie_pair_ids',())):
                    same = _prairie_repeat(a,b)
            if not same and portrait and stage and a and b and (a[2] is None or b[2] is None):
                same = _replica(a, b)
        if same:
            matches[j].add(i)
            matches[i].add(j)
            edges_by_stage[stage*2 + int(descriptors[i][2] == descriptors[j][2])].append((i, j))
    frame.cache_clear()
    # Require every pair to match. Similarity between A and B and between B and C cannot merge
    # distinct poses A and C.
    # 只有每对都相似才允许同组，避免 A 像 B、B 像 C 就把不同动作 A/C 一起折叠。
    groups = {i: {i} for i in matches}
    owner = {i: i for i in matches}
    for edges in edges_by_stage:
        for i, j in edges:
            a, b = sorted((owner[i], owner[j]))
            if a == b or not all(groups[a].issubset(matches[k]) for k in groups[b]):
                continue
            for pid in groups[b]:
                owner[pid] = a
            groups[a].update(groups.pop(b))
    for key, ids in groups.items():
        if len(ids) < 2:
            continue
        original = any(not descriptors[i][2] for i in ids)
        best=max(records[i].get('score') or 0 for i in ids)
        for i in ids:
            # A heavily degraded export must not automatically outrank a sharp original.
            usable=(records[i].get('score') or 0)>=max(38,best-20)
            result[i] = key, priorities[i] + (1000 if original and descriptors[i][2] and usable else 0)
    return result
````

</details>
