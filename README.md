# Prevaricación, malversación y denuncia falsa (parte 3 de 3) · España

> Plugin `modelos-prevaricacion-y-malversacion-espana-parte-3` · **27 formularios** · parte 3 de 3 · requiere Jurisprudenciator

## Para qué sirve

Delitos contra la Administración pública y de justicia: 27 formularios revisados el 17-11-2026, cada uno convertido en una skill que lo rellena paso a paso (malversación, prevaricación, fraude, enriquecimiento ilícito, urbanismo, falso testimonio, denuncia falsa, diputados y senadores). Parte 3 de 3: escritos de acusación, escritos de defensa, solicitudes y escritos de trámite. Requiere Jurisprudenciator conectado: sin él las skills no redactan ni verifican nada.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el escrito en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

Esta parte trae:

- **Escritos de acusación** (13)
- **Escritos de defensa** (13)
- **Solicitudes y escritos de trámite** (1)

## Las 3 partes de este plugin

«Prevaricación, malversación y denuncia falsa · España» se ha dividido en 3 plugins para que cada uno cumpla el tamaño máximo del directorio de Claude. Instala la parte que necesites o todas:

- Parte 1: [`modelos-prevaricacion-y-malversacion-espana`](https://github.com/DerechoVirtual/modelos-juridicos-penal-espana/tree/main/plugins/modelos-prevaricacion-y-malversacion-espana) · Conformidad, Recursos e impugnaciones
- Parte 2: [`modelos-prevaricacion-y-malversacion-espana-parte-2`](https://github.com/DerechoVirtual/modelos-prevaricacion-y-malversacion-espana-parte-2) · Querellas y denuncias
- **Parte 3: [`modelos-prevaricacion-y-malversacion-espana-parte-3`](https://github.com/DerechoVirtual/modelos-prevaricacion-y-malversacion-espana-parte-3)** · Escritos de acusación, Escritos de defensa, Solicitudes y escritos de trámite

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del escrito (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el escrito con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/modelos-prevaricacion-y-malversacion-espana-parte-3:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de presentarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/modelos-prevaricacion-y-malversacion-espana-parte-3
/plugin install modelos-prevaricacion-y-malversacion-espana-parte-3@modelos-prevaricacion-y-malversacion-espana-parte-3
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/modelos-prevaricacion-y-malversacion-espana-parte-3`.

## Formularios

La lista completa de esta parte, con el número y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/modelos-prevaricacion-y-malversacion-espana-parte-3:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
