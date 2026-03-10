---
name: changelog
description: Ver entradas recientes del CHANGELOG
argument-hint: "[count]"
---

# Visor de CHANGELOG

Muestra las entradas recientes de CHANGELOG.md con un límite opcional de cantidad.

## Uso

```
/changelog       # Mostrar las últimas 5 entradas (predeterminado)
/changelog 10    # Mostrar las últimas 10 entradas
/changelog all   # Mostrar todas las entradas
```

## Qué mostrar

Lee `CHANGELOG.md` y extrae las últimas N entradas de versión con:
- Número de versión
- Fecha de publicación
- Todas las secciones (Added, Changed, Fixed, etc.)
- Contenido completo por sección

## Formato de salida

```
📋 Entradas Recientes del CHANGELOG

═══════════════════════════════════════════════════════════

## [3.9.11] - 2026-01-20

### Added
- Production Safety Rules (Section 14.3)
  - Critical safety practices for production deployments
  - Rollback procedures and monitoring guidelines

### Documentation
- Enhanced deployment workflow documentation
- Added safety checklist templates

═══════════════════════════════════════════════════════════

## [3.9.10] - 2026-01-19

### Added
- DevOps & SRE Guide with FIRE Framework
  - Fault tolerance patterns
  - Incident response protocols
  - Recovery procedures
  - Escalation guidelines

### Documentation
- New Section 9.18: DevOps & SRE Practices
- 45+ operational best practices

═══════════════════════════════════════════════════════════

[... más entradas ...]

───────────────────────────────────────────────────────────
Mostrando 5 de N entradas en total
Usa /changelog 10 para más, o /changelog all para el historial completo
```

## Implementación

1. Leer CHANGELOG.md
2. Parsear las entradas usando regex: `## \[(\d+\.\d+\.\d+)\] - (\d{4}-\d{2}-\d{2})`
3. Extraer el contenido entre encabezados de versión
4. Limitar a N entradas (predeterminado 5)
5. Formatear con separadores claros
6. Agregar pie de página con el total

## Manejo especial

- Omitir la sección `[Unreleased]` si está presente al inicio
- Manejar fechas faltantes de forma elegante
- Preservar el formato markdown en las descripciones
- Mostrar la jerarquía de secciones (###, viñetas)
