---
title: "Flujos de Trabajo de Claude Code"
description: "Guías paso a paso para patrones de desarrollo comunes con Claude Code"
tags: [workflow, guide, reference]
---

# Flujos de Trabajo de Claude Code

Guías paso a paso para patrones de desarrollo comunes con Claude Code.

---

## 🔍 Búsqueda y Descubrimiento

### [Dominio de Herramientas de Búsqueda](./search-tools-mastery.md) ⭐ NUEVO

**Domina el arte de la búsqueda de código combinando rg, grepai, Serena y ast-grep**

Aprende cuándo usar cada herramienta, cómo combinarlas para máxima eficiencia, y flujos de trabajo del mundo real incluyendo:
- Explorar codebases desconocidos
- Refactorización a gran escala
- Auditorías de seguridad
- Migraciones de framework
- Optimización de rendimiento

**Temas Clave**:
- Matriz de decisión rápida
- Comparación completa de funcionalidades
- 5 flujos de trabajo combinados
- Benchmarks de rendimiento
- Errores comunes
- Hoja de referencia de selección de herramientas

---

## 🎯 Flujos de Trabajo de Desarrollo

### [Desarrollo Guiado por Plan](./plan-driven.md)

Estructura tareas complejas con el modo de planificación antes de la ejecución.

**Cuándo usar**: Funcionalidades de múltiples pasos, cambios arquitectónicos, incertidumbre sobre el enfoque

### [TDD con Claude](./tdd-with-claude.md)

Flujo de trabajo de Test-Driven Development: escribe tests primero, implementa después.

**Cuándo usar**: Funcionalidad crítica, prevención de regresiones, diseño de API

### [Desarrollo Spec-First](./spec-first.md)

Escribe especificaciones antes del código para mayor claridad en los requisitos.

**Cuándo usar**: Colaboración en equipo, funcionalidades complejas, proyectos con documentación primero

### [Refinamiento Iterativo](./iterative-refinement.md)

Mejora el código a través de múltiples ciclos de refinamiento.

**Cuándo usar**: Mejoras de calidad, optimización de rendimiento, limpieza de código

### [Proyectos Esqueleto](./skeleton-projects.md) ⭐ NUEVO

Usa repositorios existentes y probados como base para nuevos proyectos.

**Cuándo usar**: Iniciar nuevos proyectos, estandarizar patrones del equipo, prototipado rápido desde bases probadas

### [Instrucciones de IA para Equipos](./team-ai-instructions.md)

Escala CLAUDE.md en un equipo multi-desarrollador y multi-herramienta con ensamblaje de módulos basado en perfiles.

**Cuándo usar**: Equipo de 5+ desarrolladores, múltiples herramientas de IA (Claude Code + Cursor/Windsurf), OS mixto

---

## 🎨 Diseño y Contenido

### [De Diseño a Código](./design-to-code.md)

Convierte mockups de diseño (Figma, wireframes) en código funcional.

**Cuándo usar**: Desarrollo frontend, implementación de UI, trabajo con sistemas de diseño

### [Generación de PDF](./pdf-generation.md)

Genera PDFs profesionales usando Quarto/Typst con Claude Code.

**Cuándo usar**: Reportes, documentación, whitepapers, documentos técnicos

### [Pipeline de Preparación de Charlas](./talk-pipeline.md) ⭐ NUEVO

Pipeline de 6 etapas con skills: material crudo → charla estructurada → diapositivas generadas por IA vía Kimi.

**Cuándo usar**: Charlas de conferencia, presentaciones de meetup, charlas técnicas internas — desde artículo, transcripción o notas

### [Configuración de TTS](./tts-setup.md)

Configura Text-to-Speech para las respuestas de Claude Code (integración con Agent Vibes).

**Cuándo usar**: Retroalimentación por audio, accesibilidad, programación manos libres

---

## 🔬 Exploración de Código

### [Flujo de Exploración](./exploration-workflow.md)

Explora y comprende sistemáticamente codebases desconocidos.

**Cuándo usar**: Proyectos nuevos, código legado, vacíos en documentación

**Relacionado**: Consulta [Dominio de Herramientas de Búsqueda](./search-tools-mastery.md) para estrategias avanzadas de exploración multi-herramienta.

