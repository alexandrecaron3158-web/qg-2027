<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>QG 2027</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:25px;background:#101114;color:#fff;font-family:Arial,sans-serif}
header{margin-bottom:28px}
h1{font-size:34px;margin-bottom:5px}
.muted{color:#92949e}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:16px}
.card{background:#1c1e24;border:1px solid #30333b;border-radius:15px;padding:20px;margin-bottom:16px}
h2{font-size:19px}
.pillar{font-size:25px;margin-bottom:8px}
.progress{height:9px;background:#353740;border-radius:10px;overflow:hidden}
.bar{height:100%;width:0;background:#78a9ff;transition:.2s}
.habit{display:flex;align-items:center;gap:12px;padding:12px 0;border-bottom:1px solid #33343b}
.habit input{width:19px;height:19px;accent-color:#78a9ff}
button{background:#78a9ff;color:#101114;border:0;padding:12px 17px;border-radius:9px;font-weight:bold;cursor:pointer}
.stat{font-size:30px;font-weight:bold}
</style>
</head>
<body>

<header>
<h1>QG 2027</h1>
<p class="muted">Mon année. Mes objectifs. Ma progression.</p>
<p id="date" class="muted"></p>
</header>

<div class="grid">
<div class="card"><div class="pillar">💪</div><h2>Santé physique</h2><p>Force • Mobilité • Nutrition</p></div>
<div class="card"><div class="pillar">🧠</div><h2>Santé mentale</h2><p>Lecture • Journal • Gratitude</p></div>
<div class="card"><div class="pillar">💰</div><h2>Finances</h2><p>Réduction des dettes • Épargne</p></div>
<div class="card"><div class="pillar">👨‍👧‍👧</div><h2>Famille</h2><p>Présence • Moments de qualité</p></div>
<div class="card"><div class="pillar">🎯</div><h2>Discipline</h2><p>Habitudes • Consistance</p></div>
<div class="card"><div class="pillar">📚</div><h2>Développement</h2><p>Apprentissage • Lecture</p></div>
</div>

<div class="card">
<h2>📊 Mon suivi quotidien</h2>
<p class="muted">Coche tes habitudes au fil de la journée.</p>
<div class="stat" id="count">0 / 10</div>
<p class="muted" id="percent">0 % complété</p>
<div class="progress"><div class="bar" id="bar"></div></div>
<div id="habits"></div>
<br>
<button onclick="resetDay()">Réinitialiser la journée</button>
</div>

<div class="card">
<h2>🎯 Mon engagement 2027</h2>
<p>Prendre soin de ma santé.</p>
<p>Devenir plus solide mentalement.</p>
<p>Reprendre le contrôle de mes finances.</p>
<p>Être un papa présent et impliqué.</p>
<p>Construire une meilleure version de moi-même.</p>
</div>

<script>
const names=[
"Entraînement",
"10 minutes de mobilité",
"30 minutes de marche",
"Alimentation équilibrée",
"2 litres d'eau",
"7 à 9 heures de sommeil",
"Lecture quotidienne",
"Journal quotidien",
"3 gratitudes",
"Zéro gambling"
];

const today=()=>new Date().toLocaleDateString("en-CA");
document.getElementById("date").textContent=
new Date().toLocaleDateString("fr-CA",{weekday:"long",year:"numeric",month:"long",day:"numeric"});

let data={};
try{
data=JSON.parse(localStorage.getItem("qg2027")||"{}");
}catch(e){data={};}

function render(){
const saved=data[today()]||[];
document.getElementById("habits").innerHTML="";
names.forEach((name,i)=>{
const label=document.createElement("label");
label.className="habit";
const input=document.createElement("input");
input.type="checkbox";
input.checked=saved.includes(i);
input.addEventListener("change",()=>{
let current=data[today()]||[];
if(input.checked)current.push(i);
else current=current.filter(x=>x!==i);
data[today()]=current;
localStorage.setItem("qg2027",JSON.stringify(data));
render();
});
label.append(input,document.createTextNode(name));
document.getElementById("habits").append(label);
});
const n=saved.length;
document.getElementById("count").textContent=n+" / "+names.length;
document.getElementById("percent").textContent=Math.round(n/names.length*100)+" % complété";
document.getElementById("bar").style.width=n/names.length*100+"%";
}
function resetDay(){
if(confirm("Réinitialiser les habitudes aujourd'hui ?")){
data[today()]=[];
localStorage.setItem("qg2027",JSON.stringify(data));
render();
}
}
render();
</script>
</body>
</html>
