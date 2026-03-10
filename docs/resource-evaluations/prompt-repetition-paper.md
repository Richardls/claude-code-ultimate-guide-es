# Evaluación: Prompt Repetition Paper (arXiv:2512.14982)

**Fecha**: 2026-01-25
**Paper**: "Prompt Repetition Improves Non-Reasoning LLMs"
**Autores**: Yaniv Leviathan, Matan Kalman, Yossi Matias (Google Research)
**Publicado**: 17 Dic 2025
**arXiv**: https://arxiv.org/abs/2512.14982

---

## 1. Resumen de hallazgos

### Afirmación principal
Repetir el prompt de entrada 2x mejora la precisión para LLMs **sin modo de razonamiento**, sin aumentar la longitud de salida ni la latencia.

### Modelos probados (directamente del paper)
- Gemini 2.0 Flash / Flash Lite
- GPT-4o / GPT-4o-mini
- **Claude 3 Haiku**
- **Claude 3.7 Sonnet**
- Deepseek V3

### Benchmarks
ARC (Challenge), OpenBookQA, GSM8K, MMLU-Pro, MATH, NameIndex, MiddleMatch

### Resultados clave
| Métrica | Valor |
|---------|-------|
| Victorias (sin razonamiento) | 47/70 combinaciones benchmark-modelo |
| Derrotas | 0 |
| Con CoT/razonamiento | 5 victorias, 1 derrota, 22 neutrales |

### Notas específicas de Claude (del paper)
- Probado en Claude 3 Haiku y Claude 3.7 Sonnet
- Se observó **aumento de latencia** en modelos Claude para solicitudes muy largas (repetición x3 o benchmarks personalizados)
- Probablemente debido a que la etapa de prefill tarda más

---

## 2. Relevancia para Claude Code

### Situación de modelos (Ene 2026)

| Modelo | Modo Thinking | ¿Aplica repetición de prompt? |
|--------|---------------|-------------------------------|
| Opus 4.5 | ACTIVADO por defecto (presupuesto máximo) | NO - thinking ya maximiza el razonamiento |
| Sonnet 4 | No disponible | SÍ - podría beneficiarse |
| Haiku 3.5 | No disponible | SÍ - podría beneficiarse |

### El problema

Claude Code usa:
- **Sonnet como modelo por defecto** (85% del uso según estadísticas de la guía)
- **Haiku para tareas simples** (optimización de costos)
- **Opus para tareas complejas** (ya tiene modo thinking)

La técnica del paper es específicamente para escenarios **sin razonamiento**. Esto la hace potencialmente relevante para Sonnet/Haiku en Claude Code.

### La trampa

1. **El costo de tokens de entrada se duplica**: Repetir el prompt = 2x tokens de entrada
2. **El contexto de Claude Code ya está bajo presión**: La guía enfatiza la gestión de contexto (límite práctico de 100K)
3. **Magnitud de la ganancia poco clara**: El paper muestra victorias/derrotas pero no el % de mejora absoluta
4. **Problema de latencia específico de Claude**: El paper señala aumento de latencia para Claude en prompts largos

---

## 3. Recepción de la comunidad

### Impacto académico (al 2026-01-25)
- **Citas**: 0 (el paper tiene 5 semanas)
- **Semantic Scholar**: Listado, sin citas
- **Replicaciones**: Ninguna encontrada

### Discusión en la comunidad
- **Hacker News**: 5+ envíos, máximo 3 puntos, 0 comentarios
- **Reddit r/MachineLearning**: Sin publicaciones relevantes
- **Reddit r/LocalLLaMA**: Sin publicaciones relevantes
- **Twitter/X**: Sin discusión significativa encontrada

### Evaluación
Engagement comunitario extremadamente bajo. Sin validación independiente. Sin reportes de adopción práctica.

---

## 4. Consideraciones prácticas para Claude Code

### Implementación hipotética con Hook

```bash
# pre-prompt-hook.sh (EXPERIMENTAL)
#!/bin/bash
# Double the prompt for Sonnet/Haiku
if [[ "$CLAUDE_MODEL" != "opus"* ]]; then
  echo "${1}

---
(Repeated for accuracy)
${1}"
else
  echo "$1"
fi
```

### Problemas con este enfoque

1. **Sin acceso API para modificar prompts en Claude Code** - los hooks no pueden interceptar la entrada del usuario
2. **Requeriría cambios a nivel de SDK** - no es una funcionalidad configurable por el usuario
3. **Duplicación del costo** - duplica los tokens de entrada, puede anular cualquier ganancia de precisión
4. **Inflación de contexto** - contradice directamente los principios de higiene de contexto de la guía

---

## 5. Matriz de evaluación

| Criterio | Puntuación | Notas |
|----------|------------|-------|
| **Validez** | 3/5 | Paper de Google Research, pero sin replicaciones aún |
| **Aplicabilidad a Claude Code** | 2/5 | Relevante solo para Sonnet/Haiku, no implementable por usuarios |
| **Adopción comunitaria** | 1/5 | Cero adopción, cero discusión |
| **Implementación práctica** | 1/5 | No se pueden interceptar prompts en Claude Code |
| **Costo/Beneficio** | 2/5 | 2x tokens de entrada para ganancia incierta |
| **Valor documental** | 2/5 | Demasiado nicho, demasiado experimental |

---

## 6. Recomendación

### Puntuación: 2/5 - NO INTEGRAR

### Justificación

1. **Objetivo equivocado**: La técnica apunta a LLMs sin razonamiento, pero las tareas complejas de Claude Code ya usan Opus (con thinking). Las tareas simples en Sonnet/Haiku no necesitan optimización de precisión - necesitan velocidad.

2. **No implementable por el usuario**: Los usuarios no pueden interceptar sus propios prompts en Claude Code. Esto requeriría cambios de SDK, no documentación.

3. **Cero validación**: Sin replicaciones, sin adopción comunitaria, sin reportes de uso real-world después de 5 semanas.

4. **Costo prohibitivo**: Duplicar los tokens de entrada contradice el énfasis de Claude Code en eficiencia de contexto y gestión de costos.

5. **Aplicación de nicho**: Incluso si es válido, solo ayuda en tareas específicas tipo benchmark (opción múltiple, matemáticas) - no en las tareas de codificación abiertas que maneja Claude Code.

### Qué podría cambiar esto

- Replicaciones independientes con Claude Sonnet 4
- Reportes de adopción real de usuarios de Claude Code
- Reconocimiento o integración por parte de Anthropic
- Evidencia de que las ganancias de precisión superan el costo de 2x en entrada

### Recomendación alternativa

Si los usuarios quieren mejor precisión en Sonnet:
- Usar **OpusPlan** (Opus para planificación, Sonnet para ejecución) - ya documentado
- Cambiar a Opus para decisiones críticas - ya documentado
- Usar prompting estructurado (etiquetas XML) - ya documentado

Estas son técnicas probadas en la guía que no duplican costos.

---

## 7. Archivos a NO actualizar

- `guide/ultimate-guide.md` - Sin integración
- `examples/hooks/` - Sin hook experimental
- `machine-readable/reference.yaml` - Sin referencia

---

## 8. Decisión de archivo

**Acción**: Mantener esta evaluación en `claudedocs/resource-evaluations/` para referencia futura.

Si el paper gana tracción (citas, replicaciones, mención de Anthropic), reevaluar en Q2 2026.
