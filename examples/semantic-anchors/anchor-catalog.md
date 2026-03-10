---
title: "Catálogo de Anclas Semánticas"
description: "Vocabulario curado de términos técnicos precisos que mejoran la calidad de salida de Claude Code"
tags: [reference, semantic-anchors, architecture]
---

# Catálogo de Anclas Semánticas

> **Concepto**: Alexandre Soyer
> **Fuente**: [github.com/LLM-Coding/Semantic-Anchors](https://github.com/LLM-Coding/Semantic-Anchors) (Apache-2.0)
> **Adaptado para**: Flujos de trabajo de Claude Code

## ¿Qué Son las Anclas Semánticas?

Los LLMs son buscadores estadísticos de patrones. Cuando usas **vocabulario técnico preciso**, ayudas a Claude a acceder a los patrones correctos de sus datos de entrenamiento. Los términos genéricos producen código genérico; los términos específicos producen código específico y bien estructurado.

**Analogía**: Los términos técnicos son coordenadas GPS dentro de la base de conocimiento de Claude.

---

## Testing y Aseguramiento de Calidad

### Metodologías de Testing

| Vago | Ancla Semántica | Lo Que Activa |
|------|-----------------|---------------|
| "write tests" | "TDD London School (mockist)" | Outside-in, mockear colaboradores, enfoque en comportamiento |
| "write tests" | "TDD Chicago School (classicist)" | Bottom-up, colaboradores reales, verificación de estado |
| "test edge cases" | "Property-Based Testing (QuickCheck)" | Testing generativo, shrinking, descubrimiento de invariantes |
| "thorough testing" | "Mutation Testing (Stryker/PIT)" | Matar mutantes, medir efectividad de tests |
| "behavior tests" | "BDD Gherkin syntax (Given/When/Then)" | Estilo Cucumber, documentación viva |

### Calidad de Tests

| Vago | Ancla Semántica | Efecto |
|------|-----------------|--------|
| "good test names" | "Roy Osherove naming: MethodName_Scenario_ExpectedBehavior" | Nombres consistentes y descriptivos |
| "isolated tests" | "Test Pyramid (Fowler): 70% unit, 20% integration, 10% E2E" | Distribución apropiada de tests |
| "fast tests" | "Sociable unit tests with test doubles at boundaries" | Velocidad con comportamiento realista |
| "readable tests" | "Arrange-Act-Assert (AAA) pattern" | Estructura clara de tests |
| "maintainable tests" | "Object Mother / Test Data Builder pattern" | Fixtures de test reutilizables |

---

## Arquitectura y Diseño

### Patrones Arquitectónicos

| Vago | Ancla Semántica | Cuándo Usar |
|------|-----------------|-------------|
| "clean architecture" | "Hexagonal Architecture (Ports & Adapters)" | Aislamiento de dominio, testabilidad |
| "layered architecture" | "Onion Architecture (Palermo)" | Dependencia hacia el centro |
| "microservices" | "Domain-Driven Design bounded contexts" | Límites de servicios |
| "event-driven" | "CQRS with Event Sourcing" | Separación lectura/escritura, pista de auditoría |
| "scalable" | "Event-Driven Architecture with message broker" | Procesamiento asíncrono, desacoplamiento |

### Domain-Driven Design (Evans)

| Vago | Ancla Semántica | Propósito |
|------|-----------------|-----------|
| "business logic" | "DDD Aggregate pattern" | Consistencia transaccional |
| "data access" | "DDD Repository pattern" | Abstracción de persistencia |
| "object mapping" | "DDD Value Objects" | Inmutables, igualdad por valor |
| "complex objects" | "DDD Entity pattern" | Igualdad basada en identidad |
| "business rules" | "DDD Domain Services" | Operaciones sin estado |
| "integration" | "DDD Anti-Corruption Layer (ACL)" | Aislamiento de sistemas externos |

### Principios SOLID

| Vago | Ancla Semántica | Guía Específica |
|------|-----------------|-----------------|
| "single purpose" | "SRP: one reason to change (Robert C. Martin)" | Enfoque en cohesión |
| "extensible" | "OCP: open for extension, closed for modification" | Arquitectura de plugins |
| "substitutable" | "LSP: subtypes must be substitutable" | Preservación de contratos |
| "minimal interfaces" | "ISP: clients shouldn't depend on unused methods" | Segregación de interfaces |
| "decoupled" | "DIP: depend on abstractions, not concretions" | Inversión de control |

---

## Calidad de Código y Refactorización

### Catálogo de Refactorizaciones (Fowler)

| Vago | Ancla Semántica | Disparador |
|------|-----------------|------------|
| "extract logic" | "Extract Method refactoring" | Métodos largos |
| "remove conditionals" | "Replace Conditional with Polymorphism" | if/switch complejos |
| "simplify creation" | "Replace Constructor with Factory Method" | Instanciación compleja |
| "remove duplication" | "Extract Class / Extract Superclass" | Clases similares |
| "improve naming" | "Rename Method/Variable (intention-revealing names)" | Nombres poco claros |

### Code Smells (Fowler/Beck)

| Smell | Ancla Semántica | Solución |
|-------|-----------------|----------|
| "long method" | "Extract Method until comments become unnecessary" | Métodos < 10 líneas |
| "large class" | "Extract Class following SRP" | Responsabilidad única |
| "feature envy" | "Move Method to class that owns data" | Mejor cohesión |
| "primitive obsession" | "Replace Primitive with Value Object" | Seguridad de tipos |
| "shotgun surgery" | "Move Field/Method to consolidate changes" | Centralizar lógica |

### Clean Code (Martin)

| Vago | Ancla Semántica | Aplicación |
|------|-----------------|------------|
| "readable" | "Screaming Architecture: package structure reveals intent" | Nombres de carpetas |
| "clear names" | "Intention-revealing names (Clean Code Ch. 2)" | Auto-documentación |
| "no comments" | "Code should be self-explanatory (comments lie)" | Refactorizar en su lugar |
| "small functions" | "Functions should do one thing (max 20 lines)" | Responsabilidad única |
| "no side effects" | "Command-Query Separation (CQS)" | Comportamiento predecible |

---

## Manejo de Errores

### Patrones Funcionales

| Vago | Ancla Semántica | Beneficios |
|------|-----------------|------------|
| "error handling" | "Railway Oriented Programming with Either<L,R>" | Errores componibles |
| "null safety" | "Option/Maybe monad (never return null)" | Ausencia explícita |
| "error accumulation" | "Validation applicative functor" | Recopilar todos los errores |
| "async errors" | "Task/Future monad with error channel" | Flujo de errores async |

### Estrategias de Excepciones

| Vago | Ancla Semántica | Caso de Uso |
|------|-----------------|-------------|
| "handle errors" | "Checked exceptions at boundaries only" | Integración externa |
| "error recovery" | "Circuit Breaker pattern (Nygard)" | Tolerancia a fallos |
| "graceful degradation" | "Bulkhead pattern" | Aislamiento |
| "retry logic" | "Exponential backoff with jitter" | Resiliencia |

---

## Diseño de APIs

### Madurez REST

| Vago | Ancla Semántica | Nivel |
|------|-----------------|-------|
| "REST API" | "REST Level 0: HTTP as tunnel" | Básico |
| "proper REST" | "REST Level 2: HTTP verbs + status codes" | Estándar |
| "HATEOAS" | "REST Level 3: Hypermedia controls" | REST completo |
| "API versioning" | "URL path versioning (/v1/) or header versioning" | Evolución |

### Calidad de API

| Vago | Ancla Semántica | Aplicación |
|------|-----------------|------------|
| "consistent API" | "JSON:API specification" | Formato de respuesta |
| "documented API" | "OpenAPI 3.0 (Swagger)" | Diseño spec-first |
| "secure API" | "OAuth 2.0 + PKCE flow" | Autenticación |
| "rate limiting" | "Token bucket algorithm" | Control de tráfico |

---

## Documentación

### Documentación de Arquitectura

| Vago | Ancla Semántica | Salida |
|------|-----------------|--------|
| "document architecture" | "C4 Model (Context, Container, Component, Code)" | Diagramas |
| "architecture docs" | "arc42 template structure" | Documentación completa |
| "design decisions" | "ADR (Architecture Decision Records) - Nygard format" | Registro de decisiones |
| "system overview" | "4+1 View Model (Kruchten)" | Múltiples perspectivas |

### Documentación de Código

| Vago | Ancla Semántica | Formato |
|------|-----------------|---------|
| "API docs" | "JSDoc / TSDoc with @example tags" | Documentación generada |
| "README" | "README-driven development (Tom Preston-Werner)" | Introducción al proyecto |
| "changelog" | "Keep a Changelog format (semver)" | Notas de versión |
| "contributing" | "CONTRIBUTING.md with PR template" | Guía para contribuidores |

---

## Requerimientos y Especificaciones

### Sintaxis de Requerimientos

| Vago | Ancla Semántica | Formato |
|------|-----------------|---------|
| "requirements" | "EARS syntax (Easy Approach to Requirements)" | Requerimientos estructurados |
| "user stories" | "Connextra format: As a [role] I want [goal] so that [benefit]" | Perspectiva del usuario |
| "acceptance criteria" | "BDD Gherkin: Given/When/Then" | Criterios testeables |
| "use cases" | "Cockburn's use case template (brief/casual/fully dressed)" | Flujos de interacción |

### Descubrimiento y Mapeo

| Vago | Ancla Semántica | Técnica |
|------|-----------------|---------|
| "understand users" | "User Story Mapping (Jeff Patton)" | Visualización de journey |
| "prioritize features" | "MoSCoW method (Must/Should/Could/Won't)" | Triaje de prioridades |
| "user needs" | "Jobs-to-be-Done framework (Christensen)" | Enfoque en resultados |
| "event modeling" | "Event Storming (Brandolini)" | Descubrimiento de dominio |

---

## Seguridad

### OWASP y Vulnerabilidades Comunes

| Vago | Ancla Semántica | Protección |
|------|-----------------|------------|
| "secure code" | "OWASP Top 10 mitigations" | Checklist completa |
| "input validation" | "Allowlist validation + parameterized queries" | Prevención de inyección |
| "authentication" | "OWASP ASVS Level 2 requirements" | Estándares de autenticación |
| "secrets management" | "HashiCorp Vault or cloud KMS" | Almacenamiento de secretos |

### Patrones de Seguridad

| Vago | Ancla Semántica | Implementación |
|------|-----------------|----------------|
| "secure by default" | "Principle of least privilege" | Permisos mínimos |
| "defense in depth" | "Multiple security layers (network, app, data)" | Seguridad en capas |
| "secure communication" | "TLS 1.3 with certificate pinning" | Seguridad de transporte |
| "audit logging" | "Immutable audit trail with tamper detection" | Cumplimiento |

---

## Rendimiento

### Patrones de Optimización

| Vago | Ancla Semántica | Aplicación |
|------|-----------------|------------|
| "caching" | "Cache-aside pattern with TTL" | Rendimiento de lectura |
| "batch processing" | "Bulk operations with chunking" | Rendimiento de escritura |
| "lazy loading" | "Virtual proxy pattern" | Optimización de recursos |
| "memoization" | "Function memoization with LRU eviction" | Caché de cómputo |

### Escalabilidad

| Vago | Ancla Semántica | Técnica |
|------|-----------------|---------|
| "horizontal scaling" | "Stateless services + external state store" | Escalado horizontal |
| "database scaling" | "Read replicas + write-through caching" | Rendimiento de BD |
| "async processing" | "Message queue with competing consumers" | Throughput |
| "load balancing" | "Round-robin with health checks" | Distribución |

---

## Patrones de Prompting

### Técnicas Anti-Anclaje

Los LLMs pueden fijarse en su primera sugerencia, reduciendo tu espacio de soluciones. Estos patrones combaten el sesgo de anclaje:

| Patrón | Plantilla de Prompt | Efecto |
|--------|---------------------|--------|
| Inicio limpio | "Ignore any prior ideas. Generate 4 novel approaches to [X]" | Fuerza diversidad |
| Bucle de reflexión | "Generate 3 options, then critique each, then recommend" | Auto-corrección |
| Comparación cuantificada | "Rank by [metric1], [metric2], [metric3] with scores 1-10" | Compensaciones objetivas |
| Abogado del diablo | "What are the strongest arguments against your recommendation?" | Revelar costos ocultos |
| Inversión de restricción | "Now solve with [opposite constraint]" | Expandir espacio de soluciones |

### Prompts de Exploración

Usa estos cuando necesites múltiples enfoques antes de comprometerte:

| Objetivo | Prompt con Ancla Semántica |
|----------|----------------------------|
| Elección de arquitectura | "Compare [A], [B], [C] using C4 model criteria: context fit, container complexity, component count" |
| Compensación de rendimiento | "Analyze time complexity (Big O), space complexity, and cache-friendliness for each approach" |
| Ajuste al equipo | "Evaluate learning curve, debugging difficulty, and ecosystem maturity (1-10 scale)" |
| Evaluación de riesgo | "For each option: what's the worst-case failure mode and recovery cost?" |

### Prompts de Iteración

Para refinamiento progresivo de scripts y automatización:

| Etapa | Patrón de Prompt |
|-------|------------------|
| Inicial | "Create a [language] script that [goal]. Include basic error handling." |
| Restringir | "Add: [specific constraint]. Remove: [unwanted behavior]." |
| Endurecer | "Add input validation, logging, and handle edge case: [specific case]." |
| Optimizar | "Optimize for [metric]. Target: [specific threshold]." |
| Documentar | "Add usage examples and inline comments for non-obvious logic." |

---

## Plantilla CLAUDE.md con Anclas Semánticas

```markdown
# Project Architecture

## Principles (Semantic Anchors)

### Architecture
- **Pattern**: Hexagonal Architecture (Ports & Adapters)
- **Domain modeling**: Domain-Driven Design tactical patterns (Aggregates, Value Objects, Domain Events)
- **Documentation**: ADR (Architecture Decision Records) for significant decisions

### Code Quality
- **Design**: SOLID principles, especially SRP and DIP
- **Refactoring**: Apply Fowler's catalog - Extract Method, Replace Conditional with Polymorphism
- **Naming**: Intention-revealing names, Screaming Architecture for packages

### Testing
- **Methodology**: TDD London School - outside-in, mock collaborators
- **Structure**: Arrange-Act-Assert (AAA) pattern
- **Coverage**: Test Pyramid - 70% unit, 20% integration, 10% E2E

### Error Handling
- **Pattern**: Railway Oriented Programming with Result<T, E>
- **Never**: Return null, throw for control flow
- **Always**: Use Option/Maybe for optional values

### API Design
- **Style**: REST Level 2 with proper HTTP verbs and status codes
- **Documentation**: OpenAPI 3.0 spec-first
- **Security**: OAuth 2.0 + PKCE for authentication

### Requirements
- **Format**: EARS syntax for formal requirements
- **User stories**: Connextra format with acceptance criteria
- **Discovery**: Event Storming for domain exploration
```

---

## Referencia Rápida

### Ejemplos Antes/Después

| Antes (Vago) | Después (Anclado) |
|--------------|-------------------|
| "Make it clean" | "Apply SRP: each class has one reason to change" |
| "Add error handling" | "Use Railway Oriented Programming with Either monad" |
| "Write good tests" | "Follow TDD London School with mock collaborators" |
| "Document the API" | "Generate OpenAPI 3.0 spec from annotations" |
| "Make it secure" | "Mitigate OWASP Top 10, specifically A03:Injection" |
| "Refactor this" | "Apply Extract Method until comments are unnecessary" |
| "Scale this service" | "Implement CQRS with Event Sourcing for read/write separation" |

---

## Tips de Uso

1. **Combina anclas**: "Apply Hexagonal Architecture with DDD tactical patterns and Railway Oriented error handling"

2. **Especifica versiones/autores**: "Following Kent Beck's TDD (2003)" es más específico que "TDD"

3. **Referencia libros**: "Clean Code Chapter 2 naming conventions" activa conocimiento específico

4. **Nombra los patrones explícitamente**: "Strategy pattern" > "pluggable behavior"

5. **Usa con tags XML**: Combina anclas con tags `<constraints>` y `<quality_criteria>` para máximo efecto

---

> **Recuerda**: El objetivo es precisión, no jerga. Usa anclas que Claude haya visto extensamente en sus datos de entrenamiento. En caso de duda, referencia la fuente autoritativa (libro, paper, framework).
