---
title: "Agent Vibes TTS - Texto a Voz para Claude Code"
description: "Servidor MCP de la comunidad que agrega capacidades de texto a voz a Claude Code"
tags: [mcp, integration, plugin]
---

# Agent Vibes TTS - Texto a Voz para Claude Code

**Estado**: Servidor MCP de la Comunidad (opcional)
**Versión**: 3.0.0
**Mantenedor**: [Paul Preibisch](https://github.com/paulpreibisch/AgentVibes)
**Licencia**: Apache 2.0

---

## Matriz de Decisión Rápida

¿Deberías instalar Agent Vibes? Usa esta matriz:

| Caso de Uso | Recomendación | Razón |
|-------------|---------------|-------|
| Revisiones de código (escuchar mientras haces multitarea) | ⭐️⭐️⭐️⭐️⭐️ | La narración de audio libera tus ojos |
| Sesiones largas de depuración | ⭐️⭐️⭐️⭐️ | Las notificaciones de audio te mantienen informado |
| Trabajo de concentración intensa | ⚠️ Puede distraer | Considera silenciar durante trabajo profundo |
| TTS offline (sin internet) | ✅ Ajuste perfecto | Piper TTS es 100% offline |
| Calidad de voz premium | ❌ Usa ElevenLabs | Agent Vibes = gratis, buena calidad |
| Idioma francés | ⭐️⭐️⭐️⭐️ | 4 voces FR (128 hablantes) |
| Idioma inglés | ⭐️⭐️⭐️⭐️⭐️ | 12 voces EN (alta calidad) |

---

## Resumen en 30 Segundos

Agent Vibes agrega **narración audible** a las respuestas de Claude Code usando:

- **15 voces** (12 en inglés, 4 en francés incluyendo 124 hablantes)
- **100% gratis** (Piper TTS + macOS Say)
- **100% offline** (sin dependencia de la nube)
- **18 minutos de instalación** (5 fases con puntos de control)
- **34 slash commands** para control de voz

**Instalación**: [Guía Completa](./installation.md) | [Flujo de Trabajo Rápido](../../../guide/workflows/tts-setup.md)
**Uso**: [Catálogo de Voces](./voice-catalog.md) | [Solución de Problemas](./troubleshooting.md)

---

## Cómo Funciona

### Arquitectura

```
Claude Code Response
    ↓
.claude/hooks/play-tts.sh (Router)
    ↓
[Mute Check] → Exit if muted
    ↓
[Provider Manager]
    ├─ piper   → Piper TTS (offline, neural voices)
    ├─ macos   → macOS Say (native, instant)
    └─ termux  → Android via SSH
    ↓
[Voice Processing]
    ├─ Load voice model (~60MB)
    ├─ Generate audio (~200ms)
    ├─ Apply effects (reverb, echo)
    └─ Mix background music (optional)
    ↓
[Audio Output] → afplay (macOS) / speaker
```

**Rendimiento (M1 Mac)**:
- Generación de audio: ~200ms
- Latencia total: ~280ms (generación + efectos + reproducción)
- Uso de RAM: ~50MB
- CPU: ~80% pico (200ms), luego inactivo

---

## Inicio Rápido (5 Minutos)

### Prerrequisitos

- macOS con Homebrew
- Bash 5.x (Agent Vibes ayudará a instalar)
- Node.js 16+ (para la instalación)

### Instalación

```bash
# 1. Instalar Agent Vibes (interactivo, 4 páginas)
npx agentvibes install

# 2. Elige el proveedor Piper TTS (recomendado)
# Selecciona: Piper > fr_FR-tom-medium > Light reverb > Low verbosity

# 3. Verifica la instalación
ls -la .claude/hooks/play-tts.sh
ls -la ~/.claude/piper-voices/
```

**¿Trabado?** Consulta la [Guía de Instalación Completa](./installation.md) o [Solución de Problemas](./troubleshooting.md)

### Primera Prueba

```bash
# Inicia Claude Code
claude

# En Claude, prueba TTS
/agent-vibes:whoami
/agent-vibes:list
> "Say hello in French"
```

¡Deberías escuchar narración de audio!

---

## Activación y Desactivación

### Silenciar/Activar Rápido

```bash
# En Claude Code
/agent-vibes:mute      # Silenciar (persiste entre sesiones)
/agent-vibes:unmute    # Activar

# O manualmente
touch .claude/agentvibes-muted      # Silenciar proyecto
touch ~/.agentvibes-muted           # Silenciar global
rm .claude/agentvibes-muted         # Activar proyecto
```

### Jerarquía de Silenciamiento

```
Prioridad 1: .claude/agentvibes-unmuted  (override de proyecto)
Prioridad 2: .claude/agentvibes-muted    (silenciar proyecto)
Prioridad 3: ~/.agentvibes-muted         (silenciar global)
Prioridad 4: Activo por defecto
```

**Ejemplo**: Silenciar globalmente, activar un proyecto específico:
```bash
touch ~/.agentvibes-muted                 # Todos los proyectos silenciados
touch .claude/agentvibes-unmuted          # Este proyecto activado
```

### Desinstalación Completa

```bash
# Desinstalación automática
npx agentvibes uninstall --yes

# Limpieza manual (si es necesario)
rm -rf .claude/hooks/*vibes*
rm -rf .claude/commands/agent-vibes/
rm -rf .claude/audio/
rm -rf ~/.claude/piper-voices/
pipx uninstall piper-tts
```

---

## Comandos Esenciales

### Gestión de Proveedores

```bash
/agent-vibes:provider list              # Listar proveedores disponibles
/agent-vibes:provider switch piper      # Cambiar a Piper TTS
/agent-vibes:provider switch macos      # Cambiar a macOS Say
/agent-vibes:provider info              # Detalles del proveedor actual
```

### Gestión de Voces

```bash
/agent-vibes:list                       # Listar todas las voces
/agent-vibes:list first 5               # Mostrar las primeras 5 voces
/agent-vibes:switch fr_FR-tom-medium    # Cambiar a voz masculina francesa
/agent-vibes:whoami                     # Voz y proveedor actuales
/agent-vibes:preview                    # Vista previa de las primeras 3 voces
/agent-vibes:sample fr_FR-tom-medium    # Probar voz específica
```

### Control de Audio

```bash
/agent-vibes:mute                       # Silenciar todo el TTS
/agent-vibes:unmute                     # Activar TTS
/agent-vibes:replay                     # Reproducir último audio
/agent-vibes:replay 2                   # Reproducir penúltimo
/agent-vibes:verbosity low              # Hablar menos (recomendado)
/agent-vibes:verbosity medium           # Hablar más
```

### Efectos y Personalización

```bash
/agent-vibes:effects reverb light       # Agregar reverberación ligera
/agent-vibes:effects off                # Deshabilitar todos los efectos
/agent-vibes:background-music on        # Habilitar música de fondo
/agent-vibes:background-music off       # Deshabilitar música de fondo
/agent-vibes:personality sarcastic      # Cambiar personalidad
/agent-vibes:personality professional   # Modo profesional
```

### Comandos de Utilidad

```bash
/agent-vibes:hide                       # Ocultar los 34 comandos
/agent-vibes:show                       # Mostrar comandos de nuevo
/agent-vibes:version                    # Versión de Agent Vibes
/agent-vibes:update                     # Actualizar Agent Vibes
```

**Referencia completa de comandos**: 34 comandos disponibles. Usa `/agent-vibes:hide` si saturan tu paleta de comandos.

---

## Referencia Rápida del Catálogo de Voces

### Voces en Francés (4 modelos, 128 hablantes)

| Voz | Género | Calidad | Hablantes | Caso de Uso |
|-----|--------|---------|-----------|-------------|
| **fr_FR-tom-medium** | Masculino | Media | 1 | ⭐️⭐️⭐️⭐️⭐️ Mejor FR masculino |
| fr_FR-siwis-medium | Femenino | Media | 1 | Clara, natural |
| fr_FR-upmc-medium | Neutro | Media | 1 | Multipropósito |
| **fr_FR-mls-medium** | Mixto | Media | 124 | ⭐️⭐️⭐️⭐️⭐️ Máxima variedad |

**Multi-hablantes**: `fr_FR-mls-medium` tiene 124 voces diferentes (49 femeninas, 75 masculinas). Usa el flag `-s 0-123` para seleccionar un hablante específico.

### Voces en Inglés (12 modelos)

| Voz | Género | Calidad | Carácter |
|-----|--------|---------|----------|
| **en_US-ryan-high** | Masculino | Alta | ⭐️⭐️⭐️⭐️⭐️ Profesional |
| en_US-amy-medium | Femenino | Media | Cálida, natural |
| en_US-lessac-medium | Masculino | Media | Con autoridad |
| en_US-libritts-high | Mixto | Alta | Muy natural |
| ... | ... | ... | 8 voces más |

**Catálogo completo con muestras de audio**: [Catálogo de Voces](./voice-catalog.md)

---

## Casos de Uso Comunes

### 1. Escuchar Durante Revisiones de Código

```bash
# Habilitar TTS con baja verbosidad
/agent-vibes:verbosity low

# Trabaja en otras tareas mientras escuchas el análisis de Claude
> "Review the authentication middleware for security issues"
```

### 2. Notificaciones de Audio para Tareas Largas

```bash
# Ejecutar suite de pruebas larga, recibir notificación al terminar
> "Run the full test suite and report failures"
# → Alerta de audio cuando las pruebas terminen
```

### 3. Modo de Aprendizaje de Idiomas

```bash
# Habilitar TTS en dos idiomas
/agent-vibes:learn on
/agent-vibes:target es_ES
/agent-vibes:target-voice es_ES-davefx-medium

# Las respuestas se hablan en inglés y español
> "Explain dependency injection"
```

### 4. Hooks Personalizados (Solo Errores)

```bash
# Crear hook de TTS selectivo
cat > .claude/hooks/speak-errors-only.sh << 'EOF'
#!/opt/homebrew/bin/bash
INPUT=$(cat)
BODY=$(echo "$INPUT" | jq -r '.notification.body // empty')

# Hablar solo si contiene "error" o "failed"
if [[ "$BODY" =~ (error|failed|Error|Failed) ]]; then
  ~/.claude/hooks/play-tts.sh "$BODY"
fi
exit 0
EOF

chmod +x .claude/hooks/speak-errors-only.sh
```

---

## Tips de Rendimiento

### Reducir Latencia

```bash
# Usar voz de baja calidad (generación más rápida)
/agent-vibes:switch fr_FR-siwis-low  # Si está disponible

# Deshabilitar efectos
/agent-vibes:effects off

# Deshabilitar música de fondo
/agent-vibes:background-music off

# Resultado: ~150ms de latencia en lugar de ~280ms
```

### Optimizar para Batería

```bash
# macOS Say (instantáneo, sin pico de CPU)
/agent-vibes:provider switch macos

# Compensación: Menor calidad, pero 0ms de tiempo de generación
```

### Reducir Distracción

```bash
# Verbosidad mínima
/agent-vibes:verbosity low

# Personalidad profesional (menos conversador)
/agent-vibes:personality professional

# O silenciar durante trabajo de concentración
/agent-vibes:mute
```

---

## Solución de Problemas

### Sin Audio

```bash
# 1. Verificar estado de silenciamiento
ls -la .claude/agentvibes-muted ~/.agentvibes-muted

# 2. Verificar proveedor
cat .claude/tts-provider.txt

# 3. Probar Piper manualmente
echo "Test" | piper -m ~/.claude/piper-voices/fr_FR-tom-medium.onnx \
  --output-file /tmp/test.wav && afplay /tmp/test.wav
```

**Solución**: Consulta la [Guía de Solución de Problemas](./troubleshooting.md) para diagnósticos detallados.

### La Voz Suena Robótica

**Solución**: Cambia a un modelo de alta calidad:
```bash
# Descargar voz de alta calidad
cd ~/.claude/piper-voices
curl -L -o fr_FR-siwis-high.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/high/fr_FR-siwis-high.onnx"

/agent-vibes:switch fr_FR-siwis-high
```

### Los 34 Comandos Saturan la Paleta de Comandos

**Solución**: Ocúltalos:
```bash
/agent-vibes:hide

# Muéstralos después si los necesitas
/agent-vibes:show
```

**¿Más problemas?** Consulta la [Guía de Solución de Problemas](./troubleshooting.md)

---

## Archivos de Configuración

| Archivo | Propósito | Formato |
|---------|-----------|---------|
| `.claude/tts-provider.txt` | Proveedor activo | `piper` o `macos` o `termux` |
| `.claude/tts-voice.txt` | Voz activa | `fr_FR-tom-medium` |
| `.claude/agentvibes-muted` | Estado de silenciamiento del proyecto | Existencia = silenciado |
| `~/.agentvibes-muted` | Estado de silenciamiento global | Existencia = silenciado |
| `.claude/config/audio-effects.cfg` | Configuración de efectos de audio | Formato Key=Value |
| `~/.claude/piper-voices/*.onnx` | Modelos de voz | Modelos de red neuronal |

---

## Documentación Relacionada

- **[Guía de Instalación](./installation.md)** - Procedimiento completo de configuración en 18 minutos
- **[Catálogo de Voces](./voice-catalog.md)** - Las 15 voces con muestras de audio
- **[Solución de Problemas](./troubleshooting.md)** - Problemas comunes y soluciones
- **[Flujo de Trabajo de Configuración TTS](../../../guide/workflows/tts-setup.md)** - Instalación paso a paso
- **[Ecosistema de IA](../../../guide/ai-ecosystem.md#47-voice-interfaces)** - TTS en el contexto de IA

---

## Recursos

- **GitHub**: https://github.com/paulpreibisch/AgentVibes
- **Sitio Web**: https://agentvibes.org
- **Video Demo**: https://youtu.be/ngLiA_KQtTA
- **Piper Voices**: https://huggingface.co/rhasspy/piper-voices
- **Muestras de Piper**: https://rhasspy.github.io/piper-samples/

---

## Contribuciones

Agent Vibes es un proyecto de la comunidad. Reporta problemas o contribuye:
- **Issues**: https://github.com/paulpreibisch/AgentVibes/issues
- **Licencia**: Apache 2.0

---

*Guía de integración mantenida por [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)*
*Última actualización: 2026-01-22 | Agent Vibes v3.0.0 | Piper TTS v1.3.0*
