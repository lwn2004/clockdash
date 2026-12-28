<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { useDeviceSync } from '../hooks/useDeviceSync'

// 提醒只占日期行：正常布局时间+天气原样，日期（公历/星期/农历）完全不显示，
// 提醒文字黄色、与日期行同字号，多条 18 秒轮播（向上翻切换），长按 1 秒标记已读。
// variant: normal（主视图日期区）/ compact（紧凑视图右侧日期块）
const props = defineProps({
  variant: { type: String, default: 'normal' },
})

const sync = useDeviceSync()
const { reminders, serverOffsetMs } = sync

// 每分钟 tick 驱动本地倒计时跨天递减（不每秒重渲染整行；
// 跨天最多晚 1 分钟刷新，可接受）。
const minuteTick = ref(Date.now())
let minuteTimer = null

// 按 id 跟踪当前条（非位置）：同步移除前面的条目时当前显示不被顶掉；
// 当前条本身被移除（同步/标记）时落到原位置的下一条。
const currentId = ref(null)
let lastIndex = 0
const current = computed(() => {
  if (!reminders.value.length) return null
  return reminders.value.find(r => r.id === currentId.value) || reminders.value[0]
})
const displayIndex = computed(() => {
  const i = reminders.value.findIndex(r => current.value && r.id === current.value.id)
  return i < 0 ? 0 : i
})

watch(reminders, (list) => {
  if (!list.length) {
    currentId.value = null
    lastIndex = 0
    return
  }
  if (!list.some(r => r.id === currentId.value)) {
    currentId.value = list[Math.min(lastIndex, list.length - 1)].id
  }
}, { immediate: true })

watch(displayIndex, (i) => { lastIndex = i })

// 本地算倒计时：occurrence_date 减校准后的北京时间今天，断网/同步
// 被缓存冻住时跨天也能自己递减；服务端 days_until 只作兜底
// （occurrence_date 缺失/解析失败时）。
function localDaysUntil(r) {
  const match = /^(\d{4})-(\d{2})-(\d{2})$/.exec(r.occurrence_date || '')
  if (!match) return null
  const occDay = Math.round(Date.UTC(Number(match[1]), Number(match[2]) - 1, Number(match[3])) / 86400000)
  const offset = typeof serverOffsetMs.value === 'number' ? serverOffsetMs.value : 0
  const beijingDay = Math.floor((minuteTick.value + offset + 8 * 3600000) / 86400000)
  return occDay - beijingDay
}

const text = computed(() => {
  const r = current.value
  if (!r) return ''
  const local = localDaysUntil(r)
  const daysUntil = local === null ? r.days_until : local
  // <=0 显示「就是今天」：断网跨过 occurrence 后本地算出负数，
  // 不显示「还有 -1 天」；也不本地隐藏——已读/过期由服务端同步决定，
  // 恢复同步后该条会自然消失。
  const countdown = daysUntil <= 0 ? '就是今天' : `还有 ${daysUntil} 天`
  const parts = [r.title, countdown]
  if (r.age_text) parts.push(r.age_text)
  return parts.join(' · ')
})

const ROTATE_MS = 18000 // 每条提醒显示 18 秒
let rotateTimer = null
function startRotate() {
  if (rotateTimer) clearInterval(rotateTimer)
  rotateTimer = setInterval(() => {
    // 长按中/标记请求在途期间不轮播，避免标完错位跳过一条
    if (reminders.value.length > 1 && !pressing.value && !marking.value) {
      const next = reminders.value[(displayIndex.value + 1) % reminders.value.length]
      currentId.value = next.id
    }
  }, ROTATE_MS)
}

// --- 长按 1 秒标记已读（与 MessageMode 同逻辑：触摸+鼠标，iOS 9 无 PointerEvent） ---
const pressing = ref(false)
const pressProgress = ref(0) // 0-100
const marking = ref(false)
let pressTimer = null
let pressStartAt = 0
let pressTarget = null // 按下时锁定的目标 {id, occurrence_date}
let pressStartPos = null

function cancelPress() {
  pressing.value = false
  pressProgress.value = 0
  pressTarget = null
  pressStartPos = null
  if (pressTimer) clearInterval(pressTimer)
  pressTimer = null
}

function onPressStart(event) {
  if (marking.value || !current.value) return
  if (event && event.preventDefault) event.preventDefault()
  // 按下即锁定目标：长按期间 5 秒轮询整体替换数组也不会标错条
  pressTarget = { id: current.value.id, occurrence_date: current.value.occurrence_date }
  const touch = event && event.touches && event.touches[0]
  pressStartPos = touch ? { x: touch.clientX, y: touch.clientY } : null
  pressing.value = true
  pressStartAt = Date.now()
  pressProgress.value = 0
  if (pressTimer) clearInterval(pressTimer)
  pressTimer = setInterval(() => {
    const elapsed = Date.now() - pressStartAt
    pressProgress.value = Math.min(100, Math.round(elapsed / 10))
    if (elapsed >= 1000) {
      const target = pressTarget
      cancelPress()
      // 目标已被同步移除/清空则不标记（也避免读 null 抛错）
      if (!target || !reminders.value.some(r => r.id === target.id)) return
      marking.value = true
      // 成功本地立即移除该条（markRead 内处理），签名保留旧值等下轮同步校正；
      // 失败 markRead 内 toast。全部读完后父视图恢复显示日期。
      sync.markRead({ type: 'reminder', id: target.id, occurrence_date: target.occurrence_date }).then(() => {
        marking.value = false
        startRotate() // 重置轮播相位，下一条完整显示 18 秒
      })
    }
  }, 50)
}

