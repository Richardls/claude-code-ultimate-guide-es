# Evaluación de Recurso #072 — Rippletide: AI Reliability Platform

**Fuente:** [Rippletide Documentation](https://rippletide.com) / [llms-full.txt](https://rippletide.com/llms-full.txt)
**Tipo:** Documentación oficial — plataforma SaaS (eval, memoria persistente, razonamiento determinista)
**Evaluado:** 2026-02-28

---

## Resumen del contenido

Rippletide es una plataforma de fiabilidad de IA articulada en torno a tres pilares:

1. **Eval** — Detección de alucinaciones, CLI instalable vía `npx rippletide`, integración CI/CD, knowledge sources (archivos locales, Pinecone, PostgreSQL)
2. **Context Graph** — Memoria persistente cross-session expuesta vía MCP server (7 herramientas, 4 recursos), compatible con Claude Code, Claude Desktop, Cursor y VS Code
3. **Decision Runtime** — Razonamiento determinista vía hypergraph (Q&A estructurados, tags, acciones, state predicates), claim interno: "<1% de alucinaciones"

**Puntos de integración con Claude Code:**
- Config `.mcp.json` documentada para conectar el MCP server de Rippletide
- Self-hosted posible (Node.js >= 18, despliegue Railway one-click)
- Integración con LangChain (drop-in LLM)
- Conector Amazon Bedrock disponible

---

## Puntuación de pertinencia

| Puntuación | Significado |
|------------|-------------|
| 5 | Esencial — Brecha mayor en la guía |
| 4 | Muy pertinente — Mejora significativa |
| 3 | Pertinente — Complemento útil |
| **2** | **Marginal — Info secundaria** |
| 1 | Fuera de alcance — No pertinente |

**Puntuación final: 2/5**

**Justificación:** Rippletide cubre un caso de uso real (memoria persistente cross-session vía MCP) pero sigue siendo un producto SaaS de terceros sin adopción comunitaria visible. La guía ya documenta los MCP servers en detalle y lista los patrones de integración. Rippletide sería como mucho una mención en una lista de servidores MCP de terceros disponibles, no un tema por separado. Claims de rendimiento no verificables ("<1% alucinaciones", "85% → 96% tasa de resolución") sin metodología publicada. Precios no documentados. Sin GitHub stars ni métricas de Discord mencionadas.

---

## Comparativo

| Aspecto | Este recurso | Nuestra guía |
|---------|-------------|--------------|
| MCP server para memoria persistente | ✅ Documentado (7 herramientas, 4 resources) | ✅ Patrón MCP cubierto, servidores de terceros listados |
| Config `.mcp.json` para Claude Code | ✅ Ejemplo documentado | ✅ Documentado extensamente |
| Eval de alucinaciones + CI/CD | ✅ CLI npm + pipeline | ❌ Ausente (testing de outputs de LLM no cubierto) |
| Self-hosted AI reliability | ✅ Railway one-click | ❌ No cubierto |
| Claims de rendimiento verificables | ❌ Marketing sin metodología | ✅ Estadísticas documentadas con fuentes |
| Adopción / comunidad | ❌ Ninguna métrica | ✅ Recursos con engagement medible |

---

## Recomendaciones

**Acción: No integrar (puntuación 2 = mención mínima o solo monitoreo)**

1. **Por qué no hay integración directa**: La guía ya cubre los MCP servers y los patrones de integración. Agregar Rippletide no aportaría valor neto respecto al contenido existente — sería una lista de servidores de terceros, no un concepto enseñable
2. **Excepción posible**: Si Rippletide gana en adopción y publica benchmarks verificables, el ángulo "eval CLI para CI/CD" (pilar 1) se vuelve pertinente para la sección de testing/calidad de la guía
3. **Punto positivo a retener**: El `llms.txt` de Rippletide es un buen ejemplo de documentación estructurada para consumo por LLM, pertinente para la sección machine-readable de la guía

**Lo que NO se debe hacer:**
- No citar los claims de rendimiento sin fuente verificable
- No crear una sección dedicada a plataformas de fiabilidad de IA de terceros (demasiado amplio, fuera del alcance)

---

## Cuestionamiento (technical-writer)

**Puntuación inicial propuesta:** 2/5
**Puntuación después del cuestionamiento:** 2/5 (mantenida)

**Argumentos para aumentar la puntuación:**

1. **MCP server nativo** — Rippletide expone un verdadero MCP server con 7 herramientas documentadas, compatible con Claude Code. Es concreto, no solo marketing
2. **Eval CLI único** — `npx rippletide` para detectar alucinaciones en CI/CD es un caso de uso ausente de la guía. Brecha real
3. **llms.txt ejemplar** — Documentación estructurada para consumo por LLM, valor para la sección machine-readable

**Por qué la puntuación se mantiene en 2/5:**

- El ángulo MCP está cubierto: la guía documenta los patrones MCP, no los servidores individuales. Listar Rippletide en una lista de servidores de terceros no aporta contenido enseñable
- El ángulo eval CI/CD es potencialmente interesante pero la fuente es el marketing de un producto comercial sin validación externa. Citar un claim de "<1% alucinaciones" sin metodología publicada sería un error factual por asociación
- El llms.txt puede anotarse como ejemplo de buena práctica, pero es una mención marginal en una sección existente, no un contenido nuevo

**Crítica constructiva:**
> "El ángulo eval CLI es la única brecha real. Pero basar una sección de la guía en los claims de marketing de un SaaS sin tracción visible sería un error. Si Rippletide publica benchmarks o alcanza una adopción medible, reevaluar."

---

## Verificación de hechos

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| MCP server con 7 herramientas y 4 resources | ✅ | llms-full.txt (lista explícita) |
| Config `.mcp.json` documentada | ✅ | llms-full.txt (ejemplo de config) |
| CLI vía `npx rippletide` | ✅ | llms-full.txt (instrucciones de setup) |
| Compatible con Claude Code, Desktop, Cursor, VS Code | ✅ | llms-full.txt (lista de clientes) |
| Self-hosted Node.js >= 18 + Railway | ✅ | llms-full.txt (sección self-hosting) |
| LangChain drop-in + Amazon Bedrock | ✅ | llms-full.txt (integraciones) |
| "<1% alucinaciones" | ⚠️ | Claim interno, ninguna metodología publicada |
| "85% → 96% tasa de resolución" | ⚠️ | Claim interno, contexto no especificado |
| Precios documentados | ❌ | Ausente del llms-full.txt |
| GitHub stars / métricas de Discord | ❌ | No mencionados |

---

## Decisión final

- **Puntuación final**: 2/5
- **Acción**: Solo monitoreo — mención mínima posible si Rippletide gana tracción o publica benchmarks
- **Confianza**: Alta (verificación de hechos completa, claims no verificables claramente identificados)
- **Única integración justificable**: Nota en la sección machine-readable/llms.txt de la guía citando a Rippletide como ejemplo de documentación bien estructurada para consumo por LLM
