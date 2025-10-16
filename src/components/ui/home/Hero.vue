<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden">
    <!-- 3D Background -->
    <ItalianScene />

    <!-- Gradient Overlay -->
    <div class="absolute inset-0 bg-gradient-to-b from-transparent via-black/30 to-background/90 z-10"></div>

    <!-- Content -->
    <div class="relative z-20 max-w-7xl mx-auto px-4 py-20 text-center">
      <!-- Animated Badge -->
      <div
        ref="badge"
        class="inline-block mb-8 px-6 py-3 rounded-full bg-gradient-to-r from-green-500 via-white to-red-600 shadow-2xl transform hover:scale-105 transition-transform duration-300"
      >
        <div class="bg-white/95 backdrop-blur px-6 py-2 rounded-full">
          <p class="text-lg font-semibold bg-gradient-to-r from-green-700  to-red-700 bg-clip-text text-transparent">
            {{ $t('hero.badge') }}
          </p>
        </div>
      </div>

      <!-- Main Title with 3D Effect -->
      <h1
        ref="title"
        class="text-6xl md:text-8xl font-black mb-6 leading-tight"
      >
        <span class="block text-white drop-shadow-2xl hero-title">
          {{ $t('hero.title1') }}
        </span>
        <span class="block bg-gradient-to-r from-yellow-200 via-orange-100 to-red-200 bg-clip-text text-transparent drop-shadow-2xl hero-title-italy">
          {{ $t('hero.title2') }}
        </span>
      </h1>

      <!-- Subtitle with Typewriter Effect -->
      <p
        ref="subtitle"
        class="text-xl md:text-2xl text-white/90 mb-8 max-w-3xl mx-auto leading-relaxed font-light drop-shadow-lg"
      >
        {{ displayedText }}<span class="animate-pulse">|</span>
      </p>

      <!-- Key Benefits Grid -->
      <div
        ref="benefitsContainer"
        class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6 mb-12 max-w-5xl mx-auto"
      >
        <div
          v-for="(benefit, index) in benefitsList"
          :key="index"
          class="benefit-card bg-white/10 backdrop-blur-lg rounded-2xl p-6 border border-white/20 shadow-xl hover:shadow-2xl hover:scale-105 transition-all duration-300 hover:bg-white/20"
          :style="{ animationDelay: `${index * 0.1}s` }"
        >
          <div class="text-4xl mb-3">{{ benefit.icon }}</div>
          <p class="text-white font-semibold text-sm md:text-base">{{ benefit.text }}</p>
        </div>
      </div>

      <!-- CTA Buttons -->
      <div class="flex flex-col sm:flex-row gap-4 justify-center items-center">
        <button
          class="group relative px-8 py-4 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 rounded-full font-bold text-lg shadow-2xl hover:shadow-orange-500/50 transition-all duration-300 overflow-hidden"
        >
          <span class="relative z-10 text-white">{{ $t('hero.ctaPrimary') }}</span>
          <div class="absolute inset-0 bg-gradient-to-r from-yellow-600 to-red-700 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
        </button>

        <button
          class="px-8 py-4 bg-white/10 backdrop-blur-lg border-2 border-white/30 rounded-full font-bold text-lg text-white hover:bg-white/20 hover:border-white/50 transition-all duration-300 shadow-xl"
        >
          {{ $t('hero.ctaSecondary') }}
        </button>
      </div>

      <!-- Scroll Indicator -->
      <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce">
        <div class="w-6 h-10 border-2 border-white/50 rounded-full flex justify-center pt-2">
          <div class="w-1 h-3 bg-white/70 rounded-full animate-pulse"></div>
        </div>
      </div>
    </div>

    <!-- Floating Icons -->
    <div class="absolute inset-0 z-15 pointer-events-none overflow-hidden">
      <div
        v-for="(icon, index) in floatingIcons"
        :key="index"
        class="floating-icon absolute text-6xl opacity-20"
        :style="{
          left: icon.left,
          top: icon.top,
          animationDelay: `${icon.delay}s`,
          animationDuration: `${icon.duration}s`
        }"
      >
        {{ icon.emoji }}
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from 'vue'
import ItalianScene from '@/components/ui/3d/ItalianScene.vue'
import { gsap } from 'gsap'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const badge = ref<HTMLElement | null>(null)
const title = ref<HTMLElement | null>(null)
const subtitle = ref<HTMLElement | null>(null)
const benefitsContainer = ref<HTMLElement | null>(null)

