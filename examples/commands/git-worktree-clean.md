---
name: git-worktree-clean
description: "Limpiar git worktrees obsoletos con detección de branches fusionados y reporte de uso de disco"
---

# Limpieza de Git Worktree

Limpieza por lotes de git worktrees obsoletos. Elimina de forma segura branches fusionados, reporta uso de disco y maneja branches no fusionados de forma interactiva.

**Principio fundamental:** Auto-limpiar worktrees fusionados, revisión interactiva para los no fusionados, siempre reportar lo que se recuperó.

**Parte de:** [Suite de Ciclo de Vida de Worktree](./git-worktree.md) | [`/git-worktree`](./git-worktree.md) | [`/git-worktree-status`](./git-worktree-status.md) | [`/git-worktree-remove`](./git-worktree-remove.md)

## Proceso

1. **Listar Todos los Worktrees**: `git worktree list`
2. **Clasificar Cada Uno**: fusionado vs no fusionado vs protegido
3. **Calcular Uso de Disco**: Tamaño por worktree
4. **Modo Automático**: Eliminar todos los worktrees fusionados (seguro)
5. **Modo Interactivo**: Revisar worktrees no fusionados uno por uno
6. **Recordatorio de Limpieza de BD**: Listar branches de BD a limpiar
7. **Reporte**: Resumen de acciones tomadas y espacio recuperado

## Flags

| Flag | Efecto |
|------|--------|
| `--dry-run` | Vista previa de lo que se limpiaría, sin cambios |
| `--all` | Incluir worktrees no fusionados (confirmación interactiva cada uno) |
| `--force` | Eliminar todos los worktrees sin confirmación (peligroso) |

## Descubrimiento de Worktrees

```bash
# Get main branch name
MAIN_BRANCH=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@')
MAIN_BRANCH=${MAIN_BRANCH:-main}

# Protected branches (never auto-clean)
PROTECTED="main master develop staging production"

# List all worktrees (skip main working tree)
git worktree list --porcelain | while read line; do
  # Parse worktree path and branch
  # Skip the main worktree (first entry)
done
```

## Clasificación

```bash
for WORKTREE in $WORKTREES; do
  BRANCH=$(git -C "$WORKTREE" rev-parse --abbrev-ref HEAD)

  # Skip protected
  if echo "$PROTECTED" | grep -qw "$BRANCH"; then
    echo "PROTECTED: $BRANCH (skipped)"
    continue
  fi

  # Check merge status
  if git merge-base --is-ancestor "$BRANCH" "$MAIN_BRANCH" 2>/dev/null; then
    echo "MERGED: $BRANCH → safe to remove"
    MERGED_LIST="$MERGED_LIST $WORKTREE"
  else
    echo "UNMERGED: $BRANCH → requires review"
    UNMERGED_LIST="$UNMERGED_LIST $WORKTREE"
  fi
done
```

## Cálculo de Uso de Disco

```bash
for WORKTREE in $ALL_WORKTREES; do
  # Calculate size excluding symlinked node_modules
  SIZE=$(du -sh --exclude='node_modules' "$WORKTREE" 2>/dev/null | cut -f1)
  # Or on macOS:
  SIZE=$(du -sh -I 'node_modules' "$WORKTREE" 2>/dev/null | cut -f1)
  echo "  $WORKTREE: $SIZE"
done
```

## Modo Dry Run

```bash
# --dry-run: show what would happen without making changes

echo "=== Dry Run ==="
echo ""
echo "Would remove (merged):"
for WT in $MERGED_LIST; do
  echo "  $WT ($BRANCH) - $SIZE"
done
echo ""
echo "Would ask about (unmerged):"
for WT in $UNMERGED_LIST; do
  echo "  $WT ($BRANCH) - $SIZE - last commit: $(git log -1 --format='%s' $BRANCH)"
done
echo ""
echo "Total space to reclaim: $TOTAL_SIZE"
echo ""
echo "Run without --dry-run to execute."
```

## Modo Automático (Por Defecto)

**Solo elimina worktrees fusionados. Seguro por defecto.**

