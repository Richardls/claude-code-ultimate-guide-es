---
title: "Claude Code — Diagramas de Arquitectura Interna"
description: "Bucle maestro, categorías de herramientas, ensamblaje del system prompt, aislamiento de sub-agentes"
tags: [arquitectura, internos, bucle-maestro, herramientas]
---

# Arquitectura Interna

Qué sucede internamente cuando Claude Code se ejecuta.

---

### El Bucle Maestro

La ejecución central de Claude Code es un solo bucle: interpretar → construir prompt → llamar API → ejecutar herramientas → repetir hasta terminar. El comportamiento agéntico emerge de este ciclo simple.

```mermaid
flowchart TD
    A([Entrada del Usuario]) --> B(Construir System Prompt<br/>+ contexto + herramientas)
    B --> C{{Llamada a Claude API}}
    C --> D{¿La respuesta<br/>contiene llamadas a herramientas?}
    D -->|Sí| E(Interpretar llamadas a herramientas)
    E --> F(Ejecutar cada herramienta<br/>Glob, Grep, Bash...)
    F --> G(Agregar resultados de herramientas<br/>a la conversación)
    G --> C
    D -->|No| H(Extraer respuesta de texto)
    H --> I([Mostrar al Usuario])
    I --> J{¿El usuario envía<br/>siguiente mensaje?}
    J -->|Sí| A
    J -->|No| K([La sesión termina])

    style A fill:#F5E6D3,color:#333
    style C fill:#E87E2F,color:#fff
    style D fill:#E87E2F,color:#fff
    style F fill:#6DB3F2,color:#fff
    style I fill:#7BC47F,color:#333
    style J fill:#E87E2F,color:#fff
    style K fill:#B8B8B8,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "User Input"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Build System Prompt"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Claude API Call"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Response contains tool calls?"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Parse tool calls"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Execute each tool"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Append tool results"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Extract text response"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#12-first-workflow" "Display to User"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "User sends next message?"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#1-the-master-loop" "Session ends"
```

<details>
<summary>Versión ASCII</summary>

```
Entrada del Usuario
     │
Construir prompt (system + contexto + herramientas)
     │
 Claude API ◄────────────────────────┐
     │                               │
¿Llamadas a herramientas?            │
 ├─ Sí → Ejecutar herramientas → Agregar resultados ──┘
 └─ No → Mostrar respuesta
               │
         ¿Sig. mensaje del usuario? ──► Sí → bucle
               └─ No → La sesión termina
```

</details>

