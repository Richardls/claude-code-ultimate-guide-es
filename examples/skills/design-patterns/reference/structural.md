---
title: "Patrones de Diseño Structural"
description: "Referencia para Adapter, Decorator, Facade, Proxy y otros patrones de composición"
tags: [reference, design-patterns, architecture]
---

# Patrones de Diseño Structural

Patrones que tratan con la composición de objetos y las relaciones entre entidades, proporcionando formas de ensamblar objetos y clases en estructuras más grandes.

## Adapter

### Definición
Convierte la interfaz de una clase en otra interfaz que los clientes esperan, permitiendo que interfaces incompatibles trabajen juntas.

### Cuándo Usar
- [x] Quieres usar una clase existente con una interfaz incompatible
- [x] Necesitas integrar librerías de terceros con diferentes interfaces
- [x] Quieres crear una clase reutilizable que coopere con clases no relacionadas
- [x] Código legado debe funcionar con nuevos sistemas

### Firma TypeScript
```typescript
// Target interface (what client expects)
interface Target {
  request(): string;
}

// Adaptee (existing incompatible class)
class Adaptee {
  specificRequest(): string {
    return '.eetpadA eht fo roivaheb laicepS';
  }
}

// Adapter (makes Adaptee compatible with Target)
class Adapter implements Target {
  private adaptee: Adaptee;

  constructor(adaptee: Adaptee) {
    this.adaptee = adaptee;
  }

  public request(): string {
    const result = this.adaptee.specificRequest().split('').reverse().join('');
    return `Adapter: ${result}`;
  }
}

// Client code
function clientCode(target: Target) {
  console.log(target.request());
}

// Usage
const adaptee = new Adaptee();
const adapter = new Adapter(adaptee);
clientCode(adapter);
```

### Ejemplo del Mundo Real: Integración de Librería de Terceros
```typescript
// Third-party library (can't modify)
class XMLDataProvider {
  getXMLData(): string {
    return '<data><item>1</item></data>';
  }
}

// Your application expects JSON
interface JSONDataProvider {
  getJSONData(): object;
}

// Adapter
class XMLToJSONAdapter implements JSONDataProvider {
  constructor(private xmlProvider: XMLDataProvider) {}

  getJSONData(): object {
    const xml = this.xmlProvider.getXMLData();
    // Convert XML to JSON (simplified)
    return { data: { item: '1' } };
  }
}

// Usage
const xmlProvider = new XMLDataProvider();
const adapter = new XMLToJSONAdapter(xmlProvider);
const data = adapter.getJSONData();
```

### Marcadores de Detección
- La clase implementa la interfaz objetivo
- Mantiene referencia al adaptee
- Delega al adaptee con conversión de interfaz
- Nombres como `*Adapter`, `*Wrapper`

### Code Smells que Resuelve
- **Interfaces incompatibles**: Hace compatible código legado o de terceros
- **Proliferación de interfaces**: Un solo adapter vs modificar múltiples llamadas del cliente

### Errores Comunes
- **Adapters bidireccionales**: La conversión en ambas direcciones es compleja; crea dos adapters
- **Cadenas de adapters**: Múltiples adapters en secuencia indican problemas de diseño
- **Sobreuso en código nuevo**: Diseña interfaces compatibles desde el inicio

---

## Bridge

### Definición
Desacopla una abstracción de su implementación para que ambas puedan variar independientemente.

### Cuándo Usar
- [x] Quieres evitar un enlace permanente entre abstracción e implementación
- [x] Tanto abstracciones como implementaciones deberían ser extensibles por herencia
- [x] Los cambios en la implementación no deberían afectar a los clientes
- [x] Quieres compartir implementación entre múltiples objetos (similar a Flyweight)

