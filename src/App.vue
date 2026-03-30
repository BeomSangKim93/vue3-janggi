<script setup>
import { computed, ref } from "vue";

const BOARD_WIDTH = 9;
const BOARD_HEIGHT = 10;
const AI_DEPTH_MID = 3;
const AI_DEPTH_LATE = 4;
const MATE_SCORE = 190000;
const RECORD_STORAGE_KEY = "vue3-janggi-record-v1";

const PIECE_VALUES = {
  king: 100000,
  chariot: 900,
  cannon: 450,
  horse: 350,
  elephant: 300,
  guard: 220,
  soldier: 100,
};

const PALACE_LINES = [
  [
    { x: 3, y: 0 },
    { x: 4, y: 1 },
    { x: 5, y: 2 },
  ],
  [
    { x: 5, y: 0 },
    { x: 4, y: 1 },
    { x: 3, y: 2 },
  ],
  [
    { x: 3, y: 7 },
    { x: 4, y: 8 },
    { x: 5, y: 9 },
  ],
  [
    { x: 5, y: 7 },
    { x: 4, y: 8 },
    { x: 3, y: 9 },
  ],
];

const palaceDiagonalEdges = buildPalaceDiagonalEdges();

const board = ref(createInitialBoard());
const turn = ref("red");
const winner = ref(null);
const isThinking = ref(false);
const selected = ref(null);
const legalMoves = ref([]);
const moveLog = ref([]);
const cellSize = ref(64);
const showResultModal = ref(false);
const gameRecord = ref(loadGameRecord());
const capturedByRed = ref([]);
const capturedByBlue = ref([]);

let audioContext = null;

const boardStyle = computed(() => ({
  "--cell": `${cellSize.value}px`,
  width: `${BOARD_WIDTH * cellSize.value}px`,
  height: `${BOARD_HEIGHT * cellSize.value}px`,
}));

const statusText = computed(() => {
  if (winner.value === "red") return "대국 종료: 漢(플레이어) 승리";
  if (winner.value === "blue") return "대국 종료: 楚(AI) 승리";
  if (winner.value === "draw") return "대국 종료: 和局(무승부)";
  if (isThinking.value) return "AI가 수를 계산 중입니다...";
  return turn.value === "red" ? "당신 차례: 漢" : "AI 차례: 楚";
});

const playerOutcome = computed(() => {
  if (winner.value === "red") return "win";
  if (winner.value === "blue") return "lose";
  if (winner.value === "draw") return "draw";
  return null;
});

const decisiveGames = computed(
  () => gameRecord.value.wins + gameRecord.value.losses,
);

const winRateText = computed(() => {
  if (decisiveGames.value === 0) return "0.0%";
  return `${((gameRecord.value.wins / decisiveGames.value) * 100).toFixed(1)}%`;
});

const resultBadgeText = computed(() => {
  if (winner.value === "red") return "勝";
  if (winner.value === "blue") return "敗";
  if (winner.value === "draw") return "和";
  return "";
});

const resultTitle = computed(() => {
  if (winner.value === "red") return "승리했습니다";
  if (winner.value === "blue") return "패배했습니다";
  if (winner.value === "draw") return "무승부입니다";
  return "";
});

const resultSummaryText = computed(
  () =>
    `누적 전적 ${gameRecord.value.wins}승 ${gameRecord.value.losses}패 ${gameRecord.value.draws}무 (승률 ${winRateText.value})`,
);

const palaceSegments = computed(() =>
  PALACE_LINES.flatMap((line) => [
    [line[0], line[1]],
    [line[1], line[2]],
  ]),
);

const legalKeySet = computed(() => {
  const set = new Set();
  for (const move of legalMoves.value) {
    set.add(`${move.toX},${move.toY}`);
  }
  return set;
});

function buildPalaceDiagonalEdges() {
  const set = new Set();
  for (const line of PALACE_LINES) {
    const pairs = [
      [line[0], line[1]],
      [line[1], line[2]],
    ];
    for (const [a, b] of pairs) {
      set.add(`${a.x},${a.y}->${b.x},${b.y}`);
      set.add(`${b.x},${b.y}->${a.x},${a.y}`);
    }
  }
  return set;
}

function createInitialBoard() {
  const state = Array.from({ length: BOARD_HEIGHT }, () =>
    Array(BOARD_WIDTH).fill(null),
  );
  let id = 1;

  const put = (x, y, type, side) => {
    state[y][x] = { id: id++, type, side, char: getPieceChar(type, side) };
  };

  // 楚 (AI, 위)
  put(0, 0, "chariot", "blue");
  put(1, 0, "horse", "blue");
  put(2, 0, "elephant", "blue");
  put(3, 0, "guard", "blue");
  put(5, 0, "guard", "blue");
  put(6, 0, "elephant", "blue");
  put(7, 0, "horse", "blue");
  put(8, 0, "chariot", "blue");
  put(4, 1, "king", "blue");
  put(1, 2, "cannon", "blue");
  put(7, 2, "cannon", "blue");
  for (let x = 0; x < BOARD_WIDTH; x += 2) {
    put(x, 3, "soldier", "blue");
  }

  // 漢 (플레이어, 아래)
  put(0, 9, "chariot", "red");
  put(1, 9, "horse", "red");
  put(2, 9, "elephant", "red");
  put(3, 9, "guard", "red");
  put(5, 9, "guard", "red");
  put(6, 9, "elephant", "red");
  put(7, 9, "horse", "red");
  put(8, 9, "chariot", "red");
  put(4, 8, "king", "red");
  put(1, 7, "cannon", "red");
  put(7, 7, "cannon", "red");
  for (let x = 0; x < BOARD_WIDTH; x += 2) {
    put(x, 6, "soldier", "red");
  }

  return state;
}

