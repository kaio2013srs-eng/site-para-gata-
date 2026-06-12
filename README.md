# site-para-gata-
<!DOCTYPE html>

<html lang="pt-BR">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Kaio ❤️ Meu Amor</title>

<style>

*{

margin:0;

padding:0;

box-sizing:border-box;

font-family:Arial, sans-serif;

}

body{

background:linear-gradient(180deg,#2b0000,#500000,#1a0000);

color:white;

text-align:center;

overflow-x:hidden;

}

.container{

padding:20px;

max-width:900px;

margin:auto;

}

h1{

font-size:3rem;

margin-top:20px;

color:#ffb6c1;

}

.sub{

font-size:1.2rem;

margin-bottom:20px;

}

.card{

background:rgba(255,255,255,0.08);

padding:20px;

border-radius:20px;

margin:20px 0;

backdrop-filter:blur(8px);

}

img{

width:100%;

border-radius:20px;

margin-top:15px;

box-shadow:0 0 20px rgba(255,255,255,.15);

}

.mensagem{

font-size:1.15rem;

line-height:1.8;

}

.contador{

display:grid;

grid-template-columns:repeat(4,1fr);

gap:10px;

margin-top:20px;

}

.box{

background:#7a0018;

padding:15px;

border-radius:15px;

}

.box span{

font-size:2rem;

font-weight:bold;

display:block;

}

.music{

margin-top:20px;

}

.botao{

display:inline-block;

padding:12px 25px;

background:#ff2f6d;

color:white;

text-decoration:none;

border-radius:50px;

font-weight:bold;

margin-top:10px;

}

footer{

margin:30px 0;

font-size:1.2rem;

color:#ffb6c1;

}

.heart{

position:fixed;

bottom:-20px;

font-size:20px;

animation:subir 8s linear infinite;

opacity:.8;

}

@keyframes subir{

0%{

transform:translateY(0);

opacity:1;

}

100%{

transform:translateY(-120vh);

opacity:0;

}

}

</style>

</head>

<body>

<div class="container">

<h1>❤️ Feliz Dia dos Namorados ❤️</h1>

<p class="sub">Para você, meu amor</p>

<div class="card">

<p class="mensagem">

Meu amor,

Hoje é Dia dos Namorados, mas a verdade é que todos os dias ao seu lado são especiais.

Desde 27/03/2023 minha vida ficou mais bonita, mais leve e muito mais feliz.

Obrigado por cada abraço, cada conversa, cada sorriso e por ser minha parceira em todos os momentos.

Você é meu porto seguro, minha melhor amiga e o amor da minha vida.

Que a nossa história continue sendo escrita com carinho, respeito, cumplicidade e muito amor.

Eu te amo mais do que qualquer texto consegue explicar.

❤️ Com amor, Kaio ❤️

</p>

</div>

<div class="card">

<h2>📸 Nossas Memórias</h2>

<img src="https://via.placeholder.com/800x1000?text=Foto+1" alt="">

<img src="https://via.placeholder.com/800x1000?text=Foto+2" alt="">

<img src="https://via.placeholder.com/800x1000?text=Foto+3" alt="">

</div>

<div class="card">

<h2>⏳ Nosso Tempo Juntos</h2>

<div class="contador">

<div class="box">

<span>3</span>

Anos

</div>

<div class="box">

<span>39</span>

Meses

</div>

<div class="box">

<span>1173</span>

Dias

</div>

<div class="box">

<span>∞</span>

Amor

</div>

</div>

</div>

<div class="card music">

<h2>🎵 Nossa Música</h2>

<p>Antes de Te Conhecer - MC Kevin</p>

<a class="botao"

href="https://open.spotify.com/search/antes%20de%20te%20conhecer%20mc%20kevin"

target="_blank">

Ouvir Música

</a>

</div>

<footer>

❤️ Você é meu hoje, meu amanhã e todos os meus planos ❤️

</footer>

</div>

<script>

function criarCoracao(){

const heart=document.createElement("div");

heart.classList.add("heart");

heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";

heart.style.fontSize=(Math.random()*25+15)+"px";

document.body.appendChild(heart);

setTimeout(()=>{

heart.remove();

},8000);

}

setInterval(criarCoracao,500);

</script>

</body>

</html>
