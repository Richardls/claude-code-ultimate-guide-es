---
name: tdd-workflow
description: Flujo de trabajo y buenas prácticas de Desarrollo Guiado por Tests (TDD)
---

# Skill de Flujo de Trabajo TDD

## El Ciclo TDD

```
RED → GREEN → REFACTOR
 ↑__________________|
```

### 1. RED: Escribe un Test que Falle
- Escribe el test más pequeño que falle
- El test debe fallar por la razón correcta
- Asegúrate de que el test realmente se ejecute

### 2. GREEN: Haz que Pase
- Escribe el código mínimo para pasar el test
- No optimices todavía
- Está bien si el código es feo

### 3. REFACTOR: Limpia
- Mejora la estructura del código
- Elimina duplicación
- Mantén los tests pasando

## Buenas Prácticas de TDD

### Convención de Nombres para Tests
```
should_[expected behavior]_when_[condition]
```

Ejemplos:
- `should_return_empty_array_when_no_items`
- `should_throw_error_when_invalid_input`
- `should_calculate_total_when_items_present`

### Estructura del Test (AAA)
```typescript
it('should calculate discount when coupon applied', () => {
  // Arrange - Preparar datos de prueba
  const cart = new Cart();
  cart.addItem({ price: 100 });
  const coupon = new Coupon('10OFF', 10);

  // Act - Ejecutar el comportamiento
  cart.applyCoupon(coupon);

  // Assert - Verificar el resultado
  expect(cart.total).toBe(90);
});
```

### Aislamiento de Tests
- Cada test debe ser independiente
- Sin estado compartido entre tests
- Usa `beforeEach` para configuración común
- Limpia en `afterEach`

## Ejemplo de Flujo de Trabajo TDD

### Funcionalidad: Agregar artículo al carrito

**Paso 1: RED**
```typescript
describe('Cart', () => {
  it('should add item to cart', () => {
    const cart = new Cart();
    cart.addItem({ id: 1, name: 'Book', price: 29.99 });
    expect(cart.items).toHaveLength(1);
  });
});
```
Ejecutar test → FALLA (Cart no existe)

**Paso 2: GREEN**
```typescript
class Cart {
  items = [];

  addItem(item) {
    this.items.push(item);
  }
}
```
Ejecutar test → PASA

**Paso 3: REFACTOR**
```typescript
class Cart {
  private _items: CartItem[] = [];

  get items(): ReadonlyArray<CartItem> {
    return this._items;
  }

  addItem(item: CartItem): void {
    this._items.push(item);
  }
}
```
Ejecutar test → Sigue PASANDO

### Siguiente iteración: Calcular total
Repite el ciclo para cada nuevo comportamiento.

## Cuándo Usar TDD

### Bueno para TDD
- Lógica de negocio
- Algoritmos complejos
- Endpoints de API
- Gestión de estado
- Funciones utilitarias

### Menos Adecuado
- Maquetación de UI (mejor tests visuales)
- Migraciones de base de datos
- Integraciones externas (usa tests de integración)
- Código exploratorio/prototipo

## Errores Comunes de TDD

1. **Escribir demasiado test** - Comienza con el test más pequeño que falle
2. **Escribir demasiado código** - Solo lo suficiente para pasar
3. **Saltarse el refactor** - La deuda técnica se acumula
4. **Testear implementación** - Testea comportamiento, no detalles internos
5. **Ignorar tests que fallan** - Corrígelos o elimínalos, nunca los saltes

## Test Doubles

| Tipo | Propósito | Ejemplo |
|------|---------|---------|
| Stub | Devolver datos fijos | `jest.fn().mockReturnValue(42)` |
| Mock | Verificar interacciones | `expect(mock).toHaveBeenCalled()` |
| Spy | Rastrear llamadas | `jest.spyOn(obj, 'method')` |
| Fake | Implementación simplificada | Base de datos en memoria |
