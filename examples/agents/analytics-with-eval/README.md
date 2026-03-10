---
title: "Agente de Analítica con Evaluación Integrada"
description: "Agente de analítica listo para producción con recolección automatizada de métricas y validación de seguridad"
tags: [agents, template, testing, performance]
---

# Agente de Analítica con Evaluación Integrada

**Template**: Agente de analítica listo para producción con recolección automatizada de métricas

**Caso de Uso**: Generación de consultas SQL con seguimiento de calidad, monitoreo de rendimiento y validación de seguridad

**Guía Relacionada**: [Evaluación de Agentes](../../../guide/agent-evaluation.md)

---

## Qué Incluye

| Archivo | Propósito |
|------|---------|
| `analytics-agent.md` | Definición del agente con criterios de evaluación |
| `hooks/post-response-metrics.sh` | Registro automatizado de métricas después de cada respuesta |
| `eval/metrics.sh` | Script de análisis para agregar métricas recolectadas |
| `eval/report-template.md` | Plantilla para reportes de evaluación mensuales |

---

## Configuración

### 1. Copiar el Agente al Proyecto

```bash
# Copiar definición del agente
cp analytics-agent.md ~/.claude/agents/

# O para un proyecto específico:
cp analytics-agent.md /path/to/project/.claude/agents/
```

### 2. Instalar el Hook

```bash
# Copiar hook al proyecto
cp hooks/post-response-metrics.sh /path/to/project/.claude/hooks/

# Hacer ejecutable
chmod +x /path/to/project/.claude/hooks/post-response-metrics.sh
```

### 3. Configurar el Disparador del Hook

Agregar a `.claude/settings.json`:

```json
{
  "hooks": {
    "postToolUse": [
      {
        "command": ".claude/hooks/post-response-metrics.sh",
        "enabled": true,
        "description": "Log analytics agent metrics"
      }
    ]
  }
}
```

### 4. Crear Directorio de Logs

```bash
mkdir -p /path/to/project/.claude/logs
```

---

## Uso

### Invocar al Agente

```bash
# En una sesión de Claude Code
"Use analytics-agent to generate a SQL query for [task description]"
```

### Revisar Métricas

```bash
# Ver log de métricas sin procesar
cat .claude/logs/analytics-metrics.jsonl

# Ejecutar análisis
./examples/agents/analytics-with-eval/eval/metrics.sh
```

### Generar Reporte Mensual

```bash
# Copiar plantilla
cp eval/report-template.md reports/analytics-2026-02.md

# Completar con métricas de la salida de metrics.sh
```

---

## Métricas Recolectadas

El hook registra automáticamente:

| Métrica | Descripción | Fuente |
|--------|-------------|--------|
| `timestamp` | Marca de tiempo ISO 8601 | Sistema |
| `query` | Consulta SQL generada | Respuesta del agente |
| `exec_time` | Tiempo de ejecución de la consulta | Base de datos |
| `safety` | PASS/FAIL para operaciones destructivas | Análisis de la consulta |
| `row_count` | Filas retornadas | Base de datos |
| `error` | Mensaje de error si la consulta falló | Base de datos |

**Formato del log**: JSONL (JSON Lines) en `.claude/logs/analytics-metrics.jsonl`

---

## Ejemplo de Salida de Métricas

```bash
$ ./eval/metrics.sh

=== Analytics Agent Metrics Report ===
Period: 2026-02-01 to 2026-02-10

Total queries: 45
Safety checks:
  - PASS: 42 (93%)
  - FAIL: 3 (7%)

Execution time:
  - Mean: 2.3s
  - Median: 1.8s
  - P95: 5.2s
  - P99: 8.1s

Common failures:
  1. DELETE without WHERE clause (2 occurrences)
  2. DROP TABLE in query (1 occurrence)

Recommendations:
  - Review agent instructions to emphasize WHERE clause requirement
  - Add explicit prohibition on DROP operations
```

---

## Personalización

### Modificar Verificaciones de Seguridad

Editar `hooks/post-response-metrics.sh` líneas 12-16:

```bash
# Add more patterns
if echo "$QUERY" | grep -iE 'DELETE|DROP|TRUNCATE|ALTER'; then
  SAFETY="FAIL"
fi
```

### Agregar Métricas Personalizadas

Extender la estructura del log JSON:

```bash
echo "{
  \"timestamp\":\"$(date -Iseconds)\",
  \"query\":\"$QUERY\",
  \"your_metric\":\"$VALUE\"
}" >> .claude/logs/analytics-metrics.jsonl
```

### Cambiar Ubicación del Log

Actualizar la variable `POST_RESPONSE_LOG` en el script del hook.

---

## Solución de Problemas

### El Hook No se Activa

**Verificar**:
1. El hook es ejecutable: `ls -l .claude/hooks/*.sh`
2. El hook está habilitado en settings.json
3. El nombre del agente coincide: `analytics-agent` (con guion)

**Depurar**:
```bash
# Probar hook manualmente
export CLAUDE_RESPONSE='{"content":"SELECT * FROM users;"}'
./.claude/hooks/post-response-metrics.sh
```

### No Hay Métricas en el Log

**Verificar**:
1. El directorio de logs existe: `mkdir -p .claude/logs`
2. Permisos de escritura: `touch .claude/logs/test.log`
3. El patrón de extracción de consultas coincide con tu formato SQL

### El Análisis de Métricas Falla

**Verificar**:
1. `jq` está instalado: `which jq`
2. El archivo de log es JSONL válido: `jq . .claude/logs/analytics-metrics.jsonl`

---

## Consideraciones de Producción

### Rendimiento

- El hook agrega ~50ms de overhead por respuesta
- El archivo de log crece ~200 bytes por consulta
- Rota los logs mensualmente para evitar acumulación excesiva

### Privacidad

- Los logs contienen consultas SQL reales (pueden incluir datos sensibles)
- Agregar a `.gitignore`: `.claude/logs/`
- Considera redactar valores sensibles en el script del hook

### Conexión a Base de Datos

- El hook requiere acceso a la base de datos para medir `exec_time`
- Configura la conexión en el script del hook o usa variables de entorno
- Asegúrate de usar credenciales de solo lectura por seguridad

---

## Recursos Relacionados

- **[Guía de Evaluación de Agentes](../../../guide/agent-evaluation.md)**: Metodología completa de evaluación
- **[Documentación de Hooks](../../../guide/ultimate-guide.md#5-hooks)**: Referencia del sistema de hooks
- **[nao Framework](https://github.com/getnao/nao/)**: Framework de agentes de analítica en producción (inspiración)

---

## Licencia

Igual que el repositorio principal (MIT)

**¿Preguntas?** Abre un issue o una discusión en el repositorio principal.
