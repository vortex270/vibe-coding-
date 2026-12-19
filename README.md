# vibe-coding-
My first Vibe Coding website🚀
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VIBE CODING</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#090914;
 color:white;
 font-family:Arial,sans-serif;
 text-align:center;
}
header{
 padding:25px;
 color:#bd8cff;
 font-size:22px;
 font-weight:bold;
 letter-spacing:3px;
}
.hero{padding:65px 20px 35px}
.tag{
 color:#c49aff;
 border:1px solid #8b5cf6;
 border-radius:30px;
 padding:9px 16px;
 display:inline-block;
 font-size:12px;
}
h1{
 font-size:43px;
 line-height:1.15;
 margin:30px 0 15px;
 background:linear-gradient(90deg,#a855f7,#60a5fa);
 -webkit-background-clip:text;
 color:transparent;
}
p{color:#aaa;line-height:1.7}
button{
 background:linear-gradient(90deg,#9333ea,#4f46e5);
 color:white;
 border:0;
 padding:16px 27px;
 border-radius:13px;
 font-size:16px;
 margin:12px;
 cursor:pointer;
}
.card{
 background:#171529;
 border:1px solid #37305b;
 border-radius:20px;
 padding:25px;
 margin:20px;
}
.emoji{font-size:55px}
footer{padding:35px;color:#777;font-size:13px}
</style>
</head>
<body>
<header>✦ VIBE.DEV</header>

<section class="hero">
<div class="tag">✧ WELCOME TO THE FUTURE</div>
<h1>CODE YOUR<br>OWN UNIVERSE.</h1>
<p>Меньше правил. Больше вайба.<br>
Создавай то, что раньше казалось невозможным.</p>
<button onclick="start()">ЗАПУСТИТЬ ВАЙБ ⚡</button>
</section>

<div class="card">
<div class="emoji">🌌</div>
<h2>Твоя идея — твои правила</h2>
<p>Придумывай. Создавай. Экспериментируй.<br>
Пусть AI поможет воплотить твою фантазию.</p>
</div>

<div class="card">
<div class="emoji">🤖</div>
<h2>VIBE GENERATOR</h2>
<p id="vibe">Нажми кнопку и получи свой вайб!</p>
<button onclick="generate()">СГЕНЕРИРОВАТЬ 🎲</button>
</div>

<footer>MADE WITH ✦ VIBES<br>© 2026 VIBE.DEV</footer>

<script>
function start(){
 document.getElementById("vibe").scrollIntoView({
 behavior:"smooth"
 });
}
function generate(){
 const vibes=[
 "🌌 Космический стартап",
 "👾 Киберпанк",
 "🚀 Будущее начинается сейчас",
 "💜 Неоновая лаборатория",
 "🎮 Игровая империя",
 "🤖 AI на максимуме"
 ];
 const n=Math.floor(Math.random()*vibes.length);
 document.getElementById("vibe").innerText=vibes[n];
}
</script>
</body>
</html>
