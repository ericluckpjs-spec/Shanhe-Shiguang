# Automated tests · 自动化测试

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>tests/__init__.py</code></summary>

````python
"""Use synthetic fixtures without reading personal files."""
````

</details>

<details>
<summary><code>tests/test_m9_backup.py</code></summary>

````python
"""Test migration using temporary databases and solid-color images generated in memory."""
from contextlib import closing, nullcontext
from hashlib import sha256
from io import BytesIO
import json
import os
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest import TestCase
from unittest.mock import Mock, patch

from PIL import Image

from m1.library import Library
from m7 import backup, install_copy, service, switch
from m9 import profile
from m9.library import FriendLibrary, verify_database


def pictures(count=5, **options):
    images = {}
    for n in range(count):
        f = BytesIO()
        Image.new("RGB", (32, 32), (90, 23 * n, 176)).save(f, "JPEG", **options)
        data = f.getvalue()
        images[sha256(data).hexdigest()] = data
    return images


class FriendsBackup(TestCase):
    def setUp(self):
        self.root = Path(self.enterContext(TemporaryDirectory(dir=Path(__file__).parent))).resolve()
        self.home = self.root / "亲友版"
        self.base = self.home / ".private"
        self.repo = self.root / "测试备份"
        self.copy = self.root / "副本"
        self.personal = self.root / "对照版" / ".private"
        # Simulate both control sources in temporary directories without local configuration.
        self.enterContext(patch.multiple('m1.library', PHONE=str(self.root/'Camera'),
                                        CLOUD=str(self.root/'Cloud')))
        with closing(Library(self.personal / "m1").db):
            pass
        self.base.mkdir(parents=True)
        self.digest = sha256(b"portrait").hexdigest()
        with closing(FriendLibrary(self.base / "m1").db) as db, db:
            db.execute("""INSERT INTO photos(id,hash,bytes,meta,version,ai,analysis,label,
                          score,picked,reason,added) VALUES(1,?,8,'{}','1','{}','{}','单人照',85,1,'','')""",
                       (self.digest,))
            db.execute("INSERT INTO m9_people(digest,auto_group) VALUES(?, 1)", (self.digest,))
            db.execute("UPDATE photos SET manual='单人照',manual_pick=1 WHERE id=1")
            db.execute("INSERT INTO settings VALUES('watch_123','1')")
        self.photos = pictures()
        self.cfg = dict(profile.empty(), ready=True, single=True, group=True, refs=list(self.photos))
        profile.save(self.base, None, self.cfg, self.photos)

    def make(self, full=True):
        return backup.create(self.base, self.repo, full=full)

    def test_full_restores_only_referenced_photos_and_preserves_m9_tables(self):
        stale = self.base / "m9/refs" / ("1" * 64 + ".jpg")
        stale.write_bytes(b"unused")
        (self.base / "m9/private.json").write_bytes(b"never back up")
        meta = self.make()
        self.assertEqual((meta["full"], meta["references"]), (True, 5))
        point, = backup.list_snapshots(self.repo, private=self.base)
        self.assertEqual(backup.verify(self.repo, point["id"]), point)
        self.assertEqual(backup.restore(self.repo, point["id"], self.copy, private=self.base), point)
        self.assertEqual(profile.load(self.copy), self.cfg)
        self.assertEqual(profile.pictures(self.copy, self.cfg), list(self.photos.values()))
        self.assertFalse((self.copy / "m9/private.json").exists())
        self.assertFalse((self.copy / "m9/refs" / stale.name).exists())
        self.assertEqual(meta["selected"], 1)
        verify_database(self.copy / backup._M1)
        with closing(backup._read_db(self.copy / backup._M1, snapshot=True)) as db:
            self.assertEqual(db.execute("SELECT digest,auto_group FROM m9_people").fetchall(), [(self.digest, 1)])

    def test_first_increment_and_later_increments_omit_references(self):
        first = self.make(False)
        self.assertFalse(first["full"])
        self.assertFalse(set(self.photos) & {p.name for p in self.repo.rglob("*")})
        complete = self.make()
        second = self.make(False)
        for point in [first, second]:
            self.assertEqual((point["full"], point["references"]), (False, 0))
            dest = self.root / point["id"]
            backup.restore(self.repo, point["id"], dest, private=self.base)
            self.assertEqual(profile.load(dest), profile.empty())
            self.assertFalse((dest / "m9/refs").exists())
            _, _, entries = backup._lookup(self.repo, point["id"])
            self.assertFalse(set(self.photos) & {d for _, d, _ in entries})
        self.assertEqual(backup.verify(self.repo, complete["id"])["references"], 5)
        self.assertEqual(profile.load(self.base), self.cfg)

    def test_disabling_portraits_without_references_keeps_landscape_settings(self):
        cfg = dict(profile.empty(), ready=True)
        profile.save(self.base, self.cfg, cfg)
        point = self.make()
        backup.restore(self.repo, point["id"], self.copy)
        self.assertEqual(profile.load(self.copy), cfg)
        self.assertEqual(point["references"], 0)

    def test_daily_backup_is_private_and_migration_carries_references(self):
        self.repo.mkdir()
        self.copy.mkdir()
        storage = self.enterContext(closing(service.Storage(self.base)))
        self.assertTrue(storage.call(dict(op="choose"), chosen=self.repo)["ok"])
        self.assertTrue(storage.call(dict(op="configure", key="auto", value=True, confirm=True))["ok"])
        storage.tick()
        storage.thread.join(15)
        self.assertEqual(storage.job["state"], "done", storage.job)
        point, = backup.list_snapshots(self.repo)
        self.assertEqual(point["references"], 0)
        self.assertIn("未包含本人参考照片", storage.job["message"])
        self.assertTrue(storage.call(dict(op="start", mode="migration", confirm=True), chosen=self.copy)["ok"])
        storage.thread.join(15)
        self.assertEqual(storage.job["state"], "done", storage.job)
        self.assertIn("5 张私人参考照片", storage.job["message"])
        migration, = backup.list_snapshots(self.copy)
        self.assertEqual(backup.verify(self.copy, migration["id"])["references"], 5)

    def test_corrupt_or_missing_reference_never_publishes_full_snapshot(self):
        pic = self.base / "m9/refs" / (self.cfg["refs"][0] + ".jpg")
        original = pic.read_bytes()
        pic.write_bytes(original + b"modified")
        with self.assertRaisesRegex(ValueError, "本人参考"):
            self.make()
        pic.rename(pic.with_suffix(".bak"))
        with self.assertRaisesRegex(ValueError, "参考照片缺失"):
            self.make()
        self.assertEqual(backup.list_snapshots(self.repo), [])
        self.assertEqual(self.make(False)["references"], 0)

    def test_reference_with_metadata_or_untrusted_filename_is_rejected(self):
        raw = pictures(exif=b"Exif\x00\x00private")
        cfg = dict(self.cfg, refs=list(raw))
        profile.save(self.base, self.cfg, cfg, raw)
        with self.assertRaisesRegex(ValueError, "本人参考"):
            self.make()
        for key in ["m9/refs/x.jpg", "m9/profile.json:stream", "m9/refs/" + "a" * 64 + ".exe",
                    "m9/refs/../profile.json", "m9/refs/" + "A" * 64 + ".jpg"]:
            with self.assertRaises(ValueError):
                backup._size_limit(key)

    def test_manifest_rewritten_with_other_reference_set_cannot_restore(self):
        sid = self.make()["id"]
        group, _, _ = backup._lookup(self.repo, sid)
        old = next((group / "points").glob("*.json"))
        doc = json.loads(old.read_bytes())
        replacement = dict(self.cfg, refs=["0" * 64] + self.cfg["refs"][1:])
        raw = json.dumps(replacement).encode()
        digest = sha256(raw).hexdigest()
        path = backup._object(group, digest)
        path.parent.mkdir(exist_ok=True)
        path.write_bytes(raw)
        row = next(r for r in doc["entries"] if r[0] == backup._PROFILE)
        doc["bytes"] += len(raw) - row[2]
        row[1:] = [digest, len(raw)]
        manifest = json.dumps(doc).encode()
        old.rename(old.with_suffix(".old"))
        (old.parent / (sid + "-" + sha256(manifest).hexdigest() + ".json")).write_bytes(manifest)
        with self.assertRaises(ValueError):
            backup.restore(self.repo, sid, self.copy)
        self.assertFalse(self.copy.exists())

    def test_both_directions_of_cross_edition_restore_blocked_before_writing(self):
        personal_repo = self.root / "个人备份"
        personal_id = backup.create(self.personal, personal_repo)["id"]
        friend_id = self.make()["id"]
        for base, repo, sid in [(self.base, personal_repo, personal_id),
                                (self.personal, self.repo, friend_id)]:
            with self.assertRaisesRegex(ValueError, "不能混用"):
                switch.prepare(base, repo, sid)
            with self.assertRaisesRegex(ValueError, "不能混用"):
                backup.restore(repo, sid, self.copy, private=base)
            with self.assertRaisesRegex(ValueError, "不能混用"):
                backup.create(base, repo, full=True)
            with closing(service.Storage(base)) as storage:
                self.assertIn("不能混用", storage.call(dict(op="choose"), chosen=repo)["error"])
            self.assertFalse(self.copy.exists())
            self.assertFalse(list(base.parent.glob(".private-restore-*")))
        self.copy.mkdir()
        with self.assertRaisesRegex(ValueError, "不能混用"):
            install_copy.transfer(self.home, self.copy)

    def test_mixed_sources_in_friend_database_never_publish(self):
        with closing(FriendLibrary(self.base / "m1").db) as db, db:
            db.execute("INSERT INTO sources(name,root,locator,kind) VALUES('测试','x','x','phone')")
        with self.assertRaisesRegex(ValueError, "亲友版不兼容"):
            self.make()
        self.assertFalse(backup.list_snapshots(self.repo))

    def test_missing_profile_cannot_downgrade_m9_database(self):
        (self.base / "m9").rename(self.base / "m9-hidden")
        with self.assertRaisesRegex(ValueError, "不能混用"):
            self.make()
        self.assertFalse(backup.list_snapshots(self.repo))

    def test_activation_prompts_for_private_references_and_preserves_old_library(self):
        self.enterContext(patch.object(switch, "_locks", lambda _: nullcontext()))
        if os.name != "nt":
            self.enterContext(patch.object(switch, "_protect", lambda raw, read=False: raw))
        full = self.make()
        increment = self.make(False)
        for meta, hint in [(increment, "不含本人参考照片"), (full, "5 张私人参考照片")]:
            switch.prepare(self.base, self.repo, meta["id"])
            confirm = Mock(return_value=True)
            self.assertIn("已切换", switch.apply_pending(self.base, confirm))
            self.assertIn(hint, confirm.call_args.args[0])
            self.assertEqual(len(profile.load(self.base)["refs"]), meta["references"])
        self.assertEqual(len(list(self.home.glob(".private-previous-*"))), 2)
        self.assertEqual(profile.pictures(self.base, self.cfg), list(self.photos.values()))
