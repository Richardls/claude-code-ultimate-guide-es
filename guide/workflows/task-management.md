---
title: "Flujo de Trabajo de Gestión de Tareas"
description: "Coordinación de tareas multi-sesión usando Tasks API y TodoWrite para proyectos complejos"
tags: [workflow, guide, agents]
---

# Flujo de Trabajo de Gestión de Tareas

**Versión**: Claude Code v2.1.16+
**Prerrequisitos**: Comprensión de flujos de trabajo multi-sesión, competencia básica en CLI
**Tiempo**: 15-30 min para aprender, se aplica a todos los proyectos complejos

## Resumen

La gestión de tareas en Claude Code evolucionó significativamente en v2.1.16 con la introducción de la **Tasks API**, complementando la herramienta original **TodoWrite**. Este flujo de trabajo te enseña cuándo usar cada sistema y cómo aprovechar la coordinación de tareas multi-sesión para proyectos complejos.

**Cuándo usar este flujo de trabajo:**
- Proyectos que abarcan múltiples sesiones de codificación
- Escenarios de coordinación multi-agente
- Jerarquías de tareas complejas con dependencias
- Necesidad de retomar trabajo después de compactación de contexto o interrupción de sesión

**Cuándo NO usar:**
- Implementaciones directas de una sola sesión
- Correcciones rápidas o codificación exploratoria
- Tareas completables en <10 minutos

---

## Referencia Rápida de Comparación de Sistemas

| Característica | TodoWrite (Legacy) | Tasks API (v2.1.16+) |
|---------------|-------------------|---------------------|
| **Persistencia** | Solo memoria de sesión | Almacenamiento en disco (`~/.claude/tasks/`) |
| **Multi-sesión** | Lost on session end | Sobrevive entre sesiones |
| **Dependencias** | Ordenamiento manual | Bloqueo de tareas (A bloquea B) |
| **Coordinación** | Agente único | Multi-agente con broadcast |
| **Seguimiento de estado** | pending/in_progress/completed | pending/in_progress/completed |
| **Cuándo usar** | Todos simples de una sola sesión | Proyectos complejos multi-sesión |

**Flag de migración** (v2.1.19+):
```bash
# Use old system (TodoWrite)
CLAUDE_CODE_ENABLE_TASKS=false claude

# Use new system (Tasks API) - default since v2.1.19
claude
```

---

## Fase 1 del Flujo de Trabajo: Planificación de Tareas

**Objetivo**: Descomponer trabajo complejo en unidades rastreables y ejecutables

### Paso 1: Analizar el Alcance

Antes de crear tareas, entiende qué vas a construir:

```bash
# Discovery pattern
claude
> "Analyze this codebase for implementing JWT authentication:
  - Glob for existing auth patterns
  - Grep for security-related code
  - Identify integration points"
```

### Paso 2: Diseñar la Jerarquía de Tareas

Divide el trabajo en fases lógicas con dependencias:

**Ejemplo: Sistema de Autenticación**
```
Authentication System (parent)
├── 1. Login endpoint (no dependencies)
├── 2. Token refresh (depends on #1)
├── 3. Logout endpoint (depends on #1)
└── 4. Integration tests (depends on #1, #2, #3)
```

### Paso 3: Crear la Estructura de Tareas

Usa `TaskCreate` para materializar tu plan:

```bash
# Session 1: Planning phase
export CLAUDE_CODE_TASK_LIST_ID="auth-system-v2"
claude

# Inside Claude session:
> "Create a task hierarchy for JWT authentication:

  Parent task: 'Implement JWT authentication system'
  - Description: Add JWT-based auth with refresh tokens and secure storage

  Child tasks:
  1. 'Create login endpoint' (no dependencies)
  2. 'Implement token refresh logic' (depends on task 1)
  3. 'Create logout endpoint' (depends on task 1)
  4. 'Write integration tests' (depends on tasks 1, 2, 3)

  Use TaskCreate with proper metadata."
```

