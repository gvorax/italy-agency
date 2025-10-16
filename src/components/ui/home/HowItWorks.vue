<template>
  <div class="relative">
    <!-- Decorative Elements -->
    <div class="absolute -top-20 left-1/2 -translate-x-1/2 w-32 h-32 bg-primary/5 rounded-full blur-3xl animate-pulse-italian"></div>

    <div class="text-5xl md:text-6xl text-center mb-6 animate-fade-in-up">
      Come funziona
      <AnimatedText class="text-gradient-italian font-bold">EXCALL</AnimatedText>
    </div>

    <div class="text-xl md:text-2xl text-center mb-16 leading-relaxed text-muted-foreground animate-fade-in-up" style="animation-delay: 0.2s;">
      Configuriamo tutto per te.<br />
      <span class="text-primary font-semibold">Semplice, Veloce, Professionale</span> - alla maniera italiana
    </div>

    <div class="grid md:grid-cols-3 grid-cols-1 gap-8 md:gap-6">
      <HowItWorksItem
        v-for="(item, index) in items"
        :key="item.title"
        :title="item.title"
        :description="item.text"
        :icon="item.icon"
        :style="{ animationDelay: `${0.3 + index * 0.15}s` }"
        class="animate-fade-in-up"
      />
    </div>

    <!-- Italian Quote -->
    <div class="mt-20 text-center italic text-2xl text-muted-foreground opacity-70 animate-fade-in-up" style="animation-delay: 0.8s;">
      "La semplicità è l'ultima sofisticazione"
      <div class="text-base mt-2 not-italic text-primary">— Leonardo da Vinci</div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import IconBoostRocket from '@/components/img/IconBoostRocket.vue'
import IconConfigure from '@/components/img/IconConfigure.vue'
import IconScript from '@/components/img/IconScript.vue'
import HowItWorksItem from '@/components/ui/home/HowItWorksItem.vue'
import AnimatedText from '@/components/ui/text/AnimatedText.vue'

const items = [
  {
    icon: IconScript,
    title: '1. Setup call script',
    text: 'Create a call script using modern tools and templates. You can use our drag-and-drop editor to create a script in minutes.'
  },
  {
    icon: IconConfigure,
    title: '2. Setup call dispatching',
    text: 'Configure receivers and call dispatching rules. You can also use our API to integrate with your CRM.'
  },
  {
    icon: IconBoostRocket,
    title: '3. Launch the call',
    text: 'Start the call and get results in real-time. We will call your customers and provide you with the results. You can also listen to the call recordings to improve your script.'
  }
]
</script>
