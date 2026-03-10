# Lista de seguimiento

Recursos monitoreados pero aún no integrados en la guía. Re-evaluación dirigida por eventos (no basada en tiempo).

## Ciclo de vida

```
Nuevo recurso → /eval-resource
  Puntuación >= 3 pero no listo → Seguimiento activo
  Puntuación < 3               → Descartado (o no listado)

Disparador alcanzado → re-evaluación → Integrar (Graduado) / Descartar (Descartado)
```

## Seguimiento activo

| Recurso | Tipo | Agregado | Por qué monitorear | Disparador de re-evaluación |
|---------|------|----------|--------------------|-----------------------------|
| [save-webpage-to-obsidian](https://github.com/benoitvx/claude-skill-save-webpage-to-obsidian) | Skill | 2026-02-25 | Skill de Claude Code que archiva artículos web en un vault de Obsidian (extracción dual: Chrome MCP + WebFetch). Patrón dual-strategy interesante pero config hardcodeada, seguridad no abordada, sin métricas de adopción. Puntuación 2/5. | >200 stars en GitHub |
| [fp.dev](https://fp.dev/) | Tool | 2026-02-22 | Issue tracking agent-native para Claude Code. Un verdadero diferenciador (issues .md git-committables) pero adopción insuficiente, solo Apple Silicon, redundante con Tasks API. Puntuación 2/5. | Stars de GitHub visibles + cadencia de releases + write-up de practicante en producción |
| [ICM](https://github.com/rtk-ai/icm) | MCP | 2026-02-12 | Pre-v1 (1 star, 11 commits) | Primera release + >20 stars |
| [System Prompts](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) | Tool | 2026-01-26 | Redundante con fuentes oficiales. Re-evaluado 2026-02-13 (actualización Opus 4.6): sigue en 2/5. | Anthropic confirma que los prompts del CLI no se publican |
| [o16g — Outcome Engineering](https://o16g.com/) | Manifesto | 2026-02-13 | Framework emergente de Cory Ondrejka (CTO Onebrief, co-creador Second Life, ex-VP Google/Meta). 16 principios para pasar de "escribir código" a "ingeniería de resultados". Respaldo de Honeycomb. Sin contenido específico de Claude Code aún. Potencial memético (nomenclatura sigue patrón i18n/k8s). | Término adoptado en >3 recursos independientes de ingeniería IA O el autor publica implementación específica de herramientas |

## Graduados

Recursos que pasaron de seguimiento a integrados en la guía.

| Recurso | Graduado | Evaluación |
|---------|----------|------------|

## Descartados

Recursos removidos del seguimiento después de re-evaluación.

| Recurso | Descartado | Razón |
|---------|-----------|-------|
