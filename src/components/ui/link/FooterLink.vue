<template>
  <a
    :href="href"
    class="cursor-pointer text-gray-400 hover:text-primary"
    :class="{ 'text-primary': active }"
  >
    <slot />
  </a>
</template>

<script setup lang="ts">
defineProps({
  href: String,
  active: Boolean
})
</script>