**Salida esperada de Claude:**
```json
{
  "tasks": [
    {
      "id": "task-auth-parent",
      "title": "Implement JWT authentication system",
      "status": "pending",
      "children": ["task-login", "task-refresh", "task-logout", "task-tests"]
    },
    {
      "id": "task-login",
      "title": "Create login endpoint",
      "status": "pending",
      "dependencies": [],
      "metadata": {"priority": "high", "estimated_duration": "2h"}
    },
    {
      "id": "task-refresh",
      "title": "Implement token refresh logic",
      "status": "pending",
      "dependencies": ["task-login"],
      "metadata": {"priority": "high", "estimated_duration": "1h"}
    }
    // ... other tasks
  ]
}
```

---

## Fase 2 del Flujo de Trabajo: Ejecución de Tareas

**Objetivo**: Ejecutar tareas sistemáticamente con seguimiento de progreso

### Patrón de Ejecución

```
TaskList → TaskGet (next pending) → Execute → TaskUpdate → Validate → Repeat
```

### Paso 1: Descubrir la Siguiente Tarea

```bash
# Session 2: Start implementation
export CLAUDE_CODE_TASK_LIST_ID="auth-system-v2"
claude

> "TaskList to show all pending tasks"
```

**Salida:**
```
Tasks for 'auth-system-v2':
✅ task-login: Create login endpoint [completed]
⏳ task-refresh: Implement token refresh logic [pending, blocked by: none]
⏳ task-logout: Create logout endpoint [pending, blocked by: none]
⏳ task-tests: Write integration tests [pending, blocked by: task-refresh, task-logout]
```

### Paso 2: Obtener Detalles de la Tarea

```bash
> "TaskGet task-refresh to see full requirements"
```

**Salida:**
```json
{
  "id": "task-refresh",
  "title": "Implement token refresh logic",
  "description": "Create endpoint POST /auth/refresh that validates refresh token and issues new access token",
  "status": "pending",
  "dependencies": ["task-login"],
  "metadata": {
    "priority": "high",
    "estimated_duration": "1h",
    "files": ["src/auth/refresh.ts", "src/middleware/auth.ts"]
  }
}
```

### Paso 3: Ejecutar y Actualizar

```bash
> "Mark task-refresh as in_progress, then implement the token refresh endpoint according to requirements"

# Claude executes: TaskUpdate task-refresh status=in_progress
# Claude implements the feature...
# Upon completion:

> "Mark task-refresh as completed"
# Claude executes: TaskUpdate task-refresh status=completed
```

### Paso 4: Validar

```bash
> "Run tests for token refresh functionality"

# If tests pass:
# ✅ Task remains completed

# If tests fail:
> "TaskUpdate task-refresh status=in_progress, add error details to metadata and fix issues"
```

---

## Fase 3 del Flujo de Trabajo: Gestión de Sesiones

**Objetivo**: Retomar trabajo sin problemas entre sesiones y límites de contexto

### Mecanismo de Persistencia

**Ubicación de almacenamiento**: `~/.claude/tasks/<task-list-id>/`

Las tareas sobreviven a:
- Terminación de sesión
- Compactación de contexto (`/compact`)
- Reinicios del sistema
- Múltiples días de interrupción

#### Limitaciones de Visibilidad de Campos

**TaskList devuelve solo**: `id`, `subject`, `status`, `owner`, `blockedBy`

**Falta en la salida de TaskList**:
- `description` (requiere TaskGet por tarea)
- `metadata` (campos personalizados como prioridad, estimaciones)
- `activeForm` (texto de spinner de progreso)

**Ajuste del flujo de trabajo**:

```bash
# DON'T: Assume you can scan all descriptions
TaskList  # Shows subjects only

# DO: Fetch selectively
TaskList                    # Get overview (which tasks exist, statuses)
TaskGet(task-auth-login)    # Get full details for specific task
TaskGet(task-auth-tests)    # Get details for next task
```

**Cuándo esto importa**:
- Proyectos complejos con descripciones de tareas detalladas (>50 palabras por tarea)
- Coordinación multi-agente que requiere visibilidad de contexto compartido
- Necesidad de escanear rápidamente todas las notas de tareas para decidir el punto de reanudación

**Conciencia de costos**:
- TaskList = 1 llamada API
- Obtener descripciones de N tareas = 1 + N llamadas
- Para 20 tareas, eso es 20x de overhead si necesitas todas las descripciones

