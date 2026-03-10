---
title: "Pipeline Plan-Validate-Execute"
description: "Flujo de trabajo de producción de 3 comandos con equipos de agentes dinámicos, bucle de aprendizaje ADR y ejecución automatizada desde PRD hasta PR fusionado"
tags: [workflow, agents, architecture, advanced]
---

# Pipeline Plan-Validate-Execute

> **Confianza**: Tier 2 — Probado en batalla por equipos de producción enviando productos AI-first a escala. Extiende el modo nativo `/plan` con orquestación estructurada de agentes y memoria institucional.

Un flujo de trabajo de desarrollo completo en 3 comandos: planifica con un equipo de investigación dinámico, valida con revisores especialistas independientes, ejecuta con agentes en paralelo. Cada ejecución mejora la siguiente a través de un bucle de aprendizaje ADR que reduce progresivamente las interrupciones humanas.

**Tiempo de lectura**: ~25 min
**Prerrequisitos**: Sub-agentes, Task tool, worktrees, conceptos básicos de ADR
**Relacionado**: [Desarrollo Guiado por Plan](./plan-driven.md), [Equipos de Agentes](./agent-teams.md), [Spec-First](./spec-first.md)

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [Filosofía](#filosofía)
3. [Los Tres Comandos](#los-tres-comandos)
4. [Pool Dinámico de Agentes](#pool-dinámico-de-agentes)
5. [Bucle de Aprendizaje ADR](#bucle-de-aprendizaje-adr)
6. [Disciplina de CLAUDE.md](#disciplina-de-claudemd)
7. [Gestión de Contexto](#gestión-de-contexto)
8. [Cuándo Usar](#cuándo-usar)
9. [Perfil de Costos](#perfil-de-costos)
10. [Ver También](#ver-también)

---

## TL;DR

```
/plan-start    → Planificación en 5 fases: análisis de PRD + equipo de investigación dinámico + ADRs
/plan-validate → Revisión en 2 capas: verificaciones estructurales + agentes especialistas por disparadores
/plan-execute  → worktree + TDD + ejecución paralela + PR + merge + limpieza
```

**Qué hace diferente a esto del modo `/plan`**:
- La investigación la hacen agentes especializados en paralelo, no un agente secuencialmente
- La validación es independiente de la planificación (sin sesgo de confirmación)
- Cada decisión significativa genera un ADR que auto-resuelve decisiones futuras
- La ejecución genera agentes por tarea en un git worktree, hace commit por tarea, maneja todo hasta el PR fusionado

**Ejecuta `/clear` entre cada comando** para reiniciar el contexto y evitar sobrecarga de compactación.

---

## Filosofía

### AI-First No Prescriptivo

Dile a Claude **qué** lograr, nunca **cómo** implementarlo. En el momento en que prescribes detalles de implementación, estás usando tu conocimiento como techo en lugar del de Claude como piso.

Un buen prompt de apertura para un nuevo proyecto:
```
¿Cómo debería usarte de la forma más efectiva para construir esta plataforma?
```

Deja que Claude proponga la arquitectura. Tu trabajo es validar decisiones, no dictarlas.

### Sin Parches, Sin Soluciones Temporales

Regla estricta para cada agente en el pipeline:

> Construimos software de vanguardia. Siempre elige la arquitectura de mejor clase, el patrón más robusto y el enfoque estándar de la industria.

El tiempo y esfuerzo de construcción son irrelevantes para las decisiones arquitectónicas. Nunca consideres la complejidad de implementación en las evaluaciones de opciones. La solución correcta es siempre la mejor solución.

**Checklist de cumplimiento** (aplica antes de implementar):
- [ ] ¿Estoy usando un flag de retrocompatibilidad, shim o modo legado?
- [ ] ¿Un proyecto nuevo siguiendo la documentación oficial actual lo haría así?
- [ ] ¿Estoy portando patrones viejos en lugar de aprender los nuevos?
- [ ] ¿Estoy parcheando un componente cuando la corrección pertenece al nivel del sistema?

Si alguna respuesta es sí: detente, corrige al nivel correcto.

### ¿Por Qué Validación Independiente?

Los validadores que no escribieron el plan no están anclados a sus supuestos. La investigación muestra que la revisión multi-agente con encuadre adversarial detecta significativamente más problemas que la auto-revisión. El plan promedio produce ~18 problemas cuando es desafiado por un equipo independiente — ~95% se auto-resuelven a partir de ADRs existentes y primeros principios.

---

## Los Tres Comandos

### `/plan-start` — Planificación en 5 Fases

**Fase 1: Análisis de PRD y Diseño** *(interactivo, sin agentes)*

Lee el PRD y detecta problemas en 3 categorías antes de cualquier trabajo con agentes:
- Requisitos faltantes (criterios de aceptación poco claros, casos límite no especificados)
- Requisitos ambiguos (múltiples interpretaciones válidas)
- Preocupaciones de cumplimiento (seguridad, privacidad de datos, contratos de API)

Presenta opciones con pros/contras, registra decisiones. Omite para trabajo que no es PRD (refactors, infraestructura, corrección de bugs).

Si hay cambios de UI en el alcance, extiende al análisis de diseño: inventario de pantallas, catálogo de estados (vacío/cargando/poblado/error), especificaciones de interacción, patrones de animación, accesibilidad (ARIA), actualizaciones de design tokens.

**Fase 2: Análisis Técnico** *(1-2 agentes Explore + interactivo)*

Verifica ADRs existentes y PATTERNS.md primero. Si 3+ ADRs confirmados coinciden con la decisión → auto-resolver sin preguntar. De lo contrario:
- Genera agentes Explore para investigación dirigida del codebase
- Presenta decisiones de arquitectura con opciones y recomendaciones
- Crea documentos ADR para decisiones significativas (ver [Bucle de Aprendizaje ADR](#bucle-de-aprendizaje-adr))
- Actualiza PATTERNS.md

**Fase 3: Evaluación de Alcance** *(automática + aprobación del usuario)*

Aplica reglas de disparadores contra el pool de agentes (ver [Pool Dinámico de Agentes](#pool-dinámico-de-agentes)). Presenta el equipo propuesto con justificación para cada agente. El usuario puede agregar o eliminar agentes antes de que comience la investigación.

| Tier | Cantidad de Agentes | Etiqueta |
|------|---------------------|----------|
| 0 | 0 | Solo (investigación inline) |
| 1 | 1-3 | Enfocado |
| 2 | 4-6 | Estándar |
| 3 | 7-9 | Completo |
| 4 | 10+ | Espectro Completo |

**Fase 4: Investigación y Creación del Plan** *(equipo dinámico)*

- Tier 0: investigación inline, sin agentes
- Tier 1+: genera agentes aprobados en paralelo (background), el líder monitorea vía bucle TaskOutput
- `planning-coordinator` (Opus) sintetiza todos los reportes en el plan final
- Hace commit del archivo de plan, ADRs y artefactos de creación

Salida: `docs/plans/plan-{name}.md` + `docs/adr/ADR-XXXX.md` + `docs/plans/metrics/{name}.json`

**Auto-transición**: sin ambigüedad no resuelta → auto-inicia `/plan-validate`

---

### `/plan-validate` — Validación en 2 Capas

**Capa 1: Estructural** *(inline, instantánea)*

Verificaciones mecánicas que no necesitan agentes:
- Formato y completitud del plan (todas las secciones requeridas presentes)
- Orden de tareas y cadena de dependencias (sin dependencias circulares)
- Verificación de existencia de archivos (los archivos listados para modificación realmente existen)
- Consistencia de ADR (el plan se alinea con sus ADRs)
- Cumplimiento de reglas de CLAUDE.md

**Capa 2: Revisión de Especialistas** *(basada en disparadores, 0-8 agentes)*

| Agente | Disparador | Modelo |
|--------|-----------|--------|
| `security-reviewer` | Auth, pagos, PII, RBAC, nuevas APIs | Opus |
| `db-migration-reviewer` | Nuevas tablas, columnas, índices, migraciones | Opus |
| `performance-reviewer` | Nuevos resolvers, queries, rutas, nuevas dependencias | Sonnet |
| `design-system-reviewer` | Nuevos componentes de UI, estilos visuales | Sonnet |
| `ux-reviewer` | Nuevas páginas, formularios, interacciones | Sonnet |
| `cross-platform-reviewer` | Web + mobile, o paquetes compartidos | Sonnet |
| `native-app-reviewer` | Pantallas mobile, paquetes de UI nativa | Sonnet |
| `integration-reviewer` | Nuevos servicios, librerías, configuración OTEL | Opus |

No se seleccionan agentes automáticamente para planes triviales. Una funcionalidad de pagos podría disparar 4+.

**Fase de Auto-Corrección**

Cada problema debe ser resuelto — no se permite omitir. Triaje:
1. Problemas que coinciden con decisiones ADR existentes → auto-resolver
2. Problemas que coinciden con entradas confirmadas de PATTERNS.md → auto-resolver
3. Problemas resolvibles desde primeros principios → auto-resolver
4. Residuales → decisión humana → nueva regla → auto-resuelto la próxima vez

**Auto-transición**: todos los problemas resueltos → auto-inicia `/plan-execute`

---

### `/plan-execute` — Ejecución hasta PR Fusionado

Un solo comando maneja todo:

1. **Creación de worktree** — rama aislada desde la rama actual
2. **Scaffolding TDD** — escribe tests que fallen primero para tareas marcadas con TDD
3. **Ejecución paralela por niveles** — detecta tareas independientes, genera agentes por tarea, commit por tarea
4. **Detección de drift** — señala si la implementación diverge del plan
5. **Puerta de calidad** — tests en paralelo + smoke test de integración (prueba GraphQL, escaneo de logs de contenedores, comandos de smoke definidos en el plan)
6. **Actualización de docs pre-PR** — reconciliación de PRD + archivado del plan (en el worktree)
7. **Creación y merge del PR** — squash merge, mensaje de commit limpio
8. **Métricas post-merge** — datos de ejecución commiteados al archivo de métricas
9. **Limpieza del worktree** — elimina rama y worktree

Si la puerta de calidad falla: hasta 3 intentos de auto-corrección por agentes de debug dedicados. Si sigue fallando → notifica al humano.

---

## Pool Dinámico de Agentes

Los agentes **no** están hardcodeados en CLAUDE.md. Se definen al momento de la invocación — descripción, criterios de disparo y selección de modelo están embebidos en la fase del plan donde se generan. Esto mantiene CLAUDE.md ligero mientras da a cada agente contexto completo para su rol.

### Pool de Investigación (`/plan-start`)

| Agente | Disparador | Modelo |
|--------|-----------|--------|
| `code-explorer` | Siempre | Sonnet |
| `arch-researcher` | Cambios multi-capa (2+ capas) | Sonnet |
| `database-analyst` | Cualquier cambio de esquema de BD | Sonnet |
| `security-analyst` | Auth, pagos, PII, RBAC | Opus |
| `test-analyzer` | Funcionalidad no trivial | Sonnet |
| `cross-platform-specialist` | Paridad mobile necesaria | Sonnet |
| `native-app-specialist` | Las tareas tocan mobile/UI | Sonnet |
| `design-system-researcher` | Cambios de UI en el alcance | Sonnet |
| `dependency-researcher` | Se están agregando nuevos paquetes | Sonnet |
| `devops-specialist` | Docker, variables de entorno, CI/CD | Sonnet |
| `integration-researcher` | Nuevos servicios, librerías, OTEL | Opus |
| `planning-coordinator` | Siempre (cuando hay 2+ agentes) | Opus |

**Decisiones clave de diseño**:
- Opus solo para roles de alto riesgo (seguridad, integración, coordinación)
- Sonnet para investigación estándar (buena calidad, menor costo)
- `planning-coordinator` solo se genera cuando hay 2+ agentes seleccionados — sintetiza, no investiga

### Pool de Validación (`/plan-validate`)

Ver la tabla de Capa 2 arriba. Estos son agentes diferentes del pool de investigación — los validadores no están sesgados por el proceso de creación.

---

## Bucle de Aprendizaje ADR

Cada decisión arquitectónica significativa genera un ADR. Con el tiempo, los ADRs se acumulan como memoria institucional que reduce las interrupciones humanas.

### Qué Dispara un ADR

**Siempre crea un ADR para:**
- Elección entre múltiples patrones de interacción válidos (overlay vs página, drawer vs modal)
- Nuevos patrones de animación o transición que no están en las convenciones existentes
- Decisiones de divergencia de plataforma (comportamiento web vs mobile)
- Estrategia de estado de carga que introduce un nuevo patrón
- Estrategia de auth, enfoque de esquema de BD, decisiones de límites de servicio
- Nuevas selecciones de dependencias con implicaciones arquitectónicas

**NO crees un ADR para:**
- Decisiones dictadas por una fuente aprobada o convención existente
- Elecciones menores de layout dentro de patrones establecidos
- Entradas obvias de catálogo de estados (estados estándar vacío/cargando/error)

### Niveles de Madurez

```
1 ADR  → Observando   — rastreado, aún no prescriptivo
2 ADRs → Emergente    — presentado como default recomendado con contexto de precedentes
3+ ADRs → Confirmado  — auto-resuelto durante la planificación (no necesita input humano)
          → Candidato para promoción a CLAUDE.md como regla estricta
```

### El Bucle

```
/plan-start Fase 2     →  ADR creado
                               ↓
                        PATTERNS.md actualizado
                               ↓
/adr-review (periódico) →  Detectar patrones entre ADRs
                               ↓
                        Proponer promociones a CLAUDE.md
                               ↓
Futuro /plan-start      ←  Reglas confirmadas auto-resuelven decisiones
```

Ejecuta `/adr-review` cada 10-15 planes para analizar patrones en lote y proponer adiciones a CLAUDE.md.

**El efecto compuesto**: un proyecto con 20 planes auto-resuelve ~80% de las decisiones de arquitectura. El input humano se enfoca solo en decisiones genuinamente novedosas.

---

## Disciplina de CLAUDE.md

### Límite Estricto: 120 Líneas

Cada línea en CLAUDE.md cuesta contexto en cada solicitud. Un CLAUDE.md de 300 líneas es sobrecarga que se ejecuta antes de cada prompt. Establece y aplica un límite estricto.

**Qué merece una línea en CLAUDE.md:**
- Primeros principios (reglas estrictas que anulan preferencias del agente)
- Patrones ADR confirmados (3+ ocurrencias)
- Convenciones específicas del proyecto que los agentes no pueden inferir del codebase
- Punteros a sub-archivos

**Qué NO debería estar en CLAUDE.md:**
- Contenido completo de sistemas de diseño, configs de entorno, docs de arquitectura
- Reglas que aplican a <10% de las tareas
- Explicaciones y justificaciones (escribe esas en ADRs)

### Estrategia de Punteros

En lugar de cargar todo el contexto en CLAUDE.md, usa punteros:

```markdown
## Archivos de Contexto (cargar solo cuando sea relevante)
- @docs/DESIGN_SYSTEM.md    — cuando hay cambios de UI en el alcance
- @docs/ARCHITECTURE.md     — cuando se tocan límites de servicios
- @docs/ENV_CONFIG.md       — cuando se modifican Docker o variables de entorno
- @docs/ADR_PATTERNS.md     — durante fases de planificación
```

Los agentes cargan solo lo que su tarea requiere. Una tarea de backend nunca carga el sistema de diseño. El contexto se mantiene limpio.

### Poda Regular

Revisa CLAUDE.md cada 10-15 planes junto con `/adr-review`. Promueve patrones confirmados, elimina reglas que se han vuelto obvias a través de las convenciones del codebase, poda cualquier cosa que no haya sido referenciada.

---

## Gestión de Contexto

### `/clear` Entre Pasos

Ejecuta `/clear` entre `/plan-start`, `/plan-validate` y `/plan-execute`. Cada comando es auto-contenido — el archivo de plan en disco es el artefacto de transferencia, no el contexto en memoria.

Sin `/clear`: el contexto se acumula a través de todas las fases, la compactación se dispara antes, los agentes heredan contexto irrelevante de fases anteriores, y los costos de tokens aumentan significativamente.

### Por Qué Funciona

Cada comando lee sus inputs desde disco (archivos de plan, ADRs, codebase). No hay estado que necesite vivir en la ventana de contexto entre pasos. La disciplina de limpiar entre pasos es lo que permite al pipeline escalar a proyectos grandes sin alcanzar límites de contexto a mitad de la ejecución.

---

## Cuándo Usar

### ✅ Usa Este Pipeline Cuando

- La funcionalidad requiere múltiples archivos y capas (API + BD + UI)
- Cambios sensibles a la seguridad (auth, pagos, PII)
- Migraciones complejas de BD
- Nuevas integraciones de servicios externos
- Cualquier cosa donde un error de planificación sería costoso de deshacer
- Proyectos de equipo donde importa el historial de decisiones

### ❌ No Lo Uses Cuando

- Corrección de typo, refactor trivial (usa el modo estándar `/plan`)
- Prototipado exploratorio donde los requisitos son desconocidos
- Hotfix bajo presión de tiempo (usa planificación de doble instancia en su lugar)
- Cambios que tocan ≤2 archivos sin decisiones arquitectónicas

### ⚡ Atajo Tier 0

Para cambios pequeños pero no triviales, aún ejecuta el pipeline pero el sistema detectará alcance Tier 0 y omitirá la generación de agentes — la investigación ocurre inline, la validación es solo Capa 1, la ejecución es de un solo agente. Mismos comandos, menor sobrecarga.

---

## Perfil de Costos

| Fase | Factor de Costo | Rango Aproximado |
|------|-----------------|------------------|
| `/plan-start` Tier 0 | Solo investigación inline | $0.10-0.30 |
| `/plan-start` Tier 1-2 | 2-6 agentes Sonnet | $0.50-2.00 |
| `/plan-start` Tier 3 | 7+ agentes + coordinador Opus | $2.00-8.00 |
| `/plan-validate` | 0-8 agentes | $0.20-3.00 |
| `/plan-execute` | Agentes por tarea + puerta de calidad | $0.50-5.00 |
| **Funcionalidad típica (Tier 2)** | Pipeline completo | **$2-10** |

El costo se reduce a medida que crece la cobertura de ADR: menos agentes necesarios, menos problemas de validación, ejecución más rápida.

Usa `/plan-metrics` periódicamente para revisar tendencias históricas de costos y calibrar estimaciones.

---

## Ver También

- [Desarrollo Guiado por Plan](./plan-driven.md) — modo nativo `/plan`, alternativa más ligera
- [Planificación de Doble Instancia](./dual-instance-planning.md) — patrón más simple de 2 instancias
- [Equipos de Agentes](./agent-teams.md) — coordinación paralela nativa (experimental)
- [Gestión de Tareas](./task-management.md) — Tasks API para coordinación entre sesiones
- [Desarrollo Spec-First](./spec-first.md) — CLAUDE.md como contrato de especificación
- [Agente Escritor de ADR](../../examples/agents/adr-writer.md) — generación independiente de ADR
- [Agente Desafiador de Plan](../../examples/agents/plan-challenger.md) — revisión adversarial de planes
