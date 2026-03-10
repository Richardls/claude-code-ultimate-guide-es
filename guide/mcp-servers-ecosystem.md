---
title: "Ecosistema de MCP Servers"
description: "Servidores MCP comunitarios validados, evaluados para preparación en producción y seguridad"
tags: [mcp, reference, integration]
---

# Ecosistema de MCP Servers

**Última actualización**: Febrero 2026 • **Próxima revisión**: Marzo 2026

Esta guía cubre servidores MCP comunitarios validados más allá de los servidores oficiales de Anthropic. Todos los servidores listados han sido evaluados en cuanto a preparación para producción, actividad de mantenimiento y seguridad.

## Tabla de Contenidos

- [Servidores Oficiales vs Comunitarios](#servidores-oficiales-vs-comunitarios)
- [Marco de Evaluación](#marco-de-evaluación)
- [Evolución del Ecosistema](#evolución-del-ecosistema)
- [Servidores Comunitarios Validados](#servidores-comunitarios-validados)
  - [Automatización de Navegador](#automatización-de-navegador)
  - [DevOps e Infraestructura](#devops-e-infraestructura)
  - [Seguridad y Análisis de Código](#seguridad-y-análisis-de-código)
  - [Búsqueda y Análisis de Código](#búsqueda-y-análisis-de-código)
  - [Documentación y Conocimiento](#documentación-y-conocimiento)
  - [Gestión de Proyectos](#gestión-de-proyectos)
  - [Orquestación](#orquestación)
- [Despliegue en Producción](#despliegue-en-producción)
- [Metodología de Revisión Mensual](#metodología-de-revisión-mensual)
- [Servidores Excluidos](#servidores-excluidos)

---

## Servidores Oficiales vs Comunitarios

| Tipo | Ejemplos | Características | Usar Cuando |
|------|----------|-----------------|-------------|
| **Oficial** | filesystem, memory, brave-search, github | Mantenidos por Anthropic, estabilidad garantizada | Opción predeterminada, funcionalidad principal |
| **Comunitario** | Playwright, Semgrep, Kubernetes | Mantenidos por organizaciones/individuos, pueden estar listos para producción | Necesidades especializadas, integración con el ecosistema |

**Diferencia clave**: Los servidores oficiales tienen respaldo de SLA de Anthropic, los servidores comunitarios requieren evaluación individual.

---

## Marco de Evaluación

Todos los servidores comunitarios se evalúan según estos criterios:

| Criterio | Umbral | Justificación |
|----------|--------|---------------|
| **GitHub Stars** | ≥50 | Validación mínima de la comunidad |
| **Release Reciente** | <3 meses | Mantenimiento activo |
| **Documentación** | README + ejemplos + configuración | Reduce fricción de adopción |
| **Tests/CI** | ✅ Automatizado | Asegura estabilidad |
| **Caso de Uso** | No cubierto por servidores oficiales | Evita redundancia |
| **Licencia** | OSS requerida | Sostenibilidad y auditabilidad |

**Componentes del Puntaje de Calidad**:
- Mantenimiento (10 puntos): Frecuencia de releases, tiempo de respuesta a issues
- Documentación (10 puntos): Completitud del README, ejemplos, solución de problemas
- Tests (10 puntos): Cobertura de tests, automatización CI/CD
- Rendimiento (10 puntos): Tiempo de respuesta, eficiencia de recursos
- Adopción (10 puntos): Uso por la comunidad, despliegues en producción

**Puntaje Total**: `/50` → Normalizado a `/10` para la calificación final.

---

## Evolución del Ecosistema

**Desarrollos importantes (Enero 2026)**:

### Estandarización de Linux Foundation

MCP se convierte en estándar oficial a través de la **Agentic AI Foundation** bajo la gobernanza de Linux Foundation.

- **Anuncio**: [YouTube - Linux Foundation](https://www.youtube.com/watch?v=btNbIY7KYwg)
- **Impacto**: Adopción empresarial, garantía de estabilidad a largo plazo

### Uso Avanzado de Herramientas MCP

Anthropic despliega optimizaciones para la gestión de contexto MCP:

- **Carga diferida**: Herramientas cargadas bajo demanda, no de entrada
- **Herramientas basadas en búsqueda**: Descubrimiento eficiente de herramientas en conjuntos grandes
- **Anuncio**: [Josh Twist LinkedIn](https://www.linkedin.com/posts/joshtwist_anthropic-recently-dropped-advanced-mcp-activity-7399492619581718528-g-Ip)

### Formato MCPB Bundle

Formato de bundle estandarizado para instalación de servidores MCP con un clic (reemplaza la gestión de dependencias en runtime).

- **Discusión**: [Reddit - r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/comments/1qkzdh0/mcp_server_installs_are_nondeterministic_heres/)
- **Beneficio**: Instalaciones determinísticas, reducción de fricción en la configuración

### MCP Apps (Herramientas de Trabajo Interactivas)

Claude ahora soporta herramientas interactivas mediante la especificación de MCP Apps:

- **Ejemplos**: Redacción en Slack, diagramas en Figma, líneas de tiempo en Asana
- **Anuncio**: [Smol.ai Newsletter](https://news.smol.ai/issues/26-01-26-mcp-apps)
- **Detalle**: Ver [guide/architecture.md:656](./architecture.md#mcp-extensions-apps-sep-1865)

### Integración con IDE

**Visual Studio 2026** integra nativamente Azure MCP Server, GitHub Copilot Chat y clientes MCP.

- **Anuncio**: [Microsoft DevBlogs](https://devblogs.microsoft.com/visualstudio/azure-mcp-server-now-built-in-with-visual-studio-2026-a-new-era-for-agentic-workflows/)

---

## Control de Versiones (Servidores Oficiales)

Estos servidores MCP fundamentales proporcionan automatización de control de versiones para todos los flujos de trabajo de desarrollo. **Servidores oficiales de Anthropic** con estabilidad garantizada.

### Git MCP (Anthropic)

**Servidor oficial de Anthropic** para interacción con repositorios Git mediante Model Context Protocol. Proporciona acceso programático a operaciones Git con salida estructurada y seguridad multiplataforma.

**Repositorio**: [modelcontextprotocol/servers/git](https://github.com/modelcontextprotocol/servers/tree/main/src/git)
**Licencia**: MIT
**Estado**: Desarrollo temprano (API sujeta a cambios)
**Stars**: 77,908+ (repositorio padre)

**Casos de Uso**:
- **Flujos de trabajo de commit automatizados**: La IA genera mensajes de commit, prepara cambios, hace commit
- **Análisis de log**: Filtra commits por fecha, autor, rama con salida estructurada
- **Gestión de ramas**: Crea ramas de funcionalidad, checkout, filtrado por SHA
- **Diffs eficientes en tokens**: Controla las líneas de contexto para revisiones de código enfocadas
- **Automatización multi-repo**: Gestiona múltiples repositorios en configuraciones monorepo

#### Características Clave

| Herramienta | Descripción | Parámetros |
|-------------|-------------|------------|
| `git_status` | Estado del árbol de trabajo (staged, unstaged, untracked) | - |
| `git_log` | Historial de commits con filtrado avanzado | `max_count`, `skip`, `start_timestamp`, `end_timestamp`, `author` |
| `git_diff` | Diff entre commits/ramas | `target`, `source`, `context_lines` |
| `git_diff_unstaged` | Cambios no preparados | `context_lines` |
| `git_diff_staged` | Cambios preparados | `context_lines` |
| `git_commit` | Crear commit | `message` |
| `git_add` | Preparar archivos/patrones | `files` |
| `git_reset` | Deshacer preparación de archivos | `files` |
| `git_branch` | Listar/filtrar ramas | `contains`, `not_contains` |
| `git_create_branch` | Crear nueva rama | `name` |
| `git_checkout` | Cambiar de rama/commit | `ref` |
| `git_show` | Mostrar detalles de commit | `revision` |

**Filtrado Avanzado** (`git_log`):
- **Fechas ISO 8601**: `2024-01-15T14:30:25`
- **Fechas relativas**: `2 weeks ago`, `yesterday`, `last month`
- **Fechas absolutas**: `2024-01-15`, `Jan 15 2024`
- **Filtrado por autor**: `--author="John Doe"`

#### Configuración

**Instalación (3 métodos)**:

```bash
# Método 1: UV (recomendado) - una sola línea
uvx mcp-server-git --repository /path/to/repo

# Método 2: pip + módulo Python
pip install mcp-server-git
python -m mcp_server_git

# Método 3: Docker (aislado)
docker run -v /path/to/repo:/repo ghcr.io/modelcontextprotocol/mcp-server-git
```

**Configuración de Claude Code** (`~/.claude.json`):

```json
{
  "mcpServers": {
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "/Users/you/projects/myrepo"]
    }
  }
}
```

**Soporte multi-repo**:

```json
{
  "mcpServers": {
    "git-main": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "/path/to/main-repo"]
    },
    "git-docs": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "/path/to/docs-repo"]
    }
  }
}
```

#### Integraciones con IDE

**Botones de instalación con un clic disponibles para**:
- **Claude Desktop** (macOS/Windows/Linux)
- **VS Code** (Stable + Insiders)
- **Zed**
- **Zencoder**

Consulta el [README oficial](https://github.com/modelcontextprotocol/servers/tree/main/src/git#quickstart) para los enlaces de integración.

#### Puntaje de Calidad

**8.5/10** ⭐⭐⭐⭐⭐

| Criterio | Puntaje | Notas |
|----------|---------|-------|
| Mantenimiento | 10/10 | Respaldado por Anthropic, desarrollo activo |
| Documentación | 9/10 | README completo, ejemplos, pero advertencias de desarrollo temprano |
| Tests | 8/10 | CI automatizado, cobertura en mejora |
| Rendimiento | 8/10 | Rápido (<100ms), salida estructurada reduce tokens |
| Adopción | 8/10 | Servidor oficial, 77K+ stars, amplio soporte de IDE |

#### Limitaciones y Soluciones Alternativas

| Limitación | Solución Alternativa |
|------------|---------------------|
| **Desarrollo temprano** (cambios de API) | Fija la versión en producción, monitorea releases |
| **Sin rebase interactivo** (flag `-i`) | Usa Bash tool para `git rebase -i` |
| **Sin soporte de reflog** | Usa Bash tool para `git reflog` |
| **Sin git bisect** | Usa Bash tool para `git bisect` |
| **Un solo repo por instancia** | Configura múltiples instancias de MCP server |

#### Matriz de Decisión: Git MCP vs GitHub MCP vs Bash Tool

**Cuándo usar cada herramienta**:

| Operación | Git MCP | GitHub MCP | Bash Tool | Justificación |
|-----------|---------|------------|-----------|---------------|
| **Commits locales** | ✅ Mejor | ❌ | ⚠️ OK | Salida estructurada, seguro multiplataforma |
| **Gestión de ramas** | ✅ Mejor | ❌ | ⚠️ OK | Filtrado de `git_branch`, contiene/excluye SHA |
| **Análisis de diff/log** | ✅ Mejor | ❌ | ⚠️ OK | Control de `context_lines`, eficiente en tokens |
| **Preparar archivos** | ✅ Mejor | ❌ | ⚠️ OK | Coincidencia de patrones (`git_add`), más seguro |
| **Creación de PR** | ❌ | ✅ Mejor | ⚠️ gh CLI | API de GitHub, labels, assignees, reviewers |
| **Gestión de issues** | ❌ | ✅ Mejor | ⚠️ gh CLI | Operaciones específicas de GitHub |
| **Verificación de estado CI/CD** | ❌ | ✅ Mejor | ⚠️ gh CLI | Integración con GitHub Actions |
| **Rebase interactivo** | ❌ | ❌ | ✅ Mejor | Git MCP no soporta el flag `-i` |
| **Recuperación con reflog** | ❌ | ❌ | ✅ Mejor | Operaciones avanzadas de Git |
| **Depuración con git bisect** | ❌ | ❌ | ✅ Mejor | Flujos de trabajo complejos de depuración |
| **Pipelines multi-herramienta** | ✅ | ✅ | ❌ | Los servidores MCP se componen con otras herramientas MCP |

**Árbol de Decisión**:

```
¿Es una operación específica de GitHub (PRs, Issues, Actions)?
├─ SÍ → Usa GitHub MCP
└─ NO → ¿Es una operación Git central (commit, branch, diff, log)?
    ├─ SÍ → Usa Git MCP (estructurado, seguro, eficiente en tokens)
    └─ NO → ¿Es una funcionalidad avanzada de Git (rebase -i, reflog, bisect)?
        ├─ SÍ → Usa Bash tool (flexibilidad)
        └─ NO → Por defecto usa Git MCP (más seguro, estructurado)
```

**Ejemplos de Flujo de Trabajo**:

| Flujo de Trabajo | Cadena de Herramientas | Justificación |
|------------------|----------------------|---------------|
| **Desarrollo de funcionalidad** | Git MCP (`git_create_branch` + `git_commit`) → GitHub MCP (PR) | Atómico, estructurado, ciclo de vida completo |
| **Análisis de historial de commits** | Git MCP (`git_log` con `start_timestamp: "2 weeks ago"`) | Filtrado eficiente en tokens, fechas relativas |
| **Preparación de code review** | Git MCP (`git_diff` con `context_lines: 3`) | Contexto enfocado, tokens reducidos |
| **Limpiar commits (rebase)** | Bash tool (`git rebase -i HEAD~5`) | Modo interactivo no disponible en Git MCP |
| **Recuperar commits perdidos** | Bash tool (`git reflog`) | Reflog no expuesto en Git MCP |
| **Caza de bugs con bisect** | Bash tool (`git bisect start/good/bad`) | Flujo de bisect no disponible en Git MCP |
| **Flujo de release automatizado** | Git MCP (commit + tag) → GitHub MCP (crear release) | Automatización completa, estructurado |

#### Recursos

- **GitHub**: https://github.com/modelcontextprotocol/servers/tree/main/src/git
- **Repositorio Padre**: https://github.com/modelcontextprotocol/servers (77,908+ stars)
- **MCP Inspector**: Herramienta de depuración para pruebas en vivo
- **Docker Hub**: `ghcr.io/modelcontextprotocol/mcp-server-git`

---

## Servidores Comunitarios Validados

### Automatización de Navegador

#### Playwright MCP (Microsoft)

**Servidor oficial de Microsoft** para automatización de navegador optimizado para LLMs. Usa árboles de accesibilidad en vez de capturas de pantalla, reduciendo el uso de tokens.

**Caso de Uso**: Agentes de programación con IA verifican su trabajo en navegadores (testing E2E, verificación de bugs).

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| Automatización de Navegador | Navegar, hacer clic, rellenar, hover (API de Playwright) |
| Extracción de Contenido | Datos estructurados mediante árboles de accesibilidad |
| Capturas de Pantalla | Página completa + específicas de elementos |
| Ejecución de JavaScript | Ejecutar código en el contexto de la página |
| Gestión de Sesiones | Estado persistente del navegador |
| Navegadores Soportados | Chromium, Firefox, WebKit |

**Configuración**:

```bash
# Instalación
npm install @microsoft/playwright-mcp
# o
npx @microsoft/playwright-mcp
```

**Configuración de Claude Code** (`~/.claude.json`):

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["--yes", "@microsoft/playwright-mcp"]
    }
  }
}
```

**Ejemplo de Uso**:

```
Usuario: "Navega a example.com, inicia sesión con email test@example.com, luego toma una captura de pantalla"

Claude: [Usa playwright_navigate → playwright_type → playwright_click → playwright_screenshot]

Resultado: Captura de pantalla + árbol de accesibilidad en contexto
```

**Puntaje de Calidad**: **8.8/10** ⭐⭐⭐⭐⭐

| Dimensión | Puntaje | Notas |
|-----------|---------|-------|
| Mantenimiento | 9/10 | Releases quincenales, equipo activo de Microsoft |
| Documentación | 9/10 | README completo, ejemplos, videos de Playwright Live |
| Tests | 10/10 | Suite de tests extensa, CI/CD automatizado |
| Rendimiento | 8/10 | Snapshots rápidos (~200ms), eficiente en memoria |
| Adopción | 8/10 | 2890+ usos (seguimiento de Smithery.ai) |

**Limitaciones y Soluciones Alternativas**:

| Limitación | Solución Alternativa |
|------------|---------------------|
| Sesión de navegador única | Usa session ID para persistir estado |
| Sin acceso a iframes cross-domain | Restringe a contenido same-origin |
| Límites de tamaño de captura (4K máx.) | Usa snapshots de elementos para páginas grandes |

**Alternativas**:

| Servidor | Ventaja | Desventaja |
|----------|---------|------------|
| **Playwright MCP** | Árboles de accesibilidad, nativo para LLM | Sin soporte de modelos de visión |
| Browserbase MCP | Basado en la nube, modo stealth | Costos de API, latencia |
| Puppeteer MCP | Ligero, solo JS | Datos menos estructurados |

**Recursos**:
- **GitHub**: https://github.com/microsoft/playwright-mcp
- **Releases**: https://github.com/microsoft/playwright-mcp/releases
- **Demo de Playwright Live**: https://youtu.be/CNzg1aPwrKI

---

#### Browserbase MCP

**Servidor oficial de Browserbase** para automatización de navegador en la nube. Incluye el agente Stagehand AI para ejecución autónoma de tareas.

**Caso de Uso**: Interacciones web complejas que requieren modo stealth, soporte de proxy o ejecución autónoma (web scraping, llenado de formularios, extracción de datos).

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| Control de Navegador | Chromium mediante la nube de Browserbase |
| Agente Stagehand | Ejecución autónoma de tareas (ej. "reservar un vuelo") |
| Extracción de Datos | Selectores CSS + extracción estructurada basada en esquemas |
| Anti-Detección | Modo stealth, soporte de proxy, rotación |
| Multi-Modelo | OpenAI, Claude, Gemini, LLM personalizado |

**Configuración**:

```bash
npm install @browserbasehq/mcp-server-browserbase
```

**Configuración**:

```json
{
  "mcpServers": {
    "browserbase": {
      "command": "npx",
      "args": ["@browserbasehq/mcp-server-browserbase"],
      "env": {
        "BROWSERBASE_API_KEY": "YOUR_KEY",
        "BROWSERBASE_PROJECT_ID": "YOUR_PROJECT_ID",
        "GEMINI_API_KEY": "YOUR_GEMINI_KEY"
      }
    }
  }
}
```

**Puntaje de Calidad**: **7.6/10** ⭐⭐⭐⭐

**Costo**: Freemium (uso de API pago), ~$0.10/sesión

**Limitaciones**:

| Limitación | Solución Alternativa |
|------------|---------------------|
| Latencia (~500ms nube) | Agrupa operaciones, cachea resultados |
| Costos de API | Usa solo para extracciones de alto valor |
| Limitaciones de Stagehand | Recurre a herramientas manuales playwright_* |

**Recursos**:
- **GitHub**: https://github.com/browserbase/mcp-server-browserbase
- **Documentación Oficial**: https://www.browserbase.com

---

#### Chrome DevTools MCP

**Servidor oficial de Anthropic** para integración con Chrome DevTools Protocol. Proporciona capacidades de depuración e inspección mediante las APIs nativas de DevTools de Chrome.

**Caso de Uso**: Depurar aplicaciones web, inspeccionar estado en tiempo de ejecución, monitorear solicitudes de red y analizar rendimiento. Complementa Playwright MCP (testing) con capacidades de depuración enfocadas al desarrollo.

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| Acceso a Consola | Leer logs de consola del navegador, errores, advertencias |
| Monitor de Red | Inspeccionar solicitudes HTTP, respuestas, headers |
| Inspección del DOM | Consultar estructura del DOM, propiedades de elementos |
| Ejecución de JavaScript | Ejecutar JS arbitrario en el contexto de la página |
| Perfilado de Rendimiento | Perfiles de CPU, snapshots de memoria |

**Configuración**:

```bash
npm install @modelcontextprotocol/server-chrome-devtools
```

**Configuración**:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-chrome-devtools"]
    }
  }
}
```

**Cuándo Usar**:

| Escenario | Usar Chrome DevTools MCP | Usar Playwright MCP |
|-----------|--------------------------|---------------------|
| Depurar errores en runtime | ✅ Logs de consola, stack traces | ❌ Visibilidad limitada de errores |
| Inspeccionar llamadas de red | ✅ Detalles completos de request/response | ⚠️ Solo navegación básica |
| Probar interacciones de usuario | ❌ No diseñado para testing | ✅ Click, escribir, navegar |
| Perfilar rendimiento | ✅ Perfilado de CPU/memoria | ❌ Sin herramientas de perfilado |
| Automatizar flujos de trabajo | ❌ Enfoque en depuración manual | ✅ Automatización de tests E2E |

**Limitaciones**:
- Requiere navegador Chrome ejecutándose con DevTools Protocol habilitado
- Configuración manual (lanzar Chrome con `--remote-debugging-port`)
- No apto para testing automatizado (usa Playwright para eso)
- Sobrecarga de rendimiento cuando el perfilado está habilitado

**Recursos**:
- **npm**: https://www.npmjs.com/package/@modelcontextprotocol/server-chrome-devtools
- **Chrome DevTools Protocol**: https://chromedevtools.github.io/devtools-protocol/

---

### DevOps e Infraestructura

#### Kubernetes MCP (Red Hat)

**Servidor oficial de Containers Community** (respaldado por Red Hat) para gestión de Kubernetes/OpenShift en lenguaje natural.

**Caso de Uso**: DevOps/SRE usa Claude para consultar/configurar el cluster ("kubectl en lenguaje natural").

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| CRUD de Recursos | Crear, Leer, Actualizar, Eliminar cualquier recurso K8s |
| Operaciones de Pod | Logs, eventos, exec, métricas (top) |
| Gestión de Deployments | Escalar, rollout, estado |
| Gestión de Configuración | Ver/actualizar ConfigMaps, Secrets |
| Soporte de CRD | Custom Resource Definitions |
| Multi-Cluster | Cambiar contextos de kubeconfig |
| Soporte de OpenShift | Recursos nativos de OpenShift |

**Configuración**:

```bash
# Docker
docker run -it --rm \
  --mount type=bind,src=$HOME/.kube/config,dst=/home/mcp/.kube/config \
  ghcr.io/containers/kubernetes-mcp-server

# Nativo (binario Go)
go install github.com/containers/kubernetes-mcp-server@latest
kubernetes-mcp-server
```

**Configuración de Claude Desktop**:

```json
{
  "mcpServers": {
    "kubernetes": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--mount",
        "type=bind,src=/home/user/.kube/config,dst=/home/mcp/.kube/config",
        "ghcr.io/containers/kubernetes-mcp-server"
      ]
    }
  }
}
```

**Ejemplo de Uso**:

```
Usuario: "Muéstrame todos los pods en el namespace de producción con uso de memoria >500Mi"
Claude: [Usa list_resources para pods + métricas]
Resultado: Lista de pods con estadísticas de memoria

Usuario: "Escala el deployment del backend a 5 réplicas"
Claude: [Usa patch_resource]
Resultado: Deployment escalado
```

**Puntaje de Calidad**: **8.4/10** ⭐⭐⭐⭐

**Seguridad**: Cumplimiento de RBAC, autenticación por kubeconfig, sin escalación de privilegios

**Limitaciones**:

| Limitación | Solución Alternativa |
|------------|---------------------|
| Requiere acceso a kubeconfig | Usa ServiceAccount + RBAC para seguridad |
| Acceso limitado a shell de nodo | Usa `kubectl exec` para depuración |
| Retraso en descubrimiento de CRD | Pre-documenta CRDs para el contexto de la IA |

**Recursos**:
- **GitHub**: https://github.com/containers/kubernetes-mcp-server
- **Red Hat Docs**: https://developers.redhat.com/articles/2025/09/25/kubernetes-mcp-server-ai-powered-cluster-management

---

#### Vercel MCP

**Servidor comunitario** para la plataforma Vercel (deployments, proyectos, variables de entorno, equipos).

**Caso de Uso**: El asistente de IA genera código Next.js, crea un proyecto en Vercel, configura variables de entorno, dispara el deployment — ciclo CI/CD completo sin salir del IDE.

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| Deployments | Listar, obtener detalles, crear, monitorear estado |
| Proyectos | Listar, crear, actualizar configuración |
| Variables de Entorno | Obtener, establecer, gestionar secrets |
| Equipos | Listar, crear, gestionar |
| Dominios | Listar, configurar, gestión de DNS |
| Functions | Monitorear Vercel Functions, logs |

**Configuración**:

```bash
git clone https://github.com/nganiet/mcp-vercel
cd vercel-mcp
npm install
```

**Configuración**:

```json
{
  "mcpServers": {
    "vercel": {
      "command": "npm",
      "args": ["start"],
      "env": {
        "VERCEL_API_TOKEN": "YOUR_VERCEL_TOKEN"
      }
    }
  }
}
```

**Puntaje de Calidad**: **7.6/10** ⭐⭐⭐⭐

**Nota**: Vercel también tiene un servidor MCP oficial. Esta versión comunitaria ofrece cobertura comprensiva de la API.

**Recursos**:
- **GitHub**: https://github.com/nganiet/mcp-vercel
- **Vercel Docs**: https://vercel.com/docs/mcp/deploy-mcp-servers-to-vercel
- **Vercel MCP Oficial**: https://vercel.com/docs/mcp/vercel-mcp

---

### Seguridad y Análisis de Código

#### Semgrep MCP

**Servidor oficial de Semgrep** para escaneo de vulnerabilidades (SAST, secrets, cadena de suministro). Incluye motor de reglas personalizadas.

**Caso de Uso**: Claude Code genera código, Semgrep escanea automáticamente en busca de problemas de seguridad, propone correcciones ("seguro por defecto").

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| Quick Scan | Verificación rápida de seguridad en fragmento de código |
| Full Scan | SAST comprensivo usando el ruleset p/ci |
| Reglas Personalizadas | Escaneo con reglas de Semgrep proporcionadas por el usuario |
| Generación de AST | Abstract Syntax Tree para análisis |
| Soporte de Rulesets | Rulesets pre-construidos (OWASP, CWE, etc.) |
| Cobertura de Lenguajes | Python, JS/TS, Java, Go, C#, Rust, PHP, etc. |

**Configuración**:

```bash
# Mediante uvx (recomendado)
uvx semgrep-mcp

# O pip
pip install semgrep-mcp
```

**Configuración de Claude Code**:

```bash
claude mcp add semgrep -- uvx semgrep-mcp
```

**Configuración de Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "semgrep": {
      "command": "uvx",
      "args": ["semgrep-mcp"],
      "env": {
        "SEMGREP_APP_TOKEN": "your_token"
      }
    }
  }
}
```

**Ejemplo de Uso**:

```
Usuario: "Escanea este código Python en busca de vulnerabilidades de SQL injection"

Código:
  def search(query):
      return db.execute(f"SELECT * FROM users WHERE name = '{query}'")

Claude: [Usa la herramienta security_check]

Resultado: [VULNERABLE] SQL injection detectado en la línea 2.
  Corrección: Usa consultas parametrizadas:
  return db.execute("SELECT * FROM users WHERE name = ?", [query])
```

**Puntaje de Calidad**: **9.0/10** ⭐⭐⭐⭐⭐

| Dimensión | Puntaje | Notas |
|-----------|---------|-------|
| Mantenimiento | 10/10 | Oficial, releases frecuentes |
| Documentación | 9/10 | Documentación comprensiva, ejemplos |
| Tests | 10/10 | Cobertura extensa de tests |
| Rendimiento | 7/10 | Bueno, dependiente de la complejidad (~500ms por escaneo) |
| Adopción | 9/10 | Estándar empresarial (5000+ empresas) |

**Alternativas**:

| Servidor | Ventaja | Desventaja |
|----------|---------|------------|
| **Semgrep** | SAST comprensivo, reglas personalizadas | Más lento en codebases grandes |
| GitGuardian | Enfocado en secrets, rápido | Cobertura SAST limitada |
| SonarQube | Empresarial, reportes detallados | Más pesado, más configuración |

**Recursos**:
- **GitHub**: https://github.com/semgrep/mcp
- **Documentación Oficial**: https://semgrep.dev/docs/mcp
- **Registro de Reglas**: https://semgrep.dev/r
- **Precios**: https://semgrep.dev/pricing (tier gratuito para MCP)

---

### Búsqueda y Análisis de Código

#### Grepai MCP

**Servidor comunitario** para búsqueda semántica de código y análisis de grafos de llamadas mediante embeddings locales de Ollama. Busca código por intención ("flujo de pagos", "lógica de autenticación") en vez de patrones exactos, y traza relaciones de llamadas a funciones.

**Repositorio**: [yoanbernabeu/grepai](https://github.com/yoanbernabeu/grepai)
**Licencia**: MIT
**Estado**: Desarrollo activo
**Privacidad**: Completamente local (Ollama + nomic-embed-text), ningún dato sale de tu máquina

**Caso de Uso**: El desarrollador necesita entender un codebase desconocido → grepai encuentra código relevante por descripción en lenguaje natural y mapea dependencias de funciones, sin leer archivos completos.

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| `grepai_search` | Búsqueda semántica por consulta en lenguaje natural (ej. "error handling middleware") |
| `grepai_trace_callers` | Encontrar todas las funciones que llaman a un símbolo dado |
| `grepai_trace_callees` | Encontrar todas las funciones llamadas por un símbolo dado |
| `grepai_trace_graph` | Grafo de llamadas completo (callers + callees) con profundidad configurable |
| `grepai_index_status` | Verificación de salud: archivos indexados, chunks, configuración |

**Eficiencia de Tokens**:

| Flujo de Trabajo | Tokens | Veredicto |
|------------------|--------|-----------|
| Grep + Leer archivos (fuerza bruta) | ~15K | Ruidoso, mucho contexto irrelevante |
| grepai search + trace | ~4K | Específico, solo resultados relevantes |
| grepai solo (sin seguimiento) | ~2-3K | Descubrimiento rápido |

**Configuración**:

```bash
# Instalar grepai
curl -sSL https://raw.githubusercontent.com/yoanbernabeu/grepai/main/install.sh | sh

# Instalar Ollama + modelo de embeddings
brew install ollama
ollama pull nomic-embed-text

# Inicializar en tu proyecto
cd /path/to/project
grepai init  # Elige: ollama, nomic-embed-text, gob

# Indexar tu codebase
grepai index

# Opcional: observar cambios de archivos (re-indexación automática)
grepai watch
```

**Configuración de Claude Code**:

```bash
claude mcp add grepai -- grepai mcp
```

**`.mcp.json` (alcance de proyecto)**:

```json
{
  "mcpServers": {
    "grepai": {
      "command": "grepai",
      "args": ["mcp"]
    }
  }
}
```

**Ejemplo de Uso**:

```
Usuario: "Encuentra el flujo de autenticación en este codebase"

Claude: [Usa grepai_search query="authentication flow" limit=5]

Resultado: 3 archivos relevantes con números de línea y puntajes de similitud
  - src/auth/middleware.ts:12-45 (0.89)
  - src/routes/login.ts:8-32 (0.85)
  - src/utils/jwt.ts:1-28 (0.78)

Usuario: "¿Qué llama a la función validateToken?"

Claude: [Usa grepai_trace_callers symbol="validateToken"]

Resultado: Grafo de llamadas mostrando 4 callers en 3 archivos
  - authMiddleware → validateToken
  - refreshHandler → validateToken
  - wsAuthGuard → validateToken
  - testHelper → validateToken
```

**Puntaje de Calidad**: **7.8/10** ⭐⭐⭐⭐

| Dimensión | Puntaje | Notas |
|-----------|---------|-------|
| Mantenimiento | 8/10 | Desarrollo activo, mantenedor receptivo |
| Documentación | 7/10 | Buen README, documentación de integración MCP |
| Tests | 7/10 | CI presente, cobertura en crecimiento |
| Rendimiento | 8/10 | Embeddings locales rápidos (~2s búsqueda), sin latencia de red |
| Adopción | 9/10 | Comunidad en crecimiento, uso en producción en configuraciones de Claude Code |

**Limitaciones y Soluciones Alternativas**:

| Limitación | Solución Alternativa |
|------------|---------------------|
| Requiere Ollama ejecutándose localmente | `brew services start ollama` (inicio automático) |
| El índice puede quedar desactualizado | Usa `grepai watch` para re-indexación automática |
| No ideal para coincidencia exacta de patrones | Usa la herramienta Grep nativa para patrones regex |
| Descarga del modelo de embeddings (~270MB) | Una sola vez `ollama pull nomic-embed-text` |

**Alternativas**:

| Servidor | Ventaja | Desventaja |
|----------|---------|------------|
| **Grepai** | Local, privado, semántico + grafos de llamadas | Requiere configuración de Ollama |
| Grep Nativo | Instantáneo, patrones exactos | Sin comprensión semántica |
| GitHub Code Search | Basado en la nube, cross-repo | Requiere GitHub, sin grafos de llamadas |

**Referencia cruzada**: Consulta [ultimate-guide.md — MCP Servers: Grepai](./ultimate-guide.md) para patrones de uso detallados, estrategias de prompts e integración con otros servidores MCP.

**Recursos**:
- **GitHub**: https://github.com/yoanbernabeu/grepai
- **Ollama**: https://ollama.com
- **Modelo de Embeddings**: nomic-embed-text (nomic-ai)

---

### Documentación y Conocimiento

#### Context7 MCP

**Servidor oficial de Upstash** para documentación de bibliotecas en tiempo real (LangChain, Anthropic SDK, etc.). Elimina la alucinación de APIs.

**Caso de Uso**: Claude Code necesita usar una API de biblioteca → Context7 proporciona documentación actualizada + ejemplos.

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| Búsqueda de Bibliotecas | Encuentra documentación para 500+ bibliotecas |
| Ejemplos de Código | Ejemplos específicos por lenguaje (Python, TS, etc.) |
| Referencia de API | Firmas de funciones detalladas, parámetros |
| Filtrado por Versión | Documentación para versiones específicas de bibliotecas |
| Ranking Inteligente | Clasificado por IA según relevancia + uso del proyecto |

**Configuración**:

```bash
# Local
npx -y @upstash/context7-mcp --api-key YOUR_API_KEY
```

**Configuración de Claude Code (local)**:

```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY
```

**Configuración de Claude Code (remoto/HTTP)**:

```bash
claude mcp add --transport http --header "CONTEXT7_API_KEY: YOUR_API_KEY" \
  context7 https://mcp.context7.com/mcp
```

**Ejemplo de Uso**:

```
Usuario: "Muéstrame cómo usar la API de streaming de Claude con el Python SDK"

Claude: [Usa context7 search]

Resultado: Documentación oficial del Python SDK + código de ejemplo para streaming
```

**Puntaje de Calidad**: **8.2/10** ⭐⭐⭐⭐

**Limitaciones**:

| Limitación | Solución Alternativa |
|------------|---------------------|
| Cobertura limitada de bibliotecas | Recurre a búsqueda web para bibliotecas poco comunes |
| Retraso de versión (1-2 días) | Usa el repo oficial para lo más reciente |
| Riesgo de alucinación (bajo pero existe) | Verifica cruzando con la documentación oficial |

**Alternativas**:

| Servidor | Ventaja | Desventaja |
|----------|---------|------------|
| **Context7** | Tiempo real, específico por versión | Requiere API key |
| Búsqueda Web | Comprensiva, gratuita | Lenta, riesgo de alucinación |
| RAG Estático | Rápido, local | Desactualizado, sin versiones |

**Recursos**:
- **GitHub**: https://github.com/upstash/context7
- **Sitio Oficial**: https://context7.com
- **Registro LobeHub**: https://lobehub.com/mcp/upstash-context7

---

### Gestión de Proyectos

#### Linear MCP

**Servidor comunitario** para Linear (SaaS de gestión de proyectos). API GraphQL con gestión de issues, proyectos, equipos, comentarios.

**Caso de Uso**: Claude Code crea tickets automáticamente, actualiza estado, vincula issues en Linear (cierra el ciclo entre desarrollo y gestión de proyectos).

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| Gestión de Issues | Listar, obtener, crear, actualizar, eliminar, buscar |
| Proyectos | Listar, crear, actualizar, asignar |
| Equipos y Usuarios | Gestión de equipos, asignación de miembros |
| Comentarios | Agregar, listar, con seguimiento de posición |
| Ciclos | Gestión de sprints/ciclos |
| Webhooks | Suscribirse a eventos de Linear (opcional) |

**Configuración**:

```bash
# NPM o uvx
npm install mcp-linear
# o
uvx mcp-linear
```

**Configuración de Claude Code**:

```bash
claude mcp add linear -- npx -y mcp-linear --api-key YOUR_LINEAR_API_KEY
```

**Ejemplo de Uso**:

```
Usuario: "Crea un ticket de bug en Linear para el problema de layout CSS que acabo de encontrar"

Claude: [Usa linear.issues.create con team key, título, descripción]

Resultado: Ticket creado, ID del issue retornado

Usuario: "Actualiza el ticket SOFT-123 a estado 'In Progress'"

Claude: [Usa linear.issues.update]

Resultado: Estado cambiado
```

**Puntaje de Calidad**: **7.6/10** ⭐⭐⭐⭐

**Nota**: Mantenido por la comunidad (no por Linear Inc.), pero activo y bien documentado.

**Limitaciones**:

| Limitación | Solución Alternativa |
|------------|---------------------|
| Problemas de timeout (corregidos después de 1h) | Implementa heartbeat, verificaciones de firewall |
| Límite de campo de 65KB | Auto-chunking para comentarios |
| Complejidad de GraphQL | Divide consultas complejas automáticamente |

**Alternativas**:

| Servidor | Ventaja | Desventaja |
|----------|---------|------------|
| **Linear MCP** | GraphQL moderno, amigable para startups | Mantenido por la comunidad |
| Jira MCP | Empresarial, flujos de trabajo complejos | Más pesado, API más antigua |
| GitHub Issues | Integrado, gratuito | Gestión de proyectos limitada |

**Recursos**:
- **GitHub**: https://github.com/tacticlaunch/mcp-linear
- **Linear API**: https://developers.linear.app
- **Docs**: https://jan.ai/docs/desktop/mcp-examples/productivity/linear

---

### Orquestación

#### MCP-Compose

**Herramienta comunitaria** para gestionar múltiples servidores MCP al estilo Docker Compose. Configuración declarativa en YAML, soporte multi-transporte (STDIO/HTTP/SSE).

**Caso de Uso**: El desarrollador necesita 5+ servidores MCP; una configuración tipo Docker Compose simplifica la gestión del ciclo de vida.

**Características Clave**:

| Capacidad | Detalles |
|-----------|----------|
| Configuración YAML | Definiciones de servidor al estilo Docker Compose |
| Multi-Transporte | Soporte STDIO, HTTP, SSE, TCP |
| Runtimes de Contenedores | Docker, Podman, procesos nativos |
| Gestión de Red | Creación automática de redes Docker |
| Monitoreo de Salud | Connection pooling, gestión de sesiones |
| Proxy HTTP | Endpoint HTTP unificado único |
| Hot Reload | Actualiza configuración sin reiniciar |

**Configuración**:

```bash
git clone https://github.com/phildougherty/mcp-compose
cd mcp-compose
cargo build --release
```

**Configuración** (`mcp-compose.yaml`):

```yaml
version: "1.0"
mcpServers:
  filesystem:
    command: npx
    args:
      - "@modelcontextprotocol/server-filesystem"
      - "/tmp"
    transport: stdio

  memory:
    command: npx
    args:
      - "@modelcontextprotocol/server-memory"
    transport: stdio
    env:
      DEBUG: "true"

  postgres:
    image: postgres:15
    transport: tcp
    port: 5432
    env:
      POSTGRES_PASSWORD: secret

proxy:
  port: 3000
  listen: "127.0.0.1"
```

**Generar Configuración de Claude Desktop**:

```bash
./mcp-compose create-config --type claude --output ~/.claude.json
```

**Iniciar Servidores**:

```bash
./mcp-compose up
# Proxy HTTP unificado único en http://localhost:3000
```

**Puntaje de Calidad**: **7.4/10** ⭐⭐⭐⭐

**Limitaciones**:

| Limitación | Solución Alternativa |
|------------|---------------------|
| Requiere compilación con Cargo | Usa binario pre-compilado (si está disponible) |
| Curva de aprendizaje de YAML | Proporciona plantillas para configuraciones comunes |
| Complejidad de depuración | Usa mcp-compose logs para solución de problemas |

**Recursos**:
- **GitHub**: https://github.com/phildougherty/mcp-compose
- **Docker Compose Docs**: https://docs.docker.com/compose/
- **Especificación del Protocolo MCP**: https://modelcontextprotocol.io

---

## Despliegue en Producción

### Checklist de Seguridad

- [ ] **API keys** almacenadas en `.env`, no en archivos de configuración
- [ ] **RBAC/permisos** revisados (especialmente Kubernetes, Semgrep)
- [ ] **Límites de tasa** entendidos (complejidad GraphQL de Linear, API de Vercel)
- [ ] **Mecanismos de fallback** para caída de API implementados
- [ ] **Monitoreo + logging** habilitado para todos los servidores MCP

### Stack de Inicio Rápido

**MVP (Esenciales)**:

1. **Playwright MCP** — Testing E2E, verificación web
2. **Semgrep MCP** — Programación con seguridad primero

**Adiciones Importantes**:

3. **Context7 MCP** — Precisión en referencias de API
4. **Linear MCP** (opcional) — Integración de seguimiento de issues

**Stack DevOps/SRE**:

5. **Kubernetes MCP** — Gestión de clusters
6. **Vercel MCP** — Automatización de deployment de Next.js

**Configuraciones Complejas**:

7. **MCP-Compose** — Orquestación multi-servidor
8. **Browserbase MCP** — Automatización web pesada (premium)

### Ejemplos de Instalación

```bash
# Playwright (testing de navegador)
npm install @microsoft/playwright-mcp

# Semgrep (seguridad)
uvx semgrep-mcp

# Context7 (documentación)
npx -y @upstash/context7-mcp --api-key YOUR_API_KEY

# Linear (gestión de proyectos)
npm install mcp-linear
```

### Métricas de Rendimiento

| Métrica | Mediana | Rango | Notas |
|---------|---------|-------|-------|
| **Tiempo de Respuesta** | ~200ms | 100-500ms | Dependiente de la nube (Browserbase ~500ms) |
| **Overhead de Tokens** | ~200-500 tokens | Mínimo para salida estructurada | Árboles de accesibilidad vs capturas de pantalla |
| **Tiempo de Configuración** | ~5 minutos | 2-10 minutos | Compilación con Cargo (MCP-Compose) = 10 min |

---

## Metodología de Revisión Mensual

Esta sección documenta el proceso para mantener esta guía con actualizaciones mensuales del ecosistema.

### Fuentes a Monitorear

**Fuentes Oficiales**:
- [Anthropic MCP GitHub](https://github.com/modelcontextprotocol/servers)
- [Anthropic Blog](https://www.anthropic.com/news)
- [Especificación del Protocolo MCP](https://modelcontextprotocol.io)

**Fuentes Comunitarias**:
- [GitHub topic: mcp-servers](https://github.com/topics/mcp-servers) (7260+ servidores)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) (75.5k stars)
- [MCP Registry](https://github.blog/ai-and-ml/generative-ai/how-to-find-install-and-manage-mcp-servers-with-the-github-mcp-registry/)

**Discusiones**:
- [Reddit r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/)
- [Reddit r/mcp](https://www.reddit.com/r/mcp/)
- [X/Twitter #MCPServer](https://twitter.com/search?q=%23MCPServer)

**Artículos Técnicos**:
- [Blog Skyvia](https://blog.skyvia.com/best-mcp-servers/)
- [Builder.io Blog](https://www.builder.io/blog/best-mcp-servers-2026)
- [Cyberpress](https://cyberpress.org/best-mcp-servers/)

### Checklist de Revisión Mensual

- [ ] **Servidores oficiales**: Verificar GitHub de Anthropic para nuevas releases
- [ ] **Servidores comunitarios**: Revisar topics de GitHub para servidores en tendencia (≥50 stars, <3 meses de release)
- [ ] **Cambios del ecosistema**: Monitorear blog de Anthropic para actualizaciones del protocolo
- [ ] **Salud de servidores**: Re-evaluar servidores existentes (releases, issues, mantenimiento)
- [ ] **Seguridad**: Verificar vulnerabilidades divulgadas (GitHub Security Advisories)
- [ ] **Deprecaciones**: Identificar servidores archivados o sin mantenimiento
- [ ] **Actualizar guía**: Agregar nuevos servidores validados, eliminar los deprecados

### Plantilla de Evaluación

Para cada servidor candidato:

1. **Validación Básica**:
   - ¿GitHub stars ≥50?
   - ¿Última release <3 meses?
   - ¿Documentación completa (README + ejemplos + configuración)?
   - ¿Tests/CI presentes?

2. **Puntuación de Calidad** (ver [Marco de Evaluación](#marco-de-evaluación)):
   - Mantenimiento: `/10`
   - Documentación: `/10`
   - Tests: `/10`
   - Rendimiento: `/10`
   - Adopción: `/10`
   - **Total**: `/50` → Normalizado a `/10`

3. **Análisis de Caso de Uso**:
   - ¿Qué vacío llena?
   - ¿Ya está cubierto por servidores oficiales?
   - ¿Cuáles son las alternativas?

4. **Decisión**:
   - **Integrar** (puntaje ≥8): Agregar sección completa a la guía
   - **Monitorear** (puntaje 6-7): Agregar a la [Lista de Seguimiento](../../docs/resource-evaluations/watch-list.md), re-evaluar el próximo mes
   - **Rechazar** (puntaje <6): Documentar razón en [Servidores Excluidos](#servidores-excluidos)

### Flujo de Trabajo de Integración

Al agregar un nuevo servidor:

1. Crear sección en la categoría apropiada (Automatización de Navegador, DevOps, etc.)
2. Incluir:
   - Descripción del caso de uso
   - Tabla de características clave
   - Instrucciones de configuración
   - Ejemplos de configuración
   - Puntaje de calidad
   - Limitaciones y soluciones alternativas
   - Comparación de alternativas
   - Recursos (GitHub, documentación, tutoriales)
3. Actualizar [Stack de Inicio Rápido](#stack-de-inicio-rápido) si es relevante para el MVP
4. Actualizar el checklist de [Despliegue en Producción](#despliegue-en-producción) si es crítico para la seguridad

---

## Servidores Excluidos

Servidores evaluados pero no incluidos en la lista validada:

| Servidor | Razón | Fuente | Fecha de Evaluación |
|----------|-------|--------|---------------------|
| **X/Twitter MCP** | Inestabilidad de API, problemas frecuentes de autenticación, mantenimiento inconsistente | [Cursor Forum](https://forum.cursor.com/t/linear-mcp-commonly-errors-out-and-requires-turning-off-then-on/148816) | Ene 2026 |
| **Vector Search MCP** | <50 stars, documentación incompleta | [LobeHub](https://lobehub.com/mcp/hugoduncan-mcp-vector-search) | Ene 2026 |
| **GitHub MCP** | Archivado, migrado al SDK oficial en Go | [GitHub Changelog](https://github.blog/changelog/2025-12-10-the-github-mcp-server-adds-support-for-tool-specific-configuration-and-more/) | Ene 2026 |
| **Jira MCP (sooperset)** | Sin release reciente (último: Junio 2025), menos estable que Linear | [GitHub Releases](https://github.com/sooperset/mcp-atlassian/releases) | Ene 2026 |

---

## Estadísticas e Insights

### Distribución por Categoría

| Categoría | Servidores | Casos de Uso |
|-----------|------------|--------------|
| **Automatización de Navegador** | 3 (Playwright, Browserbase, Chrome DevTools) | Testing, depuración, extracción de datos |
| **DevOps/Infraestructura** | 2 (Vercel, Kubernetes) | Deployment, gestión de clusters |
| **Seguridad/Análisis de Código** | 1 (Semgrep) | Escaneo de vulnerabilidades, programación segura |
| **Búsqueda/Análisis de Código** | 1 (Grepai) | Búsqueda semántica, análisis de grafos de llamadas |
| **Documentación/Conocimiento** | 1 (Context7) | Referencia de API, ejemplos de código |
| **Gestión de Proyectos** | 1 (Linear) | Seguimiento de issues, planificación de sprints |
| **Orquestación** | 1 (MCP-Compose) | Gestión multi-servidor |

### Tipos de Mantenedores

- **Servidores Oficiales** (6): Playwright (Microsoft), Browserbase, Semgrep, Context7, Kubernetes (Red Hat), Chrome DevTools (Anthropic)
- **Servidores Comunitarios** (4): Linear, Vercel, MCP-Compose, Grepai (bien diseñados, mantenidos activamente)

---

**Última actualización**: Febrero 2026
**Próxima revisión**: Marzo 2026
**Mantenedor**: Equipo de Claude Code Ultimate Guide

---

*Volver a la [guía principal](./ultimate-guide.md) | [README](./README.md)*
