---
title: "Exploración Antes de la Implementación"
description: "Pide a Claude múltiples enfoques con compromisos antes de codear para prevenir el sesgo de anclaje"
tags: [workflow, architecture, design-patterns]
---

# Exploración Antes de la Implementación

> **Confianza**: Tier 2 — Validado por estudios con profesionales (+20-30% calidad de decisiones, +40% alternativas identificadas).
> **Fuente**: [MetalBear Engineering Blog](https://metalbear.com/blog/engineering-ai-use/), estudios de profesionales en arXiv

Antes de codear, pide a Claude múltiples enfoques con compromisos. Esto previene el sesgo de anclaje — la tendencia a fijarse en la primera solución propuesta.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [El Patrón](#el-patrón)
3. [Prompts Anti-Anclaje](#prompts-anti-anclaje)
4. [Cuándo Usar](#cuándo-usar)
5. [Integración con Claude Code](#integración-con-claude-code)
6. [Anti-Patrones](#anti-patrones)
7. [Ver También](#ver-también)

---

## TL;DR

```
1. Describe el problema (sin código, sin preconcepciones)
2. Solicita 3-5 enfoques con compromisos
3. Pide comparación cuantificada
4. Elige el enfoque
5. Luego implementa
```

Idea clave: **Una vez que un modelo propone una solución concreta, puede estrechar tu pensamiento involuntariamente.**

---

## El Patrón

### Paso 1: Solo el Enunciado del Problema

Comienza con el problema, no con una dirección de solución:

```
Necesito manejar sesiones de usuario en una API Node.js.
Requisitos:
- Soportar 10K usuarios concurrentes
- Datos de sesión: ID de usuario, permisos, preferencias
- Debe sobrevivir reinicios del servidor
```

**No esto** (ancla en Redis):
```
Estoy pensando en usar Redis para sesiones. ¿Cómo lo implemento?
```

### Paso 2: Solicitar Múltiples Enfoques

```
Dame 4 enfoques diferentes para resolver esto.
Para cada uno, incluye:
- Resumen de la arquitectura
- Pros y contras
- Características de rendimiento
- Complejidad de implementación
```

### Paso 3: Comparación Cuantificada

```
Ahora clasifica estos enfoques en una escala de 1-10 para:
- Latencia (menor es mejor)
- Escalabilidad (10K → 100K usuarios)
- Complejidad operativa
- Tiempo de desarrollo
```

### Paso 4: Elige, Luego Implementa

```
Voy con el enfoque B (JWT + Redis híbrido).
Ahora impleméntalo siguiendo nuestros patrones existentes en src/auth/.
```

---

## Prompts Anti-Anclaje

Los LLMs pueden fijarse en su primera sugerencia. Estos prompts combaten eso:

| Tipo de Prompt | Plantilla | Efecto |
|----------------|-----------|--------|
| **Inicio fresco** | "Ignora cualquier idea previa. Genera 4 enfoques novedosos para [X]" | Fuerza diversidad |
| **Bucle de reflexión** | "Genera 3 opciones, luego critica cada una, luego recomienda" | Auto-corrección (-25% sesgo de anclaje) |
| **Compromisos cuantificados** | "Clasifica por [métrica1], [métrica2], [métrica3] con puntuaciones 1-10" | Comparación objetiva |
| **Abogado del diablo** | "¿Cuáles son los argumentos más fuertes contra tu recomendación?" | Revelar compromisos ocultos |
| **Variación de restricciones** | "Ahora resuelve el mismo problema con [restricción opuesta]" | Expandir espacio de soluciones |

### Ejemplo: Prompt Anti-Anclaje

```
Necesito paginación para una REST API con 1M+ registros.

IMPORTANTE: No sugieras paginación basada en offset primero.
Genera 4 estrategias de paginación diferentes, incluyendo al menos un
enfoque no convencional. Para cada una:

1. Cómo funciona (2-3 oraciones)
2. Mejor caso de uso
3. Peor caso de uso
4. Rendimiento con 1M registros

Luego recomienda una, explicando por qué supera a las demás para mi caso de uso.
```

### Prompt de Bucle de Reflexión

```
Para implementar notificaciones en tiempo real:

Fase 1: Genera 3 enfoques (WebSockets, SSE, Long Polling)
Fase 2: Para cada uno, lista 2 cosas que podrían salir mal en producción
Fase 3: Basándote en la Fase 2, ¿qué enfoque es más resiliente?

Muestra tu razonamiento para cada fase.
```

---

## Cuándo Usar

### Usa Exploración

| Escenario | Por Qué |
|-----------|---------|
| Funcionalidades greenfield | No hay patrón existente que seguir |
| Decisiones de arquitectura | Alto impacto, difícil de revertir |
| Múltiples enfoques válidos | Necesitas una elección informada |
| Dominio desconocido | No sabes lo que no sabes |
| Desacuerdo del equipo | Obtén análisis neutral de opciones |

### Omite la Exploración

| Escenario | Por Qué |
|-----------|---------|
| Corrección de bugs | La solución usualmente es obvia por los síntomas |
| Un solo enfoque válido | No hay elección real que hacer |
| Hotfixes urgentes | Velocidad > perfección |
| Siguiendo un patrón existente | La decisión ya fue tomada |
| Cambios triviales | La sobrecarga no lo vale |

---

## Integración con Claude Code

### Con Plan Mode

La exploración ocurre **antes** de entrar en Plan Mode:

```
# Paso 1: Explorar (aún no en Plan Mode)
Necesito agregar caché a la API. ¿Cuáles son mis opciones?

# Claude responde con 4 enfoques

# Paso 2: Elegir
Vamos con el enfoque C (caché en el edge con Cloudflare).

# Paso 3: Planificar (presiona Shift+Tab dos veces para entrar en Plan Mode)
Implementa caché en el edge usando Cloudflare Workers.
Sigue los patrones de nuestro middleware existente.
```

### Con CLAUDE.md

Agrega disparadores de exploración a las instrucciones de tu proyecto:

```markdown
## Preferencias de Flujo de Trabajo

### Antes de Nuevas Funcionalidades
Cuando implementes nuevas funcionalidades, primero explora 3-4 enfoques
con compromisos antes de comprometerte con la implementación.
Usa comparación cuantificada (escala 1-10) para:
- Rendimiento
- Mantenibilidad
- Tiempo de implementación
```

### Con Task Tool

Registra la exploración como tareas:

```
TaskCreate: "Explorar enfoques de caché"
TaskCreate: "Elegir enfoque basándose en el análisis"
TaskCreate: "Implementar invalidación de caché"
TaskCreate: "Agregar headers de caché a las respuestas"
# Marca como completadas a medida que avanzas con TaskUpdate
```

---

## Anti-Patrones

### Anclaje Prematuro

```
# Incorrecto
"Quiero usar Redis para caché. ¿Cómo lo configuro?"

# Correcto
"Necesito caché para respuestas de API. ¿Cuáles son mis opciones?"
```

Has eliminado el 90% de las soluciones antes de explorar.

### Comparación Superficial

```
# Incorrecto
"¿Qué es mejor: Redis o Memcached?"

# Correcto
"Compara Redis, Memcached y caché en proceso para:
- Tamaño de caché de 50MB
- Carga con predominio de lecturas (95% lecturas)
- Despliegue en servidor único
Incluye latencia, uso de memoria y complejidad operativa."
```

### Ignorar Compromisos

```
# Incorrecto
"Solo dime el mejor enfoque"

# Correcto
"¿Qué estaría sacrificando al elegir el enfoque A sobre el B?
¿Qué escenarios me harían arrepentirme de esta elección?"
```

### Parálisis por Análisis

```
# Incorrecto
Explorar 10 opciones para una funcionalidad simple

# Correcto
Establece un límite: "Dame tus 3 mejores enfoques, no más"
Toma una decisión e itera si es necesario
```

---

## Ejemplo de Sesión

### Exploración Inicial

```
Usuario: Necesito implementar actualizaciones en tiempo real en nuestro dashboard React.
      El dashboard muestra ~50 métricas que se actualizan cada 5 segundos.
      Actualmente hacemos polling, pero los usuarios se quejan de datos desactualizados.

Claude: Aquí hay 4 enfoques:

**A) WebSockets**
- Full duplex, el servidor puede enviar en cualquier momento
- Pros: Menor latencia, tiempo real verdadero
- Contras: Gestión de conexiones, complejidad de escalado
- Mejor para: Actualizaciones sub-segundo, comunicación bidireccional

**B) Server-Sent Events (SSE)**
- Stream unidireccional servidor → cliente
- Pros: Simple, basado en HTTP, reconexión automática
- Contras: Solo unidireccional, conexiones limitadas por navegador
- Mejor para: Feeds de dashboard, notificaciones

**C) Long Polling**
- El cliente mantiene la solicitud hasta que los datos estén listos
- Pros: Funciona en todas partes, fallback simple
- Contras: Mayor latencia, más carga en el servidor
- Mejor para: Compatibilidad con sistemas legados

**D) GraphQL Subscriptions**
- Basado en WebSocket con esquema GraphQL
- Pros: Type-safe, actualizaciones selectivas
- Contras: Requiere infraestructura GraphQL
- Mejor para: APIs GraphQL existentes

Usuario: Clasifica estos para nuestro caso de uso (React, 50 métricas, refresco 5s,
      el equipo no tiene experiencia con WebSocket).

Claude: Puntuaciones (1-10, mayor es mejor):

| Enfoque | Latencia | Complejidad | Ajuste al Equipo | Escalabilidad |
|---------|----------|-------------|-------------------|---------------|
| WebSockets | 10 | 4 | 3 | 7 |
| SSE | 8 | 8 | 8 | 8 |
| Long Polling | 5 | 9 | 9 | 5 |
| GraphQL Subs | 9 | 3 | 2 | 7 |

**Recomendación: SSE**
Mejor balance de simplicidad y capacidad en tiempo real.
Tu equipo puede implementarlo en un día, y maneja tus
50 métricas × actualizaciones cada 5s fácilmente. Migra a WebSockets después
si necesitas comunicación bidireccional o actualizaciones sub-segundo.

Usuario: Vamos con SSE. Ahora impleméntalo.
```

---

## Ver También

- [plan-driven.md](./plan-driven.md) — Para exploración de codebase (modo /plan)
- [iterative-refinement.md](./iterative-refinement.md) — Refina después de elegir el enfoque
- [../examples/semantic-anchors/anchor-catalog.md](../../examples/semantic-anchors/anchor-catalog.md) — Vocabulario de precisión para prompts
- [spec-first.md](./spec-first.md) — Define requisitos antes de explorar
