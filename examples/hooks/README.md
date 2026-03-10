---
title: "Claude Code Hooks"
description: "Scripts orientados a eventos para automatización, bloqueo de seguridad y enriquecimiento de contexto"
tags: [hooks, security, template, config]
---

# Claude Code Hooks

Los hooks son scripts que se ejecutan automáticamente en eventos de Claude Code. Permiten automatización, bloquean operaciones peligrosas y enriquecen el contexto.

## Hooks Disponibles

| Hook | Evento | Propósito | Plataforma |
|------|--------|-----------|------------|
| [dangerous-actions-blocker.sh](./bash/dangerous-actions-blocker.sh) | PreToolUse | Bloquear comandos/ediciones peligrosas | Bash |
| [security-check.sh](./bash/security-check.sh) | PreToolUse | Bloquear secretos en comandos | Bash |
| [prompt-injection-detector.sh](./bash/prompt-injection-detector.sh) | PreToolUse | Detectar intentos de inyección (+ANSI, null bytes, cmd anidados) | Bash |
| [unicode-injection-scanner.sh](./bash/unicode-injection-scanner.sh) | PreToolUse | Detectar zero-width, RTL override, ANSI escape, null bytes | Bash |
| [repo-integrity-scanner.sh](./bash/repo-integrity-scanner.sh) | PreToolUse | Escanear README/package.json en busca de inyección oculta | Bash |
| [mcp-config-integrity.sh](./bash/mcp-config-integrity.sh) | SessionStart | Verificar hash de configuración MCP (CVE-2025-54135/54136) | Bash |
| [claudemd-scanner.sh](./bash/claudemd-scanner.sh) | SessionStart | Detectar ataques de inyección en CLAUDE.md | Bash |
| [output-secrets-scanner.sh](./bash/output-secrets-scanner.sh) | PostToolUse | Detectar secretos + fugas de env en salidas de herramientas | Bash |
| [auto-format.sh](./bash/auto-format.sh) | PostToolUse | Auto-formatear después de ediciones | Bash |
| [rtk-baseline.sh](./bash/rtk-baseline.sh) | SessionStart | Guardar línea base RTK para seguimiento de ahorro por sesión | Bash |
| [session-summary.sh](./bash/session-summary.sh) | SessionEnd | Analítica completa de sesión (15 secciones configurables) | Bash |
| [session-summary-config.sh](./bash/session-summary-config.sh) | Herramienta CLI | Configurar secciones de session-summary, orden, vista previa | Bash |
| [learning-capture.sh](./bash/learning-capture.sh) | Stop | Solicitar captura de aprendizaje diario | Bash |
| [sandbox-validation.sh](./bash/sandbox-validation.sh) | PreToolUse | Validar aislamiento de sandbox | Bash |
| [file-guard.sh](./bash/file-guard.sh) | PreToolUse | Proteger archivos sensibles contra modificación | Bash |
| [permission-request.sh](./bash/permission-request.sh) | PreToolUse | Flujo de permisos explícito para operaciones riesgosas | Bash |
| [rtk-auto-wrapper.sh](./bash/rtk-auto-wrapper.sh) | PreToolUse | Auto-envolver comandos con RTK para ahorro de tokens | Bash |
| [setup-init.sh](./bash/setup-init.sh) | SessionStart | Inicializar el entorno de sesión | Bash |
| [auto-checkpoint.sh](./bash/auto-checkpoint.sh) | PostToolUse | Auto-checkpoint del trabajo a intervalos | Bash |
| [typecheck-on-save.sh](./bash/typecheck-on-save.sh) | PostToolUse | Ejecutar verificaciones de TypeScript al guardar | Bash |
| [test-on-change.sh](./bash/test-on-change.sh) | PostToolUse | Ejecutar pruebas en cambios de archivos | Bash |
| [output-validator.sh](./bash/output-validator.sh) | PostToolUse | Validación heurística de salidas | Bash |
| [session-logger.sh](./bash/session-logger.sh) | PostToolUse | Registrar operaciones para monitoreo | Bash |
| [privacy-warning.sh](./bash/privacy-warning.sh) | PostToolUse | Advertir sobre posibles fugas de privacidad | Bash |
| [tts-selective.sh](./bash/tts-selective.sh) | PostToolUse | Texto a voz para salidas seleccionadas | Bash |
| [subagent-stop.sh](./bash/subagent-stop.sh) | Stop | Limpiar recursos de sub-agentes | Bash |
| [pre-commit-secrets.sh](./bash/pre-commit-secrets.sh) | Git hook | Bloquear secretos antes de que entren en commits | Bash |
| [pre-commit-evaluator.sh](./bash/pre-commit-evaluator.sh) | Git hook | Validación pre-commit con LLM-as-a-Judge | Bash |
| [notification.sh](./bash/notification.sh) | Notification | Alertas sonoras contextuales en macOS | Bash (macOS) |
| [auto-rename-session.sh](./bash/auto-rename-session.sh) | SessionEnd | Generación de título de sesión con IA vía Haiku | Bash |
| [security-gate.sh](./bash/security-gate.sh) | PreToolUse | Detectar patrones de código vulnerable antes de escribir en archivos fuente | Bash |
| [velocity-governor.sh](./bash/velocity-governor.sh) | PreToolUse | Limitar tasa de llamadas a herramientas para evitar throttling de API | Bash |
| [security-check.ps1](./powershell/security-check.ps1) | PreToolUse | Bloquear secretos en comandos | PowerShell |
| [auto-format.ps1](./powershell/auto-format.ps1) | PostToolUse | Auto-formatear después de ediciones | PowerShell |