### Firma TypeScript
```typescript
// Implementation interface
interface Implementation {
  operationImpl(): string;
}

// Concrete implementations
class ConcreteImplementationA implements Implementation {
  operationImpl(): string {
    return 'ConcreteImplementationA';
  }
}

class ConcreteImplementationB implements Implementation {
  operationImpl(): string {
    return 'ConcreteImplementationB';
  }
}

// Abstraction
class Abstraction {
  constructor(protected implementation: Implementation) {}

  public operation(): string {
    return `Abstraction: ${this.implementation.operationImpl()}`;
  }
}

// Refined abstraction
class ExtendedAbstraction extends Abstraction {
  public operation(): string {
    return `ExtendedAbstraction: ${this.implementation.operationImpl()}`;
  }
}

// Usage
const implA = new ConcreteImplementationA();
const abstraction1 = new Abstraction(implA);
console.log(abstraction1.operation());

const implB = new ConcreteImplementationB();
const abstraction2 = new ExtendedAbstraction(implB);
console.log(abstraction2.operation());
```

### Ejemplo del Mundo Real: Componentes UI con Múltiples Renderizadores
```typescript
// Implementation: Renderers
interface Renderer {
  renderCircle(radius: number): string;
  renderSquare(side: number): string;
}

class VectorRenderer implements Renderer {
  renderCircle(radius: number): string {
    return `Drawing circle (vector) with radius ${radius}`;
  }
  renderSquare(side: number): string {
    return `Drawing square (vector) with side ${side}`;
  }
}

class RasterRenderer implements Renderer {
  renderCircle(radius: number): string {
    return `Drawing circle (pixels) with radius ${radius}`;
  }
  renderSquare(side: number): string {
    return `Drawing square (pixels) with side ${side}`;
  }
}

// Abstraction: Shapes
abstract class Shape {
  constructor(protected renderer: Renderer) {}
  abstract draw(): string;
}

class Circle extends Shape {
  constructor(renderer: Renderer, private radius: number) {
    super(renderer);
  }
  draw(): string {
    return this.renderer.renderCircle(this.radius);
  }
}

class Square extends Shape {
  constructor(renderer: Renderer, private side: number) {
    super(renderer);
  }
  draw(): string {
    return this.renderer.renderSquare(this.side);
  }
}

// Usage: Can mix any shape with any renderer
const vectorCircle = new Circle(new VectorRenderer(), 5);
const rasterSquare = new Square(new RasterRenderer(), 10);
```

### Marcadores de Detección
- La abstracción mantiene referencia a la interfaz de implementación
- El constructor inyecta la implementación
- Dos jerarquías paralelas (abstracción e implementación)

### Errores Comunes
- **Confusión con Adapter**: Bridge es en tiempo de diseño; Adapter es corrección en runtime
- **Sobre-ingeniería de escenarios simples**: Úsalo solo cuando ambas jerarquías necesiten variar

---

## Composite

### Definición
Compone objetos en estructuras de árbol para representar jerarquías parte-todo, permitiendo que los clientes traten objetos individuales y composiciones de forma uniforme.

### Cuándo Usar
- [x] Quieres representar jerarquías parte-todo de objetos
- [x] Quieres que los clientes ignoren la diferencia entre composiciones y objetos individuales
- [x] Las estructuras de árbol son naturales para el dominio (sistemas de archivos, componentes UI, organigramas)

### Firma TypeScript
```typescript
// Component interface
interface Component {
  operation(): string;
  add?(component: Component): void;
  remove?(component: Component): void;
  getChild?(index: number): Component;
}

// Leaf (no children)
class Leaf implements Component {
  constructor(private name: string) {}

  operation(): string {
    return this.name;
  }
}

// Composite (has children)
class Composite implements Component {
  private children: Component[] = [];

  constructor(private name: string) {}

  add(component: Component): void {
    this.children.push(component);
  }

  remove(component: Component): void {
    const index = this.children.indexOf(component);
    if (index !== -1) {
      this.children.splice(index, 1);
    }
  }

  getChild(index: number): Component {
    return this.children[index];
  }

  operation(): string {
    const results = this.children.map(child => child.operation());
    return `${this.name}(${results.join(', ')})`;
  }
}

// Usage
const tree = new Composite('root');
const branch1 = new Composite('branch1');
branch1.add(new Leaf('leaf1'));
branch1.add(new Leaf('leaf2'));

const branch2 = new Composite('branch2');
branch2.add(new Leaf('leaf3'));

tree.add(branch1);
tree.add(branch2);
tree.add(new Leaf('leaf4'));

console.log(tree.operation());
// Output: root(branch1(leaf1, leaf2), branch2(leaf3), leaf4)
```

