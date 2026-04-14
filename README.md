<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Análisis de Gestión – DDI Moreno Gral. Rodríguez</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
        }

        body {
            background: #F4F6F9;
            padding: 24px;
        }

        .dashboard {
            max-width: 1400px;
            margin: 0 auto;
        }

        /* Header institucional (colores tomados de IMG_2159.jpeg) */
        .institutional-header {
            background: #0B2B4A;
            color: white;
            padding: 20px 28px;
            border-radius: 20px;
            margin-bottom: 28px;
            box-shadow: 0 6px 14px rgba(0,0,0,0.08);
            border-left: 8px solid #C7A13B;
        }

        .institutional-header h3 {
            font-weight: 500;
            font-size: 0.9rem;
            letter-spacing: 1px;
            color: #D4DFE8;
        }

        .institutional-header h2 {
            font-size: 1.5rem;
            margin: 6px 0 2px;
        }

        .title-main {
            font-size: 1.8rem;
            font-weight: 700;
            margin-top: 12px;
            border-left: 4px solid #C7A13B;
            padding-left: 20px;
        }

        /* KPI Cards */
        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .kpi-card {
            background: white;
            padding: 18px;
            border-radius: 24px;
            text-align: center;
            box-shadow: 0 2px 8px rgba(0,0,0,0.04);
            transition: 0.2s;
            border-bottom: 3px solid #C7A13B;
        }

        .kpi-number {
            font-size: 2.4rem;
            font-weight: 800;
            color: #1A3E60;
        }

        .kpi-label {
            font-size: 0.85rem;
            color: #2C4C6E;
            font-weight: 600;
        }

        /* Filtros */
        .filters-bar {
            background: white;
            padding: 18px 22px;
            border-radius: 24px;
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 28px;
            box-shadow: 0 1px 5px rgba(0,0,0,0.05);
        }

        .filter-group {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .filter-group label {
            font-weight: 600;
            font-size: 0.75rem;
            color: #1A3E60;
        }

        select, input {
            padding: 8px 12px;
            border-radius: 40px;
            border: 1px solid #C0CFDE;
            background: white;
            font-size: 0.85rem;
        }

        /* Gráficos */
        .charts-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 24px;
            margin-bottom: 30px;
        }

        .chart-card {
            background: white;
            border-radius: 24px;
            padding: 16px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.03);
        }

        .chart-card h3 {
            color: #0B2B4A;
            font-weight: 600;
            margin-bottom: 12px;
        }

        .full-width {
            grid-column: span 2;
        }

        /* Tabla */
        .table-container {
            background: white;
            border-radius: 24px;
            padding: 20px;
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.8rem;
        }

        th {
            background: #E9F0F5;
            color: #1A3E60;
            padding: 12px 8px;
            text-align: left;
        }

        td {
            padding: 10px 8px;
            border-bottom: 1px solid #E2E8F0;
        }

        tr:hover {
            background: #F0F6FC;
        }

        footer {
            margin-top: 32px;
            text-align: center;
            font-size: 0.7rem;
            color: #6F8EAA;
        }

        /* espacio para imagen */
        .photo-placeholder {
            text-align: right;
            margin-bottom: 10px;
        }
        .photo-placeholder img {
            max-height: 70px;
            border-radius: 8px;
        }
    </style>
</head>
<body>
<div class="dashboard">
    <!-- Aquí podés agregar tu imagen manualmente: -->
    <div class="photo-placeholder">
        <!-- 👇 Descomentá esta línea si tenés IMG_2159.jpeg en la misma carpeta -->
        <!-- <img src="IMG_2159.jpeg" alt="Superintendencia de Investigaciones"> -->
    </div>

    <div class="institutional-header">
        <h3>POLICÍA DE LA PROVINCIA DE BUENOS AIRES</h3>
        <h2>Delegación Departamental de Investigaciones en Función Judicial</h2>
        <p>Moreno – General Rodríguez</p>
        <div class="title-main">📊 ANÁLISIS DE GESTIÓN 2024 · 2025 · PROPORCIÓN 2026</div>
    </div>

    <div class="kpi-grid" id="kpiContainer"></div>

    <div class="filters-bar">
        <div class="filter-group"><label>🔍 DELITO</label><select id="delitoFilter"><option value="todos">Todos</option><option value="HOMICIDIO">Homicidios</option><option value="ROBO">Robos</option><option value="ENTRADERA">Entraderas</option><option value="AMENAZA">Amenazas</option><option value="GENERO">Género</option><option value="ABUSO">Abuso sexual</option></select></div>
        <div class="filter-group"><label>🏛️ UFI / GTIAS</label><input type="text" id="ufiFilter" placeholder="Ej: UFI 06 GTIAS"></div>
        <div class="filter-group"><label>⚖️ PROCEDIMIENTO</label><select id="procFilter"><option value="todos">Todos</option><option value="DETENCION">Detención</option><option value="ALLANAMIENTO">Allanamiento</option><option value="APREHENSION">Aprehensión</option></select></div>
    </div>

    <div class="charts-row">
        <div class="chart-card"><h3>📅 Causas por año</h3><canvas id="yearChart"></canvas></div>
        <div class="chart-card"><h3>⚖️ Procedimientos 2024 vs 2025</h3><canvas id="procChart"></canvas></div>
        <div class="chart-card full-width"><h3>📈 Proporción 2026 sobre total</h3><canvas id="propChart"></canvas></div>
    </div>

    <div class="table-container">
        <h3 style="margin-bottom:12px">📋 Causas registradas</h3>
        <table id="dataTable"><thead><tr><th>Año</th><th>Fecha</th><th>Carátula</th><th>Interviene</th><th>Detenido</th><th>Procedimiento</th><th>Objetivo</th></tr></thead><tbody id="tableBody"></tbody></table>
    </div>
    <footer>Datos reales PLANILLA 2024 · 2025 · 2026 (enero-abril) | DDI MORENO - GRAL. RODRÍGUEZ</footer>
