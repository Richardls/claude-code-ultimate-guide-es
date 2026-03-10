---
name: pr-triage
description: >
  Gestión de backlog de PRs en 4 fases: auditar PRs abiertos, revisión profunda de los seleccionados, publicar
  comentarios de revisión validados, y opcionalmente crear worktrees locales para revisión práctica. Argumentos: "all"
  para revisar todo, números de PR para enfocarse (ej. "42 57"), "en"/"fr"/"es" para idioma, sin argumento = solo auditoría.
tags: [github, pr, triage, review, maintainer, multi-agent, worktree]
---

# Triage de PRs

Flujo de trabajo en 4 fases para mantenedores: auditoría automatizada de todos los PRs abiertos, revisión profunda opcional vía agentes paralelos, publicación de comentarios validados, y configuración opcional de worktrees para revisión local.

## Cuándo Usar Este Skill

| Skill | Uso | Salida |
|-------|-----|--------|
| `/pr-triage` | Ordenar, revisar y comentar un backlog de PRs | Tabla de triage + revisiones + comentarios publicados |
| `/review-pr` | Revisar un solo PR en profundidad | Revisión inline del PR |

**Disparadores**:
- Manualmente: `/pr-triage` o `/pr-triage all` o `/pr-triage 42 57`
- Proactivamente: cuando hay >5 PRs abiertos sin revisión, o se detecta PR inactivo >14 días

---

## Idioma

- Verifica el argumento pasado al skill
- Si es `en` o `english` → tablas y resumen en inglés
- Si es `fr` o `french` → tablas y resumen en francés
- Si es `es`, `spanish`, o sin argumento → español (por defecto)
- Nota: Los comentarios de GitHub (Fase 3) SIEMPRE son en inglés (audiencia internacional)

---

## Configuración

Umbrales usados a lo largo del flujo de trabajo. Edita para adaptarlos a tu proyecto:

| Parámetro | Por Defecto | Descripción |
|-----------|-------------|-------------|
| `staleness_days` | 14 | Días sin actividad antes de marcar como inactivo |
| `overlap_threshold` | 50% | % de archivos compartidos para marcar como superpuestos |
| `cluster_min_prs` | 3 | Cantidad de PRs de un autor para activar sugerencia de cluster |
| `xl_cutoff_additions` | 1000 | Adiciones por encima de las cuales un PR se clasifica como XL |
| `xl_cutoff_files` | 10 | Archivos modificados por encima de los cuales un PR es "demasiado grande" |

---

## Precondiciones

```bash
git rev-parse --is-inside-work-tree
gh auth status
```

Si alguno falla, detente y explica qué falta.

---

## Fase 1 — Auditoría (siempre se ejecuta)

### Recopilación de Datos (comandos en paralelo)

```bash
# Identidad del repo
gh repo view --json nameWithOwner -q .nameWithOwner

# PRs abiertos con metadatos completos (body para referencias cruzadas de issues)
gh pr list --state open --limit 50 \
  --json number,title,author,createdAt,updatedAt,additions,deletions,changedFiles,isDraft,mergeable,reviewDecision,statusCheckRollup,body

# Colaboradores (para distinguir PRs internos de externos)
gh api "repos/{owner}/{repo}/collaborators" --jq '.[].login'
```

**Fallback de colaboradores**: si `gh api .../collaborators` retorna 403/404:
```bash
# Extraer autores de los últimos 10 PRs mergeados
gh pr list --state merged --limit 10 --json author --jq '.[].author.login' | sort -u
```
Si aún es ambiguo, preguntar vía `AskUserQuestion`.

Para cada PR, obtener revisiones existentes Y archivos modificados:

```bash
gh api "repos/{owner}/{repo}/pulls/{num}/reviews" \
  --jq '[.[] | .user.login + ":" + .state] | join(", ")'

# Archivos modificados (requerido para detección de superposición)
gh pr view {num} --json files --jq '[.files[].path] | join(",")'
```

**Nota sobre rate-limiting**: obtener archivos requiere N llamadas API (1 por PR). Para repos con 20+ PRs, priorizar candidatos para detección de superposición (mismo dominio funcional, mismo autor).

**Nota**: `author` es un objeto `{login: "..."}` — siempre extraer `.author.login`.

### Análisis

