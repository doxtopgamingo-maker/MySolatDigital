<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MySolatDigital PRO</title>

<style>
html,body{
    margin:0;
    padding:0;
    background:black;
    overflow:hidden;
}

#tv{
    width:1920px;
    height:1080px;
    position:absolute;
    transform-origin: top left;
    font-family:Arial;
    background:black;
    color:white;
}

/* TOP */
.topBar{
    display:flex;
    align-items:center;
    background:rgba(0,0,0,0.7);
    padding:20px;
}

.logo{
    width:90px;
    height:90px;
    border-radius:50%;
    object-fit:cover;
    margin-right:40px;
    background:#222;
}

.prayerRow{
    display:flex;
    gap:60px;
    font-size:35px;
}

.prayerBox span{
    display:block;
    font-size:45px;
    font-weight:bold;
}

.active{
    color:red;
}

/* BANNER */
.banner{
    width:100%;
    height:360px;
    position:relative;
    overflow:hidden;
}

#slideImg{
    width:100%;
    height:100%;
    object-fit:cover;
    position:absolute;
    opacity:1;
    transition:opacity 1s ease-in-out;
}

/* BOTTOM */
.bottomInfo{
    position:absolute;
    bottom:80px;
    width:100%;
    display:flex;
    justify-content:space-between;
    padding:0 100px;
    align-items:center;
}

.clock{
    font-size:120px;
    font-weight:bold;
}

.hijri{
    font-size:50px;
}

.masihi{
    font-size:50px;
    text-align:right;
}

/* BUTTON */
.btn{
    position:absolute;
    right:20px;
    padding:10px 15px;
    cursor:pointer;
}

.fullBtn{ top:20px; }
.settingBtn{ top:70px; }

/* MODAL */
.modal{
    display:none;
    position:fixed;
    top:0;left:0;
    width:100%;
    height:100%;
    background:rgba(0,0,0,0.9);
    color:white;
    padding:40px;
    overflow:auto;
}
.modal input,select{
    margin:10px 0;
}
.closeBtn{
    margin-top:20px;
    padding:10px 20px;
}
</style>
</head>

<body>

<div id="tv">

<button class="btn fullBtn" onclick="goFullscreen()">⛶</button>
<button class="btn settingBtn" onclick="openSetting()">⚙</button>

<div class="topBar">
<img id="logoImg" class="logo">

<select id="zoneSelect"></select>

<div class="prayerRow">
<div class="prayerBox">Subuh<span id="subuh"></span></div>
<div class="prayerBox">Syuruk<span id="syuruk"></span></div>
<div class="prayerBox">Zohor<span id="zohor"></span></div>
<div class="prayerBox">Asar<span id="asar"></span></div>
<div class="prayerBox">Maghrib<span id="maghrib"></span></div>
<div class="prayerBox">Isyak<span id="isyak"></span></div>
</div>
</div>

<div class="banner">
<img id="slideImg">
</div>

<div class="bottomInfo">
<div class="clock" id="clock"></div>
<div class="hijri" id="hijri"></div>
<div class="masihi" id="masihi"></div>
</div>

</div>

<!-- SETTING -->
<div class="modal" id="modal">
<h2>SETTING</h2>

<h3>ZONE</h3>
<select id="zoneSetting"></select>

<h3>LOGO</h3>
<input type="file" accept="image/*" onchange="uploadLogo(event)"><br>

<h3>BANNER</h3>
<input type="file" accept="image/*" multiple onchange="uploadBanner(event)"><br>
Slide (saat):
<input type="number" id="slideSpeed" value="5"><br>

<h3>COLOUR</h3>
Teks Waktu:
<input type="color" id="colorPrayer"><br>
Jam:
<input type="color" id="colorClock"><br>
Tarikh:
<input type="color" id="colorDate"><br>
Background:
<input type="color" id="colorBg"><br>

<button onclick="saveSetting()">SAVE</button>
<button class="closeBtn" onclick="closeSetting()">Close</button>
</div>

<script>

/* SCALE */
function scaleTV(){
    let scale=Math.min(
        window.innerWidth/1920,
        window.innerHeight/1080
    );
    tv.style.transform="scale("+scale+")";
}
window.addEventListener("resize",scaleTV);
window.addEventListener("load",scaleTV);

/* FULLSCREEN */
function goFullscreen(){
    if(!document.fullscreenElement)
        document.documentElement.requestFullscreen();
    else document.exitFullscreen();
}

