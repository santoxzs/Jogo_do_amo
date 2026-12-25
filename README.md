<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>Ecos do Nosso Amor</title>
<style>
  :root {
    --bg: #0b0d1e;
    --panel: rgba(16, 19, 40, 0.92);
    --accent: #ff7aa2;
    --accent2: #ffd166;
    --boy: #4ea8de;
    --girl: #ff6b8b;
    --text: #f8f7ff;
    --muted: #b8c0e0;
  }
  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
    -webkit-user-select: none;
    touch-action: none;
  }
  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
    background: var(--bg);
    color: var(--text);
    font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  }
  canvas {
    display: block;
    width: 100%;
    height: 100%;
  }
  .overlay {
    position: fixed;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: radial-gradient(circle at 50% 25%, rgba(45, 29, 78, 0.92), rgba(8, 10, 24, 0.97));
    z-index: 30;
    padding: 20px;
    text-align: center;
    overflow-y: auto;
    touch-action: pan-y;
  }
  .hidden { display: none !important; }
  .card {
    background: var(--panel);
    border: 1px solid rgba(255, 182, 206, 0.25);
    border-radius: 22px;
    padding: 22px 20px;
    width: 100%;
    max-width: 520px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.55);
    backdrop-filter: blur(10px);
    touch-action: pan-y;
  }
  h1 {
    margin: 0 0 8px;
    font-size: clamp(1.8rem, 6vw, 2.8rem);
    background: linear-gradient(90deg, #ffb6c1, #ffd166, #a8dadc);
    -webkit-background-clip: text;
    color: transparent;
    letter-spacing: 0.5px;
  }
  h2 {
    margin: 0 0 12px;
    font-size: 1.35rem;
    color: #ffe3ec;
  }
  p {
    margin: 6px 0 14px;
    color: var(--muted);
    font-size: 0.95rem;
    line-height: 1.45;
  }
  .btn {
    border: none;
    border-radius: 999px;
    padding: 12px 22px;
    font-size: 1rem;
    font-weight: 700;
    cursor: pointer;
    background: linear-gradient(135deg, #ff7aa2, #ff4d7d);
    color: #fff;
    box-shadow: 0 6px 20px rgba(255, 77, 125, 0.35);
    transition: transform 0.12s ease, opacity 0.12s ease;
    margin: 6px;
    touch-action: manipulation;
  }
  .btn:active { transform: scale(0.94); }
  .btn.secondary {
    background: rgba(255,255,255,0.12);
    border: 1px solid rgba(255,255,255,0.22);
    box-shadow: none;
  }
  .btn.gold {
    background: linear-gradient(135deg, #ffd166, #f4a261);
    color: #1a1325;
    box-shadow: 0 6px 20px rgba(255, 209, 102, 0.35);
  }
  .levels-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(110px, 1fr));
    gap: 8px;
    max-height: 55vh;
    overflow-y: auto;
    padding: 6px;
    touch-action: pan-y;
  }
  .lvl-btn {
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.15);
    color: #fff;
    border-radius: 14px;
    padding: 10px 6px;
    font-size: 0.78rem;
    cursor: pointer;
    touch-action: manipulation;
  }
  .lvl-btn.unlocked { border-color: rgba(255, 122, 162, 0.55); background: rgba(255, 122, 162, 0.14); }
  .lvl-btn.done { border-color: rgba(255, 209, 102, 0.7); background: rgba(255, 209, 102, 0.18); }
  .lvl-btn:disabled { opacity: 0.38; cursor: not-allowed; }
  .hud {
    position: fixed;
    top: max(10px, env(safe-area-inset-top, 10px));
    left: max(10px, env(safe-area-inset-left, 10px));
    right: max(10px, env(safe-area-inset-right, 10px));
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    pointer-events: none;
    z-index: 10;
    gap: 8px;
  }
  .hud-group {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }
  .pill {
    pointer-events: auto;
    background: rgba(12, 15, 34, 0.74);
    border: 1px solid rgba(255,255,255,0.16);
    border-radius: 999px;
    padding: 6px 12px;
    font-size: 0.8rem;
    display: flex;
    align-items: center;
    gap: 6px;
    backdrop-filter: blur(6px);
  }
  .icon-btn {
    pointer-events: auto;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    border: 1px solid rgba(255,255,255,0.2);
    background: rgba(12, 15, 34, 0.78);
    color: #fff;
    font-size: 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    touch-action: manipulation;
  }
  #controls {
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    padding: 12px max(16px, env(safe-area-inset-right, 16px)) max(16px, env(safe-area-inset-bottom, 16px)) max(16px, env(safe-area-inset-left, 16px));
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    pointer-events: none;
    z-index: 15;
  }
  #joy-zone {
    width: clamp(118px, 31vw, 148px);
    height: clamp(118px, 31vw, 148px);
    border-radius: 50%;
    background: radial-gradient(circle, rgba(255,255,255,0.12), rgba(255,255,255,0.03));
    border: 1.5px solid rgba(255,255,255,0.24);
    position: relative;
    pointer-events: auto;
    backdrop-filter: blur(6px);
    box-shadow: inset 0 0 18px rgba(0,0,0,0.35), 0 8px 24px rgba(0,0,0,0.3);
  }
  #joy-knob {
    width: 42%;
    height: 42%;
    border-radius: 50%;
    background: linear-gradient(135deg, rgba(255,122,162,0.92), rgba(168,218,220,0.92));
    border: 2px solid rgba(255,255,255,0.85);
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    box-shadow: 0 4px 16px rgba(0,0,0,0.45);
    pointer-events: none;
    transition: transform 0.04s linear;
  }
  .right-controls {
    display: flex;
    align-items: flex-end;
    gap: 10px;
    pointer-events: none;
  }
  .side-stack {
    display: flex;
    flex-direction: column;
    gap: 10px;
    pointer-events: none;
  }
  .ctrl-btn {
    pointer-events: auto;
    border-radius: 50%;
    border: 1.5px solid rgba(255,255,255,0.32);
    background: rgba(16, 20, 44, 0.72);
    color: #fff;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    backdrop-filter: blur(6px);
    box-shadow: 0 6px 20px rgba(0,0,0,0.38);
    transition: transform 0.1s ease, background 0.12s ease, box-shadow 0.12s ease;
  }
  .ctrl-btn.pressed {
    transform: scale(0.90);
    background: rgba(255, 122, 162, 0.55);
    box-shadow: 0 2px 10px rgba(255, 122, 162, 0.45);
  }
  #btn-jump {
    width: clamp(78px, 21vw, 94px);
    height: clamp(78px, 21vw, 94px);
    font-size: 1.75rem;
    border-color: rgba(255, 209, 102, 0.72);
    background: rgba(255, 122, 162, 0.36);
  }
  #btn-switch, #btn-coop {
    width: clamp(52px, 14vw, 62px);
    height: clamp(52px, 14vw, 62px);
    font-size: 1.2rem;
  }
  #btn-switch { border-color: rgba(78, 168, 222, 0.72); }
  #btn-coop { border-color: rgba(128, 237, 153, 0.72); }
  .ctrl-label { font-size: 0.56rem; letter-spacing: 0.4px; margin-top: 1px; opacity: 0.92; }
  .toast {
    position: fixed;
    top: 64px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(20, 22, 48, 0.92);
    border: 1px solid rgba(255, 209, 102, 0.6);
    color: #fff;
    padding: 8px 16px;
    border-radius: 999px;
    font-size: 0.85rem;
    z-index: 25;
    pointer-events: none;
    transition: opacity 0.3s ease;
    max-width: 90vw;
    text-align: center;
  }
  .option-btn {
    width: 100%;
    text-align: left;
    padding: 12px 14px;
    margin: 6px 0;
    border-radius: 14px;
    border: 1px solid rgba(255,255,255,0.2);
    background: rgba(255,255,255,0.08);
    color: #fff;
    font-size: 0.92rem;
    cursor: pointer;
    touch-action: manipulation;
  }
  .option-btn:active { background: rgba(255,122,162,0.35); }
  .inv-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
    text-align: left;
    margin-top: 10px;
  }
  .inv-item {
    background: rgba(255,255,255,0.07);
    border: 1px solid rgba(255,255,255,0.14);
    border-radius: 14px;
    padding: 10px;
    font-size: 0.85rem;
  }
  #letter-text {
    white-space: pre-wrap;
    text-align: left;
    font-size: 0.96rem;
    line-height: 1.6;
    color: #fff3f7;
    max-height: 55vh;
    overflow-y: auto;
    padding: 12px;
    background: rgba(255,255,255,0.06);
    border-radius: 16px;
    border: 1px solid rgba(255,182,206,0.25);
    touch-action: pan-y;
  }
