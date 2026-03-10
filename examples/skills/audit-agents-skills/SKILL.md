---
name: audit-agents-skills
description: Auditoría integral de calidad para agentes, skills y comandos de Claude Code con análisis comparativo
allowed-tools: Read, Grep, Glob, Bash, Write
context: inherit
agent: specialist
version: 1.0.0
tags: [quality, audit, agents, skills, validation, production-readiness]
---

# Auditar Agentes/Skills/Comandos (Skill Avanzado)

Sistema integral de auditoría de calidad para agentes, skills y comandos de Claude Code. Proporciona puntuación cuantitativa, análisis comparativo y calificación de preparación para producción basada en las mejores prácticas de la industria.

## Propósito

**Problema**: La validación manual de agentes/skills es propensa a errores e inconsistente. Según el LangChain Agent Report 2026, el 29.5% de las organizaciones despliegan agentes sin evaluación sistemática, lo que genera "bugs de agentes" como el principal desafío (18% de los equipos).

**Solución**: Puntuación de calidad automatizada a través de 16 criterios ponderados con umbrales de preparación para producción (80% = Grado B mínimo para despliegue en producción).

**Características Clave**:
- Puntuación cuantitativa (32 puntos para agentes/skills, 20 para comandos)
- Criterios ponderados (Identidad 3x, Prompt 2x, Validación 1x, Diseño 2x)
- Calificación de preparación para producción (escala A-F con umbral del 80%)
- Análisis comparativo vs plantillas de referencia
- Doble salida JSON/Markdown para integración programática
- Sugerencias de corrección para criterios que fallan

---

## Modos

| Modo | Uso | Salida |
|------|-------|--------|
| **Auditoría Rápida** | Solo los 5 criterios críticos principales | Aprobado/reprobado rápido (3-5 min para 20 archivos) |
| **Auditoría Completa** | Los 16 criterios por archivo | Puntuaciones detalladas + recomendaciones (10-15 min) |
| **Comparativo** | Completa + benchmark vs plantillas | Análisis + identificación de brechas (15-20 min) |

**Por defecto**: Auditoría Completa (recomendada para la primera ejecución)

---

## Metodología

### ¿Por Qué Estos Criterios?

El framework de 16 criterios se deriva de:
1. **Buenas Prácticas de Claude Code** (Ultimate Guide línea 4921: Checklist de Validación de Agentes)
2. **Datos de la Industria** (LangChain Agent Report 2026: brechas de evaluación)
3. **Fallos en Producción** (Retroalimentación de la comunidad sobre rutas hardcodeadas, manejo de errores faltante)
4. **Patrones de Composición** (Los skills deberían referenciar otros skills, los agentes deberían ser modulares)

### Filosofía de Puntuación

**Justificación de los Pesos**:
- **Identidad (3x)**: Si los usuarios no pueden encontrar/invocar al agente, la calidad es irrelevante (descubribilidad > calidad)
- **Prompt (2x)**: Determina la confiabilidad y precisión de las salidas
- **Validación (1x)**: Mejora la robustez pero es secundaria a la funcionalidad principal
- **Diseño (2x)**: Impacta la mantenibilidad y escalabilidad a largo plazo

**Estándares de Calificación**:
- **A (90-100%)**: Listo para producción, riesgo mínimo
- **B (80-89%)**: Bueno, cumple el umbral de producción
- **C (70-79%)**: Necesita mejoras antes de producción
- **D (60-69%)**: Brechas significativas, no listo para producción
- **F (<60%)**: Problemas críticos, requiere refactorización mayor

**Alineación con la Industria**: El umbral del 80% se alinea con las mejores prácticas de ingeniería de software para despliegue en producción (ej. cobertura de código >80%, tasas de aprobación de escaneos de seguridad).

---

## Flujo de Trabajo

### Fase 1: Descubrimiento

1. **Escanear directorios**:
   ```
   .claude/agents/
   .claude/skills/
   .claude/commands/
   examples/agents/      (si existe)
   examples/skills/      (si existe)
   examples/commands/    (si existe)
   ```

2. **Clasificar archivos** por tipo (agente/skill/comando)

3. **Cargar plantillas de referencia** (para modo Comparativo):
   ```
   guide/examples/agents/     (archivos de benchmark)
   guide/examples/skills/     (archivos de benchmark)
   guide/examples/commands/   (archivos de benchmark)
   ```

### Fase 2: Motor de Puntuación

Cargar criterios de puntuación desde `scoring/criteria.yaml`:

```yaml
agents:
  max_points: 32
  categories:
    identity:
      weight: 3
      criteria:
        - id: A1.1
          name: "Clear name"
          points: 3
          detection: "frontmatter.name exists and is descriptive"
        # ... (16 criterios en total)
```