/* ZONE LIST */
let zones={
"WLY01":"Wilayah Persekutuan - Kuala Lumpur/Putrajaya",
"SGR01":"Selangor - Gombak/Petaling",
"JHR01":"Johor - Johor Bahru",
"PNG01":"Pulau Pinang",
"PRK01":"Perak",
"KDH01":"Kedah",
"TRG01":"Terengganu",
"KTN01":"Kelantan",
"MLK01":"Melaka",
"NSN01":"Negeri Sembilan",
"PHG01":"Pahang",
"SBH01":"Sabah",
"SWK01":"Sarawak",
"PLS01":"Perlis"
};

for(let z in zones){
    zoneSelect.innerHTML+=`<option value="${z}">${zones[z]}</option>`;
    zoneSetting.innerHTML+=`<option value="${z}">${zones[z]}</option>`;
}

/* FETCH JAKIM */
function fetchWaktu(){
let zone=localStorage.zone || "WLY01";
zoneSelect.value=zone;
fetch("https://www.e-solat.gov.my/index.php?r=esolatApi/takwimsolat&period=today&zone="+zone)
.then(res=>res.json())
.then(data=>{
let w=data.prayerTime[0];
subuh.innerHTML=w.fajr;
syuruk.innerHTML=w.syuruk;
zohor.innerHTML=w.dhuhr;
asar.innerHTML=w.asr;
maghrib.innerHTML=w.maghrib;
isyak.innerHTML=w.isha;
highlightPrayer(w);
});
}
fetchWaktu();

/* HIGHLIGHT */
function highlightPrayer(w){
let now=new Date();
let timeNow=now.getHours()*60+now.getMinutes();

let list=[
w.fajr,w.syuruk,w.dhuhr,w.asr,w.maghrib,w.isha
];

document.querySelectorAll(".prayerBox").forEach(e=>e.classList.remove("active"));

for(let i=0;i<list.length;i++){
let t=list[i].split(":");
let min=parseInt(t[0])*60+parseInt(t[1]);
if(timeNow>=min){
document.querySelectorAll(".prayerBox")[i].classList.add("active");
}
}
}

/* CLOCK */
setInterval(()=>{
let now=new Date();
clock.innerHTML=now.toLocaleTimeString();
},1000);

/* TARIKH */
function updateTarikh(){
let now=new Date();
masihi.innerHTML=
now.toLocaleDateString("ms-MY",
{weekday:"long",year:"numeric",month:"long",day:"numeric"});
hijri.innerHTML=
new Intl.DateTimeFormat('ms-TN-u-ca-islamic',
{day:'numeric',month:'long',year:'numeric'}).format(now);
}
updateTarikh();

/* SLIDER */
let slides=[];
let currentSlide=0;
let interval=5000;

function startSlide(){
setInterval(()=>{
if(slides.length>0){
slideImg.style.opacity=0;
setTimeout(()=>{
currentSlide=(currentSlide+1)%slides.length;
slideImg.src=slides[currentSlide];
slideImg.style.opacity=1;
},500);
}
},interval);
}

/* SETTING */
function openSetting(){ modal.style.display="block"; }
function closeSetting(){ modal.style.display="none"; }

function uploadLogo(e){
let reader=new FileReader();
reader.onload=function(){
logoImg.src=reader.result;
localStorage.logo=reader.result;
};
reader.readAsDataURL(e.target.files[0]);
}

function uploadBanner(e){
slides=[];
for(let file of e.target.files){
let reader=new FileReader();
reader.onload=function(){
slides.push(reader.result);
slideImg.src=slides[0];
localStorage.slides=JSON.stringify(slides);
};
reader.readAsDataURL(file);
}
}

function saveSetting(){
localStorage.zone=zoneSetting.value;
localStorage.interval=slideSpeed.value*1000;
localStorage.colorPrayer=colorPrayer.value;
localStorage.colorClock=colorClock.value;
localStorage.colorDate=colorDate.value;
localStorage.colorBg=colorBg.value;
applyColor();
fetchWaktu();
alert("Saved!");
}

/* APPLY COLOUR */
function applyColor(){
document.querySelectorAll(".prayerBox span")
.forEach(e=>e.style.color=localStorage.colorPrayer||"white");
clock.style.color=localStorage.colorClock||"white";
hijri.style.color=localStorage.colorDate||"white";
masihi.style.color=localStorage.colorDate||"white";
tv.style.background=localStorage.colorBg||"black";
}

/* LOAD */
window.onload=function(){
scaleTV();
if(localStorage.logo) logoImg.src=localStorage.logo;
if(localStorage.slides){
slides=JSON.parse(localStorage.slides);
slideImg.src=slides[0];
}
if(localStorage.interval) interval=localStorage.interval;
applyColor();
startSlide();
};
</script>

</body>
</html>
