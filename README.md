<!DOCTYPE html>
<html>
<head>
  <title>Valentine 💖</title>
  <style>
    body {
      text-align: center;
      font-family: Arial;
      margin-top: 100px;
    }
    #no {
      position: absolute;
    }
  </style>
</head>
<body>

<h1>Will you be my Valentine? 💘</h1>
<button onclick="alert('YEAY! 💖')">YES</button>
<button id="no">NO</button>

<script>
  const noBtn = document.getElementById("no");
  noBtn.addEventListener("mouseover", () => {
    noBtn.style.left = Math.random() * 300 + "px";
    noBtn.style.top = Math.random() * 300 + "px";
  });
</script>

</body>
</html>
