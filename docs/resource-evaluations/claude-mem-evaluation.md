# Evaluación de Recurso: claude-mem

**Recurso**: thedotmack/claude-mem - Memoria Persistente para Claude Code
**URL**: https://github.com/thedotmack/claude-mem
**Tipo**: Plugin / Servidor MCP
**Evaluado**: 2026-02-10
**Evaluador**: Florian BRUNIAUX + Claude (Anthropic)

---

## Resumen Rápido

**Puntuación**: **4/5** (Alto Valor - Integrar dentro de 1 semana)

Claude-mem es un plugin de Claude Code que proporciona **memoria automática de sesión** mediante captura comprimida por IA del uso de herramientas, observaciones y decisiones. Llena una brecha en la guía: mientras que Serena (memoria de símbolos) y grepai (búsqueda semántica) están documentados, la **captura automática de sesiones** no lo está.

**Estadísticas Clave** (verificadas 2026-02-10):
- 26.5k stars en GitHub, 1.8k forks
- 181 releases, 46 contribuidores
- Última versión: v9.1.1 (7 feb 2026)
- Licencia: AGPL-3.0 + PolyForm Noncommercial

---

## Resumen del Contenido

**Lo que hace claude-mem**:

1. **Captura Automática**: Se engancha al ciclo de vida de Claude Code (SessionStart, PostToolUse, Stop, SessionEnd) para registrar todas las operaciones de herramientas
2. **Compresión por IA**: Usa Claude para generar resúmenes semánticos de observaciones (~10x reducción de tokens)
3. **Búsqueda Híbrida**: Texto completo + búsqueda vectorial (Chroma) + consultas en lenguaje natural
4. **Revelación Progresiva**: Recuperación en 3 capas (search → timeline → get_observations) ahorra 95% de tokens
5. **Dashboard Web**: UI en tiempo real en `http://localhost:37777` para explorar el historial de sesiones
6. **Inyección Automática**: Contexto relevante auto-inyectado al inicio de sesión

**Arquitectura**:
```
Lifecycle Hooks → Captura de observaciones → Compresión por IA (Claude)
                                                    ↓
                                           Almacenamiento SQLite
                                                    ↓
                                         Indexación vectorial Chroma
                                                    ↓
                                         Inyección al inicio de sesión
```

**Afirmaciones de rendimiento** (de artículos, no verificadas independientemente):
- Revelación progresiva: 10x reducción de tokens
- Endless Mode (beta): 95% reducción de contexto → 20x más llamadas de herramientas antes de los límites
- Costo: ~$0.15 por 100 observaciones procesadas

---

## Puntuación de Relevancia: 4/5

### ¿Por Qué 4/5 (Alto Valor)?

**✅ Fortalezas**:

1. **Brecha Identificada**: La guía documenta Serena (memoria de símbolos, manual) y grepai (búsqueda semántica) pero **no la captura automática de sesiones**
2. **Adopción Masiva**: 26.5k stars, 181 releases, 46 contribuidores activos
3. **Listo para Producción**: Licencia AGPL-3.0, API estable, mantenimiento activo
4. **Complementario**: No reemplaza herramientas existentes, las mejora
5. **Eficiencia de Tokens**: El patrón de revelación progresiva es valioso para la gestión de contexto

**⚠️ ¿Por Qué No 5/5?**:

1. **Patrón Parcialmente Cubierto**: `write_memory()` de Serena existe para memoria manual, así que la brecha es "automática" no "memoria"
2. **Restricciones AGPL-3.0**: Limitaciones de uso comercial, requisitos de divulgación de código fuente
3. **Costos Ocultos**: $0.15/100 observaciones no documentado en el README oficial
4. **Solo CLI**: Sin interfaz web, sin sincronización en la nube, sin soporte multi-máquina
5. **Caso de Uso de Nicho**: Beneficia a usuarios con >10 sesiones/semana, menos valioso para usuarios ocasionales

### Comparación con la Cobertura Existente

| Aspecto | Este Recurso (claude-mem) | Nuestra Guía (v3.23.4) |
|---------|----------------------------|---------------------|
| **Captura automática de sesiones** | ✅ Función principal | ❌ **Faltante** |
| **Seguimiento de uso de herramientas** | ✅ Basado en hooks | ➕ Documentado (arquitectura de hooks) pero sin herramienta específica |
| **Revelación progresiva** | ✅ Flujo de trabajo de 3 capas | ❌ Patrón no documentado |
| **Memoria entre sesiones** | ✅ Inyección automática | ➕ Parcial (Serena manual, no automática) |
| **Dashboard web** | ✅ UI en tiempo real | ❌ Faltante |
| **Patrones de eficiencia de tokens** | ✅ 95% de reducción | ➕ Documentado (gestión de contexto) pero no de esta magnitud |
| **Implicaciones de licencia AGPL** | ⚠️ Restricciones | ❌ **Faltante** (consideraciones de licencia) |
| **Costo**: Compresión por API | ⚠️ $0.15/100 obs | ❌ **Faltante** (costos ocultos) |
| **Limitaciones de plataforma** | ⚠️ Solo CLI | ❌ **Faltante** |

