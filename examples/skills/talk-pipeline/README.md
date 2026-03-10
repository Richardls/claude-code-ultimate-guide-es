# Skills del Talk Pipeline

Pipeline de skills de 6 etapas que transforma material en bruto (artículo, transcripción, notas) en una charla completa para conferencias con diapositivas generadas por IA.

## Instalación

Copia el directorio `talk-pipeline/` a la carpeta `.claude/skills/` de tu proyecto:

```bash
cp -r examples/skills/talk-pipeline ~/.claude/skills/
```

O instala solo las etapas que necesites (cada etapa es independiente).

## Etapas

| Etapa | Archivo del skill | Modo | Descripción |
|-------|-------------------|------|-------------|
| 1 | `stage-1-extract/SKILL.md` | REX + Concept | Extraer material fuente en un resumen estructurado |
| 2 | `stage-2-research/SKILL.md` | Solo REX | Arqueología git + línea de tiempo |
| 3 | `stage-3-concepts/SKILL.md` | REX + Concept | Catálogo de conceptos puntuados |
| 4 | `stage-4-position/SKILL.md` | REX + Concept | Ángulos, títulos, descripciones + CHECKPOINT |
| 5 | `stage-5-script/SKILL.md` | REX + Concept | Pitch de 5 actos + especificación de diapositivas + prompt para Kimi |
| 6 | `stage-6-revision/SKILL.md` | REX + Concept | Fichas de revisión + cheat-sheet de preguntas y respuestas |
| -- | `orchestrator/SKILL.md` | REX + Concept | Ejecutar el pipeline completo desde una sola invocación |

## Inicio rápido

**Pipeline completo (recomendado)**:
```
/talk-pipeline
```
El orquestador solicita los metadatos y ejecuta todas las etapas aplicables.

**Etapa individual**:
```
/talk-stage1-extract
/talk-stage4-position
```

**Con flags**:
```
/talk-pipeline --rex --slug=my-talk --event="Conf 2026" --duration=30
/talk-pipeline --concept --slug=my-idea
```

## Convención de salida

Todos los archivos se guardan en `talks/` en la raíz de tu proyecto:
```
talks/{YYYY}-{slug}-summary.md
talks/{YYYY}-{slug}-git-archaeology.md
talks/{YYYY}-{slug}-concepts.md
talks/{YYYY}-{slug}-angles.md
talks/{YYYY}-{slug}-pitch.md
talks/{YYYY}-{slug}-kimi-prompt.md
...
```

## Uso del prompt de Kimi

La Etapa 5 genera `{slug}-kimi-prompt.md`. Para generar diapositivas:
1. Abre el archivo y verifica que no quede ningún `{PLACEHOLDER}`
2. Ve a [kimi.com](https://kimi.com) (gratis, no necesita API)
3. Copia y pega el prompt completo
4. Kimi genera una presentación con tema oscuro con el contenido de tus diapositivas

## Documentación

Guía completa del flujo de trabajo: [guide/workflows/talk-pipeline.md](../../guide/workflows/talk-pipeline.md)
