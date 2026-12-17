<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Olov Ustoz – the angry English teacher</title>
<meta name="claude:search" content="Voice-interactive English tutor with an animated angry fire mascot. Practice daily conversation, IELTS speaking, grammar, vocabulary, pronunciation and listening; mistakes are explained in Uzbek with corrected sentences. Similar to an IELTS speaking coach or Duolingo-style tutor.">
<style>
:root{--bg:#fff5ee;--card:#fff;--tx:#2a1210;--mut:#7d5f5a;--ln:#f0d6cc;--red:#e8281e;--or:#ff8a00;--ye:#ffc400;--ok:#0f9f6e;--bad:#d6264a;--bub:#fde8df;--uz:#fff0b8;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#120a10;--card:#1e1219;--tx:#fbece6;--mut:#b99b95;--ln:#3a2229;--bub:#2b1a22;--uz:#3d3212;--ok:#3ddc97;--bad:#ff6b8b}}
:root[data-theme="dark"]{--bg:#120a10;--card:#1e1219;--tx:#fbece6;--mut:#b99b95;--ln:#3a2229;--bub:#2b1a22;--uz:#3d3212;--ok:#3ddc97;--bad:#ff6b8b}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 "Trebuchet MS","Segoe UI",system-ui,sans-serif;min-height:100vh}
button,select,input{font:inherit;color:inherit}
#start{position:fixed;inset:0;z-index:9;background:var(--bg);display:grid;place-items:center;padding:20px;text-align:center}
#start h1{font:900 clamp(2rem,6vw,3.4rem)/1.05 Impact,"Arial Black",sans-serif;margin:.3em 0}
#start p{max-width:460px;margin:.4em auto;color:var(--mut)}
.go{background:linear-gradient(135deg,var(--red),var(--or));color:#fff;border:0;border-radius:99px;padding:14px 32px;font-weight:800;font-size:1.1rem;cursor:pointer;box-shadow:0 8px 28px #e8281e66;transition:transform .15s}.go:hover{transform:scale(1.05)}
.app{max-width:1150px;margin:auto;padding:14px}
header{display:flex;flex-wrap:wrap;gap:10px;justify-content:space-between;align-items:center}
header h1{margin:0;font:900 1.5rem Impact,"Arial Black",sans-serif;letter-spacing:.5px}
.tg{display:flex;gap:6px;flex-wrap:wrap}
.tg button,.tg select,.chip,.mini{background:var(--card);border:1px solid var(--ln);border-radius:99px;padding:6px 13px;cursor:pointer;transition:.2s}
.tg .on{background:var(--ok);color:#fff;border-color:var(--ok)}
#modes{display:flex;gap:7px;overflow-x:auto;padding:12px 0 6px}
.chip{white-space:nowrap}.chip.on{background:var(--red);color:#fff;border-color:var(--red);box-shadow:0 4px 16px #e8281e55}
main{display:grid;grid-template-columns:minmax(300px,1fr) 1.15fr;gap:16px;margin-top:8px}
@media(max-width:820px){main{grid-template-columns:1fr}}
.stage{background:var(--card);border:1px solid var(--ln);border-radius:28px;padding:10px;text-align:center;position:relative;overflow:hidden}
#m{width:min(100%,380px);height:auto;overflow:visible}
#pill{display:inline-block;padding:4px 14px;border-radius:99px;background:var(--bub);font-weight:700;font-size:.9rem}
.ctl{display:flex;gap:10px;justify-content:center;align-items:center;margin:12px 0 6px;flex-wrap:wrap}
#mic{width:70px;height:70px;border-radius:50%;border:0;background:linear-gradient(135deg,var(--red),var(--or));color:#fff;font-size:28px;cursor:pointer;position:relative;box-shadow:0 6px 22px #e8281e77}
body[data-st=listening] #mic{animation:ring 1.1s infinite}
@keyframes ring{0%{box-shadow:0 0 0 0 #e8281eaa}100%{box-shadow:0 0 0 26px #e8281e00}}
#wave{display:flex;gap:4px;height:34px;align-items:center}#wave i{width:5px;height:6px;border-radius:3px;background:var(--red);transition:height .2s}
body[data-st=listening] #wave i{animation:wv .6s infinite ease-in-out alternate}
#wave i:nth-child(2){animation-delay:.1s!important}#wave i:nth-child(3){animation-delay:.2s!important}#wave i:nth-child(4){animation-delay:.3s!important}#wave i:nth-child(5){animation-delay:.15s!important}
@keyframes wv{to{height:32px}}
#flash{position:absolute;top:14px;right:16px;font-size:2.6rem;opacity:0;pointer-events:none}
#flash.pop{animation:pop 1s}@keyframes pop{0%{opacity:0;transform:scale(.3)}25%{opacity:1;transform:scale(1.3)}100%{opacity:0;transform:scale(1) translateY(-20px)}}
.side{display:flex;flex-direction:column;gap:10px;min-width:0}
#stats{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;background:var(--card);border:1px solid var(--ln);border-radius:18px;padding:10px;text-align:center}
#stats b{display:block;font-size:1.3rem}#stats span{font-size:.72rem;color:var(--mut)}
#bar{grid-column:1/-1;height:7px;border-radius:9px;background:var(--bad);overflow:hidden}#bar i{display:block;height:100%;width:0;background:var(--ok);transition:width .5s}
#log{background:var(--card);border:1px solid var(--ln);border-radius:22px;padding:12px;height:min(52vh,470px);overflow-y:auto;display:flex;flex-direction:column;gap:9px;scroll-behavior:smooth}
.msg{max-width:88%;padding:9px 13px;border-radius:16px;animation:in .3s}@keyframes in{from{opacity:0;transform:translateY(8px)}}
.msg p{margin:0 0 4px}.msg.bot{background:var(--bub);border-bottom-left-radius:4px}.msg.me{align-self:flex-end;background:var(--red);color:#fff;border-bottom-right-radius:4px}
.msg .uz{background:var(--uz);border-radius:8px;padding:2px 7px}
.card{margin-top:6px;border-left:4px solid var(--bad);background:var(--card);border-radius:8px;padding:7px 10px;font-size:.92rem}
.card.g{border-color:var(--ok)}.w{color:var(--bad);text-decoration:line-through}.g2{color:var(--ok);font-weight:700}
.bd{display:grid;grid-template-columns:90px 1fr 34px;gap:6px;align-items:center;font-size:.85rem}.bd i{height:8px;border-radius:5px;background:var(--ln)}.bd i u{display:block;height:100%;border-radius:5px;background:linear-gradient(90deg,var(--or),var(--ok))}
form{display:flex;gap:8px}#in{flex:1;min-width:0;background:var(--card);border:1px solid var(--ln);border-radius:99px;padding:11px 16px}
#send{background:var(--red);color:#fff;border:0;border-radius:99px;padding:0 20px;font-weight:800;cursor:pointer}
#banner{display:none;margin-top:10px;background:var(--uz);border-radius:12px;padding:9px 14px}
/* mascot */
#head{transform-origin:150px 200px;transition:transform .3s}
svg[data-emo=angry] #head{animation:trem .09s infinite}svg[data-emo=confused] #head{transform:rotate(-6deg)}
svg.shake #head{animation:shk .12s 6}
@keyframes trem{0%{transform:translate(-1px,0)}50%{transform:translate(1px,-1px)}100%{transform:translate(0,1px)}}
@keyframes shk{0%{transform:translateX(-7px) rotate(-2deg)}50%{transform:translateX(7px) rotate(2deg)}100%{transform:translateX(-4px)}}
#body{transform-origin:150px 300px;animation:brth 3s infinite ease-in-out}
body[data-st=speaking] #body{animation:bnc .42s infinite ease-in-out}
@keyframes brth{50%{transform:scale(1.015) translateY(-2px)}}@keyframes bnc{50%{transform:translateY(-9px) scale(1.03,.98)}}
.f{transform-box:fill-box;transform-origin:50% 100%;animation:fl var(--s,.9s) var(--d,0s) infinite ease-in-out alternate}
svg[data-emo=angry] .f{--s:.35s}body[data-st=speaking] .f{--s:.5s}
@keyframes fl{0%{transform:scale(1,.82) skewX(-6deg)}50%{transform:scale(.94,1.1) skewX(5deg)}100%{transform:scale(1.06,.9) skewX(-3deg)}}
#aura{animation:au 1.6s infinite ease-in-out alternate;transform-origin:150px 190px}@keyframes au{to{transform:scale(1.12);opacity:.7}}
.br{transform-box:fill-box;transform-origin:50% 50%;transition:transform .25s}
#bL,#bR{stroke:#3b0a0a;stroke-width:11;stroke-linecap:round}
svg[data-emo=angry] #bL{transform:rotate(24deg) translateY(10px)}svg[data-emo=angry] #bR{transform:rotate(-24deg) translateY(10px)}
svg[data-emo=happy] #bL{transform:rotate(-9deg) translateY(-12px)}svg[data-emo=happy] #bR{transform:rotate(9deg) translateY(-12px)}
svg[data-emo=confused] #bL{transform:rotate(-14deg) translateY(-10px)}svg[data-emo=confused] #bR{transform:rotate(12deg) translateY(4px)}
svg[data-emo=think] #bR{transform:translateY(-10px) rotate(-6deg)}svg[data-emo=idle] #bL{transform:rotate(10deg)}svg[data-emo=idle] #bR{transform:rotate(-10deg)}
#chk{opacity:0;transition:.3s}svg[data-emo=happy] #chk{opacity:.7}
@media(prefers-reduced-motion:reduce){*{animation-duration:.01s!important}}
</style></head><body data-st="idle">
<div id="start"><div>
<svg viewBox="0 0 60 60" width="90"><path d="M30 4c8 10 14 14 14 26a14 14 0 0 1-28 0c0-6 3-9 6-13 0 5 3 7 5 8-2-9 0-15 3-21z" fill="#ff8a00"/><path d="M30 22c4 5 7 7 7 13a7 7 0 0 1-14 0c0-4 3-6 4-9 1 3 2 3 3 4z" fill="#ffd60a"/></svg>
<h1>Olov Ustoz</h1><p>An angry, funny English teacher who listens to your voice, speaks Uzbek and English, and explains every mistake. Never insulting – just strict.</p>
<p id="sup"></p><button class="go" id="go">Wake up the teacher</button></div></div>
<div class="app">
<header><h1>🔥 Olov Ustoz</h1><div class="tg"><button id="vb" class="on">🔊 Voice on</button><button id="hf">🎙 Hands-free off</button><select id="rl" aria-label="Recognition language"><option value="en-US">I speak: English</option><option value="uz-UZ">I speak: Uzbek</option></select><select id="vg" aria-label="Teacher voice"><option value="f">Ustoz ovozi: ayol</option><option value="m">Ustoz ovozi: erkak</option></select><button id="th">🌓 Theme</button></div></header>
<nav id="modes"></nav>
<main>
<section class="stage"><div id="flash"></div>
<svg id="m" viewBox="0 0 300 340" data-emo="idle" role="img" aria-label="Angry fire mascot">
<defs><radialGradient id="rg" cx="50%" cy="38%" r="68%"><stop offset="0" stop-color="#ff7a5c"/><stop offset=".6" stop-color="#ff2d20"/><stop offset="1" stop-color="#a80c14"/></radialGradient>
<radialGradient id="gl"><stop offset="0" stop-color="#ff3b30" stop-opacity=".6"/><stop offset="1" stop-color="#ff3b30" stop-opacity="0"/></radialGradient>
<path id="fl" d="M0 0C-26-14-30-46-6-92C-4-66 7-60 9-76C28-46 28-14 0 0Z"/>
<clipPath id="cL"><ellipse cx="108" cy="178" rx="23" ry="27"/></clipPath><clipPath id="cR"><ellipse cx="192" cy="178" rx="23" ry="27"/></clipPath></defs>
<g id="aura"><circle cx="150" cy="190" r="165" fill="url(#gl)"/></g>
<g id="body"><ellipse cx="150" cy="318" rx="62" ry="14" fill="#0003"/><path d="M96 262Q150 330 204 262Z" fill="#c8101a"/>
<g id="head">
<g id="flames"></g>
<circle cx="150" cy="195" r="106" fill="url(#rg)" stroke="#8d0a10" stroke-width="3"/>
<ellipse cx="112" cy="150" rx="40" ry="20" fill="#fff" opacity=".13"/>
<g id="chk"><ellipse cx="78" cy="222" rx="16" ry="9" fill="#ff9aa0"/><ellipse cx="222" cy="222" rx="16" ry="9" fill="#ff9aa0"/></g>
<g><ellipse cx="108" cy="178" rx="23" ry="27" fill="#fff"/><g class="pp"><circle cx="108" cy="180" r="11" fill="#2a0606"/><circle cx="104" cy="175" r="3.5" fill="#fff"/></g><g clip-path="url(#cL)"><rect class="lid" x="80" y="148" width="60" height="58" fill="#ff2d20" style="transform-box:fill-box;transform-origin:50% 0;transform:scaleY(.15)"/></g></g>
<g><ellipse cx="192" cy="178" rx="23" ry="27" fill="#fff"/><g class="pp"><circle cx="192" cy="180" r="11" fill="#2a0606"/><circle cx="188" cy="175" r="3.5" fill="#fff"/></g><g clip-path="url(#cR)"><rect class="lid" x="164" y="148" width="60" height="58" fill="#ff2d20" style="transform-box:fill-box;transform-origin:50% 0;transform:scaleY(.15)"/></g></g>
<path id="bL" class="br" d="M78 140L134 140" fill="none"/><path id="bR" class="br" d="M166 140L222 140" fill="none"/>
<ellipse cx="150" cy="212" rx="6" ry="4" fill="#c8101a" opacity=".6"/>
<path id="mouth" d="" fill="#4a0505" stroke="#3b0a0a" stroke-width="5" stroke-linejoin="round" stroke-linecap="round"/><ellipse id="tongue" cx="150" cy="262" rx="15" ry="0" fill="#ff7a8a"/>
</g></g></svg>
<div><span id="pill">😴 Idle</span></div>
<div class="ctl"><button class="mini" id="rp">🔁 Replay</button><button id="mic" aria-label="Microphone">🎤</button><div id="wave"><i></i><i></i><i></i><i></i><i></i></div><button class="mini" id="sk">⏭ Next</button></div>
</section>
<section class="side">
<div id="stats"><div><b id="sOk">0</b><span>✔ correct</span></div><div><b id="sBad">0</b><span>✘ mistakes</span></div><div><b id="sSt">0</b><span>🔥 streak</span></div><div><b id="sLv">1</b><span>level</span></div><div><b id="sWd">0</b><span>words</span></div><div id="bar"><i></i></div></div>
<div id="log" aria-live="polite"></div>
<form id="f"><input id="in" placeholder="Type in English (or tap the mic)…" autocomplete="off"><button id="send">Send</button></form>
</section></main><div id="banner"></div></div>
<script>
const $=s=>document.querySelector(s),esc=s=>s.replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const SR=window.SpeechRecognition||window.webkitSpeechRecognition,TTS='speechSynthesis' in window;
const MODES={daily:'💬 Daily chat',ielts:'🎓 IELTS Speaking',grammar:'📘 Grammar',vocab:'🔤 Vocabulary',pron:'🗣 Pronunciation',listen:'🎧 Listening',free:'🌍 Free talk'};
const S={mode:'daily',lvl:1,ok:0,bad:0,st:0,miss:0,words:0,asked:{},cur:null,last:[],rep:null,ie:null,voice:TTS,hf:false,go:false};
/* ---------- banks (by level) ---------- */
const B={daily:[["How are you today? Answer in a full sentence.","What did you do yesterday?","What do you usually eat for breakfast?"],["Tell me about your daily routine.","What are you going to do this weekend?","Describe your best friend."],["If you could change one thing in your life, what would it be and why?","How has technology changed the way you study?","What would you do if you won a million dollars?"]],
grammar:[[["She ___ to school every day. (go / goes)","goes","He/she/it bilan hozirgi zamonda fe'lga -s qo'shiladi."],["I ___ a student. (am / is)","am","I bilan faqat 'am' ishlatiladi."],["They ___ football yesterday. (play / played)","played","Yesterday – o'tgan zamon, fe'lga -ed qo'shiladi."]],[["I have lived here ___ 2015. (for / since)","since","Since – aniq boshlanish nuqtasi, for – davomiylik."],["There aren't ___ chairs. (much / many)","many","Sanaladigan otlar bilan many ishlatiladi."],["If it rains, we ___ at home. (stay / will stay)","will stay","1-shartli gap: if + hozirgi zamon, asosiy qism will + fe'l."]],[["She suggested ___ early. (to leave / leaving)","leaving","suggest fe'lidan keyin -ing shakli keladi."],["I wish I ___ more time. (have / had)","had","wish + o'tgan zamon – hozirgi tilakni bildiradi."],["He said he ___ tired. (is / was)","was","Reported speech: zamon bir pog'ona orqaga suriladi."]]],
vocab:[[["borrow","qarz olmoq","Can I borrow your pen?"],["enough","yetarli","I don't have enough time."]],[["reliable","ishonchli","She is a reliable friend."],["improve","yaxshilamoq","I want to improve my English."]],[["reluctant","istamaydigan","He was reluctant to speak."],["achieve","erishmoq","You can achieve any goal."]]],
pron:[["I like English.","She sells sea shells."],["Thirty thieves think through thick things.","The weather is rather nice."],["Would you like a glass of water?","Three free birds were flying through."]],
listen:[["I wake up at seven.","My brother plays football."],["She has been studying for two hours.","We are going to the market tomorrow."],["Despite the rain, they decided to go hiking.","He asked me whether I had finished."]]};
const FU=[[/food|eat|plov|pizza|cook|breakfast/,"What is your favourite dish, and how is it made?"],[/work|job|office/,"What do you like most about your job?"],[/study|school|university|exam|ielts/,"Why is English important for you?"],[/family|brother|sister|mother|father|friend/,"Tell me more about this person."],[/travel|trip|country|city|weekend/,"Where would you like to travel next, and why?"],[/music|movie|film|game|football|sport/,"Why do you enjoy it so much?"]];
const P2="Describe a person who has helped you. You should say: who this person is, how you know them, what they did to help you, and explain why it was important.";
const P1=["Let's talk about your hometown. Where are you from?","Do you work or study?","What do you like doing in your free time?","Do you enjoy cooking? Why or why not?"],P3=["Why do some people find it hard to ask for help?","How has the way people help each other changed?","Do you think teachers are the most important helpers in society? Why?"];
/* ---------- grammar checker ---------- */
const T3={have:'has',go:'goes',do:'does'},PA={go:'went',eat:'ate',see:'saw',buy:'bought',take:'took',make:'made',come:'came',get:'got',meet:'met',write:'wrote',have:'had',do:'did',play:'played',watch:'watched',visit:'visited',study:'studied',work:'worked'},IR={goed:'went',eated:'ate',buyed:'bought',runned:'ran',taked:'took',maked:'made',comed:'came',writed:'wrote',speaked:'spoke',drinked:'drank',seeed:'saw'},PL={peoples:'people',informations:'information',advices:'advice',childs:'children',mans:'men',womans:'women',furnitures:'furniture'},ING={go:'going',come:'coming',eat:'eating',play:'playing',study:'studying',work:'working',like:'liking'};
const R=[
[/\bI (is|are)\b/g,'I am',"I bilan faqat 'am' ishlatiladi: I am, you are, he is.","I am ready."],
[/\b(he|she|it) (are|am)\b/gi,'$1 is',"he/she/it bilan 'is' ishlatiladi.","She is my sister."],
[/\b(you|we|they) (is|am)\b/gi,'$1 are',"you/we/they bilan 'are' ishlatiladi.","They are students."],
[/\b(he|she|it) (have|go|do|like|want|work|live|play|study|need|love|eat|watch)\b/gi,(m,p,v)=>p+' '+(T3[v.toLowerCase()]||v+'s'),"he/she/it bilan hozirgi zamonda fe'lga -s/-es qo'shiladi.","She goes to work by bus."],
[/\b(he|she|it) don't\b/gi,'$1 doesn\'t',"he/she/it bilan inkor: doesn't ishlatiladi.","He doesn't like tea."],
[/\bdoesn't (likes|goes|has|wants|works|lives|plays|eats)\b/gi,(m,v)=>"doesn't "+(v=='has'?'have':v=='goes'?'go':v.slice(0,-1)),"doesn't dan keyin fe'l oddiy shaklda turadi (-s yo'q).","She doesn't work here."],
[/\bI(?:'m| am) agree\b/gi,'I agree',"agree o'zi fe'l, 'am' kerak emas.","I totally agree with you."],
[/\bI have (\d+) years?( old)?\b/gi,'I am $1 years old',"Yosh aytishda 'have' emas, 'be' (am) ishlatiladi.","I am 25 years old."],
[/\bmore (better|bigger|easier|cheaper|worse)\b/gi,'$1',"Qiyosiy darajada 'more' va -er ikki marta qo'llanmaydi.","This is better than that."],
[/\b(peoples|informations|advices|furnitures|childs|mans|womans)\b/gi,m=>PL[m.toLowerCase()],"Bu so'z noto'g'ri ko'plik shaklida yozilgan.","Many people need advice."],
[/\b(goed|eated|buyed|runned|taked|maked|comed|seeed|writed|speaked|drinked)\b/gi,m=>IR[m.toLowerCase()],"Bu fe'l noto'g'ri (irregular) fe'l – o'tgan zamon shakli alohida.","I went home and ate dinner."],
[/\bdid (\w+)ed\b/gi,'did $1',"did dan keyin fe'l asosiy shaklda keladi (-ed yo'q).","Did you want tea?"],
[/\b(I|we|they|he|she|you) (go|eat|see|buy|take|make|come|get|meet|write|play|watch|visit|study|work|have|do)\b(?=[^.?!]*\b(?:yesterday|last \w+|ago)\b)/gi,(m,p,v)=>p+' '+PA[v.toLowerCase()],"yesterday/last.../ago – o'tgan zamon, fe'lni o'tgan zamonga o'zgartiring.","Yesterday I went to the park."],
[/\bI very (like|love) (\w+)/gi,'I $1 $2 very much',"very fe'lning oldidan emas, 'very much' gap oxirida turadi.","I like football very much."],
[/\bmuch (people|friends|books|students|things|cars)\b/gi,'many $1',"Sanaladigan otlar bilan 'many' ishlatiladi.","Many people agree."],
[/\bdepends? of\b/gi,'depend on',"depend fe'li 'on' predlogi bilan keladi.","It depends on the weather."],
[/\bdiscuss about\b/gi,'discuss',"discuss fe'lidan keyin 'about' kerak emas.","Let's discuss the plan."],
[/\bexplain me\b/gi,'explain to me',"explain + to + kimga.","Please explain it to me."],
[/\bI am (go|come|eat|play|study|work|like)\b/gi,(m,v)=>'I am '+ING[v.toLowerCase()],"am dan keyin fe'lga -ing qo'shiladi (hozirgi davomiy).","I am going to school."],
[/\bI (student|teacher|engineer|doctor|manager|from)\b/gi,m=>/from/i.test(m)?'I am from':'I am a'+m.slice(1),"Gapda 'am' (ega-kesim bog'lovchisi) tushib qolgan.","I am a student."],
[/\b(is|am|are) (student|teacher|engineer|doctor|manager|nurse)\b/gi,'$1 a $2',"Kasb nomi oldida 'a/an' artikli kerak.","He is a teacher."],
[/\bgo to home\b/gi,'go home',"home dan oldin 'to' ishlatilmaydi.","I go home at six."],
[/\bI want (go|eat|buy|learn|speak|study|travel|be)\b/gi,'I want to $1',"want dan keyin 'to + fe'l' keladi.","I want to learn English."],
[/\ba ([aeiou]\w*)/gi,(m,w)=>/^(uni|use|eu|one|ur)/i.test(w)?m:'an '+w,"Unli tovush bilan boshlanadigan so'z oldida 'an' ishlatiladi.","an apple, an hour."],
[/\bi\b/g,'I',"Ingliz tilida 'I' har doim bosh harf bilan yoziladi.","I think so."]];
function analyze(t){let c=t.trim(),is=[];for(const [re,fx,uz,alt] of R){const b=c;c=c.replace(re,fx);if(b!==c)is.push({uz,alt})}return{c:c.charAt(0).toUpperCase()+c.slice(1),is}}
/* ---------- mascot ---------- */
const svg=$('#m'),mouth=$('#mouth'),tongue=$('#tongue'),lids=[...document.querySelectorAll('.lid')],pps=[...document.querySelectorAll('.pp')];
[[104,92,.9,-34,0],[128,86,1.15,-14,.2],[150,80,1.45,0,.4],[172,86,1.15,14,.1],[196,92,.9,34,.3],[118,100,.7,-22,.5],[182,100,.7,22,.6]].forEach(([x,y,s,r,d],i)=>{$('#flames').insertAdjacentHTML('beforeend',`<g transform="translate(${x} ${y+14}) rotate(${r}) scale(${s})"><g class="f" style="--d:${d}s"><use href="#fl" fill="${i%2?'#ffb300':'#ff6a00'}"/><use href="#fl" fill="#ffe14d" transform="scale(.5) translate(0 4)"/></g></g>`)});
const EM={idle:{c:-6,o:0,l:.2},angry:{c:-16,o:5,l:.38},happy:{c:24,o:12,l:.16},confused:{c:-3,o:3,l:.22},think:{c:-2,o:0,l:.25},listen:{c:0,o:3,l:0}};
let emo='idle',mo=0,tgt=0,nextSyl=0,pulse=0,gx=0,gy=0,tx=0,ty=0,nextLook=0,eyeT=0;
function setEmo(e,shake){emo=e;svg.dataset.emo=e==='listen'?'idle':e;if(shake){svg.classList.remove('shake');void svg.getBoundingClientRect();svg.classList.add('shake');setTimeout(()=>svg.classList.remove('shake'),800)}}
function drawMouth(o,c){const y=250,cx=150+(emo==='confused'?14:0),top=`M108 ${y} Q${cx} ${y+c} 192 ${y}`;mouth.setAttribute('d',o<1.5?top:`${top} Q${cx} ${y+c+o*1.7} 108 ${y}Z`);tongue.setAttribute('cy',y+c*.5+o*.95);tongue.setAttribute('ry',o>10?Math.min(7,o*.25):0)}
let bl=false;function blink(){bl=true;lids.forEach(l=>l.style.transform='scaleY(1)');setTimeout(()=>bl=false,130);setTimeout(blink,1800+Math.random()*3200)}setTimeout(blink,1500);
function loop(ts){const E=EM[emo];
 if(speaking){if(ts>nextSyl){tgt=5+Math.random()*28;nextSyl=ts+70+Math.random()*90}if(pulse){tgt=36;pulse=0;nextSyl=ts+130}}else tgt=E.o;
 mo+=(tgt-mo)*.35;drawMouth(mo,E.c+(speaking&&emo==='happy'?-6:0));
 if(ts>nextLook){const st=document.body.dataset.st;if(st==='thinking'){tx=(Math.random()<.5?-1:1)*9;ty=-8-Math.random()*3;nextLook=ts+380}else if(st==='listening'){tx=Math.sin(ts/900)*3;ty=0;nextLook=ts+250}else{tx=(Math.random()-.5)*14;ty=(Math.random()-.5)*8;nextLook=ts+900+Math.random()*1800}}
 gx+=(tx-gx)*.2;gy+=(ty-gy)*.2;const sc=document.body.dataset.st==='listening'?1.18:1;
 pps.forEach(p=>p.style.transform=`translate(${gx}px,${gy}px)`);
 if(!bl)lids.forEach(l=>l.style.transform=`scaleY(${document.body.dataset.st==='listening'?0:E.l})`);
 requestAnimationFrame(loop)}
requestAnimationFrame(loop);
const PILL={idle:'😴 Idle',listening:'👂 Listening…',thinking:'🤔 Thinking…',speaking:'🔊 Speaking'};
function setState(s){document.body.dataset.st=s;$('#pill').textContent=PILL[s];if(s==='thinking')setEmo('think');if(s==='listening')setEmo('listen')}
/* ---------- speech queue ---------- */
const Q=[];let speaking=false,epoch=0,voices=[],holdEmo=null;
if(TTS){const lv=()=>voices=speechSynthesis.getVoices();lv();speechSynthesis.onvoiceschanged=lv}
const FEM=/female|zira|samantha|aria|jenny|susan|hazel|karen|victoria|google us english|yelda|milena|tessa|serena|moira|ayla|emel/i,MAL=/\bmale\b|david|mark|daniel|alex|guy|george|james|fred|tolga|yuri|pavel|ivan/i;
const vfor=l=>{const re=$('#vg').value==='f'?FEM:MAL;for(const p of l==='uz'?['uz','tr','ru']:['en-US','en-GB','en']){const c=voices.filter(v=>v.lang.toLowerCase().startsWith(p.toLowerCase()));if(c.length)return c.find(v=>re.test(v.name))||c[0]}};
const clean=s=>s.replace(/[\u{1F000}-\u{1FFFF}\u2600-\u27BF\uFE0F]/gu,'').replace(/___/g,'blank').trim();
function say(text,lang='en',rate=.95){text.split(/(?<=[.!?…])\s+/).forEach(s=>{if(clean(s))Q.push({s,lang,rate})});pump()}
function pump(){if(speaking||!Q.length)return;const it=Q.shift(),my=epoch;speaking=true;stopListen(true);setState('speaking');if(holdEmo)setEmo(holdEmo,holdEmo==='angry');
 const done=()=>{if(my!==epoch)return;speaking=false;if(Q.length)setTimeout(pump,it.s.endsWith('!')?380:260);else{holdEmo=null;setEmo('idle');setState('idle');if(S.hf&&S.go)setTimeout(startListen,350)}};
 if(!S.voice||!TTS){setTimeout(done,500+it.s.length*52);return}
 const u=new SpeechSynthesisUtterance(clean(it.s)),v=vfor(it.lang);if(v){u.voice=v;u.lang=v.lang}else u.lang=it.lang==='uz'?'uz-UZ':'en-US';u.rate=it.rate;u.pitch=$('#vg').value==='f'?1.2:.75;
 u.onboundary=()=>{pulse=1};u.onend=u.onerror=done;speechSynthesis.speak(u)}
function stopAll(){epoch++;Q.length=0;speaking=false;if(TTS)speechSynthesis.cancel();setEmo('idle');setState('idle')}
/* ---------- recognition ---------- */
let rec=null,listening=false,starting=false;
function banner(m){const b=$('#banner');b.textContent=m;b.style.display='block';clearTimeout(banner.t);banner.t=setTimeout(()=>b.style.display='none',9000)}
function stopListen(abort){if(rec&&listening){rec.onend=null;try{abort?rec.abort():rec.stop()}catch(e){}listening=false;if(!speaking&&document.body.dataset.st==='listening')setState('idle')}}
async function startListen(){if(!SR||listening||speaking||starting)return;starting=true;try{const st=await navigator.mediaDevices.getUserMedia({audio:true});st.getTracks().forEach(t=>t.stop())}catch(e){starting=false;return banner(e.name==='NotFoundError'?'Mikrofon topilmadi. Qurilmaga mikrofon ulang.':'Mikrofonga ruxsat berilmadi. Sahifani brauzerning alohida tabida oching, manzil satridagi 🔒 belgisini bosib Microphone → Allow ni tanlang.')}starting=false;rec=new SR();rec.lang=$('#rl').value;rec.interimResults=true;rec.continuous=true;let fin='',conf=[],t0=0,err='',lastIt='',tm=null;const end=()=>{try{rec.stop()}catch(e){}};
 rec.onstart=()=>{listening=true;setState('listening')};
 rec.onresult=e=>{clearTimeout(tm);tm=setTimeout(end,1800);if(!t0)t0=Date.now();let it='';for(let i=e.resultIndex;i<e.results.length;i++){const r=e.results[i];if(r.isFinal){fin+=r[0].transcript+' ';conf.push(r[0].confidence)}else it+=r[0].transcript}lastIt=it;$('#in').value=(fin+it).trim()};
 rec.onerror=e=>{err=e.error;const m={'not-allowed':'Mikrofon bloklangan. Sahifani alohida tabda oching va Microphone → Allow qiling. Hozircha pastda yozib javob berishingiz mumkin.','service-not-allowed':'Speech recognition is blocked here. Type below instead.','audio-capture':'No microphone found.','network':'Speech recognition needs an internet connection.','no-speech':'I heard nothing. Come on, speak up!'};banner(m[e.error]||'Mic error: '+e.error);if(/not-allowed/.test(e.error))S.hf=false,$('#hf').className='',$('#hf').textContent='🎙 Hands-free off'};
 rec.onend=()=>{clearTimeout(tm);listening=false;setState('idle');const t=(fin.trim()||lastIt.trim());$('#in').value='';if(t)handle(t,{voice:true,secs:(Date.now()-t0)/1000,conf:conf.reduce((a,b)=>a+b,0)/(conf.length||1)});else if(err==='no-speech')bot([["Come on! Think in English! Speak up!","en"]],'angry')};
 try{rec.start();tm=setTimeout(end,9000)}catch(e){banner('Mikrofonni ishga tushirib bo\'lmadi.')}}
$('#mic').onclick=()=>{S.go=true;if(!SR)return banner('Voice recognition is not supported in this browser. Use Chrome, Edge or Safari – or type your answers below.');if(listening)return rec.stop();if(speaking)stopAll();startListen()};
/* ---------- chat + stats ---------- */
const log=$('#log');
function add(cls,html){const d=document.createElement('div');d.className='msg '+cls;d.innerHTML=html;log.append(d);log.scrollTop=log.scrollHeight}
function bot(parts,emo,card,noSpeak){add('bot',parts.map(p=>`<p class="${p[1]}">${esc(p[0])}</p>`).join('')+(card||''));S.last=parts;holdEmo=emo||null;if(!noSpeak)parts.forEach(p=>say(p[0],p[1]))}
function renderStats(){$('#sOk').textContent=S.ok;$('#sBad').textContent=S.bad;$('#sSt').textContent=S.st;$('#sLv').textContent=S.lvl;$('#sWd').textContent=S.words;$('#bar i').style.width=(S.ok+S.bad?S.ok/(S.ok+S.bad)*100:0)+'%'}
function mark(ok){const f=$('#flash');f.textContent=ok?'✅':'❌';f.classList.remove('pop');void f.offsetWidth;f.classList.add('pop');let note='';
 if(ok){S.ok++;S.st++;S.miss=0;if(S.st>=3&&S.lvl<3){S.lvl++;S.st=0;note='Level up! 🔥 Endi qiyinroq savollar bo\'ladi.'}}else{S.bad++;S.st=0;S.miss++;if(S.miss>=2&&S.lvl>1){S.lvl--;S.miss=0;note='Darajani biroz pasaytirdim, sekin-asta.'}}renderStats();return note}
function pick(bank){const k=S.mode;S.asked[k]=S.asked[k]||new Set();let pool=(bank[S.lvl-1]||[]).filter(x=>!S.asked[k].has(JSON.stringify(x)));if(!pool.length)pool=bank.flat().filter(x=>!S.asked[k].has(JSON.stringify(x)));if(!pool.length){S.asked[k].clear();pool=bank[S.lvl-1]}const x=pool[Math.random()*pool.length|0];S.asked[k].add(JSON.stringify(x));return x}
function card(r,t,ok){if(!r.is.length)return `<div class="card g">✔ <span class="g2">${esc(r.c)}</span></div>`;return `<div class="card"><div>You said: <span class="w">${esc(t)}</span></div><div>Corrected: <span class="g2">${esc(r.c)}</span></div>`+r.is.map(i=>`<div>🇺🇿 ${esc(i.uz)}<br>✨ Better: <i>${esc(i.alt)}</i></div>`).join('')+'</div>'}
const think=fn=>{setState('thinking');setTimeout(()=>{setState('idle');fn()},650+Math.random()*400)};
/* ---------- modes ---------- */
function setMode(m){stopAll();S.mode=m;S.cur=null;S.ie=null;document.querySelectorAll('.chip').forEach(c=>c.classList.toggle('on',c.dataset.m===m));
 const I={daily:"Salom! Men Olov Ustoz – qattiqqo'l ingliz tili o'qituvchingizman! 😤 Keling, kundalik ingliz tilida gaplashamiz. Full sentences only!",ielts:"IELTS Speaking: 3 qism – Interview, Long Turn, Discussion. Oxirida taxminiy band beraman (rasmiy natija emas!).",grammar:"Grammatika mashqi! To'g'ri so'zni tanlang va men tushuntiraman.",vocab:"Yangi so'zlar! Men so'z va ma'nosini aytaman, siz u bilan gap tuzasiz.",pron:"Talaffuz mashqi! Men aytaman, siz takrorlaysiz. Mikrofon kerak bo'ladi.",listen:"Diqqat bilan eshiting! Men gap aytaman, siz eshitganingizni yozing yoki ayting.",free:"Erkin suhbat! Xohlagan mavzuda, faqat ingliz tilida. Think in English!"};
 bot([[I[m],'uz']],'idle');ask()}
function ask(){const m=S.mode;
 if(m==='daily'||m==='free'){const q=pick(B.daily);S.cur=q;return bot([[q,'en']],'idle')}
 if(m==='grammar'){const g=pick(B.grammar);S.cur=g;return bot([["Choose the correct word:",'en'],[g[0],'en']],'idle')}
 if(m==='vocab'){const v=pick(B.vocab);S.cur=v;return bot([["New word: "+v[0]+".",'en'],["Ma'nosi: "+v[1]+".",'uz'],["Example: "+v[2],'en'],["Now make your own sentence with "+v[0]+".",'en']],'idle')}
 if(m==='pron'){const p=pick(B.pron.map(a=>a.map(x=>[x])))[0];S.cur=p;S.rep=null;return bot([["Repeat after me:",'en'],[p,'en']],'idle')}
 if(m==='listen'){const p=pick(B.listen.map(a=>a.map(x=>[x])))[0];S.cur=p;S.rep=p;bot([["🎧 Listen carefully, then type or say what you heard.",'en']],'idle');return say(p,'en',.8)}
 if(m==='ielts')return ieltsNext()}
function ieltsNext(){const e=S.ie=S.ie||{st:1,i:0,ans:[],err:0,conf:[],wpm:[],more:false};
 if(e.st===1){if(e.i<P1.length){S.cur=P1[e.i];return bot([[(e.i?'':'Part 1 – Interview. ')+P1[e.i],'en']],'idle')}e.st=2;e.i=0}
 if(e.st===2){S.cur=P2;return bot([["Part 2 – Long Turn. Take a moment to think, then speak for about one minute.",'en'],[P2,'en']],'idle')}
 if(e.st===3){if(e.i<P3.length){S.cur=P3[e.i];return bot([[(e.i?'':'Part 3 – Discussion. ')+P3[e.i],'en']],'idle')}return ieltsReport()}}
function ieltsReport(){const e=S.ie,txt=e.ans.join(' ').toLowerCase(),w=txt.match(/[a-z']+/g)||[],n=w.length,u=new Set(w).size,cl=x=>Math.max(3.5,Math.min(8.5,x)),per=e.ans.length||1;
 const fill=(txt.match(/\b(um|uh|er|erm)\b/g)||[]).length,avg=n/per,wpm=e.wpm.length?e.wpm.reduce((a,b)=>a+b,0)/e.wpm.length:null;
 const fl=cl((avg>=45?7:avg>=30?6.5:avg>=20?6:avg>=12?5.5:4.5)-fill/Math.max(n,1)*20-(wpm&&wpm<70?.5:0)),vo=cl(4.2+(u/Math.max(n,1))*4+(w.filter(x=>x.length>=7).length/Math.max(n,1))*6),gr=cl(7.5-(e.err/per)*1.2),cf=e.conf.length?e.conf.reduce((a,b)=>a+b,0)/e.conf.length:null,pr=cf==null?null:cl(4+cf*4.2);
 const parts=[fl,vo,gr].concat(pr==null?[]:[pr]),ov=Math.round(parts.reduce((a,b)=>a+b,0)/parts.length*2)/2,bar=(l,v)=>`<div class="bd"><span>${l}</span><i><u style="width:${v?v/9*100:0}%"></u></i><b>${v?v.toFixed(1):'–'}</b></div>`;
 const html=`<div class="card g"><b>Estimated band: ${ov.toFixed(1)}</b>${bar('Fluency',fl)}${bar('Vocabulary',vo)}${bar('Grammar',gr)}${bar('Pronunciation',pr)}<p>🇺🇿 Fluency: o'rtacha ${avg.toFixed(0)} so'z/javob${wpm?`, tezlik ~${wpm.toFixed(0)} so'z/daq`:''}. Vocabulary: ${u} xil so'z ishlatdingiz – murakkabroq so'zlar qo'shing. Grammar: javobga o'rtacha ${(e.err/per).toFixed(1)} ta xato. ${pr==null?"Pronunciation: matn yozilgani uchun baholab bo'lmadi (ovoz bilan gapiring).":"Pronunciation: brauzer tanish ishonchliligi asosida taxmin."}</p><small>⚠ Bu brauzerdagi taxminiy hisob – rasmiy IELTS natijasi emas.</small></div>`;
 S.ie=null;bot([["That's the end of the test. "+(ov>=6?"Not bad at all!":"We need more practice, my friend!"),'en'],["Taxminiy band: "+ov.toFixed(1)+". Bu rasmiy IELTS natijasi emas.",'uz']],ov>=6?'happy':'angry',html)}
/* ---------- answer handling ---------- */
const UZW=/\b(men|bu|nima|qanday|yo'q|bilmayman|menga|iltimos|salom|rahmat|yaxshi|emas|bor)\b/g;
function explain(){const m=S.mode,c=S.cur,p=[["Voy, buni ham tushuntirishim kerakmi? 😂 Mayli, diqqat bilan eshit!",'uz']];
 if(m==='grammar'&&c)p.push([c[2],'uz'],["Try again, slowly.",'en']);else if(m==='vocab'&&c)p.push([c[0]+" – "+c[1]+".",'uz'],[c[2],'en']);else if(m==='listen'&&S.rep){bot(p,'confused');return say(S.rep,'en',.65)}else if(m==='pron'&&c){bot(p,'confused');return say(c,'en',.65)}else p.push([typeof c==='string'?c:"Answer with a full sentence.",'en'],["Masalan: I usually … because … ",'uz'],["Boshlash uchun: \"I think…\", \"I usually…\", \"In my opinion…\"",'uz']);
 bot(p,'confused')}
function sim(a,b){const n=x=>x.toLowerCase().replace(/[^a-z' ]/g,'').split(/\s+/).filter(Boolean),A=n(a),Bw=n(b),miss=Bw.filter(w=>!A.includes(w));return{p:Bw.length?(Bw.length-miss.length)/Bw.length:0,miss}}
function handle(t,meta={}){stopAll();add('me',esc(t));const l=t.toLowerCase(),wc=t.split(/\s+/).length,m=S.mode;
 if(/tushunmadim|don'?t understand|do not understand|yordam|help me/.test(l))return think(explain);
 if(/^(skip|next|keyingi)\b/.test(l))return think(ask);
 if(/^(repeat|again|qayta)\b/.test(l))return replay();
 if((l.match(UZW)||[]).length>=2&&m!=='grammar')return think(()=>{setEmo('angry',true);bot([["Hey! Ingliz tilida gapir! 😡 Think in English! Try again in English.",'en']],'angry')});
 S.words+=wc;think(()=>{
 if(m==='grammar'){const g=S.cur,ok=g&&l.replace(/[^a-z' ]/g,'').trim()===g[1];const n=mark(ok);if(ok)bot([["Finally! 😤 Good job! That's correct!",'en'],[n||"Keyingisiga o'tamiz.",'uz']],'happy');else bot([["NO! 😡 Bu noto'g'ri! Yana bir marta urinib ko'r!",'uz'],[g[2],'uz']],'angry');return ok?setTimeout(ask,2600):null}
 if(m==='pron'||m==='listen'){const r=sim(t,S.cur),ok=r.p>=.8,pc=Math.round(r.p*100);mark(ok);bot(ok?[["Finally! 😤 "+pc+"% match. Good job!",'en']]:[["NO! 😡 Only "+pc+"% match.",'en'],["Quyidagi so'zlar yetishmadi: "+r.miss.join(', ')+". Sekinroq va aniqroq ayting.",'uz']],ok?'happy':'angry',m==='listen'?`<div class="card ${ok?'g':''}">Correct sentence: <b>${esc(S.cur)}</b></div>`:'');if(!ok&&m==='pron'){say(S.cur,'en',.7);return}return setTimeout(ask,2800)}
 const r=analyze(t),short=wc<4&&m!=='vocab';
 if(short&&meta.voice!==undefined)return bot([["Come on! Think in English! Full sentence, please!",'en'],["Kamida 4–5 ta so'zdan iborat gap ayting.",'uz']],'angry');
 if(m==='vocab'&&S.cur&&!l.includes(S.cur[0].slice(0,-1)))return bot([["Hmm? 🤨 I don't hear the word \""+S.cur[0]+"\" in your sentence. Try again!",'en']],'confused');
 const slow=meta.voice&&wc>=4&&meta.secs>1.5&&wc/(meta.secs/60)<70;
 if(m==='ielts'&&S.ie){const e=S.ie;e.ans.push(t);e.err+=r.is.length;if(meta.voice){e.conf.push(meta.conf);e.wpm.push(wc/Math.max(meta.secs,1)*60)}
  if(e.st===2&&wc<25&&!e.more){e.more=true;return bot([["Come on! That's too short for Part 2. Speak longer – give me more details!",'en']],'angry')}
  const ok=!r.is.length,n=mark(ok);bot([[ok?"Good! Noted.":"Noted – but watch the grammar!",'en']].concat(ok?[]:[["Imtihon tugagach umumiy tahlil beraman, hozircha tuzatish:",'uz']]),ok?'happy':'confused',ok?'':card(r,t));e.i++;if(e.st===2){e.st=3;e.i=0;e.more=false}return setTimeout(ieltsNext,ok?1800:3800)}
 const ok=!r.is.length,n=mark(ok),p=[];
 if(ok){p.push(["Finally! 😤 Good job! That's correct!",'en']);if(slow)p.push(["Come on! Think in English! Faster, faster!",'en']);if(n)p.push([n,'uz'])}
 else{p.push(["NO! 😡 Bu noto'g'ri! Yana bir marta urinib ko'r!",'uz']);p.push([r.is[0].uz,'uz']);p.push(["Better: "+r.c,'en'])}
 bot(p,ok?'happy':'angry',card(r,t,ok));
 let nq=null;if(m==='free'||m==='daily'){const f=FU.find(x=>x[0].test(l));nq=f&&Math.random()<.7?f[1]:null}
 setTimeout(()=>{if(nq&&!(S.mode==='ielts')){S.cur=nq;bot([[nq,'en']],'idle')}else ask()},ok?2400:4200)})}
function replay(){if(S.rep&&S.mode==='listen')return say(S.rep,'en',.75);stopAll();S.last.forEach(p=>say(p[0],p[1]))}
/* ---------- wiring ---------- */
Object.entries(MODES).forEach(([k,v])=>{const b=document.createElement('button');b.className='chip';b.dataset.m=k;b.textContent=v;b.onclick=()=>{S.go=true;setMode(k)};$('#modes').append(b)});
$('#f').onsubmit=e=>{e.preventDefault();const t=$('#in').value.trim();if(!t)return;$('#in').value='';handle(t,{})};
$('#vb').onclick=function(){S.voice=!S.voice;this.className=S.voice?'on':'';this.textContent=S.voice?'🔊 Voice on':'🔇 Voice off';if(!S.voice&&TTS)stopAll()};
$('#hf').onclick=function(){if(!SR)return banner('Hands-free needs speech recognition (Chrome, Edge or Safari).');S.hf=!S.hf;this.className=S.hf?'on':'';this.textContent=S.hf?'🎙 Hands-free on':'🎙 Hands-free off';if(S.hf&&!speaking)startListen()};
$('#rp').onclick=replay;$('#sk').onclick=()=>{stopAll();think(ask)};
$('#th').onclick=()=>{const r=document.documentElement,d=getComputedStyle(r).getPropertyValue('--bg').trim()==='#120a10';r.dataset.theme=d?'light':'dark'};
$('#rl').onchange=()=>stopListen(true);
$('#sup').textContent=(SR?'🎤 Voice recognition ready. ':'⚠ Voice recognition is not available in this browser – you can type instead (Chrome or Edge recommended). ')+(TTS?'':'Speech output is not supported here; replies show as text.');
$('#go').onclick=()=>{$('#start').style.display='none';S.go=true;if(TTS)speechSynthesis.getVoices();
 setMode('daily')};
renderStats();
</script></body></html>
