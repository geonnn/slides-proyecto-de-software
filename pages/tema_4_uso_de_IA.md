---
layout: section
number: '04'
---

# Uso responsable de IA

Declaración de herramientas de IA utilizadas, prompts formulados y metodología empleada para auditar y corregir el código generado.

---
level: 2
class: '!pt-6 !pb-16 !px-10'
---

# Cómo interactuamos con los modelos

<div class="grid grid-cols-2 gap-3 mt-2 items-stretch">
  <div class="rounded-xl border border-[#1D4ED8]/25 bg-[#F5F8FF] px-4 py-3 shadow-sm">
    <div class="flex items-center justify-between mb-1.5">
      <div class="flex items-center gap-2 text-[#1D4ED8] font-bold text-sm"><carbon:code class="text-lg" /><span>Agentes dentro del IDE</span></div>
      <span class="font-mono text-[10px] font-bold tracking-wide rounded bg-white border border-[#1D4ED8]/20 px-2 py-1 text-[#1D4ED8]">CODEX</span>
    </div>
    <p class="text-[11px] text-[#201E1E] !leading-snug !my-0">Conversamos con el agente desde el editor, con el repositorio y el archivo abierto como contexto. Al seleccionar líneas, enfocamos la consulta en ese fragmento.</p>
  </div>
  <div class="rounded-xl border border-[#8A0E12]/20 bg-[#FCF8F8] px-4 py-3 shadow-sm">
    <div class="flex items-center justify-between mb-1.5">
      <div class="flex items-center gap-2 text-[#8A0E12] font-bold text-sm"><carbon:terminal class="text-lg" /><span>Agentes desde la terminal</span></div>
      <div class="flex gap-1.5"><span class="font-mono text-[9px] font-bold rounded bg-white border border-[#8A0E12]/20 px-1.5 py-1 text-[#8A0E12]">AGY CLI</span><span class="font-mono text-[9px] font-bold rounded bg-white border border-neutral-300 px-1.5 py-1 text-[#201E1E]">OPENCODE</span></div>
    </div>
    <p class="text-[11px] text-[#201E1E] !leading-snug !my-0">Usamos CLIs para interactuar con los modelos en el flujo de comandos y trabajar directamente sobre el contexto del proyecto.</p>
  </div>
</div>

