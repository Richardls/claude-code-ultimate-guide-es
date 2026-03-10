---
title: "Cómo funciona Claude Code: Arquitectura e Internos"
description: "Inmersión técnica en los mecanismos internos y la arquitectura de Claude Code"
tags: [architecture, guide, performance]
---

# Cómo funciona Claude Code: Arquitectura e Internos

> Una inmersión técnica en los mecanismos internos de Claude Code, basada en documentación oficial de Anthropic y análisis verificado de la comunidad.

**Autor**: Florian BRUNIAUX | Contribuciones de Claude (Anthropic)

**Tiempo de lectura**: ~25 minutos (completo) | ~5 minutos (solo TL;DR)

**Última verificación**: Febrero 2026 (Claude Code v2.1.34)

---

## Transparencia de fuentes

Este documento combina tres niveles de fuentes:

| Nivel | Descripción | Confianza | Ejemplo |
|-------|-------------|-----------|---------|
| **Nivel 1** | Documentación oficial de Anthropic | 100% | anthropic.com/engineering/* |
| **Nivel 2** | Ingeniería inversa verificada | 70-90% | Análisis de PromptLayer, comportamiento de code.claude.com |
| **Nivel 3** | Inferencia de la comunidad | 40-70% | Observado pero no confirmado oficialmente |

Cada afirmación está marcada con su nivel de confianza. **Siempre prefiere la documentación oficial** cuando esté disponible.

---

## TL;DR - Resumen en 5 puntos

1. **Bucle simple**: Claude Code ejecuta un bucle `while(tool_call)` — sin DAGs, sin clasificadores, sin RAG. El modelo decide todo.

2. **Ocho herramientas principales**: Bash (adaptador universal), Read, Edit, Write, Grep, Glob, Task (sub-agentes), TodoWrite. Ese es todo el arsenal.

   **Evolución de la estrategia de búsqueda**: Las primeras versiones de Claude Code experimentaron con RAG usando embeddings de Voyage para búsqueda semántica de código. Anthropic cambió a búsqueda agéntica basada en grep (ripgrep) después de que benchmarks internos mostraran un rendimiento superior con menor complejidad operacional — sin necesidad de sincronización de índices, sin riesgos de seguridad por proveedores externos de embeddings. Esta filosofía de "Buscar, no indexar" intercambia latencia/tokens por simplicidad/seguridad. Hay plugins de la comunidad (ast-grep para patrones AST) y servidores MCP (Serena para símbolos, grepai para RAG) disponibles para necesidades especializadas.

   *Fuente*: [Latent Space podcast](https://www.latent.space/p/claude-code) (Mayo 2025), documentación de ast-grep

3. **Presupuesto de 200K tokens**: La ventana de contexto se comparte entre el system prompt, el historial, los resultados de herramientas y el buffer de respuesta. Se auto-compacta al ~75-92% de capacidad.

4. **Sub-agentes = Aislamiento**: La herramienta `Task` genera sub-agentes con su propio contexto. No pueden generar más sub-agentes (depth=1). Solo su resumen regresa.

5. **Filosofía**: "Menos andamiaje, más modelo" — confía en el razonamiento de Claude en lugar de construir sistemas de orquestación complejos a su alrededor.

---

## Resumen visual

Antes de profundizar en los detalles técnicos, este diagrama de Mohamed Ali Ben Salem captura la arquitectura esencial:

![Claude Code Architecture Overview](./images/claude-code-architecture-overview.jpeg)

*Fuente: [Mohamed Ali Ben Salem en LinkedIn](https://www.linkedin.com/posts/mohamed-ali-ben-salem-2b777b9a_en-ce-moment-je-vois-passer-des-posts-du-activity-7420592149110362112-eY5a) — Usado con atribución*

**Punto clave**: Claude Code NO es un nuevo modelo de IA — es una capa de orquestación que conecta a Claude (Opus/Sonnet/Haiku) con tu entorno de desarrollo a través de edición de archivos, ejecución de comandos y navegación del repositorio.

---

## Tabla de contenidos

- [Resumen visual](#resumen-visual)

1. [El bucle principal](#1-el-bucle-principal)
2. [El arsenal de herramientas](#2-el-arsenal-de-herramientas)
3. [Internos de la gestión de contexto](#3-internos-de-la-gestión-de-contexto)
4. [Arquitectura de sub-agentes](#4-arquitectura-de-sub-agentes)
5. [Modelo de permisos y seguridad](#5-modelo-de-permisos-y-seguridad)
6. [Integración MCP](#6-integración-mcp)
7. [La herramienta Edit: Cómo funciona realmente](#7-la-herramienta-edit-cómo-funciona-realmente)
8. [Persistencia de sesión](#8-persistencia-de-sesión)
9. [Filosofía: Menos andamiaje, más modelo](#9-filosofía-menos-andamiaje-más-modelo)
10. [Claude Code vs Alternativas](#10-claude-code-vs-alternativas)
11. [Fuentes y referencias](#11-fuentes-y-referencias)
12. [Apéndice: Lo que no sabemos](#12-apéndice-lo-que-no-sabemos)

---

## 1. El bucle principal

**Confianza**: 100% (Nivel 1 - Oficial)
**Fuente**: [Blog de ingeniería de Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices)

En su núcleo, Claude Code es notablemente simple:

```
┌─────────────────────────────────────────────────────────────┐
│                    CLAUDE CODE MASTER LOOP                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────────┐                                          │
│   │  Your Prompt │                                          │
│   └──────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│   ┌──────────────────────────────────────────────────────┐  │
│   │                                                      │  │
│   │                  CLAUDE REASONS                      │  │
│   │        (No classifier, no routing layer)             │  │
│   │                                                      │  │
│   └────────────────────────┬─────────────────────────────┘  │
│                            │                                │
│                            ▼                                │
│                   ┌────────────────┐                        │
│                   │  Tool Call?    │                        │
│                   └───────┬────────┘                        │
│                           │                                 │
│              YES          │           NO                    │
│         ┌─────────────────┴─────────────────┐               │
│         │                                   │               │
│         ▼                                   ▼               │
│  ┌────────────┐                      ┌────────────┐         │
│  │  Execute   │                      │   Text     │         │
│  │   Tool     │                      │  Response  │         │
│  │            │                      │   (DONE)   │         │
│  └─────┬──────┘                      └────────────┘         │
│        │                                                    │
│        ▼                                                    │
│  ┌─────────────┐                                            │
│  │ Feed Result │                                            │
│  │  to Claude  │──────────────────┐                         │
│  └─────────────┘                  │                         │
│                                   │                         │
│                                   ▼                         │
│                          ┌────────────────┐                 │
│                          │   LOOP BACK    │                 │
│                          │  (Next turn)   │                 │
│                          └────────────────┘                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Qué significa esto

Toda la arquitectura es un simple bucle `while`:

```
while (claude_response.has_tool_call):
    result = execute_tool(tool_call)
    claude_response = send_to_claude(result)
return claude_response.text
```

**No hay:**
- Clasificador de intención
- Router de tareas
- Pipeline RAG/embeddings
- Orquestador DAG
- Separación planificador/ejecutor

El modelo mismo decide cuándo llamar herramientas, qué herramientas llamar y cuándo terminar. Este es el patrón de "bucle agéntico" descrito en el blog de ingeniería de Anthropic.

### ¿Por qué este diseño?

1. **Simplicidad**: Menos componentes = menos modos de fallo
2. **Guiado por el modelo**: El razonamiento de Claude es mejor que heurísticas codificadas manualmente
3. **Flexibilidad**: Ningún pipeline rígido limita lo que Claude puede hacer
4. **Depuración fácil**: Es fácil entender qué pasó y por qué

### Auditoría de capacidades nativas

Usa esta lista de verificación para confirmar que entiendes toda la superficie de Claude Code. Cada capacidad está documentada en detalle en otras partes de esta guía.

**Las 11 capacidades nativas**:

- [ ] **Event Hooks** — Scripts Bash/PowerShell que se activan en la ejecución de herramientas
  - PreToolUse, PostToolUse, UserPromptSubmit, Notification
  - Ver: [Sección 5 Hooks](#5-modelo-de-permisos-y-seguridad)

- [ ] **Skill-Scoped Hooks** — Event hooks específicos del contexto de ejecución de skills
  - Gestión del ciclo de vida por skill
  - Ver: [Sección 5.11 de la Guía Principal](./ultimate-guide.md#511-skills)

- [ ] **Background Agents** — Ejecución asíncrona de tareas (suites de tests, operaciones largas)
  - Generación de agentes sin bloqueo
  - Ver: [Sección 4.2 Arquitectura de sub-agentes](#4-arquitectura-de-sub-agentes)

- [ ] **Explore Subagent** — `/explore` para análisis del codebase
  - Exploración del codebase en modo solo lectura
  - Ver: [Sección 4.2 Sub-agentes](#4-arquitectura-de-sub-agentes)

- [ ] **Plan Subagent** — `/plan` para modo de planificación en solo lectura
  - Exploración arquitectónica segura
  - Ver: [Sección 2.3 de la Guía Principal](./ultimate-guide.md#23-plan-mode)

- [ ] **Task Tool** — Delegación jerárquica de tareas a agentes especializados
  - Ejecución paralela de tareas, sub-agentes depth=1
  - Ver: [Sección 4.2 Arquitectura de sub-agentes](#4-arquitectura-de-sub-agentes)

- [ ] **Agent Teams** — Coordinación multi-agente en paralelo (experimental v2.1.32+)
  - Coordinación basada en Git, reclamación autónoma de tareas
  - Ver: [Sección 9.20 de la Guía Principal](./ultimate-guide.md#920-agent-teams)

- [ ] **Per-Task Model Selection** — Cambio dinámico de modelo a mitad de sesión
  - `/model opus|sonnet|haiku` en los límites de tareas
  - Ver: [Sección 10 Optimización de costos](#10-claude-code-vs-alternativas)

- [ ] **Integración del protocolo MCP** — Model Context Protocol para extensiones de herramientas
  - Context7, Sequential, Serena, Playwright, etc.
  - Ver: [Sección 6 Integración MCP](#6-integración-mcp)

- [ ] **Modos de permisos** — Control granular sobre la ejecución de herramientas
  - Default, auto-accept, plan mode, reglas personalizadas
  - Ver: [Sección 5 Modelo de permisos y seguridad](#5-modelo-de-permisos-y-seguridad)

- [ ] **Session Memory** — Contexto persistente entre sesiones
  - CLAUDE.md, archivos de memoria, estado del proyecto
  - Ver: [Sección 8 Persistencia de sesión](#8-persistencia-de-sesión)

**Consejo de onboarding**: Si no has explorado las 11 capacidades, probablemente estés perdiendo oportunidades de productividad. Enfócate en los elementos sin marcar de arriba.

**Fuente**: Sintetizado del [análisis de Gur Sannikov](https://www.linkedin.com/posts/gursannikov_claudecode-embeddedengineering-aiagents-activity-7423851983331328001-DrFb)

---

## 2. El arsenal de herramientas

**Confianza**: 100% (Nivel 1 - Oficial)
**Fuente**: [code.claude.com/docs](https://code.claude.com/docs/en/setup)

Claude Code tiene exactamente 8 herramientas principales:

| Herramienta | Propósito | Comportamiento clave | Costo en tokens |
|-------------|-----------|---------------------|-----------------|
| `Bash` | Ejecutar comandos de shell | Adaptador universal, la más poderosa | Bajo (comando) + Variable (salida) |
| `Read` | Leer contenido de archivos | Máximo 2000 líneas, maneja truncamiento | Alto para archivos grandes |
| `Edit` | Modificar archivos existentes | Basada en diff, requiere coincidencia exacta | Medio |
| `Write` | Crear/sobrescribir archivos | Debe leer primero si el archivo existe | Medio |
| `Grep` | Buscar contenido de archivos | Basada en ripgrep (regex), reemplazó el enfoque RAG/embeddings. Para búsqueda estructural de código (basada en AST), ver plugin ast-grep. Comparación: Grep (rápido, simple) vs ast-grep (preciso, requiere configuración) vs Serena MCP (semántico, consciente de símbolos) | Bajo |
| `Glob` | Encontrar archivos por patrón | Coincidencia de rutas, ordenado por mtime | Bajo |
| `Task` | Generar sub-agentes | Contexto aislado, límite depth=1 | Alto (nuevo contexto) |
| `TodoWrite` | Rastrear progreso | Gestión estructurada de tareas | Bajo |

### El adaptador universal Bash

**Punto clave**: Bash es la navaja suiza de Claude. Puede:

- Ejecutar cualquier herramienta CLI (git, npm, docker, curl...)
- Ejecutar scripts
- Encadenar comandos con pipes
- Acceder al estado del sistema

El modelo ha sido entrenado con cantidades masivas de datos de shell, haciéndolo altamente efectivo para usar Bash como adaptador universal cuando las herramientas especializadas no son suficientes.

### Lógica de selección de herramientas

Claude decide qué herramienta usar según la tarea. No hay enrutamiento codificado:

```
┌─────────────────────────────────────────────────────┐
│              TOOL SELECTION (Model-Driven)          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  "Read auth.ts"           → Read tool               │
│  "Find all test files"    → Glob tool               │
│  "Search for TODO"        → Grep tool               │
│  "Run npm test"           → Bash tool               │
│  "Explore the codebase"   → Task tool (sub-agent)   │
│  "Track my progress"      → TodoWrite tool          │
│                                                     │
│  The model learns these patterns during training,   │
│  not from explicit rules.                           │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Ecosistema extendido de herramientas

Más allá de las 8 herramientas principales, Claude Code puede aprovechar:

**Servidores MCP** (Model Context Protocol):
- **Serena**: Navegación de código consciente de símbolos + memoria de sesión
- **grepai**: Búsqueda semántica + análisis de gráfico de llamadas (basado en Ollama)
- **Context7**: Consulta de documentación oficial de bibliotecas
- **Sequential**: Razonamiento estructurado multi-paso
- **Playwright**: Automatización de navegador y pruebas E2E
- **claude-code-ultimate-guide**: 12 herramientas — búsqueda en la guía, seguimiento de releases, `compare_versions`, búsqueda de amenazas de seguridad (`get_threat`, `list_threats` con 28 CVEs + 655 skills maliciosos), búsqueda de templates (`search_examples`) — `npx -y claude-code-ultimate-guide-mcp`

**Plugins de la comunidad**:
- **ast-grep**: Búsqueda estructural de código basada en AST (invocación explícita)

### Matriz de selección de herramientas de búsqueda

Claude Code ofrece múltiples formas de buscar código, cada una con fortalezas específicas:

| Necesidad de búsqueda | Herramienta nativa | Alternativa MCP/Plugin | Cuándo escalar |
|------------------------|-------------------|----------------------|----------------|
| Texto exacto | `Grep` (ripgrep) | - | Nunca (la más rápida) |
| Nombre de función | `Grep` | Serena `find_symbol` | Refactoring multi-archivo |
| Por significado | - | grepai `search` | No conoces el texto exacto |
| Gráfico de llamadas | - | grepai `trace_callers` | Análisis de dependencias |
| Patrón estructural | - | ast-grep | Migraciones grandes (>50k líneas) |
| Estructura de archivos | - | Serena `get_symbols_overview` | Necesitas contexto de símbolos |

**Comparación de rendimiento**:

| Herramienta | Velocidad | Configuración | Caso de uso |
|-------------|-----------|---------------|-------------|
| Grep (ripgrep) | ⚡ ~20ms | ✅ Ninguna | 90% de las búsquedas |
| Serena | ⚡ ~100ms | ⚠️ MCP | Refactoring, símbolos |
| grepai | 🐢 ~500ms | ⚠️ Ollama + MCP | Semántica, gráfico de llamadas |
| ast-grep | 🕐 ~200ms | ⚠️ Plugin | Patrones AST, migraciones |

**Principio de decisión**: Empieza con Grep (la más rápida), escala a herramientas especializadas solo cuando sea necesario.

> **📖 Profundización**: Ver [Search Tools Mastery](../workflows/search-tools-mastery.md) para flujos de trabajo completos combinando todas las herramientas de búsqueda.

---

## 3. Internos de la gestión de contexto

**Confianza**: 80% (Nivel 2 - Parcialmente oficial)
**Fuentes**:
- [platform.claude.com/docs](https://platform.claude.com/docs/en/build-with-claude/context-windows) (Nivel 1)
- Comportamiento observado (Nivel 2)

Claude Code opera dentro de una ventana de contexto fija (~200K tokens, varía según el modelo).

### Desglose del presupuesto de contexto

```
┌─────────────────────────────────────────────────────────────┐
│                 CONTEXT BUDGET (~200K tokens)               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ System Prompt                            (~5-15K)    │   │
│  │ • Tool definitions                                   │   │
│  │ • Safety instructions                                │   │
│  │ • Behavioral guidelines                              │   │
│  │ • See detailed breakdown below ↓                     │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │ CLAUDE.md Files                          (~1-10K)    │   │
│  │ • Global ~/.claude/CLAUDE.md                         │   │
│  │ • Project /CLAUDE.md                                 │   │
│  │ • Local /.claude/CLAUDE.md                           │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │ Conversation History                     (variable)  │   │
│  │ • Your prompts                                       │   │
│  │ • Claude's responses                                 │   │
│  │ • Tool call records                                  │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │ Tool Results                             (variable)  │   │
│  │ • File contents from Read                            │   │
│  │ • Command outputs from Bash                          │   │
│  │ • Search results from Grep                           │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │ Reserved for Response                    (~40-45K)   │   │
│  │ • Claude's thinking                                  │   │
│  │ • Generated code/text                                │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  USABLE = Total - System - Reserved ≈ 140-150K tokens       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Contenido del system prompt

**Confianza**: 100% (Nivel 1 - Documentación oficial de Anthropic)
**Fuentes**:
- [Notas de release de system prompts de Anthropic](https://platform.claude.com/docs/en/release-notes/system-prompts)
- [Ingeniería de Anthropic: Mejores prácticas de Claude Code](https://www.anthropic.com/engineering/claude-code-best-practices)

Los system prompts de Claude (~5-15K tokens) son **publicados públicamente** por Anthropic como parte de su compromiso con la transparencia. Estos prompts definen:

**Componentes principales**:
- **Definiciones de herramientas**: Bash, Read, Edit, Write, Grep, Glob, Task, TodoWrite
- **Instrucciones de seguridad**: Políticas de contenido, patrones de rechazo (ver [Security Hardening](./security-hardening.md))
- **Guías de comportamiento**: Enfoque en la tarea primero, MVP primero, no sobre-ingeniería
- **Instrucciones de contexto**: Cómo recopilar y usar el contexto del proyecto

**Distinciones importantes**:
- **Claude.ai/Móvil**: Prompts publicados disponibles públicamente
- **API de Anthropic**: Instrucciones por defecto diferentes, configurables por desarrolladores
- **Claude Code CLI**: Asistente de codificación agéntico con comportamiento de recopilación de contexto

**Análisis de la comunidad** (para una comprensión más profunda):
- **Análisis de Claude 4 por Simon Willison** (Mayo 2025): [Inmersión en bloques de pensamiento, reglas de búsqueda, medidas de seguridad](https://simonwillison.net/2025/May/25/claude-4-system-prompt/)
- **Análisis técnico de PromptHub** (Junio 2025): [Análisis detallado de patrones de prompt engineering](https://www.prompthub.us/blog/an-analysis-of-the-claude-4-system-prompt)

→ **Referencia cruzada**: Para implicaciones de seguridad, ver [Sección 5: Modelo de permisos y seguridad](#5-modelo-de-permisos-y-seguridad)

**Nota**: Los system prompts de Claude Code pueden diferir de las versiones de Claude.ai/móvil. Las fuentes anteriores cubren la familia Claude; los prompts específicos de Code están integrados en el comportamiento de la herramienta CLI.

---

### Auto-compactación

**Confianza**: 75% (Nivel 2 - Verificado por la comunidad con respaldo de investigación)

Cuando el uso del contexto excede un umbral, Claude Code resume automáticamente los turnos más antiguos de la conversación:

| Fuente | Umbral reportado | Notas |
|--------|-----------------|-------|
| Extensión VS Code | ~75% de uso (25% restante) | [GitHub #11819](https://github.com/anthropics/claude-code/issues/11819) (Nov 2025) |
| Versión CLI | 1-5% restante | Más conservador que VS Code |
| Análisis de PromptLayer | 92% | Observación histórica |
| Steve Kinney | 95% | [Guía de gestión de sesiones](https://stevekinney.com/courses/ai-development/claude-code-session-management) (Jul 2025) |
| Activación manual `/compact` | En cualquier momento | Control manual |

**Qué sucede durante la compactación:**

1. Los turnos más antiguos de la conversación se resumen
2. Los resultados de herramientas se condensan
3. El contexto reciente se preserva completo
4. El modelo recibe una señal de "el contexto fue compactado"

**Impacto en el rendimiento** (respaldado por investigación):

Investigaciones recientes y observaciones de profesionales confirman **degradación de calidad con la auto-compactación**:

- **El rendimiento de LLM cae 50-70% en tareas complejas** cuando el contexto crece de 1K a 32K tokens ([Investigación Context Rot](https://research.trychroma.com/context-rot), Jul 2025)
- **11 de 12 modelos caen por debajo del 50% de su rendimiento en contexto corto** a 32K tokens (benchmark NoLiMa)
- **Auto-compact pierde matices y rompe referencias** a través de ciclos de compresión repetidos ([Claude ahorra tokens, olvida todo](https://golev.com/post/claude-saves-tokens-forgets-everything/), Ene 2026)
- **El mecanismo de atención tiene dificultades** con la carga de recuperación en escenarios de contexto alto

**Consenso de la comunidad**: `/compact` manual en puntos de quiebre lógicos > esperar a que auto-compact se active.

**Estrategia recomendada** ([Lorenz, 2026](https://www.linkedin.com/posts/robin-lorenz-54055412a_claudecode-contextengineering-aiengineering-activity-7425136701515251713)):

| Contexto % | Acción | Justificación |
|------------|--------|---------------|
| **70%** | Advertencia - Planificar limpieza | Conciencia temprana |
| **85%** | Traspaso manual recomendado | Prevenir degradación por auto-compact |
| **95%** | Forzar traspaso | Degradación severa de calidad |

**Control del usuario**: Usa `/compact` manualmente para activar la sumarización en puntos de quiebre lógicos, o usa **traspasos de sesión** (ver [Traspasos de sesión](#traspasos-de-sesión)) para preservar la intención sobre el historial comprimido.

### Estrategias de preservación de contexto

| Estrategia | Cuándo usar | Cómo |
|------------|-------------|------|
| Sub-agentes | Tareas exploratorias | Herramienta `Task` para búsqueda aislada |
| Compact manual | Limpieza proactiva | Comando `/compact` |
| Limpiar sesión | Se necesita inicio limpio | Comando `/clear` |
| Lecturas específicas | Sabes lo que necesitas | Leer archivos exactos, no directorios |
| CLAUDE.md | Contexto persistente | Almacenar convenciones en archivos de memoria |

### Límites de degradación de sesión

**Confianza**: 70% (Nivel 2 - Estudios de profesionales, investigación arXiv)

La efectividad de Claude Code se degrada de forma predecible bajo ciertas condiciones:

| Condición | Umbral observado | Síntoma |
|-----------|-----------------|---------|
| Turnos de conversación | **15-25 turnos** | Pierde seguimiento de restricciones anteriores |
| Acumulación de tokens | **80-100K tokens** | Ignora requisitos declarados al inicio de la sesión |
| Alcance del problema | **>5 archivos simultáneamente** | Cambios inconsistentes, archivos omitidos |

**Tasas de éxito por alcance** (de estudios de profesionales):

| Alcance | Tasa de éxito | Ejemplo |
|---------|---------------|---------|
| 1-3 archivos | ~85% | Corregir bug en un solo módulo |
| 4-7 archivos | ~60% | Refactorizar feature entre componentes |
| 8+ archivos | ~40% | Cambios en todo el codebase |

**Estrategias de mitigación**:

1. **Prompts de checkpoint**: "Antes de continuar, resume los requisitos y restricciones actuales."
2. **Reinicios de sesión**: Empezar de cero para nuevas tareas (`/clear`)
3. **Acotar estrictamente**: Dividir tareas grandes en sub-tareas enfocadas
4. **Usar sub-agentes**: Delegar exploración a la herramienta `Task` para preservar el contexto principal

---

## 4. Arquitectura de sub-agentes

**Confianza**: 100% (Nivel 1 - Comportamiento documentado)
**Fuente**: [code.claude.com/docs](https://code.claude.com/docs/en/setup) + System prompt (visible en las definiciones de herramientas)

La herramienta `Task` genera sub-agentes para trabajo paralelo o aislado.

### Modelo de aislamiento

```
┌─────────────────────────────────────────────────────────────┐
│                        MAIN AGENT                           │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Context: Full conversation + all file reads           │  │
│  │                                                       │  │
│  │         Task("Explore authentication patterns")       │  │
│  │                        │                              │  │
│  │                        ▼                              │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │             SUB-AGENT (Spawned)                 │  │  │
│  │  │                                                 │  │  │
│  │  │  • Own fresh context window                     │  │  │
│  │  │  • Receives: task description only              │  │  │
│  │  │  • Has access to: same tools (except Task)      │  │  │
│  │  │  • CANNOT spawn sub-sub-agents (depth = 1)      │  │  │
│  │  │  • Returns: summary text only                   │  │  │
│  │  │                                                 │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  │                        │                              │  │
│  │                        ▼                              │  │
│  │         Result: "Found 3 auth patterns: JWT in..."    │  │
│  │         (Only this text enters main context)          │  │
│  │                                                       │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### ¿Por qué depth = 1?

Limitar los sub-agentes a un nivel previene:

1. **Explosión recursiva**: La "agent-ception" consumiría recursos infinitos
2. **Contaminación de contexto**: Cada nivel acumularía contexto
3. **Pesadillas de depuración**: Rastrear cadenas de agentes multinivel es difícil
4. **Costos impredecibles**: Agentes anidados = uso de tokens impredecible

### Tipos de sub-agentes

Claude Code ofrece tipos de sub-agentes especializados a través del parámetro `subagent_type`:

| Tipo | Propósito | Herramientas disponibles |
|------|-----------|--------------------------|
| `Explore` | Exploración del codebase | Todas las herramientas de solo lectura |
| `Plan` | Planificación de arquitectura | Todas excepto Edit/Write |
| `Bash` | Ejecución de comandos | Solo Bash |
| `general-purpose` | Multi-paso complejo | Todas las herramientas |

### Cuándo usar sub-agentes

| Caso de uso | Por qué el sub-agente ayuda |
|-------------|----------------------------|
| Buscar en codebases grandes | Mantiene limpio el contexto principal |
| Exploración en paralelo | Múltiples búsquedas simultáneamente |
| Exploración riesgosa | Los errores no contaminan el contexto principal |
| Análisis especializado | Diferente "mentalidad" para diferentes tareas |

---

## 5. Modelo de permisos y seguridad

**Confianza**: 100% (Nivel 1 - Oficial)
**Fuentes**:
- [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks)
- [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)

Claude Code tiene un modelo de seguridad por capas:

```
┌─────────────────────────────────────────────────────────────┐
│                    PERMISSION LAYERS                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Layer 1: INTERACTIVE PROMPTS                               │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ Claude wants to run: rm -rf node_modules               │ │
│  │ [Allow once] [Allow always] [Deny] [Edit command]      │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                  │
│                          ▼                                  │
│  Layer 2: ALLOW/DENY RULES (settings.json)                  │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ {                                                      │ │
│  │   "permissions": {                                     │ │
│  │     "allow": ["Bash(npm *)", "Read"],              │ │
│  │     "deny": ["Bash(rm -rf *)"]                         │ │
│  │   }                                                    │ │
│  │ }                                                      │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                  │
│                          ▼                                  │
│  Layer 3: HOOKS (Pre/Post execution)                        │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ PreToolUse: Validate before execution                  │ │
│  │ PostToolUse: Audit after execution                     │ │
│  │ PermissionRequest: Override permission prompts         │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                  │
│                          ▼                                  │
│  Layer 4: SANDBOX MODE (Optional isolation)                 │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ Filesystem isolation + Network restrictions            │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Detección de patrones peligrosos

**Confianza**: 80% (Nivel 2 - Observado pero no exhaustivo)

Claude Code parece marcar ciertos patrones para escrutinio adicional:

| Patrón | Riesgo | Comportamiento |
|--------|--------|----------------|
| `rm -rf` | Eliminación destructiva | Siempre solicita confirmación |
| `sudo` | Escalación de privilegios | Siempre solicita confirmación |
| `curl \| sh` | Ejecución remota de código | Siempre solicita confirmación |
| `chmod 777` | Permisos inseguros | Siempre solicita confirmación |
| `git push --force` | Destrucción de historial | Siempre solicita confirmación |
| `DROP TABLE` | Destrucción de datos | Siempre solicita confirmación |

Esta no es una lista de bloqueo completa — los patrones probablemente se detectan a través del entrenamiento del modelo en lugar de reglas explícitas.

### Sandbox nativo (v2.1.0+)

**Confianza**: 100% (Nivel 1 - Oficial)
**Fuente**: [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)

Claude Code incluye **sandboxing nativo** incorporado usando primitivas a nivel de sistema operativo para aislamiento a nivel de proceso:

```
┌──────────────────────────────────────────────────────┐
│               Native Sandbox Architecture            │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Bash Command Request                                │
│       │                                              │
│       ▼                                              │
│  Sandbox Wrapper (Seatbelt/bubblewrap)               │
│       │                                              │
│       ├─ Filesystem: read all, write CWD only        │
│       ├─ Network: SOCKS5 proxy + domain filtering    │
│       ├─ Process: isolated environment               │
│       │                                              │
│       ▼                                              │
│  OS Kernel Enforcement                               │
│       │                                              │
│       ├─ Allowed: operations within boundaries       │
│       ├─ Blocked: violations at system call level    │
│       └─ Notify: user receives alert on violation    │
│                                                      │
└──────────────────────────────────────────────────────┘
```

**Primitivas del SO**:

| Plataforma | Mecanismo | Notas |
|------------|-----------|-------|
| **macOS** | Seatbelt (TrustedBSD MAC) | Incorporado, filtrado de llamadas al sistema a nivel de kernel |
| **Linux/WSL2** | bubblewrap (namespaces + seccomp) | Requiere: `sudo apt-get install bubblewrap socat` |
| **WSL1** | ❌ No soportado | bubblewrap necesita características del kernel no disponibles |
| **Windows** | ⏳ Planeado | Aún no disponible |

**Modelo de aislamiento**:

1. **Sistema de archivos**:
   - **Lectura**: Todo el equipo (excepto rutas denegadas)
   - **Escritura**: Solo el directorio de trabajo actual (configurable)
   - **Bloqueado**: Modificaciones fuera del CWD, directorios de credenciales (`~/.ssh`, `~/.aws`)

2. **Red**:
   - **Proxy**: Todas las conexiones enrutadas a través de proxy SOCKS5
   - **Filtrado de dominios**: Modo de lista permitida/denegada
   - **Bloqueado por defecto**: CIDRs privados, rangos de localhost

3. **Proceso**:
   - **Kernel compartido**: Vulnerable a exploits de kernel (a diferencia de Docker microVM)
   - **Procesos hijos**: Heredan las mismas restricciones del sandbox
   - **Escape**: Parámetro `dangerouslyDisableSandbox` para herramientas incompatibles

**Modos de sandbox**:

- **Modo auto-allow**: Comandos Bash auto-aprobados si están en sandbox (recomendado para desarrollo diario)
- **Modo de permisos regulares**: Todos los comandos requieren aprobación explícita (alta seguridad)

**Compromisos de seguridad**:

| Aspecto | Sandbox nativo | Docker Sandboxes (microVM) |
|---------|---------------|---------------------------|
| **Aislamiento de kernel** | ❌ Kernel compartido | ✅ Kernel separado por VM |
| **Configuración** | 0 dependencias (macOS), 2 paquetes (Linux) | Docker Desktop 4.58+ |
| **Overhead** | Mínimo (~1-3% CPU) | Moderado (~5-10% CPU) |
| **Caso de uso** | Desarrollo diario, código confiable | Código no confiable, máxima seguridad |

**Limitaciones de seguridad**:

⚠️ **Domain fronting**: CDNs (Cloudflare, Akamai) pueden evadir el filtrado de dominios
⚠️ **Unix sockets**: `allowUnixSockets` mal configurado otorga escalación de privilegios
⚠️ **Sistema de archivos**: Permisos de escritura demasiado amplios habilitan ataques en directorios de `$PATH`

**Cuándo usar**:

- ✅ **Sandbox nativo**: Desarrollo diario, equipo confiable, configuración ligera
- ✅ **Docker Sandboxes**: Código no confiable, protección contra exploits de kernel, se necesita Docker-in-Docker

**Profundización**: Ver [Guía de sandboxing nativo](./sandbox-native.md) para referencia técnica completa, ejemplos de configuración y solución de problemas.

### Sistema de Hooks

Los hooks permiten control programático sobre las acciones de Claude:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{
          "type": "command",
          "command": "/path/to/validate-command.sh"
        }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [{
          "type": "command",
          "command": "/path/to/audit-log.sh"
        }]
      }
    ]
  }
}
```

**Capacidades de hooks:**

| Capacidad | Soportado | Cómo |
|-----------|-----------|------|
| Bloquear ejecución | Sí | Exit code 2 |
| Modificar parámetros | Sí | Retornar JSON modificado |
| Registrar acciones | Sí | Escribir a archivo en el hook |
| Procesamiento asíncrono | Sí | Establecer `async: true` en la configuración del hook (v2.1.0+) |

**Payload JSON del hook** (pasado vía stdin):

```json
{
  "session_id": "abc123",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl",
  "cwd": "/path/to/project",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm install lodash"
  }
}
```

Campos comunes enviados a todos los eventos: `session_id`, `transcript_path`, `cwd`, `permission_mode`, `hook_event_name`. Los campos específicos del evento (ej., `tool_name`/`tool_input` para PreToolUse) se agregan encima.

→ **Referencia cruzada**: Ver [Sección 7 - Hooks](./ultimate-guide.md#7-hooks) en la guía principal para ejemplos completos.

---

## 6. Integración MCP

**Confianza**: 100% (Nivel 1 - Oficial)
**Fuente**: [code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)

Los servidores MCP (Model Context Protocol) extienden Claude Code con herramientas adicionales.

### Resumen de la arquitectura MCP

> **💡 Guía visual**: El siguiente diagrama ilustra cómo MCP crea una capa de control segura entre los LLMs y los sistemas reales. La capa LLM **no tiene acceso directo a datos** - el servidor MCP aplica políticas de seguridad antes de que las herramientas puedan interactuar con bases de datos, APIs o archivos.

![MCP Architecture - 7-Layer Security Model](./images/mcp-architecture-diagram.svg)

*Figura 1: Arquitectura MCP mostrando la separación entre pensamiento (LLM), control (MCP Server) y ejecución (Tools). Diseño inspirado en la [visualización de Dinesh Kumar en LinkedIn](https://www.linkedin.com/posts/dinesh-kumar-6b0528b4_model-context-protocol-mcp-why-it-came-activity-7419969525795782656-VoFh), recreado bajo licencia Apache-2.0.*

**Límites de seguridad clave**:
- **Capa amarilla (LLM)**: Solo razonamiento - **Sin acceso a datos**
- **Capa naranja (MCP Server)**: Punto de control de seguridad (políticas, validación, logs)
- **Capa gris (Sistemas reales)**: Datos protegidos - **Ocultos de la IA**

### Cómo funciona MCP (Detalles técnicos)

```
┌─────────────────────────────────────────────────────────────┐
│                    MCP INTEGRATION                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                  CLAUDE CODE                        │    │
│  │                                                     │    │
│  │   Native Tools        MCP Tools                     │    │
│  │   ┌─────────┐        ┌─────────────────────────┐    │    │
│  │   │ Bash    │        │ mcp__serena__*          │    │    │
│  │   │ Read    │        │ mcp__context7__*        │    │    │
│  │   │ Edit    │        │ mcp__playwright__*      │    │    │
│  │   │ ...     │        │ mcp__custom__*          │    │    │
│  │   └─────────┘        └───────────┬─────────────┘    │    │
│  │                                  │                  │    │
│  └──────────────────────────────────┼──────────────────┘    │
│                                     │                       │
│                           JSON-RPC 2.0                      │
│                                     │                       │
│                                     ▼                       │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                  MCP SERVER                         │    │
│  │                                                     │    │
│  │   stdio/HTTP transport                              │    │
│  │   Tool definitions (JSON Schema)                    │    │
│  │   Tool implementations                              │    │
│  │                                                     │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Datos clave de MCP

| Aspecto | Comportamiento |
|---------|----------------|
| Protocolo | JSON-RPC 2.0 sobre stdio o HTTP |
| Nomenclatura de herramientas | Convención `mcp__<server>__<tool>` |
| Compartir contexto | Solo a través de parámetros de herramientas y valores de retorno |
| Ciclo de vida | El servidor inicia en el primer uso, permanece activo durante la sesión |
| Permisos | Mismo sistema que las herramientas nativas |

### Lo que MCP no puede hacer

| Limitación | Explicación |
|------------|-------------|
| Acceder al historial de conversación | Solo ve los parámetros de herramientas, no el contexto completo |
| Mantener estado entre llamadas | Cada llamada es independiente (a menos que el servidor implemente caché) |
| Modificar el system prompt de Claude | Solo herramientas, sin inyección de prompts |
| Evadir permisos | Misma capa de seguridad que las herramientas nativas |

→ **Referencia cruzada**: Ver [Sección 8.6 - Seguridad MCP](./ultimate-guide.md#86-mcp-security) para consideraciones de seguridad.

### Extensiones MCP: Apps (SEP-1865)

**Estado**: Estable (26 de enero de 2026)
**Especificación**: [SEP-1865 en GitHub](https://github.com/modelcontextprotocol/ext-apps)
**Co-autoría**: OpenAI, Anthropic, creadores de MCP-UI

#### ¿Qué son las MCP Apps?

MCP Apps es la **primera extensión oficial** del Model Context Protocol, que permite a los servidores MCP entregar **interfaces de usuario interactivas** junto con las respuestas tradicionales de herramientas.

**El problema resuelto**: Las respuestas tradicionales basadas en texto crean fricción para flujos de trabajo que requieren exploración. Cada interacción (ordenar, filtrar, profundizar) demanda un nuevo ciclo de prompts. MCP Apps elimina esta "brecha de contexto" al renderizar interfaces interactivas directamente en la conversación.

#### Arquitectura técnica

**Dos primitivas principales**:

1. **Herramientas con metadatos de UI**:
   ```json
   {
     "name": "query_database",
     "description": "Query customer database",
     "_meta": {
       "ui": {
         "resourceUri": "ui://dashboard/customers"
       }
     }
   }
   ```

2. **Recursos UI** (esquema `ui://`):
   - Bundles HTML/JavaScript del lado del servidor
   - Renderizados en iframes con sandbox por el host
   - Comunicación bidireccional JSON-RPC vía `postMessage`

**Flujo de comunicación**:

```
┌─────────────────────────────────────────────────────────┐
│                  MCP APPS ARCHITECTURE                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐         ┌──────────────┐             │
│  │  MCP Client  │◄───────►│  MCP Server  │             │
│  │ (Claude/IDE) │ JSON-RPC│  (Your App)  │             │
│  └──────┬───────┘         └──────────────┘             │
│         │                                               │
│         │ Fetches ui:// resource                       │
│         ▼                                               │
│  ┌─────────────────────────────────────────┐            │
│  │     Sandboxed Iframe (UI Render)        │            │
│  │  ┌───────────────────────────────────┐  │            │
│  │  │  HTML/JS Bundle from Server       │  │            │
│  │  │  - Interactive dashboard           │  │            │
│  │  │  - Forms with validation           │  │            │
│  │  │  - Real-time data visualization    │  │            │
│  │  └───────────────────────────────────┘  │            │
│  │                                          │            │
│  │  postMessage ◄─────► JSON-RPC           │            │
│  └─────────────────────────────────────────┘            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Modelo de seguridad

**Protección multicapa**:

| Capa | Protección |
|------|------------|
| **Sandbox de iframe** | Permisos restringidos (sin acceso directo al sistema) |
| **Templates pre-declarados** | Los hosts revisan HTML/JS antes de renderizar |
| **Mensajería auditable** | Toda la comunicación UI-a-host vía logs JSON-RPC |
| **Consentimiento del usuario** | Requisito opcional para llamadas a herramientas iniciadas por la UI |
| **Bloqueo de contenido** | Los hosts pueden rechazar recursos sospechosos antes del renderizado |

→ **Referencia cruzada**: Ver [Sección 8.6 - Seguridad MCP](./ultimate-guide.md#86-mcp-security) para consideraciones de seguridad MCP más amplias.

#### SDK: @modelcontextprotocol/ext-apps

**Instalación**:
```bash
npm install @modelcontextprotocol/ext-apps
```

**API principal** (agnóstica de framework):

```typescript
import { App } from '@modelcontextprotocol/ext-apps';

const app = new App();

// 1. Establish communication with host
await app.connect();

// 2. Receive tool results from host
app.ontoolresult = (result) => {
  // Update UI with tool execution results
  updateDashboard(result.data);
};

// 3. Call server tools from UI
await app.callServerTool('fetch_analytics', {
  timeRange: '7d',
  metrics: ['users', 'revenue']
});

// 4. Update model context asynchronously
await app.updateModelContext({
  selectedFilters: ['region:EU', 'status:active']
});

// Additional capabilities:
app.logDebug('User action', { filter: 'applied' });
app.openBrowserLink('https://docs.example.com');
app.sendFollowUpMessage('Applied filters: EU, Active');
```

**Comunicación estándar**: Todas las funcionalidades operan sobre `postMessage` (sin dependencia de framework).

#### Soporte de plataformas

| Plataforma | Soporte MCP Apps | Notas |
|------------|------------------|-------|
| **Claude Desktop** | ✅ Disponible ahora | claude.ai/directory (Pro/Max/Team/Enterprise) |
| **Claude Cowork** | 🔄 Próximamente | Integración con flujos de trabajo agénticos planeada |
| **VS Code** | ✅ Build Insiders | [Blog oficial](https://code.visualstudio.com/blogs/2026/01/26/mcp-apps-support) |
| **ChatGPT** | 🔄 En despliegue | Semana del 26 de enero de 2026 |
| **Goose** | ✅ Disponible ahora | CLI open-source con soporte de UI |
| **Claude Code CLI** | ❌ N/A | Terminal solo texto (sin renderizado de iframe) |

#### Relevancia para usuarios de Claude Code

**Uso directo**: Ninguno (CLI es solo texto, no puede renderizar iframes)

**Beneficios indirectos**:

1. **Comprensión del ecosistema**: MCP Apps representa el futuro de los flujos de trabajo agénticos
2. **Desarrollo de servidores MCP**: Si estás construyendo servidores MCP personalizados, Apps ahora es una opción de diseño
3. **Flujos de trabajo híbridos**:
   - Usa Claude Desktop para explorar datos con Apps (dashboards, visualizaciones)
   - Cambia a Claude Code CLI para implementación (scripting, automatización)
4. **Contexto para configuración**: Los servidores MCP pueden anunciar capacidades de UI en los metadatos

#### Implementaciones de ejemplo

**Servidores de ejemplo oficiales** (en el [repositorio `ext-apps`](https://github.com/modelcontextprotocol/ext-apps)):

- **threejs-server**: Visualización y manipulación 3D
- **map-server**: Exploración interactiva de datos geográficos
- **pdf-server**: Visualización de documentos con resaltado en línea
- **system-monitor-server**: Dashboards de métricas en tiempo real
- **sheet-music-server**: Renderizado de notación musical

**Adopción en producción** (Enero 2026):

| Herramienta | Proveedor | Capacidades |
|-------------|-----------|-------------|
| Asana | Asana | Líneas de tiempo de proyectos, tableros de tareas |
| Slack | Salesforce | Redacción de mensajes con vista previa de formato |
| Figma | Figma | Diagramas de flujo, gráficos Gantt en FigJam |
| Amplitude | Amplitude | Gráficos analíticos con filtrado interactivo |
| Box | Box | Búsqueda de archivos, vista previa de documentos |
| Canva | Canva | Diseño de presentaciones con personalización en tiempo real |
| Clay | Clay | Investigación de empresas, descubrimiento de contactos |
| Hex | Hex | Análisis de datos con consultas interactivas |
| monday.com | monday.com | Tableros de gestión de trabajo |

**Próximamente**: Salesforce (Agentforce 360)

#### Relación con trabajo previo

MCP Apps estandariza patrones iniciados por:
- **MCP-UI**: Extensión de UI temprana para MCP (proyecto comunitario)
- **OpenAI Apps SDK**: Esfuerzo paralelo para herramientas interactivas

Ambos frameworks continúan siendo soportados. MCP Apps proporciona una **especificación unificada** (SEP-1865) co-autorada por mantenedores de ambos ecosistemas más Anthropic y OpenAI.

**Ruta de migración**: Sencilla para implementaciones existentes de MCP-UI y Apps SDK.

#### Cuándo usar MCP Apps

**Árbol de decisión para desarrolladores de servidores MCP**:

```
Building a custom MCP server?
├─ Users need to SELECT from 50+ options? → MCP Apps (dropdown, multi-select UI)
├─ Users need to VISUALIZE data patterns? → MCP Apps (charts, maps, graphs)
├─ Users need MULTI-STEP workflows with conditional logic? → MCP Apps (wizard forms)
├─ Users need REAL-TIME updates? → MCP Apps (live dashboards)
└─ Simple data retrieval or actions only? → Traditional MCP tools (sufficient)
```

**Compromiso**: Complejidad de UI y esfuerzo de implementación vs. mejora en la experiencia del usuario.

#### Recursos

- **Especificación**: [SEP-1865 en GitHub](https://github.com/modelcontextprotocol/ext-apps)
- **SDK**: [`@modelcontextprotocol/ext-apps` (npm)](https://www.npmjs.com/package/@modelcontextprotocol/ext-apps)
- **Servidores de ejemplo**: [Repositorio modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps)
- **Blog (MCP)**: [Anuncio de MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)
- **Blog (Claude)**: [Herramientas interactivas en Claude](https://claude.com/blog/interactive-tools-in-claude)
- **VS Code**: [Anuncio de soporte MCP Apps](https://code.visualstudio.com/blogs/2026/01/26/mcp-apps-support)

---

### MCP Tool Search (Lazy Loading)

**Confianza**: 100% (Nivel 1 - Oficial)
**Fuente**: [anthropic.com/engineering/advanced-tool-use](https://www.anthropic.com/engineering/advanced-tool-use)

Desde la v2.1.7 (Enero 2026), Claude Code usa **lazy loading** para las definiciones de herramientas MCP en lugar de precargar todas las herramientas en el contexto. Esto es potenciado por la funcionalidad [Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use) de la API de Anthropic.

**El problema resuelto:**
- Las definiciones de herramientas MCP consumen contexto significativo (ej., GitHub MCP solo: ~46K tokens para 93 herramientas)
- El desarrollador Scott Spence documentó más de 66,000 tokens consumidos antes de escribir un solo prompt
- Esta "contaminación de contexto" limitaba la adopción práctica de MCP

**Cómo funciona Tool Search:**

```
┌─────────────────────────────────────────────────────────────┐
│                   MCP TOOL SEARCH FLOW                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  WITHOUT Tool Search (eager loading):                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │All 100+ tool definitions loaded upfront (~55K tokens)│   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  WITH Tool Search (lazy loading):                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Step 1: Only search tool loaded (~500 tokens)        │   │
│  │ Step 2: Claude determines needed capability          │   │
│  │ Step 3: Tool Search finds matching tools (regex/BM25)│   │
│  │ Step 4: Only matched tools loaded (~600 tokens each) │   │
│  │ Step 5: Tool invoked normally                        │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  Result: 55K tokens → ~8.7K tokens (85% reduction)          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Mejoras medidas** (benchmarks de Anthropic):

| Métrica | Antes | Después | Mejora |
|---------|-------|---------|--------|
| Overhead de tokens (configuración de 5 servidores) | ~55K | ~8.7K | **85% de reducción** |
| Precisión de selección de herramientas Opus 4 | 49% | 74% | +25 puntos |
| Precisión de selección de herramientas Opus 4.5 | 79.5% | 88.1% | +8.6 puntos |
| Pensamiento adaptativo Opus 4.6 | N/A | Auto-calibrado | Profundidad dinámica |

**Configuración** (v2.1.9+):

```bash
# Environment variable
ENABLE_TOOL_SEARCH=auto      # Default (10% context threshold)
ENABLE_TOOL_SEARCH=auto:5    # Aggressive (5% threshold)
ENABLE_TOOL_SEARCH=auto:20   # Conservative (20% threshold)
ENABLE_TOOL_SEARCH=true      # Always enabled
ENABLE_TOOL_SEARCH=false     # Disabled (eager loading)
```

| Umbral | Recomendado para |
|--------|-----------------|
| `auto:20` | Configuraciones ligeras (5-10 herramientas) |
| `auto:10` | Por defecto balanceado (20-50 herramientas) |
| `auto:5` | Usuarios avanzados (100+ herramientas) |

→ Como señaló Simon Willison: "La contaminación de contexto es la razón por la que rara vez usaba MCP. Ahora que está resuelto, no hay razón para no conectar docenas o incluso cientos de MCPs a Claude Code." — [X/Twitter, 14 de enero de 2026](https://twitter.com/simonw)

---

## 7. La herramienta Edit: Cómo funciona realmente

**Confianza**: 90% (Nivel 2 - Verificado a través del comportamiento)
**Fuentes**:
- Comportamiento observado
- [github.com/cline/cline/issues/2909](https://github.com/cline/cline/issues/2909) (implementación similar)

La herramienta Edit es más sofisticada de lo que parece.

### Algoritmo de Edit

```
┌─────────────────────────────────────────────────────────────┐
│                     EDIT TOOL FLOW                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input: old_string, new_string, file_path                   │
│                                                             │
│         ┌──────────────────────────────────────┐            │
│         │ Step 1: EXACT MATCH                  │            │
│         │ Search for literal old_string        │            │
│         └────────────────┬─────────────────────┘            │
│                          │                                  │
│              Found?  ────┴────  Not found?                  │
│                │                     │                      │
│                ▼                     ▼                      │
│         ┌──────────┐         ┌──────────────────┐           │
│         │ REPLACE  │         │ Step 2: FUZZY    │           │
│         │  (done)  │         │ MATCH            │           │
│         └──────────┘         └────────┬─────────┘           │
│                                       │                     │
│                           Found?  ────┴────  Not found?     │
│                             │                     │         │
│                             ▼                     ▼         │
│                      ┌──────────┐         ┌──────────────┐  │
│                      │ REPLACE  │         │    ERROR     │  │
│                      │ + WARN   │         │  (mismatch)  │  │
│                      └──────────┘         └──────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Detalles de la coincidencia difusa

Cuando la coincidencia exacta falla, la herramienta Edit intenta:

1. **Normalización de espacios en blanco**: Ignora espacios al final, normaliza la indentación
2. **Normalización de fin de línea**: Maneja diferencias entre CRLF y LF
3. **Expansión de contexto**: Usa líneas circundantes para localizar el lugar correcto

Si la coincidencia difusa también falla, la herramienta retorna un error pidiendo a Claude que verifique el old_string.

### Validación de Edit

Antes de aplicar cambios, la herramienta Edit:

| Verificación | Propósito |
|--------------|-----------|
| El archivo existe | Prevenir la creación de archivos vía Edit |
| old_string encontrado | Asegurar que estamos editando en el lugar correcto |
| Coincidencia única | old_string debe ser único (o usar `replace_all`) |
| El contenido nuevo difiere | Prevenir ediciones sin efecto |

### Cuando Edit falla

| Error | Causa | Respuesta de Claude |
|-------|-------|---------------------|
| "old_string not found" | El contenido cambió desde la última lectura | Re-lee el archivo, intenta de nuevo |
| "Multiple matches" | old_string no es único | Usa más líneas de contexto |
| "File not found" | Ruta incorrecta | Busca la ruta correcta |

---

## 8. Persistencia de sesión

**Confianza**: 100% (Nivel 1 - Oficial)
**Fuente**: [code.claude.com/docs](https://code.claude.com/docs/en/setup)

Las sesiones pueden reanudarse entre sesiones de terminal.

### Mecanismos de reanudación

| Comando | Comportamiento |
|---------|----------------|
| `claude --continue` / `claude -c` | Reanudar la sesión más reciente |
| `claude --resume <id>` / `claude -r <id>` | Reanudar una sesión específica por ID |

### Qué se persiste

| Persistido | No persistido |
|------------|---------------|
| Historial de conversación | Estado activo de herramientas |
| Resultados de llamadas a herramientas | Operaciones pendientes |
| ID de sesión | Bloqueos de archivos |
| Contexto del directorio de trabajo | Variables de entorno |

### Formato de almacenamiento

**Confianza**: 50% (Nivel 3 - Inferido)

Las sesiones parecen almacenarse como archivos JSON/JSONL en `~/.claude/` pero:

- El formato no está documentado públicamente
- No está pensado como una API estable
- Puede cambiar entre versiones

**No dependas del formato de archivos de sesión** para herramientas externas.

---

## 9. Filosofía: Menos andamiaje, más modelo

**Confianza**: 100% (Nivel 1 - Oficial)
**Fuente**: Daniela Amodei (Cofundadora y Presidenta de Anthropic) - Declaraciones públicas

La filosofía central detrás de Claude Code:

> "Haz más con menos. Decisiones arquitectónicas inteligentes, mejor eficiencia de entrenamiento y resolución enfocada de problemas pueden competir con la escala bruta."

### Qué significa esto en la práctica

| Enfoque tradicional | Enfoque de Claude Code |
|---------------------|------------------------|
| Clasificador de intención → Router → Especialista | Un solo modelo decide todo |
| RAG con embeddings | Grep + Glob (búsqueda regex) |
| Orquestación de tareas DAG | Bucle while simple |
| Planificadores específicos por herramienta | Selección de herramientas guiada por el modelo |
| Máquinas de estado complejas | Conversación como estado |
| Frameworks de prompt engineering | Confiar en el modelo |

### Por qué funciona

1. **Capacidad del modelo**: Claude 4+ es lo suficientemente capaz para manejar decisiones de enrutamiento
2. **Latencia reducida**: Menos componentes = respuesta más rápida
3. **Depuración más simple**: Cuando algo falla, hay un solo lugar donde buscar
4. **Mejor generalización**: Sin reglas codificadas manualmente que se rompan en casos extremos

### Los compromisos

| Ventaja | Desventaja |
|---------|------------|
| Simplicidad | Menos control granular |
| Flexibilidad | Más difícil imponer comportamientos estrictos |
| Menos bugs | Los errores del modelo afectan todo |
| Iteración rápida | Requiere buena calidad del modelo |

### Validación de la comunidad

El enfoque de "capacidades nativas primero" es cada vez más validado por profesionales externos. Equipos de ingeniería embebida (incluyendo antiguos usuarios avanzados de Cursor) convergen en el estándar de Agent Skills sobre frameworks de orquestación externos, demostrando la viabilidad de confiar en el razonamiento nativo de Claude sobre agregar capas de andamiaje.

**Ejemplo**: [Gur Sannikov](https://www.linkedin.com/posts/gursannikov_claudecode-embeddedengineering-aiagents-activity-7423851983331328001-DrFb) (ingeniería embebida) adoptó flujos de trabajo basados en ADR usando solo capacidades nativas de Claude Code (hooks, skills, Task Tool) sin frameworks externos — validando la filosofía arquitectónica documentada en esta guía.

Esta convergencia sugiere que el enfoque de "menos andamiaje, más modelo" escala más allá de las expectativas iniciales, incluso para dominios de ingeniería complejos como el desarrollo de sistemas embebidos.

---

## 10. Claude Code vs Alternativas

**Confianza**: 70% (Nivel 3 - Basado en información pública)
**Fuentes**: Diversas comparaciones 2024-2025, documentación oficial

| Dimensión | Claude Code | GitHub Copilot Workspace | Cursor | Amazon Q Developer |
|-----------|-------------|-------------------------|--------|-------------------|
| **Arquitectura** | Bucle while(tool) | Planificación en la nube | Event-driven + nube | Agentes integrados con AWS |
| **Ejecución** | Terminal local | Sandbox en la nube | Local + nube | Híbrido nube/local |
| **Modelo** | Claude (único) | Variantes GPT-4 | Múltiples (adaptativo) | Amazon Titan + otros |
| **Contexto** | ~200K tokens | Limitado | Limitado | Varía |
| **Transparencia** | Alta (razonamiento visible) | Media | Media | Baja |
| **Personalización** | CLAUDE.md + hooks | Limitada | Plugins | Integración AWS |
| **Soporte MCP** | Nativo | No | Algunos servidores | No |
| **Precios** | Niveles Pro/Max | Suscripción GitHub | Por puesto | Integrado con AWS |

### Cuándo elegir Claude Code

| Escenario | Claude Code | Alternativa |
|-----------|-------------|-------------|
| Exploración profunda del codebase | Excelente | Bueno |
| Flujo de trabajo nativo de terminal | Excelente | Limitado |
| Automatización personalizada (hooks) | Excelente | Limitado |
| Estandarización de equipo | Bueno (CLAUDE.md) | Varía |
| Integración con IDE | Limitado (extensión VS Code) | Cursor/Copilot mejor |
| Cumplimiento empresarial | Vía Anthropic enterprise | Varía |

---

## 11. Fuentes y referencias

### Nivel 1 - Oficial de Anthropic

| Fuente | URL | Temas |
|--------|-----|-------|
| Blog de ingeniería | anthropic.com/engineering/claude-code-best-practices | Bucle principal, filosofía |
| Documentación de configuración | code.claude.com/docs/en/setup | Herramientas, comandos |
| Ventanas de contexto | platform.claude.com/docs/en/build-with-claude/context-windows | Límites de tokens |
| Referencia de hooks | code.claude.com/docs/en/hooks | Sistema de hooks |
| Guía de hooks | code.claude.com/docs/en/hooks-guide | Ejemplos de hooks |
| Documentación MCP | code.claude.com/docs/en/mcp | Integración MCP |
| Sandboxing | code.claude.com/docs/en/sandboxing | Modelo de seguridad |
| llms.txt (índice) | code.claude.com/docs/llms.txt | Índice de documentación optimizado para LLM, ~65 páginas |
| llms-full.txt | code.claude.com/docs/llms-full.txt | Documentación completa (~98 KB de texto) |

### Nivel 2 - Análisis verificado

| Fuente | URL | Temas |
|--------|-----|-------|
| Análisis de PromptLayer | blog.promptlayer.com/claude-code-behind-the-scenes-of-the-master-agent-loop/ | Arquitectura interna |
| Curso de Steve Kinney | stevekinney.com/courses/ai-development/claude-code-* | Permisos, sesiones |

### Nivel 3 - Recursos de la comunidad

| Fuente | Temas |
|--------|-------|
| GitHub Issues (anthropics/claude-code) | Casos extremos, bugs, discusiones de funcionalidades |
| Reddit r/ClaudeAI | Experiencias de usuarios, soluciones alternativas |
| Tutoriales de YouTube | Recorridos visuales |

---

## 12. Apéndice: Lo que no sabemos

Transparencia sobre las brechas en nuestro entendimiento:

### Desconocido o no confirmado

| Tema | Lo que no sabemos | Confianza en el entendimiento actual |
|------|-------------------|--------------------------------------|
| **Umbral exacto de compactación** | ¿Es 75%? ¿85%? ¿92%? ¿Varía según el modelo? | 40% |
| **Contenido del system prompt** | Texto completo no público, varía por versión del modelo | 30% |
| **Método de conteo de tokens** | Tokenizador exacto, overhead de esquemas de herramientas | 50% |
| **Fallback del modelo** | ¿Claude Code tiene fallback si un modelo falla? | 20% |
| **Caché interna** | ¿Hay caché de resultados entre sesiones? | 20% |
| **Lógica de rate limiting** | Cómo se aplican los límites de tasa por herramienta | 40% |

### Explícitamente no documentado

Estos son intencionalmente no documentados por Anthropic:

- Formato de archivos de sesión (detalle de implementación interna)
- Variaciones del system prompt entre modelos
- Nombres/arquitectura de componentes internos
- Desglose de uso de tokens por componente
- Orden exacto de evaluación de permisos

### Cómo mantenerte actualizado

1. **Changelog oficial**: Revisa anthropic.com/changelog
2. **Releases de GitHub**: github.com/anthropics/claude-code/releases
3. **Discord de la comunidad**: Varios servidores enfocados en Claude
4. **Esta guía**: Actualizada periódicamente basándose en información verificada

---

## Contribuir

¿Encontraste un error? ¿Tienes nueva información verificada? Las contribuciones son bienvenidas:

1. **Para hechos oficiales**: Cita la fuente de Anthropic
2. **Para observaciones**: Describe cómo verificaste el comportamiento
3. **Para correcciones**: Explica qué está mal y por qué

---

**Última actualización**: Febrero 2026
**Versión de Claude Code**: v2.1.34
**Versión del documento**: 1.1.0