**Mitigación**:
- Usa el campo `subject` para información crítica (visible en TaskList)
- Mantén `description` conciso (50-100 palabras máximo)
- Almacena planes detallados en archivos markdown (`docs/plan-*.md`)

### Patrón de Reanudación

```bash
# Days later, different terminal session
export CLAUDE_CODE_TASK_LIST_ID="auth-system-v2"
claude

> "TaskList to show current state"

# Output shows exactly where you left off:
# ✅ task-login [completed]
# ✅ task-refresh [completed]
# ⏳ task-logout [pending]
# ⏳ task-tests [pending, blocked by: task-logout]

> "Continue with next pending task that isn't blocked"
```

### Coordinación Multi-Terminal

**Caso de uso**: Ejecutar múltiples instancias de Claude trabajando en el mismo proyecto

```bash
# Terminal 1: Frontend work
export CLAUDE_CODE_TASK_LIST_ID="auth-system-v2"
claude
> "Work on task-logout endpoint"

# Terminal 2: Test writing (simultaneous)
export CLAUDE_CODE_TASK_LIST_ID="auth-system-v2"
claude
> "TaskList - check what's completed so I can write tests"

# Both terminals see real-time state updates
```

**Advertencia**: Usa IDs de lista de tareas específicos del repositorio para evitar contaminación entre proyectos:
```bash
# ❌ BAD: Generic ID used across multiple repos
export CLAUDE_CODE_TASK_LIST_ID="my-project"

# ✅ GOOD: Repo-specific with context
export CLAUDE_CODE_TASK_LIST_ID="mycompany-api-auth-refactor"
```

---

## Integración: TDD + Gestión de Tareas

Combina Test-Driven Development con seguimiento de tareas para cobertura de pruebas sistemática.

### Patrón: Ejecución de Tareas Test-First

```bash
export CLAUDE_CODE_TASK_LIST_ID="tdd-feature-x"
claude

# Create tasks with test-first approach
> "Create task hierarchy for feature X:

  For each feature component:
  1. Task: 'Write failing tests for [component]'
  2. Task: 'Implement [component] to pass tests' (depends on #1)
  3. Task: 'Refactor [component]' (depends on #2)

  Use TDD red-green-refactor cycle per task."
```

### Ejemplo: Feature de Login con TDD

```bash
# Phase 1: Red (failing tests)
TaskCreate: {
  title: "Write failing tests for login endpoint",
  description: "Test cases: valid credentials, invalid password, user not found, rate limiting",
  status: "pending"
}

# Execute test writing
> "Implement task-login-tests, ensure all tests fail initially"

# Phase 2: Green (minimal implementation)
TaskCreate: {
  title: "Implement login endpoint (minimal)",
  description: "Make tests pass with simplest possible implementation",
  dependencies: ["task-login-tests"],
  status: "pending"
}

# Phase 3: Refactor
TaskCreate: {
  title: "Refactor login endpoint",
  description: "Optimize, remove duplication, improve readability",
  dependencies: ["task-login-impl"],
  status: "pending"
}
```

