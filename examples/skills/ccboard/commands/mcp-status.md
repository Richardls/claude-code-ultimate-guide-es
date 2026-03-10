---
name: mcp-status
description: Abrir pestaña de servidores MCP de ccboard
category: monitoring
---

# Comando de Estado MCP

Inicia ccboard y salta directamente a la pestaña de gestión de servidores MCP.

## Características

- **Lista de Servidores**: Todos los servidores MCP configurados desde `claude_desktop_config.json`
- **Detección de Estado**: Estado en vivo (● Ejecutándose, ○ Detenido, ? Desconocido)
- **Detalles del Servidor**: Comando completo, argumentos, variables de entorno
- **Acciones Rápidas**:
  - `e` : Editar configuración MCP
  - `o` : Revelar configuración en el explorador
  - `r` : Refrescar estado del servidor

## Uso

```bash
# Abrir pestaña MCP directamente
/mcp-status

# Alternativa: ejecutar con argumento de pestaña
ccboard --tab mcp
```

## Navegación de la Pestaña MCP

- `h/j/k/l` o `←/→/↑/↓` : Navegar
- `Enter` : Enfocar panel de detalles
- `e` : Editar `~/.claude/claude_desktop_config.json`
- `o` : Revelar archivo de configuración
- `r` : Refrescar estado del servidor

## Estado del Servidor

- **● Verde** : El proceso del servidor está ejecutándose
- **○ Rojo** : El proceso del servidor está detenido
- **? Gris** : Estado desconocido (Windows o detección fallida)

## Requisitos

ccboard debe estar instalado. Ejecuta `/ccboard-install` si es necesario.

## Implementación

```bash
#!/bin/bash

# Verificar si ccboard está instalado
if ! command -v ccboard &> /dev/null; then
    echo "❌ ccboard no está instalado"
    echo "Ejecuta: /ccboard-install"
    exit 1
fi

# Iniciar ccboard con pestaña MCP (índice de pestaña 7, accesible con tecla '8')
# Por ahora, se inicia y el usuario presiona '8'
# TODO: Agregar flag --tab al CLI de ccboard en versión futura
exec ccboard
```

**Nota**: Actualmente inicia ccboard en la vista de dashboard. Presiona `8` para acceder a la pestaña MCP.
Una versión futura soportará `ccboard --tab mcp` para acceso directo.
