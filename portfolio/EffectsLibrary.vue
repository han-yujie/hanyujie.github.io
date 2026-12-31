<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref, watch, nextTick } from 'vue'
import { EFFECTS, MOTION_CATS, DECADES, CHAPTERS } from './effects-data.js'
let MOTION_PACKS = {}

const PAGE_SIZE = 24
const lib = ref('motion')
const cat = ref(0)
const sub = ref(-1)
const atlasCat = ref('1870s')
const page = ref(1)
const query = ref('')
const globalLang = ref('zh')
const paused = ref(false)
const cardLang = reactive({})
const copiedId = ref('')
const flipped = reactive({})
function flipCard(c,e){ if(e.target.closest('button') || e.target.closest('.fx-prompt')) return; flipped[c.id]=!flipped[c.id] }
const copiedDetailId = ref('')
async function copyDetail(c){ try{ await navigator.clipboard.writeText(c.detail) }catch{ const ta=document.createElement('textarea'); ta.value=c.detail; document.body.appendChild(ta); ta.select(); document.execCommand('copy'); ta.remove() } copiedDetailId.value=c.id; setTimeout(()=>{ if(copiedDetailId.value===c.id) copiedDetailId.value='' },1500) }

const searching = computed(() => query.value.trim().length > 0)

const filtered = computed(() => {
  const q = query.value.trim().toLowerCase()
  return EFFECTS.filter((c) => {
    if (searching.value) {
      return (c.zh + ' ' + c.en + ' ' + c.no + ' ' + c.tags.join(' ') + ' ' + c.eye).toLowerCase().includes(q)
    }
    if (c.lib !== lib.value) return false
    if (lib.value === 'motion') return c.cat === cat.value && (sub.value === -1 || c.sub === sub.value)
    return c.cat === atlasCat.value
  })
})
const pageCount = computed(() => Math.max(1, Math.ceil(filtered.value.length / PAGE_SIZE)))
const pageItems = computed(() => filtered.value.slice((page.value - 1) * PAGE_SIZE, page.value * PAGE_SIZE))
const crumb = computed(() => {
  if (searching.value) return `搜索「${query.value.trim()}」，共 ${filtered.value.length} 张`
  if (lib.value === 'motion') {
    const name = MOTION_CATS[cat.value][0] + (sub.value >= 0 ? ' / ' + MOTION_CATS[cat.value][2][sub.value] : '')
    return `动态效果库 / ${name}，共 ${filtered.value.length} 张`
  }
  return `视觉效果图鉴 / ${atlasCat.value}，共 ${filtered.value.length} 张`
})

function setLib(v) { lib.value = v; page.value = 1 }
function setCat(i) { cat.value = i; sub.value = -1; page.value = 1 }
function setSub(i) { sub.value = i; page.value = 1 }
function setAtlasCat(v) { atlasCat.value = v; page.value = 1 }
function langOf(c) { return cardLang[c.id] || 'zh' }
function setCardLang(c, l) { cardLang[c.id] = l }
function setGlobalLang(l) { globalLang.value = l; for (const k in cardLang) delete cardLang[k] }
function promptOf(c) { return langOf(c) === 'zh' ? c.pzh : c.pen }
async function copyPrompt(c) {
  const text = promptOf(c)
  try { await navigator.clipboard.writeText(text) } catch {
    const ta = document.createElement('textarea')
    ta.value = text; document.body.appendChild(ta); ta.select()
    document.execCommand('copy'); ta.remove()
  }
  copiedId.value = c.id
  setTimeout(() => { if (copiedId.value === c.id) copiedId.value = '' }, 1500)
}