---

## Multi-Agente y Avanzado

### [Equipos de Agentes](./agent-teams.md)

Orquesta múltiples agentes especializados trabajando en paralelo en tareas complejas.

**Cuándo usar**: Tareas que se benefician del paralelismo, experiencia especializada o verificación independiente

### [Inicio Rápido de Equipos de Agentes](./agent-teams-quick-start.md)

Guía rápida para configurar tu primer equipo de agentes en menos de 30 minutos.

**Cuándo usar**: Nuevo en patrones multi-agente, quieres experimentar antes de comprometerte con la configuración completa

### [Planificación de Doble Instancia](./dual-instance-planning.md)

Ejecuta Opus para planificación y Sonnet para ejecución en dos instancias coordinadas de Claude Code.

**Cuándo usar**: Funcionalidades complejas que necesitan razonamiento profundo para la arquitectura, ejecución costo-efectiva

### [Agentes Dirigidos por Eventos](./event-driven-agents.md)

Coordina agentes a través de eventos de hooks en lugar de orquestación directa.

**Cuándo usar**: Flujos de trabajo reactivos, automatización disparada por hooks, pipelines de agentes con acoplamiento débil

### [Pipeline de Plan](./plan-pipeline.md)

Pipeline completo de plan de extremo a extremo: /plan-start, /plan-validate, /plan-execute como un flujo de trabajo coherente.

**Cuándo usar**: Cualquier funcionalidad significativa donde el rigor de planificación vale la pena antes de escribir código

### [Gestión de Tareas](./task-management.md)

Seguimiento de tareas multi-sesión con TodoWrite, Tasks API y persistencia de contexto entre sesiones.

**Cuándo usar**: Tareas de larga duración que abarcan múltiples sesiones, coordinación de equipo, backlogs complejos

---

## Guía de Selección Rápida

| Tu Situación | Flujo de Trabajo Recomendado |
|--------------|------------------------------|
| **Nuevo en el codebase** | [Flujo de Exploración](./exploration-workflow.md) + [Dominio de Herramientas de Búsqueda](./search-tools-mastery.md) |
| **Funcionalidad compleja** | [Guiado por Plan](./plan-driven.md) o [Spec-First](./spec-first.md) |
| **Necesitas confiabilidad** | [TDD con Claude](./tdd-with-claude.md) |
| **Refactorización grande** | [Dominio de Herramientas de Búsqueda](./search-tools-mastery.md) |
| **Implementación de UI** | [De Diseño a Código](./design-to-code.md) |
| **Calidad de código** | [Refinamiento Iterativo](./iterative-refinement.md) |
| **Nuevo proyecto desde template** | [Proyectos Esqueleto](./skeleton-projects.md) |
| **Instrucciones de IA para equipo** | [Instrucciones de IA para Equipos](./team-ai-instructions.md) |
| **Documentación** | [Generación de PDF](./pdf-generation.md) |
| **Charla de conferencia desde material crudo** | [Pipeline de Preparación de Charlas](./talk-pipeline.md) |
| **Retroalimentación por audio** | [Configuración de TTS](./tts-setup.md) |
| **Tareas multi-agente** | [Equipos de Agentes](./agent-teams.md) |
| **Primer equipo de agentes** | [Inicio Rápido de Equipos de Agentes](./agent-teams-quick-start.md) |
| **Planificación costo-optimizada** | [Planificación de Doble Instancia](./dual-instance-planning.md) |
| **Automatización dirigida por hooks** | [Agentes Dirigidos por Eventos](./event-driven-agents.md) |
| **Flujo de trabajo completo de plan** | [Pipeline de Plan](./plan-pipeline.md) |
| **Seguimiento multi-sesión** | [Gestión de Tareas](./task-management.md) |

---

## Contribuir

¿Tienes ideas para nuevos flujos de trabajo? Abre un issue o PR en el repositorio principal.

**Estructura de Template para Flujos de Trabajo**:
1. Título y Propósito
2. Cuándo Usar
3. Prerrequisitos
4. Guía Paso a Paso
5. Ejemplos del Mundo Real
6. Errores Comunes
7. Flujos de Trabajo Relacionados

---

**Última actualización**: Marzo 2026