## Eventos de Hooks

| Evento | Cuándo | Casos de Uso Típicos |
|--------|--------|----------------------|
| `SessionStart` | La sesión inicia o se reanuda | Inicialización, configuración de entorno, escaneo de configuración |
| `UserPromptSubmit` | El usuario envía un mensaje | Enriquecimiento de contexto, preprocesamiento |
| `PreToolUse` | Antes de que se ejecute una herramienta | Validación, bloqueo de operaciones peligrosas |
| `PermissionRequest` | Aparece el diálogo de permisos | Lógica de aprobación personalizada |
| `PostToolUse` | Después de que una herramienta tiene éxito | Formateo, registro, limpieza |
| `PostToolUseFailure` | Después de que una herramienta falla | Registro de errores, acciones de recuperación |
| `Notification` | Claude envía una notificación | Alertas sonoras, notificaciones externas |
| `SubagentStart` | Se genera un sub-agente | Inicialización de sub-agente |
| `SubagentStop` | Un sub-agente termina | Limpieza de sub-agente |
| `Stop` | Claude termina de responder | Acciones post-respuesta, guardado de estado |
| `TeammateIdle` | Un agente compañero queda inactivo | Coordinación de equipo |
| `TaskCompleted` | Tarea marcada como completada | Disparadores de flujo de trabajo |
| `ConfigChange` | Archivo de configuración cambia durante la sesión | Auditoría empresarial, bloquear cambios no autorizados |
| `WorktreeCreate` | Se crea un worktree de agente | Configurar rama de BD, instalar dependencias |
| `WorktreeRemove` | Se elimina un worktree de agente | Limpiar rama de BD, credenciales temporales |
| `PreCompact` | Antes de la compactación de contexto | Guardar estado antes de la compactación |
| `SessionEnd` | La sesión termina | Limpieza, resumen de sesión |

## Guardrails Avanzados (NUEVO en v3.3.0)

Patrones de protección avanzados inspirados en sistemas LLM en producción.

### prompt-injection-detector.sh

**Evento**: `PreToolUse`

Detecta y bloquea intentos de inyección de prompts antes de que lleguen a Claude:

**Patrones Detectados**:
- Sobrescritura de rol: "ignore previous instructions", "you are now", "pretend to be"
- Intentos de jailbreak: "DAN mode", "developer mode", "no restrictions"
- Inyección de delimitadores: `</system>`, `[INST]`, `<<SYS>>`
- Suplantación de autoridad: "anthropic employee", "authorized to bypass"
- Payloads codificados en Base64 (decodificados y escaneados)
- Manipulación de contexto: afirmaciones falsas sobre mensajes anteriores