<div class="grid grid-cols-2 gap-4 mt-2 items-stretch">
  <div class="rounded-xl border border-[#8A0E12]/20 bg-[#FCF8F8] p-3 shadow-sm">
    <div class="flex items-center justify-between pb-2 mb-2 border-b border-[#8A0E12]/12">
      <div class="flex items-center gap-2 text-[#8A0E12] font-bold text-sm"><carbon:chat class="text-base" /><span>Cómo formulamos el pedido</span></div>
      <span class="text-[9px] uppercase tracking-wider font-semibold text-[#606062]">de lo general a lo concreto</span>
    </div>
    <div class="flex items-center gap-2 rounded-lg bg-[#F5F8FF] border border-[#1D4ED8]/20 px-2.5 py-1.5 mb-1.5">
      <span class="font-mono text-[8px] font-bold tracking-wide text-[#1D4ED8] rounded bg-white border border-[#1D4ED8]/20 px-1.5 py-0.5 shrink-0">OPCIONAL</span>
      <span class="text-[10px] text-[#201E1E]"><strong>Modo Plan:</strong> analizar el enfoque antes de editar, cuando la tarea lo requiere.</span>
    </div>
    <div class="space-y-1.5">
      <div class="flex items-center gap-2 rounded-lg bg-white border border-neutral-200 px-2.5 py-1.5"><span class="flex items-center justify-center rounded-full bg-[#8A0E12]/10 text-[#8A0E12] font-mono font-bold text-[10px] w-5 h-5 shrink-0">1</span><span class="text-[11px] text-[#201E1E]"><strong>Herramientas:</strong> skill o comando, si aporta al caso.</span></div>
      <div class="flex items-center gap-2 rounded-lg bg-white border border-neutral-200 px-2.5 py-1.5"><span class="flex items-center justify-center rounded-full bg-[#8A0E12]/10 text-[#8A0E12] font-mono font-bold text-[10px] w-5 h-5 shrink-0">2</span><span class="text-[11px] text-[#201E1E]"><strong>Referencias:</strong> archivo, líneas, imagen o issue.</span></div>
      <div class="flex items-center gap-2 rounded-lg bg-white border border-neutral-200 px-2.5 py-1.5"><span class="flex items-center justify-center rounded-full bg-[#8A0E12]/10 text-[#8A0E12] font-mono font-bold text-[10px] w-5 h-5 shrink-0">3</span><span class="text-[11px] text-[#201E1E]"><strong>Objetivo:</strong> qué comportamiento resolver.</span></div>
      <div class="flex items-center gap-2 rounded-lg bg-white border border-neutral-200 px-2.5 py-1.5"><span class="flex items-center justify-center rounded-full bg-[#8A0E12]/10 text-[#8A0E12] font-mono font-bold text-[10px] w-5 h-5 shrink-0">4</span><span class="text-[11px] text-[#201E1E]"><strong>Resultado:</strong> cómo debería comportarse.</span></div>
    </div>
  </div>

  <div class="rounded-xl border border-[#201E1E] bg-[#201E1E] p-3 shadow-md text-white flex flex-col">
    <div class="flex items-center justify-between pb-2 mb-2 border-b border-white/15">
      <div class="flex items-center gap-2 font-bold text-sm"><carbon:terminal class="text-base text-[#f5989b]" /><span>Ejemplo de prompt</span></div>
      <span class="font-mono text-[9px] uppercase tracking-wider text-neutral-400">referencia + intención</span>
    </div>
    <div class="rounded-lg bg-[#353136] border border-white/15 p-3 font-mono text-[10.5px] leading-snug text-neutral-100">
      <div class="text-[#f5989b] font-bold mb-1">/ponytail lite @portal/src/modules/autorizaciones/AutorizacionForm.vue:42-68</div>
      <p class="!my-1.5">El mensaje de error desaparece al volver a editar, aunque el valor siga siendo inválido. Ajusta el estado para que el mensaje se mantenga hasta corregir el campo, siguiendo el patrón de validación del formulario de pedidos.</p>
      <p class="!my-1.5 text-sky-200">@design-taste Revisa que los estados de error y corrección se distingan con claridad.</p>
    </div>
  <div class="mt-2 text-[9.5px] text-neutral-400 leading-snug">Las referencias y los comandos se adaptan a la interfaz del agente; las reglas generales del proyecto ya viven en <code class="font-mono text-[#F54927]">AGENTS.md</code>.</div>
  </div>
</div>

---
level: 2
clicks: 2
---

# Issues y documentación como fuente de verdad

<AiSpecWorkflow class="mt-1.5" />

---
level: 2
---

# `AGENTS.md`: arquitectura, reglas y contexto único

