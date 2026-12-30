# Place and review interfaces · 行程与复核界面

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m2/ui/app.js</code></summary>

````javascript
/* Local trips and places. Display only data and thumbnails supplied by the host. */
(() => {
'use strict';
const $=id=>document.getElementById(id);
const paths={
 photo:'M5 4h14q2 0 2 2v12q0 2-2 2H5q-2 0-2-2V6q0-2 2-2ZM3 17l6-6 5 5 3-3 4 4M15 8.5a1.5 1.5 0 1 0 3 0 1.5 1.5 0 1 0-3 0',
 sparkle:'m10 4 2.4 6.6 6.6 2.4-6.6 2.4L10 22l-2.4-6.6L1 13l6.6-2.4ZM18 2v6m-3-3h6',
 star:'m12 2 3.2 6.5 7.2 1-5.2 5.1 1.2 7.1-6.4-3.4-6.4 3.4 1.2-7.1-5.2-5.1 7.2-1Z',
 search:'M4 10a6.7 6.7 0 1 0 13.4 0A6.7 6.7 0 1 0 4 10Zm11.4 4.8 5.5 5.5',
 lock:'M6 10h12q1 0 1 1v9q0 1-1 1H6q-1 0-1-1v-9q0-1 1-1ZM8 10V7a4 4 0 0 1 8 0v3m-4 4v3',
 check:'m5 12 4.5 4.5L19 7',
 left:'m15 5-7 7 7 7',right:'m9 5 7 7-7 7',
 minus:'M5 12h14',plus:'M5 12h14M12 5v14',x:'m5 5 14 14M5 19 19 5',
 scan:'M5 8a8 8 0 0 1 15 2l-1-6m1 6h-6m5 6a8 8 0 0 1-15-2l1 6m-1-6h6',
 pin:'M12 22s8-8.6 8-13a8 8 0 0 0-16 0c0 4.4 8 13 8 13Zm0-16a3 3 0 1 1 0 6 3 3 0 0 1 0-6',
 case:'M4 7h16q2 0 2 2v9q0 2-2 2H4q-2 0-2-2V9q0-2 2-2ZM9 7V4h6v3M7 7v13M17 7v13',
 chart:'M3 3v18h18M8 16v-5m5 5V5m5 11V8',
 book:'M5 3h14v18H5a2 2 0 0 1-2-2V5q0-2 2-2ZM3 19q0-2 2-2h14M9 8h6M9 12h4',
 archive:'M3 4h18v5H3ZM5 9v11h14V9m-9 4h4'
};
const icon=name=>'<svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><path d="'+paths[name]+'"/></svg>';
const clean=x=>String(x??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const imageURL=s=>typeof s==='string'&&/^data:image\/(?:jpeg|jpg|png|webp|avif);base64,/i.test(s)?s:'';

const names={suggestions:'待确认行程',trips:'我的行程',places:'地点审核',stats:'重游统计',history:'历史线索'};
const filters={all:'全部照片',picks:'精选照片',unassigned:'未编入行程的精选',loose:'缺少时间或地点的精选',unknown:'缺少地点',inferred:'推断地点',gps:'有原始 GPS',manual:'人工确认'};
const albumsPerPage=13;
let albumState=null,tripYear='',mapRequest='',initialRoute=true;
const pageSize=36;
let data=null,view='suggestions',tripId='',placeView='all',tripFilter='',page=1,total=0,photos=[],selected=new Set();
let active=null,writeLock=false,loading=false,version=0,overviewKey=0,photoKey=0,searchTimer,toastTimer;
const toastNode=$('toast');
const query=()=>$('search').value.trim();
const modal=()=>[...document.querySelectorAll('dialog[open]')].at(-1);
const saved=id=>data.trips.find(t=>t.id===id);
const current=()=>saved(tripId)||data.suggestions.find(t=>t.id===tripId);
const eligible=p=>['风景照','单人照'].includes(p.label);
const route=t=>[...new Set([t.province,t.city,t.area,t.spot].filter(Boolean))].join(' · ');
const date=t=>t.visitLabel||'时间未知';
const visitYears=t=>t.visitYears?.length?t.visitYears:['unknown'];
const photoTime=p=>(p.captureDay??p.taken)?String(p.taken).replace('T',' '):'拍摄时间未知';
const tag=(s,cls='')=>'<span class="tag '+cls+'">'+clean(s)+'</span>';
const options=(items,value)=>items.map(([v,s])=>'<option value="'+clean(v)+'"'+(v===value?' selected':'')+'>'+clean(s)+'</option>').join('');
const image=(url,alt='')=>imageURL(url)?'<img src="'+clean(url)+'" alt="'+clean(alt)+'" loading="lazy" draggable="false">':$('mountains').innerHTML;
const match=(...words)=>!query()||words.join(' ').toLowerCase().includes(query().toLowerCase());
function notify(msg,bad=false){
 const toast=toastNode;(modal()||document.body).append(toast);
 toast.textContent=msg;toast.classList.toggle('bad',bad);toast.hidden=false;
 clearTimeout(toastTimer);toastTimer=setTimeout(()=>toast.hidden=true,bad?6500:3500);
}
async function api(action,payload={}){
 const r=await window.pywebview.api.call(action,payload);
 if(!r?.ok)throw Error(r?.error||'操作未完成，请稍后再试。');
 return r;
}
function notice(text){
 $('notice').textContent=text||'';$('notice').hidden=!text;
}
function overview(s){
 data=s;
 notice(s.notice);
 for(const key of ['suggestions','trips','history'])$(key+'Count').textContent=s[key].length;
 $('summary').innerHTML='<strong>'+Number(s.counts.picks)+'</strong> 张精选照片<br>'+Number(s.counts.all)+' 张风景与单人照';
}
function queueCandidate(id){
 mapRequest=id;
 $('mapRequest').hidden=!id;
}
window.hasUnsavedJourneyChanges=()=>!!(writeLock||selected.size||$('sheet').querySelector('form[data-dirty=true]')&&$('sheet').open);
window.openJourneyCandidate=id=>{
 if(typeof id!=='string'||!id||id.length>160)return false;
 if(!data||writeLock||modal()||selected.size){
  queueCandidate(id);
  return true;
 }
 queueCandidate('');
 if(data.suggestions.some(t=>t.id===id)){
  go('suggestions',id);
  return true;
 }
 // Library sync can regroup trips. Match the exact ID even if a similar trip is available.  地图的分组可能在照片库同步后发生变化。仅按标识核对，不猜测相近行程。
 sync('overview',false,id);
 return true;
};
async function sync(action='overview',passive=false,target=''){
 const token=++overviewKey;
 try{
  const s=await api(action,{compact:true});
  // A refresh may receive navigation before the map poll. Defer it while the user edits the form.
  let requested=s.openCandidate||target||(initialRoute&&mapRequest);
  if(token!==overviewKey){if(requested)queueCandidate(requested);return}
  if(requested&&(modal()||selected.size||writeLock)){
   queueCandidate(requested);
   if(target||passive)return;
   requested='';
  }
  if(passive&&(writeLock||modal()||selected.size||loading||!requested&&s.revision===data?.revision))return;
  overview(s);
  initialRoute=false;
  if(requested){
   queueCandidate('');
   if(data.suggestions.some(t=>t.id===requested)){
    reset();albumState=null;view='suggestions';tripId=requested;
   }else notify('这组照片已变化或已确认，请在行程列表中查看。',true);
  }
  if(tripId&&!current())tripId='';
  await draw(false);
  document.body.dataset.ready='true';
  if(action==='sync')notify('照片库已同步');
 }catch(e){if(token===overviewKey)notice('更新失败，点击“同步照片库”重试。'+e.message)}
}
function reset(){
 clearTimeout(searchTimer);
 page=1;photos=[];selected.clear();$('search').value='';tripFilter='';tripYear='';placeView='all';
}
function go(next,id='',filter='all'){
 if(!data||writeLock)return;
 if(id&&!tripId&&next===view&&['trips','suggestions'].includes(view)){
  albumState={view,page,tripFilter,tripYear,q:$('search').value,top:$('screen').scrollTop};
 }
 const back=!id&&tripId&&albumState?.view===next&&next===view?albumState:null;
 if(!id||next!==view)albumState=null;
 reset();addTarget='';view=next;tripId=id;placeView=filter;
 if(back){page=back.page;tripFilter=back.tripFilter;tripYear=back.tripYear;$('search').value=back.q}
 draw();
 if(back)$('screen').scrollTop=back.top;
}
async function commit(action,payload,message,follow){
 if(writeLock)return;
 writeLock=true;overviewKey++;
 const submit=document.querySelector('dialog[open] button[type=submit]');
 if(submit)submit.disabled=true;
 try{
  const result=await api(action,payload);
  document.querySelectorAll('dialog[open]').forEach(d=>d.close());
  selected.clear();active=null;photoKey++;
  if(follow)follow(result);
  await sync();
  notify(message);
 }catch(e){notify(e.message,true)}
 finally{if(submit)submit.disabled=false;writeLock=false}
}
function empty(title,text,action=''){
 $('content').innerHTML='<div class="empty">'+$('mountains').innerHTML+'<h2>'+clean(title)+'</h2><p>'+clean(text)+'</p>'+action+'</div>';
}
function intro(title,text,actions=''){
 $('intro').innerHTML='<div class="row"><h1>'+clean(title)+'</h1><div class="spacer"></div>'+actions+'</div><p>'+clean(text)+'</p>';
}
function toolbar(html){
 $('filters').innerHTML=html;$('filters').hidden=!html;
}
function album(t,feature){
 const words=t.kind;
 const id=clean(t.id);
 return '<article class="album'+(feature?' feature':'')+'"><button class="cover" data-trip="'+id+'" aria-label="查看 '+clean(t.name)+'">'+image(t.thumb)+
  '<span class="tag mark">'+icon(t.important?'star':'case')+clean(words)+'</span><span class="total">'+icon('photo')+Number(t.count)+' 张</span></button>'+
  '<div class="caption"><span class="date">'+clean(date(t))+'</span><h2>'+clean(t.name)+'</h2>'+
  '<p>'+clean(t.note||t.reflection||'')+'</p>'+
  (t.route?.length||route(t)?'<div class="route">'+icon('pin')+'<span class="ellipsis">'+clean(route(t)||t.route.join(' → '))+'</span></div>':'')+
  '<div class="row">'+tag(t.counted?'已计入足迹':'不计入足迹',t.counted?'':'dim')+
  '<button class="'+(feature?'primary':'link')+'" data-trip="'+id+'">查看行程'+icon('right')+'</button></div></div></article>';
}
function pathsOf(t){
 const line=(t.timeline||[]).flatMap(d=>d.places||[]).filter((p,i,places)=>p&&p!==places[i-1]);
 if(line.length)return line;
 return t.route?.length?t.route:[route(t),...(t.via||[])].filter(Boolean);
}
const tripName=t=>t.name||pathsOf(t).slice(0,2).join('、')||'地点待核对';
const local=t=>!!t.local||t.category==='local';
const short=t=>t.shortStay||t.transit||['short','transit'].includes(t.category);
const unsure=t=>t.dateUncertain||t.category==='suspect';
const priority=t=>Number.isInteger(t.priority)?t.priority:(local(t)||short(t)||unsure(t)||t.count<2?2:0);
function warnings(t){
 const notes=[...(t.flags||[])];
 if(local(t)&&!notes.some(x=>x.includes('常住')))notes.push('常住区域，请区分日常活动、工作和旅行');
 if(t.transit&&!notes.some(x=>/交通|中转/.test(x)))notes.push('交通节点附近，可能只是换乘');
 if(t.shortStay&&!notes.some(x=>/停留|短停/.test(x)))notes.push('拍摄间隔短，实际停留时间待核对');
 if(unsure(t)&&!notes.some(x=>/日期|时间/.test(x)))notes.push('拍摄时间仅供参考');
 return [...new Set(notes.filter(Boolean))];
}
function labels(t){
 const words=[];
 if(local(t))words.push('常住区域');
 if(t.transit||t.category==='transit')words.push('可能中转');
 else if(short(t))words.push('可能短停');
 if(unsure(t))words.push('时间线索有限');
 if(t.category==='fragment')words.push('线索较少');
 if(t.revisit)words.push('可能重游');
 if(!words.length)words.push(priority(t)===0?'优先核对':'待确认');
 return words.map(word=>tag(word,priority(t)===0?'':'gold')).join('');
}
function previews(t){
 const ids=[...new Set([t.cover,...(t.ids||[])].filter(n=>Number.isInteger(n)&&n>0))];
 const shown=ids.length>3?[ids[0],ids[1],ids.at(-1)]:ids;
 if(!shown.length)return image(t.thumb);
 return shown.map((id,i)=>'<span class="frame" data-preview="'+id+'">'+image(i?'':t.thumb)+'</span>').join('');
}
async function loadPreviews(container){
 const frames=[...container.querySelectorAll('[data-preview]')];
 const ids=[...new Set(frames.map(f=>Number(f.dataset.preview)))];
 try{
  for(let i=0;i<ids.length;i+=24){
   if(!frames[0].isConnected)return;
   const {images}=await api('covers',{ids:ids.slice(i,i+24)});
   for(const el of frames){
    const url=imageURL(images?.[el.dataset.preview]);
    if(url&&el.isConnected)el.innerHTML=image(url);
   }
  }
 }catch(e){if(frames[0]?.isConnected)notify('部分缩略图暂时无法读取。',true)}
}
function suggestion(t){
 const id=clean(t.id),line=pathsOf(t).join(' → '),note=warnings(t)[0];
 return '<article class="candidate album" data-priority="'+priority(t)+'">'+
  '<button class="film" data-trip="'+id+'" aria-label="查看 '+clean(tripName(t))+' 的精选照片">'+previews(t)+
  '<span class="photoCount">'+icon('photo')+Number(t.count)+' 张</span></button>'+
  '<div class="candidateBody"><div class="row"><span class="date">'+clean(date(t))+'</span><div class="spacer"></div>'+labels(t)+'</div>'+
  '<h2><button data-trip="'+id+'" title="'+clean(tripName(t))+'">'+clean(tripName(t))+'</button></h2>'+
  '<div class="route">'+icon('pin')+'<span class="ellipsis" title="'+clean(line)+'">'+clean(line||'地点待核对')+'</span></div>'+
  (note?'<p class="clueText ellipsis" title="'+clean(note)+'">'+clean(note)+'</p>':'')+
  '<div class="row cardActions"><small>风景 '+Number(t.landscape)+'　单人 '+Number(t.portrait)+'</small>'+
  '<div class="spacer"></div><button class="link" data-trip="'+id+'">查看照片</button>'+
  '<button data-confirm="'+id+'" class="quick">核对行程'+icon('right')+'</button></div></div></article>';
}
function timeline(t){
 const days=t.timeline||[];
 if(!days.length)return '';
 return '<div class="journeyDays">'+days.map(d=>'<div><time>'+clean(d.day?(t.visitSource==='unknown'?'文件名线索 ':'')+d.day:'时间未知')+'</time><span>'+
  clean(d.places?.join(' → ')||'地点待核')+'</span><small>'+Number(d.ids?.length||0)+' 张</small></div>').join('')+'</div>';
}
function pager(size){
 $('pager').hidden=total<=size;$('pageText').textContent='第 '+page+' / '+Math.ceil(total/size)+' 页';
 $('prevPage').disabled=page<=1;$('nextPage').disabled=page*size>=total;
}
async function albums(seq){
 const suggested=view==='suggestions';
 const loose=Number(data.counts.loose)||0;
 intro(names[view],suggested?'到访年月来自照片拍摄时间。核对地点，选择是否旅行、是否计入足迹。':'按到访年月回看。添加、移出或拆分照片后，年月随拍摄时间更新。',
  suggested&&loose?'<button data-loose="yes">'+icon('photo')+'未分组精选 · '+loose+'</button>':'');
 const groups=[['','全部分组',()=>true],['priority','优先核对',t=>priority(t)===0],['away','常住地以外',t=>!local(t)],
  ['local','常住区域',local],['short','短停或中转',short],['suspect','时间线索有限',unsure],['revisit','可能重游',t=>t.revisit],
  ['many','多张照片',t=>t.count>1],['single','单张待核',t=>t.count===1]];
 const choices=suggested?groups:[['','全部行程',()=>true],['counted','已计入足迹',t=>t.counted],['important','重要行程',t=>t.important],...data.types.map(s=>[s,s,t=>t.kind===s])];
 const criterion=choices.find(([id])=>id===tripFilter)||choices[0];
 const years=[...new Set(data[view].flatMap(visitYears))].sort((a,b)=>a==='unknown'?1:b==='unknown'?-1:b.localeCompare(a));
 if(!years.includes(tripYear))tripYear='';
 const pool=data[view].filter(t=>(!tripYear||visitYears(t).includes(tripYear))&&
  match(t.name,route(t),...(t.route||[]),...(t.via||[]),t.kind,date(t),...(t.visitMonths||[]),...visitYears(t),t.note,t.reflection,...(t.flags||[])));
 const items=pool.filter(criterion[2]);
 if(suggested)items.sort((a,b)=>priority(a)-priority(b)||(b.visitLast||'').localeCompare(a.visitLast||''));
 total=items.length;
 const pages=Math.max(1,Math.ceil(total/albumsPerPage));
 page=Math.min(page,pages);
 const pageList=Array.from({length:pages},(_,i)=>[i+1,'第 '+(i+1)+' / '+pages+' 页']);
 const tabs=suggested?groups.filter(([key])=>['','priority','local','short','suspect'].includes(key)).map(([key,name,predicate])=>
  '<button class="tripTab" data-group="'+key+'" aria-pressed="'+(key===tripFilter)+'"'+
  (key==='priority'?' title="常住区域外，跨日或至少三张精选，时间和地点线索较完整"':'')+'>'+name+'<small>'+pool.filter(predicate).length+'</small></button>').join(''):'';
 toolbar((tabs?'<div class="groupTabs" role="group" aria-label="快速筛选">'+tabs+'</div>':'')+
  '<select id="tripYear" aria-label="按到访年份回看">'+options([['','全部年份'],...years.map(y=>[y,y==='unknown'?'时间未知':y+' 年'])],tripYear)+'</select>'+
  '<select id="tripFilter" aria-label="筛选行程">'+options(choices,tripFilter)+'</select><small>共 '+total+' 段</small><div class="spacer"></div>'+
   (pages>1?'<select id="albumPage" aria-label="跳转行程页">'+options(pageList,page)+'</select>':''));
 pager(albumsPerPage);
 if(!items.length){
  if(query()||tripFilter||tripYear)return empty('没有符合条件的行程','更换关键词、年份或筛选条件。','<button id="clear">清除筛选</button>');
  if(suggested)return empty('暂无待审核行程','可以检查照片地点，或补录一段没有照片的行程。','<button class="primary" data-view="places">核对照片地点</button>');
  return empty('还没有保存的行程','审核建议行程，或从左侧补录曾经到访的地方。','<button class="primary" data-view="suggestions">查看建议行程</button>');
 }
 const visible=items.slice((page-1)*albumsPerPage,page*albumsPerPage);
 if(suggested){
  $('content').innerHTML='<div class="candidates">'+visible.map(suggestion).join('')+'</div>';
  return loadPreviews($('content'));
 }
 $('content').innerHTML='<div class="albums">'+visible.map((t,i)=>album(t,i===0)).join('')+'</div>';
 const ids=[...new Set(visible.map(t=>t.cover).filter(id=>Number.isInteger(id)&&id>0))];
 if(!ids.length)return;
 try{
  const {images}=await api('covers',{ids});
  if(seq!==version)return;
  $('content').querySelectorAll('.cover').forEach((button,i)=>{
   const url=imageURL(images?.[visible[i].cover]);
   if(url)button.firstElementChild.outerHTML=image(url);
  });
 }catch(e){if(seq===version)notify('封面暂时无法读取。'+e.message,true)}
}
function stats(){
 const s=data.counts;
 intro('重游统计','只统计选择计入的行程主目的地。沿途城市和建议路线不会自动计为重游。');
 const metrics=[['计入行程',s.trips],['到访城市',s.cities],['同城再访次数',s.revisits]];
 $('intro').insertAdjacentHTML('beforeend','<div class="metrics gap">'+metrics.map(([label,n])=>'<div class="metric">'+label+'<b>'+Number(n)+'</b></div>').join('')+'</div><h2>按目的地查看</h2>');
 const list=data.revisits.filter(x=>match(x.place,...x.names));
 if(!list.length)return empty(query()?'没有匹配的目的地':s.cities?'暂无重游记录':'暂无到访记录',s.cities?'再次到访同一城市并计入足迹后，会在这里显示。':'在行程详情里勾选「计入我的足迹」并保存。');
 const max=Math.max(1,...list.map(x=>x.count));
 $('content').innerHTML='<div class="revisits">'+list.map(x=>'<article class="revisit"><div class="row"><h2>'+clean(x.place)+'</h2><div class="spacer"></div><b>'+Number(x.count)+' 次</b></div><meter min="0" max="'+max+'" value="'+Number(x.count)+'"></meter><p>'+x.names.map(clean).join(' · ')+'</p></article>').join('')+'</div>';
}
function history(){
 intro('历史线索','核对地点和旅行经历，记得大致年份时可以补充。未确认的线索不会计入足迹。');
 const clues=data.history.filter(h=>match(h.name,route(h),h.note));
 if(!clues.length)return empty(query()?'没有匹配的线索':'暂无待核对线索','即使没有照片或日期，也可以手动补录行程。','<button data-new="yes">补录行程</button>');
 $('content').innerHTML='<div class="clues">'+clues.map(h=>'<article class="clue">'+tag('待核对','gold')+'<h2>'+clean(h.name)+'</h2><div class="route">'+icon('pin')+clean(route(h)||'地点待补充')+'</div><p>'+clean(h.note)+'</p><div class="row"><button data-clue="'+Number(h.id)+'">核对并补录'+icon('right')+'</button></div></article>').join('')+'</div>';
}

function detail(t){
 const confirmed=!!saved(t.id);
 const head='<div class="row"><button class="link" data-view="'+view+'">'+icon('left')+'返回'+names[view]+'</button><span class="date">'+clean(date(t))+'</span>'+
   (confirmed?tag(t.kind)+tag(t.counted?'已计入足迹':'不计入足迹',t.counted?'':'dim'):labels(t))+(t.important?tag('重要','gold'):'')+'</div>';
 $('intro').innerHTML=head+
  '<div class="row gap"><h1>'+clean(tripName(t))+'</h1><div class="spacer"></div>'+
  (confirmed?'<button id="addPhotos">添加照片</button><button id="merge"'+(data.trips.length<2?' disabled title="需要至少两段已保存行程"':'')+'>合并行程</button>':'')+
  '<button id="editTrip" class="primary">'+(confirmed?'编辑行程':'确认行程')+'</button></div>'+
  '<div class="route">'+icon('pin')+'<span>'+clean(confirmed?'主目的地　'+(route(t)||'待填写'):'照片路线　'+(pathsOf(t).join(' → ')||'待核对'))+'</span></div>'+
  (!confirmed?'<div class="evidence"><p>'+clean(warnings(t).join(' · ')||'请按实际经历选择是否旅行。')+
    '　确认前不计入足迹。</p><details><summary>查看分组依据与拍摄地点</summary><p>'+clean(t.reason)+'</p>'+timeline(t)+'</details></div>':'')+
  (confirmed&&(t.note||t.reflection||t.route?.length)?'<details class="details"><summary>路线与旅行笔记</summary>'+
    (t.route?.length?'<p>照片路线　'+clean(t.route.join(' → '))+'</p>':'')+
    (t.note?'<p class="note">备注　'+clean(t.note)+'</p>':'')+(t.reflection?'<p class="note">感想　'+clean(t.reflection)+'</p>':'')+'</details>':'');
}
function picture(p){
 const selectedMark=selected.has(p.id);
 const cover=current()?.cover===p.id;
 const info=[p.source,p.tripName].filter(Boolean).join(' · ');
 return '<article class="tile'+(selectedMark?' chosen':'')+'"><button class="open" data-photo="'+Number(p.id)+'">'+
  '<span class="picture">'+image(p.thumb,'照片预览')+'</span><span class="captionText"><span class="ellipsis" title="'+clean(route(p))+'">'+clean(route(p)||'地点待确认')+'</span>'+
  '<small class="ellipsis">'+clean(photoTime(p).slice(0,16))+' · '+clean(p.label)+'</small>'+
  '<small class="ellipsis teal" title="'+clean(info)+'">'+clean(info||'未编入行程')+'</small></span></button>'+
  '<label title="选择照片"><input type="checkbox" data-select="'+Number(p.id)+'" aria-label="选择照片 '+Number(p.id)+'"'+(selectedMark?' checked':'')+'></label>'+
  (cover?tag('封面'):p.selected?tag('精选'):'')+'</article>';
}
function batchBar(){
 const n=selected.size,box=$('selectPage');
 if(box){
  const checked=photos.filter(p=>selected.has(p.id)).length;
  box.checked=checked===photos.length&&checked>0;box.indeterminate=checked>0&&!box.checked;
 }
 document.querySelectorAll('[data-select]').forEach(el=>{
  el.checked=selected.has(Number(el.dataset.select));el.closest('article').classList.toggle('chosen',el.checked);
 });
 $('batch').hidden=!n;
 if(!n)return;
 const confirmed=saved(tripId);
 $('batch').innerHTML='<strong>已选 '+n+' 张</strong><button class="link" id="cancelSelection">取消选择</button><div class="spacer"></div>'+
  (!tripId&&['loose','unassigned'].includes(placeView)?'<button class="quick" id="buildTrip">新建行程</button>':'')+
  (confirmed?'<button id="split"'+(n>=confirmed.count?' disabled title="需为当前行程保留至少一张照片"':'')+'>拆分行程</button><button id="remove">移出行程</button>':'')+
  '<button id="assign">调整归属</button><button class="primary" id="setPlace">确认地点</button>';
}
async function photoList(seq){
 const t=current();
 if(t)detail(t);
 else{
  const c=data.counts;
  if(placeView==='loose')intro('未分组精选','缺少可靠的时间或地点。可先确认地点，也可勾选照片后新建行程或调整归属。','<button data-view="suggestions">'+icon('left')+'返回待确认行程</button>');
  else intro(names.places,'已定位 '+c.located+' 张　缺少地点 '+c.unknown+' 张　推断 '+c.inferred+' 张　人工确认 '+c.manual+' 张。确认地点不会自动认定旅行。');
 }
 const args={view:t?'all':placeView,page,size:pageSize,q:query()};
 if(t)args.trip=t.id;
 const r=await api('photos',args);
 if(seq!==version)return;
 if(!r.items.length&&page>1){page=Math.max(1,Math.ceil(r.total/pageSize));return draw()}
 photos=r.items;total=r.total;
 if(!t&&saved(addTarget))$('intro').insertAdjacentHTML('beforeend','<div class="route">选择照片后点击“调整归属”，添加到“'+clean(saved(addTarget).name)+'”。<button class="link" data-trip="'+clean(addTarget)+'">返回行程</button></div>');
 const select=t?'':'<select id="placeView" aria-label="按地点来源筛选">'+options(Object.entries(filters).map(([v,s])=>[v,s+(v in data.counts?' · '+data.counts[v]:'')]),placeView)+'</select>';
 toolbar(select+'<small>共 '+Number(total)+' 张</small><div class="spacer"></div>'+
  (t?'<small>风景 '+Number(t.landscape)+'　单人 '+Number(t.portrait)+'　点击照片可设置封面</small>':'')+
  (photos.length?'<label><input type="checkbox" id="selectPage">本页全选</label>':''));
 if(!photos.length){
  if(query())empty('没有匹配的照片','换个关键词试试。','<button id="clear">清除搜索</button>');
  else if(t&&saved(t.id))empty('尚未编入照片','可以从本机照片库中的风景照和单人照挑选。','<button data-add="yes">添加照片</button>');
  else empty('暂无照片','更换筛选条件，或在照片库中导入后同步。');
 }else $('content').innerHTML='<div class="gallery">'+photos.map(picture).join('')+'</div>';
 batchBar();
 pager(pageSize);

}
async function draw(top=true){
 if(!data)return;
 const seq=++version;
 loading=true;
 if(top)$('screen').scrollTop=0;
 document.querySelectorAll('#nav button').forEach(b=>b.setAttribute('aria-current',b.dataset.view===view?'page':'false'));
 const showPhotos=!!tripId||view==='places';
 $('search').placeholder=showPhotos?'搜索照片日期或地点':'搜索行程、地点或年月';
 $('batch').hidden=true;$('pager').hidden=true;toolbar('');
 $('content').innerHTML=showPhotos?'<p class="hint">正在读取照片…</p>':'';
 try{
  if(showPhotos)await photoList(seq);
  else if(view==='history')history();
  else if(view==='stats')stats();
  else await albums(seq);
 }catch(e){if(seq===version)empty('暂时无法打开',e.message,'<button id="retry">重新读取</button>')}
 finally{if(seq===version)loading=false}
}
const coordText=p=>p.lon!=null&&p.lat!=null&&p.lon!==''&&p.lat!==''?'经度 '+clean(p.lon)+'°　纬度 '+clean(p.lat)+'°':'暂无坐标';
function reference(p){
 const hasRaw=[p.rawLon,p.rawLat].every(n=>n!=null&&n!==''&&Number.isFinite(Number(n)));
 const differs=hasRaw&&(p.lon==null||p.lat==null||p.lon===''||p.lat===''||Number(p.lon)!==Number(p.rawLon)||Number(p.lat)!==Number(p.rawLat));
 const raw=differs?'<p>原始 GPS<br>'+coordText({lon:p.rawLon,lat:p.rawLat})+'</p>':'';
 const dist=Number(p.distance);
 return raw+(p.distance!=null&&p.distance!==''&&Number.isFinite(dist)&&dist>=0?'<p>距参考点约 '+Math.round(dist)+' 米，仅作地点匹配提示。</p>':'');
}
const closeBtn='<button type="button" class="iconButton" data-close="yes" aria-label="关闭">'+icon('x')+'</button>';
async function preview(id){
 const seq=++photoKey,dialog=$('lightbox');
 try{
  const r=await api('photo',{id});
  if(seq!==photoKey||!photos.some(p=>p.id===id)||$('sheet').open)return;
  const p=active=r.photo;
  const idx=photos.findIndex(x=>x.id===p.id);
  const t=current();
  const move=(name,key,label,disabled)=>'<button class="iconButton" id="'+name+'" aria-label="'+label+'"'+(disabled?' disabled':'')+'>'+icon(key)+'</button>';
  dialog.innerHTML='<div class="preview">'+image(r.preview||p.thumb,'照片预览')+move('prevPhoto','left','上一张',idx<=0)+move('nextPhoto','right','下一张',idx===photos.length-1)+'</div>'+
   '<div class="info"><div class="row"><h2>照片信息</h2>'+closeBtn+'</div><div class="row gap">'+tag(p.label)+(p.selected?tag('精选','gold'):'')+'<small>画质 '+clean(p.score??'未知')+'</small></div>'+
   '<p class="gap">'+clean(photoTime(p))+'</p><h3>照片地点</h3>'+
   '<p><strong>'+clean(route(p)||'待确认')+'</strong><br>'+coordText(p)+(p.alt!=null&&p.alt!==''?'<br>海拔 '+clean(p.alt)+' 米':'')+'</p>'+reference(p)+
   '<p>'+clean(p.source||'来源未知')+(p.confidence!==null&&p.confidence!==undefined&&p.confidence!==''?' · 置信度 '+clean(p.confidence):'')+
   (p.reason?'<br>'+clean(p.reason):'')+'</p><div class="row"><button id="photoPlace" class="primary">确认或修正地点</button></div>'+
   '<h3>行程归属</h3><p>'+clean(p.tripName||'未编入已保存行程')+'</p>'+
   (eligible(p)?'<div class="row"><button id="photoAssign">调整归属</button>'+
    (t?'<button id="setCover"'+(t.cover===p.id?' disabled':'')+'>'+(t.cover===p.id?'当前封面':'设为封面')+'</button>':'')+'</div>':
    '<p>仅风景照与单人照可编入行程。</p>')+
   '<p class="gap">确认地点只更新行程中的位置记录，原片和照片库保持只读。</p></div>';
  if(!dialog.open)dialog.showModal();
 }catch(e){notify(e.message,true)}
}
function step(delta){
 const index=photos.findIndex(p=>p.id===active?.id);
 if(index>=0&&photos[index+delta])preview(photos[index+delta].id);
}

function form(id,title,body,action,submit,extra='',dialog=$('sheet')){
 if(dialog.open)return;
 const heading=dialog.id==='sheet'?'sheetTitle':'questionTitle';
 dialog.innerHTML='<form id="'+id+'Form"><div class="top"><h2 id="'+heading+'">'+clean(title)+'</h2>'+closeBtn+'</div>'+
  '<div class="inside">'+body+'</div><div class="bottom">'+extra+'<div class="spacer"></div><button type="button" class="plain" data-close="yes">取消</button>'+
  '<button id="save'+id[0].toUpperCase()+id.slice(1)+'" type="submit" class="primary">'+clean(action)+'</button></div></form>';
 const f=dialog.querySelector('form');
 if(dialog.id==='sheet'){
  for(const event of ['input','change'])f.addEventListener(event,()=>f.dataset.dirty='true');
 }
 f.onsubmit=e=>{
  e.preventDefault();
  if(!writeLock)submit(Object.fromEntries(new FormData(f)));
 };
 dialog.showModal();
}
function confirm(title,body,action,yes){
 form('decision',title,'<p>'+clean(body)+'</p>',action,()=>{$('question').close();yes()},'',$('question'));
}
function field(label,name,value='',type='text',extra='',wide=false){
 const attr=' name="'+name+'" id="'+name+'" '+extra;
 return '<label'+(wide?' class="wide"':'')+'>'+label+
  (type==='textarea'?'<textarea'+attr+' rows="2">'+clean(value)+'</textarea>':'<input'+attr+' type="'+type+'" value="'+clean(value)+'">')+'</label>';
}
function regionFields(item,provinceCityOnly=false){
 return '<label>省级行政区 *<select name="province" id="province" required>'+options([['','请选择省级行政区'],...Object.keys(data.regions).map(s=>[s,s])],item.province)+'</select></label>'+
  '<label>城市<select name="city" id="city"></select></label>'+(provinceCityOnly?'':specificFields(item));
}
function specificFields(item){
 return field('景区或片区','area',item.area,'text','maxlength="120"')+field('具体地点','spot',item.spot,'text','maxlength="120"');
}
function bindRegion(item){
 const update=value=>{
  const province=$('province').value;
  const cities=(data.regions[province]||[]).filter(v=>v!==province);
  $('city').innerHTML=options([['',cities.length?'可选城市':'无需另选城市'],...cities.map(s=>[s,s])],value);
 };
 update(item.city);
 $('province').onchange=()=>update('');
}
function editPlace(ids,item={}){
 const single=ids.length===1;
 const info=single?'选择照片实际拍摄的地点。经纬度可留空，填写时请使用 WGS84 坐标。':'将为 '+ids.length+' 张照片统一确认地点。请核对是否在同一地点拍摄，精确坐标可留空。';
 form('place',single?'确认照片地点':'批量确认地点','<p>'+info+' 只修改照片地点，不确认旅行。</p><div class="fields">'+regionFields(item)+
  field('经度（WGS84）','lon',item.lon??'','number','step="any" min="-180" max="180"')+
  field('纬度（WGS84）','lat',item.lat??'','number','step="any" min="-90" max="90"')+'</div>'+
  '<div class="row gap"><button type="button" id="clearCoords" class="link">清空经纬度</button><small id="coordHint">只保留地区时可清空经纬度，原始 GPS 会保留。</small></div>',
  '确认地点',v=>{
   if(!!v.lon!==!!v.lat)return notify('经度和纬度请同时填写或同时留空。',true);
   commit('place',{ids,...v,lon:v.lon?Number(v.lon):null,lat:v.lat?Number(v.lat):null},'已确认 '+ids.length+' 张照片的地点');
  },'<button type="button" class="link" id="resetPlace">恢复自动定位</button>');
 bindRegion(item);
 const hint=()=>{
  const hasCoords=!!($('lon').value||$('lat').value);
  const changed=$('province').value!==(item.province||'')||$('city').value!==(item.city||'');
  $('clearCoords').disabled=!hasCoords;
  $('coordHint').textContent=hasCoords&&changed?'省市已更改，请核对坐标或清空经纬度。':'只保留地区时可清空经纬度，原始 GPS 会保留。';
 };
 $('clearCoords').onclick=()=>{$('lon').value=$('lat').value='';hint()};
 $('placeForm').addEventListener('change',hint);
 $('placeForm').addEventListener('input',hint);
 hint();
 $('resetPlace').onclick=()=>confirm('恢复自动定位','将移除所选 '+ids.length+' 张照片的人工地点，重新使用原有定位或推断结果。','恢复自动',()=>commit('place',{ids,reset:true},'已恢复自动定位'));
}
function editTrip(t={},clue=null,cover=t.cover,ids=null){
 const known=!!saved(t.id),suggested=!known&&!!t.id;
 const title=known?'编辑行程':suggested?'核对行程':ids?'从所选照片新建行程':clue?'补录历史线索':'补录行程';
 const flag=(id,label,checked)=>'<label class="flag"><input type="checkbox" name="'+id+'" id="'+id+'"'+(checked?' checked':'')+'>'+label+'</label>';
 const hasPhotos=!!t.ids?.length,automatic=t.visitSource==='photo';
 const source={photo:'按拍摄时间整理',manual:'手动补录',legacy:'原有记录'}[t.visitSource]||'可直接保存';
 const summary='<div class="tripSummary'+(hasPhotos?'':' noPhotos')+'">'+
  (hasPhotos?'<div class="film">'+previews(t)+'</div>':'')+
  '<div><strong>'+clean(date(t))+'</strong><small>'+source+(hasPhotos?' · '+t.ids.length+' 张照片':'')+'</small>'+
  (hasPhotos||route(t)?'<div class="route">'+icon('pin')+clean((known?route(t):pathsOf(t).join(' → '))||'地点待核对')+'</div>':'')+
  '</div></div>';
 const notes=suggested||ids?warnings(t).filter(s=>!s.includes('旅行目的待确认')):[];
 if(!automatic&&t.timeline?.some(d=>d.day)&&notes.includes('文件名日期待核')){
  const clues=t.timeline.map(d=>d.day).filter(Boolean);
  notes[notes.indexOf('文件名日期待核')]='文件名线索 '+clues.slice(0,2).join('、')+(clues.length>2?' 等':'')+'，仅供参考';
 }
 const travel=known&&t.kind==='实际旅游',other=known&&!travel;
 const types=['非旅行',...data.types.filter(k=>k!=='非旅行'&&k!=='实际旅游')];
 const reason=other?t.kind:'非旅行';
 const body=summary+
  (notes.length?'<p class="warning">'+clean(notes.join(' · '))+'</p>':'')+
  (suggested&&selected.size?'<p class="warning">确认将收录本组全部 '+Number(t.count)+' 张精选。勾选照片仅用于调整归属或地点。</p>':'')+
  (cover&&cover!==t.cover?'<p>保存后将使用当前照片作为封面。</p>':'')+
  '<div class="visitPlace"><h3>核对目的地</h3><div class="fields">'+regionFields(t,true)+'</div></div>'+
  '<div class="visitChoice"><h3 id="travelLabel">这次是旅行吗？</h3>'+
  '<div role="radiogroup" aria-labelledby="travelLabel"><label><input type="radio" name="travel" id="travelYes" value="yes" required'+(travel?' checked':'')+'>是</label>'+
  '<label><input type="radio" name="travel" id="travelNo" value="no" required'+(other?' checked':'')+'>否</label></div></div>'+
  '<label id="reasonRow" class="visitChoice" hidden>具体情况（可选）<select name="kind" id="kind">'+
  '<option value="实际旅游" hidden>实际旅游</option>'+options(types.map(k=>[k,k==='非旅行'?'非旅行 · 不细分':k]),reason)+'</select></label>'+
  '<div class="visitCount">'+flag('counted','计入我的足迹',known&&t.counted)+'<small id="countHint"></small></div>'+
  (automatic?'':'<div class="visitChoice optionalTime">'+field('大致年月（可选）','manualWhen',t.manualWhen||'','text',
   'maxlength="7" placeholder="如 2016 或 2016-08" autocomplete="off"')+'</div>')+
  '<details id="moreTrip"><summary>更多选项 · 名称、景点和笔记</summary><div class="fields">'+
  field('行程名称','name',known||clue?t.name:'','text','maxlength="160" placeholder="留空按目的地命名"')+
  flag('important','标为重要行程',t.important)+specificFields(t)+
  field('行程备注','note',t.note,'textarea','maxlength="8000"',true)+field('旅行感想','reflection',t.reflection,'textarea','maxlength="8000"',true)+'</div></details>';
 form('trip',title,body,known?'保存修改':'保存行程',v=>{
  const {travel,manualWhen,...fields}=v;
  const payload={...fields,name:v.name.trim(),id:t.id||'',counted:!!v.counted,important:!!v.important};
  // While the original cover is in the trash, keep its substitute temporary even when notes are saved.
  if(!known||cover!==t.cover)payload.cover=cover||null;
  if(!automatic&&manualWhen.trim()!==(t.manualWhen||'')){
   const value=manualWhen.trim().replace(/^(\d{4})-(\d)$/,'$1-0$2');
   if(value&&!/^(?!0000)\d{4}(-(0[1-9]|1[0-2]))?$/.test(value)){
    $('manualWhen').focus();return notify('请填写年份或年月，如 2016 或 2016-08，也可以留空。',true);
   }
   payload.manualWhen=value;
  }
  if(clue)payload.historyId=clue.id;
  if(ids)payload.ids=ids;
  commit('save',payload,'行程已保存',r=>{reset();view='trips';tripId=r.id});
 });
 bindRegion(t);
 if(hasPhotos)loadPreviews($('tripForm'));
 const kind=$('kind'),counted=$('counted'),yes=$('travelYes'),no=$('travelNo');
 let previous=reason;
 const hint=()=>{
  $('countHint').textContent=!yes.checked&&!no.checked?'先选择是否旅行':counted.disabled?'未到访的地点不计入':
    counted.checked?'保存后在地图上点亮目的地':'仅保留记录，不点亮地图';
 };
 const update=changed=>{
  $('reasonRow').hidden=!no.checked;
  counted.disabled=(!yes.checked&&!no.checked)||['计划前往','尚未到访'].includes(kind.value);
  if(changed||counted.disabled)counted.checked=yes.checked;
  hint();
 };
 yes.onchange=()=>{kind.value='实际旅游';update(true)};
 no.onchange=()=>{kind.value=previous;update(true)};
 kind.onchange=()=>{
  yes.checked=kind.value==='实际旅游';no.checked=!yes.checked;
  if(no.checked)previous=kind.value;
  update(true);
 };
 counted.onchange=hint;
 if(travel)kind.value='实际旅游';
 update(false);
}
function setCover(){
 const t=current(),id=active.id;
 if(!t||!eligible(active))return;
 if(!saved(t.id))return editTrip(t,null,id);
 commit('save',{id:t.id,cover:id},'行程封面已更新');
}
const tripOptions=items=>items.map(t=>[t.id,t.name+' · '+date(t)]);
function assign(ids,target=''){
 if(ids.some(id=>{const p=photos.find(x=>x.id===id);return p&&!eligible(p)}))return notify('只有风景照、单人照可以编入行程。请调整所选照片。',true);
 const list=tripOptions(data.trips);
 form('assign','调整照片归属','<p>已选 '+ids.length+' 张。每张照片只能归属一段已保存行程，变更后会从原行程移出，照片地点保持不变。</p>'+
  '<div class="fields"><label class="wide">目标行程<select required id="target" name="target">'+options([['','选择行程'],...list,['-','移出原行程']],target)+'</select></label></div>'+
  (list.length?'':'<p class="gap">请先保存一段行程，再添加照片。</p>'),'确认调整',v=>{
    const id=v.target==='-'?'':v.target;
    commit('assign',{id,ids},id?'已调整照片归属':'照片已移出行程',()=>{if(id){reset();view='trips';tripId=id}});
  });
}
function merge(){
 const t=saved(tripId);
 if(!t)return;
 form('merge','合并行程','<p>以“'+clean(t.name)+'”为主行程。请选择另一段行程，合并后保留主行程的目的地和统计选项。</p>'+
  '<div class="fields"><label class="wide">并入的行程<select required name="other" id="other">'+options([['','选择另一段行程'],...tripOptions(data.trips.filter(a=>a.id!==t.id))],'')+'</select></label></div>',
  '合并行程',v=>confirm('确认合并','将“'+saved(v.other).name+'”并入“'+t.name+'”。建议事先备份数据库。','确认合并',()=>commit('merge',{target:t.id,other:v.other},'行程已合并')));
}
let addTarget='';
function addPhotos(){
 const t=saved(tripId);
 if(!t)return;
 go('places','','unassigned');
 addTarget=t.id;
}
function split(){
 const t=saved(tripId),ids=[...selected];
 if(!t||!ids.length)return;
 confirm('拆分行程','将从“'+t.name+'”拆出 '+ids.length+' 张照片，单独建立一段行程。新行程默认不计入统计，请核对地点和到访类型。','确认拆分',()=>commit('split',{id:t.id,ids},'已拆分，请在我的行程中核对',()=>{reset();tripId='';view='trips'}));
}

function listChanged(){
 page=1;selected.clear();draw();
}
function closeEditor(dialog){
 if(dialog.id==='sheet'&&dialog.querySelector('form[data-dirty=true]')){
  confirm('放弃未保存的修改？','关闭后，将保留上次保存的内容。','放弃修改',()=>dialog.close());
 }else dialog.close();
}
async function click(b){
 const d=b.dataset;
 if(writeLock||b.disabled)return;
 if(d.close)return closeEditor(b.closest('dialog'));
 if(b.id==='hidePending')return queueCandidate('');
 if(b.id==='openPending'){
  const id=mapRequest;
  if(selected.size)return confirm('离开当前照片？','当前已勾选 '+selected.size+' 张照片。继续将清空选择，照片内容不变。','查看地图分组',()=>{
   selected.clear();batchBar();window.openJourneyCandidate(id);
  });
  return window.openJourneyCandidate(id);
 }
 if(b.id==='refresh'){
  b.disabled=true;
  try{await sync('sync')}finally{b.disabled=false}
  return;
 }
 if(b.id==='library'){await api('library');return}
 if(b.id==='backup'){
  b.disabled=true;
  try{const r=await api('backup');notify('已备份数据库　'+r.path)}
  finally{b.disabled=false}
  return;
 }
 if(!data)return;
 if(d.group!==undefined){tripFilter=d.group;return listChanged()}
 if(d.loose)return go('places','','loose');
 if(d.confirm){
  const candidate=data.suggestions.find(t=>t.id===d.confirm);
  if(candidate)return editTrip(candidate);
  return notify('分组已变化，请同步照片库后再试。',true);
 }
 if(d.view)return go(d.view);
 if(d.trip)return go(saved(d.trip)?'trips':'suggestions',d.trip);
 if(d.photo)return preview(Number(d.photo));
 if(d.clue){
  const clue=data.history.find(h=>h.id===Number(d.clue));
  if(clue)editTrip({...clue,id:''},clue);
  return;
 }
 if(d.add)return addPhotos();
 if(d.new)return editTrip();
 switch(b.id){
  case 'newTrip':return editTrip();
  case 'buildTrip':{
   const ids=[...selected];
   if(!ids.length||ids.length>20000)return notify('请选择 1 到 20000 张未归档的精选照片。',true);
   const seq=version;
   const {group}=await api('describe',{ids});
   if(seq!==version||modal()||writeLock||selected.size!==ids.length||ids.some(id=>!selected.has(id)))return;
   return editTrip(group,null,group.cover,ids);
  }
  case 'editTrip':return editTrip(current());
  case 'addPhotos':return addPhotos();
  case 'merge':return merge();
  case 'split':return split();
  case 'remove':return assign([...selected],'-');
  case 'assign':return assign([...selected],addTarget);
  case 'photoAssign':return assign([active.id],addTarget);
  case 'setCover':return setCover();
  case 'setPlace':{
   const ids=[...selected];
   return editPlace(ids,ids.length===1?photos.find(p=>p.id===ids[0]):{});
  }
  case 'photoPlace':return editPlace([active.id],active);
  case 'cancelSelection':selected.clear();batchBar();return;
  case 'prevPage':if(page>1){page--;draw()}return;
  case 'nextPage':if(!$('nextPage').disabled){page++;draw()}return;
  case 'prevPhoto':return step(-1);
  case 'nextPhoto':return step(1);
  case 'clear':$('search').value='';tripFilter='';tripYear='';return listChanged();
  case 'retry':return draw();
 }
}
function bind(){
 document.querySelectorAll('[data-icon]').forEach(el=>el.innerHTML=icon(el.dataset.icon));
 document.querySelectorAll('dialog').forEach(dialog=>{
  dialog.addEventListener('cancel',e=>{
   if(writeLock)e.preventDefault();
   else if(dialog.id==='sheet'){e.preventDefault();closeEditor(dialog)}
  });
  dialog.addEventListener('close',()=>{
   if(dialog.contains(toastNode))(modal()||document.body).append(toastNode);
   if(dialog.id==='lightbox'){active=null;photoKey++;dialog.innerHTML=''}
  });
 });
 document.addEventListener('click',e=>{
  const b=e.target.closest('button');
  if(b&&(b.type!=='submit'||!b.closest('form')))click(b).catch(error=>notify(error.message,true));
 });
 document.addEventListener('change',e=>{
  const el=e.target;
  if(el.dataset.select){
   const id=Number(el.dataset.select);
   if(el.checked)selected.add(id);else selected.delete(id);
   batchBar();
  }
  if(el.id==='selectPage'){
   for(const p of photos){if(el.checked)selected.add(p.id);else selected.delete(p.id)}
   batchBar();
  }
  if(el.id==='placeView'){placeView=el.value;listChanged()}
  if(el.id==='tripFilter'){tripFilter=el.value;listChanged()}
  if(el.id==='tripYear'){tripYear=el.value;listChanged()}
  if(el.id==='albumPage'){page=Number(el.value);draw()}
 });
 $('search').oninput=()=>{
  clearTimeout(searchTimer);searchTimer=setTimeout(listChanged,300);
 };
 document.addEventListener('keydown',e=>{
  if(modal()===$('lightbox')){
   if(e.key==='ArrowLeft')step(-1);
   if(e.key==='ArrowRight')step(1);
  }
  if(modal()||writeLock)return;
  if(e.ctrlKey&&e.key.toLowerCase()==='f'){e.preventDefault();$('search').focus();$('search').select()}
  if(e.key==='Escape'&&document.activeElement!==$('search')){
   if(selected.size){selected.clear();batchBar()}
   else if(tripId)go(view);
  }
 });
}
let started=false,checkingHandoff=false;
async function handoff(){
 if(document.hidden||checkingHandoff||!data)return;
 checkingHandoff=true;
 try{
  const {openCandidate}=await api('handoff');
  if(openCandidate)window.openJourneyCandidate(openCandidate);
 }catch{/* Older standalone windows lack map navigation. */}
 finally{checkingHandoff=false}
}
async function start(){
 if(started||!window.pywebview?.api?.call)return;
 started=true;bind();await sync();
 setInterval(handoff,2000);
 document.addEventListener('visibilitychange',handoff);
 window.addEventListener('focus',handoff);
 setInterval(()=>{
  if(!document.hidden&&!modal()&&!writeLock&&!selected.size&&!loading&&!$('refresh').disabled)sync('overview',true);
 },60000);
}
window.addEventListener('pywebviewready',start);
start();
})();
````

</details>

<details>
<summary><code>m2/ui/index.html</code></summary>

````html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="color-scheme" content="dark">
  <title>山河拾光 · 行程与地点</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <aside id="rail">
    <div class="brand">
      <svg viewBox="0 0 52 48" fill="none" aria-hidden="true">
        <circle cx="38" cy="11" r="6.8" fill="#eac88f"/>
        <path d="M2 33 19 7l10 16 5-6 16 16M11 31l8-13 7 10m-2-4-6 9m15-16 5 13m-34 8c14 1 18-3 29-1l13 1M16 43l18-1" stroke="currentColor" stroke-linejoin="round" stroke-linecap="round" stroke-width="1.8"/>
      </svg>
      <div><strong>山河拾光</strong><span>我的中国旅行足迹</span></div>
    </div>
    <button id="newTrip" class="primary"><i data-icon="plus"></i>补录行程</button>
    <nav id="nav" aria-label="行程与地点">
      <h3>旅行相册</h3>
      <button data-view="suggestions"><i data-icon="sparkle"></i>待确认行程<small id="suggestionsCount"></small></button>
      <button data-view="trips"><i data-icon="case"></i>我的行程<small id="tripsCount"></small></button>
      <button data-view="stats"><i data-icon="chart"></i>重游统计</button>
      <h3>整理与核对</h3>
      <button data-view="places"><i data-icon="pin"></i>地点审核</button>
      <button data-view="history"><i data-icon="book"></i>历史线索<small id="historyCount"></small></button>
    </nav>
    <div class="railFoot">
      <div id="summary"></div>
      <button id="library"><i data-icon="photo"></i>照片库</button>
      <button id="backup"><i data-icon="archive"></i>备份数据库</button>
    </div>
  </aside>
  <main>
    <header>
      <span class="row"><i data-icon="lock"></i>行程与地点</span>
      <div class="spacer"></div>
      <label id="searchBox"><i data-icon="search"></i><input id="search" type="search" placeholder="搜索行程、地点或年月" autocomplete="off" maxlength="120" aria-label="搜索"><kbd>Ctrl F</kbd></label>
      <button id="refresh" title="同步本机照片库，更新建议"><i data-icon="scan"></i>同步照片库</button>
    </header>
    <div id="notice" role="status" hidden></div>
    <div id="mapRequest" class="row" role="status" hidden>
      <i data-icon="pin"></i><span>地图上有一段行程等你核对</span>
      <div class="spacer"></div><button id="openPending">查看行程</button>
      <button class="iconButton" id="hidePending" aria-label="忽略地图跳转" data-icon="x"></button>
    </div>
    <div id="screen">
      <div id="intro"></div>
      <div id="filters" class="row" hidden></div>
      <div id="batch" class="row" hidden></div>
      <section id="content" aria-label="浏览内容" tabindex="-1"></section>
      <footer id="pager" hidden>
        <button id="prevPage" data-icon="left" aria-label="上一页"></button>
        <span id="pageText"></span>
        <button id="nextPage" data-icon="right" aria-label="下一页"></button>
      </footer>
    </div>
  </main>
  <template id="mountains">
          <div class="landscape" aria-hidden="true">
            <svg viewBox="0 0 300 122" fill="none">
              <circle cx="198" cy="35" r="21" fill="#efd3a0" opacity=".75"/>
              <path d="M0 93L40 77l14 5 39-34 17 9 28-23 20 18 31 5 24 15 23-17 20 21 19-2 25 19" fill="#344c55"/>
              <path d="M2 94l26-6 43-22 23 6 37-46 14 16 13-1 37 40 31-10 33 15 30 9" fill="#27434b"/>
              <path d="M3 95l34-7 15-10 15 6 33-4 31-54 14 16 13-1 37 40 12 1 35-16 34 23 21 4M20 100h255M62 106h57m27 0h71m-119 8h51" stroke="#80aaab" stroke-width="1.3"/>
              <path d="M42 93l28-11 30-2 31-54 3 29-9-4-9 22-8-1-8 13-41 10" fill="#698d8d"/>
            </svg>
          </div>
  </template>
  <dialog id="lightbox" aria-label="照片详情"></dialog>
  <dialog id="sheet" aria-labelledby="sheetTitle"></dialog>
  <dialog id="question" aria-labelledby="questionTitle"></dialog>
  <div id="toast" role="status" hidden></div>
  <script src="app.js"></script>
</body>
</html>
````

</details>

<details>
<summary><code>m2/ui/style.css</code></summary>

````css
/* Shanhe Shiguang · Trips and places */
:root{
  color-scheme:dark;
  --bg:#0e161d;--side:#101d25;--line:#26343e;--surface:#17252d;--white:#efece4;
  --dim:#96aab4;--gold:#e9c48d;--teal:#83cbbd;--warn:#f1ae84;--soft:#20343c;
  --gutter:clamp(22px,2.7vw,52px);--rail:clamp(200px,16.8vw,250px);
  --serif:"STZhongsong","Songti SC","SimSun",serif;
  --gap:11px;
}
*{box-sizing:border-box}
[hidden]{display:none!important}
html,body{height:100%;overflow:hidden}
body{
  margin:0;color:var(--white);background:var(--bg);
  display:grid;grid-template-columns:var(--rail) minmax(0,1fr);
  font:14px/1.6 "Microsoft YaHei UI","Microsoft YaHei","PingFang SC",sans-serif;
  font-variant-numeric:tabular-nums;
  -webkit-font-smoothing:antialiased;
}
*{scrollbar-width:thin;scrollbar-color:#39505b transparent}
:focus-visible{outline:2px solid var(--teal);outline-offset:3px}
button,select,input,textarea{font:inherit;color:inherit;min-width:0;accent-color:var(--teal)}
button,select,input:not([type=checkbox],[type=radio]),textarea{
  border:1px solid #30404a;border-radius:8px;background:#17242c;padding:7px 12px;font-size:13px;
}
select{padding-inline:10px;cursor:pointer;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
button{
  display:inline-flex;align-items:center;justify-content:center;gap:8px;cursor:pointer;
  min-height:36px;white-space:nowrap;line-height:1.4;
  transition:background .16s ease,color .16s ease,border .16s ease;
}
button:hover:not(:disabled),select:hover{background:#233640;border-color:#49606c}
button:disabled,select:disabled{opacity:.46;cursor:default}
button.primary{background:var(--gold);color:#221f18;font-weight:600;border-color:transparent}
button.primary:hover:not(:disabled){background:#f3d5a9;border-color:transparent}
button.plain,button.iconButton,button.link{background:none;border-color:transparent;color:var(--dim)}
button.plain:hover:not(:disabled),button.iconButton:hover:not(:disabled){color:var(--white);background:#24363f;border-color:transparent}
button.iconButton{width:36px;height:36px;flex:none;padding:0}
button.link{padding:0;min-height:0;color:var(--teal)}
button.link:hover:not(:disabled){color:#bce7de;background:none;border-color:transparent;text-decoration:underline}
button[aria-pressed=true]{color:var(--gold);border-color:#7c694b;background:#41362844}
h1,h2,h3,p{margin:0}
h1{font:600 30px/1.4 var(--serif);letter-spacing:2px}
h2{font-size:18px;font-weight:550;letter-spacing:.6px}
h3{font-size:14px;font-weight:550}
p{color:var(--dim);overflow-wrap:anywhere}
small,.help{font-size:12px;color:var(--dim)}
i[data-icon]{display:inline-flex;flex:none;align-items:center;justify-content:center}
.icon{width:18px;height:18px;vertical-align:middle;fill:none;stroke:currentColor;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round;flex:none;pointer-events:none}
.row,.railFoot button,header,#batch,#pager{display:flex;align-items:center;gap:12px}
.spacer{flex:1;min-width:0}
.ellipsis{overflow:hidden;text-overflow:ellipsis;white-space:nowrap;min-width:0}
#rail{
  display:flex;flex-direction:column;min-height:0;overflow:hidden;
  padding:24px 15px 13px;background:linear-gradient(174deg,#152832 0%,#101d25 35%,#101c24 92%);
  border-right:1px solid var(--line);
}
.brand{display:flex;align-items:center;gap:11px;margin:0 8px 26px;min-height:46px}
.brand svg{width:42px;flex:none;color:var(--gold)}
.brand strong{font:600 22px/1.35 var(--serif);letter-spacing:3px;white-space:nowrap}
.brand span{display:block;font-size:10.5px;letter-spacing:1.4px;color:#abbec4;white-space:nowrap;margin-top:2px}
#newTrip{margin:0 6px 12px;min-height:41px;font-size:14px;letter-spacing:1.2px}
#nav{min-height:0;overflow-y:auto;overflow-x:hidden;padding:0 1px 12px;flex:1}
#nav h3{font-size:11px;color:#829aa6;letter-spacing:2.1px;font-weight:400;padding:17px 13px 7px}
#nav button,.railFoot button{
  display:flex;justify-content:flex-start;gap:12px;background:none;color:#becbd0;border:0;
  font-size:14px;min-height:39px;width:100%;padding:8px 13px;margin-bottom:3px;
}
#nav button:hover,.railFoot button:hover{color:var(--white);background:#20343e;border:0}
#nav button[aria-current=page]{color:var(--gold);background:#e6bf8419}
#nav button[aria-current=page] small{color:var(--gold)}
#nav small{margin-left:auto;color:#849aa6;font-size:12px}
.railFoot{padding-top:10px;border-top:1px solid var(--line)}
.railFoot button{margin:0;font-size:13px;min-height:35px}
main{display:flex;flex-direction:column;min-height:0;min-width:0;overflow:hidden}
main{background:linear-gradient(180deg,#121f28 0,#0e171e 240px,#0e161d)}
header{border-bottom:1px solid var(--line);height:65px;flex:none;padding:0 var(--gutter);gap:14px}
#searchBox .icon{width:16px}
#searchBox:focus-within{border-color:var(--teal)}
#searchBox input{border:0;outline:none;padding:0;background:transparent;width:100%;min-width:0;color:var(--white)}
::placeholder{color:#869aa7}
kbd{border:1px solid #34434e;border-radius:4px;color:#8a9ca5;font:11px/1.4 "Segoe UI",sans-serif;white-space:nowrap;padding:0 4px}
#searchBox:focus-within kbd,#searchBox:has(input:not(:placeholder-shown)) kbd{display:none}
header .row{color:#b0c6cc;font-size:13px;gap:8px;letter-spacing:1px}
header .row i, .teal{color:var(--teal)}
#searchBox{display:flex;align-items:center;gap:9px;padding:0 11px;height:35px;width:clamp(234px,21vw,345px);background:#0c161dc4;border:1px solid #2f4049;border-radius:8px;color:var(--dim)}
#summary{padding:4px 12px 14px;font-size:12px;color:var(--dim);line-height:1.9}
#summary strong{color:var(--teal);font-size:16px;font-weight:500}
#notice{color:var(--warn);padding:6px var(--gutter);max-height:72px;overflow:auto;background:#47382557;font-size:13px}
#screen{overflow:auto;scrollbar-gutter:stable;padding:0 calc(var(--gutter) - 7px) 25px var(--gutter);flex:1}
#intro{padding:25px 0 19px}
#intro h1{overflow-wrap:anywhere}
#intro p,.hint{font-size:13px;line-height:1.8;margin-top:6px}
#intro p.note{white-space:pre-wrap}
.gap{margin-top:14px}
.tag{display:inline-flex;align-items:center;gap:4px;font-size:12px;border-radius:6px;background:#203638;color:var(--teal);padding:3px 8px;line-height:1.5;white-space:nowrap}
.tag.gold{color:var(--gold);background:#42362d}
.tag.dim{color:#bccbd1;background:#283642}
#filters,#batch{margin-bottom:14px;flex-wrap:wrap;gap:9px}
#filters label{display:flex;align-items:center;gap:5px;color:var(--dim);font-size:13px;cursor:pointer}
#filters label input{height:15px;width:15px;cursor:pointer}
#filters select{max-width:220px}
#batch{position:sticky;top:0;z-index:2;padding:9px 13px;background:#1c363f;border:1px solid #395761;border-radius:10px;box-shadow:0 8px 18px #07101940}
#batch strong{color:var(--teal);font-weight:500}
#batch button{min-height:32px;padding-block:5px}
.landscape{display:flex;align-items:center;justify-content:center;background:linear-gradient(175deg,#273b49,#122229);height:100%;width:100%;overflow:hidden}
.landscape svg{width:100%;max-height:100%}
.empty{margin:6vh auto;text-align:center;max-width:420px}
.empty .landscape{background:none;max-width:280px;margin:0 auto 18px}
.empty h2{font:600 22px/1.5 var(--serif);letter-spacing:1px}
.empty p{margin:8px auto 19px;font-size:13px}
.albums,.clues,.revisits{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(280px,100%),1fr));gap:18px}
.album,.clue,.revisit,.metric{border:1px solid #273b45;border-radius:14px;background:linear-gradient(155deg,#1b2b35,#14222a);overflow:hidden;min-width:0}
.album{display:flex;flex-direction:column}
.cover{position:relative;padding:0;border:0;border-radius:0;width:100%;aspect-ratio:1.83;overflow:hidden;background:#162932}
.cover img{display:block;width:100%;height:100%;object-fit:cover;transition:transform .35s}
.cover:hover img{transform:scale(1.04)}
.cover .mark{position:absolute;left:12px;top:12px;background:#0b161dcc;color:#f4e2c4;display:flex;align-items:center;gap:5px;backdrop-filter:blur(8px)}
.cover .icon{width:15px}
.cover .total{position:absolute;bottom:11px;right:13px;padding:3px 8px;color:#f4f1ed;background:#10191fcc;border-radius:6px;font-size:12px;display:flex;align-items:center;gap:5px}
.caption{padding:17px 19px;display:flex;flex:1;flex-direction:column;min-width:0;align-items:flex-start}
.caption h2,.clue h2,.revisit h2{font:600 21px/1.45 var(--serif);letter-spacing:.6px;overflow-wrap:anywhere}
.date{font:13px/1.5 'Segoe UI','Microsoft YaHei UI',sans-serif;letter-spacing:.8px;color:var(--gold)}
.caption h2{margin:6px 0;display:-webkit-box;-webkit-box-orient:vertical;-webkit-line-clamp:2;overflow:hidden}
.caption p,.clue p,.revisit p{font-size:13px;line-height:1.7;overflow-wrap:anywhere;white-space:pre-wrap}
.caption p{display:-webkit-box;-webkit-box-orient:vertical;-webkit-line-clamp:2;overflow:hidden}
.caption .row{width:100%;margin-top:auto;padding-top:15px;gap:7px;flex-wrap:wrap}
.caption button.link{margin-left:auto}
.album.feature{grid-column:1/-1;display:grid;grid-template-columns:53% minmax(0,1fr);background:linear-gradient(105deg,#223843,#192e38 70%,#192b35)}
.feature .cover{aspect-ratio:auto;min-height:250px}
.feature .cover>*:first-child{position:absolute;inset:0}
.feature .caption{padding:clamp(20px,2.2vw,38px);justify-content:center}
.feature .caption h2{font-size:clamp(24px,2.1vw,36px);margin:10px 0}
.feature .caption .row{margin-top:12px}
.feature .caption p{line-height:1.9;-webkit-line-clamp:3}
.route{color:var(--teal);font-size:13px;display:flex;gap:7px;align-items:flex-start;margin-top:9px;line-height:1.7;overflow-wrap:anywhere;white-space:normal}
.route .icon{margin-top:1px;flex:none}
.details{margin-top:8px}
.details summary{color:var(--gold);cursor:pointer;font-size:13px}
.clue,.revisit,.metric{padding:19px}
.clue{display:flex;flex-direction:column;align-items:flex-start;gap:12px}
.clue .route{margin:0}
.clue .row{margin-top:auto;padding-top:10px}
.metrics{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-bottom:25px}
.metric{font-size:13px;color:var(--dim)}
.metric b{display:block;color:var(--gold);font-weight:400;font-size:32px;line-height:1.25;margin-top:6px}
.revisit b{flex:none;color:var(--teal);font-size:16px;font-weight:500}
meter{display:block;width:100%;height:12px;margin:10px 0;accent-color:var(--teal)}
.gallery{display:grid;grid-template-columns:repeat(auto-fill,minmax(195px,1fr));gap:13px}
.tile{position:relative;border:1px solid #293a43;background:#14232c;border-radius:10px;overflow:hidden;min-width:0}
.tile.chosen{border-color:var(--teal);box-shadow:0 0 0 1px var(--teal)}
.tile .open{display:block;text-align:left;width:100%;border:none;padding:0;background:none;line-height:1.5}
.tile .open:hover{background:#1f333e}
.tile .picture{width:100%;aspect-ratio:1.44;background:#091217;display:block}
.picture img{width:100%;height:100%;object-fit:contain}
.tile .captionText{display:block;padding:10px 12px}
.tile .captionText span,.tile .captionText small{display:block}
.tile .captionText small{margin-top:4px}
.tile label{position:absolute;left:7px;top:7px;display:grid;place-items:center;cursor:pointer;border-radius:7px;background:#0e181fc9;width:32px;height:32px}
.tile input{width:17px;height:17px;cursor:pointer}
.tile .tag{position:absolute;right:9px;top:10px;background:#101a23ce;pointer-events:none;color:var(--gold)}
#pager{justify-content:center;margin-top:20px;color:var(--dim)}
dialog{color:var(--white);background:#13232d;border:1px solid #384c57;border-radius:16px;padding:0;box-shadow:0 24px 100px #0007;width:min(640px,94vw);max-height:93vh}
dialog::backdrop{background:#03080daf;backdrop-filter:blur(4px)}
dialog form{display:flex;flex-direction:column;max-height:92vh}
.top,.bottom{display:flex;align-items:center;gap:12px;padding:14px 23px;flex:none}
.top{border-bottom:1px solid var(--line)}
.top h2{margin-right:auto}
.bottom{border-top:1px solid #30414a;justify-content:flex-end}
.inside{overflow:auto;padding:16px 23px;min-height:0}
.inside p{font-size:13px;line-height:1.7;margin:0 0 12px}
.fields{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px 15px}
.fields label{display:flex;flex-direction:column;gap:5px;color:#bccecf;font-size:13px}
.fields label :is(input,select,textarea){color:var(--white);background:#0e1c24;width:100%;font-size:14px}
.fields .wide{grid-column:1/-1}
.fields .flag{display:flex;align-items:center;flex-direction:row;gap:8px;cursor:pointer}
.fields .flag input{width:16px;height:16px;margin:0}
.fields .flag:has(input:disabled){opacity:.55}
textarea{resize:vertical;min-height:62px;max-height:180px}
#question{width:445px}
#question .inside{padding-bottom:6px}
#lightbox{width:95vw;height:91vh;overflow:hidden}
#lightbox[open]{display:grid;grid-template-columns:minmax(0,1fr) clamp(290px,25vw,380px)}
.preview{min-width:0;min-height:0;display:flex;align-items:center;justify-content:center;background:#060e13;position:relative}
.preview img{width:100%;height:100%;object-fit:contain}
.preview .iconButton{position:absolute;top:calc(50% - 20px);background:#10212bd9;color:var(--white);border:1px solid #42535e}
.preview #prevPhoto{left:13px}
.preview #nextPhoto{right:13px}
.info{padding:19px;overflow:auto}
.info .row{flex-wrap:wrap;gap:7px}
.info .row h2{margin-right:auto}
.info h3{color:var(--teal);margin:20px 0 7px}
.info p{font-size:13px;line-height:1.8;margin-bottom:8px;overflow-wrap:anywhere}
.info p strong{color:var(--white)}
#toast{position:fixed;bottom:23px;left:50%;transform:translateX(-50%);background:#24443f;border:1px solid #43685e;color:#dcf5ee;max-width:75vw;max-height:40vh;overflow:auto;overflow-wrap:anywhere;border-radius:11px;box-shadow:0 12px 28px #0006;padding:11px 19px;z-index:12}
#toast.bad{color:#f6d6c2;background:#493128;border-color:#895f49}
#mapRequest{padding:8px var(--gutter);background:#1a3b41;border-bottom:1px solid #345659;color:#b8e4d8}
#mapRequest button{min-height:32px}
#intro>.row{flex-wrap:wrap}
#intro h1{min-width:0}
.groupTabs{display:flex;align-items:center;flex-wrap:wrap;gap:7px;flex:1 0 100%;margin-bottom:4px}
button.tripTab{gap:8px;padding:7px 12px;color:#bdd0d5;background:#14252e;border:1px solid #2a414b;border-radius:9px}
.tripTab small{color:#92acae;font:500 13px/1.4 "Segoe UI",sans-serif}
.tripTab[aria-pressed=true],.tripTab[aria-pressed=true]:hover{background:#1e403f;border-color:#44766e;color:#baeadc}
.tripTab[aria-pressed=true] small{color:#a6ddcd}
.candidates{display:grid;grid-template-columns:1fr;gap:15px}
.candidate.album{display:grid;grid-template-columns:clamp(270px,28vw,455px) minmax(0,1fr);background:linear-gradient(110deg,#1b3540,#14242e 80%);border-color:#2a424c;transition:border-color .15s}
.candidate.album:hover,.candidate.album:focus-within{border-color:#4d7876}
.film{display:grid;position:relative;grid-template-columns:minmax(0,1fr);grid-template-rows:minmax(0,1fr);overflow:hidden;padding:0;background:#0e1a22;border:0;gap:3px;border-radius:0}
.film:has(.frame:nth-child(2)){grid-template-columns:1fr 1fr}
.film:has(.frame:nth-child(3)){grid-template-columns:2fr 1fr;grid-template-rows:1fr 1fr}
.film:has(.frame:nth-child(3)) .frame:first-child{grid-row:span 2}
.frame{display:block;position:relative;overflow:hidden;min-width:0;min-height:0}
.frame>*{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;transition:transform .32s ease}
button.film:hover .frame img{transform:scale(1.035)}
.photoCount{position:absolute;left:13px;bottom:12px;display:flex;align-items:center;gap:6px;font-size:12px;line-height:1.5;color:#fbf7ef;background:#091a23d9;border-radius:7px;padding:4px 9px}
.photoCount .icon{width:15px;height:15px}
.candidateBody{min-width:0;display:flex;flex-direction:column;justify-content:center;padding:17px clamp(16px,1.7vw,28px);min-height:204px}
.candidateBody>.row{gap:7px;flex-wrap:wrap}
.candidateBody h2{margin-top:7px;line-height:1.4}
.candidateBody h2 button{display:block;padding:0;max-width:100%;overflow:hidden;white-space:nowrap;text-overflow:ellipsis;text-align:left;color:var(--white);font:600 clamp(21px,1.72vw,28px)/1.45 var(--serif);letter-spacing:.7px;background:none;border:0}
.candidateBody h2 button:hover:not(:disabled){color:var(--gold);background:none}
.candidateBody .route{margin-top:3px;align-items:center}
.clueText{font-size:12px;line-height:1.65;margin-top:6px;color:#adbec4}
.candidateBody .cardActions{margin-top:auto;padding-top:14px;gap:14px}
button.quick{background:#23514f;color:#bfe9e1;border-color:#356762;padding:7px 12px;gap:4px}
button.quick:hover:not(:disabled){background:#2e655f;color:#f0fcfa;border-color:#468278}
button.quick .icon{height:15px;width:15px}
.candidate[data-priority="0"] .quick{background:#e5c18e;color:#25251e;border-color:#e5c18e;font-weight:600}
.candidate[data-priority="0"] .quick:hover{background:#f2d7ac}
.evidence{border-left:2px solid #537d79;padding-left:14px;margin-top:13px}
.evidence summary{cursor:pointer;color:var(--teal);font-size:13px;width:fit-content;padding-top:4px}
.journeyDays{display:grid;gap:9px;padding:12px 0}
.journeyDays>div{display:grid;grid-template-columns:108px minmax(0,1fr) 60px;gap:12px;align-items:start;line-height:1.7;font-size:13px}
.journeyDays time{color:var(--gold);display:flex;align-items:center;gap:9px}
.journeyDays time::before{content:"";width:7px;height:7px;background:var(--teal);border-radius:50%;box-shadow:0 0 0 3px #79bcad20}
.journeyDays span{overflow-wrap:anywhere}
.journeyDays small{text-align:right}
.tripSummary{display:grid;align-items:center;grid-template-columns:160px minmax(0,1fr);gap:17px;background:#192e39;border:1px solid #2a404a;border-radius:11px;overflow:hidden;margin-bottom:14px}
.tripSummary .film{height:100%;min-height:94px}
.tripSummary>div+div{padding:12px 14px 12px 0;overflow-wrap:anywhere}
.tripSummary strong{color:var(--gold);display:block;font-size:13px;font-weight:500}
.tripSummary .route{margin-top:4px;max-height:68px;overflow:auto}
.inside .warning{color:var(--gold);padding:7px 10px;background:#d0a56514;border-radius:7px}
#sheet:has(.tripSummary){width:min(735px,94vw)}
#tripForm .tripSummary{margin-bottom:12px;grid-template-columns:145px minmax(0,1fr);gap:15px}
#tripForm .tripSummary .film{min-height:86px}
#tripForm .tripSummary>div+div{padding-block:9px}
#tripForm .tripSummary.noPhotos{display:block;padding:10px 14px}
#tripForm .tripSummary strong{display:inline;font-size:16px;letter-spacing:.5px;margin-right:12px}
#tripForm .tripSummary .route{max-height:44px}
#tripForm .tripSummary small{display:inline-block}
.visitPlace,.visitChoice,.visitCount{display:grid;grid-template-columns:145px minmax(0,1fr);align-items:center;gap:15px;padding:12px 0}
.visitPlace{padding-top:2px}
.visitPlace .fields{gap:10px}
.visitPlace h3{align-self:end;margin-bottom:8px}
.visitPlace select{height:38px}
.visitChoice,.visitCount,#moreTrip{border-top:1px solid #2b3e48}
.visitChoice [role=radiogroup]{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.visitChoice [role=radiogroup] label,.visitCount .flag{display:flex;align-items:center;gap:10px;cursor:pointer}
.visitChoice [role=radiogroup] label{justify-content:center;color:#bcd1d5;background:#182e39;border:1px solid #36505a;border-radius:9px;padding:8px;min-height:41px}
.visitChoice [role=radiogroup] label:hover{border-color:#54867e}
.visitChoice [role=radiogroup] label:has(:checked){color:#c9f5ea;background:#1b403d;border-color:#5a9d8d}
#tripForm input:is([type=radio],[type=checkbox]){width:16px;height:16px;margin:0;cursor:pointer}
#reasonRow{padding-top:0;border-top:0}
#reasonRow,#countHint{font-size:13px;color:#a3bbc1}
#reasonRow select{color:var(--white);background:#0e1c24}
.visitCount{padding-block:15px}
.visitCount:has(:checked) #countHint{color:var(--teal)}
.visitCount:has(:disabled) .flag{color:var(--dim);cursor:default}
.optionalTime{display:block}
.optionalTime label{display:grid;align-items:center;grid-template-columns:145px minmax(0,1fr);gap:15px}
.optionalTime input{background:#0e1c24}
#moreTrip summary{color:var(--teal);cursor:pointer;font-size:13px;padding:12px 0 0}
#moreTrip[open] summary{padding-bottom:12px}
@media(max-width:560px){
 .visitChoice,.visitPlace,.visitCount,.optionalTime label{grid-template-columns:1fr;gap:8px}
 .visitPlace h3{margin-bottom:0}
 #tripForm .tripSummary{grid-template-columns:92px minmax(0,1fr);gap:10px}
}
@media(min-width:1680px){
 .candidates{grid-template-columns:repeat(2,minmax(0,1fr))}
 .candidate.album{grid-template-columns:35% minmax(0,1fr)}
 .candidateBody{padding:16px}
 .candidateBody h2 button{font-size:22px}
}
@media(max-width:1100px){
 :root{--rail:186px;--gutter:21px}
 #rail{padding-inline:11px}.brand{gap:8px}.brand strong{font-size:20px}
 h1{font-size:26px}header{height:55px}
 .albums,.clues,.revisits{gap:13px}
 #intro{padding:17px 0 14px}
 .feature .cover{min-height:220px}
 .gallery{grid-template-columns:repeat(auto-fill,minmax(165px,1fr));gap:10px}
 .candidate.album{grid-template-columns:34% minmax(0,1fr)}
 .candidateBody{padding:14px 17px;min-height:190px}
 .candidateBody .cardActions{gap:9px}
 .tripTab{font-size:12px}
 .groupTabs{gap:6px}
}
@media(max-height:700px){#rail{padding-block:15px}.brand{margin-bottom:14px}.top,.bottom{padding-block:10px}}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
````

</details>

<details>
<summary><code>review_ui/app.js</code></summary>

````javascript
/* Local review. The page sends photo IDs and manual decisions and receives no file paths. */
(() => {
'use strict';
const instances=new WeakMap();
window.mountPhotoReview=function mountPhotoReview(root,config={}){
root=root||document;
if(instances.has(root))return instances.get(root);
const embedded=!!root.host, host=embedded?root.host:document.body;
const $=id=>root.getElementById(id);
const main=root.querySelector('main');
let visible=false,cycle=0,decline=null,firstLoad=null;
const icons = {
  group:'M2 20v-2a5 5 0 0 1 5-5h4a5 5 0 0 1 5 5v2M5 6.8a4 4 0 1 0 8 0a4 4 0 1 0-8 0M16 3a4 4 0 0 1 0 7.6M18 13a5 5 0 0 1 4 5v2',
  tag:'M3 3h9l9 9-9 9-9-9zM7 8a1 1 0 1 0 2 0 1 1 0 1 0-2 0',
  water:'M2 8q2 2 5 0t5 0 5 0 5 0M2 13q2 2 5 0t5 0 5 0 5 0M2 18q2 2 5 0t5 0 5 0 5 0',
  land:'M2 13q6-6 15 5m-8-7q7-5 13 0M2 18q4-4 10 2M15 6a3 3 0 0 0-6 0',
  city:'M3 20h18M5 20V9l5-2v13m0-16 8-2v18M14 7v1m0 4v1',
  heritage:'M2 8l10-5 10 5H2ZM4 11h16M6 11v7m4-7v7m4-7v7m4-7v7M4 18h16M2 21h20',
  leaf:'M3 21 15 9M6 18C-2 6 16 7 21 3c-1 7-2 21-15 15Z',
  light:'M2 17h20M6 14a6 6 0 0 1 12 0M12 2v3M3 6l2 2m16-2-2 2M6 21h12',
  calendar:'M6 5H4a1 1 0 0 0-1 1v14a1 1 0 0 0 1 1h16a1 1 0 0 0 1-1V6a1 1 0 0 0-1-1H6m1-3v6m10-6v6M3 11h18M7 15h2m4 0h3',
  book:'M12 7Q8 3 2 5v14q6-2 10 1 4-3 10-1V5q-6-2-10 2Zm0 0v13',
  person:'M7.5 7a4.5 4.5 0 1 0 9 0 4.5 4.5 0 1 0-9 0M4 21v-1a6 6 0 0 1 6-6h4a6 6 0 0 1 6 6v1',
  mountain:'M2 19 9 5l7 14ZM13 12l3-5 6 12h-6M6 11l3 2 3-2',
  pin:'M20 10c0 5-8 12-8 12S4 15 4 10a8 8 0 1 1 16 0ZM9 10a3 3 0 1 0 6 0 3 3 0 1 0-6 0',
  verify:'M3 12a9 9 0 1 0 18 0 9 9 0 1 0-18 0M8 12l3 3 5-6',
  lock:'M6 10h12q2 0 2 2v7q0 2-2 2H6q-2 0-2-2v-7q0-2 2-2ZM8 10V7a4 4 0 1 1 8 0v3M12 14v3',
  left:'m15 5-7 7 7 7',right:'m9 5 7 7-7 7',
  search:'M4 10a6.5 6.5 0 1 0 13 0 6.5 6.5 0 1 0-13 0M15 15l6 6',
  undo:'M9 5 3 11l6 6M3 11h11q7 0 7 8',
  refresh:'M5 8a8 8 0 0 1 15 2l-1-6m1 6h-6m5 6a8 8 0 0 1-15-2l1 6m-1-6h6',
  zoom:'M3 10a7 7 0 1 0 14 0 7 7 0 1 0-14 0M15 15l6 6M10 7v6m-3-3h6',
  minus:'M3 12a9 9 0 1 0 18 0 9 9 0 1 0-18 0M8 12h8',
  x:'M6 6l12 12M6 18 18 6',check:'m5 12 5 5 10-10'
};
const icon = name => '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="'+icons[name]+'"/></svg>';
root.querySelectorAll('[data-icon]').forEach(el => el.innerHTML=icon(el.dataset.icon));
const views={
  portrait:['人物待确认','优先显示与本人参考照相似的照片。可搜索「背影」，本人单人背影确认后收录。'],
  landscape:['风景待确认','请核对是否为纯风景，留意画面边缘的路人和工作场景。'],
  place:['地点待确认','只显示已入选照片。预估地点仅供参考，确认后才保存，不自动计为到访。'],
  time:['确定时间','选相册或填入记得的时间。文件名日期仅作线索，不会写入原片。'],
  theme:['题材确认','为已收录的照片补充题材或子类。单人照按背景选题材，仍保留在「山河与我」。'],
  done:['已复核','分类、地点、时间和题材分别归档，总览中每张照片只显示一次。']
};
const framingHelp={
  portrait:'优先显示与本人参考照相似的照片。可搜索「背影」，确认是他人拍摄的本人单人背影后收录。',
  landscape:'山水、海岸、古镇和城市夜景等旅行风光都可收录。请放大查看有无路人，排除工作照。'
};
const choices={me:'单人照',nature:'风景照',exclude:'不收录',auto:'恢复自动分类'};
const themes={'峰峦奇境':'mountain','江河湖海':'water','旷野大地':'land','城市万象':'city','人文印记':'heritage','草木生灵':'leaf','光影旅途':'light'};
const themeDetails={'人文印记':['古城古迹','文博展品','民俗风物'],'草木生灵':['植物','动物'],'光影旅途':['日出日落','天空云海','星空月色','奇幻光影']};
const themeHistory=()=>view==='done'&&folder==='theme';
const themeView=()=>!singleId&&(view==='theme'||themeHistory());
const themeOf=item=>item.theme==='山川雪峰'?'峰峦奇境':item.theme;
const themeName=item=>[themeOf(item),item.themeDetail].filter(Boolean).join(' · ')+
  (themeDetails['光影旅途'].includes(item.manualLight)?' ＋ 光影旅途 · '+item.manualLight:'');
const canEditTheme=item=>item?.pick&&(['风景照','单人照'].includes(item.kind)||config.friend&&item.kind==='合照')&&
  (themeHistory()?item.themeManual&&!item.themePending:(item.themePending??!item.theme));
const hasDetails=theme=>Object.hasOwn(themeDetails,theme);
for(const [theme,glyph] of Object.entries(themes)){
  const button=textNode('button',theme),symbol=textNode('i','');
  symbol.innerHTML=icon(glyph);button.prepend(symbol);button.dataset.theme=theme;
  if(hasDetails(theme)){
    const arrow=textNode('i','','themeMore');arrow.innerHTML=icon('right');button.append(arrow);
    button.setAttribute('aria-label',theme+'，选择子类');
  }
  button.onclick=e=>{
    if(e.detail>=2||!canEditTheme(active)||busy||loading)return;
    if(hasDetails(theme))showThemeLevel(theme,true);
    else chooseTheme(theme);
  };
  $('themeChoices').append(button);
  $('batchTheme').add(new Option(theme,theme));
}
function showThemeLevel(theme='',focus=false){
  const sub=hasDetails(theme);
  $('themeChoices').hidden=!themeView()||sub;
  $('themeSubchoices').hidden=!themeView()||!sub;
  $('themeDetails').replaceChildren();
  if(!themeView())return;
  $('actionTitle').textContent=sub?'选择子类':'选择题材';
  if(sub){
    $('themeParent').textContent=theme;
    for(const detail of themeDetails[theme]){
      const b=textNode('button',detail);
      b.dataset.detail=detail;
      b.onclick=e=>{if(e.detail<2)chooseTheme(theme,detail)};
      $('themeDetails').append(b);
    }
    if(focus)$('themeDetails').firstElementChild.focus();
  }
}
$('themeBack').onclick=()=>{
  const parent=$('themeParent').textContent;
  showThemeLevel();
  $('themeChoices').querySelector('[data-theme="'+parent+'"]')?.focus();
};
const folders={portrait:'单人照',landscape:'风景',place:'地点',time:'时间',theme:'题材',excluded:'不收录'};
if(config.friend){
  views.portrait[1]=framingHelp.portrait='请确认照片里有你。其他人也在合影中时选「合照」，远处路人不计入。';
  views.theme[1]='为已收录的照片补充题材或子类。人物照按背景选题材，仍保留在「山河与我」。';
  choices.group=folders.group='合照';
  $('source').replaceChildren(new Option('本地导入',''));
  $('source').hidden=true;
  for(const target of root.querySelectorAll('[data-choice=me], [data-folder=portrait]')){
    const button=document.createElement('button'),listing=!!target.dataset.folder;
    button.setAttribute('aria-pressed','false');
    button.dataset[listing?'folder':'choice']='group';
    button.innerHTML='<i>'+icon('group')+'</i>合照'+(listing?'<small></small>':'');
    target.after(button);
    if(!listing)target.parentNode.classList.add('friendChoices');
  }
}
const timeStates={auto:'自动归册',pending:'时间待定',defer:'暂时无法确定',assigned:'已确认归属',confirmed:'已确定时间',separate:'单独保留'};
const timeView=()=>view==='time'||view==='done'&&folder==='time';
const resolvedTime=item=>['assigned','confirmed','separate','defer'].includes(item.timeStatus);
const canEditTime=row=>row.timeEditable||row.timeEligible;
// Split the local capture time as recorded. Preserve time zones and never fill partial dates with midnight.  按本地拍摄时间原样拆分，不换算时区，不把只到年、月、日的记录补成零点。
function timeParts(value){
  return /^(\d{4})(?:-(\d\d)(?:-(\d\d)(?:[T ](\d\d):(\d\d)(?::(\d\d))?)?)?)?/.exec(value||'')?.slice(1)||[];
}
function calendarText(value){
  const parts=timeParts(value);
  const day=parts.slice(0,3).map((v,i)=>v?Number(v)+['年','月','日'][i]:'').join('');
  return [day,parts.slice(3).filter(Boolean).join(':')].filter(Boolean).join(' ');
}
let timeEdit=null;
let folder='',reviewBatch=0,firstInBatch=false;
const size=30, chosen=new Map(),batchLimit=48;
let view='portrait',page=1,total=0,items=[],provinces={},active=null,position=0,singleId=0,framing=false;
let listSeq=0,detailSeq=0,busy=false,loading=false,started=false,searchTimer,toastTimer;
let magnified=false,dx=0,dy=0,drag=null,targets=[],canUndo=false;
if(embedded){
  const header=root.querySelector('header');
  const exit=textNode('button','返回照片库','exitReview');
  exit.id='exitReview';
  const arrow=textNode('i','');arrow.innerHTML=icon('left');exit.prepend(arrow);
  exit.onclick=()=>{if(visible&&!busy)config.onExit?.()};
  header.append(exit);
  header.after($('rail'));
  $('viewTitle').tabIndex=-1;
  // Shadow DOM retargets events to the host across boundaries. Prevent duplicate handling in the library.
  for(const name of ['click','dblclick','input','change','submit','keydown','keyup','keypress',
    'pointerdown','pointerup','pointermove','wheel','contextmenu','dragstart','drop']){
    root.addEventListener(name,e=>e.stopPropagation());
  }
}
const count = n => Number(n||0).toLocaleString('zh-CN');
const filtered = () => $('source').value||$('year').value||$('search').value.trim()||view==='time'&&$('timeFilter').value;
const pages = () => Math.max(1,Math.ceil(total/size));
const imageURL = s => typeof s==='string' && /^data:image\/(jpeg|jpg|webp|png);base64,/i.test(s) ? s : '';
const date = item => item.confirmedTime ? calendarText(item.confirmedTime) : item.taken ? String(item.taken).slice(0,10) : item.year ? '年份线索 · '+item.year : '日期待核对';
const source = row => Array.isArray(row.sources)?row.sources.join('、'):String(row.sources||'来源待核对');
const place = row => [...new Set([row.province,row.city,row.area,row.spot].filter(Boolean))].join(' · ');
function locationInfo(row){
  const name=place(row),source=String(row.source||'').trim();
  const conflict=!!row.conflict||/冲突|不一致|不符|矛盾/.test(source.replace(/(?:无|没有|未见|未发现)冲突/g,''));
  // Prioritize manual locations and original GPS. Display the backend's suggestions and confidence without inferring new ones.
  const kind=row.manualPlace?'manual':row.gps?'gps':conflict?'conflict':
    row.suggested&&row.province?'estimate':'unknown';
  const estimated=kind==='estimate',prefill=estimated||kind==='manual'||kind==='gps';
  const confidence=estimated&&row.confidence?'可信度 '+row.confidence:'';
  const status={manual:'手动确认',gps:'原片 GPS',estimate:confidence||'待核对',conflict:'线索冲突',unknown:'待补充'}[kind];
  const title=estimated?'预估 · '+name:prefill&&name?name:
    conflict?'线索冲突，请手动选择':'线索不足，请手动选择';
  const hint=[!prefill&&name?'地点线索 · '+name:'',source].filter(Boolean).join(' · ');
  return {kind,conflict,estimated,prefill,confidence,status,title,hint};
}
function textNode(tag,value,cls=''){
  const node=document.createElement(tag);
  node.className=cls;node.textContent=value;return node;
}
function toast(message,bad=false){
  if(!visible)return;
  const modal=['confirm','timeDialog','placeDialog','viewer'].map($).find(d=>d.open);
  const el=$('toast');(modal||(embedded?root:host)).append(el);
  el.textContent=message;el.classList.toggle('bad',bad);el.hidden=false;
  clearTimeout(toastTimer);toastTimer=setTimeout(()=>el.hidden=true,bad?5500:2600);
}
async function call(action,payload={}){
  const result=await (config.call?config.call(action,payload):window.pywebview.api.call(action,payload));
  if(!result?.ok)throw Error(result?.error||'操作未完成，请重试。');
  return result;
}
function ask(title,description){
  if(!visible)return Promise.resolve(false);
  $('confirmTitle').textContent=title;$('confirmText').textContent=description;
  const modal=$('confirm');modal.showModal();$('cancel').focus();
  return new Promise(resolve=>{
    const close=yes=>{decline=null;modal.close();resolve(yes)};
    decline=()=>close(false);
    $('cancel').onclick=()=>close(false);$('accept').onclick=()=>close(true);
    modal.oncancel=e=>{e.preventDefault();close(false)};
  });
}
function options(select,rows,value){
  select.replaceChildren(...rows.map(([v,label])=>new Option(label,v)));
  select.value=value;
  if(select.selectedIndex<0)select.selectedIndex=0;
}
function controls(){
  $('undo').disabled=busy||!canUndo||loading;
  $('prevPage').disabled=busy||loading||page<=1;
  $('nextPage').disabled=busy||loading||page>=pages();
  $('selectPage').disabled=busy||loading||!items.length;
  $('refresh').disabled=busy||loading;
  root.querySelectorAll('nav button,[data-folder],#onlyExcluded,#source,#year,#timeFilter,#search,#clear,#exitReview').forEach(b=>b.disabled=busy);
  if(timeEdit)$('timeDialog').toggleAttribute('inert',busy);
  root.querySelectorAll('[data-choice],[data-place],[data-time]').forEach(b=>b.disabled=busy||loading||($('viewer').open&&!active));
  batchTimeState();
  $('batchTheme').disabled=busy||loading;
  $('batchDetail').disabled=busy||loading||!hasDetails($('batchTheme').value);
  const needsDetail=hasDetails($('batchTheme').value)&&!$('batchDetail').value;
  $('applyTheme').disabled=busy||loading||!$('batchTheme').value||needsDetail||!chosen.size;
  root.querySelectorAll('#themeChoices button,#themeSubchoices button').forEach(b=>b.disabled=busy||loading||!canEditTheme(active));
  $('excludeTime').disabled=$('excludePlace').disabled=busy||loading;
  $('prev').disabled=!!singleId||busy||loading||(page===1&&position<=0);
  $('next').disabled=!!singleId||busy||loading||(page>=pages()&&position>=items.length-1);
  $('back').disabled=$('skip').disabled=$('savePlace').disabled=$('clearPlace').disabled=busy||loading;
  root.querySelectorAll('[data-dismiss]').forEach(b=>b.disabled=busy);
  // Disabling the save button may return focus to the main window. Route arrow keys to the review preview.
  if(visible&&embedded&&!root.activeElement){
    const modal=$('confirm').open?$('confirm'):$('timeDialog').open?$('timeDialog'):root.querySelector('#placeDialog[open]')||root.querySelector('#viewer[open]');
    if(modal)modal.focus({preventScroll:true});
  }
}
function batchTimeState(){
  const b=$('batch').querySelector('[data-time]'),hint=$('timeBatchHint');
  const rows=[...chosen.values()];
  let reason='';
  if(timeView()&&rows.length){
    if(rows.some(row=>!row.timeEligible||row.timeOverride))reason='含需单张校时的照片，请点击照片修改';
    else if(rows.length>1&&(!rows[0].timeCity||rows.some(row=>row.timeCity!==rows[0].timeCity)))
      reason='请按同一城市分组，地点不明请单张核对';
  }
  b.disabled=busy||loading||!rows.length||!!reason;
  hint.hidden=!reason;hint.textContent=reason;
}
function selectRows(rows,yes){
  if(busy||loading)return mark();
  if(yes&&chosen.size+rows.filter(r=>!chosen.has(r.id)).length>batchLimit){
    toast('每次最多核对 '+batchLimit+' 张，请分批处理。',true);mark();return;
  }
  for(const row of rows){
    if(yes)chosen.set(row.id,row);else chosen.delete(row.id);
  }
  mark();controls();
}
function mark(){
  if(!chosen.size){
    $('batchTheme').value='';$('applyTheme').disabled=true;
    $('batchDetail').replaceChildren();$('batchDetail').hidden=true;
  }
  $('batch').hidden=!chosen.size;
  const here=items.filter(item=>chosen.has(item.id)).length;
  $('batchSize').textContent='已选 '+chosen.size+' 张'+(chosen.size>here?' · 本页 '+here+' 张':'');
  $('selectPage').checked=!!here&&here===items.length;
  $('selectPage').indeterminate=!!here&&here<items.length;
  batchTimeState();
  $('gallery').querySelectorAll('article').forEach((el,i)=>{
    const on=chosen.has(items[i].id);
    el.classList.toggle('chosen',on);
    el.querySelector('.check').setAttribute('aria-pressed',String(on));
  });
}
function empty(title,hint='',action='',fn=null){
  $('empty').hidden=false;
  $('emptyTitle').textContent=title;$('emptyHint').textContent=hint;
  $('emptyAction').hidden=!action;$('emptyAction').textContent=action;$('emptyAction').onclick=fn;
}
function card(item,i,query){
  const wrap=textNode('article','');
  const button=textNode('button','','card');
  button.dataset.photo=item.id;
  button.setAttribute('aria-label','核对 '+(item.name||date(item)));
  const picture=textNode('span','','pic');
  const src=imageURL(item.thumb);
  if(src){
    for(const cls of ['veil','']){
      const image=new Image();image.alt='';image.className=cls;
      image.loading='lazy';image.src=src;picture.append(image);
    }
  }else picture.append(textNode('small','暂无缩略图'));
  const reviewed=view==='done';
  const locationView=view==='place'||themeView()||(reviewed&&item.manualPlace)||(query&&place(item).includes(query));
  const info=locationView?locationInfo(item):null;
  if(timeView()){
    picture.append(textNode('span',timeStates[item.timeStatus]||'时间待定','badge'+(reviewed?' green':'')));
  }else if(view==='place'){
    if(info.confidence)picture.append(textNode('span',info.confidence,'badge confidence'));
  }else if(themeHistory()){
    picture.append(textNode('span',themeName(item),'badge green'));
  }else if(view==='theme'){
    const hint=item.terrainPending?'峰峦或旷野':hasDetails(item.theme)?item.theme+' · 待细分':
      item.theme?themeOf(item)+' · 待确认':['单人照','合照'].includes(item.kind)?item.kind+' · 背景待定':'题材待定';
    picture.append(textNode('span',hint,'badge'));
  }else{
    const tag=reviewed?(choices[item.decision]||item.manualKind||(item.manualPlace?'已核地点':item.themeManual?themeName(item):timeStates[item.timeStatus]||'')):
      item.manual?(item.pick?'手动收录':'手动分类'):item.pick?'已入选':item.manualPlace?'已核地点':'';
    if(tag)picture.append(textNode('span',tag,'badge'+(item.decision!=='exclude'&&(item.pick||item.manualPlace)?' green':'')));
  }
  const caption=textNode('span','','caption');
  const line=textNode('span','','line');
  const origin=textNode('small',source(item),'truncate');origin.title=source(item);
  line.append(textNode('strong',timeView()?(item.timeCity||place(item)||'地点未确认'):date(item),'truncate'),origin);
  const why=timeView()?(item.confirmedTime?calendarText(item.confirmedTime)+' · 人工确认':
    item.dateHint?'文件名线索 · '+item.dateHint:'拍摄时间未知'):themeView()&&info.kind==='unknown'?'地点未确认':
    info?(['manual','gps'].includes(info.kind)?info.status+' · ':'')+info.title:
    reviewed&&item.decision==='exclude'?'已从精选排除，原片保留':
    reviewed&&item.themeManual&&!item.themePending?'已确认题材 · '+themeName(item):
    reviewed&&item.pick?(item.manual?'已手动收录到旅行精选':'已收录到旅行精选'):
    ((view==='portrait'&&item.person)||item.reason||item.kind);
  const reason=textNode('span',why,'reason truncate');
  reason.title=why||'';
  if(timeView()||locationView){const pin=textNode('i','');pin.innerHTML=icon(timeView()?'calendar':'pin');reason.prepend(pin)}
  caption.append(line,reason);
  if(timeView()&&item.albumTitle){
    const story=textNode('span',item.albumTitle,'basis truncate');
    story.title=item.albumTitle;caption.append(story);
  }
  if(reviewed){
    const at=item.reviewedAt?'复核于 '+item.reviewedAt.replace('T',' ').slice(0,16):'';
    if(at)caption.append(textNode('span',at,'reviewedAt'));
    button.setAttribute('aria-label',[button.getAttribute('aria-label'),choices[item.decision]||item.manualKind,item.themeManual&&themeName(item),why,at].filter(Boolean).join('，'));
  }
  if(view==='place'){
    caption.dataset.kind=info.kind;
    if(info.hint){
      const basis=textNode('span',info.hint,'basis');
      basis.title=info.hint;caption.append(basis);
    }
    button.setAttribute('aria-label',[button.getAttribute('aria-label'),why,info.confidence,info.hint].filter(Boolean).join('，'));
  }
  button.append(picture,caption);
  button.onclick=()=>{
    if(busy||loading)return;
    if(timeView()&&item.timeEligible&&!item.timeOverride)openTime([item]);else openPhoto(i);
  };
  const tick=textNode('button','','check');tick.innerHTML=icon('check');
  tick.setAttribute('aria-label','选择 '+(item.name||date(item)));
  tick.onclick=()=>{
    if(busy||loading)return;
    selectRows([item],!chosen.has(item.id));
  };
  wrap.append(button,tick);return wrap;
}
function reviewChoices(scope,onlyExclude){
  const group=$(scope).querySelector('.reviewChoices');
  group.classList.toggle('onlyExclude',onlyExclude);
  group.querySelectorAll('[data-choice]:not([data-choice=exclude])').forEach(b=>b.hidden=onlyExclude);
}
function heading(){
  const sub=view==='done'&&folder;
  $('reviewScope').hidden=!reviewBatch;
  $('reviewScope').textContent=reviewBatch?'仅本批 #'+reviewBatch:'';
  if(embedded)$('exitReview').lastChild.textContent=reviewBatch?'返回本批':'返回照片库';
  const timing=timeView();
  $('batch').querySelector('[data-time]').hidden=!timing;
  $('themeBatch').hidden=!themeView();
  reviewChoices('batch',timing||themeView());
  $('batch').querySelector('[data-place]').hidden=timing||themeView();
  $('year').setAttribute('aria-label',timing?'年份线索':'年份');
  $('viewTitle').textContent=views[view][0]+(sub?' · '+folders[folder]:'');
  $('help').textContent=sub?(folder==='excluded'?'已从精选排除，原片保留。取消勾选可返回全部复核记录。':
    themeHistory()?'已手动确认的题材。点开照片可修改，勾选多张可批量操作。':
    '按复核时间从近到远排列。再次点击当前目录可返回全部复核记录。'):
    (framing&&framingHelp[view])||views[view][1];
  $('doneFolders').hidden=view!=='done';
  $('timeFilter').hidden=view!=='time';
  $('onlyExcluded').checked=folder==='excluded';
  root.querySelectorAll('[data-folder]').forEach(b=>b.setAttribute('aria-pressed',String(b.dataset.folder===folder)));
}
async function load(target=1,reset=true,keepSelection=false){
  if(!visible)return false;
  clearTimeout(searchTimer);
  const seq=++listSeq;
  loading=true;controls();
  heading();
  $('gallery').setAttribute('aria-busy','true');
  const scroll=$('scroll').scrollTop;
  const filters={view,source:$('source').value,year:$('year').value,page:target,size,q:$('search').value.trim()};
  if(reviewBatch)filters.batch=reviewBatch;
  if(view==='done')filters.folder=folder;
  if(view==='time'&&$('timeFilter').value)filters.timeFilter=$('timeFilter').value;
  try{
    const r=await call('list',filters);
    if(seq!==listSeq)return false;
    if(firstInBatch){
      firstInBatch=false;
      const first=['portrait','landscape','place','time','theme','done'].find(k=>r.counts[k]);
      if(first&&first!==view)return navigate(first);
    }
    framing=!!r.framing;
    heading();
    if(view==='time'){
      const n=r.timeCounts||{};
      options($('timeFilter'),[['','全部状态'],['pending','时间待定 · '+count(n.pending)],
        ['auto','自动归册 · '+count(n.auto)],['defer','暂缓 · '+count(n.defer)]],filters.timeFilter||'');
      if(r.timeCounts&&!filters.timeFilter&&!filtered())$('help').textContent=
        '待定 '+count(n.pending)+' 张，自动归册 '+count(n.auto)+' 张'+(n.defer?'，暂缓 '+count(n.defer)+' 张':'')+'。选择相册不会填写拍摄日期。';
    }
    if(view==='done'){
      root.querySelectorAll('[data-folder]').forEach(b=>{
        b.querySelector('small').textContent=count(r.doneCounts?.[b.dataset.folder]);
      });
      $('excludedCount').textContent=count(r.doneCounts?.excluded);
    }
    total=r.total||0;
    if(target>pages())return load(pages(),reset,keepSelection);
    page=target;items=r.items;provinces=r.provinces||{};
    const years=[...new Set((r.years||[]).map(String).filter(s=>/^\d{4}$/.test(s)))].sort().reverse();
    options($('year'),[['',timeView()?'全部年份线索':'全部年份'],...(config.friend?[]:[['old','2015–2017']]),...years.map(y=>[y,y+' 年']),['unknown','年份未知']],filters.year);
    root.querySelectorAll('[data-view]').forEach(b=>{
      b.querySelector('small').textContent=count(r.counts[b.dataset.view]);
      if(b.dataset.view===view)b.setAttribute('aria-current','page');else b.removeAttribute('aria-current');
    });
    $('count').textContent=count(total)+' 张';canUndo=!!r.undo;
    $('gallery').replaceChildren(...items.map((item,i)=>card(item,i,filters.q)));
    $('pageText').textContent=page+' / '+pages();
    $('tip').textContent=themeView()?'点照片选择题材，勾选同一题材的照片可批量确认':
      timeView()?'点照片单张校时，同城且缺原始时间的入选照片可批量确认':filters.year==='old'?'含文件名年份线索，实际拍摄日期请看详情':'点照片放大核对，勾选左上角可批量操作';
    $('empty').hidden=items.length>0;
    if(!items.length){
      if(filtered())empty('没有符合筛选条件的照片','可查看本组全部年份和来源。','清空筛选',resetFilters);
      else if(reviewBatch&&!Object.keys(views).some(k=>r.counts[k]))
        empty('本批暂无待复核照片','可返回本批照片查看收录结果。','返回本批',()=>config.onExit?.());
      else if(view==='done'&&folder)empty('暂无「'+folders[folder]+'」记录','可以回到已复核总览，查看其他照片。','返回已复核',()=>navigate('done'));
      else if(view==='done')empty('暂无复核记录','手动分类、核对地点、时间或题材后，可在这里查看和更正。');
      else if(view==='time')empty('暂无需要确定时间的照片','可在「已复核 · 时间」回看或更正之前的决定。');
      else if(view==='theme')empty('暂无待确认题材的照片','已手动确认的题材可在「已复核 → 题材」中查看。');
      else empty('本组暂时没有待核对的照片',embedded?'可在左侧「我的相册 → 全部照片」查找其他照片。':'可在照片库的「我的相册 → 全部照片」查找其他照片。');
    }
    if(!keepSelection)chosen.clear();
    else for(const row of items)if(chosen.has(row.id))chosen.set(row.id,row);
    mark();
    $('scroll').scrollTop=reset?0:scroll;
    host.dataset.ready='true';return true;
  }catch(e){
    if(seq!==listSeq)return false;
    items=[];total=0;page=1;chosen.clear();canUndo=false;
    $('gallery').replaceChildren();mark();$('count').textContent='';$('pageText').textContent='—';
    empty('暂时无法读取照片库',e.message,'重试',()=>load(target));
    return false;
  }finally{
    if(seq===listSeq){loading=false;controls();$('gallery').setAttribute('aria-busy','false')}
  }
}
function resetFilters(){
  $('timeFilter').value=$('year').value=$('source').value=$('search').value='';return load();
}
function navigate(next){
  if(!visible||busy)return;
  view=Object.hasOwn(views,next)?next:'portrait';
  folder='';
  return resetFilters();
}
function selectFolder(next){
  if(view!=='done'||!visible||busy)return;
  folder=next===folder?'':next;
  return load();
}
function closeViewer(){
  detailSeq++;active=null;
  $('viewer').close();$('photo').removeAttribute('src');
  if(singleId){
    singleId=0;$('viewer').removeAttribute('data-single');
    if(config.onExit){config.onExit();return}
  }
  $('gallery').querySelectorAll('.card')[position]?.focus({preventScroll:true});
}
function resetZoom(){
  magnified=false;drag=null;dx=dy=0;
  $('canvas').classList.remove('zoom');$('photo').style.transform='';
  $('magnify').querySelector('span').textContent='放大';
}
function transform(){
  const rect=$('canvas').getBoundingClientRect();
  dx=Math.max(-rect.width*.66,Math.min(rect.width*.66,dx));
  dy=Math.max(-rect.height*.66,Math.min(rect.height*.66,dy));
  $('photo').style.transform='translate('+dx+'px,'+dy+'px) scale(2.32)';
}
function zoom(e){
  if(magnified)return resetZoom();
  if(!$('photo').hasAttribute('src'))return;
  magnified=true;
  const rect=$('canvas').getBoundingClientRect();
  if(e){dx=(rect.x+rect.width/2-e.clientX)*1.32;dy=(rect.y+rect.height/2-e.clientY)*1.32}
  $('canvas').classList.add('zoom');
  $('magnify').querySelector('span').textContent='还原';transform();
}
function showMeta(o){
  const heading=textNode('div','','line');
  const theme=themeView(),label=theme?(o.theme?(o.themeManual?'手动题材':'自动题材')+' · '+themeName(o):'题材待定'):o.manual?'手动分类':'自动判断';
  heading.append(textNode('span',label,'badge'+((theme?o.themeManual:o.manual)?' green':'')),
    textNode('span',o.pick?'已入选':'未入选','badge'+(o.pick?' green':'')));
  const info=$('details');
  const dateHint=o.confirmedTime?'人工确认 · '+calendarText(o.confirmedTime):
    o.taken?'原始时间 · '+calendarText(o.taken):
    o.year?'文件名线索 '+o.year+' 年 · 拍摄日期未知':'拍摄日期未知';
  info.replaceChildren(heading,textNode('h2',choices[o.decision]||o.manualKind||o.kind||'待核对'),textNode('span',dateHint+' · '+source(o),'metadata'));
  if(!theme&&o.person)info.append(textNode('p',o.person,'person'));
  if(!theme&&o.reason&&o.reason!==o.person)info.append(textNode('p',o.reason));
  $('fileName').textContent=o.name||'';$('fileName').title=o.name||'';
  const location=locationInfo(o);
  $('placeState').textContent=location.status;
  $('placeState').dataset.kind=location.kind;
  $('placeName').textContent=theme&&!location.prefill?'地点未确认':location.title;
  $('placeHint').textContent=location.hint;
  $('placeHint').hidden=theme||!location.hint;
  $('viewer').querySelector('[data-place]').hidden=theme;
  const timeButton=$('viewer').querySelector('[data-time]');
  timeButton.hidden=theme||!canEditTime(o);
  timeButton.querySelector('span').textContent=o.taken||o.confirmedTime?'修改时间':'确定时间';
  if(o.timeEligible&&o.albumTitle)info.append(textNode('p','旅行故事 · '+o.albumTitle));
  $('viewer').querySelector('[data-choice=auto]').hidden=theme||!o.manual;
  reviewChoices('viewer',theme);
  $('actionTitle').textContent=theme?'选择题材':'照片收录';
  showThemeLevel(theme&&!themeHistory()&&canEditTheme(o)?o.theme:'');
  $('actionHint').textContent=theme?(!canEditTheme(o)?'照片状态已更新，请返回列表刷新。':
    themeHistory()?'选择新题材后返回列表，可撤销上次操作。':o.terrainPending?
      '主要看山峰、峡谷或岩壁，选「峰峦奇境」。主要看草坡、林海、沙丘或公路，选「旷野大地」。':
      '带箭头的题材需选择子类。确认后自动查看下一张，可返回列表撤销。'):
    '收录后加入精选。地点单独核对，不自动记为到访。';
  $('viewer').querySelectorAll('.reviewChoices [data-choice]').forEach(b=>
    b.setAttribute('aria-pressed',String(o.decision===b.dataset.choice)));
}
// A photo opened from the library may appear in no pending list. Preserve filters, page and scroll position.
async function openOne(id){
  if(!Number.isSafeInteger(id)||id<=0||!started||busy||$('viewer').open)return false;
  const ready=firstLoad||((visible&&!loading)||show());
  const at=cycle;
  if(!await ready||!visible||cycle!==at||busy||loading||$('viewer').open)return false;
  return openPhoto(null,id);
}
async function openPhoto(index,directId=0){
  if(!visible)return false;
  clearTimeout(searchTimer);
  const item=directId?items.find(o=>o.id===directId):items[index];
  if(!item&&!directId)return false;
  const id=directId||item.id;
  const seq=++detailSeq;
  singleId=directId;
  if(!singleId)position=index;
  active=null;resetZoom();
  $('viewer').toggleAttribute('data-single',!!singleId);
  $('back').querySelector('span').textContent=singleId?'返回照片库':'返回';
  $('counter').textContent=singleId?'人工复核':count((page-1)*size+index+1)+' / '+count(total);
  $('viewer').querySelector('.reviewPanel').scrollTop=0;
  $('details').toggleAttribute('data-placeholder',!item);
  if(item)showMeta(item);
  else{
    $('fileName').textContent=$('fileName').title='';
    $('details').replaceChildren(textNode('p','正在读取照片信息…'));
  }
  const img=$('photo'),thumb=imageURL(item?.thumb);
  img.hidden=!thumb;if(thumb)img.src=thumb;else img.removeAttribute('src');
  $('imageTip').textContent=thumb?'':'正在读取预览…';
  if(!$('viewer').open)$('viewer').showModal();
  controls();
  try{
    const r=await call('detail',{id});
    if(seq!==detailSeq||!$('viewer').open)return false;
    if(r.item?.id!==id)throw Error('照片已变动，请返回并刷新列表。');
    active=r.item;showMeta(active);$('details').removeAttribute('data-placeholder');
    const src=imageURL(r.preview)||imageURL(active.thumb)||thumb;
    img.hidden=!src;if(src)img.src=src;
    $('imageTip').textContent=src?'':'预览不可用';
    return true;
  }catch(e){
    if(seq!==detailSeq)return false;
    if(!item)$('details').replaceChildren(textNode('p',e.message));
    $('imageTip').textContent='';toast(e.message,true);
    return false;
  }finally{if(seq===detailSeq)controls()}
}
async function move(step){
  if(!visible||busy||loading||singleId)return;
  const index=position+step;
  if(index>=0&&index<items.length)return openPhoto(index);
  const dest=page+step;
  if(dest<1||dest>pages())return;
  detailSeq++;active=null;
  const at=cycle,ok=await load(dest,true,true);
  if(at!==cycle||!visible)return;
  if(ok&&items.length)openPhoto(step<0?items.length-1:0);
  else closeViewer();
}
function ids(){return $('viewer').open?(active?[active.id]:[]):[...chosen.keys()]}
function selectedRows(){return $('viewer').open?[active]:[...chosen.values()]}
async function save(action,payload,message,stay=false){
  if(!visible||busy||loading)return;
  const at=cycle;
  const inViewer=$('viewer').open,previous=active?.id,oldPage=page;
  let exitAfterSave=false;
  busy=true;controls();
  try{
    await call(action,payload);
    if(config.onChange)Promise.resolve().then(()=>config.onChange()).catch(()=>{});
    if(!visible||at!==cycle)return;
    if($('placeDialog').open)$('placeDialog').close();
    if($('timeDialog').open)closeTime();
    const ok=await load(page,false);
    if(!visible||at!==cycle)return;
    if(inViewer&&singleId){
      if(stay)await openPhoto(null,singleId);
      else exitAfterSave=true;
    }else if(inViewer){
      if(!items.length||!ok||view==='done'&&(!stay||!items.some(x=>x.id===previous)))closeViewer();
      else{
        const index=items.findIndex(x=>x.id===previous);
        if(stay&&index>=0)await openPhoto(index);
        else if(!stay&&index>=0&&items[index+1])await openPhoto(index+1);
        else if(!stay&&index>=0&&page<pages()){
          const next=await load(page+1);
          if(!visible||at!==cycle)return;
          if(next&&items.length)await openPhoto(0);else closeViewer();
        }else if(index<0&&page===oldPage&&items[position])await openPhoto(position);
        else closeViewer();
      }
    }
    if(at===cycle&&!exitAfterSave)toast(ok?message:'已保存，请重新读取列表。',!ok);
  }catch(e){if(at===cycle)toast(e.message,true)}
  finally{
    busy=false;
    if(visible&&at===cycle&&exitAfterSave)closeViewer();
    if(visible)controls();
  }
}
async function classify(choice){
  if(!visible||busy||loading||$('confirm').open||(themeView()&&choice!=='exclude'))return;
  // Opening the time dialog from a card can target different photos from the list selection.
  const targetsNow=timeEdit?timeEdit.ids:$('placeDialog').open?targets:ids();
  const rows=timeEdit?timeEdit.rows:selectedRows();
  const selected=choice==='exclude'?targetsNow.filter(id=>rows.some(row=>row?.id===id&&row.decision!=='exclude')):targetsNow;
  if(!selected.length){
    if(targetsNow.length&&choice==='exclude')toast('已设为不收录，原片保留。');
    return;
  }
  if(targetsNow.length>1||choice==='auto'){
    const hint=choice==='exclude'?'将从精选中移除，原片保留。':choice==='auto'?'手动分类将恢复为自动判断。':'会按此分类加入精选。';
    if(!await ask(choices[choice]+'？','本次操作涉及 '+selected.length+' 张照片。'+hint+'手动地点不变。'))return;
  }
  save('edit',{ids:selected,choice},choice==='exclude'?'已将 '+selected.length+' 张照片设为不收录，可返回列表撤销':'已更新 '+selected.length+' 张照片');
}
async function chooseTheme(theme,detail=''){
  if(!visible||busy||loading||!themeView()||!Object.hasOwn(themes,theme))return;
  if(hasDetails(theme)?!themeDetails[theme].includes(detail):!!detail)return;
  const selected=ids(),rows=selectedRows();
  if(!selected.length||rows.length!==selected.length||!rows.every(canEditTheme))return;
  const label=detail?theme+' · '+detail:theme;
  if(themeHistory()&&rows.every(r=>themeOf(r)===theme&&(r.themeDetail||'')===detail)){
    toast('当前题材已是「'+label+'」');return;
  }
  if(selected.length>1&&!await ask('将 '+selected.length+' 张照片归入「'+label+'」？',
    themeHistory()?'将替换之前确认的题材，保留原来的照片分类。':'这些照片会从题材确认列表移至「已复核 → 题材」。'))return;
  await save('edit',{ids:selected,theme,...(detail?{detail}:{})},'已将 '+selected.length+' 张照片归入「'+label+'」');
}
$('batchTheme').onchange=()=>{
  const key=$('batchTheme').value;
  $('batchDetail').hidden=!hasDetails(key);
  options($('batchDetail'),[['','选择子类'],...(themeDetails[key]||[]).map(s=>[s,s])],'');
  controls();
};
$('batchDetail').onchange=controls;
$('applyTheme').onclick=()=>chooseTheme($('batchTheme').value,$('batchDetail').value);
// Bind date decisions to this selection. Album suggestions and filenames are hints. Browsing alone never commits an edit.  时间决定绑定本次选中的照片。推荐相册和文件名日期只供参考，查看和翻页不提交决定。
function closeTime(){
  timeEdit=null;
  const dialog=$('timeDialog');
  dialog.removeAttribute('inert');dialog.close();
  $('timePhoto').removeAttribute('src');
  $('timeAlbums').replaceChildren();$('timeSelected').replaceChildren();
}
function timeTab(manual){
  if(!manual&&timeEdit?.manualOnly)return;
  $('timeByAlbum').setAttribute('aria-pressed',String(!manual));
  $('manualTime').setAttribute('aria-pressed',String(manual));
  $('timeForm').hidden=!manual;$('timeAlbumGroup').hidden=manual;
  root.querySelector('.timeBody').scrollTop=0;
  if(manual)$('timeYear').focus({preventScroll:true});
}
function numberOptions(limit,suffix){
  return [['','不确定'],...Array.from({length:limit},(_,i)=>[String(i+1),i+1+suffix])];
}
const clockFields=['timeHour','timeMinute','timeSecond'];
function updateClock(){
  for(const id of clockFields){
    $(id).disabled=$('timeClock').hidden||!$('timeDay').value;
    if($(id).disabled)$(id).value='';
  }
}
function timeDays(value=$('timeDay').value){
  const month=Number($('timeMonth').value),year=Number($('timeYear').value);
  const limit=month?new Date(year>=1900?year:2000,month,0).getDate():0;
  const days=numberOptions(limit,'日');
  // Keep day, hour and minute when editing year or month. Ask the user to resolve conflicts such as leap days.
  if(month&&Number(value)>limit)days.push([String(value),value+'日（无效）']);
  options($('timeDay'),days,String(value||''));
  $('timeDay').disabled=!month;
  updateClock();
}
function setTimeInputs(value){
  const [year='',month,day,...clock]=timeParts(value);
  $('timeYear').value=year;
  options($('timeMonth'),numberOptions(12,'月'),String(Number(month)||''));
  timeDays(Number(day));
  clockFields.forEach((id,i)=>$(id).value=clock[i]||'');
  $('timeError').hidden=true;
}
function imageIn(container,data,label='暂无预览'){
  const url=imageURL(data);
  if(!url){container.textContent=label;return;}
  const image=new Image();image.alt='';image.loading='lazy';image.src=url;
  container.append(image);
}
function timePhotoAt(i){
  const t=timeEdit;
  if(!t||!t.rows[i]||busy)return;
  const row=t.rows[i],multi=t.rows.length>1;
  const photo=$('timePhoto'),missing=$('timeMissing');
  const token=++t.token;
  t.pos=i;
  $('timeCount').textContent=multi?'批量核对　'+(i+1)+' / '+t.rows.length:'单张核对';
  $('timePlace').textContent=place(row)||row.timeCity||'地点未确认';
  $('timeFile').textContent=[row.name,row.dateHint?'文件名线索 '+row.dateHint:''].filter(Boolean).join(' · ');
  $('timeFile').title=$('timeFile').textContent;
  $('timePrev').hidden=$('timeNext').hidden=!multi;
  $('timePrev').disabled=i===0;$('timeNext').disabled=i===t.rows.length-1;
  for(const [j,b] of [...$('timeSelected').children].entries()){
    b.setAttribute('aria-pressed',String(i===j));
    if(i===j)b.scrollIntoView({block:'nearest',inline:'nearest'});
  }
  const show=(src,text)=>{
    photo.hidden=!src;missing.hidden=!!src;missing.textContent=text;
    if(src)photo.src=src;else photo.removeAttribute('src');
  };
  const thumb=imageURL(row.thumb);
  if(t.preview){show(t.preview,'');return;}
  show(thumb,'正在读取预览…');
  call('detail',{id:row.id}).then(r=>{
    if(timeEdit!==t||token!==t.token||r.item?.id!==row.id)return;
    show(imageURL(r.preview)||imageURL(r.item.thumb)||thumb,'预览不可用');
  }).catch(()=>{
    if(timeEdit===t&&token===t.token)show(thumb,'预览不可用');
  });
}
function stepTime(delta){
  if(timeEdit)timePhotoAt(timeEdit.pos+delta);
}
function timeButton(text,attr,fn){
  const b=textNode('button',text);b.type='button';
  b.setAttribute('data-'+attr,'');b.onclick=fn;return b;
}
function albumCard(album,t){
  const box=textNode('div','','timeAlbum'+(album.current?' current':''));
  box.dataset.album=album.id;
  const more=timeButton('','expand',()=>{
    if(photos.hidden)loadPage(1);
    else{serial++;photos.hidden=true;more.setAttribute('aria-expanded','false');}
  });
  more.setAttribute('aria-expanded','false');
  more.title='展开或收起相册照片';
  const cover=textNode('span','','timeCover'),summary=textNode('span','','timeSummary');
  imageIn(cover,album.thumb,'无封面');
  summary.append(textNode('strong',album.title),
    textNode('small',[album.dates,count(album.count)+' 张'].filter(Boolean).join(' · ')));
  const chevron=textNode('i','');chevron.innerHTML=icon('right');
  more.append(cover,summary,chevron);
  const match=textNode('div','','timeMatch'),reason=textNode('p',album.reason||'同城相册');
  if(album.current)reason.prepend(textNode('span','当前相册','currentMark'));
  const assign=timeButton('归入此相册','assign',()=>decideTime({mode:'assign',album:album.id},album));
  match.append(reason,assign);
  const photos=textNode('div','','timeThumbs');photos.hidden=true;
  box.append(more,match,photos);
  let serial=0;
  async function loadPage(page){
    const token=++serial;
    more.setAttribute('aria-expanded','true');
    photos.hidden=false;photos.replaceChildren(textNode('p','正在读取相册…'));
    try{
      const r=await call('timePhotos',{ids:t.ids,album:album.id,page});
      if(t!==timeEdit||token!==serial)return;
      photos.replaceChildren();
      for(const row of r.items){
        const frame=textNode('span','');
        frame.title=calendarText(row.confirmedTime||row.taken)||'拍摄时间未知';
        imageIn(frame,row.thumb,'无预览');photos.append(frame);
      }
      if(!r.items.length)photos.append(textNode('p','暂无可用照片'));
      const pages=Math.ceil(r.total/(r.size||12));
      if(pages>1){
        const pager=textNode('div','','line');
        const prev=timeButton('上一页','previous-page',()=>loadPage(page-1));
        const next=timeButton('下一页','next-page',()=>loadPage(page+1));
        prev.disabled=page<=1;next.disabled=page>=pages;
        pager.append(prev,textNode('span',page+' / '+pages),next);photos.append(pager);
      }
    }catch(e){
      if(t===timeEdit&&token===serial)photos.replaceChildren(textNode('p',e.message));
    }
  }
  return box;
}
async function recommend(t){
  const list=$('timeAlbums');
  list.replaceChildren(textNode('p','正在匹配同城相册…'));
  try{
    const result=await call('timeOptions',{ids:t.ids});
    if(t!==timeEdit)return;
    list.replaceChildren(...result.albums.map(album=>albumCard(album,t)));
    if(!result.albums.length){
      list.append(textNode('p','暂无合适的同城相册，可以手动确定时间，或等想起来再处理。'));
    }
  }catch(e){
    if(t===timeEdit)list.replaceChildren(textNode('p',e.message),timeButton('重试','retry-time',()=>recommend(t)));
  }
}
function openTime(rows){
  if(!visible||busy||loading||!rows.length||timeEdit)return;
  const many=rows.length>1,first=rows[0];
  if(many?rows.some(row=>!row.timeEligible||row.timeOverride):!canEditTime(first)){
    toast('批量核对只适用于已入选且缺少原始时间的照片。其他照片请单张修改。',true);return;
  }
  if(many&&(!first.timeCity||rows.some(r=>r.timeCity!==first.timeCity))){
    toast('请按城市分别选择照片。未确定城市的照片可单张核对。',true);return;
  }
  const previous=first.timeOverride?first.previousTime:first.taken;
  const t=timeEdit={rows,ids:rows.map(r=>r.id),token:0,pos:0,previous,manualOnly:!first.timeEligible||!!first.timeOverride,
    preview:$('viewer').open?imageURL($('photo').getAttribute('src')):''};
  const status=many?first.timeCity+' · '+rows.length+' 张照片':
    first.confirmedTime?'人工确认 · '+calendarText(first.confirmedTime):
    first.taken?'原始时间 · '+calendarText(first.taken):
    [timeStates[first.timeStatus]||'时间待定',first.albumTitle].filter(Boolean).join(' · ');
  $('timeStatus').textContent=status;
  $('timeTitle').textContent=many?'批量确定时间':first.taken||first.confirmedTime?'修改拍摄时间':'确定时间';
  root.querySelector('.timeTabs').hidden=root.querySelector('.timeFoot').hidden=t.manualOnly;
  $('timeClock').hidden=many;
  $('excludeTime').querySelector('span').textContent=many?'不收录 ('+rows.length+')':'不收录';
  $('timeHint').textContent=many?'所选照片将采用同一个决定。可在左侧切换预览，确认是否属于同一次旅行。':
    first.timeOverride&&previous&&previous!==first.taken?'校正前 · '+calendarText(previous):
    first.taken?(first.confirmedTime?'原始时间 · '+calendarText(first.taken):'核对下方时间，修改后可以恢复原始时间。'):
    first.dateHint?'文件名日期 '+first.dateHint+'，仅作线索。':'原片缺少拍摄时间，确认前不会补填日期。';
  $('resetTime').hidden=!rows.some(resolvedTime);
  $('resetTime').textContent=!t.manualOnly?'恢复自动':!previous?'清除手动时间':
    previous===first.taken?'恢复原始时间':'恢复校正前时间';
  $('fillTimeHint').hidden=many||!!first.taken||!/^\d{4}(-\d{2}){0,2}$/.test(first.dateHint||'');
  $('fillTimeHint').textContent='使用文件名日期 '+(first.dateHint||'');
  setTimeInputs(many?'':first.confirmedTime||first.taken);
  const strip=$('timeSelected');strip.hidden=!many;strip.replaceChildren();
  if(many)rows.forEach((row,i)=>{
    const button=timeButton('','time-photo',()=>timePhotoAt(i));
    button.setAttribute('aria-label','查看第 '+(i+1)+' 张照片');
    button.title=row.name||'';imageIn(button,row.thumb,String(i+1));strip.append(button);
  });
  timeTab(t.manualOnly||(!many&&!!first.confirmedTime));
  $('timeDialog').showModal();
  timePhotoAt(0);
  if(!t.manualOnly)recommend(t);
}
async function decideTime(time,album){
  const t=timeEdit;
  if(!t||busy||loading||$('confirm').open)return;
  if(t.manualOnly&&!['confirm','reset'].includes(time.mode))return;
  const info={
    assign:['确认相册归属？','归入「'+(album?.title||'')+'」，只确认相册归属，不填写拍摄日期。','已确认相册归属'],
    confirm:['确认时间为 '+calendarText(time.value)+'？','只保存你填写的时间精度，不改写原片。','已确认时间'],
    separate:['不归入以上相册？','单独保留所选照片，不填写拍摄日期。','已单独保留'],
    defer:['暂时无法确定？','保留在「确定时间」中，稍后再核对。','已留待核对'],
    reset:t.manualOnly?(t.previous?
      [$('resetTime').textContent+'？','清除本次校正，恢复为 '+calendarText(t.previous)+'。','已恢复为 '+calendarText(t.previous)]:
      ['清除手动时间？','清除后，这张照片的拍摄时间将显示为未知。','已清除手动时间']):
      ['恢复自动判断？','清除手动时间和相册决定，按现有线索重新整理。','已恢复自动判断']
  }[time.mode];
  const replace=time.mode!=='reset'&&t.rows.some(resolvedTime)?
    (t.manualOnly?'\n将更新这张照片的手动时间。':'\n将替换所选照片之前的手动时间或归属。'):'';
  if(!await ask(info[0],'共 '+t.ids.length+' 张照片。'+info[1]+replace)||t!==timeEdit)return;
  await save('edit',{ids:t.ids,time},info[2],true);
}
function submitTime(e){
  e.preventDefault();
  const fail=message=>{
    $('timeError').textContent=message;
    $('timeError').hidden=false;
  };
  const y=$('timeYear').value.trim(),m=$('timeMonth').value,d=$('timeDay').value;
  const two=n=>String(n).padStart(2,'0');
  let value=[y,m&&two(m),d&&two(d)].filter(Boolean).join('-');
  if(!/^\d{4}$/.test(y)||Number(y)<1900)return fail('请填写 1900 年至今的四位年份。');
  if(d&&Number(d)>new Date(Number(y),Number(m),0).getDate())return fail('所选月份没有这一天，请核对日期。');
  const [h,min,s]=clockFields.map(id=>$(id).value.trim());
  if(h||min||s){
    if(!d||timeEdit.rows.length!==1)return fail('请先为单张照片选好完整日期。');
    const valid=(n,max)=>/^\d{1,2}$/.test(n)&&Number(n)<=max;
    if(!valid(h,23)||!valid(min,59)||s&&!valid(s,59))return fail('时和分需一起填写。时为 0–23，分和秒为 0–59，秒可留空。');
    value+='T'+[h,min,s].filter(Boolean).map(two).join(':');
  }
  const now=new Date();
  const current=[now.getFullYear(),two(now.getMonth()+1),two(now.getDate())].join('-')+'T'+
    [now.getHours(),now.getMinutes(),now.getSeconds()].map(two).join(':');
  if(value>current)return fail('拍摄时间不能晚于当前时间。');
  $('timeError').hidden=true;
  decideTime({mode:'confirm',value});
}
root.querySelectorAll('[data-time]').forEach(b=>b.onclick=()=>openTime(selectedRows()));
$('closeTime').onclick=()=>{if(!busy)closeTime()};
$('timeDialog').oncancel=e=>{e.preventDefault();if(!busy)closeTime()};
$('timePrev').onclick=()=>stepTime(-1);
$('timeNext').onclick=()=>stepTime(1);
$('timeByAlbum').onclick=()=>timeTab(false);
$('manualTime').onclick=()=>timeTab(true);
$('timeYear').oninput=()=>timeDays();
$('timeMonth').onchange=()=>timeDays();
$('timeDay').onchange=()=>timeDays();
$('timeForm').oninput=()=>{$('timeError').hidden=true};
$('fillTimeHint').onclick=()=>{if(timeEdit?.rows.length===1)setTimeInputs(timeEdit.rows[0].dateHint)};
$('timeForm').onsubmit=submitTime;
$('resetTime').onclick=()=>decideTime({mode:'reset'});
$('timeDefer').onclick=()=>decideTime({mode:'defer'});
$('timeSeparate').onclick=()=>decideTime({mode:'separate'});
function cities(value=''){
  const list=provinces[$('province').value]||[];
  options($('city'),[['','暂不指定'],...list.filter(Boolean).map(v=>[v,v])],value);
  $('city').disabled=!list.length;
}
function locationForm(){
  if(!visible||busy||loading)return;
  targets=ids();if(!targets.length)return;
  const rows=selectedRows();
  const one=targets.length===1&&rows.length===1?rows[0]:null;
  const info=one?locationInfo(one):null,fill=info?.prefill?one:null;
  $('placeTitle').textContent='核对拍摄地点 · '+targets.length+' 张';
  $('excludePlace').hidden=rows.every(row=>row.decision==='exclude');
  $('excludePlace').querySelector('span').textContent=targets.length>1?'批量不收录':'不收录';
  const note=$('placeNote');
  if(one){
    note.dataset.kind=info.kind;
    const label=info.estimated?info.confidence:info.prefill?info.status:'';
    note.replaceChildren(textNode('strong',[info.title,label].filter(Boolean).join(' · ')));
    if(info.hint)note.append(textNode('span',info.hint));
  }else{
    const mixed=rows.some(r=>locationInfo(r).conflict)||new Set(rows.map(place).filter(Boolean)).size>1;
    note.dataset.kind=mixed?'conflict':'batch';
    note.replaceChildren(textNode('strong',mixed?'地点线索不一致，请先核对每张照片。':'请确认这些照片拍摄于同一地点。'),
      textNode('span','批量核对不预填地点，请手动选择共同地点。'));
    if(rows.some(r=>r.manualPlace||r.gps))note.append(textNode('span','所选照片中有已确认地点或原片定位，保存会更新本地手动地点。'));
  }
  options($('province'),[['','请选择省级区域'],...Object.keys(provinces).map(v=>[v,v])],fill?.province||'');
  cities(fill?.city||'');
  for(const key of ['area','spot']){
    $(key).value=fill?.[key]||'';
    $(key).dataset.estimate=info?.estimated?$(key).value:'';
  }
  $('clearPlace').hidden=!rows.some(row=>row.clearable)||rows.some(row=>row.manualPlace&&!row.clearable);
  $('placeDialog').showModal();
}
async function saveLocation(clear){
  if(busy||loading||!targets.length)return;
  const value=clear?null:Object.fromEntries(['province','city','area','spot'].map(k=>[k,$(k).value.trim()]));
  if(clear||targets.length>1){
    const explain=clear?'仅清除本工具写入的人工地点，已有自动线索仍可查看。':'这组照片将使用相同的手动地点，会替换原手动地点。';
    if(!await ask(clear?'清除手动地点？':'确认地点为 '+place(value)+'？','涉及 '+targets.length+' 张照片。'+explain))return;
  }
  save('edit',{ids:targets,place:value},clear?'已清除手动地点':'已确认 '+targets.length+' 张照片的地点',true);
}
root.querySelectorAll('[data-view]').forEach(b=>b.onclick=()=>navigate(b.dataset.view));
root.querySelectorAll('[data-folder]').forEach(b=>b.onclick=()=>selectFolder(b.dataset.folder));
$('onlyExcluded').onchange=e=>selectFolder(e.target.checked?'excluded':'');
root.querySelectorAll('[data-choice]').forEach(b=>b.onclick=e=>{if(e.detail<2)classify(b.dataset.choice)});
$('excludePlace').onclick=$('excludeTime').onclick=()=>classify('exclude');
root.querySelectorAll('[data-place]').forEach(b=>b.onclick=locationForm);
root.querySelectorAll('[data-dismiss]').forEach(b=>b.onclick=()=>$('placeDialog').close());
function clearEstimatedDetails(){
  for(const field of [$('area'),$('spot')]){
    if(field.dataset.estimate&&field.value===field.dataset.estimate)field.value='';
    field.dataset.estimate='';
  }
}
$('province').onchange=()=>{cities();clearEstimatedDetails()};
$('city').onchange=clearEstimatedDetails;
$('placeForm').onsubmit=e=>{e.preventDefault();saveLocation(false)};
$('clearPlace').onclick=()=>saveLocation(true);
$('timeFilter').onchange=$('source').onchange=$('year').onchange=()=>load();
$('search').oninput=e=>{
  clearTimeout(searchTimer);
  if(!e.isComposing)searchTimer=setTimeout(()=>load(),300);
};
$('refresh').onclick=()=>load(page,false);
$('prevPage').onclick=()=>load(page-1,true,true);$('nextPage').onclick=()=>load(page+1,true,true);
$('clear').onclick=()=>{chosen.clear();mark()};
$('selectPage').onchange=e=>selectRows(items,e.target.checked);
$('undo').onclick=async()=>{
  if(!busy&&await ask('撤销上次核对？','将撤销最近一次保存的照片分类、地点、时间或题材操作。批量保存的照片会一起撤销。'))
    save('undo',{},'已撤销上次操作');
};
$('viewer').oncancel=e=>{e.preventDefault();if(!busy&&!loading)closeViewer()};
$('placeDialog').oncancel=e=>{if(busy)e.preventDefault()};
$('back').onclick=closeViewer;
$('prev').onclick=()=>move(-1);$('next').onclick=()=>move(1);
$('skip').onclick=()=>{if($('next').disabled)closeViewer();else move(1)};
$('magnify').onclick=()=>zoom();
$('photo').onerror=()=>{$('imageTip').textContent='预览不可用'};
$('canvas').onpointerdown=e=>{
  if(e.button!==0)return;
  $('canvas').setPointerCapture(e.pointerId);drag={x:e.clientX,y:e.clientY,dx,dy};
};
$('canvas').onpointermove=e=>{
  if(!magnified||!drag)return;
  dx=drag.dx+e.clientX-drag.x;dy=drag.dy+e.clientY-drag.y;transform();
};
$('canvas').onpointerup=e=>{
  if(drag&&Math.hypot(drag.x-e.clientX,drag.y-e.clientY)<5)zoom(e);
  drag=null;
};
$('canvas').onpointercancel=$('canvas').onlostpointercapture=()=>drag=null;
root.addEventListener('keydown',e=>{
  if(!visible||busy||loading||$('confirm').open||$('placeDialog').open)return;
  if($('timeDialog').open){
    if(!['INPUT','SELECT'].includes(e.target.tagName)&&['ArrowLeft','ArrowRight'].includes(e.key)){
      e.preventDefault();stepTime(e.key==='ArrowLeft'?-1:1);
    }
    return;
  }
  if(e.ctrlKey&&e.key.toLowerCase()==='f'&&!$('viewer').open){
    e.preventDefault();$('search').focus();$('search').select();return;
  }
  if($('viewer').open&&['ArrowLeft','ArrowRight'].includes(e.key)){
    e.preventDefault();move(e.key==='ArrowLeft'?-1:1);
  }
});
function hide(){
  if(!visible)return;
  visible=false;cycle++;detailSeq++;listSeq++;
  loading=false;firstLoad=null;
  clearTimeout(searchTimer);clearTimeout(toastTimer);
  decline?.();
  if(timeEdit)closeTime();
  for(const dlg of ['confirm','placeDialog','viewer'])if($(dlg).open)$(dlg).close();
  singleId=0;$('viewer').removeAttribute('data-single');
  $('toast').hidden=true;$('photo').removeAttribute('src');
  active=null;targets=[];chosen.clear();resetZoom();mark();
  if(reviewBatch){
    reviewBatch=0;firstInBatch=false;view='portrait';page=1;folder='';
    $('timeFilter').value=$('year').value=$('source').value=$('search').value='';
  }
  main.hidden=true;host.dataset.ready='false';
}
function show(next){
  if(visible&&busy)return Promise.resolve(false);
  if(visible&&firstLoad&&(!next||next===view||next===reviewBatch))return firstLoad;
  if(visible&&$('viewer').open)return Promise.resolve(false);
  if(typeof next==='number'){
    if(!Number.isSafeInteger(next)||next<=0)return Promise.resolve(false);
    reviewBatch=next;firstInBatch=true;next='portrait';
  }
  if(!visible){
    visible=true;cycle++;main.hidden=false;
    if(embedded)$('viewTitle').focus({preventScroll:true});
  }
  if(next)return navigate(next);
  return load(page,false);
}
function start(){
  if(started||(!config.call&&!window.pywebview?.api?.call))return;
  started=true;firstLoad=show(config.initialBatch||config.initialView||'portrait');firstLoad.finally(()=>firstLoad=null);
}
const api={show,hide,openOne,isBusy:()=>busy};
instances.set(root,api);
empty('正在读取照片库…');
if(!embedded)window.addEventListener('pywebviewready',start,{once:true});
start();
return api;
};
if(document.querySelector('#placeDialog')&&document.querySelector('#year')&&
   document.querySelector('nav [data-view="portrait"]'))window.mountPhotoReview();
})();
````

</details>

<details>
<summary><code>review_ui/index.html</code></summary>

````html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="color-scheme" content="dark">
  <title>山河拾光 · 照片核对</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <aside id="rail">
    <div class="brand">
      <svg viewBox="0 0 52 48" fill="none" aria-hidden="true">
        <circle cx="38" cy="11" r="6.8" fill="#eac88f"/>
        <path d="M2 33 19 7l10 16 5-6 16 16M11 31l8-13 7 10m-2-4-6 9m15-16 5 13m-34 8c14 1 18-3 29-1l13 1M16 43l18-1" stroke="currentColor" stroke-linejoin="round" stroke-linecap="round" stroke-width="1.8"/>
      </svg>
      <div><strong>山河拾光</strong><small>我的中国旅行足迹</small></div>
    </div>
    <nav aria-label="核对范围">
      <h2>核对范围</h2>
      <button data-view="portrait" aria-current="page"><i data-icon="person"></i>人物待确认<small></small></button>
      <button data-view="landscape"><i data-icon="mountain"></i>风景待确认<small></small></button>
      <button data-view="place"><i data-icon="pin"></i>地点待确认<small></small></button>
      <button data-view="time"><i data-icon="calendar"></i>确定时间<small></small></button>
      <button data-view="theme"><i data-icon="tag"></i>题材确认<small></small></button>
      <button data-view="done"><i data-icon="verify"></i>已复核<small></small></button>
    </nav>
    <footer><i data-icon="lock"></i>本机处理 · 原片只读</footer>
  </aside>
  <main>
    <header>
      <div class="crumb">照片库 <i data-icon="right"></i><strong>人工核对</strong></div>
      <label class="search"><i data-icon="search"></i><input id="search" type="search" maxlength="120" aria-label="搜索日期、地点、文件名或判断依据" placeholder="搜索日期、地点、文件名或依据"></label>
      <button id="undo" disabled><i data-icon="undo"></i>撤销上次</button>
      <button class="iconBtn" id="refresh" aria-label="刷新列表" title="刷新列表"><i data-icon="refresh"></i></button>
    </header>
    <section class="intro">
      <div class="line">
        <h1 id="viewTitle">人物待确认</h1><span id="count"></span>
        <strong class="badge green" id="reviewScope" hidden></strong>
        <div class="spacer"></div>
        <select id="timeFilter" aria-label="归册状态" hidden><option value="">全部状态</option></select>
        <select id="year" aria-label="年份"><option value="">全部年份</option></select>
        <select id="source" aria-label="来源"><option value="">全部来源</option><option value="cloud">百度网盘</option><option value="phone">手机 Camera</option><option value="local">本地导入</option></select>
      </div>
      <div id="doneFolders" role="group" aria-label="已复核子目录" hidden>
        <button data-folder="portrait" aria-pressed="false"><i data-icon="person"></i>单人照<small></small></button>
        <button data-folder="landscape" aria-pressed="false"><i data-icon="mountain"></i>风景<small></small></button>
        <button data-folder="place" aria-pressed="false"><i data-icon="pin"></i>地点<small></small></button>
        <button data-folder="time" aria-pressed="false"><i data-icon="calendar"></i>时间<small></small></button>
        <button data-folder="theme" aria-pressed="false"><i data-icon="tag"></i>题材<small></small></button>
        <label><input type="checkbox" id="onlyExcluded">只看不收录<small id="excludedCount"></small></label>
      </div>
      <div class="line context">
        <span id="help"></span><div class="spacer"></div>
        <label><input type="checkbox" id="selectPage">全选本页</label>
      </div>
    </section>
    <section id="scroll" aria-label="当前范围照片">
      <div id="gallery"></div>
      <section id="empty" hidden>
        <i data-icon="mountain"></i>
        <h2 id="emptyTitle"></h2><p id="emptyHint"></p><button id="emptyAction" hidden></button>
      </section>
    </section>
    <div id="batch" class="line" hidden>
      <strong id="batchSize"></strong>
      <button class="quiet" id="clear">取消</button>
      <div class="spacer"></div>
      <button data-place><i data-icon="pin"></i>核对地点</button>
      <span id="timeBatchHint" class="metadata" role="status" hidden></span>
      <button data-time class="primary" aria-describedby="timeBatchHint" hidden><i data-icon="calendar"></i>确定时间</button>
      <div class="line" id="themeBatch" hidden>
        <select id="batchTheme" aria-label="批量选择题材"><option value="">选择题材</option></select>
        <select id="batchDetail" aria-label="批量选择题材子类" hidden disabled></select>
        <button id="applyTheme" class="primary" disabled>确认题材</button>
      </div>
      <div class="reviewChoices" role="group" aria-label="批量分类">
        <button data-choice="me"><i data-icon="person"></i>单人照</button>
        <button data-choice="nature"><i data-icon="mountain"></i>风景照</button>
        <button data-choice="exclude"><i data-icon="minus"></i>不收录</button>
      </div>
    </div>
    <footer class="line" id="pages">
      <span id="tip">点照片放大核对，勾选左上角可批量操作</span><div class="spacer"></div>
      <button id="prevPage" class="iconBtn" aria-label="上一页"><i data-icon="left"></i></button>
      <span id="pageText"></span>
      <button id="nextPage" class="iconBtn" aria-label="下一页"><i data-icon="right"></i></button>
    </footer>
  </main>
  <dialog id="viewer" aria-label="照片核对">
    <div class="stage">
      <div class="viewerTools line">
        <button class="quiet" id="back"><i data-icon="left"></i><span>返回</span></button>
        <span id="counter"></span>
        <div class="spacer"></div>
        <button id="magnify" title="放大或还原照片"><i data-icon="zoom"></i><span>放大</span></button>
      </div>
      <div id="canvas"><img id="photo" draggable="false" alt="本机照片预览"><span id="imageTip"></span></div>
      <button class="arrow" id="prev" aria-label="上一张" title="上一张（←）"><i data-icon="left"></i></button>
      <button class="arrow" id="next" aria-label="下一张" title="下一张（→）"><i data-icon="right"></i></button>
      <div class="file"><span id="fileName"></span><span>← → 切换 · Esc 返回</span></div>
    </div>
    <div class="reviewPanel">
      <div id="details"></div>
      <section class="reviewPlace">
        <div class="line"><h3>拍摄地点</h3><span class="spacer"></span><span id="placeState"></span></div>
        <strong id="placeName"></strong><p id="placeHint"></p>
        <div class="reviewCorrections">
          <button data-place aria-describedby="placeName placeHint"><i data-icon="pin"></i>核对地点</button>
          <button data-time hidden><i data-icon="calendar"></i><span>确定时间</span></button>
        </div>
      </section>
      <section>
        <div class="line"><h3 id="actionTitle">照片收录</h3><span class="spacer"></span><button class="text" data-choice="auto">恢复自动分类</button></div>
        <div class="actions">
          <div id="themeChoices" role="group" aria-label="选择风景图鉴题材" hidden></div>
          <div id="themeSubchoices" hidden>
            <div class="line">
              <button id="themeBack" class="text"><i data-icon="left"></i>全部题材</button>
              <span class="spacer"></span><strong id="themeParent"></strong>
            </div>
            <div id="themeDetails" role="group" aria-label="选择题材子类"></div>
          </div>
          <div class="reviewChoices" role="group" aria-label="照片分类">
            <button data-choice="me"><i data-icon="person"></i>单人照</button>
            <button data-choice="nature"><i data-icon="mountain"></i>风景照</button>
            <button data-choice="exclude"><i data-icon="minus"></i>不收录</button>
          </div>
          <button id="skip" class="quiet">暂时跳过<i data-icon="right"></i></button>
        </div>
        <p id="actionHint">收录后加入精选。地点单独核对，不自动记为到访。</p>
      </section>
    </div>
  </dialog>
  <dialog class="popup" id="placeDialog" aria-labelledby="placeTitle" aria-describedby="placeNote">
    <form id="placeForm">
      <div class="line"><h2 id="placeTitle">核对拍摄地点</h2><span class="spacer"></span><button type="button" data-dismiss class="quiet iconBtn" aria-label="关闭"><i data-icon="x"></i></button></div>
      <div id="placeNote"></div>
      <div class="cols">
        <label>省级区域<select id="province" required></select></label>
        <label>城市 / 地级区域<select id="city"></select></label>
      </div>
      <label>景区或区域（选填）<input id="area" maxlength="100" placeholder="例如，星海广场"></label>
      <label>具体地点（选填）<input id="spot" maxlength="100" placeholder="例如，海边观景台"></label>
      <p>点击「确认地点」才保存手动地点。不改写原片或补填坐标，也不会自动计为到访。</p>
      <div class="line placeFoot">
        <button id="excludePlace" type="button" class="excludeAction"><i data-icon="minus"></i><span>不收录</span></button>
        <button id="clearPlace" type="button" class="text">清除手动地点</button>
        <span class="spacer"></span>
        <button type="button" data-dismiss>取消</button>
        <button type="submit" id="savePlace" class="primary">确认地点</button>
      </div>
    </form>
  </dialog>
  <dialog id="timeDialog" aria-labelledby="timeTitle">
    <div class="timeStage">
      <div class="line">
        <button type="button" id="closeTime" class="quiet"><i data-icon="left"></i>返回</button>
        <span class="spacer"></span><span id="timeCount"></span>
      </div>
      <div class="timeFrame">
        <img hidden id="timePhoto" alt="正在核对的照片">
        <p id="timeMissing"></p>
        <button id="timePrev" class="arrow" aria-label="查看上一张已选照片" hidden><i data-icon="left"></i></button>
        <button id="timeNext" class="arrow" aria-label="查看下一张已选照片" hidden><i data-icon="right"></i></button>
      </div>
      <div class="timeCaption"><strong id="timePlace"></strong><span id="timeFile" class="truncate"></span></div>
      <div hidden id="timeSelected" aria-label="批量核对的照片"></div>
    </div>
    <div class="timePanel">
      <div class="line">
        <h2 id="timeTitle">确定时间</h2><span class="spacer"></span>
        <button type="button" class="text" id="resetTime" hidden>恢复自动</button>
      </div>
      <div class="timeFacts">
        <strong id="timeStatus"></strong><p id="timeHint"></p>
      </div>
      <div class="timeTabs" role="group" aria-label="确认方式">
        <button id="timeByAlbum" aria-pressed="true" aria-controls="timeAlbumGroup"><i data-icon="book"></i>选择相册</button>
        <button id="manualTime" aria-pressed="false" aria-controls="timeForm"><i data-icon="calendar"></i>手动确定时间</button>
      </div>
      <div class="timeBody">
        <div id="timeAlbumGroup">
          <p class="timeExplain">归入相册只确认照片的归属，不会补写拍摄日期。</p>
          <div id="timeAlbums" aria-live="polite"></div>
        </div>
        <form id="timeForm" hidden novalidate>
          <p>只填你确定的部分，可以只填年份或年月。时间保存在软件内，原片信息不变。</p>
          <div class="timeFields">
            <label>年份<input id="timeYear" type="text" inputmode="numeric" pattern="[0-9]{4}" placeholder="四位年份" maxlength="4" required autocomplete="off"></label>
            <label>月份<select id="timeMonth"></select></label>
            <label>日期<select id="timeDay"></select></label>
          </div>
          <div id="timeClock" hidden>
            <p>选好日期后，可按 24 小时制填写时、分，秒可留空。</p>
            <div class="timeFields">
              <label>时<input id="timeHour" type="text" inputmode="numeric" placeholder="00–23" maxlength="2" autocomplete="off"></label>
              <label>分<input id="timeMinute" type="text" inputmode="numeric" placeholder="00–59" maxlength="2" autocomplete="off"></label>
              <label>秒<input id="timeSecond" type="text" inputmode="numeric" placeholder="可选" maxlength="2" autocomplete="off"></label>
            </div>
          </div>
          <button id="fillTimeHint" type="button" class="text" hidden></button>
          <p id="timeError" role="alert" hidden></p>
          <button id="saveTime" type="submit" class="primary">确认时间</button>
        </form>
      </div>
      <div class="timeFoot">
        <button id="timeSeparate">不属于以上相册</button>
        <button id="timeDefer">暂时无法确定</button>
        <button id="excludeTime" type="button" class="excludeAction"><i data-icon="minus"></i><span>不收录</span></button>
      </div>
    </div>
  </dialog>
  <dialog class="popup" id="confirm" aria-labelledby="confirmTitle">
    <h2 id="confirmTitle"></h2>
    <p id="confirmText"></p>
    <div class="line"><span class="spacer"></span><button id="cancel">取消</button><button class="primary" id="accept">确认</button></div>
  </dialog>
  <div id="toast" role="status" hidden></div>
  <script src="app.js"></script>
</body>
</html>
````

</details>

<details>
<summary><code>review_ui/style.css</code></summary>

````css
:root,:host {
  color-scheme:dark;
  --paper:#f4f0e8; --ink:#0e161d; --surface:#172630; --muted:#9bb0bc;
  --aqua:#8bd3c1; --gold:#ebc890; --line:#263741; --serif:"STZhongsong","Songti SC","SimSun",serif;
  --margin:clamp(20px,2.3vw,45px); --radius:9px;
}
*{box-sizing:border-box;scrollbar-color:#39505b transparent;scrollbar-width:thin}
html,body{margin:0;height:100%;overflow:hidden}
body{display:grid;grid-template-columns:clamp(190px,16vw,244px) minmax(0,1fr);background:var(--ink);color:var(--paper);font:14px/1.6 "Microsoft YaHei UI","Microsoft YaHei",sans-serif;font-variant-numeric:tabular-nums}
[hidden]{display:none!important}
svg{display:block;width:18px;height:18px}
i{display:inline-grid;place-items:center;flex:none;font-style:normal}
h1,h2,h3,p{margin:0}
h1{font-size:25px;font-weight:600;letter-spacing:.03em;white-space:nowrap}
h2{font-size:19px}
h3{font-size:15px}
p{color:var(--muted);font-size:13px;overflow-wrap:anywhere}
button,input,select{color:inherit;font:inherit;min-width:0;accent-color:var(--aqua)}
button,input:not([type=checkbox]),select{border:1px solid #324651;border-radius:8px;background:var(--surface);padding:7px 12px;font-size:13px}
button,select{cursor:pointer;transition:background .15s,color .15s,border-color .15s}
button{min-height:36px;display:inline-flex;gap:7px;align-items:center;justify-content:center;white-space:nowrap;line-height:1.45}
button:disabled,select:disabled{cursor:default;opacity:.45}
button.quiet,button.text{background:none;border-color:transparent;color:var(--muted)}
button.text{color:var(--aqua);padding:0;min-height:26px;font-size:12px}
button.primary{background:var(--aqua);border-color:transparent;color:#0d2c2b;font-weight:600}
button:hover:enabled,select:hover:enabled{background:#243b47;border-color:#587080;color:white}
button.primary:hover:enabled{background:#b2ecdf;color:#0d2c2b}
button.text:hover:enabled{background:transparent;border-color:transparent;color:#c8f8ef}
button.iconBtn{padding:7px;aspect-ratio:1}
:focus-visible{outline:2px solid var(--aqua);outline-offset:2px}
.line{display:flex;align-items:center;gap:9px}
.spacer{flex:1}
/* Sidebar */
#rail{display:flex;flex-direction:column;min-height:0;overflow:auto;background:#101e26;border-right:1px solid #21333d;padding:0 15px}
.brand{display:flex;align-items:center;gap:10px;color:var(--aqua);height:104px;flex:none;padding-left:6px}
.brand svg{width:43px;height:auto;flex:none}
.brand strong{display:block;color:var(--paper);font:600 21px/1.55 var(--serif);letter-spacing:.13em;white-space:nowrap}
.brand small{display:block;color:var(--muted);font-size:11px;letter-spacing:.12em}
nav h2{font-size:12px;color:#8ea4af;font-weight:400;letter-spacing:.14em;margin:7px 13px 9px}
nav button{justify-content:flex-start;gap:11px;background:transparent;border-color:transparent;color:#c9d4d7;width:100%;height:43px;margin:3px 0;padding:0 12px;font-size:14px;text-align:left}
nav button small{margin-left:auto;font-size:12px;color:var(--muted)}
nav button[aria-current]{background:#1b383b;color:var(--aqua)}
nav button[aria-current] small{color:inherit}
#rail footer{display:flex;align-items:center;gap:8px;color:#93aab5;border-top:1px solid var(--line);font-size:12px;padding:19px 9px;margin-top:auto}
#rail footer svg{width:15px}
/* Photo list */
main{display:flex;flex-direction:column;min-height:0;min-width:0}
header{display:flex;align-items:center;gap:10px;min-height:68px;padding:0 var(--margin);border-bottom:1px solid var(--line)}
.crumb{display:flex;gap:6px;align-items:center;color:var(--muted);font-size:13px}
.crumb strong{font-weight:400;color:var(--paper)}
.crumb i svg{width:14px}
.search{display:flex;align-items:center;gap:9px;margin-left:auto;border:1px solid var(--line);background:#121f27;border-radius:8px;padding-left:12px;color:var(--muted);width:clamp(235px,24vw,370px)}
.search input[type=search]{flex:1;border:0;background:none;color:var(--paper);padding:6px 8px 6px 0}
input::placeholder{color:#93a7b2}
.search:focus-within{border-color:var(--aqua)}
.search input:focus-visible{outline:0}
.intro{padding:21px var(--margin) 15px}
.intro select{max-width:155px;padding:6px 9px}
#doneFolders{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin:12px 0 9px}
#doneFolders button{
  flex:1 1 0;max-width:178px;min-width:108px;min-height:35px;padding:5px 8px;gap:6px;
  border-color:var(--line);background:#14232c;color:#d2dfe4;
}
#doneFolders button:hover:enabled{background:#20363e;border-color:#44616b}
#doneFolders button[aria-pressed=true]{background:#193c39;color:var(--aqua);border-color:#518b7f}
#doneFolders button[aria-pressed=true] small{color:inherit}
#doneFolders svg{width:16px;height:16px}
#doneFolders small{font-size:12px;color:var(--muted);font-variant-numeric:tabular-nums}
#doneFolders label{display:flex;gap:6px;align-items:center;white-space:nowrap;font-size:13px;margin-left:auto;cursor:pointer}
#doneFolders input{margin:0}
#doneFolders label:has(:checked),#doneFolders label:has(:checked) small{color:var(--gold)}
.caption .reviewedAt{display:block;font-size:11px;color:var(--muted)}
#count{font-size:13px;color:var(--aqua);white-space:nowrap;margin-left:3px}
.context{margin-top:7px;color:var(--muted);font-size:13px}
.context label{display:flex;gap:7px;align-items:center;cursor:pointer;white-space:nowrap}
input[type=checkbox]{width:15px;height:15px;margin:0}
#scroll{overflow:auto;min-height:0;flex:1;overscroll-behavior:contain;scrollbar-gutter:stable;padding:2px calc(var(--margin) - 9px) 24px var(--margin)}
#gallery{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(210px,100%),1fr));gap:15px;align-items:start}
article{position:relative;min-width:0;background:#14212a;border:1px solid var(--line);border-radius:var(--radius);transition:background .16s,border-color .16s}
article:hover{background:#1c303b;border-color:#45616c}
article.chosen{border-color:var(--aqua);box-shadow:0 0 0 1px var(--aqua);background:#1b3539}
.card{display:block;font-size:13px;text-align:left;width:100%;padding:0;overflow:hidden;border:0;background:none;white-space:normal;border-radius:inherit}
.card:hover:enabled{background:none}
.pic{display:grid;position:relative;place-items:center;width:100%;aspect-ratio:1.5;overflow:hidden;background:#090f14;isolation:isolate}
.pic img{position:absolute;width:100%;height:100%;object-fit:contain;z-index:-1}
.pic .veil{object-fit:cover;opacity:.38;filter:blur(14px);z-index:-2;transform:scale(1.2)}
.check{position:absolute;left:9px;top:9px;width:24px;height:24px;min-height:24px;display:grid;place-items:center;padding:0;background:#0d1c26ad;border-color:#ffffffb3;border-radius:7px;box-shadow:0 1px 6px #0003}
.check svg{display:none;width:16px}
.chosen .check{background:var(--aqua);color:#092923;border-color:transparent}
.chosen .check svg{display:block}
.badge{display:inline-flex;align-items:center;gap:4px;max-width:90%;font-size:11px;line-height:1.6;font-weight:500;padding:3px 7px;border-radius:5px;color:var(--gold);background:#3a3225}
.badge.green{color:#a7eedc;background:#1b3d39}
.pic .badge{position:absolute;right:9px;top:9px;box-shadow:0 1px 5px #0003}
.pic .confidence{background:#322c20ed;color:#ffda97;border:1px solid #9e7d4a88;padding:2px 7px}
.caption{display:grid;gap:5px;padding:10px 12px 12px}
.truncate{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;min-width:0}
.caption .line{gap:7px}
.caption strong{font-weight:500;color:#f4f1e7}
.caption small{font-size:11px;color:var(--muted);margin-left:auto;max-width:51%}
.reason{color:#a6b9c2;font-size:12px}
.reason i{margin-right:4px;color:var(--aqua);vertical-align:-3px}
.reason svg{width:14px;height:14px}
article:has(.caption[data-kind]){align-self:stretch}
.card:has(.caption[data-kind]){display:flex;flex-direction:column;align-items:stretch;justify-content:flex-start;gap:0;height:100%}
.caption[data-kind] .reason,.caption .basis{
  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;white-space:normal;
  overflow:hidden;overflow-wrap:anywhere;text-wrap:balance;line-height:1.5;
}
.caption[data-kind] .reason{font-size:13px;color:var(--paper);word-break:keep-all}
.caption[data-kind=estimate] .reason,.caption[data-kind=estimate] .reason i{color:var(--gold)}
.caption .basis{font-size:12px;color:var(--muted)}
#batch{padding:9px var(--margin);border-top:1px solid #34564f;background:#142d31;flex-wrap:wrap}
#batch strong{color:var(--aqua);font-weight:500;font-size:13px}
#batch .reviewChoices{flex:0 1 clamp(270px,28vw,345px);min-width:min(100%,250px)}
@container (max-width:570px){:host #batch .reviewChoices{flex-basis:100%}}
#pages{font-size:12px;padding:9px var(--margin);border-top:1px solid var(--line);color:var(--muted)}
#pageText{min-width:58px;text-align:center;color:var(--paper)}
#pages button{min-height:30px;padding:5px}
#empty{display:grid;justify-items:center;text-align:center;gap:10px;padding:clamp(26px,9vh,110px) 14px}
#empty svg{height:54px;width:54px;color:var(--aqua);stroke-width:1}
#empty button{margin-top:8px}
/* Full preview and review panel */
dialog{padding:0;color:var(--paper);background:var(--ink);border:0}
dialog::backdrop{background:rgba(2,7,12,.76)}
#viewer{width:100vw;height:100vh;max-width:none;max-height:none;margin:0;overflow:hidden}
#viewer[open]{display:grid;grid-template-columns:minmax(0,1fr) clamp(295px,26vw,376px)}
#viewer[data-single] :is(.arrow,#skip,.file span:last-child),#details[data-placeholder]~section{display:none}
.stage{display:flex;flex-direction:column;background:#070d12;position:relative;overflow:hidden;min-height:0}
.viewerTools{padding:10px 16px;color:var(--muted);font-size:13px}
#back{color:var(--paper);padding-left:3px}
#magnify{background:#122028}
#canvas{flex:1;position:relative;overflow:hidden;min-height:0;touch-action:none}
#photo{position:absolute;width:100%;height:100%;object-fit:contain;cursor:zoom-in;user-select:none}
#canvas.zoom #photo{cursor:grab}
#canvas.zoom:active #photo{cursor:grabbing}
#imageTip{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);color:var(--muted);pointer-events:none}
.arrow{position:absolute;top:50%;transform:translateY(-50%);width:40px;height:48px;background:#0d1b24b8;border:1px solid #ffffff36}
#prev{left:15px}
#next{right:15px}
.arrow svg{width:24px;height:24px}
.file{display:flex;align-items:center;gap:20px;justify-content:space-between;font-size:12px;color:#9baeb8;padding:12px 18px;white-space:nowrap}
#fileName{overflow:hidden;text-overflow:ellipsis}
.reviewPanel{padding:22px 23px;background:#111f28;overflow:auto;overscroll-behavior:contain}
#details{display:grid;gap:8px}
#details h2{font-size:20px}
.metadata{font-size:12px;color:var(--muted)}
#details .person{font-size:13px;color:var(--gold);white-space:normal}
.reviewPanel section{border-top:1px solid var(--line);margin-top:18px;padding-top:16px}
.reviewPanel section p{margin-top:7px;font-size:12px}
.reviewPlace>strong{display:block;font-weight:500;color:#dce8e5;margin-top:8px;overflow-wrap:anywhere}
.reviewPlace button{width:100%;margin-top:12px}
.reviewCorrections{display:flex;gap:8px}
.reviewCorrections button{padding-inline:5px}
#placeState{font-size:12px;color:var(--gold)}
#placeState[data-kind=manual],#placeState[data-kind=gps]{color:var(--aqua)}
#placeState[data-kind=unknown]{color:var(--muted)}
.caption[data-kind=conflict] .reason,.caption[data-kind=conflict] .reason i,#placeState[data-kind=conflict],#placeNote[data-kind=conflict] strong{color:#ffc196}
.actions{display:grid;gap:7px;margin-top:12px;container-type:inline-size}
#themeBatch{flex-wrap:wrap;gap:7px}
#themeBatch select{min-width:102px}
#themeChoices,#themeDetails{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}
#themeChoices button,#themeDetails button{min-width:0;min-height:44px;padding:7px 4px;gap:6px;font-weight:500;background:#172931}
#themeChoices button:hover:enabled,#themeDetails button:hover:enabled{color:#e4fff7;background:#1d3b3c;border-color:#568981}
#themeChoices button:last-child:nth-child(odd){grid-column:1/-1}
#themeSubchoices{display:grid;gap:10px}
#themeParent{color:var(--gold);font-size:14px;font-weight:500}
#themeBack{padding:4px 0;gap:4px}
#themeDetails button{background:#193237;border-color:#385451}
#themeChoices i.themeMore svg{width:12px;height:12px;color:var(--muted)}
#themeChoices i{color:#b4d5e8}
#themeChoices [data-theme="江河湖海"] i{color:#7acadb}
#themeChoices [data-theme="旷野大地"] i{color:#c3cf92}
#themeChoices [data-theme="城市万象"] i{color:#c1b9e0}
#themeChoices [data-theme="人文印记"] i{color:#e0b79f}
#themeChoices [data-theme="草木生灵"] i{color:var(--aqua)}
#themeChoices [data-theme="光影旅途"] i{color:var(--gold)}
@media(max-height:710px){#themeChoices button,#themeDetails button{min-height:36px}}
.reviewChoices{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:7px}
.reviewChoices button{gap:5px;padding:7px 4px;font-weight:500}
.reviewChoices svg{width:16px;height:16px}
.reviewChoices button[aria-pressed=true]{
  color:var(--aqua);background:#1b3d3b;border-color:#68b7a6;box-shadow:inset 0 -2px var(--aqua);
}
.reviewChoices button[aria-pressed=true]:hover:enabled{background:#224d49}
.actions .reviewChoices button{min-height:41px}
.reviewChoices.onlyExclude{grid-template-columns:1fr}
#batch .reviewChoices.onlyExclude{flex:0 0 auto;min-width:0}
#batch .onlyExclude [data-choice=exclude]{padding-inline:13px}
.actions:has(.onlyExclude){grid-template-columns:repeat(2,minmax(0,1fr))}
.actions:has(.onlyExclude)>:is(#themeChoices,#themeSubchoices){grid-column:1/-1}
.onlyExclude [data-choice=exclude],.excludeAction{border-color:#664747;background:#30282d;color:#ffbdac}
.onlyExclude [data-choice=exclude]:enabled:hover,.excludeAction:enabled:hover{background:#493134;border-color:#a06b63;color:#ffd9ce}
.placeFoot{flex-wrap:wrap}
.placeFoot .excludeAction{padding-inline:8px}
@container (max-width:275px){
  .actions .reviewChoices button{flex-direction:column;gap:4px;padding:6px 3px;min-height:55px}
}
.popup{border:1px solid #345060;width:min(460px,94vw);border-radius:15px;padding:24px;background:#14232d;box-shadow:0 16px 48px #0006}
.popup p{margin:13px 0 18px;white-space:pre-line}
#placeNote{
  display:grid;gap:4px;margin:13px 0 15px;padding:10px 12px;border-radius:8px;
  background:#0e1c25;color:#b2c4ce;font-size:13px;overflow-wrap:anywhere;
}
#placeNote strong{color:var(--paper);font-size:14px;font-weight:500}
#placeNote[data-kind=estimate] strong{color:var(--gold)}
.popup label{display:grid;gap:6px;margin-top:12px;color:#cddce0;font-size:13px;min-width:0}
.popup input,.popup select{color:var(--paper);width:100%;background:#0d1a22}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:12px}
#toast{position:fixed;bottom:68px;left:50%;transform:translateX(-50%);max-width:min(540px,85vw);border:1px solid #39655c;border-radius:9px;background:#1a3738;box-shadow:0 5px 28px #0007;color:#c9faeb;padding:11px 17px;z-index:5;pointer-events:none;overflow-wrap:anywhere}
#toast.bad{color:#ffd0af;background:#402e24;border-color:#a9764e}
@media(min-width:1640px){#gallery{grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:20px}}
@media(max-width:1360px){body nav button{padding-inline:8px;font-size:13px;gap:8px}body nav button small{font-size:11px}}
@media(max-width:1110px){#gallery{grid-template-columns:repeat(auto-fill,minmax(185px,1fr));gap:12px}.caption{padding:9px}.intro .line{gap:7px}#batch{gap:6px}#batch button{padding:6px 8px}h1{font-size:22px}.reviewPanel{padding:15px 16px}.file span:last-child{display:none}}
@media(max-width:980px){body{grid-template-columns:175px minmax(0,1fr)}#rail{padding:0 9px}.brand{gap:6px;padding-left:3px}.brand svg{width:36px}.brand strong{font-size:19px}.intro select{max-width:120px;font-size:12px;padding:6px}.context,#batch button{font-size:12px}#gallery{grid-template-columns:repeat(3,minmax(0,1fr))}#batch button i{display:none}}
@media(max-height:710px){.brand{height:76px}nav button{height:38px}nav h2{margin-top:14px}#rail footer{padding:13px 6px}.intro{padding-block:13px 10px}header{min-height:55px}.reviewPanel section{margin-top:12px;padding-top:11px}.reviewPanel{padding:14px}#details{gap:5px}.actions{gap:6px;margin-top:7px}.actions button{min-height:36px}.reviewPanel section p{margin-top:4px}}
@media(max-width:810px){.crumb,#tip{display:none}.search{margin-left:0;flex:1}.intro>.line{flex-wrap:wrap}#gallery{grid-template-columns:repeat(2,minmax(0,1fr))}#batch{flex-wrap:wrap}.intro .spacer{flex-basis:0}}

/* Embedded review uses the library's right pane. Arrange categories by container width. */
:host {
  display:block;min-width:0;min-height:0;width:100%;height:100%;overflow:hidden;
  background:var(--ink);color:var(--paper);font:14px/1.6 "Microsoft YaHei UI","Microsoft YaHei",sans-serif;
  font-variant-numeric:tabular-nums;--margin:clamp(16px,1.7vw,32px);
}
:host([hidden]){display:none!important}
:host main{height:100%;width:100%;container-type:inline-size}
:host header{min-height:56px;flex:none;border-bottom:1px solid var(--line)}
:host .search{width:clamp(225px,26cqw,355px)}
:host .exitReview{color:var(--aqua);border-color:#34594f;background:#183333}
:host .exitReview:hover:enabled{background:#214543;border-color:#579084}
:host #rail{
  flex:none;display:block;padding:12px var(--margin) 0;background:none;border:none;overflow:visible;
}
:host #rail :is(.brand,h2,footer){display:none}
:host #rail nav{display:grid;gap:8px;grid-template-columns:repeat(6,minmax(0,1fr))}
:host #rail button{
  width:100%;height:38px;min-height:0;margin:0;padding:0 6px;gap:9px;justify-content:center;
  border-radius:8px;font-size:14px;line-height:1.3;white-space:nowrap;background:#15242d;
  border:1px solid #21343e;
}
:host #rail button:hover{background:#233942;border-color:#364e58}
:host #rail button[aria-current]{background:#1b3d3b;border-color:#427066;color:var(--aqua)}
:host #rail small{margin:0;font-size:12px;font-variant-numeric:tabular-nums}
:host #rail svg{width:17px;height:17px}
:host .intro{flex:none;padding-block:15px 12px}
:host .intro h1{font-size:22px;outline:none}
:host .intro .context{margin-top:5px}
:host #batch,:host #pages{flex:none}
:host #gallery{grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:13px}
@container (max-width:920px){
  :host #rail{padding-top:9px}
  :host #rail nav{gap:6px}
  :host #rail button{height:34px;gap:6px;font-size:13px}
  :host #rail small{font-size:11px}
  :host #rail svg{width:15px;height:15px}
  :host .intro{padding-block:10px}
  :host .intro .context{font-size:12px}
  :host #batch{gap:6px}
  :host #batch button{padding-inline:9px}
  :host header{min-height:51px;gap:7px}
  :host header .crumb{font-size:12px;gap:3px}
  :host #gallery{grid-template-columns:repeat(auto-fill,minmax(192px,1fr));gap:11px}
}
@container (max-width:720px){
  :host .crumb,:host #tip{display:none}
  :host .search{margin-left:0;flex:1}
  :host .intro>.line,:host #batch{flex-wrap:wrap}
  :host #rail button{padding-inline:5px;gap:4px;font-size:12px}
}
@container (max-width:830px){
  :host #rail button i{display:none}
}
@container (max-width:720px){
  :host #rail nav{grid-template-columns:repeat(3,minmax(0,1fr))}
}
/* Confirm album assignment and capture time independently. Scroll only the photo list to keep actions visible. */
#timeDialog{width:100vw;height:100vh;max-width:none;max-height:none;overflow:hidden;margin:0;--pad:clamp(15px,1.6vw,28px)}
#timeDialog[open]{display:grid;grid-template-columns:minmax(0,1fr) clamp(382px,33vw,520px)}
.timeStage,.timePanel{display:flex;flex-direction:column;min-width:0;min-height:0}
.timeStage{background:#070d12}
.timeStage>.line{padding:10px 18px;color:var(--muted);font-size:13px}
#closeTime{padding-left:0;color:var(--paper)}
.timeFrame{position:relative;min-height:0;flex:1;display:grid;place-items:center;isolation:isolate}
#timePhoto{width:100%;height:100%;object-fit:contain;position:absolute}
#timePrev{left:14px}
#timeNext{right:14px}
.timeCaption{display:grid;gap:4px;text-align:center;padding:14px 20px;color:#91a8b5;font-size:12px}
.timeCaption strong{font-weight:500;font-size:14px;color:var(--paper);overflow-wrap:anywhere}
#timeSelected{display:flex;align-items:center;gap:8px;padding:3px 18px 14px;overflow:auto;overscroll-behavior:contain;flex:none}
#timeSelected button{flex:0 0 65px;height:49px;overflow:hidden;padding:2px;border:2px solid transparent}
#timeSelected button[aria-pressed=true]{border-color:var(--aqua)}
#timeSelected img,.timeAlbum img{width:100%;height:100%;object-fit:cover;border-radius:4px}
.timePanel{background:#111f28;border-left:1px solid var(--line);padding-top:var(--pad)}
.timePanel>.line{padding:0 var(--pad)}
.timePanel h2{font-size:21px}
.timeFacts{margin:14px var(--pad);background:#182d36;border:1px solid #26404b;border-radius:10px;padding:12px 14px;overflow-wrap:anywhere}
.timeFacts strong{display:block;font-weight:500;color:var(--paper)}
.timeFacts p{font-size:12px;margin-top:4px;line-height:1.55;color:#b6cbd4}
.timeTabs,.timeFoot{display:grid;grid-template-columns:1fr 1fr;gap:7px;padding:0 var(--pad)}
.timeTabs button{flex:1;padding-inline:5px}
.timeTabs button[aria-pressed=true]{color:var(--aqua);border-color:#548d84;background:#1b3d3b}
.timeTabs svg,.timeAlbum svg{width:16px;height:16px}
.timeBody{flex:1;min-height:0;padding:14px var(--pad);overflow:auto;overscroll-behavior:contain;scrollbar-gutter:stable}
.timeExplain{font-size:12px;margin:0 0 10px}
#timeAlbums{display:grid;gap:11px}
.timeAlbum{border:1px solid #2b414b;background:#152630;border-radius:10px;overflow:hidden;padding:11px}
.timeAlbum.current{border-color:#486b68;background:#162f35}
.timeAlbum [data-expand]{display:grid;width:100%;grid-template-columns:76px minmax(0,1fr) 16px;gap:10px;border:0;background:transparent;padding:0;text-align:left}
.timeAlbum [data-expand]:hover:enabled{background:#213943}
.timeAlbum [data-expand][aria-expanded=true] svg{transform:rotate(90deg)}
.timeCover{background:#0d1b24;color:var(--muted);display:grid;place-items:center;height:62px;overflow:hidden;border-radius:6px}
.timeSummary{display:grid;gap:5px}
.timeSummary strong{font-size:14px;font-weight:600;white-space:normal;overflow-wrap:anywhere}
.timeSummary small{color:#a9bcc4;font-size:12px;white-space:normal}
.timeMatch{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-top:10px}
.timeMatch p{font-size:12px;line-height:1.5}
.timeMatch .currentMark{color:var(--aqua);margin-right:6px}
.timeMatch button{flex:none;min-height:32px;font-size:12px;padding:5px 10px}
.timeThumbs{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:5px;margin-top:12px}
.timeThumbs>span{aspect-ratio:1;display:grid;place-items:center;overflow:hidden;color:var(--muted);background:var(--ink);border-radius:5px;font-size:12px}
.timeThumbs>span img{min-height:0;min-width:0}
.timeThumbs p,.timeThumbs .line{grid-column:1/-1}
.timeThumbs .line{justify-content:center;font-size:12px;color:var(--muted)}
.timeThumbs .line button{min-height:30px;padding:4px 9px}
.timeFoot{border-top:1px solid var(--line);padding-block:15px;grid-template-columns:1.35fr 1.2fr 1fr}
.timeFoot button{background:none;padding-inline:4px}
.timeFoot .excludeAction{background:#30282d;gap:4px}
.timeFoot .excludeAction svg{width:15px}
@media(max-width:1280px){.timeFoot .excludeAction i{display:none}}
@media(max-width:380px){.timeFoot{grid-template-columns:1fr 1fr}.timeFoot .excludeAction{grid-column:1/-1}}
#timeForm{display:grid;gap:16px}
#timeClock p{font-size:12px;margin-bottom:9px}
#timeClock input:disabled{opacity:.5}
.timeFields{display:grid;grid-template-columns:1.1fr 1fr 1fr;gap:8px}
.timeFields label{display:grid;gap:6px;font-size:13px;color:#cee0e4;min-width:0}
.timeFields input,.timeFields select{background:#0b1820;padding-inline:9px;min-width:0;width:100%;height:40px;color:white}
#fillTimeHint{justify-self:start;white-space:normal;text-align:left}
#timeError{color:#f1ae8b}
#saveTime{min-height:40px}
@media(max-height:700px){
  #timeDialog{--pad:14px}
  .timePanel h2{font-size:19px}
  .timeFacts{padding:8px 11px;margin-block:9px}
  .timeFoot,.timeBody{padding-block:10px}
  .timeStage>.line,.timeCaption{padding-block:7px}
}
@media(max-width:865px){
  #timeDialog[open]{grid-template-columns:minmax(0,1fr) 355px}
  .timeStage>.line{padding-inline:10px}
  .timeTabs button,.timeFoot button{font-size:12px}
  .timePanel{--pad:13px}
}
@media(max-width:640px){
  #timeDialog[open]{grid-template-columns:1fr;grid-template-rows:min(32vh,285px) 1fr}
  .timeStage{position:relative}
  .timeStage>.line{position:absolute;inset:0 0 auto;z-index:1;background:linear-gradient(#070d12e6,transparent);padding:1px 12px}
  .timeCaption,#timeSelected{display:none}
  .timeTabs svg{display:none}
  .timePanel,.timeFacts,.timeFoot,.timeBody{padding-block:7px}
  .timeFacts{margin-block:7px}
  .timePanel h2{font-size:16px}
}


/* Use warm gold for navigation and category choices, teal for save and sync feedback. */
#rail nav button[aria-current=page],:host #rail button[aria-current=page],
#doneFolders button[aria-pressed=true],.timeTabs button[aria-pressed=true]{
  background:#e6bf8419;border-color:#ebc89042;color:var(--gold)
}
#rail .brand{color:var(--gold)}
#rail nav button[aria-current=page] small{color:inherit}
#rail nav button{border-radius:9px}
#rail nav button small{font-variant-numeric:tabular-nums}

/* Keep four equal-width actions in two rows in the thumbnail sidebar. */
.actions .friendChoices:not(.onlyExclude){grid-template-columns:repeat(2,minmax(0,1fr));grid-auto-rows:1fr}
.actions .friendChoices:not(.onlyExclude) button{flex-direction:row;min-height:40px}
#batch .friendChoices:not(.onlyExclude){grid-template-columns:repeat(4,minmax(0,1fr));flex-basis:365px}
@container(max-width:700px){
 :host #batch .friendChoices:not(.onlyExclude){flex-basis:100%}
}
````

</details>

<details>
<summary><code>review_ui/theme.css</code></summary>

````css
/* Share semantic colors and interaction styles across the main window, standalone library, review Shadow DOM and medal pages. */
:root,:host {
  --night:#0b161f;--panel:#13242f;--raised:#1a303e;--rule:#304551;
  --moon:#eff1ec;--quiet:#a9bcc6;--brass:#edcb92;--mint:#89d6c4;--coral:#ffab9d;
  --ui-font:"Segoe UI","Microsoft YaHei UI","Microsoft YaHei",sans-serif;
  --serif:"STZhongsong","Songti SC","SimSun",serif;
  --bg:var(--night);--ink:var(--night);--side:#101e29;--surface:var(--panel);
  --paper:var(--moon);--white:var(--moon);--fg:var(--moon);--dim:var(--quiet);--muted:var(--quiet);
  --gold:var(--brass);--teal:var(--mint);--aqua:var(--mint);--warn:var(--coral);
  --line:#abc7db26;--button-h:36px;--curve:9px;--motion:160ms;
  scrollbar-color:#405968 transparent;
}
body,:host{font-family:var(--ui-font);font-variant-numeric:tabular-nums}
:where(button,input,select,textarea){font-family:var(--ui-font)}
button:focus-visible,input:focus-visible,select:focus-visible,summary:focus-visible{outline:2px solid var(--brass);outline-offset:-2px}
:where(button,input,select){transition-duration:var(--motion)}
:where(.dialogButtons,.storageActions,.intakeLinks,.actions,.tools) button,
button:is(.solid,.primary){min-height:var(--button-h);border-radius:var(--curve)}
button:is(.solid,.primary):not(.danger){background:var(--brass);color:#172129;border-color:transparent;font-weight:600}
button:is(.solid,.primary):not(.danger):hover:enabled{background:#f8dca9;color:#101920}
button:is(.danger,.destructive){color:var(--coral);border-color:#d988783d}
button:disabled{cursor:default}
dialog:not(#viewer,#m4Viewer,#m4Album):not(.photoDetail)::backdrop{background:#040d16bc}
dialog:is(.ask,.photoSheet,#preferences,#confirm,#gapDialog){border-radius:16px;border:1px solid var(--rule);box-shadow:0 20px 75px #030a1080;background:#12232e}
:where(h1,h2,.viewHead h1,.dialogTop h2){font-family:var(--serif)}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{transition-duration:0s!important;animation-duration:.001ms!important;animation-iteration-count:1!important;scroll-behavior:auto!important}
}
````

</details>
