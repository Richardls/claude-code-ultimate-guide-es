# Evaluación de Recurso: dclaude — Wrapper Dockerizado de Claude Code

| Campo | Valor |
|-------|-------|
| **Recurso** | [github.com/jedi4ever/dclaude](https://github.com/jedi4ever/dclaude) + [Publicación en LinkedIn](https://www.linkedin.com/posts/patrickdebois_github-jedi4everdclaude-activity-7423577213188562944-jUE_) |
| **Tipo** | Herramienta open-source (script bash) |
| **Autor** | Patrick Debois ("padre de DevOps", creador de DevOpsDays 2009, coautor de DevOps Handbook) |
| **Publicado** | 2026-02-01 |
| **Puntuación** | **2/5** (Marginal) |
| **Acción** | Nota al pie en `guide/sandbox-isolation.md` (subsección de Limitaciones) |

---

## Resumen

1. **dclaude** es un script bash de un solo archivo que envuelve el CLI de Claude Code dentro de un contenedor Docker estándar para aislamiento del sistema de archivos. Reemplazo directo: todas las opciones del CLI de Claude se reenvían.
2. **Motivación principal**: Claude Code puede navegar por sistemas de archivos completos, incluyendo otras ramas de git worktree, arriesgando ediciones accidentales al código de producción. dclaude restringe la visibilidad únicamente a los directorios montados.
3. **Características**: Reenvío de SSH agent, firma GPG, Docker-in-Docker (vía socket del host), mapeo automático de puertos con reescritura de URLs, contenedores con nombre persistentes, reenvío de tokens de GitHub, carga automática de `.env`.
4. **Instalación**: Descarga única con `curl`, construye la imagen Docker automáticamente en la primera ejecución. Requiere solo Docker Engine (no Docker Desktop).
5. **Modelo de seguridad**: Aislamiento por contenedor estándar (no microVM). Monta el socket Docker del host (`/var/run/docker.sock`), `~/.ssh`, `~/.gnupg` dentro del contenedor — amplía la superficie de ataque en comparación con el enfoque de daemon privado de Docker Sandboxes.

## Análisis de Brechas

| Tema | Estado en la guía | Lo que agrega dclaude |
|------|-------------------|----------------------|
| Aislamiento en sandbox | ✅ Completo (`sandbox-isolation.md`, 6 soluciones) | Nada nuevo |
| Linux + Docker Engine | ⚠️ Brecha documentada (línea 224) pero sin solución alternativa | ✅ Cubre la brecha |
| Caso de uso de aislamiento de worktree | ❌ No motivado explícitamente | ✅ Motivación explícita |
| Reenvío de SSH/GPG en sandbox | ❌ No cubierto | ✅ Integrado (pero ⚠️ compromiso de seguridad) |

## Justificación de la Puntuación

**2/5 (Marginal)** porque:

- La guía ya cubre Docker Sandboxes (oficial, aislamiento con microVM) más 5 alternativas — sin brecha material
- dclaude usa contenedores estándar, no microVMs — aislamiento más débil que Docker Sandboxes. Los propios anti-patrones de la guía (línea 377) advierten: "Asumir que contenedores = VMs"
- El montaje del socket Docker del host significa que Claude dentro del contenedor puede controlar el daemon Docker del host — lo opuesto al daemon privado de Docker Sandboxes
- Script bash de un solo mantenedor sin garantías de ciclo de vida
- Sin embargo: funciona en Linux con Docker Engine (brecha real), y la posición de Patrick Debois en la comunidad DevOps le da credibilidad

**¿Por qué no 3/5?**: El modelo de seguridad más débil y el diferenciador limitado (brecha solo para Linux) no justifican una sección dedicada. La guía ya documenta la limitación de Linux.

**¿Por qué no 1/5?**: Cubre una brecha legítima para usuarios de Linux con Docker Engine. La contribución de Debois merece reconocimiento.

## Cuestionamiento (technical-writer)

El agente technical-writer confirmó la puntuación de 2/5 con análisis adicional:

- **Seguridad sub-analizada**: El montaje del socket Docker del host es una preocupación material, no solo "aislamiento más débil"
- **Credibilidad de Debois subestimada**: Él acuñó el término "DevOps" — no es solo "una figura conocida"
- **Afirmación de reemplazo directo no verificada**: Los casos límite (servidores MCP, `--resume`, persistencia de sesión) probablemente tienen fricción
- **Recomendación de ubicación refinada**: Nota al pie en la subsección de Limitaciones (línea 225), NO en la matriz comparativa
- **Riesgo de no integración**: Mínimo — ningún lector deja de encontrar una solución de sandbox sin dclaude

## Verificación de Datos

| Afirmación | Estado | Fuente |
|------------|--------|--------|
| Autor: Patrick Debois | ✅ | Perfil de LinkedIn (17.5K seguidores) |
| Debois = "padre de DevOps" | ✅ | Múltiples fuentes (New Relic, DEV Community, jedi.be) |
| GitHub: jedi4ever | ✅ | Coincide con el dominio jedi.be |
| Reemplazo directo del CLI de claude | ⚠️ | Afirmado por el README, no probado independientemente |
| Instalación de un solo archivo vía curl | ✅ | README de GitHub |
| Soporte para SSH/GPG/Docker-in-Docker | ✅ | README de GitHub |
| Construcción automática de imagen Docker | ✅ | README de GitHub |
| Modo de contenedor persistente | ✅ | README de GitHub |
| 60 likes, 7 comentarios (LinkedIn) | ✅ | Publicación de LinkedIn (captura al momento de obtención) |

## Integración Aplicada

- `guide/sandbox-isolation.md` línea 225 — Mención en nota al pie en la subsección de Limitaciones con nota sobre el compromiso de seguridad
- `docs/resource-evaluations/dclaude-docker-wrapper.md` — Este archivo
- `docs/resource-evaluations/README.md` — Entrada de índice agregada
