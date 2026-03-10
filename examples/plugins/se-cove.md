---
plugin: chain-of-verification
marketplace: vertti/se-cove-claude-plugin
version: 1.1.1
license: MIT
research: arXiv:2309.11495 (ACL 2024 Findings)
---

# SE-CoVe: Chain-of-Verification

Adaptación para Ingeniería de Software de la metodología Chain-of-Verification de Meta para Claude Code.

## Fundamento de Investigación

**Paper**: "Chain-of-Verification Reduces Hallucination in Large Language Models"
**Autores**: Dhuliawala et al. (Meta AI)
**Publicado**: ACL 2024 Findings
**Fuentes**: [arXiv:2309.11495](https://arxiv.org/abs/2309.11495) | [ACL Anthology](https://aclanthology.org/2024.findings-acl.212/)

## Cómo Funciona

Pipeline de 5 etapas que asegura verificación independiente:

1. **Baseline**: Generar la solución inicial
2. **Planner**: Crear preguntas de verificación a partir de las afirmaciones de la solución
3. **Executor**: Responder las preguntas independientemente (nunca ve el baseline)
4. **Synthesizer**: Comparar hallazgos, identificar discrepancias
5. **Output**: Producir la solución verificada

**Innovación crítica**: El verificador opera sin acceso al código borrador, previniendo el sesgo de confirmación.

## Métricas de Rendimiento

Resultados del paper de investigación de Meta (modelo Llama 65B):

| Tipo de Tarea | Métrica | Mejora | Costo Computacional |
|---------------|---------|--------|---------------------|
| Generación de biografías | FACTSCORE | +28% (55.9→71.4) | -26% volumen de salida (16.6→12.3 hechos) |
| QA a libro cerrado | F1 Score | +23% (0.39→0.48) | ~2x consumo de tokens |
| Preguntas basadas en listas | Precisión | +112% (0.17→0.36) | Menos respuestas totales |

**Fuente**: Dhuliawala et al., ACL 2024 Findings (Tabla 1, Sección 4.3)

**Hallazgo clave**: Mayor precisión viene a costa de mayor computación y menor volumen de salida.

## Cuándo Usar

### ✅ Recomendado

- **Revisión de código crítico**: Decisiones arquitectónicas, código sensible a seguridad
- **Depuración compleja**: Análisis de fallas en múltiples componentes
- **Integración de API/bibliotecas**: Cuando la correctitud > velocidad
- **Costo 2x aceptable**: El presupuesto de tokens permite la prima de calidad

### ❌ No Recomendado

- **Cambios triviales**: Correcciones simples, formato, errores tipográficos
- **Codificación exploratoria**: Prototipado rápido, experimentación
- **Presupuestos ajustados de tokens**: Cuando el costo es la restricción principal
- **Necesidad de salida exhaustiva**: Cuando necesitas todos los hechos, no solo un subconjunto preciso

## Instalación

```bash
# Agregar plugin marketplace
/plugin marketplace add vertti/se-cove-claude-plugin

# Instalar plugin (en comando separado)
/plugin install chain-of-verification
```

**Nota**: Los comandos deben pegarse por separado (limitación del marketplace de Claude Code).

## Uso

```bash
# Invocar verificación
/chain-of-verification:verify <tu pregunta>

# Autocompletado disponible
/ver<Tab>
```

## Limitaciones

Del paper de investigación (Sección 6):

1. **No es una solución mágica**: Reduce las alucinaciones pero no las elimina
2. **Costo computacional**: ~2x de uso de tokens vs generación baseline (estimado de la implementación)
3. **Compensación en volumen de salida**: Genera menos resultados pero más precisos
4. **Específico del modelo**: Probado en Llama 65B; la generalización a GPT-4/Claude/Sonnet no está verificada
5. **Dependencia de la tarea**: El rendimiento varía significativamente por tipo de tarea (23-112%)
6. **Solo alucinaciones factuales**: No aborda pasos de razonamiento incorrectos u opiniones

## Código Fuente

- **GitHub**: [vertti/se-cove-claude-plugin](https://github.com/vertti/se-cove-claude-plugin)
- **Versión**: 1.1.1 (2026-01-23)
- **Licencia**: MIT
- **Autor**: Janne Sinivirta

## Relacionado

- Sección de la guía principal: [Sistema de Plugins](../guide/ultimate-guide.md#85-plugin-system)
- Metodología: [Orquestación Multi-Agente](../guide/methodologies.md#multi-agent-orchestration)
- Bucles de verificación: [Iteración Autónoma](../guide/methodologies.md#verification-loops)
