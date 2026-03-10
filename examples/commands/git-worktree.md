---
name: git-worktree
description: "Crear git worktrees aislados para desarrollo de features sin cambiar de branch"
---

# Configuración de Git Worktree

Crea git worktrees aislados para desarrollo de features sin cambiar de branch.

**Principio fundamental:** Selección inteligente de directorio + optimización de symlinks + verificación en segundo plano = aislamiento rápido y confiable.

**Requiere:** Git 2.5.0+ (Julio 2015)

**Comandos complementarios:** [`/git-worktree-status`](./git-worktree-status.md) | [`/git-worktree-remove`](./git-worktree-remove.md) | [`/git-worktree-clean`](./git-worktree-clean.md)

## Proceso

1. **Validar Nombre del Branch**: Verificar convención de nombres y conflictos
2. **Verificar Directorios Existentes**: `.worktrees/` o `worktrees/`
3. **Verificar .gitignore**: Asegurar que el directorio de worktree esté ignorado
4. **Crear Worktree**: `git worktree add`
5. **Symlink de Dependencias**: Reutilizar `node_modules/` del worktree principal
6. **Detectar Proveedor de Base de Datos**: Verificar capacidad de branching de BD
7. **Instalar Dependencias**: Auto-detectar package manager (si no se usa symlink)
8. **Ejecutar Verificación en Segundo Plano**: Type check + tests en background
9. **Reportar Ubicación**: Confirmar listo con estado

## Flags

| Flag | Efecto |
|------|--------|
| `--fast` | Omitir instalación de dependencias y tests de línea base |
| `--isolated` | Instalación fresca de `node_modules` (sin symlink) |
| `--skip-install` | Omitir instalación de dependencias, mantener tests de línea base |

## Validación de Nombre de Branch

```bash
# Auto-prefix based on naming convention
# "auth" → "feat/auth" (default prefix)
# "fix/login-bug" → kept as-is
# "refactor/db-layer" → kept as-is

# Accepted prefixes: feat/, fix/, refactor/, chore/, docs/, test/, perf/
# If no prefix → default to feat/

# Reject invalid characters
echo "$BRANCH_NAME" | grep -qE '^[a-zA-Z0-9/_-]+$' || exit 1

# Check branch doesn't already exist
git show-ref --verify --quiet "refs/heads/$BRANCH_NAME" && echo "Branch already exists" && exit 1
```

## Selección de Directorio

### Orden de Prioridad

```bash
# 1. Check existing directories
ls -d .worktrees 2>/dev/null     # Preferred (hidden)
ls -d worktrees 2>/dev/null      # Alternative

# 2. Check CLAUDE.md for preference
grep -i "worktree.*director" CLAUDE.md 2>/dev/null

# 3. Ask user if neither exists
```

**Si ambos existen:** `.worktrees/` gana.

## Verificación de Seguridad

**Para directorios locales del proyecto:**

```bash
# Check if directory in .gitignore
grep -q "^\.worktrees/$" .gitignore || grep -q "^worktrees/$" .gitignore
```

**Si NO está en .gitignore:**
1. Agregar línea a .gitignore
2. Commitear el cambio
3. Proceder con la creación del worktree

**Por qué es crítico:** Previene commitear accidentalmente el contenido del worktree.

## Pasos de Creación

```bash
# 1. Detect project name
project=$(basename "$(git rev-parse --show-toplevel)")

# 2. Create worktree with new branch
git worktree add .worktrees/$BRANCH_NAME -b $BRANCH_NAME

# 3. Navigate
cd .worktrees/$BRANCH_NAME
```

## Optimización de Dependencias (Node.js)

**Comportamiento por defecto:** Symlink de `node_modules` desde el worktree principal para evitar instalaciones duplicadas (~30s ahorrados).

```bash
# Symlink node_modules (default, unless --isolated)
if [ -d "../../node_modules" ] && [ ! "$ISOLATED" = true ]; then
  ln -s "$(cd ../.. && pwd)/node_modules" node_modules
  echo "Symlinked node_modules from main worktree"
fi

# With --isolated: fresh install
if [ "$ISOLATED" = true ]; then
  pnpm install   # or npm/yarn based on lockfile detection
fi
```

**Cuándo usar `--isolated`:**
- Cambios de schema que requieren diferentes versiones de paquetes
- Probar actualizaciones de dependencias
- Depurar problemas de `node_modules`

## Auto-Detección de Setup (Multi-Stack)

