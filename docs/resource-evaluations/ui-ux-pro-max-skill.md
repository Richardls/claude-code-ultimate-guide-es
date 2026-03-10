# Evaluación de recurso: UI UX Pro Max Skill

**Fecha**: 2026-02-23
**Evaluador**: Claude Code (Sonnet 4.6) + challenge del agente technical-writer
**Puntuación**: 4/5

---

## Recurso

| Campo | Valor |
|-------|-------|
| **URL** | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill |
| **Sitio** | https://ui-ux-pro-max-skill.nextlevelbuilder.io/ |
| **Autor** | Organización "nextlevelbuilder" (anónima) |
| **Licencia** | MIT |
| **Versión** | v2.2.1 (26 ene 2026) |
| **Creado** | 30 nov 2025 |
| **Stars** | 33,658 (verificadas vía gh CLI) |
| **Forks** | 3,327 (verificados vía gh CLI) |

---

## Resumen

Skill multiplataforma (15 asistentes de IA) que proporciona un motor de design intelligence para Claude Code y sus equivalentes. Engine Python offline (BM25 sobre JSON de reglas locales). Feature principal v2.0: Design System Generator → genera MASTER.md + pages/ overrides.

**Contenido**: 67 estilos UI, 96 paletas de colores, 57 tipografías, 25 charts, 99 UX guidelines, 100 reglas de industria.

---

## Resultados del Fact-Check

| Afirmación | Estado | Fuente |
|------------|--------|--------|
| 33,658 stars | ✅ Verificado | `gh api repos/nextlevelbuilder/ui-ux-pro-max-skill` |
| 3,327 forks | ✅ Verificado | gh CLI |
| Creado 30 nov 2025 | ✅ Verificado | `created_at` gh CLI |
| Actualizado 23 feb 2026 | ✅ Verificado | `updated_at` gh CLI |
| Sitio HTTP 200 | ✅ Verificado | `curl -s -o /dev/null -w "%{http_code}"` |
| v2.2.1 latest | ✅ Verificado | Perplexity + página de releases |
| 67 estilos | ⚠️ Afirmación del README | No contados individualmente |
| 96 paletas | ⚠️ Afirmación del README | No contadas individualmente |
| Python 80.6%, TS 18% | ✅ Verificado | Barra de lenguajes de GitHub |
| Engine BM25 | ✅ Verificado | README técnico |
| Autor identificado | ⚠️ Org anónima | "nextlevelbuilder", ningún individuo nombrado |

---

## Análisis de brechas

| Aspecto | Este recurso | Guía (antes de integración) |
|---------|-------------|---------------------------|
| Skill especializado de diseño UI/UX | ✅ Líder del mercado | ❌ Ausente |
| Design System Generator | ✅ Feature principal | ❌ Ausente |
| Multiplataforma IA (15 herramientas) | ✅ Cubierto | ⚠️ Parcial |
| Sección de community skills | ✅ Ejemplo mayor | ✅ Otras entradas presentes |

---

## Challenge (agente technical-writer)

El agente desafió la puntuación y el plan con estos argumentos:

1. **Ubicación**: La Sección 5 "Skills" puede inducir a error — no es un skill nativo de Claude Code sino una herramienta externa con CLI Python. Reconocido en la documentación (subsección dedicada "Community Skill Repositories", no en la mecánica de creación de skills).

2. **Puntuación ajustada inicial**: 2.75/5 propuesto por el agente (antes de verificación de stars). Post-verificación, 4/5 mantenido porque la tracción orgánica fue confirmada.

3. **Seguridad**: Nota `npm install -g` insuficiente → enriquecida en la documentación final con alternativa git clone e instrucciones de auditoría.

4. **Protocolo de prueba recomendado** (no ejecutado antes de la integración):
   - Curva de star history (star-history.com) → verificar organicidad
   - `npm view uipro-cli scripts` → buscar preinstall/postinstall sospechoso
   - Clone + lectura `search.py` head → verificar ausencia de peticiones de red en runtime
   - Probar Design System Generator en entorno aislado

---

## Decisión

| Campo | Valor |
|-------|-------|
| **Puntuación** | 4/5 |
| **Acción** | Integrado en `guide/ultimate-guide.md §5.5` |
| **Ubicación** | Sección 5.5 Community Skill Repositories — "Design Intelligence: UI UX Pro Max" |
| **Confianza** | Alta (tracción verificada) / Media (afirmaciones funcionales no auditadas) |
| **Pruebas pendientes** | Curva de star history, auditoría npm, revisión de search.py |

---

## Referencias

- Búsquedas Perplexity: mención en jimmysong.io, listado en mcpmarket.com, tutorial de YouTube (feb 2026), repo de benchmark hylarucoder
- Verificación gh CLI: stars, forks, fechas
- README v2.0: Workflow del Design System Generator documentado
- Challenge del agente technical-writer: sesión 2026-02-23
