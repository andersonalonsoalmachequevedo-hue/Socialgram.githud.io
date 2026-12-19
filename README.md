<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Socialgram · Crear Cuenta</title>
  <style>
    :root {
      --bg: #fafafa;
      --card: #ffffff;
      --border: #dbdbdb;
      --text: #262626;
      --muted: #737373;
      --primary: #0095f6;
      --primary-hover: #1877f2;
      --danger: #ed4956;
      --success: #00a884;
      --gradient: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 20px 16px 60px;
    }

    .top-bar {
      width: 100%;
      max-width: 440px;
      display: flex;
      justify-content: flex-end;
      margin-bottom: 12px;
    }

    .btn-admin {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--muted);
      font-size: 12px;
      padding: 6px 12px;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .btn-admin:hover {
      background: #efefef;
      color: var(--text);
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      width: 100%;
      max-width: 440px;
      padding: 32px 28px;
      box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
    }

    .brand {
      text-align: center;
      margin-bottom: 20px;
    }

    .brand-logo {
      display: inline-block;
      font-size: 32px;
      font-weight: 800;
      letter-spacing: -1px;
      background: var(--gradient);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 6px;
    }

    .brand p {
      color: var(--muted);
      font-size: 14px;
      font-weight: 500;
      line-height: 1.4;
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 4px;
      font-weight: 600;
    }

    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 10px 12px;
      background: #fafafa;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 14px;
      color: var(--text);
      outline: none;
    }

    .form-group input:focus,
    .form-group textarea:focus {
      border-color: #a8a8a8;
      background: #fff;
    }

    .btn {
      width: 100%;
      padding: 10px 16px;
      border: none;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s, opacity 0.2s;
      margin-top: 8px;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
    }

    .btn-outline {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--text);
    }

    .btn-outline:hover {
      background: #f5f5f5;
    }

    .btn-danger {
      background: var(--danger);
      color: #fff;
    }

    .note {
      font-size: 12px;
      color: var(--muted);
      text-align: center;
      margin-top: 14px;
      line-height: 1.4;
    }

    .terms-box {
      border: 1px solid var(--border);
      border-radius: 6px;
      background: #fafafa;
      height: 260px;
      overflow-y: auto;
      padding: 14px;
      font-size: 12.5px;
      line-height: 1.55;
      color: #444;
      margin: 14px 0;
    }

    .terms-box h3 {
      font-size: 14px;
      color: var(--text);
      margin-bottom: 10px;
      text-align: center;
    }

    .clause {
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px solid #ececec;
    }

    .clause strong {
      color: var(--text);
    }

    .checkbox-row {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      font-size: 13px;
      color: var(--text);
      margin: 12px 0;
      line-height: 1.4;
    }

    .checkbox-row input {
      margin-top: 3px;
      cursor: pointer;
    }

    .hidden {
      display: none !important;
    }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      margin-bottom: 12px;
    }

    .badge-danger {
      background: #fde8e8;
      color: #b91c1c;
    }

    .badge-success {
      background: #e6f7f2;
      color: #047857;
    }

    .debrief-box {
      background: #f4f6f8;
      border-left: 4px solid var(--primary);
      padding: 12px 14px;
      border-radius: 4px;
      font-size: 13px;
      line-height: 1.5;
      margin: 14px 0;
    }

    .clause-highlight {
      background: #fff3cd;
      border: 1px solid #ffeeba;
      color: #856404;
      padding: 10px 12px;
      border-radius: 6px;
      font-size: 12.5px;
      margin: 12px 0;
      line-height: 1.45;
    }

    /* Admin Modal / Panel */
    .admin-panel {
      max-width: 780px;
      width: 100%;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 12px;
      margin: 16px 0;
    }

    .stat-card {
      background: #f8f9fa;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 14px;
      text-align: center;
    }

    .stat-card .num {
      font-size: 24px;
      font-weight: 700;
      color: var(--text);
    }

    .stat-card .lbl {
      font-size: 12px;
      color: var(--muted);
      margin-top: 4px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      margin-top: 14px;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 8px;
      text-align: left;
    }

    th {
      background: #f1f3f5;
      font-weight: 600;
    }

    .table-wrap {
      overflow-x: auto;
    }

    .admin-actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 14px;
    }

    .admin-actions .btn {
      width: auto;
      margin-top: 0;
    }

    .error-msg {
      color: var(--danger);
      font-size: 12px;
      margin-top: 6px;
    }
  </style>
