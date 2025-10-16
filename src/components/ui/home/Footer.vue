<script lang="ts" setup>
import { useI18n } from 'vue-i18n'

const { t } = useI18n()
</script>

<template>
  <div class="px-8 py-12">
    <!-- CTA Section -->
    <div class="max-w-4xl mx-auto mb-12">
      <div class="bg-white/80 backdrop-blur-lg rounded-3xl p-8 md:p-12 shadow-2xl border-2 border-orange-200">
        <h2 class="text-4xl md:text-5xl font-black text-center mb-6 bg-gradient-to-r from-yellow-600 via-orange-500 to-red-600 bg-clip-text text-transparent">
          {{ t('footer.cta') }}
        </h2>
        <p class="text-lg text-gray-700 text-center mb-6 leading-relaxed">
          {{ t('footer.ctaDesc') }}
        </p>
        <div class="text-center mb-6">
          <button class="px-8 py-4 bg-gradient-to-r from-yellow-500 via-orange-500 to-red-600 hover:from-yellow-600 hover:via-orange-600 hover:to-red-700 rounded-xl font-bold text-white shadow-xl hover:shadow-2xl transition-all duration-300 transform hover:-translate-y-1">
            {{ t('footer.ctaButton') }}
          </button>
        </div>
        <div class="bg-orange-50 rounded-xl p-4 mb-4">
          <p class="text-center text-orange-900 font-semibold">
            💰 {{ t('footer.ctaPrice') }}
          </p>
        </div>
        <p class="text-sm text-gray-600 text-center leading-relaxed">
          {{ t('footer.ctaInfo') }}
        </p>
        <p class="text-center mt-6 text-lg font-bold text-gray-800">
          🎓 {{ t('footer.ctaAction') }}
        </p>
      </div>
    </div>

    <!-- Footer Bottom -->
    <div class="text-center border-t border-orange-200 pt-8">
      <div class="mb-4">
        <h3 class="text-2xl font-bold bg-gradient-to-r from-yellow-600 via-orange-500 to-red-600 bg-clip-text text-transparent">
          EXCALL
        </h3>
      </div>

      <div class="text-gray-700 mb-6">
        <p class="mb-2">📍 Tashkent, Uzbekistan</p>
        <p class="mb-2">📧 info@excall.uz</p>
        <p>📞 +998 20 000 95 55</p>
      </div>

      <div class="text-gray-600 text-sm">
        &copy; 2024 EXCALL - Study in Italy Consultancy
      </div>
    </div>
  </div>
</template>
