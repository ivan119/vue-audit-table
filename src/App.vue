<template>
  <div class="playground">
    <h1>vue-audit-table · Playground</h1>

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
      />
      <p v-else class="hint">Fix the JSON above to see the diff.</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import AuditTable from './components/AuditTable.vue'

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
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Inter', system-ui, sans-serif;
  background: #0f1117;
  color: #e2e8f0;
  min-height: 100vh;
}

.playground {
  max-width: 1100px;
  margin: 0 auto;
  padding: 2.5rem 1.5rem;
}

h1 {
  font-size: 1.6rem;
  font-weight: 700;
  background: linear-gradient(135deg, #6ee7f7, #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 2rem;
}

h2 {
  font-size: 1rem;
  font-weight: 600;
  color: #94a3b8;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.controls {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.25rem;
  margin-bottom: 2rem;
}

.panel {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

label {
  font-size: 0.8rem;
  font-weight: 600;
  color: #94a3b8;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

textarea {
  background: #1e2130;
  border: 1px solid #2d3748;
  border-radius: 8px;
  color: #e2e8f0;
  font-family: 'JetBrains Mono', 'Fira Code', monospace;
  font-size: 0.82rem;
  line-height: 1.6;
  padding: 0.85rem 1rem;
  resize: vertical;
  outline: none;
  transition: border-color 0.2s;
}
textarea:focus { border-color: #6ee7f7; }

.error {
  font-size: 0.75rem;
  color: #f87171;
}

.preview {
  background: #1e2130;
  border: 1px solid #2d3748;
  border-radius: 10px;
  padding: 1.5rem;
}

.hint { color: #64748b; font-size: 0.9rem; }

/* --- Style the AuditTable output --- */
.preview table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.85rem;
}
.preview td {
  padding: 0.4rem 0.75rem;
  vertical-align: top;
}
.preview .label { font-weight: 600; width: 30%; }
</style>
