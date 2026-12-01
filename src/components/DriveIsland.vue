<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const emit = defineEmits(['navigate'])
const host = ref(null)
const nearest = ref(null)
const target = ref(0)
const speed = ref(0)
const focused = ref(false)
const lessons = [
  { title: '魔術起手式島', unit: '01 · 魔術入門', text: '從一個簡單效果開始，認識觀眾看到的奇蹟、表演方法與練習節奏。', action: 'trick', actionLabel: '前往第一個互動魔術', color: '#4381ce', xy: [-13, 8] },
  { title: '讀心預言島', unit: '02 · 互動魔術', text: '試玩 21 張牌讀心術，想好一張牌，看看魔術師如何一步步揭曉答案。', action: 'trick', actionLabel: '前往 21 張牌魔術', color: '#42a28d', xy: [-7, 2] },
  { title: '控牌練習島', unit: '03 · 紙牌手法', text: '練習洗牌、切牌與展牌，記錄每次練習，讓手法和表演節奏更穩定。', action: 'practice', actionLabel: '前往手法練習紀錄', color: '#d79750', xy: [0, -5] },
  { title: '錯引祕密劇院', unit: '04 · 舞台技巧', text: '走上小舞台，練習節奏、觀眾視線與注意力引導，讓效果更有驚喜感。', action: 'ask', actionLabel: '向魔術老師請教舞台技巧', color: '#8c69bf', xy: [7, -1] },
  { title: '壓軸奇蹟島', unit: '05 · 演出挑戰', text: '把效果、手法與表演串起來，完成一段屬於自己的魔術小演出。', action: 'birthday', actionLabel: '挑戰生日讀心術', color: '#cb6e66', xy: [14, -9] },
]
const keys = { forward: false, reverse: false, left: false, right: false }
let THREE, renderer, scene, camera, car, frame, previousTime = 0, yaw = 0, velocity = 0, driveEnabled = true, wheels = []
const clamp = (v, min, max) => Math.max(min, Math.min(max, v))

function controlFor(key) {
  return ({ w: 'forward', arrowup: 'forward', s: 'reverse', arrowdown: 'reverse', a: 'left', arrowleft: 'left', d: 'right', arrowright: 'right' })[key]
}
function keyDown(event) {
  const control = controlFor(event.key.toLowerCase())
  if (!control || !driveEnabled) return
  keys[control] = true; focused.value = true; event.preventDefault()
}
function keyUp(event) { const control = controlFor(event.key.toLowerCase()); if (control) keys[control] = false }
function press(control, down) { keys[control] = down; focused.value = true; driveEnabled = true }
function choose(index) { target.value = index; focused.value = true; driveEnabled = true }

function textSprite(label) {
  const canvas = document.createElement('canvas'); canvas.width = 640; canvas.height = 128
  const ctx = canvas.getContext('2d')
  ctx.fillStyle = '#102b40e8'; ctx.beginPath(); ctx.roundRect(8, 8, 624, 112, 24); ctx.fill()
  ctx.strokeStyle = '#f0d08a'; ctx.lineWidth = 5; ctx.stroke()
  ctx.fillStyle = '#fff8e9'; ctx.font = 'bold 31px "Noto Sans TC", sans-serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.fillText(label, 320, 65)
  const texture = new THREE.CanvasTexture(canvas); texture.colorSpace = THREE.SRGBColorSpace
  const sprite = new THREE.Sprite(new THREE.SpriteMaterial({ map: texture, transparent: true, depthWrite: false }))
  sprite.scale.set(5.3, 1.06, 1); return sprite
}

function addTree(parent, x, z, size = 1) {
  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(.08, .14, .72, 5), new THREE.MeshStandardMaterial({ color: '#78583d', flatShading: true }))
  trunk.position.set(x, 1.32, z); trunk.castShadow = true; parent.add(trunk)
  const leaves = new THREE.Mesh(new THREE.IcosahedronGeometry(.52 * size, 0), new THREE.MeshStandardMaterial({ color: Math.random() > .5 ? '#5e9567' : '#79aa70', flatShading: true, roughness: 1 }))
  leaves.position.set(x, 1.91, z); leaves.scale.y = 1.18; leaves.castShadow = true; parent.add(leaves)
}