/* ---- motion canvas playback: only visible cards, one shared rAF ---- */
const visible = new Set()
let raf = 0
let observer = null
const t0 = typeof performance !== 'undefined' ? performance.now() : 0
function draw() {
  raf = requestAnimationFrame(draw)
  if (paused.value || document.hidden) return
  const now = (performance.now() - t0) / 1000
  for (const el of visible) {
    const pack = el.dataset.pack
    const idx = Number(el.dataset.idx)
    const cycle = Number(el.dataset.cycle)
    const cell = MOTION_PACKS[pack] && MOTION_PACKS[pack][idx]
    if (!cell) continue
    const k = el.getContext('2d')
    const u = now % cycle
    k.setTransform(1, 0, 0, 1, 0, 0)
    k.clearRect(0, 0, el.width, el.height)
    k.save()
    try { cell(k, el.width, el.height, u) } catch { /* keep other cards running */ }
    k.restore()
  }
}
function observeCanvases() {
  if (!observer) return
  document.querySelectorAll('canvas.fx-canvas').forEach((el) => observer.observe(el))
}
onMounted(async () => {
  try { MOTION_PACKS = (await import('./motion-cells.js')).MOTION_PACKS } catch { MOTION_PACKS = {} }
  observer = new IntersectionObserver((entries) => {
    for (const e of entries) {
      if (e.isIntersecting) visible.add(e.target)
      else visible.delete(e.target)
    }
  }, { rootMargin: '120px' })
  if (window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches) paused.value = true
  observeCanvases()
  raf = requestAnimationFrame(draw)
})
onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  if (observer) observer.disconnect()
  visible.clear()
})
watch(pageItems, async () => { await nextTick(); visible.clear(); observeCanvases() })
watch(query, () => { page.value = 1 })
</script>

<template>
  <div class="fx-page">
    <header class="fx-head">
      <h1>效果库</h1>
      <p>动效、运镜、UI、网页特效、摄影风格、画风、图表，以及两百年的视觉效果与机器视觉算法——每条效果一张卡，上面看样例，下面抄提示词，中英文一键切换。</p>
    </header>

    <div class="fx-libs">
      <button class="fx-lib" :class="{ on: lib === 'motion' }" @click="setLib('motion')">
        <b>动态效果库 · 264</b>
        <p>动效图形 / 镜头运动 / UI 组件 / 落地页 / 摄影 / 画风 / 图表，样例真实播放</p>
      </button>
      <button class="fx-lib" :class="{ on: lib === 'atlas' }" @click="setLib('atlas')">
        <b>视觉效果图鉴 · 527</b>
        <p>历史效果 333（1820s–2020s）+ 机器效果 194（边缘、遮罩、印刷、故障、AI 管线）</p>
      </button>
    </div>

    <div class="fx-toolbar">
      <label class="fx-search">⌕<input v-model="query" placeholder="搜索效果：中文名 / 英文名 / 编号 / 标签" /></label>
      <button class="fx-btn" @click="paused = !paused">{{ paused ? '▶ 播放全部动画' : '⏸ 暂停全部动画' }}</button>
    </div>

    <template v-if="lib === 'motion'">
      <div class="fx-chips">
        <button v-for="(c, i) in MOTION_CATS" :key="c[0]" class="fx-chip" :class="{ on: i === cat }" @click="setCat(i)">{{ c[0] }} <b>{{ c[1] }}</b></button>
      </div>
      <div class="fx-chips">
        <button class="fx-chip" :class="{ on: sub === -1 }" @click="setSub(-1)">全部 <b>24</b></button>
        <button v-for="(s, i) in MOTION_CATS[cat][2]" :key="s" class="fx-chip" :class="{ on: i === sub }" @click="setSub(i)">{{ s }} <b>8</b></button>
      </div>
    </template>
    <template v-else>
      <div class="fx-chips">
        <button v-for="d in DECADES" :key="d[0]" class="fx-chip" :class="{ on: d[0] === atlasCat }" @click="setAtlasCat(d[0])">{{ d[0] }} <b>{{ d[1] }}</b></button>
      </div>
      <div class="fx-chips">
        <button v-for="d in CHAPTERS" :key="d[0]" class="fx-chip" :class="{ on: d[0] === atlasCat }" @click="setAtlasCat(d[0])">{{ d[0] }} <b>{{ d[1] }}</b></button>
      </div>
    </template>

    <p class="fx-crumb">{{ crumb }}<span v-if="pageCount > 1">，第 {{ page }} / {{ pageCount }} 页（每页 24）</span></p>

    <div class="fx-grid">
      <article v-for="c in pageItems" :key="c.id" class="fx-flip" :class="{ on: flipped[c.id] }" @click="flipCard(c,$event)" @mouseleave="flipped[c.id]=false">
        <div class="fx-inner">
          <div class="fx-face fx-front">
            <div class="fx-media" :class="{ motion: c.lib === 'motion' }">
              <span v-if="c.no" class="fx-badge">{{ c.no }}</span>
              <canvas v-if="c.lib === 'motion'" class="fx-canvas" :width="c.w" :height="c.h"
                :data-pack="c.pack" :data-idx="c.idx" :data-cycle="c.cycle" :aria-label="c.zh + '动态样例'"></canvas>
              <img v-else :src="c.image" :alt="c.zh + '样例'" loading="lazy" />
            </div>
            <div class="fx-body">
              <span class="fx-eyebrow">{{ c.eye }}</span>
              <h2>{{ c.zh }}</h2>
              <div class="fx-en">{{ c.en }} · {{ c.mean }}</div>
              <div class="fx-prow"><span>{{ langOf(c) === 'zh' ? '提示词' : 'PROMPT' }}</span>
                <div class="fx-seg sm">
                  <button :class="{ on: langOf(c) === 'zh' }" @click="setCardLang(c, 'zh')">中文</button>
                  <button :class="{ on: langOf(c) === 'en' }" @click="setCardLang(c, 'en')">EN</button>
                </div>
              </div>
              <div class="fx-prompt">{{ promptOf(c) }}</div>
              <div class="fx-tags"><span v-for="t in (c.tagsZh || c.tags)" :key="t">{{ t }}</span></div>
              <button class="fx-copy" @click="copyPrompt(c)">{{ copiedId === c.id ? '已复制 ✓' : '一键复制' + (langOf(c) === 'zh' ? '中文' : '英文') + '提示词' }}</button>
            </div>
          </div>
          <div class="fx-face fx-back">
            <button class="fx-copy-detail" :title="copiedDetailId === c.id ? '已复制' : '复制详情'" @click="copyDetail(c)">{{ copiedDetailId === c.id ? '✓' : '⧉' }}</button>
            <span class="fx-eyebrow">{{ c.eye }} {{ c.no }}</span>
            <h2>{{ c.zh }} · 详情</h2>
            <div class="fx-en">{{ c.en }}</div>
            <div class="fx-back-detail">{{ langOf(c) === 'zh' ? c.detail : (c.detailEn || c.detail) }}</div>
          </div>
        </div>
      </article>
    </div>
    <p v-if="!pageItems.length" class="fx-empty">没有匹配的效果，换个关键词试试。</p>

    <div v-if="pageCount > 1" class="fx-pager">
      <button :disabled="page === 1" @click="page--">上一页</button>
      <button v-for="p in pageCount" :key="p" :class="{ on: p === page }" @click="page = p">{{ p }}</button>
      <button :disabled="page === pageCount" @click="page++">下一页</button>
    </div>


    <p class="fx-license">动态样例代码采用 MIT 许可，许可声明保留于此。</p>
  </div>