function getPieceChar(type, side) {
  const chars = {
    king: side === "red" ? "漢" : "楚",
    chariot: "車",
    horse: "馬",
    elephant: "象",
    guard: "士",
    cannon: "包",
    soldier: side === "red" ? "兵" : "卒",
  };
  return chars[type];
}

function getPieceName(type) {
  const names = {
    king: "궁",
    chariot: "차",
    horse: "마",
    elephant: "상",
    guard: "사",
    cannon: "포",
    soldier: "졸/병",
  };
  return names[type] ?? type;
}

function ensureAudioContext() {
  if (typeof window === "undefined") return null;
  const AudioCtor = window.AudioContext || window.webkitAudioContext;
  if (!AudioCtor) return null;

  if (!audioContext) {
    audioContext = new AudioCtor();
  }
  if (audioContext.state === "suspended") {
    audioContext.resume();
  }
  return audioContext;
}

function playMoveSound(kind = "move") {
  const ctx = ensureAudioContext();
  if (!ctx) return;

  const now = ctx.currentTime;
  const gain = ctx.createGain();
  gain.connect(ctx.destination);
  gain.gain.setValueAtTime(0.0001, now);

  if (kind === "capture") {
    const bass = ctx.createOscillator();
    bass.type = "triangle";
    bass.frequency.setValueAtTime(240, now);
    bass.frequency.exponentialRampToValueAtTime(140, now + 0.12);
    gain.gain.exponentialRampToValueAtTime(0.18, now + 0.01);
    gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.15);
    bass.connect(gain);
    bass.start(now);
    bass.stop(now + 0.16);

    const hit = ctx.createOscillator();
    hit.type = "square";
    hit.frequency.setValueAtTime(960, now);
    hit.frequency.exponentialRampToValueAtTime(520, now + 0.06);
    hit.connect(gain);
    hit.start(now);
    hit.stop(now + 0.08);
    return;
  }

  const osc = ctx.createOscillator();
  osc.type = "triangle";
  osc.frequency.setValueAtTime(670, now);
  osc.frequency.exponentialRampToValueAtTime(430, now + 0.07);
  gain.gain.exponentialRampToValueAtTime(0.12, now + 0.008);
  gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.08);
  osc.connect(gain);
  osc.start(now);
  osc.stop(now + 0.09);
}

function inBounds(x, y) {
  return x >= 0 && x < BOARD_WIDTH && y >= 0 && y < BOARD_HEIGHT;
}

function getPieceAt(state, x, y) {
  return inBounds(x, y) ? state[y][x] : null;
}

function cloneBoard(state) {
  return state.map((row) =>
    row.map((piece) => (piece ? { ...piece } : null)),
  );
}

function isPalace(x, y, side) {
  if (x < 3 || x > 5) return false;
  return side === "blue" ? y >= 0 && y <= 2 : y >= 7 && y <= 9;
}

function isPalaceDiagonalEdge(x1, y1, x2, y2) {
  return palaceDiagonalEdges.has(`${x1},${y1}->${x2},${y2}`);
}

function findKing(state, side) {
  for (let y = 0; y < BOARD_HEIGHT; y += 1) {
    for (let x = 0; x < BOARD_WIDTH; x += 1) {
      const piece = state[y][x];
      if (piece && piece.side === side && piece.type === "king") {
        return { x, y };
      }
    }
  }
  return null;
}

function hasKing(state, side) {
  return Boolean(findKing(state, side));
}

function oppositeSide(side) {
  return side === "red" ? "blue" : "red";
}

function countPieces(state) {
  let count = 0;
  for (let y = 0; y < BOARD_HEIGHT; y += 1) {
    for (let x = 0; x < BOARD_WIDTH; x += 1) {
      if (state[y][x]) count += 1;
    }
  }
  return count;
}

function getAiSearchDepth(state) {
  return countPieces(state) <= 18 ? AI_DEPTH_LATE : AI_DEPTH_MID;
}

function sanitizeGameRecord(raw) {
  const wins = Number.isFinite(raw?.wins) ? Math.max(0, Math.floor(raw.wins)) : 0;
  const losses = Number.isFinite(raw?.losses)
    ? Math.max(0, Math.floor(raw.losses))
    : 0;
  const draws = Number.isFinite(raw?.draws) ? Math.max(0, Math.floor(raw.draws)) : 0;
  return { wins, losses, draws };
}

