# Evaluación de Recurso: Google Antigravity (IDE Agent-First)

**URL (disparador)**: https://www.linkedin.com/posts/prajwal-tomar-9472081a5_claude-code-antigravity-is-the-most-slept-on-activity-7428808594835558400-pui4
**Fuentes Primarias**: Google Codelabs, Google Cloud Blog, Bind AI, XDA Developers, npm (antigravity-claude-proxy)
**Tipo**: IDE / Plataforma de Desarrollo
**Evaluado**: 16 de febrero de 2026
**Puntuación**: 3/5 (PERTINENTE — complemento útil)

---

## Resumen Ejecutivo

Google Antigravity es un **IDE agent-first** (fork de VS Code) lanzado a finales de 2025 que cambia el desarrollo del paradigma tradicional de edición de código a flujos de trabajo autónomos impulsados por agentes. Representa una filosofía fundamentalmente diferente de Claude Code: máxima autonomía del agente vs control explícito del desarrollador.

**Por qué 3/5**: No es una integración directa con Claude Code, pero es un actor significativo del ecosistema que nuestra guía debería reconocer. El contraste filosófico (terminal-first vs agent-first) es educativo para los lectores que eligen su flujo de trabajo. El puente antigravity-claude-proxy crea una conexión concreta.

---

## Análisis de Contenido

### Datos Clave (Verificados)

1. **Arquitectura**: IDE agent-first (fork de VS Code) con tres superficies — Editor, Agent Manager, integración con Browser
2. **Multi-modelo**: Usa Gemini 3 Pro, Claude 4.5, Liquid AI simultáneamente para diferentes tareas
3. **Ecosistema de skills**: Repos comunitarios con 58 a 856+ skills (repos de GitHub verificados: rmyndharis/antigravity-skills, sickn33/antigravity-awesome-skills)
4. **Precios**: $20/mes (paquete) o $80-90/mes
5. **Puente con Claude**: Paquete npm `antigravity-claude-proxy` — servidor proxy que expone API compatible con Anthropic respaldada por Cloud Code de Antigravity

### Comparación de Filosofías

| Dimensión | Claude Code | Google Antigravity |
|-----------|-------------|-------------------|
| **Paradigma** | Terminal-first, nativo del CLI | Agent-first, nativo del IDE |
| **Control del desarrollador** | Aprobación explícita por edición | Mayor autonomía, los agentes actúan independientemente |
| **Modelo de contexto** | A nivel de codebase vía CLAUDE.md | Multi-superficie (editor + browser + terminal) |
| **CI/CD** | Nativo (headless, pipelines) | No maduro |
| **Perfil de riesgo** | Predecible, conservador | Mayor autonomía = mayor riesgo de sobrepaso |
| **Multi-agente** | Agent Teams (v2.1+) | Orquestación multi-agente integrada |
| **Skills** | `.claude/skills/` (frontmatter YAML) | Basado en directorios, formato diferente |
| **Precios** | Suscripción plan Max | $20-90/mes |

---

## Verificación de Datos

| Afirmación | Estado | Fuente |
|------------|--------|--------|
| Antigravity = fork de VS Code, agent-first | ✅ Verificado | Google Codelabs, Google Cloud Blog |
| Multi-modelo (Gemini + Claude + Liquid AI) | ✅ Verificado | Múltiples reseñas, Vertu, Emergent.sh |
| Precio de $20/mes | ✅ Verificado | Reseña de Vertu, múltiples fuentes |
| Ecosistema de skills (repos comunitarios) | ✅ Verificado | Repos de GitHub (rmyndharis, sickn33, Sounder25) |
| antigravity-claude-proxy existe | ✅ Verificado | Paquete npm, repositorio de GitHub (badrisnarayanan) |
| "50,000+ estrellas" (de publicación de LinkedIn) | ⚠️ No verificable | Probablemente se refiere al repo de Antigravity, no a skills |
| Benchmark de 32 min (vs 5-10 min Copilot) | ⚠️ Fuente única | Blog de addshore.com, no revisado por pares |
| Página oficial de comparación de Google | ✅ Verificado | cloud.google.com/blog (Antigravity vs Gemini CLI) |

---

## Análisis de Brechas

| Aspecto | Nuestra Guía | ¿Brecha? |
|---------|-------------|----------|
| Herramientas basadas en IDE (Cursor, Windsurf, Cline) | ✅ Sección 6 | No |
| IDEs agent-first (Antigravity) | ❌ No mencionado | **Sí** |
| Comparación Claude Code vs Antigravity | ❌ No cubierto | **Sí** |
| Puente antigravity-claude-proxy | ❌ No documentado | **Brecha menor** |
| Comparación de formatos de skills (SKILL.md vs skills AG) | ❌ No cubierto | **Brecha menor** |
| Concepto de orquestación multi-modelo | ✅ Parcialmente (Sección 8) | No |

---

## Recomendación de Integración

### Dónde

**Sección 6.1**: Nueva subsección después de la Sección 6 (Herramientas Basadas en IDE), antes de la Sección 7.

Título: `## 6.1 Google Antigravity (IDE Agent-First)`

### Qué Incluir

1. **Qué es** (3 líneas): IDE agent-first, fork de VS Code, orquestación multi-agente
2. **Comparación de filosofías**: Terminal-first vs agent-first (tabla)
3. **Herramienta puente**: Paquete npm antigravity-claude-proxy
4. **Compromisos**: Autonomía vs predictibilidad, madurez de CI/CD, carga cognitiva
5. **Cuándo considerarlo**: Vibe coding, prototipado rápido, flujos de trabajo no-CLI

### Qué NO Incluir

- Sin tutorial (fuera de alcance — documentamos Claude Code, no competidores)
- Sin guía de migración de skills (ecosistemas diferentes)
- Sin análisis profundo de precios (cambia demasiado rápido)

### Prioridad

**Media** — No es urgente, pero es una brecha real en la cobertura del ecosistema.

---

## Cuestionamiento (Technical-Writer)

- **Puntuación justificada**: 3/5 correcto. No 4/5 porque Antigravity es una herramienta separada, no una integración de Claude Code. No 2/5 porque el contraste filosófico es genuinamente educativo.
- **Riesgo de no integración**: Los lectores que comparan herramientas no encontrarán Antigravity en nuestra guía. La Matriz de Agentes de Codificación con IA (Sección 11) cubre parcialmente esto, pero carece de la comparación matizada que podemos proporcionar.
- **Puntuación ajustada**: 3/5 (sin cambios)

---

## Decisión

| Criterio | Valor |
|----------|-------|
| **Puntuación final** | 3/5 |
| **Acción** | Integrar como Sección 6.1 en ai-ecosystem.md |
| **Confianza** | Alta (múltiples fuentes primarias verificadas) |
| **Prioridad** | Media |
