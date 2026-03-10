---
title: "Claude Code — Diagramas de Patrones Multi-Agente"
description: "Topologías de agentes, worktrees, planificación de instancia dual, escalado horizontal, matriz de decisión"
tags: [multi-agente, patrones, worktrees, orquestación, escalado]
---

# Patrones Multi-Agente

Patrones para coordinar múltiples instancias de Claude en trabajo paralelo y complejo.

---

### Equipos de Agentes — 3 Topologías de Orquestación

Tres topologías probadas para coordinación multi-agente. Elige según la independencia de las tareas, los requisitos de orden y las necesidades de especialización.

```mermaid
flowchart TD
    subgraph ORCH["Patrón 1: Orquestador + Trabajadores"]
        OL[Orquestador Líder] --> OW1[Trabajador 1<br/>Frontend]
        OL --> OW2[Trabajador 2<br/>Backend]
        OL --> OW3[Trabajador 3<br/>Tests]
        OW1 & OW2 & OW3 --> OR([Resultados agregados])
    end

    subgraph PIPE["Patrón 2: Pipeline"]
        PA[Agente A<br/>Requerimientos] --> PB[Agente B<br/>Implementación]
        PB --> PC[Agente C<br/>Revisión]
        PC --> PD([Resultado final])
    end

    subgraph ROUTE["Patrón 3: Router Especialista"]
        RR{Agente Router<br/>analiza la tarea} --> RC[Agente de Código]
        RR --> RT[Agente de Tests]
        RR --> RD[Agente de Docs]
        RC & RT & RD --> RO([Resultado especializado])
    end

    style OL fill:#E87E2F,color:#fff
    style OW1 fill:#6DB3F2,color:#fff
    style OW2 fill:#6DB3F2,color:#fff
    style OW3 fill:#6DB3F2,color:#fff
    style OR fill:#7BC47F,color:#333
    style PA fill:#F5E6D3,color:#333
    style PB fill:#F5E6D3,color:#333
    style PC fill:#F5E6D3,color:#333
    style PD fill:#7BC47F,color:#333
    style RR fill:#E87E2F,color:#fff
    style RC fill:#6DB3F2,color:#fff
    style RT fill:#6DB3F2,color:#fff
    style RD fill:#6DB3F2,color:#fff
    style RO fill:#7BC47F,color:#333

    click OL href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Lead Orchestrator"
    click OW1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Worker: Frontend"
    click OW2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Worker: Backend"
    click OW3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Worker: Tests"
    click OR href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Results aggregated"
    click PA href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Agent A: Requirements"
    click PB href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Agent B: Implementation"
    click PC href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Agent C: Review"
    click PD href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Final output"
    click RR href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Router Agent"
    click RC href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Code Agent"
    click RT href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Test Agent"
    click RD href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Docs Agent"
    click RO href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Specialized result"
```

<details>
<summary>Versión ASCII</summary>

```
ORQUESTADOR + TRABAJADORES:  PIPELINE:               ROUTER:

   Agente Líder              Agente A (requerimientos) Router
  /    |     \                    │                  /  |  \
T1    T2     T3              Agente B (implementar) Cód Test Docs
  \   |     /                    │                  \  |  /
   Agregar                   Agente C (revisar)     Resultado
                                 │
                             Resultado final
```

</details>

> **Fuente**: [Equipos de Agentes](../workflows/agent-teams.md) — Línea ~59

---

### Patrón Multi-Instancia con Git Worktree

Los git worktrees permiten desarrollo verdaderamente paralelo: cada instancia de Claude trabaja en una rama aislada con su propio árbol de trabajo. Sin conflictos, sin mezcla de contexto.

