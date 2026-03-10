# Ideas por Investigar

> Temas de investigación para futuras mejoras de la guía. Curados y validados.

## Completado

### Fortalecimiento de Seguridad MCP ✅
Investigación unificada de seguridad que cubre vulnerabilidades MCP, inyección de prompts y detección de secretos.

**Completado**: La [Guía de Fortalecimiento de Seguridad](./guide/security-hardening.md) cubre:
- CVE-2025-53109/53110, 54135, 54136 con mitigaciones
- Flujo de evaluación de MCP con checklist de auditoría de 5 minutos
- Lista Segura de MCP (evaluada por la comunidad)
- Técnicas de evasión de inyección de prompts (Unicode, ANSI, null bytes)
- Comparación de herramientas de detección de secretos (Gitleaks, TruffleHog, GitGuardian)
- Procedimientos de respuesta a incidentes (secreto expuesto, MCP comprometido)
- 3 nuevos hooks: `unicode-injection-scanner.sh`, `repo-integrity-scanner.sh`, `mcp-config-integrity.sh`

---

## Prioridad Alta

*(Sin elementos actualmente)*

---

## Prioridad Media

### Galería de Workflows CI/CD
Ejemplos concretos de GitHub Actions para la integración de Claude Code.

**Temas:**
- Flujos de revisión automatizada de PR
- Pipelines de generación de tests
- Patrones de optimización de costos para llamadas API en CI
- Integración de hooks de pre-commit

**Consulta en Perplexity:**
```
GitHub Actions workflows for AI coding assistants 2024-2025:
- Automated code review with Claude/GPT
- Cost optimization for API calls in CI/CD
- Real examples from open source projects
```

### Catálogo de Servidores MCP
Lista exhaustiva de servidores MCP con casos de uso reales.

**Temas:**
- Servidores disponibles por categoría (herramientas de desarrollo, bases de datos, APIs)
- Benchmarks de rendimiento vs herramientas nativas
- Niveles de confianza de seguridad por servidor
- Patrones de desarrollo de servidores personalizados

**Consulta en Perplexity:**
```
MCP Model Context Protocol servers catalog 2024-2025:
- Most useful servers for developers
- Performance comparison MCP vs native tools
- How to build custom MCP servers
```

---

## Prioridad Baja

### Biblioteca de Patrones CLAUDE.md
Templates específicos por stack para tipos de proyecto comunes.

**Temas:**
- Configuraciones optimizadas para React/Next.js
- Patrones para Python/FastAPI
- Convenciones de proyectos Go
- Configuraciones de monorepo

**Consulta en Perplexity:**
```
CLAUDE.md configuration examples by framework:
- React, Next.js, Vue patterns
- Python, FastAPI, Django patterns
- Best practices from GitHub repositories
```

---

## En Observación (Esperando Demanda)

### Patrones de Consulta Multi-LLM
Usar LLMs externos (Gemini, GPT-4) como "segunda opinión" desde Claude Code.

**Estado:** Sin demanda comprobada. Agregar si hay 3+ solicitudes de lectores.

**Investigación realizada (enero 2026):**
- Enfoque simple: Script Bash llamando a la API de Gemini
- Enfoque de producción: [Plano](https://github.com/katanemo/plano) (excesivo para desarrolladores individuales)
- Adopción de la comunidad: Casi nula entre usuarios de Claude Code

**Si se implementa:**
- `examples/scripts/gemini-second-opinion.sh`

### Diseño de API Orientado a Tipos para Eficiencia de Agentes IA
Impacto del desarrollo schema-first en el consumo de tokens de Claude Code.

**Estado:** Solo anecdótico (sin datos empíricos). Reevaluar si surgen benchmarks.

**Recurso evaluado (febrero 2026):**
- [ShipTypes](https://shiptypes.com/) de Boris Tane (Cloudflare)
- **Puntuación:** 2/5 (Marginal) — Las afirmaciones de "tipos → menos tokens" no están verificadas
- **Evaluación completa:** `docs/resource-evaluations/shiptypes-evaluation.md`

**Lo que falta:**
- Benchmark comparando consumo de tokens: APIs tipadas (tRPC/Zod) vs no tipadas (REST/docs)
- Prueba A/B mostrando iteraciones de agentes IA con/sin tipos
- Caso de estudio con métricas reproducibles

**Disparadores de reevaluación:**
- [ ] Artículo académico/blog con datos empíricos (métricas de consumo de tokens)
- [ ] Recomendación oficial de Anthropic sobre schema-first para Claude Code
- [ ] 5+ discusiones/issues de la comunidad solicitando este tema

**Si se valida (mejora de puntuación a 4/5):**
- Agregar subsección en `guide/methodologies.md` (después de CDD, línea 172)
- Usar template de micro-integración: `docs/resource-evaluations/shiptypes-evaluation.md` (sección "Integration Plan")

**Revisar de nuevo:** Agosto 2026
- Mención de 3 líneas en la sección "Ver También"
- Sin guía completa (carga de mantenimiento, alcance excesivo)

**Fuente:** [artículo de daily.dev](https://app.daily.dev/posts/make-claude-code-opus-talk-to-gemini-pro-b7pyiq394)

### Discurso sobre Vibe Coding

Evolución de la narrativa "desarrollador como arquitecto" en el desarrollo asistido por IA.

**Referencia:** [Craig Adam - "Agile is Out, Architecture is Back"](https://medium.com/@craig_32726/agile-is-out-architecture-is-back-7586910ab810)

**Estado:** En observación. El término "vibe coding" ya es mainstream (Palabra del Año de Collins 2025).

---

## Ideas Descartadas

| Idea | Razón del Descarte |
|------|---------------------|
| Guía de fine-tuning de LLM | Fuera del alcance - los usuarios no controlan el entrenamiento del modelo |
| Internos de arquitectura de modelos | Demasiado teórico, no accionable |
| Optimización de precios de tokens | Cambia con demasiada frecuencia, usar docs oficiales |
| Protocolo A2A (Agent-to-Agent) | Claude Code es single-agent con sub-agentes, no verdadero multi-agente |
| Dashboard Enterprise AgentOps | La infraestructura no existe para herramientas CLI |
| Evaluación LLM-as-a-Judge | Excesivo para CLI, agrega latencia sin valor proporcional |
| Registro de Decision Trajectory | Sin acceso a trazas internas (caja negra) |
| Framework formal de 4 Pilares | Demasiado académico - la guía ya cubre los síntomas de forma pragmática |
| Despliegues Canary/Blue-Green | Patrones de infraestructura, no relevantes para CLI |
| Defensas contra Memory Poisoning | Riesgo teórico que requiere compromiso previo del sistema |
| Prompt Engineering para generación de código | Ya bien cubierto (xml_prompting, prompt_formula) |
| Optimización de ventana de contexto | Ya bien cubierto (context_management, context_triage) |
| Patrones de descomposición de tareas | Cubierto vía plan_mode, interaction_loop |
| Comparaciones de arquitectura de agentes | Fuera del alcance - no es teoría multi-agente |
| Casos de estudio reales | Métricas no verificables, propenso a marketing |
| Comparación con otras herramientas | Fuera del alcance, obsolescencia rápida |

---

## Contribuir

¿Encontraste algo interesante? Agrégalo con:
1. Nombre del tema y por qué es importante
2. Preguntas de investigación específicas
3. Consulta de Perplexity para comenzar
