<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Stammbaum mit Punnett</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background-color: #f4f4f9;
        color: #333;
        text-align: center;
        margin: 0;
        padding: 0;
    }

    header {
        background-color: #4a90e2;
        color: white;
        padding: 20px 0;
        font-size: 1.8em;
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 20px;
    }

    main {
        margin: 20px auto;
        max-width: 1200px;
    }

    /* Botón rojo de información */
    #infoButton {
        background-color: #e74c3c; /* rojo */
        color: white;
        border: none;
        padding: 10px 20px;
        margin-top: 10px;
        cursor: pointer;
        font-size: 1em;
        border-radius: 5px;
    }

    /* Caja informativa */
    #infoBox {
        display: none;
        margin: 20px auto;
        width: 60%;
        background-color: #ffffff;
        border: 2px solid #e74c3c;
        padding: 15px;
        border-radius: 8px;
        text-align: left;
        box-shadow: 0 2px 6px rgba(0,0,0,0.2);
    }

    #infoBox h3 {
        margin-top: 0;
        color: #e74c3c;
    }

    /* Tabla Punnett */
    table.punnett {
        margin: 20px auto;
        border-collapse: collapse;
        font-size: 16px;
    }

    table.punnett, table.punnett th, table.punnett td {
        border: 2px solid black;
    }

    table.punnett th, table.punnett td {
        width: 60px;
        height: 60px;
        text-align: center;
        vertical-align: middle;
    }

    .RR { font-weight: bold; color: #003366; }
    .Rr { font-weight: bold; color: #0077cc; }

    .parent-labels {
        display: flex;
        justify-content: center;
        gap: 60px;
        margin-bottom: 10px;
    }

    .parent-label {
        font-weight: bold;
        font-size: 18px;
    }

    /* Leyenda gráfica del árbol */
    .legend-box {
        fill: #f0f0f0;
        stroke: black;
        stroke-width: 1;
    }
    .legend-text {
        font-size: 14px;
        fill: black;
        text-anchor: start;
    }

    /* Explicación */
    .explanation {
        max-width: 400px;
        margin: 10px auto;
        text-align: left;
        font-size: 14px;
        background-color: #f0f0f0;
        padding: 10px;
        border-radius: 6px;
        border: 1px solid #ccc;
    }

    footer {
        background-color: #4a90e2;
        color: white;
        padding: 10px;
        font-size: 0.9em;
    }
</style>
</head>
<body>
<header>
    <div>Familienstammbaum</div>
    <div>Thiago Parejas S3C 2025</div>
</header>

<main>
    <p>Schematische Darstellung der genetischen Vererbung (vier Generationen).</p>

    <!-- Botón rojo de información -->
    <button id="infoButton" onclick="toggleInfo()">Info Morbus Scheuermann</button>

    <!-- Caja informativa -->
    <div id="infoBox">
        <p>Morbus Scheuermann ist eine leichte, erbliche Krankheit der Wirbelsäule. 
        Sie beginnt oft in der Jugend und verursacht manchmal Rückenschmerzen oder eine kleine Krümmung im Rücken. 
        Die Krankheit ist normalerweise nicht schwer und viele Menschen können ein normales Leben führen.</p>
        <img id="punnettImage" src="/mnt/data/bb0fe718-e234-4496-a44c-edaead1ecebf.png" alt="Punnett-Quadrat für Morbus Scheuermann" />
    </div>

    <!-- Árbol genealógico -->
    <svg width="1200" height="600" viewBox="0 0 1200 600">
        <!-- Generación I -->
        <rect x="250" y="50" width="40" height="40" stroke="black" fill="white" />
        <text x="270" y="100" font-size="8" fill="black" text-anchor="middle">Übergroßvater João</text>
        <circle cx="350" cy="70" r="20" stroke="black" fill="white" />
        <text x="350" y="100" font-size="8" fill="black" text-anchor="middle">Übergroßmutter Ana</text>
        <line x1="290" y1="70" x2="330" y2="70" stroke="black" />
        <line x1="310" y1="70" x2="310" y2="110" stroke="black" />

        <!-- Generación II -->
        <circle cx="310" cy="130" r="20" stroke="black" fill="white" />
        <text x="310" y="160" font-size="8" fill="black" text-anchor="middle">Eliane Großmutter</text>
        <rect x="370" y="110" width="40" height="40" stroke="black" fill="white" />
        <text x="390" y="160" font-size="8" fill="black" text-anchor="middle">Carlos Großvater</text>
        <line x1="330" y1="130" x2="370" y2="130" stroke="black" />
        <line x1="350" y1="130" x2="350" y2="180" stroke="black" />

        <!-- Generación III -->
        <line x1="200" y1="180" x2="520" y2="180" stroke="black" />
        <line x1="230" y1="180" x2="230" y2="200" stroke="black" />
        <line x1="280" y1="180" x2="280" y2="200" stroke="black" />
        <line x1="330" y1="180" x2="330" y2="200" stroke="black" />
        <line x1="380" y1="180" x2="380" y2="200" stroke="black" />
        <line x1="430" y1="180" x2="430" y2="200" stroke="black" />

        <!-- Hijos 3ra generación -->
        <rect x="210" y="200" width="40" height="40" stroke="black" fill="white" />
        <text x="230" y="250" font-size="8" fill="black" text-anchor="middle">Pablo Onkel</text>
        <circle cx="280" cy="220" r="20" stroke="black" fill="white" />
        <text x="280" y="250" font-size="8" fill="black" text-anchor="middle">Mariane Tante</text>
        <circle cx="330" cy="220" r="20" stroke="black" fill="white" />
        <text x="330" y="250" font-size="8" fill="black" text-anchor="middle">Claudia Tante</text>
        <circle cx="380" cy="220" r="20" stroke="black" fill="white" />
        <text x="380" y="250" font-size="8" fill="black" text-anchor="middle">Cecilia Tante</text>
        <circle cx="430" cy="220" r="20" stroke="black" fill="black" />
        <text x="430" y="255" font-size="8" fill="black" text-anchor="middle">Carla Mutter</text>
        <rect x="460" y="200" width="40" height="40" stroke="black" fill="white" />
        <text x="480" y="250" font-size="8" fill="black" text-anchor="middle">Ney Vater</text>

        <!-- Conexiones -->
        <line x1="450" y1="220" x2="460" y2="220" stroke="black" />
        <line x1="455" y1="220" x2="455" y2="260" stroke="black" />
        <line x1="455" y1="260" x2="570" y2="260" stroke="black" />
        <line x1="490" y1="260" x2="490" y2="300" stroke="black" />
        <line x1="550" y1="260" x2="550" y2="300" stroke="black" />

        <!-- Hijos 4ta generación -->
        <rect x="470" y="300" width="40" height="40" stroke="black" fill="white" />
        <text x="490" y="350" font-size="8" fill="black" text-anchor="middle">Thiago Sohn</text>
        <rect x="530" y="300" width="40" height="40" stroke="black" fill="white" />
        <text x="550" y="350" font-size="8" fill="black" text-anchor="middle">Ney Sohn</text>

        <!-- Leyenda gráfica -->
        <rect x="830" y="50" width="300" height="150" class="legend-box" />
        <text x="850" y="75" class="legend-text" font-weight="bold">Legende</text>
        <circle cx="850" cy="100" r="10" stroke="black" fill="white" />
        <text x="870" y="105" class="legend-text">Frauen</text>
        <rect x="850" y="120" width="20" height="20" stroke="black" fill="white" />
        <text x="880" y="135" class="legend-text">Männer</text>
        <circle cx="850" cy="160" r="10" stroke="black" fill="black" />
        <text x="870" y="165" class="legend-text">Erkrankte Personen</text>
    </svg>

    <!-- Tabla Punnett -->
    <h2>Genotypen im Punnett-Quadrat</h2>
    <p>Genotyp des Vaters (blau) und der Mutter (rot)</p>
    <div class="parent-labels">
        <div class="parent-label" style="color: blue;">Genotyp des Vaters: R r</div>
        <div class="parent-label" style="color: red;">Genotyp der Mutter: R R</div>
    </div>
    <table class="punnett" aria-label="Punnett-Quadrat">
        <tr>
            <th></th>
            <th>R</th>
            <th>r</th>
        </tr>
        <tr>
            <th style="color: red;">R</th>
            <td class="RR">RR</td>
            <td class="Rr">Rr</td>
        </tr>
        <tr>
            <th style="color: red;">R</th>
            <td class="RR">RR</td>
            <td class="Rr">Rr</td>
        </tr>
    </table>

    <!-- Explicación debajo de la leyenda -->
    <div class="explanation">
        <strong>Erklärung:</strong><br>
        Die Krankheit ist autosomal rezessiv, weil die Eltern gesund sind, aber die Kinder krank sind. 
        Das heißt, die Eltern haben das Gen, sind aber nicht krank (sie sind Träger). 
        Männer und Frauen können krank werden, es betrifft beide gleich. 
        Die Krankheit kann von Generation zu Generation überspringen.
    </div>

</main>

<footer>
    &copy; 2025 - Projekt Genetik
</footer>

<script>
function toggleInfo() {
    const box = document.getElementById("infoBox");
    box.style.display = (box.style.display === "block") ? "none" : "block";
}
</script>
</body>
</html>
``
