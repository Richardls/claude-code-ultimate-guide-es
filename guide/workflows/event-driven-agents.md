---
title: "Automatización de Agentes Dirigidos por Eventos"
description: "Dispara agentes de Claude Code desde eventos externos como movimientos de tarjetas Kanban, issues de GitHub y transiciones de Jira"
tags: [workflow, agents, automation, event-driven, kanban]
---

# Automatización de Agentes Dirigidos por Eventos

> **Confianza**: Tier 3 — Patrón emergente, los early adopters reportan resultados positivos pero las herramientas aún están madurando.

En lugar de invocar manualmente Claude Code para cada tarea, deja que los eventos externos impulsen el trabajo. Una tarjeta se mueve a "In Progress" en Linear, y Claude la toma automáticamente. Un issue de GitHub recibe la etiqueta `claude-fix`, y un agente comienza a trabajar en él en segundos.

Este es el cambio de pull-based ("hey Claude, haz esto") a push-based ("los eventos disparan agentes").

---

## Tabla de Contenidos

1. [Concepto Central](#concepto-central)
2. [El Bucle de Agente Dirigido por Linear](#el-bucle-de-agente-dirigido-por-linear)
3. [Patrón Genérico de Evento-a-Agente](#patrón-genérico-de-evento-a-agente)
4. [Ejemplo de Implementación](#ejemplo-de-implementación)
5. [Compatibilidad de Fuentes de Eventos](#compatibilidad-de-fuentes-de-eventos)
6. [Barreras de Protección](#barreras-de-protección)
7. [Anti-Patrones](#anti-patrones)
8. [Herramientas y Recursos](#herramientas-y-recursos)
9. [Ver También](#ver-también)

---

## Concepto Central

El uso tradicional de Claude Code es interactivo: abres una terminal, escribes un prompt, iteras. La automatización dirigida por eventos elimina al humano del paso de activación. El humano sigue revisando la salida (PRs, cambios de código), pero la iniciación ocurre a través de tu flujo de trabajo existente de gestión de proyectos.

```mermaid
flowchart LR
    A[Fuente de Evento] -->|webhook/poll| B[Filtro de Evento]
    B -->|coincide con reglas| C[Extracción de Contexto]
    C -->|datos de tarea| D[Selección de Agente]
    D -->|spawn| E[Agente Claude Code]
    E -->|resultados| F[Enrutamiento de Salida]
    F -->|PR, comentario, actualización de tarjeta| A

    style A fill:#f9f,stroke:#333
    style E fill:#bbf,stroke:#333
    style F fill:#bfb,stroke:#333
```

El bucle se auto-refuerza: la salida del agente (un PR, una actualización de estado) retroalimenta la fuente de eventos, que puede disparar el siguiente paso.

---

## El Bucle de Agente Dirigido por Linear

El patrón más documentado proviene del flujo de trabajo de Damian Galarza (damiangalarza.com, febrero 2026). Linear sirve como fuente única de verdad para lo que necesita hacerse, y Claude Code maneja la implementación de principio a fin.

### Flujo

```mermaid
flowchart TD
    A[El desarrollador mueve la tarjeta a 'In Progress'] -->|Linear webhook| B[El agente toma la tarjeta]
    B --> C[Lee descripción + criterios de aceptación]
    C --> D[Claude Code implementa la funcionalidad]
    D --> E[Ejecuta tests + lint]
    E -->|pasa| F[Abre PR automáticamente]
    E -->|falla| D
    F --> G[Mueve tarjeta a 'In Review']
    G --> H[El humano revisa el PR]
    H -->|aprueba + merge| I[Mueve tarjeta a 'Done']
    H -->|solicita cambios| D
```

### Qué lo hace funcionar

La descripción de la tarjeta actúa como el prompt. Las buenas tarjetas con criterios de aceptación claros producen buen código. Las tarjetas vagas producen código vago, igual que con desarrolladores humanos. La calidad de tus tickets determina directamente la calidad de la automatización.

Los campos estructurados de Linear (descripción, criterios de aceptación, etiquetas, prioridad) se mapean naturalmente a las necesidades de Claude Code: qué construir, cómo verificarlo y qué restricciones aplican.

### Requisitos clave

- Las tarjetas deben tener criterios de aceptación claros (no solo un título)
- El repo necesita una suite de tests sólida para verificación automatizada
- Las convenciones de nombres de ramas deben ser determinísticas (ej., `feat/LINEAR-123-card-title`)
- Los templates de PR ayudan a estandarizar la salida del agente

---

## Patrón Genérico de Evento-a-Agente

El ejemplo de Linear es específico, pero el patrón se generaliza a cualquier fuente de eventos. Cinco componentes conforman el pipeline:

### 1. Fuente de Evento

Donde se origina el disparador. Puede ser una herramienta de gestión de proyectos, un sistema de CI, una alerta de monitoreo o un webhook personalizado.

### 2. Filtro de Evento

No todos los eventos deben generar un agente. Los filtros determinan qué eventos son accionables:

```bash
# Ejemplo: solo procesar tarjetas con la etiqueta "claude-auto"
if [[ "$CARD_LABELS" != *"claude-auto"* ]]; then
    echo "Omitiendo: no tiene etiqueta claude-auto"
    exit 0
fi
```

### 3. Extracción de Contexto

Extrae los datos relevantes del payload del evento y formátalos como un prompt de Claude Code. Aquí es donde traduces del esquema de tu herramienta a instrucciones en lenguaje natural.

### 4. Selección de Agente

Diferentes tipos de eventos pueden necesitar diferentes configuraciones de agente. Un reporte de bug necesita un contexto de CLAUDE.md diferente al de una solicitud de funcionalidad. Podrías usar diferentes herramientas permitidas, diferentes modelos o diferentes restricciones de seguridad.

### 5. Enrutamiento de Salida

¿A dónde van los resultados? Típicamente una combinación de:
- Rama Git + PR (cambios de código)
- Comentario en el issue/tarjeta original (actualizaciones de estado)
- Transición de estado en la tarjeta (mover a la siguiente columna)
- Notificación de Slack (conciencia humana)

---

## Ejemplo de Implementación

Un bucle bash mínimo que consulta Linear por tarjetas "In Progress" y genera agentes de Claude Code:

```bash
#!/bin/bash
# linear-agent-loop.sh
# Consulta Linear por tarjetas en estado "In Progress" y genera agentes de Claude

LINEAR_API_KEY="${LINEAR_API_KEY:?Missing LINEAR_API_KEY}"
TEAM_ID="${LINEAR_TEAM_ID:?Missing LINEAR_TEAM_ID}"
PROCESSED_FILE="/tmp/linear-agent-processed.txt"
MAX_CONCURRENT=3

touch "$PROCESSED_FILE"

poll_linear() {
    curl -s -X POST https://api.linear.app/graphql \
        -H "Authorization: $LINEAR_API_KEY" \
        -H "Content-Type: application/json" \
        -d '{
            "query": "query { team(id: \"'"$TEAM_ID"'\") { issues(filter: { state: { name: { eq: \"In Progress\" } }, labels: { name: { eq: \"claude-auto\" } } }) { nodes { id title description } } } }"
        }' | jq -r '.data.team.issues.nodes[] | "\(.id)|\(.title)|\(.description)"'
}

spawn_agent() {
    local issue_id="$1"
    local title="$2"
    local description="$3"

    echo "[$(date)] Spawning agent for: $title ($issue_id)"

    claude --print --dangerously-skip-permissions \
        "Implement the following Linear card:
        Title: $title
        Description: $description

        Requirements:
        1. Create a feature branch named feat/$issue_id
        2. Implement the described feature
        3. Run tests and fix any failures
        4. Create a PR with the card title" \
        2>&1 | tee "/tmp/agent-$issue_id.log"

    echo "$issue_id" >> "$PROCESSED_FILE"
}

while true; do
    active_agents=$(jobs -r | wc -l)
    if [ "$active_agents" -ge "$MAX_CONCURRENT" ]; then
        echo "[$(date)] Max concurrent agents reached ($MAX_CONCURRENT), waiting..."
        sleep 30
        continue
    fi

    poll_linear | while IFS='|' read -r id title description; do
        if grep -q "$id" "$PROCESSED_FILE"; then
            continue  # Ya procesado
        fi
        spawn_agent "$id" "$title" "$description" &
    done

    sleep 60  # Intervalo de consulta
done
```

Este es un punto de partida, no código de producción. Los despliegues reales necesitan manejo de errores apropiado, un almacén de estado persistente (no un archivo de texto) y disparadores basados en webhooks en lugar de polling.

---

## Compatibilidad de Fuentes de Eventos

| Fuente de Evento | Eventos Disparadores | Caso de Uso del Agente | Método de Integración |
|-------------------|---------------------|------------------------|----------------------|
| **Linear** | Cambio de estado de tarjeta, etiqueta agregada | Implementación de funcionalidad, corrección de bug | GraphQL API / MCP server |
| **GitHub Issues** | Issue creado, etiquetado | Triaje de bugs, investigación, PR de corrección | GitHub Actions / webhooks |
| **GitHub PR** | PR abierto, revisión solicitada | Code review, correcciones automatizadas | GitHub Actions |
| **Jira** | Transición, asignación de sprint | Trabajo de funcionalidades, limpieza de deuda técnica | REST API / webhooks |
| **Slack** | Mensaje en canal, reacción con emoji | Correcciones rápidas, investigaciones | Slack API / bot |
| **PagerDuty** | Incidente creado | Scripts de diagnóstico, triaje inicial | Webhooks |
| **Webhook personalizado** | Cualquier HTTP POST | Lo que sea | Endpoint HTTP directo |

---

## Barreras de Protección

Los agentes dirigidos por eventos corren con menos supervisión humana por diseño, así que las barreras de protección se vuelven críticas.

### Idempotencia

Un agente podría procesar el mismo evento dos veces (reintento de red, webhook duplicado). El agente debe verificar si el trabajo ya existe antes de comenzar:

```bash
# Verificar si la rama ya existe para esta tarjeta
if git ls-remote --heads origin "feat/$ISSUE_ID" | grep -q "feat/$ISSUE_ID"; then
    echo "La rama ya existe, omitiendo"
    exit 0
fi
```

### Limitación de Frecuencia

No dejes que una ráfaga de eventos genere 50 agentes simultáneamente. Establece límites estrictos:

- **Máximo de agentes concurrentes**: 3-5 para la mayoría de los equipos
- **Período de enfriamiento**: Mínimo 30 segundos entre generaciones de agentes
- **Tope diario de presupuesto**: Establece un gasto máximo de tokens por día

### Circuit Breaker

Si los agentes siguen fallando en un tipo particular de tarea, deja de intentar:

```bash
FAILURE_COUNT=$(grep -c "FAILED" "/tmp/agent-failures.log" 2>/dev/null || echo 0)
if [ "$FAILURE_COUNT" -gt 5 ]; then
    echo "Circuit breaker activado: demasiados fallos"
    # Notificar al humano, pausar automatización
    exit 1
fi
```

### Puntos de Control Humano

Incluso en flujos totalmente automatizados, mantén humanos en el loop en puntos críticos:

- La revisión de PR sigue siendo manual (los agentes crean PRs, los humanos los aprueban)
- Las migraciones de base de datos nunca se aplican automáticamente
- El despliegue es un paso separado, activado por humanos
- Cualquier tarjeta que toque auth, facturación o PII requiere aprobación humana explícita

---

## Anti-Patrones

| Anti-Patrón | Problema | Solución |
|-------------|----------|----------|
| **Polling agresivo** | Bombardear la API cada 5 segundos desperdicia recursos, te limitan la tasa | Usa webhooks cuando estén disponibles, no consultes más rápido que cada 60 segundos |
| **Sin circuit breaker** | El agente falla repetidamente en la misma tarea, quemando tokens indefinidamente | Registra fallos por tarea, detente después de 3 intentos, alerta al humano |
| **Sin dead letter queue** | Los eventos fallidos desaparecen, nadie sabe que se perdió trabajo | Registra eventos fallidos en un almacén persistente para revisión manual |
| **Concurrencia sin límite** | 20 tarjetas se mueven a la vez, 20 agentes se generan, la máquina colapsa | Tope estricto en agentes concurrentes (3-5 es razonable) |
| **Tarjetas vagas como prompts** | "Arregla la cosa" produce código basura | Impón estándares de calidad de tarjetas, omite tarjetas sin criterios de aceptación |
| **Sin persistencia de estado** | El script se reinicia, reprocesa todo desde cero | Almacena IDs de eventos procesados en una base de datos, no en memoria |
| **Omitir revisión de PR** | El agente hace push directamente a main | Siempre pasa por el flujo de PR, los humanos revisan la salida |

---

## Herramientas y Recursos

### MCP Servers

- **linear-kanban-mcp** (0xikarus en GitHub): Expone la API de Linear para gestión de tableros kanban directamente desde Claude Code. Permite leer tarjetas, actualizar estados y gestionar etiquetas sin salir del contexto del agente.

### Skills y Plataformas

- **skillsllm.com**: Ofrece un skill que orquesta el ciclo completo de planificación, validación y ejecución comenzando desde una tarjeta de Linear. Maneja la traducción de metadatos de la tarjeta a prompts estructurados de Claude Code.

### Templates de Agentes

- **Scrum Master Agent** (lobehub.com): Auto-detecta si está corriendo dentro de Claude Desktop o Claude Code y adapta su comportamiento en consecuencia. Útil como punto de partida para diseño de agentes conscientes del contexto.

---

## Ver También

- [agent-teams.md](./agent-teams.md) — Coordinación paralela multi-agente
- [iterative-refinement.md](./iterative-refinement.md) — El bucle central prompt-observar-repromptear
- [plan-driven.md](./plan-driven.md) — Planifica antes de ejecutar
- [../../examples/agents/](../../examples/agents/) — Templates de agentes listos para usar
