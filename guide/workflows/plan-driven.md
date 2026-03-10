---
title: "Desarrollo Guiado por Plan"
description: "Usa el modo /plan para tareas no triviales para explorar y proponer planes de implementación"
tags: [workflow, guide, architecture]
---

# Desarrollo Guiado por Plan

> **Confianza**: Tier 1 — Basado en la funcionalidad nativa del modo /plan de Claude Code.

Usa el modo `/plan` para cualquier cosa no trivial. Claude explora el codebase (solo lectura), luego propone un plan de implementación para tu aprobación.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [El Flujo de Trabajo /plan](#el-flujo-de-trabajo-plan)
3. [Cuándo Usar](#cuándo-usar)
4. [Estructura del Archivo de Plan](#estructura-del-archivo-de-plan)
5. [Integración con Otros Flujos de Trabajo](#integración-con-otros-flujos-de-trabajo)
6. [Consejos](#consejos)
7. [Avanzado: Planes Markdown Personalizados (Patrón Boris Tane)](#avanzado-planes-markdown-personalizados-patrón-boris-tane)
8. [Ver También](#ver-también)

---

## TL;DR

```
1. Entra en Plan Mode (Shift+Tab dos veces) o haz una pregunta compleja
2. Claude explora el codebase (solo lectura)
3. Claude escribe el plan en .claude/plans/
4. Tú revisas y apruebas
5. Claude ejecuta
```

---

## El Flujo de Trabajo /plan

### Paso 1: Entrar en Plan Mode

Activa Plan Mode con `Shift+Tab` (presiona dos veces para alternar Normal → Auto-Accept → Plan):
```
# Presiona Shift+Tab dos veces para entrar en Plan Mode
# (El indicador de Plan Mode aparece en la UI)
```

O haz una pregunta compleja que active el modo de plan automáticamente:
```
¿Cómo debería refactorizar el sistema de autenticación para soportar OAuth?
```

### Paso 2: Claude Explora

En modo plan, Claude:
- Lee archivos relevantes
- Busca patrones
- Entiende la arquitectura existente
- NO PUEDE hacer ningún cambio

### Paso 3: Claude Escribe el Plan

Claude crea un archivo de plan en `.claude/plans/[nombre].md`:

```markdown
# Plan: Refactorizar Autenticación para OAuth

## Resumen
Agregar soporte OAuth manteniendo la autenticación existente de email/contraseña.

## Archivos a Modificar
- src/auth/providers/index.ts (agregar proveedor OAuth)
- src/auth/middleware.ts (manejar tokens OAuth)
- src/config/auth.ts (configuración OAuth)

## Archivos a Crear
- src/auth/providers/oauth.ts
- src/auth/providers/google.ts

## Pasos de Implementación
1. Crear interfaz de proveedor OAuth
2. Implementar proveedor OAuth de Google
3. Actualizar middleware para detectar tipo de token
4. Agregar rutas OAuth
5. Actualizar esquema de configuración

## Riesgos
- Romper sesiones existentes durante la migración
- Diferencias de formato de token entre proveedores
```

### Paso 4: Tú Revisas

Revisa el plan buscando:
- Completitud (todos los requisitos cubiertos)
- Corrección (enfoque adecuado para tu codebase)
- Alcance (sin sobre-ingeniería)

### Paso 5: Aprueba y Ejecuta

```
Se ve bien. Procede con el plan.
```

O solicita cambios:
```
Modifica el plan: también agrega soporte para OAuth de GitHub, no solo Google.
```

---

## Cuándo Usar

### Usa Plan Mode

| Escenario | Por Qué |
|-----------|---------|
| Cambios multi-archivo | Ver todos los archivos afectados por adelantado |
| Cambios de arquitectura | Validar el enfoque antes de codear |
| Nuevas funcionalidades | Asegurar implementación completa |
| Codebase desconocido | Deja que Claude explore primero |
| Operaciones riesgosas | Revisar antes de ejecutar |

### Omite Plan Mode

| Escenario | Por Qué |
|-----------|---------|
| Correcciones de una línea | Obvio, bajo riesgo |
| Correcciones de typos | No necesita planificación |
| Preguntas simples | Exploración, no implementación |
| Agregar comentarios | Cambio trivial |

---

## Estructura del Archivo de Plan

Los planes se almacenan en `.claude/plans/` con nombres auto-generados.

### Secciones Típicas del Plan

```markdown
# Plan: [Título]

## Resumen
[Resumen de 1-2 oraciones]

## Contexto
[Por qué se necesita este cambio]

## Archivos a Modificar
[Lista de archivos existentes que cambiarán]

## Archivos a Crear
[Lista de archivos nuevos]

## Archivos a Eliminar
[Lista de archivos a eliminar, si los hay]

## Pasos de Implementación
[Lista ordenada de pasos]

## Estrategia de Testing
[Cómo verificar los cambios]

## Riesgos y Mitigaciones
[Qué podría salir mal y cómo manejarlo]

## Preguntas Abiertas
[Cosas a clarificar antes de proceder]
```

---

## Integración con Otros Flujos de Trabajo

### Plan + TDD

```
# Entra en Plan Mode (Shift+Tab dos veces), luego:

Necesito implementar un rate limiter.
Planifica los casos de prueba primero, luego la implementación.
```

Claude planifica tanto los tests como la implementación en el orden TDD correcto.

### Plan + Spec-First

```
# Entra en Plan Mode (Shift+Tab dos veces), luego:

Revisa la especificación de Procesamiento de Pagos en CLAUDE.md.
Crea un plan de implementación que satisfaga todos los criterios de aceptación.
```

### Plan + Task Tool

Después de la aprobación del plan, Claude puede desglosar en tareas:

```
Aprobado. Crea tareas a partir de este plan y comienza a implementar.
```

---

## Consejos

### Sé Específico Sobre el Alcance

```
# Demasiado vago (después de entrar en Plan Mode vía Shift+Tab dos veces)
Mejora la API

# Mejor
Agrega paginación al endpoint /users con navegación basada en cursor.
Mantén compatibilidad hacia atrás con clientes existentes.
```

### Solicita Modificaciones al Plan

```
El plan se ve bien pero:
- Agrega manejo de errores para fallos de red
- Omite la optimización de caché por ahora
- Incluye procedimiento de rollback
```

### Usa para Decisiones de Arquitectura

```
# Entra en Plan Mode (Shift+Tab dos veces), luego:

Estoy considerando dos enfoques para gestión de estado:
A) Redux Toolkit
B) Zustand

Explora el codebase y recomienda cuál encaja mejor.
```

### Guarda Planes como Documentación

Los planes en `.claude/plans/` sirven como documentación de decisiones:
- Por qué se eligieron ciertos enfoques
- Qué archivos se esperaba que cambiaran
- Justificación del orden de implementación

---

## Avanzado: Planes Markdown Personalizados (Patrón Boris Tane)

> **Fuente**: Boris Tane, Engineering Lead @ Cloudflare — ["How I use Claude Code"](https://boristane.com/blog/how-i-use-claude-code/) (Feb 2026). 9 meses de uso en producción.
> **Confianza**: Tier 2 — Patrón validado por profesionales, no es documentación oficial de Anthropic.

Cuando Plan Mode no es suficiente, planificación iterativa humano/agente antes de escribir cualquier código.

### Por Qué Planes Personalizados Sobre /plan

| Factor | Plan Mode (nativo) | Plan .md personalizado |
|--------|-------------------|----------------------|
| **Persistencia** | Se pierde en compactación de contexto | Sobrevive la compactación, compartible |
| **Superficie de revisión** | Basada en chat, lineal | Archivo estructurado, diffs |
| **Iteración** | Ida y vuelta en conversación | Anotar archivo, re-ejecutar |
| **Estado compartido** | Por sesión | "Estado mutable compartido" entre humano y agente |
| **Mejor para** | Funcionalidades estándar, tareas <30 min | Funcionalidades complejas, decisiones arquitectónicas |

**Regla de decisión**: Usa Plan Mode (Shift+Tab dos veces) para alcance conocido. Usa planes `.md` personalizados cuando esperas malentendidos o quieres aprobación explícita del enfoque antes de una sola línea de código.

---

### El Flujo de Trabajo en Tres Fases

```
┌─────────────────────────────────────────────────────────────────┐
│  Fase 1: INVESTIGACIÓN                                          │
│  → Prompt enfático → research.md (escrito, no verbal)           │
├─────────────────────────────────────────────────────────────────┤
│  Fase 2: PLANIFICACIÓN (Ciclo de Anotación)                     │
│  → borrador plan.md → humano anota → agente actualiza → repetir│
│  → Salida: plan aprobado, sin preguntas abiertas                │
├─────────────────────────────────────────────────────────────────┤
│  Fase 3: IMPLEMENTACIÓN                                         │
│  → Ejecución mecánica, decisiones ya tomadas                    │
└─────────────────────────────────────────────────────────────────┘
```

---

### Fase 1: Investigación Enfática

Claude hojea sin señal fuerte. Usa lenguaje enfático para forzar profundidad:

```
Investiga el sistema de autenticación en este codebase profundamente.
Entiende las complejidades de cómo se gestionan las sesiones, en gran detalle.
Cubre casos límite, patrones existentes y cualquier dependencia no obvia.

Escribe tus hallazgos en research.md — no implementes nada.
```

**Por qué funciona**: "profundamente", "en gran detalle", "complejidades" cambian a Claude de un escaneo superficial a una investigación exhaustiva. La salida debe escribirse en un archivo — los resúmenes verbales desaparecen en la compactación de contexto.

**Research.md debería incluir**:
- Patrones y convenciones existentes
- Rutas de archivos y funciones clave
- Dependencias no obvias
- Restricciones y riesgos identificados

---

### Fase 2: El Ciclo de Anotación

El núcleo del patrón Boris Tane. Itera sobre `plan.md` hasta estar listo, **antes de cualquier implementación**.

```
┌──────────────────────────────────────────────────────────────┐
│                    CICLO DE ANOTACIÓN                         │
│                                                              │
│  Prompt humano ──→ Agente escribe plan.md                    │
│       ↑                    ↓                                 │
│  Anotar plan      Humano revisa plan.md                      │
│  (agregar comentarios,     ↓                                 │
│   hacer preguntas,   ¿Problemas encontrados?                 │
│   señalar compromisos)     ├─ Sí → Anotar → bucle            │
│                            └─ No  → Aprobado → Fase 3        │
│                                                              │
│  Típico: 1-6 iteraciones antes de la aprobación              │
└──────────────────────────────────────────────────────────────┘
```

**Prompt de protección** — siempre incluye esto para prevenir implementación prematura:

```
Basándote en research.md, escribe un plan para implementar [funcionalidad].

Incluye: enfoque, rutas de archivos afectados, fragmentos de código para decisiones clave,
compromisos considerados y preguntas abiertas.

Escríbelo en plan.md. NO implementes nada todavía.
```

**Qué debería contener plan.md**:

```markdown
# Plan: [Nombre de la Funcionalidad]

## Enfoque
[Estrategia y justificación]

## Archivos Afectados
- path/to/file.ts — qué cambia y por qué
- path/to/other.ts — qué cambia y por qué

## Detalles Clave de Implementación
[Fragmentos de código para partes no obvias — no la implementación completa]

## Compromisos
- Opción A vs B: se eligió A porque X
- Considerado pero rechazado: Y (razón)

## Preguntas Abiertas
- [ ] ¿Deberíamos manejar el caso límite Z?
- [ ] ¿Esto afecta al cliente mobile?
```

**Ejemplo de anotación**:

```markdown
## Enfoque
Usar tokens JWT almacenados en cookies httpOnly.
<!-- Anotación humana: ✓ De acuerdo. Pero también considerar rotación de refresh tokens -->

## Preguntas Abiertas
- [ ] ¿Deberíamos manejar la expiración del token en el middleware?
<!-- Anotación humana: Sí, centraliza esto — no lo dejes a cada ruta -->
```

**Criterios de salida** — el plan está listo cuando:
- No quedan preguntas abiertas
- Los compromisos están documentados y acordados
- Las rutas de archivos son específicas (no "algún archivo de auth")
- Los fragmentos clave muestran el enfoque, no solo lo describen

> "El archivo markdown actúa como estado mutable compartido entre tú y el agente." — Boris Tane

---

### Fase 3: Implementación Mecánica

Una vez aprobado el plan, la implementación se convierte en ejecución — no quedan decisiones creativas.

```
Implementa todo lo que está en plan.md.
Trabaja cada elemento secuencialmente.
Marca las tareas como completadas a medida que avanzas con [x].
No te detengas entre tareas para pedir confirmación — continúa hasta terminar.
```

**Retroalimentación durante la implementación**:
- Mantenla concisa: frases cortas o capturas de pantalla, no párrafos
- Las decisiones ya están tomadas — redirige cambios de alcance de vuelta a plan.md
- Si surge algo inesperado: pausa, actualiza plan.md, continúa

**Cambio de mentalidad**: La Fase 3 es mecánica. Todo el pensamiento ocurrió en la Fase 2.

---

### Técnicas Complementarias

| Técnica | Qué | Cuándo |
|---------|-----|--------|
| **Cherry-picking** | Implementar subconjunto de plan.md | Plan demasiado grande, entregar incrementalmente |
| **Recorte de alcance** | Eliminar ítems del plan antes de implementar | Reducir riesgo, enfocarse en lo esencial |
| **Guía basada en referencia** | Apuntar a código existente: "hazlo como auth.ts" | Imponer consistencia |
| **Revertir y re-delimitar** | `git revert` + reiniciar con plan más acotado | El plan salió mal, resetear limpiamente |

---

## Ver También

- [exploration-workflow.md](./exploration-workflow.md) — Explora alternativas antes de planificar
- [../ultimate-guide.md](../ultimate-guide.md) — Sección 2.3 Plan Mode
- [tdd-with-claude.md](./tdd-with-claude.md) — Combina con TDD
- [spec-first.md](./spec-first.md) — Combina con Spec-First
- [iterative-refinement.md](./iterative-refinement.md) — Iteración post-plan
- [task-management.md](./task-management.md) — Registra la ejecución del plan entre sesiones con Tasks API
- [dual-instance-planning.md](./dual-instance-planning.md) — Avanzado: Usa dos instancias de Claude (planificador + implementador) para flujos de trabajo enfocados en calidad