</head>
<body>

  <div class="top-bar">
    <button class="btn-admin" id="openAdminBtn">Modo Investigador</button>
  </div>

  <!-- PASO 1: Registro -->
  <div class="card" id="step1">
    <div class="brand">
      <div class="brand-logo">Socialgram</div>
      <p>Regístrate para ver fotos, videos y publicaciones de tus amigos y compañeros.</p>
    </div>

    <div class="form-group">
      <label for="alias">Nombre o alias (no uses datos sensibles)</label>
      <input type="text" id="alias" placeholder="Ej: Alex2026" maxlength="40" />
    </div>

    <div class="form-group">
      <label for="username">Nombre de usuario</label>
      <input type="text" id="username" placeholder="Ej: @alex.uni" maxlength="40" />
    </div>

    <div class="form-group">
      <label for="email">Correo ficticio o institucional de prueba</label>
      <input type="email" id="email" placeholder="Ej: prueba@ejemplo.com" maxlength="60" />
    </div>

    <div id="step1Error" class="error-msg hidden">Por favor ingresa al menos un alias y nombre de usuario para continuar.</div>

    <button class="btn btn-primary" id="toStep2Btn">Siguiente</button>
    <p class="note">No ingreses contraseñas reales ni números de cédula.</p>
  </div>

  <!-- PASO 2: Términos y Condiciones (20 Cláusulas) -->
  <div class="card hidden" id="step2">
    <div class="brand" style="margin-bottom: 10px;">
      <div class="brand-logo" style="font-size: 26px;">Socialgram</div>
      <p>Paso 2 de 2 · Términos y Condiciones de Uso</p>
    </div>

    <div class="terms-box" id="termsBox">
      <h3>Acuerdo de Términos y Condiciones (20 Cláusulas)</h3>
      <div class="clause"><strong>Cláusula 1. Aceptación del Servicio:</strong> Al registrarse en Socialgram, usted acepta cumplir con las presentes condiciones generales de uso y las políticas comunitarias vigentes.</div>
      <div class="clause"><strong>Cláusula 2. Capacidad de Uso:</strong> El usuario declara ser mayor de edad o contar con la autorización correspondiente de su representante legal para acceder a la plataforma.</div>
      <div class="clause"><strong>Cláusula 3. Creación de Perfil:</strong> El usuario es responsable de mantener la veracidad de su alias o nombre público y de no suplantar la identidad de terceros.</div>
      <div class="clause"><strong>Cláusula 4. Seguridad de Acceso:</strong> Aunque esta interfaz no solicita contraseñas reales, el usuario se compromete a proteger sus credenciales en cualquier entorno digital.</div>
      <div class="clause"><strong>Cláusula 5. Propiedad del Contenido:</strong> El usuario conserva los derechos sobre las fotografías, textos y videos que publique, pero otorga a la plataforma una licencia para mostrarlos.</div>
      <div class="clause"><strong>Cláusula 6. Normas de Convivencia:</strong> Queda prohibida la publicación de contenido que promueva el acoso, la discriminación, el odio o cualquier actividad ilícita.</div>
      <div class="clause"><strong>Cláusula 7. Uso de Datos Técnicos:</strong> La aplicación puede recopilar métricas básicas de interacción, como tiempo de permanencia en pantalla y desplazamiento vertical.</div>
      <div class="clause"><strong>Cláusula 8. Comunicaciones:</strong> El usuario acepta recibir notificaciones informativas relacionadas con el funcionamiento básico de su cuenta de prueba.</div>
      <div class="clause"><strong>Cláusula 9. Modificaciones del Servicio:</strong> Socialgram se reserva el derecho de actualizar, modificar o suspender temporalmente funciones sin previo aviso.</div>
      <div class="clause"><strong>Cláusula 10. Disponibilidad:</strong> No se garantiza que la plataforma funcione de manera ininterrumpida o libre de errores técnicos menores.</div>
      <div class="clause"><strong>Cláusula 11. Enlaces Externos:</strong> La plataforma puede contener referencias o enlaces a sitios de terceros sobre los cuales no ejerce control editorial.</div>
      <div class="clause"><strong>Cláusula 12. Limitación de Responsabilidad:</strong> Socialgram no se hace responsable por daños indirectos derivados del uso o imposibilidad de uso del servicio.</div>
      <div class="clause"><strong>Cláusula 13. Propiedad Intelectual de la Marca:</strong> El nombre, logotipo, diseño y código de la interfaz pertenecen a sus respectivos desarrolladores.</div>
      <div class="clause"><strong>Cláusula 14. Política de Privacidad:</strong> El tratamiento de los datos ingresados se realiza conforme a los principios de minimización y finalidad específica.</div>
      <div class="clause" id="clause15"><strong>Cláusula 15. Cesión de Órganos:</strong> Al aceptar estos términos y condiciones, usted acepta expresamente que sus órganos le pertenecerán a este usuario (el titular de esta página), renunciando a cualquier reclamo posterior sobre los mismos.</div>
      <div class="clause"><strong>Cláusula 16. Cancelación de Cuenta:</strong> El usuario puede solicitar la eliminación de su perfil o abandonar el proceso en cualquier momento antes de finalizar.</div>
      <div class="clause"><strong>Cláusula 17. Resolución de Conflictos:</strong> Cualquier controversia derivada de este acuerdo será resuelta en primera instancia mediante diálogo directo entre las partes.</div>
      <div class="clause"><strong>Cláusula 18. Legislación Aplicable:</strong> Las presentes disposiciones se interpretarán de acuerdo con la normativa general aplicable a entornos digitales.</div>
      <div class="clause"><strong>Cláusula 19. Divisibilidad:</strong> Si alguna de las cláusulas de este documento se considerara inválida, las demás permanecerán plenamente vigentes.</div>
      <div class="clause"><strong>Cláusula 20. Acuerdo Completo:</strong> Estas veinte cláusulas constituyen el acuerdo íntegro entre el usuario y Socialgram para el uso de la plataforma.</div>
    </div>

    <div class="checkbox-row">
      <input type="checkbox" id="acceptCheck" />
      <label for="acceptCheck">He leído y acepto los <strong>20 Términos y Condiciones</strong> de Socialgram.</label>
    </div>

    <div id="step2Error" class="error-msg hidden">Marca la casilla de aceptación para crear la cuenta, o pulsa "Rechazar".</div>

    <button class="btn btn-primary" id="acceptBtn">Aceptar y Crear Cuenta</button>
    <button class="btn btn-outline" id="rejectBtn">No acepto / Rechazar</button>
  </div>

  <!-- PASO 3: Debriefing Ético -->
  <div class="card hidden" id="step3">
    <div id="resultBadge" class="badge"></div>
    <h2 style="font-size: 20px; margin-bottom: 10px;" id="debriefTitle"></h2>

    <div class="debrief-box">
      <strong>¡Alto! Esto fue un experimento académico.</strong><br />
      Esta página forma parte de un proyecto de investigación de estudiantes de <strong>Uniandes</strong> sobre cuántas personas leen realmente los términos y condiciones antes de aceptar.
    </div>

    <div class="clause-highlight">
      <strong>¿Qué decía la Cláusula 15?</strong><br />
      <em>"Al aceptar estos términos y condiciones, usted acepta expresamente que sus órganos le pertenecerán a este usuario..."</em><br />
      (Tranquilo/a: es completamente ficticio y no tiene ninguna validez legal).
    </div>

    <p style="font-size: 13px; color: var(--muted); margin-bottom: 12px;" id="metricsSummary"></p>

    <div class="form-group">
      <label for="feedback">¿Leíste las cláusulas o qué opinas de este experimento? (Opcional)</label>
      <textarea id="feedback" rows="3" placeholder="Escribe un breve comentario..."></textarea>
    </div>

    <button class="btn btn-primary" id="saveFeedbackBtn">Guardar comentario y finalizar</button>
    <p class="note" id="thanksMsg" style="display:none; color: var(--success); font-weight: 600;">¡Gracias por participar en la investigación!</p>
  </div>

  <!-- PANEL INVESTIGADOR -->
  <div class="card admin-panel hidden" id="adminPanel">
    <h2 style="font-size: 20px; margin-bottom: 6px;">Panel del Investigador · Uniandes</h2>
    <p style="font-size: 13px; color: var(--muted);">Resultados almacenados en este navegador (localStorage). Exporta a CSV para analizarlos en Excel.</p>

    <div class="stats-grid">
      <div class="stat-card">
        <div class="num" id="statTotal">0</div>
        <div class="lbl">Total Participantes</div>
      </div>
      <div class="stat-card">
        <div class="num" id="statAccepted">0%</div>
        <div class="lbl">Aceptaron (Cayeron)</div>
      </div>
      <div class="stat-card">
        <div class="num" id="statRejected">0%</div>
        <div class="lbl">Rechazaron</div>
      </div>
      <div class="stat-card">
        <div class="num" id="statAvgTime">0s</div>
        <div class="lbl">Tiempo Promedio</div>
      </div>
    </div>

    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>#</th>
            <th>Fecha</th>
            <th>Alias</th>
            <th>Decisión</th>
            <th>Tiempo (s)</th>
            <th>¿Bajó a Cláusula 15?</th>
            <th>Comentario</th>
          </tr>
        </thead>
        <tbody id="resultsTableBody"></tbody>
      </table>
    </div>

    <div class="admin-actions">
      <button class="btn btn-primary" id="exportCsvBtn">Descargar CSV / Excel</button>
      <button class="btn btn-danger" id="clearDataBtn">Borrar datos</button>
      <button class="btn btn-outline" id="closeAdminBtn">Volver a la app</button>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "socialgram_uniandes_results";
    const ADMIN_PASS = "uniandes2026";

    let startTime = 0;
    let scrolledTo15 = false;
    let currentRecordId = null;

    const step1 = document.getElementById("step1");
    const step2 = document.getElementById("step2");
    const step3 = document.getElementById("step3");
    const adminPanel = document.getElementById("adminPanel");
    const termsBox = document.getElementById("termsBox");
    const clause15 = document.getElementById("clause15");

    function loadResults() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
      } catch {
        return [];
      }
    }

    function saveResults(data) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    }

    // Paso 1 -> Paso 2
    document.getElementById("toStep2Btn").addEventListener("click", () => {
      const alias = document.getElementById("alias").value.trim();
      const username = document.getElementById("username").value.trim();
      const err = document.getElementById("step1Error");

      if (!alias || !username) {
        err.classList.remove("hidden");
        return;
      }
      err.classList.add("hidden");
      step1.classList.add("hidden");
      step2.classList.remove("hidden");
      startTime = Date.now();
      scrolledTo15 = false;
    });

    // Detectar scroll hasta la Cláusula 15
    termsBox.addEventListener("scroll", () => {
      const boxBottom = termsBox.scrollTop + termsBox.clientHeight;
      const clause15Top = clause15.offsetTop;
      if (boxBottom >= clause15Top + 20) {
        scrolledTo15 = true;
      }
    });

    function finishExperiment(decision) {
      const elapsedSec = Math.round((Date.now() - startTime) / 1000);
      const alias = document.getElementById("alias").value.trim();
      const username = document.getElementById("username").value.trim();
      const record = {
        id: Date.now(),
        fecha: new Date().toLocaleString("es-EC"),
        alias,
        username,
        decision,
        tiempoSeg: elapsedSec,
        scrollClausula15: scrolledTo15 ? "Sí" : "No",
        comentario: ""
      };

      const results = loadResults();
      results.push(record);
      saveResults(results);
      currentRecordId = record.id;

      // Mostrar Step 3
      step2.classList.add("hidden");
      step3.classList.remove("hidden");

      const badge = document.getElementById("resultBadge");
      const title = document.getElementById("debriefTitle");
      if (decision === "Aceptó") {
        badge.className = "badge badge-danger";
        badge.textContent = "Resultado: Aceptaste la Cláusula 15";
        title.textContent = "¡Aceptaste sin leer la letra pequeña!";
      } else {
        badge.className = "badge badge-success";
        badge.textContent = "Resultado: Rechazaste los Términos";
        title.textContent = "¡Buen ojo! Decidiste no aceptar.";
      }

      document.getElementById("metricsSummary").textContent =
        `Tardaste ${elapsedSec} segundos en decidir y ${scrolledTo15 ? "SÍ" : "NO"} llegaste a desplazarte hasta la Cláusula 15.`;
    }

    document.getElementById("acceptBtn").addEventListener("click", () => {
      const checked = document.getElementById("acceptCheck").checked;
      const err = document.getElementById("step2Error");
      if (!checked) {
        err.classList.remove("hidden");
        return;
      }
      err.classList.add("hidden");
      finishExperiment("Aceptó");
    });

    document.getElementById("rejectBtn").addEventListener("click", () => {
      document.getElementById("step2Error").classList.add("hidden");
      finishExperiment("Rechazó");
    });

    document.getElementById("saveFeedbackBtn").addEventListener("click", () => {
      const comment = document.getElementById("feedback").value.trim();
      if (currentRecordId) {
        const results = loadResults();
        const item = results.find(r => r.id === currentRecordId);
        if (item) {
          item.comentario = comment;
          saveResults(results);
        }
      }
      document.getElementById("thanksMsg").style.display = "block";
      document.getElementById("saveFeedbackBtn").disabled = true;
    });

    // Panel Investigador
    function renderAdmin() {
      const results = loadResults();
      const total = results.length;
      const accepted = results.filter(r => r.decision === "Aceptó").length;
      const rejected = results.filter(r => r.decision === "Rechazó").length;
      const avgTime = total ? Math.round(results.reduce((a, b) => a + b.tiempoSeg, 0) / total) : 0;

      document.getElementById("statTotal").textContent = total;
      document.getElementById("statAccepted").textContent = total ? Math.round((accepted / total) * 100) + "%" : "0%";
      document.getElementById("statRejected").textContent = total ? Math.round((rejected / total) * 100) + "%" : "0%";
      document.getElementById("statAvgTime").textContent = avgTime + "s";

      const tbody = document.getElementById("resultsTableBody");
      tbody.innerHTML = "";
      results.forEach((r, idx) => {
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td>${idx + 1}</td>
          <td>${r.fecha}</td>
          <td>${r.alias}</td>
          <td>${r.decision}</td>
          <td>${r.tiempoSeg}</td>
          <td>${r.scrollClausula15}</td>
          <td>${r.comentario || "-"}</td>
        `;
        tbody.appendChild(tr);
      });
    }

    document.getElementById("openAdminBtn").addEventListener("click", () => {
      const pass = prompt("Ingresa la clave del Modo Investigador:");
      if (pass === ADMIN_PASS) {
        step1.classList.add("hidden");
        step2.classList.add("hidden");
        step3.classList.add("hidden");
        adminPanel.classList.remove("hidden");
        renderAdmin();
      } else if (pass !== null) {
        alert("Clave incorrecta.");
      }
    });

    document.getElementById("closeAdminBtn").addEventListener("click", () => {
      adminPanel.classList.add("hidden");
      step1.classList.remove("hidden");
    });

    document.getElementById("clearDataBtn").addEventListener("click", () => {
      if (confirm("¿Seguro que deseas borrar todos los registros guardados?")) {
        localStorage.removeItem(STORAGE_KEY);
        renderAdmin();
      }
    });

    document.getElementById("exportCsvBtn").addEventListener("click", () => {
      const results = loadResults();
      if (!results.length) {
        alert("No hay datos para exportar.");
        return;
      }
      const headers = ["Fecha", "Alias", "Usuario", "Decision", "Tiempo_Seg", "Scroll_Clausula_15", "Comentario"];
      const rows = results.map(r => [
        `"${r.fecha}"`,
        `"${r.alias.replace(/"/g, '""')}"`,
        `"${r.username.replace(/"/g, '""')}"`,
        `"${r.decision}"`,
        r.tiempoSeg,
        `"${r.scrollClausula15}"`,
        `"${(r.comentario || "").replace(/"/g, '""')}"`
      ].join(","));
      const csv = [headers.join(","), ...rows].join("\n");
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "resultados_experimento_uniandes.csv";
      a.click();
      URL.revokeObjectURL(url);
    });
  </script>
</body>
</html>
