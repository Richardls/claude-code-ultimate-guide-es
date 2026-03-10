---
title: "Scripts"
description: "Scripts utilitarios para usuarios avanzados de Claude Code: auditorías, verificaciones de salud y gestión de sesiones"
tags: [template, debugging, security, workflows]
---

# Scripts

Scripts utilitarios para usuarios avanzados de Claude Code.

## Resumen

| Script | Descripción |
|--------|-------------|
| `audit-scan.sh` | Auditoría de seguridad y calidad de la configuración de Claude Code |
| `check-claude.sh/.ps1` | Verificación de salud de la instalación de Claude Code |
| `clean-reinstall-claude.sh/.ps1` | Reinstalación limpia de Claude Code |
| `fresh-context-loop.sh` | Ejecutar Claude Code en bucles de contexto fresco |
| `session-search.sh` | Buscar en los historiales de sesiones de Claude Code |
| `cc-sessions.py` | Búsqueda avanzada de sesiones con indexación incremental (Python) |
| `session-stats.sh` | Estadísticas sobre las sesiones de Claude Code |
| `bridge.py` | Puente: Claude Code → doobidoo → LM Studio |
| `bridge-plan-schema.json` | JSON Schema para el formato de plan bridge v1 |
| `migrate-arguments-syntax.sh` | Migrar sintaxis de argumentos de slash commands v1 → v2 (bash) |
| `migrate-arguments-syntax.ps1` | Migrar sintaxis de argumentos de slash commands v1 → v2 (PowerShell) |
| `rtk-benchmark.sh` | Benchmark de ahorro de tokens RTK vs comandos sin procesar |
| `sync-claude-config.sh` | Sincronizar archivos de configuración de Claude entre máquinas |
| `sonnetplan.sh` | Ejecutar Claude con Sonnet reemplazando Opus (alias de optimización de costos) |

---

## Script Bridge (Claude Code → LM Studio)

**Propósito**: Ejecutar planes de Claude Code localmente vía LM Studio para ahorro de costos.

### Arquitectura

```
┌──────────────┐     store_memory      ┌─────────────────┐
│ Claude Code  │ ─────────────────────►│    doobidoo     │
│   (Opus)     │   tag: "plan"         │   SQLite + Vec  │
│   PLANNER    │   status: "pending"   │ ~/.mcp-memory-  │
└──────────────┘                       │  service/       │
                                       └────────┬────────┘
                                                │
                                                │ Direct SQLite read
                                                ▼
                                       ┌─────────────────┐
                                       │   bridge.py     │
                                       │                 │
                                       │ • PlanReader    │
                                       │ • StepExecutor  │
                                       │ • Validator     │
                                       └────────┬────────┘
                                                │
                                                │ HTTP POST
                                                │ /v1/chat/completions
                                                ▼
                                       ┌─────────────────┐
                                       │    LM Studio    │
                                       │  localhost:1234 │
                                       └─────────────────┘
```

### Requisitos

```bash
pip install httpx
```

- **Servidor MCP doobidoo** con backend SQLite (`~/.mcp-memory-service/`)
- **LM Studio** corriendo en `localhost:1234` con un modelo cargado

### Uso

```bash
# Verificar que LM Studio esté corriendo
python bridge.py --health

# Listar planes pendientes
python bridge.py --list

# Ejecutar todos los planes pendientes
python bridge.py

# Ejecutar plan específico
python bridge.py --plan plan_auth_refactor

# Modo detallado
python bridge.py -v
```

### Flujo de Trabajo

#### 1. Claude Code crea el plan

En Claude Code (Opus), almacena un plan vía doobidoo:

```
store_memory("""
{
  "$schema": "bridge-plan-v1",
  "id": "plan_auth_refactor",
  "status": "pending",
  "context": {
    "project": "/path/to/project",
    "objective": "Refactor authentication to use JWT",
    "files_context": {
      "src/auth.py": "LOAD",
      "src/config.py": "REFERENCE"
    }
  },
  "steps": [
    {
      "id": 1,
      "type": "analysis",
      "description": "Analyze current auth implementation",
      "prompt": "Analyze the authentication code and identify migration points for JWT.",
      "validation": {"type": "non_empty"}
    },
    {
      "id": 2,
      "type": "code_generation",
      "description": "Generate JWT middleware",
      "prompt": "Generate a JWT authentication middleware based on the analysis.",
      "depends_on": [1],
      "validation": {"type": "syntax_check"},
      "file_output": "src/jwt_auth.py"
    }
  ]
}
""", tags=["plan"])
```

#### 2. Ejecutar vía bridge

