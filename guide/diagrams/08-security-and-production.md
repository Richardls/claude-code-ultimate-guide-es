---
title: "Claude Code — Diagramas de Seguridad y Producción"
description: "Defensa en 3 capas, decisión de sandbox, paradoja de verificación, pipeline CI/CD"
tags: [seguridad, producción, sandbox, ci-cd, defensa]
---

# Seguridad y Producción

Patrones para ejecutar Claude Code de forma segura en entornos sensibles y de producción.

---

### Modelo de Defensa en 3 Capas de Seguridad

Defensa en profundidad para Claude Code: la prevención detiene la mayoría de las amenazas, la detección atrapa lo que se filtra, y la respuesta limita el radio de impacto. Ninguna capa por sí sola es suficiente.

```mermaid
flowchart LR
    THREAT([Amenaza / Ataque]) --> L1

    subgraph L1["🛡️ Capa 1: Prevención"]
        P1[Verificación de servidores MCP<br/>leer código fuente antes de instalar]
        P2[Restricciones en CLAUDE.md<br/>definir acciones prohibidas]
        P3[.claudeignore<br/>ocultar archivos sensibles]
        P4[Permisos mínimos<br/>bypassPermissions solo en CI]
    end

    subgraph L2["🔍 Capa 2: Detección"]
        D1[Hooks PreToolUse<br/>registrar todas las llamadas a herramientas]
        D2[Logs de auditoría<br/>historial completo]
        D3[Alertas de anomalías<br/>acceso inesperado a archivos]
    end

    subgraph L3["🔒 Capa 3: Respuesta"]
        R1[Aislamiento con sandbox<br/>Docker / Firecracker]
        R2[Puertas de permisos<br/>aprobación humana en riesgo]
        R3[Capacidad de rollback<br/>git revert, respaldos]
    end

    L1 -->|Evadida| L2
    L2 -->|Evadida| L3
    L3 --> BLOCKED([Amenaza contenida])

    style THREAT fill:#E85D5D,color:#fff
    style P1 fill:#7BC47F,color:#333
    style P2 fill:#7BC47F,color:#333
    style P3 fill:#7BC47F,color:#333
    style P4 fill:#7BC47F,color:#333
    style D1 fill:#6DB3F2,color:#fff
    style D2 fill:#6DB3F2,color:#fff
    style D3 fill:#6DB3F2,color:#fff
    style R1 fill:#E87E2F,color:#fff
    style R2 fill:#E87E2F,color:#fff
    style R3 fill:#E87E2F,color:#fff
    style BLOCKED fill:#7BC47F,color:#333

    click THREAT href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md" "Threat / Attack"
    click P1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-1-prevention-before-you-start" "MCP server vetting"
    click P2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-1-prevention-before-you-start" "CLAUDE.md restrictions"
    click P3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-1-prevention-before-you-start" ".claudeignore"
    click P4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-1-prevention-before-you-start" "Minimal permissions"
    click D1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-2-detection-while-you-work" "PreToolUse hooks"
    click D2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-2-detection-while-you-work" "Audit logs"
    click D3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-2-detection-while-you-work" "Anomaly alerts"
    click R1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-3-response-when-things-go-wrong" "Sandbox isolation"
    click R2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-3-response-when-things-go-wrong" "Permission gates"
    click R3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md#part-3-response-when-things-go-wrong" "Rollback capability"
    click BLOCKED href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/security-hardening.md" "Threat contained"
```

<details>
<summary>Versión ASCII</summary>

```
Amenaza
  │
Capa 1: PREVENCIÓN
  - Verificación MCP + restricciones CLAUDE.md + .claudeignore
  │ (evadida) →
Capa 2: DETECCIÓN
  - Registro de hooks + logs de auditoría + alertas de anomalías
  │ (evadida) →
Capa 3: RESPUESTA
  - Sandbox + puertas de permisos + rollback
  │
Contenida
```

</details>

> **Fuente**: [Endurecimiento de Seguridad](../security-hardening.md) — Guía completa

---

### Árbol de Decisión de Sandbox

El sandbox agrega sobrecarga. Usa este árbol para decidir cuándo es obligatorio, recomendado u opcional para tu situación.

