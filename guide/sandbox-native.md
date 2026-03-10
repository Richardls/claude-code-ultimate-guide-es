---
title: "Sandboxing Nativo en Claude Code"
description: "Comprensión y configuración del sandboxing nativo a nivel de proceso en Claude Code"
tags: [security, sandbox, guide]
---

# Sandboxing Nativo en Claude Code

> **Confianza**: Nivel 1 — Documentación oficial de Anthropic
> **Tiempo de lectura**: ~15 minutos
> **Alcance**: Comprensión y configuración del sandboxing nativo a nivel de proceso en Claude Code
> **Última actualización**: 2026-02-02

---

## TL;DR

Claude Code incluye **sandboxing nativo** integrado (v2.1.0+) que usa primitivas a nivel de SO para aislar comandos bash:

| Aspecto | Detalles |
|---------|---------|
| **macOS** | Seatbelt (integrado, funciona de fábrica) |
| **Linux/WSL2** | bubblewrap + socat (debe instalarse) |
| **Filesystem** | Leer todo (configurable), escribir solo en workspace |
| **Red** | Proxy SOCKS5, allowlist/denylist de dominios |
| **Modos** | Auto-allow (bash auto-aprobado) vs Permisos regulares |
| **Escape hatch** | `dangerouslyDisableSandbox` para herramientas incompatibles |
| **Soporte de plataforma** | ✅ macOS, Linux, WSL2 • ❌ WSL1 • ⏳ Windows (planeado) |

**Inicio rápido**:

```bash
# Enable sandboxing
/sandbox

# Linux/WSL2 prerequisites
sudo apt-get install bubblewrap socat  # Ubuntu/Debian
sudo dnf install bubblewrap socat      # Fedora
```

**Cuándo usar nativo vs Docker Sandboxes**:

```mermaid
flowchart TD
    A[Need sandboxing?] --> B{Trust level?}
    B -->|Untrusted code, max security| C[Docker Sandboxes<br/>microVM isolation]
    B -->|Trusted code, lightweight| D[Native Sandbox<br/>process-level]
    B -->|Multi-agent, parallel| E[Cloud sandboxes<br/>E2B, Fly.io]
```

---

## 1. ¿Por qué sandboxing nativo?

### La tensión autonomía-seguridad

El sistema de permisos de Claude Code crea una tensión fundamental:

- **`--dangerously-skip-permissions`** elimina todas las barreras → rápido, autónomo, pero peligroso en host sin protección
- **Permisos interactivos** → seguro, pero lento e impráctico para refactorizaciones grandes

**El sandboxing nativo resuelve esto**: Deja que Claude se ejecute libremente dentro de límites impuestos por el SO. El sandbox se convierte en el perímetro de seguridad, no el sistema de permisos.

### Beneficios

1. **Reducción de fatiga de aprobación** - Comandos seguros auto-aprobados dentro del sandbox
2. **Flujos autónomos** - Refactorizaciones grandes, pipelines de CI sin prompts constantes
3. **Protección contra inyección de prompts** - Los prompts maliciosos no pueden escapar los límites del sandbox
4. **Seguridad de dependencias** - Paquetes npm comprometidos contenidos dentro del workspace
5. **Operación transparente** - Las violaciones del sandbox activan notificaciones inmediatas

---

## 2. Primitivas del SO

El sandboxing nativo usa mecanismos de seguridad del sistema operativo para imponer el aislamiento:

### macOS: Seatbelt

**Integrado, funciona de fábrica** - no requiere instalación.

- **Mecanismo**: Framework Sandbox de macOS (TrustedBSD Mandatory Access Control)
- **Aplicación**: Filtrado de llamadas al sistema a nivel de kernel
- **Alcance**: Restricciones por proceso en filesystem, red, IPC
- **Rendimiento**: Overhead mínimo (~1-2% CPU para cargas de trabajo típicas)

**Cómo funciona**:

