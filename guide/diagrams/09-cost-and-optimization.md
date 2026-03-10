---
title: "Claude Code — Diagramas de Costos y Optimización"
description: "Selección de modelo, optimización de costos, niveles de suscripción, estrategias de reducción de tokens"
tags: [costos, optimización, modelos, tokens, suscripción]
---

# Costos y Optimización

Cómo obtener el máximo valor de Claude Code mientras controlas el consumo de tokens y los costos.

---

### Flujo de Decisión de Selección de Modelo

No todas las tareas necesitan el modelo más potente. Usar el modelo correcto para la tarea correcta reduce los costos 5-10x sin sacrificar calidad.

> **Este diagrama asume un presupuesto sin restricciones (Max/API).** En planes más ajustados (Pro, Teams Standard), aplica el modificador de presupuesto a continuación.

```mermaid
flowchart TD
    A([Tarea a completar]) --> B{¿Complejidad de la tarea?}

    B -->|Simple| C["Tareas simples:<br/>corrección de typos, renombramientos,<br/>formato, traducciones"]
    C --> D([Haiku 4.5<br/>💰 Más económico, más rápido<br/>~$0.80/MTok entrada])

    B -->|Estándar| E["Tareas estándar:<br/>implementación de funcionalidades,<br/>corrección de bugs, refactorización"]
    E --> F([Sonnet 4.5/4.6<br/>💰💰 Equilibrado<br/>~$3/MTok entrada])

    B -->|Compleja| G{¿Necesita razonamiento<br/>profundo?}
    G -->|Sí| H["Tareas complejas:<br/>decisiones de arquitectura,<br/>revisión de seguridad,<br/>análisis multi-archivo"]
    H --> I([Opus 4.6 / Sonnet + --think-hard<br/>💰💰💰 Más capaz<br/>~$15/MTok entrada])

    G -->|No: solo grande| J["Tareas grandes pero claras:<br/>refactorizaciones grandes,<br/>generación de docs"]
    J --> F

    style A fill:#F5E6D3,color:#333
    style B fill:#E87E2F,color:#fff
    style G fill:#E87E2F,color:#fff
    style D fill:#7BC47F,color:#333
    style F fill:#6DB3F2,color:#fff
    style I fill:#E87E2F,color:#fff
    style C fill:#B8B8B8,color:#333
    style E fill:#B8B8B8,color:#333
    style H fill:#B8B8B8,color:#333
    style J fill:#B8B8B8,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Task to complete"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Task complexity?"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Simple tasks"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Haiku 4.5"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Standard tasks"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Sonnet 4.5/4.6"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Needs deep reasoning?"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Complex tasks"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Opus 4.6 / Sonnet + --think-hard"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Large but clear tasks"
```

**Modificador de presupuesto** — En planes con restricciones, baja un nivel por fase:

| Plan | Fase de planificación | Fase de implementación |
|------|----------------------|----------------------|
| **Max / API sin restricciones** | Opus | Sonnet |
| **Pro / Teams Standard** | Sonnet | Haiku (tareas mecánicas) |
| **API presupuesto ajustado** | Sonnet | Haiku |

> *Patrón de la comunidad (Teams Standard $25/mes): Sonnet para Plan → Haiku para Implementación. Misma calidad de resultado en tareas mecánicas a una fracción del costo.*

<details>
<summary>Versión ASCII</summary>

```
¿Complejidad de la tarea?
├─ Simple (typos, formato, renombrar) → Haiku 4.5    ($  — ~5x más económico)
├─ Estándar (funcionalidades, bugs)   → Sonnet 4.5/4.6 ($$ — equilibrado)
└─ Compleja (arquitectura, seguridad)
   ├─ ¿Necesita razonamiento profundo? → Opus 4.6      ($$$ — más capaz)
   └─ ¿Solo grande/clara?              → Sonnet 4.6    ($$ — lo maneja)

Modificador de presupuesto (bajar un nivel en planes restringidos):
  Max/API    → Opus plan, Sonnet impl
  Pro/Teams  → Sonnet plan, Haiku impl (tareas mecánicas)
```

</details>

