<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentine 💗</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #ffc0cb;
  color: #fff;
  text-align: center;
  overflow: hidden;
}

.screen {
  display: none;
  height: 100vh;
  width: 100vw;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.show {
  display: flex;
}

button {
  padding: 15px 30px;
  font-size: 18px;
  border: none;
  border-radius: 25px;
  margin: 10px;
  cursor: pointer;
}

.yes {
  background: #ff4d6d;
  color: white;
}

.no {
  background: gray;
  color: white;
  position: absolute;
}

/* Balloons */
.balloon {
  position: absolute;
  font-size: 40px;
  cursor: pointer;
}

/* Puzzle */
#puzzle {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  gap: 5px;
}

.piece {
  width: 100px;
  height: 100px;
  background: #ff4d6d;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 20px;
  cursor: pointer;
}

/* Kisses */
.kiss {
  position: absolute;
  font-size: 30px;
  animation: fall 3s linear forwards;
}

@keyframes fall {
  to {
    transform: translateY(100vh);
    opacity: 0;
  }
}
</style>
</head>

<body>

<!-- SCREEN 1 -->
<div class="screen show" id="screen1">
  <h1>Hii baby 💗</h1>
  <h2>I hope you are ready for what's ahead</h2>
  <div>
    <button class="yes" onclick="nextScreen(2)">Yes</button>
    <button class="no" id="noBtn">No</button>
  </div>
</div>

<!-- SCREEN 2 -->
<div class="screen" id="screen2">
  <h2>Answer this to move forward 💕</h2>
  <h1>Do you know tu mera favourite hai?</h1>
  <button class="yes" onclick="nextScreen(3)">Yes</button>
</div>

<!-- SCREEN 3 -->
<div class="screen" id="screen3">
  <h2>Pop all the hearts 💖</h2>
</div>

<!-- SCREEN 4 -->
<div class="screen" id="screen4">
  <h2>Solve this 🧩</h2>
  <div id="puzzle"></div>
</div>

<!-- SCREEN 5 -->
<div class="screen" id="screen5">
  <h1>💋💋💋</h1>
</div>

<!-- SCREEN 6 -->
<div class="screen" id="screen6">
  <h1>Countdown to Valentine 💘</h1>
  <h2 id="countdown"></h2>
</div>

<script>
function nextScreen(n) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('show'));
  document.getElementById(`screen${n}`).classList.add('show');

  if (n === 3) startBalloons();
  if (n === 4) startPuzzle();
  if (n === 5) startKisses();
  if (n === 6) startCountdown();
}

/* NO BUTTON ESCAPE */
const noBtn = document.getElementById("noBtn");

function moveNoButton() {
  const x = Math.random() * (window.innerWidth - 120);
  const y = Math.random() * (window.innerHeight - 60);
  noBtn.style.left = x + "px";
  noBtn.style.top = y + "px";
}

noBtn.addEventListener("mouseover", moveNoButton);
noBtn.addEventListener("click", moveNoButton);

/* BALLOON GAME */
let popped = 0;
function startBalloons() {
  const screen = document.getElementById("screen3");
  screen.innerHTML = "<h2>Pop all the hearts 💖</h2>";
  popped = 0;

  for (let i = 0; i < 20; i++) {
    const b = document.createElement("div");
    b.className = "balloon";
    b.innerHTML = Math.random() > 0.5 ? "❤️" : "💖";
    b.style.left = Math.random() * 90 + "vw";
    b.style.top = Math.random() * 90 + "vh";
    b.onclick = () => {
      b.remove();
      popped++;
      if (popped === 20) nextScreen(4);
    };
    screen.appendChild(b);
  }
}

/* PUZZLE */
let order = shuffle([1,2,3,4,5,6,7,8,9]);

function startPuzzle() {
  const puzzle = document.getElementById("puzzle");
  puzzle.innerHTML = "";

  order.forEach(n => {
    const p = document.createElement("div");
    p.className = "piece";
    p.innerText = n;
    p.onclick = () => {
      const i = order.indexOf(n);
      if (i > 0) {
        [order[i], order[i - 1]] = [order[i - 1], order[i]];
        startPuzzle();
        if (order.join("") === "123456789") {
          setTimeout(() => nextScreen(5), 600);
        }
      }
    };
    puzzle.appendChild(p);
  });
}

function shuffle(arr) {
  return arr.sort(() => Math.random() - 0.5);
}

/* KISSES */
function startKisses() {
  for (let i = 0; i < 100; i++) {
    const k = document.createElement("div");
    k.className = "kiss";
    k.innerHTML = "💋";
    k.style.left = Math.random() * 100 + "vw";
    document.body.appendChild(k);
    setTimeout(() => k.remove(), 3000);
  }
  setTimeout(() => nextScreen(6), 3500);
}

/* COUNTDOWN */
function startCountdown() {
  const target = new Date(`February 14, ${new Date().getFullYear()} 00:00:00`);
  setInterval(() => {
    const now = new Date();
    const diff = target - now;

    const d = Math.floor(diff / (1000 * 60 * 60 * 24));
    const h = Math.floor(diff / (1000 * 60 * 60) % 24);
    const m = Math.floor(diff / (1000 * 60) % 60);
    const s = Math.floor(diff / 1000 % 60);

    document.getElementById("countdown").innerText =
      `${d}d ${h}h ${m}m ${s}s`;
  }, 1000);
}
</script>

</body>
</html>