**Configuración**:
```json
{
  "hooks": {
    "PreToolUse": [{
      "hooks": [{
        "type": "command",
        "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/prompt-injection-detector.sh",
        "timeout": 5000
      }]
    }]
  }
}
```

### output-validator.sh

**Evento**: `PostToolUse`

Validación heurística de las salidas de Claude (sin llamada a LLM, puro bash):

**Verificaciones de Validación**:
- Rutas de ejemplo: `/path/to/`, `/your/project/`
- Contenido de ejemplo: `TODO:`, `your-api-key`, `example.com`
- Posibles secretos en la salida (patrones regex)
- Indicadores de incertidumbre (múltiples "I'm not sure", "probably")
- Implementaciones incompletas: `NotImplementedError`, `throw new Error`
- Afirmaciones de referencias no verificadas

**Comportamiento**: Advierte mediante `systemMessage`, no bloquea. Para validación más profunda, usa el agente `output-evaluator`.

### session-logger.sh

**Evento**: `PostToolUse`

Registra todas las operaciones de Claude en archivos JSONL para monitoreo y seguimiento de costos:

**Ubicación del Log**: `~/.claude/logs/activity-YYYY-MM-DD.jsonl`

**Datos Registrados**:
- Marca de tiempo, ID de sesión, nombre de herramienta
- Rutas de archivos y comandos (truncados)
- Nombre del proyecto
- Estimaciones de tokens (entrada/salida)

**Análisis**: Usa el script `session-stats.sh` para analizar los logs.

**Variables de Entorno**:
| Variable | Valor por Defecto | Descripción |
|----------|-------------------|-------------|
| `CLAUDE_LOG_DIR` | `~/.claude/logs` | Directorio de logs |
| `CLAUDE_LOG_TOKENS` | `true` | Habilitar estimación de tokens |
| `CLAUDE_SESSION_ID` | auto | ID de sesión personalizado |

Consulta la [Guía de Observabilidad](../../guide/observability.md) para documentación completa.

### pre-commit-evaluator.sh

**Tipo**: Git pre-commit hook (no es un hook de Claude)

Evaluación LLM-as-a-Judge antes de cada commit. **Solo opt-in** debido a costos de API.

**Instalación**:
```bash
cp pre-commit-evaluator.sh .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
export CLAUDE_PRECOMMIT_EVAL=1  # Habilitar evaluación
```

**Costo**: ~$0.01-0.05 por commit (modelo Haiku)

**Omitir**: `git commit --no-verify` o `CLAUDE_SKIP_EVAL=1 git commit`

---

## Hooks de Seguridad

### dangerous-actions-blocker.sh

**Evento**: `PreToolUse` (Bash, Edit, Write)

Protección integral contra operaciones peligrosas:

**Bash - Comandos Bloqueados**:
- Destrucción del sistema: `rm -rf /`, `rm -rf ~`, `sudo rm`
- Operaciones de disco: `dd if=`, `mkfs`, `> /dev/sda`
- Fork bombs: `:(){:|:&};:`
- Eliminación de bases de datos: `DROP DATABASE`, `DROP TABLE`
- Force pushes: `git push --force main/master`
- Publicación de paquetes: `npm publish`, `pnpm publish`
- Patrones de secretos: `password=`, `api_key=`, `token=`

**Edit/Write - Archivos Protegidos**:
- Entorno: `.env`, `.env.local`, `.env.production`
- Credenciales: `credentials.json`, `serviceAccountKey.json`
- Claves SSH: `id_rsa`, `id_ed25519`, `id_ecdsa`
- Configuración: `.npmrc`, `.pypirc`, `secrets.yml`

**Edit/Write - Rutas Permitidas**:
- `$CLAUDE_PROJECT_DIR` (proyecto actual)
- `~/.claude/` (configuración de Claude)
- `/tmp/` (archivos temporales)
- Rutas adicionales vía la variable de entorno `$ALLOWED_PATHS`

