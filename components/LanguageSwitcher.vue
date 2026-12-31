<script setup>
import { onMounted, ref } from 'vue'

const langs = [
  ['zh-CN', '中文'], ['en', 'English'], ['ja', '日本語'], ['es', 'Español'],
  ['fr', 'Français'], ['de', 'Deutsch'], ['ko', '한국어'], ['ru', 'Русский'],
  ['pt', 'Português'], ['ar', 'العربية']
]
const open = ref(false)
const current = ref('zh-CN')
const label = () => (langs.find(([c]) => c === current.value) || langs[0])[1]

function setCookie(code) {
  const v = code === 'zh-CN' ? '' : `/zh-CN/${code}`
  const exp = code === 'zh-CN' ? '; expires=Thu, 01 Jan 1970 00:00:00 GMT' : ''
  document.cookie = `googtrans=${v}; path=/${exp}`
  document.cookie = `googtrans=${v}; path=/; domain=.${location.hostname}${exp}`
}
function choose(code) {
  open.value = false
  if (code === current.value) return
  localStorage.setItem('site-lang', code)
  setCookie(code)
  location.reload()
}
onMounted(() => {
  current.value = localStorage.getItem('site-lang') || 'zh-CN'
  const pre = document.createElement('link'); pre.rel = 'preconnect'; pre.href = 'https://translate.google.com'; document.head.appendChild(pre)
  const pre2 = document.createElement('link'); pre2.rel = 'preconnect'; pre2.href = 'https://translate.googleapis.com'; document.head.appendChild(pre2)
  if (current.value === 'zh-CN') return
  setCookie(current.value)
  const host = document.createElement('div')
  host.id = 'google_translate_element'
  host.style.display = 'none'
  document.body.appendChild(host)
  window.googleTranslateElementInit = () => {
    new window.google.translate.TranslateElement(
      { pageLanguage: 'zh-CN', autoDisplay: false }, 'google_translate_element')
  }
  const s = document.createElement('script')
  s.src = 'https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit'
  document.body.appendChild(s)
})
</script>

<template>
  <div class="lang-switcher notranslate">
    <button type="button" class="lang-switcher__btn" @click="open = !open">🌐 {{ label() }} ▾</button>
    <div v-if="open" class="lang-switcher__menu">
      <button v-for="[code, name] in langs" :key="code" type="button"
        :class="{ on: code === current }" @click="choose(code)">{{ name }}</button>
    </div>
  </div>
</template>

<style scoped>
.lang-switcher { position: relative; }
.lang-switcher__btn {
  min-height: 38px; padding: 0 14px; border: 1px solid var(--border-soft);
  border-radius: 999px; background: var(--bg-card); color: var(--text-main);
  cursor: pointer; font-size: var(--text-small); white-space: nowrap;
}
.lang-switcher__menu {
  position: absolute; top: calc(100% + 8px); right: 0; z-index: 60; min-width: 170px;
  padding: 6px; border: 1px solid var(--border-soft); border-radius: var(--radius-card);
  background: var(--bg-card); box-shadow: var(--shadow-card);
}
.lang-switcher__menu button {
  display: block; width: 100%; text-align: left; border: 0; background: none;
  color: var(--text-main); padding: 9px 12px; border-radius: var(--radius-control);
  cursor: pointer; font-size: var(--text-small);
}
.lang-switcher__menu button:hover { background: var(--bg-soft); }
.lang-switcher__menu button.on { color: var(--brand-main); font-weight: 700; }
:global(.goog-te-banner-frame), :global(.skiptranslate iframe) { display: none !important; }
:global(body) { top: 0 !important; }
</style>