```mermaid
flowchart LR
    MB[(Rama Principal<br/>repositorio git)] --> WA[git worktree add<br/>feature-A]
    MB --> WB[git worktree add<br/>feature-B]
    MB --> WC[git worktree add<br/>bugfix-C]

    WA --> CA[Instancia de Claude 1<br/>/worktrees/feature-A]
    WB --> CB[Instancia de Claude 2<br/>/worktrees/feature-B]
    WC --> CC[Instancia de Claude 3<br/>/worktrees/bugfix-C]

    CA --> CA1([Commits a feature-A])
    CB --> CB1([Commits a feature-B])
    CC --> CC1([Commits a bugfix-C])

    CA1 & CB1 & CC1 --> MERGE([Merge a main<br/>cuando esté listo])

    style MB fill:#E87E2F,color:#fff
    style CA fill:#6DB3F2,color:#fff
    style CB fill:#6DB3F2,color:#fff
    style CC fill:#6DB3F2,color:#fff
    style CA1 fill:#7BC47F,color:#333
    style CB1 fill:#7BC47F,color:#333
    style CC1 fill:#7BC47F,color:#333
    style MERGE fill:#7BC47F,color:#333
    style WA fill:#F5E6D3,color:#333
    style WB fill:#F5E6D3,color:#333
    style WC fill:#F5E6D3,color:#333

    click MB href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Main Branch"
    click WA href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Worktree: feature-A"
    click WB href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Worktree: feature-B"
    click WC href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Worktree: bugfix-C"
    click CA href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Claude Instance 1"
    click CB href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Claude Instance 2"
    click CC href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Claude Instance 3"
    click CA1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Commits to feature-A"
    click CB1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Commits to feature-B"
    click CC1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Commits to bugfix-C"
    click MERGE href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Merge to main"
```

<details>
<summary>Versión ASCII</summary>

```
Repo principal
├── git worktree add feature-A → Claude 1 → commits a feature-A
├── git worktree add feature-B → Claude 2 → commits a feature-B
└── git worktree add bugfix-C  → Claude 3 → commits a bugfix-C

Sin conflictos: árboles de trabajo separados, ramas separadas
Todos hacen merge a main cuando están listos
```

</details>

