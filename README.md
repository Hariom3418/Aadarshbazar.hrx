# Aadarshbazar.hrxaadarshbazar-store
│
├── frontend
│   ├── index.html
│   ├── product.html
│   ├── cart.html
│   ├── style.css
│   └── app.js
│
├── backend
│   ├── server.js
│   └── database.js
│
└── products.json<!DOCTYPE html>
<html>
<head>
<title>Aadarsh Bazar</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<header class="header">
<h1>Aadarsh Bazar</h1>

<nav>
<a href="#">Home</a>
<a href="#">Shirts</a>
<a href="#">T-Shirts</a>
<a href="#">New Arrivals</a>
<a href="#">Cart</a>
</nav>

</header>

<section class="hero">
<h2>Premium Fashion Store</h2>
<p>Discover New Styles</p>
</section>

<section class="products">

<div class="product">
<img src="shirt1.jpg">
<h3>Casual Shirt</h3>
<p>₹1999</p>
<button onclick="addToCart()">Add to Cart</button>
</div>

<div class="product">
<img src="shirt2.jpg">
<h3>Polo T-Shirt</h3>
<p>₹1499</p>
<button onclick="addToCart()">Add to Cart</button>
</div>

<div class="product">
<img src="shirt3.jpg">
<h3>Formal Shirt</h3>
<p>₹1799</p>
<button onclick="addToCart()">Add to Cart</button>
</div>

</section>

</body>
</html>body{
font-family:Arial;
margin:0;
background:#f4f4f4;
}

.header{
display:flex;
justify-content:space-between;
padding:20px;
background:black;
color:white;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
}

.hero{
height:400px;
background:#222;
color:white;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
}

.products{
display:flex;
flex-wrap:wrap;
justify-content:center;
}

.product{
background:white;
width:250px;
margin:20px;
padding:15px;
border-radius:10px;
box-shadow:0 0 10px rgba(0,0,0,0.2);
}

.product img{
width:100%;
}

button{
background:black;
color:white;
border:none;
padding:10px;
cursor:pointer;
}let cart=[];

function addToCart(){
alert("Product added to cart");
}const express=require("express");
const app=express();

app.get("/products",(req,res)=>{
res.send("Product list");
});

app.listen(3000,()=>{
console.log("Server running");
});
