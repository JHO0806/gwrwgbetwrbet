# gwrwgbetwrbet
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>로얄 아레나 - 클래시 로얄 스타일</title>
<style>
  :root {
    --bg-outer: #0b1020;
    --frame-dark: #192236;
    --frame-gold: #d4a024;
    --frame-gold-bright: #fde047;
    --elixir-main: #c026d3;
    --elixir-glow: #e879f9;
    --text-light: #fffbeb;
    --text-dim: #cbd5e1;
  }

  * {
    box-sizing: border-box;
    user-select: none;
  }

  body {
    margin: 0;
    min-height: 100vh;
    background:
      radial-gradient(circle at 50% 0%, #1e3a8a 0%, #111827 48%, var(--bg-outer) 100%);
    color: var(--text-light);
    font-family: 'Segoe UI', 'Malgun Gothic', -apple-system, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 10px;
  }

  .royale-cabinet {
    width: 100%;
    max-width: 472px;
    background: linear-gradient(180deg, #24324d 0%, var(--frame-dark) 100%);
    border: 3px solid var(--frame-gold);
    border-radius: 20px;
    padding: 11px 13px 13px;
    box-shadow:
      0 22px 55px rgba(0, 0, 0, 0.75),
      0 0 0 2px rgba(15, 23, 42, 0.9),
      inset 0 2px 0 rgba(254, 240, 138, 0.28);
  }

  /* 상단 크라운 & 타이머 바 */
  .royale-top {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    gap: 8px;
    margin-bottom: 8px;
  }

  .crown-pill {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: linear-gradient(180deg, #0f172a 0%, #1e293b 100%);
    border: 2px solid #475569;
    border-radius: 12px;
    padding: 5px 10px;
    box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.5);
  }

  .crown-pill.player {
    border-color: #3b82f6;
  }

  .crown-pill.enemy {
    border-color: #ef4444;
  }

  .team-tag {
    font-size: 11px;
    font-weight: 900;
    letter-spacing: 0.4px;
  }

  .crown-pill.player .team-tag { color: #93c5fd; }
  .crown-pill.enemy .team-tag { color: #fca5a5; }

  .crown-icons {
    font-size: 14px;
    letter-spacing: 1px;
    color: #facc15;
    text-shadow: 0 1px 3px rgba(0, 0, 0, 0.9);
  }

  .clock-badge {
    background: linear-gradient(180deg, #1e293b 0%, #0f172a 100%);
    border: 2px solid var(--frame-gold);
    border-radius: 12px;
    padding: 4px 12px;
    text-align: center;
    min-width: 108px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.45);
  }

  .clock-mode {
    display: block;
    font-size: 9.5px;
    font-weight: 800;
    color: #fde047;
    letter-spacing: 0.4px;
  }

  .clock-badge.double .clock-mode {
    color: #f5d0fe;
  }

  .clock-badge.sudden .clock-mode {
    color: #fca5a5;
  }

  .clock-time {
    display: block;
    font-size: 16px;
    font-weight: 900;
    font-variant-numeric: tabular-nums;
    color: #ffffff;
    text-shadow: 0 2px 3px rgba(0, 0, 0, 0.8);
  }

  /* 캔버스 영역 */
  .arena-frame {
    position: relative;
    width: 424px;
    max-width: 100%;
    aspect-ratio: 424 / 610;
    margin: 0 auto;
    border-radius: 14px;
    overflow: hidden;
    border: 3px solid #0f172a;
    box-shadow:
      inset 0 0 0 2px rgba(253, 224, 71, 0.35),
      0 12px 28px rgba(0, 0, 0, 0.65);
    background: #2f6f2e;
  }

  canvas {
    display: block;
    width: 100%;
    height: 100%;
    cursor: crosshair;
  }

  .quick-tools {
    position: absolute;
    top: 8px;
    right: 8px;
    display: flex;
    gap: 5px;
    z-index: 4;
  }

  .tool-btn {
    width: 28px;
    height: 28px;
    border-radius: 8px;
    border: 1.5px solid rgba(253, 224, 71, 0.55);
    background: rgba(15, 23, 42, 0.78);
    color: #fffbeb;
    font-size: 12px;
    font-weight: 800;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.08s ease, background 0.12s ease;
  }

  .tool-btn:hover {
    background: rgba(30, 41, 59, 0.95);
    transform: translateY(-1px);
  }

  /* 하단 엘릭서 & 카드 핸드 */
  .royale-deck-area {
    margin-top: 9px;
  }

  .elixir-bar-wrap {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 8px;
  }

  .elixir-drop {
    width: 30px;
    height: 30px;
    border-radius: 50% 50% 50% 15%;
    transform: rotate(-45deg);
    background: radial-gradient(circle at 35% 30%, #fae8ff, #d946ef 55%, #701a75 100%);
    border: 2px solid #f5d0fe;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 0 14px rgba(217, 70, 239, 0.75);
    flex-shrink: 0;
  }

  .elixir-drop span {
    transform: rotate(45deg);
    font-size: 13px;
    font-weight: 900;
    color: #ffffff;
    text-shadow: 0 1px 3px rgba(0, 0, 0, 0.85);
  }

  .elixir-tube {
    position: relative;
    flex: 1;
    height: 22px;
    background: #090d16;
    border-radius: 11px;
    border: 2px solid #334155;
    overflow: hidden;
    box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.85);
  }

  .elixir-liquid {
    height: 100%;
    width: 50%;
    background: linear-gradient(90deg, #9333ea 0%, #d946ef 65%, #f0abfc 100%);
    box-shadow: 0 0 12px rgba(232, 121, 249, 0.7);
    transition: width 0.05s linear;
  }

  .elixir-divisions {
    position: absolute;
    inset: 0;
    display: grid;
    grid-template-columns: repeat(10, 1fr);
    pointer-events: none;
  }

  .elixir-divisions span {
    border-right: 1px solid rgba(15, 23, 42, 0.65);
  }

  .elixir-divisions span:last-child {
    border-right: none;
  }

  .elixir-label {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 11.5px;
    font-weight: 900;
    color: #ffffff;
    text-shadow: 0 1px 3px rgba(0, 0, 0, 0.95);
    pointer-events: none;
  }

  .cards-row {
    display: grid;
    grid-template-columns: 1fr 72px;
    gap: 8px;
    align-items: stretch;
  }

  .hand-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 6px;
  }

  .royale-card {
    position: relative;
    border-radius: 11px;
    padding: 6px 4px 5px;
    background: linear-gradient(180deg, #fef3c7 0%, #f59e0b 14%, #1e293b 14%, #0f172a 100%);
    border: 2px solid #94a3b8;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    min-height: 82px;
    cursor: pointer;
    transition: transform 0.1s ease, border-color 0.12s ease, box-shadow 0.12s ease;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.45);
  }

  .royale-card:hover:not(.locked) {
    transform: translateY(-3px);
    border-color: #fde047;
  }

  .royale-card.picked {
    transform: translateY(-7px);
    border-color: #fde047;
    box-shadow:
      0 0 16px rgba(250, 204, 21, 0.65),
      0 8px 16px rgba(0, 0, 0, 0.55);
  }

  .royale-card.locked {
    opacity: 0.45;
    filter: grayscale(0.55);
  }

  .card-elixir-orb {
    position: absolute;
    top: -6px;
    left: -5px;
    width: 22px;
    height: 22px;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, #f5d0fe, #a21caf);
    border: 1.5px solid #fae8ff;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 11px;
    font-weight: 900;
    color: #fff;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.6);
  }

  .card-key {
    position: absolute;
    top: 3px;
    right: 5px;
    font-size: 9px;
    font-weight: 800;
    color: #451a03;
  }

  .card-emblem {
    font-size: 21px;
    line-height: 1;
    margin-top: 8px;
    filter: drop-shadow(0 2px 3px rgba(0, 0, 0, 0.6));
  }

  .card-title {
    font-size: 11px;
    font-weight: 900;
    color: #f8fafc;
    margin-top: 2px;
    white-space: nowrap;
  }

  .card-role {
    font-size: 9px;
    color: #fbbf24;
    font-weight: 700;
  }

  .next-slot {
    background: linear-gradient(180deg, #172033 0%, #0d1320 100%);
    border: 2px solid #334155;
    border-radius: 11px;
    padding: 5px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
  }

  .next-caption {
    font-size: 9.5px;
    color: var(--text-dim);
    font-weight: 700;
  }

  .next-icon {
    font-size: 18px;
    margin: 2px 0;
  }

  .next-name {
    font-size: 10px;
    font-weight: 800;
    color: #fde68a;
  }

  .next-cost {
    font-size: 9.5px;
    color: #e879f9;
    font-weight: 800;
  }

  .royale-hint {
    margin-top: 6px;
    text-align: center;
    font-size: 10.5px;
    color: var(--text-dim);
  }

  /* 모달 오버레이 */
  .royale-modal {
    position: absolute;
    inset: 0;
    background: rgba(8, 12, 24, 0.84);
    backdrop-filter: blur(4px);
    display: none;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
    text-align: center;
    z-index: 10;
  }

  .royale-modal.show {
    display: flex;
  }

  .modal-banner {
    font-size: 30px;
    font-weight: 900;
    margin: 0 0 6px;
    text-shadow: 0 3px 10px rgba(0, 0, 0, 0.8);
  }

  .modal-desc {
    font-size: 13px;
    color: #e2e8f0;
    margin: 0 0 14px;
  }

  .summary-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
    width: 100%;
    max-width: 300px;
    margin-bottom: 16px;
  }

  .summary-box {
    background: rgba(15, 23, 42, 0.9);
    border: 1.5px solid #475569;
    border-radius: 10px;
    padding: 7px;
  }

  .summary-box span {
    display: block;
    font-size: 10px;
    color: #94a3b8;
  }

  .summary-box strong {
    display: block;
    font-size: 15px;
    color: #fde047;
    margin-top: 2px;
  }

  .royale-btn {
    background: linear-gradient(180deg, #fde047 0%, #eab308 55%, #ca8a04 100%);
    color: #1e1b4b;
    border: 2px solid #fef9c3;
    border-radius: 12px;
    padding: 9px 22px;
    font-size: 14px;
    font-weight: 900;
    cursor: pointer;
    box-shadow: 0 5px 15px rgba(234, 179, 8, 0.45);
  }

  .royale-btn:hover {
    filter: brightness(1.05);
  }
</style>
</head>
<body>

<div class="royale-cabinet">
  <div class="royale-top">
    <div class="crown-pill player">
      <span class="team-tag">아군</span>
      <span id="playerCrownDisplay" class="crown-icons">☆☆☆</span>
    </div>

    <div id="clockBadge" class="clock-badge">
      <span id="clockMode" class="clock-mode">정규전</span>
      <span id="clockTime" class="clock-time">03:00</span>
    </div>

    <div class="crown-pill enemy">
      <span id="enemyCrownDisplay" class="crown-icons">☆☆☆</span>
      <span class="team-tag">적군</span>
    </div>
  </div>

  <div class="arena-frame">
    <div class="quick-tools">
      <button id="muteBtn" class="tool-btn" title="사운드">🔊</button>
      <button id="pauseBtn" class="tool-btn" title="일시정지 (P)">⏸</button>
      <button id="resetBtn" class="tool-btn" title="재시작">↻</button>
    </div>

    <canvas id="royaleCanvas" width="424" height="610"></canvas>

    <div id="royaleModal" class="royale-modal">
      <h2 id="modalBanner" class="modal-banner">VICTORY</h2>
      <p id="modalDesc" class="modal-desc">적 킹 타워를 파괴했습니다!</p>
      <div class="summary-grid">
        <div class="summary-box"><span>총 피해량</span><strong id="outDmg">0</strong></div>
        <div class="summary-box"><span>적 유닛 처치</span><strong id="outKills">0</strong></div>
        <div class="summary-box"><span>소모 엘릭서</span><strong id="outElixir">0</strong></div>
        <div class="summary-box"><span>카드 사용</span><strong id="outSpawns">0</strong></div>
      </div>
      <button id="modalBtn" class="royale-btn">다시 전투</button>
    </div>
  </div>

  <div class="royale-deck-area">
    <div class="elixir-bar-wrap">
      <div class="elixir-drop"><span id="elixirCountNum">5</span></div>
      <div class="elixir-tube">
        <div id="elixirLiquid" class="elixir-liquid"></div>
        <div class="elixir-divisions">
          <span></span><span></span><span></span><span></span><span></span>
          <span></span><span></span><span></span><span></span><span></span>
        </div>
        <div id="elixirText" class="elixir-label">5.0 / 10</div>
      </div>
    </div>

    <div class="cards-row">
      <div id="handGrid" class="hand-grid"></div>
      <div class="next-slot">
        <span class="next-caption">다음</span>
        <span id="nextIcon" class="next-icon">🔥</span>
        <span id="nextName" class="next-name">파이어볼</span>
        <span id="nextCost" class="next-cost">4 엘릭서</span>
      </div>
    </div>
  </div>

  <div class="royale-hint">
    카드 클릭 또는 <b>1~4</b>키 선택 · 아군 진영 클릭 소환(사이드 타워 파괴 시 해당 측면 전진 소환)
  </div>
</div>

<script>
const W = 424;
const H = 610;
const RIVER_Y1 = 287;
const RIVER_Y2 = 323;
const RIVER_CY = (RIVER_Y1 + RIVER_Y2) / 2;
const BRIDGES = [
  { x: 96, w: 54 },
  { x: 328, w: 54 }
];
const DEPLOY_Y = 327;
const MAX_ELIXIR = 10;

class RoyaleAudio {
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

  tone(f1, f2, dur, type, vol, delay = 0) {
    const ctx = this.context();
    if (!ctx) return;
    const t = ctx.currentTime + delay;
    const osc = ctx.createOscillator();
    const g = ctx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(f1, t);
    if (f2) osc.frequency.exponentialRampToValueAtTime(Math.max(20, f2), t + dur);
    g.gain.setValueAtTime(0.0001, t);
    g.gain.linearRampToValueAtTime(vol, t + 0.012);
    g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
    osc.connect(g);
    g.connect(ctx.destination);
    osc.start(t);
    osc.stop(t + dur + 0.02);
  }

  deploy() {
    this.tone(240, 480, 0.11, 'triangle', 0.075);
    this.tone(360, 620, 0.09, 'sine', 0.045, 0.03);
  }

  hit(kind) {
    if (kind === 'arrow') this.tone(860, 380, 0.06, 'triangle', 0.035);
    else if (kind === 'dragon') this.tone(280, 120, 0.14, 'sawtooth', 0.05);
    else this.tone(175, 80, 0.08, 'square', 0.04);
  }

  boom() {
    this.tone(135, 35, 0.34, 'sawtooth', 0.11);
    this.tone(85, 28, 0.38, 'triangle', 0.09, 0.03);
  }

  towerDown() {
    this.tone(200, 50, 0.45, 'sawtooth', 0.11);
    this.tone(310, 95, 0.32, 'square', 0.06, 0.07);
  }

  fanfare(win) {
    const seq = win ? [523.25, 659.25, 783.99, 1046.5] : [392.0, 349.23, 311.13, 261.63];
    seq.forEach((n, i) => this.tone(n, null, 0.22, win ? 'triangle' : 'sawtooth', 0.08, i * 0.11));
  }
}

const CARDS = {
  knight: {
    id: 'knight',
    name: '기사',
    cost: 3,
    icon: '⚔️',
    role: '근접 탱커',
    kind: 'unit',
    count: 1,
    spread: 0,
    unit: {
      hp: 540,
      dmg: 50,
      range: 28,
      speed: 58,
      r: 14,
      cd: 0.78,
      sight: 155,
      buildingOnly: false,
      flying: false,
      splash: 0,
      proj: null,
      accent: '#3b82f6'
    }
  },
  archer: {
    id: 'archer',
    name: '아처',
    cost: 3,
    icon: '🏹',
    role: '원거리 2명',
    kind: 'unit',
    count: 2,
    spread: 22,
    unit: {
      hp: 215,
      dmg: 35,
      range: 128,
      speed: 66,
      r: 11,
      cd: 0.72,
      sight: 165,
      buildingOnly: false,
      flying: false,
      splash: 0,
      proj: { speed: 295, color: '#f472b6', size: 3.5, sound: 'arrow' },
      accent: '#ec4899'
    }
  },
  giant: {
    id: 'giant',
    name: '자이언트',
    cost: 5,
    icon: '🗿',
    role: '타워 직행',
    kind: 'unit',
    count: 1,
    spread: 0,
    unit: {
      hp: 1420,
      dmg: 80,
      range: 30,
      speed: 39,
      r: 19,
      cd: 1.05,
      sight: 140,
      buildingOnly: true,
      flying: false,
      splash: 0,
      proj: null,
      accent: '#f97316'
    }
  },
  skarmy: {
    id: 'skarmy',
    name: '해골 군대',
    cost: 3,
    icon: '💀',
    role: '물량 5마리',
    kind: 'unit',
    count: 5,
    spread: 34,
    unit: {
      hp: 75,
      dmg: 27,
      range: 24,
      speed: 78,
      r: 9,
      cd: 0.65,
      sight: 150,
      buildingOnly: false,
      flying: false,
      splash: 0,
      proj: null,
      accent: '#e2e8f0'
    }
  },
  dragon: {
    id: 'dragon',
    name: '베이비 드래곤',
    cost: 4,
    icon: '🐉',
    role: '공중 광역',
    kind: 'unit',
    count: 1,
    spread: 0,
    unit: {
      hp: 690,
      dmg: 58,
      range: 94,
      speed: 68,
      r: 16,
      cd: 0.95,
      sight: 160,
      buildingOnly: false,
      flying: true,
      splash: 34,
      proj: { speed: 245, color: '#fb923c', size: 6, sound: 'dragon' },
      accent: '#10b981'
    }
  },
  fireball: {
    id: 'fireball',
    name: '파이어볼',
    cost: 4,
    icon: '🔥',
    role: '광역 마법',
    kind: 'spell',
    radius: 68,
    unitDmg: 250,
    towerDmg: 120,
    travel: 0.34,
    color: '#f97316'
  }
};

const DECK_LIST = ['knight', 'archer', 'giant', 'skarmy', 'dragon', 'fireball', 'knight', 'archer'];

class CardDeck {
  constructor(list) {
    this.reset(list);
  }

  shuffle(arr) {
    const copy = [...arr];
    for (let i = copy.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [copy[i], copy[j]] = [copy[j], copy[i]];
    }
    return copy;
  }

  reset(list) {
    const s = this.shuffle(list);
    this.hand = s.slice(0, 4);
    this.queue = s.slice(4);
    this.slot = 0;
  }

  current() {
    return CARDS[this.hand[this.slot]];
  }

  next() {
    return CARDS[this.queue[0]];
  }

  pick(i) {
    if (i >= 0 && i < 4) this.slot = i;
  }

  cycle(i) {
    const used = this.hand[i];
    const nextId = this.queue.shift();
    this.hand[i] = nextId;
    this.queue.push(used);
    this.slot = i;
  }
}

function dist(ax, ay, bx, by) {
  return Math.hypot(ax - bx, ay - by);
}

function nearestBridge(x) {
  return Math.abs(x - BRIDGES[0].x) < Math.abs(x - BRIDGES[1].x) ? BRIDGES[0] : BRIDGES[1];
}

function nextPoint(u, target) {
  if (u.flying) return { x: target.x, y: target.y };
  const southToNorth = u.y > RIVER_Y2 && target.y < RIVER_Y1;
  const northToSouth = u.y < RIVER_Y1 && target.y > RIVER_Y2;
  if (southToNorth || northToSouth) {
    const br = nearestBridge(u.x);
    const enterY = southToNorth ? RIVER_Y2 + 6 : RIVER_Y1 - 6;
    const exitY = southToNorth ? RIVER_Y1 - 8 : RIVER_Y2 + 8;
    if (Math.abs(u.x - br.x) > 12 && Math.abs(u.y - RIVER_CY) > 22) {
      return { x: br.x, y: enterY };
    }
    return { x: br.x, y: exitY };
  }
  return { x: target.x, y: target.y };
}

function canDeploy(x, y, card, towers) {
  if (x < 18 || x > W - 18 || y < 22 || y > H - 20) return false;
  if (card.kind === 'spell') return true;
  if (y > RIVER_Y1 - 6 && y < RIVER_Y2 + 6) return false;
  if (y >= DEPLOY_Y) return true;

  const leftAlive = towers.some(t => t.id === 'e_left' && t.hp > 0);
  const rightAlive = towers.some(t => t.id === 'e_right' && t.hp > 0);
  if (x < W / 2 && !leftAlive && y >= 172) return true;
  if (x >= W / 2 && !rightAlive && y >= 172) return true;
  return false;
}

function makeTowers() {
  return [
    { id: 'e_king', team: 'enemy', x: 212, y: 64, hp: 2100, maxHp: 2100, r: 29, range: 138, dmg: 42, cdMax: 0.95, cd: 0, king: true, awake: false, flash: 0, recoil: 0 },
    { id: 'e_left', team: 'enemy', x: 96, y: 152, hp: 1150, maxHp: 1150, r: 21, range: 128, dmg: 32, cdMax: 0.85, cd: 0, king: false, awake: true, flash: 0, recoil: 0 },
    { id: 'e_right', team: 'enemy', x: 328, y: 152, hp: 1150, maxHp: 1150, r: 21, range: 128, dmg: 32, cdMax: 0.85, cd: 0, king: false, awake: true, flash: 0, recoil: 0 },
    { id: 'p_king', team: 'player', x: 212, y: 546, hp: 2100, maxHp: 2100, r: 29, range: 138, dmg: 42, cdMax: 0.95, cd: 0, king: true, awake: false, flash: 0, recoil: 0 },
    { id: 'p_left', team: 'player', x: 96, y: 458, hp: 1150, maxHp: 1150, r: 21, range: 128, dmg: 32, cdMax: 0.85, cd: 0, king: false, awake: true, flash: 0, recoil: 0 },
    { id: 'p_right', team: 'player', x: 328, y: 458, hp: 1150, maxHp: 1150, r: 21, range: 128, dmg: 32, cdMax: 0.85, cd: 0, king: false, awake: true, flash: 0, recoil: 0 }
  ];
}

function makeUnit(team, cardId, x, y) {
  const c = CARDS[cardId];
  const u = c.unit;
  const enemy = team === 'enemy';
  return {
    team,
    cardId,
    x,
    y,
    vx: 0,
    vy: enemy ? 1 : -1,
    hp: u.hp,
    maxHp: u.hp,
    dmg: u.dmg,
    range: u.range,
    speed: u.speed,
    r: u.r,
    cdMax: u.cd,
    cd: 0.25,
    sight: u.sight,
    buildingOnly: u.buildingOnly,
    flying: u.flying,
    splash: u.splash,
    proj: u.proj ? { ...u.proj } : null,
    accent: enemy ? '#ef4444' : u.accent,
    phase: Math.random() * Math.PI * 2,
    flash: 0,
    swing: 0
  };
}

class BotOpponent {
  constructor() {
    this.reset();
  }

  reset() {
    this.elixir = 5;
    this.timer = 1.4;
    this.lane = 0;
  }

  tick(dt, mult, state, deployFn) {
    this.elixir = Math.min(MAX_ELIXIR, this.elixir + dt * 0.72 * mult);
    this.timer -= dt;
    if (this.timer > 0) return;

    const threats = state.units.filter(u => u.team === 'player' && u.y < 320 && u.hp > 0);
    let cardId = 'knight';
    let x = this.lane % 2 === 0 ? 96 : 328;
    let y = 190;

    if (threats.length >= 3 && this.elixir >= 4) {
      cardId = Math.random() < 0.5 ? 'fireball' : 'dragon';
      const ax = threats.reduce((s, u) => s + u.x, 0) / threats.length;
      const ay = threats.reduce((s, u) => s + u.y, 0) / threats.length;
      x = cardId === 'fireball' ? ax : (ax < W / 2 ? 96 : 328);
      y = cardId === 'fireball' ? ay : 188;
    } else if (this.elixir >= 8) {
      const pool = ['giant', 'dragon', 'skarmy', 'archer', 'knight'];
      cardId = pool[Math.floor(Math.random() * pool.length)];
      x = (this.lane % 2 === 0 ? 96 : 328) + (Math.random() * 24 - 12);
      y = 182;
      this.lane++;
    } else if (this.elixir >= 4) {
      const pool = ['knight', 'archer', 'skarmy', 'dragon'];
      cardId = pool[Math.floor(Math.random() * pool.length)];
      x = (this.lane % 2 === 0 ? 96 : 328) + (Math.random() * 24 - 12);
      y = 192;
      this.lane++;
    } else {
      this.timer = 0.6;
      return;
    }

    const c = CARDS[cardId];
    if (this.elixir >= c.cost) {
      this.elixir -= c.cost;
      deployFn('enemy', cardId, x, y);
      this.timer = Math.max(1.15, 2.35 - mult * 0.35);
    } else {
      this.timer = 0.5;
    }
  }
}

class RoyaleGame {
  constructor() {
    this.canvas = document.getElementById('royaleCanvas');
    this.ctx = this.canvas.getContext('2d');
    this.audio = new RoyaleAudio();
    this.deck = new CardDeck(DECK_LIST);
    this.bot = new BotOpponent();
    this.cursor = { x: W / 2, y: 440, over: false };
    this.paused = false;
    this.lastTime = 0;
    this.shake = 0;

    this.bindUI();
    this.restart();
    requestAnimationFrame(t => this.loop(t));
  }

  restart() {
    this.elixir = 5;
    this.clock = 180;
    this.sudden = false;
    this.over = false;
    this.paused = false;
    this.shake = 0;

    this.towers = makeTowers();
    this.units = [];
    this.shots = [];
    this.spells = [];
    this.sparks = [];
    this.popups = [];

    this.metrics = { dmg: 0, kills: 0, elixir: 0, spawns: 0 };
    this.deck.reset(DECK_LIST);
    this.bot.reset();

    document.getElementById('royaleModal').classList.remove('show');
    document.getElementById('pauseBtn').textContent = '⏸';
    this.renderCards();
    this.renderHUD();
  }

  bindUI() {
    this.canvas.addEventListener('pointermove', e => {
      const r = this.canvas.getBoundingClientRect();
      this.cursor.x = ((e.clientX - r.left) / r.width) * W;
      this.cursor.y = ((e.clientY - r.top) / r.height) * H;
      this.cursor.over = true;
    });

    this.canvas.addEventListener('pointerleave', () => {
      this.cursor.over = false;
    });

    this.canvas.addEventListener('pointerdown', e => {
      if (this.over || this.paused) return;
      this.audio.context();
      const r = this.canvas.getBoundingClientRect();
      const x = ((e.clientX - r.left) / r.width) * W;
      const y = ((e.clientY - r.top) / r.height) * H;
      this.playerDeploy(x, y);
    });

    window.addEventListener('keydown', e => {
      if (e.key >= '1' && e.key <= '4') {
        this.deck.pick(parseInt(e.key, 10) - 1);
        this.renderCards();
      } else if (e.key === 'p' || e.key === 'P') {
        this.togglePause();
      }
    });

    document.getElementById('pauseBtn').addEventListener('click', () => this.togglePause());
    document.getElementById('resetBtn').addEventListener('click', () => this.restart());
    document.getElementById('modalBtn').addEventListener('click', () => {
      if (this.paused && !this.over) this.togglePause();
      else this.restart();
    });
    document.getElementById('muteBtn').addEventListener('click', () => {
      const m = this.audio.toggle();
      document.getElementById('muteBtn').textContent = m ? '🔇' : '🔊';
    });
  }

  togglePause() {
    if (this.over) return;
    this.paused = !this.paused;
    document.getElementById('pauseBtn').textContent = this.paused ? '▶' : '⏸';
    const modal = document.getElementById('royaleModal');
    if (this.paused) {
      document.getElementById('modalBanner').textContent = 'PAUSED';
      document.getElementById('modalBanner').style.color = '#93c5fd';
      document.getElementById('modalDesc').textContent = '전투가 일시 정지되었습니다.';
      document.getElementById('modalBtn').textContent = '계속하기';
      modal.classList.add('show');
    } else {
      modal.classList.remove('show');
      this.lastTime = performance.now();
    }
  }

  elixirMult() {
    return this.sudden || this.clock <= 60 ? 2 : 1;
  }

  playerDeploy(x, y) {
    const slot = this.deck.slot;
    const card = this.deck.current();
    if (!canDeploy(x, y, card, this.towers)) {
      this.addPopup(x, y, '소환 불가', '#f87171', 12);
      return;
    }
    if (this.elixir < card.cost) {
      this.addPopup(x, y, '엘릭서 부족', '#e879f9', 12);
      return;
    }
    this.elixir -= card.cost;
    this.metrics.elixir += card.cost;
    this.spawnCard('player', card.id, x, y);
    this.deck.cycle(slot);
    this.renderCards();
  }

  spawnCard(team, cardId, x, y) {
    const c = CARDS[cardId];
    this.audio.deploy();
    if (c.kind === 'spell') {
      this.spells.push({
        team,
        x,
        y,
        r: c.radius,
        uDmg: c.unitDmg,
        tDmg: c.towerDmg,
        t: 0,
        dur: c.travel
      });
      this.addSparks(x, y, c.color, 14);
      return;
    }

    for (let i = 0; i < c.count; i++) {
      let ox = 0;
      let oy = 0;
      if (c.count > 1) {
        const ang = (Math.PI * 2 * i) / c.count;
        const rad = c.spread * (0.45 + 0.55 * ((i % 2) * 0.5 + 0.5));
        ox = Math.cos(ang) * rad;
        oy = Math.sin(ang) * rad * 0.65;
      }
      const ux = Math.max(20, Math.min(W - 20, x + ox));
      const uy = Math.max(28, Math.min(H - 24, y + oy));
      const unit = makeUnit(team, cardId, ux, uy);
      this.units.push(unit);
      this.addSparks(ux, uy, unit.accent, 8);
      if (team === 'player') this.metrics.spawns++;
    }
  }

  hurt(team, target, amt, splash = false) {
    if (!target || target.hp <= 0) return;
    const d = Math.max(1, Math.round(amt));
    const alive = target.hp > 0;
    target.hp -= d;
    target.flash = 0.12;
    if (team === 'player') this.metrics.dmg += d;
    if (!splash || d >= 35) {
      this.addPopup(target.x + (Math.random() * 14 - 7), target.y - target.r - 8, `-${d}`, team === 'player' ? '#fde047' : '#fca5a5', 12);
    }
    if (alive && target.hp <= 0) {
      target.hp = 0;
      this.onDown(team, target);
    }
  }

  onDown(team, target) {
    this.addSparks(target.x, target.y, target.king ? '#fde047' : '#f87171', 22);
    if (target.king !== undefined) {
      this.audio.towerDown();
      this.shake = Math.max(this.shake, target.king ? 11 : 6.5);
      this.addPopup(target.x, target.y - 16, '타워 파괴!', '#fde047', 16);
      this.renderHUD();
      if (target.king) {
        this.endMatch(target.team === 'enemy' ? 'player' : 'enemy', target.team === 'enemy' ? '적 킹 타워를 무너뜨렸습니다!' : '아군 킹 타워가 함락되었습니다.');
      }
    } else if (team === 'player' && target.r <= 20) {
      this.metrics.kills++;
    }
  }

  pickTarget(u) {
    const foe = u.team === 'player' ? 'enemy' : 'player';
    let best = null;
    let bestScore = Infinity;

    if (!u.buildingOnly) {
      for (const o of this.units) {
        if (o.team !== foe || o.hp <= 0) continue;
        const d = dist(u.x, u.y, o.x, o.y);
        if (d <= u.sight && d < bestScore) {
          bestScore = d;
          best = o;
        }
      }
    }
    if (best) return best;

    for (const t of this.towers) {
      if (t.team !== foe || t.hp <= 0) continue;
      const d = dist(u.x, u.y, t.x, t.y) + (t.king ? 95 : 0);
      if (d < bestScore) {
        bestScore = d;
        best = t;
      }
    }
    return best;
  }

  update(dt) {
    if (this.paused || this.over) {
      this.updateFX(dt);
      return;
    }

    if (!this.sudden) {
      this.clock -= dt;
      if (this.clock <= 0) {
        this.clock = 0;
        const pc = this.crowns('enemy');
        const ec = this.crowns('player');
        if (pc > ec) return this.endMatch('player', '크라운 우세로 승리했습니다!');
        if (ec > pc) return this.endMatch('enemy', '크라운 열세로 패배했습니다.');
        this.sudden = true;
        this.addPopup(W / 2, H / 2, '서든데스! (2배 엘릭서)', '#fca5a5', 17);
      }
    } else {
      this.clock += dt;
      if (this.clock >= 120) {
        const pHp = this.teamHp('player');
        const eHp = this.teamHp('enemy');
        return this.endMatch(pHp >= eHp ? 'player' : 'enemy', '연장전 종료 · 타워 체력 판정');
      }
    }

    const mult = this.elixirMult();
    this.elixir = Math.min(MAX_ELIXIR, this.elixir + dt * 0.72 * mult);
    this.bot.tick(dt, mult, this, (tm, id, x, y) => this.spawnCard(tm, id, x, y));

    for (const u of this.units) {
      if (u.hp <= 0) continue;
      u.phase += dt * u.speed * 0.14;
      if (u.flash > 0) u.flash = Math.max(0, u.flash - dt);
      if (u.swing > 0) u.swing = Math.max(0, u.swing - dt);
      if (u.cd > 0) u.cd = Math.max(0, u.cd - dt);

      const target = this.pickTarget(u);
      if (!target) continue;
      const d = dist(u.x, u.y, target.x, target.y);

      if (d <= u.range + target.r) {
        u.vx = (target.x - u.x) / Math.max(1, d);
        u.vy = (target.y - u.y) / Math.max(1, d);
        if (u.cd <= 0) {
          u.cd = u.cdMax;
          u.swing = 0.22;
          if (u.proj) {
            this.audio.hit(u.proj.sound);
            this.shots.push({
              team: u.team,
              x: u.x,
              y: u.y,
              target,
              dmg: u.dmg,
              splash: u.splash,
              speed: u.proj.speed,
              color: u.proj.color,
              size: u.proj.size
            });
          } else {
            this.audio.hit('melee');
            if (u.splash > 0) this.splashHit(u.team, target.x, target.y, u.splash, u.dmg, 0.5);
            else this.hurt(u.team, target, u.dmg, false);
          }
        }
      } else {
        const wp = nextPoint(u, target);
        const dx = wp.x - u.x;
        const dy = wp.y - u.y;
        const len = Math.hypot(dx, dy) || 1;
        let mx = (dx / len) * u.speed;
        let my = (dy / len) * u.speed;

        if (!u.flying) {
          for (const o of this.units) {
            if (o === u || o.hp <= 0 || o.flying) continue;
            const sd = dist(u.x, u.y, o.x, o.y);
            const minS = u.r + o.r + 2;
            if (sd > 0 && sd < minS) {
              const p = ((minS - sd) / minS) * u.speed * 0.65;
              mx += ((u.x - o.x) / sd) * p;
              my += ((u.y - o.y) / sd) * p;
            }
          }
        }
        u.x += mx * dt;
        u.y += my * dt;
        u.vx = mx;
        u.vy = my;
      }
    }

    for (const t of this.towers) {
      if (t.hp <= 0) continue;
      if (t.flash > 0) t.flash = Math.max(0, t.flash - dt);
      if (t.recoil > 0) t.recoil = Math.max(0, t.recoil - dt);
      if (t.cd > 0) t.cd = Math.max(0, t.cd - dt);
      if (t.king && !t.awake && t.hp < t.maxHp) t.awake = true;
      if (t.king && !t.awake) continue;

      const foe = t.team === 'player' ? 'enemy' : 'player';
      let bestU = null;
      let bestD = t.range;
      for (const u of this.units) {
        if (u.team !== foe || u.hp <= 0) continue;
        const d = dist(t.x, t.y, u.x, u.y);
        if (d <= bestD + u.r) {
          bestD = d;
          bestU = u;
        }
      }
      if (bestU && t.cd <= 0) {
        t.cd = t.cdMax;
        t.recoil = 0.16;
        this.audio.hit('arrow');
        this.shots.push({
          team: t.team,
          x: t.x,
          y: t.y - 6,
          target: bestU,
          dmg: t.dmg,
          splash: 0,
          speed: 340,
          color: t.team === 'player' ? '#60a5fa' : '#f87171',
          size: 4.5
        });
      }
    }

    for (let i = this.shots.length - 1; i >= 0; i--) {
      const s = this.shots[i];
      if (!s.target || s.target.hp <= 0) {
        this.shots.splice(i, 1);
        continue;
      }
      const dx = s.target.x - s.x;
      const dy = s.target.y - s.y;
      const d = Math.hypot(dx, dy) || 1;
      const step = s.speed * dt;
      if (d <= step + s.target.r * 0.5) {
        if (s.splash > 0) {
          this.splashHit(s.team, s.target.x, s.target.y, s.splash, s.dmg, 0.5);
          this.addSparks(s.target.x, s.target.y, s.color, 10);
        } else {
          this.hurt(s.team, s.target, s.dmg, false);
        }
        this.shots.splice(i, 1);
      } else {
        s.x += (dx / d) * step;
        s.y += (dy / d) * step;
      }
    }

    for (let i = this.spells.length - 1; i >= 0; i--) {
      const sp = this.spells[i];
      sp.t += dt;
      if (sp.t >= sp.dur) {
        this.audio.boom();
        this.shake = Math.max(this.shake, 7.5);
        this.addSparks(sp.x, sp.y, '#fb923c', 26);
        const foe = sp.team === 'player' ? 'enemy' : 'player';
        for (const u of this.units) {
          if (u.team === foe && u.hp > 0 && dist(sp.x, sp.y, u.x, u.y) <= sp.r + u.r) {
            this.hurt(sp.team, u, sp.uDmg, true);
          }
        }
        for (const t of this.towers) {
          if (t.team === foe && t.hp > 0 && dist(sp.x, sp.y, t.x, t.y) <= sp.r + t.r) {
            this.hurt(sp.team, t, sp.tDmg, true);
          }
        }
        this.spells.splice(i, 1);
      }
    }

    this.units = this.units.filter(u => u.hp > 0);
    this.updateFX(dt);
    this.renderHUD();
    this.renderCards();
  }

  splashHit(team, cx, cy, r, dmg, edge) {
    const foe = team === 'player' ? 'enemy' : 'player';
    for (const u of this.units) {
      if (u.team === foe && u.hp > 0) {
        const d = dist(cx, cy, u.x, u.y);
        if (d <= r + u.r) {
          const f = Math.max(edge, 1 - (d / (r + u.r)) * (1 - edge));
          this.hurt(team, u, dmg * f, true);
        }
      }
    }
    for (const t of this.towers) {
      if (t.team === foe && t.hp > 0) {
        const d = dist(cx, cy, t.x, t.y);
        if (d <= r + t.r) this.hurt(team, t, dmg * edge, true);
      }
    }
  }

  updateFX(dt) {
    if (this.shake > 0) this.shake = Math.max(0, this.shake - dt * 28);
    for (let i = this.sparks.length - 1; i >= 0; i--) {
      const p = this.sparks[i];
      p.life -= dt;
      p.x += p.vx * dt;
      p.y += p.vy * dt;
      if (p.life <= 0) this.sparks.splice(i, 1);
    }
    for (let i = this.popups.length - 1; i >= 0; i--) {
      const m = this.popups[i];
      m.life -= dt;
      m.y -= 25 * dt;
      if (m.life <= 0) this.popups.splice(i, 1);
    }
  }

  addSparks(x, y, color, n) {
    for (let i = 0; i < n; i++) {
      const a = (Math.PI * 2 * i) / n + (Math.random() - 0.5) * 0.3;
      const sp = 35 + Math.random() * 85;
      this.sparks.push({ x, y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, r: 2.5 + Math.random() * 3, color, life: 0.4, max: 0.4 });
    }
  }

  addPopup(x, y, text, color, size) {
    this.popups.push({ x, y, text, color, size, life: 0.78, max: 0.78 });
  }

  crowns(team) {
    return this.towers.filter(t => t.team === team && t.hp <= 0).length;
  }

  teamHp(team) {
    return this.towers.filter(t => t.team === team && t.hp > 0).reduce((s, t) => s + t.hp, 0);
  }

  endMatch(winner, desc) {
    if (this.over) return;
    this.over = true;
    this.audio.fanfare(winner === 'player');
    const modal = document.getElementById('royaleModal');
    const banner = document.getElementById('modalBanner');
    banner.textContent = winner === 'player' ? 'VICTORY!' : 'DEFEAT';
    banner.style.color = winner === 'player' ? '#fde047' : '#f87171';
    document.getElementById('modalDesc').textContent = desc;
    document.getElementById('modalBtn').textContent = '다시 전투';
    document.getElementById('outDmg').textContent = this.metrics.dmg.toLocaleString();
    document.getElementById('outKills').textContent = String(this.metrics.kills);
    document.getElementById('outElixir').textContent = String(this.metrics.elixir);
    document.getElementById('outSpawns').textContent = String(this.metrics.spawns);
    modal.classList.add('show');
  }

  renderHUD() {
    const pC = this.crowns('enemy');
    const eC = this.crowns('player');
    document.getElementById('playerCrownDisplay').textContent = '★'.repeat(pC) + '☆'.repeat(3 - pC);
    document.getElementById('enemyCrownDisplay').textContent = '★'.repeat(eC) + '☆'.repeat(3 - eC);

    const s = Math.max(0, Math.floor(this.clock));
    document.getElementById('clockTime').textContent = `${String(Math.floor(s / 60)).padStart(2, '0')}:${String(s % 60).padStart(2, '0')}`;

    const badge = document.getElementById('clockBadge');
    const mode = document.getElementById('clockMode');
    badge.classList.remove('double', 'sudden');
    if (this.sudden) {
      badge.classList.add('sudden');
      mode.textContent = '서든데스 2X';
    } else if (this.clock <= 60) {
      badge.classList.add('double');
      mode.textContent = '2배 엘릭서';
    } else {
      mode.textContent = '정규전';
    }

    document.getElementById('elixirCountNum').textContent = String(Math.floor(this.elixir));
    document.getElementById('elixirLiquid').style.width = `${(this.elixir / MAX_ELIXIR) * 100}%`;
    document.getElementById('elixirText').textContent = `${this.elixir.toFixed(1)} / ${MAX_ELIXIR}`;
  }

  renderCards() {
    const grid = document.getElementById('handGrid');
    grid.innerHTML = '';
    this.deck.hand.forEach((id, idx) => {
      const c = CARDS[id];
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = `royale-card${idx === this.deck.slot ? ' picked' : ''}${this.elixir < c.cost ? ' locked' : ''}`;
      btn.innerHTML = `
        <span class="card-elixir-orb">${c.cost}</span>
        <span class="card-key">${idx + 1}</span>
        <span class="card-emblem">${c.icon}</span>
        <span class="card-title">${c.name}</span>
        <span class="card-role">${c.role}</span>
      `;
      btn.addEventListener('click', () => {
        this.deck.pick(idx);
        this.renderCards();
      });
      grid.appendChild(btn);
    });

    const nxt = this.deck.next();
    document.getElementById('nextIcon').textContent = nxt.icon;
    document.getElementById('nextName').textContent = nxt.name;
    document.getElementById('nextCost').textContent = `${nxt.cost} 엘릭서`;
  }

  draw() {
    const ctx = this.ctx;
    ctx.save();
    if (this.shake > 0) {
      ctx.translate((Math.random() - 0.5) * this.shake, (Math.random() - 0.5) * this.shake);
    }

    // 1. 아레나 잔디 및 석조 테두리
    const grass = ctx.createLinearGradient(0, 0, 0, H);
    grass.addColorStop(0, '#3a7d2c');
    grass.addColorStop(0.5, '#4e9a38');
    grass.addColorStop(1, '#3b7e2d');
    ctx.fillStyle = grass;
    ctx.fillRect(0, 0, W, H);

    const tile = 36;
    for (let y = 0; y < H; y += tile) {
      for (let x = 0; x < W; x += tile) {
        if (((Math.floor(x / tile) + Math.floor(y / tile)) & 1) === 0) {
          ctx.fillStyle = 'rgba(255, 255, 255, 0.04)';
          ctx.fillRect(x, y, tile, tile);
        }
      }
    }

    // 아레나 석조 프레임 & 관중석 깃발
    ctx.strokeStyle = '#94a3b8';
    ctx.lineWidth = 6;
    ctx.strokeRect(3, 3, W - 6, H - 6);

    const flags = [36, 154, 270, 388];
    flags.forEach((fx, i) => {
      ctx.fillStyle = i < 2 ? '#dc2626' : '#2563eb';
      ctx.beginPath();
      ctx.moveTo(fx - 6, 8);
      ctx.lineTo(fx + 6, 8);
      ctx.lineTo(fx, 18);
      ctx.closePath();
      ctx.fill();
    });

    // 2. 소환 가능 영역 표시
    const sel = this.deck.current();
    if (!this.over && sel.kind !== 'spell') {
      ctx.fillStyle = 'rgba(96, 165, 250, 0.11)';
      ctx.fillRect(8, DEPLOY_Y, W - 16, H - DEPLOY_Y - 8);
      if (!this.towers.some(t => t.id === 'e_left' && t.hp > 0)) {
        ctx.fillRect(8, 172, W / 2 - 8, DEPLOY_Y - 172);
      }
      if (!this.towers.some(t => t.id === 'e_right' && t.hp > 0)) {
        ctx.fillRect(W / 2, 172, W / 2 - 8, DEPLOY_Y - 172);
      }
      ctx.strokeStyle = 'rgba(191, 219, 254, 0.45)';
      ctx.setLineDash([5, 4]);
      ctx.beginPath();
      ctx.moveTo(10, DEPLOY_Y);
      ctx.lineTo(W - 10, DEPLOY_Y);
      ctx.stroke();
      ctx.setLineDash([]);
    }

    // 3. 로얄 강 & 다리
    const water = ctx.createLinearGradient(0, RIVER_Y1, 0, RIVER_Y2);
    water.addColorStop(0, '#0284c7');
    water.addColorStop(0.5, '#0ea5e9');
    water.addColorStop(1, '#0369a1');
    ctx.fillStyle = water;
    ctx.fillRect(0, RIVER_Y1, W, RIVER_Y2 - RIVER_Y1);

    ctx.strokeStyle = 'rgba(240, 249, 255, 0.4)';
    ctx.lineWidth = 1.5;
    const shift = (performance.now() * 0.025) % 28;
    for (let x = -28 + shift; x < W; x += 28) {
      ctx.beginPath();
      ctx.moveTo(x, RIVER_CY - 4);
      ctx.lineTo(x + 13, RIVER_CY + 3);
      ctx.stroke();
    }

    for (const b of BRIDGES) {
      const bx = b.x - b.w / 2;
      const by = RIVER_Y1 - 4;
      const bh = RIVER_Y2 - RIVER_Y1 + 8;
      ctx.fillStyle = '#5c2d0c';
      ctx.fillRect(bx, by, b.w, bh);
      ctx.fillStyle = '#d97706';
      for (let py = by + 3; py < by + bh - 3; py += 7) {
        ctx.fillRect(bx + 2, py, b.w - 4, 4);
      }
      ctx.strokeStyle = '#fde68a';
      ctx.lineWidth = 1.5;
      ctx.strokeRect(bx, by, b.w, bh);
    }

    // 4. 타워 렌더링
    for (const t of this.towers) {
      if (t.hp <= 0) continue;
      const offY = t.team === 'player' ? t.recoil * 6 : -t.recoil * 6;
      const tx = t.x;
      const ty = t.y + offY;

      ctx.fillStyle = 'rgba(0, 0, 0, 0.36)';
      ctx.beginPath();
      ctx.ellipse(tx, ty + t.r * 0.68, t.r * 1.08, t.r * 0.46, 0, 0, Math.PI * 2);
      ctx.fill();

      const bodyGrad = ctx.createRadialGradient(tx - t.r * 0.3, ty - t.r * 0.3, 4, tx, ty, t.r);
      if (t.flash > 0) {
        bodyGrad.addColorStop(0, '#ffffff');
        bodyGrad.addColorStop(1, '#e2e8f0');
      } else if (t.team === 'player') {
        bodyGrad.addColorStop(0, '#60a5fa');
        bodyGrad.addColorStop(1, t.king ? '#1e3a8a' : '#1d4ed8');
      } else {
        bodyGrad.addColorStop(0, '#f87171');
        bodyGrad.addColorStop(1, t.king ? '#7f1d1d' : '#b91c1c');
      }
      ctx.fillStyle = bodyGrad;
      ctx.beginPath();
      ctx.arc(tx, ty, t.r, 0, Math.PI * 2);
      ctx.fill();

      ctx.lineWidth = t.king ? 3.5 : 2.5;
      ctx.strokeStyle = t.king ? '#fde047' : '#f1f5f9';
      ctx.stroke();

      if (t.king) {
        ctx.fillStyle = t.awake ? '#facc15' : '#94a3b8';
        ctx.beginPath();
        ctx.moveTo(tx - 11, ty - 3);
        ctx.lineTo(tx - 13, ty - 16);
        ctx.lineTo(tx - 4, ty - 9);
        ctx.lineTo(tx, ty - 18);
        ctx.lineTo(tx + 4, ty - 9);
        ctx.lineTo(tx + 13, ty - 16);
        ctx.lineTo(tx + 11, ty - 3);
        ctx.closePath();
        ctx.fill();
      }

      this.drawBar(ctx, tx, ty - t.r - 12, t.king ? 50 : 38, 6, t.hp, t.maxHp, t.team);
    }

    // 5. 지상 & 공중 유닛 렌더링
    [false, true].forEach(isFly => {
      for (const u of this.units) {
        if (u.hp <= 0 || Boolean(u.flying) !== isFly) continue;
        const hop = u.flying ? Math.sin(u.phase * 1.4) * 4.5 : Math.abs(Math.sin(u.phase)) * 2.5;
        const uy = u.y - hop - (u.flying ? 10 : 0);
        const scale = u.swing > 0 ? 1 + Math.sin((u.swing / 0.22) * Math.PI) * 0.22 : 1;
        const r = u.r * scale;

        ctx.fillStyle = 'rgba(0, 0, 0, 0.3)';
        ctx.beginPath();
        ctx.ellipse(u.x, u.y + u.r * 0.55, u.r * 0.85, u.r * 0.35, 0, 0, Math.PI * 2);
        ctx.fill();

        if (u.cardId === 'dragon') {
          const flap = Math.sin(u.phase * 2.2) * 8;
          ctx.fillStyle = u.flash > 0 ? '#fff' : '#059669';
          ctx.beginPath();
          ctx.ellipse(u.x - r - 4, uy + flap * 0.4, 8, 4.5, -0.3, 0, Math.PI * 2);
          ctx.ellipse(u.x + r + 4, uy + flap * 0.4, 8, 4.5, 0.3, 0, Math.PI * 2);
          ctx.fill();
        }

        ctx.fillStyle = u.flash > 0 ? '#ffffff' : u.accent;
        ctx.beginPath();
        ctx.arc(u.x, uy, r, 0, Math.PI * 2);
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = u.team === 'player' ? '#ffffff' : '#1e1b4b';
        ctx.stroke();

        const ang = Math.atan2(u.vy || (u.team === 'enemy' ? 1 : -1), u.vx || 0);
        ctx.fillStyle = '#fef08a';
        ctx.beginPath();
        ctx.arc(u.x + Math.cos(ang) * (r * 0.4), uy + Math.sin(ang) * (r * 0.4), Math.max(2.5, r * 0.26), 0, Math.PI * 2);
        ctx.fill();

        this.drawBar(ctx, u.x, uy - r - 9, Math.max(22, u.r * 2.1), 4.5, u.hp, u.maxHp, u.team);
      }
    });

    // 6. 투사체 & 파이어볼
    for (const s of this.shots) {
      ctx.fillStyle = s.color;
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.size, 0, Math.PI * 2);
      ctx.fill();
    }

    for (const sp of this.spells) {
      const p = Math.min(1, sp.t / sp.dur);
      const sy = sp.team === 'player' ? H + 20 : -20;
      const fy = sy + (sp.y - sy) * p;
      ctx.strokeStyle = 'rgba(251, 146, 60, 0.75)';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(sp.x, sp.y, sp.r, 0, Math.PI * 2);
      ctx.stroke();

      const fg = ctx.createRadialGradient(sp.x, fy, 2, sp.x, fy, sp.r * 0.5);
      fg.addColorStop(0, '#fef08a');
      fg.addColorStop(0.55, '#f97316');
      fg.addColorStop(1, 'rgba(220, 38, 38, 0.15)');
      ctx.fillStyle = fg;
      ctx.beginPath();
      ctx.arc(sp.x, fy, sp.r * 0.5, 0, Math.PI * 2);
      ctx.fill();
    }

    // 7. 소환 범위 미리보기
    if (this.cursor.over && !this.over && !this.paused) {
      const ok = canDeploy(this.cursor.x, this.cursor.y, sel, this.towers) && this.elixir >= sel.cost;
      const rad = sel.kind === 'spell' ? sel.radius : sel.unit.r;
      ctx.strokeStyle = ok ? 'rgba(74, 222, 128, 0.9)' : 'rgba(248, 113, 113, 0.85)';
      ctx.fillStyle = ok ? 'rgba(74, 222, 128, 0.18)' : 'rgba(248, 113, 113, 0.15)';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(this.cursor.x, this.cursor.y, rad, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();
    }

    // 8. 파티클 & 데미지 팝업
    for (const pt of this.sparks) {
      ctx.globalAlpha = Math.max(0, pt.life / pt.max);
      ctx.fillStyle = pt.color;
      ctx.beginPath();
      ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;

    for (const m of this.popups) {
      ctx.globalAlpha = Math.max(0, Math.min(1, (m.life / m.max) * 1.4));
      ctx.font = `900 ${m.size}px 'Segoe UI', 'Malgun Gothic', sans-serif`;
      ctx.textAlign = 'center';
      ctx.strokeStyle = 'rgba(15, 23, 42, 0.9)';
      ctx.lineWidth = 3.5;
      ctx.strokeText(m.text, m.x, m.y);
      ctx.fillStyle = m.color;
      ctx.fillText(m.text, m.x, m.y);
    }
    ctx.globalAlpha = 1;

    ctx.restore();
  }

  drawBar(ctx, x, y, w, h, hp, maxHp, team) {
    const r = Math.max(0, Math.min(1, hp / maxHp));
    ctx.fillStyle = 'rgba(15, 23, 42, 0.88)';
    ctx.fillRect(x - w / 2 - 1, y - 1, w + 2, h + 2);
    ctx.fillStyle = team === 'player' ? '#38bdf8' : '#f87171';
    ctx.fillRect(x - w / 2, y, w * r, h);
  }

  loop(ts) {
    if (!this.lastTime) this.lastTime = ts;
    const dt = Math.min(0.05, Math.max(0, (ts - this.lastTime) / 1000));
    this.lastTime = ts;
    this.update(dt);
    this.draw();
    requestAnimationFrame(t => this.loop(t));
  }
}

window.addEventListener('DOMContentLoaded', () => new RoyaleGame());
</script>
</body>
</html>
