# vai5naut.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Special Flower Delivery 🌹</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:linear-gradient(135deg,#ffe6ee,#fff0f5);
    min-height:100vh;
    overflow-x:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
}

.container{
    width:90%;
    max-width:700px;
    text-align:center;
    background:white;
    padding:40px;
    border-radius:25px;
    box-shadow:0 10px 40px rgba(0,0,0,.1);
    position:relative;
    z-index:2;
}

h1{
    color:#e91e63;
    margin-bottom:20px;
}

p{
    line-height:1.7;
    color:#555;
}

.btn{
    margin-top:25px;
    padding:14px 28px;
    border:none;
    border-radius:30px;
    background:#e91e63;
    color:white;
    font-size:16px;
    cursor:pointer;
    transition:.3s;
}

.btn:hover{
    transform:scale(1.05);
}

.hidden{
    display:none;
}

.tracker{
    text-align:left;
    margin-top:20px;
    font-size:18px;
}

.step{
    margin:15px 0;
    opacity:.3;
    transition:1s;
}

.active{
    opacity:1;
}

.bouquet{
    font-size:70px;
    margin:25px 0;
    animation:bounce 2s infinite;
}

@keyframes bounce{
    50%{
        transform:translateY(-10px);
    }
}

.letter{
    margin-top:25px;
    padding:20px;
    background:#fff7fa;
    border-radius:15px;
    text-align:left;
}

.petal{
    position:fixed;
    top:-50px;
    font-size:25px;
    animation:fall linear infinite;
    opacity:.7;
}

@keyframes fall{
    to{
        transform:
        translateY(110vh)
        rotate(360deg);
    }
}
</style>
</head>
<body>

<div class="container">

    <div id="delivery">

        <h1>🌹 Flower Delivery Incoming</h1>

        <p>
            A special bouquet is making its way to you...
        </p>

        <button class="btn" onclick="startDelivery()">
            Track Delivery
        </button>

        <div id="tracker" class="tracker hidden">

            <div id="s1" class="step">
                ✓ Bouquet prepared with love
            </div>

            <div id="s2" class="step">
                ✓ Wrapped carefully
            </div>

            <div id="s3" class="step">
                ✓ Out for delivery
            </div>

            <div id="s4" class="step">
                🌹 Delivered successfully
            </div>

        </div>

    </div>

    <div id="surprise" class="hidden">

        <div class="bouquet">
            💐
        </div>

        <h1>For My Beautiful Girl ❤️</h1>

        <p>
            These flowers may be digital,
            but the feelings behind them are very real.
        </p>

        <button class="btn" onclick="openLetter()">
            Open Your Letter 💌
        </button>

        <div id="letter" class="letter hidden">

            <h2>My Love,</h2>

            <br>

            <p>
                Every day feels brighter because you're in it.
                You make ordinary moments feel special,
                and even when we're apart,
                you're always close to my heart.
            </p>

            <br>

            <p>
                So I wanted to send you flowers that never fade,
                just like my feelings for you.
            </p>

            <br>

            <p>
                Thank you for being you. ❤️
            </p>

            <br>

            <p>
                Forever yours,<br>
                YOUR NAME
            </p>

        </div>

    </div>

</div>

<script>

function startDelivery(){

    document.getElementById('tracker')
    .classList.remove('hidden');

    const steps=[
        's1','s2','s3','s4'
    ];

    steps.forEach((id,index)=>{
        setTimeout(()=>{
            document
            .getElementById(id)
            .classList.add('active');
        },1500*(index+1));
    });

    setTimeout(()=>{
        document
        .getElementById('delivery')
        .classList.add('hidden');

        document
        .getElementById('surprise')
        .classList.remove('hidden');

    },7000);
}

function openLetter(){
    document
    .getElementById('letter')
    .classList.remove('hidden');
}

function createPetal(){

    const petal=document.createElement('div');

    petal.classList.add('petal');
    petal.innerHTML='🌸';

    petal.style.left=Math.random()*100+'vw';

    petal.style.animationDuration=
    (5+Math.random()*8)+'s';

    document.body.appendChild(petal);

    setTimeout(()=>{
        petal.remove();
    },13000);
}

setInterval(createPetal,500);

</script>

</body>
</html>
