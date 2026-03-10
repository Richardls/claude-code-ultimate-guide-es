---
name: generate-tests
description: "Generar tests completos para el código especificado"
---

# Generar Tests

Genera tests completos para el código especificado.

## Instrucciones

1. Lee los archivos objetivo
2. Identifica las unidades testeables (funciones, clases, métodos)
3. Genera tests siguiendo las convenciones del proyecto
4. Asegura alta cobertura de casos límite

## Proceso de Generación de Tests

### 1. Analizar el Objetivo
- Identificar interfaces públicas
- Entender dependencias
- Notar casos límite y condiciones de frontera

### 2. Detectar el Framework de Tests
Busca:
- `jest.config.js` → Jest
- `vitest.config.ts` → Vitest
- `pytest.ini` → pytest
- `mocha` en package.json → Mocha

### 3. Generar Tests
Sigue las convenciones del framework detectado.

## Categorías de Tests

### Camino Feliz
Comportamiento normal esperado con entrada válida.

### Casos Límite
- Entradas vacías
- Valores null/undefined
- Valores de frontera (0, -1, MAX_INT)
- Un solo elemento vs múltiples elementos

### Casos de Error
- Tipos de entrada inválidos
- Parámetros requeridos faltantes
- Fallas de red/IO
- Escenarios de timeout

### Puntos de Integración
- Interacciones con base de datos
- Llamadas a APIs externas
- Operaciones del sistema de archivos

## Formato de Salida

```typescript
describe('[ComponentName]', () => {
  describe('[methodName]', () => {
    // Happy path
    it('should [expected behavior] when [condition]', () => {
      // Arrange
      // Act
      // Assert
    });

    // Edge cases
    it('should handle empty input', () => {});
    it('should handle null values', () => {});

    // Error cases
    it('should throw when [invalid condition]', () => {});
  });
});
```

## Convenciones

- Una aserción por test (cuando sea práctico)
- Nombres de test descriptivos
- Patrón AAA (Arrange-Act-Assert)
- Sin interdependencia entre tests
- Mockear dependencias externas

## Uso

```
/generate-tests src/utils/calculator.ts
/generate-tests src/services/
```

$ARGUMENTS
