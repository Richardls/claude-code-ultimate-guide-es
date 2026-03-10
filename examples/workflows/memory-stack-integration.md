---
title: "Integración del Memory Stack: Flujo de Trabajo Real de Varios Días"
description: "Ejemplo de sprint de 5 días combinando claude-mem, Serena, grepai y rg para refactorización de autenticación"
tags: [workflow, memory, integration]
---

# Integración del Memory Stack: Flujo de Trabajo Real de Varios Días

**Escenario**: Refactorización del sistema de autenticación de basado en sesiones a JWT durante un sprint de 5 días

**Herramientas Usadas**: claude-mem (captura automática) + Serena (decisiones manuales) + grepai (descubrimiento) + rg (búsqueda exacta)

**Proyecto**: API de E-commerce (Node.js/TypeScript, 50k líneas, 200+ archivos)

---

## Día 1: Descubrimiento y Planificación

### Mañana: Exploración Inicial

**Usuario**: "Exploremos el sistema de autenticación actual"

**Claude** (sin claude-mem todavía):
```bash
# Descubrimiento manual
rg "authenticate|session" --type ts | head -20
# 47 coincidencias en 12 archivos
```

**Problema**: Demasiados archivos, sin contexto sobre decisiones de arquitectura.

---

### Después de Instalar claude-mem

```bash
# Instalar claude-mem
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
# Reiniciar Claude Code
```

**Usuario**: "Explorar la arquitectura de autenticación"

**Claude** (ahora con captura automática):
```bash
# 1. DESCUBRIMIENTO SEMÁNTICO (grepai)
grepai search "authentication and session management"
# → Encuentra:
#   - src/auth/auth.service.ts (servicio principal)
#   - src/middleware/session.middleware.ts (manejo de sesiones)
#   - src/controllers/user.controller.ts (endpoints)
#   - config/session.config.ts (configuración de sesiones)

# 2. VISIÓN GENERAL ESTRUCTURAL (Serena)
serena get_symbols_overview --file src/auth/auth.service.ts
# → Clase AuthService:
#   - login(email, password)
#   - logout(sessionId)
#   - validateSession(sessionId)
#   - createSession(userId)

# 3. GRAFO DE LLAMADAS (grepai)
grepai trace callers "createSession"
# → Llamado por:
#   - UserController.login() (47 veces)
#   - AdminController.authenticate() (12 veces)
#   - OAuthController.callback() (8 veces)

# 4. BÚSQUEDA EXACTA (rg)
rg "express-session" --type ts
# → Encontrado en:
#   - package.json (dependencia)
#   - session.middleware.ts (import)
#   - app.ts (configuración)
```

**claude-mem** captura automáticamente:
- 4 archivos leídos (auth.service.ts, session.middleware.ts, user.controller.ts, session.config.ts)
- 67 llamadas a herramientas (lecturas, búsquedas, trazas)
- Hallazgo clave: "El sistema actual usa express-session, almacenado en Redis"

---

### Tarde: Decisión Arquitectónica

**Usuario**: "¿Deberíamos usar JWT o quedarnos con sesiones?"

**Discusión**:
- JWT: Stateless, escalable, sin dependencia de Redis
- Sesiones: Control del lado del servidor, revocación fácil
- **Decisión**: JWT para la API, mantener sesiones para el dashboard web

**Registrar Decisión (Serena)**:
```bash
serena write_memory "auth_architecture" "$(cat <<'EOF'
Decision: Migrate API to JWT, keep sessions for web dashboard.

Rationale:
- API clients (mobile, SPA) benefit from stateless JWT
- Web dashboard needs session revocation (admin logout)
- Hybrid approach: /api/* uses JWT, /admin/* uses sessions

Library choice: jose (vs jsonwebtoken)
- Lighter (40% fewer dependencies)
- Better TypeScript support
- Active maintenance (last update: 2 weeks ago)

Next steps:
1. Install jose
2. Create JwtService
3. Update UserController to use JWT for /api/* routes
4. Keep SessionMiddleware for /admin/* routes
EOF
)"
```

**claude-mem** captura automáticamente:
- Discusión de la decisión (resumen comprimido)
- Llamada a serena write_memory
- Justificación para JWT + librería jose

---

### Fin del Día 1

