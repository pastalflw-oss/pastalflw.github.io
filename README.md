<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=no">
<title>Gestion</title>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;-webkit-touch-callout:none;-webkit-user-select:none;user-select:none}
:root{
--bg:#f2f2f7;--card:#fff;--text:#1c1c1e;--secondary:#8e8e93;--separator:#c6c6c8;
--blue:#007aff;--green:#34c759;--orange:#ff9500;--purple:#af52de;--red:#ff3b30;--pink:#ff2d55;--teal:#5ac8fa;
--radius:12px;--radius-lg:16px;--shadow:0 1px 3px rgba(0,0,0,.08);
--sat:env(safe-area-inset-top,0px);--sab:env(safe-area-inset-bottom,0px);
}
html,body{height:100%;overflow:hidden}
body{
font-family:-apple-system,BlinkMacSystemFont,'Helvetica Neue',Arial,sans-serif;
background:var(--bg);color:var(--text);font-size:15px;line-height:1.4;
-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;
-webkit-tap-highlight-color:transparent;-webkit-text-size-adjust:100%;
height:100vh;height:100dvh;overflow:hidden;display:flex;flex-direction:column;
}
#app{display:flex;flex-direction:column;flex:1;min-height:0;max-width:800px;margin:0 auto;width:100%;overflow:hidden;position:relative}
header{background:var(--card);padding-top:calc(12px + var(--sat));padding-right:16px;padding-left:16px;padding-bottom:0;border-bottom:1px solid var(--separator);flex-shrink:0}
.header-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
.header-top h1{font-size:22px;font-weight:700;letter-spacing:-.3px}
.header-actions{display:flex;gap:6px}
.header-actions button{
background:none;border:none;font-size:12px;padding:6px 10px;border-radius:8px;
color:var(--blue);font-weight:600;cursor:pointer;
}
.header-actions button:active{opacity:.6}
#tabBar{
display:flex;gap:4px;overflow-x:auto;padding-bottom:8px;scrollbar-width:none;
-webkit-overflow-scrolling:touch;scroll-snap-type:x mandatory;
}
#tabBar::-webkit-scrollbar{display:none}
.tab{
flex-shrink:0;scroll-snap-align:start;padding:7px 14px;border-radius:20px;
font-size:13px;font-weight:500;border:none;cursor:pointer;background:transparent;
color:var(--secondary);transition:all .2s;white-space:nowrap;
}
.tab:active{opacity:.7}
.tab.active{background:var(--blue);color:#fff;font-weight:600}
#content{flex:1;overflow-y:auto;overflow-x:hidden;padding:16px;padding-bottom:calc(16px + var(--sab));-webkit-overflow-scrolling:touch}
.section{display:none}.section.active{display:block}
.card{background:var(--card);border-radius:var(--radius);padding:16px;margin-bottom:12px;box-shadow:var(--shadow)}
.card h2{font-size:17px;font-weight:600;margin-bottom:12px}
.card h3{font-size:15px;font-weight:600;margin-bottom:8px;color:var(--secondary)}
.form-group{margin-bottom:12px}
.form-group label{display:block;font-size:13px;font-weight:500;color:var(--secondary);margin-bottom:4px}
.form-group input,.form-group select,.form-group textarea{
width:100%;padding:10px 12px;border:1px solid var(--separator);border-radius:10px;
font-size:15px;font-family:inherit;background:var(--card);color:var(--text);
-webkit-appearance:none;appearance:none;box-shadow:none;
-webkit-user-select:text;user-select:text;
}
.form-group textarea{resize:vertical;min-height:60px;-webkit-user-select:text;user-select:text}
.form-group input:focus,.form-group select:focus{outline:none;border-color:var(--blue)}
.form-group select{background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%238e8e93' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 12px center;padding-right:32px}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.form-row-3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px}
.btn{
display:inline-flex;align-items:center;justify-content:center;padding:10px 20px;
border-radius:10px;border:none;font-size:15px;font-weight:600;cursor:pointer;
transition:opacity .15s;min-height:44px;
}
.btn:active{opacity:.7}
.btn-block{width:100%}
.btn-sm{padding:6px 12px;font-size:13px;min-height:32px}
.btn-blue{background:var(--blue);color:#fff}
.btn-green{background:var(--green);color:#fff}
.btn-red{background:var(--red);color:#fff}
.btn-orange{background:var(--orange);color:#fff}
.btn-purple{background:var(--purple);color:#fff}
.btn-gray{background:var(--secondary);color:#fff}
.btn-outline{background:transparent;border:1.5px solid var(--blue);color:var(--blue)}
.btn-outline-red{background:transparent;border:1.5px solid var(--red);color:var(--red)}
.table-wrap{overflow-x:auto;-webkit-overflow-scrolling:touch}
table{width:100%;border-collapse:collapse;font-size:14px}
th,td{padding:8px 6px;text-align:left;border-bottom:1px solid var(--separator);white-space:nowrap}
th{font-size:12px;font-weight:600;color:var(--secondary);text-transform:uppercase;letter-spacing:.5px}
.empty-state{padding:30px 20px;text-align:center;color:var(--secondary);font-size:14px}
.summary-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.summary-card{padding:14px;border-radius:var(--radius);color:#fff;text-align:center}
.summary-card .label{font-size:11px;opacity:.9;text-transform:uppercase;letter-spacing:.5px;margin-bottom:4px}
.summary-card .value{font-size:22px;font-weight:700}
.summary-card .sub{font-size:11px;opacity:.8;margin-top:2px}
.bg-blue{background:linear-gradient(135deg,#007aff,#00a2ff)}
.bg-green{background:linear-gradient(135deg,#34c759,#30d158)}
.bg-orange{background:linear-gradient(135deg,#ff9500,#ff9f0a)}
.bg-red{background:linear-gradient(135deg,#ff3b30,#ff453a)}
.bg-purple{background:linear-gradient(135deg,#af52de,#bf5af2)}
.bg-pink{background:linear-gradient(135deg,#ff2d55,#ff375f)}
.bg-teal{background:linear-gradient(135deg,#5ac8fa,#64d2ff)}
.modal-overlay{
display:none;position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:100;
align-items:flex-end;justify-content:center;
}
.modal-overlay.show{display:flex}
.modal{
background:var(--card);border-radius:var(--radius-lg) var(--radius-lg) 0 0;width:100%;
max-width:500px;max-height:85dvh;overflow-y:auto;
padding:20px calc(16px + var(--sab)) calc(24px + var(--sab));animation:slideUp .3s ease;
}
.modal-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.modal-header h2{font-size:20px;font-weight:700}
.modal-close{background:none;border:none;font-size:24px;color:var(--secondary);cursor:pointer;padding:4px 8px}
@keyframes slideUp{from{transform:translateY(100%)}to{transform:translateY(0)}}
.toast{
position:fixed;bottom:calc(80px + var(--sab));left:50%;transform:translateX(-50%);z-index:200;
padding:10px 20px;border-radius:12px;font-size:14px;font-weight:500;color:#fff;
opacity:0;transition:opacity .3s;pointer-events:none;white-space:nowrap;max-width:90%;
}
.toast.show{opacity:1}
.toast.success{background:var(--green)}
.toast.error{background:var(--red)}
.toast.info{background:var(--blue)}
.item-row{display:flex;gap:8px;align-items:center;margin-bottom:8px}
.item-row input{flex:1;padding:8px 10px;border:1px solid var(--separator);border-radius:8px;font-size:14px;-webkit-user-select:text;user-select:text}
.item-row input:focus{outline:none;border-color:var(--blue)}
.item-row .item-total{font-weight:600;font-size:14px;min-width:60px;text-align:right}
.item-row .btn{flex-shrink:0}
.detail-row{display:flex;justify-content:space-between;padding:6px 0;font-size:14px}
.detail-row+.detail-row{border-top:1px solid var(--separator)}
.detail-label{color:var(--secondary)}
.detail-value{font-weight:600}
.badge{
display:inline-block;padding:2px 8px;border-radius:10px;font-size:11px;font-weight:600;
}
.badge-blue{background:#e8f0fe;color:var(--blue)}
.badge-green{background:#e8f8ee;color:var(--green)}
.badge-red{background:#fde8e8;color:var(--red)}
.badge-orange{background:#fef0e0;color:var(--orange)}
.badge-purple{background:#f0e8f8;color:var(--purple)}
@media(min-width:600px){
#content{padding:24px;padding-bottom:calc(24px + var(--sab))}
.modal-overlay{align-items:center}
.modal{border-radius:var(--radius-lg);max-height:80dvh}
.summary-grid{grid-template-columns:1fr 1fr 1fr}
}
@media(min-width:900px){
.summary-grid{grid-template-columns:1fr 1fr 1fr 1fr}
}
@media(max-width:420px){
.header-top h1{font-size:18px}
.tab{padding:6px 10px;font-size:12px}
.summary-grid{grid-template-columns:1fr 1fr}
.form-row{grid-template-columns:1fr}
.form-row-3{grid-template-columns:1fr}
.summary-card .value{font-size:18px}
}
@media screen and (max-width:375px){
.modal{padding-left:12px;padding-right:12px}
}
</style>
</head>
<body>
<div id="app">
<header>
<div class="header-top">
<h1>Gestion</h1>
<div class="header-actions">
<button onclick="exportData()" title="Exporter">📤</button>
<button onclick="document.getElementById('importInput').click()" title="Importer">📥</button>
<button onclick="resetData()" title="Réinitialiser" style="color:var(--red)">🔄</button>
</div>
</div>
<div id="tabBar"></div>
</header>
<div id="content"></div>
<div id="loading" style="position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);color:var(--secondary);font-size:14px;text-align:center;z-index:1">Chargement...</div>
</div>
<div id="modal" class="modal-overlay" onclick="if(event.target===this)closeModal()"><div id="modalContent" class="modal"></div></div>
<div id="toast" class="toast"></div>
<input type="file" id="importInput" accept=".json" style="display:none" onchange="importData(event)">
<script>
// ============================================================
// App State
// ============================================================
const KEY='gestionData';let app=null;let currentTab='dashboard';

function defaultData(){return{
nextId:1,stock:[],sales:[],orders:[],expenses:[]
}}

// ============================================================
// Storage
// ============================================================
function loadData(){
try{const d=localStorage.getItem(KEY);if(d){app=JSON.parse(d);
['stock','sales','orders','expenses'].forEach(k=>{if(!app[k])app[k]=[]});
if(!app.nextId)app.nextId=1;}else app=defaultData();
}catch(e){console.warn('localStorage error:',e);app=defaultData()}}

function saveData(){
try{localStorage.setItem(KEY,JSON.stringify(app))}
catch(e){showToast('Erreur de sauvegarde localStorage','error')}}

// ============================================================
// Utilities
// ============================================================
function genId(){return app.nextId++}
function fmt(n){return Number(n).toLocaleString('fr-FR',{minimumFractionDigits:0,maximumFractionDigits:2})}
function today(){const d=new Date();return d.toISOString().split('T')[0]}
function esc(s){const div=document.createElement('div');div.appendChild(document.createTextNode(s));return div.innerHTML}
function sf(v){return v||0}
function sum(arr,fn){return arr.reduce((t,i)=>t+sf(fn(i)),0)}
const expandedGroups=new Set();
const isIOS=/iPad|iPhone|iPod/.test(navigator.userAgent)||(navigator.platform==='MacIntel'&&navigator.maxTouchPoints>1);
if(isIOS){document.documentElement.classList.add('ios')}

// iOS keyboard handling: scroll active input into view
if(isIOS&&window.visualViewport){
let focusedEl=null;
document.addEventListener('focusin',e=>{if(e.target.matches('input,textarea,select'))focusedEl=e.target});
document.addEventListener('focusout',()=>{focusedEl=null});
let prevViewport=window.visualViewport.height;
window.visualViewport.addEventListener('resize',()=>{
const vh=window.visualViewport.height;
const diff=prevViewport-vh;
prevViewport=vh;
if(diff>80&&focusedEl){
setTimeout(()=>{
const modal=document.getElementById('modal');
if(modal.classList.contains('show')){
const rect=focusedEl.getBoundingClientRect();
const modalContent=document.getElementById('modalContent');
if(rect.bottom>vh-20)modalContent.scrollTop+=rect.bottom-vh+30;
} else {
focusedEl.scrollIntoView({behavior:'smooth',block:'center'});
}
},300);
}
});
}

// ============================================================
// Derived Data
// ============================================================
function getReceivables(){
return app.sales.filter(s=>s.isCredit&&sf(s.total)>sf(s.paidAmount))
}
function getReceivablesGrouped(){
const r=getReceivables(),g={};
r.forEach(s=>{
const n=s.firstName||'Inconnu';
if(!g[n])g[n]={name:n,sales:[],total:0,count:0};
g[n].sales.push(s);g[n].total+=sf(s.total)-sf(s.paidAmount);g[n].count++});
return Object.values(g).sort((a,b)=>a.name.localeCompare(b.name))
}
function getDebts(){
return app.orders.filter(o=>o.paymentStatus!=='paid'&&sf(o.total)>sf(o.paidAmount))
}
function getSummary(){
const caTotal=sum(app.sales,s=>s.total);
const caEncaisse=sum(app.sales,s=>s.isCredit?sf(s.paidAmount):sf(s.total));
const creances=sum(getReceivables(),s=>sf(s.total)-sf(s.paidAmount));
const depenses=sum(app.expenses,e=>e.amount);
const dettes=sum(getDebts(),o=>sf(o.total)-sf(o.paidAmount));
const stockValue=sum(app.stock,s=>sf(s.quantity)*sf(s.purchasePrice));
const benefice=caEncaisse-depenses;
return{caTotal,caEncaisse,creances,depenses,dettes,stockValue,benefice}
}

// ============================================================
// Toast
// ============================================================
let toastTimer=null;
function showToast(msg,type='info'){
const t=document.getElementById('toast');
t.textContent=msg;t.className='toast '+type;
clearTimeout(toastTimer);t.classList.add('show');
toastTimer=setTimeout(()=>t.classList.remove('show'),2500)
}

// ============================================================
// Modal
// ============================================================
function openModal(html){
document.getElementById('modalContent').innerHTML=html;
document.getElementById('modal').classList.add('show');
}
function closeModal(){
document.getElementById('modal').classList.remove('show');
}

// ============================================================
// Navigation
// ============================================================
const TABS=[
{id:'dashboard',label:'Tableau de bord',icon:'📊'},
{id:'stock',label:'Stock',icon:'📦'},
{id:'ventes',label:'Ventes',icon:'💰'},
{id:'creances',label:'Créances',icon:'📋'},
{id:'commandes',label:'Commandes',icon:'📝'},
{id:'dettes',label:'Dettes',icon:'💳'},
{id:'depenses',label:'Dépenses',icon:'🧾'},
];

function navigateTo(tabId){
currentTab=tabId;
document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
const el=document.getElementById('section-'+tabId);
if(el)el.classList.add('active');
document.querySelectorAll('.tab').forEach(t=>t.classList.toggle('active',t.dataset.tab===tabId));
const bar=document.getElementById('tabBar');
const activeTab=bar.querySelector('.tab.active');
if(activeTab)activeTab.scrollIntoView({behavior:'smooth',inline:'center',block:'nearest'});
if(window.renderFn&&window.renderFn[tabId])window.renderFn[tabId]();
}

function renderTabBar(){
const bar=document.getElementById('tabBar');
bar.innerHTML=TABS.map(t=>`<button class="tab${t.id===currentTab?' active':''}" data-tab="${t.id}" onclick="navigateTo('${t.id}')">${t.icon} ${t.label}</button>`).join('');
}

// ============================================================
// Event Delegation Helper
// ============================================================
function delegate(el,selector,event,fn){
el.addEventListener(event,e=>{
const target=e.target.closest(selector);
if(target&&el.contains(target))fn.call(target,e);
})
}

// ============================================================
// RENDER: Dashboard
// ============================================================
function renderDashboard(){
const s=getSummary();
const el=document.getElementById('section-dashboard');
if(!el)return;
el.innerHTML=`
<div class="summary-grid">
<div class="summary-card bg-blue"><div class="label">CA Total</div><div class="value">${fmt(s.caTotal)}</div><div class="sub">Toutes ventes</div></div>
<div class="summary-card bg-green"><div class="label">CA Encaissé</div><div class="value">${fmt(s.caEncaisse)}</div><div class="sub">Revenus reçus</div></div>
<div class="summary-card bg-orange"><div class="label">Créances</div><div class="value">${fmt(s.creances)}</div><div class="sub">À encaisser</div></div>
<div class="summary-card bg-red"><div class="label">Dépenses</div><div class="value">${fmt(s.depenses)}</div><div class="sub">Sorties</div></div>
<div class="summary-card bg-purple"><div class="label">Dettes</div><div class="value">${fmt(s.dettes)}</div><div class="sub">À payer</div></div>
<div class="summary-card bg-teal"><div class="label">Stock</div><div class="value">${fmt(s.stockValue)}</div><div class="sub">Valeur estimée</div></div>
</div>
<div class="card" style="margin-top:16px">
<h2>Bénéfice estimé</h2>
<div style="font-size:36px;font-weight:700;color:${s.benefice>=0?'var(--green)':'var(--red)'}">${fmt(s.benefice)}</div>
<div style="font-size:13px;color:var(--secondary);margin-top:4px">CA encaissé - Dépenses</div>
</div>
<div class="card" style="margin-top:4px">
<h2>Aperçu rapide</h2>
<div class="detail-row"><span class="detail-label">Total ventes</span><span class="detail-value">${fmt(s.caTotal)}</span></div>
<div class="detail-row"><span class="detail-label">Encaissé</span><span class="detail-value" style="color:var(--green)">${fmt(s.caEncaisse)}</span></div>
<div class="detail-row"><span class="detail-label">Créances</span><span class="detail-value" style="color:var(--orange)">${fmt(s.creances)}</span></div>
<div class="detail-row"><span class="detail-label">Dépenses</span><span class="detail-value" style="color:var(--red)">${fmt(s.depenses)}</span></div>
<div class="detail-row"><span class="detail-label">Dettes</span><span class="detail-value" style="color:var(--purple)">${fmt(s.dettes)}</span></div>
<div class="detail-row"><span class="detail-label">Valeur du stock</span><span class="detail-value" style="color:var(--teal)">${fmt(s.stockValue)}</span></div>
</div>`;
}

// ============================================================
// RENDER: Stock
// ============================================================
function renderStock(){
const el=document.getElementById('section-stock');
if(!el)return;
el.innerHTML=`
<button class="btn btn-blue btn-block" onclick="openModalStock()" style="margin-bottom:12px">+ Ajouter un article</button>
<div class="card">
${app.stock.length===0?'<div class="empty-state">Aucun article en stock</div>':`
<div class="table-wrap"><table>
<thead><tr><th>Article</th><th>Qté</th><th>PA unitaire</th><th>PV unitaire</th><th>Catégorie</th><th>Actions</th></tr></thead>
<tbody>${app.stock.map(s=>`
<tr>
<td>${esc(s.name)}${s.note?' <span style="color:var(--secondary);font-size:11px">📝</span>':''}</td>
<td style="font-weight:600;color:${s.quantity<=0?'var(--red)':'var(--text)'}">${s.quantity}</td>
<td>${fmt(s.purchasePrice)}</td>
<td>${fmt(s.salePrice)}</td>
<td>${s.category?esc(s.category):'<span style="color:var(--secondary)">—</span>'}</td>
<td>
<button class="btn btn-sm btn-outline" onclick="openModalStock(${s.id})">✏️</button>
<button class="btn btn-sm btn-outline-red" onclick="deleteStock(${s.id})">🗑️</button>
</td>
</tr>`).join('')}</tbody>
</table></div>`}
</div>`;
}

function openModalStock(id){
const item=id?app.stock.find(s=>s.id===id):null;
const isEdit=!!item;
openModal(`
<div class="modal-header"><h2>${isEdit?'Modifier':'Ajouter'} un article</h2><button class="modal-close" onclick="closeModal()">✕</button></div>
<form onsubmit="saveStock(event,${isEdit?item.id:'null'})">
<div class="form-group"><label>Nom *</label><input name="name" value="${isEdit?esc(item.name):''}" required></div>
<div class="form-row">
<div class="form-group"><label>Quantité</label><input name="quantity" type="number" min="0" step="1" value="${isEdit?item.quantity:0}"></div>
<div class="form-group"><label>Prix d'achat unitaire</label><input name="purchasePrice" type="number" min="0" step="any" value="${isEdit?item.purchasePrice:0}"></div>
</div>
<div class="form-row">
<div class="form-group"><label>Prix de vente unitaire</label><input name="salePrice" type="number" min="0" step="any" value="${isEdit?item.salePrice:0}"></div>
<div class="form-group"><label>Catégorie</label><input name="category" value="${isEdit?esc(item.category||''):''}"></div>
</div>
<div class="form-group"><label>Note</label><textarea name="note">${isEdit?esc(item.note||''):''}</textarea></div>
<button class="btn btn-blue btn-block">${isEdit?'Enregistrer':'Ajouter'}</button>
</form>
`);
}

function saveStock(e,id){
e.preventDefault();const fd=new FormData(e.target);
const item={
name:fd.get('name').trim(),
quantity:Math.max(0,Number(fd.get('quantity'))||0),
purchasePrice:Math.max(0,Number(fd.get('purchasePrice'))||0),
salePrice:Math.max(0,Number(fd.get('salePrice'))||0),
category:fd.get('category').trim(),
note:fd.get('note').trim()
};
if(!item.name){showToast('Le nom est requis','error');return}
if(id){
const idx=app.stock.findIndex(s=>s.id===id);
if(idx>=0){Object.assign(app.stock[idx],item)}
}else{item.id=genId();app.stock.push(item)}
saveData();closeModal();renderSection('stock');showToast(id?'Article modifié':'Article ajouté','success');
}

function deleteStock(id){
if(!confirm('Supprimer cet article ?'))return;
app.stock=app.stock.filter(s=>s.id!==id);
saveData();renderSection('stock');showToast('Article supprimé','success');
}

// ============================================================
// RENDER: Ventes
// ============================================================
function renderSales(){
const el=document.getElementById('section-ventes');
if(!el)return;
const stockOpts=app.stock.filter(s=>s.quantity>0);
el.innerHTML=`
<button class="btn btn-green btn-block" onclick="openModalSale()" style="margin-bottom:12px">+ Nouvelle vente</button>
<div class="card">
<h2>Historique des ventes</h2>
${app.sales.length===0?'<div class="empty-state">Aucune vente enregistrée</div>':`
<div class="table-wrap"><table>
<thead><tr><th>Date</th><th>Article</th><th>Qté</th><th>Total</th><th>Client</th><th>Statut</th><th>Actions</th></tr></thead>
<tbody>${[...app.sales].reverse().map(s=>`
<tr>
<td>${s.date||'—'}</td>
<td>${esc(s.itemName)}</td>
<td>${s.quantity}</td>
<td>${fmt(s.total)}</td>
<td>${esc(s.firstName||'')}${s.lastName?' '+esc(s.lastName):''}</td>
<td>${s.isCredit?sf(s.paidAmount)>=sf(s.total)?'<span class="badge badge-green">Réglé</span>':'<span class="badge badge-orange">Créance</span>':'<span class="badge badge-green">Payé</span>'}</td>
<td><button class="btn btn-sm btn-outline-red" onclick="deleteSale(${s.id})">🗑️</button></td>
</tr>`).join('')}</tbody>
</table></div>`}
</div>`;
}

function openModalSale(){
if(app.stock.length===0){
showToast('Ajoutez d\'abord des articles au stock','error');return;
}
const inStock=app.stock.filter(s=>s.quantity>0);
if(inStock.length===0){
showToast('Stock épuisé','error');return;
}
openModal(`
<div class="modal-header"><h2>Nouvelle vente</h2><button class="modal-close" onclick="closeModal()">✕</button></div>
<form onsubmit="saveSale(event)">
<div class="form-group"><label>Article *</label>
<select name="stockItemId" required onchange="onSaleItemChange(this)">
<option value="">Sélectionner...</option>
${inStock.map(s=>`<option value="${s.id}" data-price="${s.salePrice}" data-qty="${s.quantity}">${esc(s.name)} (stock: ${s.quantity})</option>`).join('')}
</select></div>
<div class="form-row">
<div class="form-group"><label>Quantité *</label><input name="quantity" type="number" min="1" step="1" required oninput="onSaleQtyChange(this)"></div>
<div class="form-group"><label>Prix unitaire</label><input name="unitPrice" type="number" min="0" step="any" oninput="onSalePriceChange(this)"></div>
</div>
<div class="form-group"><label>Total</label><input name="total" type="number" step="any" readonly style="background:var(--bg);font-weight:700"></div>
<div class="form-row">
<div class="form-group"><label>Prénom client *</label><input name="firstName" required></div>
<div class="form-group"><label>Nom client</label><input name="lastName"></div>
</div>
<div class="form-group">
<label style="display:flex;align-items:center;gap:8px;cursor:pointer">
<input type="checkbox" name="isCredit" onchange="onSaleCreditToggle(this)" style="width:18px;height:18px">
Vente à crédit (créance)
</label>
</div>
<div id="saleCreditFields" style="display:none">
<div class="form-group"><label>Montant payé</label><input name="paidAmount" type="number" min="0" step="any" value="0" oninput="onSalePaidChange(this)"></div>
</div>
<button class="btn btn-green btn-block">Enregistrer la vente</button>
</form>
`);
}

function onSaleItemChange(sel){
const opt=sel.options[sel.selectedIndex];
if(!opt||!opt.value)return;
const price=Number(opt.dataset.price);
const form=sel.closest('form');
form.querySelector('[name="unitPrice"]').value=price;
calcSaleTotal(form);
}

function onSaleQtyChange(inp){
const form=inp.closest('form');
const sel=form.querySelector('[name="stockItemId"]');
const opt=sel.options[sel.selectedIndex];
if(opt&&opt.value){
const maxQty=Number(opt.dataset.qty);
const qty=Number(inp.value)||0;
if(qty>maxQty){inp.value=maxQty;showToast(`Stock max: ${maxQty}`,'error')}
}
calcSaleTotal(form);
}

function onSalePriceChange(inp){
calcSaleTotal(inp.closest('form'));
}

function onSalePaidChange(inp){
const form=inp.closest('form');
const total=Number(form.querySelector('[name="total"]').value)||0;
const paid=Number(inp.value)||0;
if(paid>total){inp.value=total}
}

function calcSaleTotal(form){
const qty=Number(form.querySelector('[name="quantity"]').value)||0;
const price=Number(form.querySelector('[name="unitPrice"]').value)||0;
form.querySelector('[name="total"]').value=(qty*price).toFixed(2);
}

function onSaleCreditToggle(cb){
document.getElementById('saleCreditFields').style.display=cb.checked?'block':'none';
if(!cb.checked){
document.getElementById('saleCreditFields').querySelector('[name="paidAmount"]').value=0;
}
}

function saveSale(e){
e.preventDefault();const fd=new FormData(e.target);
const stockItemId=Number(fd.get('stockItemId'));
const item=app.stock.find(s=>s.id===stockItemId);
if(!item){showToast('Article introuvable','error');return;}
const quantity=Math.max(1,Number(fd.get('quantity'))||1);
if(quantity>item.quantity){
showToast(`Stock insuffisant. Disponible: ${item.quantity}`,'error');return;}
const unitPrice=Math.max(0,Number(fd.get('unitPrice'))||0);
const total=quantity*unitPrice;
const isCredit=!!fd.get('isCredit');
let paidAmount=isCredit?Math.max(0,Number(fd.get('paidAmount'))||0):total;
if(paidAmount>total)paidAmount=total;
const sale={
id:genId(),date:today(),stockItemId,itemName:item.name,
quantity,unitPrice,total,firstName:fd.get('firstName').trim(),
lastName:fd.get('lastName').trim(),isCredit,paidAmount
};
item.quantity-=quantity;
app.sales.push(sale);
saveData();closeModal();renderAll();showToast('Vente enregistrée','success');
}

function deleteSale(id){
const sale=app.sales.find(s=>s.id===id);
if(!sale||!confirm('Supprimer cette vente ?'))return;
const stockItem=app.stock.find(s=>s.id===sale.stockItemId);
if(stockItem)stockItem.quantity+=sale.quantity;
app.sales=app.sales.filter(s=>s.id!==id);
saveData();renderAll();showToast('Vente supprimée','success');
}

// ============================================================
// RENDER: Créances
// ============================================================
function renderReceivables(){
const el=document.getElementById('section-creances');
if(!el)return;
const groups=getReceivablesGrouped();
el.innerHTML=`
<div class="card">
<h2>Créances par client</h2>
${groups.length===0?'<div class="empty-state">Aucune créance en cours</div>':groups.map(g=>{
const encName=encodeURIComponent(g.name);
const isExpanded=expandedGroups.has(g.name);
return `<div class="card" style="margin-bottom:8px;padding:12px;border:1px solid var(--separator);border-radius:var(--radius)">
<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
<div><strong style="font-size:16px">${esc(g.name)}</strong> <span class="badge badge-orange">${g.count} achat(s)</span></div>
<div style="font-size:18px;font-weight:700;color:var(--orange)">${fmt(g.total)}</div>
</div>
<button class="btn btn-sm btn-orange" onclick="toggleReceivableDetails('${encName}')" style="margin-bottom:${g.sales.length?'6px':0}">
${isExpanded?'Masquer':'Voir'} détails
</button>
<div id="rd-${cssEscape(g.name)}" style="display:${isExpanded?'block':'none'};margin-top:8px">
${g.sales.map(s=>`
<div class="detail-row"><span>${s.date} - ${esc(s.itemName)} (${s.quantity}x)</span><span>${fmt(s.total-s.paidAmount)}</span></div>
<div style="font-size:12px;color:var(--secondary);margin-bottom:6px">Payé: ${fmt(s.paidAmount)} / ${fmt(s.total)}</div>
`).join('')}
<div style="margin-top:8px;display:flex;gap:6px">
<button class="btn btn-sm btn-green" onclick="openPaymentReceivable('${encName}')">💰 Paiement</button>
</div>
</div>
</div>`;
}).join('')}
</div>`;
}

function cssEscape(s){return s.replace(/[^a-zA-Z0-9_-]/g,'_')}

function toggleReceivableDetails(name){
name=decodeURIComponent(name);
if(expandedGroups.has(name))expandedGroups.delete(name);
else expandedGroups.add(name);
renderReceivables();
}

function openPaymentReceivable(name){
name=decodeURIComponent(name);
const groups=getReceivablesGrouped();
const group=groups.find(g=>g.name===name);
if(!group)return;
const restant=group.sales.reduce((t,s)=>t+(s.total-s.paidAmount),0);
const encName=encodeURIComponent(name);
openModal(`
<div class="modal-header"><h2>Paiement - ${esc(name)}</h2><button class="modal-close" onclick="closeModal()">✕</button></div>
<form onsubmit="payReceivable(event,'${encName}')">
<div class="form-group"><label>Montant restant dû</label><div style="font-size:24px;font-weight:700;color:var(--orange)">${fmt(restant)}</div></div>
<div class="form-group"><label>Montant à payer</label><input name="amount" type="number" min="0" step="any" max="${restant}" required></div>
<div class="form-group">
<label style="display:flex;align-items:center;gap:8px;cursor:pointer">
<input type="checkbox" name="payAll" onchange="document.querySelector('[name=amount]').value=this.checked?'${restant}':''" style="width:18px;height:18px">
Tout payer
</label>
</div>
<button class="btn btn-green btn-block">Enregistrer le paiement</button>
</form>
`);
}

function payReceivable(e,name){
name=decodeURIComponent(name);
e.preventDefault();const fd=new FormData(e.target);
let amount=Math.max(0,Number(fd.get('amount'))||0);
getReceivables().filter(s=>s.firstName===name).forEach(s=>{
if(amount<=0)return;
const due=s.total-s.paidAmount;
if(due<=0)return;
const pay=Math.min(amount,due);
s.paidAmount+=pay;
amount-=pay;
});
saveData();closeModal();renderAll();showToast('Paiement enregistré','success');
}

// ============================================================
// RENDER: Commandes
// ============================================================
function renderOrders(){
const el=document.getElementById('section-commandes');
if(!el)return;
el.innerHTML=`
<button class="btn btn-purple btn-block" onclick="openModalOrder()" style="margin-bottom:12px">+ Nouvelle commande</button>
<div class="card">
<h2>Commandes</h2>
${app.orders.length===0?'<div class="empty-state">Aucune commande</div>':`
<div class="table-wrap"><table>
<thead><tr><th>Date</th><th>Fournisseur</th><th>Total</th><th>Payé</th><th>Statut</th><th>Actions</th></tr></thead>
<tbody>${[...app.orders].reverse().map(o=>{
const status=o.paymentStatus==='paid'?'<span class="badge badge-green">Payé</span>'
:o.paymentStatus==='partial'?'<span class="badge badge-orange">Partiel</span>'
:'<span class="badge badge-red">À crédit</span>';
return `<tr>
<td>${o.date||'—'}</td>
<td>${esc(o.supplier||'—')}</td>
<td>${fmt(o.total)}</td>
<td>${fmt(o.paidAmount)}</td>
<td>${status}</td>
<td><button class="btn btn-sm btn-outline-red" onclick="deleteOrder(${o.id})">🗑️</button></td>
</tr>`;
}).join('')}</tbody>
</table></div>`}
</div>`;
}

function openModalOrder(){
openModal(`
<div class="modal-header"><h2>Nouvelle commande</h2><button class="modal-close" onclick="closeModal()">✕</button></div>
<form onsubmit="saveOrder(event)">
<div class="form-row">
<div class="form-group"><label>Date</label><input name="date" type="date" value="${today()}"></div>
<div class="form-group"><label>Fournisseur</label><input name="supplier"></div>
</div>
<div class="form-group"><label>Articles</label></div>
<div id="orderItems">
<div class="item-row" data-index="0">
<input name="itemName_0" placeholder="Nom article" required>
<input name="itemQty_0" type="number" placeholder="Qté" min="1" step="1" value="1" required oninput="calcOrderTotal()">
<input name="itemPrice_0" type="number" placeholder="PU" min="0" step="any" value="0" required oninput="calcOrderTotal()">
<span class="item-total" id="lineTotal_0">0</span>
</div>
</div>
<button type="button" class="btn btn-sm btn-outline" onclick="addOrderRow()" style="margin-bottom:12px">+ Ajouter une ligne</button>
<div class="form-group"><label>Total commande</label><input name="total" type="number" step="any" readonly style="background:var(--bg);font-weight:700"></div>
<div class="form-group"><label>Statut de paiement</label>
<select name="paymentStatus" onchange="onOrderPaymentChange(this)">
<option value="paid">Payé direct</option>
<option value="credit">À crédit</option>
<option value="partial">Partiellement payé</option>
</select></div>
<div id="orderPartialFields" style="display:none">
<div class="form-group"><label>Montant payé</label><input name="paidAmount" type="number" min="0" step="any" value="0" oninput="onOrderPaidChange(this)"></div>
</div>
<div id="orderCreditFields" style="display:none">
<div class="form-group"><label>Note</label><textarea name="note" placeholder="Condition de crédit..."></textarea></div>
</div>
<button class="btn btn-purple btn-block">Enregistrer la commande</button>
</form>
`);
let rowIdx=1;
window._orderRowIdx=1;
}

function addOrderRow(){
const idx=window._orderRowIdx||1;
const container=document.getElementById('orderItems');
const row=document.createElement('div');
row.className='item-row';row.dataset.index=idx;
row.innerHTML=`
<input name="itemName_${idx}" placeholder="Nom article" required>
<input name="itemQty_${idx}" type="number" placeholder="Qté" min="1" step="1" value="1" required oninput="calcOrderTotal()">
<input name="itemPrice_${idx}" type="number" placeholder="PU" min="0" step="any" value="0" required oninput="calcOrderTotal()">
<span class="item-total" id="lineTotal_${idx}">0</span>
<button type="button" class="btn btn-sm btn-outline-red" onclick="this.parentElement.remove();calcOrderTotal()">✕</button>
`;
container.appendChild(row);
window._orderRowIdx=idx+1;
calcOrderTotal();
}

function calcOrderTotal(){
const container=document.getElementById('orderItems');
if(!container)return;
let total=0;
container.querySelectorAll('.item-row').forEach(row=>{
const qty=Number(row.querySelector('[name^="itemQty_"]').value)||0;
const price=Number(row.querySelector('[name^="itemPrice_"]').value)||0;
const line=qty*price;
total+=line;
const idx=row.dataset.index;
const lt=document.getElementById('lineTotal_'+idx);
if(lt)lt.textContent=line.toFixed(2);
});
const containerEl=document.getElementById('orderItems');
const f=containerEl?containerEl.closest('form'):null;
if(f)f.querySelector('[name="total"]').value=total.toFixed(2);
}

function onOrderPaymentChange(sel){
const v=sel.value;
const form=sel.closest('form');
document.getElementById('orderPartialFields').style.display=v==='partial'?'block':'none';
document.getElementById('orderCreditFields').style.display=v==='credit'?'block':'none';
if(v==='paid'){const paid=form.querySelector('[name="paidAmount"]');if(paid)paid.value=0;}
}

function onOrderPaidChange(inp){
const form=inp.closest('form');
const total=Number(form.querySelector('[name="total"]').value)||0;
if(Number(inp.value)>total)inp.value=total;
}

function saveOrder(e){
e.preventDefault();const fd=new FormData(e.target);
const items=[];let total=0;
let idx=0;
while(true){
const name=fd.get('itemName_'+idx);
if(!name)break;
const qty=Math.max(1,Number(fd.get('itemQty_'+idx))||1);
const price=Math.max(0,Number(fd.get('itemPrice_'+idx))||0);
const line=qty*price;
items.push({name:name.trim(),qty,price,line});
total+=line;idx++;
}
if(items.length===0){showToast('Ajoutez au moins un article','error');return;}
const paymentStatus=fd.get('paymentStatus');
let paidAmount=0;
if(paymentStatus==='paid')paidAmount=total;
else if(paymentStatus==='partial')paidAmount=Math.max(0,Number(fd.get('paidAmount'))||0);
const order={
id:genId(),date:fd.get('date')||today(),
supplier:fd.get('supplier').trim(),
items,total,paymentStatus,paidAmount,
note:fd.get('note')||''
};
app.orders.push(order);
saveData();closeModal();renderAll();showToast('Commande enregistrée','success');
}

function deleteOrder(id){
if(!confirm('Supprimer cette commande ?'))return;
app.orders=app.orders.filter(o=>o.id!==id);
saveData();renderAll();showToast('Commande supprimée','success');
}

// ============================================================
// RENDER: Dettes
// ============================================================
function renderDebts(){
const el=document.getElementById('section-dettes');
if(!el)return;
const debts=getDebts();
el.innerHTML=`
<div class="card">
<h2>Dettes fournisseurs</h2>
${debts.length===0?'<div class="empty-state">Aucune dette en cours</div>':debts.map(o=>{
const restant=o.total-o.paidAmount;
return `<div class="card" style="margin-bottom:8px;padding:12px;border:1px solid var(--separator);border-radius:var(--radius)">
<div style="display:flex;justify-content:space-between;align-items:start">
<div><strong>${esc(o.supplier||'Fournisseur')}</strong><br><span style="font-size:12px;color:var(--secondary)">${o.date||'—'}</span></div>
<div style="text-align:right"><div style="font-size:18px;font-weight:700;color:var(--purple)">${fmt(restant)}</div><div style="font-size:12px;color:var(--secondary)">Payé: ${fmt(o.paidAmount)} / ${fmt(o.total)}</div></div>
</div>
<button class="btn btn-sm btn-purple" onclick="openPaymentDebt(${o.id})" style="margin-top:8px">💰 Payer</button>
</div>`
}).join('')}
</div>`;
}

function openPaymentDebt(id){
const order=app.orders.find(o=>o.id===id);
if(!order)return;
const restant=order.total-order.paidAmount;
openModal(`
<div class="modal-header"><h2>Paiement - ${esc(order.supplier||'Fournisseur')}</h2><button class="modal-close" onclick="closeModal()">✕</button></div>
<form onsubmit="payDebt(event,${id})">
<div class="form-group"><label>Montant restant dû</label><div style="font-size:24px;font-weight:700;color:var(--purple)">${fmt(restant)}</div></div>
<div class="form-group"><label>Montant à payer</label><input name="amount" type="number" min="0" step="any" max="${restant}" required></div>
<div class="form-group">
<label style="display:flex;align-items:center;gap:8px;cursor:pointer">
<input type="checkbox" name="payAll" onchange="document.querySelector('[name=amount]').value=this.checked?'${restant}':''" style="width:18px;height:18px">
Tout payer
</label>
</div>
<button class="btn btn-purple btn-block">Enregistrer le paiement</button>
</form>
`);
}

function payDebt(e,id){
e.preventDefault();const fd=new FormData(e.target);
const order=app.orders.find(o=>o.id===id);
if(!order)return;
const amount=Math.max(0,Math.min(Number(fd.get('amount'))||0,order.total-order.paidAmount));
order.paidAmount+=amount;
if(order.paidAmount>=order.total)order.paymentStatus='paid';
else if(order.paidAmount>0)order.paymentStatus='partial';
saveData();closeModal();renderAll();showToast('Paiement enregistré','success');
}

// ============================================================
// RENDER: Dépenses
// ============================================================
function renderExpenses(){
const el=document.getElementById('section-depenses');
if(!el)return;
el.innerHTML=`
<button class="btn btn-pink btn-block" onclick="openModalExpense()" style="margin-bottom:12px;background:var(--pink);color:#fff">+ Ajouter une dépense</button>
<div class="card">
<h2>Dépenses</h2>
${app.expenses.length===0?'<div class="empty-state">Aucune dépense</div>':`
<div class="table-wrap"><table>
<thead><tr><th>Date</th><th>Libellé</th><th>Catégorie</th><th>Montant</th><th>Paiement</th><th>Actions</th></tr></thead>
<tbody>${[...app.expenses].reverse().map(e=>`
<tr>
<td>${e.date||'—'}</td>
<td>${esc(e.label)}</td>
<td>${e.category?esc(e.category):'<span style="color:var(--secondary)">—</span>'}</td>
<td style="font-weight:600;color:var(--red)">${fmt(e.amount)}</td>
<td>${e.paymentMethod?esc(e.paymentMethod):'—'}</td>
<td><button class="btn btn-sm btn-outline-red" onclick="deleteExpense(${e.id})">🗑️</button></td>
</tr>`).join('')}</tbody>
</table></div>`}
</div>`;
}

function openModalExpense(id){
const item=id?app.expenses.find(e=>e.id===id):null;
openModal(`
<div class="modal-header"><h2>${item?'Modifier':'Ajouter'} une dépense</h2><button class="modal-close" onclick="closeModal()">✕</button></div>
<form onsubmit="saveExpense(event,${item?item.id:'null'})">
<div class="form-group"><label>Date</label><input name="date" type="date" value="${item?item.date:today()}"></div>
<div class="form-group"><label>Libellé *</label><input name="label" value="${item?esc(item.label):''}" required></div>
<div class="form-row">
<div class="form-group"><label>Catégorie</label><input name="category" value="${item?esc(item.category||''):''}" placeholder="Ex: Loyer, Fournitures..."></div>
<div class="form-group"><label>Montant *</label><input name="amount" type="number" min="0" step="any" value="${item?item.amount:''}" required></div>
</div>
<div class="form-row">
<div class="form-group"><label>Mode de paiement</label>
<select name="paymentMethod">
<option value="">Sélectionner...</option>
<option value="Espèces" ${item&&item.paymentMethod==='Espèces'?'selected':''}>Espèces</option>
<option value="Carte" ${item&&item.paymentMethod==='Carte'?'selected':''}>Carte</option>
<option value="Virement" ${item&&item.paymentMethod==='Virement'?'selected':''}>Virement</option>
<option value="Mobile Money" ${item&&item.paymentMethod==='Mobile Money'?'selected':''}>Mobile Money</option>
</select></div>
<div class="form-group"><label>Note</label><input name="note" value="${item?esc(item.note||''):''}"></div>
</div>
<button class="btn btn-block" style="background:var(--pink);color:#fff">${item?'Modifier':'Ajouter'}</button>
</form>
`);
}

function saveExpense(e,id){
e.preventDefault();const fd=new FormData(e.target);
const item={
date:fd.get('date')||today(),
label:fd.get('label').trim(),
category:fd.get('category').trim(),
amount:Math.max(0,Number(fd.get('amount'))||0),
paymentMethod:fd.get('paymentMethod'),
note:fd.get('note').trim()
};
if(!item.label){showToast('Le libellé est requis','error');return}
if(id){
const idx=app.expenses.findIndex(e=>e.id===id);
if(idx>=0)Object.assign(app.expenses[idx],item);
}else{item.id=genId();app.expenses.push(item)}
saveData();closeModal();renderAll();showToast(id?'Dépense modifiée':'Dépense ajoutée','success');
}

function deleteExpense(id){
if(!confirm('Supprimer cette dépense ?'))return;
app.expenses=app.expenses.filter(e=>e.id!==id);
saveData();renderAll();showToast('Dépense supprimée','success');
}

// ============================================================
// Export / Import / Reset
// ============================================================
function exportData(){
const blob=new Blob([JSON.stringify(app,null,2)],{type:'application/json'});
const url=URL.createObjectURL(blob);
const a=document.createElement('a');
a.href=url;a.download='gestion-sauvegarde-'+today()+'.json';
document.body.appendChild(a);a.click();
document.body.removeChild(a);URL.revokeObjectURL(url);
showToast('Export réussi','success');
}

function importData(e){
const file=e.target.files[0];
if(!file)return;
const reader=new FileReader();
reader.onload=function(ev){
try{
const d=JSON.parse(ev.target.result);
if(!d||typeof d!=='object'||!Array.isArray(d.stock))throw new Error('Format invalide');
['stock','sales','orders','expenses'].forEach(k=>{if(!Array.isArray(d[k]))d[k]=[]});
if(!d.nextId)d.nextId=1;
app=d;saveData();renderAll();showToast('Import réussi','success');
}catch(err){showToast('Fichier invalide','error')}
};
reader.readAsText(file);
e.target.value='';
}

function resetData(){
if(!confirm('Réinitialiser toutes les données ? Cette action est irréversible.'))return;
if(!confirm('Êtes-vous vraiment sûr ? Toutes les données seront effacées.'))return;
localStorage.removeItem(KEY);
app=defaultData();
saveData();
renderAll();
showToast('Données réinitialisées','info');
}

// ============================================================
// Render helpers
// ============================================================
function renderSection(tabId){
const fn=window.renderFn&&window.renderFn[tabId];
if(fn)fn();
}

function renderAll(){
renderTabBar();
TABS.forEach(t=>renderSection(t.id));
window.renderFn[currentTab]&&window.renderFn[currentTab]();
}

// ============================================================
// Init
// ============================================================
function init(){
try{
loadData();
const loading=document.getElementById('loading');
if(loading)loading.style.display='none';
renderTabBar();
const content=document.getElementById('content');
TABS.forEach(t=>{
const div=document.createElement('div');
div.id='section-'+t.id;div.className='section'+(t.id===currentTab?' active':'');
content.appendChild(div);
});
window.renderFn={
dashboard:renderDashboard,stock:renderStock,
ventes:renderSales,creances:renderReceivables,
commandes:renderOrders,dettes:renderDebts,
depenses:renderExpenses
};
renderAll();
}catch(e){
console.error('Gestion init error:',e);
const el=document.getElementById('content');
if(el)el.innerHTML='<div class="card" style="margin:40px 16px;padding:30px;text-align:center"><h2 style="color:var(--red)">Erreur</h2><p style="margin-top:8px;color:var(--secondary)">Une erreur est survenue au chargement.</p><button class="btn btn-blue" onclick="location.reload()" style="margin-top:16px">Recharger</button><p style="margin-top:12px;font-size:12px;color:var(--secondary)">Détails: '+esc(e.message)+'</p></div>';
}
}
document.addEventListener('DOMContentLoaded',init);
</script>
</body>
</html>
