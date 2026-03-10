---
name: talk-stage6-revision
description: Etapa 6 — Fichas de revisión para durante y después de la charla. Tabla maestra de conceptos, cheat-sheet de preguntas y respuestas, glosario, recursos externos.
tags: [talk, pipeline, presentation, stage-6]
allowed-tools:
  - Write
  - Read
---

# Etapa 6 de la charla: Revision

Produce fichas de revisión utilizables durante y después de la charla. Navegación rápida por acto, tabla maestra de conceptos con URLs para compartir, cheat-sheet de preguntas y respuestas, y glosario.

## Cuándo usar este skill

- Después de la Etapa 5 (Script) -- necesita pitch + slides
- Antes de una charla donde se espera sesión de preguntas y respuestas
- Para crear un recurso compartible para los asistentes

## Qué hace este skill

1. **Lee todas las entradas** -- pitch + slides + concepts (+ timeline si está disponible)
2. **Extrae navegación** -- tabla de contenidos con anclas por acto
3. **Reconstruye por acto** -- conceptos clave + métricas + anécdotas + preguntas probables
4. **Construye tabla maestra** -- todos los conceptos + definiciones + URLs
5. **Construye cheat-sheet de Q&A** -- 6-10 preguntas + respuestas cortas + enlaces
6. **Construye glosario** -- términos técnicos de la charla
7. **Lista recursos externos**
8. **Ensambla y guarda**

## Entrada

- `talks/{YYYY}-{slug}-pitch.md` (requerido)
- `talks/{YYYY}-{slug}-slides.md` (requerido)
- `talks/{YYYY}-{slug}-concepts.md` (requerido)
- `talks/{YYYY}-{slug}-timeline.md` (opcional -- para precisión de métricas)

## Salida

`talks/{YYYY}-{slug}-revision-sheets.md`

## Formato de salida

```markdown
# Revision Sheets — {title}

**Date**: {date} · **Talk duration**: {n} min + {n} min Q&A
**Purpose**: Alguien hace una pregunta → encuentra la sección → comparte la URL en 5 segundos

---

## Quick navigation

| Section | Content |
|---------|---------|
| [Act 1](#act-1) | {resumen de 1 línea} |
| [Act 2](#act-2) | {resumen de 1 línea} |
| [Act 3](#act-3) | {resumen de 1 línea} |
| [Act 4](#act-4) | {resumen de 1 línea} |
| [Act 5](#act-5) | {resumen de 1 línea} |
| [Conclusion](#conclusion) | {resumen de 1 línea} |
| [Master Table](#master-table) | Todos los conceptos + URLs |
| [Q&A Cheat-sheet](#qa-cheat-sheet) | {n} preguntas anticipadas + respuestas |
| [Resources](#external-resources) | Enlaces mencionados en la charla |

---

## ACT 1: {Title} (Slides 1-{n})

**~{n} min · {período o contexto}**

### Key concepts

| Concept | Short definition | URL to share |
|---------|-----------------|--------------|
| **{Concept}** | {1-2 oraciones concretas} | {URL o "no direct link"} |
...

### Metrics to know

```
{Métricas como bloque de código — una por línea, formato: valor → contexto}
```

### Storytelling / Anecdotes

- **{Anecdote name}**: "{Cita o resumen}"

### Probable Q&A for Act {n}

| Question | Short answer |
|----------|-------------|
| "{pregunta probable}" | {respuesta directa, 2-3 oraciones máximo} |

---

[Repetir para cada acto]

---

## Conclusion (Slides {n}-{n})

**~{n} min**

### Summary metrics (the big numbers)

```
{Todas las métricas de resumen — una por línea}
```

### {N} actions for Monday (si corresponde)

1. **{Acción 1}**: {descripción + por qué}
2. **{Acción 2}**: {descripción + por qué}
3. **{Acción 3}**: {descripción + por qué}

---

## Master Table: Concept → Definition → URL to share

**El entregable principal. Cada concepto técnico de la charla.**

| Concept | Definition (1-2 sentences) | Slide | URL to share | Notes |
|---------|--------------------------|-------|--------------|-------|
| **{Concept}** | {definición precisa y concisa} | {n} | {URL o "pure storytelling"} | {sección de la guía si corresponde} |
...

---

## Q&A Cheat-sheet

**Las {n} preguntas más probables + respuestas cortas + URL para enviar**

---

### Q1 — "{Question}"

**Short answer**:
{Respuesta en 3-5 viñetas}

**To go further**:
- {Enlace 1 con contexto}
- {Enlace 2 con contexto}

---

[Q2 hasta Q{n} — misma estructura]

---

## External Resources Mentioned in the Talk

### Priority URLs to share

| Resource | URL | Context |
|----------|-----|---------|
| **{Resource}** | `{url}` | {por qué es importante} |
...

### Studies and external sources (si corresponde)

| Source | URL | How used in the talk |
|--------|-----|---------------------|
| **{Source}** | `{url}` | {cómo se cita} |

---

## Quick Glossary (ayuda memoria por si te quedas en blanco)

| Term | Ultra-short definition |
|------|----------------------|
| {term} | {10 palabras máximo} |
...

---

*Generated {date}. Source: slides, concepts, pitch.*
```