<div class="grid grid-cols-2 gap-5 mt-2 items-stretch">
  <div class="rounded-xl border border-[#8A0E12]/20 bg-white p-4 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between pb-2.5 mb-3 border-b border-neutral-100">
        <div class="flex items-center gap-2 text-[#8A0E12] font-bold text-sm">
          <carbon:layers class="text-base" />
          <span>Restricciones de diseño y arquitectura</span>
        </div>
      </div>
      <div class="rounded-lg bg-[#1D1A1B] px-3 py-2 font-mono text-[10.5px] text-center mb-3 border border-white/10 text-neutral-200">
        <span class="text-[#f5989b] font-bold">web</span>
        <span class="text-neutral-500"> → </span>
        <span class="text-sky-300 font-bold">core/services</span>
        <span class="text-neutral-500"> → </span>
        <span class="text-emerald-300 font-bold">queries</span>
        <span class="text-neutral-500"> → </span>
        <span class="text-amber-300 font-bold">models</span>
      </div>
      <div class="space-y-2 text-xs">
        <div class="grid grid-cols-12 items-start gap-2">
          <span class="col-span-3 font-mono text-[10px] font-bold text-center py-0.5 rounded bg-[#8A0E12]/10 text-[#8A0E12] border border-[#8A0E12]/20">MVC</span>
          <span class="col-span-9 text-[#201E1E] leading-snug"><code class="font-mono text-[10.5px]">core/</code> no importa Flask HTTP; validaciones de servidor en <code class="font-mono text-[10.5px]">validators.py</code> separado.</span>
        </div>
        <div class="grid grid-cols-12 items-start gap-2">
          <span class="col-span-3 font-mono text-[10px] font-bold text-center py-0.5 rounded bg-amber-50 text-amber-800 border border-amber-200">Estructura</span>
          <span class="col-span-9 text-[#201E1E] leading-snug">Carpetas por capa y dominio: <code class="font-mono text-[10.5px]">admin/</code> (<code class="font-mono text-[10.5px]">core/</code>, <code class="font-mono text-[10.5px]">web/</code>, <code class="font-mono text-[10.5px]">tests/</code>) y <code class="font-mono text-[10.5px]">portal/src/modules/</code>.</span>
        </div>
        <div class="grid grid-cols-12 items-start gap-2">
          <span class="col-span-3 font-mono text-[10px] font-bold text-center py-0.5 rounded bg-sky-50 text-sky-800 border border-sky-200">UI</span>
          <span class="col-span-9 text-[#201E1E] leading-snug">Portal Vue exclusivamente con <code class="font-mono text-[10.5px]">shadcn-vue@2.9.0</code> + Tailwind CSS vía CLI oficial.</span>
        </div>
        <div class="grid grid-cols-12 items-start gap-2">
          <span class="col-span-3 font-mono text-[10px] font-bold text-center py-0.5 rounded bg-emerald-50 text-emerald-800 border border-emerald-200">Estilo</span>
          <span class="col-span-9 text-[#201E1E] leading-snug">Código y docstrings en español, soft delete con índices parciales y Conventional Commits.</span>
        </div>
      </div>
    </div>
    <div class="mt-3 pt-2.5 border-t border-neutral-100 text-[11px] text-[#606062] leading-snug">
      <strong class="text-[#201E1E]">Objetivo:</strong> evitar que los agentes inventen librerías, dupliquen lógica entre HTML y API o rompan convenciones.
    </div>
  </div>
  <div class="rounded-xl border border-[#8A0E12]/25 bg-[#FCF8F8] p-4 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between pb-2.5 mb-3 border-b border-[#8A0E12]/12">
        <div class="flex items-center gap-2 text-[#8A0E12] font-bold text-sm">
          <carbon:document class="text-base" />
          <span>Estado actual y rúbrica central</span>
        </div>
        <span class="text-[10px] uppercase tracking-wider font-semibold text-[#8A0E12]">Raíz del repo</span>
      </div>
      <div class="rounded-lg bg-white border border-[#8A0E12]/16 py-2 px-3 mb-3 grid grid-cols-3 divide-x divide-neutral-200 text-center">
        <div>
          <div class="font-mono text-lg font-bold text-[#8A0E12] leading-tight">1.533</div>
          <div class="text-[10px] text-[#606062] font-medium">líneas vivas</div>
        </div>
        <div>
          <div class="font-mono text-lg font-bold text-[#1D4ED8] leading-tight">85</div>
          <div class="text-[10px] text-[#606062] font-medium">criterios CRI-XX</div>
        </div>
        <div>
          <div class="font-mono text-lg font-bold text-emerald-700 leading-tight">E1 + E2</div>
          <div class="text-[10px] text-[#606062] font-medium">39 + 46 ítems</div>
        </div>
      </div>
      <div class="space-y-2 text-xs text-[#201E1E]">
        <div class="flex items-start gap-2">
          <carbon:list-checked class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Rúbrica embebida:</strong> los criterios de <code class="font-mono text-[10.5px]">CRITERIOS PS.xlsx</code> nunca se borran; se contrastan en cada tarea.</span>
        </div>
        <div class="flex items-start gap-2">
          <carbon:checkmark-outline class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Revisión humana:</strong> revisamos el diff y la evidencia; distinguimos lo probado (pytest, PostgreSQL, Chrome), lo inspeccionado y los pendientes P1/P2.</span>
        </div>
        <div class="flex items-start gap-2">
          <carbon:tool-box class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Reglas de herramientas:</strong> activa <code class="font-mono text-[10.5px]">ponytail</code> y obliga a consultar <code class="font-mono text-[10.5px]">graphify</code> antes de explorar a ciegas.</span>
        </div>
      </div>
    </div>
    <div class="mt-3 rounded-lg bg-[#1D1A1B] text-neutral-100 px-3 py-2 font-mono text-[10.5px] border border-[#8A0E12]/30 flex items-center justify-between gap-2">
      <span><span class="text-[#f0767a]">CLAUDE.md</span> → <span class="text-emerald-300">@AGENTS.md</span></span>
      <span class="text-neutral-400 text-[10px]">contexto compartido entre agentes</span>
    </div>
  </div>