```
┌─────────────────────────────────────────────────────┐
│           Arquitectura Seatbelt de macOS            │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Proceso de Claude Code                             │
│       │                                             │
│       ├─ genera comando bash                        │
│       │                                             │
│       ▼                                             │
│  Política Seatbelt aplicada                         │
│       │                                             │
│       ├─ Reglas de filesystem: leer todo,            │
│       │  escribir CWD                               │
│       ├─ Reglas de red: proxear todas las           │
│       │  conexiones                                 │
│       ├─ Reglas IPC: comunicación entre procesos    │
│       │  limitada                                   │
│       │                                             │
│       ▼                                             │
│  El kernel aplica las restricciones                 │
│       │                                             │
│       ├─ Permitido: operaciones dentro de los       │
│       │  límites                                    │
│       ├─ Bloqueado: operaciones fuera de los        │
│       │  límites                                    │
│       └─ Notificación: el usuario recibe alerta     │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Linux/WSL2: bubblewrap

**Requiere instalación** - debe instalarse `bubblewrap` y `socat`.

- **Mecanismo**: Linux namespaces + filtrado de llamadas al sistema seccomp-bpf
- **Aplicación**: Aislamiento por namespace del kernel (mount, network, PID, IPC)
- **Alcance**: Crea un entorno aislado similar a un contenedor para cada comando
- **Rendimiento**: Overhead mínimo (~2-3% CPU, <10ms de inicio por comando)

**Prerequisitos**:

```bash
# Ubuntu/Debian
sudo apt-get install bubblewrap socat

# Fedora
sudo dnf install bubblewrap socat

# Arch Linux
sudo pacman -S bubblewrap socat
```

**Cómo funciona**:

```
┌─────────────────────────────────────────────────────┐
│        Arquitectura bubblewrap de Linux              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Proceso de Claude Code (namespace del host)        │
│       │                                             │
│       ├─ genera comando bash                        │
│       │                                             │
│       ▼                                             │
│  bubblewrap crea namespace aislado                  │
│       │                                             │
│       ├─ Mount namespace: vista de filesystem       │
│       │  personalizada                              │
│       ├─ Network namespace: proxy vía socat         │
│       ├─ PID namespace: árbol de procesos aislado   │
│       ├─ IPC namespace: sin acceso a memoria        │
│       │  compartida                                 │
│       │                                             │
│       ▼                                             │
│  Comando se ejecuta en entorno aislado              │
│       │                                             │
│       ├─ Filesystem: solo ve rutas permitidas       │
│       ├─ Red: todas las conexiones proxeadas        │
│       ├─ Procesos: no puede ver procesos del host   │
│       │                                             │
│       ▼                                             │
│  Resultado devuelto a Claude Code                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### WSL2 vs WSL1

- **WSL2**: ✅ Soportado (usa bubblewrap, igual que Linux)
- **WSL1**: ❌ **No soportado** - bubblewrap requiere features del kernel (namespaces, cgroups) no disponibles en la capa de traducción de WSL1

**Se requiere migración**: Si estás en WSL1, [actualiza a WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) para usar sandboxing nativo.

---

## 3. Aislamiento de filesystem

### Comportamiento por defecto

- **Acceso de lectura**: Toda la computadora (excepto directorios explícitamente denegados)
- **Acceso de escritura**: Solo directorio de trabajo actual (CWD) y subdirectorios
- **Bloqueado**: Modificaciones fuera del CWD sin permiso explícito

### ¿Por qué "leer todo, escribir CWD"?

Esta política asimétrica equilibra usabilidad y seguridad:

- **Leer todo**: Claude necesita buscar/analizar todo el codebase, leer configuraciones del sistema, inspeccionar dependencias
- **Escribir CWD**: La mayoría del trabajo de desarrollo ocurre dentro del directorio del proyecto; restringir escrituras previene modificaciones accidentales/maliciosas al sistema

### Configuración de restricciones de filesystem

Las restricciones de filesystem se configuran a través de **reglas de permisos** (reglas deny de Read/Edit), no configuraciones de sandbox:

```json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Read(~/.kube/**)",
      "Edit(~/.ssh/**)",
      "Edit(~/.aws/**)",
      "Edit(~/.kube/**)"
    ]
  }
}
```

El acceso de escritura está inherentemente restringido al CWD por el sandbox. Para bloquear lecturas a directorios sensibles, usa reglas deny de permisos como se muestra arriba.

**⚠️ Advertencia de seguridad**: Permisos de escritura demasiado amplios permiten escalada de privilegios:

- ❌ **Nunca permitas escrituras a**: Directorios `$PATH` (`/usr/local/bin`), configs de shell (`~/.bashrc`, `~/.zshrc`), dirs del sistema (`/etc`)
- ✅ **Seguro permitir**: Directorios del proyecto, directorios temporales (`/tmp`), directorios de salida de build

---

## 4. Aislamiento de red

### Arquitectura de proxy

