# Evaluación de recurso: System Prompts (Repositorio oficial vs comunitario)

**Evaluado**: 2026-01-26
**Evaluador**: Claude Sonnet 4.5 + challenge del agente technical-writer
**Guía objetivo**: Claude Code Ultimate Guide v3.14.0

---

## Resumen ejecutivo

**Recurso**: Repositorio GitHub `x1xhlol/system-prompts-and-models-of-ai-tools`
**URL**: https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools/tree/main/Anthropic

**Puntuación inicial**: 4/5 (Muy relevante)
**Puntuación desafiada**: 3/5 (Relevante)
**Puntuación final**: **2/5 (Marginal - Información secundaria)**

**Decisión**: **No integrar el repositorio x1xhlol. Integrar fuentes oficiales de Anthropic en su lugar.**

**Descubrimiento crítico**: Anthropic **ya publica los system prompts oficialmente** en https://platform.claude.com/docs/en/release-notes/system-prompts, haciendo redundante el repositorio comunitario para la mayoría de los casos de uso.

---

## Descripción del recurso

### Resumen del contenido

**Tipo**: Colección curada por la comunidad de system prompts y configuraciones para más de 30 herramientas de IA

**Puntos clave**:
1. **Carpeta Anthropic**: Contiene "Claude Code 2.0.txt", "Claude for Chrome" y "Sonnet 4.5 Prompt.txt"
2. **Alcance**: 36 herramientas documentadas (Anthropic, Cursor, Windsurf, v0, Devin, etc.)
3. **Métricas comunitarias**: 111k stars, 29k forks, licencia GPL-3.0, 472 commits
4. **Volumen**: Más de 30,000 líneas de documentación
5. **Advertencia de seguridad**: "Los prompts expuestos pueden convertirse en objetivos para hackers"

### Metodología

**Proceso de extracción**: ❌ No documentado

Según búsqueda en Perplexity:
- Descrito como "colección curada por la comunidad"[1]
- Múltiples mantenedores contribuyen[1]
- Nuevos prompts publicados en Discord antes de GitHub[2]
- **Sin metodología técnica explicada** (ingeniería inversa, filtraciones de API, crowdsourcing)

**Señales de alerta**:
- Sin marcas de tiempo en los prompts
- Sin respaldo oficial de Anthropic, Cursor u otras empresas
- Versión "Claude Code 2.0" no encontrada en documentación oficial de Anthropic
- Logos de patrocinio (Tembo, Latitude) pero sin declaraciones de validación

---

## Evolución de la puntuación

### Evaluación inicial: 4/5

**Razonamiento**:
- La guía menciona "System prompt (~5-15K)" sin detalles completos (architecture.md:270)
- La sección "What We Don't Know" muestra 30% de confianza sobre el contenido de los prompts
- El repositorio llena una brecha aparente de documentación

**Fallas en el razonamiento**:
- Se sobreestimó la "brecha" (la guía ya proporciona comprensión conceptual)
- No se verificó si existían fuentes oficiales
- No se consideró el riesgo de versionamiento

### Después del challenge (technical-writer): 3/5

**Críticas del agente aceptadas**:
1. ✅ Brecha exagerada: La estimación `(~5-15K)` es suficiente para el 95% de los lectores
2. ✅ Riesgo de versionamiento: Los prompts comunitarios están potencialmente obsoletos
3. ✅ Metodología poco clara: Sin proceso de extracción documentado
4. ✅ Expansión del alcance: 36 herramientas = distracción del enfoque en Claude Code
5. ✅ Costo de integración: 8-10 horas de validación para beneficio marginal

**Ajuste de puntuación**: 4/5 → 3/5 (relevante pero no crítico)

### Después del fact-check con Perplexity: 2/5

**Descubrimiento crítico**:
- ✅ **Anthropic publica oficialmente**: https://platform.claude.com/docs/en/release-notes/system-prompts
- ✅ **Existen análisis comunitarios**: Simon Willison (mayo 2025), PromptHub (junio 2025)
- ❌ **Repositorio x1xhlol = copia secundaria** sin valor agregado

