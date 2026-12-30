# Desktop entry points · 桌面程序入口

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>friends.py</code></summary>

````python
"""Shanhe Shiguang, Friends Edition. Start independently of any personal edition data or backups."""
from contextlib import closing
import ctypes
from hashlib import file_digest
import logging
import multiprocessing
import os
from pathlib import Path
import shutil
import stat
import sys
import tempfile
import threading
import time

import atlas
from m1.reader import verify_chain
from m7 import service
from m9 import profile
from m9.assets import ASSETS
from m9.library import FriendLibrary, verify_database

TITLE = '山河拾光 · 亲友版'
IDENTITY = b'ShanheFriends/1\n'


class Library(atlas.EmbeddedLibrary):
    friend = True


def paths():
    if getattr(sys,'frozen',False):
        app = Path(sys.executable).resolve().parent
        code = Path(sys._MEIPASS)
        project = app.parent.parent
        dev = app.parent.name=='dist' and (project/'AGENTS.md').is_file()
    else:
        project = code = Path(__file__).resolve().parent
        dev = True
    if dev:
        return code,project,project/'.local'/'friends'/'Library'
    local = Path(os.environ['LOCALAPPDATA'])/'ShanheFriends'
    if not local.is_absolute() or local.anchor.startswith('\\\\'):
        raise ValueError('需要当前用户的本机资料目录。')
    return code,code/'offline',local/'Library'


def _hash(path):
    info = verify_chain(path)
    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1 or not 0 < info.st_size < 128*1024**2:
        raise ValueError('请检查本机离线资源。')
    with path.open('rb') as stream:
        return file_digest(stream, 'sha256').hexdigest()


def provision(resources, root):
    """Prepare only verified resources. The installed application reads its bundle without scanning other
    locations."""
    root.mkdir(parents=True,exist_ok=True)
    verify_chain(root)
    marker = root/'.shanhe-friends'
    if marker.exists():
        if verify_chain(marker).st_size!=len(IDENTITY) or marker.read_bytes()!=IDENTITY:
            raise ValueError('亲友版资料标记异常。')
    elif any(root.iterdir()):
        raise ValueError('此目录已有其他资料，亲友版未进行初始化。')
    else:
        with marker.open('xb') as stream:
            stream.write(IDENTITY)
    needed = []
    for name,digest in ASSETS.items():
        target = root/name
        if target.exists():
            if _hash(target)!=digest:
                raise ValueError('本机运行资源校验失败，未覆盖已有文件。请检查 '+name)
        else:
            try:
                if _hash(resources/name)!=digest:
                    raise ValueError('离线资源版本不匹配。请检查 '+name)
            except FileNotFoundError:
                raise ValueError('安装文件不完整，请使用亲友版离线安装包。缺少 '+name) from None
            needed.append((name,digest))
    for name,digest in needed:
        source,target = resources/name,root/name
        target.parent.mkdir(parents=True,exist_ok=True)
        verify_chain(target.parent)
        with tempfile.NamedTemporaryFile(dir=target.parent,delete=False) as out:
            tmp=Path(out.name)
            try:
                with source.open('rb') as stream:
                    shutil.copyfileobj(stream,out)
                out.close()
                if _hash(tmp)!=digest:
                    raise ValueError('离线资源拷贝校验失败。')
                tmp.rename(target)
            finally:
                out.close()
                tmp.unlink(missing_ok=True)


def initialize(private):
    """Publish an empty library atomically on first use. Validate existing data on upgrade and preserve
    damaged libraries.

    首次启动以空目录原子发布，升级校验已有资料，不以空库替换损坏的库。"""
    verify_chain(private.parent)
    marker=private.parent/'.friends-library-ready'
    if not private.exists():
        if marker.exists():
            raise ValueError('亲友版资料目录缺失，请先检查备份。未新建空库。')
        with tempfile.TemporaryDirectory(dir=private.parent,prefix='.opening-') as name:
            stage=Path(name)/'.private'
            stage.mkdir()
            profile.save(stage,None,profile.empty())
            with closing(FriendLibrary(stage/'m1').db):
                pass
            service.save(stage,service.defaults(),dict(service.defaults(),authorized=True,enabled=True))
            stage.rename(private)
    verify_chain(private)
    verify_database(private/'m1'/'travel.sqlite3')
    prefs=profile.load(private)
    if not (private/'m7'/'settings.json').exists():
        # Restored M7 copies omit machine-specific tasks and old backup paths.
        service.save(private,service.defaults(),dict(service.defaults(),authorized=True,enabled=True))
    if not marker.exists():
        with marker.open('xb') as flag:
            flag.write(IDENTITY)
    return prefs


def _check(window, library, outcome):
    """Run offline integration checks in a hidden window. The --smoke entry point supplies an isolated
    directory."""
    def wait(fn):
        until=time.monotonic()+35
        while time.monotonic()<until:
            if fn():
                return
            time.sleep(.14)
        raise RuntimeError('亲友版窗口测试超时')
    try:
        js=window.evaluate_js
        wait(window.events.loaded.is_set)
        wait(lambda: js("document.body.dataset.ready==='true'"))
        wait(lambda: js("""!!document.querySelector('#libraryHost')?.shadowRoot
          ?.querySelector('#friendWelcome:not([hidden])')"""))
        assert js("map.provinces.length===34 && map.cities.length===333 && !map.detailAvailable && !map.cityLayers && !map.localLayers")
        initial=library.call('status',{})
        assert initial['friend']['ready'] is False and not initial['sources'] and not initial['counts']['all']
        js("document.querySelector('#libraryHost').shadowRoot.querySelector('#friendScenery').click()")
        wait(lambda: library.call('status',{})['friend']['ready'])
        from PIL import Image
        sample=library.home.parents[2]/'模拟风景.jpg'
        Image.effect_noise((640,480),40).convert('RGB').save(sample)
        assert library.call('import',{'paths':[str(sample)]})['ok']
        wait(lambda: not library.backend.thread.is_alive())
        result=library.call('status',{})
        assert result['counts']['all']==1 and result['job']['state']=='已完成' and not result['curation']['pending']
        saved=library.call('quickClassify',{'choice':'group','id':1})
        assert saved['ok'] and library.call('status',{})['counts']['picks_group']==1
        assert library.call('quickUndo',{'token':saved['token']})['ok']
        from tools.landscapes import smoke
        smoke(library.code)
        # Run all four installed models with tensors in memory and no real portraits.
        from vision.model_files import session
        from m3.geometry import layers
        import numpy as np
        maps = layers(library.code)
        assert maps['ok'] and len(maps['provinces']) == 34 and len(maps['cities']) == 333
        for name,side in (('clip-vision',224),('nanodet',416),('yunet',640),('sface',112)):
            model = session(library.code/'.models'/(name+'.onnx'))
            output = model.run(None,{model.get_inputs()[0].name: np.zeros((1,3,side,side),np.float32)})
            assert output and all(item.size and np.isfinite(item).all() for item in output)
            del model
        outcome.set()
    except Exception:
        if sys.stderr:
            import traceback
            traceback.print_exc()
    finally:
        window.destroy()


def run(code, root, smoke=False):
    import geo
    import webview
    from m3.backend import Backend
    private=root/'.private'
    cfg=initialize(private)
    geo._DATA=root/'geo'
    geo._index.cache_clear()
    webview.settings.update(ALLOW_FILE_URLS=False,ALLOW_DOWNLOADS=False,OPEN_EXTERNAL_LINKS_IN_BROWSER=False)
    logging.getLogger('pywebview').setLevel(logging.CRITICAL)
    html=atlas.local_page(code/'m3'/'ui')
    with closing(Backend(private)) as backend, closing(Library(root,private,smoke)) as library:
        window=webview.create_window(TITLE,html=html,width=1320,height=860,min_size=(960,640),
                                     maximized=not smoke,hidden=smoke,focus=not smoke,background_color='#0f1820')
        atlas.connect(window,backend,root,smoke,library)
        if not cfg['ready']:
            def onboard():
                window.evaluate_js("""(function welcome(){
                  if(document.body.dataset.ready==='true')window.AtlasLibrary.open();
                  else if(!document.querySelector('#busy button'))setTimeout(welcome,120);
                })()""")
            window.events.loaded += onboard
        if not smoke:
            library.storage.start()
            webview.start(gui='edgechromium',private_mode=True,http_server=False)
            return 0
        outcome=threading.Event()
        watchdog=threading.Timer(145,lambda:os._exit(5))
        watchdog.daemon=True
        watchdog.start()
        try:
            webview.start(_check,(window,library,outcome),gui='edgechromium',private_mode=True,http_server=False)
        finally:
            watchdog.cancel()
        return 0 if outcome.is_set() else 4


def main():
    code,resources,root=paths()
    args=sys.argv[1:]
    if args==['--smoke']:
        with tempfile.TemporaryDirectory(prefix='shanhe-friends-',ignore_cleanup_errors=True) as tmp:
            test=Path(tmp)/'Library'
            provision(resources,test)
            return run(code,test,True)
    if args==['--classify']:
        from tools.landscapes import run as classify
        try:
            verify_database(root/'.private'/'m1'/'travel.sqlite3')
            classify(root)
            return 0
        except Exception:
            return 3
    if args:
        return 2
    kernel=ctypes.WinDLL('kernel32',use_last_error=True)
    kernel.CreateMutexW.restype=ctypes.c_void_p
    handle=kernel.CreateMutexW(None,False,'Local\\ShanheFriendsAtlas')
    if not handle:
        return 1
    try:
        if ctypes.get_last_error()==183:
            atlas.focus(TITLE)
            return 0
        from m7.switch import apply_pending
        alert=ctypes.windll.user32.MessageBoxW
        try:
            provision(resources,root)
            result=apply_pending(root/'.private',lambda text:alert(None,text,TITLE,0x124)==6)
            if result:
                alert(None,result,TITLE,64)
            return run(code,root)
        except ValueError as exc:
            alert(None,str(exc),TITLE,16)
        except Exception:
            alert(None,'亲友版未能启动，请核对资料目录、离线资源和 WebView2。',TITLE,16)
        return 2
    finally:
        kernel.CloseHandle(ctypes.c_void_p(handle))


if __name__=='__main__':
    multiprocessing.freeze_support()
    raise SystemExit(main())
````

</details>

<details>
<summary><code>atlas.py</code></summary>

````python
"""Offline map window for Shanhe Shiguang (M4). Expose only the supported local operations."""
from __future__ import annotations

import base64
from contextlib import closing
import ctypes
import hashlib
import io
import json
import logging
import multiprocessing
import os
from pathlib import Path
import re
import secrets
import stat
import subprocess
import sys
from tempfile import TemporaryDirectory
import threading
import time

TITLE = "山河拾光 · 中国足迹"
COMPANIONS = {
    "journeys": ("山河拾光 · 行程与地点", "山河拾光行程"),
}


def paths():
    """Load the UI from the bundle and keep the library, trips and test map in the project directory."""
    if not getattr(sys, "frozen", False):
        root = Path(__file__).resolve().parent
        return root, root
    install = Path(sys.executable).resolve().parent
    root = install.parent.parent
    if install.parent.name != "dist" or not (
            (root / "AGENTS.md").is_file() or (root / ".shanhe-install-v1").is_file()):
        root = install
    return Path(sys._MEIPASS), root


