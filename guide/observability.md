---
title: "Observabilidad y Monitoreo de Sesiones"
description: "Rastrea el uso de Claude Code, estima costos e identifica patrones en las sesiones de desarrollo"
tags: [observability, guide, performance]
---

# Observabilidad y Monitoreo de Sesiones

> Rastrea el uso de Claude Code, estima costos e identifica patrones en tus sesiones de desarrollo.

## Tabla de Contenidos

1. [Por Qué Monitorear Sesiones](#why-monitor-sessions)
2. [Búsqueda y Reanudación de Sesiones](#session-search--resume)
3. [Configuración del Registro de Sesiones](#setting-up-session-logging)
4. [Análisis de Datos de Sesión](#analyzing-session-data)
5. [Seguimiento de Costos](#cost-tracking)
6. [Monitoreo de Actividad](#activity-monitoring)
7. [Herramientas de Monitoreo Externas](#external-monitoring-tools)
8. [Proxy de Claude Code](#proxying-claude-code)
9. [Patrones y Mejores Prácticas](#patterns--best-practices)
10. [Limitaciones](#limitations)

---

## Por Qué Monitorear Sesiones

El uso de Claude Code puede acumularse rápidamente, especialmente en desarrollo activo. El monitoreo te ayuda a:

- **Entender costos**: Estimar el gasto de API antes de que lleguen las facturas
- **Identificar patrones**: Ver qué herramientas usas más, qué archivos se editan repetidamente
- **Optimizar el flujo de trabajo**: Encontrar ineficiencias (ej., leer repetidamente el mismo archivo grande)
- **Rastrear proyectos**: Comparar uso entre diferentes codebases
- **Visibilidad del equipo**: Agregar uso para presupuesto del equipo (al combinar logs)

---

## Búsqueda y Reanudación de Sesiones

Después de semanas usando Claude Code, encontrar conversaciones pasadas se vuelve un desafío. Esta sección cubre las opciones nativas y herramientas de la comunidad.

### Comandos Nativos

| Comando | Caso de Uso |
|---------|----------|
| `claude -c` / `claude --continue` | Reanudar la sesión más reciente |
| `claude -r <id>` / `claude --resume <id>` | Reanudar sesión específica por ID |
| `claude --resume` | Selector interactivo de sesiones |

Las sesiones se almacenan localmente en `~/.claude/projects/<project>/` como archivos JSONL.

### Comparación de Herramientas de la Comunidad

| Herramienta | Instalación | Velocidad de Listado | Velocidad de Búsqueda | Dependencias | Comando de Reanudación |
|------|---------|------------|--------------|--------------|----------------|
| **session-search.sh** (este repo) | Copiar script | **10ms** | **400ms** | Ninguna (bash) | Mostrado |
| claude-conversation-extractor | `pip install` | 230ms | 1.7s | Python | No |
| claude-code-transcripts | `uvx` | N/A | N/A | Python | No |
| ran CLI | `npm -g` | N/A | Rápido | Node.js | No (solo comandos) |

### Recomendado: session-search.sh

Script bash sin dependencias optimizado para velocidad con comandos de reanudación listos para usar.

**Instalación:**
```bash
cp examples/scripts/session-search.sh ~/.claude/scripts/cs
chmod +x ~/.claude/scripts/cs
echo "alias cs='~/.claude/scripts/cs'" >> ~/.zshrc
source ~/.zshrc
```

**Uso:**
```bash
cs                          # Listar las 10 sesiones más recientes (~15ms)
cs "authentication"         # Búsqueda por palabra clave (~400ms)
cs "Prisma migration"       # Búsqueda AND de múltiples palabras (ambas deben coincidir)
cs -n 20                    # Mostrar 20 resultados
cs -p myproject "bug"       # Filtrar por nombre de proyecto
cs --since 7d               # Sesiones de los últimos 7 días
cs --since today            # Solo sesiones de hoy
cs --json "api" | jq .      # Output JSON para scripting
cs --rebuild                # Forzar reconstrucción del índice
```

**Output:**
```
2026-01-15 08:32 │ my-project             │ Implement OAuth flow for...
  claude --resume 84287c0d-8778-4a8d-abf1-eb2807e327a8

2026-01-14 21:13 │ other-project          │ Fix database migration...
  claude --resume 1340c42e-eac5-4181-8407-cc76e1a76219
```

Copia y pega el comando `claude --resume` para continuar cualquier sesión.

### Cómo Funciona

1. **Modo índice** (sin filtros): Usa índice TSV en caché. Se actualiza automáticamente cuando cambian las sesiones. Búsqueda en ~15ms.
2. **Modo búsqueda** (con palabra clave/filtros): Búsqueda de texto completo con timeout de 3s. Las consultas de múltiples palabras usan lógica AND.
3. **Filtros**: `--project` (coincidencia por subcadena), `--since` (soporta `today`, `yesterday`, `7d`, `YYYY-MM-DD`)
4. **Output**: Legible por humanos por defecto, `--json` para scripting. Excluye sesiones de agentes/subagentes.

### Alternativa: Herramientas Python

Si prefieres características más ricas (exportación HTML, múltiples formatos):

```bash
# Instalar
pip install claude-conversation-extractor

# UI interactiva
claude-start

# Búsqueda directa
claude-search "keyword"

# Exportar a markdown
claude-extract --format markdown
```

Consulta [session-search.sh](../examples/scripts/session-search.sh) para el script completo.

---

### Limitaciones de Reanudación de Sesiones y Migración Entre Carpetas

**Resumen**: La reanudación nativa con `--resume` está limitada al directorio de trabajo actual por diseño. Para migración entre carpetas, usa operaciones manuales del sistema de archivos (recomendado) o herramientas de automatización de la comunidad (no probadas).

#### Por Qué la Reanudación Está Limitada al Directorio

Claude Code almacena las sesiones en `~/.claude/projects/<encoded-path>/` donde `<encoded-path>` se deriva de la ruta absoluta de tu proyecto. Por ejemplo:
- Proyecto en `/home/user/myapp` → Sesiones en `~/.claude/projects/-home-user-myapp-/`
- Proyecto movido a `/home/user/projects/myapp` → Claude busca en `~/.claude/projects/-home-user-projects-myapp-/` (directorio diferente)

**Razón del diseño**: Las sesiones almacenan rutas absolutas de archivos, contexto específico del proyecto (configuraciones de MCP servers, reglas de `.claudeignore`, variables de entorno). La reanudación entre carpetas requeriría reescritura de rutas y validación de contexto, lo cual aún no está implementado.

**Relacionado**: El issue de GitHub [#1516](https://github.com/anthropics/claude-code/issues/1516) rastrea las solicitudes de la comunidad para soporte nativo entre carpetas.

#### Migración Manual (Recomendada)

**Al mover una carpeta de proyecto:**

```bash
# Antes de mover el proyecto
cd ~/.claude/projects/
ls -la  # Anota la ruta codificada actual

# Mueve tu proyecto
mv /old/location/myapp /new/location/myapp

# Renombra el directorio de sesiones para que coincida con la nueva ruta
cd ~/.claude/projects/
mv -- -old-location-myapp- -new-location-myapp-

# Verificar
cd /new/location/myapp
claude --continue  # Debería reanudarse exitosamente
```

**Al bifurcar sesiones a un nuevo proyecto:**

```bash
# Copiar archivos de sesión (preserva el original)
cd ~/.claude/projects/
cp -n ./-source-project-/*.jsonl ./-target-project-/

# Copiar directorio de subagentes si existe
if [ -d ./-source-project-/subagents ]; then
  cp -r ./-source-project-/subagents ./-target-project-/
fi

# Reanudar en el proyecto destino
cd /path/to/target/project
claude --continue
```

#### Riesgos y Advertencias de Migración

**Antes de migrar sesiones, verifica la compatibilidad:**

| Riesgo | Impacto | Mitigación |
|------|--------|------------|
| **Secrets codificados** | Credenciales expuestas en nuevo contexto | Audita archivos `.jsonl` antes de migrar, redacta si es necesario |
| **Rutas absolutas** | Las referencias a archivos se rompen si las rutas difieren | Verifica que las rutas existen en el destino, o acepta referencias rotas |
| **Configuraciones de MCP servers** | MCP servers del origen ausentes en el destino | Instala MCP servers coincidentes antes de reanudar |
| **Reglas de `.claudeignore`** | Diferentes patrones de ignore | Revisa diferencias, combina si es necesario |
| **Variables de entorno** | Desajuste de contexto de `process.env` | Verifica compatibilidad de archivos `.env` |

**Cuándo NO migrar sesiones:**

- Dependencias en conflicto (ej., diferentes versiones de Node.js, gestores de paquetes)
- Diferencias de estado de base de datos (migraciones aplicadas en origen, no en destino)
- Contexto de autenticación (tokens de API, sesiones OAuth específicas del proyecto origen)
- Límites de seguridad (migrar de repo privado a público)

#### Herramienta de Automatización de la Comunidad

**claude-migrate-session** de Jim Weller (inspirado por Alexis Laporte) automatiza el proceso manual anterior:

- **Repositorio**: [jimweller/dotfiles](https://github.com/jimweller/dotfiles/tree/main/dotfiles/claude-code/skills/claude-migrate-session)
- **Características**: Búsqueda global con filtrado, preserva `.jsonl` + subagentes, usa ripgrep para rendimiento
- **Estado**: Dotfiles personales (0 estrellas/forks a feb 2026), adopción limitada
- **Comando**: `/claude-migrate-session <source> <target>`

**Advertencia**: Esta herramienta tiene pruebas mínimas de la comunidad. El enfoque manual es más seguro y te da control explícito sobre lo que se migra. Prueba exhaustivamente antes de usar en flujos de trabajo de producción.

**Casos de uso para migración:**
- Bifurcar trabajo de prototipo a codebase de producción
- Mover sesión de debugging a repositorio de pruebas aislado
- Continuar discusión de arquitectura en un nuevo proyecto

#### Alternativa: Portabilidad de Sesiones con Entire CLI

**Limitación nativa**: El `--resume` de Claude Code está ligado a rutas absolutas de archivos, rompiéndose al mover carpetas.

**Solución Entire CLI**: Los checkpoints son **agnósticos a rutas**, permitiendo verdadera portabilidad de sesiones entre ubicaciones de proyecto.

**Cómo funciona:**

```bash
# En el proyecto origen
cd /old/location/myapp
entire capture --agent="claude-code"
[... trabajo en Claude Code ...]
entire checkpoint --name="migration-complete"

# Mover proyecto a nueva ubicación
mv /old/location/myapp /new/location/myapp

# Reanudar en destino (funciona porque Entire almacena rutas relativas)
cd /new/location/myapp
entire resume --checkpoint="migration-complete"
claude --continue  # Reanuda con contexto completo
```

**Por qué los checkpoints de Entire son portables:**

| Aspecto | `--resume` Nativo | Entire CLI |
|--------|-------------------|-----------|
| **Almacenamiento de rutas** | Rutas absolutas en JSONL | Rutas relativas en checkpoints |
| **Entre carpetas** | Se rompe (codificación de proyecto diferente) | Funciona (agnóstico a rutas) |
| **Preservación de contexto** | Solo historial de prompts | Prompts + razonamiento + estados de archivos |
| **Transferencias entre agentes** | No | Sí (entre Claude/Gemini) |

**Cuándo usar Entire en lugar de migración manual:**

- Movimientos/bifurcaciones frecuentes de proyecto
- Flujos de trabajo multi-agente (transferencias Claude a Gemini)
- Reproducción de sesiones para debugging (rebobinar al estado exacto)
- Gobernanza (puertas de aprobación al reanudar)

**Compromiso**: Agrega dependencia de herramienta + overhead de almacenamiento (~5-10% del tamaño del proyecto).

> **Documentación completa**: [Guía de Trazabilidad de IA](./ai-traceability.md#51-entire-cli)

---

### Monitoreo de Orquestación Multi-Agente

Para monitorear múltiples instancias concurrentes de Claude Code a través de orquestadores externos (Gas Town, multiclaude), consulta:

- **agent-chat** (https://github.com/justinabrahms/agent-chat): UI en tiempo real tipo Slack para comunicaciones entre agentes
- **Guía de arquitectura**: `guide/ai-ecosystem.md` Sección 8.1 - Sistemas de Orquestación Multi-Agente

**Patrón de arquitectura** (para implementaciones personalizadas):
1. Registrar en hook los spawns de agentes Task: `.claude/hooks/multi-agent-logger.sh`
2. Almacenar en SQLite: `~/.claude/logs/agents.db` (parent_id, child_id, timestamp, task)
3. Transmitir vía SSE: Servidor HTTP simple en Go/Node
4. Dashboard: React/HTML consumiendo stream SSE

**Monitoreo nativo de Claude Code** (esta guía):
- Búsqueda de sesiones: `session-search.sh` (ver [Búsqueda y Reanudación de Sesiones](#session-search--resume))
- Logs de actividad: hook `session-logger.sh` (ver [Configuración del Registro de Sesiones](#setting-up-session-logging))
- Análisis de estadísticas: `session-stats.sh` (ver [Análisis de Datos de Sesión](#analyzing-session-data))

**Cuándo usar monitoreo de orquestador externo**:
- Ejecutando Gas Town o multiclaude con 5+ agentes concurrentes
- Necesitas visibilidad en tiempo real de la coordinación entre agentes
- Debugging de fallos de orquestación (conflictos de agentes, problemas de merge)

**Cuándo el monitoreo nativo es suficiente**:
- Sesión única de Claude Code o `--delegate` con <3 subagentes
- Análisis post-hoc (logs, estadísticas) es suficiente
- Restricciones de presupuesto/complejidad

---

## Configuración del Registro de Sesiones

### 1. Instalar el Hook de Logger

Copia el logger de sesiones a tu directorio de hooks:

```bash
# Crear directorio de hooks si es necesario
mkdir -p ~/.claude/hooks

# Copiar el logger (desde los ejemplos de este repo)
cp examples/hooks/bash/session-logger.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/session-logger.sh
```

### 2. Registrar en Settings

Agrega a `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "type": "command",
        "command": "~/.claude/hooks/session-logger.sh"
      }
    ]
  }
}
```

### 3. Verificar la Instalación

Ejecuta algunos comandos de Claude Code, luego revisa los logs:

```bash
ls ~/.claude/logs/
# Deberías ver: activity-2026-01-14.jsonl

# Ver entradas recientes
tail -5 ~/.claude/logs/activity-$(date +%Y-%m-%d).jsonl | jq .
```

### Opciones de Configuración

| Variable de Entorno | Predeterminado | Descripción |
|---------------------|---------|-------------|
| `CLAUDE_LOG_DIR` | `~/.claude/logs` | Dónde almacenar logs |
| `CLAUDE_LOG_TOKENS` | `true` | Habilitar estimación de tokens |
| `CLAUDE_SESSION_ID` | auto-generado | Identificador de sesión personalizado |

---

## Análisis de Datos de Sesión

### Usando session-stats.sh

```bash
# Copiar el script
cp examples/scripts/session-stats.sh ~/.local/bin/
chmod +x ~/.local/bin/session-stats.sh

# Resumen de hoy
session-stats.sh

# Últimos 7 días
session-stats.sh --range week

# Fecha específica
session-stats.sh --date 2026-01-14

# Filtrar por proyecto
session-stats.sh --project my-app

# Output legible por máquina
session-stats.sh --json
```

### Ejemplo de Output

```
═══════════════════════════════════════════════════════════
        Claude Code Session Statistics - today
═══════════════════════════════════════════════════════════

Summary
  Total operations:  127
  Sessions:          3

Token Usage
  Input tokens:      45,230
  Output tokens:     12,450
  Total tokens:      57,680

Estimated Cost (Sonnet rates)
  Input:   $0.1357
  Output:  $0.1868
  Total:   $0.3225

Tools Used
  Edit: 45
  Read: 38
  Bash: 24
  Grep: 12
  Write: 8

Projects
  my-app: 89
  other-project: 38
```

### Leer por Calidad, No Solo Cantidad

Los conteos de tokens te dicen cuánto usaste Claude Code. Los logs JSONL también pueden decirte **qué tan bien está funcionando tu configuración** -- si sabes qué buscar.

Más allá de las métricas de costo, tres patrones señalan de forma confiable que un skill, regla o sección de CLAUDE.md necesita actualización:

**Lecturas repetidas del mismo archivo**

Si Claude lee el mismo archivo 3+ veces en una sesión, el contenido que necesita probablemente no está donde espera encontrarlo. Considera mover el contexto relevante a un skill o sección de CLAUDE.md.

```bash
# Archivos leídos más de 3 veces en sesiones recientes
jq -r 'select(.tool == "Read") | .file' ~/.claude/logs/activity-*.jsonl \
  | sort | uniq -c | sort -rn | awk '$1 > 3'
```

**Fallos de herramientas en el mismo comando**

Un comando Bash que falla repetidamente entre sesiones generalmente significa que un skill tiene una ruta desactualizada, un binario renombrado o un comando que ya no funciona con tu stack actual.

```bash
# Comandos que fallan
jq -r 'select(.tool == "Bash" and (.exit_code // 0) != 0) | .command' \
  ~/.claude/logs/activity-*.jsonl | sort | uniq -c | sort -rn | head -10
```

**Alta frecuencia de edición en el mismo archivo**

Los archivos editados intensivamente entre sesiones frecuentemente indican contexto faltante -- el propósito del archivo no está claro para el agente, o las convenciones a su alrededor no están documentadas.

```bash
# Archivos más editados (proxy para brechas de contexto)
jq -r 'select(.tool == "Edit") | .file' ~/.claude/logs/activity-*.jsonl \
  | sort | uniq -c | sort -rn | head -10
```

Para cada patrón que identifiques, pregúntate: ¿hay un skill, regla o sección de CLAUDE.md que debería cubrir esto? Consulta [§9.23 Ciclo de Vida de Configuración y El Bucle de Actualización](./ultimate-guide.md#923-configuration-lifecycle--the-update-loop) para el flujo de trabajo completo.

---

### Formato de Log

Cada entrada de log es un objeto JSON:

```json
{
  "timestamp": "2026-01-14T15:30:00Z",
  "session_id": "1705234567-12345",
  "tool": "Edit",
  "file": "src/components/Button.tsx",
  "project": "my-app",
  "tokens": {
    "input": 350,
    "output": 120,
    "total": 470
  }
}
```

---

## Seguimiento de Costos

### Método de Estimación de Tokens

El logger estima tokens usando una heurística simple: **~4 caracteres por token**. Esto es aproximado y tiende a sobreestimar ligeramente.

### Tarifas de Costo

Las tarifas predeterminadas son para Claude Sonnet. Ajusta mediante variables de entorno:

```bash
# Tarifas de Sonnet (predeterminado)
export CLAUDE_RATE_INPUT=0.003   # $3/1M tokens
export CLAUDE_RATE_OUTPUT=0.015  # $15/1M tokens

# Tarifas de Opus (si usas Opus)
export CLAUDE_RATE_INPUT=0.015   # $15/1M tokens
export CLAUDE_RATE_OUTPUT=0.075  # $75/1M tokens

# Tarifas de Haiku
export CLAUDE_RATE_INPUT=0.00025 # $0.25/1M tokens
export CLAUDE_RATE_OUTPUT=0.00125 # $1.25/1M tokens
```

### Alertas de Presupuesto (Patrón Manual)

Agrega a tu perfil de shell para advertencias de presupuesto diario:

```bash
# ~/.zshrc o ~/.bashrc
claude_budget_check() {
  local cost=$(session-stats.sh --json 2>/dev/null | jq -r '.summary.estimated_cost.total // 0')
  local threshold=5.00  # Presupuesto diario de $5

  if (( $(echo "$cost > $threshold" | bc -l) )); then
    echo "⚠️  Claude Code daily spend: \$$cost (threshold: \$$threshold)"
  fi
}

# Ejecutar al iniciar el shell
claude_budget_check
```

---

## Monitoreo de Actividad

El seguimiento de costos te dice *cuánto* gastas. El monitoreo de actividad te dice *qué hizo realmente Claude Code*: qué archivos leyó, qué comandos ejecutó, qué URLs consultó. Esta es la capa de auditoría.

### JSONL de Sesión: La Fuente de Verdad

Cada llamada a herramienta que Claude Code realiza se registra en los archivos JSONL de sesión en `~/.claude/projects/<project>/`. Cada entrada con `type: "assistant"` contiene un array `content` donde los bloques `type: "tool_use"` documentan cada acción.

```bash
# Encontrar tus archivos de sesión
ls ~/.claude/projects/-$(pwd | tr '/' '-')-/

# Inspeccionar llamadas a herramientas en una sesión
cat ~/.claude/projects/-your-project-/SESSION_ID.jsonl | \
  jq 'select(.type == "assistant") | .message.content[]? | select(.type == "tool_use") | {tool: .name, input: .input}'
```

### Lo Que Revelan las Llamadas a Herramientas

| Herramienta | Lo Que Expone |
|------|----------------|
| `Read` | Archivos accedidos (ruta, rango de líneas) |
| `Write` / `Edit` | Archivos modificados (ruta, delta de contenido) |
| `Bash` | Comandos ejecutados (cadena completa del comando) |
| `WebFetch` | URLs consultadas (puede incluir datos enviados en POST) |
| `Task` | Spawns de subagentes (prompt pasado al sub-modelo) |
| `Glob` / `Grep` | Patrones de búsqueda y alcance |

### Consultas Prácticas de Auditoría

```bash
# Todos los archivos leídos en una sesión
SESSION=~/.claude/projects/-your-project-/SESSION_ID.jsonl
jq 'select(.type == "assistant") | .message.content[]? | select(.type == "tool_use" and .name == "Read") | .input.file_path' "$SESSION"

# Todos los comandos bash ejecutados
jq 'select(.type == "assistant") | .message.content[]? | select(.type == "tool_use" and .name == "Bash") | .input.command' "$SESSION"

# Todas las URLs consultadas
jq 'select(.type == "assistant") | .message.content[]? | select(.type == "tool_use" and .name == "WebFetch") | .input.url' "$SESSION"

# Contar uso de herramientas por tipo
jq -r 'select(.type == "assistant") | .message.content[]? | select(.type == "tool_use") | .name' "$SESSION" | sort | uniq -c | sort -rn
```

### Patrones Sensibles a Vigilar

Estos patrones de llamadas a herramientas vale la pena marcar en auditorías automatizadas:

| Patrón | Riesgo | Detección |
|---------|------|-----------|
| `Read` en `.env`, `*.pem`, `id_rsa` | Acceso a credenciales | `jq '... | select(.input.file_path | test("\\.(env|pem|key)$"))'` |
| `Bash` con `rm -rf`, `git push --force` | Acción destructiva | `jq '... | select(.input.command | test("rm -rf\|force-push"))'` |
| `WebFetch` en URLs externas | Riesgo de exfiltración de datos | `jq '... | select(.name == "WebFetch") | .input.url'` |
| `Write` en archivos fuera de la raíz del proyecto | Desborde de alcance | Verificar rutas contra el directorio de trabajo |

> **Contexto de seguridad**: Claude Code opera con lectura-escritura en tu sistema de archivos con tus permisos de usuario. El registro de auditoría JSONL es tu registro de lo que sucedió. Para equipos, considera sincronizar estos logs a almacenamiento inmutable.

---

## Herramientas de Monitoreo Externas

Más allá del enfoque basado en hooks anterior, la comunidad ha construido herramientas de propósito específico. Esta es una captura factual a principios de 2026.

| Herramienta | Tipo | Lo Que Hace | Instalación |
|------|------|-------------|---------|
| **ccusage** | CLI / TUI | Seguimiento de costos desde JSONL -- la referencia de facto para datos de precios. ~10K estrellas en GitHub. | `npm i -g ccusage` |
| **claude-code-otel** | Exportador OpenTelemetry | Emite spans a cualquier collector OTEL. Se integra con dashboards de Prometheus + Grafana. Enfocado en enterprise. | `npm i -g claude-code-otel` |
| **Akto** | SaaS / self-hosted | Controles de seguridad de API + registro de auditoría. Intercepta a nivel de API, marca violaciones de políticas. | [akto.io](https://akto.io) |
| **MLflow Tracing** | CLI + SDK | Conteos exactos de tokens, spans de herramientas, evaluación LLM-as-judge. Modo CLI: cero Python requerido. Ideal para equipos ML/MLOps. | `pip install mlflow` → [ver sección abajo](#mlflow-tracing) |
| **ccboard** | TUI + Web | Dashboard unificado para sesiones, costos, estadísticas. Pestaña de actividad/auditoría en desarrollo. | `cargo install ccboard` |

### Guía de Decisión

```
¿Quieres números de costo rápido?    → ccusage (CLI, 0 configuración)
¿Necesitas registro de auditoría enterprise?  → claude-code-otel + Grafana o Akto
¿Ya usas MLflow para ML?             → Integración MLflow tracing (ver abajo)
¿Necesitas detección de regresión de agentes? → MLflow tracing + LLM-as-judge
¿Quieres una UI TUI/Web persistente? → ccboard
```

### ccusage

```bash
npm i -g ccusage
ccusage          # Uso de hoy
ccusage --days 7 # Últimos 7 días
```

Lee directamente desde `~/.claude/projects/**/*.jsonl`. Sin API keys, sin datos enviados externamente. Fuente: [github.com/ryoppippi/ccusage](https://github.com/ryoppippi/ccusage).

### claude-code-otel

Exporta la actividad de Claude Code como spans de OpenTelemetry:

```bash
npm i -g claude-code-otel
claude-code-otel --collector http://localhost:4318
```

Los spans incluyen nombre de herramienta, duración, conteos de tokens. Conecta con cualquier backend compatible con OTEL (Jaeger, Tempo, Datadog). Fuente: [github.com/badger-99/claude-code-otel](https://github.com/badger-99/claude-code-otel).

### ccboard

```bash
cargo install ccboard
ccboard              # Lanzar TUI
ccboard --web        # Lanzar Web UI (localhost:3000)
```

Fuente: [github.com/FlorianBruniaux/ccboard](https://github.com/FlorianBruniaux/ccboard). Una pestaña de Actividad que cubre acceso a archivos, comandos bash y llamadas de red está planificada (ver `docs/resource-evaluations/ccboard-activity-module-plan.md`).

### MLflow Tracing

**Cuándo usarlo**: Equipos que ya están en el ecosistema MLflow/MLOps, o cualquiera que necesite conteos exactos de tokens + evaluación de calidad basada en LLM. No es la mejor opción para desarrolladores individuales que quieren números de costo rápidos (usa ccusage en su lugar).

**Qué lo diferencia de las otras herramientas**: MLflow intercepta a nivel de API, no post-hoc desde JSONL. Captura conteos **exactos** de tokens (vs la varianza de ~15-25% de la estimación basada en hooks) y permite detección de regresión **LLM-as-judge** -- no solo "qué pasó" sino "¿fue bueno?".

#### Configuración: Modo CLI (no requiere Python)

Funciona con sesiones interactivas de `claude`. Se conecta a `.claude/settings.json`:

```bash
pip install "mlflow[genai]>=3.4"

# Habilitar tracing en el directorio del proyecto actual
mlflow autolog claude

# Con backend personalizado (recomendado para persistencia)
mlflow autolog claude -u sqlite:///mlflow.db

# Con experimento nombrado
mlflow autolog claude -n "my-project"

# Verificar estado / deshabilitar
mlflow autolog claude --status
mlflow autolog claude --disable
```

Lanza la UI para inspeccionar traces:

```bash
mlflow server  # → http://localhost:5000
```

**Lo que se captura automáticamente**: prompts del usuario, respuestas del asistente, llamadas a herramientas (nombre + inputs + outputs), conteos de tokens (exactos), latencia por llamada, metadatos de sesión.

#### Configuración: Modo SDK (agentes Python)

```python
import mlflow
mlflow.anthropic.autolog()         # una línea, antes de cualquier otra cosa
mlflow.set_experiment("my-agent")

# Usa ClaudeSDKClient normalmente — todas las interacciones se rastrean
# ⚠️ Solo ClaudeSDKClient está soportado. Las llamadas directas a la API no se rastrean.
from anthropic import claude_agent_sdk
async with ClaudeSDKClient(options=AGENT_OPTIONS) as client:
    await client.query(query)
```

Requiere: `mlflow>=3.5` + `claude-agent-sdk>=0.1.0`.

#### MCP server: integración bidireccional

Claude Code puede consultar sus propios traces directamente. Agrega a `.claude/settings.json`:

```json
{
  "mcpServers": {
    "mlflow-mcp": {
      "command": "uv",
      "args": ["run", "--with", "mlflow[mcp]>=3.5.1", "mlflow", "mcp", "run"],
      "env": { "MLFLOW_TRACKING_URI": "<your-tracking-uri>" }
    }
  }
}
```

Una vez configurado, puedes preguntarle a Claude Code: *"Find all sessions where the backend-architect agent used more than 20 tool calls"* -- consulta MLflow directamente sin copiar y pegar IDs.

#### LLM-as-judge: detección de regresión de agentes

La capacidad clave ausente en todas las demás herramientas de esta sección. Después de modificar las instrucciones de un agente, mide si la calidad mejoró o se degradó:

```python
from mlflow.genai.scorers import scorer, ConversationCompleteness, RelevanceToQuery
from mlflow.entities.model_registry import Feedback

@scorer
def tool_efficiency(trace) -> int:
    """Count tool calls — lower is better for well-scoped tasks."""
    return len(trace.search_spans(span_type="TOOL"))

@scorer
def permission_blocks(trace) -> int:
    """Detect how often the agent was blocked by permission gates."""
    return sum(
        1 for span in trace.search_spans(span_type="TOOL")
        if span.outputs and "requires approval" in str(span.outputs).lower()
    )

# Ejecutar evaluación contra traces registrados
traces = mlflow.search_traces(experiment_ids=["<id>"], max_results=50)
results = mlflow.genai.evaluate(
    data=traces,
    scorers=[
        tool_efficiency,
        permission_blocks,
        ConversationCompleteness(),
        RelevanceToQuery(),
    ]
)
```

**Scorers incorporados**: `ConversationCompleteness`, `RelevanceToQuery`, `UserFrustration`, `SafetyScorer`.

**Scorers personalizados**: acceso completo al objeto trace (todos los spans, inputs, outputs, conteos de tokens).

#### Limitaciones

| Limitación | Detalle |
|------------|--------|
| **Audiencia del modo CLI** | Mejor para sesiones interactivas; el modo SDK es necesario para agentes programáticos |
| **Restricción del SDK** | Solo `ClaudeSDKClient` -- las llamadas directas a la API evitan el tracing |
| **Riesgo de PII** | Los traces capturan el contenido completo de la conversación. Redacta antes de almacenar si trabajas con datos sensibles |
| **Backend de producción** | SQLite = solo desarrollo. Usa PostgreSQL/MySQL para producción |
| **OpenTelemetry** | MLflow 3.6+ exporta a cualquier backend compatible con OTEL (Datadog, Grafana, etc.) |

---

## Proxy de Claude Code

Una pregunta común: "¿Puedo usar Proxyman/Charles para ver qué envía Claude Code a Anthropic?"

**Respuesta corta**: No directamente. Aquí está el por qué, y qué funciona en su lugar.

### Por Qué los Proxies del Sistema No Funcionan

Claude Code es un proceso Node.js. Por defecto, Node.js ignora la configuración de proxy a nivel del sistema (`HTTP_PROXY`, `HTTPS_PROXY`) -- usa su propio stack TLS y no lee las configuraciones de proxy de macOS/Windows.

Además, incluso si el tráfico fluye a través de tu proxy, la discrepancia del certificado TLS causa que Claude Code falle (`CERT_UNTRUSTED`).

### Opción 1: Confiar en un Certificado MITM (Proxyman / Charles)

Fuerza a Node.js a confiar en el certificado CA de tu proxy:

```bash
# Exportar certificado CA de Proxyman (File → Export → Root Certificate)
# Luego apuntar Node.js a él:
export NODE_EXTRA_CA_CERTS="/path/to/proxyman-ca.pem"

# Iniciar Claude Code — el tráfico ahora se enrutará a través de Proxyman
claude
```

El mismo enfoque funciona para Charles: `Help → SSL Proxying → Export Charles Root Certificate`.

**Advertencias**:
- Algunas versiones de Claude Code usan certificate pinning para `api.anthropic.com` -- esto puede seguir fallando
- Este enfoque requiere una instancia de Proxyman/Charles ejecutándose y escuchando en el puerto configurado

### Opción 2: Redirigir Tráfico de API con ANTHROPIC_API_URL

Apunta Claude Code a un interceptor local en lugar de `api.anthropic.com`:

```bash
export ANTHROPIC_API_URL="http://localhost:8080"
claude
```

Ejecuta cualquier proxy/logger HTTP en el puerto 8080 que reenvíe a `https://api.anthropic.com`. Esto evita TLS completamente para el salto Claude Code a proxy.

**Casos de uso**: Registrar payloads de solicitudes, inyectar headers, rate-limiting local, reproducir solicitudes.

### Opción 3: mitmproxy (Recomendado)

[mitmproxy](https://mitmproxy.org) es la solución open-source más limpia. Proporciona un proxy HTTPS scriptable con UI web e interfaz de terminal.

```bash
# Instalar
brew install mitmproxy  # macOS
# o: pip install mitmproxy

# Iniciar proxy transparente en puerto 8080
mitmproxy --listen-port 8080

# En una nueva terminal, apuntar Claude Code a él
export NODE_EXTRA_CA_CERTS="$(python3 -c 'import mitmproxy.certs; print(mitmproxy.certs.Cert.default_ca_path())')"
export HTTPS_PROXY="http://localhost:8080"
claude
```

La UI web de mitmproxy (`mitmweb`) en `http://localhost:8081` muestra los cuerpos completos de solicitud/respuesta -- incluyendo los payloads JSON que Claude Code envía a Anthropic.

**Lo que verás**: System prompt, mensajes del usuario, definiciones de herramientas, resultados de herramientas, parámetros del modelo.

### Opción 4: Proxy de Logging Mínimo en Python

Para un enfoque sin dependencias:

```python
# proxy.py — proxy HTTPS de logging simple
from http.server import HTTPServer, BaseHTTPRequestHandler
import urllib.request, json, sys

TARGET = "https://api.anthropic.com"

class LoggingProxy(BaseHTTPRequestHandler):
    def do_POST(self):
        length = int(self.headers["Content-Length"])
        body = self.rfile.read(length)
        print(json.dumps(json.loads(body), indent=2))  # Registrar solicitud
        # Reenviar a Anthropic...

HTTPServer(("localhost", 8080), LoggingProxy).serve_forever()
```

```bash
python3 proxy.py &
export ANTHROPIC_API_URL="http://localhost:8080"
claude
```

> **Nota de privacidad**: El tráfico proxy incluye todo en el contexto de la conversación -- contenido de archivos que Claude ha leído, tu código, cualquier secret que haya encontrado. Maneja los logs del proxy de acuerdo a esto.

---

## Patrones y Mejores Prácticas

### 1. Revisión Semanal

Configura un recordatorio en el calendario para revisar estadísticas semanales:

```bash
session-stats.sh --range week
```

Busca:
- Días con uso de tokens inusualmente alto
- Operaciones repetidas en los mismos archivos (señal de ineficiencia)
- Distribución por proyecto (dónde se invierte el tiempo)

### 2. Seguimiento por Proyecto

Usa `CLAUDE_SESSION_ID` para etiquetar sesiones por proyecto:

```bash
export CLAUDE_SESSION_ID="project-myapp-$(date +%s)"
claude
```

### 3. Agregación del Equipo

Para seguimiento a nivel de equipo, sincroniza logs a almacenamiento compartido:

```bash
# Ejemplo: sincronizar a S3 diariamente
aws s3 sync ~/.claude/logs/ s3://company-claude-logs/$(whoami)/
```

Luego agrega con:

```bash
# Descargar todos los logs del equipo
aws s3 sync s3://company-claude-logs/ /tmp/team-logs/

# Combinar y analizar
cat /tmp/team-logs/*/activity-$(date +%Y-%m-%d).jsonl | \
  jq -s 'group_by(.project) | map({project: .[0].project, total_tokens: [.[].tokens.total] | add})'
```

### 4. Rotación de Logs

Los logs se acumulan con el tiempo. Agrega limpieza al cron:

```bash
# Limpiar logs de más de 30 días
find ~/.claude/logs -name "*.jsonl" -mtime +30 -delete
```

---

## Limitaciones

### Lo Que Este Monitoreo NO PUEDE Hacer

| Limitación | Razón |
|------------|--------|
| **Conteos exactos de tokens** | El CLI de Claude Code no expone métricas de tokens de la API |
| **TTFT (Time to First Token)** | El hook se ejecuta después de que la herramienta completa, no durante el streaming |
| **Métricas de streaming en tiempo real** | No hay evento de hook durante la generación de respuesta |
| **Costos reales de API** | Las estimaciones de tokens son heurísticas, no de facturación |
| **Selección de modelo** | El log no captura qué modelo se usó por solicitud |
| **Uso de ventana de contexto** | Sin visibilidad del porcentaje actual de contexto |

### Notas de Precisión

- **Estimaciones de tokens**: ~15-25% de varianza respecto a la facturación real
- **Estimaciones de costos**: Úsalas como guía direccional, no como contabilidad
- **Límites de sesión**: Las sesiones se aproximan por ID, no son sesiones de API exactas

### En Lo Que PUEDES Confiar

- **Conteos de uso de herramientas**: Conteo exacto de cada invocación de herramienta
- **Patrones de acceso a archivos**: Qué archivos fueron tocados
- **Comparaciones relativas**: Tendencias día a día/proyecto a proyecto
- **Temporalización de operaciones**: Cuándo se usaron las herramientas (timestamp)

---

## Recursos Relacionados

- [Script de Búsqueda de Sesiones](../examples/scripts/session-search.sh) - Búsqueda rápida de sesiones y reanudación
- [Hook de Logger de Sesiones](../examples/hooks/bash/session-logger.sh)
- [Script de Análisis de Estadísticas](../examples/scripts/session-stats.sh)
- [Herramientas de Terceros](./third-party-tools.md) - GUIs, TUIs y dashboards de la comunidad (ccusage, ccburn, claude-code-viewer)
- [Guía de Privacidad de Datos](./data-privacy.md) - Qué datos salen de tu máquina
- [Optimización de Costos](./ultimate-guide.md#cost-optimization) - Tips para reducir gastos
