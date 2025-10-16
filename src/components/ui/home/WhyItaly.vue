<template>
  <section class="relative py-20 overflow-hidden">
    <!-- Background Pattern -->
    <div class="absolute inset-0 opacity-5">
      <div
        class="absolute"
        v-for="i in 20"
        :key="i"
        :style="{
          left: `${Math.random() * 100}%`,
          top: `${Math.random() * 100}%`,
          transform: `rotate(${Math.random() * 360}deg)`
        }"
      >
        🏛️
      </div>
    </div>

    <div class="max-w-7xl mx-auto px-4 relative z-10">
      <!-- Section Title -->
      <div class="text-center mb-16">
        <h2 class="text-5xl md:text-6xl font-black mb-4">
          <span class="bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 bg-clip-text text-transparent">
            {{ $t('whyItaly.title') }}
          </span>
        </h2>
        <div class="w-32 h-1 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 mx-auto rounded-full"></div>
      </div>

      <!-- 3D Cards Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(reason, index) in reasons"
          :key="index"
          class="reason-card group relative"
          @mouseenter="handleMouseEnter"
          @mousemove="handleMouseMove"
          @mouseleave="handleMouseLeave"
        >
          <div class="card-inner relative bg-gradient-to-br from-white/80 to-gray-50/80 backdrop-blur-lg rounded-3xl p-8 shadow-2xl border-2 border-transparent hover:border-yellow-500/50 transition-all duration-300">
            <!-- Shine Effect -->
            <div class="absolute inset-0 opacity-0 group-hover:opacity-100 transition-opacity duration-500 pointer-events-none">
              <div class="absolute inset-0 bg-gradient-to-br from-yellow-400/20 via-transparent to-red-400/20 rounded-3xl"></div>
            </div>

            <!-- Icon -->
            <div class="relative text-7xl mb-6 transform group-hover:scale-110 group-hover:rotate-12 transition-all duration-300">
              {{ reason.icon }}
            </div>

            <!-- Title -->
            <h3 class="relative text-2xl font-bold mb-4 bg-gradient-to-r from-orange-700 to-red-700 bg-clip-text text-transparent">
              {{ reason.title }}
            </h3>

            <!-- Description -->
            <p class="relative text-gray-700 leading-relaxed">
              {{ reason.description }}
            </p>

            <!-- Decorative Corner -->
            <div class="absolute top-4 right-4 w-12 h-12 rounded-full bg-gradient-to-br from-yellow-400 to-red-400 opacity-10 group-hover:opacity-30 transition-opacity duration-300"></div>
            <div class="absolute bottom-4 left-4 w-8 h-8 rounded-full bg-gradient-to-br from-orange-400 to-red-400 opacity-10 group-hover:opacity-30 transition-opacity duration-300"></div>
          </div>
        </div>
      </div>

      <!-- Bottom CTA -->
      <div class="mt-16 text-center">
        <p class="text-2xl font-light text-gray-700 mb-8">
          {{ $t('whyItaly.ctaLearnMore') }}
        </p>
        <button class="px-10 py-5 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 rounded-full font-bold text-xl text-white shadow-2xl hover:shadow-orange-500/50 transform hover:scale-105 transition-all duration-300">
          {{ $t('whyItaly.ctaLearnMore') }}
        </button>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const reasons = computed(() => [
  {
    icon: '🎓',
    title: t('whyItaly.reason1Title'),
    description: t('whyItaly.reason1Desc')
  },
  {
    icon: '💰',
    title: t('whyItaly.reason2Title'),
    description: t('whyItaly.reason2Desc')
  },
  {
    icon: '🌍',
    title: t('whyItaly.reason3Title'),
    description: t('whyItaly.reason3Desc')
  },
  {
    icon: '🔄',
    title: t('whyItaly.reason4Title'),
    description: t('whyItaly.reason4Desc')
  },
  {
    icon: '✈️',
    title: t('whyItaly.reason5Title'),
    description: t('whyItaly.reason5Desc')
  },
  {
    icon: '🏛️',
    title: t('whyItaly.reason6Title'),
    description: t('whyItaly.reason6Desc')
  }
])

const handleMouseEnter = (e: MouseEvent) => {
  const card = e.currentTarget as HTMLElement
  card.style.transform = 'translateZ(20px)'
}

const handleMouseMove = (e: MouseEvent) => {
  const card = e.currentTarget as HTMLElement
  const rect = card.getBoundingClientRect()
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top

  const centerX = rect.width / 2
  const centerY = rect.height / 2

  const rotateX = (y - centerY) / 10
  const rotateY = (centerX - x) / 10

  card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) translateZ(20px)`
}

const handleMouseLeave = (e: MouseEvent) => {
  const card = e.currentTarget as HTMLElement
  card.style.transform = 'perspective(1000px) rotateX(0) rotateY(0) translateZ(0)'
}
</script>

<style scoped>
.reason-card {
  transition: transform 0.3s ease;
  transform-style: preserve-3d;
}

.card-inner {
  transform-style: preserve-3d;
  backface-visibility: hidden;
}
</style>
