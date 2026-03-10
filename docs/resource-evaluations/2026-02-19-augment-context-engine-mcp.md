# Evaluación: Augment Code - Context Engine MCP

**Fecha**: 2026-02-19
**Evaluador**: Claude Sonnet 4.6
**Tipo de fuente**: Página de producto (herramienta comercial)
**URL**: https://www.augmentcode.com/product/context-engine-mcp
**Veredicto**: PERTINENTE (Puntuación: 3/5)

---

## Resumen de contenido

Augment Code lanzó su Context Engine como un MCP server independiente el 6 de febrero de 2026. Proporciona búsqueda semántica de código para cualquier agente de codificación compatible con MCP (Claude Code, Cursor, Zed, Kilo Code, Roo Code, GitHub Copilot).

**Puntos clave**:

1. **Qué hace**: MCP de búsqueda semántica alojado en la nube que indexa codebases (a través de repos, docs, wikis) y proporciona contexto a agentes de IA vía protocolo MCP. Indexa hasta 400,000-500,000 archivos usando grafos de dependencias semánticas.

2. **Claims de benchmark**: Probado en 300 pull requests de Elasticsearch (900 intentos con 3 prompts cada uno). Resultados:
   - Claude Code + Opus 4.5: +80% de mejora en calidad
   - Cursor + Opus 4.5: +71% de mejora (completitud +60%, corrección +5x)
   - Cursor + Composer-1: +30% de mejora

3. **Eficiencia**: Requiere menos llamadas a herramientas y turnos de conversación; reduce el uso de tokens vs línea base sin context engine.

4. **Arquitectura**: Alojado en la nube (no local), indexación en tiempo real, conectores multi-fuente (GitHub, GitLab, Bitbucket).

5. **Precios**: Basado en créditos ($20/mes Indie = 40,000 créditos, $50/mes Developer = 600 mensajes). 1,000 solicitudes gratuitas durante el período de lanzamiento (hasta febrero 2026, ahora expirado).

---

## Resultados de verificación de hechos

| Claim | Fuente | Veredicto |
|-------|--------|-----------|
| **"+80% de mejora en calidad" (Claude Code + Opus 4.5)** | Blog de Augment, confirmado por búsqueda en Perplexity | ✅ CONFIRMADO — pero nota: publicado por el propio Augment, sin replicación independiente |
| **"300 PRs de Elasticsearch, 900 intentos"** | Blog de Augment | ✅ PLAUSIBLE — la metodología al menos está descrita, a diferencia de muchos claims de competidores |
| **"2x más rápido en completación de tareas"** | Solo página de producto | ⚠️ NO VERIFICADO — no respaldado por los datos de benchmark citados; aparece solo en texto de marketing |
| **"Funciona con Claude Code, Cursor, Zed..."** | Página de producto, confirmado | ✅ CONFIRMADO — compatibilidad MCP estándar |
| **"Indexación de 400,000-500,000 archivos"** | Página de comparación de Augment | ✅ CONFIRMADO vía Perplexity |
| **Modelo citado: "Claude Opus 4.6"** | Página de producto | ⚠️ DISCREPANCIA — Las fuentes de Perplexity + blog de Augment dicen consistentemente "Claude Opus 4.5". La página de producto parece haber sido actualizada después del benchmark original. El benchmark subyacente usó Opus 4.5. |

### Correcciones factuales

**Discrepancia de versión del modelo**: La página de producto hace referencia a "Claude Opus 4.6" pero la publicación original del blog del benchmark (6 de febrero de 2026) y todas las fuentes secundarias hacen referencia a "Claude Opus 4.5". La página de producto probablemente fue actualizada para reflejar el modelo actual después de que se realizó el benchmark. Es una inconsistencia menor pero notable — la cifra del 80% proviene de pruebas con Opus 4.5.

