# pahlawan-nusantara
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Pahlawan Nusantara — Magical Pastel (Deterministik)</title>
<style>
  :root{
    --bg1:#f6fbff;--bg2:#eef7f2;--muted:#6b7280;
    --card:#ffffffcc;
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Arial;color:#073642;background:linear-gradient(180deg,var(--bg1),var(--bg2))}
  .wrap{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:28px}
  .stage{width:920px;max-width:96%;position:relative;z-index:10}
  .card{background:var(--card);border-radius:18px;padding:18px;box-shadow:0 12px 40px rgba(8,14,20,0.12);position:relative;overflow:hidden}
  header{display:flex;gap:14px;align-items:center}
  .logo{width:64px;height:64px;border-radius:14px;background:linear-gradient(135deg,#fff,#e8f6ea);display:flex;align-items:center;justify-content:center;font-size:28px}
  h1{margin:0;font-size:20px}
  p.lead{margin:0;color:var(--muted);font-size:13px}
  .content{margin-top:16px;display:flex;gap:18px;align-items:flex-start}
  .main{flex:1}
  .aside{width:260px}
  .options{display:flex;flex-wrap:wrap;gap:10px;margin-top:12px}
  .opt{background:#fff;padding:10px 14px;border-radius:10px;border:1px solid rgba(0,0,0,0.06);cursor:pointer;box-shadow:0 6px 20px rgba(3,6,10,0.04);transition:transform .14s ease}
  .opt.selected{outline:3px solid rgba(0,0,0,0.06);transform:translateY(-4px)}
  .result-grid{display:grid;grid-template-columns:260px 1fr;gap:16px}
  .hero-card{background:#fff;padding:12px;border-radius:12px}
  .hero-card img{width:100%;border-radius:8px}
  .controls{display:flex;gap:8px;margin-top:10px}
  .btn{background:#0ea5a0;color:white;padding:8px 12px;border-radius:10px;border:none;cursor:pointer;font-weight:600}
  .ghost{background:transparent;border:1px solid rgba(0,0,0,0.07);padding:8px 12px;border-radius:10px;cursor:pointer}
  footer{margin-top:12px;color:var(--muted);font-size:13px}
  .bg-shapes{position:absolute;inset:0;pointer-events:none;overflow:hidden;z-index:1}
  .cloud{position:absolute;background:rgba(255,255,255,0.6);filter:blur(30px);border-radius:50%;opacity:0.8}
  .cloud.c1{top:6%;left:-10%;width:140%;height:200px;transform:rotate(6deg);animation:cloudDrift 40s linear infinite}
  .cloud.c2{top:18%;left:8%;width:160px;height:60px;border-radius:40px;filter:blur(18px);animation:cloudDrift 48s linear infinite}
  .sun-glow{position:absolute;left:80%;top:60%;width:300px;height:300px;border-radius:50%;background:radial-gradient(circle at 30% 30%, rgba(255,235,200,0.25), rgba(200,240,220,0.05));transform:rotate(-15deg)}
  @keyframes cloudDrift{0%{transform:translateX(-10%) }50%{transform:translateX(10%)}100%{transform:translateX(-10%)}}
  canvas.particles{position:absolute;inset:0;width:100%;height:100%;z-index:8;pointer-events:auto}
  .mute-btn{position:absolute;right:18px;top:18px;z-index:40}
  .mute-btn button{background:rgba(255,255,255,0.85);border-radius:50%;padding:10px;border:none;cursor:pointer;box-shadow:0 6px 20px rgba(3,6,10,0.08)}
  @media (max-width:760px){ .aside{display:none} .result-grid{grid-template-columns:1fr} .hero-card{order:2} }
  /* small sparkle CSS for hover focus (accessible fallback) */
  .sparkle { position: absolute; width:140px; height:140px; border-radius:50%; pointer-events:none; mix-blend-mode: screen; filter: blur(12px); opacity:0.9; }
</style>
</head>
<body>
<div class="wrap">
  <div class="stage" id="stage">
    <div class="bg-shapes" aria-hidden>
      <div class="cloud c1"></div>
      <div class="cloud c2" style="top:22%;left:10%;"></div>
      <div class="sun-glow"></div>
    </div>

    <div class="card" id="uiCard">
      <header>
        <div class="logo">🌿</div>
        <div>
          <h1>Pahlawan Nusantara — Magical Pastel (Deterministik)</h1>
          <p class="lead">Pilih jawaban; hasil akan muncul sesuai pilihanmu. Sentuh area untuk partikel magis & gerakkan kursor untuk jejak cahaya.</p>
        </div>
      </header>

      <div class="content">
        <div class="main" id="mainArea">
          <div id="questionArea">
            <h3 id="qTitle"></h3>
            <div class="options" id="opts"></div>
          </div>

          <div id="resultArea" style="display:none;margin-top:12px">
            <div class="result-grid">
              <div class="hero-card">
                <img id="heroImg" src="" alt="hero">
                <h3 id="heroName"></h3>
                <div id="heroTag" style="color:var(--muted)"></div>
                <div class="controls" style="margin-top:10px">
                  <button class="btn" id="playHeroSoundBtn">Putar Suara</button>
                  <button class="ghost" id="retryBtn">Main Lagi</button>
                </div>
              </div>
              <div>
                <h3>Tentangmu</h3>
                <p id="heroDesc" style="color:var(--muted)"></p>
              </div>
            </div>
          </div>
        </div>

        <aside class="aside">
          <div style="background:linear-gradient(180deg,#ffffffdd,#f6fbff);padding:12px;border-radius:12px">
            <div style="width:140px;height:140px;border-radius:12px;background:#fff;display:flex;align-items:center;justify-content:center;font-size:48px">🎴</div>
            <div style="margin-top:10px;color:var(--muted)">Sentuh area permainan untuk memicu partikel magis. Gunakan tombol di bawah untuk kontrol suara.</div>
            <div style="margin-top:10px;display:flex;gap:8px">
              <button id="nextBtn" class="btn">Lewati</button>
              <button id="muteToggle" class="ghost">Mute</button>
            </div>
          </div>
        </aside>
      </div>

      <footer>Demo interaktif — hasil deterministik berdasarkan pilihan. Jika audio tidak terdengar, klik area permainan untuk mengizinkan suara.</footer>
    </div>

    <canvas id="particleCanvas" class="particles" aria-hidden></canvas>

    <div class="mute-btn" id="muteControl" style="display:block">
      <button id="muteBtn" title="Mute / Unmute">🔊</button>
    </div>
  </div>
</div>

<script>
/* ---------------- ASSETS & DATA (heroes, colors, questions with mapping) ---------------- */
const HEROES = [
  { id:'penjaga_hutan', name:'Penjaga Hutan', emoji:'🌳', img:'https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/09/29/audio_14f7d91a1e.mp3?filename=forest-birds-ambient.mp3', tag:'Pelindung pepohonan dan satwa', desc:'Kau melindungi dan menumbuhkan kehidupan yang berakar.'},
  { id:'penguasa_laut', name:'Penguasa Laut', emoji:'🌊', img:'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2022/02/23/audio_4b142af3e2.mp3?filename=ocean-waves.mp3', tag:'Penjaga samudra', desc:'Tenang dan dalam — menjaga keseimbangan laut.'},
  { id:'penerang_api', name:'Penerang Api', emoji:'🔥', img:'https://images.unsplash.com/photo-1501594907352-04cda38ebc29?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/09/14/audio_5a030c4164.mp3?filename=fireplace-crackling.mp3', tag:'Penggerak berani', desc:'Semangatmu menginspirasi orang bertindak.'},
  { id:'pengembus_angin', name:'Pengembus Angin', emoji:'🌬️', img:'https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/08/04/audio_223019b4b5.mp3?filename=wind-breeze.mp3', tag:'Pembawa ide', desc:'Kau pembawa ide segar dan perubahan lembut.'},
  { id:'penjaga_surya', name:'Penjaga Surya', emoji:'☀️', img:'https://images.unsplash.com/photo-1496307042754-b4aa456c4a2d?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/09/17/audio_94b1a62f9e.mp3?filename=morning-birds.mp3', tag:'Sumber energi positif', desc:'Membawa cahaya dan optimisme.'},
  { id:'penyubur_tanah', name:'Penyubur Tanah', emoji:'🌾', img:'https://images.unsplash.com/photo-1529088743071-1e43c0f98c9a?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/08/09/audio_0a4f7b9dfb.mp3?filename=digging-soil.mp3', tag:'Penopang pangan', desc:'Stabil dan bekerja demi hasil nyata.'},
  { id:'perantara_pelangi', name:'Perantara Pelangi', emoji:'🌈', img:'https://images.unsplash.com/photo-1529253355930-bd20c6e60f0c?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/08/09/audio_4ddda234be.mp3?filename=soft-rain.mp3', tag:'Pemersatu', desc:'Menyatukan perbedaan jadi harmoni.'},
  { id:'pelindung_gunung', name:'Pelindung Gunung', emoji:'🌋', img:'https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/09/27/audio_4f9a76f8ff.mp3?filename=mountain-wind.mp3', tag:'Teguh & bijaksana', desc:'Berdiri teguh menjaga keseimbangan.'},
  { id:'pemanggil_hujan', name:'Pemanggil Hujan', emoji:'🌧️', img:'https://images.unsplash.com/photo-1501594907352-04cda38ebc29?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/09/27/audio_c3b7898cc9.mp3?filename=rain-on-leaves.mp3', tag:'Penyembuh & penyejuk', desc:'Membawa kesejukan dan pemulihan.'},
  { id:'penjaga_kehidupan', name:'Penjaga Kehidupan', emoji:'🌺', img:'https://images.unsplash.com/photo-1484591974057-265bb767ef71?auto=format&fit=crop&w=800&q=80', sound:'https://cdn.pixabay.com/download/audio/2021/08/09/audio_58a12e0a9f.mp3?filename=nature-birds.mp3', tag:'Perawat harapan', desc:'Lembut dan penuh kasih merawat hidup.'}
];

const COLOR_PRESETS = ['#A8E6CF','#B3E5FC','#FFD9B3','#E8F7FF','#FFF1A8','#9BCB7A','#D6A6FF','#C9C9D6','#BEE6F2','#FFE3F0'];

/* Questions: each option maps to a hero id (deterministic mapping) */
const QUESTIONS = [
  {
    q: 'Apa kegiatan favoritmu di alam?',
    opts: [
      { text: 'Menanam pohon & merawat taman', hero: 'penyubur_tanah' }, // tanah
      { text: 'Bermain di pantai atau snorkeling', hero: 'penguasa_laut' }, // laut
      { text: 'Berpetualang, mendaki & berkemah', hero: 'pelindung_gunung' }, // gunung
      { text: 'Duduk santai menikmati angin & awan', hero: 'pengembus_angin' } // angin
    ]
  },
  {
    q: 'Bagaimana cara kamu menghadapi tantangan?',
    opts: [
      { text: 'Dengan keberanian & aksi cepat', hero: 'penerang_api' }, // api
      { text: 'Sabar & bertahap, perencanaan', hero: 'penyubur_tanah' }, // tanah
      { text: 'Tenang, menyesuaikan diri', hero: 'penguasa_laut' }, // air
      { text: 'Berpikir kreatif & adaptif', hero: 'pengembus_angin' } // angin
    ]
  },
  {
    q: 'Alam seperti apa yang paling kamu sukai?',
    opts: [
      { text: 'Laut luas & angin di pantai', hero: 'penguasa_laut' },
      { text: 'Hutan hijau yang rimbun', hero: 'penjaga_hutan' },
      { text: 'Padang rumput dan angin lembut', hero: 'pengembus_angin' },
      { text: 'Senja hangat di puncak bukit', hero: 'penjaga_surya' }
    ]
  },
  {
    q: 'Apa yang paling menggambarkan energimu?',
    opts: [
      { text: 'Cerah & optimis', hero: 'penjaga_surya' },
      { text: 'Harmonis & penuh empati', hero: 'perantara_pelangi' },
      { text: 'Teguh & penuh kewibawaan', hero: 'pelindung_gunung' },
      { text: 'Penuh kasih & merawat', hero: 'penjaga_kehidupan' }
    ]
  },
  {
    q: 'Jika diberi proyek, kamu memilih...',
    opts: [
      { text: 'Restorasi terumbu & pantai', hero: 'penguasa_laut' },
      { text: 'Program edukasi & komunitas', hero: 'penjaga_kehidupan' },
      { text: 'Inovasi energi & matahari', hero: 'penjaga_surya' },
      { text: 'Restorasi hutan & penanaman', hero: 'penjaga_hutan' }
    ]
  },
  {
    q: 'Apa motivasimu menjaga lingkungan?',
    opts: [
      { text: 'Agar anak cucu dapat menikmati alam', hero: 'penjaga_kehidupan' },
      { text: 'Supaya komunitas berdikari (pangan)', hero: 'penyubur_tanah' },
      { text: 'Menjadi pemicu perubahan besar', hero: 'penerang_api' },
      { text: 'Agar harmoni antar manusia & alam', hero: 'perantara_pelangi' }
    ]
  }
];

/* ---------------- Canvas Particle Engine (simple) ---------------- */
const canvas = document.getElementById('particleCanvas');
const ctx = canvas.getContext('2d');
let particles = [];
let cursor = { x: -100, y: -100 };
let raf = null;
let last = performance.now();
let currentStep = 0;

function resizeCanvas() {
  const rect = canvas.getBoundingClientRect();
  canvas.width = rect.width * devicePixelRatio;
  canvas.height = rect.height * devicePixelRatio;
  canvas.style.width = rect.width + 'px';
  canvas.style.height = rect.height + 'px';
  ctx.setTransform(devicePixelRatio, 0, 0, devicePixelRatio, 0, 0);
}
window.addEventListener('resize', resizeCanvas);
resizeCanvas();

class Particle {
  constructor(x, y, vx, vy, size, life, color) {
    this.x = x; this.y = y; this.vx = vx; this.vy = vy;
    this.size = size; this.life = life; this.maxLife = life; this.color = color;
    this.rot = Math.random() * Math.PI * 2;
  }
  update(dt) {
    this.x += this.vx * dt; this.y += this.vy * dt;
    this.vx *= 0.997; this.vy *= 0.997;
    this.life -= dt;
    this.rot += 0.02;
  }
  draw(ctx) {
    const t = Math.max(this.life / this.maxLife, 0);
    ctx.save();
    ctx.translate(this.x, this.y);
    ctx.rotate(this.rot);
    ctx.globalAlpha = t;
    const grad = ctx.createRadialGradient(0, 0, this.size * 0.2, 0, 0, this.size * 2);
    grad.addColorStop(0, this.color);
    grad.addColorStop(1, 'rgba(255,255,255,0)');
    ctx.fillStyle = grad;
    ctx.beginPath();
    ctx.arc(0, 0, this.size, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }
}

function spawnBurst(x, y, color, count = 12) {
  for (let i = 0; i < count; i++) {
    const ang = Math.random() * Math.PI * 2;
    const spd = 40 + Math.random() * 90;
    const vx = Math.cos(ang) * spd;
    const vy = Math.sin(ang) * spd;
    const size = 3 + Math.random() * 6;
    const life = 0.6 + Math.random() * 1.6;
    particles.push(new Particle(x, y, vx, vy, size, life, color));
  }
}
function spawnFloating(color, amt = 4) {
  const rect = canvas.getBoundingClientRect();
  for (let i = 0; i < amt; i++) {
    const x = Math.random() * rect.width;
    const y = Math.random() * rect.height;
    const ang = -Math.PI / 2 + (Math.random() - 0.5);
    const speed = 6 + Math.random() * 25;
    particles.push(new Particle(x, y, Math.cos(ang) * speed, Math.sin(ang) * speed, 2 + Math.random() * 4, 2 + Math.random() * 3, color));
  }
}
function loop(now) {
  const dt = Math.min((now - last) / 1000, 0.05);
  last = now;
  update(dt);
  draw();
  raf = requestAnimationFrame(loop);
}
function startLoop() { if (!raf) { last = performance.now(); raf = requestAnimationFrame(loop); } }
function stopLoop() { if (raf) cancelAnimationFrame(raf); raf = null; }
function update(dt) {
  for (let i = particles.length - 1; i >= 0; i--) {
    particles[i].update(dt);
    if (particles[i].life <= 0) particles.splice(i, 1);
  }
  // gentle attraction to cursor
  for (const p of particles) {
    const dx = cursor.x - p.x;
    const dy = cursor.y - p.y;
    const dist = Math.sqrt(dx * dx + dy * dy) + 0.001;
    p.vx += (dx / dist) * 10 * dt;
    p.vy += (dy / dist) * 10 * dt;
  }
  if (Math.random() < 0.02) spawnFloating(COLOR_PRESETS[currentStep % COLOR_PRESETS.length], 3);
}
function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  for (const p of particles) p.draw(ctx);
  ctx.save();
  const g = ctx.createRadialGradient(cursor.x, cursor.y, 0, cursor.x, cursor.y, 80);
  g.addColorStop(0, COLOR_PRESETS[currentStep % COLOR_PRESETS.length]);
  g.addColorStop(1, 'rgba(255,255,255,0)');
  ctx.globalAlpha = 0.15;
  ctx.fillStyle = g;
  ctx.beginPath();
  ctx.arc(cursor.x, cursor.y, 80, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

/* ---------------- UI sounds & BG music (fade) ---------------- */
const UI_SOUNDS = {
  click: 'https://cdn.pixabay.com/download/audio/2021/08/04/audio_4d3b2c8c9b.mp3?filename=pop-click.mp3',
  whoosh: 'https://cdn.pixabay.com/download/audio/2021/08/04/audio_223019b4b5.mp3?filename=wind-breeze.mp3',
  chime: 'https://cdn.pixabay.com/download/audio/2021/08/14/audio_783b4b6c5d.mp3?filename=soft-chime.mp3',
  twinkle: 'https://cdn.pixabay.com/download/audio/2021/09/03/audio_0db5b7db9a.mp3?filename=twinkle-chime.mp3'
};
function playUi(name, vol = 0.7) {
  try { const a = new Audio(UI_SOUNDS[name]); a.volume = vol; a.play().catch(() => {}); } catch (e) {}
}
let bgMusic = null;
function fadeAudio(audio, from, to, duration) {
  const steps = 20, stepTime = duration / steps, delta = (to - from) / steps;
  let i = 0;
  const iv = setInterval(() => { i++; audio.volume = Math.min(Math.max(from + delta * i, 0), 1); if (i >= steps) clearInterval(iv); }, stepTime);
}
function startBgMusic() {
  if (bgMusic) return;
  bgMusic = new Audio('https://cdn.pixabay.com/download/audio/2021/09/14/audio_14f2e4f2f5.mp3?filename=calm-nature-ambience.mp3');
  bgMusic.loop = true; bgMusic.volume = 0;
  bgMusic.play().then(() => fadeAudio(bgMusic, 0, 0.35, 3000)).catch(() => { /* blocked => will start on gesture */ });
}
function stopBgMusic() {
  if (!bgMusic) return;
  fadeAudio(bgMusic, bgMusic.volume, 0, 1500);
  setTimeout(() => { try { bgMusic.pause(); bgMusic = null; } catch (e) {} }, 1600);
}

/* ---------------- Flow: render questions, capture deterministic choices ---------------- */
const qTitle = document.getElementById('qTitle');
const opts = document.getElementById('opts');
const nextBtn = document.getElementById('nextBtn');
const muteBtn = document.getElementById('muteBtn');
const muteToggle = document.getElementById('muteToggle');
const resultArea = document.getElementById('resultArea');
const questionArea = document.getElementById('questionArea');
const heroImg = document.getElementById('heroImg');
const heroName = document.getElementById('heroName');
const heroTag = document.getElementById('heroTag');
const heroDesc = document.getElementById('heroDesc');
const playHeroSoundBtn = document.getElementById('playHeroSoundBtn');
const retryBtn = document.getElementById('retryBtn');

let selections = Array(QUESTIONS.length).fill(null);
let scores = {}; HEROES.forEach(h => scores[h.id] = 0);

function renderQuestion(i) {
  currentStep = i;
  qTitle.textContent = 'Pertanyaan ' + (i + 1) + '. ' + QUESTIONS[i].q;
  opts.innerHTML = '';
  const optionElems = [];
  QUESTIONS[i].opts.forEach((o, idx) => {
    const b = document.createElement('button');
    b.className = 'opt'; b.textContent = o.text;
    b.onclick = () => {
      // record selection deterministically
      // if previously selected, decrement prior hero score
      const prev = selections[i];
      if (prev) { scores[prev] = Math.max(0, scores[prev] - 1); }
      selections[i] = o.hero;
      scores[o.hero] = (scores[o.hero] || 0) + 1;
      // visual selected
      optionElems.forEach(x => x.classList.remove('selected')); b.classList.add('selected');
      // interactions & magics
      playUi('click', 0.8);
      spawnBurst(window.innerWidth / 2, window.innerHeight / 2, COLOR_PRESETS[currentStep % COLOR_PRESETS.length], 10);
      playUi('whoosh', 0.45);
      playUi('chime', 0.5);
      // short delay then either auto next (if chosen) or allow user to press Lanjut
      setTimeout(() => {
        // auto-advance to next question for smoother flow (but user can also press Lewati)
        if (i < QUESTIONS.length - 1) transitionToQuestion(i + 1);
        else computeResult();
      }, 420);
    };
    opts.appendChild(b);
    optionElems.push(b);
  });
  // spawn gentle floaters & chime for new question
  spawnFloating(COLOR_PRESETS[i % COLOR_PRESETS.length], 5);
  playUi('chime', 0.45);
}

/* transition with magics */
function transitionToQuestion(next) {
  const rect = canvas.getBoundingClientRect();
  spawnBurst(rect.width / 2, rect.height / 2, COLOR_PRESETS[currentStep % COLOR_PRESETS.length], 18);
  playUi('twinkle', 0.6);
  if (next < QUESTIONS.length) renderQuestion(next);
  else computeResult();
}

/* compute deterministic result: choose hero with highest score; tiebreaker by order in HEROES */
function computeResult() {
  // if any question unanswered, treat as neutral (no change); but prefer show result only if all answered
  // For robustness, allow partial answers too.
  let best = null; let bestScore = -1;
  for (const h of HEROES) {
    const s = scores[h.id] || 0;
    if (s > bestScore) { best = h; bestScore = s; }
  }
  // tie-breaker: if multiple heroes same score, choose one with highest priority by fixed order in HEROES
  const tied = HEROES.filter(h => (scores[h.id] || 0) === bestScore);
  const hero = tied.length ? tied[0] : best;
  showResult(hero);
}

/* show result with particle magics, sound, sun-glow effect */
function showResult(hero) {
  if (bgMusic) fadeAudio(bgMusic, bgMusic.volume, 0, 1500);
  const rect = canvas.getBoundingClientRect();
  spawnBurst(rect.width / 2, rect.height / 2, COLOR_PRESETS[currentStep % COLOR_PRESETS.length], 80);
  playUi('twinkle', 0.9);
  // fill UI
  heroImg.src = hero.img; heroName.textContent = hero.emoji + ' ' + hero.name; heroTag.textContent = hero.tag; heroDesc.textContent = hero.desc + ' Lakukan aksi kecil setiap hari untuk menjaga alam.';
  questionArea.style.display = 'none'; resultArea.style.display = 'block';
  try { const a = new Audio(hero.sound); a.volume = 0.95; a.play().catch(() => {}); } catch (e) {}
}

/* ---------------- interactions: canvas pointer & clicks ---------------- */
canvas.addEventListener('mousemove', (e) => {
  const rect = canvas.getBoundingClientRect();
  cursor.x = (e.clientX - rect.left);
  cursor.y = (e.clientY - rect.top);
  particles.push(new Particle(cursor.x, cursor.y, (Math.random() - 0.5) * 20, (Math.random() - 0.5) * 20, 2 + Math.random() * 3, 0.6, COLOR_PRESETS[currentStep % COLOR_PRESETS.length]));
});
canvas.addEventListener('click', (e) => {
  const rect = canvas.getBoundingClientRect();
  const x = e.clientX - rect.left; const y = e.clientY - rect.top;
  spawnBurst(x, y, COLOR_PRESETS[currentStep % COLOR_PRESETS.length], 18);
  playUi('click', 0.8);
});
document.getElementById('stage').addEventListener('mousedown', () => { if (!bgMusic) startBgMusic(); }, { once: true });

/* ---------------- mute controls ---------------- */
let muted = false;
document.getElementById('muteBtn').addEventListener('click', () => {
  if (!bgMusic) startBgMusic();
  muted = !muted;
  if (bgMusic) bgMusic.muted = muted;
  document.getElementById('muteBtn').textContent = muted ? '🔇' : '🔊';
});
document.getElementById('muteToggle').addEventListener('click', () => {
  if (!bgMusic) startBgMusic();
  muted = !muted;
  if (bgMusic) bgMusic.muted = muted;
  document.getElementById('muteToggle').textContent = muted ? 'Unmute' : 'Mute';
});

/* play hero sound button */
playHeroSoundBtn.addEventListener('click', () => {
  const name = heroName.textContent || '';
  const hero = HEROES.find(h => name.includes(h.name));
  if (hero) { try { const a = new Audio(hero.sound); a.volume = 0.95; a.play().catch(() => {}); spawnBurst(window.innerWidth / 2, window.innerHeight / 2, COLOR_PRESETS[currentStep % COLOR_PRESETS.length], 40); } catch (e) {} }
});
retryBtn.addEventListener('click', () => location.reload());

/* next/skip */
document.getElementById('nextBtn').addEventListener('click', () => {
  playUi('whoosh', 0.6);
  spawnBurst(window.innerWidth / 2, window.innerHeight / 2, COLOR_PRESETS[currentStep % COLOR_PRESETS.length], 12);
  if (currentStep < QUESTIONS.length - 1) renderQuestion(currentStep + 1);
  else computeResult();
});

/* keyboard accessibility: 1-4 pick options; space = next */
window.addEventListener('keydown', (e) => {
  if (e.key >= '1' && e.key <= '4') {
    const idx = parseInt(e.key) - 1;
    const btns = document.querySelectorAll('.opt');
    if (btns[idx]) btns[idx].click();
  } else if (e.code === 'Space') {
    e.preventDefault();
    const first = document.querySelector('.opt');
    if (first) first.click();
  }
});

/* ---------------- Init ---------------- */
renderQuestion(0);
startLoop();
resizeCanvas();
setInterval(() => spawnFloating(COLOR_PRESETS[currentStep % COLOR_PRESETS.length], 3), 1900);
</script>
</body>
</html>
