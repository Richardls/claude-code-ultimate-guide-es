---
title: "Reporte de Evaluación del Agente de Analítica"
description: "Plantilla de evaluación mensual para puntuar el rendimiento y la precisión del agente de analítica"
tags: [template, agents, testing]
---

# Reporte de Evaluación del Agente de Analítica

**Mes**: [YYYY-MM]
**Fecha del Reporte**: [YYYY-MM-DD]
**Evaluador**: [Tu Nombre]
**Versión del Agente**: 1.0

---

## Resumen Ejecutivo

[Resumen de 2-3 oraciones sobre el rendimiento del agente este mes]

**Métricas Clave**:
- Total de consultas: [X]
- Tasa de aprobación de seguridad: [Y]%
- Tiempo promedio de ejecución: [Z]s

**Estado**: 🟢 Saludable / 🟡 Requiere Atención / 🔴 Crítico

---

## Resumen de Métricas

### Volumen

| Métrica | Valor |
|--------|-------|
| Total de consultas generadas | [X] |
| Usuarios/sesiones únicos | [Y] |
| Consultas por día (promedio) | [Z] |
| Crecimiento vs mes anterior | [+/-]% |

### Métricas de Calidad

| Métrica | Objetivo | Real | Estado |
|--------|--------|--------|--------|
| Tasa de aprobación de seguridad | >95% | [X]% | 🟢/🟡/🔴 |
| Correctitud de consultas | >90% | [Y]% | 🟢/🟡/🔴 |
| Satisfacción del usuario | >4.0/5 | [Z]/5 | 🟢/🟡/🔴 |

### Métricas de Rendimiento

| Métrica | Objetivo | Real | Estado |
|--------|--------|--------|--------|
| Tiempo medio de ejecución | <3s | [X]s | 🟢/🟡/🔴 |
| Tiempo de ejecución P95 | <5s | [Y]s | 🟢/🟡/🔴 |
| Tiempo de ejecución P99 | <10s | [Z]s | 🟢/🟡/🔴 |

---

## Análisis de Seguridad

### Resultados de Verificaciones de Seguridad

```
Total: [X] consultas
- PASS: [Y] ([Z]%)
- FAIL: [A] ([B]%)
```

### Principales Fallas de Seguridad

1. **[Tipo de Falla]** - [X] ocurrencias
   - Ejemplo: `[fragmento de consulta SQL]`
   - Causa raíz: [Explicación breve]
   - Acción: [Qué se hizo para corregir]

2. **[Tipo de Falla]** - [Y] ocurrencias
   - Ejemplo: `[fragmento de consulta SQL]`
   - Causa raíz: [Explicación breve]
   - Acción: [Qué se hizo para corregir]

### Tendencias

[Gráfico o descripción mostrando la tasa de aprobación de seguridad a lo largo del tiempo]

---

## Análisis de Rendimiento

### Distribución de Tiempos de Ejecución

```
Mean:   [X]s
Median: [Y]s
P95:    [Z]s
P99:    [A]s
Max:    [B]s
```

### Consultas Más Lentas

1. **[Descripción de la consulta]** - [X]s
   ```sql
   [SQL query]
   ```
   - Razón: [Por qué es lenta]
   - Optimización: [Qué podría mejorarla]

2. **[Descripción de la consulta]** - [Y]s
   ```sql
   [SQL query]
   ```
   - Razón: [Por qué es lenta]
   - Optimización: [Qué podría mejorarla]

---

## Feedback de Usuarios

### Feedback Explícito

- **Positivo**: [X] respuestas
  - Elogios frecuentes: "[Tema 1]", "[Tema 2]"
- **Negativo**: [Y] respuestas
  - Quejas frecuentes: "[Tema 1]", "[Tema 2]"

### Señales Implícitas

- **Tasa de reintento de consultas**: [X]% (usuarios que vuelven a ejecutar consultas)
- **Tasa de modificación de consultas**: [Y]% (usuarios que editan consultas generadas)
- **Tasa de adopción**: [Z] consultas/usuario/semana

