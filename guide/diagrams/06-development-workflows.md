---
title: "Claude Code — Diagramas de Flujos de Trabajo de Desarrollo"
description: "Ciclo TDD, pipeline spec-first, flujo de trabajo con plan, ciclo de refinamiento iterativo"
tags: [flujos-de-trabajo, tdd, spec-first, plan-driven, iterativo]
---

# Flujos de Trabajo de Desarrollo

Patrones probados para estructurar sesiones de desarrollo asistido por IA.

---

### TDD Red-Green-Refactor con Claude

Desarrollo Guiado por Tests adaptado para Claude Code: escribe primero el test que falla, luego pide a Claude que implemente solo lo necesario para pasarlo. Esto previene la sobre-ingeniería y asegura que los tests realmente verifiquen el comportamiento.

```mermaid
flowchart TD
    A([Inicio: Se necesita nueva funcionalidad]) --> B(Escribir test que falle<br/>con el humano)
    B --> C(Ejecutar tests)
    C --> D{¿Los tests fallan<br/>como se esperaba?}
    D -->|No: ¡los tests pasan<br/>antes de implementar!| E(Corregir test — es muy débil)
    E --> B
    D -->|Sí: RED ✓| F(Pedir a Claude que implemente<br/>código mínimo para pasar)
    F --> G(Ejecutar tests de nuevo)
    G --> H{¿Pasan los tests?}
    H -->|No| I(Diagnosticar con Claude<br/>corregir implementación)
    I --> G
    H -->|Sí: GREEN ✓| J{¿El código necesita<br/>refactorización?}
    J -->|Sí| K(Refactorizar con Claude)
    K --> L(Ejecutar tests: ¿siguen en verde?)
    L -->|No| I
    L -->|Sí: REFACTOR ✓| M{¿Se necesitan más<br/>funcionalidades?}
    J -->|No| M
    M -->|Sí| B
    M -->|No| N([Funcionalidad completa ✓])

    style B fill:#E85D5D,color:#fff
    style F fill:#E85D5D,color:#fff
    style D fill:#E87E2F,color:#fff
    style H fill:#E87E2F,color:#fff
    style J fill:#E87E2F,color:#fff
    style G fill:#7BC47F,color:#333
    style K fill:#6DB3F2,color:#fff
    style N fill:#7BC47F,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "TDD — New feature"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Write failing test (RED)"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Run tests"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Tests fail as expected?"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Fix test — too weak"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Claude implements minimal code"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Run tests again"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Tests pass? (GREEN)"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Diagnose with Claude"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Code needs refactoring?"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Refactor with Claude"
    click L href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Run tests: still green?"
    click M href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "More features needed?"
    click N href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/tdd-with-claude.md" "Feature complete ✓"
```

<details>
<summary>Versión ASCII</summary>

```
Escribir test que falle (RED)
        │
    Ejecutar tests
        │
  ¿Falla como se esperaba?
  ├─ No  → Corregir test (muy débil)
  └─ Sí  → Pedir a Claude: implementar código mínimo
                │
           Ejecutar tests
                │
           ¿Pasan? (GREEN)
           ├─ No  → Diagnosticar + corregir
           └─ Sí  → ¿Refactorizar?
                    ├─ Sí → Refactorizar (REFACTOR) → re-ejecutar tests
                    └─ No → Siguiente funcionalidad
```

</details>

> **Fuente**: [TDD con Claude](../workflows/tdd-with-claude.md)

---

### Pipeline de Desarrollo Spec-First

Escribe la especificación antes del código. Claude usa la spec como fuente única de verdad — evitando la desviación entre lo que se planificó y lo que se construyó.

