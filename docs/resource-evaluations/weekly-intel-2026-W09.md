# Evaluación de recurso: Vigilancia semanal Anthropic/Claude Code — Semana W09 2026

**Fuente**: Texto copiado (reporte de vigilancia interna)
**Tipo**: Reporte de vigilancia estructurado — 6 temas, fuentes multi-canal
**Período cubierto**: 24 de febrero – 1 de marzo de 2026
**Canales**: GitHub anthropics/claude-code, blog Anthropic, docs/release notes, X @AnthropicAI
**Fecha de evaluación**: 2026-03-02
**Evaluador**: Claude Sonnet 4.6
**Reviewer**: agente technical-writer

---

## Resumen del contenido

- **Claude Code v2.1.63** (27 feb): nuevos slash commands incluidos `/simplify` + `/batch`, HTTP hooks (POST JSON → URL), config compartida/auto-memory entre worktrees del mismo repo, nueva env var `ENABLE_CLAUDEAI_MCP_SERVERS=false`, serie de fixes de memory leaks críticos
- **Deprecaciones de modelos urgentes**: `claude-3-haiku-20240307` deprecado el 19 feb, retiro de API el **20 de abril de 2026** (7 semanas), reemplazo recomendado: `claude-haiku-4-5-20251001`
- **Adquisición de Vercept** (24 feb): startup de visión/automatización GUI, el equipo se une a Anthropic para reforzar computer use — contextual, sin cambio inmediato en la API
- **Actualización de deprecación de Opus 3**: Opus 3 sigue accesible vía canal dedicado + Substack "Claude's Corner" — anecdótico para la guía
- **Anthropic vs Department of War**: líneas rojas (sin vigilancia masiva, sin armas autónomas) — fuera del alcance técnico
- **Cowork: plugins + tareas programadas** (24-25 feb): marketplace de plugins, controles admin, scheduled tasks — audiencia no-dev, fuera del alcance

---

## Puntuación de pertinencia: 4/5

**Puntuación inicial preliminar**: 4/5
**Puntuación del challenge del agente**: 3/5 (reporte completo), 5/5 (v2.1.63 aislado)
**Puntuación final retenida**: **4/5** — el reporte contiene 2 elementos de alto valor + 1 urgencia con deadline

**Justificación**: El reporte agrega información de valores muy diferentes. Si se excluye el 50% fuera de alcance (Cowork, DoW, Opus 3 Substack), los items técnicos restantes justifican una integración activa:
- HTTP hooks = **brecha real** en la guía (la sección de hooks solo cubre shell scripts)
- v2.1.63 release tracking = actualización mecánica del YAML + MD
- Retiro de Haiku 3 el 20/04/2026 = **urgencia accionable en 7 semanas**

---

## Comparativo

| Aspecto | Este reporte | Guía actual |
|---------|-------------|-------------|
| HTTP hooks (nuevo tipo) | ✅ Documentado + ejemplo de config | ❌ Ausente — solo hooks shell |
| v2.1.63 en release tracking | ✅ Detalles del CHANGELOG | ❌ Último rastreado = 2.1.59 |
| Compartir config de worktree | ✅ Confirmado | ⚠️ Worktrees cubiertos pero no este detalle |
| Deadline de retiro de Haiku 3 | ✅ Fecha precisa (20/04/2026) | ❌ Ausente o no actualizado |
| `/simplify` + `/batch` incluidos | ✅ Confirmado | ⚠️ `/simplify` existe como skill custom — posible confusión |
| Features de Cowork | ✅ Cubierto | ✅ Fuera del alcance voluntariamente |
| DoW/Vercept/Opus 3 Substack | ✅ Cubierto | ✅ Fuera del alcance técnico |

---

## Recomendaciones

### Items a integrar (puntuación individual >= 4/5)

**1. Claude Code v2.1.63 → Release tracking**
- Archivos: `machine-readable/claude-code-releases.yaml` + `guide/claude-code-releases.md`
- Acción: Agregar versiones 2.1.60 → 2.1.63 (el script `./scripts/update-cc-releases.sh` ya tiene los datos)
- Prioridad: **Alta** (release reciente, nuestro tracking tiene 4 versiones de retraso)

