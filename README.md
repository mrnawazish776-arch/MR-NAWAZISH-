<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#991b1b">
<title>STAR CHIKEN | Fresh Chicken Online</title>
<style>
:root{--red:#991b1b;--dark:#241717;--cream:#fffaf3;--gold:#f4b942;--muted:#6b625c}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--cream);color:var(--dark)}
header{background:var(--dark);color:#fff;padding:15px 5%;display:flex;align-items:center;justify-content:space-between;gap:15px;position:sticky;top:0;z-index:5}
.brand{font-size:25px;font-weight:900;letter-spacing:1px}.brand span{color:var(--gold)}.developer-credit{font-size:12px;color:#f4b942;font-weight:700;text-align:right;margin-left:auto;margin-right:12px}nav a{color:#fff;text-decoration:none;margin-left:18px;font-weight:700;font-size:14px}
.hero{padding:65px 6%;background:linear-gradient(90deg,rgba(30,15,15,.9),rgba(30,15,15,.35)),url('https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=1600&q=85') center/cover;color:white}
.hero h1{font-size:clamp(34px,6vw,60px);max-width:650px;margin:0 0 12px}.hero p{font-size:18px;max-width:520px;line-height:1.5}.hero button,.btn{border:0;border-radius:9px;padding:13px 19px;background:var(--gold);color:#25180a;font-weight:800;cursor:pointer}
section{padding:38px 5%}.section-title{text-align:center;margin:0 0 8px;font-size:30px}.sub{text-align:center;color:var(--muted);margin:0 0 25px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px;max-width:1100px;margin:auto}
.card{background:white;border-radius:15px;overflow:hidden;box-shadow:0 5px 18px #351b1b12;border:1px solid #eee}.card img{width:100%;height:175px;object-fit:cover;background:#eee}.card-content{padding:15px}.card h3{margin:0 0 7px}.price{color:var(--red);font-weight:900;font-size:19px}.card p{color:var(--muted);font-size:13px;min-height:30px}.add{width:100%;background:var(--red);color:#fff;border:0;border-radius:8px;padding:11px;font-weight:800;cursor:pointer}
.layout{max-width:1000px;margin:auto;display:grid;grid-template-columns:1.1fr .9fr;gap:20px}.panel{background:white;padding:20px;border-radius:14px;box-shadow:0 5px 18px #351b1b10}.panel h2{margin-top:0}.cart-row{display:flex;justify-content:space-between;align-items:center;gap:10px;border-bottom:1px solid #eee;padding:10px 0}.qty button{border:0;background:#f2e6df;padding:5px 10px;border-radius:6px;cursor:pointer}.total{font-size:22px;font-weight:900;color:var(--red);display:flex;justify-content:space-between;margin-top:16px}
input,textarea{width:100%;padding:12px;border:1px solid #ddd;border-radius:8px;margin:7px 0 13px;font:inherit}label{font-size:14px;font-weight:700}.checkout{width:100%;background:#168344;color:white;border:0;padding:14px;border-radius:9px;font-weight:900;font-size:16px;cursor:pointer}.note{font-size:12px;color:var(--muted);line-height:1.5}

html{scroll-behavior:smooth}
body{overflow-x:hidden}
header{box-shadow:0 8px 25px #160b0b30;backdrop-filter:blur(10px)}
.brand{transition:transform .3s ease}
.brand:hover{transform:translateY(-2px) scale(1.02)}
nav a{position:relative;transition:color .25s ease}
nav a:after{content:"";position:absolute;left:0;bottom:-7px;width:0;height:2px;background:var(--gold);transition:width .25s ease}
nav a:hover{color:var(--gold)}
nav a:hover:after{width:100%}
.hero{position:relative;isolation:isolate;animation:heroReveal .9s ease both}
.hero h1{animation:riseIn .8s .12s both}
.hero p{animation:riseIn .8s .25s both}
.hero button{animation:riseIn .8s .38s both;transition:transform .25s,box-shadow .25s}
.hero button:hover,.btn:hover{transform:translateY(-3px);box-shadow:0 10px 24px #0003}
.card{transition:transform .3s ease,box-shadow .3s ease}
.card:hover{transform:translateY(-8px);box-shadow:0 16px 35px #351b1b20}
.card img{transition:transform .55s ease}
.card:hover img{transform:scale(1.06)}
.card-content{position:relative}
.add,.checkout{transition:transform .2s ease,filter .2s ease,box-shadow .2s ease}
.add:hover,.checkout:hover{transform:translateY(-2px);filter:brightness(1.08);box-shadow:0 8px 18px #0002}
.panel{transition:box-shadow .3s ease,transform .3s ease}
.panel:hover{box-shadow:0 12px 28px #351b1b16}
input,textarea{transition:border-color .2s,box-shadow .2s}
input:focus,textarea:focus{outline:none;border-color:var(--red);box-shadow:0 0 0 3px #991b1b18}
section{animation:sectionIn .7s ease both}
@keyframes riseIn{from{opacity:0;transform:translateY(22px)}to{opacity:1;transform:translateY(0)}}
@keyframes heroReveal{from{filter:brightness(.7)}to{filter:brightness(1)}}
@keyframes sectionIn{from{opacity:.65;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
@media(prefers-reduced-motion:reduce){*,*:before,*:after{scroll-behavior:auto!important;animation:none!important;transition:none!important}}
footer{background:var(--dark);color:white;text-align:center;padding:25px 15px}
footer p{color:#ddd}
@media(max-width:700px){header{flex-wrap:wrap}nav{width:100%;display:flex;justify-content:space-between}nav a{margin:0}.layout{grid-template-columns:1fr}.hero{padding:48px 6%}}
</style>
</head>
<body>
<header>
  <div class="brand">⭐ STAR <span>CHIKEN</span></div>
  <div class="developer-credit">Developed by MR NAWAZISH</div>
  <nav><a href="#home">Home</a><a href="#products">Products</a><a href="#order">My Cart 🛒 <span id="cartCount">0</span></a></nav>
</header>

<main>
<section class="hero" id="home">
  <h1>Delicious Cooked Chicken, Delivered with Care!</h1>
  <p>STAR CHIKEN par fresh bana hua chicken order karein. Apni pasand ka dish cart mein add karein aur WhatsApp par order bhejein.</p>
  <button onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">Shop Now</button>
</section>

<section id="products">
  <h2 class="section-title">Our Chicken Menu</h2>
  <p class="sub">Yahan sirf ready-to-eat, bana hua chicken milta hai — raw chicken ya meat nahi.</p>
  <div class="products" id="productList"></div>
</section>

<section id="order">
  <h2 class="section-title">Your Order</h2>
  <p class="sub">Review your cart and enter your delivery information.</p>
  <div class="layout">
    <div class="panel">
      <h2>🛒 Your Shopping Cart</h2>
      <div id="cartItems">Your cart is empty. Add items from the menu to get started.</div>
      <div class="total"><span>Total</span><span id="total">₹0</span></div>
      <p class="note">Any applicable delivery charges will be confirmed by the shop.</p>
    </div>
    <div class="panel">
      <h2>Delivery Information</h2>
      <form id="orderForm">
        <label for="customerName">Enter Name.</label>
        <input id="customerName" required placeholder="Enter your full name">
        <label for="customerPhone">Mobile Number.</label>
        <input id="customerPhone" type="tel" required pattern="[0-9]{10}" maxlength="10" placeholder="Enter your 10-digit mobile number">
        <label for="customerAddress">Delivery Address.</label>
        <textarea id="customerAddress" rows="3" required placeholder="House / Street, Area, City"></textarea>
        <label for="customerNote">Order Notes (Optional)</label>
        <textarea id="customerNote" rows="2" placeholder="Any special instructions for your order"></textarea>
        <button class="checkout" type="submit">PLACE ORDER ON WHATSAPP</button>
      </form>
      <p class="note">WhatsApp will open with your order details. Please review and tap Send to confirm.</p>
    </div>
  </div>
</section>
</main>

<footer>
  <div class="brand">⭐ STAR <span>CHIKEN</span></div>
  <p>Freshly Cooked Chicken | Quality | Customer Satisfaction</p>
  <p><strong>Address:</strong> Chauhan Market, Modipuram, Meerut, Uttar Pradesh</p>
  <p class="developer-credit" style="margin:8px auto;text-align:center">Developed by MR NAWAZISH</p>
  <p>Online orders via WhatsApp: +91 8757181045</p>
  <small>© <span id="year"></span> STAR CHIKEN. All rights reserved.</small>
</footer>

<script>
// Yahan product ke naam aur rates apne hisaab se badal sakte hain.
// Filhaal diye gaye rates sirf sample hain.
const products = [
  {id:1,name:"Fried Chicken",price:null,unit:"plate",desc:"Freshly prepared crispy fried chicken",img:"https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=700&q=80"},
  {id:2,name:"Chicken Roll",price:null,unit:"piece",desc:"Tasty chicken filling wrapped in a soft roll",img:"https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=700&q=80"},
  {id:3,name:"Gravy Chicken",price:null,unit:"plate",desc:"Cooked chicken served in flavourful gravy",img:"https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?auto=format&fit=crop&w=700&q=80"},
  {id:4,name:"Chicken Masala",price:null,unit:"plate",desc:"Spicy, freshly cooked chicken masala",img:"https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?auto=format&fit=crop&w=700&q=80"}
];
const cart = {};
const WHATSAPP_NUMBER = "918757181045";

function renderProducts(){
  document.getElementById("productList").innerHTML = products.map(p => `
    <article class="card">
      <img src="${p.img}" alt="${p.name}" loading="lazy">
      <div class="card-content">
        <h3>${p.name}</h3>
        <div class="price">${p.price === null ? "Price on request" : `₹${p.price} / ${p.unit}`}</div>
        <p>${p.desc}</p>
        <button class="add" onclick="addToCart(${p.id})">Add to Cart</button>
      </div>
    </article>`).join("");
}
function addToCart(id){cart[id]=(cart[id]||0)+1;renderCart()}
function changeQty(id,delta){cart[id]=(cart[id]||0)+delta;if(cart[id]<=0)delete cart[id];renderCart()}
function renderCart(){
  const entries=products.filter(p=>cart[p.id]);
  let total=0,count=0;
  entries.forEach(p=>{if(p.price !== null) total+=p.price*cart[p.id];count+=cart[p.id]});
  document.getElementById("cartCount").textContent=count;
  document.getElementById("total").textContent=entries.some(p=>p.price===null)?"Confirm on WhatsApp":"₹"+total;
  document.getElementById("cartItems").innerHTML=entries.length?entries.map(p=>`
    <div class="cart-row">
      <div><strong>${p.name}</strong><br><small>${p.price === null ? "Price to be confirmed" : `₹${p.price} × ${cart[p.id]} ${p.unit}`}</small></div>
      <div class="qty">
        <button type="button" onclick="changeQty(${p.id},-1)">−</button>
        <strong>${cart[p.id]}</strong>
        <button type="button" onclick="changeQty(${p.id},1)">+</button>
      </div>
    </div>`).join(""):"Your cart is empty. Add items from the menu to get started.";
}
document.getElementById("orderForm").addEventListener("submit",function(e){
  e.preventDefault();
  const entries=products.filter(p=>cart[p.id]);
  if(!entries.length){alert("Please add at least one item to your cart.");return;}
  const name=document.getElementById("customerName").value.trim();
  const phone=document.getElementById("customerPhone").value.trim();
  const address=document.getElementById("customerAddress").value.trim();
  const note=document.getElementById("customerNote").value.trim();
  if(!/^[0-9]{10}$/.test(phone)){alert("Kripya Enter your 10-digit mobile number dalein.");return;}
  const total=entries.reduce((sum,p)=>sum+p.price*cart[p.id],0);
  const lines=entries.map(p=>`${p.name}: ${cart[p.id]} kg × ₹${p.price} = ₹${p.price*cart[p.id]}`);
  const message=`*STAR CHIKEN - NEW ORDER*%0A%0A`+
    `Name: ${name}%0AMobile: ${phone}%0AAddress: ${address}%0A%0A`+
    `*Products:*%0A${lines.map(encodeURIComponent).join("%0A")}%0A%0A`+
    (hasUnpriced?`*Total: To be confirmed by shop*%0A`:`*Total: ₹${total}*%0A`)+
    (note?`Note: ${encodeURIComponent(note)}%0A`:"");
  window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${message}`,"_blank");
});
document.getElementById("year").textContent=new Date().getFullYear();
renderProducts();renderCart();
</script>
</body>
</html>