</div>

---
level: 2
clicks: 3
---

# Ciclo vivo de `AGENTS.md`: siempre sincronizado

<AiAgentsLifecycle class="mt-2" />

---
level: 2
---

# Skills y herramientas para optimizar a los agentes

<div class="rounded-xl bg-[#FCF8F8] border border-[#8A0E12]/18 px-4 py-2.5 mt-1.5 flex items-center justify-between gap-4 text-xs">
  <div class="flex items-center gap-2.5 text-[#201E1E]">
    <carbon:tool-box class="text-[#8A0E12] text-base shrink-0" />
    <span>Complementamos <code class="font-mono text-[#8A0E12] font-semibold">AGENTS.md</code> con <strong>skills y utilidades</strong> para reducir consumo de tokens, navegar el repo con precisión y sostener calidad visual.</span>
  </div>
</div>

<div class="grid grid-cols-3 gap-4 mt-3 items-stretch">
  <div class="rounded-xl border border-neutral-300/90 border-t-3 border-t-[#201E1E] bg-white px-3.5 py-3 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-2">
        <span class="font-mono font-bold text-xs px-2 py-0.5 rounded bg-[#201E1E] text-white">ponytail</span>
        <span class="text-[10px] font-semibold uppercase tracking-wider text-[#606062]">Menor diff</span>
      </div>
      <div class="flex items-center gap-1.5 text-xs font-semibold text-[#201E1E] mb-1.5">
        <carbon:cut class="text-[#201E1E] shrink-0" />
        <span>Lazy senior dev mode</span>
      </div>
      <p class="text-[11.5px] text-[#201E1E] !leading-snug !my-1">
        Prioriza el <strong>cambio mínimo completo</strong>, reutiliza código del proyecto y evita abstracciones innecesarias o respuestas infladas.
      </p>
    </div>
    <div class="mt-2.5 pt-2 border-t border-neutral-100 text-[10.5px] text-[#606062] leading-snug">
      <strong class="text-[#201E1E]">Impacto:</strong> menos tokens de salida, diffs acotados y cierre explícito de riesgos u omisiones.
    </div>
  </div>
  <div class="rounded-xl border border-[#8A0E12]/25 border-t-3 border-t-[#8A0E12] bg-[#FCF8F8] px-3.5 py-3 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-2">
        <span class="font-mono font-bold text-xs px-2 py-0.5 rounded bg-[#8A0E12] text-white">graphify</span>
        <span class="text-[10px] font-semibold uppercase tracking-wider text-[#8A0E12]">Contexto</span>
      </div>
      <div class="flex items-center gap-1.5 text-xs font-semibold text-[#8A0E12] mb-1.5">
        <carbon:chart-relationship class="text-[#8A0E12] shrink-0" />
        <span>Grafo de conocimiento local</span>
      </div>
      <p class="text-[11.5px] text-[#201E1E] !leading-snug !my-1">
        Indexa módulos, relaciones y rutas de dependencia en <code class="font-mono text-[10.5px]">graphify-out/</code> para consultar antes de hacer búsquedas masivas.
      </p>
    </div>
    <div class="mt-2.5 pt-2 border-t border-[#8A0E12]/12 text-[10.5px] text-[#606062] leading-snug">
      <strong class="text-[#8A0E12]">Impacto:</strong> ahorra tokens de entrada y se actualiza localmente.
    </div>
  </div>
  <div class="rounded-xl border border-[#1D4ED8]/25 border-t-3 border-t-[#1D4ED8] bg-white px-3.5 py-3 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-2">
        <span class="font-mono font-bold text-xs px-2 py-0.5 rounded bg-[#1D4ED8] text-white">design-taste</span>
        <span class="text-[10px] font-semibold uppercase tracking-wider text-[#1D4ED8]">Directivas UI</span>
      </div>
      <div class="flex items-center gap-1.5 text-xs font-semibold text-[#1D4ED8] mb-1.5">
        <carbon:color-palette class="text-[#1D4ED8] shrink-0" />
        <span>Estándar visual</span>
      </div>
      <p class="text-[11.5px] text-[#201E1E] !leading-snug !my-1">
        Fija reglas concretas de tipografía, contraste, jerarquía y estados de interfaz para evitar diseños genéricos y poco accesibles.
      </p>
    </div>
    <div class="mt-2.5 pt-2 border-t border-neutral-100 text-[10.5px] text-[#606062] leading-snug">
      <strong class="text-[#1D4ED8]">Impacto:</strong> vistas coherentes y accesibles integradas sobre <code class="font-mono text-[10.5px]">shadcn-vue</code> + Tailwind.
    </div>
  </div>
