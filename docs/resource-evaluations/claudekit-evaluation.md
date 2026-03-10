# Evaluación de Recurso: ClaudeKit

**Recurso**: [carlrannaberg/claudekit](https://github.com/carlrannaberg/claudekit)
**Tipo**: Paquete npm / wrapper CLI
**Fecha de evaluación**: 2026-02-02
**Evaluador**: Análisis automatizado + revisión manual
**Decisión**: Patrones extraídos, herramienta no mencionada

---

## Datos Rápidos

| Métrica | Valor |
|---------|-------|
| Stars | 571 |
| Forks | 94 |
| Licencia | MIT |
| Lenguaje | TypeScript |
| Creado | Julio 2025 |
| Última actividad | Enero 2026 |
| Paquete npm | `claudekit` |
| Requisitos | Node 20+ |

---

## Resumen de Puntuación

| Dimensión | Puntuación | Peso | Ponderado |
|-----------|-----------|------|-----------|
| **Precisión** | 4/5 | 30% | 1.20 |
| **Profundidad** | 2/5 | 25% | 0.50 |
| **Practicidad** | 3/5 | 20% | 0.60 |
| **Unicidad** | 2/5 | 15% | 0.30 |
| **Mantenibilidad** | 2/5 | 10% | 0.20 |
| **TOTAL** | **2.8/5** | 100% | **2.8** |

**Puntuación Final**: **3/5** (Valor Moderado - redondeado hacia arriba por patrones accionables)

---

## Qué es ClaudeKit

ClaudeKit es un wrapper npm alrededor de Claude Code que:
- Proporciona 32 plantillas de subagentes pre-construidas
- Implementa gestión de checkpoints vía git stash
- Agrega hooks de pipeline de validación (typecheck, lint, test)
- Implementa protección de archivos vía `.agentignore`
- Agrega comandos de desarrollo orientado a specs
- Proporciona un DSL de codebase-map para inyección estática de contexto
- Incluye hook de "thinking-level" (palabras clave megathink/ultrathink)

**Idea central**: Automatizar patrones comunes que Claude Code soporta pero no configura por defecto.

---

## Desglose de Puntuación

### Precisión: 4/5

**Lo que es correcto**:
- Git stash como mecanismo de checkpoint ✅
- Patrones de hooks PreToolUse/PostToolUse ✅
- Concepto de protección de archivos ✅
- Concepto de pipeline de validación ✅

**Lo que es incorrecto**:
- El hook de "thinking-level" es **factualmente obsoleto** desde Opus 4.5 (el thinking está siempre activo, las palabras clave son cosméticas)
- Codebase-map contradice la arquitectura "Search Don't Index" de Claude Code

**Veredicto**: Conceptos mayormente precisos, pero 2 errores significativos.

### Profundidad: 2/5

**Áreas superficiales**:
- Los 32 subagentes son de una línea ("You are a Rust expert")
- Sin discusión de modos de fallo de hooks, rendimiento o casos extremos
- Sin explicación de cuándo usar checkpoints vs branches
- Sin guía de hooks async vs sync

**Veredicto**: Amplitud sobre profundidad. Patrones útiles pero explicaciones superficiales.

### Practicidad: 3/5

**Práctico**:
- El flujo de trabajo de checkpoint es inmediatamente utilizable ✅
- Los hooks son plantillas funcionales ✅
- npm install facilita la configuración ✅

**Poco práctico**:
- Requiere instalación global de npm (dependencia)
- Se rompe si el paquete es abandonado o tiene breaking changes
- Codebase-map agrega 9K+ de contexto estático (desperdicio de tokens)

**Veredicto**: Bueno para prototipado rápido, riesgoso para uso a largo plazo.

### Unicidad: 2/5

**No es único**:
- Los hooks están documentados en nuestra guía (Sección 7)
- Los subagentes están cubiertos en la Sección 9.18
- El desarrollo orientado a specs está en methodologies.md

**Único**:
- Checkpoint automático en evento Stop (no lo teníamos)
- File-guard unificado con detección de bypass (teníamos partes, no unificado)
- Test-on-change con detección inteligente (no lo teníamos automatizado)

**Veredicto**: 70% de solapamiento con la guía existente, 30% de automatización novedosa.

### Mantenibilidad: 2/5

**Preocupaciones**:
- Última actividad: enero 2026 (¿reciente pero desacelerándose?)
- Hook de thinking-level ya obsoleto (muestra retraso en mantenimiento)
- El wrapper npm crea dependencia de paquete de terceros
- Breaking changes en Claude Code podrían romper ClaudeKit

**Veredicto**: Riesgo de mantenimiento para proyectos a largo plazo.

---

## Lo que Ya Cubrimos Mejor

| Tema | Nuestra Guía | ClaudeKit | Ganador |
|------|-------------|-----------|---------|
| Hooks (todos los eventos) | Sección 7 (775 líneas, 25 plantillas) | Wrapper con config JSON | **Guía** |
| Subagentes | Sección 9.18 (650 líneas, 6 plantillas profundas) | 32 plantillas superficiales | **Guía** |
| Desarrollo orientado a specs | methodologies.md (824 líneas) | 4 comandos (spec:create/validate/decompose/execute) | **Guía** |
| Revisión multi-agente | Flujo de trabajo Pat Cullen + loop de convergencia | 6 agentes paralelos (básico) | **Guía** |
| Arquitectura | architecture.md (completo) | Ninguno | **Guía** |
| Niveles de thinking | Preciso post-Opus 4.5 (línea 9303) | Hook megathink obsoleto | **Guía** |

**Conclusión**: ClaudeKit es una capa de atajos sobre conceptos que ya documentamos con más profundidad.

---

## 3 Brechas Identificadas (Accionables)

### Brecha 1: Flujo de Trabajo de Auto-Checkpoint ⭐ PRIORIDAD ALTA

**Lo que hace ClaudeKit**:
- Hook Stop que auto-crea git stash al finalizar sesión
- Nombrado: `claude-checkpoint-{branch}-{timestamp}`
- Slash commands: `/checkpoint:create`, `/checkpoint:restore`, `/checkpoint:list`

**Lo que nos faltaba**:
- Plantilla de hook para auto-checkpoint
- Flujo de trabajo estructurado: crear → experimentar → restaurar
- Guía de checkpoint vs branching

**Acción tomada**:
- ✅ Creado `examples/hooks/bash/auto-checkpoint.sh`
- ✅ Agregada Sección 2.4 "Checkpoint Pattern" (~40 líneas)
- ✅ Documentado cuándo usar checkpoints vs branches

**Impacto**: Permite experimentación segura sin la sobrecarga de branches.

---

### Brecha 2: Hook de Pipeline de Validación ⭐ PRIORIDAD MEDIA

**Lo que hace ClaudeKit**:
- Hooks PostToolUse separados para typecheck, lint, test
- Se ejecutan automáticamente después de cada Edit/Write

**Lo que nos faltaba**:
- Plantilla de hook para `typecheck-on-save.sh`
- Plantilla de hook para `test-on-change.sh` (con detección inteligente de archivo de test)
- Patrón para encadenar pasos de validación

**Acción tomada**:
- ✅ Creado `examples/hooks/bash/typecheck-on-save.sh`
- ✅ Creado `examples/hooks/bash/test-on-change.sh`
- ✅ Agregada Sección 7.5 "Validation Pipeline Pattern" (~80 líneas)

**Impacto**: Ciclo de feedback inmediato para calidad de código sin ejecución manual de tests.

---

### Brecha 3: Protección de Archivos Unificada ⭐ PRIORIDAD MEDIA

**Lo que hace ClaudeKit**:
- Archivo `.agentignore` con sintaxis gitignore
- 195 patrones por defecto
- Detección de expansión de variables Bash

**Lo que nos faltaba**:
- Estrategia unificada combinando permissions.deny + hooks + .agentignore
- Detección sofisticada de bypass (expansión de variables, sustitución de comandos)
- Plantilla completa con las 3 capas

**Acción tomada**:
- ✅ Creado `examples/hooks/bash/file-guard.sh`
- ✅ Agregada Sección 7.4 "File Protection Strategy" (~90 líneas)
- ✅ Referencias cruzadas con security-hardening.md

**Impacto**: Protección de archivos en profundidad con detección de bypass.

---

## Lo que Ignoramos (Deliberadamente)

| Función de ClaudeKit | Por Qué la Omitimos |
|----------------------|---------------------|
| Codebase-map (inyección DSL/tree) | Anti-patrón para la arquitectura "Search Don't Index" de Claude Code. 9K de contexto estático es desperdicio de tokens. |
| Herramienta de migración AGENTS.md | Ya cubierto en ai-ecosystem.md:1260. Un simple `ln -s` es suficiente. Usar npm es excesivo. |
| 32 subagentes pre-construidos | Líneas superficiales de una línea. Nuestras 6 plantillas (Sección 9.18) son más profundas y pedagógicas. |
| Oracle (integración GPT-5) | Fuera de alcance - documentamos Claude Code, no puentes a otros LLMs. |
| STM (Simple Task Master) | Claude Code tiene TodoWrite/TaskCreate nativamente. STM es una capa redundante. |
| Comando Dev cleanup | Trivial - `find . -name "*.tmp" -delete` no necesita una sección. |
| npm install global | Documentamos patrones, no paquetes. Sobrevive al abandono de herramientas. |

**Justificación**: Extraer patrones, ignorar detalles de implementación que acoplan a un paquete específico.

---

## Recomendación: Patrones, No Paquete

**NO mencionar ClaudeKit en la guía**. Razones:

1. **Riesgo de mantenimiento**: El paquete puede convertirse en abandonware (última actividad: ene 2026)
2. **Funciones obsoletas**: Hook de thinking-level ya desactualizado (demuestra mantenimiento inestable)
3. **Anti-patrones**: Codebase-map contradice la arquitectura de Claude Code
4. **Acoplamiento de dependencia**: Paquete npm crea dependencia frágil
5. **Somos mejores**: Nuestra documentación sobrevive a la deprecación del paquete

**En su lugar**: Implementar las 3 brechas como **contenido original** inspirado en patrones (no en la herramienta).

---

## Estrategia de Integración

### Archivos Modificados

| Archivo | Cambio | Líneas | Estado |
|---------|--------|--------|--------|
| `examples/hooks/bash/auto-checkpoint.sh` | CREAR | 40 | ✅ Hecho |
| `examples/hooks/bash/typecheck-on-save.sh` | CREAR | 35 | ✅ Hecho |
| `examples/hooks/bash/test-on-change.sh` | CREAR | 45 | ✅ Hecho |
| `examples/hooks/bash/file-guard.sh` | CREAR | 60 | ✅ Hecho |
| `guide/ultimate-guide.md` Sección 2.4 | EDITAR +40 | +40 | ✅ Hecho |
| `guide/ultimate-guide.md` Sección 7.4 | EDITAR +90 | +90 | ✅ Hecho |
| `guide/ultimate-guide.md` Sección 7.5 | EDITAR +80 | +80 | ✅ Hecho |
| `docs/resource-evaluations/claudekit-evaluation.md` | CREAR | 90 | ✅ Hecho (este archivo) |

**Impacto total**: +4 plantillas de hooks, +210 líneas de contenido en la guía, evaluación estructurada.

---

## Lista de Verificación

- [x] 4 nuevos scripts de hooks creados
- [x] Todos los scripts son ejecutables (`chmod +x`)
- [x] Numeración de secciones preservada (2.4, 7.4, 7.5)
- [x] Referencias cruzadas agregadas (security-hardening.md)
- [x] Conteo de plantillas incrementado en 4
- [ ] Verificación de sincronización del landing (si el conteo de plantillas importa)
- [ ] Verificación de bump de versión (si el cambio de contenido lo justifica)

---

## Referencias

- **Fuente**: https://github.com/carlrannaberg/claudekit
- **npm**: https://www.npmjs.com/package/claudekit
- **Licencia**: MIT
- **Secciones Relacionadas de la Guía**:
  - Sección 2.4: Rewind & Checkpoint
  - Sección 7.4: Security Hooks (File Protection)
  - Sección 7.5: Hook Examples (Validation Pipeline)
  - security-hardening.md: Guía completa de endurecimiento de seguridad

---

## Registro de Cambios

**2026-02-02**: Evaluación inicial
- Puntuación 3/5 (Valor Moderado)
- 3 brechas accionables identificadas
- Las 3 brechas implementadas como contenido original
- Decisión: Extraer patrones, no mencionar la herramienta
