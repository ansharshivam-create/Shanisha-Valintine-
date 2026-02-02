<!DOCTYPE html>
<html>
<head>
  <title>For Shanisha 💖</title>
  <style>
    body {
      background: pink;
      font-family: Arial, sans-serif;
      text-align: center;
      padding-top: 100px;
    }
    h1 {
      color: #c2185b;
      font-size: 40px;
    }
    button {
      font-size: 20px;
      padding: 12px 25px;
      margin: 20px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }
    #yes {
      background: #4caf50;
      color: white;
    }
    #no {
      background: #f44336;
      color: white;
    }
  </style>
</head>
<body>

  <h1>Shanisha 💕</h1>
  <h2>Will you be my Valentine? 💌</h2>

  <button id="yes" onclick="yesClicked()">Yes</button>
  <button id="no" onclick="noClicked()">No</button>

  <script>
    function yesClicked() {
      document.body.innerHTML = `
        <h1>Yayyyy 😍❤️</h1>
        <h2>You made me the happiest person 💖</h2>
        <h3>Happy Valentine’s Day Shanisha 🌹</h3>
      `;
    }

    function noClicked() {
      alert("Nooo 😢 Try again, select YES only! 💕");
    }
  </script>

</body>
</html>
