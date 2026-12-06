# Restaran-777

<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QR Restaurant</title>

<style>
*{box-sizing:border-box}

body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#f1f4f8;
 color:#263238;
}

header{
 background:#142d4e;
 color:white;
 text-align:center;
 padding:22px 12px;
}

header h1{margin:0;font-size:27px}
header p{margin:8px 0 0;color:#dce8f7}

nav{
 display:flex;
 justify-content:center;
 flex-wrap:wrap;
 gap:8px;
 background:white;
 padding:12px;
 position:sticky;
 top:0;
 z-index:10;
 box-shadow:0 2px 7px #0001;
}

button{
 border:0;
 border-radius:8px;
 padding:12px 15px;
 cursor:pointer;
 font-weight:bold;
 font-size:14px;
}

nav button{
 background:#e6edf5;
 color:#17385d;
}

nav button.active,.primary{
 background:#1769aa;
 color:white;
}

button:active{opacity:.8}

.container{
 width:100%;
 max-width:1000px;
 margin:auto;
 padding:15px;
}

.page{display:none}
.page.active{display:block}

h2{color:#17385d}

.card,.order{
 background:white;
 padding:17px;
 border-radius:13px;
 margin:14px 0;
 box-shadow:0 2px 9px #00000010;
}

input,select,textarea{
 width:100%;
 padding:13px;
 margin:7px 0;
 border:1px solid #ccd5e0;
 border-radius:8px;
 font-size:16px;
 background:white;
}

textarea{
 min-height:80px;
 resize:vertical;
}

/* MENYU: HAR BIR TAOM ALOHIDA QATORDA */
.menu{
 display:grid;
 grid-template-columns:1fr;
 gap:18px;
 width:100%;
}

.food{
 width:100%;
 background:white;
 border-radius:13px;
 overflow:hidden;
 box-shadow:0 2px 9px #0001;
}

.food img{
 display:block;
 width:100%;
 height:280px;
 object-fit:cover;
}

.food-info{padding:15px}

.food-info h3{
 margin:5px 0 10px;
 font-size:21px;
}

.price{
 color:#12804b;
 font-size:19px;
 font-weight:bold;
}

.food-info button{
 width:100%;
 margin-top:8px;
}

.primary{
 width:100%;
 margin-top:10px;
}

.cart-row{
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:10px;
 padding:13px 0;
 border-bottom:1px solid #eee;
}

.qty{
 display:flex;
 align-items:center;
 gap:10px;
}

.qty button{
 padding:8px 13px;
 background:#e5ebf3;
}

.total{
 font-size:21px;
 color:#13834b;
 font-weight:bold;
 margin:15px 0;
}

.status{
 display:inline-block;
 background:#fff0bd;
 color:#765300;
 padding:8px 12px;
 border-radius:8px;
 margin:8px 0;
 font-weight:bold;
}

.status.tayyor{
 background:#d9f5df;
 color:#176b32;
}

.status.jarayon{
 background:#dcecff;
 color:#14558e;
}

.status.yakun{
 background:#e5e5e5;
 color:#444;
}

.danger{
 background:#d93636;
 color:white;
}

.muted{color:#777}

.order h3{color:#17385d}

.order ul{
 padding-left:22px;
 line-height:1.8;
}

.empty{
 background:white;
 padding:22px;
 border-radius:10px;
 text-align:center;
 color:#777;
}

.qr-grid{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
 gap:12px;
}

.qr-card{text-align:center}

.qr-card img{
 width:170px;
 max-width:100%;
 height:auto;
}

footer{
 background:#142d4e;
 color:white;
 text-align:center;
 padding:20px;
 margin-top:30px;
}

.small{
 font-size:13px;
 color:#777;
}

@media(max-width:600px){
 header h1{font-size:23px}

 nav{
  gap:5px;
  padding:8px;
 }

 nav button{
  padding:10px 8px;
  font-size:12px;
 }

 .container{padding:10px}

 .menu{
  grid-template-columns:1fr;
  gap:15px;
 }

 .food img{
  width:100%;
  height:240px;
 }

 .food-info{padding:13px}

 .food-info h3{font-size:19px}

 .card,.order{padding:13px}

 .cart-row{font-size:14px}
}

@media(min-width:601px){
 .food img{height:360px}
}
</style>
</head>

<body>

<header>
 <h1>🍽️ QR RESTAURANT</h1>
 <p>Elektron menyu va buyurtmalar tizimi</p>
</header>

<nav>
 <button class="active" onclick="openPage('home',this)">🏠 Mijoz</button>
 <button onclick="openPage('kitchen',this)">👨‍🍳 Oshxona</button>
 <button onclick="openPage('waiter',this)">🧑‍🍽️ Ofitsiant</button>
 <button onclick="openPage('tracking',this)">📦 Kuzatish</button>
 <button onclick="openPage('qr',this)">📱 QR kodlar</button>
</nav>

<div class="container">

<!-- MIJOZ -->
<section id="home" class="page active">

 <h2>🍔 Elektron menyu</h2>

 <div class="card">
  <h3>🪑 Stolni tanlang</h3>
  <select id="tableSelect" onchange="updateTable()"></select>
  <p>Ofitsiant: <b id="waiterName">Ali</b></p>
 </div>

 <h2>Taomlar menyusi</h2>
 <div class="menu" id="menu"></div>

 <div class="card">
  <h2>🛒 Savatcha</h2>

  <div id="cartItems">
   <p class="muted">Savatcha bo'sh.</p>
  </div>

  <div class="total" id="cartTotal">Jami: 0 so'm</div>

  <label>Buyurtmaga izoh:</label>
  <textarea id="note" placeholder="Masalan: piyozsiz, achchiqsiz..."></textarea>

  <button class="primary" type="button" onclick="sendOrder()">
   BUYURTMA BERISH
  </button>
 </div>
</section>

<!-- OSHXONA -->
<section id="kitchen" class="page">
 <h2>👨‍🍳 Oshxona paneli</h2>
 <p class="muted">Buyurtmalarni qabul qiling va tayyorlanish holatini belgilang.</p>
 <div id="kitchenList"></div>
</section>

<!-- OFITSIANT -->
<section id="waiter" class="page">
 <h2>🧑‍🍽️ Ofitsiant paneli</h2>

 <div class="card">
  <label>Ofitsiantni tanlang:</label>
  <select id="waiterFilter" onchange="renderWaiter()">
   <option value="all">Barcha ofitsiantlar</option>
   <option value="Ali">Ali</option>
   <option value="Vali">Vali</option>
   <option value="Madina">Madina</option>
   <option value="Dilnoza">Dilnoza</option>
  </select>
 </div>

 <div id="waiterList"></div>
</section>

<!-- KUZATISH -->
<section id="tracking" class="page">
 <h2>📦 Buyurtmani kuzatish</h2>

 <div class="card">
  <label>Stolni tanlang:</label>
  <select id="trackingSelect" onchange="renderTracking()"></select>
  <div id="trackingResult"></div>
 </div>
</section>

<!-- QR -->
<section id="qr" class="page">
 <h2>📱 Stol QR kodlari</h2>

 <div class="card">
  <p>Har bir stolning QR kodini telefon kamerasi bilan skanerlang.</p>
  <p class="small">QR kodlar saytning internetdagi manzili asosida yaratiladi.</p>
 </div>

 <div class="qr-grid" id="qrList"></div>
</section>

</div>

<footer>
 QR Restaurant © 2026
 <p>Elektron buyurtmalar tizimi</p>
</footer>

<script>
"use strict";

// TAOMLAR
const foods=[
 {id:1,name:"Cheeseburger",price:28000,image:"https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=800"},
 {id:2,name:"Chicken Burger",price:26000,image:"https://images.unsplash.com/photo-1606755962773-d324e0a13086?w=800"},
 {id:3,name:"Fri kartoshka",price:16000,image:"https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=800"},
 {id:4,name:"Hot Dog",price:22000,image:"https://images.unsplash.com/photo-1612392062631-94dd858cba88?w=800"},
 {id:5,name:"Pizza",price:55000,image:"https://images.unsplash.com/photo-1579751626657-72bc17010498?w=800"},
 {id:6,name:"Coca Cola",price:10000,image:"https://images.unsplash.com/photo-1554866585-cd94860890b7?w=800"},
 {id:7,name:"Fanta",price:10000,image:"https://images.unsplash.com/photo-1624517452488-04869289c4ca?w=800"},
 {id:8,name:"Lavash",price:30000,image:"https://images.unsplash.com/photo-1529006557810-274b9b2fc783?w=800"},
 {id:9,name:"Burger Combo",price:45000,image:"https://images.unsplash.com/photo-1550547660-d9450f859349?w=800"},
 {id:10,name:"Salat",price:20000,image:"https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=800"}
];

const waiters=["Ali","Vali","Madina","Dilnoza"];
const STORAGE_KEY="qr_restaurant_orders_v3";

let cart=[];
let tableNumber=1;

// NARX
function money(n){
 return Number(n).toLocaleString("uz-UZ")+" so'm";
}

// OFITSIANT
function getWaiter(table){
 return waiters[(Number(table)-1)%waiters.length];
}

// XOTIRAGA SAQLASH
function getOrders(){
 try{
  const data=JSON.parse(localStorage.getItem(STORAGE_KEY)||"[]");
  return Array.isArray(data)?data:[];
 }catch(error){
  console.error(error);
  return [];
 }
}

function saveOrders(orders){
 localStorage.setItem(STORAGE_KEY,JSON.stringify(orders));
}

// STOLLAR
function setupTables(){
 const select=document.getElementById("tableSelect");
 const tracking=document.getElementById("trackingSelect");

 for(let i=1;i<=10;i++){
  select.add(new Option(i+"-stol",i));
  tracking.add(new Option(i+"-stol",i));
 }

 const params=new URLSearchParams(location.search);
 const qrTable=Number(params.get("table"));

 if(qrTable>=1&&qrTable<=10){
  select.value=qrTable;
  tracking.value=qrTable;
 }

 updateTable();
}

// STOL
function updateTable(){
 tableNumber=Number(document.getElementById("tableSelect").value);

 document.getElementById("waiterName").textContent=getWaiter(tableNumber);
 document.getElementById("trackingSelect").value=tableNumber;

 renderTracking();
}

// MENYU
function renderMenu(){
 const menu=document.getElementById("menu");

 menu.innerHTML=foods.map(food=>`
  <div class="food">
   <img
    src="${food.image}"
    alt="${food.name}"
    loading="lazy"
    onerror="this.onerror=null;this.src='https://placehold.co/800x400?text=Taom'">

   <div class="food-info">
    <h3>${food.name}</h3>
    <p class="price">${money(food.price)}</p>

    <button class="primary" onclick="addToCart(${food.id})">
     + Savatchaga qo'shish
    </button>
   </div>
  </div>
 `).join("");
}

// SAVATCHA
function addToCart(id){
 const food=foods.find(x=>x.id===id);
 if(!food)return;

 const found=cart.find(x=>x.id===id);

 if(found){
  found.qty++;
 }else{
  cart.push({...food,qty:1});
 }

 renderCart();
}

// MIQDOR
function changeQty(id,amount){
 const item=cart.find(x=>x.id===id);
 if(!item)return;

 item.qty+=amount;

 if(item.qty<=0){
  cart=cart.filter(x=>x.id!==id);
 }

 renderCart();
}

// SAVATCHANI KO'RSATISH
function renderCart(){
 const box=document.getElementById("cartItems");

 if(cart.length===0){
  box.innerHTML='<p class="muted">Savatcha bo\'sh.</p>';
 }else{
  box.innerHTML=cart.map(item=>`
   <div class="cart-row">
    <div>
     <b>${item.name}</b><br>
     ${money(item.price)} × ${item.qty}
    </div>

    <div class="qty">
     <button onclick="changeQty(${item.id},-1)">−</button>
     <b>${item.qty}</b>
     <button onclick="changeQty(${item.id},1)">+</button>
    </div>
   </div>
  `).join("");
 }

 const total=cart.reduce((s,x)=>s+x.price*x.qty,0);

 document.getElementById("cartTotal").textContent="Jami: "+money(total);
}

// BUYURTMA BERISH
function sendOrder(){

 if(cart.length===0){
  alert("Avval menyudan taom tanlang!");
  return;
 }

 const table=Number(document.getElementById("tableSelect").value);

 if(!Number.isInteger(table)||table<1||table>10){
  alert("Stolni tanlang!");
  return;
 }

 const total=cart.reduce((s,x)=>s+x.price*x.qty,0);

 const order={
  id:Date.now(),
  table:table,
  waiter:getWaiter(table),
  items:cart.map(x=>({
   id:x.id,
   name:x.name,
   price:x.price,
   qty:x.qty
  })),
  total:total,
  note:document.getElementById("note").value.trim(),
  status:"Yangi",
  time:new Date().toLocaleString("uz-UZ")
 };

 try{
  const orders=getOrders();
  orders.push(order);

  saveOrders(orders);

  const check=getOrders();

  if(!check.some(x=>String(x.id)===String(order.id))){
   throw new Error("Buyurtma saqlanmadi. Brauzer xotirasini tekshiring.");
  }

  cart=[];
  document.getElementById("note").value="";

  renderCart();
  renderAll();

  alert("Buyurtma muvaffaqiyatli qabul qilindi! Raqam: "+order.id);

 }catch(error){
  console.error(error);
  alert("Buyurtma xatosi: "+error.message);
 }
}

// XAVFSIZ MATN
function safe(value){
 return String(value??"").replace(/[&<>"']/g,c=>({
  "&":"&amp;",
  "<":"&lt;",
  ">":"&gt;",
  '"':"&quot;",
  "'":"&#39;"
 })[c]);
}

// BUYURTMA KARTASI
function orderHTML(order,controls){
 const items=Array.isArray(order.items)?order.items:[];

 let cls="";
 if(order.status==="Tayyor")cls="tayyor";
 if(order.status==="Tayyorlanmoqda")cls="jarayon";
 if(order.status==="Yetkazildi")cls="yakun";

 return `
  <div class="order">
   <h3>🍽️ ${safe(order.table)}-stol</h3>

   <p><b>Buyurtma raqami:</b> ${safe(order.id)}</p>
   <p><b>Ofitsiant:</b> ${safe(order.waiter)}</p>
   <p><b>Vaqt:</b> ${safe(order.time)}</p>

   <p><b>Taomlar:</b></p>

   <ul>
    ${items.map(x=>`
     <li>${safe(x.name)} — ${safe(x.qty)} dona</li>
    `).join("")}
   </ul>

   <p><b>Izoh:</b> ${safe(order.note||"Yo'q")}</p>
   <p><b>Jami:</b> ${money(order.total||0)}</p>

   <div class="status ${cls}">
    Holati: ${safe(order.status)}
   </div>

   ${controls?`
    <label>Buyurtma holati:</label>

    <select onchange="changeStatus('${order.id}',this.value)">
     <option value="Yangi" ${order.status==="Yangi"?"selected":""}>Yangi</option>
     <option value="Tayyorlanmoqda" ${order.status==="Tayyorlanmoqda"?"selected":""}>Tayyorlanmoqda</option>
     <option value="Tayyor" ${order.status==="Tayyor"?"selected":""}>Tayyor</option>
     <option value="Yetkazildi" ${order.status==="Yetkazildi"?"selected":""}>Yetkazildi</option>
    </select>

    <button class="danger" onclick="deleteOrder('${order.id}')">
     Buyurtmani o'chirish
    </button>
   `:""}
  </div>
 `;
}

// OSHXONA
function renderKitchen(){
 const box=document.getElementById("kitchenList");
 const orders=getOrders().slice().reverse();

 if(orders.length===0){
  box.innerHTML='<div class="empty">Hozircha buyurtmalar yo\'q.</div>';
  return;
 }

 box.innerHTML=orders.map(o=>orderHTML(o,true)).join("");
}

// OFITSIANT
function renderWaiter(){
 const box=document.getElementById("waiterList");
 const filter=document.getElementById("waiterFilter").value;

 let orders=getOrders().slice().reverse();

 if(filter!=="all"){
  orders=orders.filter(o=>o.waiter===filter);
 }

 if(orders.length===0){
  box.innerHTML='<div class="empty">Hozircha buyurtmalar yo\'q.</div>';
  return;
 }

 box.innerHTML=orders.map(o=>orderHTML(o,false)).join("");
}

// HOLATNI O'ZGARTIRISH
function changeStatus(id,status){
 const orders=getOrders();
 const order=orders.find(x=>String(x.id)===String(id));

 if(!order)return;

 order.status=status;
 saveOrders(orders);
 renderAll();
}

// O'CHIRISH
function deleteOrder(id){
 if(!confirm("Buyurtmani o'chirmoqchimisiz?"))return;

 const orders=getOrders().filter(x=>String(x.id)!==String(id));

 saveOrders(orders);
 renderAll();
}

// BUYURTMANI KUZATISH
function renderTracking(){
 const table=Number(document.getElementById("trackingSelect").value);
 const box=document.getElementById("trackingResult");

 const order=getOrders()
  .filter(x=>Number(x.table)===table)
  .sort((a,b)=>Number(b.id)-Number(a.id))[0];

 if(!order){
  box.innerHTML='<p class="muted">Bu stol uchun buyurtma mavjud emas.</p>';
  return;
 }

 let cls="";
 if(order.status==="Tayyor")cls="tayyor";
 if(order.status==="Tayyorlanmoqda")cls="jarayon";
 if(order.status==="Yetkazildi")cls="yakun";

 box.innerHTML=`
  <hr>
  <h3>📦 Buyurtma ma'lumotlari</h3>
  <p><b>Buyurtma:</b> ${safe(order.id)}</p>
  <p><b>Ofitsiant:</b> ${safe(order.waiter)}</p>
  <p><b>Vaqt:</b> ${safe(order.time)}</p>
  <p><b>Jami:</b> ${money(order.total)}</p>

  <div class="status ${cls}">
   Holati: ${safe(order.status)}
  </div>
 `;
}

// QR KODLAR
function renderQR(){
 const box=document.getElementById("qrList");
 const base=location.href.split("?")[0].split("#")[0];

 box.innerHTML=Array.from({length:10},(_,i)=>{
  const table=i+1;
  const url=base+"?table="+table;

  const qr="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data="+encodeURIComponent(url);

  return `
   <div class="card qr-card">
    <h3>${table}-stol</h3>
    <img src="${qr}" alt="${table}-stol QR kodi">
    <p>Ofitsiant: ${getWaiter(table)}</p>
    <button class="primary" onclick="copyQR('${url}')">
     Havolani nusxalash
    </button>
   </div>
  `;
 }).join("");
}

// HAVOLANI NUSXALASH
function copyQR(url){
 if(navigator.clipboard && window.isSecureContext){
  navigator.clipboard.writeText(url)
   .then(()=>alert("Havola nusxalandi!"))
   .catch(()=>prompt("Havolani nusxalang:",url));
 }else{
  prompt("Havolani nusxalang:",url);
 }
}

// BARCHA PANEL
function renderAll(){
 renderKitchen();
 renderWaiter();
 renderTracking();
}

// SAHIFA ALMASHTIRISH
function openPage(id,button){
 document.querySelectorAll(".page").forEach(p=>{
  p.classList.remove("active");
 });

 document.getElementById(id).classList.add("active");

 document.querySelectorAll("nav button").forEach(b=>{
  b.classList.remove("active");
 });

 button.classList.add("active");
 renderAll();
}

// BOSHQA OYNADAGI O'ZGARISHLAR
window.addEventListener("storage",function(e){
 if(e.key===STORAGE_KEY){
  renderAll();
 }
});

window.addEventListener("focus",renderAll);

// DASTURNI ISHGA TUSHIRISH
setupTables();
renderMenu();
renderCart();
renderQR();
renderAll();

</script>
</body>
</html>
