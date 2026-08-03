<script setup>
import { ref } from 'vue'
import { copyText } from './utils'

const count = ref(5)
const uppercase = ref(false)
const hyphen = ref(true)
const results = ref([])

function gen() {
  const n = Math.min(Math.max(Number(count.value) || 1, 1), 500)
  results.value = Array.from({ length: n }, () => {
    let id = crypto.randomUUID()
    if (!hyphen.value) id = id.replaceAll('-', '')
    if (uppercase.value) id = id.toUpperCase()
    return id
  })
}

async function copyAll() {
  if (await copyText(results.value.join('\n'))) results.value = ['已复制全部!']
}

gen()
</script>

<template>
  <div class="row">
    <label class="row" style="gap: 6px">
      数量
      <input v-model.number="count" type="number" min="1" max="500" style="width: 90px" />
    </label>
    <label class="row" style="gap: 6px">
      <input type="checkbox" v-model="uppercase" style="width: auto" /> 大写
    </label>
    <label class="row" style="gap: 6px">
      <input type="checkbox" v-model="hyphen" style="width: auto" /> 含连字符
    </label>
    <button class="primary" @click="gen">生成</button>
    <button @click="copyAll">复制全部</button>
  </div>
  <div class="output-box" style="margin-top: 14px; max-height: 320px; overflow: auto">
    <div v-for="id in results" :key="id" class="mono" style="padding: 2px 0">{{ id }}</div>
  </div>
</template>
