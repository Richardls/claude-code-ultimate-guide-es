---
name: release-notes-generator
description: Genera notas de release en 3 formatos (CHANGELOG.md, cuerpo de PR, anuncio de Slack) a partir de commits de git. Categoriza cambios automáticamente y convierte lenguaje técnico a mensajes amigables para el usuario. Úsalo al preparar una release de producción.
tags: [release-notes, changelog, slack, git, automation]
---

# Generador de notas de release

Genera notas de release completas en 3 formatos a partir de commits de git.

## Cuándo usar este skill

- Preparando una release de producción (develop -> main)
- Creando un PR de release con documentación adecuada
- Generando un anuncio de Slack para las partes interesadas
- Actualizando CHANGELOG.md con una nueva versión
- Analizando commits desde la última release

## Qué hace este skill

1. **Analiza el historial de Git**: Escanea commits desde la última etiqueta de release o versión especificada
2. **Obtiene detalles del PR**: Obtiene títulos, descripciones y etiquetas de PRs vía `gh api`
3. **Categoriza cambios**: Agrupa en features, correcciones de bugs, mejoras, seguridad, cambios incompatibles
4. **Genera 3 salidas**:
   - **Sección de CHANGELOG.md** (técnica, completa)
   - **Cuerpo del PR de release** (semi-técnica, con checklist)
   - **Mensaje de Slack** (orientado al producto, amigable para el usuario)
5. **Transforma el lenguaje**: Convierte jerga técnica a mensajes accesibles
6. **Alerta de migración**: Muestra una advertencia prominente si se requieren migraciones de base de datos

## Cómo usar

### Uso básico

```
Generate release notes since last release
```

```
Create release notes for version 0.18.0
```

### Con rango específico

```
Generate release notes from v0.17.0 to HEAD
```

### Solo vista previa

```
Preview release notes without writing files
```

## Formatos de salida

### 1. Sección de CHANGELOG.md

Formato técnico para desarrolladores:

```markdown
## [0.18.0] - 2025-12-08

### Objective
[Resumen de 1-2 oraciones]

### New Features
#### [Feature Name] (#PR)
- **Description**: ...
- **Impact**: ...

### Bug Fixes
- **[Module]**: Description (#issue, [error-tracker] ISSUE-XX)

### Technical Improvements
#### Performance / UI/UX / Architecture
- [Description]

### Database Migrations
[Si corresponde]

### Statistics
- PRs: X
- Features: Y
- Bugs: Z
```

### 2. Cuerpo del PR de release

Usa la plantilla de `.github/PULL_REQUEST_TEMPLATE/release.md`:
- Resumen del objetivo
- Features con enlaces a specs
- Correcciones de bugs con referencias al rastreador de errores
- Mejoras por categoría
- Instrucciones de migración
- Checklist de despliegue

### 3. Anuncio de Slack

Formato orientado al producto desde `.github/COMMUNICATION_TEMPLATE/slack-release.md`:
- **Enlace del PR** incluido para trazabilidad
- Lenguaje no técnico
- Enfoque en impacto al usuario (usuarios finales, administradores, partes interesadas)
- Emojis para legibilidad
- Resumen de estadísticas

## Integración con el flujo de trabajo

Este skill se integra con el flujo de trabajo de release:

```
1. Analyze commits: git log <last-tag>..HEAD
2. Determine version number (MAJOR.MINOR.PATCH)
3. Generate 3 outputs
4. Create PR develop -> main with "Release" label
5. Update CHANGELOG.md
6. After merge: create git tag
7. Generate Slack announcement
```

## Transformación de técnico a producto

El skill transforma automáticamente el lenguaje técnico:

| Técnico | Producto |
|---------|----------|
| "N+1 query optimization with DataLoader" | "Carga de listas más rápida" |
| "AI embeddings implementation with pgvector" | "Nueva búsqueda inteligente" |
| "Fix scope permissions in getPermissionScope()" | "Corrección de bug de permisos de acceso" |
| "Migration webpack -> Turbopack" | *No comunicar* |
| "React hooks refactoring" | *No comunicar* |
| "Fix N+1 in user loaders" | "Mejora de rendimiento" |
| "Add retry logic for DB connection errors" | "Mayor estabilidad de conexión" |

## Categorías de commits

Los commits se categorizan por prefijo de conventional commits:

| Prefijo | Categoría | ¿Incluir en Slack? |
|---------|----------|-------------------|
| `feat:` | Nuevas funcionalidades | Sí |
| `fix:` | Correcciones de bugs | Sí (si afecta al usuario) |
| `perf:` | Rendimiento | Sí (simplificado) |
| `security:` | Seguridad | Sí |
| `refactor:` | Arquitectura | No |
| `chore:` | Mantenimiento | No |
| `docs:` | Documentación | No |
| `test:` | Pruebas | No |
| `style:` | Estilo | No |

## Formato de salida en consola

Al generar notas de release, SIEMPRE muestra un resumen claro en la consola con:

### Alerta de migración (CRÍTICA)

Si se detectan migraciones, mostrar de manera prominente:

```
╔══════════════════════════════════════════════════════════════════╗
║  ⚠️  [WARNING] DATABASE MIGRATIONS REQUIRED                      ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  This release contains X migration(s):                           ║
║                                                                  ║
║  • 20251210123456_add_feature_description                        ║
║  • 20251211094532_update_status_enum                             ║
║                                                                  ║
║  Action required BEFORE deployment:                              ║
║  → Run: [migration-command]                                      ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

Si NO hay migraciones:

```
✅ [OK] No database migrations required
```

### Método de detección

Buscar nuevos archivos de migración desde la última release:

```bash
# Find new migrations since last tag
git diff <last-tag>..HEAD --name-only -- migrations/
```

## Ejemplo

**Usuario**: "Generate release notes since v0.17.0"

**Salida**:

```
Analyzing commits from v0.17.0 to HEAD...

Found:
- 15 commits
- 8 PRs merged
- 2 new features
- 5 bug fixes
- 3 improvements

╔══════════════════════════════════════════════════════════════════╗
║  ⚠️  [WARNING] DATABASE MIGRATIONS REQUIRED                      ║
╠══════════════════════════════════════════════════════════════════╣
║  This release contains 1 migration(s):                           ║
║  • 20251208143021_add_user_preferences                           ║
║  Action required: [migration-command]                             ║
╚══════════════════════════════════════════════════════════════════╝

--- CHANGELOG.md Section ---
[Technical format output]

--- PR Release Body ---
[Semi-technical format output]

--- Slack Announcement ---
[Product-focused format output]

Write to files? (CHANGELOG.md, clipboard for PR/Slack)
```

## Comandos utilizados

```bash
# Get last release tag
git tag --sort=-v:refname | head -n 1

# List commits since tag
git log <tag>..HEAD --oneline --no-merges

# Get PR details
gh api repos/{owner}/{repo}/pulls/{number}

# Get commit details
git show --stat <sha>
```

## Consejos

- Ejecuta desde la raíz del repositorio
- Asegúrate de que `gh` CLI esté autenticado
- Revisa el contenido generado antes de publicar
- Ajusta el lenguaje de producto para tu audiencia
- Usa `--preview` para ver la salida sin escribir archivos

## Archivos de referencia

- `assets/changelog-template.md` - Plantilla de sección de CHANGELOG
- `assets/slack-template.md` - Plantilla de anuncio de Slack
- `references/tech-to-product-mappings.md` - Reglas de transformación
- `references/commit-categories.md` - Reglas de categorización

## Skills relacionados

- `github-actions-templates` - Para flujos de CI/CD
- `changelog-generator` - Inspiración original (ComposioHQ)
