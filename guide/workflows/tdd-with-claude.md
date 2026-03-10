---
title: "TDD con Claude Code"
description: "Flujo de trabajo de Test-Driven Development con prompts explícitos para ciclos red-green-refactor"
tags: [workflow, tdd, testing]
---

# TDD con Claude Code

> **Confianza**: Tier 1 — Basado en mejores prácticas oficiales de Anthropic y amplia validación de la comunidad.

El Test-Driven Development con Claude requiere prompts explícitos. Claude naturalmente escribe la implementación primero y luego los tests. TDD requiere lo inverso.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [El Problema](#el-problema)
3. [Configuración](#configuración)
4. [El Ciclo Red-Green-Refactor](#el-ciclo-red-green-refactor)
5. [Integración con Funcionalidades de Claude Code](#integración-con-funcionalidades-de-claude-code)
6. [Anti-Patrones](#anti-patrones)
7. [Patrones Avanzados](#patrones-avanzados)
8. [Ver También](#ver-también)

---

## TL;DR

```
Red → Green → Refactor

Pero DEBES indicarle a Claude explícitamente:
"Escribe un test que FALLE para [funcionalidad]. NO escribas la implementación todavía."
```

---

## El Problema

Sin instrucciones explícitas, Claude:
1. Escribe el código de implementación
2. Luego escribe tests que pasan contra esa implementación

Esto anula el propósito del TDD: los tests deben guiar el diseño, no validar código existente.

---

## Configuración

### Configuración de CLAUDE.md

Agrega a tu CLAUDE.md del proyecto:

```markdown
## Convenciones de Testing

### Flujo de Trabajo TDD
- Siempre escribir tests que fallen ANTES de la implementación
- Usar el patrón AAA: Arrange-Act-Assert
- Una aserción por test cuando sea posible
- Los nombres de tests describen comportamiento: "should_return_empty_when_no_items"

### Reglas Test-First
- Cuando pido una funcionalidad, escribe los tests primero
- Los tests deben FALLAR inicialmente (no existe implementación)
- Solo después de escribir los tests, implementa el código mínimo para que pasen
```

### Hook para Ejecutar Tests Automáticamente (Opcional)

Crea `.claude/hooks/test-on-save.sh`:

```bash
#!/bin/bash
# Auto-ejecutar tests cuando cambian archivos de test
if [[ "$1" == *test* ]] || [[ "$1" == *spec* ]]; then
  npm test --watchAll=false 2>&1 | head -20
fi
```

---

## El Ciclo Red-Green-Refactor

### Fase 1: Red (Escribir Test que Falle)

**Prompt**:
```
Escribe un test que falle para [descripción de la funcionalidad].
NO escribas la implementación todavía.
El test debe fallar porque la función/método no existe.
```

**Ejemplo**:
```
Escribe un test que falle para una función que calcule el precio total
de los artículos en un carrito, aplicando un 10% de descuento si el total
supera $100.
NO implementes la función todavía.
```

**Comportamiento esperado de Claude**:
- Crea un archivo de test con casos de prueba
- Los tests hacen referencia a una función que no existe
- Ejecutar los tests fallaría con "function not defined" o similar

**Verificación**:
```bash
npm test  # Debería fallar con "calculateCartTotal is not defined"
```

### Fase 2: Green (Implementación Mínima)

**Prompt**:
```
Ahora implementa el código mínimo para que estos tests pasen.
Solo escribe el código suficiente para pasar los tests actuales, nada más.
```

**Comportamiento esperado de Claude**:
- Crea el archivo de implementación
- Escribe código mínimo para satisfacer los tests
- Evita sobre-ingeniería

**Verificación**:
```bash
npm test  # Debería pasar
```

### Fase 3: Refactor (Limpieza)

**Prompt**:
```
Refactoriza la implementación para mejorar la calidad del código.
Los tests deben seguir en verde después del refactoreo.
Enfócate en: [legibilidad / rendimiento / eliminar duplicación]
```

**Comportamiento esperado de Claude**:
- Mejora el código sin cambiar el comportamiento
- Ejecuta los tests para verificar que siguen pasando
- Documenta cualquier cambio significativo

---

## Integración con Funcionalidades de Claude Code

### Con TodoWrite

Registra las fases de TDD en tu lista de tareas:

```
Usuario: "Implementa autenticación de usuarios con TDD"

Claude crea tareas:
- [ ] RED: Escribir tests que fallen para login
- [ ] GREEN: Implementar login para que pasen los tests
- [ ] REFACTOR: Limpiar la implementación de login
- [ ] RED: Escribir tests que fallen para logout
- [ ] GREEN: Implementar logout
- [ ] REFACTOR: Limpiar
```

### Con Plan Mode

Usa planificación para la estrategia de tests:

```
[Presiona Shift+Tab para entrar en Plan Mode]

Necesito implementar un carrito de compras con TDD.
Planifica los casos de prueba antes de empezar a escribir código.
```

Claude explorará el codebase en modo solo lectura, luego propondrá un plan de tests antes de cualquier implementación.

### Con Hooks

Ejecuta tests automáticamente después de ediciones usando un hook PostToolUse:

```json
// En .claude/settings.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": "npm test --watchAll=false 2>&1 | head -20"
      }
    ]
  }
}
```

### Con Sub-Agentes

Delega la escritura de tests a un agente enfocado en alcance:

```
Usa el agente test-writer para crear tests completos para
la clase UserService, cubriendo todos los casos límite.
Luego implementaré para que pasen esos tests.
```

---

## Anti-Patrones

### Qué NO hacer

| Anti-Patrón | Por Qué Está Mal | Enfoque Correcto |
|-------------|-------------------|------------------|
| "Escribe tests para esta funcionalidad" | Claude implementa primero | "Escribe tests que FALLEN y que aún no existan" |
| "Agrega tests e implementación" | Pierde el beneficio test-first | Separa en dos prompts |
| "Asegúrate de que los tests pasen" | Incentiva implementación primero | "Escribe tests, luego implementa mínimamente" |
| Saltarse la fase de refactor | Acumula deuda técnica | Siempre refactoriza después del green |
| Múltiples funcionalidades a la vez | Pierde el enfoque | Una funcionalidad por ciclo TDD |

### Errores Comunes

**Error**: Pedir a Claude que "pruebe" código existente.
```
# Incorrecto
"Escribe tests para la función calculateTotal existente"

# Correcto
"Escribe tests para el comportamiento de calculateTotal, asumiendo que la función no existe.
Luego verificaremos que la implementación existente pase."
```

**Error**: Combinar las fases red y green.
```
# Incorrecto
"Implementa calculateTotal con tests"

# Correcto
"Escribe tests que fallen para calculateTotal. Detente ahí."
[Después de escribir los tests]
"Ahora implementa para que pasen esos tests."
```

---

## Patrones Avanzados

### Testing Basado en Propiedades

```
Escribe tests basados en propiedades para la función sort.
Propiedades a probar:
- La longitud del output es igual a la longitud del input
- Todos los elementos del input existen en el output
- El output está ordenado
Usa fast-check o una librería similar.
```

### Mutation Testing

```
Después de que los tests pasen, ejecuta mutation testing para encontrar puntos débiles.
Identifica tests que no capturan mutaciones.
```

### TDD con Código Legado

```
Necesito refactorizar legacyFunction.
Primero, escribe tests de caracterización que capturen el comportamiento actual.
Luego refactorizaremos con confianza.
```

---

## Ejemplo de Sesión

### Solicitud del Usuario
```
Implementa un servicio de acortamiento de URLs con TDD.
```

### Fase 1: Red
```
Usemos TDD. Primero, escribe tests que fallen para:
1. Acortar una URL retorna un código corto
2. Recuperar un código corto retorna la URL original
3. URLs inválidas son rechazadas
4. Links expirados retornan error

NO implementes nada todavía.
```

### Fase 2: Green
```
Los tests están escritos y fallando. Ahora implementa el código mínimo
para que pasen. Usa un almacenamiento en memoria por ahora.
```

### Fase 3: Refactor
```
Los tests pasan. Ahora refactoriza:
- Extrae la validación de URLs a una función separada
- Agrega tipos de error apropiados
- Mejora los nombres de variables

Ejecuta los tests después de cada cambio para asegurar que sigan en verde.
```

---

## Ver También

- [../methodologies.md](../methodologies.md) — Referencia completa de metodologías
- [Ciclos de Retroalimentación Rápidos](../ultimate-guide.md) — Sección 9.5
- [examples/skills/tdd-workflow.md](../../examples/skills/tdd-workflow.md) — Template de skill TDD
- [Mejores Prácticas de Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices)
- [task-management.md](./task-management.md) — Registra ciclos TDD entre sesiones con Tasks API