</div>

<div class="mt-3 rounded-lg bg-[#1D1A1B] text-neutral-200 px-4 py-2 text-[11px] flex items-center justify-between border border-white/10">
  <span>Versionadas a nivel proyecto en <span class="font-mono font-semibold text-[#f5989b]">.agents/skills/</span> y registradas en <span class="font-mono font-semibold text-emerald-300">skills-lock.json</span>.</span>
  <span class="font-mono text-[10px] text-neutral-400 shrink-0">disponibles para todo el equipo</span>
</div>

---
level: 2
---

# Ahorro de tokens y contexto: `ponytail` y `graphify`

<div class="grid grid-cols-2 gap-5 mt-2 items-stretch">
  <div class="rounded-xl border border-neutral-300/90 bg-white p-4 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between pb-2.5 mb-2.5 border-b border-neutral-100">
        <div class="flex items-center gap-2 text-[#201E1E] font-bold text-sm">
          <carbon:cut class="text-base text-[#8A0E12]" />
          <span>ponytail</span>
        </div>
        <span class="font-mono text-[10px] px-2 py-0.5 rounded bg-neutral-100 text-[#201E1E] border border-neutral-200 font-semibold">tres modos: lite - full - ultra</span>
      </div>
      <div class="rounded-lg bg-[#F9EFEF] border border-[#8A0E12]/16 px-2 py-2 mb-3 text-[10px] font-mono text-center text-[#201E1E] whitespace-nowrap">
        <span class="font-bold text-[#8A0E12]">1.</span> ¿Necesario? → <span class="font-bold text-[#8A0E12]">2.</span> Reutilizar → <span class="font-bold text-[#8A0E12]">3.</span> stdlib → <span class="font-bold text-[#8A0E12]">4.</span> Mínimo
      </div>
      <div class="space-y-2 text-xs text-[#201E1E]">
        <div class="flex items-start gap-2">
          <carbon:clean class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Cero sobre-ingeniería:</strong> elimina wrappers, flags y código "por las dudas"; modifica solo el alcance necesario.</span>
        </div>
        <div class="flex items-start gap-2">
          <carbon:security class="text-emerald-700 shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Nunca recorta:</strong> validaciones en bordes de confianza, seguridad, accesibilidad ni manejo de errores.</span>
        </div>
        <div class="flex items-start gap-2">
          <carbon:warning-alt class="text-amber-700 shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Cierre transparente:</strong> declara en 1–2 líneas qué se omitió o no se verificó y el riesgo remanente tras los cambios.</span>
        </div>
      </div>
    </div>
    <div class="mt-3 pt-2.5 border-t border-neutral-100 text-[11px] text-[#606062] leading-snug">
      <strong class="text-[#201E1E]">Resultado:</strong> menos tokens en generación/revisión y cambios focalizados fáciles de auditar.
    </div>
  </div>
  <div class="rounded-xl border border-[#8A0E12]/25 bg-[#FCF8F8] p-4 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between pb-2.5 mb-2.5 border-b border-[#8A0E12]/12">
        <div class="flex items-center gap-2 text-[#8A0E12] font-bold text-sm">
          <carbon:chart-relationship class="text-base" />
          <span>graphify</span>
        </div>
        <span class="text-[10px] uppercase tracking-wider font-semibold text-[#8A0E12]">Grafo real del repo</span>
      </div>
      <div class="rounded-lg bg-white border border-[#8A0E12]/16 py-2 px-2 mb-3 grid grid-cols-4 divide-x divide-neutral-200 text-center">
        <div>
          <div class="font-mono text-base font-bold text-[#201E1E] leading-tight">301</div>
          <div class="text-[9.5px] text-[#606062]">archivos</div>
        </div>
        <div>
          <div class="font-mono text-base font-bold text-[#8A0E12] leading-tight">3.252</div>
          <div class="text-[9.5px] text-[#606062]">nodos</div>
        </div>
        <div>
          <div class="font-mono text-base font-bold text-[#1D4ED8] leading-tight">6.460</div>
          <div class="text-[9.5px] text-[#606062]">aristas</div>
        </div>
        <div>
          <div class="font-mono text-base font-bold text-emerald-700 leading-tight">0</div>
          <div class="text-[9.5px] text-[#606062]">tokens API</div>
        </div>
      </div>
      <div class="space-y-2 text-xs text-[#201E1E]">
        <div class="flex items-start gap-2">
          <carbon:checkmark-outline class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Consulta dirigida:</strong> traza flujos y dependencias en 170 comunidades antes de hacer <code class="font-mono text-[10.5px]">grep</code>/<code class="font-mono text-[10.5px]">find</code> a ciegas.</span>
        </div>
        <div class="flex items-start gap-2">
          <carbon:renew class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Solo local e incremental:</strong> ignorado en Git (<code class="font-mono text-[10.5px]">.graphifyignore</code>); se refresca con hook <code class="font-mono text-[10.5px]">post-commit</code>.</span>
        </div>
      </div>
    </div>
    <div class="mt-3 rounded-lg bg-[#1D1A1B] text-neutral-100 px-3 py-2 font-mono text-[10px] space-y-0.5 border border-[#8A0E12]/30">
      <div><span class="text-[#f0767a]">$</span> graphify query "flujo autorizacion pedidos"</div>
      <div><span class="text-[#f0767a]">$</span> graphify path "ListadoAutorizaciones.vue" "Solicitud"</div>
      <div><span class="text-[#f0767a]">$</span> graphify update . <span class="text-neutral-400"># actualiza sin consumir tokens</span></div>
    </div>
  </div>
