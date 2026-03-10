---
name: pdf-generator
description: Genera PDFs profesionales usando el stack Quarto/Typst con plantilla de diseño moderno
version: 1.0.0
---

# Skill de Generación de PDF

Genera PDFs profesionales con tipografía moderna usando Quarto + Typst.

## Propósito del Skill

Este skill asiste con:
- Configuración de proyectos Quarto/Typst
- Creación de plantillas de documentos
- Generación de PDFs desde Markdown
- Solución de problemas de renderizado
- Personalización de sistemas de diseño

## Stack

| Herramienta | Versión | Rol |
|------|---------|------|
| **Quarto** | ≥1.4.0 | Motor de renderizado de documentos |
| **Typst** | 0.13.0 | Tipografía moderna (integrado) |
| **Pandoc** | 3.x | Conversión de Markdown (integrado) |

### Pipeline de generación

```
  FUENTE              HERRAMIENTA     TEMPLATE              SALIDA
  ──────              ─────           ────────              ──────

  .qmd  ──────────► Quarto ────► --to whitepaper-typst ──► Typst 0.13 ──► .pdf ✅
  (Markdown           │           (_extensions/               (~270K–1.7M,
  + YAML)             │            typst-template.typ)         estilizado)
                      │
                      └──────► --to epub ──► Pandoc ──────────────────► .epub
                                             + epub-styles.css

  ⚠️  --to pdf (sin template) → PDF pequeño, sin estilo → Siempre preferir --to whitepaper-typst
```

### Formatos disponibles

```
  ┌──────────────────────┬────────────────────────┬──────────────────┐
  │ Formato              │ Comando                │ Salida           │
  ├──────────────────────┼────────────────────────┼──────────────────┤
  │ PDF estilizado ✅    │ --to whitepaper-typst  │ ~270K–1.7M       │
  │ PDF estándar ❌      │ --to pdf               │ ~80-190K, crudo  │
  │ EPUB                 │ --to epub              │ epub-output/     │
  └──────────────────────┴────────────────────────┴──────────────────┘
```

## Inicio Rápido

### Instalación

```bash
# macOS
brew install quarto

# Linux
wget https://github.com/quarto-dev/quarto-cli/releases/download/v1.4.555/quarto-1.4.555-linux-amd64.deb
sudo dpkg -i quarto-1.4.555-linux-amd64.deb

# Windows
winget install Posit.Quarto
```

### Generar PDF

```bash
# Archivo individual
quarto render document.qmd

# Todos los archivos
quarto render *.qmd

# Vista previa con recarga en caliente
quarto preview document.qmd
```

## Plantilla de Frontmatter YAML

```yaml
---
title: "Título del Documento"
subtitle: "Subtítulo opcional"
author: "Nombre del Autor"
date: 2026-01-17
date-format: "MMMM YYYY"
format:
  typst:
    toc: true
    toc-depth: 2
    section-numbering: "1.1"
lang: en
---
```

### Parámetros Disponibles

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `title` | string | Título principal (página de portada) |
| `subtitle` | string | Subtítulo opcional |
| `author` | string | Autor(es) |
| `date` | date | Formato ISO (YYYY-MM-DD) |
| `date-format` | string | Formato de visualización (`MMMM YYYY`) |
| `toc` | boolean | Mostrar tabla de contenidos |
| `toc-depth` | number | Profundidad del TOC (1-3) |
| `section-numbering` | string | Formato (`1.1`, `1.a`) |
| `lang` | string | Idioma (`fr`, `en`) |

## Estructura del Proyecto

```
project/
├── _extensions/
│   └── custom-template/
│       ├── _extension.yml      # Metadatos de extensión
│       ├── typst-template.typ  # Plantilla principal
│       └── typst-show.typ      # Puente Quarto → Typst
├── document.qmd                # Archivo fuente
└── document.pdf                # Salida generada
```

## Sintaxis Markdown

### Saltos de Página

```markdown
{{< pagebreak >}}
```

### Bloques de Código

Bloques con cercas estándar con resaltado de sintaxis:

````markdown
```bash
npm install
```
````

### Tablas

```markdown
| Columna A | Columna B |
|----------|----------|
| Valor 1  | Valor 2  |
```

### Imágenes

```markdown
![Leyenda](path/to/image.png){width=50%}
```

## Plantilla Personalizada

### Configuración de Extensión

Crea `_extensions/mytemplate/_extension.yml`:

```yaml
title: My Template
author: Your Name
version: 1.0.0
contributes:
  formats:
    typst:
      template: typst-template.typ
      template-partials:
        - typst-show.typ
```

### Sistema de Diseño (Typst)

```typst
// Colores (paleta Slate + Indigo)
#let primary = rgb("#0f172a")      // Slate 900 - títulos
#let secondary = rgb("#334155")    // Slate 700 - subtítulos
#let accent = rgb("#6366f1")       // Indigo 500 - acentos
#let muted = rgb("#64748b")        // Slate 500 - metadatos
#let light-bg = rgb("#f8fafc")     // Slate 50 - fondo de código
#let border-light = rgb("#e2e8f0") // Slate 200 - bordes
```

