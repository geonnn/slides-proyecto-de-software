<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

// Una parte de MVC, como la presenta la clase 8
interface Parte {
  letra: 'M' | 'V' | 'C'
  nombre: string
  rol: string
  rutas: string
  peso: number
}

interface Etapa {
  id: number
  corto: string
  titulo: string
  detalle: string
  etiquetaCapas: string
  clase: string
  tag: string
  fecha: string
  partes: Parte[]
}

interface Integrante {
  iniciales: string
  nombre: string
  tareas: string[]
}

const { $clicks, $nav, $page } = useSlideContext()

const etapas: Etapa[] = [
  {
    id: 0,
    corto: 'Etapa 1 · Flask',
    titulo: 'App privada y API',
    detalle:
      'Cada uno se hizo cargo de su módulo en todas las capas, del modelo a la vista: así avanzábamos en paralelo sin pisarnos.',
    etiquetaCapas: 'Cada módulo, en las tres partes de MVC',
    clase: 'Clase 8 · MVC',
    tag: 'v1.0.0',
    fecha: '16/10',
    partes: [
      { letra: 'M', nombre: 'Modelo', rol: 'datos y reglas', rutas: 'core/modelos · servicios · validaciones', peso: 1.3 },
      { letra: 'V', nombre: 'Vista', rol: 'arma el HTML', rutas: 'web/templates', peso: 0.9 },
      { letra: 'C', nombre: 'Controlador', rol: 'interpreta HTTP', rutas: 'web/controllers · web/api', peso: 1.1 },
    ],
  },
  {
    id: 1,
    corto: 'Etapa 2 · Vue',
    titulo: 'Portal y ampliación de la API',
    detalle:
      'Cada uno tomó un tramo del portal y amplió su módulo en la API, con carga pareja. La API responde JSON y la vista la arma Vue.',
    etiquetaCapas: 'La vista del portal pasa a Vue',
    clase: 'Clases 8 y 12 · MVC y Vue',
    tag: 'V2.0.0',
    fecha: '20/11',
    partes: [
      { letra: 'M', nombre: 'Modelo', rol: 'ampliado', rutas: 'core/modelos · servicios', peso: 1.3 },
      { letra: 'V', nombre: 'Vista', rol: 'portal en Vue', rutas: 'vistas/*.vue · rutas.js', peso: 0.9 },
      { letra: 'C', nombre: 'Controlador', rol: 'responde JSON', rutas: 'web/api', peso: 1.1 },
    ],
  },
]

const integrantes: Integrante[] = [
  {
    iniciales: 'JM',
    nombre: 'Julieta Murias',
    tareas: ['Pedidos y autorización', 'Carga de pedidos y personal'],
  },
  {
    iniciales: 'AA',
    nombre: 'Álvaro F. Aufmuth',
    tareas: ['Sectores y cupos', 'Autorización de pedidos y cupos'],
  },
  {
    iniciales: 'CB',
    nombre: 'Catalina Brochero',
    tareas: ['Usuarios, roles y permisos', 'Entregas y kiosco del comedor'],
  },
  {
    iniciales: 'EJ',
    nombre: 'Emilio Jauregui Lorda',
    tareas: ['Consultas, resúmenes y ajustes', 'Reportes y configuración'],
  },
  {
    iniciales: 'SP',
    nombre: 'Sebastián Pifarré',
    tareas: ['Login, sesiones y personal', 'Base del portal y despliegue'],
  },
]

const paso = computed(() => {
  const raw = typeof $clicks.value === 'number' ? $clicks.value : 0
  return Math.min(Math.max(raw, 0), etapas.length - 1)
})

const etapaActiva = computed(() => etapas[paso.value])

const columnas = { gridTemplateColumns: '188px repeat(2, minmax(0, 1fr))' }

function irAPaso(indice: number) {
  if ($nav.value && typeof $page.value === 'number') {
    $nav.value.go($page.value, indice)
  }
}

function estado(indice: number) {
  if (indice === paso.value) return 'activa'
  if (indice < paso.value) return 'hecha'
  return 'pendiente'
}

function claseEncabezado(indice: number) {
  const e = estado(indice)
  if (e === 'activa') return 'bg-[#8A0E12] text-white border-[#8A0E12]'
  if (e === 'hecha') return 'bg-[#FCF8F8] text-[#8A0E12] border-[#8A0E12]/35 hover:border-[#8A0E12]'
  return 'bg-white text-[#606062] border-neutral-300 hover:border-[#8A0E12]/50'
}

function claseCelda(indice: number) {
  const e = estado(indice)
  if (e === 'activa') return 'bg-[#FCF8F8] text-[#201E1E] font-semibold'
  if (e === 'hecha') return 'bg-white text-[#606062]'
  return 'bg-white text-transparent'
}
</script>

