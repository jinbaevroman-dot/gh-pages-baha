<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ProfAI — IELTS & English Coach</title>
<style>
:root{--bg1:#cfe3fa;--bg2:#a4d0ff;--bg3:#63a4f5;--ink:#080f1f;--mut:#51658c;--pri:#1d6ef5;--ok:#16a34a;--bad:#e5232d;--acc:#7c3aed;--line:#d7e5fb;--sh:0 20px 48px rgba(8,15,31,.16)}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;font-family:"DM Sans",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;color:var(--ink);overflow:hidden;background:radial-gradient(ellipse 65% 58% at 50% 62%,#dfeeff 0%,#a9d3ff 52%,#69aaf7 100%)}
button,input,select{font:inherit;color:inherit}

/* === INTRO === */
#intro{position:fixed;inset:0;z-index:100;display:flex;flex-direction:column;align-items:center;justify-content:space-between;padding:clamp(48px,8vh,96px) 16px 2vh;background:radial-gradient(ellipse 48% 50% at 50% 69%,#cfe3fa 0%,#b8d8fc 34%,#a4d0ff 64%,#95c6ff 100%),linear-gradient(180deg,#b4d9ff 0%,#a2ceff 55%,#96c7ff 100%);transition:opacity .45s ease,transform .45s ease;overflow:hidden}
#intro.hide{opacity:0;transform:scale(1.04);pointer-events:none}
#snow{position:absolute;inset:0;pointer-events:none;overflow:hidden}
.sf{position:absolute;top:-32px;color:#fff;filter:drop-shadow(0 0 4px rgba(255,255,255,.65));animation:snowFall linear infinite}
@keyframes snowFall{0%{transform:translate3d(0,0,0) rotate(0)}50%{transform:translate3d(18px,52vh,0) rotate(180deg)}100%{transform:translate3d(0,112vh,0) rotate(360deg)}}

.pi-mark{position:relative;z-index:2;display:flex;flex-direction:column;align-items:center;gap:10px;user-select:none}
.pi-wordmark{display:inline-flex;align-items:baseline;font-weight:900;font-size:clamp(54px,7.5vw,108px);line-height:.95;letter-spacing:-.045em;filter:drop-shadow(0 10px 26px rgba(13,44,96,.12))}
.pi-prof{color:#080f1f}
.pi-ai-wrap{position:relative;display:inline-block;margin-left:.02em}
.pi-ai{display:inline-block;background:linear-gradient(155deg,#ff3b45 0%,#e5232d 48%,#b91620 100%);-webkit-background-clip:text;background-clip:text;color:transparent}
.pi-sp{position:absolute;top:-.16em;right:-.26em;width:.34em;height:.34em;filter:drop-shadow(0 0 8px rgba(255,255,255,.95));animation:sp 3.2s ease-in-out infinite}
.pi-sp2{top:.09em;right:-.42em;width:.15em;height:.15em;filter:none;animation-delay:-1.4s}
@keyframes sp{0%,100%{transform:scale(1) rotate(0);opacity:1}50%{transform:scale(.8) rotate(18deg);opacity:.72}}
.pi-rule{width:clamp(60px,7vw,98px);height:5px;border-radius:999px;background:linear-gradient(90deg,#080f1f 0%,#080f1f 48%,#e5232d 48%,#ff444d 100%);transition:width .3s ease}
.pi-mark:hover .pi-rule{width:clamp(80px,9vw,126px)}

.mascot-stage{position:relative;z-index:2;height:min(62vh,44vw);max-width:96vw;aspect-ratio:555/370;cursor:pointer;transition:transform .28s cubic-bezier(.22,1,.36,1)}
.mascot-stage:hover{transform:scale(1.03) translateY(-4px)}
.mascot-stage:active{transform:scale(.99)}
.mascot-stage svg{width:100%;height:100%;display:block;overflow:visible}
#borderHit{cursor:pointer}

/* === APP SHELL === */
#app{position:fixed;inset:0;display:flex;flex-direction:column;max-width:980px;margin:0 auto;padding:12px 14px 14px;gap:10px}
.topbar{display:flex;align-items:center;justify-content:space-between;gap:10px;position:relative;z-index:30}
.tb-left{display:flex;align-items:center;gap:10px}
#dots{width:42px;height:42px;border:0;border-radius:14px;background:rgba(255,255,255,.92);box-shadow:0 8px 20px rgba(8,15,31,.14);display:grid;place-items:center;cursor:pointer}
#dots span{display:flex;gap:4px}
#dots i{width:5px;height:5px;border-radius:50%;background:var(--ink)}
.brand{font-weight:900;font-size:1.3rem;letter-spacing:-.03em}
.brand b{color:var(--bad)}

.lang-wrap{position:relative}
#lgBtn{display:flex;align-items:center;gap:7px;padding:8px 13px;border:0;border-radius:14px;background:rgba(255,255,255,.94);font-weight:800;font-size:.88rem;cursor:pointer;box-shadow:0 8px 20px rgba(8,15,31,.14)}
#lgList{display:none;position:absolute;top:48px;inset-inline-end:0;width:190px;background:#fff;border-radius:18px;padding:8px;box-shadow:var(--sh);z-index:45}
#lgList.open{display:grid;gap:4px}
.lo{display:flex;align-items:center;gap:8px;border:0;background:transparent;padding:9px 11px;border-radius:11px;font-weight:700;cursor:pointer;text-align:start}
.lo:hover,.lo.on{background:#eaf2ff;color:var(--pri)}

/* === POPOVER MENU === */
#menu{display:none;position:absolute;top:52px;inset-inline-start:0;width:min(320px,92vw);max-height:76vh;overflow-y:auto;background:rgba(255,255,255,.97);backdrop-filter:blur(16px);border:1px solid #d9e6fc;border-radius:22px;padding:12px;box-shadow:var(--sh);z-index:50}
#menu.open{display:block;animation:pop .2s ease}
@keyframes pop{from{opacity:0;transform:translateY(-8px) scale(.97)}to{opacity:1;transform:none}}
.stat-box{background:linear-gradient(135deg,#eef5ff,#e0ecff);border:1px solid #cfe0fb;border-radius:16px;padding:10px 12px;margin-bottom:10px;display:flex;flex-direction:column;gap:6px}
.stat-row{display:flex;justify-content:space-between;align-items:center;font-weight:800;font-size:.86rem}
.sp{padding:3px 9px;border-radius:999px;background:#fff;font-size:.78rem}
.sp.ok{color:var(--ok)}.sp.bad{color:var(--bad)}.sp.lv{color:var(--pri)}
.msec{font-size:.69rem;font-weight:900;letter-spacing:.08em;color:#6c81a6;margin:10px 4px 6px;text-transform:uppercase}
.qgrid{display:grid;grid-template-columns:1fr 1fr;gap:7px}
.qbtn{border:1px solid var(--line);background:#f5f9ff;border-radius:14px;padding:9px 10px;cursor:pointer;display:flex;flex-direction:column;align-items:flex-start;gap:2px;font-weight:700;font-size:.82rem}
.qbtn.on{background:linear-gradient(135deg,#1d6ef5,#2b8cff);color:#fff;border-color:transparent}
.qbtn small{font-size:.72rem;opacity:.82}
.mlist{display:grid;gap:5px}
.mchip{border:0;background:#f3f7fe;border-radius:12px;padding:9px 12px;font-weight:700;font-size:.88rem;cursor:pointer;text-align:start}
.mchip.on{background:var(--bad);color:#fff}
.lchips{display:grid;grid-template-columns:repeat(4,1fr);gap:5px}
.lchip{border:1px solid var(--line);background:#f7faff;border-radius:10px;padding:6px 4px;font-weight:800;font-size:.76rem;cursor:pointer}
.lchip.on{background:var(--pri);color:#fff;border-color:transparent}
.msel{width:100%;padding:8px 10px;border-radius:11px;border:1px solid var(--line);background:#f7faff;font-weight:700;font-size:.82rem;margin-top:6px}
.swbtn{width:100%;margin-top:8px;padding:9px;border:1px solid var(--line);border-radius:12px;background:#fff;font-weight:800;cursor:pointer}

/* === START CARDS === */
#start{flex:1;overflow-y:auto;display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px;align-content:center;padding:8px 0}
@media(max-width:620px){#start{grid-template-columns:1fr;align-content:start}}
.tcard{border:0;border-radius:26px;padding:22px;text-align:start;cursor:pointer;background:rgba(255,255,255,.95);box-shadow:0 16px 34px rgba(8,15,31,.13);transition:transform .2s,box-shadow .2s;display:flex;flex-direction:column;gap:8px;border-top:5px solid var(--c,var(--pri))}
.tcard:hover{transform:translateY(-4px);box-shadow:0 22px 42px rgba(8,15,31,.18)}
.tcard small{font-weight:900;letter-spacing:.08em;color:var(--c,var(--pri));font-size:.74rem}
.tcard b{font-size:1.28rem}
.tcard p{color:var(--mut);font-size:.9rem;line-height:1.45}
.tcard .cta{margin-top:auto;font-weight:800;color:var(--c,var(--pri));font-size:.9rem}

/* === WORKSPACE === */
#work{flex:1;display:none;flex-direction:column;min-height:0;gap:10px}
#work.on{display:flex}
.hero{display:flex;align-items:center;justify-content:center;gap:14px;min-height:108px;position:relative}
#botSvg{width:132px;height:96px;cursor:pointer;filter:drop-shadow(0 10px 18px rgba(8,15,31,.18));transition:transform .2s}
#botSvg.wave{animation:wave .85s ease}
@keyframes wave{0%,100%{transform:rotate(0)}25%{transform:rotate(-12deg) translateY(-6px)}60%{transform:rotate(10deg) translateY(-4px)}}
#pill{background:rgba(255,255,255,.94);color:var(--ink);font-weight:800;font-size:.82rem;padding:7px 14px;border-radius:999px;box-shadow:0 8px 20px rgba(8,15,31,.14)}
#wdBtn{position:absolute;inset-inline-end:0;top:12px;border:0;border-radius:14px;background:rgba(255,255,255,.92);padding:8px 12px;font-weight:800;cursor:pointer;box-shadow:0 8px 18px rgba(8,15,31,.12)}
#wdPop{display:none;position:absolute;inset-inline-end:0;top:54px;background:#fff;border-radius:16px;padding:8px;box-shadow:var(--sh);z-index:35;gap:5px;grid-template-columns:repeat(3,1fr)}
#wdPop.open{display:grid}
#wdPop button{border:1px solid var(--line);background:#f7faff;border-radius:10px;padding:7px 9px;font-size:.78rem;font-weight:700;cursor:pointer}

#chat{flex:1;overflow-y:auto;background:rgba(255,255,255,.36);backdrop-filter:blur(12px);border:1px solid rgba(255,255,255,.65);border-radius:24px;padding:14px;display:flex;flex-direction:column;gap:9px;min-height:0}
.msg{max-width:84%;padding:10px 14px;border-radius:18px;font-size:.96rem;line-height:1.45;box-shadow:0 6px 16px rgba(8,15,31,.08);white-space:pre-wrap}
.msg.bot{align-self:flex-start;background:#fff;color:var(--ink);border-bottom-left-radius:6px}
.msg.me{align-self:flex-end;background:linear-gradient(135deg,#1d6ef5,#3b8dff);color:#fff;border-bottom-right-radius:6px}
.fbcard{margin-top:7px;padding:9px 11px;border-radius:12px;background:#f4f8ff;border:1px solid #d7e5fb;font-size:.86rem}
.fbcard .w{color:var(--bad);font-weight:700}.fbcard .g{color:var(--ok);font-weight:700}

.comp{display:flex;gap:8px;align-items:center}
#micBtn{border:0;border-radius:18px;padding:12px 16px;background:linear-gradient(135deg,#e5232d,#ff4d58);color:#fff;font-weight:800;cursor:pointer;box-shadow:0 8px 18px rgba(229,35,45,.28);white-space:nowrap}
#micBtn.on{background:linear-gradient(135deg,#16a34a,#22c55e)}
#in{flex:1;border:0;border-radius:18px;padding:12px 16px;background:#fff;box-shadow:0 8px 20px rgba(8,15,31,.12);font-size:.96rem;outline:none}
#send{border:0;border-radius:18px;padding:12px 18px;background:linear-gradient(135deg,#1d6ef5,#3b8dff);color:#fff;font-weight:800;cursor:pointer;box-shadow:0 8px 18px rgba(29,110,245,.28)}

/* === GAMES === */
#games{flex:1;display:none;overflow-y:auto;background:rgba(255,255,255,.95);border-radius:24px;padding:18px;box-shadow:var(--sh)}
#games.on{display:block}
.ggrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:10px;margin-top:12px}
.gcard{border:1px solid var(--line);background:#f5f9ff;border-radius:18px;padding:14px;cursor:pointer;text-align:center;display:grid;gap:6px;transition:transform .16s}
.gcard:hover{background:#e8f1ff;transform:translateY(-2px)}
.gcard .gi{font-size:1.9rem}
.gtiles{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:14px 0}
.gtiles button,.gopts button{border:1px solid var(--line);background:#fff;border-radius:12px;padding:10px 16px;font-weight:800;cursor:pointer;font-size:1rem}
.gtiles button:disabled{opacity:.35}
.gopts{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:12px}
.gopts button.ok{background:#dcfce7;border-color:#16a34a}.gopts button.no{background:#fee2e2;border-color:#e5232d}
.gans{min-height:46px;border:2px dashed #9fc0f7;border-radius:14px;padding:10px;font-size:1.25rem;font-weight:900;text-align:center;letter-spacing:.08em}
.gbar{height:8px;border-radius:99px;background:#e2ecff;overflow:hidden;margin-top:10px}
.gbar i{display:block;height:100%;background:linear-gradient(90deg,#16a34a,#facc15,#e5232d);transition:width .1s linear}

/* === CAMERA === */
#camBox{display:none;position:fixed;bottom:84px;inset-inline-end:16px;width:190px;border-radius:18px;overflow:hidden;background:#080f1f;border:3px solid #fff;box-shadow:var(--sh);z-index:45}
#camBox.on{display:block}
#camBox video{width:100%;display:block;transform:scaleX(-1)}
#camLive{position:absolute;top:7px;left:8px;background:rgba(229,35,45,.92);color:#fff;font-size:.66rem;font-weight:900;padding:2px 8px;border-radius:999px}
#camClose{position:absolute;top:6px;right:6px;width:22px;height:22px;border:0;border-radius:50%;background:rgba(0,0,0,.55);color:#fff;font-weight:900;cursor:pointer}
#banner{display:none;position:fixed;top:14px;left:50%;transform:translateX(-50%);background:#080f1f;color:#fff;padding:10px 16px;border-radius:14px;font-size:.86rem;font-weight:700;z-index:120;box-shadow:var(--sh);max-width:92vw;text-align:center}
</style>
</head>
<body>

<div id="banner"></div>

<!-- INTRO: ProfAI yozuvi + qalpoqli smaylik (ramkaga bossa rang almashadi, smaylikka bossa kiradi) -->
<div id="intro">
  <div id="snow"></div>
  <div class="pi-mark">
    <div class="pi-wordmark" aria-label="ProfAI">
      <span class="pi-prof">Prof</span><span class="pi-ai-wrap"><span class="pi-ai">AI</span>
        <svg class="pi-sp" viewBox="0 0 28 28" fill="none"><path d="M14 1.5C14.8 8.3 19.7 13.2 26.5 14C19.7 14.8 14.8 19.7 14 26.5C13.2 19.7 8.3 14.8 1.5 14C8.3 13.2 13.2 8.3 14 1.5Z" fill="#fff"/></svg>
        <svg class="pi-sp pi-sp2" viewBox="0 0 20 20" fill="none"><path d="M10 1C10.6 5.9 14.1 9.4 19 10C14.1 10.6 10.6 14.1 10 19C9.4 14.1 5.9 10.6 1 10C5.9 9.4 9.4 5.9 10 1Z" fill="#e5232d"/></svg>
      </span>
    </div>
    <div class="pi-rule"></div>
  </div>
  <div class="mascot-stage" id="enterBtn" role="button" tabindex="0" aria-label="Kirish">
    <svg viewBox="0 -18 555 370" fill="none">
      <ellipse cx="290" cy="328" rx="128" ry="12.5" fill="rgba(8,15,31,.24)"/>
      <path d="M128 158 Q172 34 306 16 Q296 74 402 122 Z" fill="#e5232d"/>
      <rect x="114" y="128" width="298" height="44" rx="22" transform="rotate(-7.8 263 150)" fill="#fff"/>
      <circle cx="308" cy="14" r="21" fill="#fff"/>
      <g transform="rotate(-7.8 290 212)">
        <rect id="pillBorder" x="116" y="132" width="348" height="162" rx="81" fill="#e5232d"/>
        <rect x="134" y="150" width="312" height="126" rx="63" fill="#fff"/>
        <rect id="borderHit" x="116" y="132" width="348" height="162" rx="81" fill="none" stroke="transparent" stroke-width="28"/>
        <g transform="translate(232 213)">
          <ellipse cx="0" cy="0" rx="22" ry="29" fill="#f1f5ff"/>
          <g id="eyeL"><ellipse cx="0" cy="0" rx="18" ry="25" fill="#030a19"/></g>
        </g>
        <g transform="translate(348 213)">
          <ellipse cx="0" cy="0" rx="22" ry="29" fill="#f1f5ff"/>
          <g id="eyeR"><ellipse cx="0" cy="0" rx="18" ry="25" fill="#030a19"/></g>
        </g>
        <path d="M270 242 Q290 264 310 242" stroke="#030a19" stroke-width="7" stroke-linecap="round" fill="none"/>
      </g>
    </svg>
  </div>
</div>

<!-- MAIN APP -->
<div id="app">
  <div class="topbar">
    <div class="tb-left">
      <button id="dots" aria-label="Menu"><span><i></i><i></i><i></i></span></button>
      <div class="brand">Prof<b>AI</b></div>
      <div id="menu">
        <div class="stat-box" id="statBox"></div>
        <div class="msec" id="lblModes"></div>
        <div class="mlist" id="modeList"></div>
        <div class="msec" id="lblCtrl"></div>
        <div class="qgrid">
          <button class="qbtn" id="vb"></button>
          <button class="qbtn" id="br"></button>
          <button class="qbtn" id="hf"></button>
          <button class="qbtn" id="cam"></button>
        </div>
        <button class="swbtn" id="swBtn"></button>
        <div class="msec" id="lblLang"></div>
        <div class="lchips" id="lchips"></div>
        <div class="msec" id="lblAudio"></div>
        <select class="msel" id="vg">
          <option value="f">Ayol ovozi</option>
          <option value="m">Erkak ovozi</option>
        </select>
      </div>
    </div>
    <div class="lang-wrap">
      <button id="lgBtn">🇺🇿 O'zbekcha ▾</button>
      <div id="lgList"></div>
    </div>
  </div>

  <div id="start"></div>

  <div id="work">
    <div class="hero">
      <svg id="botSvg" viewBox="0 66 300 240">
        <ellipse cx="150" cy="292" rx="88" ry="10" fill="rgba(8,15,31,.22)"/>
        <g transform="rotate(-6 150 206)">
          <g id="outfit"></g>
          <rect id="botBorder" x="24" y="148" width="252" height="122" rx="61" fill="#e5232d"/>
          <rect x="38" y="162" width="224" height="94" rx="47" fill="#fff"/>
          <ellipse cx="110" cy="208" rx="13" ry="18" fill="#030a19"/>
          <ellipse cx="190" cy="208" rx="13" ry="18" fill="#030a19"/>
          <path d="M134 228 Q150 244 166 228" stroke="#030a19" stroke-width="6" stroke-linecap="round" fill="none"/>
        </g>
      </svg>
      <div id="pill">Tayyor</div>
      <button id="wdBtn">👕</button>
      <div id="wdPop"></div>
    </div>
    <div id="chat"></div>
    <div id="games"></div>
    <form class="comp" id="form">
      <button type="button" id="micBtn">🎤 Gapirish</button>
      <input id="in" autocomplete="off" placeholder="Yozing…">
      <button type="submit" id="send">Yuborish</button>
    </form>
  </div>
</div>

<div id="camBox">
  <video id="camVid" autoplay playsinline muted></video>
  <span id="camLive">LIVE</span>
  <button id="camClose" type="button">×</button>
</div>

<script>
// === INTRO ===
(()=>{
  const sn=document.getElementById("snow");
  for(let i=0;i<16;i++){
    const s=document.createElement("span");s.className="sf";s.textContent="❄";
    s.style.cssText=`left:${Math.random()*100}%;font-size:${10+Math.random()*14}px;opacity:${.45+Math.random()*.4};animation-duration:${10+Math.random()*10}s;animation-delay:${-Math.random()*14}s`;
    sn.appendChild(s);
  }
  const COLS=["#e5232d","#1d6ef5","#16a34a","#7c3aed"];let ci=0;
  document.getElementById("borderHit").addEventListener("click",e=>{
    e.stopPropagation();ci=(ci+1)%COLS.length;
    document.getElementById("pillBorder").setAttribute("fill",COLS[ci]);
    document.getElementById("botBorder").setAttribute("fill",COLS[ci]);
  });
  const eL=document.getElementById("eyeL"),eR=document.getElementById("eyeR"),btn=document.getElementById("enterBtn");
  window.addEventListener("pointermove",e=>{
    const r=btn.getBoundingClientRect();
    const dx=Math.max(-9,Math.min(9,(e.clientX-(r.left+r.width/2))/24));
    const dy=Math.max(-9,Math.min(9,(e.clientY-(r.top+r.height/2))/24));
    eL.setAttribute("transform",`translate(${dx} ${dy})`);
    eR.setAttribute("transform",`translate(${dx} ${dy})`);
  });
  setInterval(()=>{eL.style.transform="scaleY(.1)";eR.style.transform="scaleY(.1)";setTimeout(()=>{eL.style.transform="";eR.style.transform=""},150)},3500);
  btn.addEventListener("click",()=>{const intro=document.getElementById("intro");intro.classList.add("hide");setTimeout(()=>intro.remove(),480)});
})();

// === 8 TILLAR (qozoqchada 0% o'zbekcha) ===
const LANGS=[
  {c:"uz",f:"🇺🇿",s:"O'zb",n:"O'zbekcha",bcp:"uz-UZ"},
  {c:"kk",f:"🇰🇿",s:"Қаз",n:"Қазақша",bcp:"kk-KZ"},
  {c:"ru",f:"🇷🇺",s:"Рус",n:"Русский",bcp:"ru-RU"},
  {c:"ky",f:"🇰🇬",s:"Кыр",n:"Кыргызча",bcp:"ky-KG"},
  {c:"tr",f:"🇹🇷",s:"Tür",n:"Türkçe",bcp:"tr-TR"},
  {c:"ar",f:"🇸🇦",s:"عرب",n:"العربية",bcp:"ar-SA"},
  {c:"ko",f:"🇰🇷",s:"한국",n:"한국어",bcp:"ko-KR"},
  {c:"fa",f:"🇮🇷",s:"فار",n:"فارسی",bcp:"fa-IR"}
];
const T={
  uz:{greet:"Salom! Men ProfAI. Endi siz bilan o'zbek tilida gaplashaman!",secM:"REJIMLAR",secC:"BOSHQARUV",secL:"TIL",secA:"OVOZ",sw:"Bo'limni almashtirish",voice:"Ovoz",ai:"AI miya",hf:"Erkin mic",cam:"Kamera",on:"Yoqilgan",off:"O'chiq",ready:"Tayyor",ph:"Inglizcha yoki o'zbekcha yozing…",send:"Yuborish",mic:"Gapirish",listen:"Tinglayapman…",win:"Barakalla! 👍",lose:"Yo'q, yana urin!",tvF:"Ustoz ovozi: ayol",tvM:"Ustoz ovozi: erkak",
    tracks:[["en","SO'ZLASHUV","Ingliz tili","Kundalik jonli suhbat","Boshlash →","#e5232d"],["ielts","IMTIHON","IELTS Speaking","1–3-qism, qattiq baholash","Boshlash →","#1d6ef5"],["chat","SUHBAT","Erkin chat","Hazil, g'oya va yordam","Boshlash →","#16a34a"],["games","O'YIN","Mini o'yinlar","5 ta so'z o'yini","O'ynash →","#7c3aed"]],
    modes:{free:"Suhbatlashish",ielts:"Speaking (1–3)",grammar:"Grammatika",vocab:"Lug'at",chat:"Erkin chat",games:"O'yinlar"},
    chatFb:["Tushundim! Davom et, tinglayman.","Zo'r fikr! Endi inglizcha gap qo'sh.","Qiziq ekan! Bugun qanday o'tdi?"],
    hi:"Salom! Qalaysan, nima gap?",how:"Zo'r, rahmat! O'zing qandaysan?",
    gTitle:"O'yin markazi",gNames:{scr:"So'z tuz",mem:"Xotira",blz:"Blitz",lis:"Eshit va top",bld:"Gap yig'"},
    gScrQ:u=>`"${u}" — inglizchasi?`,gMemQ:"Juftlarni top",gBldQ:"Gapni to'g'ri tartibda yig':",gTime:"Vaqt tugadi!",gAgain:"🔊 Qayta eshit",
    mem:["Bonk! Ingliz tili qamoqxonasiga!","Stonks! Lug'at ko'paydi!","Nega bosyapsan? Dars qil!"],
    camOn:"Kamera ulandi! Qo'l siltab ko'ring!",camErr:"Kameraga ruxsat berilmadi.",
    wd:[["","Yechish"],["santa","Qorbobo"],["crown","Toj"],["glasses","Ko'zoynak"],["phones","Quloqchin"]],
    words:[["apple","olma"],["book","kitob"],["water","suv"],["house","uy"],["friend","do'st"],["teacher","o'qituvchi"],["window","deraza"],["happy","xursand"],["fast","tez"],["strong","kuchli"],["city","shahar"],["language","til"]]},
  kk:{greet:"Сәлем! Мен ProfAI. Енді сізбен қазақ тілінде сөйлесемін!",secM:"РЕЖИМДЕР",secC:"БАСҚАРУ",secL:"ТІЛ",secA:"ДАУЫС",sw:"Бөлімді ауыстыру",voice:"Дыбыс",ai:"AI ми",hf:"Еркін мик",cam:"Камера",on:"Қосулы",off:"Өшірулі",ready:"Дайын",ph:"Ағылшынша немесе қазақша жазыңыз…",send:"Жіберу",mic:"Сөйлеу",listen:"Тыңдап тұрмын…",win:"Жарайсың! 👍",lose:"Жоқ, қайта көр!",tvF:"Ұстаз дауысы: әйел",tvM:"Ұстаз дауысы: ер",
    tracks:[["en","СӨЙЛЕСУ","Ағылшын тілі","Күнделікті тірі сұхбат","Бастау →","#e5232d"],["ielts","ЕМТИХАН","IELTS Speaking","1–3 бөлім, нақты бағалау","Бастау →","#1d6ef5"],["chat","СҰХБАТ","Еркін чат","Әзіл, ой және көмек","Бастау →","#16a34a"],["games","ОЙЫН","Шағын ойындар","5 сөз ойыны","Ойнау →","#7c3aed"]],
    modes:{free:"Әңгімелесу",ielts:"Speaking (1–3)",grammar:"Грамматика",vocab:"Сөздік қор",chat:"Еркін чат",games:"Ойындар"},
    chatFb:["Түсіндім! Жалғастыр, тыңдап тұрмын.","Тамаша ой! Енді ағылшын сөйлем қос.","Қызық екен! Бүгінгі күнің қалай өтті?"],
    hi:"Сәлем! Қалайсың, не жаңалық?",how:"Керемет, рақмет! Өзің қалайсың?",
    gTitle:"Ойын орталығы",gNames:{scr:"Сөз құра",mem:"Жады",blz:"Блиц",lis:"Тыңда да тап",bld:"Сөйлем құра"},
    gScrQ:u=>`«${u}» — ағылшыншасы қалай?`,gMemQ:"Жұптарды тап",gBldQ:"Сөйлемді дұрыс ретпен құра:",gTime:"Уақыт бітті!",gAgain:"🔊 Қайта тыңдау",
    mem:["Бонк! Ағылшын тілі түрмесіне!","Стонкс! Сөздік қорың өсті!","Неге басып отырсың? Сабақ оқы!"],
    camOn:"Камера қосылды! Қол бұлғап көріңіз!",camErr:"Камераға рұқсат берілмеді.",
    wd:[["","Шешу"],["santa","Аяз ата"],["crown","Тәж"],["glasses","Көзілдірік"],["phones","Құлаққап"]],
    words:[["apple","алма"],["book","кітап"],["water","су"],["house","үй"],["friend","дос"],["teacher","мұғалім"],["window","терезе"],["happy","бақытты"],["fast","жылдам"],["strong","күшті"],["city","қала"],["language","тіл"]]},
  ru:{greet:"Привет! Я ProfAI. Теперь я говорю по-русски!",secM:"РЕЖИМЫ",secC:"УПРАВЛЕНИЕ",secL:"ЯЗЫК",secA:"ГОЛОС",sw:"Сменить раздел",voice:"Голос",ai:"ИИ мозг",hf:"Авто-мик",cam:"Камера",on:"Вкл",off:"Выкл",ready:"Готов",ph:"Пишите по-английски или по-русски…",send:"Отправить",mic:"Говорить",listen:"Слушаю…",win:"Молодец! 👍",lose:"Неа, ещё раз!",tvF:"Голос: женский",tvM:"Голос: мужской",
    tracks:[["en","РАЗГОВОР","Английский язык","Живая практика","Начать →","#e5232d"],["ielts","ЭКЗАМЕН","IELTS Speaking","Части 1–3","Начать →","#1d6ef5"],["chat","ЧАТ","Свободный чат","Шутки, идеи и помощь","Начать →","#16a34a"],["games","ИГРЫ","Мини-игры","5 игр со словами","Играть →","#7c3aed"]],
    modes:{free:"Разговор",ielts:"Speaking (1–3)",grammar:"Грамматика",vocab:"Словарь",chat:"Свободный чат",games:"Игры"},
    chatFb:["Понял! Продолжай.","Отличная мысль! Добавь фразу на английском.","Как прошёл день?"],
    hi:"Привет! Как дела?",how:"Отлично, спасибо! А ты как?",
    gTitle:"Игровой центр",gNames:{scr:"Собери слово",mem:"Память",blz:"Блиц",lis:"Слушай и найди",bld:"Собери фразу"},
    gScrQ:u=>`«${u}» — как по-английски?`,gMemQ:"Найди пары",gBldQ:"Собери предложение:",gTime:"Время вышло!",gAgain:"🔊 Повторить",
    mem:["Бонк!","Стонкс!","Учи английский!"],camOn:"Камера включена! Помашите!",camErr:"Нет доступа к камере.",
    wd:[["","Снять"],["santa","Санта"],["crown","Корона"],["glasses","Очки"],["phones","Наушники"]],
    words:[["apple","яблоко"],["book","книга"],["water","вода"],["house","дом"],["friend","друг"],["teacher","учитель"],["window","окно"],["happy","счастливый"],["fast","быстрый"],["strong","сильный"],["city","город"],["language","язык"]]},
  ky:{greet:"Салам! Мен ProfAI. Эми кыргызча сүйлөшөбүз!",secM:"РЕЖИМДЕР",secC:"БАШКАРУУ",secL:"ТИЛ",secA:"ҮН",sw:"Бөлүмдү алмаштыруу",voice:"Үн",ai:"AI мээ",hf:"Эркин мик",cam:"Камера",on:"Күйүк",off:"Өчүк",ready:"Даяр",ph:"Англисче же кыргызча жазыңыз…",send:"Жөнөтүү",mic:"Сүйлөө",listen:"Угуп жатам…",win:"Азамат! 👍",lose:"Жок, кайра көр!",tvF:"Үн: аял",tvM:"Үн: эркек",
    tracks:[["en","СҮЙЛӨШҮҮ","Англис тили","Күнүмдүк баарлашуу","Баштоо →","#e5232d"],["ielts","СЫНАК","IELTS Speaking","1–3 бөлүк","Баштоо →","#1d6ef5"],["chat","ЧАТ","Эркин чат","Тамаша жана жардам","Баштоо →","#16a34a"],["games","ОЮН","Мини оюндар","5 кызыктуу оюн","Ойноо →","#7c3aed"]],
    modes:{free:"Баарлашуу",ielts:"Speaking (1–3)",grammar:"Грамматика",vocab:"Сөздүк",chat:"Эркин чат",games:"Оюндар"},
    chatFb:["Түшүндүм! Уланта бер.","Сонун ой! Англисче сүйлөм кош.","Күнүң кандай өттү?"],
    hi:"Салам! Кандайсың?",how:"Мыкты, рахмат! Өзүң?",
    gTitle:"Оюн борбору",gNames:{scr:"Сөз кура",mem:"Эс тутум",blz:"Блиц",lis:"Ук да тап",bld:"Сүйлөм кура"},
    gScrQ:u=>`«${u}» — англисчеси?`,gMemQ:"Жуптарды тап",gBldQ:"Сүйлөмдү кура:",gTime:"Убакыт бүттү!",gAgain:"🔊 Кайра угуу",
    mem:["Бонк!","Стонкс!","Сабак оку!"],camOn:"Камера кошулду!",camErr:"Камерага уруксат жок.",
    wd:[["","Чечүү"],["santa","Аяз ата"],["crown","Таажы"],["glasses","Көз айнек"],["phones","Кулакчын"]],
    words:[["apple","алма"],["book","китеп"],["water","суу"],["house","үй"],["friend","дос"],["teacher","мугалим"],["window","терезе"],["happy","бактылуу"],["fast","тез"],["strong","күчтүү"],["city","шаар"],["language","тил"]]},
  tr:{greet:"Merhaba! Ben ProfAI. Artık Türkçe konuşuyoruz!",secM:"MODLAR",secC:"KONTROL",secL:"DİL",secA:"SES",sw:"Bölüm değiştir",voice:"Ses",ai:"AI",hf:"Oto-mik",cam:"Kamera",on:"Açık",off:"Kapalı",ready:"Hazır",ph:"İngilizce veya Türkçe yazın…",send:"Gönder",mic:"Konuş",listen:"Dinliyorum…",win:"Aferin! 👍",lose:"Tekrar dene!",tvF:"Ses: kadın",tvM:"Ses: erkek",
    tracks:[["en","SOHBET","İngilizce","Canlı pratik","Başla →","#e5232d"],["ielts","SINAV","IELTS Speaking","Bölüm 1–3","Başla →","#1d6ef5"],["chat","CHAT","Serbest chat","Sohbet ve destek","Başla →","#16a34a"],["games","OYUN","Mini oyunlar","5 kelime oyunu","Oyna →","#7c3aed"]],
    modes:{free:"Sohbet",ielts:"Speaking (1–3)",grammar:"Dilbilgisi",vocab:"Kelimeler",chat:"Chat",games:"Oyunlar"},
    chatFb:["Anladım! Devam et.","Harika fikir!","Günün nasıl geçti?"],
    hi:"Merhaba! Nasılsın?",how:"Harikayım, teşekkürler!",
    gTitle:"Oyun merkezi",gNames:{scr:"Kelime kur",mem:"Hafıza",blz:"Blitz",lis:"Dinle ve bul",bld:"Cümle kur"},
    gScrQ:u=>`«${u}» — İngilizcesi?`,gMemQ:"Eşleri bul",gBldQ:"Cümleyi diz:",gTime:"Süre doldu!",gAgain:"🔊 Tekrar dinle",
    mem:["Bonk!","Stonks!","Ders çalış!"],camOn:"Kamera açıldı!",camErr:"Kamera izni yok.",
    wd:[["","Çıkar"],["santa","Noel"],["crown","Taç"],["glasses","Gözlük"],["phones","Kulaklık"]],
    words:[["apple","elma"],["book","kitap"],["water","su"],["house","ev"],["friend","arkadaş"],["teacher","öğretmen"],["window","pencere"],["happy","mutlu"],["fast","hızlı"],["strong","güçlü"],["city","şehir"],["language","dil"]]},
  ar:{greet:"مرحبا! أنا ProfAI. الآن نتحدث بالعربية!",secM:"الأوضاع",secC:"التحكم",secL:"اللغة",secA:"الصوت",sw:"تغيير القسم",voice:"الصوت",ai:"AI",hf:"تلقائي",cam:"الكاميرا",on:"مفعّل",off:"مغلق",ready:"جاهز",ph:"اكتب بالإنجليزية أو العربية…",send:"إرسال",mic:"تحدث",listen:"أستمع…",win:"أحسنت! 👍",lose:"حاول مجدداً!",tvF:"صوت: أنثى",tvM:"صوت: ذكر",
    tracks:[["en","محادثة","الإنجليزية","ممارسة يومية","ابدأ →","#e5232d"],["ielts","امتحان","IELTS Speaking","الأجزاء 1–3","ابدأ →","#1d6ef5"],["chat","دردشة","دردشة حرة","مزاح ومساعدة","ابدأ →","#16a34a"],["games","ألعاب","ألعاب مصغرة","5 ألعاب","العب →","#7c3aed"]],
    modes:{free:"محادثة",ielts:"Speaking (1–3)",grammar:"القواعد",vocab:"المفردات",chat:"دردشة",games:"ألعاب"},
    chatFb:["فهمت! استمر.","فكرة رائعة!","كيف كان يومك؟"],
    hi:"مرحباً! كيف حالك؟",how:"ممتاز شكراً!",
    gTitle:"مركز الألعاب",gNames:{scr:"ركّب كلمة",mem:"الذاكرة",blz:"بليتز",lis:"اسمع واكتشف",bld:"رتّب جملة"},
    gScrQ:u=>`«${u}» — بالإنجليزية؟`,gMemQ:"اعثر على الأزواج",gBldQ:"رتّب الجملة:",gTime:"انتهى الوقت!",gAgain:"🔊 أعد الاستماع",
    mem:["بونك!","رائع!","ادرس!"],camOn:"تم تشغيل الكاميرا!",camErr:"لا يوجد إذن للكاميرا.",
    wd:[["","إزالة"],["santa","سانتا"],["crown","تاج"],["glasses","نظارات"],["phones","سماعات"]],
    words:[["apple","تفاحة"],["book","كتاب"],["water","ماء"],["house","منزل"],["friend","صديق"],["teacher","معلم"],["window","نافذة"],["happy","سعيد"],["fast","سريع"],["strong","قوي"],["city","مدينة"],["language","لغة"]]},
  ko:{greet:"안녕하세요! ProfAI입니다. 이제 한국어로 대화해요!",secM:"모드",secC:"제어",secL:"언어",secA:"음성",sw:"섹션 변경",voice:"음성",ai:"AI",hf:"핸즈프리",cam:"카메라",on:"켜짐",off:"꺼짐",ready:"준비됨",ph:"영어 또는 한국어로 입력…",send:"보내기",mic:"말하기",listen:"듣는 중…",win:"잘했어요! 👍",lose:"다시 해봐요!",tvF:"여성 음성",tvM:"남성 음성",
    tracks:[["en","회화","영어 회화","실전 연습","시작 →","#e5232d"],["ielts","시험","IELTS Speaking","파트 1–3","시작 →","#1d6ef5"],["chat","채팅","자유 채팅","대화 및 도움","시작 →","#16a34a"],["games","게임","미니 게임","5가지 게임","시작 →","#7c3aed"]],
    modes:{free:"대화",ielts:"Speaking (1–3)",grammar:"문법",vocab:"어휘",chat:"채팅",games:"게임"},
    chatFb:["알겠어요! 계속하세요.","좋은 생각!","오늘 어땠어요?"],
    hi:"안녕하세요! 잘 지내요?",how:"좋아요, 고마워요!",
    gTitle:"게임 센터",gNames:{scr:"단어 만들기",mem:"기억력",blz:"블리츠",lis:"듣고 찾기",bld:"문장 만들기"},
    gScrQ:u=>`«${u}» — 영어로?`,gMemQ:"짝 찾기",gBldQ:"순서대로 배열:",gTime:"시간 초과!",gAgain:"🔊 다시 듣기",
    mem:["봉크!","스톤크스!","공부하세요!"],camOn:"카메라 켜짐!",camErr:"카메라 권한 없음.",
    wd:[["","벗기"],["santa","산타"],["crown","왕관"],["glasses","안경"],["phones","헤드폰"]],
    words:[["apple","사과"],["book","책"],["water","물"],["house","집"],["friend","친구"],["teacher","선생님"],["window","창문"],["happy","행복한"],["fast","빠른"],["strong","강한"],["city","도시"],["language","언어"]]},
  fa:{greet:"سلام! من ProfAI هستم. حالا فارسی صحبت می‌کنیم!",secM:"حالت‌ها",secC:"کنترل",secL:"زبان",secA:"صدا",sw:"تغییر بخش",voice:"صدا",ai:"AI",hf:"خودکار",cam:"دوربین",on:"روشن",off:"خاموش",ready:"آماده",ph:"به انگلیسی یا فارسی بنویسید…",send:"ارسال",mic:"صحبت",listen:"گوش می‌دهم…",win:"آفرین! 👍",lose:"دوباره تلاش کن!",tvF:"صدای زن",tvM:"صدای مرد",
    tracks:[["en","مکالمه","انگلیسی","تمرین روزانه","شروع →","#e5232d"],["ielts","آزمون","IELTS Speaking","بخش ۱–۳","شروع →","#1d6ef5"],["chat","چت","چت آزاد","شوخی و همراهی","شروع →","#16a34a"],["games","بازی","بازی‌های کوچک","۵ بازی کلمات","بازی →","#7c3aed"]],
    modes:{free:"مکالمه",ielts:"Speaking (1–3)",grammar:"گرامر",vocab:"واژگان",chat:"چت آزاد",games:"بازی"},
    chatFb:["متوجه شدم! ادامه بده.","ایده عالی!","امروزت چطور بود؟"],
    hi:"سلام! چطوری؟",how:"عالی ممنون!",
    gTitle:"مرکز بازی",gNames:{scr:"کلمه بساز",mem:"حافظه",blz:"بلیتز",lis:"بشنو و پیدا کن",bld:"جمله بساز"},
    gScrQ:u=>`«${u}» — به انگلیسی؟`,gMemQ:"جفت‌ها را پیدا کن",gBldQ:"جمله را درست بچین:",gTime:"وقت تمام شد!",gAgain:"🔊 دوباره گوش بده",
    mem:["بنک!","عالی!","درس بخوان!"],camOn:"دوربین وصل شد!",camErr:"اجازه دوربین نیست.",
    wd:[["","حذف"],["santa","بابانوئل"],["crown","تاج"],["glasses","عینک"],["phones","هدفون"]],
    words:[["apple","سیب"],["book","کتاب"],["water","آب"],["house","خانه"],["friend","دوست"],["teacher","معلم"],["window","پنجره"],["happy","خوشحال"],["fast","سریع"],["strong","قوی"],["city","شهر"],["language","زبان"]]}
};

const OUTFITS={
  "":"",
  santa:'<path d="M52 152 Q95 72 178 66 Q172 108 242 150 Z" fill="#e5232d"/><rect x="44" y="138" width="208" height="26" rx="13" fill="#fff"/><circle cx="182" cy="66" r="14" fill="#fff"/>',
  crown:'<path d="M84 152 L96 106 L124 132 L150 96 L176 132 L204 106 L216 152 Z" fill="#ffc61f" stroke="#e29a00" stroke-width="4" stroke-linejoin="round"/>',
  glasses:'<rect x="78" y="186" width="60" height="42" rx="16" fill="#0b1020"/><rect x="162" y="186" width="60" height="42" rx="16" fill="#0b1020"/><path d="M138 202 Q150 194 162 202" stroke="#0b1020" stroke-width="6" fill="none"/>',
  phones:'<path d="M40 206 Q40 112 150 112 Q260 112 260 206" fill="none" stroke="#1f2937" stroke-width="12" stroke-linecap="round"/><rect x="18" y="182" width="28" height="52" rx="12" fill="#e11d48"/><rect x="254" y="182" width="28" height="52" rx="12" fill="#e11d48"/>'
};

const S={lang:localStorage.getItem("profai_lang")||"uz",track:"",mode:"free",voice:true,hf:false,ai:true,server:false,ok:0,bad:0,st:0,lvl:1,msgs:[],cam:null};
const $=s=>document.querySelector(s);
const rnd=a=>a[Math.floor(Math.random()*a.length)];
const shuf=a=>[...a].sort(()=>Math.random()-.5);
const esc=s=>String(s).replace(/[&<>"]/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[m]));
const tt=()=>T[S.lang]||T.uz;
const L=()=>LANGS.find(x=>x.c===S.lang)||LANGS[0];

function banner(m){const b=$("#banner");b.textContent=m;b.style.display="block";clearTimeout(b._t);b._t=setTimeout(()=>b.style.display="none",4000)}
function wave(){const m=$("#botSvg");m.classList.remove("wave");void m.getBoundingClientRect();m.classList.add("wave")}

let curAudio=null;
function stopSpeech(){if(curAudio){try{curAudio.pause()}catch{}curAudio=null}if("speechSynthesis"in window)speechSynthesis.cancel()}
function speak(text,code){
  if(!S.voice||!text)return;stopSpeech();
  const langCode=code==="en"?"en":S.lang,bcp=langCode==="en"?"en-US":L().bcp,g=$("#vg").value==="m"?"m":"f";
  if(S.server){
    const a=new Audio(`/api/profai/speech?lang=${encodeURIComponent(langCode)}&gender=${g}&q=${encodeURIComponent(text.slice(0,280))}`);
    curAudio=a;a.onerror=()=>bSpeak(text,bcp);a.play().catch(()=>bSpeak(text,bcp));
  }else bSpeak(text,bcp);
}
function bSpeak(text,bcp){
  if(!("speechSynthesis"in window))return;
  const u=new SpeechSynthesisUtterance(text),p=bcp.slice(0,2),vs=speechSynthesis.getVoices(),hit=vs.find(v=>v.lang.toLowerCase().startsWith(p));
  if(hit){u.voice=hit;u.lang=hit.lang}else u.lang=bcp;
  u.rate=0.96;u.pitch=$("#vg").value==="m"?0.95:1.03;speechSynthesis.speak(u);
}

function render(){
  const d=tt(),l=L(),rtl=S.lang==="ar"||S.lang==="fa";
  document.documentElement.dir=rtl?"rtl":"ltr";document.documentElement.lang=S.lang;
  $("#lgBtn").textContent=`${l.f} ${l.n} ▾`;
  $("#lblModes").textContent=d.secM;$("#lblCtrl").textContent=d.secC;$("#lblLang").textContent=d.secL;$("#lblAudio").textContent=d.secA;
  $("#swBtn").textContent="↩ "+d.sw;$("#in").placeholder=d.ph;$("#send").textContent=d.send;$("#micBtn").textContent="🎤 "+d.mic;$("#pill").textContent=d.ready;
  $("#vg").options[0].textContent=d.tvF;$("#vg").options[1].textContent=d.tvM;
  $("#statBox").innerHTML=`<div class="stat-row"><span><span class="sp ok">✓ ${S.ok}</span> <span class="sp bad">✗ ${S.bad}</span></span><span class="sp lv">Lv ${S.lvl}</span></div><div class="stat-row" style="font-size:.78rem;opacity:.8">🔥 x${S.st}</div>`;
  const qb=(id,ic,nm,on,val)=>{const el=$(id);el.className="qbtn"+(on?" on":"");el.innerHTML=`<span>${ic} ${nm}</span><small>${val}</small>`};
  qb("#vb",S.voice?"🔊":"🔇",d.voice,S.voice,S.voice?d.on:d.off);
  qb("#br","🧠",d.ai,S.server&&S.ai,S.server&&S.ai?"Gemini AI":d.off);
  qb("#hf","🎙",d.hf,S.hf,S.hf?d.on:d.off);
  qb("#cam","📷",d.cam,!!S.cam,S.cam?d.on:d.off);
  $("#lgList").innerHTML=LANGS.map(x=>`<button class="lo${x.c===S.lang?" on":""}" data-c="${x.c}">${x.f} ${x.n}</button>`).join("");
  $("#lchips").innerHTML=LANGS.map(x=>`<button class="lchip${x.c===S.lang?" on":""}" data-c="${x.c}">${x.s}</button>`).join("");
  document.querySelectorAll("[data-c]").forEach(b=>b.onclick=()=>setLang(b.dataset.c));
  $("#start").innerHTML=d.tracks.map(t=>`<button class="tcard" data-t="${t[0]}" style="--c:${t[5]}"><small>${t[1]}</small><b>${t[2]}</b><p>${t[3]}</p><span class="cta">${t[4]}</span></button>`).join("");
  document.querySelectorAll(".tcard").forEach(b=>b.onclick=()=>openTrack(b.dataset.t));
  $("#modeList").innerHTML=Object.entries(d.modes).map(([k,v])=>`<button class="mchip${S.mode===k?" on":""}" data-m="${k}">${v}</button>`).join("");
  document.querySelectorAll(".mchip").forEach(b=>b.onclick=()=>{S.mode=b.dataset.m;$("#menu").classList.remove("open");openMode(b.dataset.m)});
  $("#wdPop").innerHTML=d.wd.map(([k,n])=>`<button data-o="${k}">${n}</button>`).join("");
  $("#wdPop").querySelectorAll("button").forEach(b=>b.onclick=()=>{$("#outfit").innerHTML=OUTFITS[b.dataset.o]||"";$("#wdPop").classList.remove("open");wave()});
}

function setLang(c){
  S.lang=c;localStorage.setItem("profai_lang",c);S.msgs=[];
  $("#lgList").classList.remove("open");render();wave();speak(tt().greet,"nat");banner("🔊 "+tt().greet);
  if(S.mode==="games"&&$("#games").classList.contains("on"))showGameMenu();
}
function addMsg(cls,text,fb=""){const c=$("#chat"),el=document.createElement("div");el.className="msg "+cls;el.innerHTML=esc(text)+fb;c.appendChild(el);c.scrollTop=c.scrollHeight}
function openTrack(t){S.track=t;$("#start").style.display="none";$("#work").classList.add("on");openMode(t==="ielts"?"ielts":t==="chat"?"chat":t==="games"?"games":"free")}
function openMode(m){
  S.mode=m;render();const isG=m==="games";
  $("#chat").style.display=isG?"none":"flex";$("#form").style.display=isG?"none":"flex";$("#games").classList.toggle("on",isG);
  if(isG)return showGameMenu();
  $("#chat").innerHTML="";S.msgs=[];
  if(S.server&&S.ai)return askServer("",true);
  const msg=m==="chat"?tt().hi:m==="ielts"?"Part 1: Do you work or study? Give me 2-3 sentences!":m==="vocab"?`New word: "${tt().words[0][0]}" = ${tt().words[0][1]}. Make a sentence!`:m==="grammar"?"Choose the right word: She ___ (go/goes) to school every day.":"Hey! Tell me about your day in English!";
  addMsg("bot",msg);speak(msg,m==="chat"?"nat":"en");
}

function captureFrame(){
  if(!S.cam)return null;const v=$("#camVid");if(!v.videoWidth)return null;
  const cv=document.createElement("canvas");cv.width=420;cv.height=Math.round(420*v.videoHeight/v.videoWidth);
  cv.getContext("2d").drawImage(v,0,0,cv.width,cv.height);return cv.toDataURL("image/jpeg",.7).split(",")[1];
}
async function askServer(text,isStart=false){
  try{
    const r=await fetch("/api/profai/chat",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({text,track:S.track,mode:S.mode,level:S.lvl,ok:S.ok,bad:S.bad,streak:S.st,lang:S.lang,history:S.msgs.slice(-8),imageBase64:captureFrame()||undefined,isStart})});
    const j=await r.json();if(!r.ok)throw new Error(j.error||r.status);
    if(text)S.msgs.push({role:"user",content:text});
    const reply=(j.parts||[]).map(p=>p.t).join(" ");S.msgs.push({role:"assistant",content:reply});
    const fb=(j.corrections||[]).map(c=>`<div class="fbcard"><div class="w">❌ ${esc(c.said)}</div><div class="g">✅ ${esc(c.fixed)}</div><div>💡 ${esc(c.uz||"")}</div></div>`).join("");
    if(j.wave)wave();addMsg("bot",reply,fb);speak(reply,S.mode==="chat"?"nat":"en");
  }catch{offlineReply(text)}
}
function offlineReply(text){
  const d=tt(),l=text.toLowerCase();
  if(S.mode==="chat"){const r=/сәлем|салам|salom|привет|merhaba|مرحبا|안녕|سلام|hi|hello/i.test(l)?d.hi:/қалай|qalay|как|кандай|nasıl|كيف|어때|چطور|how/i.test(l)?d.how:rnd(d.chatFb);addMsg("bot",r);speak(r,"nat");return}
  const hasErr=/\bi go yesterday\b|\bshe go\b|\bhe don't\b/i.test(l);
  if(hasErr){S.bad++;S.st=0;render();const fix=l.replace(/\bi go yesterday\b/gi,"I went yesterday").replace(/\bshe go\b/gi,"She goes").replace(/\bhe don't\b/gi,"He doesn't");addMsg("bot","Check the verb tense!",`<div class="fbcard"><div class="w">❌ ${esc(text)}</div><div class="g">✅ ${esc(fix)}</div></div>`);speak("Check the verb tense! "+fix,"en")}
  else{S.ok++;S.st++;if(S.st>=3&&S.lvl<3){S.lvl++;S.st=0}render();const r=d.win+" "+rnd(["Tell me more!","Give an example!","Try a longer sentence!"]);addMsg("bot",r);speak(r,"en")}
}
$("#form").onsubmit=e=>{e.preventDefault();const t=$("#in").value.trim();if(!t)return;$("#in").value="";addMsg("me",t);if(S.server&&S.ai)askServer(t);else offlineReply(t)};

async function toggleCam(){
  if(S.cam){S.cam.getTracks().forEach(t=>t.stop());S.cam=null;$("#camBox").classList.remove("on");render();return}
  try{S.cam=await navigator.mediaDevices.getUserMedia({video:{facingMode:"user"},audio:false});$("#camVid").srcObject=S.cam;$("#camBox").classList.add("on");wave();banner(tt().camOn);render()}catch{banner(tt().camErr)}
}
$("#camClose").onclick=toggleCam;

const SR=window.SpeechRecognition||window.webkitSpeechRecognition;let rec=null;
$("#micBtn").onclick=()=>{
  if(!SR)return banner("Voice input unavailable — type below.");
  if(rec){rec.stop();return}
  rec=new SR();rec.lang=S.mode==="chat"?L().bcp:"en-US";
  $("#micBtn").classList.add("on");$("#micBtn").textContent="🎤 "+tt().listen;
  rec.onresult=e=>{$("#in").value=e.results[0][0].transcript;$("#form").requestSubmit()};
  rec.onend=()=>{rec=null;$("#micBtn").classList.remove("on");$("#micBtn").textContent="🎤 "+tt().mic};
  rec.start();
};

function showGameMenu(){
  const d=tt(),g=$("#games"),ic={scr:"🔤",mem:"🧠",blz:"⚡",lis:"🎧",bld:"🧩"};
  g.innerHTML=`<h2>${d.gTitle}</h2><div class="ggrid">${Object.entries(d.gNames).map(([k,v])=>`<button class="gcard" data-g="${k}"><span class="gi">${ic[k]}</span><b>${v}</b></button>`).join("")}</div>`;
  g.querySelectorAll(".gcard").forEach(b=>b.onclick=()=>({scr:gScr,mem:gMem,blz:()=>gBlz(0),lis:()=>gBlz(1),bld:gBld})[b.dataset.g]());
}
function gScr(){
  const d=tt(),[en,loc]=rnd(d.words),ls=shuf(en.split(""));let cur="";
  $("#games").innerHTML=`<button class="swbtn" style="width:auto" onclick="showGameMenu()">←</button><h3 style="margin:10px 0">${d.gScrQ(loc)}</h3><div class="gans" id="ga"></div><div class="gtiles">${ls.map(c=>`<button>${c}</button>`).join("")}</div>`;
  $("#games").querySelectorAll(".gtiles button").forEach(b=>b.onclick=()=>{b.disabled=true;cur+=b.textContent;$("#ga").textContent=cur;if(cur.length===en.length){const ok=cur===en;ok?S.ok++:S.bad++;render();banner(ok?d.win:d.lose+" ("+en+")");speak(ok?d.win:en,ok?"nat":"en");setTimeout(gScr,1200)}});
}
function gMem(){
  const d=tt(),ps=shuf(d.words).slice(0,6),cs=shuf(ps.flatMap(([e,u],i)=>[{t:e,i},{t:u,i}]));let open=[],done=0,lock=false;
  $("#games").innerHTML=`<button class="swbtn" style="width:auto" onclick="showGameMenu()">←</button><h3 style="margin:10px 0">${d.gMemQ}</h3><div class="gopts" style="grid-template-columns:repeat(3,1fr)">${cs.map((_,k)=>`<button data-k="${k}">?</button>`).join("")}</div>`;
  $("#games").querySelectorAll(".gopts button").forEach(b=>b.onclick=()=>{
    if(lock||b.classList.contains("ok"))return;const c=cs[b.dataset.k];b.textContent=c.t;open.push([b,c]);
    if(open.length===2){lock=true;const[[b1,c1],[b2,c2]]=open;if(c1.i===c2.i){b1.classList.add("ok");b2.classList.add("ok");done++;open=[];lock=false;if(done===6){S.ok++;render();banner(d.win);speak(d.win,"nat");setTimeout(showGameMenu,1400)}}else setTimeout(()=>{b1.textContent="?";b2.textContent="?";open=[];lock=false},700)}
  });
}
function gBlz(au){
  const d=tt(),w=rnd(d.words),opts=shuf([w,...shuf(d.words.filter(x=>x!==w)).slice(0,3)]);let tm=null,t=7000;
  $("#games").innerHTML=`<button class="swbtn" style="width:auto" id="gbk">←</button><div style="text-align:center;margin:12px 0;font-size:1.5rem;font-weight:900">${au?`<button class="swbtn" style="width:auto" id="gplay">${d.gAgain}</button>`:w[0]}</div><div class="gbar"><i id="gbi" style="width:100%"></i></div><div class="gopts">${opts.map((o,k)=>`<button data-k="${k}">${au?o[0]:o[1]}</button>`).join("")}</div>`;
  $("#gbk").onclick=()=>{clearInterval(tm);showGameMenu()};
  if(au){speak(w[0],"en");$("#gplay").onclick=()=>speak(w[0],"en")}
  tm=setInterval(()=>{t-=100;$("#gbi").style.width=t/70+"%";if(t<=0){clearInterval(tm);banner(d.gTime);setTimeout(()=>gBlz(au),1000)}},100);
  $("#games").querySelectorAll(".gopts button").forEach(b=>b.onclick=()=>{clearInterval(tm);const ok=opts[b.dataset.k]===w;b.classList.add(ok?"ok":"no");ok?S.ok++:S.bad++;render();banner(ok?d.win:d.lose);speak(ok?d.win:d.lose,"nat");setTimeout(()=>gBlz(au),1100)});
}
function gBld(){
  const d=tt(),s=rnd(["I like to drink green tea","She goes to school every day","We learn English together","They played football yesterday"]),ws=s.split(" ");let cur=[];
  $("#games").innerHTML=`<button class="swbtn" style="width:auto" onclick="showGameMenu()">←</button><h3 style="margin:10px 0">${d.gBldQ}</h3><div class="gans" id="ga"></div><div class="gtiles">${shuf(ws).map(w=>`<button>${w}</button>`).join("")}</div>`;
  $("#games").querySelectorAll(".gtiles button").forEach(b=>b.onclick=()=>{b.disabled=true;cur.push(b.textContent);$("#ga").textContent=cur.join(" ");if(cur.length===ws.length){const ok=cur.join(" ")===s;ok?S.ok++:S.bad++;render();banner(ok?d.win:d.lose);speak(ok?d.win:s,ok?"nat":"en");setTimeout(gBld,1300)}});
}

$("#dots").onclick=e=>{e.stopPropagation();$("#menu").classList.toggle("open")};
$("#lgBtn").onclick=e=>{e.stopPropagation();$("#lgList").classList.toggle("open")};
$("#wdBtn").onclick=e=>{e.stopPropagation();$("#wdPop").classList.toggle("open")};
$("#botSvg").onclick=()=>{wave();const j=rnd(tt().mem);banner(j);speak(j,"nat")};
$("#vb").onclick=()=>{S.voice=!S.voice;if(!S.voice)stopSpeech();render()};
$("#br").onclick=()=>{S.ai=!S.ai;render()};
$("#hf").onclick=()=>{S.hf=!S.hf;render()};
$("#cam").onclick=()=>{$("#menu").classList.remove("open");toggleCam()};
$("#swBtn").onclick=()=>{$("#menu").classList.remove("open");$("#work").classList.remove("on");$("#start").style.display="grid"};
document.addEventListener("click",e=>{if(!e.target.closest("#menu"))$("#menu").classList.remove("open");if(!e.target.closest(".lang-wrap"))$("#lgList").classList.remove("open");if(!e.target.closest("#wdPop")&&!e.target.closest("#wdBtn"))$("#wdPop").classList.remove("open")});

render();
if(location.protocol.startsWith("http")){
  fetch("/api/profai/status").then(r=>r.json()).then(j=>{S.server=!!j.aiConnected;render()}).catch(()=>{});
}
</script>
</body>
</html>