function loadGameRecord() {
  if (typeof window === "undefined") {
    return { wins: 0, losses: 0, draws: 0 };
  }

  try {
    const saved = window.localStorage.getItem(RECORD_STORAGE_KEY);
    if (!saved) return { wins: 0, losses: 0, draws: 0 };
    return sanitizeGameRecord(JSON.parse(saved));
  } catch {
    return { wins: 0, losses: 0, draws: 0 };
  }
}

function saveGameRecord(record) {
  if (typeof window === "undefined") return;
  try {
    window.localStorage.setItem(RECORD_STORAGE_KEY, JSON.stringify(record));
  } catch {
    // 저장 불가 환경에서는 무시
  }
}

function recordResult(result) {
  const nextRecord = { ...gameRecord.value };
  if (result === "red") nextRecord.wins += 1;
  if (result === "blue") nextRecord.losses += 1;
  if (result === "draw") nextRecord.draws += 1;
  gameRecord.value = nextRecord;
  saveGameRecord(nextRecord);
}

function finishGame(result, logMessage) {
  if (winner.value) return;
  winner.value = result;
  isThinking.value = false;
  showResultModal.value = true;
  recordResult(result);
  if (logMessage) {
    moveLog.value.unshift(logMessage);
    moveLog.value = moveLog.value.slice(0, 10);
  }
}

function resetRecord() {
  if (
    typeof window !== "undefined" &&
    !window.confirm("누적 전적을 초기화할까요?")
  ) {
    return;
  }
  gameRecord.value = { wins: 0, losses: 0, draws: 0 };
  saveGameRecord(gameRecord.value);
}

function addMove(moves, unique, fromX, fromY, toX, toY) {
  const key = `${toX},${toY}`;
  if (unique.has(key)) return;
  unique.add(key);
  moves.push({ fromX, fromY, toX, toY });
}

function collectMovesForPiece(state, x, y) {
  const piece = getPieceAt(state, x, y);
  if (!piece) return [];

  const moves = [];
  const unique = new Set();

  const tryAdd = (toX, toY) => {
    if (!inBounds(toX, toY)) return;
    const target = getPieceAt(state, toX, toY);
    if (target && target.side === piece.side) return;
    addMove(moves, unique, x, y, toX, toY);
  };

  if (piece.type === "chariot") {
    const dirs = [
      [1, 0],
      [-1, 0],
      [0, 1],
      [0, -1],
    ];
    for (const [dx, dy] of dirs) {
      let nx = x + dx;
      let ny = y + dy;
      while (inBounds(nx, ny)) {
        const target = getPieceAt(state, nx, ny);
        if (!target) {
          tryAdd(nx, ny);
        } else {
          if (target.side !== piece.side) tryAdd(nx, ny);
          break;
        }
        nx += dx;
        ny += dy;
      }
    }

    for (const line of PALACE_LINES) {
      const index = line.findIndex((p) => p.x === x && p.y === y);
      if (index === -1) continue;
      for (let i = 0; i < line.length; i += 1) {
        if (i === index) continue;
        const step = i > index ? 1 : -1;
        let blocked = false;
        for (let k = index + step; k !== i; k += step) {
          const mid = line[k];
          if (getPieceAt(state, mid.x, mid.y)) {
            blocked = true;
            break;
          }
        }
        if (!blocked) {
          const target = line[i];
          tryAdd(target.x, target.y);
        }
      }
    }
  }

  if (piece.type === "horse") {
    const patterns = [
      { to: [2, 1], block: [1, 0] },
      { to: [2, -1], block: [1, 0] },
      { to: [-2, 1], block: [-1, 0] },
      { to: [-2, -1], block: [-1, 0] },
      { to: [1, 2], block: [0, 1] },
      { to: [-1, 2], block: [0, 1] },
      { to: [1, -2], block: [0, -1] },
      { to: [-1, -2], block: [0, -1] },
    ];
    for (const pattern of patterns) {
      const bx = x + pattern.block[0];
      const by = y + pattern.block[1];
      if (getPieceAt(state, bx, by)) continue;
      tryAdd(x + pattern.to[0], y + pattern.to[1]);
    }
  }

  if (piece.type === "elephant") {
    const patterns = [
      { to: [3, 2], b1: [1, 0], b2: [2, 1] },
      { to: [3, -2], b1: [1, 0], b2: [2, -1] },
      { to: [-3, 2], b1: [-1, 0], b2: [-2, 1] },
      { to: [-3, -2], b1: [-1, 0], b2: [-2, -1] },
      { to: [2, 3], b1: [0, 1], b2: [1, 2] },
      { to: [-2, 3], b1: [0, 1], b2: [-1, 2] },
      { to: [2, -3], b1: [0, -1], b2: [1, -2] },
      { to: [-2, -3], b1: [0, -1], b2: [-1, -2] },
    ];
    for (const pattern of patterns) {
      if (getPieceAt(state, x + pattern.b1[0], y + pattern.b1[1])) continue;
      if (getPieceAt(state, x + pattern.b2[0], y + pattern.b2[1])) continue;
      tryAdd(x + pattern.to[0], y + pattern.to[1]);
    }
  }

  if (piece.type === "guard" || piece.type === "king") {
    const deltas = [
      [1, 0],
      [-1, 0],
      [0, 1],
      [0, -1],
      [1, 1],
      [1, -1],
      [-1, 1],
      [-1, -1],
    ];

    for (const [dx, dy] of deltas) {
      const nx = x + dx;
      const ny = y + dy;
      if (!isPalace(nx, ny, piece.side)) continue;
      if (Math.abs(dx) === 1 && Math.abs(dy) === 1) {
        if (!isPalaceDiagonalEdge(x, y, nx, ny)) continue;
      }
      tryAdd(nx, ny);
    }

    if (piece.type === "king") {
      const enemyKing = findKing(state, piece.side === "red" ? "blue" : "red");
      if (enemyKing && enemyKing.x === x) {
        const step = enemyKing.y > y ? 1 : -1;
        let blocked = false;
        for (let ny = y + step; ny !== enemyKing.y; ny += step) {
          if (getPieceAt(state, x, ny)) {
            blocked = true;
            break;
          }
        }
        if (!blocked) {
          tryAdd(enemyKing.x, enemyKing.y);
        }
      }
    }
  }

  if (piece.type === "cannon") {
    const dirs = [
      [1, 0],
      [-1, 0],
      [0, 1],
      [0, -1],
    ];
    for (const [dx, dy] of dirs) {
      let nx = x + dx;
      let ny = y + dy;
      let screen = null;

      while (inBounds(nx, ny)) {
        const target = getPieceAt(state, nx, ny);
        if (!screen) {
          if (target) {
            screen = target;
            if (screen.type === "cannon") break;
          }
          nx += dx;
          ny += dy;
          continue;
        }

        if (!target) {
          tryAdd(nx, ny);
          nx += dx;
          ny += dy;
          continue;
        }

        if (target.side !== piece.side && target.type !== "cannon") {
          tryAdd(nx, ny);
        }
        break;
      }
    }

    for (const line of PALACE_LINES) {
      const index = line.findIndex((p) => p.x === x && p.y === y);
      if (index === -1 || index === 1) continue;
      const center = line[1];
      const targetIndex = index === 0 ? 2 : 0;
      const target = line[targetIndex];
      const screen = getPieceAt(state, center.x, center.y);
      if (!screen || screen.type === "cannon") continue;
      const destination = getPieceAt(state, target.x, target.y);
      if (!destination) {
        tryAdd(target.x, target.y);
      } else if (destination.side !== piece.side && destination.type !== "cannon") {
        tryAdd(target.x, target.y);
      }
    }
  }

  if (piece.type === "soldier") {
    const forward = piece.side === "red" ? -1 : 1;
    const candidates = [
      [0, forward],
      [-1, 0],
      [1, 0],
    ];
    for (const [dx, dy] of candidates) {
      tryAdd(x + dx, y + dy);
    }

    for (const dx of [-1, 1]) {
      const nx = x + dx;
      const ny = y + forward;
      if (!isPalace(x, y, piece.side) || !isPalace(nx, ny, piece.side)) continue;
      if (!isPalaceDiagonalEdge(x, y, nx, ny)) continue;
      tryAdd(nx, ny);
    }
  }

  return moves;
}