**Resumen**: La guía cubre los bloques de construcción (hooks, MCP, Serena) pero **carece de solución integrada** que claude-mem proporciona. La brecha es moderada (no crítica) porque los patrones existen, pero la captura automática agrega valor significativo.

---

## Recomendaciones de Integración

### Dónde Documentar

**Recomendado**: **Sección 8.2.5** (después de grepai) en `guide/ultimate-guide.md` ~línea 8463

**Estructura**:

```markdown
## 8.2.5 claude-mem (Automatic Session Capture)

### Architecture & Features
- Integración de lifecycle hooks
- Flujo de trabajo de compresión por IA
- Patrón de revelación progresiva
- Visión general del dashboard web

### Installation & Setup
- Instalación desde el marketplace de plugins
- Opciones de configuración
- Controles de privacidad (etiquetas <private>)

### Usage Patterns
- Flujo de trabajo de inyección automática
- Consultas en lenguaje natural
- Navegación en Web UI

### Cost & Privacy Considerations
- Costos de compresión por API ($0.15/100 obs)
- Implicaciones de licencia AGPL-3.0
- Localidad de datos (SQLite + Chroma)
- Etiquetas de privacidad para contenido sensible

### Decision Matrix: vs Serena vs grepai
| Necesidad | Herramienta | Justificación |
|-----------|-------------|---------------|
| Captura automática de uso de herramientas | claude-mem | Cero esfuerzo manual |
| Navegación con conciencia de símbolos | Serena | Edición precisa |
| Descubrimiento semántico | grepai | Búsqueda basada en intención |
| Almacenamiento manual de decisiones | Serena | Control explícito |

### Hybrid Workflows
- claude-mem + Serena (captura automática + decisiones manuales)
- claude-mem + grepai (historial de sesiones + búsqueda semántica)
- Stack completo: rg → grepai → Serena → claude-mem
```

**Tamaño**: 300-400 líneas (no 800 como se propuso inicialmente)

### Archivos a Crear/Modificar

1. **guide/ultimate-guide.md**
   - Agregar Sección 8.2.5 (~300 líneas)
   - Actualizar Sección 2.2 (Memoria de Sesión vs Persistente) con referencia a claude-mem

2. **machine-readable/reference.yaml**
   ```yaml
   claude_mem: "guide/ultimate-guide.md:8463"
   claude_mem_architecture: "guide/ultimate-guide.md:8470"
   claude_mem_progressive_disclosure: "guide/ultimate-guide.md:8520"
   claude_mem_dashboard: "guide/ultimate-guide.md:8550"
   claude_mem_vs_serena: "guide/ultimate-guide.md:8600"
   claude_mem_installation: "/plugin marketplace add thedotmack/claude-mem"
   claude_mem_repo: "https://github.com/thedotmack/claude-mem"
   claude_mem_stars: "26.5k"
   claude_mem_license: "AGPL-3.0"
   claude_mem_score: "4/5"
   ```

3. **examples/plugins/claude-mem.md** (plantilla de instalación)

4. **CHANGELOG.md**
   ```markdown
   ## [3.24.0] - 2026-02-XX

   ### Added
   - **Section 8.2.5**: claude-mem plugin documentation
   - Memory Stack Patterns (claude-mem + Serena + grepai integration)
   - Decision matrix for memory tools
   ```

### Prioridad

**Alto Valor** - Integrar dentro de **1 semana**

**Justificación**:
- Llena una brecha genuina (captura automática no documentada)
- Adopción masiva por la comunidad (26.5k stars)
- Complementario a herramientas existentes
- PERO no "Crítico" (5/5) porque los patrones existen parcialmente

---

## Análisis Técnico: claude-mem vs Serena vs grepai

### Comparación de Arquitectura

| Aspecto | claude-mem | Serena | grepai |
|---------|-----------|---------|--------|
| **Propósito** | Captura de sesiones | Memoria de símbolos | Búsqueda semántica |
| **Disparador** | Auto (hooks) | API manual | CLI manual |
| **Almacenamiento** | SQLite + Chroma | `.serena/memories/` | Vectores Ollama |
| **Tecnología** | Compresión por IA | Almacén clave-valor | Embeddings |
| **Indexación** | Eventos de sesión | Símbolos del proyecto | Archivos de código |
| **Consulta** | Lenguaje natural | Búsqueda por clave | Búsqueda semántica |
| **Dashboard** | ✅ Web UI | ❌ No | ❌ No |
| **Costo** | $0.15/100 obs | Gratis (local) | Gratis (local) |
| **Privacidad** | ✅ Local | ✅ Local | ✅ Local |

