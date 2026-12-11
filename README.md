<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Dijay Document Tracker Submittals</title>
<style>
:root{--bg:#f6f5f2;--card:#fff;--tx:#1d1d1b;--mut:#6b6a66;--bd:#dedcd6;--ac:#c2570c;--acx:#fff;--bad:#b42318;--ok:#177245;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#171716;--card:#222221;--tx:#ecebe7;--mut:#a09f99;--bd:#3a3a38;--ac:#f08a3c;--acx:#1a1a1a;--bad:#f97066;--ok:#4cc38a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#171716;--card:#222221;--tx:#ecebe7;--mut:#a09f99;--bd:#3a3a38;--ac:#f08a3c;--acx:#1a1a1a;--bad:#f97066;--ok:#4cc38a;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:14px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.wrap{max-width:none;width:100%;margin:0;padding:16px 24px}
h1{font-size:20px;margin:0}
header{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:16px}
header p{margin:2px 0 0;color:var(--mut)}
button,input,select,textarea{font:inherit;color:var(--tx);background:var(--card);border:1px solid var(--bd);border-radius:6px;padding:6px 10px}
button{cursor:pointer}
button.p{background:var(--ac);color:var(--acx);border-color:var(--ac);font-weight:600}
button.d{color:var(--bad)}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;margin-bottom:16px}
.stat{background:var(--card);border:1px solid var(--bd);border-radius:8px;padding:10px 12px;cursor:pointer}
.stat b{display:block;font-size:22px}
.stat span{color:var(--mut);font-size:12px}
.stat.bad b{color:var(--bad)}
.bar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px}
.bar input[type=search]{flex:1;min-width:200px}
.tw{overflow-x:auto;background:var(--card);border:1px solid var(--bd);border-radius:8px}
table{width:100%;border-collapse:collapse;min-width:1100px}
th,td{text-align:left;padding:8px 10px;border-bottom:1px solid var(--bd);vertical-align:top}
th{font-size:12px;color:var(--mut);cursor:pointer;white-space:nowrap;user-select:none}
tr:last-child td{border-bottom:0}
.tag{display:inline-block;padding:1px 8px;border-radius:99px;font-size:12px;border:1px solid var(--bd)}
.s-approved,.s-closed{color:var(--ok);border-color:var(--ok)}
.s-rejected{color:var(--bad);border-color:var(--bad)}
.s-submitted{color:var(--ac);border-color:var(--ac)}
.s-underreview,.s-code-1,.s-code-2,.s-code-3,.s-code-4,.s-code-5{border-color:transparent;font-weight:600}
.s-code-1{background:#2e9e5b;color:#fff}
.s-underreview{background:#e6e2d6;color:#3b3a36}
.s-code-2{background:#9acd32;color:#1f2d05}
.s-code-3{background:#d92d20;color:#fff}
.s-code-4{background:#7a1210;color:#fff}
.s-code-5{background:#ffb673;color:#4a2503}
.ty{display:inline-block;padding:1px 8px;border-radius:6px;font-size:12px;background:hsl(var(--h) 65% 89%);color:hsl(var(--h) 60% 22%)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .ty{background:hsl(var(--h) 40% 24%);color:hsl(var(--h) 75% 82%)}}
:root[data-theme="dark"] .ty{background:hsl(var(--h) 40% 24%);color:hsl(var(--h) 75% 82%)}
.od{color:var(--bad);font-weight:600}
.mut{color:var(--mut)}
.dup{color:var(--bad);font-size:12px;font-weight:600}
.dtag{display:inline-block;margin-left:6px;padding:0 6px;border-radius:99px;font-size:11px;font-weight:600;color:var(--bad);border:1px solid var(--bad)}
.empty{padding:30px;text-align:center;color:var(--mut)}
dialog{border:1px solid var(--bd);border-radius:10px;background:var(--card);color:var(--tx);width:min(640px,94vw);padding:18px}
dialog::backdrop{background:rgba(0,0,0,.45)}
.g{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.g label{display:flex;flex-direction:column;gap:3px;font-size:12px;color:var(--mut)}
.g .f{grid-column:1/-1}
.g input,.g select,.g textarea{width:100%}
.act{display:flex;gap:8px;justify-content:flex-end;margin-top:14px}
textarea.bk{width:100%;height:160px;font-family:ui-monospace,Menlo,monospace;font-size:12px}
.note{font-size:12px;color:var(--mut);margin:6px 0}
a.pdf{color:var(--ac);text-decoration:none;white-space:nowrap}
a.pdf:hover{text-decoration:underline}
.pf{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
</style>
</head>
<body>
<div class="wrap">
<header>
  <div><h1>Dijay Document Tracker</h1><p id="sub">Livelink register of drawings, RFIs, submittals, permits and more</p></div>
  <div class="bar" style="margin:0">
    <button id="bk">Backup / restore</button>
    <button class="p" id="add">+ New document</button>
  </div>
</header>

<div class="stats" id="stats"></div>

<div class="bar">
  <input type="search" id="q" placeholder="Search number, title, party, notes…">
  <select id="fp"><option value="">All projects</option></select>
  <select id="ft"><option value="">All types</option></select>
  <select id="fs"><option value="">All statuses</option></select>
  <button id="clr">Clear</button>
</div>

<div class="tw"><table>
<thead><tr id="head"></tr></thead>
<tbody id="rows"></tbody>
</table><div class="empty" id="empty" hidden>No documents match. Add one to get started.</div></div>
</div>

<dialog id="dlg"><form method="dialog" id="frm" onsubmit="return false">
  <h1 id="dt" style="margin-bottom:12px">New document</h1>
  <div class="g">
    <label>Doc number<input id="f_no" required><span class="dup" id="dupmsg" hidden></span></label>
    <label>Revision<input id="f_rev" placeholder="A, 0, 1…"></label>
    <label class="f">Title<input id="f_title" required></label>
    <label>Project<input id="f_proj" list="pl" placeholder="Project name"><datalist id="pl"></datalist></label>
    <label>Type<select id="f_type"></select></label>
    <label>Status<select id="f_stat"></select></label>
    <label>Responsible party<input id="f_who" placeholder="Architect, GC, Engineer…"></label>
    <label>Date issued<input type="date" id="f_iss"></label>
    <label>Review Date<input type="date" id="f_due"></label>
    <label class="f" id="pdfbox">PDF attachment
      <div class="pf"><input type="file" id="f_pdf" accept="application/pdf,.pdf" style="width:auto;flex:1;min-width:200px"><span id="pdfst" class="mut"></span></div>
      <div class="pf"><a class="pdf" id="pdfcur" target="_blank" rel="noopener" hidden></a><button type="button" class="d" id="pdfrm" hidden>Remove PDF</button></div>
    </label>
    <label class="f">Notes / file location<textarea id="f_notes" rows="3"></textarea></label>
  </div>
  <div class="act">
    <button type="button" id="cx">Cancel</button>
    <button type="button" class="p" id="sv">Save</button>
  </div>
</form></dialog>

<dialog id="bdlg">
  <h1 style="margin-bottom:6px">Backup / restore</h1>
  <p class="note">Data is saved automatically in this browser. To keep a copy or move it elsewhere, copy the JSON below and store it in a file. To restore, paste a backup and press Import (this replaces current data).</p>
  <textarea class="bk" id="bt" spellcheck="false"></textarea>
  <p class="note" id="bmsg"></p>
  <div class="act">
    <button id="bcsv">Show as CSV</button>
    <button id="bjson">Show as JSON</button>
    <button id="bcopy">Copy</button>
    <button class="p" id="bimp">Import</button>
    <button id="bclose">Close</button>
  </div>
</dialog>

<script>
var TYPES=["Shop Drawing","RFI","Document Submittal","Material Submittals","Permit","Material Inspection Request","Work Inspection Request","Daily Report","Method Statement","Commissioning Inspection Request","Spare Parts, Tools & Extra Material","Prequalification",""];
var STATS=["Submitted","UnderReview","Code 1","Code 2","Code 3","Code 4","Code 5","Approved","Rejected","Closed"];
var COLS=[["no","Doc #"],["title","Title"],["proj","Project"],["type","Type"],["rev","Rev"],["stat","Status"],["who","Responsible"],["iss","Issued"],["due","Due"]];
var KEY="constructionDocs.v1";
var assets=null,curPdf=null,uploading=false;
var docs=[],sort={k:"due",d:1},editId=null,pendDel=null,quick="";
function $(i){return document.getElementById(i)}
function slug(s){return String(s||"").toLowerCase().replace(/[^a-z0-9]+/g,"-")}
var HUES=[210,275,175,25,335,55,235,195,300,90,10,150];
function typeTag(t){var i=TYPES.indexOf(t);return t?'<span class="ty" style="--h:'+(HUES[i]!==undefined?HUES[i]:0)+'">'+esc(t)+'</span>':""}
function load(){try{var r=localStorage.getItem(KEY);if(r)docs=JSON.parse(r)||[]}catch(e){docs=[]}}
function save(){try{localStorage.setItem(KEY,JSON.stringify(docs))}catch(e){$("sub").textContent="Could not save to browser storage. Use Backup to keep your data."}}
function today(){var d=new Date();return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0")}
function open_(d){return d.stat!=="Approved"&&d.stat!=="Closed"&&d.stat!=="Rejected"}
function overdue(d){return d.due&&open_(d)&&d.due<today()}
function esc(s){return String(s==null?"":s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function fmt(s){if(!s)return"—";var p=s.split("-");return p[2]+"/"+p[1]+"/"+p[0]}
function opts(el,arr,first){el.innerHTML=(first?'<option value="">'+first+'</option>':"")+arr.map(function(a){return'<option>'+esc(a)+'</option>'}).join("")}
function norm(s){return String(s||"").toLowerCase().replace(/\s+/g,"")}
function dkey(d){return norm(d.no)+"|"+norm(d.rev)}
function findDup(){var n=norm($("f_no").value),r=norm($("f_rev").value);if(!n)return null;return docs.filter(function(x){return x.id!==editId&&norm(x.no)===n&&norm(x.rev)===r})[0]||null}
function checkDup(){var x=findDup(),m=$("dupmsg");if(x){m.textContent="Duplicate: "+x.no+(x.rev?" (Rev "+x.rev+")":"")+" already exists - "+x.title;m.hidden=false}else{m.hidden=true;m.textContent=""}return x}
function projects(){var s={};docs.forEach(function(d){if(d.proj)s[d.proj]=1});return Object.keys(s).sort()}
function filtered(){
  var q=$("q").value.toLowerCase(),p=$("fp").value,t=$("ft").value,s=$("fs").value;
  var l=docs.filter(function(d){
    if(p&&d.proj!==p)return false;if(t&&d.type!==t)return false;if(s&&d.stat!==s)return false;
    if(quick==="open"&&!open_(d))return false;
    if(quick==="over"&&!overdue(d))return false;
    if(quick==="week"){var n=new Date(),e=new Date(n.getTime()+7*864e5),es=e.getFullYear()+"-"+String(e.getMonth()+1).padStart(2,"0")+"-"+String(e.getDate()).padStart(2,"0");if(!(d.due&&open_(d)&&d.due>=today()&&d.due<=es))return false}
    if(q&&[d.no,d.title,d.proj,d.who,d.notes,d.type].join(" ").toLowerCase().indexOf(q)<0)return false;
    return true});
  l.sort(function(a,b){var x=a[sort.k]||"",y=b[sort.k]||"";if(!x&&y)return 1;if(x&&!y)return-1;return x<y?-sort.d:x>y?sort.d:0});
  return l}
function render(){
  var pv=$("fp").value;opts($("fp"),projects(),"All projects");$("fp").value=pv;
  opts($("pl"),projects());
  var l=filtered();
  var cnt={};docs.forEach(function(d){var k=dkey(d);cnt[k]=(cnt[k]||0)+1});
  $("head").innerHTML=COLS.map(function(c){return'<th data-k="'+c[0]+'">'+c[1]+(sort.k===c[0]?(sort.d>0?" ▲":" ▼"):"")+'</th>'}).join("")+"<th></th>";
  $("rows").innerHTML=l.map(function(d){
    return"<tr><td><b>"+esc(d.no)+"</b>"+(cnt[dkey(d)]>1?'<span class="dtag">duplicate</span>':"")+"</td><td>"+esc(d.title)+(d.notes?'<div class="mut">'+esc(d.notes)+"</div>":"")+"</td><td>"+esc(d.proj)+"</td><td>"+typeTag(d.type)+"</td><td>"+esc(d.rev)+'</td><td><span class="tag s-'+slug(d.stat)+'">'+esc(d.stat)+"</span></td><td>"+esc(d.who)+"</td><td>"+fmt(d.iss)+'</td><td class="'+(overdue(d)?"od":"")+'">'+fmt(d.due)+(overdue(d)?" · overdue":"")+'</td><td>'+(d.pdf?'<a class="pdf" target="_blank" rel="noopener" href="'+esc(d.pdf.url)+'">📄 View</a>':'<span class="mut"></span>')+'</td><td style="white-space:nowrap"><button data-e="'+d.id+'">Edit</button> <button class="d" data-x="'+d.id+'">'+(pendDel===d.id?"Confirm?":"Delete")+"</button></td></tr>"}).join("");
  $("empty").hidden=l.length>0;
  var o=docs.filter(open_).length,ov=docs.filter(overdue).length;
  var wk=0;try{var n=new Date(),e=new Date(n.getTime()+7*864e5),es=e.getFullYear()+"-"+String(e.getMonth()+1).padStart(2,"0")+"-"+String(e.getDate()).padStart(2,"0");wk=docs.filter(function(d){return d.due&&open_(d)&&d.due>=today()&&d.due<=es}).length}catch(e){}
  $("stats").innerHTML=[["","Total",docs.length,""],["open","Open",o,""],["week","Due in 7 days",wk,""],["over","Overdue",ov,ov?"bad":""]].map(function(s){return'<div class="stat '+s[3]+'" data-q="'+s[0]+'"><b>'+s[2]+"</b><span>"+s[1]+(quick===s[0]&&s[0]?" (filtered)":"")+"</span></div>"}).join("")}
function openForm(id){
  editId=id;var d=docs.filter(function(x){return x.id===id})[0]||{type:TYPES[0],stat:STATS[0],iss:today()};
  curPdf=d.pdf||null;uploading=false;$("f_pdf").value="";$("pdfst").textContent="";showPdf();
  $("dt").textContent=id?"Edit document":"New document";
  $("f_no").value=d.no||"";$("f_rev").value=d.rev||"";$("f_title").value=d.title||"";$("f_proj").value=d.proj||$("fp").value||"";
  $("f_type").value=d.type;$("f_stat").value=d.stat;$("f_who").value=d.who||"";$("f_iss").value=d.iss||"";$("f_due").value=d.due||"";$("f_notes").value=d.notes||"";
  checkDup();$("dlg").showModal()}
function showPdf(){
  $("pdfbox").hidden=!assets;
  var a=$("pdfcur");
  if(curPdf){a.hidden=false;a.href=curPdf.url;a.textContent="📄 "+(curPdf.name||"PDF");$("pdfrm").hidden=false}
  else{a.hidden=true;$("pdfrm").hidden=true}}
function saveForm(){
  if(uploading){$("pdfst").textContent="Wait for the upload to finish…";return}
  if(!$("f_no").value.trim()||!$("f_title").value.trim()){$("f_no").reportValidity();$("f_title").reportValidity();return}
  if(checkDup()){$("f_no").focus();return}
  var d={id:editId||("d"+Date.now()+Math.floor(Math.random()*1e4)),no:$("f_no").value.trim(),rev:$("f_rev").value.trim(),title:$("f_title").value.trim(),proj:$("f_proj").value.trim(),type:$("f_type").value,stat:$("f_stat").value,who:$("f_who").value.trim(),iss:$("f_iss").value,due:$("f_due").value,notes:$("f_notes").value.trim(),pdf:curPdf};
  if(editId)docs=docs.map(function(x){return x.id===editId?d:x});else docs.push(d);
  save();$("dlg").close();render()}
function csv(){
  var h=["no","rev","title","proj","type","stat","who","iss","due","notes","pdfName"];
  return h.join(",")+"\n"+docs.map(function(d){return h.map(function(k){return'"'+String(k==="pdfName"?(d.pdf&&d.pdf.name):d[k]||"").replace(/"/g,'""')+'"'}).join(",")}).join("\n")}
document.addEventListener("click",function(e){
  var t=e.target;
  if(t.dataset.k){sort={k:t.dataset.k,d:sort.k===t.dataset.k?-sort.d:1};render()}
  if(t.dataset.e)openForm(t.dataset.e);
  if(t.dataset.x){if(pendDel===t.dataset.x){docs=docs.filter(function(d){return d.id!==pendDel});pendDel=null;save()}else pendDel=t.dataset.x;render()}
  else if(pendDel){pendDel=null;render()}
  var s=t.closest&&t.closest(".stat");if(s){quick=quick===s.dataset.q?"":s.dataset.q;render()}
});
$("add").onclick=function(){openForm(null)};
$("cx").onclick=function(){$("dlg").close()};
$("sv").onclick=saveForm;
$("f_no").oninput=checkDup;$("f_rev").oninput=checkDup;
["q","fp","ft","fs"].forEach(function(i){$(i).oninput=render});
$("clr").onclick=function(){$("q").value="";$("fp").value="";$("ft").value="";$("fs").value="";quick="";render()};
$("bk").onclick=function(){$("bt").value=JSON.stringify(docs,null,1);$("bmsg").textContent="";$("bdlg").showModal()};
$("bjson").onclick=function(){$("bt").value=JSON.stringify(docs,null,1)};
$("bcsv").onclick=function(){$("bt").value=csv();$("bmsg").textContent="CSV is for viewing in a spreadsheet. Import only accepts JSON."};
$("bcopy").onclick=function(){$("bt").select();try{navigator.clipboard.writeText($("bt").value).then(function(){$("bmsg").textContent="Copied."},function(){$("bmsg").textContent="Selected. Press Ctrl+C to copy."})}catch(e){$("bmsg").textContent="Selected. Press Ctrl+C to copy."}};
$("bimp").onclick=function(){try{var a=JSON.parse($("bt").value);if(!Array.isArray(a))throw 0;docs=a.map(function(d,i){d.id=d.id||("i"+Date.now()+i);return d});save();render();$("bmsg").textContent="Imported "+docs.length+" documents."}catch(e){$("bmsg").textContent="That isn’t valid backup JSON."}};
$("bclose").onclick=function(){$("bdlg").close()};
$("f_pdf").onchange=function(){
  var f=this.files[0];if(!f)return;
  if(!assets){$("pdfst").textContent="PDF storage isn’t available here.";return}
  if(!/pdf$/i.test(f.name)&&f.type!=="application/pdf"){$("pdfst").textContent="Please choose a PDF file.";this.value="";return}
  if(f.size>20*1024*1024){$("pdfst").textContent="File is over the 20 MB limit.";this.value="";return}
  uploading=true;$("pdfst").textContent="Uploading…";
  assets.upload(f).then(function(res){curPdf={id:res.id,url:res.url,name:f.name,size:res.sizeBytes};uploading=false;$("pdfst").textContent="Uploaded.";showPdf()},
    function(err){uploading=false;$("pdfst").textContent="Upload failed"+(err&&err.message?": "+err.message:".")});
};
$("pdfrm").onclick=function(){curPdf=null;$("f_pdf").value="";$("pdfst").textContent="Removed (press Save to apply).";showPdf()};
if(window.claude&&claude.use){claude.use("assets").then(function(a){assets=a;if($("dlg").open)showPdf()},function(){})}
opts($("f_type"),TYPES);opts($("f_stat"),STATS);opts($("ft"),TYPES,"All types");opts($("fs"),STATS,"All statuses");
load();render();
</script>
</body>
</html>
