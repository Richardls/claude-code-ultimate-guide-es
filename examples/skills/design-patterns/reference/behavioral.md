---
title: "Patrones de Diseño Behavioral"
description: "Referencia para Observer, Strategy, Command, Chain of Responsibility y otros patrones de comportamiento"
tags: [reference, design-patterns, architecture]
---

# Patrones de Diseño Behavioral

Patrones relacionados con algoritmos y la asignación de responsabilidades entre objetos, enfocados en patrones de comunicación.

## Chain of Responsibility

### Definición
Pasa solicitudes a lo largo de una cadena de handlers, donde cada handler decide si procesar la solicitud o pasarla al siguiente handler.

### Cuándo Usar
- [x] Más de un objeto puede manejar una solicitud, y el handler no se conoce a priori
- [x] Se quiere emitir una solicitud sin especificar el receptor explícitamente
- [x] El conjunto de handlers puede especificarse dinámicamente
- [x] El orden de procesamiento importa

### Firma TypeScript
```typescript
interface Handler {
  setNext(handler: Handler): Handler;
  handle(request: string): string | null;
}

abstract class AbstractHandler implements Handler {
  private nextHandler: Handler | null = null;

  setNext(handler: Handler): Handler {
    this.nextHandler = handler;
    return handler; // Allows chaining: h1.setNext(h2).setNext(h3)
  }

  handle(request: string): string | null {
    if (this.nextHandler) {
      return this.nextHandler.handle(request);
    }
    return null;
  }
}

class ConcreteHandlerA extends AbstractHandler {
  handle(request: string): string | null {
    if (request === 'A') {
      return `HandlerA processed ${request}`;
    }
    return super.handle(request);
  }
}

class ConcreteHandlerB extends AbstractHandler {
  handle(request: string): string | null {
    if (request === 'B') {
      return `HandlerB processed ${request}`;
    }
    return super.handle(request);
  }
}

// Usage
const handlerA = new ConcreteHandlerA();
const handlerB = new ConcreteHandlerB();
handlerA.setNext(handlerB);

console.log(handlerA.handle('B')); // HandlerB processed B
```

### Alternativas Nativas de Stack

**Express Middleware**:
```typescript
app.use(authMiddleware);
app.use(loggingMiddleware);
app.use(errorMiddleware);
```

**NestJS Guards/Interceptors**:
```typescript
@UseGuards(AuthGuard, RolesGuard)
@UseInterceptors(LoggingInterceptor)
```

### Code Smells que Resuelve
- **Acoplamiento fuerte con el handler de la solicitud**: El cliente no sabe qué handler procesa la solicitud
- **Lógica condicional compleja**: Cada handler tiene lógica simple

---

## Command

### Definición
Encapsula una solicitud como un objeto, permitiendo parametrizar clientes con diferentes solicitudes, encolar o registrar solicitudes, y soportar operaciones de deshacer.

### Cuándo Usar
- [x] Parametrizar objetos con operaciones
- [x] Encolar, especificar y ejecutar solicitudes en diferentes momentos
- [x] Soportar operaciones de undo/redo
- [x] Registrar cambios para recuperación ante fallos del sistema

### Firma TypeScript
```typescript
// Command interface
interface Command {
  execute(): void;
  undo?(): void;
}

// Receiver
class Light {
  turnOn(): void {
    console.log('Light is on');
  }
  turnOff(): void {
    console.log('Light is off');
  }
}

// Concrete commands
class TurnOnCommand implements Command {
  constructor(private light: Light) {}

  execute(): void {
    this.light.turnOn();
  }

  undo(): void {
    this.light.turnOff();
  }
}

class TurnOffCommand implements Command {
  constructor(private light: Light) {}

  execute(): void {
    this.light.turnOff();
  }

  undo(): void {
    this.light.turnOn();
  }
}

// Invoker
class RemoteControl {
  private history: Command[] = [];

  execute(command: Command): void {
    command.execute();
    this.history.push(command);
  }

  undo(): void {
    const command = this.history.pop();
    if (command?.undo) {
      command.undo();
    }
  }
}

// Usage
const light = new Light();
const remote = new RemoteControl();

remote.execute(new TurnOnCommand(light));  // Light is on
remote.execute(new TurnOffCommand(light)); // Light is off
remote.undo();                             // Light is on
```

