<script setup>
import { ref } from 'vue'
import { copyText } from './utils'

const input = ref('Hello, DevBox!')
const algo = ref('SHA-256')
const algos = ['SHA-1', 'SHA-256', 'SHA-384', 'SHA-512']
const output = ref('')

async function calc() {
  const data = new TextEncoder().encode(input.value)
  const buf = await crypto.subtle.digest(algo.value, data)
  output.value = Array.from(new Uint8Array(buf))
    .map((b) => b.toString(16).padStart(2, '0'))
    .join('')
}

async function copy() {
  if (await copyText(output.value)) output.value = '已复制!'
}
</script>

<template>
  <label class="field">
    输入文本
    <textarea v-model="input" rows="6" spellcheck="false"></textarea>
  </label>
  <div class="row" style="margin-top: 12px">
    <select v-model="algo" style="width: auto">
      <option v-for="a in algos" :key="a" :value="a">{{ a }}</option>
    </select>
    <button class="primary" @click="calc">计算</button>
    <button @click="copy">复制结果</button>
  </div>
  <div v-if="output" class="output-box" style="margin-top: 12px">{{ output }}</div>
  <p class="hint">注：MD5 已不安全，未提供；浏览器 WebCrypto 仅支持 SHA 系列。</p>
</template>
