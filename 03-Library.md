# Photo indexing and local storage · 照片索引与本地存储

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m1/__init__.py</code></summary>

````python
"""Shanhe Shiguang photo library and curation."""
__version__ = "0.2.0"
````

</details>

<details>
<summary><code>m1/backend.py</code></summary>

````python
"""Desktop backend. The UI accesses the local library and worker processes handle source files."""
from __future__ import annotations
import io
import json
import os
from pathlib import Path
import re
import sqlite3
import threading
import time

from PIL import Image
from . import rotation, reimport, trash
from .reader import EXT,Reader,StopWork
from .library import Library,VERSION,PHONE,dumps,key,stamp,backup,url
from .ranking import analyze

LIVE=('扫描中','处理中')
SPEEDS={'节能':.45,'均衡':.04,'快速':0}

class Backend:
    library_type=Library
    friend=False
    def __init__(self,app_dir,data_dir):
        self.app=Path(app_dir)
        self.home=Path(data_dir)
        self.home.mkdir(parents=True,exist_ok=True)
        self.lock=threading.RLock()
        self.stop=threading.Event()
        self.exit_watch=threading.Event()
        self.watcher=None
        self.thread=None
        self.closed=False
        self.abort=False
        self.storage=None
        self.lib=self.library_type(self.home)
        self.reimport=None
        self.lib.cleanup_status=self._cleanup_status
        self._rotations=rotation.current(self.home)
        self.db=self.lib.db
        self.model=None
        self.start_time=None
        self.elapsed=0
        # Process only registered intake jobs while the desktop app is running.
        self.next_watch=time.monotonic()+(10 if 'incoming' in self.lib.config() else 600)
        self.sources_rev=-1
        self._generation=self.db.execute('PRAGMA data_version').fetchone()[0]
        self.curation_running=False
        self.curation_note=''
        self._review_gate=threading.Lock()
        self._review_desk=None
        self._review_writing=False

    def _cleanup_status(self,digest,event):
        cleanup=getattr(self.storage,'cleanup',None)
        return cleanup.status(digest,event) if cleanup else None

    def _cleanup_items(self,p):
        ids=p.get('ids')
        if (set(p)!={'ids'} or type(ids) is not list or not 1<=len(ids)<=50
                or any(type(i) is not int or not 0<i<2**63 for i in ids) or len(set(ids))!=len(ids)):
            raise ValueError('请在当前列表核对 1 至 50 张照片。')
        with self.lock:
            self._refresh_version()
            self.lib.refresh_trash()
            records=self.lib.recent_records()
            values={}
            query='SELECT id,hash FROM library WHERE selected=0 AND manual_pick=0 AND id IN ('+','.join('?'*len(ids))+')'
            for pid,digest in self.db.execute(query,ids):
                if pid in records:
                    values[pid]=self._cleanup_status(digest,records[pid])
            return dict(ok=True,items=[dict(id=i,cleanup=values.get(i)) for i in ids])

    def storage_idle(self):
        return (not self.closed and not self.exit_watch.is_set() and not self._review_writing
                and not self.curation_running and not (self.thread and self.thread.is_alive()))

    def start_watcher(self):
        """Schedule in the host process because WebView2 may suspend timers when minimized."""
        def run():
            while not self.exit_watch.wait(10):
                with self.lock:
                    if self.closed or self.exit_watch.is_set():
                        return
                    try:
                        self._check_watch()
                    except Exception:
                        # Do not retry during shutdown or while the local library is unavailable.
                        return
        with self.lock:
            if not self.watcher and not self.closed:
                self.watcher=threading.Thread(target=run,daemon=True,name='接收区定时检查')
                self.watcher.start()

    def close(self):
        self.exit_watch.set()
        if self.storage:
            self.storage.close()
        self.stop.set()
        if self.watcher:
            self.watcher.join(2)
        if self.thread and self.thread.is_alive():
            self.thread.join(16)
        with self.lock:
            if self.closed:
                return
            self.closed=True
            if not (self.thread and self.thread.is_alive()):
                self.db.close()
        # Release the import lock while waiting for reviews to finish to avoid deadlocking with
        # statistics refresh.
        with self._review_gate:
            if self._review_desk is not None:
                self._review_desk.close()
                self._review_desk=None

    def _desk(self):
        """The caller holds _review_gate. Reuse the review instance to preserve undo history."""
        if self._review_desk is None:
            from .reviewdesk import ReviewDesk
            if self.home.name!='m1':
                raise ValueError('请从当前项目的照片库打开复核')
            self._review_desk=ReviewDesk(self.home.absolute().parent)
        return self._review_desk

    def _review(self,p):
        action=p.get('action')
        payload=p.get('payload',{})
        fields={'list':{'view','folder','source','year','page','size','q','timeFilter','batch'},'detail':{'id'},
                'edit':{'ids','choice','place','time','theme','detail'},'undo':set(),
                'quickClassify':{'id','ids','choice'},'quickUndo':{'token'},
                'timeOptions':{'ids'},'timePhotos':{'ids','album','page'}}
        if (set(p)-{'action','payload'} or not isinstance(action,str) or action not in fields
                or not isinstance(payload,dict) or not set(payload)<=fields[action]):
            raise ValueError('无效的复核请求')
        if 'batch' in payload and (type(payload['batch']) is not int or not 0<payload['batch']<2**63):
            raise ValueError('请指定有效的导入批次')
        if action=='quickClassify':
            ids=[payload['id']] if 'id' in payload else payload.get('ids')
            if (set(payload) not in ({'id','choice'},{'ids','choice'})
                    or (payload.get('choice') not in ('me','nature','exclude')
                        and not (self.friend and payload.get('choice')=='group'))
                    or not isinstance(ids,list) or not 1<=len(ids)<=36
                    or any(type(i) is not int or not 0<i<2**63 for i in ids)
                    or len(set(ids))!=len(ids)):
                raise ValueError('请选择要分类的照片')
            payload={'ids':ids[:],'choice':payload['choice']}
        elif action=='quickUndo':
            if not isinstance(payload.get('token'),str) or not re.fullmatch('[a-f0-9]{32}',payload['token']):
                raise ValueError('撤销提示已失效')
        elif action in ('edit','timeOptions','timePhotos'):
            ids=payload.get('ids')
            if ((action=='edit' and set(payload) not in ({'ids','choice'},{'ids','place'},{'ids','time'},
                                                      {'ids','theme'},{'ids','theme','detail'}))
                    or (action!='edit' and set(payload)!=fields[action]) or not isinstance(ids,list)
                    or not 1<=len(ids)<=48 or any(type(i) is not int or i<=0 for i in ids)):
                raise ValueError('请选择要核对的照片')
            if 'theme' in payload:
                from m3.themes import THEMES
                if payload['theme'] not in THEMES:
                    raise ValueError('请选择有效的风景题材')
            if 'time' in payload:
                t=payload['time']
                if (not isinstance(t,dict) or set(t)-{'mode','value','album'} or
                        not all(isinstance(v,str) and len(v)<=40 for v in t.values())):
                    raise ValueError('请检查时间信息')
            place=payload.get('place')
            if place is not None and (not isinstance(place,dict)
                    or set(place)-{'province','city','area','spot'}):
                raise ValueError('请检查地点信息')
        elif action=='detail' and type(payload.get('id')) is not int:
            raise ValueError('请提供照片编号')
        data=payload.get('place') or {}
        texts=[value for name,value in payload.items() if name not in ('ids','place','time','id','page','size','batch')]
        for value in texts+list(data.values())+list(payload.get('time',{}).values()):
            if not isinstance(value,str) or re.match(r'(?i)^\s*([a-z]:|file:|[\\/])',value):
                raise ValueError('复核只接受照片编号和文字，请勿传入路径')
        if any(type(payload[k]) is not int for k in ('page','size') if k in payload):
            raise ValueError('请检查分页参数')
        with self._review_gate:
            writing=(action in ('edit','undo','quickClassify','quickUndo') or
                     action=='list' and getattr(self._review_desk,'pending_sync',False))
            with self.lock:
                if self.closed or self.exit_watch.is_set():
                    raise ValueError('照片库正在关闭')
                if writing and self.curation_running:
                    raise ValueError('请等本轮复筛完成后再保存核对结果')
                self._review_writing=writing
            try:
                return self._desk().call(action,payload)
            finally:
                if writing:
                    with self.lock:
                        self._review_writing=False
                        # Refresh the library even if trip sync lags behind a saved classification.
                        if not self.closed:
                            self.lib.touch()

    def _infer(self,preview):
        if self.model is None:
            from vision import Classifier
            self.model=Classifier(self.app/'.models',threads=2)
        with Image.open(io.BytesIO(preview)) as im:
            rgb=im.convert('RGB')
        pred=self.model.predict(rgb)
        return pred,analyze(rgb,pred)

    def import_m0(self,base):
        """Migration only. Preserve phone copies already decoded by M0 for offline use."""
        from .reader import jpeg
        if self.thread and self.thread.is_alive():
            raise ValueError('请先结束当前任务')
        results=json.loads((base/'results.json').read_text(encoding='utf8'))
        plan=json.loads((base/'sample.json').read_text(encoding='utf8'))['files']
        sid=self.db.execute("SELECT id FROM sources WHERE kind='phone'").fetchone()[0]
        n=0
        for i,r in results.items():
            digest=r.get('hash','')
            if not r.get('unchanged') or 'thumb_s' not in r or not re.fullmatch('[a-f0-9]{64}',digest):
                continue
            if self.db.execute('SELECT 1 FROM locations l JOIN photos p ON p.id=l.pid WHERE l.sid=? AND p.hash=?',(sid,digest)).fetchone():
                continue
            f=plan[int(i)]
            name=f['name']
            if Path(name).name!=name or ':' in name:
                continue
            preview=(base/'thumbs'/(digest+'.jpg')).read_bytes()
            with Image.open(io.BytesIO(preview)) as im:
                if max(im.size)>640 or im.getexif():
                    continue
                small=jpeg(im,312,83)
            pred,a=self._infer(preview)
            meta={k:r.get(k) for k in ('date','gps','alt','format','orientation')}
            with self.lock,self.db:
                self.lib.write_cache(digest,preview,small)
                self.lib.save(sid,str(Path(PHONE)/name),f['size'],f['mtime'],digest,(meta,pred,a),True)
                n+=1
        return n

    def _last(self):
        return self.db.execute('SELECT * FROM jobs ORDER BY id DESC LIMIT 1').fetchone()

    def _seconds(self):
        return self.elapsed+(time.monotonic()-self.start_time if self.start_time else 0)

    def _check_watch(self):
        if not self.exit_watch.is_set() and time.monotonic()>=self.next_watch:
            self.next_watch=time.monotonic()+600
            self._watch_tick()

    def _refresh_version(self):
        current=rotation.current(self.home)
        if self._rotations!=current:
            self._rotations=current
            self.lib.touch()
        generation=self.db.execute('PRAGMA data_version').fetchone()[0]
        if generation!=self._generation:
            self._generation=generation
            self.lib.touch()

    def _trash(self,p,restore,*,purge=False):
        with self._review_gate,self.lock:
            if self.closed or self.exit_watch.is_set():
                raise ValueError('照片库正在关闭。')
            if self.curation_running or self.db.in_transaction:
                raise ValueError('照片库正在更新，请稍后重试。')
            # Serialize version and content checks with imports and other windows using this library.
            # Read SQLite without committing changes. Visibility flags live only in a separate
            # manifest.
            self.db.execute('BEGIN IMMEDIATE')
            try:
                self._refresh_version()
                return self.lib.change_trash(p,restore,purge=purge)
            finally:
                self.db.rollback()

    def _restore_recent(self,p):
        from . import recent
        ids=p.get('ids')
        if (set(p)!={'ids','revision'} or type(p['revision']) is not int
                or not isinstance(ids,list) or not 1<=len(ids)<=500
                or any(type(i) is not int or not 0<i<2**63 for i in ids) or len(set(ids))!=len(ids)):
            raise ValueError('请在当前列表选择 1 至 500 张照片。')
        with self._review_gate,self.lock:
            if self.closed or self.exit_watch.is_set():
                raise ValueError('照片库正在关闭。')
            if self.curation_running or self.db.in_transaction:
                raise ValueError('照片库正在更新，请稍后重试。')
            desk=self._desk() if self.home.name=='m1' else None
            with self.db as db:
                db.execute('BEGIN IMMEDIATE')
                self._refresh_version()
                self.lib.refresh_trash()
                if p['revision']!=self.lib.display_revision:
                    raise ValueError('照片库已变化，请刷新后重新选择。')
                records=recent.history(db,self.lib.trashed,self.lib.prior_picks)
                if any(i not in records for i in ids):
                    raise ValueError('所选照片已更改或不在最近取消收录中，请刷新。')
                if desk:
                    desk._protect()
                else:
                    from .album_review import _backup
                    _backup(self.home.absolute()/'travel.sqlite3')
                recent.restore(db,ids,records)
            self.lib.touch()
            result=dict(ok=True,count=len(ids),revision=self.lib.display_revision)
            if desk:
                if desk.quick and any(row['id'] in ids for row in desk.quick[1]):
                    desk.quick=None
                if desk.last and desk.last[0]=='choice' and set(ids).intersection(desk.last[1]):
                    desk.last=None
                desk.pending_sync=True
                try:
                    desk._sync()
                except Exception:
                    result['notice']='已恢复收录，地点索引将在下次复核时重试同步。'
            return result

    def _batch_rows(self, job):
        if type(job) is not int or not 0 < job < 2**53 or not self.db.execute(
                'SELECT 1 FROM jobs WHERE id=?', (job,)).fetchone():
            raise ValueError('导入批次不可用')
        self.lib.refresh_trash()
        return self.db.execute("""SELECT p.id,p.hash,p.bytes,p.selected
            FROM job_photos j JOIN library p ON p.id=j.pid
            WHERE j.job=? AND m1_trashed_at(p.hash) IS NULL""", (job,)).fetchall()

    def _batch_stored(self, rows):
        # This reports matching copy sizes only. Full verification still runs against the original
        # file store.
        from m7.vault import iter_originals
        if not rows:
            return set()
        candidates={row['hash']:row['bytes'] for row in rows}
        damaged=set(self.storage.damaged) if self.storage else set()
        return {h for path,h in iter_originals(self.home.absolute().parent)
                if h in candidates and h not in damaged and path.stat().st_size==candidates[h]}

    def _batch_summary(self, query):
        if set(query)!={'batch'}:
            raise ValueError('请指定导入批次')
        job=query['batch']
        with self.lock:
            self._refresh_version()
            revision=self.lib.display_revision
            rows=self._batch_rows(job)
        selected={r['hash'] for r in rows if r['selected']}
        try:
            saved=self._batch_stored(rows)
        except (ValueError, OSError):
            saved=None
        # Count in a separate read-only review session. Release both locks before listing originals.
        pending=None
        if not rows:
            pending=0
        elif self.home.name=='m1':
            from .reviewdesk import Problem
            try:
                with self._review_gate:
                    if not self.closed and not self.exit_watch.is_set():
                        pending=self._desk().batch_pending(job)
            except (Problem, ValueError, OSError, sqlite3.Error):
                pass
        return dict(ok=True,batch=job,revision=revision,available=len(rows),
                    picked=len(selected),pending=pending,
                    stored=None if saved is None else len(saved),
                    savedPicks=None if saved is None else len(selected & saved))

    def _status(self):
        self._check_watch()
        self._refresh_version()
        counts=self.lib.groups()
        row=self._last()
        job=None
        if row:
            job=dict(row)
            job.pop('plan')
            if job['state'] in LIVE and self.start_time:
                job['seconds']=round(self._seconds(),1)
            job['remaining']=round(job['seconds']*(job['total']-job['done'])/job['done']) if job['done'] and job['state']=='处理中' else None
        cfg=self.lib.config()
        if self.sources_rev!=self.lib.display_revision:
            self.src_status=[dict(r) for r in self.db.execute("""SELECT id,name,root AS path,state,last,kind,
                 (SELECT count(distinct l.pid) FROM locations l JOIN photos p ON p.id=l.pid
                   WHERE l.sid=s.id AND m1_trashed_at(p.hash) IS NULL) AS count
                 FROM sources s ORDER BY id""")]
            for source in self.src_status:
                source['watch']=cfg.get('watch_'+str(source['id']))=='1'
                if source['kind']=='cloud' and 'incoming' in cfg:
                    incoming=json.loads(cfg['incoming'])
                    path=key(str(Path(source['path'])/incoming['folder']))+os.sep
                    processed=self.db.execute("""SELECT count(*) FROM locations WHERE sid=?
                        AND substr(locator,1,?)=? AND state='可用'""",(source['id'],len(path),path)).fetchone()[0]
                    source.update(expected=incoming['expected'],processed=processed)
            self.sources_rev=self.lib.display_revision
        history=[dict(r) for r in self.db.execute("""SELECT id,created,current,state,added,duplicates,skipped,
             errors,done,total,(SELECT count(*) FROM job_photos jp JOIN photos p ON p.id=jp.pid
                  WHERE jp.job=j.id AND m1_trashed_at(p.hash) IS NULL) AS available
             FROM jobs j ORDER BY id DESC LIMIT 20""")]
        purged=self.reimport.offer(job,self.storage_idle()) if self.reimport else None
        return dict(counts=counts,sources=self.src_status,history=history,job=job,purged=purged,
                    cleanupRevision=getattr(getattr(self.storage,'cleanup',None),'revision',0),
                    storedCount=getattr(self.storage,'stats',{}).get('stored'),
                    savingOriginals=bool(self.storage and self.storage.busy and self.storage.job['mode']=='sync'),
                    speed=cfg['speed'],
                    curation=self._curation_status(),
                    **self.lib.cache_status(),limitMB=int(cfg['limitMB']),revision=self.lib.display_revision,
                    notice=row['notice'] if row else '')

    def _camera(self):
        from .reference_store import camera_root
        return camera_root(self.db, self.home)

    def _camera_count(self):
        from . import reference_store
        try:
            if not reference_store.present(self.home):
                return 0
            path = self.home / reference_store.FILE
            info = path.stat()
            stamp = info.st_ino,info.st_size,info.st_mtime_ns
            if getattr(self, '_reference_stamp', None) != stamp:
                self._reference_count = reference_store.validate(path)
                self._reference_stamp = stamp
            return self._reference_count
        except (OSError, ValueError):
            return -1

    def _curation_status(self):
        from . import frozen
        active=bool(self.db.execute("SELECT 1 FROM sqlite_master WHERE type='table' AND name='curation'").fetchone())
        framing=active and bool(self.db.execute(
            "SELECT 1 FROM settings WHERE k='travel_framing' AND v='v1'").fetchone())
        locked=active and frozen.active(self.db)
        pending=0
        if active:
            # Skip photos locked by hand during initial screening. Reapply normal checks when
            # unlocked.
            exclude_locked=(' AND NOT EXISTS(SELECT 1 FROM travel_frozen f WHERE f.digest=p.hash)'
                            if locked else '')
            pending=self.db.execute("""SELECT count(*) FROM photos p LEFT JOIN curation c
                ON p.id=c.pid AND p.hash=c.digest AND p.version=c.version AND p.ai=c.original_ai
                WHERE c.pid IS NULL"""+exclude_locked).fetchone()[0]
        result=dict(active=active,framing=framing,running=self.curation_running,notice=self.curation_note,
                    pending=pending,available=self._camera() is not None,referenceCount=self._camera_count())
        if locked:
            result['protected']=self.db.execute('SELECT count(*) FROM travel_frozen').fetchone()[0]
            result['personalized']=(self.home/'selection-preferences.json').is_file()
        return result

    def _curate(self,p):
        if self.storage and self.storage.busy:
            raise ValueError('请等照片存储任务完成后再操作')
        if set(p)!={'mode'} or p['mode'] not in ('personal','undo'):
            raise ValueError('请选择精选方式')
        if self._review_writing:
            raise ValueError('请先等待核对结果保存完成')
        if self.thread and self.thread.is_alive():
            raise ValueError('请等当前导入或复筛完成')
        undo=p['mode']=='undo'
        camera=self._camera()
        if not undo and camera is None:
            raise ValueError('未找到可用的手机 Camera 来源')
        if undo and not self._curation_status()['active']:
            raise ValueError('当前已是原规则')
        self.curation_running=True
        self.curation_note='正在恢复原规则' if undo else '正在重新精选纯风景和本人他拍风景照'
        self.stop.clear()
        self.thread=threading.Thread(target=self._run_curation,args=(camera,undo),daemon=True,
                                     name='离线精选')
        self.thread.start()
        return {}

    def _run_curation(self,camera,undo,incremental=False):
        task='恢复原规则' if undo else '增量精选' if incremental else '重新精选'
        note=f'{task}中断，已保留原精选'
        try:
            if self.stop.is_set() or self.exit_watch.is_set():
                return
            if undo:
                from .curation import publish
                publish(self.home,[],True,True)
                note='已恢复原规则，已停止自动增量精选'
            else:
                from .triprule import run
                # In packaged builds self.app points to app resources. Models sit alongside .private.
                models=self.home.parent.parent/'.models'
                if not models.is_dir() and (self.app/'.models'/'field.npz').is_file():
                    # An isolated development library can share verified offline models with the
                    # application.
                    models=self.app/'.models'
                result=run(self.home,models,camera,
                           stopped=self.stop.is_set,incremental=incremental)
                note=f"{task}完成，共精选 {result['合计']} 张"
                if result.get('参考不足'):
                    note+='。本人参考不足，符合他拍构图的单人照请手动核对'
        except (StopWork,InterruptedError):
            pass
        except Exception:
            note=(f'{task}未完成，请检查本机模型、预览和磁盘空间后重试。已保留原精选'
                  if not undo else '恢复原规则未完成，请检查照片库和磁盘空间后重试')
        finally:
            with self.lock:
                self.curation_running=False
                self.curation_note=note
                self.lib.touch()

    def _after_import(self):
        # Wait for manual review saves without holding the import lock, as in _review.
        with self._review_gate,self.lock:
            if self.closed or self.exit_watch.is_set() or self.stop.is_set():
                return
            status=self._curation_status()
            if not status['framing'] or not status['pending']:
                return
            camera=self._camera()
            self.curation_running=True
            self.curation_note=f"正在按纯风景和本人他拍规则补筛 {status['pending']} 张照片"
        # Reuse the import thread and preserve the stop signal, import results and intake plan.
        self._run_curation(camera,False,incremental=True)

    def _watch_tick(self):
        if self.storage and self.storage.busy:
            return
        if self.closed or (self.thread and self.thread.is_alive()):
            return
        last=self._last()
        if last and last['state']=='已暂停':
            return
        if self.reimport and self.reimport.pending():
            return
        if self._plan('watched',{}):
            self._begin('watched',{})

    def resume_incoming(self,job_id):
        """Resume only the named cloud import during a desktop upgrade. Leave other paused imports alone."""
        with self.lock:
            last=self._last()
            if (not last or last['id']!=job_id or last['state']!='已暂停'
                    or self.thread and self.thread.is_alive()):
                return False
            plan=json.loads(last['plan'])
            incoming=json.loads(self.lib.config().get('incoming','null'))
            src=self.db.execute("SELECT id,root FROM sources WHERE kind='cloud'").fetchone()
            if not src or not incoming or len(plan)!=1:
                return False
            current=self._plan('watched',{})
            part=plan[0]
            expected=Path(src['root'])/incoming['folder']
            if (part.get('sid')!=src['id'] or part.get('roots')!=[str(expected)]
                    or part.get('old') or part.get('complete') or part.get('offline')
                    or not any(row['sid']==src['id'] and row['roots']==part['roots'] for row in current)):
                return False
            backup(self.db,self.home)
            # Keep imported, deduplicated and skipped counts. Retry live photos rejected by the
            # previous decoder in place.
            with self.db:
                changed=self.db.execute("""UPDATE queue SET done=0,error=''
                    WHERE job=? AND sid=? AND done=1 AND error<>''
                    AND lower(substr(path,-5))='.livp'""",(job_id,src['id'])).rowcount
                if changed>last['done'] or changed>last['errors']:
                    raise ValueError('任务计数不一致，请在照片库核对')
                if changed and changed==last['errors']:
                    part['failed']=False
                self.db.execute('UPDATE jobs SET done=done-?,errors=errors-?,plan=? WHERE id=?',
                                (changed,changed,dumps(plan),job_id))
            self._begin('resume',{})
            return True

    def track_download(self,folder,expected):
        """Register a local batch already submitted through the official cloud client."""
        with self.lock,self.db:
            src=self.db.execute("SELECT id,root FROM sources WHERE kind='cloud'").fetchone()
            root=Path(src['root'])
            if not 0<int(expected)<=1000000 or Path(folder).parent!=root or Path(folder).name in ('.','..'):
                raise ValueError('请选择网盘接收区内独立的批次目录')
            previous=self.lib.config().get('incoming')
            if previous and json.loads(previous)['folder']!=Path(folder).name:
                raise ValueError('请先核对已有接收批次')
            info=dict(folder=Path(folder).name,expected=int(expected))
            self.db.executemany('INSERT OR REPLACE INTO settings VALUES(?,?)',
                [('incoming',dumps(info)),('watch_'+str(src['id']),'1')])
            self.lib.touch()

    def _plan(self,action,p):
        if action=='watched':
            incoming=json.loads(self.lib.config().get('incoming','null'))
            result=[]
            for src in self.db.execute("""
                SELECT s.* FROM sources s JOIN settings ON k='watch_'||s.id AND v='1'
                WHERE s.kind IN ('folder','cloud') AND s.state!='离线' ORDER BY s.id"""):
                root=Path(src['root'])
                if src['kind']=='cloud' and incoming:
                    root=root/incoming['folder']
                    if root.parent!=Path(src['root']) or root.name in ('.','..'):
                        continue
                result.append(dict(sid=src['id'],roots=[str(root)]))
            return result
        if action=='relink':
            sid=int(p['source'])
            src=self.db.execute("SELECT * FROM sources WHERE id=? AND kind='phone'",(sid,)).fetchone()
            paths=p.get('paths',[])
            if not src or len(paths)!=1 or not isinstance(paths[0],str):
                raise ValueError('请在手机来源选择相机文件夹')
            root=Path(os.path.normpath(paths[0]))
            if (not root.is_absolute() or root==Path(root.anchor) or str(root).startswith('\\\\')
                    or ':' in str(root)[2:] or self.home==root or self.home in root.parents
                    or root.is_relative_to(self.home.parent/'m7')):
                raise ValueError('请选择手机相机文件夹')
            if self.db.execute('SELECT 1 FROM sources WHERE locator=? AND id!=?',(key(root),sid)).fetchone():
                raise ValueError('该目录已单独登记，请直接扫描已有来源')
            return [dict(sid=sid,roots=[str(root)],old=src['root'])]
        if action=='import':
            selected=p.get('paths',[])
            if not isinstance(selected,list) or not selected:
                raise ValueError('请选择照片或文件夹')
            ids={}
            for path in selected:
                if not isinstance(path,str) or not os.path.isabs(path) or '\x00' in path:
                    raise ValueError('路径无效')
                path=os.path.normpath(path)
                obj=Path(path)
                if str(obj)==obj.anchor or path.startswith('\\\\') or ':' in path[2:] or self.home==obj or self.home in obj.parents or obj.is_relative_to(self.home.parent/'m7'):
                    raise ValueError('请选择具体的本机照片目录，不能扫描整盘或程序缓存')
                file=obj.suffix.lower() in EXT
                if file:
                    root=str(obj.parent)
                    # Queue only explicitly selected files, never the entire parent folder.
                    sid=self.db.execute('SELECT id FROM sources WHERE locator=?',(key(root),)).fetchone()
                    if sid:
                        sid=sid[0]
                    else:
                        sid=self.lib.ensure(obj.parent.name+' · 已选照片',root,'files')
                    ids.setdefault(sid,[]).append(path)
                elif obj.suffix.lower() in {'.mp4','.mov','.avi','.zip','.pdf','.exe','.doc','.txt'}:
                    continue
                else:
                    sid=self.lib.ensure(obj.name,path,'folder')
                    self.db.execute("UPDATE sources SET kind='folder',name=? WHERE id=? AND kind='files'",(obj.name,sid))
                    ids[sid]=[path]
            if not ids:
                raise ValueError('未选择支持的图片，视频和文档将跳过')
            for sid,paths in ids.items():
                if self.db.execute('SELECT kind FROM sources WHERE id=?',(sid,)).fetchone()[0]=='files':
                    name='paths_'+str(sid)
                    old=json.loads(self.lib.config().get(name,'[]'))
                    self.db.execute('INSERT OR REPLACE INTO settings VALUES(?,?)',(name,dumps(list(dict.fromkeys(old+paths)))))
            return [dict(sid=s,roots=list(dict.fromkeys(v)),verify=any(Path(f).suffix.lower() in EXT for f in v))
                    for s,v in ids.items()]
        sid=int(p.get('source',0))
        rows=self.db.execute("SELECT * FROM sources WHERE ?=0 OR id=? ORDER BY (kind='phone'),id",(sid,sid))
        cfg=self.lib.config()
        return [dict(sid=r['id'],verify=bool(p.get('verify')),roots=[r['root']] if r['kind']!='files' else json.loads(cfg.get('paths_'+str(r['id']),'[]'))) for r in rows]

    def _begin(self,action,p):
        if self.storage and self.storage.busy:
            raise ValueError('请等照片存储任务完成后再导入')
        if self.thread and self.thread.is_alive():
            raise ValueError('当前任务仍在运行，请等待或暂停')
        last=self._last()
        if last and last['state']=='已暂停' and action!='resume':
            raise ValueError('请先继续或取消已暂停的任务')
        db=self.db
        self.lib.refresh_trash()
        deleted={k for k,v in self.lib.trashed.items() if v==trash.PURGED} if action=='import' else set()
        with db:
            if action=='resume' and last and last['state']=='已暂停':
                jid=last['id']
                plan=json.loads(last['plan'])
                self.elapsed=last['seconds']
                db.execute("UPDATE jobs SET state='扫描中',notice='' WHERE id=?",(jid,))
            else:
                if action in ('resume','retry'):
                    if not last or last['state'] not in ('有失败','等待重连'):
                        raise ValueError('没有需要重试的任务')
                    plan=[{k:v for k,v in r.items() if k in ('sid','roots','old','verify')} for r in json.loads(last['plan']) if r.get('failed')]
                else:
                    plan=self._plan(action,p)
                if not plan:
                    raise ValueError('尚无可扫描的来源')
                jid=db.execute("INSERT INTO jobs(plan,state,created) VALUES(?,'扫描中',?)",(dumps(plan),stamp())).lastrowid
                self.elapsed=0
            batch=reimport.Reimport(self.home,jid,deleted) if deleted else None
        self.reimport=batch
        self.stop.clear()
        self.abort=False
        self.start_time=time.monotonic()
        self.thread=threading.Thread(target=self._run,args=(jid,plan),daemon=True,name='照片导入')
        self.thread.start()
        self.lib.touch()
        return dict(id=jid)

    def _inventory(self,reader,jid,part,plan):
        db=self.db
        sid=part['sid']
        not_allowed=[key(self.home),key(self.app/'.models'),key(self.home.parent/'thumbs'),
                     key(self.home.parent/'m7')]
        if self.friend:
            not_allowed.extend([key(self.home.parent),key(self.home.parent/'m9')])
        faults=0
        ready=False
        for root in part['roots']:
            if Path(root).is_relative_to(self.home.parent/'m7'):
                raise ValueError('独立原片库不能作为导入来源')
            try:
                batch=reader.ask('walk',(root,not_allowed),10)
                ready=True
                while batch is not None:
                    paths,failed=batch
                    faults+=failed
                    if paths:
                        with self.lock,db:
                            rows=[(jid,sid,path,key(path),size,mtime) for path,size,mtime in paths]
                            before=db.total_changes
                            db.executemany('INSERT OR IGNORE INTO queue(job,sid,path,locator,size,mtime) VALUES(?,?,?,?,?,?)',rows)
                            db.execute('UPDATE jobs SET total=total+? WHERE id=?',(db.total_changes-before,jid))
                    batch=reader.ask('next',timeout=10)
            except TimeoutError:
                faults+=1
                break
            except OSError:
                faults+=1
                if faults>=3:
                    break
        with self.lock,db:
            if 'old' in part and ready:
                chosen=part['roots'][0]
                if not db.execute('SELECT 1 FROM queue WHERE job=? AND sid=? LIMIT 1',(jid,sid)).fetchone():
                    ready=False
                    faults+=1
                else:
                    db.execute("UPDATE sources SET root=?,locator=?,name=? WHERE id=?",
                               (chosen,key(chosen),Path(chosen).drive.rstrip(':')+'盘 · 手机相机',sid))
                    if key(chosen)!=key(part['old']):
                        db.execute("UPDATE locations SET state='待重新关联' WHERE sid=?",(sid,))
                    self.lib.touch()
            part.update(walked=True,failed=bool(faults),offline=not ready)
            db.execute('UPDATE jobs SET plan=?,errors=errors+? WHERE id=?',(dumps(plan),faults,jid))
        return ready

    def _one(self,reader,item,part):
        db=self.db
        sid,path,size,mtime=(item[k] for k in ('sid','path','size','mtime'))
        with self.lock:
            old=db.execute("""SELECT p.id,p.version,p.cached,p.hash FROM locations l JOIN photos p ON p.id=l.pid
               WHERE l.sid=? AND l.locator=? AND l.size=? AND l.mtime=? AND l.state='可用'""",
               (sid,item['locator'],size,mtime)).fetchone()
            # For a previously deleted path, verify content beyond size and modification time. Keep
            # other shortcuts.
            # 曾彻底删除的旧路径不能靠文件大小和修改时间推断内容。其余去重快速路径不变。
            if (old and not (self.reimport and old['hash'] in self.reimport.deleted)
                    and not part.get('verify') and 'old' not in part and old['version']==VERSION
                    and not old['cached'] and (self.lib.small/(old['hash']+'.jpg')).is_file()):
                return 'skipped'
        digest=reader.ask('hash',(path,size,mtime))
        with self.lock:
            row=db.execute('SELECT cached,version,id FROM photos WHERE hash=?',(digest,)).fetchone()
            if row and self.lib.trashed.get(digest)==trash.PURGED:
                if self.reimport:
                    self.reimport.match(item,row['id'],digest)
                return 'skipped'
        info=None
        if not row or row['cached'] or row['version']!=VERSION or not (self.lib.small/(digest+'.jpg')).is_file():
            meta,preview,small=reader.ask('decode',timeout=25)
            pred,a=self._infer(preview)
            info=(meta,pred,a)
        with self.lock,db:
            if 'old' in part and key(part['old'])!=key(part['roots'][0]):
                # Relink automatically only when the relative path and content both match. Leave
                # sources untouched.
                # 只有同相对路径、相同内容的原件才能自动重关联，绝不写回文件。
                old_file=Path(part['old']) / Path(path).relative_to(part['roots'][0])
                previous=db.execute("""SELECT l.* FROM locations l JOIN photos p ON p.id=l.pid
                    WHERE l.sid=? AND l.locator=? AND p.hash=?""",(sid,key(str(old_file)),digest)).fetchone()
                if previous:
                    db.execute("INSERT INTO path_history VALUES(?,?,?,?)",(previous['pid'],sid,previous['path'],stamp()))
                    db.execute('DELETE FROM locations WHERE id=?',(previous['id'],))
            if info:
                self.lib.write_cache(digest,preview,small)
            outcome=self.lib.save(sid,path,size,mtime,digest,info)
            if outcome=='added':
                db.execute('INSERT INTO job_photos SELECT ?,id FROM photos WHERE hash=?',(item['job'],digest))
            if 'old' in part and key(part['old'])!=key(part['roots'][0]) and previous:
                outcome='skipped'
            self._mark(jid=item['job'],item=item,outcome=outcome)
            return None

    def _mark(self,jid,item,outcome,error=''):
        assert outcome in ('skipped','added','duplicates','errors')
        self.db.execute('UPDATE queue SET done=1,error=? WHERE job=? AND sid=? AND locator=?',(error,jid,item['sid'],item['locator']))
        self.db.execute(f'UPDATE jobs SET done=done+1,{outcome}={outcome}+1,seconds=? WHERE id=?',(self._seconds(),jid))

    def _process(self,reader,jid,part):
        db=self.db
        sid=part['sid']
        lost=0
        while True:
            if self.stop.is_set():
                raise StopWork()
            with self.lock:
                items=db.execute('SELECT * FROM queue WHERE job=? AND sid=? AND done=0 LIMIT 48',(jid,sid)).fetchall()
                speed=self.lib.config()['speed']
            if not items:
                return
            for item in items:
                if self.stop.is_set():
                    raise StopWork()
                error=''
                try:
                    outcome=self._one(reader,item,part)
                    lost=0
                except (TimeoutError,OSError) as e:
                    part['failed']=True
                    error=str(e) if str(e) in ('连接超时','没有读取权限','路径不可用','读取失败或连接中断','解码失败或超过图片限制') else '读取或解码失败'
                    outcome='errors'
                    lost=lost+1 if isinstance(e,TimeoutError) or error=='路径不可用' else 0
                if outcome:
                    with self.lock,db:
                        self._mark(jid,item,outcome,error)
                if lost>=3:
                    part.update(failed=True,offline=True)
                    return
                if outcome!='skipped':
                    self.stop.wait(SPEEDS[speed])

    def _run(self,jid,plan):
        db=self.db
        state,note='已完成',''
        followup=False
        purged_only=False
        try:
            with Reader(self.stop.is_set) as reader:
                for part in plan:
                    if part.get('complete'):
                        continue
                    sid=part['sid']
                    with self.lock,db:
                        src=db.execute('SELECT * FROM sources WHERE id=?',(sid,)).fetchone()
                        db.execute("UPDATE sources SET state='读取中' WHERE id=?",(sid,))
                        db.execute("UPDATE jobs SET state='扫描中',current=? WHERE id=?",(src['name'],jid))
                        self.lib.touch()
                    if not part.get('walked'):
                        self._inventory(reader,jid,part,plan)
                    if not part.get('offline'):
                        with self.lock,db:
                            db.execute("UPDATE jobs SET state='处理中' WHERE id=?",(jid,))
                        self._process(reader,jid,part)
                    srcstate='离线' if part.get('offline') else '部分失败' if part.get('failed') else '可用'
                    with self.lock,db:
                        if srcstate=='可用' and part['roots']==[src['root']] and src['kind']!='files':
                            db.execute("""UPDATE locations SET state='待重新关联' WHERE sid=? AND NOT EXISTS
                                (SELECT 1 FROM queue q WHERE q.job=? AND q.sid=? AND q.locator=locations.locator)""",(sid,jid,sid))
                        part['complete']=True
                        db.execute('UPDATE sources SET state=?,last=? WHERE id=?',(srcstate,stamp(),sid))
                        if src['kind']=='cloud' and srcstate=='可用':
                            incoming=json.loads(self.lib.config().get('incoming','null'))
                            if incoming:
                                prefix=key(str(Path(src['root'])/incoming['folder']))+os.sep
                                count=db.execute("""SELECT count(*) FROM queue WHERE job=? AND sid=?
                                    AND done=1 AND error='' AND substr(locator,1,?)=?""",
                                    (jid,sid,len(prefix),prefix)).fetchone()[0]
                                if count>=incoming['expected']:
                                    db.execute("UPDATE settings SET v='0' WHERE k=?",('watch_'+str(sid),))
                        db.execute('UPDATE jobs SET plan=? WHERE id=?',(dumps(plan),jid))
                        self.lib.trim()
                        self.lib.touch()
            # Skip curation when the entire batch was previously removed. Process new photos in mixed
            # batches.
            with self.lock:
                if self.reimport and self.reimport.hits:
                    purged_only=self.reimport.hits==db.execute(
                        "SELECT count(*) FROM queue WHERE job=? AND done=1 AND error=''",(jid,)).fetchone()[0]
            if self.friend and not purged_only:
                self._finish_batch(jid)
            if any(r.get('offline') for r in plan):
                state,note='等待重连','部分来源未连接。已有照片保留，重新连接后可重试。'
            elif any(r.get('failed') for r in plan):
                state,note='有失败','部分照片暂时无法读取或解码，可重新扫描。'
        except StopWork:
            state='已取消' if self.abort else '已暂停'
            note=(self.curation_note if self.friend and self.curation_note and not self.abort
                  else '已处理的照片和人工修改均保留')
        except Exception as exc:
            state='有失败'
            note='处理遇到异常，已保留记录。请检查模型和本机空间后重试。'+type(exc).__name__
            for part in plan:
                if not part.get('complete'):
                    part['failed']=True
        finally:
            with self.lock:
                if not self.closed:
                    with db:
                        db.execute("UPDATE sources SET state='未检查' WHERE state='读取中'")
                        db.execute("UPDATE jobs SET state=?,seconds=?,finished=?,plan=?,notice=? WHERE id=?",
                                   (state,self._seconds(),stamp(),dumps(plan),note,jid))
                        # Successful imports remain eligible even if some files fail or a source goes
                        # offline.
                        if not purged_only and state in ('已完成','有失败','等待重连'):
                            followup=bool(db.execute("""SELECT 1 FROM settings
                                WHERE k='travel_framing' AND v='v1' AND EXISTS(
                                SELECT 1 FROM queue WHERE job=? AND done=1 AND error='')""",
                                (jid,)).fetchone())
                        if state in ('已完成','已取消'):
                            db.execute('DELETE FROM queue WHERE job=?',(jid,))
                        db.execute("DELETE FROM queue WHERE job<?",(jid,))
                        self.lib.touch()
                if state in ('已取消','已暂停'):
                    self.reimport=None
                elif self.reimport:
                    self.reimport.renew()
                self.start_time=None
        if followup:
            self._after_import()

    def _file_action(self,action,p):
        with self.lock:
            if action=='folder':
                row=self.db.execute('SELECT root FROM sources WHERE id=?',(int(p['source']),)).fetchone()
                paths=[row[0]] if row else []
            else:
                pid=int(p['id'])
                from . import trash
                self.lib.refresh_trash()
                data=self.db.execute('SELECT hash FROM photos WHERE id=?',(pid,)).fetchone()
                if not data or self.lib.trashed.get(data['hash'])==trash.PURGED:
                    raise ValueError('照片不存在。')
                paths=list(dict.fromkeys(r['path'] for r in self.lib.paths(pid)))
        if action=='original' and data:
            from m7.vault import original
            saved=original(self.home.parent,data['hash'])
            if saved:
                paths.insert(0,str(saved))
        with Reader(lambda:self.closed) as reader:
            for path in paths[:4]:
                try:
                    if action=='original':
                        image=reader.ask('preview',(path,data['hash'],True),20)
                        return dict(preview=url(rotation.render(image,rotation.current(self.home).get(data['hash']))))
                    reader.ask('reveal',path,7)
                    return {}
                except OSError:
                    continue
        raise ValueError('原始文件暂不可用或已改变，请连接来源后重新扫描。')

    def call(self,action,payload=None):
        p=payload or {}
        try:
            if self.closed or self.exit_watch.is_set() or not isinstance(p,dict):
                raise ValueError('窗口已关闭或数据格式无效')
            if action=='storage' and self.storage:
                return self.storage.call(p)
            if action in ('original','folder','reveal'):
                return dict(ok=True,**self._file_action(action,p))
            if action in ('confirmReimport','discardReimport'):
                return reimport.decide(self,p,action=='discardReimport')
            if action=='cleanupStatus':
                return self._cleanup_items(p)
            if action=='cleanupRetry':
                if (not getattr(self.storage,'cleanup',None) or set(p)!={'id','due'}
                        or any(type(v) is not int or not 0<v<2**63 for v in p.values())):
                    raise ValueError('请从最近取消收录中选择要核验的照片。')
                return dict(ok=True,cleanup=self.storage.retry_cleanup(p['id'],p['due']))
            if action=='batchSummary':
                return self._batch_summary(p)
            if action=='review':
                return self._review(p)
            if action in ('quickClassify','quickUndo'):
                return self._review({'action':action,'payload':p})
            if action=='recentRestore':
                return self._restore_recent(p)
            if action in ('trashMove','trashRestore','trashPurge'):
                return self._trash(p,action=='trashRestore',purge=action=='trashPurge')
            pending_storage=None
            if action=='list' and ('batchScope' in p or 'batch' in p):
                if p.get('batchScope','all') not in ('all','dependent','picked'):
                    raise ValueError('请指定有效的批次范围')
                with self.lock:
                    rows=self._batch_rows(p.get('batch'))
                if p.get('batchScope')=='dependent':
                    stored=self._batch_stored(rows)
                    pending_storage=[r['id'] for r in rows if r['hash'] not in stored]
            matches=()
            if action=='list' and self.home.name=='m1' and str(p.get('q','')).strip():
                # Read review evidence before locking the main database to match the save lock order.
                with self._review_gate:
                    if self.closed or self.exit_watch.is_set():
                        raise ValueError('照片库正在关闭')
                    from m3.time_notes import TimeError
                    try:
                        matches=self._desk().search_ids(p['q'],removed=p.get('view')=='trash')
                    except TimeError:
                        # Keep library searches by date and filename. The time editor handles damaged
                        # files.
                        matches=()
            with self.lock:
                if (self.curation_running and action in ('settings','trim','cancel','pause','edit')
                        and not (self.friend and action in ('cancel','pause'))):
                    raise ValueError('请等本轮复筛完成')
                if action=='status':
                    res=self._status()
                elif action=='curate':
                    res=self._curate(p)
                elif action in ('list','detail'):
                    self._refresh_version()
                    res=self.lib.listing(p,matches,pending_storage) if action=='list' else self.lib.detail(int(p['id']))
                    res['revision']=self.lib.display_revision
                    rotation.library_images(self.home,self.db,res)
                elif action=='rotateRight':
                    if set(p)!={'id'} or type(p['id']) is not int or not 0<p['id']<2**63:
                        raise ValueError('请选择一张照片。')
                    row=self.db.execute('SELECT hash FROM photos WHERE id=?',(p['id'],)).fetchone()
                    if not row:
                        raise ValueError('照片不存在。')
                    self.lib.refresh_trash()
                    if row['hash'] in self.lib.trashed:
                        raise ValueError('照片已移至回收站，请先恢复。')
                    res=dict(rotation=rotation.turn(self.home,row['hash']))
                    self._rotations=rotation.current(self.home)
                    self.lib.touch()
                elif action=='edit':
                    self.lib.edit(p)
                    res={}
                elif action in ('import','scan','resume','retry','relink'):
                    res=self._begin(action,p)
                elif action in ('pause','cancel'):
                    if self.thread and self.thread.is_alive():
                        self.abort=action=='cancel'
                        self.stop.set()
                    elif action=='cancel' and self._last() and self._last()['state'] in ('已暂停','等待重连'):
                        with self.db:
                            jid=self._last()['id']
                            self.db.execute("UPDATE jobs SET state='已取消',notice='' WHERE id=?",(jid,))
                            self.reimport=None
                            self.db.execute('DELETE FROM queue WHERE job=?',(jid,))
                    res={}
                elif action=='settings':
                    cfg=self.lib.config()
                    speed=p.get('speed',cfg['speed'])
                    limit=int(p.get('limitMB',cfg['limitMB']))
                    if speed not in SPEEDS or not 128<=limit<=8192:
                        raise ValueError('请检查速度或缓存上限')
                    with self.db:
                        self.db.executemany('UPDATE settings SET v=? WHERE k=?',[(speed,'speed'),(str(limit),'limitMB')])
                    self.lib.trim()
                    res={}
                elif action=='watch':
                    sid=int(p['source'])
                    enabled=p['enabled']
                    if not isinstance(enabled,bool) or not self.db.execute(
                        "SELECT id FROM sources WHERE id=? AND kind IN ('folder','cloud')",(sid,)).fetchone():
                        raise ValueError('仅支持自动检查已选择的文件夹或网盘接收区')
                    with self.db:
                        self.db.execute("INSERT OR REPLACE INTO settings VALUES(?,?)",('watch_'+str(sid),'1' if enabled else '0'))
                    self.lib.touch()
                    res={}
                elif action=='trim':
                    res=self.lib.trim(True)
                elif action=='backup':
                    res=dict(path=backup(self.db,self.home))
                else:
                    raise ValueError('暂不支持此操作')
            return dict(ok=True,**res)
        except (KeyError,ValueError,TypeError,IndexError) as exc:
            return dict(ok=False,error=str(exc) if isinstance(exc,ValueError) and len(exc.args)==1 and str(exc)[:1]>'\u3000' else '输入或所选项目无效')
        except Exception as exc:
            return dict(ok=False,error='操作未完成，请检查磁盘空间和本机数据。'+type(exc).__name__)
