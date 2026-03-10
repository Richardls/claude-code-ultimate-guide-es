---
title: "Claude Code — Diagramas del Sistema de Configuración"
description: "Precedencia de configuración, skills vs commands vs agents, ciclo de vida de agentes, pipeline de hooks"
tags: [configuración, hooks, agentes, skills, commands]
---

# Sistema de Configuración

Cómo Claude Code carga configuraciones, resuelve conflictos y orquesta la extensibilidad.

---

### Precedencia de Configuración (5 Niveles)

Claude Code resuelve configuraciones a través de una jerarquía de prioridad estricta. Las capas superiores sobreescriben a las inferiores. Conocer esto previene los bugs de "¿por qué mi configuración no funciona?".

```mermaid
flowchart TD
    A["1️⃣ Flags de CLI<br/>--model, --dangerously-skip-permissions<br/>--max-turns, --system-prompt"] --> B["2️⃣ Variables de Entorno<br/>ANTHROPIC_API_KEY<br/>CLAUDE_MODEL, CLAUDE_CONFIG"]
    B --> C["3️⃣ Configuración del Proyecto<br/>.claude/settings.json<br/>.claude/settings.local.json"]
    C --> D["4️⃣ Configuración Global<br/>~/.claude/settings.json<br/>~/.claude/CLAUDE.md"]
    D --> E["5️⃣ Valores por Defecto<br/>Codificados en el binario de Claude Code"]

    A1["Prioridad más alta<br/>Sobreescribe todo<br/>Uso: automatización, CI/CD"] --> A
    E1["Prioridad más baja<br/>Valores de respaldo<br/>Uso: comportamiento base"] --> E

    style A fill:#E87E2F,color:#fff
    style B fill:#6DB3F2,color:#fff
    style C fill:#6DB3F2,color:#fff
    style D fill:#F5E6D3,color:#333
    style E fill:#B8B8B8,color:#333
    style A1 fill:#B8B8B8,color:#333
    style E1 fill:#B8B8B8,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#34-precedence-rules" "CLI Flags — highest priority"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#33-settings--permissions" "Environment Variables"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#33-settings--permissions" "Project Config"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Global Config"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#34-precedence-rules" "Built-in Defaults"
    click A1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#34-precedence-rules" "Highest priority"
    click E1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#34-precedence-rules" "Lowest priority"
```

<details>
<summary>Versión ASCII</summary>

```
PRIORIDAD (mayor a menor)
═══════════════════════════
1. Flags de CLI         ← --model, --system-prompt
2. Variables de Entorno ← ANTHROPIC_API_KEY
3. Proyecto .claude/    ← settings.json, settings.local.json
4. Global ~/.claude/    ← settings.json, CLAUDE.md
5. Valores por defecto  ← valores de respaldo codificados
```

</details>

