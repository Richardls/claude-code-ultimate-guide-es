---
title: "Guía de Inicio Rápido de Agent Teams"
description: "Guía práctica de configuración en 5 minutos con patrones listos para copiar y pegar para agent teams"
tags: [workflow, agents, tutorial]
---

# Guía de Inicio Rápido de Agent Teams

> **Guía práctica para usar agent teams en tus proyectos**
> **Tiempo de lectura**: 8-10 min | **Documentación completa**: [Agent Teams](./agent-teams.md) (resumen de 30 min)

## ¿Qué es Esto?

Ya sabes que los agent teams existen. Leíste la teoría. Pero **¿cuándo deberías realmente usarlos en tus proyectos?**

Esta guía te da:
- ✅ **Configuración en 5 minutos** (entorno → primera prueba)
- ✅ **4 patrones listos para copiar y pegar** para proyectos reales (Guide + RTK)
- ✅ **Matriz de decisión** (cuándo SÍ, cuándo NO)
- ✅ **Métricas** para medir el ROI
- ✅ **Señales de alerta** para evitar desperdicios

**Omite si**: Quieres teoría → Lee [Agent Teams documentación completa](./agent-teams.md) en su lugar.

---

## Tabla de Contenidos

1. [Configuración en 5 Minutos](#1-configuración-en-5-minutos)
2. [Patrones para Tus Proyectos](#2-patrones-para-tus-proyectos)
   - 2.1 [Claude Code Guide - Revisión Pre-Release](#21-claude-code-guide---revisión-pre-release)
   - 2.2 [Claude Code Guide - Sincronización del Landing](#22-claude-code-guide---sincronización-del-landing)
   - 2.3 [Claude Code Guide - Actualización de Docs Multi-Archivo](#23-claude-code-guide---actualización-de-docs-multi-archivo)
   - 2.4 [RTK - Revisión de PR de Seguridad](#24-rtk---revisión-de-pr-de-seguridad)
3. [Matriz de Decisión: Cuándo Usar](#3-matriz-de-decisión-cuándo-usar)
4. [Template Mínimo de Flujo de Trabajo](#4-template-mínimo-de-flujo-de-trabajo)
5. [Métricas de Éxito](#5-métricas-de-éxito)
6. [Limitaciones y Señales de Alerta](#6-limitaciones-y-señales-de-alerta)

---

## 1. Configuración en 5 Minutos

### Paso 1: Verificación de Prerrequisitos

```bash
# Verificar versión de Claude Code (se requiere v2.1.32+)
claude --version

# Verificar disponibilidad del modelo
claude
> /model opus
# Debería mostrar: "Model changed to opus (claude-opus-4-6-20250624)"
```

**Requisitos mínimos**:
- Claude Code v2.1.32+
- Modelo Opus 4.6
- Repositorio Git (los agent teams usan git para coordinación)

### Paso 2: Habilitar la Función

```bash
# Establecer variable de entorno (agregar a ~/.bashrc o ~/.zshrc para persistencia)
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1

# Lanzar Claude Code
claude
```

### Paso 3: Verificación

```
> Are agent teams enabled?
```

**Respuesta esperada**:
```
Yes, agent teams are enabled in this session. I can create teams
of agents to work in parallel on complex tasks using:
- Multi-agent coordination
- Git-based task claiming
- Autonomous team coordination
```

**Si está deshabilitado**: Verifica que la variable de entorno esté establecida (`echo $CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`).

### Paso 4: Primera Prueba (2 agentes)

```
> Create a simple test team to analyze this README:
> - Agent 1: Check structure (sections, TOC, badges)
> - Agent 2: Check content quality (clarity, examples, completeness)
```

**Qué sucede**:
1. Claude genera 2 agentes (verás el mensaje "Creating team...")
2. Los agentes trabajan en paralelo (puedes ver mensajes "Idle" - esto es normal)
3. Claude presenta hallazgos consolidados (convergencia + insights únicos)

**Navegación**:
- `Shift+Down`: Recorre las salidas de los compañeros de equipo (modo en proceso)
- Vista principal: Síntesis consolidada

**Duración**: 1-2 min para una tarea simple de 2 agentes.

---

## 2. Patrones para Tus Proyectos

### 2.1 Claude Code Guide - Revisión Pre-Release

**Caso de uso**: Auditoría sistemática antes del bump de versión para detectar problemas de consistencia (enlaces rotos, conteos desincronizados, versiones incorrectas)

**Disparador**: Antes de cada ejecución del comando `/release`

**Duración**: 3-5 min

**Composición del equipo**:
```
Team: pre-release-audit (3 agentes)
├─ accuracy-auditor → Verificar afirmaciones, estadísticas, versiones, enlaces externos
├─ consistency-checker → Comprobar que el conteo de templates, conteo de evaluaciones, líneas de la guía coincidan entre archivos
└─ breaking-checker → Identificar breaking changes vs la última release
```

**Prompt listo para copiar y pegar**:
```
> Create a pre-release audit team:
> - Accuracy: Check all claims, stats, version numbers, external links in CHANGELOG.md, README.md, and guide/ultimate-guide.md
> - Consistency: Verify template count (count examples/ files), eval count (count docs/resource-evaluations/ files), guide lines (wc -l guide/ultimate-guide.md) match across README.md, guide/cheatsheet.md, machine-readable/reference.yaml
> - Breaking: Identify breaking changes vs v3.23.0 by analyzing CHANGELOG.md [Unreleased] section
```

**ROI**: Detecta errores como:
- Corrupción de URL de LinkedIn (detectado en una auditoría real)
- Desincronización entre guía/landing (conteos de templates)
- Números de versión incorrectos en múltiples archivos
- Enlaces externos rotos

**Cuándo omitir**: Correcciones simples de errores tipográficos (sin cambios de versión/conteo/enlaces).

**Ejemplo real** (prueba del 2026-02-08):
```
Hallazgos:
- Accuracy: 1 crítico (URL de LinkedIn malformada), 3 advertencias (enlaces externos por verificar)
- Consistency: 2 críticos (conteo de templates no coincide entre README y landing, números de línea desactualizados en reference.yaml)
- Breaking: 0 breaking changes detectados vs v3.23.0 (release limpia)

Convergencia: 2 agentes señalaron el problema del conteo de templates (alta confianza)
Tiempo: 4 min 12 seg
Veredicto: ✅ Alto valor, encontró 3 críticos que se habrían publicado
```

---

### 2.2 Claude Code Guide - Sincronización del Landing

**Caso de uso**: Verificar la sincronización guía/landing (versión, conteos, contenido) sin ejecutar un script manual

**Disparador**: Después de modificaciones significativas en la guía (bump de versión, adición de templates, cambios en FAQ)

**Duración**: 2-3 min

**Composición del equipo**:
```
Team: landing-sync (2 agentes)
├─ guide-scanner → Extraer versión, conteo de templates, conteo de evaluaciones, líneas de la guía, contenido de FAQ
└─ landing-scanner → Comparar con index.html, examples.html, verificar estado de sincronización
```

**Prompt listo para copiar y pegar**:
```
> Validate guide/landing synchronization:
> - Guide scanner: Extract version from VERSION file, template count (find examples/ -type f | wc -l), eval count (find docs/resource-evaluations/ -name "*.md" | wc -l), guide lines (wc -l guide/ultimate-guide.md), FAQ entries from README.md
> - Landing scanner: Check /Users/florianbruniaux/Sites/perso/claude-code-ultimate-guide-landing/index.html and examples.html for version in footer+FAQ, template count in badges, eval count, guide lines approximation (~9800+)
>
> Report: Synced ✅ / Mismatches with line numbers
```

**ROI**:
- Cero desincronizaciones publicadas a producción
- Evita la ejecución manual de `./scripts/check-landing-sync.sh`
- Más rápido que el script (2 min vs 5 min para ejecutar script + corregir)

**Cuándo omitir**: Cambios puramente de código (sin afectar docs/conteos).

**Criterios de éxito**:
```
✅ Todo sincronizado: Versión, conteo de templates, conteo de evaluaciones coinciden
⚠️ Discrepancia: Números de línea específicos en index.html a corregir
```

---

### 2.3 Claude Code Guide - Actualización de Docs Multi-Archivo

**Caso de uso**: Agregar documentación de una nueva característica en múltiples archivos (ultimate-guide.md, reference.yaml, README.md) con consistencia de referencias cruzadas

**Disparador**: Nueva sección de característica (>50 líneas), breaking changes, actualizaciones de arquitectura

**Duración**: 5-8 min

**Composición del equipo**:
```
Team: doc-update (3 agentes)
├─ content-writer → Escribir la sección principal en ultimate-guide.md con ejemplos
├─ index-updater → Actualizar TOC, entradas de reference.yaml, navegación del README
└─ consistency-checker → Verificar referencias cruzadas, números de línea, que los anchors funcionen
```

**Prompt listo para copiar y pegar**:
```
> Update documentation for new "[FEATURE NAME]" feature:
> - Content Scope: Write section [X.Y] in guide/ultimate-guide.md with:
>   - Overview (what/why/when)
>   - 2-3 concrete examples
>   - Best practices + gotchas
>   - Links to related sections
>   Context: guide/ultimate-guide.md section [X.Y] only
> - Index Scope: Update:
>   - guide/ultimate-guide.md TOC (add section [X.Y])
>   - machine-readable/reference.yaml (add entry with line numbers)
>   - README.md navigation (add link if major feature)
>   Context: Index files only (TOC, reference.yaml, README.md)
> - Consistency Scope: Verify:
>   - All cross-references resolve correctly
>   - Line numbers in reference.yaml match actual content
>   - Anchors in README point to correct sections
>   - No broken internal links
>   Context: All modified files for cross-reference validation
```

**ROI**:
- Cero enlaces rotos (el consistency-checker los detecta todos)
- 60% más rápido que secuencial (escribir → indexar → verificar)
- El trabajo en paralelo reduce el tiempo de espera

**Cuándo omitir**: Ediciones de un solo archivo (<50 líneas), sin referencias cruzadas necesarias.

**Ejemplo real** (adición de la sección Agent Teams):
```
Tarea: Agregar "Agent Teams" como sección 9.20 (300 líneas)
Archivos modificados: 3 (ultimate-guide.md, reference.yaml, README.md)

Estimación secuencial: 12-15 min (escribir → indexar → verificar)
Agent Teams: 7 min 30 seg (3 agentes en paralelo)
Ahorro: 40% de tiempo + cero verificaciones manuales de referencias cruzadas
```

---

### 2.4 RTK - Revisión de PR de Seguridad

**Caso de uso**: Revisar PR de contribuidor externo buscando problemas de seguridad (inyección, fugas de tokens), modismos de Rust y rendimiento

**Disparador**: PR abierto por contribuidor que no es del equipo principal, PR que modifica código sensible (auth, comandos externos, regex)

**Duración**: 5-8 min

**Composición del equipo**:
```
Team: security-pr-review (3 agentes)
├─ rust-expert → Verificar patrones de ownership, manejo de errores (anyhow/thiserror), código idiomático
├─ security-auditor → Escanear riesgos de inyección, fugas de tokens, sanitización de entrada
└─ perf-analyzer → Revisar asignaciones, patrones async, regex compilado
```

**Prompt listo para copiar y pegar**:
```
> Review PR #[NUMBER] with scope-focused analysis:
> - Rust Scope: Check:
>   - Ownership patterns (prefer &str over String, minimize clones)
>   - Error handling (anyhow::Result with .context(), no unwrap outside tests)
>   - Idiomatic code (impl after type, #[cfg(test)] mod tests)
>   - Clippy compliance (zero warnings)
>   Context: All modified .rs files
> - Security Scope: Scan for:
>   - Command injection (shell escapes, argument sanitization)
>   - Token/credential leaks (hardcoded secrets, logs, error messages)
>   - Input sanitization (path traversal, regex DoS)
>   - File operations (path validation, permissions)
>   Context: Input handling, auth, file I/O code
> - Performance Scope: Review:
>   - Unnecessary allocations (String::from vs &str)
>   - Async patterns (spawn_blocking for CPU-bound work)
>   - Compiled regex (lazy_static! for hot paths)
>   - Algorithm complexity (O(n) vs O(n²))
>   Context: Hot paths, loops, async functions
```

**ROI**:
- Detección de puntos ciegos: Security + Rust + Perf = áreas que un solo revisor omitiría
- Calidad de revisión consistente (no depende del humor/enfoque del revisor)
- Más rápido que secuencial (3 agentes en paralelo vs revisión de 3 pasadas)

**Cuándo omitir**: PRs internos de contribuidores de confianza, cambios triviales (solo docs, comentarios, tests).

**Criterios de éxito**:
```
✅ Convergencia: 2+ agentes señalan el mismo problema crítico (alta confianza)
✅ Insights únicos: Cada agente encuentra problemas específicos de su dominio (Rust/Security/Perf)
❌ Falsos positivos: <20% de los hallazgos son inválidos
```

**Ejemplo real** (PR externo hipotético):
```
PR: Agregar nuevo comando de filtro git
Hallazgos de los agentes:
- Rust: 3 problemas (unwrap en código de producción, falta .context(), manejo de errores no idiomático)
- Security: 2 críticos (inyección de shell vía entrada de usuario, fuga de token en mensaje de error)
- Perf: 1 problema (regex compilado en cada llamada, no usa lazy_static)

Convergencia: Security + Rust ambos señalaron falta de sanitización de entrada (alta confianza)
Tiempo: 6 min 40 seg
Veredicto: ✅ Problemas críticos de seguridad detectados, PR requiere revisión
```

---

## 3. Matriz de Decisión: Cuándo Usar

| Situación | ¿Agent Teams? | Razón |
|-----------|---------------|-------|
| **Revisión pre-release (Guide)** | ✅ SÍ | Auditoría multi-capa (accuracy + consistency + breaking) requiere perspectivas paralelas |
| **Corrección simple de typo** | ❌ NO | Excesivo, 1 agente = 10 seg, 3 agentes = desperdicio de costos |
| **PR externo (RTK)** | ✅ SÍ | Security + Rust + Perf = detección de puntos ciegos, revisión de alto riesgo |
| **Actualización de docs multi-archivo (Guide)** | ✅ SÍ | Content + Index + Consistency = cero enlaces rotos, trabajo paralelo |
| **Verificación de sincronización del landing** | ⚠️ QUIZÁS | Usa agent teams si sospechas desincronización, sino `./scripts/check-landing-sync.sh` es más rápido |
| **Actualización del CHANGELOG** | ❌ NO | Tarea secuencial (escritura lineal), sin beneficio de paralelización |
| **Edición de archivo único (RTK)** | ❌ NO | No se necesita coordinación, secuencial está bien |
| **Pequeño ajuste de README (<50 líneas)** | ❌ NO | Sin referencias cruzadas, sin complejidad, un solo agente es más rápido |
| **Diseño de arquitectura** | ✅ SÍ | Múltiples perspectivas (frontend, backend, infra, seguridad) revelan puntos ciegos |
| **Investigación de bugs** | ⚠️ QUIZÁS | Bugs simples → NO, fallas complejas multi-componente → SÍ |

### Regla General

**Usa Agent Teams cuando**:
- ✅ Naturalmente piensas "debería verificar X, Y y Z"
- ✅ Alto riesgo (release a producción, contribuidor externo, código sensible de seguridad)
- ✅ Se necesita análisis multi-dominio (Rust scope + Security scope + Performance scope)
- ✅ La consistencia entre archivos importa (enlaces, conteos, sincronización de versiones)
- ✅ Es posible trabajo paralelo (tareas independientes, sin dependencia secuencial)

**No uses Agent Teams cuando**:
- ❌ Tarea simple (<5 archivos, <100 líneas, 1 dominio)
- ❌ Flujo de trabajo secuencial (el paso B depende del resultado del paso A)
- ❌ Presupuesto ajustado (3x tokens, reserva para tareas de alto valor)
- ❌ Escritura intensiva (muchas ediciones al mismo archivo = conflictos de merge)

---

## 4. Template Mínimo de Flujo de Trabajo

### Template Bash (reutilizable)

```bash
# 1. Configuración (una vez por sesión)
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1

# 2. Lanzar Claude
claude

# 3. Crear equipo (template de prompt)
> Create a team to [TASK]:
> - Agent 1 ([SCOPE/CONTEXT]): [SPECIFIC MISSION]
> - Agent 2 ([SCOPE/CONTEXT]): [SPECIFIC MISSION]
> - Agent 3 ([SCOPE/CONTEXT]): [SPECIFIC MISSION]
>
> [FILES/DIRECTORIES TO ANALYZE]

# 4. Observar (opcional)
# Shift+Down para recorrer las salidas de los compañeros (modo en proceso)

# 5. Síntesis
# Claude presenta hallazgos consolidados automáticamente

# 6. Actuar
# Corregir hallazgos críticos, omitir los menores
```

### Prompts de Ejemplo (listos para copiar y pegar)

#### Auditoría Pre-Release de la Guía

```
> Create a pre-release audit team:
> - Accuracy: Check all claims, stats, version numbers, external links in CHANGELOG.md, README.md, and guide/ultimate-guide.md
> - Consistency: Verify template count (count examples/ files), eval count (count docs/resource-evaluations/ files), guide lines (wc -l guide/ultimate-guide.md) match across README.md, guide/cheatsheet.md, machine-readable/reference.yaml
> - Breaking: Identify breaking changes vs v3.23.0 by analyzing CHANGELOG.md [Unreleased] section
```

#### Revisión de PR de Seguridad (RTK)

```
> Review PR #42 with scope-focused analysis:
> - Rust Scope: Check ownership patterns, error handling (anyhow/thiserror), idiomatic code in modified files (context: src/**/*.rs)
> - Security Scope: Scan for injection risks, token leaks, input sanitization (context: auth, input handling code)
> - Performance Scope: Review allocations, async patterns, compiled regex (context: hot paths, loops)
```

#### Actualización de Docs Multi-Archivo

```
> Update documentation for new "Agent Teams Quick Start" feature:
> - Content Scope: Write guide/workflows/agent-teams-quick-start.md with overview, 4 patterns, decision matrix, metrics
> - Index Scope: Update guide/ultimate-guide.md (add reference section 9.20), machine-readable/reference.yaml (add entry), CHANGELOG.md (add "Added" entry)
> - Consistency Scope: Verify all cross-refs work, line numbers match, no broken links (context: all modified files)
```

#### Validación de Sincronización del Landing

```
> Validate guide/landing synchronization:
> - Guide scanner: Extract version from VERSION file, template count (find examples/ -type f | wc -l), eval count (find docs/resource-evaluations/ -name "*.md" | wc -l), guide lines (wc -l guide/ultimate-guide.md)
> - Landing scanner: Check /Users/florianbruniaux/Sites/perso/claude-code-ultimate-guide-landing/index.html and examples.html for version, counts, guide lines approximation
```

---

## 5. Métricas de Éxito

### Cómo Medir el ROI de Agent Teams

| Métrica | Objetivo | Cómo Medir |
|---------|----------|------------|
| **Tasa de convergencia** | >50% | Contar hallazgos señalados por 2+ agentes / total de hallazgos. Alta convergencia = alta confianza. |
| **Insights únicos** | Cada agente ≥1 | Cada agente debe encontrar al menos 1 problema único en su dominio. Si un agente encuentra 0 únicos = tokens desperdiciados. |
| **Tasa de falsos positivos** | <20% | Contar hallazgos inválidos / total de hallazgos. Demasiados falsos positivos = prompts deficientes. |
| **Ahorro de tiempo** | 60-70% | Comparar tiempo de agent teams vs secuencial (estimar 3x el tiempo de un solo agente para 3 tareas). |
| **Tasa de detección de bugs** | >80% | Contar bugs críticos encontrados por agentes / total de bugs encontrados post-publicación. Alto = prevención efectiva. |

### Ejemplo Real: Prueba de Revisión Pre-Release (2026-02-08)

```
Tarea: Auditoría pre-release para v3.23.1
Agentes: 3 (accuracy-auditor, consistency-checker, breaking-checker)
Duración: 4 min 12 seg

Hallazgos (brutos): 45 en total
├─ Accuracy: 12 (1 crítico: URL de LinkedIn malformada, 11 advertencias)
├─ Consistency: 18 (2 críticos: desincronización de conteo de templates, números de línea desactualizados)
└─ Breaking: 15 (0 breaking changes, 15 notas informativas)

Hallazgos (deduplicados): ~30 problemas únicos

Análisis de convergencia:
├─ Alta confianza (2-3 agentes): 4 problemas
│   ├─ Discrepancia en conteo de templates (consistency + accuracy)
│   ├─ Números de línea desactualizados (consistency + accuracy)
│   ├─ Verificación de enlaces externos necesaria (accuracy + breaking)
│   └─ Sincronización de versión entre archivos (los 3 agentes)
└─ Insights únicos:
    ├─ Accuracy: Corrupción de URL de LinkedIn (solo este agente lo detectó)
    ├─ Consistency: Desviación en estructura del TOC (solo este agente)
    └─ Breaking: Sugerencia de mejora del formato del Changelog (solo este agente)

Métricas:
├─ Tasa de convergencia: 4/30 = 13% (menor al objetivo, pero 4 críticos señalados por múltiples agentes = alta confianza en lo que importa)
├─ Insights únicos: 3/3 agentes = 100% (cada agente encontró problemas únicos en su dominio)
├─ Tasa de falsos positivos: 2/30 = 6.6% (debajo del objetivo de 20% ✅)
├─ Ahorro de tiempo: 4 min vs estimado 12 min secuencial = 66% de ahorro ✅
├─ Tasa de detección de bugs: 3 bugs críticos detectados que se habrían publicado = problemas de producción prevenidos ✅

Veredicto: ✅ Alto valor para auditorías pre-release
```

### Cómo Rastrear Tus Métricas

**Después de cada tarea de agent teams**:

1. **Contar hallazgos**: Anota los hallazgos brutos por agente, luego deduplica
2. **Marcar convergencia**: ¿Qué problemas fueron señalados por 2+ agentes?
3. **Verificar insights únicos**: ¿Cada agente encontró al menos 1 problema específico de su dominio?
4. **Verificar falsos positivos**: ¿Cuántos hallazgos fueron inválidos/ruido?
5. **Comparación de tiempo**: Duración de agent teams vs tiempo secuencial estimado
6. **Validación post-publicación**: ¿Los agent teams detectaron bugs que se habrían publicado?

**Mantén un registro** (tabla Markdown en los docs del proyecto):

```markdown
| Fecha | Tarea | Agentes | Duración | Hallazgos | Convergencia | Únicos | Falsos+ | Tiempo Ahorrado | Bugs Detectados |
|-------|-------|---------|----------|-----------|--------------|--------|---------|-----------------|-----------------|
| 2026-02-08 | Pre-release v3.23.1 | 3 | 4m12s | 30 | 13% (4 críticos) | 3/3 | 6.6% | 66% | 3 |
```

**Ajusta los prompts** si las métricas fallan:
- Baja convergencia (<30%) → Los scopes son muy estrechos, superpone más los límites de contexto
- Sin insights únicos → Los scopes son muy similares, diversifica los ángulos de análisis
- Altos falsos positivos (>20%) → Los prompts son muy vagos, agrega criterios concretos

---

## 6. Limitaciones y Señales de Alerta

### Lo que los Agent Teams NO Hacen

| Limitación | Qué Significa | Mitigación |
|------------|---------------|-----------|
| **3x tokens** | Cada agente = llamada separada al modelo = 3x costo | Reservar para tareas de alto riesgo (pre-release, PRs de seguridad, no correcciones de typos) |
| **Spam de Idle** | Los agentes muestran mensajes "Idle" durante la coordinación | Comportamiento normal, no es un bug, ignora el spam |
| **Experimental** | Research preview = estabilidad no garantizada | Espera bugs, no dependas de agent teams para flujos de trabajo críticos de producción |
| **Overhead de coordinación** | 3-5 agentes máximo, no 10 (la complejidad de coordinación crece) | Quédate con 2-4 agentes, evita prompts de "equipo de 10" |
| **Aislamiento de contexto** | Los agentes no ven los descubrimientos de los demás (trabajan independientemente) | Claude sintetiza los hallazgos, pero los agentes no pueden construir sobre el trabajo del otro durante la tarea |

### Señales de Alerta: Cuándo NO Usar

❌ **Tarea simple** (<5 archivos, <100 líneas, 1 dominio)
- Ejemplo: Corregir typo en README.md
- Por qué evitar: 3x tokens para una tarea de 10 segundos = desperdicio

❌ **Flujo de trabajo secuencial** (el paso B depende del resultado del paso A)
- Ejemplo: Implementar feature → Escribir tests → Desplegar
- Por qué evitar: Los agentes trabajan en paralelo, no manejan dependencias

❌ **Presupuesto ajustado** (3x tokens, optimizar costos)
- Ejemplo: Proyecto personal con créditos de API limitados
- Por qué evitar: Agent teams = lujo para tareas de alto riesgo, no flujo de trabajo diario

❌ **Escritura intensiva** (muchas ediciones al mismo archivo)
- Ejemplo: Refactorizar toda la estructura del código
- Por qué evitar: Conflictos de merge, overhead de coordinación, agentes pisándose entre sí

❌ **Revisión de bajo riesgo** (PR interno, contribuidor de confianza, cambio simple)
- Ejemplo: Miembro del equipo corrige un bug pequeño
- Por qué evitar: Excesivo, revisión con un solo agente es más rápida + económica

### Cuándo SÍ Deberías Usar (a pesar de los costos)

✅ **Alto riesgo** (release a producción, código sensible de seguridad, contribuidor externo)
✅ **Multi-dominio** (Rust + Security + Performance = puntos ciegos)
✅ **Compatible con paralelismo** (tareas independientes, sin dependencias secuenciales)
✅ **Consistencia crítica** (sincronización entre archivos, conteos, versiones)
✅ **Oportunidad de aprendizaje** (entender puntos ciegos, mejorar prompts)

---

## Resumen: Referencia Rápida

### Configuración (5 min una vez)

```bash
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
claude
> Are agent teams enabled?  # Verificar
```

### Cuándo Usar (regla de decisión)

**SÍ si**:
- Alto riesgo + Multi-dominio + Compatible con paralelismo

**NO si**:
- Tarea simple + Secuencial + Presupuesto ajustado

### Patrones (4 listos para usar)

1. **Revisión Pre-Release** (Guide) → Accuracy + Consistency + Breaking
2. **Sincronización del Landing** (Guide) → Guide scanner + Landing scanner
3. **Actualización de Docs Multi-Archivo** (Guide) → Content + Index + Consistency
4. **Revisión de PR de Seguridad** (RTK) → Rust + Security + Performance

### Métricas (rastrea el ROI)

- Convergencia: >50% (hallazgos por 2+ agentes)
- Insights únicos: Cada agente ≥1
- Falsos positivos: <20%
- Ahorro de tiempo: 60-70%
- Detección de bugs: >80%

### Señales de Alerta (evita desperdicios)

- ❌ Tarea simple (<5 archivos)
- ❌ Flujo de trabajo secuencial
- ❌ Presupuesto ajustado
- ❌ Escritura intensiva (conflictos de merge)

---

## Próximos Pasos

1. **Prueba la primera prueba** (5 min de configuración + tarea simple de 2 agentes)
2. **Elige 1 patrón** de tu proyecto (Guide o RTK)
3. **Mide las métricas** (convergencia, insights únicos, tiempo ahorrado)
4. **Ajusta los prompts** basándote en los resultados
5. **Lee la documentación completa** para patrones avanzados: [Agent Teams](./agent-teams.md)

**¿Tienes preguntas?** Consulta la [documentación completa](./agent-teams.md) para:
- Inmersión profunda en la arquitectura (cómo funciona la coordinación por git)
- Casos de uso avanzados (15+ escenarios de producción)
- Solución de problemas (problemas comunes + soluciones)
- Mejores prácticas (tamaño del equipo, diseño de prompts, resolución de conflictos)
