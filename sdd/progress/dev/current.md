# current.md · rama `dev`

**Última actualización:** 2026-10-27 · **Último commit:** `6fe90d3` · **Versión commiteada:** 0.17.5
· **Árbol:** limpio, nada en vuelo

> **Este archivo estaba cinco commits atrás** y es el que R30 manda leer para retomar tras un corte.
> Decía 0.17.1 / `7271583` con T24 «esperando reviewer», y desde entonces pasaron: el reviewer de
> T24 (`d9fd66b`), D29/D30 (`02a1872`), su review (`6f549a4`), D24/D36 (`5fd3816`), B9 (`2fd3658`) y
> el review de D24/D36 (`fc6b25c`). **Es la tercera vez que este archivo miente justo cuando más se
> lo necesita**, y las tres por el mismo motivo: se escribe antes de commitear, o no se escribe. La
> regla que ya está escrita dos veces acá abajo es la correcta — **se actualiza DESPUÉS del
> commit** —; lo que faltaba era cumplirla.

## Dónde está todo, hoy

| | Estado |
|---|---|
| Último commit | `6fe90d3` · el cierre de los seis pedidos del review de D24/D36 |
| Versión en el changelog | **0.17.5** commiteada |
| Tarjetas cerradas y revisadas | T24, D29/D30, D24/D36, B9 — las cuatro con su `handback_` y su `review_` |
| Lo que falta de R30 | **el cierre de 0.17.5 no lo verificó nadie independiente**: lo escribió quien lo implementó |
| Lo que espera OK | nada: el OK de 0.17.5 y el de T21/T22 se dieron el 2026-10-27 |
| Próxima de la cola | **T21-F62 · El descuento vive en la etiqueta** — toca plata (N2), migración `0010`, y por R27 pide security-reviewer además del funcional |

## Lo último cerrado: el cierre del review de D24/D36 (0.17.5, `6fe90d3`)

El review (`review_D24_D36.md`) dio **`CHANGES_REQUESTED` con seis pedidos** y fue explícito en que
**de producción no pedía nada**. Los seis están cerrados y commiteados en `6fe90d3`. El detalle
completo, con la salida literal de cada medición, está en
[`handback_review_D24_D36.md`](handback_review_D24_D36.md); el resumen:

**Lo único que cambió de código es una línea de test, y era un agujero de verdad (A2).** El guard
del barrido de fuentes de la marca pedía 30 archivos y nombraba sólo `index.html`. Pero `src` tiene
**67 `.ts` y 79 `.tsx`**: los `.ts` solos pasaban el piso, así que **una letra en el glob de `.tsx`
sacaba `SiteHeader.tsx` y `SiteFooter.tsx` del barrido en silencio** y los dos mutantes que el
registro presentaba como la noticia buena de la tanda dejaban de morir sin que nada se pusiera rojo.
Medido acá: guard viejo + glob roto = **267/267 en verde, `EXIT=0`**.

Ahora nombra un archivo concreto **por cada uno de los tres globs**, como el barrido del back ya
hacía con `config.py`, y **los tres se rompieron de a uno y se vieron caer** (R29), cada uno en su
propio assert: `.ts` → `marca.test.ts:85`, `.tsx` → `:86`, `.html` → `:88`.

> **Y el rojo encontró algo que el review no tenía.** El primer assert que se escribió fue
> `barre("lib/marca.ts")` y **se cayó con el glob sano**: Vite normaliza las claves de
> `import.meta.glob` al camino más corto —`./marca.ts` para un vecino, `../layout/SiteHeader.tsx`
> para los de arriba— y la normalización del barrido sacaba `../` pero **no** `./`. Corregido en el
> momento. Es la mejor defensa de R29 que dio esta casa: **el guard nuevo encontró un error en su
> primera línea de uso, en el único momento en que se lo rompió a propósito.**

**La contradicción de `pip-audit`, resuelta corriéndolo** — estaba en tres lugares con tres estados
distintos («0 avisos», «sigue pendiente», «sin auditar») y **tenía razón la más pesimista**:
`pip-audit` da **2 avisos** (`certifi 2026.1.4`, PYSEC-2026-4320, un bundle de CA con una raíz cuyas
intermedias tienen la clave comprometida) y `npm audit` da **17** (13 altos). El «0 avisos» **era
cierto el día que se midió** y la fila **no llevaba fecha**: envejeció sin avisar. **Auditar quedó
hecho; actualizar es R19 y pide OK.**

