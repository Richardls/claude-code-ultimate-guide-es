# Claude Code — Para Tech Leads y Engineering Managers

> Probablemente ya escuchaste a tus devs hablar de Claude Code. Quizás algunos ya lo están usando. Esta página es para ti — la persona responsable de hacer que esa adopción sea consistente, segura y escalable en todo el equipo.

---

## El problema central

Dejados a su suerte, cada desarrollador construye su propia configuración de Claude Code. Diferentes archivos CLAUDE.md, diferentes configuraciones de permisos, sin hooks compartidos, sin observabilidad. Las ganancias de productividad son reales pero caóticas, y la superficie de seguridad crece sin control.

Un equipo con una configuración compartida es de 3-5× más efectivo que los mismos devs trabajando con configuraciones individuales.

---

## Lo que obtienes de esta guía

| Tu preocupación | Qué se cubre |
|---|---|
| **Estandarizar la configuración en el equipo** | WP05 — Desplegando con un Equipo *(próximamente)* |
| **Seguridad y cumplimiento** | WP03 — Seguridad en Producción · WP06 — Privacidad y GDPR *(próximamente)* |
| **Integración CI/CD** | [Guía Cap.9.3](../guide/ultimate-guide.md#93-cicd-integration) |
| **Onboarding de nuevos devs** | [Guía Cap.3.5 — Configuración de Equipo a Escala](../guide/ultimate-guide.md#35-team-configuration-at-scale) |
| **Entender la arquitectura** | WP04 — Arquitectura Desmitificada *(próximamente)* |
| **Flujos de trabajo multi-agente** | WP08 — Equipos de Agentes *(próximamente)* |

---

## Ruta de lectura de 30 minutos

> Los whitepapers están actualmente en acceso privado — publicación pública próximamente.

1. **WP05 — Desplegando con un Equipo** *(próximamente)* (25 min)
   - Jerarquía de CLAUDE.md (global / proyecto / local)
   - Programa de campeones: cómo identificar y empoderar a los adoptantes tempranos
   - GitHub Actions para revisión automatizada + escaneo de seguridad
   - Fases de adopción: piloto → expansión → generalización

2. **[Guía Cap.3.5 — Configuración de Equipo a Escala](../guide/ultimate-guide.md#35-team-configuration-at-scale)** (5 min)
   - Cómo versionar la configuración de tu equipo en el repo
   - Configuraciones compartidas vs personales

---

## Las 3 cosas que hacer esta semana

**1. Versiona tu CLAUDE.md en el repo**
Crea un `CLAUDE.md` en la raíz de tu repo principal. Se aplica a todos en el equipo automáticamente. Empieza con convenciones de código, decisiones de arquitectura y reglas de "nunca hagas X".

**2. Identifica un campeón**
Un ingeniero que ya sea efectivo con Claude Code. Dale tiempo para documentar su configuración y dirigir una sesión de 1h con el equipo.

**3. Agrega un hook de seguridad**
El mínimo: un hook pre-tool que bloquee escrituras a archivos `.env` y rutas `**/secrets/**`. Toma 10 minutos configurarlo, cubre un vector de amenaza real.

```bash
# Example: hooks/block-sensitive-files.sh
if [[ "$TOOL_INPUT_PATH" =~ \.env$|secrets/ ]]; then
  echo "BLOCKED: sensitive file path"
  exit 2
fi
```

Consulta [Guía Cap.7.4 — Security Hooks](../guide/ultimate-guide.md#74-security-hooks) para el conjunto completo.

---

## Panorama de postura de seguridad

Esta guía mantiene la **única base de datos pública de amenazas para Claude Code**: 15 vulnerabilidades y 655 skills maliciosos catalogados. Riesgos clave para equipos:

- **Inyección de prompts** vía contenido de archivos no confiables o servidores MCP
- **Configuraciones con permisos excesivos** — `allowedTools: ["*"]` en producción
- **Servidores MCP no verificados** — trátalos como paquetes npm (riesgo de cadena de suministro)
- **Rastro de auditoría faltante** — quién hizo qué, cuándo

Cobertura completa en WP03 — Seguridad y WP06 — Privacidad *(whitepapers, próximamente)*.

---

## Capacitar a tu equipo

Si quieres un onboarding estructurado en lugar de auto-aprendizaje:

- **Brown Bag Lunch (1h, gratuito)** — sesión introductoria cubriendo conceptos centrales + configuración de equipo en vivo
- **Formación de equipo (1-2 días)** — práctica, tu código base, tus flujos de trabajo
- **Auditoría de configuración** — revisión de tu configuración actual contra las mejores prácticas de seguridad y productividad

> [Contactar a Florian Bruniaux](https://florianbruniaux.github.io/claude-code-ultimate-guide-landing/) para disponibilidad

---

## Enlaces rápidos

- [Guía Completa](../guide/ultimate-guide.md) — empieza en el Cap.3.5 para configuración de equipo
- Whitepapers — 10 inmersiones profundas enfocadas *(próximamente)*
- [Templates](../examples/) — hooks, agents y ejemplos de CLAUDE.md listos para usar
- [Hardening de Seguridad](../guide/security-hardening.md) — base de datos de amenazas + guía de mitigación
- [CHANGELOG](../CHANGELOG.md) — qué cambió recientemente

← [Volver al README principal](../README.md)
