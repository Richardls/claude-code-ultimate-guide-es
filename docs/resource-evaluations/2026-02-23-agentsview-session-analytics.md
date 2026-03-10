# Evaluación de Recurso: AgentsView — Analítica Local de Sesiones para Claude Code

**Evaluado**: 2026-02-23
**Evaluador**: Claude Sonnet 4.6 + desafío de agente technical-writer
**Guía objetivo**: Claude Code Ultimate Guide

---

## Resumen Ejecutivo

**Recurso**: AgentsView — App web local para explorar, buscar y analizar sesiones de codificación con IA
**URL**: https://www.agentsview.io/
**GitHub**: https://github.com/wesm/agentsview
**Autor**: Wes McKinney (creador de pandas)

**Puntuación inicial**: 4/5
**Puntuación desafiada**: 3/5
**Puntuación final**: **3/5 (Relevante — Complemento útil)**

**Decisión**: **Integrar en `guide/observability.md` (sección External Monitoring Tools). Referencia cruzada en `guide/third-party-tools.md` (Session Management).** Esperar 2-4 semanas para que la adopción se consolide antes de publicar (objetivo: ~200+ stars).

---

## Resumen del Recurso

**Tipo**: Aplicación web local-first (Go + Svelte 5 + SQLite FTS5)

**Puntos clave**:
1. **Búsqueda de texto completo** a lo largo de meses de sesiones vía SQLite FTS5 — encuentra discusiones específicas al instante
2. **Analítica de uso**: heatmaps de actividad, métricas de velocidad, desgloses de uso de herramientas, estadísticas por proyecto
3. **Monitoreo en tiempo real**: observa directorios de sesión vía Server-Sent Events, transmite mensajes en vivo
4. **Soporte multi-CLI**: Claude Code + Codex + Gemini CLI (único en el espacio)
5. **Local-first**: binario Go único, licencia MIT, sin cuentas, sin nube; exportación de sesiones como HTML o GitHub Gist

**Stack técnico**:
- Backend: Go (56.8% del codebase)
- Frontend: Svelte 5 + Vite + TypeScript
- Almacenamiento: SQLite con búsqueda de texto completo FTS5
- Tiempo real: Server-Sent Events (servidor web embebido)

---

## Puntuación: 3/5

**Justificación**: Brecha real en la guía — ninguna herramienta documentada existente combina búsqueda de texto completo + analítica visual (heatmaps, velocidad) en una UI web local.

- `claude-code-viewer`: visor de sesiones básico, sin búsqueda, sin analítica
- `session-search.sh`: solo búsqueda CLI, cero UI, sin analítica
- `ccboard`: dashboard centrado en costos, búsqueda de texto completo no confirmada

AgentsView llena esta brecha. Sin embargo, el repositorio fue creado el 19 de febrero de 2026 (4 días antes de esta evaluación), tiene 49 stars y solo 2 contribuidores. Demasiado reciente para un 4/5 (Alto Valor) sin adopción establecida. La credibilidad de Wes McKinney (creador de pandas) es una señal positiva fuerte.

---

## Análisis Comparativo

| Feature | AgentsView | Guía (actual) |
|---------|-----------|---------------|
| Búsqueda de texto completo en sesiones | ✅ SQLite FTS5 | ⚠️ Solo CLI (`session-search.sh`) |
| Heatmaps de actividad | ✅ Sí | ❌ Faltante |
| Métricas de velocidad | ✅ Sí | ❌ Faltante |
| Desglose de uso de herramientas | ✅ Sí | ⚠️ Parcial (ccboard) |
| UI web local | ✅ Servidor Go embebido | ⚠️ claude-code-viewer (solo visor) |
| Monitoreo en tiempo real | ✅ SSE | ⚠️ claude-code-viewer (SSE también) |
| Soporte multi-CLI | ✅ Claude + Codex + Gemini | ❌ Solo Claude Code |
| Seguimiento de costos | ❌ No mencionado | ✅ ccusage, ccboard |
| Replay/rebobinado de sesión | ❌ No | ✅ CLI completa |
| Navegación por teclado | ✅ Atajos estilo Vim | N/A |

**Distinción vs ccboard**: ccboard = centrado en costos con vista de sesión. AgentsView = centrado en analítica de comportamiento con búsqueda FTS. Caso de uso primario diferente, ~40% de superposición de features.

