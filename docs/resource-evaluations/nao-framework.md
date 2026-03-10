# Evaluación de Recurso: nao Framework

**URL**: https://github.com/getnao/nao/
**Tipo**: Framework open-source para construir agentes de analítica
**Fecha de Evaluación**: 2026-02-10
**Evaluador**: Claude Code (con cuestionamiento del technical-writer)
**Guía Objetivo**: Claude Code Ultimate Guide

---

## Resumen

**nao** es un framework open-source para construir y desplegar agentes de analítica con una arquitectura de dos pasos: construir el contexto del agente vía herramientas CLI, luego desplegar una UI de chat para que los usuarios finales consulten datos conversacionalmente.

**Características Clave**:
- Constructor de contexto que soporta datos flexibles, metadatos, documentación e integraciones de herramientas
- Agnóstico de base de datos (PostgreSQL, BigQuery, Snowflake, Databricks)
- Framework de evaluación integrado con capacidades de pruebas unitarias
- Despliegue self-hosted con containerización Docker
- Visualización nativa de datos dentro de la interfaz de chat
- Stack tecnológico: Fastify, Drizzle ORM, tRPC, React, shadcn UI (TypeScript 58.9%, Python 38.5%)

---

## Puntuación de Relevancia: 3/5 (Moderado - Complemento Útil)

### Puntuación Inicial: 2/5 → Ajustada a 3/5 después del cuestionamiento técnico

**Justificación del 3/5**:

**Relevancia (+2 puntos)**:
- ✅ **Patrones de arquitectura transferibles** a agentes de Claude Code (.claude/agents/)
- ✅ **Framework de evaluación** aborda una brecha crítica en la guía (sin sección sobre evaluación de agentes)
- ✅ **Patrones de contexto de base de datos** aplicables a agentes con integraciones de BD

**Limitaciones (-2 puntos)**:
- ❌ Sin integración directa con Claude Code CLI (no es un plugin/servidor MCP)
- ❌ El alcance de despliegue (UI de chat en producción) difiere del enfoque CLI de desarrollo de la guía

**Solapamiento parcial**: Los conceptos de agentes y patrones de evaluación son transferibles, pero el producto final (UI de analítica desplegada) no es el enfoque de la guía.

---

## Análisis Comparativo

| Aspecto | nao | Guía Actual | ¿Brecha? |
|---------|-----|-------------|----------|
| **Agentes Personalizados** | ✅ Framework completo de build + deploy | ✅ Documentación extensa (.claude/agents/) | ➖ No |
| **Arquitectura de Agentes** | ➕ Patrón de constructor de contexto estructurado | ⚠️ Sin patrones de contexto complejos | ✅ **Brecha menor** |
| **Evaluación de Agentes** | ➕ Framework integrado (métricas, pruebas unitarias, feedback) | ❌ Sin mención | ✅ **Brecha crítica** |
| **Integraciones de Base de Datos** | ➕ Soporte nativo: BigQuery, Snowflake, Databricks, PostgreSQL | ✅ Mencionado (database-branch-setup.md) | ➖ No |
| **Despliegue de Agentes** | ➕ UI de chat desplegable con visualizaciones | ❌ No cubierto (enfoque CLI) | ⚠️ Fuera de alcance |
| **Específico de Analítica** | ➕ Especializado en analítica conversacional | ❌ Sin enfoque en analítica | ➖ No |
| **Gestión de Contexto** | ✅ Constructor de contexto con docs/metadatos | ✅ CLAUDE.md, .claude/rules/ | ➖ No |
| **Self-Hosted** | ✅ Docker + guías de despliegue | ✅ Mencionado (security-hardening.md) | ➖ No |

---

## Recomendaciones de Integración

**Puntuación 3/5 → Integrar (3 enfoques)**

### ✅ Prioridad 1: Sección Dedicada (Recomendado)

**Crear**: `guide/agent-evaluation.md` (~800 tokens)

**Contenido**:
- **¿Por qué Evaluar?**: Medir calidad, rastrear uso, identificar cuellos de botella
- **Métricas a Rastrear**: Tiempo de respuesta, tasa de éxito de tool calls, relevancia del contexto, tasa de errores
- **Patrones de Implementación**: Hooks de logging, agregación de métricas, pruebas A/B, recolección de feedback
- **Referencia**: Mencionar nao como framework de evaluación completo

**Tokens estimados**: 500-800
**Cronología sugerida**: Semana 1
**Punto de inserción**: Después de la sección 4 (Agents) de `guide/ultimate-guide.md`

---

### ✅ Prioridad 2: Plantilla de Agente con Evaluación (Opcional)

**Crear**: `examples/agents/analytics-with-eval/`

**Estructura**:
```
analytics-with-eval/
├── config.yaml          # Agent config
├── context.md           # Agent instructions
├── eval/
│   ├── metrics.sh       # Collect metrics
│   └── report.md        # Example report
└── hooks/
    └── post_response.sh # Log response metrics
```

