# Handback P44 — satélites del SDD en Andres_Bakery

Rama `p44-satelites` (sin push, sin merge). Base: `dev` (9a0896e). `main` es solo el commit inicial; el SDD y el trabajo viven en `dev`. La carpeta principal tiene cambios ajenos sin commitear y no se tocó.
Fuente universal: `Cerebro/molde/` (lo que el vigilante copia al aterrizar; el núcleo es v0.48). Comparado también contra el historial git del molde.

## Por archivo
| Archivo | Era | Qué se hizo |
|---|---|---|
| `sdd/harness.md` | copia universal vieja sin contenido propio | reemplazado por la versión actual del molde (v0.39; quita R30 como regla viva, ahora R16) |
| `sdd/orchestration.md` | copia universal vieja sin contenido propio | reemplazado por el molde (v0.38) |
| `sdd/models.md` | copia universal vieja sin contenido propio | reemplazado por el molde (v0.32; R12 pasa a R22) |
| `sdd/loops.md` | copia universal vieja sin contenido propio | reemplazado por el molde (solo cambiaban 2 citas R30 a R16) |
| `sdd/scenarios.md` | copia universal vieja sin contenido propio | reemplazado por el molde (v0.25; suma S46-S49) |
| `custom.md`, `glossary.md` | propios | no se tocaron |

**Cómo se verificó que eran copias:** `diff --strip-trailing-cr` contra la versión del molde más cercana en el historial del Cerebro: toda línea que el mundo tenía y el molde no, es texto de una versión anterior del molde (versión, citas R30/R12/R06, filas de cambios viejas). Ninguna línea propia del proyecto. Cada archivo es CRLF en disco por autocrlf; en el índice es LF.

## Reglas retiradas
Comprobado en el núcleo (SDD-COMPACT): R06, R10, R12 y R30. En los cinco archivos nuevos solo quedan menciones históricas dentro de filas de changelog («Review R30 de v0.33», «R12 ajustada») y de la tabla de escenarios, no instrucciones vigentes.

## Pruebas
Cambio solo de documentación Markdown: no hay código que cubran los tests. El `harness.config.json` define unittest del backend (necesita `backend/.venv`, que el worktree no tiene) y vitest del front; no se corrieron porque nada ejecutable cambió.

## Fuera de alcance, anotado
`sdd/SDD-COMPACT.md` del mundo está en v0.47 y el molde en v0.48: ese archivo lo maneja el flujo del núcleo, no se tocó.
