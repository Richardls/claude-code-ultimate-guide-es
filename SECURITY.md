# Política de Seguridad

## Alcance

Este repositorio contiene **documentación y templates educativos** para Claude Code. No incluye código ejecutable que procese entrada de usuarios o se ejecute en entornos de producción.

**Preocupaciones de seguridad específicas de este repositorio:**
- Precisión de la documentación sobre prácticas de seguridad
- Calidad del código de los templates y patrones de seguridad
- Integridad de la base de datos de amenazas ([`machine-readable/threat-db.yaml`](./machine-readable/threat-db.yaml))

**Fuera del alcance:**
- Vulnerabilidades de seguridad en el CLI de Claude Code en sí → Reportar a [Anthropic](https://github.com/anthropics/claude-code/security)
- Problemas de seguridad en servidores MCP → Reportar a los respectivos mantenedores del servidor

## Reportar un Problema de Seguridad

Si descubres un problema de seguridad relacionado con esta guía (ejemplos: template malicioso, consejo de seguridad incorrecto, inexactitudes en la base de datos de amenazas), por favor:

1. **Email**: florian.bruniaux@methode-aristote.fr
   - Asunto: `[SECURITY] Claude Code Guide - Descripción Breve`
   - Incluir: Archivo/sección afectada, descripción, evaluación de impacto

2. **Divulgación Privada en GitHub**: Usa [Security Advisories](../../security/advisories/new) para problemas sensibles

**SLA de respuesta**: Nuestro objetivo es responder dentro de 48 horas y emitir correcciones dentro de 7 días para problemas críticos.

## Recursos de Seguridad

Esta guía mantiene documentación de seguridad integral:

- **[Guía de Fortalecimiento de Seguridad](./guide/security-hardening.md)** — Evaluación de MCP, defensa contra inyección, flujos de auditoría
- **[Base de Datos de Amenazas](./machine-readable/threat-db.yaml)** — 18 CVEs, 341 skills maliciosos
- **[Hooks de Seguridad](./examples/hooks/)** — 30 hooks de producción (bash + PowerShell)
- **[Comandos de Seguridad](./examples/commands/)** — `/security-check`, `/security-audit`, `/update-threat-db`

## Mantenimiento de Seguridad

**Actualizaciones de la Base de Datos de Amenazas**: La base de datos de inteligencia de amenazas se actualiza en base a:
- Anuncios de CVE y avisos de seguridad
- Reportes de la comunidad sobre skills/servidores MCP maliciosos
- Boletines de seguridad de Anthropic
- Investigación académica (ej. artículos sobre inyección de prompts)

**Calendario de Auditorías**:
- Revisión semanal de nuevos servidores MCP y skills
- Auditoría mensual de precisión de la documentación de seguridad
- Actualización trimestral completa de la base de datos de amenazas

**Última actualización**: 2026-02-11 (v3.26.0)

## Divulgación Coordinada

Si eres un investigador de seguridad y encuentras problemas que afectan múltiples repositorios en el ecosistema de Claude Code:

1. Envíanos un email primero (se prefiere la divulgación coordinada)
2. Coordinaremos con otros mantenedores si es necesario
3. Plazo de divulgación pública: 90 días o después de la corrección, lo que ocurra primero

## Agradecimientos

Agradecemos a los investigadores de seguridad que han contribuido a mejorar el contenido de seguridad de esta guía a través de la divulgación responsable.

---

**Autor**: [Florian BRUNIAUX](https://github.com/FlorianBruniaux) | Founding Engineer [@Méthode Aristote](https://methode-aristote.fr)

**Licencia de la Guía**: [CC BY-SA 4.0](./LICENSE)