**Claude** genera automáticamente el resumen de sesión:
```
Resumen de Sesión (Día 1):
- Se exploró el sistema de autenticación (4 archivos clave identificados)
- Actual: express-session + Redis
- Decisión: Migrar a JWT para la API, mantener sesiones para admin
- Librería: jose (más ligera, mejor soporte TS)
- Siguiente: Instalar jose, crear JwtService
```

**Dashboard de claude-mem** (`http://localhost:37777`):
- Timeline: 67 observaciones
- Archivos clave: auth.service.ts, session.middleware.ts
- Decisión registrada: auth_architecture

---

## Día 2: Inicio de la Implementación

### Mañana: Reanudación de Sesión

**Claude** (contexto auto-inyectado):
```
Sesión Anterior (Día 1):
- Se exploró el sistema de auth (4 archivos: auth.service.ts, session.middleware.ts, user.controller.ts, session.config.ts)
- Decisión: JWT para API, sesiones para admin
- Librería: jose (40% más ligera que jsonwebtoken)
- Siguientes pasos: Instalar jose, crear JwtService
```

**Usuario**: "Implementemos el servicio JWT"

**Claude** (ya tiene contexto, sin necesidad de releer):
```bash
# Instalar jose
npm install jose

# Crear servicio JWT
```

**Implementación**:
```typescript
// src/auth/jwt.service.ts
import * as jose from 'jose';

export class JwtService {
  private secret: Uint8Array;

  constructor(secretKey: string) {
    this.secret = new TextEncoder().encode(secretKey);
  }

  async generateToken(userId: string, email: string): Promise<string> {
    const jwt = await new jose.SignJWT({ userId, email })
      .setProtectedHeader({ alg: 'HS256' })
      .setIssuedAt()
      .setExpirationTime('24h')
      .sign(this.secret);

    return jwt;
  }

  async verifyToken(token: string): Promise<{ userId: string; email: string }> {
    const { payload } = await jose.jwtVerify(token, this.secret);
    return payload as { userId: string; email: string };
  }
}
```

**claude-mem** captura automáticamente:
- npm install jose
- Implementación de JwtService
- Firmas de métodos (generateToken, verifyToken)

---

### Tarde: Checkpoint de Decisión

**Usuario**: "¿Deberíamos agregar refresh tokens ahora o después?"

**Discusión**:
- Refresh tokens = mejor seguridad (access tokens cortos)
- PERO: Más complejidad, necesita almacenamiento en base de datos
- **Decisión**: Agregar en Fase 2 (después de que el JWT básico funcione)

**Registrar Decisión (Serena)**:
```bash
serena write_memory "jwt_refresh_tokens" "$(cat <<'EOF'
Decision: Defer refresh tokens to Phase 2

Rationale:
- Phase 1: Basic JWT (access tokens only, 24h expiry)
- Phase 2: Add refresh tokens (1 week expiry, stored in DB)

Why defer:
- Validate JWT flow works first
- Avoid premature complexity
- Need to design refresh token storage schema

Reminder for Phase 2:
- Refresh tokens in separate table (id, userId, token, expiresAt)
- Rotation on refresh (invalidate old, issue new)
- Endpoint: POST /api/auth/refresh
EOF
)"
```

**claude-mem** captura automáticamente:
- Discusión de refresh tokens
- Decisión de diferir
- Recordatorio de Fase 2

---

### Fin del Día 2

**Claude** genera automáticamente el resumen de sesión:
```
Resumen de Sesión (Día 2):
- Se instaló la librería jose
- Se implementó JwtService (generateToken, verifyToken)
- Decisión: Diferir refresh tokens a Fase 2
- Siguiente: Actualizar UserController para usar JwtService
```

**Estado del Memory Stack**:

| Capa | Contenido | Herramienta |
|-------|---------|------|
| **Captura de sesión** | Observaciones Día 1-2 (134 en total) | claude-mem |
| **Decisiones manuales** | 2 memorias (auth_architecture, jwt_refresh_tokens) | Serena |
| **Descubrimiento de código** | 4 archivos indexados, grafo de llamadas mapeado | grepai |

---

## Día 3: Integración

### Mañana: Reanudación de Sesión

**Claude** (contexto auto-inyectado):
```
Sesiones Anteriores (Día 1-2):
- Día 1: Se exploró auth, se decidió JWT para API
- Día 2: Se implementó JwtService, se difirieron refresh tokens a Fase 2
- Archivos modificados: jwt.service.ts
- Siguiente: Actualizar UserController para usar JwtService
```

