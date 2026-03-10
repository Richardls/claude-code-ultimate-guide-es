---
title: "Patrones de Diseño Creational"
description: "Referencia para Singleton, Factory, Builder, Prototype y otros patrones de creación de objetos"
tags: [reference, design-patterns, architecture]
---

# Patrones de Diseño Creational

Patrones que tratan con mecanismos de creación de objetos, intentando crear objetos de manera adecuada a la situación.

## Singleton

### Definición
Asegura que una clase tenga solo una instancia y proporciona un punto de acceso global a ella.

### Cuándo Usar
- [x] Se necesita exactamente una instancia de una clase (configuración, logging, conexión a base de datos)
- [x] Se requiere acceso controlado a un único objeto
- [x] La instancia debería ser extensible mediante herencia

**Advertencia**: Frecuentemente sobreutilizado. Considera primero la inyección de dependencias o alternativas basadas en context.

### Firma TypeScript
```typescript
class Singleton {
  private static instance: Singleton;
  private constructor() {
    // Private constructor prevents instantiation
  }

  public static getInstance(): Singleton {
    if (!Singleton.instance) {
      Singleton.instance = new Singleton();
    }
    return Singleton.instance;
  }

  public someMethod(): void {
    // Business logic
  }
}

// Usage
const instance = Singleton.getInstance();
```

### Alternativas Nativas de Stack

**React**:
```typescript
// En lugar de Singleton, usa Context
const ConfigContext = createContext<Config>(defaultConfig);

export const ConfigProvider = ({ children }: Props) => {
  const [config] = useState(() => loadConfig());
  return <ConfigContext.Provider value={config}>{children}</ConfigContext.Provider>;
};
```

**Angular**:
```typescript
// Servicio inyectable (singleton por defecto)
@Injectable({ providedIn: 'root' })
export class ConfigService {
  // Automáticamente singleton vía DI
}
```

**NestJS**:
```typescript
@Injectable() // Scope por defecto es SINGLETON
export class AppService {}
```

### Marcadores de Detección
- `private constructor`
- Método `static getInstance()`
- Campo `private static instance`
- Verificación de inicialización lazy: `if (!instance)`

### Code Smells que Resuelve
- **Acceso a estado global**: Proporciona acceso controlado en lugar de variables globales dispersas
- **Múltiples instancias de recurso compartido**: Asegura una única conexión a BD, objeto de config, etc.

### Errores Comunes
- **Difícil de testear**: Los métodos estáticos y estado global dificultan las pruebas unitarias
  - *Solución*: Usa inyección de dependencias en su lugar, o proporciona `resetInstance()` para tests
- **Problemas de thread-safety**: (Menos relevante en el modelo single-threaded de JavaScript, pero importante para workers de Node.js)
- **Dependencias ocultas**: Las clases que usan `getInstance()` tienen acoplamiento oculto
- **Viola Responsabilidad Única**: Frecuentemente gestiona tanto la creación de instancia como la lógica de negocio

### Criterios de Evaluación
- **Testeabilidad**: 3/10 (difícil de mockear, estado global)
- **Thread-safety**: 7/10 (menos crítico en JS)
- **Extensibilidad**: 5/10 (la herencia es compleja)

---

## Factory Method

### Definición
Define una interfaz para crear un objeto, pero deja que las subclases decidan qué clase instanciar.

### Cuándo Usar
- [x] Una clase no puede anticipar el tipo de objetos que necesita crear
- [x] Una clase quiere que sus subclases especifiquen los objetos que crea
- [x] Centralizar la lógica de creación de objetos para evitar duplicación
- [x] Se necesita desacoplar la creación del objeto de su uso

### Firma TypeScript
```typescript
// Product interface
interface Product {
  operation(): string;
}

// Concrete products
class ConcreteProductA implements Product {
  operation(): string {
    return 'Product A';
  }
}

class ConcreteProductB implements Product {
  operation(): string {
    return 'Product B';
  }
}

// Creator (Factory)
abstract class Creator {
  // Factory method
  abstract createProduct(): Product;

  // Business logic using the product
  someOperation(): string {
    const product = this.createProduct();
    return `Creator: ${product.operation()}`;
  }
}

// Concrete creators
class CreatorA extends Creator {
  createProduct(): Product {
    return new ConcreteProductA();
  }
}

class CreatorB extends Creator {
  createProduct(): Product {
    return new ConcreteProductB();
  }
}

// Usage
const creator: Creator = new CreatorA();
console.log(creator.someOperation());
```