### Ejemplo del Mundo Real: Sistema de Archivos
```typescript
interface FileSystemComponent {
  getName(): string;
  getSize(): number;
  print(indent: string): void;
}

class File implements FileSystemComponent {
  constructor(private name: string, private size: number) {}

  getName(): string {
    return this.name;
  }

  getSize(): number {
    return this.size;
  }

  print(indent: string): void {
    console.log(`${indent}📄 ${this.name} (${this.size} bytes)`);
  }
}

class Directory implements FileSystemComponent {
  private children: FileSystemComponent[] = [];

  constructor(private name: string) {}

  add(component: FileSystemComponent): void {
    this.children.push(component);
  }

  getName(): string {
    return this.name;
  }

  getSize(): number {
    return this.children.reduce((sum, child) => sum + child.getSize(), 0);
  }

  print(indent: string): void {
    console.log(`${indent}📁 ${this.name} (${this.getSize()} bytes)`);
    this.children.forEach(child => child.print(indent + '  '));
  }
}

// Usage
const root = new Directory('root');
const home = new Directory('home');
home.add(new File('photo.jpg', 2048));
home.add(new File('document.pdf', 4096));

const work = new Directory('work');
work.add(new File('report.docx', 8192));

root.add(home);
root.add(work);
root.print('');
```

### Marcadores de Detección
- Estructura de árbol con interfaz uniforme
- Colección de componentes hijos
- Métodos `add()`, `remove()`, `getChild()`
- Llamadas de operación recursivas

### Code Smells que Resuelve
- **Verificación de tipo para composición vs hoja**: La interfaz uniforme elimina verificaciones `instanceof`
- **Manejo diferente para partes vs totalidades**: Los clientes tratan ambos de forma uniforme

### Errores Comunes
- **Violar uniformidad**: Leaf y Composite deben tener la misma interfaz
- **Gestión incorrecta de hijos**: No manejar la eliminación correctamente
- **Recursión profunda**: Puede causar stack overflow en árboles muy profundos

---

## Decorator

### Definición
Adjunta responsabilidades adicionales a un objeto dinámicamente, proporcionando una alternativa flexible a la herencia para extender funcionalidad.

### Cuándo Usar
- [x] Necesitas agregar responsabilidades a objetos dinámicamente y de forma transparente
- [x] Las responsabilidades pueden retirarse
- [x] La extensión por herencia es impráctica (muchas combinaciones posibles)
- [x] Quieres agregar funcionalidades incrementalmente

### Firma TypeScript
```typescript
// Component interface
interface Component {
  operation(): string;
}

// Concrete component
class ConcreteComponent implements Component {
  operation(): string {
    return 'ConcreteComponent';
  }
}

// Base decorator
abstract class Decorator implements Component {
  constructor(protected component: Component) {}

  operation(): string {
    return this.component.operation();
  }
}

// Concrete decorators
class DecoratorA extends Decorator {
  operation(): string {
    return `DecoratorA(${super.operation()})`;
  }
}

class DecoratorB extends Decorator {
  operation(): string {
    return `DecoratorB(${super.operation()})`;
  }
}

// Usage: Stack decorators
const simple = new ConcreteComponent();
const decorated1 = new DecoratorA(simple);
const decorated2 = new DecoratorB(decorated1);
console.log(decorated2.operation());
// Output: DecoratorB(DecoratorA(ConcreteComponent))
```

### Alternativas Nativas de Stack

**React - Higher-Order Components**:
```typescript
// HOC decorator
function withAuth<P extends object>(
  Component: React.ComponentType<P>
): React.ComponentType<P> {
  return (props: P) => {
    const { user } = useAuth();
    if (!user) return <Redirect to="/login" />;
    return <Component {...props} />;
  };
}

// Usage: Stack decorators
const AuthenticatedProfile = withAuth(Profile);
const AuthenticatedAdminProfile = withLogging(withAuth(Profile));
```

