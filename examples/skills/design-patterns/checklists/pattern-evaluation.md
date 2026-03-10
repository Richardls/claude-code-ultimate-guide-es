---
title: "Lista de Evaluación de Calidad de Patrones de Diseño"
description: "Criterios sistemáticos de puntuación para evaluar la calidad de implementación de patrones de diseño"
tags: [cheatsheet, design-patterns, code-review]
---

# Lista de Evaluación de Calidad de Patrones de Diseño

Criterios sistemáticos para evaluar la calidad de las implementaciones de patrones de diseño.

## Criterios de Evaluación

Cada criterio se puntúa de **0-10**, donde:
- **9-10**: Ejemplar, implementación de referencia
- **7-8**: Bueno, mejoras menores posibles
- **5-6**: Aceptable, problemas notables a resolver
- **3-4**: Problemático, refactorización significativa necesaria
- **0-2**: Incorrecto o severamente defectuoso

**Puntaje General** = Promedio de todos los puntajes de criterios

---

## 1. Corrección (0-10)

**Pregunta**: ¿La implementación sigue correctamente la estructura canónica del patrón?

### Guías de Puntuación

| Puntaje | Descripción |
|---------|-------------|
| 9-10  | Adherencia perfecta a la estructura del patrón, todos los roles presentes y correctamente implementados |
| 7-8   | Desviaciones menores que no comprometen la intención del patrón |
| 5-6   | Algunos problemas estructurales pero el patrón es reconocible y funcional |
| 3-4   | Problemas estructurales significativos, patrón solo parcialmente implementado |
| 0-2   | Implementación incorrecta, no coincide con el patrón en absoluto |

### Lista de Verificación

**Singleton**:
- [ ] Constructor privado
- [ ] Método static getInstance()
- [ ] Campo private static instance
- [ ] Thread-safe (si es relevante)
- [ ] Retorna la misma instancia cada vez

**Observer**:
- [ ] Interfaz Subject con attach/detach/notify
- [ ] Interfaz Observer con método update
- [ ] Subject mantiene lista de observers
- [ ] Notify llama update en todos los observers
- [ ] Los observers pueden agregarse/eliminarse dinámicamente

**Strategy**:
- [ ] Interfaz Strategy que define el algoritmo
- [ ] Context mantiene referencia a strategy
- [ ] Context delega al strategy
- [ ] Los strategies son intercambiables
- [ ] El cliente puede establecer el strategy en tiempo de ejecución

**Factory Method**:
- [ ] El factory method retorna interfaz/clase abstracta
- [ ] Las subclases sobreescriben el factory method
- [ ] El código cliente depende de la interfaz, no de clases concretas
- [ ] La lógica de creación está encapsulada

**Decorator**:
- [ ] El Decorator implementa la misma interfaz que el objeto envuelto
- [ ] El Decorator mantiene referencia al objeto envuelto
- [ ] El Decorator delega al objeto envuelto
- [ ] Se pueden apilar múltiples decoradores
- [ ] Mantiene el contrato de la interfaz

### Errores Comunes (Deducciones)

- **-2**: Falta componente clave (ej., Singleton sin constructor privado)
- **-3**: Delegación incorrecta (ej., Decorator no llama al objeto envuelto)
- **-4**: Rompe invariantes del patrón (ej., Singleton retornando diferentes instancias)

---

## 2. Testeabilidad (0-10)

**Pregunta**: ¿Qué tan fácil es escribir tests unitarios para esta implementación?

### Guías de Puntuación

| Puntaje | Descripción |
|---------|-------------|
| 9-10  | Fácilmente mockeable, dependencias inyectables, sin estado global |
| 7-8   | Testeable con setup menor, algo de acoplamiento existe |
| 5-6   | Requiere setup significativo de tests, acoplamiento moderado |
| 3-4   | Difícil de testear, acoplamiento fuerte, estado global |
| 0-2   | Casi imposible de testear, dependencias estáticas, sin puntos de inyección |

### Lista de Verificación

- [ ] Las dependencias se inyectan (no se crean internamente)
- [ ] Se usan interfaces (se pueden mockear)
- [ ] Sin dependencias hardcodeadas
- [ ] Sin acceso a estado global (o mínimo)
- [ ] El aislamiento de tests es posible (los tests no se afectan entre sí)
- [ ] Sin métodos estáticos que no se puedan mockear
- [ ] Los efectos secundarios están minimizados o son controlables

### Señales de Alerta (Deducciones)

- **-2**: Usar `getInstance()` en lugar de inyección de dependencias
- **-2**: Instanciación hardcodeada de clases concretas
- **-3**: Acceder a estado global (window, global, process.env en lógica de negocio)
- **-3**: Métodos estáticos con efectos secundarios
- **-4**: Sin forma de inyectar test doubles