````

</details>

<details>
<summary><code>tests/test_m9_flow.py</code></summary>

````python
"""Exercise a temporary empty library with generated images. Mock decisions do not measure recognition
accuracy."""
from contextlib import closing
from hashlib import sha256
from pathlib import Path
import os
from tempfile import TemporaryDirectory
from unittest import TestCase, skipUnless
from unittest.mock import patch
from PIL import Image

from friends import initialize
from m1.library import Library
from m1.reader import StopWork
from m3.backend import Backend as Atlas
from m7 import service, vault
from m9 import profile, selection
from m9.backend import FriendBackend
from m9.library import FriendLibrary
from tests.test_m9_backup import pictures

ROOT = Path(os.environ.get('SHANHE_TEST_RESOURCES', Path(__file__).resolve().parents[1])).resolve()
from m9.assets import ASSETS
import geo

if 'SHANHE_TEST_RESOURCES' in os.environ:
    geo._DATA = ROOT / 'geo'
    geo._index.cache_clear()

requires_models = skipUnless(
    all((ROOT / name).is_file() for name in ASSETS if name.startswith('.models/')),
    '导入测试需要单独配置的离线模型与词表')
requires_regions = skipUnless(
    all((geo._DATA / name).is_file() for name in ('100000_full.json', '100000_full_city.json')),
    '城市核对测试需要单独配置的行政区图层')
