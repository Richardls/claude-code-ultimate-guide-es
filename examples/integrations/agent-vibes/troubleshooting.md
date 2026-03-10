---
title: "Agent Vibes - Guía de Solución de Problemas"
description: "Pasos de diagnóstico y soluciones para problemas comunes de Agent Vibes TTS"
tags: [guide, tts, debugging, integration]
---

# Agent Vibes - Guía de Solución de Problemas

**Problemas Comunes**: 7 escenarios con soluciones paso a paso
**Herramientas de Diagnóstico**: Comandos y scripts para identificación de problemas

---

## Problema 1: Sin Salida de Audio

### Síntoma
```
Claude responde pero no se reproduce audio TTS
```

### Pasos de Diagnóstico

```bash
# 1. Verificar si está silenciado
ls -la .claude/agentvibes-muted ~/.agentvibes-muted
# Si el archivo existe → TTS está silenciado

# 2. Verificar configuración del proveedor
cat .claude/tts-provider.txt
# Esperado: "piper" o "macos"

# 3. Verificar configuración de voz
cat .claude/tts-voice.txt
# Esperado: nombre de voz como "fr_FR-tom-medium"

# 4. Probar Piper directamente
echo "Test audio" | piper -m ~/.claude/piper-voices/fr_FR-tom-medium.onnx \
  --output-file /tmp/test.wav && afplay /tmp/test.wav
```

### Soluciones

**Si está silenciado**:
```bash
# Activar sonido
rm .claude/agentvibes-muted
rm ~/.agentvibes-muted 2>/dev/null

# O en Claude Code
/agent-vibes:unmute
```

**Si el proveedor está mal configurado**:
```bash
# Establecer Piper como proveedor
echo "piper" > .claude/tts-provider.txt

# Verificar
cat .claude/tts-provider.txt
```

**Si falta la voz**:
```bash
# Descargar voz faltante
cd ~/.claude/piper-voices
curl -L -o fr_FR-tom-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/tom/medium/fr_FR-tom-medium.onnx"
curl -L -o fr_FR-tom-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/tom/medium/fr_FR-tom-medium.onnx.json"
```

**Si el comando Piper falla**:
```bash
# Reinstalar Piper vía pipx
pipx uninstall piper-tts
pipx install piper-tts

# Verificar
piper --help
```

---

## Problema 2: libespeak-ng.1.dylib No Encontrado

### Síntoma
```
dyld[xxx]: Library not loaded: @rpath/libespeak-ng.1.dylib
  Referenced from: /Users/.../piper
  Reason: tried: '/usr/local/lib/libespeak-ng.1.dylib' (no such file)
```

### Causa Raíz
El binario de Piper requiere la biblioteca `espeak-ng` que no está instalada.

### Solución

```bash
# Instalar espeak-ng
brew install espeak-ng

# Verificar instalación
espeak-ng --version
# Esperado: eSpeak NG text-to-speech: 1.52.0

# Encontrar ubicación de la biblioteca
find /opt/homebrew -name "libespeak-ng*.dylib"
# Esperado: /opt/homebrew/lib/libespeak-ng.1.dylib

# Si Piper aún falla, reinstalar vía pipx (no el binario)
pipx uninstall piper-tts 2>/dev/null
pipx install piper-tts

# Probar de nuevo
piper --help
```

### Prevención
Siempre instala `espeak-ng` **antes** de instalar Piper TTS.

---

## Problema 3: La Voz Suena Robótica o de Baja Calidad

### Síntoma
```
El audio se reproduce pero la calidad de voz es pobre, robótica, antinatural
```

### Diagnóstico

```bash
# Verificar qué modelo de voz está cargado
cat .claude/tts-voice.txt

# Verificar nivel de calidad de la voz
ls -lh ~/.claude/piper-voices/*.onnx | grep $(cat .claude/tts-voice.txt)
# Baja calidad: ~20-30MB
# Media calidad: ~50-70MB
# Alta calidad: ~100-150MB
```

### Soluciones

**Actualizar a modelo de alta calidad**:
```bash
# Descargar voz francesa de alta calidad
cd ~/.claude/piper-voices
curl -L -o fr_FR-siwis-high.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/high/fr_FR-siwis-high.onnx"
curl -L -o fr_FR-siwis-high.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/high/fr_FR-siwis-high.onnx.json"

# Cambiar a voz de alta calidad
/agent-vibes:switch fr_FR-siwis-high
```

**Alternativa: Probar una voz diferente**:
```bash
# Probar múltiples voces para encontrar la preferida
/agent-vibes:preview

# O probar manualmente
for voice in fr_FR-tom-medium fr_FR-siwis-medium fr_FR-upmc-medium; do
  echo "Test voix $voice" | \
    piper -m ~/.claude/piper-voices/${voice}.onnx \
    --output-file /tmp/${voice}.wav
  afplay /tmp/${voice}.wav
  sleep 2
done
```

