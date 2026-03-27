<script setup lang="ts">
const links: Array<{
  icon: string;
  label: string;
  href?: string;
}> = [
  {
    icon: "fe:home",
    label: "Home",
    href: "/",
  },
  {
    icon: "fe:search",
    label: "Explore",
  },
  {
    icon: "fe:bell",
    label: "Notifications",
  },
  {
    icon: "fe:commenting",
    label: "Chat",
  },
  {
    icon: "fe:hash",
    label: "Feeds",
  },
  {
    icon: "fe:users",
    label: "Communities",
    href: "/communities",
  },
  {
    icon: "fe:list-bullet",
    label: "Lists",
  },
  {
    icon: "fe:bookmark",
    label: "Saved",
  },
  {
    icon: "fe:user",
    label: "Profile",
  },
  {
    icon: "fe:gear",
    label: "Settings",
  },
];
</script>

<template>
  <aside>
    <button
      class="p-3 flex items-center gap-2 hover:bg-gray-400/10 aria-selected:bg-gray-400/15 rounded-full cursor-pointer"
    >
      <img
        height="32"
        width="32"
        class="rounded-full"
        src="https://furryli.st/placeholder-avatar.png"
        alt="A gray silhouette of a fox."
      />
      <div class="text-xs truncate text-left">
        <p>Orange Beans 🧡</p>
        <div class="text-gray-400 truncate">@orangebeans.furryli.st</div>
      </div>
    </button>

    <div>
      <button
        v-for="button in links"
        :key="button.icon"
        class="px-4 py-2.5 text-lg gap-1.5 hover:bg-gray-400/10 aria-selected:bg-gray-400/15 disabled:hover:bg-gray-700/10 w-full cursor-pointer disabled:cursor-not-allowed rounded-full flex items-center"
        :disabled="!button.href"
        :aria-selected="button.href === $route.path"
        @click.capture="$router.push(button.href!)"
      >
        <Icon :name="button.icon" size="24" /> {{ button.label }}
      </button>
    </div>
  </aside>
</template>