## Reglas de construcción

### Tabla maestra
- Incluir TODOS los conceptos técnicos mencionados en el pitch y las diapositivas
- URL = enlace a un recurso público (GitHub, docs, guía) -- sin enlaces rotos
- Si no hay enlace: anotar "pure storytelling, no guide section" o "concept specific to the project"
- Definición = lo que dirías si alguien en la sala preguntara "¿qué es eso?"

### Cheat-sheet de Q&A
- 6 preguntas mínimo, 10 máximo
- Seleccionar las preguntas más probables para la audiencia
- Respuesta corta = lo que dirías oralmente en 20 segundos máximo
- "To go further" = enlaces accionables, no referencias vagas

### Métricas
- Formato de bloque de código para métricas (más rápido de escanear)
- Una métrica por línea: `{value}` — {context}
- Siempre con unidades (%, ms, K, días...)

### Anécdotas
- Extraer textualmente del pitch cuando sea posible (para memorización)
- Formato de cita para frases que hay que decir exactamente

## Anti-patrones

- Tabla maestra incompleta (conceptos faltantes = inútil en Q&A)
- Respuestas de Q&A demasiado largas (si excede 5 viñetas, recortar)
- URLs inventadas o aproximadas (verificar que cada enlace sea real)
- Copiar y pegar descripciones del pitch sin adaptar al formato de cheat-sheet
- Olvidar el glosario (esencial cuando tienes un blanco mental)

## Lista de verificación de validación

- [ ] Navegación rápida con enlaces de ancla funcionales
- [ ] Cada acto tiene su sección (conceptos + métricas + Q&A)
- [ ] La tabla maestra cubre todos los conceptos del pitch (verificación cruzada)
- [ ] Mínimo 6 preguntas en el cheat-sheet de Q&A
- [ ] Recursos externos listados con URLs verificadas
- [ ] Glosario presente
- [ ] Archivo guardado: `talks/{YYYY}-{slug}-revision-sheets.md`

## Consejos

- Las fichas de revisión son la salida más reutilizada -- los asistentes piden enlaces, tú abres la tabla maestra en 5 segundos
- Construye el Q&A desde el perfil de la audiencia: ¿cuáles son las 3 preguntas más escépticas que haría un senior dev en esa sala?
- El glosario es tu red de seguridad: te quedas en blanco con un término a mitad de la charla, miras el glosario, te recuperas en 2 segundos

## Relacionados

- [Etapa 5: Script](../stage-5-script/SKILL.md) -- prerrequisito
- [Orquestador](../orchestrator/SKILL.md)