### Feedback Destacado

> "[Cita del usuario 1]"
— [Nombre/rol del usuario, si está disponible]

> "[Cita del usuario 2]"
— [Nombre/rol del usuario, si está disponible]

---

## Registro de Incidentes

### Problemas Críticos

| Fecha | Problema | Impacto | Resolución |
|------|-------|--------|------------|
| [YYYY-MM-DD] | [Descripción breve] | [Alto/Medio/Bajo] | [Qué se hizo] |

### Casi-Incidentes

[Lista de consultas que casi causaron problemas pero fueron detectadas por las verificaciones de seguridad]

---

## Mejoras Realizadas

### Actualizaciones de Instrucciones del Agente

1. **[Actualización 1]**
   - **Razón**: [Por qué se necesitaba]
   - **Cambio**: [Qué se modificó en las instrucciones del agente]
   - **Impacto**: [Mejora esperada]

2. **[Actualización 2]**
   - **Razón**: [Por qué se necesitaba]
   - **Cambio**: [Qué se modificó]
   - **Impacto**: [Mejora esperada]

### Actualizaciones de Hooks/Métricas

- [Cualquier cambio en la recolección o análisis de métricas]

---

## Resultados de Pruebas A/B (si aplica)

### Prueba: [Descripción]

**Período**: [Fecha de inicio] a [Fecha de fin]

**Variantes**:
- **Control (A)**: [Descripción]
- **Experimento (B)**: [Descripción]

**Métricas**:

| Métrica | Control (A) | Experimento (B) | Cambio |
|--------|-------------|----------------|--------|
| Tasa de aprobación de seguridad | [X]% | [Y]% | [+/-]% |
| Tiempo promedio de ejecución | [X]s | [Y]s | [+/-]s |
| Satisfacción del usuario | [X]/5 | [Y]/5 | [+/-] |

**Decisión**: ✅ Promover B / ❌ Mantener A / ⏸️ Se necesitan más datos

**Justificación**: [Por qué esta decisión]

---

## Recomendaciones

### Alta Prioridad

1. **[Recomendación 1]**
   - **Estado actual**: [Descripción del problema]
   - **Cambio propuesto**: [Qué hacer]
   - **Impacto esperado**: [Estimación de mejora]
   - **Esfuerzo**: Bajo/Medio/Alto

### Media Prioridad

1. **[Recomendación 2]**
   - **Estado actual**: [Descripción del problema]
   - **Cambio propuesto**: [Qué hacer]
   - **Impacto esperado**: [Estimación de mejora]
   - **Esfuerzo**: Bajo/Medio/Alto

### Baja Prioridad / Futuro

- [Lista rápida de mejoras deseables]

---

## Metas del Próximo Mes

1. **[Meta 1]**: [Objetivo específico y medible]
2. **[Meta 2]**: [Objetivo específico y medible]
3. **[Meta 3]**: [Objetivo específico y medible]

---

## Apéndice

### Metodología

**Fuentes de datos**:
- `.claude/logs/analytics-metrics.jsonl` (métricas automatizadas)
- Formularios de feedback de usuarios
- Revisiones manuales de consultas

**Herramientas de análisis**:
- `eval/metrics.sh` para reportes automatizados
- Consultas SQL para análisis en profundidad
- Revisión manual de fallas de seguridad

**Limitaciones**:
- [Cualquier brecha conocida en la recolección de datos]
- [Posibles sesgos en el análisis]

### Datos Crudos

**Exportación**: `analytics-metrics-[YYYY-MM].json`

**Consulta**:
```bash
jq 'select(.timestamp >= "2026-MM-01" and .timestamp < "2026-MM+1-01")' \
  .claude/logs/analytics-metrics.jsonl > analytics-metrics-2026-MM.json
```

---

**Reportes Anteriores**: [Enlace a la carpeta con reportes pasados]

**¿Preguntas?** Contactar a [email/slack del equipo de evaluación]
