<script setup>
import { ref } from 'vue'

const aboutOpen = ref(true)
const projectsOpen = ref(false)
const writingOpen = ref(false)
const nowOpen = ref(false)

const projects = [
  { title: 'Lumina', tag: '探索中', desc: '一个关于光影与空间的交互叙事实验。用代码编织看不见的风景。' },
  { title: 'EchoLog', tag: '原型', desc: '轻量级个人日志系统，记录日常的细碎回响。' },
  { title: 'Constellation', tag: '构思', desc: '将人际关系可视化为星图的社交实验，节点即故事。' },
]

const writings = [
  { date: '2026.06', title: '关于等待的几种形态', status: '草稿' },
  { date: '2026.05', title: '代码与诗：精确与模糊之间', status: '草稿' },
  { date: '2026.04', title: '数字花园的边界', status: '笔记' },
]

const nowItems = [
  '读《The Poetry of Programming》',
  '探索 WebGPU 的粒子系统',
  '重新设计个人工作流',
  '学做更好的咖啡',
]
</script>

<template>
  <div class="page">
    <nav class="nav">
      <div class="nav-inner">
        <span class="nav-brand">Janzen</span>
        <div class="nav-links">
          <a href="#" class="nav-link">About</a>
          <a href="#" class="nav-link">Projects</a>
          <a href="#" class="nav-link">Writing</a>
        </div>
      </div>
    </nav>

    <main class="main">
      <section class="hero">
        <div class="hero-avatar">
          <span class="avatar-letter">J</span>
        </div>
        <h1 class="hero-name">Janzen</h1>
        <p class="hero-subtitle">
          写代码，写诗，写没有用的东西。
          <span class="hero-underscore">_</span>
        </p>
        <div class="hero-status">
          <span class="status-dot"></span>
          <span>这座数字花园还在播种</span>
        </div>
      </section>

      <div class="divider"></div>

      <section class="section">
        <button class="section-toggle" @click="aboutOpen = !aboutOpen">
          <span class="toggle-arrow" :class="{ open: aboutOpen }">▶</span>
          <h2 class="section-title">关于</h2>
        </button>
        <div v-show="aboutOpen" class="section-content">
          <p class="prose">
            Janzen，一个在代码与文字之间游走的人。相信好的工具像诗一样简洁，好的诗像代码一样精确。
          </p>
          <p class="prose prose-muted">
            目前正在搭建这个地方 —— 会陆续放上一些项目、写作和思考。如果你逛到这里，欢迎。
          </p>
          <p class="prose prose-muted">
            大部分内容还在路上，不急。
          </p>
        </div>
      </section>

      <div class="divider"></div>

      <section class="section">
        <button class="section-toggle" @click="projectsOpen = !projectsOpen">
          <span class="toggle-arrow" :class="{ open: projectsOpen }">▶</span>
          <h2 class="section-title">项目</h2>
          <span class="section-badge">3</span>
        </button>
        <div v-show="projectsOpen" class="section-content">
          <div class="project-list">
            <div v-for="p in projects" :key="p.title" class="project-card">
              <div class="project-header">
                <h3 class="project-title">{{ p.title }}</h3>
                <span class="project-tag">{{ p.tag }}</span>
              </div>
              <p class="project-desc">{{ p.desc }}</p>
              <div class="project-footer">
                <span class="building-badge">
                  <span class="building-dot"></span>
                  内容整理中
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <div class="divider"></div>

      <section class="section">
        <button class="section-toggle" @click="writingOpen = !writingOpen">
          <span class="toggle-arrow" :class="{ open: writingOpen }">▶</span>
          <h2 class="section-title">写作</h2>
          <span class="section-badge">{{ writings.length }}</span>
        </button>
        <div v-show="writingOpen" class="section-content">
          <div class="writing-list">
            <div v-for="w in writings" :key="w.title" class="writing-item">
              <div class="writing-meta">
                <time class="writing-date">{{ w.date }}</time>
                <span class="writing-status">{{ w.status }}</span>
              </div>
              <h3 class="writing-title">{{ w.title }}</h3>
              <p class="writing-preview">
                这篇文章还没有写完。就像大部分好东西一样，它需要时间酝酿。
              </p>
            </div>
          </div>
        </div>
      </section>

      <div class="divider"></div>

      <section class="section">
        <button class="section-toggle" @click="nowOpen = !nowOpen">
          <span class="toggle-arrow" :class="{ open: nowOpen }">▶</span>
          <h2 class="section-title">此刻</h2>
        </button>
        <div v-show="nowOpen" class="section-content">
          <ul class="now-list">
            <li v-for="(item, i) in nowItems" :key="i" class="now-item">
              <span class="now-bullet">◈</span>
              <span>{{ item }}</span>
            </li>
          </ul>
        </div>
      </section>

      <div class="divider"></div>

      <footer class="footer">
        <p class="footer-text">
          ── 最后更新于 2026.07 · 缓慢建设中 ──
        </p>
        <p class="footer-sub">Claude × Notion · Vue 3</p>
      </footer>
    </main>
  </div>
</template>

<style>
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  font-size: 16px;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background-color: #faf8f5;
  color: #2d2d2d;
  line-height: 1.7;
  min-height: 100vh;
}

.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.main {
  width: 100%;
  max-width: 700px;
  padding: 0 28px 80px;
}

/* Nav */
.nav {
  width: 100%;
  border-bottom: 1px solid #eeeae4;
  position: sticky;
  top: 0;
  background-color: rgba(250, 248, 245, 0.92);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  z-index: 100;
}

