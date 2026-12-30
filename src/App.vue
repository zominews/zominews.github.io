<script setup>
import { ref, computed, onMounted } from 'vue'

const days = ref([])
const updated = ref('')
const query = ref('')
const topic = ref('A vekpi')
const loading = ref(true)
const error = ref('')

onMounted(async () => {
  try {
    const res = await fetch('news.json', { cache: 'no-cache' })
    if (!res.ok) throw new Error('news.json ' + res.status)
    const data = await res.json()
    days.value = data.days || []
    updated.value = (data.updated || '').slice(0, 10)
  } catch (e) {
    error.value = 'Thuthangte hong tung thei lo hi. Internet en kik in.'
  } finally {
    loading.value = false
  }
})

const topicOrder = [
  'Myanmar / Zogam', 'AI', 'Europe', 'Asia', 'America', 'Africa',
  'Sum leh pai', 'Technology', 'Cidamna', 'Khuahun', 'Kimawlna',
]
const topics = computed(() => {
  const seen = []
  for (const day of days.value)
    for (const item of day.items || [])
      if (item.category && !seen.includes(item.category)) seen.push(item.category)
  const ordered = topicOrder.filter(t => seen.includes(t))
  const rest = seen.filter(t => !topicOrder.includes(t))
  // AI is always shown (En asked for an AI topic 2026-12-30); every edition
  // carries at least one AI item, so it normally has stories behind it.
  if (!ordered.includes('AI')) ordered.splice(1, 0, 'AI')
  return ['A vekpi', ...ordered, ...rest]
})

function matches(item) {
  if (topic.value !== 'A vekpi' && item.category !== topic.value) return false
  const q = query.value.trim().toLowerCase()
  if (!q) return true
  const hay = [item.title, item.text, item.place, item.category]
    .join(' ').toLowerCase()
  return q.split(/\s+/).every(word => hay.includes(word))
}

const filteredDays = computed(() =>
  days.value
    .map(day => ({ ...day, items: (day.items || []).filter(matches) }))
    .filter(day => day.items.length > 0)
)

const resultCount = computed(() =>
  filteredDays.value.reduce((n, day) => n + day.items.length, 0)
)

const isFront = computed(() => !query.value.trim() && topic.value === 'A vekpi')
const today = computed(() => days.value[0] || null)
const hero = computed(() => (isFront.value && today.value ? today.value.items[0] : null))
const heroSide = computed(() =>
  isFront.value && today.value ? today.value.items.slice(1, 5) : []
)

function sectionItems(day, di) {
  if (isFront.value && di === 0) return day.items.slice(5)
  return day.items
}

const categoryColors = {
  'Myanmar / Zogam': '#c8102e',
  'AI': '#4527a0',
  'Europe': '#0057a8',
  'Asia': '#7a1fa2',
  'America': '#0b5394',
  'Africa': '#e65100',
  'Sum leh pai': '#1b7a43',
  'Technology': '#00838f',
  'Cidamna': '#ad1457',
  'Khuahun': '#2e7d32',
  'Kimawlna': '#f9a825',
}
function catColor(item) {
  return categoryColors[item.category] || '#c8102e'
}

