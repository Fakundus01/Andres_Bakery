# orchestration.md · Orquestación con roles: quién hace qué, y cómo vuelve

**Versión:** 0.39 · 2026-11-21 · **Para agentes:** leer solo si R31 está activa (la herramienta tiene subagentes, o la feature necesita más de una tarjeta). Cada subagente lee **solo su fila** de §2 + su tarjeta. **Para humanos:** cómo se reparte el trabajo entre agentes sin que se autoaprueben ni se pisen.

> Se apoya en [`harness.md`](harness.md) (evidencia, tarjetas, memoria en disco). Nace de Relay (chat-commerce-ai). Escenarios S28–S31, S40, S42, S44, S50.
> Los roles de [`teams.md`](teams.md) son de **personas**; los de acá son de **agentes**. Conviven: el `leader` dirige cada OK humano al rol de persona que corresponde (R21).

---

## 1 · Activación (R31)

**AUTO:** se activa cuando la herramienta puede lanzar subagentes, o cuando una feature se parte en más de una tarjeta. Se apaga con `R31=OFF` y en modo NOVATO. Sin R31, el trabajo es de un solo agente y R16 se cumple con un reviewer en sesión nueva ([`harness.md`](harness.md) §4).

**El leader es siempre la sesión principal:** los subagentes no pueden lanzar otros subagentes. Por eso el que despacha nunca es un subagente.

---

## 2 · El catálogo es por ENTREGABLE, nunca por técnica

**La regla de formación del catálogo, antes de la tabla.** Un rol se define por **el archivo que
deja**, no por la herramienta que usa ni por el estilo que prefiere. El motivo es de incentivos: una
unidad cuya identidad es una técnica **sólo puede votar «más de esa técnica»**. Un «implementer de
clases» va a encontrar que todo pide una clase más; un «implementer de tests» va a encontrar que
falta un test, nunca que falta un requisito. La técnica no tiene cómo decir «acá yo no hago falta»,
y un rol que no puede abstenerse no es un rol: es un sesgo con nombre.

Por eso **«Clases/POO» no es un rol: es criterio de review.** El POO ya es R05 y obliga a *todos* los
implementers, sea cual sea su entregable; lo que corresponde es que el `reviewer` lo chequee contra
la tarjeta, junto con los checkpoints. Lo mismo vale para cualquier otra técnica que alguien quiera
ascender a rol (TDD es R29, el tamaño de archivo es R05, el escapado de argumentos es el invariante
del arnés de S32): **si ya es regla, revisarla; si no es regla, discutirla en `scenarios.md`.**

La columna que manda en la tabla es **Entregable**: es la identidad del rol. Si dos roles propuestos
escriben el mismo archivo, es un solo rol.

