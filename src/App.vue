<script setup>
import { onMounted, ref } from 'vue'
import SiteNav from './components/SiteNav.vue'
import ResourceCard from './components/ResourceCard.vue'
import PracticeLog from './components/PracticeLog.vue'
import TabBar from './components/TabBar.vue'
import TrickSection from './components/TrickSection.vue'
import AskForm from './components/AskForm.vue'
import AskMagic from './components/AskMagic.vue'
import DriveIsland from './components/DriveIsland.vue'
import { initCardTrick21, initNumberTrick, initBirthdayTrick } from './tricks.js'

const links = [
  { href: '#world', text: '魔法世界' },
  { href: '#math-island', text: '3D 駕駛探索' },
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
  { id: 'switch', name: '換牌' }, { id: 'fan', name: '展牌' },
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
        <a class="hero-cta" href="#math-island">發動引擎，開始探索</a>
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
      <h2>一座魔法島，兩種探索方式</h2>
      <div class="world-cards">
        <a class="world-card" href="#table"><span class="world-icon">♠</span><span><strong>魔術練習島</strong><small>玩牌卡、猜數字，發現表演背後的巧思。</small></span><b>→</b></a>
        <a class="world-card math-card" href="#math-island"><span class="world-icon">🚙</span><span><strong>二次方程式駕駛之旅</strong><small>開車穿越海上道路，親自抵達五座知識島嶼。</small></span><b>→</b></a>
      </div>
    </section>

    <section class="math-section" id="math-island">
      <div class="section-heading"><div><span class="section-kicker">THE QUADRATIC ISLAND · REAL-TIME 3D</span><h2>開車探索二次方程式群島</h2><p>選擇目的島，握好方向盤，沿著海上道路親自開過去。</p></div><span class="island-badge">✦ 5 座知識島</span></div>
      <DriveIsland />
      <div class="design-notes"><article><b>場景設定</b><p>夜色海域中的群島與連接道路，駕駛車輛往返各座學習島。</p></article><article><b>3D 視覺</b><p>即時透視鏡頭、立體低多邊形地形、車輛、樹木、路燈與海面。</p></article><article><b>駕駛互動</b><p>使用 WASD／方向鍵或手機觸控按鈕加速、倒車、轉向並抵達目標。</p></article><article><b>學習動線</b><p>由方程式基本型出發，依序認識解、配方法、判別式與應用題。</p></article></div>
    </section>

    <section class="table" id="table" aria-labelledby="table-heading"><div class="table-side"><span class="section-kicker">MAGIC PRACTICE</span><h2 id="table-heading">魔術練習桌</h2><p class="lead">挑選一個互動魔術，跟著提示試試你的觀察力。</p><TabBar v-model="active" :tabs="tricks" /></div><div class="table-main"><TrickSection v-for="t in tricks" v-show="active === t.id" :key="t.id" :id="t.id" :prefix="t.prefix" :title="t.title" :lead="t.lead" /></div></section>
    <section class="practice" id="practice"><span class="section-kicker">KEEP DISCOVERING</span><h2>繼續探索與練習</h2><div class="practice-grid"><div class="resources"><ResourceCard v-for="r in resources" :key="r.id" :title="r.title" :text="r.text" :href="r.href" :link-text="r.linkText" /></div><PracticeLog :moves="moves" /></div></section>
    <section class="ask"><div><span class="section-kicker">ASK THE MAGICIAN</span><h2>有問題嗎？</h2><p class="lead">把想法寄給我們，或向魔法小幫手提問。</p></div><div class="ask-tools"><AskForm /><AskMagic /></div></section>
  </main>
  <footer class="sitefooter"><div class="footer-inner">魔法島 · 在遊戲與好奇心之間，找到學習的樂趣。</div></footer>
</template>

