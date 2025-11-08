# xhs-video-downloader
The download app 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xiaohongshu Video Downloader</title>
<style>
  body {
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
  }
  .container {
    background: #fff;
    padding: 30px;
    border-radius: 20px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.2);
    text-align: center;
    width: 90%;
    max-width: 400px;
  }
  h1 {
    font-size: 22px;
    margin-bottom: 15px;
    color: #ff3366;
  }
  input {
    width: 100%;
    padding: 12px;
    border-radius: 10px;
    border: 2px solid #ff3366;
    outline: none;
    font-size: 16px;
  }
  button {
    margin-top: 15px;
    padding: 12px 25px;
    background: none;
    color: #ff3366;
    border: 2px solid #ff3366;
    border-radius: 25px;
    font-size: 16px;
    cursor: pointer;
    transition: 0.3s;
  }
  button:hover {
    background: #ff3366;
    color: white;
    transform: scale(1.05);
  }
  button:active {
    transform: scale(0.95);
  }
  #result {
    margin-top: 20px;
    font-size: 16px;
  }
  video {
    width: 100%;
    margin-top: 15px;
    border-radius: 10px;
  }
</style>
</head>
<body>
  <div class="container">
    <h1>🎥 Xiaohongshu Video Downloader</h1>
    <input type="text" id="videoUrl" placeholder="Paste Xiaohongshu video link here...">
    <button id="downloadBtn">⬇️ Download Video</button>
    <div id="result"></div>
  </div>

  <script>
    const button = document.getElementById('downloadBtn');
    const result = document.getElementById('result');

    button.addEventListener('click', async () => {
      const url = document.getElementById('videoUrl').value.trim();
      if (!url) {
        alert('Please paste a valid Xiaohongshu video link!');
        return;
      }
      result.innerHTML = "⏳ Fetching video link...";
      try {
        const apiUrl = `https://redsave.app/api/video?url=${encodeURIComponent(url)}`;
        const response = await fetch(apiUrl);
        const data = await response.json();
        if (data && data.video) {
          result.innerHTML = `
            ✅ <b>Video Ready!</b><br>
            <video controls src="${data.video}"></video><br>
            <a href="${data.video}" download class="downloadLink">
              <button>💾 Save Video</button>
            </a>
          `;
        } else {
          result.innerHTML = "❌ Failed to fetch video. Try another link!";
        }
      } catch (error) {
        result.innerHTML = "⚠️ Error fetching video. Please try again!";
      }
    });
  </script>
</body>
</html>
