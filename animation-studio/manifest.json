<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>My Animation Studio – Export Edition</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body { background:#111; color:white; font-family:Arial; margin:0; }
section { padding:12px; border-bottom:1px solid #333; }
input, select, textarea, button {
  width:100%; padding:8px; margin-top:6px;
}
canvas {
  display:block;
  margin:10px auto;
  border:2px solid white;
}
button {
  background:#4CAF50;
  color:white;
  border:none;
}
</style>
</head>

<body>

<section>
<h2>🎞 Video Settings</h2>
<select id="quality">
  <option value="480">480p (Recommended)</option>
  <option value="720">720p (Stronger PC)</option>
</select>
</section>

<section>
<h2>🧍 Character Creator</h2>
<input id="cName" placeholder="Character name">
<input type="color" id="cColor" value="#ff0000">
<input type="range" id="cSize" min="20" max="50" value="35">
<button onclick="addCharacter()">Add Character</button>
</section>

<section>
<h2>🎭 Animation</h2>
<select id="animation">
  <option value="walk">Walk</option>
  <option value="run">Run</option>
  <option value="jump">Jump</option>
  <option value="bike">Bicycle</option>
</select>
</section>

<section>
<h2>🌍 Scene Builder</h2>
<select id="bg">
  <option value="skyblue">Sky</option>
  <option value="green">Field</option>
  <option value="gray">City</option>
  <option value="black">Night</option>
</select>

<textarea id="dialogue" placeholder="Dialogue"></textarea>

<select id="voice">
  <option value="male">Male voice</option>
  <option value="female">Female voice</option>
</select>

<input type="file" id="music" accept="audio/*">

<button onclick="addScene()">Add Scene</button>
</section>

<section>
<h2>🎥 Preview & Export</h2>
<canvas id="canvas"></canvas>
<button onclick="playMovie()">▶ Preview</button>
<button onclick="exportMovie()">🎥 Export 10–15 min Video</button>
</section>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

let characters = [];
let scenes = [];
let recorder, chunks = [];
let fps = 24;

function setResolution() {
  let q = quality.value;
  if (q === "480") {
    canvas.width = 854;
    canvas.height = 480;
  } else {
    canvas.width = 1280;
    canvas.height = 720;
  }
}
setResolution();
quality.onchange = setResolution;

function addCharacter() {
  characters.push({
    color: cColor.value,
    size: cSize.value
  });
  alert("Character added");
}

function addScene() {
  scenes.push({
    background: bg.value,
    dialogue: dialogue.value,
    voice: voice.value,
    animation: animation.value,
    music: music.files[0] ? URL.createObjectURL(music.files[0]) : null,
    characters: JSON.parse(JSON.stringify(characters))
  });
  alert("Scene added");
}

function speak(text, type) {
  if (!window.speechSynthesis) return;
  let u = new SpeechSynthesisUtterance(text);
  let v = speechSynthesis.getVoices();
  u.voice = v[type === "female" ? v.length-1 : 0];
  speechSynthesis.speak(u);
}

function drawCharacter(x, y, size, color, frame, anim) {
  ctx.strokeStyle = color;
  ctx.lineWidth = 3;

  ctx.beginPath();
  ctx.arc(x, y - size, size/2, 0, Math.PI*2);
  ctx.stroke();

  ctx.beginPath();
  ctx.moveTo(x, y - size/2);
  ctx.lineTo(x, y + size);
  ctx.stroke();

  let swing = Math.sin(frame/6) * 15;
  if (anim === "run") swing *= 2;
  if (anim === "jump") swing = 0;

  ctx.beginPath();
  ctx.moveTo(x, y);
  ctx.lineTo(x - swing, y + 20);
  ctx.moveTo(x, y);
  ctx.lineTo(x + swing, y + 20);
  ctx.stroke();

  ctx.beginPath();
  ctx.moveTo(x, y + size);
  ctx.lineTo(x - swing, y + size + 30);
  ctx.moveTo(x, y + size);
  ctx.lineTo(x + swing, y + size + 30);
  ctx.stroke();

  if (anim === "bike") {
    ctx.beginPath();
    ctx.arc(x - 20, y + size + 30, 15, 0, Math.PI*2);
    ctx.arc(x + 20, y + size + 30, 15, 0, Math.PI*2);
    ctx.stroke();
  }
}

function playMovie() {
  let i = 0;
  let audio = null;

  function playScene() {
    if (i >= scenes.length) return;

    let s = scenes[i];
    let x = -80;
    let frame = 0;
    canvas.style.background = s.background;

    speak(s.dialogue, s.voice);

    if (audio) audio.pause();
    if (s.music) {
      audio = new Audio(s.music);
      audio.play();
    }

    function animate() {
      ctx.clearRect(0,0,canvas.width,canvas.height);

      s.characters.forEach((c,n)=>{
        let y = canvas.height - 120;
        if (s.animation === "jump") {
          y -= Math.abs(Math.sin(frame/10))*50;
        }
        drawCharacter(x + n*120, y, c.size, c.color, frame, s.animation);
      });

      x += s.animation === "run" ? 3 : 1.5;
      frame++;

      if (x < canvas.width + 120) {
        setTimeout(()=>requestAnimationFrame(animate), 1000/fps);
      } else {
        if (audio) audio.pause();
        i++;
        playScene();
      }
    }
    animate();
  }
  playScene();
}

function exportMovie() {
  setResolution();
  const stream = canvas.captureStream(fps);
  recorder = new MediaRecorder(stream, { videoBitsPerSecond: 2500000 });
  chunks = [];

  recorder.ondataavailable = e => chunks.push(e.data);
  recorder.onstop = () => {
    let blob = new Blob(chunks, { type: "video/webm" });
    let url = URL.createObjectURL(blob);
    let a = document.createElement("a");
    a.href = url;
    a.download = "my-animated-movie.webm";
    a.click();
  };

  recorder.start();
  playMovie();

  // 15 minutes max export
  setTimeout(() => recorder.stop(), 15 * 60 * 1000);
}
</script>

</body>
</html>