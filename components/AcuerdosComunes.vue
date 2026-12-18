<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

interface Acuerdo {
  id: number
  titulo: string
  resumen: string
  cifra: string
  cifraTexto: string
  detalle: string
  codigo: string
  clase: string
}

const { $clicks, $nav, $page } = useSlideContext()

const acuerdos: Acuerdo[] = [
  {
    id: 0,
    titulo: 'Sesión y permisos',
    resumen: 'Cookie HttpOnly, token CSRF y un único control de permisos.',
    cifra: '73',
    cifraTexto: 'rutas protegidas',
    detalle:
      'Elegimos JWT en una cookie HttpOnly con token CSRF, la opción de la clase 14 que JavaScript no puede leer. En Flask, un mismo decorador valida los permisos; en Vue, un guard revisa sesión y rol antes de cada pantalla.',
    codigo: '@requiere_permiso · guards.js',
    clase: 'Clases 4 y 14 · JWT',
  },
  {
    id: 1,
    titulo: 'Manejo de errores',
    resumen: 'Un cliente HTTP único los resuelve antes que las vistas.',
    cifra: '6/6',
    cifraTexto: 'módulos del portal',
    detalle:
      'Todas las llamadas del portal pasan por el mismo cliente, que traduce cada código como vimos en clase: un 401 lleva al login, un 409 hace recargar los datos y un 503 muestra el mantenimiento. Las vistas no repiten esa lógica.',
    codigo: 'api/cliente.js',
    clase: 'Clases 9 y 11 · HTTP',
  },
  {
    id: 2,
    titulo: 'Entorno común',
    resumen: 'Base, pgAdmin, backend y portal con proxy a la API.',
    cifra: '1',
    cifraTexto: 'comando para todo',
    detalle:
      'Docker Compose levanta PostgreSQL, pgAdmin, el backend y el portal, y cada servicio toma su configuración de variables de entorno, como en la clase de ORM. Los cinco trabajamos sobre el mismo entorno.',
    codigo: 'docker compose up',
    clase: 'Clase 8 · .env',
  },
  {
    id: 3,
    titulo: 'Código modelo',
    resumen: 'Un esqueleto y guías para que cada módulo arranque igual.',
    cifra: '4',
    cifraTexto: 'pasos por módulo',
    detalle:
      'Cuando algo se repetía, alguien armaba la base y el resto la seguía: el layout, el cliente y dos guías. Y como propone la clase 10, el estilo lo controla la máquina: ESLint, oxlint y Prettier en todo el portal.',
    codigo: 'GUIA-CLIENTE.md · GUIA-CSS.md',
    clase: 'Clase 10 · linters',
  },
]

const paso = computed(() => {
  const raw = typeof $clicks.value === 'number' ? $clicks.value : 0
  return Math.min(Math.max(raw, 0), acuerdos.length - 1)
})

const activo = computed(() => acuerdos[paso.value])

function irAPaso(indice: number) {
  if ($nav.value && typeof $page.value === 'number') {
    $nav.value.go($page.value, indice)
  }
}

function estado(indice: number) {
  if (indice === paso.value) return 'activo'
  if (indice < paso.value) return 'hecho'
  return 'pendiente'
}

function claseTarjeta(indice: number) {
  const e = estado(indice)
  if (e === 'activo') return 'border-[#8A0E12]/50 bg-[#FCF8F8] shadow-md'
  if (e === 'hecho') return 'border-[#8A0E12]/20 bg-white shadow-sm'
  return 'border-neutral-200 bg-white shadow-sm opacity-55'
}
</script>

