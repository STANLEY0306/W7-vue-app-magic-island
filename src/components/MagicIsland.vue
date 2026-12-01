<script setup>
import { ref } from 'vue'

const emit = defineEmits(['pick'])

// 島上的標記 = 三個魔術，id 對應 App.vue 裡 tricks 的 id
const spots = [
  { id: 'trick', pos: 'a', label: '心電感應猜牌' },
  { id: 'number', pos: 'b', label: '心靈猜數字' },
  { id: 'birthday', pos: 'c', label: '猜你的生日' },
]
const options = ref([
  { id: 'trail', label: '魔法軌跡', on: true },
  { id: 'stars', label: '滿天星光', on: true },
  { id: 'spot', label: '舞台聚光', on: false },
])
const tags = [
  { label: '魔術', value: '3 個' },
  { label: '最短一場', value: '1 分鐘' },
  { label: '道具', value: '一副牌' },
]
// 固定位置的星星（避免每次重新整理跳動）
const stars = Array.from({ length: 28 }, (_, i) => ({
  id: i,
  x: (i * 37) % 100,
  y: (i * 53) % 60,
  d: (i % 7) * 0.4,
  s: 2 + (i % 3),
}))
const toggle = (o) => { o.on = !o.on }
</script>

<template>
  <div class="island-map" :class="{ spot: options[2].on }">
    <div v-if="options[1].on" class="stars" aria-hidden="true">
      <i v-for="s in stars" :key="s.id" :style="{ left: s.x + '%', top: s.y + '%', width: s.s + 'px', height: s.s + 'px', animationDelay: s.d + 's' }"></i>
    </div>
    <div class="sea"></div>
    <div class="isle"></div>
    <div class="trail" :class="{ glow: options[0].on }"></div>

    <button v-for="s in spots" :key="s.id" type="button" class="spot-pin" :class="s.pos" :data-label="s.label" :aria-label="'前往' + s.label" @click="emit('pick', s.id)"></button>

    <section class="panel">
      <h3>魔術島</h3>
      <p>點島上的光點，直接去玩那個魔術</p>
      <button v-for="o in options" :key="o.id" type="button" :class="{ on: o.on }" @click="toggle(o)">
        {{ o.on ? '－' : '＋' }} {{ o.label }}
      </button>
    </section>

    <section class="tags">
      <div v-for="t in tags" :key="t.label" class="tag">{{ t.label }}<strong>{{ t.value }}</strong></div>
    </section>
  </div>
</template>

<style scoped>
.island-map {
  position: relative; width: 100%; height: 560px; overflow: hidden; border-radius: 14px;
  perspective: 900px; color: #F6EDE0; line-height: 1.5;
  background:
    radial-gradient(circle at 72% 35%, rgba(230, 195, 116, .22), transparent 20%),
    linear-gradient(145deg, #1d0d12 0%, #3d1820 55%, #5E1F27 100%);
  transition: filter .4s;
}
.island-map.spot { filter: brightness(1.25) saturate(1.1); }

.stars i { position: absolute; border-radius: 50%; background: #E6C374; box-shadow: 0 0 8px #E6C374; animation: twinkle 3s ease-in-out infinite; }
@keyframes twinkle { 0%, 100% { opacity: .2; } 50% { opacity: 1; } }

.sea {
  position: absolute; left: -15%; bottom: -38%; width: 130%; height: 120%;
  transform: rotateX(58deg); transform-origin: center bottom; border-radius: 50%;
  background:
    linear-gradient(35deg, transparent 49.5%, rgba(230, 195, 116, .18) 50%, transparent 50.5%),
    linear-gradient(125deg, transparent 49.5%, rgba(230, 195, 116, .12) 50%, transparent 50.5%);
  background-size: 80px 80px;
  border: 1px solid rgba(230, 195, 116, .25);
  box-shadow: inset 0 0 100px rgba(199, 154, 61, .12);
}
.isle {
  position: absolute; left: 31%; top: 24%; width: 38%; height: 46%;
  transform: rotateX(58deg) rotateZ(-8deg);
  border: 2px solid #C79A3D; border-radius: 42% 58% 55% 45%;
  background: repeating-linear-gradient(30deg, rgba(230, 195, 116, .12) 0 2px, transparent 2px 12px), #4a151c;
  box-shadow: 0 0 40px rgba(230, 195, 116, .25);
}
.trail {
  position: absolute; left: 38%; top: 29%; width: 28%; height: 38%;
  border: 3px dashed #E6C374; border-left: 0; border-bottom: 0; border-radius: 50%;
  transform: rotate(-18deg); z-index: 2; opacity: .35; transition: opacity .3s;
}
.trail.glow { opacity: 1; filter: drop-shadow(0 0 6px #E6C374); }

.spot-pin {
  position: absolute; width: 22px; height: 22px; padding: 0; z-index: 3; cursor: pointer;
  border: 4px solid #F6EDE0; border-radius: 50%; background: #C79A3D; box-shadow: 0 0 16px #E6C374;
  animation: pulse 2.4s ease-in-out infinite;
}
.spot-pin:hover { background: #E6C374; transform: scale(1.2); }
.spot-pin::after {
  content: attr(data-label);
  position: absolute; left: 28px; top: -8px; width: max-content; padding: 6px 9px;
  border: 1px solid rgba(230, 195, 116, .4); border-radius: 6px;
  background: rgba(29, 13, 18, .88); font-size: 13px; color: #F6EDE0;
}
@keyframes pulse { 0%, 100% { box-shadow: 0 0 10px #E6C374; } 50% { box-shadow: 0 0 24px #E6C374; } }
.a { left: 39%; top: 38%; }
.b { left: 60%; top: 32%; }
.c { left: 57%; top: 58%; }

.panel {
  position: absolute; z-index: 10; top: 20px; left: 20px; width: 240px; padding: 16px;
  border: 1px solid rgba(230, 195, 116, .3); border-radius: 14px;
  background: rgba(29, 13, 18, .82); backdrop-filter: blur(12px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, .3);
}
.panel h3 { margin: 0 0 6px; font-size: 18px; color: #E6C374; font-family: 'Noto Serif TC', serif; }
.panel p { margin: 0 0 12px; color: rgba(246, 237, 224, .75); font-size: 13px; }
.panel button {
  display: block; width: 100%; margin-top: 8px; padding: 10px 12px;
  border: 1px solid rgba(230, 195, 116, .3); border-radius: 8px;
  background: rgba(199, 154, 61, .12); color: #F6EDE0; text-align: left; cursor: pointer; font: inherit; font-size: 14px;
}
.panel button:hover, .panel button.on { background: rgba(230, 195, 116, .28); }

.tags { position: absolute; right: 20px; bottom: 20px; z-index: 10; display: flex; gap: 10px; }
.tag {
  width: 130px; padding: 12px; font-size: 12px;
  border: 1px solid rgba(230, 195, 116, .3); border-radius: 10px;
  background: rgba(29, 13, 18, .82); backdrop-filter: blur(10px);
}
.tag strong { display: block; margin-top: 4px; font-size: 20px; color: #E6C374; font-weight: 700; }

@media (max-width: 720px) {
  .island-map { height: 620px; }
  .panel { width: calc(100% - 40px); }
  .tags { left: 20px; right: 20px; justify-content: space-between; }
  .tag { width: auto; flex: 1; }
}
</style>
