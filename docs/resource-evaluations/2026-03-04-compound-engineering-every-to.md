# compound-engineering (Every.to) - Evaluación de Recurso

**Evaluado**: 2026-03-04
**Fuente**: https://github.com/EveryInc/every-marketplace (plugin compound-engineering)
**Artículo**: https://every.to/p/the-compound-engineering-philosophy (Kieran Klaassen, Every.to)
**Tipo**: Plugin de Claude Code (agents + commands + skills) + Filosofía de Ingeniería
**Licencia**: MIT
**Estado**: Activo — probado en producción en Every.to con Cora (su producto insignia de IA)

---

## Resumen Ejecutivo

**Puntuación Final**: **4/5 (HIGH VALUE)**

Compound Engineering es una filosofía de ingeniería probada en producción por Every.to, implementada como un plugin completo de Claude Code: 29 agentes de revisión especializados, 22 comandos de flujo de trabajo, 20 skills de dominio. La filosofía formaliza un loop Plan → Work → Review → Compound con una asignación explícita 50/50 entre trabajo de features y mejora del sistema. Varios patrones están ausentes de la guía y son portables sin instalar el plugin: Named Perspective Agents (DHH, Kent Beck como atajos de opinión), Swarm Mode (revisores paralelos ad-hoc), Skill Quality Gates (checklist explícita más allá del frontmatter), y el flujo de trabajo Brainstorm-before-planning. El convertidor multi-herramienta de IA (sintaxis Claude → GPT-4 → Gemini) es innovador pero está fuera del alcance de esta guía.

---

## Descripción del Recurso

### Estructura del Plugin

| Componente | Cantidad | Ejemplos |
|------------|----------|---------|
| Agents | 29 | DHH reviewer, Kent Beck reviewer, swarm orchestrator |
| Commands | 22 | /workflows:plan, /workflows:work, /workflows:review, /workflows:compound |
| Skills | 20 | security, performance, architecture, accessibility |
| Estructura de directorios | 4 | docs/brainstorms/, docs/plans/, docs/solutions/, todos/ |

### Conceptos Centrales

- **Loop Plan → Work → Review → Compound**: 40% planificar, 10% implementar, 40% revisar, 10% compound
- **Regla 50/50**: La mitad del tiempo construyendo features, la otra mitad mejorando el sistema
- **Named Perspective Agents**: Agentes con nombres de ingenieros conocidos (DHH, Kent Beck) como atajos compactos de opinión
- **Swarm Mode**: Revisión paralela de especialistas bajo demanda, sin estructura de equipo predefinida
- **Brainstorm-before-planning**: Verificar brainstorms existentes antes de crear un plan, evitar resolver problemas ya resueltos
- **Docs-as-memory**: Jerarquía de directorios estructurada reemplaza la expansión ad-hoc de CLAUDE.md

### Contexto de Producción

Compound Engineering se ejecuta en producción en Every.to con Cora, su producto nativo de IA para toma de notas y gestión de conocimiento. Kieran Klaassen es ingeniero fundador. Los patrones descritos provienen de un codebase en vivo, no de un framework teórico.

---

## Evaluación

### Puntuación: 4/5 (HIGH VALUE)

**Justificación**:

1. **Fuente creíble**: Every.to es una empresa seria nativa de IA. Kieran Klaassen es un practicante, no un blogger. El plugin es open-source y contiene agentes reales con prompts reales, no texto de marketing.

2. **Patrones portables**: Named Perspective Agents, Swarm Mode, Skill Quality Gates y el flujo de trabajo Brainstorm-before-planning funcionan con cualquier configuración de Claude Code. Cero dependencia del plugin en sí.

3. **Implementación real**: 29 agentes significa 29 system prompts reales que puedes leer y de los que puedes aprender. La mayoría del contenido de Claude Code describe patrones sin mostrar implementaciones reales. Este sí muestra el código.

4. **Patrones novedosos**: Named Perspective Agents y Swarm Mode no están documentados en ninguna parte de la guía actual. Ambos son aplicables de inmediato y distintos de los patrones existentes (agentes enfocados en alcance, equipos de agentes).

5. **Profundidad filosófica**: La regla de asignación 50/50 y la escalera de adopción (etapas 0-5) son herramientas de decisión concretas, no recomendaciones vagas.

**Por qué no 5/5**:

- Sin métricas cuantificadas — no hay "X% de mejora" en velocidad de shipping, tasa de captura en revisión o tasa de defectos. Todas las afirmaciones son cualitativas.
- Los Named Perspective Agents son basados en opinión — si un agente DHH codifica de forma confiable "fat models, thin controllers" depende del entrenamiento de Claude, que varía según la versión.
- Varios agentes son cortos (<20 líneas) y pueden no ser más efectivos que un prompt inline bien elaborado.
- El convertidor multi-herramienta de IA es la feature más novedosa pero está completamente fuera del alcance de esta guía.

### Advertencias

- **Las personas nombradas tienen riesgo de drift**: Las opiniones de DHH evolucionan. Un "agente DHH" estático puede volverse obsoleto o divergir de su pensamiento actual conforme cambian los datos de entrenamiento de Claude.
- **Swarm vs Teams**: Swarm Mode (ad-hoc) y Agent Teams (persistentes, coordinados) resuelven problemas diferentes. Confundirlos es un punto de confusión común.
- **No se requiere instalar el plugin**: Instalar el plugin agrega 29 agentes + 22 comandos a cada proyecto, lo cual puede ser excesivo. Los patrones funcionan sin él.

