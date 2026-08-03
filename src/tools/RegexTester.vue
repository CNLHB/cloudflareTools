<script setup>
import { ref, computed } from 'vue'

const pattern = ref('\\d+')
const flags = ref('g')
const text = ref('订单号 A1001 与 B2002，共 2 项，编号 3003。')

const result = computed(() => {
  if (!pattern.value) return { error: '', matches: [] }
  try {
    const re = new RegExp(pattern.value, flags.value)
    const matches = []
    if (re.global) {
      for (const m of text.value.matchAll(re)) {
        matches.push({ value: m[0], index: m.index })
        if (matches.length >= 200) break
      }
    } else {
      const m = re.exec(text.value)
      if (m) matches.push({ value: m[0], index: m.index })
    }
    return { error: '', matches }
  } catch (e) {
    return { error: e.message, matches: [] }
  }
})

const highlighted = computed(() => {
  const { error, matches } = result.value
  if (error || !matches.length) return null
  let out = ''
  let last = 0
  for (const m of matches) {
    if (m.value === '') continue
    out += escapeHtml(text.value.slice(last, m.index))
    out += `<mark>${escapeHtml(m.value)}</mark>`
    last = m.index + m.value.length
  }
  return out + escapeHtml(text.value.slice(last))
})

function escapeHtml(s) {
  return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
}
</script>

<template>
  <div class="row">
    <input v-model="pattern" placeholder="正则表达式" class="mono" style="flex: 1" />
    <input v-model="flags" placeholder="标志" class="mono" style="width: 90px" />
  </div>
  <label class="field" style="margin-top: 12px">
    测试文本
    <textarea v-model="text" rows="6" spellcheck="false"></textarea>
  </label>

  <p v-if="result.error" class="err" style="margin-top: 10px">正则错误: {{ result.error }}</p>
  <template v-else>
    <p style="margin-top: 10px">
      匹配到 <strong class="ok">{{ result.matches.length }}</strong> 项
    </p>
    <div v-if="highlighted" class="output-box" v-html="highlighted"></div>
    <div v-if="result.matches.length" class="output-box" style="margin-top: 10px; max-height: 200px; overflow: auto">
      <div v-for="(m, i) in result.matches" :key="i" class="mono" style="padding: 2px 0">
        [{{ m.index }}] {{ m.value }}
      </div>
    </div>
  </template>
</template>

<style scoped>
.output-box :deep(mark) {
  background: var(--accent-soft);
  color: var(--accent);
  border-radius: 3px;
  padding: 0 2px;
}
</style>
