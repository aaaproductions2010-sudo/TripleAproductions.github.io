# TripleAproductions.github.io
<!DOCTYPE html>
<html>
<head>
  <title>Triple A Productions</title>
  <style>
    body {
      font-family: Arial;
      background: #0f172a;
      color: white;
      text-align: center;
    }
    header {
      padding: 20px;
      background: #1e293b;
    }
    h1 {
      color: #38bdf8;
    }
    .box {
      background: #1e293b;
      margin: 20px;
      padding: 20px;
      border-radius: 12px;
    }
    .videos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 15px;
      padding: 10px;
    }
    .video {
      background: #0f172a;
      border-radius: 10px;
      padding: 10px;
    }
    .video img {
      width: 100%;
      border-radius: 10px;
    }
    .video p {
      font-size: 14px;
    }
    button {
      padding:10px 20px;
      font-size:18px;
      background:red;
      color:white;
      border:none;
      border-radius:8px;
      cursor:pointer;
    }
  </style>
</head>

<body>

<header>
  <h1>🎮 Triple A Productions</h1>
  <p>Average dudes posting good content weekly and trying their best to get famous</p>
  <p><b>👉 Please Like & Subscribe!</b></p>
</header>

<div class="box">
  <h2>🔴 Live Subscriber Count</h2>
  <iframe height="80" width="300"
    src="https://socialcounts.org/youtube-live-subscriber-count/UCWs628-cstIgLIfqLEi7BbQ">
  </iframe>
</div>

<div class="box">
  <h2>📅 Stream Schedule</h2>
  <p>weekly😍</p>
  <p>
</div>

<div class="box">
  <h2>🎥 Latest Videos</h2>
  <div class="videos" id="videoContainer"></div>
</div>

<div class="box">
  <h2>🔥 Subscribe</h2>
  <a href="https://www.youtube.com/channel/UCWs628-cstIgLIfqLEi7BbQ" target="_blank">
    <button>Subscribe Now</button>
  </a>
</div>

<script>
const API_KEY = "AIzaSyC3GhS8s2CMbfxp-ia839AIko4VNLjRJbY";
const CHANNEL_ID = "UCWs628-cstIgLIfqLEi7BbQ";

async function loadVideos() {
  const url = `https://www.googleapis.com/youtube/v3/search?key=${API_KEY}&channelId=${CHANNEL_ID}&part=snippet,id&order=date&maxResults=6`;

  const res = await fetch(url);
  const data = await res.json();

  const container = document.getElementById("videoContainer");

  data.items.forEach(item => {
    if (item.id.videoId) {
      const video = document.createElement("div");
      video.className = "video";

      video.innerHTML = `
        <a href="https://www.youtube.com/watch?v=${item.id.videoId}" target="_blank">
          <img src="${item.snippet.thumbnails.medium.url}">
        </a>
        <p>${item.snippet.title}</p>
      `;

      container.appendChild(video);
    }
  });
}

loadVideos();
</script>

</body>
</html>