NATURE = dict(single=False,group=False,selfie=False)


class Flow(TestCase):
    def setUp(self):
        self.root=Path(self.enterContext(TemporaryDirectory(dir=Path(__file__).parent))).resolve()
        self.base=self.root/'Library'/'.private'
        self.base.parent.mkdir()
        initialize(self.base)
        self.api=self.enterContext(closing(FriendBackend(ROOT,self.base/'m1')))
        self.db=self.api.db
        self.source=self.root/'照片'
        self.source.mkdir()

    def ok(self,act,**p):
        result=self.api.call(act,p)
        self.assertTrue(result['ok'],(act,result))
        return result

    def seed(self,number=1):
        paths=[]
        for n in range(number):
            file=self.source/f'风景{n}.jpg'
            with Image.effect_noise((512,384),30).convert('RGB') as image:
                image.save(file)
            paths.append(str(file))
        return paths

    def imported(self,paths):
        self.ok('import',paths=paths)
        self.finish()

    def finish(self,expect='已完成'):
        self.api.thread.join(50)
        self.assertFalse(self.api.thread.is_alive())
        result=self.ok('status')
        self.assertEqual(result['job']['state'],expect,result['curation'])
        return result

    def setup_scenery(self):
        self.ok('friendPrefs',**NATURE)
        files=self.seed()
        self.imported(files)
        return files

    def test_starts_empty_and_never_creates_personal_sources(self):
        status=self.ok('status')
        self.assertEqual(status['sources'],[])
        self.assertFalse(status['friend']['ready'])
        self.assertTrue(service.load(self.base)['enabled'])
        for action,payload in [('import',dict(paths=self.seed())),('friendPrefs',dict(NATURE,single=True)),
                               ('scan',{}),('watch',{}),('curate',{}),('friendReselect',{'confirm':False})]:
            self.assertFalse(self.api.call(action,payload)['ok'])
        self.ok('friendPrefs',**NATURE)
        for folder in (self.base,self.base/'m9',self.base.parent,Path(self.root.anchor)):
            self.assertFalse(self.api.call('import',dict(paths=[str(folder)]))['ok'])
        self.assertFalse(self.ok('status')['sources'])

    @requires_models
    def test_profile_and_reopen_never_mutate_previous_selection(self):
        files=self.setup_scenery()
        previous=list(map(tuple,self.db.execute('SELECT * FROM library')))
        with patch('m9.portrait.prepare',return_value=pictures()):
            self.ok('friendRefs',paths=files)
        self.assertTrue(self.ok('status')['friend']['group'])
        self.ok('friendPrefs',single=True,group=False,selfie=False)
        self.assertEqual(len(profile.pictures(self.base,initialize(self.base))),5)
        self.imported(files)
        self.assertEqual(previous,list(map(tuple,self.db.execute('SELECT * FROM library'))))
        self.assertEqual(self.ok('status')['counts']['all'],1)

    @requires_models
    def test_group_review_undo_map_editor_and_recent(self):
        files=self.setup_scenery()
        before=Path(files[0]).read_bytes()
        self.ok('quickClassify',id=1,choice='group')
        status=self.ok('status')
        self.assertEqual((status['counts']['picks_group'], status['counts']['picks_portrait']),(1,0))
        self.assertEqual(self.ok('list',view='picks',category='group')['items'][0]['label'],'合照')
        self.assertEqual(self.ok('list',view='portrait')['total'],0)
        r=self.ok('review',action='list',payload={'view':'done','folder':'group'})
        self.assertEqual(r['doneCounts']['group'],1)
        self.assertEqual(r['items'][0]['decision'],'group')
        self.assertEqual(r['items'][0]['kind'],'合照')
        token=self.ok('quickClassify',ids=[1],choice='me')['token']
        self.assertEqual(self.ok('list',view='group')['total'],0)
        self.ok('quickUndo',token=token)
        self.assertEqual(self.ok('list',view='group')['total'],1)
        with closing(Atlas(self.base)) as atlas:
            snap=atlas.call('snapshot',{})
            self.assertTrue(snap['friend'])
            self.assertTrue(snap['photos'][0]['group'])
            param=dict(id=snap['photos'][0]['id'],revision=snap['revision'],field='choice')
            start=atlas.call('photoEditor',param)
            self.assertEqual(start['kind'],'合照')
            out=atlas.call('photoSave',dict(param,token=start['token'],value='me'))
            self.assertTrue(out['ok'],out)
            self.assertFalse(out['photos'][0]['group'])
        self.ok('quickClassify',id=1,choice='group')
        self.ok('quickClassify',id=1,choice='exclude')
        recent=self.ok('list',view='recent')
        self.assertEqual(recent['items'][0]['recentKind'],'合照')
        self.ok('recentRestore',ids=[1],revision=recent['revision'])
        self.assertEqual(self.ok('status')['counts']['picks_group'],1)
        self.ok('friendReselect',confirm=True)
        self.finish()
        self.assertEqual(self.ok('status')['counts']['picks_group'],1)
        self.assertEqual(Path(files[0]).read_bytes(),before)

    @requires_models
    def test_paused_selection_can_resume_after_restart(self):
        self.ok('friendPrefs',**NATURE)
        paths=self.seed()
        with patch('m9.selection.run',side_effect=RuntimeError('模拟中断')):
            self.ok('import',paths=paths)
            self.finish('已暂停')
        self.assertEqual(self.ok('status')['curation']['pending'],1)
        self.api.close()
        self.api=self.enterContext(closing(FriendBackend(ROOT,self.base/'m1')))
        self.ok('resume')
        state=self.finish()
        self.assertEqual(state['curation']['pending'],0)
        self.assertEqual(state['counts']['all'],1)

    @requires_models
    def test_cancel_then_reimport_not_skipped(self):
        self.ok('friendPrefs',**NATURE)
        paths=self.seed()
        with patch('m9.selection.run',side_effect=StopWork):
            self.ok('import',paths=paths)
            self.finish('已暂停')
        self.ok('cancel')
        self.imported(paths)
        self.assertEqual(self.ok('status')['curation']['pending'],0)

    @requires_models
    def test_multiple_sources_graded_once_before_final_result(self):
        self.ok('friendPrefs',**NATURE)
        paths=self.seed(2)
        (self.root/'相册').mkdir()
        other=self.root/'相册'/'第二张.jpg'
        other.write_bytes(Path(paths[1]).read_bytes())
        with patch('m9.selection.run',wraps=selection.run) as run:
            self.imported([paths[0],str(other)])
            self.assertEqual(run.call_count,1)
        self.assertEqual(self.ok('status')['counts']['all'],2)
        self.assertEqual(self.db.execute('SELECT count(*) FROM m9_results').fetchone()[0],2)

    @requires_models
    def test_missing_unmanaged_picture_keeps_decision_on_reselect(self):
        files=self.setup_scenery()
        original=Path(files[0])
        digest=sha256(original.read_bytes()).hexdigest()
        with self.db:
            self.db.execute('UPDATE m9_results SET winner=0')
        before=tuple(self.db.execute('SELECT * FROM curation').fetchone())
        original.rename(original.with_suffix('.offline'))
        preview=self.base/'m1'/'preview'/(digest+'.jpg')
        preview.rename(preview.with_suffix('.offline'))
        self.ok('friendReselect',confirm=True)
        status=self.finish()
        self.assertIn('1 张原片和预览不可用',status['curation']['notice'])
        self.assertEqual(tuple(self.db.execute('SELECT * FROM curation').fetchone()),before)

    @requires_models
    def test_managed_copy_offline_and_personal_directory_fails_closed(self):
        paths=self.setup_scenery()
        self.ok('quickClassify',id=1,choice='group')
        original=Path(paths[0])
        key=sha256(original.read_bytes()).hexdigest()
        vault.run(self.base,'sync')
        self.assertEqual(vault.original(self.base,key).read_bytes(),original.read_bytes())
        original.rename(original.with_suffix('.offline'))
        with closing(Atlas(self.base)) as atlas:
            snapshot=atlas.call('snapshot',{})
            self.assertTrue(snapshot['photos'][0]['group'])
        personal=self.root/'另一版'/'.private'
        # Simulate both control sources in temporary directories without local configuration.
        self.enterContext(patch.multiple('m1.library', PHONE=str(self.root/'Camera'),
                                        CLOUD=str(self.root/'Cloud')))
        with closing(Library(personal/'m1').db):
            pass
        with self.assertRaises(ValueError):
            initialize(personal)
        with self.assertRaises(ValueError):
            FriendLibrary(personal/'m1')
        self.assertFalse((personal/'m9').exists())

    @requires_models
    def test_mixed_auto_picks_history_and_explicit_rescreen(self):
        # Inject the portrait verdict to test storage only. Synthetic images cannot measure
        # recognition accuracy.
        from m1.ranking import analyze
        def portrait(buf):
            from io import BytesIO
            ai=dict(people=2,subjects=2,faces=2,bodies=2,scene='多人照',label='多人照')
            with Image.open(BytesIO(buf)) as image:
                a=analyze(image,ai)
            return ai,dict(a,score=85,label='多人照')
        files=self.seed(3)
        with patch('m9.portrait.prepare',return_value=pictures()):
            self.ok('friendRefs',paths=files)
        with patch.object(self.api,'_infer',side_effect=portrait), patch('m9.selection.Matcher') as model:
            compare=model.return_value.__enter__.return_value.classify
            compare.side_effect=['合照','单人照','待确认']
            self.imported(files)
            self.assertEqual(compare.call_count,3)
            counts=self.ok('status')['counts']
            self.assertEqual((counts['picks_group'],counts['picks_portrait'],counts['review']),(1,1,1))
            self.ok('quickClassify',id=3,choice='group')
            self.ok('friendPrefs',**NATURE)
            self.imported(files)
            self.assertEqual(self.ok('status')['counts']['picks_group'],2)
            self.ok('friendReselect',confirm=True)
            state=self.finish()
            self.assertEqual(state['counts']['picks_group'],1)
            self.assertEqual(state['counts']['picks_portrait'],0)
            self.assertEqual(self.ok('list',view='group')['items'][0]['id'],3)
            self.assertEqual(compare.call_count,3)

    def test_low_space_does_not_touch_sources(self):
        import shutil
        self.ok('friendPrefs',**NATURE)
        with patch('m9.backend.shutil.disk_usage',return_value=shutil.disk_usage(self.root)._replace(free=1234)):
            result=self.api.call('import',dict(paths=self.seed()))
            self.assertFalse(result['ok'])
            self.assertIn('空间不足',result['error'])
            self.assertTrue(self.ok('status')['friend']['spaceWarning'])
            self.assertFalse(self.ok('status')['sources'])

    @requires_models
    def test_restore_enables_copy_and_keeps_daily_backup_disabled(self):
        from m7 import backup
        self.setup_scenery()
        repo=self.root/'backup'
        record=backup.create(self.base,repo,full=True)
        destination=self.root/'isolated'
        destination.mkdir()
        copied=destination/'.private'
        backup.restore(repo,record['id'],copied,private=self.base)
        initialize(copied)
        self.assertTrue(service.load(copied)['enabled'])
        self.assertFalse(service.load(copied)['auto'])
        self.assertEqual(profile.load(copied),profile.load(self.base))
        with self.assertRaises(ValueError):
            Library(copied/'m1')

    @requires_models
    @requires_regions
    def test_batch_place_review_is_shared_by_portrait_and_landscape(self):
        self.ok('friendPrefs',**NATURE)
        self.imported(self.seed(2))
        self.ok('quickClassify',id=1,choice='group')
        self.ok('quickClassify',id=2,choice='nature')
        pending=self.ok('review',action='list',payload=dict(view='place'))
        self.assertEqual(pending['total'],2)
        place=dict(province='浙江省',city='杭州市',area='',spot='')
        self.ok('review',action='edit',payload=dict(ids=[1,2],place=place))
        with closing(Atlas(self.base)) as atlas:
            snap=atlas.call('snapshot',{})
            self.assertEqual(len(snap['photos']),2)
            self.assertTrue(all(p['city']=='杭州市' and p['lightsPlace'] for p in snap['photos']))
            self.assertTrue(all(p['lon'] is None and p['lat'] is None for p in snap['photos']))
            self.assertEqual(sum(p['group'] for p in snap['photos']),1)
