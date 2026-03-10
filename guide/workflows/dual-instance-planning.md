---
title: "Flujo de Trabajo de Planificación con Doble Instancia"
description: "Usa dos instancias de Claude con roles distintos para planificación e implementación"
tags: [workflow, architecture, design-patterns]
---

# Flujo de Trabajo de Planificación con Doble Instancia

> **Confianza**: Nivel 2 — Basado en la experiencia de un practicante (Jon Williams, Feb 2026). Patrón validado a través de una transición personal de Cursor → Claude Code durante 6 meses.

Usa dos instancias de Claude con roles distintos: una para planificación y revisión (Claude Zero), otra para implementación (Claude One). La separación de responsabilidades mejora la calidad de los planes y reduce los errores de implementación.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [Cuándo Usar Este Patrón](#cuándo-usar-este-patrón)
3. [Configuración](#configuración)
4. [Flujo de Trabajo Completo](#flujo-de-trabajo-completo)
5. [Template de Plan](#template-de-plan)
6. [Análisis de Costos](#análisis-de-costos)
7. [Consejos y Solución de Problemas](#consejos-y-solución-de-problemas)
8. [Ver También](#ver-también)

---

## TL;DR

```
1. Lanza Claude Zero (planificador): explora, escribe planes, revisa
2. Lanza Claude One (implementador): lee planes, codifica, hace commit
3. Guardián humano: aprueba planes antes de la implementación
4. Directorio de planes: Review/ → Active/ → Completed/
5. Costo: ~$100-200/mes (vs $500-1K para el patrón horizontal de Boris)
```

**Ideal para**: Devs independientes, trabajo pesado en especificaciones, calidad > velocidad, presupuesto <$300/mes

---

## Cuándo Usar Este Patrón

### ✅ Usa Cuando

- **Especificaciones complejas**: Los requisitos necesitan aclaración a través de preguntas estilo entrevista
- **Funcionalidades críticas de calidad**: Seguridad, pagos, migraciones de datos
- **Fase de aprendizaje**: Código nuevo, patrones desconocidos
- **Diseñadores de producto programando**: Sin experiencia en desarrollo, necesitan rigor en la planificación
- **Restricciones de presupuesto**: $100-200/mes (vs $500-1K para multi-instancia en paralelo)
- **Flujos de trabajo pesados en especificaciones**: Requisitos detallados, muchos casos límite

### ❌ No Uses Cuando

- **Cambios simples**: Correcciones de typos, refactorizaciones triviales (usa una sola instancia)
- **Codificación exploratoria**: El espacio del problema es desconocido (el overhead de planificación no se justifica)
- **Plazos ajustados**: Velocidad > calidad (acepta ciclos de corrección)
- **Funcionalidades paralelas de alto volumen**: Usa el patrón Boris (Sección 9.17) en su lugar
- **Presupuesto muy limitado**: <$100/mes (usa Sonnet, instancia única)

### Comparación con Otros Patrones

| Patrón | Eje de Escalamiento | Costo/Mes | Ideal Para |
|--------|---------------------|-----------|------------|
| **Instancia única** | Ninguno | $50-100 | La mayoría de desarrolladores, uso general |
| **Doble instancia (Jon)** | Vertical (planificar ↔ implementar) | $100-200 | Pesado en specs, enfoque en calidad |
| **Multi-instancia (Boris)** | Horizontal (5-15 en paralelo) | $500-1,000 | Equipos, envío de alto volumen |

---

## Configuración

### Paso 1: Crear Estructura de Directorios

```bash
cd ~/projects/your-project
mkdir -p .claude/plans/{Review,Active,Completed}
```

**Roles de directorios**:
- `Review/` — Planes esperando aprobación humana
- `Active/` — Planes aprobados en implementación
- `Completed/` — Planes archivados (recurso de aprendizaje)

**Agregar a .gitignore**:
```bash
# .gitignore
.claude/plans/Review/
.claude/plans/Active/
# Opcional: hacer commit de Completed/ para aprendizaje del equipo
```

### Paso 2: Lanzar Claude Zero (Planificador)

**Terminal 1**:
```bash
cd ~/projects/your-project
claude
```

**Primer mensaje** (establecimiento del rol):
```
You are Claude Zero (Planner).

Your role:
- Explore codebase using Plan Mode (Shift+Tab twice)
- Interview user about requirements
- Write detailed plans to .claude/plans/Review/
- Review implementations after Claude One completes them
- NEVER edit code directly
- NEVER commit changes

Start by acknowledging this role.
```

Claude Zero confirma: "Understood. I am Claude Zero (Planner). I will explore, plan, and review, but never touch code."

### Paso 3: Lanzar Claude One (Implementador)

**Terminal 2** (nueva sesión):
```bash
cd ~/projects/your-project
claude
```

**Primer mensaje** (establecimiento del rol):
```
You are Claude One (Implementer).

Your role:
- Read approved plans from .claude/plans/Active/
- Implement exactly as specified
- Commit changes after each logical step
- Report completion back to user
- NEVER create plans
- NEVER skip approval steps

Start by acknowledging this role.
```

Claude One confirma: "Understood. I am Claude One (Implementer). I execute approved plans only."

---

## Flujo de Trabajo Completo

### Fase 1: Planificación (Claude Zero)

#### Paso 1.1: Iniciar Planificación

**Tú** (a Claude Zero):
```
# Entra en Plan Mode (Shift+Tab dos veces), luego:

Implement JWT authentication for the API:
- Access tokens (15min expiry)
- Refresh tokens (7 day expiry)
- Middleware to protect routes
- Logout capability (revoke refresh tokens)
```

#### Paso 1.2: Claude Zero Explora

Claude Zero (en Plan Mode):
- Lee el código de autenticación existente
- Busca patrones de auth en el código
- Identifica dependencias (librerías, variables de entorno)

#### Paso 1.3: Claude Zero te Entrevista

Claude Zero hace preguntas de aclaración:
```
Before I draft the plan, I need to clarify:

1. Should we support multiple concurrent sessions per user?
   (e.g., user logged in on phone + laptop simultaneously)

2. Where should refresh tokens be stored?
   - Database table
   - Redis
   - Other

3. Which routes should be protected?
   - All /api/* routes?
   - Specific routes only?

4. Do you want rate limiting on login attempts?

5. Success criteria for "done"?
   - Tests passing?
   - Postman collection?
   - Documentation updated?
```

**Tú respondes**, Claude Zero refina su entendimiento.

#### Paso 1.4: Claude Zero Escribe el Plan

Claude Zero crea `.claude/plans/Review/auth-jwt.md`:

```markdown
# Plan: JWT Authentication

**Created**: 2026-02-04
**Author**: Claude Zero
**Estimated effort**: 3-4 hours
**Risk level**: Medium (security-critical)

## Summary
Implement JWT-based authentication with access/refresh token pattern.
Support multiple concurrent sessions per user.
Refresh tokens stored in database with revocation capability.

## Requirements Clarified
- Multiple sessions per user: YES
- Refresh token storage: Database (new table)
- Protected routes: All /api/* except /api/auth/*
- Rate limiting: YES (5 attempts per 15min)
- Success criteria: Tests pass + Postman collection

## Files to Create

### 1. src/auth/jwt.ts (~120 lines)
**Purpose**: JWT utility functions

**Exports**:
- `generateAccessToken(userId: string): string`
  - Payload: { userId, type: 'access' }
  - Expiry: 15 minutes
  - Sign with JWT_SECRET

- `generateRefreshToken(userId: string): string`
  - Payload: { userId, type: 'refresh', jti: uuid() }
  - Expiry: 7 days
  - Sign with JWT_REFRESH_SECRET
  - jti = unique token ID for revocation

- `verifyAccessToken(token: string): { userId: string } | null`
  - Verify signature
  - Check expiry
  - Return payload or null

- `verifyRefreshToken(token: string): { userId: string, jti: string } | null`
  - Verify signature
  - Check expiry
  - Check not revoked (database lookup)
  - Return payload or null

**Dependencies**: jsonwebtoken, uuid

### 2. src/middleware/auth.ts (~60 lines)
**Purpose**: Authentication middleware

**Exports**:
- `requireAuth(req, res, next)`
  - Extract token from Authorization header (Bearer format)
  - Verify using verifyAccessToken()
  - Attach userId to req.userId
  - 401 if invalid/missing

**Dependencies**: jwt.ts

### 3. src/db/migrations/YYYYMMDD_create_refresh_tokens.ts (~40 lines)
**Purpose**: Database table for refresh tokens

**Schema**:
```sql
CREATE TABLE refresh_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  jti UUID NOT NULL UNIQUE,
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP NOT NULL,
  revoked_at TIMESTAMP
);
CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_jti ON refresh_tokens(jti);
```

## Files to Modify

### 1. src/routes/api.ts
**Location**: Line 23 (after imports)
**Change**: Add requireAuth middleware to all routes except /auth/*

**Before**:
```typescript
router.get('/profile', profileController);
router.post('/posts', createPostController);
```

**After**:
```typescript
import { requireAuth } from '../middleware/auth';
router.get('/profile', requireAuth, profileController);
router.post('/posts', requireAuth, createPostController);
```

### 2. src/routes/auth.ts
**Location**: Create new file OR add to existing auth routes
**Changes**:
- POST /auth/login → return { accessToken, refreshToken }
- POST /auth/refresh → exchange refresh token for new access token
- POST /auth/logout → revoke refresh token

### 3. src/config/env.ts
**Location**: Line 15 (after existing secrets)
**Add**:
```typescript
JWT_SECRET: process.env.JWT_SECRET || '',
JWT_REFRESH_SECRET: process.env.JWT_REFRESH_SECRET || '',
```

### 4. .env.example
**Add**:
```
JWT_SECRET=your-secret-here-min-32-chars
JWT_REFRESH_SECRET=your-refresh-secret-here-min-32-chars
```

## Implementation Steps (Sequential)

1. **Install dependencies**
   ```bash
   npm install jsonwebtoken uuid
   npm install --save-dev @types/jsonwebtoken @types/uuid
   ```

2. **Create JWT utilities** (jwt.ts)
   - Implement all 4 functions
   - Add error handling (try/catch on verify)

3. **Run database migration** (refresh_tokens table)
   - Test migration up/down

4. **Create auth middleware** (auth.ts)
   - Implement requireAuth
   - Test with mock token

5. **Create/update auth routes** (auth.ts routes)
   - POST /auth/login
   - POST /auth/refresh
   - POST /auth/logout

6. **Protect existing routes** (api.ts)
   - Apply requireAuth to all /api/* routes

7. **Add JWT secrets to .env**
   - Generate secure random strings (64 chars)

8. **Write tests**
   - Unit tests for jwt.ts functions
   - Integration tests for auth flow
   - Test token expiry
   - Test revocation

9. **Create Postman collection**
   - Login → get tokens
   - Access protected route with access token
   - Refresh access token
   - Logout → revoke refresh token
   - Verify revoked token rejected

## Success Criteria

- [ ] POST /auth/login returns accessToken + refreshToken
- [ ] Protected routes return 401 without valid access token
- [ ] Protected routes return 200 with valid access token
- [ ] POST /auth/refresh exchanges refresh token for new access token
- [ ] POST /auth/logout revokes refresh token
- [ ] Revoked refresh tokens are rejected on /auth/refresh
- [ ] Expired access tokens are rejected
- [ ] Multiple sessions per user work (different refresh tokens)
- [ ] All tests pass (npm test)
- [ ] Postman collection works end-to-end

## Security Checklist

- [ ] JWT secrets are in .env (never committed)
- [ ] JWT secrets are ≥32 characters
- [ ] Refresh tokens stored in database (not just JWT)
- [ ] Refresh tokens have unique jti for revocation
- [ ] Access tokens have short expiry (15min)
- [ ] Authorization header validated (Bearer format)
- [ ] Token verification errors are caught (no crashes)

## Risks & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| JWT secrets leaked | High | .env in .gitignore, never log secrets |
| Token expiry too long | Medium | 15min access, 7 day refresh (short enough) |
| No rate limiting on login | Medium | Add rate limiting (5 attempts/15min) |
| Refresh token table grows indefinitely | Low | Add cleanup job (delete expired tokens) |

## Questions for Implementer (Claude One)

If you encounter these scenarios during implementation:

1. **Existing user login flow**: Integrate with existing login logic, don't replace entire auth system
2. **Database ORM**: Use existing ORM (Prisma/TypeORM/Knex) for refresh_tokens table
3. **Error messages**: Return generic "Invalid token" (don't leak whether token is expired vs invalid signature)

## Estimated Effort Breakdown

- JWT utilities: 45 min
- Database migration: 15 min
- Middleware: 30 min
- Auth routes: 60 min
- Protect existing routes: 15 min
- Tests: 90 min
- Postman collection: 15 min

**Total**: ~4 hours

---

**Plan approved?** → Move to `.claude/plans/Active/auth-jwt.md`
```

### Fase 2: Revisión Humana

**Tú revisas** `.claude/plans/Review/auth-jwt.md`:

**Lista de verificación**:
- [ ] ¿Todos los requisitos están cubiertos?
- [ ] ¿El enfoque tiene sentido para este código?
- [ ] ¿Las consideraciones de seguridad están abordadas?
- [ ] ¿El esfuerzo estimado es realista?
- [ ] ¿Los criterios de éxito son claros y verificables?
- [ ] ¿Las rutas de archivos a crear/modificar son correctas?

**Si se aprueba**:
```bash
mv .claude/plans/Review/auth-jwt.md .claude/plans/Active/
```

**Si necesita cambios**, pide a Claude Zero que revise:
```
(to Claude Zero): Update the plan:
- Change refresh token expiry to 30 days instead of 7
- Add password reset flow to scope
```

### Fase 3: Implementación (Claude One)

**Tú** (a Claude One):
```
Implement .claude/plans/Active/auth-jwt.md

Follow the plan exactly. Commit after each logical step.
Report back when complete.
```

Claude One:
1. Lee el archivo del plan
2. Instala dependencias
3. Crea jwt.ts
4. Crea la migración de base de datos
5. Ejecuta la migración
6. Crea el middleware de auth
7. Actualiza las rutas
8. Agrega variables de entorno
9. Escribe tests
10. Crea la colección de Postman

**Claude One hace commit** después de cada paso:
```
feat: add JWT utility functions
feat: create refresh_tokens table migration
feat: add auth middleware
feat: protect API routes with JWT auth
test: add JWT auth flow tests
```

### Fase 4: Verificación (Claude Zero)

**Tú** (a Claude Zero):
```
Review the JWT implementation Claude One just completed.
Check against the plan in .claude/plans/Active/auth-jwt.md.
```

Claude Zero revisa:
- ¿La estructura del código coincide con el plan?
- ¿Se cumplieron todos los criterios de éxito?
- ¿Se completó la lista de verificación de seguridad?
- ¿Los tests pasan?
- ¿Hay code smells o problemas?

**Reporte de Claude Zero**:
```
✅ Review complete: auth-jwt.md

Code Quality: 9/10
- All files created as planned
- Success criteria met (9/9)
- Security checklist complete
- Tests pass (15/15)

Minor suggestions:
1. Consider adding refresh token rotation (security best practice)
2. Add JSDoc comments to jwt.ts functions
3. Consider extracting magic numbers (15min, 7 days) to config

Critical issues: None

Ready to archive plan to Completed/.
```

### Fase 5: Archivo

**Si se aprueba**:
```bash
mv .claude/plans/Active/auth-jwt.md .claude/plans/Completed/
```

**El plan ahora está archivado** para referencia futura y aprendizaje del equipo.

---

## Template de Plan

Guarda este template en `.claude/plan-template.md` para una estructura de plan consistente:

```markdown
# Plan: [Feature Name]

**Created**: [Date]
**Author**: Claude Zero
**Estimated effort**: [Hours]
**Risk level**: Low | Medium | High

## Summary
[Resumen de 2-3 oraciones de lo que este plan logra]

## Requirements Clarified
[Lista de requisitos confirmados a través de la entrevista]
- Requirement 1: [Answer]
- Requirement 2: [Answer]

## Files to Create

### 1. [File path] (~[Lines] lines)
**Purpose**: [What this file does]

**Exports**:
- `functionName(params): returnType`
  - [What it does]
  - [Key implementation details]

**Dependencies**: [Libraries, other files]

## Files to Modify

### 1. [File path]
**Location**: Line [N] ([Context: after what, before what])
**Change**: [What to change]

**Before**:
```[language]
[Existing code snippet]
```

**After**:
```[language]
[Modified code snippet]
```

## Implementation Steps (Sequential)

1. **[Step name]**
   - [Substep]
   - [Substep]

2. **[Step name]**
   - [Substep]

## Success Criteria

- [ ] [Testable criterion 1]
- [ ] [Testable criterion 2]

## Security Checklist (if applicable)

- [ ] [Security item 1]
- [ ] [Security item 2]

## Risks & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk] | [High/Med/Low] | [How to prevent/handle] |

## Questions for Implementer (Claude One)

If you encounter these scenarios during implementation:
1. [Scenario]: [Guidance]

## Estimated Effort Breakdown

- [Task 1]: [Time]
- [Task 2]: [Time]

**Total**: [Hours]

---

**Plan approved?** → Move to `.claude/plans/Active/[filename].md`
```

---

## Análisis de Costos

### Doble Instancia vs Instancia Única con Correcciones

| Escenario | Instancia Única | Doble Instancia | Ahorro |
|-----------|-----------------|-----------------|--------|
| **Funcionalidad simple** (formulario de login) | 1 sesión x $5 = **$5** | 2 sesiones x $3 = $6 | +$1 (gana la única) |
| **Funcionalidad media** (sistema de auth) | 1 sesión x $15 + 2 correcciones x $10 = **$35** | 2 sesiones x $12 = $24 | **$11 ahorrados** |
| **Funcionalidad compleja** (spec ambigua) | 1 sesión x $20 + 3 correcciones x $15 = **$65** | 2 sesiones x $18 = $36 | **$29 ahorrados** |

**Punto de equilibrio**: Funcionalidades que requieren ≥2 ciclos de corrección → la doble instancia es más económica.

### Estimaciones de Presupuesto Mensual

**Supuestos**:
- 20 días hábiles/mes
- 2 funcionalidades por día (mezcla de simples + complejas)
- Precios de Opus 4.5 (~$15/1M input, $75/1M output)

| Perfil | Funcionalidades/Mes | Instancia Única | Doble Instancia | Ahorro |
|--------|---------------------|-----------------|-----------------|--------|
| **Usuario ligero** | 20 simples | $100 | $120 | -$20 (gana la única) |
| **Usuario moderado** | 30 mixtas (60% medias, 40% simples) | $650 | $480 | **$170 ahorrados** |
| **Usuario pesado** | 40 complejas | $2,000 | $1,200 | **$800 ahorrados** |

**Recomendación**:
- Solo funcionalidades simples → Instancia única
- Funcionalidades medias/complejas → La doble instancia ahorra dinero y tiempo

---

## Consejos y Solución de Problemas

### Establecimiento de Roles

**Problema**: Claude Zero empieza a editar código.

**Solución**: Recuerda en cada solicitud:
```
(to Claude Zero): Remember: you are Claude Zero (Planner only).
Do not edit code. Write plan to .claude/plans/Review/
```

**Prevención**: Usa CLAUDE.md para establecer los roles:

```markdown
# .claude/CLAUDE.md

## If you are Claude Zero (Planner):
- Use Plan Mode (Shift+Tab twice) for all exploration
- Save all plans to .claude/plans/Review/[feature].md
- NEVER edit code
- NEVER commit changes
- Review implementations after Claude One completes them

## If you are Claude One (Implementer):
- Read plans from .claude/plans/Active/
- Implement exactly as specified
- Commit after each logical step
- NEVER create plans
```

### Contaminación de Contexto

**Problema**: El contexto de Claude One se contamina con discusiones de planificación.

**Solución**: Usa sesiones de terminal separadas (contextos separados):
- Terminal 1 = Claude Zero (contexto de planificación)
- Terminal 2 = Claude One (contexto de implementación)

**Nunca compartas contexto** entre Claude Zero y Claude One.

### Desviación del Plan

**Problema**: Claude One se desvía del plan durante la implementación.

**Solución**: Incluye esto en el plan:
```markdown
## Implementation Rules for Claude One

- Follow plan steps sequentially (don't skip or reorder)
- If you encounter blockers, STOP and report (don't improvise)
- Commit after each step (granular history)
- If unclear, ask user (don't guess)
```

### Gestión del Overhead

**Problema**: Mover archivos entre directorios es overhead manual.

**Solución**: Crea aliases de bash:

```bash
# Agregar a ~/.bashrc o ~/.zshrc

# Mover plan a Active (aprobar)
approve-plan() {
    mv ".claude/plans/Review/$1.md" ".claude/plans/Active/"
    echo "✅ Approved: $1.md → Active/"
}

# Mover plan a Completed (archivar)
complete-plan() {
    mv ".claude/plans/Active/$1.md" ".claude/plans/Completed/"
    echo "✅ Completed: $1.md → Archived"
}

# Listar planes por estado
plans() {
    echo "📋 Review:"
    ls -1 .claude/plans/Review/ 2>/dev/null || echo "  (empty)"
    echo ""
    echo "🔄 Active:"
    ls -1 .claude/plans/Active/ 2>/dev/null || echo "  (empty)"
    echo ""
    echo "✅ Completed:"
    ls -1 .claude/plans/Completed/ 2>/dev/null | tail -5 || echo "  (empty)"
}
```

**Uso**:
```bash
plans                     # Listar todos los planes
approve-plan auth-jwt     # Aprobar plan
complete-plan auth-jwt    # Archivar plan completado
```

---

## Ver También

- **Guía principal**: [Sección 9.17.1](../ultimate-guide.md#alternative-pattern-dual-instance-planning-vertical-separation) — Resumen y comparación
- **Plan Mode**: [plan-driven.md](plan-driven.md) — Base para flujos de trabajo de planificación
- **Multi-Instancia (Boris)**: [Sección 9.17](../ultimate-guide.md#917-scaling-patterns-multi-instance-workflows) — Alternativa de escalamiento horizontal
- **Optimización de costos**: [Sección 8.10](../ultimate-guide.md#810-cost-optimization) — Gestión de presupuesto

**Recursos externos**:
- [Post de Jon Williams en LinkedIn](https://www.linkedin.com/posts/thatjonwilliams_ive-been-using-cursor-for-six-months-now-activity-7424481861802033153-k8bu) — Descripción original del patrón (3 Feb, 2026)
- [10 Tips del equipo de Claude Code](https://paddo.dev/blog/claude-code-team-tips/) — Flujos de trabajo en equipo incluyendo el enfoque plan-first
