<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    logo?: string
    institution?: string
    university?: string
  }>(),
  {
    logo: '/logo-unlp-info.png',
    institution: 'Facultad de Informática',
    university: 'Universidad Nacional de La Plata',
  },
)
</script>

<template>
  <div class="slidev-layout unlp-end relative w-full h-full overflow-hidden flex flex-col items-center justify-center text-center bg-[#FCFBFB] dark:bg-[#141212] px-14 py-12">
    <!-- Top & bottom institutional bars -->
    <div
      class="absolute top-0 left-0 right-0 h-2.5"
      style="background: linear-gradient(90deg, #5B080B 0%, #8A0E12 50%, #5B080B 100%);"
    />
    <div
      class="absolute bottom-0 left-0 right-0 h-2.5"
      style="background: linear-gradient(90deg, #5B080B 0%, #8A0E12 50%, #5B080B 100%);"
    />

    <!-- Subtle radial accent -->
    <div class="pointer-events-none absolute w-130 h-130 rounded-full bg-[#8A0E12]/[0.035]" />

    <div class="relative z-10 flex flex-col items-center">
      <div class="p-2.5 rounded-full bg-white shadow-md ring-1 ring-[#8A0E12]/15 mb-6">
        <img
          :src="props.logo"
          :alt="props.institution"
          class="w-24 h-24 object-contain"
        />
      </div>

      <div class="end-content">
        <slot />
      </div>

      <div class="mt-8 pt-4 border-t border-[#8A0E12]/20 text-xs uppercase tracking-[0.16em] text-[#606062] dark:text-neutral-400">
        {{ props.institution }} - {{ props.university }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.unlp-end :deep(h1) {
  color: #8A0E12;
  font-size: 3.4rem;
  line-height: 1.1;
  font-weight: 700;
  margin-left: 0;
  margin-bottom: 0.75rem;
}

.dark .unlp-end :deep(h1) {
  color: #f0767a;
}

.unlp-end :deep(p) {
  color: #606062;
  opacity: 1;
  font-size: 1.25rem;
  margin-top: 0;
}

.dark .unlp-end :deep(p) {
  color: #d4d4d8;
}
</style>
