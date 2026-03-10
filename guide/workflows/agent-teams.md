---
title: "Flujo de Trabajo de Agent Teams"
description: "Coordinación paralela multi-agente para tareas complejas con líder de equipo autónomo"
tags: [workflow, agents, architecture]
---

# Flujo de Trabajo de Agent Teams

> **Coordinación paralela multi-agente para tareas complejas**
> **Estado**: Experimental (v2.1.32+) | **Modelo**: Opus 4.6+ requerido | **Flag**: `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`

**Qué es**: Múltiples instancias de Claude trabajan en paralelo sobre un codebase compartido, coordinándose autónomamente sin intervención humana activa. Una sesión actúa como líder de equipo para descomponer tareas y sintetizar hallazgos de los compañeros.

**Cuándo se introdujo**: v2.1.32 (2026-02-05) como research preview
**Tiempo de lectura**: ~30 min
**Prerrequisitos**: Modelo Opus 4.6, comprensión de [Sub-Agents](../ultimate-guide.md#sub-agents), familiaridad con [Task Tool](../ultimate-guide.md#task-tool)

**Quieres empezar rápido?** Ve la **[Guía de Inicio Rápido de Agent Teams](./agent-teams-quick-start.md)** (8-10 min, patrones para copiar y pegar en tus proyectos)

---

## Tabla de Contenidos

1. [Resumen](#1-resumen)
2. [Arquitectura en Profundidad](#2-arquitectura-en-profundidad)
3. [Configuración](#3-configuración)
4. [Casos de Uso en Producción](#4-casos-de-uso-en-producción)
5. [Análisis de Impacto en el Flujo de Trabajo](#5-análisis-de-impacto-en-el-flujo-de-trabajo)
6. [Limitaciones y Trampas](#6-limitaciones-y-trampas)
7. [Marco de Decisión](#7-marco-de-decisión)
8. [Mejores Prácticas](#8-mejores-prácticas)
9. [Solución de Problemas](#9-solución-de-problemas)
10. [Fuentes](#10-fuentes)

---

## 1. Resumen

### ¿Qué Son los Agent Teams?

Los agent teams permiten que **múltiples instancias de Claude trabajen en paralelo** en diferentes subtareas mientras se coordinan a través de un sistema basado en git. A diferencia de los flujos de trabajo manuales de múltiples instancias donde tú orquestas sesiones separadas de Claude, los agent teams proporcionan coordinación integrada donde los agentes reclaman tareas, fusionan cambios continuamente y resuelven conflictos automáticamente.

**Características clave**:
- **Coordinación autónoma** — El líder de equipo delega, los compañeros se comunican via mailbox
- **Mensajería peer-to-peer** — Comunicación directa entre agentes (no solo jerárquica)
- **Bloqueo basado en Git** — Los agentes reclaman tareas escribiendo en un directorio compartido
- **Merge continuo** — Los cambios se hacen pull/push sin intervención manual
- **Contexto independiente** — Cada agente tiene su propia ventana de contexto de 1M tokens (aislada)
- **Experimental** — Research preview, estabilidad no garantizada
- **Intensivo en tokens** — Múltiples llamadas simultáneas al modelo = alto costo

### Cuándo Se Introdujo

**Versión**: v2.1.32 (2026-02-05)
**Modelo**: Opus 4.6 mínimo
**Estado**: Research preview (se requiere feature flag experimental)

**Anuncio oficial**:
> "We've introduced agent teams in Claude Code as a research preview. You can now spin up multiple agents that work in parallel as a team and coordinate autonomously on shared codebases."
> — [Anthropic, Introducing Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6)

> **Actualización de Documentación (2026-02-09)**: Sección de arquitectura corregida basada en [la investigación de Addy Osmani](https://addyosmani.com/blog/claude-code-agent-teams/). Clarificación clave: Los agentes se comunican via **mensajería peer-to-peer** a través de un sistema de mailbox, no solo mediante síntesis del líder de equipo. Las ventanas de contexto permanecen aisladas (1M tokens por agente), pero la mensajería explícita permite coordinación directa entre compañeros.

### Agent Teams vs Otros Patrones

| Patrón | Coordinación | Configuración | Ideal Para |
|--------|-------------|---------------|-----------|
| **Agent Teams** | Automática (integrada) | Flag experimental | Tareas complejas de lectura intensiva que requieren coordinación |
| **Multi-Instance** | Manual (orquestación humana) | Múltiples terminales | Tareas paralelas independientes, sin coordinación necesaria |
| **Dual-Instance** | Manual (supervisión humana) | 2 terminales | Aseguramiento de calidad, separación plan-ejecución |
| **Task Tool** | Automática (sub-agents) | Feature nativa | Delegación de tareas con un solo agente, trabajo secuencial |

**Distinción clave**:
- **Multi-Instance** = Tú gestionas la coordinación (proyectos separados, sin estado compartido)
- **Agent Teams** = Claude gestiona la coordinación (codebase compartido, comunicación basada en git)

---

## Datos de Adopción en la Industria (Anthropic 2026)

> **Fuente**: [2026 Agentic Coding Trends Report](https://resources.anthropic.com/hubfs/2026%20Agentic%20Coding%20Trends%20Report.pdf)

### Línea de Tiempo de Adopción Empresarial

Los agent teams representan la evolución del patrón de "agente único" a "equipos coordinados" documentado por Anthropic en más de 5000 organizaciones:

| Fase de Adopción | Línea de Tiempo | Características | Tasa de Éxito |
|-----------------|----------------|-----------------|---------------|
| **Piloto** | Mes 1-2 | 1-2 equipos, flag experimental | 60-70% |
| **Expansión** | Mes 3-4 | 3-5 equipos, refinamiento de procesos | 75-85% |
| **Producción** | Mes 5-6 | Todo el equipo, CI/CD integrado | 85-90% |

**Factores críticos de éxito**:
- Arquitectura modular (permite trabajo paralelo sin conflictos)
- Pruebas integrales (los agentes verifican cambios autónomamente)
- Descomposición clara de tareas (límites de subtareas bien definidos)
- **Bloqueante**: Codebase monolítico, cobertura de pruebas débil

### Rendimiento en el Mundo Real

**Fountain** (plataforma de fuerza laboral):
- **50% más rápido en screening** via orquestación jerárquica multi-agente
- **40% más rápido en onboarding** para nuevos centros de cumplimiento
- **2x conversiones de candidatos** mediante flujos de trabajo automatizados
- **Compresión de plazos**: Personal para nuevo centro de 1+ semana → 72 horas

**Anthropic Interno** (del equipo de investigación):
- **67% más PRs mergeados** por ingeniero por día
- **0-20% tareas "completamente delegadas"** (la colaboración sigue siendo central)
- **27% trabajo nuevo** (tareas que no se harían sin IA)

### Anti-Patrones Observados

| Anti-Patrón | Síntoma | Solución |
|-------------|---------|----------|
| **Demasiados agentes** | >5 agentes = overhead de coordinación > productividad | Empezar con 2-3, escalar progresivamente |
| **Sobre-delegación** | El costo de cambio de contexto supera las ganancias | Supervisión humana activa en decisiones críticas |
| **Automatización prematura** | Automatizar flujos de trabajo no dominados manualmente | Manual → Semi-auto → Full-auto (progresivo) |

### Cuándo los Equipos Grandes SÍ Están Justificados

La regla de ">5 agentes" anterior es un buen valor por defecto, pero falla en escenarios específicos donde las matemáticas favorecen equipos más grandes. La verdadera pregunta no es "¿cuántos agentes?" sino "¿es el overhead de coordinación menor que el desbordamiento de contexto?"

**La ventana de contexto como factor decisivo**: Un solo agente de Claude Code en un codebase de 50K+ líneas llena el 80-90% de su ventana de contexto solo cargando los archivos relevantes (fuente: atcyrus.com). En ese punto, el agente casi no tiene espacio para razonar. Dividir entre múltiples agentes mantiene cada uno al ~40% de uso de contexto, lo que deja margen para la resolución real de problemas.

| Escenario | Agente Único | Equipo de 3 Agentes | Equipo de 5 Agentes |
|-----------|-------------|---------------------|---------------------|
| Codebase de 10K líneas | ~30% contexto, cómodo | Excesivo | Excesivo |
| Codebase de 50K líneas | 80-90% contexto, razonamiento degradado | División ideal | Justificado si módulos verdaderamente paralelos |
| Codebase de 100K+ líneas | Desbordamiento de contexto, agente omite archivos | Puede seguir desbordándose por agente | Justificado, considerar incluso más |

**Cuándo más agentes tienen sentido**:
- Módulos independientes con cero estado compartido (sin overhead de coordinación que pagar)
- Refactorización paralela en árboles de archivos aislados (frontend vs backend vs infra)
- Análisis de lectura intensiva donde cada agente cubre un subsistema diferente
- El codebase físicamente no cabe en el contexto de un agente con espacio de sobra

**Cuándo más agentes perjudican**: Si los agentes constantemente necesitan leer la salida de otros o modificar archivos compartidos, agregar agentes agrega conflictos de merge y mensajes de coordinación que consumen precisamente el contexto que intentabas ahorrar.

> **Nota sobre selección de modelo por rol**: A marzo de 2026, todos los agentes de un equipo ejecutan el mismo modelo (Opus 4.6, requerido para Agent Teams). La comunidad ha solicitado selección de modelo basada en rol donde el líder de equipo ejecute Opus para planificación, los agentes de implementación ejecuten Sonnet por velocidad, y los agentes de pruebas ejecuten Haiku por costo-eficiencia. Esto aún no está soportado. La solución actual es crear procesos separados de Claude Code con flags `--model` explícitos, pero pierdes la coordinación integrada y la lista de tareas compartida. Registra esto como solicitud de feature de la comunidad.

Para contexto más amplio de la industria: Gartner predice que el 40% de las aplicaciones empresariales incorporarán agentes específicos de tareas para finales de 2026. Los patrones de coordinación de equipos que se están estableciendo ahora en Claude Code y herramientas similares probablemente se convertirán en práctica estándar.

### Análisis Costo-Beneficio

**Agent Teams** vs **Multi-Instance Manual**:

| Aspecto | Agent Teams | Multi-Instance (Manual) |
|---------|-------------|------------------------|
| **Tiempo de configuración** | 30-60 min (flag + git config) | 5-10 min (nuevos terminales) |
| **Coordinación** | Automática (basada en git) | Manual (orquestación humana) |
| **Costo de tokens** | Alto (mensajería continua) | Medio (sesiones aisladas) |
| **Ideal para** | Tareas complejas de lectura intensiva | Features paralelas independientes |
| **Línea de tiempo de adopción** | 3-6 meses a producción | 1-2 meses a competencia |

**Cuándo Agent Teams gana**: Refactorización compleja, análisis a gran escala, cambios coordinados multi-archivo
**Cuándo Multi-Instance gana**: Features independientes, exploración de prototipos, paralelización simple

---

## 2. Arquitectura en Profundidad

### Arquitectura Líder-Compañero

```
┌─────────────────────────────────────────────────┐
│         Team Lead (Main Session)                │
│  - Breaks tasks into subtasks                   │
│  - Spawns teammate sessions                     │
│  - Synthesizes findings from all agents         │
│  - Coordinates via shared task list + mailbox   │
└─────────────────┬───────────────────────────────┘
                  │
        ┌─────────┴─────────┐
        │                   │
┌───────▼────────┐  ┌───────▼────────┐
│  Teammate 1    │◄─┼────────────────►│  Teammate 2    │
│                │  │ Peer-to-peer    │                │
│ - Own context  │  │ messaging via   │ - Own context  │
│   (1M tokens)  │  │ mailbox system  │   (1M tokens)  │
│ - Claims tasks │  │                 │ - Claims tasks │
│ - Messages     │  │                 │ - Messages     │
│   team/peers   │  │                 │   team/peers   │
└────────────────┘  └─────────────────┘────────────────┘
```

### Coordinación Basada en Git

**Cómo funciona**:

1. **Reclamo de tareas**: Los agentes escriben archivos de bloqueo en un directorio compartido (`.claude/tasks/`)
2. **Ejecución del trabajo**: Cada agente trabaja independientemente en su contexto
3. **Merge continuo**: Los agentes hacen pull/push de cambios al repositorio git compartido
4. **Resolución de conflictos**: Merge automático (con limitaciones, ver [§6](#6-limitaciones-y-trampas))
5. **Síntesis de resultados**: El líder de equipo recopila hallazgos y presenta una respuesta unificada

**Ejemplo de estructura de archivos de bloqueo**:
```
.claude/tasks/
├── task-1.lock        # Agent A claimed
├── task-2.lock        # Agent B claimed
└── task-3.pending     # Not yet claimed
```

### Arquitectura de Comunicación

**Distinción clave con sub-agents**: Los agent teams implementan **verdadera mensajería peer-to-peer** via un sistema de mailbox, no solo reportes jerárquicos.

**Componentes de la arquitectura** (Fuente: [Addy Osmani](https://addyosmani.com/blog/claude-code-agent-teams/), Feb 2026):

1. **Líder de equipo**: Crea el equipo, crea sesiones de compañeros, coordina el trabajo
2. **Compañeros**: Instancias independientes de Claude Code con contexto propio (1M tokens cada uno)
3. **Lista de tareas**: Ítems de trabajo compartidos con seguimiento de dependencias y desbloqueo automático
4. **Mailbox**: Sistema de mensajería basado en inbox que permite comunicación directa entre agentes

**Patrones de comunicación**:
- **Líder → Compañero**: Mensajes directos o broadcasts a todos
- **Compañero → Líder**: Actualizaciones de progreso, preguntas, hallazgos
- **Compañero ↔ Compañero**: Mensajería directa peer-to-peer (cuestionar enfoques, debatir soluciones)
- **Síntesis final**: El líder de equipo agrega todos los hallazgos para el usuario

**Ejemplo de flujo de mensajería**:
```
Team Lead: "Review this PR for security issues"
├─ Teammate 1 (Security): Analyzes → Messages Teammate 2: "Found auth issue in line 45"
├─ Teammate 2 (Code Quality): Reviews → Messages back: "Confirmed, also see OWASP violation"
└─ Team Lead: Synthesizes findings → Presents unified response to user
```

**Lo que esto permite**:
- Los agentes cuestionan activamente los enfoques de otros
- Debaten soluciones sin intervención humana
- Se coordinan independientemente (auto-organización)
- Comparten descubrimientos durante el flujo de trabajo (via mensajes, no contexto)

**Limitación**: El aislamiento de contexto se mantiene — los agentes no comparten su ventana de contexto completa, solo mensajes explícitos.

### Navegación Entre Agentes

**Navegación integrada**:
- **Shift+Down**: Recorrer compañeros en modo in-process
- **tmux/iTerm2**: Modo de panel dividido con `teammateMode: "tmux"` (requiere tmux o iTerm2 con CLI `it2`)
- **Toma directa**: Puedes tomar control del trabajo de cualquier agente cuando sea necesario

**Ejemplo**:
```bash
# Terminal 1: Team lead (with env var set)
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
claude

# Claude spawns teammates automatically
# You can navigate with Shift+Down to cycle through teammates (in-process mode)
```

### Gestión de Contexto

**Contexto por agente**:
- Cada agente tiene **ventana de contexto de 1M tokens** (Opus 4.6)
- ~30,000 líneas de código por sesión
- **Aislamiento de contexto**: Los agentes no comparten su ventana de contexto completa
- **Comunicación**: Via sistema de mailbox (peer-to-peer + síntesis del líder de equipo)

**Capacidad total de contexto** (ejemplo con 3 agentes):
- Líder de equipo: 1M tokens
- Compañero 1: 1M tokens
- Compañero 2: 1M tokens
- **Total**: 3M tokens en el equipo (contexto aislado, pero comunicándose via mensajes)

**Distinción importante**:
- **Contexto NO compartido**: El contexto completo de 1M tokens del Agente 1 es invisible para el Agente 2
- **Mensajes SÍ compartidos**: Los agentes envían mensajes explícitos via mailbox (hallazgos, preguntas, debates)

---

## 3. Configuración

### Prerrequisitos

**Requerido**:
- Claude Code v2.1.32 o posterior
- Modelo Opus 4.6 (`/model opus`)
- Repositorio Git (para coordinación)

**Recomendado**:
- Comprensión de [Sub-Agents](../ultimate-guide.md#sub-agents)
- Familiaridad con flujos de trabajo de git
- Conciencia de presupuesto (feature intensiva en tokens)

### Método 1: Variable de Entorno

**Enfoque más simple** — Configura la variable de entorno antes de iniciar Claude Code:

```bash
# Enable agent teams for this session
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1

# Start Claude Code
claude
```

**Configuración persistente** (bash/zsh):
```bash
# Add to ~/.bashrc or ~/.zshrc
echo 'export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1' >> ~/.bashrc
source ~/.bashrc
```

### Método 2: Archivo de Configuración

**Configuración persistente** — Edita `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

**Ventajas**:
- Persistente entre sesiones
- No necesitas recordar la variable de entorno
- Se puede versionar en dotfiles

**Después de editar**, reinicia Claude Code para que los cambios tomen efecto.

### Verificación

**Verificar si está habilitado**:

```bash
# In Claude Code session
> Are agent teams enabled?
```

Claude debería confirmar:
> "Yes, agent teams are enabled (experimental feature). I can spawn multiple agents to work in parallel when appropriate."

**Verificación alternativa** (verificar variable de entorno):
```bash
echo $CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS
# Should output: 1
```

### Configuración Multi-Terminal

**Patrón** (de reportes de practicantes):

```bash
# Terminal 1: Research + bugfix
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
claude

# Terminal 2: Business ops
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
claude

# Terminal 3: Infrastructure
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
claude
```

**Beneficios**:
- Aislamiento de contextos (investigación vs ejecución vs configuración)
- Progreso paralelo en flujos de trabajo independientes
- Reducción de la carga cognitiva por cambio de contexto

**Nota**: Esto es diferente del spawning automático de compañeros — aquí estás creando manualmente múltiples sesiones de líder de equipo. Cada una puede crear sus propios compañeros.

---

## 4. Casos de Uso en Producción

### Resumen de Casos Validados

| Caso de Uso | Fuente | Métricas | Ideal Para |
|-------------|--------|----------|-----------|
| **Revisión de código multi-capa** | Fountain (Reporte de Anthropic) | 50% más rápido en screening | Revisión simultánea de Seguridad + API + Frontend |
| **Ciclo de vida completo de desarrollo** | CRED (Reporte de Anthropic) | 2x velocidad de ejecución | 15M usuarios, cumplimiento de servicios financieros |
| **Compilador C autónomo** | Investigación de Anthropic | Proyecto completado | Proyectos complejos multi-fase |
| **App de búsqueda de empleo** | Paul Rayner (LinkedIn) | "Bastante impresionante" | Investigación de diseño + corrección de bugs |
| **Automatización de operaciones de negocio** | Paul Rayner (LinkedIn) | N/A | Sistema operativo + planificación de conferencias |

### 4.1 Revisión de Código Multi-Capa (Fountain)

**Organización**: Fountain (plataforma de gestión de fuerza laboral)
**Desafío**: Revisión integral del codebase a través de múltiples preocupaciones (seguridad, diseño de API, frontend)
**Solución**: Desplegó orquestación jerárquica multi-agente con sub-agentes enfocados por alcance

**Alcances de agentes** (enfoque de Fountain):
- **Alcance 1 (Seguridad)**: Escanear vulnerabilidades, problemas de auth, exposición de datos
- **Alcance 2 (API)**: Revisar diseño de endpoints, validación de request/response, manejo de errores
- **Alcance 3 (Frontend)**: Verificar patrones de UI, accesibilidad, rendimiento

**Resultados**:
- **50% más rápido** en screening de candidatos
- **40% más rápido** en onboarding
- **2x conversiones de candidatos**

**Por qué funcionó**:
- **Tarea de lectura intensiva**: Code review = principalmente lectura/análisis (sin conflictos de escritura)
- **Separación clara de dominios**: Seguridad, API, Frontend tienen mínima superposición
- **Análisis independiente**: Cada agente puede trabajar sin esperar a los otros

**Prompt de ejemplo** (líder de equipo):
```
Review this PR comprehensively with scope-focused analysis:
- Security Scope: Check for vulnerabilities and auth issues (context: auth code, input validation)
- API Design Scope: Review endpoint design and error handling (context: API routes, controllers)
- Frontend Scope: Check UI patterns and accessibility (context: components, styles)

PR: https://github.com/company/repo/pull/123
```

**Fuente**: [2026 Agentic Coding Trends Report](https://resources.anthropic.com/hubfs/2026%20Agentic%20Coding%20Trends%20Report.pdf), Anthropic, Ene 2026

### 4.2 Ciclo de Vida Completo de Desarrollo (CRED)

**Organización**: CRED (15M+ usuarios, servicios financieros, India)
**Desafío**: Acelerar la entrega manteniendo estándares de calidad esenciales para servicios financieros
**Solución**: Implementó Claude Code a lo largo de todo el ciclo de vida de desarrollo con agent teams para tareas complejas

**Resultados**:
- **2x velocidad de ejecución** a lo largo del ciclo de vida de desarrollo
- Cumplimiento mantenido (estándares de servicios financieros)
- Aseguramiento de calidad preservado

**Por qué funcionó**:
- **Codebase grande**: 15M usuarios = sistema complejo que requiere análisis paralelo
- **Calidad crítica**: Servicios financieros = necesidad de múltiples capas de validación
- **Plazos ajustados**: El requisito de velocidad justificó el costo en tokens

**Patrón del flujo de trabajo**:
1. **Fase de planificación**: El líder de equipo descompone la feature
2. **Implementación**: Compañero 1 = backend, Compañero 2 = frontend, Compañero 3 = pruebas
3. **Aseguramiento de calidad**: El líder de equipo sintetiza + ejecuta validación
4. **Verificación de cumplimiento**: Revisión final contra estándares financieros

**Fuente**: [2026 Agentic Coding Trends Report](https://resources.anthropic.com/hubfs/2026%20Agentic%20Coding%20Trends%20Report.pdf), Anthropic, Ene 2026

### 4.3 Compilador C Autónomo (Investigación de Anthropic)

**Proyecto**: Construir un compilador C completo de forma autónoma
**Desafío**: Proyecto multi-fase (lexer, parser, AST, generación de código, optimización) que requiere coordinación
**Solución**: Agent teams con descomposición de tareas y seguimiento de progreso

**Fases completadas**:
1. **Lexer**: Lógica de tokenización
2. **Parser**: Construcción del árbol sintáctico
3. **AST**: Implementación del árbol sintáctico abstracto
4. **Generación de código**: Salida en assembly
5. **Optimización**: Mejoras de rendimiento
6. **Pruebas**: Suite de pruebas del compilador

**Resultados**:
- **Proyecto completado** sin intervención humana
- Todas las fases coordinadas exitosamente
- Pruebas pasando al completar

**Por qué funcionó**:
- **Fases claras**: Cada fase del compilador está bien definida (lexer → parser → codegen)
- **Dependencias mínimas**: Las fases tienen interfaces claras (tokens → AST → assembly)
- **Hitos testeables**: Cada fase verificable independientemente

**Perspectiva de la arquitectura**:
> "Individual agents break the project into small pieces, track progress, and determine next steps until completion."
> — [Building a C compiler with agent teams](https://www.anthropic.com/engineering/building-c-compiler), Anthropic Engineering, Feb 2026

**Aprendizajes clave**:
- **Tests pasando ≠ corrección**: La supervisión humana sigue siendo importante para aseguramiento de calidad
- **Verificación requerida**: El éxito automatizado no garantiza código libre de errores
- **Viabilidad demostrada**: Proyectos complejos multi-fase son alcanzables con agent teams

**Fuente**: [Building a C compiler with agent teams](https://www.anthropic.com/engineering/building-c-compiler), Anthropic Engineering, Feb 2026

### 4.4 Desarrollo de App de Búsqueda de Empleo (Paul Rayner)

**Practicante**: Paul Rayner (CEO Virtual Genius, autor de EventStorming Handbook, fundador de Explore DDD)
**Configuración**: 3 sesiones concurrentes de agent teams en terminales separados
**Fecha**: Feb 2026 (día de lanzamiento de v2.1.32)

**Flujo de trabajo 1 - App de Búsqueda de Empleo**:
- **Contexto**: Desarrollo de aplicación personalizada de búsqueda de empleo
- **Tareas**:
  - Investigación de opciones de diseño (explorar patrones de UI/UX)
  - Corrección de bugs en el codebase existente
- **Patrón**: Investigación + ejecución en el mismo flujo de trabajo

**Flujo de trabajo 2 - Operaciones de Negocio**:
- **Contexto**: Desarrollo de sistema operativo + planificación de conferencias
- **Tareas**:
  - Automatización del sistema operativo de negocio
  - Recursos de planificación de conferencias (Explore DDD)
- **Patrón**: Herramientas de negocio multi-dominio

**Flujo de trabajo 3 - Infraestructura + Framework**:
- **Contexto**: Infraestructura de pruebas + integración de framework
- **Tareas**:
  - Configuración de instancias de Playwright MCP
  - Gestión del framework Beads (Steve Yegge)
- **Patrón**: Coordinación de infraestructura + framework

**Resultados**:
- "Bastante impresionante" (subjetivo, sin métricas)
- Mejor que flujos de trabajo previos multi-terminal sin coordinación
- 3 contextos independientes ejecutándose simultáneamente

**Por qué es notable**:
- **Validación en el mundo real**: Uso en producción por practicante experimentado
- **Multi-contexto**: 3 dominios diferentes (producto, negocio, infra) simultáneamente
- **Adopción temprana**: Publicado el mismo día del lanzamiento de v2.1.32 (señal de early adopter)

**Pregunta abierta planteada**:
> "I'm not sure about Claude's guidance on when to use beads versus agent team sessions. Any thoughts?"
> — Paul Rayner, LinkedIn, Feb 2026

**Fuente**: [Paul Rayner LinkedIn](https://www.linkedin.com/posts/thepaulrayner_this-is-wild-i-just-upgraded-claude-code-activity-7425635159678414850-MNyv), Feb 2026

### 4.5 Prueba de Hipótesis en Paralelo (Patrón)

**Escenario**: Depuración de un problema complejo en producción con múltiples causas raíz potenciales

**Configuración**:
```
Team lead prompt:
"Production API is slow. Test these hypotheses in parallel:
- Hypothesis 1 (DB): Query performance issue
- Hypothesis 2 (Network): Latency spikes
- Hypothesis 3 (Cache): Invalidation problem
Each agent: profile, reproduce, report findings"
```

**Asignación de agentes**:
- **Agente 1**: Profiling de base de datos (log de consultas lentas, explain plans)
- **Agente 2**: Análisis de red (métricas de latencia, trace routes)
- **Agente 3**: Comportamiento de caché (tasas de hit, patrones de invalidación)

**Beneficios**:
- **Investigación paralela**: 3 hipótesis probadas simultáneamente (vs secuencial)
- **Ahorro de tiempo**: 1/3 del tiempo de depuración secuencial
- **Integral**: Ninguna hipótesis ignorada por restricciones de tiempo

**Cuándo usar**:
- Múltiples explicaciones plausibles para el comportamiento observado
- Cada hipótesis testeable independientemente
- Depuración urgente (problemas en producción)

### 4.6 Refactorización a Gran Escala (Patrón)

**Escenario**: Refactorizar sistema de autenticación en 47 archivos (frontend + backend + pruebas)

**Configuración**:
```
Team lead prompt:
"Refactor auth system from JWT to OAuth2:
- Agent 1: Backend endpoints (/api/auth/*)
- Agent 2: Frontend components (src/components/auth/*)
- Agent 3: Integration tests (tests/auth/)
Coordinate changes via shared interfaces"
```

**Asignación de agentes**:
- **Agente 1**: Implementación backend (15 archivos)
- **Agente 2**: Actualización de UI frontend (20 archivos)
- **Agente 3**: Actualización de suite de pruebas (12 archivos)

**Beneficios**:
- **Preservación de contexto**: Los 47 archivos en una sesión coordinada (vs perder contexto después de ~15)
- **Consistencia de interfaces**: Contratos compartidos forzados entre agentes
- **Migración atómica**: Todas las capas actualizadas en coordinación

**Trampa**:
- **Conflictos de merge**: Si los agentes modifican los mismos archivos (ej., tipos compartidos)
- **Mitigación**: Límites claros de interfaces, minimizar modificaciones de archivos compartidos

---

## 5. Análisis de Impacto en el Flujo de Trabajo

### Comparación Antes/Después

**Contexto**: ¿Qué cambia al usar agent teams vs sesiones de agente único?

| Tarea | Agente Único (Antes) | Agent Teams (Después) |
|-------|---------------------|----------------------|
| **Rastreo de bugs** | Alimentar archivos uno por uno, re-explicar la arquitectura cada vez | Ver todo el codebase a la vez, rastrear flujo de datos completo en todas las capas |
| **Code review** | Resumir manualmente el PR, explicar contexto en el prompt | Alimentar todo el diff + código circundante, los agentes leen directamente |
| **Feature nueva** | Describir estructura del codebase en el prompt (limitado por tu comprensión) | Dejar que los agentes lean el codebase directamente, descubran patrones ellos mismos |
| **Refactorización** | Perder contexto después de ~15 archivos, dividir en múltiples sesiones | Los 47+ archivos viven en una sesión coordinada |
| **Depuración multi-servicio** | Depurar un servicio a la vez, rastrear manualmente flujos entre servicios | Investigación paralela a través de todos los servicios involucrados |

**Fuente**: [Claude Opus 4.6 for Developers](https://dev.to/thegdsks/claude-opus-46-for-developers-agent-teams-1m-context-and-what-actually-matters-4h8c), dev.to, Feb 2026

### Mejoras en la Gestión de Contexto

**Limitaciones del agente único**:
- ~15 archivos antes de que la gestión de contexto se vuelva desafiante
- Resumen manual requerido para codebases grandes
- Análisis secuencial de componentes independientes

**Capacidades de agent teams**:
- **1M tokens por agente** = ~30,000 líneas de código
- **3 agentes** = efectivamente 90,000 líneas en el equipo (contextos aislados)
- **Lectura paralela**: Los agentes consumen secciones del codebase simultáneamente
- **Síntesis**: El líder de equipo combina hallazgos sin pérdida de contexto

**Ejemplo**:
```
Scenario: Analyze 28,000-line TypeScript service

Single agent:
- Read files sequentially
- Context pressure at ~15 files
- Manual summarization
- ~2-3 hours

Agent teams:
- Agent 1: Controllers layer (10K lines)
- Agent 2: Services layer (10K lines)
- Agent 3: Data layer (8K lines)
- Team lead: Synthesize architecture
- ~45 minutes
```

### Beneficios de Coordinación

**Coordinación integrada vs manual**:

| Aspecto | Multi-Instance Manual | Agent Teams |
|---------|----------------------|-------------|
| **Delegación de tareas** | Tú decides las divisiones | El líder de equipo decide |
| **Seguimiento de progreso** | Check-ins manuales | Reportes automáticos |
| **Conflictos de merge** | Tú resuelves | Automático (con limitaciones) |
| **Compartir contexto** | Copiar-pegar hallazgos | Coordinación basada en git |
| **Carga cognitiva** | Alta (rol de orquestador) | Baja (rol de observador) |

**Cuándo la coordinación importa**:
- Tareas con dependencias (Feature A necesita API de Feature B)
- Interfaces compartidas (múltiples agentes modifican el mismo contrato)
- Puertas de calidad (todos los agentes deben pasar antes del merge)

**Cuándo la coordinación es innecesaria**:
- Tareas completamente independientes (proyectos separados)
- Sin estado compartido (diferentes repositorios)
- Paralelización simple (ejecutar el mismo script con datos diferentes)

### Compensaciones de Costo

**Comparación de consumo de tokens** (estimado):

| Flujo de trabajo | Agente Único | Agent Teams (3) | Multiplicador |
|-----------------|-------------|-----------------|--------------|
| **Code review (PR pequeño)** | 10K tokens | 25K tokens | 2.5x |
| **Code review (PR grande)** | 50K tokens | 90K tokens | 1.8x |
| **Investigación de bugs** | 30K tokens | 70K tokens | 2.3x |
| **Implementación de feature** | 100K tokens | 200K tokens | 2x |
| **Refactorización (grande)** | 150K tokens | 250K tokens | 1.7x |

**Escenarios de justificación de costo**:
- **Urgente**: Problemas en producción que requieren resolución rápida
- **Complejidad**: Análisis multi-capa (seguridad + rendimiento + arquitectura)
- **Calidad**: Cambios de alto impacto que requieren múltiples capas de verificación
- **Tareas simples**: Implementaciones directas (excesivo)
- **Presupuesto limitado**: Proyectos personales con límites ajustados de tokens

**Regla general**: Agent teams justificados cuando el tiempo ahorrado > 2x el aumento de costo en tokens.

---

## 6. Limitaciones y Trampas

### Compensación Lectura-Intensiva vs Escritura-Intensiva

**Limitación central**: Los agent teams destacan en tareas de lectura intensiva pero tienen dificultades con tareas de escritura intensiva donde múltiples agentes modifican los mismos archivos.

**Por qué esto importa**:
```
Read-heavy (✅ Good for teams):
- Code review: Agents read code, provide analysis
- Bug tracing: Agents read logs, trace execution
- Architecture analysis: Agents read structure, identify patterns

Write-heavy (⚠️ Risky for teams):
- Refactoring shared types: Multiple agents modify same file → merge conflicts
- Database schema changes: Coordinated migrations across files
- API contract updates: Interface changes require synchronization
```

**Estrategias de mitigación**:
1. **Límites claros**: Asignar conjuntos de archivos que no se superpongan a los agentes
2. **Interfaces primero**: Definir contratos antes de la implementación paralela
3. **Patrón de escritor único**: Un agente escribe archivos compartidos, los demás solo leen
4. **Revisión humana**: Resolver conflictos de merge manualmente cuando ocurran

### Escenarios de Conflictos de Merge

**La resolución automática funciona**:
- Diferentes archivos modificados por diferentes agentes
- Diferentes funciones en el mismo archivo (merges limpios de git)
- Cambios aditivos (funciones nuevas, sin ediciones)

**La resolución automática tiene dificultades**:
- Mismas líneas modificadas (conflicto de merge clásico)
- Lógica conflictiva (Agente A elimina validación, Agente B la agrega)
- Dependencias circulares (Agente A necesita la salida del Agente B, y viceversa)

**Ejemplo de conflicto**:
```typescript
// Agent 1 changes:
function processUser(user: User) {
  validateEmail(user.email); // Added validation
  return save(user);
}

// Agent 2 changes (same time):
function processUser(user: User) {
  return save(sanitize(user)); // Added sanitization
}

// Conflict: Both modified same function
// Resolution: Human decides order (validate → sanitize → save)
```

### Implicaciones de Intensidad de Tokens

**Por qué es intensivo en tokens**:
- Cada agente ejecuta **inferencia del modelo por separado** (3 agentes = 3x costo base)
- Carga de contexto para cada agente (1M tokens x 3 = capacidad de 3M tokens)
- Overhead de coordinación (síntesis del líder de equipo)

**Ejemplo de impacto en presupuesto** (precios de Opus 4.6):
```
Single agent session:
- Input: 50K tokens @ $15/M = $0.75
- Output: 5K tokens @ $75/M = $0.38
- Total: $1.13

Agent teams (3 agents):
- Input: 150K tokens @ $15/M = $2.25
- Output: 15K tokens @ $75/M = $1.13
- Total: $3.38

Cost multiplier: 3x
```

**Justificación requerida**:
- Tiempo ahorrado > aumento de costo (problemas en producción)
- Calidad crítica (servicios financieros, salud)
- La complejidad justifica la paralelización (análisis multi-capa)
- Tareas simples (usar agente único)
- Proyectos de aprendizaje personal (presupuesto limitado)

### Advertencias del Estado Experimental

**Qué significa "experimental"**:
- **Sin garantía de estabilidad**: La feature puede cambiar o ser removida
- **Bugs esperados**: Reportar problemas a Anthropic (GitHub Issues)
- **Variabilidad de rendimiento**: La velocidad de coordinación puede fluctuar
- **Documentación en evolución**: La documentación oficial sigue siendo mínima

**Consideraciones para uso en producción**:
1. **Plan de respaldo**: Estar listo para volver a agente único si surgen problemas
2. **Monitoreo**: Rastrear costos de tokens cuidadosamente (pueden escalar rápido)
3. **Validación**: Revisión humana de las salidas del agent team (no confiar ciegamente)
4. **Feedback**: Reportar bugs/experiencias para ayudar a Anthropic a mejorar la feature

**Reportes de practicantes** (a Feb 2026):
- Paul Rayner: "Bastante impresionante" (uso en producción validado)
- Fountain: 50% más rápido (desplegado en producción)
- CRED: 2x velocidad (15M usuarios, servicios financieros)
- Comunidad: Reportes mixtos (algunos problemas con conflictos de merge)

### Aislamiento de Contexto

**Lo que los agentes no pueden hacer**:
- **Compartir ventanas de contexto**: El contexto completo del Agente 1 (1M tokens) no es visible para el Agente 2
- **Auto-sincronizar descubrimientos**: El Agente 2 no verá los hallazgos del Agente 1 a menos que se le envíe un mensaje explícito
- **Coordinar tiempos**: Los agentes trabajan independientemente, pueden terminar en momentos diferentes

**Lo que los agentes SÍ pueden hacer**:
- **Enviar mensajes**: Via sistema de mailbox (peer-to-peer o via líder de equipo)
- **Cuestionar enfoques**: Debatir soluciones, hacer preguntas entre sí
- **Compartir hallazgos**: Mensajería explícita (no compartir contexto automático)

**Implicaciones**:
```
Scenario: Agent 1 discovers critical bug that affects Agent 2's work

Without messaging:
- Agent 2 doesn't see Agent 1's discovery automatically
- Agent 2 may continue with flawed assumption

With messaging (built-in):
- Agent 1 messages Agent 2: "Found auth issue in line 45"
- Agent 2 adjusts approach based on message
- Team lead synthesizes all findings at end

Mitigation:
- Agents can message each other via mailbox system
- Team lead synthesizes findings after all agents complete
- Human can interrupt and redirect agents mid-workflow (Shift+Down to cycle teammates)
- Design tasks with minimal inter-agent dependencies
```

### Cuándo NO Usar Agent Teams

**El agente único es mejor para**:
- **Tareas simples**: Implementaciones directas (excesivo)
- **Codebases pequeños**: <5 archivos afectados (overhead de coordinación no justificado)
- **Tareas de escritura intensiva**: Muchas modificaciones de archivos compartidos (riesgo de conflictos de merge)
- **Dependencias secuenciales**: Tarea B requiere que Tarea A se complete (sin beneficio de paralelización)
- **Restricciones de presupuesto**: Proyectos personales, aprendizaje (multiplicador de costo de tokens)
- **Interdependencias fuertes**: Dependencias circulares entre tareas

**Ejemplo de mal ajuste**:
```
Task: Update authentication logic in shared auth.ts file

Why single agent better:
- One file modified (no parallelization benefit)
- Write-heavy (multiple changes to same file)
- No clear subtask boundaries (logic intertwined)
- Sequential flow (test after each change)

Result: Agent teams would create merge conflicts, no time savings
```

---

## 7. Marco de Decisión

### Teams vs Multi-Instance vs Dual-Instance

**Tabla de comparación**:

| Criterio | Agent Teams | Multi-Instance | Dual-Instance |
|----------|-------------|----------------|---------------|
| **Coordinación** | Automática (basada en git + mailbox) | Manual (humano) | Manual (humano) |
| **Configuración** | Flag experimental | Múltiples terminales | 2 terminales |
| **Ideal para** | Tareas de lectura intensiva que necesitan coordinación | Tareas paralelas independientes | Aseguramiento de calidad (separación plan-ejecución) |
| **Comunicación** | Mensajería peer-to-peer + síntesis del líder | Copiar-pegar manual | Sincronización manual |
| **Compartir contexto** | Aislado (1M por agente, sin auto-sync) | Aislado (sesiones separadas) | Aislado (2 sesiones) |
| **Costo** | Alto (3x+ tokens) | Medio (2x tokens) | Medio (2x tokens) |
| **Carga cognitiva** | Baja (observador) | Alta (orquestador) | Media (revisor) |
| **Conflictos de merge** | Resolución automática (limitada) | N/A (repos separados) | Resolución manual |
| **Madurez** | Experimental (v2.1.32+) | Estable | Estable |

### Árbol de Decisión: Cuándo Usar Agent Teams

```
Start
  │
  ├─ Task is simple (<5 files)? ──YES──> Single agent
  │
  ├─ NO
  │
  ├─ Tasks completely independent? ──YES──> Multi-Instance
  │
  ├─ NO
  │
  ├─ Need quality assurance split? ──YES──> Dual-Instance
  │
  ├─ NO
  │
  ├─ Read-heavy (analysis, review)? ──YES──> Agent Teams ✓
  │
  ├─ NO
  │
  ├─ Write-heavy (many file mods)? ──YES──> Single agent
  │
  ├─ NO
  │
  ├─ Budget-constrained? ──YES──> Single agent
  │
  ├─ NO
  │
  └─ Complex coordination needed? ──YES──> Agent Teams ✓
                                   ──NO──> Single agent
```

### Mapeo de Casos de Uso

**Agent Teams (Usar)**:
- Revisión de código multi-capa (seguridad + API + frontend)
- Prueba de hipótesis en paralelo (depuración)
- Refactorización a gran escala (límites claros)
- Análisis completo del codebase (revisión de arquitectura)
- Investigación de features complejas (explorar múltiples enfoques)

**Multi-Instance (Usar)**:
- Proyectos separados (repo frontend + repo backend)
- Features independientes (sin estado compartido)
- Tecnologías diferentes (microservicio Python + app React)
- Experimentación paralela (probar 3 arquitecturas diferentes)

**Dual-Instance (Usar)**:
- Patrón plan-ejecución (sesión de planificación + sesión de ejecución)
- Revisión de calidad (implementación + code review)
- Desarrollo test-first (escribir pruebas + implementar)

**Agente Único (Usar)**:
- Implementaciones simples (<5 archivos)
- Tareas de escritura intensiva (modificaciones de archivos compartidos)
- Flujos de trabajo secuenciales (tutoriales paso a paso)
- Proyectos con presupuesto limitado

### Teams vs Beads Framework

**Beads Framework** (Steve Yegge):
- **Arquitectura**: MCP server con event sourcing (Gas Town) + base de datos SQLite (beads.db)
- **Coordinación**: Almacenamiento persistente de mensajes, replay histórico
- **Madurez**: Mantenido por la comunidad, experimental
- **Configuración**: Requiere instalación de Gas Town + UI de agent-chat
- **Caso de uso**: Entornos on-prem/airgap, control total sobre la orquestación

**Agent Teams** (Anthropic):
- **Arquitectura**: Feature nativa de Claude Code, coordinación basada en git
- **Coordinación**: Bloqueo git en tiempo real, merge automático
- **Madurez**: Feature oficial de Anthropic (experimental)
- **Configuración**: Solo feature flag (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`)
- **Caso de uso**: Prototipado rápido, desarrollo basado en la nube

**Comparación**:

| Aspecto | Beads Framework | Agent Teams |
|---------|----------------|-------------|
| **Control** | Total (event sourcing, replay) | Limitado (coordinación caja negra) |
| **Configuración** | Compleja (Gas Town + agent-chat) | Simple (feature flag) |
| **Persistencia** | SQLite (beads.db) | Git commits |
| **Visibilidad** | UI de agent-chat (tipo Slack) | Interfaz nativa de Claude Code |
| **Entorno** | Amigable con on-prem | Cloud-first |
| **Madurez** | Impulsado por la comunidad | Oficial de Anthropic |

**Cuándo usar Beads**:
- Requisitos on-prem/airgap (sin llamadas a API en la nube)
- Necesidad de replay de eventos (depuración de orquestación)
- Lógica de orquestación personalizada (más allá de lo basado en git)
- Comunicaciones persistentes de agentes (registro de auditoría)

**Cuándo usar Agent Teams**:
- Desarrollo en la nube (acceso a API de Anthropic)
- Configuración rápida (sin infraestructura requerida)
- Flujos de trabajo git-native (ya usando git)
- Ruta de soporte oficial (mantenido por Anthropic)

**Pregunta abierta** (a Feb 2026):
> "I'm not sure about Claude's guidance on when to use beads versus agent team sessions."
> — Paul Rayner, Feb 2026

**Se necesita feedback de la comunidad**: Anthropic no ha publicado guía oficial sobre esta elección. Los practicantes están invitados a compartir experiencias en [GitHub Discussions](https://github.com/anthropics/claude-code/discussions).

---

## 8. Mejores Prácticas

### Estrategias de Descomposición de Tareas

**Principio de límites claros**:
```
Good decomposition:
- Agent 1: Backend API endpoints (/api/users/*)
- Agent 2: Frontend components (src/components/users/*)
- Agent 3: Database migrations (db/migrations/users/)

Why good:
- Non-overlapping file sets (no merge conflicts)
- Clear interfaces (API contracts)
- Independent testing (each layer testable)
```

```
Bad decomposition:
- Agent 1: User authentication
- Agent 2: User authorization
- Agent 3: User session management

Why bad:
- Overlapping files (auth.ts touched by all 3)
- Interdependencies (auth needs sessions, sessions need auth)
- Sequential coupling (can't parallelize effectively)
```

**Enfoque interfaces-primero**:
1. **Definir contratos**: Acordar firmas de funciones, esquemas de API antes del trabajo paralelo
2. **Stubs de tipos**: Crear tipos/interfaces de TypeScript primero, implementar por separado
3. **Mock de límites**: Cada agente trabaja con dependencias mockeadas inicialmente
4. **Fase de integración**: El líder de equipo coordina la integración final

**Ejemplo**:
```typescript
// Team lead defines interface first
interface UserService {
  authenticate(email: string, password: string): Promise<User>;
  authorize(user: User, resource: string): Promise<boolean>;
}

// Agent 1 implements authenticate
// Agent 2 implements authorize
// No merge conflicts (different functions)
```

### Patrones de Coordinación

**Fan-out, fan-in**:
```
Team lead
  │
  ├─ Agent 1: Task A ──┐
  ├─ Agent 2: Task B ──┼──> Team lead synthesizes
  └─ Agent 3: Task C ──┘
```

**Fases secuenciales con paralelización**:
```
Phase 1 (Sequential):
  Team lead: Define architecture

Phase 2 (Parallel):
  ├─ Agent 1: Implement backend
  ├─ Agent 2: Implement frontend
  └─ Agent 3: Write tests

Phase 3 (Sequential):
  Team lead: Integration + validation
```

**Delegación jerárquica**:
```
Team lead
  │
  ├─ Agent 1 (Backend lead)
  │   ├─ Agent 1a: Controllers
  │   └─ Agent 1b: Services
  │
  └─ Agent 2 (Frontend lead)
      ├─ Agent 2a: Components
      └─ Agent 2b: State management
```

### Gestión de Git Worktree

**Por qué importan los worktrees**:
- Cada agente trabaja en un git worktree separado (sistema de archivos aislado)
- Previene conflictos de bloqueo de archivos
- Permite modificaciones de archivos en paralelo

**Configuración**:
```bash
# Main repository
git worktree add ../project-agent1 main

# Agent 1 works in project-agent1/
# Agent 2 works in project-agent2/
# Team lead works in project/

# All sync via git commits
```

**Mejores prácticas**:
- Un worktree por agente
- Commits frecuentes (merge continuo)
- Nombres de branch descriptivos (`agent1-backend-api`, `agent2-frontend-ui`)
- No modificar los mismos archivos entre worktrees sin coordinación

### Optimización de Costos

**Estrategias para ahorrar tokens**:

1. **Spawning diferido**: Solo crear agentes cuando la paralelización claramente beneficia
   ```
   Bad: "Spawn 3 agents to implement this button"
   Good: "Spawn agents for multi-layer security review"
   ```

2. **Poda de contexto**: Remover archivos irrelevantes del contexto del agente
   ```
   # Tell agent what to ignore
   "Review backend API, ignore frontend files"
   ```

3. **Escalamiento progresivo**: Empezar con agente único, escalar a equipos si es necesario
   ```
   Step 1: Single agent attempts task
   Step 2: If complexity high, spawn team
   ```

4. **Caché de resultados**: Reutilizar hallazgos de agentes en tareas similares
   ```
   "Agent 1 found security issues in auth.ts.
   Agent 2, check if user.ts has same patterns."
   ```

### Aseguramiento de Calidad

**Checklist de validación**:
- [ ] **Todos los agentes completaron**: Sin tareas pendientes
- [ ] **Conflictos de merge resueltos**: Historial de git limpio
- [ ] **Pruebas pasando**: Suite de pruebas automatizada en verde
- [ ] **Revisión humana**: Inspección del código (no confiar ciegamente)
- [ ] **Consistencia entre agentes**: Nomenclatura, patrones alineados

**Señales de alerta**:
- Los agentes terminaron en tiempos muy diferentes (carga desbalanceada)
- Muchos conflictos de merge (mala descomposición de tareas)
- Pruebas fallando después del merge (problemas de integración)
- Estilo de código inconsistente (los agentes no siguieron estándares compartidos)

**Mitigación**:
```bash
# After agent teams complete
git diff main..agent-teams-branch  # Review all changes
npm test                           # Run full test suite
npm run lint                       # Check code style
```

---

## 9. Solución de Problemas

### Problemas Comunes

#### Problema: Los agentes no se crean

**Síntomas**:
- El prompt de agent teams fue aceptado pero no se crearon compañeros
- Solo la sesión del líder de equipo está ejecutándose

**Causas**:
1. Feature flag no configurado correctamente
2. Modelo no es Opus 4.6 (los equipos requieren Opus)
3. La tarea no es lo suficientemente compleja (Claude decidió que un agente único es suficiente)

**Soluciones**:
```bash
# Verify flag
echo $CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS  # Should output "1" or "true"

# Check settings
cat ~/.claude/settings.json | grep agentTeams  # Should be true

# Force model
/model opus

# Explicit request
"Spawn 3 agents for this task (team lead + 2 teammates)"
```

#### Problema: Conflictos de merge abrumadores

**Síntomas**:
- Muchos conflictos de git después de que los agentes completan
- Resolución manual requerida frecuentemente

**Causas**:
- Mala descomposición de tareas (conjuntos de archivos superpuestos)
- Tarea de escritura intensiva (múltiples agentes modificando archivos compartidos)

**Soluciones**:
```
Prevention:
1. Clear boundaries: Non-overlapping file assignments
2. Interface-first: Define contracts before implementation
3. Single-writer: One agent writes shared files, others read

Recovery:
1. Revert: git reset --hard before-agent-teams
2. Sequential: Re-implement with single agent
3. Human merge: Manually resolve conflicts (git mergetool)
```

#### Problema: Costos de tokens altos

**Síntomas**:
- Uso de tokens 3x+ más alto de lo esperado
- Presupuesto agotado rápidamente

**Causas**:
- Sobre-creación de agentes (3+ agentes para tareas simples)
- Sesiones de larga duración (agentes inactivos)
- Contexto grande por agente (1M tokens x 3)

**Soluciones**:
```
Immediate:
1. Kill extra agents: Shift+Down, exit agent session
2. Reduce scope: Narrow task boundaries
3. Switch to single agent: /model sonnet (cheaper)

Long-term:
1. Cost monitoring: Track token usage per session
2. Lazy spawning: Only spawn when needed
3. Progressive escalation: Start small, scale up if needed
```

#### Problema: Agentes atascados/colgados

**Síntomas**:
- Un agente termina, los otros siguen procesando por mucho tiempo
- Sin actualizaciones de progreso

**Causas**:
- Distribución de tareas desbalanceada (un agente tiene el 80% del trabajo)
- Agente esperando dependencia (acoplamiento secuencial)
- Bug en la coordinación git (raro)

**Soluciones**:
```bash
# Navigate to stuck agent
Shift+Down  # Switch to agent

# Check status
"What are you working on? Progress update?"

# Manual takeover if needed
"Stop current task, report findings so far"

# Kill and redistribute
Exit agent → Team lead redistributes task
```

#### Problema: Resultados inconsistentes entre agentes

**Síntomas**:
- Agente 1 dice "Sin problemas", Agente 2 encuentra 10 bugs (mismo codebase)
- Recomendaciones conflictivas

**Causas**:
- Diferentes ventanas de contexto (los agentes vieron archivos diferentes)
- Instrucciones ambiguas (los agentes interpretaron diferente)
- Variabilidad del modelo (salidas estocásticas)

**Soluciones**:
```
Prevention:
1. Explicit instructions: "All agents: Check for SQL injection"
2. Shared context: Point all agents to same reference docs
3. Validation: Human reviews all agent outputs

Recovery:
1. Reconciliation: "Compare Agent 1 and Agent 2 findings, resolve conflicts"
2. Third opinion: Spawn Agent 3 to arbitrate
3. Human decision: You choose which agent's recommendation to follow
```

### Problemas de Navegación

**No puedes encontrar las sesiones de agentes**:
```bash
# List all sessions
claude --list

# Filter for agent sessions
claude --list | grep agent

# Resume specific agent
claude --resume <session-id>
```

**Perdiste el rastro de cuál agente es cuál**:
```
Solution: Name agents explicitly in team lead prompt

Good:
"Spawn 3 agents:
- Agent Security: Check vulnerabilities
- Agent Performance: Profile bottlenecks
- Agent Tests: Write test suite"

Bad:
"Spawn 3 agents for this codebase review"
```

**La navegación de tmux no funciona**:
```bash
# Verify tmux session
tmux list-sessions

# Attach to session
tmux attach -t claude-agents

# Navigate
Ctrl+b, n  # Next window
Ctrl+b, p  # Previous window
```

### Optimización de Rendimiento

**Coordinación lenta**:
```bash
# Check git repo size
du -sh .git/  # If >1GB, consider cleanup

# Clean up git objects
git gc --aggressive --prune=now

# Use shallow clone for agents
git clone --depth 1 <repo>
```

**Retrasos en la carga de contexto**:
```
# Reduce context per agent
"Agent 1: Only load src/backend/* files"
"Agent 2: Only load src/frontend/* files"

# Prune irrelevant files
echo "node_modules/" >> .gitignore
echo "dist/" >> .gitignore
```

---

## 10. Fuentes

### Fuentes Oficiales de Anthropic

1. **[Introducing Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6)**
   Anthropic, Feb 2026
   Anuncio oficial de Opus 4.6 y research preview de agent teams

2. **[Building a C compiler with agent teams](https://www.anthropic.com/engineering/building-c-compiler)**
   Anthropic Engineering, Feb 2026
   Deep-dive técnico: coordinación basada en git, caso de estudio del compilador C autónomo

3. **[2026 Agentic Coding Trends Report](https://resources.anthropic.com/hubfs/2026%20Agentic%20Coding%20Trends%20Report.pdf)**
   Anthropic, Ene 2026
   Métricas de producción: Fountain (50% más rápido), CRED (2x velocidad)

### Fuentes de la Comunidad

4. **[Claude Opus 4.6 for Developers: Agent Teams, 1M Context](https://dev.to/thegdsks/claude-opus-46-for-developers-agent-teams-1m-context-and-what-actually-matters-4h8c)**
   dev.to, Feb 2026
   Instrucciones de configuración, tabla de impacto en flujo de trabajo, compensaciones lectura/escritura

5. **[The best way to do agentic development in 2026](https://dev.to/chand1012/the-best-way-to-do-agentic-development-in-2026-14mn)**
   dev.to, Ene 2026
   Patrones de integración: Claude Code + plugins (Conductor, Superpowers, Context7)

### Testimonios de Practicantes

6. **[Paul Rayner LinkedIn Post](https://www.linkedin.com/posts/thepaulrayner_this-is-wild-i-just-upgraded-claude-code-activity-7425635159678414850-MNyv)**
   Paul Rayner (CEO Virtual Genius, autor de EventStorming Handbook), Feb 2026
   Uso en producción: 3 flujos de trabajo concurrentes (app de búsqueda de empleo, operaciones de negocio, infraestructura)

### Documentación Relacionada

- [Claude Code Releases](../claude-code-releases.md) — Notas de release v2.1.32, v2.1.33
- [Sub-Agents](../ultimate-guide.md#sub-agents) — Delegación de tareas con agente único
- [Flujos de Trabajo Multi-Instance](../ultimate-guide.md#multi-instance-workflows) — Coordinación paralela manual
- [Patrón Dual-Instance](../ultimate-guide.md#dual-instance-pattern) — Separación plan-ejecución
- [Ecosistema de IA: Beads Framework](../ai-ecosystem.md#beads-framework) — Orquestación alternativa (Gas Town)

---

## Feedback y Contribuciones

**¿Tienes problemas?** Reporta en [Anthropic GitHub Issues](https://github.com/anthropics/claude-code/issues)

**¿Aprendizajes en producción?** Comparte en [GitHub Discussions](https://github.com/anthropics/claude-code/discussions)

**¿Preguntas?** Pregunta en la [Comunidad Dev With AI](https://www.devw.ai/) (1500+ devs, Slack)

---

*Versión 1.0.0 | Creado: 2026-02-07 | Agent Teams (v2.1.32+, Experimental)*
