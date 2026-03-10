# Evaluación de recurso: Vitals — Plugin de salud del codebase

**Fecha**: 2026-03-06
**Evaluador**: Claude (Sonnet 4.6) vía /eval-resource
**Fuente**: Post de LinkedIn (texto) + repo de GitHub
**GitHub**: https://github.com/chopratejas/vitals
**Autor**: Tejas Chopra
**Puntuación**: 3/5 (Pertinente)
**Decisión**: Integrado en guide/ultimate-guide.md §8.5

---

## Resumen

Vitals es un plugin de Claude Code (v0.1 alpha, MIT, Python stdlib + git) que identifica hotspots de código usando una métrica compuesta: `git churn × complejidad estructural × centralidad de acoplamiento`. Luego Claude lee los archivos marcados y proporciona un diagnóstico semántico en lugar de métricas brutas.

**Puntos clave**:
1. Calcula churn × complejidad × centralidad de acoplamiento — ningún linter hace esta combinación
2. Claude lee los archivos más marcados: el diagnóstico dice "esta clase maneja routing, caching, rate limiting Y métricas en 7,137 líneas" en lugar de solo "alta complejidad"
3. Tracking en segundo plano de ediciones generadas por IA vía hooks PostToolUse
4. Cero dependencias, cero claves API — solo Python stdlib + git
5. v0.1 alpha: la detección core funciona, tracking de tendencias planificado para v0.2+

---

## Puntuación de evaluación

| Criterio | Puntuación | Notas |
|----------|-----------|-------|
| **Relevancia** | 3/5 | Aborda un problema real de calidad de código IA, enfoque original |
| **Originalidad** | 4/5 | churn×complejidad×centralidad no cubierto en otro lugar de la guía |
| **Autoridad** | 2/5 | Autor nuevo, v0.1 alpha, validación comunitaria limitada |
| **Precisión** | 4/5 | Metodología sólida; el post tenía una estadística mal citada (ver fact-check) |
| **Accionabilidad** | 4/5 | Instalar + usar en 2 comandos |

**Puntuación general**: **3/5 (Pertinente)**

---

## Análisis de brechas

### Ya cubierto en la guía

| Concepto | Cobertura de la guía | Ubicación |
|----------|---------------------|-----------|
| Degradación de calidad de código IA | Estadísticas GitClear, deuda de comprensión | quiz/questions, learning-with-ai.md |
| Sistema de plugins | Sección completa 8.5 | ultimate-guide.md:12015 |
| Ejemplo de plugin SE-CoVe | Documentación completa | examples/plugins/se-cove.md |

### Lo que es nuevo

- **Metodología de identificación de hotspots**: `churn × complejidad × centralidad de acoplamiento` como métrica compuesta — no está en la guía
- **Herramienta concreta** que mapea el problema de "deuda de código IA" a un output accionable a nivel de archivo
- **Métrica de bus factor / riesgo de conocimiento** — ángulo único no documentado
- **Hook PostToolUse para tracking de proveniencia IA** — patrón interesante de uso de hooks

---

## Resultados del Fact-Check

| Afirmación | Verificada | Nota |
|------------|-----------|------|
| "El 41% del código ahora es generado por IA" | ❌ INCORRECTO | Estadística real de GitClear: el código IA tiene un **41% más de churn**, no el 41% del volumen de código. El post cita incorrectamente la estadística. |
| "El refactoring colapsó del 25% a menos del 10%" | ✅ | GitClear 211M líneas, 2021-2025, confirmado vía Perplexity |
| "La investigación de GitClear sobre 211M líneas" | ✅ | Confirmado |
| "El RCT de METR mostró percepción 20% más rápida, realidad 19% más lenta" | ✅ | RCT de METR (Jul 2025, 16 devs, 246 tareas): estimado +20-24%, real -19% |
| "Cero dependencias, Python stdlib + git" | ✅ | README confirma |
| Estado v0.1 alpha | ✅ | README confirma |

**Corrección clave**: El "41% del código ahora es generado por IA" del post es una cita errónea. La guía documenta esto correctamente como "el código generado por IA tiene un 41% más de churn."

---

## Acciones de integración

1. ✅ Agregada subsección "Featured Community Plugins" en `guide/ultimate-guide.md` §8.5 (~línea 12385)
   - Sección de Vitals con comandos de instalación, casos de uso
   - Sección de SE-CoVe (actualizada desde cobertura existente)
   - Tabla comparativa Vitals vs. SE-CoVe
2. ✅ Actualizado `machine-readable/reference.yaml` con entrada de Vitals (install, command, purpose, status)

---

## Metadatos

```yaml
evaluated_by: Claude (Sonnet 4.6)
skill_used: /eval-resource
perplexity_used: Yes (fact-check GitClear + METR stats)
changes_made:
  - guide/ultimate-guide.md (§8.5 Featured Community Plugins)
  - machine-readable/reference.yaml (plugins_vitals, plugins_se_cove_detail)
  - docs/resource-evaluations/vitals-codebase-health-plugin.md (este archivo)
integration_decision: Integrated (score 3/5)
```