### Matriz de Casos de Uso

| Necesidad | Herramienta | Ejemplo |
|-----------|-------------|---------|
| "¿Qué hicimos ayer?" | claude-mem | Auto-inyectar contexto anterior |
| "Buscar función login" | Serena | `find_symbol --name "login"` |
| "¿Quién llama a esta función?" | grepai | `grepai trace callers "login"` |
| "Registrar decisión de arquitectura" | Serena | `write_memory("auth", "JWT")` |
| "Buscar código que haga X" | grepai | `grepai search "payment validation"` |
| "Resumen de todas las sesiones" | claude-mem | Dashboard web + búsqueda |
| "Patrón exacto 'authenticate'" | rg (nativo) | `rg "authenticate" --type ts` |

### Patrón Memory Stack (Propuesto)

```
┌─────────────────────────────────────────────────────────┐
│           Memory Stack (4 capas)                         │
├─────────────────────────────────────────────────────────┤
│ Capa 4: Captura de Sesiones → claude-mem (automática)   │
│ Capa 3: Memoria de Símbolos → Serena (decisiones manuales) │
│ Capa 2: Búsqueda Semántica  → grepai (descubrimiento)  │
│ Capa 1: Búsqueda Exacta     → rg (nativo, rápido)      │
└─────────────────────────────────────────────────────────┘
```

**Ejemplo de Flujo de Trabajo Integrado**:

```bash
# Escenario: Refactorizar módulo de autenticación después de 3 días

# 1. CONTEXTO AUTOMÁTICO (claude-mem)
# Al inicio de sesión, Claude inyecta:
# "3 sesiones anteriores exploraron el módulo auth.
#  Decisión: Migrar a JWT.
#  Archivos modificados: auth.service.ts, session.middleware.ts"

# 2. DECISIONES DE ARQUITECTURA (Serena)
serena list_memories
# → "auth_decision: Use JWT for stateless API (2026-02-07)"

serena read_memory("auth_decision")

# 3. DESCUBRIMIENTO SEMÁNTICO (grepai)
grepai search "JWT token validation"
# → Encuentra validateJWT() en auth.service.ts

# 4. DEPENDENCIAS (grepai trace)
grepai trace callers "validateJWT"
# → Llamado por: ApiGateway, AdminPanel, UserController

# 5. BÚSQUEDA EXACTA (rg)
rg "validateJWT" --type ts -A 5
```

**Resultado**: Contexto completo sin releer todos los archivos, refactorización segura.

---

## Resultados del Fact-Check

| Afirmación | Fuente | Verificada | Notas |
|------------|--------|-----------|-------|
| **26.5k stars** | GitHub (WebFetch 2026-02-10) | ✅ | Perplexity tenía 15.6k (desactualizado) |
| **1.8k forks** | GitHub | ✅ | Confirmado |
| **181 releases** | GitHub | ✅ | Perplexity tenía 174 (desactualizado) |
| **46 contribuidores** | GitHub | ✅ | Perplexity tenía 22 (desactualizado) |
| **Licencia AGPL-3.0** | README de GitHub | ✅ | + PolyForm Noncommercial para ragtime/ |
| **Última: v9.1.1 (7 feb 2026)** | Releases de GitHub | ✅ | Activo |
| **Objetivo: Claude Code** | README de GitHub | ✅ | Principal (+ soporte secundario Desktop) |
| **La guía no documenta Serena** | grep en ultimate-guide.md | ❌ **FALSO** | 10 ocurrencias encontradas |
| **La guía no documenta grepai** | grep en ultimate-guide.md | ❌ **FALSO** | 22 ocurrencias encontradas |
| **Revelación progresiva 10x** | Perplexity + artículos | ⚠️ | Afirmación verificada pero métrica aproximada |
| **$0.15/100 observaciones** | Artículos externos | ⚠️ | No encontrado en el README oficial |
| **95% Endless Mode** | Artículos | ⚠️ | Afirmación beta, no verificada independientemente |

**Correcciones Aplicadas**:

1. **Análisis de brechas corregido**: La guía SÍ documenta Serena (líneas 686, 762, 765, 770, 775, 779, 968, 1521, 1532) y grepai (22 menciones). La brecha **no es "sin documentación de memoria"** sino **"sin solución de captura automática"**.

