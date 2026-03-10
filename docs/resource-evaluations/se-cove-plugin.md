# Evaluación de recurso: Plugin SE-CoVe

**Fecha**: 2026-01-24
**Evaluador**: Claude Code Ultimate Guide (vía skill /eval-resource)
**Recurso**: SE-CoVe (Chain-of-Verification) Plugin de Claude Code

## Fuentes

- **Post de LinkedIn**: https://www.linkedin.com/posts/vertti_github-verttise-cove-claude-plugin-se-cove-activity-7420735428607197184-IfOq
- **Repo de GitHub**: https://github.com/vertti/se-cove-claude-plugin
- **Paper de investigación**: https://arxiv.org/abs/2309.11495 (ACL 2024 Findings)
- **ACL Anthology**: https://aclanthology.org/2024.findings-acl.212/

---

## Resumen ejecutivo

**Decisión**: ✅ **INTEGRADO** (con correcciones académicas)
**Puntuación**: 3/5 (Pertinente con reservas mayores)
**Enfoque**: B (Académico neutral) - Presentación factual sin sesgo de marketing

**Justificación**: SE-CoVe implementa la metodología Chain-of-Verification de Meta (validada en ACL 2024), llenando la brecha de "ejemplos de plugins" en nuestra guía. PERO: la afirmación de marketing de LinkedIn de "28% de mejora" es cherry-picked (realidad: 23-112% según la tarea), y omite costos computacionales (~2x tokens) y reducción de output (-26% hechos).

**Acciones realizadas**:
1. ✅ Creado `examples/plugins/se-cove.md` con citas académicas
2. ✅ Agregado al README.md sección "Examples Library"
3. ✅ Actualizado `machine-readable/reference.yaml`

---

## Resumen del contenido

### ¿Qué es SE-CoVe?

Adaptación para Ingeniería de Software de la Chain-of-Verification de Meta para Claude Code.

**Pipeline**:
1. Línea base: Generar solución inicial
2. Planificador: Crear preguntas de verificación a partir de las afirmaciones
3. Ejecutor: Responder preguntas independientemente (nunca ve la línea base)
4. Sintetizador: Comparar hallazgos, identificar discrepancias
5. Salida: Producir solución verificada

**Innovación crítica**: El verificador opera sin acceso al código borrador (previene sesgo de confirmación).

### Autor y mantenimiento

- **Autor**: Janne Sinivirta (LinkedIn: vertti)
- **Versión**: 1.1.1 (2026-01-23)
- **Licencia**: MIT
- **Estrellas de GitHub**: ~78 (validación comunitaria baja)

---

## Resultados de verificación de hechos

### ✅ Afirmaciones verificadas

| Afirmación | Estado | Fuente |
|------------|--------|--------|
| **Investigación de Meta AI** | ✅ Verificada | arXiv:2309.11495, ACL 2024 Findings |
| **Pipeline de 5 etapas** | ✅ Verificado | README de GitHub coincide con la metodología del paper |
| **Verificador independiente** | ✅ Verificado | Paper Sección 3: "verifier never sees draft" |
| **Comandos de instalación** | ✅ Verificados | `/plugin marketplace add` + `/plugin install` |
| **Casos de uso documentados** | ✅ Verificados | README lista escenarios recomendados/a evitar |

### ⚠️ Afirmaciones engañosas

| Afirmación | Realidad | Severidad |
|------------|----------|----------|
| **"28% de mejora de precisión"** | Verdadero solo para FACTSCORE de biografías; 23% para QA, 112% para listas | Selección tendenciosa crítica |
| **Costo computacional omitido** | ~2x consumo de tokens (no divulgado) | Omisión material |
| **Reducción de output omitida** | -26% hechos generados (16.6→12.3) | Omisión material |
| **"Mejora la precisión"** | Verdadero pero las alucinaciones NO se eliminan | Simplificación excesiva |

### ❌ Afirmaciones sin verificar

| Afirmación | Problema | Resolución |
|------------|---------|-----------|
| **"28% de mejora"** | NO encontrado en el abstract de arXiv | Investigación Perplexity: Encontrado en paper Sección 4.3, Tabla 1 (métrica FACTSCORE, solo tarea de biografías) |

---

## Métricas de rendimiento (del paper de investigación)

**Fuente**: Dhuliawala et al., "Chain-of-Verification Reduces Hallucination in Large Language Models", ACL 2024 Findings.

| Tipo de tarea | Métrica | Mejora | Costo computacional |
|---------------|---------|--------|---------------------|
| Generación de biografías | FACTSCORE | +28% (55.9→71.4) | -26% volumen de output (16.6→12.3 hechos) |
| QA de libro cerrado | F1 Score | +23% (0.39→0.48) | ~2x consumo de tokens |
| Preguntas basadas en listas | Precisión | +112% (0.17→0.36) | Menos respuestas totales |