**NestJS - Interceptors**:
```typescript
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    console.log('Before...');
    return next.handle().pipe(
      tap(() => console.log('After...'))
    );
  }
}

// Apply decorator
@UseInterceptors(LoggingInterceptor)
@Controller('users')
export class UsersController {}
```

### Marcadores de Detección
- Implementa la misma interfaz que el objeto envuelto
- Mantiene referencia al objeto envuelto
- Delega al envuelto, agregando comportamiento
- Se pueden apilar

### Code Smells que Resuelve
- **Explosión de clases**: Evita crear subclase para cada combinación de funcionalidades
- **Adición rígida de funcionalidades**: Agregar/eliminar funcionalidades dinámicamente

### Errores Comunes
- **Dependencia de orden**: DecoratorA(DecoratorB(x)) != DecoratorB(DecoratorA(x))
- **Explosión de decoradores**: Demasiados decoradores pequeños pueden ser difíciles de gestionar
- **Romper interfaz**: El Decorator debe mantener el contrato de la interfaz

---

## Facade

### Definición
Proporciona una interfaz unificada a un conjunto de interfaces en un subsistema, haciendo el subsistema más fácil de usar.

### Cuándo Usar
- [x] Quieres proporcionar una interfaz simple a un subsistema complejo
- [x] Existen muchas dependencias entre clientes y clases de implementación
- [x] Quieres crear capas en los subsistemas
- [x] Necesitas desacoplar el subsistema de los clientes

### Firma TypeScript
```typescript
// Complex subsystem classes
class SubsystemA {
  operationA(): string {
    return 'SubsystemA';
  }
}

class SubsystemB {
  operationB(): string {
    return 'SubsystemB';
  }
}

class SubsystemC {
  operationC(): string {
    return 'SubsystemC';
  }
}

// Facade
class Facade {
  private subsystemA: SubsystemA;
  private subsystemB: SubsystemB;
  private subsystemC: SubsystemC;

  constructor() {
    this.subsystemA = new SubsystemA();
    this.subsystemB = new SubsystemB();
    this.subsystemC = new SubsystemC();
  }

  // Simplified interface
  public simpleOperation(): string {
    const resultA = this.subsystemA.operationA();
    const resultB = this.subsystemB.operationB();
    const resultC = this.subsystemC.operationC();
    return `Facade coordinates: ${resultA}, ${resultB}, ${resultC}`;
  }
}

// Client code
const facade = new Facade();
console.log(facade.simpleOperation());
// Instead of:
// const a = new SubsystemA(); const b = new SubsystemB(); const c = new SubsystemC();
// a.operationA(); b.operationB(); c.operationC();
```

### Ejemplo del Mundo Real: Procesamiento de Pagos
```typescript
// Complex subsystems
class PaymentValidator {
  validate(amount: number, card: string): boolean {
    // Complex validation logic
    return amount > 0 && card.length === 16;
  }
}

class PaymentGateway {
  charge(amount: number, card: string): string {
    return `Charged $${amount} to ${card}`;
  }
}

class NotificationService {
  sendReceipt(email: string, transactionId: string): void {
    console.log(`Receipt sent to ${email}: ${transactionId}`);
  }
}

class TransactionLogger {
  log(transaction: string): void {
    console.log(`Logged: ${transaction}`);
  }
}

// Facade
class PaymentFacade {
  private validator = new PaymentValidator();
  private gateway = new PaymentGateway();
  private notifications = new NotificationService();
  private logger = new TransactionLogger();

  processPayment(amount: number, card: string, email: string): boolean {
    // Simplified interface for complex process
    if (!this.validator.validate(amount, card)) {
      return false;
    }

    const result = this.gateway.charge(amount, card);
    this.logger.log(result);
    this.notifications.sendReceipt(email, result);
    return true;
  }
}

// Client code (simple!)
const payment = new PaymentFacade();
payment.processPayment(100, '1234567890123456', 'user@example.com');
```

### Marcadores de Detección
- Clase con múltiples dependencias de subsistema
- Métodos públicos simples que coordinan subsistemas
- Nombres como `*Facade`, `*API`, `*Service`

