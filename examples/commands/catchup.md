---
name: catchup
description: "Restaurar contexto después de /clear resumiendo el trabajo reciente y el estado del proyecto"
---

# Restauración de Contexto

Restaura el contexto después de `/clear` - resume el trabajo reciente y el estado del proyecto.

## Propósito

Después de limpiar el contexto con `/clear`, usa este comando para reconstruir rápidamente el entendimiento de:
- Qué se modificó recientemente
- Estado actual del proyecto
- TODOs e issues pendientes
- Dónde retomar el trabajo

## Instrucciones

### Paso 1: Análisis del Historial Git

```bash
# Recent commits (last 10)
git log --oneline -10

# Files modified in last 5 commits
git diff --stat HEAD~5 2>/dev/null || git diff --stat $(git rev-list --max-parents=0 HEAD)

# Current branch and status
git branch --show-current
git status --short
```

### Paso 2: Resumen de Cambios Recientes

```bash
# What changed today
git log --oneline --since="midnight" --author="$(git config user.name)" 2>/dev/null

# Uncommitted work
git diff --name-only
git diff --cached --name-only
```

### Paso 3: Escaneo de TODO/FIXME

```bash
# Find outstanding work markers in recently modified files
git diff --name-only HEAD~5 2>/dev/null | head -20 | xargs grep -n "TODO\|FIXME\|XXX\|HACK" 2>/dev/null | head -30
```

### Paso 4: Verificación del Estado del Proyecto

```bash
# Check for common state indicators
[ -f "package.json" ] && echo "📦 Node project: $(jq -r '.name // "unnamed"' package.json)"
[ -f "Cargo.toml" ] && echo "🦀 Rust project: $(grep '^name' Cargo.toml | head -1)"
[ -f "pyproject.toml" ] && echo "🐍 Python project"
[ -f "go.mod" ] && echo "🐹 Go project: $(head -1 go.mod | cut -d' ' -f2)"

# Active branch purpose (from branch name)
BRANCH=$(git branch --show-current)
echo "🌿 Branch: $BRANCH"
```

## Formato de Salida

Proporciona un resumen estructurado:

---

### 📍 Contexto Restaurado

**Proyecto**: [nombre de package.json/Cargo.toml/etc]
**Branch**: [branch actual]
**Última Actividad**: [hora del último commit]

### 🔄 Trabajo Reciente (Últimos 5 Commits)

1. [mensaje de commit 1] - [archivos afectados]
2. [mensaje de commit 2] - [archivos afectados]
...

### 📝 Cambios Sin Commitear

- [lista de archivos modificados con breve descripción de los cambios]

### ⚠️ TODOs Pendientes

- [archivo:línea] TODO: [descripción]
- [archivo:línea] FIXME: [descripción]

### 🎯 Próximos Pasos Sugeridos

Basado en la actividad reciente:
1. [Acción más probable siguiente basada en patrones]
2. [Área de enfoque alternativa]

---

## Ejemplos de Uso

**Después de una pausa larga:**
```
/catchup
```
→ Restauración completa de contexto

**Verificación rápida de estado:**
```
/catchup --brief
```
→ Solo commits y cambios sin commitear

**Enfocarse en un área específica:**
```
/catchup auth
```
→ Filtrar a cambios relacionados con auth

## Consejos Pro

1. **Documenta antes de `/clear`**: Escribe una nota breve en un mensaje de commit o CLAUDE.md antes de limpiar el contexto
2. **Usa con Memory Bank**: Combina con archivos `.claude/memory/` para estado persistente
3. **Nombres de branches**: Usa nombres descriptivos de branches (ej., `feat/user-auth`) para facilitar la restauración de contexto

$ARGUMENTS
