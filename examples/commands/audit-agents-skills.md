---
name: audit-agents-skills
description: Auditar la calidad de agents, skills y commands en un proyecto de Claude Code
argument-hint: "[path] [--fix] [--verbose]"
---

# Auditoría de Calidad de Agents/Skills/Commands

Auditoría integral de calidad para agents, skills y commands de Claude Code. Puntúa cada archivo con criterios ponderados y asigna una calificación de preparación para producción.

## Argumentos

- `[path]` - Directorio a auditar (por defecto: `.claude/` del proyecto actual)
- `--fix` - Generar sugerencias de corrección para los criterios que no se cumplen
- `--verbose` - Mostrar detalles de todos los criterios (no solo los que fallan)

## Uso

```bash
/audit-agents-skills              # Auditar proyecto actual
/audit-agents-skills --fix        # Auditar + sugerencias de corrección
/audit-agents-skills ~/other-repo # Auditar otro proyecto
/audit-agents-skills --verbose    # Detalles completos de todos los criterios
```

---

## Fase 1: Descubrimiento

**Objetivo**: Localizar y clasificar todos los agents, skills y commands

### Pasos

1. **Escanear directorios**:
   ```
   .claude/agents/
   .claude/skills/
   .claude/commands/
   examples/agents/      (si existe)
   examples/skills/      (si existe)
   examples/commands/    (si existe)
   ```

2. **Clasificar archivos**:
   - **Agent**: Archivo en el directorio `agents/` con frontmatter YAML que contiene el campo `tools:`
   - **Skill**: Archivo en el directorio `skills/` O tiene nombre `SKILL.md` O frontmatter con campo `allowed-tools:`
   - **Command**: Archivo en el directorio `commands/` con frontmatter que contiene `name:` y `description:`

3. **Mostrar resumen**:
   ```
   Found: X agents, Y skills, Z commands
   ```

---

## Fase 2: Auditar Archivos Individuales

Cada tipo de archivo se puntúa con **criterios ponderados**. Puntajes máximos:
- **Agents**: 32 puntos
- **Skills**: 32 puntos
- **Commands**: 20 puntos

### Agents (32 puntos máx.)

#### Identidad (peso: 3x) - 12 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| Campo `name` claro | 3 | El frontmatter YAML tiene campo `name:` que es descriptivo (no genérico como "agent1") |
| `description` con disparadores | 3 | La descripción contiene palabras clave "when", "use" o "trigger" que indican contexto de activación |
| `model` especificado | 3 | El frontmatter tiene campo `model:` (sonnet/haiku/opus) |
| `tools` restringidos apropiadamente | 3 | La lista de tools no incluye Bash a menos que esté justificado, o incluye explicación para tools riesgosos |

**Justificación**: La identidad determina la **descubribilidad** y **activación**. Si los usuarios no pueden localizar o invocar al agent, la calidad posterior es irrelevante.

#### Calidad del Prompt (peso: 2x) - 8 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| Rol definido | 2 | Contiene declaración "You are" o "Your role" definiendo la persona del agent |
| Formato de salida especificado | 2 | Tiene sección titulada "Output", "Format" o "Deliverables" especificando la estructura esperada |
| Alcance/límites definidos | 2 | Tiene sección definiendo alcance, disparadores o cuándo NO usar el agent |
| Medidas anti-alucinación | 2 | Contiene palabras clave: "verify", "cite", "source", "evidence", o advertencias contra alucinación |

**Justificación**: La calidad del prompt determina la **confiabilidad** y **precisión** de las respuestas del agent.

#### Validación (peso: 1x) - 4 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| 3+ ejemplos de uso | 1 | Tiene sección "Examples", "Usage" o "Scenarios" con al menos 3 ejemplos distintos |
| Casos límite documentados | 1 | Menciona escenarios de "edge case", "error", "failure" o "limitation" |
| Integración documentada | 1 | Hace referencia a otros agents, skills o tools con los que trabaja |
| Manejo de errores descrito | 1 | Menciona "fallback", "recovery", "error handling" o modos de falla |

**Justificación**: La validación asegura la **robustez** a través de escenarios de prueba integrales.

#### Diseño (peso: 2x) - 8 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| Responsabilidad única | 2 | Tamaño del archivo <5000 tokens Y la descripción es enfocada (no "general purpose" ni múltiples verbos) |
| Sin duplicación | 2 | La descripción no se superpone significativamente con otros agents (verificación de similitud de palabras clave >50%) |
| Componible (referencias a skills) | 2 | Hace referencia a skills u otros agents que puede invocar, mostrando modularidad |
| Presupuesto de tokens razonable | 2 | Tamaño del archivo <8000 tokens (evita inflación de contexto) |

