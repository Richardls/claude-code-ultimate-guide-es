---
title: "Herramientas de terceros para Claude Code"
description: "Herramientas comunitarias para seguimiento de tokens, gestión de sesiones, configuración e interfaces alternativas"
tags: [reference, integration, plugin]
---

# Herramientas de terceros para Claude Code

> Herramientas comunitarias para seguimiento de tokens, gestión de sesiones, configuración e interfaces alternativas.
>
> **Última verificación**: Marzo 2026

## Tabla de contenidos

1. [Acerca de esta página](#acerca-de-esta-página)
2. [Seguimiento de tokens y costos](#seguimiento-de-tokens-y-costos)
3. [Gestión de sesiones](#gestión-de-sesiones)
4. [Gestión de configuración](#gestión-de-configuración)
5. [Interfaces alternativas](#interfaces-alternativas)
6. [Orquestación multi-agente](#orquestación-multi-agente)
7. [Ecosistema de plugins](#ecosistema-de-plugins)
8. [Brechas conocidas](#brechas-conocidas)
9. [Recomendaciones por perfil](#recomendaciones-por-perfil)

---

## Acerca de esta página

Esta página cataloga **herramientas construidas por la comunidad que extienden Claude Code**. Cada herramienta ha sido verificada contra su repositorio público o registro de paquetes. Solo se incluyen herramientas con fuente pública (GitHub, npm, PyPI).

**Lo que esta página NO es**:
- No es una lista de herramientas de AI que complementan Claude Code (ver [Ecosistema AI](./ai-ecosystem.md))
- No son scripts de monitoreo DIY (ver [Observabilidad](./observability.md))
- No son recomendaciones de servidores MCP (ver [Ecosistema de servidores MCP](./mcp-servers-ecosystem.md))

---

## Seguimiento de tokens y costos

### ccusage

La herramienta más madura de seguimiento de costos para Claude Code. Analiza datos de sesión locales para producir reportes de costos por día, mes, sesión o ventana de facturación de 5 horas.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [npm: ccusage](https://www.npmjs.com/package/ccusage) / [ccusage.com](https://ccusage.com) |
| **Instalación** | `bunx ccusage` (más rápido) o `npx ccusage` |
| **Lenguaje** | TypeScript (Node.js 18+) |
| **Versión** | 18.x (mantenido activamente) |

**Características principales**:

- `ccusage daily` / `ccusage monthly` / `ccusage session` - reportes de costos agregados
- `ccusage blocks --live` - monitoreo en tiempo real contra ventanas de facturación de 5 horas
- Flag `--breakdown` para desglose de costos por modelo (Opus/Sonnet/Haiku)
- Filtrado por fecha con `--since` / `--until`
- Salida JSON (`--json`) para acceso programático
- Modo offline con datos de precios en caché
- Integración con servidor MCP (`@ccusage/mcp`)
- Widget de macOS (`ccusage-widget`) y [extensión Raycast](https://www.raycast.com/nyatinte/ccusage)

**Limitaciones**: Depende del análisis de JSONL local; las estimaciones de costos pueden diferir de la facturación oficial de Anthropic. No hay agregación de equipo sin fusión manual de logs.

> **Referencia cruzada**: La guía principal cubre los comandos básicos de ccusage en [ultimate-guide.md Sección 2.4](./ultimate-guide.md) (monitoreo de costos).
> Para seguimiento de costos DIY con hooks, ver [Observabilidad](./observability.md).

---

### ccburn

Una TUI en Python para seguimiento visual de la tasa de consumo de tokens. Muestra gráficos que ilustran la tasa de consumo relativa a las ventanas de facturación de Claude.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [GitHub: JuanjoFuchs/ccburn](https://github.com/JuanjoFuchs/ccburn) / [Blog post](https://juanjofuchs.github.io/ai-development/2026/01/13/introducing-ccburn-visual-token-tracking.html) |
| **Instalación** | `pip install ccburn` |
| **Lenguaje** | Python 3.10+ (Rich + Plotext) |

**Características principales**:

- Gráficos en terminal mostrando consumo de tokens en el tiempo
- Indicadores de tasa de consumo (en camino / advertencias de desaceleración)
- Modo de visualización compacto
- Seguimiento visual del presupuesto contra límites

**Limitaciones**: Ecosistema exclusivo de Python. Comunidad más pequeña que ccusage. Sin integración MCP.

**Cuándo elegir ccburn sobre ccusage**: Si prefieres gráficos visuales de tasa de consumo sobre reportes tabulares, o si tu toolchain está basado en Python.

---

### Straude

Un dashboard social para rastrear y compartir estadísticas de uso de Claude Code (y OpenAI Codex). Sube tu consumo diario de tokens y costos a una tabla de clasificación pública para rastrear tu racha, gasto semanal y ranking global.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [npm: straude](https://www.npmjs.com/package/straude) |
| **Sitio web** | [straude.com](https://straude.com) |
| **Instalación** | `npx straude@latest` |
| **Lenguaje** | TypeScript (Node.js 18+) |
| **Versión** | 0.1.9 (desarrollo activo, creado en feb 2026) |
| **Mantenedor** | Comunidad (oscar.hong2015@gmail.com) |

**Características principales**:

- `straude` — sync inteligente: autenticar + subir uso en un solo comando
- `straude push --dry-run` — previsualizar qué se enviaría sin enviar
- `straude push --days N` — retroalimentar últimos N días (máximo 7)
- `straude status` — racha, gasto semanal, totales de tokens, ranking global
- Rastrea tanto Claude Code (`ccusage`) como OpenAI Codex (`@ccusage/codex`)

**Qué se envía al servidor de Straude**:

Por día: costo en USD, conteos de tokens (entrada/salida/creación de caché/lectura de caché), nombres de modelos usados (ej. `claude-sonnet-4-6`), desglose de costos por modelo. Además: un hash SHA256 de los datos crudos, un UUID aleatorio del dispositivo y el hostname de tu máquina.

Tu código fuente, API keys y contenido de conversaciones **no** se acceden ni se transmiten.

**Notas de seguridad**:

- Token de autenticación almacenado en `~/.straude/config.json` con permisos `0600` (solo propietario)
- El proyecto es muy joven (creado 2026-02-18, iteración rápida) — sin auditoría de seguridad pública
- El hostname de la máquina se envía como `device_name`
- Sin política de privacidad publicada a marzo 2026
- Usa `--dry-run` para verificar qué se enviaría antes de tu primer push

**Cuándo elegir Straude sobre ccusage/ccburn**:

Straude es la única herramienta en esta lista que es **social** — sube tus estadísticas a una plataforma compartida. Si quieres una tabla de clasificación, seguimiento de rachas o comparar tu uso con otros desarrolladores, Straude es único. Si quieres visibilidad de costos solo local, ccusage o ccburn son más adecuados y no implican compartir datos.

> **Recordatorio de seguridad**: Antes de ejecutar cualquier herramienta CLI comunitaria con `npx`, revisa su página de npm y código fuente en busca de señales de alerta. Para Straude, el código fuente compilado es legible y consistente con su propósito declarado. Ver la [evaluación del recurso](../docs/resource-evaluations/straude-evaluation.md) para el análisis completo.

---

### RTK (Rust Token Killer)

Un proxy CLI que filtra las salidas de comandos **antes** de que lleguen al contexto de Claude. 446 estrellas, 38 forks, 700+ upvotes en r/ClaudeAI.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [GitHub: rtk-ai/rtk](https://github.com/rtk-ai/rtk) |
| **Sitio web** | [rtk-ai.app](https://www.rtk-ai.app/) |
| **Instalación** | `brew install rtk-ai/tap/rtk` o `cargo install rtk` |
| **Lenguaje** | Rust (binary independiente) |
| **Versión** | v0.16.0 |

**Características principales**:

- `rtk git log` (92% de reducción), `rtk git status` (76% de reducción), `rtk git diff` (56% de reducción)
- `rtk vitest run`, `rtk prisma`, `rtk pnpm` (70-90% de reducción)
- `rtk python pytest`, `rtk go test` (soporte multi-lenguaje)
- `rtk cargo test/build/clippy` (toolchain de Rust)
- `rtk init` - instalación basada en hooks, `rtk tree` - estructura del proyecto, `rtk learn` - aprendizaje interactivo
- `rtk gain` - análisis de ahorro de tokens (seguimiento SQLite)
- `rtk discover` - encontrar oportunidades de optimización perdidas

**Cuándo elegir RTK vs ccusage/ccburn**:

- RTK **reduce** el consumo de tokens (preprocesamiento)
- ccusage/ccburn **monitorean** el consumo (postprocesamiento)
- Usa ambos juntos para máxima eficiencia

**Limitaciones**: Cadencia de desarrollo rápida (30 releases en 23 días). No adecuado para comandos interactivos o salidas muy pequeñas.

> **Referencia cruzada**: Documentación completa en [ultimate-guide.md Sección 9](./ultimate-guide.md#command-output-optimization-with-rtk)

---

## Gestión de sesiones

### claude-code-viewer

Una interfaz web para explorar y leer el historial de conversaciones de Claude Code (archivos JSONL).

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [GitHub: d-kimuson/claude-code-viewer](https://github.com/d-kimuson/claude-code-viewer) / [npm: @kimuson/claude-code-viewer](https://www.npmjs.com/package/@kimuson/claude-code-viewer) |
| **Instalación** | `npx @kimuson/claude-code-viewer` o `npm install -g @kimuson/claude-code-viewer` |
| **Lenguaje** | TypeScript (Node.js 18+) |
| **Versión** | 0.5.x |

**Características principales**:

- Explorador de proyectos con conteo de sesiones y metadatos
- Visualización completa de conversaciones con resaltado de sintaxis
- Resultados de uso de herramientas inline
- Actualizaciones en tiempo real vía Server-Sent Events (se actualiza automáticamente cuando los archivos cambian)
- Diseño responsivo (escritorio + móvil)

**Limitaciones**: Solo lectura (no puede editar ni reanudar sesiones). Sin datos de costos. Requiere historial existente en `~/.claude/projects/`.

> **Referencia cruzada**: Para búsqueda de sesiones desde el CLI, ver [session-search.sh](../examples/scripts/session-search.sh) en [Observabilidad](./observability.md).

---

### Entire CLI

Plataforma nativa para agentes con captura de sesiones integrada con Git, checkpoints rebobinables y capa de gobernanza.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [GitHub: entireio/cli](https://github.com/entireio/cli) / [entire.io](https://entire.io) |
| **Instalación** | Ver GitHub (plataforma lanzada en feb 2026, acceso anticipado) |
| **Lenguaje** | TypeScript |
| **Fundada** | Febrero 2026 por Thomas Dohmke (ex-CEO de GitHub), $60M de financiamiento |

**Características principales:**

- **Captura de sesiones**: Grabación automática de sesiones de agentes AI (Claude Code, Gemini CLI) con contexto completo
- **Checkpoints rebobinables**: Restaurar a cualquier estado de sesión con prompts + razonamiento + cambios en archivos
- **Capa de gobernanza**: Sistema de permisos, puertas de aprobación humana, trails de auditoría para cumplimiento
- **Handoffs entre agentes**: Preservar contexto al cambiar entre agentes (Claude → Gemini)
- **Integración Git**: Almacena checkpoints en rama separada `entire/checkpoints/v1` (sin contaminar el historial)
- **Soporte multi-agente**: Funciona con múltiples agentes AI simultáneamente con contexto compartido

**Casos de uso:**

| Escenario | Por qué Entire CLI |
|-----------|-------------------|
| **Cumplimiento (SOC2, HIPAA)** | Trail de auditoría completo: prompts → razonamiento → salidas |
| **Workflows multi-agente** | Contexto preservado entre cambios de agente |
| **Debugging de decisiones AI** | Rebobinar al checkpoint, inspeccionar razonamiento |
| **Gobernanza** | Puertas de aprobación antes de cambios en producción |
| **Handoffs de equipo** | Reanudar sesiones con contexto completo |

**vs claude-code-viewer:**

| Característica | claude-code-viewer | Entire CLI |
|---------------|-------------------|-----------|
| **Propósito** | Visualización de historial solo lectura | Gestión de sesiones activa + replay |
| **Replay** | No | Sí (rebobinar a checkpoints) |
| **Contexto** | Solo conversación | Prompts + razonamiento + estados de archivos |
| **Gobernanza** | No | Sí (puertas de aprobación, permisos) |
| **Multi-agente** | No | Sí (handoffs entre agentes) |
| **Overhead** | Ninguno | ~5-10% almacenamiento |

**Cuándo elegir Entire sobre claude-code-viewer:**

- ✅ Necesitas funcionalidad de replay/rebobinado de sesiones
- ✅ Requerimientos de cumplimiento empresarial (trails de auditoría)
- ✅ Workflows multi-agente (Claude + Gemini)
- ✅ Puertas de gobernanza (aprobación antes de desplegar)
- ❌ Solo quieres explorar historial → Usa claude-code-viewer (más ligero)

**Limitaciones:**

- Muy nuevo (lanzado feb 10-12, 2026) - retroalimentación de producción limitada
- Enfocado en empresas (puede ser complejo para desarrolladores solo)
- Overhead de almacenamiento (~5-10% del tamaño del proyecto para datos de sesión)
- Solo macOS/Linux (Windows vía WSL)
- Etapa temprana (v1.x) - espera cambios en la API

**Delta vs configuraciones existentes comunes:**

| Necesidad | Configuración existente típica | Lo que Entire agrega |
|-----------|-------------------------------|---------------------|
| Logging de llamadas a herramientas | JSONL local (rotación de 7 días) | Razonamiento + atribución %, permanente en Git |
| Atribución humano/AI | Nada | % por archivo, anotado por línea, por modelo |
| Handoffs entre agentes | Copia manual de contexto | Checkpoint de contexto auto-pasado al siguiente agente |
| Handoff entre desarrolladores | Commits/PRs de Git | Checkpoints compartidos legibles en `entire/checkpoints/v1` |
| Persistencia de sesión | Solo local, efímera | Nativa en Git, permanente, compartible |
| Gobernanza | Pre-commit hooks personalizados | Puertas de aprobación basadas en políticas + exportación de auditoría configurable |

**Evaluación (se recomienda spike de 2h antes del despliegue en equipo):**

```bash
entire enable  # Instalar en rama descartable

# Después de 2-3 sesiones normales:
du -sh .git/refs/heads/entire/   # Almacenamiento por sesión → alertar si > 10 MB
time git push                     # Overhead de push → alertar si > 5s
ls .git/hooks/                    # Verificar que no hay conflicto con hooks existentes
```

Criterios de parada: checkpoint > 10 MB/sesión, overhead de push > 5s, o conflictos de hooks.

> **Referencia cruzada**: Workflow completo de Entire con ejemplos en [Guía de trazabilidad AI](./ai-traceability.md#51-entire-cli). Para casos de uso de cumplimiento, ver [Seguridad](./security-hardening.md).

---

## Gestión de configuración

### claude-code-config

Una TUI para gestionar la configuración de `~/.claude.json`, enfocada en la gestión de servidores MCP.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [GitHub: joeyism/claude-code-config](https://github.com/joeyism/claude-code-config) |
| **Instalación** | `pip install claude-code-config` |
| **Lenguaje** | Python (Textual TUI) |

**Características principales**:

- Gestión visual de servidores MCP (agregar, editar, eliminar)
- Edición de archivos de configuración con validación
- Navegación TUI para la estructura de `~/.claude.json`

**Limitaciones**: Limitado al alcance de `~/.claude.json`. No gestiona `.claude/settings.json`, hooks ni slash commands.

---

### AIBlueprint

Un CLI que genera configuraciones preconfiguradas de Claude Code con hooks, commands, statusline y automatización de workflows.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [GitHub: Melvynx/aiblueprint](https://github.com/Melvynx/aiblueprint) |
| **Instalación** | `npx aiblueprint-cli` |
| **Lenguaje** | TypeScript |

**Características principales**:

- Hooks de seguridad preconstruidos
- Templates de comandos personalizados
- Configuración de statusline
- Presets de automatización de workflows

**Limitaciones**: Opciones de configuración opinionadas. Algunas funcionalidades requieren un nivel premium. No lee la configuración existente (genera desde cero).

> **Referencia cruzada**: Para configuración manual de Claude Code, ver [ultimate-guide.md Sección 4](./ultimate-guide.md) (CLAUDE.md, settings, hooks, commands).

---

## Interfaces alternativas

### Claude Chic

Una interfaz terminal estilizada para Claude Code construida sobre el claude-agent-sdk de Anthropic. Reemplaza la TUI predeterminada de Claude Code con una experiencia visualmente mejorada.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [Blog: matthewrocklin.com](https://matthewrocklin.com/introducing-claude-chic/) / [PyPI: claudechic](https://pypi.org/project/claudechic/) |
| **Instalación** | `uvx claudechic` |
| **Lenguaje** | Python (Textual + claude-agent-sdk) |
| **Estado** | Alpha |

**Características principales**:

- Mensajes codificados por colores (naranja: usuario, azul: Claude, gris: herramientas)
- Bloques de uso de herramientas colapsables
- Gestión de git worktrees desde la interfaz
- Múltiples agentes en una sola ventana
- Visor `/diff`, keybindings vim (`/vim`), comandos shell (`!ls`)
- Renderizado apropiado de Markdown con streaming

**Limitaciones**: Estado alpha - espera cambios que rompen compatibilidad. Cadena de dependencias de Python. Requiere claude-agent-sdk. Solo macOS/Linux.

---

### Toad

Un frontend de terminal universal para agentes de AI coding. Soporta Claude Code junto con Gemini CLI, OpenHands, Codex y más de 12 agentes vía el Agent Client Protocol (ACP).

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [GitHub: batrachianai/toad](https://github.com/batrachianai/toad) / [willmcgugan.github.io/toad-released](https://willmcgugan.github.io/toad-released/) |
| **Instalación** | `curl -fsSL batrachian.ai/install \| sh` o `uv tool install -U batrachian-toad --python 3.14` |
| **Autor** | Will McGugan (creador de Rich & Textual) |
| **Lenguaje** | Python (Textual) |

**Características principales**:

- Interfaz unificada para más de 12 CLIs de agentes
- Integración completa de shell con autocompletado con tab
- Inyección de contexto de archivos con `@` y búsqueda difusa
- Diffs lado a lado con resaltado de sintaxis
- Navegación de bloques inspirada en Jupyter
- Renderizado carácter por carácter sin parpadeo

**Limitaciones**: Solo macOS/Linux (Windows vía WSL). El soporte de agentes varía según compatibilidad con ACP. Sin persistencia de sesiones integrada aún (en roadmap).

---

### Conductor

Una app de escritorio para macOS para orquestar múltiples instancias de Claude Code (y Codex) en paralelo usando git worktrees, con visualización integrada de diffs, workflow de PRs y automatización de GitHub.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [conductor.build](https://conductor.build) |
| **Docs** | [docs.conductor.build](https://docs.conductor.build) |
| **Instalación** | Descargar desde [conductor.build](https://conductor.build) |
| **Plataforma** | Solo macOS (Windows/Linux planificados) |
| **Autor** | Melty Labs |

**Gestión de workspaces**:

- Un workspace por feature/bugfix, creado con `⌘⇧N` o desde un issue de GitHub o Linear directamente
- Workspaces organizados por estado: backlog → en progreso → en revisión → listo (v0.35.0)
- Agrupar workspaces de múltiples repos en una sola vista (v0.35.2)
- Botón **Next Workspace** (v0.36.4): salta al siguiente workspace esperando tu input, para que nunca escanees manualmente buscando agentes bloqueados
- Archivar workspaces completados preservando el historial completo del chat

**Visor de diffs y edición de código**:

- Visor de diffs integrado en el panel de chat, diffs turno por turno por mensaje del agente (v0.22.0)
- Abrir diff con `⌘D`; navegar archivo por archivo sin salir de Conductor
- **Modo Manual** (v0.37.0): editor de archivos integrado con resaltado de sintaxis y búsqueda `⌘F` — cubre ediciones rápidas sin abrir un IDE separado
- Comentar directamente en diffs y enviar retroalimentación a Claude (v0.10.0)

**Integración con GitHub y CI**:

- Ver logs de GitHub Actions en la pestaña Checks (v0.33.2)
- Checks de CI fallidos reenviados automáticamente a Claude para correcciones (v0.12.0)
- Editar títulos y descripciones de PRs directamente en la pestaña Checks (v0.34.1)
- Sincronizar comentarios de PRs de GitHub a Conductor (v0.25.4)
- Todos bloquean el workspace hasta ser marcados antes del merge (v0.28.4)
- Crear PR con `⌘⇧P`

**Integración con Linear y otros**:

- Adjuntar issues de Linear a mensajes o abrir un workspace de Conductor directamente desde un issue de Linear (v0.15.0, v0.36.5)
- Deeplinks a Linear, Slack, VS Code dentro de respuestas generadas por AI
- Soporte de diagramas Mermaid con pan/zoom y pantalla completa

**Soporte de agentes**:

- Claude Code (predeterminado) + Codex lado a lado (v0.18.0); selector de modelo navegable por teclado
- Autocompletado de slash commands (ej. `/restart` para reiniciar el proceso de Claude Code)

**Patrón de workflow reportado (comunidad)**:

Usuarios que trabajan en 5+ features en paralelo en múltiples repos reportan el siguiente flujo: crear un workspace por feature (issue de GitHub o Linear como contexto), dejar que los agentes trabajen, usar el botón **Next Workspace** para procesar solo los workspaces esperando input, revisar diffs en la app, hacer merge desde la pestaña Checks. Combinación reportada con BMAD: un workspace por épica, un agente Claude para implementación y un segundo para la siguiente historia — descrito como un multiplicador de productividad significativo para desarrollo orientado a specs.

**Limitaciones**: Solo macOS (a marzo 2026). Propietario (no es open source). Se superpone con herramientas de orquestación multi-agente listadas abajo.

---

### Claude Code GUI (Extensión VS Code)

Una extensión de VS Code de terceros (no la extensión oficial de Anthropic) que agrega una capa gráfica sobre Claude Code.

| Atributo | Detalles |
|----------|---------|
| **Fuente** | [VS Code Marketplace: MaheshKok.claude-code-gui](https://marketplace.visualstudio.com/items?itemName=MaheshKok.claude-code-gui) |
| **Instalación** | VS Code Marketplace → buscar "Claude Code GUI" |

**Nota**: Esta **no** es la extensión oficial [Claude Code for VS Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) de Anthropic. La extensión oficial proporciona diffs inline, @-mentions y revisión de planes directamente en el editor.

**Limitaciones**: De terceros, no mantenida por Anthropic. El conjunto de funcionalidades puede superponerse o estar por detrás de la extensión oficial.

---

## Orquestación multi-agente

Esta sección cubre herramientas para ejecutar **múltiples instancias de Claude Code en paralelo**. Para documentación detallada, ver:

- **[Ecosistema AI](./ai-ecosystem.md)** - Gas Town, multiclaude, agent-chat, claude-squad
- **[Guía principal Sección 9](./ultimate-guide.md)** - Workflows multi-instancia, git worktrees, frameworks de orquestación

**Referencia rápida**:

| Herramienta | Tipo | Característica clave |
|-------------|------|---------------------|
| [Gas Town](https://github.com/steveyegge/gastown) | Workspace multi-agente | Gestor de workspaces agent-first de Steve Yegge |
| [multiclaude](https://github.com/dlorenc/multiclaude) | Spawner multi-agente | tmux + git worktrees (383+ estrellas) |
| [agent-chat](https://github.com/justinabrahms/agent-chat) | UI de monitoreo | Monitoreo SSE en tiempo real para Gas Town/multiclaude |
| [Conductor](#conductor) | App de escritorio | Agentes paralelos en macOS (también listado arriba) |

---

## Frameworks de orquestación externa

> **Distinción arquitectónica**: Las herramientas de arriba (Gas Town, multiclaude) ejecutan múltiples instancias de Claude Code lado a lado. Los frameworks de orquestación externa van más allá — reemplazan o aumentan la capa de orquestación interna de Claude Code con su propio runtime, agregando coordinación de enjambres, memoria persistente y pools de agentes especializados por encima. Usa las capacidades nativas de Claude Code (herramienta Task, sub-agentes) primero; recurre a estos frameworks cuando las hayas agotado.

### Ruflo (anteriormente claude-flow)

**GitHub**: [github.com/ruvnet/ruflo](https://github.com/ruvnet/ruflo) — 18.9k estrellas (a marzo 2026)
**npm**: `claude-flow` | **Licencia**: MIT

El framework de orquestación externa más adoptado para Claude Code. Lo transforma en una plataforma multi-agente con enjambres jerárquicos (reina + trabajadores), pools de agentes especializados (60+ agentes: coders, testers, reviewers, arquitectos...) y memoria persistente vía SQLite.

**Características principales**:
- Router Q-Learning que dirige tareas al agente correcto basándose en patrones pasados
- 42+ skills integrados, 17 hooks que se integran nativamente con Claude Code
- Soporte de servidores MCP para extensión de herramientas
- Persistencia de sesiones respaldada por SQLite con memoria compartida entre agentes
- Modo CI/CD no interactivo

**Instalación** (inspeccionar el código fuente antes de ejecutar):
```bash
npx ruflo@latest init --wizard
# NO uses la variante curl|bash — descarga del nombre de repo antiguo (claude-flow) y evita la seguridad del gestor de paquetes
```

> **Nota sobre las afirmaciones**: El proyecto publica métricas de rendimiento (puntuaciones SWE-Bench, multiplicadores de velocidad) sin metodología publicada. Trata como no verificado hasta que se realicen benchmarks independientes.

> **Nota sobre madurez**: Renombrado de claude-flow a principios de 2026. La transición está en curso — verifica el nombre del paquete npm y la continuidad del repo antes de adoptar en producción.

**Cuándo usar**: Cuando la herramienta Task nativa de Claude Code y los sub-agentes sean insuficientes para tu caso de uso — típicamente pipelines complejas de múltiples pasos que requieren estado persistente a través de muchas sesiones, o workflows que necesitan verdadera coordinación paralela de agentes más allá de lo que `--dangerously-skip-permissions` + tmux logra.

---

### Athena Flow

**GitHub**: [github.com/lespaceman/athena-flow](https://github.com/lespaceman/athena-flow) | **Licencia**: MIT (declarada)
**Estado**: En observación — publicado en marzo 2026, aún no auditado

Un enfoque arquitectónico diferente: en lugar de aumentar la capa de agentes de Claude Code, Athena Flow se sitúa en la **capa de hooks**. Intercepta eventos de hooks vía Unix Domain Socket (NDJSON), los enruta a través de un runtime persistente de Node.js y proporciona una TUI para observabilidad en tiempo real y control de workflows.

```
Claude Code → hook-forwarder → Unix Domain Socket → Athena Flow runtime → TUI
```

Primer workflow desplegado: constructor autónomo de tests E2E (salida Playwright lista para CI). Roadmap: regresión visual, testing de APIs, soporte de Codex.

**No recomendado aún** — auditoría de código fuente pendiente, proyecto demasiado nuevo para evaluar estabilidad. Revisar en 4-6 semanas.

---

### Pipelex + MTHDS

**GitHub**: [github.com/Pipelex/pipelex](https://github.com/Pipelex/pipelex) — 623 estrellas (marzo 2026)
**Licencia**: MIT | **Lenguaje**: Python | **Estándar**: [mthds.ai](https://mthds.ai)

> **Distinción arquitectónica**: Pipelex no orquesta agentes de Claude Code — proporciona un **DSL declarativo** (archivos `.mthds`) para definir AI methods reutilizables. Donde Ruflo gestiona enjambres de agentes, Pipelex gestiona pipelines multi-LLM tipados y versionables en git.

Runtime Python para el estándar abierto MTHDS. Un "AI method" es un workflow de múltiples pasos que encadena LLMs, OCR y generación de imágenes — cada paso tipado y validado antes de la ejecución. Los métodos son versionables en git, compartibles vía el hub comunitario [mthds.sh](https://mthds.sh), y pueden ser auto-generados por Claude Code.

**Integración con Claude Code** (Path A recomendado):
```bash
pip install pipelex
npm install -g mthds
```
```
# En Claude Code:
/plugin marketplace add mthds-ai/skills
/plugin install mthds@mthds-ai-skills
/exit  # Relanzar Claude Code

# Generar un método:
/mthds-build Análisis de CVs → scorecard + preguntas de entrevista

# Ejecutar:
/mthds-run
```

**Casos de uso**: workflows repetibles de alto volumen — procesamiento de documentos, scoring de candidatos, clasificación de emails, análisis de contratos. No adecuado para exploración creativa open-ended donde los agentes nativos de Claude Code siguen siendo más apropiados.

**Estado**: En observación — 8 meses de existencia, estándar MTHDS aún no validado a gran escala. Monitorear la tracción hacia Q3 2026.

---

## Ecosistema de plugins

El sistema de plugins de Claude Code soporta extensiones construidas por la comunidad. Para documentación detallada:

- **[Guía principal Sección 8](./ultimate-guide.md)** - Sistema de plugins, commands, instalación
- **[claude-plugins.dev](https://claude-plugins.dev)** - 11,989 plugins, 63,065 skills indexados
- **[claudemarketplaces.com](https://claudemarketplaces.com)** - Auto-escaneo de GitHub para plugins del marketplace
- **[agentskills.io](https://agentskills.io)** - Estándar abierto para skills de agentes (26+ plataformas)

---

## Brechas conocidas

A febrero 2026, el ecosistema de herramientas comunitarias tiene brechas notables:

| Brecha | Descripción |
|--------|-------------|
| **Editor visual de skills** | No hay GUI para crear/editar `.claude/skills/` — hay que editar YAML/Markdown manualmente |
| **Editor visual de hooks** | No hay GUI para gestionar hooks en `settings.json` — requiere edición de JSON |
| **Panel de administración unificado** | No hay un solo dashboard que combine configuración, sesiones, costos y gestión de MCP |
| **Replay de sesiones** | ✅ **CUBIERTO**: Entire CLI (lanzado en feb 2026) proporciona checkpoints rebobinables con replay de contexto completo |
| **Seguimiento de issues nativo para agentes** | No hay herramienta establecida para seguimiento de issues basado en markdown, committeable en git con Claude Code. [fp.dev](https://fp.dev/) es una solución en etapa temprana (local-first, skills `/fp-plan` + `/fp-implement`, visor de diffs) pero carece de señales de adopción y requiere Apple Silicon para la app de escritorio. La Tasks API cubre persistencia de estado pero los issues no son committeables en git. |
| **Profiler por servidor MCP** | No hay forma de medir el costo en tokens atribuible a cada servidor MCP individualmente |
| **Sincronización de configuración cross-platform** | No hay herramienta que sincronice la configuración de Claude Code entre máquinas (hay que copiar manualmente `~/.claude/`) |

---

## Recomendaciones por perfil

| Perfil | Herramientas recomendadas | Justificación |
|--------|--------------------------|---------------|
| **Desarrollador solo** | ccusage + claude-code-viewer | Conciencia de costos + revisión de historial de sesiones |
| **Equipo pequeño (2-5)** | ccusage + Conductor o multiclaude | Seguimiento de costos + desarrollo en paralelo |
| **Empresa** | ccusage (MCP) + dashboards personalizados | Datos de costos programáticos + trails de auditoría |
| **Centrado en Python** | ccburn + Claude Chic | Herramientas nativas del ecosistema Python |
| **Usuario multi-agente** | Toad o Conductor | Gestión unificada de agentes |
| **Configuración pesada** | claude-code-config + AIBlueprint | Gestión de configuración TUI + scaffolding |

---

## Recursos relacionados

- [Observabilidad](./observability.md) - Monitoreo de sesiones DIY, hooks de logging, scripts de seguimiento de costos
- [Ecosistema AI](./ai-ecosystem.md) - Herramientas de AI complementarias (Perplexity, Gemini, NotebookLM)
- [Ecosistema de servidores MCP](./mcp-servers-ecosystem.md) - Servidores MCP comunitarios validados
- [Arquitectura](./architecture.md) - Cómo funciona Claude Code internamente
- [Guía principal Sección 8](./ultimate-guide.md) - Sistema de plugins y marketplaces
