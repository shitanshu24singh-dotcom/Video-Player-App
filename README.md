<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Video Player App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f9;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .player {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      width: 600px;
      text-align: center;
    }
    video {
      width: 100%;
      border-radius: 10px;
    }
    .controls {
      margin-top: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    button {
      padding: 8px 12px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      background: #2196F3;
      color: white;
    }
    button:hover {
      background: #1976D2;
    }
    input[type="range"] {
      width: 150px;
    }
  </style>
</head>
<body>
  <div class="player">
    <h2>Video Player</h2>
    <video id="video" src="https://www.w3schools.com/html/mov_bbb.mp4"></video>
    <div class="controls">
      <button onclick="togglePlay()">Play/Pause</button>
      <button onclick="stopVideo()">Stop</button>
      <input type="range" id="progress" value="0" step="0.1">
      <input type="range" id="volume" min="0" max="1" step="0.1" value="1">
    </div>
  </div>

  <script>
    const video = document.getElementById("video");
    const progress = document.getElementById("progress");
    const volume = document.getElementById("volume");

    function togglePlay() {
      if (video.paused) {
        video.play();
      } else {
        video.pause();
      }
    }

    function stopVideo() {
      video.pause();
      video.currentTime = 0;
    }

    video.addEventListener("timeupdate", () => {
      progress.value = (video.currentTime / video.duration) * 100;
    });

    progress.addEventListener("input", () => {
      video.currentTime = (progress.value / 100) * video.duration;
    });

    volume.addEventListener("input", () => {
      video.volume = volume.value;
    });
  </script>
</body>
</html>