</style>
</head>
<body>

<canvas id="game"></canvas>

<div class="hud hidden" id="hud">
  <div class="hud-group">
    <div class="pill" id="hud-level">Fase 1</div>
    <div class="pill" id="hud-hearts">❤️❤️❤️</div>
    <div class="pill" id="hud-active">Ativo: Rapaz</div>
  </div>
  <div class="hud-group">
    <div class="pill" id="hud-items">🌼0 🥭0 🎀0</div>
    <button class="icon-btn" id="btn-audio" title="Som">🔊</button>
    <button class="icon-btn" id="btn-inv" title="Inventário">🎒</button>
    <button class="icon-btn" id="btn-pause" title="Pausa">⏸️</button>
  </div>
</div>

<div class="toast hidden" id="toast"></div>

<div id="controls" class="hidden">
  <div id="joy-zone"><div id="joy-knob"></div></div>
  <div class="right-controls">
    <div class="side-stack">
      <button class="ctrl-btn" id="btn-switch" aria-label="Alternar personagem">⇄<span class="ctrl-label">Trocar</span></button>
      <button class="ctrl-btn" id="btn-coop" aria-label="Cooperação">🤝<span class="ctrl-label">Coop</span></button>
    </div>
    <button class="ctrl-btn" id="btn-jump" aria-label="Pular">↑<span class="ctrl-label">Pular</span></button>
  </div>
</div>

<div class="overlay" id="screen-start">
  <div class="card">
    <h1>Ecos do Nosso Amor</h1>
    <p>Uma aventura de plataforma 2D por 20 fases cheias de mistério, lembranças, dois gatos laranjas e desafios em dupla.</p>
    <button class="btn" id="btn-play">▶ Jogar</button>
    <button class="btn secondary" id="btn-open-levels">🗺️ Fases (20)</button>
    <button class="btn secondary" id="btn-open-inv-start">🎒 Inventário</button>
    <p style="font-size:0.78rem; margin-top:12px;">Feito para Android, iPhone e navegador • Progresso salvo automaticamente</p>
  </div>
</div>

<div class="overlay hidden" id="screen-levels">
  <div class="card">
    <h2>Escolha a Fase</h2>
    <div class="levels-grid" id="levels-grid"></div>
    <button class="btn secondary" id="btn-close-levels">Voltar</button>
  </div>
</div>

<div class="overlay hidden" id="screen-pause">
  <div class="card">
    <h2>Pausa</h2>
    <p id="pause-subtitle">Fase atual</p>
    <button class="btn" id="btn-resume">Continuar</button>
    <button class="btn secondary" id="btn-checkpoint">Voltar ao Checkpoint</button>
    <button class="btn secondary" id="btn-restart">Reiniciar Fase</button>
    <button class="btn secondary" id="btn-pause-levels">Selecionar Fase</button>
    <button class="btn secondary" id="btn-home">Menu Inicial</button>
    <button class="btn secondary" id="btn-reset-save" style="font-size:0.8rem; opacity:0.8;">Apagar Progresso</button>
  </div>
</div>

<div class="overlay hidden" id="screen-inv">
  <div class="card">
    <h2>Inventário & Relíquias</h2>
    <div class="inv-grid" id="inv-grid"></div>
    <button class="btn secondary" id="btn-close-inv">Fechar</button>
  </div>
</div>

<div class="overlay hidden" id="screen-quiz">
  <div class="card">
    <h2 id="quiz-title">Lembrança Especial</h2>
    <p id="quiz-question" style="color:#fff; font-size:1.05rem;"></p>
    <div id="quiz-options"></div>
    <p id="quiz-feedback" style="min-height:22px; color:#ffd166;"></p>
  </div>
</div>

<div class="overlay hidden" id="screen-ending">
  <div class="card" style="max-width:600px;">
    <h1>O Nosso Para Sempre</h1>
    <div id="letter-text"></div>
    <button class="btn gold" id="btn-ending-home" style="margin-top:14px;">Voltar ao Início</button>
  </div>
</div>

