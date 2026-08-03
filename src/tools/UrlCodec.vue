<script setup>
import { ref } from 'vue'
import { copyText } from './utils'

const input = ref('https://example.com/path?q=你好&a=1 2')
const output = ref('')
const error = ref('')
const fullUrl = ref(true)

function encode() {
  try {
    output.value = fullUrl.value ? encodeURI(input.value) : encodeURIComponent(input.value)
    error.value = ''
  } catch (e) {
    error.value = `编码失败: ${e.message}`
  }
}

function decode() {
  try {
    output.value = fullUrl.value ? decodeURI(input.value) : decodeURIComponent(input.value)
    error.value = ''
  } catch (e) {
    error.value = `解码失败: ${e.message}`
  }
}

async function copy() {
  if (await copyText(output.value)) output.value = '已复制!'
}
</script>

<template>
  <div class="tool-grid cols-2">
    <label class="field">
      输入
      <textarea v-model="input" rows="8" spellcheck="false"></textarea>
    </label>
    <label class="field">
      输出
      <textarea v-model="output" rows="8" spellcheck="false" readonly></textarea>
    </label>
  </div>
  <p v-if="error" class="err">{{ error }}</p>
  <div class="row">
    <select v-model="fullUrl" style="width: auto">
      <option :value="true">encodeURI（完整 URL，保留 ? & = 等）</option>
      <option :value="false">encodeURIComponent（URL 组件，全部转义）</option>
    </select>
    <button class="primary" @click="encode">编码</button>
    <button class="primary" @click="decode">解码</button>
    <button @click="copy">复制结果</button>
  </div>
</template>