function isInCheck(state, side) {
  const king = findKing(state, side);
  if (!king) return true;

  const enemySide = oppositeSide(side);
  for (let y = 0; y < BOARD_HEIGHT; y += 1) {
    for (let x = 0; x < BOARD_WIDTH; x += 1) {
      const piece = getPieceAt(state, x, y);
      if (!piece || piece.side !== enemySide) continue;
      const attacks = collectMovesForPiece(state, x, y);
      if (attacks.some((move) => move.toX === king.x && move.toY === king.y)) {
        return true;
      }
    }
  }
  return false;
}

function isLegalMove(state, move, side) {
  const { next } = applyMove(state, move);
  if (!hasKing(next, side)) return false;
  return !isInCheck(next, side);
}

function collectLegalMovesForPiece(state, x, y) {
  const piece = getPieceAt(state, x, y);
  if (!piece) return [];
  const pseudoMoves = collectMovesForPiece(state, x, y);
  return pseudoMoves.filter((move) => isLegalMove(state, move, piece.side));
}

function generateAllMoves(state, side) {
  const all = [];
  for (let y = 0; y < BOARD_HEIGHT; y += 1) {
    for (let x = 0; x < BOARD_WIDTH; x += 1) {
      const piece = getPieceAt(state, x, y);
      if (!piece || piece.side !== side) continue;
      all.push(...collectLegalMovesForPiece(state, x, y));
    }
  }
  return all;
}

function applyMove(state, move) {
  const next = cloneBoard(state);
  const moving = next[move.fromY][move.fromX];
  const captured = next[move.toY][move.toX];
  next[move.toY][move.toX] = moving ? { ...moving } : null;
  next[move.fromY][move.fromX] = null;
  return { next, captured };
}

