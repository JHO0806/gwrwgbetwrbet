<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>그랜드마스터 체스 스튜디오 - Alpha-Beta Engine</title>
<style>
  :root {
    --bg-main: #0c1017;
    --bg-panel: #151c29;
    --bg-card: #1d2738;
    --border-subtle: #2b384e;
    --border-gold: #d4a843;
    --text-primary: #f1f5f9;
    --text-secondary: #94a3b8;
    --accent-gold: #eab308;
    --accent-blue: #38bdf8;
    --accent-green: #22c55e;
    --accent-red: #ef4444;
    --sq-light: #ebecd0;
    --sq-dark: #779556;
    --sq-last-light: #f5f682;
    --sq-last-dark: #b9ca43;
    --sq-check: #eb5757;
  }

  * {
    box-sizing: border-box;
    user-select: none;
  }

  body {
    margin: 0;
    min-height: 100vh;
    background: radial-gradient(circle at top, #182235 0%, var(--bg-main) 72%);
    color: var(--text-primary);
    font-family: 'Segoe UI', 'Malgun Gothic', -apple-system, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 14px;
  }

  .app-header {
    width: 100%;
    max-width: 1060px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 12px;
    padding: 10px 16px;
    background: var(--bg-panel);
    border: 1px solid var(--border-subtle);
    border-radius: 14px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.45);
  }

  .brand-block {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .brand-badge {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    background: linear-gradient(135deg, #facc15, #b45309);
    color: #0f172a;
    font-size: 20px;
    font-weight: 900;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 12px rgba(234, 179, 8, 0.35);
  }

  .brand-title {
    font-size: 17px;
    font-weight: 800;
    margin: 0;
    letter-spacing: -0.2px;
  }

  .brand-sub {
    font-size: 11.5px;
    color: var(--text-secondary);
    margin: 1px 0 0;
  }

  .toolbar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
  }

  .ctrl-group {
    display: flex;
    align-items: center;
    gap: 6px;
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-radius: 9px;
    padding: 4px 8px;
    font-size: 12px;
  }

  .ctrl-group label {
    color: var(--text-secondary);
    font-weight: 600;
  }

  select, button.btn {
    background: #243147;
    color: var(--text-primary);
    border: 1px solid #394b6b;
    border-radius: 7px;
    padding: 5px 10px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.14s ease, transform 0.08s ease;
  }

  select:hover, button.btn:hover {
    background: #2f405c;
  }

  button.btn:active {
    transform: scale(0.97);
  }

  button.btn.primary {
    background: linear-gradient(180deg, #eab308, #ca8a04);
    color: #0f172a;
    border-color: #fde047;
  }

  button.btn.primary:hover {
    filter: brightness(1.05);
  }

  .main-grid {
    width: 100%;
    max-width: 1060px;
    display: grid;
    grid-template-columns: 28px 560px minmax(280px, 1fr);
    gap: 14px;
    align-items: start;
  }

  @media (max-width: 960px) {
    .main-grid {
      grid-template-columns: 24px 1fr;
    }
    .side-panel {
      grid-column: 1 / -1;
    }
  }

  /* 좌측 실시간 형세 평가 바 */
  .eval-bar-shell {
    width: 24px;
    height: 560px;
    background: #1e293b;
    border: 1px solid #334155;
    border-radius: 6px;
    overflow: hidden;
    position: relative;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.6);
  }

  @media (max-width: 960px) {
    .eval-bar-shell {
      height: auto;
      aspect-ratio: 1 / 1;
    }
  }

  .eval-white-fill {
    width: 100%;
    height: 50%;
    background: linear-gradient(180deg, #f8fafc, #cbd5e1);
    transition: height 0.25s ease;
  }

  .eval-center-mark {
    position: absolute;
    left: 0;
    right: 0;
    top: 50%;
    height: 2px;
    background: rgba(234, 179, 8, 0.85);
    pointer-events: none;
  }

  /* 보드 래퍼 */
  .board-container {
    position: relative;
    width: 100%;
    max-width: 560px;
    aspect-ratio: 1 / 1;
    border-radius: 10px;
    overflow: hidden;
    border: 3px solid #334155;
    box-shadow: 0 18px 42px rgba(0, 0, 0, 0.65);
  }

  canvas#chessBoard {
    display: block;
    width: 100%;
    height: 100%;
    cursor: pointer;
  }

  /* 우측 사이드 패널 */
  .side-panel {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .panel-card {
    background: var(--bg-panel);
    border: 1px solid var(--border-subtle);
    border-radius: 12px;
    padding: 12px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
  }

  .status-banner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    margin-bottom: 8px;
  }

  .turn-pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-size: 13px;
    font-weight: 800;
    padding: 4px 10px;
    border-radius: 999px;
    background: var(--bg-card);
    border: 1px solid #3b4d6b;
  }

  .eval-readout {
    font-size: 13px;
    font-weight: 900;
    font-variant-numeric: tabular-nums;
    color: var(--accent-gold);
  }

  .status-detail {
    font-size: 12px;
    color: var(--text-secondary);
    line-height: 1.4;
    min-height: 18px;
  }

  .captured-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 14px;
    min-height: 22px;
    padding: 4px 6px;
    border-radius: 6px;
    background: rgba(15, 23, 42, 0.55);
    margin-top: 6px;
  }

  .captured-row span.label {
    font-size: 11px;
    color: var(--text-secondary);
    font-weight: 700;
  }

  .engine-stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
    margin-top: 8px;
  }

  .mini-stat {
    background: var(--bg-card);
    border: 1px solid #2a3952;
    border-radius: 8px;
    padding: 6px;
    text-align: center;
  }

  .mini-stat .k {
    display: block;
    font-size: 10px;
    color: var(--text-secondary);
  }

  .mini-stat .v {
    display: block;
    font-size: 12px;
    font-weight: 800;
    color: var(--text-primary);
    margin-top: 2px;
    font-variant-numeric: tabular-nums;
  }

  .move-list-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 6px;
    font-size: 12px;
    font-weight: 800;
    color: var(--text-secondary);
  }

  .move-log {
    height: 185px;
    overflow-y: auto;
    background: #0d121b;
    border: 1px solid #263349;
    border-radius: 8px;
    padding: 6px;
    font-family: 'Consolas', 'Courier New', monospace;
    font-size: 12px;
  }

  .move-pair {
    display: grid;
    grid-template-columns: 34px 1fr 1fr;
    gap: 4px;
    padding: 2px 4px;
    border-radius: 4px;
  }

  .move-pair:nth-child(odd) {
    background: rgba(30, 41, 59, 0.35);
  }

  .move-num {
    color: #64748b;
  }

  .move-token {
    padding: 1px 5px;
    border-radius: 4px;
    cursor: pointer;
    color: #e2e8f0;
  }

  .move-token:hover {
    background: #334155;
  }

  .move-token.current {
    background: #eab308;
    color: #0f172a;
    font-weight: 800;
  }

  .action-row {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 8px;
  }

  /* 프로모션 선택 모달 */
  .promo-modal {
    position: absolute;
    inset: 0;
    background: rgba(8, 12, 20, 0.78);
    display: none;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    z-index: 20;
  }

  .promo-modal.active {
    display: flex;
  }

  .promo-box {
    background: var(--bg-panel);
    border: 2px solid var(--accent-gold);
    border-radius: 14px;
    padding: 16px;
    text-align: center;
    box-shadow: 0 16px 36px rgba(0, 0, 0, 0.75);
  }

  .promo-choices {
    display: flex;
    gap: 10px;
    margin-top: 12px;
  }

  .promo-btn {
    width: 64px;
    height: 64px;
    font-size: 36px;
    border-radius: 12px;
    border: 2px solid #475569;
    background: #1e293b;
    color: #ffffff;
    cursor: pointer;
  }

  .promo-btn:hover {
    border-color: var(--accent-gold);
    background: #334155;
  }

  textarea.pgn-box {
    width: 100%;
    height: 66px;
    margin-top: 8px;
    background: #0d121b;
    color: #cbd5e1;
    border: 1px solid #263349;
    border-radius: 8px;
    padding: 6px;
    font-family: monospace;
    font-size: 11px;
    resize: none;
  }