**Modelo**: Llama 65B (generalización a GPT-4/Claude/Sonnet sin verificar)

---

## Análisis de brechas

### ✅ Brechas que SE-CoVe llena

1. **Ejemplos de plugins**: La guía tiene 233 líneas sobre el sistema de plugins (6863-7096) pero CERO ejemplos concretos
2. **Metodología CoVe**: Orquestación Multi-Agente mencionada (methodologies.md:165) pero CoVe específicamente ausente
3. **Verificación independiente**: Loops de verificación documentados (methodologies.md:145) pero sin ejemplo de implementación

### Superposición con contenido existente

| Concepto | Sección existente | Contribución de SE-CoVe |
|----------|-------------------|------------------------|
| Revisión de código | `examples/agents/code-reviewer.md` | Agrega patrón de verificación independiente |
| Multi-agente | `guide/methodologies.md:165` | Implementación concreta de CoVe |
| Loops de verificación | `guide/methodologies.md:145` | Pipeline de verificación automatizado |
| Sistema de plugins | `guide/ultimate-guide.md:6863` | Primer ejemplo práctico |

---

## Desafío del Technical Writer (Agente aa5c1fd)

### Problemas identificados en la evaluación original

1. ❌ **Error factual**: Afirmaba que "la guía NO tiene sección de plugins" → FALSO (233 líneas existen)
2. ✅ **Correctamente detectado**: Brecha = docs teóricos sin ejemplos
3. ⚠️ **Subestimado**: Importancia del anti-patrón "teoría sin práctica"
4. ❌ **Selección tendenciosa no señalada**: La evaluación original no detectó la selectividad del 28%

### Ajuste de puntuación

| Fase | Puntuación | Justificación |
|------|-----------|---------------|
| **Inicial** | 3/5 | Pertinente - Complemento útil |
| **Post-desafío** | 4/5 | Muy pertinente - Llena brecha práctica |
| **Post-verificación de hechos** | **3/5** | Bajada debido a engaño de marketing |

**Razón de la bajada**: Selección tendenciosa de métricas de marketing + omisiones materiales (2x costo, -26% output) reducen la confiabilidad a pesar de la metodología válida.

---

## Enfoque de integración

### Seleccionado: Enfoque B (Académico neutral)

**Enfoques rechazados**:
- ❌ **Enfoque A (Advertencias fuertes)**: Demasiado negativo, la advertencia más larga que el contenido
- ❌ **Enfoque C (No incluir)**: Demasiado conservador, pierde oportunidad de llenar brecha

**Por qué el Enfoque B**:
1. ✅ Factual sin ser acusatorio
2. ✅ Presenta ganancias Y costos equitativamente (formato tabla)
3. ✅ Tono profesional (cita académica, no "advertencia")
4. ✅ Educa a los usuarios sobre compromisos sin alarmar

### Formato de documentación

```markdown
## Performance Metrics

Results from Meta's research paper (Llama 65B model):

[Table with Improvement + Computational Cost columns]

**Source**: Dhuliawala et al., ACL 2024 Findings
```

**Principio clave**: Citar el paper, no el marketing.

---

## Política de curación establecida

Para evitar amplificar sesgo de marketing en futuras evaluaciones:

### Criterios de inclusión

| Criterio | Requisito | Estado SE-CoVe |
|----------|-----------|----------------|
| **Validación académica** | Conferencia/journal publicado | ✅ ACL 2024 Findings |
| **Afirmaciones verificadas** | Verificadas vía Perplexity/paper | ⚠️ Cherry-picked pero verdaderas |
| **Compromisos divulgados** | Costos/limitaciones documentados | ❌ Omitidos → nosotros los agregamos |
| **Validación comunitaria** | Probado internamente O 1K+ estrellas | ❌ Ninguno (78 estrellas, sin probar) |
| **Mantenimiento activo** | Actualización < 6 meses | ✅ v1.1.1 (2026-01-23) |

**Veredicto**: Incluir con advertencias académicas.

---

## Archivos creados

### 1. `examples/plugins/se-cove.md`

**Contenido**:
- Fundamento de investigación (Meta AI, ACL 2024)
- Explicación del pipeline de 5 etapas
- Tabla de métricas de rendimiento (con compromisos)
- Cuándo usar / Cuándo NO usar
- Instrucciones de instalación
- Limitaciones (de la Sección 6 del paper)
- Enlaces a fuentes (GitHub, arXiv, ACL Anthology)

**Citas**:
- Paper: Dhuliawala et al., arXiv:2309.11495
- Conferencia: ACL 2024 Findings
- Implementación: GitHub vertti/se-cove-claude-plugin v1.1.1

### 2. `README.md` (actualizado)

