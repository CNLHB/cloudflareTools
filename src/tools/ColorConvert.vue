<script setup>
import { ref, computed } from 'vue'
import { copyText } from './utils'

const hex = ref('#6c8cff')
const error = ref('')

function normalize(v) {
  let s = v.trim().replace(/^#/, '')
  if (/^[0-9a-f]{3}$/i.test(s)) s = s.split('').map((c) => c + c).join('')
  if (!/^[0-9a-f]{6}$/i.test(s)) return null
  return s.toLowerCase()
}

const rgb = computed(() => {
  const s = normalize(hex.value)
  if (!s) return null
  return [parseInt(s.slice(0, 2), 16), parseInt(s.slice(2, 4), 16), parseInt(s.slice(4, 6), 16)]
})

const hsl = computed(() => {
  if (!rgb.value) return null
  const [r, g, b] = rgb.value.map((v) => v / 255)
  const max = Math.max(r, g, b)
  const min = Math.min(r, g, b)
  const l = (max + min) / 2
  let h = 0
  let s = 0
  if (max !== min) {
    const d = max - min
    s = l > 0.5 ? d / (2 - max - min) : d / (max + min)
    if (max === r) h = (g - b) / d + (g < b ? 6 : 0)
    else if (max === g) h = (b - r) / d + 2
    else h = (r - g) / d + 4
    h *= 60
  }
  return [Math.round(h), Math.round(s * 100), Math.round(l * 100)]
})

const formats = computed(() => {
  if (!rgb.value) return []
  return [
    ['HEX', `#${normalize(hex.value)}`],
    ['RGB', `rgb(${rgb.value.join(', ')})`],
    ['HSL', `hsl(${hsl.value.join(', ')})`],
    ['CSS 变量', `--color: #${normalize(hex.value)};`],
  ]
})

function applyHex() {
  const s = normalize(hex.value)
  error.value = s ? '' : '无效的 HEX 颜色'
  if (s) hex.value = `#${s}`
}

function pick(e) {
  hex.value = e.target.value
}

async function copy(v) {
  await copyText(v)
}
</script>

<template>
  <div class="row">
    <label class="row" style="gap: 8px; flex: 1">
      HEX
      <input v-model="hex" class="mono" @change="applyHex" />
    </label>
    <input type="color" :value="rgb ? `#${normalize(hex)}` : '#6c8cff'" @input="pick" style="width: 56px; height: 40px; padding: 4px" />
    <div v-if="rgb" class="preview" :style="{ background: `#${normalize(hex)}` }"></div>
  </div>
  <p v-if="error" class="err">{{ error }}</p>

  <div v-if="rgb" class="list">
    <div v-for="[label, value] in formats" :key="label" class="item">
      <span class="muted">{{ label }}</span>
      <code>{{ value }}</code>
      <button @click="copy(value)">复制</button>
    </div>
  </div>
</template>

<style scoped>
.preview {
  width: 56px;
  height: 40px;
  border-radius: 8px;
  border: 1px solid var(--border);
}

.list {
  margin-top: 14px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.item {
  display: flex;
  align-items: center;
  gap: 12px;
  background: var(--bg-soft);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 8px 12px;
}

.item span {
  width: 80px;
  font-size: 13px;
}

.item code {
  flex: 1;
}

.item button {
  padding: 4px 10px;
  font-size: 12px;
}
</style>
