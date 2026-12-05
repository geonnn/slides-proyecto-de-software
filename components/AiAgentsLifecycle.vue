<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

interface LifecycleStep {
  id: number
  short: string
  title: string
  detail: string
  ruleLabel: string
  ruleValue: string
}

const { $clicks, $nav, $page } = useSlideContext()

const steps: LifecycleStep[] = [
  {
    id: 0,
    short: '0. Consultar',
    title: 'Lectura inicial del estado y restricciones',
    detail:
      'Antes de tocar código, el agente lee AGENTS.md para conocer la arquitectura MVC, el stack obligatorio, los criterios CRI-XX aplicables y los pendientes vigentes.',
    ruleLabel: 'Entrada obligatoria',
    ruleValue: 'AGENTS.md + graphify query',
  },
  {
    id: 1,
    short: '1. Reevaluar',
    title: 'Reevaluación contra el código real',
    detail:
      'Regla explícita antes de ejecutar comandos: contrastar lo documentado con los archivos, rutas, tests y base de datos actuales, sin asumir que un informe viejo sigue vigente.',
    ruleLabel: 'Regla anti-desactualización',
    ruleValue: 'Contrastar CRI-XX vs código real',
  },
  {
    id: 2,
    short: '2. Implementar',
    title: 'Implementación, pruebas y auditoría',
    detail:
      'El agente implementa respetando las capas, ejecuta pruebas automatizadas (pytest, build, Chrome) y somete el diff al flujo de revisión de código antes de darlo por cerrado.',
    ruleLabel: 'Evidencia requerida',
    ruleValue: 'pytest · build · revisor-codigo',
  },
  {
    id: 3,
    short: '3. Actualizar',
    title: 'Sincronización de AGENTS.md tras el cambio',
    detail:
      'Se retiran pendientes resueltos únicamente con evidencia comprobada, se conserva intacta la rúbrica y se registran pruebas ejecutadas, alcance y limitaciones para la próxima sesión.',
    ruleLabel: 'Consistencia continua',
    ruleValue: 'Estado vivo = estado del repo',
  },
]

const step = computed(() => {
  const raw = typeof $clicks.value === 'number' ? $clicks.value : 0
  return Math.min(Math.max(raw, 0), steps.length - 1)
})

const activeStep = computed(() => steps[step.value])

function goToStep(index: number) {
  if ($nav.value && typeof $page.value === 'number') {
    $nav.value.go($page.value, index)
  }
}

function nodeState(index: number) {
  if (index === step.value) return 'active'
  if (index < step.value) return 'done'
  return 'pending'
}
</script>