Todas las conexiones de red desde comandos en sandbox se enrutan a través de un proxy SOCKS5 ejecutándose **fuera** del sandbox. El proxy restringe a qué dominios pueden conectarse los procesos, pero **no inspecciona el contenido del tráfico** que pasa a través de él (nota de privacidad: sin inspección profunda de paquetes).

```
┌──────────────────────────────────────────────────────────┐
│                    Flujo de Red                           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Comando bash en sandbox                                 │
│       │                                                  │
│       ├─ Intenta conexión a api.anthropic.com:443       │
│       │                                                  │
│       ▼                                                  │
│  Proxy SOCKS5 (fuera del sandbox)                        │
│       │                                                  │
│       ├─ Verifica allowlist/denylist de dominios         │
│       │                                                  │
│       ├─ ¿Permitido? → Reenviar conexión                │
│       ├─ ¿Bloqueado? → Rechazar + notificar al usuario  │
│       │                                                  │
│       ▼                                                  │
│  Red externa (si permitido)                              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Filtrado de dominios

**Dos modos**:

1. **Allowlist (por defecto)**: Permite la mayoría del tráfico, bloquea destinos específicos
2. **Denylist**: Bloquea todo el tráfico, permite solo destinos especificados

**Configuración**:

```json
{
  "sandbox": {
    "network": {
      "policy": "deny",
      "allowedDomains": [
        "api.anthropic.com",
        "*.npmjs.org",
        "*.pypi.org",
        "github.com",
        "registry.yarnpkg.com"
      ]
    }
  }
}
```

**Coincidencia de patrones**:

- **Exacta**: `example.com` (coincide exactamente)
- **Por puerto específico**: `example.com:443` (solo HTTPS)
- **Wildcards**: `*.example.com` (coincide con `sub.example.com`, **no** con `example.com` en sí)

**⚠️ Rangos bloqueados por defecto**: CIDRs privados (`10.0.0.0/8`, `127.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`)

### Proxy personalizado

Para casos de uso avanzados (inspección HTTPS, proxies empresariales):

```json
{
  "sandbox": {
    "network": {
      "httpProxyPort": 8080,
      "socksProxyPort": 8081
    }
  }
}
```

---

## 5. Modos del Sandbox

### Modo Auto-Allow

**Comportamiento**:

- Los comandos bash se **aprueban automáticamente** si se ejecutan dentro del sandbox
- Los comandos incompatibles con el sandbox (ej., necesitan dominio no permitido) → caen al flujo de permisos regulares
- Las reglas explícitas de ask/deny **siempre se respetan**

**⚠️ Importante**: El modo auto-allow es **independiente** del modo de permisos (default/auto-accept/plan). Incluso en modo "default", los comandos bash en sandbox se ejecutan sin prompts.

**Lista de bloqueo integrada**: Incluso en modo auto-allow, comandos como `curl` y `wget` se bloquean por defecto para prevenir la obtención arbitraria de contenido web.

**Cuándo usar**: Desarrollo diario, refactorizaciones autónomas, pipelines de CI/CD

### Modo de permisos regulares

**Comportamiento**:

- Todos los comandos bash requieren aprobación explícita, incluso si están en sandbox
- El sandbox sigue aplicando restricciones de filesystem/red
- Más control, pero flujos más lentos

**Cuándo usar**: Entornos de alta seguridad, codebases no confiables, aprendizaje del comportamiento de Claude Code

### Cambio de modos

```bash
# Interactive menu
/sandbox

