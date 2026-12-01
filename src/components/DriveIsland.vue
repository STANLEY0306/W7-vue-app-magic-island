<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const host = ref(null)
const current = ref(null)
const destination = ref(0)
const speed = ref(0)
const focused = ref(false)
const islands = [
  { title: '方程式啟航碼頭', unit: '基本概念', text: '認識 ax² + bx + c = 0，找出係數 a、b、c 與未知數。' },
  { title: '解的祕密塔', unit: '根與解', text: '探索方程式的解代表什麼，並練習代入檢查答案。' },
  { title: '配方法工坊', unit: '配方法', text: '把式子整理成完全平方，一步步推導方程式的解。' },
  { title: '判別式神殿', unit: '判別式', text: '用 b² − 4ac 判斷方程式有兩個、一個或沒有實數解。' },
  { title: '幾何冒險林', unit: '應用挑戰', text: '把生活情境寫成二次方程式，完成最後的島嶼挑戰。' },
]
const positions = [ [-14, 10], [-8, 2], [-1, -5], [7, -1], [14, -9] ]
const keys = { forward: false, back: false, left: false, right: false }
let THREE, renderer, scene, camera, car, wheels = [], frame, lastTime = 0, velocity = 0, yaw = 0, active = true
const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v))

function keyName(key) {
  if (key === 'w' || key === 'arrowup') return 'forward'
  if (key === 's' || key === 'arrowdown') return 'back'
  if (key === 'a' || key === 'arrowleft') return 'left'
  if (key === 'd' || key === 'arrowright') return 'right'
}
function onKeyDown(event) {
  const key = keyName(event.key.toLowerCase())
  if (!key || !active) return
  keys[key] = true
  focused.value = true
  event.preventDefault()
}
function onKeyUp(event) {
  const key = keyName(event.key.toLowerCase())
  if (key) keys[key] = false
}
function hold(key, value) { keys[key] = value; active = true; focused.value = true }

function makeLabel(text) {
  const canvas = document.createElement('canvas')
  canvas.width = 512; canvas.height = 128
  const ctx = canvas.getContext('2d')
  ctx.fillStyle = '#102b40dd'; ctx.beginPath(); ctx.roundRect(8, 8, 496, 112, 24); ctx.fill()
  ctx.strokeStyle = '#f1d38e'; ctx.lineWidth = 5; ctx.stroke()
  ctx.fillStyle = '#fff8e7'; ctx.font = 'bold 34px sans-serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.fillText(text, 256, 64)
  const texture = new THREE.CanvasTexture(canvas)
  const sprite = new THREE.Sprite(new THREE.SpriteMaterial({ map: texture, transparent: true, depthWrite: false }))
  sprite.scale.set(4.5, 1.12, 1)
  return sprite
}

function makeIsland(index, [x, z]) {
  const group = new THREE.Group()
  group.position.set(x, 0, z)
  const base = new THREE.Mesh(new THREE.CylinderGeometry(3.1, 3.55, 1.15, 9), new THREE.MeshStandardMaterial({ color: ['#7aa77b','#89aa72','#a1ad72','#80a487','#92aa7c'][index], flatShading: true, roughness: 1 }))
  base.position.y = .35; base.castShadow = true; base.receiveShadow = true; group.add(base)
  const grass = new THREE.Mesh(new THREE.CylinderGeometry(3.05, 3.05, .16, 9), new THREE.MeshStandardMaterial({ color: '#9dbb7b', flatShading: true, roughness: 1 }))
  grass.position.y = .98; grass.receiveShadow = true; group.add(grass)
  const rock = new THREE.Mesh(new THREE.DodecahedronGeometry(.48, 0), new THREE.MeshStandardMaterial({ color: '#879da0', flatShading: true }))
  for (let i = 0; i < 5; i++) { const a = i * Math.PI * .4; const r = 2.4 + (i % 2) * .25; const b = rock.clone(); b.position.set(Math.cos(a)*r, .18, Math.sin(a)*r); b.scale.set(1.2, .7, 1); group.add(b) }
  for (let i = 0; i < 4; i++) {
    const a = i * Math.PI / 2 + index * .3, r = 1.95
    const trunk = new THREE.Mesh(new THREE.CylinderGeometry(.09,.15,.75,5),new THREE.MeshStandardMaterial({color:'#74543b',flatShading:true}))
    trunk.position.set(Math.cos(a)*r,1.35,Math.sin(a)*r); trunk.castShadow=true; group.add(trunk)
    const crown = new THREE.Mesh(new THREE.IcosahedronGeometry(.55,0),new THREE.MeshStandardMaterial({color:i%2?'#4d8964':'#6a9d67',flatShading:true,roughness:1}))
    crown.position.set(Math.cos(a)*r,1.92,Math.sin(a)*r); crown.scale.y=1.15; crown.castShadow=true; group.add(crown)
  }
  const marker = new THREE.Mesh(new THREE.CylinderGeometry(.13,.13,.65,8),new THREE.MeshStandardMaterial({color:'#f0d48e',emissive:'#d79d3e',emissiveIntensity:.35}))
  marker.position.set(0,1.38,0); group.add(marker)
  const cap = new THREE.Mesh(new THREE.SphereGeometry(.35,8,6),new THREE.MeshStandardMaterial({color:['#3478db','#48a497','#e59e4b','#8b65c5','#d26f69'][index],flatShading:true,emissive:['#16386b','#164e47','#75451c','#372b5c','#672e34'][index],emissiveIntensity:.25}))
  cap.position.set(0,1.85,0); cap.castShadow=true; group.add(cap)
  const sign = makeLabel(`${String(index+1).padStart(2,'0')}  ${islands[index].title}`)
  sign.position.set(0,3.4,0); group.add(sign)
  scene.add(group)
}

