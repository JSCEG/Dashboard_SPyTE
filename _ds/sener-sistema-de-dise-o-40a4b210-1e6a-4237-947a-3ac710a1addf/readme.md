# SENER · Sistema de Diseño

Sistema de diseño institucional para documentos, presentaciones (PPT) e informes (Word) de la
**Secretaría de Energía (SENER)** del Gobierno de México. Extraído del *Plan de Expansión del
Sistema Eléctrico Nacional 2024–2030* (SENER · CFE · CENACE).

> **Alcance.** Estilo visual editorial e institucional: serif de display + sans de texto, acento
> guinda, dorado de apoyo y paleta por tecnología de generación. Pensado para láminas 16:9 e
> informes impresos.

## Fuentes / origen
- Documento base: deck *Expansión Renovables — Propuesta* (Plan de Expansión SEN 2024–2030).
- Codebase aportado: `75.-Sistema de Diseño/` (montado vía File System Access).
- Repositorio de diseño: **JSCEG/DesingSystemSENER** — https://github.com/JSCEG/DesingSystemSENER
  (explorar para construir mejor sobre este producto).
- Tipografías: **Newsreader**, **Libre Franklin**, **IBM Plex Mono** (Google Fonts). Binarios
  institucionales **Noto Sans** y **Patria** en `assets/fonts/` para uso offline / Office.
- Logos institucionales: Gobierno de México y Secretaría de Energía (`assets/`).

---

## CONTENT FUNDAMENTALS — cómo se escribe
- **Idioma:** español de México (es-MX), registro institucional y sobrio.
- **Tono:** técnico, claro y afirmativo; orientado a política pública. Sin marketing ni superlativos.
- **Persona:** institucional / impersonal ("el sistema", "el país", "se proyecta"). No se usa "tú" ni "yo".
- **Títulos de lámina:** frase corta, a menudo terminada en punto ("Adiciones de capacidad por región.").
- **Antetítulos (kicker):** mayúsculas con tracking amplio `.14em`, en guinda ("SECCIÓN 01 · NUEVA CAPACIDAD").
- **Cifras:** siempre con separador de miles y unidad explícita (MW, GWh, %, MDP). Dos decimales en %.
  Rangos con guion corto (2024–2030). Fechas largas: "19 de junio de 2026".
- **Emoji:** nunca. Los marcadores son geométricos (● ◆ ▪ –) o íconos de línea.

## VISUAL FOUNDATIONS
- **Color.** Acento principal **guinda `#9B2247`**; apoyo **dorado `#E0A12E`**; **esmeralda `#0E8A6E`**
  para energía limpia/positivo; **cian `#1E9CB8`** como acento de dato. Neutrales cálidos
  (tinta `#1c1b1a`, gris `#6F6B66`, papel `#FAF8F5`, líneas `#ECE8E2`). Paleta por tecnología de
  8 colores (ver `tokens/colors.css`).
- **Tipografía.** **Newsreader** (serif) para display, títulos y cifras grandes; **Libre Franklin**
  (sans) para cuerpo, etiquetas y datos; **IBM Plex Mono** para cifras tabulares y KPIs. Contraste
  serif/sans fuerte. Tracking de kicker `.14em`; títulos display `-.015em`.
- **Fondos.** Blanco o papel cálido. Imágenes **a sangre** (full-bleed) en portada y secciones,
  con filete dorado de 4–5px en el borde superior. Sin gradientes decorativos; solo degradados
  sutiles de protección sobre foto (10% → 0% en 22%).
- **Separadores.** Filete con **rombo central** sobre línea degradada, en cualquiera de los 4 acentos.
  Variantes: filete pleno 2px, fino 1px, degradado direccional, punto central.
- **Bordes y tarjetas.** Esquinas casi rectas (radio 8px tarjetas/imágenes, 3px chips/resaltado).
  Sombra editorial suave `0 6px 20px rgba(0,0,0,.07)`. KPIs con regla lateral de 5px en color.
- **Listas.** Tres niveles: punto guinda (n1), anillo dorado (n2), guion gris (n3); sangría 34px/nivel.
  Variantes: cuadro, numerada (numeral Newsreader guinda), verificación (check esmeralda).
- **Énfasis.** Negrita (cifras ancla), cursiva (títulos de obra), subrayado dorado (enlaces),
  tachado gris (dato corregido), resaltado dorado tenue (un énfasis por bloque).
- **Animación.** Sobria: entrada con desplazamiento vertical de ~24px y fade
  (`cubic-bezier(.2,.7,.2,1)`), escalonada. Sin rebotes ni loops decorativos.
- **Layout de lámina.** Márgenes ~100×62px (1920×1080). Encabezado con kicker guinda + subtítulo gris
  y regla inferior; pie con nota/fuente a la izquierda y folio a la derecha.
- **Hover/press.** Hover oscurece el relleno (guinda → `#8E1F40`) o tinta tenue al 7% en outline/ghost.
  Estados deshabilitados al 45% de opacidad. Sin escalado en press.

## ICONOGRAPHY
- Íconos **SVG de línea** (estilo Feather/Lucide): trazo ~1.8–2.2, `stroke-linecap:round`. Se dibujan
  inline en guinda o gris. No hay fuente de íconos propia; usar **Lucide** como equivalente más cercano.
- **Set de íconos por tecnología (10):** mosaico redondeado con glifo blanco, un color por tecnología —
  FV `#E0A12E`, EO `#1E9CB8`, HID `#2E6FB0`, CC `#8A9099`, COG `#9AAE3B`, GEO `#C0552E`,
  CSP `#D98A2B`, CI `#5E6671`, BIO `#5B9A43`, H₂ `#3BA98C`. Componente **TechIcon** (`TECH_ICONS`).
