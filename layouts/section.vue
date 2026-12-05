<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    number?: string
    tag?: string
    logo?: string
  }>(),
  {
    number: '',
    tag: '',
    logo: '/logo-unlp-info.png',
  },
)
</script>

<template>
  <div
    class="slidev-layout unlp-section relative w-full h-full overflow-hidden flex flex-col justify-between px-16 py-11 text-white"
    style="background: linear-gradient(135deg, #8A0E12 0%, #6B0A0E 55%, #460508 100%);"
  >
    <!-- Subtle left architectural accent bar -->
    <div class="pointer-events-none absolute top-0 bottom-0 left-0 w-2.5 bg-white/25" />

    <!-- Subtle decorative geometric rings -->
    <div
      class="pointer-events-none absolute -right-24 -top-24 w-96 h-96 rounded-full border-[2px] border-white/10"
    />
    <div
      class="pointer-events-none absolute -right-10 -top-10 w-72 h-72 rounded-full border-[1px] border-white/12"
    />

    <!-- Top header bar: badge + UNLP logo -->
    <div class="relative z-10 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <span
          v-if="props.number"
          class="px-3 py-1 rounded-md bg-white text-[#8A0E12] font-mono text-xs font-bold tracking-widest uppercase shadow-sm"
        >
          Tema {{ props.number }}
        </span>
        <span
          v-if="props.tag"
          class="px-3 py-1 rounded-md bg-white/12 border border-white/25 text-white/95 text-xs font-medium tracking-wider uppercase"
        >
          {{ props.tag }}
        </span>
      </div>


    </div>

    <!-- Main title + description -->
    <div class="relative z-10 my-auto max-w-3xl text-left">
      <slot />
    </div>

    <!-- Bottom institutional strip -->
    <div class="relative z-10 flex items-center justify-between text-[11px] uppercase tracking-[0.14em] text-white/60 border-t border-white/18 pt-3.5">
      <span>Facultad de Informática - UNLP</span>
      <span>Proyecto de Software - Integración, testeo y organización</span>
    </div>
  </div>
</template>

<style scoped>
.unlp-section :deep(h1) {
  color: #ffffff !important;
  font-size: 3.15rem;
  line-height: 1.12;
  font-weight: 700;
  margin-left: 0;
  margin-bottom: 1.25rem;
  padding-bottom: 1.15rem;
  position: relative;
}

.unlp-section :deep(h1)::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  width: 4.5rem;
  height: 3.5px;
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.82);
}

.unlp-section :deep(p) {
  color: rgba(255, 255, 255, 0.88) !important;
  opacity: 1 !important;
  font-size: 1.2rem;
  line-height: 1.6;
  max-width: 42rem;
  margin-top: 0;
}
</style>
