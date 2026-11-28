<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Primera Web Gratuita</title>
    <style>
        :root {
            --bg: #171326;
            --card: #211b35;
            --accent: #bd93f9;
            --text: #f8f8f2;
            --text-dim: #b2bec3;
        }
        body {
            font-family: system-ui, -apple-system, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 2rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
        }
        .card {
            background-color: var(--card);
            padding: 2.5rem;
            border-radius: 16px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.3);
            max-width: 500px;
            width: 100%;
            text-align: center;
            border: 1px solid rgba(189, 147, 249, 0.2);
        }
        h1 {
            color: var(--accent);
            margin-bottom: 0.5rem;
        }
        p {
            color: var(--text-dim);
            line-height: 1.5;
            margin-bottom: 1.5rem;
        }
        button {
            background-color: var(--accent);
            color: var(--bg);
            border: none;
            padding: 0.8rem 1.5rem;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            transition: opacity 0.2s;
        }
        button:hover {
            opacity: 0.9;
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>¡Hola, Ali! 🌸</h1>
        <p>Esta es tu página web de prueba 100% gratuita. Puedes subirla a GitHub Pages o Vercel en cuestión de minutos sin soltar un solo céntimo.</p>
        <button onclick="saludar()">¡Púlsame!</button>
    </div>

    <script>
        function saludar() {
            alert('¡Funciona a la perfección! Ya tienes la base lista.');
        }
    </script>
</body>
</html>