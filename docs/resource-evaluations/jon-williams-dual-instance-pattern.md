# Evaluación de Recurso: Jon Williams - Dual-Instance Planning Pattern

**Evaluado**: 2026-02-04
**Evaluador**: Claude Sonnet 4.5
**Metodología**: Flujo de trabajo de evaluación de recursos v1.0 (fetch → analizar → cuestionar → verificar hechos)

---

## Detalles del Recurso

| Campo | Valor |
|-------|-------|
| **Título** | Dual-Instance Claude Workflow (Planning + Implementation) |
| **Autor** | Jon Williams |
| **Rol** | Product Designer, UK |
| **Plataforma** | LinkedIn |
| **Fecha** | 3 de febrero de 2026 |
| **URL** | https://www.linkedin.com/posts/thatjonwilliams_ive-been-using-cursor-for-six-months-now-activity-7424481861802033153-k8bu |
| **Tipo** | Descripción de flujo de trabajo personal |
| **Contexto** | Transición de Cursor (6 meses) a Claude Code |

---

## Resumen

Jon Williams describe un flujo de trabajo de instancia dual usando dos sesiones simultáneas de Claude Code con roles distintos:

- **Claude Zero (Planificador)**: Explora el codebase, escribe planes, revisa implementaciones, nunca toca el código
- **Claude One (Implementador)**: Lee planes aprobados, implementa funcionalidades, hace commits de cambios

**Innovación clave**: Separación vertical (planificador ↔ implementador) como alternativa al escalamiento horizontal (funcionalidades en paralelo).

**Afirmaciones**:
- "Mejora masiva en calidad y velocidad" vs Cursor
- La planificación basada en entrevistas revela consideraciones pasadas por alto
- Los planes listos para agentes (rutas de archivos + números de línea) reducen el tiempo de implementación
- Estructura de directorio de planes: `Review/` → `Active/` → `Completed/`

---

## Puntuación de Evaluación: **4/5 (Alto Valor)**

### Justificación

**Inicialmente puntuado 2-3/5**, pero el cuestionamiento del agente technical-writer identificó correctamente una subvaloración:

1. **Complementa el contenido existente**: El patrón es ortogonal (escalamiento vertical vs horizontal) al patrón documentado de Boris Cherny
2. **Llena un vacío de audiencia**: Desarrolladores individuales y equipos con presupuesto limitado ($100-200/mes) vs patrón Boris ($500-1K+/mes)
3. **Patrón de ingeniería reconocido**: Two-phase commit, separación de responsabilidades aplicada a LLMs
4. **Bajo costo de integración**: ~200 líneas (1 sección + 1 archivo de flujo de trabajo)
5. **Enfoque comprobable**: Estructura de directorio concreta, flujo de trabajo claro, replicable

**No es 5/5 porque**:
- Un solo practicante (no validado por múltiples equipos aún)
- Sin métricas cuantificadas ("mejora masiva" es subjetivo)
- Post de LinkedIn (menos detallado que un artículo de blog o paper)

---

## Análisis de Brechas

### Lo que Este Recurso Cubre (Novedoso)

| Tema | Cubierto en el Recurso | Cubierto en la Guía (Antes) | ¿Brecha Llenada? |
|------|------------------------|----------------------------|-------------------|
| Flujo de trabajo de instancia dual | ✅ Detallado | ❌ No mencionado | ✅ Sí |
| Separación vertical (planificador/implementador) | ✅ Concepto central | ❌ Solo escalamiento horizontal documentado | ✅ Sí |
| Estructura de directorio de planes (Review/Active/Completed) | ✅ Explícito | ❌ Solo `.claude/plans/` mencionado | ✅ Sí |
| Multi-instancia de bajo presupuesto ($100-200/mes) | ✅ Implícito | ❌ Solo patrón de $500-1K+ documentado | ✅ Sí |
| Estructura de plan lista para agentes (rutas de archivos + números de línea) | ✅ Enfatizado | ⚠️ No enseñado como mejor práctica | ✅ Sí |
| Aprobación de planificación con humano en el bucle | ✅ Flujo de trabajo central | ⚠️ Implícito en `/plan` pero no persistente | ✅ Sí |

