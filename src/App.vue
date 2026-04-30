<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';

type Food = {
  name: string;
  img: string;
};

type Card = {
  note: string;
  food: Food;
  done: boolean;
  id?: number;
};

const MIN_NOTES = 4;
const MAX_NOTES = 8;

const FOODS: Food[] = [
  { name: "Ramen 🍜",    img: "https://images.unsplash.com/photo-1569050467447-ce54b3bbc37d?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Sushi 🍣",    img: "https://images.unsplash.com/photo-1617196034183-421b4040ed20?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Gyoza 🥟",    img: "https://images.unsplash.com/photo-1626082927389-6cd097cee6a6?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Tempura 🍤",  img: "https://images.unsplash.com/photo-1592415486689-125cbbfcdfed?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Onigiri 🍙",  img: "https://images.unsplash.com/photo-1608797178974-15b35a64ede9?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Matcha 🍵",   img: "https://images.unsplash.com/photo-1515823064-d6e0c04616a7?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Takoyaki 🐙", img: "https://images.unsplash.com/photo-1554797589-7241bb691973?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Mochi 🍡",    img: "https://images.unsplash.com/photo-1667195637948-68fd1c9d7b95?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Tonkatsu 🥩", img: "https://images.unsplash.com/photo-1580822184713-fc5400e7fe10?w=210&h=175&fit=crop&auto=format&q=85" },
  { name: "Yakitori 🍢", img: "https://images.unsplash.com/photo-1529692236671-f1f6cf9683ba?w=210&h=175&fit=crop&auto=format&q=85" },
];

const notes = ref<string[]>([]);
const inputText = ref('');
const cards = ref<Card[]>([]);
const flipped = ref<number[]>([]);
const locked = ref(false);
const matched = ref(0);
const total = ref(0);
const showGame = ref(false);
const showWin = ref(false);

const progressWidth = computed(() => Math.min(notes.value.length / MIN_NOTES * 100, 100) + '%');
const progressLabel = computed(() => {
  const n = notes.value.length;
  return n >= MIN_NOTES ? `${n} notes · Game unlocked! 🎉` : `${n} / ${MIN_NOTES} notes to unlock`;
});
const canPlay = computed(() => notes.value.length >= MIN_NOTES);
const gameStatus = computed(() => `${matched.value} / ${total.value} pairs matched`);

function preloadImages() {
  FOODS.forEach(f => {
    const img = new Image();
    img.src = f.img;
  });
}

function addNote() {
  const text = inputText.value.trim();
  if (!text || notes.value.length >= MAX_NOTES) return;
  notes.value.push(text);
  inputText.value = '';
}

function deleteNote(index: number) {
  notes.value.splice(index, 1);
}

function startGame() {
  if (notes.value.length < MIN_NOTES) return;

  const n = notes.value.length;
  const foods = [...FOODS].sort(() => Math.random() - 0.5).slice(0, n) as Food[];

  const raw: Array<Omit<Card, 'id'>> = [];
  notes.value.forEach((note, i) => {
    raw.push({ note, food: foods[i]!, done: false });
    raw.push({ note, food: foods[i]!, done: false });
  });

  cards.value = raw.sort(() => Math.random() - 0.5).map((c, id) => ({ ...c, id }));
  flipped.value = [];
  locked.value = false;
  matched.value = 0;
  total.value = n;
  showGame.value = true;
  showWin.value = false;

  setTimeout(buildGrid, 100);
}

function buildGrid() {
  setTimeout(() => {
    const cardEls = document.querySelectorAll<HTMLDivElement>('.flip-card:not(.matched)');
    cardEls.forEach(el => el.classList.add('flipped'));
    setTimeout(() => {
      cardEls.forEach(el => {
        el.classList.remove('flipped');
        el.classList.add('blank');
      });
      setTimeout(() => {
        document.querySelectorAll<HTMLDivElement>('.blank').forEach(el => el.classList.remove('blank'));
      }, 500);
    }, 2800);
  }, 400);
}

