# Evaluación de Recurso: fp.dev — Agent-Native Issue Tracking

**Evaluado**: 2026-02-22
**Evaluador**: Claude Sonnet 4.6 + desafío de agente technical-writer
**Guía objetivo**: Claude Code Ultimate Guide
**Fuente**: https://fp.dev/ + post de LinkedIn (comunidad)

---

## Resumen Ejecutivo

**Recurso**: fp.dev — "Agent-native issue tracking for ambitious Claude Code users"
**URL**: https://fp.dev/

**Puntuación inicial**: 3/5
**Puntuación desafiada**: 2/5
**Puntuación final**: **2/5 (Marginal — Watchlist)**

**Decisión**: **No integrar activamente. Agregar en Known Gaps + Watch List.**

---

## Resumen del Contenido

- **fp.dev** es una herramienta de seguimiento de issues local-first diseñada específicamente para Claude Code
- Issues almacenadas en `.md` dentro de `/.claude/` — commiteables en git (diferenciador real vs Tasks API)
- Flujo de trabajo vía skills personalizados (`/fp-plan`, `/fp-implement`, `/fp-review`) + CLI (`fp tree`, `fp issue list`, `fp issue show`, `fp review`)
- Resuelve el "context rot": permite hacer `/clear` en la sesión sin perder el estado del proyecto
- App desktop Mac (solo Apple Silicon) + UI de code review con diff viewer integrado
- Cero dependencias externas, cero servidores MCP
- Instalación: `curl -fsSL https://setup.fp.dev/install.sh | sh -s && fp setup claude && fp init`

---

## Puntuación de Relevancia (1-5)

| Puntuación | Significado |
|------------|-------------|
| 5 | Esencial - Brecha mayor en la guía |
| 4 | Muy relevante - Mejora significativa |
| 3 | Relevante - Complemento útil |
| 2 | Marginal - Info secundaria |
| 1 | Fuera de alcance - No relevante |

**Puntuación final: 2/5**

**Justificación**: Problema abordado es real pero ya cubierto parcialmente por la guía (fresh-context-loop.sh, Tasks API nativa). Un solo diferenciador sólido (issues .md commiteables en git). Adopción insuficiente, restricción de Apple Silicon descalificante para recomendación amplia.

---

## Comparativo

| Aspecto | fp.dev | Guía actual |
|---------|--------|-------------|
| Context rot / session clear | ✅ Issues .md persistidas | ✅ `fresh-context-loop.sh` (patrón Ralph Wiggum) |
| Gestión de tareas estructurada | ✅ CLI + skills dedicados | ✅ Tasks API nativa |
| Issues commiteables en git | ✅ (archivos .md en el repo) | ❌ Faltante |
| Code review con diff viewer | ✅ UI local dedicada | ❌ No cubierto |
| Multiplataforma | ❌ Desktop = solo Apple Silicon | ✅ N/A |
| Integración MCP | ❌ Sin MCP | ✅ Cubierto en la guía |
| Equipos / sincronización | ❌ Solo local | ✅ Tasks API multi-agente |

---

## Desafío (technical-writer)

Argumentos para bajar a 2/5:

1. **Redundancia**: `/clear` + Tasks API ya cubre el problema principal
2. **Restricción de plataforma**: Solo Apple Silicon para el desktop = dealbreaker Linux/Windows
3. **Señales de adopción faltantes**: Sin GitHub stars, sin cadencia de releases documentada → riesgo de abandono
4. **Mala categorización**: No va junto a Gas Town/multiclaude (orquestación multi-agente) — fp.dev es task tracking
5. **Un verdadero diferenciador**: Issues `.md` commiteables en git → pero insuficiente solo para 3/5

**Puntuación ajustada**: 2/5
**Riesgos de no integración**: Bajos. La guía ya cubre el problema. El valor está en documentar la BRECHA (markdown-based issue tracking) no necesariamente fp.dev.

---

## Verificación de Hechos

| Afirmación | Verificada | Fuente |
|-----------|-----------|--------|
| Issues almacenadas en `.md` dentro de `/.claude/` | ✅ | fp.dev (WebFetch) + Perplexity |
| CLI: `fp tree`, `fp issue list`, `fp issue show`, `fp review` | ✅ | WebFetch directo |
| Instalación: `fp setup claude` + `fp init` | ✅ | fp.dev + Perplexity |
| Local-first, sin servicios externos | ✅ | fp.dev |
| App desktop Mac = Apple Silicon requerido | ✅ | fp.dev |
| Skills `/fp-plan`, `/fp-implement`, `/fp-review` | ✅ | Descripción + WebFetch |

Cero alucinaciones. Todas las afirmaciones verificadas.

---

## Recomendaciones

**Puntuación < 3 → Watchlist, sin integración directa.**

Acciones realizadas:
1. ✅ Agregado en `docs/resource-evaluations/watch-list.md`
2. ✅ Agregado la brecha "Agent-native issue tracking (markdown-based, git-committable)" en `guide/third-party-tools.md` Known Gaps

**Trigger de reevaluación**: GitHub stars visibles + cadencia de releases documentada + al menos un write-up de practicante en producción.

---

**Evaluación completada**: 2026-02-22
**Próxima revisión**: Según trigger (señales de adopción)