````

</details>

<details>
<summary><code>m1/library.py</code></summary>

````python
"""Local index and source links with immutable content IDs and manual overrides."""
from __future__ import annotations
import base64
from collections import Counter
import datetime as dt
import json
import os
from pathlib import Path
import re
import sqlite3
from contextlib import closing
from m2.visit_time import capture_day
from . import recent, trash
from .ranking import similar,VERSION

LABELS=('风景照','单人照','多人照','待确认','文档','截图','其他','低质量')
try:
    from .personal_sources import CLOUD, PHONE
except ModuleNotFoundError:
    # The friends build omits the personal edition's source defaults.
    CLOUD=PHONE=None
TARGETS=LABELS[:2]
BURST_ORDER="""(id=coalesce((SELECT CAST(v AS INTEGER) FROM settings
    WHERE k='burst_'||burst),-1)) DESC, (kind IN ('风景照','单人照')) DESC,
    favorite DESC, stars DESC, selected DESC, score DESC, id"""
# Keep up to two landscapes and one solo shot per day. Pick representatives per group and ten-minute
# window first.
# 每天最多两张风景和一张单人。先保留每组、每个十分钟时段的代表，
# Then rank by manual preferences and image quality. Undated photos stay in travel picks.
# 然后按人工偏好和画质选片。时间未知的照片仍留在旅行精选。
_DAILY_ROWS="""WITH candidates AS (
    SELECT id,kind,substr(taken,1,10) AS day,substr(taken,1,15) AS slot,
           coalesce(burst,-id) AS sequence,coalesce(sim,-id) AS variant,
           (id=coalesce((SELECT CAST(v AS INTEGER) FROM settings WHERE k='burst_'||burst),-1))
            + chosen + (manual_pick IS 1) AS explicit,
           favorite,stars,score
    FROM {source} WHERE selected=1 AND length(taken)>=16
), unique_versions AS (
    SELECT *,row_number() OVER (PARTITION BY variant ORDER BY explicit DESC,favorite DESC,stars DESC,score DESC,id) AS v
    FROM candidates
), series AS (
    SELECT *,row_number() OVER (PARTITION BY sequence ORDER BY explicit DESC,favorite DESC,stars DESC,score DESC,id) AS b
    FROM unique_versions WHERE v=1
), moments AS (
    SELECT *,row_number() OVER (PARTITION BY slot,kind ORDER BY explicit DESC,favorite DESC,stars DESC,score DESC,id) AS t
    FROM series WHERE b=1
), winners AS (
    SELECT *,row_number() OVER (PARTITION BY day,kind ORDER BY explicit DESC,favorite DESC,stars DESC,score DESC,id) AS n
    FROM moments WHERE t=1
) SELECT id,kind FROM winners WHERE n<=CASE WHEN kind='风景照' THEN 2 ELSE 1 END"""
DAILY='SELECT id FROM ('+_DAILY_ROWS.format(source='library')+')'

