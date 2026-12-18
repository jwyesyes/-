
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CLOVER CHAOS</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;color:#fff1ce;
 font-family:Arial,"Malgun Gothic",sans-serif;
 background:radial-gradient(ellipse at top,#54251b,#1b0908 70%);
 padding:20px 12px 40px;
}
button{font-family:inherit;cursor:pointer}
.game{max-width:760px;margin:auto}
header{text-align:center;margin:8px 0 22px}
h1{
 color:#ffd36c;font-size:clamp(30px,7vw,48px);
 letter-spacing:4px;margin:0;
 text-shadow:0 0 18px #e8a83288;
}
.subtitle{color:#c99b60;letter-spacing:3px;font-size:12px;margin-top:7px}
.panel{
 background:linear-gradient(145deg,#492019,#2b100e);
 border:1px solid #98602d;border-radius:18px;
 padding:17px;margin-bottom:14px;
 box-shadow:0 8px 24px #0006,inset 0 0 20px #a45a2515;
}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.stat{
 background:#210e0c;border:1px solid #704222;
 border-radius:12px;padding:12px 5px;text-align:center;
}
.stat .name{font-size:11px;color:#cda36e;margin-bottom:7px}
.stat .value{font-size:clamp(17px,4vw,24px);font-weight:bold;color:#ffdc86}

/* 점수판 */
.score-panel{text-align:center;padding:15px 17px}
.gain-area{
 display:block;
 width:100%;
 padding:10px 8px;
 margin:0 auto 8px;
 background:#1c0b09;
 border:1px solid #79502c;
 border-radius:12px;
}
.gain-label{
 display:block;
 color:#f0c77e;
 font-size:13px;
 font-weight:bold;
 margin-bottom:4px;
}
.gain{
 display:block;
 min-height:29px;
 font-size:25px;
 font-weight:900;
 color:#8ff0a2;
 text-shadow:0 0 10px #4bce7255;
}
.gain.zero{color:#e6b98c}
.score-label{color:#cda36e;font-size:13px}
.score{
 font-size:clamp(30px,7vw,42px);
 font-weight:900;color:#ffdb7b;margin:2px 0;
}
.progress-info{
 display:flex;justify-content:space-between;
 font-size:12px;color:#e4c18b;margin:6px 0;
}
.progress{
 height:11px;background:#180a08;border:1px solid #86552d;
 border-radius:20px;overflow:hidden;
}
.progress-fill{
 height:100%;width:0%;
 background:linear-gradient(90deg,#b66a24,#ffdf78);
 transition:width .3s;
}
.reels{
 display:flex;gap:9px;padding:9px;
 background:#170909;border:2px solid #a87936;
 border-radius:18px;
}
.reel{
 flex:1 1 0;min-width:0;height:175px;
 border:4px solid #d9a94b;border-radius:16px;
 background:linear-gradient(145deg,#fff3c9,#d3a254);
 display:flex;align-items:center;justify-content:center;
 overflow:hidden;padding:3px;
 box-shadow:inset 0 0 20px #7c431c,0 0 12px #d9a94b55;
}
.symbol{
 width:100%;height:100%;display:flex;
 align-items:center;justify-content:center;overflow:hidden;
 background:transparent;
}
.symbol svg{display:block;width:100%;height:100%;max-width:100%;max-height:100%}
.symbol .joker{font-size:clamp(55px,12vw,100px);line-height:1}
.reel.spinning .symbol svg,.reel.spinning .symbol .joker{
 animation:symbolRoll .12s linear infinite;
}
@keyframes symbolRoll{
 0%{transform:translateY(-9px)}
 50%{transform:translateY(9px)}
 100%{transform:translateY(-9px)}
}
.controls{text-align:center;margin-top:16px}
.spin-btn{
 width:min(100%,300px);padding:16px 25px;
 border:2px solid #ffe19a;border-radius:14px;
 background:linear-gradient(180deg,#f5c45d,#a85a20);
 color:#381708;font-weight:900;font-size:21px;
 box-shadow:0 5px 0 #693315,0 0 20px #e9a63c33;
}
.spin-btn:active{transform:translateY(3px);box-shadow:0 2px 0 #693315}
.spin-btn:disabled{opacity:.45;cursor:not-allowed}
.hint{font-size:12px;color:#c69b68;margin-top:12px}
.result{
 text-align:center;min-height:35px;
 font-weight:bold;font-size:18px;color:#ffdc86;
 padding:10px 0 0;
}
.log-title{color:#f4cb79;font-weight:bold;margin-bottom:10px}
.log{
 height:125px;overflow-y:auto;
 background:#1c0b09;border:1px solid #60351e;
 border-radius:10px;padding:10px;font-size:12px;
 color:#d9bd92;line-height:1.8;
}
.items{display:flex;flex-wrap:wrap;gap:8px}
.item-chip{
 padding:8px 10px;background:#25100d;
 border:1px solid #95612f;border-radius:10px;
 color:#ffdc86;font-size:12px;
}
.item-chip small{display:block;color:#c8a67c;margin-top:4px}
.section-title{font-weight:bold;color:#f4cb79;margin-bottom:12px}
.modal{
 position:fixed;inset:0;background:#090302dd;
 display:none;align-items:center;justify-content:center;
 z-index:10;padding:18px;
}
.modal.show{display:flex}
.modal-box{
 width:min(100%,540px);background:linear-gradient(145deg,#51251a,#210d0b);
 border:2px solid #d3a14c;border-radius:20px;
 padding:22px;box-shadow:0 0 45px #000;
 text-align:center;
}
.modal-box h2{color:#ffda79;margin:0 0 8px}
.modal-box p{color:#d9b98b;font-size:13px}
.item-options{display:grid;gap:10px;margin-top:18px}
.item-option{
 text-align:left;padding:14px;background:#29100d;
 border:1px solid #a87539;border-radius:12px;color:#ffe5a8;
}
.item-option:hover{background:#542719;border-color:#ffdc86}
.item-option strong{display:block;font-size:16px;margin-bottom:6px}
.item-option span{font-size:12px;color:#d6b68b}
.close-btn{
 margin-top:16px;padding:11px 22px;border-radius:10px;
 background:#a65e2c;color:#fff0c5;border:1px solid #e5b86b;
 font-weight:bold;
}
#jackpotFx{
 position:fixed;inset:0;pointer-events:none;z-index:20;
 display:none;align-items:center;justify-content:center;
 background:#ffcb3b22;
}
#jackpotFx.show{display:flex;animation:flash .45s ease-in-out 4}
#jackpotFx span{
 font-size:clamp(35px,9vw,70px);font-weight:1000;
 color:#fff2a4;text-align:center;
 text-shadow:0 0 15px #ffb000,0 0 40px #ff7200;
 animation:jackpotText .45s ease-in-out infinite alternate;
}
@keyframes jackpotText{from{transform:scale(1)}to{transform:scale(1.12)}}
@keyframes flash{50%{background:#ffcf4b66}}
.shake{animation:shake .4s}
@keyframes shake{
 0%,100%{transform:translateX(0)}
 20%{transform:translateX(-7px)}
 40%{transform:translateX(7px)}
 60%{transform:translateX(-5px)}
 80%{transform:translateX(5px)}
}
@media(max-width:500px){
 body{padding:12px 9px 30px}
 .panel{padding:13px}
 .score-panel{padding:10px 13px}
 .reel{height:125px;border-width:3px;padding:1px}
 .stats{gap:5px}
 .stat{padding:10px 3px}
}
</style>
</head>
<body>
<div class="game">
<header>
 <h1>CLOVER CHAOS</h1>
 <div class="subtitle">LUCK · COMBO · INFINITY</div>
</header>

<div class="panel stats">
 <div class="stat"><div class="name">현재 층</div><div class="value" id="floor">1층</div></div>
 <div class="stat"><div class="name">조커 트리플 확률</div><div class="value" id="joker">5%</div></div>
 <div class="stat"><div class="name">잭팟 보너스</div><div class="value" id="jackBonus">5%</div></div>
</div>

<div class="panel score-panel">
 <div class="gain-area" id="gainArea">
  <span class="gain-label">이번 스핀 획득 점수</span>
  <span class="gain" id="gain">+0점</span>
 </div>
 <div class="score-label">누적 점수</div>
 <div class="score" id="score">0</div>
 <div class="progress-info">
  <span>층 진행도</span>
  <span id="progressText">0 / 500</span>
 </div>
 <div class="progress"><div class="progress-fill" id="progressFill"></div></div>
</div>

<div class="panel">
 <div class="reels" id="reels">
  <div class="reel"><div class="symbol" id="r0"></div></div>
  <div class="reel"><div class="symbol" id="r1"></div></div>
  <div class="reel"><div class="symbol" id="r2"></div></div>
 </div>
 <div class="result" id="result">행운을 시험해 보세요!</div>
 <div class="controls">
  <button class="spin-btn" id="spinBtn" onclick="spin()">SPIN</button>
  <div class="hint">일반 심볼 3개 일치 시 MEGA JACKPOT!</div>
 </div>
</div>

<div class="panel">
 <div class="section-title">보유 아이템</div>
 <div class="items" id="items">
  <span style="color:#a98a67;font-size:13px">아직 아이템이 없습니다.</span>
 </div>
</div>

<div class="panel">
 <div class="log-title">게임 기록</div>
 <div class="log" id="log"></div>
</div>
</div>

<div class="modal" id="itemModal">
 <div class="modal-box">
  <h2>층 클리어!</h2>
  <p>보상 아이템 하나를 선택하세요.</p>
  <div class="item-options" id="itemOptions"></div>
 </div>
</div>

<div class="modal" id="jokerModal">
 <div class="modal-box">
  <h2>🃏 JOKER TRIPLE!</h2>
  <p>조커 트리플이 발생했습니다. 모든 진행 상황과 아이템이 초기화됩니다.</p>
  <button class="close-btn" onclick="closeJoker()">다시 시작</button>
 </div>
</div>

<div id="jackpotFx"><span>✨ MEGA<br>JACKPOT! ✨</span></div>

<script>
const $=id=>document.getElementById(id);
const symbols=["clover","gem","cherry","star","bell","seven"];

const artwork={
clover:`<svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
<path d="M59 58 C15 50 23 12 43 18 C55 20 59 36 60 43 C62 27 79 11 92 23 C110 40 89 59 67 61 C92 63 99 84 82 94 C68 102 59 84 59 70 C54 93 34 104 23 88 C10 70 34 58 59 58Z" fill="#168d45" stroke="#075b2b" stroke-width="4"/>
<path d="M60 66 Q59 93 43 108" stroke="#176d37" stroke-width="7" fill="none" stroke-linecap="round"/>
<path d="M45 29 Q53 38 51 46 M83 30 Q75 42 70 46" stroke="#a4f58a" stroke-width="4" fill="none" stroke-linecap="round"/>
</svg>`,
gem:`<svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
<path d="M25 15 L95 15 L113 48 L60 109 L7 48Z" fill="#24c9dc" stroke="#087b9b" stroke-width="5"/>
<path d="M25 15 L60 48 L7 48Z" fill="#a4f9ff"/><path d="M95 15 L60 48 L113 48Z" fill="#1495cb"/>
<path d="M25 15 L95 15 L60 48Z" fill="#67e9ed"/><path d="M7 48 L60 48 L60 109Z" fill="#1595c0"/>
<path d="M113 48 L60 48 L60 109Z" fill="#65eff1"/>
</svg>`,
cherry:`<svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
<path d="M59 49 Q56 13 83 13 Q98 14 101 25" stroke="#267b35" stroke-width="7" fill="none" stroke-linecap="round"/>
<path d="M59 49 Q54 20 34 22 Q21 22 18 34" stroke="#267b35" stroke-width="6" fill="none" stroke-linecap="round"/>
<path d="M57 45 Q38 57 35 75" stroke="#267b35" stroke-width="5" fill="none"/>
<circle cx="32" cy="78" r="25" fill="#e92335" stroke="#a60b20" stroke-width="4"/>
<circle cx="83" cy="78" r="25" fill="#e92335" stroke="#a60b20" stroke-width="4"/>
<ellipse cx="23" cy="67" rx="7" ry="10" fill="#ff8991"/>
<ellipse cx="74" cy="67" rx="7" ry="10" fill="#ff8991"/>
</svg>`,
star:`<svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
<path d="M60 5 L74 43 L115 44 L83 70 L94 112 L60 87 L26 112 L37 70 L5 44 L46 43Z" fill="#ffdf47" stroke="#d18b18" stroke-width="5"/>
<path d="M60 20 L69 49 L99 50 L75 68 L83 97 L60 80Z" fill="#fff5a1"/>
</svg>`,
bell:`<svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
<path d="M60 13 C37 13 30 33 30 55 L25 83 L15 94 L105 94 L95 83 L90 55 C90 33 83 13 60 13Z" fill="#ffcb36" stroke="#a76a13" stroke-width="5"/>
<path d="M43 27 Q34 42 38 59" stroke="#fff0a0" stroke-width="7" fill="none" stroke-linecap="round"/>
<path d="M48 101 Q60 119 72 101" fill="#e99a20" stroke="#9e5b12" stroke-width="4"/>
<circle cx="60" cy="14" r="8" fill="#fff0a0" stroke="#a76a13" stroke-width="3"/>
</svg>`,
seven:`<svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
<path d="M20 20 L100 20 L100 39 L62 105 L37 105 L75 41 L20 41Z" fill="#ed293d" stroke="#9d1023" stroke-width="5" stroke-linejoin="round"/>
<path d="M29 27 L83 27" stroke="#ffb3ad" stroke-width="5" stroke-linecap="round"/>
</svg>`
};

function render(s){
 if(s==="joker")return `<div class="joker">🃏</div>`;
 return artwork[s]||"";
}
function setReel(i,s){$("r"+i).innerHTML=render(s)}

let score=0,floor=1,joker=5,jackBonus=5;
let spinning=false,combo=0,items=[];
let pendingClear=false;

const itemData=[
 {id:"jack",name:"💰 잭팟의 축복",desc:"잭팟 보너스 +3%p",weight:18},
 {id:"purse",name:"👝 황금 주머니",desc:"획득 점수 +30%",weight:18},
 {id:"crown",name:"👑 황금 왕관",desc:"매 스핀 기본 점수 +40",weight:18},
 {id:"charm",name:"🍀 행운의 부적",desc:"잭팟 보너스 +5%p",weight:10},
 {id:"engine",name:"⚙️ 콤보 엔진",desc:"콤보 점수 추가 ×2",weight:18},
 {id:"shield",name:"🛡️ 저주의 방패",desc:"조커 확률 증가량이 +2%p로 변경",weight:18},
 {id:"seven",name:"7️⃣ 럭키 세븐",desc:"7 심볼 점수 ×2",weight:18},
 {id:"gem",name:"💎 보석 증폭기",desc:"보석 점수 ×3",weight:18},
 {id:"seal",name:"✨ 조커 봉인석",desc:"조커 확률을 0%로 초기화",weight:9}
];

function count(id){return items.filter(x=>x===id).length}
function has(id){return count(id)>0}
function target(){return 500*Math.pow(10,floor-1)}
function fmt(n){return Math.floor(n).toLocaleString("ko-KR")}

function update(){
 $("floor").textContent=floor+"층";
 $("score").textContent=fmt(score);
 $("joker").textContent=joker+"%";
 $("jackBonus").textContent=jackBonus+"%";
 $("progressText").textContent=fmt(score)+" / "+fmt(target());
 $("progressFill").style.width=Math.min(100,score/target()*100)+"%";

 if(items.length===0){
  $("items").innerHTML='<span style="color:#a98a67;font-size:13px">아직 아이템이 없습니다.</span>';
 }else{
  $("items").innerHTML=items.map(id=>{
   let x=itemData.find(a=>a.id===id);
   return `<div class="item-chip">${x.name}<small>${x.desc}</small></div>`;
  }).join("");
 }
}

function setGain(amount){
 const el=$("gain");
 if(!el)return;
 el.textContent=(amount>0?"+":"")+fmt(amount)+"점";
 el.classList.toggle("zero",amount===0);
}

function log(msg){
 const box=$("log");
 const line=document.createElement("div");
 line.textContent="› "+msg;
 box.prepend(line);
}
function wait(ms){return new Promise(resolve=>setTimeout(resolve,ms))}

function makeResult(){
 if(Math.random()*100<joker)return ["joker","joker","joker"];
 return Array.from({length:3},()=>{
  if(Math.random()<0.07)return "joker";
  return symbols[Math.floor(Math.random()*symbols.length)];
 });
}
function randomSymbol(){
 return Math.random()<0.07?"joker":symbols[Math.floor(Math.random()*symbols.length)];
}

async function spin(){
 if(spinning||pendingClear)return;
 spinning=true;
 $("spinBtn").disabled=true;
 setGain(0);
 $("result").textContent="릴이 돌아가는 중...";
 const result=makeResult();

 for(let i=0;i<3;i++){
  const reel=$("r"+i).parentElement;
  reel.classList.add("spinning");
  for(let j=0;j<10;j++){
   setReel(i,randomSymbol());
   await wait(55);
  }
  setReel(i,result[i]);
  reel.classList.remove("spinning");
  await wait(180);
 }
 finish(result);
}

function getBaseScore(result){
 let gain=100+count("crown")*40;
 if(result.includes("seven")&&has("seven"))gain*=2;
 if(result.includes("gem")&&has("gem"))gain*=3;
 gain*=1+count("purse")*0.3;
 return Math.floor(gain);
}

function finish(result){
 let counts={};
 result.forEach(s=>counts[s]=(counts[s]||0)+1);

 if(result.every(s=>s==="joker")){
  setGain(0);
  score=0;floor=1;joker=5;jackBonus=5;combo=0;items=[];
  $("result").textContent="🃏 JOKER TRIPLE! 모든 진행 상황 초기화!";
  log("조커 트리플! 점수, 층, 아이템이 초기화되었습니다.");
  update();
  spinning=false;
  $("spinBtn").disabled=false;
  $("jokerModal").classList.add("show");
  return;
 }

 const triple=Object.entries(counts).find(([s,n])=>s!=="joker"&&n===3);
 if(triple){
  let gain=500+count("crown")*40;
  gain*=1+count("purse")*0.3;
  if(triple[0]==="seven"&&has("seven"))gain*=2;
  if(triple[0]==="gem"&&has("gem"))gain*=3;
  if(has("engine"))gain*=2;
  gain=Math.floor(gain);
  score+=gain;
  setGain(gain);
  jackBonus=5;
  combo=0;
  $("result").textContent="✨ MEGA JACKPOT! +"+fmt(gain)+"점";
  log("MEGA JACKPOT! "+fmt(gain)+"점 획득!");
  showJackpot();
  update();
  spinning=false;
  $("spinBtn").disabled=false;
  clearFloor(true);
  return;
 }

 const pair=Object.entries(counts).find(([s,n])=>s!=="joker"&&n===2);
 if(pair){
  let gain=getBaseScore(result)*2;
  if(has("engine"))gain*=2;
  gain=Math.floor(gain);
  score+=gain;
  setGain(gain);
  combo++;
  jackBonus=Math.min(100,jackBonus+3);
  $("result").textContent="🔥 PAIR COMBO! +"+fmt(gain)+"점";
  log("페어 콤보! "+fmt(gain)+"점 획득. 잭팟 보너스 +3%p");
 }else{
  let gain=getBaseScore(result);
  score+=gain;
  setGain(gain);
  combo=0;
  joker=Math.min(95,joker+(has("shield")?2:3));
  $("result").textContent="+"+fmt(gain)+"점 획득!";
  log("일반 스핀: "+fmt(gain)+"점 획득. 조커 확률 증가!");
 }

 update();
 spinning=false;
 $("spinBtn").disabled=false;
 if(score>=target())clearFloor(false);
}

function showJackpot(){
 const fx=$("jackpotFx");
 fx.classList.add("show");
 document.body.classList.add("shake");
 setTimeout(()=>{
  fx.classList.remove("show");
  document.body.classList.remove("shake");
 },1800);
}

function clearFloor(isMega){
 if(pendingClear)return;
 pendingClear=true;
 const cleared=floor;
 floor++;
 combo=0;
 log(cleared+"층 클리어! "+floor+"층에 도전합니다.");
 update();
 showItemChoices();
}

function weightedPick(pool){
 const total=pool.reduce((sum,x)=>sum+x.weight,0);
 let r=Math.random()*total;
 for(const x of pool){
  r-=x.weight;
  if(r<0)return x;
 }
 return pool[pool.length-1];
}

function showItemChoices(){
 let pool=itemData.filter(item=>!has(item.id));
 if(pool.length===0)pool=[...itemData];

 const choices=[];
 while(choices.length<3&&pool.length){
  const chosen=weightedPick(pool);
  choices.push(chosen);
  pool.splice(pool.indexOf(chosen),1);
 }

 $("itemOptions").innerHTML="";
 choices.forEach(item=>{
  const btn=document.createElement("button");
  btn.className="item-option";
  btn.innerHTML=`<strong>${item.name}</strong><span>${item.desc}</span>`;
  btn.onclick=()=>chooseItem(item);
  $("itemOptions").appendChild(btn);
 });
 $("itemModal").classList.add("show");
}

function chooseItem(item){
 items.push(item.id);
 if(item.id==="jack")jackBonus=Math.min(100,jackBonus+3);
 if(item.id==="charm")jackBonus=Math.min(100,jackBonus+5);
 if(item.id==="seal")joker=0;
 log("아이템 획득: "+item.name);
 $("itemModal").classList.remove("show");
 pendingClear=false;
 update();
 $("result").textContent=item.name+" 획득!";
}

function closeJoker(){
 $("jokerModal").classList.remove("show");
 $("result").textContent="다시 시작합니다. 행운을 빌어요!";
}

function init(){
 symbols.forEach((s,i)=>setReel(i,s));
 update();
 setGain(0);
 log("CLOVER CHAOS 시작!");
 log("1층 목표 점수: 500점");
}
init();
</script>
</body>
</html>