````

</details>

<details>
<summary><code>tests/test_m9_library_bridge.py</code></summary>

````python
"""Mock native dialogs without opening files. Only the desktop picker may supply portrait references."""
import threading
from types import SimpleNamespace
import unittest
from unittest.mock import Mock, patch

from desktop import IMAGE_TYPES, library_bridge


class FriendReferenceDialog(unittest.TestCase):
    def setUp(self):
        self.library = SimpleNamespace(backend=SimpleNamespace(friend=True), call=Mock(return_value={'ok': True}))
        self.select = Mock(return_value=['a.jpg', 'b.png'])
        self.window = SimpleNamespace(native=SimpleNamespace(InvokeRequired=False), create_file_dialog=self.select)
        self.ready = threading.Event()
        self.ready.set()
        self.call, _ = library_bridge(self.window, self.library, False, self.ready)
        fake = SimpleNamespace(FileDialog=SimpleNamespace(OPEN=1))
        self.enterContext(patch.dict('sys.modules', webview=fake))

    def test_reference_paths_come_only_from_native_selector(self):
        self.assertTrue(self.call('friendRefs', {})['ok'])
        self.select.assert_called_once_with(1, allow_multiple=True, file_types=IMAGE_TYPES)
        self.library.call.assert_called_once_with('friendRefs', {'paths': ['a.jpg', 'b.png']})

    def test_cancel_personal_mode_and_js_payload_cannot_submit(self):
        self.select.return_value = None
        self.assertEqual(self.call('friendRefs', {}), {'ok': True, 'cancelled': True})
        for payload in ({'paths': ['a.jpg']}, {'kind': 'files'}, {'path': 'b.png'}):
            self.assertFalse(self.call('friendRefs', payload)['ok'])
        self.library.backend.friend = False
        self.assertFalse(self.call('friendRefs', {})['ok'])
        self.assertEqual(self.select.call_count, 1)
        self.library.call.assert_not_called()
