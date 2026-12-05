<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

type StageName = 'phase1' | 'phase2' | 'commit' | 'phase3'

interface StepInfo {
  cmd: string
  label: string
  detail: string
  note?: string
}

const props = defineProps<{
  stage: StageName
}>()

const { $clicks, $nav, $page } = useSlideContext()

const stepsByStage: Record<StageName, StepInfo[]> = {
  phase1: [
    {
      cmd: '# Estado inicial en feat/mi-rama',
      label: 'Cambios locales sin commitear',
      detail: 'Tenés trabajo en curso en local mientras origin/dev avanzó con D2.',
    },
    {
      cmd: 'git stash',
      label: 'Apila los cambios en local',
      detail: 'Guarda el WIP en la pila stash@{0} y limpia el Working Tree.',
    },
    {
      cmd: 'git checkout dev',
      label: 'Cambia a la rama dev',
      detail: 'Mueve HEAD hacia dev local (todavía en D1).',
    },
    {
      cmd: 'git pull',
      label: 'Actualiza dev desde GitLab',
      detail: 'Descarga D2 de origin/dev y avanza dev local.',
    },
    {
      cmd: 'git checkout feat/mi-rama',
      label: 'Vuelve a tu rama de trabajo',
      detail: 'HEAD regresa a feat/mi-rama con dev ya actualizado en local.',
    },
  ],
  phase2: [
    {
      cmd: '# Parado en feat/mi-rama (base D1)',
      label: 'Rama aún basada en D1',
      detail: 'dev ya tiene D2 y tu trabajo en progreso sigue en stash@{0}.',
    },
    {
      cmd: 'git rebase dev',
      label: 'Actualiza la base sobre dev',
      detail: 'Re-aplica F1 encima de D2 generando F1\' con el historial al día.',
    },
    {
      cmd: 'git push',
      label: 'Sube la rama actualizada',
      detail: 'Sincroniza origin/feat/mi-rama en GitLab con F1\'.',
      note: 'Si F1 ya existía en remoto y cambió su hash tras el rebase, usar --force-with-lease.',
    },
    {
      cmd: 'git stash pop',
      label: 'Recupera cambios de la pila',
      detail: 'Extrae stash@{0} al Working Tree; si hay choques con D2, se resuelven aquí en local.',
    },
  ],
  commit: [
    {
      cmd: '# Conflictos detectados tras stash pop',
      label: 'Marcadores en el archivo',
      detail: 'Git señala cambios de dev (Updated upstream) vs. tu stash.',
    },
    {
      cmd: '# Resolver conflicto en local',
      label: 'Código integrado y limpio',
      detail: 'Se combinan ambas partes y se eliminan los marcadores <<< === >>>.',
    },
    {
      cmd: 'git add <files> && git commit -m "..."',
      label: 'Commitea los cambios resueltos',
      detail: 'Agrega al stage y crea el nuevo commit F2 encima de F1\'.',
    },
    {
      cmd: 'git push',
      label: 'Publica la rama en GitLab',
      detail: 'Actualiza origin/feat/mi-rama hasta F2 antes de integrar a dev.',
    },
  ],
  phase3: [
    {
      cmd: '# feat/mi-rama commiteada y pusheada',
      label: 'Lista para integrar a dev',
      detail: 'F1\' y F2 están sobre D2 y respaldados en origin/feat/mi-rama.',
    },
    {
      cmd: 'git checkout dev',
      label: 'Volvemos a dev',
      detail: 'HEAD se posiciona sobre dev (en D2).',
    },
    {
      cmd: 'git merge --no-ff --no-edit feat/mi-rama',
      label: 'Merge explícito sin abrir editor',
      detail: 'Crea el merge commit M1 conservando la rama y usa el mensaje default.',
    },
    {
      cmd: 'git push',
      label: 'Publica la integración en GitLab',
      detail: 'origin/dev avanza a M1; todo el equipo ya recibe los cambios.',
    },
  ],
}

const steps = computed(() => stepsByStage[props.stage])
const maxStep = computed(() => steps.value.length - 1)
const step = computed(() => {
  const raw = typeof $clicks.value === 'number' ? $clicks.value : 0
  return Math.min(Math.max(raw, 0), maxStep.value)
})

function goToStep(index: number) {
  if ($nav.value && typeof $page.value === 'number') {
    $nav.value.go($page.value, index)
  }
}

// Derived visual states per stage
const showD2Solid = computed(() => {
  if (props.stage === 'phase1') return step.value >= 3
  return true
})

