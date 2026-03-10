---
title: "Agent Vibes TTS - Guía de Instalación Completa"
description: "Guía de instalación paso a paso para la integración de Agent Vibes con texto a voz en macOS"
tags: [guide, tts, integration]
---

# Agent Vibes TTS - Guía de Instalación Completa

**Tiempo Requerido**: ~18 minutos
**Dificultad**: Intermedia
**Sistema**: macOS (Apple Silicon o Intel)

---

## Verificación de Prerrequisitos

Antes de comenzar, verifica que tengas:

| Requisito | Comando de Verificación | Versión Mínima |
|-----------|-------------------------|----------------|
| **macOS** | `sw_vers` | 10.15+ |
| **Homebrew** | `brew --version` | Cualquier versión reciente |
| **Node.js** | `node --version` | 16.0.0+ |
| **Python** | `python3 --version` | 3.10.0+ |
| **Git** | `git --version` | Cualquier versión reciente |

---

## Resumen de Instalación (5 Fases)

```
Fase 1: Dependencias del Sistema    (~5 min)
    ├─ Bash 5.x
    ├─ sox, ffmpeg, util-linux
    └─ espeak-ng

Fase 2: Instalación de Agent Vibes  (~5 min)
    ├─ Instalador interactivo
    ├─ Selección de proveedor (Piper)
    ├─ Selección de voz
    └─ Configuración

Fase 3: Piper TTS + Voces           (~5 min)
    ├─ Piper vía pipx
    ├─ Descargar voces FR (4)
    └─ Descargar voces EN (12)

Fase 4: Configuración               (~2 min)
    ├─ Establecer proveedor: piper
    ├─ Establecer voz: fr_FR-tom-medium
    └─ Probar audio

Fase 5: Verificación                 (~1 min)
    ├─ Probar en Claude Code
    └─ Verificar que los hooks estén activos
```

---

## Fase 1: Dependencias del Sistema

### Paso 1.1: Instalar Bash 5.x

Agent Vibes requiere Bash 5.x (macOS incluye la versión 3.2).

```bash
# Instalar Bash 5.x
brew install bash

# Verificar instalación
/opt/homebrew/bin/bash --version
# Esperado: GNU bash, version 5.x
```

**Por qué**: Los scripts de Agent Vibes usan funcionalidades de Bash 5.x (arreglos asociativos, etc.)

### Paso 1.2: Instalar Herramientas de Audio

```bash
# Instalar herramientas de procesamiento de audio
brew install sox ffmpeg util-linux

# Verificar sox
sox --version

# Verificar ffmpeg
ffmpeg -version

# Verificar flock (de util-linux)
/opt/homebrew/opt/util-linux/bin/flock --version
```

**Nota**: `util-linux` es "keg-only" (no se vincula con symlink), pero Agent Vibes lo encuentra automáticamente.

### Paso 1.3: Instalar espeak-ng (Dependencia de Piper)

```bash
# Instalar espeak-ng
brew install espeak-ng

# Verificar instalación
espeak-ng --version
```

**Por qué**: Piper TTS requiere la biblioteca `libespeak-ng` para el procesamiento de fonemas.

### Punto de Control 1: Dependencias Instaladas ✅

```bash
# Verificar todas las dependencias
command -v /opt/homebrew/bin/bash && \
command -v sox && \
command -v ffmpeg && \
command -v espeak-ng && \
echo "✅ Todas las dependencias instaladas"
```

---

## Fase 2: Instalación de Agent Vibes

### Paso 2.1: Ejecutar el Instalador Interactivo

```bash
# Navega a tu proyecto de Claude Code
cd /path/to/your/project

# Ejecutar el instalador (interactivo, 4 páginas)
npx agentvibes install
```

**Esperado**: Banner ASCII art + pantalla de bienvenida

### Paso 2.2: Navegar por las Páginas de Instalación

**Página 1/4: Dependencias del Sistema**
- Revisa las dependencias detectadas
- Todas deberían mostrar `✓` (marca verde)
- Haz clic en **"Next →"**

**Página 2/4: Selección de Proveedor**
- Opciones: `macOS Say`, `Piper TTS`, `Termux SSH`
- **Selecciona**: `Piper TTS` (mejor calidad, offline)
- Haz clic en **"Next →"**