**Clasificación de tamaño**:
| Etiqueta | Adiciones |
|----------|-----------|
| XS | < 50 |
| S | 50–200 |
| M | 200–500 |
| L | 500–1000 |
| XL | > 1000 |

Formato de tamaño: `+{additions}/-{deletions}, {files} archivos ({label})`

**Detecciones**:
- **Superposiciones**: comparar listas de archivos entre PRs — si >50% archivos en común → referencia cruzada
- **Clusters**: autor con 3+ PRs abiertos → sugerir orden de revisión (más pequeño primero)
- **Inactividad**: sin actividad por >14 días → marcar como "inactivo"
- **Estado de CI**: vía `statusCheckRollup` → `clean` / `unstable` / `dirty`
- **Revisiones**: approved / changes_requested / none

**Vinculación PR ↔ Issue**:
- Escanear el `body` de cada PR en busca de `fixes #N`, `closes #N`, `resolves #N` (sin importar mayúsculas/minúsculas)
- Si se encuentra, mostrar en la tabla: `Fixes #42` en la columna de Acción/Estado

**Categorización**:

_PRs internos_: autor en la lista de colaboradores

_Externos — Listos_: adiciones <= 1000 Y archivos <= 10 Y `mergeable` != `CONFLICTING` Y CI clean/unstable

_Externos — Problemáticos_: cualquiera de:
- adiciones > 1000 O archivos > 10
- O `mergeable` == `CONFLICTING` (conflicto de merge)
- O CI dirty (statusCheckRollup contiene fallos)
- O superposición con otro PR abierto (>50% archivos compartidos)

### Salida — Tabla de Triage

```
## PRs Abiertos ({count})

### PRs Internos
| PR | Título | Tamaño | CI | Estado |
| -- | ------ | ------ | -- | ------ |

### Externos — Listos para Revisión
| PR | Autor | Título | Tamaño | CI | Revisiones | Acción |
| -- | ----- | ------ | ------ | -- | ---------- | ------ |

### Externos — Problemáticos
| PR | Autor | Título | Tamaño | Problema | Acción Recomendada |
| -- | ----- | ------ | ------ | -------- | ------------------ |

### Resumen
- Quick wins: {PRs XS/S listos para merge}
- Riesgos: {superposiciones, tamaños XL, CI dirty}
- Clusters: {autores con 3+ PRs}
- Inactivos: {PRs sin actividad >14d}
- Superposiciones: {PRs que tocan los mismos archivos}
```

0 PRs → mostrar `Sin PRs abiertos.` y detenerse.

### Navegación Post-Fase 1

Después de mostrar la tabla de triage, preguntar vía `AskUserQuestion`:

```
question: "¿Qué te gustaría hacer a continuación?"
header: "Siguiente Paso"
options:
  - label: "Fase 2 — Revisión profunda"
    description: "Analizar PRs seleccionados con agentes code-reviewer y generar borradores de comentarios"
  - label: "Fase 4 — Crear worktrees"
    description: "Configurar worktrees locales para revisión práctica (omite generación de comentarios)"
  - label: "Listo"
    description: "Terminar el flujo de trabajo aquí"
```

Nota: La Fase 3 (publicar comentarios) NO se ofrece aquí — requiere los borradores generados en la Fase 2. Si el usuario elige "Fase 4", la Fase 2 → Fase 3 sigue siendo accesible después.

### Copia Automática

Después de mostrar la tabla de triage, copiar al portapapeles usando el comando apropiado de la plataforma:

```bash
# Detectar plataforma y copiar
UNAME=$(uname -s)
if [ "$UNAME" = "Darwin" ]; then
  pbcopy <<'EOF'
{tabla de triage completa}
EOF
elif command -v xclip &>/dev/null; then
  echo "{tabla de triage completa}" | xclip -selection clipboard
elif command -v wl-copy &>/dev/null; then
  echo "{tabla de triage completa}" | wl-copy
elif command -v clip.exe &>/dev/null; then
  echo "{tabla de triage completa}" | clip.exe
fi
```

Confirmar: `Triage table copied to clipboard.` (EN) / `Tabla de triage copiada al portapapeles.` (ES)

---

## Fase 2 — Revisión Profunda (opcional)

### Selección de PRs

**Si se pasa argumento**:
- `"all"` → todos los PRs externos
- Números (`"42 57"`) → solo esos PRs
- Sin argumento → proponer vía `AskUserQuestion`

