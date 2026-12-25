<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Ecos do Nosso Amor</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#100f20;color:white;
 font-family:system-ui,Arial;overflow-x:hidden;
}
header{
 display:flex;justify-content:space-between;align-items:center;
 padding:12px 16px;background:#19172d;
 border-bottom:1px solid #55405f;gap:8px;flex-wrap:wrap;
}
header strong{color:#ffc3d8;font-size:17px}
button{
 border:0;border-radius:14px;padding:12px 17px;
 background:linear-gradient(135deg,#ffbad1,#d987b1);
 color:#301c32;font-weight:800;font-size:15px;
 box-shadow:0 4px 0 #884d77;cursor:pointer;
 touch-action:none;
}
button:active{transform:translateY(3px);box-shadow:0 1px #884d77}
button:disabled{opacity:.4}
#game{max-width:1000px;margin:auto;padding:12px}
#top{
 display:flex;justify-content:space-around;gap:8px;
 flex-wrap:wrap;margin:8px 0;color:#f8d9e7;
}
#canvasWrap{
 border:2px solid #c77eaa;border-radius:18px;
 overflow:hidden;box-shadow:0 0 35px #c45c9b33;
 background:#17152b;
}
canvas{width:100%;height:auto;display:block;touch-action:none}
#tip{text-align:center;color:#e9bfd7;min-height:25px;font-size:14px}
.controls{
 display:flex;justify-content:center;align-items:center;
 gap:10px;margin:15px auto;flex-wrap:wrap;
}
.controls button{
 min-width:64px;height:62px;font-size:23px;
 border-radius:18px;
}
.controls .special{font-size:16px;min-width:78px}
#bottom{text-align:center;color:#aaa2b8;font-size:12px}
.overlay{
 position:fixed;inset:0;z-index:10;
 background:#090817ed;display:none;
 align-items:center;justify-content:center;padding:16px;
}
.panel{
 width:min(460px,100%);max-height:90vh;overflow:auto;
 background:linear-gradient(145deg,#30213d,#17172c);
 border:1px solid #e9a5c6;border-radius:24px;
 padding:24px;text-align:center;
 box-shadow:0 0 45px #d36ca944;
}
.panel h2{color:#ffc3da}
.panel p{line-height:1.65}
.option{
 display:block;width:100%;margin:10px 0;
 background:linear-gradient(135deg,#f8d3e3,#d999bf);
}
#toast{
 position:fixed;top:85px;left:50%;transform:translateX(-50%);
 background:#38233d;color:#ffe0ed;border:1px solid #d994bd;
 padding:12px 20px;border-radius:30px;z-index:20;
 opacity:0;transition:.3s;pointer-events:none;
}
#toast.show{opacity:1}
.small{font-size:12px;color:#c8b9cf}
</style>
</head>
<body>

<header>
 <strong>🌷 ECOS DO NOSSO AMOR</strong>
 <span id="stage">FASE 01 / 20</span>
 <button onclick="openMap()">🗺️ Fases</button>
</header>

<div id="game">
 <h2 id="stageTitle" style="text-align:center;color:#ffd2e3">O começo da nossa história</h2>
 <div id="top">
  <span>❤️ <b id="life">3</b></span>
  <span>🌸 <b id="flower">0</b></span>
  <span>💎 <b id="relic">0</b></span>
  <span>🎮 <b id="activeName">Ele</b></span>
 </div>

 <div id="canvasWrap">
  <canvas id="screen" width="960" height="540"></canvas>
 </div>

 <p id="tip">Explore o cenário e encontrem juntos a saída.</p>

 <div class="controls">
  <button id="left">◀</button>
  <button id="right">▶</button>
  <button id="jump">⬆</button>
  <button class="special" onclick="switchPlayer()">🔄 TROCAR</button>
  <button class="special" onclick="cooperate()">🤝 AJUDA</button>
 </div>
 <div id="bottom">Trocar personagem é essencial para resolver certos desafios.</div>
</div>

<div id="toast"></div>

<div class="overlay" id="quiz">
 <div class="panel">
  <h2>💗 Uma lembrança nossa</h2>
  <p id="question"></p>
  <div id="answers"></div>
  <p id="feedback"></p>
 </div>
</div>

<div class="overlay" id="map">
 <div class="panel">
  <h2>🗺️ Nossa jornada</h2>
  <p>Escolha uma fase desbloqueada.</p>
  <div id="mapButtons"></div>
  <button onclick="closeMap()">Voltar</button>
 </div>
</div>

<div class="overlay" id="ending">
 <div class="panel">
  <h2>❤️ O nosso para sempre</h2>
  <p style="text-align:left">
   Desde o momento em que nossos caminhos se cruzaram, começou uma história que eu não sabia o quanto seria especial.<br><br>
   Entre lembranças, sorrisos, dificuldades e aprendizados, descobri que o amor também é escolher ficar, cuidar, compreender e construir juntos.<br><br>
   Seus olhos guardam uma das coisas que mais admiro em você. E, quando penso no futuro, penso em uma família, em uma vida compartilhada e em todos os pequenos momentos que ainda podemos viver.<br><br>
   Minha Criança, talvez esta aventura tenha chegado à última fase, mas o que eu quero com você não tem fase final. Quero continuar escrevendo nossa história, conhecendo novos lugares, superando desafios e realizando nossos sonhos.<br><br>
   Obrigado por fazer parte da minha vida. Que esse seja apenas o começo de tudo que ainda vamos viver.<br><br>
   <b style="color:#ffc1d9">Eu te amo. Hoje, amanhã e em todos os capítulos que ainda virão. ❤️</b>
  </p>
  <button onclick="restart()">Reviver nossa história</button>
 </div>
</div>

<script>
const canvas=document.getElementById("screen");
const ctx=canvas.getContext("2d");
const W=960,H=540;

const questions={
 5:{
  q:"Qual é uma das lembranças mais especiais da nossa história?",
  a:["Quando nos vimos pela primeira vez","Nosso primeiro jogo juntos","Uma viagem","Um presente"],
  c:0
 },
 10:{
  q:"O que mais chama a atenção nele?",
  a:["O sorriso","O cabelo","Seus olhos","A voz"],c:2
 },
 12:{
  q:"Qual é o maior sonho que temos juntos?",
  a:["Viajar pelo mundo","Ter uma família","Morar em outra cidade","Comprar um carro"],c:1
 },
 15:{
  q:"Qual é o apelido carinhoso que ele usa para chamar você?",
  a:["Princesa","Amor","Vida","Criança"],c:3
 },
 19:{
  q:"Qual foi um momento marcante envolvendo a família dele?",
  a:["Quando você conheceu minha mãe","Uma festa","Um passeio","Um jantar"],c:0
 }
};

const titles=[
"O começo da nossa história","Jardim das lembranças","A floresta encantada",
"Entre flores e estrelas","A primeira lembrança","Floresta dos maracujás",
"O bosque esquecido","O caminho das borboletas","A mansão misteriosa",
"Olhos que iluminam","A investigação da meia-noite","O sonho de amanhã",
"O portal escondido","Entre sombras e luz","Nossa Criança",
"O castelo das memórias","Telhados do destino","A última investigação",
"O encontro das famílias","O nosso para sempre"
];

const themes=[
{sky:"#171b39",ground:"#496d64",accent:"#ffb5d0"},
{sky:"#102b2d",ground:"#38694e",accent:"#e7d08a"},
{sky:"#251b3c",ground:"#514164",accent:"#cda4ec"},
{sky:"#30203a",ground:"#76516e",accent:"#f2a8c9"}
];

const state={
 level:1,unlocked:1,flowers:0,relics:0,lives:3,
 active:0,paused:false,gameOver:false,
 quizDone:{},keys:{left:false,right:false,jump:false},
 camera:0,checkpoint:0,frame:0
};

const players=[
 {x:70,y:350,vx:0,vy:0,color:"#26344b",hair:"#17121b",name:"Ele",ground:false},
 {x:25,y:350,vx:0,vy:0,color:"#d98d9d",hair:"#a64e35",name:"Ela",ground:false}
];

let platforms=[],hazards=[],enemies=[],gems=[],switches=[],doors=[];
let particles=[],movingPlatforms=[],levelLength=2100;

function toast(s){
 const el=document.getElementById("toast");
 el.textContent=s;el.classList.add("show");
 setTimeout(()=>el.classList.remove("show"),1800);
}
function hud(){
 document.getElementById("stage").textContent=
 "FASE "+String(state.level).padStart(2,"0")+" / 20";
 document.getElementById("stageTitle").textContent=titles[state.level-1];
 document.getElementById("life").textContent=state.lives;
 document.getElementById("flower").textContent=state.flowers;
 document.getElementById("relic").textContent=state.relics;
 document.getElementById("activeName").textContent=players[state.active].name;
}
function platform(x,y,w,h=20,type="normal"){
 platforms.push({x,y,w,h,type});
}
function buildLevel(){
 platforms=[];hazards=[];enemies=[];gems=[];switches=[];doors=[];
 movingPlatforms=[];particles=[];
 levelLength=2100+state.level*40;
 platform(0,490,levelLength,50);

 // Plataformas de alturas diferentes
 for(let i=0;i<11;i++){
  let x=180+i*175;
  let y=390-(i%3)*75;
  platform(x,y,105,18);
  if(i%2===0)gems.push({x:x+48,y:y-35,taken:false});
 }
 // Obstáculos progressivamente mais difíceis
 for(let i=0;i<7+Math.floor(state.level/2);i++){
  let x=350+i*215;
  hazards.push({x,y:465,w:35,h:25});
 }
 // Inimigos patrulhando
 for(let i=0;i<3+Math.floor(state.level/4);i++){
  enemies.push({x:550+i*380,y:455,vx:1.2+(state.level*.04),min:450+i*380,max:730+i*380,alive:true});
 }
 // Plataformas móveis
 for(let i=0;i<2+Math.floor(state.level/5);i++){
  movingPlatforms.push({x:700+i*470,y:335-(i%2)*65,base:335-(i%2)*65,
   w:110,h:17,phase:i*2});
 }
 // Mecânica obrigatória de alternância:
 // Portões de cor rosa só abrem com a garota; azuis só com o rapaz.
 const gateX=850;
 switches.push({x:gateX,y:350,type:state.level%2===0?1:0,active:false});
 doors.push({x:gateX+120,y:365,open:false,kind:"character"});
 // Desafios em dupla nas fases mais avançadas
 if(state.level>=6){
  switches.push({x:1450,y:445,type:2,active:false});
  doors.push({x:1570,y:360,open:false,kind:"team"});
 }
 // Relíquia escondida
 if(state.level%3===0){
  gems.push({x:levelLength-260,y:280,taken:false,relic:true});
 }
 players[0].x=70;players[0].y=420;players[0].vx=0;players[0].vy=0;
 players[1].x=30;players[1].y=420;players[1].vx=0;players[1].vy=0;
 players.forEach(p=>p.ground=false);
 state.camera=0;
 state.checkpoint=70;
 hud();
 save();
}
function switchPlayer(){
 if(state.paused)return;
 state.active=1-state.active;
 hud();
 toast("Agora é a vez de "+players[state.active].name+"!");
}
function cooperate(){
 if(state.paused)return;
 const a=players[state.active],b=players[1-state.active];
 if(Math.abs(a.x-b.x)<150){
  b.vy=-10;
  a.vy=-8;
  toast("Um ajuda o outro a chegar mais alto! 🤝");
 }else{
  b.x=a.x-65;b.y=a.y;
  toast("Seu parceiro chegou até você!");
 }
}
function bind(id,key){
 const el=document.getElementById(id);
 el.addEventListener("pointerdown",e=>{
  e.preventDefault();state.keys[key]=true;
 });
 ["pointerup","pointercancel","pointerleave"].forEach(ev=>
  el.addEventListener(ev,()=>state.keys[key]=false));
}
bind("left","left");bind("right","right");bind("jump","jump");

function rectHit(a,b){
 return a.x<b.x+b.w&&a.x+a.w>b.x&&a.y<b.y+b.h&&a.y+a.h>b.y;
}
function physics(p){
 const oldY=p.y;
 p.vx=0;
 if(p===players[state.active]){
  if(state.keys.left)p.vx=-4.4;
  if(state.keys.right)p.vx=4.4;
  if(state.keys.jump&&p.ground){
   p.vy=-12;state.keys.jump=false;
  }
 }
 p.vy=Math.min(p.vy+.55,13);
 p.x+=p.vx;p.y+=p.vy;
 p.ground=false;
 for(const a of platforms.concat(movingPlatforms)){
  if(p.x+15>a.x&&p.x-15<a.x+a.w&&
   oldY+30<=a.y+7&&p.y+30>=a.y&&p.vy>=0){
   p.y=a.y-30;p.vy=0;p.ground=true;
  }
 }
 p.x=Math.max(0,Math.min(levelLength-20,p.x));
}
function update(){
 if(state.paused||state.gameOver)return;
 state.frame++;
 const active=players[state.active],partner=players[1-state.active];

 movingPlatforms.forEach(m=>{
  m.x+=Math.sin(state.frame*.025+m.phase)*.8;
  m.y=m.base+Math.sin(state.frame*.035+m.phase)*22;
 });
 players.forEach((p,i)=>{
  if(i!==state.active){
   p.x+=(active.x-55-p.x)*.035;
   p.y+=(active.y-p.y)*.035;
  }
  physics(p);
 });
 // Verifica portão especial: personagem correto precisa ativar o mecanismo.
 switches.forEach(s=>{
  if(s.type===2){
   const nearA=Math.abs(players[0].x-s.x)<45;
   const nearB=Math.abs(players[1].x-s.x)<45;
   s.active=nearA&&nearB;
  }else{
   const p=players[s.type];
   s.active=Math.abs(p.x-s.x)<45&&Math.abs(p.y-s.y)<90;
  }
 });
 doors.forEach(d=>{
  d.open=switches.every(s=>s.active);
 });
 // Coleta de itens
 gems.forEach(g=>{
  if(g.taken)return;
  players.forEach(p=>{
   if(Math.abs(p.x-g.x)<25&&Math.abs(p.y-g.y)<40){
    g.taken=true;
    if(g.relic){state.relics++;toast("Relíquia encontrada! 💎");}
    else{state.flowers++;toast("Uma lembrança coletada! 🌸");}
    particles.push({x:g.x,y:g.y,life:35});
    hud();save();
   }
  });
 });
 // Inimigos
 enemies.forEach(e=>{
  if(!e.alive)return;
  e.x+=e.vx;
  if(e.x<e.min||e.x>e.max)e.vx*=-1;
  players.forEach(p=>{
   if(rectHit({x:p.x-13,y:p.y-20,w:26,h:40},{x:e.x-17,y:e.y-28,w:34,h:36})){
    hurt(p);
   }
  });
 });
 // Espinhos
 hazards.forEach(h=>{
  players.forEach(p=>{
   if(rectHit({x:p.x-12,y:p.y-22,w:24,h:40},h))hurt(p);
  });
 });
 // Queda
 players.forEach(p=>{
  if(p.y>570)hurt(p,true);
 });
 // Porta de fase
 let goalX=levelLength-90;
 if(active.x>goalX){
  if(doors.some(d=>!d.open)){
   active.x=goalX-10;
   toast("Você precisa usar os dois personagens!");
  }else{
   if(questions[state.level]&&!state.quizDone[state.level])openQuiz();
   else nextLevel();
  }
 }
 // Câmera
 state.camera=Math.max(0,Math.min(levelLength-W,active.x-300));
}
let hurtLock=0;
function hurt(p,fall=false){
 if(hurtLock>0)return;
 hurtLock=65;
 state.lives--;
 if(state.lives<=0){
  state.lives=3;
  players.forEach(q=>{q.x=state.checkpoint;q.y=400;q.vy=0;});
  toast("Vocês perderam uma tentativa. Respirem e tentem de novo!");
 }else{
  p.x=state.checkpoint;p.y=400;p.vy=0;
  toast(fall?"Cuidado com os buracos!":"Cuidado! Um obstáculo!");
 }
 hud();
}
function drawBackground(){
 let theme=themes[Math.floor((state.level-1)/5)];
 let g=ctx.createLinearGradient(0,0,0,H);
 g.addColorStop(0,theme.sky);g.addColorStop(1,"#30213c");
 ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
 // estrelas
 for(let i=0;i<75;i++){
  let x=((i*173-state.camera*.15)%W+W)%W;
  let y=(i*83)%330;
  ctx.fillStyle=i%3===0?"#ffe2c8":"#ffffff77";
  ctx.fillRect(x,y,2+(i%3),2+(i%3));
 }
 // Lua
 ctx.fillStyle="#ffe9c4";
 ctx.beginPath();ctx.arc(790,90,38,0,7);ctx.fill();
 ctx.fillStyle=theme.sky;
 ctx.beginPath();ctx.arc(807,78,34,0,7);ctx.fill();
 // silhuetas distantes
 for(let i=0;i<8;i++){
  let x=((i*190-state.camera*.35)%1100+1100)%1100;
  ctx.fillStyle="#171b32";
  ctx.beginPath();ctx.moveTo(x,470);ctx.lineTo(x+55,300+(i%3)*25);
  ctx.lineTo(x+110,470);ctx.fill();
 }
}
function draw(){
 ctx.save();
 drawBackground();
 ctx.translate(-state.camera,0);
 // chão
 platforms.forEach(p=>{
  ctx.fillStyle=p.type==="normal"?"#436b58":"#b881a5";
  ctx.fillRect(p.x,p.y,p.w,p.h);
  ctx.fillStyle="#a7c18a";
  ctx.fillRect(p.x,p.y,p.w,5);
 });
 movingPlatforms.forEach(p=>{
  ctx.fillStyle="#d9a0c7";ctx.fillRect(p.x,p.y,p.w,p.h);
  ctx.fillStyle="#ffe0ef";ctx.fillRect(p.x,p.y,p.w,4);
 });
 // espinhos
 hazards.forEach(h=>{
  ctx.fillStyle="#d66e8d";
  for(let x=h.x;x<h.x+h.w;x+=12){
   ctx.beginPath();ctx.moveTo(x,h.y+h.h);ctx.lineTo(x+6,h.y);ctx.lineTo(x+12,h.y+h.h);ctx.fill();
  }
 });
 // mecanismos
 switches.forEach(s=>{
  ctx.fillStyle=s.active?"#ffe7a8":s.type===0?"#5ea9df":s.type===1?"#e68ab8":"#c4a0ff";
  ctx.fillRect(s.x-20,s.y,40,14);
  ctx.fillStyle="#fff";ctx.font="16px Arial";
  ctx.fillText(s.type===0?"ELE":s.type===1?"ELA":"JUNTOS",s.x-22,s.y-10);
 });
 // portas
 doors.forEach(d=>{
  ctx.fillStyle=d.open?"#ffdaab":"#613e73";
  ctx.fillRect(d.x,d.y,50,80);
  ctx.fillStyle=d.open?"#fff1cf":"#ad83bc";
  ctx.fillRect(d.x+7,d.y+8,36,72);
 });
 // cristais e flores
 gems.forEach(g=>{
  if(g.taken)return;
  ctx.font="29px Arial";
  ctx.fillText(g.relic?"💎":"🌸",g.x-14,g.y+10);
 });
 // inimigos
 enemies.forEach(e=>{
  if(!e.alive)return;
  ctx.fillStyle="#30203d";
  ctx.beginPath();ctx.arc(e.x,e.y-10,18,0,7);ctx.fill();
  ctx.fillStyle="#ff718e";
  ctx.fillRect(e.x-9,e.y-15,5,5);ctx.fillRect(e.x+5,e.y-15,5,5);
  ctx.fillStyle="#21172d";ctx.fillRect(e.x-12,e.y+5,24,10);
 });
 // jogadores
 players.forEach((p,i)=>drawPlayer(p,i));
 // partículas
 particles=particles.filter(p=>p.life-->0);
 particles.forEach(p=>{
  ctx.fillStyle="#ffbad4";ctx.font="20px Arial";
  ctx.fillText("✨",p.x,p.y-p.life);
 });
 // objetivo
 let gx=levelLength-90;
 ctx.fillStyle="#f6d6a9";ctx.fillRect(gx,390,48,100);
 ctx.fillStyle="#6a3c68";ctx.fillRect(gx+9,400,30,90);
 ctx.fillStyle="#fff";ctx.font="20px Arial";ctx.fillText("★",gx+13,445);
 ctx.restore();
 // Barra de vida e fase
}
function drawPlayer(p,i){
 ctx.save();ctx.translate(p.x,p.y);
 // sombra
 ctx.fillStyle="#0006";ctx.beginPath();ctx.ellipse(0,30,18,5,0,0,7);ctx.fill();
 // pernas
 ctx.fillStyle="#28233a";ctx.fillRect(-10,17,8,14);ctx.fillRect(3,17,8,14);
 // corpo
 ctx.fillStyle=p.color;ctx.fillRect(-13,-3,26,23);
 // cabeça
 ctx.fillStyle="#d7a181";ctx.beginPath();ctx.arc(0,-17,14,0,7);ctx.fill();
 // cachos
 ctx.fillStyle=p.hair;
 for(let n=-2;n<=2;n++){
  ctx.beginPath();ctx.arc(n*6,-29+(Math.abs(n)%2)*2,7,0,7);ctx.fill();
 }
 // rosto
 ctx.fillStyle="#2b1b26";
 ctx.fillRect(4,-19,2,3);ctx.fillRect(-5,-19,2,3);
 ctx.strokeStyle="#7c394a";ctx.lineWidth=1;
 ctx.beginPath();ctx.arc(0,-14,4,0.1,2.7);ctx.stroke();
 // contorno do personagem ativo
 if(i===state.active){
  ctx.strokeStyle="#fff0be";ctx.lineWidth=2;
  ctx.beginPath();ctx.arc(0,-16,21,0,7);ctx.stroke();
 }
 ctx.restore();
}
function loop(){
 if(hurtLock>0)hurtLock--;
 update();draw();
 requestAnimationFrame(loop);
}
function openQuiz(){
 state.paused=true;
 const q=questions[state.level];
 document.getElementById("question").textContent=q.q;
 document.getElementById("feedback").textContent="";
 const box=document.getElementById("answers");
 box.innerHTML="";
 q.a.forEach((a,i)=>{
  const b=document.createElement("button");
  b.className="option";b.textContent="ABCD"[i]+") "+a;
  b.onclick=()=>{
   if(i===q.c){
    state.quizDone[state.level]=true;
    document.getElementById("feedback").textContent="Você acertou! Essa lembrança merece ficar guardada para sempre. ❤️";
    box.innerHTML="";
    const next=document.createElement("button");
    next.textContent="Continuar 💗";
    next.onclick=()=>{
     document.getElementById("quiz").style.display="none";
     state.paused=false;nextLevel();
    };
    box.appendChild(next);save();
   }else{
    document.getElementById("feedback").textContent="Quase! Pense com carinho e tente outra vez. 💕";
   }
  };
  box.appendChild(b);
 });
 document.getElementById("quiz").style.display="flex";
}
function nextLevel(){
 if(state.level>=20){
  state.gameOver=true;
  document.getElementById("ending").style.display="flex";
  save();return;
 }
 state.level++;
 state.unlocked=Math.max(state.unlocked,state.level);
 buildLevel();
 toast("Fase "+state.level+" desbloqueada! 🌷");
}
function save(){
 localStorage.setItem("ecos-amor-v2",JSON.stringify({
  unlocked:state.unlocked,flowers:state.flowers,
  relics:state.relics,quizDone:state.quizDone
 }));
}
function load(){
 try{
  let s=JSON.parse(localStorage.getItem("ecos-amor-v2"));
  if(s){
   state.unlocked=s.unlocked||1;
   state.flowers=s.flowers||0;
   state.relics=s.relics||0;
   state.quizDone=s.quizDone||{};
  }
 }catch(e){}
}
function openMap(){
 state.paused=true;
 let box=document.getElementById("mapButtons");box.innerHTML="";
 for(let i=1;i<=20;i++){
  let b=document.createElement("button");
  b.style.margin="5px";
  b.textContent=i<=state.unlocked?"Fase "+i:"🔒 "+i;
  b.disabled=i>state.unlocked;
  b.onclick=()=>{
   state.level=i;state.gameOver=false;
   document.getElementById("map").style.display="none";
   state.paused=false;buildLevel();
  };
  box.appendChild(b);
 }
 document.getElementById("map").style.display="flex";
}
function closeMap(){
 document.getElementById("map").style.display="none";
 state.paused=false;
}
function restart(){
 localStorage.removeItem("ecos-amor-v2");
 state.level=1;state.unlocked=1;state.flowers=0;
 state.relics=0;state.lives=3;state.quizDone={};
 state.gameOver=false;state.paused=false;
 document.getElementById("ending").style.display="none";
 buildLevel();
}
load();buildLevel();requestAnimationFrame(loop);
</script>
</body>
</html>
