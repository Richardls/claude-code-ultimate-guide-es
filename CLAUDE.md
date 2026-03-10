# Claude Code Ultimate Guide - Contexto del Proyecto

## Propósito

Este repositorio es la **documentación integral de Claude Code** (la herramienta CLI de Anthropic). Enseña a los usuarios cómo usar Claude Code de manera efectiva a través de guías, ejemplos y templates.

**Meta-nota**: Este repo documenta Claude Code, por lo que su propia configuración debe ser ejemplar.

## Estructura del Repositorio

```
guide/                    # Documentación principal
├── ultimate-guide.md     # Guía principal (~20K líneas, la referencia)
├── cheatsheet.md         # Resumen imprimible de 1 página
├── architecture.md       # Cómo funciona Claude Code internamente
├── methodologies.md      # Flujos de trabajo TDD, SDD, BDD
├── data-privacy.md       # Qué datos se envían a Anthropic
├── security-hardening.md # Mejores prácticas de seguridad
└── workflows/            # Guías paso a paso de flujos de trabajo

examples/                 # Templates listos para producción
├── agents/               # Templates de agentes personalizados
├── commands/             # Templates de slash commands
├── hooks/                # Ejemplos de hooks de eventos (bash/powershell)
├── skills/               # Templates de módulos de skills
└── scripts/              # Scripts utilitarios (auditoría, health check)

machine-readable/         # Para consumo de LLM
├── reference.yaml        # Índice condensado (~2K tokens)
└── llms.txt              # Archivo de indexación para IA

whitepapers/              # Whitepapers enfocados (FR + EN)
├── fr/                   # 10 archivos fuente en francés (.qmd)
└── en/                   # 10 archivos traducidos en inglés (.qmd)
# Publicado en: https://www.florian.bruniaux.com/guides

tools/                    # Utilidades interactivas
├── audit-prompt.md       # Prompt de auditoría de configuración
└── onboarding-prompt.md  # Prompt de aprendizaje personalizado

docs/                     # Documentación pública (rastreada)
└── resource-evaluations/ # Evaluaciones de recursos externos (68 archivos)

claudedocs/               # Documentos de trabajo de Claude (en gitignore)
├── resource-evaluations/ # Documentos de trabajo de investigación (prompts, auditorías privadas)
└── *.md                  # Reportes de análisis, planes, documentos de trabajo
```

## Archivos Clave

| Archivo | Propósito |
|---------|-----------|
| `VERSION` | Fuente única de verdad para la versión (actualmente 3.27.0) |
| `guide/ultimate-guide.md` | La referencia principal (busca aquí primero) |
| `guide/cheatsheet.md` | Referencia rápida para uso diario |
| `machine-readable/reference.yaml` | Índice optimizado para LLM con números de línea |
| `CHANGELOG.md` | Todos los cambios con descripciones detalladas |

## Comandos

### Gestión de Versiones
```bash
# Verificar consistencia de versiones en todos los docs
./scripts/sync-version.sh --check

# Corregir discrepancias de versión (actualiza desde el archivo VERSION)
./scripts/sync-version.sh

# Incrementar versión
echo "3.7.0" > VERSION && ./scripts/sync-version.sh
```

### Generación de Whitepapers (PDF + EPUB)

```bash
# --- PDF (formato predeterminado: whitepaper-typst → Typst → PDF) ---

# Archivo individual
cd whitepapers/fr && quarto render 00-introduction-serie.qmd

# Todos los whitepapers FR
cd whitepapers/fr && quarto render *.qmd

# Todos los whitepapers EN
cd whitepapers/en && quarto render *.qmd

# Vista previa con recarga en caliente
cd whitepapers/fr && quarto preview 00-introduction-serie.qmd

# Lote con resumen de errores (bucle)
cd whitepapers/fr && for f in *.qmd; do echo "→ $f" && quarto render "$f" 2>&1 | grep -E "(Output created|ERROR)"; done

# --- EPUB (formato: epub → Pandoc → EPUB3) ---

# Archivo individual
cd whitepapers/fr && quarto render 00-introduction-serie.qmd --to epub

# Todos los EPUBs (FR + EN) → epub-output/{fr,en}/
cd whitepapers && ./render-epub.sh all
cd whitepapers && ./render-epub.sh fr   # Solo francés
cd whitepapers && ./render-epub.sh en   # Solo inglés
```