function makeCar() {
  car = new THREE.Group()
  const paint = new THREE.MeshStandardMaterial({ color:'#d98548', roughness:.4, metalness:.15, flatShading:true })
  const dark = new THREE.MeshStandardMaterial({ color:'#21384a', roughness:.35, metalness:.15 })
  const body = new THREE.Mesh(new THREE.BoxGeometry(1.55,.48,2.5),paint); body.position.y=.72; body.castShadow=true; car.add(body)
  const cabin = new THREE.Mesh(new THREE.BoxGeometry(1.14,.62,1.16),new THREE.MeshStandardMaterial({color:'#75b4c2',roughness:.25,metalness:.1,transparent:true,opacity:.92,flatShading:true})); cabin.position.set(0,1.18,-.08); cabin.castShadow=true; car.add(cabin)
  const hood = new THREE.Mesh(new THREE.BoxGeometry(1.25,.16,.68),new THREE.MeshStandardMaterial({color:'#f1b263',roughness:.4,flatShading:true})); hood.position.set(0,.96,-.82); car.add(hood)
  const wheelGeo = new THREE.CylinderGeometry(.32,.32,.22,10)
  for (const side of [-1,1]) for (const z of [-.78,.78]) {
    const wheel=new THREE.Mesh(wheelGeo,dark); wheel.rotation.z=Math.PI/2; wheel.position.set(side*.82,.38,z); wheel.castShadow=true; car.add(wheel); wheels.push(wheel)
    const hub=new THREE.Mesh(new THREE.CylinderGeometry(.12,.12,.235,8),new THREE.MeshStandardMaterial({color:'#e5cf96',metalness:.4,roughness:.3})); hub.rotation.z=Math.PI/2; hub.position.copy(wheel.position); car.add(hub)
  }
  const lampMat=new THREE.MeshStandardMaterial({color:'#fff0b2',emissive:'#ffd875',emissiveIntensity:2})
  for(const x of [-.48,.48]){const lamp=new THREE.Mesh(new THREE.BoxGeometry(.28,.14,.06),lampMat);lamp.position.set(x,.75,-1.27);car.add(lamp)}
  const beacon=new THREE.Mesh(new THREE.SphereGeometry(.15,8,6),new THREE.MeshStandardMaterial({color:'#f4d57f',emissive:'#efc55e',emissiveIntensity:1.4}));beacon.position.set(0,1.58,.25);car.add(beacon)
  car.position.set(positions[0][0]-4,1.06,positions[0][1]+3)
  scene.add(car)
}

