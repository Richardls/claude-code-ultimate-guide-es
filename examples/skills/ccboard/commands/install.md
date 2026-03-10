---
name: ccboard-install
description: Instalar o actualizar ccboard
category: setup
---

# Comando de Instalación de ccboard

Instala o actualiza el binario de ccboard vía cargo.

## ¿Qué es ccboard?

ccboard es un dashboard integral TUI/Web para monitorear y administrar Claude Code:

- **8 Pestañas Interactivas**: Dashboard, Sesiones, Configuración, Hooks, Agentes, Costos, Historial, MCP
- **Monitoreo en Tiempo Real**: Observador de archivos para actualizaciones en vivo
- **Gestión de MCP**: Estado de servidores y configuración
- **Análisis de Costos**: Seguimiento de uso de tokens y precios
- **Explorador de Sesiones**: Navega y busca historial de conversaciones
- **Interfaz Dual**: Terminal (TUI) e interfaz Web

## Requisitos

- **Rust**: Versión 1.70 o superior
- **Cargo**: Gestor de paquetes de Rust (viene con Rust)

Si Rust no está instalado:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Uso

```bash
# Instalar ccboard
/ccboard-install

# O manualmente
cargo install ccboard
```

## Proceso de Instalación

1. Verifica si cargo está instalado
2. Detecta instalación existente de ccboard
3. Solicita confirmación de actualización si ya está instalado
4. Instala vía `cargo install ccboard --force`
5. Verifica la instalación y muestra la versión

## Después de la Instalación

Una vez instalado, usa estos comandos:

- `/dashboard` - Iniciar dashboard TUI
- `/mcp-status` - Abrir pestaña de servidores MCP
- `/costs` - Abrir análisis de costos
- `/sessions` - Explorar historial de sesiones
- `/ccboard-web` - Iniciar interfaz web

O ejecuta directamente:
```bash
ccboard              # Iniciar TUI
ccboard web          # Iniciar interfaz web
ccboard --help       # Mostrar todas las opciones
```

## Solución de Problemas

### Cargo no encontrado
```bash
# Instalar Rust y cargo
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Recargar shell
source $HOME/.cargo/env
```

### La instalación falla
```bash
# Actualizar toolchain de Rust
rustup update

# Intentar instalación manual desde código fuente
git clone https://github.com/{OWNER}/ccboard
cd ccboard
cargo install --path crates/ccboard
```

### Permiso denegado
```bash
# Asegúrate de que ~/.cargo/bin esté en el PATH
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## Implementación

```bash
#!/bin/bash

# Ejecutar script de instalación
exec "$(dirname "$0")/../scripts/install-ccboard.sh"
```

## Desinstalación

Para eliminar ccboard:
```bash
cargo uninstall ccboard
```
