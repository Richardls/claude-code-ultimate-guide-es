---
title: "Documentación de la Guía"
description: "Índice de todos los archivos de documentación principal para dominar Claude Code"
tags: [guide, reference]
---

# Documentación de la Guía

Documentación principal para dominar Claude Code.

## Contenidos

| Archivo | Descripción | Tiempo |
|---------|-------------|--------|
| [ultimate-guide.md](./ultimate-guide.md) | Referencia completa que cubre todas las funcionalidades de Claude Code | ~3 horas |
| [mcp-servers-ecosystem.md](./mcp-servers-ecosystem.md) | **Servidores MCP de la comunidad**: 8 servidores validados (Playwright, Semgrep, Kubernetes, etc.) con configuraciones de producción | 25 min |
| [third-party-tools.md](./third-party-tools.md) | **Herramientas de la comunidad**: GUIs, TUIs, gestores de configuración, rastreadores de tokens, interfaces alternativas | 15 min |
| [claude-code-releases.md](./claude-code-releases.md) | Historial oficial de releases (condensado) | 10 min |
| [known-issues.md](./known-issues.md) | **Rastreador de bugs críticos**: problemas de seguridad, consumo de tokens, reportes verificados de la comunidad | 15 min |
| [cheatsheet.md](./cheatsheet.md) | Referencia rápida imprimible de 1 página | 5 min |
| [visual-reference.md](./visual-reference.md) | Cheatsheet visual — diagramas ASCII para conceptos clave | 5 min |
| [diagrams/](./diagrams/) | **Serie de Diagramas Visuales**: 41 diagramas interactivos Mermaid para selección de modelos, ciclo de vida de agentes, seguridad, patrones multi-agente | 15 min |
| [architecture.md](./architecture.md) | Cómo funciona Claude Code internamente (bucle principal, herramientas, contexto) | 25 min |
| [learning-with-ai.md](./learning-with-ai.md) | Guía para juniors sobre cómo usar IA sin perder habilidades | 15 min |
| [adoption-approaches.md](./adoption-approaches.md) | Estrategias de implementación para equipos | 15 min |
| [agent-evaluation.md](./agent-evaluation.md) | **Métricas de calidad de agentes**: Medición de la efectividad de agentes personalizados con hooks, tests y ciclos de retroalimentación | 20 min |
| [data-privacy.md](./data-privacy.md) | Guía de retención de datos y privacidad | 10 min |
| [observability.md](./observability.md) | Monitoreo de sesiones y seguimiento de costos | 15 min |
| [methodologies.md](./methodologies.md) | Referencia de 15 metodologías de desarrollo (TDD, SDD, BDD, etc.) | 20 min |
| [security-hardening.md](./security-hardening.md) | Amenazas de seguridad, evaluación de MCP, defensa contra inyecciones | 25 min |
| [ai-traceability.md](./ai-traceability.md) | Atribución de IA, políticas de divulgación, git-ai, cumplimiento | 20 min |
| [devops-sre.md](./devops-sre.md) | Framework FIRE para diagnóstico de infraestructura y respuesta a incidentes | 30 min |
| [sandbox-isolation.md](./sandbox-isolation.md) | Sandboxes Docker, alternativas en la nube, flujos de autonomía seguros | 10 min |
| [ai-ecosystem.md](./ai-ecosystem.md) | Herramientas de IA complementarias (Perplexity, Gemini, Kimi, NotebookLM, TTS) | 30 min |
| [cowork.md](./cowork.md) | Claude Cowork: Resumen (consulta el [repositorio dedicado](https://github.com/FlorianBruniaux/claude-cowork-guide) para la documentación completa) | 5 min |
| [ai-roles.md](./ai-roles.md) | Mapeo de roles de IA: cuándo usar Claude Code vs Claude Desktop vs API | 10 min |
| [production-safety.md](./production-safety.md) | Seguridad en producción: guardrails, puertas de revisión, estrategias de rollback | 15 min |
| [remarkable-ai.md](./remarkable-ai.md) | Patrones de uso destacados de IA y técnicas para usuarios avanzados | 10 min |
| [sandbox-native.md](./sandbox-native.md) | Sandbox nativo de Claude Code: configuración y modelo de seguridad | 10 min |
| [search-tools-cheatsheet.md](./search-tools-cheatsheet.md) | Referencia rápida de herramientas de búsqueda: rg, grepai, Serena, ast-grep | 5 min |
| [workflows/](./workflows/) | Guías prácticas de flujos de trabajo para Claude Code | 30 min |

### Documentación de Cowork

Para trabajadores del conocimiento que usan Claude Cowork (escritorio agéntico):

| Recurso | Descripción |
|---------|-------------|
| **[Hub de Cowork](https://github.com/FlorianBruniaux/claude-cowork-guide/blob/main/README.md)** | Documentación completa de Cowork |
| [Primeros Pasos](https://github.com/FlorianBruniaux/claude-cowork-guide/blob/main/guide/01-getting-started.md) | Configuración y primer flujo de trabajo |
| [Capacidades](https://github.com/FlorianBruniaux/claude-cowork-guide/blob/main/guide/02-capabilities.md) | Qué puede y no puede hacer Cowork |
| [Guía de Seguridad](https://github.com/FlorianBruniaux/claude-cowork-guide/blob/main/guide/03-security.md) | Prácticas de uso seguro |
| [Biblioteca de Prompts](https://github.com/FlorianBruniaux/claude-cowork-guide/tree/main/prompts) | Más de 50 prompts listos para usar |
| [Cheatsheet](https://github.com/FlorianBruniaux/claude-cowork-guide/blob/main/reference/cheatsheet.md) | Referencia rápida de 1 página |

### Flujos de Trabajo

Guías prácticas para patrones de desarrollo efectivos:

| Archivo | Descripción |
|---------|-------------|
| [workflows/tdd-with-claude.md](./workflows/tdd-with-claude.md) | Desarrollo Guiado por Tests con Claude |
| [workflows/spec-first.md](./workflows/spec-first.md) | Desarrollo Spec-First (SDD) |
| [workflows/plan-driven.md](./workflows/plan-driven.md) | Uso efectivo del modo /plan |
| [workflows/iterative-refinement.md](./workflows/iterative-refinement.md) | Ciclos de mejora iterativa |
| [workflows/tts-setup.md](./workflows/tts-setup.md) | Agregar narración text-to-speech a Claude Code (18 min) |
| [workflows/task-management.md](./workflows/task-management.md) | Seguimiento de tareas multi-sesión, migración de TodoWrite |
| [workflows/agent-teams.md](./workflows/agent-teams.md) | Orquestación de equipos multi-agente para tareas complejas |
| [workflows/agent-teams-quick-start.md](./workflows/agent-teams-quick-start.md) | Guía de inicio rápido para patrones de equipos de agentes |
| [workflows/dual-instance-planning.md](./workflows/dual-instance-planning.md) | Planificación con doble instancia: Opus planifica, Sonnet ejecuta |
| [workflows/event-driven-agents.md](./workflows/event-driven-agents.md) | Patrones de coordinación de agentes basados en eventos |
| [workflows/plan-pipeline.md](./workflows/plan-pipeline.md) | Pipeline de plan completo: inicio, validación, ejecución |
| [workflows/design-to-code.md](./workflows/design-to-code.md) | Convertir Figma/wireframes en código funcional |
| [workflows/exploration-workflow.md](./workflows/exploration-workflow.md) | Exploración sistemática de bases de código desconocidas |
| [workflows/pdf-generation.md](./workflows/pdf-generation.md) | Generación de PDFs profesionales con Quarto/Typst |
| [workflows/search-tools-mastery.md](./workflows/search-tools-mastery.md) | Dominar flujos de trabajo combinados de rg, grepai, Serena, ast-grep |
| [workflows/skeleton-projects.md](./workflows/skeleton-projects.md) | Usar repositorios probados como andamiaje para nuevos proyectos |
| [workflows/talk-pipeline.md](./workflows/talk-pipeline.md) | Pipeline de 6 etapas para preparación de charlas: material crudo a diapositivas |
| [workflows/team-ai-instructions.md](./workflows/team-ai-instructions.md) | Escalar CLAUDE.md en equipos de múltiples desarrolladores |

## Orden de Lectura Recomendado

1. **Usuarios nuevos**: Comienza con la sección de Inicio Rápido en `ultimate-guide.md`
2. **Referencia diaria**: Imprime `cheatsheet.md`
3. **Líderes de equipo**: Lee `adoption-approaches.md` para estrategias de implementación

---

*Volver al [README principal](../README.md)*
