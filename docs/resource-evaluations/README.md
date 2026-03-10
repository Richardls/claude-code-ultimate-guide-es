# Evaluaciones de Recursos

Esta carpeta contiene las evaluaciones de recursos externos (artículos, videos, discusiones) para determinar su relevancia para el Claude Code Ultimate Guide.

## Metodología

Cada recurso se evalúa según un sistema de puntuación estandarizado y es cuestionado por un agente técnico para garantizar la objetividad.

### Grilla de puntuación (sobre 5)

| Puntuación | Significado | Acción |
|-------|---------------|--------|
| 5 | **Crítico** - Avance importante, integrar inmediatamente | Integrar en menos de 24h |
| 4 | **Alto Valor** - Nueva capacidad o mejora importante | Integrar en menos de 1 semana |
| 3 | **Moderado** - Adición útil pero no urgente | Integrar si hay tiempo disponible |
| 2 | **Marginal** - Información secundaria o caso de uso nicho | No integrar (o mención mínima) |
| 1 | **Bajo** - Redundante, incorrecto o fuera de tema | Rechazar |

### Proceso

1. **Análisis inicial**: Extracción de hechos, verificación de fuentes
2. **Puntuación**: Asignación de un puntaje con justificación
3. **Cuestionamiento**: El agente technical-writer cuestiona el puntaje
4. **Decisión final**: Integración o rechazo con trazabilidad

### Nomenclatura de archivos

Formato: `[topic-slug].md` (fecha eliminada para estabilidad de enlaces)

Ejemplo: `remotion-claude-code-video.md`

## Documentos de Trabajo

Los documentos de trabajo brutos (prompts de Perplexity, auditorías de clientes) permanecen en `claudedocs/resource-evaluations/` (en gitignore).

## Índice de Evaluaciones

