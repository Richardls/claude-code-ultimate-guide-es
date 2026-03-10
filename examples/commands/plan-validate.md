---
name: plan-validate
description: "Validación de plan en 2 capas: verificaciones estructurales instantáneas + agentes especialistas activados por disparadores. Auto-corrige problemas usando ADRs y primeros principios. Cada problema debe resolverse antes de la ejecución."
---

# Plan Validate — Validación en 2 Capas

Valida de forma independiente el plan producido por `/plan-start`. No se escribe código. Ejecuta `/clear` después de este comando antes de ejecutar `/plan-execute`.

La validación es separada de la planificación por diseño: los validadores que no escribieron el plan no están anclados a sus suposiciones.

---

## Prerrequisito

Debe existir un archivo de plan commiteado en `docs/plans/plan-{name}.md`. Si existen múltiples planes, lístalos y pregunta al usuario cuál validar.

---

## Capa 1: Validación Estructural

Se ejecuta inmediatamente, sin agentes necesarios. Verifica el documento del plan para:

**Formato y Completitud**
- [ ] Todas las secciones requeridas presentes (Summary, Decisions, Architecture, Tasks, Test Plan, Out of Scope)
- [ ] Cada tarea tiene: descripción, archivos afectados, criterios de aceptación, asignación de capa

**Cadena de Dependencias**
- [ ] Sin dependencias circulares entre tareas
- [ ] Las tareas en capas superiores solo dependen de tareas en capas inferiores
- [ ] Todas las dependencias declaradas existen en el plan

**Existencia de Archivos**
- [ ] Cada archivo listado para modificación realmente existe en el codebase (usar Glob)
- [ ] Los archivos nuevos están en directorios apropiados según las convenciones del proyecto

**Consistencia de ADRs**
- [ ] Las decisiones del plan se alinean con los ADRs creados durante `/plan-start`
- [ ] Sin contradicción con ADRs existentes en `docs/adr/`

**Cumplimiento con CLAUDE.md**
- [ ] El plan respeta todas las reglas estrictas en CLAUDE.md
- [ ] Sin violaciones de primeros principios (sin soluciones temporales, sin shims de compatibilidad retroactiva)

**Cobertura de Tests**
- [ ] Cada nueva función/componente tiene una tarea de test correspondiente
- [ ] Las tareas marcadas como TDD tienen test fallido escrito antes de la tarea de implementación

Registra todos los problemas de la Capa 1 con severidad (BLOCKER / WARNING / INFO) antes de proceder a la Capa 2.

---

## Capa 2: Revisión de Especialistas

Selecciona agentes aplicando reglas de activación al contenido del plan. No se necesita input del usuario — los disparadores son objetivos.

**Pool de agentes de validación:**

| Agente | Disparador | Modelo |
|--------|-----------|--------|
| `security-reviewer` | Auth, pagos, PII, RBAC, nuevas APIs públicas | Opus |
| `db-migration-reviewer` | Nuevas tablas, columnas, índices o archivos de migración | Opus |
| `performance-reviewer` | Nuevas consultas, resolvers, rutas o dependencias agregadas | Sonnet |
| `design-system-reviewer` | Nuevos componentes de UI o cambios de estilo visual | Sonnet |
| `ux-reviewer` | Nuevas páginas, formularios, modales o patrones de interacción | Sonnet |
| `cross-platform-reviewer` | Cambios que tocan tanto web como móvil, o paquetes compartidos | Sonnet |
| `native-app-reviewer` | Pantallas móviles, cambios en paquete de UI nativo | Sonnet |
| `integration-reviewer` | Nuevos servicios externos, bibliotecas o configuración de OTEL | Opus |

Genera los agentes activados en paralelo (herramienta Task, run_in_background: true). Cada agente recibe: el archivo del plan, ADRs relevantes y preguntas dirigidas basadas en su dominio.

Monitorea mediante un bucle de polling con TaskOutput. Reporta progreso al usuario.

