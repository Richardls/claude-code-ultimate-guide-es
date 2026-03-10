# Plantilla de Slack

Compacta, escaneable, rica en emojis. Lista para pegar.

## Plantilla FR

```
:newspaper: *{title_fr}*

{highlights_fr}

:link: {link}
```

## Plantilla EN

```
:newspaper: *{title_en}*

{highlights_en}

:link: {link}
```

## Reglas de campos

### title (máx 60 caracteres)

```
FR: "Guide v3.20.5 - Reference visuelle"
EN: "Guide v3.20.5 - Visual reference"

FR: "Recap semaine : 4 releases"
EN: "Week recap: 4 releases"
```

### highlights (3-5 líneas)

Cada línea: emoji de Slack + descripción corta. Sin negritas en el texto de las viñetas.

```
FR:
:art: 4 nouveaux diagrammes ASCII (TDD, UVAL, securite, incidents)
:brain: 30 nouvelles questions quiz (257 total)
:shield: Guide sandbox isolation Docker
:mag: 9 patterns avances identifies via claudelog.com

EN:
:art: 4 new ASCII diagrams (TDD, UVAL, security, incidents)
:brain: 30 new quiz questions (257 total)
:shield: Docker sandbox isolation guide
:mag: 9 advanced patterns identified via claudelog.com
```

### link

URL del repo en GitHub.

## Referencia de emojis de Slack

Usa emojis estándar de Slack que se rendericen en todos los workspaces:

| Emoji | Código | Usar para |
|-------|--------|-----------|
| :newspaper: | `:newspaper:` | Marcador de título |
| :art: | `:art:` | Contenido visual, diagramas, UI |
| :brain: | `:brain:` | Quiz, aprendizaje, conocimiento |
| :shield: | `:shield:` | Contenido de seguridad |
| :mag: | `:mag:` | Investigación, análisis, inteligencia competitiva |
| :wrench: | `:wrench:` | Herramientas, workflows, configuración |
| :books: | `:books:` | Nuevas guías, documentación |
| :chart_with_upwards_trend: | `:chart_with_upwards_trend:` | Métricas de crecimiento |
| :white_check_mark: | `:white_check_mark:` | Correcciones, arreglos |
| :link: | `:link:` | Marcador de enlace |
| :arrow_right: | `:arrow_right:` | Indicador de crecimiento (X -> Y) |

## Restricciones

- Máximo 500 caracteres en total
- Presupuesto de emojis: 4-6 (1 título + 1 por destacado + 1 enlace)
- Sin palabras exageradas
- FR: tutoiement
- EN: American English
- Enlace único (GitHub)
- Sin hashtags (no es convención de Slack)
- Usar formato de Slack: `*bold*`, `_italic_`, códigos `:emoji:`
