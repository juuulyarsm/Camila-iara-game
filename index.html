<!DOCTYPE html>
<html lang="pt-PT">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Two Player Tales — Camila & Iara</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-outer: #120e1a;
      --bg-frame: #1b1724;
      --bg-panel: #221d2e;
      --border-soft: #3b334d;
      --accent-coral: #ff5b6e;
      --accent-pink: #ff8fb1;
      --accent-yellow: #f6d57a;
      --accent-red: #ff5c77;
      --text-main: #f5eff7;
      --text-muted: #9d90b3;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      height: 100%;
      background: radial-gradient(circle at 50% 0%, #272038 0%, var(--bg-outer) 75%);
      color: var(--text-main);
      font-family: 'VT323', monospace;
      overflow: hidden;
    }

    /* Aviso inicial para virar o telemóvel na horizontal */
    .landscape-gate {
      position: fixed;
      inset: 0;
      z-index: 999;
      background: rgba(14, 11, 22, 0.97);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      gap: 14px;
    }
    .landscape-gate.dismissed {
      display: none;
    }
    /* Reforça o aviso sempre que o telemóvel estiver na vertical */
    @media (orientation: portrait) {
      .landscape-gate.portrait-lock {
        display: flex !important;
      }
    }

    .phone-icon {
      width: 92px;
      height: 54px;
      border: 3px solid var(--accent-pink);
      border-radius: 10px;
      position: relative;
      box-shadow: 0 0 24px rgba(255, 143, 177, 0.25);
      animation: rotateHint 1.8s ease-in-out infinite;
    }
    .phone-icon::after {
      content: "";
      position: absolute;
      right: 7px;
      top: 50%;
      transform: translateY(-50%);
      width: 4px;
      height: 12px;
      border-radius: 2px;
      background: var(--accent-yellow);
    }
    @keyframes rotateHint {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(-12deg); }
    }
    .landscape-gate .tag {
      font-family: 'Press Start 2P', monospace;
      font-size: 8.5px;
      color: var(--accent-yellow);
      letter-spacing: 1px;
    }
    .landscape-gate h2 {
      font-family: 'Press Start 2P', monospace;
      font-size: 13px;
      line-height: 1.65;
      max-width: 380px;
    }
    .landscape-gate p {
      font-size: 20px;
      color: #d8cee8;
      max-width: 400px;
      line-height: 1.25;
    }

    .app-wrap {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 8px;
    }

    .console-shell {
      width: 100%;
      max-width: 920px;
      height: 100%;
      max-height: 520px;
      background: var(--bg-frame);
      border: 2px solid var(--border-soft);
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.7);
      display: grid;
      grid-template-rows: auto auto 1fr auto auto;
    }

    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 6px 14px;
      background: #14101c;
      border-bottom: 1px solid var(--border-soft);
      font-family: 'Press Start 2P', monospace;
      font-size: 7.5px;
      color: var(--text-muted);
    }
    .top-bar .brand { color: var(--text-main); }

    .hud {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 6px 14px;
      background: #1e1929;
      border-bottom: 1px solid var(--border-soft);
      gap: 10px;
    }
    .hud-block { display: flex; flex-direction: column; gap: 1px; }
    .hud-label { font-family: 'Press Start 2P', monospace; font-size: 6.5px; color: var(--text-muted); }
    .hud-name { font-size: 20px; line-height: 1; }
    .hud-center {
      text-align: center;
      font-family: 'Press Start 2P', monospace;
      font-size: 7.5px;
      color: var(--accent-yellow);
      line-height: 1.35;
    }
    .memories-hud {
      display: flex;
      align-items: center;
      gap: 4px;
      font-family: 'Press Start 2P', monospace;
      font-size: 7.5px;
    }

    .viewport {
      position: relative;
      width: 100%;
      height: 100%;
      min-height: 0;
      background: #231d30;
      overflow: hidden;
    }
    canvas {
      display: block;
      width: 100%;
      height: 100%;
      image-rendering: pixelated;
    }

    .overlay {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 14px;
      background: rgba(18, 14, 26, 0.86);
      z-index: 10;
    }
    .overlay.hidden { opacity: 0; pointer-events: none; }
    .overlay .level-tag { font-family: 'Press Start 2P', monospace; font-size: 7.5px; color: var(--accent-yellow); margin-bottom: 6px; }
    .overlay h1 { font-family: 'Press Start 2P', monospace; font-size: 16px; margin-bottom: 6px; }
    .overlay p { font-size: 19px; color: #dcd3eb; max-width: 440px; margin-bottom: 12px; line-height: 1.2; }
    .error-text { font-family: 'Press Start 2P', monospace; font-size: 11px; color: var(--accent-red); line-height: 1.65; margin-bottom: 10px; }
    .infinity-symbol { font-size: 42px; color: var(--accent-pink); margin-bottom: 2px; }

    .loading-bar-wrap { width: 220px; height: 12px; border: 2px solid var(--border-soft); background: #120e1a; padding: 2px; }
    .loading-bar-fill { height: 100%; width: 0%; background: var(--accent-pink); transition: width 0.15s linear; }

    .dialog-area {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 8px 14px;
      background: var(--bg-panel);
      border-top: 1px solid var(--border-soft);
      border-bottom: 1px solid var(--border-soft);
    }
    .dialog-tag { font-family: 'Press Start 2P', monospace; font-size: 7px; color: var(--accent-yellow); margin-bottom: 2px; }
    .dialog-msg { font-size: 19px; line-height: 1.15; }

    .btn-pixel {
      font-family: 'Press Start 2P', monospace;
      font-size: 8.5px;
      color: var(--text-main);
      background: #2c233f;
      border: 2px solid var(--border-soft);
      border-bottom: 4px solid #100c18;
      padding: 10px 15px;
      cursor: pointer;
      border-radius: 6px;
      white-space: nowrap;
    }
    .btn-pixel:active { transform: translateY(2px); border-bottom-width: 2px; }
    .btn-pixel.primary { border-color: var(--accent-pink); background: #3a2b4d; }

    /* Controles touch horizontais para telemóvel */
    .mobile-pad {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 14px;
      background: #15111f;
      gap: 12px;
      touch-action: manipulation;
    }
    .dpad-cluster {
      display: grid;
      grid-template-columns: 54px 54px 54px;
      grid-template-rows: 36px 36px;
      gap: 5px;
      align-items: center;
      justify-items: center;
    }
    .pad-btn {
      width: 100%;
      height: 100%;
      font-family: 'Press Start 2P', monospace;
      font-size: 12px;
      color: var(--text-main);
      background: #261f38;
      border: 2px solid var(--border-soft);
      border-bottom: 3px solid #0d0a13;
      border-radius: 7px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .pad-btn.empty { visibility: hidden; pointer-events: none; }
    .pad-btn:active, .pad-btn.pressed {
      transform: translateY(2px);
      border-bottom-width: 1px;
      border-color: var(--accent-pink);
      background: #3a2c54;
    }
    .jump-btn {
      width: 112px;
      height: 76px;
      font-family: 'Press Start 2P', monospace;
      font-size: 9.5px;
      line-height: 1.45;
      color: #fff;
      background: linear-gradient(180deg, #ff6c7c 0%, #d94358 100%);
      border: 2px solid #ff9cb0;
      border-bottom: 4px solid #7d1d2b;
      border-radius: 12px;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
    }
    .jump-btn:active, .jump-btn.pressed { transform: translateY(2px); border-bottom-width: 2px; }
  </style>
</head>
<body>

  <!-- Aviso inicial para virar o telemóvel na horizontal -->
  <div class="landscape-gate portrait-lock" id="landscapeGate">
    <div class="tag">MODO TELEMÓVEL · HORIZONTAL</div>
    <div class="phone-icon"></div>
    <h2>Vira o telemóvel na horizontal para jogar</h2>
    <p>Esta aventura foi feita para o ecrã deitado, com setinhas grandes para andar, subir e saltar.</p>
    <button class="btn-pixel primary" id="rotateOkBtn">ENTENDI, CONTINUAR</button>
  </div>

  <div class="app-wrap">
    <div class="console-shell">
      <div class="top-bar">
        <span class="brand">TWO PLAYER TALES</span>
        <span>CAMILA → IARA</span>
      </div>

      <div class="hud">
        <div class="hud-block">
          <span class="hud-label">PLAYER 1</span>
          <span class="hud-name">Camila</span>
        </div>
        <div class="hud-center" id="hudLevel">LV. 01 · O COMEÇO</div>
        <div class="hud-block" style="align-items: flex-end;">
          <span class="hud-label">MEMÓRIAS</span>
          <div class="memories-hud">
            <span id="memCount">0</span> / <span id="memTotal">5</span>
            <span style="color: var(--accent-red);">♥</span>
          </div>
        </div>
      </div>

      <div class="viewport">
        <canvas id="gameCanvas" width="800" height="360"></canvas>

        <div class="overlay" id="startOverlay">
          <div class="level-tag">LEVEL 01 · O COMEÇO</div>
          <h1>CAMILA → IARA</h1>
          <p>Usa as setinhas para ir até à Iara, apanhar memórias e saltar os obstáculos.</p>
          <button class="btn-pixel primary" id="startBtn">INICIAR PARTIDA</button>
        </div>

        <div class="overlay hidden" id="loadingOverlay">
          <div class="level-tag">A PREPARAR A PRÓXIMA AVENTURA</div>
          <h1>A carregar nível final...</h1>
          <div class="loading-bar-wrap"><div class="loading-bar-fill" id="loadingFill"></div></div>
        </div>

        <div class="overlay hidden" id="errorOverlay">
          <div class="level-tag">UM MOMENTO...</div>
          <div class="error-text">ERRO:<br />NÍVEL FINAL NÃO ENCONTRADO</div>
          <button class="btn-pixel primary" id="errorContinueBtn">CONTINUAR</button>
        </div>

        <div class="overlay hidden" id="infinityOverlay">
          <div class="level-tag">NOVO NÍVEL DESBLOQUEADO</div>
          <div class="infinity-symbol">∞</div>
          <h1>Continuar juntas</h1>
          <p>Não sei quantos níveis nos esperam, mas espero continuar a jogar todos contigo.</p>
          <button class="btn-pixel primary" id="finalBtn">♥ CONTINUAR ♥</button>
        </div>
      </div>

      <div class="dialog-area">
        <div>
          <div class="dialog-tag" id="dialogTag">SEGUE O CAMINHO</div>
          <div class="dialog-msg" id="dialogMsg">Usa ← → para andar, ↑ ↓ na trilha e SALTAR para pular.</div>
        </div>
        <button class="btn-pixel primary" id="actionBtn" style="display: none;">CONTINUAR →</button>
      </div>

      <div class="mobile-pad">
        <div class="dpad-cluster">
          <div class="pad-btn empty"></div>
          <button class="pad-btn" id="btnUp" aria-label="Subir">↑</button>
          <div class="pad-btn empty"></div>
          <button class="pad-btn" id="btnLeft" aria-label="Esquerda">←</button>
          <button class="pad-btn" id="btnDown" aria-label="Descer">↓</button>
          <button class="pad-btn" id="btnRight" aria-label="Direita">→</button>
        </div>

        <button class="jump-btn" id="btnJump" aria-label="Saltar">
          <span>↑</span>
          <span>SALTAR</span>
        </button>
      </div>
    </div>
  </div>

  <script>
    window.CONFIG = {
      player1: { name: 'Camila', skinColor: '#f2c8b0', primaryColor: '#8fb8ff', hairColor: '#3d2824', sweaterAccent: '#cfe0ff' },
      player2: { name: 'Iara', skinColor: '#d9a98e', primaryColor: '#ff8fb1', hairColor: '#1d1720', sweaterAccent: '#f2e9e4' }
    };

    const landscapeGate = document.getElementById('landscapeGate');
    document.getElementById('rotateOkBtn').addEventListener('click', () => {
      landscapeGate.classList.add('dismissed');
    });

    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    const startOverlay = document.getElementById('startOverlay');
    const loadingOverlay = document.getElementById('loadingOverlay');
    const errorOverlay = document.getElementById('errorOverlay');
    const infinityOverlay = document.getElementById('infinityOverlay');
    const loadingFill = document.getElementById('loadingFill');

    const startBtn = document.getElementById('startBtn');
    const errorContinueBtn = document.getElementById('errorContinueBtn');
    const finalBtn = document.getElementById('finalBtn');
    const actionBtn = document.getElementById('actionBtn');

    const dialogTag = document.getElementById('dialogTag');
    const dialogMsg = document.getElementById('dialogMsg');
    const memCountEl = document.getElementById('memCount');
    const memTotalEl = document.getElementById('memTotal');
    const hudLevel = document.getElementById('hudLevel');

    const WORLD_WIDTH = 2650;
    const LANE_MIN = 258;
    const LANE_MAX = 304;
    const GRAVITY = 0.65;
    const JUMP_FORCE = -11.6;

    let gameState = 'START';
    let cameraX = 0;
    let time = 0;

    const keys = { left: false, right: false, up: false, down: false, jump: false };

    const player = { x: 110, laneY: 282, jumpOffset: 0, vy: 0, w: 26, h: 44, vx: 0, speed: 3.5, onGround: true, facing: 1 };
    const iara = { x: 2420, laneY: 282 };

    const memories = [
      { x: 520, laneY: 274, collected: false, color: '#ff8fb1', tag: 'MEMÓRIA · O teu abraço', msg: 'Efeito obtido: +100 de tranquilidade.' },
      { x: 980, laneY: 294, collected: false, color: '#f6d57a', tag: 'MEMÓRIA · As tuas piadas', msg: 'Habilidade desbloqueada: tornar qualquer dia leve.' },
      { x: 1450, laneY: 278, collected: false, color: '#b5a1ff', tag: 'DESAFIO SUPERADO', msg: 'Obstáculo vencido! Tentar contigo vale sempre a pena.' },
      { x: 1850, laneY: 298, collected: false, color: '#ff5c77', tag: 'MEMÓRIA · O teu jeito', msg: 'Item raro. Probabilidade de encontrar igual: 0,001%.' },
      { x: 2180, laneY: 282, collected: false, color: '#9be7d8', tag: 'MEMÓRIA · Os nossos momentos', msg: 'Guardado nas lembranças favoritas.' }
    ];
    memTotalEl.textContent = memories.length;

    const obstacles = [
      { x: 1320, laneY: 282, w: 30, h: 24 },
      { x: 1730, laneY: 284, w: 34, h: 26 }
    ];
    const signs = [
      { x: 340, text: 'CAMILA →' },
      { x: 820, text: 'PLAYER 2 →' },
      { x: 1620, text: 'FALTA POUCO ♥' }
    ];

    let particles = [];
    function spawnHearts(x, y, count = 14) {
      for (let i = 0; i < count; i++) {
        particles.push({
          x: x + (Math.random() - 0.5) * 60,
          y: y + (Math.random() - 0.5) * 20,
          vx: (Math.random() - 0.5) * 1.4,
          vy: -1.1 - Math.random() * 1.8,
          life: 60 + Math.random() * 55,
          color: ['#ff8fb1', '#ff5c77', '#f6d57a', '#fff'][Math.floor(Math.random() * 4)],
          size: 4 + Math.random() * 3
        });
      }
    }

    function setDialog(tag, msg, showAction = false) {
      dialogTag.textContent = tag;
      dialogMsg.textContent = msg;
      actionBtn.style.display = showAction ? 'inline-block' : 'none';
    }

    window.addEventListener('keydown', (e) => {
      if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = true;
      if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = true;
      if (e.code === 'ArrowUp' || e.code === 'KeyW') { e.preventDefault(); keys.up = true; }
      if (e.code === 'ArrowDown' || e.code === 'KeyS') { e.preventDefault(); keys.down = true; }
      if (e.code === 'Space') { e.preventDefault(); keys.jump = true; }
    });
    window.addEventListener('keyup', (e) => {
      if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
      if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
      if (e.code === 'ArrowUp' || e.code === 'KeyW') keys.up = false;
      if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.down = false;
      if (e.code === 'Space') keys.jump = false;
    });

    function bindTouch(id, key) {
      const el = document.getElementById(id);
      const down = (e) => { e.preventDefault(); keys[key] = true; el.classList.add('pressed'); };
      const up = (e) => { e.preventDefault(); keys[key] = false; el.classList.remove('pressed'); };
      el.addEventListener('pointerdown', down);
      el.addEventListener('pointerup', up);
      el.addEventListener('pointerleave', up);
      el.addEventListener('pointercancel', up);
    }
    bindTouch('btnLeft', 'left');
    bindTouch('btnRight', 'right');
    bindTouch('btnUp', 'up');
    bindTouch('btnDown', 'down');
    bindTouch('btnJump', 'jump');

    startBtn.addEventListener('click', () => {
      startOverlay.classList.add('hidden');
      gameState = 'PLAYING';
      setDialog('SEGUE O CAMINHO', 'Usa ← → para andar, ↑ ↓ na trilha e SALTAR para pular.');
    });

    actionBtn.addEventListener('click', () => {
      if (gameState !== 'MET') return;
      gameState = 'LOADING';
      actionBtn.style.display = 'none';
      loadingOverlay.classList.remove('hidden');
      let progress = 0;
      const timer = setInterval(() => {
        progress += Math.random() * 18 + 8;
        if (progress >= 92) {
          progress = 92;
          loadingFill.style.width = progress + '%';
          clearInterval(timer);
          setTimeout(() => {
            loadingOverlay.classList.add('hidden');
            errorOverlay.classList.remove('hidden');
            gameState = 'ERROR';
          }, 550);
        } else {
          loadingFill.style.width = progress + '%';
        }
      }, 170);
    });

    errorContinueBtn.addEventListener('click', () => {
      errorOverlay.classList.add('hidden');
      infinityOverlay.classList.remove('hidden');
      gameState = 'INFINITY';
    });

    finalBtn.addEventListener('click', () => {
      infinityOverlay.classList.add('hidden');
      gameState = 'ENDED';
      hudLevel.textContent = 'LV. ∞ · JUNTAS';
      setDialog('CONTINUAR JUNTAS', 'A minha aventura favorita será sempre contigo. Com amor, Camila ♥', false);
      spawnHearts(iara.x - cameraX, iara.y - 40, 28);
    });

    function drawCharacter(x, laneY, jumpOffset, cfg, isMoving, facing, isIara = false) {
      const y = laneY - 44 + jumpOffset;
      ctx.save();
      ctx.translate(Math.round(x), Math.round(y));
      if (facing === -1) { ctx.translate(26, 0); ctx.scale(-1, 1); }

      const bob = isMoving && jumpOffset === 0 ? Math.sin(time * 0.25) * 2 : 0;
      ctx.fillStyle = 'rgba(0, 0, 0, 0.28)';
      ctx.fillRect(3, 42 - jumpOffset, 20, 4);

      const legOffset = isMoving ? Math.sin(time * 0.25) * 4 : 0;
      ctx.fillStyle = '#283149';
      ctx.fillRect(6, 30, 5, 13 + legOffset * 0.3);
      ctx.fillRect(15, 30, 5, 13 - legOffset * 0.3);

      ctx.fillStyle = '#1b1424';
      ctx.fillRect(5, 41, 7, 3);
      ctx.fillRect(14, 41, 7, 3);

      ctx.fillStyle = cfg.primaryColor;
      ctx.fillRect(5, 17 + bob, 16, 14);
      if (isIara && cfg.sweaterAccent) {
        ctx.fillStyle = cfg.sweaterAccent;
        ctx.fillRect(7, 22 + bob, 12, 3);
        ctx.fillRect(9, 27 + bob, 8, 2);
      }

      ctx.fillStyle = cfg.skinColor;
      ctx.fillRect(2, 19 + bob, 3, 9);
      ctx.fillRect(21, 19 + bob, 3, 9);

      ctx.fillStyle = cfg.skinColor;
      ctx.fillRect(5, 3 + bob, 16, 14);

      ctx.fillStyle = cfg.hairColor;
      ctx.fillRect(4, 1 + bob, 18, 6);
      if (isIara) {
        ctx.fillRect(2, 4 + bob, 4, 21);
        ctx.fillRect(20, 4 + bob, 4, 16);
      } else {
        ctx.fillRect(3, 4 + bob, 3, 10);
      }

      ctx.fillStyle = '#1e1629';
      ctx.fillRect(10, 9 + bob, 2, 3);
      ctx.fillRect(16, 9 + bob, 2, 3);
      ctx.fillStyle = '#ff8fb1';
      ctx.fillRect(8, 12 + bob, 3, 2);
      ctx.fillRect(17, 12 + bob, 3, 2);
      ctx.restore();
    }

    function drawHeartPixel(x, y, size, color) {
      ctx.fillStyle = color;
      const s = size / 4;
      const pts = [
        [1,0],[2,0],[4,0],[5,0],[0,1],[1,1],[2,1],[3,1],[4,1],[5,1],[6,1],
        [0,2],[1,2],[2,2],[3,2],[4,2],[5,2],[6,2],[1,3],[2,3],[3,3],[4,3],[5,3],
        [2,4],[3,4],[4,4],[3,5]
      ];
      pts.forEach(([px, py]) => ctx.fillRect(x + px * s - 3 * s, y + py * s - 3 * s, s + 0.5, s + 0.5));
    }

    function drawCat(x, y) {
      const cx = Math.round(x - cameraX);
      const wag = Math.sin(time * 0.08) * 3;
      ctx.fillStyle = '#f6eff5';
      ctx.fillRect(cx, y + 4, 16, 9);
      ctx.fillRect(cx + 10, y - 3, 9, 8);
      ctx.fillRect(cx + 10, y - 6, 3, 3);
      ctx.fillRect(cx + 16, y - 6, 3, 3);
      ctx.fillStyle = '#241d33';
      ctx.fillRect(cx + 16, y, 2, 2);
      ctx.fillStyle = '#f6eff5';
      ctx.fillRect(cx - 4, y + 2 + wag * 0.5, 5, 3);
    }

    function drawBackground() {
      const grad = ctx.createLinearGradient(0, 0, 0, 265);
      grad.addColorStop(0, '#3e2d52');
      grad.addColorStop(0.55, '#6e4e73');
      grad.addColorStop(1, '#c88fa5');
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, canvas.width, 265);

      ctx.fillStyle = '#ffe9d6';
      ctx.beginPath();
      ctx.arc(640, 72, 24, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = '#4f8c67';
      ctx.fillRect(0, 255, canvas.width, 16);
      ctx.fillStyle = '#3b6e50';
      ctx.fillRect(0, 271, canvas.width, 46);
      ctx.fillStyle = '#3b2b2c';
      ctx.fillRect(0, 317, canvas.width, canvas.height - 317);
    }

    function update() {
      time++;
      if (gameState === 'PLAYING') {
        player.vx = 0;
        if (keys.left) { player.vx = -player.speed; player.facing = -1; }
        if (keys.right) { player.vx = player.speed; player.facing = 1; }
        if (keys.up) player.laneY = Math.max(LANE_MIN, player.laneY - 1.6);
        if (keys.down) player.laneY = Math.min(LANE_MAX, player.laneY + 1.6);

        if (keys.jump && player.onGround) { player.vy = JUMP_FORCE; player.onGround = false; }

        player.x += player.vx;
        player.vy += GRAVITY;
        player.jumpOffset += player.vy;
        if (player.jumpOffset >= 0) { player.jumpOffset = 0; player.vy = 0; player.onGround = true; }

        if (player.x < 20) player.x = 20;
        if (player.x > iara.x - 28) player.x = iara.x - 28;

        obstacles.forEach(ob => {
          const hitX = player.x + player.w > ob.x && player.x < ob.x + ob.w;
          const hitLane = Math.abs(player.laneY - ob.laneY) < 16;
          if (hitX && hitLane && player.jumpOffset > -20) {
            if (player.vx > 0) player.x = ob.x - player.w;
            else if (player.vx < 0) player.x = ob.x + ob.w;
          }
        });

        memories.forEach(m => {
          if (m.collected) return;
          if (Math.hypot((player.x + player.w / 2) - m.x, (player.laneY - 22 + player.jumpOffset) - (m.laneY - 38)) < 42) {
            m.collected = true;
            memCountEl.textContent = memories.filter(x => x.collected).length;
            setDialog(m.tag, m.msg, false);
            spawnHearts(m.x - cameraX, m.laneY - 38, 10);
          }
        });

        if (Math.abs(player.x - iara.x) < 42 && Math.abs(player.laneY - iara.laneY) < 28) {
          gameState = 'MET';
          player.vx = 0;
          spawnHearts(iara.x - cameraX - 10, iara.laneY - 40, 22);
          setDialog('PLAYER 2 ENCONTRADA · Iara', 'Passei todo este tempo à tua procura. E estavas bem aqui.', true);
        }

        const targetCam = player.x - canvas.width * 0.35;
        cameraX += (targetCam - cameraX) * 0.1;
        cameraX = Math.max(0, Math.min(WORLD_WIDTH - canvas.width, cameraX));
      }

      if (gameState === 'ENDED' && time % 14 === 0) spawnHearts((player.x + iara.x) / 2 - cameraX, iara.laneY - 58, 2);
      particles = particles.filter(p => p.life > 0);
      particles.forEach(p => { p.x += p.vx; p.y += p.vy; p.life--; });
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      drawBackground();

      signs.forEach(s => {
        const sx = s.x - cameraX;
        ctx.fillStyle = '#d4b499';
        ctx.fillRect(sx, 212, 64, 22);
        ctx.fillStyle = '#2b1c19';
        ctx.font = '12px VT323';
        ctx.textAlign = 'center';
        ctx.fillText(s.text, sx + 32, 227);
      });

      const renderables = [
        { y: 282, draw: () => drawCat(435, 268) },
        ...obstacles.map(ob => ({
          y: ob.laneY,
          draw: () => {
            ctx.fillStyle = '#5a4d66';
            ctx.fillRect(ob.x - cameraX, ob.laneY - ob.h, ob.w, ob.h);
            ctx.fillStyle = '#786787';
            ctx.fillRect(ob.x - cameraX + 2, ob.laneY - ob.h + 2, ob.w - 4, 8);
          }
        })),
        ...memories.filter(m => !m.collected).map(m => ({
          y: m.laneY,
          draw: () => drawHeartPixel(m.x - cameraX, m.laneY - 38 + Math.sin(time * 0.08 + m.x) * 6, 16, m.color)
        })),
        {
          y: iara.laneY,
          draw: () => {
            drawCharacter(iara.x - cameraX, iara.laneY, 0, window.CONFIG.player2, false, -1, true);
            ctx.fillStyle = '#fff';
            ctx.font = '14px VT323';
            ctx.textAlign = 'center';
            ctx.fillText('Iara', iara.x - cameraX + 13, iara.laneY - 54);
          }
        },
        {
          y: player.laneY,
          draw: () => {
            const moving = Math.abs(player.vx) > 0.1 || keys.up || keys.down;
            drawCharacter(player.x - cameraX, player.laneY, player.jumpOffset, window.CONFIG.player1, moving, player.facing, false);
          }
        }
      ];

      renderables.sort((a, b) => a.y - b.y).forEach(r => r.draw());

      if (gameState !== 'START' && gameState !== 'PLAYING') {
        drawHeartPixel((player.x + iara.x) / 2 - cameraX + 13, iara.laneY - 70 + Math.sin(time * 0.1) * 4, 18, '#ff5c77');
      }

      particles.forEach(p => {
        ctx.globalAlpha = Math.max(0, p.life / 80);
        drawHeartPixel(p.x, p.y, p.size * 2, p.color);
      });
      ctx.globalAlpha = 1;
    }

    (function loop() { update(); draw(); requestAnimationFrame(loop); })();
  </script>
</body>
</html>
