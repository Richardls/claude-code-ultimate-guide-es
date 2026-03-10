---
title: "Aislamiento Sandbox para Agentes de Codificación"
description: "Ejecutar Claude Code de forma segura en entornos aislados con Docker, sandbox nativo y soluciones en la nube"
tags: [security, sandbox, devops, guide]
---

# Aislamiento Sandbox para Agentes de Codificación

> **Confianza**: Nivel 2 — Documentación oficial de Docker + documentación verificada de proveedores
> **Tiempo de lectura**: ~10 minutos
> **Alcance**: Ejecutar Claude Code de forma segura en entornos aislados

---

## TL;DR

| Solución | Aislamiento | Local/Nube | Mejor para |
|----------|-------------|------------|------------|
| **Docker Sandboxes** | microVM (hypervisor) | Local | Máxima seguridad, Docker-in-Docker necesario |
| **Sandbox nativo CC** | Proceso (Seatbelt/bubblewrap) | Local | Desarrollo diario ligero, código confiable |
| **Fly.io Sprites** | Firecracker microVM | Nube | Flujos de agentes impulsados por API |
| **E2B** | Firecracker microVM | Nube | Apps de IA multi-framework |
| **Vercel Sandboxes** | Firecracker microVM | Nube | Ecosistema Next.js / Vercel |
| **Cloudflare Sandbox SDK** | Contenedor | Nube | Serverless basado en Workers |

Inicio rápido:

```bash
docker sandbox run claude ~/my-project
```

---

## 1. El problema: autonomía segura

El sistema de permisos de Claude Code te protege de acciones no deseadas. Pero crea una tensión:

- **`--dangerously-skip-permissions`** elimina todas las barreras — Claude puede ejecutar `rm -rf`, `git push --force` o `DROP TABLE` sin preguntar. En un host sin protección, esto es peligroso.
- **Fatiga de permisos** — aprobar cada edición de archivo y comando shell ralentiza los flujos autónomos. Para refactorizaciones grandes o pipelines de CI, la aprobación interactiva es impráctica.
- **La brecha**: ¿Cómo ejecutas Claude Code de forma autónoma Y segura?

**Respuesta**: Aísla el entorno de ejecución. Deja que el agente se ejecute libremente dentro de un sandbox donde el radio de explosión está contenido. El sandbox es el límite de seguridad, no el sistema de permisos.

---

## 2. Enfoques de aislamiento

```mermaid
flowchart TD
    A[Need autonomous Claude Code] --> B{Where?}
    B -->|Local development| C{Docker Desktop available?}
    B -->|CI/CD pipeline| D[Cloud sandbox]
    B -->|Serverless / API| E[Cloudflare Sandbox SDK]
    B -->|Minimal setup| F[Native CC sandbox mode]

    C -->|Yes| G[Docker Sandboxes<br/>microVM isolation]
    C -->|No| F

    D --> H{Preference?}
    H -->|Persistent VMs| I[Fly.io Sprites]
    H -->|Open-source| J[E2B]
    H -->|Vercel ecosystem| K[Vercel Sandboxes]
```

---

## 3. Docker Sandboxes