**Página 3/4: Selección de Voz**
- **Para francés**: Selecciona `fr_FR-tom-medium` (masculino) o `fr_FR-siwis-medium` (femenino)
- **Para inglés**: Selecciona `en_US-ryan-high` (mejor calidad)
- Haz clic en **"Next →"**

**Página 4/4: Configuración de Audio**
- **Reverberación**: Selecciona `Light` (recomendado)
- **Música de Fondo**: Selecciona `Disabled` (evitar distracción)
- **Verbosidad**: Selecciona `Low` (menos conversador)
- Haz clic en **"Start Installation"**

### Paso 2.3: Progreso de Instalación

Agent Vibes instalará:
- 34 slash commands
- Scripts TTS (40 scripts bash)
- Plantillas de personalidad
- 16 pistas de música de fondo
- 7 archivos de configuración

**Salida esperada**:
```
✔ Installed 34 slash commands!
✔ Installed TTS scripts!
✔ Installed personality templates!
✔ Installed 16 background music tracks!
✔ Installed 7 config files!

✅ AgentVibes is Ready!
```

### Punto de Control 2: Agent Vibes Instalado ✅

```bash
# Verificar instalación
ls -la .claude/hooks/play-tts.sh
ls -la .claude/commands/agent-vibes/
ls -la .claude/audio/tracks/

# Verificar configuración del proveedor
cat .claude/tts-provider.txt
# Esperado: "macos" o "piper"
```

---

## Fase 3: Piper TTS + Modelos de Voz

### Paso 3.1: Instalar Piper TTS vía pipx

Si elegiste el proveedor Piper, Agent Vibes intentará instalarlo. Si falla, instalación manual:

```bash
# Instalar Piper vía pipx (gestor de paquetes Python)
pipx install piper-tts

# Verificar instalación
piper --help
```

**Problema Común**: El binario precompilado falla con el error `libespeak-ng.1.dylib`.

**Solución**: `pipx install piper-tts` funciona de manera confiable (versión Python, no binario).

### Paso 3.2: Descargar Voces en Francés

```bash
# Navegar al almacenamiento de voces
cd ~/.claude/piper-voices

# Descargar 4 modelos de voz francesa
curl -L -o fr_FR-tom-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/tom/medium/fr_FR-tom-medium.onnx"
curl -L -o fr_FR-tom-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/tom/medium/fr_FR-tom-medium.onnx.json"

curl -L -o fr_FR-siwis-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/medium/fr_FR-siwis-medium.onnx"
curl -L -o fr_FR-siwis-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/medium/fr_FR-siwis-medium.onnx.json"

curl -L -o fr_FR-upmc-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/upmc/medium/fr_FR-upmc-medium.onnx"
curl -L -o fr_FR-upmc-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/upmc/medium/fr_FR-upmc-medium.onnx.json"

curl -L -o fr_FR-mls-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/mls/medium/fr_FR-mls-medium.onnx"
curl -L -o fr_FR-mls-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/mls/medium/fr_FR-mls-medium.onnx.json"
```

**Tamaño**: ~60-73MB por voz (4 voces = ~260MB total)

### Paso 3.3: Descargar Voces en Inglés (Opcional)

Agent Vibes descarga automáticamente 12 voces en inglés durante la instalación. Verifica:

```bash
ls ~/.claude/piper-voices/en_US-*.onnx
```

**Esperado**: 12 archivos (ryan, amy, lessac, bryce, etc.)

### Punto de Control 3: Voces Descargadas ✅

```bash
# Contar voces
ls ~/.claude/piper-voices/*.onnx | wc -l
# Esperado: 15+ archivos (12 EN + 4 FR mínimo)

# Probar voz francesa manualmente
echo "Bonjour, je suis Claude et je parle français" | \
  piper -m ~/.claude/piper-voices/fr_FR-tom-medium.onnx \
  --output-file /tmp/test-fr.wav && afplay /tmp/test-fr.wav
```

---

## Fase 4: Configuración

### Paso 4.1: Establecer Piper como Proveedor

