# Evaluación: SKILL.md / SKILLMIND — Prácticas de Workflow de Boris Cherny

**Fecha:** 2026-02-19
**Evaluador:** Claude (Sonnet 4.6)
**Estado:** Solo mención (ver conclusión)

**Fuentes:**
- LinkedIn: [Stanislav Beliaev — "This SKILL.md file will make you 10x engineer"](https://www.linkedin.com/posts/stasbel_this-%F0%9D%97%A6%F0%9D%97%9E%F0%9D%97%9C%F0%9D%97%9F%F0%9D%97%9F%F0%9D%97%BA%F0%9D%97%B1-file-will-make-you-10x-activity-7430215933832425472-MDvA)
- X/Twitter: [bcherny/status/2017742741636321619](https://x.com/bcherny/status/2017742741636321619) (no se pudo consultar — requiere JS)

---

## Resumen del Contenido

- **Formato**: Archivo SKILL.md (o estilo CLAUDE.md) que contiene prácticas de workflow atribuidas a Boris Cherny (creador de Claude Code @ Anthropic)
- **Workflow Orchestration (6 prácticas)**: Plan Node Default, Subagent Strategy, Self-Improvement Loop, Verification Before Done, Demand Elegance (Balanced), Autonomous Bug Fixing
- **Task Management (6 elementos)**: Plan First (`tasks/todo.md`), Verify Plan, Track Progress, Explain Changes, Document Results, Capture Lessons (`tasks/lessons.md`)
- **Core Principles (3)**: Simplicity First, No Laziness, Minimal Impact
- **Concepto clave único**: Self-Improvement Loop — después de TODA corrección del usuario → actualizar `tasks/lessons.md` con reglas, revisar al inicio de la sesión siguiente → "compounding improvement"
- **Engagement LinkedIn**: 43 likes, 8 comentarios (relativamente bajo para 64K seguidores — señal de nicho)

---

## Puntuación de Relevancia (1-5)

| Puntuación | Significado |
|------------|-------------|
| 5 | Esencial - Brecha mayor en la guía |
| 4 | Muy relevante - Mejora significativa |
| 3 | Relevante - Complemento útil |
| 2 | Marginal - Info secundaria |
| 1 | Fuera de alcance - No relevante |

**Puntuación: 2/5** (después del desafío)

**Justificación:**

La mayoría del contenido ya está cubierto en la guía:
- Plan mode para tareas no triviales → documentado (sección plan mode)
- Subagent strategy → documentado (sección subagents)
- Compounding vía CLAUDE.md → documentado (línea ~3989)
- "Would a staff engineer approve this?" → documentado (línea 14274)
- Ralph Loop con PROGRESS.md → cubre la misma necesidad que tasks/lessons.md (línea 1575-1595)
- Simplicity / No Laziness / Minimal Impact → PRINCIPLES.md y mejores prácticas de CLAUDE.md

**Delta real = tasks/lessons.md como convención alternativa** — un archivo runtime creado durante el trabajo (vs CLAUDE.md que es una configuración upfront). Es una diferencia de implementación, no un concepto nuevo.

---

## Comparativo

| Aspecto | Este recurso | Nuestra guía |
|---------|-------------|--------------|
| Plan mode (tareas no triviales) | ✅ Cubierto | ✅ Presente |
| Subagent strategy | ✅ Cubierto | ✅ Presente |
| Memoria persistente vía archivo | ✅ `tasks/lessons.md` | ✅ Ralph Loop (PROGRESS.md) + Serena MCP |
| Verificación "Staff engineer approval" | ✅ Cubierto | ✅ Presente (línea 14274) |
| Self-improvement / compounding | ✅ Patrón específico | ✅ CLAUDE.md compounding (línea ~3989) |
| Autonomous bug fixing (principio) | ✅ Explícito | ⚠️ Implícito, no nombrado |
| Demand Elegance (principio nombrado) | ✅ Nombrado | ⚠️ Implícito (YAGNI, KISS) |
| Convención tasks/lessons.md | ✅ Archivo runtime | ❌ No documentado como tal |

---

## Recomendaciones

**Puntuación 2/5 → Solo mención, no integración mayor.**

**Razones de la puntuación moderada:**
1. **Atribución incierta**: El post de LinkedIn es una fuente secundaria. El tweet @bcherny es una fuente primaria potencial pero no se pudo consultar. Integrar sin verificación = riesgo de duplicación con atribución inferior a las fuentes primarias ya en la guía.
2. **Contenido mayoritariamente redundante**: 5 de las 6 prácticas de workflow ya existen en la guía bajo otras formulaciones.
3. **Delta real = nomenclatura**: `tasks/lessons.md` vs `PROGRESS.md` + CLAUDE.md = mismo concepto, convención diferente.

**Si se confirma la fuente primaria (tweet directo de bcherny):** Puntuación → 3/5

Acción recomendada:
- **Opción 1 (mínima)**: Agregar `tasks/lessons.md` como ejemplo alternativo en la sección Ralph Loop (línea ~1590), una línea de mención
- **Opción 2 (si se confirma Cherny)**: Crear un breve callout "Boris Cherny's lessons.md pattern" en la sección Memory Files como implementación ligera sin MCP

**Dónde si se integra:**
- `guide/ultimate-guide.md` línea ~1590 (Fresh Context Pattern / Ralph Loop)
- `examples/claude-md/` — agregar un template con convención `tasks/lessons.md`

---

## Desafío (agente técnico)

**Puntuación desafiada: 2/5 (desde 3/5)**

Puntos del desafío:
- **Atribución no verificada**: "Basado en Boris Cherny" vía un post de LinkedIn secundario → no tratar como fuente primaria. La guía ya tiene fuentes primarias verificadas (InfoQ Ene 2026, paddo.dev, Twitter oficial de Cherny).
- **tasks/lessons.md = CLAUDE.md en una carpeta tasks/**: Diferencia de convención, no de sustancia. El valor agregado es casi nulo si el patrón es "write rules to a markdown file".
- **5/6 prácticas ya en la guía**: La redundancia es alta.
- **Único punto potencialmente nuevo**: "Autonomous Bug Fixing" como principio autónomo nombrado explícitamente — la guía no lo articula como tal ("just fix it, zero context switching").
- **"Demand Elegance"**: Interesante como formulación, pero KISS/YAGNI cubren la intención.

**Riesgos de no integración**: Casi nulos — la guía cubre lo esencial vía fuentes mejores.

---

## Verificación de Hechos

| Afirmación | Verificada | Fuente |
|-----------|-----------|--------|
| Stanislav Beliaev: 64,853 seguidores | ✅ | Consulta directa de LinkedIn |
| Fecha de publicación: 19 feb 2026 | ✅ | Consulta directa de LinkedIn |
| "Based on Boris Cherny best practices" | ⚠️ | Secundaria — tweet @bcherny no se pudo consultar |
| Boris Cherny = creador de Claude Code @ Anthropic | ✅ | Documentado en la guía (línea 15153) |
| 43 likes, 8 comentarios | ✅ | Consulta directa de LinkedIn |

**Estadísticas no verificadas**: Atribución directa a Boris Cherny — el tweet @bcherny referenciado no se pudo consultar (JS requerido en X). La fuente primaria existe potencialmente pero no es verificable sin acceso autenticado a X.

**Ninguna alucinación de cifras detectada.**

---

## Decisión Final

- **Puntuación final: 2/5**
- **Acción: Solo mención** — Agregar una línea en la sección Ralph Loop/Fresh Context Pattern mencionando la convención `tasks/lessons.md` como alternativa lightweight
- **Condición para reevaluación**: Confirmación de que el tweet @bcherny/status/2017742741636321619 contiene contenido inédito no capturado ya vía sus fuentes primarias existentes
- **Confianza: Media** — Contenido verificado pero atribución primaria no confirmable

**No se recomienda integración mayor en el estado actual.**
