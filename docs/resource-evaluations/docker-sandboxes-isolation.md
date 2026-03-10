# Evaluación de Recurso: Docker Sandboxes y Panorama de Aislamiento en Sandbox

| Campo | Valor |
|-------|-------|
| **Recurso** | Blog de Docker Sandboxes + [docs.docker.com/ai/sandboxes/](https://docs.docker.com/ai/sandboxes/) |
| **Tipo** | Lanzamiento de producto + documentación oficial |
| **Publicado** | 2026-01-30 |
| **Puntuación** | **4/5** (Alto Valor) |
| **Acción** | Integrado — nuevo archivo en la guía + reference.yaml + referencias cruzadas |

---

## Resumen

1. **Docker Sandboxes** (Docker Desktop 4.58+) proporciona aislamiento basado en microVM para agentes de codificación con IA, reemplazando el enfoque anterior basado en contenedores. Claude Code se ejecuta con `--dangerously-skip-permissions` dentro del sandbox, ya que la VM en sí es la barrera de seguridad.
2. **Políticas de red** ofrecen modos de allowlist/denylist con filtrado a nivel de dominio, configuración por sandbox, y monitoreo integrado vía `docker sandbox network log`. Los rangos CIDR privados se bloquean por defecto.
3. **Templates personalizados** usan Dockerfiles estándar que extienden `docker/sandbox-templates:claude-code`. La imagen base incluye Ubuntu, Node.js, Python 3, Go, Git, Docker CLI, GitHub CLI, ripgrep, jq.
4. **El panorama más amplio** incluye Fly.io Sprites (microVMs Firecracker, ~300ms checkpoint/restore), Cloudflare Sandbox SDK (basado en contenedores, integración con Workers), E2B (Firecracker open-source, 150ms arranque en frío), y Vercel Sandboxes (GA 2026-01-30, microVMs Firecracker).
5. **Brecha en la guía**: No existía documentación sobre la ejecución de Claude Code en entornos aislados. La advertencia de `--dangerously-skip-permissions` (ultimate-guide.md:3943) carecía de una alternativa segura.

## Análisis de Brechas

| Tema | Antes | Después |
|------|-------|---------|
| Ejecución autónoma segura | Solo advertencia ("nunca uses --dsp") | Patrón documentado: sandbox + --dsp |
| Docker Sandboxes | No mencionado | Guía completa con comandos, red, templates |
| Alternativas de sandbox en la nube | No mencionado | 4 alternativas con matriz comparativa |
| Árbol de decisión de aislamiento | Ausente | Diagrama de flujo: local vs nube vs serverless |
| Configuración de políticas de red | Ausente | Modos allowlist/denylist documentados |
| Creación de templates personalizados | Ausente | Patrón de Dockerfile documentado |

## Decisión de Integración

**Justificación de la puntuación**: 4/5 (Alto Valor) en lugar de 5/5 porque:
- Docker Sandboxes es genuinamente útil y cubre una brecha real (autonomía segura)
- La documentación oficial de Docker es confiable (fuente Tier 1)
- Sin embargo, la funcionalidad es exclusiva de Docker Desktop (sin soporte para Docker Engine independiente)
- El soporte en Linux se limita al modo legacy de contenedores (no microVM)
- MCP Gateway aún no está soportado dentro de los sandboxes
- Las alternativas en la nube son contexto complementario, no funcionalidades específicas de Claude Code

**Acción**: Crear archivo dedicado en la guía (`guide/sandbox-isolation.md`) cubriendo Docker Sandboxes como la solución principal con alternativas para escenarios en la nube/CI.

## Verificación de Datos

| Afirmación | Verificación | Estado |
|------------|-------------|--------|
| Docker Sandboxes usa microVMs, no contenedores | docs.docker.com/ai/sandboxes/ | Verificado |
| Claude Code se ejecuta con --dsp dentro del sandbox | docs.docker.com/ai/sandboxes/claude-code/ | Verificado |
| Agentes soportados: Claude Code, Codex, Gemini, cagent, Kiro | docs.docker.com/ai/sandboxes/ | Verificado |
| Modos de red allowlist/denylist | docs.docker.com/ai/sandboxes/network-policies/ | Verificado |
| Solo macOS + Windows para modo microVM | docs.docker.com/ai/sandboxes/ | Verificado |
| Fly.io Sprites usa microVMs Firecracker | sprites.dev | Verificado |
| Arranque en frío de E2B ~150ms | e2b.dev | Afirmado por el proveedor |
| Vercel Sandboxes GA 2026-01-30 | Anuncio de vercel.com | Verificado |
| Cloudflare usa contenedores, no microVMs | developers.cloudflare.com/sandbox/ | Verificado |

## Integración Aplicada

- `guide/sandbox-isolation.md` — Nuevo archivo en la guía (~10 min de lectura)
- `machine-readable/reference.yaml` — 13 nuevas entradas de índice sandbox_*
- `guide/ultimate-guide.md:3943` — Referencia cruzada agregada después de la advertencia de --dsp
- `guide/README.md` — Entrada de navegación agregada
- `docs/resource-evaluations/README.md` — Entrada de índice agregada