````

</details>

<details>
<summary><code>tests/test_m9_portrait.py</code></summary>

````python
"""Test portrait selection with temporary synthetic images and mock features. Do not infer recognition
accuracy."""
from hashlib import sha256
from io import BytesIO
from pathlib import Path
import os
from tempfile import TemporaryDirectory
from types import SimpleNamespace
from unittest import TestCase, skipUnless
from unittest.mock import patch

import numpy as np
from PIL import Image

from m9 import portrait

ROOT = Path(os.environ.get('SHANHE_TEST_RESOURCES', Path(__file__).resolve().parents[1])).resolve()
PREFS = dict(single=True, group=True, selfie=False)
QUALITY = dict(score=78, metrics=dict(sharpness=62, clipped=.10))
SOLO = dict(people=1, subjects=1, scene='单人照', label='单人照')
GROUP = dict(people=2, subjects=2, scene='多人照', label='多人照')
SCORES = {name: .19 for name in ('nature', 'heritage', 'sight', 'water', 'equipment', 'site',
         'office', 'avoid', 'record', 'daily', 'ordinary', 'solo', 'travel', 'human', 'selfie')}
SCORES.update(group=.26, figure=.25, view=.28, posed=.26)
FACE = (.009, .45, .41, .25, .49, .36)
BODY = (.12, .45, .35, .23, .55, .83)
FACE2 = (.009, .65, .61, .25, .69, .36)
BODY2 = (.12, .65, .55, .23, .75, .83)
ENGINE = SimpleNamespace(engine=SimpleNamespace(face=object(), body=object()))