### Alternativa Moderna en TypeScript
```typescript
// Enfoque más simple sin herencia
type ProductType = 'A' | 'B';

function createProduct(type: ProductType): Product {
  switch (type) {
    case 'A': return new ConcreteProductA();
    case 'B': return new ConcreteProductB();
  }
}
```

### Marcadores de Detección
- Método llamado `create*()` que retorna interfaz/clase abstracta
- `abstract createProduct()` en clase base
- Las subclases sobreescriben el factory method
- `switch` o `if-else` sobre parámetro type/kind

### Code Smells que Resuelve
- **Acoplamiento fuerte a clases concretas**: El código cliente depende de la interfaz, no de la implementación
- **Duplicación de lógica de instanciación**: Centralizada en el factory method
- **Sentencias switch dispersas**: Consolidadas en un solo lugar

### Errores Comunes
- **Confusión con Simple Factory**: Factory Method usa herencia; Simple Factory usa composición
- **Demasiados parámetros**: Debería crear objetos con configuración por defecto
- **Olvidar hacer el factory method abstracto**: Anula el propósito de la especialización de subclases

### Criterios de Evaluación
- **Testeabilidad**: 8/10 (fácil de mockear productos)
- **Flexibilidad**: 9/10 (nuevos productos no modifican código existente)
- **Complejidad**: 6/10 (agrega jerarquía de herencia)

---

## Abstract Factory

### Definición
Proporciona una interfaz para crear familias de objetos relacionados o dependientes sin especificar sus clases concretas.

### Cuándo Usar
- [x] El sistema debería ser independiente de cómo se crean sus productos
- [x] El sistema debería configurarse con una de múltiples familias de productos
- [x] La familia de objetos de producto relacionados debe usarse junta
- [x] Quieres proporcionar una librería de productos y revelar solo interfaces

### Firma TypeScript
```typescript
// Abstract products
interface AbstractProductA {
  usefulFunctionA(): string;
}

interface AbstractProductB {
  usefulFunctionB(): string;
  anotherFunctionB(collaborator: AbstractProductA): string;
}

// Concrete products - Family 1
class ConcreteProductA1 implements AbstractProductA {
  usefulFunctionA(): string {
    return 'Product A1';
  }
}

class ConcreteProductB1 implements AbstractProductB {
  usefulFunctionB(): string {
    return 'Product B1';
  }

  anotherFunctionB(collaborator: AbstractProductA): string {
    return `B1 collaborating with ${collaborator.usefulFunctionA()}`;
  }
}

// Concrete products - Family 2
class ConcreteProductA2 implements AbstractProductA {
  usefulFunctionA(): string {
    return 'Product A2';
  }
}

class ConcreteProductB2 implements AbstractProductB {
  usefulFunctionB(): string {
    return 'Product B2';
  }

  anotherFunctionB(collaborator: AbstractProductA): string {
    return `B2 collaborating with ${collaborator.usefulFunctionA()}`;
  }
}

// Abstract factory
interface AbstractFactory {
  createProductA(): AbstractProductA;
  createProductB(): AbstractProductB;
}

// Concrete factories
class ConcreteFactory1 implements AbstractFactory {
  createProductA(): AbstractProductA {
    return new ConcreteProductA1();
  }

  createProductB(): AbstractProductB {
    return new ConcreteProductB1();
  }
}

class ConcreteFactory2 implements AbstractFactory {
  createProductA(): AbstractProductA {
    return new ConcreteProductA2();
  }

  createProductB(): AbstractProductB {
    return new ConcreteProductB2();
  }
}

// Client code
function clientCode(factory: AbstractFactory) {
  const productA = factory.createProductA();
  const productB = factory.createProductB();

  console.log(productB.anotherFunctionB(productA));
}

// Usage
clientCode(new ConcreteFactory1());
clientCode(new ConcreteFactory2());
```

### Marcadores de Detección
- Múltiples métodos `create*()` en la interfaz factory
- Familias de productos relacionados (ej., Button + Checkbox para Windows/Mac)
- Las implementaciones factory retornan diferentes familias de productos
- Interfaz con 2+ factory methods

### Code Smells que Resuelve
- **Familias de productos inconsistentes**: Asegura que se creen productos compatibles juntos (Windows Button + Windows Checkbox, no mezclados)
- **Lógica de creación dispersa**: Centraliza la creación de objetos relacionados