### Lo que la Guía Ya Cubría

| Tema | Recurso | Cobertura de la Guía |
|------|---------|---------------------|
| Base del modo `/plan` | ✅ Usado | ✅ Sección 9.1, workflows/plan-driven.md |
| Flujos de trabajo multi-instancia | ⚠️ Patrón diferente | ✅ Sección 9.17 (Boris: 5-15 instancias) |
| Planificación basada en entrevistas | ✅ Mencionado | ✅ Implícito en el comportamiento de `/plan` |
| Optimización de costos | ⚠️ Comparación necesaria | ✅ Sección 8.10 (pero sin análisis de 2 instancias) |

---

## Tabla Comparativa

### Dimensiones del Patrón

| Dimensión | Patrón Boris (Existente en la Guía) | Patrón Jon (Este Recurso) |
|-----------|--------------------------------------|---------------------------|
| **Eje de escalamiento** | Horizontal (5-15 instancias, funcionalidades paralelas) | Vertical (2 instancias, fases separadas) |
| **Objetivo principal** | Velocidad vía paralelismo | Calidad vía separación de responsabilidades |
| **Costo mensual** | $500-1,000 (Opus × 5-15) | $100-200 (Opus × 2 secuencial) |
| **Barrera de entrada** | Alta (worktrees, 2.5K CLAUDE.md, orquestación) | Baja (2 terminales, directorio Plans/) |
| **Audiencia** | Equipos, 10+ devs, alto volumen | Devs individuales, product designers, especificaciones complejas |
| **Contaminación de contexto** | Aislada por worktrees (checkouts git separados) | Aislada por separación de roles (planificador vs implementador) |
| **Rendición de cuentas** | Historial git (commits por instancia) | Humano en el bucle (aprobar planes antes de la ejecución) |
| **Herramientas requeridas** | Worktrees obligatorios | Estructura de directorio Plans/ |
| **Coordinación** | Auto-orquestada (Boris dirige 10 sesiones) | Humano como gatekeeper (mover planes entre directorios) |
| **Mejor para** | Enviar 10+ funcionalidades/día | Especificaciones complejas, calidad crítica, presupuesto <$300/mes |

**Insight clave**: Los patrones son **complementarios, no competidores**. Los equipos pueden usar la instancia dual para funcionalidades complejas y el patrón Boris para funcionalidades simples de alto volumen.

---

## Plan de Integración

### Ubicación

**Primaria**: Sección 9.17.1 "Alternative Pattern: Dual-Instance Planning (Vertical Separation)"
- **Insertado después de**: Línea 12880 (patrones de equipo Boris)
- **Antes de**: Línea 12882 (Foundation: Git Worktrees)
- **Estado**: ✅ Completado (2026-02-04)

**Secundaria**: `guide/workflows/dual-instance-planning.md`
- **Contenido**: Flujo de trabajo completo (5 fases), plantilla de plan, análisis de costos, consejos
- **Estado**: ✅ Completado (2026-02-04)

**Referencias Actualizadas**:
- ✅ `machine-readable/reference.yaml` (15 nuevas entradas)
- ✅ `guide/workflows/plan-driven.md` (sección Ver También)

### Estructura del Contenido

**Sección 9.17.1** (~350 líneas):
- Cuándo usar el patrón de instancia dual
- Instrucciones de configuración (2 instancias, estructura de directorio)
- Flujo de trabajo completo (5 fases)
- Tabla comparativa (Boris vs Jon)
- Análisis de costos (2 instancias vs bucles de corrección)
- Mejores prácticas de planes listos para agentes
- Limitaciones y consejos
- Enlaces Ver También

**Archivo de flujo de trabajo** (~750 líneas):
- Configuración detallada
- Flujo de trabajo completo con ejemplos (JWT auth)
- Plantilla de plan completa (lista para copiar y pegar)
- Desglose de costos
- Guía de solución de problemas
- Bash aliases para eficiencia

---

## Resultados de Verificación de Hechos