```mermaid
flowchart LR
    A([Idea / Requerimiento]) --> B(Escribir spec.md<br/>en lenguaje natural)
    B --> C(Claude revisa la spec<br/>para claridad + completitud)
    C --> D{¿Spec aprobada<br/>por el humano?}
    D -->|No: se encontraron vacíos| E(Refinar spec<br/>abordar vacíos)
    E --> C
    D -->|Sí| F(Generar tests<br/>desde la spec)
    F --> G(Generar implementación<br/>desde spec + tests)
    G --> H(Ejecutar suite de tests)
    H --> I{¿Todos los tests<br/>pasan?}
    I -->|No| J(Claude corrige<br/>la implementación)
    J --> H
    I -->|Sí| K(Revisión humana<br/>spec vs resultado)
    K --> L{¿Coincide con<br/>la spec?}
    L -->|No| M(Actualizar spec<br/>o implementación)
    M --> K
    L -->|Sí| N([Merge ✓])

    style A fill:#F5E6D3,color:#333
    style B fill:#6DB3F2,color:#fff
    style D fill:#E87E2F,color:#fff
    style I fill:#E87E2F,color:#fff
    style L fill:#E87E2F,color:#fff
    style N fill:#7BC47F,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Idea / Requirement"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Write spec.md"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Claude reviews spec"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Spec approved by human?"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Refine spec"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Generate tests from spec"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Generate implementation"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Run test suite"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "All tests pass?"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Claude fixes implementation"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Human review"
    click L href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Matches spec?"
    click M href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Update spec or implementation"
    click N href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/spec-first.md" "Merge ✓"
```

<details>
<summary>Versión ASCII</summary>

```
Idea → Escribir spec.md → Claude revisa
                               │
                         ¿Aprobada? ─No→ Refinar spec
                               │ Sí
                         Generar tests desde la spec
                               │
                         Generar implementación
                               │
                         Ejecutar tests → ¿Pasan? ─No→ Claude corrige
                               │ Sí
                         Revisión humana → ¿Coincide con spec? ─No→ Corregir
                               │ Sí
                             Merge ✓
```

</details>

> **Fuente**: [Desarrollo Spec-First](../workflows/spec-first.md)

---

### Flujo de Trabajo con Plan y Anotaciones

Las tareas complejas se benefician del modo plan: Claude explora el código fuente, propone un plan, tú lo anotas, y luego Claude ejecuta solo lo aprobado. Previene sorpresas en refactorizaciones grandes.

```mermaid
flowchart TD
    A([Tarea compleja asignada]) --> B(Entrar en Modo Plan<br/>Shift+Tab × 2)
    B --> C(Claude explora<br/>la estructura del código)
    C --> D(Claude propone plan<br/>con lista de archivos)
    D --> E(El humano revisa el plan)
    E --> F{¿Plan<br/>aceptable?}
    F -->|No: se encontraron problemas| G(El humano anota el plan<br/>marca correcciones)
    G --> H(Claude revisa el plan)
    H --> E
    F -->|Sí| I(Aprobar plan<br/>Salir del Modo Plan)
    I --> J(Claude ejecuta<br/>paso a paso)
    J --> K(Claude reporta<br/>progreso)
    K --> L{¿Problema<br/>inesperado?}
    L -->|Sí| M(Claude señala el problema<br/>pide orientación)
    M --> F
    L -->|No| N{¿Todos los pasos<br/>completados?}
    N -->|No| J
    N -->|Sí| O([Tarea completada ✓])

    style A fill:#F5E6D3,color:#333
    style B fill:#6DB3F2,color:#fff
    style F fill:#E87E2F,color:#fff
    style L fill:#E87E2F,color:#fff
    style N fill:#E87E2F,color:#fff
    style G fill:#F5E6D3,color:#333
    style O fill:#7BC47F,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Complex task given"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#23-plan-mode" "Enter Plan Mode"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Claude explores codebase"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Claude proposes plan"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Human reviews plan"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Plan acceptable?"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Human annotates plan"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Claude revises plan"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#23-plan-mode" "Approve plan — Exit Plan Mode"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Claude executes step by step"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Claude reports progress"
    click L href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Unexpected issue?"
    click M href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Claude flags issue"
    click N href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "All steps complete?"
    click O href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/plan-driven.md" "Task done ✓"
```

<details>
<summary>Versión ASCII</summary>