```bash
# Cambiar a Piper TTS (si no está configurado)
echo "piper" > .claude/tts-provider.txt

# Verificar
cat .claude/tts-provider.txt
# Esperado: "piper"
```

### Paso 4.2: Establecer Voz Masculina Francesa

```bash
# Establecer voz por defecto
echo "fr_FR-tom-medium" > .claude/tts-voice.txt

# Verificar
cat .claude/tts-voice.txt
# Esperado: "fr_FR-tom-medium"
```

### Paso 4.3: Probar Generación de Audio

```bash
# Probar pipeline TTS manualmente
~/.claude/hooks/play-tts.sh "Ceci est un test audio"
```

**Esperado**: Se reproduce audio con voz masculina francesa.

**Solución de problemas**: Si no hay audio, consulta la [Guía de Solución de Problemas](./troubleshooting.md#no-audio).

### Punto de Control 4: Configuración Completa ✅

```bash
# Verificar archivos de configuración
test -f .claude/tts-provider.txt && \
test -f .claude/tts-voice.txt && \
test -f .claude/hooks/play-tts.sh && \
echo "✅ Configuración completa"
```

---

## Fase 5: Verificación en Claude Code

### Paso 5.1: Iniciar Claude Code

```bash
# Iniciar sesión de Claude Code
claude
```

### Paso 5.2: Probar Comandos TTS

```bash
# En Claude, ejecuta:
/agent-vibes:whoami
# Esperado: Muestra la voz y proveedor actuales

/agent-vibes:list
# Esperado: Lista las 15+ voces

# Probar TTS con solicitud simple
> "Dis-moi bonjour en français"
# Esperado: Respuesta de audio en francés
```

### Paso 5.3: Verificar que los Hooks Estén Activos

```bash
# Sal de Claude, verifica que el hook se ejecutó
ls -la /tmp/tts-*.wav
# Esperado: Archivos de audio temporales

# Verificar último audio reproducido
ls -la ~/.claude/tts-last-played.wav
# Esperado: El archivo existe
```

### Punto de Control 5: Verificación Completa ✅

```bash
# Verificación final
cat .claude/tts-provider.txt && \
cat .claude/tts-voice.txt && \
piper --help > /dev/null 2>&1 && \
ls ~/.claude/piper-voices/*.onnx | wc -l && \
echo "✅ ¡Instalación exitosa!"
```

---

## Configuración Post-Instalación

### Reducir Verbosidad (Recomendado)

```bash
# En Claude Code
/agent-vibes:verbosity low
```

**Por qué**: Reduce la frecuencia de narración de audio, menos distracción.

### Ocultar los 34 Comandos (Opcional)

```bash
# En Claude Code
/agent-vibes:hide
```

**Por qué**: Limpia la paleta de comandos. Usa `/agent-vibes:show` para mostrarlos de nuevo.

### Deshabilitar Música de Fondo

```bash
# En Claude Code
/agent-vibes:background-music off
```

**Por qué**: La música de fondo puede distraer durante trabajo de concentración.

### Silenciar Proyecto (Opcional)

```bash
# Silenciar TTS solo para este proyecto
touch .claude/agentvibes-muted
```

**Por qué**: Algunos proyectos no necesitan audio (ej. repositorios solo de documentación).

---

## Benchmarks de Rendimiento

**Sistema**: M1 MacBook Pro, 16GB RAM, macOS Sequoia 24.6.0

| Métrica | Piper Medium | Piper High | macOS Say |
|---------|--------------|------------|-----------|
| **Generación de Audio** | ~200ms | ~400ms | Instantáneo |
| **Latencia Total** | ~280ms | ~480ms | ~50ms |
| **Uso de RAM** | ~50MB | ~70MB | ~10MB |
| **Pico de CPU** | 80% (200ms) | 90% (400ms) | 5% (50ms) |
| **Calidad de Voz** | ⭐️⭐️⭐️⭐️ | ⭐️⭐️⭐️⭐️⭐️ | ⭐️⭐️⭐️ |
| **Offline** | ✅ | ✅ | ✅ |

**Recomendación**: Piper Medium = mejor balance calidad/velocidad.

---

## Uso de Disco

| Componente | Tamaño | Ubicación |
|------------|--------|-----------|
| **Piper TTS** | ~5MB | `~/.local/pipx/venvs/piper-tts/` |
| **Modelos de Voz** | ~1GB | `~/.claude/piper-voices/` (15 voces × 60MB) |
| **Música de Fondo** | ~300MB | `.claude/audio/tracks/` (16 pistas) |
| **Scripts** | ~2MB | `.claude/hooks/` (40 scripts bash) |
| **Total** | **~1.3GB** | - |

**Tip de Limpieza**: Elimina las voces que no uses para ahorrar espacio.

---

## Instrucciones de Desinstalación

### Desinstalación Automática

```bash
# Desinstalar Agent Vibes completamente
npx agentvibes uninstall --yes
```

### Limpieza Manual

```bash
# Eliminar archivos de Agent Vibes
rm -rf .claude/hooks/*vibes*
rm -rf .claude/commands/agent-vibes/
rm -rf .claude/audio/

# Eliminar Piper TTS
pipx uninstall piper-tts

# Eliminar modelos de voz
rm -rf ~/.claude/piper-voices/

# Eliminar archivos de configuración
rm .claude/tts-provider.txt
rm .claude/tts-voice.txt
rm .claude/agentvibes-muted 2>/dev/null
rm ~/.agentvibes-muted 2>/dev/null
```

---

## Problemas Comunes de Instalación

### Problema 1: `libespeak-ng.1.dylib` No Encontrado

**Síntoma**:
```
dyld[xxx]: Library not loaded: @rpath/libespeak-ng.1.dylib
```

**Solución**:
```bash
# Instalar espeak-ng
brew install espeak-ng

# Reinstalar Piper vía pipx (no el binario)
pipx uninstall piper-tts
pipx install piper-tts
```

### Problema 2: Advertencia de `flock` (Herramienta Opcional)

**Síntoma**:
```
⚠ flock - TTS queue locking
```

**Impacto**: Menor. TTS funciona sin `flock`, pero puede haber colisión de audio con mensajes rápidos.

**Solución** (opcional):
```bash
# flock está en util-linux, ya instalado
# Agregar al PATH si es necesario
export PATH="/opt/homebrew/opt/util-linux/bin:$PATH"
```

### Problema 3: El Instalador de Agent Vibes Se Cierra

**Síntoma**:
```
ExitPromptError: User force closed the prompt
```

**Causa**: El instalador interactivo requiere entrada del usuario (no se puede automatizar).

**Solución**: Ejecuta `npx agentvibes install` en una terminal interactiva (no vía script).

### Problema 4: Sin Audio Después de la Instalación

**Diagnóstico**:
```bash
# 1. Verificar estado de silenciamiento
ls .claude/agentvibes-muted ~/.agentvibes-muted

# 2. Verificar proveedor
cat .claude/tts-provider.txt

# 3. Probar Piper manualmente
echo "Test" | piper -m ~/.claude/piper-voices/fr_FR-tom-medium.onnx \
  --output-file /tmp/test.wav && afplay /tmp/test.wav
```

**Soluciones**: Consulta la [Guía de Solución de Problemas](./troubleshooting.md).

---

## Próximos Pasos

Después de la instalación:

1. **[Catálogo de Voces](./voice-catalog.md)** - Explora las 15 voces y elige tu favorita
2. **[README](./README.md)** - Aprende los comandos esenciales y casos de uso
3. **[Solución de Problemas](./troubleshooting.md)** - Resuelve problemas comunes
4. **[Ecosistema de IA](../../../guide/ai-ecosystem.md#47-voice-interfaces)** - TTS en el contexto más amplio de IA

---

## Recursos

- **GitHub de Agent Vibes**: https://github.com/paulpreibisch/AgentVibes
- **Repositorio de Voces Piper**: https://huggingface.co/rhasspy/piper-voices
- **Muestras de Voces Piper**: https://rhasspy.github.io/piper-samples/
- **Sitio Web de Agent Vibes**: https://agentvibes.org

---

*Guía de instalación mantenida por [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)*
*Última actualización: 2026-01-22 | Probado en: macOS Sequoia 24.6.0 (Apple Silicon)*
