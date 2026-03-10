---
title: "Claude Code — Diagramas de Contexto y Sesiones"
description: "Zonas de contexto, jerarquía de memoria, gestión de sesiones y patrones de contexto fresco"
tags: [contexto, sesiones, memoria, optimización]
---

# Contexto y Sesiones

Cómo Claude Code gestiona el contexto, la memoria y las sesiones a lo largo de tu trabajo.

---

### Zonas de Gestión de Contexto

Tu ventana de contexto tiene 4 zonas distintas, cada una requiriendo estrategias diferentes. Saber en qué zona estás previene la sobrecarga de contexto y mantiene la calidad de las respuestas durante sesiones largas.

```mermaid
flowchart LR
    subgraph GREEN["🟢 0–50% — Cómodo"]
        G1(Capacidades completas<br/>disponibles)
        G2(Todas las herramientas activas)
        G3(Respuestas enriquecidas)
    end

    subgraph BLUE["🔵 50–75% — Normal"]
        B1(Monitorear uso)
        B2(Considerar /compact<br/>para hilos antiguos)
        B3(Operación normal)
    end

    subgraph ORANGE["🟠 75–85% — Precaución"]
        O1(Sugerir /compact<br/>proactivamente)
        O2(Reducir verbosidad)
        O3(Posponer operaciones<br/>no críticas)
    end

    subgraph RED["🔴 85–100% — Crítico"]
        R1(Auto-compact<br/>se activa al 80%)
        R2(Solo operaciones esenciales)
        R3(Iniciar nueva sesión<br/>para nuevas tareas)
    end

    GREEN --> BLUE --> ORANGE --> RED

    style G1 fill:#7BC47F,color:#333
    style G2 fill:#7BC47F,color:#333
    style G3 fill:#7BC47F,color:#333
    style B1 fill:#6DB3F2,color:#fff
    style B2 fill:#6DB3F2,color:#fff
    style B3 fill:#6DB3F2,color:#fff
    style O1 fill:#E87E2F,color:#fff
    style O2 fill:#E87E2F,color:#fff
    style O3 fill:#E87E2F,color:#fff
    style R1 fill:#E85D5D,color:#fff
    style R2 fill:#E85D5D,color:#fff
    style R3 fill:#E85D5D,color:#fff

    click G1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "0-50%: Full capabilities"
    click G2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "0-50%: All tools active"
    click G3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "0-50%: Rich responses"
    click B1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "50-75%: Monitor usage"
    click B2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "50-75%: Consider /compact"
    click B3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "50-75%: Normal operation"
    click O1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "75-85%: Suggest /compact"
    click O2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "75-85%: Reduce verbosity"
    click O3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "75-85%: Defer non-critical"
    click R1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "85-100%: Auto-compact"
    click R2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "85-100%: Essential ops only"
    click R3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "85-100%: Start new session"
```

<details>
<summary>Versión ASCII</summary>

```
0%──────50%──────75%──85%──100%
│  Verde  │  Azul  │Naranja│Rojo│
│ Acceso  │ Normal │Sugerir│Auto│
│ completo│Monitor.│compact│cmp │
│         │        │Reducir│Esen│
│         │        │verbos.│cial│
```

</details>

