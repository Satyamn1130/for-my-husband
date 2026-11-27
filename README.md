<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Husband 💖</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    overflow:hidden;
    height:100vh;
    background:linear-gradient(180deg,#ffe6f2,#fff8fc);
    font-family: "Trebuchet MS", sans-serif;
    position:relative;
}

.center{
    position:absolute;
    left:50%;
    top:48%;
    transform:translate(-50%,-50%);
    text-align:center;
    z-index:100;
    width:85%;
}

.message{
    margin-top:20px;
    background:rgba(255,255,255,.9);
    padding:20px;
    border-radius:25px;
    color:#ff4f9a;
    font-size:1.7rem;
    line-height:1.5;
    box-shadow:0 8px 25px rgba(255,105,180,.25);
}

svg{
    width:320px;
    max-width:85vw;
}

.faller{
    position:absolute;
    top:-60px;
    user-select:none;
    cursor:pointer;
    animation-name:drop;
    animation-timing-function:linear;
    animation-fill-mode:forwards;
}

@keyframes drop{
    from{
        transform:translateY(-50px);
    }
    to{
        transform:translateY(calc(100vh - 60px));
    }
}

#pile{
    position:absolute;
    bottom:0;
    left:0;
    width:100%;
    height:90px;
    overflow:hidden;
    z-index:30;
}

.piled{
    position:absolute;
    bottom:0;
}

.kiss{
    position:absolute;
    pointer-events:none;
    font-size:28px;
    animation:burst .9s forwards;
}

@keyframes burst{
    from{
        opacity:1;
        transform:translate(0,0) scale(.5);
    }
    to{
        opacity:0;
        transform:
        translate(var(--dx),var(--dy))
        scale(1.8);
    }
}

.glow{
    animation:pulse 3s infinite;
}

@keyframes pulse{
    0%,100%{
        box-shadow:0 0 15px rgba(255,105,180,.2);
    }
    50%{
        box-shadow:0 0 35px rgba(255,105,180,.45);
    }
}
</style>
</head>

<body>

<!-- Soft music -->
<audio autoplay loop>
  <!-- Add your MP3 file path below -->
  <source src="soft-music.mp3" type="audio/mpeg">
</audio>

<div class="center">

<!-- Grogu-inspired doodle -->
<svg viewBox="0 0 320 250">
    <ellipse cx="65" cy="95" rx="45" ry="22" fill="#8acb88"/>
    <ellipse cx="255" cy="95" rx="45" ry="22" fill="#8acb88"/>

    <circle cx="160" cy="90" r="55" fill="#96d892"/>

    <circle cx="140" cy="85" r="10" fill="#000"/>
    <circle cx="180" cy="85" r="10" fill="#000"/>

    <circle cx="143" cy="82" r="2" fill="#fff"/>
    <circle cx="183" cy="82" r="2" fill="#fff"/>

    <path d="M150 110 Q160 118 170 110"
          stroke="#444"
          stroke-width="3"
          fill="none"/>

    <path d="M95 150
             Q160 110 225 150
             L250 250
             L70 250 Z"
          fill="#d4b59a"/>

    <!-- Coffee -->
    <rect x="220" y="145"
          width="45"
          height="65"
          rx="8"
          fill="#fff"/>

    <path d="M265 160
             q20 10 0 25"
          stroke="#fff"
          stroke-width="5"
          fill="none"/>

    <text x="228" y="184"
          font-size="20">☕</text>
</svg>

<div class="message glow">
🎀 In case nobody has said this to you...<br><br>
<strong>You are precious, loved and pretty cute my husband 🎀</strong>
</div>

</div>

<div id="pile"></div>

<script>

const pile=document.getElementById('pile');
let pileCount=0;

function createHeart(){

    const h=document.createElement('div');
    h.className='faller';
    h.innerHTML='💖';

    h.style.left=Math.random()*window.innerWidth+'px';
    h.style.fontSize=(24+Math.random()*18)+'px';
    h.style.animationDuration=(7+Math.random()*5)+'s';

    h.onclick=()=>burst(h);

    document.body.appendChild(h);

    setTimeout(()=>{
        if(h.parentNode){
            collect(h,'💖');
        }
    },11000);
}

function createRibbon(){

    const r=document.createElement('div');
    r.className='faller';
    r.innerHTML='🎀';

    r.style.left=Math.random()*window.innerWidth+'px';
    r.style.fontSize=(22+Math.random()*16)+'px';
    r.style.animationDuration=(8+Math.random()*5)+'s';

    document.body.appendChild(r);

    setTimeout(()=>{
        if(r.parentNode){
            collect(r,'🎀');
        }
    },12000);
}

function collect(el,symbol){

    const p=document.createElement('div');
    p.className="piled";
    p.innerHTML=symbol;

    p.style.left=(pileCount*20)%window.innerWidth+'px';
    p.style.fontSize='28px';

    pile.appendChild(p);

    pileCount++;

    el.remove();
}

function burst(el){

    const rect=el.getBoundingClientRect();

    for(let i=0;i<12;i++){

        const kiss=document.createElement('div');

        kiss.className='kiss';
        kiss.innerHTML='😘';

        kiss.style.left=rect.left+'px';
        kiss.style.top=rect.top+'px';

        kiss.style.setProperty(
        '--dx',
        (Math.random()*240-120)+'px');

        kiss.style.setProperty(
        '--dy',
        (Math.random()*240-120)+'px');

        document.body.appendChild(kiss);

        setTimeout(()=>kiss.remove(),900);
    }

    el.remove();
}

setInterval(createHeart,650);
setInterval(createRibbon,1200);

</script>

</body>
</html>
