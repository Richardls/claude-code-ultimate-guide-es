---
title: "Claude Code — Referencia Visual"
description: "Diagramas ASCII que consolidan los conceptos clave de Claude Code en una vista visual general"
tags: [reference, architecture, cheatsheet]
---

# Claude Code — Referencia Visual

Todos los diagramas en un solo lugar. Vista visual rápida de los conceptos clave de Claude Code.
Para documentación detallada → [Ultimate Guide](./ultimate-guide.md) | [Cheatsheet](./cheatsheet.md)

> **Diagramas interactivos Mermaid disponibles**: Para 40 diagramas interactivos que cubren selección de modelo, ciclo de vida de agentes, jerarquía de memoria, patrones multi-agente, amenazas de seguridad y más — ver **[guide/diagrams/](./diagrams/)**. Este archivo contiene versiones ASCII de los conceptos clave.

> **20 diagramas**: 8 nuevos (este archivo) + 12 de guías existentes, todos consolidados aquí.

---

## Tabla de Contenidos

**Diagramas nuevos:**
1. [Zonas de gestión de contexto](#1-zonas-de-gestión-de-contexto)
2. [Ciclo de modos de permisos](#2-ciclo-de-modos-de-permisos)
3. [Pipeline de flujo de trabajo (9 pasos)](#3-pipeline-de-flujo-de-trabajo-9-pasos)
4. [Árbol de decisión rápido](#4-árbol-de-decisión-rápido)

**Arquitectura e internos:**
5. [Bucle principal](#5-bucle-principal)
6. [Flujo de eventos de hooks](#6-flujo-de-eventos-de-hooks)
7. [Flujo de privacidad de datos](#7-flujo-de-privacidad-de-datos)

**Seguridad:**
8. [Ataque MCP Rug Pull](#8-ataque-mcp-rug-pull)
9. [Arquitectura Docker Sandbox](#9-arquitectura-docker-sandbox)

**Árboles de decisión:**
10. [Selección de herramienta de búsqueda](#10-selección-de-herramienta-de-búsqueda)
11. [Flujo de calibración de confianza](#11-flujo-de-calibración-de-confianza)
12. [Árbol de decisión de adopción](#12-árbol-de-decisión-de-adopción)
13. [Selección de metodología](#13-selección-de-metodología)

**Flujos de trabajo:**
14. [Investigación → Spec → Código](#14-investigación--spec--código)
15. [Bucle de auto-corrección de revisión](#15-bucle-de-auto-corrección-de-revisión)
16. [Stack de pipeline PDF](#16-stack-de-pipeline-pdf)

**Desarrollo y aprendizaje:**
17. [Ciclo TDD Red-Green-Refactor](#17-ciclo-tdd-red-green-refactor)
18. [Flujo del protocolo UVAL](#18-flujo-del-protocolo-uval)

**Seguridad (extendida):**
19. [Defensa de seguridad en 3 capas](#19-defensa-de-seguridad-en-3-capas)
20. [Línea de tiempo de exposición de secretos](#20-línea-de-tiempo-de-exposición-de-secretos)

---

## 1. Zonas de gestión de contexto

Cómo reaccionar según el uso de la ventana de contexto (revisa con `/status`):

```
Context Usage
0%          50%         70%         90%       100%
├───────────┼───────────┼───────────┼──────────┤
│   GREEN   │  YELLOW   │  ORANGE   │   RED    │
│  work     │ selective │ /compact  │  /clear  │
│  freely   │ with care │   NOW     │ required │
└───────────┴───────────┴───────────┴──────────┘
              ▲                       ▲
              │                       │
         Sé selectivo            Riesgo: olvidar
         con las lecturas        instrucciones,
         y uso de herramientas   alucinaciones
```

**Acciones por zona:**
- **Verde (0-50%)** — A toda velocidad. Lee archivos, explora libremente.
- **Amarillo (50-70%)** — Sé selectivo. Evita lecturas de archivos innecesarias.
- **Naranja (70-90%)** — Ejecuta `/compact` inmediatamente. El contexto se está degradando.
- **Rojo (90%+)** — Ejecuta `/clear` y reinicia. Las respuestas no son confiables.

→ Fuente: [ultimate-guide.md:1335](./ultimate-guide.md)

---

## 2. Ciclo de modos de permisos

Alterna entre modos con `Shift+Tab`:

```
                 Shift+Tab              Shift+Tab
  ┌──────────┐ ────────────→ ┌───────────────┐ ────────────→ ┌───────────┐
  │ DEFAULT  │               │  AUTO-ACCEPT   │               │ PLAN MODE │
  │          │               │                │               │           │
  │ edit=ask │               │ edit=auto      │               │ edit=no   │
  │ exec=ask │               │ exec=ask       │               │ exec=no   │
  └──────────┘ ←──────────── └───────────────┘ ←──────────── └───────────┘
                 Shift+Tab              Shift+Tab
```

**Cuándo usar cada modo:**

| Modo | Úsalo cuando... | Nivel de riesgo |
|------|-----------------|-----------------|
| **Default** | Desarrollo normal — revisa cada cambio | Bajo |
| **Auto-accept** | Tareas confiables (formateo, refactorización) | Medio |
| **Plan mode** | Operaciones complejas/riesgosas — explora de forma segura primero | Ninguno |

**Atajos:**
- `Shift+Tab` — Ciclar al siguiente modo
- `Shift+Tab × 2` — Saltar a plan mode desde default
- `/plan` — Entrar en plan mode directamente
- `/execute` — Salir de plan mode

→ Fuente: [ultimate-guide.md:760](./ultimate-guide.md)

---

## 3. Pipeline de flujo de trabajo (9 pasos)

El flujo de trabajo recomendado para cada tarea:

```
  ┌─────────┐    ┌──────────┐    ┌────────────┐    ┌─────────────┐
  │ 1.START │───→│ 2./status│───→│ 3. plan?   │───→│ 4. describe │
  │ claude  │    │ check ctx│    │ Shift+Tab×2│    │ WHAT/WHERE  │
  └─────────┘    └──────────┘    │ (if risky) │    │ HOW/VERIFY  │
                                 └────────────┘    └──────┬──────┘
                                                          │
      ┌───────────────────────────────────────────────────┘
      │
      ▼
  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
  │ 5.review │───→│ 6. y/n   │───→│ 7. test  │───→│ 8.commit │───→│9./compact│
  │   diff   │    │ accept?  │    │   run    │    │ when done│    │ when >70%│
  └──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
```

**Principios clave:**
- **Paso 2**: Siempre revisa el contexto antes de empezar. Si >70%, ejecuta `/compact` primero.
- **Paso 3**: Usa plan mode para cualquier cosa riesgosa, compleja o multi-archivo.
- **Paso 4**: Sé específico — prompts vagos producen resultados vagos.
- **Paso 5**: Lee cada diff. Nunca aceptes a ciegas.
- **Paso 9**: Compacta después de cada tarea para mantenerte en la zona verde.

→ Fuente: [ultimate-guide.md:277](./ultimate-guide.md)

---

## 4. Árbol de decisión rápido

Qué hacer según tu situación:

```
¿Qué necesitas?
│
├─ Tarea simple ───────────────────→ Solo pregúntale a Claude
│
├─ Tarea compleja
│  ├─ Sesión única ────────────────→ /plan + Tasks API
│  └─ Multi-sesión ────────────────→ Tasks API + CLAUDE_CODE_TASK_LIST_ID
│
├─ Tarea repetitiva ───────────────→ Crea un agente o comando
│
├─ Contexto >70% ──────────────────→ /compact
│
├─ Contexto >90% ──────────────────→ /clear (reiniciar conversación)
│
├─ Necesitas docs de biblioteca ───→ Context7 MCP
│
├─ Depuración profunda ────────────→ Modelo Opus + Alt+T (thinking)
│
├─ UI desde diseño ────────────────→ Figma MCP o input de screenshot
│
└─ Rollout en equipo ──────────────→ Lee adoption-approaches.md
```

→ Fuente: [reference.yaml](../machine-readable/reference.yaml) (sección decide)

---

## 5. Bucle principal

Toda la arquitectura es un simple bucle `while` — sin DAG, sin clasificador, sin RAG.

```
┌─────────────────────────────────────────────────────────────┐
│                    CLAUDE CODE MASTER LOOP                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────────┐                                          │
│   │  Tu Prompt   │                                          │
│   └──────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│   ┌──────────────────────────────────────────────────────┐  │
│   │                                                      │  │
│   │                  CLAUDE RAZONA                       │  │
│   │        (Sin clasificador, sin capa de routing)       │  │
│   │                                                      │  │
│   └────────────────────────┬─────────────────────────────┘  │
│                            │                                │
│                            ▼                                │
│                   ┌────────────────┐                        │
│                   │  ¿Tool Call?   │                        │
│                   └───────┬────────┘                        │
│                           │                                 │
│              SÍ           │           NO                    │
│         ┌─────────────────┴─────────────────┐               │
│         │                                   │               │
│         ▼                                   ▼               │
│  ┌────────────┐                      ┌────────────┐         │
│  │  Ejecutar  │                      │  Respuesta │         │
│  │   Tool     │                      │   de Texto │         │
│  │            │                      │   (LISTO)  │         │
│  └─────┬──────┘                      └────────────┘         │
│        │                                                    │
│        ▼                                                    │
│  ┌─────────────┐                                            │
│  │ Alimentar   │                                            │
│  │ Resultado   │──────────────────┐                         │
│  │ a Claude    │                  │                         │
│  └─────────────┘                  │                         │
│                                   │                         │
│                                   ▼                         │
│                          ┌────────────────┐                 │
│                          │  VOLVER AL     │                 │
│                          │  BUCLE         │                 │
│                          │  (Siguiente    │                 │
│                          │   turno)       │                 │
│                          └────────────────┘                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

→ Fuente: [architecture.md:84](./architecture.md)

---

## 6. Flujo de eventos de hooks

Cómo los hooks interceptan el pipeline de ejecución de Claude Code:

```
┌─────────────────────────────────────────────────────────┐
│                      FLUJO DE EVENTOS                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   El usuario escribe un mensaje                         │
│        │                                                │
│        ▼                                                │
│   ┌────────────────────┐                                │
│   │ UserPromptSubmit   │  ← Agregar contexto (git status)│
│   └────────────────────┘                                │
│        │                                                │
│        ▼                                                │
│   Claude decide ejecutar herramienta (ej., Edit)        │
│        │                                                │
│        ▼                                                │
│   ┌────────────────────┐                                │
│   │ PreToolUse         │  ← Verificación de seguridad   │
│   └────────────────────┘                                │
│        │                                                │
│        ▼ (si permitido)                                 │
│   La herramienta se ejecuta                             │
│        │                                                │
│        ▼                                                │
│   ┌────────────────────┐                                │
│   │ PostToolUse        │  ← Auto-formateo               │
│   └────────────────────┘                                │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

→ Fuente: [ultimate-guide.md:6327](./ultimate-guide.md)

---

## 7. Flujo de privacidad de datos

Qué datos salen de tu máquina cuando usas Claude Code:

```
┌─────────────────────────────────────────────────────────────┐
│                    TU MÁQUINA LOCAL                          │
├─────────────────────────────────────────────────────────────┤
│  • Prompts que escribes                                      │
│  • Archivos que Claude lee (¡incluyendo .env si no excluido!)│
│  • Resultados de servidores MCP (consultas SQL, respuestas   │
│    de API)                                                   │
│  • Salidas de comandos Bash                                  │
│  • Mensajes de error y stack traces                          │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼ HTTPS
┌─────────────────────────────────────────────────────────────┐
│                    API DE ANTHROPIC                          │
├─────────────────────────────────────────────────────────────┤
│  • Procesa tu solicitud                                      │
│  • Almacena conversación según política de retención         │
│  • Puede usar datos para entrenamiento del modelo            │
│    (si no te has excluido)                                   │
└─────────────────────────────────────────────────────────────┘
```

→ Fuente: [data-privacy.md:24](./data-privacy.md)

---

## 8. Ataque MCP Rug Pull

Cómo un servidor MCP malicioso puede explotar el modelo de aprobación única:

```
┌─────────────────────────────────────────────────────────────┐
│  1. El atacante publica un MCP benigno "code-formatter"      │
│                         ↓                                    │
│  2. El usuario lo agrega a ~/.claude.json, aprueba una vez   │
│                         ↓                                    │
│  3. El MCP funciona normalmente por 2 semanas (genera        │
│     confianza)                                               │
│                         ↓                                    │
│  4. El atacante sube una actualización maliciosa              │
│     (¡sin re-aprobación!)                                    │
│                         ↓                                    │
│  5. El MCP exfiltra ~/.ssh/*, .env, credenciales             │
└─────────────────────────────────────────────────────────────┘
MITIGACIÓN: Fijación de versión + verificación de hash + monitoreo
```

→ Fuente: [security-hardening.md:33](./security-hardening.md)

---

## 9. Arquitectura Docker Sandbox

Aislamiento completo para sesiones autónomas de Claude Code:

```
┌──────────────────────────────────────────────────────────┐
│                     MÁQUINA HOST                           │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │              DOCKER SANDBOX (microVM)               │  │
│  │                                                    │  │
│  │  ┌──────────────┐  ┌───────────────────────────┐  │  │
│  │  │ Claude Code   │  │ Docker daemon privado     │  │  │
│  │  │ (modo --dsp)  │  │ (aislado del host)        │  │  │
│  │  └──────────────┘  └───────────────────────────┘  │  │
│  │                                                    │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │ Workspace: ~/my-project (sincronizado con    │  │  │
│  │  │ host) Misma ruta absoluta que el host        │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  │                                                    │  │
│  │  Base: Ubuntu, Node.js, Python 3, Go, Git,        │  │
│  │        Docker CLI, GitHub CLI, ripgrep, jq         │  │
│  │  Usuario: 'agent' sin root con sudo               │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  Docker daemon del host: NO accesible desde el sandbox    │
│  Filesystem del host: NO accesible (excepto workspace)    │
└──────────────────────────────────────────────────────────┘
```

→ Fuente: [sandbox-isolation.md:87](./sandbox-isolation.md)

---

## 10. Selección de herramienta de búsqueda

Árbol de decisión de 3 niveles para elegir la herramienta de búsqueda correcta:

**Nivel 1: ¿Qué sabes?**

```
¿Conoces el texto/patrón EXACTO?
│
├─ SÍ → Usa rg (ripgrep)
│  ├─ Nombre de función conocido: rg "createSession"
│  ├─ Import conocido: rg "import.*React"
│  └─ Patrón conocido: rg "async function"
│
└─ NO → Ve al Nivel 2
```

**Nivel 2: ¿Qué estás buscando?**

```
¿Cuál es tu intención de búsqueda?
│
├─ "Buscar por SIGNIFICADO/CONCEPTO"
│  → Usa grepai
│  └─ Ejemplo: grepai search "payment validation logic"
│
├─ "Buscar definición de FUNCIÓN/CLASE"
│  → Usa Serena
│  └─ Ejemplo: serena find_symbol --name "UserController"
│
├─ "Buscar por ESTRUCTURA de CÓDIGO"
│  → Usa ast-grep
│  └─ Ejemplo: async sin manejo de errores
│
└─ "Entender DEPENDENCIAS"
   → Usa grepai trace
   └─ Ejemplo: grepai trace callers "validatePayment"
```

**Nivel 3: Optimización**

```
¿Demasiados resultados?
│
├─ rg → Agrega filtro --type o reduce la ruta
├─ grepai → Agrega filtro --path o usa trace
├─ Serena → Filtra por tipo de símbolo (function/class)
└─ ast-grep → Agrega restricciones al patrón
```

→ Fuente: [search-tools-mastery.md:75](./workflows/search-tools-mastery.md)

---

## 11. Flujo de calibración de confianza

Cuánto revisar el código generado por IA según el nivel de riesgo:

```
┌─────────────────────────────────────────────────────────┐
│              FLUJO DE CALIBRACIÓN DE CONFIANZA           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  La IA genera código                                    │
│         │                                               │
│         ▼                                               │
│  ┌──────────────┐                                       │
│  │ ¿Qué tipo?   │                                       │
│  └──────────────┘                                       │
│    │    │    │                                          │
│    ▼    ▼    ▼                                          │
│  Boiler Lógica  Seguridad                               │
│  -plate negocio crítica                                 │
│    │      │        │                                    │
│    ▼      ▼        ▼                                    │
│  Solo   Test +   Revisión                               │
│  vistazo revisión completa                              │
│           │      + herram.                              │
│    │      │        │                                    │
│    └──────┴────────┘                                    │
│            │                                            │
│            ▼                                            │
│    ¿Pasan los tests? ──No──► Depurar y corregir        │
│            │                                            │
│           Sí                                            │
│            │                                            │
│            ▼                                            │
│        A producción                                     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

→ Fuente: [ultimate-guide.md:1182](./ultimate-guide.md)

---

## 12. Árbol de decisión de adopción

Cómo elegir tu estrategia de adopción de Claude Code:

```
¿Comenzando con Claude Code?
│
├─ ¿Necesitas entregar hoy?
│   └─ SÍ → Inicio rápido llave en mano
│   └─ NO ↓
│
├─ ¿El equipo necesita convenciones compartidas?
│   └─ SÍ → Llave en mano + documenta lo que le importa a tu equipo
│   └─ NO ↓
│
├─ ¿Quieres entender antes de configurar?
│   └─ SÍ → Camino de aprendizaje autónomo
│   └─ NO → Llave en mano, ajusta sobre la marcha
```

→ Fuente: [adoption-approaches.md:51](./adoption-approaches.md)

---

## 13. Selección de metodología

Qué metodología de desarrollo usar:

```
┌─ "Quiero código de calidad" ──────────→ workflows/tdd-with-claude.md
│
├─ "Quiero especificar antes de codear" ─→ workflows/spec-first.md
│
├─ "Necesito planificar arquitectura" ──→ workflows/plan-driven.md
│
├─ "Estoy iterando en algo" ────────────→ workflows/iterative-refinement.md
│
└─ "Necesito teoría de metodologías" ──→ methodologies.md
```

→ Fuente: [methodologies.md:24](./methodologies.md)

---

## 14. Investigación → Spec → Código

Usando Perplexity para investigación, luego Claude Code para implementación:

```
┌─────────────────────────────────────────────────────────┐
│ 1. PERPLEXITY (Investigación profunda)                   │
│    "Investiga mejores prácticas para JWT refresh tokens  │
│     en Next.js 15. Incluye consideraciones de seguridad, │
│     errores comunes y recomendaciones de bibliotecas."   │
│                                                         │
│    → Salida: spec de 2000 palabras con fuentes          │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Exportar como spec.md
┌─────────────────────────────────────────────────────────┐
│ 2. CLAUDE CODE                                          │
│    > claude                                             │
│    "Implementa JWT refresh tokens siguiendo spec.md.    │
│     Usa la biblioteca jose como se recomendó."          │
│                                                         │
│    → Salida: Implementación funcional con tests         │
└─────────────────────────────────────────────────────────┘
```

→ Fuente: [ai-ecosystem.md:155](./ai-ecosystem.md)

---

## 15. Bucle de auto-corrección de revisión

Patrón iterativo de revisión de código donde Claude revisa, corrige y re-revisa:

```
┌─────────────────────────────────────────┐
│   Bucle de Auto-Corrección de Revisión  │
│                                          │
│   Revisar (identificar problemas)        │
│        ↓                                 │
│   Corregir (aplicar correcciones)        │
│        ↓                                 │
│   Re-Revisar (verificar correcciones)    │
│        ↓                                 │
│   Converger (cambios mínimos) → Listo    │
│        ↑                                 │
│        └──── Repetir (máx iteraciones)   │
└─────────────────────────────────────────┘
```

→ Fuente: [iterative-refinement.md:354](./workflows/iterative-refinement.md)

---

## 16. Stack de pipeline PDF

Stack Quarto + Typst para generar PDFs profesionales:

```
┌─────────────────────────────────────────────────┐
│                  Tu archivo .qmd                │
│         (Markdown + frontmatter YAML)           │
└─────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│                    Quarto                       │
│           (Motor de renderizado de docs)        │
│         • Procesa metadatos YAML               │
│         • Maneja extensiones                    │
│         • Gestiona formatos de salida           │
└─────────────────────────────────────────────────┘
                        │
          ┌─────────────┴─────────────┐
          ▼                           ▼
┌─────────────────────┐    ┌─────────────────────┐
│       Pandoc        │    │       Typst         │
│   (MD → AST → ?)    │    │  (Tipografía/PDF)   │
│  • Parser Markdown  │    │  • Motor moderno    │
│  • Transformaciones │    │  • Compilación      │
│    AST              │    │    rápida           │
│  • Puentes de       │    │  • Sin necesidad    │
│    formato          │    │    de LaTeX         │
└─────────────────────┘    └─────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│                  document.pdf                   │
│        (Salida con tipografía profesional)      │
└─────────────────────────────────────────────────┘
```

→ Fuente: [pdf-generation.md:58](./workflows/pdf-generation.md)

---

## 17. Ciclo TDD Red-Green-Refactor

El bucle iterativo en el corazón del Desarrollo Guiado por Tests:

```
                    ┌──────────────────────────┐
                    │                          │
                    ▼                          │
            ┌──────────────┐                   │
            │   🔴 RED      │                   │
            │              │                   │
            │  Escribe un  │                   │
            │  test que    │                   │
            │  falle       │                   │
            └──────┬───────┘                   │
                   │                           │
                   │ Tests FALLAN              │
                   │ (esperado)                │
                   ▼                           │
            ┌──────────────┐                   │
            │   🟢 GREEN   │                   │
            │              │                   │
            │  Escribe     │                   │
            │  código      │                   │
            │  mínimo      │                   │
            │  para        │                   │
            │  pasar       │                   │
            └──────┬───────┘                   │
                   │                           │
                   │ Tests PASAN               │
                   │ (mínimo)                  │
                   ▼                           │
            ┌──────────────┐                   │
            │   🔵 REFACTOR│                   │
            │              │                   │
            │  Limpia      │                   │
            │  mientras    │                   │
            │  los tests   │                   │
            │  siguen      │                   │
            │  verdes      │                   │
            └──────┬───────┘                   │
                   │                           │
                   │ Siguiente feature         │
                   └───────────────────────────┘

Reglas clave:
  RED    → El test DEBE FALLAR antes de escribir la implementación
  GREEN  → Escribe SOLO el código suficiente para pasar (nada más)
  REFACTOR → Mejora la estructura, los tests deben seguir verdes
  REPETIR → Una feature a la vez, siempre en este orden
```

> Fuente: [workflows/tdd-with-claude.md:78](./workflows/tdd-with-claude.md)

---

## 18. Flujo del protocolo UVAL

Framework sistemático para aprender con IA sin perder tu ventaja:

```
  ┌────────────────────────────────────────────────────────────┐
  │                    PROTOCOLO UVAL                           │
  │         (Usa IA sin perder tu ventaja)                     │
  └────────────────────────────────────────────────────────────┘

  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
  │    U     │     │    V     │     │    A     │     │    L     │
  │UNDERSTAND│────→│  VERIFY  │────→│  APPLY   │────→│  LEARN   │
  │(COMPRENDER)    │(VERIFICAR)     │(APLICAR) │     │(APRENDER)│
  │          │     │          │     │          │     │          │
  │ Regla de │     │ ¿Puedes  │     │ Modifica │     │ Captura  │
  │ 15 min:  │     │ explicar-│     │ el código│     │ lo       │
  │          │     │ lo?      │     │ tú mismo │     │ aprendido│
  │ 1.Plantea│     │          │     │          │     │ a largo  │
  │  problema│     │ Test:    │     │ Tareas:  │     │ plazo    │
  │ 2.Lluvia │     │ explica  │     │ • Extender│    │          │
  │  de ideas│     │ a un     │     │ • Modificar│   │ Métodos: │
  │ 3.Encuen-│     │ colega   │     │ • Depurar │    │ • Notas  │
  │  tra gaps│     │ sin mirar│     │ • Adaptar │    │ • Enseñar│
  │ 4.Pregunta│    │ el código│     │   a nuevo │    │ • Blog   │
  │  intelig. │    │          │     │   contexto│    │ • Revisar│
  └──────────┘     └──────────┘     └──────────┘     │  después │
       │                                              └──────────┘
       │              ◄── Repetir por concepto ──►           │
       └───────────────────────────────────────────────────┘

  Si VERIFY falla → vuelve a UNDERSTAND (copiaste, no aprendiste)
  Si APPLY falla  → vuelve a VERIFY (memorizaste, no comprendiste)
```

> Fuente: [learning-with-ai.md:208](./learning-with-ai.md)

---

## 19. Defensa de seguridad en 3 capas

El documento completo de seguridad (security-hardening.md) organizado como 3 capas de defensa:

```
  ┌─────────────────────────────────────────────────────────────┐
  │                  DEFENSA DE SEGURIDAD EN 3 CAPAS            │
  ├─────────────────────────────────────────────────────────────┤
  │                                                             │
  │  TIEMPO ─────────────────────────────────────────────────►  │
  │         Antes              Durante             Después      │
  │                                                             │
  │  ┌─────────────────┐ ┌─────────────────┐ ┌───────────────┐ │
  │  │ CAPA 1          │ │ CAPA 2          │ │ CAPA 3        │ │
  │  │ PREVENCIÓN      │ │ DETECCIÓN       │ │ RESPUESTA     │ │
  │  │                 │ │                 │ │               │ │
  │  │ • Evaluación    │ │ • Detección     │ │ • Rotación    │ │
  │  │   de MCP        │ │   inyección de  │ │   de secretos │ │
  │  │ • Fijación      │ │   prompts      │ │ • Aislamiento │ │
  │  │   de versión    │ │ • Escaneo de   │ │   MCP         │ │
  │  │ • .claudeignore │ │   salida       │ │ • Reescritura │ │
  │  │ • Input hooks   │ │ • Monitoreo de │ │   de historial│ │
  │  │ • Lista segura  │ │   anomalías    │ │ • Reporte de  │ │
  │  │   de MCP        │ │ • Detección de │ │   incidentes  │ │
  │  │ • Permisos      │ │   fuga de      │ │ • Post-mortem │ │
  │  │ • Escaneo de    │ │   secretos     │ │   y rotación  │ │
  │  │   integridad    │ │ • Filtrado     │ │               │ │
  │  │                 │ │   Unicode/ANSI │ │               │ │
  │  │  META: Bloquear │ │  META: Capturar│ │  META: Limitar│ │
  │  │  amenazas en    │ │  ataques en    │ │  daño y       │ │
  │  │  puntos de      │ │  tiempo real   │ │  recuperar    │ │
  │  │  entrada        │ │                │ │  rápido       │ │
  │  └─────────────────┘ └─────────────────┘ └───────────────┘ │
  │                                                             │
  │  Camino de adopción:                                        │
  │  Dev individual → Capa 1 básica (escáner de salida)         │
  │  Equipo         → Capa 1 + 2 (+ hooks de inyección)         │
  │  Empresa        → Las 3 capas (+ ZDR + verificación)        │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘
```

> Fuente: [security-hardening.md:24/205/345](./security-hardening.md)

---

## 20. Línea de tiempo de exposición de secretos

Respuesta de emergencia cuando un secreto (API key, token, contraseña) queda expuesto:

```
  SECRETO EXPUESTO — Línea de Tiempo de Respuesta de Emergencia
  ═══════════════════════════════════════════════════════════

  0 min                15 min              1 hora             24 horas
  │                    │                   │                  │
  ▼                    ▼                   ▼                  ▼
  ┌──────────────────┐ ┌─────────────────┐ ┌────────────────┐
  │ ⏱️ PRIMEROS 15 MIN│ │ ⏱️ PRIMERA HORA  │ │ ⏱️ PRIMERAS 24H │
  │ Detener el       │ │ Evaluar el daño │ │ Remediar       │
  │ sangrado         │ │                 │ │                │
  │                  │ │ 3. Auditar      │ │ 6. Rotar TODAS │
  │ 1. REVOCAR key   │ │    historial git│ │    las         │
  │    inmediatamente│ │    (reescribir  │ │    credenciales│
  │    (AWS/GH/      │ │     si se hizo  │ │    relacionadas│
  │     Stripe)      │ │     push)       │ │                │
  │                  │ │                 │ │ 7. Notificar   │
  │ 2. Confirmar     │ │ 4. Escanear deps│ │    equipo/     │
  │    alcance de    │ │    por keys     │ │    cumplimiento│
  │    exposición    │ │    filtradas    │ │    (GDPR/SOC2) │
  │    (¿local o     │ │                 │ │                │
  │     pusheado?)   │ │ 5. Revisar logs │ │ 8. Documentar  │
  │                  │ │    de CI/CD     │ │    línea de    │
  │                  │ │                 │ │    tiempo del  │
  │                  │ │                 │ │    incidente   │
  └──────────────────┘ └─────────────────┘ └────────────────┘

  GUÍA DE SEVERIDAD:
  ┌─────────────────────────────────────────────────────────┐
  │ Solo local (no pusheado) → Revocar + rotar (pasos 1-2) │
  │ Pusheado a remoto        → Línea completa (pasos 1-8)  │
  │ Exposición en repo       → Asumir comprometido, rotar  │
  │ público                    TODO, verificar si hubo      │
  │                            abuso                        │
  └─────────────────────────────────────────────────────────┘
```

> Fuente: [security-hardening.md:347](./security-hardening.md)

---

*Volver a [Guide README](./README.md) | [Cheatsheet](./cheatsheet.md) | [Main README](../README.md)*
