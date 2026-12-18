
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CLOVER CHAOS</title>
<style>
*{box-sizing:border-box}
body{
  margin:0;min-height:100vh;color:#fff0c4;
  font-family:Arial,sans-serif;
  background:radial-gradient(circle at top,#542323,#160909 65%,#080303);
  text-align:center;padding:22px;
}
h1{color:#ffd76a;font-size:38px;text-shadow:0 0 18px #ffb52e}
.subtitle{color:#d7b98b;margin-top:-18px}
.game{max-width:760px;margin:auto}
.panel{
  background:linear-gradient(145deg,#351414,#180909);
  border:2px solid #a87936;border-radius:18px;
  padding:18px;margin:16px auto;
  box-shadow:0 0 18px #0008;
}
.stats{
  display:grid;grid-template-columns:repeat(2,1fr);gap:10px
}
.stat{background:#241010;border:1px solid #78502c;padding:12px;border-radius:12px}
.stat small{display:block;color:#c6a77b;margin-bottom:5px}
.stat strong{font-size:23px;color:#ffdc7b}
.reels{display:flex;justify-content:center;gap:12px;margin:24px 0}
.reel{
  width:105px;height:110px;border:3px solid #d9a94b;
  border-radius:15px;background:linear-gradient(#fff0c4,#d5a95e);
  color:#281208;font-size:52px;display:grid;place-items:center;
  box-shadow:inset 0 0 15px #7c431c;
}
button{
  border:0;border-radius:12px;padding:13px 22px;
  background:linear-gradient(135deg,#ffdc72,#b87920);
  color:#291305;font-weight:bold;font-size:16px;cursor:pointer;
  margin:5px;transition:.15s;
}
button:hover{filter:brightness(1.15);transform:translateY(-2px)}
button:disabled{opacity:.45;cursor:not-allowed;transform:none}
.spin{font-size:21px;padding:16px 45px}
.progress{height:18px;background:#160909;border-radius:20px;overflow:hidden;margin-top:10px}
.bar{height:100%;width:0;background:linear-gradient(90deg,#a76a19,#ffe27c);transition:width .3s}
#message{min-height:30px;color:#ffdf83;font-weight:bold;font-size:19px}
#spinGain{color:#8cff9a;font-size:17px;margin-top:8px}
#log{height:125px;overflow:auto;text-align:left;font-size:13px;color:#d6bd99;line-height:1.8}
.items{display:flex;flex-wrap:wrap;justify-content:center;gap:8px}
.item{background:#291313;border:1px solid #9b6c34;border-radius:10px;padding:10px;color:#ffe08a}
.item small{display:block;color:#f0d6b0;margin-top:4px}
.overlay{
  position:fixed;inset:0;background:#000d;display:none;
  align-items:center;justify-content:center;padding:18px;z-index:5
}
.modal{
  max-width:560px;width:100%;background:linear-gradient(145deg,#481919,#180707);
  border:3px solid #d5a64a;border-radius:20px;padding:24px;
  box-shadow:0 0 35px #ffb52e55
}
.choice{
  display:block;width:100%;margin:12px 0;text-align:left;
  background:linear-gradient(135deg,#4b2414,#24100b);
  border:1px solid #b98a43;color:#ffe08a;padding:16px
}
.choice strong{color:#ffe08a!important;font-size:17px}
.choice small{color:#f0d6b0!important}
@keyframes flash{0%,100%{filter:brightness(1)}50%{filter:brightness(2)}}
.jackpot{animation:flash .5s 3}
@media(max-width:500px){
  body{padding:10px}
  h1{font-size:30px}
  .reel{width:85px;height:90px;font-size:43px}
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

  <div class="panel">
    <div class="reels">
      <div class="reel" id="r0">🍀</div>
      <div class="reel" id="r1">💎</div>
      <div class="reel" id="r2">7️⃣</div>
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

<div class="overlay" id="modal">
  <div class="modal">
    <h2 id="modalTitle">층 클리어!</h2>
    <p id="modalText">아이템 하나를 선택하세요.</p>
    <div id="choices"></div>
    <button id="continueBtn" style="display:none" onclick="continueGame()">계속하기</button>
  </div>
</div>

<script>
const symbols = ["🍀","💎","🍒","⭐","🔔","7️⃣"];
const catalog = [
  {id:"jack",name:"💰 잭팟의 축복",desc:"잭팟 보너스 +3%p",weight:18},
  {id:"purse",name:"👝 황금 주머니",desc:"획득 점수 +30%",weight:18},
  {id:"crown",name:"👑 황금 왕관",desc:"매 스핀 기본 점수 +40",weight:18},
  {id:"charm",name:"🍀 행운의 부적",desc:"잭팟 보너스 +5%p",weight:10},
  {id:"engine",name:"⚙️ 콤보 엔진",desc:"콤보 발동 시 점수 추가 ×2",weight:18},
  {id:"shield",name:"🛡️ 저주의 방패",desc:"조커 확률 상승량 감소",weight:18},
  {id:"seven",name:"7️⃣ 럭키 세븐",desc:"7 심볼 점수 ×2",weight:18},
  {id:"gem",name:"💎 보석 증폭기",desc:"보석 점수 ×3",weight:18},
  {id:"seal",name:"✨ 조커 봉인석",desc:"조커 확률을 0%로 초기화",weight:9}
];

let floor=1,score=0,joker=5,jackBonus=5,combo=0;
let inventory=[],busy=false,pendingClear=false;

const $=id=>document.getElementById(id);
const target=()=>500*Math.pow(10,floor-1);

function log(text){
  const box=$("log");
  box.innerHTML="• "+text+"<br>"+box.innerHTML;
}
function update(){
  $("floor").textContent=floor+"층";
  $("score").textContent=score.toLocaleString();
  $("joker").textContent=joker+"%";
  $("bonus").textContent=jackBonus+"%";
  $("target").textContent=target().toLocaleString();
  $("gain").textContent="+"+($("spinGain").dataset.gain||0);
  const pct=Math.min(100,score/target()*100);
  $("bar").style.width=pct+"%";
  $("progressText").textContent=score.toLocaleString()+" / "+target().toLocaleString();
  $("inventory").innerHTML=inventory.length
    ?inventory.map(i=>`<div class="item">${i.name}</div>`).join("")
    :"아직 아이템이 없습니다.";
}
function weightedPick(pool){
  let total=pool.reduce((s,x)=>s+x.weight,0);
  let n=Math.random()*total;
  for(const x of pool){n-=x.weight;if(n<=0)return x;}
  return pool[pool.length-1];
}
function makeResult(){
  if(Math.random()*100<joker)return ["🃏","🃏","🃏"];
  return Array.from({length:3},()=>Math.random()<.07?"🃏":symbols[Math.floor(Math.random()*symbols.length)]);
}
function wait(ms){return new Promise(r=>setTimeout(r,ms));}

async function spin(){
  if(busy||pendingClear)return;
  busy=true;$("spinBtn").disabled=true;
  $("message").textContent="릴이 돌아가는 중...";
  $("spinGain").textContent="이번 스핀 +0점";
  $("spinGain").dataset.gain=0;

  const result=makeResult();
  for(let i=0;i<3;i++){
    for(let k=0;k<9;k++){
      $( "r"+i).textContent=symbols[Math.floor(Math.random()*symbols.length)];
      await wait(55);
    }
    $("r"+i).textContent=result[i];
    await wait(180);
  }
  finish(result);
  busy=false;
  if(!pendingClear)$("spinBtn").disabled=false;
}
function finish(r){
  if(r.every(x=>x==="🃏")){
    score=0;floor=1;joker=5;jackBonus=5;combo=0;inventory=[];
    pendingClear=false;
    update();
    $("message").textContent="🃏 JOKER TRIPLE! 모든 진행 상황이 초기화되었습니다!";
    $("spinGain").textContent="점수, 층수, 아이템 초기화!";
    log("조커 트리플! 1층으로 돌아가고 모든 진행 상황이 초기화되었습니다.");
    $("modalTitle").textContent="🃏 JOKER TRIPLE";
    $("modalText").textContent="조커 트리플 패널티! 모든 진행 상황이 초기화되었습니다.";
    $("choices").innerHTML="";
    $("continueBtn").style.display="block";
    $("modal").style.display="flex";
    return;
  }

  joker=Math.min(95,joker+(inventory.some(i=>i.id==="shield")?2:3));
  let gain=0;
  const counts={};
  r.filter(x=>x!=="🃏").forEach(x=>counts[x]=(counts[x]||0)+1);
  const triple=r.every(x=>x!=="🃏"&&x===r[0]);
  const pair=!triple&&Object.values(counts).some(n=>n===2);

  if(triple){
    combo++;
    gain=500;
    if(r[0]==="💎"&&inventory.some(i=>i.id==="gem"))gain*=3;
    if(r[0]==="7️⃣"&&inventory.some(i=>i.id==="seven"))gain*=2;
    if(inventory.some(i=>i.id==="engine"))gain*=2;
    gain=Math.floor(gain*scoreMultiplier());
    score+=gain;
    jackBonus=5;
    $("message").textContent="🎉 MEGA JACKPOT! ×5 BONUS!";
    $("spinGain").textContent="이번 스핀 +"+gain.toLocaleString()+"점";
    $("spinGain").dataset.gain=gain;
    log("MEGA JACKPOT! "+gain.toLocaleString()+"점 획득!");
    pendingClear=true;
    update();
    $("message").classList.add("jackpot");
    showJackpot();
    return;
  }

  if(pair){
    combo++;
    gain=100;
    if(inventory.some(i=>i.id==="engine"))gain*=2;
    jackBonus+=3;
    $("message").textContent="✨ PAIR COMBO! ×2";
  }else{
    combo=0;
    gain=20;
    $("message").textContent="일반 스핀";
  }

  if(r.includes("💎")&&inventory.some(i=>i.id==="gem"))gain*=3;
  if(r.includes("7️⃣")&&inventory.some(i=>i.id==="seven"))gain*=2;
  gain=Math.floor((gain+inventory.filter(i=>i.id==="crown").length*40)*scoreMultiplier());
  score+=gain;

  $("spinGain").textContent="이번 스핀 +"+gain.toLocaleString()+"점";
  $("spinGain").dataset.gain=gain;
  log(r.join(" ")+" → +"+gain.toLocaleString()+"점");
  update();

  if(score>=target()){
    pendingClear=true;
    showClear();
  }
}
function scoreMultiplier(){
  return 1+inventory.filter(i=>i.id==="purse").length*.3;
}
function showJackpot(){
  $("modalTitle").textContent="🎉 MEGA JACKPOT!";
  $("modalText").textContent="잭팟 트리플 성공! 층 클리어 보상을 받을 수 있습니다.";
  $("choices").innerHTML="";
  $("continueBtn").style.display="block";
  $("continueBtn").textContent="층 클리어 보상 받기";
  $("modal").style.display="flex";
}
function showClear(){
  const pool=[...catalog];
  const choices=[];
  while(choices.length<3&&pool.length){
    const item=weightedPick(pool);
    choices.push(item);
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
  floor++;
  combo=0;
  pendingClear=false;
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
    update();
    return;
  }
  $("modal").style.display="none";
  showClear();
}
update();
</script>
</body>
</html>