function setup(THREElib) {
  THREE=THREElib
  const width=host.value.clientWidth, height=host.value.clientHeight
  scene=new THREE.Scene(); scene.background=new THREE.Color('#103753'); scene.fog=new THREE.Fog('#103753',35,100)
  camera=new THREE.PerspectiveCamera(48,width/height,.1,180)
  renderer=new THREE.WebGLRenderer({antialias:true,alpha:false,powerPreference:'high-performance'})
  renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,1.7)); renderer.setSize(width,height)
  renderer.shadowMap.enabled=true; renderer.shadowMap.type=THREE.PCFSoftShadowMap
  renderer.outputColorSpace=THREE.SRGBColorSpace; renderer.toneMapping=THREE.ACESFilmicToneMapping; renderer.toneMappingExposure=1.15
  host.value.replaceChildren(renderer.domElement)
  scene.add(new THREE.HemisphereLight('#d9f3ff','#304a58',2.2))
  const sun=new THREE.DirectionalLight('#ffe3ae',3.4); sun.position.set(-15,25,-10); sun.castShadow=true; sun.shadow.mapSize.set(1024,1024); sun.shadow.camera.left=-32; sun.shadow.camera.right=32; sun.shadow.camera.top=32; sun.shadow.camera.bottom=-32; scene.add(sun)
  const sea=new THREE.Mesh(new THREE.PlaneGeometry(220,220,32,32),new THREE.MeshStandardMaterial({color:'#147a99',roughness:.48,metalness:.25,flatShading:true}))
  sea.rotation.x=-Math.PI/2; sea.position.y=-.35; sea.receiveShadow=true; scene.add(sea)
  const grid=new THREE.GridHelper(120,45,'#9de2d4','#8acbd0'); grid.position.y=-.27; grid.material.transparent=true; grid.material.opacity=.12; scene.add(grid)
  for(let i=0;i<islands.length;i++) makeIsland(i,positions[i])
  const points=positions.map(([x,z])=>new THREE.Vector3(x,1.12,z))
  const roadCurve=new THREE.CatmullRomCurve3(points)
  const road=new THREE.Mesh(new THREE.TubeGeometry(roadCurve,100,.24,8,false),new THREE.MeshStandardMaterial({color:'#f1d48f',emissive:'#c99449',emissiveIntensity:.5,roughness:.55}))
  road.receiveShadow=true; scene.add(road)
  const roadGlow=new THREE.Mesh(new THREE.TubeGeometry(roadCurve,100,.34,6,false),new THREE.MeshBasicMaterial({color:'#f3d995',transparent:true,opacity:.11,side:THREE.DoubleSide}));scene.add(roadGlow)
  // Decorative floating lanterns mark the route between lessons.
  for(let i=0;i<15;i++){
    const p=roadCurve.getPoint(i/14), orb=new THREE.Mesh(new THREE.SphereGeometry(.09,8,6),new THREE.MeshBasicMaterial({color:'#fff0b8'}))
    orb.position.copy(p);orb.position.y=1.39;scene.add(orb)
  }
  makeCar()
  resize()
  frame=requestAnimationFrame(animate)
}

function resize(){if(!renderer||!host.value)return;const w=host.value.clientWidth,h=host.value.clientHeight;camera.aspect=w/h;camera.updateProjectionMatrix();renderer.setSize(w,h)}
function animate(time){
  frame=requestAnimationFrame(animate)
  const dt=Math.min((time-lastTime)/1000||0,.04);lastTime=time
  if(keys.forward)velocity+=12*dt
  if(keys.back)velocity-=15*dt
  velocity*=Math.pow(.9,dt*10);velocity=clamp(velocity,-5,11)
  const steer=(keys.left?1:0)-(keys.right?1:0)
  if(Math.abs(velocity)>.08)yaw+=steer*dt*(.7+Math.abs(velocity)*.075)*Math.sign(velocity)
  car.rotation.y=yaw
  car.position.x+=-Math.sin(yaw)*velocity*dt
  car.position.z+=-Math.cos(yaw)*velocity*dt
  for(const wheel of wheels)wheel.rotation.x+=velocity*dt*1.9
  const px=car.position.x,pz=car.position.z
  let nearest=-1,dist=Infinity
  positions.forEach(([x,z],i)=>{const d=Math.hypot(px-x,pz-z);if(d<dist){dist=d;nearest=i}})
  current.value=dist<3.4?nearest:null
  if(current.value!==null)destination.value=current.value
  speed.value=Math.round(Math.abs(velocity)*7)
  const follow=9, desired=new THREE.Vector3(px+Math.sin(yaw)*follow,5.8,pz+Math.cos(yaw)*follow)
  camera.position.lerp(desired,1-Math.pow(.001,dt));camera.lookAt(px,1,pz-2.5)
  renderer.render(scene,camera)
}

