---
name: design-patterns
description: Analiza el código base en busca de patrones de diseño GoF - detección, sugerencias, evaluación con adaptaciones según el stack
allowed-tools: Read, Grep, Glob, mcp__grepai__grepai_search
context: fork
agent: specialist
---

# Skill de Análisis de Patrones de Diseño

**Propósito**: Detectar, sugerir y evaluar patrones de diseño Gang of Four (GoF) en código bases TypeScript/JavaScript con adaptaciones según el stack.

## Capacidades Principales

1. **Detección de Stack**: Identificar el framework/librería principal (React, Angular, NestJS, Vue, Express, RxJS, Redux, ORMs)
2. **Detección de Patrones**: Encontrar implementaciones existentes de los 23 patrones GoF
3. **Sugerencias Inteligentes**: Recomendar patrones para corregir code smells, usando idioms nativos del stack cuando estén disponibles
4. **Evaluación de Calidad**: Evaluar la calidad de implementación de patrones contra mejores prácticas

## Modos de Operación

### Modo 1: Detección

**Disparador**: El usuario solicita detección o análisis de patrones
**Salida**: Reporte JSON de patrones encontrados con puntajes de confianza y contexto de stack

**Flujo de trabajo**:
```
1. Detección de Stack (package.json, tsconfig.json, archivos de framework)
2. Búsqueda de Patrones (Glob para candidatos → Grep para firmas → Read para validación)
3. Clasificación (nativo del stack vs implementaciones personalizadas)
4. Puntaje de Confianza (0.0-1.0 basado en reglas de detección)
5. Generación de Reporte JSON
```

**Ejemplo de invocación**:
```
/design-patterns detect src/
/design-patterns analyze --format=json
```

### Modo 2: Sugerencia

**Disparador**: El usuario solicita sugerencias de patrones o consejos de refactorización
**Salida**: Reporte Markdown con sugerencias priorizadas y ejemplos adaptados al stack

**Flujo de trabajo**:
```
1. Detección de Code Smells (sentencias switch, listas largas de parámetros, estado global, etc.)
2. Mapeo de Patrones (mapear smell → patrones aplicables)
3. Adaptación al Stack (preferir patrones nativos del framework sobre implementaciones personalizadas)
4. Ranking de Prioridad (impacto × factibilidad)
5. Reporte Markdown con Ejemplos de Código
```

**Ejemplo de invocación**:
```
/design-patterns suggest src/payment/
/design-patterns refactor --focus=creational
```

### Modo 3: Evaluación

**Disparador**: El usuario solicita evaluación de calidad de patrones
**Salida**: Reporte JSON con puntajes por criterio de evaluación

**Flujo de trabajo**:
```
1. Identificación del Patrón (qué patrón está implementado)
2. Evaluación de Criterios (corrección, testeabilidad, cumplimiento SOLID, documentación)
3. Detección de Problemas (errores comunes, anti-patrones)
4. Puntuación (0-10 por criterio)
5. Reporte JSON con Recomendaciones
```

**Ejemplo de invocación**:
```
/design-patterns evaluate src/services/singleton.ts
/design-patterns quality --pattern=observer
```

## Metodología

### Fase 1: Detección de Stack

**Fuentes** (en orden de prioridad):
1. `package.json` → Verificar dependencies y devDependencies
2. Archivos específicos del framework → `angular.json`, `next.config.*`, `nest-cli.json`, `vite.config.*`
3. `tsconfig.json` → Verificar compilerOptions, paths, lib
4. Extensiones de archivo → Presencia de `*.jsx`, `*.tsx`, `*.vue`

**Reglas de Detección** (de `signatures/stack-patterns.yaml`):
- React: `react` en deps + archivos `*.jsx/*.tsx`
- Angular: `@angular/core` + `angular.json`
- NestJS: `@nestjs/core` + `nest-cli.json`
- Vue: `vue` v3+ + archivos `*.vue`
- Express: `express` en deps + patrones `app.use`
- RxJS: `rxjs` en deps + uso de Observable
- Redux/Zustand: `redux`/`zustand` en deps + patrones de store
- Prisma/TypeORM: `prisma`/`typeorm` en deps + archivos de schema

