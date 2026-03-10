---
title: "Agent Vibes - Catálogo Completo de Voces"
description: "Catálogo de referencia de voces TTS disponibles con calificaciones de calidad y soporte de idiomas"
tags: [reference, tts, integration]
---

# Agent Vibes - Catálogo Completo de Voces

**Total de Voces**: 15 instaladas + 50+ disponibles
**Idiomas**: Francés (4 modelos, 128 hablantes), Inglés (12 modelos)

---

## Voces en Francés (Voix Fran&ccedil;aises)

### Resumen

| ID de Voz | Género | Calidad | Hablantes | Tamaño | Recomendado |
|-----------|--------|---------|-----------|--------|-------------|
| **fr_FR-tom-medium** | Masculino | Media | 1 | 60MB | ⭐️⭐️⭐️⭐️⭐️ Mejor FR masculino |
| fr_FR-siwis-medium | Femenino | Media | 1 | 60MB | ⭐️⭐️⭐️⭐️ Clara, natural |
| fr_FR-upmc-medium | Neutro | Media | 1 | 73MB | ⭐️⭐️⭐️ Multipropósito |
| **fr_FR-mls-medium** | Mixto | Media | **124** | 73MB | ⭐️⭐️⭐️⭐️⭐️ Máxima variedad |

---

### fr_FR-tom-medium ⭐️⭐️⭐️⭐️⭐️

**Género**: Masculino
**Calidad**: Media
**Carácter**: Profesional, pronunciación clara, acento neutro
**Mejor Para**: Documentación técnica, revisiones de código, contexto profesional
**Latencia**: ~200ms

**Uso**:
```bash
# En Claude Code
/agent-vibes:switch fr_FR-tom-medium

# Prueba manual
echo "Bonjour, je m'appelle Tom. Je suis une voix synthétique française." | \
  piper -m ~/.claude/piper-voices/fr_FR-tom-medium.onnx \
  --output-file /tmp/tom.wav && afplay /tmp/tom.wav
```

**Muestra de Audio**: Escucha en https://rhasspy.github.io/piper-samples/ (buscar "fr_FR tom")

---

### fr_FR-siwis-medium ⭐️⭐️⭐️⭐️

**Género**: Femenino
**Calidad**: Media
**Carácter**: Cálida, natural, ligero acento suizo
**Mejor Para**: Tutoriales, contenido educativo, interacciones amigables
**Latencia**: ~200ms

**Uso**:
```bash
# En Claude Code
/agent-vibes:switch fr_FR-siwis-medium

# Prueba manual
echo "Bonjour, je suis Siwis. J'ai une voix claire et agréable." | \
  piper -m ~/.claude/piper-voices/fr_FR-siwis-medium.onnx \
  --output-file /tmp/siwis.wav && afplay /tmp/siwis.wav
```

**Muestra de Audio**: https://rhasspy.github.io/piper-samples/ (buscar "fr_FR siwis")

---

### fr_FR-upmc-medium ⭐️⭐️⭐️

**Género**: Neutro (ligeramente femenino)
**Calidad**: Media
**Carácter**: Técnico, preciso, tono académico
**Mejor Para**: Contenido científico, análisis de datos, presentaciones formales
**Latencia**: ~220ms (modelo más grande)

**Uso**:
```bash
# En Claude Code
/agent-vibes:switch fr_FR-upmc-medium

# Prueba manual
echo "Analyse des données en cours. Résultats disponibles dans quelques instants." | \
  piper -m ~/.claude/piper-voices/fr_FR-upmc-medium.onnx \
  --output-file /tmp/upmc.wav && afplay /tmp/upmc.wav
```

**Muestra de Audio**: https://rhasspy.github.io/piper-samples/ (buscar "fr_FR upmc")

---

### fr_FR-mls-medium ⭐️⭐️⭐️⭐️⭐️ (Multi-Hablante)