| Afirmación | Verificada | Fuente | Notas |
|------------|-----------|--------|-------|
| Autor: Jon Williams, Product Designer | ✅ | Perfil de LinkedIn | 1,086 seguidores, ubicado en UK |
| Fecha: 3 de febrero de 2026 | ✅ | Marca de tiempo del post | "Hace 17 horas" verificado el 2026-02-04 |
| Transición: 6 meses Cursor → Claude Code | ✅ | Apertura del post | Cita directa |
| Modelo: Opus 4.5 | ✅ | Texto del post | "Claude Code with Opus 4.5" |
| "Mejora masiva" vs Cursor | ⚠️ | Post | **No cuantificado** (no se proporcionaron métricas) |
| Flag `--plan` o Shift+Tab | ✅ | Post | Instrucciones explícitas |
| Directorio Plans/: Review/Active/Completed | ✅ | Post | Descrito explícitamente |
| Claude Zero nunca toca código | ✅ | Post | "Only review it" (cita directa) |
| Rutas de archivos + números de línea en planes | ✅ | Post | "Agent-ready plans with specific file references" |
| Preguntas de planificación estilo entrevista | ✅ | Post | "Claude interviews you about objectives" |

**Confianza**: **Alta** (todas las afirmaciones factuales verificadas vía fuente primaria)

**Limitaciones**:
- Sin métricas cuantitativas (% de mejora, tiempo ahorrado, reducción de errores)
- Un solo practicante (no replicado independientemente aún)
- Evaluación subjetiva ("mejora masiva")

---

## Resultados del Cuestionamiento (agente technical-writer)

### Críticas Clave

1. **Subestimación de puntuación**: El origen (LinkedIn vs paper académico) no debería devaluar patrones prácticos
2. **Identificación de brecha**: La guía documenta escalamiento horizontal pero no separación vertical
3. **Brecha de audiencia**: Devs individuales ($100-200/mes) desatendidos por el patrón Boris ($500-1K+)
4. **Reconocimiento de patrón**: Two-phase commit, separación de responsabilidades = principios de ingeniería establecidos
5. **Análisis de costos faltante**: La guía nunca compara "2 instancias secuenciales vs 1 instancia con correcciones"

### Aspectos Inicialmente Omitidos

- **Enlace al modo `/plan`**: La instancia dual es una extensión con humano persistente en el bucle
- **Mecanismo de reducción de errores**: Two-phase commit → menos errores acumulados
- **Directorio Plans/ como gestión de flujo de trabajo**: Review/Active/Completed = flujo de trabajo estilo Kanban
- **Señal de audiencia no-dev**: Jon es Product Designer → el patrón ayuda a usuarios no técnicos
- **Estructura lista para agentes**: Rutas de archivos + números de línea deberían enseñarse como mejor práctica

### Evaluación de Riesgo (No-Integración)

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|-------------|---------|------------|
| Brecha de audiencia (devs individuales) | 80% | Medio | ✅ Integrado |
| Patrón faltante (escalamiento vertical) | 90% | Alto | ✅ Integrado |
| Pérdida de credibilidad | 20% | Alto | ✅ Integrado + citado |
| Frustración del usuario (calidad del plan) | 50% | Medio | ✅ Archivo de flujo de trabajo creado |
| Brecha en análisis de costos | 70% | Bajo | ✅ Tabla comparativa agregada |

**Conclusión**: Integración necesaria para la completitud de la guía.

---

## Recomendaciones

### Estado: ✅ **COMPLETADO (2026-02-04)**

### Acciones Tomadas

1. ✅ **Sección 9.17.1 agregada** (~350 líneas)
   - Ubicación: Línea 12884+ en `guide/ultimate-guide.md`
   - Contenido: Resumen, configuración, flujo de trabajo, comparación, análisis de costos

2. ✅ **Archivo de flujo de trabajo creado** (~750 líneas)
   - Ubicación: `guide/workflows/dual-instance-planning.md`
   - Contenido: Flujo de trabajo detallado, plantilla de plan, ejemplos, solución de problemas

3. ✅ **Referencias actualizadas**
   - `machine-readable/reference.yaml`: 15 nuevas entradas
   - `guide/workflows/plan-driven.md`: Enlace en Ver También

