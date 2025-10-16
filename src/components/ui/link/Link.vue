<template>
  <a :href="href" class="cursor-pointer hover:text-primary" :class="{ 'text-primary': active }">
    <slot />
  </a>
</template>

<script setup lang="ts">
defineProps({
  href: String,
  active: Boolean
})
</script>
