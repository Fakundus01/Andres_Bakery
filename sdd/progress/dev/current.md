# current.md · rama `dev` (y `584` en vuelo)

**Última actualización:** 2026-11-19 · **Último commit de contenido:** `98b485b` (rama `584`) · **Versión en el changelog:** 0.17.5

> **El estado lo manda Azure Boards** (org Animux, Feature #554 «Andres-Bakery - General»). Este archivo dice dónde quedó la máquina para retomar después de un corte; si contradice a Azure, gana Azure. El porqué largo vive en el Cerebro (`andres-bakery`).
>
> **La regla de este archivo sigue igual:** se escribe **después** de commitear y nombra el commit de contenido, no el suyo propio.

## Dónde está todo, hoy

| | Estado |
|---|---|
| Ramas | `dev` = `95a2acf`. `584` sale de `dev` con 4 commits de limpieza más los de este archivo (`git log dev..584`). `main` = `4c440cc` «Initial commit»: **nunca recibió `dev`** (66 commits de diferencia) |
| Remotos | `origin` = GitHub (su `dev` va 4 commits atrás) · `azure` = Azure Repos `andres-bakery`, con `main` y `dev` iguales a los locales y 4 políticas sobre `main` |
| Árbol | **no está limpio, a propósito**: `sdd/status.md` tiene la fila **D40** (de otra sesión, sin commitear) y `sdd/progress/dev/review_cierre_D24_D36.md` está sin trackear (CHANGES_REQUESTED del cierre de 0.17.5, que pide tres correcciones de registro) |
| Lockfile del front | **descartado** (AB#584, V2): subía Babel 7.28 → 7.29 sin el OK de R19. Con `npm ci` el build da `index-BzzuoigN.js` **425,45 kB** · `index-DywBBMqZ.css` 36,28 kB (el CSS es el registrado; el JS no coincide con los 428,17 de `status.md` y no se investigó por qué) |
| La landing | repo aparte, `andres-bakery-landing` (carpeta `Estudio_Trabajo/Andres_Bakery_Landing`), PR #44 abierto y esperando la prueba de Facundo |

## Stories en Azure (Feature 554 y las de Cerebro hechas desde acá)

Estados al 2026-11-19. Esto **no se verifica desde git**: la fuente es `az boards work-item show --organization https://dev.azure.com/Animux --id <id>`, y si no coincide, gana Azure.

| Story | Qué | Estado |
|---|---|---|
| 555 · 561 | skills `/variaciones` y `/scaffolding` (en `~/.claude/skills/` y en `molde/skills/` del Cerebro) | **Closed** (con la cuenta de Facundo, 2026-11-19 a las 19:16 hora argentina, las tres en 31 s; no desde esta sesión) |
| 567 | repos en Azure | **Closed** (ídem) |
| 574 | variaciones de la landing: Facundo eligió la A | Closed |
| 577 | landing implementada, PR #44 | Resolved |
| **584** | **limpieza de la estructura de la app** | **Active**, rama `584` |
| 590 | la historia de `sdd/progress/` al Cerebro | New, después de la 584 |
| 597 | rediseño de la app con Claude Design: un lienzo por pieza (tienda, carrito y checkout, cuenta, panel, historia y CV) | New, después de la 590 |

## Lo que sigue abierto

- **AB#584, DRIFT (R25), ya decidido:** S2 y S3 (sacar `material-cliente/` y sus carpetas vacías) chocaban con `SDD-MASTER.md:227` y `:271`, que mandan que el material del cliente viva ahí; además `security.md`, `features.md`, `start-prompt.md` y `status.md` le dicen a Andrea que deje su historia y su foto en esa carpeta. **Facundo decidió el 2026-11-19 dejarla como está («manda el núcleo»).** La skill `scaffolding` se corrigió para no volver a proponerlo, también en el molde del Cerebro. No queda nada pendiente sobre esto.
- Lo que ya estaba abierto antes de esta sesión, sin cambios: **T21-F62** (el descuento en la etiqueta, con OK), **D40** (cuatro huecos en login y registro, P1 propuesta), las dependencias (`npm audit` 17, `pip-audit` 2), **D37** (ningún test monta React) y las tres correcciones que pide `review_cierre_D24_D36.md`.