# Computing selected may rank each group repeatedly. Compute it once for statistics.
# Reuse a narrow projection for daily highlights to avoid rescanning the library by category.
_COUNTS="""WITH snapshot AS MATERIALIZED (
    SELECT id,kind,selected,taken,burst,sim,chosen,manual_pick,favorite,stars,score,
           m1_trashed_at(hash) IS NULL AS visible, m1_recyclable(hash) AS recyclable FROM library
) SELECT * FROM (
    SELECT count(*) AS 'all',count(CASE WHEN selected=1 THEN 1 END) picks,
        count(CASE WHEN selected=1 AND kind='风景照' THEN 1 END) picks_landscape,
        count(CASE WHEN selected=1 AND kind='单人照' THEN 1 END) picks_portrait,
        coalesce(sum(favorite),0) favorites,count(CASE WHEN kind='待确认' THEN 1 END) review,
        count(CASE WHEN kind NOT IN ('风景照','单人照','待确认') THEN 1 END) excluded,
        count(CASE WHEN kind='风景照' THEN 1 END) landscape,
        count(CASE WHEN kind='单人照' THEN 1 END) portrait,
        count(distinct sim) similar,count(distinct burst) burst,
        (SELECT count(*) FROM snapshot WHERE recyclable) trash,
        (SELECT count(*) FROM snapshot WHERE visible AND id IN
            (SELECT pid FROM locations GROUP BY pid HAVING count(distinct locator)>1)) AS exact
        FROM snapshot WHERE visible
) CROSS JOIN (
    SELECT count(*) daily,
        count(CASE WHEN kind='风景照' THEN 1 END) daily_landscape,
        count(CASE WHEN kind='单人照' THEN 1 END) daily_portrait FROM ({daily})
        WHERE id IN (SELECT id FROM snapshot WHERE visible)
)""".format(daily=_DAILY_ROWS.format(source='snapshot'))

