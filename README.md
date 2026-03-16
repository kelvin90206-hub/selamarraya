```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>

body{
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
font-family:sans-serif;
color:white;
text-align:center;
background:url("bg.jpg") no-repeat center center/cover;
}

.container{
background:rgba(0,0,0,0.35);
padding:30px;
border-radius:15px;
backdrop-filter:blur(4px);
}

.ucapan{
font-size:20px;
margin-bottom:25px;
}

/* amplop */
.envelope{
width:240px;
height:150px;
background:#0a8f45;
margin:auto;
position:relative;
cursor:pointer;
border-radius:8px;
box-shadow:0 10px 20px rgba(0,0,0,0.4);
}

.flap{
position:absolute;
width:100%;
height:100%;
background:#12a150;
clip-path:polygon(0 0,50% 60%,100% 0);
transform-origin:top;
transition:0.6s;
}

.envelope.open .flap{
transform:rotateX(180deg);
}

.letter{
position:absolute;
top:10px;
left:10px;
right:10px;
bottom:10px;
background:white;
border-radius:6px;
display:flex;
align-items:center;
justify-content:center;
opacity:0;
transition:0.5s;
padding:10px;
}

.envelope.open .letter{
opacity:1;
}

.letter a{
color:#0a8f45;
font-weight:bold;
text-decoration:none;
font-size:16px;
}

</style>
</head>

<body>

<div class="container">

<div class="ucapan">
🌙 Selamat Idul Fitri Sayang 💚<br>
Maaf lahir dan batin.
</div>

<div class="envelope" onclick="toggleEnvelope()" id="env">

<div class="flap"></div>

<div class="letter">
<a href="https://www.google.com/search?sca_esv=" target="_blank">
eh coba klik link nya sayang 💚
</a>
</div>

</div>

</div>

<script>
function toggleEnvelope(){
document.getElementById("env").classList.toggle("open");
}
</script>

</body>
</html>
```
