# Anika-apu-birthday
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday Anika 🎉</title>
<style>
body {
  margin: 0;
  height: 100vh;
  background: radial-gradient(circle, #1a1a2e, #000);
  color: white;
  font-family: 'Segoe UI', sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  overflow: hidden;
}

#container {
  display: none;
}

h1 {
  font-size: 3.5rem;
  color: #ffcc00;
  animation: glow 2s infinite;
}

p {
  font-size: 1.3rem;
  margin-top: 15px;
}

button {
  padding: 15px 30px;
  font-size: 1.1rem;
  border: none;
  border-radius: 30px;
  background: #ff4d6d;
  color: white;
  cursor: pointer;
}

@keyframes glow {
  0% { text-shadow: 0 0 5px #ffcc00; }
  50% { text-shadow: 0 0 20px #ffcc00; }
  100% { text-shadow: 0 0 5px #ffcc00; }
}
</style>
</head>

<body>

<div id="start">
  <button onclick="startSurprise()">Click here Anika 🎁</button>
</div>

<div id="container">
  <h1>🎂 Happy Birthday Anika 🎂</h1>
  <p>
    Ei dinটা শুধু তোমার ❤️<br><br>
    তোমার হাসি যেন সবসময় এমনই ঝলমলে থাকে ✨<br>
    Dreams গুলো এক এক করে সত্যি হোক 🌸<br><br>
    You are special. Always 💖
  </p>
</div>

<audio id="music" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"></audio>

<script>
function startSurprise() {
  document.getElementById("start").style.display = "none";
  document.getElementById("container").style.display = "block";
  document.getElementById("music").play();
}
</script>

</body>
</html>
