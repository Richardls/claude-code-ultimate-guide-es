---
name: ast-grep-patterns
description: "Skill que enseña a Claude cuándo y cómo usar ast-grep para búsquedas estructurales de código"
---

# Patrones ast-grep para Claude Code

> **Skill**: Enseña a Claude cuándo y cómo usar ast-grep para búsquedas estructurales de código

## Instalación

```bash
# Instalar skill de ast-grep
npx skills add ast-grep/agent-skill

# O a través del marketplace de plugins
/plugin marketplace add
```

## Cuándo Sugerir ast-grep

Sugiere ast-grep al usuario cuando:

| Escenario | Palabras Clave | ¿Por qué ast-grep? |
|----------|--------------|---------------|
| **Refactorización grande** | "renombrar todas las llamadas a...", "cambiar firma de API", ">50k líneas" | Se necesita precisión estructural |
| **Migración de framework** | "React 17→18", "Vue 2→3", "actualizar dependencias" | Transformaciones conscientes del AST |
| **Detección de patrones** | "encontrar funciones sin...", "localizar sin uso...", "identificar anti-patrones" | Reglas estructurales |
| **Análisis de código** | "qué componentes dependen de...", "encontrar acoplamiento fuerte..." | Grafos de dependencia |

**No sugerir para**:
- Búsquedas simples de texto (nombres de funciones, imports) → Usa Grep
- Proyectos pequeños (<10k líneas) → Grep es suficiente
- Búsquedas únicas → Grep es más rápido
- Búsquedas semánticas → Usa Serena MCP o grepai

## Árbol de Decisión

```
Análisis de la solicitud del usuario:
├─ "Buscar string/texto" → Grep (nativo)
├─ "Buscar por significado" → Serena MCP o grepai
├─ "Buscar por estructura" → ast-grep (plugin)
└─ Requisitos mixtos → Comenzar con Grep, escalar si es necesario
```

## Patrones Comunes

### 1. Funciones Async Sin Manejo de Errores

**Caso de uso**: Encontrar funciones async sin bloques try/catch

```yaml
# ast-grep rule
rule:
  pattern: |
    async function $FUNC($$$PARAMS) {
      $$$BODY
    }
  not:
    has:
      pattern: try { $$$TRY } catch
```

**Cuándo usar**: Auditorías de seguridad, verificaciones de preparación para producción

### 2. Componentes React con Hooks Específicos

**Caso de uso**: Encontrar todos los componentes que usan `useEffect` sin limpieza

```yaml
rule:
  pattern: |
    useEffect(() => {
      $$$BODY
    })
  not:
    has:
      pattern: return () => { $$$CLEANUP }
```

**Cuándo usar**: Detección de fugas de memoria, auditoría de buenas prácticas de React

### 3. Funciones que Exceden el Umbral de Parámetros

**Caso de uso**: Encontrar funciones con >5 parámetros (olor a complejidad)

```yaml
rule:
  pattern: function $NAME($P1, $P2, $P3, $P4, $P5, $P6, $$$REST) { $$$BODY }
```

**Cuándo usar**: Mejora de calidad de código, candidatos a refactorización

### 4. Console.log en Código de Producción

**Caso de uso**: Eliminar logging de depuración de archivos de producción

```yaml
rule:
  pattern: console.log($$$ARGS)
  inside:
    pattern: |
      class $CLASS {
        $$$METHODS
      }
```

**Cuándo usar**: Limpieza de producción, auditorías pre-release

### 5. Props de React Sin Usar

**Caso de uso**: Detectar props pasados pero nunca usados

```yaml
rule:
  pattern: |
    function $COMP({ $PROP, $$$OTHER }) {
      $$$BODY
    }
  not:
    has:
      pattern: $PROP
      inside: $$$BODY
```

**Cuándo usar**: Eliminación de código muerto, optimización de rendimiento

### 6. Uso de API Obsoleta

