# Plantilla de Twitter/X

Dos modos: tweet individual (280 caracteres) o hilo (2-3 tweets).

## Tweet individual

Usar cuando: 1-2 destacados, actualización de versión simple.

### Plantilla FR

```
{hook_line_fr}

{highlight_fr}

{link}
```

### Plantilla EN

```
{hook_line_en}

{highlight_en}

{link}
```

### Reglas

- Máximo 280 caracteres en total (incluyendo enlace)
- Máximo 2 emojis
- Enlace al repo de GitHub
- FR: tutoiement
- EN: dirección directa

## Hilo (2-3 tweets)

Usar cuando: 3+ destacados, versión/semana con mucho contenido.

### Plantilla FR

```
Tweet 1/N:
{hook_line_fr}

{context_fr}

Thread [down_arrow]

---

Tweet 2/N:
{highlight_1_fr}
{highlight_2_fr}

---

Tweet 3/N (opcional):
{highlight_3_fr}

{cta_fr}
{link}
```

### Plantilla EN

```
Tweet 1/N:
{hook_line_en}

{context_en}

Thread [down_arrow]

---

Tweet 2/N:
{highlight_1_en}
{highlight_2_en}

---

Tweet 3/N (optional):
{highlight_3_en}

{cta_en}
{link}
```

## Reglas de campos

### hook_line (máx 100 caracteres)

Forma más corta del destacado principal. Debe caber en el primer tweet con contexto.

| Patrón | FR | EN |
|--------|-----|-----|
| Liderado por número | `30 nouvelles questions quiz Claude Code` | `30 new Claude Code quiz questions` |
| Directo | `Nouveau guide : sandbox isolation Docker` | `New guide: Docker sandbox isolation` |

### context (máx 80 caracteres)

```
FR: "Guide v3.20.5 vient de sortir"
EN: "Guide v3.20.5 just dropped"
```

### highlights (máx 120 caracteres cada uno)

Entradas transformadas, una por línea. Sin viñetas (usar saltos de línea).

```
FR: "4 diagrammes ASCII pour TDD, UVAL, securite"
EN: "4 ASCII diagrams for TDD, UVAL, security"
```

### cta (máx 60 caracteres)

```
FR: "Tout est open source"
EN: "All open source"
```

### link

URL del repo en GitHub. Cuenta para el límite de 280 caracteres (23 caracteres para t.co).

## Decisión: Individual vs Hilo

| Condición | Formato |
|-----------|---------|
| 1-2 destacados, todos caben en 280 caracteres | Tweet individual |
| 3+ destacados o contenido rico | Hilo (2-3 tweets) |
| Semana con múltiples versiones | Hilo |
| Solo cambios de mantenimiento | Tweet individual (u omitir) |

## Restricciones

- Cada tweet: máximo 280 caracteres
- Presupuesto de emojis: 2 en total a lo largo del hilo
- Sin palabras exageradas
- FR: tutoiement
- EN: American English
- Máximo del hilo: 3 tweets (no 5+)
