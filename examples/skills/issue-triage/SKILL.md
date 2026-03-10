---
name: issue-triage
description: >
  Gestión de backlog de issues en 3 fases: auditar issues abiertas, analizar a profundidad las seleccionadas, redactar y ejecutar
  acciones de triage con validación obligatoria. Argumentos: "all" para analizar todo, números de issue para enfocarse
  (ej. "42 57"), "en"/"fr"/"es" para idioma, sin argumento = solo auditoría en español.
tags: [github, issue, triage, maintainer, multi-agent]
---

# Triage de Issues

Flujo de trabajo en 3 fases para mantenedores: auditoría automatizada de todas las issues abiertas, análisis profundo opcional vía agentes paralelos, y acciones de triage validadas (comentarios, etiquetas, cierres).

## Cuándo Usar Este Skill

| Skill | Uso | Salida |
|-------|-----|--------|
| `/issue-triage` | Ordenar, analizar y actuar sobre un backlog de issues | Tablas de triage + análisis + acciones ejecutadas |
| `/pr-triage` | Ordenar, revisar y comentar un backlog de PRs | Tabla de triage + revisiones + comentarios publicados |

**Disparadores**:
- Manualmente: `/issue-triage` o `/issue-triage all` o `/issue-triage 42 57`
- Proactivamente: cuando hay >10 issues abiertas sin etiqueta, o se detectan issues inactivas >30 días

---

## Idioma

- Verifica el argumento pasado al skill
- Si es `en` o `english` → tablas y resumen en inglés
- Si es `fr` o `french` → tablas y resumen en francés
- Si es `es`, `spanish`, o sin argumento → español (por defecto)
- Nota: Los comentarios de GitHub y etiquetas (Fase 3) SIEMPRE son en inglés (audiencia internacional)

---

## Configuración

Umbrales usados a lo largo del flujo de trabajo. Edita para adaptarlos a tu proyecto:

| Parámetro | Por Defecto | Descripción |
|-----------|-------------|-------------|
| `staleness_days` | 30 | Días sin actividad antes de marcar como inactiva |
| `very_stale_days` | 90 | Días sin actividad antes de marcar como muy inactiva |
| `jaccard_threshold` | 60% | Similitud de Jaccard mínima para marcar dos issues como duplicadas |
| `closed_compare_count` | 20 | Cantidad de issues cerradas recientes a comparar para detección de duplicados |
| `open_limit` | 100 | Máximo de issues abiertas a obtener y analizar |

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

# Issues abiertas (excluir PRs, límite 100)
gh issue list --state open --limit 100 \
  --json number,title,author,createdAt,updatedAt,labels,body,comments,assignees,milestone

# Issues cerradas recientes (para detección de duplicados)
gh issue list --state closed --limit 20 \
  --json number,title,body,labels,stateReason

# PRs abiertos (bodies para detección de referencias cruzadas)
gh pr list --state open --limit 50 --json number,title,body

# Colaboradores (para distinguir tipos de reporteros)
gh api "repos/{owner}/{repo}/collaborators" --jq '.[].login'
```

**Fallback de colaboradores**: si `gh api .../collaborators` retorna 403/404:
```bash
# Extraer autores de los últimos 10 PRs mergeados
gh pr list --state merged --limit 10 --json author --jq '.[].author.login' | sort -u
```
Si aún es ambiguo, preguntar vía `AskUserQuestion`.

**Nota**: El campo `comments` en `gh issue list --json comments` retorna el conteo, no el contenido. Para la Fase 2, obtener contenido completo por separado: `gh issue view {num} --json comments`.

### Dimensiones de Análisis

Ejecutar las 6 dimensiones para cada issue abierta:

#### 1. Categorización

Clasificar cada issue leyendo `title` + primeros 200 caracteres del `body`:

| Categoría | Etiqueta | Criterios |
|-----------|----------|-----------|
| Bug | `bug` | Describe comportamiento roto, salida inesperada, crash |
| Solicitud de Funcionalidad | `enhancement` | Pide nueva funcionalidad |
| Pregunta / Soporte | `question` | Usuario preguntando cómo funciona algo |
| Documentación | `documentation` | Documentación faltante o incorrecta |
| Fuera de Alcance | `wontfix` | Claramente fuera de los límites del proyecto |
| Poco Claro | `needs-info` | Body vacío, demasiado vago para categorizar |

Si el body está vacío → la categoría siempre es `Poco Claro` (nunca asumir).

#### 2. Referencias Cruzadas con PRs

Escanear el body de cada PR abierto en busca de referencias al número de issue:
- Patrones: `fixes #N`, `closes #N`, `resolves #N`, `fix #N`, `close #N` (sin importar mayúsculas/minúsculas, `N` = número de issue)
- Usar regex localmente en los campos `body` ya obtenidos — NO hacer N llamadas API adicionales
- Si se encuentra: marcar la issue como "PR-linked" con número de PR

