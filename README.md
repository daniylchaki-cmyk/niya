<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>برای اسم خانوم 💖</title>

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

/* چت */
.chat-container{
width:380px;height:650px;
background:rgba(255,255,255,0.05);
backdrop-filter:blur(20px);
border-radius:30px;
box-shadow:0 0 60px rgba(255,0,120,0.3);
padding:20px;
display:flex;
flex-direction:column;
border:1px solid rgba(255,255,255,0.1);
display:none;
}

.chat-header{text-align:center;color:#ff4da6;font-weight:700;margin-bottom:15px;}
.messages{flex:1;overflow-y:auto;display:flex;flex-direction:column;gap:10px;}
.message{
max-width:75%;padding:12px 16px;border-radius:20px;
font-size:14px;line-height:1.8;
align-self:flex-end;
background:linear-gradient(135deg,#ff2f92,#ff6ec7);
color:white;border-bottom-right-radius:5px;
}

.typing{
width:60px;height:30px;border-radius:20px;
background:rgba(255,255,255,0.1);
display:flex;justify-content:center;align-items:center;gap:5px;
align-self:flex-end;
}

.dot{width:6px;height:6px;background:#fff;border-radius:50%;animation:blink 1.5s infinite;}
.dot:nth-child(2){animation-delay:0.2s;}
.dot:nth-child(3){animation-delay:0.4s;}

@keyframes blink{0%,80%,100%{opacity:0.2}40%{opacity:1}}

#overlay{
position:absolute;top:0;left:0;width:100%;height:100%;
background:#000a;display:flex;justify-content:center;align-items:center;
color:white;font-size:20px;cursor:pointer;z-index:1000;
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
text-align:center;color:white;font-size:22px;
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

<div class="chat-container">
<div class="chat-header">اسم خانوم اینجا 💖</div>
<div class="messages" id="messages"></div>
</div>

<div id="finalMessage">
دوستت دارم مثل نفس ؛ بی صدا اما حیاتی 💖<br><br>
ولنتاینت مبارک دختره قشنگم 🌹
</div>

<script>
const music=document.getElementById("bgMusic");
const overlay=document.getElementById("overlay");
const chatContainer=document.querySelector(".chat-container");
const container=document.getElementById("messages");
const finalMessage=document.getElementById("finalMessage");

overlay.addEventListener("click",()=>{
overlay.style.display="none";
chatContainer.style.display="flex";

/* شروع آهنگ با فید این */
music.volume=0;
music.play().catch(()=>{});
let fade=setInterval(()=>{
if(music.volume<0.8){music.volume+=0.05;}
else{clearInterval(fade);}
},200);

/* انفجار دقیق روی ۷۲ ثانیه */
setTimeout(()=>{
for(let i=0;i<120;i++){
setTimeout(createHeart,i*40);
}
setTimeout(()=>{finalMessage.classList.add("show");},3000);
},72000);

addMessage();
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

const messages=[
"سلام عشق من ❤️",
"کنار تو بودن بهترین حس دنیاست 💕",
"هر روز بیشتر از دیروز دوستت دارم 😍",
"تو دلیل لبخند منی 💖"
];

let index=0;

function typeMessage(text,element,callback){
let i=0;
function typing(){
if(i<text.length){
element.innerHTML+=text.charAt(i);
i++;
container.scrollTop=container.scrollHeight;
setTimeout(typing,40);
}else{callback();}
}
typing();
}

function showTyping(callback){
const typing=document.createElement("div");
typing.classList.add("typing");
typing.innerHTML='<div class="dot"></div><div class="dot"></div><div class="dot"></div>';
container.appendChild(typing);
container.scrollTop=container.scrollHeight;
setTimeout(()=>{typing.remove();callback();},800);
}

function addMessage(){
if(index>=messages.length)return;

showTyping(()=>{
const msg=document.createElement("div");
msg.classList.add("message");
container.appendChild(msg);

typeMessage(messages[index],msg,()=>{
index++;
setTimeout(addMessage,600);
});
});
}
</script>

</body>
</html>
