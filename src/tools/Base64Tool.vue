<script setup>
import { ref } from 'vue'
import { copyText } from './utils'

const input = ref('Hello, 世界!')
const output = ref('')
const error = ref('')

function encode() {
  try {
    output.value = btoa(String.fromCharCode(...new TextEncoder().encode(input.value)))
    error.value = ''
  } catch (e) {
    error.value = `编码失败: ${e.message}`
  }
}

function decode() {
  try {
    const bin = atob(input.value.trim())
    const bytes = Uint8Array.from(bin, (c) => c.charCodeAt(0))
    output.value = new TextDecoder().decode(bytes)
    error.value = ''
  } catch (e) {
    error.value = `解码失败: ${e.message}`
  }
}

function swap() {
  ;[input.value, output.value] = [output.value, input.value]
}

async function copy() {
  if (await copyText(output.value)) output.value = '已复制!'
}
</script>

<template>
  <div class="tool-grid cols-2">
    <label class="field">
      输入
      <textarea v-model="input" rows="10" spellcheck="false"></textarea>
    </label>
    <label class="field">
      输出
      <textarea v-model="output" rows="10" spellcheck="false" readonly></textarea>
    </label>
  </div>
  <p v-if="error" class="err">{{ error }}</p>
  <div class="row">
    <button class="primary" @click="encode">编码 →</button>
    <button class="primary" @click="decode">← 解码</button>
    <button @click="swap">交换输入输出</button>
    <button @click="copy">复制结果</button>
  </div>
</template>