const devX = computed(() => {
  if (props.stage === 'phase1') return step.value >= 3 ? 286 : 194
  if (props.stage === 'phase3') return step.value >= 2 ? 462 : 286
  return 286
})

const originDevX = computed(() => {
  if (props.stage === 'phase3') return step.value >= 3 ? 462 : 286
  return 286
})

const isRebased = computed(() => {
  if (props.stage === 'phase1') return false
  if (props.stage === 'phase2') return step.value >= 1
  return true
})

const showF1Ghost = computed(() => props.stage === 'phase2' && step.value >= 1)
const showF1Original = computed(() => props.stage === 'phase1' || (props.stage === 'phase2' && step.value === 0))
const showF2 = computed(() => (props.stage === 'commit' && step.value >= 2) || props.stage === 'phase3')
const showMergeM1 = computed(() => props.stage === 'phase3' && step.value >= 2)

const featX = computed(() => {
  if (showF2.value) return 414
  if (isRebased.value) return 348
  return 252
})

const originFeatX = computed(() => {
  if (props.stage === 'phase1') return 252
  if (props.stage === 'phase2') return step.value >= 2 ? 348 : 252
  if (props.stage === 'commit') return step.value >= 3 ? 414 : 348
  return 414
})

const headOnDev = computed(() => {
  if (props.stage === 'phase1') return step.value === 2 || step.value === 3
  if (props.stage === 'phase3') return step.value >= 1
  return false
})

const headTransform = computed(() => {
  if (headOnDev.value) {
    return `translate(${devX.value - 84}px, 34px)`
  }
  return `translate(${featX.value - 108}px, 177px)`
})

// Status trays
const workingTreeState = computed(() => {
  if (props.stage === 'phase1') {
    if (step.value === 0) {
      return {
        tone: 'amber',
        title: 'Cambios sin commitear',
        desc: 'archivos modificados en local (WIP)',
      }
    }
    return {
      tone: 'emerald',
      title: 'Working Tree limpio',
      desc: 'seguro para cambiar de rama y hacer pull',
    }
  }
  if (props.stage === 'phase2') {
    if (step.value < 3) {
      return {
        tone: 'emerald',
        title: 'Working Tree limpio',
        desc: 'listo para ejecutar rebase y push',
      }
    }
    return {
      tone: 'rose',
      title: 'WIP restaurado en local',
      desc: 'resolver merge conflicts aquí si chocó con D2',
    }
  }
  if (props.stage === 'commit') {
    if (step.value === 0) {
      return {
        tone: 'rose',
        title: 'Conflicto en local',
        desc: 'marcadores <<< === >>> pendientes',
      }
    }
    if (step.value === 1) {
      return {
        tone: 'amber',
        title: 'Conflicto resuelto',
        desc: 'listo para git add y git commit',
      }
    }
    return {
      tone: 'emerald',
      title: 'Working Tree limpio',
      desc: 'cambios registrados en el commit F2',
    }
  }
  return {
    tone: 'emerald',
    title: 'Working Tree limpio',
    desc: step.value >= 2 ? 'merge M1 aplicado sobre dev' : 'sin cambios sin commitear',
  }
})

const showStashTray = computed(() => props.stage === 'phase1' || props.stage === 'phase2')

const stashHasItem = computed(() => {
  if (props.stage === 'phase1') return step.value >= 1
  if (props.stage === 'phase2') return step.value < 3
  return false
})

const remoteStatus = computed(() => {
  if (props.stage === 'commit') {
    if (step.value < 2) {
      return { tone: 'neutral', title: 'origin/feat en F1\'', desc: 'esperando el nuevo commit local' }
    }
    if (step.value === 2) {
      return { tone: 'amber', title: '1 commit sin subir (F2)', desc: 'pendiente git push a GitLab' }
    }
    return { tone: 'emerald', title: 'origin/feat sincronizado', desc: 'GitLab actualizado en F2' }
  }
  if (step.value < 2) {
    return { tone: 'neutral', title: 'origin/dev en D2', desc: 'origin/feat ya respaldado en F2' }
  }
  if (step.value === 2) {
    return { tone: 'amber', title: 'Merge M1 solo en local', desc: 'falta git push para actualizar GitLab' }
  }
  return { tone: 'emerald', title: 'origin/dev en M1', desc: 'integración publicada en GitLab' }
})

