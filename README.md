
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>CLOVER CHAOS</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;padding:20px;color:#fff0c4;
 font-family:Arial,sans-serif;text-align:center;
 background:radial-gradient(circle at top,#542323,#160909 70%,#080303);
}
.game{max-width:850px;margin:auto}
h1{
 color:#ffd76a;font-size:38px;
 text-shadow:0 0 18px #ffb52e;
}
.subtitle{color:#d7b98b;margin-top:-18px;letter-spacing:2px}
.panel{
 background:linear-gradient(145deg,#351414,#180909);
 border:2px solid #a87936;border-radius:18px;
 padding:18px;margin:16px auto;
 box-shadow:0 0 18px #0008;
}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.stat{
 background:#241010;border:1px solid #78502c;
 padding:12px;border-radius:12px;
}
.stat small{display:block;color:#c6a77b;margin-bottom:5px}
.stat strong{font-size:23px;color:#ffdc7b}
.progress{
 height:18px;background:#160909;border-radius:20px;
 overflow:hidden;margin-top:10px;border:1px solid #80552b;
}
.bar{
 height:100%;width:0%;
 background:linear-gradient(90deg,#a76a19,#ffe27c);
 transition:width .3s;
}
.reels{
 display:flex;justify-content:center;gap:10px;
 width:100%;margin:20px 0;
 padding:8px;background:#170909;
 border:2px solid #a87936;border-radius:16px;
}
.reel{
 flex:1;min-width:0;height:155px;
 border:4px solid #d9a94b;border-radius:15px;
 background:linear-gradient(145deg,#fff3c9,#d3a254);
 display:grid;place-items:center;
 overflow:hidden;
 box-shadow:inset 0 0 20px #7c431c,0 0 12px #d9a94b55;
}
.symbol{
 width:90%;height:90%;
 filter:drop-shadow(0 5px 3px #48230a66);
}
.reel.jackpot-reel{animation:reelGlow .5s ease-in-out 5}
@keyframes reelGlow{
 50%{filter:brightness(1.8);transform:scale(1.06)}
}
button{
 border:0;border-radius:12px;padding:13px 22px;
 background:linear-gradient(135deg,#ffdc72,#b87920);
 color:#291305;font-weight:bold;font-size:16px;
 cursor:pointer;margin:5px;
}
button:hover{filter:brightness(1.15);transform:translateY(-2px)}
button:disabled{opacity:.45;cursor:not-allowed;transform:none}
.spin{font-size:21px;padding:16px 45px}
#message{min-height:30px;color:#ffdf83;font-weight:bold;font-size:19px}
#spinGain{color:#8cff9a;font-size:17px;margin-top:8px}
.items{display:flex;flex-wrap:wrap;justify-content:center;gap:8px}
.item{
 background:#291313;border:1px solid #9b6c34;
 border-radius:10px;padding:10px;color:#ffe08a;
}
#log{
 height:125px;overflow:auto;text-align:left;
 font-size:13px;color:#d6bd99;line-height:1.8;
}
.overlay{
 position:fixed;inset:0;background:#000d;display:none;
 align-items:center;justify-content:center;padding:18px;z-index:20;
}
.modal{
 max-width:560px;width:100%;
 background:linear-gradient(145deg,#481919,#180707);
 border:3px solid #d5a64a;border-radius:20px;
 padding:24px;box-shadow:0 0 35px #ffb52e55;
}
.choice{
 display:block;width:100%;margin:12px 0;text-align:left;
 background:linear-gradient(135deg,#4b2414,#24100b);
 border:1px solid #b98a43;color:#ffe08a;padding:16px;
}
.choice strong{color:#ffe08a;font-size:17px}
.choice small{color:#f0d6b0}

/* JACKPOT */
#jackpotFX{
 position:fixed;inset:0;z-index:15;display:none;
 pointer-events:none;overflow:hidden;
 background:radial-gradient(circle,#ffe99b88,#ffb30022 50%,transparent 80%);
}
#jackpotFX.active{display:block;animation:screenFlash 1s ease-in-out 3}
.jack-title{
 position:absolute;top:35%;left:50%;width:100%;
 transform:translate(-50%,-50%) scale(.1);
 font-size:clamp(36px,9vw,90px);
 font-weight:1000;color:#fff5b0;
 -webkit-text-stroke:2px #b36b00;
 text-shadow:0 0 10px #fff,0 0 25px #ffb000,0 0 55px #ff6a00;
 animation:jackZoom 1s cubic-bezier(.15,.8,.25,1) forwards;
}
.jack-sub{
 position:absolute;top:52%;left:50%;width:100%;
 transform:translateX(-50%);font-size:clamp(20px,5vw,38px);
 color:#fff0a0;text-shadow:0 0 20px gold;
 animation:subPop 1s .3s both;
}
.jackpot-score{
 position:absolute;top:65%;left:50%;
 transform:translateX(-50%);
 font-size:clamp(24px,6vw,45px);
 font-weight:bold;color:#fff5a0;
 text-shadow:0 0 20px gold;
 animation:scorePop .8s .5s both;
}
@keyframes jackZoom{
 0%{transform:translate(-50%,-50%) scale(.1) rotate(-8deg);opacity:0}
 60%{transform:translate(-50%,-50%) scale(1.18) rotate(3deg);opacity:1}
 100%{transform:translate(-50%,-50%) scale(1);opacity:1}
}
@keyframes subPop{
 0%{opacity:0;transform:translate(-50%,20px) scale(.5)}
 100%{opacity:1;transform:translate(-50%,0) scale(1)}
}
@keyframes scorePop{
 0%{opacity:0;transform:translateX(-50%) scale(.2)}
 70%{opacity:1;transform:translateX(-50%) scale(1.3)}
 100%{opacity:1;transform:translateX(-50%) scale(1)}
}
@keyframes screenFlash{
 0%,100%{background-color:#ffb30000}
 20%{background-color:#fff2a855}
 50%{background-color:#ffae0033}
}
body.shaking{animation:shake .12s linear 12}
@keyframes shake{
 0%,100%{transform:translate(0,0)}
 25%{transform:translate(5px,-3px)}
 50%{transform:translate(-5px,3px)}
 75%{transform:translate(3px,4px)}
}
.coin{
 position:absolute;top:-50px;font-size:30px;
 animation:coinFall linear forwards;
 filter:drop-shadow(0 0 8px gold);
}
@keyframes coinFall{
 0%{transform:translateY(-10vh) rotate(0);opacity:0}
 10%{opacity:1}
 100%{transform:translateY(120vh) rotate(900deg);opacity:0}
}
.spark{
 position:absolute;width:8px;height:8px;border-radius:50%;
 background:#fff5a0;box-shadow:0 0 15px 5px #ffb000;
 animation:sparkFly 1.5s ease-out forwards;
}
@keyframes sparkFly{
 0%{transform:translate(0,0) scale(1);opacity:1}
 100%{transform:translate(var(--x),var(--y)) scale(0);opacity:0}
}
@media(max-width:500px){
 body{padding:9px}
 h1{font-size:29px}
 .reels{gap:5px;padding:5px}
 .reel{height:115px;border-width:3px}
 .stats{gap:6px}
 .stat strong{font-size:19px}
}
</style>
</head>
<body>
<div class="game">
 <h1>🍀 CLOVER CHAOS 🍀</h1>
 <p class="subtitle">THE INFINITE SLOT CHALLENGE</p>

 <div class="panel">
  <div class="stats">
   <div class="stat"><small>현재 층</small><strong id="floor">1층</strong></div>
   <div class="stat"><small>누적 점수</small><strong id="score">0</strong></div>
   <div class="stat"><small>조커 트리플 확률</small><strong id="joker">5%</strong></div>
   <div class="stat"><small>잭팟 보너스</small><strong id="bonus">5%</strong></div>
  </div>
  <p>이번 스핀 점수 증가: <strong id="gain">+0</strong></p>
  <p>층 클리어 목표: <strong id="target">500</strong></p>
  <div class="progress"><div class="bar" id="bar"></div></div>
  <p id="progressText">0 / 500</p>
 </div>

 <div class="panel" id="slotPanel">
  <div class="reels">
   <div class="reel" id="r0"></div>
   <div class="reel" id="r1"></div>
   <div class="reel" id="r2"></div>
  </div>
  <div id="message">스핀 버튼을 눌러 시작하세요!</div>
  <div id="spinGain">이번 스핀 +0점</div>
  <button class="spin" id="spinBtn" onclick="spin()">🎰 SPIN!</button>
 </div>

 <div class="panel">
  <h3>🎒 보유 아이템</h3>
  <div class="items" id="inventory">아직 아이템이 없습니다.</div>
 </div>

 <div class="panel">
  <h3>📜 게임 기록</h3>
  <div id="log">게임을 시작했습니다.</div>
 </div>
</div>

<div id="jackpotFX">
 <div class="jack-title">MEGA JACKPOT!</div>
 <div class="jack-sub">✨ INCREDIBLE WIN! ✨</div>
 <div class="jackpot-score" id="jackpotScore">+500 POINTS</div>
</div>

<div class="overlay" id="modal">
 <div class="modal">
  <h2 id="modalTitle">층 클리어!</h2>
  <p id="modalText">아이템 하나를 선택하세요.</p>
  <div id="choices"></div>
  <button id="continueBtn" style="display:none" onclick="continueGame()">계속하기</button>
 </div>
</div>

<script>
const symbols=["clover","gem","cherry","star","bell","seven"];
const catalog=[
 {id:"jack",name:"💰 잭팟의 축복",desc:"잭팟 보너스 +3%p",weight:18},
 {id:"purse",name:"👝 황금 주머니",desc:"획득 점수 +30%",weight:18},
 {id:"crown",name:"👑 황금 왕관",desc:"매 스핀 기본 점수 +40",weight:18},
 {id:"charm",name:"🍀 행운의 부적",desc:"잭팟 보너스 +5%p",weight:10},
 {id:"engine",name:"⚙️ 콤보 엔진",desc:"콤보 발동 시 점수 추가 ×2",weight:18},
 {id:"shield",name:"🛡️ 저주의 방패",desc:"조커 확률 증가량 감소",weight:18},
 {id:"seven",name:"7️⃣ 럭키 세븐",desc:"7 심볼 점수 ×2",weight:18},
 {id:"gem",name:"💎 보석 증폭기",desc:"보석 점수 ×3",weight:18},
 {id:"seal",name:"✨ 조커 봉인석",desc:"조커 확률을 0%로 초기화",weight:9}
];

let floor=1,score=0,joker=5,jackBonus=5,combo=0;
let inventory=[],busy=false,pendingClear=false;
const $=id=>document.getElementById(id);
const target=()=>500*Math.pow(10,floor-1);
const has=id=>inventory.some(i=>i.id===id);
const count=id=>inventory.filter(i=>i.id===id).length;

function icon(s){
 const common=`viewBox="0 0 120 120" class="symbol" xmlns="http://www.w3.org/2000/svg"`;
 const wrap=body=>`<svg ${common}>${body}</svg>`;
 if(s==="clover")return wrap(`
 <defs><radialGradient id="cg"><stop stop-color="#d5ff80"/><stop offset=".55" stop-color="#48d500"/><stop offset="1" stop-color="#087b16"/></radialGradient><linearGradient id="gold"><stop stop-color="#fff5a0"/><stop offset=".5" stop-color="#d18a13"/><stop offset="1" stop-color="#fff0a0"/></linearGradient></defs>
 <g stroke="url(#gold)" stroke-width="4">
 <circle cx="43" cy="38" r="25" fill="url(#cg)"/><circle cx="77" cy="38" r="25" fill="url(#cg)"/><circle cx="43" cy="72" r="25" fill="url(#cg)"/><circle cx="77" cy="72" r="25" fill="url(#cg)"/>
 </g><path d="M60 70 Q62 94 91 108" fill="none" stroke="#176c19" stroke-width="9" stroke-linecap="round"/>
 <path d="M30 28 Q40 13 51 28" fill="none" stroke="#d9ff9a" stroke-width="5" stroke-linecap="round"/>`);
 if(s==="gem")return wrap(`
 <defs><linearGradient id="dg" x2="1" y2="1"><stop stop-color="#e8ffff"/><stop offset=".3" stop-color="#29d8ff"/><stop offset=".7" stop-color="#0757ed"/><stop offset="1" stop-color="#041a9b"/></linearGradient></defs>
 <path d="M15 37 L34 14 H86 L106 37 60 108Z" fill="url(#dg)" stroke="#d8ffff" stroke-width="5"/>
 <path d="M15 37H106L60 108Z" fill="#168cff" opacity=".4"/>
 <path d="M34 14L60 108 15 37M86 14L60 108 106 37" fill="none" stroke="#b8f7ff" stroke-width="3"/>
 <path d="M36 23L47 18" stroke="white" stroke-width="6" stroke-linecap="round"/>`);
 if(s==="cherry")return wrap(`
 <defs><radialGradient id="cr"><stop stop-color="#ffaaaa"/><stop offset=".45" stop-color="#ff3030"/><stop offset="1" stop-color="#9c0018"/></radialGradient></defs>
 <path d="M48 53 Q42 17 70 12 Q91 8 93 26" fill="none" stroke="#287a20" stroke-width="7"/>
 <path d="M48 50 Q40 23 31 22" fill="none" stroke="#287a20" stroke-width="6"/>
 <ellipse cx="37" cy="72" rx="25" ry="31" fill="url(#cr)" stroke="#8c0010" stroke-width="3"/>
 <ellipse cx="81" cy="72" rx="25" ry="31" fill="url(#cr)" stroke="#8c0010" stroke-width="3"/>
 <ellipse cx="27" cy="57" rx="7" ry="12" fill="#fff" opacity=".7"/>
 <ellipse cx="71" cy="57" rx="7" ry="12" fill="#fff" opacity=".7"/>`);
 if(s==="star")return wrap(`
 <defs><linearGradient id="sg" x2="0" y2="1"><stop stop-color="#fff8a4"/><stop offset=".45" stop-color="#ffd32d"/><stop offset="1" stop-color="#d16a00"/></linearGradient></defs>
 <path d="M60 5L75 43 115 45 84 71 94 112 60 88 26 112 36 71 5 45 45 43Z" fill="url(#sg)" stroke="#a75c08" stroke-width="5"/>
 <path d="M60 18L68 49 96 49 74 68 82 96 60 79 38 96 46 68 24 49 52 49Z" fill="#fff4a1" opacity=".3"/>
 <path d="M46 31L53 45" stroke="white" stroke-width="5" stroke-linecap="round"/>`);
 if(s==="bell")return wrap(`
 <defs><linearGradient id="bg" x2="1" y2="1"><stop stop-color="#fff3a0"/><stop offset=".4" stop-color="#f6b82b"/><stop offset="1" stop-color="#a95a05"/></linearGradient></defs>
 <path d="M60 12 Q27 15 27 49V78L16 91H104L93 78V49Q93 15 60 12Z" fill="url(#bg)" stroke="#9b5909" stroke-width="5"/>
 <path d="M43 25Q28 38 34 62" fill="none" stroke="#fff7bd" stroke-width="7" stroke-linecap="round"/>
 <path d="M45 95Q60 116 75 95" fill="#d58a0c" stroke="#8b4a00" stroke-width="4"/>
 <circle cx="60" cy="12" r="8" fill="#ffe47a" stroke="#a65b00" stroke-width="3"/>`);
 if(s==="seven")return wrap(`
 <defs><linearGradient id="ng" x2="0" y2="1"><stop stop-color="#ffb1a2"/><stop offset=".35" stop-color="#f52525"/><stop offset="1" stop-color="#9c0010"/></linearGradient></defs>
 <path d="M18 15H108V36L63 108H31L75 43H18Z" fill="url(#ng)" stroke="#ffd45b" stroke-width="7" stroke-linejoin="round"/>
 <path d="M29 24H95" stroke="#fff" stroke-width="5" stroke-linecap="round" opacity=".7"/>
 <path d="M45 89L80 42" stroke="#ffb3a1" stroke-width="5" opacity=".6"/>`);
 return "";
}
function render(s){return s==="joker"?"<span style='font-size:90px'>🃏</span>":icon(s)}
function setReel(i,s){$("r"+i).innerHTML=render(s)}
function log(t){$("log").innerHTML="• "+t+"<br>"+$("log").innerHTML}
function update(){
 $("floor").textContent=floor+"층";
 $("score").textContent=score.toLocaleString();
 $("joker").textContent=joker+"%";
 $("bonus").textContent=jackBonus+"%";
 $("target").textContent=target().toLocaleString();
 $("gain").textContent="+"+($("spinGain").dataset.gain||0);
 $("bar").style.width=Math.min(100,score/target()*100)+"%";
 $("progressText").textContent=score.toLocaleString()+" / "+target().toLocaleString();
 $("inventory").innerHTML=inventory.length?
 inventory.map(i=>`<div class="item">${i.name}</div>`).join(""):"아직 아이템이 없습니다.";
}
function weightedPick(pool){
 let total=pool.reduce((s,x)=>s+x.weight,0),n=Math.random()*total;
 for(const x of pool){n-=x.weight;if(n<=0)return x}
 return pool[pool.length-1];
}
function makeResult(){
 if(Math.random()*100<joker)return ["joker","joker","joker"];
 return Array.from({length:3},()=>Math.random()<.07?"joker":symbols[Math.floor(Math.random()*symbols.length)]);
}
function wait(ms){return new Promise(r=>setTimeout(r,ms))}
async function spin(){
 if(busy||pendingClear)return;
 busy=true;$("spinBtn").disabled=true;
 $("message").textContent="릴이 돌아가는 중...";
 $("spinGain").textContent="이번 스핀 +0점";
 $("spinGain").dataset.gain=0;
 const result=makeResult();
 for(let i=0;i<3;i++){
  for(let k=0;k<10;k++){
   setReel(i,symbols[Math.floor(Math.random()*symbols.length)]);
   await wait(55);
  }
  setReel(i,result[i]);
  await wait(180);
 }
 finish(result);
 busy=false;
 if(!pendingClear)$("spinBtn").disabled=false;
}
function scoreMultiplier(){return 1+count("purse")*.3}
function finish(r){
 // JOKER TRIPLE: 전체 진행 초기화
 if(r.every(x=>x==="joker")){
  score=0;floor=1;joker=5;jackBonus=5;combo=0;
  inventory=[];pendingClear=false;
  update();
  $("message").textContent="🃏 JOKER TRIPLE! 모든 진행 상황 초기화!";
  $("spinGain").textContent="점수 · 층수 · 아이템 초기화!";
  $("spinGain").dataset.gain=0;
  log("조커 트리플! 1층으로 돌아가고 모든 진행 상황이 초기화되었습니다.");
  $("modalTitle").textContent="🃏 JOKER TRIPLE";
  $("modalText").textContent="모든 진행 상황이 초기화되었습니다.";
  $("choices").innerHTML="";
  $("continueBtn").style.display="block";
  $("continueBtn").textContent="다시 시작하기";
  $("modal").style.display="flex";
  return;
 }

 let gain=0;
 const counts={};
 r.filter(x=>x!=="joker").forEach(x=>counts[x]=(counts[x]||0)+1);
 const triple=r.every(x=>x!=="joker"&&x===r[0]);
 const pair=!triple&&Object.values(counts).some(n=>n===2);

 // MEGA JACKPOT
 if(triple){
  combo++;
  gain=100*5;
  if(r[0]==="gem"&&has("gem"))gain*=3;
  if(r[0]==="seven"&&has("seven"))gain*=2;
  if(has("engine"))gain*=2;
  gain=Math.floor((gain+count("crown")*40)*scoreMultiplier());
  score+=gain;
  jackBonus=5;
  $("message").textContent="🎉 MEGA JACKPOT! ×5 BONUS!";
  $("spinGain").textContent="이번 스핀 +"+gain.toLocaleString()+"점";
  $("spinGain").dataset.gain=gain;
  log("MEGA JACKPOT! "+gain.toLocaleString()+"점 획득!");
  pendingClear=true;update();
  showJackpot(gain);
  return;
 }

 // PAIR COMBO: 조커 확률 증가 없음
 if(pair){
  combo++;gain=100;
  jackBonus+=3;
  if(has("engine"))gain*=2;
  $("message").textContent="✨ PAIR COMBO! ×2";
 }else{
  // 일반 스핀일 때만 조커 확률 증가
  joker=Math.min(95,joker+(has("shield")?2:3));
  combo=0;gain=20;
  $("message").textContent="일반 스핀";
 }

 if(r.includes("gem")&&has("gem"))gain*=3;
 if(r.includes("seven")&&has("seven"))gain*=2;
 gain=Math.floor((gain+count("crown")*40)*scoreMultiplier());
 score+=gain;
 $("spinGain").textContent="이번 스핀 +"+gain.toLocaleString()+"점";
 $("spinGain").dataset.gain=gain;
 log(r.map(x=>x==="joker"?"🃏":x).join(" ")+" → +"+gain.toLocaleString()+"점");
 update();
 if(score>=target()){pendingClear=true;showClear()}
}
function showJackpot(gain){
 const fx=$("jackpotFX");
 $("jackpotScore").textContent="+"+gain.toLocaleString()+" POINTS";
 fx.classList.add("active");
 document.body.classList.add("shaking");
 document.querySelectorAll(".reel").forEach(el=>el.classList.add("jackpot-reel"));
 for(let i=0;i<65;i++){
  const coin=document.createElement("div");
  coin.className="coin";
  coin.textContent=["🪙","💰","✨","⭐"][Math.floor(Math.random()*4)];
  coin.style.left=Math.random()*100+"%";
  coin.style.animationDuration=(1.5+Math.random()*2)+"s";
  coin.style.animationDelay=Math.random()*.9+"s";
  fx.appendChild(coin);
 }
 for(let i=0;i<100;i++){
  const s=document.createElement("div");
  s.className="spark";
  s.style.left=(10+Math.random()*80)+"%";
  s.style.top=(15+Math.random()*70)+"%";
  s.style.setProperty("--x",(Math.random()*300-150)+"px");
  s.style.setProperty("--y",(Math.random()*300-150)+"px");
  s.style.animationDelay=Math.random()*.8+"s";
  fx.appendChild(s);
 }
 setTimeout(()=>{
  document.body.classList.remove("shaking");
  document.querySelectorAll(".reel").forEach(el=>el.classList.remove("jackpot-reel"));
  fx.classList.remove("active");
  fx.innerHTML=`
   <div class="jack-title">MEGA JACKPOT!</div>
   <div class="jack-sub">✨ INCREDIBLE WIN! ✨</div>
   <div class="jackpot-score">+${gain.toLocaleString()} POINTS</div>`;
  $("modalTitle").textContent="🏆 MEGA JACKPOT!";
  $("modalText").textContent="축하합니다! 이 층을 무조건 클리어했습니다.";
  $("choices").innerHTML="";
  $("continueBtn").style.display="block";
  $("continueBtn").textContent="층 클리어 보상 받기";
  $("modal").style.display="flex";
 },3500);
}
function showClear(){
 const pool=[...catalog],choices=[];
 while(choices.length<3&&pool.length){
  const item=weightedPick(pool);choices.push(item);
  pool.splice(pool.indexOf(item),1);
 }
 $("modalTitle").textContent="🏆 "+floor+"층 클리어!";
 $("modalText").textContent="보상 아이템 3개 중 하나를 선택하세요.";
 $("choices").innerHTML="";
 choices.forEach(item=>{
  const b=document.createElement("button");
  b.className="choice";
  b.innerHTML=`<strong>${item.name}</strong><br><small>${item.desc} · 가중치 ${item.weight}</small>`;
  b.onclick=()=>chooseItem(item);
  $("choices").appendChild(b);
 });
 $("continueBtn").style.display="none";
 $("modal").style.display="flex";
}
function chooseItem(item){
 inventory.push(item);
 if(item.id==="jack")jackBonus+=3;
 if(item.id==="charm")jackBonus+=5;
 if(item.id==="seal")joker=0;
 log("아이템 획득: "+item.name);
 floor++;combo=0;pendingClear=false;
 $("modal").style.display="none";
 $("message").textContent=floor+"층 도전 시작!";
 $("spinBtn").disabled=false;
 update();
}
function continueGame(){
 if($("modalTitle").textContent.includes("JOKER")){
  $("modal").style.display="none";
  $("spinBtn").disabled=false;
  $("message").textContent="1층부터 다시 시작합니다!";
  update();return;
 }
 $("modal").style.display="none";
 showClear();
}
symbols.forEach((s,i)=>setReel(i,s));
update();
</script>
</body>
</html>