```mermaid
flowchart TD
    A([Usando Claude Code]) --> B{¿Ejecutándose en<br/>servidor de producción?}
    B -->|Sí| C([SIEMPRE usar sandbox<br/>Docker / Firecracker])
    B -->|No| D{¿Ejecutando código<br/>no confiable o MCP desconocido?}

    D -->|Sí| E{¿Qué plataforma?}
    E -->|macOS| F([macOS Sandbox<br/>integrado, gratuito])
    E -->|Linux| G([Docker sandbox<br/>recomendado])
    E -->|CI/CD| H([Contenedor efímero<br/>mejor práctica])

    D -->|No| I{¿Proyecto personal,<br/>código conocido?}
    I -->|Sí| J{¿Cómodo con los<br/>permisos por defecto?}
    J -->|Sí| K([Modo default<br/>sandbox opcional])
    J -->|No| L([Modo acceptEdits<br/>revisión manual de archivos])

    I -->|No / No estoy seguro| M([Sandbox recomendado<br/>pecar de precavido])

    NOTE["Regla general:<br/>Si tienes dudas → usa sandbox<br/>Costo: bajo. Riesgo sin él: alto."] --> A

    style C fill:#E85D5D,color:#fff
    style F fill:#7BC47F,color:#333
    style G fill:#7BC47F,color:#333
    style H fill:#7BC47F,color:#333
    style K fill:#7BC47F,color:#333
    style L fill:#6DB3F2,color:#fff
    style M fill:#E87E2F,color:#fff
    style B fill:#E87E2F,color:#fff
    style D fill:#E87E2F,color:#fff
    style E fill:#E87E2F,color:#fff
    style I fill:#E87E2F,color:#fff
    style J fill:#E87E2F,color:#fff
    style NOTE fill:#F5E6D3,color:#333

    click A href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Using Claude Code"
    click B href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Running on production server?"
    click C href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "ALWAYS sandbox"
    click D href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Executing untrusted code?"
    click E href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "What platform?"
    click F href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "macOS Sandbox"
    click G href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Docker sandbox"
    click H href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Ephemeral container"
    click I href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Personal project?"
    click J href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Comfortable with defaults?"
    click K href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Default mode"
    click L href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "acceptEdits mode"
    click M href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Sandbox recommended"
    click NOTE href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/sandbox-native.md" "Rule of thumb"
```

<details>
<summary>Versión ASCII</summary>

```
¿Servidor de producción? → SÍ → SIEMPRE sandbox (Docker/Firecracker)
     │ No
¿Código no confiable o MCP desconocido?
  ├─ Sí → macOS sandbox / Docker / contenedor efímero
  └─ No  → ¿Proyecto personal con código conocido?
            ├─ Sí → Default o acceptEdits (sandbox opcional)
            └─ No  → Sandbox recomendado

Regla: Si tienes dudas, usa sandbox.
```

</details>

> **Fuente**: [Sandbox Nativo](../sandbox-native.md) — Línea ~512

---

### La Paradoja de Verificación

Pedirle a Claude que verifique su propio trabajo es circular. El mismo modelo que produjo el bug frecuentemente lo pasará por alto durante la revisión. Este anti-patrón causa incidentes en producción.

```mermaid
flowchart TD
    subgraph BAD["❌ Anti-Patrón: Verificación Circular"]
        BA([Claude escribe código]) --> BB(Preguntar a Claude:<br/>'¿Esto es correcto?')
        BB --> BC{Claude dice:<br/>'¡Sí, se ve bien!'}
        BC -->|Deploy| BD([Bug en producción])
        BC --> BE["Por qué falla:<br/>Mismo modelo<br/>Mismos sesgos de entrenamiento<br/>Mismos puntos ciegos"]
        style BA fill:#E85D5D,color:#fff
        style BD fill:#E85D5D,color:#fff
        style BE fill:#E85D5D,color:#fff
        style BC fill:#E87E2F,color:#fff
    end

    subgraph GOOD["✅ Mejor Práctica: Verificación Independiente"]
        GA([Claude escribe código]) --> GB(Humano revisa<br/>secciones críticas)
        GA --> GC(Suite de tests automatizada<br/>ejecuta de forma independiente)
        GA --> GD(Herramienta diferente valida<br/>Semgrep, ESLint, etc.)
        GB & GC & GD --> GE{¿Todas las<br/>verificaciones pasan?}
        GE -->|Sí| GF([Seguro para deploy])
        GE -->|No| GG([Corregir antes de deploy])
        style GA fill:#7BC47F,color:#333
        style GB fill:#7BC47F,color:#333
        style GC fill:#7BC47F,color:#333
        style GD fill:#7BC47F,color:#333
        style GF fill:#7BC47F,color:#333
        style GE fill:#E87E2F,color:#fff
        style GG fill:#6DB3F2,color:#fff
    end

    click BA href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Claude writes code (anti-pattern)"
    click BB href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Ask Claude to verify"
    click BC href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Claude says looks good"
    click BD href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Bug in production"
    click BE href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Why it fails"
    click GA href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Claude writes code (best practice)"
    click GB href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Human reviews critical sections"
    click GC href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Automated test suite"
    click GD href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Different tool validates"
    click GE href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "All checks pass?"
    click GF href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Safe to deploy"
    click GG href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/production-safety.md" "Fix before deploy"
```

