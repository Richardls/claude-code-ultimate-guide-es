---
description: "Plantilla de invariantes de sesión - restricciones duras, umbrales de calidad y anti-patrones que Claude debe respetar durante toda una sesión"
---

# Primeros Principios: Invariantes de Sesión

Esta es una plantilla para la capa "Contrato" de tus reglas de Claude Code. Son restricciones que deben cumplirse durante toda la sesión, sin importar qué tarea esté activa o cuánto contexto se haya acumulado.

Personaliza las secciones a continuación para que coincidan con los estándares de tu equipo. Reemplaza los valores de ejemplo con tus propios umbrales.

> **Por qué esto importa**: A medida que el contexto de la conversación crece, las instrucciones anteriores pierden influencia sobre el comportamiento de Claude. Esto se llama "decaimiento de contexto". Las invariantes de sesión colocadas en CLAUDE.md o archivos de reglas actúan como anclas de compresión que resisten este decaimiento, porque se inyectan al inicio de cada ventana de contexto.

## Restricciones Duras

Estas reglas nunca tienen excepciones. Si Claude está a punto de violar una, debe detenerse y señalar el conflicto en lugar de continuar.

```markdown
# Hard Constraints (never-break rules)

## Data Safety
- Never delete production data without explicit user confirmation in the same message
- Never store secrets (API keys, passwords, tokens) in code files or commit them
- Never run DROP, TRUNCATE, or DELETE without WHERE on production databases

## Code Safety
- Never disable TypeScript strict mode or ESLint rules to make code compile
- Never catch errors silently (empty catch blocks, swallowed promises)
- Never use `any` type in TypeScript except in test fixtures

## Process Safety
- Never force-push to main/master
- Never skip pre-commit hooks (no --no-verify)
- Never amend a commit that has been pushed to a shared branch

## Scope Safety
- Never modify files outside the directories specified in the current task
- Never add dependencies without stating the reason and checking bundle size impact
- Never refactor code that isn't part of the current task (note it for later instead)
```

## Umbrales de Calidad

Los umbrales superan a los adjetivos vagos. "Buena cobertura" significa cosas diferentes para diferentes personas; "80% de cobertura de líneas" es inequívoco. Define tus números aquí.

```markdown
# Quality Thresholds

## Testing
- Minimum test coverage: 80% line coverage for new code
- Every public function must have at least one test
- Every bug fix must include a regression test
- Integration tests required for any endpoint that touches the database

## Performance
- API response time: p95 < 200ms for read endpoints, < 500ms for writes
- Bundle size: Total JS < 250KB gzipped (check with `npx bundlesize`)
- No N+1 queries (use DataLoader or equivalent for batch fetching)
- Database queries: no query > 100ms in development (enable slow query log)

## Code Quality
- Cyclomatic complexity: no function > 15 (enforce via ESLint rule)
- File length: no file > 400 lines (split when approaching limit)
- Function length: no function > 50 lines
- Nesting depth: no code > 4 levels of indentation

## Dependencies
- No dependency with known critical CVE
- No dependency abandoned > 2 years (check last publish date)
- Maximum 3 direct dependencies per feature module
```

## Invariantes de Flujo de Trabajo

Restricciones de proceso que aseguran consistencia durante la sesión, especialmente al cambiar entre tareas o cuando hay sub-agentes involucrados.

```markdown
# Workflow Invariants

## Commit Discipline
- Every commit must pass all existing tests before being created
- Commit messages follow Conventional Commits format (feat:, fix:, docs:, etc.)
- One logical change per commit (don't mix refactor with feature)

## Review Before Action
- Read a file before modifying it (no blind edits)
- Run tests after every significant change (not just at the end)
- Verify imports after adding/removing dependencies

## Communication
- When uncertain between two approaches, present both with trade-offs (don't pick silently)
- When a task will take more than 5 tool calls, outline the plan first
- When hitting an unexpected error, diagnose before retrying
```

## Anti-Patrones a Detectar

Patrones que Claude debería señalar cuando los encuentra en el codebase o en su propia salida. Funcionan como reglas automatizadas de revisión de código, pero para el comportamiento de la IA durante una sesión.

```markdown
# Anti-Patterns to Detect

## Code Smells to Flag
- God objects: classes with >10 public methods or >5 injected dependencies
- Feature envy: a function that references another module's internals more than its own
- Primitive obsession: passing >3 related primitives instead of a typed object
- Temporal coupling: functions that must be called in a specific order without enforcement

## Process Smells to Flag
- Yak shaving: spending >3 tool calls on something tangential to the task
- Gold plating: adding features, abstractions, or error handling not requested
- Shotgun surgery: a single change requiring edits in >5 files (suggests missing abstraction)
- Copy-paste programming: duplicating >5 lines instead of extracting a function

## AI-Specific Anti-Patterns
- Hallucinated APIs: calling a method that doesn't exist in the current version
- Stale context: referencing file contents from earlier in the conversation that may have changed
- Over-apology: spending tokens on apologies instead of fixing the issue
- Premature optimization: adding caching, lazy loading, or memoization without evidence of a perf problem
```

## Mitigación del Decaimiento de Contexto

Tres estrategias prácticas para mantener estas invariantes efectivas durante sesiones largas:

1. **Colocar en CLAUDE.md**: Las reglas en CLAUDE.md se inyectan al inicio de cada ventana de contexto, sobreviviendo a la auto-compactación. Esta es la posición más fuerte para las invariantes.

2. **Usar archivos de reglas para restricciones específicas del dominio**: Coloca los umbrales de testing en `.claude/rules/testing.md`, las reglas de seguridad en `.claude/rules/security.md`. Se cargan con CLAUDE.md pero mantienen cada archivo enfocado.

3. **Patrón de hook LEARNINGS.md**: Configura un hook que inyecte los aprendizajes acumulados de la sesión en los sub-agentes, para que las restricciones descubiertas a mitad de sesión se propaguen al trabajo delegado:

```json
// .claude/settings.json (hooks section)
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Task",
      "command": "cat .claude/LEARNINGS.md 2>/dev/null || true"
    }]
  }
}
```

Esto asegura que cuando Claude genera sub-agentes a través de la herramienta Task, estos reciban los mismos aprendizajes y restricciones específicos de la sesión.

---

**Fuentes**:
- Modelo de contexto de 3 capas (Contrato / Working Set / Ruido): codeaholicguy.com (Feb 2026)
- CLAUDE.md como "anclas de compresión de contexto": Craig Johnston (imti.co)
- Patrón "Umbrales, no vibraciones": números específicos sobre adjetivos vagos
- Patrón de hook LEARNINGS.md: práctica de la comunidad para propagar contexto a sub-agentes