**Referencia completa del flujo de trabajo**: Ver [TDD con Claude](tdd-with-claude.md#task-management-integration)

---

## Integración: Desarrollo Plan-Driven + Gestión de Tareas

Convierte planes estratégicos en jerarquías de tareas ejecutables.

### Patrón: Transformación de Plan a Tareas

```bash
# Step 1: Enter plan mode
claude
> [Press Shift+Tab to enter Plan Mode]

# Step 2: Create architectural plan
> "Design architecture for microservices migration:
  - Identify service boundaries
  - Plan data migration strategy
  - Design API contracts"

# Step 3: Exit plan mode with task creation
> "Convert this plan into a task hierarchy using TaskCreate"
```

### Ejemplo: Migración a Microservicios

**Salida del plan:**
```
Phase 1: Analysis (Week 1)
- Map monolith dependencies
- Identify bounded contexts
- Design service boundaries

Phase 2: Infrastructure (Week 2)
- Set up service templates
- Configure API gateway
- Establish monitoring

Phase 3: Migration (Week 3-6)
- Extract user service
- Extract order service
- Migrate database schemas
```

**Transformación a tareas:**
```bash
TaskCreate: {
  title: "Microservices migration",
  children: [
    {
      title: "Phase 1: Analysis",
      children: [
        {title: "Map monolith dependencies", priority: "critical"},
        {title: "Identify bounded contexts", dependencies: ["map-deps"]},
        {title: "Design service boundaries", dependencies: ["bounded-contexts"]}
      ]
    },
    {
      title: "Phase 2: Infrastructure",
      dependencies: ["phase-1"],
      children: [
        {title: "Set up service templates"},
        {title: "Configure API gateway", dependencies: ["templates"]},
        {title: "Establish monitoring"}
      ]
    }
    // ... Phase 3
  ]
}
```

**Referencia completa del flujo de trabajo**: Ver [Desarrollo Plan-Driven](plan-driven.md#task-hierarchy-design)

---

## Guía de Migración de TodoWrite

### Cuándo Migrar

**Quédate con TodoWrite si:**
- Todos los trabajos se completan en una sola sesión
- No se necesita coordinación multi-agente
- Listas de tareas lineales simples (sin dependencias)
- Usas Claude Code < v2.1.16

**Migra a Tasks API si:**
- El trabajo abarca múltiples sesiones
- Necesitas persistencia de tareas a lo largo de días/semanas
- Grafos de dependencias complejos
- Colaboración multi-terminal
- Quieres retomar después de compactación de contexto

### Pasos de Migración

#### Paso 1: Identificar Uso de TodoWrite

```bash
# Find existing TodoWrite usage in your CLAUDE.md or workflows
grep -r "TodoWrite" .claude/
```

#### Paso 2: Convertir Listas de TodoWrite a Tasks

**Antes (TodoWrite):**
```markdown
- [ ] Implement user authentication
- [ ] Add password hashing
- [ ] Create session management
- [ ] Write tests
```

**Después (Tasks API):**
```bash
export CLAUDE_CODE_TASK_LIST_ID="user-auth-2026"
claude

> "Create tasks:
  1. 'Implement user authentication' (parent)
     - Child: 'Add password hashing'
     - Child: 'Create session management' (depends on hashing)
     - Child: 'Write tests' (depends on auth, hashing, sessions)"
```

#### Paso 3: Actualizar Instrucciones en CLAUDE.md

**Antes:**
```markdown
For complex tasks:
- Use TodoWrite to create task list
- Execute tasks sequentially
```

**Después:**
```markdown
For complex tasks:
- Set CLAUDE_CODE_TASK_LIST_ID=<project-name>
- Use TaskCreate for hierarchical planning
- Execute with TaskUpdate status tracking
- Resume with TaskList in new sessions
```

#### Paso 4: Probar la Migración

```bash
# Create test task list
export CLAUDE_CODE_TASK_LIST_ID="migration-test"
claude

> "Create 3 test tasks with dependencies, mark one completed, then exit"

# Relaunch in new session
export CLAUDE_CODE_TASK_LIST_ID="migration-test"
claude

> "TaskList - verify tasks persisted correctly"

# Expected: See all 3 tasks with correct states
```

---

## Patrones y Anti-Patrones

### Buenos Patrones

#### 1. Descomposición Jerárquica de Tareas

```bash
Project (parent)
└── Feature A (child of project)
    ├── Component A1 (child of Feature A)
    │   ├── Implementation (leaf task)
    │   └── Tests (leaf task, depends on Implementation)
    └── Component A2
        └── ...
```

**Por qué funciona**: Refleja la estructura natural del proyecto, hace las dependencias explícitas

#### 2. Ordenamiento por Dependencias

```bash
# Always define dependencies when creating tasks
TaskCreate: {
  title: "Deploy to production",
  dependencies: ["run-tests", "code-review", "backup-database"],
  metadata: {blocking_reason: "Safety checks required"}
}
```

**Por qué funciona**: Previene ejecución prematura, impone puertas de calidad

#### 3. Actualizaciones de Estado Granulares

```bash
# Bad: Large task marked completed without intermediate updates
TaskCreate: {title: "Build entire auth system"}
# ... hours later ...
TaskUpdate: {id: "auth-system", status: "completed"}

# Good: Frequent status updates as work progresses
TaskUpdate: {id: "auth-system", status: "in_progress", progress: "25%"}
TaskUpdate: {id: "auth-system", status: "in_progress", progress: "50%"}
TaskUpdate: {id: "auth-system", status: "in_progress", progress: "75%"}
TaskUpdate: {id: "auth-system", status: "completed"}
```

**Por qué funciona**: Proporciona visibilidad, permite reanudación con conocimiento de contexto

#### 4. Tareas Ricas en Metadata

```bash
TaskCreate: {
  title: "Optimize database queries",
  description: "Reduce query time for user dashboard from 2s to <200ms",
  metadata: {
    priority: "high",
    estimated_duration: "3h",
    related_files: ["src/db/queries.ts", "src/db/indexes.sql"],
    performance_baseline: "2000ms",
    performance_target: "200ms",
    related_issue: "https://github.com/org/repo/issues/123"
  }
}
```

**Por qué funciona**: Reanudación rica en contexto, delegación más fácil, mejor documentación

### Anti-Patrones

#### 1. Tareas Monolíticas (>10 pasos)

```bash
# ❌ BAD: Task too large, hard to track progress
TaskCreate: {
  title: "Implement entire payment system",
  description: "Stripe integration, webhooks, refunds, disputes, reporting, admin UI, ..."
}

# ✅ GOOD: Break into phases
TaskCreate: {
  title: "Payment system - Phase 1: Core integration",
  children: [
    {title: "Stripe SDK setup"},
    {title: "Payment intent creation"},
    {title: "Webhook handling"}
  ]
}
```

#### 2. Dependencias Faltantes

```bash
# ❌ BAD: Tasks can execute in wrong order
TaskCreate: {title: "Deploy to production"} # No dependencies
TaskCreate: {title: "Write tests"} # No dependencies

# ✅ GOOD: Explicit ordering
TaskCreate: {
  title: "Deploy to production",
  dependencies: ["write-tests", "run-tests", "code-review"]
}
```

#### 3. Tareas Huérfanas Sin Contexto

```bash
# ❌ BAD: Future you won't remember what this means
TaskCreate: {
  title: "Fix the bug",
  description: "That one from yesterday"
}

# ✅ GOOD: Self-contained context
TaskCreate: {
  title: "Fix login timeout on Safari",
  description: "Users on Safari 17.2+ experience session timeout after 5min. Expected: 30min timeout. Root cause: cookie SameSite=Strict not supported.",
  metadata: {
    browser: "Safari 17.2+",
    error_message: "Session expired",
    related_commit: "a1b2c3d",
    slack_thread: "https://slack.com/archives/C123/p456"
  }
}
```

#### 4. Desajuste de Estado

```bash
# ❌ BAD: Task marked completed but tests fail
TaskUpdate: {id: "login-feature", status: "completed"}
# Tests run later: 3 failures

# ✅ GOOD: Validation before completion
> "Run tests for login feature"
# If tests pass:
TaskUpdate: {id: "login-feature", status: "completed", metadata: {test_results: "pass"}}
# If tests fail:
TaskUpdate: {id: "login-feature", status: "in_progress", metadata: {test_results: "3 failures", error_log: "..."}}
```

---

## Solución de Problemas

### P: Las tareas no persisten entre sesiones

**Síntoma**: `TaskList` muestra vacío después de reiniciar Claude

**Solución**:
```bash
# Ensure CLAUDE_CODE_TASK_LIST_ID is set before launching
export CLAUDE_CODE_TASK_LIST_ID="your-project-name"
claude

# Verify storage directory exists
ls ~/.claude/tasks/your-project-name/
```

### P: Múltiples proyectos compartiendo listas de tareas

**Síntoma**: Ves tareas del Proyecto A cuando trabajas en el Proyecto B

**Causa**: Usar el mismo ID de lista de tareas en diferentes repositorios

**Solución**:
```bash
# Use repo-specific IDs with context
cd ~/projects/api
export CLAUDE_CODE_TASK_LIST_ID="api-v2-migration"
claude

cd ~/projects/frontend
export CLAUDE_CODE_TASK_LIST_ID="frontend-redesign"
claude
```

### P: TodoWrite se sigue usando en lugar de Tasks API

**Síntoma**: Las tareas no persisten incluso con el ID de lista de tareas configurado

**Causa**: `CLAUDE_CODE_ENABLE_TASKS=false` configurado en el entorno

**Solución**:
```bash
# Check environment
env | grep CLAUDE_CODE_ENABLE_TASKS

# Unset if present
unset CLAUDE_CODE_ENABLE_TASKS

# Or explicitly enable (v2.1.19+ defaults to enabled)
export CLAUDE_CODE_ENABLE_TASKS=true
```

### P: Las dependencias de tareas no se respetan

**Síntoma**: Claude ejecuta tareas bloqueadas antes de que las dependencias se completen

**Causa**: Las dependencias no se definieron correctamente en TaskCreate

**Solución**:
```bash
# Ensure dependencies use correct task IDs
TaskCreate: {
  title: "Task B",
  dependencies: ["task-a-id"], # ✅ Use actual task ID
  # NOT dependencies: ["Task A"] # ❌ Task title won't work
}

# Verify dependencies:
TaskGet task-b-id
# Should show: "blockedBy": ["task-a-id"]
```

---

## Avanzado: Metadata Personalizada de Tareas

Extiende las tareas con metadata específica del dominio para flujos de trabajo mejorados.

### Convenciones de Metadata

**Tareas de optimización de rendimiento:**
```json
{
  "metadata": {
    "type": "performance",
    "baseline_metric": "2000ms",
    "target_metric": "200ms",
    "profiling_tool": "Chrome DevTools",
    "measurement_location": "dashboard load time"
  }
}
```

**Tareas de seguridad:**
```json
{
  "metadata": {
    "type": "security",
    "severity": "critical",
    "cve_id": "CVE-2024-1234",
    "affected_versions": "< 2.1.0",
    "mitigation": "Update package X to v3.0+"
  }
}
```

**Tareas de corrección de bugs:**
```json
{
  "metadata": {
    "type": "bugfix",
    "issue_url": "https://github.com/org/repo/issues/456",
    "reported_by": "user@example.com",
    "reproduction_steps": "1. Login 2. Navigate to dashboard 3. Click export",
    "error_message": "TypeError: Cannot read property 'map' of undefined"
  }
}
```

### Consultas por Metadata

```bash
# Filter tasks by type (requires scripting, not built-in)
TaskList | jq '.tasks[] | select(.metadata.type == "security")'

# Find high-priority pending tasks
TaskList | jq '.tasks[] | select(.metadata.priority == "high" and .status == "pending")'
```

---

## Flujos de Trabajo Relacionados

- **[TDD con Claude](tdd-with-claude.md)** - Desarrollo test-first con seguimiento de tareas
- **[Desarrollo Plan-Driven](plan-driven.md)** - Planificación estratégica a jerarquías de tareas
- **[Refinamiento Iterativo](iterative-refinement.md)** - Mejoras incrementales con tareas
- **[Flujo de Trabajo de Exploración](exploration-workflow.md)** - Fase de descubrimiento antes de crear tareas

---

## Referencia

**Documentación de herramientas**: Ver [Sección 5.X de la Guía Definitiva](../ultimate-guide.md#5x-task-management-system)

**Fuentes:**
- Oficial: [Claude Code CHANGELOG v2.1.16](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- Oficial: [System Prompts - TaskCreate](https://github.com/Piebald-AI/claude-code-system-prompts)
- Comunidad: [paddo.dev - From Beads to Tasks](https://paddo.dev/blog/from-beads-to-tasks/)
- Comunidad: [llbbl.blog - Two Changes in Claude Code](https://llbbl.blog/2026/01/25/two-changes-in-claude-code.html)

**Seguimiento de versiones**: Este flujo de trabajo documenta Claude Code v2.1.16+ (publicado 2026-01-22). Verifica los últimos cambios en [claude-code-releases.yaml](../../machine-readable/claude-code-releases.yaml).