**Stack PDF**: Quarto → Typst 0.13 → PDF. Template: `whitepapers/_extensions/whitepaper/`. Paleta Bold Guy (beige cálido + naranja quemado).

**Stack EPUB**: Quarto → Pandoc → EPUB3. CSS: `whitepapers/epub-styles.css`. Portada: `_extensions/whitepaper/assets/claude-code-ai-logo.jpg`.

**Skill disponible**: `/pdf-generator` para ayuda contextual (template YAML, stack, solución de problemas).

### Fichas Resumen (Fichas Temáticas)

Fichas A4 de 1 página imprimibles, formato intermedio entre cheatsheet y whitepapers.

```bash
# Ficha individual
cd whitepapers/recap-cards/fr && quarto render 01-commandes-essentielles.qmd --to recap-card-typst

# Todas las fichas FR (mediante script)
cd whitepapers/recap-cards && ./render-recap-cards.sh fr

# Todas las fichas (FR + EN)
cd whitepapers/recap-cards && ./render-recap-cards.sh all
```

**Stack**: Extensión `recap-card` (`whitepapers/_extensions/recap-card/`). Formato `recap-card-typst`. Misma paleta Bold Guy.

**Fuente de las fichas**: `whitepapers/recap-cards/fr/*.qmd` (FR), `whitepapers/recap-cards/en/*.qmd` (EN próximamente).

**25 fichas planificadas** — 5 prototipos Fase 1-2 entregados: 01, 03, 04, 06, 25.

### Antes de Hacer Commit
```bash
# Verificar que las versiones estén sincronizadas
./scripts/sync-version.sh --check
```

### Slash Commands (Mantenimiento)

Slash commands personalizados disponibles en este proyecto:

| Comando | Descripción |
|---------|-------------|
| `/release <bump-type>` | Liberar versión de la guía (CHANGELOG + VERSION + sync + commit + push) |
| `/update-infos-release [bump-type]` | Actualizar seguimiento de releases de Claude Code + bump opcional de versión de la guía |
| `/version` | Mostrar versiones actuales de la guía y Claude Code con estadísticas |
| `/changelog [count]` | Ver entradas recientes del CHANGELOG (predeterminado: 5) |
| `/sync` | Verificar estado de sincronización guía/landing |
| `/audit-agents-skills [path]` | Auditar calidad de agents, skills y commands en la configuración `.claude/` |
| `/security-check` | Verificación rápida de configuración contra base de datos de amenazas conocidas (~30s) |
| `/security-audit` | Auditoría completa de seguridad en 6 fases con puntuación /100 (2-5min) |
| `/update-threat-db` | Investigar y actualizar base de datos de inteligencia de amenazas |

**Ejemplos:**
```
/release patch                 # Bump patch + release (3.20.4 → 3.20.5)
/release minor                 # Bump minor + release (3.20.4 → 3.21.0)
/update-infos-release          # Actualizar solo releases de CC
/update-infos-release patch    # Actualizar CC + bump guía (3.9.11 → 3.9.12)
/update-infos-release minor    # Actualizar CC + bump guía (3.9.11 → 3.10.0)
/version                       # Mostrar versiones y estadísticas de contenido
/changelog 10                  # Últimas 10 entradas del CHANGELOG
/sync                          # Verificar estado de sincronización guía/landing
/audit-agents-skills           # Auditar proyecto actual
/audit-agents-skills --fix     # Auditar + sugerencias de corrección
/audit-agents-skills ~/other   # Auditar otro proyecto
/security-check                # Escaneo rápido de configuración vs amenazas conocidas
/security-audit                # Auditoría completa con puntuación de postura /100
/update-threat-db              # Investigar + actualizar threat-db.yaml
```

