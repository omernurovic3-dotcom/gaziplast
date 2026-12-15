# gaziplast


<!DOCTYPE html>

<html lang="sr">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>GAZIPLAST CRM</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>

*{box-sizing:border-box}

body{margin:0;background:#101419;color:#eee;font-family:Arial}

header{background:#151e24;padding:18px;border-bottom:2px solid #00c878;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px}

header h1{color:#00e58a;margin:0;font-size:24px}

button{background:#00a968;color:white;border:0;border-radius:6px;padding:10px 13px;cursor:pointer;font-weight:bold;margin:3px}

button:hover{background:#00c77b}

button.secondary{background:#343f48}

button.danger{background:#b83b3b}

input,select{background:#222c33;color:white;border:1px solid #45545e;border-radius:5px;padding:9px;width:100%;min-width:65px}

label{font-size:12px;color:#aebbc3;display:block;margin:5px 0}

.layout{display:grid;grid-template-columns:290px 1fr;gap:15px;padding:15px}

.panel{background:#192229;border:1px solid #303d45;border-radius:9px;padding:14px;margin-bottom:15px}

h2{font-size:17px;color:#00e58a;margin-top:0}

h3{font-size:14px;color:#d5e4e9}

.price-grid{display:grid;grid-template-columns:1fr 95px;gap:7px;align-items:center}

.price-grid label{font-size:12px}

.quote-list{display:flex;flex-direction:column;gap:7px}

.quote-item{padding:10px;background:#26343d;border-radius:6px;display:flex;justify-content:space-between;align-items:center;gap:5px;font-size:13px;white-space:pre-line}

.quote-item button{font-size:11px;padding:7px}

.client-grid{display:grid;grid-template-columns:1fr 1fr 100px;gap:10px}

.toolbar{display:flex;gap:5px;flex-wrap:wrap;margin-bottom:12px}

.table-wrap{overflow-x:auto}

table{width:100%;border-collapse:collapse;min-width:900px}

th,td{border:1px solid #394750;padding:8px;text-align:center;vertical-align:middle}

th{background:#25343c;color:#00e58a;font-size:12px}

td{background:#1b272e}

.drawing{width:220px;height:290px;max-width:100%;background:#e7edf0;border-radius:6px;display:block;margin:auto}

.dimension{width:85px}

.total{background:#123d31;padding:17px;text-align:right;border-radius:8px;font-size:22px;color:#00ff9a;font-weight:bold}

.hidden{display:none}

.summary{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;margin-top:15px}

.preview-panel{margin-top:15px}

@media(max-width:850px){.layout{grid-template-columns:1fr}.client-grid{grid-template-columns:1fr}}

</style>

</head>

<body>

<header>

<h1>GAZIPLAST CRM</h1>

<div>

<button onclick="novaPonuda()">+ Nova ponuda</button>

<button onclick="napraviPDF()">📄 PDF ponuda</button>

</div>

</header>

<div class="layout">

<aside class="left">

<div class="panel">

<h2>📂 Ponude</h2>

<div id="listaPonuda" class="quote-list"></div>

</div>

<div class="panel">

<h2>⚙️ Cenovnik</h2>

<button class="secondary" onclick="toggleCenovnik()">Prikaži / Sakrij cenovnik</button>

<div id="cenovnikPanel" class="hidden">

<h3>PROZORI €/m²</h3>

<div class="price-grid">

<label>Profil 82</label><input id="c_prozor82" type="number" value="150">

<label>Profil 92</label><input id="c_prozor92" type="number" value="180">

<label>Troslojno staklo</label><input id="c_staklo3" type="number" value="15">

</div>

<h3>VRATA €/m²</h3>

<div class="price-grid">

<label>Ulazna vrata</label><input id="c_vrata_ulazna" type="number" value="250">

<label>Skriveno krilo</label><input id="c_vrata_skriveno" type="number" value="300">

</div>

<h3>ROLETNE €/m²</h3>

<div class="price-grid">

<label>Spoljašnja</label><input id="c_roletna_spoljna" type="number" value="70">

<label>Unutrašnja</label><input id="c_roletna_unutra" type="number" value="55">

</div>

<h3>KOMARNICI €/m²</h3>

<div class="price-grid">

<label>Komarnik</label><input id="c_komarnik" type="number" value="35">

</div>

<h3>KLIZNI SISTEMI €/m²</h3>

<div class="price-grid">

<label>PSK</label><input id="c_psk" type="number" value="300">

<label>HST</label><input id="c_hst" type="number" value="500">

</div>

<h3>BOJE €/m²</h3>

<div class="price-grid">

<label>Antracit</label><input id="c_antracit" type="number" value="20">

<label>Hrast</label><input id="c_hrast" type="number" value="25">

<label>Mix boja</label><input id="c_mix" type="number" value="35">

</div>

<button onclick="sacuvajCenovnik()">Sačuvaj cenovnik</button>

</div>

</div>

</aside>

<main>

<div class="panel">

<h2>📋 Podaci ponude</h2>

<div class="client-grid">

<div><label>Ime i prezime / Firma</label><input id="klijent" placeholder="Naziv klijenta"></div>

<div><label>Telefon</label><input id="telefon" placeholder="Telefon"></div>

<div><label>Popust %</label><input id="popust" type="number" value="0" min="0" max="100"></div>

</div>

</div>

<div class="panel">

<h2>➕ Dodavanje elemenata</h2>

<div class="toolbar">

<button onclick="dodajRed('Prozor')">+ Prozor</button>

<button onclick="dodajRed('Vrata')">+ ALU vrata</button>

<button onclick="dodajRed('Roletna')">+ Roletna</button>

<button onclick="dodajRed('Komarnik')">+ Komarnik</button>

<button onclick="dodajRed('Klizni')">+ Klizni sistem</button>

</div>

</div>

<div class="panel">

<h2>🪟 Tehnički prikaz stolarije</h2>

<div class="table-wrap">

<table>

<thead><tr>

<th>Tip</th><th>Širina mm</th><th>Visina mm</th>

<th>Profil / Tip</th><th>Prečke</th>

<th>Opcije</th><th>Crtež</th><th>Brisanje</th>

</tr></thead>

<tbody id="tabela"></tbody>

</table>

</div>

<div class="summary">

<div><label>Ukupan iznos sa popustom</label><div class="total" id="rezultat">0.00 €</div></div>

</div>

</div>

<div class="panel">

<h2>📐 Pregled crteža</h2>

<div id="velikiPregled"></div>

</div>

</main>

</div>

<script>

let counter=0,ukupno=0;

let svePonude=JSON.parse(localStorage.getItem("svePonude")||"[]");

let aktivnaPonuda=null;

const $=id=>document.getElementById(id);

const cenovnikIds=[

"c_prozor82","c_prozor92","c_staklo3",

"c_vrata_ulazna","c_vrata_skriveno",

"c_roletna_spoljna","c_roletna_unutra",

"c_komarnik","c_psk","c_hst",

"c_antracit","c_hrast","c_mix"

];

function toggleCenovnik(){

$("cenovnikPanel").classList.toggle("hidden");

}

function sacuvajCenovnik(){

let data={};

cenovnikIds.forEach(id=>data[id]=$(id).value);

localStorage.setItem("gaziplastCenovnik",JSON.stringify(data));

alert("Cenovnik je sačuvan.");

}

function ucitajCenovnik(){

let data=JSON.parse(localStorage.getItem("gaziplastCenovnik")||"{}");

cenovnikIds.forEach(id=>{if(data[id]!==undefined)$(id).value=data[id]});

}

function cena(id){return parseFloat($(id).value)||0}

function novaPonuda(){

if(aktivnaPonuda&&!confirm("Započeti novu ponudu?"))return;

$("tabela").innerHTML="";

$("klijent").value="";

$("telefon").value="";

$("popust").value=0;

$("velikiPregled").innerHTML="";

aktivnaPonuda={

id:Date.now(),

broj:String(svePonude.length+1).padStart(3,"0"),

datum:new Date().toLocaleDateString("sr-RS"),

stavke:[]

};

izracunaj();

}

function dodajRed(tip,podaci={}){

let row=document.createElement("tr");

let id="crtez_"+(counter++);

let konfiguracija="";

if(tip==="Prozor"){

konfiguracija=`

<select class="opt" onchange="update('${id}')">

<option value="82">Profil 82</option>

<option value="92">Profil 92</option>

</select>

<select class="staklo" onchange="update('${id}')">

<option value="2">Dvoslojno</option>

<option value="3">Troslojno</option>

</select>`;

}

if(tip==="Vrata"){

konfiguracija=`

<select class="vrata" onchange="update('${id}')">

<option value="ulazna">ALU ulazna</option>

<option value="skriveno">Skriveno krilo</option>

</select>

<select class="staklo" onchange="update('${id}')">

<option value="2">Panel</option>

<option value="3">Staklo</option>

</select>`;

}

if(tip==="Roletna"){

konfiguracija=`<select class="roletna">

<option value="spoljna">Spoljašnja</option>

<option value="unutra">Unutrašnja</option>

</select>`;

}

if(tip==="Klizni"){

konfiguracija=`

<select class="klizni"><option value="psk">PSK</option><option value="hst">HST</option></select>

<select class="staklo"><option value="2">Dvoslojno</option><option value="3">Troslojno</option></select>`;

}

let precke="";

if(["Prozor","Vrata","Klizni"].includes(tip)){

precke=`

<label>Horizontalne</label>

<select class="hprecke" onchange="update('${id}')">

<option value="0">0</option><option value="1">1</option>

<option value="2" selected>2</option><option value="3">3</option>

</select>

<label>Vertikalne</label>

<select class="vprecke" onchange="update('${id}')">

<option value="0">0</option><option value="1">1</option><option value="2">2</option>

</select>

<label>Krilo</label>

<select class="krilo" onchange="update('${id}')">

<option value="1">Jedno krilo</option><option value="2">Dva krila</option>

</select>`;

}

let boja=`

<select class="boja" onchange="izracunaj()">

<option value="bela">Bela</option>

<option value="antracit">Antracit</option>

<option value="hrast">Hrast</option>

<option value="mix">Mix</option>

</select>`;

row.innerHTML=`

<td><strong>${tip}</strong></td>

<td><input class="s dimension" type="number" min="1" placeholder="1000" oninput="update('${id}')"></td>

<td><input class="v dimension" type="number" min="1" placeholder="1400" oninput="update('${id}')"></td>

<td>${konfiguracija}</td>

<td>${precke}</td>

<td>${boja}</td>

<td><canvas id="${id}" class="drawing" width="600" height="800"></canvas></td>

<td><button class="danger" onclick="obrisiRed(this)">X</button></td>`;

$("tabela").appendChild(row);

Object.entries(podaci||{}).forEach(([key,value])=>{

let input=row.querySelector("."+key);

if(input&&value!==undefined&&value!==null)input.value=value;

});

update(id);

}

function crtaj(id){

let canvas=$(id);

if(!canvas)return;

let row=canvas.closest("tr");

let ctx=canvas.getContext("2d");

let W=600,H=800;

ctx.clearRect(0,0,W,H);

ctx.fillStyle="#e9eef1";

ctx.fillRect(0,0,W,H);

let width=parseFloat(row.querySelector(".s")?.value)||0;

let height=parseFloat(row.querySelector(".v")?.value)||0;

if(!width||!height){

ctx.fillStyle="#53636c";

ctx.font="26px Arial";

ctx.textAlign="center";

ctx.fillText("UNESI DIMENZIJE",W/2,H/2);

return;

}

let tip=row.cells[0].innerText;

let hPrecke=parseInt(row.querySelector(".hprecke")?.value||0);

let vPrecke=parseInt(row.querySelector(".vprecke")?.value||0);

let krila=parseInt(row.querySelector(".krilo")?.value||1);

let scale=Math.min(390/width,620/height);

let cw=width*scale,ch=height*scale;

let x=(W-cw)/2,y=(H-ch)/2;

let ram=Math.max(13,Math.min(cw,ch)*.045);

ctx.fillStyle="#b5bdc3";

ctx.fillRect(x+8,y+8,cw,ch);

ctx.fillStyle="#343b40";

ctx.fillRect(x,y,cw,ch);

ctx.fillStyle="#f4f6f7";

ctx.fillRect(x+ram,y+ram,cw-2*ram,ch-2*ram);

let ix=x+ram*1.7,iy=y+ram*1.7;

let iw=cw-ram*3.4,ih=ch-ram*3.4;

let isDoor=tip==="Vrata";

if(tip==="Prozor"||tip==="Klizni"){

ctx.fillStyle="#9dc9dd";

ctx.fillRect(ix,iy,iw,ih);

ctx.strokeStyle="#e8f8ff";

ctx.lineWidth=5;

ctx.beginPath();

ctx.moveTo(ix+iw*.1,iy+ih*.15);

ctx.lineTo(ix+iw*.35,iy+ih*.15);

ctx.lineTo(ix+iw*.1,iy+ih*.4);

ctx.stroke();

ctx.beginPath();

ctx.moveTo(ix+iw*.65,iy+ih*.1);

ctx.lineTo(ix+iw*.9,iy+ih*.1);

ctx.lineTo(ix+iw*.65,iy+ih*.35);

ctx.stroke();

}

if(isDoor){

let glassType=row.querySelector(".staklo")?.value;

ctx.fillStyle=glassType==="3"?"#9dc9dd":"#d0d4d6";

ctx.fillRect(ix,iy,iw,ih);

if(glassType==="2"){

ctx.fillStyle="#a9cbdc";

ctx.fillRect(ix+ram,iy+ram,iw-ram*2,ih*.35);

}

}

ctx.fillStyle="#3c454b";

for(let i=1;i<=hPrecke;i++){

let py=iy+ih*i/(hPrecke+1);

ctx.fillRect(ix,py-ram*.55,iw,ram*1.1);

}

for(let i=1;i<=vPrecke;i++){

let px=ix+iw*i/(vPrecke+1);

ctx.fillRect(px-ram*.55,iy,ram*1.1,ih);

}

if(krila===2&&!isDoor){

ctx.fillStyle="#343b40";

ctx.fillRect(x+cw/2-ram*.45,y+ram,ram*.9,ch-2*ram);

}

if(isDoor){

let panelY=iy+ih*.55;

ctx.fillStyle="#c7cdd1";

ctx.fillRect(ix,panelY,iw,ih*.45);

ctx.strokeStyle="#6d777e";

ctx.lineWidth=3;

ctx.strokeRect(ix+ram,panelY+ram,iw-ram*2,ih*.45-ram);

let hx=ix+iw*.85,hy=iy+ih*.52;

ctx.fillStyle="#24292d";

ctx.fillRect(hx,hy,8,35);

ctx.fillRect(hx-15,hy+5,20,6);

}

ctx.strokeStyle="#20282e";

ctx.lineWidth=5;

ctx.strokeRect(x,y,cw,ch);

ctx.fillStyle="#26343b";

ctx.font="bold 23px Arial";

ctx.textAlign="center";

ctx.fillText(width+" mm",W/2,y-15);

ctx.save();

ctx.translate(x-23,y+ch/2);

ctx.rotate(-Math.PI/2);

ctx.fillText(height+" mm",0,0);

ctx.restore();

}

function update(id){

crtaj(id);

osveziVelikiPregled();

izracunaj();

}

function osveziVelikiPregled(){

$("velikiPregled").innerHTML="";

document.querySelectorAll("#tabela canvas").forEach(canvas=>{

let row=canvas.closest("tr");

let div=document.createElement("div");

div.className="preview-panel";

let title=document.createElement("h3");

title.innerText=row.cells[0].innerText;

let copy=document.createElement("canvas");

copy.width=600;copy.height=800;

copy.style.cssText="width:260px;max-width:100%;height:auto;background:#e9eef1;border-radius:8px";

copy.getContext("2d").drawImage(canvas,0,0);

div.append(title,copy);

$("velikiPregled").appendChild(div);

});

}

function izracunaj(){

ukupno=0;

document.querySelectorAll("#tabela tr").forEach(row=>{

let tip=row.cells[0].innerText;

let s=parseFloat(row.querySelector(".s")?.value)||0;

let v=parseFloat(row.querySelector(".v")?.value)||0;

if(!s||!v)return;

let m=(s/1000)*(v/1000);

let base=0,dodatak=0;

let boja=row.querySelector(".boja")?.value||"bela";

if(tip==="Prozor"){

base=cena(row.querySelector(".opt")?.value==="82"?"c_prozor82":"c_prozor92");

if(row.querySelector(".staklo")?.value==="3")dodatak+=cena("c_staklo3");

}

if(tip==="Vrata"){

base=cena(row.querySelector(".vrata")?.value==="ulazna"?"c_vrata_ulazna":"c_vrata_skriveno");

}

if(tip==="Roletna"){

base=cena(row.querySelector(".roletna")?.value==="spoljna"?"c_roletna_spoljna":"c_roletna_unutra");

}

if(tip==="Komarnik")base=cena("c_komarnik");

if(tip==="Klizni"){

base=cena(row.querySelector(".klizni")?.value==="psk"?"c_psk":"c_hst");

if(row.querySelector(".staklo")?.value==="3")dodatak+=cena("c_staklo3");

}

if(["Prozor","Vrata","Klizni"].includes(tip)){

if(boja==="antracit")dodatak+=cena("c_antracit");

if(boja==="hrast")dodatak+=cena("c_hrast");

if(boja==="mix")dodatak+=cena("c_mix");

}

if(tip==="Roletna"){

if(boja==="antracit")dodatak+=10;

if(boja==="hrast")dodatak+=15;

}

ukupno+=(base+dodatak)*m;

});

let popust=Math.min(100,Math.max(0,parseFloat($("popust").value)||0));

ukupno=ukupno*(1-popust/100);

$("rezultat").innerText=ukupno.toFixed(2)+" €";

autosave();

}

function obrisiRed(btn){

if(!confirm("Obrisati stavku?"))return;

btn.closest("tr").remove();

osveziVelikiPregled();

izracunaj();

}

function autosave(){

if(!aktivnaPonuda)return;

let stavke=[];

document.querySelectorAll("#tabela tr").forEach(row=>{

let item={tip:row.cells[0].innerText};

["s","v","opt","staklo","vrata","roletna","klizni","boja","hprecke","vprecke","krilo"].forEach(key=>{

item[key]=row.querySelector("."+key)?.value??"";

});

stavke.push(item);

});

aktivnaPonuda.klijent=$("klijent").value;

aktivnaPonuda.telefon=$("telefon").value;

aktivnaPonuda.popust=$("popust").value;

aktivnaPonuda.ukupno=ukupno.toFixed(2)+" €";

aktivnaPonuda.stavke=stavke;

let i=svePonude.findIndex(p=>p.id===aktivnaPonuda.id);

if(i>=0)svePonude[i]=aktivnaPonuda;

else svePonude.push(aktivnaPonuda);

localStorage.setItem("svePonude",JSON.stringify(svePonude));

renderLista();

}

function renderLista(){

$("listaPonuda").innerHTML="";

svePonude.forEach(p=>{

let div=document.createElement("div");

div.className="quote-item";

let info=document.createElement("span");

info.innerText="#"+p.broj+" "+(p.klijent||"Bez imena")+"\n"+p.datum;

let load=document.createElement("button");

load.innerText="Učitaj";

load.onclick=()=>ucitajPonudu(p.id);

let del=document.createElement("button");

del.innerText="X";

del.className="danger";

del.onclick=()=>obrisiPonudu(p.id);

div.append(info,load,del);

$("listaPonuda").appendChild(div);

});

}

function ucitajPonudu(id){

let p=svePonude.find(x=>x.id===id);

if(!p)return;

aktivnaPonuda=p;

$("klijent").value=p.klijent||"";

$("telefon").value=p.telefon||"";

$("popust").value=p.popust||0;

$("tabela").innerHTML="";

p.stavke.forEach(item=>dodajRed(item.tip,item));

izracunaj();

osveziVelikiPregled();

}

function obrisiPonudu(id){

if(!confirm("Trajno obrisati ovu ponudu?"))return;

svePonude=svePonude.filter(p=>p.id!==id);

localStorage.setItem("svePonude",JSON.stringify(svePonude));

if(aktivnaPonuda?.id===id){

aktivnaPonuda=null;

$("tabela").innerHTML="";

$("klijent").value="";

$("telefon").value="";

$("popust").value=0;

izracunaj();

}

renderLista();

}

// PDF - DIREKTNO OTVARANJE U NOVOM TABU

function napraviPDF(){

if(!window.jspdf){

alert("PDF biblioteka nije učitana. Proveri internet vezu.");

return;

}

// Otvaramo prazan tab odmah zbog blokiranja pop-up prozora.

let pdfTab=window.open("about:blank","_blank");

if(!pdfTab){

alert("Dozvoli otvaranje novih tabova u pregledaču.");

return;

}

const {jsPDF}=window.jspdf;

let doc=new jsPDF();

let y=18;

doc.setFontSize(20);

doc.text("GAZIPLAST - PONUDA",15,y);

y+=12;

doc.setFontSize(11);

doc.text("Broj ponude: "+(aktivnaPonuda?.broj||"-"),15,y);

y+=7;

doc.text("Datum: "+new Date().toLocaleDateString("sr-RS"),15,y);

y+=7;

doc.text("Klijent: "+$("klijent").value,15,y);

y+=7;

doc.text("Telefon: "+$("telefon").value,15,y);

y+=12;

document.querySelectorAll("#tabela tr").forEach((row,i)=>{

let canvas=row.querySelector("canvas");

if(!canvas)return;

if(y>195){

doc.addPage();

y=18;

}

let tip=row.cells[0].innerText;

let s=row.querySelector(".s")?.value;

let v=row.querySelector(".v")?.value;

doc.setFontSize(12);

doc.text((i+1)+". "+tip+" - "+s+" x "+v+" mm",15,y);

y+=5;

let img=canvas.toDataURL("image/png");

doc.addImage(img,"PNG",15,y,65,87);

y+=95;

});

if(y>260){

doc.addPage();

y=20;

}

doc.setFontSize(16);

doc.text("UKUPNO: "+$("rezultat").innerText,15,y+8);

// Direktno otvaranje PDF dokumenta

let pdfBlob=doc.output("blob");

let pdfUrl=URL.createObjectURL(pdfBlob);

pdfTab.location.href=pdfUrl;

// Oslobađanje privremene memorije nakon otvaranja

setTimeout(()=>URL.revokeObjectURL(pdfUrl),60000);

}

["klijent","telefon","popust"].forEach(id=>{

$(id).addEventListener("input",()=>{

if(id==="popust")izracunaj();

else autosave();

});

});

cenovnikIds.forEach(id=>$(id).addEventListener("input",izracunaj));

ucitajCenovnik();

renderLista();

novaPonuda();


</script>

</body>

</html>