def vector(index):
    return np.eye(1, 128, index, dtype=np.float32)[0]


def picture(i):
    data = np.random.default_rng(i).integers(0, 256, (150, 205, 3), dtype=np.uint8)
    out = BytesIO()
    exif = Image.Exif()
    exif[274] = 6
    exif[272] = 'Synthetic lens'
    with Image.fromarray(data) as image:
        image.save(out, 'JPEG', quality=88, exif=exif)
    return out.getvalue()


class References(TestCase):
    def test_independent_copies_normalized_and_stripped(self):
        with TemporaryDirectory() as folder:
            files = [Path(folder)/f'sample{i}.jpg' for i in range(5)]
            originals = [picture(i) for i in range(5)]
            for path, buf in zip(files, originals):
                path.write_bytes(buf)
            with (patch.object(portrait, '_load'), patch.object(portrait, 'people', return_value=[BODY]),
                  patch.object(portrait, '_vector', side_effect=lambda *_: vector(3))):
                copies = portrait.prepare(ROOT, list(map(str, files)))
            self.assertEqual([path.read_bytes() for path in files], originals)
        self.assertEqual(len(copies), 5)
        for digest, data in copies.items():
            self.assertEqual(digest, sha256(data).hexdigest())
            with Image.open(BytesIO(data)) as img:
                self.assertEqual(img.size, (150, 205))
                self.assertFalse(img.getexif())
                self.assertFalse(set(img.info) & {'exif','xmp','comment','icc_profile'})
        with (patch.object(portrait, '_load'), patch.object(portrait, 'people', return_value=[BODY]),
              patch.object(portrait, '_vector', side_effect=lambda *_: vector(3))):
            with portrait.Matcher(ROOT, list(copies.values()), evidence=ENGINE) as matcher:
                reference = matcher._vectors
                self.assertTrue(reference.any())
        self.assertFalse(reference.any())

    def test_validation_before_read(self):
        paths = [str(ROOT/f'{i}.jpg') for i in range(11)]
        for invalid in ([], paths[:4], paths, paths[:4]+paths[:1], paths[:4]+['relative.jpg'],
                        paths[:4]+[str(ROOT/'..'/'example.jpg')]):
            with self.subTest(count=len(invalid)), patch.object(portrait, 'Reader') as reader:
                with self.assertRaises(ValueError):
                    portrait.prepare(ROOT, invalid)
                reader.assert_not_called()

    def test_link_and_cloud_placeholder_rejected_without_exposing_paths(self):
        paths = [str(ROOT/'hidden'/f'{i}.jpg') for i in range(5)]
        with patch.object(portrait, 'Reader') as reader:
            reader.return_value.__enter__.return_value.ask.side_effect = PermissionError(paths[0])
            with self.assertRaisesRegex(ValueError, '第 1 张') as error:
                portrait.prepare(ROOT, paths)
            self.assertNotIn('hidden', str(error.exception))

    def test_reject_duplicate_multiple_people_blur_and_identity_conflict(self):
        photos = [picture(i) for i in range(5)]
        for inputs, bodies, features in (
                (photos[:4] + photos[:1], [BODY], [vector(0) for _ in range(4)]),
                (photos, [BODY, BODY2], []),
                (photos, [BODY], [None]),
                (photos, [BODY], [vector(0) for _ in range(4)] + [vector(1)])):
            with (patch.object(portrait, '_load'), patch.object(portrait, 'people', return_value=bodies),
                  patch.object(portrait, '_vector', side_effect=features)):
                with self.assertRaises(ValueError):
                    portrait.Matcher(ROOT, inputs, evidence=ENGINE)
                self.assertFalse(any(f.any() for f in features if f is not None))

    def test_missing_model(self):
        with TemporaryDirectory() as folder:
            with self.assertRaisesRegex(ValueError, '人物识别组件'):
                portrait.Matcher(Path(folder), [b'x'] * 5)

    @skipUnless(all((ROOT/'.models'/name).is_file() for name in
                    ('yunet.onnx', 'sface.onnx', 'nanodet.onnx')), '本机没有离线模型')
    def test_actual_onnx_does_not_accept_blank_frames(self):
        buf = BytesIO()
        Image.new('RGB', (160, 160)).save(buf, 'JPEG')
        folder = ROOT/'.models'
        detector = portrait._load(folder, 'yunet.onnx', portrait.RUNTIME['yunet.onnx'][1])
        body = portrait._load(folder, 'nanodet.onnx', portrait.RUNTIME['nanodet.onnx'][1])
        model = portrait._load(folder, 'sface.onnx', portrait.ownmatch.SFACE)
        with self.assertRaisesRegex(ValueError, '第 1 张'):
            portrait._references([buf.getvalue()] * 5, detector, body, model)


