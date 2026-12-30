# Map rendering and interaction · 地图绘制与交互

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m3/ui/index.html</code></summary>

````html
<!doctype html>
<html lang="zh-CN"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>山河拾光 · 中国足迹</title>
<link rel="stylesheet" href="style.css">
<link rel="stylesheet" href="albums.css"><link rel="stylesheet" href="viewer.css"><link rel="stylesheet" href="books.css"><link rel="stylesheet" href="exhibit.css">
</head><body>
<header>
<button id="brand" aria-label="山河拾光，返回全国">
<svg width="48" height="40" viewBox="0 0 54 44" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linejoin="round">
<circle cx="34" cy="10" r="5" fill="currentColor" stroke="none"/>
<path d="M5 29a21 21 0 1 1 42 0" opacity=".55"/><path d="M1 32 15 18 20 23 27 12 43 30 52 30M10 32 15 27 20 29 27 19 33 26 37 27M7 35h35M14 39h18M23 42h6"/>
</svg><b>山河拾光</b></button>
<nav aria-label="主导航">
<button class="on" id="navMap" aria-controls="workspace" aria-current="page"><i data-i="map"></i>足迹地图</button>
<button id="navAlbums" aria-controls="m4Album"><i data-i="book"></i>旅行相册</button>
<button id="navMedals" aria-controls="medalPanel"><i data-i="medal"></i>山河印记</button>
<button id="navLibrary" data-act="library" aria-controls="libraryHost"><i data-i="gallery"></i>照片库</button>
</nav>
<div class="spacer"></div>
<div id="searchBox"><i data-i="search"></i><input id="query" autocomplete="off" maxlength="60" placeholder="搜索省市或地点" aria-label="搜索省市或地点"><kbd>/</kbd><div id="results" class="pop" hidden></div></div>
<label id="yearBox" title="按拍摄年份筛选"><select id="yearFilter" aria-label="拍摄年份"><option value="">全部年份</option></select><svg width="13" height="13" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6"><path d="m3 6 5 5 5-5"/></svg></label>
<button id="sync" data-i="sync" title="刷新照片与地点"></button>
<button id="style" data-i="layers" title="地图样式与图层"></button>
<button id="quiet" title="纯净观赏  V" aria-label="纯净观赏" data-i="quiet"></button>
<button id="full" data-i="full" title="全屏  F11"></button>
</header>
<style>
#libraryHost{position:fixed;inset:var(--head) 0 0;z-index:6;background:#0e161d;user-select:text}
body.libraryOpen #workspace{visibility:hidden}
body.libraryOpen header :is(#searchBox,#yearBox,#sync,#style,#quiet){display:none}
</style>
<section id="libraryHost" role="region" aria-label="照片库" tabindex="-1" hidden></section>
<section id="medalPanel" aria-label="山河印记" hidden><p id="medalBusy" role="status">正在展开山河印记…</p></section>
<div id="workspace">
<main>
<div id="scene">
<canvas id="map" aria-label="中国旅行足迹地图。用方向键平移、加减键缩放、Home 返回全国，也可搜索地点进入区域。" tabindex="0"></canvas>
<div id="crumbs"></div>
<div id="mode" hidden class="segment" role="group" aria-label="足迹范围"><button class="on" id="all">全部精选</button><button id="candidates">待确认行程</button><button id="counted">已计入行程</button></div>
<div id="stageHint" hidden></div>
<div id="sceneTools" role="group" aria-label="地图视图">
<button id="heatToggle" title="照片热力  H" aria-pressed="false"><svg viewBox="0 0 24 24"><path d="M5 6.5c3.1-4 9.2-5.9 13.6-1.2 4 4.2 2.9 11.5-.6 14.1-3 2.3-5.6.5-8.3-.3-3.7-1.1-6.8-1.8-6.8-6.1 0-1.3.3-2.4.8-3.6M7.4 9c2.8-3.2 6.6-4.3 9.1-1.2s1.2 8.4-1.9 8.6c-2.1.1-6.6-1.4-7.5-2.8S6.6 10 7.4 9Z"/><circle cx="12.2" cy="11.1" r="1.5"/></svg><span>热力</span></button>
<button id="pinToggle" title="显示或隐藏照片图钉  P" aria-pressed="true"><i data-i="gallery"></i><span>照片</span></button>
</div>
<div id="heatScale" hidden><span>照片密度</span>低<i></i>高</div>
<div id="compass" aria-hidden="true"><b>北</b><svg width="42" height="52" viewBox="0 0 42 52" fill="none"><circle cx="21" cy="26" r="16" stroke="#bdcbb965"/><path d="M1 26h40M21 7v38" stroke="#b1c2bf7a"/><path d="M21 3 14 32 21 26 28 32Z" fill="#d9bb88"/><path d="M21 3V26L14 32Z" fill="#fff0c8"/><path d="M21 47 16 33 21 29 26 33Z" fill="#acc0c2"/></svg></div>
<div class="zoom"><button id="home" data-i="fit" title="返回全国  Home"></button><span></span><button id="plus" data-i="plus" title="放大  +"></button><button id="minus" data-i="minus" title="缩小  −"></button></div>
<div id="legend"><span><i></i><b id="litKey" style="font-weight:inherit">已点亮</b></span><span><i></i>未点亮</span><span id="pinKey"><i></i>照片位置</span></div>
<div id="scale"></div>
<button id="sideToggle" data-i="panel" title="收起 / 展开侧栏  Tab"></button>
<div id="quickExplore" class="pop" role="group" aria-label="地图快捷操作" hidden></div>
<div id="tooltip" hidden></div>
<div id="firstLight" role="status" hidden></div>
<div id="recordFocus" role="group" aria-label="山河之最" hidden></div>
<div id="quietHead" hidden><div id="quietBrand">山河拾光</div><div id="quietStats"></div><button id="quietExit" title="退出观赏  Esc"><i data-i="exit"></i>返回地图</button></div>
<div id="busy">正在展开山河…</div>
</div>
<footer>
<div id="credits"><span>高德开放平台 · DataV 2021.5<span id="earth"></span>　仅供本机学习验证</span><button id="help"><i data-i="help"></i>操作指南</button></div>
</footer>
</main>
<aside id="side"></aside>
</div>
<section id="options" class="pop" hidden>
<strong>地图样式</strong><div id="skins"><button id="terrain" class="on">山河夜色</button><button id="plain">行政区划</button></div>
<section id="shadeOptions">
<div id="lights" role="group" aria-label="地形光照" hidden><button data-light="dawn">晨光</button><button data-light="noon">晴昼</button><button data-light="dusk">暮色</button></div>
</section>
<div id="viewSettings">
<div id="qualityModes" role="group" aria-label="地形画质"><button data-quality="auto" aria-pressed="true">自动</button><button data-quality="low">轻量</button><button data-quality="medium">均衡</button><button data-quality="high">精细</button></div>
<span id="qualityStatus"></span>
</div>
<button data-layer="photos">照片图钉</button><button data-layer="places">地点名称</button><button data-layer="labels">省市名称</button><button data-layer="water">湖泊与河流</button><button data-layer="grid">地图格网</button>
<button id="entire">全域同一比例显示<i data-i="fit"></i></button>
<button id="historyMode" aria-pressed="false">历史行程视图<i data-i="route"></i></button>
<button data-act="journeys">补录与地点纠错<i data-i="next"></i></button>
</section>
<dialog id="modal"><div id="content"></div></dialog>
<div id="toast" role="status" hidden></div>
<dialog id="m4Album" aria-label="旅行相册"></dialog>
<!--embedded-library-->
<script src="map.js"></script><script src="scene.js"></script>
<script src="viewer.js"></script><script src="books.js"></script><script src="albums.js"></script><script src="regions.js"></script><script src="water.js"></script><script src="exhibit.js"></script>
<!--embedded-medals-->
<script src="app.js"></script>
</body></html>
````

</details>

<details>
<summary><code>m3/ui/style.css</code></summary>

````css
*{box-sizing:border-box} :root{color-scheme:dark;--bg:#0b161f;--gold:#e6c995;--fg:#eef0e9;--muted:#9cabb5;--teal:#78cbb6;--line:#ffffff15;--surface:#12212d;--head:70px;--serif:'STZhongsong','SimSun',serif}
body{margin:0;background:var(--bg);color:var(--fg);font:14px/1.55 'Segoe UI','Microsoft YaHei UI',sans-serif;overflow:hidden;user-select:none}
button,input{color:inherit;font:inherit;border:none;background:none;outline:none}
button{border-radius:7px;display:inline-flex;align-items:center;justify-content:center;cursor:pointer;gap:8px;padding:8px 11px;transition:background .18s,color .18s,border-color .18s}
button:hover{color:#fff;background:#98bdcc17}button:active{background:#8eaeae28}
button:disabled{opacity:.45;cursor:default}button:focus-visible,input:focus-visible,canvas:focus-visible{outline:1px solid var(--gold);outline-offset:-2px}
button>*,[data-i]>*{pointer-events:none}button svg,i svg{display:block;flex:none}
[hidden]{display:none!important}b,strong,h1,h2,h3,p{margin:0}h1,h2,h3,strong{font-weight:600}
i{display:inline-flex;font-style:normal}small,.muted{font-size:12px;color:var(--muted)}.gold,.on{color:var(--gold)}
header,nav,#brand,#searchBox,#workspace,#scene,#legend,#legend span,#crumbs,.row,#credits,.segment,.chiprow{display:flex;align-items:center}
header{height:var(--head);gap:8px;padding:0 24px;background:#0c1822;border-bottom:1px solid var(--line);position:relative;z-index:7}
#brand{padding:0;margin-right:clamp(10px,3.2vw,64px);gap:11px;color:var(--gold)}#brand b{font:bold 24px var(--serif);letter-spacing:4px;color:#f4e9d3}
#brand:hover{background:none}nav{height:100%;gap:clamp(6px,1.5vw,34px)}nav button{height:100%;padding:0 9px;color:#afbdc6;border-radius:0;position:relative;font-size:15px;letter-spacing:.4px}
nav button.on{color:var(--gold)}nav button.on:after{content:"";height:2px;border-radius:1px;background:var(--gold);position:absolute;left:9px;right:9px;bottom:0}
header nav button,#brand{white-space:nowrap}
@media(max-width:1340px){header nav{gap:5px}header #brand{margin-right:12px}}
@media(max-width:1150px){header nav button{font-size:13px;gap:5px;padding-inline:6px}header #searchBox kbd{display:none}}
@media(max-width:1020px){header nav button i{display:none}header #brand{margin-right:5px}}
@media(max-width:900px){header #brand b{display:none}header #brand>svg{display:block;width:35px}}
.spacer{flex:1}
#searchBox{gap:10px;background:#ffffff08;border:1px solid #ffffff17;padding:0 12px;border-radius:8px;color:var(--muted);position:relative;margin-right:10px;height:37px}
#query{width:clamp(142px,14vw,235px);font-size:13px;color:white;outline:0}#query::placeholder{color:#8f9ea9}
#searchBox:focus-within{border-color:#e4c99185}kbd{border:1px solid #ffffff27;padding:0 6px;font:12px/19px 'Segoe UI';border-radius:4px;color:#a7b3bd}
header>button:not(#brand),.zoom button,#sideToggle{color:#bfccd1;width:36px;height:36px;padding:0}
#workspace{height:calc(100vh - var(--head));align-items:stretch}
main{display:flex;flex-direction:column;flex:1;min-width:0;background:radial-gradient(ellipse at 45% 42%,#16303d,#0b1c29 62%,#0a1823)}
#scene{isolation:isolate;position:relative;flex:1;min-height:0;overflow:hidden}
#map{position:absolute;inset:0;width:100%;height:100%;touch-action:none;cursor:grab}
#crumbs,.segment,#compass,.zoom,#legend,#scale,#sideToggle,#tooltip,#busy{position:absolute}
#crumbs{top:19px;left:20px;gap:1px;max-width:calc(100% - 230px);flex-wrap:wrap}
#crumbs button{height:35px;min-width:0;color:#dee6e4;background:#0a1924cc;padding:0 9px;font-size:13px}#crumbs button:first-child i,#crumbs button:last-child{color:var(--gold)}#crumbs button:hover{background:#263745}
#crumbs>i{color:var(--muted)}.segment{right:20px;top:19px;background:#0c1a25e8;border:1px solid #ffffff21;padding:3px;border-radius:9px}
.segment button{font-size:12px;color:#b8c7cb;padding:5px 13px;border-radius:6px}
.segment .on,.tab.on{background:#314450;color:#f7dec0}
#compass{left:22px;top:88px;text-align:center;pointer-events:none;color:#e1cb9f}#compass b{display:block;font:12px var(--serif)}
.zoom{left:24px;bottom:87px;display:grid;padding:3px;background:#0e1d29e8;border:1px solid #b7cdd332;border-radius:11px;box-shadow:0 4px 12px #02101a2e}
.zoom span{height:1px;background:var(--line);margin:3px 6px}
#sideToggle{right:0;top:46%;border-radius:9px 0 0 9px;background:#142532e8;border:1px solid #ffffff24;border-right:0;height:50px;width:26px}
.hide #sideToggle svg{transform:rotate(180deg)}.hide aside{display:none}
#legend{bottom:17px;left:24px;gap:15px;color:#bac8cd;font-size:11px;pointer-events:none;background:#0b19248c;border-radius:6px;padding:4px 6px}
#legend span{gap:6px}#legend i{width:11px;height:9px;background:#387f78;border:1px solid #7db3a3;border-radius:2px}
#legend span:nth-child(2) i{background:#3c525f;border-color:#82949e}
#legend span:last-child i{background:transparent;border:2px solid #e3ebe9;height:11px;border-radius:50%}
#scale{left:27px;bottom:56px;border:1px solid #c2cfd1;border-top:none;height:5px;font:10.5px/1 'Segoe UI';color:#c2cfd1;pointer-events:none}
#scale span{position:absolute;white-space:nowrap;bottom:7px}
#busy{inset:0;display:grid;place-content:center;text-align:center;background:var(--bg);color:var(--gold);letter-spacing:2px;gap:18px}
#tooltip,.pop,#toast{background:#11212df7;border:1px solid #ffffff22;border-radius:13px;box-shadow:0 14px 35px #020c1766}
#tooltip{pointer-events:none;width:211px;padding:12px;line-height:1.75;z-index:4}
#tooltip p{font-size:12px;overflow-wrap:anywhere;color:#bdcbd3}#tooltip .thumb{height:106px;border-radius:7px;margin-bottom:7px}
footer{padding:3px 22px 5px;background:#091d28}
#credits{justify-content:space-between;color:#8497a4;font-size:10.5px;letter-spacing:.3px}
#help{padding:0;gap:5px;color:#a0b2be;font-size:11.5px}#help i svg{width:14px}
aside{width:clamp(298px,23vw,370px);border-left:1px solid var(--line);background:#101e29;position:relative;display:flex;flex-direction:column;overflow:hidden}
#sideTop{padding:24px 23px 19px;position:relative;background:linear-gradient(155deg,#1c3340,#13232f 70%);border-bottom:1px solid var(--line)}
#sideTop>svg{position:absolute;right:0;top:4px;pointer-events:none}
#sideTop h1{font:bold 25px/1.5 var(--serif);letter-spacing:2.5px;position:relative;overflow-wrap:anywhere}
#sideTop small{display:block;color:#acbec5;font-size:12px;margin-top:4px}
.row{gap:10px;justify-content:space-between}.row>*{min-width:0}
.metrics{margin:20px 0 14px;display:grid;grid-template-columns:1fr 1fr 1fr}
.metrics span{color:var(--muted);display:block;white-space:nowrap;font-size:12px}
.metrics b{display:block;font:500 29px 'Segoe UI';letter-spacing:-1px;color:#f3f0e8}.metrics b em{font:14px 'Segoe UI';letter-spacing:0;color:#91a3ae;margin-left:4px}
.metrics>div:not(:first-child){border-left:1px solid var(--line);padding-left:18px}
.track{height:3px;background:#4659658f;border-radius:3px;overflow:hidden}
.track i{height:100%;display:block;background:#73c2ac;transition:width .45s}
.link{padding:3px 0;gap:3px;color:var(--gold);font-size:12px}
.link svg{width:14px}.link:hover{background:none;color:#ffe6bb}
.sidebody{padding:17px 21px 23px;overflow:auto;flex:1;min-height:0}
h3{font-size:16px;letter-spacing:.5px}
.thumb{display:block;position:relative;background:linear-gradient(155deg,#374d58,#20333e);overflow:hidden;color:#b4c7cd}
.thumb img,.thumb>svg{display:block;position:absolute;inset:0;width:100%;height:100%;object-fit:cover;transition:transform .4s,opacity .24s}
.thumb>svg{height:25px;top:calc(50% - 12px);opacity:.7}
button:hover .thumb img{transform:scale(1.045)}
.hero{width:100%;border-radius:11px;overflow:hidden;position:relative;margin:11px 0 5px;padding:0;display:block;text-align:left}
.hero .thumb{height:clamp(128px,19vh,214px)}
.hero .caption{position:absolute;left:0;right:0;bottom:0;padding:28px 14px 12px;background:linear-gradient(transparent,#07111ae0)}
.caption b{font-size:17px;color:white}.caption small{display:block;color:#e1e6e8;font-size:12px}
.item{padding:9px 0;width:100%;gap:12px;text-align:left;border-bottom:1px solid #ffffff0d;border-radius:3px;justify-content:flex-start}
.item .thumb{flex:0 0 66px;height:49px;border-radius:6px}
.item>span:nth-child(2){flex:1;min-width:0}
.item b,.item small,.caption b{display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.item b{font-weight:500;color:#e1e7e7}.item small{margin-top:3px}.item i{color:#91a4ac}
.section{margin-top:18px;padding-top:14px;border-top:1px solid var(--line)}
.hint{font-size:12px;color:#a2b2bb;line-height:1.85;margin-top:10px;overflow-wrap:anywhere}
.cta{background:#d9c098;color:#18202a;font-weight:600}.cta:hover{background:#efd4a8;color:#18202a}
.tag,.tab,.border{background:#233643;color:#c5d1d7;font-size:13px;padding:6px 10px;border:1px solid #ffffff0b}
.tag.lit{color:var(--teal);background:#21413f}.chiprow{flex-wrap:wrap;gap:7px;margin-top:11px}
.sidefoot{border-top:1px solid var(--line);padding:12px 20px;background:#101d27;color:var(--muted);font-size:12px}
.sidefoot button{display:flex;padding:5px 0;width:100%;justify-content:space-between;text-align:left}

.pop{position:absolute;z-index:9;padding:14px;max-height:70vh;overflow:auto}
#options{top:calc(var(--head) - 4px);right:42px;width:234px}
#options>button,#results button{width:100%;justify-content:space-between;font-size:13px;padding:10px 7px;text-align:left}
#options>button i{color:var(--gold)}#skins{display:flex;gap:5px;margin:12px 0;border-bottom:1px solid var(--line);padding-bottom:12px}
#skins button{flex:1;font-size:13px;border:1px solid #ffffff1a;padding:7px 4px}#skins .on{border-color:#bda67d;background:#bda67d1f}
#results{top:44px;right:0;width:315px;color:var(--fg);padding:9px}#results button:focus{background:#2b3f49}#results small{flex:none}
#toast{position:fixed;bottom:62px;left:50%;transform:translateX(-50%);padding:11px 22px;color:#e6d9c3;z-index:12;pointer-events:none}
dialog{color:var(--fg);padding:0;background:#111f2b;border-radius:16px;border:1px solid #ffffff1c;max-width:94vw;max-height:92vh;width:720px;box-shadow:0 14px 74px #040e1e66}
dialog::backdrop{background:#020b14ac;backdrop-filter:blur(6px)}
dialog[open]{animation:fadeIn .19s ease-out}#content{padding:23px 27px}.dialoghead{margin-bottom:15px}
dialog h2{font-size:21px;overflow-wrap:anywhere}.summary{font-size:13px;color:#a9bec7;line-height:1.9;margin:11px 0}
dialog .metrics{margin-bottom:20px}dialog .tag{font-size:14px}
.regions{display:grid;grid-template-columns:repeat(6,1fr);gap:7px;margin-top:13px}.regions button{position:relative;justify-content:flex-start;padding:11px 9px}
.regions b{font:12px 'Segoe UI';color:#95abb5;position:absolute;right:7px}
#content ul{padding-left:20px;line-height:2.1;color:#c2d0d5}
::-webkit-scrollbar{width:6px}::-webkit-scrollbar-thumb{background:#50626a;border-radius:3px}
@keyframes fadeIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}
@media(max-height:730px),(max-width:1120px){
:root{--head:58px}header{padding:0 14px;gap:3px}#brand{margin-right:13px;gap:6px}#brand b{font-size:21px;letter-spacing:2px}#brand>svg{width:37px}
#searchBox{margin-right:3px;padding:0 9px;gap:6px}nav{gap:3px}nav button{font-size:13px;padding:0 8px;gap:6px}
#crumbs{left:11px;top:12px}#mode{top:12px;right:11px}.segment button{padding:4px 10px}
aside{width:270px}#sideTop{padding:15px 17px 12px}#sideTop h1{font-size:23px}.metrics{margin:10px 0 12px}.metrics b{font-size:24px}.metrics>div:not(:first-child){padding-left:12px}
.sidebody{padding:13px 16px}.item{padding:7px 0}.item .thumb{height:42px;flex-basis:58px}
.sidefoot{padding:7px 16px}footer{padding:2px 14px 3px}
.zoom{left:15px;bottom:74px}.zoom button{height:32px;width:32px}#compass{left:14px;top:68px}
#legend{left:12px;bottom:8px}#scale{left:17px;bottom:45px}#sideToggle{width:21px}
}
#intake{border-top:1px solid var(--line);border-radius:0;margin-top:4px;padding-top:9px;font-size:11.5px;font-variant-numeric:tabular-nums}
.activeStatus{color:var(--teal)}
.regions{grid-template-columns:repeat(5,1fr)}.regions .tag{overflow-wrap:anywhere}
#scene{background:radial-gradient(ellipse at 50% 40%,#1b4148 0%,#102c39 54%,#091923 96%)}
#crumbs{max-width:calc(100% - 309px)}.segment{box-shadow:0 5px 18px #06141d40}
#legend span:first-child i{background:#a77740;border-color:#fbd792}#legend span:nth-child(2) i{background:#29535d;border-color:#739898}
.track i{background:linear-gradient(90deg,#bf8c48,#f1d296)}.tag.lit{color:#f6dbab;background:#4d402e}
#stageHint{pointer-events:none;position:absolute;bottom:18px;left:max(258px,50% - 95px);font-size:12px;color:#f1dbb3;background:#091822e6;padding:4px 13px;border-radius:6px}
.planJump{width:100%;padding:12px;margin-bottom:20px;gap:10px;background:linear-gradient(115deg,#1e3b42,#172f38);border:1px solid #78cbb633;color:#a0e1ce;text-align:left;border-radius:10px}
.planJump:hover{border-color:#78cbb684;background:#24424a}
.planJump>i:first-child{border-radius:50%;padding:9px;background:#93cfb717}
.planJump>span{flex:1}.planJump b{color:#e2f3ee;letter-spacing:.4px;font-weight:500}.planJump small{display:block;margin-top:3px;color:#a8c8c4}
.planTabs,.planPager{display:flex;align-items:center;gap:4px}
.planTabs{background:#0b1a24aa;padding:3px;border-radius:9px;margin-top:16px;position:relative}
.planTabs button{flex:1;font-size:13px;color:#b0c3c9;padding:5px}
.planTabs .chosen{background:#324855;color:#f9ddac;opacity:1}
.planList{padding-top:0}.planList p{margin-bottom:7px}.planItem em{color:#91cdbb;font-style:normal}.planItem .thumb{height:58px;flex-basis:70px}
.planPager{justify-content:space-between;margin-bottom:5px;font:13px 'Segoe UI';font-variant-numeric:tabular-nums}
.planPager button{width:34px;justify-content:center;color:#cfdedc;background:#ffffff07}
.sidefoot .cta{font-size:14px;justify-content:center;padding:10px 0}
.routeTop{background:linear-gradient(157deg,#193541,#13232f);padding:14px 20px 10px;border-bottom:1px solid var(--line)}
.routeTop .hero .thumb{height:clamp(114px,20vh,221px)}
.daylist{margin-top:14px}.dayrow{display:flex;position:relative;gap:6px;align-items:center;padding:9px 5px 9px 22px;border-radius:8px}
.dayrow:before{content:'';position:absolute;inset:0 auto 0 9px;width:1px;background:#81c4bd47}
.dayrow:first-child:before{top:50%}.dayrow:last-child:before{bottom:50%}
.dayrow:after{content:'';position:absolute;top:calc(50% - 4px);left:5px;background:#244746;border-radius:50%;border:1px solid #8fcec2;width:7px;height:7px}
.dayrow.chosenDay{background:#ecd2a211}.dayrow.chosenDay:after{background:var(--gold);border-color:#fff0be;box-shadow:0 0 0 4px #e8bb7722}
.dayrow button:first-child{display:block;flex:1;min-width:0;padding:5px 4px;text-align:left}
.dayrow b{display:block;font-size:13px;font-weight:500;overflow-wrap:anywhere;line-height:1.7;margin-top:3px}
.chosenDay small{color:var(--gold)}
.dayCover{position:relative;padding:0;overflow:hidden}.dayCover .thumb{width:64px;height:50px}
.dayCover span:last-child{position:absolute;inset:auto 0 0;background:linear-gradient(transparent,#04101ae0);color:white;text-align:right;padding:9px 6px 3px;font-size:11px}
@media(max-height:730px),(max-width:1120px){
#crumbs{max-width:calc(100% - 267px)}#stageHint{bottom:8px;left:max(232px,50% - 88px);font-size:11px}
.planJump{margin-bottom:13px;padding:9px}.planItem .thumb{height:49px;flex-basis:55px}.routeTop{padding:10px 16px 6px}.planTabs{margin-top:10px}
}
/* View controls, terrain lighting and photo density */
#quickExplore{width:192px;padding:6px;z-index:6}
#quickExplore button{display:flex;justify-content:flex-start;width:100%;font-size:13px;gap:10px;padding:10px;line-height:1.5}
#quickExplore button svg{color:#8fcabf;width:16px;height:16px}
#quickExplore button:last-child{border-top:1px solid #ffffff15;border-radius:0;color:#ead4ad}
#scene{background:radial-gradient(ellipse at 45% 45%,#224751,#0e2936 62%,#081822)}
#scene[data-light=noon]{background:radial-gradient(ellipse at 44% 40%,#214655,#123141 64%,#0c2130)}
#scene[data-light=dusk]{background:radial-gradient(ellipse at 72% 28%,#423d4a,#192e40 59%,#0c1c2a)}
#scene[data-light=plain]{background:radial-gradient(ellipse at 45% 40%,#152e3e,#0b1d2b)}
#sceneTools,.zoom{position:absolute;left:21px;display:flex;flex-direction:column;align-items:center;padding:4px;background:#091b26e8;border:1px solid #b7cdd339;box-shadow:0 6px 19px #03141f3d;border-radius:12px;gap:2px}
#sceneTools{top:clamp(160px,27%,268px)}
#sceneTools button{font-size:11px;color:#b2c9cf;flex-direction:column;width:38px;height:50px;padding:3px 0;gap:3px}
#sceneTools svg{fill:none;width:19px;height:19px;stroke:currentColor;stroke-width:1.6;stroke-linecap:round;stroke-linejoin:round}
#sceneTools button[aria-pressed=true]{color:#a9e7db;background:#36645659}
#sceneTools #heatToggle[aria-pressed=true]{color:#ffc1ce;background:#6e3d5975}
#sceneTools button:hover,.zoom button:hover{background:#8ccaca29;color:#f6fffe}
.zoom button{width:38px;height:36px}.zoom span{width:26px}
#compass{top:75px;left:24px}#scale{left:23px}
#options{width:275px;padding:16px 17px 12px;max-height:calc(100vh - var(--head) - 10px)}
#options>button{height:38px}
#options>button[aria-pressed=true]{color:#ddf0ea}#options button[aria-pressed=true] i{color:var(--teal)}
#options #entire{border-top:1px solid var(--line);border-radius:0;padding-top:14px;margin-top:4px;color:var(--gold)}
#shadeOptions{padding:2px 6px 15px;border-bottom:1px solid var(--line);margin-bottom:7px}
#lights{display:grid;grid-template-columns:repeat(3,1fr);gap:5px}
#lights button{font-size:12px;padding:7px 3px;border:1px solid #ffffff19;color:#c0cfd7;gap:6px}
#lights button:before{content:'';width:10px;height:10px;border-radius:50%;background:linear-gradient(#f6d098,#ac9067)}
#lights button[data-light=noon]:before{background:linear-gradient(120deg,#e5ffff,#8bc6db)}
#lights button[data-light=dusk]:before{background:linear-gradient(#f1bb9e,#947bb2)}
#lights button[aria-pressed=true]{background:#2a414a;color:#f9eddb;border-color:#c1b9948c}
#heatScale{position:absolute;left:50%;transform:translateX(-50%);bottom:15px;display:flex;align-items:center;gap:9px;background:#081927ef;color:#b4c8d3;font-size:11px;pointer-events:none;padding:6px 12px;border-radius:7px}
#heatScale span{margin-right:4px;color:#e1eff0}#heatScale i{width:98px;height:6px;border-radius:4px;background:linear-gradient(90deg,#199d9d,#77c7fd,#cb89f5,#ff73a6,#ffebed)}
#legend{padding:6px 10px;left:18px;background:#081a26c9}
#brand svg{filter:drop-shadow(0 2px 9px #ffd29224)}
#tooltip{border-color:#93c4c93b;background:#0b1d2bf5;padding:13px 15px}
#tooltip strong{font-size:15px;line-height:1.95;color:#f5e6c9}
#tooltip p{color:#cbdbdd}
@media(max-height:730px),(max-width:1120px){
  #sceneTools,.zoom{left:15px;padding:3px}#sceneTools button,.zoom button{width:33px}
  #sceneTools button{height:41px;font-size:10.5px;gap:0}.zoom button{height:31px}
  #sceneTools{top:134px}#compass{left:15px;top:61px}#legend{bottom:9px;left:13px}#scale{left:18px}
  #options>button{height:34px}#heatScale{bottom:9px}#heatScale i{width:72px}#credits{font-size:10px}
}
@media(max-height:605px){#sceneTools button{height:32px}#sceneTools span{display:none}#sceneTools{top:123px}}
@media(max-height:535px){#compass{display:none}#sceneTools{top:60px}.zoom{bottom:65px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
/* Photos and dates counted toward trips */
.visitLinks{padding-bottom:14px;margin-bottom:16px;border-bottom:1px solid var(--line)}
.visitLinks>.row{margin-bottom:5px}
.visitLinks .visitEntry:last-child{border-bottom:0}
.visitLinks .visitEntry,.visitList .visitEntry{gap:10px;padding-block:10px}
.visitLinks .visitEntry>i:first-child,.visitList .visitEntry>i:first-child{
  width:60px;height:55px;display:grid;place-items:center;border-radius:8px;background:#213541;color:var(--gold)
}
.visitLinks .visitEntry .thumb,.visitList .visitEntry .thumb{flex-basis:60px;height:55px;border-radius:8px}
.visitEntry small:last-child:not(:first-of-type){color:var(--teal)}
.visitHead .row .link{flex-shrink:0}
.visitHead .row small{text-align:right;font-size:11px}
.visitHead .hero{margin-top:9px}
.visitHead .hero .thumb{height:clamp(108px,16vh,166px)}
.visitHead .hero .caption{background:linear-gradient(transparent,#09121aea)}
.visitHead .caption b,.visitText b{font:600 18px/1.55 var(--serif);display:-webkit-box;-webkit-box-orient:vertical;-webkit-line-clamp:2;white-space:normal;overflow:hidden;overflow-wrap:anywhere}
.visitHead .caption small,.visitText small{font-size:12px;line-height:1.7}
.visitText{padding:13px 1px 6px}
.visitDestination{display:flex;width:100%;text-align:left;padding:6px 0;gap:9px;color:#e2ecec;font-size:13px}
.visitDestination>svg{flex:none;color:var(--teal)}
.visitDestination span{flex:1;min-width:0;overflow-wrap:anywhere;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.visitDestination small{margin-right:8px}
.visitDetail .hint{margin-top:7px}
.visitDetail .tripDays{margin-top:7px}
.visitDetail .dayrow button:first-child small:last-child{display:block;font-size:11px;margin-top:3px;color:var(--muted)}
.visitDetail .dayrow b{display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}
.visitDetail .dayrow.chosenDay b{color:#fee0a8}
.visitDetail .dayrow.chosenDay{background:linear-gradient(110deg,#e5c38d1a,#926c2814)}
.visitMissing{margin-top:14px}
#side [data-act="placeAlbum"],#side .link[data-area-album]{display:flex;margin-bottom:13px}
@media(max-height:730px),(max-width:1120px){
  .visitHead .hero .thumb{height:98px}
  .visitHead .caption b{font-size:16px;line-height:1.35}
  .visitHead .hero{margin-bottom:2px}
  .visitDetail .dayrow{padding-block:5px}
  .visitLinks .visitEntry{padding-block:7px}
}
/* Expanded capture points replace the positioning toolbar. Collapse to return to the original photo. */
#localCredit{margin-left:12px;color:#b3c9cd;white-space:nowrap;letter-spacing:0}
#pinSpread{position:absolute;z-index:3;left:50%;bottom:46px;transform:translateX(-50%);
  display:flex;align-items:center;gap:12px;padding:7px;white-space:nowrap;color:#e6efef;
  font-size:13px;background:#0b202df5;border:1px solid #78cec057;border-radius:14px;box-shadow:0 8px 30px #08121db8}
#pinSpread strong{color:#ffe0a6;font-weight:600}
#pinSpread span,#pinSpread button{display:flex;align-items:center;gap:4px}
#pinSpread button{padding:7px 8px}
#pinSpread #spreadAlbum{color:#11272d;background:#9ee1d6}
#pinSpread #spreadAlbum:hover{background:#c1eee7}
#pinSpread :disabled{opacity:.38}
#scene:has(#pinSpread:not([hidden])) #recordFocus{visibility:hidden}
#tooltip p.spreadHint{color:#9ee1d6}
#scene .zoom button:disabled{cursor:default;opacity:.38}
@media(max-width:1120px){
  #pinSpread{bottom:86px;gap:7px;font-size:12px}
  #pinSpread button{padding:6px}
  #credits #localCredit{display:block;margin-left:0}
}
````

</details>

<details>
<summary><code>m3/ui/app.js</code></summary>

````javascript
'use strict';
const $=id=>document.getElementById(id);
const glyph={
 medal:'M8 10 3 2h6l3 5 3-5h6l-5 8M12 22a7 7 0 1 0 0-14 7 7 0 0 0 0 14ZM8 17l3-5 2 3 1-1 2 3Z',
 book:'M3 5q5-2 9 1 4-3 9-1v15q-5-2-9 1-4-3-9-1ZM12 6v15M6 9h3m-3 4h3m6-4h3m-3 4h3',
 map:'M3 5l6-2 6 2 6-2v16l-6 2-6-2-6 2zM9 3v16M15 5v16',
 route:'M9 5.5a3.5 3.5 0 1 0-7 0c0 3 3.5 6 3.5 6S9 8.5 9 5.5ZM6 15a3 3 0 0 0 0 6h5M13 5h4a3 3 0 0 1 0 6h-1M22 15.5a3.5 3.5 0 1 0-7 0c0 3 3.5 6 3.5 6s3.5-3 3.5-6Z',
 gallery:'M4 3h16q1 0 1 1v16q0 1-1 1H4q-1 0-1-1V4q0-1 1-1ZM3 17l6-6 5 5 2-2 5 5M17 8a2 2 0 1 0-4 0 2 2 0 1 0 4 0',
 search:'M17.5 10.5a7 7 0 1 0-14 0 7 7 0 1 0 14 0ZM16 16l5 5',
 sync:'M20 9A8 8 0 0 0 5 8M20 4v5h-5M4 15a8 8 0 0 0 15 1M4 20v-5h5',
 layers:'M2 8l10-5 10 5-10 5ZM2 12l10 5 10-5M2 16l10 5 10-5',
 full:'M8 3H3v5M16 3h5v5M8 21H3v-5M16 21h5v-5',exit:'M3 8h5V3M16 3v5h5M3 16h5v5M16 21v-5h5',
 fit:'M12 2v4M2 12h4M12 18v4M18 12h4M19 12a7 7 0 1 0-14 0 7 7 0 1 0 14 0ZM13 12a1 1 0 1 0-2 0 1 1 0 1 0 2 0',
 plus:'M12 4v16M4 12h16',minus:'M4 12h16',panel:'M14 6l-5 6 5 6',back:'M14 6l-6 6 6 6',right:'M9 6l6 6-6 6',close:'M5 5l14 14M5 19 19 5',
 quiet:'M2 6h5l2-3h6l2 3h5v14H2zM4 17l5-6 3 3 3-4 5 7m-4-9h1',
 help:'M22 12a10 10 0 1 0-20 0 10 10 0 1 0 20 0ZM9 9a3 3 0 1 1 5 2c-1 1-2 1-2 3m0 3v.1',
 pin:'M20 10c0 5-8 12-8 12S4 15 4 10a8 8 0 1 1 16 0ZM15 10a3 3 0 1 0-6 0 3 3 0 1 0 6 0',
 check:'M4 12l5 5L20 6',next:'M4 12h16M15 7l5 5-5 5',flag:'M5 21V4c6-5 9 4 15-1v10c-6 5-9-4-15 1'
};
function icon(name){return '<svg aria-hidden="true" width="18" height="18" viewBox="0 0 24 24" stroke="currentColor" fill="none" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round"><path d="'+glyph[name]+'"/></svg>';}
for(const el of document.querySelectorAll('[data-i]')){el.innerHTML=icon(el.dataset.i);if(el.title)el.setAttribute('aria-label',el.title);}
const esc=s=>String(s??'').replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;').replaceAll('"','&quot;').replaceAll("'","&#39;");
const glyphBox=key=>'<i>'+icon(key)+'</i>';
const unknownTime='时间未知';
const fdate=t=>t?t.slice(0,10).replaceAll('-','.'):unknownTime;
const display=p=>p.spot||p.area||p.city||p.province||'地点待核对';
const distinct=arr=>[...new Set(arr.filter(Boolean))];
const direct=['北京市','天津市','上海市','重庆市','香港特别行政区','澳门特别行政区'];
const primary=t=>t.city||(direct.includes(t.province)?t.province:'');
const cityKey=t=>primary(t)?JSON.stringify([t.province,primary(t)]):'';
const titleOf=rows=>{
  if(!rows.length)return '照片';
  for(const k of ['spot','area','city','province'])if(rows[0][k]&&rows.every(p=>p[k]===rows[0][k]))return rows[0][k];
  return '精选照片';
};
let map,source,photos=[],trips=[],years=[],year='',confirmed=false,fullscreen=false,refreshing=null,drawerRows=[],timer;
let placePhotos=[];
// Preserve the original photo coordinates when projecting to the canvas.
let cityLocations=new Map();
function locateCities(){
  cityLocations=new Map();
  for(const r of map.regions){
    const provincial=map.isProvince(r);
    if(provincial&&!direct.includes(r.name))continue;
    const point=r.center||r.anchor;
    if(!Array.isArray(point)||point.length!==2||!point.every(Number.isFinite))continue;
    const owner=provincial?r.name:map.byCode.get(r.parent).name;
    cityLocations.set(JSON.stringify([owner,r.name]),project(...point));
  }
}
function photoXY(p){
  if(Number.isFinite(p.lon)&&Number.isFinite(p.lat))return project(p.lon,p.lat);
  return p.cityCenter?(cityLocations.get(cityKey(p))||null):null;
}
const hasPlace=p=>p.lightsPlace===true&&!!p.province;
const placeText=(tripCount,photoCount)=>photoCount?'拍摄地点已点亮':tripCount?'已点亮':'尚未点亮';
function litRegions(entries){
  const provinces=new Set(),cities=new Set();
  for(const p of entries){
    provinces.add(p.province);
    if(p.city)cities.add(cityKey(p));
  }
  const codes=new Set();
  for(const r of map.regions){
    if(map.isProvince(r)?provinces.has(r.name):cities.has(JSON.stringify([map.byCode.get(r.parent).name,r.name])))codes.add(r.code);
  }
  return codes;
}
const modal=$('modal'),isOpen=()=>modal.open||$('m4Album').open;
async function call(a,p={}){
  const r=await window.pywebview.api.call(a,p);
  if(!r?.ok)throw Error(r?.error||'本机组件暂时不可用');
  return r;
}
function toast(text){$('toast').textContent=text;$('toast').hidden=false;clearTimeout(timer);timer=setTimeout(()=>$('toast').hidden=true,3500);}
function complain(e){
  const text=e?.message||'请重试';
  if(isOpen()) {const h=$('dialogInfo');if(h){h.textContent=text;return;}}
  toast(text);
}
const pool=new Map(),waiting=new Set(),bad=new Set();
let fetching=false;
function image(id){
  if(pool.has(id)){const img=pool.get(id);pool.delete(id);pool.set(id,img);return img;}
  if(!bad.has(id)){waiting.add(id);if(!fetching){fetching=true;queueMicrotask(fetchThumbs);}}
  return null;
}
async function fetchThumbs(){
  while(waiting.size){
    const ids=Array.from(waiting).slice(0,24);
    const requested=source;
    const changed=id=>requested.byId.get(id)?.rotation!==source.byId.get(id)?.rotation;
    try{
      const {images}=await call('thumbs',{ids});
      for(const id of ids){
        if(changed(id))continue;
        if(!source.byId.has(id))continue;
        const url=images[id];
        if(!url){bad.add(id);continue;}
        const img=new Image();img.onload=()=>map?.mark();img.onerror=()=>bad.add(id);img.src=url;pool.set(id,img);
        for(const e of document.querySelectorAll('[data-img="'+id+'"]'))e.src=url;
      }
    }catch(e){for(const id of ids)if(!changed(id))bad.add(id);complain(e);}
    for(const id of ids)if(!changed(id))waiting.delete(id);
    while(pool.size>Math.max(160,(map?.pins.length||0)+55))pool.delete(pool.keys().next().value);
  }
  fetching=false;
}
function thumb(p){
  const url=image(p.id)?.src;
  return '<span class="thumb">'+icon('gallery')+'<img draggable="false" alt="" data-img="'+p.id+'" '+(url?'src="'+url+'"':'hidden')+'></span>';
}
function mount(el,html){
  el.innerHTML=html;
  for(const im of el.querySelectorAll('[data-img]')){
    im.onload=()=>{im.hidden=false;im.previousElementSibling.hidden=true;};
    if(im.complete&&im.naturalWidth)im.onload();
  }
}
function inScope(p,r){return !r||p.province===(map.isProvince(r)?r.name:map.byCode.get(r.parent).name)&&(map.isProvince(r)||p.city===r.name);}
function cover(rows){
  let best=rows[0],highest=-Infinity;
  for(const p of rows){
    const score=(source.covers[p.key]===p.id?10000:0)+(source.tripCovers.has(p.id)?2000:0)+(p.trip?500:0)+(p.kind==='风景照'?12:0)+(Number(p.score)||0);
    if(score>highest){highest=score;best=p;}
  }
  return best;
}
function getGroups(rows,by){
  const result=new Map();
  for(const p of rows){const key=by(p);if(!result.has(key))result.set(key,[]);result.get(key).push(p);}
  return [...result.values()];
}
// Include only documented years. Accept year-only entries and leave gaps between years intact.  年份以确有拍摄记录的年份为准。补录可只到年份，跨年不补齐中间年份。
function captureDay(p){
  if(Object.hasOwn(p,'captureDay'))return p.captureDay||'';
  return /^\d{4}-\d{2}-\d{2}(?:$|T| )/.test(p.taken)?p.taken.slice(0,10):'';
}
// Preserve year or month precision. Filenames and album membership cannot establish a capture date.  年、月只在相应粒度展示。文件名线索和相册归属都不能产生拍摄日期。
const photoPeriod=p=>captureDay(p)||p.confirmedTime||'';
const photoStamp=p=>p.confirmedTime||p.taken||captureDay(p);
function itineraryPhoto(p){
  const taken=photoStamp(p);
  if(!captureDay(p)||!/^\d{4}-\d{2}-\d{2}[T ]\d\d:\d\d/.test(taken))return {...p,taken:''};
  return taken===p.taken?p:{...p,taken};
}
const photoYear=p=>photoPeriod(p).slice(0,4)||unknownTime;
const inYear=p=>!year||photoYear(p)===year;
function visitYears(t){
  const values=t.visitYears??distinct([t.start?.slice(0,4),t.end?.slice(0,4)]);
  return values.length?values:[unknownTime];
}
const inVisitYear=t=>!year||visitYears(t).includes(year);
const yearRows=t=>(source.visitPhotos.get(t.id)||[]).filter(inYear);
function visitMonths(t){
  const dates=t.visitMonths??t.visitYears??distinct([t.start?.slice(0,7),t.end?.slice(0,7)]);
  return dates.filter(d=>!year||d.slice(0,4)===year);
}
function monthLabel(d){
  if(!d)return unknownTime;
  return d.slice(0,4)+'年'+(d.length>=7?Number(d.slice(5,7))+'月':'');
}
function visitLabel(t){
  if(!year&&t.visitLabel)return t.visitLabel;
  const values=visitMonths(t);
  if(values.length<2)return monthLabel(values[0]);
  return monthLabel(values[0])+'、'+monthLabel(values.at(-1))+(values.length>2?'等'+values.length+'个月':'');
}
let historyMode=false;
let planning=false, routeId='', planPage=0, onlyTop=false, planDay=-1;
let visitPreview=null;
const perPage=8;
function candidateList(){
  return (source.suggestions||[]).filter(g=>{
    if(!inVisitYear(g))return false;
    const here=inScope(g,map.active);
    return g.ids.some(id=>{
      const p=source.byId.get(id);
      return p&&inYear(p)&&(here||inScope(p,map.active));
    });
  });
}
function resetRoute(){
  routeId='';planDay=-1;map.itinerary=null;map.focus=null;
}
function activePlan(){
  return routeId&&source.suggestions.find(g=>g.id===routeId);
}
// Count trips by primary destination. Split the selected photos in this snapshot by capture day only.
function visitData(t){
  const rows=yearRows(t);
  const days=getGroups(rows,captureDay);
  const main=map.provinces.find(p=>p.name===t.province);
  const region=map.cities.find(r=>r.parent===main?.code&&r.name===t.city)||main;
  return {t,rows,days,region};
}
function activeVisit(){
  const t=visitPreview&&source.trips.find(t=>t.id===visitPreview.id);
  return t?visitData(t):null;
}
function leaveVisit(){
  if(!visitPreview)return;
  const previous=visitPreview.origin;
  visitPreview=null;
  map.focus=null;map.itinerary=null;
  map.layers.photos=previous.photos;
  map.layers.heat=previous.heat;
  map.refreshControls?.();
  return previous;
}
function enablePhotoPins(){
  map.layers.photos=true;
  map.layers.heat=false;
  map.refreshControls?.();
}
function update(){
  const selected=source.trips.filter(inVisitYear);
  const tids=new Set(selected.map(t=>t.id));
  trips=selected;
  photos=source.photos.filter(p=>inYear(p)&&(!confirmed||tids.has(p.trip)));
  // Capture locations and trips light up independently. Candidate filters and day previews affect only the photo list.  拍摄地点与行程分别点亮。筛选候选和预览单日只改变照片列表，不能改变已确认地点。
  placePhotos=confirmed?[]:photos.filter(hasPlace);
  const lit=litRegions([...trips,...placePhotos]);
  $('litKey').textContent=confirmed?'已计入行程':historyMode?'拍摄地与行程':'已点亮';
  map.hideHover();
  const route=activePlan(),visit=activeVisit();
  if(visit){
    const subset=visit.days.find(day=>captureDay(day[0])===visitPreview.day);
    if(!subset)visitPreview.day=null;
    photos=subset||visit.rows;
    // Preserve pins and albums for undated photos. Break the route here because the order within the day is unknown.  不推测日内先后，无时间的照片仍保留图钉和相册，连线在此断开。
    map.itinerary=photos.map(itineraryPhoto);
  }else if(route){
    const ids=route.timeline[planDay]?.ids||route.ids;
    photos=ids.map(id=>source.byId.get(id)).filter(p=>p&&inYear(p));
    map.itinerary=route.dateUncertain||photos.some(p=>!captureDay(p))?null:
      photos.map(p=>p.confirmedTime?itineraryPhoto(p):p);
  }else if(planning){
    const ids=new Set(candidateList().filter(t=>!onlyTop||t.priority===0).flatMap(g=>g.ids));
    photos=source.photos.filter(p=>ids.has(p.id)&&inYear(p));
  }
  map.update(photos,lit);
  $('all').classList.toggle('on',!confirmed&&!planning);
  $('counted').classList.toggle('on',confirmed);
  $('candidates').classList.toggle('on',planning);
  for(const b of $('mode').children)b.setAttribute('aria-pressed',String(b.classList.contains('on')));
  const hint=$('stageHint');
  hint.hidden=!route&&!visit;
  if(visit)hint.textContent=itinerarySegments(map.itinerary).length?'拍摄顺序示意 · 非实际路线':
    !photos.length?'当前范围暂无精选照片':photos.some(p=>p.xy)?'本次行程 · 照片拍摄位置':'所选照片未定位';
  if(route)hint.textContent=itinerarySegments(map.itinerary).length?
    '拍摄顺序示意 · 非实际路线':photos.some(p=>p.xy)?'仅显示已定位照片 · 行程待核':'未定位 · 仅显示所属区域';
  $('yearFilter').value=year;
  $('yearBox').classList.toggle('filtered',!!year);
  renderSide();
  if(!$('results').hidden)search();
}
const undoPhoto=document.createElement('button');
undoPhoto.id='undoPhoto';undoPhoto.type='button';
undoPhoto.title='撤销本次不收录，恢复到旅行精选';
undoPhoto.setAttribute('aria-live','polite');
undoPhoto.innerHTML='<span>已设为不收录，原片保留</span>'+icon('back')+'<strong>撤销</strong>';
let undoTimeout=0;
function dismissPhotoUndo(){
  clearTimeout(undoTimeout);undoTimeout=0;undoPhoto.hidden=true;
}
function showPhotoUndo(){
  dismissPhotoUndo();
  undoTimeout=setTimeout(dismissPhotoUndo,5000);
  placeUndoPhoto();
}
let photoWriting=false;
function placeUndoPhoto(target){
  const host=target||($('m4Album').open?$('m4Album'):document.body);
  if(undoPhoto.parentNode!==host)host.append(undoPhoto);
  undoPhoto.hidden=!undoTimeout||!source?.canRestorePhoto;
}
async function photoChange(action,payload={}){
  if(photoWriting)throw Error('正在保存，请稍候');
  photoWriting=true;undoPhoto.disabled=true;
  try{
    const next=await call(action,payload);
    setSource(next);
    return source.byId.get(payload.id);
  }finally{photoWriting=false;undoPhoto.disabled=false;}
}
undoPhoto.onclick=async e=>{
  e.stopPropagation();
  if(photoWriting||!undoTimeout||!source?.canRestorePhoto)return;
  try{
    await photoChange('photoRestore');
    dismissPhotoUndo();
    M4Album.photoChanged('已恢复到旅行精选');
  }catch(err){M4Album.report(err.message);}
};
function setSource(data){
  // Exclude old location summaries from year filters, maps and albums. Skip legacy rows explicitly marked as unselected.
  data.photos=data.photos.filter(p=>!p.locationOnly&&p.selected!==false&&p.selected!==0&&p.pick!==false&&p.pick!==0);
  // Pins, covers and albums share an image cache. After rotation, discard stale images and pending responses.
  if(source?.byId)for(const p of data.photos){
    if(source.byId.get(p.id)?.rotation!==p.rotation){pool.delete(p.id);bad.delete(p.id);}
  }
  source=data;source.tripCovers=new Set(data.trips.map(t=>t.cover).filter(Boolean));
  const tripLabels=new Map(data.trips.map(t=>[t.id,t.name]));
  for(const p of data.photos)p.tripName=tripLabels.get(p.trip)||'';
  source.byId=new Map(data.photos.map(p=>[p.id,p]));
  source.visitPhotos=new Map();
  for(const p of data.photos)if(p.trip){
    if(!source.visitPhotos.has(p.trip))source.visitPhotos.set(p.trip,[]);
    source.visitPhotos.get(p.trip).push(p);
  }
  for(const rows of source.visitPhotos.values())rows.sort((a,b)=>
    (captureDay(a)?photoStamp(a):'9999-99-99').localeCompare(captureDay(b)?photoStamp(b):'9999-99-99')||a.id-b.id);
  source.suggestions=data.suggestions||[];
  years=distinct([...data.photos.map(photoYear),...data.trips.flatMap(visitYears),...source.suggestions.flatMap(visitYears)]).sort();
  if(!years.includes(year))year='';
  if(visitPreview&&!source.trips.some(t=>t.id===visitPreview.id&&inVisitYear(t))){
    const previous=leaveVisit();
    map.select(previous.scope);
    toast('该行程已更新，已返回列表。');
  }
  if(routeId){
    const route=activePlan();
    if(!route||!inVisitYear(route)||!planPhotos(route).length){resetRoute();map.select(null);planPage=0;}
    else if(planDay!==-1&&(!route.timeline[planDay]||!planPhotos(route.timeline[planDay]).length))planDay=-1;
  }
  if(onlyTop&&!candidateList().some(g=>g.priority===0))onlyTop=false;
  for(const p of source.photos)p.xy=photoXY(p);
  bad.clear();drawYears();update();placeUndoPhoto();
  window.AtlasMedals?.refresh();
}
function drawYears(){
  const box=$('yearFilter');
  const latest=years.filter(y=>y!==unknownTime).reverse();
  if(years.includes(unknownTime))latest.push(unknownTime);
  box.replaceChildren(new Option('全部年份',''),...latest.map(y=>new Option(y===unknownTime?y:y+' 年',y)));
  box.value=year;box.disabled=!years.length;
}
function setYear(y){
  if(visitPreview)map.select(leaveVisit().scope);
  if(routeId){resetRoute();map.select(null);}
  year=y;planPage=0;onlyTop=false;closePop();update();
}
function selectRegion(r){
  closeModal();closePop();
  if(visitPreview)leaveVisit();
  if(routeId)resetRoute();
  planPage=0;onlyTop=false;map.select(r);update();
}
function activateAtlasTab(id){
  for(const tab of document.querySelectorAll('header nav button')){
    const active=tab.id===id;
    tab.classList.toggle('on',active);
    if(active)tab.setAttribute('aria-current','page');else tab.removeAttribute('aria-current');
  }
}
async function toggleFullscreen(){
  fullscreen=!!(await call('fullscreen')).fullscreen;
  $('full').innerHTML=icon(fullscreen?'exit':'full');
}
function goHome(){selectRegion(null);}
function regionButton(r,label,cls=''){
  return '<button class="'+cls+'" data-region="'+(r?r.code:0)+'">'+label+'</button>';
}
function regionList(list){
  return list.map(r=>regionButton(r,esc(r.short),'tag '+(map.lit.has(r.code)?'lit':''))).join('');
}
function metrics(arr){return '<div class="metrics">'+arr.map(([n,s])=>'<div><b>'+n+'</b><span>'+s+'</span></div>').join('')+'</div>';}
function stat(tr,places=[]){
  const points=[...tr,...places];
  const provinces=distinct(points.map(t=>t.province)),cities=distinct(points.map(cityKey));
  const dates=tr.flatMap(visitMonths).concat(places.map(p=>photoPeriod(p).slice(0,7)).filter(Boolean)).sort();
  return {provinces:provinces.length,cities:cities.length,repeat:tr.filter(cityKey).length-distinct(tr.map(cityKey)).length,first:dates[0],last:dates.at(-1)};
}
const ridges='<svg viewBox="0 0 200 90" width="62%" height="91" fill="none" stroke="#98b8b8" opacity=".32"><circle cx="146" cy="26" r="12" stroke="#ddc592"/><path d="M0 82 28 63 42 65 72 43 85 53 118 19 127 32 132 31 151 51 163 46 200 76M34 87 72 51 79 56 86 54 118 19 109 44 115 41 110 56 137 45 151 54 164 50 194 76M68 83 106 53 99 64 115 60 131 67 147 57 156 62 173 59 200 83M127 32 124 44 134 40 146 51M87 77 116 65 127 71 135 70 144 79 166 66 176 69 185 68"/></svg>';
let planScope=null;
function mode(name){
  closePop();closeModal();
  if(visitPreview)map.select(leaveVisit().scope);
  if(routeId){resetRoute();map.select(planScope);}
  planning=name==='candidates';confirmed=name==='counted';onlyTop=false;planPage=0;
  if(planning)$('workspace').classList.remove('hide');
  update();
  if(confirmed&&!trips.length)toast('当前没有计入的行程，可在「行程与地点」核对。');
}
function showRoute(id,day){
  const route=source.suggestions.find(g=>g.id===id);
  if(!route||!inVisitYear(route)||!planPhotos(route).length)return toast('该候选已更新，请重新选择。');
  if(!routeId)planScope=map.active;
  closeModal();closePop();
  $('workspace').classList.remove('hide');
  routeId=id;planning=true;confirmed=false;planDay=day;
  map.active=null;map.focus=null;enablePhotoPins();
  update();
  const located=photos.filter(p=>p.xy);
  if(!located.length){
    const p=photos[0]||route;
    const province=map.provinces.find(r=>r.name===p.province);
    const city=map.cities.find(r=>r.name===p.city&&r.parent===province?.code);
    map.select(city||province||null);renderSide();
    return;
  }
  const xs=located.map(p=>p.xy[0]),ys=located.map(p=>p.xy[1]);
  const target=map.fit([Math.min(...xs),Math.min(...ys),Math.max(...xs),Math.max(...ys)],90,106);
  const spread=Math.max(...xs)-Math.min(...xs)+Math.max(...ys)-Math.min(...ys);
  target.s=Math.min(target.s,map.base.s*(spread>.005?148:24));
  map.move(target,530);
}
function planPhotos(g){
  return g.ids.map(id=>source.byId.get(id)).filter(p=>p&&inYear(p));
}
function renderPlanner(){
  const route=activePlan();
  const region=map.active;
  drawerRows=[];
  if(route){
    const all=planPhotos(route);
    const first=visitCover(route,all);
    drawerRows.push(all);
    let html='<div class="routeTop"><button class="link" data-act="returnPlans">'+icon('back')+'返回候选列表</button>'+
      '<button class="hero" data-group="0">'+thumb(first)+'<span class="caption"><b>'+esc(route.name)+'</b><small>'+esc(visitLabel(route))+' · '+all.length+' 张照片</small></span></button></div>';
    html+='<div class="sidebody"><div class="row"><h3>按天查看</h3><button class="link" data-act="showRoute">'+(year?'当前年份':'整趟行程')+icon('fit')+'</button></div>';
    html+='<div class="daylist">'+route.timeline.map((d,i)=>{
      const rows=planPhotos(d);
      if(!rows.length)return '';
      const day=captureDay(rows[0]);
      drawerRows.push(rows);
      return '<div class="dayrow '+(i===planDay?'chosenDay':'')+'"><button data-day="'+i+'" title="查看照片位置"><small>'+esc(fdate(day))+'</small><b>'+esc(d.places.join(' → ')||'地点待核实')+'</b></button>'+
        '<button data-group="'+(drawerRows.length-1)+'" class="dayCover" title="打开相册">'+thumb(cover(rows))+'<span>'+rows.length+' 张</span></button></div>';
    }).join('')+'</div>';
    const n=all.filter(p=>p.xy).length;
    if(route.flags.length)html+='<p class="hint">'+esc(route.flags.join('。'))+'。</p>';
    if(n!==all.length)html+='<p class="hint">'+(all.length-n)+' 张未定位，保留在相册中。'+(!n?'地图仅展示所属行政区。':'')+'</p>';
    html+='</div><div class="sidefoot"><button class="cta" data-act="openJourney">前往行程页确认'+icon('next')+'</button></div>';
    mount($('side'),html);
    return;
  }
  const groups=candidateList(),priority=groups.filter(g=>g.priority===0);
  const list=onlyTop?priority:groups;
  const pages=Math.max(1,Math.ceil(list.length/perPage));
  planPage=Math.max(0,Math.min(pages-1,planPage));
  let html='<div id="sideTop" class="planTitle">'+ridges+'<h1>待确认行程</h1><small>'+
    esc(region?.name||'全国')+' · '+esc(year||'全部年份')+' · '+groups.length+' 组</small>'+
    '<div class="planTabs"><button data-act="priority" '+(!onlyTop?'class="chosen" disabled':'')+'>全部 '+groups.length+'</button>'+
    '<button data-act="priority" '+(onlyTop?'class="chosen" disabled':!priority.length?'disabled':'')+'>优先看 '+priority.length+'</button></div></div>';
  html+='<div class="sidebody planList"><p class="hint">已确定的拍摄地可单独点亮。行程待核对，暂不计入次数。</p>';
  const tags={local:'常住区域',short:'短停待核',transit:'可能中转',fragment:'线索较少',suspect:'时间待核',travel:'旅行候选'};
  for(const g of list.slice(planPage*perPage,(planPage+1)*perPage)){
    const group=planPhotos(g),lead=visitCover(g,group);
    if(!lead)continue;
    const label=!captureDay(lead)?'时间未知':g.revisit?'可能重游':tags[g.category]||'待核对';
    html+='<button class="item planItem" data-route="'+esc(g.id)+'">'+thumb(lead)+'<span><b>'+esc(g.name)+'</b><small>'+esc(visitLabel(g))+'</small><small><em>'+label+'</em> · '+group.length+' 张</small></span>'+glyphBox('right')+'</button>';
  }
  if(!list.length)html+='<div class="hint">这里没有待确认的行程。可切换年份或返回全国。</div>';
  html+='</div><div class="sidefoot"><div class="planPager"><button aria-label="上一页" data-act="planBack" '+(!planPage?'disabled':'')+'>'+icon('back')+'</button><span>'+(planPage+1)+' / '+pages+'</span><button aria-label="下一页" data-act="planMore" '+(planPage+1>=pages?'disabled':'')+'>'+icon('right')+'</button></div><button data-act="journeys">打开行程与地点'+icon('next')+'</button></div>';
  mount($('side'),html);
}
function renderSide(){
  map.highlight?.(null);
  window.AtlasMedals?.checkFocus();
  const r=map.active,pr=map.province,list=photos.filter(p=>inScope(p,r)),tr=trips.filter(t=>inScope(t,r));
  const places=placePhotos.filter(p=>inScope(p,r));
  const stats=stat(tr,places);
  const byCity=!!r&&r===pr&&!direct.includes(r.name);
  const crumbs=[null,...(pr?[pr]:[]),...(r&&r!==pr?[r]:[])];
  $('crumbs').innerHTML=crumbs.map(a=>regionButton(a,a?esc(a.short):glyphBox('pin')+'中国')).join(glyphBox('right'));
  const number=list.filter(p=>p.xy).length;
  if(visitPreview){renderVisit();return;}
  if(planning){renderPlanner();return;}
  let html='<div id="sideTop">'+ridges+'<h1>'+esc(r?r.name:'我的足迹')+'</h1>';
  if(r)html+='<small>'+esc(year||'全部年份')+'　·　'+placeText(tr.length,places.length)+'</small>';
  const details=r?AtlasView.info(r,list):null;
  if(!r)html+=metrics([[stats.provinces+'<em>/ 34</em>','点亮省份'],[stats.cities,'点亮城市'],[list.length,'精选照片']]);
  else html+=AtlasView.side(details,stats.cities);
  if(!r){
    html+='<div class="track"><i style="width:'+stats.provinces/34*100+'%"></i></div><div class="row" style="margin-top:7px"><small>探索进度 '+(stats.provinces/34*100).toFixed(1)+'%</small><button data-act="stats" class="link">全部统计'+icon('right')+'</button></div>';
  }else html+='<div class="row areaFoot"><small>按拍摄记录整理</small><button class="link" data-act="stats">足迹详情'+icon('right')+'</button></div>';
  html+='</div><div class="sidebody">';
  if(!r&&window.AtlasMedals)html+='<section id="recordShelf" aria-label="山河之最"><h3>山河之最</h3><small>正在整理历年纪录…</small></section>';
  drawerRows=[];
  const link=g=>{drawerRows.push(g);return ' data-group="'+(drawerRows.length-1)+'"';};
  if(byCity)html+=AtlasView.cityGallery(details,tr,link);
  if(r&&places.length&&(historyMode||places.length<list.length)&&!tr.length)html+='<button class="link" data-act="placeAlbum">'+glyphBox('gallery')+' 查看点亮此地的 '+places.length+' 张照片'+icon('right')+'</button>';
  if(r&&(year||confirmed)){
    const total=source.photos.filter(p=>inScope(p,r)).length;
    if(total>list.length)html+='<button class="link" data-all-years="true" data-area-album="'+r.code+'">查看全部年份的 '+total+' 张精选'+icon('right')+'</button>';
  }
  const upcoming=!historyMode||confirmed?[]:candidateList();
  if(upcoming.length){
    const top=upcoming.filter(g=>g.priority===0).length;
    html+='<button class="planJump" data-act="plans">'+glyphBox('route')+'<span><b>'+upcoming.length+' 组行程待确认</b><small>'+(top?'优先看 '+top+' 组旅行线索':'查看照片时间与地点')+'</small></span>'+glyphBox('right')+'</button>';
  }
  if(historyMode&&tr.length){
    html+='<section class="visitLinks"><div class="row"><h3>已计入行程</h3><button class="link" data-act="tripList">全部 '+tr.length+icon('right')+'</button></div>'+
      tripRows(recentTrips(tr).slice(0,confirmed?4:2),true)+'</section>';
  }
  if(!r&&confirmed&&stats.provinces){
    const visited=map.provinces.filter(p=>map.lit.has(p.code));
    html+='<section class="visitLinks"><div class="row"><h3>探索已到访地区</h3><button data-act="stats" class="link">全部 '+visited.length+icon('right')+'</button></div>'+
      '<div class="chiprow">'+regionList(visited.slice(0,6))+'</div></section>';
  }
  if(!byCity)html+=AtlasView.localGallery(details,link);
  if(list.length&&number<list.length)html+='<button class="link"'+link(list.filter(p=>p.xy))+' '+(number?'':'disabled')+'>'+number+' 张已定位</button>'+(number<list.length?'　<button class="link muted"'+link(list.filter(p=>!p.xy))+'>'+ (list.length-number)+' 张未定位</button>':'');
  if(!list.length&&(!byCity||!stats.cities))html+='<p class="hint">'+(confirmed?'此范围暂无计入行程的精选照片。可切换到全部精选，或在行程与地点中确认到访记录。':'所选区域和年份暂无精选照片。')+'</p>';
  if(source.notice)html+='<p class="hint">'+esc(source.notice)+'</p>';
  html+='</div><div class="sidefoot intakeFoot"><button data-act="library" id="intake" hidden></button></div>';
  mount($('side'),html);
  if(!r)window.AtlasMedals?.showRecords();
  showIntake();
}
function recentTrips(rows){
  const recent=t=>visitMonths(t).at(-1)||'';
  return [...rows].sort((a,b)=>recent(b).localeCompare(recent(a)));
}
function visitCover(t,rows){
  return rows.find(p=>p.id===t.cover)||(rows.length?cover(rows):null);
}
function tripRows(rows,illustrated=false){
  return rows.map(t=>{
    const list=yearRows(t),lead=illustrated&&visitCover(t,list);
    const badge=lead?thumb(lead):glyphBox('flag');
    return '<button class="item visitEntry" data-trip="'+esc(t.id)+'" title="查看 '+esc(t.name)+'">'+badge+
      '<span><b>'+esc(t.name)+'</b><small>'+esc(visitLabel(t))+' · '+esc(t.city||t.province||'主目的地待补')+'</small>'+
      (illustrated?'<small>'+(list.length?list.length+' 张精选':'暂无精选照片')+'</small>':'')+
      '</span>'+glyphBox('right')+'</button>';
  }).join('');
}
function visitList(){
  const rows=recentTrips(trips.filter(t=>inScope(t,map.active)));
  dialog('已计入行程',tripRows(rows,true),'visitList',
    (map.active?.name||'全国')+' · '+(year||'全部年份')+' · 共 '+rows.length+' 次，按主目的地统计');
}

function dialog(title,html,cls='',sub=''){
  closePop();map.hideHover();
  modal.className=cls;
  mount($('content'),'<div class="row dialoghead"><div><h2>'+esc(title)+'</h2><small id="dialogInfo">'+esc(sub)+'</small></div><button title="关闭  Esc" data-act="close">'+icon('close')+'</button></div>'+html);
  if(!modal.open)modal.showModal();
  modal.scrollTop=0;
}
function closeModal(){
  if(modal.open)modal.close();
}
function openJournal(region=map.active){
  const scoped=source.photos.filter(p=>inScope(p,region));
  M4Album.open({wall:true,region:scoped.length?region:null,year:scoped.some(inYear)?year:''});
}
function albumView(rows){
  if(!rows.length){toast('所选范围暂无精选照片');return;}
  const regional=photos.filter(p=>inScope(p,map.active));
  if(!confirmed&&!planning&&!visitPreview&&rows.length===regional.length&&rows.every((p,i)=>p===regional[i]))openJournal();
  else M4Album.open({rows,year});
}
function locate(p){
  if(!p?.xy)return;
  map.closeSpread();
  focusVisitRows([p]);
  closeModal();enablePhotoPins();map.active=map.regions.find(r=>r.name===p.city&&inScope(p,r))||map.provinces.find(r=>r.name===p.province)||null;
  // Focus within roughly eight kilometers of a precise point. Keep city-level zoom for city-only locations.
  renderSide();map.fly(p,p.cityCenter?26:map.w*110/8/map.base.s);map.mark(true);
}
function showGroup(rows){
  const group=rows.filter(p=>p.xy);
  if(group.length<2){locate(group[0]);return;}
  focusVisitRows(rows);
  const box=[Infinity,Infinity,-Infinity,-Infinity];
  for(const {xy:[x,y]} of group){
    box[0]=Math.min(box[0],x);box[1]=Math.min(box[1],y);
    box[2]=Math.max(box[2],x);box[3]=Math.max(box[3],y);
  }
  if(box[2]-box[0]+box[3]-box[1]<.002){locate(cover(group));return;}
  closeModal();enablePhotoPins();map.focus=null;
  map.active=map.cities.find(r=>group.every(p=>inScope(p,r)))||map.provinces.find(r=>group.every(p=>inScope(p,r)))||null;
  const target=map.fit(box,90,103);
  target.s=Math.min(target.s,map.base.s*130);
  if(!map.active&&target.s<map.base.s)map.home();else map.move(target);
  renderSide();
}
function stats(){
  const region=map.active,rows=trips.filter(t=>inScope(t,region)),sel=photos.filter(p=>inScope(p,region));
  const support=placePhotos.filter(p=>inScope(p,region));
  const s=stat(rows,support);
  const unseen=map.provinces.filter(r=>!map.lit.has(r.code)),seen=map.provinces.filter(r=>map.lit.has(r.code));
  let html=metrics([[s.cities,'点亮城市'],[sel.length,'精选照片'],[sel.filter(p=>p.xy).length,'已定位照片']]);
  const record=M5Regions.summary(sel).label;
  const prior=s.first&&s.first===s.last?monthLabel(s.first):s.first?('首次记录 '+monthLabel(s.first)+'　最近记录 '+monthLabel(s.last)):'';
  html+='<p class="summary">'+(historyMode?rows.length+' 次计入行程　·　':'')+sel.length+' 张精选　·　'+sel.filter(p=>p.xy).length+' 张已定位'+
    (record||prior?'<br>'+esc(record||prior):'')+'</p>';
  if(support.length)html+='<button class="link" data-act="placeAlbum">'+glyphBox('gallery')+' 查看点亮区域的 '+support.length+' 张照片'+icon('right')+'</button>';
  if(!region){
    if(seen.length)html+='<h3>已点亮 '+seen.length+'</h3><div class="regions">'+regionList(seen)+'</div>';
    html+='<h3 class="section">尚未点亮 '+unseen.length+'</h3><div class="regions">'+regionList(unseen)+'</div>';
  }
  if(historyMode&&rows.length)html+='<h3 class="section">已计入的行程</h3>'+tripRows(rows);
  html+='<p class="hint">'+(confirmed?'本视图只显示已计入行程的主目的地。':'已收录照片的可靠拍摄地与已计入的主目的地合并点亮。')+'时间以有可靠地点的精选拍摄记录为准，缺少记录时参考已确认的地点或补录年月。</p><button class="link" data-act="journeys">补录与修正地点'+icon('next')+'</button>';
  dialog(region?.name||'中国旅行统计',html,'',year||'全部年份');
}
function showTrip(t){
  const origin=visitPreview?.origin||{
    scope:map.active,confirmed,planning,routeId,planDay,planScope,photos:map.layers.photos,heat:map.layers.heat,
    popup:isOpen()?(modal.className==='visitList'?'list':'stats'):'',
    modalTop:modal.scrollTop,top:$('side').querySelector('.sidebody')?.scrollTop||0
  };
  closeModal();closePop();
  if(routeId)resetRoute();
  planning=false;confirmed=true;
  $('workspace').classList.remove('hide');
  visitPreview={id:t.id,day:null,origin};
  visitDay(-1);
}
function returnFromVisit(){
  const prev=leaveVisit();
  if(!prev)return;
  closeModal();closePop();
  confirmed=prev.confirmed;planning=prev.planning;
  if(prev.routeId&&source.suggestions.some(g=>g.id===prev.routeId&&inVisitYear(g))){
    showRoute(prev.routeId,prev.planDay);planScope=prev.planScope;
  }
  else{map.select(prev.scope);update();}
  $('side').querySelector('.sidebody').scrollTop=prev.top;
  if(prev.popup==='list')visitList();
  if(prev.popup==='stats')stats();
  if(prev.popup)modal.scrollTop=prev.modalTop;
}
function focusVisitRows(rows){
  if(!visitPreview||visitPreview.day===null||rows.every(p=>captureDay(p)===visitPreview.day))return;
  const days=new Set(rows.map(captureDay));
  visitPreview.day=days.size===1?captureDay(rows[0]):null;
  update();
}
function visitDay(i){
  const visit=activeVisit();
  if(!visit||i!==-1&&!visit.days[i])return;
  const scroll=i<0?0:$('side').querySelector('.sidebody')?.scrollTop||0;
  visitPreview.day=i===-1?null:captureDay(visit.days[i][0]);
  map.active=null;map.focus=null;enablePhotoPins();
  update();
  $('side').querySelector('.sidebody').scrollTop=scroll;
  const located=photos.filter(p=>p.xy);
  if(!located.length){
    // Never borrow coordinates from another day. Without exact positions, zoom to the shared region.
    const common=photos.length&&(map.cities.find(c=>photos.every(p=>inScope(p,c)))||
      map.provinces.find(r=>photos.every(p=>inScope(p,r))));
    map.select(common||(!photos.length&&visit.region)||null);
    renderSide();
    $('side').querySelector('.sidebody').scrollTop=scroll;
    return;
  }
  if(located.length===1){map.fly(located[0],24);return;}
  const bounds=[Infinity,Infinity,-Infinity,-Infinity];
  for(const {xy:[x,y]} of located){
    bounds[0]=Math.min(bounds[0],x);bounds[1]=Math.min(bounds[1],y);
    bounds[2]=Math.max(bounds[2],x);bounds[3]=Math.max(bounds[3],y);
  }
  if(bounds[2]-bounds[0]+bounds[3]-bounds[1]<.002){map.fly(cover(located),24);return;}
  const target=map.fit(bounds,90,106);
  target.s=Math.min(target.s,map.base.s*148);
  map.move(target,530);
}
function renderVisit(){
  const visit=activeVisit();
  if(!visit)return;
  const {t,rows,days,region}=visit;
  const lead=visitCover(t,rows);
  const title=distinct([t.province,t.city,t.area,t.spot]).join(' · ');
  const basis={photo:'拍摄时间',manual:'手动补录',legacy:'原有记录'}[t.visitSource];
  const caption='<b>'+esc(t.name)+'</b><small>'+esc(visitLabel(t))+
    (basis?' · '+basis:'')+'</small>';
  const selected=visitPreview.day;
  const back=visitPreview.origin.popup==='list'?'返回行程列表':visitPreview.origin.popup?'返回统计':'返回上一级';
  drawerRows=[rows];
  let html='<div class="routeTop visitHead"><div class="row"><button class="link" data-act="tripBack">'+icon('back')+back+
    '</button><small class="gold">'+esc(t.kind||'行程')+' · 已计入</small></div>'+
    (lead?'<button class="hero" data-group="0" aria-label="打开行程相册">'+thumb(lead)+'<span class="caption">'+caption+'</span></button>':
      '<div class="visitText">'+caption+'</div>')+
    '<button class="visitDestination" title="'+esc(title)+'" data-act="tripDestination" '+(region?'':'disabled')+'>'+icon('pin')+
    '<span><small>主目的地</small>'+esc(title||'地点待补')+'</span>'+(region?icon('fit'):'')+'</button></div>';
  html+='<div class="sidebody visitDetail">';
  if(days.length){
    html+='<div class="row"><h3>拍摄日历</h3><button class="link" data-act="tripAll" aria-pressed="'+(selected===null)+'">'+(year?'当前年份':'整趟行程')+icon('fit')+'</button></div>'+
      '<p class="hint">点日期在地图查看，点缩略图打开当天相册。</p><div class="daylist tripDays">';
    for(const [i,group] of days.entries()){
      const day=captureDay(group[0]),active=day===selected;
      const name=fdate(day);
      const locations=distinct(group.map(display)).join(' · ');
      const located=group.filter(p=>p.xy).length;
      drawerRows.push(group);
      html+='<div class="dayrow '+(active?'chosenDay':'')+'"><button data-trip-day="'+i+'" aria-pressed="'+active+'" title="'+esc(locations)+'">'+
        '<small>'+esc(name)+'</small><b>'+esc(locations)+'</b><small>'+(located?located+' 张已定位':'未定位')+'</small></button>'+
        '<button class="dayCover" data-group="'+(i+1)+'" aria-label="打开'+esc(name)+'相册">'+thumb(cover(group))+'<span>'+group.length+' 张</span></button></div>';
    }
    html+='</div>';
    const missing=rows.filter(p=>!p.xy);
    if(missing.length){
      drawerRows.push(missing);
      html+='<button class="link visitMissing" data-group="'+(drawerRows.length-1)+'">'+missing.length+' 张未定位，查看照片'+icon('right')+'</button>';
    }
  }else html+='<p class="hint">'+(source.visitPhotos.has(t.id)?
    '当前年份没有拍摄时间可核实的精选照片。切换到「全部年份」后可查看关联照片。':
    '本次行程没有关联的精选照片。主目的地已计入统计，不显示照片轨迹。')+'</p>';
  html+='<p class="hint">行程视图仅点亮主目的地。切换到全部精选可查看照片点亮的沿途地区。</p></div>'+
    '<div class="sidefoot">'+(rows.length?'<button class="cta" data-act="tripAlbum">'+icon('gallery')+(year?'当前相册':'整趟相册')+' · '+rows.length+' 张</button>':'')+
    '<button data-act="journeys">打开行程与地点'+icon('next')+'</button></div>';
  mount($('side'),html);
}
let tipHit=null;
function tooltip(hit,x,y){
  const tip=$('tooltip');
  if(!hit){tip.hidden=true;tipHit=null;return;}
  if(tipHit!==hit){
    let html;
    if(hit==='south')html='点击查看南海诸岛';
    else{
      html=AtlasView.card(hit);
      if(hit.rows&&!map.spread&&!map.itinerary&&map.pinLevel()==='point'&&hit.rows.length>1){
        const n=captureSites(hit.rows).length;
        if(n>1)html+='<p class="spreadHint">点击展开 '+n+' 个拍摄点</p>';
      }
    }
    mount(tip,html);tipHit=hit;tip.hidden=false;
  }
  // Preview pins in the sidebar to keep the map clear. Use a pointer tooltip when the sidebar is collapsed.
  const dock=!!hit.rows&&!$('workspace').classList.contains('hide');
  if(dock){
    if(!tip.classList.contains('pinPreview')){
      tip.classList.add('pinPreview');
      $('workspace').append(tip);
      tip.style.removeProperty('left');tip.style.removeProperty('top');
    }
    return;
  }
  if(tip.classList.contains('pinPreview')){
    tip.classList.remove('pinPreview');$('scene').append(tip);
  }
  const w=tip.offsetWidth,h=tip.offsetHeight;
  tip.style.left=clamp(x+w+20>map.w?x-w-17:x+17,5,map.w-w-5)+'px';
  tip.style.top=clamp(y-h*.4,6,map.h-h-7)+'px';
}
function scale(zoom,k,atMax,atMin){
  const km=k*76,n=10**Math.floor(Math.log10(km)),size=(km>=5*n?5:km>=2*n?2:1)*n;
  $('scale').style.width=size/k+'px';$('scale').innerHTML='<span>约 '+(size>=1?size+' km':Math.round(size*1000)+' m')+'</span>';
  $('plus').disabled=atMax;$('minus').disabled=atMin;
}
async function localContextPack(id){
  const response=await call('localContextPack',canUnpackLayer()?{id,gzip:true}:{id});
  if(!response.gzip)return response;
  try{
    const data=await unpackLayer(response);
    return {...data,ok:true,id:response.id,attribution:response.attribution};
  }catch{
    // Fall back to plain data only on decompression failure. Do not retry missing or invalid assets.
    return call('localContextPack',{id});
  }
}
function localCredit(show){
  let text=$('localCredit');
  if(show&&!text){
    text=document.createElement('span');text.id='localCredit';
    text.textContent='OpenFreeMap · © OpenMapTiles · © OpenStreetMap 贡献者';
    $('credits').firstElementChild.append(text);
  }
  if(text)text.hidden=!show;
}
function spreadControls(state){
  let panel=$('pinSpread');
  if(!state){if(panel)panel.hidden=true;return;}
  if(!panel){
    panel=document.createElement('div');panel.id='pinSpread';
    panel.setAttribute('role','group');panel.setAttribute('aria-label','展开拍摄点');
    panel.innerHTML='<button id="spreadBack">'+icon('back')+'返回</button><strong></strong>'+
      '<span><button id="spreadPrev" aria-label="上一组拍摄点">'+icon('back')+'</button>'+
      '<small aria-live="polite"></small><button id="spreadNext" aria-label="下一组拍摄点">'+icon('next')+'</button></span>'+
      '<button id="spreadAlbum">'+icon('gallery')+'查看全部</button>';
    $('scene').append(panel);
    $('spreadBack').onclick=()=>{map.closeSpread(true);map.el.focus({preventScroll:true});};
    $('spreadPrev').onclick=()=>map.spreadPage(map.spread.page-1);
    $('spreadNext').onclick=()=>map.spreadPage(map.spread.page+1);
    $('spreadAlbum').onclick=()=>{
      const group=map.spread?.group;
      if(group)map.hooks.open(group.rows,group.lead,group.region);
    };
  }
  panel.hidden=false;
  panel.querySelector('strong').textContent=state.sites.length+' 个拍摄点 · '+state.group.rows.length+' 张';
  panel.querySelector('span').hidden=state.pages===1;
  panel.querySelector('small').textContent=(state.page+1)+' / '+state.pages;
  $('spreadPrev').disabled=!state.page;
  $('spreadNext').disabled=state.page===state.pages-1;
}
function options(){
  $('terrain').classList.toggle('on',map.layers.terrain);$('plain').classList.toggle('on',!map.layers.terrain);
  for(const b of document.querySelectorAll('[data-layer]')){
    b.querySelector('i')?.remove();b.setAttribute('aria-pressed',map.layers[b.dataset.layer]);
    if(map.layers[b.dataset.layer])b.insertAdjacentHTML('beforeend',glyphBox('check'));
  }
}
function closePop(){$('options').hidden=true;$('results').hidden=true;$('quickExplore').hidden=true;}
let searchGroups=[];
function search(){
  const q=$('query').value.trim().toLowerCase(),out=$('results');out.replaceChildren();searchGroups=[];
  if(!q){out.hidden=true;return;}
  const match=s=>s?.toLowerCase().includes(q);
  const exact=r=>r.name.toLowerCase()===q||r.short?.toLowerCase()===q;
  const areas=map.regions.filter(r=>match(r.name)||match(r.short)).sort((a,b)=>Number(exact(b))-Number(exact(a))).slice(0,10);
  searchGroups=getGroups(photos.filter(p=>match(p.spot)||match(p.area)),p=>JSON.stringify([p.province,p.city,match(p.spot)?p.spot:p.area])).slice(0,8);
  const tr=trips.filter(t=>match(t.name)).slice(0,5);
  out.innerHTML=areas.map(r=>{
    const n=exact(r)?source.photos.filter(p=>inScope(p,r)).length:0;
    const sub=map.isProvince(r)?'省级':esc(map.byCode.get(r.parent).short);
    const photoEntry=exact(r)&&n?'<button data-all-years="true" data-area-album="'+r.code+'">'+esc(r.name)+'相册<small>全部年份 · '+n+' 张精选</small></button>':'';
    return regionButton(r,esc(r.name)+'<small>'+sub+(map.lit.has(r.code)?' · 已点亮':'')+'</small>')+photoEntry;
  }).join('')+searchGroups.map(([p],i)=>'<button data-poi="'+i+'">'+esc(match(p.spot)?p.spot:p.area)+'<small>'+esc(p.city||p.province)+' · 相册</small></button>').join('')+tripRows(tr);
  if(historyMode&&!confirmed)out.innerHTML+=candidateList().filter(g=>match(g.name)).slice(0,5).map(g=>'<button data-route="'+esc(g.id)+'">'+esc(g.name)+'<small>待确认 · '+esc(visitLabel(g))+'</small></button>').join('');
  if(!out.children.length)out.innerHTML='<p class="summary">当前范围内没有匹配地点</p>';
  out.hidden=false;
}
function help(){
  dialog('地图操作指南','<ul><li>「山河之最」显示全部年份的实拍纪录，点击卡片可定位并返回原视图。选择省份后，在「行迹城市」查看各市风光。点击卡片按时间看照片，右上角可更换城市风景封面。顶部可打开旅行相册。点击照片图钉可浏览相应照片。按 Esc 逐级返回。右上角可按拍摄年份筛选，资料不全时单列「时间未知」。</li><li>旅行故事按城市、拍摄年份和日期间隔自动成册。在「整理相册」中可以合并，在单本相册里可以拆分。风景图鉴可只看纯风景。跨天的旅行故事按拍摄日分隔。点击照片，用方向键翻页，滚轮缩放。点「修改」可单独保存题材、照片类型、时间或地点。「同地重游」可打开这座城市的其他相册。缺拍摄日期时可在照片库的人工复核中选择「确定时间」，也可以只指定相册。相册收藏、封面和随笔独立保存。</li><li>金色表示已收录照片的可靠拍摄地或已确认并计入的到访地。仅凭推测地点无法点亮。</li><li>如需补录、纠错或查阅历史行程，可打开右上角的「地图样式与图层」。</li><li>悬停地区看代表照片和拍摄记录，点击进入地区。全国视角沿用山河印记的省级首图。放大后各市独立选图，只有展品时优先当地代表藏品。新收录的风景照可更新自动封面，手动固定的封面继续保留。城市里点击聚合图钉，可按实际坐标展开拍摄点，点「查看全部」可浏览整组照片。同一位置的照片合并显示。地图可双击已选地区继续放大。地区侧栏中可按年份打开照片。按 V 进入纯净观赏，按 Esc 返回。</li><li>拖动平移，滚轮缩放，右键打开快捷菜单。地图样式可调整光照、画质和水系。Home 返回全国，P 切换图钉，H 切换热力，B 收放侧栏，F11 全屏。</li></ul><p class="hint">省市边界来自高德开放平台 DataV 2021.5，地形晕渲来自 Natural Earth。高程源自 Mapzen Terrain Tiles（NOAA ETOPO1、USGS GMTED2010 与 SRTM），地形采用增强晕渲。湖岸参考 GSHHG，河流参考 Natural Earth，均为示意。局部道路、公园和地名仅覆盖部分区域，来源为 OpenFreeMap、© OpenMapTiles、© OpenStreetMap 贡献者。仅供本机学习验证。行政区、推断地点和近似比例尺仅作参考，地级图层在部分地区缺失。请勿公开分享个人照片或精确位置。</p>','','山河拾光 · v0.9.6');
}

let receiving=null;
function showIntake(){
  const s=receiving,el=$('intake');
  if(!el)return;
  if(!s||!s.expected||!s.watching){el.hidden=true;return;}
  let label=!s.running?'照片库已关闭':!s.watching?'自动接收已关':s.state==='已暂停'?'照片处理暂停':s.errors?'有待复核项':s.processed>=s.expected?'本批已核对':'自动接收中';
  const ok=s.running&&s.watching&&s.state!=='已暂停'&&!s.errors;
  el.hidden=false;
  el.title='本批网盘文件在照片库的已核对进度。点击打开照片库。';
  el.innerHTML='<span class="'+(ok?'activeStatus':'gold')+'">●　'+label+'</span><span>'+s.processed.toLocaleString('zh-CN')+' / '+s.expected.toLocaleString('zh-CN')+'</span>';
}
async function checkIntake(){
  try{receiving=await call('receiving');showIntake();}
  catch{if($('intake'))$('intake').hidden=true;}
}
async function sync(user=false,fromLibrary=false){
  // A request started before opening the library may miss the latest selection. Refresh again after it finishes.
  if(fromLibrary&&refreshing)await refreshing;
  if(!fromLibrary&&window.AtlasLibrary?.visible)return false;
  if(!map||map.quiet||refreshing||photoWriting||isOpen()&&!M4Album.canSync())return false;
  refreshing=refreshSnapshot(user,fromLibrary);
  try{return await refreshing;}finally{refreshing=null;}
}
async function refreshSnapshot(user,fromLibrary){
  $('sync').disabled=true;checkIntake();
  try{
    const r=await call('snapshot');
    if(!fromLibrary&&window.AtlasLibrary?.visible)return false;
    if(map.quiet||photoWriting||r.revision<source.revision||isOpen()&&!M4Album.canSync())return false;
    const change=r.revision!==source.revision;
    let added=[];
    if(change||fromLibrary){
      const last=$('side').querySelector('.sidebody')?.scrollTop;
      const visited=AtlasView.allLit(source);
      $('quickExplore').hidden=true;
      setSource(r);M4Album.refresh();
      $('side').querySelector('.sidebody').scrollTop=last||0;
      const current=AtlasView.allLit(r);
      added=map.regions.filter(region=>current.has(region.code)&&map.lit.has(region.code)&&!visited.has(region.code));
      if(added.length&&!isOpen())AtlasView.light(added);
    }
    if(isOpen())return true;
    if(added.length){
      const names=added.filter(r=>!map.isProvince(r)||!added.some(c=>c.parent===r.code)).map(r=>r.name);
      if($('firstLight').hidden)toast('新点亮 · '+names.slice(0,3).join('、')+(names.length>3?' 等 '+names.length+' 地':''));
    }else if(user||change)toast((change?'地图已更新':'已是最新')+' · '+r.photos.length+' 张精选');
    return true;
  }catch(e){complain(e);return false;}
  finally{$('sync').disabled=false;}
}
async function action(key){
  switch(key){
  case 'library':await window.AtlasLibrary.open();break;
  case 'journeys':await call(key);break;
  case 'plans':mode('candidates');break;
  case 'tripList':visitList();break;
  case 'placeAlbum':albumView(placePhotos.filter(p=>inScope(p,map.active)));break;
  case 'tripAll':visitDay(-1);break;
  case 'tripBack':returnFromVisit();break;
  case 'tripAlbum':if(visitPreview)albumView(activeVisit().rows);break;
  case 'tripDestination':{
    const region=activeVisit()?.region;
    if(region){map.select(region);renderSide();}
    break;
  }
  case 'returnPlans':resetRoute();map.select(planScope);update();break;
  case 'showRoute':showRoute(routeId,-1);break;
  case 'openJourney':if(routeId)await call('journeys',{candidate:routeId});break;
  case 'planBack':planPage--;renderPlanner();break;
  case 'planMore':planPage++;renderPlanner();break;
  case 'priority':onlyTop=!onlyTop;planPage=0;update();break;
  case 'stats':stats();break;
  case 'close':closeModal();break;
  }
}
function attach(){
  window.addEventListener('keydown',e=>{
    if(e.key!=='Escape'||!map.spread||map.quiet||isOpen()||$('m4Viewer')?.open||
      $('workspace').inert||$('workspace').hidden||!$('options').hidden||!$('results').hidden||
      !$('quickExplore').hidden||e.target.matches?.('input,select,textarea'))return;
    e.preventDefault();e.stopImmediatePropagation();$('spreadBack').click();
  },true);
  document.addEventListener('click',e=>{
    if(e.target.closest('#m4Album,#m4Viewer'))return;
    const b=e.target.closest('button');
    if(!e.target.closest('#searchBox'))$('results').hidden=true;
    if(!e.target.closest('#options,#style'))$('options').hidden=true;
    if(!b||b.disabled)return;
    const a=b.dataset;
    if(a.act)action(a.act).catch(complain);
    else if(a.areaYear&&map.active)M4Album.open({region:map.active,year:a.areaYear});
    else if(a.route)showRoute(a.route,-1);
    else if(a.tripDay!==undefined)visitDay(+a.tripDay);
    else if(a.day!==undefined)showRoute(routeId,+a.day);
    else if(a.areaAlbum!==undefined){
      const region=map.byCode.get(+a.areaAlbum);
      if(!region)return;
      $('query').value='';$('workspace').classList.remove('hide');
      if(a.allYears){mode('all');setYear('');selectRegion(region);}
      M4Album.open({region,year});
    }
    else if(a.region!==undefined){if(b.closest('#results'))$('workspace').classList.remove('hide');$('query').value='';selectRegion(map.byCode.get(+a.region)||null);}
    else if(a.group!==undefined)albumView(drawerRows[+a.group]);
    else if(a.trip!==undefined){const trip=trips.find(t=>String(t.id)===a.trip);if(trip)showTrip(trip);}
    else if(a.poi!==undefined){
      const group=searchGroups[+a.poi]||[];
      albumView(group);
    }
    else if(a.layer){map.layers[a.layer]=!map.layers[a.layer];options();map.refreshControls?.();map.mark(true);}
  });
  $('home').onclick=$('navMap').onclick=$('brand').onclick=goHome;
  $('navAlbums').onclick=()=>M4Album.open({wall:true,year});
  $('navMedals').onclick=()=>window.AtlasMedals?.open();
  $('historyMode').onclick=()=>{
    historyMode=!historyMode;
    $('mode').hidden=!historyMode;
    $('historyMode').setAttribute('aria-pressed',String(historyMode));
    $('historyMode').classList.toggle('on',historyMode);
    mode('all');drawYears();
  };
  $('plus').onclick=()=>map.zoom(1.67);$('minus').onclick=()=>map.zoom(1/1.67);
  $('sideToggle').title='收起 / 展开侧栏  B';
  $('sideToggle').onclick=()=>$('workspace').classList.toggle('hide');
  $('sync').onclick=()=>sync(true);
  $('help').onclick=help;
  $('full').onclick=()=>toggleFullscreen().catch(complain);
  $('style').onclick=()=>{options();$('options').hidden=!$('options').hidden;};
  $('terrain').onclick=$('plain').onclick=e=>{map.layers.terrain=e.currentTarget.id==='terrain';options();map.mark(true);};
  $('entire').onclick=()=>{map.active=null;map.focus=null;map.move(map.fit(map.entire,22,20));update();closePop();};
  $('query').oninput=search;$('query').onfocus=search;
  $('query').onkeydown=e=>{
    if(!$('results').hidden&&!e.isComposing&&e.key==='Enter')$('results').querySelector('button')?.click();
    if(!$('results').hidden&&e.key==='ArrowDown')$('results').querySelector('button')?.focus();
    if(e.key==='Escape'){$('query').blur();closePop();}
  };
  for(const b of $('mode').children)b.onclick=()=>mode(b.id);
  $('yearFilter').onchange=e=>{setYear(e.target.value);$('map').focus({preventScroll:true});};
  modal.oncancel=e=>{e.preventDefault();closeModal();};
  modal.onclick=e=>{if(e.target===modal)closeModal();};
  document.addEventListener('keydown',e=>{
    if($('m4Album').open||$('m4Viewer')?.open)return;
    if(e.isComposing||e.target.matches('input,select,textarea')||e.ctrlKey||e.altKey||e.metaKey)return;
    if(map.quiet)return;
    if(isOpen())return;
    switch(e.key){
      case '/':$('query').focus();break;
      case 'F11':$('full').click();break;
      case 'Home':goHome();break;
      case 'v':case 'V':if(!e.repeat)$('quiet').click();break;
      case 'b':case 'B':$('sideToggle').click();break;
      case '=':case '+':map.zoom(1.45);break;
      case '-':map.zoom(1/1.45);break;
      case 'Escape':
        if(!$('options').hidden||!$('results').hidden)closePop();
        else if(visitPreview){
          if(visitPreview.day!==null)visitDay(-1);
          else returnFromVisit();
        }
        else if(routeId)action('returnPlans');
        else if(planning)mode('all');
        else if(fullscreen)$('full').click();
        else if(map.active)selectRegion(map.active===map.province?null:map.province);
        else goHome();break;
      case 'ArrowUp':case 'ArrowDown':case 'ArrowLeft':case 'ArrowRight':{
        const v={...(map.target||map.view)},step=85/v.s;
        const [dx,dy]=map.offset(e.key==='ArrowLeft'?-step:e.key==='ArrowRight'?step:0,
          e.key==='ArrowUp'?-step:e.key==='ArrowDown'?step:0,1);
        v.x+=dx;v.y+=dy;
        map.move(v,160);break;
      }
      default:return;
    }
    e.preventDefault();
  });
  setInterval(()=>{if(!document.hidden)sync();},60000);
  setInterval(()=>{if(!document.hidden&&source?.landscapePending)sync();},12000);
  window.addEventListener('focus',()=>sync());
  checkIntake();setInterval(()=>{if(!document.hidden)checkIntake();},20000);
}
let started=false;
function canUnpackLayer(){
  return typeof DecompressionStream==='function'&&typeof Response==='function'&&typeof atob==='function';
}
async function unpackLayer(response){
  if(typeof response?.gzip!=='string')return response;
  const raw=atob(response.gzip),bytes=new Uint8Array(raw.length);
  for(let i=0;i<raw.length;i++)bytes[i]=raw.charCodeAt(i);
  const stream=new Blob([bytes]).stream().pipeThrough(new DecompressionStream('gzip'));
  const data=await new Response(stream).json();
  // Edition settings take priority over shared cached geometry.
  if(response.localContext===false)data.localContext=false;
  return data;
}
async function initialGeometry(){
  if(canUnpackLayer()){
    try{return await unpackLayer(await call('geometry',{packed:true}));}
    catch{/* Older WebViews and failed decompression can use the plain endpoint. */}
  }
  return call('geometry');
}
async function start(){
  if(started)return;started=true;
  try{
    const [geo,snap]=await Promise.all([initialGeometry(),call('snapshot')]);
    map=new ChinaMap($('map'),geo,{image,scale,tooltip,cover,inScope,areas:AtlasView.pins,
      localContext:()=>call('localContext'),localContextPack,
      credit:localCredit,spread:spreadControls,
      reset:()=>{planPage=0;if(planning&&!routeId)update();else renderSide()},region:selectRegion,open:(rows,lead,region)=>M4Album.open({rows,year,region})});
    locateCities();setSource(snap);attach();
    if(typeof installSceneControls==='function')installSceneControls(map);
    AtlasView.install(map);
    map.loadWater?.(call);
    map.draw();$('busy').hidden=true;document.body.dataset.ready='true';
    call('relief').then(r=>{
      if(!r.image){
        if(!map.terrainAtlas){$('terrain').disabled=true;map.layers.terrain=false;options();map.refreshControls?.();map.mark(true);}
        return;
      }
      const img=new Image();img.onload=()=>{map.relief=img;if(map.terrainMode==='plain')map.terrainMode='relief';map.onQuality?.();map.mark(true);$('earth').textContent=' · Natural Earth';};img.src=r.image;
    }).catch(complain);
  }catch(e){
    $('busy').textContent=e.message||'请检查本机地图和照片库。';
    const retry=document.createElement('button');retry.className='border';retry.textContent='重新载入';
    retry.onclick=()=>{started=false;retry.remove();start();};$('busy').append(retry);
  }
}
if(window.pywebview?.api?.call)start();else window.addEventListener('pywebviewready',start,{once:true});
````

</details>

<details>
<summary><code>m3/ui/library.js</code></summary>

````javascript
/* Mount the library on first use. Preserve filters, pagination, reviews and import jobs when returning to the map. */
(() => {
  'use strict';
  const el=id=>document.getElementById(id);
  const host=el('libraryHost'),tab=el('navLibrary');
  let panel=null,pending=false,leaving=false;
  const invoke=(action,payload={})=>window.pywebview.api.call('photoLibrary',{action,payload});
  function visible(on){
    if(on)dismissPhotoUndo();
    host.hidden=!on;
    el('workspace').inert=on;
    document.body.classList.toggle('libraryOpen',on);
    activateAtlasTab(on?'navLibrary':'navMap');
    if(on)host.focus({preventScroll:true});
  }
  function mount(){
    const root=host.attachShadow({mode:'open'});
    root.append(el('libraryTemplate').content.cloneNode(true));
    root.addEventListener('drop',e=>{
      e.preventDefault();
      if(!host.hidden && e.isTrusted && root.getElementById('reviewHub').hidden &&
         !root.querySelector('dialog[open]') && e.dataTransfer?.files?.length){
        window.chrome.webview.postMessageWithAdditionalObjects('FilesDropped',e.dataTransfer.files);
      }
    },true);
    root.addEventListener('click',e=>{if(e.target.closest('a[href]'))e.preventDefault();});
    return window.mountPhotoLibrary(root,invoke);
  }
  async function open(){
    if(pending||!host.hidden)return;
    pending=true;
    tab.setAttribute('aria-busy','true');
    try{
      if(!panel){
        // Acquire the library write queue on entry. A failed request leaves the map usable.
        const result=await invoke('open');
        if(!result?.ok)throw Error(result?.error||'照片库未能打开');
        if(!pending)return;
        visible(true);
        panel=mount();
      }else{
        visible(true);
        await panel.resume();
      }
    }catch(error){visible(false);throw error;}
    finally{pending=false;tab.removeAttribute('aria-busy');}
  }
  // Isolate library shortcuts while letting the host handle navigation and window controls.
  host.addEventListener('keydown',e=>e.stopPropagation());
  host.addEventListener('click',e=>e.stopPropagation());
  document.addEventListener('keydown',e=>{
    if(!host.hidden&&e.target!==host&&e.key!=='F11')e.stopImmediatePropagation();
  },true);
  document.querySelector('header').addEventListener('click',async e=>{
    const target=e.target.closest('#navMap,#brand,#navAlbums,#navMedals');
    if(!target)return;
    if(host.hidden){pending=false;return;}
    e.preventDefault();e.stopImmediatePropagation();
    if(leaving)return;
    if(!panel?.canLeave()){toast('正在保存照片库的修改，请稍候');return;}
    // Block albums and photo edits during the transition until the outstanding snapshot request returns.
    leaving=true;host.inert=true;target.setAttribute('aria-busy','true');
    let ready=false;
    try{ready=await sync(false,true);}
    finally{
      target.removeAttribute('aria-busy');leaving=false;host.inert=false;
    }
    // Hide stale snapshots after failed sync so photos in the trash cannot resurface.
    if(!ready){
      if(el('toast').hidden)toast('照片库尚未同步，请稍后再试');
      return;
    }
    visible(false);
    if(target.matches('#navAlbums,#navMedals')&&!isOpen())target.click();
  },true);
  window.AtlasLibrary={open,get visible(){return !host.hidden;}};
})();
````

</details>

<details>
<summary><code>m3/ui/map.js</code></summary>

````javascript
'use strict';
// North-up Albers equal-area conic projection in degrees. The projected grid matches prepare_relief.  角度制 Albers 等面积圆锥投影，北向上。投影坐标与 prepare_relief 的格网一致。
const D=Math.PI/180, N=(Math.sin(25*D)+Math.sin(47*D))/2, C=Math.cos(25*D)**2+2*N*Math.sin(25*D), R=Math.sqrt(C-2*N*Math.sin(35*D))/N;
function project(lon,lat) {
  const a=(lon-105)*D*N,r=Math.sqrt(C-2*N*Math.sin(lat*D))/N;
  return [r*Math.sin(a)/D,(r*Math.cos(a)-R)/D];
}
const clamp=(a,min,max)=>Math.max(min,Math.min(max,a));
function geometryPath(polys) {
  const path=new Path2D(), box=[Infinity,Infinity,-Infinity,-Infinity];
  for(const polygon of polys) for(const ring of polygon) {
    let start=true;
    for(const vertex of ring) {
      const [x,y]=project(...vertex);
      if(start)path.moveTo(x,y);else path.lineTo(x,y);
      start=false;
      box[0]=Math.min(box[0],x);box[1]=Math.min(box[1],y);
      box[2]=Math.max(box[2],x);box[3]=Math.max(box[3],y);
    }
    path.closePath();
  }
  return {path,bounds:box};
}
function prep(r) {
  const shape=geometryPath(r.polys);
  const region={...r,...shape,xy:project(...r.anchor)};
  delete region.polys;
  return region;
}
const rectHit=(x,y,b)=>x>=b[0]&&x<=b[2]&&y>=b[1]&&y<=b[3];
const intersects=(a,b)=>a[0]<b[2]&&a[2]>b[0]&&a[1]<b[3]&&a[3]>b[1];
// Connect adjacent photos only when both have time and location. Filtering unknowns first would bridge gaps.  只连接相邻且有时间、位置的照片。不能先过滤未知项，否则会跨越缺口。
function itinerarySegments(photos){
  const segments=[];
  let part=null;
  for(const p of photos||[]){
    const xy=p?.xy;
    if(p?.cityCenter||!p?.taken||!String(p.taken).trim()||!Number.isFinite(xy?.[0])||!Number.isFinite(xy?.[1])){
      part=null;continue;
    }
    if(!part){part=[xy];segments.push(part);continue;}
    const prev=part[part.length-1];
    if(prev[0]!==xy[0]||prev[1]!==xy[1])part.push(xy);
  }
  return segments.filter(s=>s.length>1);
}
function groupPins(rows,point,limit,cover,focus=null,individual=false) {
  // Group photos at the same landmark, then search a screen grid for the closest existing pin. Preserve real anchors.  先按地点折叠同一景点，再用屏幕像素网格寻找最近且已经存在的图钉。保留真实锚点。
  const named=new Map(), groups=[],grid=new Map();
  const selected=focus==null?null:rows.find(p=>p.id===focus);
  if(selected)rows=[selected,...rows.filter(p=>p!==selected)];
  for(const p of rows){
    // City placeholders cannot pull GPS-tagged landmarks with the same name to the city center.  市级占位点不能把拥有真实 GPS 的同名景点吸附到中心。
    const key=!individual&&!p.cityCenter&&(p.spot||p.area)&&p.key?p.key:p.id;
    if(!named.has(key))named.set(key,[]);
    named.get(key).push(p);
  }
  for(const photos of named.values()){
    const lead=selected&&photos[0]===selected?selected:cover(photos),[x,y]=point(lead.xy), i=Math.floor(x/limit),j=Math.floor(y/limit);
    let near=null,dist=limit*limit;
    const domain=lead.cityCenter?'city:'+JSON.stringify([lead.province,lead.city])+':':'gps:';
    for(let u=i-1;u<=i+1;u++)for(let v=j-1;v<=j+1;v++){
      const others=grid.get(domain+u+':'+v);
      if(others)for(const g of others){
        const delta=(g.x-x)**2+(g.y-y)**2;
        if(delta<dist){near=g;dist=delta;}
      }
    }
    if(near) {for(const p of photos)near.rows.push(p);}
    else {
      const key=domain+i+':'+j,g={x,y,anchor:lead.xy,rows:photos};
      if(!grid.has(key))grid.set(key,[]);
      grid.get(key).push(g);groups.push(g);
    }
  }
  for(const g of groups){
    g.focused=!!selected&&g.rows[0]===selected;
    g.lead=g.focused?selected:cover(g.rows);
    g.trip=g.rows.some(p=>p.trip);
    const p=g.lead;
    g.anchor=p.xy;
    g.caption=(p.spot||p.area)&&g.rows.every(r=>r.key===p.key)?p.spot||p.area:'';
  }
  return groups;
}

// Expand only identical coordinates at a shared point. Keep administrative centers in their own display layer.  只有精确坐标相同才共用一个展开点。行政区中心属于独立的展示层。
function captureSites(rows){
  const groups=new Map();
  for(const p of rows){
    if(p.cityCenter||!p.xy?.every(Number.isFinite))return [];
    const k=p.xy.join(',');
    if(!groups.has(k))groups.set(k,[]);
    groups.get(k).push(p);
  }
  return [...groups.values()];
}

// Landmarks, polygons and lines belong only to the base map. Exclude them from photo indexes, covers, trips and region hits.
async function detailGeometry(data,needed=()=>true){
  const valid=xy=>Array.isArray(xy)&&xy.length===2&&xy.every(Number.isFinite)&&
    Math.abs(xy[0])<=180&&Math.abs(xy[1])<=90;
  let deadline=performance.now()+5;
  async function layer(rows,closed){
    const shapes=[],cells=new Map();
    let count=0;
    for(const coords of rows||[]){
      if(++count%128===0&&performance.now()>=deadline){
        await new Promise(resolve=>requestAnimationFrame(resolve));
        if(!needed())return [];
        deadline=performance.now()+5;
      }
      if(!Array.isArray(coords)||coords.length<(closed?4:2)||!coords.every(valid))continue;
      if(closed&&(coords[0][0]!==coords.at(-1)[0]||coords[0][1]!==coords.at(-1)[1]))continue;
      // Batch road segments by the grid cell of their first point. Compute bounds from every vertex.
      const key=!closed&&rows.length>500?
        Math.floor(coords[0][0]*100)*20000+Math.floor(coords[0][1]*100):null;
      let shape=key!==null&&cells.get(key);
      if(!shape){
        shape={path:new Path2D(),bounds:[Infinity,Infinity,-Infinity,-Infinity]};
        shapes.push(shape);
        if(key!==null)cells.set(key,shape);
      }
      const {path,bounds}=shape;
      coords.forEach(([lon,lat],i)=>{
        const [x,y]=project(lon,lat);
        if(i)path.lineTo(x,y);else path.moveTo(x,y);
        bounds[0]=Math.min(x,bounds[0]);bounds[1]=Math.min(y,bounds[1]);
        bounds[2]=Math.max(x,bounds[2]);bounds[3]=Math.max(y,bounds[3]);
      });
      if(closed)path.closePath();
    }
    for(const shape of shapes){
      const [x,y,r,b]=shape.bounds;
      shape.span=Math.max(r-x,b-y);
    }
    return shapes;
  }
  const places=[];
  for(const p of data.places||[]){
    if(!p||typeof p.name!=='string'||!p.name.trim()||!valid([p.lon,p.lat]))continue;
    places.push({xy:project(p.lon,p.lat),name:p.name.trim(),type:p.type});
  }
  const parks=await layer(data.parks,true);
  const lakes=needed()?await layer(data.lakes,true):[];
  const roads=needed()?await layer(data.roads,false):[];
  return needed()?{parks,lakes,roads,places,attribution:data.attribution===true}:null;
}

// The index stores display extents of public city areas. Select tiles locally without passing viewport coordinates or photos to the host.
class CityLayers{
  constructor(map,packs){
    this.map=map;
    this.index=[];
    for(const item of packs){
      if(!item||typeof item.id!=='string'||!Array.isArray(item.boxes)||
          !Number.isInteger(item.size)||item.size<1||item.size>3000000)continue;
      const boxes=[];
      for(const box of item.boxes){
        if(!Array.isArray(box)||box.length!==4||!box.every(Number.isFinite))continue;
        const [w,s,e,n]=box;
        if(w>=e||s>=n||w<70||e>142||s<0||n>57)continue;
        const points=[project(w,s),project(w,n),project(e,s),project(e,n)];
        const xs=points.map(p=>p[0]),ys=points.map(p=>p[1]);
        // Bounds use four tile corners. Allow roughly 55 meters for boundary curvature after projection.
        boxes.push([Math.min(...xs)-.0005,Math.min(...ys)-.0005,Math.max(...xs)+.0005,Math.max(...ys)+.0005]);
      }
      if(boxes.length)this.index.push({size:item.size,id:item.id,boxes});
    }
    this.cache=new Map();this.bytes=0;
    this.pending=new Set();this.failed=new Set();this.wanted=[];
  }
  targets(){
    const {map:m}=this,{x,y,s}=m.view;
    if(s<680||m.quiet)return [];
    const box=[...m.world(0,0),...m.world(m.w,m.h)],near=[];
    for(const item of this.index){
      if(this.failed.has(item))continue;
      let dist=Infinity;
      for(const b of item.boxes)if(intersects(box,b)){
        dist=Math.min(dist,(x-clamp(x,b[0],b[2]))**2+(y-clamp(y,b[1],b[3]))**2);
      }
      if(dist<Infinity)near.push({item,dist});
    }
    const result=[];
    let size=0;
    for(const {item} of near.sort((a,b)=>a.dist-b.dist)){
      if(size+item.size>6000000)continue;
      result.push(item);size+=item.size;
      if(result.length===6)break;
    }
    return result;
  }
  activate(){
    const layers=[this.map.local];
    for(const item of this.wanted){
      const layer=this.cache.get(item);
      if(!layer)continue;
      this.cache.delete(item);this.cache.set(item,layer);
      layers.push(layer);
    }
    const m=this.map;
    if(layers.length!==m.localLayers.length||layers.some((v,i)=>v!==m.localLayers[i])){
      m.localLayers=layers;m.cache=null;
    }
  }
  update(){
    const m=this.map,next=this.targets();
    const changed=next.length!==this.wanted.length||next.some((v,i)=>v!==this.wanted[i]);
    if(changed){this.wanted=next;this.activate();}
    if(changed||m.moving){
      clearTimeout(this.timer);this.timer=0;this.ready=false;
    }
    if(this.ready)this.pump();
    else if(!m.moving&&!this.timer&&next.some(item=>!this.cache.has(item))){
      this.timer=setTimeout(()=>{
        this.timer=0;this.ready=true;this.pump();
      },140);
    }
  }
  pump(){
    if(!this.ready||this.map.moving||this.map.animation||this.map.drag?.moved)return;
    for(const item of this.wanted){
      if(this.pending.size>=2)break;
      if(this.cache.has(item)||this.pending.has(item)||this.failed.has(item))continue;
      this.pending.add(item);
      this.load(item);
    }
  }
  async load(item){
    const m=this.map;
    const needed=()=>this.wanted.includes(item)&&!m.moving&&!m.animation&&!m.drag?.moved;
    try{
      const data=await m.hooks.localContextPack(item.id);
      if(!data?.ok||data.id!==item.id){this.failed.add(item);return;}
      if(!needed())return;
      const layer=await detailGeometry(data,needed);
      if(!layer||!needed())return;
      this.cache.set(item,layer);this.bytes+=item.size;
      // Enforce byte and item limits together. Evict the least recently used off-screen packages first.  目录字节上限与数量上限并用。优先淘汰已移出视窗且最久未用的包。
      for(const old of this.cache.keys()){
        if(this.cache.size<=6&&this.bytes<=6000000)break;
        if(this.wanted.includes(old))continue;
        this.cache.delete(old);this.bytes-=old.size;
      }
      this.activate();m.mark(true);
    }catch{
      this.failed.add(item);
    }finally{
      this.pending.delete(item);this.pump();
    }
  }
}

class ChinaMap {
  constructor(el,data,hooks) {
    this.el=el;this.ctx=el.getContext('2d');this.hooks=hooks;
    this.bg=document.createElement('canvas');
    this.buffer=document.createElement('canvas');
    this.test=document.createElement('canvas').getContext('2d');
    this.provinces=data.provinces.map(prep);this.cities=data.cities.map(prep);
    this.jd=geometryPath(data.jd).path;this.all=new Path2D();
    this.regions=[...this.provinces,...this.cities];
    for(const r of this.provinces)this.all.addPath(r.path);
    this.byCode=new Map(this.regions.map(r=>[r.code,r]));
    this.south=geometryPath([[[[105,2],[124,2],[124,25],[105,25]]]]).bounds;
    // Extend the main map south of Hainan and show the South China Sea in an inset. Full view restores a common scale.
    this.nation=[Math.min(...this.provinces.map(p=>p.bounds[0])),Math.min(...this.provinces.map(p=>p.bounds[1])),
      Math.max(...this.provinces.map(p=>p.bounds[2])),project(110,17.25)[1]];
    this.entire=[...this.nation];this.entire[3]=project(109,2.6)[1];
    this.pins=[];this.grids=new Map();this.layers={labels:true,photos:true,terrain:true,places:true};
    this.active=null;this.view=null;this.hover=null;this.photos=[];this.lit=new Set();this.itinerary=null;
    this.light='dawn';this.layers.heat=false;this.layers.grid=true;this.layers.water=true;
    this.rims=new Map();this.highlightId=this.highlightedPin=this.highlightedRegion=null;
    this.drag=null;this.focus=null;this.homeView=true;
    this.detailAvailable=data.localContext===true;
    this.bind();this.resize();
    new ResizeObserver(()=>this.resize()).observe(el);
  }
  fit(box,mx=35,my=38) {
    const [x,y,r,b]=box,width=r-x,height=b-y;
    const s=Math.min((this.w-2*mx)/Math.max(width,1e-7),(this.h-2*my)/Math.max(height,1e-7));
    return {s:clamp(s,.01,4800),x:(x+r)/2,y:(y+b)/2};
  }
  pixelRatio(){
    const cap=({low:1,medium:1.5,high:2})[this.effectiveQuality]||2;
    return Math.min(devicePixelRatio||1,cap);
  }
  resize(){
    const {clientWidth:w,clientHeight:h}=this.el;
    if(w<5||h<5)return;
    if(w===this.w&&h===this.h&&this.dpr===this.pixelRatio())return;
    const prev=this.base,d=this.dpr=this.pixelRatio();
    this.rims.clear();
    this.w=w;this.h=h;
    for(const c of [this.el,this.bg]){c.width=Math.round(w*d);c.height=Math.round(h*d);}
    this.base=this.nationalView();
    this.stop();this.hideHover();
    if(this.homeView||!prev)this.view={...this.base};
    else this.view=this.limit({...this.view,s:this.view.s*this.base.s/prev.s});
    this.cache=null;this.controls=null;this.mark(true);this.draw();
  }
  // Convert water area to pixels using the same scale on both axes in the north-up view.
  get compress(){return 1;}
  nationalView(){
    const {w,h}=this;
    const v=this.fit(this.nation,w<710?57:79,this.quiet?82:h<550?47:54);
    v.y-=(this.quiet?0:w<920?12:8)/v.s;
    return v;
  }
  transform(c,w=this.w,h=this.h){
    const v=this.view;
    c.translate(w/2,h/2);c.scale(v.s,v.s);c.translate(-v.x,-v.y);
  }
  screen([x,y]){
    const v=this.view;
    return [this.w/2+(x-v.x)*v.s,this.h/2+(y-v.y)*v.s];
  }
  offset(dx,dy,s=this.view.s){
    return [dx/s,dy/s];
  }
  world(x,y,v=this.view){
    const [dx,dy]=this.offset(x-this.w/2,y-this.h/2,v.s);
    return [v.x+dx,v.y+dy];
  }
  // Pull the camera back before approaching the destination. Keep camera motion separate from photo routes.
  glide(to,duration=1250){
    this.stop();this.hideHover();this.homeView=false;
    const src={...this.view},dst=this.target=this.limit(to),start=performance.now();
    if(!duration||matchMedia('(prefers-reduced-motion: reduce)').matches){
      this.view=dst;this.target=null;this.mark(true);return;
    }
    const span=Math.hypot(dst.x-src.x,dst.y-src.y),wide=Math.max(this.base.s,
      Math.min(src.s,dst.s,Math.min(this.w,this.h)*.62/Math.max(.001,span)));
    const step=now=>{
      const t=clamp((now-start)/duration,0,1),e=t*t*(3-2*t);
      const blend=4*e*(1-e),linear=(1-e)*Math.log(src.s)+e*Math.log(dst.s);
      const s=Math.exp(linear*(1-blend)+Math.log(wide)*blend);
      this.view={x:src.x+(dst.x-src.x)*e,y:src.y+(dst.y-src.y)*e,s};
      if(t<1)this.animation=requestAnimationFrame(step);
      else{this.view=dst;this.animation=0;this.target=null;}
      this.mark(true);
    };
    this.animation=requestAnimationFrame(step);
  }
  get z(){return this.view.s/this.base.s;}
  get maxScale(){
    // Allow a viewport about two kilometers wide for precise points or local detail. Otherwise keep city scale.
    return this.hasGPS||this.local?clamp(this.w*62,32000,96000):Math.min(this.base.s*260,4800);
  }
  get minScale(){return this.fit(this.entire,8,14).s*.85;}
  limit(v){
    v.s=clamp(v.s,this.minScale,this.maxScale);
    v.x=clamp(v.x,this.entire[0],this.entire[2]);v.y=clamp(v.y,this.entire[1],this.entire[3]);return v;
  }
  stop(){
    cancelAnimationFrame(this.animation);cancelAnimationFrame(this.wheelFrame);
    this.animation=this.wheelFrame=0;this.target=this.drag=null;this.wheelDelta=0;
  }
  move(to,duration=480,home=false){
    this.stop();this.hideHover();this.homeView=home;
    const src={...this.view},dst=this.target=this.limit(to),start=performance.now();
    if(matchMedia('(prefers-reduced-motion: reduce)').matches)duration=0;
    const step=time=>{
      // Zoom logarithmically and interpolate screen offsets to keep the geographic point under the wheel fixed.  在对数比例上变焦，按屏幕位移插值，滚轮下的地理锚点不漂移。
      const t=duration?clamp((time-start)/duration,0,1):1,e=1-(1-t)**3;
      const s=t===1?dst.s:src.s*(dst.s/src.s)**e;
      const u=Math.abs(dst.s-src.s)<1e-9?e:(s-src.s)/(dst.s-src.s);
      this.view={s,x:(src.x*src.s*(1-u)+dst.x*dst.s*u)/s,y:(src.y*src.s*(1-u)+dst.y*dst.s*u)/s};
      if(t<1)this.animation=requestAnimationFrame(step);else{this.target=null;this.animation=0;}
      this.mark(true);
    };
    if(duration)this.animation=requestAnimationFrame(step);else step(start);
  }
  home(){this.move({...this.base},440,true);}
  select(region){
    this.closeSpread();
    this.active=region;this.focus=null;
    if(!region)return this.home();
    const single=this.isProvince(region)&&!this.cities.some(c=>c.parent===region.code);
    const box=region.code===460000?geometryPath([[[[108.4,17.8],[111.25,17.8],[111.25,20.3],[108.4,20.3]]]]).bounds:region.bounds;
    const v=this.fit(box,Math.min(96,this.w*.16),Math.min(74,this.h*.14));
    v.s=Math.max(this.base.s*(single?3.3:1.6),v.s);
    if(Math.hypot(v.x-this.view.x,v.y-this.view.y)*this.view.s>this.w*.82)this.glide(v,850);else this.move(v);
  }
  fly(p,zoom=19){
    if(!p.xy)return;
    this.closeSpread();
    this.focus=p.id;const [x,y]=p.xy;
    const s=p.cityCenter?zoom*this.base.s:Math.max(this.view.s,zoom*this.base.s);
    this.move({x,y,s});
  }
  zoom(factor,px=this.w/2,py=this.h/2){
    if(this.spread)this.closeSpread();
    const v=this.target||this.view, [x,y]=this.world(px,py,v);
    const s=this.limit({...v,s:v.s*factor}).s;
    if(factor<1&&this.active&&s/this.base.s<=1.29){
      this.active=null;this.focus=null;this.hooks?.reset?.();
    }
    const [dx,dy]=this.offset(px-this.w/2,py-this.h/2,s);
    this.move({x:x-dx,y:y-dy,s},160);
  }
  mark(geo=false){
    if(geo)this.dirty=true;
    if(!this.frame)this.frame=requestAnimationFrame(()=>this.draw());
  }
  isProvince(region){return region.parent===100000;}
  get province(){return !this.active?null:this.isProvince(this.active)?this.active:this.byCode.get(this.active.parent);}
  update(photos,lit,options){
    this.closeSpread();
    this.photos=photos;this.lit=lit;Object.assign(this.layers,options);
    this.hasGPS=photos.some(p=>p.xy&&!p.cityCenter&&Number.isFinite(p.lon)&&Number.isFinite(p.lat));
    this.view=this.limit(this.view);
    this.highlightId=this.highlightedPin=this.highlightedRegion=null;
    if(this.itinerary)this.layers.heat=false;
    this.refreshControls?.();this.hideHover();this.mark(true);
  }
  // Group by province nationally and by city on zoom. Preserve point locations for selected photos, read-only previews and historical routes.
  pinLevel(){
    if(this.focus!=null||this.itinerary||!this.hooks?.areas)return 'point';
    if(this.active&&!this.isProvince(this.active))return 'point';
    if(this.active&&this.cities&&!this.cities.some(c=>c.parent===this.active.code))return 'point';
    if(this.z>=12)return 'point';
    return this.active||this.z>=2.65?'city':'province';
  }
  visible(r) {
    return intersects(this.visibleBox,r.bounds);
  }
  grid(c){
    const v=this.view,delta=this.z>45?.2:this.z>14?1:this.z>3?2:5;
    c.strokeStyle=this.layers.terrain?'#85c2c51a':'#85c2c512';c.lineWidth=.74/v.s;
    if(this.grids.has(delta)){c.stroke(this.grids.get(delta));return;}
    const path=new Path2D();
    for(let lon=55;lon<=155;lon+=delta){
      for(let lat=-9;lat<=70;lat+=1) {
        const [x,y]=project(lon,lat);
        if(lat===-9)path.moveTo(x,y);else path.lineTo(x,y);
      }
    }
    for(let lat=-5;lat<70;lat+=delta) {
      for(let lon=45;lon<166;lon+=1){
        const [x,y]=project(lon,lat);
        if(lon===45)path.moveTo(x,y);else path.lineTo(x,y);
      }
    }
    this.grids.set(delta,path);c.stroke(path);
  }
  async loadLocal(){
    if(!this.detailAvailable||!this.hooks.localContext)return;
    this.detailAvailable=false;
    try{
      const data=await this.hooks.localContext();
      if(!data?.ok)return;
      this.local=await detailGeometry(data);
      this.localLayers=[this.local];
      if(Array.isArray(data.packs)&&this.hooks.localContextPack)this.cityLayers=new CityLayers(this,data.packs);
      this.cache=null;this.mark(true);
    }catch{ /* If local detail is unavailable, retain the terrain, water and photos. */ }
  }
  paintLocal(c){
    const s=this.view.s;
    if(!this.localLayers||s<420)return;
    const alpha=clamp((s-420)/1150,0,1);
    c.save();c.clip(this.all,'evenodd');
    c.globalAlpha=alpha;
    // Project lines once and clip to the viewport. Keep rendering independent of geographic queries during zoom.
    const visible=shape=>s*shape.span>=2&&this.visible(shape);
    const visiblePath=field=>{
      const path=new Path2D();
      for(const layer of this.localLayers)for(const shape of layer[field]){
        if(visible(shape))path.addPath(shape.path);
      }
      return path;
    };
    const areas=(field,fill,rim)=>{
      const path=visiblePath(field);
      c.fillStyle=fill;c.strokeStyle=rim;c.lineWidth=.88/s;
      // Fill outer rings and holes together with the even-odd rule to cut out islands and park openings.  岛屿或公园内孔和外轮廓共同填充，按奇偶环扣除空白部分。
      c.fill(path,'evenodd');c.stroke(path);
    };
    areas('parks','#346d59','#68a77e9e');
    if(this.layers.water)areas('lakes','#146588','#6cb8c7');
    if(this.localLayers.some(layer=>layer.roads.length)){
      const roads=visiblePath('roads');
      const width=clamp(1+Math.log2(Math.max(1,s/2200))*.36,1,3.6);
      if(!this.moving){
        c.strokeStyle='#071e2e8a';c.lineWidth=(width+1.6)/s;
        c.stroke(roads);
      }
      c.strokeStyle='#d3c49ab3';c.lineWidth=width/s;
      c.stroke(roads);
    }
    c.restore();
  }
  land(c){
    const {s}=this.view,h=this.province;
    const visi=this.provinces.filter(r=>this.visible(r)), terrain=this.layers.terrain;
    const activeCity=this.active&&this.active!==h?this.active:null;
    c.lineJoin='round';c.lineCap='round';
    if(this.z<10&&terrain){
      // Draw the dark base, lit rim and shoreline glow from one outline. Shadows sit beneath land and ignore hit testing.
      const depth=clamp(3.2/this.z,1.2,3.2)/s;
      c.save();
      c.translate(-depth*.3,depth);
      c.fillStyle='#05141edb';c.fill(this.all);
      c.translate(depth*.45,-depth*1.28);
      c.fillStyle='#87b8b4';c.fill(this.all);
      c.restore();
    }
    const mineral=c.createLinearGradient(-24,-18,16,19);
    mineral.addColorStop(0,'#427d77');mineral.addColorStop(.48,'#285960');mineral.addColorStop(1,'#173c50');
    const neutral=['#284654','#2a4d5b','#315561','#2d4859'];
    const washes=['#74c5a916','#133d5521','#72a8cd13','#2646651b'];
    const base=r=>neutral[(r.code/10000|0)%4];
    c.fillStyle=terrain?mineral:'#243c4d';c.fill(this.all);
    // Reserve gold for regions marked lit by trip statistics. Use cool outlines for hover and selection.
    const close=clamp(Math.log2(this.z/9)/2.8,0,1);
    const amber=r=>{
      const [x,y,a,b]=r.bounds,g=c.createLinearGradient(x,y,a,b);
      const blend=(day,night)=>'rgb('+day.map((v,i)=>Math.round(v*(1-close)+night[i]*close)).join(',')+')';
      g.addColorStop(0,blend([247,210,144],[116,95,62]));
      g.addColorStop(.5,blend([208,157,89],[90,78,55]));
      g.addColorStop(1,blend([151,93,49],[54,57,51]));
      return g;
    };
    const detailed=new Set(this.cityRows.map(r=>r.parent));
    const golden=[...visi.filter(r=>!detailed.has(r.code)),...this.cityRows].filter(r=>this.lit.has(r.code));
    for(const r of visi){
      if(!detailed.has(r.code)&&this.lit.has(r.code))continue;
      c.fillStyle=terrain?washes[(r.code/10000|0)%4]:base(r);
      c.fill(r.path,'evenodd');
    }
    if(terrain&&golden.length&&this.z<18){
      // Draw all shadows before filling regions to prevent adjacent highlights from darkening each other.
      c.save();c.translate(-.55/s,2.3/s);
      c.fillStyle='#4229189c';
      for(const r of golden)c.fill(r.path,'evenodd');
      c.restore();
    }
    const near=clamp((s-500)/2300,0,1);
    c.save();c.globalAlpha=1-near*.82;
    for(const r of golden){
      c.fillStyle=amber(r);c.fill(r.path,'evenodd');
    }
    c.restore();
    if(terrain&&(this.relief||this.terrainAtlas)&&s<6000){
      c.save();c.clip(this.all);
      const level=Math.max(0,Math.log2(this.z));
      c.imageSmoothingQuality=this.moving?'low':'high';
      // The elevation grid is fixed. Fade it at high zoom to hide coarse sampling artifacts.
      if(this.terrainAtlas){
        c.globalAlpha=clamp(.88-level*.087,.16,.88)*clamp((6000-s)/3600,0,1);
        c.drawImage(this.terrainAtlas,-32,-24,64,57.6);
      }else{
        c.globalCompositeOperation='overlay';
        c.globalAlpha=clamp(.86-level*.126,.10,.86)*clamp((6000-s)/3600,0,1);
        c.drawImage(this.relief,-32,-24,64,57.6);
      }
      c.restore();
    }
    if(this.layers.water)this.paintWater?.(c);
    if(h){
      c.fillStyle='#05162283';
      for(const r of visi)if(r!==h)c.fill(r.path,'evenodd');
    }
    if(close>0&&terrain){
      c.save();
      c.clip(this.all);
      const cx=this.view.x,cy=this.view.y;
      const vignette=c.createRadialGradient(cx,cy,0,cx,cy,Math.max(this.w,this.h)*.66/s);
      vignette.addColorStop(0,'#49707b24');vignette.addColorStop(1,'#031729a8');
      c.globalAlpha=close;
      c.fillStyle=vignette;c.fill(this.all);
      c.restore();
    }
    if(activeCity){
      c.save();c.clip(h.path,'evenodd');c.fillStyle='#0a22382b';c.fill(h.path,'evenodd');c.restore();
      c.save();c.globalAlpha=1-near*.90;
      c.fillStyle=this.lit.has(activeCity.code)?'#ffce7e3d':'#69cfc842';c.fill(activeCity.path,'evenodd');
      c.restore();
    }
    this.paintLocal(c);
    if(close>0&&this.layers.grid){
      // Show a uniformly spaced projected grid up close without inventing roads or places.
      const [x,y,a,b]=this.visibleBox;
      const step=2**Math.round(Math.log2(100/s)),tick=2.7/s;
      c.save();c.clip(this.all);c.globalAlpha=close*(1-near*.75);
      c.beginPath();
      for(let i=Math.ceil(x/step)*step;i<a;i+=step){c.moveTo(i,y);c.lineTo(i,b);}
      for(let j=Math.ceil(y/step)*step;j<b;j+=step){c.moveTo(x,j);c.lineTo(a,j);}
      c.strokeStyle='#bdedf229';c.lineWidth=.75/s;c.stroke();
      c.beginPath();
      for(let i=Math.ceil(x/step)*step;i<a;i+=step)for(let j=Math.ceil(y/step)*step;j<b;j+=step){
        c.moveTo(i-tick,j);c.lineTo(i+tick,j);c.moveTo(i,j-tick);c.lineTo(i,j+tick);
      }
      c.strokeStyle='#c6f4ec64';c.lineWidth=.9/s;c.stroke();
      c.restore();
    }
    c.strokeStyle='#8bc3c586';c.lineWidth=.82/s;
    for(const r of this.cityRows)c.stroke(r.path);
    c.strokeStyle=terrain?'#b6dcd797':'#b3d1d398';c.lineWidth=.95/s;
    for(const r of visi)if(!this.lit.has(r.code)||detailed.has(r.code))c.stroke(r.path);
    c.strokeStyle='#ffe3a6';c.lineWidth=1.32/s;
    for(const r of golden)c.stroke(r.path);
    if(h){
      for(const r of [h,activeCity])if(r){
        c.strokeStyle=this.lit.has(r.code)?'#ffe0a2':'#9be0d8';
        c.lineWidth=(r===h?1.55:2)/s;c.stroke(r.path);
      }
    }
    c.fillStyle=c.strokeStyle='#b0c6c9b0';c.lineWidth=1.2/s;c.fill(this.jd);c.stroke(this.jd);
  }
  inset(target){
    if(this.z>1.36||this.view.y>5||this.entireScale)return;
    const h=clamp(this.h*.228,91,165),w=h*.727,left=this.w-w-18,top=this.h-h-14;
    this.insetBox=[left,top,left+w,top+h];
    // Cache the fixed South China Sea inset by size and pixel ratio. Preserve all borders and labels.
    const d=this.dpr;
    if(this.southChart?.h===h&&this.southChart.d===d){
      target.drawImage(this.southChart.canvas,left,top,w,h);return;
    }
    const canvas=document.createElement('canvas');
    canvas.width=Math.ceil(w*d);canvas.height=Math.ceil(h*d);
    const c=canvas.getContext('2d'),x=0,y=0;
    c.scale(canvas.width/w,canvas.height/h);
    const [l,t,r,b]=this.south,s=Math.min((h-17)/(b-t),(w-5)/(r-l));
    c.save();c.beginPath();c.rect(x,y,w,h);c.clip();
    c.fillStyle='#0e2431';c.fillRect(x,y,w,h);c.strokeStyle='#80a7af91';c.lineWidth=1;c.strokeRect(x+.5,y+.5,w-1,h-1);
    c.save();c.translate(x+w/2,y+h/2-6);c.scale(s,s);c.translate(-(l+r)/2,-(t+b)/2);
    c.lineWidth=.65/s;
    c.fillStyle='#325760';c.strokeStyle='#accdc9';
    for(const r of this.provinces){c.fill(r.path,'evenodd');c.stroke(r.path);}
    c.lineWidth=1.24/s;c.strokeStyle=c.fillStyle='#c3d3d1';c.fill(this.jd);c.stroke(this.jd);
    c.restore();c.fillStyle='#10232e';c.fillRect(x+2,y+h-16,w-4,14);
    c.textAlign='center';c.fillStyle='#bac9cb';c.font='10px "Microsoft YaHei UI"';c.fillText('南海诸岛',x+w/2,y+h-5);c.restore();
    this.southChart={canvas,h,d};target.drawImage(canvas,left,top,w,h);
  }

  // Cache a margin of unlabeled map while idle for the first drag or zoom frame. Recompute labels, photos and hits for each viewport.
  geography(c){
    const {w,h,view:v,buffer,cache,moving,dpr,active,lit,relief,terrainAtlas}=this;
    const city=this.z>=2.65,province=this.province?.code;
    const {terrain,water,grid}=this.layers;
    if(cache&&cache.city===city&&cache.active===active&&cache.lit===lit&&cache.relief===relief&&
       cache.terrain===terrain&&cache.water===water&&cache.elevation===terrainAtlas&&cache.grid===grid&&
       (moving||!cache.moving&&cache.x===v.x&&cache.y===v.y&&cache.s===v.s)){
      const k=v.s/cache.s,[cx,cy]=this.screen([cache.x,cache.y]);
      const width=cache.width*k,height=cache.height*k,x=cx-width/2,y=cy-height/2;
      if(k<=1.52&&x<=0&&y<=0&&x+width>=w&&y+height>=h){
        this.visibleBox=cache.visibleBox;this.cityRows=cache.cityRows;
        c.drawImage(buffer,x,y,width,height);return;
      }
    }
    // Draw directly when high-DPI screens settle to avoid allocating another large canvas. Cap pixels during movement.
    const direct=!moving&&w*h*dpr*dpr>4200000;
    const pad=direct?0:moving?clamp(Math.min(w,h)*.26,90,215):Math.round(clamp(Math.min(w,h)*.13,44,116));
    const width=w+2*pad,height=h+2*pad;
    this.visibleBox=[...this.world(-pad-5,-pad-5),...this.world(w+pad+5,h+pad+5)];
    this.cityRows=this.cities.filter(r=>(city||province===r.parent)&&this.visible(r));
    const g=direct?c:buffer.getContext('2d');
    if(!direct){
      const cap=({low:.76,medium:.94,high:1.12})[this.effectiveQuality]||1;
      const d=moving?Math.min(dpr,cap,Math.sqrt(1850000/(width*height))):dpr;
      const bw=Math.ceil(width*d),bh=Math.ceil(height*d);
      if(buffer.width!==bw||buffer.height!==bh){buffer.width=bw;buffer.height=bh;}
      g.setTransform(bw/width,0,0,bh/height,0,0);g.clearRect(0,0,width,height);
      this.cache={...v,width,height,moving,city,active,lit,relief,terrain,water,grid,elevation:terrainAtlas,
                  visibleBox:this.visibleBox,cityRows:this.cityRows};
    }
    g.save();this.transform(g,width,height);
    if(grid)this.grid(g);this.land(g);g.restore();
    if(!direct)c.drawImage(buffer,-pad,-pad,width,height);
  }
  // City cards can highlight boundaries even when the city has no visible pin.
  highlight(id=null,region=null){
    if(this.highlightId!==id||this.highlightedRegion!==region){
      this.highlightId=id;this.highlightedRegion=region;
      this.findHighlight();
      this.mark();
    }
    return this.highlightedPin;
  }
  findHighlight(){
    const id=this.highlightId;
    this.highlightedPin=id==null?null:this.pins.find(g=>g.rows.some(p=>p.id===id))||null;
  }
  // Expand around real capture points. Offset only thumbnails to avoid suggesting a route between nearby photos.  按实际拍摄点展开。仅错开缩略图，不把小范围内拍摄的不同照片摆成虚构的线路。
  expandPin(group){
    if(this.spread||this.itinerary||this.pinLevel()!=='point'||group.rows.length<2)return false;
    const sites=captureSites(group.rows);
    if(sites.length<2)return false;
    const box=[Infinity,Infinity,-Infinity,-Infinity];
    for(const [{xy:[x,y]}] of sites){
      box[0]=Math.min(box[0],x);box[1]=Math.min(box[1],y);
      box[2]=Math.max(box[2],x);box[3]=Math.max(box[3],y);
    }
    const [x,y,r,b]=box;
    const s=Math.min((this.w-240)/Math.max(1e-8,r-x),(this.h-254)/Math.max(1e-8,b-y));
    const view=this.limit({x:(x+r)/2,y:(y+b)/2,s:Math.max(s,this.view.s)});
    this.spread={sites,group,view,previous:{...this.view},home:this.homeView,pages:Math.ceil(sites.length/6)};
    this.spreadPage(0);
    return true;
  }
  spreadPage(page){
    const state=this.spread;
    if(!state||page<0||page>=state.pages)return;
    state.page=page;
    this.pack=this.pinMotion=null;
    this.hooks.spread?.(state);
    this.move({...state.view},360);
  }
  closeSpread(restore=false){
    const state=this.spread;
    if(!state)return;
    this.spread=null;this.pack=null;
    this.hooks.spread?.(null);
    if(restore)this.move(state.previous,280,state.home);
    else{this.hideHover();this.mark(true);}
  }
  positionPins(){
    if(this.quiet||!this.layers.photos||this.layers.heat&&!this.itinerary){
      this.closeSpread();this.pins=[];this.pack=this.pinMotion=this.highlightedPin=null;return;
    }
    let r=this.radius;
    const s=this.view.s,p=this.pack,spread=this.spread,level=spread?'point':this.pinLevel();
    const area=level!=='point';
    if(p&&p.level!==level){
      // Match photo IDs across zoom levels and keep original coordinates fixed during interpolation.  按相同照片编号衔接上下两级，不对用户的拍摄坐标做任何插值。
      this.pinMotion=null;
      if(this.pins?.length&&!this.itinerary&&this.focus==null&&
        typeof matchMedia==='function'&&!matchMedia('(prefers-reduced-motion: reduce)').matches){
        const previous=this.pins.slice(),origins=new Map();
        for(const g of previous)for(const photo of g.rows)origins.set(photo.id,g);
        this.pinMotion={start:performance.now(),previous,origins,
          merge:level==='province'||p.level==='point'};
      }
    }
    // Panning preserves cluster distances. During zoom, regroup after meaningful spacing changes and refine when motion stops.
    if(spread){
      const start=spread.page*6;
      const groups=spread.sites.slice(start,start+6).map((rows,i)=>{
        const selected=rows.find(p=>p.id===this.focus);
        const lead=selected||this.hooks.cover(rows);
        return {rows,lead,anchor:lead.xy,focused:!!selected,trip:rows.some(p=>p.trip),
          caption:lead.spot||lead.area||'拍摄点 '+(start+i+1)};
      });
      this.pack={level,groups};
    }else if(!this.moving||!p||p.photos!==this.photos||p.active!==this.active||p.level!==level||
       p.focus!==this.focus||!area&&(p.radius!==r||s/p.s<.94||s/p.s>1.1)){
      const rows=this.photos.filter(a=>(Number.isFinite(a.xy?.[0])&&Number.isFinite(a.xy?.[1])||
        level==='province'&&a.lightsPlace===true&&a.province)&&(!this.active||this.hooks.inScope(a,this.active)));
      // Cluster by screen distance alone at city scale so distinct GPS points at a named landmark can separate.  进入城市细节时只按屏幕距离聚合，同名景点的不同 GPS 点也能分开。
      const groups=level==='point'
        ?groupPins(rows,xy=>this.screen(xy),2*r+(this.z<1.5?24:19),this.hooks.cover,this.focus,
          this.z>=40||!!this.hooks.areas&&!this.itinerary)
        :this.hooks.areas(rows,level);
      this.pack={s,groups,photos:this.photos,active:this.active,focus:this.focus,level,radius:r};
    }
    this.pins=[];
    const dense=level!=='point'&&this.pack.groups.length>(this.w<820?9:14);
    if(dense)this.radius=r=clamp(Math.round(this.w/72),11,17);
    const barriers=this.controls?.slice()||[];
    // Reserve narrow margins to the right and below the inset where frames cannot fit.
    const inset=this.insetBox&&[this.insetBox[0],this.insetBox[1],this.w,this.h];
    const visible=([x,y])=>x>=0&&y>=0&&x<=this.w&&y<=this.h&&!(inset&&rectHit(x,y,inset));
    // Use a separate screen grid for foreground pin placement. Try above and below before shifting sideways.
    const cell=2*r+28,cols=Math.ceil(this.w/cell)+2,grid=new Map(),span=r+(spread?25:9);
    const offsets=[[0,-span],[0,span],[span,-span*.78],[-span,-span*.78],
      [span,span*.78],[-span,span*.78],[span*1.38,0],[-span*1.38,0],
      [span*1.35,-span],[span*1.35,span],[-span*1.35,-span],[-span*1.35,span]];
    const anchors=new Map();
    if(area||spread){
      for(const factor of (spread?[1.53,2.2,3]:[2.1,2.8,3.5,4.2])){
        for(let i=0;i<16;i++)offsets.push([Math.cos(i*Math.PI/8)*span*factor,Math.sin(i*Math.PI/8)*span*factor]);
      }
      // Reserve anchors for neighboring provinces before layout. Push crowded frames outward around Beijing and Hong Kong while retaining their seat anchors.
      for(const g of this.pack.groups){
        const point=this.screen(g.anchor);
        if(!visible(point))continue;
        const key=Math.floor(point[1]/cell)*cols+Math.floor(point[0]/cell);
        if(!anchors.has(key))anchors.set(key,[]);
        anchors.get(key).push(point);
      }
    }
    for(const g of this.pack.groups){
      let anchor=this.screen(g.anchor);
      if(!visible(anchor)){
        // If the grid center falls off screen, keep visible cluster photos and anchor them only at actual photo positions.
        if(level!=='point'||g.rows.length===1||g.focused)continue;
        for(const row of g.rows){
          const pt=this.screen(row.xy);
          if(visible(pt)){anchor=pt;break;}
        }
        if(!visible(anchor))continue;
      }
      [g.ax,g.y]=anchor;
      g.labelBox=g.badgeBox=null;
      const count=g.rows.length,wide=!dense&&count>1?Math.max(21,String(count).length*7+11):0;
      let best=Infinity;
      for(const [dx,dy] of offsets){
        const x=clamp(g.ax+dx,r+7,this.w-r-7),y=clamp(g.y+dy,r+9,this.h-r-7);
        const badge=clamp(x+r*.74,wide/2+3,this.w-wide/2-3);
        const box=[x-r-5,y-r-8,Math.max(x+r+5,badge+wide/2+2),y+r+5];
        if(inset&&intersects(inset,box))continue;
        let cost=(x-g.ax)**2+(y-g.y)**2<(r+6)**2?1500:0;
        if(barriers.some(b=>intersects(b,box)))cost+=6500;
        const key=Math.floor(y/cell)*cols+Math.floor(x/cell);
        for(let j=-1;j<=1;j++)for(let i=-1;i<=1;i++){
          const k=key+j*cols+i;
          const points=anchors.get(k);
          if(points)for(const [a,b] of points){
            if((a-x)**2+(b-y)**2<(r+7)**2||wide&&Math.abs(a-badge)<wide/2+4&&Math.abs(b-y+r-4)<13)
              cost+=3200;
          }
          const others=grid.get(k);
          if(others)for(const other of others){
            const dist=(x-other.x)**2+(y-other.cy)**2;
            cost+=Math.max(0,(2*r+11)**2-dist);
            if(dist<(r+10)**2)cost+=8000;
            if(intersects(box,other.bounds))cost+=250;
          }
        }
        if(area||spread){
          cost+=Math.max(0,(Math.hypot(dx,dy)/span-1.35)*42);
          if(cost<best&&Math.hypot(dx,dy)>span*1.9){
            // Route long leader lines around existing frames.
            const vx=x-g.ax,vy=y-g.y,len=vx*vx+vy*vy||1;
            for(const prev of this.pins){
              const t=clamp(((prev.x-g.ax)*vx+(prev.cy-g.y)*vy)/len,0,1);
              if((g.ax+vx*t-prev.x)**2+(g.y+vy*t-prev.cy)**2<(r+3)**2)cost+=170;
            }
          }
        }
        if(cost>=best)continue;
        best=cost;g.x=x;g.cy=y;g.bounds=box;
        if(wide)g.badgeBox=[badge-wide/2,y-r-5,badge+wide/2,y-r+13];
        if(!cost)break;
      }
      if(best===Infinity)continue;
      const key=Math.floor(g.cy/cell)*cols+Math.floor(g.x/cell);
      if(!grid.has(key))grid.set(key,[]);
      grid.get(key).push(g);
      this.pins.push(g);
    }
    this.findHighlight();
  }
  drawItinerary(c){
    if(!this.itinerary?.length)return;
    c.save();c.lineJoin=c.lineCap='round';
    for(const part of itinerarySegments(this.itinerary)){
      const [x,y]=this.screen(part[0]),[a,b]=this.screen(part[part.length-1]);
      const fade=c.createLinearGradient(x,y,a,b);
      fade.addColorStop(0,'#a6f1dc');fade.addColorStop(1,'#ffe0a0');
      c.beginPath();c.moveTo(x,y);
      for(let i=1;i<part.length;i++)c.lineTo(...this.screen(part[i]));
      c.setLineDash([5,5]);c.strokeStyle='#0a2235b3';c.lineWidth=3.6;c.stroke();
      c.strokeStyle=x===a&&y===b?'#ffe0a0':fade;c.lineWidth=1.65;c.stroke();
      c.setLineDash([]);c.strokeStyle='#102936';c.lineWidth=1.4;
      for(const [u,v,color] of [[x,y,'#a6f1dc'],[a,b,'#ffe0a0']]){
        c.beginPath();c.arc(u,v,3.6,0,2*Math.PI);c.fillStyle=color;c.fill();c.stroke();
      }
    }
    c.restore();
  }
  drawBase(){
    const c=this.bg.getContext('2d'),v=this.view,d=this.dpr;
    this.insetBox=null;this.dirty=false;
    this.moving=!!(this.animation||this.drag?.moved);
    if(this.detailAvailable&&v.s>=350&&!this.moving)this.loadLocal();
    this.cityLayers?.update();
    const credited=!!this.localLayers?.some(layer=>layer.attribution)&&v.s>=420;
    if(this.credited!==credited){
      this.credited=credited;this.hooks.credit?.(credited);
    }
    c.setTransform(d,0,0,d,0,0);c.clearRect(0,0,this.w,this.h);
    this.geography(c);
    if(!this.quiet){
      if(this.layers.heat&&!this.itinerary)this.paintHeat?.(c);
      this.drawItinerary(c);
    }
    this.lastItinerary=this.itinerary;
    this.inset(c);
    this.radius=this.w<740?17:21;
    if(!this.moving||!this.controls){
      const origin=this.el.getBoundingClientRect();
      this.controls=Array.from(this.el.parentElement.querySelectorAll('#crumbs,#mode,#legend,#compass,.zoom,#sideToggle,#scale,#sceneTools,#stageHint:not([hidden]),#heatScale:not([hidden]),#pinSpread:not([hidden]),#recordFocus:not([hidden])'),el=>{
        const b=el.getBoundingClientRect();
        return [b.left-origin.left-4,b.top-origin.top-5,b.right-origin.left+4,b.bottom-origin.top+4];
      });
    }
    this.positionPins();
    this.nameTargets=[];
    const r=this.radius+6,busy=this.controls.slice();
    if(this.insetBox)busy.push(this.insetBox);
    for(const g of this.pins){
      busy.push([g.x-r,g.cy-r-2,g.x+r+8,g.cy+r]);
      if(this.spread)busy.push([g.ax-5,g.y-5,g.ax+5,g.y+5]);
    }
    if(this.layers.labels&&!this.quiet)this.labels(c,busy);
    if(!this.quiet&&v.s>=680){
      if(this.layers.places)this.localNames(c,busy);
      this.drawRange(c,busy);
    }
    this.occupied=busy;
    if(this.lastScale!==v.s||this.lastMax!==this.maxScale){
      this.lastScale=v.s;this.lastMax=this.maxScale;
      this.hooks.scale(this.z,110/v.s,v.s>=this.maxScale-.001,v.s<=this.minScale+.001);
    }
  }
  localNames(c,busy){
    if(!this.localLayers)return;
    const names=new Set(this.pins.map(g=>g.caption));
    c.save();c.lineJoin='round';c.textAlign='center';c.textBaseline='middle';
    c.font='500 12px "Microsoft YaHei UI",sans-serif';
    for(const layer of this.localLayers)for(const item of layer.places){
      if(names.has(item.name)||item.type==='water'&&!this.layers.water)continue;
      const [x,y]=this.screen(item.xy);
      if(x<6||x>this.w-6||y<6||y>this.h-6)continue;
      const w=c.measureText(item.name).width/2+5;
      const ink=({water:'#a7e5fa',road:'#ecd8af',park:'#b4e9c1'})[item.type]||'#e7eded';
      for(const [a,b] of [[x,y+15],[x,y-15],[x+w+7,y],[x-w-7,y]]){
        const box=[Math.min(x-5,a-w),Math.min(y-5,b-11),Math.max(x+5,a+w),Math.max(y+5,b+11)];
        if(box[0]<5||box[2]>this.w-5||box[1]<4||box[3]>this.h-4||busy.some(v=>intersects(v,box)))continue;
        c.strokeStyle='#0c2432ec';c.lineWidth=3.4;c.strokeText(item.name,a,b);
        c.fillStyle=ink;c.fillText(item.name,a,b);
        if(item.type!=='road'){
          c.beginPath();c.arc(x,y,2.3,0,2*Math.PI);c.lineWidth=2;c.stroke();c.fill();
        }
        busy.push(box);names.add(item.name);break;
      }
    }
    c.restore();
  }
  drawRange(c,busy){
    if(this.spread||this.moving||this.view.s<2300||this.focus==null)return;
    const pin=this.pins.find(g=>g.focused);
    if(!pin||pin.lead.cityCenter)return;
    const {ax:x,y}=pin;
    // The scale bar is approximate. Never use it to infer or write photo coordinates or shooting distances.
    const metre=this.view.s/110000;
    const reach=Math.min(this.w,this.h)*.31/metre;
    const unit=10**Math.floor(Math.log10(reach));
    const n=(reach>=5*unit?5:reach>=2*unit?2:1)*unit,r=n*metre;
    c.save();c.beginPath();c.arc(x,y,r,0,2*Math.PI);
    c.setLineDash([4,5]);c.strokeStyle='#86e6d673';c.lineWidth=1.05;c.stroke();c.setLineDash([]);
    const label='约 '+(n>=1000?n/1000+' km':n+' m');
    for(const [a,b] of [[x,y+r],[x+r,y],[x-r,y],[x,y-r]]){
      const box=[a-32,b-10,a+32,b+10];
      if(box[0]<4||box[2]>this.w-4||box[1]<4||box[3]>this.h-4||busy.some(v=>intersects(v,box)))continue;
      c.fillStyle='#102c39dc';c.beginPath();c.roundRect(a-30,b-9,60,18,9);c.fill();
      c.fillStyle='#b0e7de';c.font='11px "Microsoft YaHei UI",sans-serif';
      c.textAlign='center';c.textBaseline='middle';c.fillText(label,a,b);busy.push(box);break;
    }
    c.restore();
  }
  labels(c,busy){
    for(const g of this.pins)if(g.badgeBox)busy.push(g.badgeBox);
    const parents=new Set(this.cityRows.map(r=>r.parent));
    const names=this.provinces.filter(r=>this.visible(r)&&!parents.has(r.code));
    const cityRows=this.cityRows.filter(r=>!this.province||r.parent===this.province.code);
    const priority=r=>Number(r===this.active)*4+Number(this.lit.has(r.code))*2+Number(this.isProvince(r));
    const list=cityRows.concat(names).sort((a,b)=>priority(b)-priority(a));
    c.lineJoin='round';c.textAlign='center';c.textBaseline='middle';
    for(const r of list){
      const prov=this.isProvince(r),lit=this.lit.has(r.code),selected=r===this.active;
      if(!prov&&!lit&&!selected&&this.z<3.65)continue;
      const [x,y]=this.screen(r.xy),s=prov?clamp(Math.round(this.view.s*.84),11,14):12;
      if(x<0||x>this.w||y<3||y>this.h-2)continue;
      const name=prov||this.z<4?r.short:r.name;
      c.font=(lit||selected?'600 ':'500 ')+s+'px "Microsoft YaHei UI",sans-serif';
      const w=c.measureText(name).width/2+5;
      const options=[[0,0],[0,14],[0,-14],[18,0],[-18,0],[0,24],[w+14,2],[-w-14,2],[0,-26],[w+9,-18],[-w-9,-18],[w+9,18],[-w-9,18]];
      if([110000,120000,310000,810000,820000].includes(r.code)&&this.z<2){
        options.unshift(({110000:[-12,-12],120000:[22,6],310000:[21,4],810000:[24,14],820000:[-16,20]})[r.code]);
      }
      for(const [dx,dy] of options){
        const a=x+dx,b=y+dy,box=[a-w,b-s*.7,a+w,b+s*.7];
        if(box[0]<0||box[2]>this.w||box[1]<0||box[3]>this.h||busy.some(B=>intersects(B,box)))continue;
        busy.push(box);this.nameTargets.push({box,region:r});
        if(Math.abs(dx)+Math.abs(dy)>20){
          const t=1/Math.max(Math.abs(dx)/w,Math.abs(dy)/(s*.7));
          if(t<1){
            c.beginPath();c.moveTo(x,y);c.lineTo(a-dx*t,b-dy*t);
            c.strokeStyle=lit?'#ffe4ac9e':'#b4dfde90';c.lineWidth=.9;c.stroke();
          }
        }
        c.lineWidth=3.4;c.strokeStyle=lit?'#453321e6':'#0b2734da';c.strokeText(name,a,b);
        c.fillStyle=lit?'#fff1c8':selected?'#b3fff1':prov?'#daebea':'#c6dbdd';c.fillText(name,a,b);break;
      }
    }
  }
  // Cache metallic frames and shadows by state and size. Keep photos out of this cache.
  pinRim(r,ink,trip,hot){
    const key=r+':'+ink;
    if(this.rims.has(key))return this.rims.get(key);
    const canvas=document.createElement('canvas'),side=2*(r+20);
    canvas.width=canvas.height=Math.ceil(side*this.dpr);
    const c=canvas.getContext('2d'),d=canvas.width/side;
    c.scale(d,d);c.translate(side/2,side/2);
    c.beginPath();c.arc(0,1.2,r+3.1,0,Math.PI*2);
    c.shadowColor='#010b15c4';c.shadowBlur=8*d;c.shadowOffsetY=3*d;
    c.fillStyle='#081d30';c.fill();
    c.shadowColor='transparent';
    const rim=c.createLinearGradient(r*.5,-r,-r*.5,r);
    rim.addColorStop(0,trip?'#fff8dd':'#ffffff');rim.addColorStop(.34,ink);
    rim.addColorStop(.73,trip?'#d8a362':hot?'#51c5b6':'#97b6bc');
    rim.addColorStop(1,trip?'#f8ce87':hot?'#84ecde':'#cae0e1');
    c.fillStyle=rim;
    c.beginPath();c.arc(0,0,r+2.9,0,Math.PI*2);c.fill();
    c.strokeStyle='#0b243981';c.lineWidth=.85;c.stroke();
    const sprite={canvas,side};this.rims.set(key,sprite);
    return sprite;
  }
  drawPin(c,g){
    const {x,cy:y,lead,rows}=g,hot=g===this.hover||g.focused||g===this.highlightedPin;
    const r=this.radius+(hot?3:0),ink=hot?'#94eee1':g.trip?'#ffdc97':'#e4f3ed';
    const dx=g.ax-x,dy=g.y-y,dist=Math.hypot(dx,dy)||1,nx=dx/dist,ny=dy/dist;
    c.save();c.translate(x,y);
    // Keep the geographic anchor fixed. Shift only the circular frame and pointer to clear controls.
    c.fillStyle=ink;c.strokeStyle='#08202dd9';c.lineWidth=1.5;
    const thin=dist>r+17||r<16;
    if(thin){
      c.beginPath();c.moveTo(0,0);c.lineTo(dx,dy);c.lineWidth=2.5;c.stroke();
      c.strokeStyle=ink;c.lineWidth=1.1;c.stroke();c.strokeStyle='#08202dd9';
    }else{
      c.beginPath();c.moveTo(nx*(r-1)+ny*5,ny*(r-1)-nx*5);c.lineTo(dx,dy);
      c.lineTo(nx*(r-1)-ny*5,ny*(r-1)+nx*5);c.stroke();c.fill();
    }
    c.beginPath();c.arc(dx,dy,hot?3.8:2.9,0,2*Math.PI);c.stroke();c.fill();
    if(hot){
      c.strokeStyle=ink;c.lineWidth=1.2;c.fillStyle=g.trip?'#ffce7940':'#80eeda40';
      c.beginPath();c.arc(0,0,r+6,0,2*Math.PI);c.fill();c.stroke();
    }
    const {canvas,side}=this.pinRim(r,ink,g.trip&&!hot,hot);
    c.drawImage(canvas,-side/2,-side/2,side,side);
    c.strokeStyle='#0a22349c';c.lineWidth=1;
    const img=this.hooks.image(lead.id);
    c.save();c.beginPath();c.arc(0,0,r,0,2*Math.PI);c.clip();c.fillStyle='#314c58';c.fillRect(-r,-r,2*r,2*r);
    if(img&&img.naturalWidth){
      const side=Math.min(img.naturalWidth,img.naturalHeight);
      c.drawImage(img,(img.naturalWidth-side)/2,(img.naturalHeight-side)/2,side,side,-r,-r,2*r,2*r);
    }else{
      c.beginPath();c.moveTo(-13,7);c.lineTo(-4,-6);c.lineTo(3,2);c.lineTo(7,-3);c.lineTo(14,7);c.closePath();
      c.fillStyle='#d3d8cc';c.fill();
    }
    c.restore();
    c.beginPath();c.arc(0,0,r,0,2*Math.PI);c.stroke();
    c.textAlign='center';c.textBaseline='middle';
    if(g.badgeBox){
      const [a,b,u,v]=g.badgeBox;
      c.font='bold 11.5px "Segoe UI",sans-serif';c.fillStyle=hot?ink:'#0b2231';
      c.strokeStyle=hot?'#143643':ink;c.lineWidth=1.3;
      c.beginPath();c.roundRect(a-x,b-y,u-a,v-b,9);c.fill();c.stroke();
      c.fillStyle=hot?'#0b2231':ink;c.fillText(String(rows.length),(a+u)/2-x,(b+v)/2-y+.3);
    }
    if(g.labelBox){
      const [a,b,u,v]=g.labelBox;
      c.fillStyle='#091e2bea';c.strokeStyle=hot?ink:'#a2d4d439';c.lineWidth=1;
      c.beginPath();c.roundRect(a-x,b-y,u-a,v-b,7);c.fill();c.stroke();
      c.font='12px "Microsoft YaHei UI",sans-serif';c.fillStyle=ink;
      c.fillText(g.captionText,(a+u)/2-x,(b+v)/2-y+.5);
    }
    c.restore();
  }
  illuminate(regions,origin=null){
    if(matchMedia('(prefers-reduced-motion: reduce)').matches)return;
    this.reveal={regions,origin,start:performance.now()};
    this.mark();
  }
  transitionPins(c){
    const flight=this.pinMotion;
    if(!flight)return false;
    const t=(performance.now()-flight.start)/230;
    if(t>=1||!this.pins.length||this.hover||this.quiet){
      this.pinMotion=null;return false;
    }
    // Redraw just the overlay. Reproject the old start point during zoom to prevent trails after panning.
    const ease=t*t*(3-2*t),merge=flight.merge;
    const find=merge?new Map():flight.origins;
    if(merge)for(const g of this.pins)for(const row of g.rows)find.set(row.id,g);
    c.save();
    for(const g of merge?flight.previous:this.pins){
      const peer=find.get(g.lead.id);
      if(!peer)continue;
      const src=merge?g:peer,dst=merge?peer:g;
      const [ax,ay]=this.screen(src.anchor);
      const x=(ax+src.x-src.ax)*(1-ease)+dst.x*ease;
      const y=(ay+src.cy-src.y)*(1-ease)+dst.cy*ease;
      if(this.insetBox&&rectHit(x,y,this.insetBox))continue;
      const r=this.radius*(merge?1-.3*ease:.7+.3*ease),im=this.hooks.image(g.lead.id);
      c.globalAlpha=merge?1-ease:1-ease*ease;
      c.beginPath();c.arc(x,y,r,0,2*Math.PI);c.lineWidth=2;c.strokeStyle='#e4f3ed';c.stroke();
      c.fillStyle='#314c58';c.fill();
      if(im?.naturalWidth){
        const a=Math.min(im.naturalWidth,im.naturalHeight);
        c.save();c.clip();c.drawImage(im,(im.naturalWidth-a)/2,(im.naturalHeight-a)/2,a,a,x-r,y-r,2*r,2*r);c.restore();
      }
    }
    c.globalAlpha=merge?ease:ease*ease;
    for(const g of this.pins)this.drawPin(c,g);
    c.restore();this.mark();return true;
  }
  draw(){
    cancelAnimationFrame(this.frame);this.frame=null;
    if(this.dirty||this.lastItinerary!==this.itinerary)this.drawBase();
    const c=this.ctx,d=this.dpr;
    c.setTransform(1,0,0,1,0,0);c.clearRect(0,0,this.el.width,this.el.height);c.drawImage(this.bg,0,0);
    c.setTransform(d,0,0,d,0,0);
    if(this.reveal){
      const t=(performance.now()-this.reveal.start)/2050;
      if(t>=1)this.reveal=null;
      else{
        const weight=Math.sin(t*Math.PI);
        c.save();this.transform(c);c.lineJoin='round';
        c.globalAlpha=weight;c.strokeStyle='#ffeac1';c.lineWidth=(1.4+weight*1.2)/this.view.s;
        c.shadowBlur=12*weight;c.shadowColor='#ffd183';
        for(const r of this.reveal.regions)if(this.lit.has(r.code)&&this.visible(r)){
          c.stroke(r.path);
          const [x,y]=this.reveal.origin||r.xy;
          const [a,b,u,v]=r.bounds;
          const radius=Math.max(.012,Math.hypot(u-a,v-b)*t);
          const light=c.createRadialGradient(x,y,0,x,y,radius);
          light.addColorStop(0,'#ffdd942b');light.addColorStop(.72,'#ffd48378');light.addColorStop(1,'#f9cd7000');
          c.save();c.shadowBlur=0;c.fillStyle=light;c.fill(r.path,'evenodd');c.restore();
        }
        c.restore();this.mark();
      }
    }
    const area=this.hover?.region||this.hover||this.highlightedRegion;
    if(area?.path&&!this.quiet){
      const v=this.view,lit=this.lit.has(area.code);
      c.save();this.transform(c);
      c.fillStyle=lit?'#ffdf9629':'#8bdbd228';c.fill(area.path,'evenodd');
      c.strokeStyle=lit?'#ffe1a1':'#a8ece2';c.lineWidth=2/v.s;c.stroke(area.path);
      c.restore();
    }
    // Lay out labels when the base map changes. Hover and cover loads only repaint so raising a pin leaves labels in place.
    if(this.layers.places&&this.labelLayout!==this.occupied){
      this.labelLayout=this.occupied;
      const used=this.occupied.slice(),r=this.radius;
      if(!this.layers.labels)for(const g of this.pins)if(g.badgeBox)used.push(g.badgeBox);
      c.font='12px "Microsoft YaHei UI",sans-serif';
      for(const g of this.pins){
        if(!g.caption)continue;
        const {x,cy:y}=g,letters=Array.from(g.caption);
        g.captionText=letters.length>11?letters.slice(0,10).join('')+'…':g.caption;
        const w=Math.ceil(c.measureText(g.captionText).width)+16;
        const center=clamp(x-w/2,4,this.w-w-4);
        for(const [a,b] of [[center,g.y>y?g.y+8:g.y-31],[x+r+14,y-11],[x-r-w-14,y-11],
          [center,g.y>y?y-r-35:y+r+11]]){
          const box=[a,b,a+w,b+23];
          if(a<3||b<3||a+w>this.w-3||b+23>this.h-3||used.some(v=>intersects(v,box)))continue;
          used.push(box);g.labelBox=box;break;
        }
      }
    }
    if(this.transitionPins(c))return;
    const hot=this.hover?.rows&&this.pins.includes(this.hover)?this.hover:this.highlightedPin;
    const focused=this.pins.find(g=>g.focused);
    for(const g of this.pins)if(g!==hot&&g!==focused)this.drawPin(c,g);
    if(focused&&focused!==hot)this.drawPin(c,focused);
    if(hot)this.drawPin(c,hot);
  }
  hit(x,y) {
    if(this.insetBox&&rectHit(x,y,this.insetBox))return 'south';
    let closest=null,anchor=null,distance=(this.radius+6)**2,anchorDistance=36;
    for(const g of this.pins){
      if(g.labelBox&&rectHit(x,y,g.labelBox))return g;
      if(g.badgeBox&&rectHit(x,y,g.badgeBox)){
        // Count badges are rounded capsules. Let clicks in transparent corners reach nearby anchors.
        const [a,b,u,v]=g.badgeBox,r=(v-b)/2;
        if((x-clamp(x,a+r,u-r))**2+(y-b-r)**2<=r*r)return g;
      }
      const d=(x-g.x)**2+(y-g.cy)**2;
      if(d<distance){closest=g;distance=d;}
      const dot=(x-g.ax)**2+(y-g.y)**2;
      if(dot<anchorDistance){anchor=g;anchorDistance=dot;}
    }
    if(anchor&&distance>(this.radius+2)**2)return anchor;
    if(closest)return closest;
    for(const target of this.nameTargets||[])if(rectHit(x,y,target.box))return target.region;
    const [lon,lat]=this.world(x,y);
    for(const region of this.cityRows.concat(this.provinces)){
      if(rectHit(lon,lat,region.bounds)&&this.test.isPointInPath(region.path,lon,lat,'evenodd'))return region;
    }
    return null;
  }
  hideHover(){
    cancelAnimationFrame(this.hoverFrame);this.hoverFrame=0;this.hover=null;
    this.el.style.cursor='grab';this.hooks.tooltip(null);this.mark();
  }
  bind(){
    const el=this.el, coord=e=>{const b=el.getBoundingClientRect();return [e.clientX-b.left,e.clientY-b.top];};
    el.addEventListener('wheel',e=>{
      e.preventDefault();if(this.drag)return;
      this.wheelDelta=(this.wheelDelta||0)+clamp(e.deltaY*(e.deltaMode?22:1),-260,260);
      this.wheelAt=coord(e);
      if(!this.wheelFrame)this.wheelFrame=requestAnimationFrame(()=>{
        const factor=Math.exp(-clamp(this.wheelDelta,-540,540)*.0026);
        this.wheelFrame=0;this.wheelDelta=0;
        if(factor!==1)this.zoom(factor,...this.wheelAt);
      });
    },{passive:false});
    el.addEventListener('dblclick',e=>{
      const [x,y]=coord(e),hit=this.hit(x,y);
      if(e.button===0&&!this.drag&&(!hit||hit===this.active)){e.preventDefault();this.zoom(1.85,x,y);}
    });
    el.addEventListener('contextmenu',e=>{
      if(!this.hooks?.context)return;
      e.preventDefault();this.hideHover();this.hooks.context(...coord(e));
    });
    // Use a shared world anchor for one- and two-finger gestures. Resume at the current position when the touch count changes.
    el.style.touchAction='none';
    const gesture=points=>{
      const [a,b]=points.values();
      if(!b)return [a[0],a[1],0];
      return [(a[0]+b[0])/2,(a[1]+b[1])/2,Math.max(2,Math.hypot(a[0]-b[0],a[1]-b[1]))];
    };
    const rebase=(points,type,moved)=>{
      const [x,y,span]=gesture(points);
      this.drag={points,type,moved,x,y,span,anchor:this.world(x,y),v:{...this.view}};
    };
    el.addEventListener('pointerdown',e=>{
      if(e.button!==0)return;
      if(this.drag){
        if(this.drag.type!=='touch'||e.pointerType!=='touch'||this.drag.points.size>=2)return;
      }else{
        if(!e.isPrimary)return;
        this.stop();this.hideHover();
        if(this.moving)this.mark(true);
      }
      const points=this.drag?.points||new Map();
      points.set(e.pointerId,coord(e));
      el.setPointerCapture(e.pointerId);
      rebase(points,e.pointerType,points.size>1);
      el.style.cursor='grabbing';
    });
    el.addEventListener('pointermove',e=>{
      const d=this.drag;
      if(d){
        if(!d.points.has(e.pointerId))return;
        d.points.set(e.pointerId,coord(e));
        const [x,y,span]=gesture(d.points);
        if(!d.moved&&Math.hypot(x-d.x,y-d.y)<=4)return;
        d.moved=true;
        this.homeView=false;
        const v=this.limit({...d.v,s:d.span?d.v.s*span/d.span:d.v.s});
        const [u,w]=this.world(x,y,v);
        v.x+=d.anchor[0]-u;v.y+=d.anchor[1]-w;
        if(d.span&&this.active&&v.s<this.view.s&&v.s/this.base.s<=1.29){
          this.active=null;this.focus=null;this.hooks?.reset?.();
        }
        this.view=this.limit(v);this.mark(true);return;
      }
      if(this.animation||!e.isPrimary||e.pointerType==='touch')return;
      this.pointer=e;
      if(!this.hoverFrame)this.hoverFrame=requestAnimationFrame(()=>{
        this.hoverFrame=0;
        const [x,y]=coord(this.pointer),target=this.hit(x,y);
        const hit=(target===this.active&&this.pinLevel()==='point'||this.spread&&!target?.rows)?null:target;
        if(hit!==this.hover){this.hover=hit;this.mark();}
        el.style.cursor=hit?'pointer':'grab';this.hooks.tooltip(hit,x,y);
      });
    });
    el.addEventListener('pointerleave',()=>{if(!this.drag)this.hideHover();});
    const release=e=>{
      const d=this.drag;
      if(!d?.points.delete(e.pointerId))return;
      if(d.points.size){rebase(d.points,d.type,true);return;}
      this.drag=null;this.hideHover();
      if(d.moved||e.type!=='pointerup'){this.mark(true);return;}
      const [x,y]=coord(e);
      if(Math.hypot(x-d.x,y-d.y)>4)return;
      const hit=this.hit(x,y);
      if(hit==='south'){this.move(this.fit(this.south));return;}
      if(hit?.rows){
        if(!this.expandPin(hit))this.hooks.open(hit.rows,hit.lead,hit.region);
      }else if(this.spread)this.closeSpread();
      else if(hit&&hit!==this.active)this.hooks.region(hit);
    };
    for(const event of ['pointercancel','lostpointercapture','pointerup'])el.addEventListener(event,release);
  }
}
````

</details>

<details>
<summary><code>m3/ui/scene.js</code></summary>

````javascript
'use strict';
// Precompute hillshade from elevation and reuse the canvas for pan, zoom and hover. Regions, text and photos share a projection.
const lightModes={
  dawn:[.79,-.61,.48,1.09,[255,229,169],[8,27,49]],
  noon:[-.35,-.94,1.24,.90,[209,248,238],[2,33,47]],
  dusk:[-.86,-.51,.37,1.20,[255,180,120],[21,23,55]]
};
function shadeRows(heights,pixels,w,from,to,mode){
  const [lx,ly,lz,gain,sunlit,shade]=lightModes[mode];
  const norm=1/Math.sqrt(1+lz*lz),flat=lz*norm;
  const contrast=1.06/(1-flat*.52);
  const step4=w*4,step14=w*14;
  const sun=d=>Math.round(lx*d)+w*Math.round(ly*d);
  const s2=sun(2),s4=sun(4),s7=sun(7),s10=sun(10),s14=sun(14);
  for(let y=from;y<to;y++)for(let x=14,i=y*w+x;x<w-14;x++,i++){
    const z=heights[i],k=i*4;
    if(z===0)continue;
    // Each height step is about 32 meters. Sample ridges, slopes and ranges at 1, 4 and 14 cells to avoid adding texture to plains.  每个高度级约 32 米。局部山脊、山坡、山系分别取 1、4、14 格，避免给平原补纹理。
    const east=heights[i+1],west=heights[i-1],north=heights[i-w],south=heights[i+w];
    const e4=heights[i+4],w4=heights[i-4],n4=heights[i-step4],s4h=heights[i+step4];
    const e14=heights[i+14],w14=heights[i-14],n14=heights[i-step14],s14h=heights[i+step14];
    const dx=((east-west)*.022+(e4-w4)*.013+(e14-w14)*.0042)*gain;
    const dy=((south-north)*.022+(s4h-n4)*.013+(s14h-n14)*.0042)*gain;
    const facing=(lz-dx*lx-dy*ly)*norm/Math.sqrt(1+dx*dx+dy*dy);
    const crest=z-(east+west+north+south)*.25;
    const ridge=z-(e4+w4+n4+s4h)*.25,range=z-(e14+w14+n14+s14h)*.25;
    const curvature=clamp(crest*.026+ridge*.013+range*.0045,-.37,.40);
    // Estimate near and distant occlusion along the light direction. Reduce indirect light in valleys while retaining backlit ridges.
    const near=Math.max((heights[i+s2]-z)*.050,(heights[i+s4]-z)*.030);
    const far=Math.max((heights[i+s7]-z)*.023,(heights[i+s10]-z)*.016,(heights[i+s14]-z)*.011);
    const shadow=clamp((Math.max(near,far)-lz*.29)*.68,0,.49);
    const basin=clamp((Math.max(0,-ridge)+Math.max(0,-range)*.45)*.010,0,.24);
    const exposure=(facing-flat)*contrast+curvature-shadow-basin;
    const light=exposure/Math.sqrt(1+exposure*exposure);
    const lit=Math.max(0,light),dark=Math.max(0,-light);
    // Cool white marks high, convex slopes facing the light. It does not indicate measured snow cover.
    const high=clamp((z-75)/110,0,1);
    const ice=clamp((z-133)/43,0,1)*clamp(.3+lit*.7+curvature*.84-dark*.32,0,1);
    const haze=high*.1;
    const key=lit*.54,fill=dark*.74,snow=ice*.51;
    const opacity=key+fill+haze+snow;
    if(!opacity)continue;
    // Blend the light into one translucent overlay for consistent illumination across visited and unvisited terrain.
    const inv=1/opacity;
    pixels[k]=(key*sunlit[0]+fill*shade[0]+haze*137+snow*234)*inv;
    pixels[k+1]=(key*sunlit[1]+fill*shade[1]+haze*196+snow*250)*inv;
    pixels[k+2]=(key*sunlit[2]+fill*shade[2]+haze*212+snow*255)*inv;
    pixels[k+3]=Math.min(.84,opacity)*255;
  }
}
async function terrainLighting(heights,mode,isCurrent){
  const w=2400,h=2160,canvas=document.createElement('canvas');
  canvas.width=w;canvas.height=h;
  const c=canvas.getContext('2d'),image=c.createImageData(w,h);
  let start=performance.now();
  for(let y=14;y<h-14;y+=24){
    if(!isCurrent())return;
    shadeRows(heights,image.data,w,y,Math.min(h-14,y+24),mode);
    if(performance.now()-start>7){
      await new Promise(resolve=>setTimeout(resolve,0));start=performance.now();
    }
  }
  if(!isCurrent())return;
  c.putImageData(image,0,0);
  return canvas;
}
async function loadGrid(){
  const res=await call('elevation');
  if(!res.image)return null;
  const img=new Image();img.src=res.image;await img.decode();
  if(img.naturalWidth!==2400||img.naturalHeight!==2160)return null;
  const c=document.createElement('canvas');
  c.width=2400;c.height=2160;
  const ctx=c.getContext('2d',{willReadFrequently:true});
  ctx.drawImage(img,0,0);
  const rgba=ctx.getImageData(0,0,2400,2160).data,heights=new Uint8Array(2400*2160);
  for(let i=0;i<heights.length;i++)heights[i]=rgba[4*i];
  c.width=1;c.height=1;
  return heights;
}

// Quality tiers affect the flat canvas and motion cache only. Elevation calculations remain unchanged.
const terrainModes=['auto','low','medium','high'];
function terrainQuality(choice,hardware){
  if(choice!=='auto')return choice;
  const {hardwareConcurrency:cores=4,deviceMemory:gb=4}=hardware||{};
  return cores<=2||gb<=2?'low':cores>=8&&gb>=8?'high':'medium';
}
// Accumulate density at the true screen position of each photo independently of cover choice and pin clusters.  照片密度始终按屏幕上每张照片的真实位置累加，独立于图钉的封面和聚合。
function densityCells(map,unit=6){
  const cells=new Map();
  for(const p of map.photos){
    if(!p.xy||map.active&&!map.hooks.inScope(p,map.active))continue;
    const [x,y]=map.screen(p.xy);
    if(x<-75||y<-75||x>map.w+75||y>map.h+75)continue;
    const key=Math.floor(x/unit)+':'+Math.floor(y/unit);
    let cell=cells.get(key);
    if(!cell){cell={x:0,y:0,count:0};cells.set(key,cell);}
    cell.x+=x;cell.y+=y;cell.count++;
  }
  return [...cells.values()].map(v=>({x:v.x/v.count,y:v.y/v.count,n:v.count}));
}
function drawDensity(map,c){
  const canvas=map.densityCanvas||(map.densityCanvas=document.createElement('canvas'));
  const q=map.moving?5:3,w=Math.ceil(map.w/q),h=Math.ceil(map.h/q);
  if(canvas.width!==w||canvas.height!==h){canvas.width=w;canvas.height=h;}
  const ctx=canvas.getContext('2d'),cells=densityCells(map,q*2);
  if(!cells.length)return;
  const field=new Float32Array(w*h),radius=(map.w<860?29:40)/q;
  let peak=0;
  for(const {x,y,n} of cells){
    const cx=x/q-.5,cy=y/q-.5;
    for(let row=Math.max(0,Math.floor(cy-radius));row<=Math.min(h-1,Math.ceil(cy+radius));row++)
      for(let col=Math.max(0,Math.floor(cx-radius));col<=Math.min(w-1,Math.ceil(cx+radius));col++){
        const d=1-((col-cx)**2+(row-cy)**2)/(radius*radius);
        if(d>0)peak=Math.max(peak,field[row*w+col]+=d*d*d*d*d*n);
      }
  }
  if(!peak)return;
  const colors=[[58,192,202,0],[52,182,192,79],[98,192,237,155],[191,144,228,194],[255,123,167,234],[255,238,235,255]];
  const frame=ctx.createImageData(w,h),out=frame.data,max=Math.log1p(peak);
  for(let i=0;i<field.length;i++)if(field[i]){
    const u=Math.log1p(field[i])/max*5,j=Math.min(4,Math.floor(u)),f=u-j;
    for(let k=0;k<4;k++)out[4*i+k]=colors[j][k]*(1-f)+colors[j+1][k]*f;
  }
  ctx.putImageData(frame,0,0);
  c.save();c.imageSmoothingQuality='high';c.drawImage(canvas,0,0,w*q,h*q);c.restore();
}
function installSceneControls(map){
  const lights=$('lights'),pin=$('pinToggle'),heat=$('heatToggle');
  let grid,job=0;
  map.terrainMode='loading';
  map.setQuality=mode=>{
    if(!terrainModes.includes(mode))return;
    map.quality=mode;map.effectiveQuality=terrainQuality(mode,globalThis.navigator);
    map.cache=null;map.mark(true);map.onQuality?.();
  };
  map.setQuality(terrainModes.includes(map.quality)?map.quality:'auto');
  const pressed=(b,v)=>b.setAttribute('aria-pressed',String(v));
  const update=map.refreshControls=()=>{
    const hot=!!map.layers.heat,show=map.layers.photos&&!hot;
    pressed(pin,show);pressed(heat,hot);
    $('pinKey').hidden=!show;
    $('heatScale').hidden=!hot;
    $('shadeOptions').hidden=!map.layers.terrain;
    $('scene').dataset.light=map.layers.terrain?map.light:'plain';
    for(const b of lights.children)pressed(b,b.dataset.light===map.light);
    heat.disabled=!!activePlan()||!!activeVisit();
    if(hot&&heat.disabled){map.layers.heat=false;return update();}
    heat.title=heat.disabled?'请先返回列表，再看照片热力':'照片热力  H';
    document.querySelector('#options [data-layer="photos"]')?.setAttribute('aria-pressed',String(show));
  };
  map.paintHeat=c=>drawDensity(map,c);
  installExploreMenu(map);
  function refresh(){
    map.hideHover();map.mark(true);options();update();
  }
  heat.onclick=()=>{
    if(!map.layers.heat&&!map.photos.some(p=>p.xy&&(!map.active||map.hooks.inScope(p,map.active)))){
      toast('当前范围没有带坐标的照片');return;
    }
    map.layers.heat=!map.layers.heat;
    refresh();
  };
  pin.onclick=()=>{
    map.layers.photos=map.layers.heat||!map.layers.photos;map.layers.heat=false;refresh();
  };
  $('options').addEventListener('click',e=>{
    const button=e.target.closest('button');
    if(!button)return;
    if(button.dataset.layer==='photos'&&map.layers.heat){
      map.layers.heat=false;map.layers.photos=true;refresh();
      e.stopPropagation();
    }
    if(button.dataset.light)relight(button.dataset.light).catch(()=>toast('暂时无法切换光照'));
    update();
  });
  $('style').addEventListener('click',()=>{
    update();
    if(map.layers.heat)document.querySelector('#options [data-layer="photos"] i')?.remove();
  });
  async function relight(mode){
    if(!grid||!Object.hasOwn(lightModes,mode))return;
    const id=++job;
    map.light=mode;update();
    const result=await terrainLighting(grid,mode,()=>job===id);
    if(id!==job||!result)return;
    map.terrainAtlas=result;
    map.cache=null;map.mark(true);
  }
  document.addEventListener('keydown',e=>{
    if(e.isComposing||e.repeat||e.defaultPrevented||e.altKey||e.metaKey||e.ctrlKey||isOpen()||
      e.target.closest('input,select,textarea,[contenteditable]'))return;
    const b=({h:heat,p:pin})[e.key.toLowerCase()];
    if(b&&!b.disabled){e.preventDefault();b.click();}
  });
  update();
  function withoutGrid(){
    lights.hidden=true;map.terrainMode=map.relief?'relief':'plain';map.onQuality?.();
  }
  loadGrid().then(async heights=>{
    if(!heights){withoutGrid();return;}
    grid=heights;
    await relight(map.light);
    map.terrainMode='relief';map.onQuality?.();
    lights.hidden=false;
    const label=document.createElement('span');
    label.textContent=' · Mapzen';$('earth').after(label);
    if($('terrain').disabled){$('terrain').disabled=false;map.layers.terrain=true;refresh();}
  }).catch(withoutGrid);
}

// Menus and map clicks share hit testing. Limit browsing to the active filter.
function installExploreMenu(map){
  const el=$('quickExplore');
  const close=()=>{el.hidden=true;el.replaceChildren();};
  function command(name,glyph,handler){
    const b=document.createElement('button');b.innerHTML=icon(glyph)+esc(name);
    b.onclick=()=>{close();handler();};el.appendChild(b);
  }
  map.hooks.context=(x,y)=>{
    close();closePop();map.stop();map.mark(true);
    const hit=map.hit(x,y);
    if(hit?.rows){
      command('查看照片 · '+hit.rows.length+' 张','gallery',()=>albumView(hit.rows));
      command('展开拍摄位置','pin',()=>showGroup(hit.rows));
    }else if(hit==='south'){
      command('查看南海诸岛','map',()=>map.move(map.fit(map.south)));
    }else if(hit?.path){
      const rows=map.photos.filter(p=>inScope(p,hit));
      command('进入'+hit.name,'map',()=>selectRegion(hit));
      if(rows.length)command('查看精选 · '+rows.length+' 张','gallery',()=>albumView(rows));
    }
    command('以此为中心放大','plus',()=>{
      const [a,b]=map.world(x,y);map.move({x:a,y:b,s:map.view.s*2.2});
    });
    if(map.active)command('返回上一级','back',()=>selectRegion(map.province===map.active?null:map.province));
    command('返回全国','fit',goHome);
    el.hidden=false;
    el.style.left=clamp(x,6,map.w-el.offsetWidth-6)+'px';
    el.style.top=clamp(y,6,map.h-el.offsetHeight-6)+'px';
    el.firstElementChild?.focus({preventScroll:true});
  };
  document.addEventListener('pointerdown',e=>{if(!el.hidden&&!el.contains(e.target))close();},true);
  document.addEventListener('keydown',e=>{
    if(el.hidden)return;
    if(e.key==='Escape'){e.preventDefault();e.stopPropagation();close();map.el.focus();return;}
    if(e.key==='ArrowDown'||e.key==='ArrowUp'){
      e.preventDefault();e.stopPropagation();
      const b=document.activeElement;
      (e.key==='ArrowDown'?b.nextElementSibling||el.firstElementChild:b.previousElementSibling||el.lastElementChild)?.focus();
    }
  },true);
  map.el.addEventListener('wheel',close,{passive:true});
  window.addEventListener('resize',close);
  window.addEventListener('blur',close);
}
````

</details>

<details>
<summary><code>m3/ui/water.js</code></summary>

````javascript
'use strict';
// Render offline lakes and rivers with the same projection, pitch and zoom as province borders.
(() => {
  const palettes={
    dawn:['#63cdc9','#309eab','#156482','#7ae3d7','#57cccb'],
    noon:['#70d9d5','#31acb6','#186d96','#a4eee5','#58d3d5'],
    dusk:['#52b9bc','#277f98','#185279','#8bd6dc','#60b9cc']
  };

  function shape(points,closed,span=0){
    let west=Infinity,north=Infinity,east=-Infinity,south=-Infinity,area=0;
    for(let i=0;i<points.length;i+=2){
      const x=points[i],y=points[i+1];
      west=Math.min(west,x);east=Math.max(east,x);north=Math.min(north,y);south=Math.max(south,y);
      if(closed&&i)area+=points[i-2]*y-x*points[i-1];
    }
    return {points,closed,area:Math.abs(area)/2,bounds:[west,north,east,south],
      span:span||Math.max(east-west,south-north),paths:[]};
  }

  function decode(encoded){
    if(typeof encoded!=='string'||encoded.length<16||encoded.length>2800000)return null;
    const chars=atob(encoded);
    if(chars.slice(0,4)!=='WTR1')return null;
    const raw=new Uint8Array(chars.length);
    for(let i=0;i<raw.length;i++)raw[i]=chars.charCodeAt(i);
    const buf=new DataView(raw.buffer);
    const nl=buf.getUint32(4,true),nr=buf.getUint32(8,true);
    if(nl+nr>4096||nl+nr===0)return null;
    let pos=12,total=0;
    const lakes=[],rivers=[];
    for(let k=0;k<nl+nr;k++){
      const closed=k<nl,n=buf.getUint32(pos,true);pos+=4;
      total+=n;
      if(n<(closed?4:2)||total>250000||pos+n*8>buf.byteLength)return null;
      const points=new Float32Array(n*2);
      for(let i=0;i<points.length;i+=2){
        const lon=buf.getFloat32(pos,true),lat=buf.getFloat32(pos+4,true);pos+=8;
        if(!(lon>69&&lon<143&&lat>-1&&lat<58))return null;
        const [x,y]=project(lon,lat);
        points[i]=x;points[i+1]=y;
      }
      if(closed&&(points[0]!==points[points.length-2]||points[1]!==points[points.length-1]))return null;
      const row=shape(points,closed);
      if(closed)lakes.push(row);
      else if(n<=129)rivers.push(row);
      else {
        // Compute visibility per 128 river segments. Share endpoints between adjacent segments without bridging gaps or joining channels.  长河每 128 段独立计算可见范围。相邻段共用端点，不跨越断流或拼接河道。
        for(let start=0;start<points.length-2;start+=256){
          rivers.push(shape(points.subarray(start,start+258),false,row.span));
        }
      }
    }
    if(pos!==buf.byteLength)return null;
    return {lakes,rivers};
  }

  function path(row,lod){
    if(row.paths[lod])return row.paths[lod];
    const points=row.points,out=new Path2D();
    const tolerance=Math.min([.016,.004,0][lod],row.span/16);
    let x=points[0],y=points[1];
    out.moveTo(x,y);
    for(let i=2;i<points.length;i+=2){
      const a=points[i],b=points[i+1];
      if(i+2<points.length&&Math.abs(a-x)<tolerance&&Math.abs(b-y)<tolerance)continue;
      out.lineTo(a,b);x=a;y=b;
    }
    if(row.closed)out.closePath();
    row.paths[lod]=out;
    return out;
  }

  ChinaMap.prototype.loadWater=async function(call){
    // Support older hosts without water data. Prefer the latest response to prevent stale layers from overwriting new ones.
    const ticket=this.waterTicket={};
    let layer=null;
    try{
      const response=await call('water',{});
      if(response?.ok!==false&&this.waterTicket===ticket)layer=decode(response?.data);
    }catch(_){ /* A missing or corrupt water layer leaves the rest of the map visible. */ }
    if(this.waterTicket!==ticket)return false;
    const changed=!!(layer||this.waterLayer);
    this.waterLayer=layer;
    if(changed){this.cache=null;this.mark(true);}
    return !!layer;
  };

  ChinaMap.prototype.paintWater=function(c){
    if(!this.waterLayer||this.layers.water===false||!this.all)return;
    const {lakes,rivers}=this.waterLayer,s=this.view.s,box=this.visibleBox;
    const lod=s<31?0:s<115?1:2,close=clamp(Math.log2(Math.max(1,this.z))/4,0,1);
    const [shallows,aqua,deep,shore,river]=palettes[this.light]||palettes.dawn;
    const simple=this.moving||this.effectiveQuality==='low';
    const boxArea=s*s*this.compress;
    c.save();
    try{
      c.clip(this.all,'evenodd');
      c.lineCap='round';c.lineJoin='round';
      for(const row of rivers){
        if(!intersects(box,row.bounds)||row.span*s<7)continue;
        const major=clamp(row.span/4,.22,1);
        const width=(.45+.42*major+close*(.55+.5*major))/s;
        const line=path(row,lod);
        if(close>.4&&!simple){
          c.lineWidth=width+1.1/s;c.strokeStyle='#073d56';c.globalAlpha=.38*close;
          c.stroke(line);
        }
        c.lineWidth=width;c.strokeStyle=river;c.globalAlpha=(.22+.50*major)+close*.22;
        c.stroke(line);
      }
      // Draw lakes over river junctions. Anchor close-up gradients to each lake so colors stay fixed as the map moves.
      c.globalAlpha=1;
      for(const row of lakes){
        if(row.area*boxArea<.85||!intersects(box,row.bounds))continue;
        const lake=path(row,lod),size=row.span*s;
        if(size>19&&!simple){
          const gradient=c.createLinearGradient(...row.bounds);
          gradient.addColorStop(0,shallows);gradient.addColorStop(.43,aqua);gradient.addColorStop(1,deep);
          c.fillStyle=gradient;
        }else c.fillStyle=aqua;
        c.fill(lake,'evenodd');
        if(size>=5){
          c.lineWidth=(.47+.42*close)/s;c.strokeStyle=shore;c.globalAlpha=.73;
          c.stroke(lake);c.globalAlpha=1;
        }
      }
    }finally{c.restore();}
  };
})();
````

</details>

<details>
<summary><code>m3/ui/regions.js</code></summary>

````javascript
// Build regional summaries from this snapshot. Return original photo references without changing decisions or settings.
(() => {
  'use strict';
  const direct=new Set(['北京市','上海市','天津市','重庆市','香港特别行政区','澳门特别行政区']);
  const text=x=>typeof x==='string'?x.trim():'';
  const bounded=(x,max)=>Number.isFinite(x)?Math.min(max,Math.max(0,x)):0;
  const selected=p=>!!p && !p.locationOnly && p.selected!==false && p.selected!==0 &&
    p.pick!==false && p.pick!==0 && (!p.kind || p.kind==='风景照' || p.kind==='单人照');

  function city(p){
    const province=text(p?.province), name=text(p?.city);
    if(!province)return '';
    if(direct.has(province))return province;
    return name===province?'':name;
  }

  function eligible(p){
    // The backend evaluates location sources, regions and exclusions. Manually confirmed cities may count without coordinates.  后端已按定位来源、行政区及排除决定计算是否可以点亮。没有经纬度的手动城市也有效。
    return selected(p) && p.lightsPlace===true && !!text(p.province) &&
      (!p.source || p.source==='GPS原始定位' || p.source==='用户手动确认' || p.source==='人工确认');
  }

  function valid(v){
    if(!/^\d{4}(?:-\d{2}(?:-\d{2})?)?$/.test(v))return false;
    const year=+v.slice(0,4), month=+v.slice(5,7), day=+v.slice(8);
    if(year<1900)return false;
    if(v.length===4)return true;
    if(month<1 || month>12)return false;
    return v.length===7 || day>0 && day<=new Date(Date.UTC(year,month,0)).getUTCDate();
  }

  function period(p){
    if(!p)return '';
    // Until a date is confirmed, albums, nearby photos, filenames and timeline years cannot establish it.
    if(p.timeStatus){
      // Group by the local capture day. Preserve time zones and leave gaps in dates intact.  地图按拍摄地的日历日汇总，不转时区，也不补齐缺失的日期。
      const value=text(p.confirmedTime).replace(/^(\d{4}-\d{2}-\d{2})T(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d)?$/,'$1');
      return p.timeStatus==='confirmed' && valid(value)?value:'';
    }
    const raw=text(p.taken);
    const day=p.captureDay===undefined ? raw.slice(0,10) : text(p.captureDay);
    if(day.length!==10 || !valid(day))return '';
    if(raw && (raw.slice(0,10)!==day || !/^\d{4}-\d{2}-\d{2}(?:[T ](?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:[.,]\d+)?)?(?:Z|[+-](?:[01]\d|2[0-3]):?[0-5]\d)?)?$/.test(raw)))return '';
    return day;
  }

  const dateLabel=d=>d?d.split('-').map((n,i)=>Number(n)+['年','月','日'][i]).join(''):'';
  function rangeLabel(start,end){
    if(start===end)return dateLabel(start);
    const month=start.slice(5,7)===end.slice(5,7)?'':Number(end.slice(5,7))+'月';
    return dateLabel(start)+'至'+month+Number(end.slice(8))+'日';
  }

  function unique(rows,accept){
    const seen=new Set(),out=[];
    for(const p of rows){
      const key=p?.id??p;
      if(accept(p) && !seen.has(key)){seen.add(key);out.push(p);}
    }
    return out;
  }

  function describe(rows){
    const known=rows.map(period).filter(Boolean);
    const days=new Set(known), periods=[];
    // When coarse and exact dates overlap, their order is unknown. Summarize at the precision both support.  年或月与更精确的照片重叠时无法判断谁先谁后，摘要只保留共同可证实的精度。
    // Merge exact capture dates within one year when consecutive gaps are at most seven days. Periods do not measure trip counts.  只合并同一年内相邻不超过七天的完整拍摄日。时段不等同于旅行次数。
    for(const d of [...days].sort()){
      if(d.length>4 && days.has(d.slice(0,4)) || d.length>7 && days.has(d.slice(0,7)))continue;
      const prev=periods.at(-1);
      if(d.length===10 && prev?.end.length===10 && d.slice(0,4)===prev.end.slice(0,4) &&
         Date.parse(d)-Date.parse(prev.end)<=7*86400000)prev.end=d;
      else periods.push({start:d,end:d});
    }
    for(const slot of periods)slot.label=rangeLabel(slot.start,slot.end);
    const first=periods[0]?.start||'', last=periods.at(-1)?.end||'';
    const firstLabel=dateLabel(first),lastLabel=dateLabel(last),same=periods.length===1;
    return {first,last,firstLabel,lastLabel,same,known:known.length,periods,
      years:[...new Set(periods.map(t=>t.start.slice(0,4)))],
      label:!first?'':same?periods[0].label:'首次 '+firstLabel+' · 最近 '+lastLabel};
  }
  const summary=rows=>describe(unique(rows,eligible));

  const scopeKey=(province,town,year)=>JSON.stringify([province,direct.has(province)?'':town,year]);
  // Index each snapshot once so panning, year changes and hover need no host calls.
  const linkedCache=new WeakMap();
  function linked(rows){
    if(!Array.isArray(rows))return null;
    if(!linkedCache.has(rows)){
      const table=new Map();
      for(const r of rows){
        if(!r?.province||!Number.isInteger(r.cover))continue;
        table.set(scopeKey(r.province,r.city||'',r.year||''),r.cover);
      }
      linkedCache.set(rows,table);
    }
    return linkedCache.get(rows);
  }
  function settings(source={}){
    const other=new Set(source.tripCovers||[]), albums=new Map();
    for(const s of source.stories||[])if(s.cover!=null && s.ids?.includes(s.cover))other.add(s.cover);
    for(const s of source.albumSettings||[])if(s.cover!=null)
      albums.set(scopeKey(s.province||'',s.city||'',s.year||''),s.cover);
    return {other,albums,covers:source.covers||{},linked:linked(source.mapCovers)};
  }

  function place(p){
    // City centers, street coordinates and themes cannot establish landmarks.
    const name=text(p.spot)||text(p.area)||(!p.cityCenter && p.waterContext==='lake'?text(p.scenePlace):'');
    return name===p.province || name===city(p)?'':name;
  }

  function candidate(p,prefs){
    const positioned=eligible(p);
    const town=positioned?scopeKey(p.province,city(p),''):'';
    const landmark=positioned?place(p):'';
    const day=period(p), topic=text(p.theme)||text(p.tags?.[0]);
    const theme=topic==='山川雪峰'?'峰峦奇境':topic;
    const ratio=p.w>0 && p.h>0?p.w/p.h:0;
    // Favor horizontal covers that crop well. Allow missing dimensions and assess quality independently of resolution.  地图封面偏好裁切损失较少的横向构图。缺尺寸时不惩罚，也不凭分辨率判定画质。
    const framing=ratio?12-14*Math.min(1.5,Math.abs(Math.log(ratio/1.55))):0;
    // Break quality ties in favor of named scenery. City-center placeholders earn no landmark bonus.  同等质量下优先选有具体地名的景观。仅以市中心示意的照片不作地标加分。
    const base=bounded(p.score,100)+bounded(p.rating,5)*6+(p.favorite?54:0)+
      (p.kind==='风景照'?7:0)+(landmark&&!p.cityCenter?8:0)+framing;
    const manual=!!(p.key && prefs.covers[p.key]===p.id || prefs.other.has(p.id));
    return {p,day,theme,town,landmark,base,manual};
  }

  function repeated(a,b){
    const p=a.p,q=b.p;
    if(p.burst && p.burst===q.burst || p.sim && p.sim===q.sim)return true;
    const named=a.landmark && a.landmark===b.landmark && a.town===b.town;
    const keyed=p.key && p.key===q.key;
    if(named || keyed)return a.day===b.day || (a.theme===b.theme && p.kind===q.kind);
    if(!a.town || a.town!==b.town || a.day!==b.day || a.theme!==b.theme || p.kind!==q.kind ||
       p.cityCenter || q.cityCenter)return false;
    return [p.lon,p.lat,q.lon,q.lat].every(Number.isFinite) &&
      Math.hypot((p.lon-q.lon)*Math.cos(p.lat*Math.PI/180),p.lat-q.lat)<.001;
  }

  function variety(a,chosen){
    let extra=0;
    if(a.town && !chosen.some(b=>b.town===a.town))extra+=26;
    if(a.landmark && !chosen.some(b=>b.landmark===a.landmark && b.town===a.town))extra+=16;
    if(a.theme && !chosen.some(b=>b.theme===a.theme))extra+=22;
    if(a.day && !chosen.some(b=>b.day.slice(0,7)===a.day.slice(0,7)))extra+=13;
    if(a.p.kind && !chosen.some(b=>b.p.kind===a.p.kind))extra+=7;
    return extra;
  }

  function choose(rows,options,prefs){
    const limit=Number.isInteger(options.limit)?bounded(options.limit,3):3;
    if(!limit || rows.length<=1)return rows.slice(0,limit);
    const head=rows[0], province=options.province??(rows.every(p=>p.province===head.province)?head.province:'');
    const town=options.city??(province && rows.every(p=>city(p)===city(head))?city(head):'');
    const year=String(options.year||'');
    const album=prefs.albums.get(scopeKey(province,town,year));
    const fallback=prefs.albums.get(scopeKey(province,town,''));
    const explicit=options.cover?.id??options.cover;
    const linked=province&&options.level!=='place'?
      prefs.linked?.get(scopeKey(province,town,year)):null;
    const pool=rows.map(p=>candidate(p,prefs)), chosen=[];
    while(chosen.length<limit){
      let best=null,max=-Infinity;
      for(const a of pool){
        if(chosen.some(b=>a===b || repeated(a,b)))continue;
        const id=a.p.id;
        // Pick the manual cover for this scope first. Balance scenery, cities, time periods and people in remaining slots.  先选本范围的手动封面。其余位置兼顾不同风景、城市、时段与人物。
        // Keep province and city links within the visible set, region and year. Apply manual settings only to their own scope.  省市联动不能跨当前可见集合、行政区或年份。手动设置仅在对应范围有效。
        const match=id===linked&&eligible(a.p)&&a.p.kind==='风景照'&&a.p.province===province&&
          (!town||city(a.p)===town)&&(!year||(a.day.slice(0,4)||'时间未知')===year);
        const priority=id==null?0:id===explicit?5:id===album?4:id===fallback?3:match?2:a.manual?1:0;
        const score=a.base+(chosen.length?variety(a,chosen)+(a.manual?20:0):priority*1000);
        if(score>max || score===max && id<best.p.id){best=a;max=score;}
      }
      if(!best)break;
      chosen.push(best);
    }
    return chosen.map(a=>a.p);
  }

  // Ranking can include selections with uncertain locations. This provides no evidence of a visit.
  function picks(rows,options={}){
    const list=unique(rows,selected);
    return choose(list,options,list.length>1?settings(options.source):null);
  }

  function groups(rows,level='province',options={}){
    if(!['province','city','place'].includes(level))return [];
    const buckets=new Map(),prefs=settings(options.source);
    for(const p of unique(rows,eligible)){
      const province=text(p.province),town=level==='province'?'':city(p);
      const name=level==='province'?province:level==='city'?town:place(p);
      if(!name)continue;
      const key=JSON.stringify([province,town,name]);
      if(!buckets.has(key))buckets.set(key,{key,name,province,city:town,rows:[]});
      buckets.get(key).rows.push(p);
    }
    return Array.from(buckets.values(),g=>({
      ...g,count:g.rows.length,time:describe(g.rows),
      picks:choose(g.rows,{...options,level,province:g.province,city:g.city},prefs)
    })).sort((a,b)=>b.count-a.count || b.time.last.localeCompare(a.time.last) || a.name.localeCompare(b.name,'zh-CN'));
  }

  const api=Object.freeze({summary,picks,groups,eligible,city,period});
  if(typeof window!=='undefined')window.M5Regions=api;
  if(typeof module!=='undefined' && module.exports)module.exports=api;
})();
````

</details>
