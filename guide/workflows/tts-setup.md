---
title: "Flujo de Trabajo de Configuración TTS - Instalación de Agent Vibes"
description: "Agrega narración text-to-speech a Claude Code en macOS"
tags: [workflow, tts, tutorial]
---

# Flujo de Trabajo de Configuración TTS - Instalación de Agent Vibes

**Objetivo**: Agregar narración text-to-speech a Claude Code
**Tiempo**: 18 minutos
**Dificultad**: Intermedia
**Sistema**: macOS (Homebrew requerido)

---

## Punto de Decisión: ¿Deberías Instalar TTS?

Usa esta evaluación rápida:

| Pregunta | Respuesta | Puntaje |
|----------|-----------|---------|
| ¿Trabajas en revisiones de código largas? | Sí | +2 |
| ¿Haces multitarea durante el debugging? | Sí | +2 |
| ¿Prefieres notificaciones por audio? | Sí | +1 |
| ¿Necesitas TTS offline (sin nube)? | Sí | +2 |
| ¿Es crítica la latencia (<100ms requerido)? | Sí | -2 |
| ¿Trabajas en espacios públicos (sin audio)? | Sí | -3 |
| ¿Prefieres un entorno de trabajo silencioso? | Sí | -2 |

**Puntaje**:
- **≥3**: Instala TTS (buen ajuste)
- **0-2**: Opcional (pruébalo, puedes desinstalar)
- **<0**: Omite TTS (no es buen ajuste)

---

## Resumen del Flujo de Trabajo

```
Fase 1: Prerrequisitos (5 min)
    ↓
Fase 2: Instalación de Agent Vibes (5 min)
    ↓
Fase 3: Piper TTS + Voces (5 min)
    ↓
Fase 4: Prueba y Configuración (3 min)
    ↓
Fase 5: Verificación (1 min)
```

---

## Fase 1: Prerrequisitos (5 minutos)

### Checkpoint 1.1: Requisitos del Sistema

```bash
# Verificar versión de macOS
sw_vers
# Requerido: macOS 10.15+

# Verificar Homebrew
brew --version
# Si falta: /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Verificar Node.js
node --version
# Requerido: 16.0.0+
```

### Checkpoint 1.2: Instalar Bash 5.x

```bash
# Instalar
brew install bash

# Verificar
/opt/homebrew/bin/bash --version
# Esperado: GNU bash, version 5.x

# ✅ Checkpoint: Bash 5.x instalado
```

### Checkpoint 1.3: Instalar Dependencias

```bash
# Instalar herramientas de audio
brew install sox ffmpeg util-linux espeak-ng

# Verificar que todo esté instalado
command -v sox && command -v ffmpeg && command -v espeak-ng && echo "✅ Dependencias OK"

# ✅ Checkpoint: Dependencias instaladas
```

**Tiempo total Fase 1**: ~5 minutos

---

## Fase 2: Instalación de Agent Vibes (5 minutos)

### Paso 2.1: Ejecutar el Instalador

```bash
# Navega a tu proyecto
cd /path/to/your/claude-project

# Ejecuta el instalador interactivo
npx agentvibes install
```

**Esperado**: Banner ASCII + instalador interactivo de 4 páginas

### Paso 2.2: Navegar las Páginas

**Página 1/4 - Dependencias**:
- Revisar: Debería mostrar todas las marcas ✓ en verde
- Acción: Clic en "Next →"

**Página 2/4 - Proveedor**:
- **Seleccionar**: `Piper TTS` (mejor calidad, offline)
- Acción: Clic en "Next →"

**Página 3/4 - Voz**:
- **Francés**: Selecciona `fr_FR-tom-medium` (masculina, profesional)
- **Inglés**: Selecciona `en_US-ryan-high` (mejor calidad)
- Acción: Clic en "Next →"

**Página 4/4 - Configuración**:
- **Reverb**: `Light` (recomendado)
- **Música de Fondo**: `Disabled` (evita distracciones)
- **Verbosidad**: `Low` (menos conversador)
- Acción: Clic en "Start Installation"

### Checkpoint 2.3: Verificar la Instalación

```bash
# Verificar archivos instalados
ls .claude/hooks/play-tts.sh
ls .claude/commands/agent-vibes/
cat .claude/tts-provider.txt
# Esperado: Los archivos existen, el proveedor muestra "macos" o "piper"

# ✅ Checkpoint: Agent Vibes instalado
```

**Tiempo total Fase 2**: ~5 minutos

---

## Fase 3: Piper TTS + Voces en Francés (5 minutos)

### Paso 3.1: Instalar Piper vía pipx

```bash
# Instalar Piper TTS
pipx install piper-tts

# Verificar
piper --help
# Esperado: Instrucciones de uso de Piper

# ✅ Checkpoint: Piper instalado
```

### Paso 3.2: Descargar Voces en Francés