**Usuario**: "Actualizar el endpoint de login para devolver JWT"

**Claude** (ya conoce el contexto):
```bash
# 1. ENCONTRAR DEPENDENCIAS (grepai)
grepai trace callers "login"
# → UserController.login() llamado por 47 rutas

# 2. LEER IMPLEMENTACIÓN ACTUAL (rg + Read)
rg "async login" src/controllers/user.controller.ts -A 10
```

**Implementación Actual**:
```typescript
// src/controllers/user.controller.ts (antes)
async login(req: Request, res: Response) {
  const { email, password } = req.body;
  const user = await this.authService.authenticate(email, password);

  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  // ANTIGUO: Crear sesión
  const sessionId = await this.authService.createSession(user.id);
  req.session.userId = user.id;

  return res.json({ success: true, sessionId });
}
```

**Actualización a JWT**:
```typescript
// src/controllers/user.controller.ts (después)
import { JwtService } from '../auth/jwt.service';

async login(req: Request, res: Response) {
  const { email, password } = req.body;
  const user = await this.authService.authenticate(email, password);

  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  // NUEVO: Generar JWT
  const token = await this.jwtService.generateToken(user.id, user.email);

  return res.json({ success: true, token });
}
```

**claude-mem** captura automáticamente:
- Modificación de UserController
- Eliminado: llamada a createSession, almacenamiento de sesión
- Agregado: generación de JWT

---

### Tarde: Actualización del Middleware

**Usuario**: "Crear middleware de autenticación JWT"

**Implementación**:
```typescript
// src/middleware/jwt.middleware.ts
import { Request, Response, NextFunction } from 'express';
import { JwtService } from '../auth/jwt.service';

export function jwtAuthMiddleware(jwtService: JwtService) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({ error: 'Missing or invalid token' });
    }

    const token = authHeader.slice(7); // Remove "Bearer "

    try {
      const payload = await jwtService.verifyToken(token);
      req.user = payload; // Attach user to request
      next();
    } catch (error) {
      return res.status(401).json({ error: 'Invalid or expired token' });
    }
  };
}
```

**Aplicar a rutas de la API**:
```typescript
// src/app.ts
import { jwtAuthMiddleware } from './middleware/jwt.middleware';

// Aplicar middleware JWT a rutas /api/*
app.use('/api/*', jwtAuthMiddleware(jwtService));

// Mantener middleware de sesión para rutas /admin/*
app.use('/admin/*', sessionMiddleware);
```

