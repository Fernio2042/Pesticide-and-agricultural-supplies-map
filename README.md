[agri-map-supabase.html](https://github.com/user-attachments/files/36681159/agri-map-supabase.html)<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Agri-Supply Store Map</title>
<meta name="claude:search" content="A community-edited interactive map of agricultural supply and pesticide stores in Fiji. Anyone can drop a pin, name the store, add its address, phone and product list, and search for where a product is sold. Every edit is logged in a history. Similar to a mask-map style lookup tool.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<style>
:root{--bg:#f6f7f4;--panel:#fff;--text:#1d2a1f;--muted:#66736a;--line:#d9ded6;--accent:#2e7d32;--warn:#b3261e;--pin:#8a948c;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#151a16;--panel:#1e251f;--text:#e8eee9;--muted:#9aa89d;--line:#34403a;--accent:#66bb6a;--warn:#ff8a80;--pin:#6f7a72}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#151a16;--panel:#1e251f;--text:#e8eee9;--muted:#9aa89d;--line:#34403a;--accent:#66bb6a;--warn:#ff8a80;--pin:#6f7a72}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--text);font:15px/1.5 -apple-system,"Segoe UI",Roboto,sans-serif}
#app{display:flex;height:100%}
aside{width:370px;max-width:100%;background:var(--panel);border-right:1px solid var(--line);display:flex;flex-direction:column;min-height:0}
#map{flex:1;min-width:0;background:var(--bg);position:relative}
#map.placing{cursor:crosshair}
header{padding:12px 14px;border-bottom:1px solid var(--line)}
h1{font-size:17px;margin:0 0 8px}
input,textarea,button{font:inherit;color:inherit}
input,textarea{width:100%;box-sizing:border-box;padding:8px 10px;border:1px solid var(--line);border-radius:8px;background:var(--bg)}
textarea{min-height:90px;resize:vertical}
button{padding:7px 12px;border:1px solid var(--line);background:var(--panel);border-radius:8px;cursor:pointer}
button.primary{background:var(--accent);border-color:var(--accent);color:#fff}
button.danger{color:var(--warn)}
.row{display:flex;gap:8px;margin-top:8px}
#banner{display:none;margin-top:8px;padding:8px 10px;border-radius:8px;background:var(--accent);color:#fff;font-size:13px}
#banner button{margin-left:8px;padding:2px 8px;color:#fff;background:transparent;border-color:#fff}
#list{flex:1;overflow:auto;padding:8px 10px;min-height:0}
.card{border:1px solid var(--line);border-radius:10px;margin-bottom:8px;overflow:hidden}
.card.sel{border-color:var(--accent);box-shadow:0 0 0 1px var(--accent)}
.head{display:flex;align-items:center;gap:8px;padding:10px;cursor:pointer}
.head b{flex:1}.chev{transition:transform .15s;color:var(--muted)}.sel .chev{transform:rotate(90deg)}
.body{padding:0 10px 10px;border-top:1px solid var(--line)}
.muted{color:var(--muted);font-size:13px}
.field{margin-top:8px}.field span{display:block;font-size:12px;color:var(--muted)}
.tag{display:inline-block;margin:2px 4px 0 0;padding:1px 8px;border-radius:99px;background:var(--bg);border:1px solid var(--line);font-size:12px}
.tag.hit{background:var(--accent);border-color:var(--accent);color:#fff}
details{margin-top:10px;font-size:13px}summary{cursor:pointer;color:var(--muted)}
.log{margin:4px 0 0;padding-left:16px;color:var(--muted)}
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
   <h1>🌾 Agri-Supply Store Map</h1>
   <input id="q" type="search" placeholder="Search a product, e.g. glyphosate, urea">
   <div class="row"><button class="primary" id="add">+ Add store</button><button id="all">Show all</button></div>
   <div id="banner">Click the map to place the new store. <button id="stop">Cancel</button></div>
  </header>
  <div id="list"><p class="muted">Loading…</p></div>
  <div id="form">
   <b id="ftitle">New store</b>
   <label>Store name *</label><input id="fname">
   <label>Address</label><input id="faddr">
   <label>Phone / opening hours</label><input id="fphone">
   <div class="row"><div style="flex:1"><label>Latitude *</label><input id="flat" inputmode="decimal"></div><div style="flex:1"><label>Longitude *</label><input id="flng" inputmode="decimal"></div></div>
   <p class="muted" style="margin:4px 0 0">Click the map again to move the pin.</p>
   <label>Products (one per line, or comma-separated)</label><textarea id="fprod"></textarea>
   <label>Or upload a CSV / TXT list</label><input id="ffile" type="file" accept=".csv,.txt,text/csv,text/plain">
   <div class="row"><button class="primary" id="save">Save</button><button id="cancel">Cancel</button><button class="danger" id="del" style="margin-left:auto">Delete</button></div>
   <p id="ferr" class="muted" style="color:var(--warn)"></p>
  </div>
  <div id="note">Data is maintained by everyone and every edit is logged. Please call the store to confirm stock before you go.</div>
 </aside>
 <div id="map"><div class="zoom"><button id="zi">+</button><button id="zo">−</button></div></div>
</div>
<script>
const $=id=>document.getElementById(id);
const SUPABASE_URL='https://lceumaaqmnwybnzvzmjt.supabase.co';
const SUPABASE_KEY='sb_publishable_BR-7iay8hmNI7kzQgQOrjA_7gz1Mki5';
let stores=[],sel=null,editing=null,placing=false,db=null,markers=[],fitted=false,delArmed=false,tileFail=false,temp=null;
const map=L.map('map',{zoomControl:false}).setView([-17.75,178.0],8);
const tiles=L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'© OpenStreetMap'}).addTo(map);
tiles.on('tileerror',()=>{if(!tileFail){tileFail=true;$('note').textContent='The base map could not be loaded. Check your internet connection; pins and coordinates still work.'}});
$('zi').onclick=()=>map.zoomIn();$('zo').onclick=()=>map.zoomOut();
const icon=c=>L.divIcon({className:'',html:'<div class="'+c+'"></div>',iconSize:[18,18],iconAnchor:[9,18]});
function showTemp(){const la=parseFloat($('flat').value),ln=parseFloat($('flng').value);if(temp){map.removeLayer(temp);temp=null}if(isFinite(la)&&isFinite(ln))temp=L.marker([la,ln],{icon:icon('pin sel')}).addTo(map)}
map.on('click',e=>{
 const la=e.latlng.lat.toFixed(6),ln=e.latlng.lng.toFixed(6);
 if(placing){setPlacing(false);openForm(null,{lat:la,lng:ln})}
 else if(editing){$('flat').value=la;$('flng').value=ln;showTemp()}});
function setPlacing(v){placing=v;$('map').classList.toggle('placing',v);$('banner').style.display=v?'block':'none'}
const parseProducts=t=>[...new Set(t.split(/[\n,，、;；\t]+/).map(s=>s.trim()).filter(Boolean))];
const kw=()=>$('q').value.trim().toLowerCase();
const hits=s=>{const k=kw();return k?(s.products||[]).filter(p=>p.toLowerCase().includes(k)):[]};
const visible=()=>{const k=kw();return k?stores.filter(s=>hits(s).length||(s.name||'').toLowerCase().includes(k)):stores};
function el(t,c,x){const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e}
function field(label,val){const f=el('div','field');f.append(el('span',null,label),el('div',null,val));return f}
function render(){
 const vs=visible(),k=kw(),list=$('list');list.textContent='';
 if(!vs.length)list.append(el('p','muted',stores.length?'No matching stores.':'No stores yet. Click “+ Add store”, then tap the map to place one.'));
 vs.forEach(s=>{
  const open=s.id===sel,c=el('div','card'+(open?' sel':''));c.dataset.id=s.id;
  const h=el('div','head');h.append(el('span','chev','▶'),el('b',null,s.name));
  if(k&&hits(s).length)h.append(el('span','tag hit',hits(s).length+' match'));
  h.onclick=()=>{sel=open?null:s.id;render();if(!open)map.setView([s.lat,s.lng],Math.max(map.getZoom(),14))};
  c.append(h);
  if(open){
   const b=el('div','body');
   b.append(field('Address',s.address||'Not provided'),field('Phone / hours',s.phone||'Not provided'));
   const pf=el('div','field');pf.append(el('span',null,'Products ('+(s.products||[]).length+')'));
   (s.products||[]).forEach(p=>pf.append(el('span','tag'+(k&&p.toLowerCase().includes(k)?' hit':''),p)));
   if(!(s.products||[]).length)pf.append(el('div',null,'No products listed yet'));
   b.append(pf);
   const eb=el('button',null,'Edit');eb.style.marginTop='10px';eb.onclick=()=>openForm(s);b.append(eb);
   const hist=s.history||[];
   if(hist.length){const d=document.createElement('details');d.append(el('summary',null,'Edit history ('+hist.length+')'));
    const ul=el('ul','log');hist.slice(0,15).forEach(r=>ul.append(el('li',null,new Date(r.t).toLocaleString()+' — '+r.a+(r.d?': '+r.d:''))));d.append(ul);b.append(d)}
   c.append(b)}
  list.append(c)});
 markers.forEach(m=>map.removeLayer(m));markers=[];
 vs.forEach(s=>{const m=L.marker([s.lat,s.lng],{icon:icon('pin'+(k?' hit':'')+(s.id===sel?' sel':''))}).addTo(map);
  m.on('click',()=>{if(placing||editing)return;sel=s.id;render();const e=document.querySelector('.card.sel');e&&e.scrollIntoView({block:'nearest'})});markers.push(m)});
 if(k&&vs.length)map.fitBounds(L.latLngBounds(vs.map(s=>[s.lat,s.lng])),{maxZoom:15,padding:[40,40]});
}
function openForm(s,ll){
 editing=s||{};delArmed=false;$('del').textContent='Delete';$('ferr').textContent='';
 $('ftitle').textContent=s?'Edit store':'New store';
 $('fname').value=s?.name||'';$('faddr').value=s?.address||'';$('fphone').value=s?.phone||'';
 $('flat').value=s?s.lat:(ll?.lat??'');$('flng').value=s?s.lng:(ll?.lng??'');
 $('fprod').value=(s?.products||[]).join('\n');$('ffile').value='';
 $('del').style.display=s?'':'none';$('list').style.display='none';$('form').style.display='block';showTemp();$('fname').focus()}
function closeForm(){editing=null;if(temp){map.removeLayer(temp);temp=null}$('form').style.display='none';$('list').style.display='';render()}
$('add').onclick=()=>{if(editing)return;setPlacing(true)};$('stop').onclick=()=>setPlacing(false);$('cancel').onclick=closeForm;
$('q').oninput=render;
$('all').onclick=()=>{$('q').value='';sel=null;render();if(stores.length)map.fitBounds(L.latLngBounds(stores.map(s=>[s.lat,s.lng])),{maxZoom:14,padding:[40,40]})};
$('flat').oninput=$('flng').oninput=showTemp;
$('ffile').onchange=async e=>{const f=e.target.files[0];if(!f)return;const t=await f.text();$('fprod').value=[...new Set([...parseProducts($('fprod').value),...parseProducts(t)])].join('\n')};
function describe(o,n){
 const ch=[];
 if(o.name!==n.name)ch.push('name');if((o.address||'')!==n.address)ch.push('address');if((o.phone||'')!==n.phone)ch.push('phone');
 if(o.lat!==n.lat||o.lng!==n.lng)ch.push('location');
 const op=o.products||[],a=n.products.filter(p=>!op.includes(p)).length,r=op.filter(p=>!n.products.includes(p)).length;
 if(a)ch.push('+'+a+' product'+(a>1?'s':''));if(r)ch.push('−'+r+' product'+(r>1?'s':''));
 return ch.length?'changed '+ch.join(', '):'no changes'}
$('save').onclick=async()=>{
 const name=$('fname').value.trim(),lat=parseFloat($('flat').value),lng=parseFloat($('flng').value);
 if(!name||!isFinite(lat)||!isFinite(lng)||Math.abs(lat)>90||Math.abs(lng)>180){$('ferr').textContent='Please enter a store name and valid coordinates.';return}
 if(!db){$('ferr').textContent='Not connected to the shared database.';return}
 const data={name,address:$('faddr').value.trim(),phone:$('fphone').value.trim(),lat,lng,products:parseProducts($('fprod').value)};
 const isNew=!editing.id;
 data.history=[{t:Date.now(),a:isNew?'Created':'Edited',d:isNew?'new store with '+data.products.length+' product(s)':describe(editing,data)},...(editing.history||[])].slice(0,30);
 data.updated=new Date().toISOString();
 try{
  if(isNew){const {data:r,error}=await db.from('stores').insert(data).select().single();if(error)throw error;sel=r.id}
  else{const {error}=await db.from('stores').update(data).eq('id',editing.id);if(error)throw error}
  await load();closeForm()}
 catch(err){$('ferr').textContent='Could not save: '+(err&&err.message||'unknown error')}};
$('del').onclick=async()=>{
 if(!delArmed){delArmed=true;$('del').textContent='Click again to confirm';return}
 try{const {error}=await db.from('stores').delete().eq('id',editing.id);if(error)throw error;sel=null;await load();closeForm()}
 catch(err){$('ferr').textContent='Could not delete: '+(err&&err.message||'')}};
async function load(){
 const {data,error}=await db.from('stores').select('*').order('created_at');
 if(error){if(!stores.length){$('list').textContent='';$('list').append(el('p','muted','Failed to load: '+error.message))}return}
 stores=data.filter(s=>isFinite(s.lat)&&isFinite(s.lng));
 if(!editing)render();
 if(!fitted&&stores.length){fitted=true;map.fitBounds(L.latLngBounds(stores.map(s=>[s.lat,s.lng])),{maxZoom:14,padding:[40,40]})}}
(async()=>{
 if(SUPABASE_URL.startsWith('PASTE')||!window.supabase){$('list').textContent='';$('list').append(el('p','muted','Setup needed: open this file and fill in SUPABASE_URL and SUPABASE_KEY near the top of the script.'));return}
 db=window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
 await load();
 setInterval(()=>{if(!editing&&!placing)load()},20000);
})();
</script>
</body>
</html>
