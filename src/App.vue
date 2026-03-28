<template>
  <div class="playground" :class="theme">
    <header>
      <h1>vue-audit-table <span class="badge">playground</span></h1>

      <div class="theme-toggle" @click="toggleTheme" :title="`Switch to ${theme === 'dark' ? 'light' : 'dark'} mode`">
        <span class="icon">{{ theme === 'dark' ? '☀️' : '🌙' }}</span>
        <span>{{ theme === 'dark' ? 'Light mode' : 'Dark mode' }}</span>
      </div>
    </header>

    <div class="controls">
      <div class="panel">
        <label>Old Value (JSON)</label>
        <textarea v-model="oldRaw" @input="parse" rows="12" spellcheck="false" />
        <span v-if="oldError" class="error">{{ oldError }}</span>
      </div>
      <div class="panel">
        <label>New Value (JSON)</label>
        <textarea v-model="newRaw" @input="parse" rows="12" spellcheck="false" />
        <span v-if="newError" class="error">{{ newError }}</span>
      </div>
    </div>

    <div class="preview">
      <h2>Diff Preview</h2>
      <AuditTable
        v-if="oldParsed && newParsed"
        :old-value="oldParsed"
        :new-value="newParsed"
        :theme="theme"
      />
      <p v-else class="hint">Fix the JSON above to see the diff.</p>
    </div>

    <div class="preview">
      <h2>Custom Colors Example</h2>
      <AuditTable
        v-if="oldParsed && newParsed"
        :old-value="oldParsed"
        :new-value="newParsed"
        :theme="theme"
        :colors="customColors"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import AuditTable from './components/AuditTable.vue'

const theme = ref<'light' | 'dark'>('dark')
const toggleTheme = () => theme.value = theme.value === 'dark' ? 'light' : 'dark'

const customColors = computed(() =>
  theme.value === 'dark'
    ? { old: '#7c2d2d', new: '#14532d', border: '#6366f1', text: '#e2e8f0' }
    : { old: '#fee2e2', new: '#dcfce7', border: '#6366f1', text: '#1e1e2e' }
)

const defaultOld = {
  name: 'Alice',
  age: 30,
  role: 'admin',
  address: { city: 'Zagreb', zip: '10000' },
}

const defaultNew = {
  name: 'Alice',
  age: 31,
  role: 'user',
  address: { city: 'Split', zip: '21000' },
  email: 'alice@example.com',
}

const oldRaw = ref(JSON.stringify(defaultOld, null, 2))
const newRaw = ref(JSON.stringify(defaultNew, null, 2))
const oldParsed = ref<Record<string, any>>(defaultOld)
const newParsed = ref<Record<string, any>>(defaultNew)
const oldError = ref('')
const newError = ref('')

const parse = () => {
  try { oldParsed.value = JSON.parse(oldRaw.value); oldError.value = '' }
  catch (e: any) { oldError.value = e.message; oldParsed.value = null as any }
  try { newParsed.value = JSON.parse(newRaw.value); newError.value = '' }
  catch (e: any) { newError.value = e.message; newParsed.value = null as any }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=JetBrains+Mono&display=swap');

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

/* ── Theme tokens ─────────────────────────────── */
.playground.dark  { --bg: #0f1117; --surface: #1e2130; --border: #2d3748; --text: #e2e8f0; --muted: #94a3b8; --accent: #6ee7f7; }
.playground.light { --bg: #f1f5f9; --surface: #ffffff; --border: #e2e8f0; --text: #0f172a; --muted: #64748b; --accent: #6366f1; }

body { background: var(--bg, #0f1117); transition: background 0.3s; }

.playground {
  font-family: 'Inter', system-ui, sans-serif;
  max-width: 1100px;
  margin: 0 auto;
  padding: 2.5rem 1.5rem;
  color: var(--text);
  transition: color 0.3s;
  min-height: 100vh;
}

/* ── Header ─────────────────────────────────── */
header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

h1 {
  font-size: 1.6rem;
  font-weight: 700;
  background: linear-gradient(135deg, var(--accent), #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.badge {
  font-size: 0.65rem;
  font-weight: 600;
  background: var(--accent);
  -webkit-background-clip: unset;
  -webkit-text-fill-color: unset;
  color: #0f1117;
  padding: 0.2rem 0.5rem;
  border-radius: 99px;
  vertical-align: middle;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* ── Theme toggle ───────────────────────────── */
.theme-toggle {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 99px;
  padding: 0.45rem 1rem;
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--muted);
  transition: all 0.2s;
  user-select: none;
}
.theme-toggle:hover { border-color: var(--accent); color: var(--text); }
.theme-toggle .icon { font-size: 1rem; }

/* ── Section headings ───────────────────────── */
h2 {
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--muted);
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 0.07em;
}

/* ── JSON editors ───────────────────────────── */
.controls {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.25rem;
  margin-bottom: 1.5rem;
}

.panel { display: flex; flex-direction: column; gap: 0.5rem; }

label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

textarea {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 8px;
  color: var(--text);
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.82rem;
  line-height: 1.6;
  padding: 0.85rem 1rem;
  resize: vertical;
  outline: none;
  transition: border-color 0.2s, background 0.3s;
}
textarea:focus { border-color: var(--accent); }

.error { font-size: 0.75rem; color: #f87171; }

/* ── Preview card ───────────────────────────── */
.preview {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  transition: background 0.3s, border-color 0.3s;
}

.hint { color: var(--muted); font-size: 0.9rem; }

/* ── AuditTable inner table styles ─────────── */
.preview table { width: 100%; border-collapse: collapse; font-size: 0.85rem; }
.preview td { padding: 0.4rem 0.75rem; vertical-align: top; transition: background 0.3s; }
.preview .label { font-weight: 600; width: 30%; }
</style>
