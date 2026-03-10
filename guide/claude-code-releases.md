---
title: "Historial de Releases de Claude Code"
description: "Changelog condensado de las releases oficiales de Claude Code con destacados y cambios incompatibles"
tags: [reference, release]
---

# Historial de Releases de Claude Code

> Changelog condensado de las releases oficiales de Claude Code.
> **Detalles completos**: [github.com/anthropics/claude-code/CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
> **Legible por máquinas**: [claude-code-releases.yaml](../machine-readable/claude-code-releases.yaml)

**Última versión**: v2.1.69 | **Actualizado**: 2026-03-05

---

## Navegación rápida

- [Serie 2.1.x (enero-marzo 2026)](#serie-21x-enero-marzo-2026) — Aislamiento por worktree, agentes en segundo plano, hook ConfigChange, modo Fast con Opus 4.6, contexto de 1M, conectores MCP de claude.ai, remote-control, auto-memory, comando /copy, HTTP hooks, compartir configuración de worktree, ultrathink reintroducido, hook InstructionsLoaded, 4 correcciones de seguridad
- [Serie 2.0.x (nov 2025 - ene 2026)](#serie-20x-noviembre-2025---enero-2026) — Opus 4.5, Claude in Chrome, agentes en segundo plano
- [Resumen de cambios incompatibles](#resumen-de-cambios-incompatibles)
- [Hitos destacados](#hitos-destacados)

---

## Serie 2.1.x (enero-marzo 2026)

### v2.1.69 (2026-03-04)

- **Seguridad**: Corregido el descubrimiento anidado de skills que cargaba skills desde directorios en gitignore como `node_modules` — corrección de seguridad crítica
- **Seguridad**: Corregido bypass de symlink que permitía escrituras fuera del directorio de trabajo en modo `acceptEdits`
- **Seguridad**: Corregido diálogo de confianza que habilitaba silenciosamente todos los servidores `.mcp.json` en la primera ejecución (ahora se requiere aprobación por servidor)
- **Seguridad**: Corregido sandbox que no bloqueaba dominios no permitidos cuando `allowManagedDomainsOnly` estaba habilitado
- **Nuevo**: Evento de hook `InstructionsLoaded` que se dispara cuando archivos CLAUDE.md o `.claude/rules/*.md` se cargan en el contexto
- **Nuevo**: Campos `agent_id`, `agent_type`, `worktree` agregados a todos los eventos de hooks (seguimiento de subagentes, metadatos de worktree)
- **Nuevo**: Variable `${CLAUDE_SKILL_DIR}` para que las skills referencien su propio directorio de instalación en el contenido de SKILL.md
- **Nuevo**: Comando `/reload-plugins` para activar cambios pendientes de plugins sin reiniciar Claude Code
- **Nuevo**: Voice STT expandido a 20 idiomas (+10: ruso, polaco, turco, holandés, ucraniano, griego, checo, danés, sueco, noruego)
- **Nuevo**: Configuración `sandbox.enableWeakerNetworkIsolation` (macOS) para herramientas Go (gh, gcloud, terraform) detrás de proxy MITM
- **Nuevo**: Configuración `includeGitInstructions` (y variable de entorno `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS`) para remover instrucciones integradas de commit/PR del system prompt
- **Nuevo**: Opción de configuración `oauth.authServerMetadataUrl` para servidores MCP con descubrimiento OAuth personalizado
- **Nuevo**: `pluginTrustMessage` en configuración administrada para contexto de confianza de plugins específico de la organización
- **Nuevo**: Argumento opcional `--name` para `/remote-control` para establecer un título de sesión personalizado visible en claude.ai/code
- **Cambiado**: Usuarios de Sonnet 4.5 en Pro/Max/Team migrados automáticamente a Sonnet 4.6
- **Cambiado**: El selector de `/resume` ahora muestra el prompt más reciente en lugar del primero
- **Corregido**: 15+ fugas de memoria — React Compiler memoCache, scopes de renderizado REPL (~35MB en 1000 turnos), fijación de historial de teammate, acumulación de eventos de hooks
- **Corregido**: Reducción de ~16MB en memoria base (carga diferida de Yoga WASM)
- **Corregido**: Contenido binario MCP (PDFs, documentos Office, audio) ahora se guarda en disco con extensión correcta en lugar de base64 crudo en el contexto
- **Corregido**: Rendimiento de inicio — carga de skills/plugins, subproceso git de worktree, keychain de macOS, configuración administrada
- **Corregido**: Escape no interrumpía el turno en ejecución cuando el campo de entrada tenía texto borrador
- **Corregido**: CLAUDE.md, slash commands, agentes y reglas duplicados al ejecutar desde un worktree anidado
- **Corregido**: Corrupción del keychain de macOS con múltiples servidores MCP OAuth (desbordamiento de buffer stdin)

### v2.1.68 (2026-03-04)

- **Cambiado**: Opus 4.6 ahora usa esfuerzo medio por defecto para suscriptores Max y Team (punto óptimo entre velocidad y profundidad)
- **Nuevo**: Reintroducida la palabra clave `ultrathink` para habilitar esfuerzo alto específicamente para el siguiente turno
- **Incompatible**: Opus 4 y Opus 4.1 eliminados de Claude Code en API de primera parte — usuarios migrados automáticamente a Opus 4.6

### v2.1.66 (2026-03-04)

- **Corregido**: Reducción de logs de error innecesarios

### v2.1.63 (2026-02-27)

- **Nuevo**: HTTP hooks — los hooks ahora pueden hacer `POST` de JSON a una URL y recibir JSON de vuelta, en lugar de ejecutar un comando shell. Útil para integraciones CI/CD y endpoints backend sin estado (v2.1.63+)
- **Nuevo**: Configuraciones de proyecto y auto-memory ahora compartidos entre todos los git worktrees del mismo repositorio
- **Nuevo**: Slash commands empaquetados `/simplify` y `/batch`
- **Nuevo**: Variable de entorno `ENABLE_CLAUDEAI_MCP_SERVERS=false` para desactivar la exposición de servidores MCP de claude.ai
- **Mejorado**: El comando `/model` muestra el modelo actualmente activo en el selector
- **Corregido**: Gran ola de fugas de memoria — listeners de WebSocket, cachés MCP, caché de detección de raíz git, caché de parseo JSON, caché de prefijo bash, AppState de subagente después de compactación, cachés de fetch de servidores MCP en reconexión
- **Corregido**: Sesiones remotas de VSCode que no aparecían en el historial de conversaciones
- **Corregido**: `/clear` no reseteaba las skills en caché (contenido de skills obsoleto persistía en nueva conversación)
- **Corregido**: Salida de slash commands locales (ej. `/cost`) apareciendo como mensajes de usuario en la UI

### v2.1.62 (2026-02-27)

- **Corregido**: Regresión en caché de sugerencias de prompts que reducía las tasas de aciertos de caché

### v2.1.61 (2026-02-27)

- **Corregido**: Escrituras concurrentes corrompiendo archivo de configuración en Windows

### v2.1.59 (2026-02-26)

- **Nuevo**: Auto-memory — Claude guarda automáticamente contexto útil en memoria; administra con `/memory`
- **Nuevo**: Comando `/copy` — selector interactivo cuando hay bloques de código presentes, selecciona bloques individuales o respuesta completa
- **Mejorado**: Sugerencias de "permitir siempre" más inteligentes para comandos bash compuestos (prefijos por subcomando en lugar de tratar todo el comando como uno solo)
- **Mejorado**: Uso de memoria en sesiones multi-agente (libera estado de tareas de subagentes completados)
- **Mejorado**: Ordenamiento de listas cortas de tareas
- **Corregido**: Condición de carrera en refresco de token OAuth de MCP al ejecutar múltiples instancias de Claude Code simultáneamente
- **Corregido**: Comandos shell que no mostraban mensaje de error claro cuando el directorio de trabajo había sido eliminado
- **Corregido**: Corrupción de archivo de configuración que podía borrar la autenticación cuando múltiples instancias de Claude Code se ejecutaban simultáneamente

### v2.1.58 (2026-02-26)

- **Expandido**: Remote Control disponible para más usuarios

### v2.1.56 (2026-02-25)

- **Corregido**: VSCode: Otra causa de crashes "command 'claude-vscode.editor.openLast' not found"

### v2.1.55 (2026-02-25)

- **Corregido**: BashTool fallando en Windows con error EINVAL

### v2.1.53 (2026-02-25)

- **Corregido**: Parpadeo de UI donde la entrada del usuario desaparecía brevemente después de enviar antes de renderizar
- **Corregido**: La terminación masiva de agentes (ctrl+f) ahora envía una sola notificación agregada en lugar de una por agente, y limpia correctamente la cola de comandos
- **Corregido**: El cierre elegante a veces dejaba sesiones obsoletas al usar Remote Control (teardown paralelizado)
- **Corregido**: La bandera `--worktree` a veces era ignorada en el primer lanzamiento
- **Corregido**: Panic ("switch on corrupted value") en Windows
- **Corregido**: Crash al generar muchos procesos en Windows
- **Corregido**: Crash en intérprete WebAssembly en Linux x64 y Windows x64
- **Corregido**: Crash que a veces ocurría después de 2 minutos en Windows ARM64

### v2.1.52 (2026-02-24)

- **Corregido**: Crash de extensión VSCode en Windows ("command 'claude-vscode.editor.openLast' not found")

### v2.1.51 (2026-02-24)

- **Nuevo**: Subcomando `claude remote-control` para builds externos — habilita servicio de entorno local para todos los usuarios
- **Nuevo**: Registros npm personalizados y fijación de versión específica al instalar plugins desde fuentes npm
- **Nuevo**: SDK: Variables de entorno `CLAUDE_CODE_ACCOUNT_UUID`, `CLAUDE_CODE_USER_EMAIL`, `CLAUDE_CODE_ORGANIZATION_UUID` para proveer información de cuenta de forma síncrona (elimina condiciones de carrera en telemetría temprana)
- **Cambiado**: BashTool ahora omite shell de login (bandera `-l`) por defecto cuando el snapshot del shell está disponible — mejora de rendimiento (anteriormente requería `CLAUDE_BASH_NO_LOGIN=true`)
- **Cambiado**: Resultados de herramientas mayores a 50K caracteres ahora se persisten en disco (anteriormente umbral de 100K)
- **Mejorado**: El selector de `/model` ahora muestra etiquetas legibles (ej., "Sonnet 4.5") en lugar de IDs crudos de modelo para versiones fijadas, con indicación de actualización cuando hay versión más nueva disponible
- **Corregido**: Problema de seguridad donde los comandos de hook `statusLine` y `fileSuggestion` podían ejecutarse sin aceptación de confianza del workspace en modo interactivo
- **Corregido**: Mensajes `control_response` duplicados por reconexiones WebSocket causando errores 400 de la API
- **Corregido**: Autocompletado de slash commands fallando cuando la descripción SKILL.md de un plugin es un array YAML u otro tipo no-string

### v2.1.50 (2026-02-21)

- **Nuevo**: Eventos de hook `WorktreeCreate` y `WorktreeRemove` — configuración/limpieza personalizada de VCS cuando el aislamiento por worktree de agentes crea o elimina worktrees
- **Nuevo**: `isolation: worktree` en definiciones de agentes para aislamiento declarativo por worktree (ya no requiere configuración en cada llamada)
- **Nuevo**: Comando CLI `claude agents` para listar todos los agentes configurados
- **Nuevo**: Configuración `startupTimeout` para servidores LSP
- **Nuevo**: Variable de entorno `CLAUDE_CODE_DISABLE_1M_CONTEXT` para deshabilitar soporte de ventana de contexto de 1M
- **Nuevo**: Credenciales OAuth preconfiguradas para servidores MCP que no soportan Dynamic Client Registration (Slack); usa `--client-id` y `--client-secret` con `claude mcp add`
- **Nuevo**: Soporte del comando `/extra-usage` en VSCode
- **Cambiado**: Opus 4.6 (modo fast) ahora incluye ventana de contexto completa de 1M
- **Cambiado**: El modo `CLAUDE_CODE_SIMPLE` ahora también deshabilita herramientas MCP, adjuntos, hooks y carga de CLAUDE.md para experiencia completamente minimalista
- **Corregido**: Bug donde sesiones reanudadas podían ser invisibles cuando el directorio de trabajo involucraba symlinks
- **Corregido**: Configuración `disableAllHooks` para respetar jerarquía de configuración administrada (configuraciones no administradas ya no pueden deshabilitar hooks administrados)
- **Corregido**: Linux: módulos nativos que no cargaban en sistemas con glibc anterior a 2.30 (RHEL 8)
- **Corregido**: Fuga de memoria en equipos de agentes donde tareas completadas de teammates nunca se recolectaban
- **Corregido**: Fuga de memoria donde objetos de estado de tareas completadas nunca se removían del AppState
- **Corregido**: Fuga de memoria donde datos de diagnóstico LSP nunca se limpiaban después de la entrega
- **Corregido**: Crecimiento ilimitado de memoria en sesiones largas (snapshots de historial de archivos limitados; corrección de buffer circular; buffers de stream liberados después de uso)
- **Corregido**: Herramientas MCP no descubiertas cuando tool search está habilitado y el prompt se pasa como argumento de lanzamiento
- **Corregido**: Regresión en caché de sugerencias de prompts que reducía tasas de aciertos de caché
- **Mejorado**: Rendimiento de inicio para modo headless (`-p`) al diferir importaciones de Yoga WASM y componentes UI
- **Mejorado**: Uso de memoria durante sesiones largas al limpiar cachés internos después de compactación y limpiar resultados grandes de herramientas después del procesamiento

### v2.1.49 (2026-02-20)

- **Nuevo**: Bandera CLI `--worktree` / `-w` para iniciar Claude en un git worktree aislado
- **Nuevo**: Subagentes soportan `isolation: "worktree"` para trabajar en un git worktree temporal
- **Nuevo**: Campo `background: true` en definiciones de agentes para siempre ejecutar como tarea en segundo plano
- **Nuevo**: Evento de hook `ConfigChange` — se dispara cuando archivos de configuración cambian durante una sesión (auditoría de seguridad empresarial + bloqueo)
- **Nuevo**: Los plugins pueden incluir `settings.json` para configuración predeterminada
- **Nuevo**: Bandera `--from-pr` para reanudar sesiones vinculadas a un PR específico de GitHub (+ sesiones auto-vinculadas cuando se crean vía `gh pr create`)
- **Nuevo**: Los hooks `PreToolUse` pueden retornar `additionalContext` al modelo
- **Nuevo**: Configuración `plansDirectory` para personalizar dónde se almacenan los archivos de planes
- **Nuevo**: Sintaxis `auto:N` para configurar el umbral de auto-habilitación de tool search en MCP
- **Nuevo**: Evento de hook `Setup` disparado vía banderas CLI `--init`, `--init-only`, o `--maintenance`
- **Cambiado**: Contexto de 1M de Sonnet 4.5 eliminado del plan Max — Sonnet 4.6 ahora tiene contexto de 1M (cambiar en `/model`)
- **Cambiado**: El modo simple ahora incluye herramienta de edición de archivos (no solo Bash)
- **Corregido**: Errores de archivo no encontrado ahora sugieren rutas corregidas cuando el modelo omite la carpeta del repo
- **Corregido**: Ctrl+C y ESC ignorados silenciosamente cuando agentes en segundo plano ejecutándose + hilo principal inactivo (doble presión en 3s ahora termina todos los agentes)
- **Corregido**: Auto-detección de scope correcta al `enable`/`disable` plugins (ya no usa scope de usuario por defecto)
- **Corregido**: Límite de bloqueo de ventana de contexto calculado demasiado agresivamente (~65% en lugar de ~98%)
- **Corregido**: Problemas de memoria causando crashes con subagentes paralelos
- **Corregido**: Fuga de memoria en sesiones largas donde recursos de stream no se limpiaban
- **Corregido**: Símbolo `@` activando incorrectamente autocompletado de archivos en modo bash
- **Corregido**: Resultados de agentes en segundo plano retornando datos crudos de transcripción en lugar de respuesta final
- **Corregido**: Autocompletado de slash commands seleccionando comando incorrecto (ej. `/context` vs `/compact`)
- **Mejorado**: Velocidad de sugerencia de archivos con `@` (~3x más rápido en repos git)
- **Mejorado**: Conexión MCP: soporte de notificación `list_changed` para actualizaciones dinámicas de herramientas sin reconexión
- **Mejorado**: Visualización de progreso de invocación de skills; las sugerencias de skills priorizan las usadas recientemente/frecuentemente
- **Mejorado**: Salida incremental para agentes async; el conteo de tokens incluye tokens de agentes en segundo plano

### v2.1.47 (2026-02-19)

- **Mejorado**: La vista previa de planes en VS Code se actualiza automáticamente mientras Claude itera; comentarios habilitados solo cuando el plan está listo para revisión; la vista previa permanece abierta cuando se rechaza para revisión
- **Nuevo**: `ctrl+f` termina todos los agentes en segundo plano simultáneamente (reemplaza doble-ESC); ESC ahora cancela solo el hilo principal, los agentes en segundo plano continúan
- **Nuevo**: Campo `last_assistant_message` agregado a las entradas de hooks Stop y SubagentStop (acceso a respuesta final sin parsear archivos de transcripción)
- **Nuevo**: Acción de keybinding `chat:newline`; `added_dirs` en la sección workspace del JSON de statusline
- **Corregido**: Compactación fallando cuando la conversación contiene muchos documentos PDF (elimina bloques de documento junto con imágenes)
- **Corregido**: Herramienta Edit corrompiendo comillas Unicode (`"` `"` `'` `'`) al reemplazar con comillas rectas
- **Corregido**: Escritura/edición paralela de archivos — un fallo en un solo archivo ya no aborta las operaciones hermanas
- **Corregido**: Hyperlinks OSC 8 solo clickeables en la primera línea cuando el texto del enlace se envuelve en múltiples líneas del terminal
- **Corregido**: El clasificador de permisos Bash ahora valida descripciones de coincidencia contra las reglas de entrada reales (previene permisos alucinados)
- **Corregido**: Backups de configuración con marca de tiempo y rotados (se mantienen los 5 más recientes) en lugar de sobrescribir
- **Corregido**: Nombre de sesión perdido después de compactación de contexto; modo plan perdido después de compactación
- **Corregido**: Hooks (PreToolUse, PostToolUse) fallando silenciosamente en Windows (ahora usa Git Bash)
- **Corregido**: Agentes/skills personalizados no descubiertos en git worktrees (ahora se incluye `.claude/` del repo principal)
- **Corregido**: 70+ correcciones adicionales de renderizado, sesión, permisos y plataforma

### v2.1.46 (2026-02-19)

- **Corregido**: Procesos huérfanos de Claude Code después de desconexión del terminal en macOS
- **Nuevo**: Soporte para usar conectores MCP de claude.ai en Claude Code

### v2.1.45 (2026-02-17)

- **Nuevo**: Soporte del modelo Claude Sonnet 4.6
- **Nuevo**: Configuración `spinnerTipsOverride` — personaliza los tips del spinner vía array `tips`, desactiva tips integrados con `excludeDefault: true`
- **Nuevo**: Tipos SDK `SDKRateLimitInfo` y `SDKRateLimitEvent` para seguimiento de estado de rate limit (utilización, tiempos de reset, exceso)
- **Corregido**: Teammates de Agent Teams fallando en Bedrock, Vertex y Foundry (variables de entorno ahora propagadas a procesos generados por tmux)
- **Corregido**: Errores de sandbox "operation not permitted" en escrituras de archivos temporales en macOS
- **Corregido**: Herramienta Task (agentes en segundo plano) fallando con `ReferenceError` al completar
- **Mejorado**: Uso de memoria para salidas grandes de comandos shell (RSS ya no crece sin límite)
- **Mejorado**: Rendimiento de inicio (eliminada carga ansiosa de historial de sesiones)
- **Mejorado**: Comandos, agentes y hooks proporcionados por plugins disponibles inmediatamente después de instalar (sin necesidad de reinicio)

### v2.1.44 (2026-02-17)

- Corregido: Errores de refresco de autenticación

### v2.1.43 (2026-02-17)

- Corregido: Refresco de autenticación AWS colgándose indefinidamente (agregado timeout de 3 minutos)
- Corregido: Header beta de structured-outputs enviándose incondicionalmente en Vertex/Bedrock
- Corregido: Advertencias innecesarias para archivos markdown que no son agentes en el directorio `.claude/agents/`

### v2.1.42 (2026-02-14)

- **Mejorado**: Rendimiento de inicio vía construcción diferida de esquemas Zod (más rápido en proyectos grandes)
- **Mejorado**: Tasa de aciertos de caché de prompts al mover la fecha fuera del system prompt (evita invalidación diaria de caché)
- **Nuevo**: Indicación de esfuerzo de Opus 4.6 para usuarios elegibles (onboarding único)
- Corregido: `/resume` mostrando mensajes de interrupción como títulos de sesión
- Corregido: Errores de límite de dimensión de imagen ahora sugieren usar `/compact` en lugar de un fallo opaco

### v2.1.41 (2026-02-13)

- **Nuevo**: Protección contra lanzar Claude Code dentro de otra sesión de Claude Code
- **Nuevo**: Subcomandos CLI `claude auth login`, `claude auth status`, `claude auth logout`
- **Nuevo**: Soporte de binario nativo Windows ARM64 (win32-arm64)
- Agregado atributo `speed` a eventos OTel y spans de traza para visibilidad del modo fast
- **Mejorado**: `/rename` auto-genera nombre de sesión desde el contexto de la conversación cuando se llama sin argumentos
- Mejorado: Layout de terminal estrecho para el footer del prompt
- Corregido: Agent Teams usando identificador de modelo incorrecto para clientes Bedrock, Vertex y Foundry
- Corregido: Crash cuando herramientas MCP retornan contenido de imagen durante streaming
- Corregido: Vistas previas de sesión en `/resume` mostrando tags XML crudos en lugar de nombres de comando legibles
- Corregido: Anuncio de lanzamiento de Opus 4.6 mostrándose para usuarios de Bedrock/Vertex/Foundry
- Corregido: Errores de bloqueo de hooks (exit code 2) que no mostraban stderr al usuario
- Corregido: Header beta de structured-outputs enviado incondicionalmente en Vertex/Bedrock
- Corregido: Resolución de archivos para @-mentions con fragmentos de ancla (ej., `@README.md#installation`)
- Corregido: FileReadTool bloqueándose en FIFOs, `/dev/stdin` y archivos grandes
- Corregido: Notificaciones de tareas en segundo plano no entregadas en modo streaming del Agent SDK
- Corregido: Notificaciones de error de auto-compact mostradas a los usuarios
- Corregido: Reglas de permisos obsoletas que no se limpiaban cuando la configuración cambiaba en disco
- Corregido: Tiempo de espera de permisos incluido en la visualización de tiempo transcurrido del subagente
- Corregido: Ticks proactivos disparándose mientras se estaba en modo plan
- Mejorado: Mensajes de error de modelo para Bedrock/Vertex/Foundry con sugerencias de fallback

### v2.1.39 (2026-02-10)

- Mejorado: Rendimiento de renderizado del terminal
- Corregido: Errores fatales que se tragaban en lugar de mostrarse
- Corregido: Proceso colgándose después del cierre de sesión
- Corregido: Pérdida de caracteres en el límite de pantalla del terminal
- Corregido: Líneas en blanco en la vista de transcripción detallada

### v2.1.38 (2026-02-10)

- Corregido: Regresión de scroll-to-top del terminal VS Code introducida en 2.1.37
- Corregido: Tecla Tab encolando slash commands en lugar de autocompletar
- Corregido: Coincidencia de permisos Bash para comandos que usan wrappers de variables de entorno
- Corregido: Texto entre usos de herramientas desapareciendo cuando no se usa streaming
- **Seguridad**: Mejorado parseo de delimitadores heredoc para prevenir smuggling de comandos
- **Seguridad**: Bloqueadas escrituras al directorio `.claude/skills` en modo sandbox

### v2.1.37 (2026-02-08)

- Corregido: `/fast` no disponible inmediatamente después de habilitar `/extra-usage`

### v2.1.36 (2026-02-08) ⭐

- ⭐ **Modo fast ahora disponible para Opus 4.6** — Mismo modelo, salida más rápida. Alterna con `/fast`. [Más información](https://code.claude.com/docs/en/fast-mode)

### v2.1.34 (2026-02-07)

- Corregido: Crash cuando la configuración de agent teams cambiaba entre renderizados
- **Corrección de seguridad**: Comandos excluidos del sandbox (vía `sandbox.excludedCommands` o `dangerouslyDisableSandbox`) podían evadir la regla de permiso Bash ask cuando `autoAllowBashIfSandboxed` estaba habilitado

### v2.1.33 (2026-02-06)

**Destacados**:
- **Correcciones de agent teams** — Mejorado manejo de sesiones tmux y advertencias de disponibilidad
- **Nuevos eventos de hooks** — `TeammateIdle` y `TaskCompleted` para flujos multi-agente
- **Mejoras en frontmatter de agentes**:
  - Campo `memory` para selección de memoria de scope user/project/local
  - Sintaxis `Task(agent_type)` para restringir generación de sub-agentes en definiciones de agentes
- **Identificación de plugins** — Nombre del plugin ahora mostrado en descripciones de skills y menú `/skills`
- **Mejoras en VSCode** — Soporte de sesiones remotas, rama/conteo de mensajes en selector de sesiones
- Corregido: Interrupción de thinking, aborto de streaming, configuración de proxy, markup XML en `/resume`
- Mejorado: Errores de conexión API muestran causa específica en lugar de mensaje genérico
- Mejorado: Errores de configuración administrada inválida ahora se muestran correctamente
- Múltiples correcciones de estabilidad en flujos de agentes e interacciones de herramientas

### v2.1.32 (2026-02-05) ⭐ MAYOR

**Destacados**:
- ⭐ **¡Claude Opus 4.6 ya está disponible!**
- ⭐ **Vista previa de investigación de agent teams** — Colaboración multi-agente para tareas complejas (intensivo en tokens, requiere `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`)
- ⭐ **Grabación y recuperación automática de memoria** — Claude ahora graba y recupera memorias automáticamente mientras trabaja
- **"Resumir desde aquí"** — El selector de mensajes ahora permite resumen parcial de conversación
- Skills de `.claude/skills/` en directorios `--add-dir` se cargan automáticamente
- Corregido: Completado de archivos con `@` mostrando rutas relativas incorrectas desde subdirectorios
- Corregido: Herramienta Bash ya no lanza errores "Bad substitution" con template literals de JavaScript (ej., `${index + 1}`)
- Mejorado: El presupuesto de caracteres de skills ahora escala con la ventana de contexto (2% del contexto)
- Mejorado: `--resume` reutiliza el valor de `--agent` de la conversación anterior por defecto
- Corregido: Problemas de renderizado con vocales de espaciado Thai/Lao
- [VSCode] Corregido: Slash commands ejecutándose incorrectamente al presionar Enter con texto precedente
- [VSCode] Agregado: Spinner al cargar la lista de conversaciones pasadas

### v2.1.31 (2026-02-03)

- **Indicación de reanudación de sesión** — El mensaje de salida ahora muestra cómo continuar tu conversación después
- **Soporte de espacio de ancho completo (zenkaku)** — Agregado soporte de selección por checkbox para IME japonés
- Corregido: Errores de PDF demasiado grande bloqueando sesiones permanentemente (ahora recuperable sin iniciar nueva conversación)
- Corregido: Comandos Bash reportando incorrectamente "Read-only file system" cuando sandbox estaba habilitado
- Corregido: Crash en modo plan cuando la configuración del proyecto carecía de campos predeterminados
- Corregido: `temperatureOverride` siendo ignorado silenciosamente en la ruta de API streaming
- Corregido: Compatibilidad de shutdown/exit de LSP con servidores de lenguaje estrictos
- Mejorado: Los system prompts ahora guían al modelo hacia herramientas Read/Edit/Glob/Grep en lugar de equivalentes bash
- Mejorado: Mensajes de error de PDF y tamaño de request muestran límites reales (100 páginas, 20MB)
- Reducido: Jitter de layout cuando el spinner aparece/desaparece durante streaming

### v2.1.30 (2026-02-02)

- **⭐ Soporte de rango de páginas PDF** — Parámetro `pages` en herramienta Read para PDFs (ej., `pages: "1-5"`) con referencias ligeras para PDFs grandes (>10 páginas)
- **⭐ OAuth preconfigurado para servidores MCP** — Credenciales de cliente integradas para servidores sin Dynamic Client Registration (soporte Slack vía `--client-id` y `--client-secret`)
- **⭐ Nuevo comando `/debug`** — Claude puede ayudar a diagnosticar problemas de la sesión actual
- **Banderas git adicionales** — Soporte para banderas de solo lectura de `git log` y `git show` (`--topo-order`, `--cherry-pick`, `--format`, `--raw`)
- **Métricas de herramienta Task** — Los resultados ahora incluyen conteo de tokens, usos de herramientas y duración
- **Modo de movimiento reducido** — Nueva opción de configuración para accesibilidad
- Corregido: Bloques de texto fantasma "(no content)" en historial de API (reduce desperdicio de tokens)
- Corregido: Caché de prompts que no se invalidaba cuando los esquemas de herramientas cambiaban
- Corregido: Errores 400 después de `/login` con bloques de thinking
- Corregido: Cuelgue al reanudar sesión con ciclos de `parentUuid` corruptos
- Corregido: Rate limit mostrando "/upgrade" incorrecto para usuarios Max 20x
- Corregido: Diálogos de permisos robando foco mientras se escribía
- Corregido: Subagentes incapaces de acceder a herramientas MCP del SDK
- Corregido: Usuarios de Windows con `.bashrc` incapaces de ejecutar bash
- Mejorado: Uso de memoria para `--resume` (reducción del 68% para muchas sesiones)
- Mejorado: TaskStop muestra descripción del comando detenido en lugar de mensaje genérico
- Cambiado: `/model` se ejecuta inmediatamente en lugar de encolarse
- [VSCode] Agregado: Entrada multilínea en campos de texto "Otro" (Shift+Enter para nuevas líneas)
- [VSCode] Corregido: Sesiones duplicadas en la lista de sesiones

### v2.1.29 (2026-01-31)

- **Rendimiento**: Corregidos problemas de rendimiento de inicio al reanudar sesiones con contexto de hooks guardado
- Velocidad de recuperación de sesión significativamente mejorada para sesiones de larga duración

### v2.1.27 (2026-01-29)

- **Nuevo**: Bandera `--from-pr` para reanudar sesiones vinculadas a un número o URL de PR específico de GitHub
- **Nuevo**: Sesiones automáticamente vinculadas a PRs cuando se crean vía `gh pr create`
- Agregados fallos y denegaciones de tool call a logs de depuración
- Corregido: Error de validación de gestión de contexto para usuarios gateway de Bedrock/Vertex
- Corregido: Comando `/context` que no mostraba salida coloreada
- Corregido: Barra de estado duplicando indicador de tarea en segundo plano cuando se mostraba estado de PR
- [Windows] Corregido: Ejecución de comandos bash fallando para usuarios con archivos `.bashrc`
- [Windows] Corregido: Ventanas de consola parpadeando al generar procesos hijo
- [VSCode] Corregido: Expiración de token OAuth causando errores 401 después de sesiones prolongadas

### v2.1.25 (2026-01-30)

- Corregido: Validación de header beta para usuarios gateway de Bedrock y Vertex — Asegura que la variable de entorno `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` funcione correctamente

### v2.1.23 (2026-01-29)

- **Verbos de spinner personalizables** — Nueva configuración `spinnerVerbs` permite personalización de palabras de acción del spinner
- Correcciones de conectividad mTLS y proxy corporativo — Mejorado soporte para usuarios detrás de proxies corporativos con certificados de cliente
- Aislamiento de directorio temporal por usuario — Previene conflictos de permisos en sistemas compartidos
- Mejorado rendimiento de renderizado del terminal — Layout de datos de pantalla optimizado para actualizaciones más rápidas
- Corregido: Condición de carrera de caché de prompts causando errores 400
- Corregido: Hooks async que no se cancelaban cuando streaming headless terminaba
- Corregido: Completado por Tab que no actualizaba el campo de entrada
- Corregido: Timeouts de búsqueda Ripgrep retornando resultados vacíos en lugar de errores
- Cambiado: Comandos Bash muestran duración de timeout junto con tiempo transcurrido
- Cambiado: PRs mergeados muestran indicador de estado púrpura en el footer del prompt
- [IDE] Corregido: Opciones de modelo mostrando strings de región incorrectos para usuarios Bedrock en modo headless

### v2.1.22 (2026-01-28)

- Mejorado rendimiento de UI de tareas con virtualización — Lista de tareas ahora usa scroll virtual para mejor responsividad con muchas tareas
- Correcciones de selección y eliminación Vim — Corregidas selecciones en modo visual y comportamiento del comando `dw`
- Mejoras LSP: Soporte Kotlin, manejo de rangos UTF-16, mejor recuperación de errores
- Las tareas ahora usan IDs `task-N` consistentemente en lugar de UUIDs internos
- Corregido: Atajo de teclado `#` que no funcionaba en campos de creación de tareas
- Corregido: Renderizado compacto de uso de herramientas en historial de chat
- Corregido: Escapado de URL de sesión en mensajes de git commit
- Corregido: Mejoras en manejo de salida de comandos

### v2.1.21 (2026-01-28)

- **Skills/commands pueden especificar versión requerida/recomendada de Claude Code** — Usa `minClaudeCodeVersion` y `recommendedClaudeCodeVersion` en frontmatter
- **Nuevos campos de TaskCreate**: `category` (testing, implementation, documentation, etc.), `checklist` (subtareas como lista markdown), `parentId` (jerarquía de tareas)
- **Verificación automática de actualización de Claude Code** al inicio de sesión (respeta configuración de auto-actualización)
- Las tareas aparecen en la salida de `/context` con atajo 'Disable tasks' para alternar rápidamente
- Mejorada UI de tareas: Botón de eliminar agregado, mejor mensajería de estado vacío
- Corregido: Eliminación de tarea ahora remueve correctamente todos los datos relacionados
- Corregido: Variables de entorno del shell expandidas correctamente en comandos de hooks
- Corregido: URLs pegadas con paréntesis formateadas correctamente en markdown
- Corregido: Captura de salida Bash para comandos con salida grande

### v2.1.20 (2026-01-27)

- **Nuevo**: Herramienta TaskUpdate puede eliminar tareas vía `status="deleted"`
- **Nuevo**: Indicador de estado de revisión de PR en footer del prompt — Muestra estado del PR (aprobado, cambios solicitados, pendiente, borrador) como punto coloreado con enlace clickeable
- Navegación de historial con teclas de flecha en modo normal de vim cuando el cursor no puede moverse más
- Atajo de editor externo (Ctrl+G) agregado al menú de ayuda
- Soporte para cargar CLAUDE.md desde directorios `--add-dir` (requiere `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`)
- Corregido: Problemas de compactación de sesión causando carga completa de historial en lugar de resumen compacto
- Corregido: Agentes ignorando mensajes de usuario mientras trabajaban activamente
- Corregido: Artefactos de renderizado de caracteres anchos (emoji, CJK)
- Mejorado: Lista de tareas se ajusta dinámicamente a la altura del terminal
- Cambiado: Agentes en segundo plano solicitan permisos de herramientas antes de lanzarse
- Cambiado: Backups de configuración con marca de tiempo y rotados (mantiene los 5 más recientes)

### v2.1.19 (2026-01-25)

- **Nuevo**: Variable de entorno `CLAUDE_CODE_ENABLE_TASKS` — Establece en `false` para revertir temporalmente al sistema de tareas anterior
- **Nuevo**: Abreviación de argumentos en comandos personalizados — Usa `$0`, `$1`, etc. en lugar de sintaxis verbose
- [VSCode] Funcionalidad de bifurcación y rebobinado de sesión habilitada para todos los usuarios
- Corregido: Crashes en procesadores sin soporte de instrucciones AVX
- Corregido: Procesos Claude Code colgados cuando se cierra el terminal (fallback a SIGKILL)
- Corregido: `/rename` y `/tag` que no actualizaban la sesión correcta al reanudar desde directorio diferente (git worktrees)
- Corregido: Reanudación de sesiones por título personalizado desde directorio diferente
- Corregido: Texto pegado perdido al usar stash de prompt (Ctrl+S) y restaurar
- Corregido: Lista de agentes mostrando "Sonnet (default)" en lugar de "Inherit (default)" para agentes sin modelo explícito
- Corregido: Comandos de hooks en segundo plano bloqueando sesión en lugar de retornar temprano
- Corregido: Vista previa de escritura de archivo omitiendo líneas vacías
- Cambiado: Skills sin permisos/hooks adicionales permitidas sin aprobación
- [SDK] Agregada reproducción de mensajes de adjunto queued_command cuando `replayUserMessages` está habilitado

**⚠️ Incompatible**:
- Sintaxis de argumentos indexados cambiada: `$ARGUMENTS.0` → `$ARGUMENTS[0]` (sintaxis de corchetes)

### v2.1.18 (2026-01-24) ⭐

- ⭐ **Atajos de teclado personalizables** — Configura keybindings por contexto, crea secuencias de acordes, personaliza tu flujo de trabajo
- Ejecuta `/keybindings` para comenzar
- Más información: [code.claude.com/docs/en/keybindings](https://code.claude.com/docs/en/keybindings)

### v2.1.17 (2026-01-23)

- Corregido: Crashes en procesadores sin soporte de instrucciones AVX

### v2.1.16 (2026-01-22) ⭐

- ⭐ **Nuevo sistema de gestión de tareas** con seguimiento de dependencias
- [VSCode] Soporte nativo de gestión de plugins
- [VSCode] Usuarios OAuth pueden explorar y reanudar sesiones remotas desde el diálogo de Sesiones
- Corregido: Crashes de falta de memoria al reanudar sesiones con uso intensivo de subagentes
- Corregido: Advertencia "Context remaining" que no se ocultaba después de `/compact`
- [IDE] Corregida condición de carrera en Windows donde el contenedor de vista del sidebar no aparecía

### v2.1.15 (2026-01-22)

- **⚠️ Aviso de deprecación para instalaciones npm** — Ejecuta `claude install` o ve los [docs](https://docs.anthropic.com/en/docs/claude-code/getting-started)
- Mejorado rendimiento de renderizado de UI con React Compiler
- Corregido: Timeout de servidor stdio MCP que no terminaba el proceso hijo, lo que podía causar congelamiento de UI

### v2.1.14 (2026-01-21)

- **Autocompletado basado en historial en modo bash** — Escribe `!` seguido de un comando parcial y presiona Tab para completar desde el historial de bash
- Funcionalidad de búsqueda en lista de plugins instalados
- Soporte para fijar plugins a SHAs de commits git específicos para control exacto de versiones
- Corregido: Límite de bloqueo de ventana de contexto calculado demasiado agresivamente (~65% en lugar de ~98%)
- Corregido: Problemas de memoria y fugas en sesiones largas con subagentes paralelos
- Corregido: Símbolo `@` activando incorrectamente autocompletado de archivos en modo bash
- Corregido: Autocompletado de slash commands seleccionando comando incorrecto para nombres similares
- Mejorado: Backspace elimina texto pegado como token único

### v2.1.12 (2026-01-18)

- Corrección de bug: Renderizado de mensajes

### v2.1.11 (2026-01-17)

- Corregido: Solicitudes excesivas de conexión MCP para transportes HTTP/SSE

### v2.1.10 (2026-01-17)

- Nuevo evento de hook `Setup` (banderas --init, --init-only, --maintenance)
- Atajo de teclado 'c' para copiar URL de OAuth
- Sugerencias de archivos se muestran como adjuntos removibles
- [VSCode] Conteo de instalaciones de plugins + advertencias de confianza

### v2.1.9 (2026-01-16)

- **Sintaxis `auto:N` para umbral de tool search en MCP** — Configura cuándo se activa Tool Search: `ENABLE_TOOL_SEARCH=auto:5` (5% de contexto), `auto:10` (predeterminado), `auto:20` (conservador). Ver [architecture.md](./architecture.md#mcp-tool-search-lazy-loading) para detalles.
- Configuración `plansDirectory` para ubicaciones personalizadas de archivos de planes
- Atribución de URL de sesión a commits/PRs desde sesiones web
- Los hooks PreToolUse pueden retornar `additionalContext`
- Sustitución de string `${CLAUDE_SESSION_ID}` para skills

### v2.1.7 (2026-01-15)

- Configuración `showTurnDuration` para ocultar mensajes de duración de turno
- **Modo auto de MCP Tool Search habilitado por defecto** — Carga lazy de herramientas MCP cuando las definiciones exceden el 10% del contexto. Basado en la feature [Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use) de la API de Anthropic. Resultado: **reducción del 85% en tokens** de definiciones de herramientas, mejorada precisión de selección de herramientas (Opus 4: 49%→74%, Opus 4.5: 79.5%→88.1%)
- Visualización inline de respuesta final del agente en notificaciones de tareas

**⚠️ Incompatible**:
- URLs de OAuth/API Console cambiadas: `console.anthropic.com` → `platform.claude.com`
- Corrección de seguridad: Reglas de permisos con wildcard podían coincidir con comandos compuestos

### v2.1.6 (2026-01-14)

- Funcionalidad de búsqueda en comando `/config`
- Filtrado por rango de fechas en `/stats` (presiona `r` para ciclar)
- Auto-descubrimiento de skills desde directorios `.claude/skills` anidados
- Sección de actualizaciones en `/doctor` mostrando canal de auto-actualización

**⚠️ Corrección de seguridad**: Evasión de permisos vía continuación de línea de shell

### v2.1.5 (2026-01-13)

- Variable de entorno `CLAUDE_CODE_TMPDIR` para directorio temporal personalizado

### v2.1.4 (2026-01-12)

- Variable de entorno `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`

### v2.1.3 (2026-01-11)

- Fusión de slash commands y skills (modelo mental simplificado)
- Toggle de canal de release (stable/latest) en `/config`
- Advertencias de `/doctor` para reglas de permisos inalcanzables

### v2.1.2 (2026-01-10)

- Soporte de Windows Package Manager (winget)
- Hyperlinks clickeables para rutas de archivos (terminales OSC 8)
- Atajo Shift+Tab en modo plan para auto-aceptar ediciones
- Salidas grandes de bash guardadas en disco en lugar de truncadas

**⚠️ Incompatible**:
- Corrección de seguridad: Inyección de comandos en procesamiento de comandos bash
- Deprecado: Ruta de configuración administrada `C:\ProgramData\ClaudeCode`

### v2.1.0 (2026-01-08) ⭐ MAYOR

**Destacados**:
- ⭐ **Recarga automática en caliente de skills** — Skills modificadas en `~/.claude/skills` o `.claude/skills` disponibles inmediatamente
- ⭐ **Shift+Enter funciona de fábrica** en iTerm2, WezTerm, Ghostty, Kitty
- ⭐ **Nuevas mociones Vim**: `;` `,` `y` `yy` `Y` `p` `P` objetos de texto (`iw` `aw` `i"` etc.) `>>` `<<` `J`
- **Ctrl+B unificado** para enviar a segundo plano todas las tareas en ejecución
- Atajo de comando `/plan` para habilitar modo plan
- Autocompletado de slash commands en cualquier parte de la entrada
- Configuración `language` para idioma de respuesta (ej., `language: "japanese"`)
- Soporte de `context: fork` en skills para contexto de sub-agente bifurcado
- Soporte de hooks en frontmatter de agent/skill/command
- Soporte de notificaciones `list_changed` de MCP
- Comandos `/teleport` y `/remote-env` para sesiones web
- Deshabilitar agentes específicos con sintaxis `Task(AgentName)`
- Bandera `--tools` en modo interactivo
- Listas estilo YAML en `allowed-tools` del frontmatter

**⚠️ Incompatible**:
- URLs de OAuth: `console.anthropic.com` → `platform.claude.com`
- Eliminado prompt de permiso para entrar en modo plan
- [SDK] Dependencia peer mínima de zod: `^4.0.0`

---

## Serie 2.0.x (noviembre 2025 - enero 2026)

### v2.0.76 (2026-01-05)

- Corregido: Advertencia de firma de código macOS con Claude in Chrome

### v2.0.74 (2026-01-04) ⭐

- ⭐ **Herramienta LSP (Language Server Protocol)** para inteligencia de código (go-to-definition, find references, hover)
- `/terminal-setup` para Kitty, Alacritty, Zed, Warp
- Ctrl+T en `/theme` para alternar resaltado de sintaxis
- Skills/agentes agrupados por fuente en `/context`

### v2.0.72 (2026-01-02) ⭐

- ⭐ **Claude in Chrome (Beta)** — Controla el navegador directamente desde Claude Code
- Reducido parpadeo del terminal
- Código QR para descarga de app móvil
- Toggle de thinking cambiado: Tab → Alt+T

### v2.0.70 (2025-12-30)

- Tecla Enter acepta/envía sugerencias de prompt inmediatamente
- Sintaxis wildcard `mcp__server__*` para permisos de herramientas MCP
- Toggle de auto-actualización para marketplaces de plugins
- Mejora de 3x en uso de memoria para conversaciones grandes

**⚠️ Incompatible**: Eliminado atajo `#` para entrada rápida de memoria

### v2.0.67 (2025-12-26) ⭐

- ⭐ **Modo thinking habilitado por defecto para Opus 4.5**
- Configuración de thinking movida a `/config`
- Búsqueda en `/permissions` con atajo `/`

### v2.0.64 (2025-12-22) ⭐

- ⭐ **Auto-compactación instantánea**
- ⭐ **Agentes y comandos bash async** con mensajes de activación
- `/stats` con gráficos de uso, rachas, modelo favorito
- Sesiones nombradas: `/rename`, `/resume <name>`
- Soporte para directorio `.claude/rules/`
- Metadatos de dimensión de imagen para mapeos de coordenadas

### v2.0.60 (2025-12-18) ⭐

- ⭐ **Agentes en segundo plano** — Los agentes se ejecutan mientras tú trabajas
- Bandera CLI `--disable-slash-commands`
- Nombre del modelo en commits Co-Authored-By
- `/mcp enable|disable [server-name]`

### v2.0.51 (2025-12-10) ⭐ MAYOR

- ⭐ **Opus 4.5 lanzado**
- ⭐ **Claude Code for Desktop**
- Límites de uso actualizados para Opus 4.5
- Plan Mode construye planes más precisos

### v2.0.45 (2025-12-05) ⭐

- ⭐ **Soporte de Microsoft Foundry**
- Hook `PermissionRequest` para auto-aprobación/denegación
- Prefijo `&` para tareas en segundo plano hacia web

### v2.0.28 (2025-11-18) ⭐

- ⭐ **Plan mode: introducido subagente Plan**
- Subagentes: capacidad de reanudación
- Subagentes: selección dinámica de modelo
- Bandera `--max-budget-usd` (SDK)
- Soporte de rama/tag para plugins basados en Git (`#branch`)

### v2.0.24 (2025-11-10)

- Claude Code Web: Teletransporte Web → CLI
- Modo sandbox para BashTool (Linux y Mac)
- Bedrock: Visualización de salida `awsAuthRefresh`

---

## Resumen de cambios incompatibles

### URLs

| Versión | Cambio |
|---------|--------|
| v2.1.0, v2.1.7 | OAuth/API Console: `console.anthropic.com` → `platform.claude.com` |

### Windows

| Versión | Cambio |
|---------|--------|
| v2.0.58 | Configuración administrada prefiere `C:\Program Files\ClaudeCode` |
| v2.1.2 | Deprecada ruta `C:\ProgramData\ClaudeCode` |

### SDK

| Versión | Cambio |
|---------|--------|
| v2.0.25 | Eliminado entrypoint legacy del SDK → `@anthropic-ai/claude-agent-sdk` |
| v2.1.0 | Dependencia peer mínima de zod: `^4.0.0` |

### Ecosistema API

| Fecha | Feature |
|-------|---------|
| 2026-01-29 | **Structured Outputs GA**: `output_config.format` reemplaza `output_format`. [Docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) |

### Atajos

| Versión | Cambio |
|---------|--------|
| v2.0.70 | Eliminado atajo `#` para entrada rápida de memoria |

### Correcciones de seguridad

| Versión | Problema |
|---------|----------|
| v2.1.2 | Inyección de comandos en procesamiento de comandos bash |
| v2.1.6 | Evasión de permisos por continuación de línea de shell |
| v2.1.7 | Reglas de permisos wildcard con comandos compuestos |
| v2.1.38 | Prevención de smuggling de comandos por delimitadores heredoc |

### Sintaxis

| Versión | Cambio |
|---------|--------|
| v2.1.19 | Sintaxis de argumentos indexados cambiada: `$ARGUMENTS.0` → `$ARGUMENTS[0]` (sintaxis de corchetes) |

---

## Hitos destacados

| Versión | Features clave |
|---------|----------------|
| **v2.1.69** | Hook InstructionsLoaded, 4 correcciones de seguridad, 15+ correcciones de memoria, Voice STT 20 idiomas |
| **v2.1.68** | ultrathink reintroducido, esfuerzo medio por defecto en Opus 4.6, Opus 4/4.1 eliminados |
| **v2.1.63** | HTTP hooks, compartir configuración de worktree, comandos empaquetados /simplify + /batch |
| **v2.1.32** | Opus 4.6, vista previa de Agent teams, Memoria automática |
| **v2.1.18** | Atajos de teclado personalizables con /keybindings |
| **v2.1.16** | Nuevo sistema de gestión de tareas con seguimiento de dependencias |
| **v2.1.0** | Recarga en caliente de skills, Shift+Enter de fábrica, mociones Vim, comando /plan |
| **v2.0.74** | Herramienta LSP para inteligencia de código |
| **v2.0.72** | Claude in Chrome (control de navegador) |
| **v2.0.67** | Modo thinking por defecto para Opus 4.5 |
| **v2.0.64** | Auto-compact instantáneo, agentes async, sesiones nombradas |
| **v2.0.60** | Agentes en segundo plano |
| **v2.0.51** | Opus 4.5, Claude Code for Desktop |
| **v2.0.45** | Microsoft Foundry, hook PermissionRequest |
| **v2.0.28** | Subagente Plan, reanudación/selección de modelo de subagentes |
| **v2.0.24** | Teletransporte web, modo Sandbox |

---

## Actualización de este documento

1. **Monitorea**: [github.com/anthropics/claude-code/releases](https://github.com/anthropics/claude-code/releases)
2. **Actualiza**: `machine-readable/claude-code-releases.yaml` (fuente de verdad)
3. **Regenera**: Actualiza este markdown de forma coherente
4. **Sincroniza landing**: Ejecuta `./scripts/check-landing-sync.sh`

---

*Última actualización: 2026-03-05 | [Volver a la guía principal](./ultimate-guide.md)*