**Comparación de Calidad**:
| Calidad | Tamaño | Latencia | Naturalidad |
|---------|--------|----------|-------------|
| Baja | ~25MB | ~100ms | ⭐️⭐️ |
| Media | ~60MB | ~200ms | ⭐️⭐️⭐️⭐️ |
| Alta | ~120MB | ~400ms | ⭐️⭐️⭐️⭐️⭐️ |

---

## Problema 4: Alta Latencia (>500ms)

### Síntoma
```
Retraso notable entre la respuesta de Claude y la reproducción de audio
```

### Diagnóstico

```bash
# Medir tiempo de generación de audio
time (echo "Test rapide" | \
  piper -m ~/.claude/piper-voices/fr_FR-tom-medium.onnx \
  --output-file /tmp/test.wav > /dev/null 2>&1)
# Esperado: ~0.2s para calidad media

# Verificar si los efectos están habilitados
cat .claude/config/audio-effects.cfg 2>/dev/null
# Buscar REVERB_ENABLED=true, ECHO_ENABLED=true

# Verificar si la música de fondo está habilitada
cat .claude/config/background-music.cfg 2>/dev/null
# Buscar ENABLED=true
```

### Soluciones

**Cambiar a voz de baja calidad** (50% más rápido):
```bash
cd ~/.claude/piper-voices
curl -L -o fr_FR-gilles-low.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/gilles/low/fr_FR-gilles-low.onnx"
curl -L -o fr_FR-gilles-low.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/gilles/low/fr_FR-gilles-low.onnx.json"

/agent-vibes:switch fr_FR-gilles-low
```

**Deshabilitar efectos de audio**:
```bash
# En Claude Code
/agent-vibes:effects off

# O manualmente
echo "REVERB_ENABLED=false" > .claude/config/audio-effects.cfg
echo "ECHO_ENABLED=false" >> .claude/config/audio-effects.cfg
```

**Deshabilitar música de fondo**:
```bash
# En Claude Code
/agent-vibes:background-music off

# O manualmente
echo "ENABLED=false" > .claude/config/background-music.cfg
```

**Cambiar a macOS Say** (instantáneo, menor calidad):
```bash
/agent-vibes:provider switch macos
```

**Comparación de Rendimiento**:
| Configuración | Latencia | Calidad |
|---------------|----------|---------|
| Piper High + Efectos + Música | ~500ms | ⭐️⭐️⭐️⭐️⭐️ |
| Piper Medium + Efectos | ~280ms | ⭐️⭐️⭐️⭐️ |
| Piper Medium (sin efectos) | ~200ms | ⭐️⭐️⭐️⭐️ |
| Piper Low (sin efectos) | ~100ms | ⭐️⭐️ |
| macOS Say | ~50ms | ⭐️⭐️⭐️ |

---

## Problema 5: Los Comandos de Agent Vibes Saturan la Paleta

### Síntoma
```
34 comandos /agent-vibes:* saturan la paleta de comandos de Claude Code
```

### Solución

```bash
# Ocultar todos los comandos de Agent Vibes
/agent-vibes:hide

# Los comandos siguen funcionando, solo están ocultos del autocompletado

# Mostrarlos de nuevo si los necesitas
/agent-vibes:show
```

### Alternativa: Eliminar Agent Vibes Completamente

```bash
npx agentvibes uninstall --yes
```

---

## Problema 6: El Audio Se Reproduce Múltiples Veces (Eco/Repetición)

### Síntoma
```
El mismo audio se reproduce 2-3 veces en sucesión rápida
```

### Causa Raíz
`flock` (bloqueo de archivos) no disponible, causando condición de carrera con mensajes rápidos.

### Diagnóstico

```bash
# Verificar si flock está disponible
which flock || /opt/homebrew/opt/util-linux/bin/flock --version
```

### Solución

```bash
# Instalar util-linux (contiene flock)
brew install util-linux

# Agregar flock al PATH (opcional)
echo 'export PATH="/opt/homebrew/opt/util-linux/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Verificar
flock --version
```

### Solución Alternativa (si flock no está disponible)
```bash
# Reducir verbosidad para minimizar mensajes rápidos
/agent-vibes:verbosity low
```

---

## Problema 7: La Instalación Se Cuelga o Se Cierra

### Síntoma
```
npx agentvibes install se cierra con:
ExitPromptError: User force closed the prompt
```

### Causa Raíz
El instalador interactivo requiere entrada de terminal, no se puede automatizar.

### Solución

```bash
# Asegúrate de estar en una terminal interactiva (no un script)
# Ejecuta directamente en la terminal, no vía automatización

npx agentvibes install

# Si sigue fallando, intenta sin caché
npx --yes agentvibes@latest install
```

