---
# Evaluación de Recurso: "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?"

**Fuente**: https://arxiv.org/abs/2602.11988
**Autores**: Thibaud Gloaguen, Niels Mündler, Mark Müller, Veselin Raychev, Martin Vechev (ETH Zürich)
**Fecha**: 13 de febrero de 2026
**Tipo**: Artículo académico con revisión de pares (arXiv cs.SE)
**Evaluado**: 2026-02-19

---

## Resumen del contenido

- **Pregunta de investigación**: ¿Los archivos de contexto tipo AGENTS.md realmente mejoran el rendimiento de los coding agents?
- **Resultado principal**: Los archivos escritos por desarrolladores mejoran ligeramente la tasa de éxito (+4%), pero los generados por LLM la degradan (-3%) — en todos los casos, el costo de inferencia aumenta un 20-23%
- **AGENTbench**: Nuevo benchmark introducido, 138 instancias, 12 repositorios con archivos de contexto escritos por desarrolladores (corrección de bugs + adición de features)
- **Mecanismo identificado**: Los agentes siguen fielmente todas las instrucciones del archivo de contexto, incluso las no relevantes para la tarea → sobrecarga cognitiva, exploración más amplia, cadenas de razonamiento más largas
- **Recomendación central**: Incluir ÚNICAMENTE los comandos build/test + herramientas específicas; excluir guías de estilo, descripciones de arquitectura y documentación general

---

## Puntuación de pertinencia

| Puntuación | Significado |
|-------|---------------|
| 5 | Esencial - Brecha mayor en la guía |
| **4** | **Muy pertinente - Mejora significativa** |
| 3 | Pertinente - Complemento útil |
| 2 | Marginal - Info secundaria |
| 1 | Fuera de alcance - No pertinente |

**Puntuación: 4/5**

**Justificación**: La guía ya recomienda un CLAUDE.md conciso (<200 líneas), pero sin validación empírica. Este paper proporciona exactamente esa validación + un matiz crítico ausente: incluso un archivo de contexto "óptimo" agrega 20-23% de costo sin ROI proporcional. La tensión entre "generar tu CLAUDE.md con Claude" y "-3% para los generados por LLM" es directamente accionable.

---

## Comparativo

| Aspecto | Este paper | Nuestra guía |
|--------|----------|-------------|
| CLAUDE.md conciso recomendado | ✅ Validado empíricamente | ✅ Ya presente (opinión) |
| Impacto en tasa de éxito del agente | ✅ +4% (dev) / -3% (LLM) | ❌ Ausente |
| Penalización de costo de archivos de contexto | ✅ +20-23% en todos los casos | ❌ Ausente |
| Archivo de contexto generado por LLM = riesgo | ✅ Probado empíricamente | ❌ No mencionado |
| Recomendación: solo comandos build/test | ✅ Recomendación precisa | ⚠️ Vago ("esencial") |
| Distinción minimal vs comprehensive | ✅ Justificada empíricamente | ⚠️ Presente pero sin cifras |

---

## Recomendaciones de integración

**Tres puntos de integración, por prioridad:**

### 1. Sección "CLAUDE.md Best Practices" (guide/ultimate-guide.md, línea ~13395)
**Prioridad: Alta**

Agregar un recuadro "Research note" después de la lista de mejores prácticas existentes:

```markdown
> **Research Note (Feb 2026)**: ETH Zürich publicó la primera evaluación empírica de archivos de contexto para agentes (AGENTS.md/CLAUDE.md). Resultados clave sobre 138 benchmarks, 12 repos:
> - Escritos por desarrolladores: **+4% tasa de éxito** vs baseline (sin archivo de contexto)
> - Generados por LLM: **-3% tasa de éxito** (los agentes siguen todas las instrucciones, incluso las irrelevantes)
> - En todos los casos: **+20-23% costo de inferencia**
>
> **Implicación**: Incluye ÚNICAMENTE los comandos build/test y las herramientas específicas. Guías de estilo y descripciones de arquitectura → documentos separados.
> Fuente: [Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988)
```