### Ejemplos

**Mala Testeabilidad (Puntaje: 2/10)**:
```typescript
class PaymentService {
  processPayment(amount: number) {
    // Difícil de testear: crea dependencia internamente
    const gateway = PaymentGateway.getInstance();
    // Difícil de testear: accede a configuración global
    const apiKey = process.env.PAYMENT_API_KEY;
    return gateway.charge(amount, apiKey);
  }
}
```

**Buena Testeabilidad (Puntaje: 9/10)**:
```typescript
class PaymentService {
  constructor(
    private gateway: IPaymentGateway,
    private config: Config
  ) {}

  processPayment(amount: number) {
    const apiKey = this.config.getPaymentApiKey();
    return this.gateway.charge(amount, apiKey);
  }
}

// Fácil de testear con mocks
const mockGateway = { charge: jest.fn() };
const mockConfig = { getPaymentApiKey: () => 'test-key' };
const service = new PaymentService(mockGateway, mockConfig);
```

---

## 3. Principio de Responsabilidad Única (0-10)

**Pregunta**: ¿El componente tiene una responsabilidad única y claramente definida?

### Guías de Puntuación

| Puntaje | Descripción |
|---------|-------------|
| 9-10  | Responsabilidad única y enfocada; la clase tiene una sola razón para cambiar |
| 7-8   | Mayormente enfocada, preocupaciones secundarias menores |
| 5-6   | Múltiples responsabilidades relacionadas |
| 3-4   | Varias responsabilidades no relacionadas |
| 0-2   | Clase dios con muchas responsabilidades |

### Lista de Verificación

- [ ] La clase/módulo tiene un propósito claro
- [ ] Todos los métodos se relacionan con la responsabilidad principal
- [ ] Cambiar un requisito no requiere cambiar esta clase
- [ ] El nombre de la clase refleja claramente su responsabilidad
- [ ] Sin "y" en el nombre o descripción de la clase (ej., "UserManagerAndLogger" es malo)

### Señales de Alerta (Deducciones)

- **-2**: La clase maneja 2 preocupaciones distintas
- **-3**: La clase maneja 3+ preocupaciones
- **-4**: Clase dios (>20 métodos, >300 líneas)
- **-1**: Métodos no relacionados con la responsabilidad principal

### Ejemplos

**SRP Pobre (Puntaje: 3/10)**:
```typescript
class UserService {
  createUser(data: UserData) { /* ... */ }
  validateEmail(email: string) { /* ... */ }
  sendWelcomeEmail(user: User) { /* ... */ }
  logUserActivity(activity: string) { /* ... */ }
  generateReport(userId: string) { /* ... */ }
  // Demasiadas responsabilidades: creación, validación, email, logging, reportes
}
```

**Buen SRP (Puntaje: 9/10)**:
```typescript
class UserService {
  constructor(
    private validator: UserValidator,
    private emailService: EmailService,
    private logger: Logger
  ) {}

  createUser(data: UserData): User {
    // Se enfoca solo en la orquestación de creación de usuario
    this.validator.validate(data);
    const user = new User(data);
    this.emailService.sendWelcomeEmail(user);
    this.logger.logActivity('user_created', user.id);
    return user;
  }
}
```

---

## 4. Principio Abierto/Cerrado (0-10)

**Pregunta**: ¿Se puede extender el componente sin modificar su código fuente?

### Guías de Puntuación

| Puntaje | Descripción |
|---------|-------------|
| 9-10  | Completamente extensible vía herencia o composición, sin necesidad de modificación |
| 7-8   | Mayormente extensible, podrían necesitarse modificaciones menores |
| 5-6   | Existen algunos puntos de extensión pero limitados |
| 3-4   | Difícil de extender, requiere modificación en múltiples lugares |
| 0-2   | Cerrado para extensión, debe modificarse el código fuente |

### Lista de Verificación

- [ ] Usa interfaces o clases abstractas
- [ ] Se puede agregar nuevo comportamiento vía nuevas clases, no modificaciones
- [ ] Configuración o patrón Strategy para comportamiento variable
- [ ] Sin sentencias switch sobre tipos (si agregar un nuevo tipo requiere modificación)
- [ ] Inversión de dependencias (depende de abstracciones)

### Señales de Alerta (Deducciones)

- **-2**: Switch sobre tipo (agregar nuevo tipo requiere modificación)
- **-3**: Sin interfaces (dependencias concretas en todas partes)
- **-3**: Comportamiento hardcodeado (sin puntos de extensión)
- **-4**: Modificar métodos existentes es la única forma de agregar funcionalidades

