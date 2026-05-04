<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- SEO -->
  <title>¿Qué Tipo de Gamer Eres? | Test de Arquetipo 2025</title>
  <meta name="description" content="Descubre tu arquetipo gamer en 5 preguntas. ¿Eres Estratega, Cazador, Explorador o Líder? Test viral gratuito." />
  <meta name="keywords" content="test gamer, arquetipo gamer, quiz gaming, tipo de jugador" />

  <!-- Open Graph (para compartir en redes) -->
  <meta property="og:title" content="¿Qué tipo de Gamer eres realmente?" />
  <meta property="og:description" content="5 preguntas. Sin filtros. Tu arquetipo real al descubierto." />
  <meta property="og:type" content="website" />

  <!-- ==========================================
       REEMPLAZÁ ESTO CON TU ID DE ADSENSE
       <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
  =========================================== -->

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet" />

  <style>
    /* ── TOKENS ── */
    :root {
      --bg:       #0a0a0f;
      --surface:  #111118;
      --border:   #1e1e2e;
      --amber:    #f5a623;
      --amber-dim:#7a5212;
      --red:      #e63946;
      --text:     #e8e8f0;
      --muted:    #5a5a7a;
      --radius:   6px;
      --font-head: 'Bebas Neue', sans-serif;
      --font-body: 'DM Sans', sans-serif;
    }

    /* ── RESET ── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: var(--font-body);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    /* ── FONDO ANIMADO ── */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background:
        radial-gradient(ellipse 60% 40% at 20% 10%, #1a0a3020 0%, transparent 70%),
        radial-gradient(ellipse 50% 50% at 80% 90%, #2a100028 0%, transparent 70%);
      pointer-events: none;
      z-index: 0;
    }

    /* ── LAYOUT ── */
    #app {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 680px;
      padding: 24px 16px 80px;
    }

    /* ── AD SLOT (top) ── */
    .ad-slot {
      width: 100%;
      min-height: 90px;
      background: var(--surface);
      border: 1px dashed var(--border);
      border-radius: var(--radius);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--muted);
      font-size: 11px;
      letter-spacing: 1px;
      text-transform: uppercase;
      margin-bottom: 32px;
    }

    /* ── PANTALLA ── */
    .screen { display: none; animation: fadeUp 0.4s ease both; }
    .screen.active { display: block; }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(16px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ── PANTALLA: INICIO ── */
    .hero-tag {
      display: inline-block;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--amber);
      border: 1px solid var(--amber-dim);
      border-radius: 99px;
      padding: 4px 14px;
      margin-bottom: 20px;
    }

    h1 {
      font-family: var(--font-head);
      font-size: clamp(2.6rem, 8vw, 4.2rem);
      line-height: 1.0;
      letter-spacing: 1px;
      margin-bottom: 16px;
    }

    h1 span { color: var(--amber); }

    .hero-sub {
      color: var(--muted);
      font-size: 1rem;
      line-height: 1.6;
      max-width: 480px;
      margin-bottom: 36px;
    }

    .hero-stats {
      display: flex;
      gap: 28px;
      margin-bottom: 36px;
      flex-wrap: wrap;
    }

    .stat {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .stat-num {
      font-family: var(--font-head);
      font-size: 1.8rem;
      color: var(--amber);
      letter-spacing: 1px;
    }

    .stat-label {
      font-size: 11px;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    /* ── BOTONES ── */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--amber);
      color: #0a0a0f;
      font-family: var(--font-body);
      font-weight: 700;
      font-size: 1rem;
      padding: 14px 32px;
      border: none;
      border-radius: var(--radius);
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s;
      text-decoration: none;
    }

    .btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 24px #f5a62340;
    }

    .btn:active { transform: translateY(0); }

    .btn-outline {
      background: transparent;
      color: var(--amber);
      border: 1px solid var(--amber-dim);
    }

    .btn-outline:hover { background: #f5a62310; box-shadow: none; }

    /* ── PANTALLA: QUIZ ── */
    .quiz-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 28px;
    }

    .quiz-counter {
      font-family: var(--font-head);
      font-size: 1.1rem;
      color: var(--muted);
      letter-spacing: 2px;
    }

    .quiz-counter span { color: var(--amber); }

    /* Barra de progreso */
    .progress-bar {
      width: 100%;
      height: 3px;
      background: var(--border);
      border-radius: 99px;
      margin-bottom: 36px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      background: var(--amber);
      border-radius: 99px;
      transition: width 0.4s ease;
    }

    .question-text {
      font-family: var(--font-head);
      font-size: clamp(1.4rem, 4vw, 2rem);
      line-height: 1.2;
      margin-bottom: 28px;
      letter-spacing: 0.5px;
    }

    /* Opciones */
    .options-grid {
      display: grid;
      gap: 12px;
    }

    .option-btn {
      display: flex;
      align-items: flex-start;
      gap: 14px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px 18px;
      cursor: pointer;
      text-align: left;
      transition: border-color 0.15s, background 0.15s, transform 0.1s;
      color: var(--text);
      font-family: var(--font-body);
      font-size: 0.95rem;
      line-height: 1.5;
    }

    .option-btn:hover {
      border-color: var(--amber-dim);
      background: #f5a62308;
      transform: translateX(4px);
    }

    .option-btn.selected {
      border-color: var(--amber);
      background: #f5a62314;
    }

    .option-btn.selected .opt-letter {
      background: var(--amber);
      color: #0a0a0f;
    }

    .opt-letter {
      flex-shrink: 0;
      width: 28px;
      height: 28px;
      border-radius: 4px;
      background: var(--border);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 0.8rem;
      transition: background 0.15s, color 0.15s;
      margin-top: 1px;
    }

    .next-row {
      display: flex;
      justify-content: flex-end;
      margin-top: 28px;
    }

    /* ── PANTALLA: PROCESANDO ── */
    #screen-loading {
      text-align: center;
      padding: 60px 0;
    }

    .loader-ring {
      width: 64px;
      height: 64px;
      border: 3px solid var(--border);
      border-top-color: var(--amber);
      border-radius: 50%;
      animation: spin 0.8s linear infinite;
      margin: 0 auto 24px;
    }

    @keyframes spin { to { transform: rotate(360deg); } }

    .loader-label {
      font-family: var(--font-head);
      font-size: 1.4rem;
      color: var(--muted);
      letter-spacing: 2px;
    }

    .loader-sub {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 8px;
    }

    /* ── PANTALLA: RESULTADO ── */
    .result-tag {
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 8px;
    }

    .result-archetype {
      font-family: var(--font-head);
      font-size: clamp(3rem, 10vw, 5.5rem);
      line-height: 1.0;
      letter-spacing: 1px;
      margin-bottom: 4px;
    }

    .result-subtitle {
      font-size: 1rem;
      color: var(--muted);
      margin-bottom: 28px;
      line-height: 1.5;
    }

    /* Tarjeta de resultado */
    .result-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 24px;
      margin-bottom: 24px;
      position: relative;
      overflow: hidden;
    }

    .result-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--amber), transparent);
    }

    .result-desc {
      font-size: 0.95rem;
      line-height: 1.7;
      color: #c8c8d8;
      margin-bottom: 24px;
    }

    /* Barras de stats */
    .stats-title {
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 14px;
    }

    .stat-bar-row {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 10px;
    }

    .stat-bar-label {
      font-size: 0.8rem;
      font-weight: 500;
      color: var(--text);
      width: 80px;
      flex-shrink: 0;
    }

    .stat-bar-track {
      flex: 1;
      height: 6px;
      background: var(--border);
      border-radius: 99px;
      overflow: hidden;
    }

    .stat-bar-fill {
      height: 100%;
      border-radius: 99px;
      background: var(--amber);
      width: 0%;
      transition: width 0.8s ease;
    }

    .stat-bar-val {
      font-family: var(--font-head);
      font-size: 0.95rem;
      color: var(--amber);
      width: 30px;
      text-align: right;
      flex-shrink: 0;
    }

    /* Acciones */
    .result-actions {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 32px;
    }

    /* Ad slot bottom */
    .ad-slot-result {
      width: 100%;
      min-height: 250px;
      background: var(--surface);
      border: 1px dashed var(--border);
      border-radius: var(--radius);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--muted);
      font-size: 11px;
      letter-spacing: 1px;
      text-transform: uppercase;
      margin-bottom: 24px;
    }

    .retry-row {
      text-align: center;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .retry-row button {
      background: none;
      border: none;
      color: var(--amber);
      cursor: pointer;
      font-size: inherit;
      font-family: inherit;
      text-decoration: underline;
      padding: 0;
    }

    /* ── SEPARADOR ── */
    hr {
      border: none;
      border-top: 1px solid var(--border);
      margin: 28px 0;
    }

    /* ── FOOTER ── */
    footer {
      text-align: center;
      font-size: 0.75rem;
      color: var(--muted);
      margin-top: 8px;
    }

    /* ── RESPONSIVE ── */
    @media (max-width: 420px) {
      .hero-stats { gap: 16px; }
      .result-actions { flex-direction: column; }
      .result-actions .btn { justify-content: center; }
    }
  </style>
</head>

<body>
<div id="app">

  <!-- ══════════════════════════════════════
       AD SLOT — BANNER SUPERIOR (728x90 / 320x50)
       Reemplazá el div por tu código de AdSense
  ══════════════════════════════════════ -->
  <div class="ad-slot">[ Espacio publicitario — Banner superior ]</div>

  <!-- ══════════ PANTALLA 1: INICIO ══════════ -->
  <div class="screen active" id="screen-home">
    <div class="hero-tag">⚔ Test Gamer 2025</div>
    <h1>¿Qué tipo de<br><span>GAMER</span><br>eres realmente?</h1>
    <p class="hero-sub">
      5 preguntas. Sin filtros. Tu arquetipo al descubierto.<br>
      Descubrí si sos un Estratega frío, un Cazador imparable,
      un Explorador curioso o el Líder que todos necesitan.
    </p>

    <div class="hero-stats">
      <div class="stat">
        <span class="stat-num">4</span>
        <span class="stat-label">Arquetipos</span>
      </div>
      <div class="stat">
        <span class="stat-num">5</span>
        <span class="stat-label">Preguntas</span>
      </div>
      <div class="stat">
        <span class="stat-num">~2min</span>
        <span class="stat-label">Duración</span>
      </div>
    </div>

    <button class="btn" onclick="startQuiz()">
      ▶ COMENZAR TEST
    </button>
  </div>

  <!-- ══════════ PANTALLA 2: QUIZ ══════════ -->
  <div class="screen" id="screen-quiz">
    <div class="quiz-header">
      <span class="quiz-counter">PREGUNTA <span id="q-num">1</span>/5</span>
    </div>

    <div class="progress-bar">
      <div class="progress-fill" id="progress-fill" style="width: 0%"></div>
    </div>

    <p class="question-text" id="q-text"></p>

    <div class="options-grid" id="options-grid"></div>

    <div class="next-row">
      <button class="btn" id="next-btn" onclick="nextQuestion()" style="display:none">
        SIGUIENTE →
      </button>
    </div>
  </div>

  <!-- ══════════ PANTALLA 3: PROCESANDO ══════════ -->
  <div class="screen" id="screen-loading">
    <div class="loader-ring"></div>
    <p class="loader-label">ANALIZANDO PERFIL</p>
    <p class="loader-sub">Procesando tus respuestas...</p>
  </div>

  <!-- ══════════ PANTALLA 4: RESULTADO ══════════ -->
  <div class="screen" id="screen-result">
    <p class="result-tag">Tu arquetipo es</p>
    <h2 class="result-archetype" id="r-name"></h2>
    <p class="result-subtitle" id="r-subtitle"></p>

    <div class="result-card">
      <p class="result-desc" id="r-desc"></p>

      <p class="stats-title">TUS ESTADÍSTICAS</p>
      <div id="r-stats"></div>
    </div>

    <div class="result-actions">
      <button class="btn" onclick="shareResult()">
        ↗ COMPARTIR RESULTADO
      </button>
      <button class="btn btn-outline" onclick="resetQuiz()">
        ↺ REPETIR TEST
      </button>
    </div>

    <!-- ══════════════════════════════════════
         AD SLOT — RECTÁNGULO RESULTADO (300x250)
         Alta visibilidad post-engagement
    ══════════════════════════════════════ -->
    <div class="ad-slot-result">[ Espacio publicitario — Rectángulo 300x250 ]</div>

    <div class="retry-row">
      ¿No te convence tu resultado?
      <button onclick="resetQuiz()">Hacé el test de nuevo</button>
    </div>
  </div>

  <hr />
  <footer>
    Herramienta de entretenimiento · Sin recopilación de datos personales<br>
    &copy; 2025 GamerArchetype
  </footer>

</div><!-- /#app -->

<script>
/* ══════════════════════════════════════════════════
   DATOS: Preguntas y arquetipos
══════════════════════════════════════════════════ */

// Índice de arquetipo: 0=Estratega 1=Cazador 2=Explorador 3=Líder
const QUESTIONS = [
  {
    text: "¿Qué hacés primero cuando arrancás un juego nuevo?",
    opts: [
      { text: "Leo el tutorial completo y entiendo cada mecánica antes de jugar.", arc: 0 },
      { text: "Salto directo. Prefiero aprender muriendo en el intento.", arc: 1 },
      { text: "Exploro el mapa o el menú para ver todo lo que hay.", arc: 2 },
      { text: "Busco a alguien que ya sepa y le pido que me lleve.", arc: 3 },
    ]
  },
  {
    text: "Tu equipo está perdiendo por amplio margen. ¿Qué hacés?",
    opts: [
      { text: "Analizo qué salió mal y propongo una estrategia diferente.", arc: 0 },
      { text: "Me separo y trato de hacer la diferencia yo solo.", arc: 1 },
      { text: "Busco rutas alternativas o estrategias inesperadas.", arc: 2 },
      { text: "Los junto a todos y los reorganizo para remontar.", arc: 3 },
    ]
  },
  {
    text: "¿Qué te genera más satisfacción en un videojuego?",
    opts: [
      { text: "Completar todos los logros y dominar cada sistema.", arc: 0 },
      { text: "Ganar la partida, aunque sea de milagro.", arc: 1 },
      { text: "Descubrir un Easter Egg o una mecánica oculta.", arc: 2 },
      { text: "Que mi equipo gane gracias a una jugada que yo planifiqué.", arc: 3 },
    ]
  },
  {
    text: "Vas a un torneo. ¿Cuál es tu preparación?",
    opts: [
      { text: "Estudio las builds del meta, los counters y los mapas.", arc: 0 },
      { text: "Entro con mis instintos afinados por horas de grindeo.", arc: 1 },
      { text: "Preparo jugadas sorpresa que nadie espera.", arc: 2 },
      { text: "Armo el equipo, asigno roles y coordino la comunicación.", arc: 3 },
    ]
  },
  {
    text: "¿Qué tipo de personaje elegís casi siempre?",
    opts: [
      { text: "El que tiene mejores stats según los números.", arc: 0 },
      { text: "El más rápido, agresivo o con más daño.", arc: 1 },
      { text: "El que tiene habilidades únicas o raras.", arc: 2 },
      { text: "El de soporte, utilidad o buffer de equipo.", arc: 3 },
    ]
  },
];

const ARCHETYPES = [
  {
    name: "EL ESTRATEGA",
    subtitle: "Calculador. Metódico. Siempre tres pasos adelante.",
    desc: `Vos no jugás por suerte. Cada movimiento tuyo tiene un motivo. Estudiás el meta, analizás a tus rivales y construís sistemas que maximizan cada ventaja posible. Perdés poco porque rara vez tomás decisiones sin información. Tu mayor fortaleza es convertir datos en victorias. Tus rivales te llaman "try-hard". Vos lo tomás como un cumplido.`,
    stats: [
      { label: "Estrategia",   val: 95 },
      { label: "Adaptación",   val: 82 },
      { label: "Instinto",     val: 60 },
      { label: "Trabajo en eq.", val: 74 },
      { label: "Creatividad",  val: 68 },
    ],
    shareText: "Soy EL ESTRATEGA 🧠⚔ — Calculador, metódico y siempre tres pasos adelante. ¿Y vos?",
  },
  {
    name: "EL CAZADOR",
    subtitle: "Agresivo. Instintivo. Primero en atacar, último en rendirse.",
    desc: `Para vos el videojuego es una caza. Vivís en el filo entre el riesgo y la recompensa, y casi siempre lo cruzás. Tus reflejos están afilados por horas de grindeo puro. No leés tutoriales porque ya aprendiste de la manera difícil: muriendo hasta que se vuelve imposible matarte. Sos el tipo de jugador que cambia el resultado de una partida en un solo momento.`,
    stats: [
      { label: "Agresividad",  val: 96 },
      { label: "Reflejos",     val: 90 },
      { label: "Resistencia",  val: 85 },
      { label: "Estrategia",   val: 55 },
      { label: "Paciencia",    val: 40 },
    ],
    shareText: "Soy EL CAZADOR 🎯🔥 — Agresivo, instintivo y primero en atacar. ¿Y vos?",
  },
  {
    name: "EL EXPLORADOR",
    subtitle: "Curioso. Creativo. Encuentra lo que nadie más ve.",
    desc: `El mapa nunca está terminado para vos. Siempre hay una zona sin descubrir, una mecánica sin probar, un secreto que el 99% de los jugadores nunca va a ver. Jugás con curiosidad genuina y eso te da una ventaja: ves oportunidades donde otros ven obstáculos. Tu estilo es impredecible, y eso hace que seas uno de los rivales más difíciles de contrarrestar.`,
    stats: [
      { label: "Exploración",  val: 97 },
      { label: "Creatividad",  val: 91 },
      { label: "Adaptación",   val: 83 },
      { label: "Competencia",  val: 62 },
      { label: "Foco",         val: 55 },
    ],
    shareText: "Soy EL EXPLORADOR 🗺✨ — Curioso, creativo y encuentro lo que nadie más ve. ¿Y vos?",
  },
  {
    name: "EL LÍDER",
    subtitle: "Coordinador nato. El equipo gana cuando vos estás.",
    desc: `Vos no solo jugás: activás a los demás. Sabés leer a tu equipo mejor que cualquier otro, asignás roles instintivamente y hacés que cinco jugadores distintos funcionen como uno. La victoria colectiva te satisface más que cualquier logro individual. Sos el tipo de jugador que la gente busca cuando las cosas se ponen serias. Sin vos, el equipo es solo un grupo de personas en la misma pantalla.`,
    stats: [
