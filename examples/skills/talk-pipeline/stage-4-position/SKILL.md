---
name: talk-stage4-position
description: Etapa 4 — Ángulos estratégicos, títulos, descripciones, borrador de feedback de pares. Incluye CHECKPOINT obligatorio antes de que pueda comenzar el script.
tags: [talk, pipeline, presentation, stage-4, checkpoint]
allowed-tools:
  - Write
  - Read
  - AskUserQuestion
---

# Etapa 4 de la charla: Position + CHECKPOINT

Genera ángulos estratégicos, títulos, descripciones y un borrador de feedback de pares. Luego **se detiene y espera** tu elección de ángulo + título antes de que la Etapa 5 pueda continuar.

## Cuándo usar este skill

- Después de la Etapa 3 (Concepts) -- necesita el catálogo de conceptos
- Al decidir cómo enmarcar la charla
- Antes de enviar el CFP (usa las descripciones generadas directamente)

## Qué hace este skill

1. **Lee las entradas** -- resumen + conceptos + restricciones del evento
2. **Genera ángulos** -- 3-4 ángulos distintos con análisis de fortalezas/debilidades
3. **Recomienda** -- una elección clara con justificación estructurada
4. **Genera títulos** -- 3-5 opciones por ángulo
5. **Genera descripciones** -- abstract corto + descripción larga para CFP
6. **Genera borrador de feedback** -- mensaje listo para enviar (3 formatos)
7. **CHECKPOINT** -- muestra la solicitud de elección y espera la respuesta del usuario
8. **Guarda 4 archivos**

## Entrada

- `talks/{YYYY}-{slug}-summary.md` (requerido)
- `talks/{YYYY}-{slug}-concepts.md` (requerido)
- Restricciones del evento: duración, audiencia, formato del CFP si corresponde

## Salida

- `talks/{YYYY}-{slug}-angles.md`
- `talks/{YYYY}-{slug}-titre.md`
- `talks/{YYYY}-{slug}-descriptions.md`
- `talks/{YYYY}-{slug}-feedback-draft.md`

## Formato de angles.md

```markdown
# Talk Angles — {provisional title}

**Goal**: Elegir el ángulo que maximice el impacto para {audience}.
**Audience**: {audience description}

---

## Angle 1: {Angle name}

**Pitch**: {2-3 oraciones describiendo la charla desde este ángulo}

**Strengths**:
- {fortaleza 1}
- {fortaleza 2}

**Weaknesses**:
- {debilidad 1}
- {debilidad 2}

**Audience fit**: Strong / Medium / Weak — {justificación corta}

**Verdict**: ⭐⭐⭐⭐⭐ (de 5)

---

[Angle 2, Angle 3, (Angle 4 opcional) — misma estructura]

---

## Recommendation: Angle {X}, enriched by the others

**El Ángulo {X} es la elección correcta.** He aquí por qué:

### 1. Es el único ángulo que integra a los demás
[Estructura mostrando cómo los otros ángulos alimentan al principal]

### 2. El arco narrativo es natural y convincente
[Por qué la historia se sostiene mejor con este ángulo]

### 3. Las métricas aportan credibilidad a lo largo de todo
[Qué métricas respaldan más este ángulo]

### 4. El mensaje final emerge naturalmente
[Cómo fluye la conclusión desde este ángulo]

---

## Recommended structure with sub-angles

| Act | Duration | Main angle | Integrated sub-angle |
|-----|----------|-----------|---------------------|
| 1. {name} | {n} min | {ángulo principal} | {sub-ángulo} |
...
```

## Formato de titre.md

```markdown
# Titles — Talk {slug}

**Selected angle**: Angle {X} — {name}
**Constraints**: {duration} min | {audience}

---

## Titles for the recommended angle

### Option 1 (recommended)
**{Main title}**
*Optional subtitle: {subtitle}*

Fortalezas: {por qué funciona este título}
Atractivo para la audiencia: {a quién engancha}

### Option 2
**{Title}**
Fortalezas: {fortalezas}

[Opciones 3-5]

---

## Titles for alternative angles (backup)

### If Angle 2 chosen
- **{title}**
- **{title}**

[If Angle 3 chosen — igual]

---

## Verdict

**Recommendation**: Option 1 — "{title}"
**Why**: {justificación corta}
```

