<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Multiplication Circle Art</title>
  <style>
    body {
      background: #111;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      color: white;
      font-family: Arial, sans-serif;
    }
    canvas {
      background: #000;
      border: 2px solid #fff;
      border-radius: 50%;
    }
    #controls {
      position: absolute;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      text-align: center;
    }
    input {
      width: 300px;
    }
  </style>
</head>
<body>
  <div id="controls">
    <label>Multiplier: <span id="multiplierValue">2</span></label><br>
    <input type="range" id="multiplier" min="1" max="50" value="2">
  </div>
  <canvas id="circleCanvas" width="600" height="600"></canvas>

  <script>
    const canvas = document.getElementById("circleCanvas");
    const ctx = canvas.getContext("2d");
    const multiplierInput = document.getElementById("multiplier");
    const multiplierValue = document.getElementById("multiplierValue");

    const points = 200; // number of points around the circle
    const radius = 280; // circle radius
    const centerX = canvas.width / 2;
    const centerY = canvas.height / 2;

    function draw(multiplier) {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.beginPath();
      ctx.arc(centerX, centerY, radius, 0, Math.PI * 2);
      ctx.strokeStyle = "#444";
      ctx.stroke();

      for (let i = 0; i < points; i++) {
        const angle = (i / points) * Math.PI * 2;
        const x = centerX + radius * Math.cos(angle);
        const y = centerY + radius * Math.sin(angle);

        const target = (i * multiplier) % points;
        const targetAngle = (target / points) * Math.PI * 2;
        const tx = centerX + radius * Math.cos(targetAngle);
        const ty = centerY + radius * Math.sin(targetAngle);

        ctx.beginPath();
        ctx.moveTo(x, y);
        ctx.lineTo(tx, ty);
        ctx.strokeStyle = `hsl(${i * 360 / points}, 100%, 50%)`;
        ctx.stroke();
      }
    }

    multiplierInput.addEventListener("input", () => {
      const multiplier = parseInt(multiplierInput.value);
      multiplierValue.textContent = multiplier;
      draw(multiplier);
    });

    draw(parseInt(multiplierInput.value));
  </script>
</body>
</html>