function evaluateBoard(state) {
  let score = 0;
  for (let y = 0; y < BOARD_HEIGHT; y += 1) {
    for (let x = 0; x < BOARD_WIDTH; x += 1) {
      const piece = state[y][x];
      if (!piece) continue;
      let value = PIECE_VALUES[piece.type];

      if (piece.type === "soldier") {
        value += piece.side === "blue" ? y * 6 : (BOARD_HEIGHT - 1 - y) * 6;
      }

      if (piece.type === "king") {
        const centerDist = Math.abs(4 - x);
        value -= centerDist * 20;
      }

      score += piece.side === "blue" ? value : -value;
    }
  }

  if (isInCheck(state, "red")) score += 140;
  if (isInCheck(state, "blue")) score -= 140;

  return score;
}

function terminalScore(state, depth) {
  const blueAlive = hasKing(state, "blue");
  const redAlive = hasKing(state, "red");
  if (!redAlive) return MATE_SCORE + depth;
  if (!blueAlive) return -MATE_SCORE - depth;
  return null;
}

function moveOrderScore(state, move) {
  const attacker = getPieceAt(state, move.fromX, move.fromY);
  const target = getPieceAt(state, move.toX, move.toY);
  let score = 0;

  if (target) {
    score += PIECE_VALUES[target.type] * 12;
  }
  if (attacker && target) {
    score -= PIECE_VALUES[attacker.type];
  }
  if (attacker?.type === "soldier") {
    const forwardMove =
      (attacker.side === "blue" && move.toY > move.fromY) ||
      (attacker.side === "red" && move.toY < move.fromY);
    if (forwardMove) score += 10;
  }

  return score;
}

function orderMoves(state, moves) {
  return [...moves].sort((a, b) => moveOrderScore(state, b) - moveOrderScore(state, a));
}

function minimax(state, depth, side, alpha, beta) {
  const end = terminalScore(state, depth);
  if (end !== null) return end;
  if (depth === 0) return evaluateBoard(state);

  const moves = generateAllMoves(state, side);
  if (moves.length === 0) {
    if (isInCheck(state, side)) {
      return side === "blue" ? -MATE_SCORE - depth : MATE_SCORE + depth;
    }
    return 0;
  }
  const orderedMoves = orderMoves(state, moves);

  if (side === "blue") {
    let best = -Infinity;
    for (const move of orderedMoves) {
      const { next } = applyMove(state, move);
      const score = minimax(next, depth - 1, "red", alpha, beta);
      best = Math.max(best, score);
      alpha = Math.max(alpha, best);
      if (beta <= alpha) break;
    }
    return best;
  }

  let best = Infinity;
  for (const move of orderedMoves) {
    const { next } = applyMove(state, move);
    const score = minimax(next, depth - 1, "blue", alpha, beta);
    best = Math.min(best, score);
    beta = Math.min(beta, best);
    if (beta <= alpha) break;
  }
  return best;
}

function chooseAiMove(state) {
  const moves = generateAllMoves(state, "blue");
  if (moves.length === 0) return null;
  const searchDepth = getAiSearchDepth(state);

  let bestScore = -Infinity;
  let bestMoves = [];

  for (const move of orderMoves(state, moves)) {
    const { next, captured } = applyMove(state, move);
    let score = minimax(next, searchDepth - 1, "red", -Infinity, Infinity);
    if (captured) {
      score += Math.floor(PIECE_VALUES[captured.type] * 0.12);
    }
    if (isInCheck(next, "red")) {
      score += 42;
      const redReply = generateAllMoves(next, "red");
      if (redReply.length === 0) {
        score += 60000;
      }
    }
    if (isInCheck(next, "blue")) {
      score -= 65;
    }
    score += Math.random() * 8;

    if (score > bestScore + 1e-6) {
      bestScore = score;
      bestMoves = [move];
    } else if (Math.abs(score - bestScore) <= 1e-6) {
      bestMoves.push(move);
    }
  }

  return bestMoves[Math.floor(Math.random() * bestMoves.length)];
}

function formatCoord(x, y) {
  return `${x + 1}선 ${y + 1}줄`;
}

function executeMove(move) {
  const moving = getPieceAt(board.value, move.fromX, move.fromY);
  if (!moving) return;

  const { next, captured } = applyMove(board.value, move);
  board.value = next;

  if (captured) {
    const capturedInfo = {
      ...captured,
      by: moving.side,
      at: Date.now(),
    };
    if (moving.side === "red") {
      capturedByRed.value.unshift(capturedInfo);
      capturedByRed.value = capturedByRed.value.slice(0, 20);
    } else {
      capturedByBlue.value.unshift(capturedInfo);
      capturedByBlue.value = capturedByBlue.value.slice(0, 20);
    }
  }
  playMoveSound(captured ? "capture" : "move");

  moveLog.value.unshift(
    `${moving.char} ${formatCoord(move.fromX, move.fromY)} → ${formatCoord(move.toX, move.toY)}${captured ? ` (${captured.char} 잡음)` : ""}`,
  );
  moveLog.value = moveLog.value.slice(0, 10);

  selected.value = null;
  legalMoves.value = [];

  if (captured?.type === "king") {
    const captureText =
      moving.side === "red"
        ? "상대 궁성(楚)을 잡아 승리했습니다."
        : "AI가 궁성(漢)을 잡아 대국이 종료되었습니다.";
    finishGame(moving.side, captureText);
    return;
  }

  const nextSide = oppositeSide(moving.side);
  turn.value = nextSide;

  const nextMoves = generateAllMoves(board.value, nextSide);
  if (nextMoves.length === 0) {
    if (isInCheck(board.value, nextSide)) {
      const mateText =
        moving.side === "red"
          ? "외통수로 승리했습니다."
          : "AI의 외통수로 패배했습니다.";
      finishGame(moving.side, mateText);
    } else {
      finishGame("draw", "더 둘 수 있는 수가 없어 무승부입니다.");
    }
  }
}