| Recurso | Puntuación Inicial | Puntuación Final | Decisión | Archivo |
|-----------|---------------|-------------|----------|---------|
| **Anthropic Releases** (Jan 16-23, 2026) | - | - | ✅ Seguimiento regular | [anthropic-releases-jan16-23-2026.md](./anthropic-releases-jan16-23-2026.md) |
| **AST-grep** (Flavien Métivier) | 3/5 | **4/5** | ✅ Integrar workflow | [astgrep-flavien-metivier.md](./astgrep-flavien-metivier.md) |
| **MCP Apps** (SEP-1865) | 3/5 | **4/5** | ✅ Integrado (arquitectura + guía) | [mcp-apps-announcement.md](./mcp-apps-announcement.md) |
| **Boris Cherny** (Cowork Video) | 4/5 | **4/5** | ✅ Integrado (modelos mentales) | [boris-cowork-video-eval.md](./boris-cowork-video-eval.md) |
| **Clawdbot** (Twitter Analysis) | 2/5 | **2/5** | ⚠️ Solo vigilancia | [clawdbot-twitter-analysis.md](./clawdbot-twitter-analysis.md) |
| **GSD** (Getting Shit Done) | 4/5 | **4/5** | ✅ Integrado (workflow) | [gsd-evaluation.md](./gsd-evaluation.md) |
| **Nick Jensen Plugins** | 3/5 | **3/5** | ✅ Mención | [nick-jensen-plugins.md](./nick-jensen-plugins.md) |
| **Prompt Repetition Paper** | 3/5 | **4/5** | ✅ Integrar mejores prácticas | [prompt-repetition-paper.md](./prompt-repetition-paper.md) |
| **Remotion + Claude Code** (Video Production) | 2/5 | **3/5** | ✅ Mención mínima | [remotion-claude-code-video.md](./remotion-claude-code-video.md) |
| **SE-Cove Plugin** | 2/5 | **2/5** | ⚠️ Solo vigilancia | [se-cove-plugin.md](./se-cove-plugin.md) |
| **Self-Improve Skill** | 3/5 | **3/5** | ✅ Template agregado | [self-improve-skill.md](./self-improve-skill.md) |
| **Steinberger** (Inference Speed) | 3/5 | **3/5** | ✅ Integrado (mínimo) | [steinberger-inference-speed.md](./steinberger-inference-speed.md) |
| **UML & OOP Diagrams** | 3/5 | **3/5** | ✅ Mención | [uml-oop-diagrams.md](./uml-oop-diagrams.md) |
| **Vibe Coding Level 2** (Rusitschka) | 4/5 | **4/5** | ✅ Integrado (workflows) | [vibe-coding-rusitschka.md](./vibe-coding-rusitschka.md) |
| **Peter Wooldridge** (Productivity Stack) | 2/5 | **3/5** | ✅ Perspectivas de practicante | [wooldridge-productivity-stack.md](./wooldridge-productivity-stack.md) |
| **System Prompts** (Official vs Community) | 4/5 | **2/5** | ⚠️ Solo vigilancia (existen fuentes oficiales) | [system-prompts-official-vs-community.md](./system-prompts-official-vs-community.md) |
| **Worktrunk** | 4/5 | **4/5** | ✅ Integrado (workflow) | [worktrunk-evaluation.md](./worktrunk-evaluation.md) |
| **Pat Cullen** (Multi-Agent PR Review) | 5/5 | **5/5** | ✅ Integrado (review-pr, code-reviewer, guía) | [017-pat-cullen-final-review.md](./017-pat-cullen-final-review.md) |
| **Docker Sandboxes** (Isolation Landscape) | 4/5 | **4/5** | ✅ Integrado (guía + aviso) | [docker-sandboxes-isolation.md](./docker-sandboxes-isolation.md) |
| **dclaude** (Dockerized Claude Code) | 2/5 | **2/5** | ⚠️ Nota al pie (sandbox-isolation.md) | [dclaude-docker-wrapper.md](./dclaude-docker-wrapper.md) |
| **10 Tips from Inside the Claude Code Team** (paddo.dev) | 4/5 | **4/5** | ✅ Integrado (4 secciones) | [paddo-team-tips-eval.md](./paddo-team-tips-eval.md) |
| **Sankalp's Claude Code 2.0 Experience** | 2/5 | **2/5** | ⚠️ Solo vigilancia (85% solapamiento, errores probables) | [sankalp-claude-code-experience.md](./sankalp-claude-code-experience.md) |
| **Kajan Siva** (/insights command) | 2/5 | **2/5** | ❌ No integrar (sin contenido técnico) | [kajan-siva-insights-command.md](./kajan-siva-insights-command.md) |
| **Zolkos** (/insights deep dive) | 4/5 | **4/5** | ✅ Integrar (arquitectura + facetas) | [zolkos-insights-deep-dive.md](./zolkos-insights-deep-dive.md) |
| **Grenier** (Agent/Skill Quality) | 3/5 | **3/5** | ✅ Integrar parcialmente | [grenier-agent-skill-quality.md](./grenier-agent-skill-quality.md) |
| **Awesome Claude Skills** (BehiSecc) | 3/5 | **3/5** | ✅ Mención especializada | [awesome-claude-skills-github.md](./awesome-claude-skills-github.md) |
| **Wasp Fullstack Essentials** (Vinny @ Wasp) | 3/5 | **3/5** | ✅ Integrar conceptos framework-agnósticos | [wasp-fullstack-essentials-eval.md](./wasp-fullstack-essentials-eval.md) |
| **Master Claude Code Infographic** (Rakesh Gohel / Aakash Gupta) | 2/5 | **2/5** | ❌ No integrar (superficial, error Cursor) | [rakesh-gohel-aakash-gupta-master-claude-code.md](./rakesh-gohel-aakash-gupta-master-claude-code.md) |
| **Snyk ToxicSkills** (Supply Chain Audit) | 4/5 | **4/5** | ✅ Integrado (security-hardening.md §1.1, §1.2, §1.5) | [snyk-toxicskills-evaluation.md](./snyk-toxicskills-evaluation.md) |
| **System Prompts Opus 4.6** (Official Update) | 2/5 | **2/5** | ⚠️ Solo vigilancia (2da eval, misma URL, ya cubierto) | [system-prompts-opus-4-6-update.md](./system-prompts-opus-4-6-update.md) |
| **Straude** (Social usage tracker) | 3/5 | **3/5** | ✅ Integrado (third-party-tools.md, análisis de seguridad) | [straude-evaluation.md](./straude-evaluation.md) |
| **qmd Token Savings** (Simone Ruggiero, Medium) | 2/5 | **2/5** | ❌ No integrar (redundante con grepai, afirmaciones no verificables) | [2026-02-14-simone-ruggiero-qmd-token-savings-medium.md](./2026-02-14-simone-ruggiero-qmd-token-savings-medium.md) |
| **Rippletide** (AI Reliability Platform) | 2/5 | **2/5** | ⚠️ Solo vigilancia (niveles de servidor MCP, afirmaciones no verificables, sin tracción) | [072-rippletide-ai-reliability-platform.md](./072-rippletide-ai-reliability-platform.md) |

## Lista de Vigilancia

Recursos monitoreados pero aún no integrados: [watch-list.md](./watch-list.md)

---

**Última actualización**: 2026-03-09 (115 evaluaciones)
