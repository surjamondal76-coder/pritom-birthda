# pritom-birthda
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday Pritom!</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #141e30, #243b55);
    color: white;
    text-align: center;
}

h1 {
    font-size: 3em;
    margin-top: 20px;
}

h2 {
    color: #ffeb3b;
}

.container {
    padding: 20px;
}

/* PHOTO SLIDER */
.slider {
    width: 320px;
    height: 420px;
    margin: 20px auto;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 10px 25px rgba(0,0,0,0.5);
}

.slider img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* GAME */
.game {
    margin-top: 30px;
}

.balloon {
    font-size: 3em;
    cursor: pointer;
    display: inline-block;
    margin: 10px;
    animation: float 2s infinite ease-in-out;
}

@keyframes float {
    0% { transform: translateY(0); }
    50% { transform: translateY(-20px); }
    100% { transform: translateY(0); }
}

.score {
    font-size: 1.5em;
    margin-top: 10px;
    color: #00e5ff;
}

.card {
    background: rgba(255,255,255,0.15);
    padding: 20px;
    border-radius: 15px;
    max-width: 500px;
    margin: 20px auto;
}

button {
    padding: 12px 25px;
    border: none;
    border-radius: 30px;
    font-size: 1em;
    cursor: pointer;
    background: #ff9800;
    color: white;
}

button:hover {
    background: #ff5722;
}

footer {
    margin-top: 40px;
    opacity: 0.8;
}
</style>
</head>

<body>

<div class="container">

    <h1>🎉 Happy Birthday 🎉</h1>
    <h2>PRITOM 🏆</h2>

    <!-- PHOTO SLIDER -->
    <div class="slider">
        <img id="slide" src="photo1.jpg" alt="Pritom Photo">
    </div>

    <div class="card">
        <p>
            🎂 Happy Birthday <strong>Pritom</strong>! 🎮  
            May your life be full of happiness, success,
            and unforgettable moments 🚀🔥
        </p>
    </div>

    <!-- GAME -->
    <div class="game">
        <h2>🎈 Pop the Balloons for PRITOM 🎈</h2>
        <p>Click all balloons to win!</p>

        <div id="balloons">
            <span class="balloon" onclick="pop(this)">🎈</span>
            <span class="balloon" onclick="pop(this)">🎈</span>
            <span class="balloon" onclick="pop(this)">🎈</span>
            <span class="balloon" onclick="pop(this)">🎈</span>
            <span class="balloon" onclick="pop(this)">🎈</span>
        </div>

        <div class="score">Score: <span id="score">0</span></div>

        <br>
        <button onclick="resetGame()">Restart Game 🔄</button>
    </div>

    <footer>
        Made with ❤️ especially for PRITOM
    </footer>

</div>

<script>
/* PHOTO SLIDER */
let images = ["photo1.jpg", "photo2.jpg", "photo3.jpg"];
let index = 0;

setInterval(() => {
    index = (index + 1) % images.length;
    document.getElementById("slide").src = images[index];
}, 2500);

/* GAME */
let score = 0;

function pop(balloon) {
    balloon.innerHTML = "💥";
    balloon.style.pointerEvents = "none";
    score++;
    document.getElementById("score").innerText = score;

    if (score === 5) {
        setTimeout(() => {
            alert("🎉 CONGRATULATIONS PRITOM! 🎂\nYOU WIN! HAPPY BIRTHDAY! 🎉");
        }, 300);
    }
}

function resetGame() {
    score = 0;
    document.getElementById("score").innerText = score;
    let balloons = document.querySelectorAll(".balloon");
    balloons.forEach(b => {
        b.innerHTML = "🎈";
        b.style.pointerEvents = "auto";
    });
}
</script>

</body>
</html>
