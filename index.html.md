# index.html  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Yashi ❤️ Ashish</title>  
  
<style>  
  body {  
    margin: 0;  
    height: 100vh;  
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    font-family: Arial, sans-serif;  
    overflow: hidden;  
  }  
  
  .card {  
    background: white;  
    padding: 30px;  
    border-radius: 20px;  
    text-align: center;  
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);  
    width: 320px;  
  }  
  
  h1 {  
    color: #e6005c;  
    margin-bottom: 10px;  
  }  
  
  p {  
    font-size: 16px;  
    margin-bottom: 15px;  
  }  
  
  .photos {  
    display: flex;  
    justify-content: center;  
    gap: 15px;  
    margin-bottom: 20px;  
  }  
  
  .photos img {  
    width: 90px;  
    height: 90px;  
    border-radius: 50%;  
    object-fit: cover;  
    border: 3px solid #ff5f8d;  
  }  
  
  button {  
    font-size: 18px;  
    padding: 10px 22px;  
    border: none;  
    border-radius: 12px;  
    cursor: pointer;  
    margin: 8px;  
  }  
  
  #yes {  
    background: #ff3366;  
    color: white;  
  }  
  
  #no {  
    position: absolute;  
    background: #eee;  
  }  
</style>  
</head>  
  
<body>  
  
<!-- 🎵 MUSIC (optional) -->  
<audio autoplay loop>  
  <source src="song.mp3" type="audio/mpeg">  
</audio>  
  
<div class="card">  
  <h1>Ashish 💖</h1>  
  <p>Will you be my Valentine?<br><b>— Yashi</b></p>  
  
  <div class="photos">  
    <img src="yashi.jpg" alt="Yashi">  
    <img src="ashish.jpg" alt="Ashish">  
  </div>  
  
  <button id="yes" onclick="yesClicked()">Yes ❤️</button>  
  <button id="no" onmouseover="moveNo()">No 🙄</button>  
</div>  
  
<script>  
  function moveNo() {  
    const noBtn = document.getElementById("no");  
    const x = Math.random() * (window.innerWidth - 100);  
    const y = Math.random() * (window.innerHeight - 50);  
    noBtn.style.left = x + "px";  
    noBtn.style.top = y + "px";  
  }  
  
  function yesClicked() {  
    document.body.innerHTML = `  
      <div style="  
        height:100vh;  
        display:flex;  
        justify-content:center;  
        align-items:center;  
        flex-direction:column;  
        background:linear-gradient(135deg,#ff9a9e,#fad0c4);  
        color:white;  
        text-align:center;  
      ">  
        <h1>YAYYY!!! 💘🥰</h1>  
        <p style="font-size:20px;">  
          Ashish is officially Yashi’s Valentine 💑<br><br>  
          Best choice ever 😌✨  
        </p>  
      </div>  
    `;  
  }  
</script>  
  
</body>  
</html>  