<template>
  <div class="w-full flex flex-col gap-3">
    <!-- Integrantes × etapas: cada click suma una etapa con lo que tomó cada uno -->
    <div class="rounded-xl bg-white border border-[#8A0E12]/18 shadow-sm px-3 pt-2.5 pb-1.5">
      <div class="grid" :style="columnas">
        <div class="flex items-end pb-2 pl-1 text-[11px] font-semibold uppercase tracking-wider text-[#606062]">
          Integrante
        </div>
        <button
          v-for="etapa in etapas"
          :key="etapa.id"
          type="button"
          class="mx-1 mb-2 px-2.5 py-1 rounded-md border flex items-center justify-between gap-2 transition-colors duration-300 cursor-pointer"
          :class="claseEncabezado(etapa.id)"
          @click="irAPaso(etapa.id)"
        >
          <span class="font-mono text-[12px] font-bold truncate">{{ etapa.corto }}</span>
          <span class="font-mono text-[11px] opacity-80 shrink-0">{{ etapa.tag }}</span>
        </button>

        <template v-for="persona in integrantes" :key="persona.iniciales">
          <div class="flex items-center gap-2 py-1 pl-1 border-t border-neutral-100">
            <span
              class="w-6 h-6 rounded-full bg-[#8A0E12] text-white font-mono text-[10.5px] font-bold flex items-center justify-center shrink-0"
            >
              {{ persona.iniciales }}
            </span>
            <span class="text-[13px] font-semibold text-[#201E1E] leading-tight truncate">{{ persona.nombre }}</span>
          </div>
          <div
            v-for="(tarea, i) in persona.tareas"
            :key="i"
            class="flex items-center px-3.5 py-1 border-t border-neutral-100 text-[13.5px] leading-snug transition-all duration-500"
            :class="claseCelda(i)"
          >
            {{ tarea }}
          </div>
        </template>
      </div>
    </div>

    <!-- Qué abarcaba la parte de cada uno, leído como MVC -->
    <div class="rounded-xl bg-[#FCF8F8] border border-[#8A0E12]/18 px-4 pt-1.5 pb-2">
      <Transition name="rm-capas" mode="out-in">
        <div :key="paso">
          <div class="flex items-center justify-between gap-3 mb-1.5">
            <span class="text-[11px] font-bold uppercase tracking-wider text-[#8A0E12] leading-tight">
              {{ etapaActiva.etiquetaCapas }}
            </span>
            <span
              class="shrink-0 inline-flex items-center gap-1 px-1.5 py-0.5 rounded border border-[#8A0E12]/30 bg-white font-mono text-[10px] font-semibold text-[#8A0E12]"
            >
              <carbon-education class="shrink-0" />
              {{ etapaActiva.clase }}
            </span>
          </div>
          <div class="flex items-stretch gap-2">
            <div
              v-for="parte in etapaActiva.partes"
              :key="parte.letra"
              class="min-w-0 rounded-lg bg-white border border-[#8A0E12]/16 px-2 py-1 shadow-sm flex items-center gap-2"
              :style="{ flex: parte.peso }"
            >
              <span
                class="shrink-0 w-6 h-6 rounded-md bg-[#8A0E12] text-white font-mono text-[13px] font-bold flex items-center justify-center"
              >
                {{ parte.letra }}
              </span>
              <div class="min-w-0">
                <div class="text-[13px] leading-tight truncate">
                  <span class="font-bold text-[#201E1E]">{{ parte.nombre }}</span>
                  <span class="text-[#606062]"> · {{ parte.rol }}</span>
                </div>
                <div class="font-mono text-[11px] text-[#606062] leading-tight mt-0.5 truncate">{{ parte.rutas }}</div>
              </div>
            </div>
          </div>
        </div>
      </Transition>
    </div>

    <!-- Detalle de la etapa activa -->
    <div
      class="rounded-xl border border-[#8A0E12]/30 bg-[#1D1A1B] text-white px-4 py-2.5 shadow-md flex items-center justify-between gap-4"
    >
      <div class="min-w-0 flex-1">
        <div class="flex items-center gap-2 mb-0.5">
          <span class="px-2 py-0.5 rounded bg-[#8A0E12] text-white font-mono text-[11.5px] font-bold">
            Paso {{ paso + 1 }} / {{ etapas.length }}
          </span>
          <span class="text-[13px] font-bold text-white tracking-tight">{{ etapaActiva.titulo }}</span>
        </div>
        <Transition name="rm-detalle" mode="out-in">
          <p :key="paso" class="text-[12.5px] text-neutral-200 !leading-snug !my-0">{{ etapaActiva.detalle }}</p>
        </Transition>
      </div>
      <div class="shrink-0 rounded-lg bg-white/8 border border-white/15 px-3 py-1.5 text-right">
        <div class="text-[10.5px] uppercase tracking-wider text-neutral-400 font-semibold">Cierre en main</div>
        <div class="font-mono text-[12px] text-emerald-300 font-semibold mt-0.5">
          {{ etapaActiva.tag }} · {{ etapaActiva.fecha }}
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.rm-capas-enter-active,
.rm-capas-leave-active,
.rm-detalle-enter-active,
.rm-detalle-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.rm-capas-enter-from {
  opacity: 0;
  transform: translateX(10px);
}

.rm-capas-leave-to {
  opacity: 0;
  transform: translateX(-10px);
}

.rm-detalle-enter-from,
.rm-detalle-leave-to {
  opacity: 0;
}
</style>
