---
title: "Ecosistema de IA: Maximizando Claude Code con Herramientas Complementarias"
description: "Cuándo usar Claude Code vs herramientas de IA complementarias y cómo encadenarlas para flujos de trabajo óptimos"
tags: [ai-ecosystem, guide, workflows, integration]
---

# Ecosistema de IA: Maximizando Claude Code con Herramientas Complementarias

> **Tiempo de lectura**: ~25 minutos
>
> **Propósito**: Esta guía te ayuda a entender cuándo usar Claude Code vs. herramientas de IA complementarias, y cómo encadenarlas para flujos de trabajo óptimos.

---

## Tabla de Contenidos

- [Introducción](#introducción)
- [1. Perplexity AI (Investigación y Fuentes)](#1-perplexity-ai-investigación-y-fuentes)
- [2. Google Gemini (Comprensión Visual)](#2-google-gemini-comprensión-visual)
- [3. Kimi (Generación de PPTX y Documentos Extensos)](#3-kimi-generación-de-pptx-y-documentos-extensos)
- [4. NotebookLM (Síntesis y Audio)](#4-notebooklm-síntesis-y-audio)
- [5. Herramientas de Voz a Texto (Wispr Flow, Superwhisper)](#5-herramientas-de-voz-a-texto-wispr-flow-superwhisper)
- [6. Herramientas Basadas en IDE (Cursor, Windsurf, Cline)](#6-herramientas-basadas-en-ide-cursor-windsurf-cline)
- [6.1 Google Antigravity (IDE Agent-First)](#61-google-antigravity-ide-agent-first)
- [7. Prototipadores de UI (v0, Bolt, Lovable)](#7-prototipadores-de-ui-v0-bolt-lovable)
- [8. Orquestación de Flujos de Trabajo](#8-orquestación-de-flujos-de-trabajo)
- [9. Estrategia de Costos y Suscripciones](#9-estrategia-de-costos-y-suscripciones)
- [10. Claude Cowork (Research Preview)](#10-claude-cowork-research-preview)
- [11. AI Coding Agents Matrix](#11-ai-coding-agents-matrix)
- [11.1 Goose: Alternativa Open-Source (Block)](#111-goose-alternativa-open-source-block)
- [11.2 Perspectivas de Profesionales](#112-perspectivas-de-profesionales)
- [11.3 Cuándo Construir vs Usar](#113-cuándo-construir-vs-usar)
- [11.4 Plataformas de Distribución de Skills](#114-plataformas-de-distribución-de-skills)
- [12. Herramientas de Context Packing](#12-herramientas-de-context-packing)
- [Apéndice: Prompts Listos para Usar](#apéndice-prompts-listos-para-usar)
- [Proveedores Alternativos (Soluciones de la Comunidad)](#proveedores-alternativos-soluciones-de-la-comunidad)

---

## Introducción

### Filosofía: Aumentar, No Reemplazar

Claude Code sobresale en:
- **Razonamiento contextual** a través de codebases completos
- **Implementación multi-archivo** con integración de tests
- **Memoria persistente** mediante archivos CLAUDE.md
- **Automatización CLI** para pipelines de CI/CD
- **Completación de tareas agénticas** con supervisión mínima

Lo que Claude Code no hace bien (por diseño):
- **Búsqueda web en tiempo real con verificación de fuentes** (WebSearch existe pero es limitado)
- **Generación de imágenes** (sin capacidad nativa)
- **Generación de PowerPoint/diapositivas** (sin salida PPTX)
- **Síntesis de audio** (sin TTS)
- **Prototipado en navegador** (sin vista previa visual)

El objetivo no es encontrar herramientas "mejores", sino encadenar la **herramienta correcta para cada paso**.

### La Matriz de Complementariedad

| Tarea | Claude Code | Mejor Alternativa | Por qué |
|-------|-------------|-------------------|---------|
| **Implementación de código** | ✅ El mejor | - | Razonamiento contextual + edición de archivos |
| **Investigación profunda con fuentes** | ⚠️ Limitado | Perplexity Pro | 100+ fuentes verificadas |
| **Imagen → Código** | ⚠️ Limitado | Gemini 2.5+ | Comprensión visual superior |
| **Generación de diapositivas** | ❌ Ninguna | Kimi.com | Exportación PPTX nativa |
| **Resumen en audio** | ❌ Ninguna | NotebookLM | Síntesis estilo podcast |
| **Prototipado en navegador** | ❌ Ninguna | v0.dev, Bolt | Vista previa en vivo |
| **Autocompletado en IDE** | ❌ Ninguna | Copilot, Cursor | Sugerencias en línea |

---

## 1. Perplexity AI (Investigación y Fuentes)

### Diagrama de Complementariedad

El siguiente diagrama ilustra cómo Perplexity y Claude Code se complementan a lo largo del flujo de trabajo de desarrollo:

```mermaid
flowchart TB
    subgraph PERPLEXITY["🔍 PERPLEXITY DOMAIN"]
        direction TB
        P1["Deep Research<br/>100+ sources synthesis"]
        P2["Real-time Information<br/>Latest APIs, versions"]
        P3["Source Verification<br/>Cited, verifiable facts"]
        P4["Spec Generation<br/>Structured requirements"]
    end

    subgraph CLAUDE["⚡ CLAUDE CODE DOMAIN"]
        direction TB
        C1["Contextual Implementation<br/>Full codebase access"]
        C2["Multi-file Editing<br/>Atomic changes"]
        C3["Test Generation<br/>Pattern-aware"]
        C4["CI/CD Integration<br/>Automated pipelines"]
    end

    subgraph OVERLAP["🔄 OVERLAP ZONE"]
        direction TB
        O1["Quick Factual Lookups<br/>→ Use Claude WebSearch"]
        O2["Code Explanation<br/>→ Use Claude (contextual)"]
    end

    P4 -->|"spec.md"| C1

    style PERPLEXITY fill:#e8f4f8,stroke:#0ea5e9
    style CLAUDE fill:#fef3c7,stroke:#f59e0b
    style OVERLAP fill:#f3e8ff,stroke:#a855f7
```

**Idea clave**: Perplexity responde "¿Qué deberíamos construir?" → Claude Code responde "¿Cómo lo construimos aquí?"

### Flujo de Decisión

```mermaid
flowchart LR
    Q["Developer Question"] --> D{Need verified<br/>sources?}
    D -->|Yes| P["Perplexity"]
    D -->|No| D2{Need current<br/>context?}
    D2 -->|Yes| C["Claude Code"]
    D2 -->|No| D3{Quick lookup<br/>or deep research?}
    D3 -->|Quick| CW["Claude WebSearch"]
    D3 -->|Deep| P

    P -->|"spec.md"| C
    CW --> C

    style P fill:#e8f4f8,stroke:#0ea5e9
    style C fill:#fef3c7,stroke:#f59e0b
    style CW fill:#fef3c7,stroke:#f59e0b
```

### Cuándo Usar Perplexity en Lugar de Claude

| Escenario | Usar Perplexity | Usar Claude |
|-----------|----------------|-------------|
| "¿Cuál es la última API de X?" | ✅ | ⚠️ Corte de conocimiento |
| "Compara 5 bibliotecas para auth" | ✅ Fuentes | ⚠️ Puede alucinar |
| "Explica este mensaje de error" | ⚠️ Genérico | ✅ Contextual |
| "Implementa auth en mi codebase" | ❌ Sin archivos | ✅ Acceso completo |

### Características de Perplexity Pro para Desarrolladores

**Modo Deep Research**
- Sintetiza 100+ fuentes en una salida estructurada
- Toma 3-5 minutos pero produce specs completas
- Exportar como markdown → Alimentar a Claude Code

**Selección de Modelo**
- Claude Sonnet 4: Mejor para prosa técnica y documentación
- GPT-4o: Bueno para fragmentos de código
- Sonar Pro: Consultas factuales rápidas

**Funcionalidades Labs**
- Spaces: Contextos de proyecto persistentes
- Bloques de código: Exportaciones con resaltado de sintaxis
- Gráficos: Generados automáticamente a partir de datos

### Flujo de Trabajo de Integración

#### Patrón 1: Investigación → Spec → Código

```
┌─────────────────────────────────────────────────────────┐
│ 1. PERPLEXITY (Deep Research)                           │
│    "Research best practices for JWT refresh tokens      │
│     in Next.js 15. Include security considerations,     │
│     common pitfalls, and library recommendations."      │
│                                                         │
│    → Output: 2000-word spec with sources               │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Export as spec.md
┌─────────────────────────────────────────────────────────┐
│ 2. CLAUDE CODE                                          │
│    > claude                                             │
│    "Implement JWT refresh tokens following spec.md.     │
│     Use the jose library as recommended."               │
│                                                         │
│    → Output: Working implementation with tests         │
└─────────────────────────────────────────────────────────┘
```

#### Patrón 2: Flujo de Trabajo con Paneles Paralelos

Usando tmux o división de terminal:

```bash
# Left pane: Perplexity (browser or CLI)
perplexity "Best practices for rate limiting in Express"

# Right pane: Claude Code (implementing)
claude "Add rate limiting to API. Check spec.md for approach."
```

### Comparación: Claude WebSearch vs Perplexity

| Característica | Claude WebSearch | Perplexity Pro |
|----------------|-----------------|----------------|
| Cantidad de fuentes | ~5-10 | 100+ (Deep Research) |
| Verificación de fuentes | Básica | Citas completas |
| Datos en tiempo real | Sí | Sí |
| Formato de exportación | Texto en contexto | Markdown, bloques de código |
| Mejor para | Consultas rápidas | Investigación exhaustiva |
| Costo | Incluido | $20/mes Pro |

**Recomendación**: Usa Claude WebSearch para verificaciones factuales rápidas. Usa Perplexity Deep Research antes de cualquier implementación significativa que requiera entender el ecosistema.

---

## 2. Google Gemini (Comprensión Visual)

### Casos de Uso para Desarrolladores

**Superpoderes Visuales de Gemini**:
- Mockup de UI → código HTML/CSS/React (90%+ de fidelidad)
- Interpretación de diagramas (diagramas de flujo → Mermaid/código)
- Depuración por captura de pantalla ("¿por qué se ve roto esto?")
- Extracción de design tokens (colores, espaciado desde imágenes)

### Gemini 2.5 Pro para Desarrollo

Lo mejor de su clase para:
- **Conversión de UI compleja**: Subir captura de Figma → Obtener componentes Tailwind
- **Comprensión de diagramas**: Diagramas de arquitectura → Plan de implementación
- **Análisis de errores**: Subir captura de error → Obtener pasos de depuración

Selección de modelo:
- **Gemini 2.5 Pro**: Razonamiento visual complejo, contexto largo
- **Gemini 2.5 Flash**: Tareas visuales rápidas, menor costo

### Flujo de Trabajo de Integración

#### Patrón: Visual → Código

```
┌─────────────────────────────────────────────────────────┐
│ 1. GEMINI 2.5 PRO                                       │
│    Upload: screenshot.png of Figma design               │
│    Prompt: "Convert this to a React component using     │
│            Tailwind CSS. Use semantic HTML and          │
│            include responsive breakpoints."             │
│                                                         │
│    → Output: JSX + Tailwind code                       │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Copy to clipboard
┌─────────────────────────────────────────────────────────┐
│ 2. CLAUDE CODE                                          │
│    > claude                                             │
│    "Refine this component for our Next.js project.      │
│     Add proper TypeScript types, our Button component,  │
│     and connect to the auth context."                   │
│                                                         │
│    → Output: Production-ready component                │
└─────────────────────────────────────────────────────────┘
```

#### Patrón: Diagrama → Plan de Implementación

```
┌─────────────────────────────────────────────────────────┐
│ 1. GEMINI                                               │
│    Upload: architecture-diagram.png                     │
│    Prompt: "Analyze this architecture diagram.          │
│            Output a Mermaid diagram with the same       │
│            structure, and list the components."         │
│                                                         │
│    → Output: Mermaid code + component list             │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Paste mermaid to CLAUDE.md
┌─────────────────────────────────────────────────────────┐
│ 2. CLAUDE CODE                                          │
│    "Implement the UserService component from the        │
│     architecture in CLAUDE.md. Start with the           │
│     interface, then the implementation."                │
│                                                         │
│    → Output: Implemented service                       │
└─────────────────────────────────────────────────────────┘
```

### Alternativas de Generación de Imágenes

Para generar diagramas, mockups o activos visuales:

| Herramienta | Mejor Para | Formato | Calidad |
|-------------|-----------|---------|---------|
| Ideogram 3.0 | Mockups de UI, iconos | PNG, SVG | Alta |
| Recraft v3 | Vectores, logos | SVG, PNG | Muy alta |
| Midjourney | Visuales artísticos | PNG | Artística |
| DALL-E 3 | Conceptos rápidos | PNG | Buena |

**Flujo de trabajo para imágenes generadas**:
1. Genera la imagen con la herramienta de tu elección
2. Sube a Gemini para → conversión a código
3. Refina con Claude Code

---

## 3. Kimi (Generación de PPTX y Documentos Extensos)

### ¿Qué es Kimi?

[Kimi](https://kimi.ai) es el asistente de Moonshot AI, destacado por:
- **Generación nativa de PPTX** (diapositivas reales, no markdown)
- **Contexto de 128K+ tokens** (codebases completos)
- **Diseños adaptados al código** (resaltado de sintaxis en diapositivas)
- **Multilingüe** (excelente chino/inglés)

### Casos de Uso para Desarrolladores

**Generación de Presentaciones**:
- Resumen de PR → presentación para stakeholders
- Documentos de arquitectura → presentación visual
- Spec técnica → diapositivas de onboarding del equipo
- Recorrido por el código → materiales de capacitación

### Flujo de Trabajo de Integración

#### Patrón: Código → Presentación

```
┌─────────────────────────────────────────────────────────┐
│ 1. CLAUDE CODE                                          │
│    "Generate a summary of all changes in the last       │
│     5 commits. Format as markdown with sections:        │
│     Overview, Key Changes, Breaking Changes, Migration."│
│                                                         │
│    → Output: changes-summary.md                        │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Upload to Kimi
┌─────────────────────────────────────────────────────────┐
│ 2. KIMI                                                 │
│    Prompt: "Create a 10-slide presentation from this    │
│            summary for non-technical stakeholders.      │
│            Use business-friendly language.              │
│            Include one slide per major feature."        │
│                                                         │
│    → Output: stakeholder-update.pptx                   │
└─────────────────────────────────────────────────────────┘
```

#### Patrón: Arquitectura → Capacitación

```
┌─────────────────────────────────────────────────────────┐
│ 1. CLAUDE CODE (using /explain or equivalent)           │
│    "Explain the authentication flow in this project.    │
│     Include sequence diagrams (mermaid) and key files." │
│                                                         │
│    → Output: auth-explanation.md with diagrams         │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Upload to Kimi
┌─────────────────────────────────────────────────────────┐
│ 2. KIMI                                                 │
│    "Create an onboarding presentation for new devs.     │
│     20 slides covering the auth system. Include         │
│     code snippets and diagrams where relevant."         │
│                                                         │
│    → Output: auth-onboarding.pptx                      │
└─────────────────────────────────────────────────────────┘
```

### Comparación: Herramientas de Presentación

| Herramienta | Fortalezas | Debilidades | Mejor Para |
|-------------|-----------|------------|-----------|
| **Kimi** | PPTX nativo, adaptado al código | Menos pulido en diseño | Presentaciones técnicas |
| **Gamma.app** | Templates hermosos | Menos soporte de código | Presentaciones de negocio |
| **Tome** | Nativo de IA, visual | Costoso | Marketing |
| **Beautiful.ai** | Templates inteligentes | Manual | Enfocado en diseño |
| **Marp** | Markdown → diapositivas | Estilizado manual | Presentaciones de desarrolladores |

**Recomendación**: Usa Kimi para contenido técnico con código. Usa Gamma para presentaciones de negocio/inversionistas.

---

## 4. NotebookLM (Síntesis y Audio)

### Casos de Uso para Desarrolladores

**Síntesis de Documentación**:
- Sube 50+ archivos → Obtén una comprensión unificada
- Haz preguntas sobre tu codebase
- Genera un resumen en audio para aprender mientras te transportas

**Función de Resumen en Audio**:
- Genera un "podcast" de 10-15 minutos a partir del contenido subido
- Dos presentadores de IA discuten tu documentación
- Perfecto para onboarding o revisar sistemas grandes

### Flujo de Trabajo de Integración

#### Patrón: Codebase → Onboarding en Audio

```
┌─────────────────────────────────────────────────────────┐
│ 1. EXPORT (via Claude Code or manual)                   │
│    "Export all markdown files from docs/ and the        │
│     main README to a single combined-docs.md file."     │
│                                                         │
│    → Output: combined-docs.md (50K tokens)             │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Upload to NotebookLM
┌─────────────────────────────────────────────────────────┐
│ 2. NOTEBOOKLM                                           │
│    - Add combined-docs.md as source                     │
│    - Click "Generate Audio Overview"                    │
│    - Wait 3-5 minutes for generation                    │
│                                                         │
│    → Output: 12-minute audio explaining your system    │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Listen during commute
┌─────────────────────────────────────────────────────────┐
│ 3. BACK TO CLAUDE CODE                                  │
│    "Based on my notes from the audio overview:          │
│     [paste notes]                                       │
│     Help me understand the auth flow in more detail."   │
│                                                         │
│    → Output: Contextual deep-dive                      │
└─────────────────────────────────────────────────────────┘
```

#### Patrón: Síntesis de Múltiples Fuentes

```
┌─────────────────────────────────────────────────────────┐
│ NOTEBOOKLM                                              │
│ Upload multiple sources:                                │
│ - Your codebase docs (combined-docs.md)                 │
│ - Framework documentation (Next.js docs PDF)           │
│ - Related articles (URLs or PDFs)                      │
│                                                         │
│ Ask: "How does our auth implementation compare to       │
│       Next.js best practices?"                         │
│                                                         │
│    → Output: Comparative analysis with citations       │
└─────────────────────────────────────────────────────────┘
```

### Exportar a CLAUDE.md

Después de la síntesis de NotebookLM, exporta las ideas clave a tu proyecto:

```markdown
## Architecture Insights (from NotebookLM synthesis)

### Key Patterns
- Service layer uses repository pattern
- Auth flow follows OAuth2 with PKCE
- State management via React Query

### Potential Issues Identified
- Token refresh logic not documented
- Missing error boundaries in critical paths

### Recommendations
- Add token refresh documentation
- Implement error boundary audit
```

---

## 4.1 Integración MCP de NotebookLM

**Disponible desde**: Claude Code v2.1+ con soporte MCP

**Qué hace**: Consulta tus notebooks de NotebookLM directamente desde Claude Code, manteniendo el contexto de la conversación a través de múltiples preguntas.

### Instalación

```bash
# Install NotebookLM MCP server
claude mcp add notebooklm npx notebooklm-mcp@latest

# Configure profile (optional, add to ~/.zshrc or ~/.bashrc)
export NOTEBOOKLM_PROFILE=standard  # minimal (5 tools) | standard (10 tools) | full (16 tools)

# Verify installation
claude mcp list
# Should show: notebooklm: npx notebooklm-mcp@latest - ✓ Connected
```

**Comparación de perfiles**:

| Perfil | Herramientas | Caso de Uso |
|--------|-------------|-------------|
| `minimal` | 5 | Consultas básicas, entornos con restricción de tokens |
| `standard` | 10 | **Recomendado** - Consultas + gestión de biblioteca |
| `full` | 16 | Avanzado (control del navegador, limpieza, re-autenticación) |

**Desglose detallado de herramientas**:

| Herramienta | minimal | standard | full | Descripción |
|-------------|---------|----------|------|-------------|
| `ask_question` | ✅ | ✅ | ✅ | Consultar notebooks con contexto de conversación |
| `add_notebook` | ✅ | ✅ | ✅ | Agregar notebook a la biblioteca |
| `list_notebooks` | ✅ | ✅ | ✅ | Listar todos los notebooks en la biblioteca |
| `get_notebook` | ✅ | ✅ | ✅ | Obtener detalles del notebook por ID |
| `setup_auth` | ✅ | ✅ | ✅ | Autenticación inicial de Google |
| `select_notebook` | ❌ | ✅ | ✅ | Establecer notebook activo |
| `update_notebook` | ❌ | ✅ | ✅ | Actualizar metadatos del notebook |
| `search_notebooks` | ❌ | ✅ | ✅ | Buscar en la biblioteca por palabras clave |
| `list_sessions` | ❌ | ✅ | ✅ | Listar sesiones de conversación activas |
| `get_health` | ❌ | ✅ | ✅ | Verificar estado de autenticación y configuración |
| `remove_notebook` | ❌ | ❌ | ✅ | Eliminar notebook de la biblioteca |
| `re_auth` | ❌ | ❌ | ✅ | Cambiar cuenta de Google |
| `cleanup_data` | ❌ | ❌ | ✅ | Limpiar datos del navegador y sesiones |
| `get_browser_state` | ❌ | ❌ | ✅ | Inspección manual del estado del navegador |
| `execute_browser_action` | ❌ | ❌ | ✅ | Control manual del navegador |
| `wait_for_element` | ❌ | ❌ | ✅ | Espera manual de elementos del navegador |

### Autenticación

**Importante**: NotebookLM MCP usa un perfil de Chrome aislado, separado de la sesión de tu navegador principal.

```bash
# In Claude Code, first-time setup:
"Log me in to NotebookLM"

# Browser opens automatically for Google authentication
# Select your Google account (pro tip: use authuser=1 for secondary accounts)
# Session persists in: ~/Library/Application Support/notebooklm-mcp/
```

**Configuración multi-cuenta**:

Si tienes múltiples cuentas de Google y quieres usar una específica:

1. **Pre-configurar en el navegador**: Abre `https://notebooklm.google.com/?authuser=1` (cambia el número para diferentes cuentas)
2. Inicia sesión con la cuenta deseada
3. **Luego** ejecuta la autenticación en Claude Code

El MCP almacena las credenciales en un perfil de Chrome aislado, así que las cookies de tu navegador principal no lo afectan.

**Verificar autenticación**:

```bash
"Check NotebookLM health status"

# Expected output after successful auth:
# {
#   "authenticated": true,
#   "account": "your-email@gmail.com",
#   "notebooks": <count>
# }
```

### Construyendo tu Biblioteca de Notebooks

A diferencia de la interfaz web, el MCP trabaja con **enlaces de compartir** en lugar de sincronizar automáticamente todos los notebooks.

**Agregar un notebook**:

```bash
# 1. In NotebookLM web UI:
#    - Open notebook
#    - Click "Share" → "Anyone with the link"
#    - Copy share URL

# 2. In Claude Code:
"Add notebook: https://notebooklm.google.com/notebook/abc123...
Name: LLM Engineer Handbook
Description: Comprehensive guide on LLM engineering practices
Topics: LLM, fine-tuning, RAG, deployment"

# Minimal metadata required - the MCP will analyze content automatically
```

**Listar tu biblioteca**:

```bash
"List my NotebookLM notebooks"

# Shows all added notebooks with topics, use cases, last used
```

**Buscar en la biblioteca**:

```bash
"Search NotebookLM library for: React patterns"

# Returns relevant notebooks based on name, description, topics
```

### Consultando Notebooks

**Consulta directa** (especificando notebook):

```bash
"In LLM Engineer Handbook, how do I implement RAG with embeddings?"

# Claude will:
# 1. Select the specified notebook
# 2. Query NotebookLM with your question
# 3. Return answer with precise citations
# 4. Maintain session_id for follow-up questions
```

**Conversación contextual**:

```bash
# First question
"In Building Large-Scale Web Apps notebook, what are the caching strategies?"

# Follow-up (uses same session_id)
"How would that apply to a Next.js application?"

# Another follow-up
"What about Redis vs in-memory cache trade-offs?"

# Session context is maintained across all queries
```

**Seleccionar notebook activo**:

```bash
"Select LLM Engineer Handbook as active notebook"

# Now you can ask without specifying notebook each time
"What are the fine-tuning techniques?"
"How does DPO compare to RLHF?"
```

### Flujos de Trabajo Avanzados

**Investigación multi-notebook**:

```bash
# Compare insights across notebooks
"What does LLM Engineer Handbook say about embeddings?"
"Now check Playwright Automation guide for testing strategies"
"How can I combine these approaches?"
```

**Actualizar metadatos del notebook**:

```bash
# As you use notebooks, refine their metadata
"Update LLM Engineer Handbook:
 - Add topic: prompt engineering
 - Add use case: When designing LLM architectures"

# This helps Claude auto-select the right notebook for future queries
```

**Gestión de sesiones**:

```bash
"List active NotebookLM sessions"

# Shows all conversation sessions with message counts, age
# Useful to resume previous research threads
```

### Comparación: MCP vs Interfaz Web

| Característica | Integración MCP | Interfaz Web |
|----------------|----------------|--------------|
| Acceso desde Claude Code | ✅ Directo | ❌ Copiar-pegar manual |
| Contexto de conversación | ✅ session_id persistente | ⚠️ Solo chat web |
| Consultas multi-notebook | ✅ Cambio fluido | ⚠️ Navegación manual |
| Generación de audio | ❌ Usar interfaz web | ✅ Nativo |
| Compartir notebooks | ✅ Vía biblioteca | ✅ Nativo |
| Velocidad de consulta | ✅ Instantáneo | ⚠️ Navegación del navegador |

**Mejor práctica**: Usa **MCP para consultas** durante el desarrollo, **interfaz web para generación de audio** durante el onboarding.

### Solución de Problemas

| Problema | Solución |
|----------|----------|
| `notebooklm: not connected` | Ejecuta `source ~/.zshrc` (o reinicia la terminal), luego reinicia Claude Code |
| Lista de notebooks vacía después de autenticación | Estás autenticado pero aún no has agregado notebooks - usa el flujo de trabajo de enlaces de compartir |
| Cuenta de Google incorrecta | Limpiar autenticación: elimina `~/Library/Application Support/notebooklm-mcp/chrome_profile/`, re-autentícate |
| "Tool not found" | Verifica que la variable `NOTEBOOKLM_PROFILE` esté configurada correctamente |
| Errores de rate limit | Espera 24h o re-autentícate con una cuenta de Google diferente |

**Verificar configuración MCP**:

```bash
# View your .claude.json MCP config
cat ~/.claude.json | jq '.mcpServers.notebooklm'

# Should show:
# {
#   "type": "stdio",
#   "command": "npx",
#   "args": ["notebooklm-mcp@latest"],
#   "env": {}
# }
```

### Ejemplo: Flujo de Trabajo de Onboarding

```bash
# Day 1: Setup
"Log me in to NotebookLM"
"Add notebook: <share-link-1> - Codebase Architecture"
"Add notebook: <share-link-2> - API Documentation"

# Day 2: Research
"In Codebase Architecture, what's the auth flow?"
"How does that integrate with the API docs?"
"Select API Documentation notebook"
"What are the rate limiting strategies?"

# Week 2: Advanced
"Search library for: database patterns"
"In Database Patterns notebook, explain connection pooling"
"How would I implement this in our codebase?"
```

---

## 4.2 Funcionalidades Avanzadas (Perfil Full)

**Cuándo usar el perfil `full`**:
- Necesitas cambiar de cuentas de Google frecuentemente (`re_auth`)
- Quieres limpiar datos del MCP sin eliminar archivos manualmente (`cleanup_data`)
- Necesitas eliminar notebooks de la biblioteca (`remove_notebook`)
- Depuración avanzada que requiere control manual del navegador

**Habilitar perfil full**:

```bash
# Add to ~/.zshrc or ~/.bashrc
export NOTEBOOKLM_PROFILE=full

# Restart Claude Code
```

### Eliminar Notebook de la Biblioteca

```bash
"Remove notebook: LLM Engineer Handbook"

# Or by ID:
"Remove notebook with ID: llm-engineer-handbook"
```

**Caso de uso**: Ordenar la biblioteca, eliminar notebooks desactualizados, corregir entradas duplicadas.

### Re-autenticación (Cambio de Cuenta)

**Escenario**: Quieres cambiar de tu cuenta personal de Google a la cuenta de trabajo.

```bash
"Re-authenticate NotebookLM with different account"

# Browser opens, select different Google account
# New credentials saved, old session cleared
```

**Diferencia vs `setup_auth`**:
- `setup_auth`: Autenticación por primera vez
- `re_auth`: Cambiar cuentas (limpia la sesión existente)

**Importante**: Después de re-autenticarte, tu biblioteca de notebooks se **preserva** (almacenada localmente), pero necesitarás verificar el acceso a los notebooks (deben estar compartidos con la nueva cuenta).

### Limpieza de Datos

**Escenario**: Empezar de cero, limpiar todos los datos del MCP (autenticación, biblioteca, perfil del navegador).

```bash
"Clean up NotebookLM MCP data"

# Options:
# - preserve_library: Keep notebook metadata (default: false)
# - confirm: Safety confirmation (default: false)
```

**Qué se elimina**:
- Perfil del navegador (`~/Library/Application Support/notebooklm-mcp/chrome_profile/`)
- Cookies de autenticación
- Sesiones activas
- Biblioteca de notebooks (a menos que `preserve_library=true`)

**Cuándo usarlo**:
- Problemas de autenticación no resueltos con re-auth
- Conflictos o corrupción del navegador
- Empezar de cero después de pruebas
- Antes de desinstalar el MCP

**Ejemplo**:

```bash
"Clean NotebookLM data but keep my library"
# → cleanup_data(preserve_library=true, confirm=true)

"Completely reset NotebookLM MCP"
# → cleanup_data(preserve_library=false, confirm=true)
```

### Control Manual del Navegador

**Herramientas de depuración avanzada** (solo perfil full):

**1. Obtener estado del navegador**:

```bash
"Show NotebookLM browser state"

# Returns: current_url, cookies, local_storage, session_storage
```

**2. Ejecutar acción del navegador**:

```bash
"Navigate NotebookLM browser to specific notebook URL"
"Click element in NotebookLM browser"
"Type text in NotebookLM browser"
```

**3. Esperar elemento**:

```bash
"Wait for element to load in NotebookLM browser"
```

**Caso de uso**: Depurar problemas de autenticación, inspeccionar el estado del navegador durante fallos, navegación manual de notebooks.

---

## 4.3 Opciones del Navegador (Todos los Perfiles)

Controla el comportamiento del navegador para consultas y autenticación.

### Opciones Disponibles

```javascript
{
  // Visibility
  "headless": true,        // Run without visible window (default: true)
  "show": false,          // Show browser window (default: false)

  // Performance
  "timeout_ms": 30000,    // Operation timeout (default: 30000)

  // Viewport
  "viewport": {
    "width": 1920,        // Default: 1920
    "height": 1080        // Default: 1080
  },

  // Stealth mode (human-like behavior)
  "stealth": {
    "enabled": true,           // Master switch (default: true)
    "human_typing": true,      // Simulate typing speed (default: true)
    "random_delays": true,     // Random pauses (default: true)
    "mouse_movements": true,   // Realistic mouse moves (default: true)
    "typing_wpm_min": 160,     // Min typing speed (default: 160)
    "typing_wpm_max": 240,     // Max typing speed (default: 240)
    "delay_min_ms": 100,       // Min delay between actions (default: 100)
    "delay_max_ms": 400        // Max delay between actions (default: 400)
  }
}
```

### Ejemplos de Uso

**Depurar autenticación visualmente**:

```bash
"Log me in to NotebookLM with visible browser"

# Claude calls: setup_auth(show_browser=true)
```

**Timeout personalizado para conexiones lentas**:

```bash
"Ask NotebookLM (with 60s timeout): What are the main concepts?"

# Claude calls: ask_question(timeout_ms=60000, ...)
```

**Desactivar stealth para consultas más rápidas** (si los rate limits no son una preocupación):

```bash
# Advanced: requires direct tool call (not natural language)
ask_question(
  question="...",
  browser_options={
    "stealth": {"enabled": false},
    "timeout_ms": 10000
  }
)
```

**Cuándo personalizar**:
- **Mostrar navegador**: Depurar problemas de autenticación, verificar selección de cuenta
- **Aumentar timeout**: Red lenta, notebooks grandes, consultas complejas
- **Desactivar stealth**: Pruebas locales, depuración, prioridad de velocidad
- **Viewport personalizado**: Probar UI responsiva de notebooks (raro)

---

## 4.4 Gestión de Sesiones

NotebookLM MCP mantiene el contexto de la conversación a través de consultas mediante `session_id`.

### Cómo Funcionan las Sesiones

```bash
# First query → Creates session
"In LLM Engineer Handbook, what is RAG?"
# → Returns session_id: "abc123"

# Follow-up → Uses same session
"How does it compare to fine-tuning?"
# → Uses session_id: "abc123" automatically

# Another notebook → New session
"In Playwright Guide, how do I test?"
# → New session_id: "xyz789"
```

**Propiedades de sesión**:
- **Automático**: Claude gestiona el session_id para preguntas de seguimiento
- **Con alcance**: Una sesión por notebook por conversación
- **Timeout**: 15 minutos de inactividad (configurable)
- **Máximo de sesiones**: 10 concurrentes (configurable)

### Listar Sesiones Activas

```bash
"List my active NotebookLM sessions"

# Returns:
# - session_id
# - notebook_name
# - age_seconds
# - message_count
# - last_activity (timestamp)
```

**Caso de uso**: Retomar hilos de investigación previos, entender el historial de consultas, depurar problemas de contexto.

### Control Manual de Sesiones

**Retomar sesión específica**:

```bash
"Continue NotebookLM session abc123 with question: What about embeddings?"

# Claude calls: ask_question(session_id="abc123", question="...")
```

**Forzar nueva sesión** (ignorar contexto):

```bash
"Ask NotebookLM in fresh session: What is RAG?"

# Claude omits session_id to create new session
```

**Limpieza de sesiones**:

Las sesiones expiran automáticamente después de 15 minutos. Limpieza manual vía `cleanup_data`.

---

## 4.5 Mejores Prácticas de Gestión de Biblioteca

### Organizando Notebooks

**Convenciones de nombres**:

```bash
# Good: Descriptive, searchable
"LLM Engineer Handbook"
"Playwright Testing Guide"
"Next.js Architecture Patterns"

# Bad: Vague, unhelpful
"Notebook 1"
"My Docs"
"Tech Stuff"
```

**Estrategia de temas**:

```bash
# Specific, hierarchical
topics: ["RAG", "embeddings", "vector databases", "LLM fine-tuning"]

# Too broad
topics: ["AI", "programming"]
```

**Casos de uso** (ayuda a Claude a seleccionar automáticamente):

```bash
# Action-oriented
use_cases: [
  "When implementing RAG systems",
  "For fine-tuning LLM models",
  "To understand embeddings architecture"
]
```

### Flujo de Trabajo de Refinamiento de Metadatos

Después de usar un notebook, refina sus metadatos:

```bash
# Initial add (minimal)
"Add notebook: <url>
Name: TypeScript Guide
Description: TypeScript best practices
Topics: TypeScript, types"

# After usage (refine)
"Update TypeScript Guide:
 - Add topic: generics
 - Add topic: utility types
 - Add use case: When designing type-safe APIs
 - Add tag: advanced"
```

### Búsqueda y Descubrimiento

**Búsqueda por palabras clave**:

```bash
"Search library for: React hooks"
"Search library for: testing"
"Search library for: architecture patterns"
```

**Selección inteligente** (Claude decide):

```bash
"Which notebook should I consult about database design?"
# Claude searches library, proposes best match

"I need help with TypeScript generics"
# Claude auto-selects TypeScript Guide if metadata matches
```

### Ciclo de Vida del Notebook

```bash
# 1. Add
"Add notebook: <url> - Name: X, Description: Y, Topics: Z"

# 2. Use
"In X notebook, ask: ..."

# 3. Refine
"Update X: Add topic: ..., Add use case: ..."

# 4. Archive (full profile)
"Remove notebook: X"  # If outdated or duplicate
```

### Costo

**Gratis**: NotebookLM (incluyendo la integración MCP) es gratis con cuenta de Google

**Límites**:
- Nivel gratuito: 100 notebooks, 50 fuentes por notebook, 500K palabras, 50 consultas diarias
- Google AI Premium/Ultra: Límites 5x más altos

---

## 5. Herramientas de Voz a Texto (Wispr Flow, Superwhisper)

**Filosofía**: "Vibe coding" -- dicta la intención, deja que la IA implemente

La entrada por voz ofrece ~4x la velocidad de escritura (~150 WPM vs ~40 WPM) con un contexto más rico.
Dices más cuando no tienes que escribirlo.

### Comparación de Herramientas

| Herramienta | Procesamiento | Latencia | Privacidad | Precio | Plataforma |
|-------------|--------------|----------|-----------|--------|------------|
| **Wispr Flow** | Cloud | ~500ms | Certificado SOC 2 | $12/mes | Mac, Win, iOS |
| **Superwhisper** | Local | 1-2s | 100% offline | ~$50 pago único | Solo Mac |
| **MacWhisper** | Local | Variable | 100% offline | $49 pago único | Solo Mac |

### Cuándo la Voz + Claude Code Brilla

| Escenario | Por qué gana la voz |
|-----------|---------------------|
| Volcados largos de contexto | Naturalmente incluyes restricciones, casos límite, contexto de negocio |
| Lluvia de ideas | Menos auto-filtrado, más ideas en bruto |
| Gestión multi-agente | Dicta a 3-4 sesiones de Claude simultáneamente |
| Accesibilidad | RSI, limitaciones de movilidad, fatiga visual |

### Flujo de Trabajo de Vibe Coding

1. Abre Claude Code o Cursor
2. Activa la voz (atajo de Wispr o dictado del sistema)
3. Dicta naturalmente: "Necesito un componente que muestre estadísticas de usuario,
   debería tener paginación porque tenemos miles de usuarios,
   y ordenamiento por nombre o fecha de registro, usa nuestro setup existente de Tailwind"
4. Deja que Claude procese la entrada verbal
5. Itera vocalmente: "Agrega estado de carga y manejo de errores"

### Ventajas y Desventajas

| Ventaja | Limitación |
|---------|-----------|
| ~4x entrada más rápida | ~3x salida más verbosa |
| Contexto más rico | Privacidad en la nube (Wispr) |
| Estado de flujo preservado | ~800MB de overhead en RAM |
| Expresión natural | Términos técnicos necesitan entrenamiento |

### Recomendación

| Perfil | Herramienta |
|--------|------------|
| Productividad primero | Wispr Flow Pro ($12/mes) |
| Privacidad requerida | Superwhisper (Mac) |
| Consciente del presupuesto | MacWhisper ($49 pago único) |
| Usuario de Windows | Esperar mejoras de estabilidad de Wispr |

**Consejo pro**: Para prompts complejos, considera un paso de "refinamiento" para comprimir
la entrada verbal verbosa en prompts estructurados antes de enviarlos a Claude.
Mira el template de skill `/voice-refine` en `examples/skills/`.

---

## 5.1 Herramientas de Texto a Voz (Agent Vibes)

**Filosofía**: La narración audible libera tus ojos para hacer multitarea

Texto a voz agrega narración de audio a las respuestas de Claude Code, permitiendo:
- **Revisiones de código mientras haces multitarea** (escucha mientras revisas diffs visualmente)
- **Sesiones largas de depuración** (las notificaciones de audio te mantienen informado)
- **Accesibilidad** (discapacidad visual, fatiga visual, RSI)
- **Monitoreo en segundo plano** (alertas de errores/completación)

### Herramienta: Agent Vibes (Servidor MCP de la Comunidad)

**Estado**: Integración opcional (no es una funcionalidad oficial de Claude Code)
**Costo**: 100% gratis (TTS offline)
**Mantenimiento**: Impulsado por la comunidad (Paul Preibisch)

| Característica | Valor |
|----------------|-------|
| **Proveedor** | Piper TTS (neural offline) + macOS Say (nativo) |
| **Voces** | 15+ (12 inglés, 4 francés incluyendo 124 multi-hablantes) |
| **Calidad** | ⭐️⭐️⭐️⭐️ (Piper medium), ⭐️⭐️⭐️⭐️⭐️ (Piper high) |
| **Latencia** | ~280ms (Piper medium), ~50ms (macOS Say) |
| **Espacio en disco** | ~1.3GB (Piper + voces + efectos de audio) |
| **Instalación** | ~18 minutos (5 fases, interactivo) |

### Cuándo TTS Brilla

| Escenario | Beneficio |
|-----------|----------|
| Revisiones de código | Escucha el análisis de Claude mientras ves el código |
| Tareas de larga duración | Notificación de audio cuando tests/builds completan |
| Sesiones de depuración | Alertas de error sin revisar constantemente la pantalla |
| Modo de aprendizaje | Narración bilingüe (idioma principal + idioma objetivo) |
| Programación en pareja | Una persona codifica, ambos escuchan el feedback de Claude |

### Ventajas y Desventajas

| Ventaja | Limitación |
|---------|-----------|
| 100% offline | Sin voces de calidad cloud (vs ElevenLabs) |
| Costo cero | ~280ms de latencia (vs macOS Say instantáneo) |
| Multi-idioma (50+) | ~1GB de espacio en disco para modelos de voz |
| 124 voces disponibles | La instalación requiere Homebrew, Bash 5.x |

### Inicio Rápido

**Instalación**: [Flujo de Trabajo de Configuración TTS](./workflows/tts-setup.md) (18 min)

**Uso básico**:
```bash
# In Claude Code
/agent-vibes:whoami          # Check current voice & provider
/agent-vibes:list            # List all 15 voices
/agent-vibes:switch fr_FR-tom-medium  # French male voice

# Test
> "Say hello in French"  # Audio narration plays
```

**Silenciar temporalmente**:
```bash
/agent-vibes:mute    # Silent work
# ... focus time ...
/agent-vibes:unmute  # Re-enable
```

### Recomendación

| Perfil | Configuración |
|--------|--------------|
| **Revisor de código** | ✅ Instalar con `fr_FR-tom-medium`, `verbosity: low` |
| **Trabajador enfocado** | ⚠️ Instalar pero silenciar por defecto, activar para notificaciones |
| **Consciente de la batería** | Usar proveedor macOS Say (instantáneo, menor calidad) |
| **Espacio de trabajo público** | ❌ Omitir TTS (distracción auditiva para otros) |

### Documentación Completa

- **[Guía de Integración Agent Vibes](../examples/integrations/agent-vibes/README.md)** - Descripción general, comandos, casos de uso
- **[Guía de Instalación](../examples/integrations/agent-vibes/installation.md)** - Procedimiento de configuración de 18 minutos
- **[Catálogo de Voces](../examples/integrations/agent-vibes/voice-catalog.md)** - 15 voces con muestras de audio
- **[Solución de Problemas](../examples/integrations/agent-vibes/troubleshooting.md)** - Problemas comunes y soluciones

**Recursos**:
- GitHub: https://github.com/paulpreibisch/AgentVibes
- Muestras de Voces: https://rhasspy.github.io/piper-samples/

---

## 6. Herramientas Basadas en IDE (Cursor, Windsurf, Cline)

> **Comparación Técnica**: Para una comparación objetiva de Claude Code vs 22+ alternativas a través de 11 criterios (soporte MCP, Skills, Commands, Subagents, Plan Mode), consulta la [AI Coding Agents Matrix](https://coding-agents-matrix.dev/) (actualizada en enero 2026).

### Cuándo las Herramientas de IDE Complementan a Claude Code

| Escenario | Usar Herramienta IDE | Usar Claude Code |
|-----------|---------------------|-----------------|
| Ediciones rápidas en línea | ✅ Más rápido | ⚠️ Cambio de contexto |
| Autocompletado mientras escribes | ✅ Esencial | ❌ No disponible |
| Refactorización multi-archivo | ⚠️ Limitada | ✅ Superior |
| Entender codebase grande | ⚠️ Limitada | ✅ Mejor contexto |
| Automatización CI/CD | ❌ Manual | ✅ Nativo |

### Flujo de Trabajo Híbrido

**Sesión matutina (estratégica)**:
```bash
claude "Review the auth module and suggest improvements"
# Claude analyzes, suggests multi-file refactoring plan
```

**Durante la codificación (táctico)**:
```
# In Cursor/VS Code with Copilot
# Quick autocomplete, inline suggestions
# Small function implementations
```

**Antes del commit (validación)**:
```bash
claude "Review my changes and suggest tests"
# Claude reviews diff, generates comprehensive tests
```

### Ruta de Migración Real: Cursor → Windsurf → Claude Code

> **Fuente**: [Blog de Ingeniería Zadig&Voltaire](https://tech.zadig-et-voltaire.com/blog/migration-nuxt/) — Benjamin Calef, Feb 2026

Un equipo de 6 personas en Zadig&Voltaire documentó su adopción secuencial de herramientas durante una reconstrucción de e-commerce de 6 meses (julio 2025 - enero 2026):

| Fase | Herramienta | Observación |
|------|-----------|-------------|
| Julio 2025 | Cursor | Flujo de trabajo de co-construcción, sugerencias en línea |
| Ago 2025 | Windsurf | Paradigma similar, UX ligeramente diferente |
| Ago 2025 | **Claude Code** | Comprensión contextual de todo el codebase - momento de pivote |
| Nov 2025 | Claude Opus 4.5 | Salto en comprensión del modelo, generación de código confiable |

El equipo reportó que el pivote a Claude Code fue impulsado por el **contexto a nivel de codebase** en lugar de edición a nivel de archivo. Luego integraron skills personalizados (`zv-commit`, `zv-code-review`, `zv-jira`, `zv-jira-qa`) y skills de la comunidad desde [skills.sh](https://skills.sh/) para estandarizar sus flujos de trabajo.

**Advertencia**: Las ganancias de rendimiento reportadas (-33% LOC, -63% LCP) son atribuibles principalmente a la migración a Nuxt 3 en sí, no al tooling de IA. La ruta de migración de herramientas es la perspectiva transferible.

### Integración Específica con Cursor

Los `.cursor/rules` de Cursor pueden reflejar tu CLAUDE.md:

```markdown
# .cursor/rules
# Mirror from CLAUDE.md for consistency

## Conventions
- Use TypeScript strict mode
- Prefer named exports
- Test files: *.test.ts

## Patterns
- Services use dependency injection
- Components use render props for flexibility
```

### Sincronización de Configuración Multi-IDE

Cuando tu equipo usa múltiples herramientas de codificación con IA (Claude Code + Cursor + Copilot), mantener convenciones consistentes entre todas las herramientas se convierte en un desafío.

#### El Problema

| Herramienta | Archivo de Configuración | Formato |
|-------------|------------------------|---------|
| Claude Code | `CLAUDE.md` | Markdown + @imports |
| Cursor | `.cursorrules` | Markdown plano |
| Codex/ChatGPT | `AGENTS.md` | Estándar AGENTS.md |
| Copilot | `.github/copilot-instructions.md` | Específico de GitHub |

**Sin sincronización**: Cada archivo diverge independientemente → comportamiento inconsistente de la IA entre herramientas.

#### Solución 1: @import Nativo (Recomendado para Claude Code)

Claude Code soporta imports `@path/to/file.md` de forma nativa:

```markdown
# CLAUDE.md
@docs/conventions/coding-standards.md
@docs/conventions/architecture.md
```

**Pros**: Nativo, sin paso de build, mantenido por Anthropic
**Contras**: Cursor/.cursorrules no soporta @import

#### Solución 2: Generación Basada en Script (Equipos Multi-IDE)

Para equipos que necesitan **convenciones idénticas en todos los IDEs**:

```
docs/ai-instructions/           # Source of truth
├── core.md                     # Shared conventions
├── claude-specific.md          # Claude Code additions
├── cursor-specific.md          # Cursor additions
└── codex-specific.md           # AGENTS.md additions

        ↓ sync script (bash/node)

CLAUDE.md     = core + claude-specific
.cursorrules  = core + cursor-specific
AGENTS.md     = core + codex-specific
```

**Script de sincronización de ejemplo** (bash):

```bash
#!/bin/bash
CORE="docs/ai-instructions/core.md"

cat "$CORE" > CLAUDE.md
echo -e "\n---\n" >> CLAUDE.md
cat "docs/ai-instructions/claude-specific.md" >> CLAUDE.md

cat "$CORE" > .cursorrules
echo -e "\n---\n" >> .cursorrules
cat "docs/ai-instructions/cursor-specific.md" >> .cursorrules
```

**Cuándo usar este enfoque**:
- Equipo con preferencias mixtas de IDE (Claude Code + Cursor + VS Code)
- Necesidad de imponer convenciones idénticas en todas las herramientas
- Validación CI/CD de instrucciones de IA

#### ⚠️ Estado de Soporte de AGENTS.md

**Claude Code NO soporta nativamente AGENTS.md** ([GitHub issue #6235](https://github.com/anthropics/claude-code/issues/6235), 171 comentarios, aún abierto a febrero 2026).

**Solución alternativa**: Enlace simbólico `ln -s AGENTS.md .claude/CLAUDE.md`

El estándar AGENTS.md es soportado por: Cursor, Windsurf, Cline, GitHub Copilot. Consulta [AI Coding Agents Matrix](https://coding-agents-matrix.dev) para compatibilidad completa.

### Exportar desde el IDE a Claude

Cuando necesitas el análisis más profundo de Claude:

1. Selecciona código en el IDE
2. Copia con contexto (ruta del archivo, números de línea)
3. Pega en Claude con: "Analiza esto y sugiere mejoras arquitectónicas"

---

## 6.1 Google Antigravity (IDE Agent-First)

> **Fuente**: [Google Codelabs](https://codelabs.developers.google.com/getting-started-google-antigravity), [Google Cloud Blog](https://cloud.google.com/blog/topics/developers-practitioners/choosing-antigravity-or-gemini-cli), reseñas de la comunidad (Feb 2026)

Google Antigravity es un **IDE agent-first** (fork de VS Code) lanzado a finales de 2025. A diferencia de las herramientas de IDE tradicionales que agregan IA a un editor, Antigravity hace de los agentes autónomos la interfaz principal -- los desarrolladores supervisan a través de una UI estilo centro de control en lugar de escribir código directamente.

### Claude Code vs Antigravity: Dos Filosofías

| Dimensión | Claude Code | Google Antigravity |
|-----------|-------------|-------------------|
| **Paradigma** | Terminal-first, nativo de CLI | Agent-first, nativo de IDE |
| **Control del desarrollador** | Aprobación explícita por edición | Mayor autonomía del agente |
| **Modelo de contexto** | A nivel de codebase vía CLAUDE.md | Multi-superficie (editor + navegador + terminal) |
| **Multi-agente** | Agent Teams (v2.1+) | Orquestación multi-agente integrada |
| **CI/CD** | Nativo (headless, pipelines) | Aún no maduro |
| **Perfil de riesgo** | Predecible, conservador | Mayor autonomía = mayor riesgo de exceso |
| **Formato de skills** | `.claude/skills/` (YAML frontmatter) | Basado en directorios, ecosistema diferente |
| **Modelos** | Claude (Anthropic) | Multi-modelo (Gemini, Claude, Liquid AI) |

### Puente: antigravity-claude-proxy

Un [paquete npm](https://www.npmjs.com/package/antigravity-claude-proxy) de la comunidad expone una API compatible con Anthropic respaldada por el servicio Cloud Code de Antigravity. Esto permite a los desarrolladores usar modelos Claude a través de la interfaz de Antigravity, o encadenar ambas herramientas en un solo flujo de trabajo.

### Cuándo Considerar Antigravity

| Escenario | Recomendación |
|-----------|--------------|
| Prototipado rápido ("vibe coding") | Antigravity (mayor autonomía, feedback visual) |
| Código de producción con CI/CD | Claude Code (predecible, headless, nativo de pipelines) |
| Experimentación multi-modelo | Antigravity (~150 modelos vía OpenRouter) |
| Estandarización del equipo | Claude Code (CLAUDE.md, skills, ecosistema de hooks) |
| Desarrolladores no-CLI | Antigravity (nativo de IDE, menos fricción con la terminal) |

### Ventajas y Desventajas a Conocer

**Fortalezas de Antigravity**: Contexto visual más amplio (los agentes "ven" navegador + editor), orquestación paralela de agentes, menor barrera para desarrolladores no-CLI.

**Debilidades de Antigravity**: Mayor sobrecarga cognitiva (monitorear múltiples agentes), comportamiento menos predecible, CI/CD no maduro, riesgo de operaciones destructivas cuando los agentes actúan autónomamente.

**En resumen**: Claude Code optimiza para **predecibilidad e integración con flujos de trabajo existentes de desarrolladores**. Antigravity optimiza para **máxima autonomía del agente con trade-offs experimentales**. Sirven a diferentes filosofías -- elige basándote en tu tolerancia al riesgo y preferencias de flujo de trabajo.

---

## 7. Prototipadores de UI (v0, Bolt, Lovable)

### Cuándo Usar Prototipadores

| Escenario | Usar Prototipador | Usar Claude Code |
|-----------|------------------|-----------------|
| "Construir una landing page" | ✅ v0 (visual) | ⚠️ Sin vista previa |
| "Agregar formulario a app existente" | ⚠️ Se necesita contexto | ✅ Tiene contexto |
| "Iteración rápida de UI" | ✅ Vista previa en vivo | ⚠️ Más lento |
| "Coincidir con design system" | ⚠️ Genérico | ✅ Lee tus tokens |

### Comparación de Herramientas

| Herramienta | Fortalezas | Stack | Mejor Para |
|-------------|-----------|-------|-----------|
| **v0.dev** | Shadcn/Tailwind | React | Prototipos de componentes |
| **Bolt.new** | Scaffold de app completa | Varios | MVPs rápidos |
| **Lovable** | Diseño a código | React | Entrega de diseñador |
| **WebSim** | UI experimental | Web | Exploración creativa |

### Flujo de Trabajo de Integración

#### Patrón: Prototipo → Producción

```
┌─────────────────────────────────────────────────────────┐
│ 1. V0.DEV                                               │
│    Prompt: "A user profile card with avatar,            │
│            stats, and action buttons"                   │
│                                                         │
│    → Output: React + Shadcn component preview          │
│    → Export: Copy code                                 │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Paste to clipboard
┌─────────────────────────────────────────────────────────┐
│ 2. CLAUDE CODE                                          │
│    "Adapt this v0 component for our Next.js app:        │
│     - Use our existing Button, Avatar components        │
│     - Add TypeScript types matching User interface      │
│     - Connect to getUserProfile API endpoint            │
│     - Add loading and error states"                     │
│                                                         │
│    → Output: Production-ready integrated component     │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Orquestación de Flujos de Trabajo

### El Pipeline Completo

Para máxima eficiencia, encadena las herramientas en este orden:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PLANNING PHASE                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  [PERPLEXITY]              [GEMINI]              [NOTEBOOKLM]       │
│  Deep Research             Diagram Analysis       Doc Synthesis      │
│  "Best practices for..."   Upload architecture   Upload all docs     │
│       ↓                         ↓                      ↓             │
│  spec.md                   mermaid + plan        audio overview      │
│                                                                      │
└────────────────────────────────┬────────────────────────────────────┘
                                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│                      IMPLEMENTATION PHASE                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  [CLAUDE CODE]                          [IDE + COPILOT]             │
│  Multi-file implementation              Inline autocomplete          │
│  "Implement per spec.md..."             Quick edits while typing    │
│       ↓                                       ↓                      │
│  Working code + tests                   Polished code               │
│                                                                      │
└────────────────────────────────┬────────────────────────────────────┘
                                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│                       DELIVERY PHASE                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  [CLAUDE CODE]                          [KIMI]                       │
│  PR description                         Stakeholder deck             │
│  /release-notes                         "Create slides from..."     │
│       ↓                                       ↓                      │
│  GitHub PR                              presentation.pptx           │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Templates de Sesión

#### Feature con Mucha Investigación

```bash
# 1. Research (Perplexity - 10 min)
# "Best practices for WebSocket implementation in Next.js 15"
# → Export to websocket-spec.md

# 2. Implementation (Claude Code - 40 min)
claude
> "Implement WebSocket following websocket-spec.md.
   Add to src/lib/websocket/. Include reconnection logic."

# 3. Stakeholder update (Kimi - 5 min)
# Upload: changes + demo screenshots
# → Generate 5-slide update deck
```

#### Feature Visual Intensiva

```bash
# 1. UI Prototype (v0 - 10 min)
# Generate dashboard layout

# 2. Visual refinement (Gemini - 5 min)
# Upload Figma polish → Get final code

# 3. Integration (Claude Code - 30 min)
claude
> "Integrate this dashboard component.
   Connect to our data fetching hooks.
   Add proper TypeScript types."
```

#### Onboarding en Nuevo Codebase

```bash
# 1. Audio overview (NotebookLM - 15 min)
# Upload all docs → Generate audio → Listen

# 2. Deep questions (Claude Code - 20 min)
claude
> "I just listened to an overview of this codebase.
   Help me understand the payment flow in detail."

# 3. First contribution (Claude Code - 30 min)
claude
> "Add a new endpoint to the payments API.
   Follow the patterns I see in existing endpoints."
```

---

### 8.1 Sistemas de Orquestación Multi-Agente

Al escalar más allá de sesiones individuales de Claude Code, los sistemas de orquestación externos coordinan múltiples agentes concurrentes.

#### Descripción General

| Sistema | Propósito | Backend | Madurez | Monitoreo |
|---------|----------|---------|---------|-----------|
| **Gas Town** | Gestor de workspace multi-agente | Instancias de Claude Code | Experimental | agent-chat (SSE + SQLite) |
| **multiclaude** | Generador de agentes auto-hospedado | Agentes de Claude Code | Desarrollo activo (383⭐) | agent-chat (logs JSON) |
| **agent-chat** | UI de monitoreo en tiempo real | N/A (lee logs) | Temprano (v0.2.0) | Dashboard |

#### Gas Town (Steve Yegge)

**Qué es**: Orquestador que gestiona docenas de instancias de Claude Code con roles inspirados en Mad Max:
- **Mayor**: Coordinador central, genera trabajo, delega tareas
- **Polecats**: Trabajos de workers efímeros que realizan tareas de codificación
- **Witness**: Supervisa workers, ayuda cuando se quedan trabados
- **Refinery**: Gestiona la cola de merge, resuelve conflictos

**Puntos clave**:
- ✅ Desbloquea orquestación multi-agente para Claude Code
- ⚠️ Extremadamente costoso (el creador necesitó una 2da cuenta de Anthropic por límites de gasto)
- ❌ Experimental, no listo para producción
- [GitHub repo](https://github.com/steveyegge/gastown)

**Cuándo usarlo**: Tareas complejas de alto nivel que requieren trabajo paralelo de agentes (no tareas granulares)

#### multiclaude (dlorenc)

**Qué es**: Sistema auto-hospedado que genera agentes autónomos de Claude Code:
- Cada agente: ventana tmux separada + git worktree + branch
- Crea PRs automáticamente, CI = ratchet (PRs que pasan se auto-mergean)
- Tipos de agente: worker, supervisor, merge-queue, PR shepherd, reviewer

**Puntos clave**:
- ✅ Auto-hospedado desde el primer día (multiclaude se construye a sí mismo)
- ✅ Extensible vía definiciones de agentes en Markdown
- ✅ Paquetes Go públicos: pkg/tmux, pkg/claude
- [GitHub repo](https://github.com/dlorenc/multiclaude)

**Cuándo usarlo**: Equipos que quieren control total sobre la orquestación de agentes, entornos on-prem/airgap

#### agent-chat (Justin Abrahms)

**Qué es**: UI de monitoreo en tiempo real (estilo Slack) para comunicaciones de agentes:
- Lee `beads.db` de Gas Town (SQLite) y archivos de mensajes JSON de multiclaude
- SSE para actualizaciones en vivo, canales de workspace, indicadores de no leído
- Configuración por defecto sin ajustes, tema oscuro

**Puntos clave**:
- ✅ Vista unificada a través de múltiples sistemas de orquestación
- ⚠️ Muy nuevo (48h de edad, v0.2.0)
- ⚠️ No compatible con Claude Code standalone (necesita Gas Town/multiclaude)
- [GitHub repo](https://github.com/justinabrahms/agent-chat)

**Patrón de arquitectura (transponible a Claude Code)**:
```
1. Hook logs Task agent spawns → SQLite
2. Parent/child relationships tracked
3. SSE endpoint streams updates
4. Dashboard UI consumes stream
```

Ver: `guide/observability.md` para monitoreo nativo de sesiones de Claude Code

#### Entire CLI: Orquestación Governance-First

**Qué es**: Plataforma agent-native enfocada en **gobernanza + handoffs secuenciales** vs coordinación puramente paralela.

**Lanzado**: Febrero 2026 por Thomas Dohmke (ex-CEO de GitHub), $60M de financiamiento

**Diferencia de arquitectura:**

| Aspecto | Gas Town / multiclaude | Entire CLI |
|---------|------------------------|-----------|
| **Paradigma** | Coordinación (multiplexación tmux) | Gobernanza (puertas de aprobación) |
| **Generación de agentes** | Manual (tmux/worktrees) | Automática (protocolo de handoff) |
| **Paralelización** | Sí (5+ agentes) | No (handoffs secuenciales) |
| **Preservación de contexto** | Manual (archivos compartidos) | Automática (checkpoints) |
| **Rastro de auditoría** | Ninguno | Integrado (listo para cumplimiento) |
| **Retroceso** | No | Sí (restaurar a checkpoints) |

**Puntos clave**:
- ✅ Rastro de auditoría completo: prompts → razonamiento → salidas (cumplimiento SOC2, HIPAA)
- ✅ Handoffs de agentes con contexto (Claude → Gemini → Claude)
- ✅ Puertas de aprobación antes del deploy (human-in-loop)
- ⚠️ Sin ejecución paralela (solo secuencial)
- ⚠️ Muy nuevo (lanzado 10-12 Feb, 2026) - feedback de producción limitado
- [GitHub repo](https://github.com/entireio/cli) / [entire.io](https://entire.io)

**Flujo de handoff de agentes (cómo pasa realmente el contexto entre agentes):**

```
Claude Code                    Gemini CLI                   Entire
-----------                    ----------                   ------

works on feature
"blocked on X,
 delegate to Gemini" ---------> hook PreToolUse[Task]
                                (captures the handoff)
                                                   |
                                receives full       |
                                context:            |
                                - reasoning trace   |
                                - files touched     |
                                - decisions made    |
                                - rejected approaches|
                                                    |
                                works...            |
                                completes           |
                                                    v
                                               hook PostToolUse[Task]
                                               (captures result)

Result: each agent in the chain sees the reasoning of previous agents.
No "cold start" — full context preserved across agent switches.
```

**Cuándo usar Entire CLI:**

```bash
# Use Case 1: Compliance-critical workflows
entire capture --agent="claude-code" --require-approval="security-team"
[... Claude makes changes ...]
# Changes blocked until security-team approves via: entire approve

# Use Case 2: Sequential agent handoff (Claude → Gemini)
entire capture --agent="claude-code" --task="architecture"
[... Claude designs system ...]
entire handoff --to="gemini" --task="visual-design"
# Gemini receives full context from Claude's session

# Use Case 3: Debugging with rewind
entire log  # See all decision checkpoints
entire rewind --to="before-refactor"  # Restore exact state
```

**Matriz de complementariedad:**

| Caso de Uso | Mejor Herramienta |
|-------------|-------------------|
| **Features paralelas** (5+ agentes) | Gas Town |
| **Monitoreo visual** | agent-chat |
| **Paralelo en macOS con GUI** | Conductor |
| **Handoffs secuenciales + gobernanza** | **Entire CLI** |
| **Agente individual + seguimiento de costos** | Claude Code nativo + ccusage |

**Flujo de trabajo práctico (enfoque híbrido):**

```bash
# 1. Use Gas Town for parallel feature work
gastown spawn --agents=5 --tasks="auth, tests, docs, refactor, deploy"

# 2. Use Entire for sequential refinement with governance
entire capture --agent="claude-code"
[... implement critical feature ...]
entire checkpoint --name="feature-complete"
entire handoff --to="gemini" --task="ui-polish" --require-approval
```

**Estado:** Producción v1.0+ (macOS/Linux, Windows vía WSL)

> **Documentación completa**: [Guía de Trazabilidad de IA](./ai-traceability.md#51-entire-cli), [Herramientas de Terceros](./third-party-tools.md)

#### Advertencias de Seguridad y Costos

**Antes de usar orquestadores externos**:

| Riesgo | Mitigación |
|--------|-----------|
| **Explosión de costos** | Establecer límites de gasto en Anthropic, usar Haiku para workers |
| **Trabajo perdido** | "Vibe coding" acepta pérdida de trabajo por throughput - ten plan de rollback |
| **Estado experimental** | No para rutas críticas de producción, probar en staging primero |
| **Fuga de contexto** | Los logs pueden contener datos sensibles - revisar antes de habilitar UI de monitoreo |

#### Integración con Claude Code Nativo

Si no usas Gas Town/multiclaude, aún puedes:

1. **Registrar sesiones multi-instancia** vía hooks (ver `examples/hooks/session-logger.sh`)
2. **Rastrear operaciones `--delegate`** con hook personalizado que registra generación de agentes Task
3. **Construir dashboard ligero** usando patrón SSE de agent-chat

**Arquitectura conceptual**:
```bash
# Hook: .claude/hooks/multi-agent-logger.sh
# Triggered on PostToolUse when tool="Task"
# Logs: timestamp, parent_session_id, child_agent_id, task_description

# Dashboard: Simple Go HTTP server streaming logs via SSE
# UI: React/HTML consuming SSE stream
```

#### Cuándo NO Usar Orquestadores

**Usa una sesión individual de Claude Code cuando**:
- La tarea es <3 pasos o afecta <5 archivos
- Necesitas control/supervisión total de cada cambio
- Las restricciones de presupuesto impiden costos multi-agente
- El codebase es suficientemente simple para trabajo secuencial

**Usa orquestadores cuando**:
- La tarea se paraleliza naturalmente (múltiples features independientes)
- Tienes presupuesto para agentes paralelos (multiplica costos por N agentes)
- La tolerancia a la experimentación es alta (el trabajo puede perderse/rehacerse)
- El equipo tiene capacidad SRE para monitorear/intervenir

### 8.2 Frameworks de Agentes Específicos por Dominio

Más allá de los asistentes de codificación de propósito general, los frameworks especializados apuntan a casos de uso específicos con contexto, evaluación y patrones de deployment integrados.

#### nao (Agentes de Analítica)

**URL**: [github.com/getnao/nao](https://github.com/getnao/nao/) | **Stack**: TypeScript 58.9%, Python 38.5%

**Qué es**: Framework open-source para construir y desplegar agentes de analítica. Arquitectura de dos pasos: construir contexto del agente vía CLI (bases de datos, docs, metadatos) → desplegar UI de chat para consultas de datos en lenguaje natural.

**Características clave**:
- Agnóstico de base de datos (PostgreSQL, BigQuery, Snowflake, Databricks)
- Framework de evaluación integrado con tests unitarios
- Visualización de datos nativa en la interfaz de chat
- Deployment auto-hospedado con Docker
- Stack: Fastify, Drizzle ORM, tRPC, React, shadcn UI

**Relevancia para Claude Code**: Aunque nao despliega agentes como servicios independientes (no plugins de Claude Code), sus patrones son transponibles:
- **Arquitectura de constructor de contexto**: Estructurar contexto complejo de agentes (similar a las mejores prácticas de `.claude/agents/`)
- **Framework de evaluación**: Medir calidad del agente a través de métricas, tests unitarios y bucles de retroalimentación (brecha en los flujos de trabajo actuales de Claude Code)
- **Integraciones de bases de datos**: Patrones para inyectar contexto de base de datos en prompts de agentes

**Cuándo usarlo**: Equipos de datos construyendo interfaces de analítica conversacional para usuarios de negocio. Para usuarios de Claude Code, nao sirve como arquitectura de referencia para evaluación de agentes y patrones de contexto de bases de datos.

**Estado**: Proyecto open-source activo, listo para producción, bien documentado

---

## 9. Estrategia de Costos y Suscripciones

### Comparación de Costos Mensuales

| Herramienta | Nivel Gratuito | Costo Pro | Mejor Para |
|-------------|---------------|-----------|-----------|
| Claude Code | Pago por uso | ~$20-50/mes típico | Herramienta principal de desarrollo |
| Perplexity | 5 búsquedas Pro/día | $20/mes | Trabajo intensivo en investigación |
| Gemini | Buen nivel gratuito | $19.99/mes | Trabajo visual |
| NotebookLM | Gratis | Gratis | Documentación |
| Kimi | Gratuito generoso | Gratis | Presentaciones |
| v0.dev | Limitado | $20/mes | Prototipado de UI |
| Cursor | Nivel gratuito | $20/mes | Integración IDE |

### Suscripciones Recomendadas por Perfil

**Stack Mínimo ($40-70/mes)**:
- Claude Code (pago por uso) - $20-50
- Perplexity Pro - $20
- Todo lo demás: Niveles gratuitos

**Stack Balanceado ($80-110/mes)**:
- Claude Code - $30-50
- Perplexity Pro - $20
- Gemini Advanced - $20
- Cursor Pro - $20
- Gratis: NotebookLM, Kimi

**Stack Power ($120-150/mes)**:
- Claude Code (uso intensivo) - $50-80
- Perplexity Pro - $20
- Gemini Advanced - $20
- Cursor Pro - $20
- v0 Pro - $20
- Gratis: NotebookLM, Kimi

### Consejos de Optimización de Costos

1. **Usa el modelo Haiku de Claude Code** para tareas simples (`/model haiku`)
2. **Agrupa sesiones de investigación** en Perplexity para maximizar Deep Research
3. **Usa niveles gratuitos** para Gemini Flash, NotebookLM, Kimi
4. **Revisa el uso de contexto** regularmente (`/status`) para evitar desperdicio
5. **Usa Opus con moderación** - solo para decisiones arquitectónicas

---

## 10. Claude Cowork (Research Preview)

> **Research Preview** (enero 2026) -- Documentación limitada, espera bugs, acceso solo local. No se recomienda uso en producción todavía.

Cowork extiende las capacidades agénticas de Claude a usuarios no técnicos mediante la app Claude Desktop. En lugar de comandos de terminal, accede a carpetas locales para manipular archivos.

**Fuente oficial**: [claude.com/blog/cowork-research-preview](https://claude.com/blog/cowork-research-preview)

### Comparación Rápida

| Aspecto | Claude Code | Cowork | Projects |
|---------|-------------|--------|----------|
| **Objetivo** | Desarrolladores | Knowledge workers | Todos |
| **Interfaz** | Terminal/CLI | App de escritorio | Chat |
| **Acceso** | Shell + código | Sandbox de carpeta | Documentos |
| **Ejecutar código** | Sí | **No** | No |
| **Salidas** | Código, scripts | Excel, PPT, docs | Conversaciones |
| **Madurez** | Producción | **Preview** | Producción |
| **Conectores** | Servidores MCP | **Solo local** | Integraciones |
| **Plataforma** | Todas | Solo macOS | Todas |
| **Suscripción** | Basada en uso | Pro o Max | Todos los niveles |

### Cuándo Usar Qué

```
¿Necesitas ejecución de código?       → Claude Code
¿Manipulación de archivos/docs?       → Cowork (si archivos locales)
¿Archivos en la nube/colaboración?    → Espera (aún sin conectores)
¿Ideación/planificación?              → Projects
```

### Casos de Uso Clave

| Caso de Uso | Entrada | Salida |
|-------------|---------|--------|
| **Organización de archivos** | Carpeta de Descargas desordenada | Carpetas estructuradas por tipo/fecha |
| **Seguimiento de gastos** | Capturas de recibos | Excel con fórmulas + totales |
| **Síntesis de reportes** | Notas dispersas + PDFs | Documento Word/PDF formateado |
| **Preparación de reuniones** | Docs de la empresa + LinkedIn | Documento de briefing |

### Consideraciones de Seguridad

> **Aún no existe documentación oficial de seguridad.**

**Mejores prácticas**:
1. Crea una carpeta dedicada `~/Cowork-Workspace/` -- nunca otorgues acceso a Documentos/Escritorio
2. Revisa los planes de tareas antes de la ejecución (especialmente eliminaciones/movimientos de archivos)
3. Evita archivos con texto tipo instrucción de fuentes desconocidas
4. Sin credenciales, API keys, ni datos sensibles en el workspace
5. Respalda antes de operaciones destructivas

**Matriz de riesgo**:
| Riesgo | Nivel | Mitigación |
|--------|-------|-----------|
| Inyección de prompt vía archivos | ALTO | Carpeta dedicada, sin contenido no confiable |
| Abuso de acciones del navegador | ALTO | Revisar cada acción web |
| Exposición de archivos locales | MEDIO | Alcance mínimo de permisos |

### Flujos de Trabajo Desarrollador ↔ No-Desarrollador

**Patrón**: Specs de dev en Claude Code → Revisión de PM en Cowork

```
┌─────────────────────────────────────────────────────────────┐
│ DEVELOPER (Claude Code)                                      │
│ > "Generate a technical spec. Output to ~/Shared/specs/"    │
└──────────────────────────────┬──────────────────────────────┘
                               ↓
┌─────────────────────────────────────────────────────────────┐
│ PROJECT MANAGER (Cowork)                                     │
│ > "Create stakeholder summary from ~/Shared/specs/.         │
│    Output as Word doc with timeline and risks."             │
└─────────────────────────────────────────────────────────────┘
```

Contexto compartido vía archivo `~/Shared/CLAUDE.md`.

### Disponibilidad

| Aspecto | Estado |
|---------|--------|
| Suscripción | Pro ($20/mes) o Max ($100-200/mes) |
| Plataforma | Solo macOS (Windows planificado, Linux no anunciado) |
| Estabilidad | Research preview |

> **Profundización**: Para prácticas completas de seguridad, solución de problemas y casos de uso detallados, consulta [guide/cowork.md](./cowork.md).

---

## Apéndice: Prompts Listos para Usar

### Perplexity: Investigación de Specs Técnicas

```
Research [TECHNOLOGY/PATTERN] implementation best practices in [FRAMEWORK].

Requirements:
- Production-ready patterns only (no experimental)
- Include security considerations
- Compare top 3 library options with pros/cons
- Include code examples where helpful
- Cite all sources

Output format: Markdown spec I can feed to a coding assistant.
```

### Gemini: UI a Código

```
Convert this UI screenshot to a [FRAMEWORK] component using [STYLING].

Requirements:
- Use semantic HTML
- Include responsive breakpoints (mobile/tablet/desktop)
- Extract color values as CSS variables
- Add accessibility attributes (aria labels, roles)
- Include hover/focus states visible in the design

Output: Complete component code ready to paste.
```

### Kimi: Código a Presentación

```
Create a [N]-slide presentation from this technical content.

Audience: [TECHNICAL/NON-TECHNICAL]
Purpose: [STAKEHOLDER UPDATE/TRAINING/PITCH]

Requirements:
- One key message per slide
- Include code snippets where relevant (syntax highlighted)
- Add speaker notes for each slide
- Business-friendly language for non-tech audiences
- Include a summary/next steps slide

Output: Downloadable PPTX file.
```

### NotebookLM: Comprensión del Codebase

Después de subir la documentación:

```
Based on all sources, explain:
1. The overall architecture pattern used
2. How data flows through the system
3. Key integration points with external services
4. Potential areas of technical debt or complexity
5. How authentication/authorization works

Format as a structured summary I can add to my CLAUDE.md file.
```

### Claude Code: Integrar Salida Externa

```
I have [DESCRIBE SOURCE] from [TOOL].

Context: [PASTE CONTENT]

Integrate this into our project:
- Location: [TARGET DIRECTORY/FILE]
- Adapt to our patterns (check CLAUDE.md)
- Add TypeScript types matching our interfaces
- Connect to existing [STATE/API/HOOKS]
- Add tests following our testing patterns

Validate against existing code before implementing.
```

---

## Tarjeta de Referencia Rápida

### Matriz de Decisión de Herramientas

| Necesito... | Usar |
|-------------|------|
| Implementar una feature | Claude Code |
| Investigar antes de implementar | Perplexity Deep Research |
| Convertir diseño a código | Gemini → Claude |
| Crear una presentación | Claude → Kimi |
| Entender un nuevo codebase | NotebookLM → Claude |
| Prototipo rápido de UI | v0/Bolt → Claude |
| Ediciones rápidas en línea | IDE + Copilot |

### Patrones de Encadenamiento

```
Investigación → Código:    Perplexity → Claude Code
Visual → Código:           Gemini → Claude Code
Prototipo → Producción:    v0/Bolt → Claude Code
Código → Diapositivas:     Claude Code → Kimi
Docs → Comprensión:        NotebookLM → Claude Code
```

---

## 11. AI Coding Agents Matrix

**URL**: [coding-agents-matrix.dev](https://coding-agents-matrix.dev) | **GitHub**: [PackmindHub/coding-agents-matrix](https://github.com/PackmindHub/coding-agents-matrix) | **Licencia**: Apache-2.0

**Mantenedores**: [Packmind](https://packmind.com) (Cédric Teyton, Arthur Magne)

### ¿Qué Es?

Una **matriz de comparación interactiva** de 23 agentes de codificación con IA a través de 11 criterios técnicos:

| Categoría | Criterios |
|-----------|----------|
| **Identidad** | Estado Open Source, estrellas en GitHub, fecha de primer lanzamiento |
| **Empaquetado** | CLI, IDE dedicado, extensión de IDE, BYO LLM, soporte MCP |
| **Funcionalidades** | Custom Rules, AGENTS.md, Skills, Commands, Subagents, Plan Mode |

**Agentes comparados**: Aider, Claude Code, Cursor, GitHub Copilot, Continue, Goose, Windsurf, y 16 más.

### Por Qué Es Útil

**Herramienta de descubrimiento**: Cuando estás eligiendo qué agente de codificación adoptar, la Matrix te ayuda a filtrar por requisitos técnicos específicos:

- "Muéstrame agentes CLI open source con soporte MCP"
- "¿Qué agentes soportan el estándar AGENTS.md?"
- "Compara las funcionalidades de Claude Code vs Cursor lado a lado"

**Datos objetivos**: Sin palabrería de marketing, solo presencia/ausencia de funcionalidades (Sí/No/Parcial). Actualizaciones impulsadas por la comunidad vía templates de issues en GitHub.

### Complementariedad con Esta Guía

| Matrix (Descubrimiento) | Esta Guía (Dominio) |
|-------------------------|---------------------|
| "¿Qué agentes existen?" | "¿Cómo usar Claude Code efectivamente?" |
| Comparación de funcionalidades (11 criterios) | Flujos de trabajo, arquitectura, metodologías TDD/SDD |
| 23 agentes × superficial | 1 agente × profundo (19K líneas) |
| Specs técnicas | Templates prácticos (120), quiz (264 preguntas) |

**Caso de uso**: Usa la Matrix para **descubrir y comparar** → Elige Claude Code → Usa esta guía para **dominarlo**.

### Funcionalidades Interactivas

- **Columnas ordenables**: Haz clic en cualquier criterio para ordenar ascendente/descendente
- **Multi-filtro**: Combina filtros con lógica AND (ej., "Open Source + Soporte MCP + Plan Mode")
- **Búsqueda**: Encuentra agentes por nombre, tipo o descripción
- **Impulsado por la comunidad**: Propón nuevos agentes/criterios vía issues en GitHub

### Limitaciones

- **Instantánea, no en vivo**: Los agentes evolucionan, los criterios cambian. Verifica la frescura de los datos (última actualización: 19 de enero, 2026).
- **Solo presencia/ausencia**: No explica *cómo* funcionan las funcionalidades o diferencias de calidad.
  - Ejemplo: "Claude Code tiene Plan Mode" (Sí) vs "Cómo funciona Plan Mode en la práctica" (no cubierto)
- **Sin flujos de trabajo**: No te enseña cómo usar los agentes efectivamente (eso es lo que hace esta guía).
- **Sin métricas de rendimiento**: No evalúa velocidad, precisión o costo.

### Recursos Relacionados

- [Packmind](https://packmind.com): Ingeniería de contexto y gobernanza para agentes de codificación con IA
- [Packmind OSS](https://github.com/PackmindHub/packmind): Framework para versionado de contexto de codificación con IA
- [Context-Evaluator](https://context-evaluator.ai) ([GitHub](https://github.com/PackmindHub/context-evaluator)): Escáner open-source para CLAUDE.md / AGENTS.md / copilot-instructions.md -- 17 evaluadores (13 detectores de errores + 4 generadores de sugerencias), soporta Claude Code, Cursor, Copilot, OpenCode, Codex. CLI + web UI. Apache-2.0, v0.3.0 (Feb 2026).
- [Claude Code Templates](https://github.com/davila7/claude-code-templates): 200+ templates para Claude Code (17k⭐)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code): Biblioteca curada de herramientas

**Posicionamiento**: La Matrix complementa esta guía ayudándote a **elegir** el agente correcto. Una vez que eliges Claude Code, esta guía te enseña cómo **dominarlo**.

---

## 11.1 Goose: Alternativa Open-Source (Block)

Para desarrolladores que alcanzan los límites de suscripción de Claude Code o necesitan flexibilidad de modelos, [Goose](https://github.com/block/goose) es una alternativa open-source notable que vale la pena entender.

### ¿Qué Es Goose?

Un **agente de codificación con IA en la máquina local** desarrollado por Block (anteriormente Square), lanzado bajo licencia Apache 2.0. A diferencia de Claude Code, Goose se ejecuta completamente de forma local y es **agnóstico de modelo** -- puede usar Claude, GPT, Gemini, Groq, o cualquier proveedor de LLM.

| Métrica | Valor (Ene 2026) |
|---------|-------------------|
| **Estrellas en GitHub** | 15,400+ |
| **Contribuidores** | 350+ |
| **Releases** | 100+ desde enero 2025 |
| **Licencia** | Apache 2.0 (permisiva) |
| **Lenguaje Principal** | Rust (64%) + TypeScript (26%) |

### Claude Code vs Goose: Diferencias Clave

| Aspecto | Claude Code | Goose |
|---------|-------------|-------|
| **Flexibilidad de LLM** | Solo Claude | Cualquier LLM (GPT, Gemini, Claude, Groq, modelos locales) |
| **Deployment** | Cloud (servidores de Anthropic) | Solo local (en tu máquina) |
| **Modelo de Costos** | Suscripción ($20-$200/mes) | Gratis + costos de API de tu LLM |
| **Límites de Rate** | Límites semanales/5 horas de Anthropic | Límites de tu proveedor de LLM |
| **Visibilidad de Tokens** | Opaco (sin seguimiento por prompt) | Transparencia total |
| **Soporte MCP** | Nativo (ecosistema en crecimiento) | 3,000+ servidores MCP disponibles |
| **Complejidad de Setup** | Simple (npm install) | Moderada (toolchain de Rust, API keys) |

### Cuándo Considerar Goose

**Buen ajuste**:
- Alcanzas frecuentemente los límites semanales de Claude Code
- Necesitas flexibilidad de modelos (ej., GPT para algunas tareas, Claude para otras)
- Requieres visibilidad y control total de costos
- Trabajas con codebases grandes y multi-lenguaje que requieren refactorización agresiva
- Quieres capacidad offline (con modelos locales como Ollama)

**Mal ajuste**:
- Quieres simplicidad sobre flexibilidad
- Prefieres costo mensual fijo vs. facturación variable de API
- Valoras las capacidades específicas de razonamiento de Claude y no puedes sustituirlas
- No quieres gestionar credenciales de API de LLM

### Portabilidad de Skills

Tanto Claude Code como Goose soportan el [estándar abierto Agent Skills](https://agentskills.io) (agentskills.io). Los skills que creas con SKILL.md son portables a través de 26+ plataformas incluyendo Cursor, VS Code, GitHub, OpenAI Codex, y Gemini CLI. Los campos específicos de Claude Code (`context`, `agent`) son ignorados por otras plataformas pero no rompen la compatibilidad.

### Ventajas y Desventajas

| Ventaja de Goose | Limitación de Goose |
|------------------|---------------------|
| Sin límites de suscripción | Los costos de API de LLM pueden escalar impredeciblemente |
| Elección de modelo | Requiere API keys autogestionadas |
| Transparencia total de tokens | Sin memoria entre sesiones integrada |
| Open source (contribuye de vuelta) | Base de usuarios más pequeña, menos tutoriales |
| Offline con modelos locales | Modelos locales inferiores para tareas complejas |

### Requisitos de Hardware

Goose en sí es ligero (binario Rust). Los requisitos dependen de tu elección de LLM:

| Tipo de LLM | Requisitos |
|-------------|-----------|
| **APIs Cloud** (Claude, GPT, Gemini) | Mínimos (solo acceso a red) |
| **Modelos locales** (Ollama, etc.) | 16-32GB RAM, GPU recomendada para modelos más grandes |

### Inicio Rápido

```bash
# macOS
brew install goose

# Or via cargo
cargo install goose-cli

# Configure LLM provider
goose configure
```

Consulta [Goose Quickstart](https://block.github.io/goose/docs/quickstart/) para configuración detallada.

### Posicionamiento

Goose **no es un reemplazo** de Claude Code -- es una alternativa con diferentes trade-offs. La elección correcta depende de tus prioridades:

| Prioridad | Elige |
|-----------|-------|
| Simplicidad, razonamiento de Claude | Claude Code |
| Control de costos, flexibilidad de modelos | Goose |
| Presupuesto mensual fijo | Suscripción de Claude Code |
| Pago por uso, sin límites | Goose + API |

Para la mayoría de los desarrolladores ya invertidos en flujos de trabajo de Claude Code, el costo de cambio es significativo. Goose es más valioso para equipos que necesitan diversidad de modelos o desarrolladores que frecuentemente alcanzan los límites de Claude Code.

---

## 11.2 Perspectivas de Profesionales

Recursos externos de profesionales experimentados que validan y extienden los patrones documentados en esta guía.

### Dave Van Veen (Stanford PhD, HOPPR)

**URL**: [davevanveen.com/blog/agentic_coding/](https://davevanveen.com/blog/agentic_coding/)

**Credenciales del autor**:
- PhD en Machine Learning, Universidad de Stanford (2021-2024)
- Principal AI Scientist en HOPPR (pipelines de IA médica a escala TB)
- Coautor: "Agentic Systems in Radiology" (ArXiv 2025)

**Resumen del contenido**: Flujo de trabajo de codificación agéntica de nivel producción con 6 salvaguardas:
- **TDD** (Test-Driven Development)
- **Simplicidad primero** / **YAGNI**
- **Reusar antes de reescribir**
- **Seguridad con worktrees** (aislamiento git)
- **Solo commits manuales** (frontera de autoría humana)

**Alineación con esta guía**: Todos los patrones están cubiertos en nuestra documentación (a menudo con más profundidad):

| Patrón Van Veen | Referencia en Esta Guía |
|-----------------|------------------------|
| Salvaguarda TDD | `guide/methodologies.md` (TDD, Verification Loops) |
| Git worktrees | `examples/commands/git-worktree.md` (+ DB branching) |
| Fase de planificación | Plan Mode (Sección 3.3) |
| Commits manuales | Mejores prácticas de Git (Sección 9.9) |

**Valor**: Validación independiente de un profesional con PhD de Stanford de que los patrones de esta guía están listos para producción. Útil para lectores que buscan múltiples fuentes autorizadas.

**Nota**: La frase "English is the new programming language" (a veces atribuida a este artículo) se origina de Andrej Karpathy y Bindu Reddy, no de Van Veen.

### Matteo Collina (Node.js TSC Chair)

**URL**: [adventures.nodeland.dev/archive/the-human-in-the-loop/](https://adventures.nodeland.dev/archive/the-human-in-the-loop/)

**Credenciales del autor**:
- Presidente del Comité Directivo Técnico de Node.js
- Mantenedor: Fastify, Pino, Undici (17B descargas/año)
- Cofundador y CTO en Platformatic
- PhD en Plataformas de Aplicaciones IoT (2014)

**Contexto**: Respuesta al artículo de Mike Arnaldi "The Death of Software Development" (enero 2026)

**Resumen del contenido**: La tesis del desplazamiento del cuello de botella -- la IA cambia *qué* hacemos, no *si* somos necesarios:
- La IA implementa, los humanos revisan -- el juicio se convierte en el factor limitante
- "Reviso cada cambio. Cada modificación de comportamiento. Cada línea que se despacha."
- Advertencia cultural: "La IA lo escribió" nunca debe convertirse en una excusa para omitir la comprensión
- Analogía con la Revolución Industrial: nueva escala → nuevos modos de fallo → nuevas prácticas de seguridad

**Datos clave** (de investigación más amplia):
- Tiempo de revisión +91% en 2025 (CodeRabbit)
- 96% de desarrolladores no confían en el código de IA (Sonar 2026)
- Proporción creación:revisión = 1:12 (7 min vs 85 min)

**Cita clave**:
> "The human in the loop isn't a limitation. It's the point."

**Alineación con esta guía**:

| Punto de Collina | Referencia en Esta Guía |
|-----------------|------------------------|
| Verificación como cuello de botella | Calibración de Confianza (Sección 2.5) |
| Revisar cada cambio | Golden Rules (Regla #1) |
| Juicio senior crítico | Espectro de Verificación (línea 1077) |
| Responsabilidad cultural | Trampa del Vibe Coding (`learning-with-ai.md:81`) |

**Valor**: Perspectiva de primera mano de un mantenedor importante de open source. Valida que la cultura de revisión de código -- ya esencial en open source -- se transfiere directamente al desarrollo asistido por IA. Autoridad poderosa para convencer equipos escépticos.

**Contexto del debate**: El artículo de Collina responde directamente a Arnaldi (CEO de Effect/Effectful) quien argumentó que "el desarrollo de software está muerto." El intercambio Collina-Arnaldi se convirtió en un momento definitorio en el discurso de enero 2026 sobre IA y roles de desarrolladores.

### Peter Steinberger (PSPDFKit Founder, Moltbot Creator)

**URL**: [Shipping at Inference-Speed](https://steipete.me/posts/2025/shipping-at-inference-speed)

**Credenciales del autor**:
- Fundó PSPDFKit (SDK de procesamiento de documentos, 60+ empleados, clientes: Dropbox, DocuSign, SAP)
- Creador de Moltbot (anteriormente Clawdbot), asistente personal de IA open-source
- Documentó la evolución del flujo de trabajo en un post de blog de diciembre 2025

**Resumen del contenido** (solo patrones agnósticos de modelo):
- **Monitoreo de stream**: Cambio de leer código línea por línea a observar el stream de generación de IA, interviniendo solo en componentes clave
- **Malabarismo multi-proyecto**: 3-8 proyectos concurrentes con commits lineales y transferencia de conocimiento entre proyectos vía referencias de archivos
- **Contexto fresco por tarea**: Valida el patrón de contexto fresco (Sección 2.2) desde experiencia en producción
- **Exploración iterativa**: Construir → probar la sensación → refinar, en lugar de planificación exhaustiva inicial

**Alineación con esta guía**:

| Patrón Steinberger | Referencia en Esta Guía |
|--------------------|------------------------|
| Contexto fresco por tarea | Sección 2.2 Patrón de Contexto Fresco (línea 1525) |
| Flujos de trabajo multi-proyecto | Sección 9.13 Flujos de Trabajo Multi-Instancia (línea 9583) |
| Exploración iterativa | Workflows: Refinamiento Iterativo |

**Valor**: Perspectiva a escala de producción sobre patrones de flujos de trabajo asistidos por IA de un creador de herramientas experimentado. Valida los enfoques de contexto fresco y multi-instancia ya documentados en esta guía.

**Nota**: Steinberger es el creador de Moltbot (ver [FAQ de ClawdBot](#claude-code-vs-clawdbot-whats-the-difference)). Sus observaciones se originan de un flujo de trabajo no-Claude; los patrones deben validarse en el contexto de Claude Code antes de adoptarlos.

### Addy Osmani (Google Chrome Team)

**URL**: [The 80% Problem in Agentic Coding](https://addyo.substack.com/p/the-80-problem-in-agentic-coding)

**Credenciales del autor**:
- Líder de ingeniería en el equipo de Google Chrome
- Autor bestseller, 600K+ lectores de newsletter
- Publicado el 28 de enero, 2026

**Resumen del contenido**: Síntesis del "problema del 80%" -- cuando la IA genera 80%+ del código, los desarrolladores enfrentan tres nuevos modos de fallo (sobreingeniería, propagación de suposiciones, acuerdo sicosfántico) y arriesgan "deuda de comprensión" distinta de la deuda técnica. Agrega investigación de DORA, Stack Overflow, y la industria sobre la paradoja de productividad (+98% PRs, +91% tiempo de revisión, pero sin reducción general de carga de trabajo).

**Datos clave** (citados de investigación externa):
- 44% de desarrolladores escriben <10% del código manualmente (encuesta Ronacher)
- 48% solo revisan código de IA sistemáticamente antes del commit (SonarSource)
- 66% frustrados con soluciones de IA "casi correctas" (Stack Overflow 2025)
- 99% reportan 10+ horas ahorradas semanalmente, sin embargo sin reducción de carga de trabajo (Atlassian 2025)

**Alineación con esta guía**:

| Concepto Osmani | Referencia en Esta Guía |
|----------------|------------------------|
| Deuda de comprensión | Trampa del Vibe Coding (learning-with-ai.md:81) |
| Revisión como cuello de botella | Calibración de Confianza (ultimate-guide.md:1061) |
| Rol de orquestador | Plan Mode + flujos de trabajo con herramienta Task |
| +91% tiempo de revisión | Ya citado (línea 1977 arriba) |

**Valor**: Síntesis bien articulada que introduce el framework del "problema del 80%". Fuente secundaria útil para reforzar conceptos ya documentados en esta guía con fuentes primarias.

**Nota**: El artículo agrega investigación existente. Para datos primarios, consulta el DORA Report 2025, Stack Overflow 2025, y las perspectivas de Matteo Collina documentadas arriba.

### Alan Engineering (Charles Gorintin, Maxime Le Bras)

**URL**: [Le principe de la Tour Eiffel (et Ralph Wiggum)](https://www.linkedin.com/pulse/le-principe-de-la-tour-eiffel-et-ralph-wiggum-maxime-le-bras-psmxe/)

**Credenciales de los autores**:
- Charles Gorintin: Cofundador y CTO en Alan (15K+ empresas, 300K+ miembros, 500M€ levantados), ex ciencia de datos Facebook/Instagram/Twitter, miembro del consejo de Mistral AI
- Maxime Le Bras: Líder de Talento en Alan, pionero en reclutamiento asistido por IA en Francia
- Publicado: 2 de febrero, 2026 (Newsletter "Intelligence Humaine", 3,897 seguidores)

**Resumen del contenido**: Framework de cambio de paradigma para ingeniería asistida por IA a través de dos conceptos centrales:
1. **Principio de la Torre Eiffel**: Las herramientas de IA transforman fundamentalmente lo que es arquitectónicamente posible (como los elevadores habilitaron la forma de la Torre Eiffel), no solo aceleran tareas antiguas
2. **Modelo de Programación Ralph Wiggum**: Bucles agénticos donde los ingenieros se convierten en arquitectos/editores en lugar de únicos creadores (referencia al personaje de Los Simpson "ayudando" a ensamblar muebles)
3. **Paradoja de Verificación**: Cuando la IA tiene éxito el 99% del tiempo, la vigilancia humana se vuelve poco confiable para detectar el 1% de errores -- solución: salvaguardas automatizadas sobre revisión manual
4. **Precisión como Moneda**: La especificación clara (QUÉ/DÓNDE/CÓMO) se convierte en el nuevo superpoder del ingeniero, reemplazando la velocidad de implementación
5. **Escalado de Ambición**: Perseguir ambiciones previamente imposibles habilitadas por nuevas herramientas, no solo ejecución más rápida de tareas antiguas

**Cita clave**:
> "L'intelligence est la faculté de fabriquer des objets artificiels, en particulier des outils à faire des outils." — Henri Bergson, L'évolution créatrice (1907)

**Alineación con esta guía**:

| Concepto Alan | Referencia en Esta Guía |
|--------------|------------------------|
| Paradoja de Verificación | Regla de Seguridad de Producción 7 (production-safety.md:639) |
| Requisitos de precisión | Prompting QUÉ/DÓNDE/CÓMO/VERIFICAR (ultimate-guide.md:1512) |
| Bucles Ralph Wiggum | Flujos de trabajo de Refinamiento Iterativo (workflows/iterative-refinement.md:107) |
| Cambio Ingeniero → Arquitecto | Modelo Mental: patrón orquestador (ultimate-guide.md:1189) |
| Principio Torre Eiffel | Transformación vs aceleración (implícito en cambio de paradigma) |

**Valor**: Validación a escala de producción de una importante empresa tech francesa operando en una industria altamente regulada (seguro de salud, GDPR, cumplimiento de datos de salud). Primera articulación clara de la "Paradoja de Verificación" como concepto distinto. Demuestra que los conceptos de cambio de paradigma aplican más allá de startups de Silicon Valley a empresas europeas establecidas.

**Contexto**: El artículo incluye una entrevista con Stanislas Polu (cofundador de Dust, ex-OpenAI) mencionando el logro de Mirakl (75% de empleados se convirtieron en constructores de agentes usando la plataforma Dust). Valida que la transformación "ingeniero → orquestador" está ocurriendo en toda la industria, no solo en adoptadores tempranos.

**Nota de idioma**: Artículo original en francés; los conceptos y citas están traducidos para esta guía.

### Zadig&Voltaire Engineering (Benjamin Calef)

**URL**: [tech.zadig-et-voltaire.com/blog/migration-nuxt/](https://tech.zadig-et-voltaire.com/blog/migration-nuxt/)

**Credenciales del autor**:
- Gerente de Proyecto Técnico en Zadig&Voltaire (e-commerce de moda de lujo)
- Lideró un equipo de 6 personas a través de una migración frontend completa (julio 2025 - enero 2026)
- Publicado: 2 de febrero, 2026

**Resumen del contenido**: Primeros datos de productividad de un equipo externo (no-Anthropic) con una curva de adopción temporal. Durante una migración de Vue Storefront → Nuxt 3, el equipo rastreó la velocidad de merge requests asistidos por IA durante 6 meses:

| Mes | MRs/semana | Asistido por IA |
|-----|-----------|-----------------|
| Julio 2025 | ~7 | 30% |
| Nov 2025 | ~15 | 70% |
| Ene 2026 | ~27 | 90%+ |

**Aceleración 4x** en 6 meses, con asistencia de IA creciendo de 30% a 90%+.

**Alineación con esta guía**:

| Perspectiva Z&V | Referencia en Esta Guía |
|-----------------|------------------------|
| Ruta de migración de herramientas | Herramientas Basadas en IDE (Sección 6 arriba) |
| Cambio de mentalidad a orquestador | Modelo Mental (ultimate-guide.md:2360) |
| Skills personalizados en producción | Skills (Sección 5.5 en ultimate-guide.md) |
| Curva de adopción de todo el equipo | Enfoques de Adopción (adoption-approaches.md) |

**Valor**: Complementa las métricas internas de Anthropic (+67% PRs/ingeniero/día) con **datos de equipos externos** mostrando una trayectoria de adopción progresiva. La dimensión temporal (30% → 90% en 6 meses) es única -- la mayoría de los casos de estudio reportan instantáneas antes/después, no el viaje.

**Advertencia**: Las métricas de rendimiento reportadas (-63% LCP, -33% LOC) son atribuibles a la migración a Nuxt 3, no a Claude Code. La trayectoria de productividad es la perspectiva transferible. El artículo es autopublicado por el equipo (sin validación de terceros).

### Outcome Engineering — o16g Manifesto (Cory Ondrejka)

**URL**: [o16g.com](https://o16g.com/)

**Credenciales del autor**:
- CTO en Onebrief (plataforma de IA para comando militar)
- Co-creador de Second Life (CTO de Linden Lab)
- Ex VP de Google Experience (1,500+ ingenieros, asesor de Sundar Pichai)
- Ex VP de Ingeniería Móvil en Meta
- Publicado: 13 de febrero, 2026

**Resumen del contenido**: Manifiesto filosófico que propone 16 principios para cambiar de "ingeniería de software" a "ingeniería de resultados" -- priorizando resultados medibles sobre salida de código. Organizado en dos partes:
1. **Objetivos** (1-8): La intención humana guía a los agentes, realidad verificada sobre métricas, gestión basada en presupuesto reemplazando backlogs, creación sobre tedium, mapear contexto antes de despachar, construir agresivamente para probar hipótesis, analizar fallos como artefactos de aprendizaje
2. **Construcción** (9-16): Orquestación de agentes, codificación constitucional, grafos de conocimiento, sistemas de prioridad, documentación, mejora continua, puertas de riesgo, auditoría de resultados

**Posicionamiento cultural**: El nombre "o16g" sigue el patrón de numerónimos (i18n, k8s, a11y) -- diseñado para adopción comunitaria. Honeycomb lo citó en su manifiesto de 10 años. Talent500 adoptó el término el día de publicación. Publicado en Hacker News. Se posiciona como un framework sucesor de la ingeniería de software para la era agéntica, comparable en ambición al Manifiesto Ágil (2001) para su era.

**Alineación con esta guía**:

| Concepto o16g | Referencia en Esta Guía |
|--------------|------------------------|
| Ingeniero → arquitecto de resultados | Modelo Mental: patrón orquestador (ultimate-guide.md:2360) |
| Puertas de riesgo bloqueando entrega | Reglas de Seguridad de Producción (production-safety.md) |
| Principios de orquestación de agentes | Agent Teams (workflows/agent-teams.md) |
| Mapear contexto antes de despachar | CLAUDE.md + Plan Mode (Secciones 3.1, 2.3) |
| Realidad verificada sobre métricas | Calibración de Confianza (ultimate-guide.md:1039) |

**Valor**: No es un recurso específico de Claude Code -- sin comandos, configuraciones, o patrones accionables. El valor es cultural: un líder de industria creíble articulando el cambio filosófico que sustenta todos los patrones de esta guía. Si "outcome engineering" gana tracción como término (como lo hizo "vibe coding"), este manifiesto es la fuente primaria.

**Estado**: Emergente (publicación del día 1). En lista de seguimiento para rastreo de adopción comunitaria.

---

## 11.3 Cuándo Construir vs Usar

Para la mayoría de los desarrolladores, el CLI de Claude Code proporciona el balance correcto de potencia y simplicidad. Pero entender cuándo usar agentes pre-construidos versus construir agentes personalizados te ayuda a elegir la herramienta correcta para tus necesidades.

### Agentes Pre-Construidos

**Claude Code, Cursor, Windsurf, Goose**: Herramientas CLI o GUI listas para usar, optimizadas para flujos de trabajo de codificación. Instala y comienza a trabajar inmediatamente.

**Usa cuando**:
- Necesitas un asistente de codificación ahora
- Flujos de trabajo estándar (implementación, depuración, refactorización)
- Quieres actualizaciones gestionadas y soporte de la comunidad
- Prefieres costos fijos (suscripciones) sobre precios basados en uso

### Frameworks de Construcción de Agentes

**Google ADK, LangChain, Vercel AI SDK**: Toolkits code-first para construir agentes personalizados desde cero.

**Características clave**:
- **Soporte multi-LLM**: Usa Claude, GPT, Gemini, o modelos locales (a menudo vía APIs unificadas)
- **Compatible con MCP**: Consume los mismos servidores MCP que Claude Code (3,000+ disponibles)
- **Flujos de trabajo personalizados**: Diseña el comportamiento del agente para tareas específicas del dominio
- **Embebible**: Integra agentes en tus aplicaciones

**Usa cuando**:
- Estás construyendo un producto alrededor de agentes de IA (no solo usando uno)
- Necesitas estrategias de fallback multi-LLM (ej., Claude para código, GPT para otras tareas)
- Requieres flujos de ejecución personalizados más allá de asistencia de codificación
- Quieres control total sobre prompts, memoria y orquestación

| Framework | Enfoque | Soporte de Claude | Madurez |
|-----------|---------|-------------------|---------|
| **[Google ADK](https://google.github.io/adk-docs/)** | Multi-lenguaje (TypeScript, Python, Go, Java) | ✅ Nativo | Producción (17.6K⭐, Renault/Box) |
| **[LangChain](https://python.langchain.com/)** | Ecosistema Python/JS, comunidad más grande | ✅ Vía `@anthropic-ai/sdk` | Maduro (100K+⭐) |
| **[Vercel AI SDK](https://sdk.vercel.ai/)** | Edge/streaming, React-first | ✅ Proveedor nativo | Activo (15K+⭐) |

### API Directa

**Anthropic API, OpenAI API**: Acceso directo al LLM sin scaffolding de agentes.

**Usa cuando**:
- Construyes chatbots simples o bots de propósito único
- Máxima flexibilidad, mínimas dependencias
- Tú manejas las llamadas a herramientas, memoria y orquestación

### Árbol de Decisión

```
¿Necesitas asistente de codificación? → Claude Code
¿Construyendo producto de agentes?    → ADK/LangChain
¿Solo chatbot simple?                 → API Directa
¿Multi-LLM requerido?                 → Framework (ADK/LangChain)
¿Lógica de flujo personalizada?       → Framework
¿Tareas de desarrollo estándar?       → Agente pre-construido
```

### MCP: El Estándar Común

Todos los frameworks (Claude Code, ADK, LangChain) soportan el **Model Context Protocol** (MCP). Esto significa:
- Los servidores MCP que construyes funcionan entre herramientas
- 3,000+ servidores MCP disponibles en todo el ecosistema
- Herramientas, prompts y recursos son portables

**Ejemplo**: Un `mcp-server-github` funciona con Claude Code, agentes construidos con ADK, y agentes de LangChain de forma idéntica.

**Recursos**:
- [Especificación MCP](https://modelcontextprotocol.io)
- [Ecosistema de Servidores MCP](https://github.com/modelcontextprotocol/servers)
- [Cobertura de MCP en esta guía](../guide/ultimate-guide.md#mcp-servers) (Sección 6)

---

## 11.4 Plataformas de Distribución de Skills

Para descubrir y distribuir skills de agentes más allá de la creación local:

### skills.sh (Vercel Labs)

**URL**: [skills.sh](https://skills.sh/) | **GitHub**: [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | **Launched**: January 21, 2026

**Qué es**: Marketplace centralizado para skills de agentes con instalación de un solo comando. Proporciona tabla de posiciones, vista de tendencias, y 200+ skills de Vercel, Anthropic, Supabase, y contribuidores de la comunidad.

**Instalación**:
```bash
npx add-skill vercel-labs/agent-skills  # React/Next.js (35K+ installs)
npx add-skill supabase/agent-skills     # Postgres patterns
npx add-skill anthropics/skills         # Frontend design + skill-creator
npx add-skill anthropics/claude-plugins-official  # CLAUDE.md auditor + plugin dev tools
```

**Agentes soportados**: 20+ incluyendo Claude Code, Cursor, GitHub Copilot, Windsurf, Cline, Goose

**Estado**: Proyecto comunitario (Vercel Labs), muy reciente (enero 2026), adopción rápida pero etapa temprana

**Formato**: 100% compatible con la estructura `.claude/skills/` de Claude Code (SKILL.md + YAML frontmatter)

### claude-code-templates (GitHub)

**URL**: [github.com/davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | **Stars**: 17K+

**Qué es**: Distribución basada en GitHub de flujos de trabajo completos (agents + commands + hooks + skills). Se enfoca en templates completos de proyectos en lugar de skills individuales.

**Instalación**: Clonar y copiar templates manualmente

**Estado**: Recurso comunitario establecido, alcance más amplio que skills.sh (incluye configuraciones completas de `.claude/`)

### SkillsMP (Índice Comunitario)

**URL**: [skillsmp.com](https://skillsmp.com/)

**Qué es**: Índice impulsado por la comunidad de 7000+ skills con rankings evaluados por IA (niveles S/A/B/C)

**Enfoque**: Descubrimiento y catalogación, ecosistema más amplio que solo Claude Code

### Cuándo Usar

| Caso de Uso | Plataforma |
|-------------|-----------|
| Descubrir skills populares de frameworks | skills.sh (tabla de posiciones) |
| Instalación de un comando de skills oficiales | skills.sh (Vercel React, Supabase) |
| Templates de flujos de trabajo completos | claude-code-templates |
| Skills específicos del equipo/internos | Repos de GitHub (personalizados) |
| Skills personalizados empresariales | Local `.claude/skills/` |

### Integración con Esta Guía

Consulta la [Sección 5.5: Skills Marketplace](./ultimate-guide.md#skills-marketplace-skillssh) para:
- Instrucciones de instalación detalladas
- Mejores skills por categoría (Frontend, Base de Datos, Auth, Testing)
- Detalles de compatibilidad de formato
- Ventajas, desventajas y recomendaciones

---

## 12. Herramientas de Context Packing

Al trabajar con LLMs en codebases grandes, **context packing** se refiere a técnicas para extraer y alimentar contexto de código relevante al modelo de manera eficiente.

### Por Qué Importa el Contexto

Claude Code lee archivos automáticamente según sea necesario, pero existen herramientas externas para:
- **Preparación pre-sesión**: Volcado de código relevante antes de comenzar
- **Flujos de trabajo entre herramientas**: Alimentar contexto a modelos fuera de Claude Code
- **Análisis offline**: Preparar contexto para uso posterior

### Herramientas Disponibles

| Herramienta | Propósito | Cómo Funciona |
|-------------|----------|--------------|
| **gitingest** | Repo → volcado de texto | Extrae archivos relevantes en un solo archivo de texto para consumo del LLM |
| **repo2txt** | Repo → contexto formateado | Similar a gitingest, con opciones de formato |
| **Context7 MCP** | Búsqueda de docs | Obtiene documentación de bibliotecas bajo demanda (ver [sección MCP](./ultimate-guide.md#mcp-servers)) |

### Cuándo Usar (y Cuándo No)

| Escenario | Mejor Enfoque |
|-----------|--------------|
| Trabajando en Claude Code | Deja que Claude lea archivos naturalmente -- no se necesita volcado previo |
| Alimentando contexto a ChatGPT/Gemini | gitingest/repo2txt útiles |
| Preparando spec para revisión del equipo | Exportar archivos relevantes para compartir |
| Monorepo muy grande (>1M LOC) | Puede ayudar con extracción selectiva |

> **Nota**: El acceso nativo a archivos de Claude Code generalmente es suficiente. Estas herramientas son más útiles para flujos de trabajo entre herramientas o cuando trabajas con modelos que no tienen acceso al sistema de archivos.

### Fuente

- Addy Osmani: [My AI Coding Workflow in 2026](https://addyosmani.com/blog/ai-coding-workflow/) -- Discute context packing como parte de un flujo de trabajo de desarrollo con IA más amplio

### Diagramas de Arquitectura como Contexto (Patrón Avanzado)

Para codebases OOP grandes, la investigación confirma que los LLMs tienen dificultades con el polimorfismo y razonamiento de dependencias cuando procesan archivos en fragmentos ([ACM 2024](https://dl.acm.org/doi/10.1145/3639474.3640052): "LLMs Still Can't Avoid Instanceof").

**Problema**: La fragmentación de archivos pierde relaciones estructurales (jerarquías de clases, implementaciones de interfaces, dependencias entre módulos).

**Solución**: Incluir diagramas de arquitectura en el contexto del proyecto para proporcionar relaciones explícitas.

#### Enfoques

| Enfoque | Mantenimiento | Costo en Tokens | Mejor Para |
|---------|-------------|----------------|-----------|
| **Archy MCP** | Cero (auto-generado) | Bajo demanda | Repos de GitHub con jerarquías de clases |
| **Mermaid en línea** | Manual | 200-500 tokens | Vistas arquitectónicas personalizadas |
| **Referencia PlantUML** | Manual | Mínimo | Integración enterprise/IDE |

#### Herramientas MCP para Visualización de Arquitectura

**Archy MCP** (phxdev1, abril 2025):
- Auto-genera Mermaid desde repos de GitHub o descripciones de texto
- Soporta: diagramas de flujo, diagramas de clases, diagramas de secuencia
- URL: [pulsemcp.com/servers/phxdev1-archy](https://www.pulsemcp.com/servers/phxdev1-archy)

**Mermaid MCP** (hustcc, 61.4K usuarios):
- Temas personalizados, colores de fondo
- Renderizado en tiempo real

**Blueprint MCP** (ArcadeAI):
- Descripciones de texto → diagramas técnicos
- Gestión de trabajos asíncronos

#### Ejemplo en Línea (CLAUDE.md)

```markdown
## Architecture Overview

\`\`\`mermaid
classDiagram
    class UserService {
        +authenticate()
        +getProfile()
    }
    class AuthProvider {
        <<interface>>
        +validate()
    }
    UserService --> AuthProvider
\`\`\`
```

#### Cuándo Usar

- Codebases OOP >20 módulos con herencia compleja
- Proyectos Java/Spring con polimorfismo profundo
- Cuando la descripción general de símbolos de Serena es insuficiente

#### Flujo de Trabajo Recomendado

1. **Prueba Serena primero**: `get_symbols_overview` + `find_symbol` (cero mantenimiento)
2. **Si es insuficiente**: Usa **Archy MCP** para auto-generar diagramas de clases
3. **Último recurso**: Mermaid en línea manual para vistas personalizadas

#### Idea Clave

> "La estructura del contexto importa más que el tamaño del contexto" -- Las relaciones explícitas mejoran el razonamiento del LLM en arquitecturas OOP.

**Fuente**: [Discusión en LinkedIn (enero 2026)](https://www.linkedin.com/posts/tigraff_uml-claude-wibecoding-activity-7420595633826258944-gGO5)

**Nota**: Patrón reportado en proyecto Java/Spring. No validado a escala. La alternativa Serena + grepai logra resultados similares con cero mantenimiento.

---

## Proveedores Alternativos (Soluciones de la Comunidad)

> ⚠️ **Aviso legal**: Esta sección documenta técnicas que existen en la comunidad
> solo por **completitud**. Estos métodos son:
> - **No probados** por el autor de la guía
> - **No recomendados** para uso en producción
> - **No soportados** por Anthropic
> - Sujetos a **restricciones de ToS** de varios proveedores
>
> **Nuestra recomendación**: Usa Claude Code con modelos Claude como fue diseñado,
> o usa herramientas diseñadas para soporte multi-proveedor (Aider, Continue.dev).

### Qué Existe

Claude Code lee `ANTHROPIC_BASE_URL` de las variables de entorno, siguiendo
las convenciones del SDK de Anthropic. Esto está pensado para gateways empresariales pero puede
técnicamente apuntar a cualquier proxy de API compatible con Anthropic.

### Variables de Entorno Conocidas

| Variable | Propósito | Estado |
|----------|----------|--------|
| `ANTHROPIC_BASE_URL` | Override del endpoint de API | No documentado para CC |
| `ANTHROPIC_MODEL` | Nombre de modelo predeterminado | Semi-documentado |
| `ANTHROPIC_AUTH_TOKEN` | Autenticación de API | Oficial |

### Por Qué No Lo Recomendamos

1. **Degradación de funcionalidades**: WebSearch, MCP, modos de pensamiento extendido están
   optimizados para Claude y se degradan con otros modelos
2. **Riesgos de ToS**: Los proxies de ingeniería inversa (ej., para GitHub Copilot)
   violan explícitamente los términos del proveedor
3. **Sin soporte**: Anthropic no puede ayudar a depurar configuraciones no-Claude
4. **Carga de mantenimiento**: Los proxies se rompen cuando los proveedores cambian las APIs
5. **Salidas engañosas**: Las respuestas no-Claude pueden no coincidir con el comportamiento esperado

### Mejores Alternativas

Si necesitas modelos locales o flexibilidad multi-proveedor:

| Necesidad | Herramienta Recomendada |
|-----------|------------------------|
| Modelos locales (Ollama, vLLM) | [Aider](https://aider.chat) |
| IDE multi-proveedor | [Continue.dev](https://continue.dev) |
| Claude + flexibilidad local | Aider (soporta ambos) |

### Lectura Adicional (Externa)

Para quienes entienden los riesgos y quieren explorar de todos modos:
- Discusiones de la comunidad en r/LocalLLaMA
- Documentación de LiteLLM para configuraciones de proxy
- Búsqueda en GitHub: "claude-code proxy"

*Intencionalmente no proporcionamos instrucciones paso a paso.*

---

*Volver a la [Guía Completa](./ultimate-guide.md#11-ai-ecosystem-complementary-tools) | [README Principal](../README.md)*
