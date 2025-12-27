# -GA-shopping-store
<!DOCTYPE html>
<html lang="ur">
<head>
<meta charset="UTF-8">
<title>GA Shopping Store - Admin Panel</title>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<style>
body{font-family:Arial;background:#eee;padding:10px}
table{width:100%;border-collapse:collapse}
td,th{border:1px solid #000;padding:5px;text-align:center}
button{padding:5px 10px;margin:2px}
</style>
</head>
<body>

<h2>Admin Panel - GA Shopping Store</h2>

<table>
<tr>
<th>Product</th><th>Name</th><th>Phone</th><th>City</th>
<th>Home</th><th>Address</th><th>Status</th><th>Action</th>
</tr>
<tbody id="orders"></tbody>
</table>

<script>
// 🔧 اپنا Firebase Config یہاں ڈالیں
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_BUCKET",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();

const ordersBody=document.getElementById("orders");

db.collection("orders").orderBy("timestamp","desc").onSnapshot(snapshot=>{
ordersBody.innerHTML="";
snapshot.forEach(doc=>{
let o=doc.data();
ordersBody.innerHTML+=`
<tr>
<td>${o.product}</td>
<td>${o.name}</td>
<td>${o.phone}</td>
<td>${o.city}</td>
<td>${o.home}</td>
<td>${o.address}</td>
<td>${o.status}</td>
<td>
<button onclick="updateStatus('${doc.id}','Confirmed')">Confirm</button>
<button onclick="updateStatus('${doc.id}','Delivered')">Delivered</button>
<button onclick="updateStatus('${doc.id}','Cancelled')">Cancel</button>
</td>
</tr>`;
});
});

function updateStatus(id,status){
db.collection("orders").doc(id).update({status});
}
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="ur">
<head>
<meta charset="UTF-8">
<title>GA Shopping Store</title>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<style>
body{font-family:Arial;background:#f4f4f4}
.card{background:#fff;width:200px;padding:10px;margin:10px;display:inline-block;text-align:center;border-radius:8px}
img{width:100%;cursor:pointer;border-radius:8px}
button{background:green;color:#fff;border:none;padding:6px;margin-top:5px;border-radius:5px}
</style>
</head>
<body>

<h2>GA Shopping Store</h2>
<div id="products"></div>

<script>
// 🔧 اپنا Firebase Config یہاں ڈالیں
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_BUCKET",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();

// Sample Products
let products=[
{name:"Product 1",price:2000,img:"images/p1.jpg"},
{name:"Product 2",price:2500,img:"images/p2.jpg"}
];

let productsDiv=document.getElementById("products");
productsDiv.innerHTML = products.map((p,i)=>`
<div class="card">
<img src="${p.img}" onclick="order(${i})">
<h4>${p.name}</h4>
<p>Rs ${p.price}</p>
<button onclick="order(${i})">Order</button>
</div>`).join("");

function order(i){
let name=prompt("نام");
let phone=prompt("فون نمبر");
let city=prompt("شہر");
let home=prompt("گھر نمبر");
let address=prompt("پتہ");

// Firebase میں Save
db.collection("orders").add({
product: products[i].name,
price: products[i].price,
name, phone, city, home, address,
status: "Pending",
timestamp: Date.now()
});

// WhatsApp Notification
let msg=`Order:${products[i].name}%0AName:${name}%0APhone:${phone}%0ACity:${city}%0AHome:${home}%0AAddress:${address}`;
window.open("https://wa.me/92XXXXXXXXXX?text="+encodeURIComponent(msg));
}
</script>
</body>
</html>
