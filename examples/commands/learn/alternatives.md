---
name: learn-alternatives
description: "Comparar diferentes enfoques para resolver el mismo problema"
---

# Mostrar Alternativas

Compara diferentes enfoques para resolver el mismo problema.

## Uso

```
/learn:alternatives              # Comparar enfoques para el código actual
/learn:alternatives auth         # Comparar métodos de autenticación
/learn:alternatives state        # Comparar opciones de gestión de estado
/learn:alternatives --detailed   # Incluir ejemplos de código para cada uno
```

## Instrucciones

1. Identifica el **problema que se está resolviendo** (del contexto o argumento)
2. Presenta **3-5 enfoques alternativos**
3. Para cada enfoque, explica:
   - Qué es (una oración)
   - Cuándo usarlo
   - Trade-offs (pros/contras)
4. Proporciona una **recomendación** basada en el contexto
5. Opcionalmente muestra ejemplos de código para las mejores opciones

## Formato de Respuesta

```markdown
## Problema: [Qué estamos tratando de resolver]

### Enfoque 1: [Nombre]

**Qué es**: [Descripción en una oración]

**Cuándo usarlo**:
- [Escenario 1]
- [Escenario 2]

**Pros**: [Lista]
**Contras**: [Lista]

---

### Enfoque 2: [Nombre]
...

---

## Tabla Comparativa

| Criterio | Enfoque 1 | Enfoque 2 | Enfoque 3 |
|----------|-----------|-----------|-----------|
| Complejidad | Baja | Media | Alta |
| Rendimiento | ★★☆ | ★★★ | ★★☆ |
| Tamaño del bundle | Pequeño | Medio | Grande |
| Curva de aprendizaje | Fácil | Media | Pronunciada |

## Recomendación

**Para tu caso**: [Enfoque recomendado] porque [razón basada en el contexto]

**Considera otra opción si**: [Escenarios alternativos]
```

## Criterios de Comparación

Criterios estándar para evaluar (ajustar según el problema):

| Criterio | Descripción |
|----------|-------------|
| **Complejidad** | Qué tan difícil de implementar y mantener |
| **Rendimiento** | Velocidad en tiempo de ejecución, uso de memoria |
| **Tamaño del bundle** | Impacto en el bundle del frontend |
| **Curva de aprendizaje** | Tiempo para entender y usar correctamente |
| **Flexibilidad** | Facilidad para extender o modificar |
| **Comunidad** | Documentación, ecosistema, soporte |
| **Testing** | Qué tan fácil de testear |
| **Seguridad de tipos** | Calidad del soporte de TypeScript |

## Modos de Profundidad

### Por defecto
- 3-4 alternativas
- Descripción breve de cada una
- Tabla comparativa
- Recomendación

### `--detailed`
- 4-5 alternativas
- Ejemplo de código para cada una
- Trade-offs detallados
- Consideraciones de migración
- Casos de estudio del mundo real

### `--quick`
- 2-3 alternativas
- Una línea cada una
- Recomendación rápida

## Ejemplo de Sesión

```
Usuario: Estoy usando useState para el estado del formulario. /learn:alternatives

Claude: ## Problema: Gestionar Estado de Formularios en React

### Enfoque 1: Múltiples useState

**Qué es**: useState separado para cada campo

**Cuándo usarlo**:
- Formularios simples (< 5 campos)
- Sin validación compleja
- Sin dependencias entre campos

**Pros**: Simple, sin dependencias, fácil de entender
**Contras**: Verboso con muchos campos, estado disperso

---

### Enfoque 2: Un solo useState con Objeto

**Qué es**: Un useState que contiene todos los campos como objeto

**Cuándo usarlo**:
- Formularios medianos (5-10 campos)
- Necesidad de resetear todo el formulario
- Quieres código más limpio

**Pros**: Estado agrupado, reset fácil, más limpio
**Contras**: Necesitas spread operator, puede causar re-renders innecesarios

---

### Enfoque 3: useReducer

**Qué es**: Patrón reducer para transiciones de estado complejas

**Cuándo usarlo**:
- Lógica de validación compleja
- Formularios multi-paso
- Funcionalidad de deshacer/rehacer

**Pros**: Actualizaciones predecibles, maneja lógica compleja, testeable
**Contras**: Más boilerplate, curva de aprendizaje

---

### Enfoque 4: Librería de Formularios (React Hook Form, Formik)

**Qué es**: Librería dedicada a la gestión de estado de formularios

**Cuándo usarlo**:
- Formularios grandes (10+ campos)
- Validación compleja (async, entre campos)
- Crítico en rendimiento (muchos campos)

**Pros**: Re-renders optimizados, validación incluida, menos código
**Contras**: Dependencia, curva de aprendizaje, tamaño del bundle

---

## Tabla Comparativa

| Criterio | useState | useReducer | React Hook Form |
|----------|----------|------------|-----------------|
| Complejidad | Baja | Media | Media |
| Rendimiento | ★★☆ | ★★☆ | ★★★ |
| Tamaño del bundle | 0kb | 0kb | ~8kb |
| Validación | Manual | Manual | Incluida |
| Mejor para | Simple | Lógica compleja | Formularios grandes |

## Recomendación

**Para tu caso**: Si es un formulario simple de login/contacto, quédate con **useState**. Si estás construyendo un checkout multi-paso o formulario de admin, considera **React Hook Form** por los beneficios de validación y rendimiento.

**Considera useReducer si**: Necesitas deshacer/rehacer, máquinas de estado complejas, o quieres testing estilo reducer.
```

## Comparaciones de Alternativas Comunes

| Tema | Alternativas Típicas |
|------|---------------------|
| **Estado** | useState, useReducer, Zustand, Redux, Jotai |
| **Estilos** | CSS Modules, Tailwind, styled-components, CSS-in-JS |
| **Obtención de datos** | fetch, axios, React Query, SWR |
| **Formularios** | useState, React Hook Form, Formik |
| **Auth** | JWT, sessions, OAuth, magic links |
| **Diseño de API** | REST, GraphQL, tRPC, gRPC |
| **Testing** | Jest, Vitest, Testing Library, Cypress |
| **Bases de datos** | PostgreSQL, MySQL, MongoDB, SQLite |

$ARGUMENTS
