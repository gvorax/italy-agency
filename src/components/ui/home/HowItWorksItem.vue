<script lang="ts" setup>
import type { ComponentPublicInstance, PropType } from 'vue'

defineProps({
  title: {
    type: String,
    required: true
  },
  description: {
    type: String,
    required: true
  },
  icon: {
    type: Object as PropType<ComponentPublicInstance>,
    required: true
  }
})
</script>

<template>
  <div class="flex justify-center gap-4">
    <div class="max-w-[320px] text-center flex flex-col items-center gap-4 rounded-2xl p-8
                bg-gradient-to-br from-card via-card to-primary/5
                border border-primary/10
                hover-lift shadow-italian
                backdrop-blur-sm
                transition-all duration-500
                group relative overflow-hidden">

      <!-- Decorative corner accent -->
      <div class="absolute top-0 right-0 w-16 h-16 bg-gradient-to-bl from-primary/10 to-transparent rounded-bl-3xl"></div>
      <div class="absolute bottom-0 left-0 w-16 h-16 bg-gradient-to-tr from-accent/10 to-transparent rounded-tr-3xl"></div>

      <!-- Icon with floating animation -->
      <div class="relative">
        <div class="absolute inset-0 bg-primary/20 rounded-full blur-xl group-hover:blur-2xl transition-all duration-300"></div>
        <component :is="icon" class="w-20 h-20 text-primary drop-shadow-lg group-hover:scale-110 transition-transform duration-300 animate-float relative z-10" />
      </div>

      <!-- Title with gradient on hover -->
      <div class="text-2xl font-bold bg-gradient-to-r from-foreground to-primary bg-clip-text group-hover:text-transparent transition-all duration-300">
        {{ title }}
      </div>

      <!-- Description -->
      <div class="text-muted-foreground leading-relaxed text-base">
        {{ description }}
      </div>

      <!-- Bottom accent line -->
      <div class="w-0 h-1 bg-gradient-to-r from-primary via-accent to-primary group-hover:w-full transition-all duration-500 rounded-full"></div>
    </div>
  </div>
</template>
