---
name: talk-stage5-script
description: Etapa 5 — Pitch de 5 actos con notas del ponente, especificación de diapositivas y prompt de Kimi para generación de diapositivas con IA. Requiere ángulo + título validados de la Etapa 4.
tags: [talk, pipeline, presentation, stage-5, kimi]
allowed-tools:
  - Write
  - Read
---

# Etapa 5 de la charla: Script

Produce la charla completa en 3 entregables: la narrativa de 5 actos con notas del ponente, la especificación de diapositivas y el prompt de Kimi listo para copiar y pegar.

**Prerrequisito**: El usuario ha validado el ángulo + título en el CHECKPOINT de la Etapa 4. No ejecutar esta etapa sin esa confirmación.

## Cuándo usar este skill

- Después de que se confirme el CHECKPOINT de la Etapa 4
- Cuando tienes un ángulo + título validados
- Para producir el script completo y la especificación de diapositivas

## Qué hace este skill

1. **Verifica las entradas** -- todos los archivos de etapas anteriores + confirmación de ángulo/título
2. **Carga la plantilla de Kimi** -- desde `templates/kimi-prompt-template.md`
3. **Construye el pitch** -- estructura de 5 actos con notas del ponente y cronometraje
4. **Construye la especificación de diapositivas** -- diapositiva por diapositiva con visual, texto, notas
5. **Genera el prompt de Kimi** -- completa la plantilla con el contenido de la charla
6. **Guarda 3 archivos**

## Entrada

- `talks/{YYYY}-{slug}-summary.md`
- `talks/{YYYY}-{slug}-concepts.md`
- `talks/{YYYY}-{slug}-angles.md`
- `talks/{YYYY}-{slug}-titre.md`
- `talks/{YYYY}-{slug}-timeline.md` (opcional -- enriquece las notas del ponente)
- **Ángulo elegido + título elegido** (confirmación explícita del usuario de la Etapa 4)

## Salida

- `talks/{YYYY}-{slug}-pitch.md`
- `talks/{YYYY}-{slug}-slides.md`
- `talks/{YYYY}-{slug}-kimi-prompt.md`

## Formato de pitch.md

```markdown
# Pitch — {title}

**Event**: {event} | **Duration**: {duration} min | **Slides**: ~{n} slides
**Angle**: {selected angle}

---

## Global structure

| Act | Title | Duration | Slides |
|-----|-------|----------|--------|
| 1 | {act title} | {n} min | {n} slides |
...
| Total | | {duration} min | {n} slides |

---

## ACT 1: {TITLE} (Slides 1-{n}, ~{n} min)

{Descripción narrativa del acto en 2-3 oraciones — qué sucede, la emoción que se busca}

---

**Slide {n} — {Slide title}**
- Visual: {descripción visual — simple, precisa}
- Key text: {lo que aparece en pantalla — máx 10 palabras}
- Speaker notes: "{texto exacto para decir — conversacional, natural}"
- Duration: {n} min
- Pause: yes/no | {si sí: por qué, efecto buscado}

---

[Repetir para cada diapositiva del acto]

---

[Actos 2, 3, 4, 5 — misma estructura]

---

## Key moments (must not be rushed)

| Moment | Slide | What happens | Technique |
|--------|-------|-------------|-----------|
| {moment} | {n} | {descripción} | Pause / Number / Anecdote |

---

## Timing check

| Act | Planned | Buffer | Total |
|-----|---------|--------|-------|
| ACT 1 | {n} min | 30s | {n} min |
...
| **Total** | **{n} min** | **{n} min** | **{n} min** |

Q&A planned: {n} min
```

## Formato de slides.md

Especificación diapositiva por diapositiva, lista para entregar a un diseñador o pasar a Kimi.

```markdown
# Slides Spec — {title}

**Total**: {n} slides | **Event**: {event} | **Date**: {date}

---

### SLIDE 1 — Title Slide

- **Main title**: {title}
- **Subtitle**: {subtitle or tagline}
- **Speaker**: {name}
- **Event**: {event} — {date}
- **Visual**: {descripción del fondo — textura, imagen, ambiente}
- **Speaker notes**: "{text}"
- **Duration**: {n} sec

---

### SLIDE {n} — {Slide title}

- **Title**: {title}
- **Visual**: {descripción visual precisa}
  - Type: {bar chart / timeline / diagram / big number / comparison table / screenshot placeholder}
  - Data: {valores específicos si es gráfico}
- **Key text**: {lo que aparece — máx 30 palabras en total}
- **Metrics displayed**: {números si es diapositiva de métricas}
- **Speaker notes**: "{texto exacto}"
- **Duration**: {n} min
- **Act**: {número de acto}

---

[Repetir para cada diapositiva]

---

## Screenshots to capture

| Slide | Screenshot | Source | Status |
|-------|-----------|--------|--------|
| {n} | {descripción} | {tool/URL} | To capture / Available |
```