function addMagicLandmark(parent, index, color) {
  const gold = new THREE.MeshStandardMaterial({ color: '#e7c77d', metalness: .45, roughness: .35, flatShading: true })
  const cream = new THREE.MeshStandardMaterial({ color: '#fff4d8', roughness: .65, flatShading: true })
  const plum = new THREE.MeshStandardMaterial({ color: '#663742', roughness: .75, flatShading: true })
  const jewel = new THREE.MeshStandardMaterial({ color, emissive: color, emissiveIntensity: .45, metalness: .2, roughness: .28, flatShading: true })
  const add = (geometry, material, x, y, z, rotationY = 0) => {
    const mesh = new THREE.Mesh(geometry, material)
    mesh.position.set(x, y, z); mesh.rotation.y = rotationY; mesh.castShadow = true; mesh.receiveShadow = true; parent.add(mesh)
    return mesh
  }
  if (index === 0) {
    add(new THREE.CylinderGeometry(.88, .88, .12, 12), plum, 0, 1.39, 0)
    add(new THREE.CylinderGeometry(.43, .62, .82, 9), plum, 0, 1.83, 0)
    add(new THREE.BoxGeometry(.78, .12, .12), gold, 0, 1.56, .48)
    add(new THREE.SphereGeometry(.2, 8, 6), jewel, 0, 2.31, 0)
  } else if (index === 1) {
    for (let i = 0; i < 3; i++) {
      const card = add(new THREE.BoxGeometry(.58, .86, .07), i === 1 ? cream : gold, (i - 1) * .45, 1.72 + (i === 1 ? .12 : 0), -.1)
      card.rotation.z = (i - 1) * -.22; card.rotation.y = (i - 1) * .18
      add(new THREE.SphereGeometry(.11, 8, 6), i === 1 ? jewel : plum, (i - 1) * .45, 1.76 + (i === 1 ? .12 : 0), -.055)
    }
  } else if (index === 2) {
    add(new THREE.BoxGeometry(1.35, .18, .92), gold, 0, 1.42, 0)
    for (let i = 0; i < 4; i++) add(new THREE.BoxGeometry(.8, .08, .58), i % 2 ? cream : plum, -.12 + i * .08, 1.57 + i * .075, -.08 + i * .06, -.12 + i * .08)
    add(new THREE.TorusGeometry(.34, .07, 8, 16), jewel, .65, 1.88, .18)
  } else if (index === 3) {
    add(new THREE.BoxGeometry(1.8, .2, 1.08), gold, 0, 1.4, 0)
    add(new THREE.BoxGeometry(.24, 1.02, .24), plum, -.78, 1.98, -.08)
    add(new THREE.BoxGeometry(.24, 1.02, .24), plum, .78, 1.98, -.08)
    add(new THREE.BoxGeometry(1.7, .22, .24), plum, 0, 2.49, -.08)
    add(new THREE.ConeGeometry(.52, 1.05, 10, 1, true), new THREE.MeshBasicMaterial({ color: '#f7df9b', transparent: true, opacity: .23, side: THREE.DoubleSide }), 0, 2.08, .08)
    add(new THREE.SphereGeometry(.16, 8, 6), jewel, 0, 1.72, -.1)
  } else {
    const arch = add(new THREE.TorusGeometry(.78, .12, 8, 16), gold, 0, 2.07, 0)
    arch.scale.y = 1.22
    add(new THREE.DodecahedronGeometry(.48, 0), jewel, 0, 2.08, .08)
    for (const [x, y, z] of [[-1,1.7,0],[1,1.7,0],[-.7,2.8,0],[.7,2.8,0]]) add(new THREE.OctahedronGeometry(.15, 0), cream, x, y, z)
  }
}

