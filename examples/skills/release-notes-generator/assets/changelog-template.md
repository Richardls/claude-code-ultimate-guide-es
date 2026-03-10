# Plantilla de sección de CHANGELOG

Usa esta plantilla para generar entradas de CHANGELOG.md.

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Objective
[Resumen de 1-2 oraciones de esta release]

### New Features

#### [Feature Name] (#PR_NUMBER)
- **Description** : [Descripción funcional clara]
- **Spec link** : [Enlace a la spec si está disponible]
- **Impacted components** : `component-a`, `service-b`, etc.
- **Impact** : [Quién se ve afectado: Usuarios finales / Administradores / Todos]

### Bug Fixes

#### [Module/Component] (#PR_NUMBER)
- **Issue** : [Descripción del bug]
- **Cause** : [Causa raíz identificada]
- **Fix** : [Descripción de la corrección]
- **[Error tracker]** : PROJECT-XX (si corresponde)

### Technical Improvements

#### Performance
- [Descripción de la optimización con impacto medible si es posible]

#### UI/UX
- [Descripción de la mejora de interfaz]

#### Architecture
- [Descripción del refactoring significativo]

### Security
- **[CVE-XXXX-XXXXX]** : [Descripción e impacto]

### Database Migrations

#### Deployment Process

**Paso 1: Aplicar migraciones**
```bash
[migration-command]
```

**Paso 2: Scripts de migración de datos** (si corresponde)
```bash
[data-migration-command]
```

**Verificación post-migración**
```sql
-- Verification queries
SELECT COUNT(*) FROM [table];
```

### Breaking Changes

**Ninguno** o:

- **[Component/API]** : Descripción del cambio incompatible
  - **Migración requerida** : Cómo migrar
  - **Impacto** : Quién se ve afectado

### Deprecations

**Ninguno** o:

- **[Feature X]** : Deprecado en esta versión
  - **Razón** : Por qué
  - **Alternativa** : Qué usar en su lugar
  - **Eliminación planificada** : Versión X.Y.Z

### Tests
- [X] pruebas unitarias para [feature]
- [X] pruebas de integración para [module]

### Statistics
- **PRs** : #XX, #YY, #ZZ
- **Archivos afectados** : XX+
- **Nuevas tablas** : [lista si corresponde]
- **Migraciones** : X migraciones
- **Cambios incompatibles** : 0

### Links
- PR: https://github.com/{owner}/{repo}/pull/XXX
- PRs incluidos : #XX, #YY, #ZZ
- Issues de [Error tracker] : PROJECT-XX
```