### Nativo de Stack: Redux Actions
```typescript
const incrementAction = { type: 'INCREMENT', payload: 1 };
dispatch(incrementAction); // Command pattern
```

---

## Iterator

### Definición
Proporciona una forma de acceder a los elementos de una colección secuencialmente sin exponer su representación subyacente.

### Cuándo Usar
- [x] Necesitas acceder al contenido de una colección sin exponer su estructura interna
- [x] Soportar múltiples recorridos de colecciones
- [x] Proveer una interfaz uniforme para recorrer diferentes estructuras

### Firma TypeScript
```typescript
// Iterator interface
interface Iterator<T> {
  next(): { value: T; done: boolean };
  hasNext(): boolean;
}

// Iterable collection
interface Iterable<T> {
  createIterator(): Iterator<T>;
}

// Concrete iterator
class ArrayIterator<T> implements Iterator<T> {
  private position = 0;

  constructor(private collection: T[]) {}

  next(): { value: T; done: boolean } {
    if (this.position < this.collection.length) {
      return { value: this.collection[this.position++], done: false };
    }
    return { value: null as any, done: true };
  }

  hasNext(): boolean {
    return this.position < this.collection.length;
  }
}

// Collection
class NumberCollection implements Iterable<number> {
  constructor(private items: number[]) {}

  createIterator(): Iterator<number> {
    return new ArrayIterator(this.items);
  }
}
```

### Soporte Nativo de JavaScript
```typescript
// Symbol.iterator
const collection = {
  items: [1, 2, 3],
  [Symbol.iterator]() {
    let index = 0;
    const items = this.items;
    return {
      next() {
        return index < items.length
          ? { value: items[index++], done: false }
          : { done: true, value: undefined };
      }
    };
  }
};

for (const item of collection) {
  console.log(item); // 1, 2, 3
}

// Generator (más simple)
function* numberGenerator() {
  yield 1;
  yield 2;
  yield 3;
}

for (const num of numberGenerator()) {
  console.log(num);
}
```

---

## Mediator

### Definición
Define un objeto que encapsula cómo interactúa un conjunto de objetos, promoviendo el acoplamiento débil al evitar que los objetos se refieran entre sí explícitamente.

### Cuándo Usar
- [x] Un conjunto de objetos se comunica de formas complejas
- [x] Reutilizar un objeto es difícil porque se refiere a muchos otros
- [x] El comportamiento distribuido entre clases debería ser personalizable sin herencia

### Firma TypeScript
```typescript
// Mediator interface
interface Mediator {
  notify(sender: object, event: string): void;
}

// Concrete mediator
class ConcreteMediator implements Mediator {
  private component1: Component1;
  private component2: Component2;

  constructor(c1: Component1, c2: Component2) {
    this.component1 = c1;
    this.component1.setMediator(this);
    this.component2 = c2;
    this.component2.setMediator(this);
  }

  notify(sender: object, event: string): void {
    if (event === 'A') {
      console.log('Mediator reacts to A and triggers:');
      this.component2.doC();
    }
    if (event === 'D') {
      console.log('Mediator reacts to D and triggers:');
      this.component1.doB();
    }
  }
}

// Base component
class BaseComponent {
  protected mediator: Mediator | null = null;

  setMediator(mediator: Mediator): void {
    this.mediator = mediator;
  }
}

// Concrete components
class Component1 extends BaseComponent {
  doA(): void {
    console.log('Component 1 does A');
    this.mediator?.notify(this, 'A');
  }

  doB(): void {
    console.log('Component 1 does B');
  }
}

class Component2 extends BaseComponent {
  doC(): void {
    console.log('Component 2 does C');
  }

  doD(): void {
    console.log('Component 2 does D');
    this.mediator?.notify(this, 'D');
  }
}

// Usage
const c1 = new Component1();
const c2 = new Component2();
const mediator = new ConcreteMediator(c1, c2);

c1.doA();
// Output:
// Component 1 does A
// Mediator reacts to A and triggers:
// Component 2 does C
```

### Nativo de Stack: React Context
```typescript
const ChatContext = createContext<ChatMediator>(null!);

// Mediator como context
function ChatRoom({ children }: Props) {
  const sendMessage = (from: string, to: string, msg: string) => {
    // Lógica del mediator
  };

  return (
    <ChatContext.Provider value={{ sendMessage }}>
      {children}
    </ChatContext.Provider>
  );
}
```

