---
name: explain
description: "Explicar código, conceptos o comportamiento del sistema con niveles de profundidad ajustables"
---

# Explicador de Código

Explica código, conceptos o comportamiento del sistema con niveles de profundidad ajustables.

## Propósito

Obtén explicaciones claras de:
- Cómo funciona un código específico
- Por qué se usan ciertos patrones
- Qué hace un sistema/módulo
- Decisiones arquitectónicas y trade-offs

## Instrucciones

### Paso 1: Determinar el Alcance

Identifica qué necesita explicación:
- **Archivo**: Estructura y propósito del archivo completo
- **Función/Método**: Detalles específicos de implementación
- **Concepto**: Patrón arquitectónico o decisión de diseño
- **Flujo**: Cómo se mueven los datos/control a través del sistema

### Paso 2: Evaluar la Complejidad

```
Simple (lectura de 1-2 min)     → Resumen rápido, solo puntos clave
Standard (lectura de 3-5 min)   → Propósito, cómo funciona, decisiones clave
Deep (lectura de 10+ min)       → Desglose completo, alternativas, trade-offs
```

### Paso 3: Recopilar Contexto

```bash
# For file explanations
head -50 "$FILE"  # See imports and structure

# For function explanations
grep -A 30 "function $NAME\|def $NAME\|fn $NAME" "$FILE"

# For module explanations
ls -la "$DIR"
cat "$DIR/index.ts" 2>/dev/null || cat "$DIR/__init__.py" 2>/dev/null
```

### Paso 4: Estructurar la Explicación

## Formato de Salida

---

### 📖 Explicación: [Objetivo]

**Alcance**: [archivo/función/concepto/flujo]
**Profundidad**: [simple/standard/deep]

### Qué Hace

[1-3 oraciones describiendo el propósito]

### Cómo Funciona

[Desglose paso a paso apropiado al nivel de profundidad]

### Decisiones Clave

| Decisión | Por qué | Alternativa |
|----------|---------|-------------|
| [elección hecha] | [razonamiento] | [qué más podría funcionar] |

### Ejemplo de Uso

```typescript
// How to use this correctly
```

### Código Relacionado

- `path/to/related.ts` - [relación]
- `path/to/dependency.ts` - [relación]

### 💡 Notas de Aprendizaje (si se usa el flag --learn)

[Contexto adicional para entender el patrón más amplio]

---

## Niveles de Profundidad

### Simple (`/explain --simple`)

```markdown
**validateUser()** verifica si el objeto de usuario tiene los campos requeridos
(email, password) y retorna un booleano. Usa regex para el formato de email.
```

### Standard (`/explain` - por defecto)

```markdown
**validateUser(user: User): ValidationResult**

**Propósito**: Valida la entrada del usuario antes de operaciones en la base de datos.

**Flujo**:
1. Verifica que existan los campos requeridos (email, password)
2. Valida el formato de email con regex
3. Verifica que la contraseña cumpla los requisitos (8+ caracteres, carácter especial)
4. Retorna { valid: boolean, errors: string[] }

**Usado por**: signup(), updateProfile()
```

### Deep (`/explain --deep`)

```markdown
[Todo lo de standard, más:]

**Decisiones de Diseño**:
- Retorna ValidationResult en lugar de lanzar excepciones para permitir validación por lotes
- Se eligió regex sobre una librería para cero dependencias
- Las reglas de contraseña son configurables vía config.ts

**Trade-offs**:
- Pro: Rápido, sin dependencias
- Contra: La validación de email por regex no cumple con RFC

**Alternativas Consideradas**:
- Schema Zod: Más potente pero agrega 50KB
- Class-validator: Mejor para decoradores pero muy orientado a OOP
```

## Ejemplos de Uso

**Explicar un archivo:**
```
/explain src/auth/middleware.ts
```

**Explicar una función:**
```
/explain the handleWebhook function in payments.ts
```

**Explicar un concepto:**
```
/explain how our event sourcing works
```

**Explicar con profundidad específica:**
```
/explain --deep the authentication flow
/explain --simple what useCallback does
```

**Explicar para aprender:**
```
/explain --learn the repository pattern used here
```

## Consejos

1. **Sé específico**: "Explica las líneas 45-60" > "Explica este archivo"
2. **Indica tu nivel**: "Soy nuevo en TypeScript" ayuda a calibrar
3. **Haz preguntas de seguimiento**: "¿Por qué no usar X en su lugar?" profundiza la comprensión
4. **Pide analogías**: "Explícalo como si conociera Python pero no TS"

$ARGUMENTS
