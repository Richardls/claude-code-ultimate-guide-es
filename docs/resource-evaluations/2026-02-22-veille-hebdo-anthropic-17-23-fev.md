---
title: "Vigilancia semanal Anthropic (17-23 feb 2026)"
type: "weekly-watch"
date: "2026-02-22"
score: 3
action: "partial-integration"
sources:
  - "Texto copiado (digest agregador, sin URL)"
---

# Vigilancia Semanal Anthropic (17-23 feb 2026)

## Resumen

Digest agregador que cubre Sonnet 4.6, Claude Code Security, CC v2.1.49-v2.1.50, Automatic Prompt Caching API, deprecaciones de modelos y actividad en Twitter.

## Puntuación: 3/5

**Justificación**: Digest de fuentes primarias (blog de Anthropic, CHANGELOG de GitHub, Twitter). 50% ya documentado en la guía. El valor real = señal de 2-3 brechas: prompt caching API (cero cobertura), deprecaciones de modelos (cero cobertura), variables de entorno faltantes. Puntuación 3 (bajó de 4 → 3 después del desafío): es un trigger de investigación, no una fuente citable — sin URL, afirmaciones de API no verificables directamente.

## Brechas Identificadas

| Brecha | Localización | Prioridad |
|--------|-------------|-----------|
| Prompt caching API (`cache_control`) | guide/ultimate-guide.md (Cost Optimization) | **P1** |
| Variable de entorno `CLAUDE_CODE_DISABLE_1M_CONTEXT` | guide/ultimate-guide.md (tabla de env vars) | **P1** |
| Clarificación de variable `CLAUDE_CODE_SIMPLE` | guide/ultimate-guide.md (tabla de env vars) | **P1** |
| Deprecaciones de modelos (Haiku 3 → 20 abril 2026) | guide/ultimate-guide.md o architecture.md | P2 |
| Campo `background: true` en agentes | guide/ultimate-guide.md (sección agents) | P2 |
| Comando CLI `claude agents` | guide/ultimate-guide.md (sección agents) | P2 |
| Hooks worktree `WorktreeCreate`/`WorktreeRemove` | guide/ultimate-guide.md (sección worktree) | P3 |

## Verificación de Hechos

| Afirmación | Estado | Fuente |
|-----------|--------|--------|
| Sonnet 4.6 = modelo por defecto | ✅ Verificado | ultimate-guide.md:1765 |
| CC v2.1.49/v2.1.50 fechas 19-20 feb | ✅ Verificado | claude-code-releases.md:27-51 |
| Claude Code Security research preview | ✅ Verificado | security-hardening.md:780-832 |
| Haiku 3 deprecado 19 feb 2026, retiro 20 abril | ✅ Verificado | Perplexity → platform.claude.com/docs/model-deprecations |
| Prompt Caching "Automático" (cero config) | ⚠️ Incorrecto | Anthropic usa breakpoints **explícitos** (`cache_control`), no automáticos. Perplexity confirma: "developer-controlled through explicit cache breakpoints, not automatic" |
| Retiro Sonnet 3.7 / Haiku 3.5 | ⚠️ No verificado | No encontrado en fuentes de Perplexity. Verificar en docs.anthropic.com/release-notes |
| Precio prompt caching: 90% de reducción | ✅ Verificado | Cache reads = 0.1x precio base (Perplexity + docs Anthropic) |

## Acciones P1 (realizadas)

1. **Prompt caching** → Estrategia 6 agregada en Cost Optimization Strategies (ultimate-guide.md ~1912)
2. **Variables de entorno** → `CLAUDE_CODE_DISABLE_1M_CONTEXT` y `CLAUDE_CODE_SIMPLE` agregados a la tabla principal (ultimate-guide.md ~19862)

## Desafío (technical-writer)

- **Puntuación ajustada**: 3/5 (bajó de 4 → 3)
- **Razón**: Digest sin URL = fuente no citable. 50% ya cubierto. El valor = trigger de investigación primaria.
- **Riesgo principal**: La afirmación "automatic prompt caching" es incorrecta — Anthropic requiere `cache_control` explícito. No integrar esa formulación.
- **Próximos pasos**: Verificar Sonnet 3.7/Haiku 3.5 en docs oficiales antes de integración P2.