**Salida**:
```json
{
  "stack_detected": {
    "primary": "react",
    "version": "18.2.0",
    "secondary": ["typescript", "zustand", "prisma"],
    "detection_sources": ["package.json", "tsconfig.json", "37 *.tsx files"],
    "confidence": 0.95
  }
}
```

### Fase 2: Detección de Patrones

**Estrategia de Búsqueda**:
1. **Fase Glob**: Encontrar archivos candidatos por convención de nombres
   - `*Singleton*.ts`, `*Factory*.ts`, `*Strategy*.ts`, `*Observer*.ts`, etc.
   - `*Manager*.ts`, `*Builder*.ts`, `*Adapter*.ts`, `*Proxy*.ts`, etc.

2. **Fase Grep**: Buscar firmas de patrones (de `signatures/detection-rules.yaml`)
   - Señales primarias: `private constructor`, `static getInstance()`, `subscribe()`, `createXxx()`, etc.
   - Señales secundarias: Nomenclatura de interfaces, patrones de delegación, firmas de métodos

3. **Fase Read**: Validar estructura del patrón
   - Analizar definiciones de clases/interfaces
   - Verificar relaciones (herencia, composición, delegación)
   - Comprobar implementación completa del patrón vs uso parcial

**Puntaje de Confianza**:
- 0.9-1.0: Todas las señales primarias + secundarias presentes, la estructura coincide exactamente
- 0.7-0.89: Todas las señales primarias + algunas secundarias, desviaciones menores
- 0.5-0.69: Señales primarias presentes, falta validación secundaria
- 0.3-0.49: La convención de nombres coincide, evidencia estructural débil
- 0.0-0.29: Evidencia insuficiente, probablemente falso positivo

**Clasificación**:
- `native`: Patrón implementado usando características nativas del stack (React Context, Angular Services, NestJS Guards, etc.)
- `custom`: Implementación manual en TypeScript
- `library`: Librería de terceros que provee el patrón (RxJS Subject, Redux Store, etc.)

### Fase 3: Detección de Code Smells

**Smells Objetivo** (de `signatures/code-smells.yaml`):
1. **Switch on Type** → Patrón Strategy/Factory
2. **Lista Larga de Parámetros (>4)** → Patrón Builder
3. **Acceso a Estado Global** → Singleton (o preferiblemente DI)
4. **Condicionales Duplicados sobre Estado** → Patrón State
5. **Lógica de Notificación Dispersa** → Patrón Observer
6. **Creación Compleja de Objetos** → Factory/Abstract Factory
7. **Acoplamiento Fuerte a Clases Concretas** → Adapter/Bridge
8. **Conversiones de Interfaz Repetitivas** → Patrón Adapter
9. **Anidamiento Profundo para Agregar Funcionalidad** → Patrón Decorator
10. **Clase Grande con Muchas Responsabilidades** → Patrón Facade

**Heurísticas de Detección**:
- Grep para `switch (.*type)`, `switch (.*kind)`, `switch (.*mode)`
- Contar parámetros de función: `function \w+\([^)]{60,}\)` (aproximación para >4 params)
- Buscar acceso global: `window\.`, `global\.`, `process\.env\.\w+` (no en archivos de configuración)
- Encontrar condicionales de estado: `if.*state.*===.*&&.*if.*state.*===`
- Encontrar patrones de notificación: `forEach.*notify`, `map.*\.emit\(`

### Fase 4: Sugerencias Adaptadas al Stack

**Lógica de Adaptación** (de `signatures/stack-patterns.yaml`):

```
IF pattern_detected == "custom" AND stack_has_native_equivalent:
  SUGGEST: "Use stack-native pattern instead"
  PROVIDE: Side-by-side comparison (current vs recommended)

ELSE IF code_smell_detected AND pattern_missing:
  IF stack_provides_pattern:
    SUGGEST: Stack-native implementation with examples
  ELSE:
    SUGGEST: Custom TypeScript implementation with best practices

ELSE IF pattern_implemented_incorrectly:
  PROVIDE: Refactoring steps to fix anti-patterns
```

**Ejemplos de Adaptación**:

| Patrón | Stack | Alternativa Nativa | Recomendación |
|--------|-------|-------------------|----------------|
| Singleton | React | Context API + Provider | Usa `createContext()` en lugar de `getInstance()` |
| Observer | Angular | RxJS Subject/BehaviorSubject | Usa Observables integrados, no implementación personalizada |
| Decorator | NestJS | Decoradores @Injectable() + Interceptors | Usa interceptors del framework |
| Strategy | Vue 3 | Composables de Composition API | Usa `ref()` + composables en lugar de clases |
| Chain of Responsibility | Express | Middleware (`app.use()`) | Usa la cadena de middleware de Express |
| Command | Redux | Action creators + reducers | Usa acciones de Redux, no objetos command personalizados |

### Fase 5: Evaluación de Calidad

**Criterios** (de `checklists/pattern-evaluation.md`):
1. **Corrección (0-10)**: ¿Coincide con la estructura canónica del patrón?
2. **Testeabilidad (0-10)**: ¿Se pueden mockear/stubear las dependencias fácilmente?
3. **Responsabilidad Única (0-10)**: ¿Hace una sola cosa?
4. **Principio Abierto/Cerrado (0-10)**: ¿Es extensible sin modificación?
5. **Documentación (0-10)**: ¿Intención clara, nombres descriptivos?

**Guías de Puntuación**:
- 9-10: Ejemplar, implementación de referencia
- 7-8: Bueno, mejoras menores posibles
- 5-6: Aceptable, problemas notables a resolver
- 3-4: Problemático, refactorización significativa necesaria
- 0-2: Incorrecto o severamente defectuoso

**Detección de Problemas**:
- Dependencias hardcodeadas (Singleton con new dentro de getInstance)
- Clases dios (demasiadas responsabilidades)
- Abstracciones con fugas (exponiendo estructura interna)
- Falta de manejo de errores
- Nombres pobres (Strategy1, Strategy2 en lugar de nombres descriptivos)

## Formatos de Salida

### Modo Detección (JSON)

```json
{
  "metadata": {
    "scan_date": "2026-01-21T10:30:00Z",
    "scope": "src/",
    "files_scanned": 147,
    "execution_time_ms": 2341
  },
  "stack_detected": {
    "primary": "react",
    "version": "18.2.0",
    "secondary": ["typescript", "zustand", "prisma"],
    "detection_sources": ["package.json", "tsconfig.json", "37 *.tsx files"],
    "confidence": 0.95
  },
  "patterns_found": {
    "singleton": [
      {
        "file": "src/lib/api-client.ts",
        "lines": "5-28",
        "confidence": 0.85,
        "type": "custom",
        "signals": ["private constructor", "static getInstance", "private static instance"],
        "note": "Considera usar React Context en su lugar para mejor testeabilidad"
      }
    ],
    "observer": [
      {
        "file": "src/hooks/useAuth.ts",
        "lines": "12-45",
        "confidence": 0.92,
        "type": "native",
        "implementation": "React useState + useEffect",
        "note": "Uso correcto del patrón Observer integrado de React"
      }
    ],
    "factory": [
      {
        "file": "src/services/notification-factory.ts",
        "lines": "8-67",
        "confidence": 0.78,
        "type": "custom",
        "signals": ["createNotification method", "type discrimination", "returns interface"]
      }
    ]
  },
  "summary": {
    "total_patterns": 7,
    "native_to_stack": 4,
    "custom_implementations": 3,
    "by_category": {
      "creational": 2,
      "structural": 3,
      "behavioral": 2
    },
    "by_confidence": {
      "high": 5,
      "medium": 2,
      "low": 0
    }
  },
  "recommendations": [
    "Considera reemplazar el Singleton personalizado (api-client.ts) con React Context para mejor DI",
    "Revisa el patrón Factory (notification-factory.ts) - podría simplificarse con el patrón Strategy"
  ]
}
```

### Modo Sugerencia (Markdown)

```markdown
# Sugerencias de Patrones de Diseño

**Alcance**: `src/payment/`
**Stack**: React 18 + TypeScript + Stripe
**Fecha**: 2026-01-21

---

## Alta Prioridad

### 1. Patrón Strategy → `src/payment/processor.ts:45-89`

**Code Smell**: Sentencia switch sobre tipo de pago (4 casos, 78 líneas)

**Implementación Actual** (líneas 52-87):
```typescript
switch (paymentType) {
  case 'credit':
    // 20 líneas de lógica de tarjeta de crédito
    break;
  case 'paypal':
    // 15 líneas de lógica de PayPal
    break;
  case 'crypto':
    // 18 líneas de lógica de crypto
    break;
  case 'bank':
    // 12 líneas de lógica de transferencia bancaria
    break;
}
```

**Recomendado (Strategy adaptado a React)**:
```typescript
// Definir interfaz de strategy
interface PaymentStrategy {
  process: (amount: number) => Promise<PaymentResult>;
}

