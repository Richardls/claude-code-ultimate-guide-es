# Evaluación de Recurso: Benchmark Comparativo AI Coding Tools (Feb 2026)

**Fecha**: 2026-03-02
**Evaluador**: Claude Sonnet 4.6
**Fuente**: Texto copiado (sin URL — autor desconocido)
**Tipo**: Benchmark comparativo (Claude Code vs Cursor vs Windsurf vs Zed vs Copilot Workspace)
**Período temporal declarado**: Finales de febrero 2026

---

## Resumen Ejecutivo

**Puntuación**: 3/5 (Pertinente — Complemento útil)
**Decisión**: Integración selectiva (2 aportes netos identificados)
**Confianza**: Media (afirmaciones no verificables sin URL fuente)

Benchmark estructurado que compara 5 herramientas de agentic coding con tablas detalladas, un foco en Claude Code y 6 recomendaciones documentales. Aporte real en dos ángulos ausentes en la guía: cuotas precisas por plan (Pro/Max) y cobertura de Windsurf/Zed actualmente ausente. El resto se solapa con secciones existentes o no es verificable.

---

## Resumen del Contenido

- **5 herramientas comparadas**: Claude Code (CLI-first + sub-agents + hooks), Cursor (IDE fork VS Code, Tab, Composer), Windsurf (Cascade multi-agents, Wave 13), Zed (Rust nativo, Ollama local), Copilot Workspace (centrado en GitHub, issue → PR)
- **Novedades**: Sonnet 4.6 lanzado "15 feb 2026" con 1M de contexto (beta), modelo por defecto Pro/Free; extensión VS Code GA; nuevos docs de Hooks (26 feb)
- **Cuotas de Claude Code**: Pro ≈ 10-40 prompts/5h, Max 5x = 50-200/5h, Max 20x = 200-800/5h, límite ~50 ventanas/mes
- **Diferenciación de Claude Code**: puntos fuertes = CLI + Git + sub-agents + checkpoints + CLAUDE.md/init; puntos débiles = sin autocompletado inline, cuotas Pro ajustadas en sesiones intensivas
- **6 recomendaciones documentales**: (1) encuadre de modelos/contexto, (2) página de cuotas para devs, (3) stack agéntico, (4) comparación IDE, (5) pedagogía CLAUDE.md, (6) flujos VS Code

---

## Puntuación de Pertinencia (1-5)

| Puntuación | Significado |
|------------|-------------|
| 5 | Esencial - Brecha mayor en la guía |
| 4 | Muy pertinente - Mejora significativa |
| **3** | **Pertinente - Complemento útil** |
| 2 | Marginal - Info secundaria |
| 1 | Fuera de alcance - No pertinente |

**Puntuación: 3/5**

**Justificación**: Dos aportes netos confirmados tras verificación de la guía, pero el resto ya está cubierto o es inverificable sin URL fuente. La fuente desconocida (texto copiado, autor no identificado) impide una puntuación más alta — estándar aplicado de forma coherente con las evaluaciones anteriores.

---

## Comparativo

| Aspecto | Este recurso | Nuestra guía |
|---------|-------------|--------------|
| Comparación con Cursor | Benchmark detallado (UX, pricing, límites) | ✅ Cubierto (línea 885, 947 — guía de migración) |
| Windsurf | Cubierto (Wave 13, Cascade, pricing) | ⚠️ Menciones al pasar (~6 líneas) |
| Zed AI | Cubierto (Rust nativo, Ollama, token pricing) | ❌ Ausente (sin sección dedicada) |
| Copilot Workspace | Cubierto (flujo issue → PR) | ⚠️ Mencionado en lista, no comparado |
| Cuotas Pro/Max precisas | Cifras precisas por plan y por ventana | ⚠️ Existe pero disperso (ultimate-guide + known-issues) |
| Sonnet 4.6 como default | Documentado con benchmarks de preferencia | ✅ Ya en la guía (seguimiento de releases) |
| Stack agéntico hooks | Recomendación de reagrupación | ✅ Cubierto pero fragmentado |
| CLAUDE.md /init | Recomendación de tutorial paso a paso | ✅ Cubierto (varias secciones) |
| Flujos predefinidos VS Code | Recomendación de workflows | ✅ Cubierto (doc de extensión) |

---

## Recomendaciones de Integración

### Aporte #1 — Cuotas precisas por plan (PRIORIDAD ALTA)

- **Brecha real**: Las cifras existen en la guía pero están dispersas entre `ultimate-guide.md` y `guide/known-issues.md`. No hay tabla sintética "Pro / Max 5x / Max 20x" con los intervalos reales por ventana de 5h.
- **Dónde**: `guide/ultimate-guide.md` sección pricing/limits (~línea 1951-2013) + potencialmente `guide/architecture.md`
- **Cómo**: Tabla única "Plan → prompts Claude Code/5h → horas Sonnet/semana → límite mensual" con nota sobre sub-agents y 1M de contexto como multiplicadores de consumo
- **Advertencia**: Las cifras del benchmark (10-40 / 50-200 / 200-800) son rangos comunitarios, no SLAs oficiales de Anthropic. Verificar desde GitHub issues anthropics/claude-code o docs oficiales antes de integrar.

