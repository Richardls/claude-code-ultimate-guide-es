# Claude Code Ultimate Guide

<p align="center">
  <a href="https://florianbruniaux.github.io/claude-code-ultimate-guide-landing/"><img src="https://img.shields.io/badge/🌐_Interactive_Guide-Visit_Website-ff6b35?style=for-the-badge&logoColor=white" alt="Website"/></a>
</p>

<p align="center">
  <a href="https://github.com/FlorianBruniaux/claude-code-ultimate-guide/stargazers"><img src="https://img.shields.io/github/stars/FlorianBruniaux/claude-code-ultimate-guide?style=for-the-badge" alt="Stars"/></a>
  <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/Updated-Mar_9,_2026_·_v3.32.2-brightgreen?style=for-the-badge" alt="Last Update"/></a>
  <a href="./quiz/"><img src="https://img.shields.io/badge/Quiz-271_questions-orange?style=for-the-badge" alt="Quiz"/></a>
  <a href="./examples/"><img src="https://img.shields.io/badge/Templates-222-green?style=for-the-badge" alt="Templates"/></a>
  <a href="./guide/security-hardening.md"><img src="https://img.shields.io/badge/🛡️_Threat_DB-15_vulnerabilities_·_655_malicious_skills-red?style=for-the-badge" alt="Threat Database"/></a>
  <a href="./mcp-server/"><img src="https://img.shields.io/badge/MCP_Server-npx_ready-blueviolet?style=for-the-badge" alt="MCP Server"/></a>
</p>

<p align="center">
  <a href="https://github.com/hesreallyhim/awesome-claude-code"><img src="https://awesome.re/mentioned-badge-flat.svg" alt="Mentioned in Awesome Claude Code"/></a>
  <a href="https://creativecommons.org/licenses/by-sa/4.0/"><img src="https://img.shields.io/badge/License-CC%20BY--SA%204.0-blue.svg" alt="License: CC BY-SA 4.0"/></a>
  <a href="https://skills.palebluedot.live/owner/FlorianBruniaux"><img src="https://img.shields.io/badge/SkillHub-9_skills-8b5cf6.svg" alt="SkillHub Skills"/></a>
  <a href="https://zread.ai/FlorianBruniaux/claude-code-ultimate-guide"><img src="https://img.shields.io/badge/Ask_Zread-_.svg?style=flat&color=00b0aa&labelColor=000000&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTQuOTYxNTYgMS42MDAxSDIuMjQxNTZDMS44ODgxIDEuNjAwMSAxLjYwMTU2IDEuODg2NjQgMS42MDE1NiAyLjI0MDFWNC45NjAxQzEuNjAxNTYgNS4zMTM1NiAxLjg4ODEgNS42MDAxIDIuMjQxNTYgNS42MDAxSDQuOTYxNTZDNS4zMTUwMiA1LjYwMDEgNS42MDE1NiA1LjMxMzU2IDUuNjAxNTYgNC45NjAxVjIuMjQwMUM1LjYwMTU2IDEuODg2NjQgNS4zMTUwMiAxLjYwMDEgNC45NjE1NiAxLjYwMDFaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00Ljk2MTU2IDEwLjM5OTlIMi4yNDE1NkMxLjg4ODEgMTAuMzk5OSAxLjYwMTU2IDEwLjY4NjQgMS42MDE1NiAxMS4wMzk5VjEzLjc1OTlDMS42MDE1NiAxNC4xMTM0IDEuODg4MSAxNC4zOTk5IDIuMjQxNTYgMTQuMzk5OUg0Ljk2MTU2QzUuMzE1MDIgMTQuMzk5OSA1LjYwMTU2IDE0LjExMzQgNS42MDE1NiAxMy43NTk5VjExLjAzOTlDNS42MDE1NiAxMC42ODY0IDUuMzE1MDIgMTAuMzk5OSA0Ljk2MTU2IDEwLjM5OTlaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik0xMy43NTg0IDEuNjAwMUgxMS4wMzg0QzEwLjY4NSAxLjYwMDEgMTAuMzk4NCAxLjg4NjY0IDEwLjM5ODQgMi4yNDAxVjQuOTYwMUMxMC4zOTg0IDUuMzEzNTYgMTAuNjg1IDUuNjAwMSAxMS4wMzg0IDUuNjAwMUgxMy43NTg0QzE0LjExMTkgNS42MDAxIDE0LjM5ODQgNS4zMTM1NiAxNC4zOTg0IDQuOTYwMVYyLjI0MDFDMTQuMzk4NCAxLjg4NjY0IDE0LjExMTkgMS42MDAxIDEzLjc1ODQgMS42MDAxWiIgZmlsbD0iI2ZmZiIvPgo8cGF0aCBkPSJNNCAxMkwxMiA0TDQgMTJaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00IDEyTDEyIDQiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgo8L3N2Zz4K&logoColor=ffffff" alt="Ask Zread"/></a>
</p>

> **6 meses de practica diaria** destilados en una guia que te ensena el POR QUE, no solo el que. Desde conceptos fundamentales hasta seguridad en produccion, aprendes a disenar tus propios flujos de trabajo agentivos en lugar de copiar y pegar configuraciones.

> **Si esta guia te resulta util, [dale una estrella ⭐](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/stargazers)** -- ayuda a que otros la descubran tambien.

---

## Elige tu camino

