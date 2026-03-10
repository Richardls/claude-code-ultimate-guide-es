# Evaluación de recurso: Spec-to-Code Factory

**Recurso**: https://github.com/SylvainChabaud/spec-to-code-factory
**LinkedIn**: https://www.linkedin.com/posts/sylvain-chabaud-831415aa_ia-claudecode-ai-activity-7430257228928163840-jOxD
**Autor**: Sylvain Chabaud (Ingeniero y formador — WEB, Sistema embebido)
**Publicado**: 2026-01 (repo de ~4 semanas al momento de la evaluación)
**Fecha de evaluación**: 2026-02-19
**Evaluador**: Equipo Claude Code Ultimate Guide
**Puntuación**: **3/5** (Pertinente — Mención dirigida)

---

## Resumen

Pipeline multi-agentes open-source construido completamente sobre Claude Code, que transforma un `requirements.md` en proyecto entregable mediante 4 fases secuenciales y 6 gates de validación instrumentadas.

**Puntos clave:**
- Metodología **BREAK → MODEL → ACT → DEBRIEF** con 6 gates (Gate 0-5)
- Dos invariantes absolutos verificados automáticamente: "No Spec, No Code" y "No Task, No Commit"
- Cadena de trazabilidad completa: `COMMIT → TASK → US → EPIC → BRIEF`
- Presupuesto de tokens transparente por fase: ~900K total (BREAK 70K, MODEL 100K, PLAN 120K, BUILD 500K+, DEBRIEF 80K)
- Repo clonable: implementación de referencia concreta (no solo documentación)

**Limitaciones notables:**
- Joven (22 commits, 8 stars) — no validado aún en producción a gran escala
- Solo JavaScript (Clean Architecture React)
- Overhead masivo (~900K tokens/proyecto) — adaptado a proyectos greenfield importantes

---

## Desglose de puntuación

### 1. Relevance to Claude Code (5/5)

✅ **Construido completamente sobre Claude Code**: Skills que orquestan las fases, hooks que validan los invariantes, agentes especializados por rol
✅ **Patrones directos**: Usa skills + hooks + agents exactamente como la guía los documenta
✅ **Implementación de referencia**: Repo clonable que ilustra los conceptos de la guía en situación real

### 2. Technical Accuracy (4/5)

✅ **Fases verificadas**: BREAK→MODEL→ACT→DEBRIEF confirmadas en el README
✅ **Gates verificados**: Gate 0-5 vía scripts Node.js (requirements, structure, secrets/PII, planning, code quality, release)
✅ **Invariantes reales**: Enforcement vía tools/validate-commit-msg.js — no son solo sugerencias
⚠️ **Madurez limitada**: 4 semanas, arquitectura todavía en evolución

### 3. Novelty/Uniqueness (3/5)

✅ **Enforcement instrumentado**: Scripts Node.js que *bloquean* si los gates no se pasan — patrón no documentado en la guía
✅ **Presupuesto de tokens por fase**: Estimación concreta ~900K con desglose — único en el ecosistema
✅ **Cadena de trazabilidad**: TASK→US→EPIC→BRIEF no cubierta explícitamente en la guía
⚠️ **Redundancia ~80%**: spec-first.md (830 líneas), methodologies.md (Spec Kit/OpenSpec), agent-teams.md ya cubren lo esencial

### 4. Practicality (3/5)

✅ **Llave en mano**: Repo clonable, estructura lista
⚠️ **Costo elevado**: ~900K tokens × $0.003 = ~$2.70/proyecto + mantenimiento de hooks
⚠️ **Solo JavaScript**: Clean Architecture React — no polivalente
⚠️ **Complejidad de setup**: Git hooks + scripts Node.js a configurar

### 5. Source Credibility (3/5)

✅ **Presentado en público**: Talk en el IA CAFE CLUB (Paris), validado por la comunidad
⚠️ **Adopción limitada**: 8 stars, 2 forks, 2 contribuidores (autor + Claude)
⚠️ **Sin versionamiento aún**: 0 releases oficiales

