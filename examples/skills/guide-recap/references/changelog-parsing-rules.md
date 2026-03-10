# Reglas de análisis del CHANGELOG

Cómo extraer y categorizar entradas de `CHANGELOG.md` para la generación de contenido social.

## Formato del CHANGELOG

El proyecto sigue [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

```
## [Unreleased]

## [X.Y.Z] - YYYY-MM-DD

### Added
- **Title**: Description
  - Sub-detail 1
  - Sub-detail 2

### Changed
- **Title**: Description

### Fixed
- **Title**: Description

---
(la línea horizontal separa entradas agrupadas dentro de la misma versión)
```

## Métodos de extracción

### Por versión (`/guide-recap v3.20.5`)

1. Leer CHANGELOG.md
2. Encontrar la línea que coincida con `## [3.20.5]`
3. Extraer todo hasta la siguiente línea `## [`
4. Analizar todas las secciones `### Added/Changed/Fixed`

### Última (`/guide-recap latest`)

1. Leer CHANGELOG.md
2. Omitir `## [Unreleased]`
3. Extraer el primer bloque `## [X.Y.Z]` (= última versión publicada)

### Por semana (`/guide-recap week` o `/guide-recap week 2026-01-27`)

1. Determinar rango de fechas:
   - `week` sin fecha: lunes de la semana actual -> hoy
   - `week YYYY-MM-DD`: ese lunes -> domingo siguiente
2. Leer CHANGELOG.md
3. Recopilar todas las entradas `## [X.Y.Z] - YYYY-MM-DD` cuya fecha esté en el rango
4. Agregar todas las entradas entre versiones

## Estructura de entradas

Cada viñeta de nivel superior bajo `### Added/Changed/Fixed` es una **entrada**. Analizar:

| Campo | Fuente | Ejemplo |
|-------|--------|---------|
| `title` | Texto en negrita después de `- **` | `Visual Reference` |
| `description` | Texto después de `:` o `--` en la misma línea | `4 new high-value ASCII diagrams (16 -> 20 total)` |
| `sub_items` | Viñetas indentadas debajo | Lista de líneas de detalle |
| `section` | Encabezado padre `###` | `Added`, `Changed`, `Fixed` |
| `files` | Nombres/rutas de archivos en la descripción | `guide/ultimate-guide.md`, `machine-readable/reference.yaml` |
| `source` | URLs o referencias nombradas | `Pat Cullen's Final Review Gist` |
| `metrics` | Números en la descripción | `227 -> 257`, `+522 lines`, `4 new` |
| `score` | Puntuación de evaluación si está presente | `Score: 4/5` |

## Clasificación por categoría

Cada entrada recibe exactamente una categoría con un peso:

| Categoría | Peso | Patrón |
|-----------|------|--------|
| `NEW_CONTENT` | 3 | Nuevas secciones de guía, nuevos archivos, nuevos diagramas, nuevas preguntas de quiz |
| `GROWTH_METRIC` | 2 | Aumentos en conteo de líneas, conteos de plantillas, cambios en conteo de quiz |
| `RESEARCH` | 1 | Evaluaciones de recursos, integraciones de fuentes externas |
| `FIX` | 1 | Correcciones de bugs, arreglos, mejoras de precisión |
| `MAINTENANCE` | 0 | Actualizaciones de README, actualizaciones de badges, sincronización de conteos, sincronización de landing |

### Reglas de clasificación

1. Si la entrada crea un nuevo archivo `.md` o nueva sección -> `NEW_CONTENT`
2. Si la entrada contiene `-> ` con números (crecimiento) -> `GROWTH_METRIC`
3. Si la entrada referencia una fuente externa con puntuación de evaluación -> `RESEARCH`
4. Si la entrada está bajo `### Fixed` -> `FIX`
5. Si la entrada solo actualiza conteos, badges o sincronización -> `MAINTENANCE`
6. Si la entrada tiene sub-elementos con contenido sustancial -> subir un nivel
7. Cuando sea ambiguo, preferir la categoría de mayor peso

### Ejemplos

```
"4 new ASCII diagrams (16 -> 20)"           -> NEW_CONTENT (nuevos diagramas)
"30 New Quiz Questions (227 -> 257)"        -> NEW_CONTENT (nuevas preguntas)
"Quiz badge updated (227 -> 257)"           -> MAINTENANCE (sincronización de badge)
"Guide line count: 15,771 -> 16,293"        -> GROWTH_METRIC (crecimiento)
"Score: 4/5 - Docker Sandboxes"             -> RESEARCH (evaluación)
"Fixed 14 -> 15 categories in landing"      -> FIX (corrección)
"README.md: Added Visual Reference to table" -> MAINTENANCE (actualización de navegación)
```

## Algoritmo de puntuación

Para cada entrada, calcular:

```
score = (category_weight * 3)
      + (has_number * 2)
      + (named_source * 1)
      + (new_file * 1)
      + (min(impact_files, 3))
      + (breaking * 2)
```

| Factor | Valor | Detección |
|--------|-------|-----------|
| `category_weight` | 0-3 | De la tabla de categorías anterior |
| `has_number` | 0 o 1 | La entrada contiene un cambio numérico (`N -> M`, `+N lines`, `N new`) |
| `named_source` | 0 o 1 | La entrada acredita a una persona o fuente externa |
| `new_file` | 0 o 1 | La entrada menciona la creación de un nuevo archivo (`NEW`, nuevo `.md`) |
| `impact_files` | 0-3 | Conteo de archivos distintos mencionados (tope en 3) |
| `breaking` | 0 o 1 | La entrada está bajo `### Breaking` o menciona un cambio incompatible |

### Interpretación de puntuación

| Puntuación | Acción |
|------------|--------|
| 10+ | Destacado principal (línea gancho) |
| 6-9 | Destacado secundario (viñeta) |
| 3-5 | Incluir si hay espacio |
| 0-2 | Omitir (ruido de mantenimiento) |

Seleccionar las 3-4 mejores entradas por puntuación. Si todas las puntuaciones < 3, marcar como "no se recomienda contenido social."

## Reglas de agregación semanal

Al generar para una semana con múltiples versiones:

1. Puntuar todas las entradas de todas las versiones en el rango de fechas
2. Deduplicar: si el mismo tema aparece en múltiples versiones, conservar el de mayor puntuación
3. Prefijo de la salida semanal con conteo de versiones: `X releases esta semana`
4. Usar rango de fechas en el encabezado, no números de versión individuales