#### 3. Detección de Duplicados vía Similitud de Jaccard

**Algoritmo (autocontenido — sin librería externa)**:

Para cada issue abierta, calcular similitud de Jaccard contra todas las demás issues abiertas Y las 20 issues cerradas más recientes.

```
Paso 1 — Normalizar título + primeros 300 caracteres del body:
  - Convertir todo a minúsculas
  - Eliminar prefijos de categoría: "feat:", "fix:", "bug:", "chore:", "docs:", "test:", "refactor:"
  - Eliminar puntuación: .,!?;:'"()[]{}-_/\@#

Paso 2 — Tokenizar:
  - Dividir por espacios en blanco
  - Eliminar stop words: the a an is in on to for of and or with this that it can not no be
  - Eliminar tokens de menos de 3 caracteres

Paso 3 — Calcular Jaccard:
  tokens_A = conjunto de tokens de issue A
  tokens_B = conjunto de tokens de issue B
  jaccard = |tokens_A ∩ tokens_B| / |tokens_A ∪ tokens_B|

Paso 4 — Marcar:
  - Si jaccard >= 0.60: marcar como potencial duplicado
  - Reportar: "Similar a #N (Jaccard: 0.72)"
  - Mantener la issue MÁS ANTIGUA como canónica; más nueva = candidata a duplicado
```

Jaccard se calcula en runtime usando los datos obtenidos — sin llamadas API más allá de la recopilación de la Fase 1.

#### 4. Clasificación de Riesgo

Asignar Rojo / Amarillo / Verde basándose en señales del título + body:

| Nivel | Color | Criterios |
|-------|-------|-----------|
| Crítico | Rojo | Vulnerabilidad de seguridad, pérdida de datos, regresión que bloquea usuarios, crash en producción |
| Necesita Atención | Amarillo | Validación faltante, degradación de rendimiento, breaking change sin documentar, Poco Claro sin respuesta por >7 días |
| Normal | Verde | Todo lo demás |

#### 5. Inactividad

| Estado | Criterio |
|--------|----------|
| Activo | Actualizado dentro de los últimos 30 días |
| Inactivo | Sin actividad 30–90 días |
| Muy Inactivo | Sin actividad >90 días |

Usar campo `updatedAt`. La inactividad NO depende del conteo de comentarios — una issue comentada con `updatedAt` antiguo sigue siendo inactiva.

#### 6. Recomendaciones

Una acción recomendada por issue:

| Situación | Acción |
|-----------|--------|
| Categoría = Poco Claro, body vacío | Comentar solicitando detalles |
| Jaccard >= 0.60 con issue conocida | Cerrar como duplicado, vincular original |
| Muy inactiva + sin asignado | Comentar solicitando estado, sugerir cierre |
| Riesgo = Rojo | Fijar al tope del triage, escalar inmediatamente |
| Categoría = Fuera de Alcance | Cerrar con explicación |
| PR-linked | No se necesita acción (rastreada vía PR) |
| Normal + etiquetada | No se necesita acción |

### Salida — Tablas de Triage

```
## Issues Abiertas ({count})

### Críticas — Atención Inmediata (Riesgo: Rojo)
| # | Título | Categoría | Reportero | Días Abierta | Acción |
|---|--------|-----------|-----------|--------------|--------|

### Vinculadas a PR (rastreadas en PRs abiertos)
| # | Título | Categoría | PR | Días Abierta |
|---|--------|-----------|----|--------------|

### Issues Activas
| # | Título | Categoría | Etiquetas | Reportero | Días | Acción |
|---|--------|-----------|-----------|-----------|------|--------|

### Candidatos a Duplicado
| # | Título | Similar a | Jaccard | Acción |
|---|--------|-----------|---------|--------|

### Issues Inactivas
| # | Título | Categoría | Última Actividad | Reportero | Acción |
|---|--------|-----------|------------------|-----------|--------|

### Resumen
- Total abiertas: {N}
- Críticas (Rojo): {count}
- Vinculadas a PR: {count}
- Candidatos a duplicado: {count}
- Inactivas (30–90d): {count}
- Muy inactivas (>90d): {count}
- Sin etiqueta: {count}
- Acciones recomendadas: {comentar: N, etiquetar: N, cerrar: N}
```

0 issues → mostrar `Sin issues abiertas.` y detenerse.