### Code Smells que Resuelve
- **Red compleja de interacciones**: Centralizada en el mediator
- **Objeto dios con muchas responsabilidades**: El Mediator se enfoca solo en coordinación

---

## Memento

### Definición
Captura y externaliza el estado interno de un objeto sin violar la encapsulación, para que el objeto pueda ser restaurado a este estado posteriormente.

### Cuándo Usar
- [x] Necesitas guardar/restaurar snapshots del objeto (undo/redo)
- [x] Una interfaz directa al estado expondría la implementación
- [x] Quieres preservar los límites de encapsulación

### Firma TypeScript
```typescript
// Memento
class Memento {
  constructor(private state: string, private date: Date) {}

  getState(): string {
    return this.state;
  }

  getDate(): Date {
    return this.date;
  }
}

// Originator
class Editor {
  private content: string = '';

  type(text: string): void {
    this.content += text;
  }

  getContent(): string {
    return this.content;
  }

  save(): Memento {
    return new Memento(this.content, new Date());
  }

  restore(memento: Memento): void {
    this.content = memento.getState();
  }
}

// Caretaker
class History {
  private mementos: Memento[] = [];

  push(memento: Memento): void {
    this.mementos.push(memento);
  }

  pop(): Memento | undefined {
    return this.mementos.pop();
  }
}

// Usage
const editor = new Editor();
const history = new History();

editor.type('Hello ');
history.push(editor.save());

editor.type('World');
history.push(editor.save());

editor.type('!!!');
console.log(editor.getContent()); // Hello World!!!

editor.restore(history.pop()!);
console.log(editor.getContent()); // Hello World
```

### Code Smells que Resuelve
- **Exponer estado interno para undo**: Memento encapsula el estado
- **Lógica de undo compleja**: History gestiona los snapshots

---

## Observer

### Definición
Define una dependencia de uno-a-muchos entre objetos, de modo que cuando un objeto cambia de estado, todos sus dependientes son notificados automáticamente.

### Cuándo Usar
- [x] Un cambio en un objeto requiere cambiar otros (cantidad desconocida)
- [x] Un objeto debería notificar a otros sin saber quiénes son
- [x] Arquitecturas orientadas a eventos
- [x] Programación reactiva

### Firma TypeScript
```typescript
// Observer interface
interface Observer {
  update(subject: Subject): void;
}

// Subject
interface Subject {
  attach(observer: Observer): void;
  detach(observer: Observer): void;
  notify(): void;
}

// Concrete subject
class ConcreteSubject implements Subject {
  private observers: Observer[] = [];
  private state: number = 0;

  attach(observer: Observer): void {
    if (!this.observers.includes(observer)) {
      this.observers.push(observer);
    }
  }

  detach(observer: Observer): void {
    const index = this.observers.indexOf(observer);
    if (index !== -1) {
      this.observers.splice(index, 1);
    }
  }

  notify(): void {
    for (const observer of this.observers) {
      observer.update(this);
    }
  }

  setState(state: number): void {
    this.state = state;
    this.notify();
  }

  getState(): number {
    return this.state;
  }
}

// Concrete observers
class ConcreteObserverA implements Observer {
  update(subject: ConcreteSubject): void {
    console.log(`ObserverA: State is now ${subject.getState()}`);
  }
}

class ConcreteObserverB implements Observer {
  update(subject: ConcreteSubject): void {
    console.log(`ObserverB: State is now ${subject.getState()}`);
  }
}

// Usage
const subject = new ConcreteSubject();
const observerA = new ConcreteObserverA();
const observerB = new ConcreteObserverB();

subject.attach(observerA);
subject.attach(observerB);

subject.setState(5);
// Output:
// ObserverA: State is now 5
// ObserverB: State is now 5
```

### Alternativas Nativas de Stack

**React**:
```typescript
const [value, setValue] = useState(0);
useEffect(() => {
  // Notificado automáticamente al cambiar value
}, [value]);
```

**RxJS**:
```typescript
const subject = new BehaviorSubject(0);
subject.subscribe(value => console.log(value));
subject.next(5); // Notifica a los suscriptores
```

