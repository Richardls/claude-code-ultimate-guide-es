---
name: learn-teach
description: "Explicación paso a paso de un concepto con profundidad progresiva"
---

# Enséñame

Explicación paso a paso de un concepto con profundidad progresiva.

## Uso

```
/learn:teach React hooks         # Aprender sobre React hooks
/learn:teach async/await         # Entender patrones async
/learn:teach SOLID principles    # Aprender principios de diseño
/learn:teach --deep SQL joins    # Explicación en profundidad
```

## Instrucciones

1. Comienza con una **definición en una oración** del concepto
2. Explica **por qué importa** (problema del mundo real que resuelve)
3. Muestra un **ejemplo mínimo** (código más simple posible)
4. Desglosa **cada parte** del ejemplo con comentarios
5. Muestra un **ejemplo práctico** (caso de uso del mundo real)
6. Destaca **errores comunes** que cometen los principiantes
7. Sugiere **próximos conceptos** para aprender

## Formato de Respuesta

```markdown
## [Nombre del Concepto]

**En una oración**: [Definición clara y simple]

### Por Qué Importa

[1-2 oraciones sobre el problema que resuelve]

### Ejemplo Mínimo

\`\`\`[language]
// Simplest possible demonstration
[code]
\`\`\`

**Línea por línea**:
- Línea 1: [explicación]
- Línea 2: [explicación]
...

### Ejemplo Práctico

\`\`\`[language]
// Real-world scenario
[code]
\`\`\`

### Errores Comunes

1. **[Error]**: [Por qué está mal y qué hacer en su lugar]
2. **[Error]**: [Por qué está mal y qué hacer en su lugar]

### Puntos Clave

- [Punto 1]
- [Punto 2]
- [Punto 3]

### Aprende Después

- [Concepto relacionado 1] — [por qué se conecta]
- [Concepto relacionado 2] — [por qué se conecta]

---

**Desafío de práctica**: [Pequeño ejercicio para reforzar el concepto]
```

## Modos de Profundidad

### Por defecto
- Definición en una oración
- Un ejemplo mínimo
- Un ejemplo práctico
- 2-3 errores comunes

### `--deep`
- Explicación extendida con historia/contexto
- Múltiples ejemplos de complejidad creciente
- Casos límite y trampas
- Consideraciones de rendimiento
- Comparación con alternativas
- Detalles relevantes para entrevistas

### `--quick`
- Solo definición
- Un ejemplo
- Sin extras

## Reglas de Adaptación

### Para Principiantes
- Usa analogías de la vida cotidiana
- Evita jerga (o explícala inmediatamente)
- Más comentarios en el código
- Ejemplos de código más pequeños

### Para Intermedios
- Asume conocimiento básico de sintaxis
- Enfócate en el "por qué" sobre el "qué"
- Incluye trade-offs
- Muestra patrones idiomáticos

### Para Temas Avanzados
- Haz referencia a documentación oficial
- Discute la implementación interna cuando sea relevante
- Incluye implicaciones de rendimiento
- Menciona patrones relacionados

## Ejemplo de Sesión

```
Usuario: /learn:teach useEffect

Claude: ## useEffect

**En una oración**: useEffect te permite ejecutar efectos secundarios (obtención de datos, suscripciones, cambios en el DOM) después de que React renderiza un componente.

### Por Qué Importa

Los componentes de React son funciones puras que renderizan UI. Pero las apps reales necesitan interactuar con el mundo exterior—APIs, eventos del navegador, timers. useEffect es el puente entre el mundo declarativo de React y los efectos secundarios imperativos.

### Ejemplo Mínimo

\`\`\`jsx
import { useEffect, useState } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);

    return () => clearInterval(id);  // Cleanup
  }, []);  // Empty array = run once

  return <div>{seconds}s</div>;
}
\`\`\`

**Línea por línea**:
- `useEffect(() => {...}, [])`: Ejecuta esta función después del primer render
- `setInterval(...)`: Inicia un timer (efecto secundario)
- `return () => clearInterval(id)`: Limpieza cuando el componente se desmonta
- `[]`: Array de dependencias vacío = solo ejecutar al montar

### Errores Comunes

1. **Array de dependencias faltante**: Sin `[]`, el efecto se ejecuta en CADA render
2. **Olvidar la limpieza**: Intervalos/suscripciones se fugan sin función return
3. **Closures obsoletos**: Usar valores de estado antiguos en lugar de actualizaciones funcionales

---

**Desafío de práctica**: Agrega un botón de pausa que detenga y reanude el timer.
```

## Temas Bien Adaptados para /learn:teach

| Categoría | Ejemplos |
|-----------|----------|
| **React** | hooks, context, suspense, server components |
| **JavaScript** | closures, promises, event loop, prototypes |
| **TypeScript** | generics, mapped types, utility types |
| **Patrones** | SOLID, DI, composition, factories |
| **Backend** | REST, GraphQL, authentication, caching |
| **Base de datos** | indexes, joins, transactions, normalization |
| **DevOps** | containers, CI/CD, infrastructure as code |

$ARGUMENTS