---

## Patrones Portables

### 1. Named Perspective Agents

En lugar de agentes genéricos de "reviewer", nombra a los agentes según ingenieros cuyas perspectivas quieres representar:

```markdown
---
name: dhh-reviewer
description: Review code from DHH's perspective (Rails conventions, fat models, thin controllers, pragmatic REST)
---
```

El nombre sirve como un prompt comprimido — empaqueta un conjunto reconocible de opiniones en un solo token en lugar de explicitarlas. Funciona para: DHH (Rails, REST), Kent Beck (TDD, simplicidad), Martin Fowler (refactoring, patrones).

**Restricción**: Solo funciona para ingenieros cuyas opiniones Claude ha sido entrenado para conocer y cuyas opiniones se mapean a un estilo distinto y estable.

### 2. Swarm Mode

Revisión paralela bajo demanda entre múltiples especialistas, sin coordinación predefinida:

```bash
/slfg                      # Start swarm
/workflows:review --swarm  # Launch all relevant reviewers in parallel
```

A diferencia de Agent Teams (que tienen una estructura persistente de líder + miembros), swarm no tiene estado: cada revisor recibe el PR/diff de forma independiente, reporta hallazgos, y el humano sintetiza. Ideal para: revisión final antes de merge, áreas desconocidas del codebase, exhaustividad sobre coordinación.

### 3. Skill Quality Gates

Más allá de la validación de frontmatter, Compound Engineering define criterios explícitos de calidad de contenido para skills:

- El frontmatter debe incluir name, description, allowed-tools
- La sección "When to Apply" es obligatoria (no opcional)
- La metodología debe estar estructurada (pasos, no párrafos)
- Sin TODOs ni lenguaje de placeholder
- allowed-tools con alcance al mínimo necesario
- El formato de salida debe estar documentado
- Sin AskUserQuestion en skills cross-platform

### 4. Flujo de Trabajo Brainstorm-before-planning

Antes de crear un plan, verifica si ya existe un brainstorm:

```
docs/brainstorms/    <- Documentos de pensamiento (exploración del problema)
docs/plans/          <- Planes de implementación activos
docs/solutions/      <- Problemas resueltos con contexto
todos/               <- Seguimiento de tareas
```

Instrucción para el agente: "Before creating a plan for X, check docs/brainstorms/ for existing thinking on this topic."

---

## Análisis de Brechas

### Cobertura Actual de la Guía (Antes de Integración)

| Patrón | Cobertura |
|--------|-----------|
| Filosofía Compound Engineering | Parcial (agregada en release reciente, loop + plugin) |
| Named Perspective Agents | No documentado |
| Swarm Mode | No documentado |
| Skill Quality Gates (criterios de contenido) | No documentado (solo validación de frontmatter) |
| Flujo de trabajo Brainstorm-before-planning | No documentado |
| Jerarquía de directorios de docs (brainstorms/plans/) | Parcial (solutions/ mencionado, no la jerarquía completa) |

### Objetivo Post-Integración

- Named Perspective Agents: subsección después del ejemplo Pat Cullen Multi-Agent Code Review
- Swarm vs Sequential: tabla comparativa después del árbol de decisión de Agent Teams
- Skill Quality Gates: checklist después de la sección "Validating Skills"
- Expansión de Compound Engineering: flujo de trabajo brainstorm + jerarquía de docs agregados a la sección CE existente

---

## Detalles de Integración

### Ubicación

| Inserción | Sección | Después de |
|-----------|---------|------------|
| 1A Named Perspective | 3.x Multi-Agent | Ejemplo Pat Cullen (~l.6406) |
| 1B Swarm vs Sequential | 9.20 Agent Teams | Árbol de decisión (~l.19643) |
| 1C Skill Quality Gates | 5.2 Skills | Validating Skills (~l.6720) |
| 1D Expansión CE | 3.x CE Philosophy | Párrafo del plugin (~l.4455) |

### Claves a agregar en reference.yaml

```yaml
named_perspective_agents: "guide/ultimate-guide.md:XXXX"
swarm_mode: "guide/ultimate-guide.md:XXXX"
skill_quality_gates: "guide/ultimate-guide.md:XXXX"
compound_engineering_brainstorm: "guide/ultimate-guide.md:XXXX"
compound_engineering_source: "https://every.to/p/the-compound-engineering-philosophy"
compound_engineering_score: "4/5 HIGH VALUE - 2026-03-04"
```

---

## Fuentes

| Fuente | Tipo | Fecha |
|--------|------|-------|
| [Artículo compound-engineering de every.to](https://every.to/p/the-compound-engineering-philosophy) | Primaria — escrita por Kieran Klaassen | 2026 |
| [EveryInc/every-marketplace](https://github.com/EveryInc/every-marketplace) | Código fuente del plugin (agents, commands, skills) | 2026-03-04 |
| Producto Cora de Every.to | Contexto de producción | En curso |

---

**Fin de la Evaluación**