def stamp():
    return dt.datetime.now().isoformat(timespec='seconds')
def key(s):
    return os.path.normcase(os.path.normpath(s))
def dumps(value):
    return json.dumps(value,ensure_ascii=False,separators=(',',':'),allow_nan=False)
def url(buf):
    return 'data:image/jpeg;base64,'+base64.b64encode(buf).decode('ascii') if buf else ''
def atomic(path,buf):
    tmp=path.with_suffix('.part')
    tmp.write_bytes(buf)
    tmp.replace(path)
def backup(db,home):
    folder=home/'backups'
    folder.mkdir(exist_ok=True)
    path=folder/('山河拾光_'+dt.datetime.now().strftime('%Y%m%d_%H%M%S_%f')+'.sqlite3')
    with closing(sqlite3.connect(path)) as out:
        db.backup(out)
        if out.execute('pragma quick_check').fetchone()[0]!='ok':
            raise ValueError('备份校验未通过')
    return str(path)

SCHEMA="""
BEGIN IMMEDIATE;
CREATE TABLE settings(k TEXT PRIMARY KEY, v TEXT NOT NULL);
INSERT INTO settings VALUES('speed','均衡'),('limitMB','2048');
CREATE TABLE sources(id INTEGER PRIMARY KEY, name TEXT NOT NULL,root TEXT NOT NULL,locator TEXT UNIQUE NOT NULL,
 kind TEXT NOT NULL,state TEXT NOT NULL DEFAULT '未检查',last TEXT DEFAULT '');
CREATE TABLE photos(id INTEGER PRIMARY KEY, hash TEXT UNIQUE NOT NULL,
 bytes INTEGER NOT NULL,taken TEXT NOT NULL DEFAULT '',meta TEXT NOT NULL,
 version TEXT NOT NULL,ai TEXT NOT NULL, analysis TEXT NOT NULL, label TEXT NOT NULL,
 score INTEGER NOT NULL, picked INTEGER NOT NULL, reason TEXT NOT NULL, cached INTEGER DEFAULT 0,
 manual TEXT, manual_pick INTEGER, favorite INTEGER DEFAULT 0, stars INTEGER DEFAULT 0,note TEXT DEFAULT '',
 sim INTEGER,burst INTEGER,best INTEGER NOT NULL DEFAULT 1, chosen INTEGER DEFAULT 0,
 added TEXT NOT NULL, last_edit TEXT,
 CHECK(stars BETWEEN 0 AND 5), CHECK(score BETWEEN 0 AND 100));
CREATE INDEX photo_date ON photos(taken,id);
CREATE INDEX photo_sim ON photos(sim);
CREATE INDEX photo_burst ON photos(burst);
CREATE INDEX photo_quality ON photos(score);
CREATE TABLE locations(id INTEGER PRIMARY KEY,pid INTEGER NOT NULL REFERENCES photos(id),
 sid INTEGER NOT NULL REFERENCES sources(id),path TEXT NOT NULL,locator TEXT NOT NULL,name TEXT NOT NULL,
 size INTEGER NOT NULL,mtime INTEGER NOT NULL,state TEXT NOT NULL,updated TEXT NOT NULL,
 UNIQUE(sid,locator));
CREATE INDEX photo_paths ON locations(pid);
CREATE INDEX physical_paths ON locations(locator);
CREATE TABLE path_history(pid INTEGER,sid INTEGER,path TEXT,time TEXT);
CREATE TABLE edits(id INTEGER PRIMARY KEY,pid INTEGER REFERENCES photos(id),changes TEXT NOT NULL,stamp TEXT NOT NULL);
CREATE TABLE buckets(bucket INTEGER, pid INTEGER REFERENCES photos(id),PRIMARY KEY(bucket,pid)) WITHOUT ROWID;
CREATE TABLE jobs(id INTEGER PRIMARY KEY,plan TEXT NOT NULL,state TEXT NOT NULL,created TEXT,
 finished TEXT,current TEXT DEFAULT '',seconds REAL DEFAULT 0,added INTEGER DEFAULT 0,
 duplicates INTEGER DEFAULT 0,skipped INTEGER DEFAULT 0,errors INTEGER DEFAULT 0,
 total INTEGER DEFAULT 0,done INTEGER DEFAULT 0,notice TEXT DEFAULT '');
CREATE TABLE queue(job INTEGER REFERENCES jobs(id),sid INTEGER REFERENCES sources(id),
 path TEXT,locator TEXT,size INTEGER,mtime INTEGER,done INTEGER DEFAULT 0,error TEXT DEFAULT '',
 PRIMARY KEY(job,sid,locator)) WITHOUT ROWID;
CREATE INDEX todo ON queue(job,sid,done);
CREATE VIEW library AS SELECT p.*,coalesce(manual,label) AS kind,
 CASE WHEN coalesce(manual,label) NOT IN ('风景照','单人照') THEN 0
 WHEN manual_pick IS NOT NULL THEN manual_pick
 WHEN best=1 AND (picked=1 OR chosen=1 OR manual IS NOT NULL) THEN 1
 ELSE 0 END AS selected
 FROM photos p;
PRAGMA user_version=1;
COMMIT;
"""
MIGRATE_V2="""
BEGIN IMMEDIATE;
CREATE TABLE job_photos(job INTEGER NOT NULL REFERENCES jobs(id),
 pid INTEGER NOT NULL REFERENCES photos(id), PRIMARY KEY(job,pid)) WITHOUT ROWID;
PRAGMA user_version=2;
COMMIT;
"""

