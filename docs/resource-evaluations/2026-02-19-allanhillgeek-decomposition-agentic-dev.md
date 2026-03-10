# Evaluación de Recurso: Allan Hill - "The Real Secret to Agentic Development is Small PRDs and Vertical Slices"

**Fuente**: https://www.linkedin.com/pulse/real-secret-agentic-development-small-prds-vertical-slices-allan-hill-puihc/
**Publicación en LinkedIn**: https://www.linkedin.com/posts/allanhillgeek_ai-is-the-easy-part-decomposition-is-the-activity-7430210715606556672-HHa6/
**Autor**: Allan Hill (@allanhillgeek), Fractional CTO
**Tipo**: Artículo en LinkedIn Pulse (opinión + recorrido de arquitectura)
**Publicado**: ~Inicios de 2026 (fecha exacta no visible)
**Fecha de evaluación**: 2026-02-19
**Evaluador**: Claude Sonnet 4.6
**Cuestionador**: agente de propósito general (ac79d16)
**Puntuación**: **3/5** (Pertinente — integración dirigida, no archivo dedicado)

---

## Resumen

Allan Hill describe un pipeline de desarrollo agéntico en producción construido alrededor de la tesis de que la disciplina de descomposición importa más que la sofisticación de la IA:

- **Tesis central**: "AI is the easy part. Decomposition is the hard part." — El cuello de botella en el desarrollo agéntico es descomponer el trabajo en unidades digeribles por la IA antes de pasárselas a los agentes, no la optimización de prompts
- **Unidad de trabajo clave**: Vertical Slice — feature delgada, de extremo a extremo a través de todas las capas del stack para un comportamiento de usuario completo (ej. "reset de contraseña por email"); ideal para agentes porque los límites claros → PR revisable
- **Pipeline de 3 fases**: Fase 0 (agentes PM producen Small PRDs con revisión de calidad de 6 dimensiones) → Fase 1 (Orquestador descompone PRD en slices ordenados e independientes, aprobación humana por Slack requerida) → Fase 2 (por slice: escenarios Gherkin → ATDD → implementación → PR)
- **Infraestructura**: VMs Multipass (1 por ticket), dispatcher Node.js consultando la API de GitHub cada 60s, CI determinista (ESLint/Playwright/SonarQube) + CI con IA (5 agentes de revisión en paralelo vía GitHub Actions)
- **Desafíos abiertos reconocidos**: fragilidad del estado de reanudación, equilibrio entre Boy Scout Rule y alcance del PR, ajuste de falsos positivos de agentes de revisión

---

## Puntuación: 3/5 — Pertinente, integración dirigida

### Justificación

**Argumentos a favor de 3 (no 4):**
- Pipeline demasiado acoplado a un stack específico (Multipass/GCP/Jira/Slack) → ~80% debe reescribirse para uso genérico; baja reutilización
- Sin métricas de producción: sin datos de tiempo de ciclo, tasas de defectos, throughput — es storytelling arquitectónico, no caso de estudio validado
- Los conceptos centrales (vertical slices, descomposición primero) provienen de la literatura Agile (Dan North BDD 2003, David Hussman) — esto es Agile aplicado a agentes de IA, no teoría novel
- Los desafíos abiertos están sin resolver (fragilidad del estado de reanudación, ajuste de falsos positivos) — documentar prácticas inestables como referencia es riesgoso
- Claude Code no se menciona explícitamente; el autor usa "agents" de forma genérica — el mapeo a la guía es indirecto

**Argumentos contra 5 (las brechas confirmadas son reales pero no críticas):**
- La brecha de "descomposición de tareas" es legítima pero parcialmente abordable por el `spec-first.md` existente
- La checklist de revisión de PRD de 6 dimensiones es extraíble y genérica — el contenido más accionable del artículo
- ATDD está genuinamente ausente de la guía (solo TDD cubierto)

---

## Análisis de brechas vs. Claude Code Ultimate Guide

| Aspecto | Este recurso | Guía (verificado por grep) |
|---------|-------------|---------------------------|
| Vertical slice como unidad de trabajo IA | ✅ Framework central | ❌ Cero menciones |
| Small PRD con 6 dimensiones de calidad | ✅ Checklist accionable | ❌ Ausente |
| ATDD (Acceptance Test-Driven Dev) | ✅ Patrón central de Fase 2 | ❌ Solo TDD cubierto |
| Disciplina de descomposición de tareas | ✅ Tesis principal | ❌ No abordado |
| Puertas de aprobación humana en el pipeline | ✅ Aprobación por Slack en Fase 1 | ⚠️ Mencionado conceptualmente |
| Agentes de revisión IA en CI/CD | ✅ Patrón de 5 agentes paralelos | ❌ No documentado |
| Orquestador → descomposición en slices | ✅ Explícito | ⚠️ Orquestación existe, no pipeline |
| Aislamiento VM por ticket | ✅ Patrón Multipass | ❌ Ausente |
| Spec antes de código | ↔️ Relacionado, alcance diferente | ✅ `spec-first.md` (spec en CLAUDE.md) |
| Orquestación multi-agente | ↔️ Implícito | ✅ `workflows/agent-teams.md` |

---

## Recomendaciones

**Prioridad: Media — integrar 2 patrones específicos, no el pipeline completo**