<details>
<summary>Versión ASCII</summary>

```
MALO: Claude escribe → Claude verifica → "Se ve bien" → Deploy → Bug
      (mismo modelo, mismos sesgos, circular)

BUENO: Claude escribe → Humano revisa (secciones críticas)
                      → Tests automatizados (independientes)
                      → Análisis estático (herramienta diferente)
                      → ¿Todo pasa? → Deploy ✓
```

</details>

> **Fuente**: [Seguridad en Producción](../production-safety.md) — Línea ~639

---

### Pipeline de Integración CI/CD

Claude Code puede ejecutarse en modo no interactivo dentro de pipelines CI/CD para revisión automatizada de código, documentación y verificaciones de calidad en cada PR.

```mermaid
flowchart LR
    PR([PR Creado]) --> GH{GitHub Actions<br/>se activa}
    GH --> ENV[Configurar entorno<br/>ANTHROPIC_API_KEY como secret]
    ENV --> CC[claude --print --headless<br/>'Ejecutar verificaciones de calidad']

    CC --> subgraph TASKS["Verificaciones Paralelas"]
        T1[Verificación de lint<br/>ESLint / Prettier]
        T2[Suite de tests<br/>Vitest / Jest]
        T3[Escaneo de seguridad<br/>Semgrep MCP]
        T4[Completitud de docs<br/>verificar exports]
    end

    T1 & T2 & T3 & T4 --> AGG{¿Todas las<br/>verificaciones pasan?}
    AGG -->|Sí| OK([✓ Verificaciones en verde<br/>revisión humana a continuación])
    AGG -->|No| FAIL([✗ Reportar fallos<br/>en el PR])
    FAIL --> FIX([El desarrollador corrige<br/>re-activa CI])
    FIX --> CC

    style PR fill:#F5E6D3,color:#333
    style GH fill:#B8B8B8,color:#333
    style CC fill:#E87E2F,color:#fff
    style T1 fill:#6DB3F2,color:#fff
    style T2 fill:#6DB3F2,color:#fff
    style T3 fill:#6DB3F2,color:#fff
    style T4 fill:#6DB3F2,color:#fff
    style AGG fill:#E87E2F,color:#fff
    style OK fill:#7BC47F,color:#333
    style FAIL fill:#E85D5D,color:#fff
    style FIX fill:#F5E6D3,color:#333

    click PR href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "PR Created"
    click GH href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "GitHub Actions trigger"
    click ENV href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "Set up environment"
    click CC href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "claude --print --headless"
    click T1 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "Lint check"
    click T2 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "Test suite"
    click T3 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "Security scan"
    click T4 href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "Doc completeness"
    click AGG href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "All checks pass?"
    click OK href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "Checks green"
    click FAIL href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "Report failures on PR"
    click FIX href "https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#93-cicd-integration" "Developer fixes"
```

<details>
<summary>Versión ASCII</summary>

```
PR creado → GitHub Actions → configurar ANTHROPIC_API_KEY
                                    │
                          claude --print --headless
                                    │
                    ┌───────────────┼────────────────┐
                   Lint           Tests           Seguridad
                                    │
                          ¿Todo pasa? ──No──► Fallar PR + reportar
                            │ Sí
                          ✓ Verde → revisión humana → merge
```

</details>

> **Fuente**: [Integración CI/CD](../ultimate-guide.md#cicd-integration) — Línea ~6835