</style>
</head>
<body>

<header class="app-header">
  <div class="brand-block">
    <div class="brand-badge">♔</div>
    <div>
      <h1 class="brand-title">그랜드마스터 체스 스튜디오</h1>
      <p class="brand-sub">알파-베타 탐색 · 앙파상/캐슬링/프로모션 · 히트맵 &amp; PGN 기보</p>
    </div>
  </div>

  <div class="toolbar">
    <div class="ctrl-group">
      <label for="modeSelect">모드</label>
      <select id="modeSelect">
        <option value="ai_black">1인 (백 vs AI 흑)</option>
        <option value="ai_white">1인 (AI 백 vs 흑)</option>
        <option value="pvp">2인 대전</option>
      </select>
    </div>

    <div class="ctrl-group">
      <label for="depthSelect">AI 깊이</label>
      <select id="depthSelect">
        <option value="2">Lv.1 (깊이 2)</option>
        <option value="3" selected>Lv.2 (깊이 3)</option>
        <option value="4">Lv.3 (깊이 4)</option>
      </select>
    </div>

    <div class="ctrl-group">
      <label for="themeSelect">보드 테마</label>
      <select id="themeSelect">
        <option value="classic">클래식 올리브</option>
        <option value="walnut">월넛 우드</option>
        <option value="ocean">오션 슬레이트</option>
      </select>
    </div>

    <button id="flipBtn" class="btn" title="보드 회전">⇅ 회전</button>
    <button id="hintBtn" class="btn" title="추천 수">💡 힌트</button>
    <button id="soundBtn" class="btn" title="사운드">🔊</button>
    <button id="newGameBtn" class="btn primary">새 게임</button>
  </div>
</header>

<main class="main-grid">
  <div class="eval-bar-shell" title="백/흑 형세 평가 바">
    <div id="evalWhiteFill" class="eval-white-fill"></div>
    <div class="eval-center-mark"></div>
  </div>

  <div class="board-container">
    <canvas id="chessBoard" width="560" height="560"></canvas>

    <div id="promoModal" class="promo-modal">
      <div class="promo-box">
        <div style="font-size:14px;font-weight:800;">승진(프로모션) 기물 선택</div>
        <div class="promo-choices">
          <button class="promo-btn" data-promo="q">♕</button>
          <button class="promo-btn" data-promo="r">♖</button>
          <button class="promo-btn" data-promo="b">♗</button>
          <button class="promo-btn" data-promo="n">♘</button>
        </div>
      </div>
    </div>
  </div>

  <aside class="side-panel">
    <div class="panel-card">
      <div class="status-banner">
        <span id="turnBadge" class="turn-pill">⚪ 백 차례</span>
        <span id="evalText" class="eval-readout">+0.0</span>
      </div>
      <div id="statusText" class="status-detail">기물을 클릭하거나 드래그하여 이동하세요.</div>

      <div class="captured-row">
        <span class="label">백이 잡은 기물</span>
        <span id="capByWhite">-</span>
      </div>
      <div class="captured-row">
        <span class="label">흑이 잡은 기물</span>
        <span id="capByBlack">-</span>
      </div>

      <div class="engine-stats">
        <div class="mini-stat"><span class="k">탐색 노드</span><span id="statNodes" class="v">0</span></div>
        <div class="mini-stat"><span class="k">사고 시간</span><span id="statTime" class="v">0ms</span></div>
        <div class="mini-stat"><span class="k">최선 수</span><span id="statBest" class="v">-</span></div>
      </div>
    </div>

    <div class="panel-card">
      <div class="move-list-header">
        <span>기보 (SAN)</span>
        <label style="display:inline-flex;align-items:center;gap:4px;cursor:pointer;font-weight:600;">
          <input id="heatmapToggle" type="checkbox"> 공격맵
        </label>
      </div>
      <div id="moveLog" class="move-log"></div>

      <div class="action-row">
        <button id="undoBtn" class="btn">↶ 무르기</button>
        <button id="copyPgnBtn" class="btn">📋 PGN 복사</button>
      </div>
      <textarea id="pgnOutput" class="pgn-box" readonly placeholder="대국 기보(PGN)가 여기에 표시됩니다."></textarea>
    </div>
  </aside>
</main>

<script>
/**
 * ============================================================================
 * 그랜드마스터 체스 스튜디오
 * ============================================================================
 * 0x88 / 8x8 좌표 체계:
 * - rank 0 = 8랭크(흑 진영 상단), rank 7 = 1랭크(백 진영 하단)
 * - file 0..7 = a..h
 * - piece 코드: 'P','N','B','R','Q','K' (대문자=백, 소문자=흑)
 * ============================================================================
 */

const FILES = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'];
const RANKS = ['8', '7', '6', '5', '4', '3', '2', '1'];

const GLYPHS = {
  K: '♔', Q: '♕', R: '♖', B: '♗', N: '♘', P: '♙',
  k: '♚', q: '♛', r: '♜', b: '♝', n: '♞', p: '♟'
};

const PIECE_VALUES = {
  p: 100,
  n: 320,
  b: 330,
  r: 500,
  q: 900,
  k: 20000
};

const THEMES = {
  classic: { light: '#ebecd0', dark: '#779556', lastL: '#f5f682', lastD: '#b9ca43', coordL: '#779556', coordD: '#ebecd0' },
  walnut:  { light: '#f0d9b5', dark: '#b58863', lastL: '#f7ec79', lastD: '#dac34b', coordL: '#b58863', coordD: '#f0d9b5' },
  ocean:   { light: '#dee3e6', dark: '#8ca2ad', lastL: '#f9e784', lastD: '#c2be55', coordL: '#8ca2ad', coordD: '#dee3e6' }
};