**Cinco frases del registro corregidas** con el número re-medido: A1 (lo que el barrido cierra de
verdad es *una* clase, y N3/N4/N5 pasan en verde), M1 (**19** archivos con U+2019, no 17), M2 (**26**
con `uppercase`, no 20), M3 (`PageView` **no agrega filas**, incrementa un contador — corregido
también retroactivamente en 0.17.3) y B1/B2/B3 (el hash del bundle es `index-DFE5XA2U.js`,
`carrito.ts` no está en el diff, `ANDBAKERY` tiene 9 caracteres).

**Dos deudas que ya estaban cerradas y el registro daba por abiertas:** **D39** (medido sin abrir el
`.env`: `PICKUP_ADDRESS` no está, así que queda una sola grafía del barrio) y **D10** (auditar, que
lo cerró lo de arriba). Y la cola de `status.md` **todavía listaba D24 como pendiente**, resuelta y
tachada desde el 2026-10-25.

### Gates, con el exit medido sin tubería

| Comando | Resultado |
|---|---|
| Back (unittest, desde la raíz) | `Ran 376 tests` · `OK` · **`EXIT_BACK=0`** |
| Front (Vitest) | `Test Files 22 passed (22)` · `Tests 267 passed (267)` · **`EXIT_FRONT=0`** |
| Lint (eslint + los dos `tsc`) | sin salida · **`EXIT_LINT=0`** |
| Build | `index-DFE5XA2U.js 428,17 kB` · `index-DywBBMqZ.css 36,28 kB` · **`EXIT_BUILD=0`** |

Los tests **no se mueven de 267 a propósito**: el guard no agrega un `it`, le agrega asserts al que
ya existía. `marca.test.ts` restaurado por `sha256` después de cada una de las cuatro mutaciones
(`d7bccb8c…d8d50`). **La base de desarrollo no se tocó** —`091ef8ba…36ef6f`, igual que antes— porque
esta tanda no necesitó levantar un servidor.

## Lo que sigue abierto

- **T21-F62** es la próxima de la cola y **ya tiene el OK**. Venía con una contradicción —las
  tarjetas de T21 y T22 decían «Propuesta, sin implementar. Falta el OK» y `status.md` §4 las daba
  por «Aprobada»—, declarada como DRIFT 2 en el handback de esta tanda y **destrabada por el dueño el
  2026-10-27**: el OK existe y faltaba en las tarjetas, donde ahora está con su fecha. **Lo que el OK
  no cambia:** T21 toca plata, así que pide **migración `0010`** y **security-reviewer + pentester
  además del funcional** (R27, N2).
- **Actualizar las dependencias** (R19, con OK): 17 avisos en el front y `certifi` en el back. El de
  `certifi` es el que mira al deploy.
- **D37** sigue siendo el hueco de fondo: ningún test monta React, así que D29, D30 y D36 se pueden
  deshacer en producción sin que un test se entere. Taparlo pide `jsdom` + Testing Library, o sea
  **revisar ADR-023**, que es una decisión y no una tarea. Lo que esta tanda aportó es que **el
  barrido de fuentes no es la salida barata** que se había escrito: cubre una sola clase.
- **D31 a D35**, **D38** y los dos BAJA de D32 (el `aria-label` de la X y el reordenamiento del
  dedup).
- **El 5,3 % de la X**, medido sobre un botón vivo: **36/660 = 5,45 %** con un aviso en pantalla; el
  residual sin avisos es **0 %**. Y una precisión del review de D24/D36 que conviene no perder
  (B5): todo el registro de geometría de este repo está hecho con `elementFromPoint`, que mide **si
  el clic llega**, no **si se ve a dónde apuntar** — el cartel de abajo tapa «Ver carrito» entero
  aunque el clic pase. Un «0 %» no significa «el botón está bien».

## La regla de este archivo

**`current.md` se escribe DESPUÉS de commitear.** Mientras se escriba antes, va a decir «nada
commiteado» para siempre; y mientras no se escriba, va a apuntar a un commit viejo, que es lo que
pasó esta vez.

**Y por primera vez se cumplió:** `6fe90d3` se commiteó y recién entonces se escribieron las dos
primeras líneas de este archivo, con el hash de verdad en la mano. Sale un commit chico de más —
éste— y es el precio correcto: la alternativa es escribir un hash que todavía no existe, que es
exactamente cómo este archivo llegó a estar cinco commits atrás.

**La convención, para que nadie lea mal el encabezado:** «Último commit» nombra el commit de
*contenido*, no el que actualiza este archivo. El que lo actualiza es el siguiente y **por
definición no puede nombrarse a sí mismo** — si se intentara, haría falta otro commit para
nombrar a ése, y así para siempre. Así que este archivo va a estar siempre un commit detrás del
HEAD, y ese commit es siempre el suyo. Lo que **no** puede volver a pasar es estar cinco atrás.