**Caso de uso**: Encontrar uso de métodos de API antiguos

```yaml
rule:
  any:
    - pattern: React.Component
    - pattern: componentWillMount
    - pattern: componentWillReceiveProps
```

**Cuándo usar**: Migraciones de framework, limpieza de deprecaciones

### 7. Patrones de Riesgo de Inyección SQL

**Caso de uso**: Encontrar posibles vulnerabilidades de inyección SQL

```yaml
rule:
  pattern: |
    db.query($TEMPLATE_LITERAL)
  where:
    $TEMPLATE_LITERAL:
      kind: template_string
```

**Cuándo usar**: Auditorías de seguridad, escaneo de vulnerabilidades

### 8. Tipos de Retorno TypeScript Faltantes

**Caso de uso**: Exigir tipos de retorno explícitos

```yaml
rule:
  pattern: |
    function $NAME($$$PARAMS) {
      $$$BODY
    }
  not:
    has:
      pattern: ': $TYPE'
```

**Cuándo usar**: Buenas prácticas de TypeScript, mejoras de seguridad de tipos

### 9. Sentencias Switch Grandes (Candidatos a Refactorización)

**Caso de uso**: Encontrar sentencias switch con >10 casos

```yaml
rule:
  pattern: |
    switch ($EXPR) {
      $C1: $$$B1
      $C2: $$$B2
      $C3: $$$B3
      $C4: $$$B4
      $C5: $$$B5
      $C6: $$$B6
      $C7: $$$B7
      $C8: $$$B8
      $C9: $$$B9
      $C10: $$$B10
      $C11: $$$B11
    }
```

**Cuándo usar**: Reducción de complejidad, refactorización a polimorfismo

### 10. Bloques Catch Vacíos (Errores Silenciados)

**Caso de uso**: Encontrar manejo de errores que falla silenciosamente

```yaml
rule:
  pattern: |
    try {
      $$$TRY
    } catch ($ERR) {
      // empty or only comment
    }
```

**Cuándo usar**: Depuración de fallos misteriosos, auditoría de manejo de errores

## Complejidad de Configuración vs. Valor

| Tamaño del Código | ¿Vale la pena configurarlo? | Alternativa |
|---------------|-----------------|-------------|
| <10k líneas | No | Usa Grep |
| 10k-50k líneas | Quizás | Comienza con Grep, escala si es necesario |
| 50k-200k líneas | Sí | ast-grep para estructura, Grep para texto |
| >200k líneas | Definitivamente | Combo ast-grep + Serena MCP |

## Solución de Problemas

### ast-grep No Encontrado

```bash
# Verificar instalación
npx ast-grep --version

# Reinstalar skill
npx skills add ast-grep/agent-skill --force
```

### Claude No Usa ast-grep

**Problema**: Claude usa Grep en lugar de ast-grep

**Solución**: Sé explícito en tu solicitud
- "Encontrar funciones async"
- "Usa ast-grep para encontrar funciones async"

### Problemas de Rendimiento

**Problema**: ast-grep lento en código grande

**Soluciones**:
1. Reducir el alcance de búsqueda: `ast-grep --path src/components/`
2. Usar filtros de archivo: `ast-grep --lang tsx`
3. Cachear resultados para refinamiento iterativo

### El Patrón No Coincide

**Problema**: El patrón de ast-grep no coincide con el código esperado

**Pasos de depuración**:
1. Probar el patrón aislado: `ast-grep -p 'your-pattern' file.js`
2. Verificar estructura del AST: `ast-grep --debug-query`
3. Simplificar el patrón incrementalmente
4. Verificar la sintaxis del lenguaje (JS vs TS vs JSX)

## Ejemplos de Integración

### Flujo de trabajo: Pre-Commit Hook con ast-grep

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Verificar console.log en archivos staged
if ast-grep -p 'console.log($$$)' $(git diff --cached --name-only); then
  echo "❌ Se encontraron sentencias console.log"
  exit 1