function addIsland(item, index) {
  const [x, z] = item.xy, island = new THREE.Group(); island.position.set(x, 0, z); scene.add(island)
  const shore = new THREE.Mesh(new THREE.CylinderGeometry(3.35, 3.72, 1.25, 9), new THREE.MeshStandardMaterial({ color: '#d9c895', flatShading: true, roughness: 1 }))
  shore.position.y = .48; shore.castShadow = true; shore.receiveShadow = true; island.add(shore)
  const land = new THREE.Mesh(new THREE.CylinderGeometry(3.08, 3.12, .2, 9), new THREE.MeshStandardMaterial({ color: ['#8fb77a','#a2bd7c','#91b985','#b0ba7d','#85ac7b'][index], flatShading: true, roughness: 1 }))
  land.position.y = 1.17; land.receiveShadow = true; island.add(land)
  for (let i = 0; i < 5; i++) { const a = i * Math.PI * .4, rock = new THREE.Mesh(new THREE.DodecahedronGeometry(.42, 0), new THREE.MeshStandardMaterial({ color: '#819394', flatShading: true })); rock.position.set(Math.cos(a)*2.8, .75, Math.sin(a)*2.8); rock.scale.set(1.2,.75,1); rock.castShadow = true; island.add(rock) }
  for (let i = 0; i < 4; i++) { const a = i * Math.PI / 2 + index * .26; addTree(island, Math.cos(a)*2, Math.sin(a)*2, .9 + (i%2)*.15) }
  addMagicLandmark(island, index, item.color)
  const label = textSprite(`${String(index+1).padStart(2,'0')}  ${item.title}`); label.position.set(0,3.65,0); island.add(label)
  const beacon = new THREE.PointLight(item.color, 20, 8); beacon.position.set(0,2.4,0); island.add(beacon)
}

function addCar() {
  car = new THREE.Group()
  const shell = new THREE.MeshStandardMaterial({ color: '#d97a43', roughness: .4, metalness: .12, flatShading: true })
  const glass = new THREE.MeshStandardMaterial({ color: '#7dc5d0', roughness: .25, metalness: .12 })
  const chassis = new THREE.Mesh(new THREE.BoxGeometry(1.55,.45,2.55),shell); chassis.position.y=.68;chassis.castShadow=true;car.add(chassis)
  const cabin = new THREE.Mesh(new THREE.BoxGeometry(1.12,.62,1.18),glass);cabin.position.set(0,1.15,-.08);cabin.castShadow=true;car.add(cabin)
  const bonnet = new THREE.Mesh(new THREE.BoxGeometry(1.2,.14,.7),new THREE.MeshStandardMaterial({color:'#f2bd71',flatShading:true}));bonnet.position.set(0,.94,-.83);car.add(bonnet)
  const tireMat = new THREE.MeshStandardMaterial({ color: '#233442', roughness: .92 })
  for (const side of [-1,1]) for (const z of [-.78,.78]) { const wheel = new THREE.Mesh(new THREE.CylinderGeometry(.31,.31,.23,10),tireMat);wheel.rotation.z=Math.PI/2;wheel.position.set(side*.81,.35,z);wheel.castShadow=true;car.add(wheel);wheels.push(wheel) }
  const lampMat = new THREE.MeshStandardMaterial({color:'#fff0bd',emissive:'#ffd66c',emissiveIntensity:2})
  for (const x of [-.48,.48]) { const lamp=new THREE.Mesh(new THREE.BoxGeometry(.28,.13,.06),lampMat);lamp.position.set(x,.72,-1.3);car.add(lamp) }
  const hat = new THREE.Mesh(new THREE.SphereGeometry(.15,8,6),new THREE.MeshStandardMaterial({color:'#f4d27e',emissive:'#f4c84e',emissiveIntensity:1.8}));hat.position.set(0,1.55,.22);car.add(hat)
  car.position.set(-18,1.02,12); scene.add(car)
}

function resize() {
  if (!renderer || !host.value) return
  const width = host.value.clientWidth, height = host.value.clientHeight
  camera.aspect = width / height; camera.updateProjectionMatrix(); renderer.setSize(width, height)
}

