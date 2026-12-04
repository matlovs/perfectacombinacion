<template>
  <header id="navbar" :style="{ background: bgColor, boxShadow: shadow }">
    <a href="#header" class="brand" aria-label="Torna all'inizio – Perfecta Combinación">
      <img src="/images/logo_dark-300x105.png" alt="" width="300" height="105" />
    </a>
    <nav aria-label="Navigazione principale">
      <a v-for="link in links" :key="link.href" :href="link.href">{{ link.label }}</a>
    </nav>
  </header>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const links = [
  { href: '#two', label: 'Corsi' },
  { href: '#three', label: 'Sedi' },
  { href: '#four', label: 'Gallery' },
  { href: '#contact', label: 'Contatti' },
]

const bgColor = ref('rgba(15,14,17,0)')
const shadow = ref('none')

let ticking = false
function onScroll() {
  if (ticking) return
  ticking = true
  requestAnimationFrame(() => {
    const hero = document.getElementById('header')
    if (hero) {
      const progress = Math.min(window.scrollY / hero.offsetHeight, 1)
      bgColor.value = `rgba(15,14,17,${progress * 0.96})`
      shadow.value = progress >= 1 ? '0 1px 0 rgba(255,255,255,0.08)' : 'none'
    }
    ticking = false
  })
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
  onScroll()
})

onBeforeUnmount(() => window.removeEventListener('scroll', onScroll))
</script>