Cada agente debe devolver hallazgos estructurados:
```
FINDING: [BLOCKER|WARNING|INFO]
Location: [plan section or file reference]
Issue: [concrete description]
Risk: [what breaks if this isn't addressed]
Suggestion: [specific fix or alternative]
```

---

## Fase de Auto-Corrección

Fusiona los problemas estructurales de la Capa 1 + hallazgos de especialistas de la Capa 2 en una sola lista de problemas. Cada problema debe resolverse. No se puede omitir ninguno.

**Clasifica cada problema:**

**Categoría A — Resolución automática:**
- El problema coincide con una decisión ADR existente → cita el ADR, marca como resuelto
- El problema coincide con un patrón confirmado en PATTERNS.md → cita el patrón, marca como resuelto
- El problema se puede resolver desde primeros principios en CLAUDE.md → aplica la regla, marca como resuelto

**Categoría B — Requiere input humano:**
- Pregunta arquitectónica nueva no cubierta por decisiones existentes
- ADRs en conflicto sin precedente claro
- Bloqueador sin resolución obvia

Para los elementos de Categoría B: presenta el problema, explica por qué no se puede resolver automáticamente, propón opciones, espera la decisión. Registra la decisión en la sección `## Decisions` del plan y crea un nuevo ADR si es arquitectónicamente significativo.

**Aplica todas las correcciones en un solo lote** una vez que todos los problemas estén clasificados. Actualiza el archivo del plan. Haz commit del plan actualizado.

---

## Persistencia de Problemas

Registra cada problema en `docs/plans/metrics/{name}.json` bajo `validation.issues`:

```json
{
  "id": "S-001",
  "layer": 1,
  "severity": "WARNING",
  "category": "test-coverage",
  "description": "No test task for the new webhook handler",
  "reporting_agent": "structural",
  "triage": "A",
  "resolution_source": "first-principles",
  "resolution": "Added test task in Layer 2 of the plan"
}
```

Estos datos alimentan `/plan-metrics` para análisis de patrones a lo largo del tiempo.

---

## Auto-Transición

Si todos los problemas se resolvieron automáticamente (solo Categoría A): inicia automáticamente `/plan-execute` sin preguntar.

Si se requirió algún input humano (Categoría B): pregunta "Todos los problemas resueltos. ¿Listo para ejecutar?" antes de proceder.

---

## Uso

```
/plan-validate
```

Toma automáticamente el plan no commiteado más reciente. O especifica:

```
/plan-validate plan-user-authentication
```

## Salida

```
Layer 1: Structural validation...
  ✓ Format complete
  ✓ Dependencies valid
  ⚠ WARNING S-001: Missing test task for webhook handler
  ✓ CLAUDE.md compliant

Layer 2: Triggering specialist agents...
  → security-reviewer (auth changes detected) [Opus]
  → db-migration-reviewer (new users table) [Opus]
  → performance-reviewer (new query in /api/users) [Sonnet]
  Monitoring... 1/3 complete... 2/3 complete... done.

  BLOCKER B-001 [security-reviewer]: JWT expiry not validated on refresh endpoint
  WARNING B-002 [db-migration-reviewer]: Migration lacks rollback strategy

Auto-fix phase:
  S-001 → auto-resolved (first principles: test coverage rule)
  B-001 → NEEDS INPUT (no existing ADR for JWT refresh strategy)
  B-002 → auto-resolved (ADR-0003: migration rollback pattern)

[User input requested for B-001]
Decision recorded. ADR-0011 created.

All 3 issues resolved. Plan updated.
→ Auto-starting /plan-execute
```

## Cuándo Usarlo

Siempre — antes de cualquier llamada a `/plan-execute`. El costo de la validación ($0.20-3.00) es insignificante comparado con el costo de descubrir problemas a mitad de la ejecución.

## Ver También

- [Pipeline Plan-Validate-Execute](../../guide/workflows/plan-pipeline.md)
- [Agente Integration Reviewer](../agents/integration-reviewer.md)
- [Agente Plan Challenger](../agents/plan-challenger.md)
