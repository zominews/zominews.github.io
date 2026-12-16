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

const topics = computed(() => {
  const seen = []
  for (const day of days.value)
    for (const item of day.items || [])
      if (item.category && !seen.includes(item.category)) seen.push(item.category)
  return ['A vekpi', ...seen]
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

function clearFilters() {
  query.value = ''
  topic.value = 'A vekpi'
}
</script>

<template>
  <header>
    <h1>Zomi News</h1>
    <p class="sub">Leitung bup thuthang · Tedim pau tawh · Nisim thuthang thak</p>
    <p v-if="days.length" class="date">
      {{ days[0].label }} · A tawpna update: {{ updated }}
    </p>
  </header>

  <div class="tools">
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

    <div class="topics" role="group" aria-label="Thulute – ämnen">
      <span class="topics-label">Thulute:</span>
      <button
        v-for="t in topics"
        :key="t"
        type="button"
        :class="{ active: topic === t }"
        @click="topic = t"
      >{{ t }}</button>
    </div>
  </div>

  <main>
    <p v-if="loading" class="status">Thuthangte hong tung laitak hi…</p>
    <p v-else-if="error" class="status">{{ error }}</p>
    <template v-else>
      <p class="status">
        Thuthang {{ resultCount }} kimu hi
        <span v-if="topic !== 'A vekpi'">· {{ topic }}</span>
        <span v-if="query">· “{{ query }}”</span>
      </p>

      <div v-if="resultCount === 0" class="empty">
        <p>Hih zongna tawh a kituak thuthang om lo hi.</p>
        <button type="button" @click="clearFilters">A vekpi en kik in</button>
      </div>

      <section v-for="(day, di) in filteredDays" :key="day.date">
        <h2>{{ di === 0 && !query && topic === 'A vekpi' ? 'Tuni thuthang' : 'Thuthang' }} · {{ day.label }}</h2>
        <article v-for="item in day.items" :key="day.date + item.title" class="card">
          <div class="meta">
            <button type="button" class="cat" @click="topic = item.category">{{ item.category }}</button>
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
      </section>
    </template>
  </main>

  <footer>
    <p>Hih page ah thuthangte pen thuthang lakna (source) te panin a tom in Tedim pau tawh kigelh hi. A kicing zaw in sim nuam leh thuthang lakna link te meek in.</p>
    <p>Tedim pau a dik lo a om leh hong gen un, ka puah ding hi. Thuthang thakte nisim hong kikheel ding hi.</p>
    <p>Zomi News · zominews.github.io · Vue tawh kibawl hi</p>
  </footer>
</template>

<style>
:root {
  --bg: #faf7f0; --card: #fff; --ink: #1c1a17; --muted: #6b6459;
  --accent: #8a1f1f; --accent2: #14532d; --line: #e7dfd2;
}
* { box-sizing: border-box; }
body {
  margin: 0; background: var(--bg); color: var(--ink);
  font-family: Georgia, 'Times New Roman', serif; line-height: 1.55;
}
header {
  background: var(--accent2); color: #fff;
  padding: 28px 16px 20px; text-align: center;
}
header h1 { margin: 0; font-size: 2.4rem; letter-spacing: .02em; }
header .sub { margin: 6px 0 0; font-size: 1.05rem; opacity: .92; }
header .date { margin: 10px 0 0; font-size: .95rem; opacity: .85; }
.tools {
  position: sticky; top: 0; z-index: 10;
  background: var(--bg); border-bottom: 1px solid var(--line);
  padding: 12px 14px;
}
.search {
  display: flex; align-items: center; gap: 8px;
  max-width: 820px; margin: 0 auto;
  background: var(--card); border: 2px solid var(--accent2);
  border-radius: 999px; padding: 8px 16px;
}
.search input {
  flex: 1; border: 0; outline: 0; background: transparent;
  color: var(--ink); font: inherit; font-size: 1.05rem; min-width: 0;
}
.search button {
  border: 0; background: transparent; color: var(--muted);
  font-size: 1rem; cursor: pointer; padding: 2px 4px;
}
.topics {
  display: flex; flex-wrap: wrap; gap: 8px; align-items: center;
  max-width: 820px; margin: 10px auto 0;
}
.topics-label { font-weight: bold; color: var(--muted); font-size: .95rem; }
.topics button {
  border: 1px solid var(--accent2); background: var(--card);
  color: var(--accent2); border-radius: 999px;
  padding: 5px 13px; font: inherit; font-size: .95rem; cursor: pointer;
}
.topics button.active { background: var(--accent2); color: #fff; }
main { max-width: 820px; margin: 0 auto; padding: 8px 14px 40px; }
.status { color: var(--muted); margin: 14px 0 0; }
h2 {
  font-size: 1.35rem; border-bottom: 3px solid var(--accent);
  padding-bottom: 6px; margin: 22px 0 14px;
}
.card {
  background: var(--card); border: 1px solid var(--line);
  border-radius: 12px; padding: 16px 18px; margin: 0 0 14px;
}
.meta {
  display: flex; gap: 10px; flex-wrap: wrap; align-items: center;
  font-size: .85rem; color: var(--muted);
  text-transform: uppercase; letter-spacing: .05em;
}
.cat {
  border: 0; background: transparent; padding: 0; cursor: pointer;
  color: var(--accent); font: inherit; font-weight: bold;
  text-transform: uppercase; letter-spacing: .05em;
}
.card h3 { margin: 8px 0; font-size: 1.3rem; line-height: 1.3; }
.card p { margin: 0 0 10px; font-size: 1.05rem; }
.src { font-size: .9rem; color: var(--muted); }
.src a { color: var(--accent2); }
.empty { text-align: center; padding: 36px 0; }
.empty button {
  border: 1px solid var(--accent2); background: var(--accent2); color: #fff;
  border-radius: 999px; padding: 8px 18px; font: inherit; cursor: pointer;
}
footer {
  max-width: 820px; margin: 0 auto; padding: 0 14px 36px;
  color: var(--muted); font-size: .95rem;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #161513; --card: #211f1c; --ink: #f2ede4;
    --muted: #b3aa9c; --line: #3a362f;
  }
  .topics button { color: #9fd3ae; border-color: #9fd3ae; }
  .topics button.active { background: var(--accent2); color: #fff; }
  .src a { color: #9fd3ae; }
}
</style>
