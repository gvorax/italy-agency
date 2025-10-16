<template>
  <div class="relative">
    <button
      @click="isOpen = !isOpen"
      class="flex items-center gap-1.5 px-3 py-1 rounded-xl bg-white/60 backdrop-blur-sm border border-white/40 hover:border-orange-400 hover:bg-white/80 transition-all duration-300 shadow-md hover:shadow-lg group"
    >
      <img :src="currentLanguage.flag"  :alt="currentLanguage.flag" class="w-6 object-cover">
      <span class="font-medium text-gray-700 text-xs tracking-wide">
        {{ currentLanguage.code.toUpperCase() }}
      </span>
      <svg
        class="w-3 h-3 text-gray-400 group-hover:text-orange-500 transition-all duration-200"
        :class="{ 'rotate-180': isOpen }"
        fill="none"
        stroke="currentColor"
        viewBox="0 0 24 24"
      >
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7" />
      </svg>
    </button>

    <!-- Dropdown -->
    <Transition
      enter-active-class="transition ease-out duration-100"
      enter-from-class="transform opacity-0 scale-95"
      enter-to-class="transform opacity-100 scale-100"
      leave-active-class="transition ease-in duration-75"
      leave-from-class="transform opacity-100 scale-100"
      leave-to-class="transform opacity-0 scale-95"
    >
      <div
        v-if="isOpen"
        class="absolute right-0 mt-2 w-36 bg-white/90 backdrop-blur-xl rounded-xl shadow-2xl border border-white/40 overflow-hidden z-50"
      >
        <button
          v-for="lang in languages"
          :key="lang.code"
          @click="changeLanguage(lang.code)"
          class="w-full flex items-center gap-2 px-3 py-2 hover:bg-orange-50 transition-colors duration-150 text-left"
          :class="{
            'bg-gradient-to-r from-orange-50 to-yellow-50 border-l-2 border-orange-500': currentLocale === lang.code
          }"
        >
          <img :src="lang.flag"  :alt="lang.flag" class="w-8 object-cover">
          <span class="font-medium text-gray-700 text-xs">
            {{ lang.name }}
          </span>
        </button>
      </div>
    </Transition>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { locale } = useI18n()
const isOpen = ref(false)

const languages = [
  { code: 'uz', name: 'O\'zbekcha', flag: new URL('@/assets/uzbek.png', import.meta.url).href },
  { code: 'ru', name: 'Русский', flag: new URL('@/assets/russia.png', import.meta.url).href },
  { code: 'en', name: 'English', flag: new URL('@/assets/usa.png', import.meta.url).href }
]

const currentLocale = computed(() => locale.value)

const currentLanguage = computed(() => {
  return languages.find(lang => lang.code === currentLocale.value) || languages[0]
})

const changeLanguage = (code: string) => {
  locale.value = code
  isOpen.value = false
  // Save to localStorage
  localStorage.setItem('language', code)
}

// Load saved language on mount
const savedLanguage = localStorage.getItem('language')
if (savedLanguage && languages.some(lang => lang.code === savedLanguage)) {
  locale.value = savedLanguage
}

// Close dropdown when clicking outside
const handleClickOutside = (e: MouseEvent) => {
  if (isOpen.value) {
    const target = e.target as HTMLElement
    if (!target.closest('.relative')) {
      isOpen.value = false
    }
  }
}

if (typeof window !== 'undefined') {
  window.addEventListener('click', handleClickOutside)
}
</script>
