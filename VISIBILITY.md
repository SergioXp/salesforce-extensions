# Visibilidad — línea base y seguimiento

**Fecha de la foto inicial:** 20 de diciembre de 2026
**Próxima foto de métricas:** 20 de enero de 2027 (revisar también el panel de Chrome si Sergio
amplía la cuota o cambia el estado de AccessLens).
**Responsable de las métricas privadas:** Sergio (panel de Chrome Web Store y de AMO). Este archivo
solo guarda lo comprobable públicamente y deja columnas vacías para que él las rellene.

> Regla: no se inventan métricas. Si un dato no se puede ver desde fuera, la celda queda vacía hasta
> que Sergio lo copie del panel.

## 1. Inventario de repositorios y despliegue

| Producto | Carpeta / repo | Empaquetado (comando exacto) | Salida | Despliegue |
| --- | --- | --- | --- | --- |
| Lens Suite | `salesforce/lens-suite/` · `SergioXp/lens` | `cd salesforce/lens-suite && ./tools/package-browsers.sh` (o `npm run release`) | `dist/zips/lens-suite-{chromium,gecko}-<v>.zip` + source | `releases/publish.json` → `./suite --apply` |
| ShareLens | `salesforce/sharelens/` · `SergioXp/lens` (producto) | `cd salesforce/sharelens && ./tools/package-browsers.sh` | `dist/sharelens-{chromium,gecko}-<v>.zip` + source | `releases/publish.json` → `./suite --apply` |
| FastSalesforce | `salesforce/fastSalesforce/` · `SergioXp/fastSalesforce` | `cd salesforce/fastSalesforce && ./tools/package-browsers.sh` | `dist/fastsalesforce-{chromium,gecko}-<v>.zip` | `releases/publish.json` → `./suite --apply` |
| ContainerLens | `salesforce/containerlens/` · `SergioXp/containerlens` | `cd salesforce/containerlens && ./tools/package-browsers.sh` | `dist/containerlens-{chromium,gecko}-<v>.zip` | `releases/publish.json` → `./suite --apply` |
| AuditLens | `salesforce/auditlens/` · `SergioXp/auditlens` | `cd salesforce/auditlens && ./tools/package-browsers.sh` | `dist/auditlens-{chromium,gecko}-<v>.zip` | `releases/publish.json` → `./suite --apply` |
| DupeLens | `salesforce/dupelens/` · `SergioXp/dupelens` | `cd salesforce/dupelens && ./tools/package-browsers.sh` | `dist/dupelens-{chromium,gecko}-<v>.zip` | `releases/publish.json` → `./suite --apply` |
| AccessLens | `salesforce/accesslens/` · `SergioXp/accesslens` | `cd salesforce/accesslens && ./tools/package-browsers.sh` | `dist/accesslens-{chromium,gecko}-<v>.zip` | `releases/publish.json` → `./suite --apply` |
| X Focus | `publicas/extensions/x-focus/` · `SergioXp/extensions` | `cd publicas/extensions/x-focus && ./tools/package-browsers.sh` | `dist/x-focus-{chromium,gecko}-<v>.zip` | AMO por `releases/publish.json`; Chromium desde GitHub Releases |
| Hub Salesforce | `salesforce/salesforce-extensions/` · `SergioXp/salesforce-extensions` | Sin build: `python3 -m http.server 8080 --directory docs` | `docs/` (GitHub Pages) | Push a `main` (solo con orden de Sergio) |
| Hub público | `publicas/` · `SergioXp/extensions` | Sin build: `python3 -m http.server 8080 --directory docs` | `docs/` (GitHub Pages) | Push a `main` (solo con orden de Sergio) |

### Cómo se despliega a las tiendas

El script de Sergio es el publicador global del workspace (no hay que inventar otro):

```bash
node tools/publish-all.mjs                       # plan, solo lectura
node tools/publish-all.mjs --product <clave>     # plan de un producto
node tools/publish-all.mjs --apply               # pide confirmar "publicar"
./suite --plan                                   # plan con Novedades del CHANGELOG
./suite --check-releases                         # valida releases/ y changelogs
./suite --apply                                  # copia a releases/ y envía lo publicable
```

- El registro único es `releases/publish.json`. Las credenciales viven fuera del repo en
  `~/.config/salesforce-publish/` (`chrome-service-account.json`, `chrome.env`, `amo.env`).
