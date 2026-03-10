---
name: sync
description: Verificar estado de sincronización guía/landing
---

# Verificación de Sincronización

Ejecuta una verificación completa de sincronización entre el repositorio de la guía y el sitio landing.

## Qué verificar

Ejecuta `./scripts/check-landing-sync.sh` y muestra los resultados con formato mejorado.

## Formato de salida

```
🔄 Verificación de Sincronización Guía ↔ Landing

═══════════════════════════════════════════════════════════

1️⃣ Versión de la Guía
   Guía:    3.9.11
   Landing: 3.9.11
   Estado:  ✅ Sincronizado

2️⃣ Cantidad de Templates
   Archivos de la Guía: 65
   Landing (index):     65
   Landing (examples):  65
   Estado:  ✅ Sincronizado

3️⃣ Preguntas del Quiz
   Fuente (JSON):       227
   Landing (index):     227
   Landing (quiz):      227
   Estado:  ✅ Sincronizado

4️⃣ Líneas de la Guía
   Conteo Real:         11,560
   Landing Mostrado:    11,000+ (aproximado)
   Estado:  ✅ Dentro de Tolerancia

5️⃣ Versión de Claude Code
   Releases YAML:       v2.1.14
   Badge del Landing:   v2.1.14
   Estado:  ✅ Sincronizado

═══════════════════════════════════════════════════════════

✅ Todos los Componentes Sincronizados

No se requiere acción. La guía y el sitio landing están sincronizados.
```

## Si se detectan discrepancias

```
🔄 Verificación de Sincronización Guía ↔ Landing

═══════════════════════════════════════════════════════════

1️⃣ Versión de la Guía
   [... como arriba ...]

2️⃣ Cantidad de Templates
   Archivos de la Guía: 65
   Landing (index):     63
   Landing (examples):  65
   Estado:  ⚠️ DISCREPANCIA

3️⃣ Preguntas del Quiz
   [... etc ...]

═══════════════════════════════════════════════════════════

❌ Problemas de Sincronización Detectados (1 problema)

Problemas a corregir:

1. Discrepancia en Cantidad de Templates
   Ubicación: claude-code-ultimate-guide-landing/index.html
   Actual:    63
   Esperado:  65
   Acción:    Actualizar badge y meta tags con el conteo correcto

Correcciones rápidas:
   # Actualizar conteo de templates del landing
   cd /Users/florianbruniaux/Sites/perso/claude-code-ultimate-guide-landing
   # Editar index.html líneas: 6, 9, 188, 204, 455
   # Cambiar "63 templates" → "65 templates"
   git add index.html
   git commit -m "fix: sync templates count (63 → 65)"
   git push

Recomendado:
   Ejecuta /update-infos-release para automatizar la sincronización
```

## Implementación

1. Ejecutar el script de verificación de sincronización
2. Capturar la salida y parsear los códigos de estado
3. Formatear los resultados con una jerarquía visual clara
4. Si se detectan problemas:
   - Listar cada discrepancia
   - Proporcionar ubicaciones de archivos
   - Sugerir correcciones exactas
   - Recomendar comandos de automatización
5. Codificar por colores los indicadores de estado
6. Agregar pasos siguientes accionables

## Comandos relacionados

- `/update-infos-release` - Sincronización automatizada + gestión de versiones
- `/version` - Ver versiones actuales
- `/changelog` - Ver entradas recientes del CHANGELOG
