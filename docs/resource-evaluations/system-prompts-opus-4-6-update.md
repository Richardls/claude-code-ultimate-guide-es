# Evaluación de recurso: Anthropic System Prompts Release Notes (Actualización Opus 4.6)

**Evaluado**: 2026-02-13
**Evaluador**: Claude Opus 4.6 + challenge del agente technical-writer
**Guía objetivo**: Claude Code Ultimate Guide v3.9.9

---

## Resumen ejecutivo

**Recurso**: Anthropic System Prompts Release Notes (entrada Opus 4.6, 5 feb 2026)
**URL**: https://platform.claude.com/docs/en/release-notes/system-prompts
**Tipo**: Documentación oficial de Anthropic

**Puntuación inicial**: 2/5 (Marginal)
**Puntuación desafiada**: 2/5 (Marginal)
**Puntuación final**: **2/5 (Marginal - Ya cubierto)**

**Decisión**: **No integrar. Solo monitorear. Segunda evaluación de la misma URL (primera: Ene 2026, puntuación 2/5).**

---

## Descripción del recurso

### Resumen del contenido

**Tipo**: Documentación oficial de system prompts de Anthropic

**Puntos clave**:
1. **System prompts para 4 modelos**: Opus 4.6 (5 feb 2026), Opus 4.5, Sonnet 4.5, Haiku 4.5
2. **Directrices de comportamiento**: Formateo anti-listas, tono conversacional, sin emojis por defecto, CommonMark requerido
3. **Reglas de seguridad**: Armas/WMDs, código malicioso, protección de menores, personalidades públicas
4. **Productos beta listados**: Claude in Chrome, Claude in Excel, Cowork
5. **Sistema de reminders internos**: `image_reminder`, `cyber_warning`, `system_warning`, `ethics_reminder`, `ip_reminder`, `long_conversation_reminder`
6. **Fechas de knowledge cutoff**: Fin de mayo 2025 (Opus 4.5/Sonnet 4.5)

### Antecedentes

**Evaluación anterior**: [`system-prompts-official-vs-community.md`](./system-prompts-official-vs-community.md) (2026-01-26, puntuación final 2/5)

Esa evaluación había:
- Descubierto que Anthropic ya publica los prompts oficialmente
- Generado la integración en `guide/architecture.md:354-380` ("System Prompt Contents")
- Agregado las entradas en `machine-readable/reference.yaml:217-220`
- Concluido en monitoreo solo para esta URL

---

## Puntuación de evaluación: 2/5 (Marginal)

### Justificación

El recurso **ya está referenciado y documentado** en la guía:

| Aspecto | Estado en la guía |
|---------|------------------|
| URL oficial | `architecture.md:358` — enlace directo |
| Referencia YAML | `reference.yaml:217-220` — 4 entradas |
| Opus 4.6 | 62 menciones en 7 archivos (pricing, adaptive thinking, API, agent teams) |
| Evaluación existente | `system-prompts-official-vs-community.md` puntuación 2/5 |

El contenido específico (reglas de formateo, reglas de seguridad, evenhandedness) concierne **Claude.ai/Mobile**, no Claude Code CLI. La nota en `architecture.md:380` ya lo indica.

---

## Análisis comparativo

| Aspecto | Este recurso (actualización feb 2026) | Nuestra guía |
|---------|---------------------------------------|-------------|
| Info del modelo Opus 4.6 | Fecha de system prompt 5 feb 2026 | 62 menciones, pricing, adaptive thinking |
| Fechas de knowledge cutoff | "End of May 2025" explícito | No documentado explícitamente |
| Reglas de formateo (anti-listas, CommonMark) | Detallado | Ausente (pero concierne Claude.ai, no CLI) |
| Reglas de seguridad/moderación | Detallado | Cubierto en `security-hardening.md` (lado práctico) |
| Sistema de reminders | 6 tipos listados | Ausente (pero plomería interna de Claude.ai) |
| Productos beta (Chrome, Excel, Cowork) | Listados | Cowork documentado, Chrome/Excel en ecosistema |
| Directrices de evenhandedness | Detallado | Ausente (pero fuera del alcance del CLI) |

---

## Resultados del challenge (agente technical-writer)

El technical-writer **confirmó la puntuación 2/5** con estas observaciones:

### Puntuación correcta

La distinción CLI vs Claude.ai es el filtro que justifica el 2/5. La guía documenta Claude Code, no Claude.ai.

### Tres micro-brechas identificadas (no prioritarias)

1. **Fechas de knowledge cutoff** no explícitas en la guía
2. **Sistema de reminders** no documentado
3. **Frecuencia de actualización** de la página no rastreada en el workflow

### Puntuación ajustada: 2/5 (sin cambio)

### Riesgos de no integración

Casi nulos. El único riesgo real sería no detectar una publicación futura del system prompt **específico del CLI** en esta página.

---

## Fact-Check

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| Opus 4.6 fecha 5 feb 2026 | Sí | Página oficial (encabezado de sección) |
| Model string `claude-opus-4-6` | Sí | Página oficial |
| Knowledge cutoff "end of May 2025" | Sí | Página oficial |
| 6 tipos de reminders listados | Sí | Página oficial |
| Formateo CommonMark requerido | Sí | Página oficial (múltiples secciones) |
| Productos beta: Chrome, Excel, Cowork | Sí | Página oficial |
| La guía ya referencia esta URL | Sí | `architecture.md:358`, `reference.yaml:217` |
| La evaluación anterior existe | Sí | `system-prompts-official-vs-community.md` (puntuación 2/5) |

**Correcciones aplicadas**: Ninguna. Todas las afirmaciones verificadas.

---

## Recomendaciones

### Acciones oportunistas

En la próxima pasada sobre `architecture.md`:

1. **Agregar fechas de knowledge cutoff** por modelo (end of May 2025 para Opus 4.5/Sonnet 4.5) — info de arquitectura útil, explica por qué Claude "no sabe" ciertas cosas recientes
2. **Agregar mención del sistema de reminders** (6 tipos) — explica comportamientos "misteriosos" (rechazos en imágenes, warnings no solicitados en conversaciones largas)

### Lo que NO se hace

- Sin sección dedicada en la guía
- Sin nuevo contenido sobre las reglas de formateo de Claude.ai
- Sin integración de las reglas de seguridad/evenhandedness (fuera del alcance del CLI)

---

## Decisión final

- **Puntuación final**: 2/5 (Marginal)
- **Acción**: No integrar. Solo monitorear. Ya cubierto.
- **Confianza**: Alta (fuente oficial, fact-check completo, evaluación anterior coherente)
- **Nota**: Segunda evaluación de la misma URL. La primera (Ene 2026) había concluido en 2/5 y generó la integración en `architecture.md:354-380`. Nada nuevo justifica una actualización.

---

## Referencias

- **Página oficial**: https://platform.claude.com/docs/en/release-notes/system-prompts
- **Evaluación anterior**: [`system-prompts-official-vs-community.md`](./system-prompts-official-vs-community.md)
- **Secciones de la guía**: `architecture.md:354-380`, `reference.yaml:217-220`

---

**Fin de la evaluación**
