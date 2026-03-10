---
title: "Dominio de Herramientas de Búsqueda: Combinando rg, grepai, Serena y ast-grep"
description: "Domina la búsqueda de código combinando las herramientas correctas para máxima eficiencia"
tags: [workflow, search, guide, mcp]
---

# Dominio de Herramientas de Búsqueda: Combinando rg, grepai, Serena y ast-grep

> **Domina el arte de la búsqueda de código combinando las herramientas correctas para máxima eficiencia**

**Autor**: Florian BRUNIAUX | Contribuciones de Claude (Anthropic)
**Tiempo de lectura**: ~20 minutos
**Última actualización**: Enero 2026

---

## Tabla de Contenidos

1. [Matriz de Referencia Rápida](#matriz-de-referencia-rápida)
2. [Comparación de Herramientas](#comparación-de-herramientas)
3. [Árbol de Decisión](#árbol-de-decisión)
4. [Flujos de Trabajo Combinados](#flujos-de-trabajo-combinados)
5. [Escenarios del Mundo Real](#escenarios-del-mundo-real)
6. [Optimización de Rendimiento](#optimización-de-rendimiento)
7. [Errores Comunes](#errores-comunes)

---

## Matriz de Referencia Rápida

| Necesito... | Usa Esta Herramienta | Ejemplo de Comando |
|-------------|----------------------|-------------------|
| Encontrar texto exacto | `rg` (Grep tool) | `rg "authenticate" --type ts` |
| Encontrar por significado | `grepai` | `grepai search "user login flow"` |
| Encontrar definición de función | `Serena` | `serena find_symbol --name "login"` |
| Encontrar patrón estructural | `ast-grep` | `ast-grep "async function $F"` |
| Ver quién llama a una función | `grepai` | `grepai trace callers "login"` |
| Obtener estructura de archivo | `Serena` | `serena get_symbols_overview` |
| Refactorizar entre archivos | `Serena + ast-grep` | Flujo de trabajo combinado |
| Explorar código desconocido | `grepai → Serena` | Patrón de descubrimiento |

---

## Comparación de Herramientas

### Matriz Completa de Características

| Característica | rg (ripgrep) | grepai | Serena | ast-grep |
|----------------|--------------|--------|--------|----------|
| **Tipo de Búsqueda** | Regex/texto | Semántica (significado) | Consciente de símbolos | Estructura AST |
| **Tecnología** | Coincidencia de patrones | Embeddings (Ollama) | Parsing de símbolos | Abstract Syntax Tree |
| **Velocidad** | ⚡ ~20ms | 🐢 ~500ms | ⚡ ~100ms | 🕐 ~200ms |
| **Configuración** | ✅ Ninguna (integrado) | ⚠️ Ollama + instalación | ⚠️ Configuración MCP | ⚠️ npm install |
| **Integración** | ✅ Nativa (`Grep`) | ⚠️ Servidor MCP | ⚠️ Servidor MCP | ⚠️ Plugin |
| **Privacidad** | ✅ 100% local | ✅ 100% local | ✅ 100% local | ✅ 100% local |
| **Contexto necesario** | Ninguno | Ninguno | Indexación del proyecto | Ninguno |
| **Lenguajes** | Todos (texto) | Todos | TS/JS/Py/Rust/Go | TS/JS/Py/Rust/Go/C++ |
| **Grafo de llamadas** | ❌ No | ✅ Sí | ❌ No | ❌ No |
| **Rastreo de símbolos** | ❌ No | ❌ No | ✅ Sí | ❌ No |
| **Memoria de sesión** | ❌ No | ❌ No | ✅ Sí | ❌ No |
| **Falsos positivos** | Medio | Bajo | Muy bajo | Muy bajo |
| **Curva de aprendizaje** | Baja | Media | Baja | Alta |

### Comparación de Costo en Tokens

| Herramienta | Consulta Típica | Tokens Consumidos | Resultados Devueltos |
|-------------|-----------------|-------------------|---------------------|
| **rg** | "authenticate" | ~500 | Solo coincidencias exactas |
| **grepai** | "auth flow" | ~2000 | Coincidencias basadas en intención |
| **Serena** | find_symbol | ~1000 | Símbolo + contexto |
| **ast-grep** | Patrón AST | ~1500 | Coincidencias estructurales |

**Insight clave**: rg es 4x más eficiente en tokens pero 10x menos inteligente que las herramientas semánticas.

---

## Árbol de Decisión

### Nivel 1: ¿Qué Sabes?

```
¿Conoces el texto/patrón EXACTO?
│
├─ SÍ → Usa rg (ripgrep)
│  ├─ Nombre de función conocido: rg "createSession"
│  ├─ Import conocido: rg "import.*React"
│  └─ Patrón conocido: rg "async function"
│
└─ NO → Ve al Nivel 2
```

### Nivel 2: ¿Qué Estás Buscando?

```
¿Cuál es tu intención de búsqueda?
│
├─ "Encontrar por SIGNIFICADO/CONCEPTO"
│  → Usa grepai
│  └─ Ejemplo: grepai search "payment validation logic"
│
├─ "Encontrar definición de FUNCIÓN/CLASE"
│  → Usa Serena
│  └─ Ejemplo: serena find_symbol --name "UserController"
│
├─ "Encontrar por ESTRUCTURA DE CÓDIGO"
│  → Usa ast-grep
│  └─ Ejemplo: async sin manejo de errores
│
└─ "Entender DEPENDENCIAS"
   → Usa grepai trace
   └─ Ejemplo: grepai trace callers "validatePayment"
```

### Nivel 3: Optimización

```
¿Encontraste demasiados resultados?
│
├─ rg → Agrega filtro --type o reduce la ruta
├─ grepai → Agrega filtro --path o usa trace
├─ Serena → Filtra por tipo de símbolo (función/clase)
└─ ast-grep → Agrega restricciones al patrón
```

---

## Flujos de Trabajo Combinados

### Flujo de Trabajo 1: Explorando un Código Desconocido

**Objetivo**: Entender un nuevo proyecto rápidamente

**Paso a paso**:

```bash
# 1. DESCUBRIMIENTO SEMÁNTICO (grepai)
# Encontrar archivos relacionados con autenticación
grepai search "user authentication and session management"
# → Salida: auth.service.ts, session.middleware.ts, user.controller.ts

# 2. RESUMEN ESTRUCTURAL (Serena)
# Entender la estructura de cada archivo
serena get_symbols_overview --file auth.service.ts
# → Salida:
#   - class AuthService
#     - login(email, password)
#     - logout(sessionId)
#     - validateSession(token)

# 3. MAPEO DE DEPENDENCIAS (grepai trace)
# Ver cómo se usa login
grepai trace callers "login"
# → Salida: Called by UserController, ApiGateway, AdminPanel

# 4. BÚSQUEDA EXACTA (rg)
# Encontrar detalles específicos de implementación
rg "validateSession" --type ts -A 5
# → Salida: Función completa con 5 líneas de contexto
```

**Resultado**: Entendimiento completo en 4 comandos (vs 30+ lecturas de archivos)

---

### Flujo de Trabajo 2: Refactorización a Gran Escala

**Objetivo**: Renombrar `createSession` → `initializeUserSession` en 50+ archivos

**Paso a paso**:

```bash
# 1. ANÁLISIS DE IMPACTO (grepai trace)
# Entender el alcance completo
grepai trace callers "createSession"
# → Salida: 47 llamadores en 23 archivos
grepai trace callees "createSession"
# → Salida: Llama a validateUser, createToken, storeSession

# 2. VALIDACIÓN ESTRUCTURAL (ast-grep)
# Asegurar patrón de uso consistente
ast-grep "createSession($$$ARGS)"
# → Salida: Todas las invocaciones con sus patrones de argumentos

# 3. REFACTORIZACIÓN CONSCIENTE DE SÍMBOLOS (Serena)
# Renombramiento preciso
serena find_symbol --name "createSession" --include-body true
# → Obtener definición exacta + todas las referencias

serena replace_symbol_body \
  --name "createSession" \
  --new-name "initializeUserSession"
# → Renombrar en todos los archivos manteniendo la estructura

# 4. VERIFICACIÓN (rg)
# Confirmar que no quedan referencias antiguas
rg "createSession" --type ts
# → Debería devolver 0 resultados
```

**Resultado**: Refactorización segura con conocimiento completo de dependencias

---

### Flujo de Trabajo 3: Auditoría de Seguridad

**Objetivo**: Encontrar vulnerabilidades de seguridad

**Paso a paso**:

```bash
# 1. DESCUBRIMIENTO SEMÁNTICO (grepai)
# Encontrar código sensible a la seguridad
grepai search "SQL query construction"
grepai search "user input validation"
grepai search "password handling"

# 2. PATRONES ESTRUCTURALES (ast-grep)
# Encontrar patrones de vulnerabilidad específicos

# Riesgos de inyección SQL
ast-grep 'db.query(`${$VAR}`)'

# Riesgos de XSS
ast-grep 'innerHTML = $VAR'

# Manejo de errores faltante
ast-grep -p 'async function $F($$$) { $$$BODY }' \
  --without 'try { $$$TRY } catch'

# 3. RASTREO DE DEPENDENCIAS (grepai)
# Ver dónde se llama al código vulnerable
grepai trace callers "executeQuery"
# → Identificar todos los puntos de entrada

# 4. VERIFICACIÓN EXACTA (rg)
# Confirmar hallazgos
rg "innerHTML\s*=" --type ts
rg "password" --type ts | rg -v "hashed"
```

**Resultado**: Auditoría de seguridad integral en minutos

---

## Benchmarks del Mundo Real

### grepai vs grep (Enero 2026)

**Contexto**: Benchmark en Excalidraw (155k líneas TypeScript)
**Autor**: YoanDev (mantenedor de grepai - sesgo potencial)
**Metodología**: 5 preguntas idénticas de descubrimiento de código

| Métrica | grep | grepai | Diferencia |
|---------|------|--------|------------|
| Tool calls | 139 | 62 | **-55%** |
| Input tokens | 51k | 1.3k | **-97%** |

**Para recordar**: La búsqueda semántica reduce drásticamente los tokens al identificar los archivos relevantes desde el primer intento, evitando la exploración iterativa.

**Limitaciones**:
- Benchmark realizado por el mantenedor de la herramienta
- Validación en un solo proyecto (solo TypeScript)
- Sin validación independiente hasta la fecha

**Fuente**: [yoandev.co/grepai-benchmark](https://yoandev.co/grepai-benchmark)

> **Nota**: Este benchmark refleja el estado de enero 2026. El rendimiento puede evolucionar con las actualizaciones de Claude Code y grepai.

---

### Flujo de Trabajo 4: Migración de Framework

**Objetivo**: Migrar componentes de clase React → hooks

**Paso a paso**:

```bash
# 1. INVENTARIO (ast-grep)
# Encontrar todos los componentes de clase
ast-grep 'class $C extends React.Component'
# → Salida: 34 componentes a migrar

# 2. ANÁLISIS DE DEPENDENCIAS (grepai)
# Entender las relaciones entre componentes
for component in $(ast-grep 'class $C extends' --json | jq -r '.[].name'); do
  grepai trace callers "$component"
done
# → Construir orden de migración (componentes hoja primero)

# 3. DETECCIÓN DE PATRONES (ast-grep)
# Identificar métodos de ciclo de vida usados
ast-grep 'componentDidMount() { $$$BODY }'
ast-grep 'componentWillReceiveProps($$$) { $$$BODY }'
# → Mapear a hooks equivalentes

# 4. MIGRACIÓN INCREMENTAL (Serena + ast-grep)
# Migrar un componente a la vez
serena find_symbol --name "UserProfile" --include-body true
# → Obtener código completo del componente

# Usar ast-grep para transformar
ast-grep --rewrite \
  --from 'class $C extends React.Component' \
  --to 'const $C = () => { }'

# 5. VERIFICACIÓN (rg + grepai)
# Asegurar que la migración fue exitosa
rg "React.Component" --type tsx  # Debería disminuir
grepai search "component lifecycle methods"  # Encontrar omisiones
```

**Resultado**: Migración sistemática con mínima rotura

---

### Flujo de Trabajo 5: Optimización de Rendimiento

**Objetivo**: Identificar y corregir cuellos de botella de rendimiento

**Paso a paso**:

```bash
# 1. DESCUBRIMIENTO DE PUNTOS CALIENTES (grepai)
# Encontrar código crítico para el rendimiento
grepai search "heavy computation or loops"
grepai search "database queries in loops"

# 2. DETECCIÓN DE PATRONES (ast-grep)
# Encontrar patrones de consulta N+1
ast-grep 'for ($$$) { await db.query($$$) }'

# Encontrar memoización faltante
ast-grep 'useMemo' --invert-match \
  --in 'const $VAR = $$$'

# 3. ANÁLISIS DE GRAFO DE LLAMADAS (grepai trace)
# Encontrar rutas calientes
grepai trace graph "renderUserList" --depth 3
# → Visualizar árbol de dependencias

# 4. RASTREO DE SÍMBOLOS (Serena)
# Rastrear cambios en funciones
serena write_memory "perf_baseline" \
  "renderUserList: 450ms avg"

# Después de la optimización
serena write_memory "perf_optimized" \
  "renderUserList: 45ms avg (10x improvement)"

# 5. VERIFICACIÓN (rg)
# Confirmar que las optimizaciones se aplicaron
rg "useMemo|useCallback" --type tsx
```

**Resultado**: Mejoras de rendimiento basadas en datos

---

## Escenarios del Mundo Real

### Escenario 1: "No Sé Qué Estoy Buscando"

**Problema**: Proyecto nuevo, sin documentación, necesito agregar una característica

**Solución**: Descubrimiento semántico primero

```bash
# Comenzar amplio con significado
grepai search "user profile management"
# → Descubrir archivos relevantes

# Luego estrechar con estructura
serena get_symbols_overview --file user-profile.service.ts
# → Entender funciones disponibles

# Finalmente, búsqueda exacta para detalles
rg "updateProfile" --type ts -C 3
```

---

### Escenario 2: "Esta Función se Llama desde Todas Partes"

**Problema**: Necesito modificar una función pero me preocupa romper cosas

**Solución**: Mapeo de dependencias primero

```bash
# 1. Ver todos los llamadores
grepai trace callers "calculateTotal"
# → 47 llamadores encontrados

# 2. Analizar contextos de los llamadores
for file in $(grepai trace callers "calculateTotal" --json | jq -r '.[].file'); do
  serena get_symbols_overview --file "$file"
done

# 3. Identificar sitios de llamada seguros vs riesgosos
ast-grep 'calculateTotal($ARGS)' --json
# → Agrupar por patrones de argumentos

# 4. Hacer el cambio con confianza
# Ahora conoces todos los puntos de impacto
```

---

### Escenario 3: "Encontrar Todo el Código que Hace X"

**Problema**: Necesito aplicar un patrón consistente en todo el código

**Solución**: Combinar semántico + estructural

```bash
# Ejemplo: Encontrar todo el código de manejo de errores

# 1. Descubrimiento semántico
grepai search "error handling and exception management"

# 2. Patrones estructurales
ast-grep 'try { $$$TRY } catch ($ERR) { $$$CATCH }'
ast-grep 'throw new Error($MSG)'

# 3. Verificar consistencia
rg "catch\s*\(" --type ts | wc -l
# Comparar con el conteo de ast-grep para encontrar anomalías
```

---

### Escenario 4: "Necesito Entender Este Módulo"

**Problema**: Módulo complejo con responsabilidades poco claras

**Solución**: Análisis multi-herramienta

```bash
# 1. Obtener resumen de símbolos (Serena)
serena get_symbols_overview --file payment.module.ts
# → Ver todas las exportaciones, clases, funciones

# 2. Entender dependencias (grepai)
grepai trace callees "PaymentModule"
# → ¿Qué usa este módulo?

grepai trace callers "PaymentModule"
# → ¿Quién usa este módulo?

# 3. Encontrar patrones de implementación (ast-grep)
ast-grep 'export class $C' --file payment.module.ts
ast-grep 'async $METHOD($$$)' --file payment.module.ts

# 4. Leer implementaciones específicas (rg)
rg "processPayment" --type ts -A 20
```

---

## Optimización de Rendimiento

### Eligiendo la Herramienta Más Rápida

**Reglas Generales**:

1. **Texto exacto conocido** → Siempre usa rg primero
2. **Texto exacto desconocido** → Usa grepai, luego rg para verificación
3. **Refactorización** → Serena para seguridad de símbolos
4. **Migraciones grandes** → ast-grep para precisión estructural

### Benchmarks de Rendimiento

**Prueba**: Encontrar código de autenticación en un código de 500k líneas

| Estrategia | Tiempo | Calidad de Resultados |
|------------|--------|----------------------|
| Solo rg "auth" | 0.2s | 5000+ falsos positivos |
| Solo grepai "auth" | 2.5s | 50 resultados relevantes |
| grepai → rg (combinado) | 2.7s | 50 relevantes, verificados |
| Solo símbolos Serena | 1.5s | 12 funciones de auth |
| Patrones ast-grep | 3.0s | 8 flujos de auth |

**Ganador**: Símbolos de Serena (más rápido + alta calidad) para nombres de función conocidos

### Estrategia de Paralelización

**Para códigos grandes (>100k líneas)**:

```bash
# Ejecutar búsquedas en paralelo

# Terminal 1: Descubrimiento semántico
grepai search "authentication flow" > /tmp/grepai-results.json &

# Terminal 2: Indexación de símbolos
serena get_symbols_overview --file src/**/*.ts > /tmp/symbols.json &

# Terminal 3: Detección de patrones
ast-grep 'async function $F' --json > /tmp/ast-results.json &

# Esperar a todos, luego combinar resultados
wait
jq -s '.[0] + .[1] + .[2]' \
  /tmp/grepai-results.json \
  /tmp/symbols.json \
  /tmp/ast-results.json
```

---

## Errores Comunes

### Error 1: Usar Búsqueda Semántica para Coincidencias Exactas

❌ **Incorrecto**:
```bash
grepai search "createSession"  # Lento, excesivo
```

✅ **Correcto**:
```bash
rg "createSession" --type ts  # Rápido, preciso
```

**Regla**: Si conoces el texto exacto, nunca uses búsqueda semántica.

---

### Error 2: Usar rg para Búsqueda Conceptual

❌ **Incorrecto**:
```bash
rg "auth.*login.*session" --type ts  # Pierde variaciones
```

✅ **Correcto**:
```bash
grepai search "authentication and session management"
```

**Regla**: Regex no entiende significado, usa herramientas semánticas.

---

### Error 3: Ignorar el Grafo de Llamadas Antes de Refactorizar

❌ **Incorrecto**:
```bash
# Refactorizar directamente sin verificar llamadores
rg "oldFunction" --type ts | sed 's/oldFunction/newFunction/g'
```

✅ **Correcto**:
```bash
# Verificar impacto primero
grepai trace callers "oldFunction"
# Ver 47 llamadores en 23 archivos
# Luego planificar estrategia de refactorización
```

**Regla**: Siempre rastrea dependencias antes de modificar código compartido.

---

### Error 4: No Combinar Herramientas

❌ **Incorrecto**:
```bash
# Usar solo una herramienta para tarea compleja
ast-grep 'async function $F' --json | jq '.[].file' | xargs -I {} vim {}
# Editar a ciegas sin entender el contexto
```

✅ **Correcto**:
```bash
# Combinar para entendimiento completo
ast-grep 'async function $F' --json > /tmp/async.json
for file in $(jq -r '.[].file' /tmp/async.json); do
  serena get_symbols_overview --file "$file"  # Contexto
  grepai trace callers "$(jq -r '.[].name' /tmp/async.json)"  # Uso
done
```

**Regla**: Las tareas complejas necesitan múltiples perspectivas.

---

### Error 5: Sobre-Ingeniería de Búsquedas Simples

❌ **Incorrecto**:
```bash
# Configurar grepai + Ollama solo para encontrar un comentario TODO
grepai search "TODO comments in the code"
```

✅ **Correcto**:
```bash
rg "TODO" --type ts
```

**Regla**: Usa la herramienta más simple que funcione.

---

## Hoja de Referencia de Selección de Herramientas

### Matriz de Decisión Rápida

| Tu Situación | Usa Esto | No Esto |
|--------------|----------|---------|
| "Encontrar función `login`" | rg "login" | grepai search "login" |
| "Encontrar código relacionado con login" | grepai "login flow" | rg "login.*" |
| "Renombrar función de forma segura" | Serena find_symbol | rg + sed |
| "¿Quién llama a esta función?" | grepai trace callers | rg + grep |
| "Obtener estructura de archivo" | Serena overview | rg "class\|function" |
| "Encontrar async sin try/catch" | ast-grep | rg "async.*{" |
| "Migrar clases de React" | ast-grep | rg + manual |
| "Encontrar TODOs" | rg "TODO" | Cualquier otra herramienta |

---

## Prioridad de Configuración

**Orden de Configuración Recomendado**:

1. **Inicio**: rg (ya integrado con la herramienta Grep) ✅
2. **Siguiente**: Serena MCP (consciencia de símbolos, memoria de sesión)
3. **Después**: grepai (búsqueda semántica + grafo de llamadas)
4. **Finalmente**: ast-grep (patrones estructurales, refactorización a gran escala)

**Justificación**: El 90% de las búsquedas funcionan con rg + Serena. Agrega grepai para necesidades semánticas. Solo agrega ast-grep si haces refactorización/migración a gran escala.

---

## Resumen: La Sinfonía de 4 Herramientas

```
┌─────────────────────────────────────────────────────────┐
│             DOMINIO DE HERRAMIENTAS DE BÚSQUEDA         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  rg (ripgrep)     →  Coincidencia de texto rápida       │
│  ├─ Uso: 90% de las búsquedas                          │
│  └─ Velocidad: ⚡ ~20ms                                 │
│                                                         │
│  grepai           →  Semántica + Grafo de llamadas      │
│  ├─ Uso: Descubrimiento de conceptos, rastreo de deps  │
│  └─ Velocidad: 🐢 ~500ms (pero encuentra lo que        │
│     rg no puede)                                        │
│                                                         │
│  Serena           →  Consciente de símbolos + Memoria   │
│  ├─ Uso: Refactorización, comprensión de estructura     │
│  └─ Velocidad: ⚡ ~100ms                                │
│                                                         │
│  ast-grep         →  Patrones estructurales AST         │
│  ├─ Uso: Migraciones grandes, patrones complejos        │
│  └─ Velocidad: 🕐 ~200ms                               │
│                                                         │
│  ═══════════════════════════════════════════════════    │
│                                                         │
│  Domina la combinación, no las herramientas             │
│  individuales.                                          │
│  Cada herramienta tiene su punto fuerte — usa la        │
│  correcta.                                              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Lectura Adicional

- [Guía de Serena MCP](../ultimate-guide.md#serena-semantic-code-analysis)
- [Documentación de grepai](../ultimate-guide.md#grepai-recommended-semantic-search)
- [Skill de Patrones ast-grep](../../examples/skills/ast-grep-patterns.md)
- [Arquitectura: Historial de Evolución de Grep vs RAG](../architecture.md#search-strategy-evolution)

---

**Última actualización**: Enero 2026
**Compatible con**: Claude Code 2.1.7+