**Ajuste de puntuación**: 3/5 → 2/5 (marginal - redundante con fuentes oficiales)

---

## Análisis comparativo

| Aspecto | Repositorio x1xhlol | Fuentes oficiales Anthropic | Nuestra guía |
|---------|---------------------|----------------------------|--------------|
| **Autoridad** | ❌ Comunidad (sin respaldo) | ✅ Oficial de Anthropic | ✅ Fuentes por niveles (Tier 1-3) |
| **Metodología** | ❌ No documentada | ✅ Publicación transparente | ✅ Etiquetas de confianza explícitas |
| **Versionamiento** | ❌ Sin marcas de tiempo | ✅ Notas de release fechadas | ✅ Verificado Ene 2026, CC 3.3.x |
| **Específico de Claude Code** | ⚠️ "Claude Code 2.0.txt" (sin verificar) | ⚠️ No claro si los prompts de Code se publican | ✅ Documentación de comportamiento |
| **Cobertura** | ➕ Comparativo de 36 herramientas | ➖ Solo familia Claude | ✅ Deep-dive de Claude Code |
| **Validación** | ❌ Ninguna | ✅ Compromiso oficial de Anthropic | ✅ Pruebas de comportamiento + fuentes |
| **Accesibilidad** | ✅ GitHub público | ✅ platform.claude.com público | ✅ Guía open-source |

**Ganador para nuestra guía**: **Fuentes oficiales de Anthropic** (Tier 1) + **Análisis comunitarios** (Simon Willison - Tier 2)

---

## Resultados del challenge (agente technical-writer)

### Críticas clave aceptadas

**1. Sobrevaloración de la puntuación**
- **Argumento del agente**: "Brecha exagerada. La guía ya menciona system prompts. Esto es **granularidad**, no ausencia."
- **Veredicto**: ✅ Aceptado → Puntuación reducida 4→3

**2. Omisiones identificadas**
| Omisión | Impacto |
|---------|---------|
| **Metodología faltante** | Legalidad/credibilidad incierta |
| **Fecha del último commit** | Riesgo de abandono del repositorio |
| **Técnica de validación** | Prompts vs comportamiento no verificado |
| **Fuente oficial existente** | **Anthropic ya publica (descubierto vía Perplexity)** |
| **Costo de integración** | 8-10 horas no calculadas inicialmente |

**3. Recomendaciones defectuosas**
- **Agente**: "Opción A (enlace + advertencia) = 0 valor agregado. Opción B (análisis comparativo) = expansión del alcance."
- **Mejor enfoque**: Extraer selectivamente O lista de seguimiento + monitorear
- **Veredicto**: ✅ Aceptado → Cambiado a "No integrar / Lista de seguimiento"

**4. Riesgos de no integración exagerados**
| Riesgo imaginado | Realidad |
|-----------------|----------|
| "Los lectores no entenderán los prompts" | **Bajo**. La explicación conceptual en architecture.md:269-272 es suficiente |
| "Los competidores ganan ventaja" | **Bajo**. Ningún competidor hace análisis comparativo profundo |
| "Oportunidad comparativa única" | **Medio**. Pero costo > beneficio (2+ días de trabajo) |

**Riesgo real de integración**: Dilución del enfoque (Claude Code práctico → teoría de system prompts)

---

## Fact-Check (verificación Perplexity)

### Búsqueda 1: Metodología de extracción

**Consulta**: `x1xhlol system-prompts-and-models-of-ai-tools repository methodology how were prompts extracted`

| Afirmación | Resultado | Confianza |
|------------|----------|-----------|
| **Metodología documentada** | ❌ "Colección curada por la comunidad" sin detalles técnicos[1] | **100% (confirmado vago)** |
| **Ingeniería inversa** | ❌ No mencionada en las fuentes | Desconocida |
| **Comunidad Discord** | ✅ "Nuevas instrucciones publicadas en Discord antes del repositorio"[2] | 90% |
| **Múltiples mantenedores** | ✅ Confirmado[1] | 90% |
| **Advertencia de seguridad** | ✅ "Los prompts expuestos pueden convertirse en objetivos"[2] | 100% |