**Claim de "2x más rápido"**: Este número específico aparece en texto de marketing en la página de producto pero no está directamente respaldado por los datos del benchmark de Elasticsearch. El benchmark mide dimensiones de calidad (corrección, completitud, mejores prácticas, reutilización de código, documentación) — no velocidad de completación de tareas. Tratar como no verificado.

---

## Análisis de brechas: Lo que la guía ya cubre

La guía tiene buena cobertura del espacio de MCP de búsqueda semántica de código:

| Aspecto | Cobertura de la guía | Augment Context Engine |
|---------|---------------------|----------------------|
| **MCP de búsqueda semántica** | grepai (completamente documentado, Sección: Code Search & Analysis) | Mismo caso de uso, alojado en la nube |
| **Trade-off local vs nube** | grepai = local/privado documentado explícitamente | Augment = alojado en la nube, sin opción local |
| **Análisis de call graph** | grepai: herramientas callers/callees/graph | No mencionado en el producto de Augment |
| **Setup y configuración** | Guía completa de instalación para grepai | Instalar vía config MCP |
| **Eficiencia de tokens** | grepai: ~4K tokens vs 15K fuerza bruta | Augment: "menos llamadas a herramientas" (no cuantificado) |
| **Datos de benchmark** | Ninguno para grepai | 300 PRs, 3 dimensiones, ganancias porcentuales específicas |
| **Soporte multi-repo** | No en grepai | Sí — conectores GitHub, GitLab, Bitbucket |
| **Precios/costo** | grepai = gratuito, local | Augment = suscripción de $20+/mes |
| **Privacidad** | grepai = completamente local ("ningún dato sale de tu máquina") | Augment = alojado en la nube, datos enviados a Augment |

**Brecha identificada**: La sección Code Search & Analysis de la guía documenta solo grepai (1 servidor). La introducción de la sección no discute el trade-off nube vs local para MCPs de búsqueda semántica, ni reconoce alternativas comerciales/en la nube como Augment. Los usuarios que quieren una solución gestionada multi-repo con resultados de benchmark comprobados no tienen orientación.

**Brecha secundaria**: El benchmark de Augment es el dato publicado más concreto comparando provisión de contexto semántico a agentes de codificación IA. La guía no cita benchmarks equivalentes de mejora de calidad para grepai.

---

## Puntuación

### Puntuación: **3/5** (Pertinente - complemento útil)

| Criterio | Puntuación | Justificación |
|----------|-----------|---------------|
| **Credibilidad de la fuente** | 3/5 | Página de producto comercial. Metodología de benchmark descrita (300 PRs) pero auto-publicada. Sin replicación independiente. |
| **Precisión factual** | 3/5 | Claim central del benchmark confirmado vía Perplexity. Discrepancia menor de versión del modelo. Claim de "2x más rápido" no verificado. |
| **Oportunidad** | 5/5 | GA lanzado el 6 de febrero de 2026 — evaluado el 19 de febrero de 2026. Actual. |
| **Valor práctico** | 3/5 | Llena una brecha real: MCP de búsqueda semántica en la nube/gestionado para usuarios que no quieren setup local de Ollama |
| **Novedad** | 3/5 | Misma categoría que grepai (ya en la guía), pero modelo de despliegue diferente + datos de benchmark genuinamente nuevos |
| **Completitud** | 3/5 | Metodología de benchmark descrita, pero métricas de calidad no reproducidas públicamente; precios requieren página separada |

**Promedio ponderado**: (3+3+5+3+3+3)/6 = **3.3/5** → redondeado a **3/5**

---

## Análisis comparativo: Augment vs Grepai vs cobertura actual de la guía

