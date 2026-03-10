---
title: "Vigilancia semanal Claude Code CLI (9-16 feb 2026)"
type: "weekly-watch"
date: "2026-02-16"
score: 4
action: "integrated"
versions_covered: ["2.1.39", "2.1.41", "2.1.42"]
sources:
  - "GitHub CHANGELOG (anthropics/claude-code)"
  - "Releasebot (releasebot.io)"
  - "GitHub Releases"
  - "Official docs (code.claude.com)"
---

# Vigilancia semanal Claude Code CLI (9-16 feb 2026)

## Resumen

Vigilancia que cubre 3 releases de Claude Code (v2.1.39, v2.1.41, v2.1.42) con análisis de impacto, antes/después para cada feature, y recomendaciones operacionales.

## Puntos clave

- v2.1.42: Perf startup (Zod schema deferred), prompt cache hit rate, fix /resume, fix dimensiones de imagen
- v2.1.41: `claude auth login/status/logout`, Windows ARM64, guard sessions anidadas, OTel `speed`, numerosos fixes de estabilidad
- v2.1.39: Terminal rendering perf, fatal errors displayed, process hang fix

## Puntuación: 4/5

**Justificación**: La vigilancia permitió detectar 3 features mal atribuidas en nuestro propio tracking (guard sessions, OTel speed, Agent Teams fix estaban en v2.1.39 en lugar de v2.1.41). Esta corrección factual justifica la puntuación elevada.

## Brechas identificadas

| Brecha | Localización | Prioridad |
|--------|-------------|----------|
| `claude auth` CLI no documentado | guide/ultimate-guide.md (sección 1.1) | Alta |
| Features mal atribuidas v2.1.39/v2.1.41 | YAML + MD releases | Crítica |
| Release channels (latest/stable) | No documentado | Baja |

## Challenge (agente technical-writer)

**Puntuación propuesta por el challenger**: 3/5

Argumentos:
- Tracking ya al día, aporte limitado a las brechas
- Brechas identificadas = uso avanzado, no workflows core
- Fuentes citadas pero no enlazadas directamente

**Contra-argumento retenido**: La corrección de las atribuciones erróneas justifica el 4/5. Sin esta vigilancia, 3 features permanecerían atribuidas a la versión incorrecta.

## Fact-Check

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| v2.1.42: Zod schema deferred | Verificado | CHANGELOG oficial (gh api) |
| v2.1.42: Prompt cache hit rate | Verificado | CHANGELOG oficial |
| v2.1.41: `claude auth` CLI | Verificado | CHANGELOG oficial |
| v2.1.41: Windows ARM64 | Verificado | CHANGELOG oficial |
| v2.1.41: Guard sessions (no v2.1.39) | Verificado | CHANGELOG oficial |
| v2.1.41: OTel speed (no v2.1.39) | Verificado | CHANGELOG oficial |
| v2.1.39: Terminal rendering + stability | Verificado | CHANGELOG oficial |
| Releasebot "first seen" v2.1.41 = 11 feb | Discrepancia | GitHub Release = 13 feb UTC |

## Acciones realizadas

1. **YAML corregido**: `claude-code-releases.yaml` — 3 features movidas de v2.1.39 a v2.1.41, fecha de v2.1.39 corregida (2026-02-11 → 2026-02-10)
2. **MD corregido**: `claude-code-releases.md` — Misma corrección, contenido v2.1.39/v2.1.41 realineado con el CHANGELOG oficial
3. **Guía actualizada**: `ultimate-guide.md` — Agregado `claude auth login/status/logout` en la tabla de comandos de mantenimiento (sección 1.1)

## Decisión final

- **Puntuación**: 4/5
- **Acción**: Integrado
- **Confianza**: Alta (fact-check completo contra CHANGELOG oficial vía gh api)

---

**Evaluado por**: Claude Code (Opus 4.6)
**Challenge por**: Sonnet 4.5 (agente technical-writer)
**Método**: Multi-fase (Resumen > Análisis de brechas > Challenge > Fact-Check > Integración)
