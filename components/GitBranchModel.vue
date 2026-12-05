<template>
  <div class="rounded-xl bg-white border border-[#8A0E12]/18 shadow-sm px-4 py-2.5">
    <div class="flex items-center justify-between text-[11px] pb-1.5 mb-1 border-b border-neutral-100">
      <span class="font-semibold text-[#201E1E]">Flujo de ramas y etiquetas de versión en GitLab</span>
      <div class="flex items-center gap-3.5 text-[10.5px] font-medium">
        <span class="inline-flex items-center gap-1.5 text-[#201E1E]">
          <span class="w-2.5 h-2.5 rounded-full bg-[#201E1E]" />
          main (tags SemVer)
        </span>
        <span class="inline-flex items-center gap-1.5 text-[#8A0E12]">
          <span class="w-2.5 h-2.5 rounded-full bg-[#8A0E12]" />
          dev (integración)
        </span>
        <span class="inline-flex items-center gap-1.5 text-[#1D4ED8]">
          <span class="w-2.5 h-2.5 rounded-full bg-[#1D4ED8]" />
          feat/*
        </span>
        <span class="inline-flex items-center gap-1.5 text-[#B45309]">
          <span class="w-2.5 h-2.5 rounded-full bg-[#D97706]" />
          fix/*
        </span>
      </div>
    </div>

    <svg
      viewBox="0 0 820 146"
      class="w-full h-auto"
      role="img"
      aria-label="Diagrama de estrategia de ramas main, dev, feat y fix con etiquetas SemVer"
    >
      <!-- Subtle horizontal lane guides -->
      <line x1="92" y1="42" x2="800" y2="42" stroke="#201E1E" stroke-opacity="0.10" stroke-width="2" stroke-dasharray="4 4" />
      <line x1="92" y1="84" x2="800" y2="84" stroke="#8A0E12" stroke-opacity="0.10" stroke-width="2" stroke-dasharray="4 4" />
      <line x1="92" y1="126" x2="800" y2="126" stroke="#1D4ED8" stroke-opacity="0.10" stroke-width="2" stroke-dasharray="4 4" />

      <!-- Lane labels -->
      <text x="10" y="46" fill="#201E1E" class="bm-lane">main</text>
      <text x="10" y="88" fill="#8A0E12" class="bm-lane">dev</text>
      <text x="10" y="130" fill="#1D4ED8" class="bm-lane-sm">feat / fix</text>

      <!-- main line -->
      <line x1="122" y1="42" x2="762" y2="42" stroke="#201E1E" stroke-width="3.2" stroke-linecap="round" />

      <!-- dev branch from main -->
      <path d="M 122 42 C 150 42, 150 84, 182 84 L 720 84" fill="none" stroke="#8A0E12" stroke-width="3.2" stroke-linecap="round" />

      <!-- feat/kiosco branch from dev & --no-ff merge back to dev -->
      <path d="M 182 84 C 210 84, 210 126, 240 126 L 348 126 C 378 126, 378 84, 408 84" fill="none" stroke="#1D4ED8" stroke-width="3" />

      <!-- release merge dev -> main (v1.1.0) -->
      <path d="M 408 84 C 440 84, 444 42, 478 42" fill="none" stroke="#201E1E" stroke-width="3" />

      <!-- fix/auth branch from dev & --no-ff merge back to dev -->
      <path d="M 526 84 C 552 84, 552 126, 582 126 L 640 126 C 668 126, 668 84, 696 84" fill="none" stroke="#D97706" stroke-width="3" />

      <!-- hotfix/patch release merge dev -> main (v1.1.1) -->
      <path d="M 696 84 C 728 84, 730 42, 762 42" fill="none" stroke="#201E1E" stroke-width="3" />

      <!-- SemVer Tag badges above main releases -->
      <g transform="translate(122, 14)">
        <rect x="-27" y="-9" width="54" height="18" rx="4" fill="#8A0E12" />
        <text y="3.5" fill="#ffffff" class="bm-tag">v1.0.0</text>
      </g>
      <g transform="translate(478, 14)">
        <rect x="-27" y="-9" width="54" height="18" rx="4" fill="#8A0E12" />
        <text y="3.5" fill="#ffffff" class="bm-tag">v1.1.0</text>
      </g>
      <g transform="translate(762, 14)">
        <rect x="-27" y="-9" width="54" height="18" rx="4" fill="#8A0E12" />
        <text y="3.5" fill="#ffffff" class="bm-tag">v1.1.1</text>
      </g>

      <!-- main nodes -->
      <circle cx="122" cy="42" r="8.5" fill="#201E1E" stroke="#ffffff" stroke-width="2.2" />
      <circle cx="478" cy="42" r="9.5" fill="#201E1E" stroke="#ffffff" stroke-width="2.2" />
      <circle cx="762" cy="42" r="9.5" fill="#201E1E" stroke="#ffffff" stroke-width="2.2" />

      <!-- dev nodes -->
      <circle cx="182" cy="84" r="7.5" fill="#8A0E12" stroke="#ffffff" stroke-width="2" />
      <circle cx="408" cy="84" r="9" fill="#8A0E12" stroke="#ffffff" stroke-width="2.2" />
      <circle cx="526" cy="84" r="7.5" fill="#8A0E12" stroke="#ffffff" stroke-width="2" />
      <circle cx="696" cy="84" r="9" fill="#8A0E12" stroke="#ffffff" stroke-width="2.2" />

      <!-- feat/* nodes -->
      <circle cx="240" cy="126" r="7" fill="#1D4ED8" stroke="#ffffff" stroke-width="2" />
      <circle cx="348" cy="126" r="7" fill="#1D4ED8" stroke="#ffffff" stroke-width="2" />

      <!-- fix/* nodes -->
      <circle cx="582" cy="126" r="7" fill="#D97706" stroke="#ffffff" stroke-width="2" />
      <circle cx="640" cy="126" r="7" fill="#D97706" stroke="#ffffff" stroke-width="2" />

      <!-- Inline subtle branch captions -->
      <g transform="translate(294, 108)">
        <rect x="-38" y="-8" width="76" height="15" rx="4" fill="#EFF6FF" stroke="#1D4ED8" stroke-opacity="0.35" stroke-width="1" />
        <text y="2.8" fill="#1D4ED8" class="bm-chip">feat/kiosco</text>
      </g>
      <g transform="translate(611, 108)">
        <rect x="-32" y="-8" width="64" height="15" rx="4" fill="#FFFBEB" stroke="#D97706" stroke-opacity="0.4" stroke-width="1" />
        <text y="2.8" fill="#B45309" class="bm-chip">fix/auth</text>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.bm-lane {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 12px;
  font-weight: 700;
}

.bm-lane-sm {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 11px;
  font-weight: 700;
}

.bm-tag {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 10px;
  font-weight: 700;
  text-anchor: middle;
}

.bm-chip {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9.2px;
  font-weight: 700;
  text-anchor: middle;
}

.bm-micro {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 9px;
  font-weight: 700;
  text-anchor: middle;
  opacity: 0.78;
}
</style>
