<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>💖 Valentine Launcher 💖</title>
</head>
<body>
<script>
// Your Valentine page as a data URL (full HTML content encoded)
const valentineHTML = `
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>💖 Dan - Valentine 💖</title>
<style>
    body {
        margin: 0;
        height: 100vh;
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);
        display: flex;
        justify-content: center;
        align-items: center;
        font-family: 'Segoe UI', sans-serif;
        overflow: hidden;
    }

    canvas {
        position: fixed;
        top: 0;
        left: 0;
        pointer-events: none;
        z-index: 5;
    }

    .card {
        background: white;
        padding: 40px;
        border-radius: 20px;
        text-align: center;
        box-shadow: 0 20px 40px rgba(0,0,0,0.2);
        z-index: 10;
        width: 340px;
    }

    h1 {
        font-size: 2rem;
        color: #ff4d6d;
    }

    .buttons {
        margin-top: 30px;
        position: relative;
        height: 70px;
    }

    button {
        padding: 12px 25px;
        font-size: 1.1rem;
        border: none;
        border-radius: 30px;
        cursor: pointer;
        transition: all 0.3s ease;
    }

    #yesBtn {
        background: #ff4d6d;
        color: white;
    }

    #noBtn {
        background: #adb5bd;
        color: white;
        position: absolute;
        right: 0;
        top: 0;
        transition: opacity 0.3s ease;
    }
</style>
</head>
<body>

<canvas id="fireworks"></canvas>

<div class="card">
    <h1>Will you be my Valentine? forever my Penguin 💖</h1>
    <div class="buttons">
        <button id="yesBtn">Yes 💕</button>
        <button id="noBtn">No 💔</button>
    </div>
</div>

<script>
/* NO button disappears */
const noBtn = document.getElementById("noBtn");

function hideNo() {
    noBtn.style.opacity = "0";
    noBtn.style.pointerEvents = "none";
}

noBtn.addEventListener("mouseenter", hideNo);
noBtn.addEventListener("touchstart", (e) => {
    e.preventDefault();
    hideNo();
});

/* FIREWORKS */
const canvas = document.getElementById("fireworks");
const ctx = canvas.getContext("2d");
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let particles = [];

function createFirework(x, y) {
    for (let i = 0; i < 100; i++) {
        particles.push({
            x,
            y,
            angle: Math.random() * Math.PI * 2,
            speed: Math.random() * 6 + 2,
            radius: 2 + Math.random() * 2,
            alpha: 1,
            color: \`hsl(\${Math.random() * 360}, 100%, 60%)\`
        });
    }
}

function animateFireworks() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    particles.forEach((p, index) => {
        p.x += Math.cos(p.angle) * p.speed;
        p.y += Math.sin(p.angle) * p.speed;
        p.alpha -= 0.015;

        if (p.alpha <= 0) particles.splice(index, 1);

        ctx.globalAlpha = p.alpha;
        ctx.fillStyle = p.color;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
        ctx.fill();
    });

    requestAnimationFrame(animateFireworks);
}

animateFireworks();

/* YES button click */
document.getElementById("yesBtn").addEventListener("click", () => {
    document.querySelector(".card").innerHTML =
        "<h1>I knew it 💕</h1>";

    for (let i = 0; i < 6; i++) {
        setTimeout(() => {
            createFirework(
                Math.random() * canvas.width,
                Math.random() * canvas.height / 2
            );
        }, i * 300);
    }
});
</script>

</body>
</html>
`;

// Open in fullscreen popup
const popup = window.open(
    '',
    'valentinePopup',
    \`toolbar=no,location=no,status=no,menubar=no,scrollbars=no,resizable=no,width=\${screen.width},height=\${screen.height}\`
);

// Write the Valentine HTML into the popup
popup.document.write(valentineHTML);
popup.document.close();
</script>
</body>
</html>
