# Cambio a dominio propio (preparado, sin ejecutar)

Documento de trabajo para el día en que Sergio decida usar un dominio propio en lugar de
`https://sergioxp.github.io/salesforce-extensions/` (hub de Salesforce) y
`https://sergioxp.github.io/extensions/` (hub de X Focus). No se ha comprado ningún dominio ni se ha
cambiado ninguna configuración.

## 1. Qué habría que tocar

1. **DNS**: crear un registro `CNAME` del subdominio elegido (por ejemplo `extensions.sergio-dominio.com`)
   apuntando a `sergioxp.github.io`. Si se usa un dominio raíz, usar los registros `A`/`AAAA` que indique
   GitHub Pages para la cuenta.
2. **GitHub Pages**: en cada repositorio (`salesforce-extensions` y `extensions`), ajustar Settings → Pages →
   Custom domain y activar «Enforce HTTPS». GitHub crea el archivo `CNAME` en la rama de publicación.
3. **Textos y metadatos**:
   - En `salesforce/salesforce-extensions/docs/`: cambiar el prefijo de `canonical`, `hreflang`, Open Graph,
     JSON-LD, `sitemap.xml`, `robots.txt` y enlaces internos por el dominio nuevo.
   - En `publicas/docs/`: lo mismo para el hub de X Focus.
   - Actualizar la landing de cada ficha de tienda y los enlaces de soporte si cambian.
4. **Fichas de tienda y políticas**: la Chrome Web Store, AMO y Edge enlazan la URL de política de privacidad.
   Las URLs antiguas deben seguir respondiendo 200 o redirigir con 301 a la nueva URL equivalente. No cambiar
   el enlace de la ficha hasta comprobar que la redirección funciona.
5. **Scripts y extensiones**: `growth.js` (landing y URLs de tienda), enlaces de las páginas de novedades y
   onboarding, `store/*.md`, `README.md`, `VISIBILITY.md`, `launch/*.md` (UTM) y cualquier enlace de la
   documentación.
6. **Analítica**: no hay analítica propia. Si se activa una, debe declararse antes en las políticas y en
   las fichas de las tiendas; las extensiones no añaden llamadas de red.

## 2. Redirecciones necesarias con GitHub Pages

GitHub Pages no permite reglas de redirección del lado del servidor en un sitio de proyecto. Para mantener
las URLs antiguas se puede:

- Crear un repositorio de usuario `sergioxp.github.io` con páginas de redirección 301/`meta refresh` y
  `rel="canonical"` hacia el dominio nuevo para todas las rutas antiguas (incluidas
  `/salesforce-extensions/privacy/*.html` y `/extensions/privacy/x-focus.html`).
- O usar un proveedor con redirecciones (Cloudflare Pages, Netlify) delante del dominio nuevo y mantener
  las rutas antiguas redirigidas.

Mapa mínimo de redirecciones:

| URL antigua | URL nueva |
| --- | --- |
| `/salesforce-extensions/` | `/` |
| `/salesforce-extensions/extensions/lens.html` | `/extensions/lens.html` |
| `/salesforce-extensions/privacy/lens.html` | `/privacy/lens.html` |
| `/salesforce-extensions/problems/*` | `/problems/*` |
| `/salesforce-extensions/es/problems/*` | `/es/problems/*` |
| `/extensions/` | `/` (hub X Focus) |
| `/extensions/extensions/x-focus.html` | `/extensions/x-focus.html` |
| `/extensions/privacy/x-focus.html` | `/privacy/x-focus.html` |
| `/extensions/problems/hide-x-sidebars/` | `/problems/hide-x-sidebars/` |

(Las rutas exactas se mantienen cambiando solo esquema, host y, si se quiere, quitando el prefijo del repo.)

## 3. Orden recomendado

1. Comprar el dominio y configurar DNS y Pages con HTTPS.
2. Verificar que todas las páginas nuevas responden 200 y que `sitemap.xml` y `robots.txt` usan el dominio nuevo.
3. Configurar las redirecciones 301 de las URLs antiguas, en especial las de privacidad y las de las guías.
4. Actualizar las fichas de tienda y los enlaces de las extensiones (requiere nueva versión o revisión de ficha).
5. Dar de alta el dominio en Google Search Console y enviar el sitemap nuevo.
