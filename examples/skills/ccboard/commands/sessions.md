---
name: sessions
description: Explorar historial de sesiones de Claude Code
category: exploration
---

# Comando del Explorador de Sesiones

Inicia ccboard y salta directamente a la pestaña de exploración de sesiones.

## Características

- **Árbol de Proyectos**: Navega 33+ proyectos con estructura anidada
- **Lista de Sesiones**: 1.2K+ sesiones con metadatos
- **Búsqueda**: Filtra sesiones por proyecto, mensaje o modelo (presiona `/`)
- **Detalles de Sesión**:
  - Marcas de tiempo (inicio, fin, duración)
  - Desglose de uso de tokens
  - Modelos utilizados
  - Vista previa del primer mensaje
- **Operaciones de Archivo**:
  - `e` : Abrir JSONL de sesión en el editor
  - `o` : Revelar archivo de sesión en el explorador

## Uso

```bash
# Abrir pestaña de sesiones directamente
/sessions

# Alternativa: ejecutar con argumento de pestaña
ccboard --tab sessions
```

## Navegación de la Pestaña de Sesiones

- `←/→` : Alternar entre árbol de proyectos y lista de sesiones
- `↑/↓` : Navegar elementos
- `Enter` : Ver detalles de sesión
- `/` : Abrir campo de búsqueda
- `e` : Editar archivo JSONL de sesión seleccionada
- `o` : Revelar archivo de sesión

## Metadatos de Sesión

Cada sesión muestra:
- **ID**: Identificador único de sesión
- **Iniciada**: Marca de tiempo del primer mensaje
- **Duración**: Tiempo total de conversación
- **Mensajes**: Cantidad de mensajes
- **Tokens**: Total de tokens utilizados
- **Modelos**: Modelos de IA utilizados (ej. opus-4.5, sonnet-4.5)
- **Vista previa**: Primer mensaje del usuario (200 caracteres)

## Ejemplos de Búsqueda

```
# Buscar por nombre de proyecto
/my-project

# Buscar por modelo
/opus

# Buscar por contenido de mensaje
/implement feature
```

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

# Iniciar ccboard con pestaña de Sesiones (índice de pestaña 1, accesible con tecla '2')
# Por ahora, se inicia y el usuario presiona '2'
exec ccboard
```

**Nota**: Actualmente inicia ccboard en la vista de dashboard. Presiona `2` para acceder a la pestaña de Sesiones.
Una versión futura soportará `ccboard --tab sessions` para acceso directo.