### Aporte #2 — Sección Windsurf + Zed en el comparativo de herramientas (PRIORIDAD MEDIA)

- **Brecha real**: La tabla comparativa en línea 885 cubre Copilot/Cursor/Claude Code. Windsurf y Zed están ausentes del comparativo principal a pesar de su adopción creciente.
- **Dónde**: Sección Migration/Comparison (~línea 881), extender la tabla existente
- **Cómo**: Agregar 2 columnas (Windsurf + Zed) + una línea "Copilot Workspace" con posicionamiento corto (50-100 palabras por herramienta). Usar el benchmark como base, verificar contra docs oficiales.
- **Atención**: Las afirmaciones sobre Windsurf Wave 13 + SWE-1.5 y el pricing de tokens de Zed (+10%) son claims específicos a verificar contra windsurf.com/changelog y zed.dev/blog antes de integrar.

### No integrar

- Recomendaciones 3, 5, 6 (stack agéntico, CLAUDE.md, flujos VS Code): ya cubiertos en la guía, integrar = duplicación sin valor agregado.
- Rec 4 (página dedicada "comparación IDE"): pertinente en principio pero la guía no es una página de marketing de Anthropic — mantener el enfoque pedagógico.

---

## Cuestionamiento (technical-writer)

**Puntuación ajustada: 3/5** (bajada desde 4/5 inicial)

**Puntos del cuestionamiento:**
- La fuente desconocida (texto sin URL, autor no identificado) es un descalificador parcial — las evaluaciones anteriores de fuentes anónimas sin verificabilidad terminan sistemáticamente por debajo de 4
- El lanzamiento de Sonnet 4.6 "15 feb 2026" es una afirmación con fecha precisa que merece verificación contra `llms-full.txt` antes de apoyarse en ella
- Las 6 recomendaciones no son equivalentes: 2 abordan brechas reales, 4 son pulido sobre lo que ya existe — una evaluación rigurosa las separa
- La ausencia de Windsurf/Zed en la guía es una laguna real pero no crítica para la audiencia objetivo (devs CLI que no buscan un comparativo de marketing)

**Riesgos de no integrar:**
- Bajos a corto plazo: el comparativo existente (3 herramientas) cubre las necesidades de la mayoría de los lectores
- Mediano plazo: si Windsurf/Zed siguen creciendo, la ausencia en la guía crea un punto ciego de credibilidad

---

## Fact-Check

| Afirmación | Verificada | Fuente | Notas |
|------------|-----------|--------|-------|
| Sonnet 4.6 lanzado "15 feb 2026" | ⚠️ PARCIAL | llms-full.txt a cruzar | Fecha precisa no verificada en esta evaluación |
| Sonnet 4.6 = modelo por defecto Pro/Free | ✅ PROBABLE | Coherente con seguimiento de releases de la guía | Verificar contra anthropic.com/news |
| Cuotas Pro 10-40 prompts/5h | ⚠️ COMUNITARIO | GitHub issues #6611 citado en el texto | Rango observado, no SLA oficial |
| Max 5x = 50-200 prompts/5h | ⚠️ COMUNITARIO | Misma fuente | Ídem |
| Windsurf Wave 13: multi-agents paralelos | ⚠️ NO VERIFICADA | windsurf.com/changelog (no consultable aquí) | Creíble pero no confirmado |
| Zed Pro = $10/mes + $5 tokens | ⚠️ NO VERIFICADA | zed.dev/blog/pricing... (no consultable) | Creíble pero no confirmado |
| Cursor Bugbot Autofix ~35% merges directos | ⚠️ NO VERIFICADA | cursor.com/changelog (no consultable) | Cifra específica, verificar |
| Extensión VS Code Claude Code en GA | ✅ CONFIRMADA | code.claude.com/docs (en la guía) | Documentado en seguimiento de releases |
| Docs Hooks Claude Code (26 feb) | ✅ PROBABLE | code.claude.com/docs/en/hooks | Coherente con estado actual |

**Correcciones aplicadas**: Ningún dato integrado sin verificación. Las afirmaciones marcadas ⚠️ deben verificarse antes de integrar en la guía.

**Estadísticas que requieren investigación externa antes de integrar**:
- Cuotas Pro/Max precisas → buscar en GitHub issues anthropics/claude-code o docs oficiales
- Características de Windsurf Wave 13 → verificar windsurf.com/changelog
- Pricing de tokens de Zed → verificar zed.dev/blog

---

## Decisión Final

- **Puntuación final**: 3/5 (Pertinente)
- **Acción**: Integración selectiva — 2 aportes de 6
- **Confianza**: Media (fuente anónima, afirmaciones comunitarias no todas verificables)

### Próximos Pasos

1. **Verificar fecha de Sonnet 4.6**: `https://code.claude.com/docs/llms-full.txt` o Perplexity
2. **Verificar cuotas precisas**: GitHub issues anthropics/claude-code (buscar #6611)
3. **Si se verifican**: Integrar tabla de cuotas + extender comparativo de herramientas (Windsurf + Zed)
4. **Prioridad**: Media (mejora útil, no bloqueante)

---

*Archivo*: `docs/resource-evaluations/benchmark-ai-coding-tools-feb2026.md`
*Próxima revisión*: 2026-06-02 (pricing y modelos evolucionan rápido en este sector)
