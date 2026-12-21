[農資商店地圖.html](https://github.com/user-attachments/files/36676571/default.html)
# Pesticide-and-agricultural-supplies-map<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<title>農資商店地圖</title>
<meta name="claude:search" content="共同編輯的農藥與農業資材商店互動地圖。可新增商店、上傳商品清單（CSV或文字），並依商品名稱搜尋哪裡買得到。類似口罩地圖的查詢工具。">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.js"></script>
<style>
:root{--bg:#f6f7f4;--panel:#fff;--text:#1d2a1f;--muted:#66736a;--line:#d9ded6;--accent:#2e7d32;--warn:#b3261e;--pin:#8a948c;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#151a16;--panel:#1e251f;--text:#e8eee9;--muted:#9aa89d;--line:#34403a;--accent:#66bb6a;--warn:#ff8a80;--pin:#6f7a72}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#151a16;--panel:#1e251f;--text:#e8eee9;--muted:#9aa89d;--line:#34403a;--accent:#66bb6a;--warn:#ff8a80;--pin:#6f7a72}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--text);font:15px/1.5 -apple-system,"Noto Sans TC","PingFang TC","Microsoft JhengHei",sans-serif}
#app{display:flex;height:100%}
aside{width:360px;max-width:100%;background:var(--panel);border-right:1px solid var(--line);display:flex;flex-direction:column;min-height:0}
#map{flex:1;min-width:0;background:var(--bg)}
header{padding:12px 14px;border-bottom:1px solid var(--line)}
h1{font-size:17px;margin:0 0 8px}
input,textarea,button{font:inherit;color:inherit}
input,textarea{width:100%;box-sizing:border-box;padding:8px 10px;border:1px solid var(--line);border-radius:8px;background:var(--bg)}
textarea{min-height:90px;resize:vertical}
button{padding:7px 12px;border:1px solid var(--line);background:var(--panel);border-radius:8px;cursor:pointer}
button.primary{background:var(--accent);border-color:var(--accent);color:#fff}
button.danger{color:var(--warn)}
.row{display:flex;gap:8px;margin-top:8px}
#list{flex:1;overflow:auto;padding:8px 10px;min-height:0}
.card{border:1px solid var(--line);border-radius:10px;padding:10px;margin-bottom:8px;cursor:pointer}
.card.sel{border-color:var(--accent);box-shadow:0 0 0 1px var(--accent)}
.card b{display:block}.muted{color:var(--muted);font-size:13px}
.tag{display:inline-block;margin:2px 4px 0 0;padding:1px 8px;border-radius:99px;background:var(--bg);border:1px solid var(--line);font-size:12px}
.tag.hit{background:var(--accent);border-color:var(--accent);color:#fff}
label{display:block;margin-top:8px;font-size:13px;color:var(--muted)}
#form{padding:12px 14px;overflow:auto;display:none;flex:1;min-height:0}
#note{padding:6px 14px;font-size:12px;color:var(--muted);border-top:1px solid var(--line)}
.pin{width:18px;height:18px;border-radius:50% 50% 50% 0;transform:rotate(-45deg);background:var(--pin);border:2px solid #fff;box-shadow:0 1px 4px rgba(0,0,0,.4)}
.pin.hit{background:var(--accent)}.pin.sel{outline:3px solid #ffb300}
.zoom{position:absolute;right:10px;top:10px;z-index:1000;display:flex;flex-direction:column;gap:4px}
.zoom button{width:34px;height:34px;padding:0;font-size:18px}
.leaflet-pane,.leaflet-tile,.leaflet-marker-icon,.leaflet-tile-container,.leaflet-pane>svg,.leaflet-layer{position:absolute;left:0;top:0}
.leaflet-container{overflow:hidden;position:relative;touch-action:none}
.leaflet-tile{visibility:hidden;user-select:none}.leaflet-tile-loaded{visibility:inherit}
.leaflet-zoom-animated{transform-origin:0 0}
.leaflet-pane{z-index:400}.leaflet-tile-pane{z-index:200}.leaflet-marker-pane{z-index:600}
.leaflet-div-icon{background:none;border:0}
@media (max-width:720px){#app{flex-direction:column-reverse}aside{width:100%;height:55%;border-right:0;border-top:1px solid var(--line)}#map{height:45%;flex:none}}
</style>
</head>
<body>
<div id="app">
 <aside>
  <header>
   <h1>🌾 農資商店地圖</h1>
   <input id="q" type="search" placeholder="搜尋商品，例如：貝芬替、尿素、除草劑">
   <div class="row"><button class="primary" id="add">＋ 新增商店</button><button id="all">顯示全部</button></div>
  </header>
  <div id="list"><p class="muted">載入中…</p></div>
  <div id="form">
   <b id="ftitle">新增商店</b>
   <label>商店名稱 *</label><input id="fname">
   <label>地址</label><input id="faddr">
   <label>電話 / 營業時間</label><input id="fphone">
   <div class="row"><div style="flex:1"><label>緯度 *</label><input id="flat" inputmode="decimal"></div><div style="flex:1"><label>經度 *</label><input id="flng" inputmode="decimal"></div></div>
   <p class="muted" style="margin:4px 0 0">可直接在地圖上點一下自動填入座標。</p>
   <label>商品清單（每行一項，或用逗號分隔）</label><textarea id="fprod"></textarea>
   <label>或上傳 CSV / TXT 清單</label><input id="ffile" type="file" accept=".csv,.txt,text/csv,text/plain">
   <div class="row"><button class="primary" id="save">儲存</button><button id="cancel">取消</button><button class="danger" id="del" style="margin-left:auto">刪除</button></div>
   <p id="ferr" class="muted" style="color:var(--warn)"></p>
  </div>
  <div id="note">資料由所有使用者共同維護，購買前請先電話確認庫存與販售資格。</div>
 </aside>
 <div id="map"><div class="zoom"><button id="zi">+</button><button id="zo">−</button></div></div>
</div>
<script>
const $=id=>document.getElementById(id);
let stores=[],sel=null,editing=null,db=null,markers=[],fitted=false,delArmed=false,tileFail=false;
const map=L.map('map',{zoomControl:false}).setView([23.7,121],7);
const tiles=L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'© OpenStreetMap'}).addTo(map);
tiles.on('tileerror',()=>{if(!tileFail){tileFail=true;$('note').textContent='底圖無法載入（此環境限制外部圖磚），標記與座標功能仍可使用。'}});
$('zi').onclick=()=>map.zoomIn();$('zo').onclick=()=>map.zoomOut();
let temp=null;
map.on('click',e=>{if(!editing)return;$('flat').value=e.latlng.lat.toFixed(6);$('flng').value=e.latlng.lng.toFixed(6);showTemp()});
function showTemp(){const la=parseFloat($('flat').value),ln=parseFloat($('flng').value);if(temp){map.removeLayer(temp);temp=null}if(isFinite(la)&&isFinite(ln))temp=L.marker([la,ln],{icon:L.divIcon({className:'',html:'<div class="pin sel"></div>',iconSize:[18,18],iconAnchor:[9,18]})}).addTo(map)}
const parseProducts=t=>[...new Set(t.split(/[\n,，、;；\t]+/).map(s=>s.trim()).filter(Boolean))];
const kw=()=>$('q').value.trim().toLowerCase();
const hits=s=>{const k=kw();return k?(s.products||[]).filter(p=>p.toLowerCase().includes(k)):[]};
function visible(){const k=kw();return k?stores.filter(s=>hits(s).length||(s.name||'').toLowerCase().includes(k)):stores}
function render(){
 const vs=visible(),k=kw(),list=$('list');list.textContent='';
 if(!vs.length){const p=document.createElement('p');p.className='muted';p.textContent=stores.length?'沒有符合的商店。':'還沒有商店資料，點「新增商店」開始建立吧！';list.append(p)}
 vs.forEach(s=>{
  const c=document.createElement('div');c.className='card'+(s.id===sel?' sel':'');
  const b=document.createElement('b');b.textContent=s.name;c.append(b);
  const m=document.createElement('div');m.className='muted';m.textContent=[s.address,s.phone].filter(Boolean).join('　');c.append(m);
  const h=hits(s);const show=k?h:(s.products||[]).slice(0,6);
  show.forEach(p=>{const t=document.createElement('span');t.className='tag'+(k?' hit':'');t.textContent=p;c.append(t)});
  if(!k&&(s.products||[]).length>6){const t=document.createElement('span');t.className='muted';t.textContent='…共 '+s.products.length+' 項';c.append(t)}
  const e=document.createElement('button');e.textContent='編輯';e.style.cssText='margin-top:6px;display:block';e.onclick=ev=>{ev.stopPropagation();openForm(s)};c.append(e);
  c.onclick=()=>{sel=s.id;map.setView([s.lat,s.lng],Math.max(map.getZoom(),14));render()};
  list.append(c)});
 markers.forEach(m=>map.removeLayer(m));markers=[];
 vs.forEach(s=>{const cls='pin'+(k?' hit':'')+(s.id===sel?' sel':'');
  const m=L.marker([s.lat,s.lng],{icon:L.divIcon({className:'',html:'<div class="'+cls+'"></div>',iconSize:[18,18],iconAnchor:[9,18]})}).addTo(map);
  m.on('click',()=>{sel=s.id;render();const el=[...document.querySelectorAll('.card.sel')][0];el&&el.scrollIntoView({block:'nearest'})});markers.push(m)});
 if(k&&vs.length){map.fitBounds(L.latLngBounds(vs.map(s=>[s.lat,s.lng])),{maxZoom:15,padding:[40,40]})}
}
function openForm(s){
 editing=s||{};delArmed=false;$('del').textContent='刪除';$('ferr').textContent='';
 $('ftitle').textContent=s?'編輯商店':'新增商店';
 $('fname').value=s?.name||'';$('faddr').value=s?.address||'';$('fphone').value=s?.phone||'';
 $('flat').value=s?.lat??'';$('flng').value=s?.lng??'';$('fprod').value=(s?.products||[]).join('\n');$('ffile').value='';
 $('del').style.display=s?'':'none';$('list').style.display='none';$('form').style.display='block';showTemp()}
function closeForm(){editing=null;if(temp){map.removeLayer(temp);temp=null}$('form').style.display='none';$('list').style.display='';render()}
$('add').onclick=()=>openForm(null);$('cancel').onclick=closeForm;
$('q').oninput=render;$('all').onclick=()=>{$('q').value='';sel=null;render();if(stores.length)map.fitBounds(L.latLngBounds(stores.map(s=>[s.lat,s.lng])),{maxZoom:14,padding:[40,40]})};
$('flat').oninput=$('flng').oninput=showTemp;
$('ffile').onchange=async e=>{const f=e.target.files[0];if(!f)return;const t=await f.text();const cur=parseProducts($('fprod').value);$('fprod').value=[...new Set([...cur,...parseProducts(t)])].join('\n')};
$('save').onclick=async()=>{
 const name=$('fname').value.trim(),lat=parseFloat($('flat').value),lng=parseFloat($('flng').value);
 if(!name||!isFinite(lat)||!isFinite(lng)||Math.abs(lat)>90||Math.abs(lng)>180){$('ferr').textContent='請填寫商店名稱與正確的經緯度。';return}
 if(!db){$('ferr').textContent='目前無法連線到共享資料庫。';return}
 const data={name,address:$('faddr').value.trim(),phone:$('fphone').value.trim(),lat,lng,products:parseProducts($('fprod').value),updated:Date.now()};
 try{if(editing.id)await db.doc('stores/'+editing.id).set(data);else{const r=await db.collection('stores').add(data);sel=r.id}closeForm()}
 catch(err){$('ferr').textContent='儲存失敗：'+(err&&err.message||'沒有編輯權限？請向擁有者要求「協作者」權限。')}};
$('del').onclick=async()=>{
 if(!delArmed){delArmed=true;$('del').textContent='再按一次確認刪除';return}
 try{await db.doc('stores/'+editing.id).delete();sel=null;closeForm()}catch(err){$('ferr').textContent='刪除失敗：'+(err&&err.message||'')}};
(async()=>{
 const timer=setTimeout(()=>{if(!db)$('list').firstChild.textContent='連線逾時，無法載入共享資料。'},10000);
 try{db=window.claude?await claude.use('db'):null}catch(e){db=null}
 clearTimeout(timer);
 if(!db){$('list').textContent='';const p=document.createElement('p');p.className='muted';p.textContent='無法連線到共享資料庫，請登入後重新開啟。';$('list').append(p);return}
 db.collection('stores').onSnapshot(snap=>{
  stores=snap.docs.map(d=>({id:d.id,...d.data()})).filter(s=>isFinite(s.lat)&&isFinite(s.lng));
  if(!editing)render();
  if(!fitted&&stores.length){fitted=true;map.fitBounds(L.latLngBounds(stores.map(s=>[s.lat,s.lng])),{maxZoom:14,padding:[40,40]})}
 },err=>{$('list').textContent='載入失敗：'+(err&&err.message||'')});
})();
</script>
</body>
</html>
