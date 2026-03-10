# ccboard - Plugin de Dashboard para Claude Code

> Dashboard integral TUI/Web para monitorear y administrar Claude Code

[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](../../LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.70%2B-orange.svg)](https://www.rust-lang.org)

## Inicio Rápido

### Instalación

```bash
# Usando comando de Claude Code
/ccboard-install

# O manualmente vía cargo
cargo install ccboard
```

### Iniciar Dashboard

```bash
# Iniciar TUI
/dashboard

# O ejecutar directamente
ccboard
```

## Comandos

| Comando | Descripción |
|---------|-------------|
| `/dashboard` | Iniciar dashboard interactivo TUI |
| `/mcp-status` | Monitorear servidores MCP (presiona `8`) |
| `/costs` | Ver análisis de costos (presiona `6`) |
| `/sessions` | Explorar historial de conversaciones (presiona `2`) |
| `/ccboard-web` | Iniciar interfaz web |
| `/ccboard-install` | Instalar o actualizar ccboard |

## Características

- **8 Pestañas Interactivas**: Dashboard, Sesiones, Configuración, Hooks, Agentes, Costos, Historial, MCP
- **Monitoreo en Tiempo Real**: Observador de archivos para actualizaciones en vivo
- **Gestión de MCP**: Estado de servidores y configuración
- **Seguimiento de Costos**: Análisis de uso de tokens y precios (ej. $9,145 en total)
- **Explorador de Sesiones**: Navega 1.2K+ conversaciones en 33+ proyectos
- **Edición de Archivos**: Presiona `e` para editar archivos en $EDITOR
- **Interfaz Dual**: Terminal (TUI) y Web UI desde un solo binario

## Navegación

**Ir a Pestaña**:
- `1` Dashboard
- `2` Sesiones
- `3` Configuración
- `4` Hooks
- `5` Agentes
- `6` Costos
- `7` Historial
- `8` MCP

**Teclas Comunes**:
- `Tab` / `Shift+Tab` : Navegar pestañas
- `e` : Editar archivo en el editor
- `o` : Revelar archivo en el explorador
- `q` : Salir
- `F5` : Refrescar

## Monitoreo de Servidores MCP

La pestaña MCP (presiona `8`) proporciona:

- **Estado en Vivo**: ● Ejecutándose, ○ Detenido, ? Desconocido
- **Detalles del Servidor**: Comando completo, argumentos, variables de entorno
- **Acciones Rápidas**:
  - `e` : Editar `claude_desktop_config.json`
  - `o` : Revelar configuración en el explorador
  - `r` : Refrescar estado del servidor

## Análisis de Costos

Rastrea tu gasto en Claude Code:

- Total de tokens: 17.32M
- Costo total: $9,145.20
- Desglose por modelo: Opus 4.5 (76%), Sonnet 4.5 (14%)
- Tasa de acierto de caché: 99.9%

## Explorador de Sesiones

Navega y busca conversaciones:

- 1.2K+ sesiones en 33+ proyectos
- Búsqueda de texto completo (presiona `/`)
- Metadatos: marcas de tiempo, tokens, modelos
- Edita archivos JSONL directamente

## Interfaz Web

```bash
# Iniciar interfaz web
/ccboard-web

# O con puerto personalizado
ccboard web --port 8080

# Ejecutar tanto TUI como Web
ccboard both --port 3333
```

## Requisitos

- **Rust 1.70+** y Cargo
- **Claude Code** instalado (lee desde `~/.claude/`)

## Arquitectura

Binario único de Rust (2.4MB) con:
- **TUI**: Interfaz de terminal basada en Ratatui
- **Web**: Interfaz web con Axum + Leptos
- **Core**: Capa de datos compartida con observador de archivos

## Fuentes de Datos

ccboard lee de:
- `~/.claude/stats-cache.json` - Estadísticas
- `~/.claude/claude_desktop_config.json` - Configuración de MCP
- `~/.claude/projects/*/` - Archivos JSONL de sesiones
- `.claude/settings.json` - Configuración

**Solo lectura**: Monitoreo no invasivo, seguro para ejecutar con Claude Code.

## Rendimiento

- Carga inicial: <2s para 1,000+ sesiones
- Memoria: ~50MB de uso típico
- Carga diferida: Contenido de sesiones cargado bajo demanda

## Limitaciones

Versión actual (0.1.0):

- **Solo lectura**: Sin operaciones de escritura
- **Estado MCP**: Solo Unix (macOS/Linux)
- **Interfaz Web**: En desarrollo

## Solución de Problemas

### ccboard no encontrado
```bash
which ccboard          # Verificar si está instalado
/ccboard-install       # Instalar si es necesario
```

### No se ven datos
```bash
ls ~/.claude/          # Verificar directorio de Claude Code
cat ~/.claude/stats-cache.json  # Verificar archivo de estadísticas
```

### Estado MCP "Desconocido"
- Requiere Unix (macOS/Linux)
- Windows muestra "Desconocido" por defecto
- Verificar que el servidor está ejecutándose: `ps aux | grep <server-name>`

## Documentación

- **Guía Completa**: Consulta [SKILL.md](SKILL.md) para documentación completa
- **Comandos**: Consulta el directorio [commands/](commands/)
- **Scripts**: Consulta el directorio [scripts/](scripts/)

## Enlaces

- **Repositorio**: https://github.com/{OWNER}/ccboard
- **Issues**: https://github.com/{OWNER}/ccboard/issues
- **Claude Code**: https://claude.ai/code

## Licencia

MIT OR Apache-2.0

---

**Hecho con ❤️ para la comunidad de Claude Code**
