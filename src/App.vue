<script setup>
import { ref, onMounted } from 'vue'
import SiteNav from './components/SiteNav.vue'
import ResourceCard from './components/ResourceCard.vue'
import PracticeLog from './components/PracticeLog.vue'
import TabBar from './components/TabBar.vue'
import TrickSection from './components/TrickSection.vue'
import AskForm from './components/AskForm.vue'
import AskMagic from './components/AskMagic.vue'
import { initCardTrick21, initNumberTrick, initBirthdayTrick } from './tricks.js'

const links = [
  { href: '#world', text: '魔法世界' },
  { href: '#math-island', text: '數學探索島' },
  { href: '#table', text: '互動魔術' },
  { href: '#practice', text: '練習紀錄' },
]
const active = ref('trick')
const tricks = [
  { id: 'trick', prefix: 'trick', name: '21 張牌', tag: '心電感應', title: '21 張牌：心電感應猜牌', lead: '在心裡選一張牌，跟著三輪提示找出它。' },
  { id: 'number', prefix: 'num', name: '猜數字', tag: '1 到 63', title: '二進位讀心術', lead: '想一個 1 到 63 的數字，看看二進位如何幫魔法師讀心。' },
  { id: 'birthday', prefix: 'bd', name: '猜生日', tag: '月份與日期', title: '生日讀心術', lead: '回答卡片上的問題，讓數字揭開你的生日。' },
]
const moves = [
  { id: 'shuffle', name: '洗牌' }, { id: 'cut', name: '切牌' },
  { id: 'switch', name: '假切' }, { id: 'fan', name: '展牌' },
]
const resources = [{ id: 1, title: '魔術練習靈感', text: '從簡單的牌卡技巧開始，練習節奏、觀察與表演。', href: 'https://www.youtube.com/@magicchani', linkText: '前往 @magicchani' }]

onMounted(() => {
  initCardTrick21()
  initNumberTrick()
  initBirthdayTrick()
})
</script>