</template>

<style scoped>
.fx-page { width: min(var(--page-width), 100%); margin-inline: auto; }
.fx-head { max-width: 720px; margin-bottom: 30px; }
.fx-head h1 { margin: 0; font-size: 34px; line-height: 1.25; }
.fx-head p { margin: 12px 0 0; color: var(--text-sub); font-size: 15px; line-height: 1.8; }
.fx-libs { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 18px; }
.fx-lib { text-align: left; padding: 20px 22px; border: 1px solid var(--border-soft); border-radius: var(--radius-card); background: var(--bg-card); color: var(--text-main); cursor: pointer; transition: border-color var(--transition-smooth); }
.fx-lib b { font-family: var(--font-display); font-size: 22px; font-weight: 600; }
.fx-lib p { margin: 6px 0 0; color: var(--text-sub); font-size: 14px; line-height: 1.6; }
.fx-lib.on { background: var(--brand-main); border-color: var(--brand-main); color: #fff; }
.fx-lib.on p { color: rgba(255, 255, 255, .82); }
.fx-toolbar { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; margin-bottom: 6px; }
.fx-search { flex: 1; min-width: 240px; display: flex; align-items: center; gap: 8px; padding: 0 14px; border: 1px solid var(--border-soft); border-radius: 12px; background: var(--bg-card); color: var(--text-muted); }
.fx-search input { flex: 1; border: 0; outline: 0; background: none; padding: 13px 0; font-size: 15px; color: var(--text-main); }
.fx-seg { display: flex; border: 1px solid var(--border-soft); border-radius: 999px; overflow: hidden; background: var(--bg-card); }
.fx-seg button { border: 0; background: none; padding: 10px 16px; cursor: pointer; font-size: 14px; color: var(--text-sub); }
.fx-seg button.on { background: var(--brand-main); color: #fff; font-weight: 700; }
.fx-seg.sm button { padding: 4px 13px; font-size: 12px; line-height: 1.2; white-space: nowrap; } .fx-seg.sm { border-radius: 999px; }
.fx-btn { border: 1px solid var(--border-soft); background: var(--bg-card); color: var(--text-main); border-radius: 999px; padding: 10px 18px; cursor: pointer; font-size: 14px; }
.fx-chips { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
.fx-chip { padding: 8px 14px; border: 1px solid var(--border-soft); border-radius: 999px; background: var(--bg-card); color: var(--text-main); cursor: pointer; font-size: 14px; }
.fx-chip b { color: var(--brand-main); }
.fx-chip.on { background: var(--brand-main); border-color: var(--brand-main); color: #fff; }
.fx-chip.on b { color: #ffd9a8; }
.fx-crumb { margin: 20px 0 0; color: var(--text-sub); font-size: 14px; }
.fx-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 22px; margin-top: 16px; }
.fx-card { cursor: pointer; display: flex; min-width: 0; flex-direction: column; overflow: hidden; border: 1px solid var(--border-soft); border-radius: var(--radius-card); background: var(--bg-card); transition: transform var(--transition-smooth), border-color var(--transition-smooth), box-shadow var(--transition-smooth); }
.fx-card:hover { border-color: var(--border-strong); box-shadow: var(--shadow-card); transform: translateY(-4px); }
.fx-media { position: relative; aspect-ratio: 21 / 9; overflow: hidden; border-bottom: 1px solid var(--border-soft); background: var(--bg-soft); }
.fx-media img { width: 100%; height: 100%; object-fit: cover; display: block; }
.fx-canvas { width: 100%; height: 100%; object-fit: contain; display: block; }
.fx-badge { position: absolute; top: 12px; left: 12px; z-index: 2; padding: 4px 10px; border-radius: 999px; background: rgba(30, 22, 14, .72); color: #fff; font-size: 12px; }
.fx-body { display: flex; flex: 1; flex-direction: column; padding: 14px 16px 16px; }
.fx-eyebrow { margin-bottom: 9px; color: var(--brand-main); font-size: 11px; font-weight: 700; letter-spacing: .08em; }
.fx-body h2 { margin: 0; color: var(--text-main); font-family: var(--font-display); font-size: 21px; font-weight: 600; line-height: 1.5; letter-spacing: -0.02em; overflow-wrap: anywhere; }
.fx-en { margin-top: 2px; color: var(--text-muted); font-size: 13px; overflow-wrap: anywhere; }
.fx-mean { margin: 8px 0 0; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; color: var(--text-sub); font-size: 14px; line-height: 1.7; overflow-wrap: anywhere; }
.fx-prow { display: flex; justify-content: space-between; align-items: center; margin-top: 10px; }
.fx-prow span { font-size: 11px; letter-spacing: .12em; color: var(--text-muted); font-weight: 700; }
.fx-prompt { height: 62px; overflow-y: auto; margin-top: 10px; padding: 12px; border: 1px solid var(--border-soft); border-radius: 12px; background: var(--bg-soft); color: var(--text-main); font-size: 13px; line-height: 1.65; overflow-wrap: anywhere; white-space: pre-wrap; }
.fx-tags { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 10px; }
.fx-tags span { padding: 6px 9px; border: 1px solid var(--border-soft); border-radius: 7px; background: var(--bg-soft); color: var(--text-sub); font-size: 11px; font-weight: 600; line-height: 1; }
.fx-detail-btn { margin-top: 12px; padding: 9px; border: 1px solid var(--border-soft); border-radius: 10px; background: transparent; color: var(--brand-main); cursor: pointer; font-size: 13px; font-weight: 700; }
.fx-detail { max-height: 320px; overflow-y: auto; margin-top: 10px; padding: 12px; border-radius: 12px; background: var(--bg-soft); color: var(--text-sub); font-size: 13px; line-height: 1.75; white-space: pre-wrap; overflow-wrap: anywhere; }
.fx-copy { margin-top: 12px; padding: 10px; border: 0; border-radius: 12px; background: var(--brand-main); color: #fff; cursor: pointer; font-size: 14px; font-weight: 700; }
.fx-copy:hover { filter: brightness(1.08); }
.fx-empty { margin-top: 24px; color: var(--text-muted); }
.fx-pager { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; align-items: center; margin-top: 34px; }
.fx-pager button { min-width: 42px; padding: 10px 14px; border: 1px solid var(--border-soft); border-radius: 10px; background: var(--bg-card); color: var(--text-main); cursor: pointer; font-size: 14px; }
.fx-pager button.on { background: var(--brand-main); border-color: var(--brand-main); color: #fff; font-weight: 700; }
.fx-pager button:disabled { opacity: .45; cursor: default; }
.fx-license { margin-top: 40px; text-align: center; color: var(--text-muted); font-size: 12px; }

.fx-more { margin-top: 10px; color: var(--brand-main); font-size: 13px; font-weight: 700; }
.fx-overlay { position: fixed; inset: 0; z-index: 100; display: flex; align-items: center; justify-content: center; padding: 20px; background: rgba(0,0,0,.62); }
.fx-modal { position: relative; width: min(760px, 100%); max-height: 90vh; overflow-y: auto; border-radius: var(--radius-card); background: var(--bg-card); color: var(--text-main); }
.fx-close { position: absolute; top: 12px; right: 12px; z-index: 2; width: 36px; height: 36px; border: 0; border-radius: 999px; background: rgba(30,22,14,.72); color: #fff; cursor: pointer; font-size: 15px; }
.fx-modal-media { aspect-ratio: 21 / 9; overflow: hidden; background: var(--bg-soft); }
.fx-modal-media img { width: 100%; height: 100%; object-fit: cover; display: block; }
.fx-modal-body { display: flex; flex-direction: column; padding: 22px 26px 26px; }
.fx-modal-body h2 { margin: 0; font-family: var(--font-display); font-size: 28px; font-weight: 600; }
.fx-modal-detail { margin-top: 16px; color: var(--text-sub); font-size: 14px; line-height: 1.85; white-space: pre-wrap; overflow-wrap: anywhere; }
.fx-modal-prompt { margin-top: 10px; padding: 14px; border: 1px solid var(--border-soft); border-radius: 12px; background: var(--bg-soft); font-size: 13px; line-height: 1.7; white-space: pre-wrap; overflow-wrap: anywhere; }

.fx-flip { perspective: 1200px; height: 424px; cursor: pointer; }
.fx-inner { position: relative; width: 100%; height: 100%; transition: transform .55s cubic-bezier(.4,.1,.2,1); transform-style: preserve-3d; will-change: transform; transform: translateZ(0); }
.fx-flip.on .fx-inner { transform: rotateY(180deg) translateZ(0); }
.fx-face { position: absolute; inset: 0; display: flex; flex-direction: column; overflow: hidden; backface-visibility: hidden; -webkit-backface-visibility: hidden; transform: translateZ(0); border: 1px solid var(--border-soft); border-radius: var(--radius-card); background: var(--bg-card); }
.fx-back { transform: rotateY(180deg) translateZ(0); padding: 18px 20px; overflow-y: auto; }
.fx-back h2 { margin: 0 84px 0 0; font-family: var(--font-display); font-size: 21px; font-weight: 600; }
.fx-back-detail { flex: 1; margin-top: 12px; color: var(--text-sub); font-size: 13px; line-height: 1.8; white-space: pre-wrap; overflow-wrap: anywhere; }
.fx-copy-detail { position: absolute; top: 12px; right: 12px; width: 30px; height: 30px; padding: 0; border: 0; background: none; color: var(--brand-main); cursor: pointer; font-size: 18px; line-height: 1; }
.fx-prompt { height: 92px; flex: none; } .fx-copy { margin-top: 10px; } .fx-tags { height: 52px; overflow: hidden; }
.fx-media.motion { aspect-ratio: 539 / 208; }
@media (max-width: 1100px) { .fx-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
@media (max-width: 640px) {
  .fx-head h1 { font-size: 28px; }
  .fx-libs { grid-template-columns: 1fr; }
  .fx-grid { grid-template-columns: 1fr; }
  .fx-body { padding: 16px 18px 18px; }
  .fx-body h2 { min-height: 0; font-size: 21px; }
}
</style>
