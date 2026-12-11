# Dep
Казик
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Монетный дождь</title>
<style>
*{box-sizing:border-box}body{margin:0;padding:10px;background:linear-gradient(#14244d,#31558c);color:#fff;font-family:Arial,sans-serif;text-align:center}
h1{font-size:24px;margin:6px}#stats{font-size:19px;margin:10px}
canvas{display:block;width:100%;max-width:520px;height:auto;margin:8px auto;border:3px solid #9bd5ff;border-radius:16px;background:linear-gradient(#193568,#83b8e8);touch-action:none}
button{font-size:19px;font-weight:bold;padding:13px 20px;margin:5px;border:0;border-radius:14px;background:#ffd43b;color:#382600}
#message{min-height:28px;margin:8px}
#machine{display:none;position:fixed;inset:0;background:#07132eee;align-items:center;justify-content:center;padding:12px}
.panel{width:min(95vw,390px);background:#56329b;border:4px solid #ffd43b;border-radius:22px;padding:18px}
.slots{display:flex;justify-content:center;gap:8px;margin:18px}
.slot{width:82px;height:82px;background:white;color:#222;border-radius:12px;display:grid;place-items:center;font-size:42px}
</style>
</head>
<body>
<h1>🌧️ МОНЕТНЫЙ ДОЖДЬ 🪙</h1>
<div id="stats">🪙 Монеты: <b id="coinCount">0</b>　🎁 Предметы: <b id="itemCount">0</b></div>
<canvas id="game" width="520" height="560"></canvas>
<div>
<button id="left">⬅️</button><button id="right">➡️</button>
<button id="openMachine">🎰 Автомат</button>
</div>
<div id="message">Лови монеты! Собери 10, чтобы покрутить автомат.</div>
<div id="machine"><div class="panel">
<h2>🎰 СУПЕР-АВТОМАТ</h2><p>Одна попытка стоит 10 монет</p>
<div class="slots"><div class="slot" id="s1">❔</div><div class="slot" id="s2">❔</div><div class="slot" id="s3">❔</div></div>
<div id="prize">Крути и получай приз!</div>
<button id="spin">КРУТИТЬ! (10 🪙)</button><br><button id="close">Вернуться в игру</button>
<p>🍎 Обычный · 💎 Редкий · 👑 Эпический · 🐉 Легендарный</p>
</div></div>
<script>
(function(){
const canvas=document.getElementById('game'),ctx=canvas.getContext('2d');
const coinCount=document.getElementById('coinCount'),itemCount=document.getElementById('itemCount'),message=document.getElementById('message');
let money=0,items=0,frame=0,bag={x:215,y:495,w:90,h:34},drops=[],left=false,right=false;
const prizes=[['🍎','Яблоко','Обычный',42],['🧸','Мишка','Обычный',28],['⚽','Мяч','Обычный',18],['💎','Алмаз','Редкий',8],['🚀','Ракета','Редкий',5],['👑','Корона','Эпический',2],['🐉','Дракон','Легендарный',1]];
function stats(){coinCount.textContent=money;itemCount.textContent=items;}
function addCoin(){drops.push({x:20+Math.random()*480,y:-25,speed:2.2+Math.random()*2.2});}
function draw(){
 ctx.clearRect(0,0,520,560);
 // little stars in the sky
 for(let i=0;i<18;i++){let x=(i*97+20)%520,y=(i*61+frame*.25)%560;ctx.fillStyle='rgba(255,255,255,.55)';ctx.fillRect(x,y,3,3);}
 if(frame%38===0)addCoin();
 for(let i=drops.length-1;i>=0;i--){
  const d=drops[i];d.y+=d.speed;
  ctx.font='32px sans-serif';ctx.textAlign='center';ctx.fillText('🪙',d.x,d.y);
  if(d.y>=bag.y-4&&d.y<=bag.y+bag.h&&d.x>=bag.x-5&&d.x<=bag.x+bag.w+5){
   money++;stats();drops.splice(i,1);message.textContent=money>=10?'🎉 У тебя достаточно монет! Жми «Автомат».':'Монета поймана! Лови ещё!';continue;
  }
  if(d.y>580)drops.splice(i,1);
 }
 if(left)bag.x-=6;if(right)bag.x+=6;bag.x=Math.max(0,Math.min(430,bag.x));
 ctx.fillStyle='#ffd43b';ctx.fillRect(bag.x,bag.y,bag.w,bag.h);
 ctx.fillStyle='#fff0a6';ctx.fillRect(bag.x+7,bag.y+5,bag.w-14,6);
 ctx.font='26px sans-serif';ctx.fillText('🧺',bag.x+bag.w/2,bag.y-5);
 frame++;requestAnimationFrame(draw);
}
function hold(id,which){const b=document.getElementById(id);b.addEventListener('pointerdown',e=>{e.preventDefault();which(true)});['pointerup','pointercancel','pointerleave'].forEach(ev=>b.addEventListener(ev,()=>which(false)));}
hold('left',v=>left=v);hold('right',v=>right=v);
canvas.addEventListener('pointerdown',moveBasket);canvas.addEventListener('pointermove',e=>{if(e.buttons)moveBasket(e)});
function moveBasket(e){const r=canvas.getBoundingClientRect();bag.x=Math.max(0,Math.min(430,(e.clientX-r.left)*520/r.width-bag.w/2));}
document.addEventListener('keydown',e=>{if(e.key==='ArrowLeft')left=true;if(e.key==='ArrowRight')right=true});
document.addEventListener('keyup',e=>{if(e.key==='ArrowLeft')left=false;if(e.key==='ArrowRight')right=false});
const machine=document.getElementById('machine');
document.getElementById('openMachine').onclick=()=>machine.style.display='flex';
document.getElementById('close').onclick=()=>machine.style.display='none';
document.getElementById('spin').onclick=()=>{
 if(money<10){document.getElementById('prize').textContent='Не хватает монет! Поймай ещё 🪙';return;}
 money-=10;stats();
 let total=prizes.reduce((a,p)=>a+p[3],0),r=Math.random()*total,win=prizes[0];
 for(const p of prizes){r-=p[3];if(r<=0){win=p;break;}}
 const ids=['s1','s2','s3'];let count=0;const btn=document.getElementById('spin');btn.disabled=true;
 const timer=setInterval(()=>{
  ids.forEach(id=>document.getElementById(id).textContent=prizes[Math.floor(Math.random()*prizes.length)][0]);
  count++;
  if(count>=12){clearInterval(timer);ids.forEach(id=>document.getElementById(id).textContent=win[0]);items++;stats();document.getElementById('prize').textContent='Ты выиграл(а): '+win[1]+' — '+win[2]+'! 🎉';btn.disabled=false;message.textContent='Новый предмет в коллекции!';}
 },100);
};
stats();draw();
})();
</script>
</body></html>
