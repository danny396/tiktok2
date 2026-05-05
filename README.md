<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Love Page 💖</title>
</head>
<body style="margin:0; font-family:Arial; background:pink; overflow:hidden; display:flex; justify-content:center; align-items:center; height:100vh;">



<div id="mainPage" style="text-align:center;">
    <h1 style="color: red">Love love love love love love </h1>
    <h1 style="color:white; font-size:2.5em;">Do you love me Mololuwa? 💕</h1>
    <button id="yesBtn" style="padding:12px 25px; font-size:18px; margin:10px; border:none; border-radius:10px; background:#ff4d6d; color:white; cursor:pointer;">YES 😍</button>
    <button id="noBtn" style="padding:12px 25px; font-size:18px; margin:10px; border:none; border-radius:10px; background:white; color:#ff4d6d; cursor:pointer; position:absolute;">NO 😅</button>
</div>

<div id="lovePage" style="display:none; flex-direction:column; align-items:center; color:white;">
    <div id="heart" style="width:100px; height:100px; background:red; position:relative; transform:rotate(-45deg); margin-bottom:20px;"></div>
    <p style="max-width:400px; font-size:18px; text-align:center;">
        MOLOLUWA 💖<br><br>
        "I love you not only for what you are, but for what I am when I am with you."<br><br>
        "Every moment with you feels like a beautiful dream.
        I admire you more than I probably say out loud. There’s a strength in you, a uniqueness,
        a way of being that stands out in a world where so much feels repetitive. You don’t just exist—you leave an impression. And I find myself constantly grateful that I get to be close enough to witness that, to learn from you, and to grow alongside you." ✨
    </p>
    <p style="color:red; background:black"> MERLIN🌹🌹</p>
</div>

<script>
// Create heart shape pieces
const heart = document.getElementById("heart");

const before = document.createElement("div");
before.style = "width:100px;height:100px;background:red;border-radius:50%;position:absolute;top:-50px;left:0;";
heart.appendChild(before);

const after = document.createElement("div");
after.style = "width:100px;height:100px;background:red;border-radius:50%;position:absolute;left:50px;top:0;";
heart.appendChild(after);

// Pulse animation
setInterval(() => {
    heart.style.transform = "rotate(-45deg) scale(1.2)";
    setTimeout(() => {
        heart.style.transform = "rotate(-45deg) scale(1)";
    }, 300);
}, 800);


// NO button runs away 😂
const noBtn = document.getElementById("noBtn");
noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
});


// 🌈 Confetti Physics
function createConfetti() {
    const colors = ["#ff4d6d","#ff0","#0ff","#0f0","#00f","#f0f","#fff"];

    for (let i = 0; i < 150; i++) {
        const confetti = document.createElement("div");

        let size = Math.random() * 8 + 4;

        confetti.style.position = "absolute";
        confetti.style.width = size + "px";
        confetti.style.height = size + "px";
        confetti.style.background = colors[Math.floor(Math.random() * colors.length)];
        confetti.style.left = (window.innerWidth / 2) + "px";
        confetti.style.top = (window.innerHeight / 2) + "px";
        confetti.style.opacity = "0.9";
        confetti.style.borderRadius = "50%";

        document.body.appendChild(confetti);

        let angle = Math.random() * 2 * Math.PI;
        let velocity = Math.random() * 6 + 4;
        let gravity = 0.15;
        let vx = Math.cos(angle) * velocity;
        let vy = Math.sin(angle) * velocity;

        let x = window.innerWidth / 2;
        let y = window.innerHeight / 2;

        function animate() {
            vy += gravity;
            x += vx;
            y += vy;

            confetti.style.left = x + "px";
            confetti.style.top = y + "px";
            confetti.style.transform = "rotate(" + (x + y) + "deg)";

            if (y < window.innerHeight) {
                requestAnimationFrame(animate);
            } else {
                confetti.remove();
            }
        }

        animate();
    }
}


// YES button ❤️
const yesBtn = document.getElementById("yesBtn");
yesBtn.addEventListener("click", () => {
    createConfetti();

    setTimeout(() => {
        document.getElementById("mainPage").style.display = "none";
        document.getElementById("lovePage").style.display = "flex";
    }, 700);
});
</script>

</body>
</html>