---

## Recomendaciones de Integración

### Primaria: `guide/observability.md` — External Monitoring Tools

Agregar fila a la tabla comparativa (después de ccboard):

```markdown
| **AgentsView** | Local web app | FTS search + activity heatmaps + velocity metrics + real-time monitoring. Multi-CLI (Claude/Codex/Gemini). No cost tracking. | `github.com/wesm/agentsview` |
```

Agregar a la Guía de Decisión:
```
Want search + visual analytics in one local UI?  → AgentsView
```

### Secundaria: `guide/third-party-tools.md` — Session Management

Agregar entrada corta después de `claude-code-viewer` con diferenciación explícita:

| Herramienta | Enfoque | Búsqueda | Analítica |
|-------------|---------|----------|-----------|
| claude-code-viewer | Visor UI | No | No |
| AgentsView | Búsqueda + analítica | ✅ FTS5 | ✅ Heatmaps, velocidad |
| session-search.sh | Búsqueda CLI | ✅ Rápida | No |

### Prioridad

**Baja-Media** — Integrar en 2-4 semanas una vez que el repo alcance ~200 stars. La brecha es real pero no crítica; los usuarios actualmente pueden combinar session-search.sh (CLI) + ccboard (estadísticas).

---

## Desafío (technical-writer)

El agente de desafío recomendó **3/5** (vs 4/5 inicial) por las siguientes razones:

1. **Puntuación**: 4/5 requiere señales de adopción verificables. El repo tiene 4 días, 49 stars → 3/5 correcto.
2. **Ubicación corregida**: `observability.md` (analítica/monitoreo) es la ubicación correcta, no `third-party-tools.md`. La guía establece explícitamente que third-party-tools.md "is not DIY monitoring scripts (see Observability)". AgentsView es un dashboard de analítica.
3. **Superposición con ccboard**: Más significativa de lo evaluado inicialmente. Se debe documentar la distinción explícitamente: ccboard = costo + vista de sesión; AgentsView = búsqueda FTS + analítica de comportamiento.
4. **Faltante en la evaluación inicial**: Tipo de modelo (ahora confirmado MIT open source), stack exacto (confirmado Go, no Rust), la afirmación "nothing leaves your machine" es marketing (no auditado vía análisis de tráfico).

**Adoptado**: Puntuación ajustada a 3/5. Ubicación cambiada a `observability.md`.

---

## Verificación de Hechos

| Afirmación | Verificada | Fuente |
|-----------|-----------|--------|
| Autor = Wes McKinney | ✅ | github.com/wesm/agentsview |
| Licencia MIT, open source | ✅ | Repo de GitHub |
| Stack Go + Svelte 5 + SQLite FTS5 | ✅ | GitHub (56.8% Go) |
| Búsqueda de texto completo vía SQLite | ✅ | README + codebase |
| Heatmaps de actividad | ✅ | Documentación de agentsview.io |
| Tiempo real vía SSE | ✅ | Descripción de GitHub |
| Multi-agente: Claude + Codex + Gemini | ✅ | README de GitHub |
| Binario único, local-first | ✅ | agentsview.io |
| "Nothing leaves your machine" | ⚠️ | Afirmación de marketing — creíble dada la arquitectura, pero no verificada vía análisis de tráfico |
| 49 stars, creado 19 feb 2026 | ✅ | GitHub (verificado 23 feb 2026) |
| v0.3.2, 7 releases en 4 días | ✅ | GitHub Releases |
| Exportación de sesión HTML/GitHub Gist | ✅ | README de GitHub |

**Corrección**: El WebFetch inicial describía un "Rust backend" — incorrecto. GitHub muestra Go (56.8%). Corregido.

**Nota sobre el post de LinkedIn**: https://www.linkedin.com/posts/wesmckinn_agentsview-activity-7431693909841309696-paBN — no se pudo consultar (requiere autenticación). No incluido en la puntuación.

---

## Decisión Final

- **Puntuación final**: **3/5**
- **Acción**: **Integrar** — `observability.md` + mención en `third-party-tools.md`
- **Plazo**: 2-4 semanas (esperar a que el repo alcance ~200+ stars)
- **Confianza**: **Media** — brecha real confirmada, herramienta verificada funcional, pero adopción demasiado reciente para alta confianza. La credibilidad de Wes McKinney (pandas) es una señal positiva fuerte.
