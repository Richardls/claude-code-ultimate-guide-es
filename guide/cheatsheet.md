---
title: "Cheatsheet de Claude Code"
description: "Página imprimible de referencia diaria para máxima productividad con Claude Code"
tags: [cheatsheet, reference]
---

# Cheatsheet de Claude Code

**1 página imprimible** - Elementos esenciales diarios para máxima productividad

**Autor**: Florian BRUNIAUX | Founding Engineer [@Méthode Aristote](https://methode-aristote.fr)

**Escrito con**: Claude (Anthropic)

**Versión**: 3.32.2 | **Última Actualización**: Febrero 2026

---

## Comandos Esenciales

| Comando | Acción |
|---------|--------|
| `/help` | Ayuda contextual |
| `/clear` | Reiniciar conversación |
| `/compact` | Liberar contexto |
| `/status` | Estado de la sesión + uso de contexto |
| `/context` | Desglose detallado de tokens |
| `/plan` | Entrar en Plan Mode (sin cambios) |
| `/execute` | Salir de Plan Mode (aplicar cambios) |
| `/model` | Cambiar modelo (sonnet/opus/opusplan) |
| `/insights` | Analítica de uso + reporte de optimización |
| `/simplify` | Detectar sobre-ingeniería en código modificado + auto-corrección |
| `/batch` | Refactorizaciones a gran escala con 5-30 agentes paralelos en worktree |
| `/teleport` | Teleportar sesión desde la web |
| `/tasks` | Monitorear tareas en segundo plano |
| `/remote-env` | Configurar entorno en la nube |
| `/remote-control` | Iniciar sesión de control remoto (Research Preview, Pro/Max) |
| `/rc` | Alias para /remote-control |
| `/mobile` | Obtener enlaces de descarga de la app móvil de Claude |
| `/fast` | Alternar modo rápido (2.5x velocidad, 6x costo) |
| `/voice` | Alternar entrada de voz (mantén Space para hablar, suelta para enviar) |
| `/loop [intervalo] [prompt]` | Ejecutar un prompt de forma repetida (ej: `/loop 5m check the deploy`, por defecto 10m) |
| `/stats` | Gráfico de uso, modelo favorito, racha |
| `/rename [nombre]` | Nombrar o renombrar la sesión actual |
| `/copy` | Selector interactivo para copiar un bloque de código o respuesta completa |
| `/debug` | Solución de problemas sistemática |
| `/exit` | Salir (o Ctrl+D) |

---

## Atajos de Teclado

| Atajo | Acción |
|-------|--------|
| `Shift+Tab` | Ciclar modos de permisos |
| `Esc` x 2 | Rebobinar (deshacer) |
| `Ctrl+C` | Interrumpir |
| `Ctrl+R` | Buscar en historial de comandos |
| `Ctrl+L` | Limpiar pantalla (mantiene contexto) |
| `Tab` | Autocompletar |
| `Shift+Enter` | Nueva línea |
| `Ctrl+B` | Tareas en segundo plano |
| `Ctrl+F` | Eliminar todos los agentes en segundo plano (doble presión) |
| `Alt+T` | Alternar thinking |
| `Space` (mantener) | Entrada de voz (requiere `/voice` habilitado) |
| `Ctrl+D` | Salir |

---

## Referencias de Archivos

```
@path/to/file.ts    → Referenciar un archivo
@agent-name         → Llamar a un agente
!shell-command      → Ejecutar comando de shell
```

| IDE | Atajo |
|-----|-------|
| VS Code | `Alt+K` |
| JetBrains | `Cmd+Option+K` |

---

## Funcionalidades Poco Conocidas (Pero Oficiales!)

| Funcionalidad | Desde | Qué Hace |
|---------------|-------|----------|
| **Tasks API** | v2.1.16 | Listas de tareas persistentes con dependencias |
| **Background Agents** | v2.0.60 | Sub-agentes trabajan mientras tú codificas |
| **Agent Teams** | v2.1.32 | Coordinación multi-agente (TeamCreate/SendMessage) |
| **Auto-Memories** | v2.1.32 | Captura automática de contexto entre sesiones |
| **Session Forking** | v2.1.19 | Rebobinar + crear línea temporal paralela |
| **LSP Tool** | v2.0.74 | Navegación tipo IDE: símbolos, tipos, refs. ~50ms vs 45s con grep. 11 lenguajes |
| **Voice Mode** | v2.1.x | Entrada de voz nativa, transcripción gratuita, sin impacto en rate limit |
| **Remote Control** | v2.1.51 | Controlar sesión local desde teléfono/navegador (Research Preview, Pro/Max) |
| **`/loop`** | v2.1.71 | Programador recurrente: `/loop 5m check the deploy` — se ejecuta en segundo plano mientras trabajas |
| **Skill Evals** | Mar 2026 | Dos tipos de skills: Capability Uplift (llena brecha del modelo, se desvanece) / Encoded Preference (codifica flujo de trabajo, permanece). Benchmark Mode, A/B testing, Trigger Tuning. |

**Activar LSP**: Agrega a `~/.claude/settings.json` -> `{ "env": { "ENABLE_LSP_TOOL": "1" } }` (requiere servidor LSP instalado para tu lenguaje: `tsserver`, `pylsp`, `gopls`, `rust-analyzer`, `sourcekit-lsp`...)

**Consejo pro**: Estas no son "secretos" — están en el [CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md). ¡Léelo!

---

## Modos de Permisos

| Modo | Edición | Ejecución |
|------|---------|-----------|
| Default | Pregunta | Pregunta |
| acceptEdits | Auto | Pregunta |
| Plan Mode | No | No |
| dontAsk | Solo si está en reglas allow | Solo si está en reglas allow |
| bypassPermissions | Auto | Auto (solo CI/CD) |

**Shift+Tab** para cambiar de modo

---

## Memoria y Configuración (2 niveles)

| Nivel | macOS/Linux | Windows | Alcance | Git |
|-------|-------------|---------|---------|-----|
| **Proyecto** | `.claude/` | `.claude\` | Equipo | Si |
| **Personal** | `~/.claude/` | `%USERPROFILE%\.claude\` | Tú (todos los proyectos) | No |

**Prioridad**: Proyecto anula Personal

| Archivo | Ubicación | Uso |
|---------|-----------|-----|
| `CLAUDE.md` | Raíz del proyecto | Memoria del equipo (instrucciones) |
| `settings.json` | `.claude/` | Configuración del equipo (hooks) |
| `settings.local.json` | `.claude/` | Tus anulaciones de configuración |
| `CLAUDE.md` | `~/.claude/` (Win: `%USERPROFILE%\.claude\`) | Memoria personal |

---

## Estructura de la Carpeta .claude/

```
.claude/
├── CLAUDE.md           # Memoria local (gitignored)
├── settings.json       # Hooks (committed)
├── settings.local.json # Permisos (no committed)
├── agents/             # Agentes personalizados
├── commands/           # Slash commands
├── hooks/              # Scripts de eventos
├── rules/              # Reglas cargadas automáticamente
└── skills/             # Módulos de conocimiento
```

---

## Flujo de Trabajo Típico

```
1. Iniciar sesión      → claude
2. Verificar contexto  → /status
3. Plan Mode           → Shift+Tab x 2 (para tareas complejas)
4. Describir tarea     → Prompt claro y específico
5. Revisar cambios     → ¡Siempre lee el diff!
6. Aceptar/Rechazar    → y/n
7. Verificar           → Ejecutar tests
8. Commit              → Cuando la tarea esté completa
9. /compact            → Cuando el contexto >70%
```

---

## Gestión de Contexto (CRÍTICO)

### Barra de Estado

```
Model: Sonnet | Ctx: 89.5k | Cost: $2.11 | Ctx(u): 56.0%
```
**Vigila `Ctx(u):`** -> >70% = `/compact`, >85% = `/clear`

**Barra de estado mejorada ([ccstatusline](https://github.com/sirmalloc/ccstatusline)):** Agrega a `~/.claude/settings.json`:
```json
{ "statusLine": { "type": "command", "command": "npx -y ccstatusline@latest", "padding": 0 } }
```

### Umbrales de Contexto

| Contexto % | Estado | Acción |
|------------|--------|--------|
| 0-50% | Verde | Trabaja libremente |
| 50-70% | Amarillo | Sé selectivo |
| 70-90% | Naranja | `/compact` ahora |
| 90%+ | Rojo | `/clear` requerido |

### Acciones por Síntoma

| Señal | Acción |
|-------|--------|
| Respuestas cortas | `/compact` |
| Olvidos frecuentes | `/clear` |
| >70% de contexto | `/compact` |
| Tarea completada | `/clear` |

### Comandos de Recuperación de Contexto

| Comando | Uso |
|---------|-----|
| `/compact` | Resumir y liberar contexto |
| `/clear` | Inicio limpio |
| `/rewind` | Deshacer cambios recientes |
| `claude -c` | Retomar última sesión (flag de CLI) |
| `claude -r <id>` | Retomar sesión específica (flag de CLI) |

---

## Bajo el Capó (Datos Rápidos)

| Concepto | Punto Clave |
|----------|-------------|
| **Master Loop** | Simple `while(tool_call)` — sin DAGs, sin clasificadores |
| **Tools** | 8 principales: Bash, Read, Edit, Write, Grep, Glob, Task, TodoWrite |
| **Contexto** | ~200K tokens, auto-compacta al 75-92% |
| **Sub-agentes** | Contexto aislado, profundidad máxima=1 |
| **Filosofía** | "Menos andamiaje, más modelo" — confía en el razonamiento de Claude |

**Profundizar**: [Arquitectura e Internos](./architecture.md)

---

## Plan Mode y Thinking

| Funcionalidad | Activación | Uso |
|---------------|------------|-----|
| **Plan Mode** | `Shift+Tab x 2` o `/plan` | Explorar sin modificar |
| **OpusPlan** | `/model opusplan` | Opus para planificación, Sonnet para ejecución |

> **Opus 4.6** (v2.1.68+): Esfuerzo por defecto = **medium** para Max/Team. Usa `ultrathink` para forzar esfuerzo alto en el siguiente turno. "think hard" sigue siendo cosmético.

| Control | Acción | Persistencia |
|---------|--------|--------------|
| **Alt+T** | Alternar thinking on/off | Sesión |
| **/config** | Habilitar/deshabilitar globalmente | Permanente |
| **`/model` slider** | Flechas izquierda/derecha: `low\|medium\|high` | Sesión |
| **`CLAUDE_CODE_EFFORT_LEVEL`** | Variable de entorno: `low\|medium\|high` | Sesión de shell |
| **`effortLevel` setting** | En settings.json: `low\|medium\|high` | Permanente |

**Consejo de costos**: Para tareas simples, Alt+T para deshabilitar thinking -> más rápido y más barato.

**Flujo de trabajo OpusPlan**: `/model opusplan` -> `Shift+Tab x 2` (planificar con Opus) -> `Shift+Tab` (ejecutar con Sonnet)

**Requerido para**: funcionalidades >3 archivos, arquitectura, debugging complejo

### Selección Rápida de Modelo

| Tarea | Modelo | Esfuerzo |
|-------|--------|----------|
| Renombrar, boilerplate, generación de tests | Haiku | low |
| Desarrollo de funcionalidades, debug, refactorización | Sonnet | medium-high |
| Arquitectura, auditoría de seguridad | Opus | high-max |

> Tabla de decisión completa con estimaciones de costos: [Sección 2.5 Guía de Selección de Modelo y Thinking](ultimate-guide.md#25-model-selection--thinking-guide)

### Cambio Dinámico de Modelo (Mid-Session)

**Patrón**: Iniciar con Sonnet (velocidad) -> cambiar a Opus (complejidad) -> volver a Sonnet

**Flujo de trabajo**:
```bash
# Inicio de sesión (Sonnet por defecto)
claude

# Funcionalidad compleja encontrada
> "Implement OAuth2 flow with PKCE"
/model opus                    # Cambiar a razonamiento profundo

# Funcionalidad completada, volver a la rutina
/model sonnet                  # Optimización de velocidad + costo
```

**Mejores Prácticas**:
- Cambia **en los límites entre tareas**, no a mitad de tarea
- Usa Opus para: decisiones de arquitectura, debugging complejo, código crítico de seguridad
- Usa Sonnet para: ediciones rutinarias, refactorización, escritura de tests
- Usa Haiku para: correcciones simples, typos, verificaciones de validación
- No cambies a mitad de implementación (pérdida de contexto)

**Impacto en Costos**:
| Modelo | Input | Output | Caso de Uso |
|--------|-------|--------|-------------|
| Opus  | $15/MTok | $75/MTok | Razonamiento complejo (10-20% de las tareas) |
| Sonnet | $3/MTok | $15/MTok | La mayoría del desarrollo (70-80% de las tareas) |
| Haiku | $0.25/MTok | $1.25/MTok | Validación simple (5-10% de las tareas) |

El **cambio dinámico** optimiza costos mientras mantiene calidad en tareas complejas.

**Fuente**: [Gur Sannikov embedded engineering workflow](https://www.linkedin.com/posts/gursannikov_claudecode-embeddedengineering-aiagents-activity-7423851983331328001-DrFb)

---

## Servidores MCP

| Servidor | Propósito |
|----------|-----------|
| **Serena** | Indexación + memoria de sesión + búsqueda de símbolos |
| **grepai** | Búsqueda semántica + análisis de grafo de llamadas |
| **Context7** | Documentación de bibliotecas |
| **Sequential** | Razonamiento estructurado |
| **Playwright** | Automatización de navegador |
| **Postgres** | Consultas a base de datos |
| **doobidoo** | Memoria semántica + multi-cliente + Knowledge Graph |

**Memoria de Serena**: `write_memory()` / `read_memory()` / `list_memories()`

**Indexación de Serena**:
```bash
# Índice inicial
uvx --from git+https://github.com/oraios/serena serena project index

# Reconstrucción forzada
serena project index --force-full

# Actualización incremental (más rápida)
serena project index --incremental --parallel 4
```

Verificar estado: `/mcp`

---

## Creación de Componentes Personalizados

### Agente (`.claude/agents/my-agent.md`)
```yaml
---
name: my-agent
description: Use when [trigger]
model: sonnet
tools: Read, Write, Edit, Bash
---
# Instructions here
```

### Comando (`.claude/commands/my-command.md`)
```markdown
# Command Name
Instructions for what to do...
$ARGUMENTS[0] $ARGUMENTS[1] (or $0 $1) - user args
```

### Hook (macOS/Linux: `.sh` | Windows: `.ps1`)

**Bash** (macOS/Linux):
```bash
#!/bin/bash
INPUT=$(cat)
# Process JSON input
exit 0  # 0=continue, 2=block
```

**PowerShell** (Windows):
```powershell
$input = [Console]::In.ReadToEnd() | ConvertFrom-Json
# Process JSON input
exit 0  # 0=continue, 2=block
```

---

## Anti-patrones

| No hagas | Haz |
|----------|-----|
| Prompts vagos | Especifica archivo + línea con referencias @ |
| Aceptar sin leer | Lee cada diff |
| Ignorar advertencias | Usa `/compact` al 70% |
| Saltar permisos | Nunca en producción |
| Solo restricciones negativas | Proporciona alternativas |

---

## Fórmula Rápida de Prompting

```
QUÉ: [Entregable concreto]
DÓNDE: [Rutas de archivos]
CÓMO: [Restricciones, enfoque]
VERIFICAR: [Criterios de éxito]
```

**Ejemplo:**
```
Add input validation to the login form.
WHERE: src/components/LoginForm.tsx
HOW: Use Zod schema, show inline errors
VERIFY: Empty email shows error, invalid format shows error
```

---

## Referencia Rápida de Flags de CLI

| Flag | Uso |
|------|-----|
| `-p "query"` | Modo no interactivo (CI/CD) |
| `-c` / `--continue` | Continuar última sesión |
| `-r` / `--resume <id>` | Retomar sesión específica |
| `--teleport` | Teleportar sesión desde la web |
| `remote-control` | Subcomando: iniciar sesión de control remoto |
| `--model sonnet` | Cambiar modelo |
| `--add-dir ../lib` | Permitir acceso fuera del CWD |
| `--permission-mode plan` | Plan mode |
| `--tools "Tool1,Tool2"` | Habilitar herramientas específicas para la sesión |
| `--max-budget-usd 5.00` | Límite máximo de gasto en API (modo print) |
| `--system-prompt "..."` | Agregar system prompt personalizado |
| `--worktree` / `-w` | Ejecutar en worktree git aislado |
| `--dangerously-skip-permissions` | Auto-aceptar (usar con cuidado) |
| `--debug` | Salida de debug |
| `--allowedTools "Edit,Read"` | Lista blanca de herramientas |

> Referencia completa de CLI (~45 flags): consulta la [referencia de CLI en code.claude.com](https://docs.anthropic.com/en/docs/claude-code/cli-reference)

---

## Comandos de Debug

```bash
claude --version     # Versión
claude update        # Verificar/instalar actualizaciones
claude doctor        # Diagnóstico
claude --debug       # Modo verbose
claude --mcp-debug   # Debug de MCPs
/mcp                 # Estado de MCP (dentro de Claude)
```

---

## Modo CI/CD (Headless)

```bash
# Ejecución no interactiva
claude -p "analyze this file" src/api.ts

# Salida JSON
claude -p "review" --output-format json

# Modelo económico
claude -p "lint" --model haiku

# Con auto-aceptación
claude -p "fix typos" --dangerously-skip-permissions
```

---

## Remote Control — Acceso Móvil (v2.1.51+, Research Preview)

> **Solo Pro/Max** — no disponible en Team, Enterprise ni API keys

```bash
# Iniciar desde terminal (nueva sesión)
claude remote-control

# O desde dentro de una sesión activa:
/rc        # (o /remote-control)
```

**Conectar desde teléfono/tablet/navegador:**
1. Escanea el **código QR** (presiona barra espaciadora después de iniciar)
2. O abre la **URL de sesión** en el navegador / app móvil de Claude
3. O: `/mobile` -> muestra enlaces de App Store + Play Store

| Limitación Conocida | Detalle |
|--------------------|---------|
| 1 sesión a la vez | Solo una sesión remota activa |
| Slash commands no funcionan | `/new`, `/compact` = texto plano remotamente -> usa desde terminal local |
| El terminal debe permanecer abierto | Cerrar el terminal local termina la sesión |
| Timeout de red | ~10 min de desconexión -> la sesión expira |

**Avanzado: multi-sesión con tmux** (evadir límite de 1 sesión)
```bash
tmux new-session -s dev
# Cada panel = su propia sesión de claude
# Ejecuta /rc en el panel que quieras controlar remotamente
```

**Auto-habilitar:** `/config` -> alternar "Remote Control: auto-enable"

**Documentación completa**: [§9.22 Remote Control](ultimate-guide.md#922-remote-control-mobile-access) | [Notas de seguridad](security-hardening.md#remote-control-security)

---

## Gestión de Tareas (v2.1.16+)

**Dos sistemas disponibles:**

| Sistema | Cuándo Usar | Persistencia |
|---------|-------------|--------------|
| **Tasks API** (v2.1.16+) | Proyectos multi-sesión, dependencias | Disco (`~/.claude/tasks/`) |
| **TodoWrite** (Legacy) | Simple, sesión única | Solo sesión |

### Comandos de Tasks API

```bash
# Habilitar persistencia entre sesiones
export CLAUDE_CODE_TASK_LIST_ID="project-name"
claude

# Dentro de Claude: Crear jerarquía de tareas
> "Create tasks for auth system with dependencies"

# Retomar después (nueva sesión)
export CLAUDE_CODE_TASK_LIST_ID="project-name"
claude
> "TaskList to see current state"
```

**Capacidades clave:**
- **Persistente**: Sobrevive al fin de sesión, compactación de contexto
- **Dependencias**: La Tarea A bloquea la Tarea B
- **Multi-sesión**: Transmitir estado a múltiples terminales
- **Estado**: pending -> in_progress -> completed/failed

**Limitación**: TaskList muestra `id`, `subject`, `status`, `blockedBy` solamente.
Para `description`/`metadata` -> usa `TaskGet(taskId)` por tarea.

**Consejo**: Almacena información clave en `subject` para escaneo rápido.

**Flag de migración** (v2.1.19+):
```bash
# Revertir al viejo sistema TodoWrite
CLAUDE_CODE_ENABLE_TASKS=false claude
```

**-> Flujo de trabajo completo**: [guide/workflows/task-management.md](../workflows/task-management.md)

---

## Las Reglas de Oro

1. **Siempre revisa los diffs** antes de aceptar
2. **Usa `/compact`** antes de que el contexto sea crítico (>70%)
3. **Sé específico** en las solicitudes (QUÉ, DÓNDE, CÓMO, VERIFICAR)
4. **Plan Mode primero** para tareas complejas/riesgosas
5. **Crea CLAUDE.md** para cada proyecto
6. **Haz commit frecuentemente** después de cada tarea completada
7. **Sabe qué se envía** — prompts, archivos, resultados de MCP -> Anthropic ([opt-out de entrenamiento](https://claude.ai/settings/data-privacy-controls))

---

## Árbol de Decisión Rápida

```
Tarea simple        → Solo pídele a Claude
Tarea compleja      → Tasks API para planificar primero
Cambio riesgoso     → Plan Mode primero
Tarea repetitiva    → Crear agente o comando
Contexto lleno      → /compact o /clear
Necesitas docs      → Usa Context7 MCP
Análisis profundo   → Usa Opus (thinking activado por defecto)
```

---

## Solución Rápida de Problemas Comunes

| Problema | Solución |
|----------|----------|
| "Command not found" | Verifica PATH, reinstala npm global |
| Contexto muy alto (>70%) | `/compact` inmediatamente |
| Respuestas lentas | `/compact` o `/clear` |
| MCP no funciona | `claude mcp list`, verifica configuración |
| Permiso denegado | Verifica `settings.local.json` |
| Hook bloqueando | Verifica código de salida del hook, revisa la lógica |

**Script de Verificación de Salud** (guarda y ejecuta):
```bash
# macOS/Linux
which claude && claude doctor && claude mcp list

# Windows PowerShell
where.exe claude; claude doctor; claude mcp list
```

---

## Optimización de Costos

| Modelo | Úsalo Para | Costo |
|--------|------------|-------|
| Haiku | Correcciones simples, revisiones | $ |
| Sonnet | La mayoría del desarrollo | $$ |
| Opus | Arquitectura, bugs complejos | $$$ |
| OpusPlan | Planificar (Opus) + Ejecutar (Sonnet) | $$ |

**Consejo**: Usa `--add-dir` para permitir acceso de herramientas a directorios fuera de tu directorio de trabajo actual

---

## Herramientas de la Comunidad

| Herramienta | Propósito | Instalación |
|-------------|-----------|-------------|
| **ccusage** | Seguimiento de costos y reportes | `bunx ccusage daily` |
| **RTK** | Reducción de tokens (60-90%) | `brew install rtk-ai/tap/rtk` o `cargo install rtk` · [Sitio](https://www.rtk-ai.app/) |
| **claude-code-viewer** | UI de historial de sesiones | `npx @kimuson/claude-code-viewer` |
| **Entire CLI** | Checkpoints de sesión + gobernanza | [entire.io](https://entire.io) (Feb 2026) |

> **Entire CLI**: Plataforma nativa para agentes del ex-CEO de GitHub con checkpoints rebobinables, puertas de aprobación, rastros de auditoría. Para cumplimiento (SOC2, HIPAA) o flujos de trabajo multi-agente.

---

## Recursos

- **Documentación oficial**: [docs.anthropic.com/claude-code](https://docs.anthropic.com/en/docs/claude-code)
- **Guía avanzada**: [Claudelog.com](https://claudelog.com/) - Consejos y patrones
- **Guía completa**: `ultimate-guide.md` (este repo)
- **Whitepapers (FR + EN)**: [florian.bruniaux.com/guides](https://www.florian.bruniaux.com/guides) — 9 PDFs enfocados
- **Memoria de proyecto**: Crea `CLAUDE.md` en la raíz del proyecto
- **DeepSeek (costo-efectivo)**: Configura via `ANTHROPIC_BASE_URL`

---

**Autor**: Florian BRUNIAUX | [@Méthode Aristote](https://methode-aristote.fr) | Escrito con Claude

*Última actualización: Febrero 2026 | Versión 3.32.2*
