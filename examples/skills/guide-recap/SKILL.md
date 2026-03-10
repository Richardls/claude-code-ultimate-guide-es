---
name: guide-recap
description: Transforma entradas del CHANGELOG en contenido social (LinkedIn, Twitter/X, Newsletter, Slack) en FR + EN. Úsalo después de releases o semanalmente para generar contenido listo para publicar a partir de actualizaciones de la guía.
argument-hint: "<latest|vX.Y.Z|week [YYYY-MM-DD]> [--interactive] [--format=linkedin|twitter|newsletter|slack] [--lang=fr|en] [--save]"
tags: [changelog, social-media, content, linkedin, twitter]
---

# Guide Recap

Genera contenido para redes sociales a partir de entradas de `CHANGELOG.md`. Produce 8 salidas por defecto (4 formatos x 2 idiomas).

## Cuándo usarlo

- Después de ejecutar `/release` para crear anuncios sociales
- Semanalmente para resumir múltiples releases
- Antes de publicar en LinkedIn, Twitter/X, newsletter o Slack

## Uso

```
/guide-recap latest              # Última versión publicada
/guide-recap v3.20.5             # Versión específica
/guide-recap week                # Semana actual (lunes a hoy)
/guide-recap week 2026-01-27     # Semana específica (lunes a domingo)
```

### Flags

| Flag | Efecto | Valor por defecto |
|------|--------|-------------------|
| `--interactive` | Modo guiado: elige ángulo, audiencia, destacado | Desactivado (borrador automático) |
| `--format=X` | Formato único: `linkedin`, `twitter`, `newsletter`, `slack` | Los 4 formatos |
| `--lang=X` | Idioma único: `fr`, `en` | Ambos FR + EN |
| `--save` | Guardar salida en `[project-docs]/social-posts/` | Solo mostrar |
| `--force` | Generar incluso si solo hay entradas de mantenimiento | Omitir puntuación baja |

## Flujo de trabajo (7 pasos)

### Paso 1: Analizar entrada

Analiza `$ARGUMENTS` para determinar el modo:

| Entrada | Modo | Objetivo |
|---------|------|----------|
| `latest` | Versión única | Primer `## [X.Y.Z]` después de `[Unreleased]` |
| `vX.Y.Z` o `X.Y.Z` | Versión única | Coincidencia exacta de versión |
| `week` | Rango semanal | Lunes de la semana actual -> hoy |
| `week YYYY-MM-DD` | Rango semanal | Ese lunes -> domingo siguiente |

Si no hay argumento o el argumento es inválido, mostrar uso y salir.

### Paso 2: Extraer entradas del CHANGELOG

Leer `CHANGELOG.md` desde la raíz del proyecto.

**Versión única:**
1. Encontrar la línea que coincida con `## [{version}]`
2. Extraer todo el contenido hasta la siguiente línea `## [`
3. Analizar secciones `### Added`, `### Changed`, `### Fixed`

**Rango semanal:**
1. Recopilar todas las entradas `## [X.Y.Z] - YYYY-MM-DD` cuya fecha esté en el rango
2. Analizar todas las secciones de todas las versiones coincidentes

**Error: versión no encontrada** -> Listar las últimas 5 versiones, sugerir `latest`.
**Error: semana sin entradas** -> Mostrar fecha de la última release, sugerir esa versión.

### Paso 3: Categorizar entradas

Para cada entrada de nivel superior (viñeta de primer nivel bajo `###`), asignar una categoría:

| Categoría | Peso | Detección |
|-----------|------|-----------|
| `NEW_CONTENT` | 3 | Nuevos archivos, nuevas secciones, nuevos diagramas, nuevas preguntas de quiz |
| `GROWTH_METRIC` | 2 | Crecimiento en conteo de líneas, cambios en conteo de elementos |
| `RESEARCH` | 1 | Evaluaciones de recursos, integraciones de fuentes externas |
| `FIX` | 1 | Bajo `### Fixed`, correcciones |
| `MAINTENANCE` | 0 | Actualizaciones de README, sincronización de badges, sincronización de landing, actualización de conteos |

Consulta `references/changelog-parsing-rules.md` para reglas detalladas de clasificación.

### Paso 4: Transformar a valor para el usuario

Aplica los mapeos de `references/content-transformation.md`:

- Lenguaje técnico -> beneficio para el usuario
- Extraer números concretos
- Acreditar fuentes nombradas
- Agrupar entradas relacionadas

Validar contra la lista de verificación SÍ/NO de `references/tone-guidelines.md`.

### Paso 4b: Modo interactivo (solo --interactive)

Si el flag `--interactive` está activado, insertar entre los pasos 4 y 5:

1. Mostrar destacados candidatos con puntuaciones:
   ```
   Highlights (by score):
   [14] 4 new ASCII diagrams (16 -> 20)     [NEW_CONTENT]
   [ 9] 30 new quiz questions (227 -> 257)   [NEW_CONTENT]
   [ 6] Docker sandbox isolation guide        [NEW_CONTENT]
   [ 1] README updated                        [MAINTENANCE]
   ```

2. Preguntar ángulo:
   - Automático (el de mayor puntuación = gancho)
   - El usuario elige una entrada específica como gancho
   - Ángulo personalizado (el usuario proporciona un tema)

3. Preguntar audiencia objetivo:
   - `devs` (profundidad técnica)
   - `tech-leads` (enfoque en impacto)
   - `general` (lenguaje accesible)
   - `all` (por defecto, equilibrado)

4. Preguntar destacado principal:
   - Automático (puntuación más alta)
   - El usuario selecciona de la lista

5. Confirmar selección y proceder al paso 5.

### Paso 5: Puntuar y seleccionar

Calcular puntuación para cada entrada:

```
score = (category_weight * 3)
      + (has_number * 2)
      + (named_source * 1)
      + (new_file * 1)
      + (min(impact_files, 3))
      + (breaking * 2)
```

Seleccionar las 3-4 mejores entradas por puntuación. La puntuación más alta = línea gancho.

**Si todas las puntuaciones < 3**: Mostrar "No se recomienda contenido social para esta versión. Usa `--force` para generar de todos modos." y salir (a menos que se use `--force`).

### Paso 6: Generar contenido

Para cada formato solicitado (por defecto: los 4) e idioma (por defecto: ambos):

1. Leer la plantilla correspondiente desde `assets/`
2. Completar los campos de la plantilla usando las entradas puntuadas y transformadas
3. Aplicar la lista de verificación de calidad de tone-guidelines.md

**Enlaces:**

| Formato | Destino del enlace |
|---------|-------------------|
| LinkedIn | URL del sitio landing |
| Twitter | URL del repo en GitHub |
| Newsletter | Ambos (landing + GitHub) |
| Slack | URL del repo en GitHub |

**URLs:**
- Landing: `https://{DOMAIN}/`
- GitHub: `https://github.com/{OWNER}/{REPO}`

### Paso 7: Salida

Mostrar cada publicación generada en un bloque de código delimitado, etiquetado por formato e idioma:

```
## LinkedIn (FR)

```text
[content]
`` `

## LinkedIn (EN)

```text
[content]
`` `

## Twitter/X (FR)

```text
[content]
`` `

...
```

Si se usa el flag `--save`: escribir todas las salidas en `[project-docs]/social-posts/YYYY-MM-DD-vX.Y.Z.md` (para versión) o `[project-docs]/social-posts/YYYY-MM-DD-week.md` (para semana). Crear el directorio `[project-docs]/social-posts/` si no existe.

## Manejo de errores

| Error | Respuesta |
|-------|-----------|
| Sin argumento | Mostrar bloque de uso |
| Argumento inválido | Mostrar bloque de uso con ejemplos |
| Versión no encontrada | Listar las 5 versiones más recientes, sugerir `latest` |
| Semana sin entradas | Mostrar fecha de la última release, sugerir versión |
| Todas las entradas MAINTENANCE (puntuación 0) | "No se recomienda contenido social. Usa `--force` para forzar." |
| CHANGELOG.md no encontrado | "CHANGELOG.md no encontrado en la raíz del proyecto." |

## Archivos de referencia

- `references/tone-guidelines.md` - Reglas SÍ/NO, presupuesto de emojis, registro de lenguaje
- `references/changelog-parsing-rules.md` - Formato del CHANGELOG, extracción, algoritmo de puntuación
- `references/content-transformation.md` - Mapeos técnico -> valor para el usuario (30+)
- `assets/linkedin-template.md` - ~1300 caracteres, gancho + viñetas + CTA + hashtags
- `assets/twitter-template.md` - 280 caracteres individual o hilo de 2-3 tweets
- `assets/newsletter-template.md` - ~500 palabras, secciones estructuradas
- `assets/slack-template.md` - Compacto, rico en emojis, formato de Slack
- `examples/version-output.md` - Ejemplo completo de salida para v3.20.5
- `examples/week-output.md` - Ejemplo completo de salida para la semana 2026-01-27

## Consejos

- Ejecuta `/guide-recap latest` justo después de `/release` para preparar publicaciones sociales
- Usa `--interactive` las primeras veces para entender la puntuación
- Usa `--format=linkedin --lang=fr` cuando solo necesites una salida específica
- Las salidas de `--save` están en gitignore por convención de `[project-docs]/`
- Revisa y personaliza antes de publicar (estos son borradores, no copia final)
