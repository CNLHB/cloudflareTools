<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import * as THREE from 'three'

const canvasRef = ref(null)

const skills = ['Vue 3', 'Vite', 'JavaScript', 'Three.js', 'Node.js', 'CSS', 'Git', 'Cloudflare']
const links = [
  { label: 'GitHub', href: 'https://github.com' },
  { label: 'Blog', href: 'https://example.com' },
  { label: 'Email', href: 'mailto:me@example.com' },
]

let renderer, scene, camera, frame
let starField, core, wireframe, ring
const mouse = { x: 0, y: 0 }
const target = { x: 0, y: 0 }

function init() {
  const canvas = canvasRef.value
  renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))

  scene = new THREE.Scene()
  scene.fog = new THREE.FogExp2(0x0b0e14, 0.035)

  camera = new THREE.PerspectiveCamera(60, 1, 0.1, 100)
  camera.position.set(0, 0, 9)

  scene.add(new THREE.AmbientLight(0x404060, 2))
  const p1 = new THREE.PointLight(0x6c8cff, 60, 30)
  p1.position.set(5, 3, 5)
  const p2 = new THREE.PointLight(0xff6ec7, 40, 30)
  p2.position.set(-5, -2, 4)
  scene.add(p1, p2)

  // 中心多面体 + 线框
  core = new THREE.Mesh(
    new THREE.IcosahedronGeometry(1.6, 0),
    new THREE.MeshStandardMaterial({
      color: 0x11151f,
      metalness: 0.7,
      roughness: 0.25,
      emissive: 0x1a2440,
      flatShading: true,
    })
  )
  wireframe = new THREE.LineSegments(
    new THREE.EdgesGeometry(new THREE.IcosahedronGeometry(1.9, 1)),
    new THREE.LineBasicMaterial({ color: 0x6c8cff, transparent: true, opacity: 0.35 })
  )
  scene.add(core, wireframe)

  // 环绕粒子环
  const ringCount = 400
  const ringGeo = new THREE.BufferGeometry()
  const ringPos = new Float32Array(ringCount * 3)
  for (let i = 0; i < ringCount; i++) {
    const a = Math.random() * Math.PI * 2
    const r = 3.2 + Math.random() * 0.6
    ringPos[i * 3] = Math.cos(a) * r
    ringPos[i * 3 + 1] = (Math.random() - 0.5) * 0.3
    ringPos[i * 3 + 2] = Math.sin(a) * r
  }
  ringGeo.setAttribute('position', new THREE.BufferAttribute(ringPos, 3))
  ring = new THREE.Points(
    ringGeo,
    new THREE.PointsMaterial({ color: 0xff6ec7, size: 0.04, transparent: true, opacity: 0.8 })
  )
  ring.rotation.x = 0.4
  scene.add(ring)

  // 星空背景
  const starCount = 1500
  const starGeo = new THREE.BufferGeometry()
  const starPos = new Float32Array(starCount * 3)
  const colors = new Float32Array(starCount * 3)
  const palette = [new THREE.Color(0x6c8cff), new THREE.Color(0xff6ec7), new THREE.Color(0xffffff)]
  for (let i = 0; i < starCount; i++) {
    const r = 15 + Math.random() * 25
    const theta = Math.random() * Math.PI * 2
    const phi = Math.acos(2 * Math.random() - 1)
    starPos[i * 3] = r * Math.sin(phi) * Math.cos(theta)
    starPos[i * 3 + 1] = r * Math.sin(phi) * Math.sin(theta)
    starPos[i * 3 + 2] = r * Math.cos(phi)
    const c = palette[Math.floor(Math.random() * palette.length)]
    colors[i * 3] = c.r
    colors[i * 3 + 1] = c.g
    colors[i * 3 + 2] = c.b
  }
  starGeo.setAttribute('position', new THREE.BufferAttribute(starPos, 3))
  starGeo.setAttribute('color', new THREE.BufferAttribute(colors, 3))
  starField = new THREE.Points(
    starGeo,
    new THREE.PointsMaterial({
      size: 0.08,
      vertexColors: true,
      transparent: true,
      opacity: 0.9,
      blending: THREE.AdditiveBlending,
      depthWrite: false,
    })
  )
  scene.add(starField)

  window.addEventListener('resize', resize)
  window.addEventListener('mousemove', onMouseMove)
  resize()
  animate()
}

function resize() {
  const w = window.innerWidth
  const h = window.innerHeight
  renderer.setSize(w, h, false)
  camera.aspect = w / h
  camera.updateProjectionMatrix()
}

function onMouseMove(e) {
  target.x = (e.clientX / window.innerWidth - 0.5) * 2
  target.y = (e.clientY / window.innerHeight - 0.5) * 2
}

