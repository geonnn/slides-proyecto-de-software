# Proyecto de Software — Tema 4 (Presentación)

Presentación web desarrollada con [Slidev](https://sli.dev/) para la cátedra **Proyecto de Software** de la **Facultad de Informática — Universidad Nacional de La Plata (UNLP)**.

**Tema 4:** Integración de módulos, testeo y organización del trabajo (ver [consigna.md](./consigna.md)).

---

## Requisitos

- **Node.js** `>= 22`
- **pnpm** o **npm**

---

## Uso rápido

### Con `pnpm`

```bash
pnpm install
pnpm run dev
```

### Con `npm`

```bash
npm install
npm run dev
```

La presentación se abre automáticamente en http://localhost:3030 con recarga en vivo.

### Otros scripts

| Comando (`pnpm` / `npm`) | Descripción |
| :--- | :--- |
| `pnpm run dev` / `npm run dev` | Levanta el servidor local de desarrollo en `localhost:3030`. |
| `pnpm run build` / `npm run build` | Genera la aplicación estática en `dist/` lista para publicar. |
| `pnpm run export` / `npm run export` | Exporta las slides a PDF/PPTX *(requiere instalar `playwright-chromium`)*. |

---

## Estructura del proyecto

```text
.
├── slides.md                  # Archivo maestro: headmatter, portada, índice, imports y cierre
├── consigna.md                # Consigna del Tema 4
├── style.css                  # Paleta institucional (#8A0E12) y estilos globales
├── global-bottom.vue          # Barra superior y pie institucional en slides de contenido
├── pages/                     # Un archivo por eje temático (editable en paralelo)
│   ├── tema_1_metodologia_de_trabajo.md
│   ├── tema_2_git.md
│   ├── tema_3_testing_y_despliegue.md
│   └── tema_4_uso_de_IA.md
├── layouts/                   # Layouts institucionales personalizados
│   ├── cover.vue              # Portada principal
│   ├── section.vue            # Separador de cada tema
│   └── end.vue                # Slide de cierre
├── components/                # Componentes Vue interactivos y diagramas SVG animados
│   ├── GitBranchModel.vue
│   ├── GitWorkflowStage.vue
│   └── GitMergeCompare.vue
└── public/
    └── logo-unlp-info.png     # Escudo de la Facultad de Informática (UNLP)
```

---

## Cómo agregar slides en tu sección

Cada integrante puede editar directamente el archivo correspondiente dentro de `pages/` sin necesidad de modificar `slides.md`. Para agregar una nueva diapositiva al final de tu archivo, usá el separador `---` con `level: 2`:

```markdown
---
level: 2
---

# Título de la slide

Contenido en Markdown, bloques de código, diagramas Mermaid o componentes Vue.
```

> **Tip:** si una slide no lleva configuración propia (`layout`, `clicks`, etc.), dejá siempre una **línea en blanco** debajo de `---` antes del título.

---

## Controles útiles al presentar

| Atajo | Acción |
| :--- | :--- |
| `Space` / `→` / `←` | Siguiente / anterior paso de animación o slide |
| `↑` / `↓` | Slide anterior / siguiente (saltando animaciones) |
| `O` | Vista general de todas las slides (*Overview*) |
| `P` | Modo presentador (notas, vista previa y temporizador) |
| `C` | Activar herramientas de dibujo en vivo |