> **Fuente**: [Git Worktrees](../ultimate-guide.md#git-worktrees) — Línea ~10634

---

### Patrón de Planificación con Instancia Dual (Jon Williams)

Separar la planificación de la ejecución usando dos instancias de Claude previene errores costosos: el Claude planificador no tiene herramientas, así que no puede ejecutar nada accidentalmente durante el análisis.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant PL as Claude Planificador<br/>(sin herramientas)
    participant EX as Claude Ejecutor<br/>(herramientas completas)

    U->>PL: "Planifica cómo refactorizar el módulo de auth"
    Note over PL: Lee docs, analiza requerimientos<br/>Sin riesgo de ejecución — sin herramientas

    PL->>U: Plan detallado:<br/>1. Archivos a cambiar<br/>2. Orden de operaciones<br/>3. Puntos de riesgo<br/>4. Estrategia de rollback

    U->>U: Revisar plan cuidadosamente
    Note over U: Punto de control humano:<br/>aprobar o ajustar

    U->>EX: "Ejecuta este plan: [texto del plan]"
    EX->>EX: Implementa paso a paso
    EX->>U: Actualizaciones de progreso + resultados

    Note over PL,EX: Idea clave: el planificador puede ser<br/>más exhaustivo sin ansiedad de ejecución
```

<details>
<summary>Versión ASCII</summary>

```
Usuario → Planificador (sin herramientas): "Planifica X"
             │
        [análisis seguro, sin riesgo de ejecución]
             │
Planificador → Usuario: plan detallado
             │
El usuario revisa + aprueba
             │
Usuario → Ejecutor (herramientas completas): "Ejecuta: [plan]"
             │
        [implementa con contexto completo]
             │
Ejecutor → Usuario: resultados
```

</details>

> **Fuente**: [Planificación con Instancia Dual](../workflows/dual-instance-planning.md)

---

### Patrón de Escalado Horizontal de Boris Cherny

Cuando las tareas se pueden paralelizar, lanza N instancias de Claude simultáneamente en lugar de ejecutarlas secuencialmente. La aceleración es proporcional a la independencia de las tareas.

```mermaid
flowchart LR
    BT([Tarea Grande:<br/>Refactorizar 50 archivos]) --> DEC{Descomponer<br/>en N sub-tareas}

    DEC --> T1["Sub-tarea 1<br/>Archivos 1-10"]
    DEC --> T2["Sub-tarea 2<br/>Archivos 11-20"]
    DEC --> T3["Sub-tarea 3<br/>Archivos 21-30"]
    DEC --> TN["Sub-tarea N<br/>..."]

    T1 --> CI1[Claude<br/>Instancia 1]
    T2 --> CI2[Claude<br/>Instancia 2]
    T3 --> CI3[Claude<br/>Instancia 3]
    TN --> CIN[Claude<br/>Instancia N]

    CI1 & CI2 & CI3 & CIN --> AGG(Agregar<br/>resultados)
    AGG --> REV([Revisión de integración<br/>~10x más rápido que secuencial])

    style BT fill:#F5E6D3,color:#333
    style DEC fill:#E87E2F,color:#fff
    style CI1 fill:#6DB3F2,color:#fff
    style CI2 fill:#6DB3F2,color:#fff
    style CI3 fill:#6DB3F2,color:#fff
    style CIN fill:#6DB3F2,color:#fff
    style AGG fill:#B8B8B8,color:#333
    style REV fill:#7BC47F,color:#333

    click BT href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Large Task"
    click DEC href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Decompose into subtasks"
    click T1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Subtask 1"
    click T2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Subtask 2"
    click T3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Subtask 3"
    click TN href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Subtask N"
    click CI1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Claude Instance 1"
    click CI2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Claude Instance 2"
    click CI3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Claude Instance 3"
    click CIN href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Claude Instance N"
    click AGG href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Aggregate results"
    click REV href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Integration review"
```

<details>
<summary>Versión ASCII</summary>

```
Tarea grande
     │
Descomponer en N sub-tareas independientes
     │
┌────┼────┐
│    │    │
I1  I2  I3... (paralelo)
│    │    │
└────┼────┘
     │
Agregar → Revisión de integración
(~10x más rápido que secuencial)
```

</details>

> **Fuente**: [Escalado Horizontal](../ultimate-guide.md#horizontal-scaling) — Línea ~9617

---

### Matriz de Decisión Multi-Instancia

No todas las tareas necesitan múltiples instancias. Este árbol de decisión te guía al patrón correcto según las características de la tarea.

```mermaid
flowchart TD
    A([Tarea a completar]) --> B{¿Necesitas múltiples<br/>instancias de Claude?}
    B -->|No| C([Sesión única<br/>Uso estándar])
    B -->|Sí| D{¿Cuántas<br/>instancias?}

    D -->|2-3| E{¿Necesitas aislamiento<br/>de ramas?}
    E -->|Sí| F([Git worktrees<br/>Ramas separadas])
    E -->|No| G([Múltiples terminales<br/>Mismo repo])

    D -->|4+| H{¿Estructura de la tarea?}
    H -->|Tareas independientes| I([Herramienta Task<br/>Sub-agentes en paralelo])
    H -->|Pipeline secuencial| J([Pipeline de agentes<br/>A → B → C])
    H -->|Experiencia mixta| K([Router especialista<br/>Rutear por tipo de tarea])

    B2{¿Necesitas separar<br/>planificación?} --> L([Instancia dual<br/>Planificador + Ejecutor])

    style A fill:#F5E6D3,color:#333
    style B fill:#E87E2F,color:#fff
    style D fill:#E87E2F,color:#fff
    style E fill:#E87E2F,color:#fff
    style H fill:#E87E2F,color:#fff
    style B2 fill:#E87E2F,color:#fff
    style C fill:#B8B8B8,color:#333
    style F fill:#7BC47F,color:#333
    style G fill:#7BC47F,color:#333
    style I fill:#7BC47F,color:#333
    style J fill:#7BC47F,color:#333
    style K fill:#7BC47F,color:#333
    style L fill:#6DB3F2,color:#fff

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Task to complete"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Need multiple instances?"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Single session"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "How many instances?"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Need branch isolation?"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#912-git-best-practices--workflows" "Git worktrees"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Multiple terminals"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#917-scaling-patterns-multi-instance-workflows" "Task structure?"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Task tool sub-agents"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Agent pipeline"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/agent-teams.md" "Specialist router"
    click B2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/dual-instance-planning.md" "Need planning separation?"
    click L href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/dual-instance-planning.md" "Dual-instance: Planner + Executor"
```

<details>
<summary>Versión ASCII</summary>

```
¿Necesitas múltiples instancias?
├─ No → Sesión única
└─ Sí → ¿Cuántas?
         ├─ 2-3 → ¿Necesitas aislamiento de ramas?
         │        ├─ Sí → Git worktrees
         │        └─ No  → Múltiples terminales
         └─ 4+  → ¿Estructura de la tarea?
                  ├─ Independientes → Herramienta Task (sub-agentes paralelos)
                  ├─ Secuencial    → Pipeline de agentes A→B→C
                  └─ Mixta         → Router especialista

Caso especial: ¿Necesitas separar la planificación? → Instancia dual (Planificador + Ejecutor)
```

</details>

> **Fuente**: [Patrones Multi-Instancia](../ultimate-guide.md#multi-instance-patterns) — Línea ~11176
