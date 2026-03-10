---
name: validate-changes
description: Evaluar cambios en staging usando LLM-as-a-Judge antes de hacer commit
---

# Validar Cambios Antes de Hacer Commit

Evalúa los cambios en staging de git usando el agente output-evaluator para detectar problemas antes de hacer commit.

## Proceso

### Paso 1: Verificar Cambios en Staging

Ejecuta `git diff --cached --stat` para ver qué está en staging. Si no hay nada en staging, informa al usuario y finaliza.

### Paso 2: Obtener el Diff Completo

Ejecuta `git diff --cached` para obtener el diff completo de todos los cambios en staging.

### Paso 3: Invocar el Evaluador

Usa la herramienta Task para lanzar el agente `output-evaluator` con el diff:

```
Evaluate these staged changes for correctness, completeness, and safety.
Return a JSON verdict with scores and issues.

Changes:
[paste the git diff here]
```

### Paso 4: Analizar y Actuar según el Veredicto

Basándote en el resultado de la evaluación:

**Si es APPROVE:**
- Informa al usuario que los cambios pasaron la evaluación
- Muestra el resumen y las puntuaciones
- Pregunta si quiere proceder con el commit

**Si es NEEDS_REVIEW:**
- Muestra todos los problemas encontrados (agrupados por severidad)
- Muestra la sugerencia del evaluador
- Pregunta al usuario cómo proceder:
  - Corregir problemas y re-evaluar
  - Hacer commit de todas formas (reconociendo los riesgos)
  - Abortar

**Si es REJECT:**
- Indica claramente que los cambios fueron rechazados
- Muestra los problemas críticos que causaron el rechazo
- NO ofrezcas hacer commit de todas formas
- Sugiere correcciones específicas

### Paso 5: Commit (si se aprobó)

Si el usuario confirma, crea el commit usando el flujo estándar de commit.

## Ejemplos de Uso

```
/validate-changes
```

Salida:
```
Evaluando 3 archivos en staging...

VEREDICTO: NEEDS_REVIEW

Puntuaciones:
  Corrección:   8/10
  Completitud:  6/10
  Seguridad:    9/10

Problemas Encontrados:
  [MEDIUM] src/api/handler.ts:45
    Falta manejo de errores para fallas de red

  [LOW] src/utils/format.ts:12
    Considera agregar validación de entrada

Sugerencia: Agregar try-catch alrededor de la llamada fetch en handler.ts

¿Cómo te gustaría proceder?
  1. Corregir problemas y re-evaluar
  2. Hacer commit de todas formas (1 problema medio)
  3. Abortar
```

## Conciencia de Costos

Este comando invoca una evaluación LLM, que usa tokens de API:
- **Costo típico**: $0.01-0.05 por evaluación (usando Haiku)
- **Diffs más grandes**: Pueden costar más debido al mayor uso de tokens

## Cuándo Usarlo

- Después de cambios significativos de código antes de hacer commit
- Cuando trabajas en partes desconocidas del codebase
- Para cambios que afectan código sensible a seguridad
- Antes de hacer push a ramas compartidas

## Cuándo Omitirlo

- Cambios triviales (errores tipográficos, formato)
- Cambios solo de documentación
- Cuando ya revisaste manualmente a fondo
- Cuando estás iterando rápidamente en una rama de funcionalidad

## Integración con Git Hooks

Para evaluación automática en cada commit, consulta el hook `pre-commit-evaluator.sh`.
Este comando es la alternativa manual cuando quieres controlar cuándo se ejecuta la evaluación.