// 위치 평가 테이블 (백 기준 rank 0=상단 -> rank 7=하단; 흑은 7 - r로 대칭 적용)
const PST = {
  p: [
    [  0,   0,   0,   0,   0,   0,   0,   0],
    [ 50,  50,  50,  50,  50,  50,  50,  50],
    [ 10,  10,  20,  30,  30,  20,  10,  10],
    [  5,   5,  10,  25,  25,  10,   5,   5],
    [  0,   0,   0,  20,  20,   0,   0,   0],
    [  5,  -5, -10,   0,   0, -10,  -5,   5],
    [  5,  10,  10, -20, -20,  10,  10,   5],
    [  0,   0,   0,   0,   0,   0,   0,   0]
  ],
  n: [
    [-50, -40, -30, -30, -30, -30, -40, -50],
    [-40, -20,   0,   0,   0,   0, -20, -40],
    [-30,   0,  10,  15,  15,  10,   0, -30],
    [-30,   5,  15,  20,  20,  15,   5, -30],
    [-30,   0,  15,  20,  20,  15,   0, -30],
    [-30,   5,  10,  15,  15,  10,   5, -30],
    [-40, -20,   0,   5,   5,   0, -20, -40],
    [-50, -40, -30, -30, -30, -30, -40, -50]
  ],
  b: [
    [-20, -10, -10, -10, -10, -10, -10, -20],
    [-10,   0,   0,   0,   0,   0,   0, -10],
    [-10,   0,   5,  10,  10,   5,   0, -10],
    [-10,   5,   5,  10,  10,   5,   5, -10],
    [-10,   0,  10,  10,  10,  10,   0, -10],
    [-10,  10,  10,  10,  10,  10,  10, -10],
    [-10,   5,   0,   0,   0,   0,   5, -10],
    [-20, -10, -10, -10, -10, -10, -10, -20]
  ],
  r: [
    [  0,   0,   0,   0,   0,   0,   0,   0],
    [  5,  10,  10,  10,  10,  10,  10,   5],
    [ -5,   0,   0,   0,   0,   0,   0,  -5],
    [ -5,   0,   0,   0,   0,   0,   0,  -5],
    [ -5,   0,   0,   0,   0,   0,   0,  -5],
    [ -5,   0,   0,   0,   0,   0,   0,  -5],
    [ -5,   0,   0,   0,   0,   0,   0,  -5],
    [  0,   0,   0,   5,   5,   0,   0,   0]
  ],
  q: [
    [-20, -10, -10,  -5,  -5, -10, -10, -20],
    [-10,   0,   0,   0,   0,   0,   0, -10],
    [-10,   0,   5,   5,   5,   5,   0, -10],
    [ -5,   0,   5,   5,   5,   5,   0,  -5],
    [  0,   0,   5,   5,   5,   5,   0,  -5],
    [-10,   5,   5,   5,   5,   5,   0, -10],
    [-10,   0,   5,   0,   0,   0,   0, -10],
    [-20, -10, -10,  -5,  -5, -10, -10, -20]
  ],
  k: [
    [-30, -40, -40, -50, -50, -40, -40, -30],
    [-30, -40, -40, -50, -50, -40, -40, -30],
    [-30, -40, -40, -50, -50, -40, -40, -30],
    [-30, -40, -40, -50, -50, -40, -40, -30],
    [-20, -30, -30, -40, -40, -30, -30, -20],
    [-10, -20, -20, -20, -20, -20, -20, -10],
    [ 20,  20,   0,   0,   0,   0,  20,  20],
    [ 20,  30,  10,   0,   0,  10,  30,  20]
  ]
};

// 주요 오프닝 수 (시작 키 -> 후보 수 [fromR, fromC, toR, toC, promo])
const OPENING_BOOK = {
  'start': [
    [6, 4, 4, 4, null], // e4
    [6, 3, 4, 3, null], // d4
    [7, 6, 5, 5, null], // Nf3
    [6, 2, 4, 2, null]  // c4
  ],
  'e4': [
    [1, 4, 3, 4, null], // e5
    [1, 2, 3, 2, null], // c5 (시실리안)
    [1, 4, 2, 4, null]  // e6 (프렌치)
  ],
  'd4': [
    [1, 3, 3, 3, null], // d5
    [0, 6, 2, 5, null]  // Nf6 (킹스 인디언 / 님조-인디언)
  ]
};

class ChessSound {
  constructor() {
    this.ctx = null;
    this.muted = false;
  }

  context() {
    if (this.muted) return null;
    if (!this.ctx) {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (AC) this.ctx = new AC();
    }
    if (this.ctx && this.ctx.state === 'suspended') {
      this.ctx.resume().catch(() => {});
    }
    return this.ctx;
  }

  toggle() {
    this.muted = !this.muted;
    return this.muted;
  }

  playMove(isCapture, isCheck) {
    const ctx = this.context();
    if (!ctx) return;
    const now = ctx.currentTime;
    const osc = ctx.createOscillator();
    const g = ctx.createGain();
    osc.type = isCapture ? 'triangle' : 'sine';
    osc.frequency.setValueAtTime(isCapture ? 210 : 320, now);
    osc.frequency.exponentialRampToValueAtTime(isCapture ? 75 : 140, now + 0.09);
    g.gain.setValueAtTime(0.001, now);
    g.gain.linearRampToValueAtTime(isCapture ? 0.11 : 0.07, now + 0.01);
    g.gain.exponentialRampToValueAtTime(0.0001, now + 0.1);
    osc.connect(g);
    g.connect(ctx.destination);
    osc.start(now);
    osc.stop(now + 0.12);

    if (isCheck) {
      const cOsc = ctx.createOscillator();
      const cGain = ctx.createGain();
      cOsc.type = 'sawtooth';
      cOsc.frequency.setValueAtTime(580, now + 0.05);
      cOsc.frequency.setValueAtTime(740, now + 0.11);
      cGain.gain.setValueAtTime(0.001, now + 0.05);
      cGain.gain.linearRampToValueAtTime(0.06, now + 0.06);
      cGain.gain.exponentialRampToValueAtTime(0.0001, now + 0.2);
      cOsc.connect(cGain);
      cGain.connect(ctx.destination);
      cOsc.start(now + 0.05);
      cOsc.stop(now + 0.22);
    }
  }
}

function isWhitePiece(p) {
  return p && p >= 'A' && p <= 'Z';
}

function isBlackPiece(p) {
  return p && p >= 'a' && p <= 'z';
}

function pieceColor(p) {
  if (!p) return null;
  return isWhitePiece(p) ? 'w' : 'b';
}

function inBounds(r, c) {
  return r >= 0 && r < 8 && c >= 0 && c < 8;
}

function cloneBoard(b) {
  return b.map(row => [...row]);
}

function makeInitialPosition() {
  return {
    board: [
      ['r', 'n', 'b', 'q', 'k', 'b', 'n', 'r'],
      ['p', 'p', 'p', 'p', 'p', 'p', 'p', 'p'],
      [null, null, null, null, null, null, null, null],
      [null, null, null, null, null, null, null, null],
      [null, null, null, null, null, null, null, null],
      [null, null, null, null, null, null, null, null],
      ['P', 'P', 'P', 'P', 'P', 'P', 'P', 'P'],
      ['R', 'N', 'B', 'Q', 'K', 'B', 'N', 'R']
    ],
    turn: 'w',
    castling: { wK: true, wQ: true, bK: true, bQ: true },
    enPassant: null, // [r, c] 또는 null
    halfMoveClock: 0,
    fullMoveNumber: 1
  };
}

