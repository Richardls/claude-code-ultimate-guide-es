# Evaluación de Recurso: GET SHIT DONE (GSD)

**URL**: https://github.com/glittercowboy/get-shit-done
**Tipo**: Repositorio de GitHub
**Fecha de evaluación**: 2026-01-25
**Evaluador**: Equipo de Claude Code Ultimate Guide
**Versión de la guía**: 3.12.0

---

## Resumen del contenido

- **Sistema de meta-prompting** para Claude Code que resuelve el "context rot" (degradación de calidad con contexto acumulado)
- **Flujo de trabajo en 6 fases**: Initialize → Discuss → Plan → Execute → Verify → Complete
- **Orquestación multi-agente**: Agentes paralelos especializados (researchers, planners, executors, debuggers)
- **Documentos estructurados**: PROJECT.md, REQUIREMENTS.md, ROADMAP.md, STATE.md, PLAN.md
- **Fresh executor contexts**: Cada plan se ejecuta en un contexto aislado de 200k tokens
- **Modo rápido**: Fast-track para tareas ad-hoc sin planificación completa

---

## Puntuación de pertinencia: 2/5

| Puntuación | Significado |
|------------|-------------|
| ~~5~~ | ~~Esencial - Brecha mayor en la guía~~ |
| ~~4~~ | ~~Muy pertinente - Mejora significativa~~ |
| ~~3~~ | ~~Pertinente - Complemento útil~~ |
| **2** | **Marginal - Info secundaria / Redundante** |
| ~~1~~ | ~~Fuera de alcance - No pertinente~~ |

**Justificación**: Los conceptos clave de GSD ya están cubiertos bajo otros nombres en la guía:

| Concepto GSD | Equivalente en la guía | Ubicación |
|--------------|------------------------|-----------|
| "Context rot" | Fresh Context Pattern | `guide/ultimate-guide.md:1547-1593` |
| "Fresh executor contexts" | Ralph Loop | `guide/ultimate-guide.md:1561` |
| Orquestación multi-agente | Gas Town, multiclaude | `guide/ai-ecosystem.md:816-890` |
| Flujo de trabajo multi-fases | Metodología BMAD | `guide/methodologies.md:44-55` |
| Documentos estructurados | CLAUDE.md + TodoWrite | Secciones 3.4, 4.5 |

---

## Comparativo detallado

| Aspecto | GSD | Nuestra guía |
|---------|-----|--------------|
| Context rot / degradación | ✅ Concepto central | ✅ Cubierto (investigación de Chroma, umbral de 16K) |
| Fresh context por tarea | ✅ "Fresh executor contexts" | ✅ Fresh Context Pattern + Ralph Loop |
| Multi-agente en paralelo | ✅ Researchers, planners, executors | ✅ Gas Town, multiclaude, Task subagents |
| Fases de flujo de trabajo | ✅ 6 fases específicas | ✅ BMAD (5 agents), flujos TDD/SDD/BDD |
| Planes estructurados en XML | ✅ Nuevo formato | ⚠️ No documentado (pero TodoWrite + Markdown) |
| Persistencia de estado | ✅ Patrón STATE.md | ✅ Memoria Serena, CLAUDE.md |
| Modo rápido para ad-hoc | ✅ Opción fast-track | ❌ No documentado explícitamente |

**Delta real**: Solo formato XML y "Modo rápido".

---

## Recomendaciones

### Opción retenida: **No integrar** (o mención mínima)

**Razones**:
1. **Solapamiento >90%** con conceptos existentes
2. **Sin adopción medible significativa** (7.5k estrellas pero repo reciente creado el 2025-12-14, sin historial probado)
3. **Costo de mantenimiento** (enlaces rotos, versiones obsoletas)
4. **La guía ya tiene BMAD** para gobernanza multi-agente
5. **Afirmaciones no verificadas** ("Trusted by Amazon, Google..." sin pruebas)

**Si fuera realmente necesario** (mención mínima):
- **Dónde**: `guide/methodologies.md` Tier 1 (al lado de BMAD)
- **Formato**: 1-2 líneas en la tabla existente
- **Contenido sugerido**:
  ```markdown
  | **GSD** | Meta-prompting phases (6-stage workflow) | Solo devs, Claude Code | ⭐⭐ Similar to BMAD |
  ```

---

## Cuestionamiento (technical-writer)

### Puntuación ajustada
**2/5** (sin cambios después del cuestionamiento)

### Puntos omitidos identificados
- Madurez del proyecto no evaluada inicialmente (repo creado el 2025-12-14)
- Delta preciso BMAD vs GSD no explicitado
- Costo de integración/mantenimiento ignorado

### Riesgos de no integración
**Insignificantes**:
- Ningún usuario buscará "GSD" en la guía
- Conceptos cubiertos bajo otros nombres
- Posible agregar posteriormente si la popularidad crece

---

## Verificación de Datos

| Afirmación | Verificada | Fuente/Comentario |
|------------|-----------|-------------------|
| Autor: TÂCHES (glittercowboy) | ⚠️ Parcial | Username = glittercowboy, "TÂCHES" = firma del README no verificable |
| Licencia MIT | ✅ | Badge visible + archivo LICENSE |
| "Trusted by Amazon, Google, Shopify, Webflow" | ⚠️ No verificable | **Ninguna prueba, testimonios o enlaces proporcionados** |
| Flujo de trabajo en 6 etapas | ✅ | Confirmado: Initialize → Discuss → Plan → Execute → Verify → Complete |
| 7.5k estrellas | ✅ | Captura al 2026-01-25 |
| Repo creado | ✅ | 2025-12-14 (commit inicial) |

**⚠️ Advertencia**: La afirmación "Trusted by engineers at Amazon, Google, Shopify, and Webflow" no es verificable. Sin atribución, enlace o testimonio. Considerar como marketing no validado.

---

## Decisión final

| Criterio | Valor |
|----------|-------|
| **Puntuación final** | 2/5 |
| **Acción** | **No integrar** (conceptos ya cubiertos) |
| **Confianza** | Alta |
| **Revisión sugerida** | En 3-6 meses si hay adopción significativa |

### Síntesis

GSD es un framework bien estructurado pero **conceptualmente redundante** con el contenido existente de la guía:
- El "context rot" = Fresh Context Pattern
- Los "fresh executor contexts" = Ralph Loop
- El multi-agente = Gas Town/multiclaude/BMAD

La ausencia de datos empíricos únicos, combinada con el solapamiento >90%, no justifica sobrecargar la guía con una entrada adicional.

**Alternativa recomendada**: Si los usuarios preguntan específicamente sobre GSD, referenciar las secciones existentes de la guía que cubren los mismos conceptos.

---

## Referencias cruzadas internas

Los usuarios que busquen los conceptos de GSD ya encontrarán:

| Concepto buscado | Sección de la guía |
|------------------|--------------------|
| Gestión de contexto | `guide/ultimate-guide.md:1547-1593` (Fresh Context Pattern) |
| Flujos de trabajo multi-agente | `guide/ai-ecosystem.md:816-890` (Gas Town, multiclaude) |
| Planificación estructurada | `guide/methodologies.md:44-55` (BMAD) |
| Persistencia de estado | `guide/ultimate-guide.md` Sección 3.4 (CLAUDE.md) |
| Seguimiento de tareas | `guide/ultimate-guide.md` Sección 4.5 (TodoWrite) |

---

*Informe generado por /eval-resource — Claude Code Ultimate Guide v3.12.0*
