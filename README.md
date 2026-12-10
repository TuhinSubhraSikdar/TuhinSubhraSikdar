<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Bug Slayer – Tuhin's Dev Dojo</title>
<meta name="claude:search" content="Bug Slayer is a quick anime-styled browser arcade game. Tap or click falling bugs before they hit the ground, chase combos and golden 404 bugs, and beat your best score under a pink-and-violet night sky with falling sakura petals. Similar to whack-a-mole or fruit ninja.">
<link href="https://fonts.googleapis.com/css2?family=Dela+Gothic+One&family=M+PLUS+Rounded+1c:wght@500;800&display=swap" rel="stylesheet">
<style>
:root{--ink:#fff6fb;--sky1:#1a1040;--sky2:#6a2c91;--sky3:#ff7eb6;--accent:#00e5ff;--gold:#ffd23f;color-scheme:dark}
*{box-sizing:border-box}
html,body{height:100%;margin:0;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);background:var(--sky1);color:var(--ink);font-family:'M PLUS Rounded 1c',system-ui,sans-serif;overflow:hidden;touch-action:manipulation;user-select:none}
#wrap{position:relative;height:100%;background:linear-gradient(180deg,var(--sky1),var(--sky2) 60%,var(--sky3))}
#moon{position:absolute;right:8%;top:10%;width:min(22vw,140px);aspect-ratio:1;border-radius:50%;background:radial-gradient(circle at 35% 35%,#fff,#ffe9f4 60%,#ffc2dd);box-shadow:0 0 60px 20px #ff9ccc66}
canvas{position:absolute;inset:0;width:100%;height:100%}
#hud{position:absolute;left:0;right:0;top:0;display:flex;justify-content:space-between;padding:14px 18px;font-weight:800;font-size:clamp(14px,3.5vw,20px);pointer-events:none;text-shadow:0 2px 8px #0008}
#ui{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;text-align:center;padding:24px;background:#1a104099;backdrop-filter:blur(3px)}
#ui.hide{display:none}
h1{font-family:'Dela Gothic One',sans-serif;font-weight:400;font-size:clamp(34px,9vw,68px);margin:0;line-height:1;transform:rotate(-3deg);text-shadow:4px 4px 0 #ff3d8b,8px 8px 0 #0006}
p{margin:0;max-width:34ch;line-height:1.5}
button{font:800 20px 'M PLUS Rounded 1c',sans-serif;color:#1a1040;background:var(--accent);border:0;border-radius:999px;padding:14px 38px;cursor:pointer;box-shadow:0 6px 0 #0088a0;transition:transform .08s,box-shadow .08s}
button:active{transform:translateY(5px);box-shadow:0 1px 0 #0088a0}
button:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
@media (prefers-reduced-motion:reduce){h1{transform:none}}
</style></head><body>
<div id="wrap"><div id="moon"></div><canvas id="c" aria-label="Game area"></canvas>
<div id="hud"><span id="sc">Score 0</span><span id="cb"></span><span id="lv">♥♥♥♥♥</span></div>
<div id="ui"><h1 id="t">BUG<br>SLAYER</h1><p id="m">Tap the bugs before they hit the ground. Golden 404s are worth 5. Five escapes and it's over.</p><button id="b">Start</button></div></div>
<script>
const cv=document.getElementById('c'),x=cv.getContext('2d'),$=id=>document.getElementById(id);
let W,H,bugs=[],fx=[],petals=[],score=0,lives=5,combo=0,run=false,last=0,spawn=0,best=0;
try{best=+localStorage.getItem('bs-best')||0}catch(e){}
function rs(){const d=devicePixelRatio||1;W=cv.clientWidth;H=cv.clientHeight;cv.width=W*d;cv.height=H*d;x.setTransform(d,0,0,d,0,0)}
addEventListener('resize',rs);rs();
for(let i=0;i<30;i++)petals.push({x:Math.random()*innerWidth,y:Math.random()*innerHeight,s:4+Math.random()*6,v:20+Math.random()*30,r:Math.random()*6})
function add(){const g=Math.random()<.12,s=g?30:24+Math.random()*10;bugs.push({x:s+Math.random()*(W-2*s),y:-s,s,g,v:(70+score*2.2+Math.random()*50)*(g?1.4:1),w:Math.random()*6})}
function hit(px,py){if(!run)return;for(let i=bugs.length-1;i>=0;i--){const b=bugs[i];if(Math.hypot(b.x-px,b.y-py)<b.s+14){bugs.splice(i,1);combo++;score+=(b.g?5:1)*(1+Math.floor(combo/5));for(let k=0;k<10;k++)fx.push({x:b.x,y:b.y,a:Math.random()*6.28,v:60+Math.random()*120,l:.5,c:b.g?'#ffd23f':'#ff7eb6'});return}}combo=0}
cv.addEventListener('pointerdown',e=>{const r=cv.getBoundingClientRect();hit(e.clientX-r.left,e.clientY-r.top)});
function end(){run=false;const nb=score>best;if(nb){best=score;try{localStorage.setItem('bs-best',best)}catch(e){}}
$('t').innerHTML='GAME<br>OVER';$('m').textContent='Score '+score+(nb?' – new best!':' · Best '+best);$('b').textContent='Play again';$('ui').classList.remove('hide')}
function start(){bugs=[];fx=[];score=0;lives=5;combo=0;spawn=0;run=true;last=performance.now();$('ui').classList.add('hide');requestAnimationFrame(loop)}
$('b').onclick=start;
function loop(t){const dt=Math.min((t-last)/1000,.05);last=t;x.clearRect(0,0,W,H);
for(const p of petals){p.y+=p.v*dt;p.x+=Math.sin(p.y/40+p.r)*20*dt;if(p.y>H){p.y=-10;p.x=Math.random()*W}x.fillStyle='#ffc2dd99';x.beginPath();x.ellipse(p.x,p.y,p.s,p.s/2,p.r+p.y/50,0,6.28);x.fill()}
if(run){spawn-=dt;if(spawn<=0){add();spawn=Math.max(.35,1.1-score*.012)}
for(let i=bugs.length-1;i>=0;i--){const b=bugs[i];b.y+=b.v*dt;if(b.y>H-8){bugs.splice(i,1);if(!b.g){lives--;combo=0;if(lives<=0)end()}}}}
for(const b of bugs){x.save();x.translate(b.x+Math.sin(b.y/30+b.w)*6,b.y);x.font=b.s*1.6+'px serif';x.textAlign='center';x.textBaseline='middle';if(b.g){x.shadowColor='#ffd23f';x.shadowBlur=20;x.fillText('🪲',0,0);x.font='800 13px sans-serif';x.fillStyle='#fff';x.shadowBlur=0;x.fillText('404',0,b.s+4)}else x.fillText('🐛',0,0);x.restore()}
for(let i=fx.length-1;i>=0;i--){const f=fx[i];f.l-=dt;if(f.l<=0){fx.splice(i,1);continue}f.x+=Math.cos(f.a)*f.v*dt;f.y+=Math.sin(f.a)*f.v*dt;x.globalAlpha=f.l*2;x.fillStyle=f.c;x.fillRect(f.x,f.y,5,5)}x.globalAlpha=1;
$('sc').textContent='Score '+score;$('cb').textContent=combo>2?'Combo ×'+combo:'';$('lv').textContent='♥'.repeat(Math.max(lives,0));
if(run||fx.length)requestAnimationFrame(loop)}
requestAnimationFrame(loop);
</script></body></html>
