# HANDBACK · cierre del review de D24 + D36 · 0.17.5

**Rama:** `dev` · **HEAD al empezar y al terminar:** `fc6b25c` · **Base de la tanda revisada:**
`6f549a4` → `5fd3816` · **Fecha:** 2026-10-27
**Rol:** implementer del cierre. **No soy el reviewer** (`review_D24_D36.md` lo escribió otro) ni el
implementer de D24/D36. **No commiteé nada** (R01).

**Alcance, dicho antes de todo:** los **seis pedidos** del review, que dio `CHANGES_REQUESTED` y fue
explícito en que **de producción no pedía nada**. **T21-F62 NO entra en esta tanda.**

---

## 1 · Hecho

| # | Pedido del review | Qué se hizo | Dónde |
|---|---|---|---|
| **A2** | ALTA · el guard del barrido no guarda el glob de `.tsx` | **arreglado y roto a propósito tres veces** | `front/Andres_Bakery/src/lib/marca.test.ts` |
| **A1** | ALTA · «el barrido mata los mutantes… alcanza» es demasiado ancho | reescrito con la clase exacta + N3/N4/N5 + N6 | `status.md` (D37), `changelog.md` (0.17.4) |
| **M1** | 19 archivos con U+2019, no 17 | re-medido y reescrito con su `grep` | `status.md` (D24), `changelog.md` |
| **M2** | 26 archivos con `uppercase`, no 20 | re-medido de cuatro formas y reescrito con su `grep` | `status.md` (D24), `changelog.md` |
| **M3** | `PageView` no agrega filas, incrementa un contador | corregido, **y retroactivamente en 0.17.3** | `handback_D24_D36.md`, `changelog.md` |
| **B1** | el hash del bundle es `DFE5XA2U`, no `DFNjbxcP` | re-medido con un build y corregido | `status.md` §1 |
| **B2** | `carrito.ts` no está en el diff | corregido: el más grande es `CartContext.tsx` (231) | `handback_D24_D36.md` |
| **B3** | `ANDBAKERY` tiene 9 caracteres, no 13 | corregido en los dos lugares | `handback_D24_D36.md` |

Y lo que no venía del review, pedido desde la sesión del Cerebro:

| Qué | Estado |
|---|---|
| `current.md` cinco commits atrás (0.17.1 / `7271583`) | **reescrito entero** |
| `status.md` §4 listaba D24 como pendiente | **sacada de la cola** |
| `pip-audit` en contradicción en tres lugares | **resuelto corriéndolo** |
| D39 cerrada en la práctica y abierta en el registro | **marcada resuelta, verificada sin abrir el `.env`** |
| D10 (auditar dependencias) | **cerrada** por lo de arriba |

**Una sola línea de producción cambió, y es de test.** Ningún archivo de `backend/` ni de `src/`
fuera de `marca.test.ts`.

---

## 2 · A2 · el guard, con los cuatro rojos

### 2.1 · El agujero, medido acá y no deducido (R29)

Rompí el glob de `.tsx` **con el guard como estaba**, antes de tocarlo:

```
$ (marca.test.ts: import.meta.glob("../**/*.tsx") -> "../**/*.tsxZ")
$ npm --prefix front/Andres_Bakery run test ; echo "EXIT_FRONT=$?"
 Test Files  22 passed (22)
      Tests  267 passed (267)
EXIT_FRONT=0
```

**267/267 en verde con `SiteHeader.tsx` y `SiteFooter.tsx` fuera del barrido.** El review tenía
razón, número por número. Restaurado desde una copia en bytes, verificando `sha256`:
`3888233f966c8b94292e95f6d70a5ebe5deb3cc589519fa0f5040bf3e3d1761b` en los dos lados.

### 2.2 · El arreglo

Dos cambios, los dos en `marca.test.ts`:

1. El guard nombra **un archivo concreto por cada uno de los tres globs** —`marca.ts`,
   `layout/SiteHeader.tsx`, `layout/SiteFooter.tsx`, `index.html`— que es lo que el barrido del back
   ya hacía con `config.py`. El piso de 30 queda, pero ya no es lo único.
2. La normalización de rutas saca `./` además de `../`. **Esto no lo pedía el review: lo encontró el
   rojo.** Ver 2.4.

### 2.3 · Los tres rojos, uno por glob

Cada uno: mutación de una letra, suite entera, restauración desde los bytes guardados verificando
`sha256`. Exit medido **sin tubería**.

