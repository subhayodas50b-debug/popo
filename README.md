<!DOCTYPE html>
<html>
<head>
<title>For Popo 💖</title>

<style>
body {
  margin: 0;
  overflow: hidden;
  text-align: center;
  font-family: Arial, sans-serif;
  background: radial-gradient(circle at top, #ff9a9e, #ff4d6d);
  color: white;
}

/* Glow animation */
@keyframes glow {
  0% { text-shadow: 0 0 10px white; }
  50% { text-shadow: 0 0 25px pink; }
  100% { text-shadow: 0 0 10px white; }
}

h1 {
  margin-top: 120px;
  font-size: 36px;
  animation: glow 2s infinite;
}

p {
  font-size: 20px;
}

button {
  font-size: 20px;
  padding: 12px 30px;
  margin: 20px;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  transition: 0.3s;
}

#yes {
  background-color: white;
  color: #ff4d6d;
}

#yes:hover {
  transform: scale(1.1);
}

#no {
  background-color: #ff4d6d;
  color: white;
  position: absolute;
}

/* Floating hearts */
.heart {
  position: absolute;
  animation: float 5s linear infinite;
}

@keyframes float {
  0% { transform: translateY(100vh); opacity: 1; }
  100% { transform: translateY(-10vh); opacity: 0; }
}

/* Love letter popup */
#letter {
  display: none;
  position: fixed;
  top: 25%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: white;
  color: #ff4d6d;
  padding: 25px;
  border-radius: 15px;
  width: 300px;
  box-shadow: 0 0 20px pink;
}
</style>
</head>

<body>

<h1>Popo, Will You Be My Valentine? 💖</h1>
<p>You are my today, my tomorrow, and my forever ❤️</p>

<button onclick="showLetter()">Open My Heart 💌</button>

<div id="letter">
  <h3>My Dear Popo 💕</h3>
  <p>You make my world brighter and my heart softer every day.  
  I promise to love you, annoy you, and choose you forever.  
  — Yours, Subbu ❤️</p>
  <button id="yes" onclick="yesClick()">Yes, Always 💕</button>
  <button id="no" onmouseover="moveButton()">No 🙈</button>
</div>

<audio id="bgMusic" loop>
  <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_115b9b7e6c.mp3?filename=romantic-love-112194.mp3" type="audio/mpeg">
</audio>

<script>

// Play music after first click
document.addEventListener("click", function() {
  document.getElementById("bgMusic").play();
}, { once: true });

function showLetter() {
  document.getElementById("letter").style.display = "block";
}

function yesClick() {
  document.body.innerHTML = `
    <h1>I Love You So Much, Popo 💍💖</h1>
    <p>You just made Subbu the happiest person alive ❤️</p>
    <h2>🎉 Forever & Always 🎉</h2>
  `;
  confetti();
}

function moveButton() {
  var button = document.getElementById("no");
  var x = Math.random() * (window.innerWidth - 100);
  var y = Math.random() * (window.innerHeight - 50);
  button.style.left = x + "px";
  button.style.top = y + "px";
}

// Floating hearts
setInterval(function() {
  var heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = "💖";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = (Math.random() * 20 + 15) + "px";
  document.body.appendChild(heart);
  setTimeout(() => heart.remove(), 5000);
}, 300);

// Simple confetti effect
function confetti() {
  for (let i = 0; i < 100; i++) {
    let conf = document.createElement("div");
    conf.innerHTML = "✨";
    conf.style.position = "absolute";
    conf.style.left = Math.random() * 100 + "vw";
    conf.style.top = Math.random() * 100 + "vh";
    conf.style.fontSize = "20px";
    document.body.appendChild(conf);
  }
}

</script>

</body>
</html>
