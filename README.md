<!DOCTYPE html>
<html>
<head>
<title>Will You Be My Valentine?</title>

<style>
body {
  background: linear-gradient(135deg, #ff758c, #ff7eb3);
  font-family: Arial, sans-serif;
  text-align: center;
  margin: 0;
  height: 100vh;
  overflow: hidden;
}

h1 {
  color: white;
  margin-top: 20px;
}

.names {
  color: white;
  font-size: 22px;
  margin-bottom: 15px;
}

.photos {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.photos img {
  width: 150px;
  height: 150px;
  border-radius: 20px;
  border: 4px solid white;
  object-fit: cover;
}

.buttons {
  margin-top: 30px;
  position: relative;
  height: 200px;
}

button {
  padding: 12px 25px;
  font-size: 18px;
  border-radius: 30px;
  border: none;
  cursor: pointer;
}

#yes {
  background: #ff2e63;
  color: white;
}

#no {
  position: absolute;
  background: white;
}
</style>
</head>

<body>

<h1>Will you be my Valentine? 💘</h1>
<div class="names">Yashi 💖 Ashish</div>

<div class="photos">
  <img src="yashi.jpg.JPG">
  <img src="ashish.jpg.jpg">
</div>

<div class="buttons">
  <button id="yes" onclick="yesClicked()">YES 💕</button>
  <button id="no" onmouseover="moveNo()">NO 😜</button>
</div>

<script>
function moveNo() {
  const no = document.getElementById("no");
  no.style.left = Math.random() * 250 + "px";
  no.style.top = Math.random() * 150 + "px";
}

function yesClicked() {
  document.body.innerHTML =
    "<h1>YAYYYY 💖💍<br>Ashish said YES 😍<br>I love you!</h1>";
}
</script>

</body>
</html>
