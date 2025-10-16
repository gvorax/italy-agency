<script setup lang="ts">
defineProps({
  href: String,
  active: Boolean
})
</script>

<template>
  <div class="cursor-pointer hover:text-primary">
    <slot />
  </div>
</template>