Para cada archivo:
1. Parsear frontmatter (YAML)
2. Extraer secciones de contenido
3. Ejecutar patrones de detección (regex, búsqueda de palabras clave)
4. Calcular puntuación: `(points / max_points) × 100`
5. Asignar calificación (A-F)

### Fase 3: Análisis Comparativo (Solo Modo Comparativo)

Para cada archivo del proyecto:
1. Encontrar la plantilla más similar (por similitud de descripción)
2. Comparar puntuaciones por criterio
3. Identificar brechas: `template_score - project_score`
4. Señalar brechas significativas (>10 puntos de diferencia)

**Ejemplo**:
```
Archivo del proyecto: .claude/agents/debugging-specialist.md (Puntuación: 78%, Grado C)
Plantilla más cercana: examples/agents/debugging-specialist.md (Puntuación: 94%, Grado A)

Brechas:
- Medidas anti-alucinación: -2 puntos (la plantilla las tiene, el proyecto no)
- Casos límite documentados: -1 punto (la plantilla tiene 5 ejemplos, el proyecto tiene 1)
- Integración documentada: -1 punto (la plantilla referencia 3 skills, el proyecto ninguno)

Brecha total: 16 puntos (explica la diferencia C vs A)
```

### Fase 4: Generación de Reportes

**Reporte Markdown** (`audit-report.md`):
- Tabla resumen (general + por tipo)
- Puntuaciones individuales con principales problemas
- Desglose detallado por archivo (colapsable)
- Recomendaciones priorizadas

**Salida JSON** (`audit-report.json`):
```json
{
  "metadata": {
    "project_path": "/path/to/project",
    "audit_date": "2026-02-07",
    "mode": "full",
    "version": "1.0.0"
  },
  "summary": {
    "overall_score": 82.5,
    "overall_grade": "B",
    "total_files": 15,
    "production_ready_count": 10,
    "production_ready_percentage": 66.7
  },
  "by_type": {
    "agents": { "count": 5, "avg_score": 85.2, "grade": "B" },
    "skills": { "count": 8, "avg_score": 78.9, "grade": "C" },
    "commands": { "count": 2, "avg_score": 92.0, "grade": "A" }
  },
  "files": [
    {
      "path": ".claude/agents/debugging-specialist.md",
      "type": "agent",
      "score": 78.1,
      "grade": "C",
      "points_obtained": 25,
      "points_max": 32,
      "failed_criteria": [
        {
          "id": "A2.4",
          "name": "Anti-hallucination measures",
          "points_lost": 2,
          "recommendation": "Add section on source verification"
        }
      ]
    }
  ],
  "top_issues": [
    {
      "issue": "Missing error handling",
      "affected_files": 8,
      "impact": "Runtime failures unhandled",
      "priority": "high"
    }
  ]
}
```

### Fase 5: Sugerencias de Corrección (Opcional)

Para cada criterio que falla, generar una **corrección accionable**:

```markdown
### Archivo: .claude/agents/debugging-specialist.md
**Problema**: Faltan medidas anti-alucinación (2 puntos perdidos)

**Corrección**:
Agrega esta sección después de "Metodología":

## Verificación de Fuentes

- Siempre cita fuentes para afirmaciones técnicas
- Usa frases: "Según [documentación]...", "Basado en [salida de herramienta]..."
- Si hay incertidumbre, indica: "No tengo información verificada sobre..."
- Nunca inventes: estadísticas, números de versión, firmas de API, stack traces

**Detección**: Buscar palabras clave: "verificar", "citar", "fuente", "evidencia"
```

---

## Criterios de Puntuación

Consulta `scoring/criteria.yaml` para las definiciones completas. Resumen:

### Agentes (32 puntos máx.)

| Categoría | Peso | Cantidad de Criterios | Puntos Máx. |
|----------|--------|----------------|------------|
| Identidad | 3x | 4 | 12 |
| Calidad del Prompt | 2x | 4 | 8 |
| Validación | 1x | 4 | 4 |
| Diseño | 2x | 4 | 8 |

**Criterios Clave**:
- Nombre claro (3 pts): No genérico como "agent1"
- Descripción con disparadores (3 pts): Contiene "cuándo"/"usar"
- Rol definido (2 pts): Declaración "Eres..."
- 3+ ejemplos (1 pt): Escenarios de uso documentados
- Responsabilidad única (2 pts): Enfocado, no "propósito general"

### Skills (32 puntos máx.)

| Categoría | Peso | Cantidad de Criterios | Puntos Máx. |
|----------|--------|----------------|------------|
| Estructura | 3x | 4 | 12 |
| Contenido | 2x | 4 | 8 |
| Técnico | 1x | 4 | 4 |
| Diseño | 2x | 4 | 8 |