function positionKey(state) {
  const rows = state.board.map(r => r.map(x => x || '.').join('')).join('/');
  const ep = state.enPassant ? `${state.enPassant[0]},${state.enPassant[1]}` : '-';
  const c = `${state.castling.wK ? 'K' : ''}${state.castling.wQ ? 'Q' : ''}${state.castling.bK ? 'k' : ''}${state.castling.bQ ? 'q' : ''}` || '-';
  return `${rows}|${state.turn}|${c}|${ep}`;
}

function findKing(board, color) {
  const target = color === 'w' ? 'K' : 'k';
  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      if (board[r][c] === target) return [r, c];
    }
  }
  return null;
}

function isSquareAttacked(board, tr, tc, byColor) {
  const pawnDir = byColor === 'w' ? 1 : -1;
  const pawnChar = byColor === 'w' ? 'P' : 'p';
  for (const dc of [-1, 1]) {
    const pr = tr + pawnDir;
    const pc = tc + dc;
    if (inBounds(pr, pc) && board[pr][pc] === pawnChar) return true;
  }

  const knightChar = byColor === 'w' ? 'N' : 'n';
  const kOffsets = [[-2, -1], [-2, 1], [-1, -2], [-1, 2], [1, -2], [1, 2], [2, -1], [2, 1]];
  for (const [dr, dc] of kOffsets) {
    const nr = tr + dr;
    const nc = tc + dc;
    if (inBounds(nr, nc) && board[nr][nc] === knightChar) return true;
  }

  const kingChar = byColor === 'w' ? 'K' : 'k';
  for (let dr = -1; dr <= 1; dr++) {
    for (let dc = -1; dc <= 1; dc++) {
      if (!dr && !dc) continue;
      const kr = tr + dr;
      const kc = tc + dc;
      if (inBounds(kr, kc) && board[kr][kc] === kingChar) return true;
    }
  }

  const orthoDirs = [[-1, 0], [1, 0], [0, -1], [0, 1]];
  const rookQ = byColor === 'w' ? ['R', 'Q'] : ['r', 'q'];
  for (const [dr, dc] of orthoDirs) {
    let nr = tr + dr;
    let nc = tc + dc;
    while (inBounds(nr, nc)) {
      const p = board[nr][nc];
      if (p) {
        if (rookQ.includes(p)) return true;
        break;
      }
      nr += dr;
      nc += dc;
    }
  }

  const diagDirs = [[-1, -1], [-1, 1], [1, -1], [1, 1]];
  const bishopQ = byColor === 'w' ? ['B', 'Q'] : ['b', 'q'];
  for (const [dr, dc] of diagDirs) {
    let nr = tr + dr;
    let nc = tc + dc;
    while (inBounds(nr, nc)) {
      const p = board[nr][nc];
      if (p) {
        if (bishopQ.includes(p)) return true;
        break;
      }
      nr += dr;
      nc += dc;
    }
  }

  return false;
}

function isInCheck(board, color) {
  const kPos = findKing(board, color);
  if (!kPos) return false;
  return isSquareAttacked(board, kPos[0], kPos[1], color === 'w' ? 'b' : 'w');
}

function applyMoveRaw(state, move) {
  const next = {
    board: cloneBoard(state.board),
    turn: state.turn === 'w' ? 'b' : 'w',
    castling: { ...state.castling },
    enPassant: null,
    halfMoveClock: state.halfMoveClock + 1,
    fullMoveNumber: state.turn === 'b' ? state.fullMoveNumber + 1 : state.fullMoveNumber
  };

  const [fr, fc] = [move.fromR, move.fromC];
  const [tr, tc] = [move.toR, move.toC];
  const piece = next.board[fr][fc];
  const targetPiece = next.board[tr][tc];
  const isPawn = piece && piece.toLowerCase() === 'p';

  if (isPawn || targetPiece || move.isEnPassant) {
    next.halfMoveClock = 0;
  }

  next.board[fr][fc] = null;

  if (move.isEnPassant) {
    const capRow = fr;
    next.board[capRow][tc] = null;
  }

  if (move.isCastle) {
    if (tc === 6) {
      // 킹사이드 캐슬링
      next.board[tr][5] = next.board[tr][7];
      next.board[tr][7] = null;
    } else if (tc === 2) {
      // 퀸사이드 캐슬링
      next.board[tr][3] = next.board[tr][0];
      next.board[tr][0] = null;
    }
  }

  let placed = piece;
  if (move.promo) {
    placed = state.turn === 'w' ? move.promo.toUpperCase() : move.promo.toLowerCase();
  }
  next.board[tr][tc] = placed;

  // 폰 두 칸 전진 시 앙파상 타겟 기록
  if (isPawn && Math.abs(tr - fr) === 2) {
    next.enPassant = [(fr + tr) / 2, fc];
  }

  // 캐슬링 권리 갱신
  if (piece === 'K') { next.castling.wK = false; next.castling.wQ = false; }
  if (piece === 'k') { next.castling.bK = false; next.castling.bQ = false; }
  if (piece === 'R' && fr === 7 && fc === 7) next.castling.wK = false;
  if (piece === 'R' && fr === 7 && fc === 0) next.castling.wQ = false;
  if (piece === 'r' && fr === 0 && fc === 7) next.castling.bK = false;
  if (piece === 'r' && fr === 0 && fc === 0) next.castling.bQ = false;
  if (targetPiece === 'R' && tr === 7 && tc === 7) next.castling.wK = false;
  if (targetPiece === 'R' && tr === 7 && tc === 0) next.castling.wQ = false;
  if (targetPiece === 'r' && tr === 0 && tc === 7) next.castling.bK = false;
  if (targetPiece === 'r' && tr === 0 && tc === 0) next.castling.bQ = false;

  return next;
}