### Ejemplos

**Cerrado para Extensión (Puntaje: 2/10)**:
```typescript
class PaymentProcessor {
  process(type: string, amount: number) {
    switch (type) {
      case 'credit': return this.processCreditCard(amount);
      case 'paypal': return this.processPaypal(amount);
      // Agregar pago crypto requiere modificar esta clase
    }
  }
}
```

**Abierto para Extensión (Puntaje: 9/10)**:
```typescript
interface PaymentStrategy {
  process(amount: number): Promise<Receipt>;
}

class PaymentProcessor {
  constructor(private strategies: Map<string, PaymentStrategy>) {}

  process(type: string, amount: number) {
    const strategy = this.strategies.get(type);
    if (!strategy) throw new Error(`Unknown payment type: ${type}`);
    return strategy.process(amount);
  }
}

// Agregar nuevo método de pago sin modificar PaymentProcessor
class CryptoPaymentStrategy implements PaymentStrategy {
  process(amount: number) { /* ... */ }
}
```

---

## 5. Documentación (0-10)

**Pregunta**: ¿La implementación está bien documentada con intención clara y uso?

### Guías de Puntuación

| Puntaje | Descripción |
|---------|-------------|
| 9-10  | Documentación completa: intención, uso, ejemplos, casos límite |
| 7-8   | Buena documentación, cubre casos de uso principales |
| 5-6   | Documentación básica, mínima pero presente |
| 3-4   | Documentación escasa, intención poco clara |
| 0-2   | Sin documentación o documentación engañosa |

### Lista de Verificación

- [ ] La clase/interfaz tiene comentario JSDoc/TSDoc explicando el propósito
- [ ] La intención del patrón está documentada ("Esto es un Singleton porque...")
- [ ] Los métodos públicos tienen documentación
- [ ] La lógica compleja tiene comentarios inline
- [ ] Se proporcionan ejemplos de uso (en README o comentarios)
- [ ] Las invariantes y restricciones están documentadas
- [ ] Los nombres son auto-documentados (claros, descriptivos)

### Señales de Alerta (Deducciones)

- **-2**: Sin documentación a nivel de clase
- **-2**: Métodos de API pública sin documentar
- **-3**: Nombres crípticos (x, foo, temp, data)
- **-1**: Lógica compleja sin explicación

### Ejemplos

**Documentación Pobre (Puntaje: 2/10)**:
```typescript
class S {
  private static i: S;
  private constructor() {}
  static get() {
    if (!S.i) S.i = new S();
    return S.i;
  }
  do(x: any) { /* ... */ }
}
```

**Buena Documentación (Puntaje: 9/10)**:
```typescript
/**
 * Servicio de configuración implementado como Singleton para asegurar
 * que todos los componentes compartan el mismo estado de configuración.
 *
 * Usa `ConfigService.getInstance()` para acceder a la instancia singleton.
 *
 * @example
 * const config = ConfigService.getInstance();
 * const apiUrl = config.get('API_URL');
 */
class ConfigService {
  private static instance: ConfigService;

  /**
   * El constructor privado previene la instanciación directa.
   * Usa `getInstance()` en su lugar.
   */
  private constructor() {
    // Cargar configuración del entorno
  }

  /**
   * Retorna la instancia singleton de ConfigService.
   * Crea la instancia en la primera llamada (inicialización lazy).
   *
   * @returns La instancia singleton de ConfigService
   */
  public static getInstance(): ConfigService {
    if (!ConfigService.instance) {
      ConfigService.instance = new ConfigService();
    }
    return ConfigService.instance;
  }

  /**
   * Obtiene un valor de configuración por clave.
   *
   * @param key - Clave de configuración
   * @returns Valor de configuración o undefined si no se encuentra
   */
  public get(key: string): string | undefined {
    return process.env[key];
  }
}
```

---

## Evaluación Específica por Patrón

### Específico de Singleton

**Lista de Verificación Adicional**:
- [ ] Inicialización lazy (si es apropiada)
- [ ] Thread-safety considerado (menos crítico en JS)
- [ ] Subclasificación prevenida o controlada
- [ ] Sin constructor público
- [ ] Mecanismo de reset para tests (o alternativa DI mencionada)

**Deducciones**:
- **-3**: Constructor público (anula el propósito)
- **-2**: Múltiples métodos getInstance() retornando diferentes instancias
- **-2**: Sin consideración de aislamiento de tests

### Específico de Observer

**Lista de Verificación Adicional**:
- [ ] Los observers pueden desuscribirse
- [ ] Sin memory leaks (los observers se eliminan correctamente)
- [ ] El orden de notificación es determinístico (si importa)
- [ ] Los observers no dependen del orden de notificación
- [ ] El Subject no conoce tipos concretos de observer

