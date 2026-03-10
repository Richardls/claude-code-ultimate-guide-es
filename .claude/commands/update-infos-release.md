---
name: update-infos-release
description: Actualizar seguimiento de releases de Claude Code (guía + landing + bump de versión)
argument-hint: "[bump-type]"
---

# Flujo de Trabajo de Gestión de Releases

Automatiza el seguimiento de releases de Claude Code y la gestión de versiones de la guía.

## Uso

```
/update-infos-release          # Actualizar solo releases de CC (sin bump de versión de la guía)
/update-infos-release patch    # Actualizar CC + bump patch de la guía (3.9.11 → 3.9.12)
/update-infos-release minor    # Actualizar CC + bump minor de la guía (3.9.11 → 3.10.0)
/update-infos-release major    # Actualizar CC + bump major de la guía (3.9.11 → 4.0.0)
```

## Pasos del flujo de trabajo

### 1. Verificar nuevas releases de Claude Code

```bash
./scripts/update-cc-releases.sh
```

Si se detectan nuevas versiones, continuar. De lo contrario, detenerse.

### 2. Actualizar seguimiento de releases de Claude Code

**Archivos a actualizar:**
- `machine-readable/claude-code-releases.yaml`
- `guide/claude-code-releases.md`
- `claude-code-ultimate-guide-landing/index.html` (badge + sección)

**Proceso:**
1. Leer las notas de la última release desde la salida del comando
2. Extraer versión, fecha y puntos destacados (2-4 features clave máximo)
3. Actualizar el YAML con puntos destacados condensados
4. Actualizar el Markdown con detalles expandidos
5. Actualizar el badge de versión del landing
6. Si hay features importantes, actualizar la sección #releases del landing (mantener las 5 principales)

**Reglas de condensación para YAML:**
- ⭐ Las features importantes llevan emoji de estrella
- Breaking changes → array `breaking:`
- Bug fixes → línea única
- 2-4 puntos destacados máximo (enfocarse en cambios visibles para el usuario)
- Omitir cambios internos/SDK a menos que sean breaking

### 3. Bump de versión de la guía (si se solicita)

**Si se especifica bump-type:**

```bash
# Leer versión actual
cat VERSION

# Hacer bump de versión
# patch: 3.9.11 → 3.9.12
# minor: 3.9.11 → 3.10.0
# major: 3.9.11 → 4.0.0

# Actualizar archivo VERSION
echo "X.Y.Z" > VERSION

# Sincronizar versión en los docs
./scripts/sync-version.sh
```

**Archivos sincronizados por el script:**
- `README.md`
- `guide/cheatsheet.md`
- `guide/ultimate-guide.md`
- `machine-readable/reference.yaml`

### 4. Actualizar CHANGELOG.md

**Agregar entrada:**

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Documentation

- **Claude Code Releases**: Updated tracking to vA.B.C
  - [Feature 1]
  - [Feature 2]
  - [Feature 3]

[Si hay bump de versión de la guía:]
### Version Bump

- Bumped guide version: [old] → [new]
- Reason: [major features added / significant updates / breaking changes in CC]
```

### 5. Verificar sincronización

```bash
./scripts/check-landing-sync.sh
```

**Salida esperada:**
```
✅ Version guide:    X.Y.Z
✅ Templates:        N
✅ Quiz questions:   N
✅ Guide lines:      N
✅ Claude Code:      vA.B.C
```

Si hay discrepancias, corregir antes de hacer commit.

### 6. Commit y push

**Dos repositorios a actualizar:**

#### Repositorio de la Guía

```bash
cd /Users/florianbruniaux/Sites/perso/claude-code-ultimate-guide

git add \
  VERSION \
  CHANGELOG.md \
  README.md \
  guide/cheatsheet.md \
  guide/ultimate-guide.md \
  guide/claude-code-releases.md \
  machine-readable/reference.yaml \
  machine-readable/claude-code-releases.yaml

# Si hay bump de versión:
git commit -m "release: vX.Y.Z

- Update Claude Code releases tracking (vOLD → vNEW)
- [Bump type]: vOLD_GUIDE → vNEW_GUIDE
- Update CHANGELOG with release details

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"