```
Tarea compleja
     │
Modo Plan (Shift+Tab×2)
     │
Claude explora el código
     │
Claude propone plan
     │
Humano revisa ──No──► Anotar + Claude revisa ──► re-revisar
     │ Sí
Aprobar + salir del modo plan
     │
Claude ejecuta paso a paso
     │
¿Inesperado? ──Sí──► Señalar + pedir orientación
     │ No
¿Listo? ──No──► continuar
     │ Sí
Completo ✓
```

</details>

> **Fuente**: [Flujo de Trabajo con Plan](../workflows/plan-driven.md)

---

### Ciclo de Refinamiento Iterativo

Los resultados rara vez aciertan al primer intento. Este ciclo te da una forma sistemática de mejorar los resultados mediante feedback específico en lugar de instrucciones vagas como "hazlo mejor".

```mermaid
flowchart TD
    A([Prompt inicial]) --> B(Claude genera resultado)
    B --> C(Evaluar calidad del resultado)
    C --> D{¿Suficientemente<br/>bueno?}
    D -->|Sí| E([Listo ✓])
    D -->|No| F(Identificar problema específico<br/>¿Qué exactamente está mal?)
    F --> G{¿Tipo de problema?}
    G -->|Estilo/tono| H(Agregar: restricciones de estilo)
    G -->|Info faltante| I(Agregar: proporcionar contexto faltante)
    G -->|Enfoque equivocado| J(Agregar: redirigir enfoque)
    G -->|Muy extenso/breve| K(Agregar: restricción de extensión)
    H --> L(Refinar instrucción)
    I --> L
    J --> L
    K --> L
    L --> M(Claude refina el resultado)
    M --> N(Comparar antes/después)
    N --> O{¿Se detectó<br/>mejora?}
    O -->|Sí| C
    O -->|No| P(Se necesita un<br/>enfoque diferente)
    P --> F

    style A fill:#F5E6D3,color:#333
    style D fill:#E87E2F,color:#fff
    style G fill:#E87E2F,color:#fff
    style O fill:#E87E2F,color:#fff
    style E fill:#7BC47F,color:#333
    style L fill:#6DB3F2,color:#fff
    style P fill:#E85D5D,color:#fff

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Initial prompt"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Claude generates output"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Evaluate output quality"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Good enough?"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Done ✓"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Identify specific issue"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Issue type?"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Add style constraints"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Provide missing context"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Redirect approach"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Add length constraint"
    click L href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Refine instruction"
    click M href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Claude refines output"
    click N href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Compare before/after"
    click O href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Improvement detected?"
    click P href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Different approach needed"
```

<details>
<summary>Versión ASCII</summary>

```
Prompt → Resultado → Evaluar → ¿Bueno? ──Sí──► Listo
                                    │ No
                             Identificar problema específico
                                    │
                             ┌──────┴──────────────┐
                            Estilo  Faltante  Equivocado  Extensión
                             └──────┬──────────────┘
                             Refinar instrucción
                                    │
                             Claude refina
                                    │
                             ¿Mejor? ──Sí──► Evaluar de nuevo
                                    │ No
                             Enfoque diferente
```

</details>

> **Fuente**: [Refinamiento Iterativo](../workflows/iterative-refinement.md) — Línea ~347

---

### Fluidez con IA — Caminos de Alta vs Baja Fluidez

Cuando Claude produce un resultado de apariencia pulida, se activa un sesgo cognitivo: cuanto más completo parece el resultado, menos críticamente lo evalúa la mayoría de los usuarios. Esta es la Paradoja del Artefacto, documentada por Anthropic en 9,830 conversaciones. El diagrama muestra qué separa al 30% de usuarios con alta fluidez del 70% que acepta los primeros resultados — y la diferencia medible en calidad de los resultados.