**Tokens estimados**: 300-400 (código + README)
**Cronología sugerida**: Semana 2-3
**Valor**: Demuestra patrones concretos de evaluación

---

### ✅ Prioridad 3: Mención en el Ecosistema (Mínimo)

**Agregar**: Sección "Domain-Specific Agent Frameworks" en `guide/ai-ecosystem.md`

**Contenido**: 1 párrafo + enlace a nao

**Tokens estimados**: 100-150
**Cronología sugerida**: Inmediato
**Línea sugerida**: Después de la sección de frameworks de orquestación (~línea 2200)

---

## Resultados del Cuestionamiento Técnico

El agente technical-writer identificó varios sesgos en la evaluación inicial:

### Puntos Omitidos en la Evaluación Inicial

1. **Arquitectura de agentes transferible**: El patrón `context builder` de nao es aplicable a agentes de Claude Code
2. **Framework de evaluación = brecha crítica**: La guía NO tiene mención de evaluación de agentes (métricas, pruebas, feedback)
3. **Patrones de contexto de base de datos**: Los patrones para inyección de contexto desde bases de datos no están documentados

### Justificación de la Puntuación

**Corrección**: 2/5 → **3/5** (Moderado)

**Argumentos para 3/5**:
- Patrones de arquitectura transferibles (+1)
- Framework de evaluación aborda brecha identificada (+1)
- Patrones de contexto de base de datos utilizables (+0.5)
- Open-source, bien documentado (+0.5)

### La Brecha "Evaluación de Agentes" Debe Abordarse

**SÍ, la guía DEBE tener esta sección** porque:
- Los desarrolladores crean agentes sin saber cómo medir la calidad
- La documentación de Anthropic menciona evaluaciones pero no en el contexto de Claude Code
- nao demuestra que esto es factible y útil (listo para producción)

### Riesgos de la No-Integración

1. **La brecha de evaluación permanece sin documentar** → Los desarrolladores no saben cómo medir la calidad de los agentes
2. **Patrones de contexto de BD sin documentar** → Los desarrolladores reinventan patrones ya probados
3. **Pérdida de credibilidad** → Si la evaluación se convierte en estándar, la guía quedará atrasada

### Por Qué la Evaluación Inicial Estaba Sesgada

1. **Confusión entre alcance y relevancia**: Alcance diferente ≠ no relevante
2. **Enfoque en el producto final**: Se evaluó nao como *producto competidor*, no como *fuente de patrones*
3. **Subestimación de brechas**: Evaluación de agentes = brecha crítica no identificada previamente
4. **Rechazo prematuro**: "No integrar" a pesar de identificar 2 brechas mayores

**Lección**: Evaluar recursos por *patrones transferibles*, no solo integración directa.

---

## Resultados de Verificación de Hechos

Todas las afirmaciones técnicas verificadas volviendo a buscar el repositorio de GitHub:

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| TypeScript 58.9%, Python 38.5% | ✅ | Pie del repositorio |
| Stack: Fastify, Drizzle, tRPC, React, shadcn, TanStack Query | ✅ | Sección "Stack" |
| Bases de datos: PostgreSQL, BigQuery, Snowflake, Databricks | ✅ | Temas del repositorio |
| Framework de evaluación con pruebas unitarias | ✅ | Sección "Evaluation framework" |
| Integración de repositorio GitHub + bot de Slack | ✅ | Quickstart + temas |
| Containerización Docker + self-hosted | ✅ | Sección "Docker" + docs |

**Correcciones realizadas**: Ninguna (todas las afirmaciones iniciales eran precisas)

**Estadísticas que requieren investigación externa**: Ninguna (todas verificables en la página de GitHub)

---

## Decisión Final

- **Puntuación Final**: **3/5 (Moderado - Complemento Útil)**
- **Acción**: **Integrar** vía 3 enfoques (prioridad 1 + 2 + 3)
- **Confianza**: **Alta** (todas las afirmaciones verificadas ✅)

### Plan de Acción Concreto

1. **Inmediato** (hoy): Agregar mención en `guide/ai-ecosystem.md` sección "Domain-Specific Agent Frameworks"
2. **Semana 1**: Crear `guide/agent-evaluation.md` con patrones inspirados en nao
3. **Semana 2-3**: Crear plantilla `examples/agents/analytics-with-eval/` con métricas

### Valor Agregado para la Guía

- ✅ Aborda brecha crítica (evaluación de agentes)
- ✅ Agrega patrones transferibles (constructor de contexto, integraciones de BD)
- ✅ Demuestra ciclo de vida completo (build → eval → iterar)
- ✅ Referencia framework listo para producción en un dominio específico

---

## Metadatos

**Evaluación realizada con**: WebFetch (2×), Grep (3×), Task (cuestionamiento del technical-writer)
**Tiempo de evaluación**: ~15 minutos
**Calidad**: Cuestionamiento completo + verificación de hechos ✅
**Seguimiento**: Implementar recomendaciones de integración (A, B, C)