function startAiTurnIfNeeded() {
  if (winner.value || turn.value !== "blue") return;
  isThinking.value = true;
  setTimeout(() => {
    const move = chooseAiMove(board.value);
    if (!move) {
      if (isInCheck(board.value, "blue")) {
        finishGame("red", "AI가 둘 수 있는 수가 없어 승리했습니다.");
      } else {
        finishGame("draw", "AI가 둘 수 있는 수가 없어 무승부입니다.");
      }
      return;
    }
    executeMove(move);
    isThinking.value = false;
  }, 380);
}

function onCellClick(x, y) {
  if (winner.value || isThinking.value || turn.value !== "red") return;

  const clickedPiece = getPieceAt(board.value, x, y);
  const selectedPiece = selected.value
    ? getPieceAt(board.value, selected.value.x, selected.value.y)
    : null;

  if (!selected.value) {
    if (clickedPiece && clickedPiece.side === "red") {
      selected.value = { x, y };
      legalMoves.value = collectLegalMovesForPiece(board.value, x, y);
    }
    return;
  }

  if (selected.value.x === x && selected.value.y === y) {
    selected.value = null;
    legalMoves.value = [];
    return;
  }

  const selectedMove = legalMoves.value.find((m) => m.toX === x && m.toY === y);
  if (selectedMove && selectedPiece) {
    executeMove(selectedMove);
    startAiTurnIfNeeded();
    return;
  }

  if (clickedPiece && clickedPiece.side === "red") {
    selected.value = { x, y };
    legalMoves.value = collectLegalMovesForPiece(board.value, x, y);
  }
}

function isSelectedCell(x, y) {
  return selected.value && selected.value.x === x && selected.value.y === y;
}

function isLegalCell(x, y) {
  return legalKeySet.value.has(`${x},${y}`);
}

function isCaptureCell(x, y) {
  if (!isLegalCell(x, y)) return false;
  const piece = getPieceAt(board.value, x, y);
  return Boolean(piece && piece.side === "blue");
}

function cellClasses(x, y) {
  const piece = getPieceAt(board.value, x, y);
  return {
    palace: isPalace(x, y, "blue") || isPalace(x, y, "red"),
    selected: isSelectedCell(x, y),
    legal: isLegalCell(x, y),
    capture: isCaptureCell(x, y),
    "has-piece": Boolean(piece),
  };
}

function boardXToPx(x) {
  return x * cellSize.value + cellSize.value / 2;
}

function boardYToPx(y) {
  return y * cellSize.value + cellSize.value / 2;
}

function restartGame() {
  board.value = createInitialBoard();
  turn.value = "red";
  winner.value = null;
  showResultModal.value = false;
  isThinking.value = false;
  selected.value = null;
  legalMoves.value = [];
  moveLog.value = [];
  capturedByRed.value = [];
  capturedByBlue.value = [];
}
</script>

