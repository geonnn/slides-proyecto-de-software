<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const { currentLayout, currentPage, total } = useNav()

const showChrome = computed(() => {
  const layout = currentLayout.value || 'default'
  return !['cover', 'section', 'end'].includes(layout)
})
</script>

<template>
  <template v-if="showChrome">
    <!-- Top institutional accent bar -->
    <div
      class="pointer-events-none absolute top-0 left-0 right-0 h-1.5 z-20"
      style="background: linear-gradient(90deg, #8A0E12 0%, #B31B20 65%, #5B080B 100%);"
    />

    <!-- Bottom institutional footer -->
    <footer
      class="pointer-events-none absolute bottom-0 left-0 right-0 px-8 py-2.5 flex items-center justify-between text-xs border-t border-[#8A0E12]/12 bg-white/90 dark:bg-[#121212]/90 z-20"
    >
      <div class="flex items-center gap-2.5 text-[#606062] dark:text-neutral-300">
        <img
          src="/logo-unlp-info.png"
          alt="Facultad de Informática UNLP"
          class="w-5 h-5 object-contain"
        />
        <span class="font-semibold text-[#201E1E] dark:text-neutral-100">Facultad de Informática</span>
        <span class="opacity-40">-</span>
        <span>UNLP</span>
        <span class="opacity-40">-</span>
        <span class="text-[#8A0E12] dark:text-[#e2555a] font-medium">Proyecto de Software</span>
      </div>

      <div class="flex items-center gap-2 font-mono text-[11px]">
        <span class="px-2 py-0.5 rounded bg-[#8A0E12]/10 text-[#8A0E12] dark:text-[#f0767a] font-semibold">
          {{ currentPage }} / {{ total }}
        </span>
      </div>
    </footer>
  </template>
</template>
