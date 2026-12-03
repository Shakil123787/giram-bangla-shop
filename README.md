
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Giram Bangla Shop</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f5f7f5;color:#222}
header{background:#087c46;color:white;padding:15px;display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.logo{font-size:20px;font-weight:bold}
.header-actions{display:flex;gap:8px}
button{background:#087c46;color:white;border:0;padding:10px 13px;border-radius:7px;cursor:pointer;font-size:14px}
header button{background:white;color:#087c46}
.search{padding:18px}
input,textarea,select{width:100%;padding:12px;border:1px solid #ddd;border-radius:9px;font-size:16px;margin:6px 0 12px}
textarea{min-height:75px}
.banner{margin:5px 15px;padding:28px 15px;background:#087c46;color:white;text-align:center;border-radius:14px}
.banner h1{font-size:26px}
h2{margin:22px 15px 12px}
.categories,.products{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;padding:0 15px}
.cat,.product,.panel{background:white;padding:15px;border-radius:12px;text-align:center}
.cat{font-weight:bold}
.product img{width:100%;height:120px;object-fit:contain}
.price{color:#087c46;font-weight:bold}
.product button{width:100%}
footer{background:#153b2a;color:white;text-align:center;padding:25px;margin-top:25px}
.panel{margin:18px 15px;text-align:left}
.hidden{display:none!important}
.row{display:flex;gap:8px;flex-wrap:wrap}
.small{font-size:13px;color:#666}
.product-admin,.order{border-top:1px solid #eee;padding:12px 0}
.danger{background:#b42318}
.secondary{background:#555}
#notice{margin:12px 15px;padding:10px;border-radius:8px;background:#fff3cd;display:none}
@media(min-width:700px){.categories,.products{grid-template-columns:repeat(4,1fr)}main{max-width:1100px;margin:auto}}
</style>
</head>
<body>
<header>
<div class="logo">🛍️ Giram Bangla Shop</div>
<div class="header-actions">
<button onclick="showCart()">🛒 Cart (<span id="count">0</span>)</button>
<button onclick="showAdmin()">Admin Login</button>
</div>
</header>
<main>
<div class="search"><input id="search" placeholder="পণ্য খুঁজুন..." oninput="findProduct()"></div>
<div class="banner">
<h1>স্বাগতম Giram Bangla Shop-এ</h1>
<p>সব ধরনের পণ্য এখন এক জায়গায়!</p>
<p>সহজ কেনাকাটা • সাশ্রয়ী দাম</p>
</div>
<h2>🛍️ ক্যাটাগরি</h2>
<div class="categories">
<div class="cat">👕<p>পোশাক</p></div>
<div class="cat">📱<p>ইলেকট্রনিক্স</p></div>
<div class="cat">🍯<p>খাবার ও মধু</p></div>
<div class="cat">💄<p>কসমেটিকস</p></div>
<div class="cat">🏠<p>ঘরের জিনিস</p></div>
<div class="cat">🎁<p>অন্যান্য</p></div>
</div>
<h2>🔥 আমাদের পণ্য</h2>
<div id="notice"></div>
<div class="products" id="products"></div>

<section class="panel hidden" id="cartPanel">
<h2>আপনার কার্ট</h2>
<div id="cartItems"></div>
<p><b>মোট: ৳ <span id="cartTotal">0</span></b></p>
<h3>অর্ডার করতে তথ্য দিন</h3>
<form id="orderForm">
<input id="customerName" placeholder="আপনার নাম" required>
<input id="phone" placeholder="মোবাইল নম্বর" required>
<textarea id="address" placeholder="সম্পূর্ণ ঠিকানা" required></textarea>
<button type="submit">অর্ডার নিশ্চিত করুন</button>
</form>
<button class="secondary" onclick="hidePanels()">বন্ধ করুন</button>
</section>

<section class="panel hidden" id="loginPanel">
<h2>🔐 Admin Login</h2>
<p class="small">শুধু অনুমোদিত অ্যাডমিন লগইন করতে পারবেন।</p>
<form id="loginForm">
<input id="adminEmail" type="email" placeholder="আপনার ইমেইল" required>
<input id="adminPassword" type="password" placeholder="পাসওয়ার্ড" required>
<button type="submit">লগইন</button>
</form>
<p id="loginMessage" class="small"></p>
<button class="secondary" onclick="hidePanels()">বন্ধ করুন</button>
</section>

<section class="panel hidden" id="adminPanel">
<div class="row"><h2>⚙️ Admin Dashboard</h2><button class="danger" onclick="logout()">Logout</button></div>
<h3>নতুন পণ্য যোগ করুন</h3>
<form id="productForm">
<input id="pName" placeholder="পণ্যের নাম" required>
<input id="pPrice" type="number" min="0" step="0.01" placeholder="দাম (টাকা)" required>
<input id="pStock" type="number" min="0" placeholder="স্টক" value="0">
<input id="pCategory" placeholder="ক্যাটাগরি">
<input id="pImage" type="url" placeholder="ছবির URL (ঐচ্ছিক)">
<textarea id="pDescription" placeholder="পণ্যের বিবরণ"></textarea>
<button type="submit">পণ্য যোগ করুন</button>
</form>
<h3>পণ্য পরিচালনা</h3><div id="adminProducts"></div>
<h3>অর্ডারসমূহ</h3><div id="orders"></div>
</section>
</main>
<footer><h3>Giram Bangla Shop</h3><p>আপনার বিশ্বস্ত অনলাইন শপ</p><p>© 2026 All Rights Reserved</p></footer>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const SUPABASE_URL="https://kylklzrdrzdziglqfgyq.supabase.co";
const SUPABASE_KEY="sb_publishable_na-3LLpUSSq0G2AASol3aQ_IqadaVOG";
const db=window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
let products=[];
let cart=[];

function notice(message){
 const n=document.getElementById('notice');
 n.textContent=message;n.style.display='block';
}
function hidePanels(){
 ['cartPanel','loginPanel','adminPanel'].forEach(id=>document.getElementById(id).classList.add('hidden'));
}
function showCart(){
 hidePanels();
 document.getElementById('cartPanel').classList.remove('hidden');
 renderCart();
 document.getElementById('cartPanel').scrollIntoView({behavior:'smooth'});
}
function showAdmin(){
 hidePanels();
 document.getElementById('loginPanel').classList.remove('hidden');
 document.getElementById('loginPanel').scrollIntoView({behavior:'smooth'});
 db.auth.getSession().then(async({data})=>{
  if(data.session) await checkAdmin();
 });
}
function findProduct(){
 const q=document.getElementById('search').value.toLowerCase();
 document.querySelectorAll('.product-card').forEach(p=>{
  p.style.display=p.dataset.name.toLowerCase().includes(q)?'block':'none';
 });
}
function renderProducts(){
 const root=document.getElementById('products');
 root.innerHTML='';
 products.forEach(p=>{
  const card=document.createElement('div');
  card.className='product product-card';
  card.dataset.name=p.name||'';
  const img=document.createElement('img');
  img.src=p.image_url||'https://placehold.co/250x150?text=Product';
  img.alt=p.name||'পণ্য';
  const title=document.createElement('h3');title.textContent=p.name;
  const price=document.createElement('p');
  price.className='price';price.textContent='৳ '+Number(p.price||0);
  const desc=document.createElement('p');desc.textContent=p.description||'';
  const btn=document.createElement('button');
  btn.textContent='কার্টে যোগ করুন';btn.onclick=()=>addCart(p);
  card.append(img,title,price,desc,btn);root.appendChild(card);
 });
}
async function loadProducts(){
 const{data,error}=await db.from('products').select('*').order('id',{ascending:false});
 if(error){notice('পণ্য লোড হয়নি: '+error.message);return;}
 products=data||[];
 if(!products.length){
  products=[
   {id:'demo1',name:'টি-শার্ট',price:350,image_url:'https://placehold.co/250x150?text=T-Shirt',description:''},
   {id:'demo2',name:'হেডফোন',price:550,image_url:'https://placehold.co/250x150?text=Headphone',description:''},
   {id:'demo3',name:'খাঁটি মধু',price:600,image_url:'https://placehold.co/250x150?text=Honey',description:''},
   {id:'demo4',name:'কসমেটিকস',price:450,image_url:'https://placehold.co/250x150?text=Beauty',description:''}
  ];
  notice('এগুলো নমুনা পণ্য। Admin Login করে নিজের পণ্য যোগ করুন।');
 }
 renderProducts();
}
function addCart(p){
 if(String(p.id).startsWith('demo')){
  notice('অর্ডার নেওয়ার আগে Admin Panel থেকে পণ্য যোগ করুন।');return;
 }
 const found=cart.find(x=>x.id===p.id);
 if(found)found.quantity++;
 else cart.push({...p,quantity:1});
 document.getElementById('count').textContent=cart.reduce((s,x)=>s+x.quantity,0);
}
function renderCart(){
 const root=document.getElementById('cartItems');root.innerHTML='';
 cart.forEach((p,i)=>{
  const line=document.createElement('p');
  line.textContent=p.name+' × '+p.quantity+' — ৳ '+(Number(p.price)*p.quantity);
  const remove=document.createElement('button');
  remove.className='danger';remove.textContent='বাদ দিন';
  remove.onclick=()=>{
   cart.splice(i,1);renderCart();
   document.getElementById('count').textContent=cart.reduce((s,x)=>s+x.quantity,0);
  };
  line.append(' ',remove);root.appendChild(line);
 });
 document.getElementById('cartTotal').textContent=cart.reduce((s,x)=>s+Number(x.price)*x.quantity,0);
}
document.getElementById('orderForm').addEventListener('submit',async e=>{
 e.preventDefault();
 if(!cart.length){alert('আপনার কার্ট খালি।');return;}
 const total=cart.reduce((s,x)=>s+Number(x.price)*x.quantity,0);
 const payload={
  customer_name:document.getElementById('customerName').value,
  phone:document.getElementById('phone').value,
  address:document.getElementById('address').value,
  total,status:'pending',
  items:cart.map(x=>({id:x.id,name:x.name,price:x.price,quantity:x.quantity}))
 };
 const{error}=await db.from('orders').insert(payload);
 if(error){alert('অর্ডার পাঠানো যায়নি: '+error.message);return;}
 alert('আপনার অর্ডার গ্রহণ করা হয়েছে। ধন্যবাদ!');
 cart=[];document.getElementById('count').textContent='0';
 e.target.reset();renderCart();
});
document.getElementById('loginForm').addEventListener('submit',async e=>{
 e.preventDefault();
 const msg=document.getElementById('loginMessage');
 msg.textContent='লগইন হচ্ছে...';
 const{error}=await db.auth.signInWithPassword({
  email:document.getElementById('adminEmail').value,
  password:document.getElementById('adminPassword').value
 });
 if(error){msg.textContent='লগইন হয়নি: '+error.message;return;}
 await checkAdmin();
});
async function checkAdmin(){
 const{data,error}=await db.rpc('is_admin');
 if(error||data!==true){
  await db.auth.signOut();
  document.getElementById('loginPanel').classList.remove('hidden');
  document.getElementById('loginMessage').textContent='এই অ্যাকাউন্ট Admin হিসেবে অনুমোদিত নয়।';
  return;
 }
 hidePanels();
 document.getElementById('adminPanel').classList.remove('hidden');
 await loadAdminProducts();await loadOrders();
 document.getElementById('adminPanel').scrollIntoView({behavior:'smooth'});
}
async function logout(){
 await db.auth.signOut();hidePanels();alert('লগআউট হয়েছে।');
}
document.getElementById('productForm').addEventListener('submit',async e=>{
 e.preventDefault();
 const p={
  name:document.getElementById('pName').value,
  price:Number(document.getElementById('pPrice').value),
  stock:Number(document.getElementById('pStock').value||0),
  category:document.getElementById('pCategory').value,
  image_url:document.getElementById('pImage').value||null,
  description:document.getElementById('pDescription').value
 };
 const{error}=await db.from('products').insert(p);
 if(error){alert('পণ্য যোগ হয়নি: '+error.message);return;}
 e.target.reset();await loadProducts();await loadAdminProducts();
 alert('পণ্য যোগ হয়েছে।');
});
async function loadAdminProducts(){
 const root=document.getElementById('adminProducts');
 root.innerHTML='লোড হচ্ছে...';
 const{data,error}=await db.from('products').select('*').order('id',{ascending:false});
 if(error){root.textContent=error.message;return;}
 root.innerHTML='';
 (data||[]).forEach(p=>{
  const d=document.createElement('div');d.className='product-admin';
  const t=document.createElement('b');
  t.textContent=p.name+' — ৳ '+p.price+' (স্টক: '+p.stock+')';
  const del=document.createElement('button');
  del.className='danger';del.textContent='মুছুন';
  del.onclick=async()=>{
   if(!confirm('এই পণ্যটি মুছবেন?'))return;
   const{error}=await db.from('products').delete().eq('id',p.id);
   if(error)alert(error.message);
   else{await loadProducts();await loadAdminProducts();}
  };
  d.append(t,document.createTextNode(' '),del);root.appendChild(d);
 });
}
async function loadOrders(){
 const root=document.getElementById('orders');
 root.innerHTML='লোড হচ্ছে...';
 const{data,error}=await db.from('orders').select('*').order('id',{ascending:false});
 if(error){root.textContent='অর্ডার লোড হয়নি: '+error.message;return;}
 root.innerHTML='';
 if(!data.length){root.textContent='এখনো কোনো অর্ডার নেই।';return;}
 data.forEach(o=>{
  const d=document.createElement('div');d.className='order';
  const info=document.createElement('p');
  info.textContent='#'+o.id+' | '+o.customer_name+' | '+o.phone+' | ৳ '+o.total+' | '+o.address;
  const status=document.createElement('select');
  ['pending','confirmed','shipped','delivered','cancelled'].forEach(s=>{
   const op=document.createElement('option');op.value=s;op.textContent=s;status.appendChild(op);
  });
  status.value=o.status;
  const save=document.createElement('button');
  save.textContent='স্ট্যাটাস সংরক্ষণ';
  save.onclick=async()=>{
   const{error}=await db.from('orders').update({status:status.value}).eq('id',o.id);
   if(error)alert(error.message);else alert('অর্ডারের অবস্থা আপডেট হয়েছে।');
  };
  d.append(info,status,save);root.appendChild(d);
 });
}
loadProducts();
</script>
</body>
</html>