<template>
  <main class="app">
    <section class="header">
      <h1>장기 대국 (AI)</h1>
      <p class="status">{{ statusText }}</p>
      <p class="record">
        누적 전적: {{ gameRecord.wins }}승 {{ gameRecord.losses }}패 {{ gameRecord.draws }}무
        (승률 {{ winRateText }})
      </p>
      <div class="controls">
        <button class="btn" type="button" @click="restartGame">새 대국 시작</button>
        <button class="btn btn-light" type="button" @click="resetRecord">전적 초기화</button>
        <label class="size-control">
          장기판 크기: <strong>{{ cellSize }}px</strong>
          <input v-model.number="cellSize" type="range" min="48" max="88" step="2" />
        </label>
      </div>
    </section>

    <section class="battlefield">
      <aside class="captured-panel">
        <h3>내가 잡은 말</h3>
        <ul class="captured-list">
          <li v-for="(piece, idx) in capturedByRed" :key="`${piece.id}-${piece.at}-${idx}`" class="captured-item">
            <span class="captured-char" :class="piece.side">{{ piece.char }}</span>
            <span>{{ getPieceName(piece.type) }}</span>
            <span v-if="idx === 0" class="latest-tag">최신</span>
          </li>
          <li v-if="capturedByRed.length === 0" class="captured-empty">아직 없습니다</li>
        </ul>
      </aside>

      <section class="board-wrap" :class="playerOutcome" :style="boardStyle">
        <svg class="palace-overlay" :width="BOARD_WIDTH * cellSize" :height="BOARD_HEIGHT * cellSize">
          <line
            v-for="(seg, index) in palaceSegments"
            :key="index"
            :x1="boardXToPx(seg[0].x)"
            :y1="boardYToPx(seg[0].y)"
            :x2="boardXToPx(seg[1].x)"
            :y2="boardYToPx(seg[1].y)"
          />
        </svg>

        <div class="board-grid">
          <template v-for="(row, y) in board" :key="y">
            <div
              v-for="(_, x) in row"
              :key="`${x}-${y}`"
              class="cell"
              :class="cellClasses(x, y)"
              @click="onCellClick(x, y)"
            >
              <span v-if="board[y][x]" class="piece" :class="board[y][x].side">{{ board[y][x].char }}</span>
            </div>
          </template>
        </div>

        <div v-if="winner" class="result-stamp" :class="playerOutcome">
          {{ resultBadgeText }}
        </div>
      </section>

      <aside class="captured-panel">
        <h3>AI가 잡은 말</h3>
        <ul class="captured-list">
          <li v-for="(piece, idx) in capturedByBlue" :key="`${piece.id}-${piece.at}-${idx}`" class="captured-item">
            <span class="captured-char" :class="piece.side">{{ piece.char }}</span>
            <span>{{ getPieceName(piece.type) }}</span>
            <span v-if="idx === 0" class="latest-tag">최신</span>
          </li>
          <li v-if="capturedByBlue.length === 0" class="captured-empty">아직 없습니다</li>
        </ul>
      </aside>
    </section>

    <transition name="result-pop">
      <section v-if="showResultModal && winner" class="result-modal-backdrop">
        <article class="result-modal" :class="playerOutcome">
          <p class="result-badge">{{ resultBadgeText }}</p>
          <h2>{{ resultTitle }}</h2>
          <p class="result-summary">{{ resultSummaryText }}</p>
          <div class="result-actions">
            <button class="btn" type="button" @click="restartGame">다시 두기</button>
            <button class="btn btn-light" type="button" @click="showResultModal = false">
              판만 보기
            </button>
          </div>
        </article>
      </section>
    </transition>

    <section class="footer">
      <p>말 표기: 車 馬 象 士 包 兵 卒 / 궁성: 漢, 楚</p>
      <p class="tip">규칙은 장기 기본 이동을 반영한 간단 AI 버전입니다.</p>
      <p v-if="moveLog.length" class="log-title">최근 수순</p>
      <ul v-if="moveLog.length" class="log">
        <li v-for="(log, idx) in moveLog" :key="idx">{{ log }}</li>
      </ul>
    </section>
  </main>
</template>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  min-height: 100vh;
  font-family:
    "Nanum Myeongjo",
    "Noto Serif KR",
    serif;
  background:
    radial-gradient(circle at top, #efe1c8 0%, #d8be94 40%, #c59f67 100%);
  color: #2d1b0f;
}

.app {
  max-width: 920px;
  margin: 0 auto;
  padding: 24px 18px 28px;
}

.header h1 {
  margin: 0 0 8px;
  font-size: clamp(24px, 3vw, 36px);
}

.status {
  margin: 0 0 14px;
  font-size: 18px;
  font-weight: 700;
}

.record {
  margin: 0 0 14px;
  font-size: 16px;
  font-weight: 700;
  color: #4d3018;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px 18px;
}

.btn {
  border: 0;
  border-radius: 10px;
  padding: 10px 16px;
  font-size: 15px;
  font-weight: 700;
  color: #fff6e0;
  background: #79491f;
  cursor: pointer;
}

.btn:hover {
  background: #8b5728;
}

.btn-light {
  color: #5a3517;
  background: #f3e2c2;
  border: 1px solid #96653c;
}

.btn-light:hover {
  background: #ebd7b3;
}

.size-control {
  display: grid;
  gap: 6px;
  font-size: 14px;
}

.battlefield {
  margin-top: 18px;
  display: grid;
  grid-template-columns: minmax(170px, 210px) auto minmax(170px, 210px);
  gap: 12px;
  align-items: start;
}

.captured-panel {
  background: rgba(255, 249, 234, 0.8);
  border: 2px solid #9f744b;
  border-radius: 10px;
  padding: 10px;
  min-height: 140px;
}

.captured-panel h3 {
  margin: 0 0 8px;
  font-size: 15px;
}

.captured-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 7px;
  max-height: 620px;
  overflow: auto;
}

.captured-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  padding: 4px 6px;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.55);
}

.captured-char {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 1px solid #8f6238;
  display: grid;
  place-items: center;
  font-weight: 700;
  background: #fff9ec;
}

.captured-char.red {
  color: #8d1e14;
}

.captured-char.blue {
  color: #193f86;
}

.captured-empty {
  font-size: 13px;
  color: #6c4b2e;
}

.latest-tag {
  margin-left: auto;
  font-size: 11px;
  font-weight: 700;
  color: #7a1f1f;
}

