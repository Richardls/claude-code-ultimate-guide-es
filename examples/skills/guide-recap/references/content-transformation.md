# Transformación de contenido

Mapea el lenguaje técnico del CHANGELOG a valor social orientado al usuario. Aplica las reglas de tone-guidelines.md a todas las salidas.

## Principio de transformación

```
Hecho técnico (CHANGELOG) -> Beneficio para el usuario (publicación social)
```

Nunca inventes beneficios. Cada transformación debe rastrearse hasta una línea concreta del CHANGELOG.

## Tabla de mapeo

### Contenido nuevo

| Técnico (CHANGELOG) | Social (valor para el usuario) |
|---|---|
| `N new ASCII diagrams (X -> Y total)` | `Visual learner? N new diagrams for [topics]` |
| `N New Quiz Questions (X -> Y total)` | `Test your Claude Code knowledge: N new questions covering [top categories]` |
| `New [guide-name].md (N lines)` | `New guide: [topic in plain language]` |
| `New section: [Section Name] (~N lines)` | `[What you can now learn/do]: [plain description]` |
| `New workflow: [name]` | `Step-by-step: how to [action] with Claude Code` |
| `Enhanced [command/agent] (+N lines)` | `[Command] now supports [new capability]` |
| `N new entries in reference.yaml` | Omitir (indexación interna, sin valor para el usuario) |

### Investigación y fuentes

| Técnico (CHANGELOG) | Social (valor para el usuario) |
|---|---|
| `Score: 5/5 - [Source]` | `Critical finding from [Author]: [key insight]` |
| `Score: 4/5 - [Source]` | `From [Author]'s research: [practical takeaway]` |
| `Score: 3/5 - [Source]` | `[Author] confirms: [relevant finding]` |
| `Source: [URL] ([Author], [Date])` | `Based on [Author]'s work` |
| `Competitive Analysis: N Gaps from [source]` | `N advanced patterns identified: [top 2-3 names]` |
| `Resource evaluation: [file]` | Omitir (proceso interno, no orientado al usuario) |
| `Fact-checked: N/N claims verified` | Se puede mencionar como señal de credibilidad: `All N claims verified` |

### Métricas de crecimiento

| Técnico (CHANGELOG) | Social (valor para el usuario) |
|---|---|
| `Guide line count: X -> Y (+N lines)` | `+N lines of documentation added this [week/version]` |
| `X -> Y total [items]` | `Now Y [items] (was X)` |
| `+N lines: X -> Y` | `[Feature] expanded with N lines of [content type]` |

### Correcciones y cambios

| Técnico (CHANGELOG) | Social (valor para el usuario) |
|---|---|
| `Fixed [technical issue]` | `Corrected: [what users see fixed]` |
| `[File]: Updated [field] (X -> Y)` | Omitir a menos que sea un cambio visible para el usuario |
| `Landing synced` | Omitir (infraestructura) |
| `Badge updated` | Omitir (infraestructura) |

### Mantenimiento (generalmente omitir)

| Técnico (CHANGELOG) | Valor social |
|---|---|
| `README.md: Added [X] to table` | Omitir |
| `Updated counts in [files]` | Omitir |
| `Sync: [description]` | Omitir |
| `reference.yaml: +N entries` | Omitir |
| `CLAUDE.md: [update]` | Omitir |

## Reconocimiento de patrones

### Números a destacar

Cuando una entrada contiene cambios numéricos, extraer y formatear:

```
"30 New Quiz Questions (227 -> 257)"
-> number: 30
-> growth: "227 -> 257"
-> highlight: "30 new questions" o "now 257 questions"

"4 new ASCII diagrams (16 -> 20 total)"
-> number: 4
-> growth: "16 -> 20"
-> highlight: "4 new diagrams" o "now 20 diagrams"

"+522 lines"
-> number: 522
-> highlight: "+522 lines of new content"
```

### Fuentes nombradas a acreditar

Extraer nombres de autores y dar la atribución adecuada:

```
"Pat Cullen's Final Review Gist" -> "From Pat Cullen's production workflow"
"Addy Osmani's 80% Problem"     -> "Based on Addy Osmani's research"
"Shen & Tamkin RCT"             -> "From Shen & Tamkin's study (Anthropic)"
"claudelog.com (InventorBlack)"  -> "Identified via claudelog.com community"
"Jude Gao (Vercel)"             -> "From Vercel's benchmarks (Jude Gao)"
```

### Agrupación por tema

Cuando múltiples entradas comparten un tema, agruparlas:

```
Entradas sobre code review:
- "Multi-Agent PR Review"
- "Enhanced /review-pr command"
- "Enhanced code-reviewer agent"
-> Agrupación: "Code review overhaul: multi-agent workflow, anti-hallucination rules, severity classification"

Entradas sobre seguridad:
- "Docker sandbox isolation"
- "Security 3-Layer Defense diagram"
- "Secret Exposure Timeline diagram"
-> Agrupación: "Security focus: sandbox isolation, defense layers, incident response timeline"
```

## Enmarcado por versión vs semana

### Versión única

```
FR: "Claude Code Ultimate Guide v3.20.5"
EN: "Claude Code Ultimate Guide v3.20.5"
```

### Semana (múltiples versiones)

```
FR: "Cette semaine dans le guide (N releases)"
EN: "This week in the guide (N releases)"
```

### Semana (versión única)

```
FR: "Cette semaine : guide v3.20.5"
EN: "This week: guide v3.20.5"
```
