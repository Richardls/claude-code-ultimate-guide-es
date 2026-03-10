---
name: learn-quiz
description: "Evaluar la comprensión del código recientemente escrito o aceptado"
---

# Ponme a Prueba

Evalúa la comprensión del código recientemente escrito o aceptado.

## Uso

```
/learn:quiz                     # Quiz sobre el último código trabajado
/learn:quiz error handling      # Enfocarse en un aspecto específico
/learn:quiz --hard              # Preguntas más desafiantes
```

## Instrucciones

1. Identifica el último código con el que trabajé (escribí, edité o acepté de la IA)
2. Genera 3-5 preguntas que evalúen la comprensión en diferentes niveles:
   - **Recordar**: ¿Qué hace este código?
   - **Comprender**: ¿Por qué se eligió este enfoque?
   - **Aplicar**: ¿Qué pasaría si X cambiara?
   - **Analizar**: ¿Cuáles son los trade-offs de este enfoque?
   - **Sintetizar**: ¿Cómo extenderías esto?
3. Presenta las preguntas una a la vez
4. Espera mi respuesta antes de revelar la respuesta correcta
5. Proporciona explicaciones con cada respuesta, no solo "correcto/incorrecto"

## Tipos de Preguntas

### Nivel 1: Recordar
- "¿Qué retorna la función X?"
- "¿Qué parámetros acepta Y?"
- "¿Qué sucede cuando se llama a Z?"

### Nivel 2: Comprender
- "¿Por qué usamos X en lugar de Y aquí?"
- "¿Qué problema resuelve este patrón?"
- "¿Por qué es necesaria esta línea?"

### Nivel 3: Aplicar
- "¿Qué pasaría si eliminamos la línea X?"
- "¿Cómo agregarías la funcionalidad Y a este código?"
- "¿Qué se rompería si se proporcionara la entrada Z?"

### Nivel 4: Analizar
- "¿Cuáles son las implicaciones de rendimiento de este enfoque?"
- "¿Qué casos límite podrían causar problemas?"
- "¿Cómo se compara esto con la alternativa X?"

### Nivel 5: Sintetizar
- "¿Cómo refactorizarías esto para mejorar la testeabilidad?"
- "¿Qué necesitaría cambiar para soportar X?"
- "Diseña una extensión que agregue Y"

## Áreas de Enfoque

Cuando se especifica un enfoque (ej., `/learn:quiz error handling`), prioriza preguntas sobre:

| Enfoque | Temas de Preguntas |
|---------|-------------------|
| `error handling` | Try/catch, tipos de error, estrategias de recuperación |
| `performance` | Big-O, optimización, cuellos de botella |
| `security` | Validación de entrada, XSS, inyección |
| `testing` | Casos de test, casos límite, mocking |
| `architecture` | Patrones, separación de responsabilidades, SOLID |
| `types` | Tipos de TypeScript, inferencia, generics |

## Modos de Dificultad

### Por defecto
- 3 preguntas
- Mezcla de Nivel 1-3
- Enfoque en entender el código actual

### `--hard`
- 5 preguntas
- Niveles 3-5
- Incluir modificaciones hipotéticas
- Preguntar sobre trade-offs y alternativas

## Formato de Respuesta

Para cada pregunta:

```
## Pregunta 1 de 3

[Texto de la pregunta]

¿Cuál es tu respuesta?

---
(Después de que el usuario responda)

### Retroalimentación

[Si es correcto y por qué]

**Concepto clave**: [El concepto que evalúa esta pregunta]

**Concepto relacionado**: [Algo para explorar más]

¿Listo para la siguiente pregunta?
```

## Después de Completar el Quiz

Resume:
- Puntaje: X/Y correctas
- Fortalezas: [Temas bien entendidos]
- Para repasar: [Temas a revisar]
- Práctica sugerida: [Ejercicio específico]

## Ejemplo de Sesión

```
Usuario: /learn:quiz

Claude: Mirando tu último código - el hook useEffect para obtención de datos.

## Pregunta 1 de 3

En tu useEffect, tienes un array de dependencias vacío [].
¿Qué significa esto para cuándo se ejecuta el efecto?

Usuario: Se ejecuta solo una vez cuando el componente se monta

Claude: ### Retroalimentación
¡Correcto! Un array de dependencias vacío significa que el efecto se ejecuta solo al montar
(y la limpieza al desmontar).

**Concepto clave**: El array de dependencias controla CUÁNDO se re-ejecutan los efectos.

**Concepto relacionado**: ¿Qué pasa sin array vs. con [someValue]?

¿Listo para la Pregunta 2?
```

## Consejos para Usuarios

1. **Sé honesto** — Las respuestas incorrectas son oportunidades de aprendizaje
2. **Explica tu razonamiento** — Ayuda a identificar brechas incluso en respuestas correctas
3. **Haz preguntas de seguimiento** — Si la retroalimentación no es clara, profundiza más
4. **Registra áreas débiles** — Anota los temas que necesitan más práctica

$ARGUMENTS
