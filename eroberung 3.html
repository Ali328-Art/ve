<!doctype html>
<html lang="de"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Eroberung</title>
<meta name="claude:search" content="Echtzeit-Eroberungsspiel im Browser im Stil von Frontwars und OpenFront. Man erobert Gebiete auf einer Karte gegen bis zu 100 Computergegner (Bots), deren Anzahl vor dem Start eingestellt wird. Mit Inseln, Städten (Gold), Schiffen für Überfahrten, Truppen und Rangliste.">
<style>
:root{--bg:#eef0f3;--fg:#14171c;--card:#fff;--mut:#5b6572;--ac:#e0a100;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d1117;--fg:#e8ecf1;--card:#171c24;--mut:#8b96a5}}
:root[data-theme="dark"]{--bg:#0d1117;--fg:#e8ecf1;--card:#171c24;--mut:#8b96a5}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font:15px/1.4 system-ui,-apple-system,Segoe UI,sans-serif}
.wrap{max-width:1400px;margin:0 auto;padding:12px}
h1{margin:8px 0 4px;font-size:26px}
.card{background:var(--card);border-radius:14px;padding:16px;margin:10px 0}
.mut{color:var(--mut)}
button{font:inherit;border:0;border-radius:10px;padding:10px 16px;background:var(--ac);color:#111;font-weight:600;cursor:pointer}
button.s{background:var(--card);color:var(--fg);border:1px solid var(--mut);padding:6px 12px}
button.s.on{background:var(--ac);color:#111;border-color:var(--ac)}
input[type=range]{width:100%;accent-color:var(--ac)}
#game{display:none;flex-direction:column;height:calc(100vh - 24px);height:calc(100dvh - 24px - env(safe-area-inset-top,0px) - env(safe-area-inset-bottom,0px))}
#game>*{flex:none}
#mw{flex:1 1 0;min-height:0;position:relative;background:#0b1a38;border-radius:10px;overflow:hidden}
#vp{position:absolute;inset:0;overflow:auto;display:flex;touch-action:pan-x pan-y}
#cv{flex:none;margin:auto}
#ov{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;background:none;border-radius:0}
#vig{position:absolute;inset:0;pointer-events:none;box-shadow:inset 0 0 90px 20px rgba(220,30,30,0);transition:box-shadow .4s}
#vig.hit{box-shadow:inset 0 0 90px 20px rgba(220,30,30,.65)}
.fl{position:absolute;background:rgba(10,16,30,.8);color:#e8ecf1;border-radius:10px;padding:8px 10px;font-size:13px}
#tl{left:8px;top:8px}#tr{right:8px;top:8px;display:flex;gap:6px;align-items:center}
#evp{right:8px;bottom:8px;width:230px;max-width:46%}
.bd{background:#000;border-radius:6px;padding:2px 8px;font-weight:700;font-size:11px;letter-spacing:1px}
#bb{background:#0b1220;border-radius:12px;padding:6px;margin-top:6px}
#bld{display:flex;gap:6px;overflow-x:auto}
#bld button{background:#1c2536;color:#d9a441;border:2px solid transparent;border-radius:8px;padding:3px 6px;min-width:64px;display:flex;flex-direction:column;align-items:center;font-size:12px}
#bld button.on{border-color:#fff;color:#fff}#bld i{font-style:normal;font-weight:700}
#st{display:flex;gap:8px;margin-top:6px;align-items:stretch}
#gd,#sw{background:#1c2536;color:#f1c40f;padding:6px 12px;border-radius:8px;font-weight:700;white-space:nowrap;display:flex;align-items:center}
#sw{color:#fff}
#tb{position:relative;flex:1;background:#2a1418;border-radius:8px;overflow:hidden;min-height:34px}
#tf{position:absolute;left:0;top:0;bottom:0;background:#e5484d;width:50%}
#tt{position:absolute;left:10px;top:50%;transform:translateY(-50%);font-weight:700;color:#fff;pointer-events:none;text-shadow:0 1px 2px #000;white-space:nowrap}
#tb input{position:absolute;inset:0;width:100%;height:100%;margin:0;opacity:.02}
#hd{position:absolute;top:0;bottom:0;width:6px;background:#fff;border-radius:3px;pointer-events:none}
.hud{display:flex;flex-wrap:wrap;gap:6px 18px;align-items:center;margin-bottom:8px}
.hud b{font-size:17px}
canvas{width:100%;display:block;image-rendering:pixelated;border-radius:10px;background:#0e2233;touch-action:manipulation;cursor:crosshair}
.row{display:flex;flex-wrap:nowrap;overflow-x:auto;gap:8px;align-items:center;margin-top:10px}
.row label{flex:0 0 200px}
.row button{white-space:nowrap}
#board{margin-top:8px;display:flex;flex-wrap:wrap;gap:4px 14px;font-size:13px}
#board i{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:5px}
#end{display:none;position:fixed;inset:0;background:rgba(0,0,0,.65);align-items:center;justify-content:center;z-index:5}
#end div{background:var(--card);padding:26px;border-radius:16px;text-align:center}
#end h2{margin:0 0 12px}
</style><script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script></head><body>
<div class="wrap">
<div id="menu">
<h1>Eroberung</h1>
<p class="mut">Erobere die Karte, bevor die Bots es tun.</p>
<div class="card">
<label>Anzahl Bots: <b id="nv">30</b>
<input id="n" type="range" min="1" max="100" value="30"></label>
<p class="mut">Modus Angriff: Tippe auf ein Gebiet neben deinem eigenen. Modus Stadt: Tippe auf dein Land, um eine Stadt für Gold zu bauen (mehr Truppen, mehr Gold). Im Modus Angriff schickt ein Tippen auf Land über dem Wasser ein Schiff (max. 3). Hafen: bringt Handelsschiffe und Gold. Kriegsschiff: tippe auf Wasser, es versenkt gegnerische Handelsschiffe in der Nähe. Gewinnen: 70 % der Karte oder alle Bots besiegen.</p>
<label>Dein Name <input id="pname" maxlength="14" placeholder="Spieler" style="padding:8px;border-radius:8px"></label><br><br><label>Kartengröße <select id="sz"><option value="0">Klein</option><option value="1" selected>Mittel</option><option value="2">Groß</option></select></label><br><br><button id="go">Einzelspieler starten</button> <hr><b>Mit Freunden (nur auf der GitHub-Seite)</b><br><button class="s" id="hl">Lobby erstellen</button> <input id="jc" placeholder="Code" size="7" style="padding:8px;border-radius:8px"> <button class="s" id="jl">Beitreten</button><p id="ls" class="mut"></p>
</div></div>
<div id="game">
<div id="mw"><div id="vp"><canvas id="cv"></canvas></div><canvas id="ov"></canvas><div id="vig"></div>
<div class="fl" id="tl"><span class="bd">KLASSISCH</span><div id="board" style="margin-top:6px"></div></div>
<div class="fl" id="tr"><button class="s" id="zo">−</button><button class="s" id="zi">+</button><button class="s" id="sp">1x</button><button class="s" id="pz">⏸</button><button class="s" id="mn">⎋</button><b id="tm">0m 0s</b></div>
<div class="fl" id="evp"><b>Ereignisse</b><div id="evl"></div></div>
<div id="msg" class="fl" style="left:50%;top:8px;transform:translateX(-50%);display:none"></div></div>
<div id="bb"><div id="bld"><button data-m="city"><canvas class="bi" width="40" height="40"></canvas><i id="c_city"></i></button><button data-m="fac"><canvas class="bi" width="40" height="40"></canvas><i id="c_fac"></i></button><button data-m="port"><canvas class="bi" width="40" height="40"></canvas><i id="c_port"></i></button><button data-m="def"><canvas class="bi" width="40" height="40"></canvas><i id="c_def"></i></button><button data-m="silo"><canvas class="bi" width="40" height="40"></canvas><i id="c_silo"></i></button><button data-m="sam"><canvas class="bi" width="40" height="40"></canvas><i id="c_sam"></i></button><button data-m="navy"><canvas class="bi" width="40" height="40"></canvas><i id="c_navy"></i></button><button data-m="atom"><canvas class="bi" width="40" height="40"></canvas><i id="c_atom"></i></button><button data-m="hyd"><canvas class="bi" width="40" height="40"></canvas><i id="c_hyd"></i></button><button data-m="mirv"><canvas class="bi" width="40" height="40"></canvas><i id="c_mirv"></i></button></div>
<div id="st"><div id="gd">🪙&nbsp;<span id="hG">0</span></div><div id="tb"><div id="tf"></div><span id="tt"></span><input id="r" type="range" min="10" max="100" step="5" value="40"><div id="hd"></div></div><div id="sw">⚔&nbsp;<span id="sA">0</span></div></div></div>
<b id="rv" hidden>40</b></div>
<div id="end"><div><h2 id="et"></h2><button id="ea">Nochmal</button></div></div>
<script>
let base,elev,ports,trade,navy,W,H,N,img,u32,gold,cities,coast,samp,city,cityList,ships,mode='atk';const $=id=>document.getElementById(id),cv=$('cv'),ctx=cv.getContext('2d');


let own,P,terr,troops,alive,att,tk,landN,pal,timer=null,speed=1,paused=false,nb=30;
const rgb=(r,g,b)=>(255<<24)|(b<<16)|(g<<8)|r;
function hsl(h,s,l){const a=s*Math.min(l,1-l),f=n=>{const k=(n+h/30)%12;return(l-a*Math.max(-1,Math.min(k-3,9-k,1)))*255|0};return[f(0),f(8),f(4)]}
function col(p){return p===me?[255,212,0]:hsl((p*137.5)%360,.65,.5)}
function layer(gw,gh){const g=Array.from({length:(gw+1)*(gh+1)},()=>rng()),s=t=>t*t*(3-2*t);
return(x,y)=>{const u=x/W*gw,v=y/H*gh,i=u|0,j=v|0,a=s(u-i),b=s(v-j),q=(i,j)=>g[j*(gw+1)+i];
return q(i,j)*(1-a)*(1-b)+q(i+1,j)*a*(1-b)+q(i,j+1)*(1-a)*b+q(i+1,j+1)*a*b}}

const POLY=[
[-168,66,-162,70,-156,71,-141,70,-128,70,-115,68,-100,68,-95,72,-85,69,-82,66,-88,64,-94,60,-93,57,-85,55,-80,52,-79,57,-77,62,-70,60,-65,60,-62,57,-58,54,-56,52,-60,48,-66,50,-64,46,-67,45,-70,43,-70,41.5,-74,40,-76,37,-76,35,-81,31,-80,26,-81,25,-83,28,-85,30,-89,30,-94,29.5,-97,26,-97,22,-96,19,-92,18.5,-90,21,-87,21,-88,16,-84,15.5,-83,12,-82,9,-79,9,-77.5,8.5,-79,7.5,-81,8,-84,9.8,-86,11,-87,13,-92,14.5,-96,15.7,-101,17.5,-105,20,-107,24,-111,28,-114,31.5,-115,30,-117,32.5,-120,34.5,-122,37,-124,40.5,-124.5,43,-124,47,-123,49,-127,51,-130,54,-134,57,-138,59,-146,60.5,-152,59,-158,57,-164,55,-160,58.5,-165,61,-166,64],
[-73,78,-60,82,-35,83.5,-20,82,-18,76,-22,70,-30,68,-40,65,-43,60,-48,61,-52,65,-54,69,-58,75,-66,76.5],
[-77,8.5,-72,12,-68,11,-62,10.5,-60,8,-55,6,-52,4.5,-50,0,-45,-2,-40,-3,-35,-5.5,-35,-9,-38,-13,-39,-18,-41,-22,-45,-23.5,-48,-26,-49,-29,-53,-34,-57,-35,-58,-38.5,-62,-39,-65,-41,-64,-45,-67,-47,-66,-50,-69,-52,-68,-55,-72,-54,-75,-50,-74,-44,-73,-38,-71.5,-31,-70.5,-25,-70,-18,-76,-14,-79,-8,-81,-5,-80,-2,-80,1,-78,2.5,-77.5,6.5],
[-9,37,-9,43,-2,43.5,-1.5,46,-4.5,48.5,-1.5,49.5,2,51,4,52,8,54,8,57,10.5,57.5,10.5,54.5,14,54,19,54.5,21,57,24,57,24,60,22,60.5,21.5,63,25,65.5,22,65.8,18,63,17,61,19,59.5,16,56.5,13,55.5,11,58,8,58,5,59.5,5,62,10,64,14,67.5,19,70,26,71,31,70,33,69.5,41,67,40,66,34,66.5,36,64,40,65,44,66,44,68,54,68.5,60,69,68,69,69,73,78,72.5,88,75.5,100,77,112,74,130,71,140,72,150,71,160,69.5,170,70,180,68.5,180,65,178,64.5,173,64,179,62,170,60,164,60,162,57.5,156,51,156,58,160,61,155,59.5,143,59,137,54,141,52.5,140,48,135,43,132,43,129,41,128,39,129,36,126.5,34.5,126,37,125,39.5,121.5,39,121,41,118,39,119,37,122.5,37,121,34,122,30,121,28,119,25,114,22.5,110,21,108,21.5,106.5,19,109,15,109,11.5,105,8.7,103,10.5,100,13.5,99,10,100.5,7,103.5,1.4,101,3,98.5,8,98,13,97.5,16.5,94.5,16,94,19.5,92,22,90,22,86.5,20,80.5,15.5,80,10,77.5,8,76,10.5,73,17,72.8,21,70,21,68,23.5,66.5,25.5,62,25.2,57,25.8,56.5,27,52,27.5,50.5,29.5,48.5,30,48,29.5,50,26,51.5,24.5,54,24,56,26,56.3,24.8,58.5,23.5,59.5,22.5,57.5,19,55,17,52,16,45,13,43,13.5,42.5,16,39,21.5,37,25.5,35,28,34.5,29.5,34,31.2,35.5,33.5,36,36.5,33,36.2,30,36.5,27.5,37,26.5,39.5,29,41,31,41.2,36,41.7,41,41,41.5,42.5,38,44.5,37,46.5,33.5,46,30.5,46.3,29.5,45,28.5,43.5,27.5,42.5,26,40.7,23,40,24,38,22,36.5,21,38.5,19.5,41.5,16.5,43.5,13.5,45.5,12.4,44.5,13.5,43.5,16,41.8,18.5,40.2,16.5,38.8,15.7,38,15.8,40,12.5,41.5,10.5,43.2,8.8,44.4,6.5,43.1,3.5,43.4,3,42,0.5,40.5,-0.5,38.5,-2,36.8,-5.3,36,-6.3,36.8],
[-6,35.8,-2,35.2,3,36.8,10,37.2,11,33.5,15,32.3,20,32.5,20,30.5,25,31.7,29,31,32.3,31.3,34.2,31.3,34.9,29.5,33.5,27.5,32.5,24.5,35.5,23,37.5,18.5,39.5,15.5,43,12.5,44.5,10.5,51.2,11.8,51,9,48,5,44,1.5,41,-1.5,39.5,-5,39,-8,40.5,-11,40.5,-15,36,-19,35,-22.5,32.8,-25.8,32.5,-28.5,30,-31.5,27,-33.7,23,-34,20,-34.8,18.3,-34,17.5,-31,15,-27,14.5,-22.5,12,-17.5,13.5,-12,13,-8.5,12,-5,9,-1,9.5,3.5,8,4.5,5,6,1,6,-3,5,-7.5,4.4,-12,7.5,-14,10.5,-16.8,12.5,-17.5,14.7,-16.5,19,-16,22,-13,27.5,-9.8,30,-9.5,32,-6.5,34.3],
[113,-22,114,-26.5,115,-34,118,-35,123,-34,126,-32.5,131,-31.5,134,-32.7,136,-35,138,-34,139.5,-37,144,-38.5,147,-38,150,-37,152.5,-32,153.5,-28,153,-25,149,-21,146,-18.5,145.5,-15,143.5,-14,142.5,-10.8,141.5,-13,141,-17,139,-17.5,136,-15.3,136.7,-12,132,-11.5,130,-12.5,129,-15,126,-14,122.5,-17,121,-19.5,116,-20.7],
[-180,-90,-180,-69,-160,-72,-150,-76,-120,-74,-90,-72,-65,-66,-62,-70,-45,-77,-30,-76,0,-70,30,-69,60,-67,90,-66,120,-66,150,-69,170,-72,180,-70,180,-90],
[-5.5,50,1.5,51,1.7,52.8,-.5,54.5,-2,56,-2,57.6,-4,58.6,-6,58,-6,56,-5,54.8,-3.2,53.5,-4.5,52],
[-10,51.7,-6,52,-6,54.2,-8,55,-10,54],
[-24,65.5,-18,66.5,-14,66,-14,64.5,-18,63.5,-22,63.8],
[130.5,31,132,34,135,34.3,137,34.5,140,35,141,38,142,40.5,141,41.5,139.5,40,139.5,37,136,36.5,133,35.5,130.5,34.5],
[140,42,142,42.5,145,43.5,142,45.5,140,43.5],
[95.3,5.5,98,4,104,-1,106,-3,105.5,-5.8,102,-4,98.5,.5],
[109,1.5,111,2,114,4.5,117,7,119,5,118,1,116,-3.5,112,-3.5,110,-2],
[105.3,-6.5,108,-6.5,111,-6.5,114.5,-7.7,114,-8.7,108,-7.8,105.3,-6.9],
[119.5,-5,120.5,1,125,1.5,122,-1,123,-4,121,-4.5],
[131,-1,135,-3.3,138,-1.5,144,-3.5,147,-6,150,-10,146,-8.5,143,-9,141,-9,138,-8,137,-5,133,-4],
[120,18.5,122.3,18.3,122,14,124,13,121,13.5,120,16],
[122,7.5,126.5,9.5,126.5,6.5,124,6.3],
[49.3,-12,50.5,-15.5,49.5,-18,47.5,-24.5,45,-25.5,43.5,-22,44.3,-17,46,-15.7],
[172.8,-34.5,175,-36.5,178,-37.7,176,-39.7,175,-41.5,173.5,-39,174.5,-37.3],
[172.5,-40.5,174.3,-41.5,173,-43.5,170.5,-46,166.5,-46,168.5,-44.2,171,-42.8],
[-80,63.5,-68,62.5,-62,66.5,-70,70,-78,72.5,-90,73.5,-85,70,-78,68],
[-90,76.5,-75,78,-62,82.5,-80,83,-95,81],
[-85,22,-82,23.2,-77,21.5,-74,20,-77.5,19.8,-80,21.5],
[-74.5,18.5,-71,19.8,-68.5,18.5,-71,17.8],
[-59,47.5,-53,47,-53,49.5,-56,51.6,-59,48.5],
[79.8,9.7,81.8,7.5,81,6,80,6,79.7,8],
[120,23,121.5,25,122,24.5,120.8,22],
[144.7,-40.7,148.3,-40.9,148,-43.2,146,-43.5],
[51.5,71,56,75,68,77,60,74,55,71],
[11,78.5,20,80.5,27,79,17,77],
[142,46,143.5,49,143,54,142,53,141.8,49],
[12.4,38,15.6,38.3,15,36.7],
[8.2,41,9.7,41,9.5,39,8.4,39],
[108.7,19.5,111,20,110.5,18.2,108.7,18.5]
];
const ov=$('ov');let sayT=0,evs=[],evq=[],pAl=null,cn=null,sx2=null,sy2=null,nm=[],pn=[],fcs=[],dps=[],sams=[],trains=[],dz=null,dzo=null;
const fmt=n=>n>=1e6?(n/1e6).toFixed(2)+'M':n>=1e3?(n/1e3).toFixed(n>=1e5?0:n>=1e4?1:2)+'K':''+Math.round(n);
const BA=['Persian','Karen','Kushite','Gaulish','Slovak','Carib','Malay','Nawan','York','Ainu','Austrian','Roman','Viking','Mongol','Aztec','Inca','Zulu','Maori','Celtic','Hunnic','Tatar','Khmer','Berber','Basque','Thai'],BB=['Horde','Kingdom','Duchy','Host','State','Queendom','Dynasty','Empire','Clan','Realm'];
const botName=p=>BA[(p*7)%25]+' '+BB[(p*3)%10];
function raster(){const m=new Uint8Array(N);for(const pg of POLY){const n=pg.length/2,xs=[],ys=[];for(let k=0;k<n;k++){xs.push((pg[2*k]+180)/360*W);ys.push((84-pg[2*k+1])/156*H)}
for(let y=0;y<H;y++){const yc=y+.5,x=[];for(let k=0;k<n;k++){const k2=(k+1)%n,y1=ys[k],y2=ys[k2];if((y1<=yc&&y2>yc)||(y2<=yc&&y1>yc))x.push(xs[k]+(yc-y1)/(y2-y1)*(xs[k2]-xs[k]))}
x.sort((a,b)=>a-b);for(let q=0;q+1<x.length;q+=2)for(let X=Math.max(0,Math.ceil(x[q]-.5));X<Math.min(W,x[q+1]+.5);X++)m[y*W+X]=1}}return m}
function ic(c,t,x,y,s,col,a){c.save();c.translate(x,y);const r=s/2,u=r;c.lineWidth=Math.max(1,s/12);c.lineJoin='round';c.lineCap='round';
if(t==='ship'||t==='trade'||t==='navy'){c.fillStyle=col||'#fff';c.beginPath();c.moveTo(-r,0);c.lineTo(r,0);c.lineTo(r*.6,r*.6);c.lineTo(-r*.6,r*.6);c.closePath();c.fill();c.strokeStyle='#000';c.stroke();
c.fillStyle=t==='navy'?'#ddd':t==='trade'?'#ffd84a':'#fff';if(t==='navy'){c.fillRect(-r*.3,-r*.4,r*.6,r*.4);c.fillRect(r*.1,-r*.7,r*.7,r*.2)}else{c.beginPath();c.moveTo(0,-r*.9);c.lineTo(r*.5,0);c.lineTo(-r*.5,0);c.fill()}}
else if(t==='rk'){c.rotate(a===undefined?-Math.PI/4:a);c.fillStyle=col||'#cfd6e2';c.beginPath();c.moveTo(r,0);c.lineTo(r*.3,-r*.3);c.lineTo(-r*.8,-r*.3);c.lineTo(-r*.8,r*.3);c.lineTo(r*.3,r*.3);c.closePath();c.fill();c.strokeStyle='#223';c.stroke();c.fillStyle='#f5a623';c.fillRect(-r,-r*.15,r*.25,r*.3)}
else{c.beginPath();c.arc(0,0,r,0,7);c.fillStyle='#f1e3b5';c.fill();c.strokeStyle=col||'#223';c.lineWidth=Math.max(1.5,s/8);c.stroke();c.fillStyle=c.strokeStyle='#35405a';c.lineWidth=Math.max(1,s/14);
if(t==='city'){c.fillRect(-u*.6,-u*.05,u*.5,u*.65);c.fillRect(-u*.02,-u*.6,u*.6,u*1.25)}
else if(t==='fac'){c.fillRect(-u*.6,0,u*1.2,u*.55);c.fillRect(-u*.5,-u*.55,u*.25,u*.55);c.fillRect(-u*.1,-u*.3,u*.25,u*.3)}
else if(t==='port'){c.beginPath();c.moveTo(0,-u*.5);c.lineTo(0,u*.5);c.moveTo(-u*.35,-u*.2);c.lineTo(u*.35,-u*.2);c.moveTo(-u*.55,u*.1);c.arc(0,u*.1,u*.55,Math.PI,0,true);c.stroke();c.beginPath();c.arc(0,-u*.65,u*.12,0,7);c.stroke()}
else if(t==='def'){c.beginPath();c.moveTo(0,-u*.7);c.lineTo(u*.55,-u*.45);c.lineTo(u*.5,u*.15);c.lineTo(0,u*.7);c.lineTo(-u*.5,u*.15);c.lineTo(-u*.55,-u*.45);c.closePath();c.fill()}
else if(t==='silo'){c.beginPath();c.moveTo(0,-u*.7);c.lineTo(u*.22,-u*.2);c.lineTo(u*.22,u*.3);c.lineTo(-u*.22,u*.3);c.lineTo(-u*.22,-u*.2);c.closePath();c.fill();c.fillRect(-u*.5,u*.35,u,u*.25)}
else if(t==='sam'){c.fillRect(-u*.5,u*.25,u,u*.3);c.save();c.rotate(-.6);c.fillRect(-u*.12,-u*.6,u*.24,u*.9);c.restore();c.save();c.rotate(.25);c.fillRect(-u*.12,-u*.65,u*.24,u*.95);c.restore()}
else if(t==='navyb'){c.beginPath();c.moveTo(-u*.6,u*.1);c.lineTo(u*.6,u*.1);c.lineTo(u*.35,u*.5);c.lineTo(-u*.35,u*.5);c.closePath();c.fill();c.fillRect(-u*.2,-u*.25,u*.4,u*.35);c.fillRect(u*.05,-u*.5,u*.4,u*.12)}
else if(t==='atom'){for(let k=0;k<3;k++){const a0=-Math.PI/2+k*2.0944;c.beginPath();c.moveTo(0,0);c.arc(0,0,u*.7,a0-.52,a0+.52);c.closePath();c.fill()}c.fillStyle='#f1e3b5';c.beginPath();c.arc(0,0,u*.2,0,7);c.fill();c.fillStyle='#35405a';c.beginPath();c.arc(0,0,u*.1,0,7);c.fill()}
else if(t==='hyd'){c.beginPath();c.ellipse(0,-u*.25,u*.55,u*.35,0,0,7);c.fill();c.fillRect(-u*.12,-u*.1,u*.24,u*.6);c.fillRect(-u*.4,u*.45,u*.8,u*.12)}
else if(t==='mirv'){for(const dx of[-.45,0,.45]){c.beginPath();c.moveTo(dx*u,-u*.6);c.lineTo(dx*u+u*.15,-u*.1);c.lineTo(dx*u+u*.15,u*.5);c.lineTo(dx*u-u*.15,u*.5);c.lineTo(dx*u-u*.15,-u*.1);c.closePath();c.fill()}}}
c.restore()}
function drawOv(){if(!own||!pal)return;const dp=window.devicePixelRatio||1,w=vp.clientWidth,h=vp.clientHeight;if(ov.width!==Math.round(w*dp)||ov.height!==Math.round(h*dp)){ov.width=Math.round(w*dp);ov.height=Math.round(h*dp)}
const c=ov.getContext('2d');c.setTransform(dp,0,0,dp,0,0);c.clearRect(0,0,w,h);
const k=cv.clientWidth/W,ox=cv.offsetLeft-vp.scrollLeft,oy=cv.offsetTop-vp.scrollTop,X=x=>ox+(x+.5)*k,Y=y=>oy+(y+.5)*k,s=Math.max(10,Math.min(30,k*3.4)),on=(x,y)=>{const a=X(x),b=Y(y);return a>-30&&a<w+30&&b>-30&&b<h+30};
const col=o=>{const q=pal[o];return'rgb('+(q&255)+','+(q>>8&255)+','+(q>>16&255)+')'};
for(const f of fx){c.fillStyle='rgba(255,140,30,.55)';c.beginPath();c.arc(X(f.x),Y(f.y),f.r*k,0,7);c.fill()}
c.strokeStyle='rgba(60,45,30,.85)';c.setLineDash([4,3]);c.lineWidth=2;for(const f of fcs)if(f.tg&&own[f.i]>0&&own[f.tg]===own[f.i]){c.beginPath();c.moveTo(X(f.i%W),Y(f.i/W|0));c.lineTo(X(f.tg%W),Y(f.tg/W|0));c.stroke()}c.setLineDash([]);
for(const i of cityList)if(city[i]&&own[i]>0&&on(i%W,i/W|0))ic(c,'city',X(i%W),Y(i/W|0),s,col(own[i]));
for(const [t,l] of [['fac',fcs],['port',ports],['def',dps],['silo',silos],['sam',sams]])for(const q of l)if(own[q.i]>0&&on(q.i%W,q.i/W|0))ic(c,t,X(q.i%W),Y(q.i/W|0),s,col(own[q.i]));
for(const q of trains)if(on(q.x,q.y)){c.fillStyle=col(q.o);c.fillRect(X(q.x)-3,Y(q.y)-3,6,6)}
for(const q of ships)if(on(q.x,q.y))ic(c,'ship',X(q.x),Y(q.y),s*.8,col(q.o));
for(const q of trade)if(on(q.x,q.y))ic(c,'trade',X(q.x),Y(q.y),s*.6,col(q.o));
for(const q of navy)if(on(q.x,q.y))ic(c,'navy',X(q.x),Y(q.y),s*.9,col(q.o));
for(const q of missiles)if(on(q.x,q.y))ic(c,'rk',X(q.x),Y(q.y),s*(q.k==='h'?1.3:q.k==='m'?.7:1),q.k==='h'?'#e5484d':q.k==='m'?'#f5a623':'#cfd6e2',q.ty===undefined?undefined:Math.atan2(q.ty-q.y,q.tx-q.x));
c.textAlign='center';c.lineJoin='round';
for(let p=1;p<P;p++)if(alive[p]&&cn[p]>0){const cx=sx2[p]/cn[p],cy=sy2[p]/cn[p],f=Math.min(30,Math.sqrt(cn[p])*k*.6);if(f<7||!on(cx,cy))continue;const x=X(cx),y=Y(cy);c.lineWidth=f/5;c.strokeStyle='#06204a';c.fillStyle=p===me?'#ffe14d':'#f4efe6';c.font='700 '+f+'px system-ui,sans-serif';c.strokeText(nm[p],x,y);c.fillText(nm[p],x,y);const t=fmt(troops[p]);c.font='700 '+f*.9+'px system-ui,sans-serif';c.strokeText(t,x,y+f);c.fillText(t,x,y+f)}}
function renderEv(){const e=$('evl');e.replaceChildren();for(const m of evs.slice(-5)){const d=document.createElement('div');d.textContent=m;d.style.cssText='border-top:1px solid #2a3550;padding:3px 0;font-size:12px';e.append(d)}}
const addEv=m=>{evs.push(m);if(evs.length>8)evs.shift();renderEv()},ev=m=>{addEv(m);evq.push(m)};
function mb(a){return()=>{a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
let me=1,HN=1,peer=null,conns=[],role="",dirty=[],missiles=[],fx=[],cdead=[],silos=[],wild=null,wd=[],rng=Math.random,hostConn=null,np=0,st=0,sc=0;
function start(n,sd,hn){HN=hn||1;rng=sd?mb(sd):Math.random;dirty=[];sc=0;missiles=[];fx=[];cdead=[];silos=[];wd=[];
clearInterval(timer);nb=n;paused=false;$('pz').textContent='⏸';$('end').style.display='none';
const S=[[600,260],[1000,434],[1400,606]][$('sz').value];W=S[0];H=S[1];N=W*H;cv.width=W;cv.height=H;img=ctx.createImageData(W,H);u32=new Uint32Array(img.data.buffer);
const k=W/260,n1=layer(Math.round(8*k),Math.round(5*k)),n2=layer(Math.round(20*k),Math.round(12*k)),n3=layer(Math.round(48*k),Math.round(30*k)),land=[];own=new Int16Array(N);city=new Uint8Array(N);wild=new Uint8Array(N);cityList=[];elev=new Float32Array(N);ports=[];trade=[];navy=[];
const mk=raster();for(let y=0;y<H;y++)for(let x=0;x<W;x++){const i=y*W+x;elev[i]=.5*n1(x,y)+.3*n2(x,y)+.2*n3(x,y);if(mk[i]){own[i]=0;land.push(i)}else own[i]=-1}
landN=land.length;base=new Uint32Array(N);for(let i=0;i<N;i++)base[i]=tcol(i);P=n+HN+1;nm=[];for(let p=1;p<P;p++)nm[p]=p<=HN?(pn[p-1]||'Spieler '+p):botName(p);cn=new Float64Array(P);sx2=new Float64Array(P);sy2=new Float64Array(P);fcs=[];dps=[];sams=[];trains=[];dz=new Uint8Array(N);dzo=new Int16Array(N);terr=new Int32Array(P);troops=new Float64Array(P);alive=new Uint8Array(P);att=new Map();tk=0;gold=new Float64Array(P);cities=new Int32Array(P);coast=new Int32Array(P).fill(-1);samp=new Int32Array(P).fill(-1);ships=[];
pal=new Uint32Array(P);pal[0]=rgb(58,63,74);for(let p=1;p<P;p++){const c=col(p);pal[p]=rgb(c[0],c[1],c[2])}
let md=Math.sqrt(landN/P)*.9;const sx=[],sy=[];
for(let p=1;p<P;p++){let t=0,c,cx,cy;
for(;;){c=land[rng()*land.length|0];cx=c%W;cy=c/W|0;let ok=true;
for(let k=0;k<sx.length;k++){if(((sx[k]-cx)**2+(sy[k]-cy)**2)<md*md){ok=false;break}}
if(ok||++t>300)break;if(t%60==0)md*=.8}
sx.push(cx);sy.push(cy);
for(let dy=-1;dy<=1;dy++)for(let dx=-1;dx<=1;dx++){const x=cx+dx,y=cy+dy;if(x<0||y<0||x>=W||y>=H)continue;const i=y*W+x;if(own[i]===0){own[i]=p;terr[p]++}}
if(terr[p]>0){alive[p]=1;troops[p]=60;gold[p]=100}}
$('menu').style.display='none';$('game').style.display='flex';
pAl=Uint8Array.from(alive);evs=[];evq=[];renderEv();draw();hud();if(role!=="c")setTimer()}
function setTimer(){clearInterval(timer);if(role==="c")return;timer=setInterval(tick,100/speed)}
function conq(j,o,t,def){own[j]=o;dirty.push(j,o);terr[o]++;if(t){terr[t]--;troops[t]=Math.max(0,troops[t]-def*.2)}if(city[j]){cities[o]++;if(t)cities[t]--}}
function cc(p){return 150+60*cities[p]}
const R=()=>Math.round(20*Math.sqrt(W/260)),ZR=()=>Math.round(10*Math.sqrt(W/260));
function zone(i,v,o){const r=ZR(),x0=i%W,y0=i/W|0;for(let y=Math.max(0,y0-r);y<=Math.min(H-1,y0+r);y++)for(let x=Math.max(0,x0-r);x<=Math.min(W-1,x0+r);x++)if((x-x0)**2+(y-y0)**2<=r*r){const j=y*W+x;if(own[j]>=0){dz[j]=v;dzo[j]=o}}}
function trn(){for(const f of fcs){const o=own[f.i];if(o<1||++f.t<100)continue;f.t=0;if(trains.length>80)continue;let b=-1,bd=1e12;const x=f.i%W,y=f.i/W|0;
for(const j of cityList)if(city[j]&&own[j]===o){const d=(j%W-x)**2+((j/W|0)-y)**2;if(d>9&&d<bd){bd=d;b=j}}
for(const q of ports)if(own[q.i]===o){const d=(q.i%W-x)**2+((q.i/W|0)-y)**2;if(d>9&&d<bd){bd=d;b=q.i}}
if(b<0)continue;f.tg=b;trains.push({o,x,y,t:b,v:Math.round(8+Math.sqrt(bd)*.4)})}
for(let k=trains.length;k--;){const s=trains[k],tx=s.t%W,ty=s.t/W|0,d=Math.hypot(tx-s.x,ty-s.y);if(own[s.t]!==s.o){trains.splice(k,1);continue}if(d>2){s.x+=(tx-s.x)/d*2;s.y+=(ty-s.y)/d*2}else{trains.splice(k,1);gold[s.o]+=s.v}}}
function tcol(i){const e=elev[i],sh=i>W+1?Math.max(-.12,Math.min(.12,(e-elev[i-W-1])*3)):0,lat=Math.abs(84-(i/W|0)/H*156);let r,g,b;const w=own[i]<0;
if(w){r=13+e*20;g=38+e*40;b=88+e*40}else if(lat>66||e>.76){r=g=b=228}else if(e>.68){r=128;g=124;b=112}else{const dr=Math.max(0,1-Math.abs(lat-25)/13)+(e-.5)*1.4,d=Math.max(0,Math.min(1,dr));r=112+d*55;g=134+d*5-(e-.5)*40;b=62+d*35}
const f=1+sh*(w?.3:1.2);return rgb(Math.min(255,r*f)|0,Math.min(255,g*f)|0,Math.min(255,b*f)|0)}
function adjTo(p,t){for(let i=0;i<N;i++)if(own[i]===p){const x=i%W;if(x>0&&own[i-1]===t||x<W-1&&own[i+1]===t||i>=W&&own[i-W]===t||i<N-W&&own[i+W]===t)return true}return false}
function say(t){const m=$('msg');m.textContent=t;m.style.display='block';clearTimeout(sayT);sayT=setTimeout(()=>m.style.display='none',2500)}
function act(p,m,i,r){if(!alive||!alive[p])return;const sy=q=>{if(p===me)say(q)},t=own[i];
if(m==='city'){if(t===p&&!city[i]&&gold[p]>=cc(p))build(i,p);return}
if(m==='port'){if(!(t===p&&gold[p]>=120&&port(i,p)))sy('Hafen: eigenes Küstenfeld, 120 Gold');return}
if(m==='navy'){if(t!==-1)return sy('Tippe auf Wasser');const pt=ports.find(q=>own[q.i]===p);if(!pt)return sy('Du brauchst einen Hafen');if(gold[p]<150)return sy('Zu wenig Gold (150)');if(navy.filter(s=>s.o===p).length>=5)return sy('Maximal 5 Kriegsschiffe');gold[p]-=150;navy.push({o:p,x:pt.w%W,y:pt.w/W|0,g:i,hp:100});return}
if(m==='def'){if(t!==p||dps.some(q=>q.i===i)||gold[p]<300)sy('Verteidigungsposten: eigenes Feld, 300 Gold');else{gold[p]-=300;dps.push({i});zone(i,1,p)}return}
if(m==='sam'){if(t!==p||sams.some(q=>q.i===i)||gold[p]<800)sy('SAM: eigenes Feld, 800 Gold');else{gold[p]-=800;sams.push({i})}return}
if(m==='fac'){if(t!==p||gold[p]<400)sy('Fabrik: eigenes Feld, 400 Gold');else{gold[p]-=400;fcs.push({i,t:0,tg:0})}return}
if(m==='silo'){if(t!==p||silos.some(q=>q.i===i)||gold[p]<600)sy('Silo: eigenes Feld, 600 Gold');else{gold[p]-=600;silos.push({i})}return}
if(m==='atom'||m==='hyd'||m==='mirv'){const big=m==='hyd',mv=m==='mirv',cost=mv?12000:big?5000:1500;if(t===p)return sy('Nicht auf eigenes Land');if(gold[p]<cost)return sy('Zu wenig Gold ('+cost+')');const x=i%W,y=i/W|0;let b=-1,bd=1e12;for(const q of silos)if(own[q.i]===p){const d=((q.i%W)-x)**2+((q.i/W|0)-y)**2;if(d<bd){bd=d;b=q.i}}if(b<0)return sy('Du brauchst ein Raketensilo');gold[p]-=cost;const sc=Math.sqrt(W/260);if(mv){for(let q=0;q<6;q++){const an=q*Math.PI/3,rd=q?14*sc:0;missiles.push({o:p,x:b%W,y:b/W|0,tx:Math.max(0,Math.min(W-1,Math.round(x+Math.cos(an)*rd))),ty:Math.max(0,Math.min(H-1,Math.round(y+Math.sin(an)*rd))),r:Math.round(6*sc),k:'m'})}}else missiles.push({o:p,x:b%W,y:b/W|0,tx:x,ty:y,r:Math.round((big?12:5)*sc),k:big?'h':'a'});
ev(nm[p]+' startet '+(mv?'eine MIRV':big?'eine Wasserstoffbombe':'eine Atombombe')+' auf '+(t>0?nm[t]:'Wildnis'));return}
if(t<0||t===p)return;if(adjTo(p,t)){commit(p,t,r);return}
const x=i%W,y=i/W|0,c=[];for(let q=0;q<N;q++)if(own[q]===p){const qx=q%W,qy=q/W|0;if(qx>0&&own[q-1]===-1||qx<W-1&&own[q+1]===-1||qy>0&&own[q-W]===-1||qy<H-1&&own[q+W]===-1)c.push([(qx-x)**2+(qy-y)**2,q])}
c.sort((a,b)=>a[0]-b[0]);for(const [,q] of c.slice(0,60))if(sail(p,q,i,r)){sy('Schiff unterwegs');return}sy('Kein Seeweg oder schon 3 Schiffe unterwegs')}
function boom(m){const x0=Math.round(m.tx),y0=Math.round(m.ty),r=m.r;fx.push({x:x0,y:y0,r,t:4});
for(let y=Math.max(0,y0-r);y<=Math.min(H-1,y0+r);y++)for(let x=Math.max(0,x0-r);x<=Math.min(W-1,x0+r);x++){if((x-x0)**2+(y-y0)**2>r*r)continue;const j=y*W+x,t=own[j];if(t<1||t===m.o)continue;own[j]=0;dirty.push(j,0);wild[j]=1;wd.push(j);terr[t]--;troops[t]=Math.max(0,troops[t]-troops[t]/Math.max(1,terr[t]+1)*1.5);if(city[j]){city[j]=0;cities[t]--;cdead.push(j)}}
const inR=s=>s.o!==m.o&&(s.x-x0)**2+(s.y-y0)**2<=r*r;ships=ships.filter(s=>!inR(s));trade=trade.filter(s=>!inR(s));navy=navy.filter(s=>!inR(s));ports=ports.filter(q=>own[q.i]>0);silos=silos.filter(q=>own[q.i]>0);fcs=fcs.filter(q=>own[q.i]>0);sams=sams.filter(q=>own[q.i]>0);dps=dps.filter(q=>{if(own[q.i]>0)return true;zone(q.i,0,0);return false});
for(let p=1;p<P;p++)if(alive[p]&&terr[p]<=0){alive[p]=0;troops[p]=0}}
function mis(){for(let k=missiles.length;k--;){const m=missiles[k],dx=m.tx-m.x,dy=m.ty-m.y,d=Math.hypot(dx,dy);if(sams.some(q=>{const o=own[q.i];return o>0&&o!==m.o&&Math.hypot(q.i%W-m.x,(q.i/W|0)-m.y)<R()&&Math.random()<.1})){missiles.splice(k,1);fx.push({x:Math.round(m.x),y:Math.round(m.y),r:2,t:3});ev('Eine Rakete wurde abgefangen');continue}if(d>5){m.x+=dx/d*5;m.y+=dy/d*5}else{missiles.splice(k,1);boom(m)}}for(let k=fx.length;k--;)if(--fx[k].t<=0)fx.splice(k,1)}
function snap(){if(role!=='h'||!conns.length)return;const m={t:'s',d:dirty,T:Array.from(terr),R:Array.from(troops,v=>Math.round(v)),G:Array.from(gold,v=>Math.round(v)),A:Array.from(alive),C:Array.from(cities),L:cityList.slice(sc),Pt:ports.map(q=>[q.i,q.w]),S:ships.map(q=>[q.o,q.x|0,q.y|0]),Tr:trade.map(q=>[q.o,q.x|0,q.y|0]),Nv:navy.map(q=>[q.o,q.x|0,q.y|0]),Mi:missiles.map(q=>[q.o,q.x|0,q.y|0,q.k]),F:fx.map(q=>[q.x,q.y,q.r,q.t]),Cd:cdead,Wd:wd,Sl:silos.map(q=>q.i),Fc:fcs.map(q=>[q.i,q.tg]),Dp:dps.map(q=>q.i),Sm:sams.map(q=>q.i),Tn:trains.map(q=>[q.o,q.x|0,q.y|0]),K:tk,E:evq};sc=cityList.length;dirty=[];cdead=[];wd=[];evq=[];conns.forEach(c=>c.send(m))}
const lm=m=>$('ls').textContent=m,noP=()=>typeof Peer==='undefined'&&(lm('Mehrspieler-Bibliothek nicht geladen.'),true),pe=e=>lm('Fehler: '+e.type+' (Mehrspieler geht nur auf der GitHub-Seite)');
function hostLobby(){if(noP()||role)return;const id=Math.random().toString(36).slice(2,7);role='h';peer=new Peer('evl'+id);
peer.on('open',()=>{lm('Lobby-Code: '+id+'  Verbunden: 0');$('go').textContent='Spiel für alle starten'});
peer.on('connection',c=>{c.on('open',()=>{if(st){c.close();return}c.p=++np+1;conns.push(c);lm('Lobby-Code: '+id+'  Verbunden: '+conns.length)});c.on('data',d=>{if(d.t==='a')act(c.p,d.m,d.i,d.r);else if(d.t==='n')c.nm=String(d.n).slice(0,14)});c.on('close',()=>{conns=conns.filter(x=>x!==c)})});peer.on('error',pe)}
function joinLobby(){const code=$('jc').value.trim().toLowerCase();if(!code||noP()||role)return;role='c';peer=new Peer();
peer.on('open',()=>{hostConn=peer.connect('evl'+code,{reliable:true});hostConn.on('open',()=>{lm('Verbunden. Warte, bis der Host startet …');hostConn.send({t:'n',n:$('pname').value.trim().slice(0,14)||'Spieler'})});hostConn.on('data',onC);hostConn.on('close',()=>lm('Verbindung getrennt'))});peer.on('error',pe)}
function onC(d){if(d.t==='i'){me=d.p;pn=d.pn;$('sz').value=d.sz;start(d.n,d.sd,d.hn)}
else if(d.t==='s'&&own){for(let q=0;q<d.d.length;q+=2)own[d.d[q]]=d.d[q+1];terr.set(d.T);troops.set(d.R);gold.set(d.G);alive.set(d.A);cities.set(d.C);for(const i of d.L)if(!city[i]){city[i]=1;cityList.push(i)}
ports=d.Pt.map(q=>({i:q[0],w:q[1]}));ships=d.S.map(q=>({o:q[0],x:q[1],y:q[2]}));trade=d.Tr.map(q=>({o:q[0],x:q[1],y:q[2]}));navy=d.Nv.map(q=>({o:q[0],x:q[1],y:q[2]}));missiles=d.Mi.map(q=>({o:q[0],x:q[1],y:q[2],k:q[3]}));fx=d.F.map(q=>({x:q[0],y:q[1],r:q[2],t:q[3]}));for(const i of d.Cd)city[i]=0;for(const j of d.Wd)wild[j]=1;silos=d.Sl.map(i=>({i}));fcs=d.Fc.map(q=>({i:q[0],tg:q[1]}));dps=d.Dp.map(i=>({i}));sams=d.Sm.map(i=>({i}));trains=d.Tn.map(q=>({o:q[0],x:q[1],y:q[2]}));tk=d.K;for(const e of d.E)addEv(e);draw();hud()}
else if(d.t==='end')finish(d.w===me?'Gewonnen!':'Verloren')}
function build(i,p){gold[p]-=cc(p);city[i]=1;cityList.push(i);cities[p]++}
function pathOK(a,b){const ax=a%W,ay=a/W|0,bx=b%W,by=b/W|0,n=Math.ceil(Math.hypot(bx-ax,by-ay));if(n<4||n>160)return false;for(let k=2;k<n-1;k++){const x=Math.round(ax+(bx-ax)*k/n),y=Math.round(ay+(by-ay)*k/n);if(own[y*W+x]!==-1)return false}return true}
function route(a,b,o){const ax=a%W,ay=a/W|0,bx=b%W,by=b/W|0,n=Math.ceil(Math.hypot(bx-ax,by-ay));if(n<3||n>450)return-1;let sea=false;for(let k=1;k<=n;k++){const i=Math.round(ay+(by-ay)*k/n)*W+Math.round(ax+(bx-ax)*k/n),c=own[i];if(c===-1)sea=true;else if(sea)return c===o?-1:i;else if(k>5)return-1}return-1}
function sail(o,src,tgt,r){if(ships.filter(s=>s.o===o).length>=3)return false;const l=route(src,tgt,o);if(l<0)return false;const a=troops[o]*r;if(a<5)return false;troops[o]-=a;ships.push({o,x:src%W,y:src/W|0,t:l,a});return true}
function wok(a,b){const ax=a%W,ay=a/W|0,bx=b%W,by=b/W|0,n=Math.ceil(Math.hypot(bx-ax,by-ay));if(n>450)return false;for(let k=1;k<n;k++)if(own[Math.round(ay+(by-ay)*k/n)*W+Math.round(ax+(bx-ax)*k/n)]!==-1)return false;return true}
function wat(i){const x=i%W;for(const j of[i-1,i+1,i-W,i+W])if(j>=0&&j<N&&own[j]===-1&&Math.abs(j%W-x)<2)return j;return-1}
function port(i,p){const w=wat(i);if(w<0||ports.some(q=>q.i===i))return false;gold[p]-=120;ports.push({i,w,t:Math.random()*80|0});return true}
function trades(){for(const p of ports){const o=own[p.i];if(o<1||++p.t<80)continue;p.t=0;if(trade.length>50)continue;const q=ports[Math.random()*ports.length|0],oq=own[q.i];if(oq<1||oq===o||!wok(p.w,q.w))continue;trade.push({o,x:p.w%W,y:p.w/W|0,t:q.w,to:q})}
for(let k=trade.length;k--;){const s=trade[k],tx=s.t%W,ty=s.t/W|0,d=Math.hypot(tx-s.x,ty-s.y);let hit=false;for(const w of navy)if(w.o!==s.o&&Math.hypot(w.x-s.x,w.y-s.y)<6){const pt=ports.find(q=>own[q.i]===w.o&&wok(Math.round(s.y)*W+Math.round(s.x),q.w));if(pt){ev(nm[w.o]+' kapert ein Handelsschiff von '+nm[s.o]);s.o=w.o;s.t=pt.w;s.to=pt}else{hit=true;gold[w.o]+=8}break}
if(hit){trade.splice(k,1);continue}
if(d>1.5){s.x+=(tx-s.x)/d*1.5;s.y+=(ty-s.y)/d*1.5}else{trade.splice(k,1);const oq=own[s.to.i];gold[s.o]+=15;if(oq>0&&oq!==s.o)gold[oq]+=15}}
for(const w of navy){for(const v of navy)if(v.o!==w.o&&Math.hypot(v.x-w.x,v.y-w.y)<5)v.hp-=2;for(let k=ships.length;k--;){const s=ships[k];if(s.o!==w.o&&Math.hypot(s.x-w.x,s.y-w.y)<6)ships.splice(k,1)}
if(!w.g){let bd=14,b=null;for(const s of [...trade,...navy,...ships])if(s.o!==w.o){const d=Math.hypot(s.x-w.x,s.y-w.y);if(d<bd){bd=d;b=s}}w.c=b?Math.round(b.y)*W+Math.round(b.x):0}}
for(const w of navy){const g=w.g||w.c;if(!g)continue;const dx=g%W-w.x,dy=(g/W|0)-w.y,d=Math.hypot(dx,dy);if(d>1){const x=w.x+dx/d,y=w.y+dy/d;if(own[Math.round(y)*W+Math.round(x)]===-1){w.x=x;w.y=y}else w.g=0}else w.g=0}for(let k=navy.length;k--;)if(navy[k].hp<=0)navy.splice(k,1)}
function land(s){const o=s.o,j=s.t,t=own[j];if(t<0||t===o||!alive[o]){if(alive[o])troops[o]+=s.a;return}
if(t>0)ev(nm[o]+' landet bei '+nm[t]);const def=t?troops[t]/Math.max(1,terr[t]):0,cost=t?1+def*.35:1,x=j%W,y=j/W|0;let a=s.a;
for(let dy=-1;dy<=1;dy++)for(let dx=-1;dx<=1;dx++){const X=x+dx,Y=y+dy;if(X<0||Y<0||X>=W||Y>=H)continue;const q=Y*W+X;if(own[q]===t&&a>=cost){conq(q,o,t,def);a-=cost}}
if(t&&terr[t]<=0){alive[t]=0;troops[t]=0}
if(own[j]===o)att.set(o*1024+t,(att.get(o*1024+t)||0)+a);else troops[o]+=a}
function commit(o,t,r){const a=troops[o]*r;if(a<2)return;troops[o]-=a;const k=o*1024+t;att.set(k,(att.get(k)||0)+a)}
function tick(){
tk++;const dec=tk%10===0,cands=new Map(),adj=dec?Array.from({length:P},()=>new Set()):null;
for(let y=0;y<H;y++)for(let x=0;x<W;x++){const i=y*W+x,o=own[i];if(o<1)continue;if(dec&&Math.random()<.02)samp[o]=i;
for(let d=0;d<4;d++){let j;
if(d===0){if(x===0)continue;j=i-1}else if(d===1){if(x===W-1)continue;j=i+1}else if(d===2){if(y===0)continue;j=i-W}else{if(y===H-1)continue;j=i+W}
const t=own[j];if(t<0){if(dec&&Math.random()<.01)coast[o]=i;continue}if(t===o)continue;
if(dec)adj[o].add(t);
const k=o*1024+t;if(att.has(k)){let a=cands.get(k);if(!a)cands.set(k,a=[]);a.push(j)}}}
for(const [k,pool] of att){const o=k>>10,t=k&1023,a=cands.get(k);
if(!a||!alive[o]||pool<1){if(alive[o])troops[o]+=pool;att.delete(k);continue}
const def=t?troops[t]/Math.max(1,terr[t]):0,cost=t?1+def*.35:1;
let n=Math.min(a.length,Math.floor(pool/cost),Math.ceil(Math.sqrt(terr[o])*.6+1)),got=0,ex=0;
while(n-->0&&a.length){const r=Math.random()*a.length|0,j=a[r];a[r]=a[a.length-1];a.pop();
if(own[j]!==t)continue;conq(j,o,t,def);got++;if(dz[j]&&dzo[j]===t)ex+=cost*1.5}

att.set(k,Math.max(0,pool-got*cost-ex));
if(t&&terr[t]<=0){alive[t]=0;troops[t]=0}}
for(let k=ships.length;k--;){const s=ships[k],tx=s.t%W,ty=s.t/W|0,d=Math.hypot(tx-s.x,ty-s.y);if(d>.6){s.x+=(tx-s.x)/d*.5;s.y+=(ty-s.y)/d*.5}else{ships.splice(k,1);land(s)}}
for(let p=1;p<P;p++){if(!alive[p])continue;const cap=terr[p]*25+cities[p]*600;gold[p]+=terr[p]*.0015+cities[p]*.1;
troops[p]=Math.min(cap,troops[p]+Math.max(0,terr[p]*.03*(1-troops[p]/cap)+.05))}
if(dec)for(let p=HN+1;p<P;p++){
if(!alive[p])continue;if(gold[p]>=120&&coast[p]>=0&&own[coast[p]]===p&&Math.random()<.3&&!ports.some(q=>own[q.i]===p))port(coast[p],p);{const pt=ports.find(q=>own[q.i]===p);if(pt&&gold[p]>=150&&Math.random()<.2&&navy.filter(s=>s.o===p).length<2){gold[p]-=150;navy.push({o:p,x:pt.w%W,y:pt.w/W|0,hp:100})}}if(gold[p]>=cc(p)&&samp[p]>=0&&own[samp[p]]===p&&!city[samp[p]]&&Math.random()<.5)build(samp[p],p);if(Math.random()<.35||troops[p]<Math.max(25,terr[p]*6))continue;if(Math.random()<.12&&coast[p]>=0){const j=Math.random()*N|0;if(own[j]>=0&&own[j]!==p&&sail(p,coast[p],j,.3+Math.random()*.3))continue}
const ts=[...adj[p]];if(!ts.length)continue;let t;
if(ts.includes(0)&&Math.random()<.7)t=0;
else{const e=ts.filter(x=>x>0&&alive[x]).sort((a,b)=>troops[a]/terr[a]-troops[b]/terr[b]);t=e.length?e[Math.random()<.7?0:e.length*Math.random()|0]:ts[0]}
if(t>0&&troops[t]/terr[t]>troops[p]/terr[p]*1.3&&Math.random()<.7)continue;
commit(p,t,.25+Math.random()*.35)}
for(let p=1;p<P;p++){if(pAl[p]&&!alive[p])ev(nm[p]+' wurde besiegt');pAl[p]=alive[p]}trades();mis();trn();draw();if(tk%3===0){hud();snap()}
let c=0;for(let p=1;p<P;p++)c+=alive[p];
let wn=0;for(let p=1;p<P;p++)if(alive[p]&&(c===1||terr[p]>=landN*.7))wn=p;if(wn){conns.forEach(x=>x.send({t:'end',w:wn}));finish(wn===me?'Gewonnen!':'Verloren')}else if(!alive[me]&&HN===1)finish('Verloren')}
function draw(){cn.fill(0);sx2.fill(0);sy2.fill(0);
for(let y=0,i=0;y<H;y++)for(let x=0;x<W;x++,i++){const o=own[i],t=wild[i]?0xff3f9b3f:base[i];if(o<1){u32[i]=t;continue}cn[o]++;sx2[o]+=x;sy2[o]+=y;const c=pal[o];
let r=((t&255)*2+(c&255)*3)/5|0,g=((t>>8&255)*2+(c>>8&255)*3)/5|0,b=((t>>16&255)*2+(c>>16&255)*3)/5|0;
if(x<W-1&&own[i+1]!==o&&own[i+1]>=0||y<H-1&&own[i+W]!==o&&own[i+W]>=0||x>0&&own[i-1]!==o&&own[i-1]>=0||y>0&&own[i-W]!==o&&own[i-W]>=0){if(o===me){r=g=b=255}else{r=Math.min(255,(c&255)+70);g=Math.min(255,(c>>8&255)+70);b=Math.min(255,(c>>16&255)+70)}}
u32[i]=rgb(r,g,b)}
ctx.putImageData(img,0,0);drawOv()}
function hud(){const l=[];for(let p=1;p<P;p++)if(alive[p])l.push(p);l.sort((a,b)=>terr[b]-terr[a]);
const cap=terr[me]*25+cities[me]*600,rate=(terr[me]*.03*(1-troops[me]/Math.max(1,cap))+.05)*10;
$('hG').textContent=fmt(gold[me]);$('tt').textContent=fmt(troops[me])+' / '+fmt(cap)+' (+'+fmt(rate)+')';$('tf').style.width=Math.min(100,troops[me]/Math.max(1,cap)*100)+'%';
let sa=0,hit=false;for(const [k,v] of att){if(k>>10===me)sa+=v;if((k&1023)===me&&v>1)hit=true}
$('sA').textContent=fmt(sa);$('vig').classList.toggle('hit',hit);$('tm').textContent=(tk/600|0)+'m '+((tk/10|0)%60)+'s';
const cs={city:cc(me),fac:400,port:120,def:300,silo:600,sam:800,navy:150,atom:1500,hyd:5000,mirv:12000};for(const k in cs)$('c_'+k).textContent=fmt(cs[k]);
$('hd').style.left='calc('+(($('r').value-10)/90*100)+'% - 3px)';
const bd=$('board');bd.replaceChildren();for(const p of l.slice(0,5)){const d=document.createElement('div'),i=document.createElement('i'),q=pal[p];i.style.cssText='display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:6px;background:rgb('+(q&255)+','+(q>>8&255)+','+(q>>16&255)+')';d.append(i,nm[p]+(p===me?' (Du)':'')+'  '+(terr[p]/landN*100).toFixed(1)+'%');bd.append(d)}
if(!alive[me]&&HN>1)say('Du wurdest besiegt - du kannst noch zuschauen')}
function finish(m){clearInterval(timer);hud();$('et').textContent=m;$('end').style.display='flex'}
cv.addEventListener('click',e=>{if(paused||!alive||!alive[me])return;const r=cv.getBoundingClientRect(),x=Math.floor((e.clientX-r.left)/r.width*W),y=Math.floor((e.clientY-r.top)/r.height*H);if(x<0||y<0||x>=W||y>=H)return;const i=y*W+x,q=$('r').value/100;if(role==='c')hostConn.send({t:'a',m:mode,i,r:q});else act(me,mode,i,q)});
document.querySelectorAll('#bld button').forEach(b=>{const t=b.dataset.m;ic(b.querySelector('canvas').getContext('2d'),t==='navy'?'navyb':t,20,20,30,'#e8d9a8');b.onclick=()=>{mode=mode===t?'atk':t;document.querySelectorAll('#bld button').forEach(x=>x.classList.toggle('on',x.dataset.m===mode))}});
let zm=1;const vp=$('vp'),zz=f=>{const cx=(vp.scrollLeft+vp.clientWidth/2)/cv.clientWidth,cy=(vp.scrollTop+vp.clientHeight/2)/cv.clientHeight;zm=Math.max(1,Math.min(12,zm*f));cv.style.width=zm*100+'%';vp.scrollLeft=cx*cv.clientWidth-vp.clientWidth/2;vp.scrollTop=cy*cv.clientHeight-vp.clientHeight/2;drawOv()};vp.addEventListener('scroll',()=>drawOv());addEventListener('resize',()=>drawOv());
{let d0=0,z0=1;const di=e=>Math.hypot(e.touches[0].clientX-e.touches[1].clientX,e.touches[0].clientY-e.touches[1].clientY);
vp.addEventListener('touchstart',e=>{if(e.touches.length===2){d0=di(e);z0=zm}},{passive:true});
vp.addEventListener('touchmove',e=>{if(e.touches.length===2&&d0)zz(z0*di(e)/d0/zm)},{passive:true});
vp.addEventListener('touchend',()=>{d0=0});
vp.addEventListener('wheel',e=>{e.preventDefault();zz(e.deltaY<0?1.15:1/1.15)},{passive:false})}$('zi').onclick=()=>zz(1.5);$('zo').onclick=()=>zz(1/1.5);
$('n').oninput=e=>$('nv').textContent=e.target.value;
$('r').oninput=e=>{$('rv').textContent=e.target.value;$('hd').style.left='calc('+((e.target.value-10)/90*100)+'% - 3px)'};
$('hl').onclick=hostLobby;$('jl').onclick=joinLobby;
$('go').onclick=()=>{const n=+$('n').value,mine=$('pname').value.trim().slice(0,14)||'Spieler';if(role==='h'){st=1;const sd=Math.random()*1e9|0,hn=conns.length+1;me=1;pn=[mine,...conns.map(c=>c.nm||'Spieler')];conns.forEach(c=>c.send({t:'i',sd,n,sz:$('sz').value,hn,p:c.p,pn}));start(n,sd,hn)}else if(role==='c')lm('Nur der Host startet das Spiel.');else{me=1;pn=[mine];start(n)}};
$('ea').onclick=()=>role?location.reload():start(nb);
$('mn').onclick=()=>{if(role){location.reload();return}clearInterval(timer);$('game').style.display='none';$('menu').style.display='block';$('end').style.display='none'};
$('pz').onclick=()=>{if(role)return;paused=!paused;$('pz').textContent=paused?'▶':'⏸';if(paused)clearInterval(timer);else setTimer()};
$('sp').onclick=()=>{speed=speed===1?2:speed===2?4:1;$('sp').textContent=speed+'x';if(!paused&&timer)setTimer()};
</script></body></html>
