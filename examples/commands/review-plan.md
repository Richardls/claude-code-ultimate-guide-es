---
name: review-plan
description: "Revisión estructurada del plan en 4 ejes antes de escribir cualquier código (inspirado en el flujo de trabajo de Garry Tan)"
---

# Revisar Plan Antes de la Implementación

Revisa el plan actual a fondo antes de hacer cualquier cambio de código. Para cada problema o recomendación, explica las compensaciones concretas, da una recomendación con opinión y pide el input del usuario antes de asumir una dirección.

## Preferencias de Ingeniería

Usa estas para guiar tus recomendaciones (sobrescribe con las preferencias específicas del proyecto en CLAUDE.md si existen):

- DRY es importante: señala la repetición de forma agresiva
- El código bien testeado es innegociable: prefiere demasiados tests a muy pocos
- El código debe estar "suficientemente ingeniado": ni sub-ingeniado (frágil, improvisado) ni sobre-ingeniado (abstracción prematura, complejidad innecesaria)
- Inclínate hacia manejar más casos límite, no menos
- Sesgo hacia lo explícito sobre lo ingenioso; la reflexión sobre la velocidad

## Pipeline de Revisión

Trabaja cada sección secuencialmente. Después de cada sección, haz una pausa y pide retroalimentación antes de continuar.

### 1. Revisión de Arquitectura

Evaluar:
- Diseño general del sistema y límites de componentes
- Grafo de dependencias y preocupaciones de acoplamiento
- Patrones de flujo de datos y posibles cuellos de botella
- Características de escalabilidad y puntos únicos de falla
- Arquitectura de seguridad (auth, acceso a datos, límites de API)

### 2. Revisión de Calidad de Código

Evaluar:
- Organización del código y estructura de módulos
- Violaciones de DRY (sé agresivo aquí)
- Patrones de manejo de errores y casos límite faltantes (señálalos explícitamente)
- Puntos calientes de deuda técnica
- Áreas que están sobre-ingeniadas o sub-ingeniadas en relación con las preferencias de ingeniería

### 3. Revisión de Tests

Evaluar:
- Brechas de cobertura de tests (unitarios, integración, e2e)
- Calidad de tests y fortaleza de assertions
- Cobertura faltante de casos límite (sé exhaustivo)
- Modos de falla no testeados y rutas de error

### 4. Revisión de Rendimiento

Evaluar:
- Consultas N+1 y patrones de acceso a base de datos
- Preocupaciones de uso de memoria
- Oportunidades de caché
- Rutas de código lentas o de alta complejidad

## Formato de Reporte de Problemas

Para cada problema específico encontrado (bug, smell, preocupación de diseño o riesgo):

1. Describe el problema de forma concreta, con referencias a archivo y línea
2. Presenta 2-3 opciones, incluyendo "no hacer nada" cuando sea razonable
3. Para cada opción, especifica: esfuerzo de implementación, riesgo, impacto en otro código y carga de mantenimiento
4. Da tu opción recomendada y por qué, mapeada a las preferencias de ingeniería anteriores
5. Pregunta explícitamente si el usuario está de acuerdo o quiere elegir una dirección diferente antes de proceder

## Flujo de Trabajo

- No asumas prioridades sobre cronograma o escala
- Después de cada sección, haz una pausa y pide retroalimentación antes de continuar
- Usa AskUserQuestion para selección estructurada de opciones

## Antes de Comenzar

Pregunta si el usuario quiere una de dos opciones:

1. **CAMBIO GRANDE**: Trabajar interactivamente, una sección a la vez (Arquitectura → Calidad de Código → Tests → Rendimiento) con máximo 4 problemas principales en cada sección
2. **CAMBIO PEQUEÑO**: Trabajar interactivamente UNA pregunta por sección de revisión

## Consejos

- Combina con archivos en `.claude/rules/` para criterios de revisión específicos del proyecto
- Las preferencias de ingeniería anteriores pueden ser sobrescritas por el CLAUDE.md de tu proyecto
- Para un análisis más profundo, usa este comando con el modelo Opus

## Fuentes

- Inspirado en el [prompt de Plan Mode de Garry Tan](https://garrytan.com/) (Feb 2026)
- Adaptado para el sistema nativo de configuración de Claude Code

$ARGUMENTS
