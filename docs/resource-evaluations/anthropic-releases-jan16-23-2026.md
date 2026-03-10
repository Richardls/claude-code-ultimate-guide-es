# Resumen semanal de releases y anuncios de Anthropic (16-23 de enero de 2026)

**Período cubierto:** 16 de enero - 23 de enero de 2026
**Fecha de evaluación:** 24 de enero de 2026
**Evaluador:** Claude Code Ultimate Guide

---

## Vista general

Esta semana marcó avances significativos para Anthropic, con despliegues importantes de herramientas de producto y una publicación de gobernanza de IA de gran envergadura.

---

## 1. Claude's Constitution -- Revisión mayor

**Fecha:** 21 de enero de 2026
**Tipo:** Anuncio / Documento de gobernanza

### Highlights

- Publicación de una nueva constitución para Claude, reposicionada como documento de gobernanza para guiar los comportamientos del modelo a través de todas las versiones futuras
- Estructura revisada pasando de principios enumerados a un enfoque narrativo detallado que explica el "por qué" detrás de cada directiva, favoreciendo la generalización en lugar de la aplicación mecánica de reglas
- Cuatro prioridades jerarquizadas: seguridad general → ética amplia → conformidad con las guidelines de Anthropic → utilidad genuina
- Documento publicado en acceso libre (licencia CC0 1.0), destinado a ser integrado en futuros modelos y actualizado iterativamente
- Secciones clave: Helpfulness, Claude's Ethics, Anthropic's Guidelines, Being Broadly Safe, Claude's Nature (incluyendo reflexiones sobre la consciencia potencial de Claude)

### Fuentes

- https://www.anthropic.com/news/claude-new-constitution
- https://www-cdn.anthropic.com/f83650a21e480136866a3f504deb76e346f689d4/claudes-constitution.pdf
- https://techcrunch.com/2026/01/21/anthropic-revises-claudes-constitution-and-hints-at-chatbot-consciousness/

---

## 2. Claude Code -- Actualizaciones de producto

**Fechas:** 9-22 de enero de 2026
**Tipo:** Releases de producto
**Versiones cubiertas:** 2.1.9 a 2.1.17

### Features clave por versión

**Versión 2.1.17 (22 de enero)**
- Corrección de crash en procesadores sin soporte AVX

**Versión 2.1.16 (22 de enero)**
- Sistema de gestión de tareas con seguimiento de dependencias
- Gestión nativa de plugins de VSCode
- Reanudación de sesiones OAuth remotas

**Versión 2.1.15 (21 de enero)**
- Mejora de rendimiento de UI con React Compiler
- Notificación de depreciación para npm install

**Versión 2.1.14 (20 de enero)**
- Autocompletado de historial bash con sintaxis bang
- Búsqueda en plugins
- Fijación a versiones git específicas

**Versión 2.1.9 (16 de enero)**
- Auto-umbral MCP configurable con sintaxis auto:N
- Soporte avanzado de PreToolUse hooks
- Variable de entorno CLAUDE_SESSION_ID

**Versiones 2.1.6-2.1.7 (13-14 de enero)**
- Búsqueda de configuración mejorada
- Estadísticas filtradas 7/30 días
- Atributos de sesión URL para commits y PRs

### Breaking Changes

- **Depreciación de npm install** → Transición recomendada hacia `claude install` o instalaciones nativas
- **Migración de URLs OAuth** → console.anthropic.com se convierte en platform.claude.com
- **Eliminación de @-mention MCP** → Usar `/mcp enable <name>` en su lugar

### Mejoras de seguridad/estabilidad

- Corrección de vulnerabilidad permisiva en reglas wildcard de comandos shell
- Fix de fuga de memoria de tree-sitter y acumulación WASM en sesiones largas
- Corrección de riesgo de inyección de comandos en el parsing de bash
- Aumento de timeout de hooks de herramientas: 60s → 10 minutos

### Fuentes

- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://www.gradually.ai/en/changelogs/claude-code/
- https://releasebot.io/updates/anthropic/claude-code

---

## 3. Cowork -- Expansión del preview

