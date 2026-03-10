# Evaluación de recurso: Snyk ToxicSkills — Auditoría de skills maliciosos de agentes IA

| Campo | Valor |
|-------|-------|
| **Recurso** | [Blog de Snyk ToxicSkills](https://snyk.io/fr/blog/toxicskills-malicious-ai-agent-skills-clawhub/) |
| **Tipo** | Investigación de seguridad + herramienta open-source |
| **Publicado** | 2026-02-05 |
| **Difundido por** | Victor Langlois (LinkedIn) |
| **Puntuación** | **4/5** (Alto valor) |
| **Acción** | Integrado — enriquecido security-hardening.md (CVE, estadísticas, nueva sección §1.5) |

---

## Resumen

Snyk escaneó **3,984 skills de agentes IA** en los marketplaces de ClawHub y skills.sh, encontrando:

1. **36.82%** (1,467 skills) contienen fallas de seguridad
2. **534 skills** marcados como críticos (malware, inyección de prompts, secretos expuestos)
3. **76 payloads maliciosos** identificados (robo de credenciales, backdoors, exfiltración de datos — 8 aún activos en ClawHub al momento de publicación)
4. **10.9%** de los skills de ClawHub contienen secretos hardcodeados
5. **2.9%** obtienen y ejecutan contenido remoto dinámicamente
6. **mcp-scan**: herramienta open-source que alcanza 90-100% de recall en skills maliciosos confirmados, 0% de falsos positivos en los 100 skills legítimos principales

## Análisis de brechas

| Tema | Antes (guía) | Después |
|------|-------------|---------|
| Estadísticas de cadena de suministro | 8-14% (SafeDep) | 36.82% (Snyk, corpus de 3,984 skills) |
| Herramientas de auditoría | skills-ref validate | + mcp-scan (Snyk) |
| Categorías de ataque | Genéricas (inyección, exfiltración, escalada de privilegios) | 8 políticas detalladas (secretos hardcodeados, ejecución remota de prompts, descargas maliciosas) |
| Vector de ataque .claude/ | 1 línea de mención (línea 199) | Sección completa §1.5 con checklist |
| Hooks/comandos maliciosos | No cubierto | Documentado con checklist de auditoría |
| CVEs recientes | 5 CVEs (2025) | + CVE-2026-24052, CVE-2025-66032 |

## Verificación de hechos

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| 3,984 skills escaneados | Sí | Blog de Snyk |
| 36.82% con fallas (1,467/3,984) | Sí | Blog de Snyk |
| 534 críticos | Sí | Blog de Snyk (13.4% del total) |
| 76 payloads maliciosos | Sí | Blog de Snyk (8 aún activos en ClawHub) |
| mcp-scan 90-100% recall | Sí | Blog de Snyk (0% FP en 100 legítimos principales) |
| "91% combinan inyección + código" | No verificada | Estadística del post de LinkedIn, no en blog de Snyk. Excluida de la integración. |
| CVE-2026-24052 (SSRF Claude Code) | Sí | Base de datos de vulnerabilidades de SentinelOne |
| CVE-2025-66032 (8 bypasses) | Sí | Investigación de Flatt Security |

## Justificación de la puntuación

**4/5 (Alto valor)** — no 5/5 porque:

- La guía ya cubre ~70% del alcance (security-hardening.md §1.1-1.4)
- Esto es un enriquecimiento (estadísticas actualizadas, nueva herramienta, nueva sección), no una brecha desde cero
- Las estadísticas de Snyk son más recientes y de un corpus mayor que los datos existentes de SafeDep
- mcp-scan llena una brecha concreta de herramientas
- La sección de superficie de ataque .claude/ aborda un punto ciego real

## Plan de integración

1. **§1.1 Resumen CVE**: +2 CVEs (CVE-2026-24052, CVE-2025-66032)
2. **§1.2 Cadena de suministro**: Reemplazar estadísticas de SafeDep con Snyk (corpus mayor), agregar mcp-scan
3. **Lista segura MCP**: Agregar entrada de mcp-scan
4. **Nuevo §1.5**: Extensiones maliciosas (superficie de ataque .claude/) con checklist de auditoría
5. **reference.yaml**: Agregar entradas para nuevas secciones

## Referencias

- **Snyk ToxicSkills**: [snyk.io/blog/toxicskills](https://snyk.io/fr/blog/toxicskills-malicious-ai-agent-skills-clawhub/)
- **mcp-scan**: [github.com/snyk/mcp-scan](https://github.com/snyk/mcp-scan)
- **CVE-2026-24052**: [SentinelOne](https://sentinelone.com/vulnerability-database/)
- **CVE-2025-66032**: [Flatt Security](https://flatt.tech/research/posts/)
- **SafeDep (fuente anterior)**: [safedep.io/agent-skills-threat-model](https://safedep.io/agent-skills-threat-model)