**Justificación**: Los patrones de diseño determinan la **mantenibilidad** y **escalabilidad** de la arquitectura de agents.

---

### Skills (32 puntos máx.)

#### Estructura (peso: 3x) - 12 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| SKILL.md o frontmatter válido | 3 | Archivo nombrado `SKILL.md` O tiene frontmatter YAML con campo `name:` |
| `name` válido | 3 | El nombre es en minúsculas, 1-64 caracteres, coincide con el patrón `[a-z0-9-]+` (sin espacios/caracteres especiales) |
| `description` no vacía | 3 | El campo description existe y tiene >20 caracteres |
| `allowed-tools` especificado | 3 | El frontmatter tiene campo `allowed-tools:` listando permisos de tools |

**Justificación**: El cumplimiento de estructura asegura la **compatibilidad con las especificaciones** del runtime de Claude Code.

#### Contenido (peso: 2x) - 8 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| Metodología/flujo de trabajo descrito | 2 | Tiene sección titulada "Methodology", "Workflow", "Process" o pasos numerados |
| Formato de salida especificado | 2 | Tiene sección especificando el formato del entregable (Markdown, JSON, estructura del reporte) |
| Ejemplos proporcionados | 2 | Tiene sección "Examples", "Usage" o "Scenarios" con instancias concretas |
| Checklists incluidos | 2 | Contiene sintaxis de checkbox Markdown `- [ ]` o `- [x]` para elementos accionables |

**Justificación**: La riqueza del contenido determina la **usabilidad** y **curva de aprendizaje**.

#### Técnico (peso: 1x) - 4 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| Scripts tienen manejo de errores | 1 | Si existen scripts incluidos, contienen patrones `set -e`, `trap` o `|| exit` |
| Sin rutas hardcodeadas | 1 | Sin rutas absolutas como `/Users/`, `/home/`, `C:\` en código o instrucciones |
| Sin secretos | 1 | Sin palabras clave: "password", "secret", "token", "api_key", "credentials" en texto plano |
| Dependencias documentadas | 1 | Si se requieren herramientas externas, tiene sección "Requirements", "Dependencies" o "Prerequisites" |

**Justificación**: La higiene técnica previene **problemas de portabilidad** y **riesgos de seguridad**.

#### Diseño (peso: 2x) - 8 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| Responsabilidad única | 2 | La descripción se enfoca en un dominio (no "general" ni multi-propósito) |
| Disparadores claros | 2 | Tiene sección definiendo "When to use", "Triggers" o "Activation criteria" |
| Sin superposición con otros skills | 2 | La descripción no duplica >50% de las palabras clave de otros skills en el proyecto |
| Portable | 2 | Sin extensiones específicas de Claude Code que rompan la portabilidad (verificar APIs personalizadas) |

**Justificación**: El diseño determina la **encontrabilidad** y **mantenibilidad** entre proyectos.

---

### Commands (20 puntos máx.)

#### Estructura (peso: 3x) - 12 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| Frontmatter válido | 3 | Tiene frontmatter YAML con ambos campos `name:` y `description:` |
| `argument-hint` si acepta args | 3 | Si la variable `$ARGUMENTS` se usa en el cuerpo, el frontmatter tiene campo `argument-hint:` |
| Flujo de trabajo paso a paso | 3 | El cuerpo contiene secciones numeradas (1., 2., 3.) o estructura de fases clara |
| Ejemplos de uso | 3 | Tiene sección titulada "Usage", "Examples" o muestra patrones de invocación |

**Justificación**: La estructura determina la **usabilidad** y **facilidad de aprendizaje** para los usuarios del command.

#### Calidad (peso: 2x) - 8 puntos

| Criterio | Puntos | Detección |
|----------|--------|-----------|
| Manejo de errores | 2 | Menciona "error", "failure", "fallback" o rutas condicionales para fallas |
| Formato de salida definido | 2 | Especifica qué produce el command (reporte, archivo, resumen) y su estructura |
| Puertas de validación | 2 | Contiene puntos de control, pasos de verificación o verificaciones "before proceeding" |
| Argumentos parseados correctamente | 2 | Si acepta args, muestra cómo parsear/validar `$ARGUMENTS` (valores por defecto, validación) |

**Justificación**: La calidad determina la **confiabilidad** y **preparación para producción**.

---

## Fase 3: Puntuación

### Puntaje Individual por Archivo

```
Score = (Points Obtained / Max Points) × 100
```

**Ejemplo**: Un agent obtiene 26/32 puntos → puntaje de 81%

### Asignación de Calificación

| Calificación | Rango de Puntaje | Estado |
|--------------|-------------------|--------|
| A | 90-100% | Listo para producción ✅ |
| B | 80-89% | Bueno (umbral de producción) ⚠️ |
| C | 70-79% | Necesita mejoras 🔧 |
| D | 60-69% | Brechas significativas ⚠️ |
| F | <60% | Problemas críticos ❌ |

**Umbral de Producción**: 80% (Calificación B o superior)

### Puntaje General del Proyecto

Promedio ponderado por tipo de archivo:
```
Overall = (Σ Agent Scores × Agent Count + Σ Skill Scores × Skill Count + Σ Command Scores × Command Count) / Total Files
```

---

## Fase 4: Generación del Reporte

### Estructura del Reporte

```markdown
# Audit: Agents/Skills/Commands

