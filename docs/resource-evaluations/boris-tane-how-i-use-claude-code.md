# Evaluación de Recurso: "How I use Claude Code" — Boris Tane

**URL**: https://boristane.com/blog/how-i-use-claude-code/
**Autor**: Boris Tane, Engineering Lead @ Cloudflare
**Fecha de publicación**: Febrero 2026
**Fecha de evaluación**: 2026-02-22
**Puntuación**: 4/5

---

## Resumen

Relato de un profesional con 9 meses de experiencia usando Claude Code en producción en Cloudflare. Describe un flujo de trabajo estructurado orientado a la planificación con un patrón original — el **Annotation Cycle** — donde humano y agente iteran sobre un archivo markdown de plan antes de cualquier implementación.

---

## Grilla de Puntuación

| Criterio | Puntuación | Notas |
|----------|-----------|-------|
| **Novedad** | 4/5 | Annotation Cycle no documentado en ningún otro lugar de la guía |
| **Credibilidad del autor** | 5/5 | Engineering Lead en Cloudflare, 9 meses de uso |
| **Accionabilidad** | 4/5 | Prompts concretos, fases, ejemplos |
| **Precisión** | 4/5 | Consistente con el comportamiento de Claude Code (verificado) |
| **Profundidad** | 4/5 | Insights de profesional, no tips superficiales |

**General: 4/5** — Alto valor. Integrar dentro de 1 semana.

---

## Insights Clave

### 1. Lenguaje de Investigación Enfático
Sin una señal fuerte, Claude hace un barrido superficial. Palabras como "deeply", "in great detail", "intricacies" cambian el comportamiento de un escaneo superficial a una investigación profunda. El resultado debe escribirse en un archivo — los resúmenes verbales desaparecen con la compactación de contexto.

### 2. El Annotation Cycle
Innovación central: iterar sobre `plan.md` con anotaciones humanas antes de escribir cualquier código. El humano agrega comentarios directamente al archivo del plan, el agente revisa, se repite hasta que no queden preguntas abiertas. Típicamente: 1-6 iteraciones.

El prompt de guardia "do NOT implement anything yet" es crítico — sin él, Claude empezará a codear durante la planificación.

### 3. Markdown como Estado Mutable Compartido
Cita: "The markdown file acts as shared mutable state between you and the agent." Este es el insight clave — el archivo del plan no es solo documentación, es el artefacto de coordinación.

### 4. Feedback Conciso en la Fase de Implementación
Una vez aprobado el plan, la implementación es mecánica. Feedback corto ("that looks right", capturas de pantalla) es más efectivo que párrafos — las decisiones ya están tomadas.

### 5. Técnicas Complementarias
- Cherry-picking: implementar un subconjunto del plan
- Recorte de alcance: eliminar elementos antes de implementar
- Guía basada en referencia: "do it like auth.ts"
- Revertir y replantear: `git revert` + reiniciar con plan más acotado

---

## Fact-Check

| Afirmación | Verificada | Notas |
|------------|-----------|-------|
| El lenguaje enfático cambia la profundidad de investigación | ✓ Plausible | Consistente con principios de prompt engineering |
| Los archivos de plan sobreviven la compactación de contexto | ✓ Preciso | Los archivos son externos a la conversación |
| El "guard prompt" previene implementación prematura | ✓ Preciso | Las restricciones explícitas funcionan según lo documentado |
| 1-6 iteraciones de anotación típicas | ○ No verificado | Experiencia personal del autor, sin tamaño de muestra |

---

## Decisión de Integración

**Decisión**: Integrar (Puntuación 4) — Agregado como nueva sección en `guide/workflows/plan-driven.md`.

**Lo que se integró**:
- Sección "Advanced: Custom Markdown Plans (Boris Tane Pattern)"
- Diagrama de flujo de trabajo en tres fases (Research → Annotation Cycle → Implementation)
- Prompts de investigación enfática con justificación
- Diagrama del Annotation Cycle con criterios de salida
- Ejemplo de guard prompt
- Guía de implementación mecánica de la Fase 3
- Tabla de técnicas complementarias
- Tabla de decisión: `/plan` vs `.md` personalizado

**Referencias cruzadas agregadas**:
- `guide/methodologies.md` — nota después de la sección Plan-First
- `machine-readable/reference.yaml` — 4 entradas (patrón, fuente, autor)

---

## Lo que No Se Integró

- Cifras de costos específicas (no verificables para usuarios generales)
- Referencias a herramientas específicas de Cloudflare (no generalizables)
- Conteos exactos de iteraciones (demasiado anecdóticos sin tamaño de muestra)

---

## Atribución

> Boris Tane, Engineering Lead @ Cloudflare. Fuente: ["How I use Claude Code"](https://boristane.com/blog/how-i-use-claude-code/) (Feb 2026).
