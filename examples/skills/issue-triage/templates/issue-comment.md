# Plantillas de Comentarios para Issues

Usa estas plantillas para generar comentarios en issues de GitHub durante la Fase 3 de `/issue-triage`. Los comentarios se publican en **inglés** (audiencia internacional).

---

## Plantilla 1 — Acuse de Recibo / Solicitud de Información

Usar cuando: la issue es `Poco Clara` o `needs-info`, el body no tiene contexto, faltan pasos de reproducción.

```markdown
Thanks for opening this issue!

To help us investigate, could you provide the following?

- **Steps to reproduce**: A minimal sequence of actions that triggers the behavior
- **Expected behavior**: What you expected to happen
- **Actual behavior**: What actually happened
- **Environment**: OS, version, relevant config (if applicable)

Once we have this information, we can prioritize and route the issue appropriately.

---
*Triaged via Claude Code /issue-triage*
```

---

## Plantilla 2 — Duplicado

Usar cuando: la similitud de Jaccard >= 60% con una issue abierta o cerrada recientemente.

```markdown
Thanks for reporting this! After reviewing the backlog, this appears to be a duplicate of #{original_number}.

{original_number} is tracking the same underlying behavior: {one-sentence description of original}.

I'm closing this issue to consolidate discussion there. If you believe this is a distinct issue with different root cause or scope, please reopen with additional context explaining the difference.

---
*Triaged via Claude Code /issue-triage*
```

---

## Plantilla 3 — Cierre por Inactividad

Usar cuando: la issue no ha tenido actividad por >90 días y no tiene asignado, o no ha habido respuesta a una solicitud de información previa por >30 días.

```markdown
This issue has been inactive for {days} days without updates or response.

We're closing it to keep the backlog actionable. If this is still relevant to you, please reopen and provide:

- Current status: is this still reproducible?
- Any additional context or workarounds you've found

We're happy to pick this back up if it's still blocking you.

---
*Triaged via Claude Code /issue-triage*
```

---

## Plantilla 4 — Cierre por Fuera de Alcance

Usar cuando: la issue describe funcionalidad claramente fuera del alcance declarado del proyecto.

```markdown
Thanks for the suggestion! After review, this falls outside the current scope of this project.

{Briefly explain why — e.g., "This project focuses on X; Y is handled by Z" or "This would require changes to the underlying architecture that are not planned."}

You might find what you're looking for in:
- {alternative project or tool if known}
- {documentation link if relevant}

Feel free to open a discussion if you'd like to explore this further.

---
*Triaged via Claude Code /issue-triage*
```

---

## Reglas de Formato

**Tono**: Profesional, directo, respetuoso. El reportero invirtió tiempo en crear la issue.

**Reglas**:
- Nunca insinuar que el reportero se equivocó o perdió el tiempo
- Ser específico al referenciar duplicados (título + número, no solo número)
- Para cierre por inactividad: siempre invitar a reabrir — no hacerlo sentir permanente
- Para fuera de alcance: ofrecer una alternativa cuando sea posible, aunque sea vaga
- Sin superlativos ("excelente issue", "reporte increíble") — solo hechos

**Puntos de personalización** (reemplazar en todas las plantillas):
- `{original_number}`: número de issue del duplicado canónico
- `{one-sentence description}`: resumen corto de la issue original
- `{days}`: días desde la última actividad (de `updatedAt`)
- Explicaciones inline marcadas con `{...}`: siempre completar antes de publicar

**Firma** (requerida en todos los comentarios):
```
*Triaged via Claude Code /issue-triage*
```
