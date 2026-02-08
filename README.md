<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Mening birinchi o‘yinim</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #0f172a;
      color: white;
    }
    button {
      padding: 15px 30px;
      font-size: 20px;
      cursor: pointer;
      border-radius: 10px;
      border: none;
      background: #22c55e;
    }
    button:hover {
      background: #16a34a;
    }
  </style>
</head>
<body>

  <h1>🎮 Tugmani bos o‘yini</h1>
  <p>Ochko: <span id="score">0</span></p>
  <button onclick="addScore()">BOS!</button>

  <script>
    let score = 0;

    function addScore() {
      score++;
      document.getElementById("score").innerText = score;
    }
  </script>

</body>
</html>