### Alternativa: Instalación Manual

```bash
# Si el instalador falla repetidamente, instala componentes manualmente

# 1. Instalar Piper TTS
pipx install piper-tts

# 2. Descargar voces
mkdir -p ~/.claude/piper-voices
cd ~/.claude/piper-voices
# ... descargar voces manualmente (ver voice-catalog.md)

# 3. Crear archivos de configuración
echo "piper" > .claude/tts-provider.txt
echo "fr_FR-tom-medium" > .claude/tts-voice.txt

# 4. Descargar scripts de Agent Vibes
# (Contactar al mantenedor o extraer del paquete npm)
```

---

## Script de Diagnóstico

Crea un script de diagnóstico completo:

```bash
cat > /tmp/agent-vibes-diagnostic.sh << 'EOF'
#!/bin/bash
echo "=== Diagnóstico de Agent Vibes ==="
echo ""

echo "1. Dependencias del Sistema"
command -v /opt/homebrew/bin/bash && echo "  ✓ Bash 5.x" || echo "  ✗ Bash 5.x faltante"
command -v sox && echo "  ✓ sox" || echo "  ✗ sox faltante"
command -v ffmpeg && echo "  ✓ ffmpeg" || echo "  ✗ ffmpeg faltante"
command -v espeak-ng && echo "  ✓ espeak-ng" || echo "  ✗ espeak-ng faltante"
command -v piper && echo "  ✓ piper" || echo "  ✗ piper faltante"
echo ""

echo "2. Archivos de Configuración"
test -f .claude/tts-provider.txt && echo "  ✓ Proveedor: $(cat .claude/tts-provider.txt)" || echo "  ✗ Proveedor no configurado"
test -f .claude/tts-voice.txt && echo "  ✓ Voz: $(cat .claude/tts-voice.txt)" || echo "  ✗ Voz no configurada"
test -f .claude/hooks/play-tts.sh && echo "  ✓ Hook TTS instalado" || echo "  ✗ Hook TTS faltante"
echo ""

echo "3. Estado de Silenciamiento"
test -f .claude/agentvibes-muted && echo "  ⚠ Proyecto silenciado" || echo "  ✓ Proyecto con sonido"
test -f ~/.agentvibes-muted && echo "  ⚠ Global silenciado" || echo "  ✓ Global con sonido"
echo ""

echo "4. Modelos de Voz"
echo "  Voces instaladas: $(ls ~/.claude/piper-voices/*.onnx 2>/dev/null | wc -l)"
ls ~/.claude/piper-voices/*.onnx 2>/dev/null | sed 's|.*/||' | sed 's|.onnx||' | sed 's/^/    - /'
echo ""

echo "5. Prueba de Audio"
if command -v piper > /dev/null 2>&1; then
  echo "Test" | piper -m ~/.claude/piper-voices/$(cat .claude/tts-voice.txt).onnx \
    --output-file /tmp/diagnostic-test.wav 2>&1 | grep -q "error" && \
    echo "  ✗ Generación de audio falló" || echo "  ✓ Generación de audio exitosa"
  afplay /tmp/diagnostic-test.wav 2>/dev/null && echo "  ✓ Reproducción de audio exitosa" || echo "  ✗ Reproducción de audio falló"
else
  echo "  ✗ Piper no instalado, omitiendo prueba"
fi
echo ""

echo "=== Fin del Diagnóstico ==="
EOF

chmod +x /tmp/agent-vibes-diagnostic.sh

# Ejecutar diagnóstico
/tmp/agent-vibes-diagnostic.sh
```

---

## Obtener Ayuda

Si los problemas persisten:

1. **Ejecuta el script de diagnóstico** (arriba) y comparte la salida
2. **Revisa los Issues de GitHub de Agent Vibes**: https://github.com/paulpreibisch/AgentVibes/issues
3. **Revisa la Guía de Claude Code**: [Ecosistema de IA](../../../guide/ai-ecosystem.md)
4. **Revisa los logs**: `tail -f ~/.claude/tts-debug.log` (si existe)

---

## Limitaciones Conocidas

| Limitación | Impacto | Solución Alternativa |
|------------|---------|----------------------|
| Bash 3.2 (valor por defecto de macOS) | Los scripts fallan | Instalar Bash 5.x vía Homebrew |
| Sin soporte para Windows | No se ejecuta de forma nativa | Usar WSL2 o macOS |
| flock opcional | El audio puede superponerse | Instalar util-linux o reducir verbosidad |
| Archivos de voz grandes | ~1GB de espacio en disco | Eliminar voces no usadas |
| Latencia con alta calidad | ~400ms de retraso | Usar calidad media o baja |

---

*Guía de solución de problemas mantenida por [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)*
*Última actualización: 2026-01-22 | Agent Vibes v3.0.0*