- Chrome Web Store: API v2 con service account; solo actualiza ítems existentes (no crea fichas).
- AMO: `web-ext sign --channel listed` con JWT de la API; adjunta source ZIP donde aplique.
- La copia a `releases/` es independiente del envío y no se hace sin confirmación explícita.
- **Edge Add-ons:** no hay API integrada todavía. Primer envío manual desde Partner Center; el diseño
  para ampliar el publicador está en `docs/EDGE.md` (sin credenciales en el repo).

## 2. Contraste de versiones (20 dic 2026, antes de los cambios de visibilidad)

| Producto | Manifest local | `store/*.md` (antes) | README | Chrome publicado | AMO publicado | Notas |
| --- | --- | --- | --- | --- | --- | --- |
| Lens Suite | 1.1.2 | Chrome: 1.1.0 pendiente / AMO: 1.1.0 enviado | 1.1.2 · Chrome 1.1.0 · AMO 1.1.2 | 1.1.0 | 1.1.2 | Ficha Chrome obsoleta; el hub y `releases/README.md` son la referencia |
| ShareLens | 1.1.2 | Chrome: 1.1.0 preparada / AMO: 1.1.0 en revisión | 1.1.2 | Borrador 1.0.0 | 1.1.2 | Ficha desactualizada |
| FastSalesforce | 5.2.8 | Chrome: 5.2.6 publicada / AMO: 5.2.6 publicada | 5.2.8 | 5.2.8 | 5.2.8 | Fichas desactualizadas |
| ContainerLens | 1.5.3 | Chrome: 1.5.2 en borrador / AMO: 1.5.2 | 1.5.3 | 1.5.2 | 1.5.3 | Fichas desactualizadas |
| AuditLens | 1.3.7 | Chrome: 1.3.5 borrador / AMO: 1.3.7 | 1.3.7 | Sin ficha pública | 1.3.7 | Ítem antiguo retirado |
| DupeLens | 1.0.6 | Chrome: 1.0.4 / AMO: 1.0.6 | 1.0.6 | Sin ficha pública | 1.0.6 | Ítem antiguo retirado |
| AccessLens | 1.0.3 | Chrome: **1.0.0 pública** / AMO: 1.0.3 | 1.0.3 | **En disputa** | 1.0.3 | Ver contradicción abajo |
| X Focus | 1.3.0 | Chrome: sin publicar / AMO: publicada | 1.3.0 | Sin ficha | 1.3.0 | AMO publicada (el prompt decía que no estaba en tiendas) |

### Contradicciones abiertas (no resueltas por adivinación)

1. **AccessLens en Chrome.** `salesforce/lens-suite/store/CHROME_WEB_STORE.md` dice que en Chrome
   hay dos ítems publicados (FastSalesforce y AccessLens) y que Lens Suite sería la tercera;
   `salesforce/accesslens/store/CHROME_WEB_STORE.md` dice «Chrome 1.0.0 pública, pendiente de
   revisión». En cambio, el README del hub, `releases/README.md` y
   `releases/publish.json` dicen que AccessLens no tiene ficha pública en Chrome y que las tres
   públicas son FastSalesforce, Lens Suite y ContainerLens. **Pendiente: Sergio confirma en el panel
   de Chrome qué estado tiene AccessLens (y AuditLens/DupeLens) y qué ítems ocupan las tres plazas.**
   No se ha tocado `releases/publish.json` para esta duda.
2. **X Focus en tiendas.** El encargo decía que X Focus aún no está en ninguna tienda. Los repos
   (`publicas/extensions/x-focus/README.md`, `store/AMO_LISTING.md` y `releases/README.md`) dicen que
   la ficha de AMO está publicada y que la versión 1.3.0 está en AMO. Se sigue lo que dice el repo:
   X Focus tiene ficha en AMO y no tiene ficha en Chrome Web Store ni en Edge.
3. **Títulos de AMO.** Los títulos pedidos para Lens Suite (54), FastSalesforce (52) y
   ContainerLens/Firefox (46) superan el límite de 45 caracteres que exige `web-ext lint` para el
   `name` de Gecko. El manifest de Gecko usa el título corto (≤45) indicado en cada
   `store/AMO_LISTING.md`; la ficha de Chrome y los títulos de las páginas usan el título completo.

