# Photo library interface · 照片库界面

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m1/ui/app.js</code></summary>

````javascript
/* Shanhe Shiguang photo library. The desktop host validates each request and handles file paths. */
'use strict';
window.mountPhotoLibrary=function mountPhotoLibrary(scope=document, bridge=null){
const $=id=>scope.getElementById(id);
const pageRoot=scope.host?$('libraryPage'):document.body;
const dropTarget=scope.host?scope:window;
const call=(action,data)=>bridge?bridge(action,data):window.pywebview.api.call(action,data);
const paths={
 group:'M2 20v-2a5 5 0 0 1 5-5h4a5 5 0 0 1 5 5v2M5 6.8a4 4 0 1 0 8 0a4 4 0 1 0-8 0M16 3a4 4 0 0 1 0 7.6M18 13a5 5 0 0 1 4 5v2',
 rotate:'M20 10a8 8 0 1 0-.8 6M20 4v6h-6',
 omit:'M3 12a9 9 0 1 0 18 0 9 9 0 1 0-18 0M6 6l12 12',
 upload:'M12 16V3m-5 5 5-5 5 5M4 14v5a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-5',
 photo:'M5 4h14q2 0 2 2v12q0 2-2 2H5q-2 0-2-2V6q0-2 2-2ZM3 17l6-6 5 5 3-3 4 4M15 8.5a1.5 1.5 0 1 0 3 0 1.5 1.5 0 1 0-3 0',
 sparkle:'m10 4 2.4 6.6 6.6 2.4-6.6 2.4L10 22l-2.4-6.6L1 13l6.6-2.4ZM18 2v6m-3-3h6',
 mountain:'M1.8 19 9 5l7.2 14H1.8ZM12.8 12.4 16 7l6 12h-5.8M6 11l3 2 3-2',
 person:'M8 7a4 4 0 1 0 8 0 4 4 0 1 0-8 0ZM4 21v-2c0-3.4 3-5 8-5s8 1.6 8 5v2Z',
 heart:'M12 20.6 3.9 12.5C-.8 7.8 5.2.2 10.5 5.3L12 6.8l1.5-1.5c5.3-5.1 11.3 2.5 6.6 7.2Z',
 star:'m12 2 3.2 6.5 7.2 1-5.2 5.1 1.2 7.1-6.4-3.4-6.4 3.4 1.2-7.1-5.2-5.1 7.2-1Z',
 review:'M12 21a9 9 0 1 1 0-18 9 9 0 0 1 0 18ZM9.3 9a2.8 2.8 0 1 1 4.4 2.2Q12 12.2 12 14m0 3h.1',
 verify:'M14.5 3H6a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-9M8 12l3 3L21 4',
 filter:'M3 4h18l-7 9v6l-4 2v-8Z',
 trash:'M3 6h18M9 6V3h6v3M5 6l1 14q0 1 1 1h10q1 0 1-1l1-14M10 10v7m4-7v7',
 clock:'M3 12a9 9 0 1 0 18 0 9 9 0 0 0-18 0M12 7v5l3.5 2',
 restore:'M4 5v6h6M4 11a8.4 8.4 0 1 1 1 6M12 8v5l3 2',
 settings:'M3 6h5m5 0h8M3 18h9m5 0h4M8 6a2.5 2.5 0 0 1 5 0 2.5 2.5 0 0 1-5 0m4 12a2.5 2.5 0 0 1 5 0 2.5 2.5 0 0 1-5 0',
 panel:'M4 4h16a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1ZM9 4v16',
 activity:'M2 12h5l3-8 4 16 3-8h5',
 search:'M4 10a6.7 6.7 0 1 0 13.4 0A6.7 6.7 0 1 0 4 10Zm11.4 4.8 5.5 5.5',
 lock:'M6 10h12q1 0 1 1v9q0 1-1 1H6q-1 0-1-1v-9q0-1 1-1ZM8 10V7a4 4 0 0 1 8 0v3m-4 4v3',
 full:'M3 9V4h5m8 0h5v5m0 6v5h-5m-8 0H3v-5',
 exit:'M8 4v5H3m18 0h-5V4m0 16v-5h5M3 15h5v5',
 grid:'M4 4h6v6H4ZM14 4h6v6h-6ZM4 14h6v6H4ZM14 14h6v6h-6Z',
 compact:'M3 4h4v4H3Zm7 0h4v4h-4Zm7 0h4v4h-4ZM3 11h4v4H3Zm7 0h4v4h-4Zm7 0h4v4h-4ZM3 18h4m3 0h4m3 0h4',
 checkBox:'M5 3h14q2 0 2 2v14q0 2-2 2H5q-2 0-2-2V5q0-2 2-2ZM7.5 12l3 3 6-6',
 check:'m5 12 4.5 4.5L19 7',
 circle:'M3 12a9 9 0 1 0 18 0 9 9 0 1 0-18 0',
 left:'m15 5-7 7 7 7',right:'m9 5 7 7-7 7',
 info:'M12 21a9 9 0 1 1 0-18 9 9 0 0 1 0 18Zm0-10v5m0-9v.3',
 minus:'M5 12h14',plus:'M5 12h14M12 5v14',x:'m5 5 14 14M5 19 19 5',
 folder:'M3 7q0-2 2-2h5l2 2h7q2 0 2 2v9q0 2-2 2H5q-2 0-2-2ZM3 10h18',
 scan:'M5 8a8 8 0 0 1 15 2l-1-6m1 6h-6m5 6a8 8 0 0 1-15-2l1 6m-1-6h6',
 cloud:'M6 19a4.8 4.8 0 0 1-.7-9.5A7 7 0 0 1 19 10a4.5 4.5 0 0 1-.5 9Z',
 phone:'M8 2h8q2 0 2 2v16q0 2-2 2H8q-2 0-2-2V4q0-2 2-2ZM11 18h2'
};
const icon=name=>'<svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><path d="'+paths[name]+'"/></svg>';
const clean=x=>String(x??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const imageURL=s=>typeof s==='string'&&/^data:image\/(?:jpeg|jpg|png|webp|avif);base64,/i.test(s)?s:'';
const bytes=n=>n>=1073741824?(n/1073741824).toFixed(2)+' GB':n>=1048576?(n/1048576).toFixed(1)+' MB':Math.ceil((n||0)/1024)+' KB';
const time=n=>n==null?'估算中':n<60?Math.ceil(n)+' 秒':n<3600?Math.ceil(n/60)+' 分钟':Math.floor(n/3600)+' 小时 '+Math.floor(n/60%60)+' 分钟';
const date=s=>s?String(s).replace('T',' ').slice(0,16):'时间未知';
const photoTime=s=>s?String(s).replace('T',' '):'时间未知';
const allCategories=['all','landscape','portrait','review','excluded'];
const views={
 picks:['旅行精选','sparkle','收录自然风光、城市古迹与单人风景照。人物身份请到「人工复核」确认。'],
 all:['全部照片','photo','内容相同的文件只展示一次，所有原始位置均保留。'],
 recent:['最近取消收录','restore','取消收录 30 分钟后，仅清理与源文件内容相同的副本。可按原分类恢复收录。'],
 landscape:['风景照','mountain','以环境、自然风光或建筑为主体的照片。'],
 portrait:['单人照','person','包括未入选的单人照。请到「人工复核」核对照片中的人物和风景。'],
 favorites:['我的收藏','heart','收藏独立于精选和分类，重新扫描时保留。'],
 review:['待确认','review','可在这里批量修改分类。需要核对本人、风景和拍摄地点时，请点左侧「人工复核」。'],
 excluded:['已过滤','filter','多人照、截图、文档及其他照片。可重新分类，电脑源文件不变。'],
 trash:['回收站','trash','恢复后沿用原有收录和分类。彻底删除后只能手动重新导入原片并确认，电脑源文件和独立照片库原片均保留。']
};
const quickLabels={me:'单人照',nature:'风景照',exclude:'不收录'};
const quickButtons=[...scope.querySelectorAll('#quickBar [data-quick]')];
const pageSize=36;
const maxSelection=500,maxQuick=36;
let view='picks',category='portrait',page=1,total=0,photos=[],status=null,loadedVersion=-1,loadKey=0,selected=new Set(),selecting=false;
const selectedRecent=new Map();
let cleanupRevision;
let selectionRevision=null,reviewOrigin=null,locating=false;
let batchId=0,batchScope='all',historyRows='',selectedJob=0,resultKey='',resultToken=0,lastJob=0;
let reviewPanel=null,reviewOpen=false;
let dense=false,started=false,busy=false,loading=false,polling=false,toastTimer,searchTimer,lastRefresh=0;
let detail=null,detailKey=0,activePhoto=null,zoom=1,dx=0,dy=0,pan,editedNote=false;
let viewerIds=[],quickSaving=false,undoState=null,undoTimer;
const running=j=>j&&['扫描中','处理中'].includes(j.state);
const searching=()=>$('search').value.trim();
const inPicks=()=>view==='picks';
const inTrash=()=>view==='trash';
const inRecent=()=>view==='recent';
const restoreOnly=()=>inTrash()||inRecent();
const canRestoreRecent=p=>!p?.pick&&!!p?.recentAt&&['单人照','风景照','合照'].includes(p.recentKind);
const section=()=>inPicks()?'picks':allCategories.includes(view)?'all':view;
const canRemove=()=>section()==='all';
let savingPhotoState=false;
const visibleDialog=()=>[...scope.querySelectorAll('dialog[open]')].at(-1)||pageRoot;
const moveToast=()=>visibleDialog().append($('toast'));
function toast(msg,bad=false){
 if(!msg)return;
 const el=$('toast');moveToast();el.classList.toggle('bad',bad);el.textContent=msg;el.hidden=false;
 clearTimeout(toastTimer);toastTimer=setTimeout(()=>el.hidden=true,bad?6200:3000);
}
async function api(action,data={}){
 try{
  const result=await call(action,data);
  if(result?.ok===true)return result;
  throw Error(result?.error||'操作未完成，请稍后重试。');
 }catch(error){
  throw Error(error?.message||'暂时无法连接本地照片库。');
 }
}
function confirmAction(title,desc,yes='确认',destructive=false){
 if($('confirm').open)return Promise.resolve(false);
 $('confirmTitle').textContent=title;$('confirmDesc').textContent=desc;$('accept').textContent=yes;
 const modal=$('confirm');modal.classList.toggle('purgeConfirm',destructive);
 modal.showModal();$('reject').focus();
 return new Promise(resolve=>{
  const end=value=>{modal.close();resolve(value)};
  $('reject').onclick=()=>end(false);$('accept').onclick=()=>end(true);
  modal.oncancel=e=>{e.preventDefault();end(false)};
 });
}
function setup(){
 $('fullscreen').hidden=!!scope.host;
 scope.querySelectorAll('[data-icon]').forEach(el=>el.innerHTML=icon(el.dataset.icon));
 const navButtons=(keys,picks=false)=>keys.map(k=>{
  const [name,symbol]=views[k];
  const attr=picks?'data-view="picks" data-category="'+k+'"':'data-view="'+k+'"';
  const metric=picks?'picks_'+k:k;
  return '<button '+attr+' aria-label="'+name+'" title="'+name+'">'+icon(symbol)+'<span>'+name+'</span><small id="count-'+metric+'" data-metric="'+metric+'"></small></button>';
 }).join('');
 $('pickViews').innerHTML=navButtons(['portrait','landscape'],true)+navButtons(['favorites']);
 $('albumViews').innerHTML=navButtons(['all','recent']);
 for(const key of allCategories)$('allCategory').add(new Option(key==='all'?'全部分类':views[key][0],key));
 $('batchAction').innerHTML='<option value="">选择操作</option><optgroup label="照片收录">'+
  Object.entries(quickLabels).map(([key,name])=>'<option value="'+key+'">'+name+'</option>').join('')+
  '</optgroup><optgroup label="设置标记"><option value="like">添加收藏</option><option value="unlike">取消收藏</option></optgroup>';
 $('search').placeholder='搜索照片、地点或日期';
 $('search').title='可按地点线索、日期、文件名、备注、分类或复核提示搜索';
 scope.querySelectorAll('dialog').forEach(d=>d.addEventListener('close',moveToast));
 const narrow=matchMedia('(max-width:850px)');
 const adapt=()=>pageRoot.classList.toggle('compact',narrow.matches);adapt();narrow.addEventListener('change',adapt);
 $('collapse').onclick=()=>{
  const small=pageRoot.classList.toggle('compact');
  $('collapse').title=small?'展开侧栏':'收起侧栏';$('collapse').setAttribute('aria-label',$('collapse').title);
 };
}
// Enable the extra controls only when the backend reports the Friends edition. Keep personal menus and shortcuts intact.
let friendMounted=false,friendBusy=false;
const preferencesNow=()=>({
 single:$('friendSingle').checked,group:$('friendGroup').checked,
 selfie:$('friendSelfie').checked&&!$('friendSelfie').disabled
});
function syncFriendOptions(f){
 $('friendSingle').checked=f.single;
 $('friendGroup').checked=f.group;
 $('friendSelfie').checked=f.selfie;
}
function friendSummary(f){
 const parts=['风景照'];
 if(f.single)parts.push('单人照');
 if(f.group)parts.push('合照');
 if(f.selfie&&(f.single||f.group))parts.push('含旅行自拍');
 return parts.join(' · ');
}
function mountFriend(s){
 friendMounted=true;
 pageRoot.classList.add('friendEdition');
 $('backupsPanel').querySelector('.dbOnly').hidden=true;
 views.group=['合照','group','有本人和旅伴共同出镜的旅行照片。'];
 views.excluded[2]='未收录的其他照片、截图和文档，可手动调整。';
 allCategories.splice(allCategories.indexOf('portrait')+1,0,'group');
 $('allCategory').add(new Option('合照','group'),allCategories.indexOf('group'));
 const portrait=$('pickViews').querySelector('[data-category=portrait]');
 const personNav=document.createElement('div');
 personNav.className='friendPeople';
 personNav.setAttribute('role','group');personNav.setAttribute('aria-label','人物照');
 portrait.before(personNav);
 const label=document.createElement('div');
 label.innerHTML=icon('person')+'人物照';
 const group=document.createElement('button');
 group.dataset.view='picks';group.dataset.category='group';
 group.title='合照';group.setAttribute('aria-label','合照');
 group.innerHTML=icon('group')+'<span>合照</span><small id="count-picks_group" data-metric="picks_group"></small>';
 personNav.append(label,portrait,group);
 quickLabels.group='合照';
 $('batchAction').add(new Option('合照','group'),2);
 const pick=document.createElement('button');
 pick.disabled=true;pick.dataset.quick='group';
 pick.setAttribute('aria-pressed','false');
 pick.innerHTML=icon('group')+'合照<kbd aria-hidden="true"></kbd>';
 quickButtons[0].after(pick);quickButtons.splice(1,0,pick);
 quickButtons.forEach((b,i)=>{
   b.setAttribute('aria-keyshortcuts',String(i+1));
   b.title=quickLabels[b.dataset.quick]+'（'+(i+1)+'）';
   b.querySelector('kbd').textContent=String(i+1);
 });
 if(!s.friend.single&&!s.counts.picks_portrait&&inPicks()){
   category=s.friend.group?'group':'landscape';
   $('viewTitle').textContent=views[category][0];
 }
 setScreen(reviewOpen);
 $('friendSettings').hidden=false;
 $('friendArchive').hidden=false;
 $('vaultSwitchTitle').nextElementSibling.textContent='自动复制已收录的风景照、单人照和合照。';
 $('settingsForm').querySelector('.help').textContent='范围 128 至 8192 MB。';
 $('cacheSize').nextElementSibling.textContent='整理普通预览时保留所有缩略图和原片。预览不能代替原片备份。';
 $('backupSwitchTitle').nextElementSibling.textContent='程序运行时每天备份一次，只包含已存入原片库的原片。';
 syncFriendOptions(s.friend);
 $('friendAdjust').onclick=()=>$('settings').click();
 $('friendStart').onclick=$('friendRefs').onclick=()=>saveFriend('friendRefs',{});
 $('friendScenery').onclick=$('friendOnly').onclick=()=>saveFriend('friendPrefs',{single:false,group:false,selfie:false});
 $('friendOptions').onchange=()=>paintFriend(status);
 $('friendSave').onclick=()=>saveFriend('friendPrefs',preferencesNow());
 $('friendRedo').onclick=reselectFriend;
 // Ask for a selection scope if none is set. Neither mode selects photos of strangers by default.
 if(!s.friend.ready&&!s.counts.all&&inPicks()&&!reviewOpen&&!$('preferences').open){
   view='import';setScreen(false);
   $('library').hidden=$('searchBox').hidden=true;$('importCenter').hidden=false;
   pageRoot.dataset.ready='true';
 }
}
async function saveFriend(action,payload){
 if(busy||friendBusy||!status?.friend)return;
 const refs=action==='friendRefs';
 if(refs&&status.friend.refs&&!await confirmAction('更换本人参考照？','选择一整组新的本人单人照。验证通过后替换当前参考，历史收录与分类不变。','选择参考照'))return;
 if(busy||friendBusy)return;
 friendBusy=true;paintFriend(status);
 try{
   const result=await execute(action,payload);
   if(!result)return;
   syncFriendOptions(status.friend);
   toast((refs?'本人参考照已保存。':'精选偏好已保存。')+'新照片将精选'+friendSummary(status.friend)+'。');
 }finally{friendBusy=false;paintFriend(status)}
}
async function reselectFriend(){
 if(busy||friendBusy||$('friendRedo').disabled)return;
 const summary=friendSummary(status.friend);
 if(!await confirmAction('重新精选历史照片？','按已保存的偏好处理历史照片（'+summary+'）。自动收录结果可能变化，人工决定和原片保留。','开始重新精选'))return;
 if(busy||friendBusy||$('friendRedo').disabled||summary!==friendSummary(status.friend))return;
 if(await execute('friendReselect',{confirm:true})){
   if($('preferences').open)$('preferences').close();
   toast('已提交重新精选，可继续浏览照片。');
 }
}
function paintFriend(s){
 const f=s.friend,c=s.curation||{},blocking=friendBusy||!!c.running||!!running(s.job)||s.job?.state==='已暂停';
 if(!friendMounted)mountFriend(s);
 const usingPeople=$('friendSingle').checked||$('friendGroup').checked;
 $('friendSelfie').disabled=blocking||!usingPeople;
 const proposed=preferencesNow();
 // Preserve edits in progress when refreshing preferences.
 if(blocking&&usingPeople)proposed.selfie=$('friendSelfie').checked;
 const changed=Object.keys(proposed).some(k=>proposed[k]!==f[k]);
 $('friendSingle').disabled=$('friendGroup').disabled=blocking;
 $('friendSave').disabled=blocking||!changed||!f.refs;
 $('friendRefCount').textContent=f.refs?'本人参考照 · '+Number(f.refs)+' 张':'未设置本人参考照';
 $('friendWelcome').hidden=!!f.ready;
 $('friendIntake').hidden=$('dropZone').hidden=!f.ready;
 $('friendSummary').textContent='自动精选　'+friendSummary(f);
 $('friendStart').disabled=$('friendRefs').disabled=$('friendScenery').disabled=$('friendOnly').disabled=blocking;
 $('friendStart').textContent=friendBusy?'正在处理…':'选择本人参考照';
 $('friendRefs').querySelector('span').textContent=friendBusy?'正在处理…':f.refs?'更换本人参考照':'选择本人参考照';
 $('friendOnly').hidden=!!f.ready;
 $('friendOptions').hidden=!f.refs;
 $('friendSpace').hidden=!f.spaceWarning;
 $('friendSpace').textContent=f.spaceWarning||'';
 $('friendArchive').textContent='全量备份与迁移副本会包含已保存的私人参考照。普通和每日备份不含参考照，恢复后需重新设置本人识别。';
 const message=friendBusy?'正在处理，请稍候。':c.running?(c.notice||'正在精选，可以继续浏览照片。'):
    blocking?'导入结束后可更改精选设置。':c.notice||'';
 $('friendFeedback').textContent=message;
 $('friendRedo').hidden=!s.counts.all||!f.ready;
 $('friendRedo').disabled=blocking||!s.counts.all||!f.ready||changed;
 $('friendRedo').title=changed?'请先保存精选偏好':'按已保存的偏好重新精选';
 $('settingsForm').querySelector('button').disabled=!!c.running;
 $('curationSettings').hidden=$('curatePicks').hidden=$('autoCurationHint').hidden=true;
 if(inPicks()){
   const label=category==='landscape'?'精选自然风光、城市街景和沿途景色。':
     (category==='group'?'你与旅伴共同出镜的旅行照片。':'你的单人旅行照和已确认的背影。')+'存疑照片可在「人工复核」里确认。';
   $('viewDesc').textContent=message||label;
 }
}
function paintModes(){
 $('openTrash').setAttribute('aria-current',inTrash()?'page':'false');
 $('sortTrashed').hidden=$('sortTrashed').disabled=!inTrash();
 $('sort').hidden=inRecent();
}
function paintStatus(s){
 if(s.friend&&!friendMounted)mountFriend(s);
 const count=(s.counts.trash??0).toLocaleString('zh-CN');
 $('trashCount').textContent=count;
 $('openTrash').setAttribute('aria-label','回收站，'+count+' 张照片');
 for(const n of $('nav').querySelectorAll('[data-metric]'))n.textContent=(s.counts[n.dataset.metric]??0).toLocaleString('zh-CN');
 const j=s.job;
 $('jobLink').dataset.state=running(j)?'active':j?.errors?'warning':j?'ok':'';
 const pending=reimportPending(s);
 if(pending)$('jobLink').dataset.state='warning';
 $('jobLabel').textContent=pending?pending.count+' 张待确认':j&&running(j)?j.state+(j.total?' '+j.done+'/'+j.total:''):j&&['已暂停','等待重连','有失败'].includes(j.state)?'任务'+j.state:'导入记录';
 $('notice').textContent=s.notice||'';$('notice').hidden=!s.notice;
 paintModes();
 paintCuration(s);
 if(view==='import')paintImport(s);
 const reference=$('cameraReferenceStatus'),savedCount=Number(s.curation?.referenceCount)||0;
 if(reference){
   reference.hidden=!!s.friend||!savedCount;
   reference.textContent=reference.hidden?'':savedCount>0?
     '已独立保存 '+savedCount+' 张本人识别参考候选。清理普通预览不影响这些副本，备份中也会包含它们。':
     '独立本人参考校验失败，请先保留来源照片并核对备份。';
 }
 const clearable=s.cacheClearableBytes??s.cacheBytes??0;
 $('cacheSize').textContent=s.friend?'共 '+bytes(s.cacheBytes)+' · 可整理 '+bytes(clearable):'共 '+bytes(s.cacheBytes)+' · 已保护相机预览 '+Number(s.cacheProtectedCount||0).toLocaleString('zh-CN')+
  ' 张（'+bytes(s.cacheProtectedBytes)+'） · 可整理 '+bytes(clearable);
 $('trim').disabled=Boolean(s.curation?.running)||!clearable;
}
function paintCuration(s){
 if(s?.friend)return paintFriend(s);
 const c=s?.curation;
 const framed=!!c?.framing;
 $('autoCurationHint').hidden=!framed;
 const locked=Number(c?.protected)||0;
 if(locked){
   const intro=Number(locked).toLocaleString('zh-CN')+' 张已有照片的收录与分类已锁定，仍可手动修改。';
   $('autoCurationHint').textContent=intro+' 导入后仅自动筛选新增照片。';
   $('curationPrivacy').textContent=intro+' 仅在本机比对旅行构图和人物，不保存人脸特征。';
 }
 const enabled=Boolean(c&&(s.counts.all||c.active||c.running));
 const show=enabled&&inPicks()&&(c.available||c.active||c.running);
 $('curationSettings').hidden=!enabled;
 $('curatePicks').hidden=!show;
 $('settingsForm').querySelector('button').disabled=Boolean(c?.running);
 if(!enabled){
   if(inPicks()&&$('viewDesc').textContent!==views[view][2])$('viewDesc').textContent=views[view][2];
   return;
 }
 const importing=running(s.job),blocked=Boolean(c.running||importing);
 const pending=c.active&&c.pending>0?Number(c.pending).toLocaleString('zh-CN')+' 张新增照片待精选':'';
 const label=locked?'精选新增照片':!framed?'开启自动精选':'重新精选';
 $('curatePicks').lastChild.textContent=$('curateSettings').lastChild.textContent=label;
 $('curatePicks').title=$('curateSettings').title=locked?'仅处理未锁定的新照片，已锁定照片的收录与分类保持不变。':label;
 const rule=locked&&c.personalized?'新照片按个人偏好精选':framed?'自动精选已开启':c.active?'个人精选':'常规精选';
 const state=c.running?'正在更新精选，可继续浏览照片':importing?(framed?'导入完成后自动复筛新增照片':'导入完成后可重新精选'):
    !c.available?'重新精选需要已登记的手机 Camera 照片':'';
 const message=[state,c.notice,pending].filter(Boolean).join(' · ');
 $('curatePicks').disabled=$('curateSettings').disabled=blocked||!c.available;
 $('undoCuration').hidden=!c.active||!!locked;
 $('undoCuration').disabled=blocked||!c.active||!!locked;
 $('curationRule').textContent=rule;
 const info=message||(framed?'可在「人工复核」核对存疑照片，在「全部照片」修改分类。':'点「开启自动精选」对照片库启用自动精选。');
 if($('curationStatus').textContent!==info)$('curationStatus').textContent=info;
 if(!inPicks())return;
 const desc=(show&&message)||(!framed?views[view][2]:
   category==='portrait'?'收录你的单人旅行照和已确认的背影。存疑的人物可在「人工复核」查看。':
   '精选自然风光、城市街景、名胜古迹和沿途景色。');
 if($('viewDesc').textContent!==desc)$('viewDesc').textContent=desc;
}
async function curate(undo){
 const button=undo?$('undoCuration'):$('curateSettings');
 if(button.disabled||button.hidden||$('curationSettings').hidden||busy)return;
 const c=status?.curation;
 const accepted=undo?
   await confirmAction('恢复原精选规则？','停止自动人物比对，恢复按画面内容和人数推荐。其他人的单人照和工作照可能重新出现。原图和手动编辑保留。','恢复原规则'):
   c?.protected?await confirmAction('仅精选新增照片？','只处理未锁定的新照片。已锁定的 '+Number(c.protected).toLocaleString('zh-CN')+
     ' 张照片及其收录、分类保持不变。原片与人工复核记录保留。','精选新增照片'):
   await confirmAction(c?.framing?'重新精选旅行照片？':'开启旅行照片自动精选？',$('curationScope').textContent+
     $('curationPrivacy').textContent+'重新计算后，部分照片可能移出精选。原图和手动核对记录保留。','开始精选');
 if(!accepted)return;
 if(button.disabled||button.hidden||$('curationSettings').hidden||busy)return toast('任务状态已变化，请稍后再试。');
 const ok=await execute('curate',{mode:undo?'undo':'personal'});
 if(ok&&$('preferences').open)$('preferences').close();
 if(ok&&status?.curation?.running)toast('正在更新精选，可继续浏览照片。');
}
function paintHistory(history=[]){
 const jobs=history.slice(0,20);
 if(status?.friend)$('history').hidden=!jobs.length;
 const rows=jobs.map(j=>{
  const id=Number(j.id),n=Number(j.available);
  const link=n>0&&id>0?'<button class="link" data-batch="'+id+'">查看 '+n+' 张</button><button class="link" data-summary="'+id+'">详情</button>':'—';
  return '<tr><td>'+clean(date(j.created))+'<small>'+clean(j.current||'任务 #'+id)+'</small></td><td>'+clean(j.state)+'</td>'+
    [j.added,j.duplicates,j.skipped,j.errors].map(v=>'<td>'+Number(v||0)+'</td>').join('')+'<td>'+link+'</td></tr>';
 }).join('');
 $('historyCount').textContent=jobs.length?'最近 '+jobs.length+' 次':'暂无记录';
 $('historyTable').hidden=!jobs.length;
 if(historyRows!==rows){$('historyBody').innerHTML=rows;historyRows=rows}
}
function paintBatchReport(s){
 const recent=s.job,rows=s.history||[],el=$('intakeResults');
 if(recent?.id!==lastJob){lastJob=recent?.id;selectedJob=0}
 const j=rows.find(r=>r.id===selectedJob)||rows[0]||recent;
 if(!j?.id||!Number(j.available??j.added)||running(j)||running(recent)||s.curation?.running||reviewOpen){
  el.hidden=true;resultKey='';resultToken++;return;
 }
 const key=[j.id,j.available,s.revision,s.storedCount,s.savingOriginals,s.curation?.pending,j.state].join('/');
 if(key===resultKey)return;
 resultKey=key;
 const token=++resultToken,job=Number(j.id);
 const button='<button class="primary" data-batch="'+job+'">查看本批照片 · '+Number(j.available??j.added)+'</button>';
 el.hidden=false;
 el.innerHTML='<div class="row">'+button+'<small>正在汇总本批照片…</small></div>';
 api('batchSummary',{batch:job}).then(r=>{
  if(token!==resultToken||view!=='import')return;
  const picked=Number(r.picked),stored=r.stored;
  const lack=stored==null?null:r.available-stored;
  const tagged=(type,title,n)=>'<button data-scope="'+type+'" data-batch="'+job+'" '+(n?'':'disabled')+'>'+title+' · '+n+'</button>';
  const review='<button data-review-batch="'+job+'" '+(r.pending===0?'disabled':'')+'>仅复核本批'+(r.pending==null?'':' · '+Number(r.pending))+'</button>';
  el.innerHTML='<div class="row"><h3>本批导入 · '+r.available+' 张</h3><small>任务 #'+job+'　'+clean(date(j.created))+'</small><div class="spacer"></div>'+
    (j.id!==recent?.id?'<button class="link" data-summary="0">最近一批</button>':'')+
    '<button class="link" data-summary="'+job+'">刷新</button></div>'+
    '<div class="intakeLinks">'+button+tagged('picked','查看已入选',picked)+review+'</div>'+
    '<p class="coverage">'+(s.savingOriginals?'正在保存原片　':'')+
    (stored==null?'无法核实独立副本，请到照片存储检查。':'已入选原片有副本 '+r.savedPicks+' / '+picked+'　·　本批照片中 '+lack+' 张仍需保留来源')+
    (lack?' <button class="link" data-batch="'+job+'" data-scope="dependent">查看这 '+lack+' 张</button>':'')+'</p>'+
    '<p class="intakeNote">统计本批新增和确认重新加入的照片，按文件名与大小初查。清理源文件前，请另行校验原片和备份。</p>';
 }).catch(()=>{if(token===resultToken)el.innerHTML=button+' <button class="link" data-summary="'+job+'">重新读取本批统计</button>'});
}
// Issue a batch token only for files picked or dropped in this session. Skip counts from scans cannot trigger confirmation.  只有当前会话手动选择或拖入的文件才能取得本批令牌，普通扫描的跳过数不能触发确认。
let reimportPage=null,reimportSaving=false,handledToken=null;
function reimportPending(s){
 const p=s.purged;
 return p?.job===s.job?.id&&p?.token&&p.token!==handledToken&&p.items?.length&&p.count>=p.items.length?p:null;
}
function reimportReport(s){
 const n=Number(s.job.purged||0);
 if(!n)return '';
 const restored=Number(s.job.reimported||0),pending=Number(reimportPending(s)?.count||0);
 const parts=['本批 '+n+' 张照片曾彻底删除','已重新加入 '+restored+' 张'];
 if(pending)parts.push('待确认 '+pending+' 张');
 if(n>restored+pending)parts.push('未重新加入 '+(n-restored-pending)+' 张');
 return '<p class="reimportNote">'+parts.join(' · ')+'。同图只计一次。重新加入的照片列入本批，单独统计。</p>';
}
function reimportIds(){
 const boxes=$('reimportList').querySelectorAll('input');
 return reimportPage.items.filter((item,i)=>boxes[i].checked).map(item=>item.id);
}
function syncReimport(){
 if(!reimportPage)return;
 const n=reimportIds().length,all=$('reimportAll');
 all.checked=n===reimportPage.items.length;all.indeterminate=n>0&&!all.checked;
 $('reimportCount').textContent='本页已选 '+n+' 张';
 $('reimportAccept').textContent=n?'确认重新加入 '+n+' 张':'确认重新加入';
 $('reimportAccept').disabled=!n||reimportSaving;
}
function closeReimport(){
 $('reimport').close();$('reimportList').replaceChildren();reimportPage=null;
}
function paintReimport(s){
 if(reimportSaving)return;
 const p=reimportPending(s);
 if(reimportPage){
  if(p?.token===reimportPage.token&&p.job===reimportPage.job)return;
  closeReimport();
 }
 if(!p||busy||reviewOpen||scope.host?.hidden||document.hidden||scope.querySelector('dialog[open]'))return;
 reimportPage=p;
 const more=p.count>p.items.length;
 $('reimportTitle').textContent='发现 '+p.count+' 张曾彻底删除的照片';
 $('reimportPageLabel').textContent=more?'全选本页 '+p.items.length+' 张':'全选';
 $('reimportCancel').textContent=more?'取消全部待选':'取消';
 $('reimportSkip').hidden=!more;
 $('reimportError').hidden=true;
 const list=$('reimportList');
 list.innerHTML=p.items.map(item=>'<label><input type="checkbox"><span>'+clean(item.name)+
   (item.folder?'<small>'+clean(item.folder)+'</small>':'')+'</span></label>').join('');
 list.scrollTop=0;syncReimport();
 $('reimport').showModal();$('reimportCancel').focus();
}
async function finishReimport(mode){
 const p=reimportPage;
 if(!p||busy||reimportSaving)return;
 const ids=mode==='accept'?reimportIds():[];
 if(mode==='accept'&&!ids.length||mode==='skip'&&p.items.length>=p.count)return;
 const cancel=mode==='cancel',payload={job:p.job,token:p.token};
 const dialog=$('reimport'),error=$('reimportError');
 busy=reimportSaving=true;dialog.inert=true;error.hidden=true;
 if(ids.length)$('reimportCount').textContent='正在核验 '+ids.length+' 张原片…';
 try{
  const r=cancel?await api('discardReimport',payload):await api('confirmReimport',{...payload,ids});
  handledToken=p.token;closeReimport();
  if(ids.length)toast('已重新加入 '+Number(r.count)+' 张照片，沿用原收录与分类。');
 }catch(e){
  if(cancel){
   handledToken=p.token;closeReimport();
   toast('未重新加入照片。如需加入，请再次手动导入。',true);
  }else{
   error.hidden=false;error.textContent=e.message;
  }
 }finally{
  busy=reimportSaving=false;dialog.inert=false;
  if(reimportPage){syncReimport();$('reimportCancel').focus()}
  resultKey='';await refresh(true);
 }
}
function paintImport(s){
 const j=s.job,c=s.curation||{};
 paintHistory(s.history);
 $('job').hidden=!j;
 if(j){
  const action=(key,text)=>'<button data-job="'+key+'">'+text+'</button>';
  const pending=['已暂停','等待重连'].includes(j.state);
  const controls=running(j)?action('pause','暂停')+action('cancel','取消任务'):pending?action('resume','继续扫描')+action('cancel','取消任务'):j.errors||j.state==='有失败'?action('retry','重扫失败范围'):'';
  const parts=['新增 '+j.added,'重复 '+j.duplicates,'跳过 '+j.skipped,'失败 '+j.errors];
  const empty=j.state==='已完成'&&!j.total&&!j.done;
  const caption=empty&&!j.purged?'未找到可导入的照片':j.state==='已完成'?'文件登记完成':j.state;
  const extra=c.running?(s.friend?clean(c.notice||'正在后台精选照片，仍可继续浏览'):'全库正在精选新增照片'):c.active&&c.pending?'全库尚有 '+Number(c.pending)+' 张待精选':c.framing&&j.state==='已完成'&&j.added>0?'新增精选已处理':s.friend&&j.state==='已暂停'?clean(j.notice||'已保留进度'):'';
  const markup='<div class="row"><h3>'+clean(caption)+'</h3><small>'+clean(j.current)+'</small><div class="spacer"></div>'+controls+'</div>'+
   (running(j)?'<progress aria-label="登记进度" max="'+Math.max(j.total||0,1)+'"'+(j.total?' value="'+Number(j.done)+'"':'')+'></progress>':'')+
   '<div class="row"><p>'+(running(j)?(j.total?Number(j.done)+' / '+j.total:'正在统计')+'　':'')+parts.join('　')+'</p><div class="spacer"></div><small>已用 '+time(j.seconds)+(running(j)?'　剩余 '+time(j.remaining):'')+'</small></div>'+
   (extra?'<p class="stageNote">'+extra+'</p>':'')+reimportReport(s);
  if($('job').dataset.mark!==markup){$('job').innerHTML=markup;$('job').dataset.mark=markup}
 }
 paintBatchReport(s);
 paintReimport(s);
 const active=s.friend?[]:s.sources.filter(x=>x.watch);
 const legacy=$('activeReceivers');
 legacy.hidden=!active.length;
 const receivers=active.map(x=>'<span>此前已开启自动接收 · '+clean(x.name)+' <button class="link" data-end-watch="'+Number(x.id)+'">停止接收</button></span>').join('');
 if(legacy.dataset.content!==receivers){legacy.innerHTML=receivers;legacy.dataset.content=receivers}
 const reason=c.running?'正在精选新增照片，处理完成后可以继续导入。':running(j)?'请等当前导入结束后再添加。':j?.state==='已暂停'?'请先继续或取消已暂停的任务。':'';
 $('importReason').textContent=reason;$('importReason').hidden=!reason;
 scope.querySelectorAll('[data-summary]').forEach(b=>b.disabled=Boolean(running(j)||c.running));
 scope.querySelectorAll('[data-choose]').forEach(b=>b.disabled=Boolean(reason||s.friend&&!s.friend.ready));
 scope.querySelectorAll('[data-job="resume"],[data-job="retry"]').forEach(b=>b.disabled=Boolean(c.running));
}
async function refresh(force=false){
 if(!started||(polling||savingPhotoState||locating)&&!force)return;
 const token=++refresh.seq;polling=true;
 try{
  const s=await api('status');
  if(token!==refresh.seq)return;
  status=s;paintStatus(s);
  if(reviewOpen)return;
  const dirty=s.revision!==loadedVersion;
  $('update').hidden=!dirty;
  if(view!=='import'&&(force||dirty&&!loading&&!selecting&&!$('viewer').open&&(!running(s.job)||Date.now()-lastRefresh>5500))){
    await load();
  }else if(inRecent()&&!loading)await refreshCleanup(s.cleanupRevision);
 }catch(e){
  $('notice').hidden=false;$('notice').textContent='照片库暂时无法更新。'+e.message;
  if(force)toast(e.message,true);
 }finally{if(token===refresh.seq)polling=false}
}
refresh.seq=0;
async function execute(action,data={},response){
 if(busy){toast('正在处理上一步操作，请稍候。');return null}
 busy=true;
 try{
  const r=response||await api(action,data);
  if(!r.ok)throw Error(r.error||'操作未完成');
  if(r.cancelled)return null;
  if(['folder','reveal'].includes(action))return r;
  if(['choose','drop','scan','retry','resume','pause','cancel'].includes(action)){
   if(view!=='import'&&!$('viewer').open)navigate('import');
   toast(({pause:'已请求暂停',resume:'已请求继续',cancel:'已请求取消'})[action]||'已提交导入任务');
  }
  if(action==='edit'&&$('viewer').open){
   await refresh(false);
   if(activePhoto&&rereadNeeded(data))await openPhoto(activePhoto.id,true);
  }else await refresh(true);
  return r;
 }catch(e){toast(e.message,true);return null}
 finally{busy=false}
}
function rereadNeeded(data){return data.ids?.includes(activePhoto.id)}
function setScreen(review){
 reviewOpen=review;
 $('libraryMain').hidden=review;
 $('reviewHub').hidden=!review;
 $('openReview').setAttribute('aria-current',review?'page':'false');
 scope.querySelectorAll('#rail [data-view]').forEach(b=>{
  const active=!review&&b.dataset.view===section()&&(!b.dataset.category||b.dataset.category===category);
  b.setAttribute('aria-current',active?'page':'false');
 });
}
function leaveReview(restore=true){
 if(!reviewOpen)return true;
 if(reviewPanel?.isBusy()){toast('正在保存复核结果，请稍候。');return false}
 reviewPanel?.hide();
 setScreen(false);
 const origin=reviewOrigin;reviewOrigin=null;resultKey='';
 if(restore){
  if(origin)locatePhoto(origin,true);
  else{$('openReview').focus({preventScroll:true});layout();refresh(true)}
 }
 return true;
}
async function enterReview(id,reviewBatch=0){
 if(reviewOpen||locating)return;
 if(!started||!status||busy)return toast('请稍候，照片库正在处理上一步操作。');
 if(loading||searchTimer)loadedVersion=-1;
 if(searchTimer)page=1;
 clearTimeout(searchTimer);searchTimer=null;
 loadKey++;loading=false;$('gallery').inert=false;$('gallery').setAttribute('aria-busy','false');
 setSelecting(false);
 setScreen(true);
 try{
  if(!reviewPanel){
   const hub=$('reviewHub');
   const root=hub.shadowRoot||hub.attachShadow({mode:'open'});
   root.replaceChildren($('reviewTemplate').content.cloneNode(true));
   reviewPanel=window.mountPhotoReview(root,{
    initialView:'portrait',initialBatch:reviewBatch||undefined,friend:!!status?.friend,
    call:(action,payload={})=>call('review',{action,payload}),
    onChange:()=>{loadedVersion=-1;return refresh(true)},
    onExit:()=>leaveReview()
   });
  }
  if(Number.isSafeInteger(id)){
   if(!await reviewPanel.openOne(id)&&reviewOpen)toast('暂时无法核对这张照片，请刷新后重试。',true);
  }else await reviewPanel.show(reviewBatch||undefined);
 }catch{
  leaveReview();
  toast('人工复核组件未能加载，请检查照片库程序文件是否完整。',true);
 }
}
function navigate(next,batch=0,keepFilters=inPicks()&&next==='picks',nextCategory=category,scopeName='all'){
 if(savingPhotoState||(!views[next]&&next!=='import'))return;
 if(next==='trash'||next==='recent')clearQuickUndo();
 if(!leaveReview(false))return;
 batchId=allCategories.includes(next)&&Number.isInteger(batch)&&batch>0?batch:0;
 clearTimeout(searchTimer);searchTimer=null;view=next;category=nextCategory;loadKey++;loading=false;
 batchScope=batchId?scopeName:'all';
 const center=view==='import';
 if(center){resultKey='';resultToken++}
 setScreen(false);
 paintModes();
 $('library').hidden=center;$('importCenter').hidden=!center;$('searchBox').hidden=center;
 if(center){if(status)paintImport(status);refresh();return}
 if(!keepFilters){
  $('search').value='';$('sort').value=inTrash()?'trashed':inRecent()?'recent':view==='picks'?'quality':'date';
 }
 $('allCategory').hidden=section()!=='all';
 if(!$('allCategory').hidden)$('allCategory').value=view;
 $('viewTitle').textContent=batchId?({picked:'本批已入选',dependent:'本批仍需保留来源'}[batchScope]||'本批导入'):inPicks()?views[category][0]:views[section()][0];
 $('viewDesc').textContent=batchId?'导入任务 #'+batchId+' · 本批新增和确认重新加入的照片':views[view][2];
 paintCuration(status);
 $('exitBatch').hidden=!batchId;
 resetResults();
}
function resetResults(){
 clearTimeout(searchTimer);searchTimer=null;
 page=1;setSelecting(false);$('results').scrollTop=0;paintModes();load();
}
function empty(title,desc,button,act){
 $('empty').hidden=false;$('emptyTitle').textContent=title;$('emptyDesc').textContent=desc;
 $('emptyAction').hidden=!button;$('emptyAction').textContent=button||'';$('emptyAction').onclick=act||null;
}
function showEmpty(){
 if(searching())return empty('当前条件下没有照片','换个关键词再试。','清除筛选',()=>{$('search').value='';resetResults()});
 if(inTrash())return empty('回收站是空的','可以在「全部照片」中移除单张或多张照片。','查看全部照片',()=>navigate('all'));
 if(inRecent())return empty('暂无取消收录的照片','只有曾经入选、后来手动取消收录的照片会出现在这里。','查看全部照片',()=>navigate('all'));
 if(!status?.counts?.all&&status?.counts?.trash)return empty('照片已移入回收站','可以恢复照片，原有收录与分类会一并显示。','前往回收站',()=>navigate('trash'));
 if(!status?.counts?.all)return empty('从第一张旅行照片开始','添加照片，或直接拖入一个文件夹。','导入照片',()=>navigate('import'));
 if(inPicks())return empty('此分类暂无精选照片','可在「人工复核」中确认存疑照片。','人工复核',enterReview);
 if(batchId&&view!=='all')return empty('本批导入中没有此类照片','','查看本批全部照片',()=>navigate('all',batchId,true));
 const message={picks:'还没有入选的照片',all:'暂无照片',review:'没有待确认的照片',favorites:'还没有收藏',excluded:'没有被过滤的照片'};
 empty(message[view]||'暂无'+views[view][0],view==='favorites'?'点击照片上的心形按钮，即可在这里找到它。':'','查看全部照片',()=>navigate('all'));
}
function layout(){
 const box=$('gallery'),width=Math.floor(box.getBoundingClientRect().width),gap=parseFloat(getComputedStyle(box).columnGap)||10;
 if(!width||!box.childElementCount)return;
 const target=dense?Math.max(112,Math.min(166,width/6.7)):Math.max(154,Math.min(246,width/4.6));
 let row=[],sum=0;
 function arrange(last=false){
   const room=width-(row.length-1)*gap;
   const h=last?Math.min(target*1.1,room/sum):room/sum;
   let left=room;
   row.forEach((node,i)=>{
     const w=!last&&i===row.length-1?left:Math.min(left,Math.floor(Number(node.dataset.ratio)*h));
     node.style.width=w+'px';node.style.height=Math.round(h)+'px';left-=w;
   });
   row=[];sum=0;
 }
 for(const node of box.children){
   const ratio=Number(node.dataset.ratio);
   if(row.length&&Math.abs((width-(row.length-1)*gap)/sum-target)<Math.abs((width-row.length*gap)/(sum+ratio)-target))arrange();
   row.push(node);sum+=ratio;
   if(sum*target+gap*(row.length-1)>=width)arrange();
 }
 if(row.length)arrange(true);
}
new ResizeObserver(layout).observe($('gallery'));
// Expiry only permits verification. Show the cleared status once the local store confirms cleanup.  到期只表示可以核验。只有本机原片库返回清理结果后，才显示「已清理」。
function cleanupInfo(item){
 if(!item)return null;
 const {state,due,reason}=item;
 const minutes=Number.isFinite(due)?Math.ceil((due-Date.now())/60000):0;
 switch(state){
  case 'waiting':return ['clock',minutes>0?minutes+' 分钟后核验':'等待核验',
    '恢复收录可取消清理。只有确认源文件与副本内容相同，才清理副本。'];
  case 'protected':return ['lock','副本受保护',reason||'未能确认另有相同的原片，已保留独立照片库副本。'];
  case 'removed':return ['check','副本已清理',reason||'电脑源文件未改动。重新保存原片需要源文件可用。'];
  case 'retained':return ['folder','副本已保留',reason||'当前不清理这份原片副本。'];
  case 'none':return ['info','无独立副本',reason||'独立照片库没有此照片的副本，请保留电脑源文件。'];
  default:return null;
 }
}
function showCleanup(slot,item){
 if(!slot)return;
 const state=cleanupInfo(item),[symbol,label,hint]=state||[];
 const retry=slot.id==='cleanupDetail'&&item?.state==='protected'&&Number.isFinite(item.due)&&item.due>0&&item.due<=Date.now();
 if(slot.dataset.label===(label||'')&&slot.title===(hint||'')&&retry===!!slot.querySelector('#cleanupRetry'))return;
 slot.dataset.label=label||'';
 slot.dataset.state=state?item.state:'';
 slot.hidden=!state;
 slot.title=hint||'';
 const shot=slot.closest('.shot');
 if(shot){
  const title=[shot.dataset.caption,label,hint].filter(Boolean).join('\n');
  shot.title=title;shot.setAttribute('aria-label',title);
 }
 slot.innerHTML=state?icon(symbol)+'<span>'+clean(label)+'</span>'+(!shot?'<p>'+clean(hint)+'</p>':''):'';
 if(retry){
  const button=document.createElement('button');
  button.className='link';button.id='cleanupRetry';button.textContent='重新核验';
  button.onclick=retryCleanup;slot.append(button);
 }
}
async function retryCleanup(){
 const p=activePhoto,due=p?.cleanup?.due;
 if(busy||!inRecent()||!detail||p?.cleanup?.state!=='protected'||!Number.isFinite(due)||due<=0||due>Date.now())return;
 if(!await confirmAction('重新核验这张照片？','只有电脑上的源文件已恢复且与副本内容完全一致，才会清理独立照片库的副本。无法核验时继续保留。源文件和备份不变。','重新核验'))return;
 if(busy||!inRecent()||activePhoto!==p||p.cleanup?.state!=='protected'||p.cleanup.due!==due)return;
 busy=savingPhotoState=true;syncQuick();
 const button=$('cleanupRetry');
 if(button)button.disabled=true;
 try{
  const {cleanup}=await api('cleanupRetry',{id:p.id,due});
  if(!cleanup)throw Error('请刷新后查看当前状态。');
  p.cleanup=cleanup;
  const i=photos.findIndex(row=>row.id===p.id);
  if(i>=0){
   photos[i].cleanup=cleanup;
   showCleanup($('gallery').children[i]?.querySelector('.cleanupPill'),cleanup);
  }
  if(activePhoto===p)showCleanup($('cleanupDetail'),cleanup);
  toast(cleanup.state==='removed'?'副本已清理，电脑源文件不变。':'核验完成，副本已保留。');
 }catch(error){
  toast('重新核验未完成。未通过核验的副本会保留。'+error.message,true);
 }finally{
  cleanupRevision=undefined;
  busy=savingPhotoState=false;syncQuick();
  if(button)button.disabled=false;
 }
}
async function refreshCleanup(revision){
 // Update countdowns during normal polling. Copy status changes must preserve selection, scrolling and full-screen viewing.
 const current=detail&&$('viewer').open?activePhoto:null;
 const rows=current?[...photos,current]:photos;
 if(!rows.length)return;
 if(revision!=null&&cleanupRevision!==revision){
  const key=loadKey,viewer=detailKey;
  const {items}=await api('cleanupStatus',{ids:[...new Set(rows.map(p=>p.id))]});
  if(key!==loadKey||viewer!==detailKey||!inRecent()||reviewOpen||savingPhotoState)return;
  const states=new Map(items.map(p=>[p.id,p.cleanup]));
  for(const p of rows)if(states.has(p.id))p.cleanup=states.get(p.id);
  cleanupRevision=revision;
 }
 photos.forEach((p,i)=>showCleanup($('gallery').children[i]?.querySelector('.cleanupPill'),p.cleanup));
 if(current)showCleanup($('cleanupDetail'),current.cleanup);
}
async function card(p){
 const node=document.createElement('article'),id=Number(p.id);
 const shot=document.createElement('button');
 shot.className='shot';shot.dataset.photo=id;shot.title=[p.name,p.reason].filter(Boolean).join('\n');
 if(p.confirmedTime)shot.title+='\n人工确认时间 · '+photoTime(p.confirmedTime);
 shot.setAttribute('aria-label',p.name||'查看照片');
 let picture=null;
 if(imageURL(p.thumb)){
  const img=new Image();img.alt=p.name;img.src=p.thumb;img.draggable=false;
  try{await img.decode();if(img.naturalWidth)picture=img}catch{}
 }
 node.dataset.ratio=picture?Math.max(.45,Math.min(3,picture.naturalWidth/picture.naturalHeight)):1.4;
 if(picture)shot.append(picture);else shot.innerHTML='<span class="blankThumb">'+icon('photo')+'暂无小图</span>';
 const desc=document.createElement('figcaption');
 const meta=inRecent()?p.recentKind:p.excluded?'不收录':p.label;
 const text=inRecent()?'取消于 '+date(p.recentAt):inTrash()?'移除于 '+date(p.trashedAt):p.date?p.date.slice(0,10):p.name;
 if(inRecent()){
  desc.className='recentCaption';
  shot.title=shot.dataset.caption=[p.name,'原分类 · '+meta,text].join('\n');
  shot.setAttribute('aria-label',shot.title);
  const slot=document.createElement('span');
  slot.className='cleanupPill';shot.append(slot);
  showCleanup(slot,p.cleanup);
 }
 desc.innerHTML='<span class="ellipsis">'+clean(text)+'</span><div class="spacer"></div><small>'+clean(meta)+'</small>';
 shot.append(desc);node.append(shot);
 const badge=restoreOnly()?'':p.marked?'已标记未收录':p.groupSize>1&&p.best?'首选':p.manual?'手动调整':view==='picks'?'画质 '+p.score:p.pick?'精选':p.copies>1?p.copies+' 份文件':'';
 const fav='<button class="corner fav" data-fav="'+id+'" aria-label="收藏" title="'+(p.favorite?'取消收藏':'收藏')+'" aria-pressed="'+!!p.favorite+'">'+icon('heart')+'</button>';
 node.insertAdjacentHTML('beforeend','<span class="stamp">'+clean(badge)+'</span><button class="corner check" data-select="'+id+'" aria-pressed="false" aria-label="选择照片" title="选择照片">'+icon('circle')+'</button>'+(restoreOnly()?'':fav));
 return node;
}
function listingQuery(){
 return {view,...(inPicks()?{category}:{}),page,size:pageSize,source:0,q:$('search').value.trim(),sort:$('sort').value,...(batchId?{batch:batchId,batchScope}:{})};
}
async function load(){
 if(!started||view==='import'||reviewOpen)return;
 const key=++loadKey,version=status?.revision,storageVersion=status?.cleanupRevision;
 loading=true;$('gallery').inert=true;$('gallery').setAttribute('aria-busy','true');
 try{
  const r=await api('list',listingQuery());
  if(key!==loadKey)return;
  if(page>1&&!r.items.length){page=Math.max(1,Math.ceil(r.total/pageSize));return load()}
  const nodes=await Promise.all(r.items.map(card));if(key!==loadKey)return;
  total=r.total;photos=r.items;loadedVersion=r.revision??version;lastRefresh=Date.now();
  if(inRecent())cleanupRevision=storageVersion;
  $('empty').hidden=true;$('gallery').replaceChildren(...nodes);layout();
  if(!total)showEmpty();
  $('viewCount').textContent=total.toLocaleString('zh-CN')+' 张';
  $('pager').hidden=total<=pageSize;$('pageText').textContent=page+' / '+Math.ceil(total/pageSize);
  $('prevPage').disabled=page<=1;$('nextPage').disabled=page*pageSize>=total;
  $('update').hidden=loadedVersion===status?.revision;
  if(selected.size&&selectionRevision!==loadedVersion){
   setSelecting(false);
   if(!busy)toast('图库已更新，原有选择已清除，请重新核对。',true);
  }
  paintBatch();pageRoot.dataset.ready='true';
 }catch(e){
  if(key===loadKey){
   photos=[];setSelecting(false);$('gallery').replaceChildren();$('pager').hidden=true;$('viewCount').textContent='';
   empty('未能加载照片',e.message,'重试',()=>refresh(true));
  }
 }finally{if(key===loadKey){loading=false;$('gallery').inert=false;$('gallery').setAttribute('aria-busy','false')}}
}
function paintBatch(){
 $('batch').hidden=!selecting;$('gallery').classList.toggle('selecting',selecting);
 $('selectMode').setAttribute('aria-pressed',String(selecting));
 const here=photos.filter(p=>selected.has(p.id)).length;
 const tooMany=!!quickLabels[$('batchAction').value]&&selected.size>maxQuick;
 $('batchCount').textContent='已选 '+selected.size+' 张'+(selected.size>here?' · 本页 '+here+' 张':'')+
  (tooMany?' · 每次最多分类 '+maxQuick+' 张':'');
 $('batchApply').disabled=!selected.size||!$('batchAction').value||savingPhotoState||tooMany;
 $('batchApply').hidden=$('batchAction').hidden=restoreOnly();
 $('batchRecent').hidden=!inRecent();
 $('batchRecent').disabled=!selected.size||savingPhotoState;
 $('batchPurge').hidden=!inTrash();
 $('batchPurge').disabled=!inTrash()||!selected.size||savingPhotoState;
 const action=$('batchTrash');
 action.hidden=!canRemove()&&!inTrash();
 action.disabled=!selected.size||savingPhotoState;
 if(!action.hidden){
  action.className=inTrash()?'restoreTrash':'moveTrash';
  action.innerHTML=inTrash()?icon('restore')+'恢复所选':icon('trash')+'从照片库移除';
 }
 $('selectPage').checked=!!photos.length&&here===photos.length;
 $('selectPage').indeterminate=here>0&&here<photos.length;
 scope.querySelectorAll('[data-select]').forEach(b=>{
  const on=selected.has(Number(b.dataset.select));b.setAttribute('aria-pressed',String(on));
  b.closest('article').classList.toggle('selected',on);b.innerHTML=icon(on?'check':'circle');
 });
}
function setSelecting(yes){
 selecting=yes;
 if(!yes){selected.clear();selectedRecent.clear();selectionRevision=null;$('batchAction').value=''}
 paintBatch();
}
function chooseItems(rows,yes){
 if(loading||busy||!rows.length)return paintBatch();
 if(yes&&selected.size+rows.filter(p=>!selected.has(p.id)).length>maxSelection){
  toast('每次最多选择 '+maxSelection+' 张，请分批处理。',true);paintBatch();return;
 }
 for(const p of rows){
  if(yes){
   selected.add(p.id);
   if(inRecent())selectedRecent.set(p.id,{id:p.id,recentAt:p.recentAt,recentKind:p.recentKind,pick:p.pick});
  }else{selected.delete(p.id);selectedRecent.delete(p.id)}
 }
 selectionRevision=selected.size?loadedVersion:null;
 setSelecting(true);
}
async function applyBatch(){
 const opt=$('batchAction').value;
 if(restoreOnly()||!selected.size||!opt||loading||savingPhotoState)return;
 if(quickLabels[opt]){
  if(selected.size>maxQuick)return;
  if(selected.size>1&&!await confirmAction('批量修改 '+selected.size+' 张照片','全部改为「'+quickLabels[opt]+'」。'+(opt==='exclude'?'同时取消这些照片的收藏。':'')+'原图不变。','应用'))return;
  if(await saveClassification(opt,[...selected]))setSelecting(false);
  return;
 }
 if(selected.size>1&&!await confirmAction('批量'+(opt==='like'?'收藏':'取消收藏')+'？',
   '将应用到所有页面已选的 '+selected.size+' 张照片。','应用'))return;
 const ok=await execute('edit',{ids:[...selected],favorite:opt==='like'});
 if(ok){setSelecting(false);toast('已更新所选照片')}
}

// Submit only the displayed photo IDs and versions. Permanent removal requires separate confirmation in the trash.
async function changePhotoState(single,purge=false){
 if(busy||loading||(!restoreOnly()&&!canRemove())||single&&(!detail||!$('viewer').open))return;
 if(purge&&!inTrash())return;
 const restore=inTrash()&&!purge,recent=inRecent(),ids=single?[activePhoto.id]:[...selected];
 if(!ids.length)return;
 const revision=single?detail.revision??loadedVersion:loadedVersion;
 const index=single?viewerIds.indexOf(ids[0]):-1;
 const position=index>=0?index%pageSize:Math.max(0,photos.findIndex(p=>ids.includes(p.id)));
 const count=ids.length+' 张照片';
 if(purge){
  const title='从软件中彻底删除 '+count+'？';
  const message='彻底删除后无法直接撤销。要重新加入照片库，需手动重新导入相同原片并确认。电脑里的源文件和独立照片库中已保存的原片都会保留，不会释放磁盘空间。';
  if(!await confirmAction(title,message,'彻底删除',true))return;
  if(!inTrash()||busy||loading||(single?
   !$('viewer').open||activePhoto?.id!==ids[0]||!detail?.photo.trashed:
   !selecting||selected.size!==ids.length||ids.some(id=>!selected.has(id))))return;
 }else if(recent){
  const rows=single?[activePhoto]:[...selectedRecent.values()];
  if(rows.length!==ids.length||!rows.every(canRestoreRecent))return toast('收录记录已变化，请刷新后再试。',true);
  const summary=(status?.friend?['单人照','合照','风景照']:['单人照','风景照']).map(kind=>{
   const n=rows.filter(p=>p.recentKind===kind).length;
   return n?n+' 张'+kind:'';
  }).filter(Boolean).join('、');
  if(!await confirmAction('恢复收录 '+count+'？',summary+'将按原分类回到旅行精选，并从「最近取消收录」中移出。','恢复收录'))return;
 }else if(!restore){
  const title=single?'从照片库移除这张照片？':'从照片库移除 '+count+'？';
  const message='照片将从照片库、足迹地图和旅行相册中隐藏。电脑里的原片不会删除。你可以随时从回收站恢复，保留原有收录和分类。';
  if(!await confirmAction(title,message+(single&&editedNote?' 本次未保存的备注会丢失。':''),'移入回收站'))return;
 }else if(ids.length>1&&!await confirmAction('恢复 '+count+'？','所选照片将按原有收录和分类恢复显示。','恢复照片'))return;

 busy=savingPhotoState=true;
 $('libraryMain').inert=true;syncQuick();paintBatch();
 let success=false;
 try{
  const result=purge?await api('trashPurge',{ids,revision,confirm:true}):
   await api(recent?'recentRestore':restore?'trashRestore':'trashMove',{ids,revision});
  success=true;clearQuickUndo();
  if(single){
   if(index>=0&&viewerIds.length===total)page=Math.floor(index/pageSize)+1;
   dismissViewer();
  }
  setSelecting(false);
  photos=[];$('gallery').replaceChildren();$('pager').hidden=true;
  loadedVersion=-1;
  await refresh(true);
  if(result.notice)toast(result.notice,true);
  else if(loadedVersion!==-1)toast(purge?'已从软件中彻底删除 '+count+'，原片保留':
   recent?'已恢复收录 '+count:restore?'已恢复 '+count:'已移入回收站 · '+count+'，原片保留');
  else if($('empty').hidden)empty('操作已保存','照片列表暂时无法刷新，请重试。','重试',()=>refresh(true));
 }catch(err){
  toast(err.message,true);
  $('update').hidden=false;
 }finally{
  busy=savingPhotoState=false;
  $('libraryMain').inert=false;syncQuick();paintBatch();
  if(success){
   const next=$('gallery').children[Math.min(position,photos.length-1)]?.querySelector('.shot');
   (next||$('emptyAction')).focus();
  }else if(purge)$(single?'purgePhoto':'batchPurge').focus();
  else if(!single)$(recent?'batchRecent':'batchTrash').focus();
  else $(recent?'restoreRecent':restore?'restorePhoto':'movePhoto').focus();
 }
}

function pointUndo(){
 const host=$('viewer').open?$('viewer'):pageRoot;
 if($('quickResult').parentNode!==host)host.append($('quickResult'));
}
function clearQuickUndo(){
 clearTimeout(undoTimer);undoState=null;$('quickResult').hidden=true;
}
function offerUndo(token,message,id){
 clearQuickUndo();
 if(!token){toast(message);return}
 undoState={token,id};
 pointUndo();$('quickMessage').textContent=message;$('quickResult').hidden=false;
 undoTimer=setTimeout(clearQuickUndo,5000);
}
function syncQuick(){
 const p=activePhoto;
 const choice=!p?'':p.excluded?'exclude':!p.pick?'':p.label==='风景照'?'nature':p.label==='单人照'?'me':p.label==='合照'?'group':'';
 for(const b of quickButtons){
  b.disabled=restoreOnly()||!detail||quickSaving||savingPhotoState;
  b.setAttribute('aria-pressed',String(b.dataset.quick===choice));
 }
 $('quickBar').setAttribute('aria-busy',String(quickSaving));
 $('quickUndo').disabled=quickSaving;
 $('movePhoto').hidden=!canRemove();
 $('restorePhoto').hidden=!inTrash();
 $('purgePhoto').hidden=!inTrash();
 $('purgePhoto').disabled=!inTrash()||!detail?.photo.trashed||quickSaving||savingPhotoState;
 $('movePhoto').disabled=$('restorePhoto').disabled=!detail||quickSaving||savingPhotoState;
 $('restoreRecent').hidden=!inRecent();
 $('restoreRecent').disabled=!detail||!canRestoreRecent(p)||quickSaving||savingPhotoState;
 $('quickBar').hidden=$('viewFav').hidden=$('rotateRight').hidden=restoreOnly();
 $('viewFav').disabled=$('rotateRight').disabled=restoreOnly()||!detail||quickSaving||savingPhotoState;
}
async function saveClassification(choice,ids=null){
 if(restoreOnly()||busy||quickSaving||(!ids&&!detail&&choice!==null))return false;
 const undo=choice===null?undoState:null;
 if(choice===null&&!undo)return false;
 const inViewer=$('viewer').open,id=activePhoto?.id;
 const idx=viewerIds.indexOf(id),next=inViewer&&idx>=0?viewerIds[idx+1]:null;
 const auto=inViewer&&!undo&&!ids&&$('autoNext').checked&&!editedNote;
 const payload=undo?{token:undo.token}:ids?{ids,choice}:{id,choice};
 busy=quickSaving=true;syncQuick();
 try{
  const r=await api(undo?'quickUndo':'quickClassify',payload);
  loadedVersion=-1;
  clearQuickUndo();
  if(inViewer){
   const back=undo?.id&&undo.follow===id&&!editedNote&&viewerIds.includes(undo.id);
   const target=back?undo.id:auto&&next?next:id;
   await openPhoto(target,target===id);
   refresh();
  }else await refresh(true);
  if(undo)toast('已撤销，恢复原来的收录状态');
  else{
   let message=(ids?ids.length+' 张照片':'')+(choice==='exclude'?'已设为不收录，源文件不变':'已收录为'+quickLabels[choice]);
   if(auto&&!next)message+=' · 已到最后一张';
   offerUndo(r.token,message,ids?null:id);
   if(undoState&&auto&&next)undoState.follow=next;
  }
  if(r.notice)toast(r.notice,true);
  return true;
 }catch(err){
  if(undo)clearQuickUndo();
  toast(err.message,true);return false;
 }finally{busy=quickSaving=false;syncQuick()}
}
async function pendingNote(){
 if(!editedNote)return true;
 return confirmAction('备注还没有保存','离开后将放弃本次填写的备注。','放弃修改');
}
function viewerPosition(){
 return {id:activePhoto?.id,index:viewerIds.indexOf(activePhoto?.id),zoom,dx,dy,hideInfo:$('info').hidden};
}
// Review, time edits and reclassification can reorder photos. Reopen by stable ID so the old index cannot select another image.  复核、改时间或重新分类后排序可能已变化。按照片编号找回原图，绝不按旧序号打开另一张。
async function locatePhoto(origin,reopen=false){
 if(!origin?.id||locating)return;
 locating=true;$('libraryMain').inert=true;
 try{
  let index=origin.index,order;
  const changed=reopen||loadedVersion===-1||status?.revision!==loadedVersion;
  if(changed){
   const result=await api('list',{...listingQuery(),orderOnly:true});
   order=result.ids;
   index=order.indexOf(origin.id);
  }
  const target=Math.floor(Math.max(0,index<0?origin.index:index)/pageSize)+1;
  if(changed||page!==target){
   page=target;
   if(reopen)await refresh(true);else await load();
  }
  const item=photos.find(p=>p.id===origin.id);
  if(item&&reopen){
   await openPhoto(item.id,false,order);
   if(activePhoto?.id===item.id){
    $('info').hidden=origin.hideInfo;
    zoom=origin.zoom;dx=origin.dx;dy=origin.dy;renderZoom();
   }
  }else if(reopen&&!item)toast('这张照片已不在当前筛选结果中，已返回列表。');
 }catch(e){
  toast(e.message,true);await refresh(true);
 }finally{
  locating=false;$('libraryMain').inert=false;
  if(!$('viewer').open){
   const here=photos.findIndex(p=>p.id===origin.id);
   const i=here<0?Math.min(photos.length-1,Math.max(0,origin.index)%pageSize):here;
   const shot=$('gallery').children[i]?.querySelector('.shot');
   if(shot){shot.focus({preventScroll:true});shot.scrollIntoView({block:'nearest'})}
  }
 }
}
function dismissViewer(){
 detailKey++;editedNote=false;$('viewer').close();detail=null;activePhoto=null;viewerIds=[];pointUndo();
 $('images').replaceChildren();$('info').replaceChildren();
}
async function closeViewer(toReview=false){
 if(busy||locating||!$('viewer').open)return;
 if(!await pendingNote())return;
 const origin=viewerPosition();
 dismissViewer();
 if(toReview===true)reviewOrigin=origin;
 else await locatePhoto(origin);
}
function displayImage(url,target){
 const stage=document.createElement('div');stage.className='stage';
 if(imageURL(url)){
  const im=new Image();im.onload=()=>{if(im.isConnected)renderZoom()};
  im.src=url;im.alt='照片预览';im.draggable=false;stage.append(im);
 }else stage.innerHTML='<span class="blankThumb">'+icon('photo')+'暂无预览</span>';
 target.append(stage);
}
function renderZoom(){
 const first=$('images').firstElementChild;
 if(!first)return;
 const im=first.querySelector('img'),w=first.clientWidth,h=first.clientHeight;
 const ratio=im?.naturalWidth?Math.min(w/im.naturalWidth,h/im.naturalHeight):0;
 const maxX=ratio?Math.max(0,(im.naturalWidth*ratio*zoom-w)/2):Infinity;
 const maxY=ratio?Math.max(0,(im.naturalHeight*ratio*zoom-h)/2):Infinity;
 dx=Math.min(maxX,Math.max(-maxX,dx));dy=Math.min(maxY,Math.max(-maxY,dy));
 $('images').querySelectorAll('img').forEach(im=>im.style.transform='translate('+dx+'px,'+dy+'px) scale('+zoom+')');
 $('images').classList.toggle('zoomed',zoom>1);
 $('fit').textContent=zoom===1?'适应':Math.round(zoom*100)+'%';
 $('zoomOut').disabled=zoom<=1;$('zoomIn').disabled=zoom>=6;
}
function scale(change,at){
 const stage=$('images').firstElementChild;
 if(!stage?.querySelector('img'))return;
 const rect=stage.getBoundingClientRect();
 const x=at?at.clientX-rect.left-rect.width/2:0,y=at?at.clientY-rect.top-rect.height/2:0;
 const next=Math.max(1,Math.min(6,zoom*change));
 if(next===1)return fit();
 dx=x+(dx-x)*next/zoom;dy=y+(dy-y)*next/zoom;zoom=next;renderZoom();
}
function fit(){pan=null;dx=dy=0;zoom=1;renderZoom()}
function paintImages(reset=true){
 const stage=$('images');stage.replaceChildren();
 displayImage(detail?.preview||activePhoto.thumb,stage);
 if(reset)fit();else renderZoom();
}
function paintGroup(){
 const current=activePhoto.id;
 const index=viewerIds.indexOf(current);
 $('viewerCount').textContent=index<0?'':(index+1)+' / '+viewerIds.length;
 $('viewPrev').disabled=index<=0;$('viewNext').disabled=index<0||index>=viewerIds.length-1;
}
function headerPhoto(p){
 $('viewFile').textContent=p.name;
 $('viewFav').setAttribute('aria-pressed',String(!!p.favorite));$('viewFav').title=p.favorite?'取消收藏':'收藏';
 syncQuick();
}
function paintInfo(draft){
 const p=activePhoto,m=detail.meta||{},files=detail.files||[];
 const fields=[['拍摄时间',photoTime(p.date)],['拍摄设备',m.model||'未知'],['原图尺寸',m.width&&m.height?m.width+' × '+m.height:'未知'],
  ['原图格式',[m.format,m.bytes?bytes(m.bytes):''].filter(Boolean).join(' · ')||'未知'],['拍摄定位',p.gps?'含 GPS 信息':'未知'],['拍摄海拔',m.alt!=null?Math.round(m.alt)+' 米':'未知']];
 if(p.confirmedTime){
  fields.splice(1,0,['时间来源','人工确认'],['原记录时间',photoTime(p.originalDate)]);
  if(m.linkedTime)fields.splice(3,0,['原时间来源','网盘同图原片']);
 }else if(m.linkedTime)fields.splice(1,0,['时间来源','网盘同图原片']);
 if(p.timeWarning)fields.splice(1,0,['时间核对',p.timeWarning]);
 if(m.linkedGPS)fields.push(['定位来源','网盘同图原片']);
 let html='<section><div class="row"><h3>'+clean(p.excluded?'不收录':p.label)+'</h3><span class="badge '+(p.manual?'gold':'')+'">'+(p.marked?'已标记未收录':p.scopeReason?'网盘年份限制':p.manual?'已手动分类':'智能建议')+'</span><div class="spacer"></div><small>画质 '+Number(p.score)+' 分</small></div>'+
  '<p class="reason">'+clean(p.marked?'上次分类后被'+(p.scopeReason?'网盘年份规则':'同组规则')+(status?.friend?'隐藏。请在下方选择分类重新收录。':'隐藏。再次选择单人照或风景照即可收录。'):p.reason)+'</p></section>';
 if(inRecent()){
  fields.unshift(['原分类',p.recentKind],['取消时间',date(p.recentAt)]);
  html='<section class="recentInfo"><h3>'+icon('restore')+'最近取消收录</h3><p>恢复后会回到旅行精选中的「'+clean(p.recentKind)+'」。</p><div id="cleanupDetail" role="status"></div></section>';
  if(p.note)fields.push(['备注',p.note]);
 }else if(inTrash()){
  fields.unshift(['移除时间',date(p.trashedAt)]);
  html='<section class="trashInfo"><h3>'+icon('trash')+'回收站</h3><p>恢复后沿用原有收录和分类。彻底删除后只能手动重新导入相同原片并确认。原片仍会保留。</p></section>';
  if(p.note)fields.push(['备注',p.note]);
 }else{
  html+='<button class="sectionButton" id="reviewPhoto">'+icon('verify')+'核对地点和时间'+icon('right')+'</button>';
  html+='<section><h3>评分与备注</h3><div id="stars">'+Array.from({length:5},(_,i)=>'<button data-stars="'+(i+1)+'" class="'+(p.stars>i?'rated':'')+'" aria-label="'+(i+1)+' 星">'+icon('star')+'</button>').join('')+
  '<button data-stars="0" class="link">清除</button></div><textarea id="note" aria-label="照片备注" rows="2" maxlength="1000" placeholder="记下这张照片的故事"></textarea><button id="saveNote">保存备注</button></section>';
 }
 html+='<section><dl>'+fields.map(([k,v])=>'<dt>'+k+'</dt><dd>'+clean(v)+'</dd>').join('')+'</dl>'+
   (m.cachedOnly?'<p>目前仅有验证阶段的小图。重新连接原来源并扫描，可补齐原图信息。</p>':'')+
   '<p>原图按长边最多 5000 像素预览。</p></section>';
 const locations='<section><div class="row"><h3>文件位置 · '+files.length+' 份</h3><div class="spacer"></div><button class="link" id="reveal">打开目录</button></div>'+
   files.map(f=>'<div class="path"><b>'+clean(f.source)+'　'+clean(f.state)+'</b>'+clean(f.path)+'</div>').join('')+'</section>';
 $('info').innerHTML=html+locations;
 if(inRecent())showCleanup($('cleanupDetail'),p.cleanup);
 if(restoreOnly())return;
 $('note').value=draft??p.note??'';editedNote=draft!=null&&draft!==(p.note||'');
 $('saveNote').disabled=!editedNote;
 $('note').oninput=()=>{editedNote=$('note').value!==(activePhoto.note||'');$('saveNote').disabled=!editedNote};
}
async function openPhoto(id,same=false,knownOrder){
 if(savingPhotoState||!same&&!await pendingNote())return;
 const opening=!$('viewer').open;
 const key=++detailKey;
 const from=photos.find(p=>p.id===id);
 if(!same){
  activePhoto=from||{id};detail=null;editedNote=false;
  if(opening){
   viewerIds=photos.map(p=>p.id);
   $('info').hidden=false;$('viewer').showModal();pointUndo();
  }
  $('info').textContent='正在读取照片信息…';$('info').scrollTop=0;
  $('original').textContent='读取原图';$('original').disabled=true;
  headerPhoto(activePhoto);paintImages();paintGroup();
 }
 try{
  const [result,order]=await Promise.all([
    api('detail',{id}),
    opening&&total>photos.length?knownOrder?{ids:knownOrder}:api('list',{...listingQuery(),orderOnly:true}):null
  ]);
  if(detailKey!==key||!$('viewer').open)return;
  const draft=same&&editedNote?$('note')?.value:null;
  const scroll=same?$('info').scrollTop:0;
  if(!!result.photo.trashed!==inTrash()||inRecent()&&!canRestoreRecent(result.photo)){
   loadedVersion=-1;
   throw Error('照片状态已变化，请返回列表刷新后再查看。');
  }
  detail=result;activePhoto=result.photo;
  if(opening){
   if(order?.ids?.includes(id))viewerIds=order.ids;
  }
  headerPhoto(activePhoto);paintInfo(draft);$('info').scrollTop=scroll;paintGroup();paintImages(false);
  $('original').textContent='读取原图';$('original').disabled=false;
 }catch(e){if(detailKey===key){$('info').textContent=e.message;toast(e.message,true)}}
}
async function movePhoto(direction){
 if(busy)return;
 const index=viewerIds.indexOf(activePhoto?.id);
 if(index>=0&&viewerIds[index+direction])await openPhoto(viewerIds[index+direction]);
}
async function editCurrent(data){
 if(restoreOnly()||!detail)return;
 return execute('edit',{ids:[activePhoto.id],...data});
}
async function rotateRight(){
 if(restoreOnly()||!detail||busy)return;
 const id=activePhoto.id,hd=$('original').textContent==='已加载原图';
 busy=quickSaving=true;syncQuick();
 try{
  await api('rotateRight',{id});
  loadedVersion=-1;
  await openPhoto(id,true);
  const cached=photos.find(p=>p.id===id);
  if(cached&&activePhoto?.id===id)cached.thumb=activePhoto.thumb;
  if(hd&&activePhoto?.id===id)await original();
  refresh();
 }catch(e){toast(e.message,true)}
 finally{busy=quickSaving=false;syncQuick()}
}
async function original(){
 const key=detailKey,id=activePhoto.id;
 $('original').disabled=true;$('original').textContent='正在读取…';
 try{
  const r=await api('original',{id});
  if(key!==detailKey||!detail)return;
  if(!imageURL(r.preview))throw Error('未能读取原图');
  detail.preview=r.preview;paintImages(false);$('original').textContent='已加载原图';
 }catch(e){
  if(key===detailKey){$('original').disabled=false;$('original').textContent='重试原图';toast(e.message,true)}
 }
}
async function saveNote(){
 if(!editedNote||!detail)return;
 const el=$('note'),value=el.value,key=detailKey;
 editedNote=false;el.readOnly=true;
 const result=await editCurrent({note:value});
 if(result)toast('备注已保存');
 else if(key===detailKey){el.readOnly=false;editedNote=true}
}
async function full(){
 try{if(document.fullscreenElement)await document.exitFullscreen();else await document.documentElement.requestFullscreen()}
 catch{toast('当前窗口无法进入全屏。',true)}
}
// General settings leave originals alone. Query storage only on entry and keep file arguments out of the UI.
function setupPreferences(){
 const dialog=$('preferences'),tabs=[...$('settingsTabs').querySelectorAll('button')];
 const labels={audit:'核对原片',sync:'保存原片',verify:'校验原片库',full:'全量备份',
  incremental:'增量备份',check:'校验备份',restore:'恢复副本',activate:'准备切换图库',migration:'创建迁移副本'};
 const count=v=>Number(v||0).toLocaleString('zh-CN');
 const size=v=>v==null?'—':v?bytes(v):'0 B';
 let current=null,pending=false,asking=false,timer;
 const working=()=>current?.job?.state==='working';
 const historyChoice=()=>current?.snapshots?.find(item=>item.id===$('backupHistory').value);
 const coverage=s=>Math.max(0,(s.selected??0)-(s.saved??0));
 const savedSummary=s=>'收录原片覆盖 '+count(s.saved)+' / '+count(s.selected)+' 张';
 const backupWarning=s=>s.damaged?'有副本校验异常，请先核对原片库。':
  coverage(s)?'有 '+count(coverage(s))+' 张已收录照片未保存到原片库，备份不含其原片。':'';
 const snapshotTime=item=>String(item.at).replace('T',' ').slice(0,19);
 const snapshotWarning=s=>{
  const missing=s.missing??coverage(s);
  return missing?'此备份缺少 '+count(missing)+' 张已收录照片的原片。':'';
 };
 function referenceNotice(item){
  if(!status?.friend)return '';
  return item.references?'含 '+count(item.references)+' 张私人参考照。':'不含本人参考照。恢复后如需人物精选，请重新设置本人识别。';
 }
 function historyInfo(){
  const item=historyChoice();
  const details=item?[savedSummary(item),count(item.count)+' 个文件',size(item.bytes),'共 '+count(item.stored)+' 张原片',
   referenceNotice(item),snapshotWarning(item)].filter(Boolean):[current?.repo?'此目录中暂无可用的历史备份。':'选择备份目录后可查看历史版本。'];
  $('backupInfo').textContent=details.join(' · ');
  $('backupInfo').classList.toggle('warn',!!item&&!!snapshotWarning(item));
 }
 function drawBackups(data){
  const history=$('backupHistory'),s=data.stats,rows=data.snapshots||[];
  const selected=historyChoice();
  $('repoLocation').textContent=data.repo||'选择空文件夹或已有的备份目录，建议使用独立硬盘。';
  $('chooseRepo').textContent=data.repo?'更换目录':'选择目录';
  $('backupSwitch').setAttribute('aria-checked',String(!!data.auto));
  $('backupSwitch').title=!data.repo?'请先选择备份目录':data.auto?'关闭每日自动备份':'开启每日自动备份';
  $('newFull').hidden=!status?.friend&&!rows.length;
  $('newIncremental').textContent=status?.friend?'普通备份':rows.length?'增量备份':'立即备份';
  $('backupCoverage').textContent=savedSummary(s)+'。'+(backupWarning(s)||
   '预计备份原片库中共 '+count(s.stored)+' 张原片、预览及个人记录。');
  $('backupCoverage').classList.toggle('warn',!!backupWarning(s));
  const options=rows.map(item=>new Option(snapshotTime(item)+' · '+(item.full?'全量':status?.friend?'普通':'增量')+
    (snapshotWarning(item)?' · 缺 '+count(item.missing??coverage(item))+' 张原片':''),item.id));
  history.replaceChildren(...(options.length?options:[new Option('暂无备份','')]));
  if(selected)history.value=selected.id;
  historyInfo();
 }
 function message(text,kind=''){
  $('storageMessage').textContent=text;
  $('storageMessage').className=kind;
 }
 function controls(){
  const locked=pending||!current||working(),s=current?.stats||{};
  $('storageReload').disabled=pending;
  $('storageStop').hidden=!working();
  $('storageStop').disabled=pending;
  $('vaultAudit').disabled=locked||!s.selected;
  $('vaultVerify').disabled=locked||!s.stored;
  $('vaultSync').disabled=$('vaultSaveOnce').disabled=locked||!s.selected;
  $('vaultGaps').disabled=$('backupGaps').disabled=locked;
  $('vaultSwitch').disabled=locked||!current?.authorized;
  const noRepo=locked||!current.repo;
  $('chooseRepo').disabled=$('makeMigration').disabled=locked;
  $('backup').disabled=pending||working();
  $('newIncremental').disabled=$('newFull').disabled=noRepo;
  $('backupSwitch').disabled=locked||(!current.repo&&!current.auto);
  $('backupHistory').disabled=$('checkBackup').disabled=$('restoreBackup').disabled=$('switchBackup').disabled=noRepo||!historyChoice();
 }
 function draw(data){
  const s=data.stats,j=data.job||{},progress=$('storageProgress');
  $('vaultSaved').textContent=count(s.saved);
  $('vaultSelected').textContent=count(s.selected);
  $('vaultMeter').max=s.selected||1;
  $('vaultMeter').value=s.saved||0;
  $('vaultUsed').textContent=size(s.bytes);
  $('vaultRequired').textContent=size(s.required);
  $('vaultFree').textContent=size(s.free);
  $('vaultLocation').textContent=data.location;
  $('vaultSwitch').setAttribute('aria-checked',String(!!data.enabled));
  $('vaultSwitch').title=data.authorized?(data.enabled?'关闭自动保存':'开启自动保存'):'请先保存一次原片';
  $('vaultSync').textContent=data.authorized?'补存原片':'保存并开启自动保存';
  $('vaultSaveOnce').hidden=!!data.authorized;
  $('vaultGaps').hidden=$('backupGaps').hidden=!coverage(s);
  const issues=[];
  if(s.missing)issues.push(count(s.missing)+(j.mode==='verify'?' 张未存入原片库':' 张原片不可用'));
  if(s.damaged)issues.push(count(s.damaged)+' 张原片校验异常');
  if(coverage(s)&&!s.missing&&!s.damaged)issues.push(count(coverage(s))+' 张尚未保存');
  if(s.required>s.free)issues.push('磁盘空间可能不足');
  const summary=['库中共 '+count(s.stored)+' 张',...issues];
  if(!issues.length&&j.state==='done'&&j.mode==='audit')summary.push('已核实 '+count(s.available)+' 张可用原片');
  else if(!issues.length&&j.state==='done'&&j.mode==='verify')summary.push('已校验 '+count(s.verified)+' 张');
  else if(!issues.length&&!data.authorized)summary.push('可先核对原片，确认保存后才会复制');
  $('vaultSummary').textContent=summary.join(' · ');
  $('vaultSummary').classList.toggle('warn',!!issues.length);
  drawBackups(data);
  progress.hidden=!working();
  if(working()&&j.total){progress.max=j.total;progress.value=j.done||0}
  else progress.removeAttribute('value');
  const label=status?.friend&&j.mode==='incremental'?'普通备份':labels[j.mode];
  const hint=working()?('正在'+label+(j.total?' · '+count(j.done)+' / '+count(j.total):'…')):
   j.state==='done'?(label+'完成'):j.state==='cancelled'?'任务已停止':'';
  const details=[working()?hint:j.message||hint,data.notice].filter(Boolean);
  const hintIdle=$('backupsPanel').hidden?'核对原片会读取已收录照片。校验原片库仅检查已保存的副本。':
   '备份包含个人照片和位置等隐私，请妥善保管整个备份目录。';
  const otherPage=!!j.mode&&(['audit','sync','verify'].includes(j.mode)!==$('backupsPanel').hidden);
  if(otherPage&&!working()&&!data.notice&&j.state!=='error')return message(hintIdle);
  message(details.join(' · ')||hintIdle,
   data.notice||j.state==='error'?'warn':j.state==='done'?'good':'');
 }
 function schedule(){
  clearTimeout(timer);
  if(dialog.open&&!$('storageFooter').hidden&&working()&&!asking&&!pending){
   timer=setTimeout(()=>request(),900);
  }
 }
 async function request(payload={op:'status'}){
  if(pending||asking)return;
  clearTimeout(timer);pending=true;controls();
  if(!current)message('正在读取存储状态…');
  try{
   const r=await api('storage',payload);
   if(r.cancelled&&!r.stats&&current){draw(current);return}
   if(!r.stats)throw Error('存储状态暂时不可用，请刷新后重试。');
   if(r.repo!==current?.repo||r.snapshots?.[0]?.id!==current?.snapshots?.[0]?.id)$('backupHistory').value='';
   current=r;draw(r);
  }catch(err){
   current=null;$('storageProgress').hidden=true;
   for(const id of ['vaultSaved','vaultSelected','vaultUsed','vaultRequired','vaultFree','vaultLocation','repoLocation'])$(id).textContent='—';
   $('vaultMeter').removeAttribute('value');
   $('vaultSummary').textContent=$('backupCoverage').textContent='状态不可用，请刷新后查看。';
   $('backupInfo').textContent='';$('backupHistory').replaceChildren();
   $('vaultGaps').hidden=$('backupGaps').hidden=true;
   message(err.message,'warn');
  }finally{pending=false;controls();schedule()}
 }
 async function approve(payload,title,desc,yes){
  if(asking||pending||!current||working())return;
  asking=true;clearTimeout(timer);
  let accepted;
  try{accepted=await confirmAction(title,desc,yes)}
  finally{asking=false;schedule()}
  if(accepted&&dialog.open)await request({...payload,confirm:true});
 }
 function choose(tab){
  for(const t of tabs){
   const selected=t===tab;
   t.tabIndex=selected?0:-1;t.setAttribute('aria-selected',String(selected));
   $(t.getAttribute('aria-controls')).hidden=!selected;
  }
  $('settingsScroll').scrollTop=0;
  $('storageFooter').hidden=tab===$('generalTab');
  clearTimeout(timer);
  if(!$('storageFooter').hidden)request();
 }
 for(const t of tabs)t.onclick=()=>choose(t);
 $('settingsTabs').onkeydown=e=>{
  const n=tabs.length,i=tabs.indexOf(e.target);
  const k={ArrowLeft:(i+n-1)%n,ArrowRight:(i+1)%n,Home:0,End:n-1}[e.key];
  if(typeof k==='number'){e.preventDefault();tabs[k].focus();choose(tabs[k])}
 };
 $('storageReload').onclick=()=>request();
 $('storageStop').onclick=()=>request({op:'cancel'});
 $('vaultAudit').onclick=()=>request({op:'start',mode:'audit',confirm:true});
 $('vaultVerify').onclick=()=>request({op:'start',mode:'verify',confirm:true});
 let gapsPage=1,gapsKey=0;
 async function showGaps(page=1){
  const modal=$('gapDialog'),seq=++gapsKey;
  if(!modal.open)modal.showModal();
  $('gapList').replaceChildren();$('gapPage').textContent='';
  $('gapPrev').disabled=$('gapNext').disabled=true;
  $('gapSummary').textContent='正在核对当前收录照片…';
  try{
   const r=await api('storage',{op:'gaps',page});
   if(seq!==gapsKey||!modal.open)return;
   gapsPage=r.page;
   const pages=Math.max(1,Math.ceil(r.total/r.size));
   $('gapSummary').textContent=r.total?'当前有 '+count(r.total)+' 张收录原片未保存或校验异常。请先连接来源，再到「照片存储」补存。已损坏的副本不会被覆盖。':
    '没有发现缺片。如需检查副本内容，请校验原片库。';
   $('gapList').start=(r.page-1)*r.size+1;
   for(const item of r.items){
    const row=document.createElement('li'),name=document.createElement('span'),issue=document.createElement('small');
    name.textContent=item.name||'未命名照片';issue.textContent=' #'+item.id+' · '+item.issue;
    row.append(name,issue);$('gapList').append(row);
   }
   $('gapList').scrollTop=0;
   $('gapPage').textContent=r.page+' / '+pages;
   $('gapPrev').disabled=r.page<=1;$('gapNext').disabled=r.page>=pages;
  }catch(e){if(seq===gapsKey)$('gapSummary').textContent=e.message}
 }
 $('closeGaps').onclick=()=>$('gapDialog').close();
 $('gapPrev').onclick=()=>showGaps(gapsPage-1);$('gapNext').onclick=()=>showGaps(gapsPage+1);
 $('vaultGaps').onclick=$('backupGaps').onclick=()=>showGaps();
 function saveOriginals(keepAuto){
  const s=current.stats;
  const payload={op:'start',mode:'sync'};
  if(keepAuto)payload.keepAuto=true;
  const state=keepAuto?'自动保存保持'+(current.enabled?'开启':'关闭')+'。':'以后新收录的照片也会自动保存。';
  approve(payload,keepAuto?'仅保存本次原片？':'保存原片并开启自动保存？',
   '当前收录 '+count(s.selected)+' 张，预计还需 '+size(s.required)+'。将可用原片复制到 '+current.location+
   '。'+state+'来源文件不变。',keepAuto?'仅保存本次':'保存并开启');
 }
 $('vaultSaveOnce').onclick=()=>saveOriginals(true);
 $('vaultSync').onclick=()=>saveOriginals(current.authorized);
 $('vaultSwitch').onclick=()=>{
  const value=!current.enabled;
  approve({op:'configure',key:'enabled',value},value?'开启自动保存？':'关闭自动保存？',
   value?'已收录照片的可用原片将自动复制到 '+current.location+'。来源文件不变。':
   '关闭后不再自动复制原片。取消收录后的副本清理规则不变。',value?'开启':'关闭');
 };
 $('chooseRepo').onclick=()=>request({op:'choose'});
 $('backupHistory').onchange=()=>{historyInfo();controls()};
 function backupNotice(target,full=false){
  const privacy=!status?.friend?'':full?'包含已保存的私人参考照。':'本次不含本人参考照，先前全量备份中的参考照会保留。';
  return savedSummary(current.stats)+'。'+backupWarning(current.stats)+'将原片库、预览和个人记录保存到'+target+'。'+
   privacy+'备份可能含有照片、拍摄位置等隐私，请仅使用可信的本地目录。';
 }
 function startBackup(mode){
  approve({op:'start',mode},mode==='full'?'创建全量备份？':status?.friend?'创建普通备份？':'创建增量备份？',
   backupNotice(current.repo,mode==='full')+(mode==='incremental'&&current.snapshots?.length?'本次复用未变更的内容。':''),'开始备份');
 }
 $('newIncremental').onclick=()=>startBackup(status?.friend||current.snapshots?.length?'incremental':'full');
 $('newFull').onclick=()=>startBackup('full');
 $('backupSwitch').onclick=()=>{
  const value=!current.auto;
  approve({op:'configure',key:'auto',value},value?'开启每日自动备份？':'关闭每日自动备份？',
   value?'程序运行时每天自动备份一次。'+backupNotice(current.repo):'关闭后仍可手动备份。此前的备份都会保留。',value?'开启':'关闭');
 };
 $('checkBackup').onclick=()=>{
  const item=historyChoice();
  if(item)request({op:'start',mode:'check',id:item.id,confirm:true});
 };
 $('restoreBackup').onclick=()=>{
  const item=historyChoice();
  if(item)approve({op:'start',mode:'restore',id:item.id},'恢复这份备份？',
   '请只恢复本人信任的备份。将 '+snapshotTime(item)+' 的资料恢复到另选的空文件夹，在其中创建 .private 目录。当前图库保持不变。'+referenceNotice(item)+snapshotWarning(item),'选择空文件夹');
 };
 $('switchBackup').onclick=()=>{
  const item=historyChoice();
  if(item)approve({op:'start',mode:'activate',id:item.id},'准备恢复并切换图库？',
   '请确认 '+snapshotTime(item)+' 的备份来自你本人信任的来源。'+referenceNotice(item)+snapshotWarning(item)+
   '需要额外空间保存第二份图库。下次打开主程序再次确认后才会切换。当前图库会完整另存，备份后至切换前的改动只保留在旧库。','核验并准备切换');
 };
 $('makeMigration').onclick=()=>approve({op:'start',mode:'migration'},'创建完整迁移副本？',
  backupNotice('另选的空文件夹',true)+'请在新电脑上保留完整的迁移目录。','选择空文件夹');
 dialog.addEventListener('close',()=>clearTimeout(timer));
 $('settings').onclick=()=>{
  if(!status)return toast('正在连接本地照片库。');
  if(status.friend){syncFriendOptions(status.friend);paintFriend(status)}
  $('speed').value=status.speed;$('limitMB').value=status.limitMB;
  choose($('generalTab'));dialog.showModal();$('generalTab').focus();
 };
}
function bind(){
 $('reimportAll').onchange=()=>{
  for(const box of $('reimportList').querySelectorAll('input'))box.checked=$('reimportAll').checked;
  syncReimport();
 };
 $('reimportList').onchange=syncReimport;
 $('reimport').oncancel=e=>{e.preventDefault();finishReimport('cancel')};
 $('reimportCancel').onclick=()=>finishReimport('cancel');
 $('reimportSkip').onclick=()=>finishReimport('skip');
 $('reimportAccept').onclick=()=>finishReimport('accept');
 $('openReview').onclick=enterReview;
 $('allCategory').onchange=()=>navigate($('allCategory').value,batchId,true,category,batchScope);
 $('storageShortcut').onclick=()=>{$('settings').click();if($('preferences').open)$('storageTab').click()};
 $('preferences').addEventListener('close',()=>{if(view==='import'){resultKey='';refresh(true)}});
 scope.addEventListener('click',async event=>{
  const b=event.target.closest('button');if(!b||b.disabled)return;
  const d=b.dataset;
  if(d.category)return navigate(inPicks()?view:'picks',0,inPicks()&&!reviewOpen,d.category);
  if(d.view)return navigate(d.view,0,false);
  if(d.batch)return navigate('all',Number(d.batch),false,category,d.scope||'all');
  if(d.summary){selectedJob=Number(d.summary);resultKey='';paintBatchReport(status);$('intakeResults').scrollIntoView({block:'nearest'});return}
  if(d.reviewBatch)return enterReview(null,Number(d.reviewBatch));
  if(d.endWatch&&await confirmAction('停止自动接收？','停止后续自动检查，原有照片和记录都保留。正在运行的任务会继续，可另点「取消任务」。','停止接收'))
   return execute('watch',{source:Number(d.endWatch),enabled:false});
  if(d.choose)return execute('choose',{kind:d.choose});
  if(d.job){
    if((d.job==='retry'||(d.job==='resume'&&status?.job?.state==='等待重连'))&&
      !await confirmAction('重新扫描失败的范围？','将重新检查上次发生错误的文件或文件夹。文件夹内后来新增的照片也会进入本批。','重新扫描'))return;
    if(d.job==='cancel'&&!await confirmAction('取消导入任务','已处理的照片会保留，未处理的文件可在下次扫描时继续导入。','取消任务'))return;
    return execute(d.job);
  }
  if(d.close)return $(d.close).close();
  if(d.photo||d.select){
   const id=Number(d.photo||d.select);
   if(d.select||selecting){
    chooseItems(photos.filter(p=>p.id===id),!selected.has(id));
   }else await openPhoto(id);
   return;
  }
  if(d.fav&&!restoreOnly()){
   const p=photos.find(p=>p.id===Number(d.fav));
   if(p)return execute('edit',{ids:[p.id],favorite:!p.favorite});
  }
  if(d.quick)return saveClassification(d.quick);
  if(d.stars)return editCurrent({stars:Number(d.stars)});
  switch(b.id){
   case 'reviewPhoto':{
    const id=activePhoto?.id;
    if(!id||busy)return;
    await closeViewer(true);
    if(!$('viewer').open)return enterReview(id);
    return;
   }
   case 'saveNote':return saveNote();
   case 'reveal':return execute('reveal',{id:activePhoto.id});
  }
 });
 $('search').oninput=()=>{clearTimeout(searchTimer);searchTimer=setTimeout(()=>{searchTimer=null;resetResults()},300)};
 $('sort').onchange=resetResults;
 $('prevPage').onclick=()=>{if(!loading&&!busy&&page>1){page--;$('results').scrollTop=0;load()}};
 $('nextPage').onclick=()=>{if(!loading&&!busy&&page*pageSize<total){page++;$('results').scrollTop=0;load()}};
 $('density').onclick=()=>{
  dense=!dense;$('density').innerHTML=icon(dense?'compact':'grid');layout();
 };
 $('selectMode').onclick=()=>setSelecting(!selecting);
 $('batchAction').onchange=paintBatch;
 $('batchApply').onclick=applyBatch;
 $('batchTrash').onclick=$('batchRecent').onclick=()=>changePhotoState(false);
 $('movePhoto').onclick=$('restorePhoto').onclick=$('restoreRecent').onclick=()=>changePhotoState(true);
 $('batchPurge').onclick=()=>changePhotoState(false,true);
 $('purgePhoto').onclick=()=>changePhotoState(true,true);
 $('selectPage').onchange=()=>chooseItems(photos,$('selectPage').checked);
 $('batchCancel').onclick=()=>setSelecting(false);
 $('update').onclick=()=>refresh(true);
 $('viewFav').onclick=()=>editCurrent({favorite:!activePhoto.favorite});
 $('rotateRight').onclick=rotateRight;
 $('quickUndo').onclick=()=>saveClassification(null);
 $('closeViewer').onclick=closeViewer;
 $('viewer').oncancel=e=>{e.preventDefault();closeViewer()};
 $('viewPrev').onclick=()=>movePhoto(-1);$('viewNext').onclick=()=>movePhoto(1);
 $('toggleInfo').onclick=()=>{$('info').hidden=!$('info').hidden;renderZoom()};
 new ResizeObserver(renderZoom).observe($('images'));
 $('fit').onclick=fit;$('zoomIn').onclick=()=>scale(1.35);$('zoomOut').onclick=()=>scale(1/1.35);
 $('original').onclick=original;
 $('images').onwheel=e=>{e.preventDefault();scale(Math.exp(-Math.max(-120,Math.min(120,e.deltaY))*.002),e)};
 $('images').ondblclick=e=>zoom>1?fit():scale(2,e);
 $('images').onpointerdown=e=>{
  if(zoom<=1||e.button!==0)return;
  pan={x:e.clientX-dx,y:e.clientY-dy};$('images').setPointerCapture(e.pointerId);
 };
 $('images').onpointermove=e=>{if(pan){dx=e.clientX-pan.x;dy=e.clientY-pan.y;renderZoom()}};
 $('images').onpointercancel=$('images').onlostpointercapture=$('images').onpointerup=()=>pan=null;
 setupPreferences();
 $('curatePicks').onclick=$('curateSettings').onclick=()=>curate(false);
 $('undoCuration').onclick=()=>curate(true);
 $('settingsForm').onsubmit=async e=>{
  e.preventDefault();
  if(await execute('settings',{speed:$('speed').value,limitMB:Number($('limitMB').value)})){
   $('preferences').close();toast('设置已保存');
  }
 };
 $('backup').onclick=async()=>{
  const r=await execute('backup');if(r)$('backupResult').textContent='数据库已备份至 '+r.path;
 };
 $('trim').onclick=async()=>{
  const size=bytes(status.cacheClearableBytes??status.cacheBytes);
  if(!await confirmAction('整理普通预览','预计可整理 '+size+(status?.friend?'。缩略图和原片都会保留。未保存原片的照片在来源离线时可能只能看缩略图。':'。相机预览、缩略图和原片都会保留。其他照片若未存原片，来源离线时可能只能看缩略图。'),'整理普通预览'))return;
  const result=await execute('trim');
  if(result)toast('已整理 '+bytes(result.removedBytes)+(result.failed?'，另有 '+result.failed+' 张未能整理':''),!!result.failed);
 };
 $('fullscreen').onclick=$('viewerFull').onclick=full;
 document.addEventListener('fullscreenchange',()=>{
  for(const k of ['fullscreen','viewerFull']){
   $(k).innerHTML=icon(document.fullscreenElement?'exit':'full');
   $(k).title=document.fullscreenElement?'退出全屏':'全屏';
  }
 });
 scope.addEventListener('keydown',e=>{
  if(savingPhotoState||$('confirm').open||$('reimport').open||$('preferences').open)return;
  if(reviewOpen){
   if(e.ctrlKey&&e.key.toLowerCase()==='f'){
    e.preventDefault();$('reviewHub').shadowRoot?.getElementById('search')?.focus();
   }
   return;
  }
  if(e.ctrlKey&&e.key==='Enter'&&e.target.id==='note'){e.preventDefault();saveNote();return}
  if(e.ctrlKey&&e.key.toLowerCase()==='f'&&!$('viewer').open&&view!=='import'){
   e.preventDefault();$('search').focus();$('search').select();return;
  }
  if((['INPUT','TEXTAREA','SELECT'].includes(e.target.tagName)&&e.target.id!=='autoNext')||e.target.isContentEditable||e.isComposing)return;
  if($('viewer').open){
   if(e.altKey||e.ctrlKey||e.metaKey||e.shiftKey)return;
   const shortcut=quickButtons.find(b=>b.getAttribute('aria-keyshortcuts')===e.key)?.dataset.quick;
   if(shortcut){
    e.preventDefault();
    if(!e.repeat)saveClassification(shortcut);
    return;
   }
   if(e.key==='ArrowLeft'||e.key==='ArrowRight'){e.preventDefault();movePhoto(e.key==='ArrowLeft'?-1:1)}
   if(e.key==='+'||e.key==='=')scale(1.25);if(e.key==='-')scale(.8);
  }else if(selecting&&e.key==='Escape')setSelecting(false);
  else if(view!=='import'&&e.ctrlKey&&e.key.toLowerCase()==='a'){
   e.preventDefault();chooseItems(photos,true);
  }
 });
 let dragTimer;
 const endDrag=()=>{$('dragHint').hidden=true;clearTimeout(dragTimer)};
 dropTarget.addEventListener('dragover',e=>{
  e.preventDefault();
  if(![...e.dataTransfer.types].includes('Files'))return;
  if(reviewOpen||$('reimport').open||status?.friend&&!status.friend.ready){e.dataTransfer.dropEffect='none';return}
  e.dataTransfer.dropEffect='copy';$('dragHint').hidden=false;
  clearTimeout(dragTimer);dragTimer=setTimeout(endDrag,650);
 });
 dropTarget.addEventListener('drop',e=>{e.preventDefault();endDrag()});
 dropTarget.addEventListener('dragleave',e=>{if(e.relatedTarget==null)endDrag()});
 window.onNativeDrop=result=>{
  endDrag();
  if(!result?.ok){toast(result?.error||'导入未完成，请选择照片或文件夹。',true);return}
  if(!result.cancelled){toast('已接收导入任务');if(!reviewOpen&&!$('viewer').open)navigate('import');refresh(true)}
 };
}
async function start(){
 if(started||(!bridge&&!window.pywebview?.api?.call))return;
 started=true;
 $('sort').value='quality';
 setScreen(false);
 $('viewDesc').textContent=views.picks[2];
 await refresh(true);
 setInterval(()=>{if(!document.hidden&&!scope.host?.hidden)refresh()},1800);
}
setup();bind();empty('正在连接照片库','');
if(!bridge)window.addEventListener('pywebviewready',start);
start();
setTimeout(()=>{if(!started)empty('请从山河拾光桌面程序打开','照片库通过本机程序访问。')},6000);
return {
 canLeave:()=>!busy&&!locating&&!$('reimport').open&&!reviewPanel?.isBusy(),
 resume:async()=>{
  const previous=status?.revision;
  await refresh();
  if(reviewOpen&&status?.revision!==previous)await reviewPanel?.show();
 }
};
};
if(document.getElementById('libraryMain'))window.mountPhotoLibrary();
````

</details>

<details>
<summary><code>m1/ui/index.html</code></summary>

````html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="color-scheme" content="dark">
  <title>山河拾光 · 我的中国旅行足迹</title>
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
    <button class="primary" id="import" data-view="import" title="导入照片" aria-label="导入照片"><i data-icon="upload"></i><span>导入照片</span></button>
    <nav id="nav" aria-label="浏览照片">
      <h3>旅行精选</h3>
      <div id="pickViews"></div>
      <h3>我的相册</h3>
      <div id="albumViews"></div>
      <button id="openReview" title="人工复核 · 人物、风景、地点、时间和题材" aria-label="人工复核" aria-controls="reviewHub" aria-current="false"><i data-icon="verify"></i><span>人工复核</span></button>
    </nav>
    <div class="railFoot">
      <button id="jobLink" data-view="import" aria-label="导入任务" title="导入任务">
        <i data-icon="activity"></i><span id="jobLabel">导入任务</span><span class="statusDot"></span>
      </button>
      <button id="settings" title="设置" aria-label="设置"><i data-icon="settings"></i><span>设置</span></button>
    </div>
  </aside>
  <main id="libraryMain">
    <header>
      <button class="iconButton" id="collapse" data-icon="panel" title="收起侧栏" aria-label="收起侧栏"></button>
      <div class="crumb"><i data-icon="lock"></i>本地照片库</div>
      <div class="spacer"></div>
      <label id="searchBox"><i data-icon="search"></i><input type="search" id="search" placeholder="搜索照片" aria-label="搜索照片" maxlength="150" autocomplete="off"><kbd>Ctrl F</kbd></label>
      <button id="openTrash" data-view="trash" aria-controls="library" title="查看、恢复或彻底删除已移除的照片"><i data-icon="trash"></i>回收站<small id="trashCount">0</small></button>
      <button id="fullscreen" class="iconButton" data-icon="full" title="全屏" aria-label="全屏"></button>
    </header>
    <div id="notice" role="status" hidden></div>
    <section id="library" aria-labelledby="viewTitle">
      <div class="viewHead">
        <div class="row heading"><h1 id="viewTitle">单人照</h1><span id="viewCount" aria-live="polite"></span></div>
        <div class="tools">
          <select id="allCategory" title="按照片分类筛选" aria-label="按照片分类筛选" hidden></select>
          <select id="sort" title="照片排序" aria-label="照片排序"><option value="date">拍摄时间</option><option value="quality">按画质分</option><option value="recent">最近导入</option><option value="trashed" id="sortTrashed" hidden disabled>移除时间</option></select>
          <button id="density" class="iconButton" title="切换排列密度" aria-label="切换排列密度" data-icon="grid"></button>
          <button id="selectMode" aria-label="选择照片" aria-pressed="false"><i data-icon="checkBox"></i><span>选择</span></button>
        </div>
      </div>
      <div class="context row">
        <span id="viewDesc" role="status"></span>
        <button class="link" id="curatePicks" aria-describedby="viewDesc" disabled hidden><i data-icon="sparkle"></i>重新精选</button>
        <button class="link" id="exitBatch" data-view="import" hidden>返回导入记录</button>
        <button class="link" id="update" hidden>刷新结果</button>
      </div>
      <div id="batch" hidden>
        <label><input type="checkbox" id="selectPage">本页全选</label>
        <strong id="batchCount" aria-live="polite"></strong>
        <div class="spacer"></div>
        <select id="batchAction" aria-label="批量操作"></select>
        <button id="batchApply" class="primary">应用</button>
        <button id="batchRecent" class="restoreTrash" hidden disabled><i data-icon="restore"></i>恢复收录</button>
        <button id="batchTrash" hidden disabled></button>
        <button id="batchPurge" class="purgeTrash" title="保留原片，彻底删除后需重新手动导入并确认" hidden disabled><i data-icon="trash"></i>彻底删除</button>
        <button id="batchCancel" class="plain">取消</button>
      </div>
      <div id="results" tabindex="-1" aria-label="照片列表">
        <div id="gallery"></div>
        <section id="empty" hidden>
          <div class="landscape" aria-hidden="true">
            <svg viewBox="0 0 300 122" fill="none">
              <circle cx="198" cy="35" r="21" fill="#efd3a0" opacity=".75"/>
              <path d="M0 93L40 77l14 5 39-34 17 9 28-23 20 18 31 5 24 15 23-17 20 21 19-2 25 19" fill="#344c55"/>
              <path d="M2 94l26-6 43-22 23 6 37-46 14 16 13-1 37 40 31-10 33 15 30 9" fill="#27434b"/>
              <path d="M3 95l34-7 15-10 15 6 33-4 31-54 14 16 13-1 37 40 12 1 35-16 34 23 21 4M20 100h255M62 106h57m27 0h71m-119 8h51" stroke="#80aaab" stroke-width="1.3"/>
              <path d="M42 93l28-11 30-2 31-54 3 29-9-4-9 22-8-1-8 13-41 10" fill="#698d8d"/>
            </svg>
          </div>
          <h2 id="emptyTitle">正在读取照片库</h2><p id="emptyDesc"></p>
          <button id="emptyAction" class="primary" hidden></button>
        </section>
      </div>
      <footer id="pager" hidden><button id="prevPage" data-icon="left" title="上一页" aria-label="上一页"></button><span id="pageText"></span><button id="nextPage" data-icon="right" title="下一页" aria-label="下一页"></button></footer>
    </section>
    <section id="importCenter" hidden>
      <div class="viewHead"><h1>导入照片</h1><button class="link" id="storageShortcut">照片存储<i data-icon="right"></i></button></div>
      <div class="importBody">
        <section id="friendWelcome" class="surface" aria-labelledby="friendPrompt" hidden>
          <div class="portraitSigil"><i data-icon="person"></i></div>
          <div>
            <h2 id="friendPrompt">让精选里的主角是你</h2>
            <p>选 5～10 张不同角度的清晰单人照，自动精选有你的旅行照。</p>
            <p class="help">参考照单独保存在本机，不进入相册。仅在本机比对，不保存人脸特征。</p>
            <div class="row">
              <button id="friendStart" class="primary">选择本人参考照</button>
              <button id="friendScenery">只精选风景照</button>
            </div>
          </div>
          <svg class="friendHills" aria-hidden="true" viewBox="0 0 360 220" fill="none">
            <circle cx="243" cy="60" r="38" fill="#eac889" opacity=".14"/>
            <circle cx="243" cy="60" r="26" stroke="#f1d899" fill="#e8c688"/>
            <path d="M70 182 119 118 133 123 168 68 211 128 230 115 260 127 302 78 320 89 360 31V220H70Z" fill="#325157"/>
            <path d="m118 155 50-87 27 39-22-17-6 13-8-9zM302 78l-19 23 18-9 11 8 19-24-11 13z" fill="#99b3aa"/>
            <path d="M28 202C100 156 154 187 213 139S308 144 360 80V220H28Z" fill="#26454c"/>
            <path d="M0 220Q60 189 120 193T244 170 360 123V220" fill="#1c373f"/>
            <g stroke="#7da8a4" opacity=".72"><path d="M64 197q50-14 100-14t83-24 113-52"/>
            <path d="M108 196q40-3 63-6t88-26 101-46M145 201q55-4 113-29t102-39"/>
            <path d="M188 205q44-7 86-27t86-34M245 202q19-4 53-20t62-30"/></g>
          </svg>
        </section>
        <div id="friendIntake" hidden>
          <i data-icon="sparkle"></i>
          <span id="friendSummary"></span>
          <button class="link" id="friendAdjust">精选偏好<i data-icon="right"></i></button>
        </div>
        <p id="friendSpace" role="alert" hidden></p>
        <div id="job" class="surface" hidden></div>
        <section id="intakeResults" hidden class="surface" aria-label="导入结果"></section>
        <div id="activeReceivers" hidden></div>
        <section id="dropZone">
          <i data-icon="upload"></i>
          <h2>将照片或文件夹拖到这里</h2>
          <p>只读导入，保留原图。内容完全相同的文件共用一条记录。</p>
          <div class="row"><button id="chooseFiles" data-choose="files" class="primary"><i data-icon="photo"></i>添加照片</button><button id="chooseFolder" data-choose="folder"><i data-icon="folder"></i>添加文件夹</button></div>
        </section>
        <p class="help" id="autoCurationHint" hidden>已开启自动精选，只处理新增照片。</p>
        <p class="help" id="importReason" role="status" hidden></p>
        <details id="history" class="surface">
          <summary>导入记录 <small id="historyCount"></small></summary>
          <table id="historyTable" aria-label="最近 20 次导入任务" hidden>
            <thead><tr><th>日期与批次</th><th>状态</th><th>新增</th><th>重复</th><th>跳过</th><th>失败</th><th>操作</th></tr></thead>
            <tbody id="historyBody"></tbody>
          </table>
        </details>
      </div>
    </section>
  </main>
  <div id="reviewHub" hidden></div>
  <dialog id="viewer" aria-label="照片详情">
    <div class="viewerHead">
      <button class="plain" id="closeViewer"><i data-icon="left"></i>返回</button>
      <div class="ellipsis" id="viewFile"></div>
      <div class="spacer"></div>
      <button id="movePhoto" class="moveTrash" title="移入软件回收站，电脑原片不变" hidden disabled><i data-icon="trash"></i>从照片库移除</button>
      <button id="restorePhoto" class="restoreTrash" hidden disabled><i data-icon="restore"></i>恢复照片</button>
      <button id="purgePhoto" class="purgeTrash" title="保留原片，彻底删除后需重新手动导入并确认" hidden disabled><i data-icon="trash"></i>彻底删除</button>
      <button id="restoreRecent" class="restoreTrash" hidden disabled><i data-icon="restore"></i>恢复收录</button>
      <button class="iconButton" id="rotateRight" title="向右旋转 90°，仅改变软件中的显示" aria-label="向右旋转 90 度" data-icon="rotate" disabled></button>
      <button class="iconButton" id="viewFav" title="收藏" aria-label="收藏" data-icon="heart"></button>
      <span id="viewerCount" aria-label="当前照片序号"></span>
      <button class="iconButton" id="toggleInfo" title="照片信息" aria-label="照片信息" data-icon="info"></button>
      <button class="iconButton" id="viewerFull" title="全屏" aria-label="全屏" data-icon="full"></button>
    </div>
    <div id="viewerBody">
      <section id="lightbox" aria-label="照片预览">
        <div id="images"></div>
        <button class="arrow" id="viewPrev" aria-label="上一张" title="上一张" data-icon="left"></button>
        <button class="arrow" id="viewNext" aria-label="下一张" title="下一张" data-icon="right"></button>
        <div class="zoomBar">
          <button class="iconButton" id="zoomOut" aria-label="缩小" data-icon="minus"></button>
          <button class="plain" id="fit" title="适应屏幕">适应</button>
          <button class="iconButton" id="zoomIn" aria-label="放大" data-icon="plus"></button>
          <button class="plain" id="original" title="原图按长边最多 5000 像素预览">读取原图</button>
        </div>
      </section>
      <aside id="info" aria-label="照片信息"></aside>
    </div>
    <footer id="quickBar" aria-label="照片收录">
      <div class="quickButtons" role="group" aria-label="选择照片分类">
        <button data-quick="me" aria-keyshortcuts="1" aria-pressed="false" title="单人照（1）" disabled><i data-icon="person"></i>单人照<kbd aria-hidden="true">1</kbd></button>
        <button data-quick="nature" aria-keyshortcuts="2" aria-pressed="false" title="风景照（2）" disabled><i data-icon="mountain"></i>风景照<kbd aria-hidden="true">2</kbd></button>
        <button data-quick="exclude" aria-keyshortcuts="3" aria-pressed="false" title="不收录，保留电脑源文件（3）" disabled><i data-icon="omit"></i>不收录<kbd aria-hidden="true">3</kbd></button>
      </div>
      <label class="autoStep"><input type="checkbox" id="autoNext"><span>自动下一张</span></label>
    </footer>
  </dialog>
  <div id="quickResult" hidden>
    <span id="quickMessage" role="status"></span>
    <button type="button" id="quickUndo" title="撤销刚才的分类">撤销</button>
  </div>
  <dialog id="preferences" aria-labelledby="settingsTitle">
    <div class="row"><h2 id="settingsTitle">设置</h2><div class="spacer"></div><button data-close="preferences" class="iconButton" title="关闭" aria-label="关闭" data-icon="x"></button></div>
    <div id="settingsTabs" role="tablist" aria-label="设置类别">
      <button id="generalTab" role="tab" aria-controls="generalPanel" aria-selected="true"><i data-icon="settings"></i>常规</button>
      <button id="storageTab" role="tab" aria-controls="storagePanel" aria-selected="false" tabindex="-1"><i data-icon="photo"></i>照片存储</button>
      <button id="backupsTab" role="tab" aria-controls="backupsPanel" aria-selected="false" tabindex="-1"><i data-icon="restore"></i>备份与恢复</button>
    </div>
    <div id="settingsScroll">
    <div id="generalPanel" role="tabpanel" aria-labelledby="generalTab">
    <section id="friendSettings" aria-labelledby="friendHeading" hidden>
      <div class="row"><h3 id="friendHeading">旅行精选</h3><span class="badge" id="friendRefCount"></span></div>
      <p>选择 5～10 张不同角度的本人单人照。只在本机比对，不保存人脸特征。</p>
      <div class="row">
        <button id="friendRefs"><i data-icon="person"></i><span>选择本人参考照</span></button>
        <button id="friendOnly">只精选风景照</button>
      </div>
      <p class="help" id="friendPrivacy">参考照单独保存在本机，不进入相册。删除来源文件夹后仍可使用。</p>
      <div id="friendOptions" hidden>
        <div class="row" role="group" aria-label="人物精选偏好">
          <label><input id="friendSingle" type="checkbox">单人照</label>
          <label><input id="friendGroup" type="checkbox">合照</label>
          <label><input id="friendSelfie" type="checkbox">允许旅行自拍</label>
        </div>
        <p class="help">关闭单人照和合照后，只自动精选风景。</p>
        <button class="primary" id="friendSave" disabled>保存精选偏好</button>
      </div>
      <p id="friendFeedback" role="status"></p>
      <p class="help">偏好只影响新导入的照片。手动重新精选历史照片时，保留你的复核结果。</p>
      <button id="friendRedo"><i data-icon="sparkle"></i>重新精选历史照片</button>
    </section>
    <form id="settingsForm">
      <label>后台处理速度<select id="speed"><option>节能</option><option>均衡</option><option>快速</option></select></label>
      <label>普通预览上限（MB）<input type="number" min="128" max="8192" id="limitMB" required></label>
      <p class="help">范围 128 至 8192 MB。相机来源的预览单独保留，不计入上限。</p>
      <button class="primary">保存设置</button>
    </form>
    <section class="preference" id="curationSettings" aria-labelledby="curationTitle" hidden>
      <div class="row"><h3 id="curationTitle">旅行精选</h3><span class="badge" id="curationRule"></span></div>
      <p class="help" id="curationScope">精选自然风光、城市风景与名胜古迹。本人单人照只推荐有风景背景、符合他拍构图的中远景。过滤疑似自拍、近景人像、工作照和多人照。构图无法确认拍摄者，存疑照片留待确认。</p>
      <p class="help" id="curationPrivacy">开启后，导入照片、文件夹或扫描来源都会自动沿用此规则。以手机 Camera 中多日出现的主要人物为参考，只在本机内存中比对，不保存人脸特征。可点「恢复原规则」退出。</p>
      <p id="curationStatus" role="status"></p>
      <div class="row">
        <button id="curateSettings" aria-describedby="curationStatus" disabled><i data-icon="sparkle"></i>重新精选</button>
        <button class="plain" id="undoCuration" disabled hidden>恢复原规则</button>
      </div>
    </section>
    <div class="preference">
      <h3>预览缓存</h3><p id="cacheSize"></p><p class="help">整理时保留相机来源的大预览、所有缩略图和原片。预览不能代替原片备份。</p>
      <button id="trim" aria-describedby="cacheSize" disabled>整理普通预览</button>
    </div>
    </div>
    <div id="storagePanel" class="storagePane" role="tabpanel" aria-labelledby="storageTab" hidden>
      <section class="vaultCard" aria-label="独立原片库">
        <svg aria-hidden="true" viewBox="0 0 240 86" fill="none">
          <circle cx="159" cy="32" r="19" fill="#f7d69c"/>
          <path d="M0 86L52 50l22 6 46-41 21 25 9-3 12 14 39-28 39 28v35" fill="#345754"/>
          <path d="M20 86l51-35 28 15 29-20 8 4 24-21 8 2 35 30 37-19v44" fill="#2c4b4b"/>
          <path d="M94 86l42-25 15 3 17-14 13 2 34-29 25 14v49" fill="#1f393d"/>
          <path d="M11 82l60-31 28 15 29-20 8 4 24-21 8 2 35 30M103 31l17-16 21 25" stroke="#d5d9ba" opacity=".7"/>
        </svg>
        <h3>独立原片库</h3>
        <div class="vaultRatio"><strong id="vaultSaved">—</strong> / <span id="vaultSelected">—</span> 张已收录照片</div>
        <progress id="vaultMeter" value="0" max="1" aria-label="已保存的收录原片比例"></progress>
        <div class="vaultFigures">
          <div>原片库占用<strong id="vaultUsed">—</strong></div>
          <div>预计还需<strong id="vaultRequired">—</strong></div>
          <div>磁盘可用<strong id="vaultFree">—</strong></div>
        </div>
      </section>
      <div class="storagePath"><i data-icon="folder"></i><div><h3>原片库位置</h3><p id="vaultLocation">正在读取…</p></div></div>
      <p id="vaultSummary" class="help"></p>
      <p id="cameraReferenceStatus" class="help" role="status" hidden></p>
      <button id="vaultGaps" class="link" hidden disabled>查看当前缺片清单</button>
      <div class="storageActions">
        <button id="vaultAudit" data-storage="audit" disabled><i data-icon="scan"></i>核对原片</button>
        <button id="vaultVerify" data-storage="verify" disabled><i data-icon="verify"></i>校验原片库</button>
        <button id="vaultSaveOnce" hidden disabled>仅保存本次</button>
        <button id="vaultSync" data-storage="sync" class="primary" disabled>保存原片</button>
      </div>
      <div class="storageChoice">
        <div><h3 id="vaultSwitchTitle">自动保存收录原片</h3><p class="help">自动复制已收录的风景照和单人照。</p></div>
        <button id="vaultSwitch" class="saveSwitch" role="switch" aria-labelledby="vaultSwitchTitle" aria-checked="false" data-setting="enabled" disabled></button>
      </div>
      <div class="storageChoice" id="cleanupPolicy">
        <div><h3>取消收录后的副本保护</h3>
          <p class="help">30 分钟内恢复收录可取消清理。到期后或下次启动时，只有确认电脑上的源文件与副本内容相同，才清理独立照片库副本。找不到源文件或无法核验时保留副本。源文件和已有备份不变。</p>
        </div>
      </div>
    </div>
    <div id="backupsPanel" class="storagePane" role="tabpanel" aria-labelledby="backupsTab" hidden>
      <div id="friendArchive" class="help" hidden></div>
      <section class="backupCard">
        <div class="storagePath">
          <i data-icon="folder"></i>
          <div><h3>备份位置</h3><p id="repoLocation">选择空文件夹或已有的备份目录</p></div>
          <button id="chooseRepo" disabled>选择目录</button>
        </div>
        <p id="backupCoverage" class="help"></p>
        <button id="backupGaps" class="link" hidden disabled>查看当前缺片清单</button>
        <div class="storageActions">
          <button id="newFull" disabled>全量备份</button>
          <button id="newIncremental" class="primary" disabled>立即备份</button>
        </div>
      </section>
      <div class="storageChoice">
        <div><h3 id="backupSwitchTitle">每日自动备份</h3><p class="help">程序运行时每天备份一次。首次全量备份，后续只追加变化的内容。仅包含已存入原片库的原片。</p></div>
        <button id="backupSwitch" class="saveSwitch" role="switch" aria-labelledby="backupSwitchTitle" aria-checked="false" disabled></button>
      </div>
      <section class="backupHistory">
        <div class="storagePath">
          <h3><label for="backupHistory">历史备份</label></h3>
          <select id="backupHistory" aria-describedby="backupInfo" disabled></select>
        </div>
        <p id="backupInfo" class="help"></p>
        <div class="storageActions">
          <button id="checkBackup" disabled><i data-icon="verify"></i>校验备份</button>
          <button id="restoreBackup" disabled><i data-icon="restore"></i>恢复到新目录</button>
          <button id="switchBackup" disabled>恢复并切换</button>
        </div>
      </section>
      <div class="storageChoice">
        <div><h3>迁移到新电脑</h3><p class="help">将当前资料和原片库另存为全量备份。在新电脑选中该备份目录，再恢复资料。</p></div>
        <button id="makeMigration" disabled>创建迁移副本</button>
      </div>
      <details class="dbOnly">
        <summary>仅备份照片库数据库</summary>
        <p class="help">保留照片索引、分类和个人记录。原片、缩略图和其他模块的数据需另行备份。</p>
        <button id="backup">备份数据库</button><p id="backupResult"></p>
      </details>
    </div>
    </div>
    <div id="storageFooter" hidden>
      <div class="row">
        <div id="storageMessage" role="status" aria-live="polite"></div>
        <button id="storageStop" hidden>停止任务</button>
        <button id="storageReload" class="iconButton" data-icon="scan" aria-label="刷新存储状态" title="刷新存储状态"></button>
      </div>
      <progress id="storageProgress" hidden aria-label="任务进度"></progress>
    </div>
  </dialog>
  <dialog id="gapDialog" aria-labelledby="gapTitle" aria-describedby="gapSummary">
    <div class="row">
      <h2 id="gapTitle">当前缺片清单</h2><div class="spacer"></div>
      <button id="closeGaps" class="iconButton" aria-label="关闭清单" data-icon="x"></button>
    </div>
    <p id="gapSummary" class="help" role="status"></p>
    <ol id="gapList"></ol>
    <div class="row">
      <button id="gapPrev">上一页</button><span id="gapPage" role="status"></span><button id="gapNext">下一页</button>
    </div>
  </dialog>
  <dialog id="reimport" aria-labelledby="reimportTitle" aria-describedby="reimportHelp">
    <h2 id="reimportTitle"></h2>
    <p id="reimportHelp">仅将勾选的照片重新加入照片库，沿用之前的收录状态、分类、收藏和手动修改。未选照片仍保持删除。</p>
    <div class="row">
      <label><input id="reimportAll" type="checkbox"><span id="reimportPageLabel"></span></label>
      <div class="spacer"></div><small id="reimportCount" role="status"></small>
    </div>
    <div id="reimportList" role="group" aria-label="选择要重新加入的照片"></div>
    <p id="reimportError" role="alert" hidden></p>
    <div class="row">
      <button class="link" id="reimportSkip" hidden>跳过本页</button><div class="spacer"></div>
      <button id="reimportCancel">取消</button><button class="primary" id="reimportAccept" disabled>确认重新加入</button>
    </div>
  </dialog>
  <dialog id="confirm" aria-labelledby="confirmTitle" aria-describedby="confirmDesc"><h2 id="confirmTitle"></h2><p id="confirmDesc"></p>
    <div class="row"><div class="spacer"></div><button id="reject">取消</button><button id="accept" class="primary">确认</button></div>
  </dialog>
  <div id="dragHint" hidden><i data-icon="upload"></i>松开鼠标，导入照片或文件夹</div>
  <div id="toast" role="status" hidden></div>
  <script src="app.js"></script>
</body>
</html>
````

</details>

<details>
<summary><code>m1/ui/style.css</code></summary>

````css
/* Shanhe Shiguang. Preserve image proportions against a dark slate background. */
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
button,select,input:not([type=checkbox]),textarea{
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
.row,.tools,.viewHead,.viewerHead,.railFoot button,header,#batch,#pager{display:flex;align-items:center;gap:12px}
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
#import{margin:0 6px 8px;min-height:41px;font-size:14px;letter-spacing:1.2px}
#reviewHub{min-width:0;min-height:0;overflow:hidden}
#nav{min-height:0;overflow-y:auto;overflow-x:hidden;padding:0 1px 12px;flex:1}
#nav button:focus-visible{outline-offset:-2px}
#nav h3{font-size:12px;color:#91a9b4;letter-spacing:2px;font-weight:500;padding:19px 13px 9px}
#nav h3:nth-of-type(2){margin-top:8px;border-top:1px solid var(--line)}
#nav button,.railFoot button{
  display:flex;justify-content:flex-start;gap:12px;background:none;color:#becbd0;border:0;
  font-size:14px;min-height:39px;width:100%;padding:8px 13px;margin-bottom:3px;
}
#nav button:hover,.railFoot button:hover{color:var(--white);background:#20343e;border:0}
#nav button[aria-current=page]{color:var(--gold);background:#e6bf8419}
#nav button[aria-current=page] small{color:var(--gold)}
#nav small{margin-left:auto;color:#849aa6;font-size:12px}
#nav button[data-view=recent]{gap:9px;padding-right:8px}
#count-recent{font-size:11px}
#nav #openReview:not([aria-current=page]) .icon{color:var(--teal)}
.railFoot{padding-top:10px;border-top:1px solid var(--line)}
.railFoot button{margin:0;font-size:13px;min-height:35px}
#jobLabel{overflow:hidden;text-overflow:ellipsis}
.statusDot{height:6px;width:6px;flex:none;border-radius:50%;background:#657d8a;margin-left:auto}
[data-state="warning"] .statusDot{background:var(--warn)}
[data-state="ok"] .statusDot{background:var(--teal)}
[data-state="active"] .statusDot{background:var(--teal);animation:pulse 1.8s ease-in-out infinite}
body.compact{--rail:72px}
body.compact :is(.brand div,#rail button span,#nav small){display:none}
body.compact #rail{padding-inline:11px}
body.compact :is(.brand,#import,#openReview){margin-inline:0;justify-content:center}
body.compact #nav h3{font-size:0;padding:0;margin:12px 8px;border-top:1px solid var(--line)}
body.compact :is(#nav button,.railFoot button){justify-content:center;padding-inline:0}
main,#library,#importCenter{display:flex;flex-direction:column;min-height:0;min-width:0;overflow:hidden}
main{background:linear-gradient(180deg,#121f28 0,#0e171e 240px,#0e161d)}
header{border-bottom:1px solid var(--line);height:65px;flex:none;padding:0 var(--gutter);gap:14px}
#collapse{margin-left:-8px}
#openTrash{gap:7px;padding:5px 10px;color:#c2d2d8;flex:none;border-color:#334852;background:#172833}
#openTrash .icon{width:16px;color:var(--teal)}
#openTrash:is(:hover,[aria-current=page]){color:#e4f6ee;background:#21413f;border-color:#65958d}
#trashCount{min-width:21px;padding:1px 5px;background:#0b191fa8;color:var(--teal);border-radius:10px;line-height:17px;font-size:12px}
button.moveTrash,button.restoreTrash,button.purgeTrash{padding:6px 11px;gap:6px;flex:none}
button.moveTrash{border-color:#79534391;color:#f0b799;background:#422d283d}
button.moveTrash:hover:not(:disabled){border-color:#ab7761;background:#492f27;color:#ffdbbb}
button.restoreTrash{border-color:#5c918a;background:#20403f;color:#b8ebde}
button.restoreTrash:hover:not(:disabled){border-color:#88cfc0;background:#315550;color:#d6fff2}
button.purgeTrash{color:#f5b3aa;border-color:#82534e;background:#382628}
button.purgeTrash:hover:not(:disabled){color:#ffddd7;background:#532f31;border-color:#bd7770}
#info :is(.trashInfo,.recentInfo) h3{display:flex;align-items:center;gap:7px;color:var(--teal)}
#info :is(.trashInfo,.recentInfo) h3 .icon{width:16px}
.crumb{border-left:1px solid #374751;color:#afc1c8;display:flex;align-items:center;gap:7px;padding-left:18px;font-size:13px;letter-spacing:1.1px}
.crumb .icon{width:14px;color:var(--teal)}
#searchBox{display:flex;align-items:center;gap:9px;padding:0 11px;height:35px;width:clamp(192px,21vw,330px);background:#0c161dc4;border:1px solid #2f4049;border-radius:8px;color:var(--dim)}
#searchBox .icon{width:16px}
#searchBox:focus-within{border-color:var(--teal)}
#searchBox input{border:0;outline:none;padding:0;background:transparent;width:100%;min-width:0;color:var(--white)}
::placeholder{color:#869aa7}
kbd{border:1px solid #34434e;border-radius:4px;color:#8a9ca5;font:11px/1.4 "Segoe UI",sans-serif;white-space:nowrap;padding:0 4px}
#searchBox:focus-within kbd,#searchBox:has(input:not(:placeholder-shown)) kbd{display:none}
#notice{background:#43352775;color:#e4bf97;padding:7px var(--gutter);font-size:12px;overflow:auto;max-height:74px;flex:none}
#library,#importCenter{flex:1}
.viewHead{margin:24px var(--gutter) 0;justify-content:space-between;flex-wrap:wrap;gap:10px}
#viewCount{color:#a2b5be;font-size:13px;padding-top:6px}
.tools{gap:8px;flex-wrap:wrap}
.tools select{color:#c6d2d6;max-width:clamp(132px,15vw,270px);height:35px}
.tools #density{margin:0 2px}
.context{margin:5px var(--gutter) 19px;color:var(--dim);font-size:12px;letter-spacing:.15px}
.context button{flex:none}
#results{flex:1;min-height:0;overflow:auto;padding:0 var(--gutter) 24px;outline:0}
#gallery{display:flex;flex-wrap:wrap;gap:var(--gap);align-content:flex-start}
#gallery article{
  container-type:inline-size;
  position:relative;isolation:isolate;overflow:hidden;max-width:100%;border-radius:8px;
  background:#081118;transition:box-shadow .16s;
}
#gallery article:hover{box-shadow:0 0 0 1.5px #b6c4bf88}
#gallery article:has(:focus-visible){box-shadow:0 0 0 2px var(--teal)}
#gallery article.selected{box-shadow:0 0 0 2px var(--gold)}
#gallery .shot{display:block;position:absolute;inset:0;width:100%;height:100%;padding:0;border:none;color:white;background:transparent;cursor:zoom-in}
#gallery .shot img,.stage img{width:100%;height:100%;object-fit:contain;display:block}
#gallery .shot::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,#0003,transparent 26%,transparent 58%,#000a);transition:opacity .18s;opacity:.78}
#gallery .shot:hover::after{opacity:1}
#gallery article.selected .shot::after{background:#2530324d}
#gallery .shot figcaption{
  position:absolute;left:12px;right:12px;bottom:9px;display:flex;align-items:flex-end;gap:6px;
  font-size:12px;color:#fff;z-index:1;text-shadow:0 1px 4px #000c;
}
#gallery .stamp,.corner{
  position:absolute;z-index:2;top:10px;left:10px;pointer-events:none;
  color:#fff;background:#0b141db8;padding:3px 8px;font-size:11px;line-height:1.5;border-radius:5px;
}
#gallery .stamp:empty{display:none}
.cleanupPill,#cleanupDetail{display:flex;align-items:center;gap:5px;font-variant-numeric:tabular-nums;color:#e1eaf0}
.cleanupPill{
 position:absolute;z-index:1;right:8px;top:8px;max-width:calc(100% - 16px);
 background:#09151ee6;padding:4px 7px;border-radius:6px;font-size:11px;line-height:1.4;
}
.cleanupPill .icon,#cleanupDetail .icon{width:14px;height:14px;flex:none}
.cleanupPill[data-state=waiting],#cleanupDetail[data-state=waiting]{color:var(--gold)}
.cleanupPill[data-state=protected],#cleanupDetail[data-state=protected]{color:var(--teal)}
#cleanupDetail{flex-wrap:wrap;padding:11px 12px;border-radius:8px;background:#0e1820}
#info #cleanupRetry{padding:3px 0;min-height:22px;font-size:13px}
#info #cleanupDetail p{margin:0;color:#c1d0d6;flex:1 0 100%;overflow-wrap:anywhere}
@container (max-width:155px){
 #gallery .cleanupPill{right:5px;top:5px;gap:3px;padding:4px 5px}
 #gallery .cleanupPill .icon{display:none}
}
@container (max-width:134px){
 #gallery .cleanupPill .icon{display:block}
 #gallery .cleanupPill span{display:none}
}
#gallery figcaption small{color:#e4ebef;font-size:11px;flex:none}
@container (max-width:222px){
 #gallery .shot .recentCaption{flex-direction:column-reverse;align-items:flex-start;gap:2px;left:9px;right:9px}
 #gallery .shot .recentCaption .spacer{display:none}
 #gallery .shot .recentCaption .ellipsis{max-width:100%;font-size:11px}
}
@container (max-width:154px){
 #gallery .shot figcaption{flex-direction:column-reverse;align-items:flex-start;gap:2px;left:9px;right:9px}
 #gallery .shot figcaption .ellipsis{max-width:100%;font-size:11px}
 #gallery .shot figcaption .spacer{display:none}
}
@container (max-width:94px){
 #gallery .shot figcaption .ellipsis,#gallery .stamp{display:none}
 #gallery .corner.check{left:3px}
 #gallery .corner.fav{right:3px}
}
#gallery .corner{padding:0;pointer-events:auto;display:grid;place-items:center;min-height:30px;height:30px;width:30px;border:none;border-radius:50%;color:#fff;opacity:0}
#gallery .corner:focus-visible,#gallery article:hover .corner,#gallery .corner[aria-pressed=true],#gallery.selecting .corner.check{opacity:1}
#gallery .corner[aria-pressed=true].check{color:var(--bg);background:var(--gold)}
#gallery .corner.fav{left:auto;right:10px}
#gallery .corner.fav[aria-pressed=true],#viewFav[aria-pressed=true]{color:#fcb39c}
:is(.fav,#viewFav)[aria-pressed=true] .icon,.rated .icon{fill:currentColor}
#gallery.selecting .shot{cursor:pointer}
#gallery.selecting .stamp,#gallery article:hover .stamp,#gallery article:focus-within .stamp{display:none}
.blankThumb{display:grid;place-content:center;place-items:center;gap:6px;color:var(--dim);font-size:12px;height:100%;width:100%}
.blankThumb .icon{height:30px;width:30px}
#empty{text-align:center;display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:min(58vh,510px);gap:10px}
#empty .landscape{width:min(270px,55%);opacity:.9;margin-bottom:8px}
#empty p{font-size:13px;max-width:390px}
#empty button{margin-top:12px}
#batch{padding:9px 14px;background:var(--soft);margin:0 var(--gutter) 16px;flex-wrap:wrap;border-radius:9px;font-size:13px;gap:10px}
#batch label{display:flex;align-items:center;gap:6px;cursor:pointer}
#batchCount{font-weight:500;color:var(--gold)}
#batch button,#batch select{min-height:32px;padding-block:4px}
#pager{margin-top:auto;flex:none;border-top:1px solid var(--line);padding:9px 0;justify-content:center;gap:13px;color:var(--dim);font-size:12px}
#pager button{padding:5px 8px;min-height:29px}
#pager .icon{width:15px;height:15px}
.importBody{overflow:auto;min-height:0;padding:18px var(--gutter) 40px}
.importBody>*{max-width:1160px;margin-inline:auto}
#dropZone{
  background:linear-gradient(140deg,#193335b3,#18293280);text-align:center;
  padding:28px 12px;border:1px dashed #4f7478;border-radius:14px;
}
#dropZone>.icon,#dropZone>i .icon{width:32px;height:32px;color:var(--teal);margin-bottom:10px}
#dropZone p{font-size:13px;margin:6px 0 19px}
#dropZone .row{justify-content:center}
.sectionHead{margin-top:24px;margin-bottom:12px}
#job,.surface{background:var(--surface);border:1px solid var(--line);border-radius:14px}
#history{margin-bottom:16px;padding:0 16px}
#history summary{padding:12px 0;cursor:pointer;font-weight:550}
#history summary small{font-weight:400;margin-left:8px}
#historyTable{width:100%;border-collapse:collapse;table-layout:fixed;font-size:12px;font-variant-numeric:tabular-nums}
#historyTable :is(th,td){text-align:right;border-top:1px solid var(--line);padding:8px 0;overflow-wrap:anywhere}
#historyTable th{font-weight:400;color:var(--dim)}
#historyTable :is(th,td):first-child{text-align:left;width:29%}
#historyTable :is(th,td):last-child{width:18%}
#historyTable small{display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}

.badge{color:var(--teal);background:#23443f9e;font-size:11px;border-radius:6px;padding:2px 7px;white-space:nowrap}
.badge.warning{color:var(--warn);background:#52392580}
.badge.muted{color:var(--dim);background:#263640}
.badge.gold{color:var(--gold);background:#4e4130}
.importBody p.help{margin-top:11px}
#job{padding:17px 20px;margin-bottom:16px}
#job>.row{flex-wrap:wrap;gap:10px}
#job p{font-size:13px}
#job button{min-height:31px;padding-block:4px}
#job progress{height:6px;width:100%;display:block;margin:15px 0 11px;border:none;border-radius:9px;overflow:hidden}
progress::-webkit-progress-bar{background:#293e46}
progress::-webkit-progress-value{background:var(--teal)}
dialog{padding:26px 30px;color:var(--white);background:#15232d;border:1px solid #334752;border-radius:16px;width:min(440px,90vw);max-height:92vh;box-shadow:0 20px 80px #0007}
dialog::backdrop{background:#040a0ed9}
dialog[open]{animation:appear .14s ease-out}
#preferences{width:min(600px,94vw);height:min(634px,93vh);padding:14px 0 0;overflow:hidden;background:#13212a}
#preferences[open]{display:flex;flex-direction:column}
#preferences>.row{padding-inline:24px 14px}
#settingsTabs{display:flex;gap:22px;border-bottom:1px solid #30404a;padding:4px 24px 0}
#settingsTabs button{background:none;border:0;border-bottom:2px solid transparent;border-radius:0;color:var(--dim);padding:10px 4px 12px}
#settingsTabs button:hover{color:var(--white)}
#settingsTabs button[aria-selected=true]{color:var(--gold);border-color:var(--gold);font-weight:600}
#settingsTabs .icon{width:16px;height:16px}
#settingsScroll{min-height:0;overflow-y:auto;overscroll-behavior:contain;padding:18px 24px;flex:1}
#preferences #settingsForm{padding-top:0;margin-top:0;border-top:0}
.storagePane{display:grid;grid-template-columns:minmax(0,1fr);gap:16px}
.vaultCard{position:relative;background:linear-gradient(115deg,#203539,#233f41);border:1px solid #355358;border-radius:13px;padding:15px 18px;isolation:isolate;overflow:hidden}
.vaultCard>svg{position:absolute;top:4px;right:-1px;width:min(42%,196px);height:70px;z-index:-1}
.vaultCard>h3{color:#c4ded9;font-size:13px;letter-spacing:1px}
.vaultRatio{margin:0 0 6px;color:#c9d8dc;font-size:13px}
.vaultRatio strong{font:600 26px/1.35 Georgia,serif;color:var(--white);margin-right:4px}
.vaultRatio span{margin-inline:3px 4px}
#preferences progress{display:block;width:100%;height:5px;border:0;border-radius:8px;overflow:hidden}
#vaultMeter::-webkit-progress-bar{background:#416061}
#vaultMeter::-webkit-progress-value{background:var(--gold)}
.vaultFigures{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));padding-top:13px;font-size:12px;color:#aec8ca}
.vaultFigures div+div{border-left:1px solid #416061;padding-left:16px}
.vaultFigures strong{display:block;color:var(--white);font-size:15px;font-weight:500;margin-top:1px}
.storagePath,.storageChoice{display:flex;align-items:center;gap:12px}
.storagePath>div,.storageChoice>div{min-width:0;flex:1}
.storagePath i{color:var(--gold)}
.storagePath p{font-size:12px;user-select:text;cursor:text;margin-top:2px}
.storagePane h3{font-size:13px}
.storageActions{display:flex;align-items:center;gap:9px;flex-wrap:wrap}
.storageActions .primary{margin-left:auto;min-width:114px}
.storageChoice{padding-top:14px;border-top:1px solid #2b3d47}
.storageChoice p{margin-top:3px}
.saveSwitch{display:block;width:40px;flex:none;padding:0 3px;height:23px;min-height:0;border-radius:16px;background:#344853;border-color:#516676}
.saveSwitch::after{content:"";display:block;width:15px;height:15px;border-radius:50%;background:#e5eef0;transition:transform .14s}
.saveSwitch[aria-checked=true]{background:var(--teal);border-color:var(--teal)}
.saveSwitch[aria-checked=true]::after{background:#183433;transform:translateX(17px)}
.saveSwitch:hover:not(:disabled){filter:brightness(1.16);background:#415762}
.saveSwitch[aria-checked=true]:hover:not(:disabled){background:var(--teal)}
#storageFooter{background:#102029;padding:8px 20px 8px 24px;border-top:1px solid #2a3f47;max-height:30vh;overflow:auto}
#storageFooter button{flex:none;min-height:31px;font-size:12px}
#storageFooter progress{margin:4px 0 6px}
#storageMessage{font-size:12px;line-height:1.6;flex:1;min-width:0;color:#b7cbd2;overflow-wrap:anywhere;white-space:pre-line}
#storageMessage.good{color:var(--teal)}
#storageMessage.warn,#vaultSummary.warn{color:var(--warn)}
.backupCard,.backupHistory{display:grid;grid-template-columns:minmax(0,1fr);gap:10px}
.backupCard{background:linear-gradient(110deg,#1d3138,#1c373b);border:1px solid #355358;border-radius:13px;padding:15px 18px}
.backupCard .storageActions{justify-content:flex-end}
.backupCard .storageActions .primary{margin-left:0}
.backupCard+.storageChoice{padding:0;border:0}
.backupHistory,.dbOnly{border-top:1px solid #2b3d47;padding-top:14px}
#backupsPanel .storageChoice button,.backupCard .storagePath button{flex-shrink:0}
#backupCoverage,#backupInfo{color:#adcdc8}
#backupsPanel p.warn{color:var(--warn)}
#backupHistory{flex:1;min-width:0}
.dbOnly summary{cursor:pointer;font-size:13px;color:#bacad0}
.dbOnly p{margin-block:9px}
.dbOnly summary::marker{color:var(--gold)}
@media(max-height:660px),(max-width:570px){
  #preferences{padding-top:6px}
  #settingsScroll{padding-block:13px}
  .storagePane{gap:11px}
  .storageChoice{padding-top:10px}
  .vaultCard{padding-block:11px}
  .vaultFigures{padding-top:9px}
  #settingsTabs{padding-top:0}
}
@media(max-width:520px){
  #settingsTabs{gap:10px;padding-inline:13px}
  #settingsTabs i{display:none}
  #settingsScroll{padding-inline:13px}
  .vaultCard{padding-inline:12px}
  .vaultCard>svg{opacity:.32}
  .vaultFigures div+div{padding-left:8px}
  .vaultFigures strong{font-size:13px}
  .storageActions button{flex:1}
}
#settingsForm,.preference{display:grid;gap:12px;margin-top:16px;padding-top:17px;border-top:1px solid #2b3d47}
#settingsForm label{display:flex;align-items:center;justify-content:space-between;gap:12px}
#settingsForm select,#settingsForm input{width:120px}
#settingsForm button,.preference button{justify-self:start}
#backupResult{font-size:12px;user-select:text;cursor:text;color:var(--teal)}
#backupResult:empty{display:none}
#reimport{width:min(580px,94vw);padding:22px 26px}
#reimport[open]{display:flex;flex-direction:column;gap:12px}
#reimport h2{color:var(--gold)}
#reimport p{font-size:13px;line-height:1.75}
#reimportError{color:var(--warn)}
#reimport label{display:flex;align-items:center;gap:10px;cursor:pointer;font-size:13px}
#reimport input{width:16px;height:16px;flex:none;margin:0}
#reimportCount{color:var(--teal)}
#reimportList{max-height:45vh;min-height:48px;overflow:auto;overscroll-behavior:contain;border:1px solid var(--line);border-radius:10px;background:var(--bg)}
#reimportList label{padding:9px 12px}
#reimportList label+label{border-top:1px solid var(--line)}
#reimportList label:hover{background:var(--soft)}
#reimportList label:has(input:checked){background:#1b3337}
#reimportList span{overflow-wrap:anywhere}
#reimportList small{display:block}
#job .reimportNote{margin-top:8px;color:var(--gold)}
#confirm p{margin:10px 0 20px}
#confirm.purgeConfirm #accept{background:#ffb3a6;color:#351914}
#confirm.purgeConfirm #accept:hover{background:#ffc7bb}
#viewer{background:#090f14;margin:0;padding:0;border:0;border-radius:0;width:100%;height:100%;max-width:100%;max-height:100%;overflow:hidden}
#viewer[open]{display:flex;flex-direction:column}
.viewerHead{padding:10px 18px;background:#101b23;border-bottom:1px solid var(--line);gap:7px}
#viewFile{color:#d0d9dc;font-size:13px;padding-left:18px;border-left:1px solid #384953}
#viewerBody{flex:1;min-height:0;min-width:0;display:flex}
#lightbox{min-width:0;position:relative;display:flex;flex-direction:column;flex:1;overflow:hidden}
#images{flex:1;min-height:0;display:flex;gap:6px;position:relative}
.stage{position:relative;flex:1;min-width:0;min-height:0;overflow:hidden;touch-action:none;user-select:none}
.stage img{position:absolute;inset:0;pointer-events:none}
#images.zoomed .stage{cursor:grab}
#images.zoomed .stage:active{cursor:grabbing}
#lightbox .arrow{position:absolute;top:43%;width:40px;height:40px;min-height:0;border-radius:50%;background:#101a24b3;color:#fff;border:1px solid #ffffff2b}
#viewPrev{left:12px}
#viewNext{right:12px}
#lightbox .arrow:disabled{opacity:.18}
.zoomBar{display:flex;align-items:center;justify-content:center;gap:4px;padding:8px 5px;flex-wrap:wrap}
.zoomBar button{min-height:30px;padding:4px 9px;font-size:12px}
#info{width:clamp(290px,26vw,380px);min-width:0;flex:none;overflow:auto;background:#111e26;border-left:1px solid var(--line);padding:20px 23px 36px;font-size:13px}
#info .row{gap:9px;flex-wrap:wrap}
#info p{font-size:12px;line-height:1.8;margin:8px 0;user-select:text}
#info .reason{color:#b5c6ce}
#info section+section{border-top:1px solid #2b3b46;margin-top:17px;padding-top:16px}
#info button{min-height:32px;font-size:12px}
#info dl{display:grid;grid-template-columns:auto minmax(0,1fr);gap:7px 12px;margin:0;font-size:12px}
#info dt{color:#93a9b5}
#info dd{margin:0;overflow-wrap:anywhere;user-select:text}
#stars{display:flex;margin:3px 0;align-items:center;gap:1px}
#stars button{padding:3px;min-width:0;border:none;background:transparent;color:#91a4ab}
#stars .rated,#stars button:hover{color:var(--gold)}
#note{display:block;margin:7px 0 8px;width:100%;min-height:72px;resize:vertical;font-size:13px;line-height:1.6;padding:8px;background:#0d171f}
#info .path{margin:8px 0;padding:9px 10px;background:#0e1820;border-radius:7px;overflow-wrap:anywhere;color:#9fb3be;font-size:12px;user-select:text}
.path b{display:block;font-weight:500;color:#d2e0e4}
#info .sectionButton{width:100%;justify-content:space-between;margin-top:8px}
#viewerCount{color:#a6bfca;white-space:nowrap;font-size:13px;margin-inline:4px 12px}
#quickBar{flex:none;display:grid;grid-template-columns:1fr minmax(360px,540px) 1fr;gap:18px;align-items:center;padding:13px 24px 15px;background:#101d25;border-top:1px solid #29404b}
.quickButtons{display:grid;grid-column:2;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.quickButtons button{--accent:var(--teal);height:46px;padding:0 10px;gap:9px;border-radius:10px;background:#172a34;border-color:#334a55;font-size:15px;font-weight:550}
.quickButtons [data-quick=me]{--accent:var(--gold)}
.quickButtons [data-quick=exclude]{--accent:#ffab98}
.quickButtons .icon{color:var(--accent);width:19px;height:19px}
.quickButtons button[aria-pressed=true],.quickButtons button:hover:not(:disabled){background:color-mix(in srgb,var(--accent) 13%,#101d25);border-color:var(--accent);color:var(--accent)}
.quickButtons button[aria-pressed=true]{box-shadow:inset 0 0 0 1px var(--accent)}
.quickButtons kbd{padding:1px 5px;line-height:16px;font:12px/16px 'Segoe UI',sans-serif;color:inherit;border:1px solid #c4dddf40;border-radius:5px;opacity:.75}
.autoStep{display:flex;justify-self:end;align-items:center;gap:8px;font-size:13px;color:#c2d1d7;cursor:pointer;white-space:nowrap}
.autoStep input{appearance:none;margin:0;width:34px;height:20px;background:#435761;border-radius:16px;padding:3px;cursor:pointer}
.autoStep input::before{content:'';display:block;width:14px;height:14px;border-radius:50%;background:#edf5f3;transition:transform .15s}
.autoStep input:checked{background:var(--teal)}
.autoStep input:checked::before{transform:translateX(14px);background:#102d31}
#quickResult{position:fixed;bottom:26px;left:50%;transform:translateX(-50%);z-index:105;display:flex;align-items:center;gap:12px;color:var(--white);background:#19313b;border:1px solid #46646e;border-radius:12px;padding:6px 10px 6px 17px;box-shadow:0 5px 26px #0005;max-width:96vw;font-size:14px}
#quickUndo{min-height:32px;padding:4px 12px;color:var(--gold);background:#12252c;border-color:#b79a6a77}
#viewer #quickResult{bottom:auto;top:68px}
#viewer #toast{bottom:86px}
@media(max-width:900px){
 #quickBar{grid-template-columns:minmax(0,1fr) auto;padding:10px 14px;gap:16px}
 .quickButtons{grid-column:1;gap:8px}
 .quickButtons button{font-size:14px;gap:7px;padding:0 4px;height:42px}
}
@media(max-width:610px){
 #quickBar{grid-template-columns:minmax(0,1fr);gap:9px}
 .autoStep{justify-self:center}
 .quickButtons button{gap:4px}
 #viewer #toast{bottom:110px}
}
#toast,#dragHint{position:fixed;z-index:100;color:var(--white);background:#1d333d;border:1px solid #47616a;border-radius:10px;box-shadow:0 12px 42px #03090d66;pointer-events:none}
#toast{bottom:28px;left:50%;transform:translateX(-50%);max-width:min(85vw,540px);padding:10px 18px;overflow-wrap:anywhere;font-size:13px}
#toast.bad{background:#3f2924;border-color:#765140;color:#ffc3a1}
#dragHint{inset:10px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:22px;border:2px dashed var(--teal);font-size:22px;background:#101f28ee}
#dragHint .icon{width:50px;height:50px;color:var(--teal)}
@keyframes pulse{50%{opacity:.35}}
@keyframes appear{from{opacity:.4;transform:translateY(3px)}}
@media(max-height:740px){
 #rail{padding-block:15px 8px}.brand{margin-bottom:14px}#import{min-height:36px;margin-bottom:6px}
 #nav button{min-height:34px;margin:0;padding-block:5px}
 #nav h3{padding-top:11px;padding-bottom:4px}
 header{height:54px}.viewHead{margin-top:16px}.context{margin-bottom:12px}
}
@media(max-width:1050px){
 :root{--rail:188px;--gutter:21px;--gap:9px}
 #searchBox kbd{display:none}
 #rail{padding-inline:11px}.brand{gap:7px}.brand strong{font-size:20px}
 h1{font-size:25px}.tools{gap:6px}.tools select{max-width:135px}
 .tools select{padding-inline:7px}
 #info{padding:16px 15px}
}
@media(max-width:850px){
 :root{--gutter:16px}.tools select{max-width:120px}
 #viewerBody{display:grid;grid-template-columns:minmax(0,1fr) auto}
 #info{width:260px}
}
@media(max-width:660px){
 .crumb,kbd{display:none}
 #rail{padding-inline:8px}header{gap:5px}
 #viewFile{display:none}
 .viewerHead{padding:8px;gap:4px}
 #viewerCount{font-size:12px;margin:0 2px}
 .viewerHead :is(.moveTrash,.restoreTrash,.purgeTrash){padding-inline:6px}
 #searchBox{width:min(192px,30vw)}
 #viewerBody{display:flex;flex-direction:column}
 #info{width:100%;height:39%;border:0;border-top:1px solid var(--line)}
 .tools{gap:4px}.tools select{max-width:112px}.tools #selectMode span{display:none}
 #batch{max-height:135px;overflow-y:auto}
 #scanAll{padding-inline:8px}
 .viewHead{margin-top:12px}
 #dropZone{padding:16px 10px}#dropZone .row{flex-wrap:wrap}
}
@media(max-width:490px){
 .viewerHead{flex-wrap:wrap}
 #movePhoto,#restoreRecent{order:2;flex:1 0 100%}
 #restorePhoto,#purgePhoto{order:2;flex:1 0 45%}
 #viewerCount{order:0}
 #fullscreen{display:none}
 #searchBox{width:0;flex:1 1 auto}
 #openTrash{gap:4px;padding-inline:6px}
 header>.spacer{display:none}
}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}


/* Batch imports report selection and original-copy coverage separately. */
#importCenter .importBody{padding-top:16px}
#importCenter .importBody>*{max-width:980px}
#importCenter .viewHead{color:var(--white)}
#job,.importBody #intakeResults{padding:16px 22px;margin-bottom:14px}
#job .row,#intakeResults .row{flex-wrap:wrap;gap:9px}
#job .stageNote{color:var(--teal);margin-top:6px}
#importCenter h3,#intakeResults h3{font:600 18px/1.5 var(--serif);letter-spacing:.045em}
#importCenter #dropZone{background:radial-gradient(ellipse at 50% 120%,#24454e73,transparent 76%),linear-gradient(130deg,#142931,#0f202c);border:1px dashed #557984;padding:26px 12px}
#dropZone h2{font:600 21px/1.5 var(--serif);color:var(--white);letter-spacing:.04em}
#dropZone #chooseFolder,#dropZone #chooseFiles{min-height:38px;padding-inline:19px}
#importCenter #dropZone .icon{margin:0}
#importCenter #dropZone>i .icon{margin-bottom:8px}
#importCenter #intakeResults{background:linear-gradient(120deg,#18323b,#13242f);border:1px solid #34555e}
#intakeResults .intakeLinks,#activeReceivers{display:flex;flex-wrap:wrap;gap:10px;margin:13px 0}
#importCenter #activeReceivers{margin:12px auto;color:var(--muted)}
#importCenter .coverage{color:var(--teal);font-size:14px}
#intakeResults .coverage .link{font-size:13px;padding:0 4px;min-height:23px}
#intakeResults .intakeNote{font-size:13px;margin-top:6px;color:var(--dim)}
#history{margin-top:16px}
#historyTable :is(td,th):last-child{width:24%}
#historyTable button.link{padding-inline:6px}
#historyTable button.link:last-child{color:var(--gold)}
#importReason{color:var(--gold)}
#backupCoverage{white-space:pre-line}
.storageActions{flex-wrap:wrap;row-gap:8px}
#gapDialog{width:min(580px,90vw);max-height:88vh;padding:22px}
#gapDialog>.row{justify-content:space-between;gap:10px}
#gapList{margin:15px 0;padding:0 4px 0 0;max-height:42vh;overflow:auto;list-style:none}
#gapList li{border-top:1px solid var(--line);padding:9px 0;display:flex;align-items:center;gap:16px;justify-content:space-between}
#gapList li span{overflow-wrap:anywhere;user-select:text}
#gapList li small{color:var(--warn);flex:none}
#gapSummary{margin-top:12px;color:var(--dim)}
@media(max-height:720px){#importCenter #dropZone{padding:15px 12px}#job,.importBody #intakeResults{padding:12px 16px}#dropZone p{margin-bottom:10px}}

/* Friends edition selection scope, pre-import options and portrait categories. */
.friendPeople>div{display:flex;align-items:center;gap:12px;color:#becbd0;padding:7px 13px}
body:not(.compact) #nav .friendPeople button{border-radius:7px;margin-left:21px;width:calc(100% - 21px);padding-left:11px;min-height:34px}
body:not(.compact) .friendPeople button .icon,body.compact .friendPeople>div{display:none}
body:not(.compact) .friendPeople button::before{content:"";width:4px;height:4px;background:currentColor;border-radius:50%;opacity:.75}
.friendHills{position:absolute;z-index:-1;width:min(40%,360px);height:auto;right:0;bottom:0;opacity:.84;pointer-events:none}
#friendWelcome{
 position:relative;isolation:isolate;overflow:hidden;display:flex;align-items:flex-start;gap:19px;padding:clamp(18px,3.3vw,40px);
 background:radial-gradient(ellipse at top right,#3c6b7033,transparent 65%),linear-gradient(120deg,#19353b,#122531);
 border-color:#36565c;margin-bottom:18px;
}
#friendWelcome h2{font:600 23px/1.5 var(--serif);letter-spacing:.05em;margin-bottom:9px}
#friendWelcome p{max-width:440px;color:#c8d6dc}
@media(max-width:1120px){.friendHills{width:32%}}
@media(max-width:945px){.friendHills{opacity:.25}}
#friendWelcome p.help{margin-top:6px;color:#9fb6bd}
#friendWelcome .row,#friendSettings .row{flex-wrap:wrap}
#friendWelcome .row{margin-top:22px}
#friendWelcome button{min-height:40px;padding-inline:18px}
.portraitSigil{display:grid;place-items:center;border-radius:50%;background:#e8c68d10;border:1px solid #e7c99157;color:var(--gold);width:51px;height:51px;flex:none}
.portraitSigil .icon{width:26px;height:26px}
#friendIntake{display:flex;align-items:center;gap:10px;color:var(--teal);margin-bottom:16px;font-size:13px}
#friendSummary{flex:1}
#friendAdjust{gap:3px}
#friendSpace{border:1px solid #e2ae743f;border-radius:9px;padding:10px 14px;margin-bottom:14px;background:#ffbc7112;color:var(--warn)}
#friendSettings{display:grid;gap:11px;padding-bottom:20px;margin-bottom:18px;border-bottom:1px solid var(--line)}
#friendSettings h3{font-size:16px}
#friendSettings>p:not(.help){font-size:13px;color:#c6d6dc}
#friendFeedback:empty{display:none}
#friendSettings button{justify-self:start}
#friendOptions{display:grid;gap:11px;padding:14px 16px;background:#192f37;border-radius:10px;border:1px solid #294650}
#friendOptions label{display:flex;align-items:center;gap:6px;cursor:pointer;font-size:13px}
#friendOptions label:has(:disabled){opacity:.5;cursor:default}
#friendOptions input{width:16px;height:16px;margin:0}
#friendArchive{padding:10px 13px;background:#463f3044;color:#e8c892;border-radius:8px}
.friendEdition .quickButtons{grid-template-columns:repeat(4,minmax(0,1fr));gap:8px}
.friendEdition .quickButtons button{gap:6px;padding-inline:4px}
.friendEdition [data-quick=group]{--accent:#a5c5ef}
@media(max-width:720px){
 .friendEdition .quickButtons kbd,.portraitSigil{display:none}
 .friendEdition .quickButtons button{font-size:13px;gap:4px}
}
````

</details>
