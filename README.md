# https-username.github.io-cute-photobooth
Cute photobooth web app
  <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cute Photo Booth UI</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #cfc7b5;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }

    .app {
      width: 320px;
      text-align: center;
    }

    .frame {
      background: #f9f5ed;
      border: 2px solid #333;
      border-radius: 20px;
      height: 200px;
      margin-bottom: 20px;
    }

    .buttons {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }

    button {
      background: #8fa3d8;
      border: none;
      padding: 12px 20px;
      border-radius: 10px;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover {
      opacity: 0.85;
    }

    .title {
      font-size: 32px;
      font-weight: bold;
      margin: 20px 0;
    }

    .star {
      background: #b7a46d;
      width: 140px;
      height: 140px;
      margin: 0 auto;
      clip-path: polygon(
        50% 0%,
        61% 35%,
        98% 35%,
        68% 57%,
        79% 91%,
        50% 70%,
        21% 91%,
        32% 57%,
        2% 35%,
        39% 35%
      );
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .star span {
      font-size: 18px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div class="app">
    <!-- Photo Frame -->
    <div class="frame"></div>

    <!-- Action Buttons -->
    <div class="buttons">
      <button>Save</button>
      <button>Share</button>
      <button>Photo</button>
      <button>Choose</button>
      <button>Delete</button>
      <button>Done</button>
    </div>

    <!-- Photobooth Screen -->
    <div class="title">CUTE<br>PHOTOBOOTH</div>
    <div class="star">
      <span>start</span>
    </div>
  </div>
</body>
</html>
