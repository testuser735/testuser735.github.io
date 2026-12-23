<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>One vs Everyone Chess</title>
<style>
:root{--bg:#1c1a19;--panel:#262422;--text:#eee;--dim:#a5a19b;--light:#728595;--dark:#455e72;--gold:#d69a12}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:15px system-ui,sans-serif;padding:8px}
h1{font:700 2rem Georgia,serif;color:var(--gold);margin:.3em 0}
.card{max-width:420px;margin:8vh auto;background:var(--panel);padding:20px;border-radius:6px}
input,select,button{font:inherit;padding:8px 10px;border-radius:4px;border:1px solid #555;background:#111;color:var(--text)}
button{cursor:pointer;background:var(--dark)}button:disabled{opacity:.5}
.row{display:flex;gap:8px;margin:10px 0;flex-wrap:wrap;align-items:center}
.player{display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px solid #444}
#boards{display:grid;gap:8px 6px}
section{min-width:0}
.head{display:flex;gap:6px;align-items:center;height:30px}
.clock{font-weight:700;padding:2px 5px;border-radius:3px;font-variant-numeric:tabular-nums}
.cb{background:#3d3b39;color:#ddd}.cw{background:#e9e9e9;color:#222}
.on{box-shadow:0 0 0 2px var(--gold)}
.name{flex:1;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
.head .dr,.head .yes,.head .no,.head .rs{padding:2px 8px;font-size:12px;background:#3d3b39;border:0}
.head .yes{background:#4f7a3a}
.head .rs.arm{background:#9c3b45}
.wrap{position:relative;container-type:inline-size}
.board{display:grid;grid-template-columns:repeat(8,1fr);grid-template-rows:repeat(8,1fr);aspect-ratio:1;user-select:none}
.sq{position:relative;background:#718390;min-width:0;min-height:0;cursor:pointer}
.sq.d{background:#47606f}
.sq.last{background:#6fa3b0}.sq.last.d{background:#3f8192}
.sq.sel{background:#a99a55}
.sq.chk{background:radial-gradient(circle,#c22 20%,#7a3b45 75%)}
.sq.to::after{content:"";position:absolute;inset:36%;border-radius:50%;background:#0006}
.sq.to:has(svg)::after{inset:0;background:none;border:.8cqw solid #0006}
.sq svg{display:block;width:100%;height:100%;stroke-width:1.6;stroke-linejoin:round;stroke-linecap:round}
svg.w{fill:#c9ced1;stroke:#4d565c}
svg.b{fill:#262729;stroke:#0e0f10}
svg.b .line{stroke:#6d7276;fill:none}
svg.w .line{fill:none}
.ended .board{filter:brightness(.6)}
.over{position:absolute;inset:39% 0 auto;background:linear-gradient(90deg,#0009,#000 25%,#000 75%,#0009);color:var(--gold);text-align:center;font:400 9cqw Georgia,serif;padding:3cqw 0;pointer-events:none}
.menu{min-height:calc(100vh - 60px);display:flex;flex-wrap:wrap;gap:48px;align-items:center;justify-content:center;padding:16px}
.hero{flex:1 1 280px;max-width:420px}
.hero h1{font:800 clamp(2.4rem,6vw,3.8rem)/1.02 system-ui,sans-serif;letter-spacing:-.03em;color:var(--text);margin:0 0 12px}
.hero p{color:var(--dim);line-height:1.5}
.mini{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin-top:24px}
.mini i{aspect-ratio:1;border-radius:4px;background:repeating-conic-gradient(#47606f 0 25%,#718390 0 50%) 0 0/50% 50%;display:grid;place-items:center}
.mini svg{width:62%;stroke-width:1.6;stroke-linejoin:round}
.panel{flex:1 1 280px;max-width:360px;background:var(--panel);border:1px solid #3a3734;border-radius:16px;padding:28px;box-shadow:0 20px 50px #0007;display:grid;gap:12px}
.panel label{display:grid;gap:6px;font-weight:600}
.panel input{width:100%;min-width:0;padding:12px 14px;border-radius:10px;background:#171615;border:1px solid #484440}
.panel button{padding:12px 16px;border-radius:10px;border:0;font-weight:700}
.panel .main{background:var(--gold);color:#1c1a19}
.panel button:hover{filter:brightness(1.12)}
.panel :focus-visible{outline:2px solid #fff;outline-offset:2px}
.join{display:flex;gap:8px;border-top:1px solid #3a3734;padding-top:20px;margin-top:8px}
.panel [role=alert]{margin:0;color:#ff9a9a}
.panel [role=alert]:empty{display:none}
.room .hero{align-self:center}
.code{display:flex;align-items:center;gap:14px;flex-wrap:wrap;margin:8px 0 24px}
.code b{font:800 clamp(2rem,5vw,3rem) ui-monospace,monospace;letter-spacing:.12em;color:var(--gold)}
.code button{border-radius:10px;border:0;padding:10px 14px}
.roster{list-style:none;margin:0;padding:0;display:grid;gap:8px}
.roster li{display:flex;align-items:center;gap:12px;padding:10px 12px;background:var(--panel);border-radius:12px}
.roster i{width:36px;height:36px;border-radius:8px;background:#47606f;display:grid;place-items:center;font-style:normal;font-weight:800;text-transform:uppercase}
.roster span{flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.roster small{color:var(--gold)}
.panel select{width:100%;padding:12px 14px;border-radius:10px;background:#171615;border:1px solid #484440}
.times{display:grid;grid-template-columns:1fr 1fr;gap:10px;align-items:end}
.panel .main:disabled{filter:grayscale(.8);opacity:.5;cursor:default}
#leave{display:block;margin-left:auto;border-radius:10px;background:var(--panel)}
#leave[hidden]{display:none}
#leave.arm{background:#9c3b45}
.sq.pre,.sq.pre.d{background:#b0505a}
.sq.mark,.sq.mark.d{background:#d9694f}
.arrows{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;opacity:.8}
.board{touch-action:manipulation}
#hint{position:fixed;right:10px;bottom:10px;z-index:9;width:250px;max-height:60vh;overflow:auto;background:var(--panel);border:1px solid var(--gold);border-radius:12px;padding:10px 14px}
#hint[hidden]{display:none}
#hint p{margin:8px 0}
/* ---- Phones and touch screens ---- */
body{padding:max(8px,env(safe-area-inset-top)) max(8px,env(safe-area-inset-right)) max(8px,env(safe-area-inset-bottom)) max(8px,env(safe-area-inset-left))}
input,select{font-size:16px} /* stops iPhone zooming in on focus */
.board{-webkit-user-select:none;-webkit-touch-callout:none;-webkit-tap-highlight-color:transparent}
@media (pointer:coarse){
  .head{height:auto;min-height:40px;margin-bottom:4px}
  .head .dr,.head .yes,.head .no,.head .rs{min-height:36px}
  #leave,.row button,.row select,.code button{min-height:44px}
}
@media (max-width:600px){
  .menu{min-height:0;gap:20px;padding:8px 0;flex-direction:column;align-items:stretch}
  .hero,.panel{flex:none;width:100%;max-width:none}
  .hero .mini{display:none}
  .panel{padding:18px}
  .join{flex-wrap:wrap}.join input{flex:1 1 140px;width:auto}
  #boards{gap:18px}
  .head{gap:4px}.head .dr,.head .yes,.head .no,.head .rs{padding:2px 6px}
}
</style>
</head>
<body>
<button id="leave" hidden></button>
<main id="app"></main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/peerjs/1.5.4/peerjs.min.js"></script>
<script>
const app=document.getElementById('app'),PREFIX='simulchess-v1-';
const GLYPH={p:'♟',n:'♞',b:'♝',r:'♜',q:'♛',k:'♚'};
// Original flat piece drawings on a 45x45 grid
const base='<path d="M10 40v-4l3-3h19l3 3v4z"/>';
const ART={
p:'<path d="M17 21h11l-2 3c0 4 2 7 5 9H14c3-2 5-5 5-9z"/><circle cx="22.5" cy="15" r="6"/>',
r:'<path d="M12 9h5v4h3V9h5v4h3V9h5v9l-4 3 1 12H15l1-12-4-3z"/><path class="line" d="M16 21h13"/>',
n:'<path d="M14 33c0-7 8-9 8-14l-7 5-5-2-1-4 8-8 2-5 4 4c8 1 12 8 12 15l-2 9z"/><circle class="line" cx="18" cy="14" r="1"/>',
b:'<path d="M22.500 9c-6 5-10 10-9 15 1 3 3 4 4 5l-2 4h15l-2-4c1-1 3-2 4-5 1-5-4-10-10-15z"/><circle cx="22.5" cy="7" r="3"/><path class="line" d="M22.500 16v9M19 20h7"/>',
q:'<path d="M14 33L8 13l8 9 1-13 5.500 12L28 9l1 13 8-9-6 20z"/><circle cx="8" cy="12" r="2.500"/><circle cx="17" cy="8" r="2.500"/><circle cx="28" cy="8" r="2.500"/><circle cx="37" cy="12" r="2.500"/>',
k:'<path d="M20 4h5v4h4v5h-4v5h-5v-5h-4V8h4z"/><path d="M14 33c-10-9-4-18 8.500-13C35 15 41 24 31 33z"/><path class="line" d="M16 29q6.500-3 13 0"/>'};
const svg=p=>`<svg class="${p.color}" viewBox="0 0 45 45">${ART[p.type]}${base}</svg>`;
let armed=null,peer,hostConn,isHost=false,me,code,S=null,got=0,sel=null,promo='q',conns={};
const esc=s=>String(s).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');

const leaveBtn=document.getElementById('leave');
let leaveTimer;
function showLeave(){
  leaveBtn.hidden=!S;
  if(!leaveBtn.classList.contains('arm'))leaveBtn.textContent=isHost?'Close lobby':'Leave lobby';
}
function disarm(){clearTimeout(leaveTimer);leaveBtn.classList.remove('arm')}
leaveBtn.onclick=()=>{
  if(!leaveBtn.classList.contains('arm')){ // second click confirms
    leaveBtn.classList.add('arm');
    leaveBtn.textContent=isHost?'Confirm: close for everyone':'Confirm leave';
    leaveTimer=setTimeout(()=>{disarm();showLeave()},4000);return;
  }
  const old=peer,others=isHost?Object.values(conns):[hostConn];
  peer=null;S=null;conns={};sel=null;armed=null;
  others.forEach(c=>c&&c.open&&c.send({t:isHost?'closed':'leave'}));
  setTimeout(()=>old.destroy(),300); // let the goodbye message send first
  history.replaceState(null,'',location.pathname+location.search);
  menu();
};
function menu(msg=''){
  disarm();leaveBtn.hidden=true;
  const mini=[...'kqnrbp'].map((t,i)=>`<i>${svg({type:t,color:i%2?'b':'w'})}</i>`).join('');
  app.innerHTML=`<div class="menu"><div class="hero"><h1>One vs Everyone</h1>
  <p>Pick one player. They take on the whole lobby, every board at once.</p>
  <div class="mini" aria-hidden="true">${mini}</div></div>
  <div class="panel"><label>Your name<input id="nm" placeholder="Magnus" maxlength="16"></label>
  <button id="mk" class="main">Create lobby</button>
  <div class="join"><input id="cd" aria-label="Lobby code" placeholder="Lobby code" value="${esc(location.hash.slice(1))}"><button id="jn">Join lobby</button></div>
  <p role="alert">${esc(msg)}</p></div></div>`;
  mk.onclick=()=>start(true);jn.onclick=()=>start(false);
}
function fail(m){peer&&peer.destroy();peer=null;S=null;conns={};menu(m)}

function start(host){
  if(!window.Peer||!window.Chess)return menu('Game libraries did not load. Check your connection and reload.');
  const name=nm.value.trim()||'Player';
  code=host?Math.random().toString(36).slice(2,8):cd.value.trim().toLowerCase();
  if(!code)return menu('Enter a lobby code.');
  isHost=host;app.innerHTML='<div class="card">Connecting…</div>';
  peer=host?new Peer(PREFIX+code):new Peer();
  peer.on('error',e=>{if(e.type!=='peer-unavailable'&&S)return;fail(e.type==='peer-unavailable'?'No lobby with that code.':'Connection failed: '+e.type)});
  peer.on('open',id=>{
    me=id;
    if(host){
      S={players:[{id,name}],simul:null,games:{}};
      peer.on('connection',accept);push();
    }else{
      hostConn=peer.connect(PREFIX+code,{reliable:true});
      hostConn.on('open',()=>hostConn.send({t:'join',name}));
      const own=peer;
      hostConn.on('data',s=>{
        if(peer!==own)return;
        if(s.t==='closed')return fail('The party leader closed the lobby.');
        S=s;got=Date.now();render();
      });
      hostConn.on('close',()=>peer===own&&fail('The party leader left, so the lobby closed.'));
    }
  });
}

/* ---- Party leader: the only source of truth ---- */
function accept(c){
  c.on('data',m=>{
    if(m.t==='leave'){drop(c);c.close();return}
    if(m.t==='join'&&!conns[c.peer]){
      conns[c.peer]=c;
      S.players.push({id:c.peer,name:String(m.name).slice(0,16)});push();
    }else if(conns[c.peer])act(c.peer,m);
  });
  c.on('close',()=>drop(c));
}
function drop(c){
  if(!S||conns[c.peer]!==c)return;
    delete conns[c.peer];
    S.players=S.players.filter(p=>p.id!==c.peer);
    for(const [id,g] of Object.entries(S.games))
      if(!g.result&&(id===c.peer||S.simul===c.peer)){settle(g);g.result='Opponent left'}
    push();
}
function settle(g){
  const now=Date.now();
  g.time[g.turn]=Math.max(0,g.time[g.turn]-(now-g.since));g.since=now;
}
function act(from,m){
  const g=S.games[m.g];
  if(!g||g.result)return;
  const color=from===S.simul?'w':from===m.g?'b':null;
  if(!color)return;
  // The person playing everyone can't resign or offer a draw, only answer one
  if((m.t==='resign'||m.t==='offer')&&color!=='b')return;
  if(m.t==='offer'&&g.asked!==g.fen){g.offer=true;g.asked=g.fen}
  if(m.t==='answer'&&color==='w'&&g.offer){
    g.offer=false;
    if(m.yes){settle(g);g.result='Draw'}
  }
  if(m.t==='resign'){settle(g);g.result='Black resigned'}
  if(m.t==='move'&&color===g.turn){
    settle(g);
    if(!g.time[color])return flag(g),push();
    const c=new Chess(g.fen),mv=c.move({from:m.from,to:m.to,promotion:m.p});
    if(!mv)return;
    g.fen=c.fen();g.turn=c.turn();g.last=[mv.from,mv.to];
    // Repetition needs the full history, so count positions here
    const key=g.fen.split(' ').slice(0,4).join(' ');
    g.seen[key]=(g.seen[key]||0)+1;
    if(c.in_checkmate())g.result='Checkmate';
    else if(c.in_draw()||g.seen[key]>2)g.result='Draw';
  }
  push();
}
function flag(g){g.result=(g.turn==='w'?'White':'Black')+' out of time'}
function begin(simul,simMin,oppMin){
  S.simul=simul;S.games={};
  for(const p of S.players)if(p.id!==simul)
    S.games[p.id]={fen:new Chess().fen(),turn:'w',last:[],seen:{},since:Date.now(),
      time:{w:simMin*60000,b:oppMin*60000},result:''};
  push();
}
function push(){
  for(const g of Object.values(S.games))if(!g.result)settle(g);
  got=Date.now();
  Object.values(conns).forEach(c=>c.send(S));
  render();
}
function send(m){isHost?act(me,m):hostConn.send(m)}

/* ---- Screens ---- */
const nameOf=id=>(S.players.find(p=>p.id===id)||{name:'Left the game'}).name;
/* ---- Premoves and arrows: local only, opponents never see them ---- */
let pre={},notes={},drag=null,sent={},holdTimer,held=false;
const endHold=()=>clearTimeout(holdTimer);
addEventListener('pointercancel',()=>{endHold();drag=null});
addEventListener('touchmove',e=>{if(drag&&drag.touch)e.preventDefault();else endHold()},{passive:false});
function pending(id){ // my move that the leader has not confirmed yet
  if(sent[id]&&(!S.games[id]||sent[id].fen!==S.games[id].fen))delete sent[id];
  return sent[id];
}
function play(id,m){sent[id]={fen:S.games[id].fen,m};send({t:'move',g:id,...m})}
function preview(id){ // the board as it would look after the queued moves
  const v=new Chess(S.games[id].fen),w=pending(id);
  const hop=(a,b,promoteTo)=>{
    const x=v.remove(a);if(!x)return;
    if(x.type==='p'&&(b[1]==='8'||b[1]==='1'))x.type=promoteTo||'q';
    v.put(x,b);
    if(x.type==='k'&&a[0]==='e'&&(b[0]==='g'||b[0]==='c'))hop((b[0]==='g'?'h':'a')+a[1],(b[0]==='g'?'f':'d')+a[1]);
  };
  for(const m of [...(w?[w.m]:[]),...(pre[id]||[])])hop(m.from,m.to,m.p);
  return v;
}
function runPremoves(){
  if(!S||!S.simul)return;
  for(const [id,m] of Object.entries(pre)){
    const g=S.games[id],color=me===S.simul?'w':me===id?'b':null;
    if(!g||g.result||!color){delete pre[id];continue}
    if(g.turn!==color||pending(id))continue;
    const next=m.shift();
    if(!m.length)delete pre[id];
    if(new Chess(g.fen).move({from:next.from,to:next.to,promotion:next.p}))play(id,next);
    else{delete pre[id];render()} // one illegal premove cancels the rest
  }
}
addEventListener('pointerup',e=>{
  endHold();
  if(!drag||(!drag.touch&&e.button!==2))return;
  // a finger's events stay on the first square, so look up what is under it now
  const t=document.elementFromPoint(e.clientX,e.clientY)?.closest('.sq'),{g,sq}=drag;drag=null;
  if(!t||t.dataset.g!==g||!S||!S.simul)return;
  const list=notes[g]||(notes[g]=[]),key=sq+t.dataset.sq;
  const i=list.indexOf(key);
  i<0?list.push(key):list.splice(i,1); // drawing it again removes it
  render();
});
function arrows(list,flip,col='#3b82f6'){
  const at=q=>{const x=q.charCodeAt(0)-97,y=8-q[1];return flip?[7.5-x,7.5-y]:[x+.5,y+.5]};
  return list.filter(k=>k.slice(0,2)!==k.slice(2)).map(k=>{
    const a=at(k.slice(0,2)),b=at(k.slice(2)),dx=Math.abs(b[0]-a[0]),dy=Math.abs(b[1]-a[1]);
    // Knight moves bend into an L, long leg first
    const mid=dx*dy===2?(dx>dy?[b[0],a[1]]:[a[0],b[1]]):a;
    const len=Math.hypot(b[0]-mid[0],b[1]-mid[1]),ux=(b[0]-mid[0])/len,uy=(b[1]-mid[1])/len;
    const x=b[0]-ux*.45,y=b[1]-uy*.45;
    return `<polyline points="${a} ${mid} ${x},${y}" fill="none" stroke="${col}" stroke-width=".18"/>
    <polygon fill="${col}" points="${b} ${x-uy*.26},${y+ux*.26} ${x+uy*.26},${y-ux*.26}"/>`;
  }).join('');
}

const RANK=['#22a83a','#ff9500','#e02424']; // best, second, third
function overlay(id){ // engine arrows (only while the helper is open and it's my turn) plus my own
  const g=S.games[id],color=me===S.simul?'w':me===id?'b':null,flip=color==='b';
  const best=!hint.hidden&&!g.result&&g.turn===color&&!pending(id)&&found[g.fen]||[];
  // drawn third to first, so green ends up on top
  return best.map((m,i)=>arrows([m.from+m.to],flip,RANK[i])).reverse().join('')+arrows(notes[id]||[],flip);
}
function paint(){
  if(!S||!S.simul)return;
  document.querySelectorAll('.arrows').forEach(a=>{
    if(!S.games[a.dataset.g])return;
    const h=overlay(a.dataset.g);
    if(a.dataset.h!==h)a.innerHTML=a.dataset.h=h;
  });
}
function render(){
  showLeave();
  if(!S.simul){pre={};notes={};sent={};sel=null;return lobby()}
  const mine=me===S.simul;
  const ids=mine?Object.keys(S.games):S.games[me]?[me]:[];
  if(!ids.length&&!isHost){app.innerHTML='<div class="card">A match is in progress. You’ll be in the next one.</div>';return}
  const shown=ids.length?ids:Object.keys(S.games);
  app.innerHTML=`<div class="row">${mine?'You are playing everyone. You’re white on every board.':ids.length?'You are black, playing '+esc(nameOf(S.simul))+'.':'Watching.'}
    <label>Promote to <select id="pr">${['q','r','b','n'].map(x=>`<option value="${x}" ${x===promo?'selected':''}>${GLYPH[x]}</option>`).join('')}</select></label>
    ${isHost?'<button id="back">Back to lobby</button>':''}</div><div id="boards"></div>`;
  pr.onchange=()=>promo=pr.value;
  if(isHost)back.onclick=()=>{S.simul=null;S.games={};push()};
  const n=shown.length,cols=Math.min(n,n>9?4:3,Math.max(1,Math.floor(innerWidth/260)));
  const rows=Math.ceil(n/cols);
  boards.style.gridTemplateColumns=`repeat(${cols},minmax(0,1fr))`;
  boards.style.maxWidth=Math.max(cols*260,Math.min(cols*640,(innerHeight-115)/Math.min(rows,2)*cols-60))+'px';
  if(innerWidth<600)boards.style.maxWidth='100%';
  boards.style.margin='auto';
  shown.forEach(draw);
  tick();
  setTimeout(runPremoves);
}
function lobby(){
  const keep=document.getElementById('who')?[who.value,sm.value,om.value]:null;
  const count=S.players.length;
  app.innerHTML=`<div class="menu room"><div class="hero">
  <p>Lobby code</p><div class="code"><b>${esc(code)}</b><button id="cp">Copy code</button></div>
  <p>${count} ${count>1?'players':'player'} in the room</p>
  <ul class="roster">${S.players.map((p,i)=>`<li><i>${esc([...p.name][0])}</i><span>${esc(p.name)}${p.id===me?' (you)':''}</span>${i?'':'<small>Party leader</small>'}</li>`).join('')}</ul></div>
  <div class="panel">${isHost?`<label>Who plays everyone?<select id="who">${S.players.map(p=>`<option value="${p.id}">${esc(p.name)}</option>`).join('')}</select></label>
  <div class="times"><label>Their minutes<input id="sm" type="number" value="5" min="1" max="180"></label>
  <label>Others’ minutes<input id="om" type="number" value="3" min="1" max="180"></label></div>
  <button id="go" class="main" ${count<2?'disabled':''}>Start match</button>
  ${count<2?'<p>Share the code. You need at least 2 players to start.</p>':''}`:'<p>Waiting for the party leader to start the match.</p>'}</div></div>`;
  cp.onclick=()=>navigator.clipboard.writeText(code).then(()=>cp.textContent='Copied').catch(()=>cp.textContent=code);
  if(!isHost)return;
  if(keep){if(S.players.some(p=>p.id===keep[0]))who.value=keep[0];sm.value=keep[1];om.value=keep[2]}
  go.onclick=()=>begin(who.value,+sm.value||5,+om.value||3);
}
function draw(id){
  const g=S.games[id],c=new Chess(g.fen),color=me===S.simul?'w':me===id?'b':null;
  const el=document.createElement('section');
  const label=me===S.simul?nameOf(id):me===id?nameOf(S.simul):nameOf(S.simul)+' vs '+nameOf(id);
  el.innerHTML=`<div class="head"><span class="clock cb" data-g="${id}" data-c="b"></span><span class="name">${esc(label)}</span>
    ${g.result||!color?'':color==='b'
      ?`<button class="dr" ${g.offer||g.asked===g.fen?'disabled':''}>${g.offer?'Draw offered':'½ Draw'}</button><button class="rs${armed===id?' arm':''}">${armed===id?'Confirm resign':'⚑ Resign'}</button>`
      :g.offer?'<button class="yes">Accept draw</button><button class="no">Decline</button>':''}
    <span class="clock cw" data-g="${id}" data-c="w"></span></div>
    <div class="wrap${g.result?' ended':''}"><div class="board"></div>${g.result?`<div class="over">${esc(g.result.toUpperCase())}</div>`:''}</div>`;
  const on=(cls,m)=>{const x=el.querySelector(cls);if(x)x.onclick=()=>send(m)};
  on('.dr',{t:'offer',g:id});on('.yes',{t:'answer',g:id,yes:true});on('.no',{t:'answer',g:id,yes:false});
  const rs=el.querySelector('.rs');
  if(rs)rs.onclick=()=>{ // second click confirms
    if(armed===id){armed=null;send({t:'resign',g:id});return}
    armed=id;render();setTimeout(()=>{if(armed===id){armed=null;S&&S.simul&&render()}},4000);
  };
  const board=el.querySelector('.board'),picked=sel&&sel.g===id?sel.sq:null;
  const v=preview(id),myTurn=g.turn===color&&!pending(id);
  const targets=picked&&myTurn?c.moves({square:picked,verbose:true}).map(m=>m.to):[];
  for(let i=0;i<64;i++){
    const n=color==='b'?63-i:i,f=n%8,r=8-Math.floor(n/8),sq='abcdefgh'[f]+r,queue=pre[id]||[],mine=notes[id]||[];
    const p=v.get(sq);
    const d=document.createElement('div');
    d.className='sq'+((f+r)%2?' d':'')+(g.last.includes(sq)?' last':'')+(picked===sq?' sel':'')+(targets.includes(sq)?' to':'')+(queue.some(m=>sq===m.from||sq===m.to)?' pre':'')+(mine.includes(sq+sq)?' mark':'')+(p&&p.type==='k'&&p.color===g.turn&&c.in_check()?' chk':'');
    if(p)d.innerHTML=svg(p);
    d.dataset.g=id;d.dataset.sq=sq;
    d.onpointerdown=e=>{
      held=false;endHold();
      const press=touch=>{
        if(pre[id]||sel){delete pre[id];sel=null;render()} // cancels first
        else drag={g:id,sq,touch};
      };
      if(e.pointerType==='touch')holdTimer=setTimeout(()=>{held=true;navigator.vibrate?.(30);press(true)},450);
      else if(e.button===2)press(false);
    };
    d.onclick=()=>{
      if(held){held=false;return} // end of a long press, not a tap
      delete notes[id]; // left-click clears this board's arrows
      if(!color||g.result)return render();
      if(!myTurn){
        if(picked&&picked!==sq){(pre[id]||(pre[id]=[])).push({from:picked,to:sq,p:promo});sel=null}
        else sel=p&&p.color===color&&picked!==sq?{g:id,sq}:null;
        return render();
      }
      if(targets.includes(sq)){sel=null;play(id,{from:picked,to:sq,p:promo});return render()}
      sel=p&&p.color===color&&picked!==sq?{g:id,sq}:null;render();
    };
    board.appendChild(d);
  }
  board.oncontextmenu=e=>e.preventDefault();
  board.insertAdjacentHTML('afterend',`<svg class="arrows" data-g="${id}" viewBox="0 0 8 8">${overlay(id)}</svg>`);
  boards.appendChild(el);
}
function tick(){
  if(!S||!S.simul)return;
  let expired=false;
  document.querySelectorAll('.clock').forEach(e=>{
    const g=S.games[e.dataset.g],c=e.dataset.c,run=!g.result&&g.turn===c;
    const t=Math.max(0,g.time[c]-(run?Date.now()-got:0)),s=t/1000;
    e.textContent=Math.floor(s/60)+':'+(Math.floor(s%60*10)/10).toFixed(1).padStart(4,'0');
    e.classList.toggle('on',run);
  });
  if(isHost)for(const g of Object.values(S.games))
    if(!g.result&&Date.now()-g.since>=g.time[g.turn]){settle(g);flag(g);expired=true}
  if(expired)push();
}
setInterval(tick,100);
let lastW=innerWidth;
addEventListener('resize',()=>{if(innerWidth===lastW)return;lastW=innerWidth;S&&S.simul&&render()});
addEventListener('beforeunload',e=>{if(S)e.preventDefault()});
/* ---- Hidden move helper: type "genedih" ---- */
const SF='https://cdnjs.cloudflare.com/ajax/libs/stockfish.js/10.0.2/stockfish.js';
const hint=document.body.appendChild(document.createElement('div'));
hint.id='hint';hint.hidden=true;
let typed='',engine=null,busy=null,lines=[],found={},broken=false,shownHtml='';
addEventListener('keydown',e=>{
  if(e.key==='Escape')hint.hidden=true;
  if(e.target.matches('input,select')||e.key.length!==1)return;
  typed=(typed+e.key.toLowerCase()).slice(-7);
  if(typed==='genedih'){typed='';hint.hidden=!hint.hidden;helper()}
});
function boot(){
  try{
    engine=new Worker(URL.createObjectURL(new Blob([`importScripts("${SF}")`],{type:'text/javascript'})));
  }catch(e){broken=true;return}
  engine.onerror=()=>broken=true;
  engine.onmessage=e=>{
    const m=String(e.data).match(/ multipv (\d) .* pv (\S+)/);
    if(m)lines[m[1]-1]=m[2];
    if(String(e.data).startsWith('bestmove')){
      const c=new Chess(busy);
      found[busy]=lines.map(u=>{const x=new Chess(c.fen()).move({from:u.slice(0,2),to:u.slice(2,4),promotion:u[4]});return x&&{from:x.from,to:x.to,text:`${x.san} (${x.from} to ${x.to})`}}).filter(Boolean);
      busy=null;
    }
  };
  engine.postMessage('setoption name MultiPV value 3');
}
function helper(){
  paint();
  if(hint.hidden)return;
  if(!engine&&!broken)boot();
  let html='<b>Best moves</b>';
  const games=S&&S.simul?Object.entries(S.games).filter(([id,g])=>!g.result&&(me===S.simul||me===id)):[];
  for(const [id,g] of games){
    const mine=me===S.simul?'w':'b',opp=me===S.simul?id:S.simul;
    let text='Waiting for their move';
    if(g.turn===mine){
      text=found[g.fen]?found[g.fen].map((x,i)=>`<span style="color:${RANK[i]}">● ${i+1}. ${x.text}</span>`).join('<br>'):'Thinking…';
      if(!found[g.fen]&&!busy&&!broken){
        busy=g.fen;lines=[];
        engine.postMessage('position fen '+g.fen);engine.postMessage('go movetime 700');
      }
    }
    html+=`<p><b>vs ${esc(nameOf(opp))}</b><br>${text}</p>`;
  }
  if(broken)html='<b>The engine did not load.</b>';
  else if(!games.length)html+='<p>No active games.</p>';
  if(html!==shownHtml)hint.innerHTML=shownHtml=html;
}
setInterval(helper,200);
menu();
</script>
</body>
</html>