### Errores Comunes
- **Sobre-ingeniería**: Frecuentemente demasiado complejo para escenarios simples; Factory Method puede ser suficiente
- **Familias de productos rígidas**: Agregar nuevos tipos de productos requiere cambiar todas las factories
- **Confusión con Factory Method**: Abstract Factory crea familias; Factory Method crea un tipo de producto

### Criterios de Evaluación
- **Testeabilidad**: 8/10 (las factories se mockean fácilmente)
- **Consistencia**: 10/10 (garantiza productos compatibles)
- **Complejidad**: 4/10 (alta complejidad, muchas clases)

---

## Builder

### Definición
Separa la construcción de un objeto complejo de su representación, permitiendo la construcción paso a paso.

### Cuándo Usar
- [x] El objeto tiene muchos parámetros opcionales (>4)
- [x] El proceso de construcción debería permitir diferentes representaciones
- [x] Se necesita construir objetos complejos paso a paso
- [x] Se quiere evitar el anti-patrón de "constructor telescópico"

### Firma TypeScript
```typescript
// Product
class House {
  public walls: string = '';
  public doors: number = 0;
  public windows: number = 0;
  public roof: string = '';
  public garage: boolean = false;
  public pool: boolean = false;

  public describe(): string {
    return `House with ${this.walls} walls, ${this.doors} doors, ${this.windows} windows, ${this.roof} roof, garage: ${this.garage}, pool: ${this.pool}`;
  }
}

// Builder
class HouseBuilder {
  private house: House;

  constructor() {
    this.house = new House();
  }

  public setWalls(walls: string): this {
    this.house.walls = walls;
    return this;
  }

  public setDoors(doors: number): this {
    this.house.doors = doors;
    return this;
  }

  public setWindows(windows: number): this {
    this.house.windows = windows;
    return this;
  }

  public setRoof(roof: string): this {
    this.house.roof = roof;
    return this;
  }

  public addGarage(): this {
    this.house.garage = true;
    return this;
  }

  public addPool(): this {
    this.house.pool = true;
    return this;
  }

  public build(): House {
    const result = this.house;
    this.house = new House(); // Reset for next build
    return result;
  }
}

// Usage
const house = new HouseBuilder()
  .setWalls('brick')
  .setDoors(2)
  .setWindows(6)
  .setRoof('tile')
  .addGarage()
  .build();
```

### Alternativa Moderna en TypeScript (Builder Type-Safe)
```typescript
// Seguridad de tipos progresiva: cada paso desbloquea el siguiente
type HouseBuilderState<
  TWalls extends boolean = false,
  TRoof extends boolean = false
> = {
  setWalls: TWalls extends true ? never : (walls: string) => HouseBuilderState<true, TRoof>;
  setRoof: TRoof extends true ? never : (roof: string) => HouseBuilderState<TWalls, true>;
  build: TWalls extends true ? (TRoof extends true ? () => House : never) : never;
};
```

### Marcadores de Detección
- Encadenamiento de métodos (retorna `this` o tipo builder)
- Método `build()` que retorna el producto final
- Métodos `with*()` o `set*()`
- Campos opcionales establecidos incrementalmente

### Code Smells que Resuelve
- **Constructor telescópico**: Constructor con muchos parámetros
  ```typescript
  // Malo
  new House(walls, doors, windows, roof, garage, pool, garden, basement, ...);

  // Bueno con Builder
  new HouseBuilder().setWalls('brick').setRoof('tile').build();
  ```
- **Orden de parámetros poco claro**: Los métodos con nombre hacen la intención clara
- **Complejidad de parámetros opcionales**: Builder maneja funcionalidades opcionales elegantemente

### Errores Comunes
- **Builder mutable**: Reutilizar el builder puede llevar a estado inesperado
  - *Solución*: Resetear estado interno después de `build()`
- **Builder incompleto**: No validar campos requeridos en `build()`
  - *Solución*: Usar tipos TypeScript para forzar pasos requeridos
- **Demasiado simple para el patrón**: Si hay <4 parámetros, un constructor u object literal puede ser más simple

### Criterios de Evaluación
- **Testeabilidad**: 9/10 (fácil de crear fixtures de test)
- **Legibilidad**: 10/10 (interfaz fluida es auto-documentada)
- **Complejidad**: 7/10 (agrega clase builder)

---

## Prototype

### Definición
Crea nuevos objetos copiando un objeto existente (prototipo) en lugar de crear desde cero.