**Género**: Mixto (49 femeninos, 75 masculinos)
**Calidad**: Media
**Hablantes**: **124 voces diferentes**
**Carácter**: Enorme variedad (jóvenes, mayores, acentos, tonos)
**Mejor Para**: Simulaciones de diálogo, variedad, voces de personajes
**Latencia**: ~200ms + selección de hablante

**Uso**:
```bash
# En Claude Code (usa hablante por defecto)
/agent-vibes:switch fr_FR-mls-medium

# Prueba manual con hablante específico (0-123)
echo "Je suis le speaker numéro 42" | \
  piper -m ~/.claude/piper-voices/fr_FR-mls-medium.onnx -s 42 \
  --output-file /tmp/mls-42.wav && afplay /tmp/mls-42.wav

# Probar múltiples hablantes
for speaker in {0..5}; do
  echo "Bonjour, speaker $speaker" | \
    piper -m ~/.claude/piper-voices/fr_FR-mls-medium.onnx -s $speaker \
    --output-file /tmp/mls-$speaker.wav
  afplay /tmp/mls-$speaker.wav
  sleep 1
done
```

**Selección de Hablantes**:
- `0-48`: Voces femeninas (49 en total)
- `49-123`: Voces masculinas (75 en total)

**Hablantes Recomendados**:
| ID de Hablante | Género | Carácter |
|----------------|--------|----------|
| 7 | Femenino | Joven, enérgica |
| 15 | Femenino | Madura, profesional |
| 23 | Femenino | Cálida, amigable |
| 55 | Masculino | Grave, con autoridad |
| 72 | Masculino | Clara, técnica |
| 99 | Masculino | Joven, casual |

**Muestras de Audio**: https://rhasspy.github.io/piper-samples/ (buscar "fr_FR mls")

---

## Voces en Inglés (Voix Anglaises)

### Resumen

| ID de Voz | Género | Calidad | Carácter | Recomendado |
|-----------|--------|---------|----------|-------------|
| **en_US-ryan-high** | Masculino | Alta | Profesional | ⭐️⭐️⭐️⭐️⭐️ Mejor EN |
| en_US-amy-medium | Femenino | Media | Cálida, natural | ⭐️⭐️⭐️⭐️ |
| en_US-lessac-medium | Masculino | Media | Con autoridad | ⭐️⭐️⭐️⭐️ |
| en_US-libritts-high | Mixto | Alta | Muy natural | ⭐️⭐️⭐️⭐️⭐️ |
| en_US-hfc_female-medium | Femenino | Media | Técnica | ⭐️⭐️⭐️ |
| en_US-bryce-medium | Masculino | Media | Joven, dinámico | ⭐️⭐️⭐️ |
| en_US-danny-low | Masculino | Baja | Rápida, eficiente | ⭐️⭐️ |
| en_US-kathleen-low | Femenino | Baja | Rápida, eficiente | ⭐️⭐️ |
| en_US-kusal-medium | Masculino | Media | Acento indio | ⭐️⭐️⭐️ |
| en_US-kristin-medium | Femenino | Media | Clara, neutra | ⭐️⭐️⭐️⭐️ |
| en_US-libritts_r-high | Mixto | Alta | Muy natural | ⭐️⭐️⭐️⭐️⭐️ |
| 16Speakers | Multi | Media | 16 diferentes | ⭐️⭐️⭐️⭐️ |

---

### en_US-ryan-high ⭐️⭐️⭐️⭐️⭐️

**Género**: Masculino
**Calidad**: Alta (mejor voz en inglés)
**Carácter**: Presentador de noticias profesional, pronunciación clara
**Mejor Para**: Presentaciones profesionales, documentación, revisiones de código
**Latencia**: ~400ms (modelo de alta calidad)

**Uso**:
```bash
/agent-vibes:switch en_US-ryan-high
```

---

### en_US-amy-medium ⭐️⭐️⭐️⭐️

**Género**: Femenino
**Calidad**: Media
**Carácter**: Cálida, amigable, conversacional
**Mejor Para**: Tutoriales, interacciones casuales, contenido educativo
**Latencia**: ~200ms

