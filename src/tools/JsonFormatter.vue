<script setup>
import { ref } from 'vue'
import { copyText } from './utils'

const input = ref('{\n  "name": "DevBox",\n  "tags": ["vite", "vue", "cloudflare"]\n}')
const output = ref('')
const error = ref('')

function format(indent) {
  try {
    output.value = JSON.stringify(JSON.parse(input.value), null, indent)
    error.value = ''
  } catch (e) {
    error.value = `解析失败: ${e.message}`
    output.value = ''
  }
}

function validate() {
  try {
    JSON.parse(input.value)
    error.value = ''
    output.value = '✅ JSON 合法'
  } catch (e) {
    error.value = `❌ JSON 不合法: ${e.message}`
    output.value = ''
  }
}

async function copy() {
  if (await copyText(output.value)) output.value = '已复制!'
}

const sample = `{"id":1,"title":"Hello","list":[{"a":true},{"b":null}],"meta":{"version":"1.0"}}`
</script>

<template>
  <div class="tool-grid cols-2">
    <label class="field">
      输入 JSON
      <textarea v-model="input" rows="14" spellcheck="false"></textarea>
    </label>
    <label class="field">
      输出结果
      <textarea v-model="output" rows="14" spellcheck="false" readonly :class="{ err: error }"></textarea>
    </label>
  </div>
  <p v-if="error" class="err">{{ error }}</p>
  <div class="row">
    <button class="primary" @click="format(2)">格式化 (2空格)</button>
    <button @click="format(4)">格式化 (4空格)</button>
    <button @click="format(0)">压缩</button>
    <button @click="validate">校验</button>
    <button @click="copy">复制结果</button>
    <button @click="input = sample">填入示例</button>
  </div>
</template>