**Angular**:
```typescript
private data$ = new BehaviorSubject<Data>(initial);
getData() { return this.data$.asObservable(); }
```

### Code Smells que Resuelve
- **Lógica de notificación dispersa**: Centralizada en el subject
- **Acoplamiento fuerte**: Los observers no se conocen entre sí

### Errores Comunes
- **Memory leaks**: Olvidar desuscribirse/desacoplarse
- **Tormentas de notificación**: Demasiadas actualizaciones disparando cascadas
- **Dependencia de orden**: Los observers deberían ser independientes

---

## State

### Definición
Permite a un objeto alterar su comportamiento cuando cambia su estado interno, aparentando cambiar de clase.

### Cuándo Usar
- [x] El comportamiento del objeto depende de su estado
- [x] Las operaciones tienen grandes sentencias condicionales que dependen del estado
- [x] Las transiciones de estado están bien definidas

### Firma TypeScript
```typescript
// State interface
interface State {
  handle(context: Context): void;
}

// Context
class Context {
  private state: State;

  constructor(initialState: State) {
    this.state = initialState;
  }

  setState(state: State): void {
    console.log(`Context: Transitioning to ${state.constructor.name}`);
    this.state = state;
  }

  request(): void {
    this.state.handle(this);
  }
}

// Concrete states
class ConcreteStateA implements State {
  handle(context: Context): void {
    console.log('StateA handles request');
    context.setState(new ConcreteStateB());
  }
}

class ConcreteStateB implements State {
  handle(context: Context): void {
    console.log('StateB handles request');
    context.setState(new ConcreteStateA());
  }
}

// Usage
const context = new Context(new ConcreteStateA());
context.request(); // StateA handles request, transitions to StateB
context.request(); // StateB handles request, transitions to StateA
```

### Mundo Real: Estados de Documento
```typescript
interface DocumentState {
  publish(doc: Document): void;
  review(doc: Document): void;
}

class Draft implements DocumentState {
  publish(doc: Document): void {
    console.log('Cannot publish draft directly');
  }
  review(doc: Document): void {
    console.log('Sending for review');
    doc.setState(new InReview());
  }
}

class InReview implements DocumentState {
  publish(doc: Document): void {
    console.log('Publishing document');
    doc.setState(new Published());
  }
  review(doc: Document): void {
    console.log('Already in review');
  }
}

class Published implements DocumentState {
  publish(doc: Document): void {
    console.log('Already published');
  }
  review(doc: Document): void {
    console.log('Cannot review published document');
  }
}

class Document {
  private state: DocumentState = new Draft();

  setState(state: DocumentState): void {
    this.state = state;
  }

  publish(): void {
    this.state.publish(this);
  }

  review(): void {
    this.state.review(this);
  }
}
```

### Nativo de Stack: React useReducer
```typescript
const reducer = (state: State, action: Action) => {
  switch (action.type) {
    case 'DRAFT': return { status: 'draft' };
    case 'REVIEW': return { status: 'review' };
    case 'PUBLISHED': return { status: 'published' };
  }
};

const [state, dispatch] = useReducer(reducer, { status: 'draft' });
```

### Code Smells que Resuelve
- **Condicionales complejos sobre estado**: Cada estado es una clase separada
- **Comportamiento dependiente de estado disperso**: Localizado en clases de estado

---

## Strategy

### Definición
Define una familia de algoritmos, encapsula cada uno, y los hace intercambiables, permitiendo que el algoritmo varíe independientemente de los clientes.

### Cuándo Usar
- [x] Muchas clases relacionadas difieren solo en comportamiento
- [x] Se necesitan diferentes variantes de un algoritmo
- [x] El algoritmo usa datos que los clientes no deberían conocer
- [x] Una clase tiene múltiples sentencias condicionales para seleccionar comportamiento

### Firma TypeScript
```typescript
// Strategy interface
interface Strategy {
  execute(a: number, b: number): number;
}

// Concrete strategies
class AddStrategy implements Strategy {
  execute(a: number, b: number): number {
    return a + b;
  }
}

class MultiplyStrategy implements Strategy {
  execute(a: number, b: number): number {
    return a * b;
  }
}

// Context
class Calculator {
  constructor(private strategy: Strategy) {}

  setStrategy(strategy: Strategy): void {
    this.strategy = strategy;
  }

  calculate(a: number, b: number): number {
    return this.strategy.execute(a, b);
  }
}

// Usage
const calculator = new Calculator(new AddStrategy());
console.log(calculator.calculate(5, 3)); // 8

calculator.setStrategy(new MultiplyStrategy());
console.log(calculator.calculate(5, 3)); // 15
```

