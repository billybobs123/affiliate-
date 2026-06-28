<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Top Product Picks</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f5f5f5;
    color:#333;
}

header{
    background:linear-gradient(135deg,#0077ff,#00bfff);
    color:white;
    text-align:center;
    padding:80px 20px;
}

header h1{
    font-size:3rem;
}

header p{
    margin-top:15px;
    font-size:1.2rem;
}

.btn{
    display:inline-block;
    margin-top:30px;
    padding:15px 30px;
    background:white;
    color:#0077ff;
    text-decoration:none;
    border-radius:8px;
    font-weight:bold;
    transition:.3s;
}

.btn:hover{
    background:#eee;
}

.products{
    max-width:1200px;
    margin:60px auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:25px;
    padding:20px;
}

.card{
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 5px 15px rgba(0,0,0,.1);
    transition:.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card-content{
    padding:20px;
}

.card h3{
    margin-bottom:10px;
}

.card p{
    margin-bottom:20px;
}

.buy{
    display:inline-block;
    padding:12px 20px;
    background:#0077ff;
    color:white;
    text-decoration:none;
    border-radius:6px;
}

section{
    padding:60px 20px;
}

.benefits{
    background:white;
    text-align:center;
}

.benefits h2{
    margin-bottom:20px;
}

.benefits ul{
    list-style:none;
    max-width:600px;
    margin:auto;
}

.benefits li{
    padding:10px;
    font-size:18px;
}

.newsletter{
    background:#0077ff;
    color:white;
    text-align:center;
}

.newsletter input{
    padding:14px;
    width:300px;
    max-width:90%;
    border:none;
    border-radius:6px;
}

.newsletter button{
    padding:14px 20px;
    border:none;
    border-radius:6px;
    margin-left:10px;
    cursor:pointer;
    font-weight:bold;
}

footer{
    background:#222;
    color:white;
    text-align:center;
    padding:25px;
}

.disclaimer{
    font-size:14px;
    opacity:.8;
    margin-top:10px;
}
</style>

</head>
<body>

<header>

<h1>Top Product Picks</h1>

<p>We research the best products so you don't have to.</p>

<a class="btn" href="#products">Browse Products</a>

</header>

<section id="products" class="products">

<div class="card">
<img src="https://picsum.photos/500/300?1">
<div class="card-content">
<h3>Product One</h3>
<p>Amazing product with outstanding reviews.</p>
<a class="buy" href="#" target="_blank" rel="nofollow sponsored">View Deal</a>
</div>
</div>

<div class="card">
<img src="https://picsum.photos/500/300?2">
<div class="card-content">
<h3>Product Two</h3>
<p>One of our highest-rated recommendations.</p>
<a class="buy" href="#" target="_blank" rel="nofollow sponsored">View Deal</a>
</div>
</div>

<div class="card">
<img src="https://picsum.photos/500/300?3">
<div class="card-content">
<h3>Product Three</h3>
<p>Excellent value and customer satisfaction.</p>
<a class="buy" href="#" target="_blank" rel="nofollow sponsored">View Deal</a>
</div>
</div>

</section>

<section class="benefits">

<h2>Why Trust Our Recommendations?</h2>

<ul>
<li>✔ Carefully researched products</li>
<li>✔ Honest comparisons</li>
<li>✔ Regularly updated recommendations</li>
<li>✔ We only recommend products we believe provide value</li>
</ul>

</section>

<section class="newsletter">

<h2>Get New Deals</h2>

<p>Join our newsletter for exclusive product recommendations.</p>

<br>

<form>
<input type="email" placeholder="Your Email">
<button>Subscribe</button>
</form>

</section>

<footer>

<h3>Top Product Picks</h3>

<p>Email: contact@example.com</p>

<p class="disclaimer">
Disclosure: This website contains affiliate links. If you purchase through these links, we may earn a commission at no additional cost to you.
</p>

</footer>

</body>
</html>