## Formato de descriptions.md

```markdown
# Descriptions — Talk {slug}

---

## Short description (abstract, ~100 words)

{Texto completo — directo, atractivo, comienza con el impacto o promesa concreta.
No "In this talk, we will..."}

---

## Long description (CFP, ~250 words)

{Texto completo — contexto, qué aprenderá la audiencia, para quién es.
Incluye métricas clave si están disponibles.
Tono directo y factual.}

---

## Speaker pitch (bio-ready, ~50 words)

{Presentación del ponente en 1-2 oraciones, su relación con el tema}

---

## Tags / Keywords

{5-10 etiquetas relevantes para CFP o búsqueda}
```

## CHECKPOINT (obligatorio — Paso 7)

Después de generar y guardar los 4 archivos, mostrar:

```
---
CHECKPOINT: Elección de ángulo + título

He generado 4 archivos:
- talks/{YYYY}-{slug}-angles.md    → {n} ángulos analizados
- talks/{YYYY}-{slug}-titre.md     → {n} opciones de título
- talks/{YYYY}-{slug}-descriptions.md
- talks/{YYYY}-{slug}-feedback-draft.md

Antes de comenzar el script (Etapa 5), necesito tu elección:

1. ¿Qué ángulo eliges? (recomendado: Angle {X} — {name})
2. ¿Qué título prefieres? (recomendado: "{title}")

También puedes modificar, combinar o proponer algo diferente.
Responde para iniciar el script.
---
```

**No invocar la Etapa 5 sin confirmación explícita del usuario.**

## Reglas de generación de ángulos

- Mínimo 3 ángulos, máximo 4 (más allá de eso es ruido)
- Cada ángulo debe ser genuinamente distinto (no variaciones del mismo)
- La recomendación debe ser clara y argumentada -- no "tú decides"
- Siempre probar: "¿este ángulo puede sostener toda la duración sin repetirse?"

## Anti-patrones

- Títulos de clickbait ("Lo que nadie te dice sobre la IA")
- Recomendar el último ángulo listado por defecto (sesgo de recencia)
- Descripciones que parecen resúmenes de diapositivas
- Saltarse el CHECKPOINT -- es el punto de control más importante del pipeline
- Lenguaje de marketing en las descripciones (revolutionary, game-changer)

## Lista de verificación de validación

- [ ] 3-4 ángulos con análisis de fortaleza/debilidad/ajuste-audiencia
- [ ] Recomendación clara con justificación estructurada
- [ ] 3-5 títulos para el ángulo recomendado
- [ ] Descripción corta (~100 palabras) y descripción larga (~250 palabras)
- [ ] Borrador de feedback generado desde la plantilla
- [ ] CHECKPOINT mostrado claramente
- [ ] 4 archivos guardados

## Consejos

- Envía `feedback-draft.md` a un par antes del checkpoint -- 10 minutos de feedback externo pueden ahorrarte horas de retrabajo en el script
- La recomendación es un punto de partida, no una orden -- tu conocimiento de la audiencia supera cualquier sugerencia algorítmica
- Los títulos débiles suelen ser demasiado abstractos: prueba cada título preguntando "¿alguien en el pasillo dejaría de caminar para leer esto?"

## Plantillas

- Formatos de feedback de pares: [`templates/feedback-draft.md`](templates/feedback-draft.md)

## Relacionados

- [Etapa 3: Concepts](../stage-3-concepts/SKILL.md) -- prerrequisito
- [Etapa 5: Script](../stage-5-script/SKILL.md) -- comienza después de este CHECKPOINT
- [Orquestador](../orchestrator/SKILL.md)
