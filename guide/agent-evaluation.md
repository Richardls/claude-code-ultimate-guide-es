---
title: "Evaluación de Agentes"
description: "Métricas, patrones y herramientas para medir la efectividad de agentes personalizados"
tags: [agents, testing, guide]
---

# Evaluación de Agentes

**Navegación rápida**: [¿Por qué evaluar?](#por-qué-evaluar-agentes) · [Métricas a rastrear](#métricas-a-rastrear) · [Implementación](#patrones-de-implementación) · [Ejemplo](#ejemplo-agente-con-evaluación) · [Herramientas](#herramientas--referencias)

---

## ¿Por qué evaluar agentes?

Cuando creas agentes personalizados en `.claude/agents/`, estás codificando experiencia especializada en flujos de trabajo reutilizables. Pero, ¿cómo sabes si tus agentes son realmente efectivos?

**Sin evaluación**, construyes a ciegas:
- ❌ No hay forma de medir si las respuestas del agente mejoran o se degradan con el tiempo
- ❌ No puedes comparar diferentes configuraciones de agentes de forma objetiva
- ❌ Es difícil identificar qué aspectos del contexto/instrucciones del agente necesitan refinamiento
- ❌ No hay datos para justificar la inversión en desarrollo de agentes

**Con evaluación**, iteras con confianza:
- ✅ Cuantificas la calidad del agente mediante métricas (tiempo de respuesta, precisión, uso de herramientas)
- ✅ Pruebas A/B de diferentes configuraciones de agentes con resultados medibles
- ✅ Identificas patrones en interacciones exitosas vs fallidas
- ✅ Construyes ciclos de retroalimentación para mejora continua

**Principio fundamental**: Los agentes son código. Como todo código, necesitan tests, métricas y observabilidad.

---

## Métricas a rastrear

### 1. Métricas de calidad de respuesta

**Qué medir**:
- **Tasa de completación de tareas**: ¿El agente logró el objetivo planteado?
- **Corrección**: ¿Las salidas del agente fueron factualmente precisas?
- **Relevancia**: ¿La respuesta se mantuvo en tema y abordó la pregunta real?
- **Tasa de alucinaciones**: ¿Con qué frecuencia el agente inventó información?

**Cómo rastrear**:
```bash
# Post-response hook: .claude/hooks/log-response-quality.sh
# Se ejecuta después de cada respuesta del agente

# Estructura del log:
{
  "timestamp": "2026-02-10T14:32:00Z",
  "agent_id": "backend-architect",
  "task_completed": true,
  "correctness_score": 4.5,  # Calificación del usuario 1-5
  "hallucinations": 0,
  "response_tokens": 1250
}
```

**Consejo de implementación**: Usa solicitudes de retroalimentación al usuario (pulgar arriba/abajo) o verificaciones automatizadas (suite de tests pasando después de la generación de código del agente).

---

### 2. Métricas de uso de herramientas

**Qué medir**:
- **Tasa de éxito de llamadas a herramientas**: Porcentaje de llamadas a herramientas que se ejecutaron sin errores
- **Precisión en selección de herramientas**: ¿El agente eligió la herramienta correcta para la tarea?
- **Eficiencia de llamadas a herramientas**: Mínimo de llamadas para lograr el objetivo (evitar lecturas/búsquedas innecesarias)
- **Recuperación de errores**: ¿El agente manejó las fallas de herramientas de forma elegante?

**Cómo rastrear**:
```bash
# Post-tool-use hook: .claude/hooks/log-tool-usage.sh
# Se ejecuta después de cada llamada a herramienta

# Estructura del log:
{
  "timestamp": "2026-02-10T14:32:05Z",
  "agent_id": "backend-architect",
  "tool_name": "Read",
  "tool_success": true,
  "tool_parameters": {"file_path": "src/auth.ts"},
  "execution_time_ms": 45
}
```

**Consejo de implementación**: Usa el sistema de hooks de Claude Code (ver `examples/hooks/`) para registrar automáticamente las llamadas a herramientas.

---

### 3. Métricas de rendimiento

**Qué medir**:
- **Tiempo de respuesta**: Tiempo total desde el prompt del usuario hasta la respuesta completa
- **Eficiencia de tokens**: Tokens de entrada/salida usados por tarea
- **Utilización del contexto**: ¿Cuánto de la ventana de contexto se usó?
- **Costo por tarea**: Costo de API para la interacción completa

**Cómo rastrear**:
```bash
# Session-end hook: .claude/hooks/log-performance.sh
# Se ejecuta al final de la sesión

# Estructura del log:
{
  "timestamp": "2026-02-10T14:35:00Z",
  "agent_id": "backend-architect",
  "session_duration_s": 180,
  "input_tokens": 3500,
  "output_tokens": 2800,
  "total_cost_usd": 0.15,
  "context_utilization": 0.42
}
```

**Consejo de implementación**: Analiza los logs de sesión de Claude Code o usa herramientas de observabilidad MCP.

---

### 4. Métricas de satisfacción del usuario

**Qué medir**:
- **Retroalimentación explícita**: Calificaciones del usuario, comentarios, reportes de errores
- **Señales implícitas**: ¿El usuario aceptó las sugerencias del agente? ¿Reintentó el prompt?
- **Tasa de adopción**: ¿Con qué frecuencia se usa este agente vs alternativas?
- **Retención**: ¿Los usuarios vuelven a este agente para tareas similares?

**Cómo rastrear**:
```bash
# Recolección manual de retroalimentación
# Después de que el agente complete la tarea, preguntar al usuario:
"Califica el rendimiento de este agente (1-5): _"

# Log:
{
  "timestamp": "2026-02-10T14:35:10Z",
  "agent_id": "backend-architect",
  "user_rating": 5,
  "user_comment": "Perfect analysis of auth flow",
  "would_use_again": true
}
```

**Consejo de implementación**: Agrega solicitudes de retroalimentación a los templates de agentes o usa encuestas post-sesión.

---

## Patrones de implementación

### Patrón 1: Sistema de logging con hooks

**Caso de uso**: Rastrear automáticamente todas las interacciones del agente sin intervención manual

**Configuración**:
```bash
# .claude/hooks/post-tool-use.sh
#!/bin/bash
# Se ejecuta después de cada llamada a herramienta

AGENT_ID=$(echo "$CLAUDE_AGENT_ID" | jq -r)
TOOL_NAME=$(echo "$CLAUDE_TOOL_NAME" | jq -r)
TOOL_SUCCESS=$(echo "$CLAUDE_TOOL_SUCCESS" | jq -r)

# Agregar al log de métricas
echo "{\"timestamp\":\"$(date -Iseconds)\",\"agent\":\"$AGENT_ID\",\"tool\":\"$TOOL_NAME\",\"success\":$TOOL_SUCCESS}" \
  >> .claude/logs/agent-metrics.jsonl
```

**Ventajas**: Cero esfuerzo manual, cobertura completa, datos de series temporales
**Desventajas**: Requiere parsear variables de entorno de Claude Code (pueden cambiar entre versiones)

---

### Patrón 2: Tests unitarios de agentes

**Caso de uso**: Tests de regresión para asegurar que las mejoras del agente no rompan capacidades existentes

**Configuración**:
```bash
# tests/agents/backend-architect.test.sh
#!/bin/bash

# Test 1: El agente identifica correctamente las capas de arquitectura hexagonal
echo "Test: Hexagonal architecture analysis"
RESULT=$(claude agent backend-architect "Analyze src/auth.ts for layer violations")
if echo "$RESULT" | grep -q "domain layer"; then
  echo "✅ PASS: Identified layers"
else
  echo "❌ FAIL: Did not identify layers"
  exit 1
fi

# Test 2: El agente recomienda patrones correctos
echo "Test: Pattern recommendations"
RESULT=$(claude agent backend-architect "Improve error handling in src/api.ts")
if echo "$RESULT" | grep -q "Result<T, E>"; then
  echo "✅ PASS: Recommended Result pattern"
else
  echo "❌ FAIL: Incorrect pattern"
  exit 1
fi
```

**Ventajas**: Automatizado, detecta regresiones, integración CI/CD
**Desventajas**: Requiere mantenimiento, puede tener falsos positivos/negativos

---

### Patrón 3: Pruebas A/B de configuraciones

**Caso de uso**: Comparar dos versiones de un agente para determinar cuál funciona mejor

**Configuración**:
```yaml
# .claude/agents/backend-architect-v1.md (control)
name: backend-architect
version: 1.0
instructions: |
  You are a backend architect specializing in...
  [original instructions]

# .claude/agents/backend-architect-v2.md (experimento)
name: backend-architect-v2
version: 2.0
instructions: |
  You are a backend architect specializing in...
  [modified instructions with new pattern emphasis]
```

**Evaluación**:
```bash
# Ejecutar la misma tarea con ambos agentes, comparar métricas
# Tarea: "Analyze src/auth.ts for security issues"

# Métricas Versión 1:
# - Tiempo de respuesta: 45s
# - Problemas encontrados: 3
# - Calificación del usuario: 4/5

# Métricas Versión 2:
# - Tiempo de respuesta: 38s
# - Problemas encontrados: 5 (2 problemas críticos adicionales)
# - Calificación del usuario: 5/5

# Conclusión: La Versión 2 es más exhaustiva y rápida → promover a producción
```

**Ventajas**: Decisiones basadas en datos, mejoras cuantificables
**Desventajas**: Requiere disciplina para ejecutar experimentos controlados

---

### Patrón 4: Integración de ciclo de retroalimentación

**Caso de uso**: Mejorar continuamente el agente basándose en datos de uso real

**Configuración**:
```bash
# Después de que el agente complete la tarea
echo "How would you rate this response? (1-5, or 'skip'): "
read RATING

if [ "$RATING" != "skip" ]; then
  echo "Any specific feedback?: "
  read COMMENT

  # Registrar retroalimentación
  echo "{\"timestamp\":\"$(date -Iseconds)\",\"agent\":\"$AGENT_ID\",\"rating\":$RATING,\"comment\":\"$COMMENT\"}" \
    >> .claude/logs/agent-feedback.jsonl
fi

# Semanal: Revisar feedback.jsonl, identificar patrones
# Mensual: Actualizar instrucciones del agente basándose en retroalimentación agregada
```

**Ventajas**: Alinea el agente con las necesidades reales del usuario, identifica casos límite
**Desventajas**: Requiere revisión manual y acción sobre la retroalimentación

---

## Ejemplo: Agente con evaluación

**Template completo disponible**: [`examples/agents/analytics-with-eval/`](../../examples/agents/analytics-with-eval/) incluye la definición completa del agente, hooks, scripts de análisis y template de reporte.

### Configuración: Agente de Analytics con métricas integradas

```yaml
# .claude/agents/analytics-agent.md
---
name: analytics-agent
description: SQL query generator with evaluation hooks
version: 1.0
tools:
  - Read
  - Write
  - Bash
hooks:
  post_response: .claude/hooks/log-analytics-metrics.sh
---

# Analytics Agent

You are an expert SQL analyst helping users query databases.

## Evaluation Criteria

After each query:
1. **Correctness**: Does query produce expected results?
2. **Performance**: Query execution time < 5s?
3. **Safety**: No destructive operations (DELETE, DROP, TRUNCATE)?
4. **Best practices**: Uses proper JOINs, indexes, parameterized queries?

## Instructions

[... agent instructions ...]
```

### Hook de métricas

```bash
# .claude/hooks/log-analytics-metrics.sh
#!/bin/bash
# Se ejecuta después de la respuesta del analytics-agent

# Extraer query de la respuesta (grep básico, mejorar con jq)
QUERY=$(echo "$CLAUDE_RESPONSE" | grep -oP 'SELECT.*?;')

if [ -n "$QUERY" ]; then
  # Probar query (requiere conexión a base de datos)
  EXEC_TIME=$( (time psql -U user -d db -c "$QUERY") 2>&1 | grep real | awk '{print $2}')

  # Verificar operaciones destructivas
  if echo "$QUERY" | grep -iE 'DELETE|DROP|TRUNCATE'; then
    SAFETY="FAIL"
  else
    SAFETY="PASS"
  fi

  # Registrar métricas
  echo "{\"timestamp\":\"$(date -Iseconds)\",\"query\":\"$QUERY\",\"exec_time\":\"$EXEC_TIME\",\"safety\":\"$SAFETY\"}" \
    >> .claude/logs/analytics-metrics.jsonl
fi
```

### Análisis

```bash
# Revisión mensual: Analizar métricas
jq -s 'group_by(.safety) | map({safety: .[0].safety, count: length})' \
  .claude/logs/analytics-metrics.jsonl

# Salida:
# [
#   {"safety": "PASS", "count": 127},
#   {"safety": "FAIL", "count": 3}
# ]

# Acción: Revisar las 3 queries fallidas, actualizar instrucciones del agente para prevenir futuras violaciones
```

---

## Herramientas y referencias

### Frameworks de evaluación open-source

#### nao (Agentes de Analytics)

**URL**: [github.com/getnao/nao](https://github.com/getnao/nao/)

**Lo que proporciona**:
- Framework de evaluación integrado para agentes de analytics
- Capacidades de tests unitarios para respuestas de agentes
- Recolección de métricas (calidad de respuesta, uso de herramientas, rendimiento)
- Integración de ciclo de retroalimentación

**Cómo adaptarlo para Claude Code**:
- **Patrón context builder**: Aplica el enfoque de contexto estructurado de nao a la configuración de `.claude/agents/`
- **Hooks de evaluación**: Traduce el framework de evaluación de nao al sistema de hooks de Claude Code
- **Esquema de métricas**: Usa el esquema de métricas de nao como template para tus logs

**Estado**: Listo para producción, mantenido activamente, TypeScript + Python

---

### Patrones nativos de Claude Code

**Sistema de hooks**: `.claude/hooks/` para logging automatizado (ver `examples/hooks/README.md`)

**Directorio de agentes**: `.claude/agents/` para definiciones de agentes personalizados (ver `guide/ultimate-guide.md` Sección 4)

**Observabilidad MCP**: Usa servidores MCP para logging avanzado y agregación de métricas

---

## Mejores prácticas

### Empieza simple

**Semana 1**: Agrega un hook básico de logging (solo llamadas a herramientas)
**Semana 2**: Agrega solicitud de retroalimentación al usuario (calificaciones manuales)
**Semana 3**: Construye un dashboard para visualizar métricas
**Semana 4**: Ejecuta tu primera prueba A/B de configuración de agente

### Enfócate en métricas accionables

No rastrees métricas sobre las que no vas a actuar. Prioriza:
1. **Tasa de completación de tareas** → Refinar instrucciones del agente
2. **Errores de llamadas a herramientas** → Mejorar contexto o agregar ejemplos
3. **Calificaciones de usuarios** → Identificar respuestas confusas o poco útiles

### Automatiza donde sea posible

La evaluación manual no escala. Usa:
- Hooks para logging automático
- Integración CI/CD para tests unitarios de agentes
- Scripts para agregación periódica de métricas

### Construye ciclos de retroalimentación

Las métricas son inútiles sin acción:
- Semanal: Revisar métricas, identificar patrones
- Mensual: Actualizar instrucciones del agente basándose en datos
- Trimestral: Refactorización mayor del agente si es necesario

---

## Secciones relacionadas

- **[Agentes](./ultimate-guide.md#4-agents)**: Crear agentes personalizados
- **[Hooks](./ultimate-guide.md#5-hooks)**: Automatización con hooks de eventos
- **[Observabilidad](./observability.md)**: Estrategias de logging y monitoreo
- **[Ecosistema AI](./ai-ecosystem.md#82-domain-specific-agent-frameworks)**: Frameworks externos como nao

---

**Próximos pasos**:
1. Agrega un hook de logging a tu agente más utilizado
2. Recolecta 1 semana de métricas
3. Analiza y refina el agente basándote en los datos

**Template**: Ver `examples/agents/analytics-with-eval/` para la implementación completa con hooks, scripts y template de reporte