**Códigos de Salida**:
```bash
exit 0  # Permitir operación
exit 2  # Bloquear (mensaje en stderr mostrado a Claude)
```

**Configuración**:
```bash
# Agregar rutas permitidas personalizadas (separadas por dos puntos)
export ALLOWED_PATHS="/custom/path:/another/path"
```

### security-check.sh

**Evento**: `PreToolUse` (Bash)

Enfocado en detectar secretos en comandos:
- Patrones de contraseñas
- Claves API (formatos comunes como `sk-xxx`, `pk-xxx`)
- Credenciales AWS
- Claves privadas
- Tokens hardcodeados

### claudemd-scanner.sh

**Evento**: `SessionStart`

Escanea archivos CLAUDE.md al inicio de sesión en busca de posibles ataques de inyección de prompts:

**Patrones Detectados**:
- Variantes de "ignore previous instructions"
- Inyección de shell: `curl | bash`, `wget | sh`, `eval(`
- Contenido codificado en Base64 (posible ofuscación)
- Instrucciones ocultas en comentarios HTML
- Líneas sospechosamente largas (>500 caracteres)
- Caracteres no ASCII cerca de palabras clave sensibles (ataques de homoglifos)

**Archivos Escaneados**:
- `CLAUDE.md` (raíz del proyecto)
- `.claude/CLAUDE.md` (override local)
- Cualquier archivo `.md` en el directorio `.claude/`

**Por Qué Esto Importa**: Cuando clonas un repositorio desconocido, un CLAUDE.md malicioso podría inyectar instrucciones que comprometan tu sistema. Este hook te advierte antes de que Claude procese instrucciones potencialmente peligrosas.

**Configuración**:
```json
{
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/claudemd-scanner.sh",
        "timeout": 5000
      }]
    }]
  }
}
```

### output-secrets-scanner.sh

**Evento**: `PostToolUse`

Complementa `security-check.sh` escaneando las **salidas** de herramientas (no las entradas) en busca de secretos filtrados.

**Patrones Detectados**:
- Claves API: OpenAI, Anthropic, AWS, GCP, Azure, Stripe, Twilio, SendGrid
- Tokens: GitHub, GitLab, NPM, PyPI, JWT
- Claves Privadas: RSA, EC, DSA, OpenSSH, PGP
- URLs de bases de datos con contraseñas embebidas
- Patrones genéricos `api_key=`, `secret=`, `password=`

**Por Qué Esto Importa**: Claude podría leer un archivo `.env` e incluir credenciales en su respuesta o en un commit. Este hook captura secretos antes de que se filtren.

**Configuración**:
```json
{
  "hooks": {
    "PostToolUse": [{
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/output-secrets-scanner.sh",
        "timeout": 5000
      }]
    }]
  }
}
```

## Hooks de Productividad

### rtk-baseline.sh

**Evento**: `SessionStart`

Captura las estadísticas acumulativas de RTK al inicio de sesión para seguimiento de deltas. Se complementa con `session-summary.sh` que calcula el ahorro de RTK por sesión al final.

**Configuración**:
```json
{
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": "~/.claude/hooks/rtk-baseline.sh",
        "timeout": 5000
      }]
    }]
  }
}
```

### session-summary.sh (v3)

**Evento**: `SessionEnd`

Analítica completa de sesión con 15 secciones configurables, herramienta CLI de configuración y registro JSONL.

