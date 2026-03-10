---
title: "Referencia de metodologías de desarrollo"
description: "Referencia rápida de 15 metodologías estructuradas de desarrollo asistido por AI, incluyendo TDD, SDD y BDD"
tags: [reference, tdd, design-patterns, workflows]
---

# Referencia de metodologías de desarrollo

> **Confianza**: Nivel 2 — Validado por múltiples reportes de producción y documentación oficial.
>
> **Última actualización**: Febrero 2026

Esta es una referencia rápida de 15 metodologías estructuradas de desarrollo que han surgido para el desarrollo asistido por AI en 2025-2026. Para flujos de trabajo prácticos y manos a la obra, ver [workflows/](./workflows/).

---

## Tabla de contenidos

1. [Árbol de decisión](#árbol-de-decisión-qué-necesitas)
2. [Las 15 metodologías](#las-15-metodologías)
3. [Referencia de herramientas SDD](#referencia-de-herramientas-sdd)
4. [Escribir specs efectivas](#escribir-specs-efectivas)
5. [Patrones de combinación](#patrones-de-combinación)
6. [Fuentes](#fuentes)

---

## Árbol de decisión: ¿Qué necesitas?

```
┌─ "Quiero código de calidad" ──────────→ workflows/tdd-with-claude.md
│
├─ "Quiero especificar antes de codear" ─→ workflows/spec-first.md
│
├─ "Necesito planificar arquitectura" ──→ workflows/plan-driven.md
│
├─ "Estoy iterando sobre algo" ─────────→ workflows/iterative-refinement.md
│
└─ "Necesito teoría de metodologías" ───→ Sigue leyendo abajo
```

---

## Las 15 metodologías

Organizadas en una pirámide de 6 niveles desde la orquestación estratégica hasta las técnicas de optimización.

### Nivel 1: Orquestación estratégica

| Nombre | Qué es | Ideal para | Afinidad con Claude |
|--------|--------|------------|---------------------|
| **BMAD** | Gobernanza multi-agente con constitución como guardrail | Empresas con 10+ equipos, proyectos de largo plazo | ⭐⭐ Nicho pero poderoso |
| **GSD** | Workflow de meta-prompting de 6 fases con contextos frescos por tarea | Desarrolladores solo, Claude Code CLI | ⭐⭐ Similar a patrones de la guía |

**BMAD (Breakthrough Method for Agile AI-Driven Development)** invierte el paradigma tradicional: la documentación se convierte en la fuente de verdad, no el código. Usa agentes especializados (Analyst, PM, Architect, Developer, QA) orquestados con gobernanza estricta. *Nota: La nomenclatura de agentes basada en roles de BMAD refleja su metodología; ver §9.17 Anti-patrones de agentes para alternativas enfocadas en alcance.*

- **Concepto clave**: Constitution.md como guardrail estratégico
- **Cuándo usar**: Proyectos empresariales complejos que necesitan gobernanza
- **Cuándo evitar**: Equipos pequeños, MVPs, prototipado rápido

**GSD (Get Shit Done)** aborda la degradación de contexto mediante un workflow sistemático de 6 fases (Initialize → Discuss → Plan → Execute → Verify → Complete) con contextos frescos de 200k tokens por tarea. Los conceptos centrales (orquestación multi-agente, gestión de contexto fresco) se superponen significativamente con patrones existentes como Ralph Loop, Gas Town y BMAD. Ver [evaluación del recurso](../docs/resource-evaluations/gsd-evaluation.md) para una comparación detallada.

> **Emergente**: [Ralph Inferno](https://github.com/sandstream/ralph-inferno) implementa workflows autónomos multi-persona (Analyst→PM→UX→Architect→Business) con ejecución basada en VM y loops E2E autocorrectivos. Experimental pero interesante para "vibe coding a escala".

---

### Disciplina fundamental: Workflow Plan-First

> **"Una vez que el plan está bien, el código está bien."**
> — Boris Cherny, creador de Claude Code

**No es solo una feature (comando `/plan`) — es una disciplina sistemática.**

> **Context Engineering**: Thoughtworks designa este enfoque más amplio "Context Engineering" en su Technology Radar (Nov 2025)[^thoughtworks2025] — el diseño sistemático de la información proporcionada a los LLMs durante la inferencia. Tres técnicas centrales: configuración de contexto (system prompts mínimos, ejemplos few-shot), gestión de contexto para tareas de horizonte largo (resumen, memorias externas, arquitecturas de sub-agentes), y recuperación dinámica de información (carga de contexto JIT). Patrones relacionados en Claude Code: AGENTS.md, MCP Context7, Plan Mode.

[^thoughtworks2025]: Thoughtworks Technology Radar Vol 33, Nov 2025. [PDF](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2025/11/tr_technology_radar_vol_33_en.pdf). Ver también: [Blog post de macro tendencias](https://www.thoughtworks.com/insights/blog/technology-strategy/macro-trends-tech-industry-november-2025).

**El modelo mental**:

La planificación no es opcional para tareas complejas. Es la diferencia entre:
- ❌ 8 iteraciones de "intentar → corregir → reintentar → corregir de nuevo"
- ✅ 1 iteración de "planificar → validar → ejecutar limpiamente"

**Cuándo planificar primero**:

| Complejidad de la tarea | ¿Planificar primero? | Por qué |
|------------------------|---------------------|---------|
| >3 archivos modificados | ✅ Sí | Las dependencias entre archivos necesitan arquitectura |
| >50 líneas cambiadas | ✅ Sí | Suficiente complejidad para errores |
| Cambios arquitectónicos | ✅ Sí | Se requiere análisis de impacto |
| Codebase desconocido | ✅ Sí | Necesita exploración antes de la acción |
| Typo/corrección obvia | ❌ No | El overhead de planificación > tiempo de la tarea |
| Cambio de una línea | ❌ No | Simplemente hazlo |

**Cómo funciona plan-first**:

1. **Fase de exploración** (Plan Mode vía `Shift+Tab`):
   - Claude lee archivos, explora la arquitectura
   - No se permiten ediciones → fuerza a pensar antes de actuar
   - Propone un enfoque con trade-offs

2. **Fase de validación** (tú revisas):
   - El plan expone suposiciones y huecos
   - Es más fácil corregir la dirección ahora vs después de 100 líneas escritas
   - El plan se convierte en contrato para la ejecución

3. **Fase de ejecución** (vuelve a Normal Mode con `Shift+Tab`):
   - Plan → código se convierte en traducción mecánica
   - Menos sorpresas, implementación más limpia
   - Más rápido en general a pesar del inicio "más lento"

**Workflow de Boris Cherny**:

> "Ejecuto muchas sesiones, empiezo en plan mode, luego cambio a ejecución una vez que el plan se ve bien. La mejora clave es la verificación — darle a Claude una forma de probar y confirmar su propia salida."

**Beneficios sobre "simplemente empezar a codear"**:

- **Menos iteraciones de corrección**: El plan detecta problemas antes de que se conviertan en código
- **Mejor arquitectura**: Forzado a pensar en estructura primero
- **Comunicación más clara**: El plan es entendimiento compartido con el equipo/Claude
- **Costo reducido**: Una iteración limpia < múltiples iteraciones desordenadas (incluso si la fase de plan cuesta tokens)

**Integración con CLAUDE.md**:

Documenta los disparadores de plan-first de tu equipo:
```markdown
## Planning Policy
- ALWAYS plan first: API changes, database migrations, new features
- OPTIONAL planning: Bug fixes <10 lines, test additions
- NEVER skip: Changes affecting >2 modules
```

**Ver también**: [Documentación de Plan Mode](./ultimate-guide.md#23-plan-mode) para el uso del comando `/plan`.

> **Patrón avanzado**: Para un enfoque iterativo basado en anotaciones para desarrollo guiado por plan, ver [Custom Markdown Plans (Boris Tane Pattern)](./workflows/plan-driven.md#advanced-custom-markdown-plans-boris-tane-pattern).

---

### Nivel 2: Especificación y arquitectura

| Nombre | Qué es | Ideal para | Afinidad con Claude |
|--------|--------|------------|---------------------|
| **SDD** | Specs antes del código | APIs, contratos | ⭐⭐⭐ Patrón central |
| **Doc-Driven** | Docs = fuente de verdad | Alineación entre equipos | ⭐⭐⭐ Nativo con CLAUDE.md |
| **Req-Driven** | Contexto de artefactos ricos (20+ artefactos) | Requerimientos complejos | ⭐⭐ Configuración pesada |
| **DDD** | Lenguaje del dominio primero | Lógica de negocio | ⭐⭐ Tiempo de diseño |

**SDD (Spec-Driven Development)** — Especificaciones ANTES del código. Una iteración bien estructurada equivale a 8 no estructuradas. CLAUDE.md ES tu archivo de specs.

**Doc-Driven Development** — Documentación viva versionada en git se convierte en la fuente única de verdad. Los cambios en las specs disparan la implementación.

**Requirements-Driven Development** — Usa CLAUDE.md como guía de implementación integral con 20+ artefactos estructurados.

**DDD (Domain-Driven Design)** — Alinea el software con el lenguaje del negocio a través de:
- Lenguaje ubicuo: Vocabulario compartido en el código
- Bounded Contexts: Fronteras de dominio aisladas
- Destilación de dominio: Dominios Core vs Support vs Generic

---

### Nivel 3: Comportamiento y aceptación

| Nombre | Qué es | Ideal para | Afinidad con Claude |
|--------|--------|------------|---------------------|
| **BDD** | Escenarios Given-When-Then | Colaboración con stakeholders | ⭐⭐⭐ Tests y specs |
| **ATDD** | Criterios de aceptación primero | Cumplimiento, regulado | ⭐⭐ Proceso pesado |
| **CDD** | Contratos de API como interfaz | Microservicios | ⭐⭐⭐ OpenAPI nativo |

**BDD (Behavior-Driven Development)** — Más que testing: un proceso de colaboración.
1. Descubrimiento: Involucrar devs y expertos de negocio
2. Formulación: Escribir ejemplos Given-When-Then
3. Automatización: Convertir a tests ejecutables (Gherkin/Cucumber)

```gherkin
Feature: Order Management
  Scenario: Cannot buy without stock
    Given product with 0 stock
    When customer attempts purchase
    Then system refuses with error message
```

**ATDD (Acceptance Test-Driven Development)** — Criterios de aceptación definidos ANTES del código, de forma colaborativa ("Three Amigos": Negocio, Dev, Test).

En el desarrollo agéntico, ATDD es particularmente efectivo porque los agentes necesitan condiciones de éxito inequívocas. El flujo se mapea limpiamente a tareas de agentes:

1. **Definir criterios de aceptación** en Gherkin (legible por humanos, ejecutable por máquinas)
2. **El agente escribe tests que fallan** basados en escenarios (no implementación)
3. **El agente implementa** hasta que los tests pasen

```gherkin
Feature: Password Reset
  Scenario: User resets via email
    Given a registered user with email "user@example.com"
    When they request a password reset
    Then they receive a reset email within 60 seconds
    And the reset link expires after 24 hours
```

Este escenario Gherkin es el contrato entre la intención y la implementación. El agente no puede malinterpretar el alcance porque "listo" se define antes de que se escriba una línea de código.

> **Aplicado a agentes**: Pasa el archivo Gherkin a Claude Code antes de implementar. "Escribe tests que fallen para este archivo de features, luego implementa hasta que pasen." El rol de escritor de escenarios (humano o agente) fuerza un alcance explícito antes de que comience la ejecución.

**CDD (Contract-Driven Development)** — Contratos de API (specs OpenAPI) como interfaz ejecutable entre equipos. Patrones: Contract as Test, Contract as Stub.

---

### Nivel 4: Entrega de features

| Nombre | Qué es | Ideal para | Afinidad con Claude |
|--------|--------|------------|---------------------|
| **FDD** | Entrega feature por feature | Equipos grandes de 10+ | ⭐⭐ Estructura |
| **Context Eng.** | Contexto como diseño de primera clase | Sesiones largas | ⭐⭐⭐ Fundamental |

**FDD (Feature-Driven Development)** — Cinco procesos:
1. Desarrollar modelo general
2. Construir lista de features
3. Planificar por feature
4. Diseñar por feature
5. Construir por feature

Iteración estricta: 2 semanas máximo por feature.

**Context Engineering** — Trata el contexto como elemento de diseño:
- Revelación progresiva: Dejar que el agente descubra incrementalmente
- Gestión de memoria: Memoria de conversación vs persistente
- Actualización dinámica: Reescribir lista de TODOs antes de responder

---

### Nivel 5: Implementación

| Nombre | Qué es | Ideal para | Afinidad con Claude |
|--------|--------|------------|---------------------|
| **TDD** | Red-Green-Refactor | Código de calidad | ⭐⭐⭐ Workflow central |
| **Eval-Driven** | Evals para salidas de LLMs | Productos AI | ⭐⭐⭐ Agentes |
| **Multi-Agent** | Orquestar sub-agentes | Tareas complejas | ⭐⭐⭐ Herramienta Task |

**TDD (Test-Driven Development)** — El ciclo clásico:
1. **Red**: Escribir test que falla
2. **Green**: Código mínimo para pasar
3. **Refactor**: Limpiar, los tests siguen verdes

Con Claude: Sé explícito. "Escribe tests que FALLEN y que no existan todavía."

> **Loops de verificación** — Un patrón formalizado para iteración autónoma (más amplio que TDD):
>
> **Principio central**: Dale a Claude un mecanismo para verificar su propia salida.
>
> ```
> Código generado → Herramienta de verificación → Loop de retroalimentación → Mejora
> ```
>
> **Por qué funciona** (Boris Cherny): *"Un agente que puede 'ver' lo que ha hecho produce mejores resultados."*
>
> **Mecanismos de verificación por dominio**:
>
> | Dominio | Herramienta de verificación | Lo que Claude "ve" |
> |---------|----------------------------|-------------------|
> | **Frontend** | Preview en navegador (live reload) | Renderizado visual, layout, interacciones |
> | **Backend** | Tests (unitarios/integración) | Estado de pass/fail, mensajes de error |
> | **Tipos** | Compilador TypeScript | Errores de tipos, incompatibilidades |
> | **Estilo** | Linters (ESLint, Prettier) | Violaciones de estilo, problemas de formato |
> | **Rendimiento** | Profilers, benchmarks | Tiempo de ejecución, uso de memoria |
> | **Accesibilidad** | axe-core, screen readers | Violaciones WCAG, problemas de navegación |
> | **Seguridad** | Analizadores estáticos (Semgrep) | Patrones de vulnerabilidad |
> | **UX** | Tests de usuario, grabaciones | Problemas de usabilidad, puntos de confusión |
>
> **TDD como ejemplo canónico**:
> 1. Claude escribe tests para la feature
> 2. Claude itera el código hasta que los tests pasen
> 3. Continúa hasta que se cumplan los criterios explícitos de completación
>
> **Guía oficial**: *"Dile a Claude que siga hasta que todos los tests pasen. Generalmente toma unas cuantas iteraciones."* — [Anthropic Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
>
> **Patrones de implementación**:
> - **Hooks**: Hook PostToolUse ejecuta verificación después de cada edición
> - **Extensión de navegador**: Claude en Chrome ve la salida renderizada
> - **Test watchers**: Jest/Vitest en modo watch proporciona retroalimentación instantánea
> - **Gates CI/CD**: GitHub Actions ejecuta suite de validación completa
> - **Verificación multi-Claude**: Un Claude codea, otro revisa
>
> **Anti-patrón**: Iteración ciega sin retroalimentación. Sin mecanismo de verificación, Claude no puede converger hacia la solución correcta — adivina.

**Eval-Driven Development** — TDD para LLMs. Prueba comportamientos de agentes vía evals:
- Basado en código: `output == golden_answer`
- Basado en LLM: Otro Claude evalúa
- Calificación humana: Referencia, lento

> **Eval Harness** — La infraestructura que ejecuta evaluaciones de principio a fin: proporcionando instrucciones y herramientas, ejecutando tareas concurrentemente, registrando pasos, calificando salidas y agregando resultados.
>
> Ver la guía completa de Anthropic: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

**Orquestación multi-agente** — De asistente único a equipo orquestado:
```
Meta-Agent (Orquestador)
├── Analyst (requerimientos)
├── Architect (diseño)
├── Developer (código)
└── Reviewer (validación)
```

### Desarrollo guiado por ADR

**Patrón**: Escribir ADRs en inglés simple → Alimentar al skill implement-adr → Ejecutar nativamente

Los Architecture Decision Records (ADRs) combinados con skills de Claude Code crean un workflow donde las decisiones arquitectónicas impulsan la implementación directamente.

**Pasos del workflow**:
1. **Documentar la decisión** en formato ADR (contexto, decisión, consecuencias)
2. **Crear skill de implementación** (genérico o especializado en `implement-adr`)
3. **Alimentar el ADR como prompt** al skill con criterios de aceptación claros
4. **Claude ejecuta** basándose en la guía arquitectónica del ADR

**Template de ejemplo de ADR**:
```
# ADR-001: Database Migration Strategy

## Context
Legacy MySQL schema needs migration to PostgreSQL for better JSON support.

## Decision
Use incremental dual-write pattern with feature flags.

## Consequences
- Positive: Zero-downtime migration
- Negative: Temporary code complexity during transition
```

**Workflow de implementación**:
```bash
# 1. Escribir ADR (en inglés simple)
vim docs/adr/001-database-migration.md

# 2. Alimentar al skill de implementación
/implement-adr docs/adr/001-database-migration.md

# 3. Claude ejecuta basándose en la guía del ADR
# → Crea scripts de migración
# → Actualiza configuración del ORM
# → Agrega feature flags
# → Implementa lógica de dual-write
```

**Beneficios**:
- ✅ **Guiado por documentación**: Arquitectura y código se mantienen sincronizados
- ✅ **Ejecución nativa**: No se necesitan frameworks externos
- ✅ **Decisiones trazables**: Trail de auditoría claro desde la decisión hasta la implementación
- ✅ **Alineación de equipo**: Los ADRs comunican la intención tanto a humanos como a AI

**Fuente**: [Gur Sannikov embedded engineering workflow](https://www.linkedin.com/posts/gursannikov_claudecode-embeddedengineering-aiagents-activity-7423851983331328001-DrFb)

---

### Nivel 6: Optimización

| Nombre | Qué es | Ideal para | Afinidad con Claude |
|--------|--------|------------|---------------------|
| **Loops iterativos** | Refinamiento autónomo | Optimización | ⭐⭐⭐ Central |
| **Contexto fresco** | Reset por tarea, estado en archivos | Sesiones autónomas largas | ⭐⭐⭐ Usuarios avanzados |
| **Prompt Engineering** | Base de técnicas | Todo | ⭐⭐⭐ Prerrequisito |

**Loops de refinamiento iterativo** — Convergencia autónoma:
1. Ejecutar prompt
2. Observar resultado
3. Si resultado ≠ "DONE" → refinar y repetir

**Prompt Engineering** — Fundamentos para TODO el uso de Claude:
- Zero-Shot Chain of Thought: "Piensa paso a paso"
- Few-Shot Learning: 2-3 ejemplos del patrón esperado
- Prompts estructurados: Tags XML para organización
- La posición importa: Para documentos largos, coloca la pregunta al final

**Patrón de contexto fresco (Ralph Loop)** — Resuelve la degradación de contexto generando instancias frescas de agente por tarea. El estado persiste en git + archivos de progreso, no en el historial del chat. Ideal para sesiones autónomas largas (migraciones, ejecuciones nocturnas). Ver [Guía principal - Patrón de contexto fresco](./ultimate-guide.md#fresh-context-pattern-ralph-loop) para la implementación.

---

## Referencia de herramientas SDD

Tres herramientas han surgido para formalizar el Spec-Driven Development:

| Herramienta | Caso de uso | Docs oficiales | Integración con Claude |
|-------------|-------------|----------------|----------------------|
| **Spec Kit** | Greenfield, gobernanza | [github.blog/spec-kit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) | `/speckit.constitution`, `/speckit.specify`, `/speckit.plan` |
| **OpenSpec** | Brownfield, cambios | [github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | `/openspec:proposal`, `/openspec:apply`, `/openspec:archive` |
| **Specmatic** | Testing de contratos API | [specmatic.io](https://specmatic.io) | Agente MCP disponible |
| **Spec-to-Code Factory** | Greenfield, enforcement con herramientas | [github.com/SylvainChabaud/spec-to-code-factory](https://github.com/SylvainChabaud/spec-to-code-factory) | Implementación de referencia multi-agentes (BREAK→MODEL→ACT→DEBRIEF) |

### Spec Kit (Greenfield)

Workflow de 5 fases:
1. Constitution: `/speckit.constitution` → guardrails
2. Specify: `/speckit.specify` → requerimientos
3. Plan: `/speckit.plan` → arquitectura
4. Tasks: `/speckit.tasks` → descomposición
5. Implement: `/speckit.implement` → código

### OpenSpec (Brownfield)

Arquitectura de dos carpetas:
```
openspec/
├── specs/      ← Verdad actual (estable)
└── changes/    ← Propuestas (temporales)
```

Workflow: Propuesta → Revisión → Aplicar → Archivar

### Specmatic (Contratos API)

- **Contract as Test**: Auto-genera miles de tests desde la spec OpenAPI
- **Contract as Stub**: Servidor mock para desarrollo en paralelo
- **Compatibilidad hacia atrás**: Detecta cambios que rompen compatibilidad

---

## Escribir specs efectivas

> Basado en el análisis de 2,500+ archivos de configuración de agentes.
> Fuente: [Addy Osmani](https://addyosmani.com/blog/good-spec/)

### Los seis componentes esenciales

| Componente | Qué incluir | Ejemplo |
|------------|-------------|---------|
| **Comandos** | Ejecutables con flags | `npm test -- --coverage` |
| **Testing** | Framework, cobertura, ubicaciones | `vitest, 80%, tests/` |
| **Estructura del proyecto** | Directorios explícitos | `src/`, `lib/`, `tests/` |
| **Estilo de código** | Un ejemplo > párrafos | Muestra una función real |
| **Workflow de Git** | Branch, commit, formato de PR | `feat/name`, conventional commits |
| **Límites** | Niveles de permisos | Ver abajo |

### Niveles de permisos

| Nivel | Símbolo | Usar para |
|-------|---------|-----------|
| Siempre hacer | ✅ | Acciones seguras, sin aprobación (lint, format) |
| Preguntar primero | ⚠️ | Cambios de alto impacto (eliminar, publicar) |
| Nunca hacer | 🚫 | Paradas en seco (commitear secrets, force push a main) |

### La maldición de las instrucciones

> ⚠️ La investigación muestra que **más instrucciones = peor adherencia** a cada una.
>
> Solución: Alimenta solo las secciones relevantes de la spec por tarea, no el documento completo.

### Specs monolíticas vs modulares

| Tamaño del proyecto | Enfoque |
|---------------------|---------|
| Pequeño (<10 archivos) | Archivo de spec único |
| Mediano (10-50 archivos) | Spec seccionada, alimentar por tarea |
| Grande (50+ archivos) | Enrutamiento por sub-agentes por dominio |

---

## Patrones de combinación

Stacks recomendados por situación:

| Situación | Stack recomendado | Notas |
|-----------|-------------------|-------|
| MVP solo | SDD + TDD | Overhead mínimo, enfoque en calidad |
| Equipo de 5-10, greenfield | Spec Kit + TDD + BDD | Gobernanza + calidad + colaboración |
| Microservicios | CDD + Specmatic | Contract-first, desarrollo en paralelo |
| SaaS existente (100+ features) | OpenSpec + BDD | Seguimiento de cambios, sin drift de specs |
| Empresa 10+ | BMAD + Spec Kit + Specmatic | Gobernanza completa + contratos |
| Producto LLM-native | Eval-Driven + Multi-Agent | Sistemas que se auto-mejoran |

---

## Tabla de referencia rápida

| Metodología | Nivel | Enfoque principal | Tamaño de equipo | Curva de aprendizaje |
|-------------|-------|-------------------|-------------------|---------------------|
| BMAD | Orquestación | Gobernanza | 10+ | Alta |
| SDD | Especificación | Contratos | Cualquiera | Media |
| Doc-Driven | Especificación | Alineación | Cualquiera | Baja |
| Req-Driven | Especificación | Contexto | 5+ | Media |
| DDD | Especificación | Dominio | 5+ | Muy alta |
| BDD | Comportamiento | Colaboración | 5+ | Media |
| ATDD | Comportamiento | Cumplimiento | 5+ | Media |
| CDD | Comportamiento | APIs | 5+ | Media |
| FDD | Entrega | Features | 10+ | Media |
| Context Eng. | Entrega | Sesiones AI | Cualquiera | Baja |
| TDD | Implementación | Calidad | Cualquiera | Baja |
| Eval-Driven | Implementación | Salidas AI | Cualquiera | Media |
| Multi-Agent | Implementación | Complejidad | Cualquiera | Media |
| Iterativo | Optimización | Refinamiento | Cualquiera | Baja |
| Prompt Eng. | Optimización | Fundamento | Cualquiera | Muy baja |

---

## Fuentes

### Documentación oficial (Nivel 1)

- Anthropic: [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- Anthropic: [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Anthropic: [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- GitHub: [Spec-Driven Development Toolkit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
- Microsoft: [Spec-Driven Development with Spec Kit](https://developer.microsoft.com/blog/spec-driven-development-spec-kit)

### Referencias de metodologías (Nivel 2)

**SDD y Spec-First**
- Addy Osmani: [How to Write Good Specs for AI Agents](https://addyosmani.com/blog/good-spec/)
- Addy Osmani: [My AI Coding Workflow in 2026](https://addyosmani.com/blog/ai-coding-workflow/) — Workflow completo: spec-first, context packing, TDD, git checkpoints
- Martin Fowler: [SDD Tools Analysis](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- InfoQ: [Spec-Driven Development](https://www.infoq.com/articles/spec-driven-development/)
- Kinde: [Beyond TDD - Why SDD is the Next Step](https://kinde.com/learn/ai-for-software-engineering/best-practice/beyond-tdd-why-spec-driven-development-is-the-next-step/)
- Tessl.io: [Spec-Driven Dev with Claude Code](https://tessl.io/blog/spec-driven-dev-with-claude-code/)

**BMAD**
- GMO Recruit: [The BMAD Method](https://recruit.group.gmo/engineer/jisedai/blog/the-bmad-method-a-framework-for-spec-oriented-ai-driven-development/)
- Benny Cheung: [BMAD - Reclaiming Control in AI Dev](https://bennycheung.github.io/bmad-reclaiming-control-in-ai-dev)
- GitHub: [BMAD-AT-CLAUDE](https://github.com/24601/BMAD-AT-CLAUDE)

**TDD con AI**
- Steve Kinney: [TDD with Claude](https://stevekinney.com/courses/ai-development/test-driven-development-with-claude)
- Nathan Fox: [Taming GenAI Agents](https://www.nathanfox.net/p/taming-genai-agents-like-claude-code)
- Alex Op: [Custom TDD Workflow Claude Code](https://alexop.dev/posts/custom-tdd-workflow-claude-code-vue/)

**BDD y DDD**
- Alex Soyes: [BDD Behavior-Driven Development](https://alexsoyes.com/bdd-behavior-driven-development/)
- Alex Soyes: [DDD Domain-Driven Design](https://alexsoyes.com/ddd-domain-driven-design/)
- Inflectra: [Behavior-Driven Development](https://www.inflectra.com/Ideas/Topic/Behavior-Driven-Development.aspx)

**Context Engineering**
- Intuition Labs: [What is Context Engineering](https://intuitionlabs.ai/articles/what-is-context-engineering)
- Manus.im: [Context Engineering for AI Agents](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)

**Eval-Driven y Multi-Agent**
- Fireworks AI: [Eval-Driven Development with Claude Code](https://fireworks.ai/blog/eval-driven-development-with-claude-code)
- Brandon Casci: [Transform into a Dev Team using Claude Code Agents](https://www.brandoncasci.com/2025/09/21/how-to-transform-yourself-into-a-dev-team-using-claude-codes-ai-agents.html)
- The Unwind AI: [Claude Code's Multi-Agent Orchestration](https://www.theunwindai.com/p/claude-code-s-hidden-multi-agent-orchestration-now-open-source)

### Documentación de herramientas (Nivel 1)

- OpenSpec: [github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)
- Spec Kit: [github.com/github/spec-kit](https://github.com/github/spec-kit)
- Specmatic: [specmatic.io](https://specmatic.io)
- Artículo de Specmatic: [Spec-Driven Development with GitHub Spec Kit and Specmatic MCP](https://specmatic.io/article/spec-driven-development-api-design-first-with-github-spec-kit-and-specmatic-mcp/)

### Referencias adicionales

- Talent500: [Claude Code TDD Guide](https://talent500.com/blog/claude-code-test-driven-development-guide/)
- Testlio: [Acceptance Test-Driven Development](https://testlio.com/blog/what-is-acceptance-test-driven-development/)
- Monday.com: [Feature-Driven Development](https://monday.com/blog/rnd/feature-driven-development-fdd/)
- Paddo.dev: [Ralph Wiggum Autonomous Loops](https://paddo.dev/blog/ralph-wiggum-autonomous-loops/)
- Walturn: [Prompt Engineering for Claude](https://www.walturn.com/insights/mastering-prompt-engineering-for-claude)
- AWS: [Prompt Engineering with Claude on Bedrock](https://aws.amazon.com/blogs/machine-learning/prompt-engineering-techniques-and-best-practices-learn-by-doing-with-anthropics-claude-3-on-amazon-bedrock/)

---

## Ver también

- [workflows/tdd-with-claude.md](./workflows/tdd-with-claude.md) — Guía práctica de TDD
- [workflows/spec-first.md](./workflows/spec-first.md) — Desarrollo spec-first
- [workflows/plan-driven.md](./workflows/plan-driven.md) — Uso del modo /plan
- [workflows/iterative-refinement.md](./workflows/iterative-refinement.md) — Loops de refinamiento
- [ultimate-guide.md#912](./ultimate-guide.md) — Sección 9.12 resumen