## kimi-prompt.md

Completa la plantilla en `templates/kimi-prompt-template.md` con el contenido de la charla.

Secciones requeridas para completar:
- Título completo y subtítulo
- Nombre del ponente + evento + fecha + duración + idioma + cantidad de diapositivas
- Requisitos de diseño (ajustar paleta de colores si es diferente al predeterminado)
- Estructura del contenido de diapositivas (sección por sección, los 5 actos)
- Placeholders de capturas de pantalla (diapositivas que esperan capturas reales)
- Referencia de tono (adaptar al estilo de la charla)

**Verificar que no quede ningún `{PLACEHOLDER}` en el archivo final** antes de entregarlo al usuario.

## Reglas de construcción del script

- **1 idea por diapositiva** -- nunca más, nunca menos
- **Notas del ponente = lo que dices, no lo que lees** -- diapositivas mínimas, notas conversacionales
- **Los números son los protagonistas** -- las métricas aparecen grandes y solas en su diapositiva
- **Anécdotas > explicaciones** -- "un martes por la mañana, 3 bugs..." > "git worktrees permiten el paralelismo"
- **Transiciones explícitas** -- anotar el vínculo entre cada acto en las notas
- **Cronometraje realista** -- agregar 10% de buffer total (las diapositivas siempre se extienden)

## Anti-patrones

- Diapositivas cargadas de viñetas (nunca más de 5 palabras por línea)
- Notas del ponente en jerga técnica (léelas en voz alta para validar)
- Prompt de Kimi vago ("haz que se vea bonito") -- cada diapositiva debe ser precisa
- Omitir placeholders de capturas del prompt de Kimi
- Generar más diapositivas de las que la duración permite (2-3 min/diapositiva para REX)

## Lista de verificación de validación

- [ ] El pitch cubre 5 actos con cronometraje coherente (+/-10% de la duración objetivo)
- [ ] Cada diapositiva tiene visual + texto + notas del ponente
- [ ] Momentos clave identificados (pausas, punchlines, transiciones)
- [ ] Especificación de diapositivas lista para entregar a un diseñador
- [ ] Prompt de Kimi completo (todas las secciones de la plantilla completadas)
- [ ] Capturas de pantalla a tomar listadas con su fuente
- [ ] Ningún `{PLACEHOLDER}` restante en kimi-prompt.md
- [ ] 3 archivos guardados

## Uso del prompt de Kimi

1. Abre `{slug}-kimi-prompt.md`
2. Verifica que no quede ningún `{PLACEHOLDER}` (busca en el archivo)
3. Ve a [kimi.com](https://kimi.com) -- cuenta gratuita, no necesita API
4. Inicia una nueva conversación
5. Copia y pega el prompt completo
6. Kimi genera la presentación

Para refinamiento iterativo: agrega mensajes de seguimiento dirigidos a diapositivas específicas. "Slide 7: haz el número más grande, elimina la lista de viñetas."

## Consejos

- Las notas del ponente son el corazón de esta etapa -- son lo que distingue una buena charla de un buen deck de diapositivas
- La plantilla de Kimi incluye un sistema de diseño oscuro con colores de acento naranja. Adapta `Color Palette` en la plantilla si tu marca tiene colores diferentes
- Genera más diapositivas de las necesarias en la primera pasada, luego recorta -- es más fácil que escribir desde cero

## Plantillas

- Prompt de Kimi: [`templates/kimi-prompt-template.md`](templates/kimi-prompt-template.md)

## Relacionados

- [Etapa 4: Position](../stage-4-position/SKILL.md) -- prerrequisito (CHECKPOINT requerido)
- [Etapa 6: Revision](../stage-6-revision/SKILL.md) -- lee pitch + slides
- [Orquestador](../orchestrator/SKILL.md)
