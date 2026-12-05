<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    eyebrow?: string
    institution?: string
    university?: string
    logo?: string
  }>(),
  {
    eyebrow: 'Proyecto de Software · Tema 4',
    institution: 'Facultad de Informática',
    university: 'Universidad Nacional de La Plata',
    logo: '/logo-unlp-info.png',
  },
)
</script>

<template>
  <div class="slidev-layout unlp-cover relative w-full h-full overflow-hidden flex items-center bg-[#FCFBFB] dark:bg-[#141212] px-14 py-12">
    <!-- Left institutional vertical accent band -->
    <div
      class="absolute top-0 bottom-0 left-0 w-3.5"
      style="background: linear-gradient(180deg, #8A0E12 0%, #5B080B 100%);"
    />

    <!-- Subtle decorative geometric rings -->
    <div
      class="pointer-events-none absolute -right-24 -top-24 w-110 h-110 rounded-full border-[28px] border-[#8A0E12]/[0.045]"
    />
    <div
      class="pointer-events-none absolute -right-8 -bottom-32 w-88 h-88 rounded-full bg-[#8A0E12]/[0.035]"
    />

    <!-- Main two-column composition -->
    <div class="relative z-10 w-full flex items-center justify-between gap-12 pl-4">
      <div class="flex-1 min-w-0 text-left">
        <!-- Eyebrow pill -->
        <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-[#8A0E12]/10 border border-[#8A0E12]/20 mb-6">
          <span class="w-2 h-2 rounded-full bg-[#8A0E12]" />
          <span class="text-xs font-semibold uppercase tracking-[0.14em] text-[#8A0E12] dark:text-[#f0767a]">
            {{ props.eyebrow }}
          </span>
        </div>

        <!-- Slide content (title, subtitle, optional metadata) -->
        <div class="cover-content">
          <slot />
        </div>
      </div>

      <!-- Institutional emblem -->
      <div class="shrink-0 flex flex-col items-center text-center w-64">
        <div class="p-3 rounded-full bg-white shadow-lg ring-1 ring-[#8A0E12]/15">
          <img
            :src="props.logo"
            :alt="props.institution"
            class="w-48 h-48 object-contain"
          />
        </div>
        <div class="mt-4">
          <div class="text-sm font-bold tracking-wide text-[#201E1E] dark:text-neutral-100">
            {{ props.institution }}
          </div>
          <div class="text-[10px] uppercase tracking-[0.09em] whitespace-nowrap text-[#606062] dark:text-neutral-400 mt-0.5">
            {{ props.university }}
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom thin rule -->
    <div class="pointer-events-none absolute bottom-5 left-18 right-14 flex items-center justify-between text-[11px] tracking-wider uppercase text-[#606062]/75 dark:text-neutral-400 border-t border-[#8A0E12]/15 pt-3">
      <span>{{ props.institution }} - UNLP</span>
      <span>Proyecto de Software</span>
    </div>
  </div>
</template>

<style scoped>
.unlp-cover :deep(h1) {
  color: #8A0E12;
  font-size: 2.75rem;
  line-height: 1.14;
  font-weight: 700;
  margin-left: 0;
  margin-bottom: 1.15rem;
  position: relative;
  padding-bottom: 1rem;
}

.dark .unlp-cover :deep(h1) {
  color: #f0767a;
}

.unlp-cover :deep(h1)::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  width: 4.5rem;
  height: 4px;
  border-radius: 9999px;
  background: linear-gradient(90deg, #8A0E12 0%, #B31B20 100%);
}

.unlp-cover :deep(p) {
  color: #606062;
  opacity: 1;
  font-size: 1.1rem;
  line-height: 1.55;
  margin-top: 0;
  margin-bottom: 0.5rem;
}

.dark .unlp-cover :deep(p) {
  color: #d4d4d8;
}
</style>
