---
title: "Claude Code — Diagramas de Fundamentos"
description: "Conceptos clave: modelo de 4 capas, pipeline de flujo de trabajo, árbol de decisión, modos de permisos"
tags: [fundamentos, arquitectura, primeros-pasos]
---

# Fundamentos

Conceptos clave que explican qué es Claude Code y cómo opera fundamentalmente.

---

### "De Chatbot a Sistema de Contexto" — Modelo de 4 Capas

Claude Code no es un chatbot — es un sistema de contexto que transforma tu mensaje en un prompt multicapa enriquecido antes de llamar a la API. Este diagrama muestra la augmentación de 4 capas que ocurre de forma invisible con cada solicitud.

```mermaid
flowchart TD
    A([Mensaje del Usuario]) --> B[[Capa 1: System Prompt]]
    B --> C[[Capa 2: Inyección de Contexto]]
    C --> D[[Capa 3: Definiciones de Herramientas]]
    D --> E[[Capa 4: Historial de Conversación]]
    E --> F{{Claude API}}
    F --> G([Respuesta de Claude])

    B1[Archivos CLAUDE.md<br/>global + proyecto + subdirectorio] --> B
    C1[Directorio de trabajo<br/>Estado de Git<br/>Archivos del proyecto] --> C
    D1[Glob, Grep, Read,<br/>Bash, Task, herramientas MCP] --> D
    E1[Mensajes anteriores<br/>+ resultados de herramientas] --> E

    style A fill:#F5E6D3,color:#333
    style B fill:#6DB3F2,color:#fff
    style C fill:#6DB3F2,color:#fff
    style D fill:#6DB3F2,color:#fff
    style E fill:#6DB3F2,color:#fff
    style F fill:#E87E2F,color:#fff
    style G fill:#7BC47F,color:#333
    style B1 fill:#B8B8B8,color:#333
    style C1 fill:#B8B8B8,color:#333
    style D1 fill:#B8B8B8,color:#333
    style E1 fill:#B8B8B8,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "First Workflow"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Layer 1: System Prompt"
    click B1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Memory Files (CLAUDE.md)"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Layer 2: Context Injection"
    click C1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Context Management"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Layer 3: Tool Definitions"
    click D1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Tool Arsenal"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Layer 4: Conversation History"
    click E1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Context Management"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Claude API — Master Loop"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Claude Response"
```

<details>
<summary>Versión ASCII</summary>

```
Mensaje del Usuario
     │
     ▼
┌─────────────────────────────────┐
│ Capa 1: System Prompt           │ ← Archivos CLAUDE.md
│ Capa 2: Inyección de Contexto   │ ← Dir. de trabajo, estado de git
│ Capa 3: Definiciones de Herram. │ ← Todas las herramientas disponibles
│ Capa 4: Historial de Conversac. │ ← Mensajes anteriores
└─────────────────┬───────────────┘
                  │
                  ▼
           Llamada a Claude API
                  │
                  ▼
           Respuesta de Claude
```

</details>

