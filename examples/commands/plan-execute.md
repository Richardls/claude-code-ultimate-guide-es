---
name: plan-execute
description: "Ejecutar un plan validado: aislamiento en worktree, scaffolding TDD, agentes paralelos por nivel, quality gate con smoke test, creación y merge de PR. Maneja todo hasta el PR mergeado."
---

# Plan Execute — Ejecución hasta PR Mergeado

Ejecuta el plan validado en un worktree aislado. Genera agentes por tarea, verifica calidad, crea y mergea el PR. Maneja todo hasta la limpieza.

Ejecuta `/clear` antes de este comando.

---

## Prerrequisito

Debe existir un plan validado en `docs/plans/plan-{name}.md` con todos los problemas resueltos (salida de `/plan-validate`).

---

## Paso 1: Configuración del Worktree

Crear un git worktree aislado:

```bash
git worktree add .worktrees/{plan-name} -b feature/{plan-name}
```

Toda la ejecución ocurre dentro del worktree. La rama principal permanece limpia durante todo el proceso.

---

## Paso 2: Scaffolding TDD

*Solo para tareas marcadas como TDD en el plan.*

Para cada tarea TDD, antes de cualquier implementación:
1. Escribe los tests fallidos que definen los criterios de aceptación
2. Ejecuta los tests para confirmar que fallan (rojo)
3. Haz commit de los tests fallidos
4. Marca el archivo de test en la tarea para que el agente de implementación lo encuentre

No escribas código de implementación en este paso.

---

## Paso 3: Ejecución Paralela por Niveles

Analiza la lista de tareas del plan. Agrupa las tareas por capa (Capa 1 = base, Capa 2 = depende de la Capa 1, etc.).

**Para cada capa:**
1. Identifica todas las tareas en la capa
2. Genera un agente por tarea en paralelo (Task tool, run_in_background: true)
3. Cada agente recibe: la descripción de su tarea, archivos a modificar, criterios de aceptación y ADRs relevantes
4. Monitorea todos los agentes mediante un bucle de polling con TaskOutput
5. Cada agente hace commit al completar la tarea: `git commit -m "feat: {task-description}"`
6. Espera a que todas las tareas de la capa se completen antes de iniciar la siguiente capa

**Detección de desvíos**: después de cada capa, compara los cambios reales contra la especificación del plan. Si la implementación se desvía significativamente del plan (archivos nuevos no contemplados en el plan, archivos del plan no modificados), marca el problema y pregunta cómo proceder. No continúes silenciosamente ante un desvío.

**Instrucciones del agente para cada tarea:**
```
You are implementing one task from a validated plan.
Task: {description}
Files to modify: {file list}
Acceptance criteria: {criteria}
Relevant ADRs: {adr list}

First principles:
- Build state-of-the-art. No workarounds, no legacy patterns.
- Fix at the correct architectural level, never with component-level hacks.
- If you discover that the plan is wrong or missing context, stop and report — do not improvise architecture.

Commit your changes when complete with message: "feat: {task-description}"
```

---

## Paso 4: Quality Gate

Ejecutar en paralelo:
- Linter
- Type checker (si aplica)
- Suite completa de tests

Si todos pasan: proceder al smoke test.

Si alguno falla: generar un agente de depuración `quality-fixer` con la salida del error. Tiene hasta **3 intentos de auto-corrección**. Después de cada intento, volver a ejecutar el quality gate. Si sigue fallando después de 3 intentos: detenerse, reportar la falla con la salida completa del error y esperar intervención humana.

**Smoke test de integración** *(omitir para planes de solo frontend o solo documentación)*:

Ejecuta los comandos de smoke definidos en la sección `## Integration Verification` del plan. Adicionalmente:
- Si es GraphQL: ejecutar una prueba de introspección para verificar que el esquema es accesible
- Si hay servicios Docker: escanear logs de contenedores buscando entradas de nivel ERROR
- Si hay nuevas rutas de API: verificar que cada una devuelve los códigos de estado esperados

Las fallas del smoke test son depuradas por un agente `quality-fixer-smoke` con el mismo límite de 3 intentos.