function generatePseudoLegalMoves(state, color = state.turn) {
  const moves = [];
  const b = state.board;

  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      const p = b[r][c];
      if (!p || pieceColor(p) !== color) continue;
      const lower = p.toLowerCase();

      if (lower === 'p') {
        const dir = color === 'w' ? -1 : 1;
        const startRank = color === 'w' ? 6 : 1;
        const promoRank = color === 'w' ? 0 : 7;

        const r1 = r + dir;
        if (inBounds(r1, c) && !b[r1][c]) {
          if (r1 === promoRank) {
            for (const pr of ['q', 'r', 'b', 'n']) {
              moves.push({ fromR: r, fromC: c, toR: r1, toC: c, promo: pr });
            }
          } else {
            moves.push({ fromR: r, fromC: c, toR: r1, toC: c, promo: null });
            const r2 = r + dir * 2;
            if (r === startRank && inBounds(r2, c) && !b[r2][c]) {
              moves.push({ fromR: r, fromC: c, toR: r2, toC: c, promo: null });
            }
          }
        }

        for (const dc of [-1, 1]) {
          const nc = c + dc;
          if (!inBounds(r1, nc)) continue;
          const occ = b[r1][nc];
          if (occ && pieceColor(occ) !== color) {
            if (r1 === promoRank) {
              for (const pr of ['q', 'r', 'b', 'n']) {
                moves.push({ fromR: r, fromC: c, toR: r1, toC: nc, promo: pr, captured: occ });
              }
            } else {
              moves.push({ fromR: r, fromC: c, toR: r1, toC: nc, promo: null, captured: occ });
            }
          } else if (state.enPassant && state.enPassant[0] === r1 && state.enPassant[1] === nc) {
            moves.push({
              fromR: r,
              fromC: c,
              toR: r1,
              toC: nc,
              promo: null,
              isEnPassant: true,
              captured: color === 'w' ? 'p' : 'P'
            });
          }
        }
      } else if (lower === 'n') {
        const jumps = [[-2, -1], [-2, 1], [-1, -2], [-1, 2], [1, -2], [1, 2], [2, -1], [2, 1]];
        for (const [dr, dc] of jumps) {
          const nr = r + dr;
          const nc = c + dc;
          if (!inBounds(nr, nc)) continue;
          const occ = b[nr][nc];
          if (!occ || pieceColor(occ) !== color) {
            moves.push({ fromR: r, fromC: c, toR: nr, toC: nc, promo: null, captured: occ || null });
          }
        }
      } else if (lower === 'b' || lower === 'r' || lower === 'q') {
        const dirs = [];
        if (lower === 'b' || lower === 'q') dirs.push([-1, -1], [-1, 1], [1, -1], [1, 1]);
        if (lower === 'r' || lower === 'q') dirs.push([-1, 0], [1, 0], [0, -1], [0, 1]);
        for (const [dr, dc] of dirs) {
          let nr = r + dr;
          let nc = c + dc;
          while (inBounds(nr, nc)) {
            const occ = b[nr][nc];
            if (!occ) {
              moves.push({ fromR: r, fromC: c, toR: nr, toC: nc, promo: null });
            } else {
              if (pieceColor(occ) !== color) {
                moves.push({ fromR: r, fromC: c, toR: nr, toC: nc, promo: null, captured: occ });
              }
              break;
            }
            nr += dr;
            nc += dc;
          }
        }
      } else if (lower === 'k') {
        for (let dr = -1; dr <= 1; dr++) {
          for (let dc = -1; dc <= 1; dc++) {
            if (!dr && !dc) continue;
            const nr = r + dr;
            const nc = c + dc;
            if (!inBounds(nr, nc)) continue;
            const occ = b[nr][nc];
            if (!occ || pieceColor(occ) !== color) {
              moves.push({ fromR: r, fromC: c, toR: nr, toC: nc, promo: null, captured: occ || null });
            }
          }
        }

        // 캐슬링
        const opp = color === 'w' ? 'b' : 'w';
        const homeR = color === 'w' ? 7 : 0;
        if (r === homeR && c === 4 && !isInCheck(b, color)) {
          const canK = color === 'w' ? state.castling.wK : state.castling.bK;
          const canQ = color === 'w' ? state.castling.wQ : state.castling.bQ;
          if (canK && !b[homeR][5] && !b[homeR][6] && b[homeR][7] && b[homeR][7].toLowerCase() === 'r') {
            if (!isSquareAttacked(b, homeR, 5, opp) && !isSquareAttacked(b, homeR, 6, opp)) {
              moves.push({ fromR: homeR, fromC: 4, toR: homeR, toC: 6, promo: null, isCastle: true });
            }
          }
          if (canQ && !b[homeR][3] && !b[homeR][2] && !b[homeR][1] && b[homeR][0] && b[homeR][0].toLowerCase() === 'r') {
            if (!isSquareAttacked(b, homeR, 3, opp) && !isSquareAttacked(b, homeR, 2, opp)) {
              moves.push({ fromR: homeR, fromC: 4, toR: homeR, toC: 2, promo: null, isCastle: true });
            }
          }
        }
      }
    }
  }

  return moves;
}

function generateLegalMoves(state) {
  const pseudo = generatePseudoLegalMoves(state, state.turn);
  const legal = [];
  for (const m of pseudo) {
    const next = applyMoveRaw(state, m);
    if (!isInCheck(next.board, state.turn)) {
      legal.push(m);
    }
  }
  return legal;
}

function evaluateBoard(board) {
  let score = 0;
  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      const p = board[r][c];
      if (!p) continue;
      const lower = p.toLowerCase();
      const base = PIECE_VALUES[lower] || 0;
      const pstTable = PST[lower];
      const posVal = pstTable ? (isWhitePiece(p) ? pstTable[r][c] : pstTable[7 - r][c]) : 0;
      if (isWhitePiece(p)) score += base + posVal;
      else score -= base + posVal;
    }
  }
  return score; // 양수 = 백 우세, 음수 = 흑 우세
}

function scoreMoveForOrdering(board, move) {
  let s = 0;
  if (move.promo) s += 800;
  const victim = move.captured || board[move.toR][move.toC];
  const attacker = board[move.fromR][move.fromC];
  if (victim && attacker) {
    s += (PIECE_VALUES[victim.toLowerCase()] || 0) * 10 - (PIECE_VALUES[attacker.toLowerCase()] || 0);
  }
  if (move.isCastle) s += 120;
  return s;
}

class ChessEngineAI {
  constructor() {
    this.nodes = 0;
  }

  pickBestMove(state, depth, historySan) {
    this.nodes = 0;
    const t0 = performance.now();

    // 초반 오프닝 북 활용
    if (historySan.length === 0 && OPENING_BOOK.start) {
      const pick = OPENING_BOOK.start[Math.floor(Math.random() * OPENING_BOOK.start.length)];
      return {
        move: { fromR: pick[0], fromC: pick[1], toR: pick[2], toC: pick[3], promo: pick[4] },
        nodes: 1,
        elapsedMs: Math.round(performance.now() - t0),
        score: state.turn === 'w' ? 25 : -25,
        fromBook: true
      };
    }

    const legal = generateLegalMoves(state);
    if (legal.length === 0) {
      return { move: null, nodes: 0, elapsedMs: 0, score: 0, fromBook: false };
    }

    const maximizing = state.turn === 'w';
    legal.sort((a, b) =>
      maximizing
        ? scoreMoveForOrdering(state.board, b) - scoreMoveForOrdering(state.board, a)
        : scoreMoveForOrdering(state.board, b) - scoreMoveForOrdering(state.board, a)
    );

    let bestMove = legal[0];
    let bestVal = maximizing ? -Infinity : Infinity;
    let alpha = -Infinity;
    let beta = Infinity;

    for (const m of legal) {
      const next = applyMoveRaw(state, m);
      const val = this.alphaBeta(next, depth - 1, alpha, beta, !maximizing);
      if (maximizing) {
        if (val > bestVal) {
          bestVal = val;
          bestMove = m;
        }
        alpha = Math.max(alpha, bestVal);
      } else {
        if (val < bestVal) {
          bestVal = val;
          bestMove = m;
        }
        beta = Math.min(beta, bestVal);
      }
      if (beta <= alpha) break;
    }

    return {
      move: bestMove,
      nodes: this.nodes,
      elapsedMs: Math.max(1, Math.round(performance.now() - t0)),
      score: bestVal,
      fromBook: false
    };
  }

