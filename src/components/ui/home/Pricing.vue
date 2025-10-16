<template>
  <section class="relative py-20 overflow-hidden">
    <!-- Animated Background -->
    <div class="absolute inset-0 bg-gradient-to-br from-orange-50 via-yellow-50 to-red-50"></div>

    <!-- Floating Particles -->
    <div class="absolute inset-0 overflow-hidden">
      <div
        v-for="i in 30"
        :key="i"
        class="particle absolute w-2 h-2 bg-gradient-to-r from-yellow-400 to-red-400 rounded-full opacity-30"
        :style="{
          left: `${Math.random() * 100}%`,
          top: `${Math.random() * 100}%`,
          animationDelay: `${Math.random() * 5}s`,
          animationDuration: `${5 + Math.random() * 10}s`
        }"
      ></div>
    </div>

    <div class="max-w-7xl mx-auto px-4 relative z-10">
      <!-- Section Title -->
      <div class="text-center mb-16">
        <h2 class="text-5xl md:text-6xl font-black mb-4">
          <span class="bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 bg-clip-text text-transparent">
            {{ $t('pricing.title') }}
          </span>
        </h2>
        <p class="text-xl text-gray-700 max-w-2xl mx-auto">
          {{ $t('pricing.subtitle') }}
        </p>
        <div class="w-32 h-1 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 mx-auto rounded-full mt-4"></div>
      </div>

      <!-- Pricing Cards -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
        <!-- Standard -->
        <div
          class="pricing-card group relative transform hover:scale-105 transition-all duration-500"
          @mouseenter="handleMouseEnter"
          @mousemove="handleMouseMove"
          @mouseleave="handleMouseLeave"
        >
          <div class="relative bg-white/80 backdrop-blur-lg rounded-3xl p-8 shadow-2xl border-2 border-gray-200 hover:border-orange-500 transition-all duration-300 h-full flex flex-col">
            <!-- Badge -->
            <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 px-6 py-2 bg-gradient-to-r from-orange-500 to-orange-600 rounded-full shadow-lg">
              <span class="text-white font-bold text-sm">{{ $t('pricing.standard.badge') }}</span>
            </div>

            <div class="mt-8 mb-6 text-center">
              <div class="text-5xl font-black text-gray-900 mb-2">
                {{ $t('pricing.standard.price') }}
              </div>
              <p class="text-gray-600">{{ $t('pricing.standard.desc') }}</p>
            </div>

            <ul class="space-y-4 mb-8 flex-grow">
              <li class="flex items-start">
                <span class="text-orange-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.standard.feature1') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-orange-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.standard.feature2') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-orange-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.standard.feature3') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-orange-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.standard.feature4') }}</span>
              </li>
            </ul>

            <button class="w-full py-4 bg-gradient-to-r from-orange-500 to-orange-600 hover:from-orange-600 hover:to-orange-700 rounded-xl font-bold text-white shadow-lg hover:shadow-xl transition-all duration-300 transform hover:-translate-y-1">
              {{ $t('pricing.standard.cta') }}
            </button>
          </div>
        </div>

        <!-- Premium (Featured) -->
        <div
          class="pricing-card group relative transform scale-105 md:scale-110 hover:scale-110 md:hover:scale-115 transition-all duration-500 z-10"
          @mouseenter="handleMouseEnter"
          @mousemove="handleMouseMove"
          @mouseleave="handleMouseLeave"
        >
          <div class="relative bg-gradient-to-br from-yellow-50/90 to-orange-50/90 backdrop-blur-lg rounded-3xl p-8 shadow-2xl border-4 border-yellow-500 h-full flex flex-col">
            <!-- Badge -->
            <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 px-6 py-2 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-500 rounded-full shadow-xl animate-pulse">
              <span class="text-white font-bold text-sm">⭐ {{ $t('pricing.premium.badge') }}</span>
            </div>

            <!-- Popular Badge -->
            <div class="absolute -right-4 top-8 px-4 py-1 bg-red-500 text-white text-xs font-bold rounded-full shadow-lg transform rotate-12">
              {{ $t('pricing.premium.popular') }}
            </div>

            <div class="mt-8 mb-6 text-center">
              <div class="text-6xl font-black bg-gradient-to-r from-yellow-600 to-red-600 bg-clip-text text-transparent mb-2">
                {{ $t('pricing.premium.price') }}
              </div>
              <p class="text-gray-700 font-semibold">{{ $t('pricing.premium.desc') }}</p>
            </div>

            <ul class="space-y-4 mb-8 flex-grow">
              <li class="flex items-start">
                <span class="text-yellow-500 mr-3 text-xl">★</span>
                <span class="text-gray-800 font-medium">{{ $t('pricing.premium.feature1') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-yellow-500 mr-3 text-xl">★</span>
                <span class="text-gray-800 font-medium">{{ $t('pricing.premium.feature2') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-yellow-500 mr-3 text-xl">★</span>
                <span class="text-gray-800 font-medium">{{ $t('pricing.premium.feature3') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-yellow-500 mr-3 text-xl">★</span>
                <span class="text-gray-800 font-medium">{{ $t('pricing.premium.feature4') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-yellow-500 mr-3 text-xl">★</span>
                <span class="text-gray-800 font-medium">{{ $t('pricing.premium.feature5') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-yellow-500 mr-3 text-xl">★</span>
                <span class="text-gray-800 font-medium">{{ $t('pricing.premium.feature6') }}</span>
              </li>
            </ul>

            <div class="bg-orange-100 rounded-xl p-4 mb-4">
              <p class="text-sm text-orange-800 font-semibold text-center">
                ✅ {{ $t('pricing.premium.payment') }}
              </p>
            </div>

            <button class="w-full py-4 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-500 hover:from-yellow-600 hover:via-orange-600 hover:to-red-600 rounded-xl font-bold text-white shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-1">
              {{ $t('pricing.premium.cta') }}
            </button>
          </div>
        </div>

        <!-- Foundation -->
        <div
          class="pricing-card group relative transform hover:scale-105 transition-all duration-500"
          @mouseenter="handleMouseEnter"
          @mousemove="handleMouseMove"
          @mouseleave="handleMouseLeave"
        >
          <div class="relative bg-white/80 backdrop-blur-lg rounded-3xl p-8 shadow-2xl border-2 border-gray-200 hover:border-red-500 transition-all duration-300 h-full flex flex-col">
            <!-- Badge -->
            <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 px-6 py-2 bg-gradient-to-r from-red-500 to-red-600 rounded-full shadow-lg">
              <span class="text-white font-bold text-sm">{{ $t('pricing.foundation.badge') }}</span>
            </div>

            <div class="mt-8 mb-6 text-center">
              <div class="text-5xl font-black text-gray-900 mb-2">
                {{ $t('pricing.foundation.price') }}
              </div>
              <p class="text-gray-600">{{ $t('pricing.foundation.desc') }}</p>
            </div>

            <ul class="space-y-4 mb-8 flex-grow">
              <li class="flex items-start">
                <span class="text-red-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.foundation.feature1') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-red-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.foundation.feature2') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-red-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.foundation.feature3') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-red-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.foundation.feature4') }}</span>
              </li>
              <li class="flex items-start">
                <span class="text-red-500 mr-3 text-xl">✓</span>
                <span class="text-gray-700">{{ $t('pricing.foundation.feature5') }}</span>
              </li>
            </ul>

            <div class="bg-red-100 rounded-xl p-4 mb-4">
              <p class="text-sm text-red-800 font-semibold text-center">
                ✅ {{ $t('pricing.foundation.payment') }}
              </p>
            </div>

            <button class="w-full py-4 bg-gradient-to-r from-red-500 to-red-600 hover:from-red-600 hover:to-red-700 rounded-xl font-bold text-white shadow-lg hover:shadow-xl transition-all duration-300 transform hover:-translate-y-1">
              {{ $t('pricing.foundation.cta') }}
            </button>
          </div>
        </div>
      </div>

      <!-- Note -->
      <div class="text-center">
        <p class="text-gray-600 text-sm">
          📌 {{ $t('pricing.note') }}
        </p>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const handleMouseEnter = (e: MouseEvent) => {
  const card = e.currentTarget as HTMLElement
  card.style.transform = 'translateZ(30px)'
}

const handleMouseMove = (e: MouseEvent) => {
  const card = e.currentTarget as HTMLElement
  const rect = card.getBoundingClientRect()
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top

  const centerX = rect.width / 2
  const centerY = rect.height / 2

  const rotateX = (y - centerY) / 15
  const rotateY = (centerX - x) / 15

  card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale(1.05)`
}

const handleMouseLeave = (e: MouseEvent) => {
  const card = e.currentTarget as HTMLElement
  card.style.transform = 'perspective(1000px) rotateX(0) rotateY(0) scale(1)'
}
</script>

<style scoped>
.pricing-card {
  transition: transform 0.3s ease;
  transform-style: preserve-3d;
}

@keyframes float-particle {
  0%, 100% {
    transform: translateY(0) translateX(0);
    opacity: 0.3;
  }
  50% {
    transform: translateY(-100px) translateX(50px);
    opacity: 0.6;
  }
}

.particle {
  animation: float-particle ease-in-out infinite;
}
</style>
