<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Important Question 👀</title>
  <style>
    body {
      font-family: "Comic Sans MS", Arial, sans-serif;
      background: linear-gradient(135deg, #ffecd2, #fcb69f);
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0;
    }

    .card {
      background: #fff;
      padding: 25px;
      border-radius: 20px;
      text-align: center;
      width: 320px;
      box-shadow: 0 15px 30px rgba(0,0,0,0.2);
    }

    h1 {
      margin-bottom: 10px;
    }

    p {
      color: #444;
      font-size: 15px;
    }

    img {
      width: 100%;
      border-radius: 12px;
      margin: 15px 0;
    }

    button {
      padding: 10px 16px;
      border: none;
      border-radius: 10px;
      font-size: 16px;
      cursor: pointer;
      margin: 6px;
    }

    .yes {
      background: #4CAF50;
      color: white;
    }

    .no {
      background: #ff5c5c;
      color: white;
      position: relative;
    }

    #result {
      margin-top: 15px;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>🚨 Emergency 🚨</h1>
    <p>After deep thinking, 3 brain cells, and zero sleep…</p>

    <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExNTRyem5rdXk1ZmM1cXh2cGZ4d2ZsNDRvdG5wdTJ0YWk3cXR0bXN5NyZlcD12MV9naWZzX3NlYXJjaCZjdD1n/l0HlBO7eyXzSZkJri/giphy.gif">

    <h3>Will you be my best friend forever? 🤝😎</h3>

    <button class="yes" onclick="yesClick()">YES OBVIOUSLY 😁</button>
    <button class="no" onmouseover="moveNo()">No 🙄</button>

    <div id="result"></div>
  </div>

  <script>
    function yesClick() {
      document.getElementById("result").innerHTML =
        "🎉 CONGRATULATIONS 🎉<br>You are officially stuck with me forever 😈😂";
    }

    function moveNo() {
      const btn = document.querySelector(".no");
      btn.style.left = Math.random() * 120 - 60 + "px";
      btn.style.top = Math.random() * 120 - 60 + "px";
    }
  </script>

</body>
</html>
