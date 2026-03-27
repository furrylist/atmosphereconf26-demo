<script setup lang="ts">
const props = defineProps<{ variant?: "default" }>();
const classes = computed(() => {
  return "bg-blue-600 hover:bg-blue-500";
});
</script>

<template>
  <button class="px-3 py-1.5 rounded-full cursor-pointer" :class="classes">
    <slot />
  </button>
</template>
