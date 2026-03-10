---
name: plan-start
description: "Comando de planificación en 5 fases: análisis de PRD, revisión de diseño, decisiones técnicas, equipo dinámico de investigación, métricas. Produce un plan de implementación completo + ADRs antes de escribir cualquier código."
---

# Plan Start — Planificación en 5 Fases

Analiza la solicitud y produce un plan de implementación completo a través de fases estructuradas. No se escribe código. Cada decisión significativa queda registrada. Ejecuta `/clear` después de este comando antes de ejecutar `/plan-validate`.

---

## Fase 1: Análisis de PRD y Diseño

### Paso 1.1 — Análisis de PRD

*Omitir si no existe PRD (refactorización, cambio de infraestructura, corrección de bug).*

Lee todos los archivos PRD y `docs/INFORMATION_ARCHITECTURE.md` si existe. Escanea el codebase para entender el estado actual de la implementación.

Presenta los hallazgos en 3 categorías:

**Requisitos faltantes** — criterios de aceptación ausentes o incompletos
**Requisitos ambiguos** — elementos con múltiples interpretaciones válidas
**Preocupaciones de cumplimiento** — implicaciones de seguridad, privacidad de datos, contratos de API

Para cada hallazgo: presenta opciones con pros/contras concretos. Discute con el usuario. Registra cada decisión en el archivo del plan bajo una sección `## Decisions` antes de continuar. No avances más allá de ambigüedades sin resolver.

### Paso 1.2 — Análisis de Diseño

*Omitir si no hay cambios de UI en el alcance.*

Lee: `DESIGN_SYSTEM.md`, ADRs de UX existentes, reglas de UX en CLAUDE.md.

Produce especificaciones para:
- **Inventario de pantallas**: pantallas nuevas/modificadas, ubicación de rutas, auditoría de reutilización de componentes
- **Catálogo de estados**: vacío, cargando, poblado, error y estados parciales para cada elemento interactivo
- **Especificaciones de interacción**: flujos de usuario (camino feliz + alternativas), comportamiento de foco/teclado
- **Especificaciones de animación**: mapear cada interacción a keyframes existentes o especificar nuevos, incluir fallbacks para `prefers-reduced-motion`
- **Comportamiento responsivo**: breakpoints, decisiones de divergencia web/móvil
- **Accesibilidad**: selección de patrones WAI-ARIA, live regions, visibilidad de errores

Crea ADRs de Diseño para decisiones significativas de UX (elección de patrón de interacción, nueva convención de animación, divergencia de plataforma). Registra las decisiones menores de layout directamente en el archivo del plan.

---

## Fase 2: Análisis Técnico

Genera 1-2 agentes de exploración para investigación dirigida del codebase. Ejecútalos en segundo plano mediante la herramienta Task.

Mientras los agentes se ejecutan, verifica:
- ADRs existentes en `docs/adr/` — si 3+ ADRs confirman una decisión → resolución automática sin preguntar
- PATTERNS.md — aplica patrones confirmados directamente

Cuando los agentes regresen: presenta decisiones de arquitectura con 2-3 opciones cada una, pros/contras concretos y una recomendación. Solicita la opinión del usuario sobre cada decisión sin resolver.

Para cada decisión significativa:
1. Crea `docs/adr/ADR-XXXX.md` usando el formato estándar de Nygard (Context / Decision / Status / Consequences)
2. Actualiza `docs/adr/PATTERNS.md` con la nueva observación

---

## Fase 3: Evaluación del Alcance

Aplica reglas de activación para determinar qué agentes de investigación son necesarios. Presenta el equipo propuesto con justificación para cada inclusión.

**Pool de agentes de investigación:**

| Agente | Disparador | Modelo |
|--------|-----------|--------|
| `code-explorer` | Siempre | Sonnet |
| `arch-researcher` | Los cambios tocan 2+ capas arquitectónicas | Sonnet |
| `database-analyst` | Cualquier cambio de esquema de BD | Sonnet |
| `security-analyst` | Auth, pagos, PII, RBAC, rate limiting | Opus |
| `test-analyzer` | Funcionalidad no trivial (no solo corrección de bug) | Sonnet |
| `cross-platform-specialist` | Se requiere paridad web + móvil | Sonnet |
| `native-app-specialist` | Las tareas tocan paquete de UI móvil/nativo | Sonnet |
| `design-system-researcher` | Cambios de UI en el alcance | Sonnet |
| `dependency-researcher` | Se están agregando nuevos paquetes | Sonnet |
| `devops-specialist` | Cambios en Docker, variables de entorno, CI/CD | Sonnet |
| `integration-researcher` | Nuevos servicios, bibliotecas, configuración de OTEL | Opus |
| `planning-coordinator` | Siempre, cuando se seleccionan 2+ agentes | Opus |

