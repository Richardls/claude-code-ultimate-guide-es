# Plantilla de anuncio de Slack

Usa esta plantilla para generar mensajes de Slack orientados al producto.

```
Version X.Y.Z - Deployed to production

PR : [URL del PR de release, ej.: https://github.com/{owner}/{repo}/pull/XXX]

In brief : [Oración describiendo el objetivo principal de esta release]

---

New Features

[Feature Name 1]
> [Descripción de 1-2 oraciones del impacto al usuario]
> Who is affected: [Usuarios finales / Administradores / Todos]

[Feature Name 2]
> [Descripción de 1-2 oraciones]
> Who is affected: [Roles]

---

Important Fixes

- [Corrección de bug descrita en lenguaje amigable para el usuario]
- [Corrección de bug descrita en lenguaje amigable para el usuario]

---

Improvements

- [Mejora de UX/UI o flujo de trabajo en lenguaje de usuario]
- [...]

---

By the numbers

- X nuevas funcionalidades
- Y bugs corregidos
- Z mejoras

---

Questions? Contact @[team-lead] or the dev team
```

## Directrices

### SÍ
- Usa lenguaje accesible (sin jerga técnica)
- Enfócate en el impacto al usuario
- Sé conciso (máx 10 líneas por sección)
- Usa emojis con moderación

### EVITAR
- "Implementation of the DataLoader pattern to solve N+1 queries"
- "Complete refactoring of the permissions system with scope ANY/ASSIGNED"
- "Migration from webpack to Turbopack"

### Transformación técnico -> producto

| Técnico | Producto |
|---------|----------|
| N+1 query optimization with DataLoader | Carga más rápida de listas de usuarios y funcionalidades |
| AI embeddings implementation with pgvector | Nueva búsqueda inteligente para elementos similares |
| Fix scope permissions in getPermissionScope() | Corrección de un bug que impedía a algunos usuarios acceder a sus datos |
| Migration to kebab-case for files | *No comunicar (puramente técnico)* |
| Fix DB connection with retry logic | Mayor estabilidad de conexión a la base de datos |
| Add error monitoring for orphan records | Detección automática de registros huérfanos |

### Secciones opcionales

Si la release contiene elementos importantes, agregar:

Heads up
- [Información importante que los usuarios deben saber]
- [Cambios de comportamiento que podrían notar]

Coming soon
- [Adelanto de la próxima funcionalidad importante]
- [Funcionalidad en desarrollo que llegará pronto]