function animate(time) {
  frame = requestAnimationFrame(animate)
  const dt = Math.min((time - previousTime) / 1000 || 0, .04); previousTime = time
  if (keys.forward) velocity += 13 * dt
  if (keys.reverse) velocity -= 17 * dt
  velocity *= Math.pow(.86, dt * 9); velocity = clamp(velocity, -5, 12)
  const steering = (keys.left ? 1 : 0) - (keys.right ? 1 : 0)
  if (Math.abs(velocity) > .08) yaw += steering * dt * (.78 + Math.abs(velocity) * .055) * Math.sign(velocity)
  car.rotation.y = yaw; car.position.x += -Math.sin(yaw) * velocity * dt; car.position.z += -Math.cos(yaw) * velocity * dt
  car.position.x = clamp(car.position.x, -26, 26); car.position.z = clamp(car.position.z, -24, 23)
  wheels.forEach(w => { w.rotation.x += velocity * dt * 1.8 })
  let closest = -1, distance = Infinity
  lessons.forEach((item, index) => { const d = Math.hypot(car.position.x-item.xy[0],car.position.z-item.xy[1]); if(d<distance){distance=d;closest=index} })
  nearest.value = distance < 3.5 ? closest : null
  if (nearest.value !== null) target.value = nearest.value
  speed.value = Math.round(Math.abs(velocity) * 7)
  const follow = 10, desired = new THREE.Vector3(car.position.x+Math.sin(yaw)*follow, car.position.y+6.6, car.position.z+Math.cos(yaw)*follow)
  camera.position.lerp(desired,1-Math.pow(.001,dt));camera.lookAt(car.position.x,1.2,car.position.z-2.4)
  renderer.render(scene,camera)
}

async function startScene() {
  const lib = await import(/* @vite-ignore */ 'https://cdn.jsdelivr.net/npm/three@0.180.0/build/three.module.js')
  THREE = lib
  scene = new THREE.Scene(); scene.background=new THREE.Color('#102f4a'); scene.fog=new THREE.Fog('#102f4a',42,110)
  const width=host.value.clientWidth,height=host.value.clientHeight
  camera=new THREE.PerspectiveCamera(48,width/height,.1,180)
  renderer=new THREE.WebGLRenderer({antialias:true,powerPreference:'high-performance'});renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,1.6));renderer.setSize(width,height);renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;renderer.outputColorSpace=THREE.SRGBColorSpace;renderer.toneMapping=THREE.ACESFilmicToneMapping;renderer.toneMappingExposure=1.16;host.value.replaceChildren(renderer.domElement)
  scene.add(new THREE.HemisphereLight('#d8f2ff','#30465a',2.1))
  const sun=new THREE.DirectionalLight('#ffe2b0',3.5);sun.position.set(-18,28,-15);sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);sun.shadow.camera.left=-35;sun.shadow.camera.right=35;sun.shadow.camera.top=35;sun.shadow.camera.bottom=-35;scene.add(sun)
  const water=new THREE.Mesh(new THREE.PlaneGeometry(220,220,36,36),new THREE.MeshStandardMaterial({color:'#126d8d',roughness:.3,metalness:.3,flatShading:true}));water.rotation.x=-Math.PI/2;water.position.y=-.12;water.receiveShadow=true;scene.add(water)
  const grid=new THREE.GridHelper(100,48,'#a7eee1','#92d8d0');grid.position.y=-.04;grid.material.transparent=true;grid.material.opacity=.16;scene.add(grid)
  lessons.forEach(addIsland)
  const route=new THREE.CatmullRomCurve3(lessons.map(l=>new THREE.Vector3(l.xy[0],.99,l.xy[1])))
  scene.add(new THREE.Mesh(new THREE.TubeGeometry(route,140,.2,8,false),new THREE.MeshStandardMaterial({color:'#f2d592',emissive:'#d8aa57',emissiveIntensity:.5,roughness:.55})))
  scene.add(new THREE.Mesh(new THREE.TubeGeometry(route,140,.32,6,false),new THREE.MeshBasicMaterial({color:'#f6dfaa',transparent:true,opacity:.14})))
  for(let i=0;i<25;i++){const p=route.getPoint(i/24),orb=new THREE.Mesh(new THREE.SphereGeometry(.07,7,5),new THREE.MeshBasicMaterial({color:'#fff1c4'}));orb.position.set(p.x,1.29,p.z);scene.add(orb)}
  addCar();resize();frame=requestAnimationFrame(animate)
}