**Etiquetas de nivel** (descriptivas, no prescriptivas):
- Tier 0 (0 agentes): Solo — investigación inline, sin generación de agentes
- Tier 1 (1-3 agentes): Enfocado
- Tier 2 (4-6 agentes): Estándar
- Tier 3 (7-9 agentes): Integral
- Tier 4 (10+ agentes): Espectro Completo

Dile al usuario: "Recomiendo un equipo **[Tier N - Etiqueta]**: [lista de agentes con una línea de justificación cada uno]. ¿Quieres agregar o quitar algún agente?"

Espera aprobación antes de la Fase 4.

---

## Fase 4: Investigación y Creación del Plan

**Tier 0**: Realiza investigación inline. Escribe el plan directamente sin generar agentes.

**Tier 1+**: Genera los agentes aprobados en paralelo usando la herramienta Task (run_in_background: true). Para cada agente, proporciona:
- Su alcance específico de investigación
- Los archivos/áreas relevantes a investigar
- Las preguntas que necesita responder

Monitorea los agentes mediante un bucle de polling con TaskOutput. Reporta progreso: "3/6 agentes completados..."

Cuando todos los agentes regresen: si se generó el `planning-coordinator`, envíale todos los reportes de agentes y haz que sintetice el plan final. De lo contrario, sintetiza directamente.

**Estructura del archivo de plan** (`docs/plans/plan-{name}.md`):

```markdown
# Plan: {feature-name}
Created: {date} | Branch: {branch-name} | Tier: {N}

## Summary
Un párrafo: qué implementa esto y por qué.

## Decisions
Decisiones registradas durante la Fase 1 (análisis de PRD).

## Architecture
ADRs creados, patrones aplicados, decisiones arquitectónicas tomadas.

## Tasks
Lista ordenada de tareas con capas (1 = base, 2 = depende de 1, etc.)

### Layer 1
- [ ] Task A — descripción, archivos afectados, criterios de aceptación
- [ ] Task B — descripción, archivos afectados, criterios de aceptación

### Layer 2
- [ ] Task C — depende de A — descripción, archivos afectados, criterios de aceptación

## Test Plan
Cómo se verificará cada tarea. Tareas TDD marcadas explícitamente.

## Integration Verification
Comandos de smoke test a ejecutar post-ejecución (si hay backend/servicios en el alcance).

## Out of Scope
Lo que este plan explícitamente no aborda.
```

Commit: archivo de plan + archivos ADR + manifiestos de reportes de agentes.

---

## Fase 5: Finalizar Métricas

Registra timestamps, duración de fases, cantidad de agentes y estimaciones de costo en `docs/plans/metrics/{name}.json`. Haz commit.

---

## Auto-Transición

Si la Fase 1 no produjo ambigüedades sin resolver y la Fase 2 no produjo decisiones sin resolver: inicia automáticamente `/plan-validate` sin preguntar.

Si hubo alguna discusión humana: pregunta "¿Listo para validar este plan?" antes de proceder.

---

## Uso

```
/plan-start
```

Proporciona la descripción de la funcionalidad o señala un archivo PRD cuando se te solicite. El comando maneja el resto de forma interactiva.

## Cuándo Usarlo

Úsalo para cualquier funcionalidad no trivial: cualquier cosa que toque más de 2 archivos, involucre decisiones de arquitectura, o donde un error de planificación sería costoso de deshacer.

Para cambios simples (errores tipográficos, refactorizaciones triviales): usa el modo `/plan` en su lugar.

## Ver También

- [Pipeline Plan-Validate-Execute](../../guide/workflows/plan-pipeline.md)
- [Agente Planning Coordinator](../agents/planning-coordinator.md)
- [Agente ADR Writer](../agents/adr-writer.md)