### Code Smells que Resuelve
- **Uso complejo del subsistema**: Los clientes no necesitan conocer detalles del subsistema
- **Acoplamiento fuerte**: Los clientes dependen del facade, no de muchas clases

### Errores Comunes
- **Facade dios**: El Facade hace demasiado; debería coordinar, no contener lógica
- **Abstracción con fugas**: Exponer detalles del subsistema anula el propósito

---

## Flyweight

### Definición
Usa compartición para soportar grandes cantidades de objetos de grano fino eficientemente, almacenando estado compartido externamente.

### Cuándo Usar
- [x] La aplicación usa gran cantidad de objetos
- [x] El costo de almacenamiento es alto debido a la cantidad de objetos
- [x] La mayoría del estado de los objetos puede hacerse extrínseco (externalizado)
- [x] Muchos grupos de objetos pueden reemplazarse por relativamente pocos objetos compartidos

### Firma TypeScript
```typescript
// Flyweight
class Flyweight {
  constructor(private sharedState: string) {}

  operation(uniqueState: string): void {
    console.log(`Flyweight: Shared (${this.sharedState}) and unique (${uniqueState}) state.`);
  }
}

// Flyweight factory
class FlyweightFactory {
  private flyweights: Map<string, Flyweight> = new Map();

  constructor(initialFlyweights: string[][]) {
    for (const state of initialFlyweights) {
      this.flyweights.set(this.getKey(state), new Flyweight(state.join('_')));
    }
  }

  private getKey(state: string[]): string {
    return state.join('_');
  }

  getFlyweight(sharedState: string[]): Flyweight {
    const key = this.getKey(sharedState);

    if (!this.flyweights.has(key)) {
      console.log('Creating new flyweight');
      this.flyweights.set(key, new Flyweight(key));
    } else {
      console.log('Reusing existing flyweight');
    }

    return this.flyweights.get(key)!;
  }

  listFlyweights(): void {
    console.log(`FlyweightFactory: ${this.flyweights.size} flyweights:`);
    for (const key of this.flyweights.keys()) {
      console.log(key);
    }
  }
}

// Usage
const factory = new FlyweightFactory([
  ['Chevrolet', 'Camaro2018', 'pink'],
  ['Mercedes Benz', 'C300', 'black'],
]);

const flyweight1 = factory.getFlyweight(['Chevrolet', 'Camaro2018', 'pink']);
flyweight1.operation('license-123');

const flyweight2 = factory.getFlyweight(['Chevrolet', 'Camaro2018', 'pink']);
flyweight2.operation('license-456'); // Reuses same flyweight
```

### Ejemplo del Mundo Real: Caracteres en Editor de Texto
```typescript
// Flyweight: Character formatting (shared)
class CharacterFormat {
  constructor(
    public font: string,
    public size: number,
    public color: string
  ) {}
}

// Flyweight factory
class FormatFactory {
  private formats = new Map<string, CharacterFormat>();

  getFormat(font: string, size: number, color: string): CharacterFormat {
    const key = `${font}_${size}_${color}`;
    if (!this.formats.has(key)) {
      this.formats.set(key, new CharacterFormat(font, size, color));
    }
    return this.formats.get(key)!;
  }
}

// Character with extrinsic state
class Character {
  constructor(
    private char: string,
    private format: CharacterFormat // Shared flyweight
  ) {}

  render(position: number): string {
    return `'${this.char}' at ${position} (${this.format.font}, ${this.format.size}px, ${this.format.color})`;
  }
}

// Document
const formatFactory = new FormatFactory();
const arial12Black = formatFactory.getFormat('Arial', 12, 'black');
const arial12Red = formatFactory.getFormat('Arial', 12, 'red');

// 10,000 characters, but only 2 format objects
const characters: Character[] = [];
for (let i = 0; i < 10000; i++) {
  const format = i % 2 === 0 ? arial12Black : arial12Red;
  characters.push(new Character('A', format));
}
```

### Marcadores de Detección
- Factory gestionando pool de objetos compartidos
- Separación de estado intrínseco (compartido) vs extrínseco (único)
- Map/caché de flyweights