Estos comandos están definidos en `.claude/commands/` y automatizan:
- Seguimiento de releases de Claude Code (YAML + Markdown + Badge del Landing)
- Gestión de versiones de la guía (archivo VERSION + sincronización en todos los docs)
- Actualizaciones del CHANGELOG
- Verificación de sincronización del sitio Landing
- Git commit y push a ambos repositorios

### Convenciones de Nombres de Comandos

Prefijos implícitos usados en `.claude/commands/`:

| Prefijo | Patrón | Ejemplos |
|---------|--------|----------|
| `audit-*` | Verificaciones de calidad con salida puntuada | `audit-agents-skills`, `audit-deps` |
| `update-*` | Sincronizar o actualizar datos desde fuente externa | `update-infos-release`, `update-threat-db` |
| `security-*` | Escaneos de seguridad, profundidad ascendente | `security-check` (rápido), `security-audit` (completo) |
| *(sin prefijo)* | Comandos principales del flujo de trabajo de la guía | `release`, `sync`, `version`, `changelog` |

Al agregar un nuevo comando, elige el prefijo que corresponda al tipo de acción. Evita crear nuevas categorías de prefijos a menos que las cuatro existentes no sean adecuadas.

## Convenciones

### Estilo de Documentación
- **Precisión sobre marketing**: Sin porcentajes inventados ni afirmaciones no verificadas
- **Ejemplos prácticos**: Cada concepto tiene un ejemplo concreto
- **Atribución de fuentes**: Acreditar contribuciones de la comunidad con enlaces
- **Alineación de versiones**: Todos los números de versión deben coincidir con el archivo `VERSION`

### Organización de Archivos
- Nuevas guías → `guide/`
- Nuevos templates → `examples/{agents,commands,hooks,skills}/`
- Actualizaciones de navegación → Actualizar tanto `README.md` como `guide/README.md`

### Versionado
- El archivo `VERSION` es la fuente única de verdad
- Ejecuta `./scripts/sync-version.sh` después de cambiar la versión
- Archivos que contienen la versión: README.md, cheatsheet.md, ultimate-guide.md, reference.yaml

## Enfoque Actual

Revisa `IDEAS.md` para mejoras planificadas y `CHANGELOG.md [Unreleased]` para trabajo en progreso.

## Configuración del Modelo

**Modo recomendado**: `/model opusplan`

**Justificación**: Este repositorio de documentación se beneficia de inteligencia híbrida:
- **Fase de planificación** (Opus + thinking): Decisiones de arquitectura, síntesis de investigación, análisis multi-archivo
- **Fase de ejecución** (Sonnet): Actualizaciones de docs, sincronización de versiones, edición de templates, formato

**Flujo de trabajo OpusPlan**:
1. `/model opusplan` → Establecer modo híbrido
2. `/plan` o `Shift+Tab × 2` → Planificar con Opus (thinking habilitado)
3. `Shift+Tab` → Ejecutar con Sonnet (más rápido, más económico)

**Desglose típico de tareas**:
| Tipo de Tarea | Modelo | Justificación |
|---------------|--------|---------------|
| Ediciones de docs, corrección de typos | Sonnet | Directo, no requiere razonamiento profundo |
| Sincronización de versiones, formato | Sonnet | Coincidencia mecánica de patrones |
| Reestructuración de la guía | Opus (plan) → Sonnet (ejecutar) | Necesita pensamiento arquitectónico primero |
| Síntesis de investigación | Opus (plan) → Sonnet (escribir) | Análisis complejo, luego escritura clara |
| Verificaciones de consistencia multi-archivo | Opus (plan) → Sonnet (corregir) | Análisis de dependencias, luego ediciones |

**Optimización de costos**: OpusPlan usa Opus solo para planificación (típicamente 10-20% de los tokens), Sonnet maneja el 80-90% del trabajo de ejecución.

## Sincronización del Sitio Landing

**Importante**: Esta guía tiene un sitio landing asociado que debe actualizarse después de ciertos cambios.

**Repo del Landing**: `/Users/florianbruniaux/Sites/perso/claude-code-ultimate-guide-landing/`

### Elementos a Sincronizar