```bash
# Crear directorio de voces
mkdir -p ~/.claude/piper-voices
cd ~/.claude/piper-voices

# Descargar voz masculina francesa (recomendada)
curl -L -o fr_FR-tom-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/tom/medium/fr_FR-tom-medium.onnx"
curl -L -o fr_FR-tom-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/tom/medium/fr_FR-tom-medium.onnx.json"

# Descargar voz femenina francesa (opcional)
curl -L -o fr_FR-siwis-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/medium/fr_FR-siwis-medium.onnx"
curl -L -o fr_FR-siwis-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/medium/fr_FR-siwis-medium.onnx.json"

# ✅ Checkpoint: Voces descargadas (~120MB)
```

**Tiempo total Fase 3**: ~5 minutos

---

## Fase 4: Configuración y Pruebas (3 minutos)

### Paso 4.1: Configurar Proveedor y Voz

```bash
# Establecer Piper como proveedor
echo "piper" > .claude/tts-provider.txt

# Establecer voz masculina francesa
echo "fr_FR-tom-medium" > .claude/tts-voice.txt

# Verificar configuración
cat .claude/tts-provider.txt  # Esperado: piper
cat .claude/tts-voice.txt     # Esperado: fr_FR-tom-medium

# ✅ Checkpoint: Configuración establecida
```

### Paso 4.2: Probar el Pipeline de Audio

```bash
# Probar Piper directamente
echo "Bonjour, je suis Claude et je parle français" | \
  piper -m ~/.claude/piper-voices/fr_FR-tom-medium.onnx \
  --output-file /tmp/test-fr.wav && afplay /tmp/test-fr.wav

# Probar el hook de TTS
~/.claude/hooks/play-tts.sh "Ceci est un test audio"

# ✅ Checkpoint: El audio funciona
```

**Esperado**: Deberías escuchar una voz masculina en francés.

**Tiempo total Fase 4**: ~3 minutos

---

## Fase 5: Verificación en Claude Code (1 minuto)

### Paso 5.1: Ejecutar y Probar

```bash
# Iniciar Claude Code
claude

# En Claude, ejecuta:
/agent-vibes:whoami
# Esperado: Muestra proveedor "piper" y voz "fr_FR-tom-medium"

# Probar solicitud simple
> "Dis-moi bonjour en français"
# Esperado: Respuesta en audio con voz masculina francesa

# ✅ Checkpoint: TTS activo en Claude Code
```

### Paso 5.2: Configurar Preferencias

```bash
# Reducir verbosidad (recomendado)
/agent-vibes:verbosity low

# Ocultar 34 comandos si hay desorden
/agent-vibes:hide

# ✅ Checkpoint: Preferencias establecidas
```

**Tiempo total Fase 5**: ~1 minuto

---

## Tiempo Total: ~18 Minutos ✅

---

## Recomendaciones Post-Configuración

### Optimiza para tu Flujo de Trabajo

**Para revisiones de código**:
```bash
/agent-vibes:verbosity low
/agent-vibes:effects off
```

**Para trabajo enfocado**:
```bash
/agent-vibes:mute  # Silenciar temporalmente
# Trabaja sin audio
/agent-vibes:unmute  # Re-habilitar cuando termines
```

**Para optimización de batería**:
```bash
# Cambiar a macOS Say (instantáneo, sin pico de CPU)
/agent-vibes:provider switch macos
```

### Agregar a .gitignore

```bash
# Prevenir commit de archivos de audio grandes
echo ".claude/audio/" >> .gitignore
echo ".claude/piper-voices/" >> .gitignore
echo "*.wav" >> .gitignore
echo "*.onnx" >> .gitignore
```

---

## Referencia Rápida de Solución de Problemas

| Problema | Solución Rápida |
|----------|----------------|
| Sin audio | Verifica `cat .claude/tts-provider.txt` |
| Voz incorrecta | Ejecuta `/agent-vibes:switch fr_FR-tom-medium` |
| Demasiado verboso | Ejecuta `/agent-vibes:verbosity low` |
| Comandos desordenados | Ejecuta `/agent-vibes:hide` |

**Solución de problemas completa**: [Solución de Problemas de Agent Vibes](../../examples/integrations/agent-vibes/troubleshooting.md)

---

## Próximos Pasos

- **[Catálogo de Voces](../../examples/integrations/agent-vibes/voice-catalog.md)** - Explora 15 voces
- **[Guía de Integración](../../examples/integrations/agent-vibes/README.md)** - Aprende los comandos
- **[Detalles de Instalación](../../examples/integrations/agent-vibes/installation.md)** - Inmersión profunda

---

## Instrucciones de Desinstalación

Para eliminar Agent Vibes completamente:

```bash
# Desinstalación automatizada
npx agentvibes uninstall --yes

# Limpieza manual (si es necesario)
rm -rf .claude/hooks/*vibes*
rm -rf .claude/commands/agent-vibes/
rm -rf .claude/audio/
rm -rf ~/.claude/piper-voices/
pipx uninstall piper-tts
```

---

*Guía de flujo de trabajo mantenida por [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)*
*Última actualización: 2026-01-22 | Agent Vibes v3.0.0*
