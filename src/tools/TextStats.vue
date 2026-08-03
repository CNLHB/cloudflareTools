<script setup>
import { ref, computed } from 'vue'

const text = ref('DevBox 是一个纯前端的个人工具箱 Demo。\nBuilt with Vite + Vue, deployed on Cloudflare Pages.')

const stats = computed(() => {
  const t = text.value
  const chars = [...t].length
  const noSpace = [...t.replace(/\s/g, '')].length
  const cjk = (t.match(/[\u4e00-\u9fff]/g) || []).length
  const words = (t.trim().match(/[A-Za-z0-9_'-]+|[\u4e00-\u9fff]/g) || []).length
  const lines = t ? t.split('\n').length : 0
  return { chars, noSpace, cjk, words, lines, bytes: new TextEncoder().encode(t).length }
})

const items = computed(() => [
  ['总字符数', stats.value.chars],
  ['字符数（不含空白）', stats.value.noSpace],
  ['中文字符', stats.value.cjk],
  ['单词数', stats.value.words],
  ['行数', stats.value.lines],
  ['UTF-8 字节数', stats.value.bytes],
])
</script>

<template>
  <label class="field">
    输入文本
    <textarea v-model="text" rows="8" spellcheck="false"></textarea>
  </label>
  <div class="stat-grid">
    <div v-for="[label, value] in items" :key="label" class="stat-card">
      <strong>{{ value }}</strong>
      <span>{{ label }}</span>
    </div>
  </div>
</template>

<style scoped>
.stat-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
  gap: 10px;
  margin-top: 14px;
}

.stat-card {
  background: var(--bg-soft);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-card strong {
  font-size: 20px;
  color: var(--accent);
}

.stat-card span {
  font-size: 12px;
  color: var(--text-dim);
}
</style>
