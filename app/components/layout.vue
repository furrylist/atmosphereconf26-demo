<script setup lang="ts">
import "@fontsource-variable/figtree";
defineProps<{ mainClass?: string }>();
useHeadSafe({
  bodyAttrs: {
    class: "bg-[#151d28] text-white",
  },
});
</script>

<template>
  <div class="flex justify-center">
    <Sidebar class="max-md:hidden" />
    <main
      class="md:w-150 w-full border-l border-r border-[#2C3a4e] h-screen overflow-x-hidden text-wrap wrap-anywhere overflow-y-auto"
      :class="mainClass"
    >
      <slot />
    </main>
    <SidebarMeta />
  </div>
</template>
