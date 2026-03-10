---
name: talk-stage3-concepts
description: Etapa 3 — Construir un catálogo numerado y puntuado de conceptos. Cada concepto recibe una calificación de potencial para charla HIGH / MEDIUM / LOW.
tags: [talk, pipeline, presentation, stage-3]
allowed-tools:
  - Write
  - Read
---

# Etapa 3 de la charla: Concepts

Construye un catálogo exhaustivo de todos los conceptos identificables en el material fuente. Cada concepto está numerado, categorizado y puntuado por su potencial para la charla.

## Cuándo usar este skill

- Después de la Etapa 1 (y la Etapa 2 si es modo REX)
- Antes de la Etapa 4 (Position necesita el catálogo de conceptos)
- Cuando quieres un inventario estructurado de lo disponible antes de elegir un ángulo

## Qué hace este skill

1. **Lee el resumen** -- carga `{slug}-summary.md`
2. **Lee la línea de tiempo** (si está disponible) -- enriquece la puntuación con fechas verificadas
3. **Extrae conceptos** -- escaneo completo del material fuente
4. **Categoriza** -- asigna cada concepto a una categoría de dominio
5. **Puntúa** -- HIGH / MEDIUM / LOW para potencial de charla
6. **Enriquecimiento opcional por repo** -- si se proporciona repo_path, analiza conceptos de configuración de IA
7. **Escribe archivos de salida**

## Entrada

- `talks/{YYYY}-{slug}-summary.md` (requerido)
- `talks/{YYYY}-{slug}-timeline.md` (opcional -- enriquece conceptos REX)
- `repo_path` (opcional -- para extracción de conceptos de config/infraestructura)

## Salida

- `talks/{YYYY}-{slug}-concepts.md` (catálogo principal)
- `talks/{YYYY}-{slug}-concepts-enriched.md` (si se proporcionó repo_path)

## Criterios de puntuación

### HIGH -- Potencial fuerte
- Demostrable en vivo o con una captura de pantalla
- Contra-intuitivo o sorprendente (provoca una reacción)
- Asociado con números verificables
- Concreto y accionable (explicable en 30 segundos)
- Diferenciador vs otras charlas sobre el mismo tema

### MEDIUM -- Potencial moderado
- Útil pero esperado (no sorprendente)
- Faltan pruebas concretas o números
- Demasiado específico a un contexto particular
- Necesita demasiada explicación para una charla de 30 minutos

### LOW -- Potencial débil
- Demasiado abstracto o filosófico sin fundamento concreto
- Ya ampliamente cubierto por otros ponentes
- Requiere conocimientos técnicos específicos
- Difícil de ilustrar en una diapositiva

**Disciplina de puntuación**: Máximo 30% HIGH. Si todo es HIGH, nada lo es.

## Categorías estándar

| Categoría | Descripción |
|-----------|-------------|
| **Architecture** | Decisiones técnicas, stack, patrones estructurales |
| **Tooling** | Herramientas, workflows, automatizaciones |
| **Philosophy** | Principios, mentalidades, enfoques |
| **Workflow** | Procesos de trabajo, hábitos |
| **Knowledge Transfer** | Onboarding, equipo, compartir conocimiento |
| **Problems** | Obstáculos encontrados, trade-offs |
| **Open Source** | Contribuciones, compartir, comunidad |
| **AI Config** | Configuración de IA, perfiles, alimentación de conocimiento |
| **AI Infrastructure** | Agentes, skills, hooks, comandos |
| **AI Quality** | Revisión, pruebas, anti-patrones |
| **AI Security** | Hooks de seguridad, guardrails |
| **Optimization** | Rendimiento, reducción de costo/tokens |

Adapta o crea categorías si la charla tiene áreas específicas del dominio.

## Formato de salida

### concepts.md

```markdown
# Key Concepts — {provisional title}

**Date**: {date}
**Source**: {source path} × Summary × Timeline (si está disponible)

---

## Concept table

| # | Concept | Category | Short description | Talk potential |
|---|---------|----------|------------------|----------------|
| 1 | **{Concept name}** | {Category} | {1-2 oraciones concretas} | HIGH / MEDIUM / LOW |
...

---

## Category breakdown

| Category | Count | HIGH concepts | Examples |
|----------|-------|---------------|---------|
| {category} | {n} | {n} | {examples} |
...
| **TOTAL** | **{N}** | **{N HIGH}** | |

---

## Recommendations for positioning

{3-5 oraciones sobre agrupaciones de conceptos que podrían formar los actos de la charla.
¿Qué conceptos HIGH se refuerzan mutuamente? ¿Qué arco narrativo está emergiendo?}
```

### concepts-enriched.md (si el repo está disponible)

Misma estructura pero enfocada en lo que revela el análisis del repo:
- Agentes especializados (cantidad, tamaño, roles)
- Skills invocables (catálogo, dominios cubiertos)
- Hooks del sistema (eventos, lógica)
- Config modular (perfiles, módulos, pipeline)
- Patrones de código específicos del proyecto

Para cada concepto enriquecido, incluir:
- **Fuente exacta**: archivo y línea aproximada
- **Demostrable**: sí/no (¿se puede mostrar en una diapositiva o en vivo?)

## Anti-patrones

- Crear conceptos demasiado granulares (una funcionalidad = un concepto máximo)
- Puntuar HIGH por defecto -- sé selectivo
- Omitir conceptos LOW (son útiles en el posicionamiento como "ángulos a evitar")
- Duplicar conceptos muy similares (fusionarlos en su lugar)
- Analizar código del repo si el repo no es accesible

## Lista de verificación de validación

- [ ] Mínimo 15 conceptos identificados (20+ para REX con repo)
- [ ] Cada concepto tiene una descripción concreta de 1-2 oraciones
- [ ] Las puntuaciones están calibradas (no todo HIGH, no todo LOW)
- [ ] Las categorías cubren los temas del resumen
- [ ] Recomendaciones de posicionamiento presentes
- [ ] Archivos guardados en las rutas correctas

## Consejos

- El catálogo de conceptos es lo que la Etapa 4 (Position) utiliza -- mientras más rico sea, mejores serán las opciones de ángulo
- Los conceptos LOW son valiosos: definen los límites de lo que NO poner en la charla
- Si dos conceptos se sienten muy similares, fusiónalos -- una lista más pequeña y precisa es mejor que una larga y diluida

## Relacionados

- [Etapa 1: Extract](../stage-1-extract/SKILL.md) -- prerrequisito
- [Etapa 2: Research](../stage-2-research/SKILL.md) -- proporciona la línea de tiempo (REX)
- [Etapa 4: Position](../stage-4-position/SKILL.md) -- lee este catálogo
- [Orquestador](../orchestrator/SKILL.md)