class Library:
    friend=False
    def __init__(self,home):
        self.home=Path(home)
        self.small=self.home/'thumbs'
        self.large=self.home/'preview'
        for d in (self.small,self.large):
            d.mkdir(parents=True,exist_ok=True)
        self.db=sqlite3.connect(self.home/'travel.sqlite3',check_same_thread=False,timeout=5)
        db=self.db
        db.row_factory=sqlite3.Row
        db.execute('PRAGMA foreign_keys=ON')
        db.execute('PRAGMA journal_mode=WAL')
        db.execute('PRAGMA synchronous=FULL')
        ver=db.execute('PRAGMA user_version').fetchone()[0]
        if not self.friend and (not PHONE or db.execute(
                "SELECT 1 FROM sqlite_master WHERE type='table' AND name='m9_people'").fetchone()):
            db.close()
            raise ValueError('请使用亲友版打开此图库。')
        if ver>2:
            raise ValueError('数据库版本较新，请使用新版软件')
        if not ver:
            if db.execute("select 1 from sqlite_master where type='table'").fetchone():
                backup(db,self.home)
                raise ValueError('非空旧数据库需先迁移')
            db.executescript(SCHEMA)
        if ver<2:
            try:
                if ver==1:
                    backup(db,self.home)
                db.executescript(MIGRATE_V2)
            except Exception:
                db.rollback()
                db.close()
                raise
        with db:
            if not self.friend:
                self.ensure('百度网盘 · 接收区',CLOUD,'cloud')
                if not db.execute("SELECT 1 FROM sources WHERE kind='phone'").fetchone():
                    self.ensure('手机相机',PHONE,'phone')
            db.execute("UPDATE jobs SET state='已暂停',notice='上次任务中断，可从断点继续' WHERE state IN ('扫描中','处理中')")
            db.execute("UPDATE sources SET state='未检查' WHERE state='读取中'")
        self.revision=1
        # Limit changes to this browsing connection. Preserve the library view, daily limits and
        # processing inputs.
        self.trashed={}
        self.prior_picks=recent.reference(self.home)
        self._recent={}
        self._recent_revision=None
        db.create_function('m1_recent_edit',1,self._recent_edit)
        self._visibility=0
        db.create_function('m1_trashed_at',1,self.trashed.get)
        db.create_function('m1_recyclable',1,lambda h: self.trashed.get(h) not in (None,trash.PURGED))
        self._confirmed_times={}
        self._time_stamp=None
        self._time_warning=''
        db.create_function('m1_display_time',2,self._display_time)
        self._preview_stamp=None
        self._phone_stamp=None
        self._preview_files()
        self.totals=None
        self.cached_revision=0

    def ensure(self,name,root,kind):
        normalized=key(root)
        self.db.execute('INSERT OR IGNORE INTO sources(name,root,locator,kind) VALUES(?,?,?,?)',(name,root,normalized,kind))
        return self.db.execute('SELECT id FROM sources WHERE locator=?',(normalized,)).fetchone()[0]

    def config(self):
        return {r[0]:r[1] for r in self.db.execute('SELECT k,v FROM settings')}

    def write_cache(self,digest,preview,thumb):
        if not re.fullmatch('[0-9a-f]{64}',digest):
            raise ValueError('内容标识无效')
        if thumb:
            atomic(self.small/(digest+'.jpg'),thumb)
        out=self.large/(digest+'.jpg')
        old=out.stat().st_size if out.is_file() else 0
        atomic(out,preview)
        self.cache_size+=len(preview)-old
        self._preview_stamp=None

    def _preview_files(self,refresh=False):
        """Inventory managed large previews only. Reuse listings while polling and recheck before cleanup."""
        from .reader import FLAGS,verify_chain
        stamp=verify_chain(self.large.absolute()).st_mtime_ns
        if refresh or stamp!=self._preview_stamp:
            files={}
            with os.scandir(self.large) as entries:
                for f in entries:
                    if not re.fullmatch(r'[a-f0-9]{64}\.jpg',f.name):
                        continue
                    try:
                        if not f.is_file(follow_symlinks=False):
                            continue
                        info=f.stat(follow_symlinks=False)
                    except OSError:
                        continue
                    if not getattr(info,'st_file_attributes',0)&FLAGS:
                        files[f.name[:-4]]=(info.st_size,info.st_mtime_ns)
            self._preview_entries=files
            self._preview_stamp=stamp
            self.cache_size=sum(size for size,_ in files.values())
        return self._preview_entries

    def _phone_hashes(self,refresh=False):
        # Other sources may still reference the photo. Retain offline, unlinked and unselected items.
        stamp=self.db.total_changes,self.db.execute('PRAGMA data_version').fetchone()[0]
        if refresh or stamp!=self._phone_stamp:
            self._phone_keys={row[0] for row in self.db.execute("""
                SELECT p.hash FROM photos p JOIN (
                    SELECT pid,sid FROM locations UNION ALL SELECT pid,sid FROM path_history
                ) l ON l.pid=p.id JOIN sources s ON s.id=l.sid WHERE s.kind='phone'""")}
            self._phone_stamp=stamp
        return self._phone_keys

    def cache_status(self):
        entries=self._preview_files()
        protected=self._phone_hashes().intersection(entries)
        kept=sum(entries[digest][0] for digest in protected)
        return dict(cacheBytes=self.cache_size,cacheProtectedBytes=kept,cacheProtectedCount=len(protected),
                    cacheClearableBytes=self.cache_size-kept)

    def trim(self,clear=False):
        # Apply quotas only to standard previews. Keep large Camera previews by digest for offline
        # use.
        from .reader import safe_stat
        limit=0 if clear else int(self.config()['limitMB'])*1024**2
        entries=self._preview_files(refresh=True)
        protected=self._phone_hashes(refresh=True)
        ordinary=[(mtime,digest,size) for digest,(size,mtime) in entries.items() if digest not in protected]
        remaining=sum(item[2] for item in ordinary)
        removed=failed=0
        if remaining>limit:
            for mtime,digest,size in sorted(ordinary):
                if remaining<=limit*.90:
                    break
                path=self.large/(digest+'.jpg')
                try:
                    info=safe_stat(path)
                    if (info.st_size,info.st_mtime_ns)!=(size,mtime):
                        failed+=1
                        continue
                    path.unlink()
                    self.cache_size-=size
                    removed+=size
                    remaining-=size
                except OSError:
                    failed+=1
            self._preview_stamp=None
        return dict(removedBytes=removed,failed=failed)

    def touch(self):
        self.revision+=1

    @property
    def display_revision(self):
        # Visibility changes alone must not trigger theme recognition through the revision counter.
        return self.revision+self._visibility

    def refresh_trash(self,values=None):
        if values is None:
            values=trash.read(self.home)
        if values!=self.trashed:
            self.trashed.clear()
            self.trashed.update(values)
            self._visibility+=1

    def _confirmed_time(self,digest,taken):
        record=self._confirmed_times.get(digest)
        if record and (record.get('override') or not capture_day(taken)):
            return record['value']
        return ''

    def _display_time(self,digest,taken):
        return (self._confirmed_time(digest,taken) or taken or '').replace(' ','T')

    def _refresh_times(self):
        """Use reviewed times for browsing only. Preserve taken and all inputs to daily and travel picks."""
        if self.home.name!='m1':
            return
        from .reader import verify_chain
        from m3 import time_notes
        path=self.home.parent/'m4'/time_notes.FILE
        def version(file):
            try:
                st=verify_chain(file)
                return st.st_ino,st.st_size,st.st_mtime_ns,st.st_nlink
            except FileNotFoundError:
                return None
        values={}
        warning=''
        try:
            signature=version(path),version(path.with_name(time_notes.CORRECTIONS))
            if signature==self._time_stamp:
                return
            values={h:r for h,r in time_notes.effective(path).items() if r['mode']=='confirm'}
        except (OSError,ValueError):
            signature=None
            warning='暂时无法读取人工核对时间，当前显示原记录。'
        self._time_stamp=signature
        if values!=self._confirmed_times or warning!=self._time_warning:
            self._confirmed_times=values
            self._time_warning=warning
            self._visibility+=1

    def recent_records(self):
        if self._recent_revision!=self.display_revision:
            self._recent=recent.history(self.db,self.trashed,self.prior_picks)
            self._recent_revision=self.display_revision
        return self._recent

    def _recent_edit(self,pid):
        item=self._recent.get(pid)
        return f"{item.at} {item.edit:020d}" if item else None

    def change_trash(self,p,restore,*,purge=False):
        if purge:
            if p.get('confirm') is not True:
                raise ValueError('请先确认从软件永久移除所选照片。')
            p={k:v for k,v in p.items() if k!='confirm'}
        ids=p.get('ids')
        if (set(p)!={'ids','revision'} or type(p['revision']) is not int
                or not isinstance(ids,list) or not 1<=len(ids)<=500
                or any(type(i) is not int or not 0<i<2**63 for i in ids) or len(set(ids))!=len(ids)):
            raise ValueError('请在当前列表选择 1 至 500 张照片。')
        self.refresh_trash()
        if p['revision']!=self.display_revision:
            raise ValueError('照片库已变化，请刷新后重新选择。')
        digests=[row[0] for row in self.db.execute(
            'SELECT hash FROM photos WHERE id IN ('+','.join('?' for _ in ids)+')',ids)]
        if len(digests)!=len(ids):
            raise ValueError('照片已变化，请刷新后重新选择。')
        self.refresh_trash(trash.update(self.home,self.trashed,digests,restore=restore,purge=purge))
        return dict(ok=True,count=len(ids),revision=self.display_revision)

    @staticmethod
    def band(code):
        return [int(code[i*2:i*2+2],16)+i*256 for i in range(8)]

    def elect(self,group):
        db=self.db
        top=db.execute("""SELECT id FROM library WHERE sim=? ORDER BY
                       (kind IN ('风景照','单人照') AND manual_pick IS NOT 0) DESC,
                       chosen DESC,(manual_pick IS 1) DESC,favorite DESC,stars DESC,picked DESC,
                       score DESC,coalesce(json_extract(meta,'$.width')*json_extract(meta,'$.height'),0) DESC,
                       id ASC LIMIT 1""",(group,)).fetchone()
        if top:
            db.execute('UPDATE photos SET best=(id=?) WHERE sim=?',(top[0],group))

    def group(self,pid,a,sid,name,taken):
        db=self.db
        keys=self.band(a['phash'])
        db.execute('DELETE FROM buckets WHERE pid=?',(pid,))
        # Keep manual group favorites on rescoring. Compare new photos only against overlapping
        # candidate buckets.
        old=db.execute('SELECT sim,burst FROM photos WHERE id=?',(pid,)).fetchone()
        g=old['sim']
        if g is None:
            sql="""SELECT p.id,p.sim,p.analysis FROM photos p WHERE p.id IN
                (SELECT pid FROM buckets WHERE bucket IN (?,?,?,?,?,?,?,?)) ORDER BY p.id"""
            for r in db.execute(sql,keys):
                # Match only the original reference. Similarities between A and B and between B and C
                # must not merge A with C.
                # 仅与组的原始参照图匹配。避免 A 近似 B、B 近似 C 就把 A 与 C 折叠。
                if r['sim'] is not None and r['sim']!=r['id']:
                    continue
                if similar(a,json.loads(r['analysis'])):
                    g=r['sim'] or r['id']
                    if r['sim'] is None:
                        db.execute('UPDATE photos SET sim=? WHERE id=?',(g,r['id']))
                    db.execute('UPDATE photos SET sim=? WHERE id=?',(g,pid))
                    break
        db.executemany('INSERT INTO buckets VALUES(?,?)',[(b,pid) for b in keys])
        if g is not None:
            self.elect(g)
        if old['burst'] is not None:
            return
        prefix=re.match(r'(.+?[_-]burst)[_-]?\d+',name,re.I)
        if taken:
            t=dt.datetime.fromisoformat(taken)
            bound=lambda n:(t+dt.timedelta(seconds=n)).isoformat(timespec='seconds')
            candidates=db.execute("""SELECT p.id,p.burst,p.analysis,l.name FROM photos p JOIN locations l ON p.id=l.pid
                WHERE l.sid=? AND p.taken BETWEEN ? AND ? AND p.id!=?
                ORDER BY p.taken DESC,p.id LIMIT 100""",(sid,bound(-3),bound(3),pid)).fetchall()
        elif prefix:
            candidates=db.execute("""SELECT p.id,p.burst,p.analysis,l.name FROM locations l JOIN photos p ON p.id=l.pid
                  WHERE l.sid=? AND p.id!=? AND substr(lower(l.name),1,?)=? LIMIT 100""",
                  (sid,pid,len(prefix[1]),prefix[1].lower())).fetchall()
        else:
            candidates=[]
        for r in candidates:
            marked=bool(prefix and r['name'].casefold().startswith(prefix[1].casefold()))
            b=json.loads(r['analysis'])
            distance=(int(a['phash'],16)^int(b['phash'],16)).bit_count()
            if marked or taken and distance<=16 and abs(a['aspect']-b['aspect'])<.14:
                db.execute('UPDATE photos SET burst=? WHERE id IN (?,?)',(r['burst'] or r['id'],r['id'],pid))
                break

    def bind_location(self,pid,sid,path,size,mtime,cached=False,at=None):
        """Register a source after the caller verifies its contents in a write transaction.
        Preserve picks and themes.
        """
        db=self.db
        at=at or stamp()
        loc=key(path)
        prev=db.execute('SELECT * FROM locations WHERE sid=? AND locator=?',(sid,loc)).fetchone()
        if prev and prev['pid']!=pid:
            db.execute('INSERT INTO path_history VALUES(?,?,?,?)',(prev['pid'],sid,prev['path'],at))
        db.execute("""INSERT INTO locations(pid,sid,path,locator,name,size,mtime,state,updated) VALUES(?,?,?,?,?,?,?,?,?)
           ON CONFLICT(sid,locator) DO UPDATE SET pid=excluded.pid,path=excluded.path,name=excluded.name,
           size=excluded.size,mtime=excluded.mtime,state=excluded.state,updated=excluded.updated""",
           (pid,sid,path,loc,Path(path).name,size,mtime,'仅缓存' if cached else '可用',at))
        return prev

    def save(self,sid,path,size,mtime,digest,info=None,cached=False):
        """The caller saves the record and commits queue status in a single write transaction."""
        from . import frozen
        db=self.db
        row=db.execute('SELECT id,cached FROM photos WHERE hash=?',(digest,)).fetchone()
        pid=row['id'] if row else None
        at=stamp()
        if row and info is not None and frozen.old(db,digest) is not None:
            # When rescoring or adding paths, register only the source. Preserve the evidence behind
            # reviewed decisions.
            info=None
        if info is not None:
            meta,pred,a=info
            fields=(size,meta.get('date') or '',dumps(meta),VERSION,dumps(pred),dumps(a),
                    a['label'],a['score'],int(a['pick']),a['reason'],int(cached))
            if row:
                db.execute("""UPDATE photos SET bytes=?,taken=?,meta=?,version=?,ai=?,analysis=?,label=?,
                           score=?,picked=?,reason=?,cached=? WHERE id=?""",fields+(pid,))
            else:
                pid=db.execute("""INSERT INTO photos(bytes,taken,meta,version,ai,analysis,label,score,picked,
                    reason,cached,hash,added) VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?)""",fields+(digest,at)).lastrowid
        if pid is None:
            raise ValueError('缺少分析结果')
        prev=self.bind_location(pid,sid,path,size,mtime,cached,at)
        # Recompute when an existing photo gains or changes a source, especially when a cloud original
        # reaches Camera.
        if (not prev or prev['pid']!=pid) and db.execute(
                "SELECT 1 FROM sqlite_master WHERE type='table' AND name='travel_scope'").fetchone():
            for changed in {pid,prev['pid'] if prev else pid}:
                if frozen.active(db) and db.execute("""SELECT 1 FROM photos p JOIN travel_frozen f
                        ON f.digest=p.hash WHERE p.id=?""",(changed,)).fetchone():
                    continue
                db.execute("""DELETE FROM curation WHERE pid=? AND EXISTS (
                    SELECT 1 FROM travel_scope t WHERE t.digest=curation.digest AND t.source<>(
                      SELECT CASE WHEN max(s.kind='phone') THEN 'camera'
                                  WHEN max(s.kind='cloud') THEN 'cloud' ELSE 'other' END
                      FROM locations l JOIN sources s ON s.id=l.sid WHERE l.pid=?))""",(changed,changed))
        if info is not None:
            self.group(pid,a,sid,Path(path).name,meta.get('date'))
        self.touch()
        return 'added' if not row else 'duplicates' if not prev or prev['pid']!=pid else 'skipped'

    def edit(self,p):
        self.refresh_trash()
        ids=list({int(i) for i in p['ids']})
        if not ids or len(ids)>500:
            raise ValueError('请选择 1 至 500 张照片')
        changes={}
        if 'label' in p:
            if p['label'] not in LABELS+('自动',):
                raise ValueError('不支持的分类')
            changes.update(manual=None if p['label']=='自动' else p['label'],manual_pick=None)
        for keyname,k in (('favorite','favorite'),('pick','manual_pick')):
            if keyname in p:
                changes[k]=int(bool(p[keyname]))
        if 'stars' in p:
            changes['stars']=max(0,min(5,int(p['stars'])))
        if 'note' in p:
            changes['note']=str(p['note'])[:2000]
        if p.get('best') and len(ids)!=1:
            raise ValueError('每次只能指定一张组首选')
        if not changes and not p.get('best'):
            raise ValueError('没有可保存的修改')
        db=self.db
        groups=set()
        with db:
            # Support legacy explicit picks. A label, rating, favorite or group preference alone does
            # not select a photo.
            include=changes.get('manual_pick')==1
            removal={}
            if changes.get('manual_pick')==0:
                if not db.in_transaction:
                    db.execute('BEGIN IMMEDIATE')
                marks=','.join('?' for _ in ids)
                removal={pid:recent.origin(kind,selected,favorite) for pid,kind,selected,favorite in
                         db.execute(f'SELECT id,kind,selected,favorite FROM library WHERE id IN ({marks})',ids)}
            if include:
                from .album_review import display_state, pin_include
                tables={r[0] for r in db.execute("SELECT name FROM sqlite_master WHERE type='table'")}
            for pid in ids:
                row=db.execute('SELECT * FROM library WHERE id=?',(pid,)).fetchone()
                if not row:
                    raise ValueError('照片不存在')
                if row['hash'] in self.trashed:
                    raise ValueError('照片已移至回收站，请先恢复。')
                kind=changes.get('manual',row['kind']) or row['label']
                if changes.get('manual_pick') and kind not in TARGETS:
                    raise ValueError('请先将照片确认为风景照或单人照，再加入精选')
                if include and 'travel_groups' in tables:
                    state=display_state(db,row['hash'],tables)
                    state.update(kind=row['kind'],selected=row['selected'])
                    pin_include(db,row['hash'],state,kind)
                g=row['sim']
                if p.get('best') and p.get('group')=='burst':
                    if row['burst'] is None or changes:
                        raise ValueError('请单独指定连拍组首选')
                    at=stamp()
                    db.execute('INSERT OR REPLACE INTO settings VALUES(?,?)',('burst_'+str(row['burst']),str(pid)))
                    db.execute('UPDATE photos SET last_edit=? WHERE id=?',(at,pid))
                    db.execute('INSERT INTO edits(pid,changes,stamp) VALUES(?,?,?)',(pid,dumps({'burstBest':True}),at))
                    continue
                if p.get('best'):
                    if g is None:
                        raise ValueError('仅相似组可指定组首选')
                    if kind not in TARGETS:
                        raise ValueError('请先将首选照片确认为风景照或单人照')
                    db.execute('UPDATE photos SET chosen=0 WHERE sim=?',(g,))
                    from . import frozen
                    changes['chosen']=1
                    if not include and frozen.old(db,row['hash']) is None:
                        changes['manual_pick']=None
                if g is not None:
                    groups.add(g)
                at=stamp()
                fields=','.join(k+'=?' for k in changes)
                db.execute('UPDATE photos SET '+fields+',last_edit=? WHERE id=?',(*changes.values(),at,pid))
                event=dict(changes,recentFrom=removal[pid]) if pid in removal else changes
                if removal.get(pid):
                    recent.mark_release(db,event,pid,row['hash'],at)
                db.execute('INSERT INTO edits(pid,changes,stamp) VALUES(?,?,?)',(pid,dumps(event),at))
            for g in groups:
                self.elect(g)
            if include:
                count=db.execute('SELECT count(*) FROM library WHERE selected=1 AND id IN ('+
                                 ','.join('?' for _ in ids)+')',ids).fetchone()[0]
                if count!=len(ids):
                    raise ValueError('收录没有全部生效，已回退本次操作')
        self.touch()

    def groups(self):
        self.refresh_trash()
        self._refresh_times()
        if self.cached_revision==self.display_revision:
            return self.totals
        db=self.db
        result=dict(db.execute(_COUNTS).fetchone())
        result['recent']=len(self.recent_records())
        self.totals=result
        self.cached_revision=self.display_revision
        return result

    def paths(self,pid):
        return self.db.execute("""SELECT l.path,l.name,l.locator,s.name AS source,
            CASE WHEN s.state='离线' THEN '离线' ELSE l.state END AS state FROM locations l
            JOIN sources s ON s.id=l.sid WHERE l.pid=? ORDER BY (l.state='可用' AND s.state!='离线') DESC,
            (s.kind='phone') DESC,l.id""",(pid,)).fetchall()

    def photo(self,r):
        paths=self.paths(r['id'])
        removed=self.trashed.get(r['hash'],'')
        confirmed=self._confirmed_time(r['hash'],r['taken'])
        previous=self.recent_records().get(r['id']) if r['manual_pick']==0 and not removed else None
        scope=None
        marked=not r['selected'] and r['manual_pick']==1 and r['manual'] in TARGETS
        if not r['selected'] and self.db.execute("SELECT 1 FROM sqlite_master WHERE type='table' AND name='travel_scope'").fetchone():
            scope=self.db.execute("SELECT reason FROM travel_scope WHERE digest=? AND reason<>''",(r['hash'],)).fetchone()
        img=self.small/(r['hash']+'.jpg')
        burst_best=False
        if not removed and r['burst'] is not None:
            first=self.db.execute('SELECT id FROM library WHERE burst=? AND m1_trashed_at(hash) IS NULL ORDER BY '+BURST_ORDER+' LIMIT 1',(r['burst'],)).fetchone()
            burst_best=first[0]==r['id']
        def n(group):
            return self.db.execute('SELECT count(*) FROM photos WHERE '+group+'=? AND m1_trashed_at(hash) IS NULL',
                (r[group],)).fetchone()[0] if r[group] and not removed else 1
        return dict(id=r['id'],name=paths[0]['name'] if paths else '历史照片 · 原路径已变更',
            trashed=bool(removed),trashedAt=removed.replace('T',' '),
            recentKind=previous.kind if previous else '',recentAt=previous.at if previous else '',
            cleanup=self.cleanup_status(r['hash'],previous) if previous and getattr(self,'cleanup_status',None) else None,
            label=r['kind'],score=r['score'],pick=bool(r['selected']),favorite=bool(r['favorite']),
            excluded=r['manual_pick']==0 or bool(scope) and not marked,scopeReason=scope[0] if scope else '',
            marked=marked,
            manual=r['manual'] is not None or r['manual_pick'] is not None,gps=bool(json.loads(r['meta']).get('gps')),
            date=confirmed or r['taken'],originalDate=r['taken'],confirmedTime=confirmed,timeWarning=self._time_warning,
            thumb=url(img.read_bytes()) if img.exists() else '',
            sources=list(dict.fromkeys(p['source'] for p in paths)),copies=len({p['locator'] for p in paths}),
            groupSize=n('sim'),burstSize=n('burst'),best=bool(r['best']),burstBest=burst_best,note=r['note'],stars=r['stars'],
            reason=scope[0] if scope else ('已人工确认。原始建议：' if r['manual'] else '')+r['reason'])

    def listing(self,p,matches=(),pending_storage=None):
        self.refresh_trash()
        self._refresh_times()
        view=p.get('view','all')
        filters={'all':'1','trash':'1','picks':'selected=1','daily':'id IN ('+DAILY+')','favorites':'favorite=1','review':"kind='待确认'",
                'excluded':"kind NOT IN ('风景照','单人照','待确认')",'landscape':"kind='风景照'",
                'portrait':"kind='单人照'",'similar':'sim IS NOT NULL','burst':'burst IS NOT NULL',
                'exact':'id IN (SELECT pid FROM locations GROUP BY pid HAVING count(distinct locator)>1)'}
        if view=='recent':
            self.recent_records()
            filters['recent']='m1_recent_edit(id) IS NOT NULL AND selected=0 AND manual_pick=0'
        if self.friend:
            from m9.library import GROUP
            filters['group']="kind='单人照' AND "+GROUP
            filters['portrait']+=' AND NOT '+GROUP
        where=filters[view]+(' AND m1_recyclable(hash)' if view=='trash' else ' AND m1_trashed_at(hash) IS NULL')
        args=[]
        if view in ('picks','daily'):
            category=p.get('category','all')
            if self.friend and category in ('group','portrait'):
                where+=' AND '+filters[category]
                category='all'
            if category not in ('all','landscape','portrait'):
                raise ValueError('请选择精选类别')
            if category!='all':
                # Filter by category after daily selection to preserve group choices and daily quotas.
                where+=' AND kind=?'
                args.append('风景照' if category=='landscape' else '单人照')
        if p.get('batch'):
            where+=' AND id IN (SELECT pid FROM job_photos WHERE job=?)'
            args.append(int(p['batch']))
            if p.get('batchScope')=='picked':
                where+=' AND selected=1'
            elif p.get('batchScope')=='dependent':
                if pending_storage is None:
                    raise ValueError('请刷新本批原片清单')
                where+=' AND id IN (SELECT value FROM json_each(?))'
                args.append(dumps(pending_storage))
        if p.get('source'):
            where+=' AND id IN (SELECT pid FROM locations WHERE sid=?)'
            args.append(int(p['source']))
        q=str(p.get('q','')).strip()[:150]
        if q:
            where+=' AND (instr(lower(note),lower(?)) OR instr(taken,?) OR instr(kind,?) OR instr(reason,?) OR id IN (SELECT pid FROM locations WHERE instr(lower(name),lower(?)))'
            args.extend([q]*5)
            if self._confirmed_times:
                where+=' OR instr(m1_display_time(hash,taken),?)'
                args.append(q.replace(' ','T'))
            if matches:
                where+=' OR id IN (SELECT value FROM json_each(?))'
                args.append(dumps(matches))
            where+=')'
        date_column='m1_display_time(hash,taken)' if self._confirmed_times else 'taken'
        orders={'date':date_column+' DESC,id DESC','quality':'score DESC,id DESC','recent':'id DESC'}
        if view=='trash':
            orders['trashed']='m1_trashed_at(hash) DESC,id DESC'
        order=orders[p.get('sort','trashed' if view=='trash' else 'date')]
        if view=='recent':
            order='m1_recent_edit(id) DESC'
        size=min(60,max(1,int(p.get('size',30))))
        offset=max(0,int(p.get('page',1))-1)*size
        sql='SELECT * FROM library WHERE '+where
        if view in ('similar','burst'):
            col='sim' if view=='similar' else 'burst'
            priority=BURST_ORDER if col=='burst' else 'best DESC,score DESC,id'
            sql='SELECT * FROM (SELECT *,row_number() OVER(PARTITION BY '+col+' ORDER BY '+priority+') AS rn FROM ('+sql+')) WHERE rn=1'
        if p.get('orderOnly') is True:
            # Return IDs for the current sort and filter. Repeated edits change the results and
            # invalidate page offsets.
            return dict(ids=[x[0] for x in self.db.execute('SELECT id FROM ('+sql+') ORDER BY '+order,args)])
        total=self.db.execute('SELECT COUNT(*) FROM ('+sql+')',args).fetchone()[0]
        rows=self.db.execute(sql+' ORDER BY '+order+' LIMIT ? OFFSET ?',(*args,size,offset))
        return dict(total=total,items=[self.photo(r) for r in rows])

    def detail(self,pid):
        self.refresh_trash()
        self._refresh_times()
        r=self.db.execute('SELECT * FROM library WHERE id=?',(pid,)).fetchone()
        if not r or self.trashed.get(r['hash'])==trash.PURGED:
            raise ValueError('照片不存在')
        def peers(column):
            if r[column] is None or r['hash'] in self.trashed:
                return []
            priority=BURST_ORDER if column=='burst' else 'best DESC,score DESC,id'
            rows=self.db.execute('SELECT * FROM library WHERE '+column+'=? AND m1_trashed_at(hash) IS NULL ORDER BY '+priority+' LIMIT 80',(r[column],))
            return [self.photo(row) for row in rows]
        photo=self.photo(r)
        img=self.large/(r['hash']+'.jpg')
        preview=photo['thumb']
        if img.is_file():
            preview=url(img.read_bytes())
            try:
                os.utime(img)
            except OSError:
                pass
        locs=[dict(path=f['path'],source=f['source'],state=f['state']) for f in self.paths(pid)]
        info=json.loads(r['meta'])
        meta={k:info.get(k) for k in ('width','height','model','alt','format','linkedTime','linkedGPS')}
        meta.update(bytes=r['bytes'],cachedOnly=bool(r['cached']))
        return dict(photo=photo,preview=preview,files=locs,similar=peers('sim'),burst=peers('burst'),meta=meta)