### Cuándo Usar
- [x] La creación de objetos es costosa (inicialización compleja, consultas a BD)
- [x] Se necesita evitar la herencia solo para cambiar la inicialización
- [x] El sistema debería ser independiente de cómo se crean los productos
- [x] Las clases a instanciar se especifican en tiempo de ejecución

### Firma TypeScript
```typescript
// Prototype interface
interface Prototype {
  clone(): Prototype;
}

// Concrete prototype
class ConcretePrototype implements Prototype {
  public field: number;
  public complexObject: { data: string };

  constructor(field: number, complexObject: { data: string }) {
    this.field = field;
    this.complexObject = complexObject;
  }

  // Shallow clone
  public clone(): ConcretePrototype {
    return Object.create(this);
  }

  // Deep clone
  public deepClone(): ConcretePrototype {
    return new ConcretePrototype(
      this.field,
      { data: this.complexObject.data } // Clone nested objects
    );
  }
}

// Usage
const original = new ConcretePrototype(42, { data: 'important' });
const shallowCopy = original.clone();
const deepCopy = original.deepClone();

// Shallow copy shares nested objects
shallowCopy.complexObject.data = 'modified';
console.log(original.complexObject.data); // 'modified' (!)

// Deep copy is independent
deepCopy.field = 99;
console.log(original.field); // 42 (unchanged)
```

### Alternativas Modernas de JavaScript
```typescript
// Spread operator (shallow)
const copy1 = { ...original };

// Object.assign (shallow)
const copy2 = Object.assign({}, original);

// structuredClone (deep, navegadores modernos/Node 17+)
const copy3 = structuredClone(original);

// JSON (deep, pero limitado: sin funciones, undefined, etc.)
const copy4 = JSON.parse(JSON.stringify(original));
```

### Marcadores de Detección
- Método `clone()`
- `Object.create()`
- `structuredClone()`
- Patrón `JSON.parse(JSON.stringify())`
- Operador spread `{ ...obj }`

### Code Smells que Resuelve
- **Inicialización costosa**: Clonar en lugar de re-inicializar
- **Grafos de objetos complejos**: La clonación preserva las relaciones
- **Especificación de tipo en runtime**: Clonar prototipo en lugar de hardcodear tipos

### Errores Comunes
- **Confusión shallow vs deep clone**: El shallow clone comparte objetos anidados
  ```typescript
  // Peligroso si los objetos anidados se modifican
  const shallow = { ...original };
  ```
- **Referencias circulares**: `JSON.stringify` falla con referencias circulares
  - *Solución*: Usa `structuredClone()` o lógica de clonación personalizada
- **Clonar métodos/funciones**: Algunos enfoques pierden los métodos
  ```typescript
  JSON.parse(JSON.stringify(obj)); // ¡Pierde todos los métodos!
  ```
- **No clonar estado privado**: Asegurar que todo el estado necesario se copie

### Criterios de Evaluación
- **Rendimiento**: 9/10 (más rápido que re-inicialización)
- **Simplicidad**: 7/10 (clonación shallow vs deep es complicada)
- **Confiabilidad**: 6/10 (fácil de equivocarse con objetos anidados)

---

## Tabla Resumen

| Patrón | Complejidad | Frecuencia de Uso | Beneficio Principal |
|--------|------------|-------------------|---------------------|
| Singleton | Baja | Alta | Control de acceso global |
| Factory Method | Media | Alta | Desacopla creación del uso |
| Abstract Factory | Alta | Media | Familias de productos consistentes |
| Builder | Media | Alta | Construcción fluida de objetos complejos |
| Prototype | Baja | Baja | Clonación eficiente |

## Mejores Prácticas

1. **Preferir composición sobre herencia**: Factory y Builder frecuentemente son mejores que Singleton
2. **Usar alternativas nativas del stack**: React Context > Singleton, DI > getInstance()
3. **Aprovechar TypeScript**: Usar genéricos y restricciones de tipo para builders type-safe
4. **Diseño amigable con tests**: Evitar Singleton; usar inyección de dependencias
5. **Simplicidad primero**: No uses Abstract Factory cuando Factory Method sea suficiente

## Referencias

- *Design Patterns: Elements of Reusable Object-Oriented Software* (Gang of Four)
- *Effective TypeScript* de Dan Vanderkam
- [Refactoring Guru: Creational Patterns](https://refactoring.guru/design-patterns/creational-patterns)
