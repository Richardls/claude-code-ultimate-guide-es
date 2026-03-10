# Plantilla de Comentario de Revisión

Usa esta plantilla para generar comentarios de revisión de PR en GitHub. Completa cada sección basándote en la salida del agente code-reviewer. Los comentarios se publican en **inglés** (audiencia internacional).

---

## Plantilla

```markdown
## Review

**Scope**: Security, code quality, performance, test coverage, architecture

### Summary

{1–2 oraciones: evaluación general. Sé directo — ¿cuál es la conclusión principal?}

### Critical Issues

{Lista de problemas bloqueantes que deben corregirse antes del merge. Para cada uno:}
{- `file:42` — Descripción del problema. Por qué importa. Corrección sugerida.}

{Si no hay: "None found."}

### Important Issues

{Lista de problemas significativos que deberían corregirse. Para cada uno:}
{- `file:42` — Descripción. Por qué importa. Corrección sugerida.}

{Si no hay: "None found."}

### Suggestions

{Lista de mejoras opcionales y ajustes menores. Para cada uno:}
{- Descripción. Contexto. Corrección opcional.}

{Si no hay: omitir esta sección.}

### What's Good

{Siempre incluir al menos 1 punto positivo. Sé específico — qué funciona bien y por qué.}
{- Descripción de lo que se hizo correctamente.}

---
*Automated review via Claude Code `/pr-triage` — add your project-specific checks in SKILL.md*
```

---

## Reglas de Formato

**Formato de citación**: `file:42` o `` `fragmento de código` `` para referencias inline

**Severidad de problemas**:
- Crítico: vulnerabilidad de seguridad, riesgo de pérdida de datos, funcionalidad rota, test faltante para nueva funcionalidad
- Importante: brecha en manejo de errores, regresión de rendimiento, scope creep, validación faltante
- Sugerencia: naming, oportunidad de DRY, documentación, estilo

**Tono**: Profesional, constructivo, factual. Cuestiona el código, no a la persona.
Sin superlativos ("excelente", "increíble", "perfecto"). Sin relleno ("como se mencionó", "vale la pena notar").

**Extensión**: Apunta a 200–400 palabras. Suficientemente largo para ser útil, suficientemente corto para ser leído.