> **Fuente**: [docs.docker.com/ai/sandboxes/](https://docs.docker.com/ai/sandboxes/)
> **Requiere**: Docker Desktop 4.58+ (macOS o Windows)

Docker Sandboxes ejecuta agentes de codificación con IA en aislamiento basado en microVM en tu máquina local. Cada sandbox tiene su propio Docker daemon privado y sistema de archivos. Los sandboxes NO aparecen en `docker ps` — son VMs, no contenedores.

### Inicio rápido

```bash
# Create and run a sandbox with your project
docker sandbox run claude ~/my-project

# Run with autonomous mode (safe inside sandbox)
docker sandbox run claude ~/my-project -- --dangerously-skip-permissions

# Pass a prompt directly
docker sandbox run claude ~/my-project -- "Refactor auth module to use JWT"

# Continue a previous session
docker sandbox run my-sandbox -- --continue
```

### Arquitectura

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

Propiedades clave:
- **Sincronización de workspace**: El directorio del host se monta en la misma ruta absoluta dentro del sandbox
- **Aislamiento completo**: El agente no puede acceder al Docker daemon del host, contenedores del host o archivos fuera del workspace
- **Docker privado**: Cada sandbox tiene su propio Docker daemon para construir/ejecutar contenedores
- **Claude se ejecuta con `--dangerously-skip-permissions`**: Intencional — el sandbox es el límite de seguridad

### Políticas de red

Controla a qué puede acceder el sandbox en la red.

```bash
# View network activity
docker sandbox network log my-sandbox

# Set up denylist mode (block all, allow specific)
docker sandbox network proxy my-sandbox \
  --policy deny \
  --allow-host api.anthropic.com \
  --allow-host "*.npmjs.org" \
  --allow-host "*.pypi.org" \
  --allow-host github.com

# Set up allowlist mode (allow all, block specific)
docker sandbox network proxy my-sandbox \
  --policy allow \
  --block-host "*.malicious-domain.com" \
  --block-cidr "192.168.0.0/16"
```

| Modo | Comportamiento por defecto | Caso de uso |
|------|---------------------------|-------------|
| **Allowlist** (por defecto) | Permite la mayoría del tráfico, bloquea destinos específicos | Desarrollo general |
| **Denylist** | Bloquea todo el tráfico, permite solo destinos especificados | Entornos de alta seguridad |

**Rangos bloqueados por defecto**: CIDRs privados (`10.0.0.0/8`, `127.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`) y equivalentes IPv6.

**Coincidencia de patrones**: Exacta (`example.com`), por puerto específico (`example.com:443`), wildcards (`*.example.com` coincide solo con subdominios). El patrón más específico gana.

**Advertencia de seguridad**: El filtrado de dominios no inspecciona el contenido del tráfico. Las allowances amplias (ej., `github.com`) permiten acceso a contenido generado por usuarios. La inspección HTTPS no se realiza en modo bypass.

**Almacenamiento de configuración**: Por sandbox en `~/.docker/sandboxes/vm/[name]/proxy-config.json`. Las políticas persisten entre reinicios.

### Plantillas personalizadas

Para equipos que necesitan entornos reproducibles con herramientas específicas:

```dockerfile
FROM docker/sandbox-templates:claude-code

USER root

# Install project-specific dependencies
RUN apt-get update && apt-get install -y \
    postgresql-client \
    redis-tools

# Install global npm packages
RUN npm install -g pnpm turbo

USER agent
```

Construir y usar:

```bash
# Build the template
docker build -t my-team-sandbox:v1 .

# Create sandbox with custom template
docker sandbox create my-sandbox \
  --template my-team-sandbox:v1 \
  --load-local-template ~/my-project
```

Usa plantillas personalizadas cuando: entornos de equipo, versiones específicas de herramientas, configuraciones repetidas, configuraciones complejas. Para trabajo simple puntual, usa los valores por defecto y deja que el agente instale lo que necesita.

### Referencia de comandos

| Comando | Descripción |
|---------|-------------|
| `docker sandbox run <agent> <path>` | Crear e iniciar un sandbox |
| `docker sandbox create <name>` | Crear sin iniciar |
| `docker sandbox ls` | Listar todos los sandboxes |
| `docker sandbox run <name> -- "prompt"` | Pasar un prompt |
| `docker sandbox run <name> -- --continue` | Continuar sesión anterior |
| `docker sandbox run <name> -- --dsp` | Abreviación de --dangerously-skip-permissions |
| `docker sandbox network proxy <name>` | Configurar políticas de red |
| `docker sandbox network log <name>` | Ver actividad de red |

### Autenticación

**Opción 1: API key (recomendada para headless)**

Establece `ANTHROPIC_API_KEY` en `~/.bashrc` o `~/.zshrc`. El daemon del sandbox lee de estos archivos, no de la sesión shell actual. Reinicia el daemon después de los cambios. Persiste entre recreaciones del sandbox.

**Opción 2: Login interactivo (por sesión)**

Se activa automáticamente si no se encuentran credenciales. Usa `/login` dentro de Claude Code para activarlo manualmente. La autenticación NO persiste cuando el sandbox se destruye.

### Agentes soportados

| Agente | Proveedor | Estado |
|--------|-----------|--------|
| Claude Code | Anthropic | Soporte completo |
| Codex CLI | OpenAI | Soportado |
| Gemini CLI | Google | Soportado |
| cagent | Docker | Soportado |
| Kiro | AWS | Soportado |

### Limitaciones

- **Solo macOS y Windows** para modo microVM. Linux usa sandboxes legacy basados en contenedores (Docker Desktop 4.57+).
- **Docker Desktop requerido** — no disponible con Docker Engine standalone. Alternativas de la comunidad como [dclaude](https://github.com/jedi4ever/dclaude) (Patrick Debois) envuelven Claude Code en contenedores Docker estándar para entornos solo con Docker Engine, pero usan aislamiento de contenedor (no microVM) y montan el socket Docker del host — límite de seguridad más débil.
- **MCP Gateway aún no soportado** dentro de sandboxes.
- **Sin passthrough de GPU** — no apto para cargas de trabajo de entrenamiento ML.
- **La sincronización de workspace es unidireccional**: los cambios dentro del sandbox se propagan al host, pero ediciones concurrentes en el host pueden causar conflictos.

---

## 4. Sandbox nativo de Claude Code

> **Fuente**: [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)
> **Requiere**: macOS (integrado) o Linux/WSL2 (bubblewrap + socat)
> **Feature**: Claude Code v2.1.0+

Claude Code incluye **sandboxing nativo** integrado usando primitivas a nivel de SO para aislamiento a nivel de proceso. No requiere Docker.

### Arquitectura

```
┌──────────────────────────────────────────────────────┐
│                    MÁQUINA HOST                      │
│                                                      │
│  Claude Code (proceso principal)                     │
│       │                                              │
│       ├─ genera comando bash                         │
│       │                                              │
│       ▼                                              │
│  Wrapper de sandbox (Seatbelt/bubblewrap)            │
│       │                                              │
│       ├─ Filesystem: leer todo, escribir solo CWD    │
│       ├─ Red: proxy SOCKS5, filtrado de dominios     │
│       ├─ Proceso: entorno aislado                    │
│       │                                              │
│       ▼                                              │
│  El comando se ejecuta con restricciones             │
│       │                                              │
│       └─ Las violaciones se bloquean a nivel de SO   │
│                                                      │
└──────────────────────────────────────────────────────┘
```

**Diferencias clave con Docker Sandboxes**:

| Aspecto | Sandbox nativo | Docker Sandboxes |
|---------|---------------|------------------|
| **Nivel de aislamiento** | Proceso (Seatbelt/bubblewrap) | microVM (hypervisor) |
| **Kernel** | Compartido con el host | Kernel separado por sandbox |
| **Configuración** | 0 dependencias (macOS), 2 paquetes (Linux) | Docker Desktop 4.58+ |
| **Overhead** | Mínimo (~1-3% CPU) | Moderado (~5-10% CPU, +200MB RAM) |
| **Docker-in-Docker** | No soportado | Docker daemon privado |
| **Caso de uso** | Desarrollo diario, código confiable | Código no confiable, máximo aislamiento |

### Primitivas del SO

**macOS**: Usa Seatbelt (TrustedBSD Mandatory Access Control)
- Integrado, funciona de fábrica
- Filtrado de llamadas al sistema a nivel de kernel

**Linux/WSL2**: Usa bubblewrap (Linux namespaces + seccomp)
- Requiere instalación: `sudo apt-get install bubblewrap socat`
- Crea un namespace aislado por comando

**WSL1**: No soportado (bubblewrap necesita features del kernel no disponibles)

**Windows nativo**: Planeado (aún no disponible)

### Inicio rápido

```bash
# Enable sandboxing (interactive menu)
/sandbox

# Linux/WSL2 only: install prerequisites first
sudo apt-get install bubblewrap socat  # Ubuntu/Debian
sudo dnf install bubblewrap socat      # Fedora
```

**Dos modos**:

1. **Modo auto-allow**: Comandos bash auto-aprobados si están en sandbox (recomendado para desarrollo diario)
2. **Modo de permisos regulares**: Todos los comandos requieren aprobación (para alta seguridad)

### Ejemplo de configuración

```json
{
  "sandbox": {
    "autoAllowMode": true,
    "network": {
      "policy": "deny",
      "allowedDomains": [
        "api.anthropic.com",
        "registry.npmjs.com",
        "github.com"
      ]
    }
  },
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)", "Read(~/.aws/**)",
      "Edit(~/.ssh/**)", "Edit(~/.aws/**)"
    ]
  }
}
```

### Cuándo usar nativo vs Docker

**Usa el sandbox nativo cuando**:
- ✅ Desarrollo diario con equipo confiable
- ✅ Configuración ligera (sin Docker Desktop)
- ✅ Prioridad de overhead mínimo
- ✅ El código es mayormente confiable
- ✅ No necesitas Docker-in-Docker

**Usa Docker Sandboxes cuando**:
- ✅ Ejecutas código no confiable
- ✅ Aislamiento de seguridad máximo (protección contra exploits de kernel)
- ✅ Necesitas Docker daemon privado dentro del sandbox
- ✅ Pruebas de scripts generados por IA
- ✅ CI/CD en producción con cargas de trabajo sensibles

**Árbol de decisión**:

```
¿Desarrollo diario?
├─ Código confiable + equipo → Sandbox nativo (ligero)
└─ Scripts no confiables → Docker Sandboxes (máximo aislamiento)

¿Necesitas Docker adentro?
├─ Sí → Docker Sandboxes (única opción)
└─ No → Cualquiera funciona, prefiere nativo por simplicidad

¿Máxima seguridad?
├─ Sí (protección contra exploits de kernel) → Docker Sandboxes
└─ Estándar (aislamiento de proceso OK) → Sandbox nativo
```

### Limitaciones de seguridad

**⚠️ Limitaciones del sandbox nativo** (ver [guide/sandbox-native.md](./sandbox-native.md) para detalles):

1. **Kernel compartido**: Vulnerable a exploits de kernel (Docker microVM protege contra esto)
2. **Domain fronting**: Bypass basado en CDN posible (Cloudflare, Akamai)
3. **Unix sockets**: Pueden otorgar privilegios inesperados si están mal configurados
4. **Filesystem**: Permisos de escritura demasiado amplios permiten escalada de privilegios

**Para código no confiable**, Docker Sandboxes proporciona un aislamiento más fuerte.

### Runtime open-source

La implementación del sandbox está disponible como un paquete npm open-source:

```bash
# Use sandbox runtime directly
npx @anthropic-ai/sandbox-runtime <command-to-sandbox>

# Example: sandbox an MCP server
npx @anthropic-ai/sandbox-runtime node mcp-server.js
```

**Repositorio**: [github.com/anthropic-experimental/sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime)

### Profundización

Para detalles técnicos completos, ejemplos de configuración, resolución de problemas y análisis de seguridad:

→ **[Guía de Sandboxing Nativo](./sandbox-native.md)**

Cubre: primitivas del SO, arquitectura de proxy de red, modos de sandbox, escape hatch, limitaciones de seguridad, mejores prácticas.

---

## 5. Panorama de sandboxes en la nube

### Fly.io Sprites

> **Fuente**: [sprites.dev](https://sprites.dev)

Entornos de ejecución con aislamiento por hardware construidos sobre Firecracker microVMs, por Fly.io.

- **Aislamiento**: Firecracker microVMs con aislamiento completo por hardware
- **Persistencia**: Sistema de archivos ext4 completamente mutable, partición automática de 100GB
- **Checkpoint/restore**: Checkpoints en vivo en ~300ms (copy-on-write), restauración en menos de 1 segundo
- **Acceso HTTP**: URLs individuales por Sprite, auto-activación en solicitudes (cold-start bajo 1s)
- **Red**: Políticas de egress Capa 3, toggles público/privado
- **Recursos**: Hasta 8 CPUs, 16GB RAM por Sprite
- **API**: CLI (comando `sprite`), REST API, bibliotecas cliente JavaScript y Go
- **Precios**: Pago por uso ($0.07/CPU-hora, $0.04/GB-hora). $30 de créditos de prueba.

### Cloudflare Sandbox SDK

> **Fuente**: [developers.cloudflare.com/sandbox/](https://developers.cloudflare.com/sandbox/)

Ejecución segura de código en contenedores aislados, construido sobre la plataforma Workers de Cloudflare.

- **Aislamiento**: Contenedores (no microVMs) en el runtime serverless de Cloudflare
- **Lenguajes**: Python, JavaScript/TypeScript, comandos shell
- **Persistencia**: Montaje de bucket R2 como rutas de filesystem local
- **API**: SDK TypeScript (`getSandbox()`, `exec()`, `runCode()`, operaciones de archivo, WebSocket)
- **Integración**: Claude genera código, Sandbox lo ejecuta, los resultados regresan como texto/visualizaciones
- **Precios**: Plan Workers Paid requerido. Basado en precios de la plataforma Containers.
- **Tutorial**: [developers.cloudflare.com/sandbox/tutorials/claude-code/](https://developers.cloudflare.com/sandbox/tutorials/claude-code/)

### Vercel Sandboxes

> **Fuente**: [vercel.com/docs/vercel-sandbox/](https://vercel.com/docs/vercel-sandbox/)

MicroVMs Linux efímeras para agentes de IA y generación de código, GA desde 2026-01-30.

- **Aislamiento**: Firecracker microVMs, aisladas de variables de entorno, DBs y recursos cloud
- **Rendimiento**: Inicialización en menos de un segundo, terminación automática al completar la tarea
- **Timeouts**: Por defecto 5 min, Hobby hasta 45 min, Pro/Enterprise hasta 5 horas
- **SDK**: Clases `Sandbox`, `Command`, `Snapshot`. Snapshots de filesystem para ejecuciones repetidas más rápidas.
- **Autenticación**: Tokens OIDC de Vercel (recomendado) o tokens de acceso para CI/CD externo
- **Integración**: Funciona con el Agent SDK de Claude para tareas de agentes autónomos

### E2B

> **Fuente**: [e2b.dev](https://e2b.dev)

Plataforma sandbox open-source para agentes de IA y aplicaciones LLM.

- **Aislamiento**: Firecracker microVMs (misma tecnología que AWS Lambda)
- **Rendimiento**: ~150ms de cold boot, menos de 25ms para reanudar desde standby
- **Imágenes personalizadas**: Hasta 10GB, boot en menos de 2 segundos (Blueprints)
- **Snapshots**: Captura y restaura estado completo de VM
- **Lenguajes**: Python, JavaScript, Ruby, C++, cualquier cosa en Linux. Agnóstico de LLM.
- **Integraciones**: LangChain, LangGraph, LlamaIndex, Vercel/Next.js, Ollama
- **Despliegue**: Cloud-hosted, BYOC (AWS/GCP/Azure), self-hosted on-premises/VPC
- **Precios**: Tier gratuito ($100 créditos, máx 1h), Pro desde $150/mes (máx 24h)

### Modo Sandbox nativo de Claude Code

> **Fuente**: [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)

Sandboxing integrado a nivel de proceso de Claude Code (Capa 4 en la [arquitectura](./architecture.md)).

- **Sin dependencias externas**: Funciona de fábrica
- **Aislamiento de proceso**: Restringe qué comandos puede ejecutar Claude
- **Configurable**: A través de `allowedTools` en la configuración
- **Limitaciones**: No es aislamiento completo de VM — comparte kernel y filesystem del host

Úsalo cuando: Docker no está disponible, el aislamiento ligero es suficiente, o quieres defensa en profundidad junto con un sandbox.

---

## 6. Matriz comparativa

| Criterio | Docker Sandboxes | CC Nativo | Fly.io Sprites | Cloudflare SDK | E2B | Vercel Sandboxes |
|----------|-----------------|-----------|----------------|----------------|-----|-----------------|
| **Nivel de aislamiento** | microVM (hypervisor) | Proceso (Seatbelt/bubblewrap) | Firecracker microVM | Contenedor | Firecracker microVM | Firecracker microVM |
| **Aislamiento de kernel** | ✅ Kernel separado | ❌ Kernel compartido | ✅ Kernel separado | Parcial | ✅ Kernel separado | ✅ Kernel separado |
| **Ejecución local** | Sí | Sí | No (nube) | No (nube) | No (nube) | No (nube) |
| **Configuración** | Docker Desktop 4.58+ | 0 deps (macOS), 2 pkgs (Linux) | API key | Workers Paid | API key | SDK |
| **Docker-in-Docker** | ✅ Daemon privado | ❌ No soportado | Sí | No | Sí | Sí |
| **Control de red** | Listas Allow/Deny | Listas Allow/Deny (SOCKS5) | Políticas egress L3 | No detallado | No detallado | No detallado |
| **Plataforma** | macOS, Windows (WSL2) | macOS, Linux, WSL2 | Cualquiera (API) | Cualquiera (Workers) | Cualquiera (API/SDK) | Cualquiera (SDK) |
| **Overhead** | Moderado (~5-10% CPU) | Mínimo (~1-3% CPU) | Nube | Nube | Nube | Nube |
| **Tier gratuito** | Docker Desktop | Gratis | $30 créditos | Workers Paid | $100 créditos | Sí (limitado) |
| **Mejor para** | Máx seguridad, Docker necesario | Dev diario, código confiable | Agentes vía API | Serverless | Multi-framework | Next.js/Vercel |

---

## 7. Flujos de trabajo de autonomía segura

### Patrón: Docker Sandbox + --dangerously-skip-permissions

El patrón recomendado para desarrollo autónomo local:

```bash
# 1. Create a sandbox with your project
docker sandbox create my-feature ~/my-project

# 2. Configure network (optional, recommended for security)
docker sandbox network proxy my-feature \
  --policy deny \
  --allow-host api.anthropic.com \
  --allow-host "*.npmjs.org" \
  --allow-host github.com

# 3. Run Claude autonomously (safe inside sandbox)
docker sandbox run my-feature -- --dangerously-skip-permissions \
  "Refactor the auth module to use JWT. Run all tests before finishing."

# 4. Review changes on host (workspace syncs automatically)
cd ~/my-project && git diff

# 5. If satisfied, commit. If not, discard or re-run.
git add -A && git commit -m "feat: JWT auth (sandbox-generated)"
```

### Patrón: Pipeline CI/CD con Sandbox

Esquema para GitHub Actions:

```yaml
jobs:
  agent-task:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Claude in E2B sandbox
        uses: e2b-dev/e2b-github-action@v1
        with:
          api-key: ${{ secrets.E2B_API_KEY }}
          command: |
            claude --dangerously-skip-permissions \
              -p "Run the full test suite and fix any failures"
```

Para CI/CD, los sandboxes en la nube (E2B, Vercel, Sprites) son típicamente mejores que Docker Sandboxes ya que no requieren Docker Desktop.

---

## 8. Anti-patrones

| Anti-patrón | Por qué es peligroso | Haz esto en su lugar |
|-------------|---------------------|----------------------|
| `--dangerously-skip-permissions` sin sandbox | El agente tiene acceso sin restricciones al filesystem, red y Docker del host | Usa un sandbox como límite de seguridad |
| Asumir que contenedores = VMs | Los contenedores comparten el kernel del host. Un escape de contenedor expone el host. | Usa soluciones basadas en microVM (Docker Sandboxes, E2B, Sprites) para aislamiento fuerte |
| Montar el filesystem completo en el sandbox | Anula el propósito del aislamiento. El agente puede acceder a credenciales, llaves SSH, etc. | Monta solo el directorio workspace del proyecto |
| Permitir `*` en políticas de red | El agente puede exfiltrar datos a cualquier endpoint | Usa modo denylist con allowances explícitas |
| Omitir revisión de `git diff` después del sandbox | El agente autónomo puede haber hecho cambios no deseados | Siempre revisa los diffs antes de hacer commit del código generado en sandbox |
| Usar el sandbox como excusa para omitir revisión de código | El aislamiento protege al host, no la calidad del código | Sandbox + revisión de código son complementarios, no alternativos |

---

## Ver también

- [architecture.md](./architecture.md) — Capa 4 (Arquitectura de Sub-Agentes) y modelo de permisos
- [security-hardening.md](./security-hardening.md) — Evaluación de MCP, defensa contra inyección, seguimiento de CVE
- [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing) — Documentación oficial de sandbox de Claude Code
- [docs.docker.com/ai/sandboxes/](https://docs.docker.com/ai/sandboxes/) — Documentación de Docker Sandboxes