**Reglas de protección** (aplican a todas las fases):
- Nunca cerrar una issue creada por un colaborador sin confirmación explícita del usuario
- Nunca re-etiquetar una issue que ya tiene etiquetas (solo agregar etiquetas faltantes)
- Si el body está vacío → siempre solicitar detalles antes de cualquier otra acción
- Nunca cerrar automáticamente una issue Roja sin confirmación del usuario

### Copia Automática

Después de mostrar las tablas de triage, copiar al portapapeles usando el comando apropiado de la plataforma:

```bash
UNAME=$(uname -s)
if [ "$UNAME" = "Darwin" ]; then
  pbcopy <<'EOF'
{tablas de triage completas}
EOF
elif command -v xclip &>/dev/null; then
  echo "{tablas de triage completas}" | xclip -selection clipboard
elif command -v wl-copy &>/dev/null; then
  echo "{tablas de triage completas}" | wl-copy
elif command -v clip.exe &>/dev/null; then
  echo "{tablas de triage completas}" | clip.exe
fi
```

Confirmar: `Triage tables copied to clipboard.` (EN) / `Tablas de triage copiadas al portapapeles.` (ES)

---

## Fase 2 — Análisis Profundo (opcional)

### Selección de Issues

**Si se pasa argumento**:
- `"all"` → todas las issues con acciones recomendadas
- Números (`"42 57"`) → solo esas issues
- Sin argumento → proponer vía `AskUserQuestion`

**Si no hay argumento**, mostrar:

```
question: "¿Qué issues quieres analizar en profundidad?"
header: "Análisis Profundo"
multiSelect: true
options:
  - label: "Todas ({N} issues con acciones recomendadas)"
    description: "Lanzar agentes de análisis paralelo para cada issue accionable"
  - label: "Solo críticas ({M} issues Rojas)"
    description: "Enfocarse en issues de alto riesgo que requieren acción inmediata"
  - label: "Candidatos a duplicado ({K} issues)"
    description: "Verificar similitud de Jaccard con body completo + comentarios"
  - label: "Solo inactivas ({J} issues inactivas)"
    description: "Decidir qué issues inactivas cerrar vs. revivir"
  - label: "Omitir"
    description: "Detenerse aquí — solo auditoría"
```

Si "Omitir" → finalizar flujo de trabajo.

### Ejecutar Análisis

Para cada issue seleccionada, lanzar un agente de análisis vía **Task tool en paralelo**:

```
subagent_type: general
model: sonnet
prompt: |
  Analizar issue de GitHub #{num}: "{title}"

  **Metadatos**: Categoría={category}, Riesgo={risk}, Días abierta={days}, Etiquetas={labels}
  **Reportero**: @{author} ({collaborator? "collaborator" : "external"})
  **Asignados**: {assignees or "none"}

  **Body**:
  {body}

  **Comentarios** (obtener vía: gh issue view {num} --json comments):
  {comments[].body — truncar en 5000 caracteres total}

  **Candidatos a duplicado**: {jaccard_results or "none found"}
  **PRs vinculados**: {pr_refs or "none"}

  Tareas:
  1. Verificar la categoría asignada en la Fase 1 (¿correcta? sugerir alternativa si no)
  2. Si es candidato a duplicado: confirmar o negar similitud con justificación
  3. Si es Poco Claro/needs-info: identificar exactamente qué información falta
  4. Sugerir la acción más apropiada con texto exacto si se necesita un comentario
  5. Estimar esfuerzo para corregir si es un Bug o Solicitud de Funcionalidad (XS/S/M/L/XL)

  Retornar salida estructurada:
  ### Verificación
  ### Análisis de Duplicados
  ### Información Faltante
  ### Acción Recomendada
  ### Estimación de Esfuerzo
```

**Fallback si los agentes paralelos no están disponibles**: ejecutar análisis secuencialmente, una issue a la vez. Notificar al usuario: `Ejecutando análisis secuencial (agentes paralelos no disponibles).`

Obtener comentarios completos vía:
```bash
gh issue view {num} --json comments --jq '.comments[].body'
```

Agregar todos los reportes. Mostrar un resumen después de completar todos los análisis.

---

## Fase 3 — Acciones (validación obligatoria)

### Generación de Borradores

Para cada issue analizada, generar la acción apropiada usando la plantilla `templates/issue-comment.md`.

**3 tipos de acción**:

| Tipo | Comando | Cuándo |
|------|---------|--------|
| Comentar | `gh issue comment {num} --body-file -` | Necesita info, ping de inactividad, explicación de fuera de alcance |
| Etiquetar | `gh issue edit {num} --add-label "{label}"` | Issue sin etiqueta con categoría clara |
| Cerrar | `gh issue close {num} --reason "not planned"` | Duplicado, fuera de alcance, muy inactiva |