  alphaBeta(state, depth, alpha, beta, maximizing) {
    this.nodes++;
    const legal = generateLegalMoves(state);
    if (legal.length === 0) {
      if (isInCheck(state.board, state.turn)) {
        return maximizing ? -99999 - depth * 100 : 99999 + depth * 100;
      }
      return 0; // 스테일메이트
    }

    if (depth <= 0) {
      return evaluateBoard(state.board);
    }

    legal.sort((a, b) => scoreMoveForOrdering(state.board, b) - scoreMoveForOrdering(state.board, a));

    if (maximizing) {
      let maxEval = -Infinity;
      for (const m of legal) {
        const ev = this.alphaBeta(applyMoveRaw(state, m), depth - 1, alpha, beta, false);
        if (ev > maxEval) maxEval = ev;
        if (ev > alpha) alpha = ev;
        if (beta <= alpha) break;
      }
      return maxEval;
    } else {
      let minEval = Infinity;
      for (const m of legal) {
        const ev = this.alphaBeta(applyMoveRaw(state, m), depth - 1, alpha, beta, true);
        if (ev < minEval) minEval = ev;
        if (ev < beta) beta = ev;
        if (beta <= alpha) break;
      }
      return minEval;
    }
  }
}

function formatMoveSAN(beforeState, move, afterState) {
  if (move.isCastle) {
    return move.toC === 6 ? 'O-O' : 'O-O-O';
  }
  const piece = beforeState.board[move.fromR][move.fromC];
  const lower = piece ? piece.toLowerCase() : 'p';
  const isCap = Boolean(move.captured || move.isEnPassant || beforeState.board[move.toR][move.toC]);
  const dest = `${FILES[move.toC]}${RANKS[move.toR]}`;

  let san = '';
  if (lower === 'p') {
    if (isCap) san += `${FILES[move.fromC]}x`;
    san += dest;
    if (move.promo) san += `=${move.promo.toUpperCase()}`;
  } else {
    san += lower.toUpperCase();
    if (isCap) san += 'x';
    san += dest;
  }

  const oppLegal = generateLegalMoves(afterState);
  if (isInCheck(afterState.board, afterState.turn)) {
    san += oppLegal.length === 0 ? '#' : '+';
  }
  return san;
}

class ChessStudioApp {
  constructor() {
    this.canvas = document.getElementById('chessBoard');
    this.ctx = this.canvas.getContext('2d');
    this.sound = new ChessSound();
    this.ai = new ChessEngineAI();

    this.flipped = false;
    this.themeKey = 'classic';
    this.mode = 'ai_black';
    this.aiDepth = 3;
    this.showHeatmap = false;

    this.selectedSq = null;
    this.legalTargets = [];
    this.hintMove = null;
    this.pendingPromoMoves = null;
    this.aiThinking = false;

    this.history = []; // { state, move, san, capturedPiece }
    this.state = makeInitialPosition();
    this.lastMove = null;
    this.gameStatus = 'active'; // 'active' | 'checkmate' | 'stalemate' | 'draw'

    this.bindEvents();
    this.startNewGame();
    requestAnimationFrame(() => this.renderLoop());
  }