function onFlip(idx: number) {
  if (locked.value || cards.value[idx]?.done || flipped.value.includes(idx)) return;

  flipped.value.push(idx);

  if (flipped.value.length === 2) {
    locked.value = true;
    const [i1, i2] = flipped.value as [number, number];
    const c1 = cards.value[i1];
    const c2 = cards.value[i2];
    if (!c1 || !c2) {
      flipped.value = [];
      locked.value = false;
      return;
    }

    if (c1.food.name === c2.food.name) {
      c1.done = true;
      c2.done = true;
      matched.value++;
      flipped.value = [];
      locked.value = false;

      if (matched.value === total.value) {
        setTimeout(() => {
          showWin.value = true;
        }, 600);
      }
    } else {
      setTimeout(() => {
        flipped.value = [];
        locked.value = false;
      }, 1000);
    }
  }
}

function onImageLoad(event: Event) {
  const img = event.target as HTMLImageElement | null;
  if (!img) return;
  const spinner = img.previousElementSibling as HTMLElement | null;
  if (spinner) spinner.style.display = 'none';
}

function onImageError(event: Event) {
  const img = event.target as HTMLImageElement | null;
  if (!img) return;
  const spinner = img.previousElementSibling as HTMLElement | null;
  if (spinner) spinner.style.display = 'none';
  img.style.display = 'none';
}

function backToNotes() {
  showGame.value = false;
  showWin.value = false;
}

onMounted(() => {
  preloadImages();
});
</script>

<template>
  <!-- SPLASH / NOTES SCREEN -->
  <div id="splash" v-show="!showGame">
    <div class="splash-title">📝 Notes</div>
    <div class="splash-sub">add notes · unlock the food matching game</div>
    <div class="progress-wrap"><div class="progress-fill" :style="{ width: progressWidth }"></div></div>
    <div class="progress-label">{{ progressLabel }}</div>
    <div class="notes-card">
      <div class="row">
        <input class="inp" v-model="inputText" type="text" placeholder="What's up!" maxlength="38" @keydown.enter="addNote" />
        <button class="btn" @click="addNote">Add</button>
      </div>
      <ul class="notes-list">
        <li v-for="(note, index) in notes" :key="index" class="note-item">
          <span>📌 {{ note }}</span>
          <button class="del-btn" @click="deleteNote(index)">✕</button>
        </li>
      </ul>
      <button class="btn btn-play" :class="{ ready: canPlay }" @click="startGame">🍜 Play Food Match!</button>
    </div>
  </div>

  <!-- GAME SCREEN -->
  <div id="game" v-show="showGame">
    <div class="game-header">
      <div>
        <div class="game-title">🍣 Food Match</div>
        <div class="game-status">{{ gameStatus }}</div>
      </div>
      <button class="btn btn-back" @click="backToNotes">← Notes</button>
    </div>
    <div class="card-grid" id="card-grid">
      <div
        v-for="(card, idx) in cards"
        :key="idx"
        class="flip-card"
        :class="{ matched: card.done, flipped: flipped.includes(idx) }"
        @click="onFlip(idx)"
      >
        <div class="flip-inner">
          <div class="flip-front">
            <div class="note-emoji">📌</div>
            <div class="note-text">{{ card.note }}</div>
          </div>
          <div class="flip-back">
            <div class="food-spinner"></div>
            <img
              :src="card.food.img"
              :alt="card.food.name"
              loading="eager"
              @load="onImageLoad"
              @error="onImageError"
            />
            <div class="food-label">{{ card.food.name }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- WIN OVERLAY -->
  <div id="win-overlay" v-show="showWin">
    <div class="win-emoji">🎌</div>
    <div class="win-text">YOU WIN!</div>
    <div class="win-sub">All pairs matched · Sugoi desu ne!</div>
  </div>
</template>

<style>
/* ── Variables ── */
:root {
  --bg: #fdf6ec;
  --card-bg: #af8e9f;
  --ink: #1a1a2e;
  --red: #c0392b;
  --gold: #e8a020;
  --green: #27ae60;
  --note-bg: #fff9f0;
  --shadow: rgba(0,0,0,0.15);
}

/* ── Reset & Base ── */
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'Pokemon Solid', sans-serif;
  background: var(--bg);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 28px 14px 60px;
  position: relative;
}
body::before {
  content: '';
  position: fixed; inset: 0;
  background:
    radial-gradient(ellipse at 15% 15%, rgba(192,57,43,0.06) 0%, transparent 55%),
    radial-gradient(ellipse at 85% 85%, rgba(232,160,32,0.08) 0%, transparent 55%);
  pointer-events: none;
}