**Uso**:
```bash
/agent-vibes:switch en_US-amy-medium
```

---

### en_US-libritts-high ⭐️⭐️⭐️⭐️⭐️

**Género**: Mixto (multi-hablante)
**Calidad**: Alta
**Carácter**: Muy natural, expresiva
**Mejor Para**: Narración de audio de alta calidad
**Latencia**: ~400ms

**Uso**:
```bash
/agent-vibes:switch en_US-libritts-high
```

---

### 16Speakers ⭐️⭐️⭐️⭐️ (Multi-Hablante Inglés)

**Género**: Mixto (8 femeninos, 8 masculinos)
**Calidad**: Media
**Hablantes**: 16 voces diferentes en inglés
**Carácter**: Variedad de edades, acentos, tonos
**Mejor Para**: Diálogos, variedad, narración de personajes
**Latencia**: ~200ms + selección de hablante

**Uso**:
```bash
# Hablante por defecto
/agent-vibes:switch 16Speakers

# Hablante específico (0-15)
echo "I am speaker number 5" | \
  piper -m ~/.claude/piper-voices/16Speakers.onnx -s 5 \
  --output-file /tmp/16sp-5.wav && afplay /tmp/16sp-5.wav
```

---

## Voces de Baja Calidad (Más Rápidas, Menor Calidad)

### Cuándo Usar Baja Calidad

- Optimización de batería (generación 50% más rápida)
- Aplicaciones sensibles a la latencia (requisito <150ms)
- Prototipado rápido o pruebas
- Notificaciones de fondo (la calidad importa menos)

### Modelos de Baja Calidad Disponibles

| ID de Voz | Género | Latencia | Calidad |
|-----------|--------|----------|---------|
| en_US-danny-low | Masculino | ~100ms | ⭐️⭐️ |
| en_US-kathleen-low | Femenino | ~100ms | ⭐️⭐️ |
| fr_FR-gilles-low | Masculino | ~100ms | ⭐️⭐️ |
| fr_FR-siwis-low | Femenino | ~100ms | ⭐️⭐️ |

**Descargar Voz de Baja Calidad**:
```bash
cd ~/.claude/piper-voices
curl -L -o fr_FR-gilles-low.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/gilles/low/fr_FR-gilles-low.onnx"
curl -L -o fr_FR-gilles-low.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/gilles/low/fr_FR-gilles-low.onnx.json"
```

---

## Voces de Alta Calidad (Más Lentas, Mejor Calidad)

### Cuándo Usar Alta Calidad

- Presentaciones profesionales
- Creación de contenido (videos, podcasts)
- Demos o exhibiciones públicas
- Cuando la latencia no es crítica

### Modelos de Alta Calidad Disponibles

| ID de Voz | Género | Latencia | Calidad |
|-----------|--------|----------|---------|
| en_US-ryan-high | Masculino | ~400ms | ⭐️⭐️⭐️⭐️⭐️ |
| en_US-libritts-high | Mixto | ~400ms | ⭐️⭐️⭐️⭐️⭐️ |
| en_US-libritts_r-high | Mixto | ~400ms | ⭐️⭐️⭐️⭐️⭐️ |
| fr_FR-siwis-high | Femenino | ~400ms | ⭐️⭐️⭐️⭐️⭐️ |

**Descargar Voz de Alta Calidad**:
```bash
cd ~/.claude/piper-voices
curl -L -o fr_FR-siwis-high.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/high/fr_FR-siwis-high.onnx"
curl -L -o fr_FR-siwis-high.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/fr/fr_FR/siwis/high/fr_FR-siwis-high.onnx.json"
```

---

## Idiomas Adicionales

Piper TTS soporta **más de 50 idiomas**. Descarga voces adicionales desde Hugging Face.

### Idiomas Populares Disponibles

