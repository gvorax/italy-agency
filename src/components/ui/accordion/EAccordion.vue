<script lang="ts" setup>
import Accordion from '@/components/ui/accordion/Accordion.vue'
import AccordionContent from '@/components/ui/accordion/AccordionContent.vue'
import AccordionItem from '@/components/ui/accordion/AccordionItem.vue'
import AccordionTrigger from '@/components/ui/accordion/AccordionTrigger.vue'
import type { PropType } from 'vue'

export interface IAccordionItem {
  title: string
  text: string
}

defineProps({
  items: {
    type: Array as PropType<IAccordionItem[]>,
    required: true
  }
})
</script>

<template>
  <Accordion type="single" collapsible>
    <AccordionItem :value="`item-${item.title}`" :key="item.title" v-for="item in items">
      <AccordionTrigger>{{ item.title }}</AccordionTrigger>
      <AccordionContent>
        {{ item.text }}
      </AccordionContent>
    </AccordionItem>
  </Accordion>
</template>
