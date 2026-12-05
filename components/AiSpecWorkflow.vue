<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks, $nav, $page } = useSlideContext()

const step = computed(() => {
  const raw = typeof $clicks.value === 'number' ? $clicks.value : 0
  return Math.min(Math.max(raw, 0), 2)
})

const showPlan = computed(() => step.value >= 1)
const showAudit = computed(() => step.value >= 2)

function goToStep(index: number) {
  if ($nav.value && typeof $page.value === 'number') {
    $nav.value.go($page.value, index)
  }
}
</script>

<template>
  <div class="w-full flex flex-col gap-2.5">
    <!-- Top step controls synced with Slidev clicks -->
    <div class="flex items-center justify-between text-xs">
      <div class="flex items-center gap-1.5">
        <button
          type="button"
          class="px-2.5 py-1 rounded-md font-mono text-[11px] border transition-colors cursor-pointer"
          :class="
            step === 0
              ? 'bg-[#8A0E12] text-white border-[#8A0E12]'
              : 'bg-white text-[#606062] border-neutral-300 hover:border-[#8A0E12]/50'
          "
          @click="goToStep(0)"
        >
          0. Fuente de verdad
        </button>
        <button
          type="button"
          class="px-2.5 py-1 rounded-md font-mono text-[11px] border transition-colors cursor-pointer"
          :class="
            step === 1
              ? 'bg-[#8A0E12] text-white border-[#8A0E12]'
              : 'bg-white text-[#606062] border-neutral-300 hover:border-[#8A0E12]/50'
          "
          @click="goToStep(1)"
        >
          1. Planificación e implementación
        </button>
        <button
          type="button"
          class="px-2.5 py-1 rounded-md font-mono text-[11px] border transition-colors cursor-pointer"
          :class="
            step === 2
              ? 'bg-[#8A0E12] text-white border-[#8A0E12]'
              : 'bg-white text-[#606062] border-neutral-300 hover:border-[#8A0E12]/50'
          "
          @click="goToStep(2)"
        >
          2. Auditoría del código
        </button>
      </div>
      <span class="text-[11px] text-[#606062]">
        Enfoque adoptado en Etapa 1 y Etapa 2
      </span>
    </div>

    <!-- Side-by-side comparison -->
    <div class="grid grid-cols-2 gap-4">
      <!-- Left: Ad-hoc task prompting -->
      <div class="rounded-xl border border-neutral-300/90 bg-white p-3 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-1.5">
            <div>
              <div class="text-xs font-bold uppercase tracking-wider text-[#606062]">
                Prompts específicos por tarea
              </div>
              <div class="text-[11px] text-neutral-500 mt-0.5">
                Redacción manual ad-hoc en cada chat
              </div>
            </div>
            <span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-neutral-100 text-neutral-600 border border-neutral-200">
              Evitado
            </span>
          </div>

          <svg viewBox="0 0 380 116" class="w-full h-auto my-0.5">
            <!-- Prompt box -->
            <rect x="10" y="32" width="98" height="52" rx="8" fill="#F4F4F5" stroke="#A1A1AA" stroke-width="1.5" />
            <text x="59" y="54" fill="#3F3F46" class="sw-node">Prompt ad-hoc</text>
            <text x="59" y="70" fill="#71717A" class="sw-sub">copiado a mano</text>

            <!-- Arrow 1 -->
            <line
              x1="108"
              y1="58"
              x2="138"
              y2="58"
              stroke="#A1A1AA"
              stroke-width="2.2"
              stroke-dasharray="4 3"
            />
            <polygon points="136,53 144,58 136,63" fill="#A1A1AA" />

            <!-- Agent box -->
            <rect
              x="146"
              y="32"
              width="90"
              height="52"
              rx="8"
              :fill="showPlan ? '#E4E4E7' : '#FAFAFA'"
              stroke="#71717A"
              stroke-width="1.5"
              class="sw-anim"
            />
            <text x="191" y="54" fill="#27272A" class="sw-node">Agente IA</text>
            <text x="191" y="70" fill="#71717A" class="sw-sub">contexto parcial</text>

            <!-- Arrow 2 -->
            <g :opacity="showPlan ? 1 : 0.25" class="sw-anim">
              <line x1="236" y1="58" x2="264" y2="58" stroke="#71717A" stroke-width="2.2" />
              <polygon points="262,53 270,58 262,63" fill="#71717A" />
              <rect x="272" y="32" width="98" height="52" rx="8" fill="#F4F4F5" stroke="#71717A" stroke-width="1.5" />
              <text x="321" y="54" fill="#27272A" class="sw-node">Código aislado</text>
              <text x="321" y="70" fill="#71717A" class="sw-sub">posibles desvíos</text>
            </g>

            <!-- Warning pill -->
            <g :opacity="showPlan ? 1 : 0" class="sw-anim" transform="translate(190, 13)">
              <rect x="-105" y="-9" width="210" height="18" rx="4" fill="#FEF3C7" stroke="#D97706" stroke-opacity="0.45" />
              <text y="3" fill="#B45309" class="sw-pill">Reglas repetidas y contexto fragmentado</text>
            </g>
          </svg>
        </div>

        <ul class="text-[11px] text-[#606062] space-y-1 mt-1 pl-0 list-none">
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-neutral-400 font-bold">✕</span>
            <span>Obliga a re-explicar arquitectura y restricciones en cada tarea.</span>
          </li>
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-neutral-400 font-bold">✕</span>
            <span>Riesgo de saltear validaciones, permisos o criterios de evaluación.</span>
          </li>
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-neutral-400 font-bold">✕</span>
            <span>Resultados variables según cómo redacta cada integrante.</span>
          </li>
        </ul>
      </div>

      <!-- Right: Spec-driven with Issues + Docs + AGENTS.md -->
      <div class="rounded-xl border-2 border-[#8A0E12]/55 bg-[#FCF8F8] p-3 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-1.5">
            <div>
              <div class="text-xs font-bold uppercase tracking-wider text-[#8A0E12]">
                Issues, requisitos y AGENTS.md
              </div>
              <div class="text-[11px] text-[#8A0E12]/85 mt-0.5">
                Planificación directa desde la documentación
              </div>
            </div>
            <span class="px-2 py-0.5 rounded text-[10px] font-bold bg-[#8A0E12] text-white">
              Nuestro flujo
            </span>
          </div>

          <svg viewBox="0 0 380 116" class="w-full h-auto my-0.5">
            <!-- 3 Truth sources -->
            <rect x="6" y="6" width="110" height="28" rx="6" fill="#EFF6FF" stroke="#1D4ED8" stroke-width="1.4" />
            <text x="61" y="23.5" fill="#1D4ED8" class="sw-source">Issues / HUs</text>

            <rect x="6" y="44" width="110" height="28" rx="6" fill="#FFFBEB" stroke="#D97706" stroke-width="1.4" />
            <text x="61" y="61.5" fill="#B45309" class="sw-source">Consigna + CRI-XX</text>

            <rect x="6" y="82" width="110" height="28" rx="6" fill="#8A0E12" />
            <text x="61" y="99.5" fill="#FFFFFF" class="sw-source">AGENTS.md</text>

            <!-- Converging curves -->
            <path d="M 116 20 C 132 20, 132 50, 146 50" fill="none" stroke="#1D4ED8" stroke-width="2" />
            <line x1="116" y1="58" x2="146" y2="58" stroke="#D97706" stroke-width="2" />
            <path d="M 116 96 C 132 96, 132 66, 146 66" fill="none" stroke="#8A0E12" stroke-width="2" />

            <!-- Agent planner -->
            <rect
              x="148"
              y="26"
              width="94"
              height="64"
              rx="8"
              :fill="showPlan ? '#FFFFFF' : '#FDF2F2'"
              stroke="#8A0E12"
              :stroke-width="showPlan ? 2.2 : 1.5"
              class="sw-anim"
            />
            <text x="195" y="52" fill="#8A0E12" class="sw-node">Planificación</text>
            <text x="195" y="68" fill="#606062" class="sw-sub">del agente</text>

            <!-- Output arrow + result -->
            <g :opacity="showPlan ? 1 : 0.25" class="sw-anim">
              <line x1="242" y1="58" x2="268" y2="58" stroke="#8A0E12" stroke-width="2.4" />
              <polygon points="266,53 274,58 266,63" fill="#8A0E12" />
              <rect x="276" y="26" width="98" height="64" rx="8" fill="#8A0E12" />
              <text x="325" y="52" fill="#FFFFFF" class="sw-node">Desarrollo</text>
              <text x="325" y="68" fill="rgba(255,255,255,0.86)" class="sw-sub">consistente y trazable</text>
            </g>
          </svg>
        </div>

        <ul class="text-[11px] text-[#201E1E] space-y-1 mt-1 pl-0 list-none">
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-[#8A0E12] font-bold">✓</span>
            <span><strong>Issues, enunciado y rúbrica</strong> definen el <em>qué</em> sin reescribir prompts.</span>
          </li>
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-[#8A0E12] font-bold">✓</span>
            <span><strong>AGENTS.md</strong> aporta el estado actual y las reglas de diseño del sistema.</span>
          </li>
          <li class="flex items-start gap-1.5 !m-0 !p-0">
            <span class="text-[#8A0E12] font-bold">✓</span>
            <span>El agente <strong>planifica e implementa</strong> respetando contratos y capas existentes.</span>
          </li>
        </ul>
      </div>
    </div>

    <!-- Bottom callout: Audit and code review loop -->
    <div
      class="rounded-xl border px-4 py-2.5 flex items-center justify-between gap-4 transition-all duration-350"
      :class="
        showAudit
          ? 'border-[#8A0E12]/45 bg-[#1D1A1B] text-white shadow-md opacity-100'
          : 'border-neutral-200 bg-neutral-50 text-neutral-500 opacity-60'
      "
    >
      <div class="flex items-center gap-3 min-w-0">
        <span
          class="px-2.5 py-1 rounded-md font-mono text-xs font-bold shrink-0"
          :class="showAudit ? 'bg-[#8A0E12] text-white' : 'bg-neutral-200 text-neutral-600'"
        >
          Auditoría
        </span>
        <div class="text-[11.5px] leading-snug">
          Cada cambio se contrasta contra la HU y
          <span
            class="font-mono font-semibold px-1 py-0.5 rounded text-[10.5px]"
            :class="showAudit ? 'bg-white/12 text-[#f5989b]' : 'bg-neutral-200 text-neutral-600'"
          >CRI-XX</span>
          con pruebas y revisión (<span
            class="font-mono font-semibold"
            :class="showAudit ? 'text-sky-300' : 'text-neutral-600'"
          >revisor-codigo</span>, máx. 3 rondas).
        </div>
      </div>
      <span
        class="hidden sm:inline-block shrink-0 font-mono text-[10px] font-semibold px-2.5 py-1 rounded border"
        :class="
          showAudit
            ? 'bg-white/10 border-white/20 text-emerald-300'
            : 'bg-white border-neutral-200 text-neutral-500'
        "
      >
        APROBADO | CAMBIOS REQUERIDOS
      </span>
    </div>
  </div>
</template>

<style scoped>
.sw-anim {
  transition: opacity 0.4s ease, fill 0.35s ease, stroke 0.35s ease;
}

.sw-node {
  font-size: 10.5px;
  font-weight: 700;
  text-anchor: middle;
}

.sw-sub {
  font-size: 8.8px;
  font-weight: 500;
  text-anchor: middle;
}

.sw-source {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.2px;
  font-weight: 700;
  text-anchor: middle;
}

.sw-pill {
  font-size: 8.8px;
  font-weight: 700;
  text-anchor: middle;
}
</style>