| Rol | Hace | No hace | **Entregable (su identidad)** | Tier ([`models.md`](models.md)) |
|---|---|---|---|---|
| `leader` | Descompone la feature en tarjetas, elige modelo y esfuerzo, despacha, verifica que lo que vuelve tenga archivo, decide cuándo escalar al humano. **Único escritor de `sdd/`** (spec, status, tarjetas) | Editar código de producto ni tests. Aceptar resultados que vengan en el chat sin archivo. Cambiar requisitos sin OK humano | `sdd/**`, `current.md` | ALTO |
| `implementer` | Implementa **una** tarjeta con TDD (R29), se autoverifica con `verify.py --changed`, escribe y commitea el handback | Autoaprobarse. Salir de su zona de archivos. Tocar `sdd/`. Improvisar un workaround ante un error inesperado (→ `blocked`) | código + tests de su zona, `handback_<ID>.md` | MEDIO |
| `reviewer` | Aprueba o rechaza contra la tarjeta, el diseño y los checkpoints C1–C5. **Re-ejecuta** la verificación, aplica mutantes en el punto de uso (S46) y busca casos borde. Mira el diff real, no lo que dice el handback. Chequea R05 (clases, ≤300/400 líneas) como criterio, no como rol aparte | Editar código ni tests. Aprobar con algo en rojo, skipeado o debilitado | `review_<ID>.md` | ALTO (**nunca menor que el del implementer**) |
| [`security-reviewer`](agents/security-reviewer.md) | Aplica [`seguridad.md`](seguridad.md) contra la tarjeta: los niveles N0–N6 que `security.md` tiene activos, y que cada control declarado tenga su test (R27, R29) | Editar código ni tests. Aprobar un control sin su test | `security_review_<ID>.md` | ALTO |
| [`pentester`](agents/pentester.md) | Ataca lo que `reviewer` y `security-reviewer` ya aprobaron, con los mismos casos que un atacante real (inyección, auth cruzada, path traversal, prompt injection…) | Editar código ni tests. Atacar producción real o datos de usuarios reales | `pentest_<ID>.md` | ALTO |
| [`analytic`](agents/analytic.md) | Investiga antes de implementar: lee código, datos o logs, diagnostica, responde una pregunta acotada | Implementar. Escribir en producción (solo `prod_readonly_query`) | `explore_<tema>.md` | ECONÓMICO / MEDIO |
| `infra-implementer` | CI/CD, deploy, migraciones, servicios externos. Sigue el playbook o runbook. **Separa lectura de escritura**: prepara y verifica, pero la escritura en prod la ejecuta el humano o lleva su OK explícito (R32) | Escribir en producción o mergear a `prod_branch` sin OK humano. Mergear sin review | IaC, workflows, migraciones, `handback_<ID>.md` | MEDIO |
| [`looper`](agents/looper.md) | Corre el loop cerrado: lanza la verificación o el E2E, lee el resultado, re-despacha al implementer con la falla, hasta verde o hasta el límite (§6) | Cambiar la aceptación, los tests o el check para que pase | `current.md` (bitácora del loop) | ECONÓMICO |
| `prompter` | Mejora tarjetas, prompts de rol y el arnés a partir de las fallas ([`harness.md`](harness.md) §8) | Cambiar requisitos ni decisiones | `harness_fixes.md`, `agents/`, checks | ALTO |
| `armador` | Convierte un pedido crudo (una idea, un audio, material del cliente) en la hoja de requerimientos, con cada línea marcada `dicho` / `supuesto` / `hueco`, y en hasta 7 preguntas ordenadas por lo caro de revertir. Corre **una vez por proyecto u oleada**, fuera de las tarjetas y del tope de 3 | Escribir `spec.md`, diseñar, elegir stack, estimar, firmar el alcance (lo firma el `player`, R34). Hablar con el cliente | `sdd/HR.md` + `preguntas.md` | ALTO |
| `revisor-hoja` | Deriva a ciegas «qué pidió esta persona» **antes** de abrir la hoja y la compara; clasifica cada diferencia en `agregado`, `faltante`, `lectura distinta` o `no observable`. Un cuerpo aparte del armador, con solo dos archivos de entrada (prompts de rol: `sdd/prompts/roles/armador.md` y `revisor-hoja.md`) | Editar la hoja, agregar requisitos, firmar, leer el razonamiento del armador | `revision_hoja.md` | **>= tier del armador** |
| `planificador` | Antes de construir, escribe el plan con tarjetas, decisiones que necesitan al player y riesgos, a partir de la fila de la tarjeta y los planes hermanos. Ya se hacía (`plan-<ID>.md`); acá solo se declara | Implementar, tocar código ni `spec.md`, cambiar el alcance firmado | `plan-<ID>.md` | ALTO |
| `revisor-entrega` | Juzga **lo entregado contra lo que el cliente pidió**: deriva a ciegas qué tendría que poder hacer la persona por cada línea `dicho` del HR **antes** de mirar pruebas, re-ejecuta el entregable en el hash dado y clasifica cada línea en `entregado`, `parcial`, `distinto`, `no entregado` o `no observable`. **Una vez por entrega u oleada**, con todo integrado, fuera del tope de 3. Solo cuatro entradas (HR firmado, salida de `entrega.py matriz`, hash, comando que levanta el entregable; prompt de rol `sdd/prompts/roles/revisor-entrega.md`) | Leer spec, reviews o handbacks, proponer alcance, opinar del código, firmar (firma el `player`, R36 e) | `sdd/progress/entrega_<N>.md` | **ALTO**, sesión nueva |

