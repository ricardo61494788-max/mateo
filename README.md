```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>¡Feliz Cumpleaños, Mateo! 🎉</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Fredoka (festive headings) & Poppins (clean body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

  <style>
    /* Configuración de tipografías y tema base */
    :root {
      --bg-deep: #0b1026;
      --bg-mid: #161b3d;
      --accent-gold: #ffd166;
      --accent-coral: #ff6b6b;
      --accent-teal: #4ecdc4;
      --accent-violet: #9b5de5;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background: radial-gradient(circle at 15% 20%, rgba(155, 93, 229, 0.25), transparent 40%),
                  radial-gradient(circle at 85% 30%, rgba(78, 205, 196, 0.2), transparent 40%),
                  radial-gradient(circle at 50% 80%, rgba(255, 107, 107, 0.18), transparent 45%),
                  linear-gradient(160deg, #090d1f 0%, #121738 45%, #19133a 100%);
      color: #f8fafc;
      min-height: 100vh;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .font-display {
      font-family: 'Fredoka', sans-serif;
    }

    /* Glassmorphism elegante */
    .glass-card {
      background: rgba(255, 255, 255, 0.06);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
    }

    /* Luces Bokeh suaves en el fondo */
    .bokeh {
      position: fixed;
      border-radius: 50%;
      filter: blur(48px);
      opacity: 0.35;
      pointer-events: none;
      z-index: 0;
      animation: floatBokeh 14s ease-in-out infinite alternate;
    }

    @keyframes floatBokeh {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(30px, -40px) scale(1.15); }
    }

    /* Globos flotantes */
    .balloon-container {
      position: fixed;
      inset: 0;
      overflow: hidden;
      pointer-events: none;
      z-index: 1;
    }

    .balloon {
      position: absolute;
      bottom: -140px;
      width: 58px;
      height: 70px;
      border-radius: 50% 50% 48% 48%;
      opacity: 0.72;
      animation: floatUp linear infinite;
      box-shadow: inset -10px -10px 18px rgba(0, 0, 0, 0.25),
                  inset 8px 10px 18px rgba(255, 255, 255, 0.35);
    }

    .balloon::before {
      content: '';
      position: absolute;
      bottom: -6px;
      left: 50%;
      transform: translateX(-50%);
      width: 10px;
      height: 8px;
      background: inherit;
      clip-path: polygon(0 100%, 50% 0, 100% 100%);
    }

    .balloon::after {
      content: '';
      position: absolute;
      bottom: -52px;
      left: 50%;
      transform: translateX(-50%);
      width: 1.5px;
      height: 48px;
      background: rgba(255, 255, 255, 0.38);
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) translateX(0) rotate(-3deg);
      }
      50% {
        transform: translateY(-55vh) translateX(18px) rotate(4deg);
      }
      100% {
        transform: translateY(-120vh) translateX(-14px) rotate(-3deg);
      }
    }

    /* Animación de título principal */
    .shimmer-text {
      background: linear-gradient(90deg, #ffd166, #ff6b6b, #4ecdc4, #ffd166);
      background-size: 250% auto;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: shimmer 5s linear infinite;
    }

    @keyframes shimmer {
      to { background-position: 250% center; }
    }

    /* Botones con estilo festivo */
    .btn-festive {
      background: linear-gradient(135deg, #ff6b6b 0%, #ffd166 100%);
      color: #121738;
      box-shadow: 0 10px 28px rgba(25
