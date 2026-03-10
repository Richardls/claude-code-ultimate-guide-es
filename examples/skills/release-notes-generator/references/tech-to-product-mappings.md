# Reglas de transformación de técnico a producto

Este documento define cómo transformar mensajes técnicos de commits en lenguaje de producto amigable para el usuario.

## Categorías de transformación

### 1. COMUNICAR (Transformar a lenguaje de producto)

| Patrón técnico | Mensaje de producto |
|----------------|---------------------|
| `N+1 queries`, `DataLoader`, `batching` | "Carga de listas más rápida" |
| `embeddings`, `vector search`, `pgvector` | "Búsqueda inteligente mejorada" |
| `permissions`, `scope`, `access control` | "Corrección de un bug de acceso" |
| `retry logic`, `resilience`, `connection errors` | "Mayor estabilidad de conexión" |
| `SSE`, `real-time`, `WebSocket` | "Actualizaciones en tiempo real" |
| `cache`, `memoization` | "Rendimiento mejorado" |
| `responsive`, `mobile` | "Mejor experiencia móvil" |
| `accessibility`, `a11y`, `WCAG` | "Accesibilidad mejorada" |
| `monitoring`, `alerting`, `error tracking` | "Mejor rastreo de errores" |
| `validation`, `sanitization` | "Seguridad mejorada" |

### 2. NO COMUNICAR (Solo interno/técnico)

Estos patrones NO deben aparecer en anuncios de Slack:

| Patrón técnico | Razón |
|----------------|-------|
| `refactor`, `refactoring` | Calidad interna del código |
| `webpack`, `turbopack`, `bundler` | Herramientas de build |
| `eslint`, `prettier`, `linting` | Estilo de código |
| `kebab-case`, `naming convention` | Estándares internos |
| `TypeScript`, `type safety` | Experiencia del desarrollador |
| `test`, `spec`, `coverage` | Infraestructura de pruebas |
| `chore`, `maintenance` | Mantenimiento rutinario |
| `docs`, `documentation` | Documentación interna |
| `deps`, `dependencies`, `bump` | Actualizaciones de dependencias |
| `CI`, `CD`, `workflow` | Infraestructura de DevOps |

### 3. SEGURIDAD (Siempre comunicar, simplificado)

| Técnico | Producto |
|---------|----------|
| `CVE-XXXX-XXXXX` | "Corrección de una vulnerabilidad de seguridad" |
| `XSS`, `injection` | "Protección de datos mejorada" |
| `authentication`, `auth bypass` | "Seguridad de inicio de sesión mejorada" |
| `CORS`, `CSRF` | "Protección contra ataques web" |

## Transformaciones según contexto

### Relacionadas con API
- "Fix endpoint rate limiting" -> "Estabilidad de API mejorada"
- "Add request validation" -> "Mejor manejo de entradas"
- "Optimize query performance" -> "Carga de datos más rápida"

### Relacionadas con Dashboard
- "Fix dashboard widget rendering" -> "Corrección de problemas de visualización en el dashboard"
- "Add export functionality" -> "Nueva funcionalidad de exportación de datos"
- "Improve chart performance" -> "Carga del dashboard más rápida"

### Relacionadas con notificaciones
- "Fix email delivery queue" -> "Confiabilidad de notificaciones mejorada"
- "Add webhook retry logic" -> "Integraciones más confiables"
- "Optimize notification batching" -> "Entrega de notificaciones más rápida"

### Relacionadas con búsqueda
- "Fix search indexing race condition" -> "Confiabilidad de búsqueda mejorada"
- "Add fuzzy matching" -> "Mejores resultados de búsqueda"
- "Optimize search query execution" -> "Búsqueda más rápida"

## Impacto por rol

Siempre especificar quién se ve afectado:

| Impacto | Roles |
|---------|-------|
| Cambios en dashboard | Usuarios finales, Administradores |
| Cambios en API | Usuarios finales, Usuarios avanzados |
| Panel de administración | Solo administradores |
| Facturación/Pagos | Administradores, Partes interesadas |
| Reportes/Analytics | Administradores, Usuarios avanzados |
| Notificaciones | Todos los usuarios |
| Búsqueda | Todos los usuarios |

## Indicadores de severidad

Usa estos prefijos cuando sea apropiado:

- **Crítico** : Problemas que bloquean producción
- **Importante** : Bugs que afectan al usuario
- **Menor** : Mejoras de calidad de vida
- *No mencionar* : Correcciones internas