---

## Paso 5: Documentación Pre-PR

*En el worktree, antes de crear el PR.*

**Reconciliación del PRD**: compara el comportamiento implementado contra el PRD original. Anota cualquier desviación o adición descubierta durante la implementación. Actualiza el PRD con los datos reales. Estas actualizaciones se envían en el mismo PR que la funcionalidad.

**Archivado del Plan**: mueve `docs/plans/plan-{name}.md` a `docs/plans/completed/plan-{name}.md`. Actualiza el encabezado de estado.

Commit de actualizaciones de documentación: `docs: reconcile PRD and archive plan for {feature-name}`.

---

## Paso 6: Push y PR

Sube la rama del worktree y crea el PR:

```bash
git push origin feature/{plan-name}
gh pr create \
  --title "{feature-name}: {one-line summary from plan}" \
  --body "$(cat .pr-body.md)"
```

Plantilla del cuerpo del PR:
```markdown
## Summary
{plan summary paragraph}

## Changes
{auto-generated from task list: bullet per task with files affected}

## ADRs
{list of ADRs created during this plan}

## Test Plan
{from plan test plan section}

## Smoke Test Results
{output from integration verification}
```

Merge usando squash:
```bash
gh pr merge --squash --delete-branch
```

---

## Paso 7: Métricas Post-Merge

Cambia a develop/main. Actualiza `docs/plans/metrics/{name}.json` con datos de ejecución:
- Cantidad de tareas y desglose por capa
- Cantidad de tareas TDD
- Estadísticas del diff (archivos cambiados, líneas agregadas/eliminadas)
- Resultados del quality gate (pasó/falló, intentos de corrección)
- Resultados del smoke test
- Puntaje de desvío (0-1, qué tan fielmente la implementación siguió el plan)
- Datos del PR (número, commit de merge, timestamp)

Haz commit de la actualización de métricas.

---

## Paso 8: Limpieza del Worktree

```bash
git worktree remove .worktrees/{plan-name}
```

---

## Uso

```
/plan-execute
```

Toma el plan validado más reciente. O especifica:

```
/plan-execute plan-user-authentication
```

## Salida

```
Setting up worktree: .worktrees/user-authentication
Branch: feature/user-authentication

TDD scaffolding: 2 tasks marked TDD
  ✓ Written failing tests for: auth-token-validation
  ✓ Written failing tests for: refresh-token-rotation
  Committed: "test: failing tests for auth pipeline (TDD)"

Executing Layer 1 (3 tasks, parallel)...
  [agent-1] Implementing: JWT token generation service
  [agent-2] Implementing: User session model
  [agent-3] Implementing: Auth middleware
  ✓ Layer 1 complete. 3 commits.

Drift check: Layer 1... ✓ No drift detected.

Executing Layer 2 (2 tasks, parallel)...
  [agent-4] Implementing: Login endpoint
  [agent-5] Implementing: Refresh endpoint
  ✓ Layer 2 complete. 2 commits.

Quality gate...
  ✓ Lint passed
  ✓ Type check passed
  ✓ Tests: 47 passed, 0 failed

Smoke test...
  ✓ GraphQL introspection: OK
  ✓ POST /api/auth/login: 200
  ✓ POST /api/auth/refresh: 200

Pre-PR docs...
  ✓ PRD reconciled (1 minor deviation noted)
  ✓ Plan archived to docs/plans/completed/

PR created: #142 "user-authentication: JWT auth with refresh token rotation"
PR merged (squash). Branch deleted.

Metrics committed. Worktree cleaned.
✅ Feature complete.
```

## Cuándo Usarlo

Después de que `/plan-validate` confirme que todos los problemas están resueltos. Nunca omitas la validación — ejecutar un plan no validado se salta la revisión independiente que detecta ~18 problemas en promedio.

## Ver También

- [Pipeline Plan-Validate-Execute](../../guide/workflows/plan-pipeline.md)
- [Comando Git Worktree](./git-worktree.md)
- [TDD con Claude](../guide/workflows/tdd-with-claude.md)
