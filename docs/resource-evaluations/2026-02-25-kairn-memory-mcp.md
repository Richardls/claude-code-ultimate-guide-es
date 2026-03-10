# Evaluación: Kairn — Knowledge Graph Memory MCP

**Fecha**: 2026-02-25
**Evaluador**: Claude (eval-resource skill)
**Puntuación**: 4/5 — Integrado

---

## Fuentes evaluadas

1. **Post de LinkedIn** — Robin Lorenz, "Context Engineering for Claude Code", 24 feb. 2026
   - Puntuación: 2/5 — Watch list (afirmaciones no verificables, sin código fuente)
2. **Repo de GitHub** — [kairn-ai/kairn](https://github.com/kairn-ai/kairn) (MIT, Python 100%)
   - Puntuación: 4/5 — **Integrado**

---

## Resumen de Kairn

MCP server en Python que ofrece una memoria organizada en knowledge graph con 18 herramientas.

**Diferenciadores clave vs Serena/doobidoo**:
- Typed relationships (`depends-on`, `resolves`, `causes`)
- Modelo de decaimiento biológico: soluciones ~200d, workarounds ~50d (auto-pruning)
- Full-text search + confidence routing
- Cross-session y cross-IDE

---

## Decisión de integración

| Elemento modificado | Descripción |
|---------------------|-------------|
| `guide/ultimate-guide.md` ~10233 | Nueva sección "Kairn: Knowledge Graph Memory with Biological Decay" |
| `guide/ultimate-guide.md` | Comparison Matrix + tabla "When to use" — columna Kairn agregada |
| `guide/ultimate-guide.md` | Limitación de Doobidoo "No expiration" → apunta hacia Kairn |
| `examples/config/mcp.json` | Entrada `kairn` agregada |

---

## Watch list — LinkedIn Lorenz

**Puntuación: 2/5** — Reevaluar si un repo/artículo técnico acompaña el post.

Razón del rechazo: post de LinkedIn sin código fuente, estadísticas no verificables (93% reducción de tokens), Perplexity no encontró ningún rastro independiente. La filosofía "infrastructure outlives prompts" ya está cubierta en `guide/methodologies.md`.

**Disparador de reevaluación**: publicación de un repo de GitHub que acompañe el post.
