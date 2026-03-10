---
name: git-worktree-remove
description: "Eliminar de forma segura un git worktree con limpieza de branch y verificaciones de seguridad"
---

# Eliminar Git Worktree

Elimina de forma segura un solo git worktree con limpieza de branch, verificación de merge y teardown de branch de base de datos.

**Principio fundamental:** Verificaciones de seguridad primero, luego eliminación limpia de worktree + branch + recursos de BD.

**Parte de:** [Suite de Ciclo de Vida de Worktree](./git-worktree.md) | [`/git-worktree`](./git-worktree.md) | [`/git-worktree-status`](./git-worktree-status.md) | [`/git-worktree-clean`](./git-worktree-clean.md)

## Proceso

1. **Validar Objetivo**: Identificar el worktree a eliminar
2. **Verificación de Seguridad**: Proteger branches main/develop
3. **Verificar Estado de Merge**: Advertir si el branch tiene cambios no fusionados
4. **Verificar Cambios Sin Commitear**: Advertir si el worktree tiene estado sucio
5. **Eliminar Worktree**: `git worktree remove`
6. **Eliminar Branch Local**: `git branch -d` (o `-D` con confirmación)
7. **Eliminar Branch Remoto**: `git push origin --delete` (con confirmación)
8. **Recordatorio de Limpieza de BD**: Sugerir eliminación de branch de BD si aplica
9. **Podar Referencias**: `git worktree prune`

## Verificaciones de Seguridad

### Branches Protegidos

```bash
# Never remove worktrees for these branches (configurable)
PROTECTED_BRANCHES="main master develop staging production"

if echo "$PROTECTED_BRANCHES" | grep -qw "$BRANCH"; then
  echo "BLOCKED: Cannot remove worktree for protected branch '$BRANCH'"
  echo "Protected branches: $PROTECTED_BRANCHES"
  exit 1
fi
```

### Cambios Sin Commitear

```bash
cd "$WORKTREE_PATH"
if [ -n "$(git status --porcelain)" ]; then
  echo "WARNING: Worktree has uncommitted changes:"
  git status --short
  echo ""
  echo "Options:"
  echo "  1. Commit changes first"
  echo "  2. Force remove (--force)"
  echo "  3. Cancel"
  # Wait for user decision
fi
```

### Estado de Merge

```bash
# Check if branch is merged into main
MAIN_BRANCH=$(git symbolic-ref refs/remotes/origin/HEAD | sed 's@^refs/remotes/origin/@@')

if git merge-base --is-ancestor "$BRANCH" "$MAIN_BRANCH" 2>/dev/null; then
  echo "Branch '$BRANCH' is merged into $MAIN_BRANCH. Safe to delete."
  MERGED=true
else
  echo "WARNING: Branch '$BRANCH' is NOT merged into $MAIN_BRANCH."
  echo "You may lose work if you delete this branch."
  MERGED=false
fi
```

## Pasos de Eliminación

```bash
# 1. Remove the worktree
git worktree remove "$WORKTREE_PATH"
# If dirty state and user confirmed force:
# git worktree remove --force "$WORKTREE_PATH"

# 2. Delete local branch
if [ "$MERGED" = true ]; then
  git branch -d "$BRANCH"
else
  echo "Delete unmerged branch '$BRANCH'? (requires confirmation)"
  # On confirmation:
  git branch -D "$BRANCH"
fi

# 3. Delete remote branch (with confirmation)
if git ls-remote --heads origin "$BRANCH" | grep -q "$BRANCH"; then
  echo "Delete remote branch 'origin/$BRANCH'?"
  # On confirmation:
  git push origin --delete "$BRANCH"
fi

# 4. Prune stale references
git worktree prune
```

## Limpieza de Branch de Base de Datos

**Después de eliminar el worktree, recordar sobre branches de base de datos asociados:**

```bash
# Detect database provider (same logic as /git-worktree)
if [ -f ".env" ] && grep -q "neon" ".env"; then
  echo ""
  echo "DB Cleanup: neonctl branches delete $BRANCH_SLUG"
elif [ -f ".pscale.yml" ]; then
  echo ""
  DB_NAME=$(grep 'database:' .pscale.yml | awk '{print $2}')
  echo "DB Cleanup: pscale branch delete $DB_NAME $BRANCH_SLUG"
elif [ -f ".env" ] && grep -q "postgresql" ".env"; then
  echo ""
  echo "DB Cleanup: psql \$DATABASE_URL -c \"DROP SCHEMA ${BRANCH_SLUG} CASCADE;\""
fi
```

## Formato del Reporte

**Eliminación exitosa (branch fusionado):**

```
Removed worktree: .worktrees/feat/auth
  Worktree directory: deleted
  Local branch feat/auth: deleted (was merged)
  Remote branch origin/feat/auth: deleted
  References: pruned

DB reminder: neonctl branches delete feat-auth
```

**Eliminación con advertencias (branch no fusionado):**

```
Removed worktree: .worktrees/feat/experimental
  Worktree directory: deleted
  Local branch feat/experimental: deleted (was NOT merged - forced)
  Remote branch: no remote branch found
  References: pruned

WARNING: Branch was not merged. Changes may be lost.
Last commit: a1b2c3d "WIP: experimental auth flow"
```

## Flags

| Flag | Efecto |
|------|--------|
| `--force` | Omitir advertencia de cambios sin commitear |
| `--keep-branch` | Eliminar worktree pero mantener el branch |
| `--keep-remote` | No eliminar branch remoto |

## Referencia Rápida

| Situación | Acción |
|-----------|--------|
| Branch está fusionado | Eliminación segura (branch -d) |
| Branch no está fusionado | Advertir + requerir confirmación (branch -D) |
| Cambios sin commitear | Advertir + ofrecer force/cancelar |
| Branch protegido (main/develop) | Bloquear eliminación |
| Branch remoto existe | Preguntar si eliminar remoto |
| Branch de BD detectado | Recordar con comando exacto |
| Referencias obsoletas | Auto-podar |

## Errores Comunes

**Eliminar worktree de main/develop**
- Siempre bloqueado por la verificación de seguridad. Reconfigura los branches protegidos si es necesario.

**Eliminar branch no fusionado sin verificar**
- Siempre verifica el estado de merge. Los branches no fusionados requieren `--force` o `-D` explícito.

**Olvidar limpieza de branch de base de datos**
- Deja branches de BD huérfanos consumiendo recursos. El comando recuerda automáticamente.

**Usar `rm -rf` en lugar de `git worktree remove`**
- Deja referencias de worktree obsoletas en `.git/worktrees/`. Siempre usa comandos git.

## Uso

```
/git-worktree-remove feat/auth
/git-worktree-remove fix/login-bug --force
/git-worktree-remove refactor/db --keep-branch
```

Branch or worktree path: $ARGUMENTS