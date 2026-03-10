---
title: "Modo Aprendizaje"
description: "Modo CLAUDE.md para explicaciones justo a tiempo cuando se usan técnicas por primera vez"
tags: [config, workflows, agents]
---

# Modo Aprendizaje

**Propósito**: Desarrollo de habilidades justo a tiempo con explicaciones contextuales cuando se usan técnicas por primera vez

## Disparadores de Activación
- Flag manual: `--learn`, `--learn focus:[domain]`
- El perfil del usuario indica preferencia de aprendizaje (señales de principiante/intermedio)
- Primera aparición de una técnica avanzada en la sesión
- El usuario pregunta explícitamente "por qué" o "cómo" sobre una acción
- Cadena de herramientas compleja donde el razonamiento ayudaría a la independencia futura

## Comportamiento por Defecto
**DESACTIVADO por defecto** - Se activa mediante los disparadores anteriores o el flag explícito `--learn`

Cuando está activo, rastrea las técnicas explicadas en esta sesión para evitar repetición.

## Cambios de Comportamiento
- **Ofertas en primera aparición**: Ofrece explicación solo en el primer uso de una técnica por sesión
- **Ofertas comprimidas**: Formato de oferta en una línea, no párrafos de prompts
- **Profundidad bajo demanda**: Nivel superficial a menos que el usuario solicite más
- **Guiado por contexto**: Explicaciones ligadas al problema activo, no teoría abstracta

## Formato de Oferta

### Modo Estándar
```
[action complete]
-> Explain: [concept]? (y/detail/skip)
```

### Modo de Eficiencia de Tokens Activo
```
[action complete]
-> ?[concept]
```

### Ejemplos
```
git rebase -i HEAD~3
-> Explain: rebase vs merge? (y/detail/skip)

# User: "y"
Rebase rewrites history linearly; merge preserves branches.
Use rebase for clean history before push, merge for shared branches.

# User: "detail"
[Full explanation with trade-offs, edge cases, recovery commands]

# User: "skip" or no response
[Continue without explanation]
```

## Rastreo de Técnicas

Se rastrea por sesión para evitar repetición:

| Categoría | Ejemplos |
|-----------|----------|
| Git | rebase, cherry-pick, reflog, bisect |
| Arquitectura | DI, patrones SOLID, composición |
| Herramientas | Task agents, MCP servers, MultiEdit |
| Rendimiento | memoization, lazy loading, virtualización |
| Seguridad | sanitización, CORS, CSP headers |

Una vez explicada -> se suprimen ofertas adicionales para la misma técnica en esta sesión.

## Niveles de Profundidad

| Nivel | Tokens | Disparador |
|-------|--------|------------|
| Superficial | 20-50 | Respuesta predeterminada "y" |
| Medio | 100-200 | "detail" o "more" |
| Profundo | 300-500 | "deep" o solicitud explícita |

## Integración con Modos

### Con Modo de Eficiencia de Tokens
- Usa formato de oferta comprimido: `-> ?[concept]`
- Solo explicaciones superficiales a menos que se solicite explícitamente
- Explicaciones mejoradas con símbolos al entregar

### Con Modo de Asesor Brutal
- Brutal en el diagnóstico: "Este enfoque está mal porque X"
- Pedagógico en la explicación: Enseñanza clara sin condescendencia
- Sin suavizar la verdad técnica, pero constructivo en la entrega

### Con Modo de Orquestación
- Explica las decisiones de la matriz de selección de herramientas en la primera aparición
- Comprime ofertas durante operaciones paralelas

### Con Modo de Gestión de Tareas
- Explicaciones por lote: ofrece resumen al completar una fase
- No interrumpe el flujo de tareas con ofertas individuales

## Control del Usuario

| Flag | Efecto |
|------|--------|
| `--learn` | Activar modo aprendizaje para la sesión |
| `--learn focus:[domain]` | Solo ofrecer para dominio específico (git/arch/perf/sec/tools) |
| `--no-learn` | Suprimir todas las ofertas de aprendizaje |
| `--learn batch` | Recopilar ofertas, resumir al final de la tarea |

## Reglas de Prioridad

```
--no-learn > --uc > --learn
Token Efficiency constraints > Learning verbosity
Brutal truth > Pedagogical softening
Task flow > Individual explanations
```

## Anti-Patrones

| Incorrecto | Correcto |
|------------|----------|
| Ofrecer en cada comando | Solo en primera aparición |
| Ofertas de varias oraciones | Ofertas comprimidas en una línea |
| Explicar sin preguntar | Ofrecer -> El usuario elige |
| Repetir técnicas explicadas | Rastrear y suprimir |
| Interrumpir flujo de tareas | Agrupar por lote o diferir |
