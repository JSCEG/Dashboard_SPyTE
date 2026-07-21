# GUÍA DE OPERACIÓN · Dashboard de Planeación Energética (SENER)

Guía para saber **dónde y cómo operar cambios** en `Dashboard Geoespacial.dc.html`
(un solo Design Component: plantilla `<x-dc>` + clase `Component`).

---

## 1. Mapa del código

### Plantilla (markup)
| Zona | Qué es | Buscar en el archivo |
|---|---|---|
| `<helmet>` | Fuentes, Leaflet, CSS responsivo (breakpoints 1180 / 1080 / 900 / 820 px) | `@media (max-width` |
| Header | Logo, buscador global, selector de mapa base, Actualizar / Nuevo análisis / Exportar | `class="dg-header"` |
| Toolbar del mapa | Combos Entidad / Gerencia / Tecnología, Capas, Datasets, Análisis, medir/dibujar | `class="dg-toolbar"` |
| Menú Capas | Dropdown de capas por categoría | `MENÚ: Capas disponibles` |
| Menú Datasets | Conector Sheets/CSV/JSON (mock) | `MENÚ: Datasets externos` |
| Menú Análisis | Punto + radio + escenarios + capas masivas | `class="dg-anadrop"` |
| Leyenda | **Dinámica**: se arma con capas encendidas | `Leyenda flotante` |
| Panel detalle | Barra lateral derecha (inicia oculta, se abre al seleccionar) | `PANEL: Detalle del elemento` |
| Tab reabrir detalle | Botón flotante borde derecho | `class="dg-detailtab"` |
| Tabbar móvil | Pestañas inferiores (≤820px) | `class="dg-tabbar"` |

### Lógica (clase `Component`)
| Área | Métodos / propiedades clave |
|---|---|
| Catálogo de capas | `LAYERS` (key, cat, type, src, lazy, analysis), `SRC` (URLs GeoJSON CDN) |
| Carga de capas | `toggleLayer`, `_mockFetchGeo`, `_initLayers` — las `lazy:true` cargan al activar |
| Clic en mapa | `_initMap` (registra handlers), `_selectSub/_selectLine/_selectEstado/_selectGerencia/_selectMunicipio/_selectDatasetFeature/_selectGeneric` |
| Selección → panel | cada `_select*` hace `setState({selected})`; `componentDidUpdate` abre el panel automáticamente |
| Métricas contextuales | cada `_select*` adjunta `sel.metrics`; `renderVals` usa `S.selected.metrics` o el resumen del ámbito (`_recompute`) |
| Buscador | `_searchIndex` (índice por capas/datasets activos, caché → `_invalidateSearch()`), `_suggestions`, `onSearchKey` |
| Geocodificador | `_geocode` (Nominatim `countrycodes=mx`), `anaDirSearch/anaDirPick` (menú análisis), `_searchAddress` (respaldo del header) |
| Análisis geoespacial | `_anaPlace` (valida dentro de México y enfoca el radio), `_datasetRowsForMap` (datasets territoriales sólo dentro de la zona), `anaTogglePlacing`, `anaGoCoords`, `anaSetRadius`, `anaApplyPreset` + `ANA_PRESETS`, `anaRun`, `anaClear`, `onReset` (nuevo análisis completo) |
| Filtros | `onFiltroEnt/Ger/Tec` → `_applyFilters`; auto-capas `_ensureAuto/_revertAuto` |
| Leyenda | `legendGroups` en `renderVals` (kV, gerencias, capas activas, datasets) |
| Exportación | `_drawOverlays` (PNG con leyenda/métricas/detalle), PDF, Excel |

### Convenciones
- **Todo estilo es inline** en la plantilla; el CSS del `<helmet>` es solo responsivo/keyframes.
- Colores del sistema SENER: guinda `#9B2247`, dorado `#E0A12E`, esmeralda `#0E8A6E`, cian `#1E9CB8`; neutrales `#1c1b1a / #6F6B66 / #FAF8F5 / #ECE8E2`.
- Si agregas una capa: entrada en `LAYERS` (+`SRC` si tiene GeoJSON) → aparece sola en menú, leyenda, buscador y análisis (`analysis:true` la acota al radio).
- Si agregas elementos que deban buscarse: aliméntalos en `_searchIndex` y llama `_invalidateSearch()` al cambiar datos.

---

## 2. Estado de mejoras (plan)