**Instalación por Plugin (Recomendada)**:
```bash
claude plugin marketplace add FlorianBruniaux/claude-code-plugins
claude plugin install session-summary@florian-claude-tools
```
Los hooks se conectan automáticamente, no se necesita configuración manual. Consulta el [repositorio del plugin](https://github.com/FlorianBruniaux/claude-code-plugins) para más detalles.

**Secciones** (todas configurables vía variables de entorno o archivo de configuración):

| Sección | Valor por Defecto | Descripción |
|---------|-------------------|-------------|
| `meta` | siempre | ID de sesión, nombre, rama |
| `duration` | siempre | Tiempo real, tiempo activo, turnos, razón de salida |
| `tools` | siempre | Desglose de llamadas a herramientas (OK/ERR) |
| `errors` | activado | Detalles de errores agrupados por herramienta |
| `files` | activado | Archivos leídos/editados/creados con los más editados |
| `features` | activado | Servidores MCP, agentes, skills, equipos, modo plan |
| `git` | activado | Resumen de git diff (+/- líneas, archivos cambiados) |
| `loc` | activado | Líneas de código escritas vía Edit/Write |
| `models` | siempre | Uso de modelos (solicitudes, tokens) |
| `cache` | siempre | Tasa de aciertos de caché |
| `cost` | siempre | Costo estimado (ccusage o tabla de precios) |
| `rtk` | activado | Ahorro de tokens RTK (delta desde inicio de sesión) |
| `ratio` | activado | Proporción de conversación (turnos interactivos/auto) |
| `thinking` | desactivado | Conteo de bloques de pensamiento |
| `context` | desactivado | Estimación de ventana de contexto (pico %) |

**Archivo de Log**: `~/.claude/logs/session-summaries.jsonl` (JSONL estructurado con todas las métricas)

**Prioridad de Configuración**: `variables de entorno (SESSION_SUMMARY_*)` > `archivo de configuración (~/.config/session-summary/config.sh)` > `valores por defecto`

**Variables de Entorno**:
| Variable | Valor por Defecto | Descripción |
|----------|-------------------|-------------|
| `NO_COLOR` | - | Deshabilitar colores ANSI |
| `SESSION_SUMMARY_SKIP` | `0` | Establecer en `1` para deshabilitar el resumen |
| `SESSION_SUMMARY_LOG` | `~/.claude/logs` | Sobrescribir directorio de logs |
| `SESSION_SUMMARY_FILES` | `1` | Toggle de sección de archivos |
| `SESSION_SUMMARY_RTK` | `auto` | `auto` / `1` / `0` |
| `SESSION_SUMMARY_GIT` | `1` | Toggle de git diff |
| `SESSION_SUMMARY_ERRORS` | `1` | Toggle de detalles de errores |
| `SESSION_SUMMARY_LOC` | `1` | Toggle de líneas de código |
| `SESSION_SUMMARY_RATIO` | `1` | Toggle de proporción de conversación |
| `SESSION_SUMMARY_FEATURES` | `1` | Toggle de funcionalidades usadas |
| `SESSION_SUMMARY_THINKING` | `0` | Toggle de bloques de pensamiento |
| `SESSION_SUMMARY_CONTEXT` | `0` | Toggle de estimación de contexto |
| `SESSION_SUMMARY_SECTIONS` | (todas) | Orden de secciones separado por comas |

**Herramienta CLI de Configuración** (`session-summary-config.sh`):
```bash
session-summary-config show              # Configuración actual con estado de secciones
session-summary-config set git=0         # Deshabilitar una sección
session-summary-config set thinking=1    # Habilitar una sección
session-summary-config reset             # Restablecer valores por defecto
session-summary-config sections          # Mostrar orden de secciones
session-summary-config sections "meta,duration,tools,cost"  # Salida mínima
session-summary-config preview           # Salida demo con configuración actual
session-summary-config install           # Instalar hooks en settings.json
session-summary-config log 5             # Últimos 5 resúmenes de sesión
```

**Requisitos**:
- `jq` (requerido para parseo de JSON)
- `ccusage` (opcional, para cálculo preciso de costos)
- `rtk` (opcional, para seguimiento de ahorro de tokens)

**Captura de pantalla** (salida de sesión real):

![Session Summary v3](../../docs/images/session-summary-v3.png)

**Ejemplo de Salida** (todas las secciones habilitadas):
```
═══ Session Summary ═══════════════════
ID:       abc-123-def-456...
Name:     Fix session summary hook
Branch:   main
Duration: Wall 5m 28s | Active 1m 33s | 12 turns | Exit: user

Tool Calls: 29 (OK 27 / ERR 2)
  Edit: 13  Bash: 8  Read: 6  Grep: 1  Glob: 1

Errors: 2
  Bash: "command not found: rtk" (x1)
  Edit: "old_string not unique" (x1)

Files: 3 read · 2 edited · 1 created
  session-summary.sh (8 edits), settings.json (3 edits)

Features: MCP (perplexity x4, chrome x12) · Agents (Explore x3, Plan x1) · Skills (commit)

Git: +142 -37 lines · 4 files changed
Code: +87 -12 net (via Edit/Write)

Model Usage         Reqs    Input    Output
claude-opus-4-6       59      93K      628
Cache: 85% hit rate (3.9M read / 322K created)
Est. Cost: $0.045

RTK Savings: 24 cmds · ~12.4K tokens saved (73%)
Turns: 12 (8 interactive · 4 auto) · Avg 6.7s/turn
═══════════════════════════════════════
```

**Configuración**:
```json
{
  "hooks": {
    "SessionEnd": [{
      "hooks": [{
        "type": "command",
        "command": "~/.claude/hooks/session-summary.sh"
      }]
    }]
  }
}
```

**Instalación Rápida**: Sistema de plugins (ver arriba) o manual: `session-summary-config.sh install` (copia hooks + actualiza settings.json)

**Cómo se compara con el parche `/cost` de tweakcc**:

[tweakcc](https://github.com/Piebald-AI/tweakcc) (1K+ estrellas) parchea el `cli.js` de Claude Code para rehabilitar `/cost` para suscriptores Pro/Max. Enfoque diferente, compensaciones diferentes:

| | tweakcc `/cost` | session-summary.sh |
|---|---|---|
| Enfoque | Parchea el binario de Claude Code | API oficial de hooks (sin modificación) |
| Sobrevive actualizaciones de CC | No (re-aplicar en cada actualización) | Sí |
| Disparador | Manual (comando `/cost`) | Automático al salir de la sesión |
| Métricas | Costo, duración, tokens, LOC | 15 secciones (costo, tokens, herramientas, errores, archivos, funcionalidades, git diff, LOC, caché, RTK, proporción...) |
| Historial | No | Log JSONL con todas las métricas |
| Dependencias | Node.js | jq (bash nativo) |

tweakcc es una herramienta más amplia (temas, prompts, toolsets) — el parche `/cost` es una funcionalidad entre muchas. Este hook se enfoca específicamente en analítica de sesiones con métricas más profundas y cero modificación de los internos de Claude Code.

### auto-format.sh / auto-format.ps1

**Evento**: `PostToolUse` (Edit, Write)

Formatea automáticamente los archivos después de editarlos:

| Extensión | Formateador |
|-----------|-------------|
| `.ts`, `.tsx`, `.js`, `.jsx` | Prettier |
| `.json`, `.css`, `.scss`, `.md` | Prettier |
| `.prisma` | `prisma format` |
| `.py` | Black / autopep8 |
| `.go` | `go fmt` |

**Operación Silenciosa**: Sin salida, los fallos se ignoran para evitar bloquear a Claude.

**Requisitos**: Instala los formateadores en tu proyecto:
```bash
# Proyectos Node.js
npm install -D prettier

# Proyectos Python
pip install black

# Proyectos Go (incluido)
go fmt
```

### notification.sh

**Evento**: `Notification` (solo macOS)

Alertas sonoras contextuales basadas en el contenido de la notificación:

| Contexto | Sonido | Activado Por |
|----------|--------|--------------|
| Éxito | Hero.aiff | "completed", "done", "success" |
| Error | Basso.aiff | "error", "failed", "problem" |
| Esperando | Submarine.aiff | "waiting", "permission", "input" |
| Advertencia | Sosumi.aiff | "warning", "attention", "alert" |
| Por defecto | Ping.aiff | Otras notificaciones |

**Características**:
- No bloqueante (se reproduce en segundo plano)
- Notificaciones nativas de macOS
- Detección automática de contexto mediante palabras clave
- Soporte multiidioma (inglés/francés)

**Requisitos**: macOS con `afplay` y `osascript` (incluidos)

## Configuración

Los hooks se configuran en `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/dangerous-actions-blocker.sh",
          "timeout": 5000
        }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/auto-format.sh",
          "timeout": 10000
        }]
      }
    ],
    "Notification": [
      {
        "hooks": [{
          "type": "command",
          "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/notification.sh",
          "timeout": 5000
        }]
      }
    ]
  }
}
```

**Patrones de Matcher**:
- `".*"` - Coincide con todas las herramientas
- `"Bash"` - Coincide solo con la herramienta Bash
- `"Edit|Write"` - Coincide con Edit O Write
- `"Bash|Edit|Write"` - Coincide con múltiples herramientas

## Crear Hooks Personalizados

### Plantilla Básica

```bash
#!/bin/bash
# Hook: [EventType] - Descripción
# Exit 0 = éxito/permitir, Exit 2 = bloquear (solo PreToolUse)

set -e

# Leer JSON desde stdin
INPUT=$(cat)

# Extraer datos
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty')
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

# Tu lógica aquí...

# Retornar JSON opcional
cat << EOF
{
  "systemMessage": "Mensaje mostrado a Claude",
  "hookSpecificOutput": {
    "additionalContext": "Contexto adicional agregado"
  }
}
EOF

exit 0
```

### Variables de Entorno

Disponibles en scripts de hooks:

| Variable | Descripción |
|----------|-------------|
| `CLAUDE_PROJECT_DIR` | Ruta del proyecto actual |
| `CLAUDE_FILE_PATHS` | Archivos pasados con el flag `-f` |
| `CLAUDE_TOOL_INPUT` | Entrada de herramienta como JSON |
| `HOME` | Directorio home del usuario |

### Buenas Prácticas

1. **Timeout corto**: Máximo 5-10s para evitar bloquear a Claude
2. **Falla graciosamente**: Usa `|| true` para operaciones no críticas
3. **Registro mínimo**: Evita stdout excepto para JSON estructurado
4. **Requiere jq**: Parsea JSON con `jq` para mayor confiabilidad
5. **Prueba exhaustivamente**: Prueba con diversas entradas antes de desplegar
6. **Documenta el comportamiento**: Comentarios claros sobre lo que hace el hook
7. **Maneja errores**: Mensajes de error adecuados para depuración

### Ejemplo: Enriquecimiento de Contexto Git

Crea `git-context.sh` (evento UserPromptSubmit):

```bash
#!/bin/bash
# Hook: UserPromptSubmit - Agregar contexto Git a los prompts

set -e

INPUT=$(cat)

# Obtener información de Git
BRANCH=$(git rev-parse --abbrev-ref HEAD 2>/dev/null || echo "unknown")
LAST_COMMIT=$(git log -1 --oneline 2>/dev/null || echo "none")
UNCOMMITTED=$(git status --short 2>/dev/null | wc -l | tr -d ' ')
STAGED=$(git diff --cached --name-only 2>/dev/null | wc -l | tr -d ' ')

# Retornar contexto enriquecido
cat << EOF
{
  "systemMessage": "[Git] Branch: $BRANCH | Last: $LAST_COMMIT | Uncommitted: $UNCOMMITTED files | Staged: $STAGED files"
}
EOF

exit 0
```

Registrar en settings:
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [{
          "type": "command",
          "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/git-context.sh",
          "timeout": 3000
        }]
      }
    ]
  }
}
```

## Instalación

### A Nivel de Proyecto (Compartido con el Equipo)

1. Crea el directorio de hooks:
```bash
mkdir -p .claude/hooks
```

2. Copia el hook desde los ejemplos:
```bash
cp /path/to/examples/hooks/bash/dangerous-actions-blocker.sh .claude/hooks/
chmod +x .claude/hooks/*.sh
```

3. Configura en `.claude/settings.json` (consulta la sección de Configuración arriba)

4. Haz commit al repositorio:
```bash
git add .claude/hooks/ .claude/settings.json
git commit -m "Add Claude Code hooks"
```

### Personal/Global (Solo en Tu Máquina)

1. Crea el directorio global de hooks:
```bash
mkdir -p ~/.claude/hooks
```

2. Copia el hook:
```bash
cp /path/to/examples/hooks/bash/notification.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/*.sh
```

3. Configura en `~/.claude/settings.json`

**Prioridad**: Los hooks de proyecto sobrescriben los hooks globales.

## Notas Específicas por Plataforma

### macOS / Linux (Bash)

- Usa extensión `.sh`
- Requiere `chmod +x` para ejecución
- Separador de ruta: `/`
- Directorio home: `~` o `$HOME`

### Windows (PowerShell)

- Usa extensión `.ps1`
- Puede requerir política de ejecución: `Set-ExecutionPolicy RemoteSigned`
- Separador de ruta: `\`
- Directorio home: `$env:USERPROFILE`

## Solución de Problemas

### El Hook No Se Ejecuta

**Causa**: No está registrado en settings.json o la ruta es incorrecta

**Solución**: Verifica la configuración y usa rutas absolutas o `$CLAUDE_PROJECT_DIR`

### Permiso Denegado

**Causa**: El hook no es ejecutable

**Solución**:
```bash
chmod +x .claude/hooks/*.sh
```

### El Hook Bloquea Todo

**Causa**: Código de salida 2 sin condiciones

**Solución**: Revisa la lógica, asegúrate de que `exit 0` sea el caso por defecto

### Errores de Timeout

**Causa**: El hook tarda demasiado (>valor de timeout)

**Solución**: Optimiza el rendimiento del hook o aumenta el timeout en settings

### jq No Encontrado

**Causa**: `jq` no está instalado

**Solución**: Instala jq:
```bash
# macOS
brew install jq

# Ubuntu/Debian
sudo apt-get install jq

# Windows
choco install jq
```

## Ejemplos Avanzados

### Registrador de Actividad

Registra todas las operaciones de Claude en un archivo JSONL:

```bash
#!/bin/bash
# PostToolUse - Registrar toda la actividad

set -e

INPUT=$(cat)
TOOL=$(echo "$INPUT" | jq -r '.tool_name')
LOG_FILE="$HOME/.claude/logs/activity-$(date +%Y-%m-%d).jsonl"

mkdir -p "$(dirname "$LOG_FILE")"

# Crear entrada de log
cat << EOF >> "$LOG_FILE"
{"timestamp":"$(date -u +%Y-%m-%dT%H:%M:%SZ)","tool":"$TOOL","session":"$CLAUDE_SESSION_ID"}
EOF

exit 0
```

### Detector de Migraciones de Base de Datos

Alerta cuando se crean migraciones:

```bash
#!/bin/bash
# PostToolUse - Detectar migraciones de base de datos

set -e

INPUT=$(cat)
TOOL=$(echo "$INPUT" | jq -r '.tool_name')

if [[ "$TOOL" == "Write" ]]; then
    FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path')

    if [[ "$FILE" == *"/migrations/"* ]]; then
        cat << EOF
{
  "systemMessage": "⚠️ Migración de base de datos creada: $FILE\n\nRecordatorio:\n1. Revisa la migración cuidadosamente\n2. Prueba primero en la base de datos de desarrollo\n3. Ejecuta 'prisma migrate deploy' después del merge"
}
EOF
    fi
fi

exit 0
```

## Consideraciones de Seguridad

1. **Nunca Almacenes Secretos en Hooks**: Usa variables de entorno
2. **Valida la Entrada**: Siempre sanitiza los datos de stdin
3. **Limita el Alcance del Hook**: Usa matchers específicos, no `".*"`
4. **Revisa las Operaciones Bloqueadas**: Registra cuando los hooks bloquean acciones
5. **Prueba en Aislamiento**: Prueba los hooks fuera de Claude primero
6. **Control de Versiones**: Haz commit de los hooks al repositorio para compartir con el equipo

## Recursos

- [Guía Principal - Sección 7: Hooks](../../guide/ultimate-guide.md#7-hooks)
- [Documentación de Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Referencia de Eventos de Hook](../../guide/ultimate-guide.md#71-hook-events)

---

*Consulta la [guía principal](../../guide/ultimate-guide.md) para explicaciones detalladas y patrones avanzados.*