---

## Análisis comparativo

| Aspecto | Spec-to-Code Factory | Nuestra guía |
|---------|---------------------|-------------|
| **Workflow spec-first** | ✅ Fase BREAK | ✅ spec-first.md (830 líneas) |
| **SDD greenfield** | ✅ Implementación completa | ✅ Spec Kit (methodologies.md:366) |
| **Orquestación multi-agentes** | ✅ 6 agentes especializados | ✅ agent-teams.md |
| **Enforcement vía hooks** | ✅ Scripts Node.js bloqueantes | ⚠️ Solo patrones |
| **Cadena de trazabilidad** | ✅ TASK→US→EPIC→BRIEF | ❌ Faltante |
| **Presupuesto de tokens por fase** | ✅ Desglose transparente | ❌ Faltante |
| **Implementación de referencia** | ✅ Repo clonable | ❌ Solo templates |
| **Soporte brownfield** | ✅ Modo V2+ | ✅ OpenSpec (methodologies.md:375) |

---

## Challenge (agente technical-writer)

**Veredicto del challenge**: Puntuación inicial 4/5 → rebajada a 3/5 justificado

**Principales argumentos del challenge:**
- Redundancia al ~80% con la guía existente subestimada inicialmente
- "900K tokens" es un overhead no despreciable, no un argumento de venta
- Repo demasiado joven (4 semanas) para una recomendación fuerte
- Enforcement vía Git hooks side-car = gobernanza externa, no nativa de Claude Code

**Riesgos de no integración**: Bajos. El recurso es útil para devs que buscan una implementación llave en mano, pero la guía cubre los conceptos fundamentales.

---

## Fact-Check

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| BREAK → MODEL → ACT → DEBRIEF (4 fases) | ✅ | GitHub README (WebFetch) |
| 6 gates de validación (Gate 0-5) | ✅ | GitHub README |
| "No Spec, No Code" + "No Task, No Commit" | ✅ | GitHub README + post de LinkedIn |
| ~900K tokens total estimado | ✅ | Post de LinkedIn (screenshot + tabla) |
| 8 stars / 22 commits | ✅ | GitHub (verificado 2026-02-19) |
| JavaScript 100% | ✅ | GitHub (WebFetch) |
| Enforcement vía scripts Node.js | ✅ | tools/validate-commit-msg.js mencionado en README |

**Correcciones aplicadas**: Ninguna. "6 gates" (LinkedIn) corresponde a Gates 0-5 del README — coherente numéricamente.

---

## Decisión

- **Puntuación final**: **3/5** (Pertinente — Mención dirigida)
- **Acción**: Mención en `guide/methodologies.md` (tabla SDD Tools) + `guide/workflows/spec-first.md` (See Also)
- **Confianza**: Alta

**Integración realizada**:
1. `guide/methodologies.md` línea ~365: Línea agregada en la tabla SDD Tools
2. `guide/workflows/spec-first.md` sección "See Also": Enlace + descripción agregados

**Revisión recomendada**: Mayo 2026 — verificar adopción (stars, forks, issues), eventualmente subir a 4/5 si el proyecto madura.

---

## Fuentes

**Primarias**:
- [GitHub — spec-to-code-factory](https://github.com/SylvainChabaud/spec-to-code-factory)
- [Post de LinkedIn](https://www.linkedin.com/posts/sylvain-chabaud-831415aa_ia-claudecode-ai-activity-7430257228928163840-jOxD)

**Verificación interna**:
- `guide/workflows/spec-first.md` (830 líneas — spec-first existente)
- `guide/methodologies.md` (sección SDD Tools, línea ~356)
- `guide/workflows/agent-teams.md`

**Agente de challenge**: technical-writer vía Task tool (subagente Explore)

---

**Metodología de evaluación**: [docs/resource-evaluations/README.md](./README.md)
**Versión de la guía**: 3.27.8
**Estado de integración**: ✅ Mención dirigida (2026-02-19)
