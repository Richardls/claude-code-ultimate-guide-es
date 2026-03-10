# Evaluación: Simone Ruggiero - Ahorro de tokens con qmd (Medium)

**Fecha**: 2026-02-14
**Evaluador**: Claude Opus 4.6
**Tipo de fuente**: Artículo de Medium (promoción de herramienta)
**Veredicto**: ⚠️ **MARGINAL** (Puntuación: 2/5)

---

## Resumen

Simone Ruggiero (1 de febrero de 2026) promueve **qmd** (github.com/tobi/qmd), un indexador local de documentos expuesto como MCP server para Claude Code. Claim principal: "95% de ahorro de tokens" reemplazando Glob/Grep/Read con búsquedas semánticas indexadas. La herramienta indexa codebases localmente y sirve resultados vía MCP, permitiendo a Claude Code consultar un índice en lugar de leer archivos sin procesar.

**Claim clave**: Reemplazar las operaciones nativas de archivo de Claude Code con búsquedas indexadas para reducir el consumo de tokens en ~95%.

**Fuente**: [Artículo en Medium](https://medium.com/@simone.ruggiero92) (URL exacta de febrero 2026)

---

## Resumen de contenido

**Puntos principales**:
- **qmd** es un indexador local de documentos de Tobi Lutke (CEO de Shopify)
- Expone un servidor Model Context Protocol (MCP) para Claude Code
- Declara 95% de ahorro de tokens en operaciones de exploración de archivos
- Escenario de cálculo de tokens: archivo de 500 líneas = ~10K tokens vía Read → qmd retorna ~500 tokens (resumen/fragmentos)
- Posiciona qmd como reemplazo del workflow Glob + Grep + Read
- Setup: `qmd index .` luego configurar como MCP server en los ajustes de Claude Code

---

## Resultados de verificación de hechos

| Claim | Verificado | Veredicto |
|-------|-----------|-----------|
| **"95% de ahorro de tokens"** | ⚠️ NO VERIFICABLE | Sin metodología de benchmark, sin prueba reproducible. El porcentaje depende completamente del tipo de consulta, tamaño del codebase y qué significa "ahorro" (¿tokens de entrada? ¿salida? ¿ambos?) |
| **"qmd de Tobi Lutke"** | ✅ CIERTO | github.com/tobi/qmd existe, creado por Tobi Lutke (Shopify) |
| **"MCP server para Claude Code"** | ✅ CIERTO | qmd sí expone una interfaz MCP |
| **"500 líneas = 10K tokens"** | ⚠️ ENGAÑOSO | Asume que cada lectura de archivo envía el contenido completo. Claude Code ya tiene gestión inteligente de contexto y no lee archivos completos indiscriminadamente |
| **"Reemplaza Glob/Grep/Read"** | ⚠️ SIMPLIFICADO EN EXCESO | La búsqueda semántica complementa pero no reemplaza la coincidencia exacta de patrones (Grep) ni el descubrimiento de archivos (Glob) |

### Correcciones factuales

**Problema mayor**: El claim del 95% asume un caso base del peor escenario (leer archivos completos sin procesar) y lo compara contra el mejor caso de recuperación indexada. Los ahorros reales dependen de:
1. Si Claude Code habría leído el archivo completo de todos modos (frecuentemente lee rangos específicos de líneas)
2. Si el índice semántico retorna los fragmentos correctos (la precisión importa)
3. Si la consulta requiere coincidencia exacta (donde Grep es superior)

**Contexto faltante**: El artículo no menciona que Claude Code ya optimiza el uso de tokens mediante:
- Lecturas por rango de líneas (parámetros offset + limit)
- Búsquedas dirigidas con Grep (retorna solo líneas coincidentes)
- Patrón reference.yaml (índice machine-readable, ~2K tokens)

---

## Puntuación y decisión

### Puntuación: **2/5** (Marginal)

**Tabla de puntuación**:

| Criterio | Puntuación | Justificación |
|----------|-----------|---------------|
| **Credibilidad de la fuente** | 2/5 | Artículo de Medium, el autor no tiene experiencia establecida en Claude Code. La herramienta en sí es de un autor creíble (Tobi Lutke) pero el artículo es promocional |
| **Precisión factual** | 2/5 | Claim central (95%) no verificable, comparación de línea base engañosa, falta contexto sobre optimizaciones existentes |
| **Oportunidad** | 3/5 | Reciente (febrero 2026), el ecosistema MCP es un tema activo |
| **Valor práctico** | 2/5 | Concepto válido (indexación semántica) pero ya cubierto por herramientas existentes (grepai MCP) |
| **Novedad** | 2/5 | Búsqueda semántica de código por MCP ya existe (grepai), patrón reference.yaml ya documentado |
| **Completitud** | 1/5 | Sin benchmarks, sin comparación con alternativas, sin discusión de trade-offs o limitaciones |

**Promedio ponderado**: (2+2+3+2+2+1)/6 = **2.0/5**

---

## Análisis comparativo

| Aspecto | qmd | grepai (MCP) | reference.yaml |
|---------|-----|-------------|----------------|
| **Tipo** | Indexador local + MCP | Búsqueda semántica MCP | Índice YAML estático |
| **Setup** | `qmd index .` + config MCP | Config de MCP server | Mantenimiento manual |
| **Tipo de búsqueda** | Semántica (embeddings) | Semántica (embeddings) | Búsqueda clave-valor |
| **Costo de tokens** | ~500 tokens/consulta (declarado) | ~500 tokens/consulta | ~2K tokens (carga completa) |
| **Coincidencia exacta** | No (solo semántica) | No (solo semántica) | No (claves manuales) |
| **Frescura** | Requiere re-indexación | Auto-indexado | Actualizaciones manuales |
| **¿Ya está en la guía?** | No | No (pero usado en este proyecto) | Sí (patrón documentado) |
| **Valor único** | Ninguno sobre grepai | Rastreo de callgraph, callers/callees | Curado por humanos, cero dependencias |

**Hallazgo clave**: qmd y grepai resuelven el mismo problema (búsqueda semántica de código vía MCP). Para usuarios que ya usan grepai, qmd no agrega valor. Para usuarios sin ninguna de las dos herramientas, la guía ya documenta el patrón reference.yaml como alternativa ligera.

---

## Por qué NO integrar

1. **Ya cubierto**: Búsqueda semántica de código MCP = grepai (misma capacidad, ya disponible)
2. **Claims no verificables**: Claim de ahorro del 95% sin benchmark, sin metodología, sin prueba reproducible
3. **Línea base engañosa**: Compara contra el peor caso (lecturas completas de archivos) ignorando las optimizaciones existentes de Claude Code
4. **Sin contribución única**: No agrega nuevos conceptos más allá de "usa un indexador", que ya es un patrón conocido
5. **Tono promocional**: El artículo se lee como promoción de herramienta, no como análisis técnico

---

## Decisión final

- **Puntuación**: **2/5** (Marginal - No integrar)
- **Acción**: **NO APROBADO** - Sin integración, sin agregar a lista de seguimiento
- **Confianza**: **Alta** (concepto válido pero redundante con herramientas y patrones existentes)

### ¿Qué cambiaría esta puntuación?

- **Benchmarks independientes** comparando qmd vs grepai vs operaciones nativas de Claude Code → podría justificar una mención
- **Feature única** no disponible en grepai (por ejemplo, indexación cross-repo, consultas en lenguaje natural con contexto) → podría merecer evaluación
- **Señal de adopción** de la comunidad de Claude Code (múltiples profesionales reportando ahorros reales) → podría revisitarse

---

**Evaluación completada**: 2026-02-14
**Resultado**: Puntuación 2/5 rechazada. Concepto válido (la indexación semántica reduce tokens) pero ya cubierto por grepai MCP y patrón reference.yaml. Claim central (95% de ahorro) no verificable y usa línea base engañosa. Sin integración en la guía.
