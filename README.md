# blog-tec
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>conheça  a Alemanha</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="style.css">
</head>
<body>

<header>
<div class="overlay">
<h1>🇩🇪 conheça a Alemanha</h1>
<p>Descubra castelos, cidades históricas, gastronomia e paisagens inesquecíveis.</p>
<a href="#topicos" class="btn">Começar a viagem</a>
</div>
</header>

<nav>
<a href="#berlim">Berlim</a>
<a href="#castelos">Castelos</a>
<a href="#gastronomia">Comidas</a>
<a href="#natureza">Natureza</a>
<a href="#roteiro">Roteiro</a>
<a href="#dicas">Dicas</a>
</nav>

<section id="topicos">

<div class="card" id="berlim">
<img src="https://images.unsplash.com/photo-1560969184-10fe8719e047?auto=format&fit=crop&w=1200&q=80">
<div class="content">
<h2>🏙️ Berlim</h2>
<p>A capital alemã reúne história, cultura, museus, arte urbana e vida noturna. Visite o Portão de Brandemburgo, o Muro de Berlim e a Ilha dos Museus.</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1467269204594-9661b134dd2b?auto=format&fit=crop&w=1200&q=80">
<div class="content">
<h2>🏰 Castelo de Neuschwanstein</h2>
<p>O castelo mais famoso da Alemanha inspirou diversos contos de fadas. Localizado nos Alpes da Baviera, oferece uma vista espetacular.</p>
</div>
</div>

<div class="card" id="castelos">
<img src="https://images.unsplash.com/photo-1501594907352-04cda38ebc29?auto=format&fit=crop&w=1200&q=80">
<div class="content">
<h2>👑 Castelos Históricos</h2>
<p>A Alemanha possui centenas de castelos medievais espalhados por montanhas e vales.</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1502602898657-3e91760cbb34?auto=format&fit=crop&w=1200&q=80">
<div class="content">
<h2>🍺 Oktoberfest</h2>
<p>O maior festival de cerveja do mundo acontece em Munique e atrai milhões de visitantes todos os anos.</p>
</div>
</div>

<div class="card" id="gastronomia">
<img src="https://images.unsplash.com/photo-1515003197210-e0cd71810b5f?auto=format&fit=crop&w=1200&q=80">
<div class="content">
<h2>🌭 Gastronomia Alemã</h2>
<p>Experimente bratwurst, schnitzel, pretzels, chucrute e sobremesas tradicionais.</p>
</div>
</div>

<div class="card" id="natureza">
<img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=1200&q=80">
<div class="content">
<h2>🌲 Floresta Negra</h2>
<p>Uma das regiões naturais mais bonitas da Europa, perfeita para trilhas e passeios.</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=1200&q=80">
<div class="content">
<h2>🚞 Passeios de Trem</h2>
<p>Os trens alemães oferecem conforto e paisagens incríveis durante a viagem.</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1512453979798-5ea266f8880c?auto=format&fit=crop&w=1200&q=80">
<div class="content">
<h2>🎄 Mercados de Natal</h2>
<p>No inverno, as cidades ganham mercados iluminados com comidas típicas e artesanato.</p>
</div>
</div>

<div class="card" id="roteiro">
<div class="content">
<h2>📍 Roteiro de 7 Dias</h2>

<ul>
<li>Dia 1 - Berlim</li>
<li>Dia 2 - Potsdam</li>
<li>Dia 3 - Dresden</li>
<li>Dia 4 - Munique</li>
<li>Dia 5 - Castelo Neuschwanstein</li>
<li>Dia 6 - Floresta Negra</li>
<li>Dia 7 - Frankfurt</li>

</ul>

</div>
</div>

<div class="card" id="dicas">
<div class="content">
<h2>💡 Dicas de Viagem</h2>

<ul>
<li>✔ Melhor época: Maio a Setembro.</li>
<li>✔ Leve roupas para frio.</li>
<li>✔ Use transporte público.</li>
<li>✔ Experimente comidas típicas.</li>
<li>✔ Reserve hotéis com antecedência.</li>

</ul>

</div>
</div>

</section>

<footer>
<h3>🇩🇪 Explore a Alemanha</h3>
<p>Blog de dicas de viagens • bernabe vaz • 2026</p>
</footer>

</body>
</html>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Poppins,sans-serif;
}

body{
background:#f5f5f5;
color:#333;
}

header{
height:100vh;
background:url("https://images.unsplash.com/photo-1467269204594-9661b134dd2b?auto=format&fit=crop&w=1800&q=80") center/cover;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
}

.overlay{
background:rgba(0,0,0,.55);
padding:40px;
color:white;
border-radius:15px;
}

.overlay h1{
font-size:60px;
margin-bottom:20px;
}

.overlay p{
font-size:20px;
margin-bottom:30px;
}

.btn{
padding:15px 35px;
background:#ffcc00;
color:#000;
text-decoration:none;
font-weight:bold;
border-radius:40px;
}

nav{
background:#111;
padding:20px;
text-align:center;
position:sticky;
top:0;
z-index:100;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
font-weight:bold;
}

section{
max-width:1200px;
margin:auto;
padding:50px 20px;
}

.card{
background:white;
margin-bottom:40px;
border-radius:15px;
overflow:hidden;
box-shadow:0 10px 25px rgba(0,0,0,.15);
transition:.4s;
}

.card:hover{
transform:translateY(-8px);
}

.card img{
width:100%;
height:420px;
object-fit:cover;
}

.content{
padding:30px;
}

.content h2{
margin-bottom:15px;
color:#0b5ed7;
}

.content p{
line-height:1.8;
}

.content ul{
margin-left:20px;
line-height:2;
}

footer{
background:#111;
color:white;
text-align:center;
padding:40px;
margin-top:60px;
}
// Scroll suave para os links do menu
document.querySelectorAll("nav a").forEach(link => {
  link.addEventListener("click", function (e) {
    e.preventDefault();

    const alvo = document.querySelector(this.getAttribute("href"));

    alvo.scrollIntoView({
      behavior: "smooth"
    });
  });
});

// Animação das cards
const cards = document.querySelectorAll(".card");

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("show");
    }
  });
}, {
  threshold: 0.2
});

cards.forEach(card => {
  card.classList.add("hidden");
  observer.observe(card);
});

// Botão voltar ao topo
const btn = document.createElement("button");

btn.innerHTML = "⬆";
btn.id = "topBtn";

document.body.appendChild(btn);

window.addEventListener("scroll", () => {
  if (window.scrollY > 400) {
    btn.style.display = "block";
  } else {
    btn.style.display = "none";
  }
});

btn.addEventListener("click", () => {
  window.scrollTo({
    top: 0,
    behavior: "smooth"
  });
});
