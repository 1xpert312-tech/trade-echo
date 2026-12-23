# const KEY="trade-echo-v1";
const today=()=>new Date().toISOString().slice(0,10);
let state=JSON.parse(localStorage.getItem(KEY)||'{"startBalance":0,"trades":[]}');
const normalizeTrade=t=>({...t,pnl:t.result==="loss"?-Math.abs(Number(t.pnl)||0):t.result==="win"?Math.abs(Number(t.pnl)||0):0});
state.trades=(state.trades||[]).map(normalizeTrade);\nlocalStorage.setItem(KEY,JSON.stringify(state));
const $=id=>document.getElementById(id);
const money=n=>new Intl.NumberFormat("ru-RU",{maximumFractionDigits:2}).format(Number(n)||0)+" ₽";
const save=()=>{localStorage.setItem(KEY,JSON.stringify(state));render()};
const total=()=>state.trades.reduce((s,t)=>s+Number(t.pnl),0);
const stats=()=>{let wins=state.trades.filter(t=>t.result==="win"),loss=state.trades.filter(t=>t.result==="loss");let grossWin=wins.reduce((s,t)=>s+Math.max(0,+t.pnl),0),grossLoss=Math.abs(loss.reduce((s,t)=>s+Math.min(0,+t.pnl),0));return {wins,loss,grossWin,grossLoss,rate:state.trades.length?wins.length/state.trades.length*100:0}};
function addTrade(data){const trade=normalizeTrade({id:crypto.randomUUID?crypto.randomUUID():String(Date.now()+Math.random()),...data});state.trades.unshift(trade);save()}
function render(){
 const s=stats(),p=total(),bal=Number(state.startBalance||0)+p;
 $("balance").textContent=money(bal);$("profit").textContent=(p>0?"+":"")+money(p);$("profit").className="metric "+(p>=0?"positive":"negative");
 $("count").textContent=state.trades.length;$("winrate").textContent=s.rate.toFixed(1)+"%";
 $("wins").textContent=s.wins.length;$("losses").textContent=s.loss.length;$("average").textContent=money(state.trades.length?p/state.trades.length:0);$("pf").textContent=s.grossLoss?(s.grossWin/s.grossLoss).toFixed(2):(s.grossWin?"∞":"—");
 $("recent").innerHTML=state.trades.slice(0,5).map(t=>`<div class="row" style="padding:9px 0;border-bottom:1px solid var(--line)"><div><b>${esc(t.asset||"Без названия")}</b><div class="hint">${t.date} · ${t.time||"—"}</div></div><b class="${+t.pnl>=0?"positive":"negative"}">${+t.pnl>0?"+":""}${money(t.pnl)}</b></div>`).join("")||'<div class="empty">Сделок пока нет</div>';
 $("tradeRows").innerHTML=state.trades.map(t=>`<tr><td>${t.date}</td><td>${t.time||"—"}</td><td>${esc(t.asset||"—")}</td><td>${money(t.stake)}</td><td class="${+t.pnl>=0?"positive":"negative"}">${+t.pnl>0?"+":""}${money(t.pnl)}</td><td>${t.result==="win"?"Победа":t.result==="loss"?"Убыток":"Возврат"}</td><td><button class="secondary" data-delete="${t.id}">Удалить</button></td></tr>`).join("");
 $("journalEmpty").classList.toggle("hidden",!!state.trades.length);$("journalCount").textContent=state.trades.length+" записей";
 const days={};state.trades.forEach(t=>{days[t.date]??={count:0,wins:0,loss:0,pnl:0};let d=days[t.date];d.count++;d.pnl+=+t.pnl;if(t.result==="win")d.wins++;if(t.result==="loss")d.loss++});
 const dayList=Object.entries(days).sort((a,b)=>b[0].localeCompare(a[0]));
 $("days").innerHTML=dayList.map(([date,d])=>`<tr><td>${date}</td><td>${d.count}</td><td>${d.wins}</td><td>${d.loss}</td><td class="${d.pnl>=0?"positive":"negative"}">${d.pnl>0?"+":""}${money(d.pnl)}</td></tr>`).join("");
 $("daysEmpty").classList.toggle("hidden",!!dayList.length);
 $("bars").innerHTML=dayList.slice(0,10).map(([date,d])=>`<div><div class="row"><span>${date}</span><b class="${d.pnl>=0?"positive":"negative"}">${d.pnl>0?"+":""}${money(d.pnl)}</b></div><div style="height:6px;background:var(--line);border-radius:8px;margin-top:5px;overflow:hidden"><div style="height:100%;width:${Math.min(100,Math.abs(d.pnl)/(Math.max(1,...dayList.map(x=>Math.abs(x[1].pnl))))*100)}%;background:${d.pnl>=0?"var(--green)":"var(--red)"}"></div></div></div>`).join("")||'<div class="empty">Нет данных</div>';
 $("startBalance").value=state.startBalance||0;
}
function esc(v){return String(v).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
document.querySelectorAll("nav button").forEach(b=>b.addEventListener("click",()=>show(b.dataset.tab)));
document.querySelectorAll("[data-go]").forEach(b=>b.addEventListener("click",()=>show(b.dataset.go)));
function show(tab){document.querySelectorAll("main section").forEach(s=>s.classList.toggle("hidden",s.id!==tab));document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.tab===tab))}
$("quickForm").date.value=today();
$("quickForm").addEventListener("submit",e=>{e.preventDefault();let f=new FormData(e.target);addTrade({date:f.get("date"),asset:f.get("asset"),stake:+f.get("stake"),result:f.get("result"),pnl:+f.get("pnl"),time:f.get("time"),note:f.get("note")});e.target.reset();$("quickForm").date.value=today();show("journal")});
$("tradeRows").addEventListener("click",e=>{let id=e.target.dataset.delete;if(id&&confirm("Удалить эту сделку?")){state.trades=state.trades.filter(t=>t.id!==id);save()}});
$("settingsForm").addEventListener("submit",e=>{e.preventDefault();state.startBalance=+$("startBalance").value;save();alert("Начальный баланс сохранён")});
function download(name,content,type){let a=document.createElement("a"),u=URL.createObjectURL(new Blob([content],{type}));a.href=u;a.download=name;a.click();URL.revokeObjectURL(u)}
$("backup").onclick=()=>download("trade-echo-backup.json",JSON.stringify(state,null,2),"application/json");
$("export").onclick=()=>{let rows=[["Дата","Время","Актив","Сумма","Результат","P/L","Комментарий"],...state.trades.map(t=>[t.date,t.time,t.asset,t.stake,t.result,t.pnl,t.note])];download("trade-echo.csv","\ufeff"+rows.map(r=>r.map(v=>'"'+String(v??"").replace(/"/g,'""')+'"').join(";")).join("\n"),"text/csv;charset=utf-8")};
$("importFile").onchange=async e=>{try{let x=JSON.parse(await e.target.files[0].text());if(!Array.isArray(x.trades))throw Error();if(confirm("Заменить текущие данные резервной копией?")){state=x;save();alert("Импорт завершён")}}catch{alert("Не удалось прочитать резервную копию")}};
if("serviceWorker" in navigator)window.addEventListener("load",()=>navigator.serviceWorker.register("./sw.js"));
render();
TRADE ECHO — личный торговый дневник