```mermaid
flowchart TD
    A([El usuario envía solicitud a Claude]) --> B(Claude genera resultado<br/>código · archivo · config · plan)
    B --> C["⚠️ Paradoja del Artefacto<br/>Un resultado pulido activa<br/>sesgo cognitivo de aceptación"]

    C -->|"70% de usuarios"| D(Aceptan el primer resultado<br/>sin revisión crítica)
    C -->|"30% de usuarios"| E(Iteran + cuestionan<br/>definen alcance de colaboración)

    D --> D1["Los comportamientos de fluidez caen:<br/>−5.2pp identificación de vacíos<br/>−3.7pp verificación de hechos<br/>−3.1pp cuestionamiento del razonamiento"]
    D1 --> D2([Defectos silenciosos · requerimientos omitidos])

    E --> E1("Cuestionar el resultado:<br/>'¿Qué te faltó?<br/>¿Qué suposiciones hiciste?'")
    E1 --> E2(Identificar vacíos<br/>Refinar con contexto completo)
    E2 --> E3{¿Satisfecho?}
    E3 -->|No — iterar de nuevo| E1
    E3 -->|Sí| E4([Resultado verificado y robusto ✓])

    E4 --> G["Impacto medido:<br/>5.6× más detección de problemas<br/>2.67 vs 1.33 comportamientos promedio<br/>Fuente: Anthropic AI Fluency Index, 2026"]

    style A fill:#F5E6D3,color:#333
    style B fill:#E87E2F,color:#fff
    style C fill:#E85D5D,color:#fff
    style D fill:#E85D5D,color:#fff
    style D1 fill:#E85D5D,color:#fff
    style D2 fill:#E85D5D,color:#fff
    style E fill:#7BC47F,color:#333
    style E1 fill:#6DB3F2,color:#fff
    style E2 fill:#6DB3F2,color:#fff
    style E3 fill:#E87E2F,color:#fff
    style E4 fill:#7BC47F,color:#333
    style G fill:#7BC47F,color:#333

    click A href "https://www.anthropic.com/research/AI-fluency-index" "AI Fluency Index — Anthropic 2026"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#common-pitfalls--best-practices" "Claude generates output"
    click C href "https://www.anthropic.com/research/AI-fluency-index" "Artifact Paradox — Anthropic AI Fluency Index"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#common-pitfalls--best-practices" "Accept without review"
    click D1 href "https://www.anthropic.com/research/AI-fluency-index" "Fluency behaviors drop"
    click D2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#common-pitfalls--best-practices" "Silent defects"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#23-plan-mode" "Iterate and question"
    click E1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#rev-the-engine" "Challenge the output"
    click E2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Identify gaps and refine"
    click E3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Satisfied?"
    click E4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/workflows/iterative-refinement.md" "Verified output"
    click G href "https://www.anthropic.com/research/AI-fluency-index" "Measured impact — AI Fluency Index"
```

<details>
<summary>Versión ASCII</summary>

```
Solicitud del usuario → Resultado de Claude (código · archivo · config · plan)
                        ↓
              ⚠️ Paradoja del Artefacto
          Resultado pulido → sesgo cognitivo
                        ↓
    ┌───────────────────┴──────────────────────┐
70% de usuarios                          30% de usuarios
Aceptan sin revisar                  Iteran + cuestionan
        ↓                                     ↓
Los comportamientos de              Cuestionar: "¿Qué te faltó?
fluidez caen:                            ¿Qué suposiciones hiciste?"
−5.2pp ident. de vacíos                       ↓
−3.7pp verif. de hechos            Identificar vacíos → refinar
−3.1pp cuestionamiento                        ↓
de razonamiento                    ¿Satisfecho? ──No──► iterar
        ↓                                   ↓ Sí
Defectos silenciosos               Resultado verificado ✓
                                            ↓
                               5.6× más detección de problemas
                               2.67 vs 1.33 comportamientos promedio
```

</details>

> **Fuente**: [Anthropic AI Fluency Index](https://www.anthropic.com/research/AI-fluency-index) (Swanson et al., 2026-02-23) — [Sección de la guía: Errores Comunes](../ultimate-guide.md#common-pitfalls--best-practices)
