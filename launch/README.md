# launch/ — materiales de difusión en borrador

Nada de esta carpeta está publicado. Cada pieza necesita aprobación explícita de Sergio antes de
publicarse en cualquier canal.

Catálogo final: Lens Suite, ContainerLens, FastSalesforce y X Focus. Las piezas 01–04 apuntan a Lens
Suite (los módulos Sharing inspector, Setup Audit Trail, Duplicate finder y Compare user access ya viven
dentro de Lens Suite). Las piezas 05 y 06 apuntan a ContainerLens y X Focus.

| Pieza | Archivo | Producto | Captura | Estado |
| --- | --- | --- | --- | --- |
| 01 | [01-who-can-see-this-record.md](01-who-can-see-this-record.md) | Lens Suite | `img/who-can-see-this-salesforce-record.png` | **Final ES/EN para aprobación** |
| 02 | [02-setup-audit-trail-legible.md](02-setup-audit-trail-legible.md) | Lens Suite (Setup Audit Trail) | `img/salesforce-setup-audit-trail-export.png` | Borrador |
| 03 | [03-duplicates-that-already-exist.md](03-duplicates-that-already-exist.md) | Lens Suite (Duplicate finder) | `img/find-existing-duplicate-records-salesforce.png` | Borrador |
| 04 | [04-match-two-users-access.md](04-match-two-users-access.md) | Lens Suite (Compare user access) | `img/compare-two-salesforce-users-permissions.png` | Borrador |
| 05 | [05-multiple-orgs-containers.md](05-multiple-orgs-containers.md) | ContainerLens | `img/multiple-salesforce-orgs-same-browser-containers.png` | Borrador |
| 06 | [06-x-without-sidebars.md](06-x-without-sidebars.md) | X Focus | `img/hide-x-sidebars.png` | Borrador |

## Orden recomendado del resto

| Orden | Pieza | Dónde iría |
| --- | --- | --- |
| 1 | **02 · Setup Audit Trail legible** | LinkedIn ES/EN y Trailblazer Community; después r/salesforce. Es el problema de auditoría más buscado y la guía ya explica el trabajo manual. |
| 2 | **05 · Varias orgs en contenedores** | LinkedIn ES/EN, Trailblazer Community y r/salesforce. Producto distinto (ContainerLens) y problema diario de cuentas y sesiones. |
| 3 | **03 · Duplicados que ya existen** | r/salesforce y LinkedIn; Trailblazer como seguimiento. Encaja con administradores que ya buscaron duplicados en la org. |
| 4 | **04 · Igualar acceso de dos usuarios** | Trailblazer Community y LinkedIn; plantilla de Stack Exchange solo en preguntas de permisos que resuelva de verdad. |
| 5 | **06 · X sin barras laterales** | X (cuenta propia, ES/EN), r/firefox si las reglas lo permiten y Stack Exchange solo en preguntas sobre X. No va a comunidades de Salesforce. |

Reglas: sin reseñas falsas ni incentivadas; sin afirmar resultados que no estén medidos; enlaces con UTM
a la landing; capturas solo con datos ficticios; autoría declarada, extensión gratuita y sin telemetría
como argumento, no como eslogan.

## Enlaces UTM base

- 01 · https://sergioxp.github.io/salesforce-extensions/es/problems/who-can-see-this-salesforce-record/?utm_source=linkedin&utm_medium=social&utm_campaign=visibility (EN: `/problems/.../`)
- 02 · https://sergioxp.github.io/salesforce-extensions/problems/salesforce-setup-audit-trail-export/?utm_source=<canal>&utm_medium=<medio>&utm_campaign=visibility
- 03 · https://sergioxp.github.io/salesforce-extensions/problems/find-existing-duplicate-records-salesforce/?utm_source=<canal>&utm_medium=<medio>&utm_campaign=visibility
- 04 · https://sergioxp.github.io/salesforce-extensions/problems/compare-two-salesforce-users-permissions/?utm_source=<canal>&utm_medium=<medio>&utm_campaign=visibility
- 05 · https://sergioxp.github.io/salesforce-extensions/problems/multiple-salesforce-orgs-same-browser-containers/?utm_source=<canal>&utm_medium=<medio>&utm_campaign=visibility
- 06 · https://sergioxp.github.io/extensions/problems/hide-x-sidebars/?utm_source=<canal>&utm_medium=<medio>&utm_campaign=visibility

Las piezas 02–05 usan la versión EN de la guía en los borradores actuales; si se publican en español,
cambia `/problems/` por `/es/problems/` en el enlace. La pieza 01 ya incluye las dos versiones finales
con captura y UTM.