````

</details>

<details>
<summary><code>m1/reader.py</code></summary>

````python
"""Access sources only in worker processes with timeouts. Never write to user files."""
from __future__ import annotations
import hashlib
import io
import multiprocessing as mp
import os
from pathlib import Path
import stat
import time

EXT = {'.jpg','.jpeg','.png','.heic','.heif','.webp','.tiff','.tif','.livp','.bmp','.gif','.avif'}
MAX_BYTES = 96 * 1024**2
MAX_PIXELS = 64_000_000
FLAGS = stat.FILE_ATTRIBUTE_OFFLINE | stat.FILE_ATTRIBUTE_REPARSE_POINT | 0x40000 | 0x400000

def safe_stat(path):
    info = os.stat(path, follow_symlinks=False)
    if stat.S_ISLNK(info.st_mode) or getattr(info,'st_file_attributes',0) & FLAGS:
        raise PermissionError('链接或云占位符')
    return info

def verify_chain(path):
    if not path.is_absolute() or path.anchor.startswith('\\\\') or ':' in str(path)[2:]:
        raise ValueError('不支持的文件位置')
    for parent in reversed(path.parents):
        if parent != Path(path.anchor):
            safe_stat(parent)
    return safe_stat(path)

def entry(path,info):
    return (str(path), info.st_size, info.st_mtime_ns)

def enumerate_root(root,blocked):
    root=Path(root)
    if root==Path(root.anchor):
        raise PermissionError('不扫描整个盘符')
    info=verify_chain(root)
    if stat.S_ISREG(info.st_mode):
        if root.suffix.lower() in EXT:
            yield [entry(root,info)],0
        else:
            raise ValueError('不支持的格式')
        return
    todo=[root]
    while todo:
        path=todo.pop()
        if os.path.normcase(str(path)) in blocked:
            continue
        part=[]
        failures=0
        try:
            safe_stat(path)
            with os.scandir(path) as files:
                for f in files:
                    try:
                        if f.is_symlink() or f.name.startswith('.'):
                            continue
                        if f.is_dir(follow_symlinks=False):
                            m=f.stat(follow_symlinks=False)
                            if not getattr(m,'st_file_attributes',0) & (FLAGS | stat.FILE_ATTRIBUTE_HIDDEN | stat.FILE_ATTRIBUTE_SYSTEM):
                                todo.append(Path(f.path))
                        elif Path(f.name).suffix.lower() in EXT and f.is_file(follow_symlinks=False):
                            m=f.stat(follow_symlinks=False)
                            if not getattr(m,'st_file_attributes',0) & FLAGS:
                                part.append(entry(f.path,m))
                    except OSError:
                        failures+=1
                    if len(part)>=128:
                        yield part,failures
                        part,failures=[],0
        except OSError:
            if path==root:
                raise
            failures+=1
        yield part,failures

def read_file(data):
    path,size,mtime=data
    p=Path(path)
    if p.suffix.lower() not in EXT:
        raise ValueError()
    st=verify_chain(p)
    if not stat.S_ISREG(st.st_mode) or not 0 < st.st_size <= MAX_BYTES:
        raise ValueError()
    if size is not None and (st.st_size,st.st_mtime_ns)!=(size,mtime):
        raise OSError('源文件属性变更')
    with p.open('rb') as f:
        buf=f.read(st.st_size+1)
    after=safe_stat(p)
    if len(buf)!=st.st_size or entry(p,st)!=entry(p,after):
        raise OSError('源文件读取不完整或发生变更')
    return buf,hashlib.sha256(buf).hexdigest()

def jpeg(im,edge,q):
    from PIL import Image
    if max(im.size)>edge:
        im.thumbnail((edge,edge),Image.Resampling.LANCZOS)
    out=io.BytesIO()
    im.convert('RGB').save(out,'JPEG',quality=q,exif=b'')
    return out.getvalue()

def decode(buf,full=False,live=False):
    from PIL import Image,ImageOps
    from scripts.photo_metadata import metadata,textval
    if live:
        from .livephoto import extract_still
        buf=extract_still(buf)
    with Image.open(io.BytesIO(buf),formats=['JPEG','HEIF','PNG','WEBP','TIFF','BMP','GIF','AVIF']) as img:
        if img.width*img.height>MAX_PIXELS:
            raise ValueError('超大像素图片')
        img.load()
        extra=metadata(img)
        try:
            model=textval(img.getexif().get(272))[:150]
        except Exception:
            model=''
        # Keep an explicit front-camera flag only. Its absence does not imply a rear camera.
        try:
            lens=textval(img.getexif().get_ifd(34665).get(42036)).lower()
            if any(term in lens for term in ('front camera','front-facing','front facing','front true','前置','selfie')):
                extra['front_lens']=True
        except (AttributeError,KeyError,OSError,TypeError,ValueError,SyntaxError):
            pass
        extra.update(width=img.width,height=img.height,model=model,format=('LIVP · ' if live else '')+img.format)
        ImageOps.exif_transpose(img,in_place=True)
        img.info.clear()
        if full:
            return jpeg(img,5000,93)
        preview=jpeg(img,960,88)
        thumb=jpeg(img,312,83)
        return extra,preview,thumb

def worker(conn):
    import pillow_heif
    pillow_heif.register_heif_opener()
    iterator=None
    buf=None
    try:
        while True:
            action,args=conn.recv()
            try:
                if action=='walk':
                    iterator=enumerate_root(*args)
                    value=next(iterator,None)
                elif action=='next':
                    value=next(iterator,None)
                elif action=='hash':
                    buf=None
                    buf,value=read_file(args)
                    live=Path(args[0]).suffix.lower()=='.livp'
                elif action=='decode':
                    value=decode(buf,live=live)
                    buf=None
                elif action=='preview':
                    path,digest,full=args
                    buf,found=read_file((path,None,None))
                    if found!=digest:
                        raise ValueError('来源已变更')
                    value=decode(buf,full,Path(path).suffix.lower()=='.livp')
                    buf=None
                elif action=='reveal':
                    target=Path(args)
                    verify_chain(target)
                    if target.is_file():
                        target=target.parent
                    os.startfile(str(target))
                    value=True
                else:
                    return
                conn.send((True,value))
            except Exception as exc:
                buf=None
                code=('没有读取权限' if isinstance(exc,PermissionError) else
                      '路径不可用' if isinstance(exc,FileNotFoundError) else
                      '解码失败或超过图片限制' if action=='decode' else
                      '内容或属性已变更、格式不支持' if isinstance(exc,ValueError) else
                      '读取失败或连接中断')
                conn.send((False,code))
    except (EOFError,BrokenPipeError,OSError):
        pass

class StopWork(Exception):
    pass

class Reader:
    def __init__(self,stopped=lambda:False):
        self.proc=None
        self.stopped=stopped

    def shutdown(self):
        if self.proc is not None:
            self.conn.close()
            if self.proc.is_alive():
                self.proc.terminate()
            self.proc.join(.3)
            self.proc=None

    def ask(self,action,args=(),timeout=12):
        if self.stopped():
            raise StopWork()
        if self.proc is None:
            ctx=mp.get_context('spawn')
            self.conn,other=ctx.Pipe()
            self.proc=ctx.Process(target=worker,args=(other,),daemon=True)
            self.proc.start()
            other.close()
        start=time.monotonic()
        try:
            self.conn.send((action,args))
            while True:
                if self.stopped():
                    self.shutdown()
                    raise StopWork()
                remaining=timeout-(time.monotonic()-start)
                if remaining<=0:
                    self.shutdown()
                    raise TimeoutError('连接超时')
                if self.conn.poll(min(.12,remaining)):
                    break
            success,value=self.conn.recv()
        except TimeoutError:
            raise
        except (EOFError,OSError):
            self.shutdown()
            raise OSError('读取进程失去响应')
        if not success:
            raise OSError(value)
        return value

    def __enter__(self):
        return self

    def __exit__(self,*args):
        self.shutdown()
````

</details>

<details>
<summary><code>m1/livephoto.py</code></summary>

````python
"""Extract the LIVP still in memory. Hash the complete container for file identity."""
import io
import stat
import struct
import zipfile
import zlib

_MAX_IMAGE = 48 * 1024**2
_MAX_ARCHIVE = 128 * 1024**2
_MAX_TOTAL = 160 * 1024**2
_MAX_COMMENT = 1024
_SUFFIXES = {"jpg", "jpeg", "heic", "heif", "png"}
_MOVIES = {"mov", "mp4", "m4v"}
_ERROR = "实况照片格式无效或超过安全限制"


def _image_type(buf):
    if buf.startswith(b"\xff\xd8\xff"):
        return "jpg"
    if buf.startswith(b"\x89PNG\r\n\x1a\n"):
        return "png"
    if (buf[4:8] == b"ftyp" and buf[8:12] in
            (b"heic", b"heix", b"hevc", b"hevx", b"mif1", b"msf1")):
        return "heic"
    return None


def _check_container(buf):
    # Require a single-volume ZIP with one unambiguous end record. Check short comment lengths without
    # decoding them.
    if not buf.startswith(b"PK\x03\x04") or len(buf) < 22:
        raise ValueError()
    start = max(0, len(buf) - 22 - _MAX_COMMENT)
    end = buf.find(b"PK\x05\x06", start)
    if end < 0 or end + 22 > len(buf) or buf.find(b"PK\x05\x06", end + 4) != -1:
        raise ValueError()
    tag, disk, central_disk, entries, total, size, pos, comment = struct.unpack_from(
        "<4s4H2IH", buf, end)
    if (tag != b"PK\x05\x06" or buf[end - 20:end - 16] == b"PK\x06\x07"
            or disk or central_disk or entries != 2 or total != 2
            or end + 22 + comment != len(buf) or comment > _MAX_COMMENT
            or not 92 <= size <= 16384 or pos + size != end):
        raise ValueError()
    return pos


def _check_extra(extra):
    # A local member header can enable ZIP64 even without a ZIP64 end record.
    offset = 0
    while offset < len(extra):
        field, size = struct.unpack_from("<HH", extra, offset)
        offset += 4 + size
        if field == 1 or offset > len(extra):
            raise ValueError()


def _check_layout(buf, entries, central):
    # Reject prefixes, gaps and duplicate directories. Inspect headers and descriptors without reading
    # video data.
    offset = 0
    for info in sorted(entries, key=lambda entry: entry.header_offset):
        if info.header_offset != offset or info.volume:
            raise ValueError()
        flags, method = struct.unpack_from("<HH", buf, offset + 6)
        crc, packed, size, name_len, extra_len = struct.unpack_from("<IIIHH", buf, offset + 14)
        if (flags != info.flag_bits or method != info.compress_type
                or 0xffffffff in (packed, size)):
            raise ValueError()
        offset += 30 + name_len
        _check_extra(info.extra)
        _check_extra(buf[offset:offset + extra_len])
        offset += extra_len + info.compress_size
        if flags & 8:
            if buf[offset:offset + 4] == b"PK\x07\x08":
                offset += 4
            crc, packed, size = struct.unpack_from("<III", buf, offset)
            offset += 12
        if (crc, packed, size) != (info.CRC, info.compress_size, info.file_size):
            raise ValueError()
    if offset != central:
        raise ValueError()


def _check_member(info):
    name = info.orig_filename
    # Require two regular files at the archive root. Reject paths, device files and links even in
    # memory.
    kind = stat.S_IFMT(info.external_attr >> 16)
    if (not name or len(name) > 255 or name != name.strip(" .")
            or name != info.filename or any(c in name for c in '/\\:*?"<>|')
            or any(ord(c) < 32 for c in name) or kind not in (0, stat.S_IFREG)
            or info.external_attr & 0x10 or info.flag_bits & 0x41
            or info.compress_type not in (zipfile.ZIP_STORED, zipfile.ZIP_DEFLATED)
            or not 0 < info.file_size <= _MAX_ARCHIVE
            or info.file_size > 128 * info.compress_size):
        raise ValueError()
    stem, sep, ext = name.rpartition(".")
    if not stem or not sep or stem.split(".")[0].rstrip().upper() in {
        "CON", "PRN", "AUX", "NUL", *(f"{d}{i}" for d in ("COM", "LPT") for i in range(1, 10))
    }:
        raise ValueError()
    return ext.lower()


def extract_still(buf: bytes) -> bytes:
    """Accept JPEG/HEIF stills or one still and one video in a LIVP. The caller must decode and
    verify pixel counts.
    """
    try:
        if not isinstance(buf, bytes) or not 0 < len(buf) <= _MAX_ARCHIVE:
            raise ValueError()
        if len(buf) <= _MAX_IMAGE and _image_type(buf) in ("jpg", "heic"):
            return buf
        central = _check_container(buf)
        with zipfile.ZipFile(io.BytesIO(buf)) as archive:
            entries = archive.infolist()
            if len(entries) != 2 or sum(i.file_size for i in entries) > _MAX_TOTAL:
                raise ValueError()
            _check_layout(buf, entries, central)
            still = None
            for info in entries:
                ext = _check_member(info)
                if ext in _SUFFIXES and still is None and info.file_size <= _MAX_IMAGE:
                    still = info
                elif ext not in _MOVIES:
                    raise ValueError()
            if still is None:
                raise ValueError()
            for info in entries:
                # Check headers, filenames and member bounds with the standard library. Never read,
                # extract or save video.
                with archive.open(info) as src:
                    if info is still:
                        payload = src.read(_MAX_IMAGE + 1)
            if len(payload) != still.file_size or not _image_type(payload):
                raise ValueError()
            return payload
    except (ValueError, RuntimeError, EOFError, OSError, OverflowError, struct.error,
            zipfile.BadZipFile, zipfile.LargeZipFile, zlib.error) as exc:
        raise OSError(_ERROR) from exc
````

</details>

<details>
<summary><code>m1/metadata_links.py</code></summary>

````python
"""Verify Camera and cloud copies in memory. Return links and missing fields without editing originals."""
from collections import defaultdict
from datetime import datetime
from functools import lru_cache
import json

import numpy as np
from PIL import Image

from .ranking import _read_cells
from .variant import _corr, _descriptor, _features


def _fields(row):
    """Require actual capture times and numeric coordinates. Ignore conflicting index and source metadata."""
    meta = row.get('meta') or {}
    if isinstance(meta, str):
        try:
            meta = json.loads(meta)
        except ValueError:
            return None
    if not isinstance(meta, dict):
        return None
    taken = row.get('taken') or meta.get('date') or ''
    if taken:
        try:
            clock = datetime.fromisoformat(taken)
            if (len(taken) < 16 or clock.tzinfo is not None or clock.year < 1900
                    or clock.date() > datetime.today().date()
                    or (meta.get('date') and meta['date'] != taken)):
                return None
        except (ValueError, TypeError):
            return None
    gps = row.get('gps')
    if gps is None:
        gps = meta.get('gps')
    if gps is not None:
        if (not isinstance(gps, (list, tuple)) or len(gps) != 2
                or any(type(n) not in (int, float) for n in gps)
                or not (73 < gps[0] < 136 and 3 < gps[1] < 54)
                or (meta.get('gps') is not None and list(gps) != meta['gps'])):
            return None
        gps = tuple(gps)
    return taken, gps


