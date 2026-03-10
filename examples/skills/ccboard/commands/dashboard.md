---
name: dashboard
description: Iniciar dashboard TUI de ccboard
category: monitoring
---

# Comando de Dashboard

Inicia el TUI interactivo de ccboard para visualizar y monitorear tu uso de Claude Code.

## Características

- **8 Pestañas Interactivas**: Dashboard, Sesiones, Configuración, Hooks, Agentes, Costos, Historial, MCP
- **Monitoreo en Tiempo Real**: Observador de archivos para actualizaciones en vivo
- **Gestión de MCP**: Estado de servidores y configuración
- **Seguimiento de Costos**: Análisis de uso de tokens y precios
- **Explorador de Sesiones**: Navega y busca historial de conversaciones
- **Edición de Archivos**: Presiona `e` para editar archivos en $EDITOR

## Uso

```bash
# Iniciar dashboard TUI
/dashboard

# Alternativa: ejecutar directamente
ccboard
```

## Navegación

- `1-8` : Saltar a pestaña específica
- `Tab` / `Shift+Tab` : Navegar pestañas
- `q` : Salir
- `F5` : Refrescar datos
- `e` : Editar archivo seleccionado
- `o` : Revelar archivo en el explorador

## Requisitos

ccboard debe estar instalado. Si no está instalado, ejecuta:
```bash
/ccboard-install
```

## Implementación

```bash
#!/bin/bash

# Verificar si ccboard está instalado
if ! command -v ccboard &> /dev/null; then
    echo "❌ ccboard no está instalado"
    echo ""
    echo "Instala con:"
    echo "  /ccboard-install"
    echo ""
    echo "O manualmente:"
    echo "  cargo install ccboard"
    exit 1
fi

# Iniciar TUI de ccboard
exec ccboard
```
