# Evaluación de Recurso: MCP Servers Veille (Marzo 2026)

**Fecha**: 2026-03-02
**Tipo**: Texto copiado (veille / reporte de investigación)
**Idioma**: Francés
**Fuente**: Investigación interna por Perplexity, cubre servidores: `github/github-mcp-server`, `exa-labs/exa-mcp-server`, `rawr-ai/mcp-graphiti`

---

## Resumen

Un reporte de investigación que evalúa 3 servidores MCP open-source para flujos de trabajo de desarrollo con Claude Code, aplicando criterios: >=50 stars, release reciente (<3 meses), README claro, tests/CI, caso de uso específico.

Hallazgos clave de la veille:

- **GitHub MCP Server** (`github/github-mcp-server`): 27.1k stars, release v0.31.0 del 19 feb 2026, GitHub oficial, Go, MCP remoto en `api.githubcopilot.com/mcp/`, OAuth 2.1 + PAT, cubre Issues/PRs/Projects/Enterprise
- **Exa MCP Server** (`exa-labs/exa-mcp-server`): se afirman 3.1k stars (no verificado — ver fact-check), sin releases formales en GitHub, TypeScript, feature clave `get_code_context_exa` para búsqueda de código orientada a devs
- **Graphiti MCP Server** (`rawr-ai/mcp-graphiti`): 74 stars, knowledge graph multi-proyecto sobre Neo4j + Docker, Python/pipx, CLI (`graphiti compose`, `graphiti up`), proyecto en etapa temprana

---

## Puntuación de pertinencia

| Servidor | Puntuación Inicial | Challenge | Puntuación Final |
|----------|-------------------|-----------|-----------------|
| GitHub MCP | 5/5 | -1 (falta advertencia de privacidad, falta comparación con Git MCP) | **4/5** |
| Exa MCP | 4-5/5 | -2 (stars no verificadas, sin releases formales, WebSearch nativo cubre el caso de uso) | **2/5** |
| Graphiti MCP | 3.5/5 | -1.5 (74 stars, Kairn ya en la guía, stack demasiado pesado) | **2/5** |

---

## Comparativo

| Aspecto | GitHub MCP | Nuestra Guía (pre-integración) |
|---------|-----------|-------------------------------|
| GitHub Issues/PRs/Projects | Cobertura completa | Faltante |
| Operaciones Git locales | Parcial (solo GitHub) | Faltante (→ Git MCP cubre esto) |
| Transporte HTTP MCP remoto | Sí | No documentado |
| Advertencia de privacidad (modo remoto) | Necesita documentación | Faltante |
| Búsqueda de código Exa | Se afirman 3.1k stars | WebSearch (integrado) cubre la necesidad básica |
| Knowledge graphs | Stack pesado | Kairn (ya documentado) |

---

## Challenge (technical-writer agent)

**GitHub MCP — puntos omitidos**:
- Falta: advertencia de privacidad para el modo remoto `api.githubcopilot.com` (envía datos a servidores de GitHub)
- Falta: comparación explícita con Git MCP Server (dos capas complementarias: local vs cloud)
- Falta: recomendación de revisar la evaluación existente `git-mcp-server-evaluation.md` (5/5 CRITICAL, nunca integrada)
- Puntuación ajustada: 4/5 (no 5/5)

**Exa MCP — puntos omitidos**:
- Conteo de stars no verificable: la veille afirma 3.1k, la búsqueda en Perplexity encontró ~220 stars
- Sin releases formales en GitHub — versionado solo vía npm, criterio de recencia relajado sin evidencia clara
- WebSearch nativo en Claude Code cubre el caso de uso básico de búsqueda web/código sin dependencia SaaS adicional
- Puntuación ajustada: 2/5 (rechazado)

**Graphiti MCP — puntos omitidos**:
- 74 stars apenas supera el umbral; madurez del proyecto incierta
- Kairn (ya en la guía §8.2) cubre el caso de uso de memoria persistente / knowledge graph para flujos de trabajo de Claude Code
- La dependencia de Neo4j + Docker + API de LLM es pesada para la mayoría de usuarios
- Puntuación ajustada: 2/5 (rechazado)

**Riesgos de no integración (GitHub MCP)**:
- Los usuarios de la guía se pierden el MCP de automatización de GitHub más útil para Claude Code
- No hay diferenciación entre Git (local) y GitHub (cloud) — punto de confusión común
- La evaluación de Git MCP era 5/5 CRITICAL pero nunca se integró — descuido corregido simultáneamente

---

## Fact-Check

| Afirmación | Verificada | Notas |
|------------|-----------|-------|
| GitHub MCP: 27.1k stars | ✅ (aproximado) | Perplexity: "20k+" — compatible |
| GitHub MCP: release v0.31.0 del 19 feb 2026 | ✅ | 54 releases totales confirmadas |
| GitHub MCP: implementación en Go | ✅ | Confirmado |
| GitHub MCP: OAuth 2.1 + PKCE | ✅ | Confirmado en changelog de GitHub |
| Exa: 3.1k stars | ❌ | Perplexity encontró ~220 stars — discrepancia importante, no publicado |
| Exa: sin releases formales en GitHub | ✅ | Confirmado — solo npm + endpoint alojado |
| Graphiti: 74 stars | ✅ | Verificado aproximadamente |
| Graphiti: dependencia Neo4j + Docker | ✅ | Confirmado en README |
| Firecrawl: última release 26 sep 2025 | ✅ | v3.2.1 confirmada |
| Chrome MCP: última release 9 jul 2025 | ✅ | v0.0.6 confirmada |

---

## Decisión

| Servidor | Decisión | Razón |
|----------|----------|-------|
| **GitHub MCP** | ✅ Integrado | Puntuación 4/5, brecha real en la guía, proyecto oficial de GitHub, mantenimiento activo |
| **Git MCP** | ✅ Integrado | Evaluación preexistente 5/5 CRITICAL (`git-mcp-server-evaluation.md`), nunca integrada — agregada simultáneamente |
| **Exa MCP** | ❌ Rechazado | Puntuación 2/5, conteo de stars no verificado, WebSearch nativo cubre la necesidad, dependencia SaaS |
| **Graphiti MCP** | ❌ Rechazado | Puntuación 2/5, 74 stars, Kairn ya en la guía, stack pesado |

**Ubicación de integración**: `guide/ultimate-guide.md` §8.2 MCP Server Catalog, antes de la etiqueta de cierre `</details>` (~línea 10625 pre-edición)

**Confianza**: Alta (hechos verificados para servidores aceptados, discrepancia de stars de Exa señalada)

---

## Archivos Relacionados

- `docs/resource-evaluations/git-mcp-server-evaluation.md` — Evaluación preexistente 5/5 de Git MCP (feb 2026)