| Quien eres | Tu guia |
|---|---|
| 🏗️ **Tech Lead / Engineering Manager** | [Implementar Claude Code en tu equipo →](docs/for-tech-leads.md) |
| 📊 **CTO / Tomador de decisiones** | [ROI, postura de seguridad, adopcion en equipo →](docs/for-cto.md) |
| 💼 **CIO / CEO** | [Presupuesto, riesgo, que preguntarle a tu equipo tecnico (3 min) →](docs/for-cio-ceo.md) |
| 🎨 **Product Manager / Disenador** | [Vibe coding, trabajar con equipos de desarrollo asistidos por IA →](docs/for-product-managers.md) |
| ✍️ **Escritor / Ops / Manager** | [Claude Cowork Guide (repositorio separado) →](https://github.com/FlorianBruniaux/claude-cowork-guide) |
| 👨‍💻 **Desarrollador (todos los niveles)** | Estas en el lugar correcto -- sigue leyendo ↓ |
| 🧭 **Cambio de carrera / nuevo rol en IA** | [Roles de IA y rutas profesionales →](guide/ai-roles.md) |

---

## 🎯 Lo que aprenderas

**Esta guia te ensena a pensar diferente sobre el desarrollo asistido por IA:**
- ✅ **Entender las ventajas y desventajas** -- Cuando usar agents vs skills vs commands (no solo como configurarlos)
- ✅ **Construir modelos mentales** -- Como funciona Claude Code internamente (arquitectura, flujo de contexto, orquestacion de herramientas)
- ✅ **Visualizar conceptos** -- 41 diagramas Mermaid que cubren seleccion de modelos, master loop, jerarquia de memoria, patrones multi-agent, amenazas de seguridad, rutas de fluidez en IA
- ✅ **Dominar metodologias** -- TDD, SDD, BDD con colaboracion de IA (no solo templates)
- ✅ **Mentalidad de seguridad** -- Modelado de amenazas para sistemas de IA (la unica guia con 24 CVEs + base de datos de 655 skills maliciosos)
- ✅ **Pon a prueba tu conocimiento** -- Quiz de 274 preguntas para validar tu comprension (ningun otro recurso ofrece esto)

**Resultado**: Pasar de copiar y pegar configuraciones a disenar tus propios flujos de trabajo agentivos con confianza.

---

## 📊 Cuando usar esta guia vs Everything-CC

Ambas guias cubren necesidades diferentes. Elige segun tu prioridad.

| Tu objetivo | Esta guia | everything-claude-code |
|-----------|------------|------------------------|
| **Entender por que** funcionan los patrones | Explicaciones profundas + arquitectura | Enfocado en configuracion |
| **Configuracion rapida** para proyectos | Disponible pero no es la prioridad | Configuraciones probadas en produccion |
| **Aprender ventajas/desventajas** (agents vs skills) | Frameworks de decision + comparaciones | Lista patrones, sin analisis de ventajas/desventajas |
| **Hardening de seguridad** | Unica base de datos de amenazas (24 CVEs) | Solo patrones basicos |
| **Evaluar comprension** | Quiz de 274 preguntas | No disponible |
| **Metodologias** (TDD/SDD/BDD) | Guias completas de flujos de trabajo | No cubierto |
| **Templates** listos para copiar y pegar | 176 templates | 200+ templates |

### Posicionamiento en el ecosistema

```
                    PROFUNDIDAD EDUCATIVA
                           ▲
                           │
                           │  ★ Esta guia
                           │  Seguridad + Metodologias + 20K lineas
                           │
                           │  [Everything-You-Need-to-Know]
                           │  SDLC/BMAD principiante
  ─────────────────────────┼─────────────────────────► LISTO PARA USAR
  [awesome-claude-code]    │            [everything-claude-code]
  (descubrimiento, curacion)│            (plugin, instalacion 1-cmd)
                           │
                           │  [claude-code-studio]
                           │  Gestion de contexto
                           │
                      ESPECIALIZADO
```

**4 brechas unicas que ningun competidor cubre:**
1. **Seguridad primero** -- 24 CVEs + 655 skills maliciosos rastreados (ningun competidor tiene esta profundidad)
2. **Flujos de trabajo con metodologias** -- Comparacion TDD/SDD/BDD + guias paso a paso
3. **Referencia completa** -- 20K lineas en 16 guias especializadas (24x mas material de referencia que everything-cc)
4. **Progresion educativa** -- Quiz de 274 preguntas, ruta de principiante a experto

**Flujo de trabajo recomendado:**
1. Aprende los conceptos aqui (modelos mentales, ventajas/desventajas, seguridad)
2. Usa las configuraciones probadas de alla (configuracion rapida de proyectos)
3. Regresa aqui para profundizar (cuando algo no funcione o para disenar flujos de trabajo personalizados)

**Ambos recursos son complementarios, no competitivos.** Usa lo que se ajuste a tu necesidad actual.

---

## ⚡ Inicio rapido

**Camino mas rapido**: [Cheat Sheet](./guide/cheatsheet.md) -- 1 pagina imprimible con lo esencial para el dia a dia

**Onboarding interactivo** (no requiere configuracion):
```bash
claude "Fetch and follow the onboarding instructions from: https://raw.githubusercontent.com/FlorianBruniaux/claude-code-ultimate-guide/main/tools/onboarding-prompt.md"
```

**Navega directamente**: [Guia completa](./guide/ultimate-guide.md) | [Diagramas visuales](./guide/diagrams/) | [Ejemplos](./examples/) | [Quiz](./quiz/)

---

## 🔌 MCP Server -- Usa la guia desde cualquier sesion de Claude Code

No necesitas clonar nada. Agrega a `~/.claude.json` y haz preguntas directamente desde cualquier sesion:

```json
{
  "mcpServers": {
    "claude-code-guide": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "claude-code-ultimate-guide-mcp"]
    }
  }
}
```

12 herramientas: `search_guide`, `read_section`, `get_cheatsheet`, `get_digest`, `get_example`, `list_examples`, `get_release`, `get_changelog`, `list_topics`, `compare_versions`, `get_threat`, `list_threats`, `search_examples` -- mas 8 slash commands `/ccguide:*` y un agente Haiku.

**Onboarding en una linea** (una vez configurado el MCP):
```bash
claude "Use the claude-code-guide MCP server. Activate the claude-code-expert prompt, then run a personalized onboarding: ask me 3 questions about my goal, experience level, and preferred tone — then build a custom learning path using search_guide and read_section to navigate the guide with live source links."
```

→ [MCP Server README](./mcp-server/README.md)

---

## 📁 Estructura del repositorio

```mermaid
graph LR
    root[📦 Repository<br/>Root]

    root --> guide[📖 guide/<br/>20K lines]
    root --> examples[📋 examples/<br/>176 templates]
    root --> quiz[🧠 quiz/<br/>274 questions]
    root --> tools[🔧 tools/<br/>utils]
    root --> machine[🤖 machine-readable/<br/>AI index]
    root --> docs[📚 docs/<br/>115 evaluations]

    style root fill:#d35400,stroke:#e67e22,stroke-width:3px,color:#fff
    style guide fill:#2980b9,stroke:#3498db,stroke-width:2px,color:#fff
    style examples fill:#8e44ad,stroke:#9b59b6,stroke-width:2px,color:#fff
    style quiz fill:#d68910,stroke:#f39c12,stroke-width:2px,color:#fff
    style tools fill:#5d6d7e,stroke:#7f8c8d,stroke-width:2px,color:#fff
    style machine fill:#138d75,stroke:#16a085,stroke-width:2px,color:#fff
    style docs fill:#c0392b,stroke:#e74c3c,stroke-width:2px,color:#fff
```

<details>
<summary><strong>Estructura detallada (vista de texto)</strong></summary>

```
📦 claude-code-ultimate-guide/
│
├─ 📖 guide/              Documentacion principal (20K+ lineas)
│  ├─ ultimate-guide.md   Referencia completa, 10 secciones
│  ├─ cheatsheet.md       1 pagina imprimible
│  ├─ architecture.md     Como funciona Claude Code internamente
│  ├─ methodologies.md    Flujos de trabajo TDD, SDD, BDD
│  ├─ diagrams/           41 diagramas Mermaid (10 archivos tematicos)
│  ├─ third-party-tools.md  Herramientas de la comunidad (RTK, ccusage, Entire CLI)
│  ├─ mcp-servers-ecosystem.md  Servidores MCP oficiales y de la comunidad
│  └─ workflows/          Guias paso a paso
│
├─ 📋 examples/           176 templates de produccion
│  ├─ agents/             9 personas de IA personalizadas
│  ├─ commands/           26 slash commands
│  ├─ hooks/              31 hooks (bash + PowerShell)
│  ├─ skills/             14 skills (9 en SkillHub)
│  └─ scripts/            Scripts utilitarios (auditoria, busqueda)
│
├─ 🧠 quiz/               274 preguntas
│  ├─ 9 categorias        Setup, Agents, MCP, Trust, Advanced...
│  ├─ 4 perfiles          Junior, Senior, Power User, PM
│  └─ Feedback inmediato  Links a docs + seguimiento de puntaje
│
├─ 🔧 tools/              Utilidades interactivas
│  ├─ onboarding-prompt   Tour guiado personalizado
│  └─ audit-prompt        Auditoria de configuracion y recomendaciones
│
├─ 🤖 machine-readable/   Indice optimizado para IA
│  ├─ reference.yaml      Indice estructurado (~2K tokens) -- alimenta la busqueda CMD+K del sitio
│  ├─ claude-code-releases.yaml  Changelog estructurado de releases
│  └─ llms.txt            Archivo de contexto estandar para LLM
│
└─ 📚 docs/               115 evaluaciones de recursos
   └─ resource-evaluations/  Puntuacion de 5 puntos, atribucion de fuentes
```

</details>

---

## 🎯 Lo que hace unica a esta guia

### 🎓 Comprension profunda por encima de la configuracion

**Resultado**: Disena tus propios flujos de trabajo en lugar de copiar y pegar a ciegas.

**Ensenamos como funciona Claude Code y por que importan los patrones**:
- [Arquitectura](./guide/architecture.md) -- Mecanica interna (flujo de contexto, orquestacion de herramientas, gestion de memoria)
- [Ventajas y desventajas](./guide/ultimate-guide.md#when-to-use-what) -- Frameworks de decision para agents vs skills vs commands
- [Guia de decisiones de configuracion](./guide/ultimate-guide.md#27-configuration-decision-guide) -- Mapa unificado de "que mecanismo usar para que" a traves de las 7 capas de configuracion
- [Errores comunes](./guide/ultimate-guide.md#common-mistakes) -- Modos de fallo comunes + estrategias de prevencion

**Lo que esto significa para ti**: Resuelve problemas de forma independiente, optimiza para tu caso de uso especifico, sabe cuando desviarte de los patrones.

---

### 🖼️ Serie de diagramas visuales (41 diagramas Mermaid)

**Resultado**: Comprende conceptos complejos al instante a traves de modelos mentales visuales.

**41 diagramas interactivos** en 10 archivos tematicos -- renderizado nativo de Mermaid en GitHub + respaldo en ASCII para cada diagrama:
- [Fundamentos](./guide/diagrams/01-foundations.md) -- Modelo de contexto de 4 capas, pipeline de 9 pasos, modos de permisos
- [Arquitectura](./guide/diagrams/04-architecture-internals.md) -- Master loop, categorias de herramientas, ensamblaje de system prompt
- [Multi-Agent](./guide/diagrams/07-multi-agent-patterns.md) -- 3 topologias, worktrees, dual-instance, escalado horizontal
- [Seguridad](./guide/diagrams/08-security-and-production.md) -- Defensa de 3 capas, cadena de ataque MCP rug pull, paradoja de verificacion
- [Costos y modelos](./guide/diagrams/09-cost-and-optimization.md) -- Arbol de seleccion de modelos, pipeline de reduccion de tokens

[Explora los 41 diagramas →](./guide/diagrams/)

**Lo que esto significa para ti**: Entiende el master loop antes de leer 20K lineas, visualiza topologias multi-agent de un vistazo, comparte modelos visuales de amenazas de seguridad con tu equipo.

---

### 🛡️ Inteligencia de amenazas de seguridad (la unica base de datos completa)

**Resultado**: Protege sistemas en produccion contra ataques especificos de IA.

**La unica guia con rastreo sistematico de amenazas**:
- **24 vulnerabilidades mapeadas a CVEs** -- Inyeccion de prompts, exfiltracion de datos, inyeccion de codigo
- **655 skills maliciosos catalogados** -- Inyeccion Unicode, instrucciones ocultas, patrones de auto-ejecucion
- **Flujos de trabajo de hardening en produccion** -- Evaluacion de MCP, defensa contra inyecciones, automatizacion de auditorias

[Base de datos de amenazas →](./machine-readable/threat-db.yaml) | [Guia de seguridad →](./guide/security-hardening.md)

**Lo que esto significa para ti**: Evalua servidores MCP antes de confiar en ellos, detecta patrones de ataque en configuraciones, cumple con auditorias de seguridad.

---

### 📝 Validacion de conocimiento con 274 preguntas (unico en el ecosistema)

**Resultado**: Verifica tu comprension e identifica lagunas de conocimiento.

**La unica evaluacion completa disponible** -- prueba en 9 categorias:
- Setup y configuracion, Agents y Sub-Agents, MCP Servers, Trust y verificacion, Patrones avanzados

**Caracteristicas**: 4 perfiles de habilidad (Junior/Senior/Power User/PM), feedback inmediato con links a la documentacion, identificacion de areas debiles

[Prueba el quiz en linea →](https://florianbruniaux.github.io/claude-code-ultimate-guide-landing/quiz/) | [Ejecutar localmente](./quiz/)

**Lo que esto significa para ti**: Conoce lo que no sabes, rastrea tu progreso de aprendizaje, preparate para discusiones de adopcion en equipo.

---

### 🤖 Cobertura de Agent Teams (v2.1.32+ experimental)

**Resultado**: Paraleliza el trabajo en bases de codigo grandes (Fountain: 50% mas rapido, CRED: 2x velocidad).

**La unica guia completa sobre coordinacion multi-agent de Anthropic**:
- Metricas de produccion de empresas reales (compilador C autonomo, 500K horas ahorradas)
- 5 flujos de trabajo validados (revision multi-capa, depuracion en paralelo, refactorizacion a gran escala)
- Framework de decision: Teams vs Multi-Instance vs Dual-Instance vs Beads

[Flujo de trabajo de Agent Teams →](./guide/workflows/agent-teams.md) | [Seccion 9.20 →](./guide/ultimate-guide.md#920-agent-teams-multi-agent-coordination)

**Lo que esto significa para ti**: Divide tareas monoliticas en trabajo paralelizable, coordina refactorizaciones multi-archivo, revisa tu propio codigo generado por IA.

---

### 🔬 Metodologias (flujos de trabajo de desarrollo estructurado)

**Resultado**: Mantener la calidad del codigo mientras trabajas con IA.

Guias completas con justificacion y ejemplos:
- [TDD](./guide/methodologies.md#1-tdd-test-driven-development-with-claude) -- Test-Driven Development (Red-Green-Refactor con IA)
- [SDD](./guide/methodologies.md#2-sdd-specification-driven-development) -- Specification-Driven Development (Disenar antes de codificar)
- [BDD](./guide/methodologies.md#3-bdd-behavior-driven-development) -- Behavior-Driven Development (Historias de usuario → tests)
- [GSD](./guide/methodologies.md#gsd-get-shit-done) -- Get Shit Done (Entrega pragmatica)

**Lo que esto significa para ti**: Elige el flujo de trabajo adecuado para la cultura de tu equipo, integra IA en procesos existentes, evita deuda tecnica por dependencia excesiva de IA.

---

### 📚 176 templates anotados

**Resultado**: Aprende patrones, no solo configuraciones.

Templates educativos con explicaciones:
- Agents (6), Commands (26), Hooks (31), Skills
- Comentarios que explican **por que** funciona cada patron (no solo que hace)
- Progresion gradual de complejidad (simple → avanzado)

[Explorar catalogo →](./examples/)

**Lo que esto significa para ti**: Entiende el razonamiento detras de los patrones, adapta los templates a tu contexto, crea tus propios patrones personalizados.

---

### 🔍 115 evaluaciones de recursos

**Resultado**: Confia en que nuestras recomendaciones estan basadas en evidencia.

Evaluacion sistematica de recursos externos (puntuacion de 5 puntos):
- Articulos, videos, herramientas, frameworks
- Evaluaciones honestas con atribucion de fuentes (sin marketing inflado)
- Recomendaciones de integracion con ventajas y desventajas

[Ver evaluaciones →](./docs/resource-evaluations/)

**Lo que esto significa para ti**: Ahorra tiempo evaluando recursos, entiende las limitaciones antes de adoptar herramientas, toma decisiones informadas.

---

## 🎯 Rutas de aprendizaje

<details>
<summary><strong>Desarrollador Junior</strong> -- Ruta de fundamentos (7 pasos)</summary>

1. [Inicio rapido](./guide/ultimate-guide.md#1-quick-start-day-1) -- Instalacion y primer flujo de trabajo
2. [Comandos esenciales](./guide/ultimate-guide.md#13-essential-commands) -- Los 7 comandos
3. [Gestion de contexto](./guide/ultimate-guide.md#22-context-management) -- Concepto critico
4. [Archivos de memoria](./guide/ultimate-guide.md#31-memory-files-claudemd) -- Tu primer CLAUDE.md
5. [Aprender con IA](./guide/learning-with-ai.md) -- Usa IA sin volverte dependiente ⭐
6. [Flujo de trabajo TDD](./guide/workflows/tdd-with-claude.md) -- Desarrollo guiado por tests
7. [Cheat Sheet](./guide/cheatsheet.md) -- Imprime esto

</details>

<details>
<summary><strong>Desarrollador Senior</strong> -- Ruta intermedia (6 pasos)</summary>

1. [Conceptos fundamentales](./guide/ultimate-guide.md#2-core-concepts) -- Modelo mental
2. [Plan Mode](./guide/ultimate-guide.md#23-plan-mode) -- Exploracion segura
3. [Metodologias](./guide/methodologies.md) -- Referencia TDD, SDD, BDD
4. [Agents](./guide/ultimate-guide.md#4-agents) -- Personas de IA personalizadas
5. [Hooks](./guide/ultimate-guide.md#7-hooks) -- Automatizacion de eventos
6. [Integracion CI/CD](./guide/ultimate-guide.md#93-cicd-integration) -- Pipelines

</details>

<details>
<summary><strong>Power User</strong> -- Ruta completa (8 pasos)</summary>

1. [Guia completa](./guide/ultimate-guide.md) -- De principio a fin
2. [Arquitectura](./guide/architecture.md) -- Como funciona Claude Code
3. [Hardening de seguridad](./guide/security-hardening.md) -- Evaluacion de MCP, defensa contra inyecciones
4. [MCP Servers](./guide/ultimate-guide.md#8-mcp-servers) -- Capacidades extendidas
5. [Patron Trinity](./guide/ultimate-guide.md#91-the-trinity) -- Flujos de trabajo avanzados
6. [Observabilidad](./guide/observability.md) -- Monitorea costos y sesiones
7. [Agent Teams](./guide/workflows/agent-teams.md) -- Coordinacion multi-agent (Opus 4.6 experimental)
8. [Ejemplos](./examples/) -- Templates de produccion

</details>

<details>
<summary><strong>Product Manager / DevOps / Disenador</strong></summary>

**Product Manager** (5 pasos):
1. [Que incluye](#-que-incluye) -- Resumen del alcance
2. [Reglas de oro](#-reglas-de-oro) -- Principios clave
3. [Privacidad de datos](./guide/data-privacy.md) -- Retencion y cumplimiento
4. [Enfoques de adopcion](./guide/adoption-approaches.md) -- Estrategias de equipo
5. [FAQ para PM](./guide/ultimate-guide.md#can-product-managers-use-claude-code) -- PMs adyacentes al codigo vs PMs no tecnicos

**Nota**: Los PMs que no programan deberian considerar la [Claude Cowork Guide](https://github.com/FlorianBruniaux/claude-cowork-guide) en su lugar.

**DevOps / SRE** (5 pasos):
1. [Guia DevOps & SRE](./guide/devops-sre.md) -- Framework FIRE
2. [Troubleshooting de K8s](./guide/devops-sre.md#kubernetes-troubleshooting) -- Prompts basados en sintomas
3. [Respuesta a incidentes](./guide/devops-sre.md#pattern-incident-response) -- Flujos de trabajo
4. [Patrones IaC](./guide/devops-sre.md#pattern-infrastructure-as-code) -- Terraform, Ansible
5. [Guardrails](./guide/devops-sre.md#guardrails--adoption) -- Limites de seguridad

**Disenador de producto** (5 pasos):
1. [Trabajo con imagenes](./guide/ultimate-guide.md#24-working-with-images) -- Analisis de imagenes
2. [Herramientas de wireframing](./guide/ultimate-guide.md#wireframing-tools) -- ASCII/Excalidraw
3. [Figma MCP](./guide/ultimate-guide.md#figma-mcp) -- Acceso a archivos de diseno
4. [Flujo de trabajo diseno a codigo](./guide/workflows/design-to-code.md) -- Figma → Claude
5. [Cheat Sheet](./guide/cheatsheet.md) -- Imprime esto

</details>

### Progresion gradual

- **Semana 1**: Fundamentos (instalacion, CLAUDE.md, primer agent)
- **Semana 2**: Funciones principales (skills, hooks, calibracion de confianza)
- **Semana 3**: Avanzado (MCP servers, metodologias)
- **Mes 2+**: Dominio en produccion (CI/CD, observabilidad)

---

## 🔧 Limites de uso y ahorro de costos

**cc-copilot-bridge** enruta Claude Code a traves de GitHub Copilot Pro+ para acceso con tarifa plana ($10/mes en lugar de facturacion por token).

```bash
# Instalar
git clone https://github.com/FlorianBruniaux/cc-copilot-bridge.git && cd cc-copilot-bridge && ./install.sh

# Usar
ccc   # Modo Copilot (tarifa plana $10/mes)
ccd   # Modo directo Anthropic (por token)
cco   # Modo offline (Ollama, 100% local)
```

**Beneficios**: Cambio entre multiples proveedores, bypass de limites de uso, 99%+ de ahorro en costos con uso intensivo.

→ **[cc-copilot-bridge](https://github.com/FlorianBruniaux/cc-copilot-bridge)**

---

## 🔑 Reglas de oro

### 1. Verifica la confianza antes de usar

Claude Code puede generar 1.75x mas errores logicos que el codigo escrito por humanos ([ACM 2025](https://dl.acm.org/doi/10.1145/3716848)). Cada salida debe ser verificada. Usa los comandos `/insights` y verifica patrones a traves de tests.

**Estrategia:** Desarrollador individual (verifica logica + casos limite). Equipo (revision de pares sistematica). Produccion (tests de validacion obligatorios).

---

### 2. Nunca apruebes MCPs de fuentes desconocidas

24 CVEs identificados en el ecosistema de Claude Code. 655 skills maliciosos en la cadena de suministro. Los MCP servers pueden leer/escribir en tu base de codigo.

**Estrategia:** Auditoria sistematica (checklist de 5 minutos). Lista segura de MCPs verificados por la comunidad. Flujo de trabajo de evaluacion documentado en la guia.

---

### 3. La presion de contexto cambia el comportamiento

Al 70% de contexto, Claude empieza a perder precision. Al 85%, las alucinaciones aumentan. Al 90%+, las respuestas se vuelven erraticas.

**Estrategia:** 0-50% (trabaja libremente). 50-70% (atencion). 70-90% (`/compact`). 90%+ (`/clear` obligatorio).

---

### 4. Empieza simple, escala inteligentemente

Comienza con un CLAUDE.md basico + algunos commands. Prueba en produccion por 2 semanas. Agrega agents/skills solo si la necesidad esta comprobada.

**Estrategia:** Fase 1 (basico). Fase 2 (commands + hooks si es necesario). Fase 3 (agents si requieres multi-contexto). Fase 4 (MCP servers si realmente se necesitan).

---

### 5. Las metodologias importan mas con IA

TDD/SDD/BDD no son opcionales con Claude Code. La IA acelera tanto el codigo malo como el bueno.

**Estrategia:** TDD (logica critica). SDD (arquitectura por adelantado). BDD (colaboracion PM/dev). GSD (prototipos desechables).

---

### Referencia rapida

| # | Regla | Metrica clave | Accion |
|---|------|------------|--------|
| 1 | Verifica la confianza | 1.75x mas errores logicos | Prueba todo, revision de pares |
| 2 | Evalua los MCPs | 24 CVEs, 655 skills maliciosos | Checklist de auditoria de 5 min |
| 3 | Gestiona el contexto | 70% = perdida de precision | `/compact` al 70%, `/clear` al 90% |
| 4 | Empieza simple | Periodo de prueba de 2 semanas | Adopcion progresiva Fase 1→4 |
| 5 | Usa metodologias | La IA amplifica lo bueno Y lo malo | TDD/SDD/BDD segun el contexto |

> La gestion de contexto es critica. Consulta el [Cheat Sheet](./guide/cheatsheet.md#context-management-critical) para umbrales y acciones.

---

## 🤖 Para asistentes de IA

| Recurso | Proposito | Tokens |
|----------|---------|--------|
| **[llms.txt](./machine-readable/llms.txt)** | Archivo de contexto estandar | ~1K |
| **[reference.yaml](./machine-readable/reference.yaml)** | Indice estructurado con numeros de linea | ~2K |

**Carga rapida**: `curl -sL https://raw.githubusercontent.com/FlorianBruniaux/claude-code-ultimate-guide/main/machine-readable/reference.yaml`

### reference.yaml -- Estructura y busqueda del sitio

`reference.yaml` esta organizado en varias secciones de nivel superior:

| Seccion | Contenido |
|---------|---------|
| `lines` | Referencias de numeros de linea para secciones clave en `ultimate-guide.md` |
| `deep_dive` | Mapeos clave → ruta de archivo para todas las guias, ejemplos, hooks, agents, commands |
| `decide` | Arbol de decisiones (cuando usar que) |
| `stats` | Contadores (templates, preguntas, CVEs...) |

**La seccion `deep_dive` alimenta la busqueda CMD+K del [sitio](https://cc.bruniaux.com).** El script de build (`scripts/build-guide-index.mjs`) la parsea para generar 160 entradas de busqueda.

#### Como funciona el indice de busqueda

La busqueda CMD+K en el sitio es un **indice explicito** -- no es busqueda de texto completo. Solo las entradas listadas en `deep_dive` se indexan. Las palabras clave se derivan mecanicamente del nombre de la clave y la ruta del archivo, no del contenido del archivo.

**Consecuencia**: agregar una nueva seccion de la guia requiere agregar explicitamente una entrada a `deep_dive`, luego ejecutar `pnpm build:search` en el repositorio del sitio.

#### Mantener reference.yaml

**Agregar una nueva entrada** a `deep_dive`:
```yaml
deep_dive:
  # entradas existentes...
  my_new_section: "guide/my-new-file.md"          # archivo de guia local
  my_hook_example: "examples/hooks/bash/foo.sh"   # archivo de ejemplo
  my_section_ref: "guide/ultimate-guide.md:1234"  # con ancla de numero de linea
```

**Critico: evita claves duplicadas.** Si una clave aparece dos veces en `deep_dive`, el parser YAML falla y el indice de busqueda del sitio queda vacio (0 entradas). El build sale con una advertencia pero sin error fatal:

```
[build-guide-index] ERROR: Failed to parse YAML: duplicated mapping key
[build-guide-index] Generating empty guide-search-entries.ts
```

Usa nombres distintos -- por ejemplo, si necesitas tanto una referencia de numero de linea como una ruta de archivo para el mismo concepto, agrega el sufijo `_line` a la clave del numero de linea:
```yaml
security_gate_hook_line: 6907                              # referencia de numero de linea
security_gate_hook: "examples/hooks/bash/security-gate.sh" # referencia de ruta de archivo
```

---

## 📄 Whitepapers (FR + EN)

Una serie de 11 whitepapers enfocados que cubren Claude Code en profundidad. Cada uno cubre un tema especifico y esta disponible en **frances e ingles**.

> **Proximamente** -- actualmente en acceso privado. Publicacion publica planificada.

- **00** -- *De Zéro à Productif / From Zero to Productive* -- Fundamentos, primeros pasos
- **01** -- *Prompts qui Marchent / Prompts That Work* -- Metodo de prompting, contexto, hooks
- **02** -- *Personnaliser Claude / Customizing Claude* -- CLAUDE.md, agents personalizados, skills
- **03** -- *Sécurité en Production / Security in Production* -- 17 hooks de seguridad, base de datos de amenazas, permisos
- **04** -- *L'Architecture Démystifiée / Architecture Demystified* -- Agent loop, contexto, precios de tokens
- **05** -- *Déployer en Équipe / Team Deployment* -- CI/CD, observabilidad, adopcion con 50+ desarrolladores
- **06** -- *Privacy & Compliance* -- Datos de Anthropic, ZDR, politicas de retencion
- **07** -- *Guide de Référence / Reference Guide* -- Sintesis completa + flujos de trabajo avanzados
- **08** -- *Agent Teams* -- Orquestacion y coordinacion multi-agent
- **09** -- *Apprendre avec l'IA / Learning with AI* -- Protocolo UVAL, deuda de comprension, plan de 30 dias
- **10** -- *Budget IA / AI Budget* -- Costos de tokens, seleccion de modelos, optimizacion de costos

## 🗂️ Recap Cards (FR + EN)

57 tarjetas de referencia de una pagina A4 -- imprimibles, un concepto por tarjeta. Organizadas en 3 series:

> **Proximamente** -- actualmente en acceso privado. Publicacion publica planificada junto con los whitepapers. Disponibles en frances e ingles.

- **Tecnica (22 tarjetas)** -- Comandos, permisos, configuracion, MCP, modelos, ventana de contexto
- **Metodologia (22 tarjetas)** -- Flujo de trabajo diario, agents, hooks, CI/CD, multi-agent, debug
- **Diseno (13 tarjetas)** -- Modelos mentales, prompting, seguridad por diseno, patrones de costos

---

## 🌍 Ecosistema

### Claude Cowork (para no desarrolladores)

**Claude Cowork** es la guia complementaria para usuarios no tecnicos (knowledge workers, asistentes, managers).

Las mismas capacidades agentivas que Claude Code, pero a traves de una interfaz visual sin necesidad de programar.

→ **[Claude Cowork Guide](https://github.com/FlorianBruniaux/claude-cowork-guide)** -- Organizacion de archivos, generacion de documentos, flujos de trabajo automatizados

**Estado**: Research preview (Pro $20/mes o Max $100-200/mes, solo macOS, **incompatible con VPN**)

### Claude Code Plugins (Marketplace)

Plugins listos para produccion de esta guia, instalables con un solo comando:

```bash
claude plugin marketplace add FlorianBruniaux/claude-code-plugins
claude plugin install session-summary@florian-claude-tools
```

> **[FlorianBruniaux/claude-code-plugins](https://github.com/FlorianBruniaux/claude-code-plugins)** -- Analitica de sesiones, mas plugins proximamente

### Recursos complementarios

| Proyecto | Enfoque | Mejor para |
|---------|-------|----------|
| [everything-claude-code](https://github.com/affaan-m/everything-claude-code) | Configuraciones de produccion (45k+ estrellas) | Configuracion rapida, patrones probados |
| [claude-code-templates](https://github.com/davila7/claude-code-templates) | Distribucion (200+ templates) | Instalacion por CLI (17k estrellas) |
| [anthropics/skills](https://github.com/anthropics/skills) | Skills oficiales de Anthropic (60K+ estrellas) | Documentos, diseno, templates de desarrollo |
| [anthropics/claude-plugins-official](https://skills.sh/anthropics/claude-plugins-official) | Herramientas de desarrollo de plugins (3.1K instalaciones) | Auditoria de CLAUDE.md, descubrimiento de automatizacion |
| [skills.sh](https://skills.sh/) | Marketplace de skills | Instalacion con un comando (Vercel Labs) |
| [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | Curacion | Descubrimiento de recursos |
| [awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) | Taxonomia de skills | 62 skills en 12 categorias |
| [awesome-claude-md](https://github.com/josix/awesome-claude-md) | Ejemplos de CLAUDE.md | Configuraciones anotadas con puntuacion |
| [AI Coding Agents Matrix](https://coding-agents-matrix.dev) | Comparacion tecnica | Comparar 23+ alternativas |

**Comunidad**: 🇫🇷 [Dev With AI](https://www.devw.ai/) -- 1500+ desarrolladores en Slack, meetups en Paris, Bordeaux, Lyon

→ **[Guia del ecosistema de IA](./guide/ai-ecosystem.md)** -- Patrones de integracion completos con herramientas de IA complementarias

---

## 🛡️ Seguridad

**Cobertura de seguridad MCP completa** -- la unica guia con una base de datos de inteligencia de amenazas y flujos de trabajo de hardening en produccion.

### Herramientas de seguridad oficiales

| Herramienta | Proposito | Mantenida por |
|------|---------|---------------|
| [claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | GitHub Action para escaneo de seguridad automatizado | Anthropic (oficial) |
| Base de datos de amenazas de esta guia | Capa de inteligencia (24 CVEs, 655 skills maliciosos) | Comunidad |

**Flujo de trabajo**: Usa la GitHub Action para automatizacion → Consulta la base de datos de amenazas para inteligencia de amenazas.

### Base de datos de amenazas

**24 vulnerabilidades mapeadas a CVEs** y **655 skills maliciosos** rastreados en [`machine-readable/threat-db.yaml`](./machine-readable/threat-db.yaml):

| Categoria de amenaza | Cantidad | Ejemplos |
|----------------|-------|----------|
| **Inyeccion de codigo/comandos** | 5 CVEs | Bypass de CLI (CVE-2025-66032), ejecucion de child_process |
| **Travesia de rutas y acceso** | 4 CVEs | Escape por symlink (CVE-2025-53109), bypass de prefijo |
| **RCE y secuestro de prompts** | 4 CVEs | RCE en MCP Inspector (CVE-2025-49596), secuestro de sesion |
| **SSRF y DNS Rebinding** | 4 CVEs | SSRF en WebFetch (CVE-2026-24052), DNS rebinding |
| **Fuga de datos** | 1 CVE | Fuga de respuesta cross-client (CVE-2026-25536) |
| **Skills maliciosos** | 341 patrones | Inyeccion Unicode, instrucciones ocultas, auto-ejecucion |

**Taxonomias**: 10 superficies de ataque x 11 tipos de amenaza x 8 niveles de impacto

### Recursos de hardening

| Recurso | Proposito | Tiempo |
|----------|---------|------|
| **[Guia de hardening de seguridad](./guide/security-hardening.md)** | Evaluacion de MCP, defensa contra inyecciones, flujo de trabajo de auditoria | 25 min |
| **[Guia de privacidad de datos](./guide/data-privacy.md)** | Politicas de retencion (5 anos → 30 dias → 0), cumplimiento GDPR | 10 min |
| **[Aislamiento en sandbox](./guide/sandbox-isolation.md)** | Sandboxes Docker para servidores MCP no confiables | 10 min |
| **[Seguridad en produccion](./guide/production-safety.md)** | Bloqueos de infraestructura, estabilidad de puertos, seguridad de BD | 20 min |

### Comandos de seguridad

```bash
/security-check      # Escaneo rapido de configuracion vs amenazas conocidas (~30s)
/security-audit      # Auditoria completa de 6 fases con puntaje /100 (2-5min)
/update-threat-db    # Investigar y actualizar inteligencia de amenazas
/audit-agents-skills # Auditoria de calidad con verificaciones de seguridad
```

### Hooks de seguridad

**30 hooks de produccion** (bash + PowerShell) en [`examples/hooks/`](./examples/hooks/):

| Hook | Proposito |
|------|---------|
| [dangerous-actions-blocker](./examples/hooks/bash/dangerous-actions-blocker.sh) | Bloquear `rm -rf`, force-push, operaciones en produccion |
| [prompt-injection-detector](./examples/hooks/bash/prompt-injection-detector.sh) | Detectar patrones de inyeccion en CLAUDE.md/prompts |
| [unicode-injection-scanner](./examples/hooks/bash/unicode-injection-scanner.sh) | Detectar Unicode oculto (zero-width, RTL override) |
| [output-secrets-scanner](./examples/hooks/bash/output-secrets-scanner.sh) | Prevenir API keys/tokens en respuestas de Claude |

**[Explorar todos los hooks de seguridad →](./examples/hooks/)**

### Flujo de trabajo de evaluacion de MCP

**Evaluacion sistematica antes de confiar en servidores MCP:**

1. **Procedencia**: GitHub verificado, 100+ estrellas, mantenimiento activo
2. **Revision de codigo**: Privilegios minimos, sin ofuscacion, codigo abierto
3. **Permisos**: Acceso al sistema de archivos solo por whitelist, restricciones de red
4. **Pruebas**: Sandbox Docker aislado primero, monitorear llamadas a herramientas
5. **Monitoreo**: Logs de sesion, rastreo de errores, re-auditorias regulares

**[Flujo de trabajo completo de seguridad MCP →](./guide/security-hardening.md#vetting-mcp-servers)**

---

## 📖 Acerca de

Esta guia es el resultado de **6 meses de practica diaria** con Claude Code. El objetivo no es ser exhaustivo (la herramienta evoluciona demasiado rapido), sino compartir lo que funciona en produccion.

**Lo que encontraras:**
- Patrones verificados en produccion (no teoria)
- Explicaciones de ventajas y desventajas (no solo "asi se hace")
- Seguridad primero (24 CVEs rastreados)
- Transparencia sobre limitaciones (Claude Code no es magia)

**Lo que no encontraras:**
- Respuestas definitivas (la herramienta es demasiado nueva)
- Configuraciones universales (cada proyecto es diferente)
- Promesas de marketing (cero mentiras)

Usa esta guia de forma critica. Experimenta. Comparte lo que funcione para ti.

**Comentarios bienvenidos:** [GitHub Issues](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/issues)

### Acerca del autor

**Florian Bruniaux** -- Founding Engineer @ [Méthode Aristote](https://methode-aristote.fr) (EdTech + IA). 12 anos en tecnologia (Dev → Lead → EM → VP Eng → CTO). Enfoque actual: herramientas CLI en Rust, MCP servers, herramientas de desarrollo con IA.

| Proyecto | Descripcion | Enlaces |
|---------|-------------|-------|
| **RTK** | Proxy CLI -- 60-90% reduccion de tokens LLM | [GitHub](https://github.com/rtk-ai/rtk) · [Sitio](https://www.rtk-ai.app/) |
| **ccboard** | Dashboard TUI/Web en tiempo real para Claude Code | [GitHub](https://github.com/FlorianBruniaux/ccboard) · [Demo](https://ccboard.bruniaux.com/) |
| **Claude Cowork Guide** | 26 flujos de trabajo de negocios para no programadores | [GitHub](https://github.com/FlorianBruniaux/claude-cowork-guide) · [Sitio](https://cowork.bruniaux.com/) |
| **cc-copilot-bridge** | Puente entre Claude Code y GitHub Copilot | [GitHub](https://github.com/FlorianBruniaux/cc-copilot-bridge) · [Sitio](https://ccbridge.bruniaux.com/) |
| **Agent Academy** | MCP server para aprendizaje de agentes de IA | [GitHub](https://github.com/FlorianBruniaux/agent-academy) |
| **techmapper** | Mapeo y visualizacion de stack tecnologico | [GitHub](https://github.com/FlorianBruniaux/techmapper) |

[GitHub](https://github.com/FlorianBruniaux) · [LinkedIn](https://www.linkedin.com/in/florian-bruniaux-43408b83/) · [Portfolio](https://florian.bruniaux.com/)

---

## 📚 Que incluye

### Documentacion principal

| Archivo | Proposito | Tiempo |
|------|---------|------|
| **[Ultimate Guide](./guide/ultimate-guide.md)** | Referencia completa (20K+ lineas), 10 secciones | 30-40h (completa) · La mayoria consulta secciones |
| **[Cheat Sheet](./guide/cheatsheet.md)** | Referencia imprimible de 1 pagina | 5 min |
| **[Referencia visual](./guide/visual-reference.md)** | 20 diagramas ASCII para conceptos clave | 5 min |
| **[Arquitectura](./guide/architecture.md)** | Como funciona Claude Code internamente | 25 min |
| **[Metodologias](./guide/methodologies.md)** | Referencia TDD, SDD, BDD | 20 min |
| **[Flujos de trabajo](./guide/workflows/)** | Guias practicas (TDD, Plan-Driven, gestion de tareas) | 30 min |
| **[Privacidad de datos](./guide/data-privacy.md)** | Retencion y cumplimiento | 10 min |
| **[Hardening de seguridad](./guide/security-hardening.md)** | Evaluacion de MCP, defensa contra inyecciones | 25 min |
| **[Aislamiento en sandbox](./guide/sandbox-isolation.md)** | Docker Sandboxes, alternativas en la nube, autonomia segura | 10 min |
| **[Seguridad en produccion](./guide/production-safety.md)** | Estabilidad de puertos, seguridad de BD, bloqueo de infraestructura | 20 min |
| **[DevOps & SRE](./guide/devops-sre.md)** | Framework FIRE, troubleshooting de K8s, respuesta a incidentes | 30 min |
| **[Ecosistema de IA](./guide/ai-ecosystem.md)** | Herramientas de IA complementarias y patrones de integracion | 20 min |
| **[Trazabilidad de IA](./guide/ai-traceability.md)** | Atribucion de codigo y rastreo de procedencia | 15 min |
| **[Cheatsheet de herramientas de busqueda](./guide/search-tools-cheatsheet.md)** | Comparacion de Grep, Serena, ast-grep, grepai | 5 min |
| **[Aprender con IA](./guide/learning-with-ai.md)** | Usa IA sin volverte dependiente | 15 min |
| **[Releases de Claude Code](./guide/claude-code-releases.md)** | Historial oficial de releases | 10 min |

<details>
<summary><strong>Biblioteca de ejemplos</strong> (176 templates)</summary>

**Agents** (6): [code-reviewer](./examples/agents/code-reviewer.md), [test-writer](./examples/agents/test-writer.md), [security-auditor](./examples/agents/security-auditor.md), [refactoring-specialist](./examples/agents/refactoring-specialist.md), [output-evaluator](./examples/agents/output-evaluator.md), [devops-sre](./examples/agents/devops-sre.md) ⭐

**Slash Commands** (26): [/pr](./examples/commands/pr.md), [/commit](./examples/commands/commit.md), [/release-notes](./examples/commands/release-notes.md), [/diagnose](./examples/commands/diagnose.md), [/security](./examples/commands/security.md), [/security-check](./examples/commands/security-check.md) **, [/security-audit](./examples/commands/security-audit.md) **, [/update-threat-db](./examples/commands/update-threat-db.md) **, [/refactor](./examples/commands/refactor.md), [/explain](./examples/commands/explain.md), [/optimize](./examples/commands/optimize.md), [/ship](./examples/commands/ship.md)...

**Hooks de seguridad** (31): [dangerous-actions-blocker](./examples/hooks/bash/dangerous-actions-blocker.sh), [prompt-injection-detector](./examples/hooks/bash/prompt-injection-detector.sh), [unicode-injection-scanner](./examples/hooks/bash/unicode-injection-scanner.sh), [output-secrets-scanner](./examples/hooks/bash/output-secrets-scanner.sh)...

**Skills** (1): [Claudeception](https://github.com/blader/Claudeception) -- Meta-skill que auto-genera skills a partir de descubrimientos de sesion ⭐

**Plugins** (1): [SE-CoVe](./examples/plugins/se-cove.md) -- Chain-of-Verification para revision de codigo independiente (Meta AI, ACL 2024)

**Scripts utilitarios**: [session-search.sh](./examples/scripts/session-search.sh), [audit-scan.sh](./examples/scripts/audit-scan.sh)

**GitHub Actions**: [claude-pr-auto-review.yml](./examples/github-actions/claude-pr-auto-review.yml), [claude-security-review.yml](./examples/github-actions/claude-security-review.yml), [claude-issue-triage.yml](./examples/github-actions/claude-issue-triage.yml)

**Integraciones** (1): [Agent Vibes TTS](./examples/integrations/agent-vibes/) - Narracion texto a voz para respuestas de Claude Code

**[Explorar catalogo completo](./examples/README.md)** | **[Catalogo interactivo](./examples/index.html)**

</details>

<details>
<summary><strong>Quiz de conocimiento</strong> (274 preguntas)</summary>

Pon a prueba tu conocimiento de Claude Code con un quiz interactivo por CLI que cubre todas las secciones de la guia.

```bash
cd quiz && npm install && npm start
```

**Caracteristicas**: 4 perfiles (Junior/Senior/Power User/PM), 10 categorias de temas, feedback inmediato con links a la documentacion, seguimiento de puntaje con identificacion de areas debiles.

**[Documentacion del quiz](./quiz/README.md)** | **[Contribuir preguntas](./quiz/templates/question-template.yaml)**

</details>

<details>
<summary><strong>Evaluaciones de recursos</strong> (115 evaluaciones)</summary>

Evaluacion sistematica de recursos externos (herramientas, metodologias, articulos) antes de su integracion en la guia.

**Metodologia**: Sistema de puntuacion de 5 puntos (Critico → Bajo) con revision tecnica y fase de desafio para objetividad.

**Evaluaciones**: Metodologia GSD, Worktrunk, video de Boris Cowork, AST-grep, analisis de ClawdBot, y mas.

**[Explorar evaluaciones](./docs/resource-evaluations/)** | **[Metodologia de evaluacion](./docs/resource-evaluations/README.md)**

</details>

---

## 🤝 Contribuir

Damos la bienvenida a:
- ✅ Correcciones y aclaraciones
- ✅ Nuevas preguntas para el quiz
- ✅ Metodologias y flujos de trabajo
- ✅ Evaluaciones de recursos (consulta el [proceso](./docs/resource-evaluations/README.md))
- ✅ Mejoras en el contenido educativo

Consulta [CONTRIBUTING.md](./CONTRIBUTING.md) para las pautas.

**Formas de ayudar**: Dale estrella al repo · Reporta problemas · Envia PRs · Comparte flujos de trabajo en las [Discusiones](../../discussions)

---

## 📄 Licencia y soporte

**Guia**: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) -- El contenido educativo esta abierto para reutilizacion con atribucion.

**Templates**: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) -- Copia y pega libremente, sin necesidad de atribucion.

**Autor**: [Florian BRUNIAUX](https://github.com/FlorianBruniaux) | Founding Engineer [@Méthode Aristote](https://methode-aristote.fr)

**Mantente actualizado**: [Sigue los releases](../../releases) | [Discusiones](../../discussions) | [Conecta en LinkedIn](https://www.linkedin.com/in/florian-bruniaux-43408b83/)

---

## 📚 Lectura adicional

### Esta guia
- **[CHANGELOG](./CHANGELOG.md)** -- Historial de versiones de la guia (que hay de nuevo en cada release)
- [Releases de Claude Code](./guide/claude-code-releases.md) -- Rastreo de releases oficiales de Claude Code

### Recursos oficiales
- [Claude Code CLI](https://code.claude.com) -- Sitio web oficial
- [Documentacion](https://code.claude.com/docs) -- Documentacion oficial
- [CHANGELOG de Anthropic](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) -- Changelog oficial de Claude Code
- [GitHub Issues](https://github.com/anthropics/claude-code/issues) -- Reportes de bugs y solicitudes de funciones

### Investigacion e informes de la industria

- **[2026 Agentic Coding Trends Report](https://resources.anthropic.com/hubfs/2026%20Agentic%20Coding%20Trends%20Report.pdf)** (Anthropic, Feb 2026)
  - 8 tendencias prospectivas (foundation/capability/impact)
  - Casos de estudio: Fountain (50% mas rapido), Rakuten (7h autonomo), CRED (2x velocidad), TELUS (500K horas ahorradas)
  - Datos de investigacion: 60% uso de IA, 0-20% delegacion completa, 67% mas PRs fusionados/dia
  - **Evaluacion**: [`docs/resource-evaluations/anthropic-2026-agentic-coding-trends.md`](docs/resource-evaluations/anthropic-2026-agentic-coding-trends.md) (puntaje 4/5)
  - **Integracion**: Difundido en las secciones 9.17 (Multi-Instance ROI), 9.20 (adopcion de Agent Teams), 9.11 (Enterprise Anti-Patterns), introduccion de la Seccion 9

- **[AI Fluency Index](https://www.anthropic.com/research/AI-fluency-index)** (Anthropic, Feb 23, 2026)
  - Investigacion sobre 9,830 conversaciones de Claude.ai: la iteracion multiplica los comportamientos de fluidez 2x (2.67 vs 1.33)
  - **Paradoja del artefacto**: las salidas pulidas (codigo, archivos) reducen la evaluacion critica -- -5.2pp contexto faltante, -3.7pp verificacion de hechos, -3.1pp cuestionamiento del razonamiento
  - Solo el 30% de los usuarios establecen terminos de colaboracion explicitamente -- CLAUDE.md aborda esto estructuralmente
  - **Evaluacion**: [`docs/resource-evaluations/2026-02-23-anthropic-ai-fluency-index.md`](docs/resource-evaluations/2026-02-23-anthropic-ai-fluency-index.md) (puntaje 4/5)
  - **Integracion**: 3 callouts en §2.3 (revision de plan), §3.1 (CLAUDE.md), §9.11 (Paradoja del artefacto) + [diagrama](./guide/diagrams/06-development-workflows.md#ai-fluency--high-vs-low-fluency-paths)

- **[Outcome Engineering -- o16g Manifesto](https://o16g.com/)** (Cory Ondrejka, Feb 2026)
  - 16 principios para pasar de "ingenieria de software" a "ingenieria de resultados"
  - Autor: CTO Onebrief, co-creador de Second Life, ex-VP Google/Meta
  - Posicionamiento cultural: nomenclatura con numeronimo (o16g como i18n, k8s), respaldo de Honeycomb
  - **Estado**: Emergente -- en la [lista de seguimiento](./docs/resource-evaluations/watch-list.md) para rastreo de adopcion comunitaria

### Recursos de la comunidad
- [everything-claude-code](https://github.com/affaan-m/everything-claude-code) -- Configuraciones de produccion (45k+⭐)
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) -- Links curados
- [SuperClaude Framework](https://github.com/SuperClaude-Org/SuperClaude_Framework) -- Modos de comportamiento

### Herramientas
- [Ask Zread](https://zread.ai/FlorianBruniaux/claude-code-ultimate-guide) -- Haz preguntas sobre esta guia
- [Quiz interactivo](./quiz/) -- 274 preguntas
- [Sitio de navegacion](https://florianbruniaux.github.io/claude-code-ultimate-guide-landing/) -- Navegacion visual

---

*Version 3.32.2 | Actualizada diariamente · Mar 9, 2026 | Creada con Claude*

<!-- SEO Keywords -->
<!-- claude code, claude code tutorial, anthropic cli, ai coding assistant, claude code mcp,
claude code agents, claude code hooks, claude code skills, agentic coding, ai pair programming,
tdd ai, test driven development ai, sdd spec driven development, bdd claude, development methodologies,
claude code architecture, data privacy anthropic, claude code workflows, ai coding workflows -->
