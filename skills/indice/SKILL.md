---
name: indice
description: "Índice de los 27 formularios (parte 3 de 3) de delitos contra la administración pública y de justicia (malversación, prevaricación, fraude, enriquecimiento ilícito, urbanismo, falso testimonio, denuncia falsa, diputados y senadores). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Delitos contra la Administración pública y de justicia: índice de formularios (parte 3 de 3)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Ordenanzas municipales** (tráfico, urbanismo, tributos locales, convivencia) → `buscar_ordenanzas` → `leer_ordenanza`.
- **Inmuebles** (referencia catastral, superficie, uso) → `consultar_catastro` (y `callejero_catastro` para localizar la dirección).

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-prevaricacion-y-malversacion-espana-parte-3:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 3 de 3** de «Prevaricación, malversación y denuncia falsa · España». Aquí están: Escritos de acusación, Escritos de defensa, Solicitudes y escritos de trámite. Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-prevaricacion-y-malversacion-espana` (Conformidad, Recursos e impugnaciones); `modelos-prevaricacion-y-malversacion-espana-parte-2` (Querellas y denuncias). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Escritos de acusación (13)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 127 | Enriquecimiento ilícito: escrito de acusación | 2023 | `enriquecimiento-ilicito-escrito-acusacion-127` |
| 244 | Intrusismo profesional: escrito de acusación | 2022 | `intrusismo-profesional-escrito-acusacion-244` |
| 279 | Funcionario que deniega una prestación por discriminación: escrito de acusación | 2021 | `funcionario-deniega-prestacion-discriminacion-escrito-279` |
| 379 | Falso testimonio: escrito de acusación | 2021 | `falso-testimonio-escrito-acusacion-379` |
| 440 | Infidelidad en la custodia de documentos: calificación provisional de la acusación | 2020 | `infidelidad-custodia-documentos-calificacion-provisional-440` |
| 454 | Prevaricación urbanística de autoridad o funcionario: acusación (todas las CCAA) | 2020 | `prevaricacion-urbanistica-autoridad-funcionario-454` |
| 458 | Delito urbanístico: acusación contra el constructor (todas las CCAA) | 2020 | `delito-urbanistico-acusacion-contra-constructor-todas-458` |
| 474 | Fraude a la Administración: calificación provisional de la acusación | 2019 | `fraude-administracion-calificacion-provisional-acusacion-474` |
| 500 | Malversación: calificación provisional de la acusación | 2019 | `malversacion-calificacion-provisional-acusacion-500` |
| 839 | Prevaricación judicial: acusación | 2016 | `prevaricacion-judicial-acusacion-839` |
| 841 | Omisión del deber de impedir delitos: acusación | 2016 | `omision-deber-impedir-delitos-acusacion-841` |
| 843 | Denuncia falsa: acusación | 2016 | `denuncia-falsa-acusacion-843` |
| 844 | Encubrimiento: acusación | 2016 | `encubrimiento-acusacion-844` |

## Escritos de defensa (13)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 123 | Enriquecimiento ilícito: escrito de defensa | 2023 | `enriquecimiento-ilicito-escrito-defensa-123` |
| 241 | Intrusismo profesional: escrito de defensa | 2022 | `intrusismo-profesional-escrito-defensa-241` |
| 282 | Funcionario que deniega una prestación por discriminación: escrito de defensa | 2021 | `funcionario-deniega-prestacion-discriminacion-escrito-282` |
| 381 | Falso testimonio: escrito de defensa | 2021 | `falso-testimonio-escrito-defensa-381` |
| 441 | Infidelidad en la custodia de documentos: calificación provisional de la defensa | 2020 | `infidelidad-custodia-documentos-calificacion-provisional-441` |
| 452 | Prevaricación urbanística: defensa de la autoridad o funcionario (todas las CCAA) | 2020 | `prevaricacion-urbanistica-defensa-autoridad-funcionario-452` |
| 457 | Delito urbanístico: defensa del constructor (todas las CCAA) | 2020 | `delito-urbanistico-defensa-constructor-todas-ccaa-457` |
| 476 | Fraude a la Administración: calificación provisional de la defensa | 2019 | `fraude-administracion-calificacion-provisional-defensa-476` |
| 499 | Malversación: calificación provisional de la defensa | 2019 | `malversacion-calificacion-provisional-defensa-499` |
| 836 | Omisión del deber de impedir delitos: defensa | 2016 | `omision-deber-impedir-delitos-defensa-836` |
| 837 | Prevaricación judicial: defensa | 2016 | `prevaricacion-judicial-defensa-837` |
| 846 | Denuncia falsa: defensa | 2016 | `denuncia-falsa-defensa-846` |
| 847 | Encubrimiento: defensa | 2016 | `encubrimiento-defensa-847` |

## Solicitudes y escritos de trámite (1)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 99 | Diputado o senador: la acusación pide remitir la causa al Tribunal Supremo | 2023 | `diputado-senador-acusacion-pide-remitir-causa-tribunal-99` |