def local_page(ui):
    """Inline trusted UI scripts only. Load the basemap and user data on demand after startup."""
    nonce = secrets.token_hex(20)
    # pywebview 6.2.1 uses eval to deliver asynchronous callbacks to JavaScript.
    policy = ("default-src 'none'; img-src data:; style-src 'unsafe-inline'; "
              f"script-src 'nonce-{nonce}' 'unsafe-eval'; connect-src 'none'; "
              "object-src 'none'; frame-src 'none'; base-uri 'none'; form-action 'none'")
    tag = f'<meta http-equiv="Content-Security-Policy" content="{policy}">'
    page = (ui / "index.html").read_text(encoding="utf8")
    page = re.sub(r"(?i)<meta\b[^>]*?content-security-policy[^>]*?>", "", page)
    page = page.replace("<head>", "<head>" + tag, 1)
    order = []

    def inline_script(match):
        name = match.group(1)
        order.append(name)
        source = (ui / name).read_text(encoding="utf8")
        return f'<script nonce="{nonce}">\n{source}\n</script>'

    page, styles = re.subn(r"""<link\b[^>]*href=["'](?:\./)?(style\.css|albums\.css|viewer\.css|books\.css|exhibit\.css)["'][^>]*>""",
                           lambda match: "<style>" + (ui / match.group(1)).read_text(encoding="utf8") + "</style>",
                           page)
    page = re.sub(r"""<script\b[^>]*src=["'](?:\./)?(map\.js|scene\.js|viewer\.js|books\.js|albums\.js|regions\.js|water\.js|exhibit\.js|app\.js)["'][^>]*>\s*</script>""",
                  inline_script, page)
    if styles != 5 or order != ["map.js", "scene.js", "viewer.js", "books.js", "albums.js", "regions.js", "water.js", "exhibit.js", "app.js"] or tag not in page:
        raise ValueError("请检查地图界面文件及加载顺序。")
    if '<!--embedded-library-->' in page:
        from desktop import library_assets
        library = library_assets(ui.parents[1] / 'm1' / 'ui', nonce)
        glue = (ui / 'library.js').read_text(encoding='utf8')
        page = page.replace('<!--embedded-library-->', library + f'<script nonce="{nonce}">{glue}</script>', 1)
    if '<!--embedded-medals-->' in page:
        from m6.display import embed
        page = page.replace('<!--embedded-medals-->', embed(ui, nonce), 1)
    theme = (Path(__file__).resolve().parent / 'review_ui' / 'theme.css').read_text(encoding='utf8')
    return page.replace('</head>', '<style>'+theme+'</style></head>', 1)


def _owns_window(user,hwnd,expected):
    # Reject hidden windows and unrelated programs with the same title.
    pid=ctypes.c_ulong()
    if not user.GetWindowThreadProcessId(hwnd,ctypes.byref(pid)):
        return False
    kernel=ctypes.WinDLL('kernel32',use_last_error=True)
    kernel.OpenProcess.restype=ctypes.c_void_p
    handle=ctypes.c_void_p(kernel.OpenProcess(0x1000,False,pid.value))
    if not handle:
        return False
    try:
        size=ctypes.c_ulong(32768)
        name=ctypes.create_unicode_buffer(size.value)
        return bool(kernel.QueryFullProcessImageNameW(handle,0,name,ctypes.byref(size))
                    and Path(name.value)==expected)
    finally:
        kernel.CloseHandle(handle)


def focus(title,expected=None):
    user=ctypes.windll.user32
    user.FindWindowExW.restype=ctypes.c_void_p
    hwnd=None
    while True:
        hwnd=ctypes.c_void_p(user.FindWindowExW(None,hwnd,None,title))
        if not hwnd:
            return False
        if not user.IsWindowVisible(hwnd) or (expected and not _owns_window(user,hwnd,expected)):
            continue
        if user.IsIconic(hwnd):
            user.ShowWindow(hwnd,9)
        user.SetForegroundWindow(hwnd)
        return True


_launch_lock = threading.Lock()


def _start_journeys(app):
    if getattr(sys, 'frozen', False):
        return _start_local(app, '--journeys')
    return _start_local(app)


