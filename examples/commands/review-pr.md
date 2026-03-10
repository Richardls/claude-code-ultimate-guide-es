---
name: review-pr
description: "Realizar una revisión de código integral de un pull request"
---

# Revisar Pull Request

Realiza una revisión de código integral de un pull request.

## Instrucciones

1. Obtener información del PR: `gh pr view $ARGUMENTS --json title,body,files,additions,deletions`
2. Revisar cada archivo modificado
3. Proporcionar retroalimentación estructurada

## Checklist de Revisión

### Calidad de Código
- [ ] El código es legible y está bien organizado
- [ ] Las funciones tienen un tamaño apropiado
- [ ] Sin duplicación de código
- [ ] Nombres significativos de variables/funciones

### Funcionalidad
- [ ] La lógica es correcta
- [ ] Casos límite manejados
- [ ] El manejo de errores es completo
- [ ] Sin bugs obvios

### Seguridad
- [ ] Sin secretos hardcodeados
- [ ] Validación de entrada presente
- [ ] Sin vulnerabilidades de inyección
- [ ] Verificaciones de autorización implementadas

### Testing
- [ ] Tests agregados para código nuevo
- [ ] Tests existentes siguen pasando
- [ ] Casos límite testeados

### Documentación
- [ ] El código es auto-documentado o tiene comentarios
- [ ] README actualizado si es necesario
- [ ] Cambios de API documentados

## Formato de Salida

```markdown
## PR Review: #[number] - [title]

### Resumen
[Descripción general de 1-2 oraciones]

### Estado de Aprobación
[ ] Aprobado
[ ] Aprobado con sugerencias
[ ] Cambios solicitados

### Hallazgos

#### Críticos (Deben Corregirse)
- [ ] [Descripción del problema] - `file:line`

#### Sugerencias (Deberían Considerarse)
- [ ] [Mejora] - `file:line`

#### Detalles Menores (Opcionales)
- [ ] [Sugerencia menor] - `file:line`

### Aspectos Positivos
- [Qué está bien hecho]

### Preguntas
- [Aclaraciones necesarias]
```

## Uso

```
/review-pr 123
/review-pr https://github.com/owner/repo/pull/123
```

---

## Avanzado: Revisión Multi-Agente

Para revisiones de grado producción que requieren perspectivas especializadas y salvaguardas contra alucinaciones.

### Verificación Previa

Antes de revisar, verifica si esta es una pasada de seguimiento para evitar repetir sugerencias:

```bash
# Detect if Claude already reviewed this PR
git log --oneline -10 | grep "Co-Authored-By: Claude"
```

Si se detecta, nota: "Esto parece ser una pasada de seguimiento. Me enfocaré en problemas nuevos y evitaré repetir sugerencias anteriores."

### Especialización Multi-Agente