### Integración 1: `guide/workflows/spec-first.md` — Agregar sección "Granularidad de tareas"

Extraer la checklist de calidad de PRD de 6 dimensiones como checklist genérica de pre-codificación:

```markdown
## PRD Quality Checklist (antes de entregar a agentes)

Antes de asignar trabajo a un agente, verifica que la definición de la tarea cubre:

1. **Claridad del problema** — ¿El enunciado del problema es inequívoco?
2. **Criterios de aceptación verificables** — ¿Se puede verificar la completación automáticamente?
3. **Límites de alcance** — ¿Qué está explícitamente FUERA de alcance?
4. **Definición de terminado observable** — ¿Cómo se ve "terminado" para un usuario final?
5. **Claridad de requisitos** — Sin términos ambiguos, sin detalles de implementación
6. **Consistencia terminológica** — Los mismos términos se usan en todo (no "usuario" y "cuenta" indistintamente)
```

**Ubicación**: Después de la sección "The Pattern" en `spec-first.md` (~línea 60)
**Esfuerzo**: Bajo (20-30 líneas)

### Integración 2: `guide/methodologies.md` — Agregar sección de ATDD

ATDD está genuinamente ausente. Agregar una sección explicando cómo ATDD extiende TDD para workflows de agentes:
- Escenarios Gherkin como el contrato entre la intención del PM y la implementación
- Escribir Gherkin primero → el agente escribe tests que fallan → implementación

**Ubicación**: Después de la sección de TDD en `guide/methodologies.md`
**Esfuerzo**: Medio (50-80 líneas)

### Lo que NO hacer

❌ NO crear `guide/workflows/agentic-pipeline.md` — el pipeline está demasiado acoplado al stack, los desafíos del autor están sin resolver, y documentaría un patrón inestable como autoritativo. Esperar una segunda fuente independiente antes de crear un archivo de workflow dedicado.

---

## Veredicto del cuestionamiento

**Conclusiones del cuestionador (ac79d16):**
- **Puntuación 3/5 confirmada** — "storytelling arquitectónico, no caso de estudio validado"
- **Contenido más accionable**: Checklist de PRD de 6 dimensiones — tratar como checklist independiente, no pipeline completo
- **Mejor ruta de integración**: Archivos existentes (`spec-first.md` + `methodologies.md`), no archivo nuevo
- **Omisión clave en la evaluación inicial**: El artículo no menciona Claude Code específicamente — el mapeo es indirecto

**Puntos planteados no presentes en el análisis inicial:**
- La puerta de aprobación humana por Slack está sub-analizada como patrón human-in-the-loop
- La dependencia del stack (Jira + GitHub + Slack + GCP) hace la reutilización directa impráctica
- El concepto de "vertical slices" es Agile (2003), no IA nativa — riesgo de documentar un concepto antiguo como insight nuevo

---

## Verificación de hechos

| Claim | Verificado | Fuente |
|-------|-----------|--------|
| Autor = Allan Hill, Fractional CTO | ✅ | Perfil de LinkedIn (extracción por navegador) |
| Artículo accesible sin autenticación | ✅ | WebFetch exitoso en URL de Pulse |
| Estructura de pipeline de 3 fases | ✅ | Extracción directa del artículo |
| 6 dimensiones de revisión de PRD (Claridad del problema, Criterios verificables, Límites de alcance, Terminado observable, Claridad de requisitos, Consistencia terminológica) | ✅ | Extracción directa del artículo |
| Enfoque ATDD (Gherkin → tests que fallan → implementación) | ✅ | Extracción directa del artículo |
| 5 agentes de revisión IA paralelos en CI | ✅ | Extracción directa del artículo |
| VMs Multipass + dispatcher Node.js | ✅ | Extracción directa del artículo |
| Desafíos abiertos: fragilidad del estado de reanudación | ✅ | El autor los lista explícitamente |
| "Vertical slices" de la literatura Agile (Dan North 2003) | ✅ | Contexto de Perplexity — patrón establecido |
| Claude Code mencionado específicamente | ❌ | El artículo usa "agents" genérico — Claude Code NO mencionado |
| Métricas de producción (tiempo de ciclo, tasas de defectos) | ❌ | No presentes en el artículo |

**Sin alucinaciones.** Puntuación ajustada de un "3/5 de nivel inspiración" inicial a un "3/5 de integración dirigida" confirmado basado en el contenido completo.

---

## Decisión final

- **Puntuación**: **3/5** — Pertinente, integración dirigida
- **Acción**: Integrar 2 elementos específicos en archivos existentes (checklist de PRD + ATDD)
- **NO crear**: Nuevo archivo `agentic-pipeline.md`
- **Confianza**: Alta (artículo completo leído, cuestionamiento realizado, hechos verificados)
- **Disparador para re-evaluación**: Segunda fuente independiente documentando patrón de vertical slices para Claude Code específicamente → justificaría 4/5 + archivo de workflow dedicado

**Evaluaciones relacionadas:**
- `addy-osmani-good-spec.md` (4/5) — territorio superpuesto (calidad de specs, estructura de PRD)
- `spec-first.md` en la guía — objetivo principal de integración
- `guide/methodologies.md` — objetivo secundario de integración (ATDD)