**Si no hay argumento**, mostrar:

```
question: "¿Qué PRs quieres revisar en profundidad?"
header: "Revisión Profunda"
multiSelect: true
options:
  - label: "Todos los externos"
    description: "Revisar {N} PRs externos con agentes code-reviewer paralelos"
  - label: "Solo problemáticos"
    description: "Enfocarse en {M} PRs de riesgo (CI dirty, demasiado grandes, superposiciones)"
  - label: "Solo listos"
    description: "Revisar {K} PRs listos para merge"
  - label: "Omitir"
    description: "Detenerse aquí — solo auditoría"
```

**Comportamiento con PRs draft**:
- Los PRs draft se EXCLUYEN de "Todos los externos" y "Solo listos"
- Los PRs draft se INCLUYEN en "Solo problemáticos" (necesitan atención)
- Para revisar un draft: escribe su número explícitamente (ej. `42`)

Si "Omitir" → finalizar flujo de trabajo.

### Ejecutar Revisiones

Para cada PR seleccionado, lanzar un agente `code-reviewer` vía **Task tool en paralelo**:

```
subagent_type: code-reviewer
model: sonnet
prompt: |
  Revisar PR #{num}: "{title}" por @{author}

  **Metadatos**: +{additions}/-{deletions}, {changedFiles} archivos ({size_label})
  **CI**: {ci_status} | **Revisiones**: {existing_reviews} | **Draft**: {isDraft}

  **Body del PR**:
  {body}

  **Diff**:
  {gh pr diff {num} output}

  Aplica tu experiencia en seguridad y arquitectura. Usa la checklist específica del proyecto
  de la sección Configuración de SKILL.md si está disponible.

  Retorna revisión estructurada:
  ### Problemas Críticos
  ### Problemas Importantes
  ### Sugerencias
  ### Lo que está Bien

  Sé específico: cita archivo:línea, explica el problema, sugiere la corrección.
```

**Fallback si los agentes paralelos no están disponibles**: ejecutar revisiones secuencialmente, un PR a la vez. Notificar al usuario: `Ejecutando revisión secuencial (agentes paralelos no disponibles).`

Obtener diff vía:
```bash
gh pr diff {num}
gh pr view {num} --json body,title,author -q '{body: .body, title: .title, author: .author.login}'
```

Agregar todos los reportes. Mostrar un resumen después de completar todas las revisiones.

---

## Fase 3 — Comentarios (validación obligatoria)

### Generación de Borradores

Para cada PR revisado, generar un comentario de GitHub usando la plantilla `templates/review-comment.md`.

**Reglas**:
- Idioma: **Inglés** (audiencia internacional)
- Tono: profesional, constructivo, factual
- Siempre incluir al menos 1 punto positivo
- Citar líneas de código cuando sea relevante (formato `file:42`)

### Mostrar y Validar

**Mostrar TODOS los comentarios redactados** en formato:

```
---
### Borrador — PR #{num}: {title}

{comentario completo}

---
```

Luego solicitar validación vía `AskUserQuestion`:

```
question: "Estos comentarios están listos. ¿Cuáles quieres publicar?"
header: "Publicar Comentarios"
multiSelect: true
options:
  - label: "Todos ({N} comentarios)"
    description: "Publicar en todos los PRs revisados"
  - label: "PR #{x} — {title_truncated}"
    description: "Publicar solo en este PR"
  - label: "Ninguno"
    description: "Cancelar — no publicar nada"
```

(Generar una opción por PR + "Todos" + "Ninguno")

### Publicación

Para cada comentario validado:

```bash
gh pr comment {num} --body-file - <<'REVIEW_EOF'
{comment}
REVIEW_EOF
```

Confirmar cada publicación: `Comentario publicado en PR #{num}: {title}`

Si "Ninguno" → `No se publicaron comentarios. Flujo de trabajo completo.`

---

## Checklist Específica del Proyecto

Agrega la checklist de tu stack al prompt del agente en la Fase 2. Ejemplos por stack:

**Node.js / TypeScript**:
- Sin tipo `any` sin justificación explícita
- Manejo de errores con `async/await` (try/catch o `.catch()`)
- Sin rechazos de promesas sin manejar
- Validación de entrada en fronteras de API

