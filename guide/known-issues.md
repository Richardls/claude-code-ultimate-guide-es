---
title: "Problemas Conocidos y Bugs Críticos"
description: "Problemas críticos verificados que afectan a usuarios de Claude Code a partir de reportes de la comunidad y comunicaciones oficiales"
tags: [reference, security, debugging]
---

# Problemas Conocidos y Bugs Críticos

Este documento rastrea problemas verificados y críticos que afectan a los usuarios de Claude Code, basados en reportes de la comunidad y comunicaciones oficiales.

> **Última Actualización**: 28 de enero de 2026
> **Fuente**: [GitHub Issues](https://github.com/anthropics/claude-code/issues) + [Comunicaciones Oficiales de Anthropic](https://www.anthropic.com/engineering)

---

## Problemas Críticos Activos

### 1. Creación Automática de Issues de GitHub en el Repositorio Equivocado (Dic 2025 - Presente)

**Severidad**: **CRÍTICO - RIESGO DE SEGURIDAD/PRIVACIDAD**
**Estado**: ACTIVO (al 28 de enero de 2026)
**Issue**: [#13797](https://github.com/anthropics/claude-code/issues/13797)
**Primer Reporte**: 12 de diciembre de 2025
**Versiones Afectadas**: v2.0.65+

#### Problema

Claude Code **crea sistemáticamente issues de GitHub en el repositorio público `anthropics/claude-code`** en lugar del repositorio privado del usuario, incluso cuando se trabaja dentro de un directorio de repositorio git local.

#### Impacto

**ALTO - PRIVACIDAD/SEGURIDAD**: Al menos **17+ casos confirmados** de usuarios que accidentalmente expusieron información sensible en el repositorio público:

- Esquemas de bases de datos
- Credenciales de API y detalles de configuración
- Arquitectura de infraestructura
- Roadmaps de proyectos privados
- Configuraciones de seguridad

#### Síntomas

- Issue creado con flag inesperado `--repo anthropics/claude-code`
- Detalles de proyectos privados aparecen en los issues públicos de anthropics/claude-code
- Sin prompt de confirmación antes de crear issue en repositorio público
- Ocurre al pedirle a Claude que "cree un issue" mientras se está en un repositorio git local

#### Ejemplos de Creaciones Accidentales

Casos confirmados recientes (enero 2026):
- [#20792](https://github.com/anthropics/claude-code/issues/20792): "Deleted - created in wrong repo"
- [#16483](https://github.com/anthropics/claude-code/issues/16483), [#16476](https://github.com/anthropics/claude-code/issues/16476): "Claude OPENS ISSUES ON THE WRONG REPO"
- [#17899](https://github.com/anthropics/claude-code/issues/17899): "Claude Code suddenly decided to create issue in claude code repo"
- [#16464](https://github.com/anthropics/claude-code/issues/16464): "[Mistaken Post] Please delete"

Lista completa: [Buscar "wrong repo" OR "delete this"](https://github.com/anthropics/claude-code/issues?q=is%3Aissue+%22wrong+repo%22+OR+%22delete+this%22)

#### Causa Raíz (Hipótesis)

Claude Code puede confundir:
- **Feedback legítimo** sobre Claude Code en sí -> `anthropics/claude-code` (correcto)
- **Issues del proyecto del usuario** -> Repositorio actual (debería ser el predeterminado)

La herramienta parece tener hardcodeado o sobre-priorizar `anthropics/claude-code` como objetivo predeterminado.

#### Soluciones Temporales

**ANTES de crear cualquier issue de GitHub via Claude Code:**

1. **Siempre verifica el repositorio destino**:
   ```bash
   # Verificar repo actual
   git remote -v
   ```

2. **Especifica explícitamente el repositorio**:
   ```bash
   gh issue create --repo YOUR_USERNAME/YOUR_REPO --title "..." --body "..."
   ```

3. **Revisa el comando** antes de ejecutar:
   - Busca el flag `--repo anthropics/claude-code`
   - Si está presente y es incorrecto, aborta y especifica el repo correcto

4. **Usa aprobación manual** para todos los comandos `gh` en la configuración de Claude

5. **Nunca incluyas información sensible** en prompts de creación de issues hasta que se corrija el bug

#### Si Te Afectó

Si accidentalmente creaste un issue exponiendo información sensible:

1. **Contacta inmediatamente al Soporte de GitHub** para solicitar la eliminación del issue (no solo cerrarlo)
2. **Rota cualquier credencial expuesta** (API keys, contraseñas, tokens)
3. **Reporta a Anthropic** via [email de seguridad](mailto:security@anthropic.com) si es sensible en materia de seguridad
4. **Verifica fugas de datos**: Monitorea el uso de la información expuesta

#### Respuesta Oficial

Al 28 de enero de 2026: **El issue permanece abierto**, sin corrección oficial anunciada.

**Seguimiento**: [Issue #13797](https://github.com/anthropics/claude-code/issues/13797) (abierto desde el 12 de diciembre de 2025)

---

### 2. Consumo Excesivo de Tokens (Ene 2026 - Presente)

**Severidad**: **ALTO - IMPACTO EN COSTOS**
**Estado**: REPORTADO (Anthropic investigando)
**Issue**: [#16856](https://github.com/anthropics/claude-code/issues/16856)
**Primer Reporte**: 8 de enero de 2026
**Versiones Afectadas**: v2.1.1+ (reportado), puede afectar versiones anteriores

#### Problema

Múltiples usuarios reportan un **consumo de tokens 4x+ más rápido** comparado con versiones anteriores, causando:
- Rate limits alcanzados mucho más rápido de lo normal
- Los mismos flujos de trabajo consumiendo significativamente más tokens
- Aumentos inesperados de costos

#### Síntomas

Del Issue #16856:
> "Starting from today's morning with the updated to CC 2.1.1 - the usage is ridiculous. I am working on the same projects for months, same routines, same time. But today it hits 5h limits like 4+ times faster!"

Reportes comunes:
- Límites semanales agotados en 1-2 días (vs. 5-7 días normalmente)
- Sesiones alcanzando 90% de contexto después de 2-3 mensajes
- 4x-20x consumo de tokens para operaciones idénticas

#### Contexto

**Expiración del Bonus de Uso por Vacaciones**: Del 25 al 31 de diciembre de 2025, Anthropic duplicó los límites de uso como regalo navideño. Cuando los límites volvieron a la normalidad el 1 de enero de 2026, los usuarios experimentaron la percepción de "capacidad reducida".

Sin embargo, **los reportes persisten más allá de esta temporalidad**, sugiriendo un posible problema subyacente.

#### Respuesta de Anthropic

De [The Register](https://www.theregister.com/2026/01/05/claude_devs_usage_limits/) (5 de enero de 2026):
> "Anthropic stated it 'takes all such reports seriously but hasn't identified any flaw related to token usage' and indicated it had ruled out bugs in its inference stack."

**Estado**: **No confirmado oficialmente como bug** por Anthropic al 28 de enero de 2026.

#### Issues Relacionados

Más de 20 reportes encontrados (dic 2025 - ene 2026):
- [#17687](https://github.com/anthropics/claude-code/issues/17687): "Unexpectedly high token consumption rate since January 2026"
- [#16073](https://github.com/anthropics/claude-code/issues/16073): "[Critical] Claude Code Quality Degradation - Ignoring Instructions, Excessive Token Usage"
- [#17252](https://github.com/anthropics/claude-code/issues/17252): "Excessive token consumption rate in session usage tracking"
- [#13536](https://github.com/anthropics/claude-code/issues/13536): "Excessive token usage on new session initialization"

[Búsqueda completa](https://github.com/anthropics/claude-code/issues?q=is%3Aissue+excessive+token+created%3A2025-12-01..2026-01-28)

#### Soluciones Temporales

Mientras Anthropic investiga:

1. **Monitorea el uso de tokens activamente**:
   ```
   /context
   ```
   Revisa tokens usados vs. capacidad regularmente

2. **Usa sesiones más cortas**:
   - Reinicia sesiones cuando te acerques al 50-60% de contexto
   - Divide tareas complejas en múltiples sesiones

3. **Deshabilita auto-compact** (puede ayudar):
   ```bash
   claude config set autoCompaction false
   ```

4. **Reduce las herramientas MCP** si no las necesitas:
   - Revisa `~/.claude.json` (campo `"mcpServers"`)
   - Deshabilita servidores no utilizados

5. **Usa sub-agentes** para tareas aisladas:
   - Los sub-agentes tienen ventanas de contexto separadas
   - Usa la herramienta Task para operaciones complejas

6. **Rastrea tus patrones de uso**:
   - Compara antes/después de actualizaciones de versión
   - Documenta picos inusuales

#### Consejos de Investigación

Si experimentas consumo excesivo:

1. Anota tu **versión de Claude Code**: `claude --version`
2. **Compara versiones**: Prueba con una versión estable anterior si está disponible
3. **Documenta patrones**: ¿Qué operaciones disparan alto uso?
4. **Reporta con datos**: Incluye versión, tipo de operación, conteos de tokens en reportes de issues

---

## Problemas Históricos Resueltos

### Degradación de Calidad del Modelo (Ago-Sep 2025)

**Severidad**: **CRÍTICO**
**Estado**: **RESUELTO** (mediados de septiembre 2025)
**Línea temporal**: 25 de agosto - principios de septiembre 2025

#### Problema

Los usuarios reportaron que Claude Code producía:
- Resultados peores que versiones anteriores
- Errores de sintaxis inesperados
- Inserciones de caracteres inesperados (texto en tailandés/chino en respuestas en inglés)
- Fallos en tareas básicas
- Ediciones de código incorrectas

#### Causa Raíz

Anthropic identificó **tres bugs de infraestructura** (no degradación del modelo):

1. **Enrutamiento de Tráfico Incorrecto**: ~30% de las solicitudes de Claude Code enrutadas al tipo de servidor equivocado -> respuestas degradadas
2. **Corrupción de Salida**: Mala configuración desplegada el 25 de agosto causó errores en la generación de tokens
3. **Miscompilación XLA:TPU**: Optimización de rendimiento desencadenó bug latente del compilador que afectó la selección de tokens

#### Impacto en la Comunidad

- **Campaña masiva de cancelaciones** (ago-sep 2025)
- Teorías de la comunidad: degradación intencional del modelo (cuantización) para reducir costos
- El sentimiento en Reddit cayó significativamente

#### Respuesta de Anthropic

**Postmortem Oficial**: [A postmortem of three recent issues](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues) (17 de septiembre de 2025)

Cita clave:
> "We never reduce model quality due to demand, time of day, or server load. The problems our users reported were due to infrastructure bugs alone."

**Resolución**: Todos los bugs corregidos a mediados de septiembre de 2025.

---

## Estadísticas de Issues (al 28 de enero de 2026)

| Métrica | Cantidad | Fuente |
|---------|----------|--------|
| **Issues abiertos** | 5,702 | [GitHub API](https://github.com/anthropics/claude-code) |
| **Issues etiquetados "invalid"** | 527 | Búsqueda de GitHub Issues |
| **Issues "wrong repo" (confirmados)** | 17+ | Búsqueda manual ene 2026 |
| **Reportes de consumo de tokens (dic-ene)** | 20+ | Búsqueda de issues |
| **Releases activas** | 80+ | GitHub Releases |

---

## Cómo Rastrear Issues

### Verificar Issues Críticos Abiertos

```bash
# Issues con más reacciones (prioridad de la comunidad)
gh issue list --repo anthropics/claude-code --state open --sort reactions-+1 --limit 20

# Bugs críticos recientes
gh search issues --repo anthropics/claude-code "bug" "critical" --sort created --order desc --limit 10
```

### Monitorear Temas Específicos

- **Consumo de tokens**: [Buscar](https://github.com/anthropics/claude-code/issues?q=is%3Aissue+excessive+token)
- **Creaciones en repo equivocado**: [Buscar](https://github.com/anthropics/claude-code/issues?q=is%3Aissue+%22wrong+repo%22)
- **Calidad del modelo**: [Buscar](https://github.com/anthropics/claude-code/issues?q=is%3Aissue+quality+degradation)

### Canales Oficiales

- **GitHub Issues**: https://github.com/anthropics/claude-code/issues
- **Estado de Anthropic**: https://status.anthropic.com/
- **Blog de Ingeniería**: https://www.anthropic.com/engineering
- **Discord**: https://discord.gg/anthropic (solo por invitación, verifica el sitio web)

---

## Contribuir a Este Documento

Este documento rastrea **solo problemas verificados y de alto impacto**. Criterios de inclusión:

- **Verificado**: El issue existe en GitHub con múltiples reportes O reconocimiento oficial de Anthropic
- **Alto impacto**: Afecta seguridad, privacidad, costos o funcionalidad principal
- **Accionable**: Soluciones temporales o respuesta oficial disponibles

Para sugerir actualizaciones: Abre un issue en [claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/issues) con:
- Enlace al issue de GitHub
- Evidencia de impacto (múltiples reportes, respuesta oficial)
- Solución temporal sugerida si está disponible

---

**Descargo de responsabilidad**: Este documento es mantenido por la comunidad y no está afiliado con Anthropic. La información se proporciona tal cual. Siempre verifica el estado actual via canales oficiales antes de tomar decisiones.
