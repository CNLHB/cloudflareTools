<script setup>
import { defineAsyncComponent, markRaw, onBeforeUnmount, onMounted, ref } from 'vue'
const About = defineAsyncComponent(() => import('./About.vue'))
import JsonFormatter from './tools/JsonFormatter.vue'
import Base64Tool from './tools/Base64Tool.vue'
import UrlCodec from './tools/UrlCodec.vue'
import TimestampTool from './tools/TimestampTool.vue'
import UuidGenerator from './tools/UuidGenerator.vue'
import PasswordGenerator from './tools/PasswordGenerator.vue'
import HashTool from './tools/HashTool.vue'
import RegexTester from './tools/RegexTester.vue'
import TextStats from './tools/TextStats.vue'
import ColorConvert from './tools/ColorConvert.vue'

const tools = [
  { name: 'JSON 格式化', icon: '🧩', desc: '格式化 / 压缩 / 校验 JSON', comp: markRaw(JsonFormatter) },
  { name: 'Base64', icon: '🔐', desc: 'Base64 编码与解码（支持中文）', comp: markRaw(Base64Tool) },
  { name: 'URL 编解码', icon: '🔗', desc: 'URL / URI 组件编码解码', comp: markRaw(UrlCodec) },
  { name: '时间戳', icon: '⏱️', desc: '时间戳与日期互转', comp: markRaw(TimestampTool) },
  { name: 'UUID 生成', icon: '🆔', desc: '批量生成 UUID / 短 ID', comp: markRaw(UuidGenerator) },
  { name: '密码生成', icon: '🔑', desc: '随机强密码生成器', comp: markRaw(PasswordGenerator) },
  { name: 'Hash 计算', icon: '🧮', desc: 'SHA-1 / SHA-256 摘要（WebCrypto）', comp: markRaw(HashTool) },
  { name: '正则测试', icon: '🧪', desc: '实时正则匹配与高亮', comp: markRaw(RegexTester) },
  { name: '文本统计', icon: '📊', desc: '字数 / 字符 / 词频统计', comp: markRaw(TextStats) },
  { name: '颜色转换', icon: '🎨', desc: 'HEX / RGB / HSL 互转与预览', comp: markRaw(ColorConvert) },
]

const current = ref(tools[0])

const route = ref(location.hash.slice(1) || 'home')

function onHashChange() {
  route.value = location.hash.slice(1) || 'home'
}

onMounted(() => window.addEventListener('hashchange', onHashChange))
onBeforeUnmount(() => window.removeEventListener('hashchange', onHashChange))

function goAbout() {
  location.hash = '#about'
}

function goHome() {
  location.hash = '#home'
}
</script>

<template>
  <About v-if="route === 'about'" @back="goHome" />

  <template v-else>
    <header class="topbar">
      <div class="brand">
        <span class="logo">⚡</span>
        <span>DevBox</span>
        <span class="tag">Cloudflare Pages</span>
      </div>
      <div class="row">
        <span class="hint">纯前端运行 · 无服务端依赖</span>
        <button class="about-btn" @click="goAbout">
          <span class="mini-avatar">D</span>
          个人介绍
        </button>
      </div>
    </header>

    <main class="layout">
    <nav class="sidebar">
      <button
        v-for="tool in tools"
        :key="tool.name"
        class="nav-item"
        :class="{ active: current === tool }"
        @click="current = tool"
      >
        <span class="icon">{{ tool.icon }}</span>
        <span class="nav-text">
          <strong>{{ tool.name }}</strong>
          <small>{{ tool.desc }}</small>
        </span>
      </button>
    </nav>

    <section class="content">
      <h2>{{ current.icon }} {{ current.name }}</h2>
      <p class="muted">{{ current.desc }}</p>
      <component :is="current.comp" />
    </section>
    </main>

    <footer class="footer">DevBox · 由 Vite + Vue 驱动，部署于 Cloudflare Pages</footer>
  </template>
</template>

<style scoped>
.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 24px;
  border-bottom: 1px solid var(--border);
  background: rgba(11, 14, 20, 0.8);
  backdrop-filter: blur(8px);
  position: sticky;
  top: 0;
  z-index: 10;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 18px;
  font-weight: 700;
}

.logo {
  font-size: 22px;
}

.about-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 14px 6px 6px;
  border-radius: 999px;
  font-size: 13px;
  background: var(--accent-soft);
  border-color: rgba(108, 140, 255, 0.4);
  color: var(--accent);
}

.about-btn:hover {
  border-color: var(--accent);
  box-shadow: 0 0 12px rgba(108, 140, 255, 0.35);
}

.mini-avatar {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 700;
  color: #0b0e14;
  background: linear-gradient(135deg, #6c8cff, #ff6ec7);
}

.layout {
  flex: 1;
  display: flex;
  gap: 24px;
  padding: 24px;
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
}

.sidebar {
  width: 240px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.nav-item {
  display: flex;
  gap: 10px;
  align-items: center;
  text-align: left;
  padding: 10px 12px;
  background: transparent;
  border: 1px solid transparent;
}

.nav-item:hover {
  background: var(--panel);
  border-color: transparent;
}

.nav-item.active {
  background: var(--panel);
  border-color: var(--border);
  box-shadow: inset 3px 0 0 var(--accent);
}

.nav-item .icon {
  font-size: 18px;
}

.nav-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.nav-text strong {
  font-size: 14px;
}

.nav-text small {
  font-size: 11px;
  color: var(--text-dim);
}

.content {
  flex: 1;
  min-width: 0;
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 20px 24px;
}

.content h2 {
  margin: 0 0 4px;
  font-size: 18px;
}

.content > .muted {
  margin: 0 0 18px;
  font-size: 13px;
}

.footer {
  text-align: center;
  padding: 14px;
  font-size: 12px;
  color: var(--text-dim);
  border-top: 1px solid var(--border);
}

@media (max-width: 760px) {
  .layout {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
    flex-direction: row;
    overflow-x: auto;
  }

  .nav-item {
    min-width: 160px;
    flex-shrink: 0;
  }
}
</style>