function setDestination(index){destination.value=index;focused.value=true;active=true}
function clean(){cancelAnimationFrame(frame);window.removeEventListener('resize',resize);window.removeEventListener('keydown',onKeyDown);window.removeEventListener('keyup',onKeyUp);renderer?.dispose();scene?.traverse(o=>{o.geometry?.dispose();if(Array.isArray(o.material))o.material.forEach(m=>m.dispose());else o.material?.dispose()})}
onMounted(async()=>{
  try { const lib=await import(/* @vite-ignore */ 'https://cdn.jsdelivr.net/npm/three@0.180.0/build/three.module.js'); setup(lib) }
  catch(error){ console.error('3D scene failed to load',error); if(host.value)host.value.innerHTML='<div class="drive-error">3D 引擎載入失敗，請確認網路連線後重新整理。</div>' }
  window.addEventListener('resize',resize);window.addEventListener('keydown',onKeyDown,{passive:false});window.addEventListener('keyup',onKeyUp)
})
onBeforeUnmount(clean)
</script>

<template>
  <div class="drive-game">
    <div class="drive-header">
      <div><span class="drive-kicker">3D ISLAND DRIVE</span><h3>魔法島越野之旅</h3><p>開上發光海路，親自駛向每一座數學島嶼。</p></div>
      <div class="drive-stats"><span><small>車速</small><b>{{ speed }}<i>km/h</i></b></span><span><small>目的島</small><b>{{ String(destination + 1).padStart(2,'0') }}</b></span></div>
    </div>
    <div class="destination-row"><button v-for="(island,index) in islands" :key="island.title" type="button" :class="{ selected: destination===index }" @click="setDestination(index)"><b>{{ String(index+1).padStart(2,'0') }}</b><span>{{ island.title }}</span></button></div>
    <div class="drive-viewport" @pointerdown="focused=true">
      <div ref="host" class="three-host" role="img" aria-label="可駕駛車輛探索五座島嶼的即時 3D 場景"></div>
      <div class="drive-hud"><strong>ISLAND NAV</strong><span>目的地　{{ islands[destination].title }}</span><span class="hud-compass">N ↑</span></div>
      <div v-if="current!==null" class="arrival-card"><small>已抵達第 {{ current + 1 }} 站 · {{ islands[current].unit }}</small><b>{{ islands[current].title }}</b><p>{{ islands[current].text }}</p><button type="button" @click="current=null">繼續探索</button></div>
      <div v-if="!focused" class="start-hint">點一下場景啟動駕駛</div>
      <div class="drive-pad" aria-label="觸控駕駛控制">
        <button type="button" aria-label="向左轉" @pointerdown.prevent="hold('left',true)" @pointerup="hold('left',false)" @pointerleave="hold('left',false)">◀</button>
        <button type="button" aria-label="前進" @pointerdown.prevent="hold('forward',true)" @pointerup="hold('forward',false)" @pointerleave="hold('forward',false)">▲</button>
        <button type="button" aria-label="後退" @pointerdown.prevent="hold('back',true)" @pointerup="hold('back',false)" @pointerleave="hold('back',false)">▼</button>
        <button type="button" aria-label="向右轉" @pointerdown.prevent="hold('right',true)" @pointerup="hold('right',false)" @pointerleave="hold('right',false)">▶</button>
      </div>
    </div>
    <div class="drive-help"><span><kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> 或方向鍵駕駛</span><span>手機可使用畫面上的方向按鈕</span><span>靠近島嶼即可開啟學習內容</span></div>
  </div>
</template>