def _start_local(app, *args):
    # Do not pass the standalone map's runtime search path or process level to a separate application.
    env = {k:v for k,v in os.environ.items() if not k.upper().startswith('_PYI_')
           and k.upper() not in ('PYTHONHOME','PYTHONPATH','PYTHONNET_RUNTIME','_MEIPASS2')}
    env['PYINSTALLER_RESET_ENVIRONMENT'] = '1'
    frozen = getattr(sys,'frozen',False) and sys.platform=='win32'
    if frozen:
        kernel = ctypes.WinDLL('kernel32',use_last_error=True)
        kernel.SetDllDirectoryW(None)
    try:
        return subprocess.Popen([str(app), *args], cwd=str(app.parent), env=env, close_fds=True,
                                stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    finally:
        if frozen:
            kernel.SetDllDirectoryW(str(sys._MEIPASS))


def companion(root, action):
    title, name = COMPANIONS[action]
    # Share the current bundle so older trip windows cannot display photos in the trash.
    app = (Path(sys.executable).resolve() if action=='journeys' and getattr(sys, 'frozen', False)
           else root / "dist" / name / (name + ".exe"))
    if not focus(title,app if action=='journeys' else None):
        if not app.is_file() or app.is_symlink() or app.resolve() != app:
            return dict(ok=False, error=f"请在项目的 dist 目录中检查{name}程序。")
        if action=='journeys':
            with _launch_lock:
                if focus(title,app):
                    return dict(ok=True)
                proc=_start_journeys(app)
                for _ in range(70):
                    if focus(title,app):
                        return dict(ok=True)
                    if proc.poll() is not None:
                        return dict(ok=False,error='行程窗口未能启动，请关闭旧版行程窗口后重试。')
                    time.sleep(.1)
                return dict(ok=False,error='行程窗口仍在启动，请稍候。如未显示，请重试。')
        os.startfile(str(app))
    return dict(ok=True)


def relief(root, elevation=False):
    """Load optional public terrain textures from fixed paths without following links. Keep the boundary
    layer on failure."""
    from m1.reader import verify_chain
    from PIL import Image
    path = root / ".local" / "m3" / ("elevation.png" if elevation else "relief.webp")
    try:
        info = verify_chain(path)
        if not stat.S_ISREG(info.st_mode) or not 0 < info.st_size <= 5 * 1024**2:
            return dict(ok=True, image="")
        with path.open("rb") as stream:
            data = stream.read(info.st_size + 1)
        if len(data) != info.st_size:
            return dict(ok=True, image="")
        with Image.open(io.BytesIO(data), formats=["PNG" if elevation else "WEBP"]) as im:
            if elevation and (im.size != (2400,2160) or im.mode!='L' or im.info):
                return dict(ok=True, image="")
            if (im.width * im.height > 64_000_000 or im.is_animated or
                    "exif" in im.info or "xmp" in im.info):
                return dict(ok=True, image="")
            if elevation:
                im.verify()
        mime="png" if elevation else "webp"
        return dict(ok=True, image=f"data:image/{mime};base64," + base64.b64encode(data).decode("ascii"))
    except (OSError, ValueError, SyntaxError, Image.DecompressionBombError):
        return dict(ok=True, image="")


def title_bar(native):
    # Change only this window's native title bar. Older Windows releases can keep their system colors.
    try:
        hwnd = ctypes.c_void_p(native.Handle.ToInt64())
        for key, value in ((20, 1), (35, 0x20180F), (36, 0xE6EFEF)):
            color = ctypes.c_uint(value)
            ctypes.windll.dwmapi.DwmSetWindowAttribute(
                hwnd, key, ctypes.byref(color), ctypes.sizeof(color))
    except (AttributeError, OSError):
        pass


class LandscapeWorker:
    """Offline classifier shared by the map and library. Start it only when selected photos need
    processing."""
    def __init__(self, root):
        self.args=()
        self.base = root / '.private'
        self.app = root / 'dist' / '山河拾光分类' / '山河拾光分类.exe'
        if (root / '.shanhe-install-v1').is_file() and getattr(sys, 'frozen', False):
            name = Path(sys.executable).parent.name.replace('山河拾光-v', '山河拾光分类-v', 1)
            if re.fullmatch(r'山河拾光分类-v[0-9]+\.[0-9]+\.[0-9]+', name):
                self.app = root / 'dist' / name / (name + '.exe')
        self.child = None
        self.attempt = None
        self.wake = threading.Event()
        self.watcher = None

    def check(self, data, digests=None):
        """Do not retry a failed batch on each poll. A change to the selection can trigger a new batch
        immediately."""
        pending = data.get('landscapePending')
        batch = (frozenset(digests) if digests is not None else
                 tuple(p['id'] for p in data.get('photos', ())) or pending)
        try:
            with _launch_lock:
                if not pending:
                    self.attempt = None
                    return
                if self.attempt == batch or self.child and self.child.poll() is None:
                    return
                app = self.app
                if not app.is_file() or app.resolve() != app or app.is_symlink():
                    return
                self.attempt = batch
                self.child = self._launch()
        except (OSError, RuntimeError):
            pass

    def _launch(self):
        if sys.platform != 'win32':
            return _start_local(self.app,*self.args)
        # Both windows may be open. Hold the installation lock until the helper exits.
        kernel = ctypes.WinDLL('kernel32', use_last_error=True)
        kernel.CreateMutexW.restype = ctypes.c_void_p
        token = hashlib.sha256(os.fsencode(str(self.app).casefold())).hexdigest()[:24]
        handle = kernel.CreateMutexW(None, False, 'Local\\ShanheLandscapes-' + token)
        if not handle:
            return
        if ctypes.get_last_error() == 183:
            kernel.CloseHandle(ctypes.c_void_p(handle))
            # A running worker may have missed this batch. Check the cache again after it exits.
            self.attempt = None
            return
        try:
            child = _start_local(self.app,*self.args)
            def release():
                try:
                    child.wait()
                finally:
                    kernel.CloseHandle(ctypes.c_void_p(handle))
            threading.Thread(target=release, daemon=True, name='等待图鉴分类结束').start()
            return child
        except (OSError, RuntimeError):
            kernel.CloseHandle(ctypes.c_void_p(handle))
            raise

    def _probe(self):
        """Read both types of committed selections and their cache markers without loading the map,
        originals or models."""
        from m3.backend import PICKS, read_db
        from m3.landscapes import tags_for, valid_digest
        from m3 import theme_guard
        fixed = theme_guard.active(self.base/'m4')
        with closing(read_db(self.base / 'm1' / 'travel.sqlite3')) as db:
            picks = [(h,k) for h,k in db.execute(f'SELECT hash,kind FROM library WHERE {PICKS}')
                     if valid_digest(h)]
        index = {i:(h,'') for i,(h,_) in enumerate(picks)}
        photos = [dict(id=i,kind=kind) for i,(h,kind) in enumerate(picks) if h not in fixed]
        _, pending = tags_for(self.base, index, photos)
        self.check({'landscapePending':pending}, (h for h,_ in picks))
        return pending and self.attempt is None

    def watch(self, backend):
        """Wait for imports and incremental selection even while minimized or viewing the library."""
        with _launch_lock:
            if self.watcher is None:
                self.watcher = threading.Thread(target=self._listen, args=(backend,),
                                                daemon=True, name='等待照片库精选')
                self.watcher.start()
        self.wake.set()

    def _listen(self, backend):
        seen = None
        while not backend.exit_watch.is_set():
            if self.wake.wait(2):
                self.wake.clear()
                seen = None
            with backend.lock:
                if backend.closed or backend.exit_watch.is_set():
                    return
                revision = backend.lib.revision
                if (seen == revision or backend.curation_running
                        or backend.thread and backend.thread.is_alive()):
                    continue
            if self.child and self.child.poll() is None:
                continue
            seen = revision
            try:
                if self.app.is_file() and self._probe():
                    seen = None
            except Exception:
                # If a read fails, wait for a valid change without interrupting the library.
                continue


class EmbeddedLibrary:
    """Acquire the writer queue on first use. Continue imports across tabs and checkpoint on exit."""
    friend = False
    def __init__(self, code, private, smoke=False):
        self.code, self.home, self.smoke = code, private / 'm1', smoke
        self.lock = threading.Lock()
        from m7.service import Storage
        self.backend = self.mutex = None
        self.storage = Storage(private, lambda: self.backend is None or self.backend.storage_idle())
        self.closed = False

    def open(self):
        with self.lock:
            if self.closed:
                return dict(ok=False, error="程序正在关闭。")
            if self.backend is not None:
                return dict(ok=True)
            if not self.smoke and sys.platform == 'win32':
                kernel = ctypes.WinDLL('kernel32', use_last_error=True)
                kernel.CreateMutexW.restype = ctypes.c_void_p
                mutex = 'ShanheFriendsM1' if self.friend else 'ShanheShiguangM1'
                handle = kernel.CreateMutexW(None, False, 'Local\\'+mutex)
                if not handle or ctypes.get_last_error() == 183:
                    if handle:
                        kernel.CloseHandle(ctypes.c_void_p(handle))
                    return dict(ok=False, error="独立照片库正在运行，请先关闭它，再打开内置照片库。")
                self.mutex = ctypes.c_void_p(handle)
            try:
                if self.friend:
                    from m9.backend import FriendBackend as Backend
                else:
                    from m1.backend import Backend
                self.backend = Backend(self.code, self.home)
                self.backend.storage = self.storage
                if not self.smoke and not self.friend:
                    self.backend.start_watcher()
            except Exception:
                self._release()
                raise
            return dict(ok=True)

    def call(self, action, payload):
        if self.closed or self.backend is None:
            return dict(ok=False, error="请先打开照片库。")
        return self.backend.call(action, payload)

    def _release(self):
        try:
            if self.backend:
                self.backend.close()
                self.backend = None
        finally:
            if self.mutex:
                ctypes.windll.kernel32.CloseHandle(self.mutex)
                self.mutex = None

    def close(self):
        with self.lock:
            self.closed = True
            self.storage.close()
            self._release()


def connect(window, backend, root, smoke, library=None):
    from m6.service import Collection
    medals = Collection(backend)
    classifier = LandscapeWorker(root)
    friend = getattr(library,'friend',False)
    if friend:
        classifier.app = Path(sys.executable).resolve()
        classifier.args = ('--classify',) if getattr(sys,'frozen',False) else (str(Path(__file__).with_name('friends.py')),'--classify')
    ready = threading.Event()
    screen_lock = threading.Lock()
    if library is not None:
        from desktop import library_bridge
        dispatch, receive = library_bridge(window, library, smoke, ready, classifier)

    def call(action, payload=None):
        if not ready.is_set():
            return dict(ok=False, error="地图窗口尚未就绪。")
        payload = {} if payload is None else payload
        if not isinstance(action, str) or not isinstance(payload, dict):
            return dict(ok=False, error="无法识别请求。")
        try:
            if action == 'photoLibrary' and library is not None:
                if set(payload) != {'action', 'payload'} or not isinstance(payload['payload'], dict):
                    return dict(ok=False, error="照片库请求格式无效。")
                if payload['action'] == 'open' and not payload['payload']:
                    result = library.open()
                    if not smoke and result.get('ok'):
                        classifier.watch(library.backend)
                    return result
                return dispatch(payload['action'], payload['payload'])
            if action == 'awardArt':
                from m6.display import artwork
                return artwork(payload)
            if action in ('awards', 'awardConfirm', 'awardCover'):
                return medals.call(action, payload)
            if action in COMPANIONS and not friend:
                if not smoke and action=='journeys' and set(payload)=={'candidate'}:
                    from m2.handoff import send
                    candidate=payload['candidate']
                    with backend.lock:
                        if not any(g['id']==candidate for g in (backend.last or {}).get('suggestions',[])):
                            return dict(ok=False,error='候选行程已更新，请先刷新地图。')
                    send(root,candidate)
                    return companion(root,action)
                if smoke or payload:
                    return dict(ok=False, error="当前请求不能打开其他窗口。")
                return companion(root, action)
            if action == "fullscreen":
                with screen_lock:
                    window.toggle_fullscreen()
                    active = bool(window.native.is_fullscreen)
                    if not active and str(window.native.old_state) == "Maximized":
                        window.maximize()
                    return dict(ok=True, fullscreen=active)
            if action == "localContextPack" or (friend and action == "localContext"):
                return dict(ok=False, error="当前版本不加载街区详图。")
            if action == "localContext" and not payload:
                # Omit the street index and rectangular samples. Show individual landmarks at high
                # zoom.
                from m3.city_context import landmark_places
                return dict(ok=True, attribution=False, places=landmark_places())
            if action == "water" and not payload:
                from m3.water_layer import water_layer
                return water_layer(root)
            if action in ("relief","elevation") and not payload:
                return relief(root,elevation=action=="elevation")
            if action in ("geometry", "layers"):
                from m3.geometry import layers, packed_layers
                if action == "geometry" and payload == {"packed": True}:
                    packed = packed_layers(root)
                    if packed:
                        return dict(packed, localContext=False) if friend else packed
                level, parent = payload.get("level", "all"), payload.get("parent")
                if (level not in ("national", "cities", "all") or
                        (parent is not None and type(parent) is not int)):
                    return dict(ok=False, error="地图层级无效。")
                return dict(layers(root, level, parent), localContext=not friend)
            if action in ("snapshot", "thumbs", "preview", "cover", "receiving",
                          "themeSet", "photoReject", "photoRestore", "photoEditor", "photoSave",
                          "albumEdit", "albumSave", "albumReport", "storySave", "storySplit", "storyMerge", "storyUndo"):
                response = backend.call(action, payload)
                if action in ("snapshot", "photoRestore") and not smoke and response.get("ok"):
                    with backend.lock:
                        # Trash changes visibility only. Removing or restoring a photo keeps the
                        # current classification batch.
                        digests = backend.selected_digests
                    classifier.check(response, digests)
                return response
            return dict(ok=False, error="不支持该操作。")
        except Exception:
            return dict(ok=False, error="本机操作未完成，请检查程序和数据目录。")

    def before_show():
        control = window.native.webview
        title_bar(window.native)
        initial = True

        def navigate(_, event):
            nonlocal initial
            if initial and str(event.Uri).startswith("data:text/html;charset=utf-8;base64,"):
                initial = False
            else:
                event.Cancel = True

        def initialize(sender, event):
            if not event.IsSuccess:
                return
            core = sender.CoreWebView2

            def offline(_, request):
                if not str(request.Request.Uri).startswith(("data:", "about:blank")):
                    request.Response = core.Environment.CreateWebResourceResponse(None, 403, "Offline", "")

            # pywebview already registered a wildcard resource filter for this event. Let the map
            # handle wheel and touch input.
            core.WebResourceRequested += offline
            if library is not None:
                control.WebMessageReceived += receive
            core.Settings.IsZoomControlEnabled = False
            ready.set()

        control.NavigationStarting += navigate
        control.CoreWebView2InitializationCompleted += initialize

    window.expose(call)
    window.events.before_show += before_show
    window.events.closed += ready.clear


def synthetic(private):
    """Check selections, points across provinces and confirmed trips in a fresh temporary directory."""
    from PIL import Image
    from m2.backend import Backend as Journeys
    home = private / "m1"
    from m1.library import Library, key
    points = [(116.3908333, 39.9158333), (116.3906111, 39.9170278),
              (120.145, 30.2338889), (91.1169444, 29.6577778)]
    lib = Library(home)
    with closing(lib.db) as db, db:
        sid = lib.ensure("合成样例", str(home), "folder")
        db.execute("UPDATE sources SET state='可用' WHERE id=?", (sid,))
        for i, point in enumerate([*points, points[0]], 1):
            source = home / f"测试{i}.jpg"
            Image.new("RGB", (160, 120), (i * 45, 130, 128)).save(source)
            digest = hashlib.sha256(source.read_bytes()).hexdigest()
            (home / "thumbs" / (digest + ".jpg")).write_bytes(source.read_bytes())
            size = source.stat().st_size
            db.execute("""INSERT INTO photos(id,hash,taken,label,score,picked,meta,bytes,version,ai,analysis,reason,added)
                          VALUES(?,?,?,?,?,?,?,?,'1','{}','{}','合成','')""",
                       (i, digest, f"2025-05-0{i}T10:00:00", "风景照" if i<5 else "多人照", 80+i, int(i<5),
                        json.dumps(dict(gps=point)), size))
            db.execute("""INSERT INTO locations(pid,sid,path,locator,name,size,mtime,state,updated)
                          VALUES(?,?,?,?,?,?,?,'可用','')""",
                       (i, sid, str(source), key(str(source)), source.name, size, source.stat().st_mtime_ns))
    with closing(Journeys(private)) as trips:
        if not trips.call("sync")["ok"]:
            raise RuntimeError("临时照片库同步失败。")
        visit = trips.call("save", dict(name="临时行程", province="北京市", kind="实际旅游"))
        if not visit["ok"] or not trips.call("assign", dict(id=visit["id"], ids=[1, 2]))["ok"]:
            raise RuntimeError("临时行程创建失败。")


def _smoke_storage(library):
    """Called only by --smoke in an isolated project."""
    from m1.library import key
    from m7 import backup, vault
    assert library.smoke
    base = library.home.parent
    source = base.parent / "临时相机"
    source.mkdir()
    service = library.storage
    app = library.backend
    with app.lock, app.db as db:
        sid = app.lib.ensure("临时相机", str(source), "folder")
        for p in range(1, 5):
            file = source / f"测试{p}.jpg"
            file.write_bytes((library.home / file.name).read_bytes())
            db.execute("""INSERT INTO locations(pid,sid,path,locator,name,size,mtime,state,updated)
                          VALUES(?,?,?,?,?,?,?,'可用','')""",
                       (p,sid,str(file),key(file),file.name,file.stat().st_size,file.stat().st_mtime_ns))

    def run(mode):
        response = service.call(dict(op="start", mode=mode, confirm=True))
        assert response["ok"], response
        service.thread.join(12)
        result = service.call(dict(op="status"))
        assert result["job"]["state"] == "done", result["job"]
        return result

    assert run("sync")["stats"]["saved"] == 4
    assert run("verify")["stats"]["verified"] == 4
    repo = base.parent / "临时备份"
    repo.mkdir()
    assert service.call(dict(op="choose"), chosen=repo)["ok"]
    point = run("full")["snapshots"][0]
    assert point["saved"] == 4 and point["missing"] == 0
    other = base.parent / "临时恢复"
    backup.restore(repo, point["id"], other)
    assert vault.run(other, "verify")["verified"] == 4


def check_window(window, done, library):
    deadline = time.monotonic() + 120
    js = window.evaluate_js

    def wait(predicate):
        while time.monotonic() < deadline:
            if predicate():
                return
            time.sleep(.15)
        raise TimeoutError("等待地图窗口超时。")

    try:
        wait(window.events.loaded.is_set)
        wait(lambda: js("document.body.dataset.ready==='true'||!!document.querySelector('#busy button')"))
        if not js("document.body.dataset.ready==='true'"):
            raise RuntimeError("本机窗口初始化未完成")
        assert js("location.href==='about:blank'&&!document.querySelector('script[src],link[rel=stylesheet]')")
        assert js("document.querySelector('canvas#map')?.width>0")
        for selector in ("#plus", "#home", "#sideToggle", "#sideToggle"):
            assert js(f"(()=>{{const b=document.querySelector('{selector}');"
                      "if(!b)return false;b.click();return true})()")
        # Exercise the same asynchronous bridge as the UI to check both ends.
        js("window.requireTexture=" + json.dumps((paths()[1] / '.local' / 'm3' / 'relief.webp').is_file()))
        js("""void (async()=>{
            const api=window.pywebview.api;
            const geo=await api.call('geometry',{level:'national'});
            const s=await api.call('snapshot');
            const intake=await api.call('receiving');
            const relief=await api.call('relief');
            const t=await api.call('thumbs',{ids:[s.photos[0].id]});
            const p=await api.call('preview',{id:s.photos[0].id});
            const edit=await api.call('albumEdit',{id:s.photos[0].id,note:"窗口自测",favorite:true});
            const saved=await api.call('albumSave',{province:'',city:'',year:'',cover:s.photos[0].id,note:'相册'});
            const story=await api.call('storySave',{id:s.stories[0].id,name:'合成相册',favorite:true});
            const classified=await api.call('themeSet',{id:s.photos[0].id,theme:'江河湖海'});
            const removed=await api.call('photoReject',{id:s.photos[0].id});
            const restored=await api.call('photoRestore',{});
            const check=await api.call('snapshot');
            window.smokeOK=edit.ok && saved.ok && story.ok && check.stories.some(t=>t.favorite) && check.ok && check.photos[0].favorite &&
                classified.ok && removed.ok && removed.photos.length===3 && removed.canRestorePhoto &&
                restored.ok && restored.photos.length===4 && !restored.canRestorePhoto &&
                check.photos[0].themeManual && check.photos[0].theme==='江河湖海' &&
                check.albumSettings.some(a=>a.cover===s.photos[0].id) &&
                intake.ok && relief.ok && (!window.requireTexture || relief.image.startsWith('data:image/')) &&
                geo.ok && geo.provinces.length===34 && s.ok && s.photos.length===4 &&
                s.photos.some(photo=>photo.lightsPlace) && !('placeEvidence' in s) &&
                !s.photos.some(photo=>photo.locationOnly) &&
                s.trips.length===1 && s.trips[0].visitLabel==='2025年5月' &&
                s.trips[0].visitSource==='photo' && s.trips[0].visitYears.join()==='2025' &&
                t.ok && Object.values(t.images)[0].startsWith('data:image/') &&
                p.ok && p.quality==='原片预览' && p.image.startsWith('data:image/');
        })().catch(()=>{window.smokeOK=false})""")
        wait(lambda: js("typeof window.smokeOK==='boolean'"))
        assert js("window.smokeOK")
        if (paths()[1] / ".local" / "m3" / "elevation.png").is_file():
            wait(lambda: js("!!map.terrainAtlas"))
        assert js("!document.querySelector('#pitch,#pitchToggle') && !map.paintTerrain")
        wait(lambda: js("document.querySelectorAll('#side #recordShelf .recordCard').length===5"))
        assert js("!document.getElementById('libraryHost').shadowRoot")
        js("document.getElementById('navLibrary').click()")
        wait(lambda: js("!!document.getElementById('libraryHost').shadowRoot?.querySelector('#libraryPage[data-ready=true]')"))
        js("window.libTest=document.getElementById('libraryHost').shadowRoot;libTest.getElementById('settings').click()")
        assert js("libTest.getElementById('preferences').open")
        js("libTest.getElementById('storageTab').click()")
        wait(lambda: js("libTest.getElementById('vaultSelected').textContent==='4' && !libTest.getElementById('vaultAudit').disabled"))
        assert js("libTest.getElementById('vaultSwitch').disabled")
        js("libTest.getElementById('backupsTab').click()")
        wait(lambda: js("!libTest.getElementById('backupsPanel').hidden && !libTest.getElementById('chooseRepo').disabled"))
        assert js("libTest.getElementById('newFull').disabled && libTest.getElementById('restoreBackup').disabled")
        js("libTest.getElementById('preferences').close();libTest.querySelector('#nav [data-view=all]').click()")
        wait(lambda: js("libTest.querySelectorAll('#gallery [data-photo]').length===5"))
        assert js("libTest.getElementById('gallery').clientWidth>400 && !document.querySelector('iframe')")
        js("libTest.querySelector('#gallery [data-photo]').click()")
        wait(lambda: js("!!libTest.querySelector('#viewer[open] [data-quick=exclude]:enabled')"))
        assert js("libTest.querySelectorAll('[data-quick]').length===3 && !libTest.querySelector('#label,#compare') && new Set([...libTest.querySelectorAll('[data-quick]')].map(b=>b.offsetWidth)).size===1")
        js("libTest.querySelector('[data-quick=exclude]').click()")
        wait(lambda: js("!!libTest.querySelector('[data-quick=exclude][aria-pressed=true]:enabled') && !libTest.getElementById('quickResult').hidden"))
        js("libTest.getElementById('quickUndo').click()")
        wait(lambda: js("libTest.getElementById('quickResult').hidden && !!libTest.querySelector('[data-quick=me]:enabled')"))
        js("libTest.getElementById('closeViewer').click()")
        wait(lambda: js("!libTest.getElementById('viewer').open"))
        wait(lambda: js("""!!libTest.querySelector('#gallery[aria-busy=false] [data-photo="3"]')"""))
        js("""libTest.querySelector('#gallery [data-photo="3"]').click()""")
        wait(lambda: js("!!libTest.querySelector('#viewer[open] [data-quick=exclude]:enabled')"))
        js("libTest.querySelector('[data-quick=exclude]').click()")
        wait(lambda: js("!!libTest.querySelector('[data-quick=exclude][aria-pressed=true]:enabled') && !libTest.getElementById('quickResult').hidden"))
        js("libTest.getElementById('closeViewer').click()")
        wait(lambda: js("!libTest.getElementById('viewer').open && libTest.getElementById('count-recent').textContent==='1'"))
        js("libTest.querySelector('#albumViews [data-view=recent]').click()")
        wait(lambda: js("""!!libTest.querySelector('#gallery[aria-busy=false] [data-photo="3"] .recentCaption')"""))
        js("""libTest.querySelector('#gallery [data-photo="3"]').click()""")
        wait(lambda: js("!!libTest.querySelector('#viewer[open] #restoreRecent:enabled:not([hidden])')"))
        js("libTest.getElementById('restoreRecent').click()")
        wait(lambda: js("libTest.getElementById('confirm').open"))
        js("libTest.getElementById('accept').click()")
        wait(lambda: js("libTest.getElementById('count-recent').textContent==='0' && !libTest.getElementById('libraryMain').inert && !libTest.getElementById('viewer').open"))
        js("libTest.querySelector('#albumViews [data-view=all]').click()")
        sample_photo = library.home / '测试3.jpg'
        original = sample_photo.read_bytes()
        wait(lambda: js("""!!libTest.querySelector('#gallery[aria-busy=false] [data-photo="3"]')"""))
        js("""libTest.querySelector('#gallery [data-photo="3"]').click()""")
        wait(lambda: js("!!libTest.querySelector('#viewer[open] #movePhoto:enabled:not([hidden])')"))
        js("libTest.getElementById('movePhoto').click()")
        wait(lambda: js("libTest.getElementById('confirm').open"))
        js("libTest.getElementById('accept').click()")
        wait(lambda: js("libTest.getElementById('trashCount').textContent==='1' && !libTest.getElementById('libraryMain').inert"))
        js("document.getElementById('navMap').click()")
        wait(lambda: js("!refreshing && document.getElementById('libraryHost').hidden && source.photos.length===3"))
        js("document.getElementById('navLibrary').click()")
        wait(lambda: js("!document.getElementById('libraryHost').hidden && !document.getElementById('navLibrary').hasAttribute('aria-busy')"))
        js("libTest.getElementById('openTrash').click()")
        wait(lambda: js("libTest.querySelectorAll('#gallery[aria-busy=false] [data-photo]').length===1"))
        js("libTest.querySelector('#gallery [data-photo]').click()")
        wait(lambda: js("!!libTest.querySelector('#viewer[open] #restorePhoto:enabled:not([hidden])')"))
        js("libTest.getElementById('restorePhoto').click()")
        wait(lambda: js("libTest.getElementById('trashCount').textContent==='0' && !libTest.getElementById('libraryMain').inert"))
        js("libTest.querySelector('#nav [data-view=all]').click()")
        wait(lambda: js("libTest.querySelectorAll('#gallery[aria-busy=false] [data-photo]').length===5"))
        assert sample_photo.read_bytes() == original
        assert js("typeof chrome.webview.postMessageWithAdditionalObjects==='function'")
        js("libTest.getElementById('openReview').click()")
        wait(lambda: js("libTest.getElementById('reviewHub').dataset.ready==='true'"))
        assert js("!!libTest.getElementById('reviewHub').shadowRoot.querySelector('nav [data-view=theme]')")
        js("libTest.getElementById('reviewHub').shadowRoot.getElementById('exitReview').click()")
        wait(lambda: js("libTest.getElementById('reviewHub').hidden"))
        js("document.getElementById('navMap').click()")
        wait(lambda: js("!refreshing && document.getElementById('libraryHost').hidden"))
        js("document.getElementById('navLibrary').click()")
        assert js("libTest.getElementById('viewTitle').textContent==='全部照片' && !document.getElementById('libraryHost').hidden")
        js("document.getElementById('navMap').click()")
        wait(lambda: js("!refreshing && document.getElementById('libraryHost').hidden"))
        # A hidden window may suspend requestAnimationFrame. Draw one frame explicitly.
        js("document.getElementById('heatToggle').click(); map.draw()")
        assert js("map.layers.heat && !map.pins.length")
        js("document.getElementById('heatToggle').click(); map.draw()")
        # Test year filters, zoom clusters and clean view in a temporary library, then restore the
        # map.
        js("document.getElementById('navMedals').click()")
        wait(lambda: js("document.getElementById('medalFrame')?.contentDocument?.querySelectorAll('.cases .medallion').length===41"))
        js("window.sampleBook=document.getElementById('medalFrame').contentDocument;sampleBook.querySelector('.cases [data-number=\"39\"]').click()")
        wait(lambda: js("sampleBook.getElementById('stage').dataset.ready==='true'"))
        assert js("sampleBook.defaultView.medalCatalog.slice(9,11).map(m=>m.title).join()==='北地山河,白山黑水'")
        assert js("sampleBook.querySelectorAll('.site').length===2&&!sampleBook.querySelector('[data-light]')")
        js("sampleBook.getElementById('flip').click()")
        assert js("sampleBook.getElementById('flip').getAttribute('aria-pressed')==='true'")
        js("sampleBook.querySelector('.site .mark').click();sampleBook.querySelector('.ask .solid').click()")
        wait(lambda: js("sampleBook.querySelector('.condition span').textContent==='1 / 2'"))
        js("sampleBook.querySelector('.site .mark').click();sampleBook.querySelector('.ask .solid').click()")
        wait(lambda: js("sampleBook.querySelector('.condition span').textContent==='0 / 2'"))
        js("document.getElementById('navMap').click()")
        wait(lambda: js("document.getElementById('medalPanel').hidden"))
        js("document.getElementById('home').click();map.draw()")
        assert js("!!document.querySelector('#yearFilter option[value=\"2025\"]') && !!window.M5Regions")
        assert js("!document.querySelector('#journeyShow,#time,#bearing,#play')")
        js("document.getElementById('quiet').click();map.draw()")
        assert js("map.quiet && !map.pins.length && !document.getElementById('quietHead').hidden")
        js("document.getElementById('quietExit').click();map.draw()")
        assert js("!map.quiet && document.getElementById('quietHead').hidden")
        js("document.getElementById('navAlbums').click()")
        wait(lambda: js("!!document.querySelector('#m4Album[open] [data-book]')"))
        js("document.querySelector('#m4Album [data-book]').click()")
        wait(lambda: js("!!document.querySelector('#m4Album[open] [data-shot]')"))
        js("document.querySelector('#m4Album [data-shot]').click()")
        wait(lambda: js("!!document.querySelector('#m4Viewer[open]')"))
        # Use a synthetic library to test capture-time corrections through the bundled viewer, review
        # API and snapshot.
        js("""window.editBox=document.querySelector('#m4Viewer');
            editBox.querySelector('[data-v=classify]').click();
            editBox.querySelector('[data-field=time]').click()""")
        wait(lambda: js("!!editBox.querySelector('.v-form [name=date]')"))
        js("""const input=editBox.querySelector('.v-form [name=clock]');
            input.value='14:22:36';input.dispatchEvent(new Event('input',{bubbles:true}));
            editBox.querySelector('[data-v=confirmClassify]').click()""")
        wait(lambda: js("editBox.querySelector('.v-task').hidden && editBox.querySelector('.v-detail').textContent.includes('14:22:36')"))
        assert js("source.photos.filter(p=>p.timeOverride && p.originalTaken && p.confirmedTime.endsWith('T14:22:36')).length===1")
        js("""editBox.querySelector('[data-v=classify]').click();
            editBox.querySelector('[data-field=time]').click()""")
        wait(lambda: js("!!editBox.querySelector('.v-revert input')"))
        js("""editBox.querySelector('.v-revert input').click();editBox.querySelector('[data-v=confirmClassify]').click()""")
        wait(lambda: js("editBox.querySelector('.v-task').hidden && source.photos.every(p=>!p.timeOverride)"))
        _smoke_storage(library)
        # Decode a generated image in a child process and load local models from the frozen
        # application.
        from PIL import Image
        sample = library.home.parent.parent / '本地合成图.png'
        Image.effect_noise((480, 360), 42).convert('RGB').save(sample)
        assert library.call('import', {'paths': [str(sample)]})['ok']
        wait(lambda: not library.backend.thread.is_alive())
        assert library.backend.model is not None
        assert library.call('status', {})['counts']['all'] == 6
        done.set()
    except Exception:
        if sys.stderr:
            import traceback
            traceback.print_exc()
    finally:
        window.destroy()


def run(code, root, private, smoke=False):
    import geo
    import webview
    from m3.backend import Backend
    geo._DATA = root / "geo"
    geo._index.cache_clear()
    webview.settings.update(ALLOW_FILE_URLS=False, ALLOW_DOWNLOADS=False,
                            OPEN_EXTERNAL_LINKS_IN_BROWSER=False)
    logging.getLogger("pywebview").setLevel(logging.CRITICAL)
    if smoke:
        synthetic(private)
    html = local_page(code / "m3" / "ui")
    with closing(Backend(private)) as backend, closing(EmbeddedLibrary(root, private, smoke)) as library:
        window = webview.create_window(
            TITLE, html=html, width=1320, height=860, min_size=(960, 640),
            maximized=not smoke, hidden=smoke, focus=not smoke, background_color="#0f1820")
        connect(window, backend, root, smoke, library)
        if not smoke:
            library.storage.start()
            webview.start(gui="edgechromium", private_mode=True, http_server=False)
            return 0
        done = threading.Event()
        watchdog = threading.Timer(140, lambda: os._exit(5))
        watchdog.daemon = True
        watchdog.start()
        try:
            webview.start(check_window, (window, done, library), gui="edgechromium",
                          private_mode=True, http_server=False)
        finally:
            watchdog.cancel()
        return 0 if done.is_set() else 4


def _return_from_journeys():
    app=Path(sys.executable).resolve()
    with _launch_lock:
        if not focus(TITLE, app):
            _start_local(app)
    return dict(ok=True)


def main():
    if '--setup-transfer' in sys.argv[1:]:
        from m7.setup_entry import entry
        return entry(sys.argv[1:])
    if getattr(sys, 'frozen', False) and Path(sys.executable).parent.name.startswith('山河拾光-v'):
        from m7.setup_entry import installed
        if not installed(Path(sys.executable).resolve().parents[2]):
            ctypes.windll.user32.MessageBoxW(None, '安装未完成或图库缺失。请检查安装目录及备份，未创建空图库。', TITLE, 16)
            return 2
    if '--journeys' in sys.argv[1:]:
        import journeys
        return journeys.main(_return_from_journeys if getattr(sys, 'frozen', False) else None)
    code, root = paths()
    if "--smoke" in sys.argv[1:]:
        with TemporaryDirectory(prefix="shanhe-map-", ignore_cleanup_errors=True) as tmp:
            return run(code, root, Path(tmp) / ".private", smoke=True)
    kernel = ctypes.WinDLL("kernel32", use_last_error=True)
    kernel.CreateMutexW.restype = ctypes.c_void_p
    handle = kernel.CreateMutexW(None, False, "Local\\ShanheAtlas")
    if not handle:
        return 1
    try:
        if ctypes.get_last_error() == 183:
            focus(TITLE)
            return 0
        from m7.switch import apply_pending
        alert = ctypes.windll.user32.MessageBoxW
        try:
            result = apply_pending(root / ".private", lambda text: alert(
                None, text, "山河拾光 · 切换图库", 0x124) == 6)
        except ValueError as exc:
            alert(None, str(exc), TITLE, 16)
            return 2
        if result:
            alert(None, result, TITLE, 64)
        return run(code, root, root / ".private")
    except Exception:
        ctypes.windll.user32.MessageBoxW(None, "请检查项目目录、底图、数据目录和 WebView2。", TITLE, 16)
        return 2
    finally:
        kernel.CloseHandle(ctypes.c_void_p(handle))


if __name__ == "__main__":
    multiprocessing.freeze_support()
    raise SystemExit(main())
````

</details>

<details>
<summary><code>desktop.py</code></summary>

````python
"""Windows host for the M1 library. Serve only static pages supplied by the local application."""
from __future__ import annotations

import ctypes
import json
import multiprocessing as mp
import os
from pathlib import Path
import re
import secrets
import sys
from tempfile import TemporaryDirectory
import threading
import time


TITLE = '山河拾光'
IMAGE_TYPES = ('照片 (*.jpg;*.jpeg;*.heic;*.heif;*.png;*.webp;*.tif;*.tiff;*.livp;*.bmp;*.gif;*.avif)',)
DROP_JS = """
document.addEventListener('dragover', e=>e.preventDefault(),true);
document.addEventListener('drop', e=>{
  e.preventDefault();
  if (document.getElementById('reviewHub')?.hidden && e.isTrusted && e.dataTransfer?.files?.length)
    chrome.webview.postMessageWithAdditionalObjects('FilesDropped',e.dataTransfer.files);
},true);
document.addEventListener('click',e=>{
  if (e.target.closest?.('a[href]')) e.preventDefault()
},true);
"""


def locations():
    if getattr(sys, 'frozen', False):
        code = Path(sys._MEIPASS)
        parent = Path(sys.executable).parent
        # Builds in one project share a library. A standalone copy keeps data in its own directory.
        if parent.parent.name == 'dist' and (parent.parent.parent / 'AGENTS.md').is_file():
            parent = parent.parent.parent
    else:
        code = parent = Path(__file__).resolve().parent
    return code, parent / '.private' / 'm1'


def review_assets(ui):
    """Share one manual review template between the standalone library and the main window."""
    review = ui.parents[1] / 'review_ui'
    markup = (review / 'index.html').read_text(encoding='utf-8')
    body = re.search(r'<body>\s*(.*?)\s*<script src="app.js"></script>\s*</body>', markup, re.S)
    if not body or '<script' in body[1]:
        raise ValueError('请检查人工复核模板')
    css = (review / 'style.css').read_text(encoding='utf-8') + (review / 'theme.css').read_text(encoding='utf-8')
    return (f'<template id="reviewTemplate"><style>{css}</style>{body[1]}</template>',
            (review / 'app.js').read_text(encoding='utf-8'))


def library_assets(ui, nonce):
    """Load the tab lazily and isolate duplicate control names and styles in a shadow root."""
    markup = (ui / 'index.html').read_text(encoding='utf-8')
    body = re.search(r'<body>\s*(.*?)\s*<script src="app.js"></script>\s*</body>', markup, re.S)
    if not body or '<script' in body[1]:
        raise ValueError('请检查照片库模板')
    template, review_script = review_assets(ui)
    css = (ui / 'style.css').read_text(encoding='utf-8') + (ui.parents[1]/'review_ui/theme.css').read_text(encoding='utf8')
    css = re.sub(r':root|\bhtml\b|\bbody\b', '#libraryPage', css)
    script = (ui / 'app.js').read_text(encoding='utf-8')
    return (f'<template id="libraryTemplate"><style>{css}\n#libraryPage .brand{{display:none}}'
            f'#libraryPage #rail{{padding-top:18px}}</style><div id="libraryPage">{body[1]}'
            f'{template}</div></template><script nonce="{nonce}">{review_script}\n</script>'
            f'<script nonce="{nonce}">{script}\n</script>')


def local_html(ui):
    text = (ui / 'index.html').read_text(encoding='utf-8')
    nonce = secrets.token_hex(20)
    policy = ("default-src 'none'; img-src data:; style-src 'unsafe-inline'; "
              f"script-src 'nonce-{nonce}' 'unsafe-eval'; "
              "object-src 'none'; base-uri 'none'; form-action 'none'; frame-src 'none'")
    tag = f'<meta http-equiv="Content-Security-Policy" content="{policy}">'
    # Load the page in memory via WebView2 NavigateToString. Block network and unrelated local files.
    text = re.sub(r'(?i)<meta\b[^>]*?content-security-policy[^>]*?>', '', text)
    text = text.replace('<head>', '<head>'+tag, 1)
    if tag not in text:
        raise ValueError('缺少界面头部')
    def resource(name):
        return (ui / name).read_text(encoding='utf-8')
    # Both views share local assets. Defer the review template until first use.
    # Scope queries to each view so controls with identical names stay separate.
    template, script = review_assets(ui)
    embedded = template + f'<script nonce="{nonce}">{script}</script>'
    text, styles = re.subn(r'<link\b[^>]*href=["\'](?:\./)?style\.css["\'][^>]*>',
                           lambda _: '<style>'+resource('style.css')+(ui.parents[1]/'review_ui/theme.css').read_text(encoding='utf8')+'</style>', text)
    text, scripts = re.subn(r'<script\b[^>]*src=["\'](?:\./)?app\.js["\'][^>]*>\s*</script>',
                            lambda _: embedded+f'<script nonce="{nonce}">'+DROP_JS+resource('app.js')+'</script>', text)
    if (styles, scripts) != (1, 1):
        raise ValueError('请检查本地资源路径')
    return text


def error(message):
    return {'ok': False, 'error': message}


def _options(args):
    """Require an explicit flag for this launch. Ignore unknown options for tasks and tray mode."""
    args = list(args)
    tray = '--tray' in args
    if tray:
        args.remove('--tray')
    if not args:
        return tray, None
    if len(args) == 2 and args[0] == '--resume-incoming' and re.fullmatch('[1-9][0-9]{0,15}', args[1]):
        return tray, int(args[1])
    return False, None


def _receiving(backend):
    """Check whether the batch still needs automatic intake without calling status, which may trigger a
    scan."""
    from m1.library import key
    with backend.lock:
        if backend.closed or backend.exit_watch.is_set() or backend.stop.is_set():
            return False
        last = backend.db.execute('SELECT state FROM jobs ORDER BY id DESC LIMIT 1').fetchone()
        if last and last[0] == '已暂停':
            return False
        cfg = backend.lib.config()
        batch = json.loads(cfg.get('incoming', 'null'))
        row = backend.db.execute("SELECT id,root FROM sources WHERE kind='cloud' AND state!='离线'").fetchone()
        if not row or not batch or cfg.get('watch_' + str(row[0])) != '1':
            return False
        path = Path(row[1]) / batch['folder']
        if path.parent != Path(row[1]) or path.name in ('.', '..'):
            return False
        prefix = key(str(path)) + os.sep
        count = backend.db.execute("""SELECT count(*) FROM locations WHERE sid=? AND
                                  substr(locator,1,?)=? AND state='可用'""",
                                   (row[0], len(prefix), prefix)).fetchone()[0]
        return count < int(batch['expected'])


class _Tray:
    """Manage the notification icon on the WinForms UI thread and keep the window on the taskbar."""
    def __init__(self, form, backend, forms):
        self.form, self.backend, self.forms = form, backend, forms
        self.exiting = False
        self.restore_state = forms.FormWindowState.Normal
        self.icon = forms.NotifyIcon()
        self.menu = forms.ContextMenuStrip()
        self.icon.Icon = form.Icon
        self.icon.Text = '山河拾光 · 双击显示照片库'
        self.icon.ContextMenuStrip = self.menu
        self.menu.Items.Add('显示照片库').Click += self.show
        self.menu.Items.Add('退出并暂停').Click += self.quit
        self.icon.DoubleClick += self.show
        self.icon.Visible = True
        form.FormClosed += self.dispose
        form.FormClosing += self.closing

    def show(self, *_):
        if self.form.WindowState == self.forms.FormWindowState.Minimized:
            self.form.WindowState = self.restore_state
        self.form.Activate()

    def quit(self, *_):
        self.exiting = True
        # Backend.close stops timers and saves progress after the message loop exits.
        self.form.Close()

    def closing(self, sender, args):
        if self.exiting or args.Cancel or args.CloseReason != self.forms.CloseReason.UserClosing:
            return
        try:
            if not self.icon.Visible or not _receiving(self.backend):
                return
            if sender.WindowState != self.forms.FormWindowState.Minimized:
                self.restore_state = sender.WindowState
                sender.WindowState = self.forms.FormWindowState.Minimized
            args.Cancel = True
            self.icon.ShowBalloonTip(4000, '山河拾光 · 照片库已最小化',
                                     '网盘照片仍在自动接收、精选和去重。右键托盘图标可退出并暂停。',
                                     self.forms.ToolTipIcon.Info)
        except Exception:
            # Allow closing when status is unavailable. The taskbar can restore the window if
            # notifications fail.
            return

    def dispose(self, *_):
        self.icon.Visible = False
        self.icon.Dispose()
        self.menu.Dispose()


def library_bridge(window, backend, smoke, ready, classifier=None):
    """Accept paths only from native file pickers and WebView2 file objects."""
    gate = threading.Lock()

    def submit(paths):
        if not paths:
            return {'ok': True, 'cancelled': True}
        return backend.call('import', {'paths': list(paths)})

    def call(action, payload=None):
        if not ready.is_set():
            return error('桌面组件正在加载，请稍后重试')
        payload = {} if payload is None else payload
        if not isinstance(action, str) or not isinstance(payload, dict):
            return error('调用参数不正确')
        if action in ('import', 'relink') or 'paths' in payload:
            return error('请使用文件选择器或拖入照片')
        try:
            storage_folder = action == 'storage' and (payload == {'op': 'choose'} or
                (payload.get('op') == 'start' and payload.get('confirm') is True
                 and payload.get('mode') in ('restore', 'migration')))
            reference = action == 'friendRefs'
            if reference and (payload or not getattr(getattr(backend, 'backend', None), 'friend', False)):
                return error('请在亲友版照片库中选择本人参考照。')
            if not reference and action != 'choose' and not storage_folder:
                result = backend.call(action, payload)
                if (not smoke and classifier and result.get('ok') and action == 'review'
                        and payload.get('action') == 'list' and payload.get('payload',{}).get('view') == 'theme'):
                    classifier.wake.set()
                return result
            kind = 'files' if reference else 'folder' if storage_folder else payload.get('kind')
            if kind not in ('files', 'folder', 'relink') or smoke:
                return error('请选择照片或文件夹')
            if not gate.acquire(blocking=False):
                return error('请先完成当前选择')
            try:
                paths = None

                def choose():
                    import webview
                    nonlocal paths
                    if kind == 'files':
                        paths = window.create_file_dialog(webview.FileDialog.OPEN,
                                                          allow_multiple=True, file_types=IMAGE_TYPES)
                    else:
                        paths = window.create_file_dialog(webview.FileDialog.FOLDER)

                # pywebview callbacks run in the background. Host native dialogs on the window's STA
                # thread.
                if window.native.InvokeRequired:
                    from System import Action
                    window.native.Invoke(Action(choose))
                else:
                    choose()
                if reference:
                    if not paths:
                        return {'ok': True, 'cancelled': True}
                    return backend.call('friendRefs', {'paths': list(paths)})
                if storage_folder:
                    if not paths:
                        return backend.call("storage", {"op": "status"})
                    if not getattr(backend, "storage", None) or getattr(backend, "backend", True) is None:
                        return error("请先打开照片库。")
                    return backend.storage.call(payload, chosen=Path(paths[0]))
                if kind == 'relink' and paths:
                    return backend.call('relink', {'source': int(payload['source']),
                                                   'paths': [str(paths[0])]})
                return submit(paths)
            finally:
                gate.release()
        except Exception:
            return error('操作未完成，请检查来源连接和本地空间')

    def drop(paths):
        try:
            result = submit(paths) if paths else error('无法识别拖入项目，请用选择按钮导入')
        except Exception:
            result = error('未能导入拖入的文件')
        if ready.is_set():
            window.run_js('window.onNativeDrop?.('+json.dumps(result, ensure_ascii=True)+')')

    def receive(_, event):
        if (not smoke and ready.is_set() and
                event.get_WebMessageAsJson() == '"FilesDropped"'):
            objs = event.get_AdditionalObjects()
            paths = [str(o.Path) for o in (objs or []) if 'CoreWebView2File' in str(type(o))]
            threading.Thread(target=drop, args=(paths,), daemon=True).start()

    return call, receive


def _attach(window, backend, smoke, ready):
    classifier = None
    if not smoke:
        from atlas import LandscapeWorker
        classifier = LandscapeWorker(backend.home.parent.parent)
        classifier.watch(backend)
    call, receive = library_bridge(window, backend, smoke, ready, classifier)

    def before_show():
        # Block navigation through the pinned WinForms WebView2 handle before the page can call the
        # bridge.
        control = window.native.webview

        # NavigateToString starts with inline data:text/html and reports about:blank after loading.
        initial = True

        def stop_navigation(_, event):
            nonlocal initial
            if initial and str(event.Uri).startswith('data:text/html;charset=utf-8;base64,'):
                initial = False
                return
            event.Cancel = True

        def init(sender, event):
            if not event.IsSuccess:
                return
            core = sender.CoreWebView2

            def offline(_, request):
                if not str(request.Request.Uri).startswith(('data:', 'about:blank')):
                    request.Response = core.Environment.CreateWebResourceResponse(
                        None, 403, 'Offline', '')

            core.WebResourceRequested += offline
            control.WebMessageReceived += receive
            ready.set()

        control.NavigationStarting += stop_navigation
        control.CoreWebView2InitializationCompleted += init

    window.expose(call)
    window.events.before_show += before_show
    window.events.closed += ready.clear


def _smoke(window, backend, data, completed):
    """Check process communication, synthetic imports, navigation and preview controls in a temporary
    library."""
    from PIL import Image
    deadline = time.monotonic() + 65
    def wait(predicate):
        while time.monotonic() < deadline:
            if predicate():
                return
            time.sleep(.2)
        raise TimeoutError('自测超时')

    def js(expression):
        return window.evaluate_js(expression)

    def click(selector):
        return js('(()=>{const e=document.querySelector('+json.dumps(selector)+');'
                  'if(!e)return false; e.click(); return true})()')

    def review(selector, expression='!!e'):
        return js('(()=>{const e=document.getElementById("reviewHub").shadowRoot.querySelector('
                  +json.dumps(selector)+'); return '+expression+'})()')
    try:
        wait(lambda: window.events.loaded.is_set())
        wait(lambda: js("document.body.dataset.ready==='true'"))
        assert js("typeof window.pywebview.api.call==='function'")
        assert js("location.href==='about:blank'")
        assert js("!document.querySelector('script[src],link[rel=stylesheet]')")
        assert js("typeof chrome.webview.postMessageWithAdditionalObjects==='function'")
        assert js("typeof window.onNativeDrop==='function'")
        js("window.onNativeDrop({ok:true,cancelled:true})")
        assert click('#settings')
        js("document.querySelector('#preferences')?.close()")
        png = data.parent / '山河自测.png'
        Image.effect_noise((420, 300), 40).convert('RGB').save(png)
        assert backend.call('import', {'paths':[str(png)]}).get('ok')
        wait(lambda: backend.call('status', {}).get('counts', {}).get('all') == 1)
        assert click('#import')
        wait(lambda: js("!!document.querySelector('[data-batch]')"))
        assert click('#history summary')
        assert click('[data-batch]')
        wait(lambda: js("document.querySelector('#viewTitle').textContent==='本批新增'"))
        wait(lambda: js("!!document.querySelector('[data-photo]')"))
        assert click('[data-photo]')
        wait(lambda: js("!!document.querySelector('#viewer')?.getClientRects().length"))
        wait(lambda: js("!!document.querySelector('#viewer [data-quick=me]:enabled')"))
        assert click('#viewFav')
        wait(lambda: backend.call('status', {})['counts']['favorites']==1)
        wait(lambda: js("!!document.querySelector('#viewer [data-quick=me]:enabled') && document.querySelector('#viewFav').getAttribute('aria-pressed')==='true'"))
        assert click('#closeViewer')
        wait(lambda: js("!document.querySelector('#viewer').open"))
        # Exercise restore through the full backend dispatcher with synthetic data and no personal
        # models.
        from m1.curation import install
        import m1.scenic, m1.personal, m1.regions, m1.triprule
        assert Path(m1.scenic.__file__).with_suffix('.py').is_file()
        with backend.lock:
            with backend.db:
                backend.db.execute("UPDATE locations SET sid=(SELECT id FROM sources WHERE kind='phone')")
                backend.db.execute("UPDATE photos SET ai=?,taken='2016-05-04T10:00:00'",
                                   (json.dumps(dict(people=1,faces=1)),))
            row = backend.db.execute('SELECT id,hash,version,ai FROM photos LIMIT 1').fetchone()
            install(backend.db,[(*row,'待确认','分区复检，合成测试',0,None)])
            backend.lib.touch()
        assert backend.call('status')['curation']['active']
        assert js("!document.querySelector('#reviewHub').shadowRoot && !document.querySelector('iframe')")
        assert click('#openReview')
        wait(lambda: js("document.getElementById('reviewHub').dataset.ready==='true'"))
        assert review('nav', "Array.from(e.querySelectorAll('[data-view]'),b=>b.dataset.view).join(',')==='portrait,landscape,place,time,theme,done'")
        assert not review('#backViewFilter, #old')
        assert review('select#year') and review('select#source') and review('input#search')
        assert js("document.getElementById('libraryMain').hidden && document.getElementById('reviewHub').clientWidth>500")
        assert review('#gallery [data-photo]', '!!e && e.clientWidth>0 && (e.click(),true)')
        wait(lambda: review('#viewer[open] [data-choice=me]:enabled'))
        review('#viewer [data-choice=me]', '(e.click(),true)')
        wait(lambda: review('#undo:enabled') and js("document.getElementById('count-picks_portrait').textContent==='1'"))
        review('#exitReview', '(e.click(),true)')
        wait(lambda: js("document.getElementById('reviewHub').hidden && document.getElementById('viewTitle').textContent==='本批新增'"))
        assert js("Array.from(document.querySelectorAll('#nav h3'),n=>n.textContent).join(',')==='旅行精选,我的相册'")
        assert js("Array.from(document.querySelectorAll('#nav button span'),n=>n.textContent).join(',')==='单人照,风景照,我的收藏,全部照片,最近取消收录,人工复核'")
        assert click('#nav [data-category=portrait]')
        assert js("!document.querySelector('#dailyMode,#filterSource') && !!document.querySelector('#sort')")
        wait(lambda: js("document.querySelector('#nav [data-category=portrait]').getAttribute('aria-current')==='page' && "
                        "document.getElementById('gallery').getAttribute('aria-busy')==='false' && !!document.querySelector('#gallery [data-photo]')"))
        assert click('#gallery [data-photo]')
        wait(lambda: js("!!document.querySelector('#viewer[open] #reviewPhoto')"))
        assert click('#reviewPhoto')
        wait(lambda: review('#viewer[open][data-single] [data-choice=me]:enabled'))
        assert review('#viewer #back','(e.click(),true)')
        wait(lambda: js("document.getElementById('reviewHub').hidden && document.querySelector('#viewTitle').textContent==='单人照'"))
        assert click('#nav [data-category=landscape]')
        wait(lambda: js("document.getElementById('gallery').getAttribute('aria-busy')==='false' && !document.querySelector('#gallery [data-photo]')"))
        assert click('#nav [data-view=favorites]')
        wait(lambda: js("!document.querySelector('#dailyMode,#filterSource') && !!document.querySelector('#gallery [data-photo]')"))
        assert js("!document.querySelector('#duplicateModes,#nav [data-view=exact]')")
        assert click('#openTrash')
        wait(lambda: js("document.getElementById('emptyTitle').textContent==='回收站是空的'"))
        assert click('#openReview')
        wait(lambda: js("document.getElementById('reviewHub').dataset.ready==='true'") and review('#undo:enabled'))
        review('#undo', '(e.click(),true)')
        assert review('#confirm[open] #accept', '!!e && (e.click(),true)')
        wait(lambda: review('#gallery [data-photo]') and js("document.getElementById('count-picks_portrait').textContent==='0'"))
        wait(lambda: review('#exitReview:enabled'))
        assert click('#nav [data-view=all]')
        wait(lambda: js("document.getElementById('reviewHub').hidden && document.getElementById('viewTitle').textContent==='全部照片'"))
        assert js("!document.getElementById('allCategory').hidden")
        wait(lambda: js("!!document.querySelector('#gallery[aria-busy=false] [data-photo]')"))
        assert click('#gallery [data-photo]')
        wait(lambda: js("!!document.querySelector('#viewer[open] #movePhoto:enabled:not([hidden])')"))
        assert click('#movePhoto')
        wait(lambda: js("!!document.querySelector('#confirm[open] #accept')"))
        assert click('#accept')
        wait(lambda: js("document.getElementById('trashCount').textContent==='1' && !document.getElementById('libraryMain').inert"))
        assert png.exists() and backend.call('status')['counts']['all']==0
        assert click('#openTrash')
        wait(lambda: js("!!document.querySelector('#gallery[aria-busy=false] [data-photo]')"))
        assert click('#gallery [data-photo]')
        wait(lambda: js("!!document.querySelector('#viewer[open] #restorePhoto:enabled:not([hidden])')"))
        assert js("document.getElementById('quickBar').hidden && !document.getElementById('note')")
        assert click('#restorePhoto')
        wait(lambda: js("document.getElementById('trashCount').textContent==='0' && !document.getElementById('libraryMain').inert"))
        assert png.exists() and backend.call('status')['counts']['all']==1
        assert click('#nav [data-view=all]')
        assert backend.call('curate',{'mode':'undo'})['ok']
        wait(lambda: not backend.call('status')['curation']['running'])
        assert not backend.call('status')['curation']['active']
        assert backend.call('status')['counts']['favorites']==1
        # Switch the same executable to the fixed rules, then process a newly added image
        # automatically.
        with backend.lock,backend.db:
            backend.db.execute("UPDATE photos SET ai=?,meta=?",
                (json.dumps(dict(people=1,subjects=1,faces=1,bodies=1,label='单人照',scene='风景照')),
                 json.dumps(dict(front_lens=True))))
        m1.triprule.run(data, data.parent/'.models', None)
        assert backend.call('status')['curation']['framing']
        assert backend.call('review',{'action':'list','payload':{'view':'portrait'}})['total']==0
        another=data.parent/'本机新增.png'
        Image.new('RGB',(440,340),'white').save(another)
        assert backend.call('import',{'paths':[str(another)]})['ok']
        wait(lambda: not backend.thread.is_alive())
        result=backend.call('status')
        assert result['counts']['all']==2 and not result['curation']['pending']
        assert '增量精选完成' in result['curation']['notice']
        assert backend.call('review',{'action':'list','payload':{'view':'all','source':'local'}})['total']==1
        completed.set()
    except Exception:
        if sys.stderr:
            import traceback
            traceback.print_exc()
    finally:
        window.destroy()


def launch(code, data, smoke=False):
    import webview
    import geo
    from m1.backend import Backend
    import logging
    # Read region tables from local data. Keep restricted map layers out of the bundle.
    geo._DATA = (locations()[1] if smoke else data).parent.parent / 'geo'
    geo._index.cache_clear()
    logging.getLogger('pywebview').setLevel(logging.CRITICAL)
    webview.settings.update(ALLOW_FILE_URLS=False, ALLOW_DOWNLOADS=False,
                            OPEN_EXTERNAL_LINKS_IN_BROWSER=False)
    data.mkdir(parents=True, exist_ok=True)
    html = local_html(code / 'm1' / 'ui')
    from m7.service import Storage
    backend = Backend(code, data)
    backend.storage = Storage(data.parent, backend.storage_idle)
    try:
        ready = threading.Event()
        finished = threading.Event()
        window = webview.create_window(
            TITLE, html=html, background_color='#0d171f', width=1240, height=800,
            min_size=(880, 580), maximized=not smoke, hidden=smoke, text_select=True)
        _attach(window, backend, smoke, ready)
        if smoke:
            watchdog = threading.Timer(85, lambda: os._exit(5))
            watchdog.daemon = True
            watchdog.start()
            webview.start(_smoke, (window, backend, data, finished), gui='edgechromium',
                          private_mode=True, http_server=False)
            watchdog.cancel()
            return 0 if finished.is_set() else 4
        tray, resume = _options(sys.argv[1:])
        if tray:
            def install_tray():
                from System.Windows import Forms
                _Tray(window.native, backend, Forms)
            window.events.before_show += install_tray
        if resume is not None:
            backend.resume_incoming(resume)
        backend.storage.start()
        backend.start_watcher()
        webview.start(gui='edgechromium', private_mode=True, http_server=False)
        return 0
    finally:
        backend.close()


def main():
    code, data = locations()
    if '--smoke' in sys.argv[1:]:
        with TemporaryDirectory(prefix='shanhe-test-', ignore_cleanup_errors=True) as tmp:
            return launch(code, Path(tmp) / 'm1', True)
    # Allow one foreground writer per user session. freeze_support handles workers first.
    kernel = ctypes.WinDLL('kernel32', use_last_error=True)
    kernel.CreateMutexW.restype = ctypes.c_void_p
    handle = kernel.CreateMutexW(None, False, 'Local\\ShanheShiguangM1')
    if not handle or ctypes.get_last_error() == 183:
        ctypes.windll.user32.MessageBoxW(None, '山河拾光已在运行，请切换到现有窗口。', TITLE, 64)
        return 1
    try:
        return launch(code, data)
    except Exception:
        if sys.stderr:
            import traceback
            traceback.print_exc()
        ctypes.windll.user32.MessageBoxW(
            None, '启动失败，请检查程序目录是否完整、数据目录是否可写，以及 WebView2 是否可用。', TITLE, 16)
        return 2
    finally:
        kernel.CloseHandle(ctypes.c_void_p(handle))


if __name__ == '__main__':
    mp.freeze_support()
    raise SystemExit(main())
````

</details>

<details>
<summary><code>journeys.py</code></summary>

````python
"""Places and trips for Shanhe Shiguang. Runs alongside the standalone M1 library."""
from __future__ import annotations
import ctypes
import json
import os
from pathlib import Path
import re
import secrets
import sys
import tempfile
import threading
import time

TITLE='山河拾光 · 行程与地点'


def paths():
    if getattr(sys,'frozen',False):
        code=Path(sys._MEIPASS)
        install=Path(sys.executable).resolve().parent
        candidate=install.parent.parent
        if install.parent.name=='dist' and ((candidate/'AGENTS.md').is_file() or (candidate/'.shanhe-install-v1').is_file()):
            return code,candidate
        return code,install
    base=Path(__file__).resolve().parent
    return base,base


def local_page(ui):
    nonce=secrets.token_hex(20)
    policy=("default-src 'none'; img-src data:; style-src 'unsafe-inline'; "
            f"script-src 'nonce-{nonce}' 'unsafe-eval'; base-uri 'none'; "
            "object-src 'none'; form-action 'none'; frame-src 'none'")
    page=(ui/'index.html').read_text(encoding='utf8')
    tag=f'<meta http-equiv="Content-Security-Policy" content="{policy}">'
    page=re.sub(r'(?i)<meta\b[^>]*?content-security-policy[^>]*?>','',page)
    page=page.replace('<head>','<head>'+tag,1)
    page,styles=re.subn(r'<link\b[^>]*href=["\'](?:\./)?style\.css["\'][^>]*>',
        lambda _:'<style>'+(ui/'style.css').read_text(encoding='utf8')+'</style>',page)
    page,scripts=re.subn(r'<script\b[^>]*src=["\'](?:\./)?app\.js["\'][^>]*>\s*</script>',
        lambda _:f'<script nonce="{nonce}">'+(ui/'app.js').read_text(encoding='utf8')+'</script>',page)
    if (styles,scripts)!=(1,1) or tag not in page:
        raise ValueError('缺少窗口组件')
    return page


def show_library(root):
    # Focus only the library window with the expected title. Reject UI-supplied paths and commands.
    user=ctypes.windll.user32
    user.FindWindowW.restype=ctypes.c_void_p
    handle=user.FindWindowW(None,'山河拾光')
    if handle:
        window=ctypes.c_void_p(handle)
        if user.IsIconic(window):
            user.ShowWindow(window,9)
        user.SetForegroundWindow(window)
        return dict(ok=True)
    app=root/'dist'/'山河拾光'/'山河拾光.exe'
    if not app.is_file() or app.is_symlink() or app.resolve()!=app:
        return dict(ok=False,error='请在原项目目录打开 M1 照片库。')
    os.startfile(str(app))
    return dict(ok=True)


def connect(window,backend,root,smoke,return_to_map=None):
    ready=threading.Event()
    def call(action,payload=None):
        if not ready.is_set():
            return dict(ok=False,error='请稍候，窗口正在初始化。')
        if action=='library':
            if smoke:
                return dict(ok=False,error='自测窗口不打开个人照片库。')
            try:
                return return_to_map() if return_to_map else show_library(root)
            except OSError:
                return dict(ok=False,error='请检查照片库程序是否完整。')
        if action=='handoff':
            from m2.handoff import receive
            return dict(ok=True,openCandidate='' if smoke else receive(root))
        result=backend.call(action,payload)
        if action=='overview' and not smoke and result.get('ok'):
            from m2.handoff import receive
            result['openCandidate']=receive(root)
        return result

    def before_show():
        browser=window.native.webview
        initial=True
        def navigate(_,event):
            nonlocal initial
            if initial and str(event.Uri).startswith('data:text/html;charset=utf-8;base64,'):
                initial=False
            else:
                event.Cancel=True
        def initialize(sender,event):
            if not event.IsSuccess:
                return
            core=sender.CoreWebView2
            def offline(_,request):
                if not str(request.Request.Uri).startswith(('data:','about:blank')):
                    request.Response=core.Environment.CreateWebResourceResponse(None,403,'Offline','')
            core.WebResourceRequested+=offline
            ready.set()
        browser.NavigationStarting+=navigate
        browser.CoreWebView2InitializationCompleted+=initialize
    window.expose(call)
    window.events.before_show+=before_show
    window.events.closed+=ready.clear


def synthetic(base):
    """Keep --smoke fixtures in a temporary library, separate from user data."""
    from contextlib import closing
    import sqlite3
    import hashlib
    folder=base/'m1'
    (folder/'thumbs').mkdir(parents=True)
    with closing(sqlite3.connect(folder/'travel.sqlite3')) as db,db:
        db.execute('CREATE TABLE library(id,hash,taken,kind,score,selected,meta)')
        db.execute('CREATE TABLE locations(id,pid,path)')
        for i in range(1,5):
            digest=hashlib.sha256(str(i).encode()).hexdigest()
            db.execute('INSERT INTO library VALUES(?,?,?,?,?,?,?)',(i,digest,
                      f'2024-10-01T10:0{i}:00' if i<4 else '','风景照',80+i,1,
                      json.dumps(dict(gps=[116.39,39.915]) if i<4 else {})))
        db.execute("INSERT INTO locations VALUES (1,4,'IMG_20241007_100701.jpg')")
        # Create metadata only. The window must open even when thumbnails are missing.


def check_window(window,backend,done):
    deadline=time.monotonic()+65
    js=window.evaluate_js
    def wait(predicate):
        while time.monotonic()<deadline:
            if predicate():
                return
            time.sleep(.15)
        raise TimeoutError()
    def click(selector):
        return js('(()=>{const e=document.querySelector('+json.dumps(selector)+');'
                  'if(!e)return false;e.click();return true})()')
    try:
        wait(lambda:window.events.loaded.is_set())
        wait(lambda:js("document.body.dataset.ready==='true'"))
        assert js("location.href==='about:blank'&&!document.querySelector('script[src],link[rel=stylesheet]')")
        assert backend.call('overview')['counts']['all']==4
        assert list(backend.file_days.values())==['2024-10-07']
        from m2.handoff import receive,send
        # Check that the standalone bundle includes path validation and date helpers using a temporary
        # directory.
        temporary=backend.store.home.parent
        (temporary/'.private').mkdir()
        key='auto-'+'1'*24
        send(temporary,key)
        assert receive(temporary)==key and receive(temporary)==''
        assert click('#nav [data-view="places"]')
        wait(lambda:js("!!document.querySelector('#placeView')"))
        assert click('#nav [data-view="trips"]')
        assert click('#newTrip')
        wait(lambda:js("!!document.querySelector('#tripForm')?.getClientRects().length"))
        js("""(()=>{const input=(k,value)=>{
            const el=document.getElementById(k);el.value=value;el.dispatchEvent(new Event('change',{bubbles:true}))};
            input('province','北京市');input('manualWhen','2016')})()""")
        assert js("!document.querySelector('#start,#end')")
        assert click('#travelYes')
        assert js("document.getElementById('counted').checked")
        assert click('#saveTrip')
        wait(lambda:backend.call('overview',{'compact':True})['counts']['trips']==1)
        wait(lambda:js("!!document.querySelector('#editTrip')"))
        trip=backend.call('overview',{'compact':True})['trips'][0]
        assert trip['visitLabel']=='2016年' and trip['name']=='北京市'
        assert click('#nav [data-view="suggestions"]')
        wait(lambda:js("!!document.querySelector('[data-confirm]')"))
        assert click('[data-confirm]')
        wait(lambda:js("!!document.getElementById('travelYes')"))
        assert js("!document.getElementById('manualWhen') && !document.getElementById('start')")
        assert click('#travelYes')
        assert click('#saveTrip')
        wait(lambda:backend.call('overview',{'compact':True})['counts']['trips']==2)
        trip=next(t for t in backend.call('overview',{'compact':True})['trips'] if t['ids'])
        assert trip['visitLabel']=='2024年10月' and trip['visitSource']=='photo'
        wait(lambda:js("!!document.querySelector('#editTrip') && !document.querySelector('dialog[open]')"))
        assert click('#nav [data-view="stats"]')
        wait(lambda:js("!!document.querySelector('.metric')"))
        done.set()
    except Exception:
        if sys.stderr:
            import traceback
            traceback.print_exc()
    finally:
        window.destroy()


def run(code,root,private,smoke,return_to_map=None):
    import geo
    import logging
    import webview
    from m2.backend import Backend
    geo._DATA=root/'geo'
    geo._index.cache_clear()
    webview.settings.update(ALLOW_FILE_URLS=False,ALLOW_DOWNLOADS=False,OPEN_EXTERNAL_LINKS_IN_BROWSER=False)
    logging.getLogger('pywebview').setLevel(logging.CRITICAL)
    backend=Backend(private)
    try:
        html=local_page(code/'m2'/'ui')
        if return_to_map:
            html=html.replace('>照片库</button>', '>返回主程序</button>',1)
        window=webview.create_window(TITLE,html=html,width=1290,height=830,min_size=(960,640),
            hidden=smoke,background_color='#0d171f',text_select=True,maximized=not smoke)
        connect(window,backend,root,smoke,return_to_map)
        if smoke:
            done=threading.Event()
            timeout=threading.Timer(85,lambda:os._exit(5))
            timeout.daemon=True
            timeout.start()
            webview.start(check_window,(window,backend,done),gui='edgechromium',private_mode=True,http_server=False)
            timeout.cancel()
            return 0 if done.is_set() else 4
        webview.start(gui='edgechromium',private_mode=True,http_server=False)
        return 0
    finally:
        backend.close()


def main(return_to_map=None):
    code,root=paths()
    if '--smoke' in sys.argv[1:]:
        with tempfile.TemporaryDirectory(prefix='shanhe-m2-test-',ignore_cleanup_errors=True) as tmp:
            private=Path(tmp)
            synthetic(private)
            return run(code,root,private,True,return_to_map)
    kernel=ctypes.WinDLL('kernel32',use_last_error=True)
    kernel.CreateMutexW.restype=ctypes.c_void_p
    mutex=kernel.CreateMutexW(None,False,'Local\\ShanheJourneys')
    if not mutex or ctypes.get_last_error()==183:
        ctypes.windll.user32.MessageBoxW(None,'行程与地点窗口已打开。',TITLE,64)
        return 1
    try:
            return run(code,root,root/'.private',False,return_to_map)
    except Exception:
        if sys.stderr:
            import traceback
            traceback.print_exc()
        ctypes.windll.user32.MessageBoxW(None,'请确认项目和数据目录可用、WebView2 已安装。',TITLE,16)
        return 2
    finally:
        kernel.CloseHandle(ctypes.c_void_p(mutex))


if __name__=='__main__':
    raise SystemExit(main())
````

</details>