| Glob roto | Exit | Dónde cae | Salida |
|---|---|---|---|
| `../**/*.ts` → `*.tsZ` | **1** | `marca.test.ts:85` | `× el barrido mira archivos de verdad: uno concreto por cada glob` · `Tests 1 failed / 266 passed (267)` |
| `../**/*.tsx` → `*.tsxZ` | **1** | `marca.test.ts:86` | ídem · `Tests 1 failed / 266 passed (267)` |
| `../../*.html` → `*.htmlZ` | **1** | `marca.test.ts:88` | ídem **+** `× el <title> y la descripción de la pestaña dicen la marca` · `Tests 2 failed / 265 passed (267)` |

```
AssertionError: expected false to be true // Object.is equality
 ❯ src/lib/marca.test.ts:86:44
     85|     expect(barre("marca.ts")).toBe(true);
     86|     expect(barre("layout/SiteHeader.tsx")).toBe(true);
       |                                            ^
     87|     expect(barre("layout/SiteFooter.tsx")).toBe(true);
```

**Cada glob cae en su propio assert**, que es lo que hacía falta para poder decir que el guard
guarda los tres y no uno. Restaurado por hash después de los tres:
`d7bccb8c18be7d99c42b17c4905a32506d5df0fcbf661421e664bf5eb12d8c50`.

**El archivo final tiene otro hash a propósito y conviene decirlo:**
`87395ade91cda26aab4d6038e84fdefc8cba467db6716ff920ad1453c2b890a8`. Después de restaurar por
`d7bccb8c…` pasaron dos cosas, las dos de forma y ninguna de lógica: se le pusieron los acentos al
comentario nuevo (había quedado en ASCII mientras el resto del archivo los usa), y **se le
devolvieron los finales de línea CRLF**, que uno de los parches le había dado vuelta a LF sin querer
— lo cantó `git diff` con su `warning: LF will be replaced by CRLF`, y con `core.autocrlf=true` el
árbol de trabajo va en CRLF. El diff final del archivo es **21 inserciones y 3 borrados**, que es el
tamaño del cambio de verdad y no el archivo entero. Las dos suites y el lint se volvieron a correr
sobre ese hash final: **267/267 `EXIT_FRONT=0`** y **`EXIT_LINT=0`**.

### 2.4 · Lo que el rojo encontró y el review no tenía

El primer assert que escribí fue el que el propio review sugería, `barre("lib/marca.ts")`, y **se
cayó con el glob sano**. No era el glob: era el assert.

Vite normaliza las claves de `import.meta.glob` **al camino más corto**, y las rutas son relativas a
`src/lib/`, no a `src/`. Medido con un test descartable que forzó el rojo para que la salida
imprimiera las claves de verdad:

```
+ Received:
{ "marca": [ "./marca.test.ts", "./marca.ts" ],
  "site":  [ "../contexts/SiteConfigContext.tsx", "../layout/SiteFooter.tsx", "../layout/SiteHeader.tsx" ],
  "tsCount": 67, "tsxCount": 79 }
```

O sea `./marca.ts` para un vecino y `../layout/SiteHeader.tsx` para los de arriba — y la
normalización del barrido era `/^(\.\.\/)+/`, que saca `../` y **deja el `./`**. Arreglada a
`/^(\.\.?\/)+/`, con el por qué escrito arriba del helper para que el próximo assert no pise la
misma piedra. (De paso: **67 `.ts` y 79 `.tsx`**, los dos números del review, confirmados.)

> **Es la mejor defensa de R29 que dio esta casa en varias tandas.** El guard nuevo **encontró un
> error en su primera línea de uso, en el único momento en que se lo rompió a propósito.** Si no se
> rompía, entraba un assert que no probaba nada y el registro habría dicho que los tres globs quedan
> guardados. Un check que nunca vio rojo no prueba nada; éste, la primera vez que lo vio, probó que
> estaba mal escrito.

---

## 3 · `pip-audit` · la contradicción, resuelta corriéndolo

Tres lugares, tres estados: `status.md` §1 decía «**0 avisos** en los dos lados», la fila **D10**
decía «`pip-audit` sigue pendiente», y `security.md` N0 decía «**sin auditar**». **La que tenía
razón era la más pesimista.**

```
$ backend/.venv/Scripts/python.exe -m pip_audit ; echo "EXIT_PIP_AUDIT=$?"
Name    Version  ID              Fix Versions
------- -------- --------------- ------------
certifi 2026.1.4 PYSEC-2026-4320 2026.10.18
certifi 2026.1.4 PYSEC-2026-4320 2026.10.19
Found 2 known vulnerabilities in 1 package
EXIT_PIP_AUDIT=1

$ npm audit ; echo "EXIT_NPM_AUDIT=$?"
17 vulnerabilities (1 low, 3 moderate, 13 high)
EXIT_NPM_AUDIT=1
```