<style scoped>
.drive-game{overflow:hidden;border:1px solid #d9d0b9;border-radius:18px;background:#fffaf0;box-shadow:0 18px 45px #20374820;color:#213447}.drive-header{display:flex;justify-content:space-between;align-items:center;gap:1rem;padding:1.25rem 1.4rem .8rem}.drive-kicker{color:#9c7533;font-size:.72rem;font-weight:800;letter-spacing:.18em}.drive-header h3{margin:.15rem 0;font:700 1.4rem 'Noto Serif TC',serif;color:#263d55}.drive-header p{margin:0;color:#647487;font-size:.9rem}.drive-stats{display:flex;gap:.55rem}.drive-stats span{min-width:82px;padding:.5rem .7rem;border-radius:10px;background:#edf3f1}.drive-stats small,.drive-stats b{display:block}.drive-stats small{color:#718295;font-size:.67rem}.drive-stats b{font-size:1rem;color:#1a5366}.drive-stats i{font-size:.65rem;font-style:normal;margin-left:.2rem}.destination-row{display:flex;gap:.45rem;overflow-x:auto;padding:.55rem 1.2rem 1rem}.destination-row button{display:flex;align-items:center;gap:.45rem;flex:none;border:1px solid #d9dfda;border-radius:999px;padding:.35rem .7rem .35rem .4rem;background:#fff;color:#42566a;font:inherit;font-size:.76rem;cursor:pointer}.destination-row button b{display:grid;place-items:center;width:24px;height:24px;border-radius:50%;background:#e8eee9;color:#4a6c64;font-size:.68rem}.destination-row button.selected{border-color:#367e8b;background:#e8f6f4;color:#164f5e}.destination-row button.selected b{background:#2d7484;color:white}.drive-viewport{position:relative;height:clamp(380px,55vw,610px);overflow:hidden;background:#103753}.three-host{position:absolute;inset:0}.three-host canvas{display:block;width:100%;height:100%}.drive-error{display:grid;place-items:center;height:100%;padding:2rem;color:#fff;text-align:center}.drive-hud{position:absolute;left:1rem;top:1rem;display:grid;gap:.3rem;min-width:180px;padding:.75rem 1rem;border:1px solid #e5d49f55;border-radius:12px;background:#102d43d9;color:#f4eedb;font-size:.75rem;backdrop-filter:blur(8px)}.drive-hud strong{color:#f0d18b;font-size:.66rem;letter-spacing:.14em}.hud-compass{position:absolute;right:1rem;top:1.1rem;color:#f0d18b}.arrival-card{position:absolute;right:1rem;top:1rem;width:min(300px,50%);padding:1rem 1.1rem;border:1px solid #fff;border-radius:14px;background:#fffaf0f2;box-shadow:0 12px 30px #102d4350}.arrival-card small{display:block;color:#477987;font-size:.75rem}.arrival-card b{display:block;margin:.25rem 0;color:#203a50;font:700 1.1rem 'Noto Serif TC',serif}.arrival-card p{margin:.2rem 0 .6rem;color:#566879;font-size:.84rem;line-height:1.65}.arrival-card button{border:0;border-radius:7px;padding:.4rem .7rem;background:#285e78;color:white;font:inherit;font-size:.78rem;cursor:pointer}.start-hint{position:absolute;left:50%;bottom:1rem;transform:translateX(-50%);padding:.45rem .8rem;border-radius:999px;background:#102d43cc;color:#fff;font-size:.77rem;white-space:nowrap}.drive-pad{position:absolute;right:1rem;bottom:1rem;display:grid;grid-template-columns:repeat(3,44px);grid-template-rows:repeat(2,44px);gap:5px}.drive-pad button{border:1px solid #ffffff75;border-radius:11px;background:#102d43bb;color:white;font-size:1rem;touch-action:none}.drive-pad button:nth-child(1){grid-column:1;grid-row:2}.drive-pad button:nth-child(2){grid-column:2;grid-row:1}.drive-pad button:nth-child(3){grid-column:2;grid-row:2}.drive-pad button:nth-child(4){grid-column:3;grid-row:2}.drive-pad button:active{background:#2b8294}.drive-help{display:flex;justify-content:space-between;gap:.8rem;flex-wrap:wrap;padding:.8rem 1.2rem;color:#647487;font-size:.76rem}.drive-help kbd{display:inline-grid;place-items:center;min-width:20px;height:21px;margin-right:2px;border:1px solid #c9d0cf;border-radius:4px;background:white;color:#304c61;font:700 .68rem monospace}
@media(max-width:600px){.drive-header{align-items:start;flex-direction:column}.drive-stats{width:100%}.drive-stats span{flex:1}.drive-viewport{height:490px}.arrival-card{top:4.7rem;left:.75rem;right:.75rem;width:auto}.drive-help{display:grid;gap:.35rem}.drive-pad{transform:scale(.85);transform-origin:bottom right}}
</style>