> **Fuente**: [Arquitectura: Bucle Maestro](../architecture.md#master-loop) — Línea ~72

---

### Categorías de Herramientas y Selección

Claude Code tiene 5 categorías de herramientas, cada una optimizada para diferentes operaciones. Entender qué herramienta elige Claude (y por qué) te ayuda a escribir instrucciones que guíen una mejor selección de herramientas.

```mermaid
flowchart TD
    ROOT["Herramientas de Claude Code"] --> READ
    ROOT --> WRITE
    ROOT --> EXECUTE
    ROOT --> WEB
    ROOT --> WORKFLOW

    subgraph READ["📖 Herramientas de Lectura"]
        R1[Glob<br/>Buscar archivos por patrón]
        R2[Grep<br/>Buscar contenido en archivos]
        R3[Read<br/>Leer contenido de archivos]
        R4[LS<br/>Listar directorio]
    end

    subgraph WRITE["✏️ Herramientas de Escritura"]
        W1[Write<br/>Crear nuevo archivo]
        W2[Edit<br/>Modificar archivo existente]
        W3[MultiEdit<br/>Modificaciones en lote]
    end

    subgraph EXECUTE["⚙️ Herramientas de Ejecución"]
        E1[Bash<br/>Comandos de shell]
        E2[Task<br/>Crear sub-agente]
    end

    subgraph WEB["🌐 Herramientas Web"]
        WB1[WebSearch<br/>Buscar en la web]
        WB2[WebFetch<br/>Obtener contenido de URL]
    end

    subgraph WORKFLOW["📋 Herramientas de Flujo de Trabajo"]
        WF1[TodoWrite<br/>Gestionar lista de tareas]
        WF2[NotebookEdit<br/>Notebooks de Jupyter]
    end

    style ROOT fill:#E87E2F,color:#fff
    style R1 fill:#6DB3F2,color:#fff
    style R2 fill:#6DB3F2,color:#fff
    style R3 fill:#6DB3F2,color:#fff
    style R4 fill:#6DB3F2,color:#fff
    style W1 fill:#F5E6D3,color:#333
    style W2 fill:#F5E6D3,color:#333
    style W3 fill:#F5E6D3,color:#333
    style E1 fill:#E85D5D,color:#fff
    style E2 fill:#E87E2F,color:#fff
    style WB1 fill:#7BC47F,color:#333
    style WB2 fill:#7BC47F,color:#333
    style WF1 fill:#B8B8B8,color:#333
    style WF2 fill:#B8B8B8,color:#333

    click ROOT href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Claude Code Tools"
    click R1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Glob — Find files by pattern"
    click R2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Grep — Search file content"
    click R3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Read — Read file content"
    click R4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "LS — List directory"
    click W1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Write — Create new file"
    click W2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Edit — Modify existing file"
    click W3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "MultiEdit — Batch modifications"
    click E1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Bash — Shell commands"
    click E2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#41-what-are-agents" "Task — Spawn sub-agent"
    click WB1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "WebSearch"
    click WB2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "WebFetch"
    click WF1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "TodoWrite — Task list"
    click WF2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "NotebookEdit — Jupyter"
```

<details>
<summary>Versión ASCII</summary>

```
LECTURA:      Glob (buscar), Grep (buscar contenido), Read (contenido), LS (listar)
ESCRITURA:    Write (crear), Edit (modificar), MultiEdit (lote)
EJECUCIÓN:    Bash (shell), Task (sub-agente)  ← más potentes/riesgosas
WEB:          WebSearch, WebFetch
FLUJO:        TodoWrite, NotebookEdit
```

</details>

> **Fuente**: [Arquitectura: Herramientas](../architecture.md#tools) — Línea ~213

---

### Ensamblaje del System Prompt

Antes de cada llamada a la API, Claude Code ensambla un system prompt desde múltiples fuentes en un orden específico. Esto explica por qué tus instrucciones en CLAUDE.md realmente funcionan y dónde aparecen.

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant G as CLAUDE.md Global
    participant P as CLAUDE.md del Proyecto
    participant T as Registro de Herramientas
    participant A as Claude API

    CC->>CC: 1. Cargar instrucciones base
    CC->>G: 2. Leer ~/.claude/CLAUDE.md
    G->>CC: Preferencias globales, reglas
    CC->>P: 3. Leer CLAUDE.md del proyecto
    P->>CC: Convenciones del proyecto, contexto
    CC->>T: 4. Obtener lista de herramientas disponibles
    T->>CC: Esquemas de herramientas (Glob, Grep, Bash...)
    CC->>CC: 5. Agregar directorio de trabajo + info de git
    CC->>CC: 6. Agregar capacidades del servidor MCP
    CC->>A: System prompt (ensamblado)<br/>+ Mensaje del usuario
    Note over A: Una llamada grande con<br/>todo el contexto incorporado
```

<details>
<summary>Versión ASCII</summary>

```
Orden de ensamblaje del system prompt:
1. Instrucciones base (codificadas)
2. ~/.claude/CLAUDE.md
3. /proyecto/CLAUDE.md + subdirectorios
4. Lista de definiciones de herramientas
5. Directorio de trabajo + estado de git
6. Capacidades del servidor MCP
──────────────────────────────────
→ Todo combinado → Llamada a Claude API
```

</details>

> **Fuente**: [Arquitectura: System Prompt](../architecture.md#system-prompt) — Línea ~354

---

### Aislamiento de Contexto de Sub-Agentes

Los sub-agentes están completamente aislados del padre — no pueden leer la conversación del padre ni modificar su estado. Este aislamiento es una característica (seguridad) y una restricción (diseño intencional).

```mermaid
sequenceDiagram
    participant P as Claude Padre
    participant T as Herramienta Task
    participant S as Sub-Agente
    participant EXT as Servicios Externos

    Note over P: Tiene historial de conversación completo
    P->>T: Task(prompt="hacer X", tools=[Read,Write,Bash])
    Note over T: Crea nueva instancia de Claude
    T->>S: spawn(prompt + permisos de herramientas SOLAMENTE)
    Note over S: NO recibe:<br/>- Conversación del padre<br/>- Resultados de herramientas del padre<br/>- Estado del padre

    S->>EXT: leer archivos, bash, web (según lo otorgado)
    EXT->>S: Resultados

    Note over S: Razonamiento independiente<br/>con contexto limitado

    S->>T: retorna "tarea completa: detalles..."
    Note over T: Solo el texto pasa de vuelta
    T->>P: Cadena de resultado
    Note over P: El padre recibe solo texto<br/>Sin estado compartido
```

<details>
<summary>Versión ASCII</summary>

```
Padre (contexto completo)
    │
    Task(prompt, tools=[...])
    │
    ▼
Sub-Agente (AISLADO)
  Entrada: prompt + permisos de herramientas solamente
  Puede: usar herramientas otorgadas de forma independiente
  No puede: ver conversación del padre, modificar estado del padre
  Salida: SOLO resultado en texto
    │
    ▼
Padre recibe: cadena de texto
```

</details>

> **Fuente**: [Arquitectura: Sub-Agentes](../architecture.md#sub-agents) — Línea ~444
