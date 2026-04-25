# addis-market<!DOCTYPE html>
<html>
<head>
<title>Addis Market PRO FULL</title>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>
<script defer src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<style>
body{margin:0;font-family:Arial;background:#f4f4f4}
.topbar{background:#00a859;color:#fff;display:flex;justify-content:space-between;padding:12px;align-items:center;flex-wrap:wrap}
.container{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;padding:15px}
.card{width:200px;background:#fff;border-radius:10px;overflow:hidden;box-shadow:0 2px 5px rgba(0,0,0,.2)}
.card img{width:100%;height:150px;object-fit:cover;cursor:zoom-in}
button{background:#00a859;color:#fff;border:none;padding:8px;border-radius:5px;cursor:pointer}
.overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);justify-content:center;align-items:center;z-index:50}
.box{background:#fff;padding:15px;border-radius:10px;width:420px;max-height:90vh;overflow:auto}
#checkoutMap,#ownerMap{height:250px;margin-top:10px}
.searchBox{padding:8px;border-radius:5px;border:1px solid #ccc;width:200px}
.tabBar{display:flex;gap:5px;margin-bottom:10px}
.tabBar button{flex:1}
.hidden{display:none}
.orderCard{background:#f1f1f1;padding:10px;margin:6px 0;border-radius:8px;cursor:pointer}
.smallBtn{float:right;padding:5px 8px;font-size:12px}
.zoomImg{max-width:95vw;max-height:95vh;border-radius:10px}
.cartImg{width:40px;height:40px;object-fit:cover;border-radius:5px;vertical-align:middle;margin-right:8px}
.overlay.show{display:flex}
.totalBox{margin-top:10px;font-weight:bold}
</style>
</head>
<body>

<!-- TOP BAR FIXED (LIKE FIRST VERSION) -->
<div class="topbar">
<div>📞 251907861188</div>
<input class="searchBox" id="searchInput" placeholder="Search products" oninput="render()"/>
<div>
<button onclick="openCart()">🛒 (<span id="cartCount">0</span>)</button>
<button onclick="openLogin()">👑</button>
</div>
</div>

<div class="container" id="products"></div>

<div class="overlay" id="zoomBox" onclick="closeZoom(event)">
<img id="zoomImg" class="zoomImg"/>
</div>

<div class="overlay" id="cartBox" onclick="closeCart(event)">
<div class="box">
<h3>Cart</h3>
<div id="cartItems"></div>
<div class="totalBox" id="cartTotal"></div>
<button onclick="openCheckout()">Checkout</button>
</div>
</div>

<div class="overlay" id="checkoutBox" onclick="closeCheckout(event)">
<div class="box">
<h3>Checkout</h3>
<input id="name" placeholder="Name"/><br><br>
<input id="phone" placeholder="Phone"/><br><br>
<input id="mapSearch" placeholder="Search location" onkeyup="mapSearch()"/><br><br>
<div id="checkoutMap"></div>
<button onclick="placeOrder()">Place Order</button>
</div>
</div>

<div class="overlay" id="loginBox" onclick="closeLogin(event)">
<div class="box">
<h3>Owner Login</h3>
<input id="user" placeholder="Username"/><br><br>
<input id="pass" type="password" placeholder="Password"/><br><br>
<button onclick="loginOwner()">Login</button>
</div>
</div>

<div class="overlay" id="ownerBox">
<div class="box">
<div class="tabBar">
<button onclick="showTab('add')">➕ Add Product</button>
<button onclick="showTab('orders')">📦 Orders</button>
<button onclick="logoutOwner()">🚪 Logout</button>
</div>

<div id="tab-add">
<h3>Add Product</h3>
<input id="pname" placeholder="Name"/><br><br>
<input id="pprice" placeholder="Price"/><br><br>
<input type="file" id="pfile"/><br><br>
<input id="pimg" placeholder="Or Image URL"/><br><br>
<button onclick="addProduct()">Save</button>

<h3>Delete Products</h3>
<div id="deleteList"></div>
</div>

<div id="tab-orders" class="hidden">
<div id="ownerMap"></div>
<h3>Orders (User Locations)</h3>
<div id="orderList"></div>
</div>
</div>
</div>

<script>
const ADMIN_USER="bamlak";
const ADMIN_PASS="001219";
const OWNER_PHONE="0907861188";

let items=[{name:"Arduino",price:3000,img:"https://store.arduino.cc/cdn/cp/Arduino-Mega-2560_R3_Front.png"}];
let cart=[];
let orders=[];
let map,ownerMap,marker;
let orderMarkers=[];
let isOwner=false;

function show(id){document.getElementById(id).classList.add('show');}
function hide(id){document.getElementById(id).classList.remove('show');}

function render(){
let q=document.getElementById("searchInput").value.toLowerCase();
let html="";
items.filter(p=>p.name.toLowerCase().includes(q)).forEach((p,i)=>{
html+=`<div class='card'>
<img src='${p.img}' onclick="openZoom('${p.img}')"/>
<p>${p.name}</p><p>${p.price}</p>
<button onclick='add(${i})'>Add</button>
</div>`;
});
document.getElementById("products").innerHTML=html;
updateCount();
renderDeleteList();
}

function openZoom(img){show("zoomBox");document.getElementById("zoomImg").src=img;}
function closeZoom(e){if(e.target.id=="zoomBox")hide("zoomBox");}

function add(i){let f=cart.find(c=>c.name===items[i].name);if(f)f.qty++;else cart.push({...items[i],qty:1});renderCart();updateCount();}
function inc(i){cart[i].qty++;renderCart();updateCount();}
function dec(i){cart[i].qty--;if(cart[i].qty<=0)cart.splice(i,1);renderCart();updateCount();}

function updateCount(){document.getElementById("cartCount").innerText=cart.reduce((a,b)=>a+b.qty,0);}

function openCart(){show("cartBox");renderCart();}
function closeCart(e){if(e.target.id=="cartBox")hide("cartBox");}

function renderCart(){
let h="";
let total=0;
cart.forEach((c,i)=>{
let sum=c.qty*Number(c.price);
total+=sum;
h+=`<div><img class='cartImg' src='${c.img}'/> ${c.qty}x ${c.name} = ${sum} <button onclick='dec(${i})'>-</button>${c.qty}<button onclick='inc(${i})'>+</button></div>`;
});
document.getElementById("cartItems").innerHTML=h;
document.getElementById("cartTotal").innerText="Total: " + total;
}

function openCheckout(){hide("cartBox");show("checkoutBox");setTimeout(initMap,200);}
function closeCheckout(e){if(e.target.id=="checkoutBox")hide("checkoutBox");}

function initMap(){
if(map){setTimeout(()=>map.invalidateSize(),200);return;}
let sat=L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',{maxZoom:19});
let labels=L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/{z}/{y}/{x}',{maxZoom:19});
let hybrid=L.layerGroup([sat,labels]);
let street=L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19});
map=L.map('checkoutMap',{layers:[hybrid]}).setView([9.03,38.74],13);
L.control.layers({"🛰 Satellite HD":sat,"🛰 Hybrid":hybrid,"🗺 Street":street}).addTo(map);
marker=L.marker([9.03,38.74],{draggable:true}).addTo(map);
map.on('click',e=>marker.setLatLng(e.latlng));
}

function mapSearch(){
try{
let q=document.getElementById("mapSearch").value;
if(q.length<3)return;
fetch("https://nominatim.openstreetmap.org/search?format=json&q="+encodeURIComponent(q))
.then(r=>r.json())
.then(d=>{if(d&&d[0]){map.setView([d[0].lat,d[0].lon],14);marker.setLatLng([d[0].lat,d[0].lon]);}})
.catch(()=>{});
}catch(e){}
}

function placeOrder(){
let n=document.getElementById("name").value;
let p=document.getElementById("phone").value;
let pos=marker.getLatLng();

let productText = cart.map(x=>x.qty+"x "+x.name).join(", ");
let totalPrice = cart.reduce((a,b)=>a+(b.qty*b.price),0);

let order={name:n,phone:p,items:[...cart],lat:pos.lat,lng:pos.lng};
orders.push(order);

let smsMessage =
"NEW ORDER\n"+
"Name: "+n+"\n"+
"Phone: "+p+"\n"+
"Products: "+productText+"\n"+
"Total: "+totalPrice;

fetch("http://localhost:3000/send-sms",{
method:"POST",
headers:{"Content-Type":"application/json"},
body:JSON.stringify({order,ownerPhone:OWNER_PHONE,message:smsMessage})
}).catch(()=>{});

cart=[];
hide("checkoutBox");
renderOrders();
render();
}

function openLogin(){show("loginBox");}
function closeLogin(e){if(e.target.id=="loginBox")hide("loginBox");}

function loginOwner(){let u=document.getElementById("user").value;let p=document.getElementById("pass").value;if(u===ADMIN_USER&&p===ADMIN_PASS){isOwner=true;hide("loginBox");show("ownerBox");showTab('add');initOwnerMap();renderOrders();}else alert("Wrong password");}

function logoutOwner(){isOwner=false;document.getElementById("user").value="";document.getElementById("pass").value="";hide("ownerBox");}

function showTab(t){['add','orders'].forEach(x=>document.getElementById('tab-'+x).classList.add('hidden'));document.getElementById('tab-'+t).classList.remove('hidden');}

function focusOrder(lat,lng){ownerMap.setView([lat,lng],18);}

function initOwnerMap(){
if(ownerMap){setTimeout(()=>ownerMap.invalidateSize(),200);return;}
let sat=L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',{maxZoom:19});
let labels=L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/{z}/{y}/{x}',{maxZoom:19});
let hybrid=L.layerGroup([sat,labels]);
let street=L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19});
ownerMap=L.map('ownerMap',{layers:[hybrid]}).setView([9.03,38.74],13);
L.control.layers({"🛰 Satellite HD":sat,"🛰 Hybrid":hybrid,"🗺 Street":street}).addTo(ownerMap);
}

function renderOrders(){
if(!isOwner)return;
ownerMap.invalidateSize();
orderMarkers.forEach(m=>ownerMap.removeLayer(m));
orderMarkers=[];

let h="";
orders.forEach((o,i)=>{
if(!o.lat||!o.lng)return;

let productText = o.items.map(x=>x.qty+"x "+x.name).join(", ");
let totalPrice = o.items.reduce((a,b)=>a+(b.qty*b.price),0);

let m=L.marker([o.lat,o.lng]).addTo(ownerMap);
orderMarkers.push(m);

m.bindPopup(`<b>${o.name}</b><br>${o.phone}<br>${productText}<br>Total: ${totalPrice}`);

h+=`<div class='orderCard' onclick='focusOrder(${o.lat},${o.lng})'>
<b>${o.name}</b><br>
${o.phone}<br>
📦 Products: ${productText}<br>
💰 Total: ${totalPrice}<br>
<button class='smallBtn' onclick='event.stopPropagation();deleteOrder(${i})'>🗑</button>
</div>`;
});

document.getElementById("orderList").innerHTML=h;
}

function deleteOrder(i){orders.splice(i,1);renderOrders();}
function renderDeleteList(){let h="";items.forEach((p,i)=>{h+=`<div>${p.name} - ${p.price} <button onclick='deleteProduct(${i})'>Delete</button></div>`;});document.getElementById("deleteList").innerHTML=h;}
function deleteProduct(i){items.splice(i,1);render();}
function addProduct(){let file=document.getElementById("pfile").files[0];let url=document.getElementById("pimg").value;let name=document.getElementById("pname").value;let price=Number(document.getElementById("pprice").value);function push(img){items.push({name,price,img});render();}if(file){let r=new FileReader();r.onload=e=>push(e.target.result);r.readAsDataURL(file);}else if(url){push(url);}
}

render();
</script>
</body>
</html>