**Fechas:** 12 y 16 de enero de 2026
**Tipo:** Feature release (research preview)

### Highlights

**12 de enero**
- Lanzamiento del preview de Cowork en Claude Desktop (solo macOS) para planes Max
- Trae las capacidades agénticas de Claude Code al trabajo de conocimiento no codificado vía VM aislada local

**16 de enero**
- Expansión del preview a planes Pro en Claude Desktop (macOS)
- Integración MCP local completa y acceso a archivos locales vía máquina virtual

### Fuentes

- https://support.claude.com/en/articles/12138966-release-notes
- https://fortune.com/2026/01/13/anthropic-claude-cowork-ai-agent-file-managing-threaten-startups/

---

## 4. Claude Desktop & Plans -- Actualizaciones de acceso

**Fecha:** 16 de enero de 2026
**Tipo:** Actualización de negocio/precios

### Highlights

**Claude Code en planes Team**
- Adición de Claude Code a todos los asientos Standard de los planes Team
- Democratización del acceso a herramientas de codificación agéntica

**Opus 4 y 4.1 depreciados**
- Eliminación de los modelos Opus 4 y 4.1 de los selectores de modelos de Claude y Claude Code
- Migración recomendada hacia Opus 4.5 (rendimiento mejorado a 1/3 del costo)

### Breaking Changes

- Depreciación total de Opus 4/4.1 -- los clientes deben migrar a Opus 4.5 o versiones anteriores vía External Researcher Access Program

### Fuentes

- https://support.claude.com/en/articles/12138966-release-notes

---

## 5. Claude Mobile -- Salud y datos

**Fecha:** 12 de enero de 2026
**Tipo:** Feature release

### Highlights

**Health & Fitness Analytics**
- Claude ahora puede leer y analizar datos de salud/fitness en iOS y Android (planes Pro/Max, solo EE.UU.)
- Generación nativa de gráficos de insights sobre tendencias de actividad, sueño, etc.
- Integraciones beta: HealthEx, Function, Apple Health, Android Health Connect

**HIPAA-ready Enterprise Plans**
- Nueva opción para organizaciones que desean procesar protected health information (PHI)

### Fuentes

- https://support.claude.com/en/articles/12138966-release-notes

---

## 6. Anthropic SDK para Python

**Última versión estable:** v0.72.0 (28 de octubre de 2025)

**Nota:** No se detectó ninguna release del Python SDK esta semana. La última versión agrega soporte de context management (clearing thinking blocks).

### Fuentes

- https://github.com/anthropics/anthropic-sdk-python/releases

---

## Tabla recapitulativa de breaking changes

| Feature | Breaking Change | Migración |
|---------|-----------------|-----------|
| Claude Code npm | Depreciación de npm install | Usar claude install o instalador nativo |
| Opus 4 y 4.1 | Eliminación de selectores de modelos | Actualizar a Opus 4.5 o External Researcher Program |
| URLs de Console | Migración de console.anthropic.com | Usar platform.claude.com |
| MCP @-mention | Eliminación de @-mention de servidores MCP | Usar /mcp enable name |
| Reglas de permisos bash | Matching de wildcard estricto | Revisar reglas según documentación |
| Timeout de hooks | 60s → 10 minutos | Los scripts de ejecución larga ahora toleran más tiempo |

---

## Recursos oficiales

| Fuente | URL |
|--------|-----|
| Blog Anthropic News | https://www.anthropic.com/news |
| Claude Release Notes | https://support.claude.com/en/articles/12138966-release-notes |
| Claude Code GitHub | https://github.com/anthropics/claude-code |
| SDK Python GitHub | https://github.com/anthropics/anthropic-sdk-python |
| Changelog Claude Code | https://www.gradually.ai/en/changelogs/claude-code/ |
| API Docs Platform | https://platform.claude.com/docs/en/release-notes/overview |

---

## Veredicto

Semana densa centrada en estabilidad (fixes de seguridad, memoria), expansión de producto (Cowork, salud) y transparencia de gobernanza (Constitución de Claude). Ningún breaking change crítico pero se requiere atención en las depreciaciones de Opus 4/npm.
