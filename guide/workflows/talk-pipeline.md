---
title: "Pipeline de Preparación de Charlas: De la Idea a las Diapositivas con IA"
description: "Pipeline de 6 etapas con skills que transforma material en bruto en una charla de conferencia con diapositivas generadas por IA"
tags: [workflow, skills, pipeline, presentation, ai-handoff]
---

# Pipeline de Preparación de Charlas: De la Idea a las Diapositivas con IA

> **Confianza**: Nivel 2 — Validado en producción con charlas reales de conferencia (DevWithAI Lyon, 2026).

Transforma un artículo en bruto, una transcripción o notas en una charla de conferencia completa — incluyendo un prompt listo para Kimi para generar diapositivas con IA. Seis etapas, dos modos, un checkpoint humano en el flujo.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [Cuándo Usar](#cuándo-usar)
3. [Prerrequisitos](#prerrequisitos)
4. [Resumen del Pipeline](#resumen-del-pipeline)
5. [Guía Etapa por Etapa](#guía-etapa-por-etapa)
6. [La Transferencia a Kimi](#la-transferencia-a-kimi)
7. [Checkpoints Humanos en el Flujo](#checkpoints-humanos-en-el-flujo)
8. [Adaptando el Pipeline](#adaptando-el-pipeline)
9. [Ejemplo del Mundo Real](#ejemplo-del-mundo-real)
10. [Errores Comunes](#errores-comunes)
11. [Patrones de Diseño Demostrados](#patrones-de-diseño-demostrados)
12. [Ver También](#ver-también)

---

## TL;DR

```
Material Fuente (artículo / transcripción / notas)
        │
        ▼
[Etapa 1] EXTRACT ─────────────── {slug}-summary.md
        │
        ├──────────────────────────────────────┐
        │                                      │
        ▼ (solo --rex)                         ▼
[Etapa 2] RESEARCH               [Etapa 3] CONCEPTS
  git-archaeology.md              concepts.md
  changelog-analysis.md           concepts-enriched.md
  timeline.md                         │
        │                             │
        └──────────────┬──────────────┘
                       │
                       ▼
              [Etapa 4] POSITION
                angles.md
                titre.md
                descriptions.md
                feedback-draft.md
                       │
                  [CHECKPOINT]
             El usuario selecciona ángulo + título
                       │
                       ▼
              [Etapa 5] SCRIPT
                pitch.md
                slides.md
                kimi-prompt.md ──► Copiar y pegar en Kimi.com
                       │
                       ▼
             [Etapa 6] REVISION
              revision-sheets.md
```

Dos modos: **REX** (charla con prueba del mundo real — historial git, métricas) y **Concept** (basado en idea/tesis — omite la Etapa 2).

---

## Cuándo Usar

Este pipeline es adecuado cuando tienes una charla que preparar y:

- **Un REX que contar**: Construiste algo, lo pusiste en producción, tienes métricas reales — y quieres convertir eso en una charla de conferencia estructurada
- **Un concepto que desarrollar**: Tienes un artículo, notas o ideas que quieres convertir en una presentación estructurada

Formatos adecuados:
- Charlas de conferencia (20-45 min)
- Presentaciones de meetup (15-30 min)
- Charlas técnicas internas
- Aperturas de workshops

No es adecuado para: actualizaciones de diapositivas para reuniones recurrentes, lightning talks cortos de menos de 10 min, o situaciones donde no tienes material existente con el que trabajar.

---

## Prerrequisitos

**Requeridos**:
- Claude Code con skills instalados (ver [examples/skills/talk-pipeline/](../../examples/skills/talk-pipeline/))
- Material fuente: artículo `.mdx`, transcripción `.md`, notas, o una combinación
- Metadatos de la charla: slug, nombre del evento, fecha, duración, descripción de la audiencia

**Solo para modo REX**:
- Acceso al repositorio git que quieres analizar
- Opcional: ruta de `CHANGELOG.md` si es diferente a la raíz del repo

**Para generación de diapositivas con Kimi (salida de la Etapa 5)**:
- Cuenta gratuita en [kimi.com](https://kimi.com) (no se necesita API — solo copiar y pegar)

**Opcional pero recomendado**:
- Directorio `talks/` en la raíz de tu proyecto para los archivos de salida
- 1-2 compañeros de confianza disponibles para el borrador de feedback (Etapa 4)

---

## Resumen del Pipeline

### Archivos de salida por modo

| Archivo | Etapa | REX | Concept |
|---------|-------|-----|---------|
| `{slug}-summary.md` | 1 | ✓ | ✓ |
| `{slug}-git-archaeology.md` | 2 | ✓ | — |
| `{slug}-changelog-analysis.md` | 2 | ✓ | — |
| `{slug}-timeline.md` | 2 | ✓ | — |
| `{slug}-concepts.md` | 3 | ✓ | ✓ |
| `{slug}-concepts-enriched.md` | 3 | ✓ (si hay repo) | — |
| `{slug}-angles.md` | 4 | ✓ | ✓ |
| `{slug}-titre.md` | 4 | ✓ | ✓ |
| `{slug}-descriptions.md` | 4 | ✓ | ✓ |
| `{slug}-feedback-draft.md` | 4 | ✓ | ✓ |
| `{slug}-pitch.md` | 5 | ✓ | ✓ |
| `{slug}-slides.md` | 5 | ✓ | ✓ |
| `{slug}-kimi-prompt.md` | 5 | ✓ | ✓ |
| `{slug}-revision-sheets.md` | 6 | ✓ | ✓ |

Modo REX: 13-14 archivos. Modo Concept: 10 archivos.

### Convención de nombres

Todas las salidas siguen `talks/{YYYY}-{slug}-{stage-label}.md`. Ejemplo para slug `devwithai` en 2026:

```
talks/2026-devwithai-summary.md
talks/2026-devwithai-git-archaeology.md
talks/2026-devwithai-concepts.md
talks/2026-devwithai-angles.md
...
```

---

## Guía Etapa por Etapa

### Etapa 1: Extract

**Qué hace**: Lee el material fuente y produce un resumen estructurado — arco narrativo, métricas clave, temas principales, brechas.

| | |
|--|--|
| **Entrada** | Archivo fuente + metadatos (slug, evento, fecha, duración, audiencia, modo) |
| **Salida** | `{slug}-summary.md` |
| **Herramientas usadas** | Read, Write, AskUserQuestion |
| **Modo** | REX + Concept |

**Reglas clave**:
- Auto-detecta el tipo de fuente (REX vs Concept) basándose en señales (fechas, métricas, "lo lancé" vs "creo que")
- Extrae cada métrica medible con su fuente — no inventa números
- Señala brechas explícitamente en lugar de ocultarlas

**Invocación**:
```
/talk-stage1-extract
```

O a través del orquestador:
```
/talk-pipeline --stage=extract --slug=my-talk --event="Conf 2026" --date=2026-06-15 --duration=30 --audience="senior devs"
```

**Revisa antes de continuar**:
- El arco narrativo es coherente (no genérico: "esta charla trata sobre IA...")
- Todas las métricas tienen una fuente explícita
- Las brechas están listadas (incluso si es "sin brechas importantes")
- La detección de tipo es correcta (REX / Concept / Hybrid)

---

### Etapa 2: Research (solo modo REX)

**Qué hace**: Arqueología git — extrae métricas de velocidad, cruza referencias con el CHANGELOG, construye una línea de tiempo factual verificada por git (no estimada).

| | |
|--|--|
| **Entrada** | `{slug}-summary.md` + ruta del repo |
| **Salida** | `git-archaeology.md`, `changelog-analysis.md`, `timeline.md` |
| **Herramientas usadas** | Bash (comandos git de solo lectura), Read, Write |
| **Modo** | Solo REX — **se omite automáticamente en modo Concept** |

**Reglas clave**:
- Solo comandos git de lectura — nunca modifica el repositorio
- Las fechas no encontradas en git se marcan como "no verificadas" — nunca se estiman
- Las contradicciones entre fuentes se señalan, no se resuelven silenciosamente

**Comandos git usados** (solo lectura):
```bash
git log --pretty=format:"%Y-%m" | sort | uniq -c   # velocidad por mes
git shortlog -sn --no-merges                         # contribuidores
git tag --sort=version:refname                       # releases
git log --merges --oneline | wc -l                   # PRs mergeados
```

**Revisa antes de continuar**:
- La línea de tiempo cubre el período completo del resumen
- No hay fechas estimadas — todas verificadas
- Los picos de velocidad tienen notas contextuales

---

### Etapa 3: Concepts

**Qué hace**: Construye un catálogo numerado y puntuado de todos los conceptos del material. Cada concepto recibe una puntuación de potencial para la charla (HIGH / MEDIUM / LOW).

| | |
|--|--|
| **Entrada** | `{slug}-summary.md` + `{slug}-timeline.md` (opcional) |
| **Salida** | `{slug}-concepts.md`, `{slug}-concepts-enriched.md` (si hay repo disponible) |
| **Herramientas usadas** | Read, Write |
| **Modo** | REX + Concept |

**Criterios de puntuación**:
- **HIGH**: Demostrable, contra-intuitivo, tiene números verificados, accionable en 30 segundos
- **MEDIUM**: Útil pero esperado, falta prueba o números
- **LOW**: Demasiado abstracto, muy cubierto, difícil de ilustrar en una diapositiva

**Disciplina de puntuación**: Máximo 30% HIGH — ser selectivo es el objetivo.

**Revisa antes de continuar**:
- 15+ conceptos identificados (20+ para REX con acceso al repo)
- Las puntuaciones están calibradas (no todo HIGH, no todo LOW)
- Cada concepto tiene una descripción concreta de 1-2 oraciones

---

### Etapa 4: Position + CHECKPOINT

**Qué hace**: Genera ángulos estratégicos, títulos, descripciones y un borrador de feedback para pares. Luego **se detiene y espera** tu elección de ángulo + título.

| | |
|--|--|
| **Entrada** | `{slug}-summary.md` + `{slug}-concepts.md` + restricciones del evento |
| **Salida** | `angles.md`, `titre.md`, `descriptions.md`, `feedback-draft.md` |
| **Herramientas usadas** | Read, Write, AskUserQuestion |
| **Modo** | REX + Concept |

**Qué se genera**:
- **3-4 ángulos**: cada uno con fortalezas, debilidades, ajuste a la audiencia, veredicto (puntuado /5)
- **Recomendación**: una elección clara con justificación estructurada
- **3-5 títulos** por ángulo
- **Descripción corta** (~100 palabras, abstract) + **descripción larga** (~250 palabras, CFP)
- **Borrador de feedback**: mensaje listo para enviar para validación de pares (3 formatos: Slack DM, email, publicación en LinkedIn)

**Visualización del CHECKPOINT** (obligatorio antes de la Etapa 5):

```
---
CHECKPOINT : Elección de ángulo + título

Generé 4 archivos:
- talks/{YYYY}-{slug}-angles.md    → {n} ángulos analizados
- talks/{YYYY}-{slug}-titre.md     → {n} opciones de título
- talks/{YYYY}-{slug}-descriptions.md
- talks/{YYYY}-{slug}-feedback-draft.md

Antes de lanzar el script (Etapa 5), necesito tu elección:

1. ¿Qué ángulo eliges? (recomendado: Ángulo {X} — {nombre})
2. ¿Qué título prefieres? (recomendado: "{título}")

También puedes modificar, mezclar o proponer algo diferente.
---
```

**La Etapa 5 no puede comenzar sin confirmación explícita del usuario.**

**Revisa antes de confirmar**:
- Leíste el borrador de feedback y opcionalmente lo enviaste a un par
- El ángulo recomendado puede sostener toda la duración sin repetición
- El título es concreto (sin jerga, sin clickbait)

---

### Etapa 5: Script

**Qué hace**: Construye la charla completa en 5 actos con notas del orador, la especificación de diapositivas y el prompt para Kimi.

| | |
|--|--|
| **Entrada** | summary + concepts + timeline (opcional) + **ángulo + título validados** |
| **Salida** | `{slug}-pitch.md`, `{slug}-slides.md`, `{slug}-kimi-prompt.md` |
| **Herramientas usadas** | Read, Write |
| **Modo** | REX + Concept |

**Tres entregables**:

1. **`pitch.md`**: La narrativa en 5 actos con notas del orador, tiempos, momentos clave. Lo que dices — no lo que lees de las diapositivas.

2. **`slides.md`**: Especificación diapositiva por diapositiva: título, descripción visual, texto clave (≤30 palabras), notas del orador, duración, número de acto. Listo para entregar a un diseñador o pasar a Kimi.

3. **`kimi-prompt.md`**: Prompt completo para [kimi.com](https://kimi.com) — incluye sistema de diseño, paleta de colores, especificaciones de tipografía, contenido completo de diapositivas y marcadores de posición para capturas de pantalla. Listo para copiar y pegar.

**Regla de 1 idea por diapositiva**: Si una diapositiva necesita un "y" para describirse, divídela.

**Revisa antes de continuar**:
- Verificación de tiempos: total ≤ duración + 10% de margen
- Las notas del orador suenan naturales al leerlas en voz alta (prueba esto)
- El prompt de Kimi no tiene ningún `{PLACEHOLDER}` sin completar

---

### Etapa 6: Revision

**Qué hace**: Produce fichas de revisión para durante y después de la charla — navegación rápida por acto, tabla maestra de conceptos, guía de preguntas y respuestas, glosario.

| | |
|--|--|
| **Entrada** | `pitch.md` + `slides.md` + `concepts.md` |
| **Salida** | `{slug}-revision-sheets.md` |
| **Herramientas usadas** | Read, Write |
| **Modo** | REX + Concept |

**Qué contienen las fichas de revisión**:
- **Navegación** con enlaces ancla por acto
- **Desglose por acto**: conceptos clave + métricas + anécdotas + preguntas probables
- **Tabla maestra**: concepto → definición de 1-2 oraciones → URL para compartir
- **Guía de preguntas y respuestas**: 6-10 preguntas probables con respuestas cortas (≤20 seg para decir)
- **Bloque de métricas**: todos los números en un solo lugar
- **Recursos externos**: enlaces mencionados en la charla
- **Glosario**: términos técnicos, máximo 10 palabras cada uno

**Propósito**: Alguien hace una pregunta → encuentra la sección → comparte la URL en 5 segundos.

---

## La Transferencia a Kimi

La Etapa 5 genera `{slug}-kimi-prompt.md` — un prompt completo para [kimi.com](https://kimi.com).

**Qué hacer con él**:
1. Abre el archivo generado
2. Verifica que no quede ningún `{PLACEHOLDER}` (busca en el archivo)
3. Ve a [kimi.com](https://kimi.com) — cuenta gratuita, no se necesita API
4. Inicia una nueva conversación
5. Copia y pega el prompt completo
6. Kimi genera la presentación (PowerPoint o PDF)

**Iterando con Kimi**:
- Después de la primera generación, revisa las diapositivas contra tu especificación en `slides.md`
- Agrega mensajes de seguimiento para ajustes individuales: "Diapositiva 7: hacer el número más grande, eliminar la lista de viñetas"
- Para capturas de pantalla: reemplaza los marcadores `SCREENSHOT AREA` manualmente después de exportar

**El sistema de diseño** incluido en el template:
- Tema oscuro (#0a0a0a de fondo)
- Acento naranja (#f97316) para números clave y CTAs
- Tipografía Inter/SF Pro
- Máximo 30 palabras por diapositiva, números como protagonistas
- Ratio de contraste WCAG AA (seguro para proyector)

**¿Por qué Kimi?** Al momento de escribir esto, Kimi produce presentaciones de conferencia de mayor calidad a partir de prompts detallados que la mayoría de alternativas. El template está optimizado para Kimi pero el sistema de diseño y la estructura de diapositivas funcionan con cualquier herramienta de presentación con IA.

---

## Checkpoints Humanos en el Flujo

El pipeline tiene dos checkpoints humanos:

### Checkpoint 1: Recolección de metadatos en la Etapa 1

Si los metadatos de la charla (slug, evento, fecha, duración, audiencia, modo) no se proporcionan de entrada, la Etapa 1 usa `AskUserQuestion` para recopilarlos antes de proceder. Esto evita generar un resumen que descartarías.

### Checkpoint 2: Etapa 4 — Selección de Ángulo + Título (obligatorio)

Esta es la puerta crítica del pipeline. La Etapa 5 no puede comenzar sin una elección humana explícita.

**Por qué importa**: El ángulo y el título determinan todo lo que sigue — la estructura en 5 actos, qué conceptos se destacan, el tono del prompt de Kimi. Una elección automatizada aquí produciría una charla genérica. Esta es la única decisión que debe ser tuya.

**Qué hacer en el checkpoint**:
1. Lee `angles.md` — no te lo saltes, la recomendación puede estar equivocada para tu contexto
2. Opcionalmente envía `feedback-draft.md` a un par de confianza (toma 10 minutos, ahorra 2 horas de retrabajo)
3. Responde con tu elección (puede ser la recomendación, una modificación, o algo completamente diferente)

---

## Adaptando el Pipeline

### Lightning talk (10-15 min)

- Mantén las Etapas 1, 3, 4, 5 — omite la Etapa 2 incluso en modo REX
- En la Etapa 3: limita a 8-10 conceptos (filtra despiadadamente solo HIGH)
- En la Etapa 4: genera máximo 2 ángulos
- En la Etapa 5: apunta a ~8-10 diapositivas, ~2 min/diapositiva
- Omite la Etapa 6 (no es necesaria para formato corto)

### Charla de 45 minutos

- Pipeline completo, todas las etapas
- En la Etapa 3: apunta a 25-35 conceptos (te da suficiente para llenar 5 actos sólidos)
- En la Etapa 5: 20-25 diapositivas, permite un promedio de 3 min/diapositiva
- La Etapa 6 se vuelve crítica (las preguntas y respuestas duran 10-15 min)

### Workshop (90+ min)

- Ejecuta el pipeline hasta la Etapa 4
- En la Etapa 5: reemplaza slides.md con una especificación de actividades (ejercicios, tiempos, grupos de trabajo)
- La sección del prompt de Kimi se vuelve opcional (menos relevante para materiales de workshop)

### Sin repositorio git disponible (REX sin código)

- Usa el modo `--rex` si tienes métricas de otras fuentes (analytics, dashboards, reportes de incidentes)
- En la Etapa 2: reemplaza los comandos git con recolección manual de datos de esas fuentes
- Sé más estricto con las fuentes — las métricas "no verificadas" no sobreviven a la charla

---

## Ejemplo del Mundo Real

**Charla**: "Dev with AI" REX — Cómo enviamos un proyecto complejo en 7 meses con herramientas de IA

**Modo**: REX
**Evento**: DevWithAI Lyon, Febrero 2026
**Duración**: 30 minutos
**Material fuente**: artículo de 12,000 palabras en `.mdx`

**Archivos generados (16 en total)**:

```
talks/2026-devwithai-summary.md              (Etapa 1)
talks/2026-devwithai-git-archaeology.md      (Etapa 2)
talks/2026-devwithai-changelog-analysis.md   (Etapa 2)
talks/2026-devwithai-timeline.md             (Etapa 2)
talks/2026-devwithai-concepts.md             (Etapa 3)
talks/2026-devwithai-concepts-enriched.md    (Etapa 3)
talks/2026-devwithai-angles.md               (Etapa 4)
talks/2026-devwithai-titre.md                (Etapa 4)
talks/2026-devwithai-descriptions.md         (Etapa 4)
talks/2026-devwithai-feedback-draft.md       (Etapa 4)
talks/2026-devwithai-pitch.md                (Etapa 5)
talks/2026-devwithai-slides.md               (Etapa 5)
talks/2026-devwithai-kimi-prompt.md          (Etapa 5)
talks/2026-devwithai-revision-sheets.md      (Etapa 6)
```

**Métricas clave descubiertas en la Etapa 2**:
- 1,200 commits en 7 meses (verificados por `git log`)
- 3 contribuidores principales
- 97% de reducción de tráfico después de una migración específica (obtenido del CHANGELOG v1.1.0)
- Pico de velocidad en el mes 4 (2x el ritmo normal)

**Ángulo elegido** (de 3 generados): "El viaje del constructor" — ángulo REX que muestra cómo es realmente construir con herramientas de IA durante meses, no una demo de características

**Salida de Kimi**: Presentación con tema oscuro, 20 diapositivas, diseño con números como protagonistas, generada en ~90 segundos

---

## Errores Comunes

### Métricas sin fuentes

La Etapa 1 extrae métricas pero no las verifica. La Etapa 2 verifica. Si estás en modo Concept, cualquier métrica que menciones en la charla debe tener fuente explícita en tu resumen — o eliminarla. Las audiencias preguntan "¿de dónde sacaste ese número?" y "lo busqué" no es una respuesta.

### Diapositivas sobrecargadas

El prompt de Kimi aplica 30 palabras por diapositiva, pero el pitch.md que escribes en la Etapa 5 puede desviarse hacia listas de viñetas. Prueba la regla de 1 idea por diapositiva: si necesitas "y" para describir el contenido de la diapositiva, divídela.

### Saltarse el CHECKPOINT

Ejecutar la Etapa 5 sin un ángulo + título validados produce un guión técnicamente correcto para la charla equivocada. La recomendación de la Etapa 4 es un buen punto de partida, no una respuesta final — tu conocimiento de la audiencia importa.

### Enviar el borrador de feedback demasiado tarde

El borrador de feedback se genera en la Etapa 4, antes de que exista el guión. Eso es intencional — el feedback de pares en la etapa de ángulo/título es accionable. El feedback sobre un guión terminado mayormente genera arrepentimiento.

### Notas del orador genéricas

Las notas del orador en `pitch.md` deberían leerse como habla natural. Si te descubres escribiendo "en esta diapositiva, discutimos...", reescríbelo como lo que realmente dirías al salón. El prompt de Kimi copia estas notas — necesitan ser conversacionales.

---

## Patrones de Diseño Demostrados

Este pipeline es interesante desde la perspectiva de Claude Code porque demuestra varios patrones avanzados en un sistema coherente.

### Encadenamiento de skills con estado basado en archivos

Cada etapa escribe archivos que la siguiente etapa lee. El estado persiste entre invocaciones de skills a través del sistema de archivos — sin acoplamiento en memoria. Puedes ejecutar la Etapa 3 una semana después de la Etapa 2 sin perder contexto.

```
Etapa 1 → escribe {slug}-summary.md
Etapa 2 → lee {slug}-summary.md → escribe 3 archivos nuevos
Etapa 3 → lee summary + timeline → escribe 2 archivos nuevos
...
```

### Alcance de permisos de herramientas

La Etapa 2 es la única que necesita Bash (para comandos git). Todas las demás etapas son solo Read + Write. Esto es intencional — la huella mínima para cada etapa significa menos superficie para errores.

```yaml
# Solo Etapa 2
allowed-tools:
  - Write
  - Read
  - Bash
```

### Puertas humanas en el flujo

La Etapa 4 usa `AskUserQuestion` para presentar el CHECKPOINT — no como conveniencia, sino como requisito estructural. El skill no procede a la Etapa 5 sin una respuesta humana explícita. Este es el patrón de "Claude propone, el humano decide."

### Transferencia de IA a IA

La Etapa 5 genera un prompt para un segundo sistema de IA (Kimi). Claude no genera diapositivas directamente — genera la especificación que otra IA ejecuta. Este patrón te permite combinar fortalezas: Claude para razonamiento narrativo estructurado, Kimi para generación visual de presentaciones.

```
Claude (Etapa 5) → kimi-prompt.md → Kimi.com → slides.pptx
```

### Dos modos de ejecución con omisión condicional de etapas

La bandera `--rex` / `--concept` controla qué etapas se ejecutan. La Etapa 2 se omite automáticamente en modo Concept. El orquestador (`/talk-pipeline`) maneja el enrutamiento — los skills individuales de cada etapa son agnósticos al modo.

---

## Ver También

- **Templates de skills**: [`examples/skills/talk-pipeline/`](../../examples/skills/talk-pipeline/)
- **Flujo de trabajo de generación de PDF**: [`guide/workflows/pdf-generation.md`](./pdf-generation.md) — para generar materiales impresos del contenido de la charla
- **Flujo de trabajo Spec-First**: [`guide/workflows/spec-first.md`](./spec-first.md) — patrón complementario para trabajo estructurado con Claude
- **Referencia de estructura de skills**: [`examples/skills/skill-creator/SKILL.md`](../../examples/skills/skill-creator/SKILL.md)

---

**Última actualización**: Febrero 2026