function animate() {
  frame = requestAnimationFrame(animate)
  const t = performance.now() * 0.001

  core.rotation.x = t * 0.25
  core.rotation.y = t * 0.35
  wireframe.rotation.x = -t * 0.15
  wireframe.rotation.y = -t * 0.2
  ring.rotation.z = t * 0.3
  starField.rotation.y = t * 0.02

  const s = 1 + Math.sin(t * 2) * 0.04
  core.scale.setScalar(s)

  // 鼠标视差缓动
  mouse.x += (target.x - mouse.x) * 0.05
  mouse.y += (target.y - mouse.y) * 0.05
  camera.position.x = mouse.x * 1.5
  camera.position.y = -mouse.y * 1.2
  camera.lookAt(0, 0, 0)

  renderer.render(scene, camera)
}

onMounted(init)

onBeforeUnmount(() => {
  cancelAnimationFrame(frame)
  window.removeEventListener('resize', resize)
  window.removeEventListener('mousemove', onMouseMove)
  scene.traverse((obj) => {
    if (obj.geometry) obj.geometry.dispose()
    if (obj.material) obj.material.dispose()
  })
  renderer.dispose()
})
</script>

<template>
  <div class="about">
    <canvas ref="canvasRef"></canvas>

    <button class="back" @click="$emit('back')">← 返回工具箱</button>

    <div class="card">
      <div class="avatar">D</div>
      <h1>DevBox Creator</h1>
      <p class="title">前端开发工程师 · 开源爱好者</p>
      <p class="bio">
        热爱用代码构建有趣的产品，专注于 Web 前端与可视化交互。
        这个工具箱使用 Vue 3 + Vite 构建，部署在 Cloudflare Pages 上，
        欢迎 Fork 定制属于你自己的工具站。
      </p>

      <div class="skills">
        <span v-for="s in skills" :key="s" class="skill">{{ s }}</span>
      </div>

      <div class="links">
        <a v-for="l in links" :key="l.label" :href="l.href" target="_blank" rel="noopener">
          {{ l.label }}
        </a>
      </div>
    </div>

    <p class="tip">移动鼠标试试视差效果 ✨</p>
  </div>
</template>

<style scoped>
.about {
  position: fixed;
  inset: 0;
  overflow: hidden;
  background: var(--bg);
}

canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.back {
  position: absolute;
  top: 20px;
  left: 20px;
  z-index: 2;
  background: rgba(22, 27, 39, 0.7);
  backdrop-filter: blur(8px);
}

.card {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 1;
  width: min(480px, calc(100vw - 48px));
  text-align: center;
  padding: 36px 32px;
  border-radius: 20px;
  background: rgba(17, 21, 31, 0.6);
  border: 1px solid rgba(108, 140, 255, 0.25);
  backdrop-filter: blur(14px);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.45);
  animation: floatIn 0.8s ease both;
}

@keyframes floatIn {
  from {
    opacity: 0;
    transform: translate(-50%, -42%);
  }
  to {
    opacity: 1;
    transform: translate(-50%, -50%);
  }
}

.avatar {
  width: 84px;
  height: 84px;
  margin: 0 auto 14px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 38px;
  font-weight: 700;
  color: #0b0e14;
  background: linear-gradient(135deg, #6c8cff, #ff6ec7);
  box-shadow: 0 0 30px rgba(108, 140, 255, 0.5);
}

h1 {
  margin: 0;
  font-size: 26px;
  background: linear-gradient(90deg, #6c8cff, #ff6ec7);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.title {
  margin: 6px 0 14px;
  color: var(--accent);
  font-size: 14px;
}

.bio {
  margin: 0 0 18px;
  font-size: 14px;
  line-height: 1.8;
  color: var(--text-dim);
}

.skills {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
  margin-bottom: 20px;
}

.skill {
  font-size: 12px;
  padding: 4px 12px;
  border-radius: 999px;
  border: 1px solid rgba(108, 140, 255, 0.35);
  color: var(--accent);
  background: var(--accent-soft);
}

.links {
  display: flex;
  justify-content: center;
  gap: 12px;
}

.links a {
  font-size: 13px;
  color: var(--text);
  text-decoration: none;
  padding: 7px 18px;
  border-radius: 8px;
  border: 1px solid var(--border);
  background: rgba(29, 36, 51, 0.6);
  transition: all 0.15s;
}

.links a:hover {
  border-color: var(--accent);
  color: var(--accent);
}

.tip {
  position: absolute;
  bottom: 22px;
  width: 100%;
  text-align: center;
  font-size: 12px;
  color: var(--text-dim);
  z-index: 1;
}
</style>