### Tipografía

```typst
#set text(
  font: ("Inter", "Helvetica Neue", "Arial"),
  size: 11pt,
)

#set par(
  leading: 0.75em,
  justify: true,
)

// Bloques de código
#show raw.where(block: true): it => {
  block(
    fill: light-bg,
    stroke: (left: 3pt + accent),
    inset: 10pt,
    radius: 4pt,
    it,
  )
}
```

### Cajas de Llamada

```typst
#let info(title: "Note", body) = {
  block(
    fill: rgb("#E0F2FE"),
    stroke: (left: 3pt + rgb("#0284C7")),
    inset: 12pt,
    [*#title*: #body]
  )
}

#let warning(title: "Warning", body) = {
  block(
    fill: rgb("#FEF3C7"),
    stroke: (left: 3pt + rgb("#D97706")),
    inset: 12pt,
    [*#title*: #body]
  )
}

#let success(title: "Success", body) = {
  block(
    fill: rgb("#DCFCE7"),
    stroke: (left: 3pt + rgb("#16A34A")),
    inset: 12pt,
    [*#title*: #body]
  )
}

#let danger(title: "Danger", body) = {
  block(
    fill: rgb("#FEE2E2"),
    stroke: (left: 3pt + rgb("#DC2626")),
    inset: 12pt,
    [*#title*: #body]
  )
}
```

## Solución de Problemas

### Validación Rápida

```bash
# Verificar versión de Quarto
quarto --version  # >= 1.4.0

# Verificar que la extensión existe
ls _extensions/*/

# Validar pares de bloques de código (deben ser pares)
grep -c '^```' document.qmd

# Verificar codificación
file -i document.qmd  # Debe mostrar utf-8
```

### Problemas Comunes

| Problema | Causa | Solución |
|-------|-------|-----|
| Bloques de código anidados se rompen | ` ``` ` interior cierra el exterior | Usa 4+ backticks para el exterior |
| Tablas se renderizan como código | ` ``` ` sin cerrar arriba | Verifica la cantidad de delimitadores |
| Extensión no encontrada | Directorio incorrecto | Verifica la ruta `_extensions/` |
| Advertencias de fuentes | Fuentes no instaladas | Normal; usa alternativas |
| Caracteres rotos | Codificación incorrecta | Convierte a UTF-8 |

### Bloques de Código Anidados

Usa más backticks para el bloque exterior:

`````markdown
````markdown
# Este es el bloque exterior

```bash
echo "Esto está anidado"
```

El exterior continúa...
````
`````

### Script de Validación

```bash
#!/bin/bash
for f in *.qmd; do
  count=$(grep -c '^```' "$f")
  if [ $((count % 2)) -ne 0 ]; then
    echo "ERROR: $f tiene cantidad impar ($count)"
  fi
done
```

### Pipeline de Validación Completo

```bash
#!/bin/bash
# validate-qmd.sh

echo "=== Validando archivos QMD ==="
errors=0

for f in *.qmd; do
  # Verificar pares de bloques de código
  count=$(grep -c '^```' "$f")
  if [ $((count % 2)) -ne 0 ]; then
    echo "ERROR: $f - cantidad impar de bloques de código ($count)"
    ((errors++))
  fi

  # Verificar UTF-8
  encoding=$(file -i "$f" | grep -o 'charset=[^;]*')
  if [[ "$encoding" != *"utf-8"* ]]; then
    echo "ADVERTENCIA: $f - la codificación es $encoding"
  fi
done

echo "=== Validación completa: $errors errores ==="
exit $errors
```

## Ejemplos de Casos de Uso

### Documentación Técnica

```yaml
---
title: "API Reference"
subtitle: "v2.0"
author: "Engineering Team"
date: 2026-01-17
format:
  typst:
    toc: true
    toc-depth: 3
---

# Authentication

Todas las solicitudes requieren una clave API...
```

### Serie de Whitepapers

```yaml
---
title: "Security Best Practices"
series: "Engineering Whitepapers"
wp-number: "03"
author: "Security Team"
date: 2026-01-17
format:
  whitepaper-typst:
    toc: true
---
```

### Reporte Interno

```yaml
---
title: "Q1 Performance Report"
author: "Analytics Team"
date: 2026-01-17
date-format: "Q1 YYYY"
format:
  typst:
    toc: false
---
```

## Recursos

- [Documentación de Quarto](https://quarto.org/docs/guide/)
- [Documentación de Typst](https://typst.app/docs/)
- [Guía de Quarto + Typst](https://quarto.org/docs/output-formats/typst.html)
- [Guía de Flujo de Trabajo](../../guide/workflows/pdf-generation.md)