| Dimensión | Grepai (en la guía) | Augment Context Engine | Mejor para la guía |
|-----------|---------------------|----------------------|-------------------|
| **Privacidad** | Solo local, cero nube | Alojado en la nube | Grepai para usuarios conscientes de la privacidad |
| **Fricción de setup** | Alta (Ollama + nomic-embed-text + grepai init) | Baja (config MCP + registro de cuenta) | Augment para facilidad |
| **Multi-repo** | Un proyecto a la vez | Cross-repo, cross-wiki | Augment para organizaciones grandes |
| **Costo** | Gratuito | $20+/mes | Grepai |
| **Call graph** | Completo (callers/callees/graph) | No documentado | Grepai |
| **Evidencia de benchmark** | Ninguna publicada | 80% mejora en calidad (auto-publicado) | Augment |
| **Independencia** | Open source (MIT) | Propietario, vendor lock-in | Grepai |

**Hallazgo clave**: Estas son herramientas genuinamente diferentes que sirven a usuarios diferentes. Grepai = privacidad primero, gratuito, local, con call graphs. Augment = gestionado, pago, nube, multi-repo, con datos de benchmark. La guía actualmente presenta grepai como la única opción en esta categoría — eso es una imagen incompleta.

---

## Recomendación de integración

Puntuación 3/5 — integrar como alternativa documentada.

**Acción recomendada**: Agregar Augment Context Engine MCP como entrada secundaria en la sección Code Search & Analysis de `mcp-servers-ecosystem.md`, posicionada explícitamente como "la alternativa en la nube/gestionada a grepai".

**Qué incluir**:
1. Descripción breve de la herramienta y su diferenciación (nube, multi-repo, gestionada)
2. Referencia al benchmark de Elasticsearch (con salvedad: auto-publicado, Opus 4.5)
3. Advertencia de privacidad: datos enviados a la nube de Augment
4. Nota de precios: suscripción basada en créditos requerida
5. Enlace: https://www.augmentcode.com/product/context-engine-mcp

**Lo que explícitamente NO hacer**:
- No presentar los números de marketing del 80% o "2x más rápido" como hechos sin salvedad
- No desplazar a grepai como recomendación principal (grepai sigue siendo mejor para privacidad, costo y análisis de call graph)
- No expandir esto a una sección completa — es una mención como alternativa, no una recomendación principal

**Ubicación sugerida** en `mcp-servers-ecosystem.md` después de la sección existente de grepai:

```markdown
#### Augment Context Engine MCP

**Alternativa comercial** para usuarios que prefieren un servicio gestionado en la nube en lugar de setup local con Ollama.
Indexa a través de múltiples repos, wikis y fuentes de documentación vía conectores de GitHub/GitLab/Bitbucket.

**Trade-offs vs grepai**:
- Pro: Sin setup local, soporte multi-repo, indexación gestionada
- Contra: Alojado en la nube (los datos salen de tu máquina), suscripción paga ($20+/mes), sin análisis de call graph

**Benchmark**: Augment reporta 80% de mejora en calidad en un dataset de prueba de 300 PRs de Elasticsearch
(benchmark auto-publicado, Claude Opus 4.5, febrero 2026).

**Setup**: https://app.augmentcode.com/mcp/configuration
**Docs**: https://www.augmentcode.com/product/context-engine-mcp
```

---

## Decisión final

- **Puntuación**: **3/5** (Pertinente - integrar como alternativa secundaria)
- **Acción**: APROBADO para integración mínima en `mcp-servers-ecosystem.md`
- **Confianza**: Alta
- **Prioridad**: Baja — no urgente, pero útil para evitar la impresión de que grepai es la única opción

### ¿Por qué NO una puntuación más alta?

- No es un concepto nuevo: misma categoría que grepai, ya bien cubierto
- Benchmarks auto-publicados sin replicación independiente
- Solo nube = no es una opción para ningún entorno sensible a la privacidad
- La audiencia principal de la guía (desarrolladores usando Claude Code CLI) probablemente prefiere herramientas locales/gratuitas sobre suscripciones gestionadas

---

**Evaluación completada**: 2026-02-19
**Resultado**: Puntuación 3/5. Complemento útil para documentar como alternativa en la nube a grepai. Integrar con salvedades claras de privacidad/costo, sin desplazamiento de la recomendación principal de grepai.
