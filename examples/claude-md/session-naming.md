---
title: "Auto-Renombrado de Sesión"
description: "Fragmento de CLAUDE.md para que Claude nombre automáticamente las sesiones con títulos descriptivos"
tags: [session, resume, productivity, workflow]
---

# Auto-Renombrado de Sesión — Fragmento de CLAUDE.md

Agrega este bloque a tu `~/.claude/CLAUDE.md` global para que Claude renombre automáticamente las sesiones con títulos descriptivos después de 2-3 intercambios. Ayuda enormemente cuando ejecutas sesiones en paralelo (WebStorm, terminales divididas, múltiples proyectos).

## El Problema

Cuando ejecutas múltiples sesiones de Claude Code en paralelo, todas aparecen como "claude" o un primer prompt truncado en los selectores de sesión. Encontrar la sesión correcta para `/resume` se convierte en adivinanza.

## La Solución

Una instrucción de comportamiento en CLAUDE.md — sin scripts, sin hooks, sin plugins. Claude entiende el tema de la sesión tempranamente y llama a `/rename` de forma proactiva.

## Fragmento

```markdown
# Session Naming (auto-rename)

## Expected behavior

1. **Early rename**: Once the session's main subject is clear (after 2-3 exchanges),
   run `/rename` with a short, descriptive title (max 50 chars)
2. **End-of-session update**: If scope shifted significantly from the initial rename,
   propose a re-rename before closing

## Title format

`[action] [subject]` — examples:
- "fix whitepaper PDF build"
- "add auth middleware + tests"
- "refactor hook system"
- "research terminal tab rename"
- "update CC releases v2.2.0"

## Rules

- Max 50 characters
- No "Session:" prefix, no date
- Action verb first (fix, add, refactor, update, research, debug...)
- Multi-topic: use the dominant subject, not an exhaustive list
- Do NOT ask for confirmation on the early rename (just do it)
- Only propose confirmation for end-of-session re-rename if title changed
```

## Uso

**Global** (todos los proyectos): Agrega a `~/.claude/CLAUDE.md`

**A nivel de proyecto**: Agrega a `.claude/CLAUDE.md` o `CLAUDE.md` en la raíz del proyecto

## Cómo funciona

Esta es una instrucción puramente de comportamiento — no requiere herramientas. Claude:
1. Infiere el tema principal de la sesión a partir de los primeros 2-3 intercambios
2. Llama a `/rename "fix auth middleware"` automáticamente (sin solicitar confirmación)
3. Si el trabajo cambia significativamente de dirección, propone un re-renombrado al final de la sesión

Las sesiones nombradas aparecen en el selector de `/resume` con sus títulos descriptivos, facilitando encontrar y continuar la sesión correcta.

## Limitaciones

- **Renombrado de pestañas**: Los nombres de las pestañas del terminal (WebStorm, iTerm2) NO se renombran. JetBrains filtra las secuencias de escape ANSI usadas para cambiar títulos de pestañas. La sesión de Claude en sí se renombra, no la pestaña del terminal.
- **Temporización**: Claude renombra después de entender el tema, no inmediatamente en el primer mensaje.

## Verificación

```bash
# Después de una sesión con esto configurado:
claude --resume
# → La lista de sesiones muestra nombres descriptivos como "fix auth middleware"
# en lugar de timestamps o prompts truncados
```

## Comparación de Enfoques

| Enfoque | Ventajas | Desventajas |
|---------|----------|-------------|
| Este (instrucción de comportamiento) | Cero herramientas, funciona en todos lados | Claude debe inferir el momento adecuado |
| `/rename` manual | Control total | Requiere acción del usuario |
| Hook (evento Stop) | Automático | Sin acceso al contexto de la conversación |

La instrucción de comportamiento gana en simplicidad y portabilidad.
