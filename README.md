# Rose-day-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Rose Day</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    height: 100vh;
    overflow: hidden;
    background: radial-gradient(circle at top, #ffd6e8, #ff9ebd);
    font-family: 'Comic Sans MS', cursive;
}

/* Floating hearts & roses */
.fall {
    position: absolute;
    top: -10%;
    font-size: 28px;
    animation: fall linear infinite;
    opacity: 0.8;
}

@keyframes fall {
    to {
        transform: translateY(120vh) rotate(360deg);
    }
}

/* Teddy */
.teddy {
    position: absolute;
    bottom: 40px;
    left: -200px;
    font-size: 120px;
    animation: walk 6s ease-out forwards;
}

@keyframes walk {
    to { left: 35%; }
}

/* Rose reveal */
.rose {
    position: absolute;
    bottom: 160px;
    left: 48%;
    font-size: 80px;
    opacity: 0;
    animation: roseOut 2s forwards;
    animation-delay: 6.2s;
}

@keyframes roseOut {
    to {
        opacity: 1;
        transform: translateY(-25px) scale(1.1);
    }
}

/* Glow effect */
.glow {
    filter: drop-shadow(0 0 12px #ff3366);
}

/* Message typing */
.message {
    position: absolute;
    top: 28%;
    width: 100%;
    text-align: center;
    font-size: 44px;
    color: #a0002d;
}

#text {
    border-right: 3px solid #a0002d;
    padding-right: 6px;
    white-space: nowrap;
    overflow: hidden;
}

/* From line */
.from {
    margin-top: 15px;
    font-size: 28px;
    opacity: 0;
    animation: fadeIn 2s forwards;
    animation-delay: 11s;
}

@keyframes fadeIn {
    to { opacity: 1; }
}
</style>
</head>

<body>

<!-- Teddy -->
<div class="teddy">🧸</div>

<!-- Rose -->
<div class="rose glow">🌹</div>

<!-- Message -->
<div class="message">
    <div id="text"></div>
    <div class="from">From your Anuj ❤️</div>
</div>

<script>
/* Falling hearts & roses */
const symbols = ["💖","🌹","💕"];
for (let i = 0; i < 35; i++) {
    let el = document.createElement("div");
    el.className = "fall";
    el.innerHTML = symbols[Math.floor(Math.random()*symbols.length)];
    el.style.left = Math.random() * 100 + "vw";
    el.style.animationDuration = (6 + Math.random()*6) + "s";
    el.style.fontSize = (22 + Math.random()*18) + "px";
    document.body.appendChild(el);
}

/* Typing effect */
const message = "Happy Rose Day Anuska";
let i = 0;
setTimeout(() => {
    const typing = setInterval(() => {
        document.getElementById("text").innerHTML += message.charAt(i);
        i++;
        if (i === message.length) clearInterval(typing);
    }, 120);
}, 7500);
</script>

</body>
</html>

