---
description: "Criterios de revisión de tests para revisiones de planes y código"
---

# Criterios de Revisión de Tests

Al revisar tests, evalúa estas dimensiones:

## Brechas de Cobertura
- ¿Hay funciones públicas o endpoints de API sin testear?
- ¿Hay cobertura unitaria, de integración Y e2e donde corresponda?
- ¿Los caminos críticos (autenticación, pagos, mutaciones de datos) están completamente testeados?

## Calidad de los Tests
- ¿Las aserciones prueban comportamiento, no detalles de implementación?
- ¿Las descripciones de los tests son claras sobre lo que verifican?
- ¿Los tests fallan por las razones correctas (no son frágiles/flaky)?
- ¿Cada test es independiente (sin estado mutable compartido)?

## Casos Límite
- ¿Se prueban los valores límite (vacío, null, máximo, negativo)?
- ¿Se prueban los caminos de error (fallas de red, entrada inválida, timeouts)?
- ¿Se cubren las condiciones de carrera y los escenarios de acceso concurrente?

## Modos de Falla
- ¿Qué pasa cuando los servicios externos no están disponibles?
- ¿Los mecanismos de retry y fallback están testeados?
- ¿Los tests verifican la degradación elegante?
- ¿Los mensajes de error y códigos de estado son correctos para cada falla?