| Elemento | Fuente (guía) | Destino (landing) |
|----------|---------------|-------------------|
| Versión | `VERSION` | index.html footer + FAQ |
| Cantidad de templates | Contar archivos de `examples/` | Badges, título, meta tags |
| Líneas de la guía | `wc -l guide/ultimate-guide.md` | Badges |
| Golden Rules | README.md | Sección en index.html |
| FAQ | README.md | FAQ en index.html |

### Disparadores de Sincronización

Después de estas modificaciones, **recordar** actualizar el landing:

1. **Bump de versión** → Modificar `VERSION` aquí, luego el landing
2. **Agregar/eliminar templates** → Recalcular cantidad, actualizar landing
3. **Modificación de Golden Rules o FAQ** → Replicar en el landing
4. **Cambio significativo en la guía** (>100 líneas)

### Rebuild del Guide Reader (en cada release)

El landing expone el contenido de la guía en `cc.bruniaux.com/guide/`. El contenido se genera desde este repo al momento del build — **nunca se hace commit en el landing**.

```bash
# Desde el repo landing, antes de cada push a main:
cd ../claude-code-ultimate-guide-landing
node scripts/prepare-guide-content.mjs && pnpm build
```

**Cuándo hacerlo**: en cada release (`/release patch|minor|major`) para que el sitio refleje la última versión de la guía.

### Comando de Verificación

```bash
./scripts/check-landing-sync.sh
```

**Lo que hace el script (4 verificaciones):**

| Verificación | Fuente | Comparación |
|--------------|--------|-------------|
| Versión | `VERSION` | index.html (footer + FAQ) |
| Templates | `find examples/` | index.html + examples.html |
| Preguntas del quiz | `questions.json` | index.html + quiz.html |
| Líneas de la guía | `wc -l ultimate-guide.md` | index.html (tolerancia ±500) |

**Salida esperada (si está sincronizado):**
```
=== Landing Site Sync Check ===

1. Version
   Guide:   3.8.1
   Landing: 3.8.1
   OK

2. Templates Count
   Guide:         53 files
   index.html:    53
   examples.html: 53
   OK

3. Quiz Questions
   questions.json: 159
   index.html:     159
   quiz.html:      159
   OK

4. Guide Lines
   Actual:  9881
   Landing: 9800+ (approximate)
   OK (within tolerance)

=== Summary ===
All synced!
```

**En caso de discrepancia:**
- El script indica qué archivo está desincronizado
- Exit code = cantidad de problemas encontrados
- Consultar `landing/CLAUDE.md` para los números de línea exactos a modificar

## Ecosistema Completo (4 Repositorios)

Esta guía forma parte de un ecosistema de 4 repositorios interconectados, separando las audiencias (devs vs knowledge workers) y los casos de uso (documentación vs vitrina).

### Arquitectura

```
        REPOS FUENTE (Documentación)
        ┌──────────────────┬──────────────────┐
        │                  │                  │
    ┌───▼───┐          ┌───▼───┐
    │ Guide │          │Cowork │
    │ Code  │◄────────►│ Guide │
    │ vX.Y  │ enlaces  │ v1.0  │
    └───┬───┘          └───┬───┘
        │                  │
        │ fuente           │ fuente
        │                  │
        SITIOS LANDING (Vitrina)
        ┌──────────────────┬──────────────────┐
        │                  │                  │
    ┌───▼───┐          ┌───▼───┐
    │ Code  │◄────────►│Cowork │
    │Landing│cross-links│Landing│
    │ vX.Y  │          │ v1.0  │
    └───────┘          └───────┘
```

### 1. Claude Code Ultimate Guide (este repo)

**Para quién**: Desarrolladores que usan Claude Code CLI

| Aspecto | Detalles |
|---------|----------|
| **GitHub** | https://github.com/FlorianBruniaux/claude-code-ultimate-guide |
| **Local** | `/Users/florianbruniaux/Sites/perso/claude-code-ultimate-guide/` |
| **Contenido** | Guía ~19K líneas, 116 templates, workflows, arquitectura |
| **Audiencia** | Desarrolladores, DevOps, tech leads |