<template>
  <div class="w-full flex flex-col gap-3">
    <!-- Top interactive step bar synced with Slidev clicks -->
    <div class="flex items-center justify-between text-xs">
      <div class="flex items-center gap-1.5 flex-wrap">
        <button
          v-for="item in steps"
          :key="item.id"
          type="button"
          class="px-2.5 py-1 rounded-md font-mono text-[11px] border transition-colors cursor-pointer"
          :class="
            step === item.id
              ? 'bg-[#8A0E12] text-white border-[#8A0E12]'
              : item.id < step
                ? 'bg-[#FCF8F8] text-[#8A0E12] border-[#8A0E12]/35 hover:border-[#8A0E12]'
                : 'bg-white text-[#606062] border-neutral-300 hover:border-[#8A0E12]/50'
          "
          @click="goToStep(item.id)"
        >
          {{ item.short }}
        </button>
      </div>
      <span class="text-[11px] text-[#606062]">
        Bucle ejecutado en cada cambio del repositorio
      </span>
    </div>

    <!-- Main SVG cycle diagram -->
    <div class="rounded-xl bg-white border border-[#8A0E12]/18 shadow-sm px-4 py-3">
      <svg
        viewBox="0 0 820 164"
        class="w-full h-auto"
        role="img"
        aria-label="Ciclo vivo de consulta, reevaluación, verificación y actualización de AGENTS.md"
      >
        <defs>
          <marker
            id="al-arrow-muted"
            viewBox="0 0 10 10"
            refX="8"
            refY="5"
            markerWidth="6"
            markerHeight="6"
            orient="auto-start-reverse"
          >
            <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#D4D4D8" />
          </marker>
          <marker
            id="al-arrow-active"
            viewBox="0 0 10 10"
            refX="8"
            refY="5"
            markerWidth="6"
            markerHeight="6"
            orient="auto-start-reverse"
          >
            <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#8A0E12" />
          </marker>
        </defs>

        <!-- Forward connectors between the 4 stages -->
        <line
          x1="184"
          y1="56"
          x2="220"
          y2="56"
          :stroke="step >= 1 ? '#8A0E12' : '#D4D4D8'"
          stroke-width="2.6"
          :marker-end="step >= 1 ? 'url(#al-arrow-active)' : 'url(#al-arrow-muted)'"
          class="al-anim"
        />
        <line
          x1="390"
          y1="56"
          x2="426"
          y2="56"
          :stroke="step >= 2 ? '#8A0E12' : '#D4D4D8'"
          stroke-width="2.6"
          :marker-end="step >= 2 ? 'url(#al-arrow-active)' : 'url(#al-arrow-muted)'"
          class="al-anim"
        />
        <line
          x1="596"
          y1="56"
          x2="632"
          y2="56"
          :stroke="step >= 3 ? '#8A0E12' : '#D4D4D8'"
          stroke-width="2.6"
          :marker-end="step >= 3 ? 'url(#al-arrow-active)' : 'url(#al-arrow-muted)'"
          class="al-anim"
        />

        <!-- Return feedback loop from stage 4 back to stage 1 -->
        <path
          d="M 719 94 L 719 138 Q 719 148 709 148 L 111 148 Q 101 148 101 138 L 101 98"
          fill="none"
          :stroke="step === 3 ? '#8A0E12' : '#D4D4D8'"
          :stroke-width="step === 3 ? 2.8 : 2"
          :stroke-dasharray="step === 3 ? 'none' : '5 5'"
          :marker-end="step === 3 ? 'url(#al-arrow-active)' : 'url(#al-arrow-muted)'"
          class="al-anim"
        />

        <!-- Return loop caption pill -->
        <g transform="translate(410, 148)">
          <rect
            x="-178"
            y="-11"
            width="356"
            height="22"
            rx="11"
            :fill="step === 3 ? '#8A0E12' : '#F4F4F5'"
            :stroke="step === 3 ? '#8A0E12' : '#E4E4E7'"
            stroke-width="1"
            class="al-anim"
          />
          <text
            y="3.5"
            :fill="step === 3 ? '#FFFFFF' : '#71717A'"
            class="al-loop-text al-anim"
          >
            La siguiente sesión o agente arranca con el estado real actualizado
          </text>
        </g>

        <!-- Stage 0 -->
        <g transform="translate(18, 18)" class="cursor-pointer" @click="goToStep(0)">
          <rect
            width="166"
            height="76"
            rx="10"
            :fill="nodeState(0) === 'active' ? '#8A0E12' : nodeState(0) === 'done' ? '#FCF8F8' : '#FFFFFF'"
            :stroke="nodeState(0) === 'pending' ? '#D4D4D8' : '#8A0E12'"
            :stroke-width="nodeState(0) === 'active' ? 2.4 : 1.5"
            class="al-anim"
          />
          <rect
            x="10"
            y="10"
            width="24"
            height="17"
            rx="4"
            :fill="nodeState(0) === 'active' ? 'rgba(255,255,255,0.22)' : '#8A0E12'"
          />
          <text x="22" y="22" fill="#FFFFFF" class="al-badge">01</text>
          <text
            x="40"
            y="22"
            :fill="nodeState(0) === 'active' ? '#FFFFFF' : '#8A0E12'"
            class="al-kicker"
          >
            CONSULTAR
          </text>
          <text
            x="10"
            y="45"
            :fill="nodeState(0) === 'active' ? '#FFFFFF' : '#201E1E'"
            class="al-title"
          >
            Leer AGENTS.md
          </text>
          <text
            x="10"
            y="62"
            :fill="nodeState(0) === 'active' ? 'rgba(255,255,255,0.85)' : '#606062'"
            class="al-sub"
          >
            Reglas, stack y pendientes
          </text>
        </g>

        <!-- Stage 1 -->
        <g transform="translate(224, 18)" class="cursor-pointer" @click="goToStep(1)">
          <rect
            width="166"
            height="76"
            rx="10"
            :fill="nodeState(1) === 'active' ? '#8A0E12' : nodeState(1) === 'done' ? '#FCF8F8' : '#FFFFFF'"
            :stroke="nodeState(1) === 'pending' ? '#D4D4D8' : '#8A0E12'"
            :stroke-width="nodeState(1) === 'active' ? 2.4 : 1.5"
            class="al-anim"
          />
          <rect
            x="10"
            y="10"
            width="24"
            height="17"
            rx="4"
            :fill="nodeState(1) === 'active' ? 'rgba(255,255,255,0.22)' : nodeState(1) === 'done' ? '#8A0E12' : '#71717A'"
          />
          <text x="22" y="22" fill="#FFFFFF" class="al-badge">02</text>
          <text
            x="40"
            y="22"
            :fill="nodeState(1) === 'active' ? '#FFFFFF' : nodeState(1) === 'done' ? '#8A0E12' : '#71717A'"
            class="al-kicker"
          >
            REEVALUAR
          </text>
          <text
            x="10"
            y="45"
            :fill="nodeState(1) === 'active' ? '#FFFFFF' : '#201E1E'"
            class="al-title"
          >
            Contrastar código
          </text>
          <text
            x="10"
            y="62"
            :fill="nodeState(1) === 'active' ? 'rgba(255,255,255,0.85)' : '#606062'"
            class="al-sub"
          >
            Rúbrica CRI-XX y estado real
          </text>
        </g>

        <!-- Stage 2 -->
        <g transform="translate(430, 18)" class="cursor-pointer" @click="goToStep(2)">
          <rect
            width="166"
            height="76"
            rx="10"
            :fill="nodeState(2) === 'active' ? '#8A0E12' : nodeState(2) === 'done' ? '#FCF8F8' : '#FFFFFF'"
            :stroke="nodeState(2) === 'pending' ? '#D4D4D8' : '#8A0E12'"
            :stroke-width="nodeState(2) === 'active' ? 2.4 : 1.5"
            class="al-anim"
          />
          <rect
            x="10"
            y="10"
            width="24"
            height="17"
            rx="4"
            :fill="nodeState(2) === 'active' ? 'rgba(255,255,255,0.22)' : nodeState(2) === 'done' ? '#8A0E12' : '#71717A'"
          />
          <text x="22" y="22" fill="#FFFFFF" class="al-badge">03</text>
          <text
            x="40"
            y="22"
            :fill="nodeState(2) === 'active' ? '#FFFFFF' : nodeState(2) === 'done' ? '#8A0E12' : '#71717A'"
            class="al-kicker"
          >
            IMPLEMENTAR
          </text>
          <text
            x="10"
            y="45"
            :fill="nodeState(2) === 'active' ? '#FFFFFF' : '#201E1E'"
            class="al-title"
          >
            Cambiar y auditar
          </text>
          <text
            x="10"
            y="62"
            :fill="nodeState(2) === 'active' ? 'rgba(255,255,255,0.85)' : '#606062'"
            class="al-sub"
          >
            Tests, build y revisión
          </text>
        </g>

        <!-- Stage 3 -->
        <g transform="translate(636, 18)" class="cursor-pointer" @click="goToStep(3)">
          <rect
            width="166"
            height="76"
            rx="10"
            :fill="nodeState(3) === 'active' ? '#8A0E12' : '#FFFFFF'"
            :stroke="nodeState(3) === 'active' ? '#8A0E12' : '#D4D4D8'"
            :stroke-width="nodeState(3) === 'active' ? 2.4 : 1.5"
            class="al-anim"
          />
          <rect
            x="10"
            y="10"
            width="24"
            height="17"
            rx="4"
            :fill="nodeState(3) === 'active' ? 'rgba(255,255,255,0.22)' : '#71717A'"
          />
          <text x="22" y="22" fill="#FFFFFF" class="al-badge">04</text>
          <text
            x="40"
            y="22"
            :fill="nodeState(3) === 'active' ? '#FFFFFF' : '#71717A'"
            class="al-kicker"
          >
            ACTUALIZAR
          </text>
          <text
            x="10"
            y="45"
            :fill="nodeState(3) === 'active' ? '#FFFFFF' : '#201E1E'"
            class="al-title"
          >
            Editar AGENTS.md
          </text>
          <text
            x="10"
            y="62"
            :fill="nodeState(3) === 'active' ? 'rgba(255,255,255,0.85)' : '#606062'"
            class="al-sub"
          >
            Evidencia, alcance y límites
          </text>
        </g>
      </svg>
    </div>

    <!-- Active step detail card -->
    <div
      class="rounded-xl border border-[#8A0E12]/30 bg-[#1D1A1B] text-white px-4 py-3 shadow-md flex items-center justify-between gap-4"
    >
      <div class="min-w-0 flex-1">
        <div class="flex items-center gap-2 mb-1">
          <span class="px-2 py-0.5 rounded bg-[#8A0E12] text-white font-mono text-[10.5px] font-bold">
            Paso {{ activeStep.id + 1 }} / 4
          </span>
          <span class="text-xs font-bold text-white tracking-tight">
            {{ activeStep.title }}
          </span>
        </div>
        <p class="text-[11.5px] text-neutral-200 !leading-snug !my-0">
          {{ activeStep.detail }}
        </p>
      </div>

      <div class="shrink-0 rounded-lg bg-white/8 border border-white/15 px-3 py-2 text-right">
        <div class="text-[9.5px] uppercase tracking-wider text-neutral-400 font-semibold">
          {{ activeStep.ruleLabel }}
        </div>
        <div class="font-mono text-[11px] text-[#f5989b] font-semibold mt-0.5">
          {{ activeStep.ruleValue }}
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.al-anim {
  transition: fill 0.35s ease, stroke 0.35s ease, opacity 0.35s ease;
}

.al-badge {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.5px;
  font-weight: 700;
  text-anchor: middle;
}

.al-kicker {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.5px;
  font-weight: 700;
  letter-spacing: 0.06em;
}

.al-title {
  font-size: 13px;
  font-weight: 700;
}

.al-sub {
  font-size: 10px;
  font-weight: 500;
}

.al-loop-text {
  font-size: 10.5px;
  font-weight: 600;
  text-anchor: middle;
}
</style>