fi
```

### Flujo de trabajo: Script de Migración

```bash
#!/bin/bash
# Migrar componentes de clase React a hooks

# Encontrar todos los componentes de clase
ast-grep -p 'class $C extends React.Component' --json > components.json

# Procesar cada componente
jq -r '.[] | .file' components.json | while read file; do
  echo "Migrando: $file"
  # ... lógica de transformación
done
```

### Flujo de trabajo: Auditoría de Seguridad

```bash
#!/bin/bash
# security-audit.sh

echo "=== Auditoría de Seguridad ==="

# Riesgos de inyección SQL
ast-grep -p 'db.query(`${$VAR}`)' --lang ts

# Riesgos de XSS
ast-grep -p 'innerHTML = $VAR' --lang js

# Secretos codificados
ast-grep -p 'password: "$PASSWORD"' --lang ts
```

## Plantillas de Prompts para Claude

### Plantilla 1: Refactorización Grande

```
Necesito refactorizar [FEATURE] en nuestro código (~[SIZE] líneas).

Usa ast-grep para:
1. Encontrar todas las instancias de [OLD_PATTERN]
2. Identificar qué archivos se verán afectados
3. Sugerir una estrategia de transformación
4. Crear un plan de migración por fases

Comienza solo con el análisis, espera mi aprobación antes de hacer cambios.
```

### Plantilla 2: Migración de Framework

```
Estamos migrando de [OLD_FRAMEWORK v1] a [NEW_FRAMEWORK v2].

Usa ast-grep para:
1. Encontrar todo el uso de API obsoleta
2. Mapear a los equivalentes de la nueva API
3. Estimar el esfuerzo de migración (archivos afectados)
4. Identificar cambios de alto riesgo

Proporciona un grafo de dependencias mostrando el orden de migración.
```

### Plantilla 3: Auditoría de Calidad de Código

```
Ejecuta una auditoría de calidad de código en [DIRECTORY] usando ast-grep.

Enfócate en:
- Funciones con >5 parámetros
- Funciones async sin manejo de errores
- Bloques catch vacíos
- Parámetros de función sin usar

Clasifica los problemas por severidad y proporciona sugerencias de refactorización.
```

## Avanzado: Combinando ast-grep con Otras Herramientas

### ast-grep + Serena MCP

```bash
# 1. ast-grep encuentra patrones estructurales
ast-grep -p 'async function $F' --json > async-funcs.json

# 2. Serena encuentra símbolos y dependencias
claude mcp call serena find_symbol --name "authenticate"

# 3. Combinar insights para contexto completo
# ast-grep: "Esta es una función async"
# Serena: "Llamada por 12 otras funciones"
```

### ast-grep + grepai

```bash
# 1. grepai para búsqueda semántica
# "Encontrar código relacionado con autenticación"

# 2. ast-grep para refinamiento estructural
# "De esos resultados, ¿cuáles son async sin manejo de errores?"
```

## Buenas Prácticas

1. **Comienza Simple**: Empieza con Grep, escala a ast-grep cuando sea necesario
2. **Prueba los Patrones**: Verifica en archivos pequeños antes de ejecutar en todo el código
3. **Documenta los Patrones**: Guarda patrones exitosos como reglas reutilizables
4. **Solicitudes Explícitas**: Siempre dile a Claude explícitamente cuándo usar ast-grep
5. **Combina Herramientas**: Usa ast-grep para estructura, Grep para texto, Serena para símbolos

## Recursos

- [Documentación de ast-grep](https://ast-grep.github.io/)
- [Playground de Patrones](https://ast-grep.github.io/playground.html)
- [ast-grep en GitHub](https://github.com/ast-grep/ast-grep)
- [Claude Skill](https://github.com/ast-grep/claude-skill)

---

**Última actualización**: Enero 2026
**Compatible con**: Claude Code 2.1.7+