### 2. Claude Cowork Guide (repo dedicado)

**Para quién**: Knowledge workers que usan Claude Desktop (no-devs)

| Aspecto | Detalles |
|---------|----------|
| **GitHub** | https://github.com/FlorianBruniaux/claude-cowork-guide |
| **Local** | `/Users/florianbruniaux/Sites/perso/claude-cowork-guide/` |
| **Contenido** | 6 guías, 67 prompts, 5 workflows, cheatsheet, FAQ |
| **Audiencia** | No-devs, asistentes, managers, knowledge workers |

**Migración**: La carpeta `cowork/` fue migrada del repo principal a este repo dedicado (v1.0.0, commit 7a686a8).

### 3. Code Landing Site

**Para quién**: Visitantes que descubren la guía Code

| Aspecto | Detalles |
|---------|----------|
| **Local** | `/Users/florianbruniaux/Sites/perso/claude-code-ultimate-guide-landing/` |
| **Contenido** | Página de marketing, badges, FAQ, quiz (274 preguntas) |
| **Sincronizado con** | Guía principal (versión, templates, líneas de la guía) |

### 4. Cowork Landing Site

**Para quién**: Visitantes que descubren la guía Cowork

| Aspecto | Detalles |
|---------|----------|
| **Local** | `/Users/florianbruniaux/Sites/perso/claude-cowork-guide-landing/` |
| **Contenido** | Página de marketing Cowork, showcase de prompts |
| **Sincronizado con** | Guía Cowork (versión, cantidad de prompts) |

### Sincronización Entre Repos

**Disparadores de actualización multi-repos**:

| Cambio | Repos a actualizar |
|--------|-------------------|
| Bump de versión (Guide Code) | 1. Guide Code, 2. Code Landing |
| Templates agregados/eliminados | 1. Guide Code, 2. Code Landing |
| Bump de versión (Cowork) | 1. Cowork Guide, 2. Cowork Landing |
| Prompts agregados/eliminados | 1. Cowork Guide, 2. Cowork Landing |
| Cross-links modificados | Los 4 repos |

**Scripts de verificación**:

```bash
# Verificar sincronización del Code Landing
./scripts/check-landing-sync.sh

# Verificar sincronización del Cowork
cd ../claude-cowork-guide && ./scripts/check-version-sync.sh
```

### Relaciones y Enlaces

**Guide Code → Cowork Guide**:
- `guide/cowork.md`: Resumen con enlaces al repo dedicado
- `guide/README.md`: Tabla con 6 enlaces a guías Cowork
- `machine-readable/reference.yaml`: 23 entradas apuntando a GitHub

**Landing Code ↔ Landing Cowork**:
- Cross-links bidireccionales (hero, ecosistema, secciones)
- Navegación fluida entre las 2 audiencias

**Principio**: Separación clara de audiencias, navegación facilitada, sincronización mantenida.

### Historial del Ecosistema

| Fecha | Evento | Commits |
|-------|--------|---------|
| 2026-01-19 | Creación del repo Cowork dedicado v1.0.0 | 7a686a8 |
| 2026-01-19 | Actualización README Guide Code → enlaces GitHub | 9a743cd |
| 2026-01-20 | Eliminación de cowork/ del guía principal | 9a29ba4 |
| 2026-01-20 | Sincronización Code Landing (v3.9.7, 66 templates) | 5b5ce62 |
| 2026-01-20 | Fix Cowork Landing (paths, README, UI) | cab83f5, af497b7, 539912b |

**Resultado**: 7 commits, 4 repos sincronizados, -8,297 líneas (limpieza masiva), ecosistema operativo.

## Recursos de Investigación

**Perplexity Pro disponible**: Para cualquier investigación que requiera fuentes confiables o información reciente sobre Claude Code, Anthropic, o prácticas de desarrollo asistido por IA:
- Pídeme hacer una búsqueda en Perplexity (más eficiente que WebSearch básico)
- Te proporcionaré los resultados con las fuentes
- Útil para: nuevas features de Claude Code, mejores prácticas de la comunidad, comparaciones de herramientas, documentación oficial actualizada