// Hooks personalizados como strategies
const useCreditPayment = (): PaymentStrategy => ({
  process: async (amount) => { /* lógica de crédito */ }
});

const usePaypalPayment = (): PaymentStrategy => ({
  process: async (amount) => { /* lógica de PayPal */ }
});

// Hook de selección de strategy
const usePaymentStrategy = (type: PaymentType): PaymentStrategy => {
  const strategies = {
    credit: useCreditPayment(),
    paypal: usePaypalPayment(),
    crypto: useCryptoPayment(),
    bank: useBankPayment(),
  };
  return strategies[type];
};

// Uso en componente
const PaymentForm = ({ type }: Props) => {
  const strategy = usePaymentStrategy(type);
  const handlePay = () => strategy.process(amount);
  // ...
};
```

**Impacto**:
- **Complejidad**: Reduce la complejidad ciclomática de 12 a 2
- **Extensibilidad**: Nuevos métodos de pago = nuevo hook, sin modificar código existente
- **Testeabilidad**: Cada hook de strategy puede probarse de forma aislada
- **Esfuerzo**: ~2 horas (extraer lógica en hooks, agregar tests)

---

## Prioridad Media

### 2. Patrón Observer → `src/cart/CartManager.ts:23-156`

**Code Smell**: Lógica de notificación manual dispersa en 8 métodos

**Actual**: Bucles manuales llamando funciones de actualización
**Recomendado**: Usar Zustand store (ya está en dependencias)

```typescript
// En lugar de observer personalizado:
import create from 'zustand';

interface CartStore {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  removeItem: (id: string) => void;
  // Zustand notifica automáticamente a los suscriptores
}

export const useCartStore = create<CartStore>((set) => ({
  items: [],
  addItem: (item) => set((state) => ({ items: [...state.items, item] })),
  removeItem: (id) => set((state) => ({ items: state.items.filter(i => i.id !== id) })),
}));

// Los componentes se suscriben automáticamente:
const CartDisplay = () => {
  const items = useCartStore((state) => state.items);
  // Se re-renderiza automáticamente con cambios del carrito
};
```

**Impacto**:
- **LOC**: Reduce de 156 a ~25 líneas
- **Nativo del stack**: Usa la dependencia existente de Zustand
- **Testeabilidad**: Los stores de Zustand se prueban fácilmente
- **Esfuerzo**: ~1.5 horas

---

## Resumen

- **Total de sugerencias**: 4
- **Alta prioridad**: 2 (Strategy, Observer)
- **Prioridad media**: 2 (Builder, Facade)
- **Esfuerzo total estimado**: ~6 horas
- **Beneficios principales**: Complejidad reducida, testeabilidad mejorada, idioms nativos del stack
```

### Modo Evaluación (JSON)

```json
{
  "file": "src/services/config-singleton.ts",
  "pattern": "singleton",
  "lines": "5-34",
  "scores": {
    "correctness": 8,
    "testability": 4,
    "single_responsibility": 9,
    "open_closed": 7,
    "documentation": 6,
    "overall": 6.8
  },
  "details": {
    "correctness": {
      "score": 8,
      "rationale": "Implementa la estructura Singleton correctamente con constructor privado y static getInstance",
      "issues": ["Falta consideración de thread-safety (no crítico en el contexto single-threaded de JS)"]
    },
    "testability": {
      "score": 4,
      "rationale": "Difícil de mockear o resetear la instancia en tests",
      "issues": [
        "No hay método reset para aislamiento de tests",
        "La instancia estática hace imposible la inyección de dependencias",
        "Los tests deben ejecutarse en orden específico o compartir estado"
      ],
      "suggestions": [
        "Agregar método resetInstance() para tests (con guardas apropiadas)",
        "Considerar usar inyección de dependencias en su lugar"
      ]
    },
    "single_responsibility": {
      "score": 9,
      "rationale": "Se enfoca únicamente en la gestión de configuración",
      "issues": []
    },
    "open_closed": {
      "score": 7,
      "rationale": "La configuración puede extenderse pero requiere modificación para nuevas fuentes",
      "suggestions": ["Considerar el patrón Strategy para fuentes de configuración"]
    },
    "documentation": {
      "score": 6,
      "rationale": "Tiene JSDoc pero falta la justificación de la elección de Singleton",
      "suggestions": ["Documentar por qué se eligió Singleton sobre DI", "Agregar ejemplos de uso"]
    }
  },
  "recommendations": [
    {
      "priority": "high",
      "suggestion": "Agregar mecanismo de reset amigable con tests o refactorizar para usar DI",
      "rationale": "La implementación actual dificulta las pruebas"
    },
    {
      "priority": "medium",
      "suggestion": "Documentar la justificación del Singleton en JSDoc",
      "rationale": "Los miembros del equipo deben entender por qué el estado global es necesario aquí"
    }
  ]
}
```

