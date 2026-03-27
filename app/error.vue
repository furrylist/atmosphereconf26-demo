<script setup lang="ts">
import type { NuxtError } from "#app";

const props = defineProps({
  error: Object as () => NuxtError,
});

const goHome = () => clearError({ redirect: "/" });
</script>

<template>
  <Layout main-class="p-3 flex items-center">
    <div class="flex items-center flex-col w-full mb-40">
      <h1 class="text-xl font-bold">An error occurred</h1>
      <h2 class="text-lg mb-8">{{ error?.message }}</h2>
      <Button @click="goHome">Go home</Button>
    </div>
  </Layout>
</template>