### Errores Comunes
- **Optimización prematura**: Úsalo solo si la memoria es realmente un problema
- **Separación incorrecta de estado**: Mezclar estado intrínseco y extrínseco

---

## Proxy

### Definición
Proporciona un sustituto o placeholder para otro objeto para controlar el acceso a él.

### Cuándo Usar
- [x] Inicialización lazy (proxy virtual): Crear objeto costoso solo cuando se necesite
- [x] Control de acceso (proxy de protección): Controlar acceso al objeto original
- [x] Representante local de objeto remoto (proxy remoto)
- [x] Logging, caché, o monitoreo de acceso

### Firma TypeScript
```typescript
// Subject interface
interface Subject {
  request(): void;
}

// Real subject
class RealSubject implements Subject {
  request(): void {
    console.log('RealSubject: Handling request');
  }
}

// Proxy
class Proxy implements Subject {
  private realSubject: RealSubject | null = null;

  request(): void {
    // Access control
    if (this.checkAccess()) {
      // Lazy initialization
      if (!this.realSubject) {
        this.realSubject = new RealSubject();
      }

      // Logging
      this.logAccess();

      // Delegate to real subject
      this.realSubject.request();
    }
  }

  private checkAccess(): boolean {
    console.log('Proxy: Checking access');
    return true;
  }

  private logAccess(): void {
    console.log('Proxy: Logging access time');
  }
}

// Usage
const proxy = new Proxy();
proxy.request();
// Output:
// Proxy: Checking access
// Proxy: Logging access time
// RealSubject: Handling request
```

### Proxy Moderno de JavaScript
```typescript
const target = {
  message: 'Hello',
  getValue() {
    return this.message;
  }
};

const handler = {
  get(target: any, prop: string) {
    console.log(`Accessing property: ${prop}`);
    return target[prop];
  },
  set(target: any, prop: string, value: any) {
    console.log(`Setting property: ${prop} = ${value}`);
    target[prop] = value;
    return true;
  }
};

const proxy = new Proxy(target, handler);
console.log(proxy.message); // Logs: Accessing property: message
proxy.message = 'World';     // Logs: Setting property: message = World
```

### Marcadores de Detección
- Implementa la misma interfaz que el subject real
- Mantiene referencia al subject real
- Controla acceso (verificaciones, logging, caché)
- Inicialización lazy del subject real

### Errores Comunes
- **Cadenas de proxy**: Múltiples proxies envolviendo entre sí
- **Sobrecarga de rendimiento**: Cada acceso pasa por el proxy
- **Confusión con Decorator**: Proxy controla acceso; Decorator agrega comportamiento

---

## Tabla Resumen

| Patrón | Complejidad | Frecuencia de Uso | Beneficio Principal |
|--------|------------|-------------------|---------------------|
| Adapter | Baja | Alta | Compatibilidad de interfaces |
| Bridge | Alta | Baja | Desacoplar abstracción de implementación |
| Composite | Media | Alta | Manejo uniforme de estructuras de árbol |
| Decorator | Media | Alta | Adición dinámica de responsabilidades |
| Facade | Baja | Muy Alta | Interfaz simplificada del subsistema |
| Flyweight | Alta | Baja | Optimización de memoria |
| Proxy | Media | Media | Acceso controlado |

## Mejores Prácticas

1. **Adapter vs Bridge**: Adapter corrige incompatibilidades; Bridge diseña flexibilidad
2. **Decorator vs Proxy**: Decorator agrega funcionalidades; Proxy controla acceso
3. **Simplicidad del Facade**: Debería coordinar, no contener lógica de negocio
4. **Uniformidad del Composite**: Leaf y Composite deben compartir interfaz
5. **Usa Proxy nativo**: El objeto `Proxy` de JavaScript para acceso dinámico a propiedades

## Referencias

- *Design Patterns: Elements of Reusable Object-Oriented Software* (Gang of Four)
- [MDN: Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
- [Refactoring Guru: Structural Patterns](https://refactoring.guru/design-patterns/structural-patterns)
