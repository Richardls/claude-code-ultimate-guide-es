---
name: talk-pipeline
description: Orquestador para el pipeline completo de preparación de charlas (modo REX o Concept). Ejecuta las 6 etapas en secuencia con puntos de control humanos.
tags: [talk, pipeline, presentation, orchestrator]
allowed-tools:
  - Write
  - Read
  - AskUserQuestion
  - Task
---

# Orquestador del Talk Pipeline

Orquesta el pipeline completo de preparación de charlas -- desde material en bruto hasta fichas de revisión. Puede ejecutar el pipeline completo o una etapa individual aislada.

## Modos

- `--rex`: Charla REX con pruebas de git/código (changelog, commits, métricas medidas)
- `--concept`: Charla conceptual a partir de artículo, ideas, notas (omite la Etapa 2)

## Uso

```
/talk-pipeline                          # pipeline completo, solicita contexto
/talk-pipeline --stage=extract          # ejecutar una etapa individual aislada
/talk-pipeline --rex                    # modo REX (incluye arqueología git)
/talk-pipeline --concept                # modo Concept (omite investigación)
/talk-pipeline --rex --slug=my-talk --event="Conf 2026" --date=2026-06-15 --duration=30
```

## Recopilación de contexto

Preguntar con AskUserQuestion si no se proporcionó:

```
- slug         : identificador en kebab-case (ej., my-talk-topic)
- event        : nombre del evento (ej., Conf 2026, Tech Meetup)
- date         : fecha de la charla (YYYY-MM-DD)
- duration     : duración en minutos (ej., 30)
- audience     : perfil de la audiencia (ej., senior devs, tech leads, no-tech)
- type         : --rex o --concept
- source_path  : ruta al material fuente (artículo .mdx, transcripción .md, notas)
- repo_path    : (solo REX) ruta al repositorio git para arqueología
```

## Flujo de trabajo

1. **Recopilar contexto** -- AskUserQuestion para los metadatos requeridos
2. **Enrutar por modo** -- `--rex` vs `--concept` (omitir Etapa 2 si es concept)
3. **Ejecutar Etapa 1** -- `/talk-stage1-extract` -- siempre primero
4. **Ejecutar Etapas 2-4 en paralelo** (después de confirmar la Etapa 1)
   - REX: extract -> research + concepts + position (en paralelo)
   - Concept: extract -> concepts + position (en paralelo, omitir research)
5. **CHECKPOINT** -- esperar la elección de ángulo + título (salida de la Etapa 4)
6. **Ejecutar Etapa 5** -- `/talk-stage5-script` con la elección validada
7. **Ejecutar Etapa 6** -- `/talk-stage6-revision`
8. **Resumen final** -- listar todos los archivos generados con sus rutas

## Gráfico de dependencias

```
         extract (Stage 1)
               |
    ┌──────────┼──────────┐
    v          v          v
research    concepts   position
(Stage 2)   (Stage 3)  (Stage 4)
[--rex only]            [CHECKPOINT]
    |          |          |
    └──────────┼──────────┘
               v
          script (Stage 5)
               |
               v
         revision (Stage 6)
```

## Enrutamiento de etapas (--stage=X)

Si se proporciona `--stage`, ejecutar solo el skill correspondiente:

| Etapa | Skill a invocar |
|-------|----------------|
| extract | /talk-stage1-extract |
| research | /talk-stage2-research |
| concepts | /talk-stage3-concepts |
| position | /talk-stage4-position |
| script | /talk-stage5-script |
| revision | /talk-stage6-revision |

## Convención de nombres de salida

```
talks/{YYYY}-{slug}-summary.md           # extract
talks/{YYYY}-{slug}-git-archaeology.md   # research
talks/{YYYY}-{slug}-changelog-analysis.md
talks/{YYYY}-{slug}-timeline.md
talks/{YYYY}-{slug}-concepts.md          # concepts
talks/{YYYY}-{slug}-concepts-enriched.md
talks/{YYYY}-{slug}-angles.md            # position
talks/{YYYY}-{slug}-titre.md
talks/{YYYY}-{slug}-descriptions.md
talks/{YYYY}-{slug}-feedback-draft.md
talks/{YYYY}-{slug}-pitch.md             # script
talks/{YYYY}-{slug}-slides.md
talks/{YYYY}-{slug}-kimi-prompt.md
talks/{YYYY}-{slug}-revision-sheets.md   # revision
```

## Formato del resumen final

Después de completar la Etapa 6, mostrar:

```
Pipeline completo. Archivos generados:

Stage 1 — Extract:
  ✓ talks/{YYYY}-{slug}-summary.md

Stage 2 — Research (solo REX):
  ✓ talks/{YYYY}-{slug}-git-archaeology.md
  ✓ talks/{YYYY}-{slug}-changelog-analysis.md
  ✓ talks/{YYYY}-{slug}-timeline.md

Stage 3 — Concepts:
  ✓ talks/{YYYY}-{slug}-concepts.md
  ✓ talks/{YYYY}-{slug}-concepts-enriched.md (si el repo está disponible)

Stage 4 — Position:
  ✓ talks/{YYYY}-{slug}-angles.md
  ✓ talks/{YYYY}-{slug}-titre.md
  ✓ talks/{YYYY}-{slug}-descriptions.md
  ✓ talks/{YYYY}-{slug}-feedback-draft.md

Stage 5 — Script:
  ✓ talks/{YYYY}-{slug}-pitch.md
  ✓ talks/{YYYY}-{slug}-slides.md
  ✓ talks/{YYYY}-{slug}-kimi-prompt.md   ← copiar y pegar en kimi.com

Stage 6 — Revision:
  ✓ talks/{YYYY}-{slug}-revision-sheets.md

Siguiente paso: abre kimi-prompt.md, verifica que no quede ningún {PLACEHOLDER}, pega en kimi.com.
```

## Anti-patrones

- No ejecutar la Etapa 5 sin una elección explícita de ángulo + título del usuario
- No ejecutar la Etapa 2 (research) en modo `--concept`
- No proceder a la siguiente etapa si una etapa anterior falló
- No inventar métricas o fechas que no estén presentes en el material fuente

## Validación

- [ ] Todos los archivos de etapas anteriores existen antes de lanzar una etapa posterior
- [ ] CHECKPOINT de la Etapa 4 respetado antes del script
- [ ] Salidas nombradas según la convención `talks/{YYYY}-{slug}-{stage}.md`
- [ ] Sin placeholders vacíos en los archivos generados

## Consejos

- El orquestador es el punto de entrada recomendado para el primer uso
- Para usuarios recurrentes que conocen el pipeline, ejecutar skills de etapas individuales es más rápido
- El flag `--stage=X` es útil para re-ejecutar una sola etapa sin rehacer el pipeline completo

## Relacionados

- [Etapa 1: Extract](../stage-1-extract/SKILL.md)
- [Etapa 2: Research](../stage-2-research/SKILL.md)
- [Etapa 3: Concepts](../stage-3-concepts/SKILL.md)
- [Etapa 4: Position](../stage-4-position/SKILL.md)
- [Etapa 5: Script](../stage-5-script/SKILL.md)
- [Etapa 6: Revision](../stage-6-revision/SKILL.md)
- [Guía completa del flujo de trabajo](../../../guide/workflows/talk-pipeline.md)
