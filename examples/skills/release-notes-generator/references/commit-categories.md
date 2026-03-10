# Reglas de categorización de commits

Este documento define cómo categorizar commits basándose en el formato de Conventional Commits.

## Categorías primarias

### Funcionalidades (`feat:`)
**CHANGELOG**: New Features
**Slack**: Sí - siempre incluir
**Ejemplos**:
- `feat(dashboard): add export report system`
- `feat(search): add fuzzy matching`
- `feat(api): add batch operations endpoint`

### Correcciones de bugs (`fix:`)
**CHANGELOG**: Bug Fixes
**Slack**: Sí - si afecta al usuario; No - si es interno
**Ejemplos**:
- `fix(auth): correct token refresh flow` -> Incluir en Slack
- `fix(test): correct mock setup` -> NO incluir en Slack

### Rendimiento (`perf:`)
**CHANGELOG**: Technical Improvements > Performance
**Slack**: Sí - simplificado ("Mejora de rendimiento")
**Ejemplos**:
- `perf(api): optimize N+1 queries with batching`
- `perf(build): reduce bundle size by 30%`

### Seguridad (`security:` o `fix(security):`)
**CHANGELOG**: Security
**Slack**: Sí - siempre, con nivel de detalle apropiado
**Ejemplos**:
- `security: fix CVE-2025-55182 dependency RCE`
- `fix(security): prevent XSS in user input`

## Categorías secundarias (solo CHANGELOG)

### Refactoring (`refactor:`)
**CHANGELOG**: Technical Improvements > Architecture
**Slack**: No
**Ejemplos**:
- `refactor(hooks): migrate to new pattern`
- `refactor(permissions): extract to service layer`

### Documentación (`docs:`)
**CHANGELOG**: Documentation (si es significativo)
**Slack**: No
**Ejemplos**:
- `docs: update CLAUDE.md with new patterns`
- `docs(api): add endpoint documentation`

### Pruebas (`test:`)
**CHANGELOG**: Tests (solo conteo)
**Slack**: No
**Ejemplos**:
- `test(api): add endpoint integration tests`
- `test(e2e): add workflow tests`

### Tareas (`chore:`)
**CHANGELOG**: No (a menos que sea significativo)
**Slack**: No
**Ejemplos**:
- `chore: update dependencies`
- `chore(ci): fix workflow permissions`

### Estilo (`style:`)
**CHANGELOG**: No
**Slack**: No
**Ejemplos**:
- `style: apply prettier formatting`
- `style(eslint): fix linting errors`

## Patrones de scope

Scopes comunes:

| Scope | Área |
|-------|------|
| `auth` | Autenticación |
| `billing` | Facturación y pagos |
| `api` | Endpoints de API |
| `ui` | Componentes de UI |
| `dashboard` | Funcionalidades del dashboard |
| `notifications` | Sistema de notificaciones |
| `search` | Funcionalidad de búsqueda |
| `user` | Gestión de usuarios |
| `db` | Base de datos y migraciones |
| `permissions` | Sistema de permisos |
| `admin` | Panel de administración |

## Cambios incompatibles

Indicados por `!` después de type/scope o `BREAKING CHANGE:` en el footer:
- `feat(api)!: change status enum`
- `fix(auth)!: require new token format`

**CHANGELOG**: Sección de Breaking Changes
**Slack**: Sí - con instrucciones de migración

## Extracción de número de PR

Extraer números de PR de:
1. Mensaje del commit: `(#123)`
2. Merge commit: `Merge pull request #123`
3. API de GitHub: referencia cruzada con SHA del commit

## Vinculación con issues del rastreador de errores

Patrones a buscar:
- `[error-tracker]: PROJECT-XX`
- `fixes PROJECT-XX`
- `closes #XX` (issue de GitHub)

## Cálculo de estadísticas

Contar para las estadísticas de la release:
- **PRs**: Números de PR únicos
- **Features**: Commits `feat:`
- **Bugs**: Commits `fix:` (excluyendo test/internos)
- **Mejoras**: `perf:` + `refactor:` + mejoras de UI
- **Seguridad**: Commits `security:`
- **Incompatibles**: Commits con `!` o `BREAKING CHANGE`