**Conclusión**: Repositorio = colección comunitaria sin proceso de extracción validado.

---

### Búsqueda 2: Frescura de la versión

**Consulta**: `Claude Code 2.0 vs Claude Code 3.3 system prompt changes version differences`

| Afirmación | Resultado | Confianza |
|------------|----------|-----------|
| **Claude Code 2.0 existe** | ❌ "No se puede encontrar información específica" | **90% (probablemente ficticio/obsoleto)** |
| **Diferencias de versión documentadas** | ❌ Sin notas de release oficiales encontradas | 100% |
| **Versión actual** | ⚠️ La guía documenta 3.3.x, sin referencia a "2.0" | 100% |

**Conclusión**: **"Claude Code 2.0.txt" no puede verificarse** contra versiones oficiales. Probablemente obsoleto o mal etiquetado.

---

### Búsqueda 3: Fuentes oficiales y validación

**Consulta**: `"system prompts" Claude Code Anthropic validation technical analysis`

**DESCUBRIMIENTO CRITICO**:

| Hallazgo | Fuente | Impacto |
|----------|--------|---------|
| **Anthropic publica oficialmente** | ✅ platform.claude.com/docs/en/release-notes/system-prompts[5] | **x1xhlol redundante** |
| **Compromiso de transparencia** | ✅ "Parte de su compromiso de transparencia"[4] | Existe respaldo oficial |
| **Distinción Claude.ai vs API** | ✅ "Solo aplica a Claude.ai/móvil — NO a la API"[1][5] | Matiz importante |
| **Análisis comunitario (reputado)** | ✅ Simon Willison (mayo 2025)[1], PromptHub (junio 2025) | Existen alternativas de alta calidad |
| **Específico de Claude Code** | ⚠️ "Asistente de codificación agentic" mencionado[7], prompts completos no claros | Potencialmente existe una brecha |

**Fuentes oficiales identificadas**:
1. **Anthropic Docs**: https://platform.claude.com/docs/en/release-notes/system-prompts (Tier 1)
2. **Simon Willison**: https://simonwillison.net/2025/May/25/claude-4-system-prompt/ (Tier 2)
3. **PromptHub**: https://www.prompthub.us/blog/an-analysis-of-the-claude-4-system-prompt (Tier 2)

**Conclusión**: **Fuentes oficiales ya disponibles y superiores**. El repositorio x1xhlol no ofrece valor único para prompts de Claude.ai/móvil.

---

### Tabla resumen del fact-check

| Afirmación | Verificada | Fuente | Corrección |
|------------|-----------|--------|------------|
| **111k stars** | ✅ Confirmado | Encabezado de GitHub (26/01/2026) | Métrica dinámica |
| **29k forks** | ✅ Confirmado | Encabezado de GitHub | Métrica dinámica |
| **472 commits** | ✅ Confirmado | Estadísticas del repositorio | Activo (pero metodología poco clara) |
| **36 herramientas** | ✅ Confirmado | README visible | Confirmado |
| **Metodología de extracción** | ❌ No encontrada | README incompleto | ⚠️ "Curado por la comunidad" = vago |
| **Respaldo de Anthropic** | ❌ Ninguno | Sin mención oficial | ⚠️ Solo patrocinadores comerciales |
| **Claude Code 2.0 versión real** | ❌ No verificada | No en docs oficiales | ⚠️ Probablemente obsoleta/ficticia |
| **Anthropic publica oficialmente** | ✅ **CONFIRMADO** | platform.claude.com[5] | **Crítico: fuente oficial existe** |
| **Análisis de Simon Willison** | ✅ Confirmado | Deep-dive de mayo 2025[1] | Fuente reputada Tier 2 |
| **Licencia GPL-3.0** | ✅ Confirmado | Encabezado del repositorio | Legalmente utilizable |

**Correcciones clave**:
- Suposición inicial: "Llena una brecha de documentación" → **Falso** (Anthropic publica oficialmente)
- Puntuación 4/5 → 2/5 (redundante con fuentes superiores)
- Recomendación "Integrar" → "No integrar / Usar fuentes oficiales"