const displayedText = ref('')
const fullText = computed(() => t('hero.subtitle'))

const benefitsList = computed(() => [
  { icon: '🎓', text: t('hero.benefit1') },
  { icon: '💰', text: t('hero.benefit2') },
  { icon: '🌍', text: t('hero.benefit3') },
  { icon: '✈️', text: t('hero.benefit4') }
])

const floatingIcons = [
  { emoji: '🍕', left: '10%', top: '20%', delay: 0, duration: 20 },
  { emoji: '🍝', left: '85%', top: '15%', delay: 2, duration: 25 },
  { emoji: '🏛️', left: '15%', top: '70%', delay: 1, duration: 22 },
  { emoji: '🎨', left: '80%', top: '65%', delay: 3, duration: 28 },
  { emoji: '🎭', left: '5%', top: '45%', delay: 1.5, duration: 24 },
  { emoji: '☕', left: '90%', top: '40%', delay: 2.5, duration: 26 },
  { emoji: '🏰', left: '50%', top: '10%', delay: 0.5, duration: 23 },
  { emoji: '🎵', left: '70%', top: '80%', delay: 3.5, duration: 27 }
]

// Typewriter effect
let typewriterIndex = 0
const typeWriter = () => {
  if (typewriterIndex < fullText.value.length) {
    displayedText.value += fullText.value.charAt(typewriterIndex)
    typewriterIndex++
    setTimeout(typeWriter, 50)
  }
}

onMounted(() => {
  // GSAP Animations
  gsap.from(badge.value, {
    y: -100,
    opacity: 0,
    duration: 1,
    ease: 'bounce.out'
  })

  gsap.from('.hero-title', {
    scale: 0.5,
    opacity: 0,
    duration: 1.2,
    ease: 'back.out(1.7)',
    delay: 0.3
  })

  gsap.from('.hero-title-italy', {
    rotateX: 90,
    opacity: 0,
    duration: 1,
    ease: 'power4.out',
    delay: 0.6,
    transformOrigin: 'center center'
  })

  // Start typewriter after title animation
  setTimeout(() => {
    typeWriter()
  }, 1500)

  gsap.from('.benefit-card', {
    y: 100,
    opacity: 0,
    duration: 0.8,
    stagger: 0.1,
    ease: 'power3.out',
    delay: 2
  })
})
</script>

<style scoped>
@keyframes float {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  25% {
    transform: translateY(-20px) rotate(5deg);
  }
  50% {
    transform: translateY(-40px) rotate(-5deg);
  }
  75% {
    transform: translateY(-20px) rotate(3deg);
  }
}

.floating-icon {
  animation: float ease-in-out infinite;
}

.hero-title {
  text-shadow:
    0 0 40px rgba(255, 165, 0, 0.3),
    0 0 80px rgba(255, 140, 0, 0.2),
    4px 4px 10px rgba(0, 0, 0, 0.8);
}

.hero-title-italy {
  text-shadow:
    0 0 40px rgba(255, 194, 81, 0.5),
    0 0 80px rgba(253, 123, 79, 0.534),
    4px 4px 10px rgba(255, 255, 255, 0.8);
  animation: glow 2s ease-in-out infinite alternate;
}

@keyframes glow {
  from {
    filter: drop-shadow(0 0 20px rgba(0, 202, 0, 0.932));
  }
  to {
    filter: drop-shadow(0 0 40px rgba(255, 0, 0, 0.8));
  }
}

.benefit-card {
  animation: fadeInUp 0.8s ease-out forwards;
  opacity: 0;
}

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
