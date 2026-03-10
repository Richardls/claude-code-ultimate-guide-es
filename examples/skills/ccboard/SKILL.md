---
name: ccboard
description: Dashboard integral TUI/Web para monitoreo de Claude Code
version: 0.1.0
category: monitoring
keywords: [dashboard, tui, mcp, sessions, costs, analytics]
tags: [dashboard, tui, monitoring, claude-code, costs]
---

# ccboard - Dashboard de Claude Code

Dashboard integral TUI/Web para monitorear y administrar tu uso de Claude Code.

## Descripción General

ccboard proporciona una interfaz unificada para visualizar y explorar todos tus datos de Claude Code:

- **Sesiones**: Navega todas las conversaciones de tus proyectos
- **Estadísticas**: Uso de tokens en tiempo real, tasas de acierto de caché, tendencias de actividad
- **Servidores MCP**: Monitorea y gestiona servidores de Model Context Protocol
- **Costos**: Rastrea gastos con desglose detallado de tokens y precios
- **Configuración**: Visualiza configuraciones en cascada (Global > Proyecto > Local)
- **Hooks**: Explora hooks de ejecución pre/post y automatización
- **Agentes**: Gestiona agentes personalizados, comandos y skills
- **Historial**: Busca en todos los mensajes con búsqueda de texto completo

## Instalación

### Vía Cargo (Recomendado)

```bash
# Usando comando de Claude Code
/ccboard-install

# O manualmente
cargo install ccboard
```

### Requisitos

- Rust 1.70+ y Cargo
- Claude Code instalado (lee desde `~/.claude/`)

## Comandos

| Comando | Descripción | Atajo |
|---------|-------------|----------|
| `/dashboard` | Iniciar dashboard TUI | `ccboard` |
| `/mcp-status` | Abrir pestaña de servidores MCP | Presiona `8` |
| `/costs` | Abrir análisis de costos | Presiona `6` |
| `/sessions` | Explorar sesiones | Presiona `2` |
| `/ccboard-web` | Iniciar interfaz web | `ccboard web` |
| `/ccboard-install` | Instalar/actualizar ccboard | - |

## Características

### 8 Pestañas Interactivas

#### 1. Dashboard (Presiona `1`)
- Estadísticas de uso de tokens
- Conteo de sesiones
- Mensajes enviados
- Ratio de acierto de caché
- Conteo de servidores MCP
- Sparkline de actividad de 7 días
- Medidores de uso de los 5 modelos principales

#### 2. Sesiones (Presiona `2`)
- Panel dual: Árbol de proyectos + Lista de sesiones
- Metadatos: marcas de tiempo, duración, tokens, modelos
- Búsqueda: Filtrar por proyecto, mensaje o modelo (presiona `/`)
- Operaciones de archivo: `e` para editar JSONL, `o` para revelar en el explorador

#### 3. Configuración (Presiona `3`)
- Vista en cascada de 4 columnas: Global | Proyecto | Local | Fusionada
- Visualización de herencia de configuración
- Configuración de servidores MCP
- Vista previa de reglas (CLAUDE.md)
- Permisos, hooks, variables de entorno
- Editar configuración con tecla `e`

#### 4. Hooks (Presiona `4`)
- Navegación de hooks basada en eventos (PreToolUse, UserPromptSubmit)
- Vista previa de scripts bash de hooks
- Patrones de coincidencia y condiciones
- Seguimiento de rutas de archivo para edición fácil

#### 5. Agentes (Presiona `5`)
- 3 sub-pestañas: Agentes (12) | / Comandos (5) | ★ Skills (0)
- Extracción de metadatos del frontmatter
- Vista previa y edición de archivos
- Escaneo recursivo de directorios

#### 6. Costos (Presiona `6`)
- 3 vistas: Resumen | Por Modelo | Tendencia Diaria
- Desglose de tokens: entrada, salida, lectura de caché/escritura de caché
- Precios: costos estimados totales
- Desglose de distribución por modelo

#### 7. Historial (Presiona `7`)
- Búsqueda de texto completo en todas las sesiones
- Histograma de actividad por hora (24h)
- Sparkline de 7 días
- Todos los mensajes son buscables

#### 8. MCP (Presiona `8`) **NUEVO**
- Panel dual: Lista de servidores (35%) | Detalles (65%)
- Detección de estado en vivo: ● Ejecutándose, ○ Detenido, ? Desconocido
- Detalles completos del servidor: comando, argumentos, variables de entorno
- Acciones rápidas: `e` editar configuración, `o` revelar archivo, `r` refrescar estado