| Idioma | Voces Disponibles | Repositorio |
|--------|-------------------|-------------|
| Español (es_ES) | 10+ voces | [Enlace](https://huggingface.co/rhasspy/piper-voices/tree/main/es/es_ES) |
| Alemán (de_DE) | 8+ voces | [Enlace](https://huggingface.co/rhasspy/piper-voices/tree/main/de/de_DE) |
| Italiano (it_IT) | 6+ voces | [Enlace](https://huggingface.co/rhasspy/piper-voices/tree/main/it/it_IT) |
| Portugués (pt_BR) | 5+ voces | [Enlace](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_BR) |
| Ruso (ru_RU) | 4+ voces | [Enlace](https://huggingface.co/rhasspy/piper-voices/tree/main/ru/ru_RU) |
| Chino (zh_CN) | 3+ voces | [Enlace](https://huggingface.co/rhasspy/piper-voices/tree/main/zh/zh_CN) |

### Ejemplo de Descarga de Voz en Español

```bash
cd ~/.claude/piper-voices

# Voz masculina en español (Davefx - alta calidad)
curl -L -o es_ES-davefx-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/es/es_ES/davefx/medium/es_ES-davefx-medium.onnx"
curl -L -o es_ES-davefx-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/es/es_ES/davefx/medium/es_ES-davefx-medium.onnx.json"

# Probar
echo "Hola, soy Claude y hablo español" | \
  piper -m es_ES-davefx-medium.onnx \
  --output-file /tmp/es.wav && afplay /tmp/es.wav
```

---

## Recomendaciones de Selección de Voz

### Por Caso de Uso

| Caso de Uso | Voz Recomendada | Razón |
|-------------|-----------------|-------|
| **Documentación Técnica** | fr_FR-tom-medium | Clara, profesional, tono técnico |
| **Revisiones de Código** | en_US-ryan-high | Con autoridad, pronunciación clara |
| **Tutoriales** | fr_FR-siwis-medium | Cálida, amigable, educativa |
| **Notificaciones de Fondo** | fr_FR-gilles-low | Rápida, eficiente, baja latencia |
| **Presentaciones Profesionales** | en_US-ryan-high | Mejor calidad, profesional |
| **Variedad/Diálogos** | fr_FR-mls-medium | 124 voces diferentes |
| **Optimización de Batería** | Cualquier voz "-low" | Generación 50% más rápida |

### Por Idioma

| Idioma Principal | Mejor Voz | Alternativa |
|------------------|-----------|-------------|
| **Francés** | fr_FR-tom-medium | fr_FR-mls-medium (variedad) |
| **Inglés** | en_US-ryan-high | en_US-libritts-high |
| **Español** | es_ES-davefx-medium | es_ES-carlfm-medium |
| **Alemán** | de_DE-thorsten-high | de_DE-kerstin-low |

---

## Herramienta de Comparación de Voces

Compara voces lado a lado:

```bash
# Crear script de comparación
cat > /tmp/compare-voices.sh << 'EOF'
#!/bin/bash
TEXT="$1"
VOICES=("fr_FR-tom-medium" "fr_FR-siwis-medium" "fr_FR-upmc-medium")

for voice in "${VOICES[@]}"; do
  echo "Probando $voice..."
  echo "$TEXT" | piper -m ~/.claude/piper-voices/${voice}.onnx \
    --output-file /tmp/${voice}.wav
  afplay /tmp/${voice}.wav
  sleep 2
done
EOF

chmod +x /tmp/compare-voices.sh

# Comparar voces
/tmp/compare-voices.sh "Bonjour, ceci est un test de comparaison"
```

---

## Recursos

- **Repositorio de Voces Piper**: https://huggingface.co/rhasspy/piper-voices
- **Muestras de Audio**: https://rhasspy.github.io/piper-samples/
- **Entrenamiento de Voces**: https://github.com/rhasspy/piper/blob/master/TRAINING.md
- **Voces Personalizadas**: https://community.rhasspy.org/c/piper/

---

*Catálogo de voces mantenido por [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)*
*Última actualización: 2026-01-22 | Piper TTS v1.3.0*
