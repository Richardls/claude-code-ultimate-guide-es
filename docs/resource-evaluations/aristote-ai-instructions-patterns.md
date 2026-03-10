# Evaluación de Recurso: Méthode Aristote -- patrones ai-instructions

**Fuente**: Proyecto interno -- `/Users/florianbruniaux/Sites/MethodeAristote/app/doc/guides/ai-instructions/`
**Autor**: Florian Bruniaux (mismo autor de esta guía)
**Fecha de análisis**: 2026-02-22
**Puntuación**: 4/5

---

## Resumen

Patrones de producción de la plataforma EdTech Méthode Aristote (5 desarrolladores, Claude Code + Cursor + Codex). El directorio ai-instructions contiene 24 archivos que documentan flujos de trabajo del equipo, sistemas de memoria, configuraciones específicas por herramienta y políticas de gobernanza. Varios patrones eran novedosos o estaban mejor documentados que lo que existía en la guía.

---

## Grilla de Puntuación

| Criterio | Puntuación | Notas |
|-----------|-------|-------|
| **Novedad** | 3/5 | Profile assembly + claude-mem ya en la guía; política de divulgación es nueva |
| **Credibilidad del autor** | 5/5 | Mismo autor, datos de producción de equipo real |
| **Accionabilidad** | 5/5 | Configuraciones concretas, resultados medidos, templates copiables |
| **Precisión** | 5/5 | Verificado contra el código fuente real |
| **Profundidad** | 4/5 | Mediciones de costos, decisiones arquitectónicas, modos de fallo |

**General: 4/5**

---

## Ya Documentado (no se requiere acción)

| Patrón | Ubicación en la guía |
|---------|---------------|
| Ensamblaje de módulos basado en perfiles | Sección 3.5 (completa) |
| Fundamentos de claude-mem | ~línea 9140 |
| Cascada de búsqueda (grepai → Serena → Context7 → Perplexity) | ~línea 9308 |

---

## Brechas Identificadas y Corregidas

### 1. Política de Divulgación de Código IA
**Brecha**: Sin patrón de gobernanza de equipo para la visibilidad del código generado por IA.
**Corrección**: Se agregó la sección "AI Code Disclosure Policy" al final de la Sección 3.5.
**Contenido**: Umbral de >10 líneas, template de PR, enforcement graduado por nivel, advertencia de anti-patrón.

### 2. claude-mem con Gemini (optimización de costos)
**Brecha**: La guía decía "resumen por IA vía Claude" -- omitía la alternativa de Gemini 2.5 Flash ($14/mes vs $102 Haiku, -86%).
**Corrección**: Se agregó el bloque "Cost optimization -- use Gemini instead of Claude" en la sección de claude-mem.
**Fuente de datos**: `claude-mem-analysis-corrected.md` (553 sesiones, ~400/mes, costos medidos).

### 3. Coexistencia de hooks de claude-mem
**Brecha**: Las instrucciones de instalación no advertían sobre el riesgo de sobreescritura del array de hooks.
**Corrección**: Se agregó "Critical installation gotcha -- hooks coexistence" con ejemplos JSON de antes/después.
**Fuente**: `claude-mem-install-prompt.md` (6 hooks existentes, checklist de preservación explícita).

### 4. claude-mem fail-open (v9.1.0+)
**Brecha**: Sin mención del comportamiento de confiabilidad cuando el worker está caído.
**Corrección**: Se agregó el bloque "Reliability: fail-open architecture" con instrucciones de reinicio.

---

## Lo que No se Integró

- Arquitectura específica de Aristote (3 capas Router/Service/Repository) -- demasiado específico del proyecto
- Patrón SSE en tiempo real -- demasiado específico del dominio
- Detalles de SonarQube MCP -- ya existe en los ejemplos
- Patrón multi-entorno .env.* -- valor marginal, solo nivel de tips
- Perfiles específicos del equipo (florian.yaml, nico.yaml) -- no generalizables

---

## Atribución

Fuente interna -- proyecto Méthode Aristote (`/app/doc/guides/ai-instructions/`). Mismo autor que la guía. Análisis realizado el 2026-02-22.