### Nativo de Stack: React Hooks
```typescript
// Strategies como hooks
const useCreditPayment = () => ({ process: async (amount) => { /* ... */ } });
const usePaypalPayment = () => ({ process: async (amount) => { /* ... */ } });

const usePaymentStrategy = (type: PaymentType) => {
  const strategies = {
    credit: useCreditPayment(),
    paypal: usePaypalPayment(),
  };
  return strategies[type];
};

// Uso en componente
const PaymentForm = ({ type }: Props) => {
  const strategy = usePaymentStrategy(type);
  const handlePay = () => strategy.process(amount);
};
```

### Code Smells que Resuelve
- **Switch sobre tipo**: `switch (type) { case 'A': ... case 'B': ... }`
  → Reemplazar con selección de strategy
- **Algoritmos hardcodeados**: Los strategies son intercambiables

### Errores Comunes
- **Explosión de strategies**: Demasiados strategies pequeños
- **Conocimiento del cliente**: El cliente no debería conocer detalles del strategy

---

## Template Method

### Definición
Define el esqueleto de un algoritmo en un método, delegando algunos pasos a las subclases, permitiendo que las subclases redefinan ciertos pasos sin cambiar la estructura.

### Cuándo Usar
- [x] Implementar las partes invariantes del algoritmo una vez, dejando las partes variables a las subclases
- [x] El comportamiento común entre subclases debería factorizarse y localizarse
- [x] Controlar las extensiones de subclases (operaciones hook)

### Firma TypeScript
```typescript
abstract class AbstractClass {
  // Template method
  templateMethod(): void {
    this.baseOperation1();
    this.requiredOperation1();
    this.baseOperation2();
    this.hook();
    this.requiredOperation2();
  }

  // Implemented operations
  baseOperation1(): void {
    console.log('AbstractClass: base operation 1');
  }

  baseOperation2(): void {
    console.log('AbstractClass: base operation 2');
  }

  // Must be implemented by subclasses
  abstract requiredOperation1(): void;
  abstract requiredOperation2(): void;

  // Hook (optional override)
  hook(): void {
    // Default empty implementation
  }
}

class ConcreteClassA extends AbstractClass {
  requiredOperation1(): void {
    console.log('ConcreteClassA: operation 1');
  }

  requiredOperation2(): void {
    console.log('ConcreteClassA: operation 2');
  }

  hook(): void {
    console.log('ConcreteClassA: hook override');
  }
}

class ConcreteClassB extends AbstractClass {
  requiredOperation1(): void {
    console.log('ConcreteClassB: operation 1');
  }

  requiredOperation2(): void {
    console.log('ConcreteClassB: operation 2');
  }
}

// Usage
const classA = new ConcreteClassA();
classA.templateMethod();
```

### Code Smells que Resuelve
- **Estructura de algoritmo duplicada**: El template define los pasos comunes
- **Orden de pasos inconsistente**: El template impone el orden

---

## Visitor

### Definición
Representa una operación a realizar sobre los elementos de una estructura de objetos, permitiendo definir nuevas operaciones sin cambiar las clases de los elementos.

### Cuándo Usar
- [x] La estructura de objetos contiene muchas clases con interfaces diferentes
- [x] Se necesitan realizar muchas operaciones distintas sobre los objetos
- [x] La estructura de objetos cambia raramente pero las operaciones sobre ella cambian frecuentemente

### Firma TypeScript
```typescript
// Element interface
interface Element {
  accept(visitor: Visitor): void;
}

// Concrete elements
class ConcreteElementA implements Element {
  accept(visitor: Visitor): void {
    visitor.visitConcreteElementA(this);
  }

  operationA(): string {
    return 'A';
  }
}

class ConcreteElementB implements Element {
  accept(visitor: Visitor): void {
    visitor.visitConcreteElementB(this);
  }

  operationB(): string {
    return 'B';
  }
}

// Visitor interface
interface Visitor {
  visitConcreteElementA(element: ConcreteElementA): void;
  visitConcreteElementB(element: ConcreteElementB): void;
}

// Concrete visitor
class ConcreteVisitor implements Visitor {
  visitConcreteElementA(element: ConcreteElementA): void {
    console.log(`Visiting A: ${element.operationA()}`);
  }

  visitConcreteElementB(element: ConcreteElementB): void {
    console.log(`Visiting B: ${element.operationB()}`);
  }
}

// Usage
const elements: Element[] = [
  new ConcreteElementA(),
  new ConcreteElementB(),
];

const visitor = new ConcreteVisitor();
for (const element of elements) {
  element.accept(visitor);
}
```

