# Plantilla de LinkedIn

Objetivo: ~1300 caracteres. Estructura: gancho + contexto + viñetas + CTA + hashtags.

## Plantilla FR

```
{hook_line_fr}

{context_line_fr}

{bullet_1_fr}
{bullet_2_fr}
{bullet_3_fr}

{cta_fr}

#ClaudeCode #CodingWithAI #DeveloperTools
```

## Plantilla EN

```
{hook_line_en}

{context_line_en}

{bullet_1_en}
{bullet_2_en}
{bullet_3_en}

{cta_en}

#ClaudeCode #CodingWithAI #DeveloperTools
```

## Reglas de campos

### hook_line (1 línea, máx 150 caracteres)

El destacado con mayor puntuación, transformado a valor para el usuario. Puede incluir 0-1 emoji.

| Patrón | Ejemplo FR | Ejemplo EN |
|--------|------------|------------|
| Liderado por número | `30 nouvelles questions quiz pour tester vos connaissances Claude Code` | `30 new quiz questions to test your Claude Code knowledge` |
| Pregunta | `Vous apprenez mieux en visuel ? 4 nouveaux diagrammes ASCII` | `Visual learner? 4 new ASCII diagrams just added` |
| Liderado por fuente | `Pat Cullen partage son workflow de code review multi-agent` | `Pat Cullen shares his multi-agent code review workflow` |

### context_line (1-2 líneas, máx 200 caracteres)

Referencia de versión + qué cambió a alto nivel.

```
FR: "Guide v3.20.5 - mise a jour de la reference visuelle."
EN: "Guide v3.20.5 - visual reference update."
```

Para modo semanal:
```
FR: "N releases cette semaine dans le Claude Code Ultimate Guide."
EN: "N releases this week in the Claude Code Ultimate Guide."
```

### bullets (3 elementos, cada uno máx 200 caracteres)

Los 3 principales destacados por puntuación. Cada uno comienza con un emoji relevante (máx 1 por viñeta).

```
FR:
- [emoji] [Destacado transformado en forma vous]
- [emoji] [Destacado transformado en forma vous]
- [emoji] [Destacado transformado en forma vous]

EN:
- [emoji] [Transformed highlight, direct "you" address]
- [emoji] [Transformed highlight, direct "you" address]
- [emoji] [Transformed highlight, direct "you" address]
```

### cta (1 línea, máx 150 caracteres)

Declaración de valor suave o pregunta genuina. Enlaza al sitio landing.

```
FR: "Guide complet disponible en open source : {landing_url}"
EN: "Full guide available open source: {landing_url}"
```

### hashtags (1 línea, exactamente 3)

Fijos: `#ClaudeCode #CodingWithAI #DeveloperTools`

Agregar 1 etiqueta específica del tema si es claramente relevante: `#CodeReview`, `#Security`, `#TDD`

## Restricciones

- Publicación total: 1100-1500 caracteres
- Presupuesto de emojis: 3-4 total (0-1 gancho, 1 por viñeta, 0-1 CTA)
- Sin palabras exageradas (ver tone-guidelines.md)
- FR: vouvoiement
- EN: American English
