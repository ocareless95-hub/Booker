  <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Booker Pro</title>
<style>
body{font-family:Segoe UI,sans-serif;margin:0;background:#f5f7fb}
header{background:#111827;color:#fff;padding:15px;display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px}
.logo{font-size:28px;font-weight:bold;color:#facc15}
.btn{background:#2563eb;color:#fff;border:none;padding:10px 14px;border-radius:8px;cursor:pointer}
.remove{background:#dc2626;color:#fff;border:none;padding:8px 12px;border-radius:6px;cursor:pointer}
.container{max-width:1200px;margin:auto;padding:20px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}
.card{background:#fff;padding:15px;border-radius:12px;box-shadow:0 2px 10px rgba(0,0,0,.1)}
.card img{width:100%;height:220px;object-fit:cover}
#adminPanel,#checkout,#myOrders,#ordersPanel{display:none;background:#fff;padding:20px;border-radius:12px;margin:15px 0}
input,textarea{width:100%;padding:10px;margin:6px 0;box-sizing:border-box}
#cart{position:fixed;right:0;top:0;width:320px;height:100%;background:#fff;padding:15px;overflow:auto;display:none;box-shadow:-3px 0 10px rgba(0,0,0,.2)}
.hero{background:linear-gradient(135deg,#2563eb,#1d4ed8);color:white;padding:40px;border-radius:15px;margin-bottom:20px;text-align:center}
.dark{background:#111827;color:#fff}
.dark .card,.dark #adminPanel,.dark #checkout,.dark #myOrders,.dark #ordersPanel{background:#1f2937;color:#fff}
</style>
</head>
<body>
<header>
<div class="logo">📚 Booker Pro</div>
<div>
<button class="btn" onclick="toggleTheme()">🌙</button>
<button class="btn" onclick="showAdmin()">Admin</button>
<button class="btn" onclick="openOrders()">My Orders</button>
<button class="btn" onclick="toggleCart()">Cart (<span id="count">0</span>)</button>
</div>
</header>

<div class="container">
<div class="hero">
<h1>Professional Online Book Store</h1>
<p>Search, Order, Track & Manage Books</p>
</div>

<input id="search" placeholder="Search books..." onkeyup="renderBooks()">

<div id="adminPanel">
<h2>Admin Panel</h2>
<input id="bookName" placeholder="Book Name">
<input id="bookPrice" type="number" placeholder="Price">
<input id="bookImage" type="file">
<button class="btn" onclick="addBook()">Add Book</button>
<button class="btn" onclick="viewOrders()">View Orders</button>
</div>

<div id="ordersPanel"></div>

<div id="checkout">
<h2>Checkout</h2>
<input id="cname" placeholder="Name">
<input id="cphone" placeholder="Phone">
<input id="cflat" placeholder="House No">
<textarea id="caddress" placeholder="Address"></textarea>
<input id="ccity" placeholder="City">
<input id="cpin" placeholder="PIN">
<button class="btn" onclick="placeOrder()">Place Order</button>
</div>

<div id="myOrders">
<h2>My Orders</h2>
<input id="searchPhone" placeholder="Phone Number">
<button class="btn" onclick="showMyOrders()">View Orders</button>
<div id="myOrdersList"></div>
</div>

<div id="books" class="grid"></div>
</div>

<div id="cart">
<button class="btn" onclick="toggleCart()">Close</button>
<h3>Cart</h3>
<div id="cartItems"></div>
<h4>Total ₹<span id="total">0</span></h4>
</div>

<script>
let books=JSON.parse(localStorage.getItem("books")||"[]");
let cart=JSON.parse(localStorage.getItem("cart")||"[]");
let orders=JSON.parse(localStorage.getItem("orders")||"[]");

if(!books.length){
books=[
{name:"Atomic Habits",price:399,image:"https://picsum.photos/300/200?1"},
{name:"Rich Dad Poor Dad",price:299,image:"https://picsum.photos/300/200?2"}
];
}

function save(){
localStorage.setItem("books",JSON.stringify(books));
localStorage.setItem("cart",JSON.stringify(cart));
localStorage.setItem("orders",JSON.stringify(orders));
}

function toggleTheme(){document.body.classList.toggle("dark")}

function showAdmin(){
if(prompt("Password")=="bookr100")
document.getElementById("adminPanel").style.display="block";
}

function addBook(){
let f=bookImage.files[0];
if(!f)return alert("Select image");
let r=new FileReader();
r.onload=e=>{
books.push({name:bookName.value,price:Number(bookPrice.value),image:e.target.result});
save();renderBooks();
}
r.readAsDataURL(f);
}

function renderBooks(){
let q=document.getElementById("search").value.toLowerCase();
books.innerHTML="";
window.books.forEach((b,i)=>{
if(!b.name.toLowerCase().includes(q)) return;
document.getElementById("books").innerHTML+=`
<div class="card">
<img src="${b.image}">
<h3>${b.name}</h3>
<p>₹${b.price}</p>
<button class="btn" onclick="addToCart(${i})">Add Cart</button>
<button class="btn" onclick="buyNow(${i})">Buy Now</button>
<button class="remove" onclick="deleteBook(${i})">Delete</button>
</div>`;
});
}

function deleteBook(i){
if(prompt("Password")!="bookr100") return;
books.splice(i,1);save();renderBooks();
}

function addToCart(i){cart.push(books[i]);save();renderCart();}

function renderCart(){
let t=0,h="";
cart.forEach((c,i)=>{
t+=c.price;
h+=`<p>${c.name} ₹${c.price}
<button onclick="cart.splice(${i},1);save();renderCart()">X</button></p>`;
});
cartItems.innerHTML=h;
total.innerText=t;
count.innerText=cart.length;
}

let currentBook=null;
function buyNow(i){
currentBook=books[i];
checkout.style.display="block";
window.scrollTo(0,0);
}

function placeOrder(){
let o={
orderId:"ORD"+Date.now(),
book:currentBook?currentBook.name:"Cart Order",
name:cname.value,
phone:cphone.value,
flat:cflat.value,
address:caddress.value,
city:ccity.value,
pin:cpin.value,
status:"Pending",
date:new Date().toLocaleString()
};
orders.push(o);
save();
alert("Order Placed. ID: "+o.orderId);
checkout.style.display="none";
}

function openOrders(){
myOrders.style.display="block";
window.scrollTo(0,0);
}

function showMyOrders(){
let phone=searchPhone.value;
let list=orders.filter(x=>x.phone==phone);
myOrdersList.innerHTML=list.length?list.map(o=>`
<div class="card">
<b>${o.book}</b><br>
ID: ${o.orderId}<br>
Status: ${o.status}<br>
${o.status=="Pending"?`<button class="remove" onclick="cancelOrder('${o.orderId}')">Cancel</button>`:""}
</div>`).join(""):"No orders found";
}

function cancelOrder(id){
let o=orders.find(x=>x.orderId==id);
if(o)o.status="Cancelled";
save();showMyOrders();
}

function viewOrders(){
if(prompt("Password")!="bookr100") return;
ordersPanel.style.display="block";
ordersPanel.innerHTML="<h2>Orders</h2>"+orders.map(o=>`
<div class="card">
<b>${o.book}</b><br>
${o.name}<br>${o.phone}<br>
Status: ${o.status}<br>
<button onclick="updateStatus('${o.orderId}','Shipped')">Shipped</button>
<button onclick="updateStatus('${o.orderId}','Delivered')">Delivered</button>
</div>`).join("");
}

function updateStatus(id,s){
let o=orders.find(x=>x.orderId==id);
if(o)o.status=s;
save();viewOrders();
}

function toggleCart(){
let c=document.getElementById("cart");
c.style.display=c.style.display=="block"?"none":"block";
}

renderBooks();renderCart();save();
</script>
</body>
</html>