### Code Smells que Resuelve
- **Agregar nuevas operaciones requiere modificar elementos**: Visitor externaliza las operaciones
- **Operaciones dispersas entre clases**: Visitor agrupa operaciones relacionadas

### Errores Comunes
- **Agregar nuevos tipos de elementos**: Requiere modificar todos los visitors (rígido)
- **Romper encapsulación**: El Visitor puede necesitar acceso a internos

---

## Interpreter

### Definición
Define una representación para una gramática junto con un intérprete que usa la representación para interpretar sentencias en el lenguaje.

### Cuándo Usar
- [x] La gramática es simple (para gramáticas complejas, usa generadores de parsers)
- [x] La eficiencia no es crítica
- [x] Construir un lenguaje de dominio específico (DSL) simple

### Firma TypeScript
```typescript
// Context
class Context {
  constructor(public input: string) {}
}

// Abstract expression
interface Expression {
  interpret(context: Context): number;
}

// Terminal expression
class NumberExpression implements Expression {
  constructor(private value: number) {}

  interpret(context: Context): number {
    return this.value;
  }
}

// Non-terminal expressions
class AddExpression implements Expression {
  constructor(private left: Expression, private right: Expression) {}

  interpret(context: Context): number {
    return this.left.interpret(context) + this.right.interpret(context);
  }
}

class MultiplyExpression implements Expression {
  constructor(private left: Expression, private right: Expression) {}

  interpret(context: Context): number {
    return this.left.interpret(context) * this.right.interpret(context);
  }
}

// Usage: (5 + 3) * 2
const context = new Context('(5 + 3) * 2');
const expression = new MultiplyExpression(
  new AddExpression(
    new NumberExpression(5),
    new NumberExpression(3)
  ),
  new NumberExpression(2)
);

console.log(expression.interpret(context)); // 16
```

### Code Smells que Resuelve
- **Lógica de parsing compleja**: Las reglas gramaticales son clases explícitas
- **Interpretación de lenguaje hardcodeada**: Gramática extensible

---

## Tabla Resumen

| Patrón | Complejidad | Frecuencia de Uso | Beneficio Principal |
|--------|------------|-------------------|---------------------|
| Chain of Responsibility | Media | Media | Desacoplar emisor del receptor |
| Command | Media | Media | Parametrizar, encolar, deshacer operaciones |
| Iterator | Baja | Alta | Acceso secuencial sin exposición |
| Mediator | Media | Media | Reducir acoplamiento entre objetos |
| Memento | Media | Baja | Guardar/restaurar estado |
| Observer | Baja | Muy Alta | Notificaciones de uno-a-muchos |
| State | Media | Media | Comportamiento dependiente de estado |
| Strategy | Baja | Alta | Algoritmos intercambiables |
| Template Method | Media | Media | Esqueleto de algoritmo con variantes |
| Visitor | Alta | Baja | Operaciones sobre estructura de objetos |
| Interpreter | Alta | Muy Baja | Interpretación de DSL simple |

## Mejores Prácticas

1. **Observer**: Siempre desuscribirse para prevenir memory leaks
2. **Strategy vs State**: Strategy cambia comportamiento externamente; State cambia internamente
3. **Usa patrones del framework**: React hooks, RxJS, Redux proveen estos patrones
4. **Command para undo**: Almacenar historial de objetos command
5. **Chain of Responsibility**: Mantener handlers simples, asegurar que la solicitud se maneje

## Referencias

- *Design Patterns: Elements of Reusable Object-Oriented Software* (Gang of Four)
- [Refactoring Guru: Behavioral Patterns](https://refactoring.guru/design-patterns/behavioral-patterns)
- [Documentación de RxJS](https://rxjs.dev/)