function clearFilters() {
  query.value = ''
  topic.value = 'A vekpi'
}
function pickTopic(t) {
  topic.value = t
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <div class="topbar">
    <span v-if="today">{{ today.label }}</span>
    <span class="topbar-right">Leitung bup thuthang · Tedim pau tawh · Nisim update</span>
  </div>

  <header class="masthead">
    <a class="logo" href="#" @click.prevent="clearFilters">ZOMI<span>NEWS</span></a>
    <label class="search">
      <span aria-hidden="true">🔍</span>
      <input
        v-model="query"
        type="search"
        placeholder="Thuthang zong in… (titel, plats, ämne)"
        aria-label="Thuthang zong in – sök nyheter"
      >
      <button v-if="query" type="button" @click="query = ''" aria-label="Rensa sökningen">✕</button>
    </label>
  </header>

  <nav class="nav" aria-label="Thulute – ämnen">
    <div class="nav-inner">
      <button
        v-for="t in topics"
        :key="t"
        type="button"
        :class="{ active: topic === t }"
        @click="pickTopic(t)"
      >{{ t }}</button>
    </div>
  </nav>

  <div v-if="today" class="ticker" aria-label="Thuthang thak">
    <span class="ticker-label"><span class="live-dot"></span>JUST NU</span>
    <div class="ticker-track">
      <div class="ticker-move">
        <span v-for="(item, i) in today.items" :key="'a' + i">{{ item.title }}<b>+++</b></span>
        <span v-for="(item, i) in today.items" :key="'b' + i" aria-hidden="true">{{ item.title }}<b>+++</b></span>
      </div>
    </div>
  </div>

  <main>
    <p v-if="loading" class="status">Thuthangte hong tung laitak hi…</p>
    <p v-else-if="error" class="status">{{ error }}</p>
    <template v-else>
      <p v-if="!isFront" class="status">
        Thuthang {{ resultCount }} kimu hi
        <span v-if="topic !== 'A vekpi'">· {{ topic }}</span>
        <span v-if="query">· “{{ query }}”</span>
        <button type="button" class="reset" @click="clearFilters">A vekpi en kik in</button>
      </p>

      <div v-if="resultCount === 0" class="empty">
        <p>Hih zongna tawh a kituak thuthang om lo hi.</p>
        <button type="button" @click="clearFilters">A vekpi en kik in</button>
      </div>

      <!-- Front page: lead story + side stories + latest list -->
      <div v-if="hero" class="front">
        <article class="hero" :style="{ '--cat': catColor(hero) }">
          <div class="hero-panel">
            <span class="hero-place">{{ hero.place }}</span>
            <span class="hero-cat">{{ hero.category }}</span>
          </div>
          <div class="kicker">
            <button type="button" class="cat" @click="pickTopic(hero.category)">{{ hero.category }}</button>
            <span>{{ hero.place }}</span>
          </div>
          <h1>{{ hero.title }}</h1>
          <p class="lead">{{ hero.text }}</p>
          <p class="src">
            Thuthang lakna:
            <template v-for="(s, i) in hero.sources" :key="s.url">
              <span v-if="i > 0"> · </span>
              <a :href="s.url" target="_blank" rel="noopener">{{ s.name }}</a>
            </template>
          </p>
        </article>

        <div class="front-side">
          <article
            v-for="item in heroSide"
            :key="item.title"
            class="side-card"
            :style="{ '--cat': catColor(item) }"
          >
            <div class="kicker">
              <button type="button" class="cat" @click="pickTopic(item.category)">{{ item.category }}</button>
              <span>{{ item.place }}</span>
            </div>
            <h2>{{ item.title }}</h2>
            <p>{{ item.text }}</p>
            <p class="src">
              <template v-for="(s, i) in item.sources" :key="s.url">
                <span v-if="i > 0"> · </span>
                <a :href="s.url" target="_blank" rel="noopener">{{ s.name }}</a>
              </template>
            </p>
          </article>
        </div>

        <aside class="latest">
          <h2><span class="live-dot"></span>A THAK PEN</h2>
          <ol>
            <li v-for="(item, i) in today.items" :key="item.title">
              <span class="num">{{ i + 1 }}</span>
              <button type="button" @click="query = item.title">{{ item.title }}</button>
            </li>
          </ol>
        </aside>
      </div>

      <section v-for="(day, di) in filteredDays" :key="day.date">
        <template v-if="sectionItems(day, di).length">
          <h2 class="day-head">
            <span>{{ di === 0 && isFront ? 'Tuni thuthang a dangte' : 'Thuthang' }}</span>
            <small>{{ day.label }}</small>
          </h2>
          <div class="grid">
            <article
              v-for="item in sectionItems(day, di)"
              :key="day.date + item.title"
              class="card"
              :style="{ '--cat': catColor(item) }"
            >
              <div class="kicker">
                <button type="button" class="cat" @click="pickTopic(item.category)">{{ item.category }}</button>
                <span>{{ item.place }}</span>
              </div>
              <h3>{{ item.title }}</h3>
              <p>{{ item.text }}</p>
              <p class="src">
                Thuthang lakna:
                <template v-for="(s, i) in item.sources" :key="s.url">
                  <span v-if="i > 0"> · </span>
                  <a :href="s.url" target="_blank" rel="noopener">{{ s.name }}</a>
                </template>
              </p>
            </article>
          </div>
        </template>
      </section>
    </template>
  </main>

  <footer>
    <div class="footer-inner">
      <p class="footer-logo">ZOMI<span>NEWS</span></p>
      <p>Hih page ah thuthangte pen thuthang lakna (source) te panin a tom in Tedim pau tawh kigelh hi. A kicing zaw in sim nuam leh thuthang lakna link te meek in.</p>
      <p>Tedim pau a dik lo a om leh hong gen un, ka puah ding hi. Thuthang thakte nisim hong kikheel ding hi.</p>
      <p class="fine">Zomi News · zominews.github.io · A tawpna update: {{ updated }} · Vue tawh kibawl hi</p>
    </div>
  </footer>
</template>

<style>
:root {
  --red: #c8102e; --red-dark: #9c0c24; --ink: #111; --muted: #5a5a5a;
  --line: #e3e3e3; --bg: #f4f4f4; --card: #fff; --yellow: #ffd400;
}
* { box-sizing: border-box; }
body {
  margin: 0; background: var(--bg); color: var(--ink);
  font-family: Arial, Helvetica, sans-serif; line-height: 1.45;
}
a { color: var(--red); }
button { font-family: inherit; }

/* Top bar + masthead */
.topbar {
  background: #111; color: #fff; font-size: .8rem; font-weight: bold;
  display: flex; justify-content: space-between; gap: 12px;
  padding: 6px 16px; text-transform: uppercase; letter-spacing: .04em;
}
.topbar-right { font-weight: normal; opacity: .85; text-transform: none; letter-spacing: 0; }
.masthead {
  background: #fff; display: flex; align-items: center; gap: 24px;
  padding: 14px 16px 10px; max-width: 1240px; margin: 0 auto;
}
.logo {
  font-size: clamp(2.6rem, 8vw, 4.6rem); font-weight: 900; line-height: .95;
  letter-spacing: -.03em; color: #111; text-decoration: none; white-space: nowrap;
}
.logo span { color: var(--red); }
.search {
  flex: 1; max-width: 460px; margin-left: auto;
  display: flex; align-items: center; gap: 8px;
  border: 2px solid #111; border-radius: 999px; padding: 9px 16px; background: #fff;
}
.search input {
  flex: 1; border: 0; outline: 0; background: transparent;
  color: var(--ink); font: inherit; font-size: 1rem; min-width: 0;
}
.search button { border: 0; background: transparent; color: var(--muted); cursor: pointer; }

/* Red topic nav */
.nav { background: var(--red); position: sticky; top: 0; z-index: 20; box-shadow: 0 2px 8px rgba(0,0,0,.25); }
.nav-inner {
  max-width: 1240px; margin: 0 auto; display: flex; gap: 2px;
  overflow-x: auto; scrollbar-width: none; padding: 0 8px;
}
.nav-inner::-webkit-scrollbar { display: none; }
.nav button {
  border: 0; background: transparent; color: #fff; cursor: pointer;
  font-weight: 900; text-transform: uppercase; font-size: .92rem;
  padding: 12px 14px; white-space: nowrap; letter-spacing: .02em;
}
.nav button:hover { background: var(--red-dark); }
.nav button.active { background: #111; color: var(--yellow); }

/* Breaking ticker */
.ticker { background: #111; color: #fff; display: flex; align-items: stretch; overflow: hidden; }
.ticker-label {
  background: var(--yellow); color: #111; font-weight: 900; font-style: italic;
  padding: 8px 14px; white-space: nowrap; display: flex; align-items: center; gap: 8px;
}
.live-dot {
  width: 9px; height: 9px; border-radius: 50%; background: var(--red);
  display: inline-block; animation: pulse 1.2s infinite;
}
@keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: .25; } }
.ticker-track { overflow: hidden; flex: 1; display: flex; align-items: center; }
.ticker-move {
  display: inline-flex; gap: 28px; white-space: nowrap; padding-left: 20px;
  animation: tick 90s linear infinite; font-weight: bold; font-size: .95rem;
}
.ticker-move b { color: var(--yellow); margin-left: 28px; }
.ticker:hover .ticker-move { animation-play-state: paused; }
@keyframes tick { from { transform: translateX(0); } to { transform: translateX(-50%); } }

/* Layout */
main { max-width: 1240px; margin: 0 auto; padding: 18px 14px 44px; }
.status { color: var(--muted); font-weight: bold; margin: 4px 0 14px; }
.reset {
  margin-left: 10px; border: 0; background: #111; color: #fff; cursor: pointer;
  font-weight: bold; padding: 5px 12px; border-radius: 999px;
}
.front {
  display: grid; grid-template-columns: minmax(0, 2.1fr) minmax(0, 1.25fr) 300px;
  gap: 16px; align-items: start;
}

/* Hero lead story */
.hero { background: var(--card); border-top: 8px solid var(--cat); padding: 0 22px 20px; box-shadow: 0 1px 4px rgba(0,0,0,.12); }
.hero-panel {
  margin: 0 -22px 18px; padding: 34px 22px 26px; color: #fff;
  background: linear-gradient(135deg, var(--cat), #111 130%);
  display: flex; flex-direction: column; gap: 4px;
}
.hero-place { font-size: clamp(1.6rem, 4vw, 2.6rem); font-weight: 900; text-transform: uppercase; letter-spacing: -.01em; line-height: 1.05; }
.hero-cat { font-weight: 900; text-transform: uppercase; color: var(--yellow); letter-spacing: .08em; }
.hero h1 { font-size: clamp(2rem, 5vw, 3.4rem); font-weight: 900; line-height: 1.04; letter-spacing: -.02em; margin: 8px 0 12px; }
.hero .lead { font-size: 1.18rem; line-height: 1.5; margin: 0 0 12px; }

.front-side { display: grid; gap: 16px; }
.side-card, .card {
  background: var(--card); border-top: 5px solid var(--cat);
  padding: 14px 16px 12px; box-shadow: 0 1px 4px rgba(0,0,0,.10);
}
.side-card h2 { font-size: 1.45rem; font-weight: 900; line-height: 1.12; letter-spacing: -.01em; margin: 6px 0 8px; }
.card h3 { font-size: 1.28rem; font-weight: 900; line-height: 1.15; letter-spacing: -.01em; margin: 6px 0 8px; }
.side-card p, .card p { margin: 0 0 9px; font-size: .99rem; }
.side-card:hover h2, .card:hover h3, .hero:hover h1 { text-decoration: underline; text-decoration-color: var(--red); text-decoration-thickness: 3px; }

/* Latest sidebar */
.latest { background: #111; color: #fff; padding: 14px 16px; position: sticky; top: 64px; }
.latest h2 { margin: 0 0 10px; font-size: 1.15rem; font-weight: 900; font-style: italic; display: flex; gap: 9px; align-items: center; }
.latest ol { list-style: none; margin: 0; padding: 0; }
.latest li { display: flex; gap: 10px; padding: 9px 0; border-top: 1px solid #333; align-items: baseline; }
.latest .num { color: var(--yellow); font-weight: 900; font-size: 1.15rem; min-width: 22px; }
.latest button {
  border: 0; background: transparent; color: #fff; text-align: left; cursor: pointer;
  font-weight: bold; font-size: .94rem; line-height: 1.3; padding: 0;
}
.latest button:hover { color: var(--yellow); }

/* Kickers + sources */
.kicker {
  display: flex; gap: 10px; flex-wrap: wrap; align-items: center;
  font-size: .78rem; font-weight: bold; color: var(--muted);
  text-transform: uppercase; letter-spacing: .06em;
}
.cat {
  border: 0; background: var(--cat); color: #fff; cursor: pointer;
  font-weight: 900; text-transform: uppercase; letter-spacing: .06em;
  font-size: .78rem; padding: 3px 9px;
}
.src { font-size: .85rem; color: var(--muted); }
.src a { font-weight: bold; text-decoration: none; }
.src a:hover { text-decoration: underline; }

/* Day sections */
.day-head {
  background: #111; color: #fff; margin: 30px 0 16px; padding: 10px 16px;
  display: flex; justify-content: space-between; align-items: baseline; gap: 12px;
  font-size: 1.3rem; font-weight: 900; text-transform: uppercase; letter-spacing: .02em;
}
.day-head small { color: var(--yellow); font-size: .95rem; text-transform: none; }
.grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; }

.empty { text-align: center; padding: 40px 0; font-weight: bold; }
.empty button {
  border: 0; background: var(--red); color: #fff; font-weight: 900;
  padding: 10px 20px; cursor: pointer; text-transform: uppercase;
}

footer { background: #111; color: #ddd; }
.footer-inner { max-width: 1240px; margin: 0 auto; padding: 28px 16px 34px; }
.footer-logo { font-size: 2rem; font-weight: 900; color: #fff; margin: 0 0 12px; letter-spacing: -.02em; }
.footer-logo span { color: var(--red); }
footer p { margin: 0 0 9px; max-width: 760px; }
footer .fine { color: #999; font-size: .88rem; }

@media (max-width: 1020px) {
  .front { grid-template-columns: minmax(0, 1.6fr) minmax(0, 1fr); }
  .latest { grid-column: 1 / -1; position: static; }
  .grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 680px) {
  .masthead { flex-direction: column; align-items: stretch; gap: 10px; }
  .logo { text-align: center; }
  .search { margin: 0; max-width: none; }
  .topbar-right { display: none; }
  .front, .grid { grid-template-columns: minmax(0, 1fr); }
  .hero { padding: 0 16px 16px; }
  .hero-panel { margin: 0 -16px 14px; padding: 24px 16px 18px; }
}
</style>