**Python**:
- Type hints en todas las funciones públicas
- Especificidad de excepciones (sin `except:` vacío)
- Limpieza de recursos (sentencias `with`, context managers)
- Sin argumentos por defecto mutables

**Rust**:
- `Result<T, E>` con `.context()` para cadena de errores (sin `.unwrap()` en código de producción)
- Sin `clone()` en rutas calientes sin justificación
- `lazy_static!` o `once_cell` para regex estáticas
- Anotaciones de lifetime donde la propiedad no es obvia

**Go**:
- Manejo explícito de errores (sin descarte `_` sin comentario)
- `defer` para limpieza de recursos
- Propagación de Context en código concurrente
- Sin fugas de goroutines

**Genérica** (independiente del stack):
- Sin secretos ni credenciales hardcodeadas
- Las nuevas funciones públicas tienen tests
- Los breaking changes están documentados en el body del PR
- Las dependencias agregadas tienen justificación clara

---

---

## Fase 4 — Configuración de Worktrees (opcional)

Crea worktrees git locales para cada PR seleccionado para que puedas ejecutar, probar o revisar código sin cambiar de rama.

**Nunca se activa automáticamente** — solo vía navegación de la Fase 1 o solicitud explícita del usuario.

### Paso 4.1 — Verificación de caché + lista de PRs

**Verificación de caché**: antes de usar datos de la Fase 1, verificar que tengan menos de 30 minutos:

```bash
CACHE_FILE="/tmp/pr-triage-prs.json"
CACHE_AGE=$(( $(date +%s) - $(stat -f %m "$CACHE_FILE" 2>/dev/null || echo 0) ))
if [ "$CACHE_AGE" -gt 1800 ]; then
  echo "STALE_CACHE"
fi
```

Si `STALE_CACHE` → re-ejecutar la recopilación de datos de la Fase 1 antes de continuar.

**Filtrar**: excluir PRs Draft y PRs de bots (Dependabot, renovate, etc.):

```bash
python3 -c "
import json
prs = json.load(open('/tmp/pr-triage-prs.json'))
filtered = [
  p for p in prs
  if not p['isDraft']
  and not any(bot in p['author']['login'].lower() for bot in ['dependabot', 'renovate', 'snyk'])
]
import sys; json.dump(filtered, sys.stdout, indent=2)
" > /tmp/pr-triage-phase4.json
```

Si quedan 0 PRs después del filtrado → mostrar `No hay PRs revisables disponibles para worktree (todos son drafts o bots).` + finalizar Fase 4.

**Mostrar agrupados por autor** (usar nombre de display si está disponible, fallback a login):

```
## PRs disponibles para worktree (no-draft)

### Alice Martin (@alice)
  [1] #123 — feat(auth): add OAuth2 support
      Branch: feat/oauth2  |  Tamaño: M  |  CI: clean

### Bob Chen (@bob)
  [2] #456 — fix(api): handle empty response
      Branch: fix/empty-response  |  Tamaño: S  |  CI: dirty ⚠️
```

### Paso 4.2 — Selección

Preguntar vía `AskUserQuestion` (multiSelect):

```
question: "¿Para qué PRs quieres crear un worktree?"
header: "Configuración de Worktrees"
multiSelect: true
options:
  - label: "Todos"
    description: "Crear worktrees para los {N} PRs listados"
  - label: "[1] #{num} — {title} ({author})"
    description: "Branch: {branch} | Tamaño: {size} | CI: {ci}"
  - label: "Ninguno"
    description: "Cancelar — volver al menú"
```

Si "Ninguno" → finalizar Fase 4.

### Paso 4.3 — Creación secuencial

**Modelo de ejecución**: Claude ejecuta **un comando bash por PR**, lee su salida, actualiza su estado interno (creado / existente / fallido), luego pasa al siguiente. Nunca un bucle bash envolviendo todos los PRs.

Para cada PR seleccionado, Claude establece variables explícitamente y luego ejecuta:

```bash
PR_NUM="123"
BRANCH_NAME="feat/oauth2"
WORKTREE_NAME="${BRANCH_NAME//\//-}"
REPO_ROOT="$(cd "$(git rev-parse --git-common-dir)/.." && pwd)"
WORKTREE_DIR="$REPO_ROOT/.worktrees/$WORKTREE_NAME"

# ¿Ya existe?
if [ -d "$WORKTREE_DIR" ]; then
  echo "STATUS:EXISTING:$PR_NUM:$WORKTREE_DIR"
  exit 0
fi

# Verificación de .gitignore (fail-fast)
if ! grep -qE "^\.worktrees/?$" "$REPO_ROOT/.gitignore" 2>/dev/null; then
  echo "STATUS:GITIGNORE_MISSING:$PR_NUM"
  exit 1
fi

# Fetch de rama remota
if ! git fetch origin "$BRANCH_NAME" 2>/tmp/wt-fetch-$PR_NUM.log; then
  echo "STATUS:FETCH_FAILED:$PR_NUM"
  exit 1
fi

mkdir -p "$REPO_ROOT/.worktrees"

# Crear worktree (rama local existe o no)
if ! git branch --list "$BRANCH_NAME" | grep -q "$BRANCH_NAME"; then
  git worktree add -b "$BRANCH_NAME" "$WORKTREE_DIR" "origin/$BRANCH_NAME" \
    2>/tmp/wt-err-$PR_NUM.log
else
  git worktree add "$WORKTREE_DIR" "$BRANCH_NAME" \
    2>/tmp/wt-err-$PR_NUM.log
fi

if [ $? -ne 0 ]; then
  if grep -q "already checked out" /tmp/wt-err-$PR_NUM.log; then
    echo "STATUS:ALREADY_CHECKED_OUT:$PR_NUM"
  else
    echo "STATUS:CREATE_FAILED:$PR_NUM"
  fi
  exit 1
fi

# Opcional: symlink de node_modules (proyectos Node.js — evita reinstalar)
[ -d "$REPO_ROOT/node_modules" ] && ln -sf "$REPO_ROOT/node_modules" "$WORKTREE_DIR/node_modules"

# Copiar archivos específicos del proyecto listados en .worktreeinclude (si existe)
if [ -f "$REPO_ROOT/.worktreeinclude" ]; then
  while IFS= read -r entry || [ -n "$entry" ]; do
    [[ "$entry" =~ ^#.*$ || -z "$entry" ]] && continue
    entry="$(echo "$entry" | xargs)"
    [ -e "$REPO_ROOT/$entry" ] && {
      mkdir -p "$(dirname "$WORKTREE_DIR/$entry")"
      cp -R "$REPO_ROOT/$entry" "$WORKTREE_DIR/$entry"
    }
  done < "$REPO_ROOT/.worktreeinclude"
fi

echo "STATUS:CREATED:$PR_NUM:$WORKTREE_DIR"
```

**Manejo de estados** (Claude mantiene estado interno entre PRs):

| Estado | Acción de Claude |
|--------|-----------------|
| `STATUS:CREATED:NUM:PATH` | Agregar a lista "creados" |
| `STATUS:EXISTING:NUM:PATH` | Agregar a lista "existentes" → ofrecer pull en Paso 4.4 |
| `STATUS:FETCH_FAILED:NUM` | Advertir + continuar al siguiente PR |
| `STATUS:GITIGNORE_MISSING:NUM` | Fail-fast: mostrar instrucciones de corrección + detener Fase 4 |
| `STATUS:ALREADY_CHECKED_OUT:NUM` | Advertir: "La rama ya está checked out en otro worktree. Ejecuta `git worktree list` para localizarla." |
| `STATUS:CREATE_FAILED:NUM` | Advertir + continuar al siguiente PR |

**Instrucciones de corrección para GITIGNORE_MISSING**:
```
.worktrees/ no está en .gitignore. Agrégalo para evitar hacer commit accidental de archivos de worktree:
  echo ".worktrees/" >> .gitignore
Luego re-ejecuta la Fase 4.
```

### Paso 4.4 — Actualizar worktrees existentes

Si se recopilaron `STATUS:EXISTING`, ofrecer un solo prompt:

```
Worktrees existentes detectados:
  PR #123 — .worktrees/feat-oauth2
  PR #789 — .worktrees/fix-session-leak

- [Pull todos] git pull --ff-only en todos los worktrees existentes
- [#123] Pull solo PR #123
- [Omitir] Dejar como están
```

Para cada pull seleccionado, Claude ejecuta (un comando por worktree):

