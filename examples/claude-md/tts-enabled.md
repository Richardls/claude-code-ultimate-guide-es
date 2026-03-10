---
title: "Plantilla de Proyecto con TTS Habilitado"
description: "Configuración de CLAUDE.md para proyectos que usan texto a voz de Agent Vibes"
tags: [claude-md, template, tts]
---

# Proyecto con TTS Habilitado

Esta es una plantilla de archivo `CLAUDE.md` para proyectos que usan Agent Vibes TTS.

## Configuración de TTS

**Proveedor**: Piper TTS
**Voz**: fr_FR-tom-medium (francés masculino)
**Verbosidad**: Baja (recomendado)
**Efectos**: Reverberación ligera
**Música de fondo**: Deshabilitada

## Configuración de TTS Específica del Proyecto

### Silenciar Durante Trabajo de Concentración

Cuando trabajes en tareas que requieren concentración profunda, silencia el TTS:

```bash
# Silenciar para esta sesión
/agent-vibes:mute

# Reactivar cuando termines
/agent-vibes:unmute
```

### TTS Selectivo (Solo Errores)

Para este proyecto, el TTS reproduce solo mensajes de error:

- Errores, fallas, excepciones
- Respuestas regulares, confirmaciones
- Mensajes informativos

**Razón**: Este es un sistema de producción crítico donde las alertas de audio para errores son valiosas, pero la narración constante es una distracción.

## Preferencias de Voz

| Tipo de Tarea | Voz Recomendada | Razón |
|---------------|-----------------|-------|
| Revisiones de código | fr_FR-tom-medium | Profesional, clara |
| Documentación | fr_FR-siwis-medium | Tono cálido, educativo |
| Depuración | fr_FR-tom-medium (verbosidad baja) | Solo alertas críticas |

## Referencia de Comandos

Referencia rápida para miembros del equipo:

```bash
# Verificar voz actual
/agent-vibes:whoami

# Cambiar voz
/agent-vibes:switch fr_FR-tom-medium

# Silenciar/reactivar
/agent-vibes:mute
/agent-vibes:unmute

# Ajustar verbosidad
/agent-vibes:verbosity low

# Desactivar efectos (más rápido)
/agent-vibes:effects off
```

## Lineamientos del Equipo

### Cuándo Silenciar

- Sesiones de programación en pareja (el interlocutor explica, el TTS distrae)
- Reuniones de video (evitar conflictos de audio)
- Trabajo de concentración profunda (prioridad al estado de flujo)
- Espacios públicos (evitar molestar a otros)

### Cuándo Habilitar

- Revisiones de código en solitario (escuchar mientras revisas diffs)
- Tareas de larga duración (notificaciones de audio al completarse)
- Monitoreo en segundo plano (alertas de errores)
- Modo de aprendizaje (práctica bilingüe)

## Instalación para Miembros del Equipo

Los nuevos miembros del equipo deben seguir:

1. **Guía de instalación**: [Instalación de Agent Vibes](../../integrations/agent-vibes/installation.md)
2. **Selección de voz**: Usa `fr_FR-tom-medium` para consistencia
3. **Configuración**: Copia la configuración de este archivo

## Solución de Problemas

Problemas comunes:

- **Sin audio**: Verifica `cat .claude/tts-provider.txt` → debería ser `piper`
- **Voz incorrecta**: Ejecuta `/agent-vibes:switch fr_FR-tom-medium`
- **Demasiado verboso**: Ejecuta `/agent-vibes:verbosity low`

**Solución completa de problemas**: [Solución de Problemas de Agent Vibes](../../integrations/agent-vibes/troubleshooting.md)

## Notas

- TTS es **opcional** - no es necesario para contribuir al proyecto
- El estado de silencio es **específico del proyecto** (`.claude/agentvibes-muted`)
- Los modelos de voz se **comparten globalmente** (`~/.claude/piper-voices/`)

---

*Para más información sobre Agent Vibes TTS, consulta la [Guía de Integración](../../integrations/agent-vibes/README.md)*