<script>
(() => {
  'use strict';

  const SAVE_KEY = 'ecos_do_nosso_amor_v3';
  const PAIR_GAP = 46;
  const defaultSave = {
    unlocked: 1,
    completed: [],
    answered: [],
    inv: { flowers: 0, lilies: 0, passion: 0, kitty: 0, spider: 0, clues: 0, relics: [] }
  };

  function loadSave() {
    try {
      const raw = localStorage.getItem(SAVE_KEY);
      if (!raw) return JSON.parse(JSON.stringify(defaultSave));
      const data = JSON.parse(raw);
      return {
        unlocked: Math.max(1, data.unlocked || 1),
        completed: Array.isArray(data.completed) ? data.completed : [],
        answered: Array.isArray(data.answered) ? data.answered : [],
        inv: Object.assign({}, defaultSave.inv, data.inv || {})
      };
    } catch {
      return JSON.parse(JSON.stringify(defaultSave));
    }
  }
  function persistSave() {
    try { localStorage.setItem(SAVE_KEY, JSON.stringify(save)); } catch {}
  }

  let save = loadSave();

  const LEVEL_NAMES = [
    "Jardim do Primeiro Encontro",
    "Caminho das Lembranças",
    "Floresta Encantada",
    "Jardim dos Lírios",
    "A Primeira Lembrança",
    "Floresta dos Maracujás",
    "Bosque Esquecido",
    "Caminho das Borboletas",
    "A Mansão Misteriosa",
    "Olhos que Iluminam",
    "Investigação da Meia-Noite",
    "O Sonho de Amanhã",
    "O Portal Escondido",
    "Entre Sombras e Luz",
    "Nossa Criança",
    "Castelo das Memórias",
    "Telhados do Destino",
    "A Última Investigação",
    "O Encontro das Famílias",
    "O Nosso Para Sempre"
  ];

  const QUIZZES = {
    5: {
      relic: "Relíquia do Primeiro Olhar",
      q: "Qual é uma das lembranças mais especiais da nossa história?",
      options: [
        "Quando nos vimos pela primeira vez.",
        "Uma tarde comum de chuva.",
        "Quando perdemos um ônibus.",
        "Um jogo qualquer no celular."
      ],
      correct: 0
    },
    10: {
      relic: "Relíquia da Luz dos Olhos",
      q: "O que mais chama a atenção nele?",
      options: [
        "Seu tênis favorito.",
        "Seus olhos.",
        "A cor da mochila.",
        "O jeito de segurar o guarda-chuva."
      ],
      correct: 1
    },
    12: {
      relic: "Relíquia do Futuro Juntos",
      q: "Qual é o maior sonho que temos juntos?",
      options: [
        "Comprar um relógio raro.",
        "Morar sozinho em uma ilha.",
        "Ter uma família.",
        "Colecionar moedas antigas."
      ],
      correct: 2
    },
    15: {
      relic: "Relíquia da Nossa Criança",
      q: "Qual é o apelido carinhoso que ele usa para chamar você?",
      options: [
        "Estrela.",
        "Criança.",
        "Flor.",
        "Lua."
      ],
      correct: 1
    },
    19: {
      relic: "Relíquia da Família",
      q: "Qual foi um momento marcante envolvendo a família dele?",
      options: [
        "Uma viagem de barco.",
        "Quando você conheceu minha mãe.",
        "Um jantar de aniversário aleatório.",
        "Uma tarde no parque."
      ],
      correct: 1
    }
  };

  const ENDING_LETTER = `Desde o momento em que nossos caminhos se cruzaram, começou uma história que eu não sabia o quanto seria especial.

Entre lembranças, sorrisos, dificuldades e aprendizados, descobri que o amor também é escolher ficar, cuidar, compreender e construir juntos.

Seus olhos guardam uma das coisas que mais admiro em você. E, quando penso no futuro, penso em uma família, em uma vida compartilhada e em todos os pequenos momentos que ainda podemos viver.

Minha Criança, talvez esta aventura tenha chegado à última fase, mas o que eu quero com você não tem fase final. Quero continuar escrevendo nossa história, conhecendo novos lugares, superando desafios e realizando nossos sonhos.

Obrigado por fazer parte da minha vida. Que esse seja apenas o começo de tudo que ainda vamos viver.

Eu te amo. Hoje, amanhã e em todos os capítulos que ainda virão.`;

  let audioCtx = null;
  let audioEnabled = true;
  function ensureAudio() {
    if (!audioEnabled) return null;
    if (!audioCtx) {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (AC) audioCtx = new AC();
    }
    if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
    return audioCtx;
  }
  function tone(freq, dur = 0.12, type = 'sine', vol = 0.06) {
    const ctx = ensureAudio();
    if (!ctx) return;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, ctx.currentTime);
    gain.gain.setValueAtTime(vol, ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + dur);
    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start();
    osc.stop(ctx.currentTime + dur);
  }
  function sfxJump() { tone(360, 0.12, 'triangle', 0.07); setTimeout(() => tone(520, 0.1, 'sine', 0.05), 40); }
  function sfxCollect() { tone(660, 0.09, 'sine', 0.07); setTimeout(() => tone(880, 0.14, 'sine', 0.07), 60); }
  function sfxHurt() { tone(180, 0.22, 'sawtooth', 0.08); }
  function sfxWin() { [523, 659, 784, 1046].forEach((f, i) => setTimeout(() => tone(f, 0.24, 'triangle', 0.08), i * 110)); }

  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d');
  let W = 0, H = 0;
  function resize() {
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    W = window.innerWidth;
    H = window.innerHeight;
    canvas.width = Math.floor(W * dpr);
    canvas.height = Math.floor(H * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  window.addEventListener('resize', resize);
  resize();

  let mode = 'menu';
  let currentLevel = 1;
  let levelData = null;
  let particles = [];
  let stars = Array.from({ length: 75 }, () => ({
    x: Math.random(),
    y: Math.random() * 0.68,
    r: 0.8 + Math.random() * 2.1,
    p: Math.random() * Math.PI * 2
  }));

  let activeChar = 'boy'; // 'boy' | 'girl'
  let hearts = 3;
  let invuln = 0;
  let checkpoint = { x: 80, y: 360 };
  let camX = 0, camY = 0;
  let time = 0;
  let toastTimer = null;

  const pair = {
    x: 80, y: 360,
    w: 28, h: 48,
    vx: 0, vy: 0,
    onGround: false,
    wasOnGround: false,
    girlDoubleJumpUsed: false,
    facing: 1,
    boyAnim: 0,
    girlAnim: 0,
    coopTimer: 0
  };

  function getPairBoxes() {
    const boyX = activeChar === 'boy' ? pair.x : pair.x - PAIR_GAP;
    const girlX = activeChar === 'girl' ? pair.x : pair.x - PAIR_GAP;
    return {
      boy: { x: boyX, y: pair.y, w: pair.w, h: pair.h },
      girl: { x: girlX, y: pair.y, w: pair.w, h: pair.h }
    };
  }

  function showToast(msg) {
    const el = document.getElementById('toast');
    el.textContent = msg;
    el.classList.remove('hidden');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => el.classList.add('hidden'), 2400);
  }

  function themeForLevel(lvl) {
    if (lvl <= 4) return { sky1: '#141b3d', sky2: '#352a6b', hill1: '#1d2452', hill2: '#273166', plat: '#3b6b57', moon: '#fff3c4', mist: 'rgba(255,182,206,0.08)' };
    if (lvl <= 8) return { sky1: '#10212b', sky2: '#254e58', hill1: '#16313c', hill2: '#1f424e', plat: '#4f6d4a', moon: '#ffe8a3', mist: 'rgba(255,209,102,0.08)' };
    if (lvl <= 12) return { sky1: '#181028', sky2: '#3d1e54', hill1: '#23163b', hill2: '#311d4f', plat: '#4e3b63', moon: '#e0d4ff', mist: 'rgba(179,136,255,0.09)' };
    if (lvl <= 16) return { sky1: '#0f172a', sky2: '#2c1e4a', hill1: '#18223d', hill2: '#222d52', plat: '#47506e', moon: '#ffccd5', mist: 'rgba(114,239,221,0.08)' };
    return { sky1: '#1a0f2e', sky2: '#5c2a54', hill1: '#2b1642', hill2: '#421f57', plat: '#593b63', moon: '#ffe5ec', mist: 'rgba(255,209,102,0.1)' };
  }

  function buildLevel(lvl) {
    const theme = themeForLevel(lvl);
    const segs = 5 + Math.floor(lvl * 0.45);
    const platList = [];
    const spikes = [];
    const enemies = [];
    const gates = [];
    const levers = [];
    const items = [];
    const checkpoints = [];
    const cats = [];

    platList.push({ x: -80, y: 440, w: 320, h: 120, type: 'solid' });
    let x = 240;
    let y = 440;

    // Cat 1: solid orange near start/checkpoint
    cats.push({ x: 145, y: 440, solid: true });

    const requiredSeed = lvl * 13;
    for (let i = 0; i < segs; i++) {
      const gap = 58 + ((requiredSeed + i * 19) % 46);
      const dy = ((i % 3 === 0) ? -55 : (i % 3 === 1 ? 35 : -20));
      y = Math.max(240, Math.min(460, y + dy));
      const w = 170 + ((i * 29 + lvl * 7) % 90);
      x += gap;

      let pType = 'solid';
      if (lvl >= 3 && i % 4 === 2) pType = 'moving';
      if (lvl >= 6 && i % 5 === 3) pType = 'vanish';

      platList.push({
        x, y, w, h: 28,
        type: pType,
        baseX: x, baseY: y,
        amp: pType === 'moving' ? (35 + (i % 3) * 18) : 0,
        phase: i * 1.1,
        vanishTimer: 0,
        gone: false
      });

      if (i % 2 === 0) items.push({ x: x + w * 0.35, y: y - 34, kind: 'lily', taken: false });
      else items.push({ x: x + w * 0.5, y: y - 34, kind: 'passion', taken: false });

      if (i === 1) items.push({ x: x + w * 0.72, y: y - 36, kind: 'kitty', taken: false });
      if (i === 2 && lvl >= 9) items.push({ x: x + w * 0.5, y: y - 36, kind: 'clue', taken: false });
      if (i === segs - 2 && lvl >= 15) items.push({ x: x + w * 0.65, y: y - 42, kind: 'spider', taken: false });

      if (lvl >= 2 && w > 190 && i % 2 === 1) {
        spikes.push({ x: x + w * 0.52, y: y - 16, w: 32, h: 16 });
      }

      if (lvl >= 4 && i % 3 === 1) {
        enemies.push({
          x: x + w * 0.4, y: y - 28,
          w: 28, h: 28,
          minX: x + 12, maxX: x + w - 40,
          vx: 1.0 + Math.min(1.6, lvl * 0.06),
          kind: lvl >= 9 ? 'spirit' : 'wisp'
        });
      }

      if (i === Math.floor(segs / 2)) {
        const who = (lvl % 2 === 1) ? 'boy' : 'girl';
        levers.push({ x: x + 36, y: y - 28, who, activated: false });
        gates.push({ x: x + w - 26, y: y - 82, w: 20, h: 82, who, open: false });
      }

      if (i === Math.floor(segs / 2)) {
        checkpoints.push({ x: x + 18, y: y - 44, active: false });
      }

      // Cat 2: orange-and-white near collectibles/mid-late path
      if (i === segs - 2) {
        cats.push({ x: x + 28, y: y, solid: false });
      }

      x += w;
    }

    const endX = x + 65;
    const endY = Math.min(430, y);
    platList.push({ x: endX, y: endY, w: 240, h: 120, type: 'solid' });

    const goal = { x: endX + 120, y: endY - 72, w: 46, h: 72 };
    const quizTrigger = QUIZZES[lvl] ? { x: endX + 60, y: endY - 60, triggered: save.answered.includes(lvl) } : null;

    // Gentle shadow pursuer in later chase/mystery stages
    const pursuer = lvl >= 11 ? {
      x: -140,
      y: 360,
      w: 32,
      h: 32,
      speed: 1.55 + Math.min(0.85, (lvl - 11) * 0.08)
    } : null;

    return {
      lvl,
      name: LEVEL_NAMES[lvl - 1],
      theme,
      platList,
      spikes,
      enemies,
      gates,
      levers,
      items,
      checkpoints,
      cats,
      goal,
      quizTrigger,
      pursuer,
      width: endX + 320
    };
  }

  function startLevel(lvl) {
    currentLevel = lvl;
    levelData = buildLevel(lvl);
    hearts = 3;
    invuln = 0;
    activeChar = 'boy';
    checkpoint = { x: 80, y: 380 };
    pair.x = checkpoint.x;
    pair.y = checkpoint.y;
    pair.vx = 0;
    pair.vy = 0;
    pair.onGround = false;
    pair.wasOnGround = false;
    pair.girlDoubleJumpUsed = false;
    particles = [];
    mode = 'play';

    document.getElementById('screen-start').classList.add('hidden');
    document.getElementById('screen-levels').classList.add('hidden');
    document.getElementById('screen-pause').classList.add('hidden');
    document.getElementById('screen-ending').classList.add('hidden');
    document.getElementById('screen-quiz').classList.add('hidden');
    document.getElementById('hud').classList.remove('hidden');
    document.getElementById('controls').classList.remove('hidden');

    updateHUD();
    showToast(`Fase ${lvl}: ${levelData.name}`);
  }

  function updateHUD() {
    document.getElementById('hud-level').textContent = `${currentLevel}. ${levelData ? levelData.name : ''}`;
    document.getElementById('hud-hearts').textContent = '❤️'.repeat(Math.max(0, hearts)) + '🖤'.repeat(Math.max(0, 3 - hearts));
    document.getElementById('hud-active').textContent = activeChar === 'boy' ? '🔵 Rapaz' : '🌸 Garota';
    document.getElementById('hud-items').textContent = `🌼${save.inv.lilies} 🥭${save.inv.passion} 🎀${save.inv.kitty}`;
  }

  let joyX = 0;
  let joyPointerId = null;
  const joyZone = document.getElementById('joy-zone');
  const joyKnob = document.getElementById('joy-knob');

  function updateJoystick(clientX, clientY) {
    const rect = joyZone.getBoundingClientRect();
    const cx = rect.left + rect.width / 2;
    const cy = rect.top + rect.height / 2;
    const maxR = rect.width * 0.36;
    let dx = clientX - cx;
    let dy = clientY - cy;
    const dist = Math.hypot(dx, dy);
    if (dist > maxR) {
      dx = (dx / dist) * maxR;
      dy = (dy / dist) * maxR;
    }
    joyKnob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
    joyX = Math.max(-1, Math.min(1, dx / maxR));
    if (Math.abs(joyX) < 0.12) joyX = 0;
  }
  function resetJoystick() {
    joyX = 0;
    joyKnob.style.transform = 'translate(-50%, -50%)';
    joyPointerId = null;
  }
  joyZone.addEventListener('pointerdown', (e) => {
    e.preventDefault();
    ensureAudio();
    joyPointerId = e.pointerId;
    joyZone.setPointerCapture(e.pointerId);
    updateJoystick(e.clientX, e.clientY);
  });
  joyZone.addEventListener('pointermove', (e) => {
    if (e.pointerId !== joyPointerId) return;
    e.preventDefault();
    updateJoystick(e.clientX, e.clientY);
  });
  joyZone.addEventListener('pointerup', (e) => {
    if (e.pointerId === joyPointerId) resetJoystick();
  });
  joyZone.addEventListener('pointercancel', resetJoystick);

  let jumpPressed = false;
  function bindBtn(id, onDown, onUp) {
    const el = document.getElementById(id);
    el.addEventListener('pointerdown', (e) => {
      e.preventDefault();
      ensureAudio();
      el.classList.add('pressed');
      if (onDown) onDown();
    });
    const end = () => {
      el.classList.remove('pressed');
      if (onUp) onUp();
    };
    el.addEventListener('pointerup', end);
    el.addEventListener('pointercancel', end);
    el.addEventListener('pointerleave', end);
  }

  bindBtn('btn-jump', () => {
    jumpPressed = true;
    if (mode !== 'play') return;
    const boxes = getPairBoxes();
    if (pair.onGround) {
      pair.vy = -12.6;
      pair.onGround = false;
      sfxJump();
      spawnBurst(boxes.boy.x + 14, pair.y + pair.h, '#ffe3ec', 6);
      spawnBurst(boxes.girl.x + 14, pair.y + pair.h, '#ffe3ec', 6);
    } else if (activeChar === 'girl' && !pair.girlDoubleJumpUsed) {
      // Girl individual ability: airy double jump
      pair.vy = -11.4;
      pair.girlDoubleJumpUsed = true;
      sfxJump();
      spawnBurst(boxes.girl.x + 14, pair.y + pair.h, '#ff9ebb', 10);
      showToast('Salto da Garota!');
    }
  }, () => { jumpPressed = false; });

  bindBtn('btn-switch', () => {
    if (mode !== 'play') return;
    activeChar = activeChar === 'boy' ? 'girl' : 'boy';
    updateHUD();
    showToast(activeChar === 'boy' ? 'Ativo: Rapaz (impulso e portões B)' : 'Ativo: Garota (salto duplo e portões G)');
    tone(activeChar === 'boy' ? 420 : 580, 0.08, 'sine', 0.05);
  });

  bindBtn('btn-coop', () => {
    if (mode !== 'play' || !levelData) return;
    pair.coopTimer = 0.6;
    let didAction = false;
    const boxes = getPairBoxes();
    const activeBox = activeChar === 'boy' ? boxes.boy : boxes.girl;
    const activeCenterX = activeBox.x + activeBox.w * 0.5;

    levelData.levers.forEach(lv => {
      if (!lv.activated && Math.hypot(activeCenterX - lv.x, (pair.y + 24) - lv.y) < 82) {
        if (lv.who === activeChar) {
          lv.activated = true;
          levelData.gates.forEach(g => { if (g.who === lv.who) g.open = true; });
          showToast('Mecanismo ativado! Portão aberto.');
          spawnBurst(lv.x, lv.y, '#80ed99', 12);
          sfxCollect();
          didAction = true;
        } else {
          showToast(`Troque para ${lv.who === 'boy' ? 'o Rapaz (B)' : 'a Garota (G)'} para ativar!`);
          didAction = true;
        }
      }
    });

    if (!didAction && pair.onGround) {
      // Boy gives a stronger cooperative impulse; girl gives a nimble cooperative hop
      pair.vy = activeChar === 'boy' ? -14.5 : -13.2;
      pair.onGround = false;
      sfxJump();
      const color = activeChar === 'boy' ? '#4ea8de' : '#80ed99';
      spawnBurst(boxes.boy.x + 14, pair.y + 44, color, 8);
      spawnBurst(boxes.girl.x + 14, pair.y + 44, color, 8);
      showToast(activeChar === 'boy' ? 'Impulso do Rapaz!' : 'Impulso em dupla da Garota!');
    }
  });

  function spawnBurst(x, y, color, count = 10) {
    for (let i = 0; i < count; i++) {
      particles.push({
        x, y,
        vx: (Math.random() - 0.5) * 4.5,
        vy: (Math.random() - 0.7) * 4.5,
        r: 2 + Math.random() * 3.5,
        life: 0.6 + Math.random() * 0.4,
        color
      });
    }
  }

  function hurtSelectedCharacter() {
    if (invuln > 0) return;
    hearts--;
    invuln = 1.6;
    sfxHurt();
    const boxes = getPairBoxes();
    const activeBox = activeChar === 'boy' ? boxes.boy : boxes.girl;
    spawnBurst(activeBox.x + activeBox.w * 0.5, activeBox.y + activeBox.h * 0.5, '#ff4d7d', 14);
    updateHUD();
    if (hearts <= 0) {
      showToast('Retornando juntos ao último ponto salvo...');
      hearts = 3;
      pair.x = checkpoint.x;
      pair.y = checkpoint.y;
      pair.vx = 0;
      pair.vy = 0;
      pair.onGround = false;
      pair.girlDoubleJumpUsed = false;
      if (levelData && levelData.pursuer) {
        levelData.pursuer.x = checkpoint.x - 240;
      }
      updateHUD();
    } else {
      showToast(`${activeChar === 'boy' ? 'Rapaz' : 'Garota'} sofreu dano!`);
    }
  }

  function openQuiz(lvl) {
    const data = QUIZZES[lvl];
    if (!data) return;
    mode = 'quiz';
    document.getElementById('quiz-title').textContent = `Fase ${lvl} • Lembrança Especial`;
    document.getElementById('quiz-question').textContent = data.q;
    document.getElementById('quiz-feedback').textContent = '';
    const box = document.getElementById('quiz-options');
    box.innerHTML = '';
    data.options.forEach((opt, idx) => {
      const btn = document.createElement('button');
      btn.className = 'option-btn';
      btn.textContent = `${['A', 'B', 'C', 'D'][idx]}) ${opt}`;
      btn.onclick = () => {
        if (idx === data.correct) {
          sfxWin();
          document.getElementById('quiz-feedback').textContent = `Correto! Relíquia desbloqueada: ${data.relic}`;
          if (!save.answered.includes(lvl)) save.answered.push(lvl);
          if (!save.inv.relics.includes(data.relic)) save.inv.relics.push(data.relic);
          persistSave();
          setTimeout(() => {
            document.getElementById('screen-quiz').classList.add('hidden');
            mode = 'play';
            showToast(`Relíquia recebida: ${data.relic}`);
          }, 950);
        } else {
          tone(220, 0.14, 'triangle', 0.06);
          document.getElementById('quiz-feedback').textContent = 'Quase lá! Tente novamente com carinho.';
        }
      };
      box.appendChild(btn);
    });
    document.getElementById('screen-quiz').classList.remove('hidden');
  }

  let letterTimer = null;
  function showEnding() {
    mode = 'ending';
    document.getElementById('hud').classList.add('hidden');
    document.getElementById('controls').classList.add('hidden');
    document.getElementById('screen-ending').classList.remove('hidden');
    const el = document.getElementById('letter-text');
    el.textContent = '';
    sfxWin();
    let i = 0;
    clearInterval(letterTimer);
    letterTimer = setInterval(() => {
      if (i < ENDING_LETTER.length) {
        el.textContent += ENDING_LETTER[i++];
        el.scrollTop = el.scrollHeight;
      } else {
        clearInterval(letterTimer);
      }
    }, 22);
  }

  function completeLevel() {
    sfxWin();
    if (!save.completed.includes(currentLevel)) save.completed.push(currentLevel);
    if (currentLevel < 20) save.unlocked = Math.max(save.unlocked, currentLevel + 1);
    persistSave();

    if (currentLevel === 20) {
      showEnding();
    } else {
      showToast(`Fase ${currentLevel} concluída!`);
      startLevel(currentLevel + 1);
    }
  }

  function overlaps(a, b) {
    return a.x + a.w > b.x && a.x < b.x + b.w && a.y + a.h > b.y && a.y < b.y + b.h;
  }

  function update(dt) {
    time += dt;
    if (mode !== 'play' || !levelData) return;

    if (invuln > 0) invuln -= dt;
    if (pair.coopTimer > 0) pair.coopTimer -= dt;

    const speed = 4.6;
    pair.vx = joyX * speed;
    if (Math.abs(pair.vx) > 0.2) {
      pair.facing = pair.vx > 0 ? 1 : -1;
      pair.boyAnim += dt * 10.5;
      pair.girlAnim += dt * 11.2;
    } else {
      pair.boyAnim += dt * 2.2;
      pair.girlAnim += dt * 2.5;
    }

    pair.vy += 0.56;
    if (pair.vy > 14) pair.vy = 14;

    levelData.platList.forEach(p => {
      if (p.type === 'moving') {
        p.y = p.baseY + Math.sin(time * 1.6 + p.phase) * p.amp;
      }
      if (p.type === 'vanish' && p.vanishTimer > 0) {
        p.vanishTimer -= dt;
        if (p.vanishTimer <= 0) p.gone = true;
      }
    });

    pair.x += pair.vx;
    if (pair.x - PAIR_GAP < -40) pair.x = -40 + PAIR_GAP;
    levelData.gates.forEach(g => {
      if (g.open) return;
      const minX = Math.min(pair.x, pair.x - PAIR_GAP);
      const maxX = Math.max(pair.x + pair.w, pair.x - PAIR_GAP + pair.w);
      if (maxX > g.x && minX < g.x + g.w && pair.y + pair.h > g.y && pair.y < g.y + g.h) {
        if (pair.vx > 0) pair.x = g.x - pair.w;
        else if (pair.vx < 0) pair.x = g.x + g.w + PAIR_GAP;
      }
    });

    pair.wasOnGround = pair.onGround;
    pair.y += pair.vy;
    pair.onGround = false;
    levelData.platList.forEach(p => {
      if (p.gone) return;
      const minX = Math.min(pair.x, pair.x - PAIR_GAP) + 4;
      const maxX = Math.max(pair.x + pair.w, pair.x - PAIR_GAP + pair.w) - 4;
      if (maxX > p.x && minX < p.x + p.w) {
        if (pair.vy >= 0 && pair.y + pair.h >= p.y && pair.y + pair.h - pair.vy <= p.y + 14) {
          pair.y = p.y - pair.h;
          if (!pair.wasOnGround && pair.vy > 3.5) {
            const boxes = getPairBoxes();
            spawnBurst(boxes.boy.x + 14, pair.y + pair.h, '#ffffff', 5);
            spawnBurst(boxes.girl.x + 14, pair.y + pair.h, '#ffffff', 5);
          }
          pair.vy = 0;
          pair.onGround = true;
          pair.girlDoubleJumpUsed = false;
          if (p.type === 'vanish' && p.vanishTimer === 0) {
            p.vanishTimer = 1.6;
          }
        }
      }
    });

    if (pair.y > 680) {
      hurtSelectedCharacter();
      pair.x = checkpoint.x;
      pair.y = checkpoint.y;
      pair.vy = 0;
    }

    levelData.checkpoints.forEach(cp => {
      if (!cp.active && Math.hypot(pair.x - cp.x, pair.y - cp.y) < 52) {
        cp.active = true;
        checkpoint = { x: cp.x, y: cp.y - 12 };
        sfxCollect();
        spawnBurst(cp.x, cp.y, '#80ed99', 10);
        showToast('Ponto de salvamento ativado!');
      }
    });

    // ONLY the selected character's hitbox is checked against hazards
    const boxes = getPairBoxes();
    const selectedBox = activeChar === 'boy'
      ? { x: boxes.boy.x + 4, y: boxes.boy.y + 2, w: boxes.boy.w - 8, h: boxes.boy.h - 2 }
      : { x: boxes.girl.x + 4, y: boxes.girl.y + 2, w: boxes.girl.w - 8, h: boxes.girl.h - 2 };

    levelData.spikes.forEach(s => {
      if (overlaps(selectedBox, s)) {
        hurtSelectedCharacter();
      }
    });

    levelData.enemies.forEach(e => {
      e.x += e.vx;
      if (e.x < e.minX || e.x > e.maxX) e.vx *= -1;
      if (overlaps(selectedBox, e)) {
        hurtSelectedCharacter();
      }
    });

    // Gentle pursuer in later stages
    if (levelData.pursuer) {
      const pr = levelData.pursuer;
      if (pr.x < pair.x - 240) pr.x = pair.x - 240;
      pr.x += pr.speed;
      pr.y += (pair.y + 8 - pr.y) * 0.04;
      if (overlaps(selectedBox, pr)) {
        hurtSelectedCharacter();
        pr.x = selectedBox.x - 180;
      }
    }

    levelData.items.forEach(it => {
      if (it.taken) return;
      const cx = (boxes.boy.x + boxes.girl.x) * 0.5 + 14;
      if (Math.hypot(cx - it.x, (pair.y + 24) - it.y) < 46) {
        it.taken = true;
        if (it.kind === 'lily') save.inv.lilies++;
        if (it.kind === 'passion') save.inv.passion++;
        if (it.kind === 'kitty') save.inv.kitty++;
        if (it.kind === 'spider') save.inv.spider++;
        if (it.kind === 'clue') save.inv.clues++;
        persistSave();
        sfxCollect();
        spawnBurst(it.x, it.y, '#ffd166', 10);
        updateHUD();
      }
    });

    if (levelData.quizTrigger && !levelData.quizTrigger.triggered) {
      if (Math.abs(pair.x - levelData.quizTrigger.x) < 65) {
        levelData.quizTrigger.triggered = true;
        openQuiz(currentLevel);
      }
    }

    const g = levelData.goal;
    const minX = Math.min(boxes.boy.x, boxes.girl.x);
    const maxX = Math.max(boxes.boy.x + pair.w, boxes.girl.x + pair.w);
    if (maxX > g.x && minX < g.x + g.w && pair.y + pair.h > g.y && pair.y < g.y + g.h) {
      completeLevel();
    }

    particles.forEach(p => {
      p.x += p.vx;
      p.y += p.vy;
      p.life -= dt;
    });
    particles = particles.filter(p => p.life > 0);

    const centerPairX = (boxes.boy.x + boxes.girl.x) * 0.5 + pair.w * 0.5;
    const targetCamX = centerPairX - W * 0.45;
    const targetCamY = pair.y - H * 0.56;
    camX += (targetCamX - camX) * 0.1;
    camY += (targetCamY - camY) * 0.08;
  }

  function drawBoy(x, y, isSelected) {
    ctx.save();
    ctx.translate(x, y);
    if (invuln > 0 && isSelected && Math.floor(time * 16) % 2 === 0) ctx.globalAlpha = 0.4;
    if (isSelected) {
      ctx.strokeStyle = 'rgba(78, 168, 222, 0.9)';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.ellipse(14, 48, 17, 5, 0, 0, Math.PI * 2);
      ctx.stroke();
    }
    const moving = Math.abs(pair.vx) > 0.2;
    const stride = moving ? Math.sin(pair.boyAnim) * 4.5 : 0;
    const bob = moving ? Math.abs(Math.cos(pair.boyAnim)) * -2.5 : Math.sin(pair.boyAnim) * 1.1;

    ctx.translate(0, bob);
    ctx.fillStyle = '#1f2937';
    ctx.fillRect(6 + stride * 0.6, 32, 6, 15);
    ctx.fillRect(16 - stride * 0.6, 32, 6, 15);
    ctx.fillStyle = '#2b5876';
    ctx.fillRect(4, 16, 20, 18);
    ctx.fillStyle = '#a8dadc';
    ctx.fillRect(11, 16, 6, 14);
    ctx.fillStyle = '#f1c29b';
    ctx.beginPath();
    ctx.arc(14, 10, 9.5, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#121216';
    for (let i = -2; i <= 2; i++) {
      ctx.beginPath();
      ctx.arc(14 + i * 3.8, 3 + Math.abs(i) * 1.1, 4.4, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.fillStyle = '#1f2937';
    ctx.fillRect(10, 9, 2.2, 2.8);
    ctx.fillRect(16, 9, 2.2, 2.8);
    ctx.restore();
  }

  function drawGirl(x, y, isSelected) {
    ctx.save();
    ctx.translate(x, y);
    if (invuln > 0 && isSelected && Math.floor(time * 16) % 2 === 0) ctx.globalAlpha = 0.4;
    if (isSelected) {
      ctx.strokeStyle = 'rgba(255, 122, 162, 0.92)';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.ellipse(14, 48, 17, 5, 0, 0, Math.PI * 2);
      ctx.stroke();
    }
    const moving = Math.abs(pair.vx) > 0.2;
    const hop = moving ? Math.sin(pair.girlAnim) * 4 : 0;
    const sway = moving ? Math.cos(pair.girlAnim) * 0.06 : Math.sin(pair.girlAnim) * 0.025;

    ctx.translate(14, 24);
    ctx.rotate(sway);
    ctx.translate(-14, -24 + (moving ? -Math.abs(hop) * 0.45 : Math.sin(pair.girlAnim) * 1.1));

    ctx.fillStyle = '#f3c6a5';
    ctx.fillRect(8, 34 + hop * 0.35, 4.5, 13);
    ctx.fillRect(16, 34 - hop * 0.35, 4.5, 13);
    ctx.fillStyle = '#ff6b8b';
    ctx.beginPath();
    ctx.moveTo(6, 17);
    ctx.lineTo(22, 17);
    ctx.lineTo(26, 36);
    ctx.lineTo(2, 36);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = '#c85a32';
    for (let i = -2; i <= 2; i++) {
      ctx.beginPath();
      ctx.arc(14 + i * 4.5, 10 + Math.abs(i) * 2, 5.2, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.fillStyle = '#f7d2b5';
    ctx.beginPath();
    ctx.arc(14, 10, 9.2, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#d36135';
    for (let i = -2; i <= 2; i++) {
      ctx.beginPath();
      ctx.arc(14 + i * 3.6, 2.5 + Math.abs(i) * 1.1, 4.2, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.fillStyle = '#2b2d42';
    ctx.fillRect(10, 9, 2.2, 2.6);
    ctx.fillRect(16, 9, 2.2, 2.6);
    ctx.restore();
  }

  function drawCat(cat) {
    ctx.save();
    ctx.translate(cat.x, cat.y - 16);
    if (!cat.solid) {
      // Subtle cue sparkle near orange-and-white cat
      ctx.fillStyle = 'rgba(255, 209, 102, 0.25)';
      ctx.beginPath();
      ctx.arc(14, 8, 18 + Math.sin(time * 4) * 3, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.fillStyle = '#f48c06';
    ctx.beginPath();
    ctx.ellipse(12, 10, 12, 7, 0, 0, Math.PI * 2);
    ctx.fill();
    if (!cat.solid) {
      ctx.fillStyle = '#ffffff';
      ctx.beginPath();
      ctx.ellipse(10, 12, 7, 4.5, 0, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.fillStyle = '#f48c06';
    ctx.beginPath();
    ctx.arc(22, 6, 6.5, 0, Math.PI * 2);
    ctx.fill();
    ctx.beginPath();
    ctx.moveTo(18, 1); ctx.lineTo(19, -5); ctx.lineTo(22, 0); ctx.fill();
    ctx.beginPath();
    ctx.moveTo(22, 0); ctx.lineTo(25, -5); ctx.lineTo(27, 2); ctx.fill();
    ctx.strokeStyle = '#f48c06';
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.moveTo(2, 9);
    ctx.quadraticCurveTo(-5, 2 + Math.sin(time * 4) * 4, -2, -3);
    ctx.stroke();
    ctx.restore();
  }

  function drawParallax(theme) {
    // Distant hills layer 1
    ctx.fillStyle = theme.hill1;
    ctx.beginPath();
    ctx.moveTo(0, H);
    for (let sx = 0; sx <= W + 120; sx += 120) {
      const wx = sx + camX * 0.2;
      const hy = H * 0.72 + Math.sin(wx * 0.004) * 45;
      ctx.lineTo(sx, hy);
    }
    ctx.lineTo(W, H);
    ctx.closePath();
    ctx.fill();

    // Mid-distant hills/roofs layer 2
    ctx.fillStyle = theme.hill2;
    ctx.beginPath();
    ctx.moveTo(0, H);
    for (let sx = 0; sx <= W + 90; sx += 90) {
      const wx = sx + camX * 0.45;
      const hy = H * 0.8 + Math.cos(wx * 0.006) * 32;
      ctx.lineTo(sx, hy);
    }
    ctx.lineTo(W, H);
    ctx.closePath();
    ctx.fill();

    // Soft mist band
    ctx.fillStyle = theme.mist;
    ctx.fillRect(0, H * 0.62, W, H * 0.38);
  }

  function render() {
    const theme = levelData ? levelData.theme : themeForLevel(1);
    const grad = ctx.createLinearGradient(0, 0, 0, H);
    grad.addColorStop(0, theme.sky1);
    grad.addColorStop(1, theme.sky2);
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, W, H);

    stars.forEach(s => {
      const a = 0.4 + 0.6 * Math.sin(time * 2 + s.p);
      ctx.fillStyle = `rgba(255,255,255,${a})`;
      ctx.beginPath();
      ctx.arc(s.x * W, s.y * H, s.r, 0, Math.PI * 2);
      ctx.fill();
    });

    ctx.fillStyle = theme.moon;
    ctx.beginPath();
    ctx.arc(W * 0.78, H * 0.2, 42, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = 'rgba(255,255,255,0.12)';
    ctx.beginPath();
    ctx.arc(W * 0.78, H * 0.2, 64, 0, Math.PI * 2);
    ctx.fill();

    drawParallax(theme);

    if (!levelData) return;

    ctx.save();
    ctx.translate(-camX, -camY);

    levelData.platList.forEach(p => {
      if (p.gone) return;
      ctx.fillStyle = p.type === 'vanish' && p.vanishTimer > 0 ? '#a855f7' : theme.plat;
      ctx.beginPath();
      ctx.roundRect(p.x, p.y, p.w, p.h, 8);
      ctx.fill();
      ctx.fillStyle = 'rgba(255,255,255,0.14)';
      ctx.fillRect(p.x + 6, p.y + 2, p.w - 12, 4);
    });

    ctx.fillStyle = '#ff4d7d';
    levelData.spikes.forEach(s => {
      ctx.beginPath();
      for (let i = 0; i < s.w; i += 8) {
        ctx.moveTo(s.x + i, s.y + s.h);
        ctx.lineTo(s.x + i + 4, s.y);
        ctx.lineTo(s.x + i + 8, s.y + s.h);
      }
      ctx.fill();
    });

    levelData.checkpoints.forEach(cp => {
      ctx.fillStyle = '#cbd5e1';
      ctx.fillRect(cp.x, cp.y, 4, 44);
      ctx.fillStyle = cp.active ? '#80ed99' : '#ff7aa2';
      ctx.beginPath();
      ctx.moveTo(cp.x + 4, cp.y);
      ctx.lineTo(cp.x + 26, cp.y + 10);
      ctx.lineTo(cp.x + 4, cp.y + 20);
      ctx.fill();
    });

    levelData.levers.forEach(lv => {
      ctx.fillStyle = lv.activated ? '#80ed99' : (lv.who === 'boy' ? '#4ea8de' : '#ff6b8b');
      ctx.fillRect(lv.x - 6, lv.y + 18, 12, 10);
      ctx.strokeStyle = '#fff';
      ctx.lineWidth = 3;
      ctx.beginPath();
      ctx.moveTo(lv.x, lv.y + 18);
      ctx.lineTo(lv.x + (lv.activated ? 12 : -12), lv.y);
      ctx.stroke();
    });

    levelData.gates.forEach(g => {
      if (g.open) return;
      ctx.fillStyle = g.who === 'boy' ? 'rgba(78,168,222,0.75)' : 'rgba(255,107,139,0.75)';
      ctx.fillRect(g.x, g.y, g.w, g.h);
      ctx.fillStyle = '#fff';
      ctx.font = 'bold 12px sans-serif';
      ctx.fillText(g.who === 'boy' ? 'B' : 'G', g.x + 5, g.y + 44);
    });

    levelData.cats.forEach(drawCat);

    levelData.items.forEach(it => {
      if (it.taken) return;
      const fy = it.y + Math.sin(time * 3.5 + it.x) * 4;
      ctx.font = '20px sans-serif';
      const sym = it.kind === 'lily' ? '🌼' : it.kind === 'passion' ? '🥭' : it.kind === 'kitty' ? '🎀' : it.kind === 'spider' ? '🕷️' : '🕯️';
      ctx.fillText(sym, it.x - 10, fy + 8);
    });

    levelData.enemies.forEach(e => {
      ctx.fillStyle = e.kind === 'spirit' ? '#c77dff' : '#ff595e';
      ctx.beginPath();
      ctx.arc(e.x + e.w / 2, e.y + e.h / 2, 13, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#fff';
      ctx.fillRect(e.x + 8, e.y + 10, 4, 4);
      ctx.fillRect(e.x + 17, e.y + 10, 4, 4);
    });

    if (levelData.pursuer) {
      const pr = levelData.pursuer;
      ctx.fillStyle = 'rgba(138, 79, 255, 0.85)';
      ctx.beginPath();
      ctx.arc(pr.x + pr.w / 2, pr.y + pr.h / 2, 16 + Math.sin(time * 8) * 2, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#ffd166';
      ctx.fillRect(pr.x + 10, pr.y + 12, 4, 4);
      ctx.fillRect(pr.x + 19, pr.y + 12, 4, 4);
    }

    const g = levelData.goal;
    const pGrad = ctx.createRadialGradient(g.x + 23, g.y + 36, 4, g.x + 23, g.y + 36, 38);
    pGrad.addColorStop(0, '#fff3b0');
    pGrad.addColorStop(0.5, '#ff7aa2');
    pGrad.addColorStop(1, 'rgba(255,122,162,0)');
    ctx.fillStyle = pGrad;
    ctx.beginPath();
    ctx.arc(g.x + 23, g.y + 36, 38, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#ffd166';
    ctx.font = '26px sans-serif';
    ctx.fillText('✨', g.x + 10, g.y + 44);

    const boxes = getPairBoxes();
    drawBoy(boxes.boy.x, boxes.boy.y, activeChar === 'boy');
    drawGirl(boxes.girl.x, boxes.girl.y, activeChar === 'girl');

    particles.forEach(p => {
      ctx.globalAlpha = Math.max(0, p.life);
      ctx.fillStyle = p.color;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      ctx.fill();
    });
    ctx.globalAlpha = 1;

    ctx.restore();
  }

  let last = performance.now();
  function loop(now) {
    const dt = Math.min(0.05, (now - last) / 1000);
    last = now;
    update(dt);
    render();
    requestAnimationFrame(loop);
  }
  requestAnimationFrame(loop);

  function renderLevelsGrid() {
    const grid = document.getElementById('levels-grid');
    grid.innerHTML = '';
    for (let i = 1; i <= 20; i++) {
      const btn = document.createElement('button');
      const unlocked = i <= save.unlocked;
      const done = save.completed.includes(i);
      btn.className = `lvl-btn ${unlocked ? 'unlocked' : ''} ${done ? 'done' : ''}`;
      btn.disabled = !unlocked;
      btn.textContent = `${i}. ${LEVEL_NAMES[i - 1]}${done ? ' ✅' : ''}`;
      btn.onclick = () => startLevel(i);
      grid.appendChild(btn);
    }
  }

  function renderInventory() {
    const grid = document.getElementById('inv-grid');
    const relicsText = save.inv.relics.length ? save.inv.relics.join(', ') : 'Nenhuma ainda';
    grid.innerHTML = `
      <div class="inv-item">🌼 <strong>Lírios:</strong> ${save.inv.lilies}</div>
      <div class="inv-item">🥭 <strong>Maracujás:</strong> ${save.inv.passion}</div>
      <div class="inv-item">🎀 <strong>Hello Kitty:</strong> ${save.inv.kitty}</div>
      <div class="inv-item">🕷️ <strong>Homem-Aranha:</strong> ${save.inv.spider}</div>
      <div class="inv-item">🕯️ <strong>Pistas Sobrenaturais:</strong> ${save.inv.clues}</div>
      <div class="inv-item">🏆 <strong>Fases Concluídas:</strong> ${save.completed.length}/20</div>
      <div class="inv-item" style="grid-column:1 / -1;">✨ <strong>Relíquias das Perguntas:</strong><br>${relicsText}</div>
    `;
  }

  document.getElementById('btn-play').onclick = () => startLevel(Math.min(save.unlocked, 20));
  document.getElementById('btn-open-levels').onclick = () => {
    renderLevelsGrid();
    document.getElementById('screen-start').classList.add('hidden');
    document.getElementById('screen-levels').classList.remove('hidden');
  };
  document.getElementById('btn-close-levels').onclick = () => {
    document.getElementById('screen-levels').classList.add('hidden');
    if (mode === 'pause') document.getElementById('screen-pause').classList.remove('hidden');
    else document.getElementById('screen-start').classList.remove('hidden');
  };
  document.getElementById('btn-open-inv-start').onclick = () => {
    renderInventory();
    document.getElementById('screen-inv').classList.remove('hidden');
  };
  document.getElementById('btn-inv').onclick = () => {
    renderInventory();
    document.getElementById('screen-inv').classList.remove('hidden');
  };
  document.getElementById('btn-close-inv').onclick = () => {
    document.getElementById('screen-inv').classList.add('hidden');
  };
  document.getElementById('btn-audio').onclick = (e) => {
    audioEnabled = !audioEnabled;
    e.target.textContent = audioEnabled ? '🔊' : '🔇';
  };
  document.getElementById('btn-pause').onclick = () => {
    mode = 'pause';
    document.getElementById('pause-subtitle').textContent = `Fase ${currentLevel}: ${levelData ? levelData.name : ''}`;
    document.getElementById('screen-pause').classList.remove('hidden');
  };
  document.getElementById('btn-resume').onclick = () => {
    document.getElementById('screen-pause').classList.add('hidden');
    mode = 'play';
  };
  document.getElementById('btn-checkpoint').onclick = () => {
    pair.x = checkpoint.x;
    pair.y = checkpoint.y;
    pair.vx = 0;
    pair.vy = 0;
    pair.girlDoubleJumpUsed = false;
    document.getElementById('screen-pause').classList.add('hidden');
    mode = 'play';
    showToast('Retornaram ao checkpoint.');
  };
  document.getElementById('btn-restart').onclick = () => startLevel(currentLevel);
  document.getElementById('btn-pause-levels').onclick = () => {
    renderLevelsGrid();
    document.getElementById('screen-pause').classList.add('hidden');
    document.getElementById('screen-levels').classList.remove('hidden');
  };
  document.getElementById('btn-home').onclick = () => {
    mode = 'menu';
    document.getElementById('screen-pause').classList.add('hidden');
    document.getElementById('hud').classList.add('hidden');
    document.getElementById('controls').classList.add('hidden');
    document.getElementById('screen-start').classList.remove('hidden');
  };
  document.getElementById('btn-ending-home').onclick = () => {
    mode = 'menu';
    document.getElementById('screen-ending').classList.add('hidden');
    document.getElementById('screen-start').classList.remove('hidden');
  };
  document.getElementById('btn-reset-save').onclick = () => {
    save = JSON.parse(JSON.stringify(defaultSave));
    persistSave();
    showToast('Progresso reiniciado.');
    startLevel(1);
  };
})();
</script>
</body>
</html>
