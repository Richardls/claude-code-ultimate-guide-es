---
name: refactor
description: "Analizar código en busca de violaciones SOLID y sugerir mejoras dirigidas"
---

# Asistente de Refactorización SOLID

Analiza código en busca de violaciones SOLID y sugiere mejoras dirigidas.

## Propósito

Identificar oportunidades de refactorización basadas en:
- Violaciones de principios SOLID
- Code smells y anti-patrones
- Métricas de complejidad
- Detección de duplicación

## Instrucciones

### Paso 1: Análisis del Alcance

Determinar el alcance de refactorización a partir del input del usuario:
- Archivo único: Análisis profundo
- Directorio: Detección de patrones entre archivos
- Función/clase: Sugerencias enfocadas de extracción

```bash
# Get file/directory stats
if [ -f "$TARGET" ]; then
  wc -l "$TARGET"
  echo "Single file analysis"
elif [ -d "$TARGET" ]; then
  find "$TARGET" -type f \( -name "*.ts" -o -name "*.js" -o -name "*.py" \) | wc -l
  echo "Directory analysis"
fi
```

### Paso 2: Detección de Violaciones SOLID

#### S - Responsabilidad Única

Buscar:
- Archivos > 300 líneas
- Funciones > 50 líneas
- Clases con > 10 métodos
- Preocupaciones mezcladas (datos + UI + lógica de negocio)

```bash
# Find large files
find . -name "*.{ts,js,py}" -exec wc -l {} + 2>/dev/null | sort -rn | head -10

# Functions with high line count (approximate)
grep -rn "function\|def \|fn " --include="*.{ts,js,py,rs}" . | head -20
```

#### O - Principio Abierto/Cerrado

Buscar:
- Sentencias switch/case sobre tipos
- Verificación repetida de tipos con if/else
- Modificaciones directas vs extensiones

#### L - Sustitución de Liskov

Buscar:
- Métodos sobrescritos que lanzan "not implemented"
- Verificaciones de tipo antes de llamadas a métodos
- Sobrescrituras de métodos vacías

#### I - Segregación de Interfaces

Buscar:
- Interfaces grandes (> 10 métodos)
- Clases implementando métodos de interfaz no utilizados
- Clases de servicio demasiado grandes

#### D - Inversión de Dependencias

Buscar:
- Instanciación directa de dependencias (`new Service()`)
- Referencias hardcodeadas a clases
- Falta de inyección de dependencias

### Paso 3: Code Smells

```bash
# Duplication patterns
grep -rn --include="*.{ts,js,py}" . 2>/dev/null | \
  awk -F: '{print $3}' | sort | uniq -c | sort -rn | head -10

# Long parameter lists (> 4 params)
grep -rn "function.*,.*,.*,.*," --include="*.{ts,js}" . 2>/dev/null | head -10

# Deep nesting (4+ levels)
grep -rn "^\s\{16,\}" --include="*.{ts,js,py}" . 2>/dev/null | head -10
```

### Paso 4: Evaluación de Complejidad

Para cada problema encontrado, evaluar:
- **Impacto**: ¿Cuánto código se ve afectado?
- **Riesgo**: ¿Qué podría romperse?
- **Esfuerzo**: ¿Líneas a cambiar, tests necesarios?

## Formato de Salida

---

### 🔧 Análisis de Refactorización

**Objetivo**: [archivo/directorio]
**Líneas Analizadas**: [cantidad]

### 📊 Tarjeta de Puntuación SOLID

| Principio | Estado | Problemas Encontrados |
|-----------|--------|----------------------|
| Responsabilidad Única | 🟡 | 3 clases grandes |
| Abierto/Cerrado | 🟢 | OK |
| Sustitución de Liskov | 🟢 | OK |
| Segregación de Interfaces | 🔴 | 2 interfaces demasiado grandes |
| Inversión de Dependencias | 🟡 | 5 instanciaciones directas |

### 🎯 Refactorizaciones Prioritarias

#### 1. [Mayor Impacto] - Extraer clase de `UserService`

**Violación**: Responsabilidad Única
**Actual**: 450 líneas manejando auth + perfil + notificaciones
**Sugerido**:
```
UserService.ts (450 lines)
    ↓ Extract
AuthService.ts (~150 lines)
ProfileService.ts (~150 lines)
NotificationService.ts (~100 lines)
```
**Riesgo**: Medio (actualizar imports)
**Tests Necesarios**: Actualizar inyección de dependencias en tests

#### 2. [Segunda Prioridad] - Reemplazar switch con polimorfismo

**Ubicación**: `src/handlers/payment.ts:45`
**Actual**:
```typescript
switch (paymentType) {
  case 'card': // 50 lines
  case 'bank': // 50 lines
  case 'crypto': // 50 lines
}
```
**Sugerido**: Patrón Strategy con interfaz `PaymentProcessor`
**Riesgo**: Bajo (cambio aislado)

### 📝 Code Smells

| Smell | Ubicación | Severidad |
|-------|-----------|-----------|
| Método Largo | `api.ts:calculateTotal` (120 líneas) | 🟠 Alta |
| Código Duplicado | `utils/*.ts` (3 bloques similares) | 🟡 Media |
| Anidamiento Profundo | `parser.ts:parse` (6 niveles) | 🟡 Media |

### 🚀 Victorias Rápidas (Bajo Riesgo, Alto Valor)

1. Extraer `validateEmail()` a utilidades compartidas (usado en 4 lugares)
2. Reemplazar números mágicos con constantes nombradas
3. Agregar retornos tempranos para reducir anidamiento en `processOrder()`

### ⚠️ Notas de Deuda Técnica

- [Elemento a rastrear para futuros sprints]

---

## Checklist de Seguridad para Refactorización

Antes de aplicar sugerencias:

- [ ] Existen tests para el código afectado
- [ ] Crear rama de funcionalidad
- [ ] Hacer commit del estado actual
- [ ] Aplicar una refactorización a la vez
- [ ] Ejecutar tests después de cada cambio
- [ ] Revisar diff antes de hacer commit

## Uso

**Analizar archivo específico:**
```
/refactor src/services/user.ts
```

**Analizar directorio:**
```
/refactor src/api/
```

**Enfocarse en principio específico:**
```
/refactor --focus=srp src/services/
```

**Con umbral de complejidad:**
```
/refactor --threshold=high
```

## Referencias

- Catálogo de Refactorización de Martin Fowler
- Clean Code de Robert C. Martin
- Principios SOLID de Robert C. Martin

$ARGUMENTS