> **Fuente**: [Gestión de Contexto](../ultimate-guide.md#context-management) — Línea ~1335

---

### Jerarquía de Memoria — 6 Tipos

Claude Code tiene 6 tipos distintos de memoria con diferentes alcances y persistencia. Saber qué tipo de memoria usar para cada dato es clave para sesiones efectivas.

```mermaid
flowchart TD
    A["🌍 CLAUDE.md Global<br/>~/.claude/CLAUDE.md"] --> B["📁 CLAUDE.md del Proyecto<br/>/project-root/CLAUDE.md"]
    B --> C["📂 CLAUDE.md de Subdirectorio<br/>/src/CLAUDE.md, /tests/CLAUDE.md"]
    C --> AM["🧠 Auto-Memory Nativa<br/>~/.claude/projects/*/memory/MEMORY.md<br/>v2.1.59+"]
    AM --> D["💬 Contexto en Conversación<br/>Mensajes + resultados de herramientas de esta sesión"]
    D --> E["⚡ Estado Efímero<br/>Estado del servidor MCP, caché de herramientas"]

    A1["Alcance: TODOS los proyectos<br/>Persiste: Siempre<br/>Uso: Preferencias globales, API keys"] --> A
    B1["Alcance: Este proyecto<br/>Persiste: Siempre<br/>Uso: Convenciones del proyecto"] --> B
    C1["Alcance: Este directorio<br/>Persiste: Siempre<br/>Uso: Reglas específicas del módulo"] --> C
    AM1["Alcance: Por proyecto<br/>Persiste: Entre sesiones<br/>Uso: Memorias auto-guardadas, /memory"] --> AM
    D1["Alcance: Esta sesión<br/>Persiste: Solo la sesión<br/>Uso: Contexto de la tarea"] --> D
    E1["Alcance: Esta sesión<br/>Persiste: Solo la sesión<br/>Uso: Resultados calculados"] --> E

    style A fill:#E87E2F,color:#fff
    style B fill:#6DB3F2,color:#fff
    style C fill:#6DB3F2,color:#fff
    style AM fill:#7BC47F,color:#333
    style D fill:#F5E6D3,color:#333
    style E fill:#B8B8B8,color:#333
    style A1 fill:#B8B8B8,color:#333
    style B1 fill:#B8B8B8,color:#333
    style C1 fill:#B8B8B8,color:#333
    style AM1 fill:#B8B8B8,color:#333
    style D1 fill:#B8B8B8,color:#333
    style E1 fill:#B8B8B8,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Global CLAUDE.md"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Project CLAUDE.md"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Subdirectory CLAUDE.md"
    click AM href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Auto-Memory Native"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "In-Conversation Context"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#3-context-management-internals" "Ephemeral State"
    click A1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Global scope — always persists"
    click B1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Project scope — always persists"
    click C1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Directory scope — always persists"
    click AM1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Cross-session auto-memory"
    click D1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Session scope only"
    click E1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/architecture.md#3-context-management-internals" "Session scope only"
```

<details>
<summary>Versión ASCII</summary>

```
PERMANENTE ──────────────────────────────── SOLO SESIÓN

~/.claude/CLAUDE.md              Contexto en conversación
      │                                      │
/project/CLAUDE.md               Estado efímero MCP
      │
/subdir/CLAUDE.md
      │
Auto-Memory (MEMORY.md)  ← entre sesiones, por proyecto

Superior = alcance más amplio, persiste siempre
Inferior = alcance más estrecho, sobrevive reinicios
Auto-Memory = persiste entre sesiones, por proyecto
```

</details>

> **Fuente**: [Sistema de Memoria](../ultimate-guide.md#memory-system) — Línea ~3160 y ~3986 | Auto-Memory: v2.1.59+ (v3.30.0)

---

### Continuidad de Sesión — Guardar y Reanudar Estado

Las sesiones no persisten automáticamente el contexto entre terminales. Este diagrama muestra cómo guardar el estado y reanudarlo en una nueva sesión o terminal, habilitando flujos de trabajo asíncronos.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant CC as Claude Code
    participant CM as CLAUDE.md
    participant NI as Nueva Sesión

    U->>CC: Trabajar en la funcionalidad X
    CC->>CC: Ejecuta tareas, herramientas
    U->>CC: Guardar progreso en CLAUDE.md
    CC->>CM: Escribe: estado de la tarea, decisiones, próximos pasos
    Note over CM: Persiste después de que la sesión termina

    U->>NI: Abrir nueva terminal
    U->>NI: claude (nueva sesión)
    NI->>CM: Carga automática de CLAUDE.md
    CM->>NI: Inyecta: contexto guardado
    NI->>U: Listo — contexto restaurado ✓

    Note over CC,NI: El historial de conversación NO se restaura<br/>Solo el contenido de CLAUDE.md persiste
```

<details>
<summary>Versión ASCII</summary>

```
Sesión 1                     CLAUDE.md         Sesión 2
─────────                    ─────────         ─────────
Trabajar en tarea                │               Abrir terminal
     │                          │                    │
Guardar progreso ──────────► Escribe            Cargar CLAUDE.md
                             estado,           ◄── Auto-inyectado
                             decisiones,
                             próximos pasos
```

</details>

> **Fuente**: [Gestión de Sesiones](../ultimate-guide.md#session-management) — Línea ~9477

---

### Anti-Patrón de Contexto Fresco vs. Mejor Práctica

Las sesiones largas acumulan ruido que degrada la calidad de las respuestas. Este diagrama muestra el patrón de degradación y el enfoque recomendado de "sesiones enfocadas" que mantiene el rendimiento.

```mermaid
flowchart TD
    subgraph BAD["❌ Anti-Patrón: Sesión Monolítica"]
        B1([Iniciar sesión grande]) --> B2(Agregar tarea A)
        B2 --> B3(Agregar tarea B)
        B3 --> B4(Agregar tarea C)
        B4 --> B5{Contexto inflado<br/>>75%}
        B5 --> B6(La calidad de respuesta<br/>se degrada)
        B6 --> B7(Reinicio forzado<br/>pierde todo el contexto)
        style B1 fill:#E85D5D,color:#fff
        style B5 fill:#E85D5D,color:#fff
        style B6 fill:#E85D5D,color:#fff
        style B7 fill:#E85D5D,color:#fff
    end

    subgraph GOOD["✅ Mejor Práctica: Sesiones Enfocadas"]
        G1([Iniciar sesión enfocada]) --> G2(Completar tarea A)
        G2 --> G3{¿Punto de control<br/>natural?}
        G3 -->|Sí| G4(Guardar en CLAUDE.md)
        G4 --> G5([Nueva sesión para tarea B])
        G3 -->|No| G6{¿Contexto >75%?}
        G6 -->|Sí| G7(/compact)
        G7 --> G2
        G6 -->|No| G2
        style G1 fill:#7BC47F,color:#333
        style G4 fill:#7BC47F,color:#333
        style G5 fill:#7BC47F,color:#333
        style G3 fill:#E87E2F,color:#fff
        style G6 fill:#E87E2F,color:#fff
        style G7 fill:#6DB3F2,color:#fff
    end

    click B1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Anti-Pattern: Monolith Session"
    click B2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Add task A"
    click B3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Add task B"
    click B4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Add task C"
    click B5 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Context bloated >75%"
    click B6 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Response quality degrades"
    click B7 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Force-restart — loses context"
    click G1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Best Practice: Focused Sessions"
    click G2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Complete task A"
    click G3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Natural checkpoint?"
    click G4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Save to CLAUDE.md"
    click G5 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "New session for task B"
    click G6 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "Context >75%?"
    click G7 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#22-context-management" "/compact"
```

<details>
<summary>Versión ASCII</summary>

```
MALO: Una sesión gigante
Tarea A → Tarea B → Tarea C → Contexto inflado → Baja calidad → Reiniciar → ¡Perdido!

BUENO: Sesiones enfocadas
Tarea A ──► ¿Punto de control? ──Sí──► Guardar CLAUDE.md ──► Nueva sesión para B
             │
             No
             │
           ¿Contexto >75%? ──Sí──► /compact ──► Continuar
             │
             No
             │
           Continuar tarea
```

</details>

> **Fuente**: [Mejores Prácticas de Contexto](../ultimate-guide.md#context-best-practices) — Línea ~1525