### 2. Sección token cost / eficiencia de tokens (línea ~13382)
**Prioridad: Media**

Agregar en la tabla Token Cost Estimation: "CLAUDE.md con información no esencial → +20-23% costo de inferencia (Gloaguen et al., 2026)"

### 3. Toda sección que aconseje generar CLAUDE.md con Claude
**Prioridad: Alta**

Agregar una advertencia:

```markdown
> ⚠️ **Atención**: Los archivos de contexto generados por LLM reducen el rendimiento de los agentes (-3% vs baseline). Revisa y depura todo CLAUDE.md generado automáticamente antes de hacer commit.
```

---

## Cuestionamiento (agente de revisión)

**Puntuación ajustada**: 4/5 (confirmada)

**Puntos omitidos en la evaluación inicial**:
- El ROI neto de +4% (escrito por desarrolladores) no siempre compensa el +20-23% de costo — la guía no documenta este trade-off en ningún lugar
- Los agentes probados no incluyen Claude Haiku (usado para sub-agentes) ni Opus — limitación a mencionar durante la integración
- La sección SWE-bench Lite no se menciona (comparación baseline con AGENTbench)

**Tensión identificada**: Si la guía menciona otros estudios que valoran los archivos de contexto, no mencionar este crea un sesgo de selección. Prioridad de integración confirmada.

**Riesgos de no integrar**:
- Los consejos "CLAUDE.md lean" siguen siendo opiniones sin respaldo empírico
- Credibilidad de la guía fragilizada frente a competidores que citan este paper
- Los usuarios que generan su CLAUDE.md con Claude (práctica extendida) no son alertados del riesgo de -3%

---

## Verificación de Hechos

| Afirmación | Verificada | Fuente |
|-------------|----------|--------|
| Autores: ETH Zürich | ✅ | Abstract de arXiv |
| Fecha de publicación: 13 de febrero de 2026 | ✅ | Metadata de arXiv |
| +4% dev-written / -3% LLM-generated | ✅ | Búsqueda en Perplexity + HTML de arXiv |
| +20-23% costo de inferencia | ✅ | Abstract de arXiv ("over 20%") + texto completo HTML |
| AGENTbench: 138 instancias, 12 repos | ✅ | Perplexity + HTML de arXiv |
| Agentes probados: Claude Code, Codex, Qwen Code | ⚠️ | Parcialmente — nombres exactos de modelos no verificables vía Perplexity |
| Recomendación: solo comandos build/test | ✅ | HTML de arXiv + blog de análisis (jangwook.net) |

**Correcciones**: Se evitaron los nombres específicos de modelos (ej. "GPT-5.2", "Qwen3-30b-coder") — posible alucinación del fetcher de PDF. El paper confirma "4 coding agents" sin precisar las versiones exactas en las fuentes verificadas.

---

## Decisión final

- **Puntuación final**: 4/5
- **Acción**: Integrar (3 puntos de integración priorizados)
- **Confianza**: Alta (datos clave verificados vía Perplexity + HTML de arXiv)

**Siguiente paso**: Agregar el callout "Research Note" en `guide/ultimate-guide.md` línea ~13395 y la advertencia sobre archivos de contexto generados por LLM.

---

---

## Recepción comunitaria

La comunidad simplificó los resultados a "delete your CLAUDE.md" (cf. [Charly Wargnier, LinkedIn](https://www.linkedin.com/posts/charlywargnier_everyone-is-screaming-delete-your-claudemd-activity-7431988275193622528-pfBW)).

**Matiz importante a integrar en la guía**: el comando `/init` genera un archivo de contexto generado por LLM → es este tipo de archivo el que degrada el rendimiento (-3%). Los archivos escritos manualmente siguen siendo benéficos (+4%).

Otras publicaciones (ej: [Daniel Vikulov, LinkedIn](https://www.linkedin.com/)) parafrasean fielmente el estudio sin valor agregado — no citarlas como fuentes independientes.

---

*Evaluación realizada el 2026-02-19 | Método: WebFetch + Perplexity + grepai_search + agent challenge*
