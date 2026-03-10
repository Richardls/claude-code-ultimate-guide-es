---
name: release-notes
description: "Generar notas de release en múltiples formatos a partir de commits de git"
---

# Generador de Notas de Release

Genera notas de release en 3 formatos a partir de commits de git para releases de producción.

## Proceso

1. **Analizar Historial de Git**: Escanear commits desde el último tag de release
2. **Obtener Detalles de PR**: Obtener títulos, descripciones vía `gh api`
3. **Categorizar Cambios**: Agrupar por tipo (feat, fix, perf, etc.)
4. **Verificar Migraciones**: Detectar archivos de migración de base de datos
5. **Generar 3 Salidas**: CHANGELOG, cuerpo del PR, mensaje de comunicación
6. **Transformar Lenguaje**: Convertir jerga técnica a lenguaje de producto

## Formatos de Salida

### 1. Sección de CHANGELOG.md

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Summary
[Resumen de 1-2 oraciones de este release]

### New Features
#### [Feature Name] (#PR)
- **Description**: Funcionalidad agregada visible para el usuario
- **Impact**: Cómo beneficia a los usuarios

### Bug Fixes
- **[Module]**: Descripción (#issue, tracking-ID)

### Technical Improvements
- [Mejoras internas, refactorización, rendimiento]

### Database Migrations
[Si aplica - listar archivos de migración]

### Statistics
- PRs: X | Features: Y | Fixes: Z | Files changed: N
```

### 2. Cuerpo del PR de Release

Usa la plantilla de release de tu proyecto:
- `.github/PULL_REQUEST_TEMPLATE/release.md`
- `.github/pull_request_template_release.md`
- O ubicación personalizada especificada en la configuración del proyecto

### 3. Anuncio de Comunicación

Genera anuncio orientado al usuario (Slack, email, etc.):
- Lenguaje no técnico
- Enfoque en el impacto para el usuario
- Formato legible (emojis opcionales)

Ubicaciones de plantillas de ejemplo:
- `.github/COMMUNICATION_TEMPLATE/slack-release.md`
- `docs/templates/release-announcement.md`

## Alerta de Migración

**Si se detectan migraciones:**

```
╔══════════════════════════════════════════════════════════════════╗
║  ⚠️  [ATENCIÓN] MIGRACIONES DE BASE DE DATOS REQUERIDAS          ║
╠══════════════════════════════════════════════════════════════════╣
║  Este release contiene X migración(es):                           ║
║  • 20250110_add_user_preferences                                 ║
║  • 20250112_create_audit_log_table                               ║
║  Acción requerida: Ejecutar comando de migración después del     ║
║  despliegue                                                      ║
╚══════════════════════════════════════════════════════════════════╝
```

**Si no hay migraciones:**
```
✅ [OK] No se requieren migraciones de base de datos
```

## Transformación Técnica a Producto

Convierte commits técnicos en descripciones amigables para el usuario:

| Técnico | Lenguaje de Producto/Usuario |
|---------|------------------------------|
| "Optimize N+1 queries with DataLoader" | "Tiempos de carga más rápidos para listas" |
| "Implement AI embeddings with pgvector" | "Nueva función de búsqueda inteligente" |
| "Fix permissions scope bug" | "Se resolvió un problema de acceso para ciertos usuarios" |
| "Migration webpack -> Turbopack" | *Solo interno - no comunicar* |
| "Refactor React hooks architecture" | *Solo interno - no comunicar* |
| "Add rate limiting to API endpoints" | "Estabilidad y seguridad del sistema mejoradas" |

## Categorías de Commits

| Prefijo | Categoría | ¿Incluir en Anuncio? |
|---------|-----------|----------------------|
| `feat:` | Nuevas Funcionalidades | Sí |
| `fix:` | Correcciones de Bugs | Sí (si es visible para el usuario) |
| `perf:` | Rendimiento | Sí (simplificado) |
| `security:` | Seguridad | Sí |
| `refactor:` | Arquitectura | No |
| `chore:` | Mantenimiento | No |
| `docs:` | Documentación | No |
| `test:` | Tests | No |
| `build:` | Sistema de Build | No |
| `ci:` | CI/CD | No |

## Comandos a Ejecutar

```bash
# 1. Get last release tag
LAST_TAG=$(git tag --sort=-v:refname | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | head -n 1)

# 2. List commits since tag (excluding merges)
git log $LAST_TAG..HEAD --oneline --no-merges

# 3. Get commit details with PR numbers
git log $LAST_TAG..HEAD --format="%h %s" --no-merges

# 4. Check for migrations (adjust path to your ORM)
# Prisma:
git diff $LAST_TAG..HEAD --name-only -- prisma/migrations/
# Sequelize:
git diff $LAST_TAG..HEAD --name-only -- migrations/
# Django:
git diff $LAST_TAG..HEAD --name-only -- '**/migrations/*.py'
# Alembic:
git diff $LAST_TAG..HEAD --name-only -- alembic/versions/

# 5. Get PR details via GitHub CLI
gh api repos/{owner}/{repo}/pulls/{number}

# 6. Count statistics
TOTAL_PRS=$(git log $LAST_TAG..HEAD --oneline --merges | wc -l)
FEATURES=$(git log $LAST_TAG..HEAD --oneline --no-merges | grep -c 'feat:')
FIXES=$(git log $LAST_TAG..HEAD --oneline --no-merges | grep -c 'fix:')
```

## Versionado Semántico

Determina el número de versión basándote en los cambios:

| Tipo de Cambio | Incremento de Versión | Ejemplo |
|----------------|----------------------|---------|
| Cambio que rompe compatibilidad | MAJOR (X.0.0) | API eliminada, cambio incompatible |
| Nueva funcionalidad | MINOR (0.X.0) | Nueva funcionalidad, compatible con versiones anteriores |
| Corrección de bug / parche | PATCH (0.0.X) | Solo correcciones de bugs |

**Indicadores**:
- `BREAKING CHANGE:` en el cuerpo del commit → MAJOR
- Commits `feat:` presentes → MINOR
- Solo `fix:` / `perf:` → PATCH

## Integración con Flujo de Trabajo

Flujo de trabajo típico de release:

```
1. Verificar que todos los PRs estén mergeados a la rama develop
2. Ejecutar: /release-notes (o especificar versión/rango)
3. Revisar las salidas generadas para verificar precisión
4. Crear PR: develop -> main con etiqueta "release"
5. Agregar la sección generada del CHANGELOG a CHANGELOG.md
6. Usar el cuerpo generado del PR como descripción del PR
7. Después del merge: Crear y subir el tag de git
8. Publicar anuncio de comunicación (Slack/email/etc.)
9. Monitorear despliegue y migraciones
```

## Creación de Tag de Git

Después del merge del PR, crear tag anotado:

```bash
# Create annotated tag
git tag -a v1.2.3 -m "Release v1.2.3: Brief description"

# Push tag to remote
git push origin v1.2.3

# Or push all tags
git push --tags
```

## Personalización Específica del Proyecto

Adapta estas rutas a tu proyecto:

```
# Migration detection (adjust ORM path)
prisma/migrations/        → Tu directorio de migraciones del ORM
db/migrate/               → Migraciones de Rails
alembic/versions/         → Migraciones de Alembic

# Template files (create if needed)
.github/PULL_REQUEST_TEMPLATE/release.md
.github/COMMUNICATION_TEMPLATE/announcement.md
docs/templates/release-notes.md
```

## Consejos

- **Ejecuta desde la raíz del repositorio**: Asegura que los comandos de git funcionen correctamente
- **Autentica GitHub CLI**: Ejecuta `gh auth login` si es necesario
- **Revisa antes de publicar**: Siempre verifica el contenido generado
- **Cambios que rompen compatibilidad**: Busca `BREAKING CHANGE:` en los mensajes de commit
- **Issues vinculados**: Incluye números de issue/ticket para trazabilidad
- **Migraciones de base de datos**: Prueba en staging antes de producción

## Casos Límite

| Escenario | Comportamiento |
|-----------|----------------|
| No se encontraron tags | Iniciar desde el primer commit |
| Sin commits desde el último tag | Error: "Sin cambios para el release" |
| Múltiples tags en el mismo commit | Usar el más reciente por fecha |
| Tags de pre-release (v1.0.0-beta.1) | Excluir de la búsqueda de "último release" |
| Commits sin formato convencional | Categorizar como "Otros Cambios" |

## Ejemplos de Uso

```bash
# Generar notas de release desde el último tag hasta HEAD
/release-notes

# Especificar versión manualmente
/release-notes v1.5.0

# Especificar rango
/release-notes from v1.4.0 to HEAD

# Vista previa sin crear archivos
/release-notes --preview

# Incluir commits de pre-release
/release-notes --include-pre-release
```

Versión/Rango: $ARGUMENTS
