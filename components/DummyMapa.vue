<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useIsSlideActive, useSlideContext } from '@slidev/client'

interface Marca {
  etiqueta: string
  // left, top, width, height en % de la captura (1280 × 800)
  caja: [number, number, number, number]
  // left, top del rótulo en %
  rotulo: [number, number]
}

const { $renderContext } = useSlideContext()
const activa = useIsSlideActive()

// Slidev muestra la diapositiva en el mismo cuadro en que la activa: sin esperar a que el navegador
// la pinte una vez oculta, la transición de entrada no arranca.
const entrar = ref(false)
watch(
  activa,
  (activaAhora) => {
    if (!activaAhora) {
      entrar.value = false
      return
    }
    requestAnimationFrame(() => requestAnimationFrame(() => (entrar.value = activa.value)))
  },
  { immediate: true },
)

// En la presentación entra animada; en la vista general, el presentador o la exportación se ve completa
const visible = computed(() => $renderContext.value !== 'slide' || entrar.value)

const hitos = [
  { fecha: '16/10', texto: 'Entrega 1', destacado: false },
  { fecha: '28/10', texto: 'Maqueta v3 y dummy', destacado: true },
  { fecha: '20/11', texto: 'Entrega 2 · portal', destacado: false },
]

const cifras = [
  { valor: '1', texto: 'archivo HTML' },
  { valor: '4', texto: 'roles' },
  { valor: '21', texto: 'pantallas' },
  { valor: '44', texto: 'componentes' },
]

const puntos = [
  {
    titulo: 'Un prototipo navegable',
    clase: 'Clase 12',
    texto: 'La maqueta v3 en un solo HTML con Vue: se entra con cualquiera de los cuatro roles, con datos de ejemplo.',
  },
  {
    titulo: 'Todos los estados',
    clase: 'Clases 9 y 11',
    texto: 'Un panel fuerza sesión vencida, sin permiso, 404, conflicto y mantenimiento: no solo el camino feliz.',
  },
  {
    titulo: 'Una referencia común',
    clase: 'Clase 13',
    texto: 'De él salieron la guía de estilos y los componentes comunes del portal.',
  },
]

// Piezas del dummy que pasaron a ser piezas comunes del portal
const marcas: Marca[] = [
  { etiqueta: 'EncabezadoPagina.vue', caja: [2.0, 13.3, 57.5, 9.3], rotulo: [2.0, 23.2] },
  { etiqueta: '.pastilla', caja: [11.3, 69.0, 7.9, 26.3], rotulo: [19.8, 69.4] },
]

function retraso(segundos: number) {
  return { transitionDelay: visible.value ? `${segundos}s` : '0s' }
}

function estiloCaja(m: Marca, i: number) {
  const [left, top, width, height] = m.caja
  return { left: `${left}%`, top: `${top}%`, width: `${width}%`, height: `${height}%`, ...retraso(0.95 + i * 0.15) }
}

function estiloRotulo(m: Marca, i: number) {
  return { left: `${m.rotulo[0]}%`, top: `${m.rotulo[1]}%`, ...retraso(0.95 + i * 0.15) }
}
</script>