```bash
echo "Cleaning merged worktrees..."

for WORKTREE in $MERGED_LIST; do
  BRANCH=$(git -C "$WORKTREE" rev-parse --abbrev-ref HEAD)

  # Remove worktree
  git worktree remove "$WORKTREE"

  # Delete local branch
  git branch -d "$BRANCH" 2>/dev/null

  # Delete remote branch
  git push origin --delete "$BRANCH" 2>/dev/null

  echo "  Removed: $WORKTREE ($BRANCH)"
done

# Report unmerged (not touched)
if [ -n "$UNMERGED_LIST" ]; then
  echo ""
  echo "Unmerged worktrees (kept):"
  for WT in $UNMERGED_LIST; do
    echo "  $WT - use /git-worktree-remove or --all to review"
  done
fi
```

## Modo Interactivo (--all)

**Revisa worktrees no fusionados uno por uno:**

```bash
for WORKTREE in $UNMERGED_LIST; do
  BRANCH=$(git -C "$WORKTREE" rev-parse --abbrev-ref HEAD)
  LAST_COMMIT=$(git log -1 --format='%h %s (%cr)' "$BRANCH")
  AHEAD=$(git rev-list --count "$MAIN_BRANCH".."$BRANCH")

  echo ""
  echo "Unmerged: $WORKTREE"
  echo "  Branch: $BRANCH ($AHEAD commits ahead of $MAIN_BRANCH)"
  echo "  Last commit: $LAST_COMMIT"
  echo "  Size: $SIZE"
  echo ""
  echo "  [r]emove  [k]eep  [s]kip remaining"

  # Wait for user decision per worktree
done
```

## Formato del Reporte

**Después de la limpieza:**

```
=== Worktree Cleanup Report ===

Removed (merged):
  .worktrees/feat/auth (feat/auth) - 2.3 MB
  .worktrees/fix/login-bug (fix/login-bug) - 1.1 MB
  .worktrees/chore/deps-update (chore/deps-update) - 0.8 MB

Kept (unmerged):
  .worktrees/feat/experimental (feat/experimental) - 4.2 MB
    Last commit: a1b2c3d "WIP: new auth flow" (3 days ago)

Kept (protected):
  .worktrees/develop (develop)

Space reclaimed: 4.2 MB
Worktrees remaining: 2
References pruned: yes

DB branches to clean:
  neonctl branches delete feat-auth
  neonctl branches delete fix-login-bug
  neonctl branches delete chore-deps-update
```

**Reporte de dry run:**

```
=== Dry Run - No Changes Made ===

Would remove (3 merged):
  .worktrees/feat/auth - 2.3 MB
  .worktrees/fix/login-bug - 1.1 MB
  .worktrees/chore/deps-update - 0.8 MB

Would keep (1 unmerged):
  .worktrees/feat/experimental - 4.2 MB

Would keep (1 protected):
  .worktrees/develop

Potential space savings: 4.2 MB
```

## Referencia Rápida

| Situación | Acción |
|-----------|--------|
| Por defecto (sin flags) | Eliminar solo worktrees fusionados |
| `--dry-run` | Vista previa sin cambios |
| `--all` | Fusionados (auto) + no fusionados (interactivo) |
| `--force` | Eliminar todo excepto protegidos |
| Branch protegido | Siempre se mantiene |
| Branch fusionado | Auto-eliminado |
| Branch no fusionado | Mantenido (defecto) o interactivo (--all) |
| Branches de BD detectados | Recordatorio con comandos exactos |

## Errores Comunes

**Ejecutar `--force` sin `--dry-run` primero**
- Siempre haz vista previa con `--dry-run` antes de forzar la limpieza

**Olvidar limpieza de branch de BD**
- La limpieza de worktree no elimina automáticamente branches de BD. Sigue los comandos del recordatorio.

**No ejecutar limpieza regularmente**
- Los worktrees obsoletos acumulan espacio en disco. Ejecuta `/git-worktree-clean --dry-run` semanalmente.

## Uso

```
/git-worktree-clean
/git-worktree-clean --dry-run
/git-worktree-clean --all
```

Flags: $ARGUMENTS