def _same_frame(a, b, *, recompressed=False):
    # Do not shift or crop to align. Bursts and similar poses cannot share coordinates.
    # 不平移或裁切对齐。普通连拍和姿势相似的照片不能互借定位。
    if a is None or b is None:
        return False
    gray, rgb, fine = a
    other, color, detail = b
    if min(gray.std(), other.std()) < 10 or _corr(gray, other) < (.997 if recompressed else .993):
        return False
    # For display deduplication only, tolerate softer edges after recompression and apply stricter
    # checks
    # to the whole image and subpixel shifts. Residuals along gradients may reveal a separate
    # exposure.
    coarse_limit, fine_limit = .994, .97
    if recompressed:
        coarse_limit, fine_limit = .98, .90
        residual = fine - fine.mean() - (detail - detail.mean()) * (fine.std() / max(1., detail.std()))
        for gradient in np.gradient((fine + detail) * .5):
            if abs((residual * gradient).mean()) > .08 * max(1., (gradient * gradient).mean()):
                return False
    for axis in (0, 1):
        if (_corr(np.diff(gray, axis=axis), np.diff(other, axis=axis)) < coarse_limit
                or _corr(np.diff(fine, axis=axis), np.diff(detail, axis=axis)) < fine_limit):
            return False
    # Compensate only for global exposure and color changes. Even small local movements can veto a
    # match.
    # 只抵消整幅图统一的曝光、色调变化。小范围人物动作也有否决权。
    for x, y in ((fine, detail), (rgb, color)):
        scale = x.std(axis=(0, 1)) / np.maximum(y.std(axis=(0, 1)), 1.)
        diff = np.abs(x - x.mean(axis=(0, 1)) - (y - y.mean(axis=(0, 1))) * scale)
        if diff.ndim == 3:
            diff = diff.mean(axis=2)
        if (diff.mean() > 3 or diff.max() > 36
                or diff.reshape(len(x)//5, 5, -1, 5).mean(axis=(1, 3)).max() > 13):
            return False
    return True


def _bands(bits):
    # At most seven changed bits leave at least one of eight segments unchanged.
    return ((k, bits >> k & 255) for k in range(0, 64, 8))


def _frames(load):
    @lru_cache(maxsize=32)
    def frame(key):
        try:
            with load(key) as im:
                if min(im.size) < 160:
                    return None
                gray, rgb, _, _ = _features(im, False, None)
                fine = np.asarray(im.convert('L').resize((160, 160), Image.Resampling.LANCZOS),
                                  dtype=np.float32)
                return gray, rgb, fine
        except InterruptedError:
            raise
        except (OSError, ValueError):
            return None
    return frame


def camera_versions(data, load, stopped):
    """Map eligible cloud photo IDs to matching Camera IDs for display deduplication only."""
    buckets = defaultdict(list)
    cameras, clouds = {}, {}
    for pid, row in data.items():
        if stopped():
            raise InterruptedError()
        if not row.get('camera') and (not row.get('cloud_only') or row.get('limit')):
            continue
        d = _descriptor(row)
        if d is None:
            continue
        item = d[0], d[1], _read_cells(d[3])[:576]
        if row.get('camera'):
            cameras[pid] = item
            for band in _bands(d[0]):
                buckets[band].append(pid)
        else:
            clouds[pid] = item

    frame = _frames(load)
    versions = {}
    for pid, (bits, aspect, cells) in clouds.items():
        if stopped():
            raise InterruptedError()
        choices = []
        for i in {i for band in _bands(bits) for i in buckets.get(band, ())}:
            other, ratio, signature = cameras[i]
            distance = (bits ^ other).bit_count()
            if distance > 7 or abs(ratio - aspect) > .01 * min(ratio, aspect):
                continue
            score = _corr(cells, signature)
            if score >= .99:
                choices.append((distance, -score, i))
        # Dates, filenames, sources and automatic labels cannot replace direct image comparisons.
        for _, _, i in sorted(choices):
            if stopped():
                raise InterruptedError()
            a, b = frame(data[i]['hash']), frame(data[pid]['hash'])
            if _same_frame(a, b) or _same_frame(a, b, recompressed=True):
                versions[pid] = i
                break
    frame.cache_clear()
    return versions


def build_links(data, load, time_notes, stopped):
    """Return Camera digest, cloud digest, supplemental time and coordinate JSON regardless of selection."""
    buckets = defaultdict(list)
    donors, targets = {}, {}
    for pid, row in data.items():
        if stopped():
            raise InterruptedError()
        camera = row.get('camera')
        if not camera and not row.get('cloud_only'):
            continue
        fields = _fields(row)
        if fields is None:
            continue
        taken, gps = fields
        if camera and gps and (taken or row['hash'] in time_notes):
            continue
        if not camera and not (gps or taken):
            continue
        d = _descriptor(row)
        if d is None:
            continue
        item = d[0], d[1], _read_cells(d[3])[:576], taken, gps
        if camera:
            targets[pid] = item
        else:
            donors[pid] = item
            for band in _bands(d[0]):
                buckets[band].append(pid)

    frame = _frames(load)
    links = []
    for pid, (bits, aspect, cells, taken, gps) in targets.items():
        if stopped():
            raise InterruptedError()
        key = data[pid]['hash']
        matches = []
        times = {taken} if taken else set()
        points = {gps} if gps else set()
        candidates = {i for band in _bands(bits) for i in buckets.get(band, ())}
        for i in sorted(candidates):
            other, ratio, signature, when, xy = donors[i]
            if (bits ^ other).bit_count() > 7 or abs(ratio - aspect) > .01 * min(ratio, aspect):
                continue
            source = data[i]['hash']
            if key == source or _corr(cells, signature) < .99:
                continue
            if stopped():
                raise InterruptedError()
            if not _same_frame(frame(key), frame(source)):
                continue
            if when:
                times.add(when)
            if xy:
                points.add(xy)
            # Manual dates may specify only a year or month. Check known fields without filling gaps.
            confirmed = [time_notes.get(k, {}).get('value') for k in (key, source)]
            if (len(times) > 1 or len(points) > 1
                    or any(v and not t.startswith(v) for t in times for v in confirmed)):
                matches.clear()
                break
            date = when if not taken and key not in time_notes and source not in time_notes else ''
            location = json.dumps(xy) if xy and not gps else ''
            if date or location:
                matches.append((key, source, date, location))
        if matches:
            # Time and location must come from the same version. Never combine metadata from different
            # images.
            # 时间和坐标必须能追溯到同一版本，不能拼接多张照片的元数据。
            links.append(max(matches, key=lambda m: int(bool(m[2])) + int(bool(m[3]))))
    frame.cache_clear()
    return links
````

</details>

<details>
<summary><code>m1/reference_store.py</code></summary>

````python
"""Keep original JPEG previews of existing Camera candidates for personal use. Omit vectors,
identities and source paths.
"""
from contextlib import contextmanager, closing
from hashlib import sha256
from io import BytesIO
import os
from pathlib import Path
import re
import sqlite3
import stat
from tempfile import NamedTemporaryFile
from zipfile import BadZipFile, ZipFile, ZipInfo, ZIP_STORED

from PIL import Image

from .reader import verify_chain

FILE = 'camera-references.zip'
_LIMIT = 512 * 1024**2
_ENTRY_LIMIT = 12 * 1024**2
_ENTRY = re.compile(r'Camera/([0-9a-f]{64})-([0-9a-f]{64})\.jpg')
_BAD = '独立本人参考照片校验失败，请保留现有资料，检查个人版备份。'


def _size(file, limit):
    info = verify_chain(file)
    if (not stat.S_ISREG(info.st_mode) or info.st_nlink != 1
            or not 0 < info.st_size <= limit):
        raise ValueError(_BAD)
    return info.st_size


def present(home):
    home = Path(home)
    if (home.parent / 'm9' / 'profile.json').is_file():
        return False
    try:
        _size(home / FILE, _LIMIT)
        return True
    except FileNotFoundError:
        return False


def _decode(data):
    with Image.open(BytesIO(data), formats=['JPEG']) as im:
        if (im.width * im.height > 4096**2 or im.mode != 'RGB'
                or any(k in im.info for k in ('exif', 'xmp', 'icc_profile', 'comment'))):
            raise ValueError(_BAD)
        im.load()
        return im.copy()


class Archive:
    def __init__(self, z):
        self.zip = z
        self.members = {}
        if z.comment or not 1 <= len(z.infolist()) <= 4096:
            raise ValueError(_BAD)
        total = 0
        for entry in z.infolist():
            match = _ENTRY.fullmatch(entry.orig_filename)
            total += entry.file_size
            if (not match or match[1] in self.members or entry.extra or entry.comment or
                    not 0 < entry.file_size <= _ENTRY_LIMIT or total > _LIMIT or
                    entry.compress_type != ZIP_STORED or entry.flag_bits or
                    entry.compress_size != entry.file_size):
                raise ValueError(_BAD)
            self.members[match[1]] = entry, match[2]

    def image(self, digest):
        entry, expected = self.members[digest]
        raw = self.zip.read(entry)
        if sha256(raw).hexdigest() != expected:
            raise ValueError(_BAD)
        return _decode(raw)


@contextmanager
def _archive(path):
    _size(path, _LIMIT)
    try:
        with ZipFile(path, 'r') as z:
            yield Archive(z)
    except (BadZipFile, NotImplementedError, Image.DecompressionBombError) as exc:
        raise ValueError(_BAD) from exc


@contextmanager
def open_store(home):
    if not present(home):
        yield None
        return
    with _archive(Path(home) / FILE) as archive:
        yield archive


def validate(path):
    """Validate read-only, including digest-named objects in migration backups."""
    with _archive(Path(path)) as archive:
        for digest in archive.members:
            archive.image(digest).close()
        return len(archive.members)


def camera_root(db, home):
    """Preserve registration behavior. Stored copies remain available when the original path goes offline."""
    row = db.execute("""SELECT root FROM sources s WHERE s.kind='phone' AND EXISTS(
        SELECT 1 FROM locations l WHERE l.sid=s.id AND l.state='可用')""").fetchone()
    if row and Path(row[0]).is_absolute() and Path(row[0]).name.casefold() == 'camera':
        return Path(row[0])
    if present(home):
        row = db.execute("SELECT root FROM sources WHERE kind='phone'").fetchone()
        if row and Path(row[0]).is_absolute() and Path(row[0]).name.casefold() == 'camera':
            return Path(row[0])
        return Path(home) / FILE / 'Camera'


def bind_reference_rows(db, home):
    """Supply stored references to a read-only selection snapshot. Leave database fields and
    source states unchanged.

    Follow the frozen rules for paths relative to Camera and phone roots. Supply logical paths
    only for offline
    Camera records with stored copies. Preserve camera_source, cloud_source, ordering, groups,
    dates and manual decisions.
    """
    if not present(home):
        return
    with open_store(home) as archive:
        saved = frozenset(archive.members)
    camera = camera_root(db, home)
    if not camera:
        return
    last = indexes = None

    def reference_row(cursor, values):
        nonlocal last, indexes
        if cursor.description is not last:
            last = cursor.description
            names = [col[0] for col in last]
            indexes = None
            if all(name in names for name in ('hash','phone','camera_source')):
                indexes = tuple(names.index(k) for k in ('hash','phone','camera_source'))
        if indexes:
            digest, phone, camera_source = indexes
            if values[phone] is None and values[camera_source] and values[digest] in saved:
                locator = str(camera / (values[digest] + '.jpg'))
                values = values[:phone] + (locator,) + values[phone+1:]
        return sqlite3.Row(cursor, values)

    db.row_factory = reference_row


def preserve(home):
    """Use only for explicit personal edition upgrades. Verify existing packages without expanding
    or replacing them.
    """
    from .personal import reference_rows
    from .rescreen import connect
    from .triprule import _rows
    home = Path(home)
    if (home.parent / 'm9').exists():
        raise ValueError('不能将个人参考写入亲友版。')
    target = home / FILE
    if present(home):
        return validate(target)
    with closing(connect(home)) as db:
        camera = camera_root(db, home)
        if not camera:
            raise ValueError('未找到可用的 Camera 参考记录。')
        rows = reference_rows(_rows(db), camera)
    if not rows or len(rows) > 4096:
        raise ValueError('请核对本人参考候选数量。')
    tmp = NamedTemporaryFile(dir=home, prefix='.camera-', suffix='.tmp', delete=False)
    path = Path(tmp.name)
    try:
        with tmp, ZipFile(tmp, 'w', compression=ZIP_STORED, allowZip64=False) as z:
            for row in rows:
                digest = row['hash']
                if not re.fullmatch('[0-9a-f]{64}', digest):
                    raise ValueError(_BAD)
                src = home / 'preview' / (digest + '.jpg')
                size = _size(src, _ENTRY_LIMIT)
                data = src.read_bytes()
                if len(data) != size or tmp.tell() + size > _LIMIT:
                    raise ValueError(_BAD)
                _decode(data).close()
                # Copy bytes exactly to preserve input pixels, dates and groups for the frozen rules.
                entry = ZipInfo('Camera/' + digest + '-' + sha256(data).hexdigest() + '.jpg')
                z.writestr(entry, data)
        with path.open('r+b') as stream:
            os.fsync(stream.fileno())
        if validate(path) != len(rows):
            raise ValueError(_BAD)
        if os.name == 'nt':
            path.rename(target)  # Publish atomically within the same Windows directory. Fail if the target exists.
        else:
            os.link(path, target)
        return len(rows)
    finally:
        path.unlink(missing_ok=True)
````

</details>

<details>
<summary><code>m1/copy_guard.py</code></summary>

````python
"""M1 checks exclusion events under the trash locking policy without changing records or schema."""
from contextlib import closing, contextmanager
from pathlib import Path
import os
import sqlite3
import stat
from typing import NamedTuple

from . import recent, trash
from .reader import verify_chain


class Pending(NamedTuple):
    pid: int
    digest: str
    size: int
    removal: recent.Removal
    sources: tuple


def _valid(path):
    st = verify_chain(path)
    if not stat.S_ISREG(st.st_mode) or st.st_nlink != 1:
        raise ValueError("图库文件状态异常，已保留照片。")
    return st


@contextmanager
def _snapshot(home, reserve=False):
    dbfile = Path(home) / 'travel.sqlite3'
    before = _valid(dbfile)
    for suffix in ('-wal', '-shm', '-journal'):
        try:
            _valid(Path(str(dbfile) + suffix))
        except FileNotFoundError:
            pass
    # Enumerate read-only, then acquire the M1 write reservation just before cleanup to block
    # concurrent restores.
    mode = 'rw' if reserve else 'ro'
    with closing(sqlite3.connect(dbfile.as_uri() + '?mode=' + mode, uri=True, timeout=1)) as db:
        db.execute('PRAGMA trusted_schema=OFF')
        if reserve:
            db.execute('BEGIN IMMEDIATE')
        db.execute('PRAGMA query_only=ON')
        if not reserve:
            db.execute('BEGIN')
        try:
            if (not os.path.samestat(before, _valid(dbfile)) or
                    db.execute('PRAGMA user_version').fetchone()[0] != 2):
                raise ValueError("图库已切换，已保留照片。")
            yield db
        finally:
            db.rollback()


def _pending(db, home, pid=None):
    records = recent.history(db, trash.read(home), pid_filter=pid)
    eligible = {i: r for i, r in records.items() if r.since > 0}
    if not eligible:
        return []
    params = () if pid is None else (pid,)
    subset = '' if pid is None else ' AND p.id=?'
    items = {}
    for i, digest, size in db.execute("""
            SELECT p.id,p.hash,p.bytes FROM library p
            WHERE p.selected=0 AND p.manual_pick=0
            AND NOT EXISTS(SELECT 1 FROM library other
                           WHERE other.hash=p.hash AND other.selected=1)""" + subset, params):
        if i in eligible:
            items[i] = (digest, size, [])
    if not items:
        return []
    subset = '' if pid is None else ' AND l.pid=?'
    for i, path, root in db.execute("""
            SELECT l.pid,l.path,s.root FROM locations l JOIN sources s ON l.sid=s.id
            WHERE l.state='可用' AND s.state!='离线'
            AND s.kind IN ('phone','cloud','folder','files','local')""" + subset + ' ORDER BY l.id', params):
        if i in items and isinstance(path, str) and isinstance(root, str):
            items[i][2].append((path, root))
    return [Pending(i, digest, size, eligible[i], tuple(paths))
            for i, (digest, size, paths) in items.items()]


def pending(home, pid=None):
    with _snapshot(home) as db:
        return _pending(db, home, pid)


@contextmanager
def unchanged(home, item):
    """After verifying the file hash, recheck the photo, edit, trash, inclusion and source records
    under lock.
    """
    with _snapshot(home, reserve=True) as db:
        yield _pending(db, home, item.pid) == [item]
````

</details>

<details>
<summary><code>m1/reimport.py</code></summary>

````python
"""Keep confirmation in memory for the current manual import only. Scans, old batches and restarts
confer no permission.
"""
from itertools import islice
from pathlib import Path
from secrets import token_hex
from time import monotonic

from . import recent, trash
from .library import dumps, stamp
from .reader import Reader, verify_chain


_STALE = "本次导入或移除记录已变化，请重新选择原图导入。"
_PAGE = 500


def _identity(home):
    info = verify_chain((home / trash.FILE).absolute())
    db = verify_chain((home / "travel.sqlite3").absolute())
    return db.st_dev, db.st_ino, info.st_dev, info.st_ino, info.st_size, info.st_mtime_ns


class Reimport:
    def __init__(self, home, job, deleted):
        self.home, self.job, self.deleted = home, job, deleted
        self.identity = _identity(home)
        self.found = {}
        self.total = self.accepted = self.hits = 0
        self.token = None
        self.deadline = None

    def renew(self):
        # Bound the wait when the window disconnects or nobody answers. Expiry unblocks no files.
        self.deadline = monotonic() + 15*60

    def pending(self):
        if self.deadline is not None and monotonic() >= self.deadline:
            self.found.clear()
            self.token = None
        return bool(self.found)

    def match(self, item, pid, digest):
        if digest not in self.deleted or item["job"] != self.job:
            return
        self.hits += 1
        if pid not in self.found:
            self.found[pid] = (digest, item)
            self.total += 1

    def offer(self, job, ready):
        if not job or job["id"] != self.job:
            self.found.clear()
            return
        job.update(purged=self.total, reimported=self.accepted)
        if not ready or not self.pending() or job["state"] not in ("已完成","有失败","等待重连"):
            return
        try:
            if self.identity != _identity(self.home):
                self.found.clear()
                return
        except (OSError, ValueError):
            self.found.clear()
            return
        # Keep the page stable during polling to avoid interrupting individual reviews.
        self.renew()
        if not self.token:
            self.token = token_hex(24)
        items = []
        for pid, (_, item) in islice(self.found.items(), _PAGE):
            path = Path(item["path"])
            items.append(dict(id=pid, name=path.name, folder=path.parent.name))
        return dict(job=self.job, token=self.token, count=len(self.found), items=items)

    def verify(self, backend, payload, discard):
        keys = {"job","token"} if discard else {"job","token","ids"}
        job = backend._last()
        if (set(payload) != keys or type(payload["job"]) is not int or payload["job"] != self.job
                or not self.token or payload["token"] != self.token or not self.pending()
                or not job or job["id"] != self.job or backend.reimport is not self
                or job["state"] not in ("已完成","有失败","等待重连")
                or not backend.storage_idle() or backend.db.in_transaction):
            raise ValueError(_STALE)
        if discard:
            return []
        ids = payload["ids"]
        offered = tuple(islice(self.found, _PAGE))
        if (type(ids) is not list or len(ids) > _PAGE or (not ids and len(self.found)<=_PAGE)
                or any(type(i) is not int for i in ids) or len(set(ids)) != len(ids)
                or not set(ids).issubset(offered)):
            raise ValueError("请只选择当前已核对的照片。")
        return [(pid, *self.found[pid]) for pid in ids]

    def accept(self, lib, selected):
        # Register only sources with verified matching content. Skip inference, rescoring, grouping
        # and classification.
        db = lib.db
        with db:
            db.execute("BEGIN IMMEDIATE")
            lib.refresh_trash()
            if self.identity != _identity(self.home) or db.execute("SELECT max(id) FROM jobs").fetchone()[0] != self.job:
                raise ValueError(_STALE)
            records = recent.history(db)
            for pid, digest, item in selected:
                if lib.trashed.get(digest) != trash.PURGED or not db.execute(
                        "SELECT 1 FROM photos WHERE id=? AND hash=?", (pid, digest)).fetchone():
                    raise ValueError(_STALE)
                old = records.get(pid)
                if old and old.since:
                    db.execute("INSERT INTO edits(pid,changes,stamp) VALUES(?,?,?)",
                               (pid,dumps(dict(reimportRevoked=old.edit)),stamp()))
                lib.bind_location(pid, item["sid"], item["path"], item["size"], item["mtime"])
                db.execute("INSERT OR IGNORE INTO job_photos VALUES (?,?)", (self.job, pid))
            values = trash.reimport(self.home, lib.trashed, [digest for _,digest,_ in selected])
        lib.refresh_trash(values)
        self.accepted += len(selected)


def decide(backend, payload, discard):
    with backend.lock:
        batch = backend.reimport
        if not batch:
            raise ValueError(_STALE)
        selected = batch.verify(backend, payload, discard)
        if discard:
            batch.found.clear()
            batch.token = None
            return dict(ok=True, count=0)
    # Read originals without the database write lock. A file may change while the dialog is open.
    try:
        with Reader(backend.exit_watch.is_set) as reader:
            for _, digest, item in selected:
                if reader.ask("hash", (item["path"],item["size"],item["mtime"])) != digest:
                    raise ValueError(_STALE)
    except (OSError, ValueError, TimeoutError) as exc:
        raise ValueError("原图已变动或无法读取，未重新加入。请重新选择原图导入。") from exc
    with backend._review_gate, backend.lock:
        batch.verify(backend, payload, False)
        if selected:
            batch.accept(backend.lib, selected)
        for pid in list(islice(batch.found, _PAGE)):
            del batch.found[pid]
        batch.token = None
        if batch.found:
            batch.identity = _identity(backend.home)
            batch.renew()
        return dict(ok=True, count=len(selected))
````

</details>

<details>
<summary><code>m1/trash.py</code></summary>

````python
"""Store only digests and removal times or permanent flags. Reads create no files and restores leave
photos intact."""
from datetime import datetime
import json
import os
from pathlib import Path
import re
import stat
import tempfile

from .reader import verify_chain


FILE = 'trash.json'
PURGED = 'purged'
_LIMIT = 16 * 1024**2
_DIGEST = re.compile('[0-9a-f]{64}')
_DAMAGED = '回收站记录异常，请检查本机备份。未覆盖原记录。'


def _unique(pairs):
    result = dict(pairs)
    if len(result) != len(pairs):
        raise ValueError(_DAMAGED)
    return result


def validate(obj):
    """Share validation across map, library and restore. Accept legacy timestamps and newer permanent
    flags."""
    if (type(obj) is not dict or obj.keys() != {'version', 'items'}
            or type(obj['version']) is not int or obj['version'] not in (1, 2)
            or not isinstance(obj['items'], dict)):
        raise ValueError(_DAMAGED)
    for digest, when in obj['items'].items():
        if not _DIGEST.fullmatch(digest) or not isinstance(when, str):
            raise ValueError(_DAMAGED)
        if obj['version'] == 2 and when == PURGED:
            continue
        if len(when) != 19 or datetime.fromisoformat(when).isoformat() != when:
            raise ValueError(_DAMAGED)
    return obj


def read(home):
    """Hide all listed items from normal views. Only timestamped entries can appear in the trash and be
    restored.

    所有键均对正常图库隐藏，只有时间记录可以在回收站中显示和恢复。"""
    path = Path(home).absolute() / FILE
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        return {}
    if (not stat.S_ISREG(info.st_mode) or info.st_nlink != 1
            or not 0 < info.st_size <= _LIMIT):
        raise ValueError(_DAMAGED)
    try:
        with path.open('rb') as f:
            raw = f.read(_LIMIT + 1)
        if len(raw) > _LIMIT:
            raise ValueError(_DAMAGED)
        obj = json.loads(raw, object_pairs_hook=_unique)
        return validate(obj)['items']
    except (RecursionError, ValueError) as exc:
        raise ValueError(_DAMAGED) from exc


def update(home, previous, digests, *, restore, purge=False):
    """Callers check the revision under the library write lock. Replace only the local manifest,
    accepting no photo paths."""
    folder = Path(home).absolute()
    verify_chain(folder)
    values = previous.copy()
    when = datetime.now().isoformat(timespec='seconds')
    for digest in digests:
        if not isinstance(digest, str) or not _DIGEST.fullmatch(digest):
            raise ValueError('所选照片缺少有效的内容摘要。')
        if values.get(digest) == PURGED or (digest in values) != (restore or purge) or restore and purge:
            raise ValueError('照片状态已变化，请刷新后重新选择。')
        if purge:
            values[digest] = PURGED
        elif restore:
            del values[digest]
        else:
            values[digest] = when
    return _write(folder, previous, values)


def reimport(home, previous, digests):
    """Only confirmed reimports may call this under the write lock. Ordinary restores cannot undo
    permanent removal.

    仅由重导确认在写锁内调用；普通恢复入口仍不可处理彻底删除记录。"""
    folder = Path(home).absolute()
    verify_chain(folder)
    values = previous.copy()
    for digest in digests:
        if values.get(digest) != PURGED:
            raise ValueError('照片状态已变化，请刷新后重新选择。')
        del values[digest]
    return _write(folder, previous, values)


def _write(folder, previous, values):
    version = 2 if PURGED in values.values() else 1
    raw = json.dumps(dict(version=version, items=values), separators=(',', ':')).encode('ascii')
    if len(raw) > _LIMIT:
        raise ValueError('回收站记录超出本机大小限制，本次没有更改。')
    fd, name = tempfile.mkstemp(dir=folder, prefix='.trash-')
    try:
        with os.fdopen(fd, 'wb') as stream:
            stream.write(raw)
            stream.flush()
            os.fsync(stream.fileno())
        if read(folder) != previous:
            raise ValueError('回收站内容已变化，请刷新后重新选择。')
        os.replace(name, folder / FILE)
    finally:
        Path(name).unlink(missing_ok=True)
    return values
````

</details>

<details>
<summary><code>m1/recent.py</code></summary>

````python
"""Track manual exclusions from edit history and verified prior picks. Preserve the schema and
automatic decisions.
"""
from datetime import datetime
from hashlib import sha256
import json
from pathlib import Path
import re
import sqlite3
import stat
import time
from typing import NamedTuple

from .album_review import display_state, pin_include
from .reader import verify_chain


class Removal(NamedTuple):
    kind: str
    at: str
    favorite: int | None
    edit: int
    since: int = 0  # UTC milliseconds. Zero allows review and restore only, with no automatic copy cleanup.


_KINDS = ("单人照", "风景照")


REFERENCE = "recent-history.json"


def binding(digest, pid, eid, raw, at):
    # Match both the content and the original edit. Ignore filenames, photo IDs and current labels.
    # 只匹配同一内容及同一笔原始编辑，不按文件名、图号或当前标签推断。
    return sha256(json.dumps([digest, pid, eid, raw, at]).encode("ascii")).hexdigest()


def reference(home):
    """Read legacy records once. Complete edit histories remain usable if records are missing or invalid."""
    path = Path(home).absolute() / REFERENCE
    limit = 8 * 1024**2
    try:
        info = verify_chain(path)
        if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1 or not 0 < info.st_size <= limit:
            return {}
        with path.open("rb") as f:
            data = json.loads(f.read(limit + 1))
        if isinstance(data, dict) and data.get("version") == 1 and isinstance(data.get("items"), dict):
            items = data["items"]
            if all(re.fullmatch("[0-9a-f]{64}", k) and v in _KINDS for k, v in items.items()):
                return items
    except (OSError, ValueError, RecursionError):
        pass
    return {}


def origin(kind, selected, favorite):
    """Snapshot actual visibility before the batch. Null matters because an unselected photo may
    never have been excluded.
    """
    if selected and kind in _KINDS:
        return {"kind": kind, "favorite": favorite}
    return None


def _now_ms():
    return (time.time_ns() + 999_999) // 1_000_000


def _database_digest(db):
    # Restores and migrations create a new file. Old edits remain visible but cannot authorize cleanup
    # in a new library.
    try:
        path = next(row[2] for row in db.execute("PRAGMA database_list") if row[1] == "main")
        if not path:
            return ""
        info = verify_chain(Path(path))
        if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1 or not info.st_ino:
            return ""
        return sha256(f"{info.st_dev}:{info.st_ino}".encode("ascii")).hexdigest()
    except (OSError, ValueError, TypeError, StopIteration, sqlite3.Error):
        return ""


def _release_binding(database, pid, digest, kind, when, since):
    # Bind to one explicit exclusion to prevent reuse after history transfers or edits to content or
    # time.
    values = ["vaultRelease/1", database, pid, digest, kind, when, since]
    return sha256(json.dumps(values).encode("ascii")).hexdigest()


def mark_release(db, event, pid, digest, when):
    """Record the start time only for previously selected photos in the transaction that excludes them."""
    old = event.get("recentFrom")
    if (event.get("manual_pick") != 0 or not old or old["kind"] not in _KINDS
            or not isinstance(digest, str) or not re.fullmatch("[0-9a-f]{64}", digest)):
        return
    database = _database_digest(db)
    if not database:
        return
    since = _now_ms()
    try:
        delta = since - datetime.fromisoformat(when).timestamp() * 1000
    except (OSError, OverflowError, ValueError):
        return
    if not 0 <= delta <= 120_000:
        return  # Keep the copy if the system clock changes unexpectedly during the write.
    event["vaultRelease"] = dict(since=since, binding=_release_binding(database, pid, digest, old["kind"], when, since))


def _since(database, event, pid, digest, kind, when):
    proof = event.get("vaultRelease")
    if not database or not isinstance(proof, dict) or not event.get("recentFrom") or type(event.get("manual_pick")) is not int:
        return 0
    since = proof.get("since")
    if type(since) is not int or not 0 < since < 253402300800000:
        return 0
    return since if proof.get("binding") == _release_binding(database, pid, digest, kind, when, since) else 0


def _old_album(state):
    # The legacy album only excluded selected photos. Prefer frozen visibility records over manual
    # labels.
    if not isinstance(state, dict):
        return None
    frozen = state.get("frozen")
    if isinstance(frozen, list) and len(frozen) == 2:
        return origin(*frozen, state.get("favorite"))
    return origin(state.get("label"), True, state.get("favorite"))


def _record(old, when, eid):
    if not isinstance(old, dict) or old.get("kind") not in _KINDS or not isinstance(when, str):
        return None
    try:
        stamp = datetime.fromisoformat(when)
    except ValueError:
        return None
    if len(when) < 19:
        return None
    favorite = old.get("favorite")
    return Removal(old["kind"], stamp.isoformat(" ", timespec="seconds"),
                   favorite if favorite in (0, 1) else None, eid)


def history(db, hidden=(), prior_picks=None, *, pid_filter=None):
    """Read only. When the prior state is missing, require verified selection independent of
    today's label or score.
    """
    removed, previous, admitted = {}, {}, {}
    database = None
    revoked = set()
    # Photos can be selected, excluded and restored repeatedly. Replay edits only for currently
    # excluded photos.
    sql = """SELECT e.pid,e.id,e.changes,e.stamp,p.hash
             FROM edits e JOIN library p ON e.pid=p.id
             WHERE p.manual_pick=0 AND p.selected=0"""
    params = ()
    if pid_filter is not None:
        if type(pid_filter) is not int or not 0 < pid_filter < 2**63:
            raise ValueError("请核对照片编号。")
        sql += " AND e.pid=?"
        params = (pid_filter,)
    for pid, eid, raw, at, digest in db.execute(sql + " ORDER BY e.id", params):
        if digest in hidden:
            continue
        try:
            event = json.loads(raw)
        except (TypeError, ValueError, RecursionError):
            event = None
        if not isinstance(event, dict):
            removed.pop(pid, None)
            admitted.pop(pid, None)
            continue
        if "manual" not in event and "manual_pick" not in event:
            # Reimporting a permanently removed original must never restart its former cleanup timer.
            # 重新导入曾彻底删除的原图时，不能重新启动之前的清理计时。
            if type(event.get("reimportRevoked")) is int:
                revoked.add((pid,event["reimportRevoked"]))
            # On restore, keep any changes to favorite status made after exclusion.
            if "favorite" in event and pid in removed:
                removed[pid] = removed[pid]._replace(favorite=None)
            continue
        prior = removed.pop(pid, None)
        known = admitted.pop(pid, None)
        # Undoing reselection may restore the exclusion record but cannot revive expired cleanup
        # permission.
        # Repeating exclusion and then undoing it leaves the photo excluded. Keep the original timer.
        previous[pid, eid] = prior._replace(since=0) if prior and event.get("manual_pick") != 0 else prior
        if "choiceUndo" in event:
            target = event["choiceUndo"]
            old = previous.get((pid, target)) if type(target) is int else None
            if old:
                removed[pid] = old
            continue
        if event.get("manual_pick") == 0:
            if "recentFrom" in event:
                old = event["recentFrom"]
            elif "albumReject" in event:
                old = _old_album(event["albumReject"])
            else:
                old = known
            if not old and prior_picks and "recentFrom" not in event and not prior:
                kind = prior_picks.get(binding(digest, pid, eid, raw, at))
                old = origin(kind, True, None)
            row = _record(old, at, eid)
            if row and "vaultRelease" in event:
                if database is None:
                    database = _database_digest(db)
                row = row._replace(since=_since(database, event, pid, digest, row.kind, at))
            # Repeated exclusions preserve the first actual removal time and original category.
            if row or prior:
                removed[pid] = row or prior
        elif isinstance(event.get("placeAfter"), dict):
            after = event["placeAfter"]
            if after.get("selected") == 1 and after.get("kind") == event.get("manual"):
                admitted[pid] = origin(after.get("kind"), 1, None)
    for pid, eid in revoked:
        if pid in removed and removed[pid].edit == eid:
            removed[pid] = removed[pid]._replace(since=0)
    return removed


def restore(db, ids, records):
    """Under the caller's write transaction, restore only the chosen categories and leave other
    photos unchanged.
    """
    tables = {r[0] for r in db.execute("SELECT name FROM sqlite_master WHERE type='table'")}

    def snapshot():
        return {pid: (digest, kind, picked, fav) for pid, digest, kind, picked, fav in
                db.execute("SELECT id,hash,kind,selected,favorite FROM library")}

    before = snapshot()
    for pid in ids:
        digest, kind, selected, favorite = before[pid]
        removal = records[pid]
        if selected or removal.kind not in _KINDS:
            raise ValueError("照片已变化，请刷新后重新选择。")
        state = display_state(db, digest, tables)
        state.update(kind=kind, selected=selected)
        pin_include(db, digest, state, removal.kind)
        if removal.favorite is not None:
            favorite = removal.favorite
        now = datetime.now().isoformat(timespec="microseconds")
        event = dict(manual=removal.kind, manual_pick=1, review=True, favorite=favorite,
                     recentRestore=removal.edit)
        db.execute("""UPDATE photos SET manual=?,manual_pick=1,favorite=?,last_edit=?
                      WHERE id=? AND hash=?""", (removal.kind, favorite, now, pid, digest))
        db.execute("INSERT INTO edits(pid,changes,stamp) VALUES(?,?,?)",
                   (pid, json.dumps(event, ensure_ascii=False, separators=(",", ":")), now))
        before[pid] = digest, removal.kind, 1, favorite
    if snapshot() != before:
        raise ValueError("照片分组或分类发生变化，已回退整批恢复。请刷新后重试。")
````

</details>