```bash
PR_NUM="123"
BRANCH_NAME="feat/oauth2"
WORKTREE_DIR="/abs/path/.worktrees/feat-oauth2"

cd "$WORKTREE_DIR" && git pull origin "$BRANCH_NAME" --ff-only 2>/tmp/wt-pull-$PR_NUM.log
echo "PULL_STATUS:$?:$PR_NUM"
```

Si `PULL_STATUS` != 0:
```
⚠️ PR #123 — --ff-only falló (las ramas han divergido)
   Corrección manual: cd .worktrees/feat-oauth2 && git pull --rebase
```

### Paso 4.5 — Resumen

```
## Worktrees listos

| PR | Autor | Branch | Ruta | Estado |
|----|-------|--------|------|--------|
| #123 | Alice | feat/oauth2 | .worktrees/feat-oauth2 | Creado |
| #456 | Bob | fix/empty-response | .worktrees/fix-empty-response | Creado |
| #789 | Alice | fix/session-leak | .worktrees/fix-session-leak | Actualizado (pull) |
| #321 | Carol | feat/chat | .worktrees/feat-chat | Fetch falló ⚠️ |

Nota: si un PR modifica package.json, instala dependencias manualmente:
  cd .worktrees/<branch-name> && npm install   # o pnpm/yarn/bun

Próximos pasos:
  cd .worktrees/<branch-name>
  claude
```

### Convención `.worktreeinclude`

Crea un archivo `.worktreeinclude` en la raíz del repo para listar archivos que la Fase 4 copia en cada nuevo worktree. Útil para archivos de configuración local no rastreados en git:

```
# .worktreeinclude
.env.local
.env.test
config/local.json
```

---

## Casos Límite

| Situación | Comportamiento |
|-----------|---------------|
| 0 PRs abiertos | Mostrar `Sin PRs abiertos.` + detenerse |
| PR Draft | Mostrar en la tabla, omitir para revisión a menos que se seleccione explícitamente |
| CI desconocido | Mostrar `?` en columna de CI |
| Timeout del agente de revisión | Mostrar error parcial, continuar con los demás |
| `gh pr diff` vacío | Omitir este PR, notificar al usuario |
| PR muy grande (>5000 adiciones) | Advertir: "Revisión parcial, diff truncado" |
| API de colaboradores 403/404 | Fallback a autores de últimos 10 PRs mergeados |
| Agentes paralelos no disponibles | Ejecutar revisiones secuenciales, notificar al usuario |
| Fase 4: `.gitignore` sin `.worktrees/` | Fail-fast, mostrar instrucciones de corrección, detener Fase 4 |
| Fase 4: rama ya checked out | Advertir con pista `git worktree list`, omitir este PR |
| Fase 4: caché expirado (>30min) | Re-obtener lista de PRs antes de crear worktrees |
| Fase 4: PR modifica `package.json` | Advertir en resumen que ejecute install manualmente |
| Fase 4: 0 PRs no-draft | Mostrar mensaje + finalizar Fase 4 |

---

## Notas

- Siempre derivar owner/repo vía `gh repo view`, nunca hardcodear
- Usar `gh` CLI (no `curl` GitHub API) excepto para lista de colaboradores
- `statusCheckRollup` puede ser null → tratar como `?`
- `mergeable` puede ser `MERGEABLE`, `CONFLICTING`, o `UNKNOWN` → tratar `UNKNOWN` como `?`
- Nunca publicar sin validación explícita del usuario en el chat
- Los comentarios redactados deben ser visibles ANTES de cualquier `gh pr comment`

---

## Relacionado: /review-pr

| | `/pr-triage` | `/review-pr` |
|--|-------------|--------------|
| **Alcance** | Backlog completo de PRs | PR individual |
| **Usar cuando** | Ponerse al día tras acumulación, triage periódico | Revisar un PR específico que llega |
| **Fases** | 4 (auditoría + revisión profunda + comentarios + worktrees) | 1 (solo revisión) |
| **Agentes** | Sub-agentes paralelos por PR | Sesión individual |
| **Salida** | Tabla de triage + reportes de revisión + comentarios de GitHub + worktrees locales | Revisión inline |
| **Validación** | AskUserQuestion antes de publicar | Decisión manual |

**Regla de decisión**: usa `/pr-triage` para triage de backlog (5+ PRs), `/review-pr` para revisión enfocada de un solo PR. Usa la Fase 4 cuando quieras ejecutar el código localmente en lugar de solo leer el diff.
