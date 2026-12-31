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
const selected = reactive({}); const selList = computed(() => EFFECTS.filter(c => selected[c.id])); const trayOpen = ref(false); const modal = ref(null); const modalClosing = ref(false)
function stepModal(d){ const list = filtered.value; const i = list.findIndex(c => c.id === modal.value.id); const n = list[(i + d + list.length) % list.length]; if (n) modal.value = n }
function closeModal(){ modalClosing.value = true; setTimeout(() => { modal.value = null; modalClosing.value = false }, 300) }
function toggleSel(c){ selected[c.id] = !selected[c.id] }
async function copyText(text){ try{ await navigator.clipboard.writeText(text) }catch{ const ta=document.createElement('textarea'); ta.value=text; document.body.appendChild(ta); ta.select(); document.execCommand('copy'); ta.remove() } }
const copiedAll = ref(false)
async function copyAll(){ if(!selList.value.length) return; await copyText(selList.value.map(c=>c.full).join('\n\n---\n\n')); copiedAll.value=true; setTimeout(()=>copiedAll.value=false,1500) }
const copiedModal = ref('')
const copiedInstall = ref('')
async function copyInstall(kind){ await copyText(kind==='cmd' ? 'npx skills add showheyohtaki/motion-prompt' : '请阅读 https://github.com/showheyohtaki/motion-prompt 并在此环境中安装 motion-prompt 技能。安装完成后，请用三行文字告诉我如何使用它。'); copiedInstall.value=kind; setTimeout(()=>copiedInstall.value='',1500) }
async function copyModal(kind){ if(!modal.value) return; await copyText(kind==='code' ? (modal.value.code||'') : modal.value.fullZh); copiedModal.value=kind; setTimeout(()=>copiedModal.value='',1500) }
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
onBeforeUnmount(() => { document.body.style.overflow = ''
  cancelAnimationFrame(raf)
  if (observer) observer.disconnect()
  visible.clear()
})
watch(pageItems, async () => { await nextTick(); visible.clear(); observeCanvases() })
watch(query, () => { page.value = 1 })
function onEsc(e){ if(e.key==='Escape' && modal.value) closeModal() }
watch(modal, async (v) => { document.body.style.overflow = v ? 'hidden' : ''; if(v) window.addEventListener('keydown', onEsc); else window.removeEventListener('keydown', onEsc); await nextTick(); observeCanvases() })
</script>