<template>
  <div class="w-full grid grid-cols-12 gap-4 items-stretch">
    <!-- El dummy: una pantalla real y el panel de estados del prototipo -->
    <div class="col-span-7 flex flex-col gap-2.5">
      <div
        class="dm-anim rounded-xl overflow-hidden border border-[#1D1A1B] bg-[#1D1A1B] shadow-lg"
        :class="{ 'dm-on': visible }"
        :style="retraso(0)"
      >
        <div class="flex items-center gap-2 px-3 h-7">
          <span class="flex gap-1.5 shrink-0">
            <span class="w-2.5 h-2.5 rounded-full bg-[#ff5f57]/80" />
            <span class="w-2.5 h-2.5 rounded-full bg-[#febc2e]/80" />
            <span class="w-2.5 h-2.5 rounded-full bg-[#28c840]/80" />
          </span>
          <div class="flex-1 min-w-0 mx-1 rounded-md bg-white/10 px-2.5 py-0.5 font-mono text-[10px] text-neutral-300 truncate">
            propuestas-diseno/dummy.html#pedidos
          </div>
          <span class="shrink-0 px-2 py-0.5 rounded bg-[#8A0E12] text-white font-mono text-[9.5px] font-bold">
            Jefe de Servicio
          </span>
        </div>
        <div class="relative w-full overflow-hidden bg-[#EAF4F7]" style="aspect-ratio: 16 / 10">
          <img src="/grupo27/dummy-pedidos.webp" alt="" class="absolute inset-0 w-full h-full" />
          <template v-for="(m, i) in marcas" :key="m.etiqueta">
            <div
              class="dm-marca absolute rounded border-[1.5px] border-dashed border-[#8A0E12] bg-[#8A0E12]/5"
              :class="{ 'dm-on': visible }"
              :style="estiloCaja(m, i)"
            />
            <span
              class="dm-marca absolute px-1.5 py-0.5 rounded bg-[#8A0E12] text-white font-mono text-[9px] font-bold shadow whitespace-nowrap"
              :class="{ 'dm-on': visible }"
              :style="estiloRotulo(m, i)"
            >
              {{ m.etiqueta }}
            </span>
          </template>
          <div class="dm-pop absolute right-[3%] bottom-[4%] w-[47%]" :class="{ 'dm-on': visible }" :style="retraso(0.55)">
            <span
              class="absolute -top-2.5 left-2.5 z-10 px-1.5 py-0.5 rounded bg-[#1D1A1B] text-white font-mono text-[9px] font-bold shadow"
            >
              Panel del prototipo
            </span>
            <img
              src="/grupo27/dummy-panel-estados.webp"
              alt=""
              class="block w-full rounded-lg border border-[#1D1A1B]/25 shadow-2xl bg-white"
            />
          </div>
        </div>
      </div>
      <div class="grid grid-cols-4 gap-2">
        <div
          v-for="(c, i) in cifras"
          :key="c.texto"
          class="dm-anim rounded-lg border border-[#8A0E12]/18 bg-[#FCF8F8] px-2.5 py-1.5 flex items-baseline gap-1.5"
          :class="{ 'dm-on': visible }"
          :style="retraso(0.25 + i * 0.08)"
        >
          <span class="font-mono text-[18px] font-bold text-[#8A0E12] leading-none">{{ c.valor }}</span>
          <span class="text-[10.5px] text-[#606062] leading-tight">{{ c.texto }}</span>
        </div>
      </div>
    </div>

    <!-- Evolución, qué aportó el dummy y la idea en una frase -->
    <div class="col-span-5 flex flex-col gap-2">
      <div
        class="dm-anim rounded-xl border border-neutral-200 bg-white px-3 pt-2 pb-1.5 shadow-sm"
        :class="{ 'dm-on': visible }"
        :style="retraso(0.1)"
      >
        <div class="flex items-center gap-1.5 text-[9.5px] font-bold uppercase tracking-wider text-[#606062] mb-1.5">
          <carbon-time class="shrink-0" />
          <span>Evolución del proyecto · 2026</span>
        </div>
        <div class="relative grid grid-cols-3">
          <div class="absolute left-[16.66%] right-[16.66%] top-[5px] h-[2px] bg-neutral-200" />
          <div v-for="h in hitos" :key="h.fecha" class="relative flex flex-col items-center text-center">
            <span
              class="w-3 h-3 rounded-full border-2"
              :class="h.destacado ? 'bg-[#8A0E12] border-[#8A0E12] ring-4 ring-[#8A0E12]/15' : 'bg-white border-neutral-400'"
            />
            <span class="font-mono text-[9.5px] mt-1" :class="h.destacado ? 'text-[#8A0E12] font-bold' : 'text-[#606062]'">
              {{ h.fecha }}
            </span>
            <span class="text-[10.5px] leading-tight" :class="h.destacado ? 'text-[#201E1E] font-semibold' : 'text-[#606062]'">
              {{ h.texto }}
            </span>
          </div>
        </div>
      </div>

      <div
        v-for="(p, i) in puntos"
        :key="p.titulo"
        class="dm-anim rounded-xl border border-[#8A0E12]/20 bg-white shadow-sm px-3 py-2 flex items-start gap-2.5"
        :class="{ 'dm-on': visible }"
        :style="retraso(0.25 + i * 0.15)"
      >
        <span
          class="shrink-0 w-7 h-7 mt-0.5 rounded-lg bg-[#FCF8F8] border border-[#8A0E12]/25 text-[#8A0E12] flex items-center justify-center"
        >
          <carbon-application-web v-if="i === 0" />
          <carbon-warning-alt v-else-if="i === 1" />
          <carbon-map v-else />
        </span>
        <div class="min-w-0 flex-1">
          <div class="flex items-center justify-between gap-2">
            <span class="text-[12.5px] font-bold text-[#201E1E] leading-tight">{{ p.titulo }}</span>
            <span
              class="shrink-0 inline-flex items-center gap-1 px-1.5 py-0.5 rounded border border-[#8A0E12]/30 bg-white font-mono text-[9px] font-semibold text-[#8A0E12]"
            >
              <carbon-education class="shrink-0" />
              {{ p.clase }}
            </span>
          </div>
          <p class="text-[11px] text-[#606062] !leading-snug !my-0 mt-0.5">{{ p.texto }}</p>
        </div>
      </div>

      <div
        class="dm-anim flex-1 rounded-xl border border-[#8A0E12]/30 bg-[#1D1A1B] text-white px-3.5 py-2.5 shadow-md flex flex-col justify-center gap-1.5"
        :class="{ 'dm-on': visible }"
        :style="retraso(0.75)"
      >
        <span class="self-start px-2 py-0.5 rounded bg-[#8A0E12] text-white font-mono text-[10.5px] font-bold">En una frase</span>
        <p class="text-[12px] text-neutral-200 !leading-snug !my-0">
          Primero diseñamos el portal entero. Después, cada vista se armó y se revisó contra su pantalla del dummy.
        </p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.dm-anim {
  opacity: 0;
  transform: translateY(10px);
  transition:
    opacity 0.5s ease,
    transform 0.5s cubic-bezier(0.2, 0.7, 0.2, 1);
}

.dm-pop {
  opacity: 0;
  transform: translateY(14px) scale(0.94);
  transform-origin: 100% 100%;
  transition:
    opacity 0.45s ease,
    transform 0.6s cubic-bezier(0.2, 0.8, 0.2, 1.15);
}

.dm-marca {
  opacity: 0;
  transition: opacity 0.4s ease;
}

.dm-anim.dm-on,
.dm-pop.dm-on,
.dm-marca.dm-on {
  opacity: 1;
  transform: none;
}
</style>