<template>
  <SiteNav brand="魔法島｜探索與練習" :links="links" />
  <header class="hero combined-hero" id="top">
    <div class="hero-inner">
      <div class="hero-text">
        <span class="eyebrow-mark" aria-hidden="true">✦</span>
        <p class="world-kicker">MAGIC ISLAND · LEARN BY EXPLORING</p>
        <h1>歡迎來到魔法島</h1>
        <p class="subtitle">讓好奇心帶路，從魔術走進數學的奇幻世界。</p>
        <div class="divider"></div>
        <a class="hero-cta" href="#math-island">登上數學探索島</a>
      </div>
      <figure class="stagebox hero-art" aria-label="魔法島與拋物線圖案">
        <div class="hero-orbit">✦</div><div class="hero-island"><span>ƒ(x)</span></div>
        <svg viewBox="0 0 600 260" role="img" aria-label="一道拋物線穿過星空"><path d="M55 210 Q300 -110 545 210" fill="none" stroke="#efc977" stroke-width="4"/><path d="M55 210 H545 M300 25 V235" stroke="#ffffff" stroke-opacity=".35" stroke-dasharray="5 8"/></svg>
        <figcaption class="caption">每個公式，都是一場等待揭曉的魔法。</figcaption>
      </figure>
    </div>
  </header>

  <main class="stage combined-stage" id="world">
    <section class="world-intro">
      <span class="section-kicker">ONE WORLD · TWO WAYS TO PLAY</span>
      <h2>一座島，兩種探索</h2>
      <div class="world-cards">
        <a class="world-card" href="#table"><span class="world-icon">♠</span><span><strong>魔術練習島</strong><small>玩牌卡、猜數字，發現表演背後的巧思。</small></span><b>→</b></a>
        <a class="world-card math-card" href="#math-island"><span class="world-icon">∿</span><span><strong>二次方程式島</strong><small>沿著海上步道，逐站解開拋物線謎題。</small></span><b>→</b></a>
      </div>
    </section>

    <section class="math-section" id="math-island">
      <div class="section-heading"><div><span class="section-kicker">THE QUADRATIC ISLAND</span><h2>二次方程式探索島</h2><p>走訪五個學習站點，從方程式出發，最後用圖形解開謎題。</p></div><span class="island-badge">✦ 5 個站點</span></div>
      <div class="map-toolbar"><span><i></i> 風格化低多邊形海島 · 夜航模式</span><div class="map-controls"><button type="button" @click="$refs.map?.zoomOut()" aria-label="縮小地圖">−</button><button type="button" @click="$refs.map?.zoomIn()" aria-label="放大地圖">＋</button><button type="button" @click="$refs.map?.rotate()">⟳ 旋轉</button></div></div>
      <div ref="map" class="island-scene">
        <div class="stars-layer" aria-hidden="true"><i v-for="n in 25" :key="n" :style="{ left: `${(n * 37) % 100}%`, top: `${(n * 53) % 70}%`, animationDelay: `${n % 4}s` }"></i></div>
        <div class="moon"></div><div class="sea-grid"></div>
        <svg class="route-line" viewBox="0 0 1000 560" preserveAspectRatio="none" aria-hidden="true"><path d="M155 405 C240 350 270 250 385 285 S525 380 600 270 S730 175 840 205" fill="none" stroke="#ffe29a" stroke-width="4" stroke-dasharray="9 11"/></svg>
        <div class="island island-one"><div class="island-top"></div><span class="tree tree-a">♣</span><span class="tree tree-b">♣</span><div class="station station-one">x²</div></div>
        <div class="island island-two"><div class="island-top"></div><span class="tree tree-c">♣</span><span class="tree tree-d">♣</span><div class="station station-two">±</div></div>
        <div class="island island-three"><div class="island-top"></div><span class="tree tree-e">♣</span><span class="tree tree-f">♣</span><div class="station station-three">∿</div></div>
        <button v-for="spot in spots" :key="spot.id" class="map-pin" :class="`pin-${spot.id}`" type="button" :aria-label="`開啟第${spot.id}站：${spot.title}`" @click="selectedSpot = spot"><span>{{ String(spot.id).padStart(2,'0') }}</span><b>{{ spot.title }}</b></button>
        <div class="map-caption"><strong>✦ 探索路線</strong><span>起點 → 方程式 → 解的祕密 → 配方法 → 判別式 → 應用挑戰</span></div>
        <div v-if="selectedSpot" class="spot-detail"><button type="button" aria-label="關閉站點資訊" @click="selectedSpot = null">×</button><small>第 {{ selectedSpot.id }} 站 · {{ selectedSpot.unit }}</small><strong>{{ selectedSpot.title }}</strong><p>{{ selectedSpot.description }}</p></div>
      </div>
      <div class="map-legend"><span><i class="legend-pin"></i> 點選地圖標記查看站點</span><span>滾輪縮放 · 拖曳旋轉</span></div>
      <div class="lesson-strip"><span v-for="spot in spots" :key="spot.id"><b>{{ String(spot.id).padStart(2,'0') }}</b>{{ spot.title }}</span></div>
      <div class="design-notes"><article><b>場景設定</b><p>以海域中的群島呈現探索旅程，讓每個單元成為可抵達的學習站。</p></article><article><b>視覺風格</b><p>採用低多邊形島嶼、柔和星光與發光路徑，呼應魔法島的奇幻氛圍。</p></article><article><b>互動方式</b><p>可縮放、旋轉地圖並點選站點；路徑與站點提示引導學習順序。</p></article><article><b>內容動線</b><p>由方程式基本型出發，接著認識解、配方法與判別式，最後完成應用題。</p></article></div>
    </section>

    <section class="table" id="table" aria-labelledby="table-heading"><div class="table-side"><span class="section-kicker">MAGIC PRACTICE</span><h2 id="table-heading">魔術練習桌</h2><p class="lead">挑選一個互動魔術，跟著提示試試你的觀察力。</p><TabBar v-model="active" :tabs="tricks" /></div><div class="table-main"><TrickSection v-for="t in tricks" v-show="active === t.id" :key="t.id" :id="t.id" :prefix="t.prefix" :title="t.title" :lead="t.lead" /></div></section>
    <section class="practice" id="practice"><span class="section-kicker">KEEP DISCOVERING</span><h2>繼續探索與練習</h2><div class="practice-grid"><div class="resources"><ResourceCard v-for="r in resources" :key="r.id" :title="r.title" :text="r.text" :href="r.href" :link-text="r.linkText" /></div><PracticeLog :moves="moves" /></div></section>
    <section class="ask"><div><span class="section-kicker">ASK THE MAGICIAN</span><h2>有問題嗎？</h2><p class="lead">把想法寄給我們，或向魔法小幫手提問。</p></div><div class="ask-tools"><AskForm /><AskMagic /></div></section>
  </main>
  <footer class="sitefooter"><div class="footer-inner">魔法島 · 在遊戲與好奇心之間，找到學習的樂趣。</div></footer>
</template>

<script>
export default {
  data() {
    return {
      zoom: 1, rotation: 0, dragStart: null,
      selectedSpot: null,
      spots: [
        { id: 1, title: '方程式啟航碼頭', unit: '基本概念', description: '認識 ax² + bx + c = 0 的形式，找出 a、b、c 與未知數。' },
        { id: 2, title: '解的祕密塔', unit: '根與解', description: '理解方程式的解代表什麼，並練習用代入檢查答案。' },
        { id: 3, title: '配方法工坊', unit: '配方法', description: '把式子整理成完全平方，逐步推導出方程式的解。' },
        { id: 4, title: '判別式神殿', unit: '判別式', description: '運用 b² − 4ac 判斷方程式有兩個、 一個或沒有實數解。' },
        { id: 5, title: '幾何冒險林', unit: '應用問題', description: '把生活情境化成二次方程式，完成最後的島嶼挑戰。' },
      ],
    }
  },
  methods: {
    zoomIn() { this.zoom = Math.min(1.35, this.zoom + 0.1); this.$refs.map.style.setProperty('--map-zoom', this.zoom) },
    zoomOut() { this.zoom = Math.max(0.8, this.zoom - 0.1); this.$refs.map.style.setProperty('--map-zoom', this.zoom) },
    rotate() { this.rotation += 8; this.$refs.map.style.setProperty('--map-rotation', `${this.rotation}deg`) },
  },
}
</script>

