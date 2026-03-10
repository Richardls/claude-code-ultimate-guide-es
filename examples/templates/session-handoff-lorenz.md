---
title: "Plantilla de Traspaso de Sesión"
description: "Plantilla estructurada de traspaso de contexto que se activa al 85% de uso de contexto para preservar la intención"
tags: [template, memory, workflows]
---

# Plantilla de Traspaso de Sesión

**Inspirado por**: [El enfoque de Ingeniería de Contexto de Robin Lorenz](https://www.linkedin.com/posts/robin-lorenz-54055412a_claudecode-contextengineering-aiengineering-activity-7425136701515251713) (Feb 2026)

**Propósito**: Traspaso estructurado para preservar la intención al acercarse a los límites de contexto. Se activa al **85% de uso de contexto** para prevenir la degradación de calidad por auto-compactación.

---

## Metadatos de Sesión

**Fecha**: AAAA-MM-DD
**Proyecto**: [Nombre del Proyecto]
**Disparador de Contexto**: X% (recomendado: 85%)
**ID de Sesión**: [Opcional - para referencia]

---

## Trabajo Completado

Lista todo el trabajo terminado en esta sesión con referencias de commits:

- **[Tarea 1]**: Descripción de lo que se logró
  - Commit: `abc123`
  - Archivos: `src/feature.ts`, `tests/feature.test.ts`

- **[Tarea 2]**: Otro elemento completado
  - Commit: `def456`
  - Archivos: `config/settings.json`

**Verificación de estado git**:
```bash
# Ejecutar antes del traspaso para capturar el estado
git status
git log -5 --oneline
```

---

## Tareas Pendientes

Tareas iniciadas pero no completadas, con porcentaje y bloqueos:

- **[Tarea 3]**: Descripción breve
  - **Progreso**: 80% completado
  - **Bloqueo**: Esperando clave de API / Necesidad de clarificar requisitos
  - **Siguiente acción**: [Paso siguiente específico]
  - **Archivos modificados**: `src/pending-feature.ts`

- **[Tarea 4]**: Otro elemento pendiente
  - **Progreso**: Fase de investigación (20%)
  - **Bloqueo**: Necesita decisión arquitectónica sobre X
  - **Siguiente acción**: Revisar opciones A vs B

---

## Bloqueos y Problemas

Bloqueos críticos que necesitan resolución antes de continuar:

1. **[Bloqueo 1]**: Descripción detallada de lo que está bloqueando el progreso
   - **Impacto**: Qué bloquea esto
   - **Solución temporal**: Solución temporal si existe
   - **Ruta de resolución**: Cómo desbloquear

2. **[Problema 1]**: Deuda técnica o bug descubierto
   - **Severidad**: Alta/Media/Baja
   - **Solución temporal**: Mitigación actual

---

## Siguientes Pasos

Elementos de acción priorizados para la siguiente sesión:

1. **[Alta Prioridad]**: Primera acción a tomar al retomar
2. **[Alta Prioridad]**: Segunda acción crítica
3. **[Media]**: Tarea de seguimiento después de las prioridades
4. **[Baja]**: Deseable o tarea exploratoria

**Inicio inmediato**: Al retomar, comienza con [archivo/tarea específica].

---

## Contexto Esencial

Información crítica que DEBE preservarse (decisiones, patrones, restricciones):

### Decisiones Arquitectónicas
- **Decisión 1**: Elegimos el enfoque X sobre Y porque [justificación]
- **Patrón establecido**: Todas las nuevas funcionalidades deben seguir [patrón]

### Restricciones Técnicas
- **Restricción 1**: No se puede usar la biblioteca X debido a [razón]
- **Restricción 2**: Se debe mantener compatibilidad con [sistema]

### Conocimiento del Dominio
- **Regla de negocio**: Regla importante descubierta durante la implementación
- **Caso límite**: [Escenario inusual] requiere [manejo especial]

### Dependencias
- **Externa**: Esperando a [equipo/servicio] por [dependencia]
- **Interna**: La funcionalidad X depende de completar Y

---

## Instrucciones de Reanudación

**Para la siguiente sesión**:

```bash
# Cargar este traspaso en una nueva sesión
cat claudedocs/handoffs/handoff-YYYY-MM-DD.md | claude -p

# O referenciar manualmente
claude
# Luego: "Continue from handoff document in claudedocs/handoffs/handoff-YYYY-MM-DD.md"
```

**Verificación de contexto**:
```bash
# Después de reanudar, verificar el estado del contexto
/status
```

**Si el contexto sigue alto (>70%)**: Considera dividir en sesiones enfocadas más pequeñas.

---

## Estadísticas de Sesión (Opcional)

- **Turnos**: ~X (acercándose al umbral de degradación en 15-25 turnos)
- **Uso de contexto**: X% (traspaso activado al 85%)
- **Duración**: X horas
- **Commits**: X commits enviados

---

## Por Qué Esta Plantilla

**Justificación basada en investigación**:

- **La auto-compactación degrada la calidad**: El rendimiento del LLM cae 50-70% en tareas complejas con contexto alto ([Investigación de Context Rot](https://research.trychroma.com/context-rot))
- **El traspaso manual preserva la intención**: La documentación estructurada captura "lo que importa" vs "versión degradada de todo"
- **El umbral del 85% previene la auto-compactación**: La auto-compactación se activa al ~75% (VS Code) o ~95% (CLI), así que el 85% proporciona margen de seguridad
- **Punto de quiebre lógico > compresión automática**: El consenso de la comunidad favorece `/compact` manual en puntos de quiebre

**Principio clave**: "Un traspaso te da una versión limpia de lo que importa" — Robin Lorenz

---

## Recursos Relacionados

- [Traspasos de Sesión (Guía Definitiva)](../../guide/ultimate-guide.md#session-handoffs)
- [Investigación de Auto-Compactación (Arquitectura)](../../guide/architecture.md#auto-compaction)
- [Patrón de Contexto Fresco (Guía Definitiva)](../../guide/ultimate-guide.md#fresh-context-pattern)
- [Post Original de Lorenz](https://www.linkedin.com/posts/robin-lorenz-54055412a_claudecode-contextengineering-aiengineering-activity-7425136701515251713)

---

**Versión de la plantilla**: 1.0
**Última actualización**: 2026-02-08
**Mantenimiento**: Actualizar conforme la investigación evolucione