> **Fuente**: [Selección de Modelo](../ultimate-guide.md#model-selection) — Línea ~2634

---

### Árbol de Decisión de Optimización de Costos

Los costos altos de tokens generalmente se pueden arreglar. Este árbol sistemático identifica la causa raíz y apunta a la corrección correcta para cada patrón de desperdicio.

```mermaid
flowchart TD
    A([¿Costos altos de tokens?]) --> B{¿Contexto<br/>muy grande?}
    B -->|Sí| C(Usar /compact<br/>o iniciar sesión nueva)
    C --> Z([Ahorra 40-60%<br/>por sesión])

    B -->|No| D{¿Respuestas<br/>muy extensas?}
    D -->|Sí| E(Agregar instrucción en CLAUDE.md:<br/>'Sé conciso, evita explicaciones')
    E --> Z2([Ahorra 20-30%])

    D -->|No| F{¿Re-explicando<br/>contexto repetidamente?}
    F -->|Sí| G(Mover contexto repetido<br/>a CLAUDE.md)
    G --> Z3([Ahorra 15-25%])

    F -->|No| H{¿Usando el modelo<br/>equivocado para la tarea?}
    H -->|Sí| I(Usar Haiku para tareas simples<br/>Ver árbol de selección de modelo)
    I --> Z4([Ahorra 50-90%<br/>en tareas simples])

    H -->|No| J{¿Servidor MCP<br/>con salida ruidosa?}
    J -->|Sí| K(Revisar verbosidad del MCP<br/>Filtrar salida de herramientas)
    K --> Z5([Ahorra 10-20%])

    J -->|No| L([Costo base<br/>aceptable])

    style A fill:#F5E6D3,color:#333
    style B fill:#E87E2F,color:#fff
    style D fill:#E87E2F,color:#fff
    style F fill:#E87E2F,color:#fff
    style H fill:#E87E2F,color:#fff
    style J fill:#E87E2F,color:#fff
    style Z fill:#7BC47F,color:#333
    style Z2 fill:#7BC47F,color:#333
    style Z3 fill:#7BC47F,color:#333
    style Z4 fill:#7BC47F,color:#333
    style Z5 fill:#7BC47F,color:#333
    style L fill:#B8B8B8,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "High token costs?"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Context too large?"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Use /compact or start fresh"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Verbose responses?"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Add CLAUDE.md instruction"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Re-explaining context?"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Move context to CLAUDE.md"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Wrong model?"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Use Haiku for simple tasks"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Noisy MCP output?"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Review MCP verbosity"
    click L href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Baseline cost acceptable"
    click Z href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Saves 40-60%"
    click Z2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Saves 20-30%"
    click Z3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Saves 15-25%"
    click Z4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Saves 50-90%"
    click Z5 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Saves 10-20%"
```

<details>
<summary>Versión ASCII</summary>

```
¿Costos altos?
├─ ¿Contexto muy grande?       → /compact o nueva sesión      (40-60% ahorro)
├─ ¿Respuestas muy extensas?   → CLAUDE.md: sé conciso        (20-30% ahorro)
├─ ¿Repitiendo contexto?       → Mover a CLAUDE.md            (15-25% ahorro)
├─ ¿Modelo equivocado?         → Usar Haiku para tareas simples (50-90% ahorro)
├─ ¿Salida MCP ruidosa?        → Filtrar salida de herramientas (10-20% ahorro)
└─ ¿Ninguno de los anteriores? → Costo base, aceptable
```

</details>

> **Fuente**: [Optimización de Costos](../ultimate-guide.md#cost-optimization) — Línea ~8878

---

### Niveles de Suscripción — Qué Desbloquea Cada Uno

Los diferentes niveles desbloquean diferentes capacidades de Claude Code. Conocer los límites te ayuda a planificar el uso y justificar mejoras de plan.

```mermaid
flowchart LR
    subgraph FREE["Nivel Gratuito"]
        F1[Solo Claude.ai web]
        F2[Mensajes limitados/día]
        F3[❌ Sin Claude Code CLI]
        F4[❌ Sin sesiones paralelas]
    end

    subgraph PRO["Pro ($20/mes)"]
        P1[Claude Code CLI ✓]
        P2[Uso limitado<br/>~1x base]
        P3[Proyectos personales]
        P4[❌ Sin sesiones paralelas<br/>por defecto]
    end

    subgraph MAX["Max ($100-200/mes)"]
        M1[Claude Code CLI ✓]
        M2[5x-20x más uso]
        M3[Sesiones paralelas ✓]
        M4[Acceso prioritario ✓]
    end

    subgraph TEAM["Team / Enterprise"]
        T1[Precio por puesto]
        T2[Controles de admin ✓]
        T3[Analíticas de uso ✓]
        T4[SSO + cumplimiento ✓]
        T5[Logs de auditoría ✓]
    end

    style F3 fill:#E85D5D,color:#fff
    style F4 fill:#E85D5D,color:#fff
    style P4 fill:#E87E2F,color:#fff
    style P1 fill:#7BC47F,color:#333
    style M1 fill:#7BC47F,color:#333
    style M2 fill:#7BC47F,color:#333
    style M3 fill:#7BC47F,color:#333
    style M4 fill:#7BC47F,color:#333
    style T1 fill:#6DB3F2,color:#fff
    style T2 fill:#6DB3F2,color:#fff
    style T3 fill:#6DB3F2,color:#fff
    style T4 fill:#6DB3F2,color:#fff
    style T5 fill:#6DB3F2,color:#fff

    click F1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Free: Claude.ai web only"
    click F2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Free: Limited messages"
    click F3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Free: No CLI"
    click F4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Free: No parallel sessions"
    click P1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Pro: Claude Code CLI"
    click P2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Pro: Limited usage"
    click P3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Pro: Personal projects"
    click P4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Pro: No parallel sessions"
    click M1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Max: Claude Code CLI"
    click M2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Max: 5x-20x usage"
    click M3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Max: Parallel sessions"
    click M4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Max: Priority access"
    click T1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Team: Per-seat pricing"
    click T2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Team: Admin controls"
    click T3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Team: Usage analytics"
    click T4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Team: SSO + compliance"
    click T5 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Team: Audit logs"
```

<details>
<summary>Versión ASCII</summary>

```
GRATUITO     PRO ($20)        MAX ($100-200)   TEAM/Enterprise
────────     ─────────        ──────────────   ───────────────
Solo web     CLI ✓            CLI ✓            Por puesto
Msgs. limit. Uso limitado     5-20x uso        Controles admin
Sin CLI      Uso personal     Paralelo ✓       Analíticas
             Sin paralelo     Prioritario ✓    SSO + cumplimiento
```

</details>

> **Fuente**: [Niveles de Suscripción](../ultimate-guide.md#subscription-tiers) — Línea ~1933

---

### Pipeline de Estrategias de Reducción de Tokens

Múltiples estrategias se acumulan para ahorros de tokens acumulativos. Aplícalas en orden desde el mayor impacto hasta el menor esfuerzo.

```mermaid
flowchart LR
    BASE([Base:<br/>100% tokens]) --> RTK

    subgraph RTK["Estrategia 1: RTK Proxy"]
        R1[Salida CLI cruda<br/>→ salida filtrada]
        R2["git status, cargo test,<br/>pnpm list → comprimido"]
        R3[Ahorra 60-90%<br/>en comandos CLI]
    end

    RTK --> COMP

    subgraph COMP["Estrategia 2: /compact"]
        C1[Conversación larga<br/>→ resumida]
        C2[Conservar decisiones,<br/>eliminar razonamiento extenso]
        C3[Ahorra 40-60%<br/>en puntos de control]
    end

    COMP --> CLAUDE_MD

    subgraph CLAUDE_MD["Estrategia 3: CLAUDE.md"]
        CM1[Contexto repetido<br/>→ instrucciones persistentes]
        CM2[Sin re-explicar<br/>convenciones del proyecto]
        CM3[Ahorra 15-25%<br/>por sesión]
    end

    CLAUDE_MD --> MODEL

    subgraph MODEL["Estrategia 4: Selección de Modelo"]
        MO1[Haiku para tareas simples<br/>en lugar de Sonnet]
        MO2[Misma calidad de resultado<br/>a fracción del costo]
        MO3[Ahorra 50-90%<br/>en tareas simples]
    end

    MODEL --> RESULT([Optimizado:<br/>10-20% de la base<br/>para uso típico])

    style BASE fill:#E85D5D,color:#fff
    style R3 fill:#7BC47F,color:#333
    style C3 fill:#7BC47F,color:#333
    style CM3 fill:#7BC47F,color:#333
    style MO3 fill:#7BC47F,color:#333
    style RESULT fill:#7BC47F,color:#333

    click BASE href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Baseline: 100% tokens"
    click R1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Raw CLI output filtered"
    click R2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "RTK commands"
    click R3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Saves 60-90% on CLI"
    click C1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Long conversation summarized"
    click C2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Keep decisions"
    click C3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Saves 40-60% at checkpoint"
    click CM1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "Repeated context persistent"
    click CM2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#31-memory-files-claudemd" "No re-explaining conventions"
    click CM3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Saves 15-25% per session"
    click MO1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Haiku for simple tasks"
    click MO2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Same quality at lower cost"
    click MO3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#25-model-selection--thinking-guide" "Saves 50-90% on simple"
    click RESULT href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#913-cost-optimization-strategies" "Optimized: 10-20% of baseline"
```

<details>
<summary>Versión ASCII</summary>

```
100% base
    │
RTK proxy (compresión de salida CLI)       → -60-90% en ops CLI
    │
/compact (resumen de conversación)          → -40-60% en punto de control
    │
CLAUDE.md (evitar contexto repetido)        → -15-25% por sesión
    │
Selección de modelo (Haiku para simples)    → -50-90% en tareas simples
    │
~10-20% de la base para uso típico
```

</details>

> **Fuente**: [Optimización de Tokens](../ultimate-guide.md#token-optimization) — Línea ~13355
