<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Smart Dairy</title>
<style>
body{margin:0;font-family:Arial,sans-serif;background:#f4f8f9;color:#000}
header{background:#dceef1;color:#000;padding:14px 20px;font-size:22px;font-weight:bold}
nav{display:flex;flex-wrap:wrap;gap:8px;padding:12px 20px}
[hidden]{display:none!important}
button{background:#fff;color:#000;border:1px solid #000;border-radius:5px;padding:10px 16px;font-size:15px;cursor:pointer}
nav button.on{background:#dceef1;font-weight:bold}
section{display:none;margin:0 20px 20px;background:#fff;padding:18px;border-radius:8px}section.on{display:block}
label{display:inline-block;margin:0 14px 12px 0;font-size:14px}input,select,textarea{display:block;padding:8px;margin-top:4px;font-size:15px;min-width:190px}
a{display:inline-block;margin:6px 8px 0 0;padding:8px 12px;border:1px solid #000;border-radius:5px;background:#fff;color:#000;text-decoration:none}
.item{background:#eaf4f6;border-radius:6px;padding:10px 12px;margin:8px 0}
#msg{margin:0 20px 10px;color:#000;font-weight:bold;min-height:20px}
</style></head><body>
<header>Smart Dairy Monitoring and Management</header>
<section id="login" class="on"><h3>Login</h3><p>Use the ID and password given to you by the dairy.</p><form id="fl"><label>ID<input name="user" required autocomplete="username"></label><label>Password<input name="pass" type="password" required autocomplete="current-password"></label><br><button>Login</button></form></section>
<nav hidden><button data-t="milk">Milk entry</button><button data-t="note">Send notice</button><button data-t="me">Member page</button><button id="out">Logout</button></nav>
<div id="msg" role="status"></div>
<section id="milk"><h3>Milk collection entry</h3><form id="fm">
<label>Member number<input name="id" required></label><label>Mobile number<input name="mobile" type="tel" pattern="[0-9]{10}" title="10 digits" required></label><label>Shift<select name="shift"><option>Morning</option><option>Evening</option></select></label><label>Milk type<select name="type"><option>Cow</option><option>Buffalo</option></select></label><br>
<label>Quantity (litres)<input name="litres" type="number" step="0.1" min="0.1" required></label><label>Fat %<input name="fat" type="number" step="0.1" min="0" max="15" required></label><label>SNF %<input name="snf" type="number" step="0.1" min="0" max="15" required></label><label>Temperature °C<input name="temp" type="number" step="0.1" required></label><label>Clot-on-boiling test<select name="cob"><option>Pass</option><option>Fail</option></select></label><br><button>Save record</button></form><div id="records"></div></section>
<section id="note"><h3>Notice to all dairy members</h3><form id="fn"><label>Message<textarea name="text" rows="3" cols="50" required></textarea></label><br><button>Save notice</button></form><div id="send"></div></section>
<section id="me"><h3>Member page</h3><p id="hello"></p><input id="sel" type="hidden"><div id="inbox"></div></section>
<script>
let d={records:[],notes:[]};
try{d=JSON.parse(localStorage.getItem('dairy2'))||d}catch(e){}
// Sample accounts for the demo. A hosted site must check passwords on the server.
const members={'101':'milk101','102':'milk102','103':'milk103'},operator={id:'admin',pass:'dairy123'};
const $=q=>document.querySelector(q),val=f=>Object.fromEntries(new FormData(f));
const say=t=>$('#msg').textContent=t,now=()=>new Date().toLocaleString('en-IN');
function list(el,rows){el.replaceChildren(...(rows.length?rows:['Nothing yet']).map(t=>Object.assign(document.createElement('div'),{className:'item',textContent:t})))}
function links(m,t){return [['Send on WhatsApp','https://wa.me/91'+m+'?text='+encodeURIComponent(t)],['Send SMS','sms:+91'+m+'?body='+encodeURIComponent(t)]].map(([n,u])=>Object.assign(document.createElement('a'),{textContent:n,href:u,target:'_blank',rel:'noopener'}))}
const msgOf=r=>`Dairy record (member ${r.id}) ${r.time}: ${r.shift} ${r.type} milk ${r.litres} L, fat ${r.fat}%, SNF ${r.snf}%. Status: ${r.status}.`;
function draw(){
 try{localStorage.setItem('dairy2',JSON.stringify(d))}catch(e){}
 list($('#records'),[...d.records].reverse().map(r=>`${r.time} | Member ${r.id} | ${r.shift} | ${r.type} | ${r.litres} L | Fat ${r.fat}% | SNF ${r.snf}% | ${r.temp} °C | ${r.status}`));
 [...d.records].reverse().forEach((r,i)=>{if(r.mobile){const el=$('#records').children[i];el.append(document.createElement('br'),...links(r.mobile,msgOf(r)))}});
 inbox();
}
function inbox(){const id=$('#sel').value.trim();list($('#inbox'),d.notes.filter(n=>id&&(n.to=='all'||n.to==id)).reverse().map(n=>n.time+' : '+n.text))}
document.querySelectorAll('nav button[data-t]').forEach(b=>b.onclick=()=>{document.querySelectorAll('nav button,section').forEach(x=>x.classList.remove('on'));b.classList.add('on');$('#'+b.dataset.t).classList.add('on');say('')});
function show(t){document.querySelectorAll('nav button,section').forEach(x=>x.classList.remove('on'));const b=$('[data-t='+t+']');if(b)b.classList.add('on');$('#'+t).classList.add('on')}
$('#fl').onsubmit=e=>{e.preventDefault();const v=val(e.target),u=v.user.trim();const op=u===operator.id&&v.pass===operator.pass;
if(!op&&!(Object.hasOwn(members,u)&&members[u]===v.pass))return say('Wrong ID or password');
e.target.reset();$('nav').hidden=false;document.querySelectorAll('nav button[data-t]').forEach(b=>b.hidden=op?b.dataset.t=='me':b.dataset.t!='me');
$('#sel').value=op?'':u;$('#hello').textContent='Member number '+u;draw();show(op?'milk':'me');say('')};
$('#out').onclick=()=>{$('nav').hidden=true;$('#sel').value='';draw();show('login');say('')};
$('#fm').onsubmit=e=>{e.preventDefault();const r=val(e.target);r.id=r.id.trim();if(!Object.hasOwn(members,r.id))return say('This member number has no login. Check the number.');const min=r.type=='Cow'?[3.2,8.3]:[6,9];r.time=now();r.status=r.cob=='Fail'?'Rejected':(+r.fat<min[0]||+r.snf<min[1])?'Check quality':'Accepted';d.records.push(r);d.notes.push({to:r.id,time:r.time,text:`${r.shift} milk: ${r.litres} L, fat ${r.fat}%, SNF ${r.snf}%. Status: ${r.status}.`});e.target.reset();draw();say('Record saved: '+r.status+'. Tap a button below to send it to the phone.')};
$('#fn').onsubmit=e=>{e.preventDefault();d.notes.push({to:'all',time:now(),text:val(e.target).text});e.target.reset();draw();const all=[...new Map(d.records.filter(r=>r.mobile).map(r=>[r.mobile,r.id]))],t=d.notes[d.notes.length-1].text;
$('#send').replaceChildren(...all.map(([m,id])=>{const el=document.createElement('div');el.className='item';el.append('Member '+id+' ('+m+')',document.createElement('br'),...links(m,'Dairy notice: '+t));return el}));
say('Notice saved. Send it to each phone below.')};
draw();
</script></body></html>