**Project**: {path}
**Date**: {date}
**Overall Score**: {score}% ({grade})
**Files Audited**: {total} ({n} agents, {n} skills, {n} commands)
**Production Ready**: {count} files ({percentage}%)

---

## Summary

| Type | Files | Avg Score | Grade | Production Ready |
|------|-------|-----------|-------|------------------|
| Agents | X | Y% | Z | N/X (%) |
| Skills | X | Y% | Z | N/X (%) |
| Commands | X | Y% | Z | N/X (%) |

---

## Individual Scores

| File | Type | Score | Grade | Top Issues |
|------|------|-------|-------|------------|
| agent-name.md | Agent | 85% | B | Missing anti-hallucination measures, no edge cases |
| skill-name/ | Skill | 72% | C | Hardcoded paths, no error handling |
| command.md | Command | 95% | A | None |

---

## Top Issues (Across All Files)

1. **Falta manejo de errores** (8 archivos afectados)
   - Impacto: Fallas en tiempo de ejecución no manejadas
   - Corrección: Agregar secciones de manejo de errores, estrategias de fallback

2. **Rutas hardcodeadas** (5 archivos afectados)
   - Impacto: Portabilidad rota entre sistemas
   - Corrección: Usar rutas relativas o variables de entorno

3. **Sin ejemplos de uso** (4 archivos afectados)
   - Impacto: Poca facilidad de aprendizaje, invocación poco clara
   - Corrección: Agregar sección "Examples" con 3+ escenarios

---

## Desglose Detallado

<details>
<summary>agent-name.md (Agent, 85%, Grade B)</summary>

### Puntajes por Categoría

| Categoría | Puntos | Máx | Aprobado |
|-----------|--------|-----|----------|
| Identity | 12 | 12 | ✅ |
| Prompt Quality | 6 | 8 | ⚠️ |
| Validation | 2 | 4 | ❌ |
| Design | 6 | 8 | ⚠️ |

### Criterios No Cumplidos

- ❌ **Medidas anti-alucinación** (2 pts): No se encontraron palabras clave para verificación de fuentes
- ❌ **Casos límite documentados** (1 pt): No se mencionan escenarios de falla
- ❌ **Integración documentada** (1 pt): No hay referencias a otros agents/skills

### Recomendaciones

1. Agregar sección "Source Verification" que requiera citar afirmaciones
2. Documentar casos límite: fallas de API, escenarios de timeout, entrada inválida
3. Listar skills/agents compatibles para patrones de composición

</details>

---

## Recomendaciones (Priorizadas)

### Alta Prioridad (Crítico para producción)

1. **Agregar manejo de errores a 8 archivos**
   - Archivos: [lista]
   - Acción: Agregar secciones de manejo de errores, definir comportamientos de fallback

2. **Eliminar rutas hardcodeadas de 5 archivos**
   - Archivos: [lista]
   - Acción: Reemplazar con `$HOME`, rutas relativas o variables de entorno

### Prioridad Media (Mejora la calidad)

3. **Agregar ejemplos de uso a 4 archivos**
   - Archivos: [lista]
   - Acción: Crear sección "Examples" con 3+ escenarios

4. **Definir formatos de salida en 3 archivos**
   - Archivos: [lista]
   - Acción: Especificar estructura del entregable (Markdown/JSON/reporte)

### Baja Prioridad (Pulido)

5. **Agregar documentación de integración a 2 archivos**
   - Archivos: [lista]
   - Acción: Listar agents/skills compatibles para composición

---

## Próximos Pasos

