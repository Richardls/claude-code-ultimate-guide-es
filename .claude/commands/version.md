---
name: version
description: Mostrar versiones actuales de la guía y Claude Code
---

# Información de Versión

Muestra la información de versión actual de la guía y la versión rastreada de Claude Code.

## Qué mostrar

```
Claude Code Ultimate Guide
├─ Versión de la Guía:       X.Y.Z (del archivo VERSION)
├─ Claude Code Rastreado:    vA.B.C (de claude-code-releases.yaml)
├─ Última Actualización CC:  YYYY-MM-DD
├─ Templates:                N archivos
├─ Preguntas del Quiz:       N preguntas
├─ Líneas de la Guía:        ~N líneas
└─ Landing Sincronizado:     ✅ Sí / ❌ No

Actualizaciones Recientes de la Guía:
- [Fecha]: Versión X.Y.Z-1 → X.Y.Z (motivo)
- [Fecha]: Versión X.Y.Z-2 → X.Y.Z-1 (motivo)
- [Fecha]: Versión X.Y.Z-3 → X.Y.Z-2 (motivo)

Releases Recientes de Claude Code:
- vA.B.C (YYYY-MM-DD): [2-3 puntos destacados]
- vA.B.C-1 (YYYY-MM-DD): [2-3 puntos destacados]
- vA.B.C-2 (YYYY-MM-DD): [2-3 puntos destacados]
```

## Archivos a leer

1. `VERSION` - Versión de la guía
2. `machine-readable/claude-code-releases.yaml` - Versión + fecha de CC
3. `CHANGELOG.md` - Últimas 3 actualizaciones de la guía
4. `machine-readable/claude-code-releases.yaml` - Últimas 3 releases de CC
5. Ejecutar `find examples/ -type f ! -name README.md ! -name index.html | wc -l` - Conteo de templates
6. Ejecutar `jq '. | length' questions.json` - Conteo del quiz
7. Ejecutar `wc -l guide/ultimate-guide.md | awk '{print $1}'` - Líneas de la guía
8. Ejecutar `./scripts/check-landing-sync.sh` - Estado de sincronización

## Formato de salida

Usa un formato limpio y legible con emojis para claridad visual:

```
📊 Claude Code Ultimate Guide - Info de Versión

📦 Versión de la Guía: 3.9.11
🔧 Claude Code: v2.1.14 (2026-01-21)

📈 Estadísticas de Contenido:
   • Templates:           65 archivos
   • Preguntas del Quiz:  227 preguntas
   • Líneas de la Guía:   ~11,560 líneas

🔄 Sincronización del Landing: ✅ Sincronizado

📝 Actualizaciones Recientes de la Guía:
   • 2026-01-20 - v3.9.10 → v3.9.11: Production Safety Rules
   • 2026-01-19 - v3.9.9 → v3.9.10: DevOps & SRE Guide (FIRE)
   • 2026-01-18 - v3.9.8 → v3.9.9: Mejoras de documentación

🚀 Releases Recientes de Claude Code:
   • v2.1.14 (2026-01-21)
     - History-based autocomplete in bash mode
     - Plugin search and SHA pinning
     - Context window + memory fixes

   • v2.1.12 (2026-01-18)
     - Message rendering bugfix

   • v2.1.11 (2026-01-17)
     - MCP connection optimization
```

## Implementación

1. Leer todos los archivos requeridos
2. Ejecutar comandos de shell para los conteos
3. Parsear el YAML para las releases de CC
4. Parsear el CHANGELOG para las actualizaciones de la guía
5. Formatear la salida con alineación adecuada
6. Mostrar con una jerarquía visual clara