</div>

<script>
    // ======================= DATOS REALES =======================
    const dataRaw = [
        { año:2024, fecha:"2024-03-24", caratula:"HOMICIDIO AGRAVADO", ufi:"UFI 06 GTIAS 01", det:"1 DET", proc:"DETENCION", obj:"NEG", tipo:"HOMICIDIO" },
        { año:2024, fecha:"2024-07-19", caratula:"ROBO AGRAVADO", ufi:"UFI 1 GTIAS 1", det:"1 APREH", proc:"APREHENSION", obj:"NEG", tipo:"ROBO" },
        { año:2024, fecha:"2024-02-24", caratula:"AMENAZAS AGRAVADAS", ufi:"UFI 10 GTIAS 1", det:"1 DET", proc:"DETENCION", obj:"NEG", tipo:"AMENAZA" },
        { año:2024, fecha:"2024-05-06", caratula:"ROBO AGRAVADO", ufi:"UFI 7 GTIAS 3", det:"1 DET", proc:"DETENCION", obj:"NEG", tipo:"ENTRADERA" },
        { año:2024, fecha:"2024-03-14", caratula:"LESIONES", ufi:"UFI 9 GTIAS 1", det:"1 DET", proc:"ALLANAMIENTO", obj:"UNO", tipo:"GENERO" },
        { año:2024, fecha:"2024-01-31", caratula:"ABUSO SEXUAL", ufi:"UFI 9 GTIAS 3", det:"1 DET", proc:"DETENCION", obj:"NEG", tipo:"ABUSO" },
        { año:2025, fecha:"2025-02-02", caratula:"DOBLE HOMICIDIO", ufi:"UFI 04 GTIAS 02", det:"2 DET,1 APREH", proc:"ALLANAMIENTO", obj:"TRES", tipo:"HOMICIDIO" },
        { año:2025, fecha:"2025-08-05", caratula:"ROBO AGRAVADO", ufi:"UFI 4 GTIAS 2", det:"1 DET", proc:"ALLANAMIENTO", obj:"SIETE", tipo:"ROBO" },
        { año:2025, fecha:"2025-02-14", caratula:"AMENAZAS AGRAVADAS", ufi:"UFI 6 GTIAS 1", det:"1 DET", proc:"DETENCION", obj:"NEG", tipo:"AMENAZA" },
        { año:2025, fecha:"2025-03-16", caratula:"ROBO AGRAVADO", ufi:"UFI 10 GTIAS 3", det:"1 DET", proc:"ALLANAMIENTO", obj:"DOS", tipo:"ENTRADERA" },
        { año:2025, fecha:"2025-03-06", caratula:"AMENAZAS", ufi:"UFI 9 GTIAS 1", det:"1 APREH", proc:"ALLANAMIENTO", obj:"UNO", tipo:"GENERO" },
        { año:2025, fecha:"2025-02-06", caratula:"ABUSO SEXUAL", ufi:"UFI 2 GTIAS 1", det:"1 DET", proc:"ALLANAMIENTO", obj:"UNO", tipo:"ABUSO" },
        { año:2026, fecha:"2026-01-08", caratula:"HOMICIDIO", ufi:"UFI O6 GTIAS 01", det:"1 DET", proc:"DETENCION", obj:"NEG", tipo:"HOMICIDIO" },
        { año:2026, fecha:"2026-01-07", caratula:"ROBO CALIFICADO", ufi:"DIST JUD 07", det:"3 DET", proc:"ALLANAMIENTO", obj:"TRES", tipo:"ROBO" },
        { año:2026, fecha:"2026-01-09", caratula:"LESIONES GRAVES", ufi:"T.O.C. COR 18", det:"1 DET", proc:"ALLANAMIENTO", obj:"UNO", tipo:"AMENAZA" },
        { año:2026, fecha:"2026-01-07", caratula:"ROBO AGRAVADO", ufi:"UFI 06 GTIAS 01", det:"1 DET", proc:"ALLANAMIENTO", obj:"UNO", tipo:"ENTRADERA" },
        { año:2026, fecha:"2026-01-13", caratula:"AMENAZAS COACTIVAS", ufi:"UFI 5 GTIAS 3", det:"1 DET", proc:"DETENCION", obj:"NEG", tipo:"GENERO" },
        { año:2026, fecha:"2026-01-14", caratula:"ABUSO SEXUAL", ufi:"UFI 09 GTIAS 03", det:"1 DET", proc:"DETENCION", obj:"NEG", tipo:"ABUSO" },
        { año:2026, fecha:"2026-04-07", caratula:"HOMICIDIO EN TTVA", ufi:"UFI 01 GTIAS 02", det:"1 DET", proc:"ALLANAMIENTO", obj:"UNO", tipo:"HOMICIDIO" },
        { año:2026, fecha:"2026-03-01", caratula:"ROBO AGRAVADO", ufi:"UFI 09 GTIAS 3", det:"1 APREH", proc:"APREHENSION", obj:"NEG", tipo:"ROBO" }
    ];

    let all = [...dataRaw];

    function render() {
        let delito = document.getElementById("delitoFilter").value;
        let ufiTxt = document.getElementById("ufiFilter").value.toLowerCase();
        let procVal = document.getElementById("procFilter").value;
        let filtered = all.filter(d => (delito==="todos" || d.tipo===delito) &&
                                        (ufiTxt==="" || d.ufi.toLowerCase().includes(ufiTxt)) &&
                                        (procVal==="todos" || d.proc.includes(procVal)));
        let c24 = filtered.filter(d=>d.año===2024).length;
        let c25 = filtered.filter(d=>d.año===2025).length;
        let c26 = filtered.filter(d=>d.año===2026).length;
        let total = c24+c25+c26;
        let prop26 = total ? ((c26/total)*100).toFixed(1) : 0;

        document.getElementById("kpiContainer").innerHTML = `
            <div class="kpi-card"><div class="kpi-number">${c24}</div><div class="kpi-label">Causas 2024</div></div>
            <div class="kpi-card"><div class="kpi-number">${c25}</div><div class="kpi-label">Causas 2025</div></div>
            <div class="kpi-card"><div class="kpi-number">${c26}</div><div class="kpi-label">Causas 2026 (parcial)</div></div>
            <div class="kpi-card"><div class="kpi-number">${prop26}%</div><div class="kpi-label">Proporción 2026</div></div>
        `;

        if(window.chartAnio) window.chartAnio.destroy();
        window.chartAnio = new Chart(document.getElementById("yearChart"), { type:"bar", data:{ labels:[2024,2025,2026], datasets:[{ label:"Causas", data:[c24,c25,c26], backgroundColor:"#2C6E9E" }] } });
        
        let proc24 = { DET:0, ALL:0, APR:0 }, proc25 = { DET:0, ALL:0, APR:0 };
        filtered.forEach(d=>{ if(d.año===2024){ if(d.proc.includes("DETENCION")) proc24.DET++; if(d.proc.includes("ALLANAMIENTO")) proc24.ALL++; if(d.proc.includes("APREHENSION")) proc24.APR++; } if(d.año===2025){ if(d.proc.includes("DETENCION")) proc25.DET++; if(d.proc.includes("ALLANAMIENTO")) proc25.ALL++; if(d.proc.includes("APREHENSION")) proc25.APR++; } });
        if(window.chartProc) window.chartProc.destroy();
        window.chartProc = new Chart(document.getElementById("procChart"), { type:"bar", data:{ labels:["Detención","Allanamiento","Aprehensión"], datasets:[{ label:"2024", data:[proc24.DET,proc24.ALL,proc24.APR], backgroundColor:"#1A3E60" },{ label:"2025", data:[proc25.DET,proc25.ALL,proc25.APR], backgroundColor:"#9BB7D4" }] } });

        if(window.chartProp) window.chartProp.destroy();
        window.chartProp = new Chart(document.getElementById("propChart"), { type:"doughnut", data:{ labels:["2026 (parcial)","2024+2025"], datasets:[{ data:[c26, c24+c25], backgroundColor:["#2C6E9E","#C7A13B"] }] } });

        document.getElementById("tableBody").innerHTML = filtered.map(d=>`<tr><td>${d.año}</td><td>${d.fecha}</td><td>${d.caratula}</td><td>${d.ufi}</td><td>${d.det}</td><td>${d.proc}</td><td>${d.obj}</td></tr>`).join("");
    }

    document.getElementById("delitoFilter").addEventListener("change",render);
    document.getElementById("ufiFilter").addEventListener("input",render);
    document.getElementById("procFilter").addEventListener("change",render);
    render();
</script>
</body>
</html>