<template>
  <div class="w-full flex flex-col gap-3.5">
    <div class="grid grid-cols-12 gap-4 items-stretch">
      <!-- La reunión semanal: dónde se tomaban las decisiones -->
      <div
        class="col-span-4 rounded-xl border border-neutral-300/90 border-t-3 border-t-[#201E1E] bg-white px-4 py-3.5 shadow-sm flex flex-col justify-between"
      >
        <div>
          <div class="flex items-center justify-between mb-2.5">
            <span class="font-mono font-bold text-xs px-2 py-0.5 rounded bg-[#201E1E] text-white">cada semana</span>
            <span class="text-[10px] font-semibold uppercase tracking-wider text-[#606062]">Coordinación</span>
          </div>
          <div class="flex items-center gap-1.5 text-[14px] font-semibold text-[#201E1E] mb-2.5">
            <carbon-calendar class="shrink-0" />
            <span>Reunión de equipo</span>
          </div>
          <div class="space-y-2.5 text-[12.5px] text-[#201E1E]">
            <div class="flex items-start gap-1.5">
              <carbon-checkmark-outline class="text-[#8A0E12] shrink-0 mt-0.5" />
              <span class="leading-snug">Avances y trabas de cada módulo</span>
            </div>
            <div class="flex items-start gap-1.5">
              <carbon-checkmark-outline class="text-[#8A0E12] shrink-0 mt-0.5" />
              <span class="leading-snug">Cómo interpretar el enunciado</span>
            </div>
            <div class="flex items-start gap-1.5">
              <carbon-checkmark-outline class="text-[#8A0E12] shrink-0 mt-0.5" />
              <span class="leading-snug">Herramientas y decisiones que afectan a todos los módulos</span>
            </div>
          </div>
        </div>
        <div class="mt-3 pt-2.5 border-t border-neutral-100 text-[11px] text-[#606062] leading-snug">
          <strong class="text-[#201E1E]">Dudas abiertas:</strong> a consulta con el ayudante, con las respuestas
          registradas para todo el grupo.
        </div>
      </div>

      <!-- Lo que salía de la reunión: piezas comunes, una por acuerdo -->
      <div class="col-span-8 flex flex-col">
        <div class="flex items-center gap-2 mb-2 text-[10.5px] font-bold uppercase tracking-wider text-[#8A0E12]">
          <span>Se decide en la reunión</span>
          <span class="text-[#8A0E12]/40">→</span>
          <span>se resuelve una vez, como pieza común</span>
        </div>
        <div class="grid grid-cols-2 gap-3.5 flex-1">
          <button
            v-for="acuerdo in acuerdos"
            :key="acuerdo.id"
            type="button"
            class="text-left rounded-xl border px-4 py-3 transition-all duration-300 cursor-pointer flex items-start justify-between gap-3"
            :class="claseTarjeta(acuerdo.id)"
            @click="irAPaso(acuerdo.id)"
          >
            <div class="min-w-0">
              <div class="flex items-center gap-2 mb-1.5">
                <span
                  class="font-mono text-[10px] font-bold px-1.5 py-0.5 rounded transition-colors duration-300"
                  :class="estado(acuerdo.id) === 'activo' ? 'bg-[#8A0E12] text-white' : 'bg-neutral-100 text-[#606062]'"
                >
                  0{{ acuerdo.id + 1 }}
                </span>
                <span
                  class="text-[14px] font-bold transition-colors duration-300"
                  :class="estado(acuerdo.id) === 'activo' ? 'text-[#8A0E12]' : 'text-[#201E1E]'"
                >
                  {{ acuerdo.titulo }}
                </span>
              </div>
              <p class="text-[12.5px] text-[#201E1E] !leading-snug !my-0">{{ acuerdo.resumen }}</p>
              <span
                class="inline-flex items-center gap-1 mt-1.5 px-1.5 py-0.5 rounded border font-mono text-[9.5px] font-semibold transition-colors duration-300"
                :class="
                  estado(acuerdo.id) === 'activo'
                    ? 'border-[#8A0E12]/35 bg-white text-[#8A0E12]'
                    : 'border-neutral-200 bg-neutral-50 text-[#606062]'
                "
              >
                <carbon-education class="shrink-0" />
                {{ acuerdo.clase }}
              </span>
            </div>
            <div class="shrink-0 w-[68px] text-right">
              <div
                class="font-mono text-[24px] font-bold leading-none transition-colors duration-300"
                :class="estado(acuerdo.id) === 'activo' ? 'text-[#8A0E12]' : 'text-[#606062]/70'"
              >
                {{ acuerdo.cifra }}
              </div>
              <div class="text-[9.5px] text-[#606062] leading-tight mt-1">{{ acuerdo.cifraTexto }}</div>
            </div>
          </button>
        </div>
      </div>
    </div>

    <!-- Detalle del acuerdo activo -->
    <div
      class="rounded-xl border border-[#8A0E12]/30 bg-[#1D1A1B] text-white px-4 py-3 shadow-md flex items-center justify-between gap-4"
    >
      <div class="min-w-0 flex-1">
        <div class="flex items-center gap-2 mb-0.5">
          <span class="px-2 py-0.5 rounded bg-[#8A0E12] text-white font-mono text-[10.5px] font-bold">
            Acuerdo {{ paso + 1 }} / {{ acuerdos.length }}
          </span>
          <span class="text-xs font-bold text-white tracking-tight">{{ activo.titulo }}</span>
        </div>
        <Transition name="ac-detalle" mode="out-in">
          <p :key="paso" class="text-[12px] text-neutral-200 !leading-snug !my-0">{{ activo.detalle }}</p>
        </Transition>
      </div>
      <div class="shrink-0 rounded-lg bg-white/8 border border-white/15 px-3 py-1.5 text-right">
        <div class="text-[9.5px] uppercase tracking-wider text-neutral-400 font-semibold">En el código</div>
        <Transition name="ac-detalle" mode="out-in">
          <div :key="paso" class="font-mono text-[11px] text-[#f5989b] font-semibold mt-0.5">{{ activo.codigo }}</div>
        </Transition>
      </div>
    </div>
  </div>
</template>

<style scoped>
.ac-detalle-enter-active,
.ac-detalle-leave-active {
  transition: opacity 0.25s ease;
}

.ac-detalle-enter-from,
.ac-detalle-leave-to {
  opacity: 0;
}
</style>
