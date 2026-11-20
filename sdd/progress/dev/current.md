# current.md · rama `dev`

**Última actualización:** 2026-11-19, cierre del loop · **Último commit de contenido:** `341cf1b` (`dev`, en Azure) · **Versión en el changelog:** 0.17.5

> **El estado lo manda Azure Boards** (org Animux, Feature #554 «Andres-Bakery - General»). Este archivo dice dónde quedó la máquina para retomar después de un corte; si contradice a Azure, gana Azure. El porqué largo vive en el Cerebro (`andres-bakery`).
>
> **La regla de este archivo:** se escribe **después** de commitear y nombra el commit de contenido, no el suyo propio.

## Dónde está todo, hoy

| | Estado |
|---|---|
| Ramas | `dev` = `341cf1b`, con la 584 y la 590 fusionadas por PR (#49 y #50). `main` = `4c440cc` «Initial commit»: **nunca recibió `dev`**, y subirlo es una decisión pendiente de Facundo |
| Remotos | `azure` (Azure Repos `andres-bakery`) tiene `dev` al día · `origin` (GitHub) va atrás en `dev` |
| Árbol | **no está limpio, a propósito**: la fila **D40** en `sdd/status.md` (de otra sesión, sin commitear) y `sdd/progress/dev/review_cierre_D24_D36.md` sin trackear |
| La landing | repo `andres-bakery-landing`, carpeta `Estudio_Trabajo/Andres_Bakery_Landing`: **fusionada en `main`** (PR #44) |
| El loop del 2026-11-19 | contrato en `sdd/loops/cierre-2026-11-19.md`; **cortó en la task 603**, la elección de diseño, que es de Facundo (R41) |

## Stories en Azure

Estados al cierre del loop. La fuente es `az boards work-item show --organization https://dev.azure.com/Animux --id <id>`.

| Story | Qué | Estado |
|---|---|---|
| 555 · 561 · 567 | skills `/variaciones` y `/scaffolding`, y los repos en Azure | Closed (por Facundo) |
| 574 · 577 | variaciones de la landing (eligió la A) y la landing implementada | Closed |
| 584 | limpieza de la estructura de la app | Closed (PR #49) |
| 590 | la historia de `sdd/progress/` al Cerebro: 9 notas «Historia de <tarjeta>» | Closed (PR #50) |
| 597 | rediseño de la app en Claude Design | **Closed**: Facundo eligió tienda A, carrito A, cuenta B, panel «la A con un poco de la B» e historia B (notas de gusto en el Cerebro) |
| **604 · 611 · 618 · 625 · 632** | **implementar el rediseño**: tienda, carrito y checkout, cuenta, panel, historia y CV | **New**, en ese orden |

### Los lienzos de la 597 (privados de Facundo)

| Pieza | Lienzo | Variaciones | Recomendada | Ojo |
|---|---|---|---|---|
| Tienda | https://claude.ai/artifact/ESvnqqexqpZ7q5eBMLBPvH | A Vidriera · B Un paso por vez · C Baldosas con íconos · D Carta de papel | A | — |
| Carrito y checkout | https://claude.ai/artifact/Mk69GYcmwMJp9YafTFnZyf | A Ticket · B Paso a paso · C Hoja | A | en A y C la entrega pasa al carrito |
| Cuenta | https://claude.ai/artifact/WrRJ2dWZYxLdFfDevkx9hX | A Familia de la app · B Una sola puerta · C Íconos primero | A | la D quedó sin publicar (rechazo del clasificador de permisos) |
| Panel de Andrea | https://claude.ai/artifact/StLBdQfrDHSgFAt6pwUNiw | A Hoy primero · B Mesa de trabajo · C Todo por imágenes | A | a la B le falta el inicio a 390; la B contradice ADR-034/035 |
| Historia y CV | https://claude.ai/artifact/JP8wkrxm317Xni8Dqp5EiN | A Continuidad de marca · B Cantidad por vista | B | **solo 2 publicadas**: la C quedó escrita y el clasificador rechazó su publicación. La task 602 está marcada como `bloqueante` |

Las notas de cada lienzo están en `.claude/variaciones-<pieza>/LEEME.md` (ignoradas por git). Ningún agente renderizó su lienzo: conviene mirarlos antes de elegir.

## Lo que sigue abierto

- **El rediseño, story por story desde la 604.** Elegir no es el OK de implementar (R41): cada una arranca con el OK de Facundo. En la del panel (625) hay que confirmar qué es «un poco de la B»; la propuesta es la barra lateral en escritorio, con la edición todavía en pop-up.
- Lo que ya estaba abierto antes, sin cambios: **T21-F62** (el descuento en la etiqueta, con OK), **D40** (cuatro huecos en login y registro), las dependencias (`npm audit` 17, `pip-audit` 2), **D37** (ningún test monta React), las tres correcciones de `review_cierre_D24_D36.md` y **subir `dev` a `main`**.
