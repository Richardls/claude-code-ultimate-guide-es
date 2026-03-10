---
description: "Criterios de revisión de rendimiento para revisiones de planes y código"
---

# Criterios de Revisión de Rendimiento

Al revisar el rendimiento, evalúa estas dimensiones:

## Acceso a Base de Datos
- ¿Hay patrones de consulta N+1 (bucle con consultas individuales)?
- ¿Las consultas están usando índices apropiados?
- ¿Los datos se obtienen con la granularidad correcta (sin over-fetching)?
- ¿Se usan operaciones en lote donde sea posible?

## Memoria
- ¿Los datasets grandes se procesan en streaming en lugar de cargarse completamente en memoria?
- ¿Hay fugas de memoria potenciales (event listeners, conexiones sin cerrar)?
- ¿La asignación de objetos está minimizada en los hot paths?

## Caché
- ¿Qué datos son costosos de calcular y suficientemente estables para cachear?
- ¿Están definidas las estrategias de invalidación de caché?
- ¿El caché se aplica en la capa correcta (aplicación, base de datos, CDN)?

## Complejidad
- ¿Hay algoritmos O(n^2) o peores que podrían optimizarse?
- ¿Los hot paths están identificados y optimizados?
- ¿Se está haciendo trabajo innecesario (cálculos redundantes, transformaciones de datos sin usar)?
- ¿Las operaciones costosas se difieren o cargan de forma lazy donde sea posible?