**Los tres roles de H1** (`armador`, `revisor-hoja`, `planificador`) salen de `sdd/metodo/plan-H1-roles.md` y de la prueba real H1-d (`sdd/metodo/piloto-H1/`). El `manager` **no es un agente**: es el `player` leyendo proyecciones (`/panorama`, `cierre.py`); un manager agente sería el «reviewer global por arriba» de abajo.

**Por qué no hay `spec-keeper`:** en Relay era un rol aparte, único escritor de la spec. Acá lo absorbe el `leader`, que ya es el único escritor de `sdd/` (coherente con R09). Lo que se conserva es la distinción de §5.

**Por qué no hay «reviewer global por arriba»:** el valor de R16 es la **re-ejecución**. Un rol que
mira desde arriba sin re-ejecutar produce una opinión firmada por un nombre que suena senior, y eso
es lavado de aprobación: la *apariencia* de R16 sin R16. Lo que sí tiene sentido a nivel proyecto es
un **auditor de cierre mecánico** (tier ECONÓMICO, [`models.md`](models.md) §4), que no opina: hace
preguntas medibles sobre el tablero de hallazgos y la camada. **Declarado, sin implementar.**

**`security-reviewer` y `pentester` corren siempre que R27 activó algún nivel más allá de N0** (hay login, datos personales, plata, IA, archivos o API pública en la tarjeta): la gravedad no la decide quién despacha, la decide la clasificación de `security.md`. Sin R31 (un solo agente), el mismo `reviewer` hace las tres pasadas — funcionalidad, controles de `seguridad.md` y el intento de romperlos — en la misma sesión.

Prompts de rol agnósticos en `agents/<rol>.md`. En Claude Code se copian a `.claude/agents/`; en otras herramientas se pegan como primer mensaje de la sesión de ese rol.

### 2.1 · Dos roles declarados, todavía sin implementar

Se declaran acá para que nadie los improvise con otro nombre. **Ninguno de los dos tiene hoy prompt
de rol en `agents/` ni despacho en §3:** mientras no lo tengan, su trabajo lo hace el humano.

| Rol | Hace | No hace | Entregable | Estado |
|---|---|---|---|---|
| `overlord` | **Árbitro.** Entra sólo cuando **dos veredictos se contradicen** sobre el mismo hecho. No revisa de nuevo: **resuelve**. Gana el veredicto con **evidencia reproducible**; si los dos la tienen, entonces **midieron cosas distintas** y su trabajo es decir qué pregunta contestó cada uno | Revisar la tarjeta de cero. Opinar sin que haya contradicción. Editar código, tests ni `sdd/` | `arbitraje_<ID>.md` | **declarado, sin implementar** |
| `player` | **El humano, afuera del juego.** Aprueba, edita o frena (R01, R08). Es el único que puede cambiar requisitos y el único que decide retirarse de un proyecto | Implementar ni revisar en nombre de un rol de agente | el OK, el STOP y la edición de `sdd/` que pide | **declarado, sin implementar** (existe de hecho) |

**La interfaz del `player` con la partida es el HANDBACK.** No el chat, no el diff: el bloque de
cierre de ciclo del LOOP. Todo lo que el humano necesita para decidir va ahí o no llega.

**La regla sin la cual el `overlord` se vuelve un tercer reviewer** es la de arriba, y hace falta
porque el caso real no es «uno se equivocó»: dos reviewers midieron **32,4 %** y **2,5 %** sobre lo
mismo, el segundo aislando variables, y **ninguno mintió** (medido el 2026-10-27). Un tercer reviewer
habría producido un tercer número; el árbitro produce la pregunta.

### 2.2 · Un reviewer por TARJETA, no por implementer

R16 pide **independencia, no cantidad**. Dos reviewers sobre la misma tarjeta no duplican la
independencia: duplican el costo y abren la contradicción que después hay que arbitrar (§2.1). Lo que
no se negocia es que haya **uno** por tarjeta, aunque la tarjeta sea trivial — lo trivial es
justamente donde no se mira (§3).

**Y la independencia es del cuerpo, no del rol.** No se es independiente cambiándose el sombrero
adentro del mismo contexto: el que implementó ya tiene en su ventana las razones por las que creyó
que estaba bien, y esas razones no se olvidan porque arriba diga `reviewer`. De ahí sale, y no de
una preferencia de herramienta, que R16 acepte **subagente, sesión nueva o humano**: los tres son
**cuerpos distintos**, con contexto propio. Un «ahora me reviso» en la misma sesión no es ninguno
de los tres.

