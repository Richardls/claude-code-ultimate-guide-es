# Evaluación de Recurso: `shanraisshan/claude-code-best-practice` — Repo de Mejores Prácticas de Claude Code

**Fecha**: 2026-02-26
**Evaluador**: Claude (Sonnet 4.6)
**URL**: https://github.com/shanraisshan/claude-code-best-practice
**Fuente**: Publicación en LinkedIn de Jean-Christophe Cherid (99% of devs are using Claude wrong)
**Autor**: Shan Rais Shan
**Última Actualización**: 26 de febrero de 2026

---

## Resumen

Repositorio de referencia para mejores prácticas de Claude Code. Actualizado continuamente a medida que Claude Code evoluciona. Contenido clave:

- Referencias completas de frontmatter para agents (15 campos), skills (10 campos) y commands
- Taxonomía de configuraciones globales vs nivel de proyecto (Tasks system v2.1.16, Agent Teams experimental)
- 12 tips de personalización de Boris Cherny (12 de febrero de 2026, fuente oficial)
- Secciones "My Experience" con consejos prácticos (CLAUDE.md < 150 líneas, /compact al 50%, etc.)
- Patrón de arquitectura Command → Agent → Skills con ejemplo funcional
- Referencia completa de flags de inicio del CLI
- Servidores MCP para uso diario (Context7, Playwright, Claude in Chrome, DeepWiki, Excalidraw)
- Scopes de memoria de agentes (user/project/local) con patrones de aprendizaje entre sesiones
- Patrón de agente auto-evolutivo (el agente actualiza sus propias skills después de la ejecución)

---

## Puntuación de Evaluación

| Criterio | Puntuación | Notas |
|----------|-----------|-------|
| **Relevancia** | 5/5 | Contenido directo de Claude Code, actualizado frecuentemente |
| **Originalidad** | 4/5 | Referencia práctica a nivel de campo raramente encontrada en otro lugar |
| **Autoridad** | 4/5 | Enlaza a la documentación oficial (code.claude.com) para cada afirmación, verificado |
| **Precisión** | 5/5 | Todas las afirmaciones principales verificadas contra la documentación oficial (code.claude.com/docs/en/sub-agents) |
| **Accionabilidad** | 4/5 | Se necesitan correcciones y adiciones directas en la guía |

**Puntuación General**: **4/5 (Alto Valor)**

---

## Análisis de Brechas — Hallazgo Crítico

### BUG CRÍTICO en nuestra guía (línea 5646)

Texto actual en `guide/ultimate-guide.md:5646`:
> "Community patterns: Some users add extra fields like skills, background, isolation, or memory in their agent definitions. These are not part of the official documented spec..."

**Esto es factualmente incorrecto.** La documentación oficial de Claude Code (`code.claude.com/docs/en/sub-agents`) documenta explícitamente TODOS estos campos en la tabla "Supported frontmatter fields":

| Campo | Estado Oficial | Nuestra Guía Dice |
|-------|---------------|-------------------|
| `skills` | ✅ OFICIAL | "community pattern" |
| `background` | ✅ OFICIAL | "community pattern" |
| `isolation` | ✅ OFICIAL | "community pattern" |
| `memory` | ✅ OFICIAL (user/project/local) | "community pattern" |
| `disallowedTools` | ✅ OFICIAL | Parcialmente cubierto |
| `permissionMode` | ✅ OFICIAL | Parcialmente cubierto |
| `maxTurns` | ✅ OFICIAL | Parcialmente cubierto |
| `mcpServers` | ✅ OFICIAL | Parcialmente cubierto |
| `hooks` | ✅ OFICIAL | Parcialmente cubierto |
| `color` | ✅ OFICIAL | No mencionado |

### Ya Cubierto en la Guía

| Tema del Recurso | Cobertura de la Guía | Ubicación |
|------------------|---------------------|-----------|
| `isolation: worktree` para agents | ✅ Cubierto | ultimate-guide.md:14277 |
| Sintaxis `$ARGUMENTS[N]` | ✅ Cubierto | ultimate-guide.md:7601 |
| Subagentes en background | ✅ Cubierto | ultimate-guide.md:5798 |
| Skills context:fork | ✅ Cubierto | quiz/questions/05-skills.yaml |
| Tips de Boris Cherny | ✅ Integrado | (sesión anterior) |

### No Bien Cubierto

| Tema | Nivel de Brecha | Notas |
|------|----------------|-------|
| Scopes de memoria de agentes (user/project/local) | ALTO | Etiquetado incorrectamente como "community pattern" |
| Campo frontmatter `background: true` | ALTO | Etiquetado incorrectamente como "community pattern" |
| Arquitectura Command → Agent → Skills (explícita) | MEDIO | El patrón existe pero no está nombrado |
| Agentes auto-evolutivos (el agente actualiza sus skills) | BAJO | Patrón novedoso |
| Inyección dinámica `!`command`` en skills | MEDIO | Cubierto para `!` shell pero no para contexto de frontmatter de skills |

---

## Recomendaciones

**Prioridad 1 — Crítica**: Corregir `guide/ultimate-guide.md:5646`
- Reemplazar el warning de "community patterns" por la lista completa de campos oficiales
- Agregar tabla completa de campos de frontmatter con descripciones (cf. reporte del repo)

**Prioridad 2 — Alta**: Documentar los scopes de memoria (user/project/local)
- Agregar sección en `guide/ultimate-guide.md` sección de agents
- Con ejemplos de casos de uso para cada scope

**Prioridad 3 — Media**: Arquitectura Command → Agent → Skills
- Nombrar y documentar este patrón explícitamente
- El repo tiene un ejemplo concreto (weather orchestration) para referenciar

---

## Verificación de Hechos

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| `background`, `isolation`, `memory`, `skills` son campos oficiales | ✅ Confirmado | code.claude.com/docs/en/sub-agents |
| `memory` tiene 3 scopes: user, project, local | ✅ Confirmado | code.claude.com/docs/en/sub-agents#enable-persistent-memory |
| `isolation: worktree` aísla en un git worktree temporal | ✅ Confirmado | code.claude.com/docs/en/sub-agents |
| Boris Cherny = creador de Claude Code, tips del 12 de febrero de 2026 | ✅ Confirmado | X/@bcherny |
| 37 settings y 84 variables de entorno | ✅ Confirmado | code.claude.com/docs/en/settings |

**Correcciones aplicadas**: Ninguna (todas las afirmaciones del repo están verificadas)

---

## Decisión

- **Puntuación final**: 4/5 (Alto Valor)
- **Acción**: Integrar — corrección crítica de la línea 5646 como prioridad
- **Confianza**: Alta (todas las afirmaciones verificadas contra la documentación oficial)

### Acciones concretas

1. **[URGENTE]** Corregir `guide/ultimate-guide.md:5646` — eliminar el warning de "community patterns", reemplazar por tabla oficial de campos de frontmatter
2. **[ALTA]** Agregar sección "Agent Memory Scopes" con user/project/local
3. **[MEDIA]** Nombrar el patrón Command → Agent → Skills en la guía
