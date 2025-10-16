<template>
  <section class="relative py-20 overflow-hidden bg-gradient-to-br from-gray-50 to-white">
    <!-- Decorative Elements -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-orange-400 rounded-full filter blur-3xl opacity-10 animate-pulse"></div>
    <div class="absolute bottom-0 right-0 w-96 h-96 bg-red-400 rounded-full filter blur-3xl opacity-10 animate-pulse" style="animation-delay: 1s;"></div>

    <div class="max-w-7xl mx-auto px-4 relative z-10">
      <!-- Section Title -->
      <div class="text-center mb-16">
        <h2 class="text-5xl md:text-6xl font-black mb-4">
          <span class="bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 bg-clip-text text-transparent">
            {{ $t('whyUs.title') }}
          </span>
        </h2>
        <p class="text-xl text-gray-600 max-w-3xl mx-auto leading-relaxed">
          {{ $t('whyUs.subtitle') }}
        </p>
        <div class="w-32 h-1 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 mx-auto rounded-full mt-4"></div>
      </div>

      <!-- Experience Cards -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-16">
        <div class="experience-card relative bg-white/80 backdrop-blur-lg rounded-3xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2">
          <div class="absolute -top-6 left-1/2 transform -translate-x-1/2 w-16 h-16 bg-gradient-to-br from-yellow-400 to-orange-600 rounded-2xl flex items-center justify-center shadow-lg rotate-12">
            <span class="text-3xl">🎓</span>
          </div>
          <div class="mt-8">
            <h3 class="text-2xl font-bold text-gray-900 mb-4 text-center">
              {{ $t('whyUs.experience1Title') }}
            </h3>
            <p class="text-gray-600 text-center leading-relaxed">
              {{ $t('whyUs.experience1Desc') }}
            </p>
          </div>
        </div>

        <div class="experience-card relative bg-white/80 backdrop-blur-lg rounded-3xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2" style="transition-delay: 0.1s;">
          <div class="absolute -top-6 left-1/2 transform -translate-x-1/2 w-16 h-16 bg-gradient-to-br from-yellow-400 to-orange-600 rounded-2xl flex items-center justify-center shadow-lg rotate-12">
            <span class="text-3xl">✨</span>
          </div>
          <div class="mt-8">
            <h3 class="text-2xl font-bold text-gray-900 mb-4 text-center">
              {{ $t('whyUs.experience2Title') }}
            </h3>
            <p class="text-gray-600 text-center leading-relaxed">
              {{ $t('whyUs.experience2Desc') }}
            </p>
          </div>
        </div>

        <div class="experience-card relative bg-white/80 backdrop-blur-lg rounded-3xl p-8 shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-2" style="transition-delay: 0.2s;">
          <div class="absolute -top-6 left-1/2 transform -translate-x-1/2 w-16 h-16 bg-gradient-to-br from-red-400 to-red-600 rounded-2xl flex items-center justify-center shadow-lg rotate-12">
            <span class="text-3xl">💼</span>
          </div>
          <div class="mt-8">
            <h3 class="text-2xl font-bold text-gray-900 mb-4 text-center">
              {{ $t('whyUs.experience3Title') }}
            </h3>
            <p class="text-gray-600 text-center leading-relaxed">
              {{ $t('whyUs.experience3Desc') }}
            </p>
          </div>
        </div>
      </div>

      <!-- Stats Section -->
      <div class="mb-16 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 rounded-3xl p-1 shadow-2xl">
        <div class="bg-white/90 backdrop-blur-lg rounded-3xl p-12">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
            <div class="stat-item">
              <div class="text-6xl font-black bg-gradient-to-r from-yellow-600 to-orange-700 bg-clip-text text-transparent mb-2 counter" data-target="99">
                99%
              </div>
              <p class="text-gray-600 font-semibold text-lg">
                {{ $t('whyUs.stat1') }}
              </p>
            </div>
            <div class="stat-item">
              <div class="text-6xl font-black bg-gradient-to-r from-yellow-500 to-orange-600 bg-clip-text text-transparent mb-2">
                50+
              </div>
              <p class="text-gray-600 font-semibold text-lg">
                {{ $t('whyUs.stat2') }}
              </p>
            </div>
            <div class="stat-item">
              <div class="text-6xl font-black bg-gradient-to-r from-red-500 to-red-700 bg-clip-text text-transparent mb-2">
                15+
              </div>
              <p class="text-gray-600 font-semibold text-lg">
                {{ $t('whyUs.stat3') }}
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- Our Approach -->
      <div class="bg-gradient-to-br from-white/90 to-gray-50/90 backdrop-blur-lg rounded-3xl p-12 shadow-xl">
        <h3 class="text-4xl font-bold text-center mb-12 bg-gradient-to-r from-yellow-600 to-red-600 bg-clip-text text-transparent">
          {{ $t('whyUs.approachTitle') }}
        </h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div class="approach-item flex items-start space-x-4 p-6 bg-white/80 backdrop-blur-sm rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300">
            <div class="flex-shrink-0 w-12 h-12 bg-gradient-to-br from-yellow-400 to-orange-600 rounded-xl flex items-center justify-center text-2xl">
              ✓
            </div>
            <div>
              <h4 class="text-xl font-bold text-gray-900 mb-2">
                {{ $t('whyUs.approach1Title') }}
              </h4>
              <p class="text-gray-600">
                {{ $t('whyUs.approach1Desc') }}
              </p>
            </div>
          </div>

          <div class="approach-item flex items-start space-x-4 p-6 bg-white/80 backdrop-blur-sm rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300">
            <div class="flex-shrink-0 w-12 h-12 bg-gradient-to-br from-yellow-400 to-orange-600 rounded-xl flex items-center justify-center text-2xl">
              ✓
            </div>
            <div>
              <h4 class="text-xl font-bold text-gray-900 mb-2">
                {{ $t('whyUs.approach2Title') }}
              </h4>
              <p class="text-gray-600">
                {{ $t('whyUs.approach2Desc') }}
              </p>
            </div>
          </div>

          <div class="approach-item flex items-start space-x-4 p-6 bg-white/80 backdrop-blur-sm rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300">
            <div class="flex-shrink-0 w-12 h-12 bg-gradient-to-br from-red-400 to-red-600 rounded-xl flex items-center justify-center text-2xl">
              ✓
            </div>
            <div>
              <h4 class="text-xl font-bold text-gray-900 mb-2">
                {{ $t('whyUs.approach3Title') }}
              </h4>
              <p class="text-gray-600">
                {{ $t('whyUs.approach3Desc') }}
              </p>
            </div>
          </div>

          <div class="approach-item flex items-start space-x-4 p-6 bg-white/80 backdrop-blur-sm rounded-2xl shadow-lg hover:shadow-xl transition-all duration-300">
            <div class="flex-shrink-0 w-12 h-12 bg-gradient-to-br from-orange-400 to-red-600 rounded-xl flex items-center justify-center text-2xl">
              ✓
            </div>
            <div>
              <h4 class="text-xl font-bold text-gray-900 mb-2">
                {{ $t('whyUs.approach4Title') }}
              </h4>
              <p class="text-gray-600">
                {{ $t('whyUs.approach4Desc') }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.experience-card {
  animation: fadeInUp 0.8s ease-out forwards;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.stat-item {
  animation: scaleIn 0.6s ease-out forwards;
}

@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.8);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.approach-item {
  animation: slideInLeft 0.6s ease-out forwards;
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}
</style>