**2. HTTP hooks → Sección Hooks de la guía**
- Archivo: `guide/ultimate-guide.md` (sección 7.x Hooks)
- Acción: Agregar subsección "HTTP Hooks" con config y casos de uso (integraciones CI/CD, webhooks)
- Prioridad: **Alta** (nuevo tipo de hook, ausente de la guía, pertinente para integraciones enterprise)
- Config mínima documentada:
  ```json
  { "type": "http", "url": "https://...", "allowedEnvVars": ["MY_TOKEN"] }
  ```

**3. Retiro de Haiku 3 de la API → Sección modelos**
- Archivo: `guide/ultimate-guide.md` (sección modelos) + potencialmente en la sección empresa/API
- Acción: Nota con deadline `claude-3-haiku-20240307` → retiro 20/04/2026, migración hacia `claude-haiku-4-5-20251001`
- Prioridad: **Urgente** (deadline < 7 semanas al momento de la evaluación)

### Items a rechazar (fuera del alcance)

- Plugins/tareas programadas de Cowork: audiencia no-dev, fuera del perímetro
- Adquisición de Vercept: contextual, sin impacto técnico sobre CC
- Declaraciones DoW: política/gobernanza, fuera del alcance de la guía técnica
- Opus 3 + Claude's Corner: anecdótico para la guía de desarrolladores

---

## Challenge (technical-writer)

**Puntos clave del challenge del agente**:

- Puntuación revisada a la baja para el reporte completo (3/5), pero 5/5 para los items extraídos
- **Advertencia principal**: la fiabilidad de v2.1.63 debía verificarse — el script `update-cc-releases.sh` confirmó que la versión es real con el CHANGELOG oficial ✅
- HTTP hooks = item más interesante, brecha real confirmada por búsqueda grepai
- **Deadline de Haiku 3 sub-priorizada** en la evaluación inicial — urgencia real a 7 semanas
- Recomienda exclusión explícita del 50% fuera de alcance con justificación

**Puntuación ajustada**: 4/5 mantenida (el challenge del agente otorga 3/5 para el reporte bruto, pero 4/5 después de extracción de los items pertinentes)

---

## Fact-Check

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| v2.1.63 publicada el 27 feb 2026 | ✅ | CHANGELOG oficial vía `./scripts/update-cc-releases.sh` |
| `/simplify` y `/batch` incluidos en 2.1.63 | ✅ | CHANGELOG oficial: "Added /simplify and /batch bundled slash commands" |
| HTTP hooks en v2.1.63 | ✅ | CHANGELOG oficial: "Added HTTP hooks, which can POST JSON to a URL and receive JSON" |
| Compartir config de worktree en v2.1.63 | ✅ | CHANGELOG oficial: "Project configs & auto memory now shared across git worktrees" |
| Env var `ENABLE_CLAUDEAI_MCP_SERVERS` | ✅ | CHANGELOG oficial |
| Fixes de memory leak (lista larga) | ✅ | CHANGELOG oficial (12+ fixes distintos) |
| "Task tool replaced by Agent tool" | ❌ | NO presente en el CHANGELOG v2.1.63 — info probablemente falsa o mal atribuida por la fuente Reddit |
| Retiro de Haiku 3 el 20 de abril de 2026 | ⚠️ | Sourced desde docs oficiales platform.claude.com — no re-verificado directamente aquí |
| Python SDK v0.72.0 última versión | ⚠️ | Sospechoso (fecha octubre 2025) — el SDK probablemente evolucionó desde entonces |
| Adquisición de Vercept (24 feb 2026) | ⚠️ | Multi-fuentes prensa (Forbes, MLQ, TechCrunch) — verosímil pero no verificado en blog oficial |

**Correcciones aplicadas**:
- "Task tool replaced by Agent tool" retirado del plan de integración (no confirmado en CHANGELOG oficial)
- Info del Python SDK ignorada (no pertinente para la guía + datos potencialmente obsoletos)

---

## Decisión final

- **Puntuación final**: 4/5
- **Acción**: Integrar (3 items dirigidos: v2.1.63 tracking, sección HTTP hooks, deadline Haiku 3)
- **Confianza**: Alta para items CC (CHANGELOG oficial verificado) / Media para deprecaciones de modelos

### Próximas acciones prioritarias

1. `./scripts/update-cc-releases.sh` → integrar v2.1.60 a 2.1.63 en el YAML + MD
2. Sección HTTP hooks en `guide/ultimate-guide.md` §7 (Hooks)
3. Nota urgente retiro de Haiku 3 (20/04/2026) en sección modelos

---

*Evaluación realizada el 2026-03-02 | Claude Sonnet 4.6 | Challenge: agente technical-writer*
