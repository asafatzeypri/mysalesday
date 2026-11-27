<html lang="he" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>מעקב כמויות יומי</title>
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
--bg:#f6f5f1;--card:#fff;--tx:#1c1c1a;--mut:#6b6a66;--ac:#1d6b57;--bd:#dedcd5}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#161615;--card:#222221;--tx:#efeee9;--mut:#9a9890;--ac:#4fc3a1;--bd:#3a3a38}}
:root[data-theme="dark"]{--bg:#161615;--card:#222221;--tx:#efeee9;--mut:#9a9890;--ac:#4fc3a1;--bd:#3a3a38}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",Arial,sans-serif;padding:16px;max-width:520px;margin-inline:auto}
h1{font-size:20px;margin:4px 0 14px}
.nav{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:12px}
.nav button{width:44px;height:44px;font-size:20px}
.nav .m{flex:1;text-align:center}.nav input{font:inherit;font-size:17px;padding:8px;border:1px solid var(--bd);border-radius:8px;background:var(--card);color:var(--tx);width:100%;box-sizing:border-box;text-align:center}h2{font-size:16px;margin:18px 2px 8px}
button{border:1px solid var(--bd);background:var(--card);color:var(--tx);border-radius:10px;cursor:pointer;font:inherit}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:6px 14px}
.row{display:flex;align-items:center;justify-content:space-between;padding:10px 0;border-bottom:1px solid var(--bd)}
.row:last-child{border:0}
.row label{font-weight:500}
.row input{width:110px;font:inherit;padding:8px 10px;border:1px solid var(--bd);border-radius:8px;background:var(--bg);color:var(--tx);text-align:left;direction:ltr}
.tot{display:flex;justify-content:space-between;margin:14px 2px;font-size:18px;font-weight:700}
.tot span:last-child{color:var(--ac)}
.exp{width:100%;padding:14px;background:var(--ac);color:#fff;border:0;font-weight:600;font-size:16px}
.note{color:var(--mut);font-size:13px;margin-top:10px;text-align:center;min-height:18px}
.hist{margin-top:18px;overflow-x:auto}
table{border-collapse:collapse;width:100%;font-size:14px}
th,td{padding:6px 8px;border-bottom:1px solid var(--bd);text-align:center;white-space:nowrap}
th{color:var(--mut);font-weight:500}
</style>
</head>
<body>
<h1>מעקב כמויות יומי</h1>
<div class="nav"><button id="next" aria-label="יום הבא">›</button><div class="m"><input type="date" id="day"></div><button id="prev" aria-label="יום קודם">‹</button></div>
<div class="card" id="rows"></div>
<div class="tot"><span>סה״כ כמות ליום</span><span id="dtotal">0</span></div>
<h2 id="mtitle"></h2>
<div class="card" id="msum"></div>
<button class="exp" id="export">ייצוא לאקסל</button>
<div class="note" id="note"></div>
<div class="hist"><table id="hist"></table></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script>
const ITEMS=["Vod","HBO","Int","TV","Energy","Fiber"];
const HM=["ינואר","פברואר","מרץ","אפריל","מאי","יוני","יולי","אוגוסט","ספטמבר","אוקטובר","נובמבר","דצמבר"];
let data={};
try{data=JSON.parse(localStorage.getItem("pt2")||"null")||{};
 if(!Object.keys(data).length){const o=JSON.parse(localStorage.getItem("pt")||"{}");for(const k in o)data[k+"-01"]=o[k]}}catch(e){}
const iso=d=>d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0");
let cur=iso(new Date());
const save=()=>{try{localStorage.setItem("pt2",JSON.stringify(data))}catch(e){}};
const num=v=>Number(v)||0;
const dt=k=>ITEMS.reduce((s,i)=>s+num((data[k]||{})[i]),0);
const days=mk=>Object.keys(data).filter(k=>k.startsWith(mk)&&dt(k)>0).sort();
const msum=mk=>{const r={};ITEMS.forEach(i=>r[i]=days(mk).reduce((s,k)=>s+num(data[k][i]),0));r.t=ITEMS.reduce((s,i)=>s+r[i],0);return r};
const fmt=n=>(Math.round(n*100)/100).toLocaleString("he-IL");
function render(){
  document.getElementById("day").value=cur;
  const d=data[cur]||{},r=document.getElementById("rows");r.innerHTML="";
  ITEMS.forEach(i=>{
    const row=document.createElement("div");row.className="row";
    const l=document.createElement("label");l.textContent=i;
    const inp=document.createElement("input");inp.type="number";inp.inputMode="decimal";inp.step="any";inp.placeholder="כמות";inp.value=d[i]??"";
    inp.oninput=()=>{(data[cur]=data[cur]||{})[i]=inp.value===""?"":num(inp.value);save();sums()};
    row.append(l,inp);r.append(row);
  });
  sums();
}
function sums(){
  document.getElementById("dtotal").textContent=fmt(dt(cur))+"";
  const mk=cur.slice(0,7),s=msum(mk);
  document.getElementById("mtitle").textContent="סיכום כמויות "+HM[+mk.slice(5)-1]+" "+mk.slice(0,4)+" ("+days(mk).length+" ימים)";
  document.getElementById("msum").innerHTML=ITEMS.map(i=>'<div class="row"><span>'+i+'</span><b>'+fmt(s[i])+'</b></div>').join("")+'<div class="row"><b>סה״כ כמות חודשי</b><b style="color:var(--ac)">'+fmt(s.t)+'</b></div>';
  const ms=[...new Set(Object.keys(data).filter(k=>dt(k)>0).map(k=>k.slice(0,7)))].sort().reverse();
  document.getElementById("hist").innerHTML="<tr><th>חודש</th>"+ITEMS.map(i=>"<th>"+i+"</th>").join("")+"<th>סה״כ</th></tr>"+
    ms.map(x=>{const q=msum(x);return "<tr><td>"+x.slice(5)+"/"+x.slice(2,4)+"</td>"+ITEMS.map(i=>"<td>"+(fmt(q[i])||"")+"</td>").join("")+"<td><b>"+fmt(q.t)+"</b></td></tr>"}).join("");
}
const go=n=>{const d=new Date(cur+"T12:00:00");d.setDate(d.getDate()+n);cur=iso(d);render()};
document.getElementById("prev").onclick=()=>go(-1);
document.getElementById("next").onclick=()=>go(1);
document.getElementById("day").onchange=e=>{if(e.target.value){cur=e.target.value;render()}};
const note=t=>document.getElementById("note").textContent=t;
document.getElementById("export").onclick=async()=>{
  const ks=Object.keys(data).filter(k=>dt(k)>0).sort();
  if(!ks.length){note("אין נתונים לייצוא עדיין");return}
  const ms=[...new Set(ks.map(k=>k.slice(0,7)))];
  const h1=["תאריך",...ITEMS,"סה״כ"],r1=ks.map(k=>[k,...ITEMS.map(i=>num(data[k][i])),dt(k)]);
  const h2=["חודש",...ITEMS,"סה״כ"],r2=ms.map(x=>{const q=msum(x);return [x,...ITEMS.map(i=>q[i]),q.t]});
  let file,name;
  try{
    const wb=XLSX.utils.book_new();wb.Workbook={Views:[{RTL:true}]};
    [["סיכום חודשי",h2,r2],["יומי",h1,r1]].forEach(([n,h,r])=>{
      const ws=XLSX.utils.aoa_to_sheet([h,...r]);ws["!cols"]=h.map(()=>({wch:12}));XLSX.utils.book_append_sheet(wb,ws,n)});
    file=XLSX.write(wb,{bookType:"xlsx",type:"array"});name="price-tracker.xlsx";
  }catch(e){
    file="\ufeff"+[h2,...r2].map(r=>r.join(",")).join("\n");name="price-tracker.csv";
  }
  try{
    const dl=await claude.use("downloads");
    if(!dl){note("הורדת קבצים לא זמינה בתצוגה הזו");return}
    await dl.save({filename:name,data:file});note("הקובץ נשמר");
  }catch(e){note(e&&e.code==="declined"?"השמירה בוטלה":"לא ניתן לשמור כאן")}
};
render();
</script>
</body>
</html>