> **Fuente**: [Cómo Funciona Claude Code](../ultimate-guide.md#how-claude-code-works) — Línea ~2360

---

### Pipeline de Flujo de Trabajo en 9 Pasos

Cada solicitud a Claude Code pasa por este pipeline — desde interpretar tu intención hasta mostrar la respuesta final. Entender este ciclo te ayuda a escribir mejores instrucciones y diagnosticar problemas más rápido.

```mermaid
flowchart LR
    A([Mensaje del Usuario]) --> B(Interpretar Intención)
    B --> C(Cargar Contexto)
    C --> D(Planificar Acciones)
    D --> E(Ejecutar Herramientas)
    E --> F{¿Se necesitan<br/>más herramientas?}
    F -->|Sí| G(Recopilar Resultados)
    G --> E
    F -->|No| H(Actualizar Contexto)
    H --> I(Generar Respuesta)
    I --> J([Mostrar al Usuario])

    style A fill:#F5E6D3,color:#333
    style B fill:#6DB3F2,color:#fff
    style C fill:#6DB3F2,color:#fff
    style D fill:#E87E2F,color:#fff
    style E fill:#E87E2F,color:#fff
    style F fill:#E87E2F,color:#fff
    style G fill:#B8B8B8,color:#333
    style H fill:#B8B8B8,color:#333
    style I fill:#6DB3F2,color:#fff
    style J fill:#7BC47F,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "First Workflow"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Parse Intent — Master Loop"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Load Context"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#23-plan-mode" "Plan Actions — Plan Mode"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Execute Tools"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "More Tools? — Master Loop"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Collect Results"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Update Context"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Generate Response"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Display to User"
```

<details>
<summary>Versión ASCII</summary>

```
Mensaje del Usuario → Interpretar Intención → Cargar Contexto → Planificar Acciones
                                                                       │
                                      ┌────────────────────────────────┘
                                      ▼
                                Ejecutar Herramientas ◄────────────────┐
                                      │                                │
                                ¿Más herramientas? ── Sí ── Recopilar Resultados
                                      │ No
                                      ▼
                               Actualizar Contexto → Generar Respuesta → Mostrar
```

</details>

> **Fuente**: [Primeros Pasos](../ultimate-guide.md#getting-started) — Línea ~277

---

### Árbol de Decisión Rápido — "¿Debería usar Claude Code?"

No todas las tareas necesitan Claude Code. Este árbol de decisión te ayuda a dirigir las tareas correctas a la herramienta correcta — Claude Code CLI vs Claude.ai vs enfoques basados en portapapeles.

```mermaid
flowchart TD
    A([Inicio: Tengo una tarea]) --> B{¿Involucra<br/>código fuente?}
    B -->|No| C{¿Escritura pura<br/>o análisis?}
    B -->|Sí| D{¿Repetitiva o<br/>>30 min manual?}

    C -->|Sí| E([Usar Claude.ai<br/>o API])
    C -->|No| F([Portapapeles +<br/>Claude.ai])

    D -->|No| G{¿Un solo archivo,<br/>cambio simple?}
    D -->|Sí| H([Claude Code<br/>✓ Mejor opción])

    G -->|Sí| I{¿Necesitas acceso<br/>a archivos?}
    G -->|No| H

    I -->|No| F
    I -->|Sí| H

    style A fill:#F5E6D3,color:#333
    style B fill:#E87E2F,color:#fff
    style C fill:#E87E2F,color:#fff
    style D fill:#E87E2F,color:#fff
    style G fill:#E87E2F,color:#fff
    style I fill:#E87E2F,color:#fff
    style E fill:#6DB3F2,color:#fff
    style F fill:#6DB3F2,color:#fff
    style H fill:#7BC47F,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "When to Use Claude Code"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Involves codebase?"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Pure writing or analysis?"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Repetitive or long manual task?"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Use Claude.ai"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Clipboard + Claude.ai"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Single file, simple change?"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#11-installation" "Claude Code — Best choice"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Need file access?"
```

<details>
<summary>Versión ASCII</summary>

```
¿La tarea involucra código fuente?
├── No → ¿Escritura/análisis puro? → Sí → Claude.ai
│                                  → No  → Portapapeles + Claude.ai
└── Sí → ¿Repetitiva o >30min?
          ├── Sí → ✓ Claude Code
          └── No  → ¿Un solo archivo, simple?
                    ├── Sí → ¿Necesitas acceso a archivos? → No → Portapapeles
                    │                                       → Sí → Claude Code
                    └── No  → ✓ Claude Code
```

</details>

> **Fuente**: [Decisión de Inicio Rápido](../ultimate-guide.md#quick-start) — Ver también `machine-readable/reference.yaml` (sección decide)

---

### Comparación de Modos de Permisos

Claude Code tiene 3 modos de permisos que controlan qué puede hacer automáticamente vs. qué requiere tu aprobación. Elegir el modo equivocado es el error de seguridad #1.

```mermaid
flowchart TD
    subgraph DEFAULT["🔒 Modo Default (Recomendado)"]
        D1(Lectura de archivos) --> D2([Auto-aprobado])
        D3(Escritura de archivos) --> D4([Requiere confirmación])
        D5(Comandos de shell) --> D6([Requiere confirmación])
        D7(Operaciones riesgosas) --> D8([Requiere confirmación])
    end

    subgraph ACCEPT["✏️ Modo acceptEdits"]
        A1(Lectura de archivos) --> A2([Auto-aprobado])
        A3(Escritura de archivos) --> A4([Auto-aprobado])
        A5(Comandos de shell) --> A6([Requiere confirmación])
        A7(Operaciones riesgosas) --> A8([Requiere confirmación])
    end

    subgraph BYPASS["⚠️ Modo bypassPermissions"]
        B1(TODAS las operaciones) --> B2([Auto-aprobado])
        B3["Usar solo en:<br/>CI/CD, entornos<br/>con sandbox"] --> B2
    end

    style D2 fill:#7BC47F,color:#333
    style D4 fill:#E87E2F,color:#fff
    style D6 fill:#E87E2F,color:#fff
    style D8 fill:#E87E2F,color:#fff
    style A2 fill:#7BC47F,color:#333
    style A4 fill:#7BC47F,color:#333
    style A6 fill:#E87E2F,color:#fff
    style A8 fill:#E87E2F,color:#fff
    style B2 fill:#E85D5D,color:#fff
    style B3 fill:#F5E6D3,color:#333

    click D1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Default Mode — Permission Modes"
    click D2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Auto-approved"
    click D3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "File writes"
    click D4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Prompt required"
    click D5 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Shell commands"
    click D6 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Prompt required"
    click D7 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Risky ops"
    click D8 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Prompt required"
    click A1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "acceptEdits Mode"
    click A2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Auto-approved"
    click A3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "File writes — auto"
    click A4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Auto-approved"
    click A5 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Shell commands"
    click A6 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Prompt required"
    click A7 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Risky ops"
    click A8 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Prompt required"
    click B1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "bypassPermissions Mode"
    click B2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "Auto-approved (all)"
    click B3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#14-permission-modes" "CI/CD, sandboxed only"
```

<details>
<summary>Versión ASCII</summary>

```
DEFAULT (Recomendado)            acceptEdits               bypassPermissions
─────────────────────            ───────────               ─────────────────
Lectura arch. → AUTO ✓           Lectura arch. → AUTO ✓    TODAS ops → AUTO ⚠️
Escritura     → CONFIRMACIÓN     Escritura     → AUTO ✓
Comandos shell→ CONFIRMACIÓN     Comandos shell→ CONFIRMACIÓN  Usar: solo CI/CD,
Ops riesgosas → CONFIRMACIÓN     Ops riesgosas → CONFIRMACIÓN  entorno con sandbox
```

</details>

> **Fuente**: [Sistema de Permisos](../ultimate-guide.md#permission-system) — Línea ~760