<template>
  <div class="fx-page">
    <header class="fx-head"><h1>效果库</h1><p class="fx-subtitle">264 个名称，涵盖动态图形、摄影、UI 组件、落地页、摄影、艺术风格以及幻灯片图表等领域，每个名称都附有动态示例。复制提示，即可获得相应的动态规范和参考实现。另有 527 个视觉效果，见图鉴。</p></header>
    <div class="fx-libs">
      <button class="fx-lib" :class="{ on: lib === 'motion' }" @click="setLib('motion')"><b>动态效果库 · 264</b></button>
      <button class="fx-lib" :class="{ on: lib === 'atlas' }" @click="setLib('atlas')"><b>视觉效果图鉴 · 527</b></button>
    </div>

    <div v-if="lib === 'motion'" class="fx-install">
      <div class="fx-ibox"><h3>安装为一项技能</h3>
        <p>在终端中运行此命令。之后，对你的 AI 说“打开动作提示库”，就会打开这个图库。选择你想要的动作提示，然后点击“发送到 AI”。</p>
        <div class="fx-code"><span>npx skills add showheyohtaki/motion-prompt</span><button @click="copyInstall('cmd')">{{ copiedInstall==='cmd' ? '已复制 ✓' : '复制' }}</button></div>
      </div>
      <div class="fx-ibox"><h3>使用提示进行安装</h3>
        <p>将以下文本粘贴到 Claude Code 或 Codex 中。人工智能会安装该技能并告诉你如何使用它。</p>
        <div class="fx-code"><span>请阅读 https://github.com/showheyohtaki/motion-prompt 并在此环境中安装 motion-prompt 技能。安装完成后，请用三行文字告诉我如何使用它。</span><button @click="copyInstall('txt')">{{ copiedInstall==='txt' ? '已复制 ✓' : '复制' }}</button></div>
      </div>
    </div>
    <div class="fx-toolbar">
      <label class="fx-search">⌕<input v-model="query" placeholder="搜索效果：中文名 / 英文名 / 编号 / 标签" /></label>
      <button class="fx-btn" @click="paused = !paused">{{ paused ? '▶ 播放' : '⏸ 暂停' }}</button>
    </div>
    <template v-if="lib === 'motion'">
      <div class="fx-chips"><button v-for="(c,i) in MOTION_CATS" :key="c[0]" class="fx-chip" :class="{on:i===cat}" @click="setCat(i)">{{ c[0] }} <b>{{ c[1] }}</b></button></div>
      <div class="fx-chips"><button class="fx-chip" :class="{on:sub===-1}" @click="setSub(-1)">全部 <b>24</b></button>
      <button v-for="(s,i) in MOTION_CATS[cat][2]" :key="s" class="fx-chip" :class="{on:i===sub}" @click="setSub(i)">{{ s }} <b>8</b></button></div>
    </template>
    <template v-else>
      <div class="fx-chips"><button v-for="d in DECADES" :key="d[0]" class="fx-chip" :class="{on:d[0]===atlasCat}" @click="setAtlasCat(d[0])">{{ d[0] }} <b>{{ d[1] }}</b></button></div>
      <div class="fx-chips"><button v-for="d in CHAPTERS" :key="d[0]" class="fx-chip" :class="{on:d[0]===atlasCat}" @click="setAtlasCat(d[0])">{{ d[0] }} <b>{{ d[1] }}</b></button></div>
    </template>
    <p class="fx-crumb">{{ crumb }}</p>
    <div class="fx-grid">
      <article v-for="c in pageItems" :key="c.id" class="fx-card" :class="{sel:selected[c.id]}" @click="modal=c">
        <div class="fx-media">
          <button class="fx-pick" @click.stop="toggleSel(c)"><span class="fx-box">{{ selected[c.id] ? '✓' : '' }}</span>{{ selected[c.id] ? '已选' : '选择' }}</button>
          <canvas v-if="c.lib==='motion'" class="fx-canvas" :width="c.w" :height="c.h" :data-pack="c.pack" :data-idx="c.idx" :data-cycle="c.cycle"></canvas>
          <img v-else :src="c.image" :alt="c.en" loading="lazy" />
        </div>
        <div class="fx-meta"><span class="fx-num">{{ c.no || c.cat }}</span><span><div class="fx-name">{{ c.zh }}</div><div class="fx-sub">{{ c.en }}</div></span></div>
      </article>
    </div>
    <div v-if="pageCount>1" class="fx-pager">
      <button :disabled="page===1" @click="page--">‹</button>
      <button v-for="n in pageCount" :key="n" :class="{on:n===page}" @click="page=n">{{ n }}</button>
      <button :disabled="page===pageCount" @click="page++">›</button>
    </div>
    <div class="fx-tray">
      <div class="fx-trayhead">
        <button class="fx-toggle" @click="trayOpen=!trayOpen">已选择 {{ selList.length }} 个 {{ trayOpen ? '⌃' : '⌄' }}</button>
        <span class="fx-sp"></span>
        <button class="fx-copyall" @click="copyAll">{{ copiedAll ? '已复制 ✓' : '复制精选' }}</button>
      </div>
      <div v-if="trayOpen" class="fx-selchips">
        <span v-for="(c,i) in selList" :key="c.id" class="fx-selchip">{{ i+1 }}　{{ c.no }} {{ c.zh }}<button @click="toggleSel(c)">✕</button></span>
      </div>
    </div>
    <div v-if="modal" class="fx-overlay" :class="{closing:modalClosing}" @click.self="closeModal">
      <div class="fx-modal">
        <div class="fx-mhead"><b>{{ modal.no }}</b><span>{{ modal.eye }}</span><span class="fx-sp"></span>
          <button class="fx-hbtn" @click="paused = !paused">{{ paused ? '▶' : '⏸' }}</button>
          <button class="fx-hbtn" @click="stepModal(-1)">‹</button>
          <button class="fx-hbtn" @click="stepModal(1)">›</button>
          <button class="fx-hbtn" @click="closeModal">✕</button>
        </div>
        <div class="fx-cols">
          <div>
            <div class="fx-mmedia">
              <canvas v-if="modal.lib==='motion'" class="fx-canvas" :width="modal.w" :height="modal.h" :data-pack="modal.pack" :data-idx="modal.idx" :data-cycle="modal.cycle"></canvas>
              <img v-else :src="modal.image" :alt="modal.en" />
            </div>
            <h2>{{ modal.zh }}</h2>
            <div class="fx-sub"><span v-if="modal.lib==='motion'">{{ modal.ja }} · {{ modal.w }}×{{ modal.h }} px，{{ modal.cycle }} s 循环</span><span v-else>{{ modal.en }}</span></div>
            <p class="fx-mean">{{ modal.mean }}</p>
            <template v-if="modal.lib==='motion'">
              <p class="fx-txt">{{ modal.summaryZh }}</p>
              <div class="fx-lbl">如何向 AI 提问</div><div class="fx-ask">{{ modal.pzh }}</div>
              <div class="fx-lbl">动态规格</div><ul class="fx-spec"><li v-for="t in modal.specZh" :key="t">{{ t }}</li></ul>
              <div class="fx-lbl">用途</div><p class="fx-txt">{{ modal.useZh }}</p>
            </template>
            <div v-else class="fx-detail">{{ modal.detail }}</div>
          </div>
          <div>
            <button class="fx-big fx-picked" :class="{on:selected[modal.id]}" @click="toggleSel(modal)">{{ selected[modal.id] ? '☑ 已选' : '☐ 选择' }}</button>
            <button class="fx-big fx-copyp" @click="copyModal('prompt')">{{ copiedModal==='prompt' ? '已复制 ✓' : '复制提示词' }}</button>
            <button v-if="modal.lib==='motion'" class="fx-big fx-copyc" @click="copyModal('code')">{{ copiedModal==='code' ? '已复制 ✓' : '复制代码' }}</button>
            <div class="fx-pbox">{{ modal.fullZh }}</div>
            <template v-if="modal.lib==='motion'">
              <details class="fx-viewcode"><summary>▶ 查看代码</summary><pre>{{ modal.code }}</pre></details>
              <div class="fx-links">
                <a :href="'https://showheyohtaki.github.io/motion-prompt/api/v1/kit/' + modal.pack + '.js'" target="_blank" rel="noopener">共享辅助代码（kit/{{ modal.pack }}.js）</a>
                <a :href="'https://showheyohtaki.github.io/motion-prompt/api/v1/en/e/' + modal.no.slice(1) + '.txt'" target="_blank" rel="noopener">带规格的代码（{{ modal.no.slice(1) }}.txt）</a>
              </div>
            </template>
          </div>
        </div>
      </div>
    </div>
    <p class="fx-foot">动态样例代码采用 MIT 许可，许可声明保留于此。</p>
  </div>