# Si solo hay releases de CC:
git commit -m "docs: update Claude Code releases to vA.B.C

- Update latest tracked version: vOLD → vNEW
- Add vNEW highlights: [feature1], [feature2], [feature3]
- [Any breaking changes or fixes]
- Update dates: YYYY-MM-DD

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"

git push
```

#### Repositorio del Landing

```bash
cd /Users/florianbruniaux/Sites/perso/claude-code-ultimate-guide-landing

git add index.html

git commit -m "chore: sync with guide vX.Y.Z

- Update Claude Code version badge: vOLD → vNEW
[Si se actualizó la sección de releases:]
- Update releases timeline with vNEW features
- Maintain top 5 notable releases
- Maintain landing/guide synchronization

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"

git push
```

### 7. Resumen de salida

Mostrar al usuario:

```
✅ Actualización de Release Completa

Repositorio de la Guía:
- Versión: [old] → [new]
- Claude Code: vA.B.C
- Commit: [hash]
- Archivos: [count] actualizados

Repositorio del Landing:
- Badge de Claude Code: vA.B.C
- Commit: [hash]
- Archivos: [count] actualizados

Sincronización: ✅ Todo sincronizado

Pasos siguientes:
1. Verificar el despliegue en GitHub Pages: https://florianbruniaux.github.io/claude-code-ultimate-guide-landing/
2. Comprobar que el badge de versión se muestra correctamente
3. [Si es release mayor] Actualizar redes sociales / anuncios
```

## Manejo de errores

**Si no hay nuevas versiones de Claude Code:**
```
ℹ️ No se detectaron nuevas releases de Claude Code.
Versión rastreada actual: vX.Y.Z
Última disponible: vX.Y.Z

Abortando. No hay nada que actualizar.
```

**Si la verificación de sincronización falla:**
```
❌ La verificación de sincronización falló:
[Lista de discrepancias]

Por favor corrige manualmente antes de hacer commit.
Ejecuta: ./scripts/check-landing-sync.sh
```

**Si las operaciones de git fallan:**
```
❌ Operación de git falló: [error]

Se requiere intervención manual.
Verifica: git status
```

## Ejemplos

### Ejemplo 1: Actualizar solo releases de CC

```
Usuario: /update-infos-release

Salida:
✅ Nueva release de Claude Code detectada: v2.1.15
   Fecha: 2026-01-22
   Puntos destacados:
   - Nueva feature X
   - Corrección de Y
   - Mejora Z

Actualizando archivos de seguimiento...
✅ YAML actualizado
✅ Markdown actualizado
✅ Badge del landing actualizado

Verificando sincronización... ✅ Todo sincronizado

Haciendo commit de los cambios...
✅ Guía: commit abc1234
✅ Landing: commit def5678

✅ Actualización de Release Completa
```

### Ejemplo 2: Actualizar CC + bump minor

```
Usuario: /update-infos-release minor

Salida:
✅ Nueva release de Claude Code detectada: v2.2.0
   Release mayor con features significativas

Versión actual de la guía: 3.9.11
Bumping a: 3.10.0 (minor)

Actualizando archivos...
✅ Seguimiento de Claude Code actualizado
✅ Versión de la guía bumped
✅ CHANGELOG actualizado
✅ Todos los docs sincronizados

Verificando sincronización... ✅ Todo sincronizado

Haciendo commit de los cambios...
✅ Guía: commit abc1234 (8 archivos)
✅ Landing: commit def5678 (1 archivo)

✅ Actualización de Release Completa (v3.10.0)
```

## Notas de implementación

- **Atomicidad**: Si cualquier paso falla, revertir cambios de git (`git reset --hard`)
- **Idempotencia**: Se puede ejecutar múltiples veces de forma segura
- **Validación**: Siempre verificar la sincronización antes de hacer commit
- **Confirmación del usuario**: Preguntar antes del bump de versión si es ambiguo
- **Valores predeterminados inteligentes**: Sin bump = solo actualización de CC

## Comandos relacionados

- `/version` - Verificar versiones actuales (guía + CC)
- `/changelog` - Ver entradas recientes del CHANGELOG
- `/sync` - Ejecutar verificación de sincronización sin actualizaciones