**Criterios Clave**:
- SKILL.md válido (3 pts): Nomenclatura correcta
- Nombre válido (3 pts): Minúsculas, 1-64 caracteres, sin espacios
- Metodología descrita (2 pts): Existe sección de flujo de trabajo
- Sin rutas hardcodeadas (1 pt): Sin `/Users/`, `/home/`
- Disparadores claros (2 pts): Sección "Cuándo usar"

### Comandos (20 puntos máx.)

| Categoría | Peso | Cantidad de Criterios | Puntos Máx. |
|----------|--------|----------------|------------|
| Estructura | 3x | 4 | 12 |
| Calidad | 2x | 4 | 8 |

**Criterios Clave**:
- Frontmatter válido (3 pts): name + description
- Pista de argumentos (3 pts): Si usa `$ARGUMENTS`
- Flujo de trabajo paso a paso (3 pts): Secciones numeradas
- Manejo de errores (2 pts): Menciona modos de fallo

---

## Patrones de Detección

### Parseo de Frontmatter

```python
import yaml
import re

def parse_frontmatter(content):
    match = re.search(r'^---\n(.*?)\n---', content, re.DOTALL)
    if match:
        return yaml.safe_load(match.group(1))
    return None
```

### Detección de Palabras Clave

```python
def has_keywords(text, keywords):
    text_lower = text.lower()
    return any(kw in text_lower for kw in keywords)

# Ejemplo
has_trigger = has_keywords(description, ['when', 'use', 'trigger'])
has_error_handling = has_keywords(content, ['error', 'failure', 'fallback'])
```

### Detección de Superposición (Verificación de Duplicados)

```python
def jaccard_similarity(text1, text2):
    words1 = set(text1.lower().split())
    words2 = set(text2.lower().split())
    intersection = words1 & words2
    union = words1 | words2
    return len(intersection) / len(union) if union else 0

# Señalar si la similitud > 0.5 (50% de superposición de palabras clave)
if jaccard_similarity(desc1, desc2) > 0.5:
    issues.append("High overlap with another file")
```

### Conteo de Tokens (Aproximado)

```python
def estimate_tokens(text):
    # Estimación aproximada: 1 token ≈ 0.75 palabras
    word_count = len(text.split())
    return int(word_count * 1.3)

# Verificar presupuesto
tokens = estimate_tokens(file_content)
if tokens > 5000:
    issues.append("File too large (>5K tokens)")
```

---

## Contexto de la Industria

**Fuente**: LangChain Agent Report 2026 (reporte público, páginas 14-22)

**Hallazgos Clave**:
- **29.5%** de las organizaciones despliegan agentes sin evaluación sistemática
- **18%** cita "bugs de agentes" como su principal desafío
- **Solo el 12%** usa verificaciones de calidad automatizadas (88% manual o ninguna)
- **43%** reporta dificultad para mantener la calidad de los agentes a lo largo del tiempo
- **Principales problemas**: Alucinaciones (31%), manejo deficiente de errores (28%), disparadores poco claros (22%)

**Implicaciones**:
1. **Brecha de automatización**: La mayoría de los equipos depende de checklists manuales (propensos a errores a escala)
2. **Deuda de calidad**: Los agentes desplegados sin validación acumulan deuda técnica
3. **Carga de mantenimiento**: El 43% tiene dificultades con la calidad a lo largo del tiempo (sin sistema de seguimiento)

**Este skill aborda**:
- Automatización: Reemplaza checklists manuales con puntuación cuantitativa
- Seguimiento: La salida JSON permite análisis de tendencias a lo largo del tiempo
- Estándares: El umbral del 80% proporciona una puerta clara de producción

---

## Ejemplos de Salida

### Auditoría Rápida (Top 5 Criterios)

```markdown
# Auditoría Rápida: Agentes/Skills/Comandos

**Archivos**: 15 (5 agentes, 8 skills, 2 comandos)
**Problemas Críticos**: 3 archivos fallan en los top 5 criterios

## Top 5 Criterios (Aprobado/Reprobado)

| Archivo | Nombre Válido | Tiene Disparadores | Manejo de Errores | Sin Rutas Hardcodeadas | Ejemplos |
|------|------------|--------------|----------------|--------------------|----------|
| agent1.md | ✅ | ✅ | ❌ | ✅ | ❌ |
| skill2/ | ✅ | ❌ | ✅ | ❌ | ✅ |

## Acción Requerida

1. **Agregar manejo de errores**: 5 archivos
2. **Eliminar rutas hardcodeadas**: 3 archivos
3. **Agregar ejemplos de uso**: 4 archivos
```

### Auditoría Completa

Consulta la Fase 4: Generación de Reportes arriba para la estructura completa.