> **Fuente**: [Sistema de Configuración](../ultimate-guide.md#configuration) — Línea ~3760

---

### Skills vs. Commands vs. Agents — Cuándo Usar Cada Uno

Tres mecanismos de extensibilidad con diferentes propósitos y compromisos. Elegir la abstracción equivocada lleva a sobre-ingeniería o automatización con capacidad insuficiente.

```mermaid
flowchart LR
    subgraph SKILLS["📦 Skills (.claude/skills/)"]
        S1[Capacidad empaquetada<br/>con recursos]
        S2[Se invoca vía /skillname]
        S3[Portable entre proyectos]
        S4["Usar para: capacidades<br/>reutilizables entre proyectos"]
    end

    subgraph COMMANDS["⚡ Commands (.claude/commands/)"]
        C1[Plantilla o script<br/>simple]
        C2[Slash command del proyecto]
        C3[Solo para el proyecto específico]
        C4["Usar para: automatización<br/>del proyecto, atajos"]
    end

    subgraph AGENTS["🤖 Agents (.claude/agents/)"]
        A1[Agente autónomo completo]
        A2[Su propio set de herramientas y CLAUDE.md]
        A3[Se lanza vía herramienta Task]
        A4["Usar para: tareas<br/>delegadas complejas"]
    end

    Q{¿Qué estás<br/>construyendo?} --> |Funcionalidad reutilizable| SKILLS
    Q --> |Atajo del proyecto| COMMANDS
    Q --> |Sub-tarea compleja| AGENTS

    style S1 fill:#6DB3F2,color:#fff
    style S4 fill:#7BC47F,color:#333
    style C1 fill:#F5E6D3,color:#333
    style C4 fill:#7BC47F,color:#333
    style A1 fill:#E87E2F,color:#fff
    style A4 fill:#7BC47F,color:#333
    style Q fill:#E87E2F,color:#fff

    click S1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#51-understanding-skills" "Skills: Bundled capability"
    click S2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#51-understanding-skills" "Skills: Invoked via /skillname"
    click S3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#51-understanding-skills" "Skills: Portable across projects"
    click S4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#51-understanding-skills" "Skills: Reusable capabilities"
    click C1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#62-creating-custom-commands" "Commands: Simple template"
    click C2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#62-creating-custom-commands" "Commands: Project slash command"
    click C3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#62-creating-custom-commands" "Commands: Project-specific"
    click C4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#62-creating-custom-commands" "Commands: Project automation"
    click A1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#41-what-are-agents" "Agents: Full autonomous"
    click A2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#41-what-are-agents" "Agents: Own tool set"
    click A3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#41-what-are-agents" "Agents: Spawned via Task tool"
    click A4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#41-what-are-agents" "Agents: Complex delegated tasks"
    click Q href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#41-what-are-agents" "What are you building?"
```

<details>
<summary>Versión ASCII</summary>

```
                    Skills              Commands           Agents
Ubicación:     .claude/skills/     .claude/commands/  .claude/agents/
Activador:     /skillname          /commandname       Herramienta Task
Alcance:       Entre proyectos     Este proyecto      Cualquier contexto
Complejidad:   Media (empaquetado) Baja (plantilla)   Alta (autónomo)
Usar cuando:   Capacid. reutiliz.  Atajos rápidos     Tareas complejas
```

</details>

> **Fuente**: [Sistema de Extensibilidad](../ultimate-guide.md#extensibility) — Línea ~4495, ~5025, ~3900

---

### Ciclo de Vida del Agente y Aislamiento de Alcance

Los sub-agentes se ejecutan en completo aislamiento del padre. Reciben una copia del contexto pero no comparten estado. Entender esto previene la confusión de "¿por qué mi sub-agente no puede ver X?".

```mermaid
sequenceDiagram
    participant P as Claude Padre
    participant T as Herramienta Task
    participant S as Sub-Agente
    participant FS as Sistema de Archivos

    P->>T: Task(prompt, tools_allowed)
    T->>S: Crear nueva instancia de Claude
    Note over S: Recibe: prompt + permisos de herramientas<br/>NO recibe: conversación del padre

    S->>FS: Leer archivos (si fue otorgado)
    S->>FS: Editar archivos (si fue otorgado)
    S->>S: Razonamiento independiente

    Note over S,FS: Ejecución completamente aislada
    Note over S: Sin acceso al estado del padre

    S->>T: Retorna: solo resultado en texto
    T->>P: Cadena de resultado
    P->>P: Continúa con el resultado

    Note over P,T: El padre solo ve el texto final<br/>Sin efectos secundarios filtrados de vuelta
```

<details>
<summary>Versión ASCII</summary>

```
Padre ──Task(prompt, herramientas)──► Sub-Agente
                                         │
                                    [ejecución aislada]
                                    - leer archivos
                                    - editar archivos
                                    - bash (si está permitido)
                                         │
Padre ◄───── resultado en texto ─────────┘
(sin compartir estado, sin efectos secundarios de vuelta)
```

</details>

> **Fuente**: [Sub-Agentes](../ultimate-guide.md#sub-agents) — Línea ~3900

---

### Pipeline de Eventos de Hooks

Los hooks te permiten ejecutar código personalizado en puntos clave del ciclo de vida de Claude Code — para escaneo de seguridad, registro, cumplimiento o notificaciones. El orden de ejecución importa.

```mermaid
flowchart TD
    INIT([La sesión inicia]) -.->|v2.1.69+| INST{Hook InstructionsLoaded}
    INST -.-> A

    A([El usuario envía mensaje]) --> UPS{Hook UserPromptSubmit}
    UPS -->|Exit 0: proceder| B{Hook PreToolUse}
    UPS -->|Exit 2: feedback| A
    B -->|Exit 0: permitir| C[La herramienta se ejecuta]
    B -->|Exit 1: bloquear| D([Herramienta bloqueada<br/>Claude se detiene])
    C --> E{Hook PostToolUse}
    E --> F[Siguiente herramienta o respuesta]
    F --> G{¿Más llamadas a herramientas?}
    G -->|Sí| B
    G -->|No| H([La sesión termina])
    H --> I{Hook Stop / SessionEnd}
    I --> J([Completo])

    K{Hook PreCompact} -.->|Antes de /compact| L[/compact se ejecuta]
    L --> M{Hook PostCompact}

    NOTE["Tipos de hook:<br/>bash (exit 0/1/2)<br/>http (POST JSON → URL, v2.1.63+)"] -.-> B

    style INST fill:#6DB3F2,color:#fff
    style UPS fill:#6DB3F2,color:#fff
    style B fill:#E87E2F,color:#fff
    style D fill:#E85D5D,color:#fff
    style E fill:#E87E2F,color:#fff
    style I fill:#E87E2F,color:#fff
    style K fill:#6DB3F2,color:#fff
    style M fill:#6DB3F2,color:#fff
    style C fill:#7BC47F,color:#333
    style J fill:#7BC47F,color:#333
    style NOTE fill:#F5E6D3,color:#333

    click INIT href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "Session starts"
    click INST href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "InstructionsLoaded Hook — v2.1.69+"
    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "User sends message"
    click UPS href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "UserPromptSubmit Hook"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "PreToolUse Hook"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#2-the-tool-arsenal" "Tool executes"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "Tool blocked"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "PostToolUse Hook"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "Next tool or response"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "More tool calls?"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "Session ends"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "Stop / SessionEnd Hook"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#72-creating-hooks" "Complete"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "PreCompact Hook"
    click L href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "/compact runs"
    click M href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#71-the-event-system" "PostCompact Hook"
```

<details>
<summary>Versión ASCII</summary>

```
La sesión inicia
     │ (Hook InstructionsLoaded — v2.1.69+)
Mensaje del usuario
     │
 UserPromptSubmit ──exit 2──► feedback a Claude (bucle)
     │ exit 0
 PreToolUse ──exit 1──► BLOQUEADO
     │ exit 0
     ▼
La herramienta se ejecuta
     │
PostToolUse
     │
¿Más herramientas? ──sí──► PreToolUse (bucle)
     │ no
La sesión termina
     │
  Hook Stop / SessionEnd
     │
 Completo

Por separado: PreCompact ──► /compact ──► PostCompact

Tipos de hook: bash (exit 0/1/2) | http POST JSON (v2.1.63+)
```

</details>

> **Fuente**: [Sistema de Hooks](../ultimate-guide.md#hooks) — Línea ~5350 | UserPromptSubmit + hooks HTTP: v2.1.63+ | InstructionsLoaded: v2.1.69+
