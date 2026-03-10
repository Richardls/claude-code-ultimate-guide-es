---
title: "Refinamiento Iterativo"
description: "Indica, observa y vuelve a indicar hasta estar satisfecho — el ciclo central del desarrollo asistido por IA"
tags: [workflow, guide, design-patterns]
---

# Refinamiento Iterativo

> **Confianza**: Nivel 2 — Patrón validado observado en muchos usuarios de Claude Code.

Indica, observa, vuelve a indicar hasta estar satisfecho. El ciclo central del desarrollo efectivo asistido por IA.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [El Ciclo](#el-ciclo)
3. [Patrones de Feedback](#patrones-de-feedback)
4. [Ciclos Autónomos](#ciclos-autónomos)
5. [Integración con Claude Code](#integración-con-claude-code)
6. [Flujo de Trabajo de Generación de Scripts](#flujo-de-trabajo-de-generación-de-scripts)
7. [Estrategias de Iteración](#estrategias-de-iteración)
8. [Anti-Patrones](#anti-patrones)
9. [Patrones de la Comunidad y Limitaciones Conocidas](#patrones-de-la-comunidad-y-limitaciones-conocidas)
10. [Ver También](#ver-también)

---

## TL;DR

```
1. Prompt inicial con objetivo claro
2. Claude produce la salida
3. Evalúa contra los criterios
4. Feedback específico: "Cambia X porque Y"
5. Repite hasta terminar
```

Insight clave: **Feedback específico > feedback vago**

---

## El Ciclo

### Paso 1: Prompt Inicial

Comienza con intención y restricciones claras:

```
Create a React component for a user profile card.
- Show avatar, name, bio
- Include edit button
- Use Tailwind CSS
- Mobile-responsive
```

### Paso 2: Evalúa la Salida

Claude produce código. Evalúa:
- ¿Cumple con los requisitos?
- ¿Qué falta?
- ¿Qué está mal?
- ¿Qué podría ser mejor?

### Paso 3: Feedback Específico

Proporciona correcciones dirigidas:

```
Good start. Changes needed:
1. Avatar should be circular, not square
2. Edit button should only show for own profile (add isOwner prop)
3. Bio should truncate after 3 lines with "Show more"
```

### Paso 4: Repite

Continúa hasta estar satisfecho:

```
Better. One more thing:
- Add loading skeleton state for when data is fetching
```

---

## Patrones de Feedback

### Feedback Efectivo

| Patrón | Ejemplo |
|--------|---------|
| **Ubicación específica** | "Línea 23: cambia `===` a `==`" |
| **Acción clara** | "Agrega error boundary alrededor del formulario" |
| **Razón dada** | "Elimina el console.log porque filtra datos del usuario" |
| **Prioridad marcada** | "Crítico: corrige la inyección SQL. Deseable: agrega paginación." |

### Feedback Inefectivo

| Anti-Patrón | Por Qué Falla | Mejor Alternativa |
|-------------|---------------|-------------------|
| "Hazlo mejor" | Sin dirección | "Mejora la legibilidad extrayendo la lógica de validación" |
| "Esto está mal" | Sin detalles | "El formato de fecha debería ser ISO 8601, no Unix timestamp" |
| "No me gusta" | Subjetivo | "Usa componentes funcionales en lugar de componentes de clase" |
| "Corrige los bugs" | Muy vago | "Corrige: 1) null check en línea 12, 2) error off-by-one en el loop" |

---

## Ciclos Autónomos

Claude puede auto-iterar con criterios de finalización claros.

### El Patrón Ralph Wiggum

Nombrado en honor al patrón de ciclo de auto-mejora:

```
Keep improving the code quality until:
1. All tests pass
2. No TypeScript errors
3. ESLint shows zero warnings

After each iteration, run the checks and fix any issues.
Stop when all criteria are met.
```

### Ejemplos de Criterios de Finalización

```
Iterate until:
- Response time < 100ms for 95th percentile
- Test coverage > 80%
- All accessibility checks pass
- Bundle size < 200KB
```

### Límites de Iteración

Siempre establece límites para prevenir ciclos infinitos:

```
Improve the algorithm performance.
Maximum 5 iterations.
Stop early if improvement < 5% between iterations.
```

---

## Integración con Claude Code

### Con Task Tool

Rastrea las iteraciones de refinamiento usando `TaskCreate` y `TaskUpdate`:

```
TaskCreate: "Implement initial version"
TaskCreate: "Fix: handle empty arrays"
TaskCreate: "Fix: add input validation"
TaskCreate: "Optimization: memoize expensive calculations"
# Marca como completadas a medida que avanzas con TaskUpdate
```

### Con Hooks

Auto-valida después de cada cambio usando hooks de Claude Code (configurados vía el comando `/hooks` o `settings.json`). Por ejemplo, un hook `PostToolUse` en la herramienta `Edit` puede ejecutar linting y tests automáticamente. Claude ve los fallos y puede auto-corregirse.

### Con /compact

Cuando el contexto crece durante las iteraciones:

```
/compact

Continue refining the search algorithm.
We've made good progress, focus on the remaining issues.
```

### Checkpointing

Después de un progreso significativo:

```
Good progress. Let's checkpoint:
- Commit what we have
- List remaining issues
- Continue with the next priority
```

---

## Flujo de Trabajo de Generación de Scripts

La generación de scripts y automatización ofrece el mayor ROI para el refinamiento iterativo — 70-90% de ahorro de tiempo según reportes de practicantes. Los scripts son autocontenidos, testeables en aislamiento y producen valor inmediato.

### El Patrón de 3-7 Iteraciones

La mayoría de los scripts listos para producción emergen después de 3-7 iteraciones:

| Iteración | Enfoque | Patrón de Prompt |
|-----------|---------|------------------|
| 1 | Funcionalidad básica | "Crea un script que [objetivo]" |
| 2-3 | Restricciones + casos límite | "Agrega [restricción]. Maneja [caso límite]." |
| 4-5 | Endurecimiento | "Agrega manejo de errores, logging, validación de entrada" |
| 6-7 | Pulido | "Optimiza para [métrica]. Agrega documentación de uso." |

### Ejemplo: Administrador de Pods de Kubernetes (PowerShell)

**Iteración 1 — Básica**
```
Create a PowerShell function to list pods in a Kubernetes namespace.
```

**Iteración 2 — Agregar filtrado**
```
Add: filter by label selector and pod status.
Show: pod name, status, age, restarts.
```

**Iteración 3 — Agregar acciones**
```
Add: ability to delete pods matching filter.
Require: confirmation before deletion.
```

**Iteración 4 — Manejo de errores**
```
Handle: kubectl not found, invalid namespace, permission denied.
Add: verbose logging with -Verbose flag.
```

**Iteración 5 — Listo para producción**
```
Add: dry-run mode, output to JSON for piping, help documentation.
Ensure: works on Windows, Linux, macOS.
```

### Errores Comunes

| Error | Ejemplo | Mitigación |
|-------|---------|------------|
| Comandos alucinados | `apt-get` en macOS | Especifica el SO: "Solo Ubuntu 22.04" |
| Brechas de seguridad | Sin validación de entrada | Siempre solicita: "valida todas las entradas del usuario" |
| Sobre-ingeniería | Agrega librerías innecesarias | Solicita: "dependencias mínimas, preferir stdlib" |
| Deriva de contexto | Olvida requisitos después de la iteración 5 | Prompt de checkpoint: "Recapitula los requisitos actuales antes del siguiente cambio" |
| Suposiciones de plataforma | Asume características de bash en sh | Especifica: "compatible con POSIX" o "bash 4+" |

### Template de Iteración de Scripts

```
Current script: [pega o referencia]

Iteration goal: [mejora específica]

Constraints:
- Must preserve: [comportamiento existente a mantener]
- Must not: [cosas a evitar]
- Target environment: [SO, shell, runtime]

Success criteria: [cómo verificar que esta iteración funciona]
```

---

## Estrategias de Iteración

### Primero en Amplitud

Corrige todos los problemas del mismo nivel antes de profundizar:

```
First pass: Fix all type errors
Second pass: Fix all lint warnings
Third pass: Improve test coverage
Fourth pass: Optimize performance
```

### Primero en Profundidad

Completa un área totalmente antes de pasar a la siguiente:

```
1. Perfect the authentication flow (all aspects)
2. Then move to user management
3. Then move to settings
```

### Basado en Prioridad

Aborda por importancia:

```
Iterate in this order:
1. Security issues (critical)
2. Data integrity bugs (high)
3. UX problems (medium)
4. Code style (low)
```

---

## Anti-Patrones

### Objetivo Cambiante

```
# Incorrecto
"Actually, let's change the approach entirely..."
(Repetido 5 veces)

# Correcto
Commit to an approach, iterate within it.
If approach is wrong, explicitly restart.
```

### Ciclo de Perfeccionismo

```
# Incorrecto
Keep improving forever

# Correcto
Set clear "good enough" criteria:
- Tests pass
- Handles main use cases
- No critical issues
→ Ship it, improve later
```

### Contexto Perdido

```
# Incorrecto
After 50 iterations, forget what the goal was

# Correcto
Periodically restate the goal:
"Reminder: we're building a rate limiter.
Current state: basic implementation works.
Next: add Redis backend."
```

---

## Ciclo de Auto-Corrección en Revisiones

Patrón iterativo especializado para revisión de código donde Claude revisa → corrige → re-revisa hasta convergencia.

### Patrón

```
┌─────────────────────────────────────────┐
│   Ciclo de Auto-Corrección en           │
│   Revisiones                            │
│                                          │
│   Revisar (identificar problemas)        │
│        ↓                                 │
│   Corregir (aplicar correcciones)        │
│        ↓                                 │
│   Re-Revisar (verificar correcciones)    │
│        ↓                                 │
│   Converger (cambios mínimos) → Listo    │
│        ↑                                 │
│        └──── Repetir (máx iteraciones)   │
└─────────────────────────────────────────┘
```

### Template de Prompt

```
Review this PR with auto-correction:
1. Multi-agent review (3 scope-focused agents)
2. Fix all 🔴 Must Fix issues
3. Re-review to verify fixes didn't introduce new issues
4. Fix all 🟡 Should Fix issues
5. Re-review one final time
6. Stop when only 🟢 Can Skip remain

Max iterations: 3
Stop early if iteration produces <5 lines changed
```

### Salvaguardas

| Salvaguarda | Propósito | Implementación |
|-------------|-----------|----------------|
| **Máx iteraciones** | Prevenir ciclos infinitos | Límite duro: 3 iteraciones |
| **Puertas de calidad** | Asegurar que las correcciones son válidas | Ejecutar `tsc && lint` antes de cada iteración |
| **Archivos protegidos** | Prevenir cambios riesgosos | Omitir auto-corrección para: package.json, migrations, .env |
| **Umbral de cambios** | Detenerse cuando converge | Salir si la iteración cambia <5 líneas |
| **Capacidad de rollback** | Recuperarse de malas correcciones | Commit git antes de cada iteración |

### Ejemplo de Sesión

**Iteración 1: Revisión Inicial**
```
Claude: Encontró 8 problemas:
- 🔴 3 Must Fix (inyección SQL, catch vacío, auth faltante)
- 🟡 4 Should Fix (violaciones DRY, consulta N+1)
- 🟢 1 Can Skip (estilo de nombres)
```

**Iteración 2: Corregir Must Fix + Re-Revisar**
```
Claude: Corrigió 3 problemas Must Fix.
Re-revisión: Todos los 🔴 resueltos. No se introdujeron nuevos problemas.
Restante: 4 🟡 Should Fix, 1 🟢 Can Skip
```

**Iteración 3: Corregir Should Fix + Re-Revisar**
```
Claude: Corrigió 4 problemas Should Fix.
Re-revisión: Todos los 🟡 resueltos. Sin nuevos problemas.
Restante: 1 🟢 Can Skip (mejora opcional)
```

**Convergencia**
```
Claude: Convergió. Solo quedan mejoras opcionales.
Cambios en esta iteración: 2 líneas (debajo del umbral).
Revisión completa. ✅
```

### Comparación: Una Pasada vs Ciclo de Convergencia

| Aspecto | Revisión de Una Pasada | Ciclo de Convergencia |
|---------|------------------------|----------------------|
| **Detección** | Encuentra todos los problemas una vez | Encuentra problemas → corrige → verifica → repite |
| **Conciencia de seguimiento** | Verifica git log buscando "Co-Authored-By: Claude" | Cada iteración es consciente de la anterior |
| **Falsos positivos** | Puede sugerir correcciones para código ya corregido | La re-revisión lo detecta |
| **Confianza** | Validación única | Múltiples pasadas de validación |
| **Costo de tiempo** | Más rápido (1 revisión) | Más lento (3+ revisiones) |
| **Calidad** | Bueno para devs experimentados | Mejor para código crítico |

**Cuándo usar**:
- **Una pasada**: PRs simples, equipo experimentado, tiempo limitado
- **Ciclo de convergencia**: Código crítico de seguridad, equipo junior, producción de alto riesgo

### Integración con Revisión Multi-Agente

Combina el ciclo de convergencia con revisión multi-agente para máxima calidad:

```
Cada iteración:
├─ Agent 1: Consistency Auditor
├─ Agent 2: SOLID Principles Analyst
└─ Agent 3: Defensive Code Auditor
     ↓
  Corregir problemas
     ↓
  Re-ejecutar 3 agentes
     ↓
  Verificar correcciones + buscar nuevos problemas
     ↓
  Repetir hasta convergencia
```

### Criterios de Convergencia

Deja de iterar cuando CUALQUIERA de estos sea verdadero:

1. **No quedan problemas** (resultado ideal)
2. **Máximo de iteraciones alcanzado** (3 iteraciones por defecto)
3. **Umbral de cambios** (la iteración cambió <5 líneas)
4. **Fallo en puerta de calidad** (tsc/lint falla después de la corrección)
5. **Detención manual** (el usuario solicita parar)

### Anti-Patrones en Ciclos de Revisión

| Anti-Patrón | Problema | Solución |
|-------------|----------|----------|
| **Ciclo infinito** | Sin criterios de convergencia | Establecer máx iteraciones + umbral de cambios |
| **Alcance creciente** | Cada iteración agrega nuevos requisitos | Bloquear el alcance antes de iniciar el ciclo |
| **Correcciones que rompen** | La corrección introduce nuevos bugs | Re-revisar después de cada corrección + puertas de calidad |
| **Cambios en archivos protegidos** | Modifica package.json, migrations | Lista explícita de omisión para archivos protegidos |
| **Pérdida de contexto** | Olvida los problemas originales después de la iteración 3 | Mantener un rastreador de problemas a través de las iteraciones |

---

## Ejemplo de Sesión

### Solicitud Inicial
```
Create a debounce function in TypeScript.
```

### Iteración 1
```
Looks good. Add:
- Generic type support for any function signature
- Option to execute on leading edge
```

### Iteración 2
```
Better. Issues:
- The return type should preserve the original function's return type
- Add cancellation support
```

### Iteración 3
```
Almost there. Final polish:
- Add JSDoc comments
- Export the types separately
- Add unit tests
```

### Completado
```
Perfect. Commit this as "feat: add debounce utility with full TypeScript support"
```

---

## Patrones de la Comunidad y Limitaciones Conocidas

La comunidad ha construido varios patrones sobre el ciclo iterativo de Claude Code. Algunos resuelven puntos de dolor reales, otros exponen limitaciones actuales que vale la pena conocer.

### Ralph Loop (Iteración Autónoma Guiada por Tests)

Fuente: nathanonn.com, Febrero 2026.

El Ralph Loop restringe la iteración autónoma a un caso de prueba por ciclo en lugar de ejecutar toda la suite cada vez. Esto mantiene cada ciclo enfocado y evita que el agente persiga múltiples fallos a la vez.

Cómo funciona:

1. Elige un caso de prueba que falla
2. Corrígelo, verifica que pasa
3. Guarda el progreso en un archivo de estado JSON
4. Pasa al siguiente caso de prueba que falla
5. Después de 3 intentos fallidos en el mismo caso, márcalo como `known_issue` y omítelo

```json
{
  "current_case": "test_auth_token_refresh",
  "attempts": 2,
  "known_issues": ["test_legacy_migration_edge_case"],
  "completed": ["test_login", "test_logout", "test_session_timeout"]
}
```

El archivo de estado es la innovación clave aquí. Sobrevive a resets de contexto, operaciones `/compact`, e incluso reinicios completos de sesión. El agente lee el archivo al inicio de cada ciclo para saber exactamente dónde quedó, qué casos están completos y cuáles omitir.

El límite de 3 intentos previene la trampa de ciclo infinito que afecta a los ciclos autónomos ingenuos. En lugar de quemar tokens en un caso de prueba terco, el agente avanza y señala el problema para revisión humana posterior.

### Skill Auto-Continue

Fuente: mcpmarket.com.

Un sistema de continuación basado en confianza que decide si el agente debería seguir o detenerse para recibir input humano. En lugar de un conteo fijo de iteraciones, evalúa la situación después de cada ciclo:

**Auto-continúa cuando**:
- Los tests pasan
- El build tiene éxito
- No se detectan nuevos tipos de error
- La puntuación de confianza se mantiene sobre el umbral

**Se detiene para input humano cuando**:
- La confianza cae por debajo del umbral
- Aparece una nueva categoría de error (no solo una nueva instancia de un error conocido)
- El build o el type-check falla de una manera que el agente no ha visto antes

Esto se complementa bien con los hooks Stop de Claude Code. El skill puede activar verificación post-tarea y decidir si reanudar basándose en los resultados.

### Stop Hooks para Verificación Automática

Un patrón que convierte el sistema de hooks de Claude Code en una puerta de calidad automática entre iteraciones:

1. Claude termina una tarea (o una iteración)
2. Un hook `PostToolUse` en `TodoWrite` activa un script de verificación
3. El script ejecuta type-check, lint y tests
4. Los errores se canalizan de vuelta a Claude automáticamente
5. Claude corrige los problemas sin intervención humana

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "TodoWrite",
        "command": "bash -c 'npm run typecheck 2>&1; npm run lint 2>&1; npm test 2>&1'"
      }
    ]
  }
}
```

El hook se activa cada vez que Claude marca una tarea como completada. Si la verificación detecta algo, Claude ve la salida y puede auto-corregirse antes de pasar a la siguiente tarea.

### Estrategia de Escalación

Qué hacer cuando 3 iteraciones fallan en el mismo problema. En lugar de iterar infinitamente o rendirse, sigue una ruta de escalación estructurada:

1. **Descomponer**: Divide la tarea que falla en 2-3 sub-tareas más pequeñas que se puedan abordar independientemente
2. **Recopilar contexto**: Vuelca todos los mensajes de error, stack traces e intentos de corrección en un archivo estructurado
3. **Escalación de modelo**: Si usas Sonnet, reintenta el caso específico que falla con Opus para razonamiento más profundo
4. **Escalación humana**: Si la mejora de modelo no ayuda, crea un issue en GitHub con el contexto completo del error y marca la tarea como `known_issue`

```bash
# Escalación en la práctica
if [ "$ATTEMPT_COUNT" -ge 3 ]; then
    # Recopilar contexto
    cat errors.log attempts.log > escalation-context.md

    # Intentar con Opus
    claude --model claude-opus-4-6 \
        "Fix this failing test. Context: $(cat escalation-context.md)"

    # Si sigue fallando, crear issue
    if [ $? -ne 0 ]; then
        gh issue create \
            --title "Auto-escalation: $TEST_NAME fails after 3 attempts" \
            --body "$(cat escalation-context.md)" \
            --label "known_issue,needs-human"
    fi
fi
```

El objetivo es nunca descartar trabajo silenciosamente. Cada fallo se resuelve, se escala o se rastrea explícitamente.

### Limitaciones Conocidas

Siendo honestos sobre lo que aún no funciona, para que no pierdas tiempo reinventando soluciones que no existen.

**Sin retry/verify/resume integrado** (GitHub issue #28489): La automatización headless en Claude Code carece de soporte nativo para lógica de reintentos, puertas de verificación y reanudación de sesión. Cada equipo que implementa ciclos autónomos construye su propia versión de esto. Archivos de estado, verificación basada en hooks y scripts de escalación son todos soluciones alternativas de la comunidad para un vacío en la plataforma.

**Las iteraciones de agentes pueden perderse** (GitHub issue #28843): En flujos de trabajo de varios días, las iteraciones de agentes y su contexto acumulado pueden destruirse. Si ejecutas un flujo de trabajo que abarca múltiples sesiones o días, guarda archivos de estado explícitos cada N iteraciones. No confíes en la memoria de conversación de Claude como tu única fuente de verdad.

**Fragilidad de flujos de trabajo multi-día**: La automatización de larga ejecución necesita disciplina de checkpointing. Guarda estado en disco (archivos JSON, commits git, comentarios en issues) a intervalos regulares. El patrón es simple pero fácil de olvidar: si no puedes reconstruir el progreso del agente solo con archivos en disco, tu flujo de trabajo se romperá en los límites de sesión.

---

## Ver También

- [exploration-workflow.md](./exploration-workflow.md) — Explora alternativas antes de iterar
- [tdd-with-claude.md](./tdd-with-claude.md) — TDD es refinamiento iterativo con tests
- [plan-driven.md](./plan-driven.md) — Planifica antes de iterar
- [../methodologies.md](../methodologies.md) — Metodología de Ciclos Iterativos