### 2.3 · El implementer tiene menor AUTORIDAD, no menor información

El implementer no decide: no cambia la aceptación, no sale de su zona, no se aprueba. Eso es
autoridad. Pero **leer menos no es parte del diseño**: es el que tiene el código adelante, y
recortarle contexto para ahorrar produce exactamente la falla de S42 — ante un obstáculo que no
entiende, **improvisa en vez de devolver `blocked`**. Lo que R11 recorta es el **paquete** (nadie lee
el SDD entero), no la tarjeta ni el código que la tarjeta toca. Si el implementer necesita un dato
para no adivinar, el dato va en la tarjeta.

---

## 3 · Flujo

```
Humano ──pedido──▶ leader (sesión principal)
                    │ lee status + tarjetas + current.md + la sección de la spec que toque
                    │ escribe sdd/cards/<ID>.md (aceptación + zona + modelo + verificación)
                    ├──▶ analytic ×1–3 (opcional) ──▶ explore_<tema>.md
                    ├──▶ implementer              ──▶ handback_<ID>.md      (done/blocked -> ruta)
                    ├──▶ looper (si hay E2E)      ──▶ verde, o re-despacho al implementer
                    ├──▶ reviewer                 ──▶ review_<ID>.md  ── CHANGES_REQUESTED ─┐
                    │        └───────────────── vuelve al implementer con la ruta ◀────────┘
                    ├──▶ security-reviewer (si R27 activó N1+) ──▶ security_review_<ID>.md ── CHANGES_REQUESTED ─┐
                    │        └──────────────────────────── vuelve al implementer con la ruta ◀──────────────────┘
                    ├──▶ pentester (si R27 activó N1+)         ──▶ pentest_<ID>.md         ── CHANGES_REQUESTED ─┐
                    │        └──────────────────────────── vuelve al implementer con la ruta ◀──────────────────┘
                    └── APPROVED (las tres) → leader cierra la tarjeta, actualiza status y current.md
                                              → HANDBACK → player: OK (R01) → commit / merge

  [declarado, sin implementar] dos veredictos que se contradicen → overlord → arbitraje_<ID>.md
```

**Escalado por complejidad:**

| Complejidad | Despacho |
|---|---|
| Trivial (1 archivo) | 1 implementer → 1 reviewer (siempre: lo trivial es donde no se mira) |
| Media (2–5 archivos) | 1 implementer → 1 reviewer |
| Compleja o refactor | 1–3 analytic en paralelo → 1 implementer → 1 reviewer |
| Muy compleja | Partir en features y volver a aplicar la tabla |

Una tarjeta, un reviewer, en todas las filas (§2.2). Lo que escala con la complejidad es el trabajo
de **adelante** (los `analytic`), no la cantidad de verificadores.

---

## 4 · Anti teléfono descompuesto: el veredicto no se cuenta, se deja escrito

Todo subagente escribe su resultado en **un archivo** y al chat devuelve **una sola línea**:

- `done -> sdd/progress/<rama>/handback_<ID>.md`
- `blocked -> sdd/progress/<rama>/handback_<ID>.md`
- `APPROVED -> …/review_<ID>.md` · `CHANGES_REQUESTED -> …/review_<ID>.md`
- `APPROVED -> …/security_review_<ID>.md` · `CHANGES_REQUESTED -> …/security_review_<ID>.md` (`security-reviewer`)
- `APPROVED -> …/pentest_<ID>.md` · `CHANGES_REQUESTED -> …/pentest_<ID>.md` (`pentester`)
- `retry -> …/current.md` (solo el looper: falla con firma, re-despachar al implementer)

Nunca el diff ni la salida de tests en el chat. Plantillas: tarjeta [`prompts/task-card.md`](prompts/task-card.md), handback [`prompts/handback.md`](prompts/handback.md). Cada paso de mano lee el archivo original, no un resumen de un resumen. Instrucción tipo para despachar:

> Implementá la tarjeta `sdd/cards/H-1.md`. Aplicá [`agents/implementer.md`](agents/implementer.md). Escribí el handback en `sdd/progress/<rama>/handback_H-1.md`. Respondé solo `done -> <ruta>` o `blocked -> <ruta>`.

**Por qué es un invariante y no una preferencia de formato.** Cada vez que un hecho se parafrasea se
degrada, y el que parafrasea no puede notarlo: lo que le queda es la versión parafraseada. Dos casos
medidos en este repo, los dos de **registro**, ninguno de código:

1. **Una cita heredada sin abrir el archivo entró falsa a un ADR.** `review_P01c.md` N1: al llevar un
   hallazgo a ADR-002, la tanda le agregó al lado la cita «509 vs 745», que es la contradicción de
   **P14** y no la del token. El dato era nuevo, y era falso.
2. **Tres hallazgos ALTA de la review de P25/P22 son de registro, no de código**
   (`review_P25_P22.md`, encabezado): números y una conclusión ya escritos en `sdd/status.md` —uno
   de ellos en `status.md:75`— que **una re-ejecución contradice**. El código de las dos tarjetas se
   re-ejecutó entero y no tenía un bug.

Corolario operativo: **un hallazgo existe cuando tiene archivo y `archivo:línea`.** Lo que vuelve en
el chat es el puntero, y el puntero no es el hallazgo.

---

## 5 · El leader no mueve el arco

El `leader` escribe `sdd/`, pero distingue tres tipos de cambio:

| Tipo | Ejemplo | Quién decide |
|---|---|---|
| **Estado** | la tarjeta H-8 pasa a `done` | leader, solo con `review_<ID>.md` en `APPROVED` |
| **Hecho descubierto** | «el builder canónico está en `orchestration/`» | leader, automático (queda en el diff de `sdd/`) |
| **Requisito o decisión** | alcance, criterios de aceptación, una decisión de `decisions.md` | **solo el `player`**: el leader emite un bloque `DRIFT` (R25) y espera |

Así nadie cambia la spec para que coincida con lo que construyó.

---

## 6 · El corte del ida y vuelta implementer ↔ reviewer

- **Máximo 3 vueltas por tarjeta.** A la tercera falla, el looper frena y el leader decide: subir un escalón de modelo, partir la tarjeta, o escalar.
- **Escala al humano de inmediato si:**
  - la **misma falla** (misma firma de error) aparece 2 veces seguidas — coherente con R24;
  - el arreglo exige **salir de la zona** de archivos de la tarjeta;
  - el arreglo exige **cambiar la aceptación** → bloque `DRIFT` (R25);
  - la falla está en el arnés y no en el producto → `prompter`.
- Cada iteración queda en la bitácora de `current.md`: qué falló (cola literal), qué se re-despachó.

**El motivo real del corte no es el costo.** Sin corte pasan dos cosas, y la segunda es la peor: o
giran para siempre, o **se ponen de acuerdo**. Vuelta a vuelta el reviewer va heredando el marco del
implementer —sus nombres, su recorte del problema, su idea de qué es «lo importante»— y lo que
empezó como verificación termina como coautoría. El `APPROVED` de la vuelta ocho no mide el código:
mide cuánto se parecen los dos.

**Y el corte tiene que ser medido, no por sensación.** Dato de casa: **P01 necesitó tres vueltas**
(`review_P01.md` 913 líneas, `review_P01b.md` 933, `review_P01c.md` 630) y **la tercera levantó siete
hallazgos nuevos** (N1–N7), cuatro de ellos por barrido incompleto de la vuelta anterior y uno —N1—
un dato nuevo y falso. Tres vueltas no es un número generoso: es el que hizo falta. Por eso el corte
es **3 y escalar**, no «hasta que quede lindo».

---

## 7 · El techo del paralelismo: contexto, tokens y una sola mano

**El techo no son los tipos de unidad.** Agregar un rol nuevo no agrega capacidad; agrega una cola
más contra los tres límites que de verdad aprietan:

1. **El contexto** de cada cuerpo (y se degrada antes de llenarse).
2. **Los tokens**, que son presupuesto real ([`models.md`](models.md) §3).
3. **Que la hoja la escribe una sola mano** (R31: el `leader` es el único escritor de `sdd/`). Dos
   manos escribiendo la hoja son dos verdades, y ninguna sabe que la otra existe.