</template>

<style scoped>
.fx-page{width:min(var(--page-width),100%);margin:0 auto;padding:24px 0 110px;color:var(--text-main)}
.fx-head h1{font-size:34px;margin:0 0 8px}.fx-subtitle{color:var(--text-muted);font-size:14px;line-height:1.8;margin:0 0 16px;max-width:860px}
.fx-libs{display:flex;gap:12px;margin-bottom:14px}.fx-lib{flex:1;padding:14px;border:1px solid var(--border-soft);border-radius:14px;background:var(--bg-card);cursor:pointer;color:var(--text-main)}
.fx-lib.on{background:var(--brand-main);color:#fff}
.fx-toolbar{display:flex;gap:10px;margin-bottom:12px}.fx-search{flex:1;display:flex;gap:8px;align-items:center;background:var(--bg-card);border:1px solid var(--border-soft);border-radius:12px;padding:11px 14px}
.fx-search input{flex:1;border:0;background:none;color:var(--text-main);outline:none}
.fx-btn{border:1px solid var(--border-soft);background:var(--bg-card);border-radius:999px;padding:10px 16px;cursor:pointer;color:var(--text-main)}
.fx-chips{display:flex;flex-wrap:wrap;gap:7px;margin-bottom:8px}
.fx-chip{border:1px solid var(--border-soft);background:var(--bg-card);color:var(--text-main);border-radius:999px;padding:7px 12px;font-size:12px;cursor:pointer}
.fx-chip.on{background:var(--brand-main);color:#fff}.fx-crumb{color:var(--text-muted);font-size:12px;margin:10px 0 16px}
.fx-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:22px 18px}
@media(max-width:1100px){.fx-grid{grid-template-columns:repeat(3,1fr)}}
@media(max-width:760px){.fx-grid{grid-template-columns:repeat(2,1fr)}}
.fx-card{cursor:pointer;container-type:inline-size;min-width:0}
.fx-media{aspect-ratio:539/208;border-radius:12px;overflow:hidden;position:relative;background:#16264d;border:2px solid var(--border-soft);transition:border-color .2s}
.fx-card.sel .fx-media{border-color:var(--brand-main)}
.fx-media canvas,.fx-media img{width:100%;height:100%;display:block;object-fit:cover}
.fx-pick{position:absolute;top:3cqw;right:3cqw;z-index:3;background:rgba(0,0,0,.72);color:#fff;border:0;border-radius:999px;padding:2.2cqw 4.5cqw;font-size:4.6cqw;cursor:pointer;display:flex;gap:2cqw;align-items:center;line-height:1}
.fx-box{width:5cqw;height:5cqw;border:.6cqw solid #fff;border-radius:1.4cqw;display:inline-flex;align-items:center;justify-content:center;font-size:4cqw;flex:none}
.fx-card.sel .fx-pick{background:var(--brand-main)}
.fx-meta{display:flex;gap:10px;margin-top:10px}.fx-num{color:var(--text-muted);font-size:12px;padding-top:3px}
.fx-name{font-weight:700}.fx-sub{color:var(--text-muted);font-size:11px;margin-top:2px}
.fx-pager{display:flex;gap:6px;justify-content:center;margin:22px 0}
.fx-pager button{border:1px solid var(--border-soft);background:var(--bg-card);color:var(--text-main);border-radius:9px;padding:8px 13px;cursor:pointer}
.fx-pager button.on{background:var(--brand-main);color:#fff}
.fx-tray{position:fixed;left:50%;transform:translateX(-50%);bottom:0;width:min(var(--page-width),100%);background:var(--bg-card);color:var(--text-main);border:1px solid var(--border-soft);border-bottom:0;padding:8px 14px;z-index:40;border-radius:12px 12px 0 0}
.fx-trayhead{display:flex;align-items:center;gap:14px}.fx-toggle{background:none;border:0;color:var(--text-main);font-weight:700;cursor:pointer;font-size:14px}
.fx-sp{flex:1}.fx-copyall{background:var(--brand-main);color:#fff;border:0;border-radius:9px;padding:8px 18px;font-weight:700;cursor:pointer}
.fx-selchips{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.fx-selchip{border:1px solid var(--border-soft);border-radius:999px;padding:5px 11px;font-size:12px;color:var(--text-main)}
.fx-selchip button{background:none;border:0;color:#999;cursor:pointer;margin-left:6px}
.fx-overlay{position:fixed;inset:0;background:rgba(0,0,0,.55);animation:fx-fade .28s ease;overscroll-behavior:contain;z-index:60;display:flex;align-items:center;justify-content:center;padding:24px;overflow-y:auto}
.fx-modal{background:var(--bg-page);color:var(--text-main);border:1px solid var(--border-soft);box-shadow:0 24px 60px rgba(0,0,0,.25);animation:fx-in .38s cubic-bezier(.22,1.2,.36,1);border-radius:16px;width:100%;max-width:980px;max-height:92vh;overflow-y:auto;padding:16px 20px;position:relative;overscroll-behavior:contain}
.fx-close{position:absolute;top:14px;right:14px;width:40px;height:40px;border-radius:50%;border:1px solid var(--border-soft);background:var(--bg-card);color:var(--text-main);font-size:17px;cursor:pointer;z-index:2}
.fx-mhead{display:flex;align-items:center;gap:12px;color:var(--text-muted);font-size:12.5px;margin-bottom:14px}.fx-mhead b{color:var(--text-main)}.fx-hbtn{background:none;border:0;color:var(--text-muted);font-size:15px;cursor:pointer;padding:4px 8px}
.fx-cols{display:grid;grid-template-columns:1.15fr 1fr;gap:20px}@media(max-width:760px){.fx-cols{grid-template-columns:1fr}}
.fx-mmedia{aspect-ratio:539/208;background:#16264d;border-radius:12px;overflow:hidden}
.fx-mmedia canvas,.fx-mmedia img{width:100%;height:100%;display:block;object-fit:cover}
.fx-modal h2{margin:16px 0 4px;font-size:30px}.fx-mean{font-weight:700}
.fx-txt{color:var(--text-main);font-size:13px;line-height:1.75}.fx-lbl{color:var(--text-muted);font-weight:600;font-size:12px;margin:16px 0 7px}
.fx-ask{border:1px solid var(--border-soft);border-radius:10px;padding:12px;font-size:13px;line-height:1.7}
.fx-spec{color:var(--text-main);font-size:12.5px;line-height:1.8;padding-left:16px}.fx-detail{color:var(--text-main);font-size:13px;line-height:1.8;white-space:pre-wrap}
.fx-big{width:100%;padding:13px;border-radius:11px;font-weight:700;cursor:pointer;margin-bottom:10px;font-size:14px}
.fx-picked{border:2px solid var(--brand-main);background:none;color:var(--brand-main)}.fx-picked.on{background:var(--brand-main);color:#fff}
.fx-copyp{border:0;background:var(--brand-main);color:#fff}
.fx-copyc{border:1px solid var(--border-soft);background:var(--bg-card);color:var(--text-main)}
.fx-viewcode{margin-top:12px;font-size:13px}.fx-viewcode pre{white-space:pre-wrap;font-size:11.5px;line-height:1.6;color:var(--text-muted);max-height:300px;overflow-y:auto}
.fx-links{margin-top:12px;font-size:12.5px}.fx-links a{color:var(--text-muted);margin-right:16px}
.fx-pbox{border:1px solid var(--border-soft);border-radius:11px;padding:13px;font-size:12px;line-height:1.7;white-space:pre-wrap;height:340px;overflow-y:auto;color:var(--text-main);overscroll-behavior:contain}
.fx-foot{color:var(--text-muted);font-size:12px;margin-top:20px}
@keyframes fx-fade{from{opacity:0}to{opacity:1}}
@keyframes fx-in{from{opacity:0;transform:translateY(26px) scale(.96)}60%{opacity:1;transform:translateY(-4px) scale(1.005)}to{opacity:1;transform:none}}
@keyframes fx-out{from{opacity:1;transform:none}to{opacity:0;transform:translateY(18px) scale(.97)}}
.fx-overlay.closing .fx-modal{animation:fx-out .3s cubic-bezier(.55,0,.85,.4) forwards}
.fx-install{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:14px}@media(max-width:760px){.fx-install{grid-template-columns:1fr}}
.fx-ibox{border:1px solid var(--border-soft);background:var(--bg-card);border-radius:14px;padding:14px 16px}
.fx-ibox h3{margin:0 0 6px;font-size:14px;color:var(--brand-main)}
.fx-ibox p{color:var(--text-muted);font-size:12.5px;line-height:1.7;margin:0 0 10px}
.fx-code{display:flex;align-items:center;gap:10px;border:1px solid var(--border-soft);border-radius:10px;padding:9px 12px;font-family:ui-monospace,monospace;font-size:12px}
.fx-code span{flex:1;word-break:break-all}
.fx-code button{border:1px solid var(--brand-main);background:none;color:var(--brand-main);border-radius:8px;padding:5px 13px;cursor:pointer;flex:none}
</style>
