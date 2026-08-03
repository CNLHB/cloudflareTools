<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { copyText } from './utils'

const now = ref(Date.now())
let timer = null
onMounted(() => {
  timer = setInterval(() => (now.value = Date.now()), 1000)
})
onUnmounted(() => clearInterval(timer))

const tsInput = ref('')
const tsResult = ref('')
function tsToDate() {
  const v = tsInput.value.trim()
  if (!/^\d+$/.test(v)) {
    tsResult.value = '请输入纯数字时间戳'
    return
  }
  const ms = v.length > 10 ? Number(v) : Number(v) * 1000
  const d = new Date(ms)
  tsResult.value = isNaN(d.getTime()) ? '无效时间戳' : formatFull(d)
}

const dateInput = ref('')
const dateResult = ref('')
function dateToTs() {
  const d = new Date(dateInput.value.trim())
  if (isNaN(d.getTime())) {
    dateResult.value = '无法解析该日期'
    return
  }
  dateResult.value = `秒: ${Math.floor(d.getTime() / 1000)}\n毫秒: ${d.getTime()}`
}

function formatFull(d) {
  const p = (n) => String(n).padStart(2, '0')
  return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())} ${p(d.getHours())}:${p(d.getMinutes())}:${p(d.getSeconds())}`
}
</script>

<template>
  <div class="now-card">
    <span class="muted">当前时间戳</span>
    <strong class="mono">{{ Math.floor(now / 1000) }}</strong>
    <span class="muted mono">{{ now }} ms</span>
    <span class="muted">{{ formatFull(new Date(now)) }}</span>
  </div>

  <div class="tool-grid cols-2">
    <div class="field">
      <label class="field">
        时间戳 → 日期（自动识别秒/毫秒）
        <input v-model="tsInput" placeholder="如 1754179200" />
      </label>
      <button class="primary" @click="tsToDate">转换</button>
      <div v-if="tsResult" class="output-box">{{ tsResult }}</div>
    </div>
    <div class="field">
      <label class="field">
        日期 → 时间戳（如 2026-08-03 12:00）
        <input v-model="dateInput" placeholder="如 2026-08-03 12:00" />
      </label>
      <button class="primary" @click="dateToTs">转换</button>
      <div v-if="dateResult" class="output-box">{{ dateResult }}</div>
    </div>
  </div>
</template>

<style scoped>
.now-card {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  background: var(--bg-soft);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 14px 16px;
  margin-bottom: 16px;
}

.now-card strong {
  font-size: 22px;
  color: var(--accent);
}

.field {
  gap: 10px;
}
</style>