**Reglas**:
- Idioma de comentarios: **Inglés** (audiencia internacional)
- Etiquetas agregadas: usar solo etiquetas existentes del repo (obtener con `gh label list`)
- Razón de cierre: `"not planned"` para fuera de alcance/duplicado, `"completed"` solo si un fix fue mergeado
- Nunca publicar un comentario Y cerrar en la misma acción sin que el usuario vea ambos borradores
- Siempre adjuntar un comentario al cerrar (explicar por qué)

### Mostrar y Validar

**Mostrar TODAS las acciones redactadas** en formato:

```
---
### Borrador — Issue #{num}: {title}

**Acción**: {Comentar / Etiquetar / Cerrar + Comentar}
**Razón**: {1 oración}

{texto completo del comentario si aplica}

---
```

Luego solicitar validación vía `AskUserQuestion`:

```
question: "Estas acciones están listas. ¿Cuáles quieres ejecutar?"
header: "Ejecutar Acciones de Triage"
multiSelect: true
options:
  - label: "Todas ({N} acciones)"
    description: "Ejecutar todas las acciones de triage redactadas"
  - label: "Issue #{x} — {title_truncated} ({action_type})"
    description: "Ejecutar solo esta acción"
  - label: "Ninguna"
    description: "Cancelar — no ejecutar nada"
```

(Generar una opción por issue + "Todas" + "Ninguna")

### Ejecución

Para cada acción validada:

```bash
# Comentar
gh issue comment {num} --body-file - <<'TRIAGE_EOF'
{comment}
TRIAGE_EOF

# Etiquetar
gh issue edit {num} --add-label "{label}"

# Cerrar con comentario
gh issue comment {num} --body-file - <<'TRIAGE_EOF'
{close comment}
TRIAGE_EOF
gh issue close {num} --reason "not planned"
```

Confirmar cada acción: `Acción ejecutada en issue #{num}: {title}`

Si "Ninguna" → `No se ejecutaron acciones. Flujo de trabajo completo.`

---

## Casos Límite

| Situación | Comportamiento |
|-----------|---------------|
| 0 issues abiertas | Mostrar `Sin issues abiertas.` + detenerse |
| Body vacío | Categoría = Poco Claro, acción = solicitar detalles, nunca asumir |
| Colaborador como reportero | Proteger de cierre automático, marcar explícitamente en la tabla |
| Jaccard inconcluso (0.55–0.65) | Marcar como "posible duplicado — verificar manualmente" |
| Etiqueta no existe en el repo | Omitir acción de etiquetado, notificar al usuario que cree la etiqueta primero |
| Issue ya cerrada durante el flujo | Omitir silenciosamente, anotar en resumen |
| `gh api .../collaborators` 403/404 | Fallback a autores de últimos 10 PRs mergeados |
| Agentes paralelos no disponibles | Ejecutar análisis secuencial, notificar al usuario |
| Body muy grande (>5000 caracteres) | Truncar a 5000 caracteres con nota `[truncado]` |
| Milestone asignado | Incluir en la tabla, nunca cerrar issues con milestone sin confirmación |

---

## Notas

- Siempre derivar owner/repo vía `gh repo view`, nunca hardcodear
- Usar `gh` CLI (no `curl` GitHub API) excepto para lista de colaboradores
- `comments` en `gh issue list --json comments` = solo conteo; contenido completo requiere `gh issue view {num} --json comments`
- Nunca ejecutar ninguna acción sin validación explícita del usuario en el chat
- Las acciones redactadas deben ser visibles ANTES de cualquier `gh issue comment` o `gh issue close`
- Jaccard se calcula localmente — sin API externa, sin librería, operaciones puras de conjuntos sobre datos obtenidos
- Firma en todos los comentarios: `*Triaged via Claude Code /issue-triage*`

---

## Relacionado: /pr-triage

| | `/issue-triage` | `/pr-triage` |
|--|----------------|--------------|
| **Alcance** | Backlog de issues | Backlog de PRs |
| **Usar cuando** | Ponerse al día con feedback de reporteros, limpieza periódica de issues | Ponerse al día tras acumulación de PRs |
| **Fases** | 3 (auditoría + análisis profundo + acciones) | 3 (auditoría + revisión profunda + comentarios) |
| **Agentes** | Sub-agentes paralelos por issue | Sub-agentes paralelos por PR |
| **Detección de duplicados** | Similitud de Jaccard en título+body | % de superposición de archivos entre PRs |
| **Acciones** | Comentar / etiquetar / cerrar | Comentario de revisión en GitHub |
| **Validación** | AskUserQuestion antes de ejecutar | AskUserQuestion antes de publicar |

**Regla de decisión**: usa `/issue-triage` para gestión de backlog de issues, `/pr-triage` para backlog de revisión de código.