**claude-mem** captura automáticamente:
- Nuevo middleware: jwt.middleware.ts
- División de rutas: /api/* (JWT) vs /admin/* (sesiones)
- Compatibilidad hacia atrás mantenida

---

### Fin del Día 3

**Usuario**: "Registrar el estado de la migración"

**Actualización de Memoria en Serena**:
```bash
serena write_memory "jwt_migration_status" "$(cat <<'EOF'
JWT Migration Status (Day 3):

Completed:
- JwtService implemented (jose library)
- UserController.login() updated to return JWT
- jwtAuthMiddleware created and applied to /api/* routes
- Admin routes still use sessions (/admin/*)

Files Modified:
- src/auth/jwt.service.ts (new)
- src/middleware/jwt.middleware.ts (new)
- src/controllers/user.controller.ts (updated)
- src/app.ts (route split)

Next Steps (Day 4):
1. Write tests for JwtService
2. Test login flow end-to-end
3. Update API clients to use JWT (frontend, mobile)
4. Monitor logs for any session-related errors

Rollback Plan:
- Keep session code intact (not deleted)
- Can revert by changing app.ts route config
- Database unchanged (no schema migration needed)
EOF
)"
```

**El dashboard de claude-mem** muestra:
- 3 días de historial
- 217 observaciones en total
- 3 memorias en Serena (arch, refresh_tokens, migration_status)
- 8 archivos modificados

---

## Día 4: Testing y Validación

### Mañana: Reanudación de Sesión

**Claude** (contexto auto-inyectado):
```
Sesiones Anteriores (Día 1-3):
- Día 1: Se exploró auth, se decidió JWT
- Día 2: Se implementó JwtService
- Día 3: Se actualizó endpoint de login, se creó middleware JWT
- Estado: /api/* usa JWT, /admin/* usa sesiones
- Siguiente: Escribir tests, validar end-to-end
```

**Usuario**: "Escribir tests para JwtService"

**Claude** (conoce la implementación del Día 2):
```typescript
// src/auth/__tests__/jwt.service.test.ts
import { JwtService } from '../jwt.service';

describe('JwtService', () => {
  let jwtService: JwtService;

  beforeEach(() => {
    jwtService = new JwtService('test-secret-key-32-chars-long!!');
  });

  describe('generateToken', () => {
    it('should generate valid JWT token', async () => {
      const token = await jwtService.generateToken('user-123', 'test@example.com');

      expect(token).toBeDefined();
      expect(typeof token).toBe('string');
      expect(token.split('.')).toHaveLength(3); // JWT format: header.payload.signature
    });

    it('should include userId and email in payload', async () => {
      const token = await jwtService.generateToken('user-456', 'user@example.com');
      const payload = await jwtService.verifyToken(token);

      expect(payload.userId).toBe('user-456');
      expect(payload.email).toBe('user@example.com');
    });

    it('should set 24h expiration', async () => {
      const token = await jwtService.generateToken('user-789', 'exp@example.com');
      const payload = await jwtService.verifyToken(token);

      // JWT exp is in seconds, not milliseconds
      const now = Math.floor(Date.now() / 1000);
      const expectedExp = now + (24 * 60 * 60); // 24 hours

      expect(payload.exp).toBeGreaterThan(now);
      expect(payload.exp).toBeLessThanOrEqual(expectedExp + 10); // 10s tolerance
    });
  });

  describe('verifyToken', () => {
    it('should verify valid token', async () => {
      const token = await jwtService.generateToken('user-abc', 'valid@example.com');
      const payload = await jwtService.verifyToken(token);

      expect(payload).toEqual({
        userId: 'user-abc',
        email: 'valid@example.com',
        iat: expect.any(Number),
        exp: expect.any(Number)
      });
    });

    it('should throw on invalid token', async () => {
      await expect(jwtService.verifyToken('invalid.token.here'))
        .rejects.toThrow();
    });

    it('should throw on expired token', async () => {
      // Create token with -1h expiration (already expired)
      const jwtService2 = new JwtService('test-secret');
      const expiredToken = await jwtService2.generateToken('user-old', 'old@example.com');

      // Wait 2 seconds (simulate expiration)
      await new Promise(resolve => setTimeout(resolve, 2000));

      await expect(jwtService2.verifyToken(expiredToken))
        .rejects.toThrow('expired');
    });

    it('should throw on token with wrong secret', async () => {
      const token = await jwtService.generateToken('user-123', 'test@example.com');

      // Try to verify with different secret
      const jwtService2 = new JwtService('different-secret-key-here!!!!');
      await expect(jwtService2.verifyToken(token))
        .rejects.toThrow();
    });
  });
});
```

**Ejecutar Tests**:
```bash
npm test jwt.service.test.ts

# Salida:
# JwtService
#   generateToken
#     ✓ should generate valid JWT token (45ms)
#     ✓ should include userId and email in payload (32ms)
#     ✓ should set 24h expiration (28ms)
#   verifyToken
#     ✓ should verify valid token (21ms)
#     ✓ should throw on invalid token (15ms)
#     ✓ should throw on expired token (2018ms)
#     ✓ should throw on token with wrong secret (19ms)
#
# Tests: 7 passed, 7 total
```

**claude-mem** captura automáticamente:
- Archivo de test creado (jwt.service.test.ts)
- 7 casos de test (todos pasando)
- Casos límite testeados (inválido, expirado, secret incorrecto)

---

### Tarde: Test End-to-End

**Usuario**: "Probar el flujo completo de login"

**Test E2E Manual**:
```bash
# 1. Login (obtener JWT)
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Respuesta:
# {
#   "success": true,
#   "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiJ1c2VyLTEyMyIsImVtYWlsIjoidGVzdEBleGFtcGxlLmNvbSIsImlhdCI6MTcwNzU4MjAwMCwiZXhwIjoxNzA3NjY4NDAwfQ.xYz..."
# }

# 2. Acceder a endpoint protegido de la API
curl -X GET http://localhost:3000/api/profile \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

# Respuesta:
# {
#   "userId": "user-123",
#   "email": "test@example.com",
#   "profile": { ... }
# }

# 3. Probar sin token (debería fallar)
curl -X GET http://localhost:3000/api/profile

# Respuesta:
# { "error": "Missing or invalid token" }

# 4. Probar ruta de admin (debería seguir usando sesiones)
curl -X GET http://localhost:3000/admin/dashboard \
  -H "Cookie: connect.sid=s%3A..."

# Respuesta:
# { "dashboard": "admin data" }
```

**Todos los tests pasan.**

**Registrar Validación (Serena)**:
```bash
serena write_memory "jwt_validation_results" "$(cat <<'EOF'
JWT Validation Results (Day 4):

Unit Tests: 7/7 passed
- Token generation works
- Token verification works
- Expiration handling correct
- Error cases handled (invalid, expired, wrong secret)

E2E Tests: 4/4 passed
- Login returns JWT
- Protected routes accept JWT
- Unauthorized requests rejected
- Admin routes still use sessions (backward compatibility)

Performance:
- Token generation: ~30ms
- Token verification: ~20ms
- No Redis dependency (stateless)

Observations:
- Frontend needs update to store JWT (localStorage)
- Mobile app needs update to send Authorization header
- Consider token refresh after 24h (Phase 2)

Ready for deployment
EOF
)"
```

---

### Fin del Día 4

**Demo de Búsqueda en Memoria**:

```bash
# El usuario busca en el historial de sesión
"Search my memory for JWT decisions"
```

**claude-mem devuelve**:
```
Encontradas 3 sesiones relevantes:

Sesión 1 (Día 1):
- Decisión: JWT para API, sesiones para admin
- Librería: jose (40% más ligera)

Sesión 2 (Día 2):
- Se implementó JwtService
- Se difirieron refresh tokens a Fase 2

Sesión 4 (Día 4):
- Todos los tests pasando (7/7 unitarios, 4/4 E2E)
- Listo para deploy
```

**Estado Final del Memory Stack**:

| Capa | Contenido | Herramienta |
|-------|---------|------|
| **Captura de sesión** | 4 días, 312 observaciones | claude-mem |
| **Decisiones manuales** | 4 memorias (arch, refresh, migration, validation) | Serena |
| **Descubrimiento de código** | 8 archivos modificados, grafo de llamadas actualizado | grepai |

---

## Día 5: Deploy

### Mañana: Verificación Pre-Deploy

**Usuario**: "¿Qué logramos esta semana?"

**Claude** (consulta claude-mem):
```
"Show summary of JWT migration project"
```

**Resumen completo de claude-mem**:
```
Resumen del Proyecto de Migración JWT (5 días):

Día 1: Descubrimiento y Planificación
- Se exploró el sistema de auth (4 archivos clave)
- Decisión: JWT para API, sesiones para admin
- Librería: jose (40% más ligera, mejor TS)

Día 2: Implementación
- Se instaló jose
- Se creó JwtService (generateToken, verifyToken)
- Se difirieron refresh tokens a Fase 2

Día 3: Integración
- Se actualizó UserController.login()
- Se creó jwtAuthMiddleware
- Se aplicó a /api/*, se mantuvieron sesiones para /admin/*

Día 4: Testing
- Tests unitarios: 7/7 pasaron
- Tests E2E: 4/4 pasaron
- Validación completa

Impacto:
- Archivos modificados: 8
- Llamadas a herramientas: 312
- Dependencias eliminadas: express-session, connect-redis
- Dependencias agregadas: jose
- Rendimiento: Stateless (sin lookups a Redis)

Listo para deploy
```

**Memorias de Serena Disponibles**:
```bash
serena list_memories

# Salida:
# 1. auth_architecture (Día 1)
# 2. jwt_refresh_tokens (Día 2)
# 3. jwt_migration_status (Día 3)
# 4. jwt_validation_results (Día 4)
```

---

### Tarde: Deploy y Handoff

**Usuario**: "Deploy a staging"

```bash
# Deploy a staging
git checkout -b feature/jwt-migration
git add .
git commit -m "feat: migrate API authentication to JWT

- Replace express-session with JWT (jose library)
- Apply JWT to /api/* routes
- Keep sessions for /admin/* routes
- Add comprehensive tests (7 unit, 4 E2E)
- All tests passing

Breaking changes: None (backward compatible)
Migration: None required (no DB changes)
Rollback: Change app.ts route config"

git push origin feature/jwt-migration

# Crear PR
gh pr create --title "Migrate API to JWT authentication" \
  --body "$(serena read_memory jwt_migration_status)"
```

**Documento de Handoff** (generado automáticamente desde memorias):
```bash
# Generar documento de handoff desde memorias de Serena
serena read_memory auth_architecture > docs/jwt-migration.md
serena read_memory jwt_migration_status >> docs/jwt-migration.md
serena read_memory jwt_validation_results >> docs/jwt-migration.md
```

**Resultado**: Documentación completa de decisiones arquitectónicas, detalles de implementación y resultados de validación.

---

## Puntos Clave

### El Memory Stack en Acción

**Sin Memory Stack**:
- Releer archivos todos los días (~200 archivos x 5 días = 1000 lecturas)
- Perder contexto entre sesiones
- Olvidar decisiones arquitectónicas
- Documentación manual de decisiones

**Con Memory Stack (claude-mem + Serena + grepai)**:
- Contexto auto-inyectado cada mañana (0 relecturas)
- Decisiones arquitectónicas preservadas (4 memorias en Serena)
- Grafo de llamadas mantenido (trazas de grepai)
- Historial completo de sesiones (312 observaciones)
- **Resultado**: Proyecto de 5 días completado con retención total del contexto

---

### Eficiencia de Tokens

| Métrica | Sin | Con Memory Stack | Ahorro |
|--------|---------|-------------------|---------|
| **Lecturas de archivos** | 1000 | 150 (85% de reducción) | 850 lecturas |
| **Tokens de entrada** | ~500k | ~75k (85% de reducción) | 425k tokens |
| **Pérdida de contexto** | Cada sesión | Nunca | 100% de retención |
| **Recall de decisiones** | Notas manuales | 4 memorias en Serena | Instantáneo |

**Impacto de la Divulgación Progresiva**:
- Consulta de resumen del Día 5: 3 capas (búsqueda -> timeline -> detalles)
- Sin: Cargar las 312 observaciones (~50k tokens)
- Con: Cargar resumen -> 5 sesiones -> 1 detalle (~5k tokens)
- **Ahorro**: 90% de tokens

---

### Perspectivas Prácticas

**Cuándo Usar Cada Herramienta**:

1. **claude-mem** (automático):
   - Inicio/fin de sesión (auto)
   - "¿Qué hicimos ayer?"
   - "Muéstrame el historial completo del proyecto"

2. **Serena** (manual, alto valor):
   - Decisiones arquitectónicas
   - Elecciones de librerías
   - Estado de migraciones
   - Planes de rollback

3. **grepai** (descubrimiento semántico):
   - "Encontrar código de autenticación"
   - "¿Quién llama a esta función?"
   - "Mostrar grafo de dependencias"

4. **rg** (búsqueda exacta):
   - "Encontrar sentencias de import"
   - "Mostrar todos los TODOs"
   - "Buscar patrón específico"

---

### Análisis de Costos

**Proyecto de 5 Días**:

| Herramienta | Costo | Notas |
|------|------|-------|
| **claude-mem** | $4.68 | 312 observaciones x $0.15/100 |
| **Serena** | Gratis | Almacenamiento local |
| **grepai** | Gratis | Ollama local |
| **Total** | **$4.68** | Por 5 días de memoria perfecta |

**ROI**: 850 lecturas de archivos menos x ~500 tokens/lectura = 425k tokens ahorrados = $4.25 (a $0.01/1k tokens)

**Costo neto**: $0.43 por memoria completa durante 5 días

---

## Recursos

**Herramientas del Memory Stack**:
- [claude-mem GitHub](https://github.com/thedotmack/claude-mem)
- [Serena GitHub](https://github.com/oraios/serena)
- [grepai GitHub](https://github.com/yoanbernabeu/grepai)

**Secciones de la Guía**:
- Sección 8.2.3: Serena (Symbol Memory)
- Sección 8.2.4: grepai (Semantic Search)
- Sección 8.2.5: claude-mem (Automatic Session Memory)
- Matriz de Decisión de Herramientas de Memoria: guide/ultimate-guide.md:8630

---

**Flujo de trabajo creado**: 2026-02-10
**Versión de la guía**: 3.24.0
**Autor**: Florian BRUNIAUX + Claude (Anthropic)
