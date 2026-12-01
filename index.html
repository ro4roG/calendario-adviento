<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Un diciembre para mi amorchito 🎄</title>
<style>
:root{--pine:#143c32;--pine2:#205545;--cream:#fff4df;--gold:#e7c979;--berry:#9d3446;--ink:#20362e}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;color:var(--cream);font-family:"Trebuchet MS",Verdana,sans-serif;background:radial-gradient(ellipse at top,#477b62 0,#204d3d 48%,#12352b 100%);overflow-x:hidden}
.snow{position:fixed;inset:0;pointer-events:none;z-index:1;overflow:hidden}
.flake{position:absolute;top:-10px;color:#fff;opacity:.7;animation:fall linear infinite}
@keyframes fall{to{transform:translateY(110vh) rotate(360deg)}}
main{position:relative;z-index:2;max-width:1000px;margin:auto;padding:36px 18px 60px;text-align:center}
.small{letter-spacing:.18em;text-transform:uppercase;color:#ffe7a3;font:700 13px "Trebuchet MS",sans-serif;background:#b53c4a;border:2px solid #f7d77d;border-radius:999px;padding:9px 16px;display:inline-block;box-shadow:0 4px 0 #752533}
h1{font-family:"Trebuchet MS",Verdana,sans-serif;font-size:clamp(34px,7vw,64px);margin:20px 0 12px;color:#ffe78d;font-weight:1000;letter-spacing:-.04em;text-shadow:3px 4px 0 #b52f45,6px 8px 0 #12352b;transform:rotate(-1deg)}
.intro{font:700 17px/1.6 "Trebuchet MS",Verdana,sans-serif;max-width:620px;margin:18px auto 30px;color:#fff8e6;background:#0f382caa;border:2px dashed #f5d477;border-radius:20px;padding:13px 20px;text-shadow:0 1px 2px #0004}
.grid{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));grid-template-rows:repeat(7,minmax(76px,1fr));gap:5px;max-width:720px;margin:auto}
.door{min-height:0;border:3px solid #26382f;border-radius:12px;background:linear-gradient(145deg,color-mix(in srgb,var(--tile,#ffc52f),white 14%),var(--tile,#ffc52f));box-shadow:inset 0 0 0 2px #ffffff65,0 5px 0 #26382f,0 9px 12px #0003;color:#18251e;cursor:pointer;position:relative;overflow:hidden;transition:transform .18s,filter .18s;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;font:inherit;font-family:"Trebuchet MS",Verdana,sans-serif;font-weight:1000;text-shadow:0 2px 0 #fff8}
.door:hover:not(:disabled){transform:translateY(-4px);filter:brightness(1.12)}
.door:disabled{background:repeating-linear-gradient(135deg,var(--tile,#ffc52f),var(--tile,#ffc52f) 12px,color-mix(in srgb,var(--tile,#ffc52f),white 40%) 12px,color-mix(in srgb,var(--tile,#ffc52f),white 40%) 17px);box-shadow:inset 0 0 0 2px #ffffff55,0 5px 0 #26382f,0 8px 10px #0003;cursor:not-allowed;color:#25352c}
.door .number{font-size:clamp(21px,4vw,36px);z-index:1;letter-spacing:-.04em;-webkit-text-stroke:.5px #fff6}
.door .gift{font-size:clamp(13px,2.5vw,24px);z-index:1}
.door.opened{background:linear-gradient(145deg,#ffec99,#f5bd4d);box-shadow:inset 0 0 0 2px #ffffff55,0 5px 0 #26382f,0 8px 10px #0003;color:#27382f}
footer{margin:24px auto 0;color:#ffedc4;font:700 14px "Trebuchet MS",sans-serif}
.modal{position:fixed;z-index:10;inset:0;background:#061d18c9;display:none;align-items:center;justify-content:center;padding:20px}
.modal.show{display:flex}
.panel{background:var(--cream);color:var(--ink);border-radius:20px;padding:26px;max-width:560px;width:100%;max-height:90vh;overflow:auto;box-shadow:0 20px 70px #0006;text-align:center;animation:pop .25s ease}
@keyframes pop{from{transform:scale(.92);opacity:0}to{transform:scale(1);opacity:1}}
.panel h2{color:var(--berry);font:900 30px "Trebuchet MS",Verdana,sans-serif}
.panel p{font:16px/1.7 Arial,sans-serif;white-space:pre-wrap}
.panel img{max-width:100%;border-radius:12px;margin:10px 0}
.close{border:0;border-radius:30px;background:var(--pine);color:white;padding:12px 24px;cursor:pointer;font-size:15px}
.lockmsg{font:14px/1.5 Arial,sans-serif;color:#d8e5da}
.door::before{content:"";position:absolute;left:50%;top:0;bottom:0;width:2px;background:#fff9;transform:translateX(-50%)}
.door::after{content:"✦ ✧ ✦";position:absolute;bottom:4px;left:0;right:0;font-size:10px;letter-spacing:4px;color:#fff8;text-shadow:none}
@media(max-width:500px){.grid{grid-template-rows:repeat(7,minmax(54px,1fr));gap:4px}.door .number{font-size:clamp(15px,5vw,25px)}}
</style>
</head>
<body>
<div class="snow" id="snow"></div>
<main>
  <div class="small">Un regalo cada día</div>
  <h1>Un diciembre para mi amorchito ♡</h1>
  <p class="intro">Hecho por un morenito con mucho amor y cariño.<br>Abre una casilla cuando llegue su fecha. ✨</p>
  <div class="grid" id="grid"></div>
  <footer id="foot">Con cariño, para hacer diciembre un poquito más especial. 🎄</footer>
</main>
<div class="modal" id="modal" role="dialog" aria-modal="true">
  <div class="panel">
    <h2 id="modalTitle"></h2>
    <div id="modalContent"></div>
    <button class="close" id="close">Cerrar ♡</button>
  </div>
</div>
<script>
/* PERSONALIZA AQUÍ:
   Cambia los textos, y añade imágenes con tipo "image" y url.
   Ejemplo: {type:"image", title:"Un recuerdo", text:"...", url:"https://..."}
   Puedes usar "text", "image", "link" o "audio" como tipo.
*/
const surprises = [
 {type:"image",title:"Día 1 ♡",text:"¡Feliz inicio de diciembre mi vida hermosha! Espero que este pequeño calendario te regale una sonrisa cada día tendras q ser paciente y esperar pero prometo q cada dia tendras una sorpresa nueva y diferente. 🎄",url:"dia 2/foto juntos.jpg"},
 {type:"text",title:"Día 2 ♡",text:"Aquí va un mensajito bonito que quieras dedicar."},
 {type:"text",title:"Día 3 ♡",text:"Hoy toca una canción especial. Puedes poner aquí el enlace."},
 {type:"text",title:"Día 4 ♡",text:"Escribe aquí algunas cosas que te gustan de esa persona."},
 {type:"text",title:"Día 5 ♡",text:"Un meme o una frase divertida para alegrar el día."},
 {type:"text",title:"Día 6 ♡",text:"Un lugar al que te gustaría ir o una aventura que compartir."},
 {type:"text",title:"Día 7 ♡",text:"Un recuerdo bonito que quieras guardar."},
 {type:"text",title:"Día 8 ♡",text:"Puedes añadir aquí una foto o un collage."},
 {type:"text",title:"Día 9 ♡",text:"Un audio o un mensaje que quieras que escuche."},
 {type:"text",title:"Día 10 ♡",text:"Una frase que te recuerde a esa persona."},
 {type:"text",title:"Día 11 ♡",text:"Una playlist para acompañar el día."},
 {type:"text",title:"Día 12 ♡",text:"Una foto graciosa o un recuerdo inesperado."},
 {type:"text",title:"Día 13 ♡",text:"Escribe aquí 10 razones por las que es una persona especial."},
 {type:"text",title:"Día 14 ♡",text:"Un pequeño quiz, acertijo o juego."},
 {type:"text",title:"Día 15 ♡",text:"Un fondo de pantalla que hayas hecho para esa persona."},
 {type:"text",title:"Día 16 ♡",text:"Un mensaje de ánimo para hoy."},
 {type:"text",title:"Día 17 ♡",text:"Una imagen navideña y un deseo bonito."},
 {type:"text",title:"Día 18 ♡",text:"Tu top de recuerdos o momentos favoritos."},
 {type:"text",title:"Día 19 ♡",text:"Un GIF, meme o video divertido."},
 {type:"text",title:"Día 20 ♡",text:"Una carta digital."},
 {type:"text",title:"Día 21 ♡",text:"Una playlist especial."},
 {type:"text",title:"Día 22 ♡",text:"Una idea de algo que podrían hacer juntos."},
 {type:"text",title:"Día 23 ♡",text:"Un video cortito con fotos y recuerdos."},
 {type:"text",title:"Día 24 ♡",text:"¡Feliz Navidad! ❤️ Escribe aquí tu mensaje final y más especial."}
];
const grid=document.getElementById("grid"), modal=document.getElementById("modal");
function canOpen(day){
 const now=new Date(), year=now.getFullYear();
 if(now.getMonth()<11)return false;
 if(now.getMonth()>11)return true;
 return now.getDate()>=day;
}
function build(){
 grid.innerHTML="";
 for(let day=1;day<=24;day++){
  const b=document.createElement("button");b.className="door";
  const unlocked=canOpen(day), opened=localStorage.getItem("advent-open-"+day)==="yes";
  const placements={1:"grid-area:1/1/span 2/span 2",2:"grid-area:1/3",3:"grid-area:1/4",4:"grid-area:1/5",5:"grid-area:1/6",6:"grid-area:2/3/span 2/span 2",7:"grid-area:2/5",8:"grid-area:2/6",9:"grid-area:3/1",10:"grid-area:3/5/span 1/span 2",11:"grid-area:4/1/span 2/span 2",12:"grid-area:3/2",13:"grid-area:4/3",14:"grid-area:4/4",15:"grid-area:4/5",16:"grid-area:5/3/span 2/span 2",17:"grid-area:4/6",18:"grid-area:5/5",19:"grid-area:5/6",20:"grid-area:6/1",21:"grid-area:6/2",22:"grid-area:6/5",23:"grid-area:6/6",24:"grid-area:7/1/span 1/span 6"};
  const colors={1:"#ffc52f",2:"#ffe8b6",3:"#009d7c",4:"#3977f5",5:"#ff4039",6:"#ffc52f",7:"#ffe8b6",8:"#009d7c",9:"#3977f5",10:"#ff4039",11:"#ffc52f",12:"#ffe8b6",13:"#009d7c",14:"#3977f5",15:"#ff4039",16:"#ffc52f",17:"#ffe8b6",18:"#009d7c",19:"#3977f5",20:"#ff4039",21:"#ffc52f",22:"#ffe8b6",23:"#009d7c",24:"#ff4039"};
  b.style.cssText=placements[day]+`;--tile:${colors[day]}`;
  const ribbon=day===24;
  if(ribbon)b.style.background="linear-gradient(0deg,#ff4039 0 43%,#ffc52f 43% 57%,#ff4039 57% 100%)";
  b.disabled=!unlocked;b.classList.toggle("opened",opened);
  b.innerHTML=`<span class="number">${day}</span><span class="gift">${opened?"💝":unlocked?"🎁":""}</span>`;
  b.setAttribute("aria-label",unlocked?`Abrir día ${day}`:`Día ${day}, bloqueado`);
  if(unlocked)b.addEventListener("click",()=>show(day));
  grid.appendChild(b);
 }
}
function show(day){
 const item=surprises[day-1];document.getElementById("modalTitle").textContent=item.title||`Día ${day} ♡`;
 const c=document.getElementById("modalContent");c.innerHTML="";
 const p=document.createElement("p");p.textContent=item.text||"";c.appendChild(p);
 // La imagen aparece directamente en la ventana, sin duplicarse ni abrir otro sitio
 if(item.type==="image" && item.url){
  const img=document.createElement("img");img.src=item.url;img.alt="Sorpresa del día";
  img.onerror=()=>{img.alt="No se pudo cargar la imagen. Revisa el nombre del archivo.";};
  c.appendChild(img);
 } else if(item.url){
  const a=document.createElement("a");a.href=item.url;a.target="_blank";a.rel="noopener";
  a.textContent=item.type==="audio"?"Escuchar audio ♡":"Abrir sorpresa ♡";c.appendChild(a);
 }
 if(item.audioUrl){
  const audio=document.createElement("audio");audio.src=item.audioUrl;audio.controls=true;
  audio.style.width="100%";audio.style.margin="12px 0";c.appendChild(audio);
 }
 modal.classList.add("show");localStorage.setItem("advent-open-"+day,"yes");build();
}
document.getElementById("close").addEventListener("click",()=>modal.classList.remove("show"));
modal.addEventListener("click",e=>{if(e.target===modal)modal.classList.remove("show")});
build();
// Decoración de nieve
const snow=document.getElementById("snow");
for(let i=0;i<40;i++){const f=document.createElement("span");f.className="flake";f.textContent="❄";f.style.left=Math.random()*100+"%";f.style.animationDuration=(6+Math.random()*12)+"s";f.style.animationDelay=(-Math.random()*15)+"s";f.style.fontSize=(8+Math.random()*14)+"px";snow.appendChild(f)}
</script>
</body>
</html>
