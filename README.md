# neon-music-studio
Description NEON MUSIC STUDIO - 霓虹未來音樂畫室 Visibility
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>NEON MUSIC STUDIO｜霓虹音樂猜歌派對</title>
<style>
:root{--bg:#11101b;--panel:#201d32;--panel2:#292440;--cyan:#25d9e8;--pink:#ed4ca7;--purple:#9c72ff;--text:#f5f2ff;--muted:#b7b0cc;--green:#69e6a6}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% 0,#34245b 0,#171426 48%,#0d0c15 100%);color:var(--text);font-family:system-ui,"Noto Sans TC",sans-serif;min-height:100vh}
button,input,select{font:inherit}button{border:0;border-radius:12px;padding:11px 16px;color:#11101b;background:linear-gradient(110deg,var(--cyan),#8cf1ef);font-weight:800;cursor:pointer;transition:.18s}button:hover{transform:translateY(-2px);filter:brightness(1.08)}button.secondary{background:#39334f;color:var(--text);border:1px solid #62577e}button.pink{background:linear-gradient(110deg,var(--pink),#ff9acb);color:#250d20}button:disabled{opacity:.4;cursor:not-allowed;transform:none}
header{padding:24px 16px 10px;text-align:center}h1{margin:0;font-size:clamp(25px,5vw,42px);letter-spacing:1px;text-shadow:0 0 20px #a45cff}header p{color:var(--muted);margin:7px 0 0}.wrap{width:min(1120px,94vw);margin:18px auto 50px}.panel{background:linear-gradient(145deg,#211e35ee,#171524f5);border:1px solid #554875;border-radius:20px;padding:20px;box-shadow:0 12px 40px #0005}.hidden{display:none!important}.row{display:flex;gap:12px;align-items:center;flex-wrap:wrap}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:14px}.field{display:flex;flex-direction:column;gap:7px;flex:1;min-width:160px}label,.muted{color:var(--muted);font-size:14px}input,select{background:#12111e;border:1px solid #51476d;border-radius:10px;padding:11px;color:white;min-width:0;width:100%}
h2{margin:0 0 14px;font-size:22px}h3{margin:0 0 10px}.mode{padding:20px;border:1px solid #594c79;border-radius:16px;background:#28233d}.mode .emoji{font-size:36px}.mode p{color:var(--muted);min-height:48px}.topbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:14px}.pill{border:1px solid #5a5077;background:#292440;border-radius:999px;padding:7px 12px;color:#e8e0ff;font-size:14px}.timer{font-size:26px;font-weight:900;color:var(--cyan);text-shadow:0 0 15px #25d9e877}.players{display:flex;gap:8px;flex-wrap:wrap}.player{background:#2b2641;border:1px solid #51476d;padding:8px 11px;border-radius:12px}.player.active{border-color:var(--pink);box-shadow:0 0 14px #ed4ca766}.player b{color:var(--cyan)}.playgrid{display:grid;grid-template-columns:minmax(0,1fr) 270px;gap:14px}.canvasbox{background:#fff;border-radius:14px;overflow:hidden;position:relative;min-height:330px}canvas{display:block;width:100%;height:100%;min-height:330px;touch-action:none;cursor:crosshair}.side{display:flex;flex-direction:column;gap:12px}.toolrow{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.toolrow button{padding:8px 12px}.answer{font-size:clamp(24px,4vw,38px);letter-spacing:8px;text-align:center;color:var(--cyan);font-weight:900;padding:16px;background:#11101d;border:1px dashed #6d5d94;border-radius:14px;margin:14px 0}.feedback{min-height:28px;color:var(--green);font-weight:700}.hint{background:#171524;border-radius:12px;padding:12px;color:#ded7f3}.scoretable{width:100%;border-collapse:collapse}.scoretable td,.scoretable th{padding:10px;border-bottom:1px solid #49415f;text-align:left}.scoretable th{color:var(--cyan)}.big{font-size:28px;font-weight:900;color:var(--pink)}.small{font-size:12px;color:var(--muted)}footer{text-align:center;color:#8e87a5;padding:20px;font-size:12px}
@media(max-width:760px){.playgrid{grid-template-columns:1fr}.canvasbox,canvas{min-height:280px}.side{display:grid;grid-template-columns:1fr 1fr}.side .full{grid-column:1/-1}}
</style></head>
<body>
<header><h1>✦ NEON MUSIC STUDIO ✦</h1><p>霓虹未來音樂畫室・畫圖猜歌 × 拼字猜歌</p></header>
<main class="wrap">
<section id="setup" class="panel">
<h2>🎮 建立遊戲</h2>
<div class="grid">
<div class="field"><label>遊戲模式</label><select id="mode"><option value="draw">🎨 畫圖猜歌</option><option value="spell">🔤 拼字猜歌</option></select></div>
<div class="field"><label>每回合時間</label><select id="duration"><option value="60">60 秒</option><option value="90" selected>90 秒</option><option value="120">120 秒</option></select></div>
<div class="field"><label>每位玩家出題回合數</label><select id="rounds"><option>1</option><option selected>2</option><option>3</option></select></div>
</div>
<div class="field" style="margin:18px 0"><label>玩家暱稱（至少 2 人，以逗號分隔）</label><input id="names" value="玩家 1,玩家 2,玩家 3" placeholder="例如：小明,小美,阿哲"></div>
<div class="row"><button id="start">開始遊戲</button><span class="muted">建議 3～6 人，同一台裝置輪流遊玩。</span></div>
<div class="hint" style="margin-top:16px">遊戲規則：每題由當回合玩家擔任出題者；第一位猜對的玩家獲得 1 分。畫圖模式只有出題者能看到答案，拼字模式則由當回合玩家解題。回合結束會公布答案並輪替。</div>
</section>

<section id="game" class="hidden">
<div class="topbar panel">
<div><div class="small">CURRENT ROUND</div><b id="roundLabel">第 1 回合</b>　<span class="pill" id="modeLabel">畫圖猜歌</span></div>
<div class="timer" id="timer">01:30</div>
<button class="secondary" id="quit">結束遊戲</button>
</div>
<div class="panel" style="margin-bottom:14px"><div class="row" style="justify-content:space-between"><b>玩家狀態</b><span class="muted" id="turnLabel"></span></div><div class="players" id="players"></div></div>
<div id="drawView" class="panel">
<div class="topbar"><div><h2>🎨 音樂畫布</h2><span class="muted" id="artistLabel"></span></div><div class="pill" id="secret">秘密題目：—</div></div>
<div class="playgrid"><div><div class="canvasbox"><canvas id="board" width="900" height="520"></canvas></div>
<div class="toolrow"><label>顏色 <input type="color" id="color" value="#222222" style="width:48px;padding:2px;height:38px;vertical-align:middle"></label><label>粗細 <input type="range" id="size" min="2" max="28" value="7" style="width:110px;vertical-align:middle"></label><button class="secondary" id="eraser">橡皮擦</button><button class="secondary" id="undo">復原</button><button class="secondary" id="clear">清空</button></div></div>
<aside class="side"><div class="hint"><b>猜歌答案</b><p class="small">猜題玩家請輸入歌曲名稱。出題者不可猜題。</p><input id="drawGuess" placeholder="輸入歌曲名稱"><button id="drawSubmit" style="width:100%;margin-top:8px">送出答案</button><div class="feedback" id="drawFeedback"></div></div><div class="hint"><b>出題者提示</b><p id="artistHint" class="small">請用圖畫表達歌曲，不可寫出歌名或歌詞。</p><button class="pink" id="skip" style="width:100%">跳過本題</button></div></aside></div>
</div>
<div id="spellView" class="panel hidden">
<div class="topbar"><h2>🔤 拼字猜歌挑戰</h2><span class="pill" id="spellPlayer"></span></div>
<p class="muted">根據提示，將打亂的字重新排列，輸入正確歌曲名稱。</p><div class="hint" id="spellHint"></div><div class="answer" id="scrambled"></div>
<div class="field"><label>你的答案</label><input id="spellGuess" placeholder="輸入完整歌曲名稱"></div><div class="row" style="margin-top:12px"><button id="spellSubmit">確認答案</button><button class="secondary" id="spellPass">跳過本題</button></div><div class="feedback" id="spellFeedback"></div>
</div>
<div class="panel" style="margin-top:14px"><div class="row" style="justify-content:space-between"><b>即時排行榜</b><span class="muted">答對 +1 分</span></div><div id="scoreboard"></div></div>
</section>
<section id="result" class="panel hidden"><div style="text-align:center"><div class="big">🏆 GAME CLEAR</div><h2>本場遊戲結算</h2><p class="muted">恭喜完成音樂猜歌挑戰！</p></div><div id="finalScores"></div><div class="row" style="justify-content:center;margin-top:18px"><button id="again">再玩一次</button><button class="secondary" id="home">返回首頁</button></div></section>
</main><footer>NEON MUSIC STUDIO · Draw it, Guess it, Feel the Music</footer>
<script>
const songs=[
{a:"晴天",h:"與天氣、青春和回憶有關",s:"簡單"},{a:"稻香",h:"與農村、童年和生活有關",s:"簡單"},{a:"小幸運",h:"電影《我的少女時代》主題曲",s:"簡單"},{a:"勇氣",h:"關於愛情與告白",s:"簡單"},{a:"愛你",h:"甜蜜、活潑的舞曲",s:"簡單"},{a:"青花瓷",h:"帶有中國風與瓷器意象",s:"普通"},{a:"演員",h:"與感情中的角色有關",s:"普通"},{a:"倒帶",h:"有回到過去的感覺",s:"普通"},{a:"不能說的秘密",h:"校園、鋼琴與神祕故事",s:"困難"},{a:"告白氣球",h:"浪漫告白與氣球",s:"簡單"},{a:"夜曲",h:"夜晚與古典氣氛",s:"普通"},{a:"孤勇者",h:"勇敢面對挑戰",s:"普通"},{a:"刻在我心底的名字",h:"一個難以忘記的名字",s:"困難"},{a:"如果可以",h:"與時空、遺憾和重來有關",s:"普通"},{a:"戀愛ing",h:"描述戀愛中的快樂",s:"簡單"}
];
const $=id=>document.getElementById(id);
let players=[],mode="draw",duration=90,roundsEach=2,round=0,total=0,artist=0,question=null,time=90,tick=null,done=false,scored=false,history=[],drawing=false,last=null,erase=false,spellingPlayer=0;
function norm(s){return (s||"").normalize("NFKC").toLowerCase().replace(/[\s　，。！？!?、,.]/g,"")}
function shuffle(s){let a=[...s];for(let i=a.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a.join("　")}
function start(){players=$("names").value.split(",").map(x=>x.trim()).filter(Boolean).map(name=>({name,score:0}));if(players.length<2){alert("請至少輸入 2 位玩家！");return}if(players.length>10){alert("最多 10 位玩家。");return}mode=$("mode").value;duration=+$("duration").value;roundsEach=+$("rounds").value;round=0;total=players.length*roundsEach;artist=0;$("setup").classList.add("hidden");$("result").classList.add("hidden");$("game").classList.remove("hidden");nextRound()}
function nextRound(){if(round>=total){finish();return}round++;done=false;scored=false;time=duration;question=songs[Math.floor(Math.random()*songs.length)];$("roundLabel").textContent=`第 ${round} / ${total} 回合`;$("modeLabel").textContent=mode==="draw"?"畫圖猜歌":"拼字猜歌";$("turnLabel").textContent=`本回合出題者：${players[artist].name}`;renderPlayers();renderScores();$("drawView").classList.toggle("hidden",mode!=="draw");$("spellView").classList.toggle("hidden",mode!=="spell");
if(mode==="draw"){ $("artistLabel").textContent=`${players[artist].name} 是本回合畫家，請用圖像表達歌曲。`; $("secret").textContent=`🔒 秘密題目：${question.a}`;$("artistHint").textContent=`提示：${question.h}。請勿直接寫出歌名、歌詞或注音。`;resetCanvas();$("drawFeedback").textContent="";$("drawGuess").value="";$("drawGuess").disabled=false;$("drawSubmit").disabled=false}
else{spellingPlayer=artist;$("spellPlayer").textContent=`解題玩家：${players[spellingPlayer].name}`;$("spellHint").textContent=`提示：${question.h}　｜　難度：${question.s}`;$("scrambled").textContent=shuffle(question.a);$("spellGuess").value="";$("spellFeedback").textContent="";$("spellGuess").disabled=false;$("spellSubmit").disabled=false}
startTimer()}
function startTimer(){clearInterval(tick);showTime();tick=setInterval(()=>{if(done)return;time--;showTime();if(time<=0)endRound("時間到！")},1000)}
function showTime(){$("timer").textContent=`${String(Math.floor(time/60)).padStart(2,"0")}:${String(time%60).padStart(2,"0")}`;$("timer").style.color=time<=10?"#ed4ca7":"#25d9e8"}
function renderPlayers(){$("players").innerHTML=players.map((p,i)=>`<div class="player ${i===artist?"active":""}">${i===artist?"🎨":"🎧"} ${escapeHtml(p.name)} <b>${p.score}分</b></div>`).join("")}
function renderScores(){let sorted=[...players].sort((a,b)=>b.score-a.score);$("scoreboard").innerHTML=`<table class="scoretable"><tr><th>排名</th><th>玩家</th><th>分數</th></tr>${sorted.map((p,i)=>`<tr><td>${i+1}</td><td>${escapeHtml(p.name)}</td><td>${p.score}</td></tr>`).join("")}</table>`}
function escapeHtml(s){return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function correct(who){if(done||scored)return;scored=true;players[who].score++;renderPlayers();renderScores();if(mode==="draw")$("drawFeedback").textContent=`🎉 ${players[who].name} 答對了！+1 分`;else $("spellFeedback").textContent=`🎉 ${players[who].name} 答對了！+1 分`;setTimeout(()=>endRound(`${players[who].name} 答對了！`),1000)}
function endRound(msg){if(done)return;done=true;clearInterval(tick);$("drawGuess").disabled=true;$("drawSubmit").disabled=true;$("spellGuess").disabled=true;$("spellSubmit").disabled=true;$("timer").textContent="回合結束";$("timer").style.color="#69e6a6";if(mode==="draw")$("drawFeedback").textContent=`${msg} 正確答案：${question.a}`;else $("spellFeedback").textContent=`${msg} 正確答案：${question.a}`;setTimeout(()=>{artist=(artist+1)%players.length;nextRound()},2200)}
$("start").onclick=start;$("quit").onclick=()=>{clearInterval(tick);$("game").classList.add("hidden");$("setup").classList.remove("hidden")};
$("drawSubmit").onclick=()=>{let v=$("drawGuess").value;if(!v.trim())return;let who=prompt("請輸入作答玩家的暱稱："+players.map(p=>p.name).join("、"));let idx=players.findIndex(p=>norm(p.name)===norm(who));if(idx<0){$("drawFeedback").textContent="找不到這位玩家，請確認暱稱。";return}if(idx===artist){$("drawFeedback").textContent="創作者不能猜自己的題目！";return}if(norm(v)===norm(question.a))correct(idx);else $("drawFeedback").textContent="再想想看！答案不正確。"};
$("drawGuess").addEventListener("keydown",e=>{if(e.key==="Enter")$("drawSubmit").click()});
$("spellSubmit").onclick=()=>{if(norm($("spellGuess").value)===norm(question.a))correct(spellingPlayer);else $("spellFeedback").textContent="答案不正確，再試一次！"};$("spellGuess").addEventListener("keydown",e=>{if(e.key==="Enter")$("spellSubmit").click()});
$("skip").onclick=()=>endRound("創作者跳過本題。");$("spellPass").onclick=()=>endRound("玩家跳過本題。");
function finish(){clearInterval(tick);$("game").classList.add("hidden");$("result").classList.remove("hidden");let sorted=[...players].sort((a,b)=>b.score-a.score);let high=sorted[0].score;let winners=sorted.filter(p=>p.score===high).map(p=>p.name).join("、");$("finalScores").innerHTML=`<div class="hint" style="text-align:center;margin-bottom:14px">🏆 本場優勝：<b style="color:var(--cyan)">${escapeHtml(winners)}</b></div><table class="scoretable"><tr><th>排名</th><th>玩家</th><th>總分</th></tr>${sorted.map((p,i)=>`<tr><td>${i+1}</td><td>${escapeHtml(p.name)}</td><td>${p.score}</td></tr>`).join("")}</table>`}
$("again").onclick=()=>{players.forEach(p=>p.score=0);round=0;artist=0;$("result").classList.add("hidden");$("game").classList.remove("hidden");nextRound()};$("home").onclick=()=>{$("result").classList.add("hidden");$("setup").classList.remove("hidden")};
// Canvas drawing with undo and clear
const canvas=$("board"),ctx=canvas.getContext("2d");function resetCanvas(){ctx.fillStyle="#fff";ctx.fillRect(0,0,canvas.width,canvas.height);history=[];saveState()}
function saveState(){try{history.push(ctx.getImageData(0,0,canvas.width,canvas.height));if(history.length>30)history.shift()}catch(e){}}
function pos(e){let r=canvas.getBoundingClientRect();return{x:(e.clientX-r.left)*canvas.width/r.width,y:(e.clientY-r.top)*canvas.height/r.height}}
canvas.addEventListener("pointerdown",e=>{if(done||mode!=="draw")return;drawing=true;last=pos(e);canvas.setPointerCapture(e.pointerId)});
canvas.addEventListener("pointermove",e=>{if(!drawing)return;let p=pos(e);ctx.beginPath();ctx.moveTo(last.x,last.y);ctx.lineTo(p.x,p.y);ctx.lineWidth=+$("size").value;ctx.lineCap="round";ctx.lineJoin="round";ctx.strokeStyle=erase?"#ffffff":$("color").value;ctx.stroke();last=p});
canvas.addEventListener("pointerup",()=>{if(drawing){drawing=false;saveState()}});canvas.addEventListener("pointercancel",()=>drawing=false);
$("eraser").onclick=()=>{erase=!erase;$("eraser").textContent=erase?"切回畫筆":"橡皮擦"};$("undo").onclick=()=>{if(history.length>1){history.pop();ctx.putImageData(history[history.length-1],0,0)}};$("clear").onclick=()=>resetCanvas();
</script></body></html>
