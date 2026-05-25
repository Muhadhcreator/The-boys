<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Men T-Shirt Shop</title>

<style>
body{
  margin:0;
  background:#111;
  font-family:Arial;
  color:#aaa;
}

header{
  text-align:center;
  padding:20px;
  font-size:30px;
  font-weight:900;
  color:white;
}

.grid{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:12px;
  padding:12px;
}

.card{
  background:#1c1c1c;
  border-radius:12px;
  overflow:hidden;
  text-decoration:none;
  color:white;
}

.card img{
  width:100%;
  height:150px;
  object-fit:cover;
  display:block;
}

.name{
  text-align:center;
  padding:6px;
  font-size:14px;
}

.price{
  text-align:center;
  padding-bottom:10px;
  font-weight:bold;
}
</style>
</head>

<body>

<header>MEN T-SHIRT</header>

<div class="grid" id="grid"></div>

<script>
const products = [
  {id:1, name:"Black Wave", price:999, img:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab"},
  {id:2, name:"Urban Grey", price:799, img:"https://images.unsplash.com/photo-1520975954732-35dd22299614"},
  {id:3, name:"Street King", price:899, img:"https://images.unsplash.com/photo-1521335629791-ce4aec67dd49"},
  {id:4, name:"Dark Shadow", price:1099, img:"https://images.unsplash.com/photo-1503341504253-dff4815485f1"},
  {id:5, name:"White Classic", price:699, img:"https://images.unsplash.com/photo-1520975682031-ae49a6f8c5e0"},
  {id:6, name:"Night Rider", price:950, img:"https://images.unsplash.com/photo-1520975748014-5f8f5f8f5f8f"},
  {id:7, name:"Minimal Black", price:999, img:"https://images.unsplash.com/photo-1520975869011-8f8f8f8f8f8f"},
  {id:8, name:"Grey Force", price:850, img:"https://images.unsplash.com/photo-1520975922284-9f9f9f9f9f9f"},
  {id:9, name:"Alpha Wear", price:1200, img:"https://images.unsplash.com/photo-1520975951234-aaaaaaa"},
  {id:10, name:"Storm Fit", price:899, img:"https://images.unsplash.com/photo-1520975967890-bbbbbb"},
  {id:11, name:"Neo Street", price:999, img:"https://images.unsplash.com/photo-1520975977777-cccccc"},
  {id:12, name:"Bold Edge", price:1050, img:"https://images.unsplash.com/photo-1520975988888-dddddd"}
];

let grid = document.getElementById("grid");

products.forEach(p=>{
  grid.innerHTML += `
  <a class="card" href="product.html?id=${p.id}">
    <img src="${p.img}">
    <div class="name">${p.name}</div>
    <div class="price">Rs. ${p.price}</div>
  </a>`;
});
</script>

</body>
</html>