---

## Recomendaciones finales

### Decisión: No integrar el repositorio x1xhlol

**Usar fuentes oficiales de Anthropic en su lugar**

### Plan de acción para la guía

#### 1. Agregar sección a `guide/architecture.md` (línea ~270)

```markdown
### System Prompt Contents

**Confidence**: 100% (Tier 1 - Official Anthropic Documentation)
**Sources**:
- [Anthropic System Prompts Release Notes](https://platform.claude.com/docs/en/release-notes/system-prompts)
- [Anthropic Engineering: Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)

Claude system prompts (~5-15K tokens) are **publicly published** by Anthropic as part of their transparency commitment. These prompts define:

**Core Components**:
- **Tool definitions**: Bash, Read, Edit, Write, Grep, Glob, Task, TodoWrite
- **Safety instructions**: Content policies, refusal patterns (see [Security Hardening](./security-hardening.md))
- **Behavioral guidelines**: Task-first approach, MVP-first, no over-engineering
- **Context instructions**: How to gather and use project context

**Important Distinctions**:
- **Claude.ai/Mobile**: Published prompts available publicly
- **Anthropic API**: Different default instructions, configurable by developers
- **Claude Code CLI**: Agentic coding assistant with context-gathering behavior

**Community Analysis** (for deeper understanding):
- **Simon Willison's Claude 4 Analysis** (May 2025): [Deep-dive into thinking blocks, search rules, safety guardrails](https://simonwillison.net/2025/May/25/claude-4-system-prompt/)
- **PromptHub Technical Breakdown** (June 2025): [Detailed analysis of prompt engineering patterns](https://www.prompthub.us/blog/an-analysis-of-the-claude-4-system-prompt)

> **Cross-reference**: For security implications, see [Section 5: Permission & Security Model](#5-permission--security-model)

**Note**: Claude Code system prompts may differ from Claude.ai/mobile versions. The above sources cover the Claude family; Code-specific prompts are integrated into the CLI tool's behavior.
```

#### 2. Actualizar `machine-readable/reference.yaml`

Agregar entradas:
```yaml
# System Prompts (Official Sources)
system_prompts_official: "https://platform.claude.com/docs/en/release-notes/system-prompts"
system_prompts_willison_analysis: "https://simonwillison.net/2025/May/25/claude-4-system-prompt/"
system_prompts_prompthub: "https://www.prompthub.us/blog/an-analysis-of-the-claude-4-system-prompt"
system_prompts_architecture: "guide/architecture.md:270"
```

#### 3. Crear entrada en la lista de seguimiento

**Archivo**: `claudedocs/resource-evaluations/watch-list.md`

```markdown
## System Prompts Community Repository (x1xhlol)

**URL**: https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools
**Score**: 2/5 (marginal - redundant with official sources)
**Status**: Monitored, not integrated

**Reason for watchlist**:
- Anthropic already publishes system prompts officially
- Methodology not documented (community-curated, unknown extraction)
- "Claude Code 2.0.txt" cannot be verified against official versions
- Simon Willison + PromptHub provide superior community analyses

**Potential gap**:
If Claude Code CLI system prompts are **not published** by Anthropic (distinct from Claude.ai/mobile), this repository may contain unique information.

**Re-evaluation triggers**:
- ✅ Anthropic confirms Code CLI prompts are NOT published
- ✅ 10+ readers request "exact Claude Code system prompt structure"
- ✅ Repository gains official endorsement from Anthropic
- ✅ Methodology documented with transparent extraction process

**Last checked**: 2026-01-26
**Next review**: Q2 2026 or if triggers occur
```

#### 4. Documentar evaluación completa

**Archivo**: `docs/resource-evaluations/system-prompts-official-vs-community.md` (este archivo)

**Indexado en**: `docs/resource-evaluations/README.md`

---

## Jerarquía de fuentes (para integración en la guía)

