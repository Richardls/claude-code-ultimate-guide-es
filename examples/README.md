---
title: "Ejemplos de Claude Code"
description: "Templates anotados que enseñan por qué funcionan los patrones, con compromisos y alternativas"
tags: [template, referencia, workflows, arquitectura]
---

# Ejemplos de Claude Code

Templates anotados que te enseñan **por qué** funcionan los patrones, no solo cómo configurarlos. Cada template incluye comentarios que explican compromisos, alternativas y cuándo desviarse.

> **[Explorar el Catálogo Interactivo](./index.html)** — Visualiza, copia y descarga todos los templates con resaltado de sintaxis

## Estructura

| Carpeta | Descripción | Cantidad |
|---------|-------------|----------|
| [`agents/`](./agents/) | Personalidades de IA personalizadas para tareas especializadas | 14 + 2 colecciones |
| [`commands/`](./commands/) | Slash commands (automatización de flujos de trabajo) | 31 |
| [`hooks/`](./hooks/) | Scripts de seguridad y automatización basados en eventos | 34 |
| [`skills/`](./skills/) | Módulos de conocimiento reutilizables — [9 en SkillHub](https://skills.palebluedot.live/owner/FlorianBruniaux) | 17 |
| [`claude-md/`](./claude-md/) | Perfiles de configuración CLAUDE.md | 7 |
| [`config/`](./config/) | Configuraciones, MCP, templates de git | 8 |
| [`memory/`](./memory/) | Templates de archivos de memoria CLAUDE.md | 2 |
| [`rules/`](./rules/) | Reglas de comportamiento para patrones de revisión comunes | 5 |
| [`scripts/`](./scripts/) | Scripts de diagnóstico y utilidades | 16 |
| [`team-config/`](./team-config/) | Templates de incorporación de equipos | 3 |
| [`templates/`](./templates/) | Templates de sesiones y flujos de trabajo | 1 |
| [`github-actions/`](./github-actions/) | Flujos de trabajo CI/CD | 4 |
| [`workflows/`](./workflows/) | Flujos de trabajo de desarrollo avanzados | 3 |
| [`plugins/`](./plugins/) | Plugins de la comunidad (SE-CoVe, claude-mem) | 2 |
| [`integrations/`](./integrations/) | Integraciones con herramientas externas (Agent Vibes TTS) | 1 |
| [`mcp-configs/`](./mcp-configs/) | Configuraciones de servidores MCP | 1 |
| [`modes/`](./modes/) | Modos de comportamiento (SuperClaude) | 1 |
| [`semantic-anchors/`](./semantic-anchors/) | Vocabulario preciso para mejores resultados de LLM | 1 |
| [`multi-provider/`](./multi-provider/) | Puente multi-proveedor → [repositorio dedicado](https://github.com/FlorianBruniaux/cc-copilot-bridge) | — |

## Inicio Rápido

1. Copia el template que necesites
2. Personalízalo para tu proyecto
3. Colócalo en la ubicación correcta (consulta las rutas a continuación)

## Ubicaciones de Archivos

| Tipo | Ubicación en Proyecto | Ubicación Global |
|------|----------------------|------------------|
| Agents | `.claude/agents/` | `~/.claude/agents/` |
| Skills | `.claude/skills/` | `~/.claude/skills/` |
| Commands | `.claude/commands/` | `~/.claude/commands/` |
| Hooks | `.claude/hooks/` | `~/.claude/hooks/` |
| Config | `.claude/` | `~/.claude/` |
| Memory | `./CLAUDE.md` o `.claude/CLAUDE.md` | `~/.claude/CLAUDE.md` |
| Modes | — | `~/.claude/MODE_*.md` |

> **Windows**: Reemplaza `~/.claude/` con `%USERPROFILE%\.claude\`

## Índice de Templates

### Agents (16)

| Archivo | Propósito | Modelo |
|---------|-----------|--------|
| [code-reviewer.md](./agents/code-reviewer.md) | Revisión exhaustiva de código | Sonnet |
| [test-writer.md](./agents/test-writer.md) | Generación de tests TDD/BDD | Sonnet |
| [security-auditor.md](./agents/security-auditor.md) | Detección de vulnerabilidades de seguridad | Sonnet |
| [refactoring-specialist.md](./agents/refactoring-specialist.md) | Refactorización de código limpio | Sonnet |
| [output-evaluator.md](./agents/output-evaluator.md) | Puerta de calidad LLM-as-a-Judge | Haiku |
| [devops-sre.md](./agents/devops-sre.md) | Solución de problemas de infraestructura con el framework FIRE | Sonnet |
| [planner.md](./agents/planner.md) | Planificación estratégica — solo lectura, antes de la implementación | Opus |
| [implementer.md](./agents/implementer.md) | Ejecución mecánica — alcance acotado | Haiku |
| [architecture-reviewer.md](./agents/architecture-reviewer.md) | Revisión de arquitectura y diseño — solo lectura | Opus |
| [adr-writer.md](./agents/adr-writer.md) | Generador de Architecture Decision Records — solo lectura | Opus |
| [integration-reviewer.md](./agents/integration-reviewer.md) | Validador de integración en tiempo de ejecución — solo lectura | Sonnet |
| [plan-challenger.md](./agents/plan-challenger.md) | Revisión adversarial de planes en 5 dimensiones — solo lectura | Sonnet |
| [planning-coordinator.md](./agents/planning-coordinator.md) | Agente de síntesis para equipos de investigación dinámicos — solo lectura | Sonnet |
| [security-patcher.md](./agents/security-patcher.md) | Aplicar parches de seguridad desde hallazgos de auditoría — propone para revisión | Sonnet |
| [analytics-with-eval/](./agents/analytics-with-eval/) | Colección: agente de analytics + hooks de evaluación | — |
| [cyber-defense/](./agents/cyber-defense/) | Colección: detector de anomalías, ingestor de logs, clasificador de riesgo, reportador de amenazas | — |

### Skills (17) — [9 en SkillHub](https://skills.palebluedot.live/owner/FlorianBruniaux)

| Archivo | Propósito |
|---------|-----------|
| [design-patterns/](./skills/design-patterns/) | Detectar y analizar patrones de diseño GoF con sugerencias adaptadas al stack |
| [tdd-workflow.md](./skills/tdd-workflow.md) | Proceso de Test-Driven Development |
| [security-checklist.md](./skills/security-checklist.md) | Verificaciones de seguridad OWASP Top 10 |
| [pdf-generator.md](./skills/pdf-generator.md) | Generación profesional de PDF (Quarto/Typst) |
| [voice-refine/](./skills/voice-refine/) | Refinamiento de voz de escritura con ejemplos antes/después |
| [ast-grep-patterns.md](./skills/ast-grep-patterns.md) | Patrones de búsqueda de código basados en AST |
| [rtk-optimizer/](./skills/rtk-optimizer/) | Análisis de optimización de tokens RTK |
| [audit-agents-skills/](./skills/audit-agents-skills/) | Auditoría de calidad para agents, skills y commands |
| [skill-creator/](./skills/skill-creator/) | Crear nuevos skills con estructura adecuada y mejores prácticas |
| [landing-page-generator/](./skills/landing-page-generator/) | Generar landing pages listas para deploy desde cualquier repositorio |
| [ccboard/](./skills/ccboard/) | Dashboard TUI/Web integral para monitoreo de Claude Code |
| [guide-recap/](./skills/guide-recap/) | Transformar entradas del CHANGELOG en contenido social (LinkedIn, Twitter/X, Slack) |
| [release-notes-generator/](./skills/release-notes-generator/) | Generar notas de release en 3 formatos desde commits de git |
| [pr-triage/](./skills/pr-triage/) | Gestión de backlog de PRs en 4 fases (auditoría, revisión profunda, comentarios validados, configuración de worktree) |
| [issue-triage/](./skills/issue-triage/) | Gestión de backlog de issues en 3 fases (auditoría, análisis profundo, acciones validadas) |
| [cyber-defense-team/](./skills/cyber-defense-team/) | Orquestación de equipo de ciberdefensa multi-agente |
| [talk-pipeline/](./skills/talk-pipeline/) | Pipeline de 6 etapas: material bruto a diapositivas vía Kimi |

### Commands (31)

| Archivo | Disparador | Propósito |
|---------|-----------|-----------|
| [commit.md](./commands/commit.md) | `/commit` | Mensajes de commit convencionales |
| [pr.md](./commands/pr.md) | `/pr` | Crear PRs bien estructurados con análisis de alcance |
| [review-pr.md](./commands/review-pr.md) | `/review-pr` | Flujo de trabajo de revisión de PR |
| [release-notes.md](./commands/release-notes.md) | `/release-notes` | Generar notas de release en 3 formatos |
| [sonarqube.md](./commands/sonarqube.md) | `/sonarqube` | Analizar problemas de calidad de SonarCloud para PRs |
| [generate-tests.md](./commands/generate-tests.md) | `/generate-tests` | Generación de tests |
| [git-worktree.md](./commands/git-worktree.md) | `/git-worktree` | Configuración aislada de git worktree |
| [git-worktree-status.md](./commands/git-worktree-status.md) | `/git-worktree-status` | Verificar tareas de verificación en segundo plano del worktree |
| [git-worktree-remove.md](./commands/git-worktree-remove.md) | `/git-worktree-remove` | Eliminación segura de worktree con verificaciones de merge |
| [git-worktree-clean.md](./commands/git-worktree-clean.md) | `/git-worktree-clean` | Limpieza masiva de worktrees obsoletos |
| [diagnose.md](./commands/diagnose.md) | `/diagnose` | Asistente interactivo de diagnóstico (FR/EN) |
| [validate-changes.md](./commands/validate-changes.md) | `/validate-changes` | Validación pre-commit LLM-as-a-Judge |
| [catchup.md](./commands/catchup.md) | `/catchup` | Restaurar contexto después de /clear |
| [security.md](./commands/security.md) | `/security` | Auditoría rápida de seguridad OWASP |
| [security-check.md](./commands/security-check.md) | `/security-check` | Escaneo de configuración vs amenazas conocidas (~30s) |
| [security-audit.md](./commands/security-audit.md) | `/security-audit` | Auditoría completa en 6 fases con puntuación /100 |
| [update-threat-db.md](./commands/update-threat-db.md) | `/update-threat-db` | Investigar y actualizar inteligencia de amenazas |
| [audit-agents-skills.md](./commands/audit-agents-skills.md) | `/audit-agents-skills` | Auditoría de calidad para configuración `.claude/` |
| [sandbox-status.md](./commands/sandbox-status.md) | `/sandbox-status` | Verificación del estado de aislamiento del sandbox |
| [refactor.md](./commands/refactor.md) | `/refactor` | Mejoras de código basadas en SOLID |
| [explain.md](./commands/explain.md) | `/explain` | Explicaciones de código (3 niveles de profundidad) |
| [optimize.md](./commands/optimize.md) | `/optimize` | Análisis de rendimiento y hoja de ruta |
| [ship.md](./commands/ship.md) | `/ship` | Checklist pre-deploy |
| [learn/quiz.md](./commands/learn/quiz.md) | `/learn:quiz` | Auto-evaluación para aprender conceptos |
| [learn/teach.md](./commands/learn/teach.md) | `/learn:teach` | Explicaciones de conceptos paso a paso |
| [learn/alternatives.md](./commands/learn/alternatives.md) | `/learn:alternatives` | Comparar diferentes enfoques |
| [audit-codebase.md](./commands/audit-codebase.md) | `/audit-codebase` | Auditoría de salud del codebase puntuando 7 categorías |
| [plan-start.md](./commands/plan-start.md) | `/plan-start` | Planificación en 5 fases: análisis de PRD, revisión de diseño, decisiones técnicas, equipo de investigación, métricas |
| [plan-execute.md](./commands/plan-execute.md) | `/plan-execute` | Ejecutar plan validado: aislamiento en worktree, scaffolding TDD, agentes paralelos, creación de PR |
| [plan-validate.md](./commands/plan-validate.md) | `/plan-validate` | Validación de plan en 2 capas: verificaciones estructurales + agentes especialistas, auto-corrección de problemas |
| [review-plan.md](./commands/review-plan.md) | `/review-plan` | Revisión estructurada de plan en 4 ejes antes de escribir código |

### Hooks (34)

Seguridad primero: 12 hooks de seguridad, 8 hooks de productividad, 5 hooks de automatización, 5 hooks de monitoreo.

**Hooks de Seguridad** (13 bash):

| Archivo | Evento | Propósito |
|---------|--------|-----------|
| [dangerous-actions-blocker.sh](./hooks/bash/dangerous-actions-blocker.sh) | PreToolUse | Bloquear `rm -rf`, force-push, operaciones en producción |
| [prompt-injection-detector.sh](./hooks/bash/prompt-injection-detector.sh) | PreToolUse | Detectar patrones de inyección en prompts |
| [unicode-injection-scanner.sh](./hooks/bash/unicode-injection-scanner.sh) | PreToolUse | Detectar zero-width, sobreescritura RTL, escape ANSI |
| [repo-integrity-scanner.sh](./hooks/bash/repo-integrity-scanner.sh) | PreToolUse | Escanear README/package.json en busca de inyección oculta |
| [security-check.sh](./hooks/bash/security-check.sh) | PreToolUse | Bloquear secretos en comandos |
| [sandbox-validation.sh](./hooks/bash/sandbox-validation.sh) | PreToolUse | Validar aislamiento del sandbox |
| [file-guard.sh](./hooks/bash/file-guard.sh) | PreToolUse | Proteger archivos sensibles de modificación |
| [permission-request.sh](./hooks/bash/permission-request.sh) | PreToolUse | Flujo explícito de permisos para operaciones riesgosas |
| [mcp-config-integrity.sh](./hooks/bash/mcp-config-integrity.sh) | SessionStart | Verificar hash de configuración MCP (protección CVE) |
| [claudemd-scanner.sh](./hooks/bash/claudemd-scanner.sh) | SessionStart | Detectar ataques de inyección en CLAUDE.md |
| [output-secrets-scanner.sh](./hooks/bash/output-secrets-scanner.sh) | PostToolUse | Prevenir API keys/tokens en respuestas de Claude |
| [pre-commit-secrets.sh](./hooks/bash/pre-commit-secrets.sh) | Git hook | Bloquear secretos antes de que entren en commits |
| [security-gate.sh](./hooks/bash/security-gate.sh) | PreToolUse | Detectar patrones de código vulnerable antes de escribir en archivos fuente |

**Hooks de Productividad** (10):

| Archivo | Evento | Propósito |
|---------|--------|-----------|
| [auto-format.sh](./hooks/bash/auto-format.sh) | PostToolUse | Auto-formatear después de ediciones (Prettier, Black, go fmt) |
| [auto-checkpoint.sh](./hooks/bash/auto-checkpoint.sh) | PostToolUse | Auto-checkpoint del trabajo a intervalos |
| [typecheck-on-save.sh](./hooks/bash/typecheck-on-save.sh) | PostToolUse | Ejecutar verificaciones de TypeScript al guardar |
| [test-on-change.sh](./hooks/bash/test-on-change.sh) | PostToolUse | Ejecutar tests al cambiar archivos |
| [rtk-auto-wrapper.sh](./hooks/bash/rtk-auto-wrapper.sh) | PreToolUse | Envolver comandos automáticamente con RTK para ahorro de tokens |
| [rtk-baseline.sh](./hooks/bash/rtk-baseline.sh) | SessionStart | Guardar línea base RTK para seguimiento de ahorros de sesión |
| [setup-init.sh](./hooks/bash/setup-init.sh) | SessionStart | Inicializar entorno de sesión |
| [subagent-stop.sh](./hooks/bash/subagent-stop.sh) | Stop | Limpiar recursos de sub-agentes |
| [auto-rename-session.sh](./hooks/bash/auto-rename-session.sh) | SessionEnd | Generación de título de sesión con IA (Haiku) |
| [velocity-governor.sh](./hooks/bash/velocity-governor.sh) | PreToolUse | Limitar velocidad de llamadas a herramientas para evitar throttling de API |

**Hooks de Monitoreo** (6):

| Archivo | Evento | Propósito |
|---------|--------|-----------|
| [output-validator.sh](./hooks/bash/output-validator.sh) | PostToolUse | Validación heurística de salida |
| [session-logger.sh](./hooks/bash/session-logger.sh) | PostToolUse | Registrar operaciones para monitoreo |
| [session-summary.sh](./hooks/bash/session-summary.sh) | SessionEnd | Mostrar estadísticas de sesión (duración, herramientas, costo, ahorros RTK) |
| [session-summary-config.sh](./hooks/bash/session-summary-config.sh) | CLI tool | Configurar secciones y visualización de session-summary |
| [learning-capture.sh](./hooks/bash/learning-capture.sh) | Stop | Solicitar captura de aprendizaje diario |
| [privacy-warning.sh](./hooks/bash/privacy-warning.sh) | PostToolUse | Advertir sobre posibles fugas de privacidad |

**Notificaciones y TTS** (3):

| Archivo | Evento | Propósito |
|---------|--------|-----------|
| [notification.sh](./hooks/bash/notification.sh) | Notification | Alertas sonoras contextuales de macOS |
| [tts-selective.sh](./hooks/bash/tts-selective.sh) | PostToolUse | Text-to-speech para salidas seleccionadas |
| [pre-commit-evaluator.sh](./hooks/bash/pre-commit-evaluator.sh) | Git hook | LLM-as-a-Judge pre-commit |

**PowerShell** (2):

| Archivo | Evento | Propósito |
|---------|--------|-----------|
| [security-check.ps1](./hooks/powershell/security-check.ps1) | PreToolUse | Bloquear secretos en comandos |
| [auto-format.ps1](./hooks/powershell/auto-format.ps1) | PostToolUse | Auto-formatear después de ediciones |

> **Consulta [hooks/README.md](./hooks/README.md) para documentación completa, ejemplos de configuración y patrones de endurecimiento de seguridad**

### Config (8)

| Archivo | Propósito |
|---------|-----------|
| [settings.json](./config/settings.json) | Configuración de hooks |
| [mcp.json](./config/mcp.json) | Configuración de servidores MCP |
| [.gitignore-claude](./config/.gitignore-claude) | Patrones de git ignore |
| [CONTRIBUTING-ai-disclosure.md](./config/CONTRIBUTING-ai-disclosure.md) | Template de divulgación de IA para CONTRIBUTING.md |
| [PULL_REQUEST_TEMPLATE-ai.md](./config/PULL_REQUEST_TEMPLATE-ai.md) | Template de PR con atribución de IA |
| [sandbox-native.json](./config/sandbox-native.json) | Configuración nativa del sandbox de Claude Code |
| [settings-personalization.json](./config/settings-personalization.json) | Personalización de UI: verbos del spinner, carrusel de tips personalizados |
| [settings.local.json.example](./config/settings.local.json.example) | Ejemplo de sobreescrituras locales (en gitignore) |

### Memory (2)

| Archivo | Propósito |
|---------|-----------|
| [CLAUDE.md.project-template](./memory/CLAUDE.md.project-template) | Memoria de proyecto de equipo |
| [CLAUDE.md.personal-template](./memory/CLAUDE.md.personal-template) | Memoria global personal |

### Configuraciones CLAUDE.md (7)

| Archivo | Propósito |
|---------|-----------|
| [learning-mode.md](./claude-md/learning-mode.md) | Configuración de desarrollo orientada al aprendizaje |
| [devops-sre.md](./claude-md/devops-sre.md) | Configuración de proyecto DevOps/SRE |
| [product-designer.md](./claude-md/product-designer.md) | Configuración de flujo de trabajo de diseñador de producto |
| [tts-enabled.md](./claude-md/tts-enabled.md) | Configuración con text-to-speech habilitado |
| [rtk-optimized.md](./claude-md/rtk-optimized.md) | Configuración optimizada para tokens RTK |
| [session-naming.md](./claude-md/session-naming.md) | Auto-renombrar sesiones con títulos descriptivos para trabajo paralelo |
| [design-reference-file.md](./claude-md/design-reference-file.md) | Contexto de brand-book y UI kit para generación consistente de UI |

> **Consulta [guide/learning-with-ai.md](../guide/learning-with-ai.md) para documentación del modo aprendizaje**
> **Consulta [guide/devops-sre.md](../guide/devops-sre.md) para la guía DevOps/SRE**

### Scripts (16)

| Archivo | Propósito | Salida |
|---------|-----------|--------|
| [audit-scan.sh](./scripts/audit-scan.sh) | Escáner rápido de auditoría de configuración | JSON / Humano |
| [check-claude.sh](./scripts/check-claude.sh) | Diagnóstico de salud (macOS/Linux) | Humano |
| [check-claude.ps1](./scripts/check-claude.ps1) | Diagnóstico de salud (Windows) | Humano |
| [clean-reinstall-claude.sh](./scripts/clean-reinstall-claude.sh) | Procedimiento de reinstalación limpia (macOS/Linux) | Humano |
| [clean-reinstall-claude.ps1](./scripts/clean-reinstall-claude.ps1) | Procedimiento de reinstalación limpia (Windows) | Humano |
| [session-stats.sh](./scripts/session-stats.sh) | Analizar logs y costos de sesión | JSON / Humano |
| [session-search.sh](./scripts/session-search.sh) | Búsqueda rápida y reanudación de sesión | Humano |
| [cc-sessions.py](./scripts/cc-sessions.py) | Búsqueda avanzada de sesiones con indexación incremental | Humano |
| [fresh-context-loop.sh](./scripts/fresh-context-loop.sh) | Auto-reiniciar sesiones en límites de contexto | Humano |
| [bridge.py](./scripts/bridge.py) | Puente de planes entre sesiones | JSON |
| [bridge-plan-schema.json](./scripts/bridge-plan-schema.json) | JSON Schema para formato bridge plan v1 | — |
| [migrate-arguments-syntax.sh](./scripts/migrate-arguments-syntax.sh) | Migrar sintaxis de argumentos v1 → v2 (bash) | Humano |
| [migrate-arguments-syntax.ps1](./scripts/migrate-arguments-syntax.ps1) | Migrar sintaxis de argumentos v1 → v2 (PowerShell) | Humano |
| [rtk-benchmark.sh](./scripts/rtk-benchmark.sh) | Benchmark de ahorros de tokens RTK | Humano |
| [sync-claude-config.sh](./scripts/sync-claude-config.sh) | Sincronizar configuración de Claude entre máquinas | Humano |
| [sonnetplan.sh](./scripts/sonnetplan.sh) | Alias para ejecutar Claude con Sonnet en lugar de Opus (optimización de costos) | Humano |

> **Consulta [scripts/README.md](./scripts/README.md) para uso detallado**

### Rules (5)

| Archivo | Propósito |
|---------|-----------|
| [architecture-review.md](./rules/architecture-review.md) | Reglas para sesiones de revisión de arquitectura |
| [code-quality-review.md](./rules/code-quality-review.md) | Reglas para sesiones de revisión de calidad de código |
| [first-principles.md](./rules/first-principles.md) | Reglas de razonamiento desde primeros principios |
| [performance-review.md](./rules/performance-review.md) | Reglas para sesiones de revisión de rendimiento |
| [test-review.md](./rules/test-review.md) | Reglas para sesiones de revisión de tests |

### Team Config (3)

| Archivo | Propósito |
|---------|-----------|
| [claude-skeleton.md](./team-config/claude-skeleton.md) | Esqueleto mínimo de CLAUDE.md para nuevos miembros del equipo |
| [profile-template.yaml](./team-config/profile-template.yaml) | Template de ensamblaje de perfiles para equipos multi-herramienta |
| [sync-script.ts](./team-config/sync-script.ts) | Sincronizar configuración de Claude entre máquinas del equipo |

### Templates (1)

| Archivo | Propósito |
|---------|-----------|
| [session-handoff-lorenz.md](./templates/session-handoff-lorenz.md) | Template de traspaso de sesión para continuidad de contexto |

### GitHub Actions (4)

| Archivo | Disparador | Propósito |
|---------|-----------|-----------|
| [claude-code-review.yml](./github-actions/claude-code-review.yml) ⭐ | PR open/sync + comentario `/claude-review` | Revisión basada en prompt (prompt externalizado + protocolo anti-alucinación) |
| [claude-pr-auto-review.yml](./github-actions/claude-pr-auto-review.yml) | PR open/update | Revisión automática de código con comentarios inline |
| [claude-security-review.yml](./github-actions/claude-security-review.yml) | PR open/update | Escaneo enfocado en seguridad (OWASP) |
| [claude-issue-triage.yml](./github-actions/claude-issue-triage.yml) | Issue opened | Auto-triage con etiquetas y severidad |

> **Consulta [github-actions/README.md](./github-actions/README.md) para instrucciones de configuración y personalización**

### Workflows (3)

| Archivo | Propósito |
|---------|-----------|
| [database-branch-setup.md](./workflows/database-branch-setup.md) | Desarrollo aislado de features con ramas de base de datos (Neon/PlanetScale) |
| [memory-stack-integration.md](./workflows/memory-stack-integration.md) | Flujo de trabajo multi-día con herramientas de memoria (claude-mem + Serena + grepai) |
| [remotion-quickstart.md](./workflows/remotion-quickstart.md) | Flujo de trabajo de generación de video con Remotion |

### Plugins (2)

| Archivo | Propósito |
|---------|-----------|
| [se-cove.md](./plugins/se-cove.md) | Chain-of-Verification para revisión independiente de código (Meta AI, ACL 2024) |
| [claude-mem.md](./plugins/claude-mem.md) | Plugin de gestión de memoria persistente |

### Integraciones (1)

| Herramienta | Propósito |
|-------------|-----------|
| [Agent Vibes TTS](./integrations/agent-vibes/) | Narración text-to-speech para respuestas de Claude Code |

> **Consulta [agent-vibes/README.md](./integrations/agent-vibes/README.md) para instalación y catálogo de voces**

### MCP Configs (1)

| Archivo | Propósito |
|---------|-----------|
| [figma.json](./mcp-configs/figma.json) | Configuración de servidor MCP de Figma |

### Modes (1)

| Archivo | Propósito | Activación |
|---------|-----------|------------|
| [MODE_Learning.md](./modes/MODE_Learning.md) | Explicaciones justo a tiempo | flag `--learn` |

> **Consulta [modes/README.md](./modes/README.md) para instalación y referencia del framework SuperClaude**

### Semantic Anchors (1)

| Archivo | Propósito |
|---------|-----------|
| [anchor-catalog.md](./semantic-anchors/anchor-catalog.md) | Catálogo completo de términos técnicos precisos para prompting |

> **Consulta la [Sección 2.7](../guide/ultimate-guide.md#27-semantic-anchors) en la guía para saber cómo usar semantic anchors**

### Multi-Provider Bridge

| Herramienta | Propósito |
|-------------|-----------|
| [cc-copilot-bridge](./multi-provider/) | Puente de GitHub Copilot a Claude Code CLI para acceso de tarifa plana |

> Movido a repositorio dedicado: [github.com/FlorianBruniaux/cc-copilot-bridge](https://github.com/FlorianBruniaux/cc-copilot-bridge)

---

*Consulta la [guía principal](../guide/ultimate-guide.md) para explicaciones detalladas, o la [guía de arquitectura](../guide/architecture.md) para entender cómo funciona Claude Code internamente.*
