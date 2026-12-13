# Portfolio-
<!doctype html>
<html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#050505">
<title>Vadim Mazanov — Cybersecurity & Plucks</title>
<style>
*{box-sizing:border-box}
:root{--pad:clamp(20px,4vw,72px);color-scheme:dark;scroll-behavior:smooth}
body{background:#050505;color:#efefea;font:16px/1.45 'Courier New',monospace;margin:0}
a,button{color:inherit;font:inherit;text-decoration:none;cursor:pointer;background:none;border:0;padding:0}
header,.base,footer,.meta,.social{display:flex;justify-content:space-between;align-items:center}
header,.base,footer{padding:0 var(--pad);font-size:14px}
header{position:fixed;inset:0 0 auto;height:86px;z-index:5;mix-blend-mode:difference;color:white}
.name{margin-right:auto}
.talk{margin-right:5vw}
header a,footer a,.social a,article p a,#about a{background-image:linear-gradient(currentColor,currentColor);background-repeat:no-repeat;background-position:left bottom;background-size:0 1px;transition:background-size .35s}
header a:hover,footer a:hover,.social a:hover,article p a,#about a{background-size:100% 1px}
button{min-height:44px;display:flex;align-items:center;gap:12px}
i{width:22px;height:8px;position:relative}
i:before,i:after{content:"";position:absolute;left:0;right:0;top:0;height:1px;background:white;transition:.4s}
i:after{top:7px}
.open i:before{transform:translateY(3.5px) rotate(45deg)}
.open i:after{transform:translateY(-3.5px) rotate(-45deg)}
nav{position:fixed;inset:0;z-index:4;display:grid;align-content:center;justify-content:center;background:#101012;clip-path:inset(0 0 100%);transition:clip-path .65s cubic-bezier(.7,0,.15,1);visibility:hidden;transition-property:clip-path,visibility}
.open{overflow:hidden}
.open nav{clip-path:inset(0);visibility:visible}
nav a{font-size:clamp(42px,8vw,14vh);letter-spacing:-.075em;line-height:1.18;transform:translateY(-40px);opacity:0;transition:.45s}
.open nav a{transform:none;opacity:1;transition-delay:.2s}
nav sup{font-size:14px;letter-spacing:0;margin-left:1em;vertical-align:top}
nav a:hover{color:#b8a0ff}
#home{position:relative;height:100vh;height:100svh;min-height:480px;overflow:hidden}
canvas{width:100%;height:100%;position:absolute;inset:0;pointer-events:none}
.hero{position:absolute;top:66%;width:100%;text-align:center;animation:up 1s both}
h1,h2,h3,p{font-weight:400;margin:0}
h1{font-size:clamp(26px,3.4vw,68px);letter-spacing:-.055em;line-height:1.15;text-transform:uppercase;text-shadow:0 2px 12px #000}
.hero p{font-size:clamp(14px,1.24vw,20px);color:#bcbcb8;margin-top:1em;animation:up 1s .4s both}
.base{position:absolute;bottom:max(20px,4vh);width:100%;color:#bbb}
.base a{display:flex;gap:12px;align-items:center}
.mouse{width:15px;height:24px;border:1px solid;border-radius:10px;display:flex;justify-content:center}
.mouse:before{content:'';width:2px;height:5px;background:white;margin-top:4px;animation:scroll 1.7s infinite}
@keyframes scroll{to{opacity:0;transform:translateY(10px)}}
@keyframes up{from{opacity:0;transform:translateY(30px);filter:blur(8px)}}
main>section:not(#home){width:min(920px,100% - 2 * var(--pad));margin:auto;padding-top:110px}
h2,.meta{text-transform:uppercase;font-size:15px;letter-spacing:.04em}
h2{padding-bottom:20px;border-bottom:1px solid #333;margin-bottom:36px}
article{margin-bottom:10vh}
.poster{position:relative;aspect-ratio:1.8;overflow:hidden;display:grid;place-items:center}
.violet{background:radial-gradient(ellipse at 50% 100%,#b768fa,#4b22c0 50%,#180f49)}
.mint{background:radial-gradient(ellipse at 60% 100%,#003933,#030e12 75%)}
strong{position:relative;font:bold clamp(52px,10vw,136px)/1 Arial,sans-serif;letter-spacing:-.09em;text-shadow:0 4px 40px #28135a77;mix-blend-mode:screen}
.meta{margin:18px 0}
h3{font-size:inherit}
article p{color:#b9b9b9;max-width:54ch}
#about p,#contact p{font:normal clamp(32px,5.1vw,76px)/1.14 Arial,sans-serif;letter-spacing:-.052em}
#contact{padding-bottom:16vh}
.social{margin-top:40px;justify-content:start;gap:35px}
footer{border-top:1px solid #333;height:96px;color:#bbb}
.enter{animation:up .9s both}
.poster.enter{animation:unfold 1.15s cubic-bezier(.2,.7,.15,1) both}
@keyframes unfold{from{clip-path:inset(16% 25%);transform:scale(.94)}to{clip-path:inset(0);transform:scale(1)}}
.still *,.still *:before{animation:none!important;transition:none!important}
html:has(.still){scroll-behavior:auto}
@media(max-width:600px){header,.base,footer{font-size:12px}header{height:68px}.talk{margin-right:6vw}.base a{gap:7px}.hero{top:63%}.poster{aspect-ratio:1.25}article p{font-size:15px}.meta{font-size:13px}}
@media(max-height:540px){header{height:52px}.hero p{margin-top:5px}.base{bottom:6px}}
</style>
</head>
<body>
<header><a href="#home" class="name">vadim mazanov</a><a class="talk" href="#contact">let’s talk</a><button id="menu" aria-expanded="false" aria-controls="links">menu <i></i></button></header>
<nav id="links" inert><a href="#home">Home<sup>01</sup></a><a href="#work">Work<sup>02</sup></a><a href="#about">About<sup>03</sup></a><a href="#contact">Contact<sup>04</sup></a></nav>
<main>
<section id="home">
<canvas id="form" aria-hidden="true"></canvas>
<div class="hero"><h1 aria-label="Vadim Mazanov">Vadim Mazanov</h1><p>Cybersecurity specialist<br>and founder of Plucks</p></div>
<div class="base"><a href="#work"><span class="mouse"></span>scroll to explore</a><button id="pause" aria-pressed="false">pause motion</button></div>
</section>
<section id="work">
<h2>Selected work</h2>
<article><div class="poster violet"><canvas id="plucks" aria-hidden="true"></canvas><strong>Plucks</strong></div>
<div class="meta"><span>01</span><h3>Plucks</h3></div>
<p>I founded Plucks. If you’d like to know more about the project, <a href="https://t.me/schengeno">send me a message</a>.</p></article>
<article><div class="poster mint"><canvas id="waves" aria-hidden="true"></canvas></div>
<div class="meta"><span>02</span><h3>Cybersecurity</h3></div>
<p>I work in cybersecurity. To discuss a security project, <a href="#contact">get in touch</a>.</p></article>
</section>
<section id="about"><h2>About me</h2><p>I’m Vadim Mazanov, a cybersecurity specialist and the founder of <a href="#work">Plucks</a>.</p></section>
<section id="contact"><h2>Contact</h2><p>Let’s talk.</p><div class="social"><a href="https://t.me/schengeno" target="_blank" rel="noopener noreferrer">Telegram</a><a href="https://instagram.com/deanmalloryew" target="_blank" rel="noopener noreferrer">Instagram</a></div></section>
</main>
<footer>© 2026 Vadim Mazanov<a href="#home">back to top</a></footer>
<script>
const $=s=>document.querySelector(s),body=document.body;
const menu=$('#menu'),links=$('#links'),pause=$('#pause');
function openMenu(on){
 body.classList.toggle('open',on);
 links.inert=!on;
 menu.setAttribute('aria-expanded',String(on));
 for(const el of document.querySelectorAll('main,footer'))el.inert=on;
}
menu.onclick=()=>openMenu(links.inert);
document.addEventListener('click',e=>{if(e.target.closest('a'))openMenu(false)});
document.addEventListener('keydown',e=>{if(e.key==='Escape'&&!links.inert){openMenu(false);menu.focus()}});
const motion=matchMedia('(prefers-reduced-motion: reduce)');
let still=motion.matches,time=0,last=0,tx=0,ty=0,x=0,y=0;
const sin=Math.sin,cos=Math.cos,TAU=Math.PI*2;
const panels=[...document.querySelectorAll('canvas')].map(el=>({el,c:el.getContext('2d')}));
function resize(){
 for(const p of panels){
  const {clientWidth:w,clientHeight:h}=p.el,d=Math.min(devicePixelRatio,1.75);
  p.w=w;p.h=h;p.el.width=w*d;p.el.height=h*d;p.c.setTransform(d,0,0,d,0,0)
 }
 render()
}
window.addEventListener('pointermove',e=>{tx=e.clientX/innerWidth-.5;ty=e.clientY/innerHeight-.5},{passive:true});
document.documentElement.onpointerleave=()=>{tx=ty=0};
// Parametric trefoil with a moving local frame for the particle surface.
const dots=[];
const rows=innerWidth<650?265:390;
for(let i=0;i<rows;i++){
 const t=i/rows*TAU,a=sin(t)+2*sin(2*t),b=cos(t)-2*cos(2*t),z=-sin(3*t);
 const u=cos(t)+4*cos(2*t),v=-sin(t)+4*sin(2*t),q=-3*cos(3*t);
 const len=Math.hypot(u,v,q),l=Math.hypot(u,v);
 for(let j=0;j<60;j++){
  const theta=TAU*j/60+t*3,ct=cos(theta),st=sin(theta),
  nx=(-v*ct-u*q*st/len)/l,ny=(u*ct-v*q*st/len)/l,nz=l*st/len;
  dots.push([a,b,z,nx,ny,nz,t,Math.random()**14,theta])
 }
}
function figure({c,w,h},t,scroll){
 const angle=t*.24+x*1.4+scroll*2.7,tilt=.34+.36*sin(t*.33)+y*1.15+scroll;
 const ca=cos(angle),sa=sin(angle),cb=cos(tilt),sb=sin(tilt);
 const scale=Math.min(w*.111,h*.071),cx=w*.5,cy=h*.371;
 const intro=still?0:Math.max(0,1-time/1.68)**3;
 c.clearRect(0,0,w,h);
 c.fillStyle='#f4f5ff';
 for(const [a,b,z,nx,ny,nz,k,noise,theta] of dots){
  const r=.66+.095*sin(5*k+t*1.6)+noise*.27+(intro*7+scroll*4)*(.2+noise);
  const X=a+r*nx,Y=b+r*ny,Z=z+r*nz;
  const u=X*ca-Z*sa,v=X*sa+Z*ca,depth=Y*sb+v*cb;
  const facing=ny*sb+(nx*sa+nz*ca)*cb;
  if(facing<-.12&&noise<.5)continue;
  const light=.5+.5*sin(3*theta+2*k-t*.9);
  const s=scale*11/(12-depth);
  const size=Math.max(.65,scale*.023)*(.75+light*.66+noise*.45);
  c.globalAlpha=Math.max(0,Math.min(1,(.12+.47*light+.38*Math.pow(1-Math.abs(facing),3))*(.75+depth*.105))*(1-intro*.94));
  c.fillRect(cx+u*s,cy+(Y*cb-v*sb)*s,size,size)
 }
 c.globalAlpha=1
}
function ribbons({c,w,h},t){
 c.clearRect(0,0,w,h);
 for(let j=0;j<112;j++){
  const f=j/111;
  c.beginPath();
  for(let i=0;i<=150;i++){
   const u=i/150,phase=u*6.5+t*.6+f*3+x;
   c.lineTo(w*u,h*(.5+.28*sin(phase)+.16*cos(u*9-f*4+t*.32)+y*.2))
  }
  c.strokeStyle='hsla('+(225+f*95)+',100%,'+(65+26*cos(5*f+t))+ '%,'+(.17+.62*f)+')';
  c.lineWidth=.65+f*1.6;c.stroke()
 }
}
function grid({c,w,h},t){
 c.clearRect(0,0,w,h);
 for(let j=0;j<65;j++){
  const f=j/65;
  for(let i=-15;i<116;i++){
   const u=i/100,r=Math.hypot(u-.5-x*.48,(f-.5-y*.42)*.67);
   const signal=sin(r*21-t*2.4)*Math.exp(-r*1.9),s=(.8+f*2.8)*(1+.6*signal);
   const pos=h*(.18+f*.71+signal*.32+.11*sin(7*u+t+4*f));
   c.fillStyle=signal>.35?'#dbfff8':signal<-.2?'#167e86':'#50ebcb';
   c.globalAlpha=.3+f*.68;c.fillRect((u-.5)*w*(.8+.65*f)+w*.5,pos,s,s)
  }
 }
 c.globalAlpha=1
}
function render(){
 panels.forEach((p,i)=>{
  const rect=p.el.getBoundingClientRect();
  if(rect.bottom<0||rect.top>innerHeight)return;
  const shift=still?0:-rect.top/innerHeight;
  if(i===0)figure(p,time,Math.max(0,shift));
  else (i===1?ribbons:grid)(p,time+shift*2)
 })
}
let raf;
function loop(now){
 const dt=Math.min(.05,(now-last)/1000);last=now;
 if(links.inert&&!document.hidden){
  time+=dt;x+=(tx-x)*.075;y+=(ty-y)*.075;render()
 }
 raf=requestAnimationFrame(loop)
}
function setMotion(on){
 still=on;body.classList.toggle('still',on);
 pause.textContent=on?'play motion':'pause motion';
 pause.setAttribute('aria-pressed',String(on));cancelAnimationFrame(raf);
 if(on){time=Math.max(time,1.7);render()}else raf=requestAnimationFrame(loop)
}
pause.onclick=()=>setMotion(!still);
motion.addEventListener('change',e=>setMotion(e.matches));
window.addEventListener('resize',resize);
window.addEventListener('scroll',()=>{if(still)render()},{passive:true});
resize();setMotion(still);
const observer=new IntersectionObserver(list=>{
 for(const entry of list)if(entry.isIntersecting){entry.target.classList.add('enter');observer.unobserve(entry.target)}
},{threshold:.13});
document.querySelectorAll('.poster,h2,.meta,article p,#about p,#contact p,.social').forEach(el=>observer.observe(el));
const heading=$('h1'),nameText=heading.textContent;
if(!still){
 const start=performance.now();
 function decode(now){
  const i=(now-start)/67;
  heading.textContent=[...nameText].map((ch,j)=>ch===' '||j<i?ch:'01+*%#'[Math.floor(Math.random()*6)]).join('');
  if(i<nameText.length&&!still)requestAnimationFrame(decode);else heading.textContent=nameText
 }
 requestAnimationFrame(decode)
}
</script>
</body></html>