2. **Estadísticas verificadas**: 26.5k stars (Perplexity desactualizado), 181 releases, 46 contribuidores.

3. **Objetivo del producto**: Claude Code (principal), sin confundir con Desktop.

4. **Fiabilidad de Perplexity**: Datos desactualizados detectados → siempre verificar GitHub directamente para estadísticas críticas.

---

## Limitaciones y Consideraciones

### Limitaciones de claude-mem

1. **Licencia AGPL-3.0**
   - Las modificaciones requieren divulgación de código fuente
   - El despliegue en red requiere AGPL
   - Restricciones de uso comercial

2. **Costos Ocultos**
   - $0.15 por 100 observaciones (compresión por API)
   - No documentado en el README oficial
   - Puede acumularse en proyectos grandes

3. **Solo CLI**
   - Sin soporte de interfaz web
   - Sin sincronización en la nube entre máquinas
   - Sin integración con VS Code

4. **Etiquetas de Privacidad Manuales**
   - Se requieren etiquetas `<private>` para contenido sensible
   - Olvidar las etiquetas → datos sensibles en la DB
   - Sin detección automática de secretos

### Solapamientos con Herramientas Existentes

La guía ya documenta:
- Búsqueda de sesiones (`guide/observability.md:29`)
- Migración de sesiones (`guide/observability.md:175`)
- Gestión de contexto (`/compact`, `/clear`)

**Pregunta**: ¿claude-mem proporciona suficiente **valor incremental** para justificar 300-400 líneas?

**Respuesta**: Sí, porque:
- ✅ Captura **automática** (vs Serena manual)
- ✅ Compresión por IA (vs sesiones raw)
- ✅ Dashboard web (vs solo CLI)
- ✅ Revelación progresiva (eficiencia de tokens)

---

## Resultados del Cuestionamiento del Technical Writer

**ID del Agente**: ac8e0c6

**Resumen del Cuestionamiento**:

El agente technical-writer cuestionó la puntuación inicial de 5/5, identificando:

1. **Premisa falsa**: "La guía no documenta Serena/grepai" → **FALSO** (ambos documentados)
2. **Contradicciones de estadísticas**: 15.6k vs 26.5k stars → Requirió verificación
3. **Confusión de producto**: Aclarado Claude Code vs Claude Desktop como objetivo
4. **Problemas de dimensionamiento**: 800 líneas sobredimensionado → Reducido a 300-400 líneas
5. **Urgencia cuestionada**: <24h poco realista → Cambiado a 1 semana

**Resultado**: Puntuación ajustada de 5/5 → 4/5 basado en:
- La brecha es real pero **moderada** (Serena/grepai existen, captura automática faltante)
- AGPL-3.0 + costos ocultos + solo CLI = limitaciones
- Herramienta complementaria, no infraestructura crítica

---

## Recursos Externos

**Artículos**:
- [Corti.com: Claude-Mem Deep Dive](https://corti.com/claude-mem-persistent-memory-for-ai-coding-assistants/) (2026-02-03)
- [yuv.ai: Persistent Memory Guide](https://yuv.ai/blog/claude-mem) (2026-02-05)
- [byteiota: Progressive Disclosure Analysis](https://byteiota.com/claude-mem-persistent-memory-for-claude-code/) (2026-02-04)

**Videos**:
- [YouTube: 5-Minute Setup Guide](https://www.youtube.com/watch?v=ryqpGVWRQxA) (2026-02-06)
- [YouTube: Unlimited Memory Demo](https://www.youtube.com/watch?v=qhuS__jC4n8) (2026-02-05)

**GitHub**:
- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
- [Release Notes v9.1.1](https://github.com/thedotmack/claude-mem/releases/tag/v9.1.1)

**Benchmarks**:
- No se encontraron benchmarks independientes a fecha de 2026-02-10
- Afirmaciones de artículos: "95% de reducción de contexto, 20x llamadas de herramientas" (no verificado)
- Revelación progresiva: "10x reducción de tokens" (plausible basado en la arquitectura)

---

## Decisión

**Puntuación**: **4/5** (Alto Valor - Integrar dentro de 1 semana)

**Acción**:
1. Integrar Sección 8.2.5 en `guide/ultimate-guide.md` (300-400 líneas)
2. Actualizar `machine-readable/reference.yaml` con entradas de claude-mem
3. Crear plantilla de plugin en `examples/plugins/claude-mem.md`
4. Agregar a CHANGELOG.md v3.24.0

**Confianza**: Alta (estadísticas verificadas, arquitectura comprendida, plan de integración claro)

---

**Evaluado**: 2026-02-10
**Próxima Revisión**: Antes de la integración v3.24.0
**Estado**: Aprobado para integración