onMounted(async()=>{
  try { await startScene() }
  catch(error){console.error('Unable to load the 3D island scene',error);if(host.value)host.value.innerHTML='<div class="scene-error">3D 場景載入失敗，請確認網路後重新整理。</div>'}
  window.addEventListener('resize',resize);window.addEventListener('keydown',keyDown,{passive:false});window.addEventListener('keyup',keyUp)
})
onBeforeUnmount(()=>{cancelAnimationFrame(frame);window.removeEventListener('resize',resize);window.removeEventListener('keydown',keyDown);window.removeEventListener('keyup',keyUp);renderer?.dispose();scene?.traverse(o=>{o.geometry?.dispose();if(Array.isArray(o.material))o.material.forEach(m=>m.dispose());else o.material?.dispose()})})
</script>

<template>
  <div class="drive-game">
    <header class="drive-header"><div><span class="drive-kicker">REAL-TIME 3D · MAGIC ISLANDS</span><h3>魔術群島越野之旅</h3><p>選好目的島，自己駕車前往魔術練習與表演現場。</p></div><div class="drive-stats"><span><small>車速</small><b>{{ speed }}<i>km/h</i></b></span><span><small>導航目的島</small><b>{{ String(target+1).padStart(2,'0') }}</b></span></div></header>
    <nav class="destination-row" aria-label="選擇導航島嶼"><button v-for="(item,index) in lessons" :key="item.title" type="button" :class="{selected:target===index}" @click="choose(index)"><b>{{ String(index+1).padStart(2,'0') }}</b><span>{{ item.title }}</span></button></nav>
    <div class="drive-viewport" @pointerdown="focused=true"><div ref="host" class="three-host" role="img" aria-label="即時 3D 車輛駕駛與五座魔術主題島嶼"></div><div class="drive-hud"><strong>MAGIC ISLAND NAV</strong><span>導航　{{ lessons[target].title }}</span><small>點選場景後即可駕駛</small></div><article v-if="nearest!==null" class="arrival-card"><small>{{ lessons[nearest].unit }} · 已抵達</small><b>{{ lessons[nearest].title }}</b><p>{{ lessons[nearest].text }}</p><button type="button" @click="emit('navigate', lessons[nearest].action)">{{ lessons[nearest].actionLabel }}</button><button class="dismiss" type="button" @click="nearest=null">稍後再逛</button></article><div v-if="!focused" class="start-hint">點一下 3D 場景開始駕駛</div><div class="drive-pad" aria-label="觸控方向盤"><button type="button" aria-label="左轉" @pointerdown.prevent="press('left',true)" @pointerup="press('left',false)" @pointerleave="press('left',false)" @pointercancel="press('left',false)">◀</button><button type="button" aria-label="前進" @pointerdown.prevent="press('forward',true)" @pointerup="press('forward',false)" @pointerleave="press('forward',false)" @pointercancel="press('forward',false)">▲</button><button type="button" aria-label="倒車" @pointerdown.prevent="press('reverse',true)" @pointerup="press('reverse',false)" @pointerleave="press('reverse',false)" @pointercancel="press('reverse',false)">▼</button><button type="button" aria-label="右轉" @pointerdown.prevent="press('right',true)" @pointerup="press('right',false)" @pointerleave="press('right',false)" @pointercancel="press('right',false)">▶</button></div></div>
    <footer class="drive-help"><span><kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd>／方向鍵駕駛</span><span>手機使用畫面方向鍵</span><span>抵達島嶼開啟魔術內容</span></footer>
  </div>
</template>