- **Mapa GCR.** Las 10 Gerencias de Control Regional se dibujan desde `assets/gcr-data.js`
  (`window.GCR_PATHS`, viewBox 1000×626.3). Color institucional por gerencia (`GCR_COLORS`):
  Noreste `#3E8174`, Peninsular `#A33052`, Oriental `#6FA89A`, Central `#B24C6C`,
  Occidental `#A57F2C`, B. California `#7E3B52`, Noroeste `#1E5B4F`, Norte `#9B2247`,
  BC Sur `#A9CDC3`, Mulegé `#E0CA8E`. Popup: tarjeta blanca con filete guinda, cifra Newsreader
  en **MW** (unidad oficial MWac), % nacional y desglose por tecnología. Componente **GCRMap**.
- Marcadores de lista/separador: formas geométricas (●, ◆, ▪, –) construidas con CSS, no caracteres.
- **Sin emoji.** Logos institucionales en PNG (`assets/logo_gob.png`, `assets/logo_sener.png`).

---

## Índice / manifiesto
- `styles.css` — entrada global (solo `@import`). Enlaza este archivo en cualquier consumidor.
- `tokens/` — `colors.css`, `typography.css`, `spacing.css`, `fonts.css`.
- `guidelines/` — specimen cards: colores (marca, neutrales, tecnología, semánticos), tipografía
  (display, texto, mono, jerarquía, énfasis, formatos), separadores, listas, **tablas** (estados),
  superficies, logos, y mapeo a Office (`office-mapping.md`, `office-fonts.html`).
- `components/` — primitivas React (namespace `SENERSistemaDeDiseO_40a4b2`):
  - `core/` — **Button**, **Badge**, **Chip**, **TechIcon** (set de 10 íconos por tecnología + `TECH_ICONS`), **Icon** (set general: documentos, datos/dashboard, redes, energía + `ICON_NAMES`)
  - `data/` — **KPI**, **DataTable** (con fila destacada/total y `Delta`), **Gauge** (semicírculo/anillo/barra), **Timeline** (hoja de ruta), **RegionCard** (ficha de región)
  - `editorial/` — **Separator**, **Kicker**, **BulletList**, **TextColumns** (1/2/3 columnas con imagen), **Quote** (citas: barra, comilla, centrada, tarjeta)
  - `forms/` — **Checklist** (lista de verificación interactiva)
  - `reference/` — **TableOfContents** (índice), **Glossary** (glosario), **AcronymList** (siglas), **Bibliography** (bibliografía)
  - `media/` — **Figure** (imagen/figura con pie numerado y fuente), **Gallery** (galería de imágenes)
  - `maps/` — **GCRMap** (10 Gerencias de Control Regional, popup de MW por tecnología), **EstadosMap** (32 estados, color por estado o coropleta), **MunicipiosMap** (2,469 municipios, color por estado o coropleta), **TransmissionMap** (Red Nacional de Transmisión DGMESNIE: mapa base de estados + líneas por kV + subestaciones)
  - `charts/` — **Chart** (ECharts con estilo SENER: barras, línea, dona/pie, radial, sankey, treemap, sunburst, árbol/treegraph, heatmap, combo y gantt; `SENER_CHART_PALETTE`, `TECH_PALETTE`)
  - `brand/` — **SocialLinks** (redes SENER + gob.mx), **QRCode** (código QR real al portal), **OfficialFooter** (pie gob.mx · leyenda del año), **Letterhead** (membrete de oficio)
- `slides/` — láminas de muestra 16:9: `portada`, `seccion`, `datos`.
- `templates/presentacion-sener/` — plantilla de presentación (deck) reutilizable (`.dc.html`).
- `assets/` — logos, imágenes (`reno_portada.png`, `reno_anexos.png`, `mujer.png`), `gcr-data.js`
  (dataset único de las GCR: `window.GCR_DATA` + `window.GCR_PATHS`) y `fonts/`.
- `SKILL.md` — definición de skill (compatible con Agent Skills / Claude Code).

## Caveats
- **Escala tipográfica del deck (legibilidad alta).** La escala se subió ~12–14% para lectura cómoda:
  títulos de lámina ~59px, antetítulos/etiquetas y pies ~25px, cuerpo ~27px, ítems de índice ~27px,
  notas al pie en IBM Plex Mono ~20px. Tokens `--fs-*` y etiquetas de gráficos (`FS`) y mapas subidos en
  proporción. Mantener estas proporciones para conservar la consistencia visual.
- **Exportar PNG.** `Chart` y los 4 mapas (`GCRMap`, `EstadosMap`, `TransmissionMap`, `MunicipiosMap`)
  traen embebido el botón **Exportar PNG** (overlay superior derecho) que descarga a ×3 (~300 dpi).
  Para una figura propia: `<ExportButton getSvg={() => svgEl} />` o `getInstance={() => echartsInst}`.
- Las tipografías de pantalla se cargan desde **Google Fonts (CDN)**. El compilador reporta 0
  `@font-face` propios porque se usa `@import` de Google Fonts. Para uso 100% offline o en Office,
  sustituir por binarios locales (`assets/fonts/`) escribiendo reglas `@font-face` en `tokens/fonts.css`.
- En PowerPoint/Word: instalar Newsreader, Libre Franklin e IBM Plex Mono, o mapear a sustitutos
  (Georgia / Franklin Gothic / Consolas). Ver `guidelines/office-mapping.md`.