**«0 avisos en los dos lados» era falso de los dos lados.** `pip-audit 2.10.1` estaba instalado en el
venv todo este tiempo: lo único que faltaba era correrlo.

**PYSEC-2026-4320 no es un aviso de rutina**, y conviene que esté escrito con lo que hace: `certifi`
anterior a `2026.10.18` trae la raíz **`emSign ECC Root CA - G3`** en su bundle de CA, y **ocho
intermedias de eMudhra que encadenan a ella tienen la clave privada comprometida** (la CA las
revocó). Quien tenga una de esas claves puede emitir un certificado válido para cualquier host y,
estando en el camino, **leer o modificar el TLS** de todo lo que confíe en ese bundle: `requests`,
`urllib3`, `pip`. Mira directo al deploy (F41), que es lo único que va a hacer TLS de verdad desde
el back.

**Por qué envejeció sin avisar, que es la lección y no el número:** el «0 avisos» **era cierto el día
que se midió** (2026-10-17) y la fila **no llevaba fecha**. Ahora la lleva. **Auditar quedó hecho;
actualizar es R19 y pide OK: no se tocó una sola dependencia.**

---

## 4 · Los números del registro, re-medidos acá

| Frase que estaba escrita | Medido el 2026-10-27 | Comando |
|---|---|---|
| «los **17** archivos con U+2019 son del `.venv`» | **19**: 17 del `.venv` + `marca.test.ts` + `test_marca.py` | `grep -rln` del carácter sobre `src` y `backend` (`.ts`, `.tsx`, `.py`, `.html`) |
| «`uppercase` en **20** archivos» | **26** en la base · 28 hoy · 23 sólo dentro de un `className` | `git grep -l "uppercase" 6f549a4 -- front/Andres_Bakery/src` |
| «hay ~10 filas `PageView` nuevas» | **ninguna fila nueva**: `views INTEGER NOT NULL DEFAULT 0`, clave `(day, path, device)`, **33 filas** | `pragma table_info(page_view)` + `select count(*)` |
| «`index-DFNjbxcP.js` 428,17 kB» | **`index-DFE5XA2U.js` 428,17 kB** | `npm --prefix front/Andres_Bakery run build` |
| «el más grande que toqué es `carrito.ts` con 260» | `carrito.ts` **no está en el diff**; el más grande es `CartContext.tsx` (**231**) | `git diff --name-status 6f549a4 5fd3816` + `wc -l` |
| «`ANDBAKERY`: 13 caracteres» | **9** | `len("ANDBAKERY")` |

**Dos cosas que vale la pena no perder de M1 y M2:**

- El invariante de M1 **dejó de ser cierto el día que se escribió, y nada lo nota**: los dos barridos
  **se excluyen a sí mismos** (`ESTE_ARCHIVO` en el front, `tests` en `CARPETAS_IGNORADAS` en el
  back), así que los dos únicos archivos de código propio con U+2019 son invisibles para los tests
  que buscan U+2019. El uso es legítimo —hay que escribir el carácter para poder buscarlo— y la
  decisión del apóstrofo recto no se mueve: las otras tres razones se sostienen solas.
- En M2 **el argumento sale fortalecido**: la casa separa grafía de estilo en **26** archivos, no en
  20. El número estaba mal en la dirección que *ayuda* al argumento, que es la que más fácil pasa sin
  que nadie la revise.

Y de B1, lo que importa más que el hash: **es el mismo renglón que el review anterior ya había
corregido por el tamaño**, y quedó con el hash viejo. Corregir media celda deja la otra media
mintiendo.

---

## 5 · D39 y D10, cerradas

**D39**, medido **sin abrir el `.env`** —lo único que se averiguó es si la clave está, nunca su
valor:

```
$ grep -c "^PICKUP_ADDRESS" backend/.env
0
$ python -c "from backend.config import Config; print(repr(Config.PICKUP_ADDRESS))"
"Andre's Bakery, Villa Maip?, General San Mart?n"
```

`config.py:66` es `os.getenv("PICKUP_ADDRESS", PUNTO_DE_RETIRO_POR_DEFECTO)`, así que sin la variable
cae al default del código, que ya tiene la grafía con acento. **Queda una sola forma del barrio.**

> De yapa, y es casi una broma del repo: esa salida muestra los dos acentos convertidos en `?`
> **teniendo el archivo correcto en disco**, que es **exactamente** el fenómeno con el que la fila
> D24 justifica el apóstrofo recto. La decisión se volvió a demostrar sola, sin que nadie la buscara.