### Navegación

**Teclas Globales**:
- `1-8` : Ir a pestaña
- `Tab` / `Shift+Tab` : Navegar pestañas
- `q` : Salir
- `F5` : Refrescar datos

**Estilo Vim**:
- `h/j/k/l` : Navegar (izquierda/abajo/arriba/derecha)
- `←/→/↑/↓` : Alternativas con flechas

**Acciones Comunes**:
- `Enter` : Ver detalles / Enfocar panel
- `e` : Editar archivo en $EDITOR
- `o` : Revelar archivo en el explorador
- `/` : Buscar (en pestañas Sesiones/Historial)
- `Esc` : Cerrar popup / Cancelar

### Monitoreo en Tiempo Real

ccboard incluye un observador de archivos que monitorea `~/.claude/` para detectar cambios:

- **Actualizaciones de estadísticas**: Refresco en vivo cuando `stats-cache.json` cambia
- **Actualizaciones de sesiones**: Las nuevas sesiones aparecen automáticamente
- **Actualizaciones de configuración**: Los cambios de configuración se reflejan en la interfaz
- **Debounce de 500ms**: Previene actualizaciones excesivas

### Edición de Archivos

Presiona `e` en cualquier elemento para abrir en tu editor preferido:

- Usa `$VISUAL` > `$EDITOR` > predeterminado de plataforma (nano/notepad)
- Soporta: Sesiones (JSONL), Configuración (JSON), Hooks (Shell), Agentes (Markdown)
- Estado del terminal preservado (modo de pantalla alternativa)
- Multiplataforma (macOS, Linux, Windows)

### Gestión de Servidores MCP

La pestaña MCP proporciona monitoreo integral de servidores:

**Detección de Estado** (Unix):
- Verifica procesos en ejecución vía `ps aux`
- Extrae nombre del paquete del comando
- Muestra PID cuando está en ejecución
- Windows muestra estado "Desconocido"

**Detalles del Servidor**:
- Comando completo y argumentos
- Variables de entorno con valores
- Ruta del archivo de configuración (`~/.claude/claude_desktop_config.json`)
- Acciones rápidas de edición/revelación

**Navegación**:
- `h/l` o `←/→` : Alternar entre lista y detalles
- `j/k` o `↑/↓` : Seleccionar servidor
- `Enter` : Enfocar panel de detalles
- `e` : Editar configuración MCP
- `o` : Revelar configuración en el explorador
- `r` : Refrescar estado del servidor

## Ejemplos de Uso

### Monitoreo Diario

```bash
# Iniciar dashboard
/dashboard

# Verificar actividad y costos
# Presiona '1' para resumen
# Presiona '6' para desglose de costos
# Presiona '7' para historial reciente
```

### Solución de Problemas MCP

```bash
# Abrir pestaña MCP
/mcp-status

# O: ccboard y luego presiona '8'

# Verificar estado del servidor (● verde = ejecutándose)
# Presiona 'e' para editar configuración si es necesario
# Presiona 'r' para refrescar estado después de cambios
```

### Análisis de Sesiones

```bash
# Explorar sesiones
/sessions

# Presiona '/' para buscar
# Filtrar por proyecto: /my-project
# Filtrar por modelo: /opus
# Presiona 'e' en la sesión para ver el JSONL completo
```

### Seguimiento de Costos

```bash
# Ver costos
/costs

# Presiona '1' para resumen
# Presiona '2' para desglose por modelo
# Presiona '3' para tendencia diaria

# Identificar sesiones costosas
# Rastrear eficiencia del caché (99.9% de tasa de acierto)
```

## Interfaz Web

Inicia la interfaz basada en navegador para monitoreo remoto:

```bash
# Iniciar interfaz web
/ccboard-web

# O con puerto personalizado
ccboard web --port 8080

# Acceder en http://localhost:3333
```

**Características**:
- Mismos datos que TUI (backend compartido)
- Server-Sent Events (SSE) para actualizaciones en vivo
- Diseño responsivo (escritorio/tablet/móvil)
- Acceso concurrente multi-usuario

**Ejecutar ambos simultáneamente**:
```bash
ccboard both --port 3333
```

## Arquitectura

ccboard es un binario único de Rust con frontends duales:

```
ccboard/
├── ccboard-core/      # Parsers, modelos, almacén de datos, observador
├── ccboard-tui/       # Frontend Ratatui (8 pestañas)
└── ccboard-web/       # Frontend Axum + Leptos
```

**Fuentes de Datos**:
- `~/.claude/stats-cache.json` - Estadísticas
- `~/.claude/claude_desktop_config.json` - Configuración de MCP
- `~/.claude/projects/*/` - Archivos JSONL de sesiones
- `~/.claude/settings.json` - Configuración global
- `.claude/settings.json` - Configuración del proyecto
- `.claude/settings.local.json` - Sobrecargas locales
- `.claude/CLAUDE.md` - Reglas y comportamiento

## Solución de Problemas

### ccboard no encontrado

```bash
# Verificar instalación
which ccboard

# Instalar si es necesario
/ccboard-install
```

### No se ven datos

```bash
# Verificar que Claude Code está instalado
ls ~/.claude/

# Verificar que existe el archivo de estadísticas
cat ~/.claude/stats-cache.json

# Ejecutar con proyecto específico
ccboard --project ~/path/to/project
```

### Estado MCP muestra "Desconocido"

- La detección de estado requiere Unix (macOS/Linux)
- Windows muestra "Desconocido" por defecto
- Verifica si el proceso del servidor está realmente ejecutándose: `ps aux | grep <server-name>`

### El observador de archivos no funciona

- Asegúrate de que el crate `notify` soporte tu plataforma
- Verifica permisos de archivo en `~/.claude/`
- Reinicia ccboard si se pierden eventos del sistema de archivos

## Uso Avanzado

### Opciones de Línea de Comandos

```bash
ccboard --help              # Mostrar todas las opciones
ccboard --claude-home PATH  # Directorio Claude personalizado
ccboard --project PATH      # Proyecto específico
ccboard stats               # Imprimir estadísticas y salir
ccboard web --port 8080     # Interfaz web en puerto 8080
ccboard both                # TUI + Web simultáneamente
```

### Variables de Entorno

```bash
# Preferencia de editor
export EDITOR=vim
export VISUAL=code

# Directorio Claude personalizado
export CLAUDE_HOME=~/custom/.claude
```

### Integración con Claude Code

ccboard lee **solo lectura** de los directorios de Claude Code:

- Monitoreo no invasivo
- Sin modificaciones a los datos de Claude
- Seguro para ejecutar concurrentemente con Claude Code
- El observador de archivos detecta cambios en tiempo real

## Rendimiento

- **Tamaño del binario**: 2.4MB (build de release)
- **Carga inicial**: <2s para 1,000+ sesiones
- **Memoria**: ~50MB de uso típico
- **CPU**: <5% durante monitoreo
- **Carga diferida**: Contenido de sesiones cargado bajo demanda

## Limitaciones

Versión actual (0.1.0):

- **Solo lectura**: Sin operaciones de escritura a datos de Claude
- **Estado MCP**: Solo Unix (Windows muestra "Desconocido")
- **Interfaz Web**: En desarrollo (TUI es la interfaz principal)
- **Búsqueda**: Coincidencia básica de subcadenas (sin búsqueda difusa aún)

Hoja de ruta futura:

- Gestión mejorada de servidores MCP (iniciar/detener)
- Verificaciones de salud del protocolo MCP
- Exportar reportes (PDF, JSON, CSV)
- Edición de configuración (escribir settings.json)
- Integración de reanudación de sesiones
- Búsqueda mejorada con coincidencia difusa

## Contribuir

ccboard es código abierto (MIT OR Apache-2.0).

Repositorio: https://github.com/{OWNER}/ccboard

Contribuciones bienvenidas:
- Reportes de bugs y solicitudes de funcionalidades
- Pull requests para nuevas funcionalidades
- Mejoras de documentación
- Pruebas específicas de plataforma (Windows, Linux)

## Créditos

Construido con:
- [Ratatui](https://ratatui.rs/) - Framework de interfaz de terminal
- [Axum](https://github.com/tokio-rs/axum) - Framework web
- [Leptos](https://leptos.dev/) - Frontend reactivo
- [Notify](https://github.com/notify-rs/notify) - Observador de archivos
- [Serde](https://serde.rs/) - Serialización

## Licencia

MIT OR Apache-2.0

---

**¿Preguntas?**

- GitHub Issues: https://github.com/{OWNER}/ccboard/issues
- Documentación: https://github.com/{OWNER}/ccboard
- Claude Code: https://claude.ai/code