class Suggestions(TestCase):
    def setUp(self):
        with (patch.object(portrait, '_load'), patch.object(portrait, 'people', return_value=[BODY]),
              patch.object(portrait, '_vector', side_effect=lambda *_: vector(0))):
            self.matcher = portrait.Matcher(ROOT, [picture(i) for i in range(5)], evidence=ENGINE)
        self.addCleanup(self.matcher.close)
        self.preview = picture(45)

    def decide(self, heads=(FACE,), bodies=(BODY,), matches=(True,), ai=SOLO,
               scores=SCORES, prefs=PREFS, analysis=QUALITY):
        with (patch.object(portrait, 'people', return_value=bodies),
              patch.object(portrait, 'faces', return_value=heads),
              patch.object(portrait.travel_scene, 'score', return_value=scores),
              patch.object(self.matcher, '_match', side_effect=matches)):
            return self.matcher.classify(self.preview, ai, analysis, prefs)

    def test_only_self_is_picked(self):
        self.assertEqual(self.decide(), '单人照')
        self.assertEqual(self.decide(matches=[False]), '其他')
        self.assertEqual(self.decide(matches=[None]), '待确认')
        self.assertEqual(self.decide(prefs=dict(PREFS, single=False)), '其他')
        self.assertEqual(self.decide(heads=[]), '待确认')
        self.assertEqual(self.decide(analysis=dict(QUALITY, score=10)), '待确认')

    def test_group_self_can_be_second_and_an_unknown_is_not_a_match(self):
        boxes = ((FACE, FACE2), (BODY, BODY2))
        self.assertEqual(self.decide(*boxes, [False, True], GROUP), '合照')
        self.assertEqual(self.decide(*boxes, [True, False], GROUP), '合照')
        self.assertEqual(self.decide(*boxes, [False, False], GROUP), '其他')
        self.assertEqual(self.decide(*boxes, [None, False], GROUP), '待确认')
        self.assertEqual(self.decide(*boxes, [True, True], GROUP), '待确认')
        self.assertEqual(self.decide(*boxes, [True, False], GROUP, prefs=dict(PREFS, group=False)), '其他')

    def test_bystanders_and_possible_statues_are_not_companions(self):
        passer = (.006, .72, .70, .37, .74, .52)
        tiny = (.0005, .72, .71, .37, .73, .40)
        self.assertEqual(self.decide([FACE,tiny], [BODY,passer]), '单人照')
        self.assertEqual(self.decide([tiny], [passer], ai=dict(SOLO, subjects=0, people=2, faces=1),
                                    scores=dict(SCORES, figure=.10)), '')
        self.assertEqual(self.decide([], [passer], ai=dict(SOLO, subjects=0, faces=0),
                                    scores=dict(SCORES,group=.18)), '待确认')
        self.assertEqual(self.decide([FACE], [BODY, BODY2]), '待确认')
        self.assertEqual(self.decide([FACE, FACE2], [BODY]), '待确认')
        self.assertEqual(self.decide([FACE2], [BODY]), '待确认')

    def test_front_lens_and_travel_content_both_required_for_automatic_selfie(self):
        front = dict(QUALITY, front_lens=True)
        self.assertEqual(self.decide(analysis=front), '其他')
        self.assertEqual(self.decide(scores=dict(SCORES,selfie=.32)), '其他')
        enabled = dict(PREFS, selfie=True)
        self.assertEqual(self.decide(analysis=front,prefs=enabled), '单人照')
        for scores in (dict(SCORES, view=.19), dict(SCORES, office=.34), dict(SCORES, daily=.35)):
            self.assertEqual(self.decide(analysis=front,prefs=enabled,scores=scores), '其他')
        self.assertEqual(self.decide(ai=dict(SOLO, label='截图')), '其他')

    def test_match_releases_candidate_and_close_disables_reuse(self):
        with Image.open(BytesIO(self.preview)) as image:
            for query, answer in ((vector(0), True), (vector(1), False), (None, None),
                                  (vector(0)*.4 + vector(1)*.9165, None)):
                with patch.object(portrait, '_vector', return_value=query):
                    self.assertIs(self.matcher._match(image, FACE), answer)
                if query is not None:
                    self.assertFalse(query.any())
        self.matcher.close()
        with self.assertRaises(RuntimeError):
            self.matcher.classify(self.preview, SOLO, QUALITY, PREFS)

    def test_broken_preview_and_no_primary_person(self):
        self.assertEqual(self.matcher.classify(b'invalid', SOLO, QUALITY, PREFS), '待确认')
        self.assertEqual(self.matcher.classify(self.preview, dict(subjects=0,people=0), QUALITY, PREFS), '')
````

</details>