  bindEvents() {
    this.canvas.addEventListener('pointerdown', e => this.handleBoardClick(e));

    document.getElementById('modeSelect').addEventListener('change', e => {
      this.mode = e.target.value;
      this.startNewGame();
    });

    document.getElementById('depthSelect').addEventListener('change', e => {
      this.aiDepth = parseInt(e.target.value, 10);
    });

    document.getElementById('themeSelect').addEventListener('change', e => {
      this.themeKey = e.target.value;
      this.draw();
    });

    document.getElementById('flipBtn').addEventListener('click', () => {
      this.flipped = !this.flipped;
      this.draw();
    });

    document.getElementById('hintBtn').addEventListener('click', () => {
      if (this.gameStatus !== 'active' || this.aiThinking) return;
      const res = this.ai.pickBestMove(this.state, Math.max(2, this.aiDepth), this.history.map(h => h.san));
      this.hintMove = res.move;
      document.getElementById('statNodes').textContent = res.nodes.toLocaleString();
      document.getElementById('statTime').textContent = `${res.elapsedMs}ms`;
      document.getElementById('statBest').textContent = res.move
        ? `${FILES[res.move.fromC]}${RANKS[res.move.fromR]}→${FILES[res.move.toC]}${RANKS[res.move.toR]}`
        : '-';
      this.draw();
    });

    document.getElementById('soundBtn').addEventListener('click', () => {
      const m = this.sound.toggle();
      document.getElementById('soundBtn').textContent = m ? '🔇' : '🔊';
    });

    document.getElementById('newGameBtn').addEventListener('click', () => this.startNewGame());

    document.getElementById('undoBtn').addEventListener('click', () => this.undoMove());

    document.getElementById('copyPgnBtn').addEventListener('click', () => {
      const pgn = this.buildPGN();
      document.getElementById('pgnOutput').value = pgn;
      if (navigator.clipboard) {
        navigator.clipboard.writeText(pgn).catch(() => {});
      }
    });

    document.getElementById('heatmapToggle').addEventListener('change', e => {
      this.showHeatmap = e.target.checked;
      this.draw();
    });

    document.querySelectorAll('.promo-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const pr = btn.getAttribute('data-promo');
        if (!this.pendingPromoMoves) return;
        const chosen = this.pendingPromoMoves.find(m => m.promo === pr) || this.pendingPromoMoves[0];
        this.pendingPromoMoves = null;
        document.getElementById('promoModal').classList.remove('active');
        this.commitMove(chosen);
      });
    });
  }

  startNewGame() {
    this.state = makeInitialPosition();
    this.history = [];
    this.selectedSq = null;
    this.legalTargets = [];
    this.hintMove = null;
    this.pendingPromoMoves = null;
    this.lastMove = null;
    this.gameStatus = 'active';
    this.aiThinking = false;
    this.flipped = this.mode === 'ai_white';

    document.getElementById('promoModal').classList.remove('active');
    document.getElementById('statNodes').textContent = '0';
    document.getElementById('statTime').textContent = '0ms';
    document.getElementById('statBest').textContent = '-';
    document.getElementById('pgnOutput').value = '';

    this.updateUI();
    this.draw();
    this.maybeTriggerAI();
  }

  isAITurn() {
    if (this.gameStatus !== 'active') return false;
    if (this.mode === 'ai_black') return this.state.turn === 'b';
    if (this.mode === 'ai_white') return this.state.turn === 'w';
    return false;
  }

  maybeTriggerAI() {
    if (!this.isAITurn() || this.aiThinking) return;
    this.aiThinking = true;
    this.updateUI();

    setTimeout(() => {
      if (this.gameStatus !== 'active' || !this.isAITurn()) {
        this.aiThinking = false;
        this.updateUI();
        return;
      }
      const res = this.ai.pickBestMove(this.state, this.aiDepth, this.history.map(h => h.san));
      document.getElementById('statNodes').textContent = res.nodes.toLocaleString();
      document.getElementById('statTime').textContent = `${res.elapsedMs}ms`;
      if (res.move) {
        document.getElementById('statBest').textContent =
          `${FILES[res.move.fromC]}${RANKS[res.move.fromR]}→${FILES[res.move.toC]}${RANKS[res.move.toR]}`;
        this.commitMove(res.move);
      }
      this.aiThinking = false;
      this.updateUI();
    }, 120);
  }

  canvasToBoardSq(clientX, clientY) {
    const rect = this.canvas.getBoundingClientRect();
    const x = ((clientX - rect.left) / rect.width) * this.canvas.width;
    const y = ((clientY - rect.top) / rect.height) * this.canvas.height;
    const sqSize = this.canvas.width / 8;
    const vc = Math.floor(x / sqSize);
    const vr = Math.floor(y / sqSize);
    if (!inBounds(vr, vc)) return null;
    const r = this.flipped ? 7 - vr : vr;
    const c = this.flipped ? 7 - vc : vc;
    return [r, c];
  }

  handleBoardClick(e) {
    if (this.gameStatus !== 'active' || this.aiThinking || this.pendingPromoMoves) return;
    if (this.isAITurn()) return;

    const sq = this.canvasToBoardSq(e.clientX, e.clientY);
    if (!sq) return;
    const [r, c] = sq;

    const legal = generateLegalMoves(this.state);

    if (this.selectedSq) {
      const matching = legal.filter(
        m => m.fromR === this.selectedSq[0] && m.fromC === this.selectedSq[1] && m.toR === r && m.toC === c
      );
      if (matching.length > 0) {
        if (matching[0].promo) {
          this.pendingPromoMoves = matching;
          document.getElementById('promoModal').classList.add('active');
          return;
        }
        this.commitMove(matching[0]);
        return;
      }
    }

    const piece = this.state.board[r][c];
    if (piece && pieceColor(piece) === this.state.turn) {
      this.selectedSq = [r, c];
      this.legalTargets = legal.filter(m => m.fromR === r && m.fromC === c);
    } else {
      this.selectedSq = null;
      this.legalTargets = [];
    }
    this.draw();
  }

  commitMove(move) {
    const prevState = {
      board: cloneBoard(this.state.board),
      turn: this.state.turn,
      castling: { ...this.state.castling },
      enPassant: this.state.enPassant ? [...this.state.enPassant] : null,
      halfMoveClock: this.state.halfMoveClock,
      fullMoveNumber: this.state.fullMoveNumber
    };

    const captured = move.isEnPassant
      ? this.state.board[move.fromR][move.toC]
      : this.state.board[move.toR][move.toC];

    const nextState = applyMoveRaw(this.state, move);
    const san = formatMoveSAN(prevState, move, nextState);

    this.history.push({ prevState, move, san, captured });
    this.state = nextState;
    this.lastMove = move;
    this.selectedSq = null;
    this.legalTargets = [];
    this.hintMove = null;

    const oppMoves = generateLegalMoves(this.state);
    const inChk = isInCheck(this.state.board, this.state.turn);

    if (oppMoves.length === 0) {
      this.gameStatus = inChk ? 'checkmate' : 'stalemate';
    } else if (this.state.halfMoveClock >= 100) {
      this.gameStatus = 'draw';
    } else {
      this.gameStatus = 'active';
    }

    this.sound.playMove(Boolean(captured), inChk || this.gameStatus === 'checkmate');
    this.updateUI();
    this.draw();
    this.maybeTriggerAI();
  }

  undoMove() {
    if (this.history.length === 0 || this.aiThinking) return;
    const steps = this.mode !== 'pvp' && this.history.length >= 2 && this.state.turn !== (this.mode === 'ai_black' ? 'b' : 'w')
      ? 2
      : 1;

    for (let i = 0; i < steps; i++) {
      const pop = this.history.pop();
      if (!pop) break;
      this.state = pop.prevState;
    }

    this.lastMove = this.history.length > 0 ? this.history[this.history.length - 1].move : null;
    this.selectedSq = null;
    this.legalTargets = [];
    this.hintMove = null;
    this.gameStatus = 'active';
    this.updateUI();
    this.draw();
  }

  buildPGN() {
    const lines = [];
    for (let i = 0; i < this.history.length; i += 2) {
      const moveNo = Math.floor(i / 2) + 1;
      const wSan = this.history[i].san;
      const bSan = this.history[i + 1] ? this.history[i + 1].san : '';
      lines.push(`${moveNo}. ${wSan}${bSan ? ' ' + bSan : ''}`);
    }
    return lines.join(' ');
  }

  updateUI() {
    const turnBadge = document.getElementById('turnBadge');
    const statusText = document.getElementById('statusText');

    if (this.gameStatus === 'checkmate') {
      const winnerLabel = this.state.turn === 'w' ? '흑(Black)' : '백(White)';
      turnBadge.textContent = '👑 체크메이트';
      statusText.textContent = `${winnerLabel} 승리로 대국이 종료되었습니다.`;
    } else if (this.gameStatus === 'stalemate') {
      turnBadge.textContent = '🤝 스테일메이트';
      statusText.textContent = '합법적인 수가 없어 무승부입니다.';
    } else if (this.gameStatus === 'draw') {
      turnBadge.textContent = '🤝 무승부';
      statusText.textContent = '50수 규칙에 의해 무승부로 종료되었습니다.';
    } else {
      turnBadge.textContent = this.state.turn === 'w' ? '⚪ 백 차례' : '⚫ 흑 차례';
      const chkPrefix = isInCheck(this.state.board, this.state.turn) ? '체크! ' : '';
      statusText.textContent = this.aiThinking
        ? `${chkPrefix}AI가 최적 수를 계산 중입니다...`
        : `${chkPrefix}${this.state.turn === 'w' ? '백' : '흑'} 기물을 선택해 이동하세요.`;
    }

    // 형세 평가 바 업데이트
    const rawEval = evaluateBoard(this.state.board) / 100;
    const clamped = Math.max(-8, Math.min(8, rawEval));
    const whitePct = 50 + (clamped / 16) * 100;
    document.getElementById('evalWhiteFill').style.height = `${Math.max(6, Math.min(94, whitePct))}%`;
    document.getElementById('evalText').textContent = `${rawEval >= 0 ? '+' : ''}${rawEval.toFixed(1)}`;

    // 잡은 기물 표시
    const capByWhite = [];
    const capByBlack = [];
    for (const h of this.history) {
      if (!h.captured) continue;
      if (isBlackPiece(h.captured)) capByWhite.push(GLYPHS[h.captured]);
      else capByBlack.push(GLYPHS[h.captured]);
    }
    document.getElementById('capByWhite').textContent = capByWhite.join(' ') || '-';
    document.getElementById('capByBlack').textContent = capByBlack.join(' ') || '-';

    // 기보 로그 렌더링
    const logEl = document.getElementById('moveLog');
    logEl.innerHTML = '';
    for (let i = 0; i < this.history.length; i += 2) {
      const row = document.createElement('div');
      row.className = 'move-pair';
      const numSpan = document.createElement('span');
      numSpan.className = 'move-num';
      numSpan.textContent = `${Math.floor(i / 2) + 1}.`;

      const wSpan = document.createElement('span');
      wSpan.className = `move-token${i === this.history.length - 1 ? ' current' : ''}`;
      wSpan.textContent = this.history[i].san;

      const bSpan = document.createElement('span');
      if (this.history[i + 1]) {
        bSpan.className = `move-token${i + 1 === this.history.length - 1 ? ' current' : ''}`;
        bSpan.textContent = this.history[i + 1].san;
      }

      row.append(numSpan, wSpan, bSpan);
      logEl.appendChild(row);
    }
    logEl.scrollTop = logEl.scrollHeight;
  }

  draw() {
    const ctx = this.ctx;
    const size = this.canvas.width;
    const sq = size / 8;
    const th = THEMES[this.themeKey] || THEMES.classic;

    const wKing = findKing(this.state.board, 'w');
    const bKing = findKing(this.state.board, 'b');
    const wInChk = isInCheck(this.state.board, 'w');
    const bInChk = isInCheck(this.state.board, 'b');

    for (let vr = 0; vr < 8; vr++) {
      for (let vc = 0; vc < 8; vc++) {
        const r = this.flipped ? 7 - vr : vr;
        const c = this.flipped ? 7 - vc : vc;
        const isLight = (r + c) % 2 === 0;

        const isLastSq =
          this.lastMove &&
          ((this.lastMove.fromR === r && this.lastMove.fromC === c) ||
            (this.lastMove.toR === r && this.lastMove.toC === c));

        const isCheckedKing =
          (wInChk && wKing && wKing[0] === r && wKing[1] === c) ||
          (bInChk && bKing && bKing[0] === r && bKing[1] === c);

        if (isCheckedKing) {
          ctx.fillStyle = '#ef4444';
        } else if (isLastSq) {
          ctx.fillStyle = isLight ? th.lastL : th.lastD;
        } else {
          ctx.fillStyle = isLight ? th.light : th.dark;
        }

        const x = vc * sq;
        const y = vr * sq;
        ctx.fillRect(x, y, sq, sq);

        // 선택된 칸 강조
        if (this.selectedSq && this.selectedSq[0] === r && this.selectedSq[1] === c) {
          ctx.fillStyle = 'rgba(56, 189, 248, 0.36)';
          ctx.fillRect(x, y, sq, sq);
        }

        // 공격맵 히트맵 옵션
        if (this.showHeatmap) {
          const attW = isSquareAttacked(this.state.board, r, c, 'w');
          const attB = isSquareAttacked(this.state.board, r, c, 'b');
          if (attW && attB) {
            ctx.fillStyle = 'rgba(168, 85, 247, 0.24)';
            ctx.fillRect(x, y, sq, sq);
          } else if (attW) {
            ctx.fillStyle = 'rgba(59, 130, 246, 0.20)';
            ctx.fillRect(x, y, sq, sq);
          } else if (attB) {
            ctx.fillStyle = 'rgba(239, 68, 68, 0.20)';
            ctx.fillRect(x, y, sq, sq);
          }
        }

        // 좌표 라벨
        ctx.font = '700 10px sans-serif';
        ctx.fillStyle = isLight ? th.coordL : th.coordD;
        if (vc === 0) {
          ctx.fillText(RANKS[r], x + 3, y + 11);
        }
        if (vr === 7) {
          ctx.fillText(FILES[c], x + sq - 10, y + sq - 3);
        }

        // 합법 이동 힌트 마커
        const targetMatch = this.legalTargets.find(m => m.toR === r && m.toC === c);
        if (targetMatch) {
          ctx.save();
          if (this.state.board[r][c] || targetMatch.isEnPassant) {
            ctx.strokeStyle = 'rgba(220, 38, 38, 0.78)';
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.arc(x + sq / 2, y + sq / 2, sq * 0.42, 0, Math.PI * 2);
            ctx.stroke();
          } else {
            ctx.fillStyle = 'rgba(15, 23, 42, 0.28)';
            ctx.beginPath();
            ctx.arc(x + sq / 2, y + sq / 2, sq * 0.16, 0, Math.PI * 2);
            ctx.fill();
          }
          ctx.restore();
        }

        // 기물 그리기
        const piece = this.state.board[r][c];
        if (piece) {
          ctx.save();
          ctx.font = `${Math.round(sq * 0.74)}px 'Segoe UI Symbol', 'Apple Color Emoji', sans-serif`;
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.shadowColor = 'rgba(0, 0, 0, 0.45)';
          ctx.shadowBlur = 4;
          ctx.shadowOffsetY = 2;
          ctx.fillStyle = isWhitePiece(piece) ? '#ffffff' : '#111827';
          ctx.fillText(GLYPHS[piece], x + sq / 2, y + sq / 2 + 2);
          ctx.restore();
        }
      }
    }

    // 힌트 화살표 표시
    if (this.hintMove) {
      const fvr = this.flipped ? 7 - this.hintMove.fromR : this.hintMove.fromR;
      const fvc = this.flipped ? 7 - this.hintMove.fromC : this.hintMove.fromC;
      const tvr = this.flipped ? 7 - this.hintMove.toR : this.hintMove.toR;
      const tvc = this.flipped ? 7 - this.hintMove.toC : this.hintMove.toC;

      const x1 = (fvc + 0.5) * sq;
      const y1 = (fvr + 0.5) * sq;
      const x2 = (tvc + 0.5) * sq;
      const y2 = (tvr + 0.5) * sq;

      ctx.save();
      ctx.strokeStyle = 'rgba(234, 179, 8, 0.92)';
      ctx.lineWidth = 5;
      ctx.lineCap = 'round';
      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.stroke();

      const ang = Math.atan2(y2 - y1, x2 - x1);
      ctx.fillStyle = 'rgba(234, 179, 8, 0.95)';
      ctx.beginPath();
      ctx.moveTo(x2, y2);
      ctx.lineTo(x2 - 14 * Math.cos(ang - 0.45), y2 - 14 * Math.sin(ang - 0.45));
      ctx.lineTo(x2 - 14 * Math.cos(ang + 0.45), y2 - 14 * Math.sin(ang + 0.45));
      ctx.closePath();
      ctx.fill();
      ctx.restore();
    }
  }

  renderLoop() {
    requestAnimationFrame(() => this.renderLoop());
  }
}

window.addEventListener('DOMContentLoaded', () => {
  new ChessStudioApp();
});
</script>
</body>
</html>
