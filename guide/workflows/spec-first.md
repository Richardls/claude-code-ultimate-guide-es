---
title: "Desarrollo Spec-First con Claude"
description: "Define especificaciones en CLAUDE.md antes de la implementación para un desarrollo estructurado"
tags: [workflow, architecture, config]
---

# Desarrollo Spec-First con Claude

> **Confianza**: Nivel 2 — Validado por múltiples equipos en producción y alineado con la guía oficial de SDD.

Define lo que quieres en CLAUDE.md ANTES de pedirle a Claude que construya. Una iteración bien estructurada equivale a 8 iteraciones sin estructura.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [El Patrón](#el-patrón)
3. [Granularidad de Tareas: Dimensionar Trabajo para Agentes](#granularidad-de-tareas-dimensionar-trabajo-para-agentes)
4. [Templates de Spec en CLAUDE.md](#templates-de-spec-en-claudemd)
5. [Flujo de Trabajo Paso a Paso](#flujo-de-trabajo-paso-a-paso)
6. [Integración con Herramientas](#integración-con-herramientas)
7. [Cuándo Usar](#cuándo-usar)
8. [Anti-Patrones](#anti-patrones)
9. [Ver También](#ver-también)

---

## TL;DR

```
1. Escribir spec en CLAUDE.md
2. Claude lee la spec automáticamente
3. La implementación sigue la spec exactamente
4. Verificar contra la spec
```

CLAUDE.md ES tu archivo de spec. Trátalo como un contrato.

---

## El Patrón

El Desarrollo Spec-First invierte el flujo típico de codificación con IA:

```
Tradicional:        Spec-First:
───────────         ──────────
Prompt → Código     Spec → Prompt → Código → Verificar
  │                   │               │       │
  └─ Esperando que    └── Contrato    └── Sigue la spec
     sea lo que           definido         └── Verificar contra spec
     quieres
```

La spec se convierte en la fuente de verdad que:
- Restringe lo que Claude construye
- Documenta decisiones para el equipo
- Permite verificar la completitud

---

## Granularidad de Tareas: Dimensionar Trabajo para Agentes

Antes de escribir la spec, verifica que la tarea tenga el tamaño correcto. Los agentes funcionan mejor con **slices verticales** — unidades delgadas de extremo a extremo que atraviesan todas las capas pero implementan exactamente un comportamiento de usuario completo (ej. "restablecimiento de contraseña por email", no "sistema de autenticación").

**Regla general**: Una sesión de agente = un slice vertical. Si la descripción de la tarea requiere "y" entre dos comportamientos de usuario, divídela.

### Checklist de Calidad del PRD

Ejecuta esto antes de entregar cualquier tarea a un agente. Seis dimensiones a verificar:

| Dimensión | Pregunta a hacer | Señal de alerta |
|-----------|-----------------|-----------------|
| **Claridad del Problema** | ¿El enunciado del problema es inequívoco? | "Mejorar el rendimiento" |
| **Criterios Testeables** | ¿Se puede verificar la completitud automáticamente? | "Funciona bien" |
| **Límites de Alcance** | ¿Qué está explícitamente FUERA del alcance? | Nada listado como excluido |
| **Done Observable** | ¿Cómo se ve "terminado" para un usuario? | Descripción solo interna |
| **Claridad de Requisitos** | ¿No hay detalles de implementación en la spec? | "Usar Redis para caché" |
| **Terminología** | ¿Se usan los mismos términos en todo el documento? | "usuario" y "cuenta" mezclados |

Una tarea que falla en 2+ dimensiones necesita retrabajo antes de que un agente la toque. La revisión de la spec detecta ambigüedad que de otra forma aparecería como implementación incorrecta a mitad de sesión.

```
❌ Demasiado grande, ambiguo:
"Add user authentication to the app"

✅ Un slice vertical:
"Users can log in with email + password.
- POST /auth/login returns JWT on success, 401 on failure
- Invalid credentials show 'Email or password incorrect' (not which is wrong)
- Session expires after 24h
- Out of scope: OAuth, password reset, remember me"
```

---

## Templates de Spec en CLAUDE.md

### Spec de Feature (Más Común)

```markdown
## Feature: [Nombre]

### Descripción
[2-3 oraciones explicando el propósito de la feature]

### Capacidades
- MUST: [Funcionalidad requerida]
- MUST: [Otro requisito]
- SHOULD: [Deseable]
- MUST NOT: [Exclusiones explícitas]

### Tech Stack
- Required: [lib1, lib2, lib3]
- Forbidden: [lib4, lib5]

### Criterios de Aceptación
- [ ] Criterio 1: [Condición específica y testeable]
- [ ] Criterio 2: [Otra condición]
- [ ] Criterio 3: [Manejo de casos borde]

### Contrato de API (si aplica)
- Endpoint: POST /api/[resource]
- Request: { field1: string, field2: number }
- Response: { id: string, created: timestamp }
- Errors: 400 (validation), 404 (not found), 500 (server)
```

### Spec de Arquitectura

```markdown
## Arquitectura: [Nombre del Componente]

### Propósito
[Por qué existe este componente]

### Límites
- Posee: [De qué es responsable este componente]
- Delega a: [Qué manejan otros componentes]
- NO hace: [No-responsabilidades explícitas]

### Dependencias
- Upstream: [Componentes que llaman a este]
- Downstream: [Componentes que este llama]

### Flujo de Datos
```
Input → Validation → Processing → Output
         │              │
         └─ Errors ─────┘
```

### Restricciones
- Rendimiento: [Tiempo de respuesta, throughput]
- Seguridad: [Requisitos de auth, manejo de datos]
- Escalabilidad: [Carga esperada, límites]
```

### Spec de API

```markdown
## API: [Nombre del Endpoint]

### Endpoint
`POST /api/v1/[resource]`

### Autenticación
Bearer token requerido. Scopes: `read:resource`, `write:resource`

### Request
```json
{
  "field1": "string (required, max 255 chars)",
  "field2": "number (optional, default: 0)",
  "nested": {
    "subfield": "boolean"
  }
}
```

### Response
```json
{
  "id": "uuid",
  "created_at": "ISO 8601 timestamp",
  "data": { ... }
}
```

### Códigos de Error
| Código | Significado | Cuerpo de Respuesta |
|--------|------------|-------------------|
| 400 | Validación fallida | `{ "errors": [...] }` |
| 401 | No autenticado | `{ "message": "..." }` |
| 403 | No autorizado | `{ "message": "..." }` |
| 404 | Recurso no encontrado | `{ "message": "..." }` |
```

---

## Flujo de Trabajo Paso a Paso

### Paso 1: Escribir la Spec

Antes de cualquier solicitud de implementación, agrega la spec a CLAUDE.md:

```markdown
## Feature: User Authentication

### Capacidades
- MUST: Email/password login
- MUST: JWT token generation
- MUST: Password hashing with bcrypt
- SHOULD: Remember me functionality
- MUST NOT: Store plain text passwords

### Tech Stack
- Required: bcrypt, jsonwebtoken
- Forbidden: passport.js (too heavy for this use case)

### Criterios de Aceptación
- [ ] User can login with valid credentials
- [ ] Invalid credentials return 401
- [ ] Token expires after 24h (or 7d with remember me)
- [ ] Passwords hashed with cost factor 12
```

### Paso 2: Referenciar la Spec en el Prompt

```
Implement the User Authentication feature as specified in CLAUDE.md.
Follow the acceptance criteria exactly.
```

Claude lee CLAUDE.md automáticamente y sigue la spec.

### Paso 3: Verificar Contra la Spec

Después de la implementación, verifica:

```
Review the implementation against the User Authentication spec.
Check off each acceptance criterion that's satisfied.
List any gaps.
```

### Paso 4: Actualizar la Spec si es Necesario

Si los requisitos cambian durante la implementación:

```
Update the User Authentication spec to include:
- MUST: Rate limiting (5 attempts per minute)
Then implement the rate limiting.
```

---

## Integración con Herramientas

### Con Spec Kit (Greenfield)

```bash
# Install Spec Kit
npx @anthropic/spec-kit init

# Use slash commands
/speckit.constitution  # Define project guardrails
/speckit.specify       # Write feature specs
/speckit.plan          # Create implementation plan
/speckit.implement     # Build from spec
```

### Con OpenSpec (Brownfield)

```bash
# Install OpenSpec
npm install -g @fission-ai/openspec@latest
openspec init

# Use slash commands
/openspec:proposal "Add dark mode"  # Create change proposal
/openspec:apply add-dark-mode       # Implement changes
/openspec:archive add-dark-mode     # Merge to specs
```

### Con Plan Mode

```
[Press Shift+Tab to enter Plan Mode]

I need to implement the Payment Processing feature.
Review the spec in CLAUDE.md and create an implementation plan.
```

---

## Cuándo Usar

### Usa Spec-First

| Escenario | Por Qué |
|-----------|---------|
| Features nuevas | Definir antes de construir |
| Diseño de API | El contrato debe ser explícito |
| Decisiones de arquitectura | Documentar restricciones |
| Colaboración en equipo | Entendimiento compartido |
| Requisitos complejos | Reducir ambigüedad |

### Salta Spec-First

| Escenario | Por Qué |
|-----------|---------|
| Correcciones rápidas | El overhead no vale la pena |
| Exploración | Aún no sabes lo que quieres |
| Prototipado | Los requisitos van a cambiar |
| Cambios de una línea | Intención obvia |

---

## Anti-Patrones

### Specs Vagas

```markdown
# Incorrecto
## Feature: User Management
- Handle users

# Correcto
## Feature: User Management
### Capacidades
- MUST: Create user with email, password, name
- MUST: Update user profile (name, avatar)
- MUST: Soft delete (mark as inactive, don't remove data)
- MUST NOT: Allow duplicate emails
```

### Spec Después del Código

```
# Flujo incorrecto
1. Pedirle a Claude que implemente la feature
2. Escribir spec documentando lo que se construyó

# Flujo correcto
1. Escribir spec definiendo lo que se debe construir
2. Pedirle a Claude que implemente desde la spec
```

### Ignorar lo Prohibido

```markdown
# No olvides las exclusiones
### Tech Stack
- Required: React, TypeScript
- Forbidden: jQuery, vanilla JS, class components
             ↑ Estas restricciones previenen el desfase
```

---

## Diseño Modular de Specs

**Patrón**: Divide especificaciones grandes en múltiples archivos enfocados en lugar de meter todo en un solo CLAUDE.md.

### El Problema: CLAUDE.md Monolítico

Cuando las specs exceden ~200 líneas, surgen varios problemas:

- **Contaminación de contexto**: Claude tiene dificultades para extraer información relevante de un contexto inflado
- **Sobrecarga cognitiva**: Los desarrolladores no pueden escanear rápidamente lo que necesitan
- **Carga de mantenimiento**: Actualizar un área requiere navegar secciones no relacionadas
- **Degradación de rendimiento**: Archivos CLAUDE.md grandes ralentizan la carga y el procesamiento del contexto

### Cuándo Dividir

| Umbral | Acción |
|--------|--------|
| **<100 líneas** | Un solo CLAUDE.md está bien |
| **100-200 líneas** | Considerar dividir si existen dominios distintos |
| **>200 líneas** | **Dividir inmediatamente** — ya superaste el umbral de carga cognitiva |
| **Proyectos multi-equipo** | Dividir por dominio/propiedad sin importar el tamaño |

### Estrategias de División

**1. División por Feature**

```
CLAUDE.md              # Contexto principal del proyecto
CLAUDE-auth.md         # Spec de autenticación
CLAUDE-api.md          # Spec de endpoints de API
CLAUDE-billing.md      # Spec de procesamiento de pagos
```

**2. División por Rol**

```
CLAUDE.md              # Convenciones compartidas
CLAUDE-frontend.md     # Especificaciones de UI/UX
CLAUDE-backend.md      # Specs de API/base de datos
CLAUDE-infra.md        # Specs de DevOps/deployment
```

**3. División por Flujo de Trabajo**

```
CLAUDE.md              # Reglas de desarrollo diario
CLAUDE-testing.md      # Especificaciones de pruebas
CLAUDE-release.md      # Spec del proceso de release
CLAUDE-security.md     # Requisitos de seguridad
```

### Patrón de Implementación

**CLAUDE.md Principal** (se mantiene conciso):
```markdown
# Project: [NAME]

## Tech Stack
[Core technologies]

## Commands
[Daily commands]

## Rules
[Universal rules]

## Detailed Specs
- Authentication: See @CLAUDE-auth.md
- API Design: See @CLAUDE-api.md
- Testing: See @CLAUDE-testing.md
```

**CLAUDE-auth.md** (spec enfocada):
```markdown
# Authentication Specification

## Capabilities
- MUST: JWT-based authentication
- MUST: Refresh token rotation
- MUST NOT: Store tokens in localStorage

## API Contract
[Detailed auth endpoints...]

## Security Requirements
[Specific auth security rules...]
```

**Beneficios**:
- Claude puede referenciar archivos específicos con `@CLAUDE-auth.md`
- Carga de contexto más rápida (solo specs relevantes)
- Mantenimiento más fácil (editar un dominio sin afectar otros)
- Mejor colaboración en equipo (propiedad por archivo de spec)

**Fuente**: Addy Osmani, ["How to write a good spec for AI agents"](https://addyosmani.com/blog/good-spec/) (Ene 2026)

---

## Límites Operacionales

**Patrón**: Define límites explícitos para lo que los agentes de IA deben hacer automáticamente, preguntar sobre, o nunca tocar.

### El Sistema de Tres Niveles

Las specs tradicionales usan restricciones binarias (MUST/MUST NOT), pero el trabajo operacional requiere tres niveles:

| Nivel | Significado | Mapeo en Claude Code |
|-------|------------|---------------------|
| **Siempre** | Ejecutar automáticamente sin preguntar | Modo auto-accept |
| **Preguntar Primero** | Obtener confirmación del usuario antes de proceder | Modo por defecto |
| **Nunca** | Bloquear o requerir Plan Mode | Plan mode / Hook blocking |

### Template de Límites Operacionales

```markdown
## Boundaries

### Always (Auto-accept)
- Run tests after code changes
- Format code with Prettier
- Update imports when moving files
- Fix linting errors
- Add type annotations for untyped code

### Ask First (Confirm)
- Modify database schemas
- Add new dependencies
- Change API contracts
- Refactor >50 lines of code
- Update configuration files

### Never (Block)
- Push to production branch
- Commit secrets or API keys
- Delete data without backup
- Modify CI/CD workflows without review
- Bypass security checks
```

### Mapeo a Permisos de Claude Code

**Siempre → Permission Allowlist**:
```json
// In .claude/settings.json
{
  "permissions": {
    "allow": [
      "Bash(npm test*)",
      "Bash(npx prettier*)",
      "Bash(npx tsc*)"
    ]
  }
}
```

**Preguntar Primero → Modo Por Defecto**:
- Comportamiento estándar, pide confirmación para cada acción
- Usar para acciones con riesgo/impacto moderado

**Nunca → Plan Mode + Hooks**:
```bash
# Hook configured via settings.json (PreToolUse event)
#!/bin/bash
if [[ "$TOOL_NAME" == "Bash" ]] && [[ "$INPUT" =~ "git push origin main" ]]; then
  echo "BLOCKED: Direct push to main blocked. Use feature branches."
  exit 2  # Send feedback to Claude (non-zero exit blocks the action)
fi
```

### Marco de Decisión

Pregúntate para cada acción:
1. **¿Puede causar pérdida de datos?** → Preguntar Primero o Nunca
2. **¿Es reversible con git?** → Quizás Siempre
3. **¿Afecta a otros desarrolladores?** → Preguntar Primero
4. **¿Es un riesgo de seguridad?** → Nunca
5. **¿Es parte del flujo de trabajo estándar?** → Siempre

### Ejemplo: Desarrollo de API

```markdown
### Always
- Run unit tests (npm test)
- Validate request schemas
- Generate API documentation
- Check response formats

### Ask First
- Add new API endpoints
- Change existing endpoint signatures
- Modify authentication requirements
- Update rate limiting rules

### Never
- Expose internal endpoints publicly
- Log sensitive user data
- Disable authentication checks
- Remove rate limiting
```

### Mantenimiento

Revisa los límites trimestralmente:
- **Promover**: Acciones que nunca causaron problemas (Preguntar Primero → Siempre)
- **Degradar**: Acciones que causaron problemas (Siempre → Preguntar Primero)
- **Bloquear**: Errores repetidos (Preguntar Primero → Nunca)

**Fuente**: Addy Osmani, ["How to write a good spec for AI agents"](https://addyosmani.com/blog/good-spec/) (Ene 2026)

---

## Template de Spec de Comandos

**Patrón**: Documenta comandos ejecutables con salidas esperadas y manejo de errores.

### Por Qué Importan las Specs de Comandos

La mayoría de las specs se enfocan en **features** ("construir autenticación"), pero los **comandos** ("cómo probar la autenticación") son igualmente críticos para los agentes de IA.

### Estructura del Template

```markdown
## Commands

### [Categoría de Comando]

**Propósito**: [Lo que logra este comando]

#### Command: `[actual command]`
**When**: [Condición de activación]
**Expected Output**: [Cómo se ve el éxito]
**Error Handling**: [Qué hacer en caso de falla]
**Flags**: [Opciones importantes]

---
```

### Ejemplo: Comandos de Testing

```markdown
## Commands

### Testing

#### Command: `pnpm test`
**When**: Before every commit, after code changes
**Expected Output**:
- All tests pass (exit code 0)
- Coverage ≥80% (lines, branches, functions)
- No console warnings
**Error Handling**:
- If tests fail → Fix tests, don't skip
- If coverage drops → Add tests for uncovered code
- If warnings appear → Investigate before committing
**Flags**:
- `--coverage`: Generate coverage report
- `--watch`: Run in watch mode for development
- `--silent`: Suppress console output

#### Command: `pnpm test:e2e`
**When**: Before merging to main, in CI pipeline
**Expected Output**:
- All E2E scenarios pass
- Screenshots captured for failures
- Test duration <5 minutes
**Error Handling**:
- If flaky → Investigate race conditions, don't retry blindly
- If timeout → Check network mocks, async handling
- If screenshots differ → Review UI changes deliberately
**Flags**:
- `--headed`: Run with visible browser (debugging)
- `--project chromium`: Test specific browser
```

### Ejemplo: Build y Deployment

```markdown
## Commands

### Build

#### Command: `pnpm build`
**When**: Before deployment, in CI pipeline
**Expected Output**:
- Build succeeds (exit code 0)
- Output in `dist/` directory
- No TypeScript errors
- Bundle size <500KB (main chunk)
**Error Handling**:
- If TypeScript errors → Fix types, don't use `@ts-ignore`
- If bundle too large → Analyze with `pnpm analyze`, code-split
- If missing assets → Check public/ directory, update paths
**Flags**:
- `--mode production`: Production optimizations
- `--analyze`: Generate bundle size report

### Deployment

#### Command: `pnpm deploy:staging`
**When**: After PR approval, before production
**Expected Output**:
- Deployment succeeds
- Health check returns 200 OK
- Staging URL: https://staging.example.com
**Error Handling**:
- If health check fails → Rollback automatically
- If database migration fails → Don't proceed, investigate
- If environment vars missing → Check .env.staging, update secrets
**Never**: Run `pnpm deploy:production` manually — use CI/CD only
```

### Ejemplo: Comandos de Base de Datos

```markdown
## Commands

### Database

#### Command: `pnpm db:migrate`
**When**: After pulling schema changes, before development
**Expected Output**:
- Migrations applied successfully
- Database schema matches models
- Seed data loaded (development only)
**Error Handling**:
- If migration fails → Check database connection, review SQL
- If conflicts detected → Resolve migrations, don't force
**Never**: Run migrations in production manually — CI/CD only

#### Command: `pnpm db:reset`
**When**: Development only, never in staging/production
**Expected Output**:
- Database dropped and recreated
- All migrations applied
- Seed data loaded
**Error Handling**:
- If production check fails → Abort immediately, verify environment
**Safety**: Requires `NODE_ENV=development` check
```

### Integración con CLAUDE.md

Referencia las specs de comandos en tu CLAUDE.md principal:

```markdown
## Commands
- Build: `pnpm build` (see spec for error handling)
- Test: `pnpm test` (must pass before commit)
- Deploy: See CLAUDE-deployment.md for full procedures
```

**Fuente**: Addy Osmani, ["How to write a good spec for AI agents"](https://addyosmani.com/blog/good-spec/) (Ene 2026)

---

## Anti-Patrón: CLAUDE.md Monolítico

### El Problema

**Síntoma**: Tu CLAUDE.md ha crecido a 300+ líneas, mezclando specs de features, contratos de API, requisitos de pruebas, procedimientos de deployment y convenciones del equipo.

**Impacto**:
- **Ineficiencia de contexto**: Claude carga las 300 líneas completas para cada solicitud, incluso para tareas simples
- **Tiempo de respuesta lento**: Contexto grande = procesamiento más lento
- **Precisión reducida**: Los detalles importantes se pierden en el ruido
- **Overhead de mantenimiento**: Actualizar una sección requiere navegar contenido no relacionado
- **Fricción de equipo**: Múltiples desarrolladores editando el mismo archivo = conflictos de merge

### Ejemplo del Mundo Real

**Antes** (monolítico):
```markdown
# CLAUDE.md (387 lines)

## Tech Stack
[20 lines]

## Authentication
[45 lines of auth spec]

## API Endpoints
[67 lines of API contracts]

## Database Schema
[52 lines of schema rules]

## Testing
[38 lines of test requirements]

## Deployment
[41 lines of deployment procedures]

## Security Rules
[55 lines of security requirements]

## Team Conventions
[33 lines of coding standards]

## Git Workflow
[28 lines of branching rules]

## Troubleshooting
[8 lines of common issues]
```

**Problema**: Claude carga las 387 líneas completas incluso cuando el usuario pide: "Add a new API endpoint for user profile"

**Después** (modular):
```
CLAUDE.md (82 lines)          # Contexto principal: tech stack, comandos, reglas
CLAUDE-auth.md (45 lines)     # Solo spec de autenticación
CLAUDE-api.md (67 lines)      # Solo contratos de API
CLAUDE-database.md (52 lines) # Solo esquema de base de datos
CLAUDE-testing.md (38 lines)  # Solo requisitos de pruebas
CLAUDE-deploy.md (41 lines)   # Solo procedimientos de deployment
CLAUDE-security.md (55 lines) # Solo requisitos de seguridad
```

**Beneficio**: Claude carga CLAUDE.md (82 líneas) + CLAUDE-api.md (67 líneas) = 149 líneas (61% de reducción)

### Estrategia de División

**Paso 1: Identificar Dominios**

Busca límites naturales en tu spec:
- ¿Estas secciones sirven para propósitos diferentes?
- ¿Diferentes miembros del equipo serían dueños de diferentes secciones?
- ¿Algunas secciones se referencian con más frecuencia que otras?

**Paso 2: Extraer a Archivos Enfocados**

Mueve contenido específico de dominio a archivos dedicados:

```bash
# Keep in CLAUDE.md (always loaded)
- Tech stack (unchanging baseline)
- Daily commands (frequent reference)
- Universal rules (apply to all work)

# Extract to domain files (load on demand)
- Feature specs → CLAUDE-[feature].md
- API contracts → CLAUDE-api.md
- Testing → CLAUDE-testing.md
- Deployment → CLAUDE-deploy.md
```

**Paso 3: Crear Índice en el CLAUDE.md Principal**

```markdown
# Project: [NAME]

## Tech Stack
[Core technologies]

## Commands
[Daily commands]

## Rules
[Universal rules]

## Detailed Specifications
Reference these files for domain-specific requirements:
- @CLAUDE-auth.md — Authentication & authorization
- @CLAUDE-api.md — API endpoint contracts
- @CLAUDE-database.md — Schema and migrations
- @CLAUDE-testing.md — Test requirements
- @CLAUDE-deploy.md — Deployment procedures
- @CLAUDE-security.md — Security requirements
```

**Paso 4: Referenciar Cuando Sea Necesario**

Claude puede referenciar archivos específicos:
```
User: "Add a new API endpoint for user settings"
Claude: Reads CLAUDE.md + @CLAUDE-api.md (relevant context only)
```

### Reglas de Mantenimiento

1. **Mantener CLAUDE.md <100 líneas** (solo contexto principal)
2. **Archivos de dominio <150 líneas cada uno** (si es más grande, dividir más)
3. **Revisar trimestralmente**: Fusionar archivos poco usados, dividir secciones actualizadas frecuentemente
4. **Usar referencias @file**: Cargar explícitamente lo que necesitas

### Checklist de Migración

- [ ] Identificar dominios en el CLAUDE.md actual (¿>200 líneas?)
- [ ] Crear archivos específicos por dominio (CLAUDE-[dominio].md)
- [ ] Mover contenido a archivos enfocados
- [ ] Actualizar CLAUDE.md principal con índice/referencias
- [ ] Probar: Pedirle a Claude que realice una tarea específica del dominio
- [ ] Verificar: Revisar uso de contexto con `/status`
- [ ] Documentar: Actualizar al equipo sobre la nueva estructura

**Fuente**: Addy Osmani, ["How to write a good spec for AI agents"](https://addyosmani.com/blog/good-spec/) (Ene 2026)

---

## Ver También

- [../methodologies.md](../methodologies.md) — SDD y otras metodologías
- [Documentación de Spec Kit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
- [Documentación de OpenSpec](https://github.com/Fission-AI/OpenSpec)
- [tdd-with-claude.md](./tdd-with-claude.md) — Combinar con TDD
- [Spec-to-Code Factory](https://github.com/SylvainChabaud/spec-to-code-factory) — Implementación de referencia completa con enforcement con herramientas (6 gates via Node.js, invariantes "No Spec No Code" + "No Task No Commit", ~900K tokens/proyecto)