## 3. Línea base de métricas (Sergio rellena lo del panel)

Datos públicos comprobados el 20-12-2026: FastSalesforce 10 usuarios en Chrome; ninguna ficha de
Chrome muestra valoraciones; las tres fichas de Chrome constan solo en inglés; Lens Suite 1.1.0 en
Chrome frente a 1.1.2 en AMO; ContainerLens 1.5.2 en Chrome frente a 1.5.3 en AMO.

### Chrome Web Store

| Extensión | Usuarios | Instalaciones | Usuarios semanales | Desinstalaciones | Impresiones | Clics | Valoraciones | Reseñas | Posición búsquedas clave |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FastSalesforce | 10 (público) |  |  |  |  |  | 0 (público) | 0 (público) |  |
| Lens Suite |  |  |  |  |  |  | 0 (público) | 0 (público) |  |
| ContainerLens |  |  |  |  |  |  | 0 (público) | 0 (público) |  |
| ShareLens (borrador 1.0.0) | — | — | — | — | — | — | — | — | — |
| AuditLens (sin ficha) | — | — | — | — | — | — | — | — | — |
| DupeLens (sin ficha) | — | — | — | — | — | — | — | — | — |
| AccessLens (estado en disputa) |  |  |  |  |  |  |  |  |  |
| X Focus (sin ficha) | — | — | — | — | — | — | — | — | — |

Palabras clave a seguir en Chrome: `salesforce sharing`, `salesforce admin tools`, `who can see
salesforce record`, `salesforce setup shortcuts`, `salesforce audit trail`, `salesforce duplicate
finder`, `salesforce accounts`, `container salesforce`, `compare salesforce users permissions`,
`salesforce setup`.

### AMO (Firefox)

| Extensión | Usuarios | Instalaciones | Usuarios semanales | Desinstalaciones | Impresiones | Clics | Valoraciones | Reseñas | Posición búsquedas clave |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lens Suite |  |  |  |  |  |  |  |  |  |
| ShareLens |  |  |  |  |  |  |  |  |  |
| FastSalesforce |  |  |  |  |  |  |  |  |  |
| ContainerLens |  |  |  |  |  |  |  |  |  |
| AuditLens |  |  |  |  |  |  |  |  |  |
| DupeLens |  |  |  |  |  |  |  |  |  |
| AccessLens |  |  |  |  |  |  |  |  |  |
| X Focus |  |  |  |  |  |  |  |  |  |

### Microsoft Edge Add-ons

Sin cuenta de Partner Center todavía. Cuando exista, añadir una tabla por extensión con usuarios,
instalaciones, impresiones, clics, valoraciones y reseñas. La preparación está en cada
`store/EDGE_LISTING.md` y en `docs/EDGE.md`.

## 4. Registro de cambios de visibilidad

| Fecha | Bloque | Repos | Qué cambió |
| --- | --- | --- | --- |
| 20-12-2026 | 0 | `salesforce-extensions` | Línea base, inventario, comandos y contradicciones documentadas. |
| 20-12-2026 | 1–6 | Todos | Fichas EN/ES, locales, capturas, Edge, crecimiento en producto, landing por problema, `launch/` y verificación. Ver detalle en cada repo y en el resumen de sesión. |

---

## Ejecución del plan de visibilidad — 20-12-2026

### Corrección de catálogo aplicada

- **Catálogo final (todas las tiendas):** Lens Suite, ContainerLens y FastSalesforce. Fuera de Salesforce: X Focus.
- **Retiradas como productos separados:** ShareLens, AuditLens y DupeLens. Sus módulos (Sharing inspector, Setup Audit Trail, Duplicate finder) viven dentro de Lens Suite. Sus `store/CHROME_WEB_STORE.md` y `store/AMO_LISTING.md` son ahora avisos de retirada, sin fichas ni envíos nuevos. No hay ZIP suyos en `releases/`.
- **AccessLens:** temporalmente solo en AMO (Firefox), con aviso de migración a Lens Suite en la ficha y en la ayuda de la extensión. Sin ficha de Chrome ni Edge. Versión 1.3.2 (renumerada desde 1.1.3 porque AMO publica la 1.3.1).
- **Edge Add-ons:** solo Lens Suite, ContainerLens, FastSalesforce y X Focus tienen `store/EDGE_LISTING.md`.
- **Código y versión de la suite:** un único repo, `salesforce/lens-suite`, versión 1.1.4. Se eliminó el target ShareLens del build. Los repos ShareLens/AuditLens/DupeLens quedan congelados como históricos. Paridad funcional auditada y diferencias portadas a los módulos de la suite.

