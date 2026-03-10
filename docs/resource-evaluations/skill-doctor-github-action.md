# Evaluación: Skill Doctor (GitHub Action)

**Fecha**: 2026-02-01
**Fuente**: [github.com/tcarac/skill-doctor](https://github.com/tcarac/skill-doctor) | [Post de LinkedIn](https://www.linkedin.com/posts/tomascaraccia_github-tcaracskill-doctor-a-github-activity-7422266051263995904-Ue60)
**Autor**: Tomas Caraccia
**Tipo**: Herramienta open-source (GitHub Action)
**Licencia**: Apache 2.0

---

## Resumen del contenido

- GitHub Action que valida Agent Skills contra la especificación oficial agentskills.io
- Verifica: frontmatter YAML, convenciones de nombrado (minúsculas, 1-64 caracteres), descripción (no vacía, máx 1024), estructura de archivos, campos inesperados
- Integración PR: comentarios detallados + anotaciones inline + sugerencias de auto-fix
- Modos: skill individual, múltiples skills, o solo archivos modificados (optimizado CI)
- Stack: Python 3.11+, uv, pytest, Docker, Apache 2.0

## Puntuación de relevancia: 2/5

**Justificación**:

1. **Adopción casi nula**: 3 estrellas, 0 forks, 17 commits, repo creado el 28 de enero de 2026 (4 días). Post de LinkedIn: 8 likes, 0 comentarios. Ninguna validación comunitaria.
2. **La guía ya es exhaustiva sobre la estructura SKILL.md**: La guía documenta extensamente el frontmatter, la estructura de archivos, las buenas prácticas (líneas 4420-5950+ del ultimate-guide.md), incluyendo quizzes de validación (19 preguntas).
3. **agentskills.io no está documentado en la guía**: La especificación formal no aparece en ningún lugar, pero es una elección deliberada - la guía documenta la spec nativa de Claude Code, no una spec de terceros.
4. **Concepto válido, herramienta inmadura**: La idea de CI/CD para skills es pertinente, pero la herramienta es demasiado joven para ser recomendada.
5. **Engagement mínimo en LinkedIn**: 8 likes en una red de varios millones de usuarios técnicos = señal de nicho.

## Comparación

| Aspecto | Skill Doctor | Nuestra guía |
|---------|-------------|-------------|
| Estructura SKILL.md | Validación automatizada | Documentación detallada (spec + ejemplos) |
| Frontmatter YAML | Verificación programática | Documentación + quiz interactivo |
| Buenas prácticas de nombrado | Enforcement vía CI | Guidelines documentadas |
| Especificación agentskills.io | Referencia central | No mencionada (spec nativa de Claude Code) |
| CI/CD para skills | GitHub Action llave en mano | No cubierto |
| Sugerencias de auto-fix | Sí (comentarios en PR) | No aplicable |
| Madurez | 3 estrellas, 4 días | 3.20.5, 11K+ líneas |

## Recomendaciones

**Acción: No integrar.**

La herramienta es demasiado inmadura para justificar una mención. Reevaluar si:
- El repo alcanza 100+ estrellas (señal de adopción real)
- agentskills.io se convierte en un estándar reconocido más allá de los artículos de blog
- Emergen otras herramientas de validación (señal de necesidad del mercado)

**Alternativa posible** (si hay crecimiento futuro): Mención en la sección Skills Marketplace (ultimate-guide.md:5873) como herramienta QA complementaria.

## Desafío (autocrítica)

### Argumentos para puntuación +1 (3/5):
- **Brecha real**: La guía NO cubre CI/CD para skills. Ninguna sección trata "cómo validar automáticamente tus skills en CI". Es un patrón DevOps pertinente.
- **Spec agentskills.io ausente**: La investigación Perplexity confirma que esta spec es adoptada por Spring AI, AWS Strands, y otros. No mencionarla es un hueco.
- **Primera herramienta de su tipo**: Skill Doctor es (a la fecha) el único linter de skills público. First-mover en un nicho = potencialmente importante más tarde.

### Argumentos para puntuación -1 (1/5):
- **4 días de existencia**: Imposible juzgar la calidad o la durabilidad. El repo podría ser abandonado en 2 semanas.
- **Spec no-Anthropic**: agentskills.io no es mantenido por Anthropic. Claude Code tiene su propia spec de skills. Documentar una spec de terceros crea confusión.
- **Auto-promoción pura**: El post de LinkedIn es del autor mismo. Cero validación externa.

### Veredicto del desafío:
La puntuación 2/5 se sostiene. La brecha de CI/CD para skills es real pero no justifica integrar una herramienta de 4 días con 3 estrellas. La brecha de agentskills.io merece una nota en la watchlist pero no documentación en esta etapa.

### Puntos omitidos:
- La spec agentskills.io gana tracción (Spring AI, AWS Strands) - a monitorear independientemente de esta herramienta
- El modelo de amenazas de SafeDep (safedep.io/agent-skills-threat-model) identifica vulnerabilidades en la spec - ángulo de seguridad potencialmente interesante para la guía

### Riesgos de no integración:
**Bajos.** Si la herramienta explota en popularidad, la integramos más tarde. La guía no pierde nada al esperar. El patrón "esperar la adopción" ha sido validado para otras evaluaciones (Remotion: puntuación 2/5, misma lógica).

## Verificación de hechos

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| 3 estrellas GitHub | ✅ | Repo de GitHub (verificado 2x) |
| 0 forks | ✅ | Repo de GitHub |
| 17 commits | ✅ | Repo de GitHub |
| Licencia Apache 2.0 | ✅ | Repo de GitHub |
| Repo creado 28 ene 2026 | ✅ | Repo de GitHub |
| Python 3.11+ | ✅ | Repo de GitHub |
| 8 likes LinkedIn | ✅ | Post de LinkedIn |
| 0 comentarios LinkedIn | ✅ | Post de LinkedIn |
| agentskills.io = spec formal | ✅ | Perplexity (Spring AI, AWS Strands, rushis.com) |
| Spec adoptada multi-plataforma | ✅ | Perplexity (Spring AI, AWS Strands, artículos de Medium) |
| Existe modelo de amenazas (SafeDep) | ✅ | Perplexity (safedep.io, ene 2026) |

**Correcciones aplicadas**: Ninguna. Todas las afirmaciones verificadas.

## Decisión final

- **Puntuación final**: 2/5
- **Acción**: No integrar
- **Confianza**: Alta
- **Watchlist**: Sí - reevaluar si adopción > 100 estrellas o si agentskills.io se convierte en estándar de Anthropic
- **Nota**: La spec agentskills.io en sí (independientemente de esta herramienta) merece una evaluación separada si continúa ganando tracción
