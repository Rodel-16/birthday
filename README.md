<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>Birthday Surprise 💖</title>
<link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Nunito:wght@400;700;900&family=Dancing+Script:wght@600;700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0;}
html,body{min-height:100%;background:#0d0020;}
body{
  min-height:100vh;
  background:
    radial-gradient(ellipse at 20% 20%,rgba(180,50,255,0.35) 0%,transparent 55%),
    radial-gradient(ellipse at 80% 80%,rgba(255,60,160,0.3) 0%,transparent 55%),
    radial-gradient(ellipse at 50% 50%,rgba(30,20,100,0.8) 0%,transparent 80%),
    #0d0020;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  padding:32px 16px 48px;font-family:'Nunito',sans-serif;
  overflow-x:hidden;position:relative;
}

.stars{position:fixed;inset:0;pointer-events:none;z-index:0;}
.star{position:absolute;border-radius:50%;background:white;animation:tw var(--d) ease-in-out infinite;animation-delay:var(--dl);}
@keyframes tw{0%,100%{opacity:.1;transform:scale(1)}50%{opacity:1;transform:scale(1.8)}}
.shooting-star{position:absolute;height:2px;border-radius:2px;background:linear-gradient(90deg,white,transparent);animation:shoot var(--sd) linear infinite;animation-delay:var(--sdl);opacity:0;}
@keyframes shoot{0%{transform:translateX(-80px) translateY(0) rotate(-25deg);opacity:0}10%{opacity:1}100%{transform:translateX(500px) translateY(150px) rotate(-25deg);opacity:0}}

.hearts-bg{position:fixed;inset:0;pointer-events:none;z-index:0;overflow:hidden;}
.fh{position:absolute;bottom:-30px;font-size:var(--fs);animation:floatH var(--fd) ease-in-out infinite;animation-delay:var(--fdelay);opacity:0;}
@keyframes floatH{0%{transform:translateY(0) rotate(-10deg);opacity:0}10%{opacity:.8}90%{opacity:.5}100%{transform:translateY(-110vh) rotate(20deg);opacity:0}}

@keyframes shimmer{0%{background-position:0%}100%{background-position:300%}}
@keyframes shimmer2{0%{background-position:0%}50%{background-position:150%}100%{background-position:300%}}

#envelope-scene{position:relative;z-index:10;display:flex;flex-direction:column;align-items:center;gap:20px;width:100%;max-width:360px;}

.title-glow{
  font-family:'Pacifico',cursive;font-size:28px;
  background:linear-gradient(90deg,#ff6ec7,#ffe94d,#c876ff,#5ec8ff,#ff6ec7);
  background-size:300%;-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  animation:shimmer 3s linear infinite;text-align:center;
  filter:drop-shadow(0 0 14px rgba(255,110,199,0.7));
}
.subtitle-glow{font-family:'Dancing Script',cursive;font-size:17px;color:rgba(255,200,255,0.85);text-align:center;margin-top:5px;text-shadow:0 0 12px rgba(200,118,255,0.7);}

.env-outer{
  position:relative;padding:3px;border-radius:16px;
  background:linear-gradient(135deg,#ff6ec7,#c876ff,#5ec8ff,#ff6ec7);
  background-size:300%;animation:shimmer2 3s linear infinite;
  box-shadow:0 0 40px rgba(200,118,255,0.6),0 0 80px rgba(255,110,199,0.25);
}
.env-wrap{cursor:pointer;user-select:none;-webkit-tap-highlight-color:transparent;border-radius:13px;overflow:hidden;}
.env-body{
  width:280px;height:182px;
  background:linear-gradient(150deg,#5a0d8a 0%,#2a0650 60%,#1a0a50 100%);
  border-radius:13px;position:relative;transition:transform .15s;
}
.env-wrap:active .env-body{transform:scale(0.97);}
.env-shine{position:absolute;inset:0;border-radius:13px;background:linear-gradient(135deg,rgba(255,255,255,0.12) 0%,transparent 50%,rgba(255,255,255,0.04) 100%);pointer-events:none;z-index:5;}
.env-flap{
  position:absolute;top:0;left:0;right:0;height:0;
  border-left:140px solid transparent;border-right:140px solid transparent;
  border-top:91px solid rgba(130,40,190,0.95);
  transform-origin:top center;transition:transform .7s cubic-bezier(.4,0,.2,1);z-index:3;
}
.env-flap.open{transform:rotateX(180deg);}
.env-fold-bottom{position:absolute;bottom:0;left:0;right:0;height:0;border-left:140px solid transparent;border-right:140px solid transparent;border-bottom:86px solid rgba(90,20,140,0.7);}
.env-fold-left{position:absolute;top:0;left:0;bottom:0;width:0;border-top:91px solid transparent;border-bottom:91px solid transparent;border-left:118px solid rgba(70,10,110,0.6);}
.env-fold-right{position:absolute;top:0;right:0;bottom:0;width:0;border-top:91px solid transparent;border-bottom:91px solid transparent;border-right:118px solid rgba(70,10,110,0.6);}
.env-seal{
  position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);
  width:54px;height:54px;border-radius:50%;
  background:linear-gradient(135deg,#ff6ec7,#c876ff,#ff9a5c);
  display:flex;align-items:center;justify-content:center;font-size:26px;
  box-shadow:0 0 24px rgba(255,110,199,0.9),0 0 50px rgba(200,118,255,0.5);
  z-index:4;transition:transform .4s,opacity .4s;
  animation:sealPulse 2s ease-in-out infinite;
}
@keyframes sealPulse{0%,100%{box-shadow:0 0 24px rgba(255,110,199,0.9),0 0 50px rgba(200,118,255,0.5)}50%{box-shadow:0 0 36px rgba(255,110,199,1),0 0 70px rgba(200,118,255,0.7)}}
.env-seal.gone{transform:translate(-50%,-50%) scale(0);opacity:0;}

.tap-anim{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);pointer-events:none;z-index:5;}
.ring{width:76px;height:76px;border-radius:50%;border:1.5px solid rgba(255,150,255,0.5);position:absolute;top:50%;left:50%;transform:translate(-50%,-50%) scale(0);animation:ripple 2.2s ease-out infinite;}
.ring:nth-child(2){animation-delay:.7s;border-color:rgba(200,118,255,0.4);}
.ring:nth-child(3){animation-delay:1.4s;border-color:rgba(94,200,255,0.3);}
@keyframes ripple{0%{transform:translate(-50%,-50%) scale(0);opacity:.9}100%{transform:translate(-50%,-50%) scale(3);opacity:0}}

.hint{font-size:14px;color:rgba(255,200,255,0.8);text-align:center;letter-spacing:.08em;animation:hintPulse 2s ease-in-out infinite;text-shadow:0 0 10px rgba(200,118,255,0.6);}
@keyframes hintPulse{0%,100%{opacity:.6;transform:scale(1)}50%{opacity:1;transform:scale(1.04)}}

#letter-reveal{display:none;flex-direction:column;align-items:center;width:100%;max-width:360px;animation:lPop .9s cubic-bezier(.34,1.56,.64,1) both;}
@keyframes lPop{0%{transform:scale(0.6) translateY(30px);opacity:0}100%{transform:scale(1) translateY(0);opacity:1}}

.letter-outer{
  width:100%;padding:2.5px;border-radius:20px;
  background:linear-gradient(135deg,#ff6ec7,#c876ff,#5ec8ff,#ffe94d,#ff6ec7);
  background-size:300%;animation:shimmer2 4s linear infinite;
  box-shadow:0 0 50px rgba(200,118,255,0.45),0 0 90px rgba(255,110,199,0.2);
}
.letter-paper{
  background:linear-gradient(160deg,rgba(38,5,68,0.98),rgba(8,8,55,0.98));
  border-radius:18px;padding:24px 20px 24px;position:relative;overflow:hidden;
}
.letter-paper::before{content:'';position:absolute;top:-50px;right:-50px;width:140px;height:140px;border-radius:50%;background:radial-gradient(circle,rgba(200,118,255,0.18),transparent 70%);pointer-events:none;}
.letter-paper::after{content:'';position:absolute;bottom:-50px;left:-50px;width:120px;height:120px;border-radius:50%;background:radial-gradient(circle,rgba(255,110,199,0.14),transparent 70%);pointer-events:none;}

.ltop{display:flex;align-items:center;gap:10px;margin-bottom:18px;justify-content:center;}
.lline{flex:1;height:1px;background:linear-gradient(90deg,transparent,rgba(255,150,255,0.5),transparent);}
.lheart{font-size:22px;animation:hb 1.2s ease-in-out infinite;}
@keyframes hb{0%,100%{transform:scale(1)}30%{transform:scale(1.4)}60%{transform:scale(1.15)}}

.salute{font-family:'Dancing Script',cursive;font-size:24px;color:#ffc0f0;display:block;margin-bottom:14px;text-shadow:0 0 14px rgba(255,150,255,0.6);}
.lbody{font-size:15px;color:rgba(255,230,255,0.92);line-height:1.85;font-weight:600;}
.lbody p{margin-bottom:14px;}
.hl{color:#ffe94d;font-weight:900;text-shadow:0 0 8px rgba(255,233,77,0.6);}
.pk{color:#ff9de0;font-weight:900;text-shadow:0 0 8px rgba(255,157,224,0.6);}
.teal{color:#5effa0;font-weight:900;text-shadow:0 0 8px rgba(94,255,160,0.5);}

.lclosing{margin-top:20px;text-align:right;padding-top:16px;border-top:1px solid rgba(255,150,255,0.2);}
.cline{font-family:'Dancing Script',cursive;font-size:19px;color:rgba(255,180,255,0.9);display:block;margin-bottom:4px;}
.sig{
  font-family:'Pacifico',cursive;font-size:26px;
  background:linear-gradient(90deg,#ff6ec7,#c876ff,#ffe94d,#ff6ec7);
  background-size:250%;-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  animation:shimmer 3s linear infinite;
  filter:drop-shadow(0 0 8px rgba(255,110,199,0.5));
}

.badges{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-top:18px;}
.badge{
  background:rgba(255,255,255,0.07);border:1px solid rgba(255,150,255,0.35);
  border-radius:50px;padding:8px 18px;color:rgba(255,220,255,0.92);font-size:14px;font-weight:700;
  text-shadow:0 0 8px rgba(200,118,255,0.5);
  animation:badgePop .5s cubic-bezier(.34,1.56,.64,1) both;
}
.badge:nth-child(1){animation-delay:.2s}.badge:nth-child(2){animation-delay:.4s}.badge:nth-child(3){animation-delay:.6s}
@keyframes badgePop{0%{transform:scale(0);opacity:0}100%{transform:scale(1);opacity:1}}

.confetti-layer{position:fixed;inset:0;pointer-events:none;z-index:2;overflow:hidden;}
.cp{position:absolute;top:-20px;border-radius:2px;opacity:0;}
</style>
</head>
<body>
<div class="stars" id="stars"></div>
<div class="hearts-bg" id="hearts"></div>
<div class="confetti-layer" id="conf"></div>

<div id="envelope-scene">
  <div style="text-align:center;">
    <div class="title-glow">Para sa Lolove ko 💖</div>
    <div class="subtitle-glow">✨ Isang espesyal na mensahe para sa 'yo ✨</div>
  </div>

  <div class="env-outer">
    <div class="env-wrap" onclick="openEnvelope()">
      <div class="tap-anim"><div class="ring"></div><div class="ring"></div><div class="ring"></div></div>
      <div class="env-body">
        <div class="env-shine"></div>
        <div class="env-flap" id="envFlap"></div>
        <div class="env-fold-bottom"></div>
        <div class="env-fold-left"></div>
        <div class="env-fold-right"></div>
        <div class="env-seal" id="envSeal">💌</div>
      </div>
    </div>
  </div>
  <div class="hint">💫 Tap the envelope to open 💫</div>
</div>

<div id="letter-reveal">
  <div class="title-glow" style="font-size:26px;margin-bottom:6px;">Happy Birthday! 🎂</div>
  <div class="subtitle-glow" style="margin-bottom:18px;">🎉 Sa aking pinaka-espesyal na tao 🎉</div>

  <div class="letter-outer">
    <div class="letter-paper">
      <div class="ltop"><div class="lline"></div><span class="lheart">💖</span><div class="lline"></div></div>
      <span class="salute">My dearest lolove ko,</span>
      <div class="lbody">
        <p>Hindi pa man tayo umaabot ng <span class="hl">isang taon</span>, pero <span class="pk">sobrang thankful ako</span> kasi nandito ka sa buhay ko. 🫶</p>
        <p>Hindi man ako perpekto, pero pangako ko — <span class="hl">ginagawa ko lahat para mapasaya ka</span>, kahit sa simpleng paraan lang.</p>
        <p><span class="pk">Ikaw ang pahinga ko</span> sa magulong araw... at ikaw din ang dahilan bakit gusto ko pang <span class="teal">maging mas mabuting tao.</span> 🌙</p>
        <p>Sa birthday mo, sana maramdaman mo kung <span class="hl">gaano ka kahalaga sa akin.</span> Gusto ko lang na lagi kang <span class="pk">masaya</span> at maabot mo <span class="teal">lahat ng mga pangarap mo.</span> 🌟</p>
        <p>Nandito lang ako lagi sa tabi mo — <span class="pk">susuporta</span> at <span class="hl">magmamahal sa'yo araw-araw.</span> 💞</p>
        <p><span class="hl">Enjoy mo ang araw mo, ah!</span> 🎉 You deserve every bit of happiness today and always. 🎊</p>
      </div>
      <div class="lclosing">
        <span class="cline">With all my love,</span>
        <span class="cline" style="font-size:16px;margin-bottom:6px;">forever at palagi,</span>
        <span class="sig">I love you 💖</span>
      </div>
    </div>
  </div>

  <div class="badges">
    <div class="badge">💖 Mahal kita</div>
    <div class="badge">🎉 Happy Birthday!</div>
    <div class="badge">🫶 Lolove ko</div>
  </div>
</div>

<script>
const rand=(a,b)=>Math.random()*(b-a)+a;

const starsDiv=document.getElementById('stars');
for(let i=0;i<100;i++){
  const s=document.createElement('div');s.className='star';
  const sz=rand(1,3);
  s.style.cssText=`width:${sz}px;height:${sz}px;top:${rand(0,100)}%;left:${rand(0,100)}%;--d:${rand(1.5,4.5)}s;--dl:${rand(0,5)}s`;
  starsDiv.appendChild(s);
}
for(let i=0;i<6;i++){
  const ss=document.createElement('div');ss.className='shooting-star';
  ss.style.cssText=`width:${rand(50,100)}px;top:${rand(3,45)}%;left:${rand(0,25)}%;--sd:${rand(5,10)}s;--sdl:${rand(0,8)}s`;
  starsDiv.appendChild(ss);
}

const hDiv=document.getElementById('hearts');
const hE=['💖','💕','💗','💝','✨','💫','🌸','💞','🫶','⭐','🌟'];
for(let i=0;i<26;i++){
  const h=document.createElement('div');h.className='fh';
  h.textContent=hE[i%hE.length];
  h.style.cssText=`left:${rand(2,93)}%;--fs:${rand(11,24)}px;--fd:${rand(7,15)}s;--fdelay:${rand(0,10)}s`;
  hDiv.appendChild(h);
}

const cDiv=document.getElementById('conf');
const cC=['#ff6ec7','#ffe94d','#5effa0','#5ec8ff','#c876ff','#ff9a5c','white','#ffb3e6'];
for(let i=0;i<60;i++){
  const c=document.createElement('div');c.className='cp';
  const sz=rand(5,12);
  c.style.cssText=`left:${rand(0,100)}%;width:${sz}px;height:${sz*1.4}px;background:${cC[i%cC.length]};transform:rotate(${rand(0,360)}deg)`;
  cDiv.appendChild(c);
}

let opened=false;
function openEnvelope(){
  if(opened)return;opened=true;
  document.getElementById('envFlap').classList.add('open');
  document.getElementById('envSeal').classList.add('gone');
  const style=document.createElement('style');
  style.textContent='@keyframes cffall{0%{transform:translateY(0) rotate(0deg);opacity:1}100%{transform:translateY(110vh) rotate(600deg);opacity:0}}';
  document.head.appendChild(style);
  cDiv.querySelectorAll('.cp').forEach(c=>{
    c.style.animation=`cffall ${rand(3,7)}s ease-in forwards`;
    c.style.animationDelay=`${rand(0,1.5)}s`;
  });
  setTimeout(()=>{
    document.getElementById('envelope-scene').style.display='none';
    const r=document.getElementById('letter-reveal');
    r.style.display='flex';
  },950);
}
</script>
</body>
</html>
