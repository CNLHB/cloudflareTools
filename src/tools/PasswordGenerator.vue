<script setup>
import { ref } from 'vue'
import { copyText } from './utils'

const length = ref(16)
const opts = ref({ upper: true, lower: true, digit: true, symbol: true })
const password = ref('')
const strength = ref('')

const SETS = {
  upper: 'ABCDEFGHJKLMNPQRSTUVWXYZ',
  lower: 'abcdefghijkmnpqrstuvwxyz',
  digit: '23456789',
  symbol: '!@#$%^&*()-_=+[]{};:,.?',
}

function gen() {
  const pools = Object.entries(SETS).filter(([k]) => opts.value[k]).map(([, v]) => v)
  if (!pools.length) {
    password.value = ''
    strength.value = '请至少选择一种字符类型'
    return
  }
  const all = pools.join('')
  const rand = new Uint32Array(Number(length.value))
  crypto.getRandomValues(rand)
  const chars = Array.from(rand, (n, i) => all[n % all.length])
  // 保证每类至少出现一次
  pools.forEach((pool, i) => {
    const r = new Uint32Array(2)
    crypto.getRandomValues(r)
    chars[r[0] % chars.length] = pool[r[1] % pool.length]
  })
  password.value = chars.join('')
  const poolSize = all.length
  const entropy = Math.round(chars.length * Math.log2(poolSize))
  strength.value = `熵 ≈ ${entropy} bit ${entropy >= 80 ? '（强）' : entropy >= 55 ? '（中等）' : '（弱）'}`
}

async function copy() {
  if (await copyText(password.value)) strength.value = '已复制!'
}

gen()
</script>

<template>
  <div class="output-box" style="font-size: 18px; letter-spacing: 1px">{{ password || '—' }}</div>
  <p class="hint">{{ strength }}</p>
  <div class="row">
    <label class="row" style="gap: 6px">
      长度
      <input v-model.number="length" type="number" min="6" max="128" style="width: 80px" />
    </label>
    <label class="row" style="gap: 6px"><input type="checkbox" v-model="opts.upper" style="width: auto" /> 大写</label>
    <label class="row" style="gap: 6px"><input type="checkbox" v-model="opts.lower" style="width: auto" /> 小写</label>
    <label class="row" style="gap: 6px"><input type="checkbox" v-model="opts.digit" style="width: auto" /> 数字</label>
    <label class="row" style="gap: 6px"><input type="checkbox" v-model="opts.symbol" style="width: auto" /> 符号</label>
    <button class="primary" @click="gen">重新生成</button>
    <button @click="copy">复制</button>
  </div>
</template>
