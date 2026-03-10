---
name: cyber-defense-team
description: Orquesta un pipeline de ciberdefensa de 4 agentes para analizar archivos de log en busca de amenazas. Genera log-ingestor → anomaly-detector → risk-classifier → threat-reporter como agentes paralelos-luego-secuenciales. Produce un reporte de incidentes en Markdown.
version: 1.0.0
usage: /cyber-defense-team [log-file-path]
args:
  - name: log_path
    description: Ruta al archivo de log a analizar (o pega el contenido del log directamente)
    required: true
---

# Skill del Equipo de Ciberdefensa

Orquesta un pipeline de 4 agentes que analiza archivos de log en busca de amenazas de seguridad y produce un reporte de incidentes.

## Arquitectura del Pipeline

```
[Tú] → Team Lead (este skill)
           │
           ├─[1]─→ log-ingestor    (haiku)  → cyber-defense-events.json
           │
           ├─[2]─→ anomaly-detector (sonnet) → cyber-defense-anomalies.json
           │                                    (lee events.json)
           ├─[3]─→ risk-classifier  (sonnet) → cyber-defense-risk.json
           │                                    (lee anomalies.json)
           └─[4]─→ threat-reporter  (sonnet) → cyber-defense-report.md
                                               (lee los 3 archivos JSON)
```

Las etapas 2 y 3 son secuenciales (cada una depende de la salida anterior). La etapa 4 se ejecuta después de que todos los datos estén listos.

## Pasos de Ejecución

### Paso 1 — Validar Entrada

Verifica que el archivo de log exista (o que se proporcionó contenido del log en línea). Si la ruta no existe, informa al usuario inmediatamente — no procedas.

### Paso 2 — Generar Log Ingestor

Usa la herramienta Agent para generar el agente `log-ingestor`:

```
Task: Parse the log file at [log_path] and write structured events to cyber-defense-events.json.
Log path: [log_path]
```

Espera a que termine. Confirma que se creó `cyber-defense-events.json`.

### Paso 3 — Generar Detector de Anomalías

Usa la herramienta Agent para generar el agente `anomaly-detector`:

```
Task: Read cyber-defense-events.json and detect anomalies. Write results to cyber-defense-anomalies.json.
```

Espera a que termine. Si `anomalies_found: 0`, salta al Paso 5 (el reportero aún se ejecuta).

### Paso 4 — Generar Clasificador de Riesgo

Usa la herramienta Agent para generar el agente `risk-classifier`:

```
Task: Read cyber-defense-anomalies.json and classify overall risk. Write result to cyber-defense-risk.json.
```

### Paso 5 — Generar Reportero de Amenazas

Usa la herramienta Agent para generar el agente `threat-reporter`:

```
Task: Read cyber-defense-events.json, cyber-defense-anomalies.json, and cyber-defense-risk.json. Generate a complete incident report and save it to cyber-defense-report.md.
```

### Paso 6 — Resumir para el Usuario

Lee `cyber-defense-risk.json` y presenta:

```
✅ Análisis completo

Nivel de Riesgo : HIGH
Puntuación      : 74/100
Amenazas        : 2 anomalías detectadas
Reporte         : cyber-defense-report.md

Amenaza principal: Ataque de fuerza bruta desde 192.168.1.105
Acción inmediata requerida: [primera recommended_action]
```

## Manejo de Errores

- El agente falla en el paso 2: Informa al usuario, detiene el pipeline, muestra el error bruto.
- El agente falla en el paso 3+: Muestra resultados parciales, indica qué etapa falló.
- Archivo de log no encontrado: "Archivo [path] no encontrado. Proporciona una ruta válida o pega el contenido del log."

## Estimación de Costos

| Etapa | Modelo | Tokens típicos |
|-------|-------|----------------|
| log-ingestor | haiku | ~2K |
| anomaly-detector | sonnet | ~3K |
| risk-classifier | sonnet | ~2K |
| threat-reporter | sonnet | ~3K |
| **Total** | | **~10K** |

Para archivos de log grandes (>10K líneas), log-ingestor puede usar hasta 20K tokens.

## Ejemplo de Uso

```
/cyber-defense-team /var/log/nginx/access.log
/cyber-defense-team /tmp/auth.log
```
