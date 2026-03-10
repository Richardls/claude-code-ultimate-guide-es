# Evaluación de Recurso #074 — Ruflo: Multi-Agent Orchestration Platform for Claude Code

**Fuente:** [github.com/ruvnet/ruflo](https://github.com/ruvnet/ruflo)
**Paquete npm:** `claude-flow` (nombre anterior del proyecto, npm aún no migrado)
**Tipo:** Open source (MIT) — framework de orquestación multi-agente para Claude Code
**Autor:** ruvnet
**Evaluado:** 2026-03-05
**Tracción:** 18,839 stars, 2,096 forks, 452 PRs, 5,900+ commits

---

## Contexto importante

Ruflo era previamente conocido con el nombre **claude-flow** (github.com/ruvnet/claude-flow). El rebrand reciente es una información estructural a tener en cuenta: el paquete npm sigue siendo `claude-flow`, la URL de instalación con curl todavía apunta al repo anterior. Monitorear la estabilidad de la transición.

---

## Resumen del contenido

- **Framework de orquestación multi-agente**: transforma Claude Code en plataforma multi-agente con reina + workers jerárquicos, topologías mesh o swarms
- **Arquitectura en capas**: CLI + MCP server → Q-Learning router → Mixture of Experts (8) → 60+ agentes especializados (coders, testers, reviewers, architects, security auditors...)
- **42+ skills, 17 hooks** integrados
- **RuVector**: componente WebAssembly, HNSW vector search, SONA self-optimization, 9 algoritmos de reinforcement learning
- **Persistencia SQLite** (AgentDB, modo WAL) + 8 tipos de memoria incluyendo compartición cross-agent
- **Instalación**: `npx ruflo@latest init --wizard` (vía recomendada) o `curl -fsSL https://cdn.jsdelivr.net/gh/ruvnet/claude-flow@main/scripts/install.sh | bash` (vía a evitar)
- **Claims de rendimiento** (ver sección de verificación de hechos):
  - 84.8% tasa de resolución en SWE-Bench
  - 32.3% reducción de tokens
  - 2.8-4.4x speedup en coordinación paralela
  - 352x transformaciones WASM vs llamadas LLM
  - 16,400 consultas vectoriales/segundo
  - SONA self-optimization <0.05ms

---

## Puntuación de pertinencia

| Puntuación | Significado |
|------------|-------------|
| 5 | Esencial — Brecha mayor en la guía |
| 4 | Muy pertinente — Mejora significativa |
| **3** | **Pertinente — Complemento útil** |
| 2 | Marginal — Watch: demasiado reciente, claims no verificados |
| 1 | Fuera de alcance — No pertinente |

**Puntuación final: 3/5**

**Justificación:** 18.9k stars es una señal de adopción real para una herramienta de nicho. La guía cubre la orquestación multi-agente nativa (Task tool, TeammateTool) pero no los frameworks externos que reemplazan/aumentan esta capa. Brecha real, categoría ausente de `guide/third-party-tools.md`. Puntuación reducida de 4 a 3 tras el cuestionamiento: instalación curl|bash desde CDN no auditado, claims de rendimiento no verificables, rebrand reciente = inestabilidad potencial.

---

## Comparativo

| Aspecto | Ruflo | Nuestra guía |
|---------|-------|--------------|
| Orquestación multi-agente nativa | Arquitectura suplementaria | Cubre Task tool + TeammateTool nativamente |
| Framework externo de orquestación | Nuevo patrón | Ausente de third-party-tools.md |
| Integración de hooks con Claude Code | 17 hooks integrados | Sección de hooks cubierta, sin orquestador externo |
| Integración MCP server | Sí, TypeScript | MCP documentado extensamente |
| Claims de rendimiento verificables | No (ver verificación de hechos) | Estadísticas documentadas con fuentes |
| Auditoría de seguridad para instalación | No efectuada | La guía recomienda auditoría antes de instalar |
| Adopción / comunidad | 18.9k stars, #42 repos AI | Sí para las herramientas recomendadas |

---

## Recomendaciones

**Acción: Integrar a mediano plazo — después de auditoría de fuente y clarificación de claims**

**Dónde integrar**: `guide/third-party-tools.md` sección "Multi-Agent Orchestration" — no como entrada de herramienta sola, sino como ejemplo primario de una nueva subcategoría **"External Orchestration Frameworks"** distinta de las herramientas multi-instancia actuales (Gas Town, multiclaude).

La distinción es importante: Gas Town / multiclaude = lanzar varios Claude Code en paralelo. Ruflo = reemplazar/aumentar la orquestación interna de Claude Code con un framework completo. Son dos niveles arquitectónicos diferentes.

**Lo que debe ocurrir antes de la integración:**

1. **Auditoría de fuente `npx ruflo@latest`** vía `npm pack ruflo` — verificar ausencia de preinstall scripts maliciosos, confirmar que el paquete corresponde a lo que describe el README
2. **Clarificar el rebrand**: confirmar que `ruvnet/ruflo` es efectivamente el repo activo y que claude-flow está archivado o redirigido
3. **Etiquetar todos los claims** como "claim del autor, no verificado" — ninguna cifra (84.8%, 352x, 16,400/s) puede entrar en la guía sin metodología publicada
4. **Excluir la vía curl|bash** de las recomendaciones (ver sección de seguridad)

**Encuadre correcto para la entrada en la guía:**
> Ruflo (anteriormente claude-flow) es el framework de orquestación externa más adoptado para Claude Code (18.9k stars). Agrega una capa multi-agente completa sobre Claude Code: 60+ agentes especializados, routing Q-learning, persistencia SQLite. Para usar cuando las capacidades nativas de Claude Code (Task tool, sub-agentes) no son suficientes para un caso de uso.

---

## Cuestionamiento (technical-writer)

**Puntuación propuesta inicial:** 4/5
**Puntuación después del cuestionamiento:** 3/5 (reducida)

Puntos clave del agente:

**Por qué 4/5 era demasiado generoso:**
- 18.9k stars con 830 en un día = spike de trending, no adopción sostenida. Se necesitan 3-4 semanas de datos post-spike para validar la retención
- Rebrand claude-flow → ruflo = evento no trivial. La URL curl|bash todavía apunta al repo anterior (`ruvnet/claude-flow`) — inconsistencia que indica una transición en curso
- 84.8% en SWE-Bench sería SOTA superando a los labs cerrados. Claim no creíble sin paper + reproducibilidad. Las otras cifras (352x, 32.3%, <0.05ms) tienen una precisión artificial sin fuente
- "Byzantine fault tolerance + CRDT" en una herramienta para desarrolladores individuales = "teatro arquitectónico" (cita del agente) si no está documentado en profundidad

**Por qué 3/5 y no 2:**
- Brecha real en la guía: la categoría "external orchestration framework" no existe
- Tracción verificada independientemente (Perplexity: trending #42 repos AI, comunidad china activa)
- TypeScript, MIT, npm disponible = más auditable que un proyecto sin gestor de paquetes

**Riesgos de recomendar:**
- Complejidad elevada: un usuario que salta a 60 agentes + Q-learning antes de dominar el Task tool nativo toma el camino equivocado
- Rebrand inestable: las convenciones de nomenclatura (claude-flow vs ruflo) pueden cambiar de nuevo
- Claims agresivos: 84.8% en SWE-Bench si se cita sin disclaimer toma prestada la credibilidad de la guía

---

## Verificación de hechos

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| 18,839 GitHub stars | Confirmado | Perplexity (ranktracking #42 repos AI, 2026-03-05) |
| 2,096 forks, 452 PRs | Confirmado | Perplexity referencia cruzada |
| Trending: +830 stars el 3 de marzo 2026 | Confirmado | Ranking GitHub chino (juejin.cn) |
| Licencia MIT | Verosímil | README (no inspeccionado directamente) |
| Paquete npm `claude-flow` | Confirmado | npmjs.com/package/claude-flow |
| Arquitectura 60+ agentes, 42+ skills, 17 hooks | Verosímil | README (no auditado) |
| `npx ruflo@latest` disponible | Por verificar | Registro npm no confirmado |
| 84.8% tasa de resolución en SWE-Bench | No verificable | Claim sin metodología ni paper |
| 32.3% reducción de tokens | No verificable | Precisión artificial, sin fuente |
| 352x WASM vs llamadas LLM | No verificable | Línea base de comparación desconocida |
| 16,400 consultas vectoriales/segundo | No verificable | Hardware/dataset no especificados |
| SONA <0.05ms de adaptación | No verificable | Claim de marketing |
| CDN de curl apunta al repo anterior (claude-flow) | Confirmado | URL: `cdn.jsdelivr.net/gh/ruvnet/claude-flow` |

**Correcciones aplicadas:** Ninguna de las cifras de rendimiento entra en la guía. El rebrand se señala explícitamente.

---

## Decisión final

- **Puntuación final**: 3/5
- **Acción**: Integrar en 2-3 semanas, después de auditoría de fuente y validación post-rebrand
- **Confianza**: Alta en la puntuación (tracción verificada, claims no verificables claramente separados), media en la estabilidad del proyecto (rebrand en curso)
- **Próxima acción**: `npm pack ruflo` o `npm pack claude-flow` para identificar el paquete correcto, inspeccionar el código compilado, confirmar ausencia de preinstall scripts
- **Entrada relacionada**: eval #073 (Athena Flow) — crear sección "Hook-Based Runtimes / External Orchestration" en third-party-tools.md una vez que ambos estén validados
