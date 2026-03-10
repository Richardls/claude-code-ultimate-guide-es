# Evaluación de Recurso: Mergify — Cross-System Support Investigator

**Fecha**: 2026-02-20
**Evaluador**: Claude (skill eval-resource)
**Puntuación**: 4/5
**Acción**: Integrado

---

## Fuente

- **URL**: https://mergify.com/blog/how-we-turned-claude-into-a-cross-system-support-investigator
- **Autor**: Julian Maurin (Mergify)
- **Fecha**: Noviembre 2025
- **Tipo**: Post de blog de ingeniería / caso de estudio en producción

---

## Resumen

Mergify construyó un sistema de investigación de tickets de soporte combinando Claude Code como orquestador con 5 servidores MCP personalizados (Datadog, Sentry, PostgreSQL, Linear, GitHub). El sistema ejecuta consultas en paralelo a través de todos los sistemas y produce un reporte estructurado para revisión humana.

Resultados clave (autoreportados): tiempo de triaje reducido de ~15 min → <5 min; 75% de precisión en primera pasada.

---

## Puntuación

| Criterio | Evaluación |
|----------|-----------|
| Relevancia para la guía | Alta — llena brecha en orquestación operacional MCP |
| Novedad vs. contenido existente | Alta — "Claude Code como runtime de ops" no cubierto |
| Evidencia en producción | Media — métricas autoreportadas, sin repositorio público |
| Profundidad técnica | Media — arquitectura clara, código no publicado |
| Confiabilidad de la fuente | Media — blog de empresa (potencial sesgo de marketing) |

**Puntuación final: 4/5**

---

## Integración

- **Dónde**: `guide/ultimate-guide.md` — §8.4 Server Selection Guide → "Combining Servers" → nueva subsección "Production Case Study: Multi-System Support Investigator"
- **Ángulo**: Claude Code como orquestador operacional (caso de uso ops/soporte, no herramienta de desarrollo)
- **Adición clave**: Diagrama de arquitectura, patrón de fan-out paralelo, decisiones de diseño, resultados con advertencia

---

## Verificación de Hechos

| Afirmación | Estado | Notas |
|-----------|--------|-------|
| Autor: Julian Maurin | ✅ | Confirmado vía Perplexity deep research |
| Fecha: Noviembre 2025 | ✅ | Confirmado |
| 5 sistemas: Datadog, Sentry, PostgreSQL, Linear, GitHub | ✅ | Confirmado |
| Triaje: 15 min → <5 min | ⚠️ | Autoreportado, no verificado independientemente |
| Precisión primera pasada: 75% | ⚠️ | Autoreportado, misma advertencia |
| Arquitectura: MCP + ejecución paralela | ✅ | Consistente con el ecosistema MCP |

Las métricas se presentan en la guía con la advertencia "autoreportado".

---

## Notas del Desafío (agente technical-writer)

- Puntuación 4/5 confirmada
- 75% de precisión = 25% aún necesita seguimiento humano → presentado como "asistencia", no "automatización"
- Sesgo de fuente señalado (Mergify vende automatización CI/CD, el artículo sirve a su marca)
- Valor real: patrón de "orquestador stateful con adaptadores MCP", distinto de todos los casos existentes en la guía
- Riesgo de no integración: moderado — la guía se quedará atrás en el ángulo de ops/soporte a medida que se multipliquen casos similares