.board-wrap {
  position: relative;
  border: 3px solid #5a3416;
  border-radius: 8px;
  background: linear-gradient(145deg, #e7c28d, #d4ac76);
  box-shadow:
    0 10px 22px rgba(40, 21, 8, 0.2),
    inset 0 0 0 1px rgba(255, 248, 225, 0.35);
}

.board-wrap.win {
  box-shadow:
    0 12px 26px rgba(25, 85, 33, 0.28),
    inset 0 0 0 2px rgba(61, 152, 71, 0.45);
}

.board-wrap.lose {
  box-shadow:
    0 12px 26px rgba(120, 26, 26, 0.25),
    inset 0 0 0 2px rgba(177, 35, 35, 0.35);
}

.board-wrap.draw {
  box-shadow:
    0 12px 26px rgba(92, 76, 30, 0.25),
    inset 0 0 0 2px rgba(147, 121, 59, 0.35);
}

.palace-overlay {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 1;
}

.palace-overlay line {
  stroke: #65381a;
  stroke-width: 2;
}

.board-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: repeat(9, var(--cell));
  grid-template-rows: repeat(10, var(--cell));
}

.cell {
  position: relative;
  border: 1px solid #65381a;
  display: grid;
  place-items: center;
  cursor: pointer;
}

.cell.palace {
  background: rgba(255, 255, 255, 0.08);
}

.cell.selected {
  background: rgba(194, 75, 27, 0.22);
}

.cell.legal:not(.has-piece)::after {
  content: "";
  position: absolute;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: rgba(31, 68, 140, 0.55);
}

.cell.capture {
  background: rgba(177, 18, 18, 0.2);
}

.piece {
  width: calc(var(--cell) * 0.78);
  height: calc(var(--cell) * 0.78);
  border-radius: 50%;
  border: 2px solid #7a4b22;
  display: grid;
  place-items: center;
  font-size: calc(var(--cell) * 0.37);
  font-weight: 700;
  background: radial-gradient(circle at 30% 30%, #fff8ea, #ead7bc 58%, #d5b48a);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.45),
    0 2px 4px rgba(60, 26, 9, 0.25);
  user-select: none;
}

.piece.red {
  color: #8d1e14;
}

.piece.blue {
  color: #193f86;
}

.result-stamp {
  position: absolute;
  inset: 0;
  margin: auto;
  width: calc(var(--cell) * 3.6);
  height: calc(var(--cell) * 3.6);
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: calc(var(--cell) * 1.65);
  font-weight: 700;
  border: 5px solid;
  background: rgba(255, 246, 232, 0.25);
  pointer-events: none;
  z-index: 3;
  animation: stamp-pop 520ms cubic-bezier(0.2, 0.8, 0.2, 1);
}

.result-stamp.win {
  color: #1d7a2b;
  border-color: rgba(29, 122, 43, 0.82);
}

.result-stamp.lose {
  color: #a72828;
  border-color: rgba(167, 40, 40, 0.82);
}

.result-stamp.draw {
  color: #7b5b1d;
  border-color: rgba(123, 91, 29, 0.82);
}

.result-modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(22, 12, 6, 0.45);
  display: grid;
  place-items: center;
  z-index: 20;
  padding: 16px;
}

.result-modal {
  width: min(520px, 94vw);
  border-radius: 16px;
  border: 2px solid #7b4c23;
  background: linear-gradient(160deg, #f7e8ce, #efd9b6);
  padding: 20px 22px;
  box-shadow: 0 14px 30px rgba(34, 16, 7, 0.35);
}

.result-modal.win {
  border-color: #387f2f;
}

.result-modal.lose {
  border-color: #a33a30;
}

.result-modal.draw {
  border-color: #8a6f35;
}

.result-badge {
  margin: 0;
  font-size: 46px;
  line-height: 1;
}

.result-modal h2 {
  margin: 8px 0 10px;
  font-size: clamp(24px, 4vw, 34px);
}

.result-summary {
  margin: 0;
  font-size: 16px;
}

.result-actions {
  margin-top: 16px;
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.result-pop-enter-active,
.result-pop-leave-active {
  transition: opacity 180ms ease;
}

.result-pop-enter-from,
.result-pop-leave-to {
  opacity: 0;
}

.footer {
  margin-top: 16px;
  font-size: 14px;
}

.tip {
  margin-top: 4px;
  color: #52361b;
}

.log-title {
  margin: 12px 0 6px;
  font-weight: 700;
}

.log {
  margin: 0;
  padding-left: 18px;
  max-width: 780px;
}

@keyframes stamp-pop {
  0% {
    transform: scale(0.18) rotate(-18deg);
    opacity: 0;
  }
  75% {
    transform: scale(1.08) rotate(1deg);
    opacity: 1;
  }
  100% {
    transform: scale(1) rotate(0deg);
    opacity: 1;
  }
}

@media (max-width: 760px) {
  .app {
    padding-inline: 10px;
  }

  .battlefield {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .board-wrap {
    margin-inline: auto;
  }

  .captured-panel {
    min-height: 110px;
  }

  .captured-list {
    max-height: 180px;
  }

  .status {
    font-size: 16px;
  }

  .footer {
    font-size: 13px;
  }

  .record {
    font-size: 14px;
  }

  .result-summary {
    font-size: 14px;
  }
}
</style>
