<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
</title> نیایش خانوم  💖</title>

<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;700&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Vazirmatn', sans-serif;}
body{
background: radial-gradient(circle at top,#1a001f,#000);
height:100vh;
display:flex;
justify-content:center;
align-items:center;
overflow:hidden;
}

/* اورلی اول */
#overlay{
position:absolute;top:0;left:0;width:100%;height:100%;
background:#000a;
display:flex;justify-content:center;align-items:center;
color:white;font-size:22px;
cursor:pointer;z-index:1000;
text-align:center;
}

/* قلب */
.heart{
position:fixed;bottom:-10px;color:#ff4da6;
animation:floatUp 6s linear forwards;
pointer-events:none;z-index:999;
}
@keyframes floatUp{
0%{transform:translateY(0) scale(1);opacity:1;}
100%{transform:translateY(-100vh) scale(1.8);opacity:0;}
}

/* متن پایانی */
#finalMessage{
position:fixed;top:0;left:0;width:100%;height:100%;
background:rgba(0,0,0,0.9);
display:flex;justify-content:center;align-items:center;
text-align:center;color:white;font-size:24px;
line-height:2;padding:30px;
opacity:0;visibility:hidden;
transition:opacity 2s ease;
z-index:2000;
}
#finalMessage.show{opacity:1;visibility:visible;}
</style>
</head>

<body>

<div id="overlay">بزن اینجا خانوم خوشگله 💕</div>

<audio id="bgMusic">
<source src="LINK_MUSIC_HERE.mp3" type="audio/mpeg">
</audio>

<div id="finalMessage">
دوستت دارم مثل نفس ؛ بی صدا اما حیاتی 💖<br><br>
ولنتاینت مبارک دختره قشنگم 🌹
</div>

<script>
const music=document.getElementById("bgMusic");
const overlay=document.getElementById("overlay");
const finalMessage=document.getElementById("finalMessage");

overlay.addEventListener("click",()=>{
overlay.style.display="none";

/* شروع آهنگ با فید این */
music.volume=0;
music.play().catch(()=>{});
let fade=setInterval(()=>{
if(music.volume<0.8){music.volume+=0.05;}
else{clearInterval(fade);}
},200);

/* انفجار دقیق روی ۷۲ ثانیه */
setTimeout(()=>{
for(let i=0;i<150;i++){
setTimeout(createHeart,i*30);
}
setTimeout(()=>{finalMessage.classList.add("show");},3000);
},72000);
});

/* قلب شناور دائمی */
function createHeart(){
const heart=document.createElement("div");
heart.classList.add("heart");
heart.innerHTML="💖";
heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(Math.random()*20+15)+"px";
heart.style.animationDuration=(Math.random()*3+3)+"s";
document.body.appendChild(heart);
setTimeout(()=>{heart.remove();},6000);
}
setInterval(createHeart,500);

</script>

</body>
</html>