4. ✅ **Atribución preservada**
   - URL de la fuente citada en ambas ubicaciones
   - Autor + fecha + contexto (transición Cursor → Claude) documentados

### Validación Futura

**Se necesita retroalimentación de la comunidad**:
- ¿Otros practicantes replican este patrón?
- ¿Métricas cuantitativas (tiempo ahorrado, reducción de errores)?
- ¿Implementaciones alternativas (automatización, herramientas)?

**Mejoras potenciales** (iteraciones futuras):
- Script bash para automatizar el movimiento de planes (Review → Active → Completed)
- Plantilla CLAUDE.md para imposición de roles
- Integración con Tasks API para seguimiento de planes
- Comparación con otros patrones de instancia dual (si surgen)

---

## Lecciones Aprendidas

### Proceso de Evaluación

1. **No subvalores fuentes no académicas**: La experiencia de practicantes desde LinkedIn puede ser altamente valiosa
2. **La ortogonalidad de patrones importa**: El patrón de Jon complementa (no compite con) el patrón Boris existente
3. **Las brechas de audiencia son críticas**: Los devs individuales merecen cobertura incluso si son una audiencia más pequeña que la empresarial
4. **Los principios de ingeniería aplican**: Two-phase commit, separación de responsabilidades = transferibles a flujos de trabajo con IA
5. **Los agentes de cuestionamiento detectan sesgos**: La puntuación inicial (2-3/5) fue corregida a 4/5 vía revisión del technical-writer

### Calidad de la Integración

**Lo que funcionó bien**:
- Archivo de flujo de trabajo completo (750 líneas) con plantillas listas para usar
- Tabla de análisis de costos (2 instancias vs correcciones) llena una brecha
- Tabla comparativa (Boris vs Jon) clarifica cuándo usar cada patrón
- Atribución preservada (URL de la fuente, autor, fecha, contexto)

**Lo que podría mejorar**:
- Scripts de automatización (bash aliases proporcionados pero sin automatización completa)
- Validación comunitaria (un solo practicante, necesita replicación)
- Benchmarks cuantitativos (afirmación subjetiva de "mejora masiva")

---

## Evaluaciones Relacionadas

- **Flujo de trabajo de Boris Cherny**: Sección 9.17, línea 12831 (patrón de escalamiento horizontal)
- **Base del Plan Mode**: Sección 9.1, línea 9616 (The Trinity)
- **Consejos del equipo (Paddo.dev)**: Referencia de evaluación en `reference.yaml` línea 456-459

---

## Metadatos

| Campo | Valor |
|-------|-------|
| **Fecha de evaluación** | 2026-02-04 |
| **Evaluador** | Claude Sonnet 4.5 |
| **Agente de cuestionamiento** | technical-writer (modo de honestidad brutal) |
| **Versión de la metodología** | Flujo de trabajo de evaluación de recursos v1.0 |
| **Estado de integración** | ✅ Completado (mismo día) |
| **Líneas agregadas (guía)** | ~350 (Sección 9.17.1) |
| **Líneas agregadas (flujo de trabajo)** | ~750 (dual-instance-planning.md) |
| **Referencias actualizadas** | 3 archivos (reference.yaml, plan-driven.md, esta evaluación) |
| **Esfuerzo total** | 2.5 horas (investigación + integración + documentación) |
| **Progresión de puntuación** | 2-3/5 (inicial) → 4/5 (post-cuestionamiento) |

---

## Conclusión

El patrón de instancia dual de Jon Williams es una **adición valiosa** al Claude Code Ultimate Guide. Llena una brecha documentada (separación vertical vs escalamiento horizontal), sirve a una audiencia desatendida (devs individuales, presupuesto de $100-200/mes), y aplica principios de ingeniería reconocidos (two-phase commit, separación de responsabilidades) a flujos de trabajo con IA.

**Puntuación: 4/5 (Alto Valor)**
**Estado: Integrado (2026-02-04)**
**Recomendación: Monitorear la adopción comunitaria y validación cuantitativa**

---

**Evaluación completada por**: Claude Sonnet 4.5
**Fecha**: 2026-02-04
**Integración completada**: Mismo día (< 3 horas)
