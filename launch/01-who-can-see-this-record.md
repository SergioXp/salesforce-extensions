# Pieza 01 · Who can see this record, and why? / ¿Quién puede ver este registro y por qué?

- Producto: **Lens Suite**
- Captura: [`img/who-can-see-this-salesforce-record.png`](img/who-can-see-this-salesforce-record.png) (1280×800, datos ficticios)
- Primera ubicación recomendada: **LinkedIn (ES y EN)**. Reutilizable en Trailblazer Community.
- Estado: **final, listo para aprobación de Sergio**. No publicado.
- Nota de uso: en Stack Exchange, responde primero con los pasos manuales y deja el enlace al final; solo si la respuesta resuelve de verdad la pregunta.

## Versión final ES

![Captura de Lens Suite: quién puede ver un registro de Salesforce y por qué, con datos ficticios](img/who-can-see-this-salesforce-record.png)

**¿Quién puede ver este registro de Salesforce y por qué?**

Abrir una Account con el cliente y descubrir que un usuario no la ve —o que la ve quien no debería— suele acabar en una hora revisando Setup. Estas son las comprobaciones que puedes hacer a mano, sin instalar nada:

1. Abre **Setup → Sharing Settings** del objeto y revisa el OWD, las reglas de compartición y el acceso de invitados.
2. Mira la **jerarquía de roles**: el propietario del registro y quién está por encima.
3. Revisa **grupos públicos, territorios, colas y equipos** del usuario.
4. Comprueba si tiene **View All** o **Modify All** por perfil o permission set.
5. Baja al detalle y revisa los **permisos de campo (FLS)** del perfil y de sus permission sets.

Si con eso ya lo tienes claro, no necesitas ninguna herramienta. Cuando el caso se repite, Lens Suite muestra el acceso efectivo en el propio registro y explica el motivo de cada vía —propietario, jerarquía, reglas, grupos, territorios y FLS—, incluido por qué se deniega. Es de solo lectura y usa la sesión de Salesforce que ya tienes abierta en el navegador.

Probarlo gratis: https://sergioxp.github.io/salesforce-extensions/es/problems/who-can-see-this-salesforce-record/?utm_source=linkedin&utm_medium=social&utm_campaign=visibility

*Autoría: Sergio González Hidalgo. Extensión gratuita y de solo lectura; sin backend, sin cuenta y sin telemetría. No hay incentivos por reseñas.*

---

## Versión final EN

![Lens Suite screenshot: who can see a Salesforce record and why, with fictional data](img/who-can-see-this-salesforce-record.png)

**Who can see this Salesforce record, and why?**

You open an Account with the client and find that one user cannot see it — or that someone who should not see it can. Checking it by hand usually takes an hour in Setup. These are the checks you can run yourself, without installing anything:

1. Open **Setup → Sharing Settings** for the object and review the OWD, sharing rules and guest access.
2. Check the **role hierarchy**: who owns the record and who sits above them.
3. Review the user's **public groups, territories, queues and teams**.
4. Check whether the user has **View All** or **Modify All** through a profile or permission set.
5. Go one level deeper and review **field-level security (FLS)** for the profile and its permission sets.

If that settles it, you do not need a tool. When the case repeats, Lens Suite shows effective access on the record itself and explains the reason for every path — owner, hierarchy, rules, groups, territories and FLS — including why access is denied. It is read-only and uses the Salesforce session already open in your browser.

Try it free: https://sergioxp.github.io/salesforce-extensions/problems/who-can-see-this-salesforce-record/?utm_source=linkedin&utm_medium=social&utm_campaign=visibility

*Author: Sergio González Hidalgo. Free, read-only extension; no backend, no account and no telemetry. No review incentives.*

---

## Variantes UTM para el resto de canales

Cambia solo `utm_source` y `utm_medium`; conserva `utm_campaign=visibility`.

| Canal | `utm_source` | `utm_medium` |
| --- | --- | --- |
| LinkedIn | `linkedin` | `social` |
| Trailblazer Community | `trailblazer` | `community` |
| Reddit | `reddit` | `social` |
| X | `x` | `social` |
| Salesforce Stack Exchange | `stackexchange` | `answer` |