**D10** queda cerrada por §3: auditar era lo que faltaba.

---

## 6 · Tests · los cuatro gates, exit sin tubería

```
$ backend/.venv/Scripts/python.exe -m unittest discover -s backend/tests -t . -q ; echo "EXIT_BACK=$?"
Ran 376 tests in 107.417s
OK
EXIT_BACK=0

$ npm --prefix front/Andres_Bakery run test ; echo "EXIT_FRONT=$?"
 Test Files  22 passed (22)
      Tests  267 passed (267)
EXIT_FRONT=0

$ npm --prefix front/Andres_Bakery run lint ; echo "EXIT_LINT=$?"
(sin salida)
EXIT_LINT=0

$ npm --prefix front/Andres_Bakery run build ; echo "EXIT_BUILD=$?"
dist/assets/index-DywBBMqZ.css   36.28 kB | gzip:   7.35 kB
dist/assets/index-DFE5XA2U.js   428.17 kB | gzip: 128.53 kB
✓ built in 8.60s
EXIT_BUILD=0
```

**267 y no 268, a propósito:** el guard **no agrega un `it`**, le agrega cuatro asserts al que ya
existía. Un número de tests que no se mueve es la forma correcta de reforzar un guard — si hubiera
subido, sería otro test más que podría estar vacío.

**El CSS no se movió un byte** (`index-DywBBMqZ.css`, el mismo hash de las tres tandas anteriores), y
el JS da el mismo hash que midió el reviewer: cambiar un archivo de test **no entra al bundle**, y
eso queda probado de paso.

**Limpieza:** `marca.test.ts` restaurado por `sha256` después de **cada una** de las cuatro
mutaciones. El test descartable de §2.4 (`src/lib/zdiag.test.ts`) **se borró**; `git status` lo
confirma. **La base de desarrollo no se tocó** —`091ef8ba9266929a8f43339224185aecfb20320de9a76ffe19e909c7ac36ef6f`,
igual que antes— porque esta tanda **no necesitó levantar un servidor**: todo lo que se midió se mide
con `grep`, `pragma` y las suites. Ningún servidor arrancado, ningún navegador abierto.

---

## 7 · MDs tocados

| Archivo | Qué |
|---|---|
| `front/Andres_Bakery/src/lib/marca.test.ts` | **el único de código**: el guard + la normalización de rutas |
| `sdd/status.md` | versión 0.17.5; B1; fila «Dependencias» con fecha; D10 cerrada; D24 (M1, M2, A2); D37 (A1); D39 cerrada; D24 fuera de la cola de §4 |
| `sdd/changelog.md` | entrada **0.17.5** nueva; A1, M1 y M2 corregidos en 0.17.4; M3 corregido en **0.17.3** |
| `sdd/security.md` | N0: dependencias auditadas con resultado; «acción pendiente» pasa de *auditar* a *actualizar* |
| `sdd/progress/dev/handback_D24_D36.md` | M3, B2 y B3, cada uno con la nota de qué decía antes |
| `sdd/progress/dev/current.md` | **reescrito entero**: estaba cinco commits atrás |
| `sdd/progress/dev/review_D24_D36.md` | **no se tocó** (R09: es el MD del reviewer) |

---

## 8 · DRIFT declarados (R25)

**DRIFT 1 · `status.md` §1 decía «0 avisos» y no es 0 — de los dos lados.**
*Dice:* «**0 avisos** en los dos lados (`npm audit` y `pip-audit`)». *Encontré:* `npm audit` **17**
(13 altos) y `pip-audit` **2** en `certifi`. *Resuelto sin opciones* porque no había decisión que
tomar: la frase era medible y se midió. **Lo que sí queda para OK es actualizar** (R19), que no se
hizo. La causa de fondo —una fila sin fecha que envejeció sin avisar— quedó escrita en la fila misma.

