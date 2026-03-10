---
name: optimize
description: "Analizar y sugerir mejoras de rendimiento para código, consultas o sistemas"
---

# Optimizador de Rendimiento

Analiza y sugiere mejoras de rendimiento para código, consultas o sistemas.

## Propósito

Identificar oportunidades de optimización:
- Cuellos de botella en rendimiento de ejecución
- Problemas de uso de memoria
- Ineficiencias en consultas de base de datos
- Problemas de tamaño de bundle
- Complejidad algorítmica

## Instrucciones

### Paso 1: Identificación del Alcance

Determinar el objetivo de optimización:
- **Function**: Rendimiento de una sola función
- **Module**: Funciones/clases relacionadas
- **Query**: Optimización de consultas de base de datos
- **Bundle**: Análisis de bundle del frontend
- **System**: Optimización a nivel de arquitectura

### Paso 2: Análisis de Rendimiento

#### Análisis de Ejecución

```bash
# Find potentially slow patterns
grep -rn "forEach\|\.map\|\.filter\|\.reduce" --include="*.{ts,js}" . | head -20

# Find nested loops (O(n²) potential)
grep -rn "for.*for\|\.forEach.*\.forEach\|\.map.*\.map" --include="*.{ts,js}" . | head -10

# Find sync operations that could be async
grep -rn "readFileSync\|writeFileSync\|execSync" --include="*.{ts,js}" . | head -10
```

#### Análisis de Memoria

```bash
# Large array operations
grep -rn "new Array\|Array\.from\|\.concat\|spread" --include="*.{ts,js}" . | head -10

# Potential memory leaks (event listeners, intervals)
grep -rn "addEventListener\|setInterval\|setTimeout" --include="*.{ts,js}" . | head -10
```

#### Análisis de Consultas de Base de Datos

```bash
# N+1 query patterns
grep -rn "await.*find\|await.*query" --include="*.{ts,js}" . | head -15

# Missing indexes hints
grep -rn "WHERE\|ORDER BY\|GROUP BY" --include="*.{ts,js,sql}" . | head -15
```

#### Análisis de Bundle

```bash
# Check bundle size (if applicable)
[ -f "package.json" ] && npm run build 2>/dev/null && ls -lh dist/*.js 2>/dev/null

# Large dependencies
[ -f "package.json" ] && cat package.json | jq '.dependencies | keys[]' | head -20
```

### Paso 3: Priorización

Clasificar hallazgos por:
1. **Impacto**: ¿Cuánto mejorará el rendimiento?
2. **Esfuerzo**: ¿Qué tan difícil es la corrección?
3. **Riesgo**: ¿Qué podría romperse?

## Formato de Salida

---

### ⚡ Análisis de Rendimiento

**Objetivo**: [archivo/módulo/sistema]
**Fecha de Análisis**: [timestamp]

### 📊 Métricas Actuales (si son medibles)

| Métrica | Actual | Objetivo | Brecha |
|---------|--------|----------|--------|
| Tiempo de respuesta | Xms | <Yms | -Z% necesario |
| Uso de memoria | XMB | <YMB | -Z% necesario |
| Tamaño de bundle | XKB | <YKB | -Z% necesario |

### 🔴 Problemas Críticos

#### 1. [Título del Problema] - [Ubicación]

**Problema**: [Qué es lento y por qué]

**Actual**:
```typescript
// O(n²) - nested loops
users.forEach(user => {
  permissions.forEach(perm => {
    if (user.id === perm.userId) { ... }
  });
});
```

**Optimizado**:
```typescript
// O(n) - Map lookup
const permMap = new Map(permissions.map(p => [p.userId, p]));
users.forEach(user => {
  const perm = permMap.get(user.id);
  if (perm) { ... }
});
```

**Impacto**: ~10x más rápido para 1000 usuarios
**Esfuerzo**: Bajo (5 min)
**Riesgo**: Bajo

### 🟠 Prioridad Alta

| Problema | Ubicación | Impacto | Esfuerzo |
|----------|-----------|---------|----------|
| [descripción] | file:line | [estimación] | [tiempo] |

### 🟡 Prioridad Media

| Problema | Ubicación | Impacto | Esfuerzo |
|----------|-----------|---------|----------|
| [descripción] | file:line | [estimación] | [tiempo] |

### 💡 Victorias Rápidas

1. [Cambio pequeño con buen impacto]
2. [Otra optimización rápida]
3. [Fruta al alcance de la mano]

### 📈 Hoja de Ruta de Optimización

```
Semana 1: Correcciones críticas (elementos 1-3)
Semana 2: Prioridad alta (elementos 4-6)
Semana 3: Medir y validar mejoras
```

---

## Patrones Comunes

### Operaciones con Arrays

| Patrón | Problema | Solución |
|--------|----------|----------|
| `arr.filter().map()` | Dos iteraciones | Un solo `reduce()` o `flatMap()` |
| `arr.find()` en bucle | O(n²) | Construir Map/Set primero |
| `[...arr1, ...arr2]` | Asignación de memoria | `arr1.concat(arr2)` o push |

### Base de Datos

| Patrón | Problema | Solución |
|--------|----------|----------|
| Loop con await | Consultas N+1 | Consulta por lotes con `IN` |
| `SELECT *` | Sobre-carga de datos | Seleccionar solo columnas necesarias |
| WHERE sin índice | Escaneo completo de tabla | Agregar índice compuesto |

### React/Frontend

| Patrón | Problema | Solución |
|--------|----------|----------|
| Funciones inline en JSX | Re-renderizados | `useCallback` |
| Renderizado de listas grandes | Saturación del DOM | Virtualización |
| Imágenes sin optimizar | LCP lento | Next/Image, lazy loading |

### Node.js

| Patrón | Problema | Solución |
|--------|----------|----------|
| Operaciones sync de archivos | Bloquea el event loop | Alternativas async |
| JSON.parse de archivos grandes | Pico de memoria | Parser con streaming |
| Sin connection pooling | Overhead de conexiones | Pool con pg-pool, etc. |

## Uso

**Analizar archivo específico:**
```
/optimize src/services/user.ts
```

**Enfocarse en un área específica:**
```
/optimize --queries src/repositories/
/optimize --bundle
/optimize --memory src/workers/
```

**Con métricas objetivo:**
```
/optimize --target=100ms src/api/search.ts
```

**Escaneo rápido:**
```
/optimize --quick
```

## Notas

- Las mediciones superan a las suposiciones: haz profiling antes de optimizar
- La optimización prematura es la raíz de todo mal (Knuth)
- Enfócate en las rutas calientes: optimiza lo que se ejecuta con frecuencia
- Considera las compensaciones: velocidad vs legibilidad vs mantenibilidad

$ARGUMENTS
