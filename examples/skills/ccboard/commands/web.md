---
name: ccboard-web
description: Iniciar interfaz web de ccboard
category: monitoring
---

# Comando de Interfaz Web

Inicia la interfaz web de ccboard para monitoreo y visualización basada en navegador.

## Características

- **Dashboard Web**: Accede a ccboard desde cualquier navegador
- **Actualizaciones en Vivo**: Server-Sent Events (SSE) para datos en tiempo real
- **Diseño Responsivo**: Funciona en escritorio, tablet y móvil
- **Mismos Datos**: Comparte la capa de datos con TUI (binario único)
- **Acceso Concurrente**: Múltiples usuarios pueden ver simultáneamente

## Uso

```bash
# Iniciar interfaz web en puerto predeterminado 3333
/ccboard-web

# O especificar puerto personalizado
ccboard web --port 8080
```

## Acceso

Una vez iniciado, abre en tu navegador:
```
http://localhost:3333
```

## Modos

ccboard soporta 3 modos de ejecución:

1. **Solo TUI** (predeterminado):
   ```bash
   ccboard
   ```

2. **Solo Web**:
   ```bash
   ccboard web --port 3333
   ```

3. **Ambos simultáneamente**:
   ```bash
   ccboard both --port 3333
   ```
   Ejecuta TUI en la terminal + servidor web en el puerto 3333

## Características de la Interfaz Web

- Dashboard con estadísticas en tiempo real
- Explorador de sesiones con paginación
- Visor de configuración (solo lectura)
- Visualización de hooks, agentes, costos
- Estado de servidores MCP
- Historial y búsqueda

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

# Puerto predeterminado
PORT="${1:-3333}"

echo "🌐 Iniciando interfaz web de ccboard..."
echo "Accede en: http://localhost:$PORT"
echo ""
echo "Presiona Ctrl+C para detener"
echo ""

# Iniciar interfaz web
exec ccboard web --port "$PORT"
```

**Nota**: La interfaz web está actualmente en desarrollo. TUI es la interfaz principal con el conjunto completo de funcionalidades.
