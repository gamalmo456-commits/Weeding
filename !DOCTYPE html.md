<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Will You Marry Me?</title>  
  
<style>  
  
body{  
margin:0;  
height:100vh;  
display:flex;  
justify-content:center;  
align-items:center;  
font-family:Arial;  
text-align:center;  
overflow:hidden;  
  
background:url("https://wallpapercave.com/wp/wp9967166.jpg");  
background-size:cover;  
background-position:center;  
}  
  
.container{  
background:rgba(0,0,0,0.6);  
padding:40px;  
border-radius:25px;  
color:white;  
z-index:2;  
}  
  
h1{  
font-size:42px;  
margin-bottom:30px;  
}  
  
button{  
font-size:20px;  
padding:12px 30px;  
margin:10px;  
border:none;  
border-radius:10px;  
cursor:pointer;  
transition:0.3s;  
}  
  
#yes{  
background:#ff4da6;  
color:white;  
}  
  
#no{  
background:#777;  
color:white;  
position:absolute;  
}  
  
.heart{  
position:absolute;  
color:pink;  
animation:float 6s linear infinite;  
}  
  
@keyframes float{  
0%{transform:translateY(100vh); opacity:1;}  
100%{transform:translateY(-10vh); opacity:0;}  
}  
  
.ring{  
font-size:100px;  
animation:pop 1s ease;  
}  
  
@keyframes pop{  
0%{transform:scale(0);}  
100%{transform:scale(1);}  
}  
  
</style>  
</head>  
  
<body>  
  
<audio id="music" autoplay loop>  
<source src="https://cdn.pixabay.com/audio/2022/03/15/audio_7c6f3e7b63.mp3" type="audio/mp3">  
</audio>  
  
<div class="container">  
  
<h1>Will You Marry Me? 💍</h1>  
  
<button id="yes">Yes ❤️</button>  
<button id="no">No 😢</button>  
  
</div>  
  
<script>  
  
const yesBtn = document.getElementById("yes");  
const noBtn = document.getElementById("no");  
  
yesBtn.onclick = function(){  
  
document.body.innerHTML =  
"<div style='display:flex;flex-direction:column;align-items:center;justify-content:center;height:100vh;background:black;color:white;text-align:center'>"+  
"<div class='ring'>💍</div>"+  
"<h1 style='font-size:50px'>She Said YES! ❤️</h1>"+  
"<h2>I Can't Wait To Spend My Life With You</h2>"+  
"</div>";  
  
};  
  
noBtn.addEventListener("mouseover",moveButton);  
noBtn.addEventListener("touchstart",moveButton);  
  
function moveButton(){  
  
const x = Math.random()*window.innerWidth;  
const y = Math.random()*window.innerHeight;  
  
noBtn.style.left=x+"px";  
noBtn.style.top=y+"px";  
  
}  
  
function createHeart(){  
  
const heart=document.createElement("div");  
  
heart.classList.add("heart");  
heart.innerHTML="❤️";  
  
heart.style.left=Math.random()*100+"vw";  
heart.style.fontSize=(Math.random()*20+10)+"px";  
  
document.body.appendChild(heart);  
  
setTimeout(()=>{heart.remove()},6000);  
  
}  
  
setInterval(createHeart,400);  
  
</script>  
  
</body>  
</html>  
