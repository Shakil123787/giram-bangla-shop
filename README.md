
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Giram Bangla Shop</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f5f6f2;color:#222}
header{background:#176b45;color:white;padding:20px;text-align:center}
header h1{margin:0}
nav{padding:12px;text-align:center;background:white}
button{border:0;border-radius:7px;padding:10px 15px;background:#176b45;color:white;cursor:pointer;margin:4px}
input,textarea,select{width:100%;padding:12px;margin:7px 0;border:1px solid #ccc;border-radius:7px}
.container{max-width:950px;margin:auto;padding:15px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:15px}
.card,.panel{background:white;padding:15px;border-radius:10px;box-shadow:0 2px 8px #ddd}
.card img{width:100%;height:140px;object-fit:cover;border-radius:7px}
.price{color:#176b45;font-weight:bold}
.panel{margin:15px 0}
.hidden{display:none}
h2{color:#176b45}
.small{font-size:13px;color:#666}
</style>
</head>
<body>

<header>
<h1>Giram Bangla Shop</h1>
<p>আপনার পছন্দের অনলাইন দোকান</p>
</header>

<nav>
<button onclick="showShop()">Home / Shop</button>
<button onclick="showAdmin()">Admin Login</button>
<button onclick="showCart()">Cart (<span id="cartCount">0</span>)</button>
</nav>

<main class="container">

<section id="shop">
<h2>আমাদের পণ্য</h2>
<input id="search" placeholder="পণ্য খুঁজুন..." oninput="renderProducts()">
<div id="products" class="products">পণ্য লোড হচ্ছে...</div>
</section>

<section id="cart" class="hidden">
<div class="panel">
<h2>আপনার Cart</h2>
<div id="cartItems"></div>
<h3 id="cartTotal">মোট: ৳0</h3>
<h3>অর্ডার করতে তথ্য দিন</h3>
<form id="orderForm">
<input id="customer" placeholder="আপনার নাম" required>
<input id="phone" placeholder="মোবাইল নম্বর" required>
<textarea id="address" placeholder="সম্পূর্ণ ঠিকানা" required></textarea>
<button type="submit">অর্ডার নিশ্চিত করুন</button>
</form>
</div>
</section>

<section id="admin" class="hidden">
<div class="panel" id="loginBox">
<h2>Admin Login</h2>
<form id="loginForm">
<input id="email" type="email" placeholder="Admin Email" required>
<input id="password" type="password" placeholder="Password" required>
<button type="submit">Login</button>
</form>
<p class="small">আপনার Supabase Admin account ব্যবহার করুন।</p>
</div>

<div id="adminPanel" class="hidden">
<div class="panel">
<h2>Admin Dashboard</h2>
<button onclick="loadOrders()">অর্ডার দেখুন</button>
<button onclick="logout()">Logout</button>
</div>

<div class="panel">
<h2>নতুন পণ্য যোগ করুন</h2>
<form id="productForm">
<input id="pname" placeholder="পণ্যের নাম" required>
<textarea id="pdesc" placeholder="পণ্যের বিবরণ"></textarea>
<input id="pprice" type="number" min="0" step="0.01" placeholder="দাম" required>
<input id="pstock" type="number" min="0" placeholder="স্টক সংখ্যা" required>
<input id="pimage" type="url" placeholder="ছবির URL (ঐচ্ছিক)">
<input id="pcategory" placeholder="ক্যাটাগরি">
<button type="submit">পণ্য যোগ করুন</button>
</form>
</div>

<div class="panel">
<h2>পণ্য পরিচালনা</h2>
<div id="adminProducts"></div>
</div>

<div class="panel">
<h2>কাস্টমারের অর্ডার</h2>
<div id="orders"></div>
</div>
</div>
</section>
</main>

<script>
const SUPABASE_URL = "https://kylklzrdrzdziglqfgyq.supabase.co";
const SUPABASE_KEY = "sb_publishable_na-3LLpUSSq0G2AASol3aQ_IqadaVOG";
const db = window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);

let products=[];
let cart=[];
let isAdmin=false;

function show(id){
["shop","cart","admin"].forEach(x=>
document.getElementById(x).classList.toggle("hidden",x!==id));
}
function showShop(){show("shop")}
function showCart(){show("cart");renderCart()}
function showAdmin(){show("admin")}

function escapeHTML(s){
return String(s??"").replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
}[c]));
}

async function loadProducts(){
const {data,error}=await db.from("products").select("*").order("id",{ascending:false});
if(error){document.getElementById("products").textContent="পণ্য লোড হয়নি: "+error.message;return}
products=data||[];
renderProducts();
if(isAdmin)renderAdminProducts();
}

function renderProducts(){
const q=document.getElementById("search").value.toLowerCase();
const list=products.filter(p=>(p.name||"").toLowerCase().includes(q));
document.getElementById("products").innerHTML=list.map(p=>`
<div class="card">
${p.image_url?`<img src="${escapeHTML(p.image_url)}" alt="">`:""}
<h3>${escapeHTML(p.name)}</h3>
<p>${escapeHTML(p.description||"")}</p>
<p class="price">৳${Number(p.price).toFixed(2)}</p>
<p class="small">স্টক: ${Number(p.stock||0)}</p>
<button onclick="addCart(${Number(p.id)})">কার্টে যোগ করুন</button>
</div>`).join("")||"কোনো পণ্য পাওয়া যায়নি।";
}

function addCart(id){
const p=products.find(x=>Number(x.id)===id);
if(!p)return;
if(Number(p.stock)<=0){alert("এই পণ্যটি স্টকে নেই");return}
const item=cart.find(x=>Number(x.id)===id);
if(item)item.qty++;
else cart.push({...p,qty:1});
document.getElementById("cartCount").textContent=cart.reduce((s,x)=>s+x.qty,0);
alert("কার্টে যোগ হয়েছে");
}

function renderCart(){
document.getElementById("cartItems").innerHTML=cart.map(p=>`
<p>${escapeHTML(p.name)} × ${p.qty} — ৳${(Number(p.price)*p.qty).toFixed(2)}
<button onclick="removeCart(${Number(p.id)})">বাদ দিন</button></p>`).join("")||"কার্ট খালি।";
document.getElementById("cartTotal").textContent="মোট: ৳"+cart.reduce((s,p)=>s+Number(p.price)*p.qty,0).toFixed(2);
}
function removeCart(id){
cart=cart.filter(p=>Number(p.id)!==id);
document.getElementById("cartCount").textContent=cart.reduce((s,x)=>s+x.qty,0);
renderCart();
}

document.getElementById("orderForm").addEventListener("submit",async e=>{
e.preventDefault();
if(!cart.length){alert("আপনার Cart খালি");return}
const items=cart.map(p=>({id:p.id,name:p.name,price:p.price,qty:p.qty}));
const total=cart.reduce((s,p)=>s+Number(p.price)*p.qty,0);
const order={
customer_name:document.getElementById("customer").value,
phone:document.getElementById("phone").value,
address:document.getElementById("address").value,
total,items,status:"pending"
};
const {error}=await db.from("orders").insert(order);
if(error){alert("অর্ডার হয়নি: "+error.message);return}
alert("আপনার অর্ডার গ্রহণ করা হয়েছে!");
cart=[];
document.getElementById("cartCount").textContent="0";
e.target.reset();
renderCart();
showShop();
});

document.getElementById("loginForm").addEventListener("submit",async e=>{
e.preventDefault();
const {error}=await db.auth.signInWithPassword({
email:document.getElementById("email").value,
password:document.getElementById("password").value
});
if(error){alert("Login হয়নি: "+error.message);return}
await checkAdmin();
});

async function checkAdmin(){
const {data:{user}}=await db.auth.getUser();
if(!user)return;
const {data,error}=await db.from("admin_users").select("user_id").eq("user_id",user.id).maybeSingle();
if(error||!data){alert("এই অ্যাকাউন্ট Admin নয়");await db.auth.signOut();return}
isAdmin=true;
document.getElementById("loginBox").classList.add("hidden");
document.getElementById("adminPanel").classList.remove("hidden");
await loadProducts();
await loadOrders();
}

async function logout(){
await db.auth.signOut();
isAdmin=false;
document.getElementById("loginBox").classList.remove("hidden");
document.getElementById("adminPanel").classList.add("hidden");
showShop();
}

document.getElementById("productForm").addEventListener("submit",async e=>{
e.preventDefault();
if(!isAdmin)return;
const p={
name:document.getElementById("pname").value,
description:document.getElementById("pdesc").value,
price:Number(document.getElementById("pprice").value),
stock:Number(document.getElementById("pstock").value),
image_url:document.getElementById("pimage").value||null,
category:document.getElementById("pcategory").value
};
const {error}=await db.from("products").insert(p);
if(error){alert("পণ্য যোগ হয়নি: "+error.message);return}
alert("পণ্য যোগ হয়েছে!");
e.target.reset();
await loadProducts();
});

function renderAdminProducts(){
document.getElementById("adminProducts").innerHTML=products.map(p=>`
<p><b>${escapeHTML(p.name)}</b> — ৳${p.price} (স্টক ${p.stock})
<button onclick="editProduct(${Number(p.id)})">Edit</button>
<button onclick="deleteProduct(${Number(p.id)})">Delete</button></p>`).join("")||"এখনো পণ্য নেই।";
}

async function editProduct(id){
const p=products.find(x=>Number(x.id)===id);
if(!p)return;
const name=prompt("পণ্যের নাম",p.name);if(name===null)return;
const price=prompt("দাম",p.price);if(price===null)return;
const stock=prompt("স্টক",p.stock);if(stock===null)return;
const {error}=await db.from("products").update({
name,price:Number(price),stock:Number(stock)
}).eq("id",id);
if(error){alert(error.message);return}
await loadProducts();
}

async function deleteProduct(id){
if(!confirm("পণ্যটি মুছে ফেলবেন?"))return;
const {error}=await db.from("products").delete().eq("id",id);
if(error){alert(error.message);return}
await loadProducts();
}

async function loadOrders(){
if(!isAdmin)return;
const {data,error}=await db.from("orders").select("*").order("id",{ascending:false});
if(error){document.getElementById("orders").textContent=error.message;return}
document.getElementById("orders").innerHTML=(data||[]).map(o=>`
<div class="card">
<b>অর্ডার #${o.id}</b>
<p>নাম: ${escapeHTML(o.customer_name)}</p>
<p>ফোন: ${escapeHTML(o.phone)}</p>
<p>ঠিকানা: ${escapeHTML(o.address)}</p>
<p>মোট: ৳${o.total}</p>
<p>পণ্য: ${escapeHTML((o.items||[]).map(i=>i.name+" × "+i.qty).join(", "))}</p>
<select id="status${o.id}">
<option value="pending" ${o.status==="pending"?"selected":""}>Pending</option>
<option value="processing" ${o.status==="processing"?"selected":""}>Processing</option>
<option value="completed" ${o.status==="completed"?"selected":""}>Completed</option>
<option value="cancelled" ${o.status==="cancelled"?"selected":""}>Cancelled</option>
</select>
<button onclick="updateStatus(${Number(o.id)})">Status Save</button>
</div>`).join("")||"এখনো কোনো অর্ডার নেই।";
}

async function updateStatus(id){
const status=document.getElementById("status"+id).value;
const {error}=await db.from("orders").update({status}).eq("id",id);
if(error){alert(error.message);return}
alert("অর্ডারের Status পরিবর্তন হয়েছে");
await loadOrders();
}

db.auth.getSession().then(({data})=>{
if(data.session)checkAdmin();
});
loadProducts();
</script>
</body>
</html>