```bash
python bridge.py
# Lee el plan desde SQLite de doobidoo
# Ejecuta cada paso vía LM Studio
# Almacena los resultados de vuelta en doobidoo
```

#### 3. Recuperar resultados en Claude Code

```
search_by_tag(["result", "plan_auth_refactor"])
# Devuelve todos los resultados de la ejecución
```

### Esquema del Plan

Consulta `bridge-plan-schema.json` para el JSON Schema completo.

| Campo | Requerido | Descripción |
|-------|-----------|-------------|
| `$schema` | Sí | Debe ser `"bridge-plan-v1"` |
| `id` | Sí | ID único del plan (ej. `plan_auth_refactor`) |
| `status` | Sí | `pending`, `in_progress`, `completed`, `failed` |
| `context.objective` | Sí | Descripción del objetivo de alto nivel |
| `context.project` | No | Ruta absoluta a la raíz del proyecto |
| `context.files_context` | No | Archivos a inyectar (`LOAD`) o referenciar |
| `steps` | Sí | Arreglo de pasos de ejecución |

### Tipos de Pasos

| Tipo | Caso de Uso |
|------|-------------|
| `analysis` | Analizar código, identificar patrones, planificar cambios |
| `code_generation` | Generar código nuevo desde cero |
| `code_modification` | Modificar código existente |
| `decision` | Tomar decisiones arquitectónicas o de diseño |

### Tipos de Validación

| Tipo | Descripción |
|------|-------------|
| `non_empty` | La salida no está vacía (por defecto) |
| `json` | Salida JSON válida |
| `syntax_check` | Sintaxis Python válida |
| `contains_keys` | El JSON contiene claves específicas |

### Manejo de Fallos

| on_failure | Comportamiento |
|------------|----------------|
| `retry_with_context` | Reintentar con feedback del error (por defecto) |
| `skip` | Omitir paso, continuar ejecución |
| `halt` | Detener todo el plan |

### Ahorro de Costos

- **Planificación** (Opus): ~$0.50-2.00 por plan complejo
- **Ejecución** (LM Studio): Gratis (local)
- **ROI**: 80-90% de reducción de costos en tareas de implementación

### Limitaciones

| Limitación | Mitigación |
|------------|------------|
| La calidad del modelo local varía | Validación estricta + reintentos |
| Sin herramientas MCP en LM Studio | Inyectar contenido de archivos en el contexto |
| Ventana de contexto limitada | Truncar resultados anteriores |
| Sin streaming | Timeout de 120s por paso |

---

## Escaneo de Auditoría

Auditoría de seguridad y calidad de tu configuración de Claude Code.

```bash
./audit-scan.sh
```

Verifica:
- Datos sensibles en archivos CLAUDE.md
- Configuraciones de permisos
- Seguridad de servidores MCP
- Seguridad de scripts de hooks

---

## Verificación de Salud

Verificación rápida de la instalación de Claude Code.

```bash
# macOS/Linux
./check-claude.sh

# Windows
./check-claude.ps1
```

---

## Reinstalación Limpia

Reinstalación completa conservando las configuraciones.

```bash
# macOS/Linux
./clean-reinstall-claude.sh

# Windows
./clean-reinstall-claude.ps1
```

---

## Bucle de Contexto Fresco

Ejecuta Claude Code con contexto fresco para tareas de larga duración.

```bash
./fresh-context-loop.sh --iterations 5 --project /path/to/project
```

---

## Búsqueda de Sesiones

Busca en todos los historiales de sesiones de Claude Code.

```bash
./session-search.sh "authentication"
```

---

## Gestor de Sesiones (Avanzado)

CLI avanzada para búsqueda, navegación y reanudación de sesiones con indexación incremental.

**vs session-search.sh**: Búsqueda más rápida (~200ms vs ~400ms), reanudación con ID parcial, filtro por rama, soporte de worktree, índice JSONL incremental.

```bash
# Buscar en el proyecto actual
cc-sessions search "notion"

# Buscar en todos los proyectos
cc-sessions --all search "stripe"

# Filtrar por fecha y rama
cc-sessions search "auth" --since 7d --branch develop

# Sesiones recientes
cc-sessions recent 10

# Reanudar con ID parcial
cc-sessions resume 8d472d

# Salida JSON para scripting
cc-sessions --json search "prisma" | jq -r '.[].id'
```

**Instalación**: `cp cc-sessions.py ~/bin/cc-sessions && chmod +x ~/bin/cc-sessions`

> [Fuente del Gist](https://gist.github.com/FlorianBruniaux/992d4d1107592d9e98ca9d89838871c6)

---

## Estadísticas de Sesiones

Obtén estadísticas sobre tu uso de Claude Code.

```bash
./session-stats.sh
```