**Deducciones**:
- **-3**: Sin mecanismo de desuscripción (riesgo de memory leak)
- **-2**: Subject depende de tipos concretos de observer
- **-2**: El orden de notificación importa pero no está garantizado

### Específico de Strategy

**Lista de Verificación Adicional**:
- [ ] Los strategies implementan interfaz común
- [ ] El Context no depende de strategies concretos
- [ ] Los strategies son intercambiables
- [ ] El strategy puede establecerse en tiempo de ejecución
- [ ] Los strategies no comparten estado (a menos que sea por diseño)

**Deducciones**:
- **-3**: El Context depende de strategies concretos
- **-2**: Los strategies no son realmente intercambiables
- **-2**: Sin forma de cambiar el strategy en tiempo de ejecución

---

## Fórmula de Evaluación General

```
Puntaje General = (
  Corrección × 0.30 +
  Testeabilidad × 0.25 +
  Responsabilidad Única × 0.20 +
  Abierto/Cerrado × 0.15 +
  Documentación × 0.10
) / 5
```

**Ponderado** porque la corrección es lo más importante, seguida de la testeabilidad.

---

## Guía de Interpretación

| Puntaje General | Interpretación | Acción |
|----------------|----------------|--------|
| 9.0 - 10.0   | Excelente | Calidad de referencia, cambios mínimos necesarios |
| 7.0 - 8.9    | Bueno | Mejoras menores, listo para producción |
| 5.0 - 6.9    | Aceptable | Problemas notables, refactorización recomendada |
| 3.0 - 4.9    | Pobre | Problemas significativos, refactorización requerida |
| 0.0 - 2.9    | Crítico | Fundamentalmente defectuoso, requiere rediseño |

---

## Ejemplo de Reporte de Evaluación

### Patrón: Singleton
**Archivo**: `src/services/config-singleton.ts`
**Líneas**: 5-34

#### Puntajes

| Criterio | Puntaje | Justificación |
|----------|---------|---------------|
| Corrección | 8/10 | Implementa singleton correctamente, detalle menor: sin thread-safety (no crítico en JS) |
| Testeabilidad | 4/10 | Difícil de mockear, sin mecanismo de reset, estado global hace tests interdependientes |
| Responsabilidad Única | 9/10 | Se enfoca únicamente en gestión de configuración |
| Abierto/Cerrado | 7/10 | Se pueden agregar nuevas claves de config, pero las fuentes de config están hardcodeadas |
| Documentación | 6/10 | Tiene JSDoc pero falta justificación de la elección de Singleton |

**Puntaje General**: **6.8/10** (Aceptable)

#### Problemas Identificados

1. **Alta Prioridad**: Agregar método `resetInstance()` para aislamiento de tests
   - Actual: Los tests deben ejecutarse en orden específico
   - Solución: Agregar `public static resetInstance()` protegido por verificación de entorno

2. **Prioridad Media**: Documentar justificación del Singleton
   - Actual: No está claro por qué el estado global es necesario
   - Solución: Agregar JSDoc explicando la elección (ej., "Singleton asegura configuración consistente en todos los servicios")

3. **Baja Prioridad**: Considerar alternativa de inyección de dependencias
   - Actual: Difícil de testear, acoplamiento fuerte
   - Recomendación: Evaluar usar contenedor DI o React Context

#### Recomendaciones

```typescript
// Agregar reset amigable con tests
public static resetInstance(): void {
  if (process.env.NODE_ENV === 'test') {
    ConfigService.instance = null!;
  }
}

// Mejor aún: refactorizar a DI
class ConfigService {
  constructor(private envVars: EnvVars) {}
}

// Inyectar en contenedor DI o provider
const config = new ConfigService(process.env);
```

---

## Uso en el Skill

Cuando el skill design-patterns se ejecuta en **Modo de Evaluación**, realiza:

1. Identifica qué patrón está implementado
2. Aplica los ítems relevantes de la lista de verificación
3. Puntúa cada criterio (0-10)
4. Calcula el puntaje general ponderado
5. Genera reporte detallado con:
   - Tabla de puntajes
   - Problemas encontrados (ordenados por prioridad)
   - Recomendaciones específicas con ejemplos de código
   - Alternativas nativas del stack si aplican

---

## Referencias

- *Clean Code* de Robert C. Martin (principios SOLID)
- *Refactoring: Improving the Design of Existing Code* de Martin Fowler
- *Design Patterns: Elements of Reusable Object-Oriented Software* (Gang of Four)