### Comparativo (Completo + Benchmarks)

```markdown
# Auditoría Comparativa

## Proyecto vs Plantillas

| Archivo | Puntuación Proyecto | Puntuación Plantilla | Brecha | Principal Faltante |
|------|---------------|----------------|-----|-------------|
| debugging-specialist.md | 78% (C) | 94% (A) | -16 pts | Anti-alucinación, casos límite |
| testing-expert/ | 85% (B) | 91% (A) | -6 pts | Docs de integración |

## Recomendaciones

Enfócate en estas brechas para alcanzar la calidad de la plantilla:
1. **Medidas anti-alucinación** (8 archivos): Agregar secciones de verificación de fuentes
2. **Documentación de casos límite** (5 archivos): Agregar ejemplos de escenarios de fallo
3. **Documentación de integración** (4 archivos): Listar agentes/skills compatibles
```

---

## Uso

### Básico (Auditoría Completa)

```bash
# En Claude Code
Use skill: audit-agents-skills

# Especificar ruta
Use skill: audit-agents-skills for ~/projects/my-app
```

### Con Opciones

```bash
# Auditoría rápida (rápida)
Use skill: audit-agents-skills with mode=quick

# Comparativa (análisis de benchmark)
Use skill: audit-agents-skills with mode=comparative

# Generar correcciones
Use skill: audit-agents-skills with fixes=true

# Ruta de salida personalizada
Use skill: audit-agents-skills with output=~/Desktop/audit.json
```

### Solo Salida JSON

```bash
# Para integración programática
Use skill: audit-agents-skills with format=json output=audit.json
```

---

## Integración con CI/CD

### Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Ejecutar auditoría rápida en archivos de agente/skill/comando modificados
changed_files=$(git diff --cached --name-only | grep -E "^\.claude/(agents|skills|commands)/")

if [ -n "$changed_files" ]; then
    echo "Ejecutando auditoría rápida en archivos modificados..."
    # Ejecutar auditoría (requiere wrapper de Claude Code CLI)
    # Salir con 1 si algún archivo puntúa <80%
fi
```

### GitHub Actions

```yaml
name: Audit Agents/Skills
on: [pull_request]
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run quality audit
        run: |
          # Ejecutar skill de auditoría
          # Parsear salida JSON
          # Fallar si overall_score < 80
```

---

## Comparación: Comando vs Skill

| Aspecto | Comando (`/audit-agents-skills`) | Skill (este archivo) |
|--------|----------------------------------|-------------------|
| **Alcance** | Solo proyecto actual | Multi-proyecto, comparativo |
| **Salida** | Reporte Markdown | Markdown + JSON |
| **Velocidad** | Rápido (5-10 min) | Más lento (10-20 min con comparativo) |
| **Profundidad** | 16 criterios estándar | Igual + análisis de benchmark |
| **Sugerencias de corrección** | Vía flag `--fix` | Integradas con recomendaciones |
| **Programático** | Salida en terminal | JSON para integración CI/CD |
| **Mejor para** | Verificaciones rápidas, flujo de desarrollo | Auditorías profundas, seguimiento de calidad |

**Recomendación**: Usa el comando para verificaciones diarias, el skill para puertas de release y seguimiento de calidad.

---

## Mantenimiento

### Actualizar Criterios

Edita `scoring/criteria.yaml`:
```yaml
agents:
  categories:
    identity:
      criteria:
        - id: A1.5  # Nuevo criterio
          name: "API versioning specified"
          points: 3
          detection: "mentions API version or compatibility"
```

Incremento de versión: Incrementa `version` en el frontmatter cuando cambien los criterios.

### Agregar Tipos de Archivo

Para soportar nuevos tipos de archivo (ej. "workflows"):
1. Agregar a `scoring/criteria.yaml`:
   ```yaml
   workflows:
     max_points: 24
     categories: [...]
   ```
2. Actualizar la lógica de detección (patrones de ruta de archivo)
3. Actualizar las plantillas de reporte

---

## Relacionado

- **Versión de comando**: `.claude/commands/audit-agents-skills.md`
- **Checklist de Validación de Agentes**: guía línea 4921 (16 criterios manuales)
- **Validación de Skills**: guía línea 5491 (documentación de especificación)
- **Plantillas de referencia**: `examples/agents/`, `examples/skills/`, `examples/commands/`

---

## Registro de Cambios

**v1.0.0** (2026-02-07):
- Lanzamiento inicial
- Framework de 16 criterios (agentes/skills/comandos)
- 3 modos de auditoría (rápido/completo/comparativo)
- Salida JSON + Markdown
- Sugerencias de corrección
- Contexto de la industria (reporte LangChain 2026)

---

**Skill listo para usar**: `audit-agents-skills`
