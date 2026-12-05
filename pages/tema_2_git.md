---
layout: section
number: '02'
---

# Versionado y GitLab

Flujo de trabajo en Git (ramas, commits, etiquetado SemVer) y resolución de conflictos de integración.

---
level: 2
---

# Estrategia de ramas en GitLab

<GitBranchModel class="mt-1.5" />

<div class="grid grid-cols-3 gap-4 mt-3 items-stretch">
  <div class="rounded-xl border border-neutral-300/90 border-t-3 border-t-[#201E1E] bg-white px-3.5 py-3 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-1.5">
        <span class="font-mono font-bold text-xs px-2 py-0.5 rounded bg-[#201E1E] text-white">main</span>
        <span class="text-[10px] font-semibold uppercase tracking-wider text-[#606062]">Producción</span>
      </div>
      <p class="text-[11.5px] text-[#201E1E] !leading-snug !my-1">
        Aloja únicamente código estable y verificado, listo para desplegar en el servidor de la cátedra.
      </p>
    </div>
    <div class="mt-2 pt-2 border-t border-neutral-100 text-[10.5px] text-[#606062] leading-snug">
      <strong class="text-[#201E1E]">Regla:</strong> rama protegida; recibe hitos desde <code class="font-mono text-[#8A0E12]">dev</code> y cada entrega lleva tag SemVer.
    </div>
  </div>

  <div class="rounded-xl border border-[#8A0E12]/25 border-t-3 border-t-[#8A0E12] bg-[#FCF8F8] px-3.5 py-3 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-1.5">
        <span class="font-mono font-bold text-xs px-2 py-0.5 rounded bg-[#8A0E12] text-white">dev</span>
        <span class="text-[10px] font-semibold uppercase tracking-wider text-[#8A0E12]">Integración</span>
      </div>
      <p class="text-[11.5px] text-[#201E1E] !leading-snug !my-1">
        Reúne el avance continuo de todos los módulos antes de promocionar una versión a <code class="font-mono">main</code>.
      </p>
    </div>
    <div class="mt-2 pt-2 border-t border-[#8A0E12]/12 text-[10.5px] text-[#606062] leading-snug">
      <strong class="text-[#8A0E12]">Regla:</strong> todas las ramas parten de <code class="font-mono text-[#8A0E12]">dev</code> y se integran mediante <code class="font-mono text-[#8A0E12]">merge --no-ff</code>.
    </div>
  </div>

  <div class="rounded-xl border border-[#1D4ED8]/25 border-t-3 border-t-[#1D4ED8] bg-white px-3.5 py-3 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between mb-1.5">
        <span class="font-mono font-bold text-xs px-2 py-0.5 rounded bg-[#1D4ED8] text-white">feat/* - fix/*</span>
        <span class="text-[10px] font-semibold uppercase tracking-wider text-[#1D4ED8]">Por tarea</span>
      </div>
      <p class="text-[11.5px] text-[#201E1E] !leading-snug !my-1">
        Ramas cortas y aisladas para desarrollar una funcionalidad o corregir un error sin bloquear al resto del equipo.
      </p>
    </div>
    <div class="mt-2 pt-2 border-t border-neutral-100 text-[10.5px] text-[#606062] leading-snug">
      <strong class="text-[#1D4ED8]">Regla:</strong> se actualizan con <code class="font-mono">rebase dev</code> antes de mergear y se limpian tras integrarse.
    </div>
  </div>
</div>

---
level: 2
---

# Convención de commits y SemVer

<div class="grid grid-cols-2 gap-5 mt-2 items-stretch">
  <div class="rounded-xl border border-[#8A0E12]/20 bg-white p-4 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between pb-2.5 mb-3 border-b border-neutral-100">
        <div class="flex items-center gap-2 text-[#8A0E12] font-bold text-sm">
          <carbon:commit class="text-base" />
          <span>Conventional Commits</span>
        </div>
        <span class="text-[10px] uppercase tracking-wider font-semibold text-[#606062]">Historial legible</span>
      </div>
      <div class="rounded-lg bg-[#1D1A1B] px-3 py-2 font-mono text-[11.5px] text-center mb-3 border border-white/10">
        <span class="text-emerald-400 font-bold">&lt;tipo&gt;</span><span class="text-sky-300">(&lt;módulo&gt;)</span><span class="text-neutral-400">:</span> <span class="text-neutral-100">&lt;descripción breve&gt;</span>
      </div>
      <div class="space-y-2 text-xs">
        <div class="grid grid-cols-12 items-center gap-2">
          <span class="col-span-3 font-mono text-[10.5px] font-bold text-center py-0.5 rounded bg-emerald-50 text-emerald-800 border border-emerald-200">feat</span>
          <span class="col-span-9 text-[#201E1E] leading-tight">Nueva funcionalidad → <span class="text-[#606062] font-mono text-[10.5px]"> feat(api): alta pedidos</span></span>
        </div>
        <div class="grid grid-cols-12 items-center gap-2">
          <span class="col-span-3 font-mono text-[10.5px] font-bold text-center py-0.5 rounded bg-amber-50 text-amber-800 border border-amber-200">fix</span>
          <span class="col-span-9 text-[#201E1E] leading-tight">Corrección de bug → <span class="text-[#606062] font-mono text-[10.5px]"> fix(auth): validar JWT</span></span>
        </div>
        <div class="grid grid-cols-12 items-center gap-2">
          <span class="col-span-3 font-mono text-[10.5px] font-bold text-center py-0.5 rounded bg-indigo-50 text-indigo-800 border border-indigo-200">refactor</span>
          <span class="col-span-9 text-[#201E1E] leading-tight">Mejora interna sin cambiar comportamiento</span>
        </div>
        <div class="grid grid-cols-12 items-center gap-2">
          <span class="col-span-3 font-mono text-[10.5px] font-bold text-center py-0.5 rounded bg-sky-50 text-sky-800 border border-sky-200">test</span>
          <span class="col-span-9 text-[#201E1E] leading-tight">Pruebas unitarias o de integración</span>
        </div>
        <div class="grid grid-cols-12 items-center gap-2">
          <span class="col-span-3 font-mono text-[10.5px] font-bold text-center py-0.5 rounded bg-neutral-100 text-neutral-700 border border-neutral-200">docs</span>
          <span class="col-span-9 text-[#201E1E] leading-tight">Documentación, README y configuración</span>
        </div>
      </div>
    </div>
    <div class="mt-3 pt-2.5 border-t border-neutral-100 text-[11px] text-[#606062] leading-snug">
      <strong class="text-[#201E1E]">Buenas prácticas:</strong> commits <strong class="text-[#8A0E12]">atómicos</strong> (un cambio lógico por commit), en imperativo y enlazados al issue de GitLab (<code class="font-mono text-[#8A0E12]">Refs #14</code>).
    </div>
  </div>
  <div class="rounded-xl border border-[#8A0E12]/25 bg-[#FCF8F8] p-4 shadow-sm flex flex-col justify-between">
    <div>
      <div class="flex items-center justify-between pb-2.5 mb-3 border-b border-[#8A0E12]/12">
        <div class="flex items-center gap-2 text-[#8A0E12] font-bold text-sm">
          <carbon:tag class="text-base" />
          <span>Etiquetado SemVer</span>
        </div>
        <span class="text-[10px] uppercase tracking-wider font-semibold text-[#8A0E12]">vMAJOR.MINOR.PATCH</span>
      </div>
      <div class="rounded-lg bg-white border border-[#8A0E12]/16 py-2 px-4 mb-3 flex items-center justify-center gap-6">
        <div class="font-mono text-2xl font-bold tracking-tight">
          <span class="text-[#606062]">v</span><span class="text-[#8A0E12]">1</span><span class="text-neutral-300">.</span><span class="text-[#1D4ED8]">2</span><span class="text-neutral-300">.</span><span class="text-emerald-700">3</span>
        </div>
        <div class="flex items-center gap-2 text-[10px] font-mono font-bold">
          <span class="px-1.5 py-0.5 rounded bg-[#8A0E12]/10 text-[#8A0E12]">MAJOR</span>
          <span class="px-1.5 py-0.5 rounded bg-[#1D4ED8]/10 text-[#1D4ED8]">MINOR</span>
          <span class="px-1.5 py-0.5 rounded bg-emerald-600/12 text-emerald-800">PATCH</span>
        </div>
      </div>
      <div class="space-y-2 text-xs">
        <div class="grid grid-cols-12 items-start gap-2">
          <span class="col-span-3 font-mono text-[10.5px] font-bold text-center py-0.5 rounded bg-[#8A0E12] text-white">MAJOR</span>
          <span class="col-span-9 text-[#201E1E] leading-snug">Cambios incompatibles de API/modelo o entrega mayor (<code class="font-mono text-[10.5px] text-[#8A0E12]">BREAKING CHANGE</code>).</span>
        </div>
        <div class="grid grid-cols-12 items-start gap-2">
          <span class="col-span-3 font-mono text-[10.5px] font-bold text-center py-0.5 rounded bg-[#1D4ED8] text-white">MINOR</span>
          <span class="col-span-9 text-[#201E1E] leading-snug">Nuevas funcionalidades retrocompatibles al integrar commits <code class="font-mono text-[10.5px] text-[#1D4ED8]">feat:</code>.</span>
        </div>
        <div class="grid grid-cols-12 items-start gap-2">
          <span class="col-span-3 font-mono text-[10.5px] font-bold text-center py-0.5 rounded bg-emerald-700 text-white">PATCH</span>
          <span class="col-span-9 text-[#201E1E] leading-snug">Correcciones puntuales o hotfixes sin romper contratos (<code class="font-mono text-[10.5px] text-emerald-700">fix:</code>).</span>
        </div>
      </div>
    </div>
    <div class="mt-3 rounded-lg bg-[#1D1A1B] text-neutral-100 px-3 py-2 font-mono text-[10.5px] space-y-0.5 border border-[#8A0E12]/30">
      <div><span class="text-[#f0767a]">$</span> git tag -a v1.2.0 -m "Entrega 2: Flask + Vue"</div>
      <div><span class="text-[#f0767a]">$</span> git push origin v1.2.0</div>
    </div>
  </div>
</div>

---
level: 2
clicks: 4
---

# Fase 1: Stash y actualización de `dev`

<GitWorkflowStage stage="phase1" class="mt-2" />

---
level: 2
clicks: 3
---

# Fase 2: Rebase sobre `dev` y `stash pop`

<GitWorkflowStage stage="phase2" class="mt-2" />

---
level: 2
clicks: 3
---

# Conflictos en local, commit y push

<div class="grid grid-cols-12 gap-5 items-start mt-2">
<div class="col-span-6 flex flex-col gap-2.5">
<div class="text-xs font-bold uppercase tracking-wider text-[#8A0E12]">
1. Resolución de merge conflicts tras <code>git stash pop</code>
</div>

````md magic-move {lines: true}
```python
def listar_pedidos(q):
<<<<<<< Updated upstream
    # Cambios que llegaron desde dev
    return q.order_by(Pedido.fecha).all()
=======
    # Cambios locales del stash
    return q.filter_by(activo=True).all()
>>>>>>> Stashed changes
```

```python
def listar_pedidos(q):
    # Ambas partes integradas en local
    return (
        q.filter_by(activo=True)
        .order_by(Pedido.fecha)
        .all()
    )
```
````

<div class="rounded-lg bg-[#FCF8F8] border border-[#8A0E12]/18 px-3 py-2 text-xs">
  <div class="font-bold text-[#8A0E12] mb-1">2. Commitear y subir la rama</div>
  <div class="font-mono text-[11px] space-y-0.5 text-[#201E1E]">
    <div><span class="text-[#8A0E12] font-bold">$</span> git add &lt;archivos&gt;</div>
    <div><span class="text-[#8A0E12] font-bold">$</span> git commit -m "feat: filtrar pedidos activos"</div>
    <div><span class="text-[#8A0E12] font-bold">$</span> git push</div>
  </div>
</div>
</div>

<div class="col-span-6">
<GitWorkflowStage stage="commit" />
</div>
</div>

---
level: 2
clicks: 3
---

# Fase 3: Integración a `dev` (`--no-ff`)

<GitWorkflowStage stage="phase3" class="mt-2" />

---
level: 2
clicks: 2
---

# ¿Por qué `--no-ff` y `--no-edit`?

<GitMergeCompare class="mt-2" />