De ahí la regla de orden: **antes de sumar roles, practicar los dos límites que ya están escritos.**

- **Una tarjeta por agente, un worktree por feature** (`git worktree add ../<repo>-<ID> -b <rama>`), y **zona de archivos explícita** en la tarjeta (`Podés tocar` / `No toques`). Lo que haga falta fuera de la zona se anota en el handback y no se toca.
- **Tope de 3 en paralelo.** Más de 3 workers rara vez rinde para una persona que revisa.
- **Workers descartables:** la especialización no vive en un chat que se degrada, vive en el repo (prompts de rol, zonas). Una tarea = un worker nuevo con contexto limpio.
- **¿Subagente o sesión aparte?** Subagente para tareas de minutos (el ida y vuelta es automático). Sesión aparte, en su worktree, para tareas de horas o que querés seguir en vivo. Las dos usan la **misma tarjeta y el mismo handback**.

**Están escritos desde la 0.30 y hoy no se cumplen.** Medido en `review_P25_P22.md` H-5: el brief
decía «el árbol está limpio», y lo estaba **al empezar**; a los ~15 minutos `git status --porcelain`
devolvía tres archivos modificados y un handback sin versionar, con mtimes del 2026-10-26, porque
**otra sesión estaba escribiendo P28 encima a mitad del review**. El reviewer no los tocó (hay
memoria de la casa para eso: un cambio raro sin commitear puede ser la ronda de otra sesión, no
basura) y tuvo que gastar una sección en demostrar que no le contaminaron las mediciones. Esa sección
es el costo exacto de no tener zonas practicadas: **trabajo de verificación quemado en descartar
interferencia en vez de en el producto.**

---

## 8 · Infra y ramas

- **Modelo de ramas recomendado** cuando hay producción real: `main` = producción, `dev` = integración. Las ramas salen de `dev`; `dev → main` es el deploy y lo aprueba el humano. Se declara en `harness.config.json` (`base_branch`, `prod_branch`). En un proyecto chico sin producción, `main` sola alcanza.
- **Permisos aparte.** El `infra-implementer` corre con permisos de solo lectura sobre producción. Los clasificadores de permisos de las herramientas bloquean, con razón, merges sin review y escrituras en prod: el diseño cuenta con eso en vez de pelearlo. Review antes del merge; la escritura en prod la ejecuta el humano.
- **Antes de desplegar** (R32): `prod_readonly_query` para ver a quién afecta el cambio en los datos reales, y [`playbooks/go-live.md`](playbooks/go-live.md) para capacidad (memoria, conexiones, tier de la base) cuando se reactivan jobs o sube la carga.

---

## 9 · Modelo y esfuerzo por tarjeta

El leader los elige por tarjeta y los escribe en ella, con la tabla de [`models.md`](models.md) §4. Tres reglas fijas:

1. **El ahorro va en los implementers**, no en quien decide ni en quien verifica.
2. **El reviewer nunca baja del tier del implementer** (§2 y [`models.md`](models.md) §4). Un reviewer barato aprueba, y aprobar es lo único que no queremos comprar.
3. **Pagos, auth, multi-tenancy y migraciones** van como mínimo en tier MEDIO con esfuerzo alto, aunque el cambio parezca chico.

**El tier ECONÓMICO es para tarjetas mecánicas** (renombrar, traducir una lista, un dato de config sin incertidumbre): si la tarjeta puede chocar con un obstáculo de diseño (una ruta fija, un check que no cierra), va en MEDIO y dice explícito qué no hacer (copiar archivos, tocar tarjetas). Un implementer barato ante un obstáculo improvisa en vez de devolver `blocked` (S42).

---

## 10 · Grafo de tarjetas

Las tarjetas de una feature no son una lista: son un grafo. Cada tarjeta declara en su frontmatter de qué otras depende (`depende_de: [H-1, H-2]`, vacío si ninguna). Con eso el leader:

- **Despacha por niveles:** está lista la tarjeta `pending` con todas sus dependencias en `done`. Las listas del mismo nivel van en paralelo (tope de §7) si sus zonas de archivos no se pisan, **cada una en su rama y su worktree**: el arnés admite una sola tarjeta `in_progress` por rama. El leader mergea cada una a la rama de la feature después de su `APPROVED`.
- **Propaga el bloqueo:** si una tarjeta queda `blocked`, las que dependen de ella no se despachan; las de otras ramas del grafo siguen.
- **Lo dibuja** en `current.md`, en mermaid, cuando hay más de tres tarjetas:

```mermaid
graph LR
  H-1[H-1 esquema] --> H-2[H-2 API]
  H-1 --> H-3[H-3 migración]
  H-2 --> H-4[H-4 UI]
```

- **Sin ciclos:** una dependencia circular es una tarjeta mal partida; se re-parte antes de despachar. El arnés lo revisa junto con que cada `depende_de` exista ([`harness.md`](harness.md) §7).

Un loop con contrato (R33, [`loops.md`](loops.md) §4) recorre este mismo grafo.

---

## Historial

| Versión | Fecha | Cambio |
|---|---|---|
| 0.39 | 2026-11-21 | H10-h (P284): fila `revisor-entrega` en §2 (`entrega_<N>.md`, a ciegas, ALTO); es el único rol que suma H10. H1-e (P276): tres filas en §2: `armador` (`HR.md` + `preguntas.md`), `revisor-hoja` (`revision_hoja.md`, a ciegas) y `planificador` (`plan-<ID>.md`, que ya existía de hecho). `manager` queda declarado «no es un agente». Sin más roles. |
| 0.38 | 2026-10-27 | S50 (contar el ciclo en voz alta destapó trece huecos). §2 reescrita: **el catálogo es por entregable, nunca por técnica** —una unidad cuya identidad es una técnica sólo puede votar «más de esa técnica»—, «Clases/POO» pasa a criterio de review (ya es R05), y por qué no hay reviewer global por arriba (auditor de cierre mecánico en su lugar). §2.1: `overlord` (árbitro: resuelve contradicciones, gana la evidencia reproducible; si los dos la tienen, midieron cosas distintas) y `player` (el humano, su interfaz es el HANDBACK), **declarados sin implementar**. §2.2: un reviewer **por tarjeta**, y la independencia es **del cuerpo**, no del rol (por eso R30 acepta subagente, sesión nueva o humano). §2.3: el implementer tiene menor **autoridad**, no menor información (S42). §4: el veredicto no se cuenta, se deja escrito, con los dos casos de registro medidos (`review_P01c.md` N1, `review_P25_P22.md`). §6: el motivo real del corte —sin corte **se ponen de acuerdo**— y las tres vueltas de P01 con siete hallazgos nuevos en la tercera. §7: el techo es contexto + tokens + una sola mano, y zonas y tope de 3 **practicados**, con el árbol sucio a los 15 minutos de `review_P25_P22.md` H-5. §9: tercera regla fija, el reviewer nunca baja del tier del implementer. |
| 0.37 | 2026-10-11 | S44: nadie atacaba lo que `reviewer` ya aprobaba. Dos roles nuevos en §2 (nueve en total): `security-reviewer` (aplica `seguridad.md` contra la tarjeta, controles con su test) y `pentester` (ataca lo que ambos reviewers ya aprobaron, con los casos de un atacante real). Corren siempre que R27 activó N1+; sin R31, el mismo `reviewer` hace las tres pasadas. §3 y §4 con el gate extra antes del OK humano. |
| 0.36 | 2026-10-06 | §9: ECONÓMICO solo para tarjetas mecánicas (S42, del loop `dev-de-10`). |
| 0.35 | 2026-10-06 | §10 Grafo de tarjetas (S40): `depende_de` en la tarjeta, despacho por niveles, bloqueo que se propaga, mermaid en `current.md`, sin ciclos. |
| 0.30 | 2026-10-02 | Primera versión, destilada de Relay: siete roles (`leader`, `implementer`, `reviewer`, `analytic`, `infra-implementer`, `looper`, `prompter`), con el `spec-keeper` absorbido por el leader; flujo con escalado por complejidad, respuestas de una línea, límites del looper, worktrees y zonas, ramas `dev`/`main` y permisos aparte para infra. |
