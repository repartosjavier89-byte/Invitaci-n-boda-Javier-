<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Invitación Javier & Paulina</title>
  <style>
    body {
      margin: 0;
      font-family: "Georgia", serif;
      background: #fefefe;
      color: #333;
    }

    .hero {
      background: url('fondo.jpg') no-repeat center center/cover;
      height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: white;
      text-align: center;
      background-attachment: fixed;
    }

    .hero h1 {
      font-size: 3rem;
      margin: 0;
    }

    .hero p {
      font-size: 1.5rem;
      margin: 10px 0 0;
    }

    .section {
      padding: 60px 20px;
      text-align: center;
    }

    .countdown {
      font-size: 2rem;
      font-weight: bold;
      margin-top: 20px;
    }

    footer {
      background: #222;
      color: #fff;
      text-align: center;
      padding: 20px;
      font-size: 0.9rem;
    }

    button {
      background: #ffcccb;
      border: none;
      padding: 10px 20px;
      margin-top: 20px;
      border-radius: 25px;
      font-size: 1rem;
      cursor: pointer;
    }
    button:hover {
      background: #ffb3b3;
    }
  </style>
</head>
<body>
  <!-- Portada -->
  <div class="hero">
    <h1>Javier & Paulina</h1>
    <p>¡Nos casamos!</p>
    <button onclick="playMusic()">🎶 Reproducir música</button>
  </div>

  <!-- Cuenta regresiva -->
  <div class="section">
    <h2>Falta para nuestro gran día</h2>
    <div class="countdown" id="countdown"></div>
  </div>

  <!-- Detalles -->
  <div class="section" style="background:#f9f9f9;">
    <h2>Ceremonia & Recepción</h2>
    <p><strong>Fecha:</strong> 12 de Diciembre de 2025</p>
    <p><strong>Lugar:</strong> Hacienda La Esperanza</p>
    <p><a href="https://maps.google.com" target="_blank">📍 Ver en Google Maps</a></p>
  </div>

  <!-- Footer -->
  <footer>
    Con cariño, Javier & Paulina 💕
  </footer>

  <!-- Música -->
  <audio id="music" src="cancion.mp3" loop></audio>

  <script>
    // Música con fade in
    const music = document.getElementById("music");
    function playMusic() {
      music.volume = 0;
      music.play();
      let vol = 0;
      const fade = setInterval(() => {
        if (vol < 1) {
          vol += 0.05;
          music.volume = vol;
        } else {
          clearInterval(fade);
        }
      }, 200);
    }

    // Cuenta regresiva
    const targetDate = new Date("Dec 12, 2025 17:00:00").getTime();
    const countdown = document.getElementById("countdown");

    setInterval(() => {
      const now = new Date().getTime();
      const distance = targetDate - now;

      const days = Math.floor(distance / (1000 * 60 * 60 * 24));
      const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000*60*60));
      const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000*60));
      const seconds = Math.floor((distance % (1000 * 60)) / 1000);

      countdown.innerHTML = `${days}d ${hours}h ${minutes}m ${seconds}s`;
    }, 1000);
  </script>
</body>
</html>