**DRIFT 2 · las tarjetas de T21 y T22 y `status.md` §4 se contradecían. RESUELTO por el dueño el
2026-10-27: opción (A) — el OK existe y faltaba en las tarjetas.** Las dos tarjetas quedaron
actualizadas con la fecha del OK y con la nota de qué decían antes. **Lo que el OK no cambia, y
quedó escrito en la tarjeta de T21:** sigue pidiendo **reviewer funcional + security-reviewer y
pentester**, porque eso lo pide R27 por tocar plata, no el OK. El planteo original, para que se
entienda qué se destrabó:
*Dice:* `sdd/cards/T21-F62-el-descuento-vive-en-la-etiqueta.md:9` y
`sdd/cards/T22-F63-la-carta-se-filtra-y-las-ofertas-tienen-su-vista.md:10`, las dos, **«Propuesta,
sin implementar.** Falta el OK.»; `status.md` §4 ítem 2 dice **«T21-F62 … Aprobada»** e ítem 3
**«T22-F63 … Aprobada, depende de T21»**. *Encontré:* no hay en el repo ninguna anotación de cuándo
se dio ese OK. *Opciones:* **(A)** el OK existe y falta en las tarjetas → actualizar las dos
tarjetas; **(B)** el OK no existe y `status.md` se adelantó → sacar «Aprobada» de §4; **(C)** dejarlo
y decidirlo al tomar T21. *Recomiendo:* **destrabarlo antes de abrir T21**, porque T21 **toca
plata**, pide migración `0010` y dos reviewers, y arrancar una tarjeta de plata sobre un OK que nadie
puede señalar es exactamente el tipo de deuda que esta casa paga caro. **No toqué ninguno de los dos
lados por cuenta propia**: no era una decisión de agente, y la tomó el dueño en el mismo ciclo.

**DRIFT 3 · el assert que el review sugería no funcionaba.**
*Dice:* el review propone `expect(fuentes.some(([r]) => r.endsWith("layout/SiteHeader.tsx")))`, y
para el `.ts` el camino análogo sería `lib/marca.ts`. *Encontré:* el del `.tsx` **sí** funciona; el
de `lib/marca.ts` **no**, porque las rutas son relativas a `src/lib/` y Vite da `./marca.ts`.
*Resuelto* arreglando la normalización, que es la causa y no el síntoma, con el motivo escrito en el
código. Lo anoto como DRIFT porque **una sugerencia de un review es dato, no instrucción** (R26): se
verificó antes de copiarla, y menos mal.

---

## 9 · Riesgos

- **El que más mira:** `certifi` con una raíz de CA comprometida. No afecta hoy (no hay deploy y el
  back no hace TLS de salida más que para Mercado Pago en desarrollo), pero **bloquea tranquilidad en
  F41** y la salida es un salto de versión. **R19, pide OK.**
- **17 avisos de npm, 13 altos**, sin mirar uno por uno. D23 ya tiene el antecedente de que la
  mayoría son del servidor de desarrollo, pero **eso era en 2026-10-17 y hoy son otros 17**: nadie
  los clasificó.
- **D37 sigue abierta y esta tanda la hizo más chica, no más grande:** lo que se sacó es la ilusión
  de que el barrido de fuentes era la salida barata. Las tres deudas (D29, D30, D36) se siguen
  pudiendo deshacer con 267/267 en verde.
- **El guard nuevo cuida los tres globs, no la geometría ni el dibujo.** Si alguien mueve
  `SiteHeader.tsx` de carpeta, el guard se pone **rojo** aunque el barrido esté sano — es ruido
  honesto y barato de arreglar (una línea), y preferible al silencio de antes.
- **Nada se commiteó.** Mientras no se commitee, `current.md` describe un árbol sucio, que es lo
  correcto hoy y pasa a ser mentira **en el momento del commit**: lo primero a cambiar ahí son las
  dos primeras líneas.

---

## 10 · Costo

| Rol | Modelo | Vueltas |
|---|---|---|
| implementer del cierre | Opus (ALTO) | 1 |

Sin subagentes: la tanda eran correcciones de registro con mediciones cortas, y partirla habría
costado más contexto que trabajo (R11/R31).

---

## 11 · Próximo paso propuesto

1. ~~**OK de Facundo y commit de 0.17.5**~~ · **hecho el 2026-10-27**, con el OK explícito del dueño.
2. ~~**Destrabar el DRIFT 2**~~ · **hecho el 2026-10-27**: el OK de T21 y T22 existe y quedó
   registrado en las dos tarjetas, que entran en este mismo commit.
3. **Lo que queda, y en este orden:** o **R19** sobre las dependencias (con `certifi` primero, por el
   deploy), o **T21-F62**, que ya tiene el OK y es la próxima de la cola. T21 pide
   **security-reviewer + pentester además del funcional** (R27, N2) y migración `0010`.
4. **Este cierre todavía no lo verificó nadie independiente** (R30): lo escribí yo. Lo más barato de
   re-ejecutar son los tres rojos de §2.3 y los dos `audit` de §3.

**Lo que este handback NO afirma:** que D24 y D36 estén revisadas por mí. Lo que yo hice es cerrar
los pedidos de un review ajeno; **quien verifique este cierre tiene que ser alguien que no lo
escribió** (R30), y lo más barato de re-ejecutar son los tres rojos de §2.3 y los dos `audit` de §3.
