<script lang="ts" setup>
import { ref, onMounted, onUnmounted } from 'vue'
import FAQ from '@/components/ui/home/FAQ.vue'
import Footer from '@/components/ui/home/Footer.vue'
import Navbar from '@/components/ui/navbar/Navbar.vue'
import Hero from '@/components/ui/home/Hero.vue'
import WhyItaly from '@/components/ui/home/WhyItaly.vue'
import WhyUs from '@/components/ui/home/WhyUs.vue'
import Pricing from '@/components/ui/home/Pricing.vue'

const isScrolled = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <div class="relative bg-gradient-to-b from-gray-50 to-white">
    <!-- Italian Flag Accent Bar -->
    <div class="fixed top-0 left-0 right-0 h-1 italian-gradient z-50"></div>

    <!-- Decorative Italian Flag on Side -->
    <div class="fixed top-20 right-0 w-2 h-32 italian-gradient-vertical opacity-40 rounded-l-lg shadow-lg hidden lg:block z-50"></div>

    <!-- Navbar -->
    <div class="fixed top-0 left-0 right-0 z-40">
      <!-- Glass Morphism Background -->
      <div
        class="absolute inset-0 transition-shadow duration-300"
        :class="{ 'shadow-lg': isScrolled, 'backdrop-blur-lg': isScrolled }"
      ></div>

      <!-- Gradient Accent Line -->
      <div
        class="absolute bottom-0 left-0 right-0 h-0.5 bg-gradient-to-r from-transparent via-orange-500 to-transparent transition-opacity duration-300"
        :class="isScrolled ? 'opacity-50' : 'opacity-0'"
      ></div>

      <div class="relative mx-auto max-w-[1400px]">
        <div class="h-[60px] py-2 px-10">
          <Navbar />
        </div>
      </div>
    </div>

    <!-- Hero Section -->
    <div id="hero">
      <Hero />
    </div>

    <!-- Main Content -->
    <div class="relative z-10">
      <!-- Why Italy Section -->
      <div id="why-italy">
        <WhyItaly />
      </div>

      <!-- Why Us Section -->
      <div id="why-us">
        <WhyUs />
      </div>

      <!-- Pricing Section -->
      <div id="pricing">
        <Pricing />
      </div>

      <!-- FAQ Section -->
      <div id="faq" class="py-20 bg-gradient-to-br from-white to-gray-50">
        <div class="mx-auto max-w-[1400px] px-4">
          <div class="text-center mb-16">
            <h2 class="text-5xl md:text-6xl font-black mb-4">
              <span class="bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 bg-clip-text text-transparent">
                {{ $t('faq.title') }}
              </span>
            </h2>
            <div class="w-32 h-1 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 mx-auto rounded-full"></div>
          </div>
          <FAQ class="text-xl" />
        </div>
      </div>
    </div>

    <!-- Footer -->
    <div class="min-h-[300px] bg-gradient-to-br from-orange-50 to-red-50 border-t border-orange-200 relative overflow-hidden">
      <!-- Decorative Pattern in Footer -->
      <div class="absolute inset-0 opacity-10">
        <div class="absolute top-10 left-10 w-40 h-40 rounded-full bg-orange-300 blur-3xl"></div>
        <div class="absolute bottom-10 right-10 w-40 h-40 rounded-full bg-red-300 blur-3xl"></div>
      </div>
      <Footer class="max-w-[1400px] mx-auto relative z-10" />
    </div>
  </div>
</template>

<style scoped>

.italian-gradient {
  background: linear-gradient(to right, #009246 0%, #009246 33.33%, #ffffff 33.33%, #ffffff 66.66%, #ce2b37 66.66%, #ce2b37 100%);
}
.italian-gradient-vertical {
  background: linear-gradient(
    to bottom,
    #009246 0%,
    #009246 33.33%,
    #ffffff 33.33%,
    #ffffff 66.66%,
    #ce2b37 66.66%,
    #ce2b37 100%
  );
}
</style>