Lanza 3 agentes especializados en paralelo (ver [Sub-Agentes de Rol Dividido](../../guide/ultimate-guide.md#split-role-sub-agents)):

**Agente 1: Auditor de Consistencia**
```
Focus: DRY violations, duplicate logic, pattern inconsistencies
Check for:
- Duplicated code blocks (>5 lines similar)
- Inconsistent naming conventions
- Pattern violations (if project uses X pattern, enforce it)
```

**Agente 2: Analista de Principios SOLID**
```
Focus: Single Responsibility Principle violations, complexity
Check for:
- Functions >50 lines (likely doing too much)
- Nested conditionals >3 levels deep
- Cyclomatic complexity >10
- Mixed concerns in single component
```

**Agente 3: Auditor de Código Defensivo**
```
Focus: Silent failures, masked bugs, hidden fallbacks
Check for:
- Empty catch blocks: try { } catch (e) { } // swallows error
- Silent fallbacks: return data || DEFAULT // hides missing data
- Unchecked null/undefined: user.name without validation
- Ignored promise rejections: async fn without .catch()
```

### Reglas Anti-Alucinación

**Verifica antes de afirmar**:
- Usa `Grep` o `Glob` para verificar patrones antes de recomendarlos
- Si sugieres "usar el patrón existente de UserService", confirma que UserService existe primero
- Nunca afirmes "el proyecto usa X" sin verificar el codebase real

**Regla de ocurrencias**:
- Patrón con >10 ocurrencias = establecido (nivel Sugerencia)
- Patrón con <3 ocurrencias = no establecido (Puede Omitirse o preguntar al mantenedor)
- Lee el contexto completo del archivo, no solo las líneas del diff

**Marcadores de incertidumbre**:
- Usa "❓ Para verificar:" cuando no estés seguro de las convenciones del proyecto
- Usa "💡 Considera:" para mejoras opcionales
- Usa "🔴 Debe corregirse:" solo para bugs críticos/seguridad

### Reconciliación

Después de que los agentes reporten hallazgos:

1. **Deduplicar**: Eliminar sugerencias superpuestas entre agentes
2. **Priorizar patrones existentes**: Si el codebase usa el patrón X, recomienda X (no el patrón ideal Y)
3. **Marcar sugerencias omitidas**: "Omitiendo [sugerencia] porque el proyecto usa [patrón alternativo]"
4. **Rastrear razonamiento**: Documentar por qué la sugerencia fue mantenida u omitida

### Clasificación de Severidad

```
🔴 Debe Corregirse (Bloqueadores)
- Vulnerabilidades de seguridad
- Riesgos de pérdida de datos
- Cambios que rompen compatibilidad sin migración
- Fallas silenciosas que enmascaran bugs

🟡 Debería Corregirse (Mejoras)
- Violaciones SOLID que causan problemas de mantenimiento
- Violaciones DRY (>3 duplicados)
- Cuellos de botella de rendimiento (consultas N+1)
- Manejo de errores faltante para rutas críticas

🟢 Puede Omitirse (Opcionales)
- Inconsistencias de estilo (si no hay linter)
- Mejoras menores de nombres
- Código excesivamente anidado (si <3 niveles)
- Brechas de documentación (si el código es auto-documentado)
```

### Bucle de Auto-Corrección (Opcional)

Para convergencia automatizada:

```
Revisar → Identificar problemas → Corregir → Re-revisar → Repetir hasta cambios mínimos

Salvaguardas:
- Máximo 3 iteraciones para prevenir bucles infinitos
- Ejecutar tsc/lint check antes de cada iteración
- Omitir auto-corrección para archivos protegidos (package.json, migrations, etc.)
```

**Ejemplo de prompt**:
```
Review this PR with auto-fix enabled:
1. Review using 3 agents above
2. Fix all 🔴 Must Fix issues
3. Re-review to verify fixes
4. Repeat for 🟡 Should Fix (max 2 more iterations)
5. Stop when only 🟢 Can Skip remain
```

### Carga Condicional de Contexto

Cargar contexto adicional basado en el contenido del diff (agnóstico al stack):

| Si el diff contiene... | Entonces verificar... |
|------------------------|----------------------|
| Consultas de base de datos | Índices, patrones N+1, optimización de consultas |
| Endpoints de API | Middleware de auth, validación de entrada, rate limiting |
| Lógica de autenticación | Hashing de contraseñas, gestión de sesiones, tokens CSRF |
| Carga de archivos | Límites de tamaño, validación de MIME, seguridad de almacenamiento |
| Operaciones de fecha/hora | Manejo de zonas horarias, casos límite de horario de verano |
| Llamadas a APIs externas | Configuración de timeouts, lógica de reintentos, manejo de errores |
| Variables de entorno | Presencia en .env.example, validación al inicio |

### Integración con Herramientas Existentes

**SE-CoVe Plugin**: Usar para verificación general de hechos en las afirmaciones de la revisión (complementario a las reglas anti-alucinación anteriores)

**Worktrunk**: Para análisis de patrones a nivel de codebase antes de sugerir cambios

**AST-grep**: Para coincidencia estructural de patrones (ej., encontrar todos los bloques try/catch similares)

---

## Fuentes

- Plantilla base: Claude Code Ultimate Guide
- Revisión multi-agente: [Pat Cullen](https://gist.github.com/patyearone/c9a091b97e756f5ed361f7514d88ef0b) (Ene 2026)
- Patrones anti-alucinación: Sistema de revisión de código [Méthode Aristote](https://github.com/FlorianBruniaux)

$ARGUMENTS
