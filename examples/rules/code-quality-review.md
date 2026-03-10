---
description: "Criterios de revisión de calidad de código para revisiones de planes y código"
---

# Criterios de Revisión de Calidad de Código

Al revisar la calidad del código, evalúa estas dimensiones:

## Organización
- ¿La estructura de módulos es lógica y consistente?
- ¿Los archivos están en los directorios correctos?
- ¿La convención de nombres es consistente en todo el codebase?

## Violaciones DRY
- Señala cualquier lógica duplicada (sé agresivo)
- Identifica patrones de copy-paste que deberían abstraerse
- Verifica configuraciones repetidas o valores mágicos

## Manejo de Errores
- ¿Los errores se manejan en el nivel correcto (no se tragan, no se capturan en exceso)?
- ¿Los casos límite se manejan explícitamente o se documentan como fuera de alcance?
- ¿Los mensajes de error proporcionan suficiente contexto para depuración?
- ¿Hay fallas silenciosas (bloques catch vacíos, valores de retorno ignorados)?

## Deuda Técnica
- ¿Qué áreas tienen la mayor carga de mantenimiento?
- ¿Hay comentarios TODO/FIXME que deberían atenderse ahora?
- ¿Hay código muerto que debería eliminarse?

## Balance de Ingeniería
- ¿Hay áreas sobre-ingenierizadas (abstracción prematura, complejidad innecesaria)?
- ¿Hay áreas sub-ingenierizadas (frágiles, hacky, sin validación)?
- ¿La complejidad corresponde a los requisitos reales?