### Hechas
- [x] Buscador y selector de mapa base movidos al header (más mapa visible).
- [x] Métricas contextuales al elemento seleccionado (gerencia, subestación, línea, estado, permiso/proyecto).
- [x] Panel de detalle inicia **oculto**; se desliza al seleccionar; tab flotante para reabrir.
- [x] Análisis: al ejecutar, el panel muestra **resumen por tipo** (X centrales, X líneas, X núcleos…), no un punto.
- [x] Menú de análisis simplificado: escenarios rápidos (Ambiental/Social/Cultural/Territorial), contador de capas.
- [x] Punto de análisis con 3 modos: **clic en mapa · coordenadas · dirección** (Nominatim, solo México).
- [x] Buscador del header con respaldo de **direcciones**: sin coincidencia local → busca como dirección.
- [x] Leyenda dinámica según capas activas (ya existía; documentada aquí).
- [x] Responsivo: colapso progresivo del header (1180/1080/900), menú análisis como hoja inferior en móvil (≤820px).
- [x] Navegación restringida a **México**: zoom mínimo 5 y límites rígidos para impedir desplazarse por el resto del mundo.
- [x] Flujo integrado **dataset + ubicación**: la fuente se elige desde Análisis y Particulares no dibuja sus 70 registros nacionales; sólo materializa los proyectos dentro del radio seleccionado.
- [x] Paneles sin empalme: Análisis cierra menús/detalle y oculta temporalmente la leyenda; al ejecutar, cierra Análisis y abre el resumen.
- [x] Botón **Nuevo análisis**: elimina datasets, marcadores, círculo, resultados, filtros y herramientas; restaura mapa color, zoom nacional y sólo Gerencias.

### Pendientes / siguientes pasos sugeridos
- [x] Leyenda accesible en móvil — pestaña "Leyenda" en la tabbar (alterna `legendOn`).
- [x] Radios cortos de análisis: 2 / 4 / 5 / 10 / 20 / 50 km.
- [x] Google Sheets: lectura vía `gviz/tq?tqx=out:csv` (CORS OK en hojas «Cualquier persona con el enlace»); aviso claro si la hoja no es pública.
- [x] Pestaña "Análisis" en la tabbar móvil (abre la hoja del análisis).
- [ ] Autocompletar direcciones mientras se escribe (debounce 400 ms) en vez de botón Buscar.
- [ ] Persistir en `localStorage` capas activas, mapa base y última zona de análisis.
- [ ] Historial de zonas de análisis (últimos 5 puntos) para regresar con un clic.
- [ ] Exportar el resumen del análisis (tabla por tipo) a Excel/PDF junto con el PNG.
- [ ] Indicador de carga por capa en la leyenda (spinner en capas `lazy` pesadas).

---

## 2b. Cambios de esta ronda (barra + herramientas + exportaciones)
- Barra de controles ya **no flota** al centro: es una franja completa pegada al header (scroll horizontal si no cabe) — el mapa gana toda la vista. Los menús Capas/Datasets/Análisis anclan a `top:60px`.
- **Dibujo/medición arreglados**: mientras hay un trazo activo (`this._handler`), los clics NO seleccionan elementos ni mueven la zona de análisis (guardas en `_onMapClick` y `_select*`); el doble clic que cierra un trazo ya no hace zoom (`doubleClickZoom` se suspende durante el trazo).
- **Exportaciones**: nueva fuente común `_anaRows()` (zona, radio, coordenadas y conteos por capa del análisis) → hoja "Análisis de zona" en Excel, sección "Análisis de zona" en PDF carta; archivos con fecha en el nombre.
- **2ª convocatoria · Particulares**: cruza la base con la pestaña `Minutas` por folio, conserva sólo la decisión más reciente de cada proyecto y muestra únicamente los que están en `Continúa`. El botón **Actualizar datos** vuelve a consultar ambas pestañas sin caché.
- **Flujo territorial de Particulares**: el catálogo la marca `analysisOnly`; al vincularla vuelve al panel Análisis con 70 disponibles y cero marcadores nacionales. Al ubicar la zona, mapa, métricas, buscador y leyenda usan sólo los registros dentro del radio.

## 3. Auditoría de fuentes (2026-07)
Verificación en vivo de las 23 URLs de `LAYERS`/`SRC` contra el CDN:
- ✅ 21 responden 200.
- ❌ `Gabvy/localidades_indigenas.geojson` → 404. **Corregido**: la capa apunta ahora a `Gabvy/loc_indigenas_datos.geojson` (archivo vivo, ~37 MB).
- ❌ `Mapas/Electricidad/municipios_sin_electrificar.geojson` → 404 (sin alternativa en el inventario). La capa avisa y ya **no aborta el análisis** (tolerancia por capa en `anaRun`, resto continúa; en el resumen aparece "fuente no disponible").
- Google Sheets **publicadas** (`/d/e/2PACX-…/pub?output=csv|tsv`): se leen tal cual (antes `_sheetCsvUrl` las reescribía mal → 404). Las no publicadas se convierten a `gviz/tq?tqx=out:csv`. TSV soportado por el parser.

## 4. Cómo probar rápido
1. **Dirección**: Análisis → pestaña "Dirección" → "palacio nacional cdmx" → Buscar → elegir resultado → el pin y el círculo se colocan.
2. **Coordenadas**: pestaña "Coordenadas" → `19.4326`, `-99.1332` → Ir.
3. **Respaldo del buscador**: escribir una dirección en el buscador del header y Enter (sin coincidencia local geocodifica).
4. **Resumen de análisis**: colocar punto → escenario "Ambiental" → Ejecutar → el panel derecho muestra conteos por capa.
