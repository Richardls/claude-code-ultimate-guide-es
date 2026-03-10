---
title: "Modos de Comportamiento"
description: "Archivos de modos de comportamiento listos para usar para personalizar el comportamiento de Claude Code"
tags: [config, template, workflows]
---

# Modos de Comportamiento

Archivos de modos de comportamiento listos para usar para Claude Code. Copia a `~/.claude/` y referencia en tu `CLAUDE.md`.

## Modos Disponibles

| Modo | Archivo | Propósito |
|------|---------|-----------|
| **Aprendizaje** | [MODE_Learning.md](./MODE_Learning.md) | Explicaciones justo a tiempo cuando se usan técnicas por primera vez |

## Instalación

### 1. Copia el archivo de modo

```bash
cp MODE_Learning.md ~/.claude/
```

### 2. Referencia en tu CLAUDE.md

Agrega a `~/.claude/CLAUDE.md`:

```markdown
# Behavioral Modes
@MODE_Learning.md
```

### 3. Agrega flags (opcional)

Agrega a `~/.claude/FLAGS.md` para activación basada en flags:

```markdown
**--learn**
- Trigger: User requests learning mode, "why/how" questions
- Behavior: Enable just-in-time explanations with first-occurrence tracking

**--no-learn**
- Trigger: User wants pure execution without educational offers
- Behavior: Suppress all learning mode offers
```

## Uso

```bash
# Activar para toda la sesión
claude --learn

# Enfocarse en un dominio específico
claude --learn focus:git
claude --learn focus:architecture

# Agrupar explicaciones al final de la tarea
claude --learn batch
```

## Más Modos: Framework SuperClaude

Esta guía incluye solo el **Modo Aprendizaje**. Para un framework de comportamiento completo con modos adicionales, consulta [SuperClaude](https://github.com/SuperClaude-Org/SuperClaude_Framework):

| Modo | Propósito |
|------|-----------|
| **Orquestación** | Selección inteligente de herramientas, optimización de ejecución paralela |
| **Gestión de Tareas** | Seguimiento jerárquico de tareas con memoria persistente |
| **Eficiencia de Tokens** | Compresión mejorada con símbolos (30-50% de reducción de tokens) |
| **Aprendizaje** | Desarrollo de habilidades justo a tiempo (incluido aquí) |

SuperClaude también incluye:
- `FLAGS.md` — Flags de comportamiento (`--delegate`, `--learn`, etc.) *Nota: `--think`/`--ultrathink` son solo cosméticos desde v2.0.67 — el pensamiento está activado por defecto con Opus 4.5*
- `PRINCIPLES.md` — Principios de ingeniería (SOLID, DRY, basado en evidencia)
- `RULES.md` — Reglas accionables con sistema de prioridades
- Documentación de servidores MCP (Context7, Sequential, Serena)

## Ver También

- [Sección 10.5 de la Guía: Framework SuperClaude](../../guide/ultimate-guide.md#105-superclaude-framework) — Documentación completa
- [Repositorio SuperClaude](https://github.com/SuperClaude-Org/SuperClaude_Framework) — Framework completo