<style scoped>
.drive-game{overflow:hidden;border:1px solid #d9d0b9;border-radius:18px;background:#fffaf0;box-shadow:0 18px 45px #20374820;color:#213447}.drive-header{display:flex;justify-content:space-between;align-items:center;gap:1rem;padding:1.25rem 1.4rem .8rem}.drive-kicker{color:#9c7533;font-size:.72rem;font-weight:800;letter-spacing:.18em}.drive-header h3{margin:.15rem 0;font:700 1.4rem 'Noto Serif TC',serif;color:#263d55}.drive-header p{margin:0;color:#647487;font-size:.9rem}.drive-stats{display:flex;gap:.55rem}.drive-stats span{min-width:82px;padding:.5rem .7rem;border-radius:10px;background:#edf3f1}.drive-stats small,.drive-stats b{display:block}.drive-stats small{color:#718295;font-size:.67rem}.drive-stats b{font-size:1rem;color:#1a5366}.drive-stats i{font-size:.65rem;font-style:normal;margin-left:.2rem}.destination-row{display:flex;gap:.45rem;overflow-x:auto;padding:.55rem 1.2rem 1rem}.destination-row button{display:flex;align-items:center;gap:.45rem;flex:none;border:1px solid #d9dfda;border-radius:999px;padding:.35rem .7rem .35rem .4rem;background:#fff;color:#42566a;font:inherit;font-size:.76rem;cursor:pointer}.destination-row button b{display:grid;place-items:center;width:24px;height:24px;border-radius:50%;background:#e8eee9;color:#4a6c64;font-size:.68rem}.destination-row button.selected{border-color:#367e8b;background:#e8f6f4;color:#164f5e}.destination-row button.selected b{background:#2d7484;color:white}.drive-viewport{position:relative;height:clamp(400px,57vw,650px);overflow:hidden;background:#103753}.three-host{position:absolute;inset:0}.three-host canvas{display:block;width:100%;height:100%;outline:none}.scene-error{display:grid;place-items:center;height:100%;padding:2rem;color:#fff;text-align:center}.drive-hud{position:absolute;left:1rem;top:1rem;display:grid;gap:.3rem;min-width:190px;padding:.75rem 1rem;border:1px solid #e5d49f55;border-radius:12px;background:#102d43d9;color:#f4eedb;font-size:.75rem;backdrop-filter:blur(8px)}.drive-hud strong{color:#f0d18b;font-size:.66rem;letter-spacing:.14em}.drive-hud small{color:#bfd4db;font-size:.65rem}.arrival-card{position:absolute;right:1rem;top:1rem;width:min(300px,50%);padding:1rem 1.1rem;border:1px solid #fff;border-radius:14px;background:#fffaf0f2;box-shadow:0 12px 30px #102d4350}.arrival-card small{display:block;color:#477987;font-size:.75rem}.arrival-card b{display:block;margin:.25rem 0;color:#203a50;font:700 1.1rem 'Noto Serif TC',serif}.arrival-card p{margin:.2rem 0 .6rem;color:#566879;font-size:.84rem;line-height:1.65}.arrival-card button{border:0;border-radius:7px;padding:.4rem .7rem;background:#285e78;color:white;font:inherit;font-size:.78rem;cursor:pointer}.start-hint{position:absolute;left:50%;bottom:1rem;transform:translateX(-50%);padding:.45rem .8rem;border-radius:999px;background:#102d43cc;color:#fff;font-size:.77rem;white-space:nowrap}.drive-pad{position:absolute;right:1rem;bottom:1rem;display:grid;grid-template-columns:repeat(3,44px);grid-template-rows:repeat(2,44px);gap:5px}.drive-pad button{border:1px solid #ffffff75;border-radius:11px;background:#102d43bb;color:white;font-size:1rem;touch-action:none}.drive-pad button:nth-child(1){grid-column:1;grid-row:2}.drive-pad button:nth-child(2){grid-column:2;grid-row:1}.drive-pad button:nth-child(3){grid-column:2;grid-row:2}.drive-pad button:nth-child(4){grid-column:3;grid-row:2}.drive-pad button:active{background:#2b8294}.drive-help{display:flex;justify-content:space-between;gap:.8rem;flex-wrap:wrap;padding:.8rem 1.2rem;color:#647487;font-size:.76rem}.drive-help kbd{display:inline-grid;place-items:center;min-width:20px;height:21px;margin-right:2px;border:1px solid #c9d0cf;border-radius:4px;background:white;color:#304c61;font:700 .68rem monospace}
.arrival-card button.dismiss{margin-left:.4rem;background:#e9e5d9;color:#526174}
@media(max-width:600px){.drive-header{align-items:start;flex-direction:column}.drive-stats{width:100%}.drive-stats span{flex:1}.drive-viewport{height:500px}.arrival-card{top:4.7rem;left:.75rem;right:.75rem;width:auto}.drive-help{display:grid;gap:.35rem}.drive-pad{transform:scale(.85);transform-origin:bottom right}}
</style>

