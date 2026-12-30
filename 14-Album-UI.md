# Albums and viewer · 相册与照片查看器

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m3/ui/albums.css</code></summary>

````css
/* Travel albums share the map palette and fonts but manage scrolling and focus independently. */
#options{overflow-y:auto}
#options #historyMode{margin-top:10px;border-top:1px solid var(--line);border-radius:0}
body.albumsOpen #workspace,body:has(#m4Viewer[open])>header{visibility:hidden}
body.albumsOpen header :is(#searchBox,#yearBox,#sync,#style,#quiet){display:none}
#m4Album{
  --paper:#0c171c;--ink:#f5f2e9;--dim:#99abae;--honey:#ead0a2;
  --space:clamp(32px,4.7vw,140px);--bar:68px;
  position:fixed;inset:var(--head) 0 0;z-index:6;
  width:100%;height:calc(100vh - var(--head));max-width:none;max-height:none;margin:0;
  padding:0;box-shadow:none;overflow:hidden;border:0;border-radius:0;background:var(--paper);color:var(--ink);
  font-family:"Segoe UI","Microsoft YaHei UI",sans-serif;
}
#m4Album button{transition:background-color .2s,color .2s,box-shadow .2s}
#m4Album :is(button,select,input,textarea):focus-visible{outline:2px solid var(--honey);outline-offset:-2px}
.maScroll{height:100%;overflow-y:auto;overflow-x:hidden;overscroll-behavior:contain;scrollbar-width:thin;scrollbar-color:#536467 #122026}
.maHero{height:clamp(296px,44vh,560px);min-height:296px;position:relative;isolation:isolate;background:radial-gradient(ellipse at 75% 40%,#56737c,#253e47 50%,#172631)}
.maBar,.maBar>div,.maHeading .maActs,.maPager,.maSteps,.maTools,.maFilters,.maTabs,.maLayouts,.maFilters label,.maByline,.maSaveRow,.maSheetHead,.maSearch,.maMeta,.maKicker{display:flex;align-items:center}
.maBar{height:var(--bar);position:absolute;top:0;left:0;right:8px;padding:0 var(--space);justify-content:space-between;z-index:4;background:linear-gradient(#02121770,transparent);transition:background-color .15s}
.maBar.maSolid{background:#0b171bf5;backdrop-filter:blur(12px);border-bottom:1px solid #ffffff0b}
.maBar>div{gap:12px}
.maRule{width:1px;height:16px;background:#ffffff35;display:block;flex:none}
.maBar button{padding:9px 12px;color:#fffcf4;letter-spacing:.6px;text-shadow:0 1px 4px #0005}
.maBar .maLeft{margin-left:-12px}
.maBar .maRight{margin-right:-11px;gap:5px}
.maBar button:hover,.maPager button:hover{background:#0b191d59}
.maBar [data-m=destinations] span{max-width:32vw;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.maBar [data-m=destinations] svg:last-child,.maFilters label svg:last-child{width:14px;height:14px}
.maBack,.maSky,.maBack img{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;overflow:hidden}
.maBack img{object-fit:cover;object-position:50% 49%;animation:maLand .55s ease-out}
.maBack.maContain img:last-child{object-fit:contain;object-position:72% 50%;filter:drop-shadow(0 0 28px #06131680)}
.maBack img.maSoft{filter:blur(38px);transform:scale(1.2);opacity:.7}
.maSky{background:linear-gradient(90deg,#05141be0 0%,#091a2180 29%,#0a181f1a 64%,#0a161f17 100%),linear-gradient(to top,#081419c7,#0a171c00 40%,#0a172000 73%,#03101566)}
.maHeading{position:absolute;bottom:clamp(28px,5.1vh,72px);left:var(--space);max-width:60%;text-shadow:0 2px 13px #030c1340}
.maHeading:has(.maCategories){max-width:calc(100% - var(--space) * 2 - 210px)}
.maKicker{gap:13px;font-size:13px;letter-spacing:.28em;color:#f9e3bd;margin-bottom:14px}
.maKicker i{width:32px;height:1px;background:currentColor}
#m4Album .maHeading h1{font:600 clamp(46px,4.4vw,82px)/1.16 'STZhongsong','SimSun',serif;letter-spacing:.12em;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;color:#fffaf0}
#m4Album .maLong h1{font-size:clamp(34px,3.3vw,60px);letter-spacing:.055em}
.maMeta{font-size:14px;color:#f0f1e8;margin-top:16px;letter-spacing:1px;white-space:nowrap}
.maMeta span+span{border-left:1px solid #ffffff61;padding-left:17px;margin-left:17px;line-height:1}
.maActs{margin-top:27px;gap:13px}
.maActs button{height:40px;padding:0 18px;letter-spacing:.7px;background:#0f1c203a;backdrop-filter:blur(10px);border:1px solid #fff5}
.maActs button:hover{background:#192d34aa}
.maPager{position:absolute;bottom:clamp(28px,5.1vh,72px);right:var(--space);flex-direction:column;align-items:flex-end;gap:8px}
.maPager .maCredit{padding:6px;font-size:12px;letter-spacing:.8px;color:#f5f0e7;font-variant-numeric:tabular-nums}
.maCredit span{max-width:22vw;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.maCredit svg{width:16px}
.maSteps{gap:13px;font-size:13px;font-variant-numeric:tabular-nums;letter-spacing:.5px}
.maSteps button{width:38px;height:38px;padding:0;border-radius:50%;border:1px solid #ffffff6b;background:#11191933}
.maSteps button:hover{background:#ffffff36}
.maSteps i{width:36px;height:1px;background:#ffffff80}
.maSteps b{font-size:16px;font-weight:500}
.maSteps span{color:#f3f2efd9}
.maTools{position:sticky;top:var(--bar);height:78px;justify-content:space-between;z-index:2;background:#0c171cf5;backdrop-filter:blur(20px);padding:0 var(--space);box-shadow:0 1px #ffffff0b;gap:14px}
.maTabs{height:100%;gap:clamp(16px,2.5vw,48px)}
.maTabs button{height:100%;border-radius:0;padding:0 1px;color:#b3c1c3;font-size:15px;letter-spacing:.65px;position:relative;white-space:nowrap}
.maTabs small{font-size:12px;color:var(--dim);font-variant-numeric:tabular-nums}
.maTabs button:hover{background:transparent}
.maTabs button[aria-pressed=true],.maTabs button[aria-pressed=true] small{color:var(--honey)}
.maTabs button[aria-pressed=true]::after{content:"";position:absolute;bottom:0;left:0;right:0;height:2px;background:var(--honey)}
.maTabs svg{width:16px}
.maFilters{gap:12px;color:#c4cfd1}
.maFilters label{position:relative}
.maFilters label svg{position:absolute;left:11px;pointer-events:none;width:16px}
.maFilters label svg:last-child{left:auto;right:10px}
.maFilters select{padding:0 31px 0 36px;height:36px;font:13px 'Microsoft YaHei UI',sans-serif;appearance:none;cursor:pointer;color:inherit;background:#111e24;letter-spacing:.4px;border-radius:6px;border:1px solid #ffffff1c}
.maFilters button{width:35px;height:35px;color:#adbdc1;padding:6px}
.maAscending svg{transform:scaleY(-1)}
.maLayouts{gap:4px}
.maLayouts button[aria-pressed=true]{color:var(--honey);background:#f6deb614;box-shadow:0 0 0 1px #eed7b237 inset}
.maContent{margin:0 var(--space);padding:24px 0 64px;min-height:40vh}
.maContent.maWindowed{overflow-anchor:none}
.maDays{display:grid;align-items:start;row-gap:18px}
.maDay h2{display:flex;align-items:center;gap:12px;margin:0 0 14px;color:var(--honey);font:normal clamp(16px,1.4vw,20px) var(--serif);letter-spacing:.04em}
.maDay h2 small{font:13px 'Microsoft YaHei UI',sans-serif;color:var(--dim);letter-spacing:0}
.maDay h2::after{content:"";height:1px;flex:1;background:var(--line)}
.maFalls{position:relative}
.maFalls article{position:absolute;top:0;left:0}
.maTile,.maGroups button{position:relative;border-radius:9px;overflow:hidden;isolation:isolate;background:#192a31}
.maTile [data-shot],.maPaper,.maPaper img{position:absolute;inset:0;width:100%;height:100%;padding:0;overflow:hidden}
.maPaper{display:grid;place-items:center}
.maPaper>svg{color:#93b4bf47;width:38px;height:38px}
.maBroken:after{content:"预览暂不可用";position:absolute;top:65%;font-size:12px;color:var(--dim)}
.maPaper img{opacity:0;object-fit:contain;transition:opacity .28s,transform .48s;pointer-events:none}
.maPaper img.maLoaded{opacity:1}
.maPaper:has(.maLoaded)>svg{display:none}
.maByline,.maCaption{position:absolute;inset:auto 0 0;padding:36px 15px 12px;gap:8px;justify-content:space-between;text-align:left;color:#fff;text-shadow:0 1px 5px #0006;background:linear-gradient(transparent,#07161caa)}
.maByline b,.maCaption b{font-size:13px;letter-spacing:.6px;font-weight:500;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.maByline small{font-size:12px;color:#f3f2efdc;white-space:nowrap}
.maTile .maHeart{position:absolute;top:11px;right:11px;border-radius:50%;background:#0d171e68;width:33px;height:33px;opacity:0;backdrop-filter:blur(7px)}
.maTile:hover .maHeart,.maTile:focus-within .maHeart,.maHeart[aria-pressed=true]{opacity:1}
.maHeart[aria-pressed=true] svg{fill:#f4c091;color:#f4c091}
.maTile:hover img,.maGroups button:hover img{transform:scale(1.025)}
.maEmpty{padding:65px 0;text-align:center;color:#acbbbc}
.maEmpty svg{width:36px;height:36px;margin-bottom:10px}
.maEmpty button{color:var(--honey);margin-top:7px}
.maMonth{display:grid;grid-template-columns:minmax(170px,16%) 1fr;gap:26px}
.maMonth+.maMonth{margin-top:30px;padding-top:30px;border-top:1px solid var(--line)}
.maMonth>div:first-child{height:fit-content;position:sticky;top:calc(var(--bar) + 100px)}
.maMonth h2{font:normal 24px var(--serif);letter-spacing:1px;margin-bottom:16px;color:var(--honey)}
.maMonth p{font-size:13px;color:#bdcdce;margin-top:7px}
.maStrip,.maGroups{display:grid;grid-template-columns:repeat(auto-fill,minmax(208px,1fr));gap:12px}
.maStrip .maTile{aspect-ratio:1.3}
.maStrip .maByline{padding:24px 10px 8px}
.maGroups{grid-template-columns:repeat(auto-fill,minmax(285px,1fr));gap:18px}
.maGroups button{padding:0;aspect-ratio:1.48}
.maGroups img{object-fit:cover}
.maCaption{display:flex;flex-direction:column;padding:42px 20px 18px;gap:3px;background:linear-gradient(transparent,#051519da)}
.maCaption b{font:600 23px var(--serif)}
.maCaption small{color:#efeddf}
.maShade{position:absolute;inset:0;z-index:8;background:#051015a6;backdrop-filter:blur(10px);display:grid;place-items:center}
.maSheet{width:min(620px,80%);max-height:80vh;overflow:auto;padding:25px 30px 30px;border:1px solid #e8eeea26;border-radius:16px;background:#142329;box-shadow:0 22px 80px #0005}
.maSheetHead,.maSaveRow{justify-content:space-between}
.maSheetHead{margin-bottom:12px}
.maSheetHead h2{font:600 24px var(--serif);letter-spacing:2px}
.maSheet p,.maSaveRow{color:#b4c1c3;font-size:13px}
.maSheet textarea{width:100%;height:200px;background:#0a191f9c;border:1px solid #fff2;border-radius:9px;color:var(--ink);font:15px/1.95 'Microsoft YaHei UI',sans-serif;resize:vertical;padding:14px 16px;margin:16px 0;user-select:text}
.maUnsaved{margin-bottom:10px;color:var(--honey)}
.maUnsaved button{color:#ffc9ad;text-decoration:underline}
.maSheet :is([data-m=saveNote]){background:var(--honey);color:#152123;padding:9px 20px;font-weight:600}
.maSearch{background:#07151b80;border:1px solid #ffffff25;padding:10px 14px;gap:8px;border-radius:8px}
.maSearch input{flex:1}
.maDest{margin-top:16px}
.maProvince{display:flex;align-items:flex-start;gap:12px;padding:8px 0;border-bottom:1px solid var(--line)}
.maProvince>button{justify-content:flex-start;color:#f6efdd;flex:none;min-width:125px}
.maProvince>div{display:flex;gap:6px;flex-wrap:wrap;color:#c4d2d3}
.maProvince button[aria-pressed=true]{background:#edcc9916;color:var(--honey)}
.maNoResults{padding:14px}
.maNotice{position:absolute;left:50%;transform:translateX(-50%);bottom:35px;z-index:10;padding:10px 22px;background:#071217f0;border:1px solid #e9d3a735;border-radius:9px;color:#ffe9bc;pointer-events:none}
@keyframes maLand{from{opacity:.42}to{opacity:1}}
@media(min-width:1750px){
  #m4Album{--space:min(8vw,172px);--bar:76px}
  .maTools{height:88px}
  .maTabs button,.maBar button{font-size:16px}
  .maContent{padding-top:30px}
}
@media(max-width:1150px),(max-height:740px){
  #m4Album{--space:34px;--bar:56px}
  .maHero{height:43vh;min-height:265px}
  .maKicker{font-size:12px;margin-bottom:10px}
  #m4Album .maHeading h1{font-size:43px}
  #m4Album .maLong h1{font-size:32px}
  .maMeta{font-size:13px;margin-top:12px}
  .maHeading,.maPager{bottom:27px}
  .maActs{gap:10px;margin-top:19px}
  .maActs button{height:36px;font-size:13px}
  .maTools{height:63px}
  .maTabs{gap:18px}
  .maTabs button{font-size:14px;gap:5px}
  .maFilters{gap:8px}
  .maContent{padding-top:17px}
  .maGroups{grid-template-columns:repeat(3,1fr);gap:12px}
}
@media(max-width:875px){
  #m4Album{--space:18px}
  .maTabs small,.maPager .maCredit,.maMeta span:nth-child(3),.maBar .maRule,.maBar .maLeft button>svg:last-child{display:none}
  .maGroups{grid-template-columns:repeat(2,1fr)}
  .maTabs,.maBar>div{gap:8px}
}
@media(max-width:740px){
  .maHeading:has(.maCategories){max-width:calc(100% - var(--space) * 2 - 158px)}
  .maTools:has(.maFilters) .maTabs svg{display:none}
}
@media(max-width:605px){
  .maHeading:has(.maCategories){max-width:calc(100% - var(--space) * 2)}
  .maHero:has(.maCategories) .maPager{bottom:92px}
  .maHero:has(.maCategories) .maMeta span+span{display:none}
}
@media(hover:none){.maTile .maHeart{opacity:1}}
@media(prefers-reduced-motion:reduce){
  #m4Album,#m4Album *{scroll-behavior:auto;animation:none!important;transition:none!important}
}
````

</details>

<details>
<summary><code>m3/ui/albums.js</code></summary>

````javascript
'use strict';
// Map and albums share a snapshot. Use stable IDs after reclassification or removal from selections.
window.M4Album=(()=>{
  const paths={
    heart:'M20.8 5.6c-2.5-2.7-6.8-2-8.8 1-2-3-6.3-3.7-8.8-1-2.3 2.6-1.8 6.3.6 8.6l8.2 7.1 8.2-7.1c2.4-2.3 2.9-6 .6-8.6Z',
    arrow:'M20 12H4m7-7-7 7 7 7',down:'M6 9l6 6 6-6',
    write:'m4 16 12-12 4 4-12 12-5 1zM14 6l4 4M12 21h9',
    split:'M3 5h6v14H3zm12 0h6v14h-6zM12 2v20',
    time:'M5 5h15v16H4V5Zm3-3v6m8-6v6M5 11h15M8 15h2m4 0h2',
    waterfall:'M3 3h7v10H3zM14 3h7v5h-7zM3 17h7v4H3zM14 12h7v9h-7z',
    places:'M5 6 2 7v14l6-2 7 2 7-3V5l-3 1M17 7c0 3-5 8-5 8S7 10 7 7a5 5 0 1 1 10 0ZM12 6v1',
    sort:'M5 5h9M5 10h6M5 15h3M17 5v15m-3-3 3 3 3-3',
    lens:'M3 6h5l2-3h4l2 3h5v14H3ZM16 13a4 4 0 1 1-8 0 4 4 0 1 1 8 0',
    mountain:'M2 19 9 8l3 4 4-7 7 14ZM7 12l2 1 2-2m3-2 2 2 2-1',
    dash:'M4 12h16'
  };
  const ico=k=>paths[k]?'<svg viewBox="0 0 24 24" fill="none" width="18" height="18" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="'+paths[k]+'"/></svg>':icon(k);
  const btn=(act,ic,title,text='',attr='')=>'<button type="button" data-m="'+act+'" title="'+esc(title)+'" aria-label="'+esc(title)+'" '+attr+'>'+ico(ic)+esc(text)+'</button>';
  const kinds=['全部精选','风景照','单人照','我的收藏'];
  const root=document.getElementById('m4Album');
  const q=s=>root.querySelector(s);
  let state,wall,observer,layoutTimer,flashTimer,generation=0;
  const scopeName=s=>s.city||s.province||'全国';
  function matches(p,s){
    return (!s.province||s.province===p.province)&&(!s.city||s.city===p.city)&&(!s.year||photoYear(p)===s.year);
  }
  function scope(region){
    if(!region)return {province:'',city:''};
    if(map.isProvince(region))return {province:region.name,city:''};
    return {province:map.byCode.get(region.parent).name,city:region.name};
  }
  function subset(rows){
    const province=rows[0]?.province&&rows.every(p=>p.province===rows[0].province)?rows[0].province:'';
    const city=province&&rows[0].city&&rows.every(p=>p.city===rows[0].city)?rows[0].city:'';
    return {province,city};
  }
  const settings=s=>(source.albumSettings||[]).find(a=>a.city===s.city&&a.province===s.province&&a.year===s.year);
  const activeScope=()=>({province:state.province,city:state.city,year:state.year});
  function title(){
    if(state.rows)return state.groupTitle||titleOf(state.rows);
    return state.city||state.province||'山河拾光';
  }
  function fav(p){return !!p.favorite;}
  function filterRows(rows,kind){
    if(kind===kinds[0])return rows;
    return rows.filter(p=>kind===kinds[3]?fav(p):(p.group?'合照':p.kind)===kind);
  }
  const monthOrDay=t=>t.length<10?monthLabel(t):fdate(t);
  function dateRange(rows){
    const months=distinct(rows.map(p=>photoPeriod(p).slice(0,7))).sort();
    if(!months.length)return unknownTime;
    const fmt=t=>monthLabel(t);
    return fmt(months[0])+(months.length>1?' — '+fmt(months.at(-1)):'');
  }
  const held=new Set();
  function notify(msg){
    const n=q('.maNotice');if(!n)return;
    n.textContent=msg;n.hidden=false;clearTimeout(flashTimer);
    flashTimer=setTimeout(()=>n.hidden=true,2700);
  }
  function keyFor(p){return JSON.stringify([p.province,p.city,p.spot||p.area||'']);}
  function score(p,chosen){
    return (p.id===chosen?1e7:0)+(p.kind==='风景照'?300:0)+(p.w>p.h?160:0)+
      (fav(p)?60:0)+(+p.score||0)+(source.covers[p.key]===p.id?80:0);
  }
  function autoCovers(rows,chosen){
    const ordered=rows.slice().sort((a,b)=>score(b,chosen)-score(a,chosen));
    const used=new Set(),head=[];
    for(const p of ordered){
      if(used.has(keyFor(p)))continue;
      head.push(p);used.add(keyFor(p));if(head.length===5)return head;
    }
    return head.concat(ordered.filter(p=>!head.includes(p))).slice(0,5);
  }
  // Sync only banners opened from province or city pins. Stories, collections and capture points choose their own covers.
  function pinCovers(s){
    if(s.story)return autoCovers(s.base,M4Books.storyCover(s.base,s.story)?.id);
    const chosen=s.pinRegion&&source.mapCovers?
      M5Regions.picks(s.base,{source,...activeScope(),limit:1})[0]?.id:s.prefs.cover;
    return autoCovers(s.base,chosen);
  }
  function refreshPinCover(){
    const s=state;
    if(!s?.pinRegion||s.wall||s.story||s.annual||s.theme||s.slide!==0||!s.base?.length)return;
    const next=pinCovers(s);
    if(next[0]?.id===s.covers[0]?.id)return;
    s.covers=next;
    drawHeading();drawCover();
  }
  function photoLocation(p){
    return distinct([p.city||p.province,p.spot||p.area]).join(' · ')||'地点待核对';
  }
  function mountFrame(){
    root.innerHTML='<div class="maScroll"><div class="maHero">'+
      '<div class="maBack"></div><div class="maSky"></div><div class="maHeading"></div><div class="maPager"></div></div>'+
      '<div class="maTools"></div><div class="maContent"></div></div>'+
      '<div class="maBar"><div class="maLeft">'+btn('back','arrow','返回  Esc',wall?'返回相册':'返回地图')+
      '<i class="maRule"></i>'+(wall?'<span class="maScope"></span>':'<button data-m="destinations" title="选择目的地">'+ico('pin')+'<span></span>'+ico('down')+'</button>')+'</div>'+
      '<div class="maRight">'+btn('locate','fit','在地图上展开照片位置')+'</div></div>'+
      '<div class="maShade" hidden><div class="maSheet" role="dialog" aria-modal="true" aria-labelledby="maSubject"></div></div>'+
      '<div hidden role="status" class="maNotice"></div>';
    placeUndoPhoto(root);
    const scroll=q('.maScroll'),bar=q('.maBar');
    scroll.onscroll=()=>{
      if(!scroll.isConnected)return;
      bar.classList.toggle('maSolid',scroll.scrollTop>22);
      showRange();
    };
  }
  function updateScope(){
    const s=state;
    const all=s.rows||source.photos.filter(p=>matches(p,{...s,year:''}));
    s.years=distinct(all.map(photoYear)).sort((a,b)=>a===unknownTime?1:b===unknownTime?-1:b.localeCompare(a));
    if(!s.years.includes(s.year))s.year='';
    s.base=all.filter(p=>!s.year||photoYear(p)===s.year);
    if(M4Subjects.sections[s.theme]){
      // Apply year, region, search and scenery-only filters before filtering covers, places and full-size views by subcategory.  先应用年份、区域、搜索和「只看纯风景」，再按子类同步筛选封面、地点和大图。
      const rows=s.base;
      s.sectionLabels=['全部',...M4Subjects.sections[s.theme]];
      s.sections=s.sectionLabels.map((name,i)=>i?rows.filter(p=>M4Subjects.detailOf(p,s.theme)===name):rows);
      if(!s.sections[s.section]?.length)s.section=0;
      s.base=s.sections[s.section];
    }
    s.prefs=s.story||settings(s)||{...activeScope(),cover:null,note:''};
    s.covers=pinCovers(s);
    s.slide=0;
    q(wall?'.maScope':'[data-m=destinations] span').textContent=s.story?'旅行故事':scopeName(s);
    q('.maScroll').scrollTop=0;
    drawHeading();drawCover();reloadGrid();
  }
  function themeFilters(s){
    if(!s.sectionLabels)return '';
    return '<div class="maCategories" role="group" aria-label="'+s.theme+'分类">'+s.sectionLabels.map((name,i)=>{
      const n=s.sections[i].length;
      return '<button data-section="'+i+'" aria-pressed="'+(s.section===i)+'"'+(n?'':' disabled')+'>'+
        name+'<small>'+n.toLocaleString('zh-CN')+'</small></button>';
    }).join('')+'</div>';
  }
  function drawHeading(){
    const s=state,rows=s.base;
    const region=distinct([s.province,s.city]).filter(t=>t&&!title().includes(t.replace(/[省市]$/,'')));
    const label=s.story?esc(region.join(' / ')||'实拍影集'):s.annual?'年度影集':s.rows?'照片选集':s.city?esc(s.province):s.province?'中国':'中国 · 旅行相册';
    const count=distinct(rows.map(cityKey)).length;
    const saved=s.prefs.note;
    q('.maHeading').innerHTML='<div class="maKicker"><i></i>'+label+'</div>'+
      '<h1 title="'+esc(title())+'">'+esc(title())+'</h1>'+
      '<div class="maMeta"><span>'+esc(s.story?M4Books.dates(rows):dateRange(rows))+'</span>'+(count>1?'<span>'+count+' 座城市</span>':'')+
      '<span>'+rows.length.toLocaleString('zh-CN')+' 张精选</span></div>'+
      '<div class="maActs">'+
      themeFilters(s)+
      (s.story||!s.rows||s.annual?btn('write','write',saved?'查看随笔':'写随笔',saved?'查看随笔':'写随笔',rows.length?'':'disabled'):'')+
      (s.story?btn('rename','book','修改相册名称','重命名')+
         (members().length?btn('related','time','同地重游','同地重游'):'')+
         (rows.length>1?btn('split','split','拆分相册','拆分'):'')+
         btn('likeBook','heart',s.story.favorite?'取消收藏相册':'收藏整本相册','','aria-pressed="'+!!s.story.favorite+'"'):
       s.rows&&!wall?btn('expand','book','打开所属相册',scopeName(s)+'相册'):'')+'</div>';
    q('.maMini')?.remove();
    if(s.story&&rows.some(p=>p.xy)){
      q('.maHero').insertAdjacentHTML('beforeend','<button class="maMini" data-m="locate" title="在足迹地图查看"><canvas id="storyMap" width="404" height="186"></canvas><span>'+ico('pin')+'拍摄地点'+ico('next')+'</span></button>');
      M4Books.mini(q('#storyMap'),rows);
    }
    q('.maHero').classList.toggle('maLong',title().length>8);
    q('.maHero').classList.toggle('maStory',!!s.story);
  }
  async function drawCover(){
    const s=state,p=s.covers[s.slide],back=q('.maBack'),pager=q('.maPager');
    if(!p){back.replaceChildren();pager.replaceChildren();return;}
    const code=++generation;
    pager.innerHTML='<button class="maCredit" data-m="heroShot" title="查看封面照片">'+ico('lens')+'<span>'+
      esc(photoLocation(p))+'</span>'+esc(photoPeriod(p).slice(0,7).replace('-','.'))+'</button>'+
      '<div class="maSteps">'+(s.story?btn('compose','lens','调整封面构图','构图','disabled'):'')+
      (s.covers.length>1?btn('prevCover','back','上一张封面预览')+
      '<b>'+String(s.slide+1).padStart(2,'0')+'</b><i></i><span>0'+s.covers.length+'</span>'+btn('nextCover','right','下一张封面预览'):'')+'</div>';
    let url='';
    try{url=(await call('preview',{id:p.id,full:false})).image;}catch{}
    if(code!==generation||s!==state)return;
    if(!url)url=pool.get(p.id)?.src;
    if(!url){back.replaceChildren();return;}
    const im=new Image();
    im.alt='';im.draggable=false;im.src=url;
    try{await im.decode();}catch{return;}
    if(code!==generation||s!==state)return;
    const crop=s.story?.cover===p.id&&s.story.coverFocus;
    const contain=!crop&&(im.naturalWidth<im.naturalHeight||p.kind==='单人照');
    if(s.story){
      q('[data-m=compose]').disabled=false;
      if(!contain)im.style.objectPosition=M4Books.position(s.story,p);
    }
    back.classList.toggle('maContain',contain);
    if(contain){
      const soft=im.cloneNode();soft.className='maSoft';
      back.replaceChildren(soft,im);
    }else back.replaceChildren(im);
  }
  function toolbar(){
    const s=state;
    if(s.split){
      q('.maTools').innerHTML='<b>选择要移到新相册的照片</b><div class="maFilters"><span id="splitCount"></span>'+btn('cancelSplit','close','取消','取消')+btn('doSplit','check','拆为新相册','拆为新相册')+'</div>';
      return;
    }
    const tabs=!source.friend?kinds:s.theme==='山河与我'
      ? [kinds[0],kinds[2],'合照'] : [kinds[0],kinds[1],kinds[2],'合照',kinds[3]];
    q('.maTools').innerHTML='<div class="maTabs">'+tabs.map(k=>{
      const n=filterRows(s.base,k).length;
      return '<button data-kind="'+k+'" aria-pressed="'+(s.kind===k)+'">'+(k===kinds[3]?ico('heart'):'')+(source.friend&&s.theme==='山河与我'&&k===kinds[0]?'全部':k)+'<small>'+n.toLocaleString('zh-CN')+'</small></button>';
    }).join('')+'</div><div class="maFilters">'+
      (wall?'':'<label>'+ico('time')+'<select id="m4Year" aria-label="按拍摄年份浏览"><option value="">全部年份</option>'+
      s.years.map(y=>'<option value="'+esc(y)+'" '+(s.year===y?'selected':'')+'>'+esc(y)+(y===unknownTime?'':' 年')+'</option>').join('')+'</select>'+ico('down')+'</label>')+
      btn('sort','sort',s.asc?'时间从早到晚，点击反转':'时间从晚到早，点击反转','',s.asc?'class="maAscending"':'')+
      (s.story?'':'<i class="maRule"></i><div class="maLayouts">'+[['waterfall','瀑布流'],['time','时间轴'],['places','按地点浏览']]
        .map(([m,t])=>btn(m,m,t,'','aria-pressed="'+(s.layout===m)+'"')).join('')+'</div>')+'</div>';
    q('[data-m=locate]').disabled=!s.shown.some(p=>p.xy);
  }
  function heart(p){
    const label=fav(p)?'取消收藏':'收藏照片';
    return '<button class="maHeart" data-heart="'+p.id+'" title="'+label+'" aria-label="'+label+'" aria-pressed="'+fav(p)+'">'+ico('heart')+'</button>';
  }
  function picture(p){
    return '<span class="maPaper">'+ico('mountain')+'<img data-load="'+p.id+'" alt="" draggable="false" decoding="async"></span>';
  }
  function tileContents(p){
    const place=photoLocation(p),date=p.confirmedTime?monthOrDay(p.confirmedTime):fdate(captureDay(p));
    const other=state.theme?M4Subjects.subjects(p).filter(t=>t!==state.theme):[];
    const also=other.length?'另入'+other.join('、'):'';
    return '<button data-shot="'+p.id+'" aria-label="查看 '+esc(place+' '+date+' '+also)+'">'+picture(p)+
      (also?'<span class="maAlso" title="'+esc(also)+'">'+esc(also)+'</span>':'')+
      '<span class="maByline"><b>'+esc(place)+'</b><small>'+esc(date)+'</small></span></button>'+heart(p);
  }
  const tile=p=>'<article class="maTile">'+tileContents(p)+'</article>';
  function reveal(im){
    if(!im.isConnected)return;
    if(im.naturalWidth){
      im.classList.add('maLoaded');
      const art=im.closest('.bkPortrait');
      if(art&&!art.querySelector('.bkSoft')){
        const bg=new Image();bg.alt='';bg.src=im.src;bg.className='bkSoft';art.prepend(bg);
      }
      const par=im.closest('article');
      if(par&&par.style.width&&Math.abs(im.naturalHeight/im.naturalWidth - +par.dataset.ratio)>.035){
        const ratio=im.naturalHeight/im.naturalWidth;
        par.dataset.ratio=ratio;
        const slot=slots.get(par);
        if(slot)slot.ratio=ratio;
        scheduleLayout();
      }
    }else im.closest('.maPaper')?.classList.add('maBroken');
  }
  function scheduleLayout(){
    if(!state||layoutTimer)return;
    layoutTimer=requestAnimationFrame(()=>{layoutTimer=0;if(state){measure();showRange(true);}});
  }
  // Lay out the full album by day, mounting photos only near the viewport.
  // Navigation, filtering and splitting use the full album order and IDs regardless of which nodes are mounted.
  const slots=new WeakMap();
  function ratioOf(p){
    const im=pool.get(p.id);
    return im?.naturalWidth?im.naturalHeight/im.naturalWidth:(p.w&&p.h?p.h/p.w:.72);
  }
  function position(el,x,y,w,h){
    el.style.width=w+'px';el.style.height=h+'px';
    el.style.transform='translate('+x+'px,'+y+'px)';
  }
  function showRange(resize=false){
    const win=state?.windowed;
    if(!win)return;
    const top=win.scroll.scrollTop;
    if(!resize&&Math.abs(top-win.top)<160)return;
    win.top=top;
    const upper=top-760,lower=top+win.scroll.clientHeight+760,focused=document.activeElement;
    for(const {grid,items,origin} of win.groups){
      let next=grid.firstElementChild;
      for(const slot of items){
        let el=slot.el;
        if(origin+slot.y>lower||origin+slot.y+slot.h<upper){
          if(!el)continue;
          if(!el.contains(focused)){
            if(next===el)next=el.nextElementSibling;
            observer.unobserve(el.querySelector('[data-load]'));
            el.remove();slot.el=null;
            continue;
          }
        }
        if(!el){
          if(next)next.insertAdjacentHTML('beforebegin',tile(slot.p));
          else grid.insertAdjacentHTML('beforeend',tile(slot.p));
          el=slot.el=next?next.previousElementSibling:grid.lastElementChild;
          slots.set(el,slot);el.dataset.ratio=slot.ratio;
          if(state.split)el.querySelector('[data-shot]').setAttribute('aria-pressed',String(state.split.has(slot.p.id)));
          observer.observe(el.querySelector('[data-load]'));
          position(el,slot.x,slot.y,win.span,slot.h);
        }else if(resize)position(el,slot.x,slot.y,win.span,slot.h);
        next=el.nextElementSibling;
      }
    }
  }
  function measure(){
    const grids=root.querySelectorAll('.maFalls');if(!grids.length)return;
    const w=q('.maContent').clientWidth,days=q('.maDays');
    const count=Math.max(2,Math.min(7,Math.floor(w/295)+1));
    const gap=w<1100?12:16,span=(w-gap*(count-1))/count;
    // Short days can sit side by side. Keep separate headings and masonry layouts for each day.
    if(days){
      days.style.gridTemplateColumns='repeat('+count+',minmax(0,1fr))';
      days.style.columnGap=gap+'px';
    }
    const win=state.windowed;
    for(const [index,grid] of grids.entries()){
      const group=win?.groups[index],items=group?group.items:grid.children;
      if(group)group.grid=grid;
      if(days)grid.parentElement.style.gridColumn='span '+Math.min(count,items.length);
      const ends=Array(count).fill(0);
      for(const item of items){
        const i=ends.indexOf(Math.min(...ends)),h=span*(group?item.ratio:Number(item.dataset.ratio));
        const x=i*(span+gap),y=ends[i];
        if(group){item.x=x;item.y=y;item.h=h;}
        else position(item,x,y,span,h);
        ends[i]+=h+gap;
      }
      grid.style.height=Math.max(0,...ends)+'px';
    }
    if(win){
      win.span=span;
      const origin=win.scroll.getBoundingClientRect().top-win.scroll.scrollTop;
      for(const group of win.groups)group.origin=group.grid.getBoundingClientRect().top-origin;
    }
  }
  function watchImages(){
    observer?.disconnect();
    observer=new IntersectionObserver((entries,watch)=>{
      if(watch!==observer)return;
      for(const entry of entries){
        const target=entry.target;
        if(!target.isConnected||!state)continue;
        let im=target;
        if(target.dataset.monthPhoto){
          // Timeline cells have fixed proportions. Reserve grid positions and load only nearby images.
          if(!entry.isIntersecting){
            if(target.firstChild&&!target.contains(document.activeElement))target.replaceChildren();
            continue;
          }
          if(target.firstChild)continue;
          const p=source.byId.get(Number(target.dataset.monthPhoto));
          if(!p)continue;
          target.innerHTML=tileContents(p);
          im=target.querySelector('[data-load]');
        }else{
          if(!entry.isIntersecting)continue;
          watch.unobserve(im);
        }
        const id=Number(im.dataset.load);
        im.onload=im.onerror=()=>reveal(im);
        im.dataset.img=id;
        const url=image(id)?.src;
        if(url)im.src=url;
        else if(bad.has(id))reveal(im);
      }
    },{root:q('.maScroll,.bkScroll'),rootMargin:'450px 0px'});
    for(const im of root.querySelectorAll('[data-load],[data-month-photo]'))observer.observe(im);
  }
  function waterfall(rows){
    const win=state.windowed;
    function grid(items){
      if(!win)return '<div class="maFalls">'+items.map(tile).join('')+'</div>';
      win.groups.push({items:items.map(p=>({p,ratio:ratioOf(p)}))});
      return '<div class="maFalls"></div>';
    }
    if(!state.story)return grid(rows);
    // Group visible days only. Story membership cannot supply a missing capture date.
    const groups=getGroups(rows,photoPeriod);
    if(groups.length===1)return grid(rows);
    return '<div class="maDays">'+groups.map(items=>{
      const day=photoPeriod(items[0]);
      const label=day.length===10?monthLabel(day)+Number(day.slice(8))+'日':monthLabel(day);
      return '<section class="maDay"><h2>'+esc(label)+'<small>'+items.length+' 张</small></h2>'+grid(items)+'</section>';
    }).join('')+'</div>';
  }
  function byTime(rows){
    const cell=rows.length>160?p=>'<article class="maTile" data-month-photo="'+p.id+'"></article>':tile;
    const groups=getGroups(rows,p=>photoPeriod(p).slice(0,7));
    return groups.map(g=>{
      const names=distinct(g.map(p=>p.city||p.province));
      return '<section class="maMonth"><div><h2>'+esc(monthLabel(photoPeriod(g[0]).slice(0,7)))+'</h2>'+
        '<small>'+g.length+' 张</small><p>'+esc(names.slice(0,4).join(' · '))+(names.length>4?' 等':'')+'</p></div>'+
        '<div class="maStrip">'+g.map(cell).join('')+'</div></section>';
    }).join('');
  }
  function byPlace(rows){
    state.groups=getGroups(rows,keyFor);
    return '<div class="maGroups">'+state.groups.map((g,i)=>{
      const p=autoCovers(g)[0];
      return '<button data-cluster="'+i+'">'+picture(p)+
        '<span class="maCaption"><small>'+esc(distinct([p.province,p.city]).filter(x=>x!==display(p)).join(' · '))+'</small>'+
        '<b>'+esc(display(p))+'</b><small>'+g.length+' 张　·　'+esc(dateRange(g))+'</small></span></button>';
    }).join('')+'</div>';
  }
  function reloadGrid(preserve=false){
    const s=state,scroll=q('.maScroll'),container=q('.maContent');
    const last=scroll.scrollTop;
    s.shown=filterRows(s.base,s.kind).slice().sort((a,b)=>{
      const dayA=photoPeriod(a),dayB=photoPeriod(b);
      if(!dayA||!dayB)return (!dayA)-(!dayB)||b.id-a.id;
      return (s.asc?1:-1)*(photoStamp(a).localeCompare(photoStamp(b))||a.id-b.id);
    });
    toolbar();
    const rows=s.shown;
    s.windowed=s.layout==='waterfall'&&rows.length>160?{scroll,groups:[]}:null;
    container.classList.toggle('maWindowed',!!s.windowed);
    if(!rows.length){
      const empty=s.kind===kinds[3]?'点照片上的心形，就能在这里回看。':'此范围内还没有'+s.kind+'。';
      container.innerHTML='<div class="maEmpty">'+ico(s.kind===kinds[3]?'heart':'mountain')+'<p>'+empty+'</p>'+
        (s.base.length?'<button data-kind="全部精选">查看全部精选</button>':btn('destinations','pin','选择目的地','选择目的地'))+'</div>';
    }else if(s.layout==='places')container.innerHTML=byPlace(rows);
    else if(s.layout==='time')container.innerHTML=byTime(rows);
    else{
      container.innerHTML=waterfall(rows);
      if(!s.windowed)container.querySelectorAll('.maTile').forEach((el,i)=>{el.dataset.ratio=ratioOf(rows[i]);});
      measure();
    }
    watchImages();
    scroll.scrollTop=preserve?last:Math.min(last,Math.max(0,q('.maHero').offsetHeight-q('.maBar').offsetHeight));
    showRange(true);
  }
  function panel(name,head,html){
    const s=state;
    s.panel=name;
    s.returning=document.activeElement;
    q('.maShade').hidden=false;
    q('.maScroll').inert=q('.maBar').inert=true;
    q('.maSheet').innerHTML='<div class="maSheetHead"><h2 id="maSubject">'+esc(head)+'</h2>'+btn('closePanel','close','关闭')+'</div>'+html;
    q('.maSheet').scrollTop=0;
    (q('.maSheet textarea')||q('.maSheet input')||q('[data-m=closePanel]')).focus({preventScroll:true});
  }
  function dismiss(force=false){
    const s=state;
    if(s.saving)return;
    if(!force&&((s.panel==='write'&&q('textarea').value!==s.prefs.note)||(s.panel==='rename'&&q('#storyName').value!==q('#storyName').defaultValue))){
      q('.maUnsaved').hidden=false;q('.maUnsaved button').focus();return;
    }
    s.panel='';
    q('.maShade').hidden=true;q('.maSheet').replaceChildren();
    q('.maScroll').inert=q('.maBar').inert=false;
    if(s.returning?.isConnected)s.returning.focus({preventScroll:true});
  }
  function destinations(){
    const groups=new Map();
    for(const p of source.photos){
      if(!p.province)continue;
      if(!groups.has(p.province))groups.set(p.province,{n:0,cities:new Map()});
      const g=groups.get(p.province);g.n++;
      if(p.city&&p.city!==p.province)g.cities.set(p.city,(g.cities.get(p.city)||0)+1);
    }
    const s=state;
    s.dest=[];
    function item(province,city,count){
      const n=s.dest.push({province,city})-1;
      return '<button data-place="'+n+'" aria-pressed="'+(!s.rows&&s.city===city&&s.province===province)+'">'+
        esc(city||province||'全国')+'<small>'+count+'</small></button>';
    }
    const parts=[...groups.entries()].map(([pr,g])=>'<div class="maProvince">'+item(pr,'',g.n)+
      '<div>'+[...g.cities.entries()].map(([ct,n])=>item(pr,ct,n)).join('')+'</div></div>');
    panel('dest','选择目的地','<label class="maSearch">'+ico('search')+'<input type="search" maxlength="40" placeholder="搜索省份或城市" aria-label="搜索省份或城市"></label>'+
      '<div class="maDest"><div class="maProvince">'+item('','',source.photos.length)+'</div>'+parts.join('')+'</div>'+
      '<p class="maNoResults" hidden>没有找到该地区的精选照片。</p>');
  }
  function writeNote(){
    panel('write','旅行随笔','<p>'+esc(state.story?title():scopeName(state))+'　·　'+esc(state.year||'全部年份')+'</p>'+
      '<textarea maxlength="500" placeholder="写下这段旅途中想留住的事…" aria-label="旅行随笔">'+esc(state.prefs.note)+'</textarea>'+
      '<div class="maUnsaved" hidden>随笔尚未保存。<button data-m="discard">放弃修改</button></div>'+
      '<div class="maSaveRow"><span>'+state.prefs.note.length+' / 500</span>'+btn('saveNote','check','保存随笔','保存随笔')+'</div>');
  }
  async function savePrefs(delta){
    const s=state,params=activeScope();
    if(s.story){await storyAction(s.story.id,delta);return;}
    await call('albumSave',{...params,...delta});
    const a=settings(params)||{...params,cover:null,note:''};
    Object.assign(a,delta);
    if(!settings(params))(source.albumSettings??=[]).push(a);
    if(s===state)s.prefs=a;
    if('cover' in delta){map.pack=null;map.mark(true);renderSide();}
  }
  async function edit(id,patch){
    const p=source.byId.get(id);
    if(!p)throw Error('照片已变动，请刷新地图。');
    if(held.has(id))throw Error('正在保存这张照片，请稍候。');
    held.add(id);
    try{
      await call('albumEdit',{id,...patch});
      Object.assign(p,patch);
      if('favorite' in patch||'rating' in patch){map.pack=null;map.mark(true);}
    }finally{held.delete(id);}
  }
  function returnToMap(rows,point=false){
    const targetYear=state.year||(year&&rows.every(inYear)?year:'');
    leave();
    if(confirmed||planning||visitPreview)mode('all');
    if(targetYear!==year)setYear(targetYear);
    if(point)locate(rows[0]);else showGroup(rows);
  }
  function view(id,base=false){
    const s=state;
    const list=base?s.base:s.shown;
    if(!list.length)return;
    let changed=false,coverEdit=false,classified=false;
    const active=document.activeElement;
    M4Viewer.open({
      photos:list,id,title:title(),
      cover:s.prefs.cover,canCover:!!s.story||!!s.annual||!s.rows||!!s.pinRegion,
      coverName:s.pinRegion?(map.isProvince(s.pinRegion)?'省级封面':'城市封面'):'',
      preview:(pid,hd)=>call('preview',{id:pid,full:hd}),
      save:async(pid,patch)=>{await edit(pid,patch);changed=true;},
      setCover:async pid=>{await savePrefs({cover:pid});coverEdit=true;},
      pinSelected:p=>source.covers[p.key]===p.id,
      pinCover:async p=>{
        const result=await call('cover',{key:p.key,id:source.covers[p.key]===p.id?null:p.id});
        if(Number.isInteger(result.revision))source.revision=result.revision;
        source.covers=result.covers;map.mark(true);renderSide();
      },
      canLocate:p=>!!p.xy,locate:p=>returnToMap([p],true),full:toggleFullscreen,
      remove:p=>photoChange('photoReject',{id:p.id}),
      editor:(p,field)=>call('photoEditor',{id:p.id,revision:source.revision,field}),
      classify:async(p,theme,detail,edit)=>{
        const updated=edit?await photoChange('photoSave',{id:p.id,revision:source.revision,...edit}):
          await photoChange('themeSet',detail?{id:p.id,theme,detail}:{id:p.id,theme});
        classified=true;
        return updated;
      },
      onClose:result=>{
        if(s!==state)return;
        if(result?.removed||classified){
          photoChanged(result?.removed?'':'照片信息已更新');
          if(result?.removed)showPhotoUndo();
          if(state===s)(q('[data-shot="'+id+'"]')||q('[data-m=back]'))?.focus({preventScroll:true});
          return;
        }
        if(coverEdit){s.covers=pinCovers(s);s.slide=0;drawHeading();drawCover();}
        if(changed)reloadGrid(true);
        const next=active?.isConnected?active:q('[data-shot="'+id+'"]')||q('[data-m=back]');
        next.focus({preventScroll:true});
      }
    });
  }
  function visible(active){
    $('workspace').inert=active;
    document.body.classList.toggle('albumsOpen',active);
    activateAtlasTab(active?'navAlbums':'navMap');
    // Albums share the map header. Only individual photos open in a modal.
    if(active)root.show();else root.close();
  }
  function leave(restore=true){
    ++generation;wall?.dispose();wall=null;root.classList.remove('maSplitting');
    observer?.disconnect();observer=null;
    const focus=state.returnFocus;
    visible(false);root.replaceChildren();state=null;placeUndoPhoto();
    if(!restore)return;
    if(focus?.isConnected&&focus!==document.body)focus.focus({preventScroll:true});
    else $('navAlbums').focus({preventScroll:true});
  }
  function choose(place,rows=null,groupTitle='',period='',pinRegion=null){
    Object.assign(state,place,{rows,rowIds:rows?.map(p=>p.id),groupTitle,year:period,kind:kinds[0],layout:'waterfall',pinRegion});
    updateScope();
  }
  function detail(rows,label,story=null,options={}){
    const point=options.scope?scope(options.scope):subset(rows);
    state={asc:false,returnFocus:state.returnFocus,detail:true,story,theme:options.theme,
      section:options.section||0,annual:!!options.period};
    mountFrame();
    choose(point,rows,label,options.period||'');
    q('[data-m=back]').focus({preventScroll:true});
    if(options.id)view(options.id);
  }
  function home(){
    if(!wall){leave();return;}
    generation++;
    state={returnFocus:state.returnFocus,wall:true};
    root.classList.remove('maSplitting');wall.render();
    queueMicrotask(()=>sync());
  }
  function writing(){
    return state.saving||photoWriting||held.size;
  }
  function back(){
    if(writing())return;
    if(state.panel){dismiss();return;}
    if(state.wall){wall.cancel();return;}
    if(state.split){stopSplit();return;}
    if(state.parent){const old=state.parent;detail(old.rows,old.label,old.story,old.options);return;}
    home();
  }
  function rename(){
    const book=state.story;
    const automatic=book.autoName||(!book.name&&title())||M4Books.name({...book,name:'',displayName:''},state.rows);
    panel('rename','相册名称','<label for="storyName">留空可恢复自动命名</label>'+
      '<input id="storyName" maxlength="80" value="'+esc(book.name||'')+'" placeholder="'+esc(automatic)+'" autocomplete="off">'+
      '<div class="maUnsaved" hidden>名称尚未保存。<button data-m="discard">放弃修改</button></div>'+
      '<div class="maSaveRow"><span></span>'+btn('saveName','check','保存名称','保存名称')+'</div>');
    q('#storyName').select();
  }
  function compose(){
    const s=state,p=s.covers[s.slide],img=q('.maBack img:last-child');
    if(!p||!img)return;
    panel('compose','封面构图',
      '<p>在左图点选或拖动焦点，预览横幅和封面卡片。保存后将固定这张封面，原片不变。</p>'+
      '<div class="maCompose"><button class="maAim" aria-label="调整焦点，方向键微调"><img alt="" draggable="false"><i></i></button>'+
      '<div><img class="maBannerPreview" alt="横幅预览"><img class="maCardPreview" alt="封面卡片预览"></div></div>'+
      '<div class="maSaveRow">'+btn('centerFocus','fit','焦点居中','居中')+btn('saveFocus','check','保存封面','保存封面')+'</div>');
    const aim=q('.maAim'),box=q('.maCompose'),hero=q('.maHero');
    q('.maBannerPreview').style.aspectRatio=hero.clientWidth+'/'+hero.clientHeight;
    for(const item of box.querySelectorAll('img'))item.src=img.src;
    let [x,y]=M4Books.focus(s.story,p);
    function point(u,v){
      const clamp=n=>Math.round(Math.min(100,Math.max(0,n)));
      x=clamp(u);y=clamp(v);
      box.style.setProperty('--cx',x+'%');box.style.setProperty('--cy',y+'%');
      s.focusDraft={cover:p.id,coverFocus:[x,y]};
    }
    function pick(e){
      const rect=aim.getBoundingClientRect();
      point((e.clientX-rect.left)*100/rect.width,(e.clientY-rect.top)*100/rect.height);
    }
    aim.onpointerdown=e=>{if(e.button===0){aim.setPointerCapture(e.pointerId);pick(e);}};
    aim.onpointermove=e=>{if(aim.hasPointerCapture(e.pointerId))pick(e);};
    aim.onkeydown=e=>{
      if(!e.key.startsWith('Arrow'))return;
      e.preventDefault();
      point(x+(e.key==='ArrowRight'?2:e.key==='ArrowLeft'?-2:0),y+(e.key==='ArrowDown'?2:e.key==='ArrowUp'?-2:0));
    };
    q('[data-m=centerFocus]').onclick=()=>point(50,50);
    point(x,y);aim.focus();
  }
  function members(){
    const s=state;
    if(!s.story||!s.city&&!direct.includes(s.province))return [];
    return M4Books.stories().filter(b=>b.id!==s.story.id&&b.ids.some(id=>{
      const p=source.byId.get(id);return p&&p.province===s.province&&p.city===s.city;
    }));
  }
  function related(){
    const list=members();
    panel('related','同地重游','<div class="maRelated">'+list.map(b=>{
      const rows=M4Books.storyPhotos(b);
      return '<button data-related="'+esc(b.id)+'">'+picture(M4Books.storyCover(rows,b))+'<span><strong>'+
        esc(M4Books.name(b,rows))+'</strong><small>'+esc(M4Books.dates(rows))+'　·　'+rows.length+' 张</small></span>'+ico('right')+'</button>';
    }).join('')+'</div>');
    watchImages();
  }
  function selection(){
    const s=state,n=s.split.size;
    q('#splitCount').textContent='已选 '+n+' / '+s.base.length+' 张';
    q('[data-m=doSplit]').disabled=n===0||n===s.base.length;
    for(const el of root.querySelectorAll('[data-shot]'))el.setAttribute('aria-pressed',String(s.split.has(+el.dataset.shot)));
  }
  function stopSplit(){
    state.split=null;root.classList.remove('maSplitting');reloadGrid(true);
  }
  async function storyAction(id,patch){
    const s=state;
    const list=await M4Books.change('storySave',{id,...patch});
    const current=list.find(b=>b.id===id);
    if(!current)throw Error('相册已变化，请返回封面墙后重试。');
    if(s===state){
      s.story=s.prefs=current;s.groupTitle=M4Books.name(current,s.base);
    }
  }
  function report(msg){if(!msg)return;if(state)notify(msg);else toast(msg);}
  function photoChanged(message){
    const s=state;
    if(!s){report(message);return;}
    if(s.wall){wall.refresh();report(message);return;}
    const scroller=q('.maScroll'),top=scroller.scrollTop;
    if(s.story){
      const stories=M4Books.stories();
      const book=stories.find(b=>b.id===s.story.id)||stories.find(b=>b.ids.some(pid=>s.rowIds.includes(pid)));
      if(!book){home();report(message);return;}
      s.story=book;s.rows=M4Books.storyPhotos(book);
      s.rowIds=s.rows.map(p=>p.id);
      s.groupTitle=M4Books.name(book,s.rows);
    }else if(s.rows){
      s.rows=s.rowIds.map(id=>source.byId.get(id)).filter(p=>p&&(!s.theme||M4Books.member(p,s.theme)));
      if(!s.rows.length){home();report(message);return;}
    }
    if(s.parent){
      const t=s.parent;
      t.rows=t.rows.map(p=>source.byId.get(p.id)).filter(p=>p&&(!t.options.theme||M4Books.member(p,t.options.theme)));
      if(t.story){
        const stories=M4Books.stories();
        const book=stories.find(b=>b.id===t.story.id)||stories.find(b=>b.ids.some(pid=>t.rows.some(p=>p.id===pid)));
        t.story=book;
        t.rows=book?M4Books.storyPhotos(book):[];
        if(book)t.label=M4Books.name(book,t.rows);
      }
      if(!t.rows.length)s.parent=null;
    }
    updateScope();scroller.scrollTop=top;report(message);
  }
  function refresh(){if(state?.wall)wall.refresh();}
  function canSync(){return !!(state?.wall&&wall?.canSync());}
  function open({region=null,year:period='',rows=null,wall:asWall=false}={}){
    if(state)return;
    const picked=rows?.filter(p=>!p.locationOnly&&source.byId.has(p.id));
    if(picked&&!picked.length){toast('当前范围暂无精选照片');return;}
    closePop();map.hideHover();closeModal();
    state={asc:false,returnFocus:document.activeElement};
    visible(true);
    if(asWall&&Array.isArray(source.stories)){
      state.wall=true;
      wall=M4Books.create({root,q,ico,autoCovers,picture,watchImages,notify,leave,detail,region,period});
      wall.render();return;
    }
    mountFrame();
    // Save province pin preferences at province level even if only one city appears that year.  省级图钉即使当年只有一座城市，也按省份保存偏好，避免误设为该市封面。
    const pinRegion=picked&&region?region:null;
    choose(picked&&!pinRegion?subset(picked):scope(region),picked,pinRegion?.name||'',period,pinRegion);
    q('[data-m=back]').focus({preventScroll:true});
  }
  async function handle(b){
    const d=b.dataset,s=state;
    if(!s||s.saving||b.disabled)return;
    if(s.wall)return wall.handle(b);
    if(d.related){
      const story=M4Books.stories().find(t=>t.id===d.related);
      if(story)detail(M4Books.storyPhotos(story),M4Books.name(story),story);
      return;
    }
    if(d.shot&&s.split){
      const id=+d.shot;
      if(!s.split.delete(id))s.split.add(id);
      selection();return;
    }
    if(s.split&&!['back','doSplit','cancelSplit'].includes(d.m))return;
    if(d.m==='split'&&s.story){
      s.split=new Set();s.layout='waterfall';s.kind=kinds[0];root.classList.add('maSplitting');
      reloadGrid();selection();return;
    }
    if(d.m==='doSplit'&&s.story&&s.split?.size){
      s.saving=true;
      try{await M4Books.change('storySplit',{id:s.story.id,ids:[...s.split]});}
      finally{s.saving=false;}
      home();notify('已拆成两本相册，可在工具栏撤销');return;
    }
    if(d.section!==undefined&&s.sectionLabels){
      s.section=Number(d.section);
      updateScope();
      q('[data-section="'+s.section+'"]').focus({preventScroll:true});return;
    }
    if(d.kind){
      s.kind=d.kind;reloadGrid();
      q('[data-kind="'+s.kind+'"]').focus({preventScroll:true});return;
    }
    if(d.place!==undefined){
      const dest=s.dest[+d.place];dismiss();choose(dest);return;
    }
    if(d.cluster!==undefined){
      const group=s.groups[+d.cluster];
      if(wall){
        const parent={rows:s.theme?s.rows:s.base,label:title(),story:s.story,options:s.annual?
          {period:s.year,scope:map.regions.find(r=>r.name===s.city||!s.city&&r.name===s.province)}:
          {theme:s.theme,section:s.section}};
        detail(group,display(group[0]));state.parent=parent;return;
      }
      choose(subset(group),group,display(group[0]),s.year);return;
    }
    if(d.shot)return view(+d.shot);
    if(d.heart){
      const id=+d.heart,p=source.byId.get(id);
      b.disabled=true;
      try{
        await edit(id,{favorite:!p.favorite});
        if(s!==state)return;
        if(s.kind===kinds[3])reloadGrid(true);
        else{
          const now=q('[data-heart="'+id+'"]');
          if(now)now.outerHTML=heart(p);
          if(q('[data-kind="我的收藏"] small'))q('[data-kind="我的收藏"] small').textContent=filterRows(s.base,kinds[3]).length.toLocaleString('zh-CN');
        }
        notify(p.favorite?'已加入相册收藏':'已取消相册收藏');
      }finally{b.disabled=false;}
      return;
    }
    switch(d.m){
      case 'back':back();break;
      case 'related':related();break;
      case 'cancelSplit':stopSplit();break;
      case 'rename':rename();break;
      case 'compose':compose();break;
      case 'saveFocus':{
        s.saving=true;
        try{await savePrefs(s.focusDraft);}
        finally{s.saving=false;}
        dismiss(true);s.covers=pinCovers(s);s.slide=0;drawHeading();drawCover();notify('已固定故事封面和构图');break;
      }
      case 'saveName':{
        const input=q('#storyName');s.saving=true;input.readOnly=true;
        try{await savePrefs({name:input.value.trim()});}
        finally{s.saving=false;input.readOnly=false;}
        dismiss(true);drawHeading();notify('相册名称已更新');break;
      }
      case 'likeBook':
        s.saving=true;
        try{await savePrefs({favorite:!s.story.favorite});drawHeading();notify(s.story.favorite?'已收藏整本相册':'已取消收藏相册');}
        finally{s.saving=false;}
        break;
      case 'destinations':destinations();break;
      case 'expand':choose(subset(s.rows),null,'',s.year);break;
      case 'closePanel':dismiss();break;
      case 'discard':dismiss(true);break;
      case 'write':writeNote();break;
      case 'saveNote':{
        const note=q('textarea').value.trim();
        s.saving=true;b.disabled=true;q('textarea').readOnly=true;
        try{await savePrefs({note});}
        finally{s.saving=false;b.disabled=false;q('textarea').readOnly=false;}
        dismiss(true);drawHeading();notify(note?'旅行随笔已保存':'已清空随笔');break;
      }
      case 'locate':returnToMap(s.shown);break;
      case 'heroShot':view(s.covers[s.slide].id,true);break;
      case 'prevCover':case 'nextCover':{
        const n=s.covers.length;
        s.slide=(s.slide+(d.m==='prevCover'?-1:1)+n)%n;
        drawCover();q('[data-m="'+d.m+'"]').focus({preventScroll:true});break;
      }
      case 'time':case 'places':case 'waterfall':
        s.layout=d.m;reloadGrid();q('[data-m="'+d.m+'"]').focus({preventScroll:true});break;
      case 'sort':s.asc=!s.asc;reloadGrid();q('[data-m=sort]').focus({preventScroll:true});break;
    }
  }
  root.onclick=e=>{
    if(e.target===q('.maShade')){dismiss();return;}
    const b=e.target.closest('button');
    if(b)handle(b).catch(err=>{
      if(!state)return;
      notify(err.message||'请刷新后重试');
    });
  };
  root.oninput=e=>{
    if(e.target.matches('textarea'))q('.maSaveRow span').textContent=e.target.value.length+' / 500';
    if(e.target.matches('.maSearch input')){
      const phrase=e.target.value.trim().toLowerCase();
      for(const group of root.querySelectorAll('.maProvince')){
        const list=[...group.querySelectorAll('[data-place]')];
        const match=b=>b.firstChild.textContent.toLowerCase().includes(phrase);
        for(const city of list.slice(1))city.hidden=!match(list[0])&&!match(city);
        group.hidden=!list.some(match);
      }
      q('.maNoResults').hidden=!!q('.maProvince:not([hidden])');
    }
  };
  root.onchange=e=>{
    if(e.target.id==='bookYear'){wall.year(e.target.value);return;}
    if(e.target.id==='m4Year'){state.year=e.target.value;updateScope();}
  };
  document.querySelector('header').addEventListener('click',e=>{
    const target=e.target.closest('#navMap,#brand,#navAlbums,#navLibrary,#navMedals');
    if(!state||!target)return;
    const block=()=>{e.preventDefault();e.stopImmediatePropagation();};
    if(writing()){block();notify('正在保存，请稍候');return;}
    if(state.panel){
      dismiss();
      if(state.panel){block();return;} // Keep the unsaved title or notes.
    }
    if(state.split?.size||state.wall&&!wall.canLeave()){
      block();notify('请先完成或取消相册整理');return;
    }
    if(target.id==='navAlbums'&&wall){
      block();
      if(!state.wall)home();
      return;
    }
    // Return to the previous map position, year and zoom. Select the brand to return to the national view.
    leave(false);
    target.focus({preventScroll:true});
    if(target.id==='navMap')block();
  },true);
  document.addEventListener('keydown',e=>{
    if(!state||$('m4Viewer')?.open||e.isComposing||!['Escape','F11'].includes(e.key))return;
    e.preventDefault();e.stopImmediatePropagation();
    if(e.repeat)return;
    if(e.key==='Escape')back();
    else toggleFullscreen().catch(err=>notify(err.message));
  },true);
  root.oncancel=e=>{e.preventDefault();back();};
  root.onkeydown=e=>{
    e.stopPropagation();
    if(e.isComposing)return;
    if(state.wall){wall.key(e);return;}
    if(state.panel){
      if(e.key==='Enter'&&state.panel==='rename'){e.preventDefault();q('[data-m=saveName]').click();}
      if(e.key==='Enter'&&e.ctrlKey&&state.panel==='write'){e.preventDefault();q('[data-m=saveNote]').click();}
      return;
    }
    if(e.target.matches('select'))return;
    if(['ArrowLeft','ArrowRight'].includes(e.key)&&q('.maScroll').scrollTop<30){
      e.preventDefault();q('[data-m="'+(e.key==='ArrowLeft'?'prevCover':'nextCover')+'"]')?.click();
    }
    if(e.key==='Home')q('.maScroll').scrollTop=0;
  };
  window.addEventListener('resize',()=>{if(state)scheduleLayout();});
  return {open,canSync,refresh,refreshPinCover,photoChanged,report};
})();
````

</details>

<details>
<summary><code>m3/ui/books.css</code></summary>

````css
/* Travel stories · Cover gallery */
.bkShell{height:100%;display:flex;flex-direction:column;background:linear-gradient(135deg,#101f25,#0a141a 65%);--bk-pad:clamp(38px,4.7vw,124px)}
.bkTop,.bkMenu,.bkTopEnd,.bkTopEnd label,.bkSlides,.bkEyebrow,.bkCommands,.bkCommands label,.bkYearHeading,.bkPanelTitle,.bkIntro p,.bkCount,.bkTheme small{display:flex;align-items:center}
.bkTop{height:clamp(56px,7vh,72px);flex:none;justify-content:space-between;padding:0 var(--bk-pad);position:relative;border-bottom:1px solid #ffffff0d;background:#0c181ef5}
.bkMenu{height:100%;gap:clamp(24px,3.2vw,74px)}
.bkMenu button{height:100%;padding:0 3px;position:relative;color:#b0bec2;font-size:15px;letter-spacing:1px}
.bkMenu button:hover{background:none;color:white}
.bkMenu button[aria-pressed=true]{color:var(--honey);font-weight:600}
.bkMenu button[aria-pressed=true]:after{position:absolute;bottom:0;left:8%;right:8%;height:2px;background:var(--honey);content:"";box-shadow:0 -2px 15px #ebc89033}
.bkTopEnd{color:#c4ccce}
.bkTopEnd label{padding:0 12px;border:1px solid #ffffff19;border-radius:22px;height:36px;gap:8px;color:var(--dim);background:#ffffff06}
.bkTopEnd input{width:clamp(156px,12vw,240px);font-size:13px;color:white;user-select:text}
.bkTopEnd input::placeholder{color:#a0afb1}
.bkTopEnd label:focus-within{border-color:#ead0a288}
#m4Album .bkTopEnd input:focus-visible{outline:0}
.bkScroll{flex:1;min-height:0;overflow:auto;overscroll-behavior:contain;scrollbar-width:thin;scrollbar-color:#45575b transparent;padding:0 var(--bk-pad) 64px}
.bkFeature{isolation:isolate;overflow:hidden;position:relative;height:clamp(270px,38vh,570px);border-radius:16px;margin-top:26px;background:radial-gradient(ellipse at 77% 63%,#5b7779,#30464d 60%,#1e363c);box-shadow:0 8px 34px #02080d35}
.bkVisual,.bkVisual img,.bkOverlay,.bkArt,.bkArt:after{position:absolute;inset:0;width:100%;height:100%;display:block;pointer-events:none}
.bkVisual img{object-fit:cover;object-position:var(--story-position,50% 45%);animation:maLand .5s ease-out}
.bkVisual.bkTall img:first-child{filter:blur(36px);transform:scale(1.2)}
.bkVisual.bkTall img:last-child{object-fit:contain;object-position:73% 50%}
.bkOverlay{background:linear-gradient(90deg,#05141be6 0%,#06151c99 26%,#07141a16 67%),linear-gradient(to top,#06131a99,transparent 48%);border-radius:inherit;box-shadow:inset 0 0 0 1px #ffffff14}
.bkIntro{position:absolute;left:clamp(36px,4vw,115px);bottom:clamp(30px,4.5vh,90px);max-width:74%}
.bkEyebrow{color:#f0d7a7;font-size:13px;letter-spacing:.21em;gap:13px;margin:0 0 14px}
.bkEyebrow i{width:30px;height:1px;background:currentColor}
#m4Album .bkIntro h1{font:600 clamp(40px,3.6vw,80px)/1.3 var(--serif);letter-spacing:.08em;color:#fffbf2;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;text-shadow:0 3px 13px #06161c4d}
#m4Album .bkIntro .bkLong{font-size:clamp(32px,2.7vw,65px)}
.bkIntro p{margin:11px 0 28px;gap:15px;letter-spacing:.09em;color:#faf7f1;font-size:14px;font-variant-numeric:tabular-nums}
.bkIntro p span{height:12px;width:1px;background:#ffffff64}
.bkIntro button{background:linear-gradient(115deg,#f1d8ad,#e3c495);font-weight:600;border-radius:7px;color:#202622;letter-spacing:.08em;padding:0 21px;height:41px;gap:16px}
.bkIntro button:hover{background:#fae1b7;color:#152527}
.bkIntro button svg{transition:transform .2s}
.bkIntro button:hover svg{transform:translateX(4px)}
.bkSlides{position:absolute;bottom:clamp(30px,4.5vh,90px);right:3.4%;gap:13px;font:14px 'Segoe UI',sans-serif;font-variant-numeric:tabular-nums;color:#fff8eedd}
.bkSlides strong{color:white;font-size:18px}
.bkSlides i{position:relative;width:73px;height:2px;background:#fff4}
.bkSlides i u{position:absolute;height:100%;background:var(--honey)}
.bkSlides button{width:39px;height:39px;border-radius:50%;padding:0;color:white;background:#14212b40;border:1px solid #ffffff70;backdrop-filter:blur(9px)}
.bkSlides button:first-of-type{margin-left:10px}
.bkSlides button:hover{background:#ffffff36}
.bkYearHeading{height:91px;gap:18px;position:relative}
.bkYearHeading>i{height:1px;background:#ffffff15;flex:1;order:2}
.bkYearHeading>h2{font:normal 36px Georgia,'Times New Roman',var(--serif);letter-spacing:.035em}
.bkYearHeading>h2 small{margin-left:8px;font:16px var(--serif);color:#c9ceca}
.bkYearHeading>button{letter-spacing:.045em;color:var(--honey);font-size:13px;padding:7px 6px}
.bkYearHeading>button svg{width:15px}
.bkCommandSlot{order:3;display:flex;justify-content:flex-end;flex:none}
.bkCommands{gap:9px;color:#c7d0cf}
.bkCommands label{position:relative}
.bkCommands label svg{position:absolute;left:11px;pointer-events:none;width:16px}
.bkCommands label svg:last-child{width:13px;right:10px;left:auto}
.bkCommands select,.bkCommands button{background:#122027;border:1px solid #ffffff1c;border-radius:7px;cursor:pointer;height:35px;letter-spacing:.04em;font:13px 'Microsoft YaHei UI',sans-serif;color:inherit;white-space:nowrap}
.bkCommands button:hover,.bkCommands select:hover{background:#203339;color:white}
.bkCommands select{appearance:none;padding:0 31px 0 35px}
.bkCommands button svg{width:16px}
.bkCommands [data-b="pure"][aria-pressed=true],.bkCommands [data-b="merge"],.bkCommands [data-b="clearRegion"]{color:var(--honey);background:#f4d69e12;border-color:#dabf8d45}
.bkPicked{font-size:13px;color:var(--honey);margin-right:6px}
.bkGrid,.bkSaved{display:grid;gap:clamp(14px,1.45vw,40px);grid-template-columns:repeat(4,minmax(0,1fr))}
.bkCard,.bkTheme,.bkSaved button{position:relative;isolation:isolate;overflow:hidden;background:#193039;border-radius:11px;aspect-ratio:1.43}
.bkOpen,.bkTheme,.bkSaved button{width:100%;height:100%;color:white;text-align:left;padding:0}
.bkCard .bkArt img,.bkTheme .bkArt img,.bkSaved .bkArt img{object-fit:cover;transition:transform .55s,opacity .24s}
.bkCard .bkArt:not(.bkPortrait) img{object-position:var(--story-position,center)}
.bkArt.bkPortrait{background:radial-gradient(ellipse at 60% 10%,#395158,#182831)}
.bkArt.bkPortrait .maPaper img{object-fit:contain}
.bkArt:after{content:"";background:linear-gradient(0deg,#051119e6,#0415226d 32%,transparent 65%);border-radius:inherit;box-shadow:inset 0 0 0 1px #fff2}
.bkOpen:hover .bkArt:not(.bkPortrait) img,.bkTheme:hover .bkArt:not(.bkPortrait) img,.bkSaved button:hover img{transform:scale(1.045)}
.bkCard .bkCount{position:absolute;top:14px;left:15px;gap:6px;padding:4px 9px;border-radius:14px;background:#06121b72;backdrop-filter:blur(12px);font-size:12px;color:white;line-height:1.25}
.bkCount svg{width:14px;height:14px}
.bkText{display:flex;flex-direction:column;gap:7px;position:absolute;bottom:20px;left:20px;right:15px;text-shadow:0 1px 6px #07121a50}
.bkText b{white-space:nowrap;color:#fff9f1;overflow:hidden;text-overflow:ellipsis;line-height:1.4;font:600 clamp(18px,1.35vw,40px) var(--serif);letter-spacing:.055em;padding-bottom:2px}
.bkText small{color:#f7f7f0dc;letter-spacing:.06em;font-size:12px}
.bkHeart,.bkCheck{position:absolute;right:13px;top:12px;border-radius:50%;background:#08151d5c;width:32px;height:32px;padding:0;backdrop-filter:blur(8px);color:white}
.bkHeart:hover{background:#192529bd}
.bkHeart[aria-pressed=true],.maActs [aria-pressed=true]{color:#ffcfa1}
.bkHeart[aria-pressed=true] svg,.maActs [aria-pressed=true] svg{fill:currentColor}
.bkCheck{display:grid;place-items:center;pointer-events:none;border:1px solid #fff8}
.bkSelected .bkCheck{background:var(--honey);color:#011d22}
.bkSelected{outline:2px solid var(--honey);outline-offset:3px}
.bkEmpty{display:grid;place-items:center;padding:11vh 0;color:#bdc8c7;gap:16px}
.bkEmpty>svg{width:55px;height:55px;color:#839fa5}
.bkEmpty button{color:var(--honey)}
.bkLibrary>.bkCommandSlot{padding-top:30px}
.bkPanelTitle{justify-content:space-between;margin:34px 0 28px}
.bkPanelTitle h1,.bkGroupTitle{font:600 30px var(--serif);letter-spacing:.12em}
.bkPanelTitle p{margin-top:9px;color:#a5b7bb;letter-spacing:.04em;font-size:13px}
.bkPanelTitle .bkAtlasAll{display:inline-flex;align-items:center;vertical-align:middle;gap:3px;padding:4px 7px;border-radius:6px;border:1px solid #e3be7838;background:#e3be7812;color:var(--honey);font-size:13px;white-space:nowrap}
.bkPanelTitle .bkAtlasAll:hover,.bkPanelTitle .bkAtlasAll:focus-visible{background:#e3be7826;border-color:#e3be7880}
.bkPanelTitle .bkAtlasAll svg{width:14px;height:14px}
.bkGroupTitle{font-size:20px;margin:30px 0 16px;letter-spacing:.05em;color:#e5dbc9}
.bkGrid.bkThemes{grid-template-columns:repeat(4,minmax(0,1fr));gap:clamp(14px,1.35vw,32px)}
.bkScroll:has(.bkThemes){padding-bottom:28px}
.bkTheme{aspect-ratio:1.18;box-shadow:0 8px 24px #0002}
.bkTheme .bkText{inset:auto 0 0;padding:clamp(15px,1.55vw,32px)}
.bkThemes .bkTheme .bkText b{font-size:clamp(21px,1.9vw,38px);letter-spacing:.12em}
.bkThemes .bkTheme:hover{box-shadow:0 9px 30px #0004}
@media (max-height:740px){
  .bkPanelTitle{margin:21px 0}
  .bkPanelTitle h1{font-size:26px}
  .bkTheme{aspect-ratio:1.32}
}
@media (max-width:900px){
  .bkGrid.bkThemes{grid-template-columns:repeat(2,minmax(0,1fr))}
  .bkTheme{aspect-ratio:1.55}
  .bkPanelTitle{flex-wrap:wrap;gap:15px}
}
@media (max-width:660px){
  .bkGrid.bkThemes{gap:10px}
  .bkTheme{aspect-ratio:1.1}
  .bkTheme .bkText{padding:12px}
  .bkTheme .bkText small{font-size:11px;letter-spacing:0}
}
#undoPhoto{position:fixed;bottom:24px;left:28px;z-index:24;display:flex;align-items:center;gap:8px;color:#ffe3b3;background:#142831f5;border:1px solid #f6d59955;padding:10px 16px;border-radius:22px;box-shadow:0 3px 20px #0004;font-size:14px}
#undoPhoto svg{width:18px;height:18px}
#undoPhoto:hover{border-color:#f6d599}
#undoPhoto{left:50%;transform:translateX(-50%);bottom:32px;max-width:95vw;white-space:nowrap}
#undoPhoto span{color:#f0f5f4;padding-right:12px;border-right:1px solid #ffe3b344}
#undoPhoto strong{font-weight:600}
#undoPhoto[hidden],#m4Album:has(.maShade:not([hidden]),.bkOrganizing) #undoPhoto,.maSplitting #undoPhoto{display:none}
.bkEdition{position:absolute;left:20px;top:15px;font:italic 22px Georgia;color:white;text-shadow:0 1px 8px #020b10}
.bkTheme small{justify-content:space-between}
.bkSaved{grid-template-columns:repeat(auto-fill,minmax(185px,1fr));gap:12px}
.bkSaved button{aspect-ratio:1.2}
.bkSaved .bkArt:after{background:none}
.maScope{color:var(--ink);padding-left:7px;text-shadow:0 1px 3px #04121969}
.maMini{padding:0;position:absolute;top:var(--bar);right:var(--space);width:clamp(168px,15vw,320px);border-radius:11px;overflow:hidden;background:#0c1f28da;border:1px solid #ffffff39;display:block;box-shadow:0 5px 22px #03122026}
.maMini canvas{display:block;width:100%;height:clamp(65px,10vh,156px)}
.maMini span{font-size:12px;display:flex;align-items:center;gap:6px;padding:6px 10px}
.maMini span svg{width:14px;height:14px;color:var(--honey)}
.maMini span svg:last-child{margin-left:auto}
.maMini:hover{background:#24363a;border-color:var(--honey)}

.maHero:has(.maMini) .maCredit{display:none}
.maHeading .maActs button{padding:0 13px}
.maHeading .maActs [data-m=write],.maFilters [data-m=doSplit]{color:#202a25;background:var(--honey);font-weight:600;border-color:transparent}
.maHeading .maActs [data-m=write]:hover{color:#0c171c;background:#fde7bc}
.maHeading .maActs [data-m=likeBook]{width:40px}
.maCategories{display:flex;align-items:center;gap:4px;background:#09191ed9;border-radius:11px;border:1px solid #fff3;padding:4px;backdrop-filter:blur(14px)}
.maHeading .maActs .maCategories button{height:34px;background:transparent;border:0;border-radius:7px;white-space:nowrap;letter-spacing:.04em;gap:7px;padding:0 clamp(8px,1vw,16px)}
.maCategories small{font-size:12px;font-variant-numeric:tabular-nums;opacity:.8}
.maHeading .maActs .maCategories button:hover:not(:disabled){background:#fff2}
.maHeading .maActs .maCategories button[aria-pressed=true]{background:var(--honey);color:#13282b;font-weight:600}
.maHeading .maActs .maCategories button[aria-pressed=true]:hover{background:#fde7bc}
.maCategories button:disabled{opacity:.45;cursor:default}
.maTile .maAlso{position:absolute;top:12px;left:12px;max-width:calc(100% - 70px);padding:5px 9px;border-radius:7px;font-size:12px;letter-spacing:.03em;color:#fff3dc;background:#0a1a20bf;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;opacity:0;transition:opacity .18s;backdrop-filter:blur(8px)}
.maTile:is(:hover,:focus-within) .maAlso{opacity:1}
@media(hover:none){.maTile .maAlso{opacity:1}}
@media (max-width:980px){.maCategories small{display:none}}
@media (max-width:740px){
  .maHeading .maActs .maCategories button{padding-inline:7px;font-size:12px}
  .maHero:has(.maCategories) .maSteps{gap:6px}
  .maHero:has(.maCategories) .maSteps i{display:none}
}
.maSplitting .maHeart{display:none}
.maSplitting .maTile:has([aria-pressed=true]){outline:2px solid var(--honey);outline-offset:2px}
.maSplitting .maTile [data-shot]:after{content:"";position:absolute;top:13px;right:13px;border-radius:50%;border:1px solid #fff9;background:#02161d88;width:27px;height:27px;display:grid;place-items:center}
.maSplitting .maTile [aria-pressed=true]:after{content:"✓";background:var(--honey);color:#092531;font-weight:600}
.maSplitting .maFilters button{width:auto;padding:0 15px}
.maSplitting .maActs,.maSplitting .maPager{visibility:hidden}
.maSheet #storyName{width:100%;color:white;font-size:17px;padding:12px 16px;border:1px solid #fff3;border-radius:9px;background:#08171d;margin:16px 0;user-select:text}
.maSheet [data-m=saveName]{color:var(--honey);border:1px solid #e7cc9270}
.maRelated button{width:100%;justify-content:flex-start;text-align:left;gap:16px}
.maRelated button .maPaper{position:relative;width:106px;height:68px;border-radius:6px;flex:none}
.maRelated button .maPaper img{object-fit:cover}
.maRelated button strong{display:block;margin-bottom:5px}
.maRelated button>svg{margin-left:auto}
@media(min-width:1850px){.bkGrid{grid-template-columns:repeat(5,minmax(0,1fr))}}
@media(max-width:1200px){
  .bkGrid{grid-template-columns:repeat(3,minmax(0,1fr))}
  .bkMenu{gap:28px}
  .bkFeature{min-height:260px}
  .bkSlides{gap:10px}
  .bkIntro{max-width:68%}
  .bkCommands{gap:6px}
  .bkYearHeading{gap:10px}
  .bkCommands button{padding:0 9px;gap:6px}
}
@media(max-width:1050px),(max-height:730px){
  .bkShell{--bk-pad:32px}
  .bkTop{height:52px}
  .bkMenu button{font-size:14px}
  .bkYearHeading{height:73px}
  .bkYearHeading h2{font-size:29px}
  .bkFeature{min-height:230px;margin-top:19px}
  .bkIntro,.bkSlides{bottom:28px}
  .bkEyebrow{margin-bottom:8px;font-size:12px}
  .bkIntro p{font-size:13px;margin:8px 0 18px}
  .bkIntro button{height:36px}
  .bkCard{aspect-ratio:1.53}
  .maHero:has(.maMini) .maPager{bottom:19px}
  .maHeading .maActs button{padding:0 10px;gap:4px}
}
@media(max-width:870px){
  .bkMenu{gap:12px}
  .bkYearHeading{flex-wrap:wrap;height:auto;padding:20px 0}
  .bkCommandSlot{width:100%;justify-content:flex-start}
  .bkPanelTitle .bkCommandSlot{width:auto}
  .bkCommands{flex-wrap:wrap}
  .bkSlides i,.bkSlides strong{display:none}
  .bkGrid{grid-template-columns:repeat(2,minmax(0,1fr))}
}
.bkArt .bkSoft{position:absolute;inset:0;width:100%;height:100%;object-fit:cover!important;filter:blur(14px) brightness(.64);transform:scale(1.15)}
.bkOrganizing>.bkCommandSlot{position:sticky;top:0;min-height:66px;z-index:3;align-items:center;justify-content:center;border-bottom:1px solid var(--line);background:#0e1d24f0;backdrop-filter:blur(16px)}
.bkCommandSlot:only-child{padding-top:0}
.bkCommands [data-b=clearRegion]{max-width:155px;overflow:hidden}
.maTabs button[aria-pressed=true]:after{box-shadow:0 -2px 12px #eedbaf1f}
.maHero:has(.maMini) .maSteps{margin-top:16px}
.maHero:has(.maMini) .maHeading h1{max-width:56vw}
.maScope{white-space:nowrap;max-width:42vw;overflow:hidden;text-overflow:ellipsis}
/* Cards and banners share an image and focal point. Wrap long titles. */
.bkFeature{height:clamp(300px,calc(100vh - var(--head) - 188px),760px)}
#m4Album .bkIntro h1,.bkCard .bkText b,#m4Album .maStory .maHeading h1{
  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;white-space:normal;
  text-wrap:balance;overflow-wrap:anywhere;line-height:1.28;letter-spacing:.045em
}
.bkCard .bkText b{font-size:clamp(17px,1.36vw,34px)}
.bkCard .bkArt:after{background:linear-gradient(0deg,#041018ef,#07162280 36%,transparent 74%)}
.bkIntro .bkEyebrow{font-size:13px;letter-spacing:.19em}
.bkIntro>p{letter-spacing:.075em}
.maStory{height:clamp(314px,50vh,656px)}
.maStory .maMini{opacity:.88}
.maStory .maMini:hover,.maStory .maMini:focus-visible{opacity:1}
.maStory .maSteps [data-m=compose]{width:auto;border-radius:20px;padding:0 13px;background:#071b244f}
.maStory .maSteps [data-m=compose]:hover{background:#071b24b0}
.maStory .maHeading{max-width:62%}
#m4Album .maStory.maLong .maHeading h1{font-size:clamp(29px,3.3vw,56px)}
.maCompose{display:grid;grid-template-columns:1.35fr 1fr;gap:18px;margin:18px 0 22px;align-items:center}
.maCompose>div{display:grid;gap:10px}
.maCompose>div img{width:100%;border-radius:7px;object-fit:cover;object-position:var(--cx) var(--cy)}
.maCompose .maCardPreview{aspect-ratio:1.43}
.maAim{position:relative;justify-self:center;background:#07151a;padding:0;cursor:crosshair;touch-action:none}
.maAim img{display:block;width:auto;height:auto;max-height:min(33vh,260px);max-width:100%;border-radius:7px;pointer-events:none;user-select:none}
.maAim i{position:absolute;left:var(--cx);top:var(--cy);transform:translate(-50%,-50%);width:24px;height:24px;
  border:2px solid #fff;border-radius:50%;box-shadow:0 1px 5px #000a,inset 0 1px 4px #0007;pointer-events:none}
.maAim i:after{content:"";position:absolute;inset:8px;background:#fff;border-radius:50%}
.maSheet [data-m=saveFocus]{background:var(--honey);color:#152123;padding:9px 20px;font-weight:600}
@media(max-width:1100px){
  .maStory .maSteps{gap:8px}
  .maStory .maSteps i{width:22px}
  .maStory .maSteps [data-m=compose]{padding:0 10px}
}
@media(max-width:850px){
  .maStory .maPager{bottom:80px!important}
  .maStory .maSteps i,.maStory .maSteps span{display:none}
  .maStory .maHeading{max-width:90%}
  .maStory .maSteps button{width:30px;height:30px}
}
@media(max-width:1150px){
  .bkYearHeading:has([data-b=clearRegion]){height:auto;min-height:85px;flex-wrap:wrap;padding:14px 0}
  .bkYearHeading:has([data-b=clearRegion])>.bkCommandSlot{width:100%;justify-content:flex-start}
  .bkCommands{flex-wrap:wrap}
}
@media(hover:hover){
  .bkOpen:hover .bkText b,.bkTheme:hover .bkText b{color:#fff}
  .bkOpen:focus-visible,.bkTheme:focus-visible{outline:2px solid var(--honey)!important}
}
````

</details>

<details>
<summary><code>m3/ui/books.js</code></summary>

````javascript
'use strict';
// Covers group photos. Album counts cannot measure trips. Read the latest snapshot on each visit.
window.M4Books=(()=>{
  const {topics,canonical,subjects,searchTerms}=window.M4Subjects;
  const themes=[...topics,'山河与我'];
  const titles=['山间行记','水岸漫步','旷野拾光','寻城记','人文印记','草木生灵','光影旅途','山河与我'];
  const member=(p,t)=>t==='山河与我'?p.kind==='单人照':subjects(p).includes(canonical(t));
  const compact=t=>t?.replace(/特别行政区$|市$|省$/,'')||'';
  const storyPhotos=b=>[...new Set(b.ids)].map(id=>source.byId.get(id)).filter(Boolean);
  // Favor covers whose existing theme matches the story title. Keep the original tags.
  const coverWords={
    峰峦奇境:/山色|雪山|雪峰|雪岭|雪线|雪色|山间|山川|群山|岩洞|峡谷/,
    江河湖海:/湖|水岸|临水|水色|海岸|海边|海洋|江畔|河畔/,
    旷野大地:/旷野|原野|公路|田野|草原|田园|荒漠/,
    城市万象:/建筑|轮廓|城中|城市|街景/,人文印记:/古迹|访古|人文|风物|馆藏|古镇|展柜/,
    草木生灵:/草木|生灵|动物|花草/,光影旅途:/霞光|晚照|晨昏|光影|星空|月色|彩虹/
  };
  const linked=new WeakMap();
  function storyCover(rows,book){
    const pinned=rows.find(p=>p.id===book.cover);
    if(pinned)return pinned;
    const themes=new Map(),label=book.displayName||book.name||book.autoName||'';
    for(const p of rows)if(p.theme)themes.set(p.theme,(themes.get(p.theme)||0)+1);
    const most=Math.max(1,...themes.values());
    const links=source.mapCovers;
    if(links&&!linked.has(links))linked.set(links,new Set(links.map(row=>row.cover)));
    const landmarks=linked.get(links);
    let best,high=-Infinity;
    for(const p of rows){
      const named=p.lightsPlace&&[p.spot,!p.cityCenter&&p.scenePlace].some(place=>place&&place.length>1&&label.includes(place));
      const detail=p.themeDetail||p.themeDetails?.[p.theme]||'';
      const match=themes.get(p.theme)===most;
      const fits=subjects(p).filter(t=>coverWords[t]?.test(label)).length;
      const score=(p.kind==='风景照'?1200:0)+(named?260:0)+(match?105:0)+fits*210+
        (landmarks?.has(p.id)?75:0)+(p.favorite?46:0)+(p.w>p.h?42:0)+
        (p.lightsPlace&&p.spot?20:0)+(Number(p.score)||0)-
        (detail==='文博展品'&&!label.match(/馆藏|文博|展柜|博物馆/)?110:0);
      if(score>high){best=p;high=score;}
    }
    return best;
  }
  function focus(book,p){
    if(book.cover===p.id&&book.coverFocus)return book.coverFocus;
    return [50,p.theme==='峰峦奇境'?10:42];
  }
  const position=(book,p)=>focus(book,p).map(n=>n+'%').join(' ');
  const cityOf=p=>p.city||p.province||'';
  const where=rows=>distinct(rows.map(cityOf)).map(compact);
  function ranked(items){
    const counts=new Map();
    for(const value of items)counts.set(value,(counts.get(value)||0)+1);
    return [...counts].sort((a,b)=>b[1]-a[1]);
  }
  function name(b,rows=storyPhotos(b)){
    // The backend already resolves duplicate titles across the gallery. Only user input belongs in name.
    if(b.displayName||b.name||b.autoName)return b.displayName||b.name||b.autoName;
    const cities=where(rows),first=rows[0];
    if(cities.length>1)return [cities[0],cities.at(-1)].join(' · ');
    const city=cities[0]||'旅途拾光';
    if(rows.length&&rows.every(p=>!photoPeriod(p)))return city+' · '+(first.timeStatus==='separate'?'单独保留':'时间待定');
    const places=ranked(rows.map(p=>p.spot||p.area).filter(t=>t&&t.length<12&&compact(t)!==city));
    const water=ranked(rows.map(p=>p.scenePlace).filter(Boolean))[0];
    if(!places.length&&water&&water[1]>rows.length/2)return city+' · '+water[0];
    const labels=ranked(rows.map(p=>canonical(p.theme,p)).filter(Boolean));
    const label=labels[0],i=label?themes.indexOf(label[0]):-1;
    const d=captureDay(first);
    const subtitle=places[0]?.[0]||(i>=0&&label[1]>=rows.length*.35?titles[i]:
      (d?Number(d.slice(5,7))+'月纪行':'光影片段'));
    return city+' · '+subtitle;
  }
  function dates(rows){
    const ds=distinct(rows.map(photoPeriod)).sort();
    if(!ds.length)return '时间未知';
    const start=ds[0],end=ds.at(-1);
    if(start===end)return fdate(start);
    if(start.length!==10||end.length!==10)return fdate(start)+' — '+fdate(end);
    return fdate(start)+' — '+fdate(start.slice(0,4)===end.slice(0,4)?end.slice(5):end);
  }
  const yearOf=rows=>rows.map(photoYear).filter(y=>y!==unknownTime).sort().at(-1)||unknownTime;
  function stories(){
    // Deduplicate by story ID, preserving same-name albums in the same city. Fill legacy titles before filtering.  只按故事编号去重。同城同名的不同相册仍要保留。旧快照统一在筛选前补全标题，
    // Favorites, revisits, search and the gallery then share titles without saving generated text as a manual name.
    const unique=new Map();
    for(const b of source.stories||[])if(!unique.has(b.id))unique.set(b.id,b);
    const list=[...unique.values()];
    if(list.every(b=>b.displayName))return list;
    const used=new Set(list.filter(b=>b.displayName||b.name).map(b=>yearOf(storyPhotos(b))+'|'+name(b)));
    return list.map(b=>{
      if(b.displayName||b.name)return b;
      const rows=storyPhotos(b),prefix=yearOf(rows)+'|';
      let label=name(b,rows);
      if(used.has(prefix+label)){
        const day=captureDay(rows.find(p=>captureDay(p))||{});
        const place=where(rows).join(' · ')||'旅途拾光';
        const tag=ranked(rows.map(p=>canonical(p.theme,p)).filter(Boolean)).map(([t])=>titles[themes.indexOf(t)]).find(t=>t&&!used.has(prefix+place+' · '+t));
        const base=place+' · '+(tag||(day?Number(day.slice(5,7))+'月'+Number(day.slice(8))+'日':'光影片段'));
        label=base;
        for(let n=2;used.has(prefix+label);n++)label=base+'（'+n+'）';
      }
      used.add(prefix+label);
      return {...b,displayName:label};
    });
  }
  function yearsAgo(items){
    const today=new Date(),md=[today.getMonth()+1,today.getDate()].map(v=>String(v).padStart(2,'0')).join('-');
    return items.filter(p=>captureDay(p).slice(5)===md&&Number(photoYear(p))<today.getFullYear());
  }
  async function change(action,payload){
    const r=await call(action,payload);
    source.stories=r.stories;source.canUndoStory=r.canUndoStory;
    return stories();
  }
  // Plot just this story's capture points using the map projection and validated city centers.
  function mini(canvas,rows){
    if(!canvas)return;
    const pts=rows.map(p=>p.xy).filter(Boolean);if(!pts.length)return;
    const w=canvas.width,h=canvas.height,c=canvas.getContext('2d');
    const xs=pts.map(p=>p[0]),ys=pts.map(p=>p[1]);
    let x=(Math.max(...xs)+Math.min(...xs))/2,y=(Math.max(...ys)+Math.min(...ys))/2;
    const extent=Math.max(.15,Math.max(...xs)-Math.min(...xs),1.9*(Math.max(...ys)-Math.min(...ys)));
    const cities=new Set(rows.map(p=>p.city));
    const regions=map.cities.filter(r=>cities.has(r.name)&&rows.some(p=>p.city===r.name&&inScope(p,r)));
    const box=regions.length===1?regions[0].bounds:null;
    const scale=w/Math.max(extent*1.42,box?Math.min(2.3,(box[2]-box[0])*.86):.55);
    c.fillStyle='#102632';c.fillRect(0,0,w,h);
    c.save();c.translate(w/2,h/2);c.scale(scale,scale);c.translate(-x,-y);
    for(const r of [...map.provinces,...map.cities]){
      const [a,b,d,e]=r.bounds;
      if(a>x+w/2/scale||b>y+h/2/scale||d<x-w/2/scale||e<y-h/2/scale)continue;
      c.fillStyle=regions.includes(r)?'#3d6867':'#234749';c.fill(r.path,'evenodd');
      c.strokeStyle='#8aaea8aa';c.lineWidth=1.5/scale;c.stroke(r.path);
    }
    c.restore();
    for(const [a,b] of pts){
      const u=(a-x)*scale+w/2,v=(b-y)*scale+h/2;
      c.fillStyle='#f2d29425';c.beginPath();c.arc(u,v,14,0,Math.PI*2);c.fill();
      c.fillStyle='#ffe1a9';c.strokeStyle='#623f21';c.lineWidth=1.5;c.beginPath();c.arc(u,v,6,0,Math.PI*2);c.fill();c.stroke();
    }
  }
  function create({root,q,ico,autoCovers,picture,watchImages,notify,leave,detail,region,period}){
    const icons={
      shuffle:'M3 6h3c5 0 7 12 12 12h3m-3-3 3 3-3 3M3 18h3q2 0 4-4m4-5q1-3 4-3h3m-3-3 3 3-3 3',
      album:'M4 6h16a1 1 0 0 1 1 1v13H3V7a1 1 0 0 1 1-1ZM7 3h10M4 17l5-5 4 4 2-2 5 5M16 10h.1',
      rewind:'M4 5v5h5M4 10a8 8 0 1 1 1 7M12 8v5l4 2',
      check:'m5 12 4 4L19 6',tiles:'M3 3h7v7H3zM14 3h7v7h-7zM3 14h7v7H3zM14 14h7v7h-7z',
      diagonal:'M6 18 18 6m-9 0h9v9'
    };
    const svg=k=>icons[k]?'<svg width="18" height="18" viewBox="0 0 24 24" stroke-width="1.7" fill="none" stroke="currentColor" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="'+icons[k]+'"/></svg>':ico(k);
    const button=(act,icon,text='',label=text,props='')=>'<button data-b="'+act+'" aria-label="'+esc(label)+'" title="'+esc(label)+'" '+props+'>'+svg(icon)+esc(text)+'</button>';
    let tab='stories',periodKey=period||'',phrase='',pure=false,organize=false,busy=false,coverMode=false;
    let offset=0,scroll=0,focusKey='',active=true,yearList=[],books=[],all=[],anniversary=[],featured=[],heroToken=0;
    const selected=new Set();
    const find=id=>books.find(t=>t.story.id===id);
    const match=p=>!region||inScope(p,region);
    const filter=p=>!periodKey||photoYear(p)===periodKey;
    const includes=(row)=>row.toLowerCase().includes(phrase.trim().toLowerCase());
    function terms(p){
      const ts=subjects(p);
      return [p.city,p.province,p.spot,p.area,p.scenePlace,p.note,...searchTerms(p,ts),...p.tags||[]].join(' ');
    }
    function collect(){
      all=source.photos.filter(match);
      yearList=distinct(all.map(photoYear)).sort((a,b)=>a===unknownTime?1:b===unknownTime?-1:b.localeCompare(a));
      if(!yearList.includes(periodKey))periodKey='';
      anniversary=yearsAgo(all);
      books=[];
      if(tab==='atlas')return;
      for(const story of stories()){
        const rows=storyPhotos(story);
        if(!rows.length||!rows.some(match))continue;
        const cover=storyCover(rows,story);
        const label=name(story,rows);
        books.push({story,rows,cover,label,year:yearOf(rows),dates:dates(rows)});
      }
    }
    function card(b){
      const id=esc(b.story.id),on=selected.has(b.story.id),heart=!!b.story.favorite;
      return '<article class="bkCard'+(on?' bkSelected':'')+'">'+
        '<button class="bkOpen" data-book="'+id+'" '+(organize?'aria-pressed="'+on+'"':'')+' title="'+esc(b.label)+'">'+
        photoArt(b.cover,b.story)+'<span class="bkCount">'+svg('album')+b.rows.length+'</span>'+
        '<span class="bkText"><b>'+esc(b.label)+'</b><small>'+esc(b.dates)+'</small></span></button>'+
        (organize?'<span class="bkCheck">'+(on?svg('check'):'')+'</span>':
         '<button class="bkHeart" data-book-heart="'+id+'" aria-pressed="'+heart+'" aria-label="'+(heart?'取消收藏相册':'收藏整本相册')+'" title="'+(heart?'取消收藏相册':'收藏整本相册')+'">'+svg('heart')+'</button>')+'</article>';
    }
    function photoArt(p,book){
      const crop=book&&book.cover===p.id&&book.coverFocus;
      const style=book?' style="--story-position:'+esc(position(book,p))+'"':'';
      return '<span class="bkArt'+(!crop&&(p.kind==='单人照'||p.h>p.w)?' bkPortrait':'')+'"'+style+'>'+picture(p)+'</span>';
    }
    // Expand full text only after a search term is entered. Invalidate it with the catalog on snapshot refresh.
    function matchesText(book){
      if(!phrase.trim())return true;
      const {story,rows,label}=book;
      book.text??=[label,story.name,story.autoName,story.note,...rows.map(terms)].join(' ');
      return includes(book.text);
    }
    const chosen=()=>books.filter(t=>(!periodKey||t.rows.some(p=>match(p)&&filter(p)))&&matchesText(t));
    const visibleRows=()=>all.filter(p=>filter(p)&&(!phrase.trim()||includes(terms(p))));
    function annual(y){
      const rows=all.filter(p=>photoYear(p)===y);
      openDetail(rows,(region?region.short+' · ':'')+y+' 年度影集',null,{period:y,scope:region});
    }
    function yearGroup(y,list){
      return '<section class="bkYear"><div class="bkYearHeading"><h2>'+esc(y)+(y===unknownTime?'':'<small>年</small>')+'</h2>'+
        (y===unknownTime?'':'<button data-b="annual" data-period="'+esc(y)+'">年度影集 '+svg('diagonal')+'</button>')+
        '<i></i></div><div class="bkGrid">'+list.map(card).join('')+'</div></section>';
    }
    function drawHero(){
      const dest=q('.bkFeature');
      if(!dest)return;
      const token=++heroToken;
      const b=featured[offset%featured.length];
      if(!b){dest.hidden=true;return;}
      dest.hidden=false;
      const p=b.cover;
      const no=i=>String(i).padStart(2,'0');
      const area=distinct(b.rows.map(p=>p.province)).join(' / ');
      const crop=b.story.cover===p.id&&b.story.coverFocus;
      dest.innerHTML='<div class="bkVisual'+(!crop&&(p.kind==='单人照'||p.h>p.w)?' bkTall':'')+'"></div><div class="bkOverlay"></div>'+
        '<div class="bkIntro"><div class="bkEyebrow"><i></i>旅行记忆'+(area?'　/　'+esc(area):'')+'</div>'+
        '<h1 title="'+esc(b.label)+'" class="'+(b.label.length>12?'bkLong':'')+'">'+esc(b.label)+'</h1>'+
        '<p>'+esc(b.dates)+'<span></span>'+b.rows.length+' 张照片</p><button data-b="read">翻开相册 '+svg('next')+'</button></div>'+
        (featured.length>1?'<div class="bkSlides"><strong>'+no(offset+1)+'</strong><i><u style="width:'+((offset+1)/featured.length*100)+'%"></u></i>'+no(featured.length)+
        button('previous','back','','上一段回忆')+button('advance','right','','下一段回忆')+'</div>':'');
      const frame=q('.bkVisual');
      frame.style.setProperty('--story-position',position(b.story,p));
      const apply=async url=>{
        if(!url)return;
        const im=new Image();im.src=url;im.alt='';im.draggable=false;
        try{await im.decode();}catch{return;}
        if(!active||token!==heroToken||!frame.isConnected)return;
        if(!crop&&im.naturalWidth<im.naturalHeight)frame.classList.add('bkTall');
        if(frame.classList.contains('bkTall'))frame.replaceChildren(im.cloneNode(),im);else frame.replaceChildren(im);
      };
      call('preview',{id:p.id,full:false}).then(r=>apply(r.image||pool.get(p.id)?.src)).catch(()=>apply(pool.get(p.id)?.src));
    }
    function storiesHTML(){
      const rows=chosen();
      // List and individual browsing are exclusive. Avoid repeating listed albums in the header.
      if(coverMode&&rows.length){
        featured=rows;
        if(offset>=featured.length)offset=0;
        return '<div class="bkYearHeading"><h2>旅行故事</h2><i></i></div>'+
          '<section class="bkFeature" aria-live="polite"></section>';
      }
      const groups=new Map();
      for(const b of rows){
        const y=periodKey||b.year;
        if(!groups.has(y))groups.set(y,[]);
        groups.get(y).push(b);
      }
      const years=[...groups.keys()].sort((a,b)=>a===unknownTime?1:b===unknownTime?-1:b.localeCompare(a));
      return '<div class="bkLibrary">'+(years.map(y=>yearGroup(y,groups.get(y))).join('')||empty('没有找到符合条件的旅行故事'))+'</div>';
    }
    const empty=label=>'<div class="bkEmpty">'+svg('mountain')+'<p>'+esc(label)+'</p>'+((phrase||periodKey||region)?button('reset','sync','清除筛选'):'')+'</div>';
    function themeRows(t){
      const exact=canonical(phrase.trim());
      if(exact==='城市人文'&&!['城市万象','人文印记'].includes(t))return [];
      if(themes.includes(exact)&&t!==exact)return [];
      return all.filter(p=>filter(p)&&(!pure||p.kind==='风景照')&&member(p,t)&&
        (!exact||t===exact||includes(t+' '+terms(p))));
    }
    function atlasRows(){
      // Apply the same filters as the eight themes. Untagged scenery stays visible and can be reviewed in the library.
      const exact=canonical(phrase.trim());
      if(exact==='城市人文')return [...themeRows('城市万象'),...themeRows('人文印记')];
      if(themes.includes(exact))return themeRows(exact);
      return all.filter(p=>filter(p)&&(!pure||p.kind==='风景照')&&
        (!exact||includes(terms(p))||p.kind==='单人照'&&includes('山河与我')));
    }
    function atlasHTML(){
      const visible=atlasRows();
      const covers=new Set();
      const content=themes.map((t,i)=>{
        const rows=themeRows(t);if(!rows.length)return '';
        const lead=rows.filter(item=>item.kind==='风景照');
        // Light effects and portraits can overlap a primary subject. Prefer eight distinct covers when enough photos are available.  光影、人物可以与主体重叠；足够多图时尽量避免八个封面使用相同画面。
        const candidates=lead.length&&t!=='山河与我'?lead:rows;
        const unused=candidates.filter(p=>!covers.has(p.id));
        const p=autoCovers(unused.length?unused:candidates)[0];
        covers.add(p.id);
        return '<button class="bkTheme" data-theme="'+t+'">'+photoArt(p)+
          '<span class="bkEdition">'+String(i+1).padStart(2,'0')+'</span><span class="bkText"><b>'+t+'</b><small>'+
          rows.length+' 张照片　'+svg('next')+'</small></span></button>';
      }).join('');
      const hint=visible.length?'<button class="bkAtlasAll" data-b="atlasAll" title="查看当前范围全部照片">'+
          '共 '+visible.length.toLocaleString('zh-CN')+' 张照片'+svg('next')+'</button> · 跨主题照片只计一次':'未找到照片';
      return '<div class="bkPanelTitle"><div><h1>风景图鉴</h1><p>'+hint+'</p></div></div>'+
        (content?'<div class="bkGrid bkThemes">'+content+'</div>':visible.length?
          '<div class="bkGrid bkSaved">'+visible.map(p=>'<button data-b="atlasAll" data-focus="'+p.id+'" aria-label="查看照片">'+photoArt(p)+'</button>').join('')+'</div>':empty('当前没有匹配的主题'));
    }
    function favoritesHTML(){
      const loved=chosen().filter(t=>t.story.favorite),shots=visibleRows().filter(p=>p.favorite);
      return '<div class="bkPanelTitle"><h1>我的收藏</h1></div>'+
        (loved.length?'<h2 class="bkGroupTitle">收藏的相册</h2><div class="bkGrid">'+loved.map(card).join('')+'</div>':'')+
        (shots.length?'<h2 class="bkGroupTitle">收藏的照片</h2><div class="bkSaved">'+shots.map(p=>'<button data-saved="'+p.id+'" aria-label="'+esc(photoLocationText(p))+'">'+photoArt(p)+'</button>').join('')+'</div>':'')+
        (!loved.length&&!shots.length?empty('点相册或照片上的心形，就能在这里回看。'):'');
    }
    function photoLocationText(p){return distinct([p.province,p.city,p.spot,p.area]).join(' · ')||'查看照片';}
    function bar(){
      const options=yearList.map(y=>'<option value="'+esc(y)+'" '+(y===periodKey?'selected':'')+'>'+esc(y)+(y===unknownTime?'':' 年')+'</option>').join('');
      return '<div class="bkCommands">'+(region?button('clearRegion','close',region.name,'查看全国'):'')+
        '<label>'+ico('time')+'<select id="bookYear" aria-label="筛选年份"><option value="">全部年份</option>'+options+'</select>'+ico('down')+'</label>'+
        (tab==='stories'?(organize?'<span class="bkPicked"></span>'+button('merge','book','合并所选')+button('cancel','close','取消'):
         (coverMode?button('covers','tiles','返回列表'):button('covers','album','','逐本浏览封面'))+
         (anniversary.length?button('today','rewind','那年今日'):'')+button('shuffle','shuffle','随机回忆')+
         button('organize','tiles','整理相册'))+(source.canUndoStory&&!organize?button('undo','rewind','撤销','撤销最近一次相册操作'):''):
         tab==='atlas'?'<button data-b="pure" aria-pressed="'+pure+'">'+ico(pure?'check':'mountain')+'只看纯风景</button>':'')+'</div>';
    }
    function checkSelection(){
      if(!organize)return;
      q('.bkPicked').textContent=selected.size?'已选 '+selected.size+' 本':'选择两本或更多相册';
      q('[data-b=merge]').disabled=selected.size<2;
      for(const b of root.querySelectorAll('[data-book]')){
        const on=selected.has(b.dataset.book);
        b.setAttribute('aria-pressed',String(on));
        b.parentElement.classList.toggle('bkSelected',on);
        b.parentElement.querySelector('.bkCheck').innerHTML=on?svg('check'):'';
      }
    }
    function content(keep=false){
      const wall=q('.bkScroll'),top=keep?wall.scrollTop:0;
      wall.classList.toggle('bkOrganizing',organize);
      wall.innerHTML=tab==='stories'?storiesHTML():tab==='atlas'?atlasHTML():favoritesHTML();
      const tools=bar(),slot=document.createElement('div');slot.className='bkCommandSlot';slot.innerHTML=tools;
      if(tab==='stories'){
        const head=organize?null:q('.bkYearHeading');(head||wall).prepend(slot);
      }else q('.bkPanelTitle').append(slot);
      if(tab==='stories')drawHero();
      checkSelection();watchImages();wall.scrollTop=top;
    }
    function render(){
      active=true;collect();
      root.innerHTML='<div class="bkShell"><div class="bkTop"><div class="bkMenu">'+[['stories','旅行故事'],['atlas','风景图鉴'],['favorites','我的收藏']].map(([id,label])=>
          '<button data-shelf="'+id+'" aria-pressed="'+(tab===id)+'">'+label+'</button>').join('')+
        '</div><div class="bkTopEnd"><label>'+ico('search')+'<input id="bookSearch" type="search" maxlength="60" value="'+esc(phrase)+'" placeholder="搜索地点、相册或题材" aria-label="搜索地点、相册或题材"></label></div></div>'+
        '<div class="bkScroll"></div></div><div class="maNotice" role="status" hidden></div>';
      placeUndoPhoto();
      q('#bookSearch').oninput=e=>{phrase=e.target.value;offset=0;content();};
      content();q('.bkScroll').scrollTop=scroll;
      const focus=[...root.querySelectorAll('[data-book]')].find(b=>b.dataset.book===focusKey);
      (focus||q('[data-shelf="'+tab+'"]')).focus({preventScroll:true});
    }
    function openDetail(rows,label,story=null,context={}){
      if(!rows.length){notify('当前范围暂无可浏览的照片');return;}
      scroll=q('.bkScroll').scrollTop;
      focusKey=story?.id||'';active=false;heroToken++;
      detail(rows,label,story,context);
    }
    function enter(b){
      if(b)openDetail(b.rows,b.label,b.story);
    }
    async function perform(action,payload){
      if(busy)return;
      busy=true;
      try{
        await change(action,payload);
        if(action!=='storySave'){organize=false;selected.clear();}
        collect();content(true);
        if(action==='storyMerge')notify('已合并，相册工具栏可撤销');
        if(action==='storyUndo')notify('已撤销上一步相册操作');
      }finally{busy=false;}
    }
    async function handle(b){
      if(busy||!active||b.disabled)return;
      const d=b.dataset;
      if(d.shelf){
        if(d.shelf===tab)return;
        tab=d.shelf;phrase='';organize=coverMode=false;selected.clear();offset=scroll=0;focusKey='';render();return;
      }
      if(d.book){
        if(organize){
          if(selected.has(d.book))selected.delete(d.book);else selected.add(d.book);
          checkSelection();
        }else enter(find(d.book));
        return;
      }
      if(d.bookHeart){
        const s=find(d.bookHeart)?.story;
        if(s)await perform('storySave',{id:s.id,favorite:!s.favorite});
        return;
      }
      if(d.theme){openDetail(themeRows(d.theme),d.theme,null,{theme:d.theme});return;}
      if(d.saved){openDetail(visibleRows().filter(p=>p.favorite),'收藏的照片',null,{id:+d.saved});return;}
      switch(d.b){
        case 'atlasAll':openDetail(atlasRows(),'风景图鉴',null,{id:+d.focus||undefined});break;
        case 'annual':annual(d.period);break;
        case 'covers':coverMode=!coverMode;offset=0;content();q('[data-b=covers]').focus({preventScroll:true});break;
        case 'read':enter(featured[offset]);break;
        case 'previous':case 'advance':
          offset=(offset+(d.b==='advance'?1:-1)+featured.length)%featured.length;drawHero();break;
        case 'today':openDetail(anniversary,'那年今日');break;
        case 'shuffle':{
          const items=chosen();
          if(!items.length){notify('请先清除筛选');break;}
          enter(items[Math.floor(Math.random()*items.length)]);break;
        }
        case 'clearRegion':region=null;collect();content();break;
        case 'reset':region=null;phrase=periodKey='';scroll=offset=0;render();break;
        case 'organize':organize=true;coverMode=false;selected.clear();content();break;
        case 'cancel':organize=false;selected.clear();content();break;
        case 'pure':pure=!pure;content();break;
        case 'merge':await perform('storyMerge',{ids:[...selected]});break;
        case 'undo':await perform('storyUndo',{});break;
      }
    }
    function cancel(){
      if(busy)return;
      if(organize){organize=false;selected.clear();content();}
      else if(phrase){q('#bookSearch').value='';phrase='';content();}
      else if(coverMode){coverMode=false;content();}
      else leave();
    }
    function key(e){
      if(e.target.matches('input,select'))return;
      if(e.key==='/'){e.preventDefault();q('#bookSearch').focus();}
      if(e.key==='Home')q('.bkScroll').scrollTop=0;
      if(['ArrowLeft','ArrowRight'].includes(e.key)&&q('.bkScroll').scrollTop===0)
        q('[data-b="'+(e.key==='ArrowLeft'?'previous':'advance')+'"]')?.click();
    }
    function refresh(){collect();content(true);}
    return {render,handle,cancel,key,refresh,year(value){periodKey=value;offset=0;content();},
      dispose(){active=false;heroToken++;},
      canLeave:()=>!busy&&(!organize||!selected.size),
      canSync:()=>active&&!busy&&!organize};
  }
  return {name,dates,mini,create,change,stories,storyPhotos,storyCover,focus,position,member};
})();
````

</details>

<details>
<summary><code>m3/ui/exhibit.css</code></summary>

````css
/* Keep relief controls near the edges so they leave the terrain visible. */
#yearBox{position:relative;display:flex;align-items:center;background:#0f2432;border-radius:9px;border:1px solid #799daa49;margin:0 4px 0 -7px;height:37px;color:#c3d2d9}
#yearBox select{border:0;border-radius:8px;color:inherit;appearance:none;outline:0;cursor:pointer;padding:6px 29px 6px 12px;font:13px 'Microsoft YaHei UI',sans-serif;background:transparent}
#yearBox option{background:#132735;color:white}
#yearBox svg{pointer-events:none;position:absolute;right:10px}
#yearBox.filtered,#yearBox:focus-within{color:#ffda9e;background:#4e3b25a1;border-color:#f3ca8070}
#yearBox select:disabled{opacity:.58}
#options{scrollbar-width:thin}
#viewSettings{padding:1px 4px 9px;margin:5px 0;border-bottom:1px solid var(--line)}
#qualityModes{display:grid;grid-template-columns:repeat(4,1fr);gap:3px;border-radius:7px;padding:3px;background:#06151f8c}
#qualityModes button{font-size:12px;padding:5px 0;color:#abc4cf;border-radius:5px}
#qualityModes [aria-pressed=true]{color:#ffdaa1;background:#504132}
#qualityStatus{display:block;margin-top:6px;color:#a3bec5;font-size:11px}
#tooltip{padding:14px 16px 16px;width:clamp(222px,21.5vw,320px);border-color:#abdee045;box-shadow:0 18px 52px #010f1eb8;background:linear-gradient(145deg,#173442f9,#0c212efc 76%);border-radius:15px;animation:appearMap .16s ease-out}
.viewTitle{display:flex;gap:10px;justify-content:space-between;align-items:baseline}
.viewTitle small{flex:none;font-size:11px;color:#a8c5ce}
#tooltip strong{font:600 19px/1.45 var(--serif);letter-spacing:.04em;color:#fff1d4;overflow-wrap:anywhere}
#tooltip p{font-size:12px;color:#bdd4dc}
.viewTiles{display:grid;gap:5px;margin-top:11px;grid-template-columns:1fr 1fr}
#tooltip .viewTiles .thumb{height:clamp(70px,6.4vw,100px);margin:0;min-width:0;width:100%;border-radius:6px}
.viewTiles.tiles3{grid-template-columns:1fr 1fr 1fr}
.viewTiles.tiles1{grid-template-columns:1fr}
#tooltip .tiles1 .thumb{height:clamp(97px,9.2vw,145px)}
#tooltip .thumb img{object-fit:cover;object-position:center 38%}
.areaDates{display:flex;flex-direction:column;gap:4px;border-top:1px solid #b3d8de23;padding-top:9px;margin-top:9px}
.areaDates>div{display:flex;gap:14px;font-size:13px;line-height:1.7;align-items:baseline}
.areaDates span{color:#93b4bc;flex:none;font-size:12px;letter-spacing:.14em}
.areaDates b{color:#f1d5a7;font-weight:500;font-variant-numeric:tabular-nums}
.areaSummary{position:relative}
.areaSummary .metrics{display:flex;gap:12px;margin:11px 0 8px}
.areaSummary .metrics>div{flex:1;display:flex;align-items:baseline;gap:8px}
.areaSummary .metrics>div:not(:first-child){padding-left:12px}
.areaSummary .metrics b{font-size:25px}
.areaFoot{margin-top:10px}
.areaYears{display:flex;flex-wrap:wrap;margin-top:10px;gap:6px}
.areaYears button{color:#e2d0aa;border:1px solid #cfbe893b;background:#f4d59609;font:12px/1.4 'Segoe UI';padding:4px 10px;border-radius:6px}
.areaYears button:hover{background:#eaca9036}
#modal .areaYears{margin:5px 0 13px}
#modal .areaYears button{font-family:inherit}
#firstLight{position:absolute;bottom:7%;left:50%;transform:translateX(-50%);z-index:5;display:flex;align-items:center;gap:12px;background:linear-gradient(120deg,#214253fa,#0a1a26f7);padding:9px 11px;border:1px solid #d2b68085;box-shadow:0 8px 40px #04121d88;border-radius:14px;min-width:222px}
#firstLight .thumb{width:74px;height:55px;flex:none;border-radius:7px}
#firstLight div{flex:1}
#firstLight b{display:block;font:600 17px/1.6 var(--serif);color:#ffedc8}
#firstLight small{font-size:12px;color:#edc483;letter-spacing:.16em}
#firstLight button{padding:5px;color:#89a5b2}
.quiet header,.quiet aside,.quiet #scene>*:not(#map,#quietHead),.quiet #help,.quiet #toast,.quiet #undoPhoto,.quiet #options{display:none!important}
.quiet #workspace{height:100vh}
.quiet #scene{background:radial-gradient(ellipse at 48% 44%,#224854,#09222f 68%,#051621)}
.quiet footer{padding:5px 22px;background:#061723}
.quiet #map{pointer-events:none}
#quietHead{position:absolute;inset:0;pointer-events:none;z-index:4}
#quietBrand{position:absolute;left:4vw;top:4vh;font:600 clamp(29px,3vw,62px) var(--serif);color:#f6dfaf;letter-spacing:.22em;text-shadow:0 2px 18px #050b10}
#quietExit{position:absolute;top:3.8vh;right:3vw;pointer-events:auto;opacity:.6;gap:8px;border:1px solid #bddade40;background:#091c2ecc;border-radius:18px;color:#bfd2d8;padding:8px 15px;font-size:12px}
#quietExit:hover,#quietExit:focus-visible{opacity:1}
#quietStats{position:absolute;bottom:2.6vh;left:50%;transform:translateX(-50%);display:flex;align-items:baseline;white-space:nowrap;gap:clamp(14px,2.5vw,45px);color:#c1d3d7;font-size:clamp(12px,1.03vw,19px);letter-spacing:.09em}
#quietStats b{font:500 clamp(24px,2vw,39px)/1 Georgia,'Segoe UI';color:#ffe3ae;padding-right:9px}
@keyframes appearMap{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:translateY(0)}}
@media(max-width:1270px){
 header{gap:4px;padding:0 15px}#brand{margin-right:10px}nav{gap:5px}
 #query{width:clamp(114px,11.5vw,150px)}#searchBox{margin-right:4px}
 #yearBox{margin:0 1px}#yearBox select{padding-left:8px;padding-right:23px}
}
@media(max-width:1085px){
 #searchBox kbd{display:none}#query{width:105px}header>button:not(#brand){width:31px}
 #brand{margin-right:6px}#brand b{font-size:20px}nav{gap:1px}nav button{padding:0 6px;gap:4px}
}
@media(max-width:945px){nav i,#brand svg{display:none}#query{width:92px}header{padding:0 9px}}
@media(max-height:740px),(max-width:1120px){
 #options{padding-top:10px;padding-bottom:8px}#options>button{height:31px}
 #viewSettings{padding-bottom:6px;margin-top:2px}#shadeOptions{padding-bottom:8px;margin-bottom:3px}
 .areaSummary .metrics b{font-size:22px}.areaDates>div{font-size:12px;gap:9px}
 .areaSummary .metrics>div{gap:6px}.areaSummary .metrics{gap:7px}
}
@media(prefers-reduced-motion:reduce){#tooltip{animation:none}}

/* Show hover previews over the sidebar, or near the pointer when it is collapsed. */
#tooltip.pinPreview{position:fixed;z-index:4;top:calc(var(--head) + 12px);right:12px;width:calc(clamp(298px,23vw,370px) - 24px);background:linear-gradient(145deg,#193845,#0b1e2b 78%);border-color:#b4cabe57;pointer-events:none}
#tooltip.pinPreview .tiles1 .thumb{height:clamp(105px,21vh,195px)}
@media(max-height:730px),(max-width:1120px){#tooltip.pinPreview{width:246px}}
.localShots{margin:0 0 13px}
.areaGrid{margin-top:9px;display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}
.localTile{position:relative;min-width:0;overflow:hidden;border-radius:9px;border:1px solid #bfa57436}
.localTile:is(:hover,:focus-within){border-color:#e4c486c7}
.localOpen{padding:0;display:block;width:100%;height:100%;text-align:left}
.localTile .thumb{height:clamp(88px,13vh,142px)}
.localOpen>span:last-child{position:absolute;inset:auto 0 0;padding:22px 8px 6px;background:linear-gradient(transparent,#07111af0)}
.localOpen b,.localOpen small{display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.localOpen b{font-size:13px;color:#fff4dc}
.localOpen small{font-variant-numeric:tabular-nums;color:#d2dfe1}
.localTile .localPin{position:absolute;right:5px;top:5px;padding:5px;color:#faf0d7;background:#0c19289e;border:1px solid #d1b98161}
.localTile .localPin:hover{background:#12222f}
.localPin svg{height:15px;width:15px}
.moreShots{width:100%;margin-top:8px}

/* One banner per city. A mountain outline keeps the city accessible when scenery photos are unavailable. */
.intakeFoot:has(#intake[hidden]){display:none}
.intakeFoot #intake{margin:0;border:0;padding:4px 0}
.cityShelf{margin-bottom:15px}
.cityShelf>.row{margin-bottom:11px}
.cityShelf h3{font:600 19px/1.45 var(--serif);letter-spacing:.1em;color:#f2dfbd}
.cityShelf>.row small{color:#9ab3bc}
.cityTile{position:relative;border-radius:12px;overflow:hidden;border:1px solid #b6ced830;background:#142a37;box-shadow:0 3px 14px #010c161f}
.cityTile+.cityTile{margin-top:12px}
.cityTile:is(:hover,:focus-within){border-color:#e7c381ae}
.cityOpen{display:block;width:100%;text-align:left;position:relative;padding:0;isolation:isolate}
.cityOpen :is(.thumb,.cityArt){height:clamp(114px,16vh,170px);width:100%}
.cityOpen .thumb img{object-position:50% 44%}
.cityArt{display:block;height:120px;background:linear-gradient(160deg,#345762,#192c3c 77%)}
.cityArt svg{position:absolute;right:1%;bottom:12%;width:82%;height:86%;opacity:.76}
.cityText{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:flex-end;gap:3px;padding:10px 14px 11px;
 background:linear-gradient(transparent 14%,#06172335 37%,#061723b8 71%,#071521f5);text-shadow:0 1px 4px #060d16}
.cityText b{font:600 20px/1.35 var(--serif);color:#fff4dd;letter-spacing:.055em;overflow-wrap:anywhere;max-width:100%}
.cityText>span{display:flex;align-items:baseline;gap:5px}
.cityText small{font-variant-numeric:tabular-nums;letter-spacing:.03em;color:#d8e7eb}
.cityText em{margin-left:auto;font-weight:500;color:#f3d59f;font-style:normal;font-size:12px}
.cityEdit{position:absolute;right:8px;top:8px;background:#102332a8;color:#fff3d9;border:1px solid #ffeca947;padding:6px}
.cityEdit svg{width:15px;height:15px}
.cityEdit:hover,.cityEdit:focus-visible{background:#172e3b}
.otherCities{margin-bottom:13px}
.cityChoices{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:9px;margin-bottom:12px}
.cityChoices button{position:relative;padding:0;border:2px solid transparent;border-radius:10px;overflow:hidden}
.cityChoices button[aria-pressed=true],.cityChoices button:hover{border-color:#e6c589}
.cityChoices .thumb{width:100%;aspect-ratio:1.5;max-height:280px}
.cityChoices button>span:last-child{position:absolute;inset:auto 0 0;padding:20px 8px 7px;text-align:left;font-size:12px;
 background:linear-gradient(transparent,#061623db);color:#ffefd3}
#cityPicker[aria-busy=true]{opacity:.7;cursor:progress;pointer-events:none}
@media(max-height:730px),(max-width:1120px){
 .cityTile+.cityTile{margin-top:9px}
 .cityText{padding:9px 10px}
 .cityText b{font-size:18px}
}
````

</details>

<details>
<summary><code>m3/ui/exhibit.js</code></summary>

````javascript
// Regional map browsing, date summaries and distraction-free viewing. Read the snapshot without editing photos or trips.
window.AtlasView=(()=>{
  'use strict';
  const R=M5Regions;
  let frozen=null,expiry=0;
  function pictures(rows,region,limit=3){
    const pr=region&&(map.isProvince(region)?region:map.byCode.get(region.parent));
    return R.picks(rows,{source,year,limit,province:pr?.name,city:pr===region?'':region?.name});
  }
  function info(region,rows){
    const base=rows.filter(R.eligible),province=map.isProvince(region);
    const rep=pictures(base.length?base:rows,region,province?3:2);
    return {region,province,rows,rep,time:R.summary(rows)};
  }
  function allLit(state){
    return litRegions([...state.trips,...state.photos.filter(hasPlace)]);
  }
  function pins(rows,level){
    // The map center is the administrative seat and the anchor is the label centroid. Cluster pins never use cover GPS.  底图 center 是行政驻地，anchor 是标签质心。聚合图钉不借用封面的 GPS，
    // Never write the seat back to photos. Changing the cover or year must preserve pin positions and visit evidence.  也不把行政驻地写回照片，因而改变封面或年份不改变图钉位置和点亮依据。
    if(!rows.length)return [];
    const groups=new Map();
    for(const p of rows){
      const city=level==='city'?R.city(p):'';
      const key=p.province&&(level==='province'||city)?JSON.stringify([p.province,city]):p.key||p.id;
      if(!groups.has(key))groups.set(key,{province:p.province,city,rows:[]});
      groups.get(key).rows.push(p);
    }
    return [...groups.values()].map(g=>{
      const pr=map.provinces.find(r=>r.name===g.province);
      const region=level==='province'||g.city===g.province?pr:
        pr&&map.cities.find(r=>r.parent===pr.code&&r.name===g.city);
      // Prefer the capital city's center. Use provincial seats for municipalities, Hong Kong, Macao and Taiwan.
      const seat=level==='province'&&pr&&map.byCode.get(pr.code+100);
      const point=(seat&&seat.parent===pr.code&&seat.center)||region?.center;
      // Even without city boundaries, use actual groups so a single-city province keeps its own cover.
      const lead=R.picks(g.rows,{source,year,limit:1,province:g.province,city:g.city})[0]||cover(g.rows);
      const anchor=point?.length===2&&point.every(Number.isFinite)?project(...point):
        region?.xy||g.rows.find(p=>p.xy)?.xy;
      return {region,lead,anchor,rows:g.rows,caption:'',trip:false,focused:false};
    }).filter(g=>g.anchor).sort((a,b)=>b.rows.length-a.rows.length||a.lead.id-b.lead.id);
  }
  function collage(rows){
    return rows.length?'<div class="viewTiles tiles'+rows.length+'">'+rows.map(thumb).join('')+'</div>':'';
  }
  function timeHTML(t){
    if(!t.label)return '';
    const item=(tag,date)=>'<div><span>'+tag+'</span><b>'+esc(date)+'</b></div>';
    return '<div class="areaDates">'+(t.same?item('拍摄',t.label):item('首次',t.firstLabel)+item('最近',t.lastLabel))+'</div>';
  }
  function side(d,cities){
    const {province,region,rows,time}=d;
    const counts=province&&!direct.includes(region.name)?[[cities,'点亮城市'],[rows.length,'精选照片']]:[[rows.length,'精选照片']];
    const ys=time.years.length>1?'<div class="areaYears" aria-label="按年份查看照片">'+time.years.map(y=>
      '<button data-area-year="'+esc(y)+'" title="查看 '+esc(y)+' 年本地精选">'+esc(y)+'</button>').join('')+'</div>':'';
    return '<div class="areaSummary">'+metrics(counts)+timeHTML(time)+ys+'</div>';
  }
  // Cards use the same evidence as province totals. Support city-name browsing even where city boundaries are missing.
  let cityCards=[],localRows=[],localLimit=12;
  function cityGallery({rows,region},visits,link){
    localRows=[];
    const province=region.name,byName=new Map(),remaining=[];
    const areas=new Map(map.cities.filter(r=>r.parent===region.code).map(r=>[r.name,r]));
    function add(entry,kind){
      const name=entry.city;
      if(!name)return;
      if(!byName.has(name))byName.set(name,{name,province,area:areas.get(name),rows:[],visits:[]});
      byName.get(name)[kind].push(entry);
    }
    for(const t of visits)add(t,'visits');
    for(const p of rows)if(hasPlace(p))add(p,'rows');
    // Other selected photos stay visible. Inferred locations cannot mark a city visited or move the first visit earlier.  同城其余已收录照片仍可浏览，但不能借推测地点点亮城市或提前首次到访。
    for(const p of rows){
      if(!byName.has(p.city))remaining.push(p);
      else if(!hasPlace(p))byName.get(p.city).rows.push(p);
    }
    cityCards=[...byName.values()];
    for(const g of cityCards){
      const dates=[R.summary(g.rows).first].filter(Boolean);
      const recorded=g.visits.flatMap(visitMonths).filter(Boolean);
      // Preserve exact capture days when a trip summary supplies only the month.
      const months=recorded.filter(t=>!dates.some(d=>d.startsWith(t)));
      g.first=dates.concat(months).sort()[0]||'';
      g.scenes=g.rows.filter(p=>p.kind==='风景照');
      g.cover=R.picks(g.scenes,{source,year,province,city:g.name,limit:1})[0];
      g.pin=g.cover?.xy?g.cover:g.rows.find(p=>p.xy);
    }
    cityCards.sort((a,b)=>(a.first||'9999-99-99').localeCompare(b.first||'9999-99-99')||
      a.name.localeCompare(b.name,'zh-CN'));
    const cards=cityCards.map((g,i)=>{
      const name=esc(g.name),n=g.rows.length;
      const tag=n?n+' 张精选':'已点亮';
      const date=g.first?'<small>首次 '+esc(fdate(g.first))+'</small>':'';
      const art=g.cover?thumb(g.cover):'<span class="cityArt">'+ridges+'</span>';
      return '<article class="cityTile" data-city-index="'+i+'" data-highlight="'+(g.pin?.id??'')+'">'+
        '<button class="cityOpen" aria-label="查看'+name+' · '+tag+'">'+art+
        '<span class="cityText"><b>'+name+'</b><span>'+date+'<em>'+tag+'</em></span></span></button>'+
        (g.cover?'<button class="cityEdit" aria-label="更换'+name+'风景封面" title="更换城市风景封面">'+icon('gallery')+'</button>':'')+
        '</article>';
    }).join('');
    return (cards?'<section class="cityShelf"><div class="row"><h3>行迹城市</h3><small>按首次到访</small></div>'+cards+'</section>':'')+
      (remaining.length?'<button class="link otherCities"'+link(remaining)+'>未归入点亮城市的照片 · '+remaining.length+' 张'+icon('right')+'</button>':'');
  }
  function enterCity(g){
    if(g.area){selectRegion(g.area);return;}
    if(g.rows.length){M4Album.open({rows:g.rows,year});return;}
    if(g.visits.length)showTrip(g.visits[0]);
  }
  function chooseCover(g){
    const snapshot=source,scope={province:g.province,city:g.name,year};
    const selected=source.albumSettings?.find(a=>a.province===scope.province&&a.city===scope.city&&a.year===year);
    const rows=[g.cover,...g.scenes.filter(p=>p!==g.cover)];
    const inherited=year&&source.albumSettings?.some(a=>a.province===scope.province&&a.city===scope.city&&
      !a.year&&a.cover===g.cover.id);
    const status=selected?.cover===g.cover.id?'已固定':inherited?'沿用全部年份的固定封面':'自动精选';
    const note=esc(year||'全部年份')+' · '+status+' · 点选照片可固定封面';
    dialog(g.name+' · 风景封面','<div id="cityPicker"><div class="cityChoices"></div>'+
      '<div class="row"><button class="link" data-reset '+(selected?.cover==null?'disabled':'')+'>恢复自动封面</button>'+
      '<button class="link" data-next>显示更多'+icon('right')+'</button></div></div>','cityDialog',note);
    const picker=$('cityPicker'),grid=picker.querySelector('.cityChoices');
    let offset=0,saving=false;
    function more(){
      const cell=document.createElement('div');
      mount(cell,rows.slice(offset,offset+20).map(p=>'<button data-city-cover="'+p.id+'" aria-label="选择'+
        esc(display(p)+' '+fdate(R.period(p)))+'" aria-pressed="'+(p===g.cover)+'">'+thumb(p)+
        '<span>'+esc(p===g.cover?'当前封面':fdate(R.period(p)))+'</span></button>').join(''));
      const first=cell.firstElementChild;
      grid.append(...cell.children);
      if(offset)first?.focus();
      offset+=20;
      picker.querySelector('[data-next]').hidden=offset>=rows.length;
    }
    more();
    picker.onclick=async e=>{
      const button=e.target.closest('button');
      if(!button||saving)return;
      if(button.hasAttribute('data-next')){more();return;}
      const id=button.hasAttribute('data-reset')?null:Number(button.dataset.cityCover);
      if(source!==snapshot||year!==scope.year||id!==null&&!rows.some(p=>p.id===id)){
        closeModal();toast('照片已更新，请重新打开城市封面');return;
      }
      const scroll=$('side').querySelector('.sidebody').scrollTop;
      saving=true;
      picker.setAttribute('aria-busy','true');
      try{
        // Share album covers keyed by province, city and year with map pins. Write only the chosen cover.
        await call('albumSave',{...scope,cover:id});
        if(!picker.isConnected||!modal.open||source!==snapshot)return;
        closeModal();
        await sync();
        if(map.active?.name!==scope.province)return;
        const index=cityCards.findIndex(c=>c.name===g.name);
        $('side').querySelector('.sidebody').scrollTop=scroll;
        $('side').querySelector('[data-city-index="'+index+'"] .cityEdit')?.focus({preventScroll:true});
      }catch(err){if(picker.isConnected)complain(err);}
      finally{saving=false;picker.removeAttribute('aria-busy');}
    };
  }
  function localGallery(d,link){
    localRows=[];cityCards=[];
    if(!d?.rows.length)return '';
    const {rows}=d;
    const ordered=rows.map(p=>{
      const date=R.period(p),time=photoStamp(p);
      const stamp=date&&time.slice(0,10)===date?time:date;
      return {p,stamp};
    }).sort((a,b)=>b.stamp.localeCompare(a.stamp)||a.p.id-b.p.id).map(item=>item.p);
    localRows=ordered;
    localLimit=12;
    return '<section class="localShots"><div class="row"><h3>当地照片</h3><button class="link"'+link(rows)+'>查看全部'+icon('right')+'</button></div>'+
      '<div class="areaGrid dateGrid">'+shots(0)+'</div>'+
      (ordered.length>localLimit?'<button class="link moreShots">查看更多照片'+icon('right')+'</button>':'')+'</section>';
  }
  function shots(start){
    return localRows.slice(start,localLimit).map(p=>{
      const label=esc(display(p)),date=esc(fdate(R.period(p)));
      return '<article class="localTile" data-highlight="'+p.id+'"><button class="localOpen" aria-label="查看'+label+' '+date+'">'+thumb(p)+
        '<span><b>'+label+'</b><small>'+date+'</small></span></button>'+
        (p.xy?'<button class="localPin" aria-label="在地图定位'+label+'" title="在地图定位">'+icon('pin')+'</button>':'')+'</article>';
    }).join('');
  }
  function restoreTiles(limit){
    const grid=$('side').querySelector('.areaGrid');
    if(!grid||limit<=localLimit)return;
    const cell=document.createElement('div'),start=localLimit;
    localLimit=limit;
    mount(cell,shots(start));
    const next=cell.querySelector('.localOpen');
    grid.append(...cell.children);
    const more=$('side').querySelector('.moreShots');
    if(more)more.hidden=localLimit>=localRows.length;
    return next;
  }
  function sideEvents(){
    const side=$('side');
    const highlight=node=>{
      const tile=node?.closest?.('[data-highlight]');
      const id=tile?.dataset.highlight;
      map.highlight?.(id?Number(id):null,cityCards[tile?.dataset.cityIndex]?.area);
    };
    for(const name of ['pointerover','focusin'])side.addEventListener(name,e=>highlight(e.target));
    for(const name of ['pointerout','focusout'])side.addEventListener(name,e=>highlight(e.relatedTarget));
    side.addEventListener('click',e=>{
      const city=e.target.closest('[data-city-index]');
      if(city){
        const g=cityCards[city.dataset.cityIndex];
        if(g)e.target.closest('.cityEdit')?chooseCover(g):enterCity(g);
        return;
      }
      const more=e.target.closest('.moreShots');
      if(more){
        restoreTiles(localLimit+12)?.focus();
        return;
      }
      const item=e.target.closest('.localTile');
      if(!item)return;
      const id=+item.dataset.highlight,rows=localRows,shot=rows.find(p=>p.id===id);
      if(!shot)return;
      const point=p=>window.AtlasMedals?window.AtlasMedals.showPoint(p,rows):locate(p);
      if(e.target.closest('.localPin')){point(shot);return;}
      M4Viewer.open({
        photos:rows,id,title:map.active.name,backLabel:'返回地图',
        preview:(id,full)=>call('preview',{id,full}),full:()=>$('full').click(),
        canLocate:p=>!!p.xy,locate:point,
        onClose:()=>item.querySelector('.localOpen')?.focus({preventScroll:true})
      });
    });
  }
  function card(hit){
    const region=hit.region||(!hit.rows?hit:null);
    if(!region){
      const rows=hit.rows,p=hit.lead,stamp=R.summary(rows);
      const sub=distinct([p.province,p.city]).filter(t=>t!==titleOf(rows)).join(' · ');
      return '<strong>'+esc(titleOf(rows))+'</strong><p>'+esc(sub)+'</p>'+collage([p])+
        '<p>精选照片 '+rows.length+' 张</p>'+timeHTML(stamp);
    }
    const rows=hit.rows||photos.filter(p=>inScope(p,region));
    const {province,rep,time}=info(region,rows);
    const tr=trips.filter(t=>inScope(t,region)),support=placePhotos.filter(p=>inScope(p,region));
    const count=stat(tr,support).cities;
    const cities=province&&!direct.includes(region.name)&&count?'点亮 '+count+' 城　·　':'';
    const tag=rows.length?cities+rows.length+' 张精选':placeText(tr.length,support.length);
    const sub=province?'':map.byCode.get(region.parent)?.name||'';
    return '<div class="viewTitle"><strong>'+esc(region.name)+'</strong><small>'+esc(sub)+'</small></div>'+
      '<p>'+esc(tag)+'</p>'+timeHTML(time)+collage(rep);
  }
  function dismiss(){
    clearTimeout(expiry);
    const el=$('firstLight');el.hidden=true;el.replaceChildren();
  }
  function light(added){
    const leaves=added.filter(r=>!map.isProvince(r)||!added.some(c=>c.parent===r.code));
    const r=leaves.find(r=>photos.some(p=>hasPlace(p)&&inScope(p,r)))||leaves[0];
    const p=pictures(photos.filter(a=>hasPlace(a)&&inScope(a,r)),r,1)[0];
    // Move automatically only from the national overview when a single new region appears.
    if(!p||planning||confirmed||historyMode||visitPreview){map.illuminate(added);return;}
    if(!map.active&&map.homeView&&leaves.length===1&&!map.drag&&!map.animation&&
       !document.activeElement?.matches('input,select,textarea')&&$('options').hidden)selectRegion(r);
    dismiss();
    map.illuminate(added,leaves.length===1?p.xy:null);
    const note=$('firstLight'),suffix=leaves.length>1?' 等 '+leaves.length+' 地':'';
    mount(note,thumb(p)+'<div><small>首次点亮</small><b>'+esc(r.name+suffix)+'</b></div><button title="关闭" aria-label="关闭提示">'+icon('close')+'</button>');
    note.hidden=false;note.querySelector('button').onclick=dismiss;expiry=setTimeout(dismiss,4800);
  }
  function quiet(active){
    if(active===!!map.quiet)return;
    dismiss();closePop();map.stop();map.hideHover();
    if(active){
      const stats=stat(trips,placePhotos);
      frozen={v:{...map.view},base:map.base.s,home:map.homeView,scope:map.active,focus:map.focus,returnTo:document.activeElement};
      $('quietStats').innerHTML=(year?'<span>'+esc(year)+'</span>':'')+
        [[stats.provinces,'省级地区'],[stats.cities,'城市'],[photos.length,'张精选']].map(([n,t])=>'<span><b>'+n+'</b>'+t+'</span>').join('');
      map.active=map.focus=map.reveal=null;map.homeView=true;
    }
    map.quiet=active;document.body.classList.toggle('quiet',active);$('quietHead').hidden=!active;
    $('map').inert=active;
    map.cache=map.pack=null;map.resize();map.base=map.nationalView();
    if(active){
      map.view={...map.base};$('quietExit').focus({preventScroll:true});
    }else{
      const f=frozen;frozen=null;map.active=f.scope;map.focus=f.focus;map.homeView=f.home;
      map.view=f.home?{...map.base}:map.limit({...f.v,s:f.v.s*(map.base.s/f.base)});
      if(f.returnTo?.isConnected)f.returnTo.focus({preventScroll:true});
    }
    map.mark(true);
  }
  function install(m){
    sideEvents();
    $('quiet').onclick=()=>quiet(true);
    $('quietExit').onclick=()=>quiet(false);
    const labels={auto:'自动',low:'轻量',medium:'均衡',high:'精细'};
    let job=0;
    m.onQuality=()=>{
      for(const b of $('qualityModes').children)b.setAttribute('aria-pressed',String(m.quality===b.dataset.quality));
      const name=m.terrainMode==='loading'?'读取地形中':!m.layers.terrain?'行政区划':
        m.terrainAtlas||m.relief?'山河浮雕':'基础地图';
      $('qualityStatus').textContent=name+'  /  '+(labels[m.effectiveQuality]||'自动')+'画质';
      if(!job)job=requestAnimationFrame(()=>{job=0;m.resize();});
    };
    $('qualityModes').onclick=e=>{if(e.target.dataset.quality)m.setQuality(e.target.dataset.quality);};
    $('style').addEventListener('click',m.onQuality);
    $('options').addEventListener('click',()=>requestAnimationFrame(m.onQuality));
    m.onQuality();
    document.addEventListener('keydown',e=>{
      if(!m.quiet)return;
      e.stopImmediatePropagation();
      if(e.key==='F11')$('full').click();
      if(!e.repeat&&['Escape','v','V'].includes(e.key))quiet(false);
      if(e.key!=='Enter'&&e.key!==' ')e.preventDefault();
    },true);
  }
  return {install,pins,side,cityGallery,localGallery,restoreTiles,pictures,info,card,allLit,light};
})();
````

</details>

<details>
<summary><code>m3/ui/medals.css</code></summary>

````css
/* The collection and map share the window header. */
#medalPanel{position:fixed;inset:var(--head) 0 0;z-index:6;display:grid;place-items:center;background:#09131c;color:var(--gold)}
#medalFrame{position:absolute;inset:0;width:100%;height:100%;border:0;background:#09131c}
body.medalsOpen #workspace{visibility:hidden}
body.medalsOpen header :is(#searchBox,#yearBox,#style,#quiet),body.medalsOpen #undoPhoto{display:none}
/* Records use photos from all years. Preserve the relative positions of five cards in narrow panels. */
#side:has(#recordShelf) .sidebody{padding:15px 16px 18px;scrollbar-width:thin}
#recordShelf{margin-bottom:16px;min-height:204px;container-type:inline-size}
#recordShelf h3,.localShots h3{font:600 19px/1.45 var(--serif);letter-spacing:.1em;color:#f2dfbd}
#recordShelf .row{align-items:center;gap:10px}
#recordShelf .row:before{content:'';flex:1;order:1;height:1px;background:linear-gradient(90deg,#d8b57766,transparent)}
#recordShelf .row>small{order:2}
.recordGrid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin-top:11px}
.recordCard{
 position:relative;min-width:0;overflow:hidden;border-radius:11px;background:linear-gradient(145deg,#1d3543,#152733);
 border:1px solid #bfa57436;box-shadow:0 4px 12px #060e1626;transition:border-color .2s,transform .2s
}
.recordCard[data-point=high]{grid-column:1/-1}
.recordCard:has(button:enabled):is(:hover,:focus-within){border-color:#e4c486ab;transform:translateY(-2px)}
.recordGo{display:grid;grid-template-columns:minmax(0,1fr) auto;align-items:center;text-align:left;padding:0;width:100%;border-radius:10px;gap:0}
.recordGo:disabled{opacity:.82}
.recordCard :is(.thumb,.recordArt){grid-area:1/1/2/3;display:block;position:relative;height:clamp(78px,calc(26vh - 120px),154px);width:100%;background:linear-gradient(167deg,#314d61,#213340 74%);overflow:hidden}
.recordCard .thumb img{object-position:var(--focusX) var(--focusY)}
.recordArt svg{position:absolute;width:100%;height:100%;left:0;bottom:5%;opacity:.85}
.recordCard :is(.thumb,.recordArt):after{content:'';position:absolute;inset:0;background:linear-gradient(transparent 36%,#091722dd)}
.recordName{position:relative;grid-area:1/1/2/3;align-self:end;font:600 15px/24px var(--serif);letter-spacing:.08em;color:#fff4dc;margin:0 0 5px 9px;text-shadow:0 1px 5px #020812}
.recordPlace{grid-column:1/-1;font:600 17px/1.5 var(--serif);margin:6px 9px 0;color:#f2deb6;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
.recordGo :is(strong,small){font:12px/1.65 'Segoe UI','Microsoft YaHei UI',sans-serif;color:#c3d3dc;font-variant-numeric:tabular-nums;white-space:nowrap}
.recordGo strong{margin-left:9px}
.recordGo small{margin-right:9px}
.recordCard .recordEdit{position:absolute;right:5px;top:5px;padding:3px 6px;font-size:12px;color:#faf0d7;background:#0c1928d1;border:1px solid #d1b98161;opacity:0}
.recordCard:is(:hover,:focus-within) .recordEdit,.recordEdit:focus{opacity:1}
.recordBrowse{display:flex;color:#c7e1e0;font-size:13px;align-items:center;justify-content:center;gap:6px;margin:4px 0 0;width:100%;border-top:1px solid #ffffff14;border-radius:0;padding:6px 0}
.recordBrowse svg{width:14px;height:14px}
.recordBrowse:hover{background:#ffffff0f;color:#ffdea4}
.recordCard[data-point=high] .recordGo{grid-template-columns:48% 1fr;grid-template-rows:auto auto 1fr;padding-bottom:0;min-height:112px}
.recordCard[data-point=high] :is(.thumb,.recordArt){grid-area:1/1/4/2;height:100%}
.recordCard[data-point=high] .recordName{grid-area:1/1/4/2;align-self:end}
.recordCard[data-point=high] .recordEdit{right:54%}
.recordCard[data-point=high] .recordPlace{grid-area:1/2}
.recordCard[data-point=high] strong{grid-area:2/2;font-size:15px}
.recordCard[data-point=high] small{grid-area:3/2;align-self:start;margin:0 9px}
.recordCard[data-point=high] .recordBrowse{position:absolute;right:0;bottom:0;width:52%}
@container(max-width:285px){.recordGo small{grid-column:1/-1;margin:0 0 0 9px}}
@media(hover:none){.recordCard .recordEdit{opacity:1}}
@media(max-height:820px){
 #side:has(#recordShelf) .sidebody{padding:10px 13px}
 #side:has(#recordShelf) #sideTop{padding:12px 16px 10px}
 #side:has(#recordShelf) .metrics{margin:9px 0}
 #recordShelf{margin-bottom:10px}
 .recordGrid{margin-top:7px;gap:7px}
 .recordCard :is(.thumb,.recordArt){height:clamp(60px,calc(27vh - 126px),95px)}
 .recordPlace{margin-top:3px;font-size:16px}
 .recordBrowse{margin-top:2px;padding:4px 0}
}
@media(prefers-reduced-motion:reduce){.recordCard{transition:none}}
#recordFocus{position:absolute;bottom:47px;left:50%;transform:translateX(-50%);display:flex;gap:12px;align-items:center;background:#10212ff2;border:1px solid #dabd8166;color:#d7e3e4;box-shadow:0 8px 30px #08121db8;border-radius:14px;padding:7px;white-space:nowrap;max-width:96%;font-size:13px;z-index:3}
#recordFocus b{font:600 16px var(--serif);color:#f5d9a4}
#recordFocus button{padding:7px 8px;gap:4px}
#recordPhotos{background:#ebcf9a;color:#14242f}
#recordPhotos:hover{background:#f6dba7}
#recordFocus span{min-width:0;overflow:hidden;text-overflow:ellipsis}
@media(max-width:900px){
  #recordFocus{gap:6px}
}
@media(max-width:850px){
  #recordFocus{width:max-content}
  #recordFocus span{max-width:34vw}
}
````

</details>

<details>
<summary><code>m3/ui/medals.js</code></summary>

````javascript
/* Build the medal view on demand from the current map snapshot. Keep map and library controls separate. */
(() => {
  'use strict';
  const el=id=>document.getElementById(id);
  const panel=el('medalPanel'), home=el('navMap'), focusBar=el('recordFocus');
  let frame, ready, current, loading, reloading=false, recordOrigin=null, session=0, focusEntry=null;
  const actions=new Set(['awards','awardConfirm','awardCover','awardArt','thumbs','preview']);
  const awaitingDisplay=new Set();

  let recordCache, pendingRecords;
  function applyCovers(snapshot,data){
    if(source!==snapshot||data.revision!==snapshot.revision||!Array.isArray(data.mapCovers))return;
    if(snapshot.mapCovers&&JSON.stringify(snapshot.mapCovers)===JSON.stringify(data.mapCovers))return;
    snapshot.mapCovers=data.mapCovers;
    // Invalidate only regional pins and visited cities. Preserve zoom, points, timeline and the open photo.
    if(map.pack?.level!=='point'){
      map.pack=null;
      map.mark(true);
    }
    if(el('side')?.querySelector('.cityShelf')&&!visitPreview&&!planning){
      const scroll=el('side').querySelector('.sidebody')?.scrollTop||0;
      const active=document.activeElement, tile=active?.closest('.cityTile');
      const key=tile?.dataset.cityIndex, edit=active?.classList.contains('cityEdit');
      renderSide();
      const body=el('side').querySelector('.sidebody');
      if(body)body.scrollTop=scroll;
      if(key!=null)el('side').querySelector('[data-city-index="'+key+'"] '+(edit?'.cityEdit':'.cityOpen'))?.focus({preventScroll:true});
    }
    window.M4Album?.refreshPinCover?.();
  }
  // The sidebar may see a new award first. Hold IDs for this session only and verify achievement status again before display.
  async function readAwards(recordsOnly){
    let snapshot=source;
    let data=await window.pywebview.api.call('awards',{revision:snapshot.revision});
    if(data?.stale){
      // The map may already have the edited cover. Retry only the read, never the confirmation or replacement.
      const safe=()=>source===snapshot&&!photoWriting&&!window.AtlasLibrary?.visible&&
        !isOpen()&&!el('m4Viewer')?.open;
      if(safe()){
        const fresh=await call('snapshot');
        if(safe()&&fresh.revision>snapshot.revision){
          reloading=true;
          try{setSource(fresh);}finally{reloading=false;}
        }
      }
      if(snapshot!==source){
        snapshot=source;
        data=await call('awards',{revision:snapshot.revision});
      }
    }
    if(!data?.ok)throw Error(data?.error||'山河印记未能加载');
    for(const id of data.newly||[])awaitingDisplay.add(id);
    if(!recordsOnly&&snapshot===source&&!panel.hidden){
      if(recordCache?.snapshot!==snapshot){
        recordCache={snapshot,records:data.records};
        applyCovers(snapshot,data);
        showRecords();
      }
      data.newly=data.medals.filter(m=>m.earned&&awaitingDisplay.has(m.number)).map(m=>m.number);
    }
    return data;
  }

  window.medalHost=async(action,payload={})=>{
    if(!actions.has(action))throw Error('该操作不属于山河印记');
    if(action==='awards'){
      if(loading?.snapshot===source)return loading.job;
      const job=readAwards(false);
      loading={job,snapshot:source};
      try{return await job;}finally{if(loading?.job===job)loading=null;}
    }
    if(action==='preview'&&!source.byId.has(payload.id)||
       action==='thumbs'&&(!Array.isArray(payload.ids)||!payload.ids.every(id=>source.byId.has(id))))
      throw Error('照片已变动，请刷新后重试');
    const save=action==='awardConfirm'||action==='awardCover';
    const snapshot=source;
    const result=await call(action,save?{revision:snapshot.revision,...payload}:payload);
    if(save&&result?.ok&&snapshot===source){
      pendingRecords=null;
      recordCache={snapshot,records:result.records};
      applyCovers(snapshot,result);
      showRecords();
    }
    return result;
  };

  function createPage(){
    if(ready)return ready;
    if(!window.medalDocument)throw Error('奖章资源尚未加载');
    frame=document.createElement('iframe');
    frame.id='medalFrame';
    frame.title='山河印记收藏馆';
    ready=new Promise((resolve,reject)=>{
      const timer=setTimeout(()=>reject(Error('山河印记载入超时，请重新打开')),15000);
      frame.addEventListener('load',()=>{clearTimeout(timer);resolve();},{once:true});
    });
    frame.srcdoc=window.medalDocument;
    panel.append(frame);
    return ready;
  }
  function visible(active){
    panel.hidden=!active;
    el('workspace').inert=active;
    document.body.classList.toggle('medalsOpen',active);
    activateAtlasTab(active?'navMedals':'navMap');
  }
  async function refresh(opening=false){
    if(focusEntry&&focusEntry.snapshot!==source)hideFocus();
    if(reloading)return;
    if(panel.hidden){
      // Photos can arrive in province view or with the sidebar closed, when the national record card is absent.
      if(recordCache?.snapshot!==source)showRecords();
      return;
    }
    if(!frame?.contentWindow?.updateAwards||current===source)return;
    const ticket=session;
    try{
      const data=await window.medalHost('awards');
      // Users can return to the map and reopen the collection during sync. Record the update only after the new session displays it.
      if(ticket===session&&data.revision===source.revision&&current!==source){
        frame.contentWindow.updateAwards(data);
        current=source;
        awaitingDisplay.clear();
      }
    }catch(e){
      current=null;
      if(opening)throw e;
      if(ticket===session)complain(e);
    }
  }
  async function open(recordKey=''){
    if(!panel.hidden||window.AtlasLibrary?.visible||isOpen())return;
    closePop();map.hideHover();
    const ticket=++session;
    recordOrigin=recordKey;
    visible(true);
    el('medalBusy').hidden=false;
    try{
      await createPage();
      if(ticket!==session)return;
      if(typeof frame.contentWindow.updateAwards!=='function')throw Error('收藏馆页面未就绪，请重新打开');
      // Check the snapshot version on entry. Send data on first open or when it changes.
      if(loading?.job)await loading.job;
      await refresh(true);
      if(ticket!==session)return;
      el('medalBusy').hidden=true;
      frame.focus({preventScroll:true});
      if(recordKey)await frame.contentWindow.viewRecord(recordKey);
    }catch(e){
      if(ticket!==session)return;
      frame?.remove();frame=ready=current=null;
      close();complain(e);
    }
  }
  function close(restore=true){
    if(panel.hidden)return;
    frame?.contentWindow?.hideMedalDialogs?.();
    ++session;
    visible(false);
    if(restore){
      home.focus({preventScroll:true});
      if(recordOrigin)el('recordShelf')?.querySelector('[data-point="'+recordOrigin+'"] .recordEdit')?.focus({preventScroll:true});
    }
    recordOrigin=null;
  }
  document.querySelector('header').addEventListener('click',e=>{
    if(!panel.hidden&&e.target.closest('#navMap')){
      e.stopImmediatePropagation();close();return;
    }
    if(e.target.closest('#brand,#navLibrary,#navAlbums'))close(false);
  },true);
  document.addEventListener('keydown',e=>{
    if(!panel.hidden){
      // Prevent header shortcuts from reaching the map underneath.
      if(e.key==='F11')return;
      if(e.key==='Escape'){e.preventDefault();close();}
      e.stopImmediatePropagation();
    }else if(focusEntry&&e.key==='Escape'&&!isOpen()&&!el('m4Viewer')?.open&&
        !map.quiet&&el('options').hidden&&el('results').hidden&&el('quickExplore').hidden){
      e.preventDefault();e.stopImmediatePropagation();returnToMap();
    }
  },true);

  function recordPhoto(item){
    const p=source.byId.get(item.pid);
    return p?.xy&&!p.cityCenter&&Number.isFinite(p.lon)&&Number.isFinite(p.lat)?p:null;
  }
  function card(record){
    const {key,label,slot}=record,p=recordPhoto(record);
    const cover=source.byId.get(slot?.cover);
    const scenic=p&&cover?.kind==='风景照'&&slot.ids.includes(cover.id);
    const art=scenic?thumb(cover):'<span class="recordArt">'+ridges+'</span>';
    const change=p&&slot?.ids?.some(id=>source.byId.get(id)?.kind==='风景照');
    const place=esc(p?record.place||display(p):'暂无可靠记录');
    const date=esc(p?record.date||fdate(photoPeriod(p)):'');
    const shortDate=date.match(/^\d{4}-\d\d/) ? date.slice(0,7).replace('-','.') : date;
    const value=esc(record.value||'');
    const shortValue=value.replace(/\d+\.\d+(?=°)/,n=>Number(n).toFixed(2));
    const [x,y]=slot.focus||[50,50];
    const title=esc(label)+' · '+place+' · '+value+(date?' · '+date:'');
    return '<article class="recordCard" style="--focusX:'+x+'%;--focusY:'+y+'%" data-highlight="'+(p?.id||'')+'" data-point="'+esc(key)+'">'+
      '<button class="recordGo" '+(p?'title="定位 '+title+'" aria-label="定位 '+title+'"':'disabled')+'>'+
      art+'<span class="recordName">'+esc(label)+'</span>'+
      '<span class="recordPlace" title="'+place+'">'+place+'</span>'+
      '<strong title="'+value+'">'+(p?shortValue:'暂缺')+'</strong>'+
      '<small>'+shortDate+'</small></button>'+
      (p?'<button class="recordBrowse" aria-label="查看'+esc(label)+'照片">'+icon('gallery')+'看照片 · '+slot.ids.length+'</button>':'')+
      (change?'<button class="recordEdit" aria-label="更换'+esc(label)+'封面" title="更换风景封面">换封面</button>':'')+'</article>';
  }
  function album(item,target,rows=null){
    const first=source.byId.get(item.pid);
    if(!first)return;
    const related=rows||[...new Set([first.id,...(item.slot?.ids||[])])].map(id=>source.byId.get(id)).filter(Boolean);
    const tags=new Map((item.slot?.info||[]).map(v=>[v.id,v]));
    const caption=p=>{
      const info=tags.get(p.id);
      const awards=(recordCache?.records||[]).filter(a=>a.pid===p.id).map(a=>a.label);
      return [info?.role||(p.id===first.id?'纪录原照':'附近照片'),
        p.id===first.id&&awards.length>1?awards.join('、'):'',
        info?.date||'',info?.distance?'约 '+info.distance+' 米':'',
        p.id===item.slot?.cover?'封面':''].filter(Boolean).join('  ·  ');
    };
    M4Viewer.open({
      photos:related,id:first.id,title:item.label,backLabel:'返回地图',
      ...(item.key?{caption}:{}),
      preview:(id,full)=>call('preview',{id,full}),full:()=>el('full').click(),
      onClose:()=>target?.focus({preventScroll:true})
    });
  }
  async function showRecords(){
    if(reloading||!source)return;
    const base=source;
    let task;
    try{
      if(recordCache?.snapshot!==base){
        if(pendingRecords?.snapshot===base)return;
        pendingRecords=task={snapshot:base};
        const data=await readAwards(true);
        if(task!==pendingRecords||data.revision!==source.revision)return;
        recordCache={snapshot:source,records:data.records};
        applyCovers(source,data);
      }
      const shelf=el('recordShelf');
      if(!shelf)return;
      const {records,snapshot}=recordCache;
      if(!Array.isArray(records)||records.length!==5)throw Error('纪录数据不完整');
      const order=['west','east','north','south','high'];
      const tiles=order.map(key=>records.find(r=>r.key===key));
      mount(shelf,'<div class="row"><h3>山河之最</h3><small>全部年份</small></div>'+
        '<div class="recordGrid">'+tiles.map(card).join('')+'</div>');
      shelf.onclick=e=>{
        const tile=e.target.closest('.recordCard');
        if(!tile||source!==snapshot)return;
        const item=records.find(r=>r.key===tile.dataset.point);
        if(!item||!recordPhoto(item))return;
        if(e.target.closest('.recordEdit'))open(item.key);
        else if(e.target.closest('.recordBrowse'))album(item,tile.querySelector('.recordBrowse'));
        else if(e.target.closest('.recordGo'))spotlight(item);
      };
    }catch{
      const shelf=el('recordShelf');
      if(shelf&&(!task||task===pendingRecords)){
        recordCache=null;
        shelf.innerHTML='<h3>山河之最</h3><button class="link">暂时未能加载，点击重试</button>';
        shelf.querySelector('button').onclick=showRecords;
      }
    }finally{
      if(pendingRecords===task)pendingRecords=null;
    }
  }

  function hideFocus(){
    focusEntry=null;
    focusBar.hidden=true;
    focusBar.replaceChildren();
  }
  function checkFocus(){
    if(focusEntry&&(map.focus!==focusEntry.item.pid||!photos.some(p=>p.id===map.focus)))hideFocus();
  }
  function returnToMap(){
    if(!focusEntry)return;
    const state=focusEntry;
    hideFocus();
    if(state.year!==year)setYear(state.year);
    if(state.confirmed!==confirmed)mode(state.confirmed?'counted':'all');
    Object.assign(map.layers,state.layers);
    map.active=state.region;map.focus=state.focus;
    map.move(state.home?{...map.base}:state.view,0,state.home);
    map.refreshControls?.();update();
    const side=el('side');
    AtlasView.restoreTiles(state.shown);
    const body=side.querySelector('.sidebody');
    if(body)body.scrollTop=state.scroll;
    const selector=state.item.key?'[data-point="'+state.item.key+'"] .recordGo':
      '[data-highlight="'+state.item.pid+'"] .localOpen';
    (side.querySelector(selector)||el('map')).focus({preventScroll:true});
  }
  function showPoint(p,rows){
    if(!p?.xy||source.byId.get(p.id)!==p)return;
    spotlight({pid:p.id,label:display(p),value:fdate(photoPeriod(p))},rows);
  }
  function spotlight(item,rows=null){
    const p=rows?source.byId.get(item.pid):recordPhoto(item);
    if(!p?.xy)return;
    const previous={item,snapshot:source,year,confirmed,home:map.homeView,region:map.active,focus:map.focus,
      scroll:el('side').querySelector('.sidebody')?.scrollTop||0,shown:el('side').querySelectorAll('.localTile').length,
      view:{...(map.target||map.view)},layers:{photos:map.layers.photos,heat:map.layers.heat}};
    closeModal();
    if(confirmed||planning||visitPreview)mode('all');
    if(!inYear(p))setYear('');
    locate(p);
    focusEntry=previous;
    focusBar.innerHTML='<button id="recordsBack">'+icon('back')+'返回足迹</button>'+
      '<span><b>'+esc(item.label)+'</b> · '+esc(item.value)+'</span>'+
      '<button id="recordPhotos">'+icon('gallery')+'查看照片</button>'+
      '<button id="recordHide" aria-label="收起纪录工具条">'+icon('close')+'</button>';
    el('recordsBack').onclick=returnToMap;
    el('recordHide').onclick=hideFocus;
    el('recordPhotos').onclick=()=>album(item,el('recordPhotos'),rows);
    focusBar.hidden=false;
    el('recordPhotos').focus({preventScroll:true});
  }
  window.AtlasMedals={open,close,refresh,showRecords,showPoint,checkFocus};
  if(document.body.dataset.ready==='true')renderSide();
})();
````

</details>

<details>
<summary><code>m3/ui/viewer.css</code></summary>

````css
/* Scope the immersive lightbox to the current dialog. */
#m4Viewer {
  --paper:#f5f1e8; --muted:#a5b4b5; --accent:#e6c692; --rule:#c7dada21;
  --surface:#0a1519; --edge:clamp(18px,2.5vw,52px);
  inset:0; width:100vw; height:100vh; max-width:none; max-height:none; overflow:hidden;
  margin:0; padding:0; border:0; border-radius:0; color:var(--paper); background:var(--surface);
  font-size:14px; font-variant-numeric:tabular-nums;
}
#m4Viewer::backdrop { background:#050b0d; backdrop-filter:none }
#m4Viewer[open] { animation:m4ViewIn .19s ease-out }
@keyframes m4ViewIn { from {opacity:0} to {opacity:1} }
#m4Viewer .v-shell { --top:clamp(59px,8.5vh,80px); --bottom:clamp(68px,9vh,86px); height:100%; position:relative }
#m4Viewer button {
  padding:8px 11px; min-width:36px; min-height:36px; border-radius:7px;
  color:#dce4e2; font-size:13px; line-height:1.45; letter-spacing:.04em; white-space:nowrap;
  font-family:inherit; font-weight:400; gap:8px; transition:background .18s,color .18s,opacity .18s;
}
#m4Viewer button:hover:not(:disabled) { background:#e9fdff10; color:#fff }
#m4Viewer button:active:not(:disabled) { background:#e9fdff1e }
#m4Viewer button:disabled { opacity:.36 }
#m4Viewer button:focus-visible { outline:1px solid var(--accent); outline-offset:-2px }
#m4Viewer button[aria-pressed="true"], #m4Viewer button.v-gold { color:var(--accent) }
#m4Viewer svg { width:19px; height:19px; flex-shrink:0 }
#m4Viewer [data-v="favorite"][aria-pressed="true"] svg { fill:currentColor }
#m4Viewer .v-bar, #m4Viewer .v-foot { position:absolute; left:0; right:0; z-index:2; min-width:0; padding:0 var(--edge); transition:opacity .28s }
#m4Viewer .v-bar, #m4Viewer .v-tools, #m4Viewer .v-body, #m4Viewer .v-stage,
#m4Viewer .v-controls, #m4Viewer .v-fidelity, #m4Viewer .v-note-row { display:flex; align-items:center }
#m4Viewer .v-bar { top:0; height:var(--top); gap:16px; background:linear-gradient(#050c11de,#050c1196 72%,transparent) }
#m4Viewer .v-bar [data-v="close"] { margin-left:-9px; color:var(--accent); font-size:14px }
#m4Viewer .v-name, #m4Viewer .v-detail strong, #m4Viewer .v-detail span {
  display:block; white-space:nowrap; text-overflow:ellipsis; overflow:hidden; min-width:0;
}
#m4Viewer .v-name { border-left:1px solid #d5e4e235; padding-left:21px; font-size:15px; line-height:1.2; letter-spacing:.075em }
#m4Viewer .v-count { color:var(--muted); font-size:13px; letter-spacing:.08em; white-space:nowrap }
#m4Viewer .v-tools { margin-left:auto; gap:clamp(2px,.6vw,15px) }
#m4Viewer [data-v="remove"] { color:#e5ada4 }
#m4Viewer [data-v="remove"]:hover:not(:disabled) { color:#ffc8bd; background:#ef847319 }
#m4Viewer [data-v="full"] { margin-right:-9px }
#m4Viewer .v-body, #m4Viewer .v-stage { align-items:stretch; min-height:0; min-width:0 }
#m4Viewer .v-body { height:100% }
#m4Viewer .v-pane, #m4Viewer .v-frame, #m4Viewer .v-frame img { user-select:none }
#m4Viewer .v-caption { position:absolute; top:calc(var(--top) + 8px); padding:7px 15px; border-radius:20px; background:#061018ae; color:#ffedcb; letter-spacing:.045em; pointer-events:none }
#m4Viewer [data-switching] :is(.v-detail,.v-caption,.v-tools,.v-info) { visibility:hidden }
#m4Viewer .v-stage { position:relative; flex:1; overflow:hidden; background:#050b0d; isolation:isolate }
#m4Viewer .v-pane {
  position:relative; min-width:0; min-height:0; flex:1; overflow:hidden; display:grid; place-items:center;
  cursor:zoom-in; outline:0; touch-action:none;
}
#m4Viewer .v-frame, #m4Viewer .v-stage img { position:absolute; inset:0; width:100%; height:100%; pointer-events:none }
#m4Viewer .v-stage img { object-fit:contain; transform-origin:center }
#m4Viewer .v-pane.v-large { cursor:grab }
#m4Viewer .v-pane.v-drag { cursor:grabbing }
#m4Viewer .v-wait, #m4Viewer .v-missing {
  display:flex; align-items:center; gap:14px; font-size:13px; letter-spacing:.08em; color:var(--muted);
}
#m4Viewer .v-wait { animation:m4ViewIn .3s .18s both }
#m4Viewer .v-wait::before {
  content:""; width:16px; height:16px; border-radius:50%; border:2px solid var(--rule);
  border-top-color:var(--accent); animation:m4ViewSpin .85s linear infinite;
}
@keyframes m4ViewSpin { to {transform:rotate(360deg)} }
#m4Viewer .v-missing button { color:var(--accent); border:1px solid #e6c69255 }
#m4Viewer .v-stage>button {
  position:absolute; top:50%; transform:translateY(-50%); z-index:1; padding:0; width:44px; height:44px;
  background:#0812149c; border:1px solid #ffffff31; border-radius:50%; color:white; opacity:.74;
  box-shadow:0 4px 15px #0002; backdrop-filter:blur(9px);
}
#m4Viewer .v-stage>button:hover { background:#152327e8; opacity:1 }
#m4Viewer .v-stage>button svg { width:23px; height:23px }
#m4Viewer [data-v="prev"] { left:var(--edge) }
#m4Viewer [data-v="next"] { right:var(--edge) }

#m4Viewer .v-foot {
  bottom:0; height:var(--bottom); display:grid; grid-template-columns:minmax(0,1fr) auto minmax(0,1fr); align-items:center; gap:20px;
  background:linear-gradient(transparent,#050c1196 25%,#050c11ed);
}
#m4Viewer .v-detail { min-width:0 }
#m4Viewer .v-detail strong { font-weight:500; letter-spacing:.06em; line-height:1.5 }
#m4Viewer .v-detail span { color:var(--muted); font-size:12px; margin-top:2px; letter-spacing:.08em; white-space:pre }
#m4Viewer .v-controls { gap:4px; justify-content:center }
#m4Viewer .v-controls button { padding:7px }
#m4Viewer .v-zoom { font-size:13px; color:#c7d4d3; width:42px; text-align:center }
#m4Viewer [data-v="fit"] { margin-left:5px }
#m4Viewer .v-fidelity { gap:16px; justify-self:end; font-size:12px; color:var(--muted) }
#m4Viewer [data-v="hd"] { border:1px solid #ffffff26; padding:6px 12px; gap:7px; min-height:32px }
#m4Viewer [data-v="hd"] svg { width:18px; height:18px }
#m4Viewer.v-quiet :is(.v-bar,.v-foot,.v-caption,.v-stage>button) { opacity:0; pointer-events:none }
#m4Viewer.v-quiet, #m4Viewer.v-quiet .v-pane { cursor:none; background:#050b0d }

#m4Viewer .v-info {
  width:clamp(290px,25vw,390px); margin-block:var(--top) var(--bottom); padding:16px clamp(20px,2vw,34px) 0; border-left:1px solid var(--rule);
  background:#0d1c21; overflow:auto; overscroll-behavior:contain; scrollbar-width:thin; scrollbar-color:#34484e transparent;
  font-size:13px; color:#d9e3e1;
}
#m4Viewer .v-info-header { display:flex; align-items:center; justify-content:space-between }
#m4Viewer .v-info-header { font-size:17px; letter-spacing:.1em; color:var(--paper); line-height:1.3 }
#m4Viewer .v-info-header button { color:var(--muted); margin:-5px -10px -5px 0 }
#m4Viewer .v-info dl { display:grid; grid-template-columns:max-content 1fr; gap:13px 20px; margin:22px 0 18px; line-height:1.65 }
#m4Viewer .v-info dt { color:var(--muted) }
#m4Viewer .v-info dd { margin:0; overflow-wrap:anywhere; user-select:text; white-space:pre-wrap }
#m4Viewer [data-v="pinCover"] { padding:5px 12px; min-height:32px; border:1px solid #ffffff29; font-size:12px }
#m4Viewer [data-v="pinCover"] svg { width:16px; height:16px }
#m4Viewer .v-info label { display:block; margin:24px 0 8px; }
#m4Viewer .v-info textarea {
  display:block; width:100%; min-height:70px; max-height:30vh; margin:9px 0 10px; padding:10px 12px; resize:vertical;
  user-select:text; color:var(--paper); font:inherit; line-height:1.7;
  border:1px solid #c1d3d329; border-radius:8px; background:#050e1173; outline:0;
}
#m4Viewer .v-info textarea::placeholder { color:#819396 }
#m4Viewer .v-info textarea:focus { border-color:#e6c692ad }
#m4Viewer .v-note-row { position:sticky; bottom:0; padding:7px 0 10px; background:#0d1c21; justify-content:space-between; color:var(--muted); font-size:12px }
#m4Viewer [data-v="saveNote"], #m4Viewer [data-v="saveLeave"] { color:#172126; background:var(--accent); font-weight:600; padding:7px 15px }
#m4Viewer [data-v="saveNote"]:hover:not(:disabled), #m4Viewer [data-v="saveLeave"]:hover:not(:disabled) { color:#172126; background:#f5d7a9 }
#m4Viewer [aria-busy="true"] button { cursor:progress }
#m4Viewer .v-message {
  position:absolute; bottom:clamp(92px,12vh,132px); left:50%; transform:translateX(-50%); z-index:5; pointer-events:none;
  padding:10px 20px; border-radius:9px; background:#14262bf2; box-shadow:0 4px 20px #01060966;
  color:var(--paper); border:1px solid #ffffff25; font-size:13px; animation:m4ViewIn .16s ease-out;
}
#m4Viewer .v-prompt { position:absolute; inset:0; display:grid; place-items:center; z-index:4; background:#020809ad; backdrop-filter:blur(6px) }
#m4Viewer .v-prompt>div { max-width:95vw; padding:27px; background:#112328; border-radius:15px; border:1px solid var(--rule); box-shadow:0 10px 44px #0003 }
#m4Viewer .v-prompt strong { font-size:18px }
#m4Viewer .v-prompt p { margin:9px 0 24px; color:#b8c9c8 }
#m4Viewer .v-prompt>div>div { display:flex; gap:10px; justify-content:flex-end }

#m4Viewer .v-task {
  position:absolute; inset:0; z-index:4; display:grid; place-items:center; padding:16px;
  background:#02090cb0; backdrop-filter:blur(7px); animation:m4ViewIn .16s ease-out;
}
#m4Viewer .v-sheet {
  width:min(448px,100%); max-height:calc(100vh - 32px); overflow:auto; overscroll-behavior:contain;
  border-radius:18px; border:1px solid #c8edef25; background:linear-gradient(140deg,#152b31,#102026 72%);
  box-shadow:0 28px 70px #0006; padding:clamp(17px,3vh,29px) clamp(18px,3vw,30px);
}
#m4Viewer .v-sheet h2 { font-size:19px; line-height:1.5; letter-spacing:.045em; font-weight:600; margin:0 }
#m4Viewer .v-selected {
  margin:17px 0; display:flex; align-items:center; gap:14px; min-width:0;
  border-radius:10px; padding:10px; background:#0611168a;
}
#m4Viewer .v-selected img { width:84px; height:64px; flex:none; object-fit:contain; border-radius:6px; background:#030a0d }
#m4Viewer .v-selected div { min-width:0 }
#m4Viewer .v-selected strong {
  display:-webkit-box; -webkit-box-orient:vertical; -webkit-line-clamp:2; overflow:hidden;
  overflow-wrap:anywhere; font-size:14px; font-weight:500; line-height:1.6;
}
#m4Viewer .v-selected span { display:block; font-size:12px; margin-top:5px; color:var(--muted); letter-spacing:.04em }
#m4Viewer .v-sheet p { margin:0; font-size:14px; line-height:1.8; color:#c8d5d5 }
#m4Viewer .v-decide { display:flex; gap:10px; justify-content:flex-end; margin-top:22px; padding-top:18px; border-top:1px solid var(--rule) }
#m4Viewer .v-decide button { min-width:94px; min-height:39px; border:1px solid #d8eded32; padding:7px 15px; font-size:14px }
#m4Viewer .v-decide svg { width:17px; height:17px }
#m4Viewer .v-sheet [data-v="confirmClassify"] { background:var(--accent); color:#18282b; font-weight:600 }
#m4Viewer .v-sheet [data-v="confirmClassify"]:hover:not(:disabled) { background:#f6d9aa; color:#18282b }
#m4Viewer .v-sheet .v-current { font-size:13px; color:#c1d0d0 }
#m4Viewer .v-sheet .v-scope { margin-top:5px; font-size:12px; color:var(--muted) }
#m4Viewer .v-options { display:grid; gap:9px; grid-template-columns:1fr 1fr; margin-top:14px }
#m4Viewer .v-options:has(> [data-kind=group]) { grid-template-columns:repeat(3,minmax(0,1fr)) }
#m4Viewer .v-options:has(> [data-kind=group]) button { padding-inline:8px; letter-spacing:0 }
#m4Viewer .v-options button {
  justify-content:space-between; padding:10px 13px; border-radius:9px; border:1px solid #cadae426;
  background:#091a1e66; font-size:14px; letter-spacing:.075em; min-height:44px;
}
#m4Viewer .v-options button svg { visibility:hidden }
#m4Viewer .v-details { margin-top:16px; color:var(--muted); font-size:13px }
#m4Viewer .v-details .v-options { margin-top:7px }
#m4Viewer .v-details .v-options button { color:#daebe8; min-height:37px; padding:7px 13px }
#m4Viewer .v-options button[aria-pressed="true"] { background:#e6c69214; border-color:#e6c69299; color:var(--accent) }
#m4Viewer .v-options button[aria-pressed="true"] svg { visibility:visible }
#m4Viewer .v-sheet .v-portrait { font-size:13px; margin-top:12px; color:var(--muted) }
#m4Viewer .v-fields {
  display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:2px; padding:4px; margin:0 0 15px;
  background:#0611168a; border-radius:10px;
}
#m4Viewer .v-fields button { padding:5px 0; color:var(--muted); font-size:13px; letter-spacing:0 }
#m4Viewer .v-fields button[aria-pressed=true] { color:var(--accent); background:#ebcf9b1c; box-shadow:0 1px 6px #0003 }
#m4Viewer .v-pair { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:14px }
#m4Viewer .v-form label { display:grid; gap:6px; color:#bfd0ce; font-size:13px }
#m4Viewer .v-pair :is(input,select) {
  width:100%; min-width:0; height:40px; background:#0c1c22; color:var(--paper); color-scheme:dark;
  border:1px solid #daeae838; border-radius:7px; padding:0 10px; font:inherit; font-size:14px; user-select:text;
}
#m4Viewer .v-pair :is(input,select):focus { outline:1px solid var(--accent) }
#m4Viewer .v-pair input:disabled { opacity:.55 }
#m4Viewer .v-pair + p { margin-top:13px }
#m4Viewer label.v-revert { display:flex; align-items:center; margin-top:12px; cursor:pointer; accent-color:var(--accent) }
#m4Viewer .v-sheet[aria-busy=true] :is(.v-form,.v-fields,.v-themePanel) { pointer-events:none; opacity:.7 }
#m4Viewer .v-error { font-size:13px; margin-top:10px; color:#ffbfb4; overflow-wrap:anywhere }

@media(max-width:1100px){
  #m4Viewer .v-bar { gap:11px }
  #m4Viewer .v-tools button { padding:7px 9px; gap:6px }
  #m4Viewer .v-info { padding-top:18px }
}
@media(max-width:1040px){
  #m4Viewer [data-v="favorite"] span,#m4Viewer [data-v="locate"] span,#m4Viewer [data-v="info"] span { display:none }
  #m4Viewer .v-fidelity { gap:9px }
}
@media(max-width:770px){
  #m4Viewer .v-tools button span, #m4Viewer .v-name, #m4Viewer .v-quality { display:none }
  #m4Viewer .v-bar { gap:7px }
  #m4Viewer .v-foot { gap:6px }
  #m4Viewer .v-info { position:absolute; right:0; top:0; bottom:0; z-index:2; background:#0d1c21fa }
}
@media(max-width:625px){
  #m4Viewer .v-bar [data-v="close"] span { display:none }
  #m4Viewer .v-tools { gap:1px }
  #m4Viewer .v-bar button { padding:6px }
  #m4Viewer .v-controls { gap:0 }
  #m4Viewer .v-fidelity [data-v="hd"] span { display:none }
}
@media(max-width:470px){
  #m4Viewer .v-count { display:none }
  #m4Viewer .v-bar { padding:0 12px; gap:2px }
  #m4Viewer .v-bar button { min-width:32px; padding:5px }
}
@media(max-height:720px){
  #m4Viewer .v-sheet {padding:14px 20px}
  #m4Viewer .v-selected {margin:8px 0;padding:7px}
  #m4Viewer .v-selected img {height:42px;width:62px}
  #m4Viewer .v-options {margin-top:8px;gap:6px}
  #m4Viewer .v-options button {min-height:35px;padding:6px 11px}
  #m4Viewer .v-details {margin-top:10px}
  #m4Viewer .v-decide {padding-top:10px;margin-top:11px}
  #m4Viewer .v-sheet .v-portrait {margin-top:5px}
  #m4Viewer .v-info { padding-top:12px }
  #m4Viewer .v-info label { margin-top:12px }
  #m4Viewer .v-info dl { gap:7px 15px; margin:14px 0 }
  #m4Viewer .v-info textarea { height:83px; margin:7px 0 }
}
@media(prefers-reduced-motion:reduce){
  #m4Viewer[open], #m4Viewer *, #m4Viewer *::before { animation:none!important; transition:none!important }
}
````

</details>

<details>
<summary><code>m3/ui/viewer.js</code></summary>

````javascript
/* Album lightbox. Hold temporary photo IDs for this window only. */
(() => {
'use strict';
const paths = {
  close:'M20 12H4m7-7-7 7 7 7',
  prev:'m15 5-7 7 7 7', next:'m9 5 7 7-7 7',
  favorite:'M12 21 3.7 12.8C-1 8 5.6.6 10.7 5.3L12 6.6l1.3-1.3C18.5.6 25 8 20.3 12.8Z',
  cover:'M3 6a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2Zm0 10 5-5 4 4 2-2 7 6M15 9a1.5 1.5 0 1 0 3 0 1.5 1.5 0 1 0-3 0',
  info:'M2.5 12a9.5 9.5 0 1 0 19 0 9.5 9.5 0 1 0-19 0ZM12 11v5.5M12 7.5v.3',
  classify:'M14 5l5 5M4 15 16.5 2.5a1.5 1.5 0 0 1 2 0l3 3a1.5 1.5 0 0 1 0 2L9 20l-6 1Z',
  remove:'M2.5 12a9.5 9.5 0 1 0 19 0 9.5 9.5 0 1 0-19 0ZM7.5 12h9',
  locate:'M19.5 10c0 5.7-7.5 12-7.5 12S4.5 15.7 4.5 10a7.5 7.5 0 1 1 15 0ZM9.2 10a2.8 2.8 0 1 0 5.6 0 2.8 2.8 0 1 0-5.6 0',
  full:'M3 9V4h5m8 0h5v5M3 15v5h5m8 0h5v-5',
  zoomOut:'M5 12h14', zoomIn:'M5 12h14M12 5v14',
  fit:'M4 10V5h5m6 0h5v5M4 14v5h5m6 0h5v-5M8 9h8v6H8Z',
  x:'M6 6l12 12m0-12L6 18',
  hd:'M3 7v10m7-10v10m-7-5h7m4-5h3a4 4 0 0 1 4 4v2a4 4 0 0 1-4 4h-3Z',
  done:'m4 12 5 5L20 6'
};
const glyph = name => '<svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round"><path d="'+paths[name]+'"/></svg>';
const btn = (action, label, icon=action, text='') =>
  '<button type="button" data-v="'+action+'" title="'+label+'" aria-label="'+label+'">'+
    (icon?glyph(icon):'')+(text?'<span>'+text+'</span>':'')+'</button>';
const place = p => [...new Set([p.province,p.city,p.area,p.spot].filter(Boolean))].join(' · ');
// Album membership cannot establish a capture date. Display manual dates at the original precision.
const confirmedStamp = p => {
  const parts=/^(\d{4})(?:-(\d{2})(?:-(\d{2})(?:T((?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d)?))?)?)?$/.exec(p.confirmedTime||'');
  if(!parts)return '';
  const [,y,m,d,clock]=parts;
  return y+'年'+(m?Number(m)+'月':'')+(d?Number(d)+'日':'')+(clock?' '+clock:'');
};
const stamp = p => {
  const manual=confirmedStamp(p);
  if(manual)return manual+' · 人工确认';
  if(!p.captureDay||(!p.taken&&p.timeStatus))return '拍摄时间未知';
  const hm = /[ T](\d{2}:\d{2}(?::\d{2})?)/.exec(p.taken||'');
  return p.captureDay.replaceAll('-','.') + (hm?'  '+hm[1]:'');
};
const memberships={
  auto:'按线索自动归册',assigned:'手动归入相册',pending:'待确认',separate:'单独保留',defer:'暂未确定'
};
const number = n => String(n).padStart(2,'0');
const progress = (index,total) => number(index+1)+' / '+number(total);
// The lightbox, cover gallery and detail page share themes. Overlay only confirmed light effects on manually selected subjects.
const topics=['峰峦奇境','江河湖海','旷野大地','城市万象','人文印记','草木生灵','光影旅途'];
const themes=[...topics,''];
const sections={
  人文印记:['古城古迹','文博展品','民俗风物'],草木生灵:['植物','动物'],
  光影旅途:['日出日落','天空云海','星空月色','奇幻光影']
};
const aliases={
  古城古迹:['古迹古镇','古镇人文'],文博展品:['博物馆展品'],
  民俗风物:['民俗文化','经幡','转经筒','经文石','烟花','焰火','打铁花','民俗火艺','民俗表演','火壶','火龙表演','火舞','舞龙舞狮'],
  植物:['花草植物'],动物:['野生动物'],奇幻光影:['彩虹']
};
function oldDetail(p,t){
  const detail=p.themeDetails?.[t]||(p.theme===t?p.themeDetail:'');
  return detail||'';
}
function canonical(t,p){
  if(t==='山川雪峰')return '峰峦奇境';
  if(t==='动植物')return '草木生灵';
  if(t==='城市人文'&&p){
    const detail=oldDetail(p,t);
    if(detail==='城市建筑')return '城市万象';
    const cultural=sections.人文印记.flatMap(name=>[name,...aliases[name]]);
    return [detail,...p.tags||[]].some(v=>cultural.includes(v))?'人文印记':'城市万象';
  }
  return t;
}
function subjects(p){
  const others=!p.themeManual&&Array.isArray(p.themes)?p.themes:[];
  const list=[p.theme,...others].map(t=>canonical(t,p)).filter(t=>topics.includes(t));
  const main=list.find(t=>t!=='光影旅途');
  const light=list.includes('光影旅途')||(p.themeManual&&main&&sections.光影旅途.includes(p.manualLight));
  return [main,light?'光影旅途':''].filter(Boolean);
}
function detailOf(p,t){
  const choices=sections[t];
  if(!choices)return '';
  const old=t==='人文印记'?'城市人文':t==='草木生灵'?'动植物':t;
  const detail=oldDetail(p,t)||oldDetail(p,old);
  if(p.themePending&&!detail)return '';
  for(const value of [detail,...p.tags||[]]){
    const name=choices.find(k=>k===value||aliases[k]?.includes(value));
    if(name)return name;
  }
  return '';
}
function searchTerms(p,ts){
  const labels=[];
  for(const t of ts){
    const detail=detailOf(p,t);
    labels.push(t,detail);
    if(detail==='民俗风物')labels.push('民俗文化');
    else if(detail!=='奇幻光影'&&aliases[detail])labels.push(...aliases[detail]);
    if(t==='峰峦奇境')labels.push('山川雪峰');
    if(t==='草木生灵')labels.push('动植物');
    if(t==='人文印记'||t==='城市万象')labels.push('城市人文');
    if(t==='城市万象')labels.push('城市建筑');
  }
  return labels;
}
function describeThemes(p){
  const labels=subjects(p).map(t=>{
    const detail=detailOf(p,t);
    return detail?t+'（'+detail+'）':t;
  });
  if(p.kind==='单人照')labels.push('山河与我');
  if(p.themePending)labels.push('题材待确认');
  return labels.join(' · ')||'暂无明确分类';
}
window.M4Subjects={topics,sections,canonical,subjects,detailOf,searchTerms};

function template(){
  return `
    <div class="v-shell">
      <div class="v-bar">
        ${btn('close','返回相册','close','返回相册')}
        <div class="v-name" id="m4Viewing"></div><span class="v-count"></span>
        <div class="v-tools">
          ${btn('favorite','收藏','favorite','收藏')}
          ${btn('classify','修改','classify','修改')}
          ${btn('cover','设为相册封面','cover','设为封面')}
          ${btn('locate','在地图查看','locate','地图')}
          ${btn('info','照片信息','info','信息')}
          ${btn('remove','不收录','remove','不收录')}
          ${btn('full','切换全屏 (F11)')}
        </div>
      </div>
      <div class="v-body">
        <div class="v-stage">
          <div class="v-pane" tabindex="0" aria-label="照片。方向键翻页，双击缩放，按 I 查看信息">
            <div class="v-frame"></div>
            <div class="v-caption" hidden></div>
            <div class="v-wait" role="status">正在载入</div>
            <div class="v-missing" hidden>预览暂不可用${btn('retry','重试',null,'重试')}</div>
          </div>
          ${btn('prev','上一张')}${btn('next','下一张')}
        </div>
        <section class="v-info" aria-label="照片信息" hidden>
          <div class="v-info-header">照片信息 ${btn('hide','收起照片信息','x')}</div>
          <dl></dl>
          ${btn('pinCover','设为图钉封面','cover','设为图钉封面')}
          <label for="m4Note">照片备注</label>
          <textarea id="m4Note" rows="4" maxlength="500" placeholder="记下当时的故事…" spellcheck="false"></textarea>
          <div class="v-note-row"><span></span>${btn('saveNote','保存备注',null,'保存备注')}</div>
        </section>
      </div>
      <div class="v-foot">
        <div class="v-detail"><strong></strong><span></span></div>
        <div class="v-controls">
          ${btn('zoomOut','缩小')}
          <span class="v-zoom"></span>${btn('zoomIn','放大')}${btn('fit','适应屏幕')}
        </div>
        <div class="v-fidelity"><span class="v-quality"></span>${btn('hd','加载高清原片预览','hd','高清预览')}</div>
      </div>
    </div>
    <div class="v-prompt" role="alertdialog" aria-modal="true" aria-label="备注尚未保存" hidden>
      <div><strong>照片备注尚未保存</strong><p>离开前要保存这次修改吗？</p>
        <div>${btn('keep','继续编辑',null,'继续编辑')}${btn('discard','放弃修改',null,'放弃修改')}${btn('saveLeave','保存并继续',null,'保存并继续')}</div>
      </div>
    </div>
    <section class="v-task" role="dialog" aria-modal="true" aria-labelledby="vClassifyTitle" hidden>
      <div class="v-sheet v-classify">
        <h2 id="vClassifyTitle">修改照片</h2>
        <div class="v-selected"></div>
        <div class="v-fields" role="group" aria-label="选择修改项目">
          <button type="button" data-field="theme">图鉴题材</button>
          <button type="button" data-field="choice">照片类型</button>
          <button type="button" data-field="time">拍摄时间</button>
          <button type="button" data-field="place">拍摄地点</button>
        </div>
        <div class="v-themePanel">
        <p class="v-current"></p>
        <p class="v-scope">手动改选会替换当前题材。烟花、打铁花请选「人文印记」下的「民俗风物」。</p>
        <div class="v-options" role="group" aria-label="选择风景主类">
          ${themes.map(t=>'<button data-theme="'+t+'" type="button">'+(t||'恢复自动')+glyph('done')+'</button>').join('')}
        </div>
        <div class="v-details" hidden>
          <div id="vDetailLabel">选择二级分类</div>
          <div class="v-options" role="group" aria-labelledby="vDetailLabel"></div>
        </div>
        <p class="v-portrait" hidden>单人照仍会出现在「山河与我」中。</p>
        </div>
        <div class="v-form" hidden></div>
        <div class="v-error" role="alert" hidden></div>
        <div class="v-decide">${btn('cancelClassify','取消',null,'取消')}${btn('confirmClassify','保存分类',null,'保存分类')}</div>
      </div>
    </section>
    <div class="v-message" role="status" hidden></div>`;
}

function open(opts){
  if(!opts?.photos?.length||document.getElementById('m4Viewer'))return;
  const photos=opts.photos.slice();
  let index=Math.max(0, photos.findIndex(p=>p.id===opts.id)), cover=opts.cover;
  let ticket=0, pending=false, loaded=false;
  let scale=1, x=0, y=0, drag, activeImage;
  let toastTimer, idleTimer, warmTimer, hdTimer, flipTimer, requested=null, task=null;
  const cache=new Map();
  const dialog=document.createElement('dialog');
  dialog.id='m4Viewer';
  dialog.setAttribute('aria-labelledby','m4Viewing');
  dialog.innerHTML=template();
  const el=s=>dialog.querySelector(s), button=name=>el('[data-v="'+name+'"]');
  const pane=el('.v-pane'), note=el('textarea'), info=el('.v-info'), shell=el('.v-shell');
  const current=()=>photos[index];
  const dirty=()=>note.value!==(current().note||'').replace(/\r\n?/g,'\n');
  const focusStage=()=>pane.focus({preventScroll:true});
  const visible=(item,on)=>item.hidden=!on;
  const setText=(selector,value)=>el(selector).textContent=value;
  function toggle(name,on,label,text,icon){
    const b=button(name);
    if(on!==null)b.setAttribute('aria-pressed',String(on));
    if(label){b.title=label;b.setAttribute('aria-label',label);}
    if(text)b.querySelector('span').textContent=text;
    if(icon)b.querySelector('svg').outerHTML=glyph(icon);
  }
  function tell(text){
    clearTimeout(toastTimer);
    setText('.v-message',text);
    visible(el('.v-message'),!!text);
    if(text)toastTimer=setTimeout(()=>visible(el('.v-message'),false),2900);
  }
  function refreshActions(){
    const p=current(), isCover=cover===p.id;
    const canEdit=!p.locationOnly;
    visible(button('classify'),canEdit&&!!opts.classify);
    visible(button('remove'),canEdit&&!!opts.remove);
    visible(button('favorite'),canEdit&&!!opts.save);
    visible(button('cover'),canEdit&&opts.canCover&&!!opts.setCover);
    visible(note,canEdit&&!!opts.save);
    visible(el('.v-info label'),!note.hidden);
    visible(el('.v-note-row'),!note.hidden);
    toggle('favorite',!!p.favorite,p.favorite?'取消收藏':'收藏',p.favorite?'已收藏':'收藏');
    const target=opts.coverName;
    toggle('cover',isCover,isCover?'恢复自动封面':'设为'+(target||'相册封面'),isCover?'已设封面':'设为'+(target||'封面'),isCover?'done':'cover');
    const pin=!!(p.key&&opts.pinCover&&opts.pinSelected?.(p));
    visible(button('pinCover'),!!(canEdit&&p.key&&opts.pinCover));
    const pinText=pin?'恢复自动图钉封面':'设为图钉封面';
    toggle('pinCover',pin,pinText,pinText,pin?'done':'cover');
  }
  function refreshNote(){
    setText('.v-note-row span',note.value.length+' / 500');
    button('saveNote').disabled=!dirty()||pending;
  }
  function describe(p){
    const where=place(p);
    const caption=opts.caption?.(p)||'';
    setText('.v-caption',caption);visible(el('.v-caption'),!!caption);
    setText('.v-detail strong',where||opts.title||'旅行相册');
    setText('.v-detail span',stamp(p));
    const list=el('dl');
    list.replaceChildren();
    for(const [k,v] of [['地点',where||'待确认'],['拍摄时间',stamp(p)],
      ['时间来源',!confirmedStamp(p)&&p.taken&&p.captureDay?(p.linkedTime?'网盘同图原片':'原始拍摄记录'):''],
      ['定位来源',p.linkedGPS?'网盘同图原片':''],
      ['相册归属',memberships[p.timeStatus]],['拍摄设备',p.device],
      ['海拔',Number.isFinite(p.alt)?Math.round(p.alt).toLocaleString('zh-CN')+' 米':''],
      ['附近水域',p.scenePlace],
      ['风景图鉴',p.locationOnly?'':describeThemes(p)],
      ['分类依据',p.themeManual?'手动指定':p.themeReason?.replaceAll('山川雪峰','峰峦奇境').replaceAll('城市人文',canonical('城市人文',p))],
      ['画面标签',(p.tags||[]).filter(t=>t!=='山河与我').map(t=>canonical(t,p)).join(' · ')],
      ['类别',p.group?'合照':p.kind],['行程',p.tripName]]){
      if(!v)continue;
      const key=document.createElement('dt'), value=document.createElement('dd');
      key.textContent=k;value.textContent=v;list.append(key,value);
    }
    note.value=p.note||'';
    refreshNote();
    info.scrollTop=0;
    refreshActions();
    button('locate').disabled=!opts.canLocate?.(p);
    button('locate').title=button('locate').disabled?'暂无可用地图位置':'在地图查看';
  }
  async function persist(patch,asCover=false){
    if(pending)return false;
    const p=current();
    pending=true;reveal();
    note.readOnly=true;
    shell.setAttribute('aria-busy','true');refreshNote();
    try{
      if(asCover==='pin'){
        await opts.pinCover(p);
        tell(opts.pinSelected?.(p)?'已设为图钉封面':'已恢复自动图钉封面');
      }else if(asCover==='album'){
        const next=cover===p.id?null:p.id;
        await opts.setCover(next);
        cover=next;
        tell(next===null?'已恢复自动封面':'已设为相册封面');
      }else{
        await opts.save(p.id,patch);
        Object.assign(p,patch);
        if('note' in patch)tell('照片备注已保存');
      }
      refreshActions();
      return true;
    }catch{
      tell('保存失败，请稍后重试');
      return false;
    }finally{
      pending=false;note.readOnly=false;
      shell.removeAttribute('aria-busy');refreshNote();
    }
  }
  function request(action){
    if(pending){tell('正在保存，请稍候');return;}
    if(!dirty()){action();return;}
    reveal();
    requested=action;
    visible(el('.v-prompt'),true);
    shell.inert=true;
    button('keep').focus();
  }
  async function resolvePrompt(decision){
    if(!requested||pending)return;
    if(decision==='saveLeave'&&!await persist({note:note.value}))return;
    const next=requested;
    requested=null;
    if(decision==='discard'){note.value=current().note||'';refreshNote();}
    shell.inert=false;
    visible(el('.v-prompt'),false);
    if(decision==='keep'){
      showInfo(true);note.focus();
    }else{
      focusStage();
      next();
    }
  }

  // Remove only loaded selections and preserve the existing safeguards for unsaved notes.
  async function excludePhoto(){
    const p=current(),b=button('remove');
    if(task||pending||!loaded||p.locationOnly||!opts.remove)return;
    pending=true;b.disabled=true;note.readOnly=true;
    shell.setAttribute('aria-busy','true');
    try{
      await opts.remove(p);
    }catch(err){
      tell(err?.message||'未能设为不收录，请稍后重试');
      return;
    }finally{
      pending=false;b.disabled=false;note.readOnly=false;
      shell.removeAttribute('aria-busy');
    }
    dialog.close();dispose(true);
  }

  // Submit one field per edit. Late read responses cannot change the current field.
  const fields={theme:'题材',choice:'类型',time:'时间',place:'地点'};
  function showPanel(field){
    if(!task||pending||!Object.hasOwn(fields,field)||task.field===field)return;
    const editor=task,form=el('.v-form'),isTheme=field==='theme';
    const ticket=++task.request;
    task.field=field;task.read=null;
    for(const b of el('.v-fields').children)b.setAttribute('aria-pressed',String(b.dataset.field===field));
    visible(el('.v-themePanel'),isTheme);visible(form,!isTheme);visible(el('.v-error'),false);
    const save=button('confirmClassify');
    toggle('confirmClassify',null,'保存'+fields[field],'保存'+fields[field]);
    save.disabled=!canClassify();
    if(isTheme)return;
    form.textContent='正在读取照片信息…';
    const active=()=>task===editor&&task.request===ticket;
    opts.editor(task.p,field).then(data=>{
      if(!active())return;
      task.token=data.token;
      const update=()=>{if(active()){save.disabled=!canClassify();visible(el('.v-error'),false);}};
      form.oninput=form.onchange=update;
      if(field==='choice'){
        form.innerHTML='<p>选择这张照片的类型，原图鉴题材保留。</p><div class="v-options">'+
          (source.friend?[['me','单人照'],['group','合照'],['nature','风景照']]:[['me','单人照'],['nature','风景照']]).map(([id,name])=>'<button type="button" data-kind="'+id+'">'+name+glyph('done')+'</button>').join('')+'</div>';
        const initial=data.kind==='合照'?'group':data.kind==='单人照'?'me':'nature';
        let kind=initial;
        const paint=()=>{for(const b of form.querySelectorAll('[data-kind]'))b.setAttribute('aria-pressed',String(kind===b.dataset.kind));};
        for(const b of form.querySelectorAll('[data-kind]'))b.onclick=()=>{if(active()&&!pending){kind=b.dataset.kind;paint();update();}};
        paint();task.read=()=>kind===initial?null:kind;
      }else if(field==='time'){
        form.innerHTML='<div class="v-pair"><label>拍摄日期<input name="date" maxlength="10" placeholder="年 或 年-月-日" autocomplete="off"></label>'+
          '<label>拍摄时刻（选填）<input name="clock" maxlength="8" placeholder="时:分 或 时:分:秒" autocomplete="off"></label></div>'+
          '<p class="v-scope">只知道年份或年月时可填 2016 或 2016-05，时刻留空。仅校正软件记录，原片不变。</p>'+
          '<label class="v-revert"><input type="checkbox"><span></span></label>';
        const [day,clock,reset]=form.querySelectorAll('input');
        const match=/^(\d{4}(?:-\d\d(?:-\d\d)?)?)(?:[T ](\d\d:\d\d(?::\d\d)?))?/.exec(data.confirmedTime||data.taken||'');
        day.value=match?.[1]||'';clock.value=match?.[2]||'';
        const read=()=>day.value.trim()+(clock.value.trim()?'T'+clock.value.trim():'');
        const initial=read();
        visible(reset.parentElement,!!(data.timeOverride||data.confirmedTime));
        const prev=data.timeOverride?data.previousTime:data.taken;
        setText('.v-revert span',prev?'恢复校正前时间 '+prev.replace('T',' '):'撤销手动时间，恢复待确认');
        reset.onchange=()=>{day.disabled=clock.disabled=reset.checked;update();};
        task.read=()=>reset.checked?{mode:'reset'}:read()&&read()!==initial?{mode:'confirm',value:read()}:null;
      }else{
        form.innerHTML='<div class="v-pair"><label>省级行政区<select name="province"></select></label><label>城市<select name="city"></select></label>'+
          '<label>区县（选填）<input name="area" maxlength="120"></label><label>具体地点（选填）<input name="spot" maxlength="120"></label></div>'+
          '<p class="v-scope">同城尽量保留原片 GPS。跨城修改会隐藏与新地点冲突的坐标，原片不变。</p>';
        const [province,city,area,spot]=form.querySelectorAll('select,input'),catalog=data.provinces;
        function fill(select,items,value,empty){
          select.replaceChildren(new Option(empty,''),...items.map(t=>new Option(t,t)));
          select.value=items.includes(value)?value:'';
        }
        fill(province,Object.keys(catalog),task.p.province,'请选择');
        const cities=name=>fill(city,catalog[province.value]||[],name,'仅确定省份');
        cities(task.p.city);area.value=task.p.area||'';spot.value=task.p.spot||'';
        province.onchange=()=>{cities('');area.value=spot.value='';update();};
        city.onchange=()=>{area.value=spot.value='';update();};
        const read=()=>({province:province.value,city:city.value,area:area.value.trim(),spot:spot.value.trim()});
        const initial=JSON.stringify(read());
        task.read=()=>province.value&&JSON.stringify(read())!==initial?read():null;
      }
      update();
    }).catch(err=>{
      if(!active())return;
      form.textContent='';setText('.v-error',err?.message||'读取失败，请重新打开照片。');visible(el('.v-error'),true);
    });
  }
  function canClassify(){
    if(!task||pending)return false;
    if(task.field!=='theme')return !!task.read?.();
    const {theme,detail,original,originalDetail}=task;
    return themes.includes(theme)&&(!sections[theme]||sections[theme].includes(detail))&&
      (theme!==original||detail!==originalDetail||(!theme&&task.p.themeManual));
  }
  function pickDetail(detail){
    if(!task||detail&&!sections[task.theme]?.includes(detail))return;
    task.detail=detail;
    for(const b of el('.v-details').querySelectorAll('button'))
      b.setAttribute('aria-pressed',String(b.dataset.detail===detail));
    button('confirmClassify').disabled=!canClassify();
    visible(el('.v-error'),false);
  }
  function pickTheme(theme){
    if(!task||!themes.includes(theme))return;
    if(task.theme===theme)return;
    task.theme=theme;
    for(const b of el('.v-options').querySelectorAll('button'))
      b.setAttribute('aria-pressed',String(b.dataset.theme===theme));
    const items=sections[theme]||[];
    visible(el('.v-details'),!!items.length);
    el('.v-details .v-options').innerHTML=items.map(name=>
      '<button type="button" data-detail="'+name+'">'+name+glyph('done')+'</button>').join('');
    pickDetail(theme===task.original?task.originalDetail:'');
  }
  function openTask(){
    const p=current();
    if(task||pending||p.locationOnly||!opts.classify)return;
    const sheet=el('.v-classify');
    const label=sheet.querySelector('.v-selected');
    label.replaceChildren();
    if(activeImage){
      const preview=activeImage.cloneNode();
      preview.alt='';preview.removeAttribute('style');label.append(preview);
    }
    const caption=document.createElement('div'),title=document.createElement('strong'),stampLine=document.createElement('span');
    title.textContent=place(p)||opts.title||'旅行照片';
    stampLine.textContent=stamp(p);
    caption.append(title,stampLine);label.append(caption);
    const primary=canonical(p.theme,p);
    const original=p.themeManual&&topics.includes(primary)?primary:'';
    task={p,sheet,request:0,original,originalDetail:original?detailOf(p,original):''};
    visible(el('.v-fields'),!!opts.editor);
    showPanel('theme');
    visible(sheet.querySelector('.v-error'),false);
    setText('.v-current',(p.themeManual?'手动指定':'自动分类')+' · '+describeThemes(p));
    el('.v-portrait').textContent=(p.group?'合照':'单人照')+'仍会出现在「山河与我」中。';
    visible(el('.v-portrait'),p.kind==='单人照');
    pickTheme(original);
    tell('');reveal();
    shell.inert=true;visible(sheet.parentElement,true);
    el('.v-options button[aria-pressed="true"]').focus();
  }
  function closeTask(){
    if(!task||pending)return;
    const {sheet}=task;
    sheet.querySelector('.v-selected').replaceChildren();
    const form=el('.v-form');form.replaceChildren();form.oninput=form.onchange=null;
    visible(sheet.parentElement,false);
    task=null;shell.inert=false;
    button('classify').focus({preventScroll:true});reveal();
  }
  async function submitTask(){
    if(!canClassify()||task.p!==current())return;
    const {p,sheet,theme,detail,field,token}=task;
    const edit=field==='theme'?null:{field,token,value:task.read()};
    const confirm=button('confirmClassify'),error=sheet.querySelector('.v-error');
    const text=confirm.querySelector('span'),previous=text.textContent;
    visible(error,false);
    pending=true;sheet.setAttribute('aria-busy','true');
    confirm.disabled=true;text.textContent='正在保存…';
    try{
      const updated=await opts.classify(p,theme,detail,edit);
      photos[index]=updated;
      describe(updated);
    }catch(err){
      error.textContent=err?.message||'保存失败，请稍后重试';
      visible(error,true);
      button('cancelClassify').focus();
      return;
    }finally{
      pending=false;sheet.removeAttribute('aria-busy');
      confirm.disabled=false;text.textContent=previous;
    }
    closeTask();
    tell(edit?fields[field]+'已更新':theme?'已归入「'+[theme,detail].filter(Boolean).join(' · ')+'」':'已恢复自动分类');
  }

  // Fit the whole photo at 1x. Compute drag limits from visible image dimensions, excluding padding.
  function transform(){
    const w=pane.clientWidth, h=pane.clientHeight;
    if(activeImage&&w&&h){
      const iw=activeImage.naturalWidth, ih=activeImage.naturalHeight;
      const ratio=Math.min(w/iw,h/ih)*scale;
      const limitX=Math.max(0,(iw*ratio-w)/2), limitY=Math.max(0,(ih*ratio-h)/2);
      x=Math.min(limitX,Math.max(-limitX,x)); y=Math.min(limitY,Math.max(-limitY,y));
      activeImage.style.transform='translate('+x+'px,'+y+'px) scale('+scale+')';
    }
    pane.classList.toggle('v-large',scale>1);
    setText('.v-zoom',scale.toFixed(1)+'×');
    if((scale<=1&&document.activeElement===button('zoomOut'))||(scale>=6&&document.activeElement===button('zoomIn')))focusStage();
    button('zoomOut').disabled=scale<=1||!loaded;
    button('zoomIn').disabled=scale>=6||!loaded;
  }
  function reset(){
    clearTimeout(hdTimer);
    scale=1;x=y=0;drag=null;
    pane.classList.remove('v-drag');
    transform();
  }
  function zoom(factor,u=0,v=0){
    if(!loaded||requested||task)return;
    reveal();
    const next=Math.min(6,Math.max(1,scale*factor));
    x=u-(u-x)*next/scale;y=v-(v-y)*next/scale;
    scale=next;transform();
    // Upgrade only the active photo after motion stops. Avoid reading originals on every wheel event.
    clearTimeout(hdTimer);
    if(scale>=1.4&&!button('hd').disabled){
      hdTimer=setTimeout(()=>{if(dialog.open&&loaded&&scale>=1.4&&!task&&!requested&&!button('hd').disabled)load(true);},360);
    }
  }
  function zoomHere(e,factor){
    const rect=pane.getBoundingClientRect();
    zoom(factor,e.clientX-rect.left-rect.width/2,e.clientY-rect.top-rect.height/2);
  }
  pane.onwheel=e=>{
    e.preventDefault();e.stopPropagation();
    const pixels=e.deltaY*(e.deltaMode===1?32:e.deltaMode===2?pane.clientHeight:1);
    if(pixels)zoomHere(e,Math.exp(-Math.max(-170,Math.min(170,pixels))*.0016));
  };
  pane.ondblclick=e=>{
    if(!e.target.closest('button'))zoomHere(e,scale>1?1/scale:2);
  };
  pane.onpointerdown=e=>{
    if(e.button!==0||!e.isPrimary||e.target.closest('button'))return;
    focusStage();
    if(scale===1&&e.pointerType==='mouse')return;
    pane.setPointerCapture(e.pointerId);
    drag={id:e.pointerId,u:e.clientX,v:e.clientY,x,y};
    pane.classList.add('v-drag');
  };
  pane.onpointermove=e=>{
    if(scale<=1||e.pointerId!==drag?.id)return;
    x=drag.x+e.clientX-drag.u;y=drag.y+e.clientY-drag.v;
    transform();
  };
  pane.onlostpointercapture=pane.onpointercancel=()=>{drag=null;pane.classList.remove('v-drag');};
  pane.onpointerup=e=>{
    if(e.pointerId!==drag?.id)return;
    const dx=e.clientX-drag.u,dy=e.clientY-drag.v;
    drag=null;
    if(scale===1&&Math.abs(dx)>60&&Math.abs(dx)>Math.abs(dy)*1.5)advance(dx<0?1:-1);
  };
  const sizeObserver=new ResizeObserver(transform);
  sizeObserver.observe(pane);

  // Cache ordinary previews for the current photo and its two neighbors only while open. Decode neighbors serially at preview resolution.
  async function fetchImage(p,full){
    const result=await opts.preview(p.id,full);
    if(!dialog.open)return {};
    if(!result?.image||!/^data:image\/(jpeg|png|webp);base64,/i.test(result.image))throw Error();
    const img=new Image();
    img.alt=place(p)||'旅行照片';img.draggable=false;img.src=result.image;
    await img.decode();
    return {img,quality:result.quality||'预览'};
  }
  function preview(p){
    if(!cache.has(p.id)){
      const work=fetchImage(p,false);
      cache.set(p.id,work);
      work.catch(()=>{if(cache.get(p.id)===work)cache.delete(p.id);});
    }
    return cache.get(p.id);
  }
  const neighbors=()=>[photos[(index+1)%photos.length],photos[(index+photos.length-1)%photos.length]];
  function trimCache(){
    const near=neighbors();
    const allowed=new Set([current().id,...near.map(p=>p.id)]);
    for(const key of cache.keys())if(!allowed.has(key))cache.delete(key);
  }
  function warm(){
    clearTimeout(warmTimer);
    const origin=index,near=neighbors();
    warmTimer=setTimeout(async()=>{
      for(const p of near){
        if(!dialog.open||index!==origin||!loaded)return;
        if(!cache.has(p.id))try{await preview(p);}catch{} // Retry when the photo becomes active.
      }
    },150);
  }
  async function load(full=false){
    const token=++ticket,p=current();
    clearTimeout(hdTimer);
    const valid=()=>dialog.open&&token===ticket;
    if(document.activeElement===button('hd'))focusStage();
    button('hd').disabled=true;
    setText('.v-quality',full?'正在校验原片…':'正在载入…');
    visible(el('.v-missing'),false);
    visible(el('.v-wait'),!loaded);
    try{
      const {img,quality}=await (full?fetchImage(p,true):preview(p));
      if(!valid())return;
      activeImage=img;loaded=true;
      button('remove').disabled=false;
      el('.v-frame').replaceChildren(img);
      setText('.v-quality',quality);
      const hd=quality==='原片预览';
      if(full&&!hd)tell('原片暂不可用，已显示'+quality);
      button('hd').disabled=hd;
      transform();
      if(!full)warm();
    }catch{
      if(!valid())return;
      if(!loaded){
        el('.v-frame').replaceChildren();
        reveal();
        visible(el('.v-missing'),true);
      }else tell('无法打开原片，已保留当前预览');
      setText('.v-quality',loaded?'普通预览':'');
      button('hd').disabled=false;
    }finally{
      if(valid()){
        visible(el('.v-wait'),false);
        shell.removeAttribute('data-switching');
        el('.v-tools').inert=false;
        info.inert=false;
      }
    }
  }
  function draw(){
    const racing=ticket>0&&!loaded;
    ++ticket;
    const p=current();
    clearTimeout(warmTimer);clearTimeout(flipTimer);trimCache();
    activeImage=null;loaded=false;
    button('remove').disabled=true;
    // Keep the previous frame until decoding finishes. Temporarily block edits to avoid changing the wrong photo.
    if(el('.v-frame').firstChild){
      shell.dataset.switching='';
      el('.v-tools').inert=true;info.inert=true;
    }
    visible(el('.v-missing'),false);visible(el('.v-wait'),true);
    setText('.v-count',progress(index,photos.length));
    setText('.v-quality','正在载入…');
    button('hd').disabled=true;
    reset();describe(p);
    // Show the first photo and prefetched neighbors immediately. If the user flips through photos faster than they load,
    // send only the final ID to the host so decoding skips intermediate photos.
    if(racing&&!cache.has(p.id))flipTimer=setTimeout(()=>load(),45);
    else load();
  }
  function advance(delta){
    if(task||pending||requested)return;
    if(photos.length<2)return;
    request(()=>{
      reveal();tell('');focusStage();
      index=(index+delta+photos.length)%photos.length;draw();
    });
  }

  function showInfo(on){
    if(on)reveal();
    visible(info,on);
    toggle('info',on);
    if(!on&&info.contains(document.activeElement))button('info').focus();
  }
  function reveal(){
    clearTimeout(idleTimer);
    dialog.classList.remove('v-quiet');
    idleTimer=setTimeout(()=>{
      if(!pending&&!requested&&!task&&info.hidden&&loaded&&dialog.open&&
         !dialog.querySelector('button:focus-visible, button:hover')&&document.hasFocus())
        dialog.classList.add('v-quiet');
    },2600);
  }

  // Suppress map and gallery shortcuts while the lightbox is open. Handle unsaved notes before exit.
  function beforeUnload(e){
    if(dirty()||pending){e.preventDefault();e.returnValue='';}
  }
  function dispose(removed=false){
    ++ticket;
    clearTimeout(warmTimer);clearTimeout(flipTimer);clearTimeout(hdTimer);clearTimeout(toastTimer);clearTimeout(idleTimer);
    cache.clear();
    sizeObserver.disconnect();
    window.removeEventListener('beforeunload',beforeUnload);
    dialog.remove();
    if(removed)opts.onClose?.({removed:true});
    else opts.onClose?.();
  }
  function leave(locate=false){
    request(()=>{
      const p=current();
      dialog.close();
      dispose();
      if(locate)opts.locate?.(p);
    });
  }
  function escape(){
    if(task)closeTask();
    else if(requested)resolvePrompt('keep');
    else leave();
  }
  function fullscreen(){
    try{Promise.resolve(opts.full()).catch(()=>tell('暂时无法切换全屏'));}
    catch{tell('暂时无法切换全屏');}
  }
  const actions={
    close:()=>leave(), locate:()=>leave(true), full:fullscreen,
    prev:()=>advance(-1), next:()=>advance(1),
    info:()=>showInfo(info.hidden), hide:()=>showInfo(false),
    classify:()=>request(openTask),remove:()=>request(excludePhoto),
    favorite:()=>persist({favorite:!current().favorite}),
    cover:()=>persist(null,'album'),pinCover:()=>persist(null,'pin'),
    saveNote:()=>persist({note:note.value}),
    zoomIn:()=>zoom(1.4),zoomOut:()=>zoom(1/1.4),fit:reset,
    retry:()=>load(),hd:()=>{reveal();load(true);}
  };
  dialog.onclick=e=>{
    e.stopPropagation();
    const b=e.target.closest('button');
    if(!b||b.disabled||pending)return;
    if(task){
      if(!task.sheet.contains(b))return;
      if('field' in b.dataset)showPanel(b.dataset.field);
      else if('theme' in b.dataset)pickTheme(b.dataset.theme);
      else if('detail' in b.dataset)pickDetail(b.dataset.detail);
      else if(b.dataset.v==='cancelClassify')closeTask();
      else if(b.dataset.v==='confirmClassify')submitTask();
      return;
    }
    if(requested){resolvePrompt(b.dataset.v);return;}
    actions[b.dataset.v]?.(b);
  };
  dialog.onpointermove=reveal;
  dialog.onfocusin=reveal;
  dialog.oncancel=e=>{e.preventDefault();escape();};
  dialog.onkeydown=e=>{
    e.stopPropagation();
    if(e.isComposing)return;
    if(e.key==='Escape'){
      e.preventDefault();
      if(!e.repeat)escape();
      return;
    }
    if(requested||task){
      if(e.repeat&&(e.key==='Enter'||e.key===' '))e.preventDefault();
      return;
    }
    if(e.target===note){
      if(e.ctrlKey&&e.key==='Enter'){e.preventDefault();button('saveNote').click();}
      return;
    }
    if(e.ctrlKey||e.altKey||e.metaKey)return;
    reveal();
    switch(e.key){
      case 'ArrowLeft':advance(-1);break;
      case 'ArrowRight':advance(1);break;
      case 'F11':if(!e.repeat)fullscreen();break;
      case '+':case '=':zoom(1.4);break;
      case '-':zoom(1/1.4);break;
      case '0':reset();break;
      case 'i':case 'I':if(!e.repeat)showInfo(info.hidden);break;
      default:return;
    }
    e.preventDefault();
  };
  note.oninput=refreshNote;
  if(opts.backLabel)toggle('close',null,opts.backLabel,opts.backLabel);
  visible(button('full'),!!opts.full);
  visible(button('locate'),!!opts.locate);
  visible(button('prev'),photos.length>1);visible(button('next'),photos.length>1);
  setText('.v-name',opts.title||'旅行相册');
  window.addEventListener('beforeunload',beforeUnload);
  document.body.append(dialog);
  dialog.showModal();focusStage();
  showInfo(false);
  draw();
  reveal();
}

window.M4Viewer={open};
})();
````

</details>