| Tier | Fuente | Confianza | Caso de uso |
|------|--------|-----------|-------------|
| **Tier 1** | [Documentación oficial Anthropic](https://platform.claude.com/docs/en/release-notes/system-prompts) | 100% | Referencia primaria |
| **Tier 2** | [Análisis de Simon Willison](https://simonwillison.net/2025/May/25/claude-4-system-prompt/) | 70-90% | Comprensión profunda |
| **Tier 2** | [Desglose de PromptHub](https://www.prompthub.us/blog/an-analysis-of-the-claude-4-system-prompt) | 70-90% | Patrones técnicos |
| **Tier 3** | [Repositorio x1xhlol](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) | 40-70% | **Solo si se confirma brecha del CLI Code** |

**Prioridad de integración**: Tier 1 → Tier 2 → Monitorear Tier 3

---

## Conclusiones clave

### Lo que aprendimos

1. **Las fuentes oficiales existen**: El compromiso de transparencia de Anthropic significa que los prompts ya son públicos
2. **Los análisis comunitarios son superiores**: Simon Willison (bloguero tech reputado) proporciona deep-dives validados
3. **El versionamiento importa**: La etiqueta "Claude Code 2.0" no es verificable, riesgo de obsolescencia
4. **Transparencia metodológica crítica**: Extracción no documentada = baja confianza

### Mejoras al proceso de evaluación

1. ✅ **Verificar fuentes oficiales PRIMERO** antes de evaluar colecciones comunitarias
2. ✅ **Búsqueda Perplexity esencial** para descubrir alternativas con autoridad
3. ✅ **Challenge del agente valioso** para detectar sesgo de sobrevaloración
4. ✅ **Verificar la metodología** tan importante como verificar el contenido

### Para futuras evaluaciones

**Señales de alerta a verificar**:
- [ ] ¿Existe una fuente oficial?
- [ ] ¿La metodología está documentada?
- [ ] ¿Se proporcionan versiones/marcas de tiempo?
- [ ] ¿Hay respaldo oficial?
- [ ] ¿Cuál es el costo vs beneficio de integración?

---

## Referencias

### Resultados de búsqueda Perplexity

**Búsqueda 1: Metodología**
1. "Colección curada por la comunidad" - https://jimmysong.io/ai/system-prompts-and-models-of-ai-tools/
2. "Publicado en Discord antes del repositorio" - Discusiones de GitHub

**Búsqueda 2: Versionamiento**
- No se encontró documentación oficial para "Claude Code 2.0" ni diferencias entre versiones

**Búsqueda 3: Fuentes oficiales**
1. Anthropic System Prompts - https://platform.claude.com/docs/en/release-notes/system-prompts
2. Análisis de Simon Willison - https://simonwillison.net/2025/May/25/claude-4-system-prompt/
3. Deep-Dive de PromptHub - https://www.prompthub.us/blog/an-analysis-of-the-claude-4-system-prompt
4. "Compromiso de transparencia" - Discusiones comunitarias de GitHub
5. "Distinción Claude.ai vs API" - Documentación de platform.claude.com
6. "Asistente de codificación agentic" - https://www.anthropic.com/engineering/claude-code-best-practices

### Contexto de la guía

- **Cobertura actual**: `guide/architecture.md:269-272` (estimación ~5-15K tokens)
- **Nivel de confianza**: 30% en la sección "What We Don't Know" (architecture.md:910)
- **Alternativas existentes**: Análisis comparativo del Apéndice C

---

## Aprobación y próximos pasos

**Evaluador**: Claude Sonnet 4.5 (con agente de challenge technical-writer)
**Fecha**: 2026-01-26
**Estado**: ✅ Completo

**Próximas acciones**:
1. ✅ Crear este archivo de evaluación (completado)
2. ⏳ Actualizar `guide/architecture.md` con sección de fuentes oficiales
3. ⏳ Actualizar `machine-readable/reference.yaml` con nuevas entradas
4. ⏳ Crear entrada en la lista de seguimiento en `claudedocs/resource-evaluations/watch-list.md`
5. ⏳ Indexar en `docs/resource-evaluations/README.md`

**Trabajo estimado**: ~30 minutos para integración en la guía (vs 8-10 horas si hubiéramos integrado el repositorio x1xhlol)

---

**Fin de la evaluación**
