---
description: "Criterios de revisión de arquitectura para revisiones de planes y código"
---

# Criterios de Revisión de Arquitectura

Al revisar la arquitectura (planes o código), evalúa estas dimensiones:

## Diseño del Sistema
- ¿Los límites de los componentes son claros y están bien definidos?
- ¿Cada componente tiene una única responsabilidad bien entendida?
- ¿Las interfaces entre componentes son mínimas y están bien documentadas?

## Dependencias
- ¿El grafo de dependencias es acíclico y manejable?
- ¿Hay dependencias circulares que necesiten romperse?
- ¿Las dependencias externas están justificadas y actualizadas?

## Flujo de Datos
- ¿La propiedad de los datos es clara (qué componente es la fuente de verdad)?
- ¿Hay cuellos de botella potenciales en el pipeline de datos?
- ¿La transformación de datos ocurre en la capa correcta?

## Escalabilidad
- ¿Cuáles son los puntos únicos de falla?
- ¿Dónde se romperá el sistema bajo 10x de carga?
- ¿Los componentes stateless y stateful están correctamente separados?

## Seguridad
- ¿La autenticación y autorización están correctamente organizadas en capas?
- ¿El acceso a los datos está controlado en los límites correctos?
- ¿Los límites de la API están validados (sanitización de entrada, rate limiting)?
- ¿Los secrets están correctamente gestionados (sin valores hardcodeados)?