```bash
# Node.js (if not symlinked)
if [ -f package.json ] && [ ! -L node_modules ]; then
  pnpm install   # Detect from lockfile: pnpm-lock.yaml / yarn.lock / package-lock.json
fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

## Verificación en Segundo Plano

**En lugar de bloquear con la suite de tests completa, ejecuta la verificación en segundo plano:**

```bash
# Create log directory
mkdir -p .worktree-logs

# Background type check (Node.js)
if [ -f tsconfig.json ]; then
  npx tsc --noEmit > .worktree-logs/typecheck.log 2>&1 &
  echo "Type check running in background (check with /git-worktree-status)"
fi

# Background test run
if [ -f package.json ]; then
  npx vitest run --reporter=json > .worktree-logs/tests.log 2>&1 &
  echo "Tests running in background (check with /git-worktree-status)"
fi
```

**Con `--fast`:** Omitir toda verificación.

## Reporte Final

```
Worktree ready at <full-path>
Branch: feat/auth (created from main)
Dependencies: symlinked from main worktree
Background checks: type check + tests running
Check status: /git-worktree-status

Ready to implement <feature-name>
```

## Sugerencia de Branch de Base de Datos

**Después de crear el worktree, detectar el proveedor de base de datos y sugerir aislamiento.**

### Referencia Rápida de Comandos

| Proveedor | Comando Sugerido |
|-----------|-----------------|
| **Neon** | `neonctl branches create --name <branch> --parent main` |
| **PlanetScale** | `pscale branch create <db> <branch>` |
| **Local Postgres** | `psql -c "CREATE SCHEMA <schema>;"` |
| **Otro** | Setup manual o BD compartida |

**Ejemplo de salida:**

```
Worktree created at .worktrees/feat/auth

DB Isolation: neonctl branches create --name feat-auth --parent main
   Then update .env with new DATABASE_URL
   Full guide: ../workflows/database-branch-setup.md
```

### Setup de .worktreeinclude

**Crítico para variables de entorno:**

```bash
# .worktreeinclude (at project root)
.env
.env.local
.env.development
**/.claude/settings.local.json
```

**Por qué:** Sin esto, los archivos `.env` no se copiarán a los worktrees.

### Cuándo Crear un Branch de Base de Datos

| Escenario | ¿Crear Branch? |
|-----------|----------------|
| Migraciones de schema | Sí |
| Refactorización de modelo de datos | Sí |
| Corrección de bug (sin cambio de schema) | No |
| Experimentos de rendimiento | Sí |

**Ver:** [Guía de Setup de Branch de Base de Datos](../workflows/database-branch-setup.md) para flujos de trabajo completos.

## Referencia Rápida

| Situación | Acción |
|-----------|--------|
| `.worktrees/` existe | Usarlo (verificar .gitignore) |
| `worktrees/` existe | Usarlo (verificar .gitignore) |
| Ambos existen | Usar `.worktrees/` |
| Ninguno existe | Verificar CLAUDE.md, luego preguntar al usuario |
| No está en .gitignore | Agregar + commitear inmediatamente |
| Sin prefijo de branch | Auto-prefijo con `feat/` |
| Proyecto Node.js | Symlink de `node_modules` por defecto |
| Flag `--fast` | Omitir instalación + tests |
| Flag `--isolated` | Instalación fresca de `node_modules` |
| Neon detectado | Sugerir `neonctl branches create` |
| PlanetScale detectado | Sugerir `pscale branch create` |
| Sin .worktreeinclude | Crear con patrón `.env` |

## Errores Comunes

**Omitir verificación de .gitignore**
- El contenido del worktree queda rastreado, contamina el git status

**Asumir la ubicación del directorio**
- Seguir la prioridad: existente > CLAUDE.md > preguntar

**Instalar node_modules completo en cada worktree**
- Desperdicia disco y tiempo. Usa symlink por defecto, `--isolated` solo cuando sea necesario

**No copiar .env al worktree**
- Síntoma: Claude falla con "DATABASE_URL not found"
- Corrección: Agregar `.env` a `.worktreeinclude`

**Usar base de datos compartida para cambios de schema**
- Síntoma: Conflictos de migración, entorno de desarrollo roto
- Corrección: Crear branch de base de datos antes de modificar el schema

## Uso

```
/git-worktree auth
/git-worktree fix/session-bug
/git-worktree feature/new-api --fast
/git-worktree refactor/db-layer --isolated
```

Branch name: $ARGUMENTS