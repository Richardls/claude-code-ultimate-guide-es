---
name: git-worktree-status
description: "Verificar el estado de las tareas de verificación en segundo plano ejecutándose en un git worktree"
---

# Estado de Git Worktree

Verifica las tareas de verificación en segundo plano (type check, tests, build) lanzadas por `/git-worktree`.

**Principio fundamental:** Retroalimentación no bloqueante sobre la salud del worktree sin interrumpir el flujo de desarrollo.

**Parte de:** [Suite de Ciclo de Vida de Worktree](./git-worktree.md) | [`/git-worktree`](./git-worktree.md) | [`/git-worktree-remove`](./git-worktree-remove.md) | [`/git-worktree-clean`](./git-worktree-clean.md)

## Proceso

1. **Detectar Worktree Actual**: Verificar que estamos dentro de un git worktree
2. **Verificar Archivos de Log**: Leer `.worktree-logs/` para resultados de tareas en segundo plano
3. **Parsear Resultados**: Extraer conteos de aprobados/fallidos, errores
4. **Reportar Estado**: Resumen con códigos de color y próximos pasos accionables

## Detección de Worktree

```bash
# Check if inside a worktree (not main repo)
git rev-parse --git-common-dir 2>/dev/null | grep -q "\.git/worktrees" || {
  echo "Not inside a worktree. Use from a worktree directory."
  exit 1
}

# Get worktree info
WORKTREE_PATH=$(git rev-parse --show-toplevel)
BRANCH=$(git rev-parse --abbrev-ref HEAD)
MAIN_REPO=$(git rev-parse --git-common-dir | sed 's|/\.git/worktrees/.*||')
```

## Verificaciones de Tareas en Segundo Plano

### Estado de Type Check

```bash
LOG=".worktree-logs/typecheck.log"

if [ -f "$LOG" ]; then
  if grep -q "error TS" "$LOG"; then
    ERROR_COUNT=$(grep -c "error TS" "$LOG")
    echo "Type check: FAIL ($ERROR_COUNT errors)"
    # Show first 5 errors
    grep "error TS" "$LOG" | head -5
  else
    echo "Type check: PASS"
  fi
elif pgrep -f "tsc --noEmit" > /dev/null; then
  echo "Type check: RUNNING..."
else
  echo "Type check: NOT RUN"
fi
```

### Estado de Tests

```bash
LOG=".worktree-logs/tests.log"

if [ -f "$LOG" ]; then
  if grep -q '"numFailedTests":0' "$LOG"; then
    TOTAL=$(grep -o '"numTotalTests":[0-9]*' "$LOG" | cut -d: -f2)
    echo "Tests: PASS ($TOTAL tests)"
  else
    FAILED=$(grep -o '"numFailedTests":[0-9]*' "$LOG" | cut -d: -f2)
    echo "Tests: FAIL ($FAILED failures)"
    # Show failed test names
    grep '"fullName"' "$LOG" | head -5
  fi
elif pgrep -f "vitest run" > /dev/null; then
  echo "Tests: RUNNING..."
else
  echo "Tests: NOT RUN"
fi
```

### Estado de Build

```bash
LOG=".worktree-logs/build.log"

if [ -f "$LOG" ]; then
  if [ $? -eq 0 ]; then
    echo "Build: PASS"
  else
    echo "Build: FAIL"
    tail -10 "$LOG"
  fi
elif pgrep -f "cargo build\|next build\|go build" > /dev/null; then
  echo "Build: RUNNING..."
else
  echo "Build: NOT RUN"
fi
```

## Formato del Reporte

```
Worktree Status: .worktrees/feat/auth
Branch: feat/auth (from main, 3 commits ahead)

Checks:
  Type check:  PASS
  Tests:       PASS (142 tests)
  Build:       NOT RUN

Dependencies: symlinked from main
Disk usage: 2.3 MB (excl. node_modules)

Log files: .worktree-logs/
```

**Si se detectan fallas:**

```
Worktree Status: .worktrees/feat/auth
Branch: feat/auth (from main, 3 commits ahead)

Checks:
  Type check:  FAIL (3 errors)
    src/auth.ts:42 - error TS2345: Argument of type 'string' is not assignable
    src/auth.ts:67 - error TS2304: Cannot find name 'AuthConfig'
    src/middleware.ts:12 - error TS7006: Parameter 'req' implicitly has an 'any' type
  Tests:       FAIL (2 failures)
    auth.test.ts > should validate token
    auth.test.ts > should reject expired token
  Build:       NOT RUN

Action: Fix type errors before proceeding. Run `npx tsc --noEmit` for full output.
```

## Gestión de Logs

```bash
# Clean old logs (useful for re-running checks)
rm -rf .worktree-logs/*.log

# Re-run all checks
npx tsc --noEmit > .worktree-logs/typecheck.log 2>&1 &
npx vitest run --reporter=json > .worktree-logs/tests.log 2>&1 &
```

## Referencia Rápida

| Situación | Salida |
|-----------|--------|
| Todas las verificaciones pasan | Estado verde, listo para trabajar |
| Verificaciones aún ejecutándose | "RUNNING..." con PID |
| Errores de tipo encontrados | Conteo de errores + primeros 5 errores |
| Tests fallidos | Conteo de fallas + nombres de tests fallidos |
| Sin logs encontrados | "NOT RUN" (se usó `--fast` o logs eliminados) |
| No está en worktree | Mensaje de error con instrucciones |

## Uso

```
/git-worktree-status
```

No se necesitan argumentos. Ejecuta desde dentro de cualquier directorio de worktree.