<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks, $nav, $page } = useSlideContext()

const step = computed(() => {
  const raw = typeof $clicks.value === 'number' ? $clicks.value : 0
  return Math.min(Math.max(raw, 0), 2)
})

const merged = computed(() => step.value >= 1)
const showNoEdit = computed(() => step.value >= 2)

function goToStep(index: number) {
  if ($nav.value && typeof $page.value === 'number') {
    $nav.value.go($page.value, index)
  }
}
</script>

<template>
  <div class="w-full flex flex-col gap-3">
    <!-- Top toggle controls synced with clicks -->
    <div class="flex items-center justify-between text-xs">
      <div class="flex items-center gap-1.5">
        <button
          type="button"
          class="px-2.5 py-1 rounded-md font-mono text-[11px] border transition-colors cursor-pointer"
          :class="step === 0 ? 'bg-[#8A0E12] text-white border-[#8A0E12]' : 'bg-white text-[#606062] border-neutral-300 hover:border-[#8A0E12]/50'"
          @click="goToStep(0)"
        >
          0. Antes del merge
        </button>
        <button
          type="button"
          class="px-2.5 py-1 rounded-md font-mono text-[11px] border transition-colors cursor-pointer"
          :class="step === 1 ? 'bg-[#8A0E12] text-white border-[#8A0E12]' : 'bg-white text-[#606062] border-neutral-300 hover:border-[#8A0E12]/50'"
          @click="goToStep(1)"
        >
          1. Resultado del merge
        </button>
        <button
          type="button"
          class="px-2.5 py-1 rounded-md font-mono text-[11px] border transition-colors cursor-pointer"
          :class="step === 2 ? 'bg-[#8A0E12] text-white border-[#8A0E12]' : 'bg-white text-[#606062] border-neutral-300 hover:border-[#8A0E12]/50'"
          @click="goToStep(2)"
        >
          2. Flag --no-edit
        </button>
      </div>
      <span class="text-[11px] text-[#606062]">
        Comparación tras hacer <code class="font-mono text-[#8A0E12]">git rebase dev</code>
      </span>
    </div>

    <!-- Side-by-side comparison cards -->
    <div class="grid grid-cols-2 gap-4">
      <!-- Left: Fast-Forward (default) -->
      <div class="rounded-xl border border-neutral-300/90 bg-white p-3.5 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-2">
            <div>
              <div class="text-xs font-bold uppercase tracking-wider text-[#606062]">
                Sin --no-ff (Fast-Forward)
              </div>
              <div class="font-mono text-[11px] text-neutral-500 mt-0.5">
                git merge feat/mi-rama
              </div>
            </div>
            <span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-neutral-100 text-neutral-600 border border-neutral-200">
              Por defecto
            </span>
          </div>

          <svg viewBox="0 0 380 128" class="w-full h-auto my-1">
            <!-- Base dev lane -->
            <line x1="20" y1="50" x2="360" y2="50" stroke="#606062" stroke-opacity="0.14" stroke-width="2" stroke-dasharray="4 4" />
            <line x1="55" y1="50" x2="135" y2="50" stroke="#606062" stroke-width="3" />

            <!-- Before merge: angled branch. After merge: flat straight line -->
            <path
              v-if="!merged"
              d="M 135 50 C 165 50, 165 100, 205 100 L 285 100"
              fill="none"
              stroke="#1D4ED8"
              stroke-width="3"
              class="cmp-anim"
            />
            <line
              v-else
              x1="135"
              y1="50"
              x2="295"
              y2="50"
              stroke="#606062"
              stroke-width="3.5"
              class="cmp-anim"
            />

            <!-- D1, D2 -->
            <g transform="translate(55, 50)">
              <circle r="12" fill="#606062" stroke="#fff" stroke-width="2" />
              <text y="3.5" fill="#fff" class="cmp-commit">D1</text>
            </g>
            <g transform="translate(135, 50)">
              <circle r="12" fill="#606062" stroke="#fff" stroke-width="2" />
              <text y="3.5" fill="#fff" class="cmp-commit">D2</text>
            </g>

            <!-- F1' and F2 flatten onto dev line on fast-forward -->
            <g :style="{ transform: merged ? 'translate(215px, 50px)' : 'translate(205px, 100px)' }" class="cmp-anim">
              <circle r="12" :fill="merged ? '#606062' : '#1D4ED8'" stroke="#fff" stroke-width="2" class="cmp-anim" />
              <text y="3.5" fill="#fff" class="cmp-commit-sm">F1'</text>
            </g>
            <g :style="{ transform: merged ? 'translate(295px, 50px)' : 'translate(285px, 100px)' }" class="cmp-anim">
              <circle r="12" :fill="merged ? '#606062' : '#1D4ED8'" stroke="#fff" stroke-width="2" class="cmp-anim" />
              <text y="3.5" fill="#fff" class="cmp-commit">F2</text>
            </g>

            <!-- dev pointer moves straight to F2 -->
            <g :style="{ transform: merged ? 'translate(295px, 18px)' : 'translate(135px, 18px)' }" class="cmp-anim">
              <line x1="0" y1="9" x2="0" y2="20" stroke="#606062" stroke-width="1.3" stroke-opacity="0.5" />
              <rect x="-20" y="-9" width="40" height="18" rx="4" fill="#606062" />
              <text y="3.5" fill="#fff" class="cmp-pill">dev</text>
            </g>
          </svg>
        </div>

        <ul class="text-[11.5px] text-[#606062] space-y-1 mt-1 pl-0 list-none">
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-neutral-400 font-bold">✕</span>
            <span>Solo avanza el puntero <code class="font-mono">dev</code> en línea recta.</span>
          </li>
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-neutral-400 font-bold">✕</span>
            <span>Se pierde la noción de qué commits pertenecieron a la rama.</span>
          </li>
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-neutral-400 font-bold">✕</span>
            <span>Revertir la funcionalidad exige revertir varios commits.</span>
          </li>
        </ul>
      </div>

      <!-- Right: --no-ff (Our Workflow) -->
      <div class="rounded-xl border-2 border-[#8A0E12]/55 bg-[#FCF8F8] p-3.5 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-2">
            <div>
              <div class="text-xs font-bold uppercase tracking-wider text-[#8A0E12]">
                Con --no-ff (No Fast-Forward)
              </div>
              <div class="font-mono text-[11px] text-[#8A0E12]/85 mt-0.5">
                git merge --no-ff --no-edit feat/mi-rama
              </div>
            </div>
            <span class="px-2 py-0.5 rounded text-[10px] font-bold bg-[#8A0E12] text-white">
              Nuestro flujo
            </span>
          </div>

          <svg viewBox="0 0 380 128" class="w-full h-auto my-1">
            <!-- Base dev lane -->
            <line x1="20" y1="50" x2="360" y2="50" stroke="#8A0E12" stroke-opacity="0.14" stroke-width="2" stroke-dasharray="4 4" />
            <line x1="55" y1="50" x2="135" y2="50" stroke="#8A0E12" stroke-width="3" />

            <!-- dev top straight line to M1 -->
            <line
              x1="135"
              y1="50"
              x2="332"
              y2="50"
              stroke="#8A0E12"
              stroke-width="3"
              :opacity="merged ? 1 : 0"
              class="cmp-anim"
            />

            <!-- Branch bubble preserved! -->
            <path d="M 135 50 C 160 50, 160 100, 192 100 L 268 100" fill="none" stroke="#1D4ED8" stroke-width="3" />
            <path
              d="M 268 100 C 300 100, 300 50, 332 50"
              fill="none"
              stroke="#8A0E12"
              stroke-width="3"
              :opacity="merged ? 1 : 0"
              class="cmp-anim"
            />

            <!-- Commits -->
            <g transform="translate(55, 50)">
              <circle r="12" fill="#8A0E12" stroke="#fff" stroke-width="2" />
              <text y="3.5" fill="#fff" class="cmp-commit">D1</text>
            </g>
            <g transform="translate(135, 50)">
              <circle r="12" fill="#8A0E12" stroke="#fff" stroke-width="2" />
              <text y="3.5" fill="#fff" class="cmp-commit">D2</text>
            </g>
            <g transform="translate(192, 100)">
              <circle r="12" fill="#1D4ED8" stroke="#fff" stroke-width="2" />
              <text y="3.5" fill="#fff" class="cmp-commit-sm">F1'</text>
            </g>
            <g transform="translate(268, 100)">
              <circle r="12" fill="#1D4ED8" stroke="#fff" stroke-width="2" />
              <text y="3.5" fill="#fff" class="cmp-commit">F2</text>
            </g>

            <!-- Merge commit M1 -->
            <g transform="translate(332, 50)" :opacity="merged ? 1 : 0" class="cmp-anim">
              <circle r="16.5" fill="none" stroke="#8A0E12" stroke-opacity="0.3" stroke-width="2" />
              <circle r="12.5" fill="#8A0E12" stroke="#fff" stroke-width="2" />
              <text y="3.5" fill="#fff" class="cmp-commit">M1</text>
            </g>

            <!-- dev pointer advances to M1 -->
            <g :style="{ transform: merged ? 'translate(332px, 18px)' : 'translate(135px, 18px)' }" class="cmp-anim">
              <line x1="0" y1="9" x2="0" y2="20" stroke="#8A0E12" stroke-width="1.3" stroke-opacity="0.5" />
              <rect x="-20" y="-9" width="40" height="18" rx="4" fill="#8A0E12" />
              <text y="3.5" fill="#fff" class="cmp-pill">dev</text>
            </g>
          </svg>
        </div>

        <ul class="text-[11.5px] text-[#201E1E] space-y-1 mt-1 pl-0 list-none">
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-[#8A0E12] font-bold">✓</span>
            <span>Fuerza siempre un <strong>merge commit (M1)</strong> con dos padres.</span>
          </li>
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-[#8A0E12] font-bold">✓</span>
            <span>Preserva la historia agrupada de la rama en el gráfico de GitLab.</span>
          </li>
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-[#8A0E12] font-bold">✓</span>
            <span>Permite revertir toda la feature con un solo <code class="font-mono text-[#8A0E12]">git revert -m 1 M1</code>.</span>
          </li>
        </ul>
      </div>
    </div>

    <!-- Bottom callout: --no-edit explanation -->
    <div
      class="rounded-xl border px-4 py-2.5 flex items-center justify-between gap-4 transition-all duration-350"
      :class="showNoEdit
        ? 'border-[#8A0E12]/45 bg-[#1D1A1B] text-white shadow-md opacity-100 translate-y-0'
        : 'border-neutral-200 bg-neutral-50 text-neutral-500 opacity-55'"
    >
      <div class="flex items-center gap-3 min-w-0">
        <span
          class="px-2.5 py-1 rounded-md font-mono text-xs font-bold shrink-0"
          :class="showNoEdit ? 'bg-[#8A0E12] text-white' : 'bg-neutral-200 text-neutral-600'"
        >
          --no-edit
        </span>
        <div class="text-xs leading-snug">
          Evita que Git abra el editor interactivo para pedir un mensaje de merge: acepta directamente el mensaje automático por defecto.
        </div>
      </div>
      <code
        class="hidden sm:block shrink-0 font-mono text-[10.5px] px-2.5 py-1 rounded border"
        :class="showNoEdit ? 'bg-white/10 border-white/15 text-emerald-300' : 'bg-white border-neutral-200 text-neutral-400'"
      >
        Merge branch 'feat/mi-rama' into dev
      </code>
    </div>
  </div>
</template>

<style scoped>
.cmp-anim {
  transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1),
    opacity 0.4s ease,
    fill 0.35s ease;
}

.cmp-commit {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.5px;
  font-weight: 700;
  text-anchor: middle;
}

.cmp-commit-sm {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9px;
  font-weight: 700;
  text-anchor: middle;
}

.cmp-pill {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.5px;
  font-weight: 700;
  text-anchor: middle;
}
</style>
