# Evaluación: agentskills.io - Agent Skills Open Specification

**Fecha**: 2026-02-01
**Fuente**: [agentskills.io](https://agentskills.io/home) | [GitHub: agentskills/agentskills](https://github.com/agentskills/agentskills) (8.2K stars) | [GitHub: anthropics/skills](https://github.com/anthropics/skills) (60.1K stars)
**Mantenedor**: Anthropic (desarrollo abierto, contribuciones de la comunidad)
**Tipo**: Especificación abierta + implementación de referencia + librería oficial de skills
**Licencia**: Apache 2.0 (spec + open skills), Source-available (document skills)

---

## Resumen del contenido

- **Especificación formal** para Agent Skills: formato SKILL.md, YAML frontmatter, reglas de nomenclatura, estructura de directorios, modelo de divulgación progresiva
- **26+ plataformas soportadas**: Claude Code, Claude.ai, GitHub, Cursor, VS Code, OpenAI Codex, Gemini CLI, Goose, Roo Code, Amp, Spring AI, Databricks, Factory, Mistral Vibe, TRAE, Firebender, Letta, y más
- **anthropics/skills** (60.1K stars): repo oficial de Anthropic con skills de ejemplo (documentos DOCX/PDF/PPTX/XLSX, creative, dev, enterprise) + integración de plugin de Claude Code
- **skills-ref CLI**: herramienta oficial de validación y generación de prompt XML (`skills-ref validate`, `skills-ref to-prompt`)
- **Guía de integración**: documentación para agregar soporte de skills en cualquier agente (basado en filesystem o basado en herramientas)

## Puntuación de pertinencia: 4/5

**Justificación**:

1. **Brecha mayor confirmada**: La guía documenta los skills como una feature de Claude Code sin mencionar que es un **estándar abierto cross-plataforma** mantenido por Anthropic. Es una omisión significativa para una guía que pretende ser referencia.
2. **60.1K stars**: `anthropics/skills` es el repo de Anthropic con más stars. La guía lo menciona de pasada (`npx add-skill anthropics/skills` en 2 líneas) sin documentar su contenido ni su alcance.
3. **agentskills.io ausente**: La especificación formal (reglas de nomenclatura, divulgación progresiva, guía de integración) no aparece en ninguna parte de la guía. Sin embargo, es la fuente de verdad de la feature que la guía documenta.
4. **Interoperabilidad = argumento de peso**: Decirle a un usuario "tus skills de Claude Code también funcionan en Cursor, VS Code, Codex, Gemini CLI" es información de alto valor agregado.
5. **No es un 5/5 porque**: La guía ya documenta bien los skills para el uso diario de Claude Code. El usuario típico no necesita la spec formal para usar skills. La brecha es conceptual (falta de contexto) más que práctica (falta de how-to).

## Comparativo

| Aspecto | agentskills.io | Nuestra guía |
|--------|---------------|-------------|
| Spec SKILL.md formal | Fuente de verdad (reglas de nomenclatura, restricciones precisas) | Documentación específica de Claude Code (menos precisa) |
| Cross-platform (26+ herramientas) | Documentado + carrusel de logos | Ausente |
| Modelo de divulgación progresiva | Documentado formalmente (3 niveles) | Mencionado implícitamente (quiz) |
| Restricciones de `name` | 1-64 chars, lowercase, sin `--`, debe coincidir con directorio | "Kebab-case identifier" (vago) |
| Restricciones de `description` | Máx 1024 chars, keywords para matching | "Activation trigger" (vago) |
| Campo `license` | Documentado | Ausente |
| Campo `compatibility` | Documentado (máx 500 chars) | Ausente |
| Campo `metadata` | Documentado (key-value) | Ausente |
| Campo `context` (fork/inherit) | Ausente (específico de Claude Code) | Documentado |
| Campo `agent` (specialist/general) | Ausente (específico de Claude Code) | Documentado |
| skills-ref CLI (validación) | Herramienta oficial | Ausente |
| Formato XML `<available_skills>` | Documentado (para integración) | Ausente |
| Repo anthropics/skills | 60.1K stars, skills oficiales | 2 líneas (`npx add-skill`) |
| Seguridad (sandboxing, allowlist) | Sección dedicada | Mencionado en checklist de validación |
| Guía de integración (para devs) | Guía completa (filesystem vs tool-based) | Fuera de alcance (guía de usuario) |
| Estructura de directorios | `scripts/`, `references/`, `assets/` | `scripts/`, `reference.md`, `checklists/`, `examples/` |

**Observación crítica**: La guía documenta 2 campos (`context`, `agent`) que NO están en la spec oficial de agentskills.io. Son extensiones específicas de Claude Code. Esto debería clarificarse para evitar confusión.

## Recomendaciones

**Acción: Integrar (prioridad alta).**

### 1. Agregar un bloque "Open Standard" en la Sección 5

**Dónde**: `guide/ultimate-guide.md` después de la línea ~5133 (después de la estructura de carpetas)

**Qué**: Bloque de 15-20 líneas explicando:
- Agent Skills = estándar abierto (agentskills.io), creado por Anthropic
- 26+ plataformas soportadas (los skills son portables)
- Claude Code implementa la spec + agrega extensiones (`context`, `agent`)
- Enlace a la spec formal para referencia

### 2. Clarificación de campos frontmatter

**Dónde**: `guide/ultimate-guide.md` línea ~5146 (tabla de campos)

**Qué**:
- Distinguir campos de la spec oficial (`name`, `description`, `allowed-tools`, `license`, `compatibility`, `metadata`) de las extensiones de Claude Code (`context`, `agent`)
- Agregar las restricciones precisas de `name` (1-64 chars, sin `--`, debe coincidir con el directorio)
- Agregar `license`, `compatibility`, `metadata` en la tabla

### 3. Referencia a anthropics/skills

**Dónde**: `guide/ultimate-guide.md` sección Skills Marketplace (~línea 5873)

**Qué**:
- Mención del repo oficial (60.1K stars) con las categorías de skills
- Instalación de plugin: `/plugin marketplace add anthropics/skills`
- Distinción: skills open source (Apache 2.0) vs document skills (source-available)

### 4. skills-ref en reference.yaml

**Dónde**: `machine-readable/reference.yaml`

**Qué**: Agregar entradas para agentskills.io, anthropics/skills, skills-ref

### 5. Mención de divulgación progresiva

**Dónde**: Ya presente implícitamente, hacer explícito en la Sección 5.1 o 5.2

**Qué**: 3 líneas sobre el modelo metadata-only → full SKILL.md → resources on demand

## Cuestionamiento (autocrítica)

### Argumentos para puntuación +1 (5/5):
- La guía pretende ser LA referencia de Claude Code. No mencionar la spec oficial de una feature cubierta en 800+ líneas es un vacío vergonzoso.
- 60.1K stars = no es un proyecto de nicho. Es el repo de Anthropic más popular.
- La interoperabilidad (skills portables entre 26+ herramientas) es un argumento de venta importante que la guía omite completamente.
- Los campos `context` y `agent` documentados en la guía NO están en la spec oficial — potencial fuente de confusión para los lectores.

### Argumentos para puntuación -1 (3/5):
- El usuario promedio de Claude Code no se preocupa por la spec formal. Quiere crear un skill que funcione.
- La guía ya documenta bien el flujo de trabajo práctico.
- agentskills.io es una spec para implementadores de agentes, no para usuarios finales.
- Los 60.1K stars de anthropics/skills están inflados por el hype inicial — muchos stargazers pasivos.

### Veredicto del cuestionamiento:
Puntuación 4/5 mantenida. El argumento "spec para implementadores" es válido pero la guía ya documenta la arquitectura interna (guide/architecture.md), los hooks, el protocolo MCP — no se limita al "how-to de usuario". La ausencia de la spec oficial es una brecha real, no crítica para el uso diario pero significativa para la completitud. La interoperabilidad y anthropics/skills merecen claramente una mención.

### Puntos omitidos:
- El **threat model SafeDep** (safedep.io/agent-skills-threat-model) documenta vulnerabilidades en la spec (8-14% de los skills). Ángulo de seguridad pertinente para `guide/security-hardening.md`.
- El blog de Anthropic ["Equipping Agents for the Real World"](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) es la fuente primaria a referenciar.
- Claude.ai también soporta skills directamente (no solo Claude Code) — ángulo de cowork potencial.

### Riesgos de no integrar:
**Moderados.** Un lector que descubra la spec agentskills.io se daría cuenta de que la guía describe los skills como una feature aislada de Claude Code, cuando en realidad son cross-plataforma. Pérdida de credibilidad en la completitud.

## Verificación de Hechos

| Afirmación | Verificada | Fuente |
|-------------|----------|--------|
| 26+ plataformas (carrusel de logos) | ✅ | agentskills.io/home (26 logos contados) |
| 8.2K stars agentskills/agentskills | ✅ | Repo de GitHub |
| 60.1K stars anthropics/skills | ✅ | Repo de GitHub |
| Creado por Anthropic | ✅ | agentskills.io ("originally developed by Anthropic") |
| Estándar abierto | ✅ | agentskills.io ("released as an open standard") |
| skills-ref CLI existe | ✅ | GitHub (agentskills/agentskills/skills-ref/) |
| `name` máx 64 chars, lowercase | ✅ | agentskills.io/specification |
| `description` máx 1024 chars | ✅ | agentskills.io/specification |
| Divulgación progresiva 3 niveles | ✅ | agentskills.io/what-are-skills |
| Claude Code en las plataformas | ✅ | Carrusel de logos en home page |
| `context`/`agent` ausentes de la spec | ✅ | agentskills.io/specification (no mencionados) |
| Document skills = source-available | ✅ | README de anthropics/skills |
| Instalación de plugin disponible | ✅ | README de anthropics/skills |
| Threat model de SafeDep | ✅ | Perplexity (safedep.io, enero 2026) |
| Blog post de Anthropic | ✅ | README de anthropics/skills (enlace) |

**Correcciones aplicadas**: Ninguna. Todas las afirmaciones verificadas.

## Decisión final

- **Puntuación final**: 4/5
- **Acción**: Integrar (prioridad alta, dentro de la semana)
- **Confianza**: Alta
- **Alcance de integración**: 5 modificaciones específicas (sección open standard, frontmatter, anthropics/skills, reference.yaml, divulgación progresiva)
- **Esfuerzo estimado**: Sección adicional de ~50-80 líneas en ultimate-guide.md + actualizaciones de reference.yaml
- **Nota**: Esta evaluación hace la brecha aún más visible — la guía trata los skills en 800+ líneas sin jamás mencionar la spec oficial que los define