/* ── SPLASH ── */
#splash { width: 100%; max-width: 500px; position: relative; z-index: 1; }

.splash-title {
  font-family: 'Pokemon Solid', sans-serif;
  font-size: clamp(1.5rem, 5vw, 2.2rem);
  color: var(--ink);
  text-align: center;
  letter-spacing: 2px;
  text-shadow: 3px 3px 0 var(--gold), 5px 5px 0 rgba(0,0,0,0.08);
  margin-bottom: 4px;
}
.splash-sub {
  font-family: 'Kosugi Maru', sans-serif;
  font-size: 0.8rem; color: #999;
  text-align: center; letter-spacing: 1px; margin-bottom: 20px;
}

/* Progress bar */
.progress-wrap { background: #ddd; border-radius: 99px; height: 9px; margin-bottom: 6px; overflow: hidden; }
.progress-fill { height: 100%; background: linear-gradient(90deg, var(--red), var(--gold)); border-radius: 99px; transition: width 0.4s ease; }
.progress-label { font-family: 'Kosugi Maru', sans-serif; font-size: 0.72rem; color: #999; text-align: center; margin-bottom: 14px; }

/* Notes card */
.notes-card {
  background: var(--card-bg); border-radius: 16px; padding: 22px;
  box-shadow: 0 4px 20px var(--shadow), inset 0 1px 0 rgba(255,255,255,0.25);
}
.row { display: flex; gap: 8px; margin-bottom: 14px; }
.inp {
  flex: 1; padding: 10px 13px;
  font-family: 'Kosugi Maru', sans-serif; font-size: 0.9rem;
  border: 2px solid rgba(255,255,255,0.45); border-radius: 10px;
  background: rgba(255,255,255,0.88); color: var(--ink); outline: none;
  transition: border-color 0.2s;
}
.inp:focus { border-color: var(--gold); }

/* Buttons */
.btn {
  padding: 10px 15px;
  font-family: 'Pokemon Solid', sans-serif; font-size: 0.75rem; letter-spacing: 1px;
  background: var(--ink); color: #fff; border: none; border-radius: 10px; cursor: pointer;
  transition: background 0.15s, transform 0.1s;
}
.btn:hover { background: #333; }
.btn:active { transform: scale(0.96); }

.btn-play {
  width: 100%; margin-top: 6px; padding: 13px;
  font-size: 0.85rem; letter-spacing: 2px;
  background: linear-gradient(135deg, var(--red), #962d22);
  box-shadow: 0 4px 14px rgba(192,57,43,0.35);
  border-radius: 10px;
  opacity: 0; pointer-events: none;
  transition: opacity 0.4s;
}
.btn-play.ready { opacity: 1; pointer-events: all; }
.btn-play:hover { background: linear-gradient(135deg, #d44, #c0392b); }

/* Notes list */
.notes-list { list-style: none; display: flex; flex-direction: column; gap: 7px; }
.note-item {
  display: flex; align-items: center; justify-content: space-between;
  background: rgba(255,255,255,0.78); border-radius: 8px; padding: 8px 11px;
  font-family: 'Kosugi Maru', sans-serif; font-size: 0.85rem; color: var(--ink);
  animation: slideIn 0.22s ease;
}
.del-btn {
  background: none; border: none; color: #999; cursor: pointer; font-size: 1rem;
  padding: 0; margin-left: 8px; transition: color 0.15s;
}
.del-btn:hover { color: var(--red); }

@keyframes slideIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

/* ── GAME ── */
#game { width: 100%; max-width: 600px; position: relative; z-index: 1; }

.game-header {
  display: flex; justify-content: space-between; align-items: center;
  margin-bottom: 20px;
}
.game-title {
  font-family: 'Pokemon Solid', sans-serif;
  font-size: clamp(1.4rem, 4vw, 2rem); color: var(--ink);
  letter-spacing: 2px; text-shadow: 2px 2px 0 var(--gold);
}
.game-status {
  font-family: 'Kosugi Maru', sans-serif; font-size: 0.8rem; color: #666;
  margin-top: 2px;
}
.btn-back {
  padding: 8px 12px; font-size: 0.7rem; letter-spacing: 0.5px;
  background: #666;
}
.btn-back:hover { background: #999; }

/* Card grid */
.card-grid {
  display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px;
  perspective: 1000px;
}

/* Flip card */
.flip-card {
  aspect-ratio: 1; cursor: pointer;
  position: relative;
}
.flip-card.matched { pointer-events: none; }

.flip-inner {
  position: relative; width: 100%; height: 100%;
  text-align: center; transition: transform 0.6s;
  transform-style: preserve-3d;
}
.flip-card.flipped .flip-inner { transform: rotateY(180deg); }
.flip-card.blank .flip-inner { transform: rotateY(180deg); }

.flip-front, .flip-back {
  position: absolute; width: 100%; height: 100%; -webkit-backface-visibility: hidden; backface-visibility: hidden;
  border-radius: 12px; box-shadow: 0 3px 12px var(--shadow);
  display: flex; flex-direction: column; justify-content: center; align-items: center;
  padding: 8px;
}

.flip-front {
  background: linear-gradient(135deg, var(--card-bg), #9a7a8c);
  color: #fff;
}
.note-emoji { font-size: 1.5rem; margin-bottom: 4px; }
.note-text {
  font-family: 'Kosugi Maru', sans-serif; font-size: 0.7rem; line-height: 1.2;
  word-wrap: break-word; overflow: hidden; display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical;
}

.flip-back {
  background: var(--note-bg); transform: rotateY(180deg);
  color: var(--ink);
}
.food-spinner {
  width: 24px; height: 24px; border: 2px solid #ccc; border-top: 2px solid var(--gold);
  border-radius: 50%; animation: spin 1s linear infinite; margin-bottom: 8px;
}
@keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

.flip-back img {
  width: 100%; height: 60%; object-fit: cover; border-radius: 6px; margin-bottom: 4px;
}
.food-label {
  font-family: 'Kosugi Maru', sans-serif; font-size: 0.65rem; font-weight: 500;
  text-align: center; line-height: 1.1;
}

/* ── WIN OVERLAY ── */
#win-overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,0.8);
  display: flex; flex-direction: column; justify-content: center; align-items: center;
  z-index: 10; animation: fadeIn 0.5s ease;
}
.win-emoji { font-size: 4rem; margin-bottom: 10px; animation: bounce 1s ease; }
.win-text {
  font-family: 'Pokemon Solid', sans-serif; font-size: 2rem; color: #fff;
  text-shadow: 3px 3px 0 var(--gold); margin-bottom: 8px;
}
.win-sub {
  font-family: 'Kosugi Maru', sans-serif; font-size: 0.9rem; color: #ccc;
  text-align: center;
}

@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes bounce {
  0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
  40% { transform: translateY(-10px); }
  60% { transform: translateY(-5px); }
}

/* ── Responsive ── */
@media (max-width: 480px) {
  .card-grid { grid-template-columns: repeat(3, 1fr); gap: 8px; }
  body { padding: 20px 10px 40px; }
  .notes-card { padding: 18px; }
  .splash-title { font-size: 1.8rem; }
}
</style>