## Seguimiento de Releases de Claude Code

Este repo mantiene un historial condensado de las releases oficiales de Claude Code.

### Archivos

| Archivo | Rol |
|---------|-----|
| `machine-readable/claude-code-releases.yaml` | Fuente de verdad (YAML) |
| `guide/claude-code-releases.md` | Versión legible (Markdown) |
| `scripts/update-cc-releases.sh` | Script de verificación de nuevas versiones |

### Verificar Nuevas Versiones

```bash
./scripts/update-cc-releases.sh
```

El script:
1. Obtiene el CHANGELOG oficial desde GitHub
2. Compara con nuestra versión rastreada
3. Muestra las nuevas releases a condensar

### Flujo de Trabajo de Actualización

1. **Verificar**: `./scripts/update-cc-releases.sh`
2. **Actualizar YAML**: Agregar nueva entrada en `claude-code-releases.yaml`
   - Actualizar `latest` y `updated`
   - Agregar la entrada en `releases` (condensada: 2-4 highlights máximo)
   - Agregar a `breaking_summary` si aplica
   - Agregar a `milestones` si es una feature importante
3. **Actualizar Markdown**: Actualizar `claude-code-releases.md` de forma coherente
4. **Sincronización del Landing**: `./scripts/check-landing-sync.sh`
5. **Commit**: `docs: update Claude Code releases (vX.Y.Z)`

### Formato de Entradas YAML

```yaml
- version: "2.1.13"
  date: "2026-01-20"
  highlights:
    - "Feature principal"
    - "Otra feature notable"
  breaking:
    - "Descripción del breaking change (si aplica)"
```

## Flujo de Trabajo de Evaluación de Recursos

Los recursos externos (artículos, videos, discusiones) se evalúan antes de integrarlos en la guía.

### Proceso

1. **Investigación**: Búsqueda inicial en Perplexity → Guardar prompt + resultados en `claudedocs/resource-evaluations/` (privado)
1b. **Verificación cruzada**: Si el recurso está relacionado con Claude Code, verificar las afirmaciones contra `https://code.claude.com/docs/llms-full.txt` (fuente oficial ~98KB)
2. **Evaluación**: Puntuación sistemática (1-5) → Crear archivo de evaluación en `docs/resource-evaluations/` (rastreado)
3. **Cuestionamiento**: Revisión técnica por agente para asegurar objetividad
4. **Decisión**: Integrar (puntuación 3+), mencionar (puntuación 2), o rechazar (puntuación 1)

### Organización de Archivos

| Ubicación | Contenido | Seguimiento |
|-----------|-----------|-------------|
| `docs/resource-evaluations/` | Evaluaciones finales (68 archivos) | Git rastreado (público) |
| `claudedocs/resource-evaluations/` | Documentos de trabajo, prompts, auditorías privadas | En gitignore (privado) |

### Grilla de Puntuación

| Puntuación | Acción |
|------------|--------|
| 5 | Crítico - Integrar inmediatamente (<24h) |
| 4 | Alto Valor - Integrar dentro de 1 semana |
| 3 | Moderado - Integrar cuando haya tiempo disponible |
| 2 | Marginal - Mención mínima u omitir |
| 1 | Bajo - Rechazar |

Ver metodología completa: [`docs/resource-evaluations/README.md`](docs/resource-evaluations/README.md)

## Consultas Rápidas

Para responder preguntas sobre Claude Code:
0. **Doc oficial de Anthropic (optimizada para LLM)**: `https://code.claude.com/docs/llms.txt` (índice ~65 páginas) o `https://code.claude.com/docs/llms-full.txt` (doc completa ~98KB) para los datos oficiales
1. Buscar primero en `machine-readable/reference.yaml` (tiene números de línea hacia la guía completa)
2. Usar esos números de línea para leer las secciones relevantes de `guide/ultimate-guide.md`
3. Revisar `examples/` para templates listos para usar
4. Revisar `guide/claude-code-releases.md` para features/cambios recientes
5. Si falta información o hay incertidumbre → pedir una búsqueda en Perplexity (comunidad, comparaciones, opiniones)