function toneClasses(tone: string) {
  if (tone === 'amber') return 'border-amber-500/35 bg-amber-50/90 text-amber-900'
  if (tone === 'rose') return 'border-[#8A0E12]/40 bg-[#F9EFEF] text-[#8A0E12]'
  if (tone === 'emerald') return 'border-emerald-600/30 bg-emerald-50/85 text-emerald-900'
  return 'border-neutral-300/80 bg-neutral-50 text-neutral-700'
}
</script>

<template>
  <div
    class="git-stage w-full grid gap-4 items-stretch"
    :class="props.stage === 'commit' ? 'grid-cols-1' : 'grid-cols-12'"
  >
    <!-- Left panel: Interactive command stepper -->
    <div
      v-if="props.stage !== 'commit'"
      class="col-span-5 rounded-xl bg-[#1D1A1B] text-neutral-100 p-3.5 shadow-md border border-[#8A0E12]/30 flex flex-col justify-between"
    >
      <div>
        <div class="flex items-center justify-between pb-2.5 mb-2.5 border-b border-white/10">
          <div class="flex items-center gap-1.5">
            <span class="w-2.5 h-2.5 rounded-full bg-[#e05257]" />
            <span class="w-2.5 h-2.5 rounded-full bg-amber-400/85" />
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-400/85" />
            <span class="ml-2 text-[11px] font-mono text-neutral-400">git · flujo local</span>
          </div>
          <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-white/10 text-neutral-300">
            Paso {{ step }} / {{ maxStep }}
          </span>
        </div>

        <div class="space-y-1.5">
          <button
            v-for="(item, idx) in steps"
            :key="idx"
            type="button"
            class="w-full text-left rounded-lg px-2.5 py-2 transition-all duration-300 border cursor-pointer"
            :class="[
              idx === step
                ? 'bg-[#8A0E12]/35 border-[#e2555a]/70 shadow-sm'
                : idx < step
                  ? 'bg-white/[0.04] border-white/10 opacity-85 hover:opacity-100'
                  : 'bg-transparent border-transparent opacity-45 hover:opacity-75'
            ]"
            @click="goToStep(idx)"
          >
            <div class="flex items-start gap-2">
              <span
                class="mt-0.5 shrink-0 w-4 h-4 rounded-full text-[10px] font-bold flex items-center justify-center transition-colors"
                :class="[
                  idx === step
                    ? 'bg-[#e2555a] text-white'
                    : idx < step
                      ? 'bg-emerald-500/90 text-white'
                      : 'bg-white/15 text-neutral-400'
                ]"
              >
                {{ idx < step ? '✓' : idx }}
              </span>
              <div class="min-w-0 flex-1">
                <div
                  class="font-mono text-[11.5px] leading-snug break-words"
                  :class="idx === step ? 'text-white font-semibold' : 'text-neutral-200'"
                >
                  <span v-if="!item.cmd.startsWith('#')" class="text-[#f0767a] mr-1">$</span>{{ item.cmd }}
                </div>
                <div
                  v-if="idx === step"
                  class="text-[11px] text-neutral-200/90 leading-snug mt-1"
                >
                  {{ item.detail }}
                </div>
                <div
                  v-if="idx === step && item.note"
                  class="text-[10px] text-amber-300/90 leading-snug mt-1"
                >
                  Nota: {{ item.note }}
                </div>
              </div>
            </div>
          </button>
        </div>
      </div>

      <div class="pt-2 mt-2 border-t border-white/10 flex items-center justify-right text-[10px] text-neutral-400">
        <span class="font-mono text-[#f0767a]">{{ headOnDev ? 'HEAD → dev' : 'HEAD → feat/mi-rama' }}</span>
      </div>
    </div>

    <!-- Right panel: Animated SVG Graph + State Trays -->
    <div
      class="flex flex-col justify-between gap-2.5"
      :class="props.stage === 'commit' ? 'col-span-1' : 'col-span-7'"
    >
      <!-- Animated Graph Card -->
      <div class="rounded-xl bg-white border border-[#8A0E12]/18 shadow-sm p-3 flex-1 flex flex-col justify-between">
        <div class="flex items-center justify-between text-[11px] pb-1.5 border-b border-neutral-100">
          <div class="flex items-center gap-3 font-medium">
            <span class="inline-flex items-center gap-1.5 text-[#8A0E12]">
              <span class="w-2.5 h-2.5 rounded-full bg-[#8A0E12]" />
              dev
            </span>
            <span class="inline-flex items-center gap-1.5 text-[#1D4ED8]">
              <span class="w-2.5 h-2.5 rounded-full bg-[#1D4ED8]" />
              feat/mi-rama
            </span>
          </div>
          <span class="font-mono text-[10.5px] px-2 py-0.5 rounded bg-[#8A0E12]/8 text-[#8A0E12] font-semibold">
            {{ steps[step].label }}
          </span>
        </div>

        <svg
          viewBox="0 0 520 232"
          class="w-full h-auto my-auto"
          role="img"
          aria-label="Diagrama animado del grafo de Git"
        >
          <!-- Subtle lane guidelines -->
          <line x1="88" y1="84" x2="504" y2="84" stroke="#8A0E12" stroke-opacity="0.10" stroke-width="2" stroke-dasharray="4 4" />
          <line x1="88" y1="156" x2="504" y2="156" stroke="#1D4ED8" stroke-opacity="0.10" stroke-width="2" stroke-dasharray="4 4" />

          <!-- Lane Labels -->
          <text x="10" y="88" fill="#8A0E12" class="svg-lane">dev</text>
          <text x="10" y="160" fill="#1D4ED8" class="svg-lane-sm">feat/rama</text>

          <!-- Base dev edges -->
          <line x1="116" y1="84" x2="194" y2="84" stroke="#8A0E12" stroke-width="3.5" stroke-linecap="round" />
          <line
            x1="194"
            y1="84"
            x2="286"
            y2="84"
            stroke="#8A0E12"
            stroke-width="3.5"
            stroke-linecap="round"
            :stroke-dasharray="showD2Solid ? 'none' : '5 5'"
            :stroke-opacity="showD2Solid ? 1 : 0.45"
            class="git-anim"
          />

          <!-- Merge edge D2 -> M1 on dev -->
          <line
            x1="286"
            y1="84"
            x2="462"
            y2="84"
            stroke="#8A0E12"
            stroke-width="3.5"
            stroke-linecap="round"
            :opacity="showMergeM1 ? 1 : 0"
            class="git-anim"
          />

          <!-- Original branch edge D1 -> F1 -->
          <path
            d="M 194 84 C 220 84, 220 156, 252 156"
            fill="none"
            stroke="#1D4ED8"
            stroke-width="3"
            :stroke-dasharray="showF1Ghost ? '4 4' : 'none'"
            :opacity="showF1Original ? 1 : showF1Ghost ? 0.3 : 0"
            class="git-anim"
          />

          <!-- Rebase motion arc F1 -> F1' -->
          <path
            d="M 264 142 Q 300 112 336 142"
            fill="none"
            stroke="#D97706"
            stroke-width="2"
            stroke-dasharray="4 3"
            :opacity="showF1Ghost ? 0.9 : 0"
            class="git-anim"
          />
          <g :opacity="showF1Ghost ? 1 : 0" class="git-anim">
            <rect x="266" y="110" width="44" height="15" rx="4" fill="#FFFBEB" stroke="#F59E0B" stroke-width="1" />
            <text x="288" y="120.5" fill="#B45309" class="svg-rebase">rebase</text>
          </g>

          <!-- Rebased branch edge D2 -> F1' -->
          <path
            d="M 286 84 C 314 84, 314 156, 348 156"
            fill="none"
            stroke="#1D4ED8"
            stroke-width="3.5"
            :opacity="isRebased ? 1 : 0"
            class="git-anim"
          />

          <!-- Feature edge F1' -> F2 -->
          <line
            x1="348"
            y1="156"
            x2="414"
            y2="156"
            stroke="#1D4ED8"
            stroke-width="3.5"
            stroke-linecap="round"
            :opacity="showF2 ? 1 : 0"
            class="git-anim"
          />

          <!-- Merge arc F2 -> M1 (--no-ff) -->
          <path
            d="M 414 156 C 442 156, 438 84, 462 84"
            fill="none"
            stroke="#8A0E12"
            stroke-width="3.5"
            :opacity="showMergeM1 ? 1 : 0"
            class="git-anim"
          />

          <!-- Commits on dev -->
          <g transform="translate(116, 84)">
            <circle r="13.5" fill="#8A0E12" stroke="#ffffff" stroke-width="2.5" />
            <text y="3.5" fill="#ffffff" class="svg-commit">D0</text>
          </g>

          <g transform="translate(194, 84)">
            <circle r="13.5" fill="#8A0E12" stroke="#ffffff" stroke-width="2.5" />
            <text y="3.5" fill="#ffffff" class="svg-commit">D1</text>
          </g>

          <g transform="translate(286, 84)" class="git-anim">
            <circle
              r="13.5"
              :fill="showD2Solid ? '#8A0E12' : '#FAF5F5'"
              :stroke="showD2Solid ? '#ffffff' : '#8A0E12'"
              :stroke-dasharray="showD2Solid ? 'none' : '3 2'"
              stroke-width="2.5"
              class="git-anim"
            />
            <text y="3.5" :fill="showD2Solid ? '#ffffff' : '#8A0E12'" class="svg-commit">D2</text>
          </g>

          <!-- Original F1 commit (or ghost during rebase) -->
          <g
            transform="translate(252, 156)"
            :opacity="showF1Original ? 1 : showF1Ghost ? 0.35 : 0"
            class="git-anim"
          >
            <circle
              r="13.5"
              :fill="showF1Ghost ? '#EFF6FF' : '#1D4ED8'"
              :stroke="showF1Ghost ? '#1D4ED8' : '#ffffff'"
              :stroke-dasharray="showF1Ghost ? '3 2' : 'none'"
              stroke-width="2.5"
            />
            <text y="3.5" :fill="showF1Ghost ? '#1D4ED8' : '#ffffff'" class="svg-commit">F1</text>
          </g>

          <!-- Rebased F1' commit -->
          <g
            transform="translate(348, 156)"
            :opacity="isRebased ? 1 : 0"
            class="git-anim"
          >
            <circle r="13.5" fill="#1D4ED8" stroke="#ffffff" stroke-width="2.5" />
            <text y="3.5" fill="#ffffff" class="svg-commit-sm">F1'</text>
          </g>

          <!-- New F2 commit -->
          <g
            transform="translate(414, 156)"
            :opacity="showF2 ? 1 : 0"
            class="git-anim"
          >
            <circle r="14" fill="#1D4ED8" stroke="#ffffff" stroke-width="2.5" />
            <text y="3.5" fill="#ffffff" class="svg-commit">F2</text>
          </g>

          <!-- Merge commit M1 (--no-ff) -->
          <g
            transform="translate(462, 84)"
            :opacity="showMergeM1 ? 1 : 0"
            class="git-anim"
          >
            <circle r="18.5" fill="none" stroke="#8A0E12" stroke-opacity="0.28" stroke-width="2" />
            <circle r="14.5" fill="#8A0E12" stroke="#ffffff" stroke-width="2.5" />
            <text y="3.5" fill="#ffffff" class="svg-commit">M1</text>
          </g>

          <!-- Remote pointer: origin/dev -->
          <g :style="{ transform: `translate(${originDevX}px, 16px)` }" class="git-anim">
            <rect x="-40" y="-10" width="80" height="20" rx="5" fill="#FFF7F7" stroke="#8A0E12" stroke-width="1.2" stroke-dasharray="3 2" />
            <text y="3.5" fill="#8A0E12" class="svg-pill-sm">origin/dev</text>
          </g>

          <!-- Local pointer: dev -->
          <g :style="{ transform: `translate(${devX}px, 44px)` }" class="git-anim">
            <line x1="0" y1="10" x2="0" y2="25" stroke="#8A0E12" stroke-width="1.5" stroke-opacity="0.55" />
            <rect x="-23" y="-10" width="46" height="20" rx="5" fill="#8A0E12" />
            <text y="3.5" fill="#ffffff" class="svg-pill">dev</text>
          </g>

          <!-- Local pointer: feat/mi-rama -->
          <g :style="{ transform: `translate(${featX}px, 187px)` }" class="git-anim">
            <line x1="0" y1="-10" x2="0" y2="-17" stroke="#1D4ED8" stroke-width="1.5" stroke-opacity="0.55" />
            <rect x="-46" y="-10" width="92" height="20" rx="5" fill="#1D4ED8" />
            <text y="3.5" fill="#ffffff" class="svg-pill-sm">feat/mi-rama</text>
          </g>

          <!-- Remote pointer: origin/feat -->
          <g :style="{ transform: `translate(${originFeatX}px, 214px)` }" class="git-anim">
            <rect x="-42" y="-10" width="84" height="20" rx="5" fill="#EFF6FF" stroke="#1D4ED8" stroke-width="1.2" stroke-dasharray="3 2" />
            <text y="3.5" fill="#1D4ED8" class="svg-pill-sm">origin/feat</text>
          </g>

          <!-- Animated HEAD pointer -->
          <g :style="{ transform: headTransform }" class="git-anim">
            <rect x="0" y="0" width="54" height="20" rx="5" fill="#201E1E" />
            <text x="23" y="13.5" fill="#ffffff" class="svg-head">HEAD</text>
            <text x="45" y="13.5" fill="#f0767a" class="svg-arrow">→</text>
          </g>
        </svg>
      </div>

      <!-- Bottom status trays -->
      <div class="grid grid-cols-2 gap-2.5">
        <!-- Working Tree tray -->
        <div
          class="rounded-lg border px-3 py-2 transition-all duration-300"
          :class="toneClasses(workingTreeState.tone)"
        >
          <div class="text-[10px] font-bold uppercase tracking-wider opacity-75">
            Working Tree (local)
          </div>
          <div class="text-xs font-bold mt-0.5 leading-snug">
            {{ workingTreeState.title }}
          </div>
          <div class="text-[10.5px] opacity-85 leading-snug">
            {{ workingTreeState.desc }}
          </div>
        </div>

        <!-- Stash stack tray (phase 1 & 2) -->
        <div
          v-if="showStashTray"
          class="rounded-lg border px-3 py-2 transition-all duration-300"
          :class="stashHasItem ? 'border-amber-500/45 bg-amber-50 text-amber-950' : 'border-neutral-300/80 bg-neutral-50 text-neutral-600'"
        >
          <div class="flex items-center justify-between text-[10px] font-bold uppercase tracking-wider opacity-75">
            <span>Pila local (git stash)</span>
            <span class="font-mono">{{ stashHasItem ? '1 item' : '0 items' }}</span>
          </div>
          <div v-if="stashHasItem" class="mt-1 px-2 py-1 rounded bg-amber-500/20 border border-amber-500/35 font-mono text-[10.5px] font-semibold text-amber-950">
            stash@{0}: WIP feat/mi-rama
          </div>
          <div v-else class="text-[11px] mt-1 opacity-80">
            Pila vacía — sin cambios guardados
          </div>
        </div>

        <!-- GitLab remote status tray (commit & phase 3) -->
        <div
          v-else
          class="rounded-lg border px-3 py-2 transition-all duration-300"
          :class="toneClasses(remoteStatus.tone)"
        >
          <div class="text-[10px] font-bold uppercase tracking-wider opacity-75">
            GitLab (origin)
          </div>
          <div class="text-xs font-bold mt-0.5 leading-snug">
            {{ remoteStatus.title }}
          </div>
          <div class="text-[10.5px] opacity-85 leading-snug">
            {{ remoteStatus.desc }}
          </div>
        </div>
      </div>

      <!-- Compact command bar for commit mode -->
      <div
        v-if="props.stage === 'commit'"
        class="rounded-lg bg-[#1D1A1B] text-neutral-100 px-3 py-2 border border-[#8A0E12]/30 flex items-center justify-between gap-2"
      >
        <div class="font-mono text-[11px] truncate">
          <span class="text-[#f0767a] mr-1">$</span>{{ steps[step].cmd }}
        </div>
        <div class="flex items-center gap-1 shrink-0">
          <button
            v-for="(_, idx) in steps"
            :key="idx"
            type="button"
            class="w-5 h-5 rounded text-[10px] font-mono font-bold transition-colors cursor-pointer"
            :class="idx === step ? 'bg-[#8A0E12] text-white' : 'bg-white/10 text-neutral-300 hover:bg-white/20'"
            @click="goToStep(idx)"
          >
            {{ idx }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.git-anim {
  transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1),
    opacity 0.4s ease,
    fill 0.35s ease,
    stroke 0.35s ease;
}

.svg-lane {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 11.5px;
  font-weight: 700;
}

.svg-lane-sm {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 10.5px;
  font-weight: 700;
}

.svg-commit {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 10.5px;
  font-weight: 700;
  text-anchor: middle;
}

.svg-commit-sm {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 10px;
  font-weight: 700;
  text-anchor: middle;
}

.svg-pill {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 10px;
  font-weight: 700;
  text-anchor: middle;
}

.svg-pill-sm {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.5px;
  font-weight: 700;
  text-anchor: middle;
}

.svg-head {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.5px;
  font-weight: 700;
  text-anchor: middle;
}

.svg-arrow {
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 10.5px;
  font-weight: 700;
  text-anchor: middle;
}

.svg-rebase {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.5px;
  font-weight: 700;
  text-anchor: middle;
  transition: opacity 0.4s ease;
}
</style>