### Bloques completados

- **Bloque 1 — Fichas:** reescritas las fichas EN/ES de Lens Suite, ContainerLens, FastSalesforce y X Focus (resumen ≤132 Chrome, nombre Gecko ≤45, descripciones 1.900–3.300 caracteres); `_locales/en` y `_locales/es` en las cuatro activas y en AccessLens. Capturas nuevas 1280×800 (5 por extensión activa, datos ficticios, orden resultado → diagnóstico → exportación → ajustes/privacidad → más herramientas) y promos 440×280 + 1400×560.
- **Bloque 2 — Edge:** `store/EDGE_LISTING.md` para Lens Suite, ContainerLens, FastSalesforce y X Focus; pasos para Partner Center y diseño de ampliación del script a la API de Edge (sin credenciales).
- **Bloque 3 — Crecimiento:** kit común `growth.js` en Lens Suite (Chromium/Gecko), ContainerLens, FastSalesforce, AccessLens y X Focus: onboarding una vez, reseña tras valor o 3.ª sesión (una vez, con «No volver a mostrar», enlace según navegador), «Más herramientas» y soporte, novedades solo en cambios mayor/menor. Verificado con harness Node y `web-ext lint` sin errores; no se probó la instalación interactiva en Chrome/Firefox reales.
- **Bloque 4 — Landing:** 6 guías por problema EN/ES en `salesforce-extensions/docs/problems/<slug>/` y `docs/es/problems/<slug>/`, más `hide-x-sidebars` en el hub de X Focus. Incluyen hreflang/canonical, OG, JSON-LD SoftwareApplication + FAQPage, botón que detecta navegador, captura ficticia y FAQ. `sitemap.xml`, `robots.txt` y canonical en todas las páginas. Políticas en las mismas URLs. Documento de dominio propio en `salesforce/salesforce-extensions/DOMAIN.md`.
- **Bloque 5 — Difusión:** `salesforce/salesforce-extensions/launch/` con 6 piezas EN/ES, capturas y enlaces UTM; versiones por canal (LinkedIn, Trailblazer, r/salesforce, X y plantilla Stack Exchange). Todo en borrador, sin publicar.
- **Bloque 6 — Empaquetado:** ZIP nuevos en `releases/`: Lens Suite 1.1.4 (Chromium/Gecko), ContainerLens 1.5.4 (Chromium/Gecko), FastSalesforce 5.2.9 (Chromium/Gecko), AccessLens 1.3.2 (solo Gecko), X Focus 1.3.1 (Chromium/Gecko). Manifest en la raíz, versión correcta, sin datos reales ni secretos. `web-ext lint` con 0 errores en Gecko. Tests de Lens Suite: 25/25.

### Pendiente de Sergio

1. Confirmar en el panel de Chrome el estado de las fichas y subir Lens Suite 1.1.4, ContainerLens 1.5.4 y FastSalesforce 5.2.9.
2. Subir a AMO Lens Suite 1.1.4, ContainerLens 1.5.4, FastSalesforce 5.2.9 y X Focus 1.3.1; subir AccessLens 1.3.2 (solo AMO, con aviso de migración). Retirar o despublicar las fichas de ShareLens, AuditLens y DupeLens cuando lo decida.
3. Crear la cuenta de Microsoft Partner Center y publicar manualmente Lens Suite, ContainerLens, FastSalesforce y X Focus con los ZIP de Chromium; después se puede activar la API de Edge.
4. Rellenar las métricas del panel en las tablas de línea base de este documento.
5. Revisar y aprobar pieza a pieza los borradores de `launch/`. No se ha publicado nada.
6. Decidir si quiere dominio propio; `DOMAIN.md` deja el plan sin ejecutar.

### Próxima foto de métricas

**20-01-2027** (panel de Chrome/AMO/Edge: usuarios, instalaciones, impresiones, clics, valoraciones y reseñas).