.nav-inner {
  max-width: 700px;
  margin: 0 auto;
  padding: 14px 28px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav-brand {
  font-weight: 600;
  font-size: 0.95rem;
  letter-spacing: -0.01em;
  color: #3d3d3d;
}

.nav-links {
  display: flex;
  gap: 24px;
}

.nav-link {
  text-decoration: none;
  color: #8b857e;
  font-size: 0.875rem;
  font-weight: 500;
  transition: color 0.2s;
}

.nav-link:hover {
  color: #3d3d3d;
}

/* Hero */
.hero {
  padding: 80px 0 48px;
  text-align: center;
}

.hero-avatar {
  width: 64px;
  height: 64px;
  border-radius: 16px;
  background: linear-gradient(135deg, #d4a853, #b8860b);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
  box-shadow: 0 4px 16px rgba(180, 130, 30, 0.18);
}

.avatar-letter {
  color: #fff;
  font-size: 1.6rem;
  font-weight: 700;
  font-family: 'JetBrains Mono', monospace;
}

.hero-name {
  font-size: 2.4rem;
  font-weight: 700;
  letter-spacing: -0.03em;
  color: #1f1f1f;
  margin-bottom: 12px;
}

.hero-subtitle {
  font-size: 1.05rem;
  color: #6b6560;
  font-weight: 400;
  margin-bottom: 20px;
}

.hero-underscore {
  animation: blink 1s step-end infinite;
  color: #c4841d;
  font-weight: 500;
}

@keyframes blink {
  50% { opacity: 0; }
}

.hero-status {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.8rem;
  color: #8b857e;
  background: #f0ece6;
  padding: 6px 14px;
  border-radius: 20px;
}

.status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #c4841d;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.35; }
}

/* Divider */
.divider {
  height: 1px;
  background: #eeeae4;
  margin: 0;
}

/* Section */
.section {
  padding: 20px 0;
}

.section-toggle {
  display: flex;
  align-items: center;
  gap: 8px;
  width: 100%;
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px 0;
  color: inherit;
  font-family: inherit;
  text-align: left;
  transition: opacity 0.2s;
}

.section-toggle:hover {
  opacity: 0.7;
}

.toggle-arrow {
  font-size: 0.6rem;
  color: #b0aaa4;
  transition: transform 0.2s ease;
  flex-shrink: 0;
}

.toggle-arrow.open {
  transform: rotate(90deg);
}

.section-title {
  font-size: 1rem;
  font-weight: 600;
  color: #3d3d3d;
  letter-spacing: -0.01em;
}

.section-badge {
  font-size: 0.7rem;
  color: #8b857e;
  background: #f0ece6;
  padding: 1px 8px;
  border-radius: 10px;
  font-weight: 500;
  margin-left: auto;
}

.section-content {
  padding: 12px 0 8px 20px;
}

/* Prose */
.prose {
  font-size: 0.95rem;
  line-height: 1.8;
  color: #4a4a4a;
  margin-bottom: 10px;
}

.prose-muted {
  color: #8b857e;
  font-size: 0.9rem;
}

/* Projects */
.project-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.project-card {
  background: #ffffff;
  border: 1px solid #eeeae4;
  border-radius: 10px;
  padding: 18px 20px;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.project-card:hover {
  border-color: #ddd6cc;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
}

.project-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 8px;
}

.project-title {
  font-size: 1rem;
  font-weight: 600;
  color: #2d2d2d;
}

.project-tag {
  font-size: 0.7rem;
  color: #c4841d;
  background: #fcf6ec;
  padding: 2px 8px;
  border-radius: 6px;
  font-weight: 500;
}

.project-desc {
  font-size: 0.88rem;
  color: #6b6560;
  line-height: 1.6;
  margin-bottom: 10px;
}

.project-footer {
  display: flex;
  align-items: center;
}

.building-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 0.75rem;
  color: #b0aaa4;
}

.building-dot {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #ccc6be;
}

/* Writing */
.writing-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.writing-item {
  padding: 4px 0;
}

.writing-item:hover .writing-title {
  color: #c4841d;
}

.writing-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 4px;
}

.writing-date {
  font-size: 0.78rem;
  color: #b0aaa4;
  font-family: 'JetBrains Mono', monospace;
}

.writing-status {
  font-size: 0.68rem;
  color: #8b857e;
  background: #f0ece6;
  padding: 1px 7px;
  border-radius: 6px;
  font-weight: 500;
}

.writing-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: #3d3d3d;
  margin-bottom: 4px;
  transition: color 0.2s;
}

.writing-preview {
  font-size: 0.84rem;
  color: #8b857e;
  line-height: 1.5;
}

/* Now */
.now-list {
  list-style: none;
  padding: 0;
}

.now-item {
  display: flex;
  align-items: baseline;
  gap: 10px;
  padding: 6px 0;
  font-size: 0.92rem;
  color: #4a4a4a;
}

.now-bullet {
  color: #c4841d;
  font-size: 0.6rem;
  flex-shrink: 0;
}

/* Footer */
.footer {
  padding: 40px 0 20px;
  text-align: center;
}

.footer-text {
  font-size: 0.82rem;
  color: #b0aaa4;
  margin-bottom: 6px;
}

.footer-sub {
  font-size: 0.75rem;
  color: #ccc6be;
  font-family: 'JetBrains Mono', monospace;
}

/* Responsive */
@media (max-width: 500px) {
  .hero-name { font-size: 1.8rem; }
  .hero { padding: 60px 0 36px; }
  .main { padding: 0 20px 60px; }
  .nav-inner { padding: 12px 20px; }
  .nav-links { gap: 16px; }
}
</style>