1. Revisar fallas: Enfocarse primero en archivos con calificación D/F
2. Ejecutar con `--fix` para sugerencias automatizadas
3. Re-auditar después de las mejoras para rastrear el progreso
4. Apuntar a 80%+ (Calificación B) en todos los archivos para estar listos para producción
```

---

## Fase 5: Modo de Corrección (Opcional)

**Disparador**: flag `--fix`

Para cada criterio que no se cumple, generar una sugerencia de corrección específica:

### Ejemplo de Sugerencias de Corrección

**Archivo**: `agent-name.md`
**Problema**: Faltan medidas anti-alucinación (2 pts perdidos)

**Corrección Sugerida**:
```markdown
Agregar esta sección después de la sección "Methodology":

## Source Verification

- Always cite sources for factual claims
- Use phrases like "According to [source]..." or "Based on [documentation]..."
- If uncertain, explicitly state "I don't have verified information on..."
- Never invent statistics, version numbers, or API details
```

**Archivo**: `skill-debugging/scripts/analyze.sh`
**Problema**: Sin manejo de errores (1 pt perdido)

**Corrección Sugerida**:
```bash
Agregar al inicio del script:

set -e  # Exit on error
trap 'echo "Error on line $LINENO"' ERR

# Reemplazar comandos riesgosos:
curl https://api.example.com        # ❌ Sin verificación de error
curl https://api.example.com || {   # ✅ Error manejado
    echo "API call failed"
    exit 1
}
```

---

## Modo Verbose (Opcional)

**Disparador**: flag `--verbose`

Por defecto, el reporte muestra solo los **criterios que fallan**. El modo verbose muestra **todos los criterios** con estado de aprobación/falla:

```markdown
### Todos los Criterios (Verbose)

| Criterio | Estado | Puntos | Notas |
|----------|--------|--------|-------|
| Clear name | ✅ Pass | 3/3 | Name is "debugging-specialist" (descriptive) |
| Description with triggers | ✅ Pass | 3/3 | Contains "Use when debugging..." |
| Model specified | ❌ Fail | 0/3 | No `model:` field in frontmatter |
| Tools restricted | ⚠️ Partial | 2/3 | Includes Bash but no justification |
| ... | ... | ... | ... |
```

---

## Contexto de la Industria

**Fuente**: LangChain Agent Report 2026 (verificado)

**Estadísticas Clave**:
- El 29.5% de las organizaciones despliegan agents sin evaluación sistemática
- El 18% cita "bugs de agents" como su principal desafío
- Solo el 12% usa verificaciones de calidad automatizadas

**Implicación**: Esta auditoría aborda una **brecha real de la industria**. La mayoría de los equipos despliegan agents/skills sin validación, lo que lleva a problemas en producción. El umbral de 80% (Calificación B) se alinea con las mejores prácticas de la industria para preparación en producción.

**Comparación**: Los checklists manuales (como el Agent Validation Checklist de la Guía en la línea 4921) son completos pero propensos a errores. La puntuación automatizada reduce el error humano y proporciona métricas cuantitativas para rastrear mejoras a lo largo del tiempo.

---

## Relacionado

- **Agent Validation Checklist** (guía línea 4921): Checklist manual de 16 criterios
- **Skill Validation** (guía línea 5491): Documentación de cumplimiento de especificaciones
- **Ejemplos**: `examples/agents/`, `examples/skills/`, `examples/commands/`
- **Auditoría Avanzada**: Usa el skill `audit-agents-skills` (ver `examples/skills/`) para análisis comparativo vs templates

---

## Notas de Implementación

### Patrones de Detección

**Parsing de Frontmatter**:
```python
import re
yaml_match = re.search(r'^---\n(.*?)\n---', content, re.DOTALL)
if yaml_match:
    import yaml
    frontmatter = yaml.safe_load(yaml_match.group(1))
```

**Detección de Palabras Clave** (sin distinción de mayúsculas/minúsculas):
```python
has_trigger = any(word in description.lower() for word in ['when', 'use', 'trigger'])
```

**Conteo de Tokens** (aproximado):
```python
tokens = len(content.split()) * 1.3  # Rough estimate: 1 token ≈ 0.75 words
```

### Detección de Superposición

Comparar descripciones usando similitud de Jaccard:
```python
def jaccard_similarity(desc1, desc2):
    words1 = set(desc1.lower().split())
    words2 = set(desc2.lower().split())
    intersection = words1 & words2
    union = words1 | words2
    return len(intersection) / len(union) if union else 0

# Flag if similarity > 0.5 (50% keyword overlap)
```

### Codificación de Color por Calificación (Salida de Terminal)

```python
COLORS = {
    'A': '\033[92m',  # Green
    'B': '\033[93m',  # Yellow
    'C': '\033[93m',  # Yellow
    'D': '\033[91m',  # Red
    'F': '\033[91m'   # Red
}
```

---

**Comando listo para usar**: `/audit-agents-skills`