</div>

---
level: 2
class: '!pt-6 !pb-12 !px-10'
---

<div class="flex items-baseline justify-between gap-4 mb-2">
  <h1 class="!text-2xl !my-0">Grafo de conocimiento en <code class="font-mono">graphify</code></h1>
  <span class="font-mono text-[11px] px-2.5 py-0.5 rounded bg-[#8A0E12]/10 text-[#8A0E12] font-semibold shrink-0">3.252 nodos · 6.460 aristas · 170 comunidades</span>
</div>

<div class="w-full flex justify-center">
  <div class="rounded-xl overflow-hidden border border-[#8A0E12]/25 shadow-md bg-[#0f1018] inline-flex">
    <img
      src="/graphify.png"
      alt="Visualización del grafo de conocimiento de graphify del repositorio (3.252 nodos, 6.460 aristas y 170 comunidades)"
      class="max-h-[420px] w-auto object-contain block"
    />
  </div>
</div>

---
level: 2
---

# Directivas de diseño: `design-taste` y `shadcn-vue`

<div class="grid grid-cols-2 gap-5 mt-2 items-stretch">
  <div class="rounded-xl border border-[#1D4ED8]/25 bg-white p-4 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between pb-2 mb-2.5 border-b border-neutral-100">
        <div class="flex items-center gap-2 text-[#1D4ED8] font-bold text-sm">
          <carbon:color-palette class="text-base" />
          <span>design-taste (taste-skill)</span>
        </div>
      </div>
      <div class="space-y-2 text-xs text-[#201E1E]">
        <div class="flex items-start gap-2">
          <span class="text-[#8A0E12] font-bold shrink-0">✕</span>
          <span class="leading-snug"><strong>Erradica clichés de IA:</strong> sin tarjetas genéricas repetitivas, gradientes violetas/neón, emojis decorativos ni textos sin jerarquía.</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-[#1D4ED8] font-bold shrink-0">✓</span>
          <span class="leading-snug"><strong>Calibración visual:</strong> paleta consistente con un único acento, contraste verificado y escala tipográfica clara en español.</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-[#1D4ED8] font-bold shrink-0">✓</span>
          <span class="leading-snug"><strong>Estados completos:</strong> obliga a diseñar carga, estado vacío, validación junto al campo y recuperación ante errores.</span>
        </div>
        <div class="flex items-start gap-2">
          <carbon:view class="text-[#1D4ED8] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Inspección real en navegador:</strong> capturas y control de desbordes en <code class="font-mono text-[10.5px]">390 / 900 / 1440 px</code>.</span>
        </div>
      </div>
    </div>
  </div>
  <div class="rounded-xl border border-[#8A0E12]/25 bg-[#FCF8F8] p-4 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between pb-2 mb-2.5 border-b border-[#8A0E12]/12">
        <div class="flex items-center gap-2 text-[#8A0E12] font-bold text-sm">
          <carbon:touch-1 class="text-base" />
          <span>Integración con el stack del proyecto</span>
        </div>
      </div>
      <div class="space-y-2 text-xs text-[#201E1E]">
        <div class="flex items-start gap-2">
          <carbon:code-reference class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Stack único:</strong> <code class="font-mono text-[10.5px]">shadcn-vue@2.9.0</code> + <code class="font-mono text-[10.5px]">reka-ui</code> + Tailwind CSS 4; primitivas instaladas siempre vía CLI oficial.</span>
        </div>
        <div class="flex items-start gap-2">
          <carbon:checkmark-outline class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>3 cortes responsive:</strong> móvil (&lt; 767 px), tablet (768–1024 px) y escritorio (&gt; 1025 px), con tablas adaptadas a tarjetas.</span>
        </div>
        <div class="flex items-start gap-2">
          <carbon:checkmark-outline class="text-[#8A0E12] shrink-0 mt-0.5 text-sm" />
          <span class="leading-snug"><strong>Accesibilidad táctil:</strong> HTML5 semántico, controles &ge; 48 × 48 px y teclado propio &ge; 56 × 56 px en el Kiosco de Entregas.</span>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="mt-3 rounded-xl bg-[#1D1A1B] text-white px-4 py-2.5 border border-[#8A0E12]/35 flex items-center justify-between gap-4">
  <div class="flex items-center gap-2.5 text-xs text-neutral-100">
    <carbon:bot class="text-[#f5989b] text-base shrink-0" />
    <span><span class="font-bold text-white">Síntesis del uso de IA:</span> agentes en IDE/CLI + contexto preciso y modo Plan opcional + <span class="font-mono font-semibold text-[#f5989b]">AGENTS.md</span> y requisitos como guía + revisión humana con evidencia = cambios útiles y auditables.</span>
  </div>
</div>
