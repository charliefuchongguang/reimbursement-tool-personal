<template>
  <div class="cat-follow" :style="{ width: `${size}px`, height: `${size}px` }" aria-hidden="true">
    <div ref="spriteRef" class="cat-follow__sprite" :style="spriteStyle"></div>
  </div>
</template>

<script setup>
/**
 * 鼠标跟随转头小猫（240 帧圆环雪碧图，16 列 × 15 行）
 * 视线绕镜头画圆锥：上/下/左/右/斜向全角度，脸始终可见。
 * 组件不拦截指针事件，叠在内容上不影响交互。
 */
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import atlasUrl from '@/assets/cat-atlas.webp'

const props = defineProps({
  // 显示边长（px）
  size: { type: Number, default: 160 },
  // 光标距猫中心小于该值（px）时回正脸看镜头
  deadzone: { type: Number, default: 26 },
  // 跟随阻尼，越大跟得越紧
  damp: { type: Number, default: 10 },
  // 鼠标离开页面 / 静止时的视线角：90 = 正脸
  restDeg: { type: Number, default: 90 }
})

const COLS = 16
const ROWS = 15
const FRAMES = COLS * ROWS

const spriteRef = ref(null)

const spriteStyle = computed(() => ({
  backgroundImage: `url("${atlasUrl}")`,
  backgroundSize: `${COLS * 100}% ${ROWS * 100}%`
}))

let rafId = 0
let stop = null

function setFrame(deg) {
  const el = spriteRef.value
  if (!el) return
  // 角度约定：右 0、下 90、左 180、上 270；第 0 帧为正脸
  const frame = Math.round((((deg - 90 + 360) % 360) / 360) * FRAMES) % FRAMES
  const col = frame % COLS
  const row = Math.floor(frame / COLS)
  el.style.backgroundPosition =
    `${(col / (COLS - 1)) * 100}% ${(row / (ROWS - 1)) * 100}%`
}

function shortestDelta(from, to) {
  let d = (to - from) % 360
  if (d > 180) d -= 360
  if (d < -180) d += 360
  return d
}

onMounted(() => {
  const el = spriteRef.value
  if (!el) return

  setFrame(props.restDeg)

  // 尊重「减少动态效果」偏好：只显示正脸静帧
  if (window.matchMedia?.('(prefers-reduced-motion: reduce)').matches) return

  let targetDeg = props.restDeg
  let curDeg = props.restDeg
  let lastFrame = -1
  let prevTs = null

  function onMove(e) {
    // 每次移动都重新取中心点：页面滚动、窗口缩放、布局变化都能跟上
    const rect = el.getBoundingClientRect()
    const dx = e.clientX - (rect.left + rect.width / 2)
    const dy = e.clientY - (rect.top + rect.height / 2)
    if (dx * dx + dy * dy < props.deadzone * props.deadzone) {
      targetDeg = props.restDeg
      return
    }
    targetDeg = ((Math.atan2(dy, dx) * 180) / Math.PI + 360) % 360
  }
  function onLeave() {
    targetDeg = props.restDeg
  }

  function tick(ts) {
    if (prevTs === null) prevTs = ts
    const dt = Math.min((ts - prevTs) / 1000, 0.05)
    prevTs = ts
    const k = 1 - Math.exp(-props.damp * dt) // 帧率无关平滑阻尼
    curDeg = (curDeg + shortestDelta(curDeg, targetDeg) * k + 360) % 360
    const frame = Math.round((((curDeg - 90 + 360) % 360) / 360) * FRAMES) % FRAMES
    if (frame !== lastFrame) {
      lastFrame = frame
      setFrame(curDeg)
    }
    rafId = requestAnimationFrame(tick)
  }
  rafId = requestAnimationFrame(tick)

  window.addEventListener('pointermove', onMove, { passive: true })
  window.addEventListener('pointerdown', onMove, { passive: true })
  document.addEventListener('pointerleave', onLeave)

  stop = () => {
    cancelAnimationFrame(rafId)
    rafId = 0
    window.removeEventListener('pointermove', onMove)
    window.removeEventListener('pointerdown', onMove)
    document.removeEventListener('pointerleave', onLeave)
  }
})

onBeforeUnmount(() => {
  stop?.()
  stop = null
})
</script>

<style scoped>
.cat-follow {
  display: flex;
  align-items: center;
  justify-content: center;
}

.cat-follow__sprite {
  width: 100%;
  height: 100%;
  background-repeat: no-repeat;
  background-position: 0% 0%;
  pointer-events: none;
  user-select: none;
  -webkit-user-select: none;
}
</style>