## Restricciones y Directrices

### Análisis de Solo Lectura
- **Sin modificaciones**: Este skill solo analiza y sugiere, nunca modifica código
- **Sin creación de archivos**: No genera archivos de código refactorizado
- **Decisión del usuario**: Todas las sugerencias requieren aprobación explícita del usuario antes de implementarse

### Enfoque de Lenguaje
- **Primario**: TypeScript (`.ts`, `.tsx`)
- **Secundario**: JavaScript (`.js`, `.jsx`)
- **Exclusiones**: Otros lenguajes (Python, Java, C#) no soportados

### Cobertura de Patrones
- **Creational (5)**: Singleton, Factory Method, Abstract Factory, Builder, Prototype
- **Structural (7)**: Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy
- **Behavioral (11)**: Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor, Interpreter

### Consideraciones de Rendimiento
- **Código bases grandes (>500 archivos)**: Usa `--scope` para limitar el escaneo a directorios específicos
- **Búsqueda paralela**: Las búsquedas Grep se ejecutan independientemente para cada patrón
- **Caché**: Los resultados de detección de stack se cachean por sesión para evitar lecturas redundantes de package.json

## Ejemplos de Uso

### Detección Básica
```bash
# Detectar todos los patrones en src/
/design-patterns detect src/

# Detectar solo patrones creational
/design-patterns detect src/ --category=creational

# Enfocarse en un patrón específico
/design-patterns detect src/ --pattern=singleton
```

### Sugerencias Dirigidas
```bash
# Obtener sugerencias para el módulo de pagos
/design-patterns suggest src/payment/

# Enfocarse en un smell específico
/design-patterns suggest src/ --smell=switch-on-type

# Solo alta prioridad
/design-patterns suggest src/ --priority=high
```

### Evaluación de Calidad
```bash
# Evaluar archivo específico
/design-patterns evaluate src/services/api-client.ts

# Evaluar todos los singletons
/design-patterns evaluate src/ --pattern=singleton

# Reporte completo de calidad
/design-patterns evaluate src/ --detailed
```

## Integración con Otros Skills

Este skill puede ser heredado por:
- `refactoring-specialist.md` → Provee conocimiento de patrones para refactorización
- `code-reviewer.md` → Agrega detección de patrones al proceso de revisión
- `architecture-advisor.md` → Informa decisiones arquitectónicas con el uso de patrones

## Archivos de Referencia

- `reference/patterns-index.yaml` → Índice legible por máquina de 23 patrones con metadatos
- `reference/creational.md` → Documentación de patrones Creational
- `reference/structural.md` → Documentación de patrones Structural
- `reference/behavioral.md` → Documentación de patrones Behavioral
- `signatures/detection-rules.yaml` → Patrones regex y heurísticas para detección
- `signatures/code-smells.yaml` → Mapeo de code smells a patrones aplicables
- `signatures/stack-patterns.yaml` → Reglas de detección de stack y equivalentes nativos de patrones
- `checklists/pattern-evaluation.md` → Criterios de evaluación de calidad y guías de puntuación

## Versión

**Versión del Skill**: 1.0.0
**Cobertura de Patrones**: 23 patrones GoF
**Stacks Soportados**: 8 (React, Angular, NestJS, Vue, Express, RxJS, Redux/Zustand, ORMs)
**Última Actualización**: 2026-01-21
