<script lang="ts" setup>
import { useI18n } from 'vue-i18n'
import LanguageSwitcher from './LanguageSwitcher.vue'

const { t } = useI18n()

const scrollToSection = (sectionId: string) => {
  const element = document.getElementById(sectionId)
  if (element) {
    const offset = 80
    const elementPosition = element.getBoundingClientRect().top
    const offsetPosition = elementPosition + window.pageYOffset - offset

    window.scrollTo({
      top: offsetPosition,
      behavior: 'smooth'
    })
  }
}
</script>

<template>
  <div class="flex flex-row items-center gap-x-6 relative justify-between w-full">
    <!-- Logo with Glow Effect -->
    <!-- <div class="flex-shrink-0">
      <button
        @click="scrollToSection('hero')"
        class="group relative text-xl md:text-2xl font-black bg-gradient-to-r from-yellow-600 via-orange-500 to-red-600 bg-clip-text  hover:scale-105 transition-all duration-300"
      >
        <span class="relative z-100">Italy Agency</span>
        <div class="absolute -inset-2 bg-gradient-to-r from-yellow-400/20 via-orange-400/20 to-red-400/20 blur-lg opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-lg"></div>
      </button>
    </div> -->
       <div class="flex-shrink-0">
<button
  class="text-transparent bg-clip-text 
         bg-gradient-to-r from-[#009246] to-[#ce2b37]
         font-extrabold text-2xl md:text-3xl tracking-wide
         transition-transform duration-300 hover:scale-105">
  Italy Agency
</button>
</div>

    <!-- Navigation Menu with Glass Cards -->
    <nav class="hidden md:flex items-center gap-2 flex-grow justify-center">
      <button
        @click="scrollToSection('hero')"
        class="px-4 py-2 text-sm font-semibold text-gray-700 hover:text-orange-600 transition-all duration-300 rounded-xl hover:bg-white/60 hover:backdrop-blur-sm hover:shadow-md relative group"
      >
        <span class="relative z-10">{{ t('nav.home') }}</span>
        <div class="absolute inset-0 bg-gradient-to-r from-yellow-500/10 to-orange-500/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-xl"></div>
      </button>
      <button
        @click="scrollToSection('why-italy')"
        class="px-4 py-2 text-sm font-semibold text-gray-700 hover:text-orange-600 transition-all duration-300 rounded-xl hover:bg-white/60 hover:backdrop-blur-sm hover:shadow-md relative group"
      >
        <span class="relative z-10">{{ t('nav.whyItaly') }}</span>
        <div class="absolute inset-0 bg-gradient-to-r from-yellow-500/10 to-orange-500/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-xl"></div>
      </button>
      <button
        @click="scrollToSection('why-us')"
        class="px-4 py-2 text-sm font-semibold text-gray-700 hover:text-orange-600 transition-all duration-300 rounded-xl hover:bg-white/60 hover:backdrop-blur-sm hover:shadow-md relative group"
      >
        <span class="relative z-10">{{ t('nav.whyUs') }}</span>
        <div class="absolute inset-0 bg-gradient-to-r from-yellow-500/10 to-orange-500/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-xl"></div>
      </button>
      <button
        @click="scrollToSection('pricing')"
        class="px-4 py-2 text-sm font-semibold text-gray-700 hover:text-orange-600 transition-all duration-300 rounded-xl hover:bg-white/60 hover:backdrop-blur-sm hover:shadow-md relative group"
      >
        <span class="relative z-10">{{ t('nav.pricing') }}</span>
        <div class="absolute inset-0 bg-gradient-to-r from-yellow-500/10 to-orange-500/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-xl"></div>
      </button>
      <button
        @click="scrollToSection('faq')"
        class="px-4 py-2 text-sm font-semibold text-gray-700 hover:text-orange-600 transition-all duration-300 rounded-xl hover:bg-white/60 hover:backdrop-blur-sm hover:shadow-md relative group"
      >
        <span class="relative z-10">{{ t('nav.faq') }}</span>
        <div class="absolute inset-0 bg-gradient-to-r from-yellow-500/10 to-orange-500/10 opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-xl"></div>
      </button>
    </nav>

    <!-- Language Switcher with Enhanced Style -->
    <div class="flex items-center gap-4 flex-shrink-0">
      <LanguageSwitcher />
    </div>
  </div>
</template>
