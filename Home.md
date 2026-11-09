<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wiki - Reto 1: Consultoría E-Sport (Fase 1)</title>
    <style>
        :root {
            --bg-color: #0d1117;
            --card-bg: #161b22;
            --border-color: #30363d;
            --text-color: #c9d1d9;
            --text-heading: #f0f6fc;
            --accent-color: #58a6ff;
            --accent-green: #3fb950;
            --accent-purple: #bc8cff;
            --code-bg: #1f242c;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 40px;
            box-shadow: 0 4px 24px rgba(0,0,0,0.5);
        }

        h1 {
            color: var(--text-heading);
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 12px;
            margin-top: 0;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        h2 {
            color: var(--text-heading);
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 8px;
            margin-top: 30px;
        }

        .badge {
            display: inline-block;
            padding: 4px 8px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: bold;
            background-color: rgba(63, 185, 80, 0.15);
            color: var(--accent-green);
            border: 1px solid var(--accent-green);
        }

        pre {
            background-color: var(--code-bg);
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 16px;
            overflow-x: auto;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>
        <span>🎮 Reto 1: Consultoría E-Sport</span>
        <span class="badge">FASE 1</span>
    </h1>

    <p>Bienvenido a la Wiki del <strong>Grupo 2</strong> para el desarrollo de la plataforma de gestión de competiciones de <strong>E-Sports</strong> en Egibide (CFGS DAW 2026/2027).</p>

    <h2>👥 Integrantes del Equipo</h2>
    <ul>
        <li>Alejandro</li>
        <li>Jon Flores</li>
        <li>Oier Barrón</li>
        <li>Arkaitz</li>
        <li>Unai</li>
    </ul>

    <h2>📋 Estado de Entregables - Fase 1</h2>
    <ul>
        <li>✔️ <strong>Repositorio GitHub organizado</strong> (Carpetas BBDD, ED, PROG, DIGI)</li>
        <li>✔️ <strong>Requisitos Funcionales y No Funcionales (ERS)</strong> (ED/Fase1/)</li>
        <li>✔️ <strong>Diagrama de Casos de Uso</strong> (ED/Fase1/casosDeUsoG2.png)</li>
        <li>✔️ <strong>Diagrama Entidad-Relación (MER)</strong> (BBDD/Fase1/MER_G2_F1.png)</li>
        <li>✔️ <strong>Programa de Consola Java (PingPong)</strong> (PROG/fase1/PingPong/)</li>
    </ul>

    <h2>📌 Reglas de Negocio del Sistema</h2>
    <ul>
        <li><strong>Equipos:</strong> Número total par. Máximo 6 jugadores y mínimo 2 para generar el calendario.</li>
        <li><strong>Jugadores:</strong> Salario superior al SMI.</li>
        <li><strong>Competición:</strong> Todos contra todos. 1 jornada por semana en un mismo día.</li>
    </ul>

    <h2>📂 Estructura del Proyecto</h2>
    <pre><code>RetoGrupo2/
├── BBDD/                # Módulo de Bases de Datos
├── ED/                  # Módulo de Entornos de Desarrollo
├── PROG/                # Módulo de Programación
└── DIGI/                # Módulo de Digitalización</code></pre>
</div>

</body>
</html>