---
title: "Generación de PDF con Claude Code"
description: "Genera PDFs profesionales usando Claude Code con el stack Quarto y Typst"
tags: [workflow, guide, integration]
---

# Generación de PDF con Claude Code

> **Confianza**: Nivel 2 — Basado en un flujo de trabajo probado en producción con el stack Quarto/Typst.

Genera PDFs profesionales (documentación, whitepapers, reportes) usando Claude Code con tipografía y diseño modernos.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [Cuándo Usar](#cuándo-usar)
3. [Resumen del Stack](#resumen-del-stack)
4. [Configuración](#configuración)
5. [Flujo de Trabajo](#flujo-de-trabajo)
6. [Integración con Claude Code](#integración-con-claude-code)
7. [Personalización](#personalización)
8. [Solución de Problemas](#solución-de-problemas)
9. [Ver También](#ver-también)

---

## TL;DR

```bash
# Instalar
brew install quarto  # macOS

# Generar
quarto render document.qmd  # → document.pdf

# Vista previa
quarto preview document.qmd  # Hot-reload
```

**Stack**: Quarto (orquestación) + Typst (tipografía) + Pandoc (markdown)

---

## Cuándo Usar

| Caso de Uso | Buen Ajuste | Alternativa |
|-------------|-------------|-------------|
| Documentación técnica | ✅ | — |
| Whitepapers / Reportes | ✅ | — |
| Documentación de API | ⚠️ | OpenAPI + Redoc |
| Diapositivas / Presentaciones | ⚠️ | Quarto Revealjs |
| Notas rápidas | ❌ | Markdown simple |
| Edición colaborativa | ❌ | Google Docs, Notion |

**Ideal para**: Contenido técnico extenso que requiere diseño profesional, control de versiones y reproducibilidad.

---

## Resumen del Stack

```
┌─────────────────────────────────────────────────┐
│                Tu archivo .qmd                  │
│         (Markdown + YAML frontmatter)           │
└─────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│                    Quarto                       │
│         (Motor de renderizado de documentos)    │
│         • Procesa metadatos YAML                │
│         • Maneja extensiones                    │
│         • Gestiona formatos de salida           │
└─────────────────────────────────────────────────┘
                        │
          ┌─────────────┴─────────────┐
          ▼                           ▼
┌─────────────────────┐    ┌─────────────────────┐
│       Pandoc        │    │       Typst         │
│   (MD → AST → ?)    │    │  (Tipografía/PDF)   │
│  • Parser Markdown  │    │  • Motor moderno    │
│  • Transformaciones │    │  • Compilación      │
│    AST              │    │    rápida           │
│  • Puentes de       │    │  • Sin necesidad    │
│    formato          │    │    de LaTeX         │
└─────────────────────┘    └─────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│                  document.pdf                   │
│        (Salida con tipografía profesional)      │
└─────────────────────────────────────────────────┘
```

### Formatos de Salida y Comandos

```
  FORMATO               COMANDO                       SALIDA
  ──────                ────────                      ──────

  PDF estándar    →  quarto render doc.qmd            doc.pdf
                     --to typst                       (sin template personalizado)

  PDF con estilo ✅ →  quarto render doc.qmd          doc.pdf
                     --to whitepaper-typst            (~270K–1.7M, Bold Guy)
                     (formato personalizado vía _extensions/)

  EPUB            →  quarto render doc.qmd            doc.epub
                     --to epub

  Vista previa    →  quarto preview doc.qmd           hot-reload en navegador
```

### Estructura de la Extensión

```
  _extensions/
  └── whitepaper/
      ├── _extension.yml       ← declara el formato "whitepaper-typst"
      ├── typst-template.typ   ← sistema de diseño (colores, tipografía, callouts)
      └── typst-show.typ       ← puente Quarto → Typst

  ⚠️  Si mantienes copias en fr/ en/ y raíz:
      mantener los 3 archivos typst-template.typ sincronizados
```

### Solución Rápida de Problemas

```
  SÍNTOMA                         CAUSA                    SOLUCIÓN
  ────────                        ─────                    ───
  PDF pequeño (~80-190K), sin     --to pdf en lugar de     Usar --to whitepaper-typst
  estilo                           --to whitepaper-typst

  Error "bibliography"            @ref en título callout   Eliminar el @ del título
                                  → interpretado como cit.

  Tabla renderizada como código   Backtick ``` sin cerrar  Contar los ``` (debe ser par)

  "Extension not found"           Directorio incorrecto    Verificar la ruta de _extensions/
```

| Componente | Versión | Rol |
|------------|---------|-----|
| **Quarto** | ≥1.4.0 | Orquestación, extensiones, multi-formato |
| **Typst** | 0.13.0 | Tipografía moderna (reemplaza LaTeX) |
| **Pandoc** | 3.x | Parsing de Markdown (incluido con Quarto) |

---

## Configuración

### Instalación

**macOS**:
```bash
brew install quarto
```

**Linux (Debian/Ubuntu)**:
```bash
wget https://github.com/quarto-dev/quarto-cli/releases/download/v1.4.555/quarto-1.4.555-linux-amd64.deb
sudo dpkg -i quarto-1.4.555-linux-amd64.deb
```

**Windows**:
```powershell
winget install Posit.Quarto
```

**Verificar**:
```bash
quarto --version  # Debería ser ≥1.4.0
```

### Estructura del Proyecto

```
project/
├── _extensions/           # Extensiones de Quarto (templates)
│   └── custom-template/
│       ├── _extension.yml
│       ├── typst-template.typ
│       └── typst-show.typ
├── documents/
│   ├── guide.qmd          # Archivo fuente
│   └── guide.pdf          # Salida generada
└── assets/
    └── logo.png           # Recursos compartidos
```

### Documento Mínimo

Crea `document.qmd`:

```yaml
---
title: "My Document"
author: "Author Name"
date: 2026-01-17
format:
  typst:
    toc: true
lang: en
---

# Introduction

Your content here...

## Section 1

More content with **bold** and `code`.

```bash
echo "Code blocks work!"
```

## Section 2

| Column A | Column B |
|----------|----------|
| Data 1   | Data 2   |
```

Generar:
```bash
quarto render document.qmd  # Crea document.pdf
```

---

## Flujo de Trabajo

### 1. Enfoque de Contenido Primero

```
1. Escribe contenido en Markdown (.qmd)
2. Agrega YAML frontmatter para metadatos
3. Vista previa con hot-reload
4. Genera el PDF final
5. Versiona tanto el fuente como el PDF
```

### 2. Parámetros YAML Disponibles

| Parámetro | Tipo | Descripción | Ejemplo |
|-----------|------|-------------|---------|
| `title` | string | Título principal | `"Technical Guide"` |
| `subtitle` | string | Título secundario | `"v2.0 Edition"` |
| `author` | string/array | Autor(es) | `"John Doe"` |
| `date` | date | Fecha del documento | `2026-01-17` |
| `date-format` | string | Formato de visualización | `"MMMM YYYY"` |
| `toc` | boolean | Tabla de contenidos | `true` |
| `toc-depth` | number | Niveles del TOC (1-3) | `2` |
| `lang` | string | Idioma | `fr` o `en` |
| `section-numbering` | string | Formato de numeración | `"1.1"` |

### 3. Características de Markdown

**Saltos de Página**:
```markdown
{{< pagebreak >}}
```

**Bloques de Código** (con resaltado de sintaxis):
````markdown
```typescript
function hello(): string {
  return "world";
}
```
````

**Tablas**:
```markdown
| Característica | Soportada |
|----------------|-----------|
| Tablas         | ✅        |
| Imágenes       | ✅        |
| Enlaces        | ✅        |
```

**Imágenes**:
```markdown
![Texto alternativo](path/to/image.png){width=50%}
```

---

## Integración con Claude Code

### Usando el Skill pdf-generator

Invoca el skill para generación guiada de PDF:

```
/pdf-generator
```

El skill proporciona:
- Template con YAML frontmatter
- Configuración del sistema de diseño
- Correcciones comunes de problemas
- Comandos de generación

### Ejemplos de Prompts

**Generar documentación**:
```
Create a technical guide for our API as a Quarto document.
Use the Typst format with a table of contents.
Include sections for: Authentication, Endpoints, Error Codes.
```

**Convertir Markdown existente**:
```
Convert README.md to a professional PDF.
Add a cover page with title and date.
Use Quarto/Typst format.
```

**Crear template**:
```
Create a Quarto extension for our company's document style:
- Logo in header
- Custom colors: primary #0f172a, accent #6366f1
- Inter font for body, JetBrains Mono for code
```

### Con Plan Mode

Para documentos complejos:
```
[Presiona Shift+Tab para entrar en Plan Mode]

I need to create a series of 5 technical whitepapers.
Plan the structure:
1. Common template/extension
2. Shared assets
3. Build automation
4. Version management
```

### Con Hooks

Auto-genera el PDF después de ediciones usando un hook PostToolUse:

```json
// En .claude/settings.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": "if echo \"$TOOL_INPUT\" | grep -q '.qmd'; then quarto render \"$FILE\"; fi"
      }
    ]
  }
}
```

---

## Personalización

### Extensión de Template Personalizado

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

### Variables del Template Typst

En `typst-template.typ`:

```typst
// Colores
#let primary = rgb("#0f172a")      // Texto oscuro
#let secondary = rgb("#334155")    // Texto más claro
#let accent = rgb("#6366f1")       // Resaltados

// Tipografía
#set text(
  font: ("Inter", "Helvetica Neue", "Arial"),
  size: 11pt,
)

#set par(
  leading: 0.75em,  // Altura de línea
  justify: true,
)

// Bloques de código
#show raw.where(block: true): it => {
  block(
    fill: rgb("#f8fafc"),
    stroke: (left: 3pt + accent),
    inset: 10pt,
    radius: 4pt,
    it,
  )
}
```

### Cajas de Callout

Define en el template:

```typst
#let info(title: "Note", body) = {
  block(
    fill: rgb("#E0F2FE"),
    stroke: (left: 3pt + rgb("#0284C7")),
    inset: 12pt,
    radius: 4pt,
    [*#title*: #body]
  )
}

#let warning(title: "Warning", body) = { ... }
#let success(title: "Success", body) = { ... }
#let danger(title: "Danger", body) = { ... }
```

Uso en el documento:
```typst
#info[This is an informational note.]
#warning(title: "Attention")[Check your configuration.]
```

---

## Solución de Problemas

### Verificaciones Rápidas

```bash
# Verificar Quarto
quarto --version

# Comprobar que la extensión existe
ls _extensions/*/

# Validar pares de bloques de código (debe ser par)
grep -c '^```' document.qmd

# Verificar codificación
file -i document.qmd  # Debería mostrar utf-8
```

### Problemas Comunes

| Problema | Síntoma | Solución |
|----------|---------|----------|
| Bloques de código anidados | El contenido escapa del bloque | Usa 4+ backticks para el bloque exterior |
| Tablas como código | Fondo gris | Verifica ` ``` ` sin cerrar arriba |
| Extensión faltante | "Extension not found" | Verifica la ruta de `_extensions/` |
| Advertencias de fuentes | "unknown font family" | Normal; usa fuentes de respaldo |
| Caracteres especiales rotos | `?` o texto ilegible | Convierte a UTF-8 |

### Bloques de Código Anidados

**Problema**: El bloque de código interno cierra prematuramente el bloque exterior.

**Solución**: Usa más backticks para el bloque exterior:

`````markdown
````markdown
# Bloque exterior con 4 backticks

```bash
echo "Bloque interno con 3 backticks"
```

El bloque exterior continúa...
````
`````

### Script de Validación

```bash
#!/bin/bash
# validate-qmd.sh

for f in *.qmd; do
  count=$(grep -c '^```' "$f")
  if [ $((count % 2)) -ne 0 ]; then
    echo "ERROR: $f tiene un conteo impar de bloques de código ($count)"
  fi
done
```

---

## Ver También

- [Documentación de Quarto](https://quarto.org/docs/guide/)
- [Documentación de Typst](https://typst.app/docs/)
- [Guía Quarto + Typst](https://quarto.org/docs/output-formats/typst.html)
- [examples/skills/pdf-generator.md](../../examples/skills/pdf-generator.md) — Template del skill
- [whitepapers/README.md](../../whitepapers/README.md) — Ejemplo de producción