// 手指滑出提醒行（位移超阈值）取消长按，避免滑走还触发已读
function onTouchMove(event) {
  if (!pressing.value || !pressStartPos) return
  const touch = event && event.touches && event.touches[0]
  if (!touch) return
  if (Math.abs(touch.clientX - pressStartPos.x) > 24
    || Math.abs(touch.clientY - pressStartPos.y) > 24) {
    cancelPress()
  }
}

onMounted(() => {
  startRotate()
  minuteTimer = setInterval(() => { minuteTick.value = Date.now() }, 60000)
})
onUnmounted(() => {
  if (rotateTimer) clearInterval(rotateTimer)
  if (minuteTimer) clearInterval(minuteTimer)
  cancelPress()
})
</script>

<template>
  <div
    v-if="current"
    class="reminder-line"
    :class="props.variant"
    @touchstart="onPressStart"
    @touchmove="onTouchMove"
    @touchend="cancelPress"
    @touchcancel="cancelPress"
    @mousedown="onPressStart"
    @mouseup="cancelPress"
    @mouseleave="cancelPress"
  >
    <!-- 多条切换向上翻（旧条上移出、新条自下方上移进入，同 Digit 上推感觉）；
         单条禁用动画。计数随文字走，位置相对文字不变。 -->
    <div class="reminder-window">
      <transition name="reminder-roll" :css="reminders.length > 1">
        <div :key="current.id" class="reminder-text">
          {{ marking ? '正在标记已读…' : text }}
          <span v-if="reminders.length > 1" class="reminder-count">{{ displayIndex + 1 }}/{{ reminders.length }}</span>
        </div>
      </transition>
    </div>
    <div class="press-track">
      <div class="press-bar" :style="{ width: `${pressProgress}%` }" />
    </div>
  </div>
</template>

<style scoped>
.reminder-line {
  display: -webkit-box;
  display: -webkit-flex;
  display: flex;
  -webkit-box-orient: vertical;
  -webkit-box-direction: normal;
  -webkit-flex-direction: column;
  flex-direction: column;
  -webkit-box-align: center;
  -webkit-align-items: center;
  align-items: center;
  -webkit-box-pack: center;
  -webkit-justify-content: center;
  justify-content: center;
  width: 100%;
  -webkit-touch-callout: none;
  -webkit-user-select: none;
  user-select: none;
}

/* 主视图：占原日期区高度（大日 16vh 行高 1.1），防布局跳动；
   字号与日期行（星期/农历 6vh）一致 */
.reminder-line.normal {
  min-height: 17.6vh;
}

.reminder-line.normal .reminder-text {
  font-size: 6vh;
  letter-spacing: 0.1em;
}

/* 紧凑视图：占右侧日期块高度，右栏较窄，字号取月份/星期（8vh）与农历（4vh）之间，
   允许换行居中，避免长文案溢出右栏 */
.reminder-line.compact {
  /* 与紧凑日期块等高：26（日）+3+8（月/星期）+3+4（农历）= 44vh */
  min-height: 44vh;
  margin-bottom: 4vh;
  padding: 0 1vw;
  -webkit-box-sizing: border-box;
  box-sizing: border-box;
}

.reminder-line.compact .reminder-text {
  font-size: 5.5vh;
  letter-spacing: 0.05em;
  white-space: normal;
  word-break: break-word;
}

.reminder-text {
  color: #ffd60a;
  font-weight: 700;
  line-height: 1.2;
  text-align: center;
  max-width: 100%;
  /* 主视图单行：长标题截断省略，不撑破布局 */
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.reminder-count {
  font-size: 0.55em;
  font-weight: 400;
  color: rgba(255, 214, 10, 0.6);
  margin-left: 0.4em;
}

/* 向上翻窗口：裁掉移出/进入的文字；外层等高容器保证不跳布局 */
.reminder-window {
  position: relative;
  width: 100%;
  overflow: hidden;
}

.reminder-window .reminder-text {
  width: 100%;
  -webkit-box-sizing: border-box;
  box-sizing: border-box;
}

/* 与 Digit.vue 上推同曲线同量级时长（0.8s）；iOS 9 带 -webkit- 前缀 */
.reminder-roll-enter-active,
.reminder-roll-leave-active {
  -webkit-transition: -webkit-transform 0.8s cubic-bezier(0.18, 0.18, 0.43, 1.34);
  transition: transform 0.8s cubic-bezier(0.18, 0.18, 0.43, 1.34);
}

/* 离开条绝对定位不占高，进入条在流内定高，窗口高度不跳 */
.reminder-roll-leave-active {
  position: absolute;
  top: 0;
  left: 0;
}

.reminder-roll-enter {
  -webkit-transform: translateY(100%);
  transform: translateY(100%);
}

.reminder-roll-enter-to,
.reminder-roll-leave {
  -webkit-transform: translateY(0);
  transform: translateY(0);
}

.reminder-roll-leave-to {
  -webkit-transform: translateY(-100%);
  transform: translateY(-100%);
}

.press-track {
  width: 60%;
  max-width: 60vw;
  height: 0.6vh;
  margin-top: 1.2vh;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 0.3vh;
  overflow: hidden;
}

.press-bar {
  height: 100%;
  background: #30d158;
}
</style>
