# Yabu-s-website<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090b16">
<title>DaySpark — Make today count</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');
:root{--bg:#090b16;--panel:rgba(22,25,43,.76);--line:rgba(255,255,255,.1);--muted:#a4a9c2;--text:#f7f7ff;--purple:#9b82ff;--cyan:#63e5dc;--pink:#ff83bb}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;z-index:-3;background:radial-gradient(ellipse at 15% 8%,#38266b66,transparent 36%),radial-gradient(ellipse at 85% 30%,#125d6760,transparent 34%),linear-gradient(145deg,#090b16,#101226 55%,#090b16)}
#stars{position:fixed;inset:0;z-index:-2;pointer-events:none;background-image:radial-gradient(1px 1px at 20% 30%,#fff8 99%,transparent),radial-gradient(1px 1px at 80% 60%,#fff7 99%,transparent),radial-gradient(2px 2px at 60% 15%,#fff5 99%,transparent);background-size:190px 170px,230px 210px,300px 260px;animation:starDrift 35s linear infinite}
@keyframes starDrift{to{background-position:190px 170px,-230px 210px,300px -260px}}
.orb{position:fixed;width:340px;height:340px;border-radius:50%;filter:blur(70px);opacity:.18;z-index:-1;pointer-events:none;animation:float 12s ease-in-out infinite alternate}.orb.one{background:#8b5cf6;top:15%;left:-170px}.orb.two{background:#22d3c5;right:-190px;top:55%;animation-delay:-5s}@keyframes float{to{transform:translate(90px,-60px) scale(1.2)}}
nav{height:76px;max-width:1180px;margin:auto;padding:0 26px;display:flex;align-items:center;justify-content:space-between}.brand{font:700 22px 'Space Grotesk';letter-spacing:-1px}.brand span{color:var(--cyan)}.navlinks{display:flex;gap:26px;color:var(--muted);font-size:13px}.navlinks a{color:inherit;text-decoration:none}.navlinks a:hover{color:white}
button,input,select{font:inherit}.btn{border:0;border-radius:13px;padding:12px 18px;color:#0b1020;background:linear-gradient(110deg,var(--cyan),#a5f3e9);font-weight:700;cursor:pointer;transition:.25s;box-shadow:0 8px 28px #63e5dc22}.btn:hover{transform:translateY(-3px);box-shadow:0 12px 34px #63e5dc44}.btn.secondary{background:#ffffff0d;border:1px solid var(--line);color:white;box-shadow:none}
.hero{max-width:1180px;margin:35px auto 70px;padding:30px 26px 0;display:grid;grid-template-columns:1.04fr .96fr;align-items:center;gap:30px;min-height:490px}.eyebrow{display:inline-flex;align-items:center;gap:8px;border:1px solid #9b82ff55;background:#9b82ff14;color:#c9bcff;padding:8px 12px;border-radius:30px;font-size:12px;letter-spacing:.4px}.pulse{width:7px;height:7px;border-radius:50%;background:var(--cyan);box-shadow:0 0 12px var(--cyan)}h1{font:700 clamp(45px,6vw,76px)/1.02 'Space Grotesk';letter-spacing:-4px;margin:22px 0}h1 em{font-style:normal;background:linear-gradient(90deg,var(--cyan),#b4a2ff 60%,var(--pink));background-clip:text;color:transparent}.hero p{color:var(--muted);font-size:16px;line-height:1.8;max-width:480px}.hero-actions{display:flex;gap:12px;margin-top:28px;flex-wrap:wrap}.mini-note{color:#858ba7;font-size:11px;margin-top:17px}
.visual{height:410px;position:relative;perspective:1000px;display:grid;place-items:center}.glass-orb{position:absolute;width:270px;height:270px;border-radius:50%;background:radial-gradient(circle at 35% 25%,#ffffffaa,transparent 12%),radial-gradient(circle at 35% 30%,#8c7bff,#5542a7 40%,#172b57 70%,#101426);box-shadow:inset -25px -25px 55px #050715aa,inset 10px 10px 30px #ffffff33,0 35px 80px #5c48d855;transform-style:preserve-3d;animation:orbFloat 7s ease-in-out infinite;filter:saturate(1.2)}.glass-orb:after{content:"";position:absolute;inset:18px;border-radius:50%;border:1px solid #ffffff38;transform:translateZ(25px)}@keyframes orbFloat{50%{transform:translateY(-18px) rotateY(16deg) rotateX(-10deg)}}
.orbit{position:absolute;width:360px;height:125px;border:1px solid #a99bff77;border-radius:50%;transform:rotate(-25deg);animation:spin 16s linear infinite}.orbit.two{width:410px;height:160px;transform:rotate(55deg);border-color:#63e5dc55;animation-direction:reverse;animation-duration:22s}@keyframes spin{to{rotate:360deg}}
.float-card{position:absolute;background:rgba(20,24,43,.82);backdrop-filter:blur(18px);border:1px solid #ffffff20;border-radius:16px;padding:14px 16px;box-shadow:0 18px 50px #0005;animation:cardBob 5s ease-in-out infinite}.float-card small{color:var(--muted);display:block;font-size:10px;margin-bottom:5px}.float-card strong{font:600 15px 'Space Grotesk'}.fc1{top:48px;right:8px}.fc2{bottom:55px;left:0;animation-delay:-2s}.fc3{bottom:15px;right:22px;animation-delay:-3s}@keyframes cardBob{50%{transform:translateY(-10px) rotate(1deg)}}
main{max-width:1180px;margin:auto;padding:0 26px 90px}.section-head{display:flex;justify-content:space-between;align-items:end;gap:20px;margin:0 0 22px}.section-head h2{font:600 30px 'Space Grotesk';letter-spacing:-1px;margin:0 0 7px}.section-head p{margin:0;color:var(--muted);font-size:13px}.dashboard{display:grid;grid-template-columns:1.3fr .7fr;gap:18px}.panel{background:var(--panel);border:1px solid var(--line);border-radius:22px;padding:22px;backdrop-filter:blur(18px);box-shadow:0 20px 60px #0002;transform-style:preserve-3d;transition:transform .25s,border-color .25s}.panel:hover{border-color:#ffffff27}.panel-title{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}.panel-title h3{font:600 17px 'Space Grotesk';margin:0}.pill{font-size:10px;color:var(--cyan);background:#63e5dc14;padding:6px 9px;border-radius:20px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:18px}.stat{background:#ffffff08;border:1px solid #ffffff0c;border-radius:14px;padding:13px}.stat span{display:block;color:var(--muted);font-size:10px;margin-bottom:7px}.stat strong{font:600 22px 'Space Grotesk'}
.progress-track{height:7px;background:#ffffff12;border-radius:20px;overflow:hidden;margin:9px 0 18px}.progress-fill{height:100%;width:0;background:linear-gradient(90deg,var(--purple),var(--cyan));border-radius:20px;transition:width .5s}
.task-list{display:grid;gap:9px}.task{display:flex;align-items:center;gap:11px;padding:12px;border:1px solid #ffffff10;border-radius:13px;background:#ffffff06;animation:pop .35s ease both}.task.done{opacity:.55}.task.done .task-name{text-decoration:line-through}.task-check{width:19px;height:19px;accent-color:#8d7aff;cursor:pointer}.task-main{flex:1;min-width:0}.task-name{font-size:13px;overflow-wrap:anywhere}.task-meta{font-size:10px;color:var(--muted);margin-top:4px}.priority{font-size:9px;border-radius:20px;padding:5px 8px}.high{color:#ff9dbb;background:#ff83bb18}.medium{color:#ffd68a;background:#ffd68a18}.low{color:#83e9d9;background:#63e5dc18}.delete{border:0;background:transparent;color:#7f849e;cursor:pointer;font-size:17px}.delete:hover{color:#ff83bb}@keyframes pop{from{opacity:0;transform:translateY(9px) scale(.98)}to{opacity:1;transform:none}}
.add-row{display:grid;grid-template-columns:1fr 110px 105px auto;gap:8px;margin-top:16px}.field{min-width:0;background:#ffffff09;border:1px solid #ffffff18;color:white;border-radius:11px;padding:11px 12px;outline:none;font-size:12px}.field:focus{border-color:#9b82ff}.field option{background:#171a2d}
.focus-panel{display:flex;flex-direction:column;align-items:center;text-align:center}.focus-panel p{font-size:12px;color:var(--muted);line-height:1.6}.timer{width:190px;height:190px;border-radius:50%;display:grid;place-items:center;margin:8px auto 18px;background:conic-gradient(var(--cyan) 0deg,#ffffff13 0deg);position:relative;box-shadow:0 0 45px #63e5dc14}.timer:before{content:"";position:absolute;inset:9px;border-radius:50%;background:#171a2c;border:1px solid #ffffff12}.timer-inner{position:relative;z-index:1}.time{font:600 42px 'Space Grotesk';letter-spacing:-2px}.timer-label{font-size:10px;color:var(--muted)}.timer-controls{display:flex;gap:8px}.timer-controls button{padding:10px 15px}.duration{display:flex;align-items:center;gap:7px;color:var(--muted);font-size:11px;margin:0 0 14px}.duration select{background:#ffffff0d;color:white;border:1px solid var(--line);border-radius:8px;padding:6px}
.bottom-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-top:18px}.tip{display:flex;gap:13px;align-items:flex-start}.tip-icon{width:38px;height:38px;display:grid;place-items:center;background:#9b82ff1a;border-radius:12px;font-size:18px}.tip p{color:var(--muted);font-size:12px;line-height:1.65;margin:5px 0 0}.tip strong{font-size:13px}.quote{font:500 18px/1.5 'Space Grotesk';letter-spacing:-.4px}.quote span{color:var(--cyan)}
footer{text-align:center;color:#737994;font-size:11px;padding:28px;border-top:1px solid #ffffff0c}
.toast{position:fixed;bottom:22px;left:50%;transform:translate(-50%,20px);background:#e3fff9;color:#10201e;padding:11px 16px;border-radius:12px;font-size:12px;font-weight:700;opacity:0;pointer-events:none;transition:.3s;z-index:5}.toast.show{opacity:1;transform:translate(-50%,0)}
@media(max-width:800px){.hero{grid-template-columns:1fr;margin-top:10px;gap:0}.hero-copy{text-align:center}.hero p{margin:auto}.hero-actions{justify-content:center}.visual{height:340px}.dashboard{grid-template-columns:1fr}.bottom-grid{grid-template-columns:1fr}.navlinks{display:none}.fc1{right:0}.fc2{left:0}}
@media(max-width:520px){nav{padding:0 18px}.hero,main{padding-left:18px;padding-right:18px}h1{letter-spacing:-2.5px}.visual{transform:scale(.88);margin:-10px -20px}.add-row{grid-template-columns:1fr 1fr}.add-row input{grid-column:1/-1}.add-row button{grid-column:1/-1}.stats{gap:6px}.stat{padding:10px}.stat strong{font-size:18px}.section-head{align-items:start;flex-direction:column}}
</style>
</head>
<body>
<div id="stars"></div><div class="orb one"></div><div class="orb two"></div>
<nav><div class="brand">day<span>spark</span> ✦</div><div class="navlinks"><a href="#planner">Planner</a><a href="#focus">Focus room</a><a href="#tips">How it works</a></div><a class="btn" href="#planner" style="text-decoration:none;padding:10px 15px;font-size:12px">Get organized ↗</a></nav>
<section class="hero">
 <div class="hero-copy"><div class="eyebrow"><span class="pulse"></span> YOUR DAY, WITH A LITTLE MORE CLARITY</div><h1>Less chaos.<br><em>More done.</em></h1><p>Big days become manageable when you know what matters next. DaySpark turns the swirl of tasks in your head into a simple plan you can actually follow.</p><div class="hero-actions"><a class="btn" href="#planner" style="text-decoration:none">Build my day&nbsp; →</a><a class="btn secondary" href="#focus" style="text-decoration:none">Enter focus room ◉</a></div><div class="mini-note">✦ Your tasks stay saved on this device. No account needed.</div></div>
 <div class="visual"><div class="orbit"></div><div class="orbit two"></div><div class="glass-orb"></div><div class="float-card fc1"><small>DAILY MOMENTUM</small><strong>One step at a time ↗</strong></div><div class="float-card fc2"><small>FOCUS MODE</small><strong>Deep work activated ✦</strong></div><div class="float-card fc3"><small>YOUR PROGRESS</small><strong>Small wins add up</strong></div></div>
</section>
<main id="planner">
 <div class="section-head"><div><h2>Your command center</h2><p>Make a plan. Take the next step. Watch the momentum build.</p></div><span class="pill">✦ YOUR PERSONAL SPACE</span></div>
 <div class="dashboard">
  <section class="panel" id="taskPanel"><div class="panel-title"><h3>Today's mission</h3><span class="pill" id="taskCount">0 tasks</span></div>
   <div class="stats"><div class="stat"><span>COMPLETED</span><strong id="completed">0</strong></div><div class="stat"><span>TO GO</span><strong id="remaining">0</strong></div><div class="stat"><span>PROGRESS</span><strong id="percent">0%</strong></div></div>
   <div class="progress-track"><div class="progress-fill" id="progress"></div></div>
   <div class="task-list" id="taskList"></div>
   <form class="add-row" id="taskForm"><input class="field" id="taskInput" placeholder="Add a task to your day..." maxlength="100" required><select class="field" id="priority"><option value="high">High priority</option><option value="medium" selected>Medium</option><option value="low">Low priority</option></select><input class="field" id="due" type="date" aria-label="Due date"><button class="btn" type="submit">+ Add</button></form>
  </section>
  <section class="panel focus-panel" id="focus"><div class="panel-title" style="width:100%"><h3>Focus room</h3><span class="pill">◉ DEEP WORK</span></div><p>One task. One timer. No pressure.<br>Give your attention a place to land.</p>
   <div class="timer" id="timerRing"><div class="timer-inner"><div class="time" id="time">20:00</div><div class="timer-label" id="timerLabel">READY WHEN YOU ARE</div></div></div>
   <label class="duration">Session length <select id="duration"><option value="10">10 minutes</option><option value="20" selected>20 minutes</option><option value="25">25 minutes</option><option value="45">45 minutes</option></select></label>
   <div class="timer-controls"><button class="btn" id="start">Start focus</button><button class="btn secondary" id="reset">Reset</button></div>
  </section>
 </div>
 <div class="bottom-grid" id="tips">
  <section class="panel"><div class="panel-title"><h3>✨ A tiny strategy</h3><span class="pill">TRY THIS</span></div><div class="tip"><div class="tip-icon">🎯</div><div><strong>Choose your “one thing”</strong><p>Pick the most important task and give it your best attention first. You don't need to finish everything at once—just begin with something that matters.</p></div></div></section>
  <section class="panel"><div class="panel-title"><h3>Today's reminder</h3><span class="pill">A NOTE TO SELF</span></div><div class="quote">“Progress isn't doing everything. It's doing <span>the next right thing.</span>”</div><p style="color:var(--muted);font-size:11px;margin-bottom:0">Break a big task into a first step small enough to start.</p></section>
 </div>
</main>
<footer>DAYSPARK ✦ Make space for what matters. &nbsp;·&nbsp; Your data stays in this browser.</footer>
<div class="toast" id="toast">Nice work — one step forward ✦</div>
<script>
const $=id=>document.getElementById(id);
let tasks=JSON.parse(localStorage.getItem('dayspark-tasks')||'null')||[
 {id:1,name:'Plan the most important thing today',priority:'high',due:'',done:false},
 {id:2,name:'Spend 20 minutes learning something',priority:'medium',due:'',done:false},
 {id:3,name:'Take a proper break',priority:'low',due:'',done:false}
];
let nextId=Math.max(0,...tasks.map(t=>t.id))+1;
function save(){localStorage.setItem('dayspark-tasks',JSON.stringify(tasks))}
function render(){
 const list=$('taskList');list.innerHTML='';
 tasks.forEach(t=>{
  const el=document.createElement('div');el.className='task'+(t.done?' done':'');
  const check=document.createElement('input');check.type='checkbox';check.className='task-check';check.checked=t.done;check.setAttribute('aria-label','Mark task complete');check.onchange=()=>{t.done=check.checked;save();render();if(t.done)toast('Nice work — one step forward ✦')};
  const main=document.createElement('div');main.className='task-main';
  const name=document.createElement('div');name.className='task-name';name.textContent=t.name;
  const meta=document.createElement('div');meta.className='task-meta';meta.textContent=t.due?'Due '+new Date(t.due+'T00:00:00').toLocaleDateString():'No due date';
  main.append(name,meta);
  const badge=document.createElement('span');badge.className='priority '+t.priority;badge.textContent=t.priority;
  const del=document.createElement('button');del.className='delete';del.textContent='×';del.setAttribute('aria-label','Delete task');del.onclick=()=>{tasks=tasks.filter(x=>x.id!==t.id);save();render()};
  el.append(check,main,badge,del);list.append(el);
 });
 const done=tasks.filter(t=>t.done).length,remaining=tasks.length-done,pct=tasks.length?Math.round(done/tasks.length*100):0;
 $('completed').textContent=done;$('remaining').textContent=remaining;$('percent').textContent=pct+'%';$('progress').style.width=pct+'%';$('taskCount').textContent=tasks.length+' task'+(tasks.length===1?'':'s');
}
$('taskForm').addEventListener('submit',e=>{e.preventDefault();const name=$('taskInput').value.trim();if(!name)return;tasks.unshift({id:nextId++,name,priority:$('priority').value,due:$('due').value,done:false});save();render();$('taskInput').value='';$('due').value='';toast('Task added to your mission ✦')});
let total=1200,left=1200,interval=null;
function paint(){const m=Math.floor(left/60),s=left%60;$('time').textContent=String(m).padStart(2,'0')+':'+String(s).padStart(2,'0');$('timerRing').style.background=`conic-gradient(var(--cyan) ${(1-left/total)*360}deg,#ffffff13 0deg)`;$('timerLabel').textContent=interval?'YOU’RE IN THE ZONE':left===0?'SESSION COMPLETE ✦':'READY WHEN YOU ARE'}
function stop(){clearInterval(interval);interval=null;$('start').textContent='Resume focus';paint()}
$('start').onclick=()=>{if(interval){stop();return}if(left===0){left=total}interval=setInterval(()=>{left--;paint();if(left<=0){stop();toast('Focus session complete — well done!')}},1000);$('start').textContent='Pause'};
$('reset').onclick=()=>{stop();left=total;$('start').textContent='Start focus';paint()};
$('duration').onchange=()=>{stop();total=Number($('duration').value)*60;left=total;$('start').textContent='Start focus';paint()};
function toast(msg){$('toast').textContent=msg;$('toast').classList.add('show');setTimeout(()=>$('toast').classList.remove('show'),2200)}
render();paint();
// Subtle pointer-based 3D tilt on larger screens
const panel=$('taskPanel');panel.addEventListener('pointermove',e=>{if(innerWidth<800)return;const r=panel.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;panel.style.transform=`perspective(900px) rotateY(${x*2.5}deg) rotateX(${-y*2.5}deg) translateY(-2px)`});panel.addEventListener('pointerleave',()=>panel.style.transform='');
</script>
</body></html>
