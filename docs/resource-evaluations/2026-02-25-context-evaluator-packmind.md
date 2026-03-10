# Evaluación: Context-Evaluator (context-evaluator.ai)

**Fecha**: 2026-02-25
**Tipo**: URL + texto (post de LinkedIn de Cédric Teyton, CTO Packmind)
**Fuente**: https://context-evaluator.ai/

---

## Resumen del contenido

- **Herramienta open-source** (Apache-2.0) de Packmind (mismo equipo que coding-agents-matrix ya en la guía)
- **Scanner de archivos CLAUDE.md, AGENTS.md, copilot-instructions.md** con 17 evaluadores especializados (13 detectores de errores + 4 generadores de sugerencias)
- **Multi-agente**: Claude Code, Cursor, GitHub Copilot, OpenCode, OpenAI Codex
- **Interfaz dual**: CLI local + web UI (context-evaluator.ai)
- **Stack**: Bun, React, Tailwind CSS, TypeScript
- **GitHub**: PackmindHub/context-evaluator | 8 stars | 2 contribuidores | v0.3.0 (23 feb 2026)

---

## Puntuación de pertinencia: 3/5

**Justificación**: Primera herramienta que formaliza criterios de calidad para archivos CLAUDE.md con checks reproducibles. Valor pedagógico de los 17 criterios incluso independientemente de la herramienta. Pero v0.3.0 con 8 stars = side project experimental, riesgo real de abandono.

---

## Comparativo

| Aspecto | Context-Evaluator | Nuestra guía |
|---------|------------------|--------------|
| Auditoría CLAUDE.md | 17 evaluadores automatizados (determinista) | audit-prompt.md (dependiente de LLM, subjetivo) |
| Alcance | Multi-agente (5 herramientas) | Específico para Claude Code |
| Mantenimiento de archivos de contexto | Detección de errores + sugerencias | Documentación de buenas prácticas (sección 3.1) |
| Madurez | v0.3.0, 8 stars, experimental | 20K líneas, 175 templates, establecido |
| Remediación | Auto-fix vía IA integrada | Templates + checklists manuales |
| Detección de context drift | Sí (desajuste código/docs) | Mencionado como concepto (iterative-refinement.md:253) |

---

## Recomendaciones

**Acción**: Integrar como mención ligera (no una sección dedicada)

1. **`guide/ai-ecosystem.md` línea ~2064** (sección Packmind Related Resources): Agregar context-evaluator junto a coding-agents-matrix. 3-5 líneas máximo.
2. **`machine-readable/reference.yaml`**: Agregar entrada `context_evaluator` apuntando a ai-ecosystem.md
3. **NO crear una sección dedicada** con 8 stars y v0.3.0
4. **Opcional**: Enlace desde la sección mantenimiento CLAUDE.md hacia ai-ecosystem para los curiosos

**Prioridad**: Baja (integrar cuando sea oportuno)

---

## Challenge (technical-writer)

- **Puntuación ajustada**: 3/5 confirmada, justificación retrabajada
- **Puntos omitidos**: Los 17 criterios concretos (el verdadero tesoro), el modelo de scoring, el dogfooding potencial en nuestro propio CLAUDE.md
- **Riesgos de no integración**: Casi nulos. 8 stars = nadie reprochará la ausencia. El riesgo inverso (contenido muerto si la herramienta se abandona) es más real.
- **Verdadero valor agregado**: Los criterios formales de evaluación, no la herramienta en sí
- **Sugerencia pertinente**: Ejecutar la herramienta en nuestro propio CLAUDE.md para obtener datos factuales

---

## Fact-Check

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| Open-source Apache-2.0 | OK | Repo de GitHub confirmado |
| De Packmind (Cédric Teyton) | OK | GitHub + ai-ecosystem.md:2012 ya referenciado |
| 17 evaluadores (13+4) | OK | Página web + README de GitHub |
| Soporta Claude Code, Cursor, Copilot, OpenCode, Codex | OK | Página web |
| v0.3.0, release 23 feb 2026 | OK | Releases de GitHub |
| 8 stars, 2 contribuidores | OK | Repo de GitHub (al 25 feb 2026) |
| Gratuito ($0) | OK | Página web |
| "An AI coding agent is only as smart as the last time your context was reviewed" | Afirmación de marketing, no verificable | N/A |

**Perplexity**: Ningún resultado específico encontrado sobre context-evaluator.ai. Herramienta demasiado reciente/nicho para tener cobertura de prensa.

**Correcciones**: Ninguna alucinación detectada. El texto de LinkedIn es fiel a los hechos del repositorio.

---

## Decisión final

- **Puntuación final**: 3/5
- **Acción**: Integrar como mención en ai-ecosystem.md sección Packmind + entrada reference.yaml
- **Confianza**: Alta (hechos verificados, repo existe, mismo autor que recurso ya integrado)
