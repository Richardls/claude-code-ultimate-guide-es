---
title: "Claude Code — Diagramas Visuales"
description: "41 diagramas interactivos Mermaid que cubren todos los conceptos principales de Claude Code"
tags: [referencia, arquitectura, diagramas, mermaid]
---

# Claude Code — Diagramas Visuales

41 diagramas interactivos Mermaid organizados en 10 archivos temáticos. Cada diagrama incluye una versión Mermaid (renderizada nativamente en GitHub) y una versión alternativa en ASCII.

> Para diagramas solo en ASCII y una referencia visual imprimible → [visual-reference.md](../visual-reference.md)

---

## Paleta Visual

Todos los diagramas usan la paleta consistente Bold Guy:

| Color | Hex | Uso |
|-------|-----|-----|
| Beige Cálido | `#F5E6D3` | Acciones del usuario, nodos de entrada |
| Naranja Brûlé | `#E87E2F` | Decisiones clave, acciones de Claude |
| Verde Suave | `#7BC47F` | Caminos de éxito, recomendaciones |
| Rojo de Alerta | `#E85D5D` | Peligro, anti-patrones, riesgos |
| Gris Neutro | `#B8B8B8` | Infraestructura, elementos pasivos |
| Azul Claro | `#6DB3F2` | Información, referencias a documentación |

## Convenciones de Mermaid

| Forma | Sintaxis | Significado |
|-------|----------|-------------|
| Rectángulo redondeado | `(text)` | Paso de proceso, acción |
| Diamante | `{text}` | Punto de decisión |
| Estadio | `([text])` | Terminal de inicio / fin |
| Hexágono | `{{text}}` | Sistema externo o API |
| Subrutina | `[[text]]` | Componente interno de Claude Code |
| Cilindro | `[(text)]` | Almacén de datos, estado persistente |

---

## Navegación

| Archivo | Diagramas | Temas |
|---------|-----------|-------|
| [01-foundations.md](./01-foundations.md) | 4 | Modelo de 4 capas, pipeline de flujo de trabajo, árbol de decisión, modos de permisos |
| [02-context-and-sessions.md](./02-context-and-sessions.md) | 4 | Zonas de contexto, jerarquía de memoria, teletransportación de sesión, contexto fresco |
| [03-configuration-system.md](./03-configuration-system.md) | 4 | Precedencia de configuración, skills vs commands vs agents, ciclo de vida de agentes, hooks |
| [04-architecture-internals.md](./04-architecture-internals.md) | 4 | Bucle maestro, categorías de herramientas, ensamblaje del system prompt, aislamiento de sub-agentes |
| [05-mcp-ecosystem.md](./05-mcp-ecosystem.md) | 4 | Mapa del ecosistema MCP, arquitectura MCP, ataque rug pull, jerarquía de configuración |
| [06-development-workflows.md](./06-development-workflows.md) | 5 | Ciclo TDD, pipeline spec-first, flujo con plan, refinamiento iterativo, caminos de fluidez con IA |
| [07-multi-agent-patterns.md](./07-multi-agent-patterns.md) | 5 | Topologías de agentes, worktrees, instancia dual, escalado horizontal, matriz de decisión |
| [08-security-and-production.md](./08-security-and-production.md) | 4 | Defensa en 3 capas, decisión de sandbox, paradoja de verificación, pipeline CI/CD |
| [09-cost-and-optimization.md](./09-cost-and-optimization.md) | 4 | Selección de modelo, optimización de costos, niveles de suscripción, reducción de tokens |
| [10-adoption-and-learning.md](./10-adoption-and-learning.md) | 3 | Caminos de incorporación, protocolo UVAL, calibración de confianza |
| **Total** | **41** | |

---

## Navegar por Caso de Uso

### "Soy nuevo en Claude Code — ¿por dónde empiezo?"
1. [Árbol de Decisión Rápido](./01-foundations.md#quick-decision-tree) — ¿Debería usar Claude Code?
2. [Pipeline de Flujo de Trabajo en 9 Pasos](./01-foundations.md#9-step-workflow-pipeline) — ¿Cómo funciona?
3. [Modos de Permisos](./01-foundations.md#permission-modes-comparison) — ¿Cuáles son los modos de seguridad?
4. [Caminos de Incorporación](./10-adoption-and-learning.md#onboarding-adaptive-learning-paths) — ¿Qué camino me conviene?

### "Quiero entender la arquitectura"
1. [El Bucle Maestro](./04-architecture-internals.md#the-master-loop) — Motor de ejecución central
2. [Ensamblaje del System Prompt](./04-architecture-internals.md#system-prompt-assembly) — Cómo se construye el contexto
3. [Sistema de Contexto de 4 Capas](./01-foundations.md#chatbot-to-context-system-4-layer-model) — El modelo de transformación
4. [Categorías de Herramientas](./04-architecture-internals.md#tool-categories) — Qué herramientas están disponibles

### "Me preocupa la seguridad"
1. [Ataque MCP Rug Pull](./05-mcp-ecosystem.md#mcp-rug-pull-attack-chain) — El principal vector de amenaza
2. [Defensa en 3 Capas](./08-security-and-production.md#security-3-layer-defense) — Cómo protegerte
3. [Árbol de Decisión de Sandbox](./08-security-and-production.md#sandbox-decision-tree) — Cuándo usar sandbox
4. [Paradoja de Verificación](./08-security-and-production.md#the-verification-paradox) — No confíes en que Claude se verifique a sí mismo

### "Quiero reducir mis costos de tokens"
1. [Flujo de Decisión de Selección de Modelo](./09-cost-and-optimization.md#model-selection-decision-flow) — Elige el modelo correcto
2. [Árbol de Optimización de Costos](./09-cost-and-optimization.md#cost-optimization-decision-tree) — Reducción sistemática de costos
3. [Pipeline de Reducción de Tokens](./09-cost-and-optimization.md#token-reduction-strategies-pipeline) — RTK + higiene de sesión
4. [Zonas de Gestión de Contexto](./02-context-and-sessions.md#context-management-zones) — Gestionar el tamaño del contexto

### "Quiero usar múltiples agentes"
1. [Topología de Equipos de Agentes](./07-multi-agent-patterns.md#agent-teams-topology-3-patterns) — 3 patrones de orquestación
2. [Matriz de Decisión Multi-Instancia](./07-multi-agent-patterns.md#multi-instance-decision-matrix) — ¿Qué patrón usar?
3. [Git Worktree Multi-Instancia](./07-multi-agent-patterns.md#git-worktree-multi-instance-pattern) — Aislamiento en paralelo
4. [Aislamiento de Contexto de Sub-Agentes](./04-architecture-internals.md#sub-agent-context-isolation) — Cómo se aíslan los agentes

### "Quiero configurar servidores MCP"
1. [Mapa del Ecosistema MCP](./05-mcp-ecosystem.md#mcp-server-ecosystem-map) — Qué servidores existen
2. [Arquitectura MCP](./05-mcp-ecosystem.md#mcp-architecture-client-server) — Cómo funciona
3. [Jerarquía de Configuración MCP](./05-mcp-ecosystem.md#mcp-config-hierarchy) — Dónde viven las configuraciones

---

*Volver a [guide/README.md](../README.md) | Diagramas ASCII → [visual-reference.md](../visual-reference.md)*