**Línea 238**: Agregado "**Plugins** (1): [SE-CoVe](./examples/plugins/se-cove.md) — Chain-of-Verification for independent code review (Meta AI, ACL 2024)"

### 3. `machine-readable/reference.yaml` (actualizado)

**Líneas 124-132**: Agregada sección:
```yaml
# Plugin System & Recommended Plugins (added 2026-01-24)
plugins_system: 6863
plugins_se_cove: "examples/plugins/se-cove.md"
chain_of_verification_paper: "https://arxiv.org/abs/2309.11495"
chain_of_verification_acl: "https://aclanthology.org/2024.findings-acl.212/"
```

---

## Lecciones aprendidas

### Para futuras evaluaciones

1. ✅ **Verificar hechos vía Perplexity**: Esencial para afirmaciones académicas (28% encontrado en paper p.7, no en abstract)
2. ✅ **Desafiar la evaluación inicial**: El agente technical-writer detectó errores factuales
3. ✅ **Verificar omisiones**: El marketing frecuentemente presenta ganancias sin costos
4. ✅ **Verificar credibilidad de la fuente**: ACL 2024 > post de blog random
5. ✅ **Enfoque B (académico neutral)** > advertencias fuertes o rechazo

### Red flags detectadas

| Patrón de marketing | Ejemplo en SE-CoVe | Mitigación |
|---------------------|---------------------|-----------|
| **Cherry-picking de la mejor métrica** | "28%" (ignora 23%/112% en otras tareas) | Presentar tabla completa de resultados |
| **Omitir costos computacionales** | Sin mención de 2x tokens | Agregar columna "Costo computacional" |
| **Simplificar limitaciones** | "Mejora la precisión" (alucinaciones no eliminadas) | Incluir sección de limitaciones del paper |
| **Falta de contexto** | "Verificación independiente" (específica del modelo) | Notar "Probado solo en Llama 65B" |

---

## Evaluación de confianza

| Aspecto | Confianza | Evidencia |
|---------|-----------|----------|
| **Validez de la metodología** | Alta | Paper revisado por pares ACL 2024 |
| **Métricas de rendimiento** | Alta | Verificadas en paper Sección 4.3, Tabla 1 |
| **Funcionalidad del plugin** | Media | README documentado, pero no probado por nosotros |
| **Generalización** | Media | Probado en Llama 65B, no en modelos SOTA |
| **Precisión del marketing** | Baja | Métricas cherry-picked, omisiones materiales |

---

## Recomendaciones para usuarios

### Cuándo confiar en SE-CoVe

✅ Usar para:
- Revisión crítica de código (decisiones arquitectónicas)
- Verificación de código sensible a seguridad
- Depuración compleja que requiere análisis independiente
- Cuando el costo computacional de 2x es aceptable

### Cuándo ser escéptico

⚠️ Evitar esperar:
- Mejora universal del 28% (dependiente de la tarea: 23-112%)
- Cero alucinaciones (reduce, no elimina)
- Procesamiento rápido (5+ minutos por verificación)
- Output completo (genera menos pero más precisos resultados)

---

## Meta: Proceso de evaluación

### Workflow utilizado

1. **Obtener y resumir**: WebFetch LinkedIn + README de GitHub
2. **Verificación de contexto**: Leer `machine-readable/reference.yaml`
3. **Análisis de brechas**: Grep para verificación/multi-agente/revisión de código
4. **Desafío**: Herramienta Task (agente technical-writer)
5. **Verificación de hechos**: Investigación Perplexity sobre afirmación del 28%
6. **Documentar**: Crear archivos con enfoque académico

### Herramientas utilizadas

- WebFetch (LinkedIn, GitHub, abstract arXiv)
- Perplexity Pro (verificación de hechos de la afirmación del 28% en paper completo)
- Herramienta Task (desafío technical-writer)
- Grep/Read (análisis de brechas)
- Write/Edit (documentación)

### Inversión de tiempo

- Investigación y verificación de hechos: ~20 minutos
- Desafío y revisión: ~10 minutos
- Documentación: ~15 minutos
- **Total**: ~45 minutos

---

## Conclusión

**Plugin SE-CoVe integrado exitosamente con rigor académico.**

**Logro clave**: Primer ejemplo concreto de plugin en la guía, llenando la brecha de "teoría sin práctica" en la sección del sistema de plugins (6863-7096).

**Corrección crítica**: Afirmación de marketing "28% de mejora" → Realidad documentada "23-112% dependiente de la tarea, 2x costo, -26% output".

**Precedente establecido**: Los plugins futuros se evalúan con Enfoque B (académico neutral), verificados vía Perplexity, compromisos divulgados de forma transparente.

**Próxima evaluación**: Usar este reporte como template (formato reutilizable).