# Or edit settings.json
{
  "sandbox": {
    "autoAllowMode": true  # or false for Regular Permissions
  }
}
```

---

## 6. Escape Hatch

### Parámetro `dangerouslyDisableSandbox`

Algunas herramientas son **incompatibles** con el sandboxing (ej., `docker`, `watchman`). Claude Code incluye un escape hatch:

**Cómo funciona**:

1. El comando falla debido a restricciones del sandbox
2. Claude analiza el fallo
3. Claude reintenta con el parámetro `dangerouslyDisableSandbox`
4. El usuario recibe un prompt de permiso (flujo normal de Claude Code)
5. Si se aprueba, el comando se ejecuta **fuera del sandbox**

**Ejemplos de herramientas incompatibles**:

- `docker` (necesita acceso a `/var/run/docker.sock`)
- `watchman` (necesita APIs de observación de filesystem)
- `jest` con watchman (usa `jest --no-watchman` en su lugar)

### Deshabilitar el escape hatch

Para máxima seguridad, deshabilita el escape hatch por completo:

```json
{
  "sandbox": {
    "allowUnsandboxedCommands": false
  }
}
```

Cuando está deshabilitado:

- El parámetro `dangerouslyDisableSandbox` se **ignora completamente**
- Todos los comandos deben ejecutarse en sandbox O estar explícitamente listados en `excludedCommands`

**Recomendado para**: CI/CD en producción, entornos no confiables, contextos de alta seguridad

### `excludedCommands`

Para herramientas que **nunca** funcionan en sandbox, exclúyelas permanentemente:

```json
{
  "sandbox": {
    "excludedCommands": ["docker", "kubectl", "vagrant"]
  }
}
```

Los comandos excluidos siempre se ejecutan fuera del sandbox (con prompts de permisos normales).

---

## 7. Limitaciones de seguridad

### Domain Fronting

**Riesgo**: Los CDNs (Cloudflare, Akamai) permiten alojar contenido de usuario en dominios confiables.

**Escenario de ataque**:

1. El atacante incluye `cloudflare.com` en la allowlist
2. El atacante sube un payload malicioso a Cloudflare Workers (subdominio de `cloudflare.com`)
3. El agente comprometido descarga el payload vía dominio permitido
4. La exfiltración de datos tiene éxito

**Mitigación**:

- ❌ **Evita dominios CDN amplios**: `*.cloudflare.com`, `*.akamai.net`, `*.fastly.net`
- ✅ **Permite subdominios específicos**: `my-app.pages.dev`, `my-workers.workers.dev`
- ✅ **Usa modo denylist** para entornos no confiables

**Imposibilidad de bloqueo perfecto**: Domain fronting es [difícil de prevenir](https://en.wikipedia.org/wiki/Domain_fronting) sin inspección HTTPS.

### Escalada de privilegios por Unix Sockets

**Riesgo**: La configuración `allowUnixSockets` puede otorgar acceso a servicios poderosos del sistema.

**Escenario de ataque**:

1. El usuario permite `/tmp/*.sock` (pensando que es seguro)
2. El agente comprometido se conecta a `/tmp/supervisor.sock` (gestor de procesos)
3. El agente genera un proceso privilegiado fuera del sandbox
4. Compromiso completo del sistema

**Sockets vulnerables comunes**:

- `/var/run/docker.sock` (Docker daemon - acceso completo al host)
- `/run/containerd/containerd.sock` (containerd - control de contenedores)
- `/tmp/supervisor.sock` (supervisord - gestión de procesos)
- `~/.config/systemd/user/bus` (bus de usuario systemd - control de servicios)

**Mitigación**:

- ❌ **Nunca permitas patrones amplios**: `/tmp/*.sock`, `/var/run/*.sock`
- ✅ **Permite sockets específicos** después de auditar: `/run/postgresql/.s.PGSQL.5432` (PostgreSQL)
- ✅ **Por defecto**: Los Unix sockets están **bloqueados** a menos que se permitan explícitamente

### Escalada de privilegios por filesystem

**Riesgo**: Permisos de escritura demasiado amplios permiten escalada de privilegios.

**Escenario de ataque**:

1. El usuario permite escrituras a `/usr/local/bin`
2. El agente comprometido crea `/usr/local/bin/sudo` (binario malicioso)
3. La próxima vez que el usuario ejecuta `sudo`, el binario malicioso se ejecuta
4. Compromiso del sistema

**Directorios vulnerables**:

- Directorios `$PATH` (`/usr/local/bin`, `~/bin`)
- Archivos de configuración de shell (`~/.bashrc`, `~/.zshrc`, `~/.profile`)
- Directorios del sistema (`/etc`, `/opt`, `/Library`)
- Directorios de cron (`/etc/cron.d`, `/var/spool/cron`)

**Mitigación**:

- ✅ **Restringe escrituras solo a directorios del proyecto** (por defecto del sandbox)
- ✅ **Usa reglas deny de permisos para bloquear lecturas sensibles**
- ✅ **Monitorea logs de violaciones del sandbox**

### Linux: Debilidad del sandbox anidado

**Riesgo**: El modo `enableWeakerNestedSandbox` debilita el aislamiento.

**Cuándo se usa**: Ejecutar Claude Code dentro de contenedores Docker sin namespaces privilegiados.

**Impacto en seguridad**: Reduce la fortaleza del sandbox a modo de compatibilidad (menos aislamientos de namespace).

**Mitigación**:

- ✅ **Úsalo solo si hay aislamiento adicional aplicado** (Docker Sandboxes, sandboxes en la nube)
- ✅ **Nunca lo uses en host sin protección con código no confiable**
- ✅ **Prefiere ejecutar Claude Code fuera de Docker** cuando sea posible

---

## 8. Runtime open-source

El runtime del sandbox está disponible como un **paquete npm open-source**:

```bash
# Use sandbox runtime directly
npx @anthropic-ai/sandbox-runtime <command-to-sandbox>

# Example: sandbox an MCP server
npx @anthropic-ai/sandbox-runtime node mcp-server.js
```

**Beneficios**:

- **Auditorías de la comunidad**: Los investigadores de seguridad pueden inspeccionar la implementación
- **Casos de uso personalizados**: Sandbox cualquier agente de IA, no solo Claude Code
- **Contribuciones**: La comunidad puede mejorar la fortaleza del sandbox

**Repositorio**: [github.com/anthropic-experimental/sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime)

**Licencia**: Open source (revisa el repositorio para la licencia específica)

---

## 9. Soporte de plataforma

| Plataforma | Soporte | Notas |
|------------|---------|-------|
| **macOS** | ✅ Completo | Seatbelt integrado, funciona de fábrica |
| **Linux** | ✅ Completo | Requiere instalación de `bubblewrap` + `socat` |
| **WSL2** | ✅ Completo | Igual que Linux (usa bubblewrap) |
| **WSL1** | ❌ No soportado | bubblewrap necesita features del kernel no disponibles en WSL1 |
| **Windows (nativo)** | ⏳ Planeado | Aún no disponible, [actualiza a WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) mientras tanto |

---

## 10. Árbol de decisión: Nativo vs Docker Sandboxes

```mermaid
flowchart TD
    A[Need sandboxing for Claude Code?] --> B{What's the trust level?}

    B -->|Untrusted code<br/>Max security| C[Docker Sandboxes]
    B -->|Trusted code<br/>Lightweight| D[Native Sandbox]
    B -->|Multi-agent<br/>Parallel instances| E[Cloud Sandboxes]

    C --> C1[microVM isolation<br/>Hypervisor-level]
    C --> C2[✅ Kernel exploits protected]
    C --> C3[✅ Full Docker daemon inside]
    C --> C4[❌ Heavier resource usage]
    C --> C5[Docs: guide/sandbox-isolation.md]

    D --> D1[Process-level isolation<br/>Seatbelt / bubblewrap]
    D --> D2[⚠️ Shares kernel with host]
    D --> D3[✅ Minimal overhead]
    D --> D4[✅ No Docker required]
    D --> D5[Docs: This file]

    E --> E1[Fly.io Sprites]
    E --> E2[E2B]
    E --> E3[Vercel Sandboxes]
    E --> E4[Docs: guide/sandbox-isolation.md]
```

### Matriz comparativa

| Aspecto | Sandbox nativo | Docker Sandboxes |
|---------|---------------|------------------|
| **Nivel de aislamiento** | Proceso (Seatbelt/bubblewrap) | microVM (hypervisor) |
| **Aislamiento de kernel** | ❌ Kernel compartido | ✅ Kernel completo por sandbox |
| **Overhead** | Mínimo (~1-3% CPU) | Moderado (~5-10% CPU, +200MB RAM) |
| **Configuración** | 0 dependencias (macOS), 2 paquetes (Linux) | Docker Desktop 4.58+ |
| **Caso de uso** | Dev diario, código confiable, ligero | Código no confiable, máx seguridad, Docker aislado |
| **Soporte de plataforma** | macOS, Linux, WSL2 | macOS, Windows (vía WSL2) |

**Regla general**:

- **Desarrollo diario, equipo confiable** → Sandbox nativo (ligero, seguridad suficiente)
- **Ejecutar código no confiable, scripts generados por IA** → Docker Sandboxes (máximo aislamiento)
- **Orquestación multi-agente** → Sandboxes en la nube (paralelo, escalable)

---

## 11. Ejemplos de configuración

### Seguridad estricta (modo Denylist)

```json
// settings.json — sandbox settings
{
  "sandbox": {
    "autoAllowMode": true,
    "allowUnsandboxedCommands": false,
    "network": {
      "policy": "deny",
      "allowedDomains": [
        "api.anthropic.com",
        "registry.npmjs.com",
        "registry.yarnpkg.com",
        "files.pythonhosted.org",
        "github.com"
      ]
    },
    "excludedCommands": []
  },
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)", "Read(~/.aws/**)",
      "Read(~/.kube/**)", "Read(~/.gnupg/**)",
      "Edit(~/.ssh/**)", "Edit(~/.aws/**)"
    ]
  }
}
```

### Equilibrado (modo Allowlist + Escape Hatch)

```json
{
  "sandbox": {
    "autoAllowMode": true,
    "allowUnsandboxedCommands": true,
    "network": {
      "policy": "allow",
      "blockedDomains": [
        "*.malicious-domain.com"
      ]
    },
    "excludedCommands": ["docker", "kubectl"]
  },
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)", "Read(~/.aws/**)",
      "Edit(~/.ssh/**)", "Edit(~/.aws/**)"
    ]
  }
}
```

### Desarrollo (permisivo)

```json
{
  "sandbox": {
    "autoAllowMode": true,
    "allowUnsandboxedCommands": true,
    "network": {
      "policy": "allow"
    },
    "excludedCommands": ["docker", "podman", "kubectl", "vagrant"]
  }
}
```

---

## 12. Mejores prácticas

1. **Comienza restrictivo, expande según necesites** - Empieza con modo denylist, agrega dominios/rutas incrementalmente a la allowlist
2. **Monitorea las violaciones del sandbox** - Revisa los logs para entender los patrones de acceso de Claude
3. **Audita las reglas deny de permisos** - Usa reglas deny de Read/Edit para bloquear acceso a directorios sensibles (`~/.ssh`, `~/.aws`, `~/.kube`)
4. **Evita dominios CDN amplios** - Permite subdominios específicos (`my-app.pages.dev`) en lugar de `*.cloudflare.com`
5. **Deshabilita el escape hatch en producción** - Establece `allowUnsandboxedCommands: false` para CI/CD, entornos no confiables
6. **Combina con políticas IAM** - Usa sandboxing **junto con** [configuración de permisos](https://code.claude.com/docs/en/iam) para defensa en profundidad
7. **Prueba las configuraciones** - Verifica que el sandbox no bloquee flujos legítimos antes de desplegar al equipo
8. **Documenta los dominios permitidos** - Comenta por qué cada dominio está permitido (`github.com # Para operaciones git`)

---

## 13. Resolución de problemas

### Sandbox no activo

**Síntoma**: `/sandbox` muestra "Sandboxing not available"

**Causas**:

- **Linux/WSL2**: `bubblewrap` o `socat` no instalados
- **WSL1**: No soportado (se requiere actualización a WSL2)
- **Windows nativo**: Aún no soportado (usa WSL2)

**Solución**:

```bash
# Linux/WSL2
sudo apt-get install bubblewrap socat

# Verify
which bubblewrap socat
```

### Comandos fallando con "Network error"

**Síntoma**: `npm install` falla con timeout de conexión

**Causa**: Dominio no incluido en la allowlist

**Solución**:

1. Revisa los logs del sandbox (Claude muestra notificación con el dominio denegado)
2. Agrega el dominio a `allowedDomains`:

```json
{
  "sandbox": {
    "network": {
      "allowedDomains": [
        "registry.npmjs.com",
        "registry.yarnpkg.com"
      ]
    }
  }
}
```

### Comandos Docker siempre piden permiso

**Síntoma**: `docker ps` activa el prompt de permiso cada vez

**Causa**: Docker es incompatible con el sandbox, cae al flujo regular

**Solución**: Agrega a `excludedCommands`:

```json
{
  "sandbox": {
    "excludedCommands": ["docker"]
  }
}
```

### jest fallando con error de watchman

**Síntoma**: `jest` falla con "watchman not available"

**Causa**: watchman es incompatible con el sandbox

**Solución**: Usa `jest --no-watchman`

---

## 14. Ver también

- [Aislamiento Sandbox (Docker, Nube)](./sandbox-isolation.md) - Sandboxing basado en microVM para máximo aislamiento
- [Arquitectura: Modelo de Permisos](./architecture.md#5-permission--security-model) - Cómo interactúan permisos y sandboxing
- [Docs oficiales: Sandboxing](https://code.claude.com/docs/en/sandboxing) - Referencia oficial de Anthropic
- [Docs oficiales: Seguridad](https://code.claude.com/docs/en/security) - Features de seguridad completas
- [Docs oficiales: IAM](https://code.claude.com/docs/en/iam) - Configuración de permisos
- [Runtime Open-Source](https://github.com/anthropic-experimental/sandbox-runtime) - Inspecciona/contribuye a la implementación del sandbox

---

**¿Preguntas o problemas?** Repórtalos en [github.com/anthropics/claude-code/issues](https://github.com/anthropics/claude-code/issues)
