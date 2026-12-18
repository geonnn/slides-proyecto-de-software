---
layout: section
number: '03'
---

# Testeo y despliegue

Cómo probamos las reglas del comedor, la integración entre Flask y Vue y cada despliegue en el servidor de la cátedra.

---
level: 2
clicks: 2
---

# Pruebas del backend y de la API

<div class="mt-5 grid grid-cols-[165px_1fr] gap-y-3 gap-x-6 text-[17px] leading-snug">
  <strong>Reglas de negocio</strong>
  <div>Con <b>pytest</b> probamos las validaciones de almuerzos de residentes, la importación de personal y la configuración del comedor.</div>
  <strong>Autenticación</strong>
  <div>Verificamos que los endpoints protegidos exigieran un token Bearer incluso con una sesión administrativa abierta.</div>
  <strong>Pruebas manuales</strong>
  <div>También usamos <b>Insomnia y Postman</b> para enviar solicitudes a los endpoints y revisar los códigos de estado y las respuestas de Flask.</div>
</div>

<div class="mt-5 flex items-center gap-4 text-[16px] font-mono">
  <b>Cookie sin token Bearer</b>
  <div class="trayecto flex-1" :class="{ enviado: $clicks >= 1 }"></div>
  <b>Flask</b>
  <div v-click="1" class="respuesta rounded-lg bg-[#F9EFEF] text-[#8A0E12] px-4 py-2">401 · Acceso denegado</div>
</div>

<div class="mt-5 border-l-4 border-[#8A0E12] bg-[#F9EFEF] px-5 py-3 text-[17px]">
  <b>¿A qué día corresponde una cena entregada después de medianoche?</b>
  <div v-click="2" class="mt-1">Una prueba de Entregas verifica que el sistema la registre con la fecha del día anterior.</div>
</div>

<style scoped>
.trayecto { height: 2px; background: #d8babb; position: relative; }
.trayecto::after { content: ''; position: absolute; top: -5px; left: 0; width: 12px; height: 12px; border-radius: 50%; background: #8a0e12; }
.enviado::after { left: calc(100% - 12px); }
@media (prefers-reduced-motion: no-preference) {
  .trayecto::after { transition: left .45s ease-in-out; }
  .respuesta:not(.slidev-vclick-hidden) { transition-delay: .45s; }
}
</style>

---
level: 2
clicks: 2
---

# Validación del portal Vue

<div class="mt-8 grid grid-cols-2 gap-9 text-[18px] leading-snug">
  <div>
    <div class="font-bold text-[#8A0E12] text-[21px] mb-3">Diseño responsive</div>
    Revisamos cómo se adaptaba cada pantalla de todos los roles a distintos tamaños de dispositivo.
    <div class="mt-6 font-bold text-[#8A0E12] text-[21px] mb-3">Accesibilidad</div>
    Revisamos los nombres accesibles de los controles. En el kiosco, las etiquetas ARIA identifican cada dígito y la acción de limpiar el DNI.
  </div>
  <div class="rounded-xl bg-[#F9EFEF] p-6">
    <div class="font-bold text-[21px] mb-4">Almuerzos de residentes</div>
    <div>Con <b>Playwright</b> simulamos la API y probamos el flujo de confirmación en Chromium.</div>
    <div class="flex justify-between text-center text-[#8A0E12] my-3 text-[15px]">
      <div v-for="(width, i) in [390, 900, 1440]" :key="width" class="medida" :class="{ activa: $clicks === i }"><b>{{ width }} px</b><br>{{ i === 2 ? '2 columnas' : '1 columna' }}</div>
    </div>
    <div class="vista" :class="{ amplia: $clicks >= 2 }" :style="{ width: ['45%', '72%', '100%'][$clicks] }" aria-hidden="true">
      <div v-for="n in 4" :key="n">Residente {{ n }}</div>
    </div>
    <div>La prueba también verifica que el portal espere la confirmación antes de enviar el pedido.</div>
  </div>
</div>

<style scoped>
.medida { padding: 3px 10px; border-radius: 8px; }
.activa { background: #8a0e12; color: white; }
.vista { margin: 0 auto 12px; background: white; padding: 6px; border: 1px solid #c8a6a7; border-radius: 8px; display: grid; grid-template-columns: 1fr; gap: 3px; }
.vista.amplia { grid-template-columns: 1fr 1fr; }
.vista div { font-size: 13px; line-height: 18px; background: #f3f3f3; padding-left: 10px; border-left: 3px solid #8a0e12; }
@media (prefers-reduced-motion: no-preference) {
  .vista { transition: width .45s ease; }
  .medida { transition: background .25s, color .25s; }
}
</style>

---
level: 2
clicks: 2
---

# Del código local al servidor de la cátedra

<div class="etapas mt-10 grid grid-cols-[60px_1fr] gap-y-7 gap-x-4 text-[19px] leading-snug" :style="{ '--avance': ($clicks * 50) + '%' }">
  <div class="text-[#8A0E12] text-3xl font-bold">01</div>
  <div><strong>Revisión local</strong>
    <div class="mt-1">Revisábamos el código y ejecutábamos las pruebas de los módulos que habíamos modificado. En el portal también verificábamos la compilación de Vue.</div>
  </div>
  <div v-click="1" class="text-[#8A0E12] text-3xl font-bold">02</div>
  <div v-click="1"><strong>Push frecuentes con granularidad media</strong>
    <div class="mt-1">Agrupábamos cambios relacionados y hacíamos push con regularidad para probar el despliegue en el servidor de la cátedra.</div>
  </div>
  <div v-click="2" class="text-[#8A0E12] text-3xl font-bold">03</div>
  <div v-click="2"><strong>Verificación del despliegue</strong>
    <div class="mt-1">Probábamos la integración de Vue con Flask en el servidor y revisábamos los logs para identificar errores en las solicitudes.</div>
  </div>
</div>

<style scoped>
.etapas { position: relative; padding-left: 22px; }
.etapas::before { content: ''; position: absolute; left: 0; top: 0; width: 4px; height: var(--avance); background: #8a0e12; border-radius: 4px; }
@media (prefers-reduced-motion: no-preference) {
  .etapas::before { transition: height .45s ease; }
  .etapas .slidev-vclick-target { transition: opacity .35s, transform .35s; }
  .etapas .slidev-vclick-hidden { transform: translateY(12px); }
}
</style>
