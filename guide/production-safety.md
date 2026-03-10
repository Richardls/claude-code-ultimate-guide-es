---
title: "Reglas de Seguridad para Producción"
description: "Reglas de seguridad no negociables para equipos que despliegan Claude Code en entornos de producción"
tags: [security, guide, devops]
---

# Reglas de Seguridad para Producción

> **Audiencia**: Equipos que despliegan Claude Code en entornos de producción.
> **Para aprendices individuales**: Consulta [Primeros Pasos](./ultimate-guide.md#1-getting-started) en su lugar.

---

## Resumen (30 segundos)

**6 reglas no negociables para equipos de producción**:

1. **Estabilidad de Puertos**: Nunca cambiar puertos de backend/frontend
2. **Seguridad de Base de Datos**: Siempre respaldar antes de operaciones destructivas
3. **Completitud de Features**: Nunca enviar features a medio implementar
4. **Bloqueo de Infraestructura**: Cambios en Docker/env requieren permiso
5. **Seguridad de Dependencias**: Sin nuevas dependencias sin aprobación
6. **Seguimiento de Patrones**: Conformarse a las convenciones existentes del codebase

---

## Cuándo Usar Estas Reglas

| Tipo de Proyecto | ¿Usar Estas Reglas? | Por Qué |
|--------------|------------------|-----|
| Aprendizaje / Tutoriales | No | Demasiado restrictivas para exploración |
| Prototipos individuales | No | La sobrecarga no vale la pena |
| Equipos pequeños (2-3), entorno staging | Parcial | Solo reglas 1, 3, 6 |
| Apps en producción, equipos multi-dev | Sí | Las 6 reglas |
| Industrias reguladas (HIPAA, SOC2) | Sí + agregar reglas de cumplimiento | Seguridad crítica |

---

## Regla 1: Estabilidad de Puertos

### El Problema

Cambiar puertos rompe:
- Entornos de desarrollo local
- Configuraciones de Docker Compose
- Configuraciones de servicios desplegados
- Configuraciones de miembros del equipo

**Incidente real**: El puerto del backend cambió de 3000 a 8080 durante un refactor. Todos los desarrolladores perdieron un día reconfigurando sus entornos locales. El despliegue de staging falló silenciosamente porque el proxy nginx todavía apuntaba al 3000.

### La Regla

**Nunca modificar puertos de backend/frontend sin permiso explícito del equipo.**

### Implementación

**Opción A: Permission deny en `settings.json`**

```json
{
  "permissions": {
    "deny": [
      "Edit(docker-compose.yml:*ports*)",
      "Edit(package.json:*PORT*)",
      "Edit(.env.example:*PORT*)",
      "Edit(vite.config.ts:*port*)"
    ]
  }
}
```

**Opción B: Hook pre-commit**

```bash
# .claude/hooks/PreToolUse.sh
if [[ "$TOOL" == "Edit" ]]; then
    FILE=$(echo "$INPUT" | jq -r '.tool.input.file_path')
    CONTENT=$(echo "$INPUT" | jq -r '.tool.input.new_string')

    if [[ "$FILE" =~ (docker-compose|vite.config|package.json) ]] && \
       [[ "$CONTENT" =~ (port|PORT):[[:space:]]*[0-9] ]]; then
        echo "⚠️ BLOCKED: Port modification detected in $FILE"
        echo "Ports must remain stable across team. Request permission first."
        exit 2
    fi
fi
```

**Opción C: Restricción en CLAUDE.md**

```markdown
## Port Configuration

**CRITICAL**: Ports are locked for team coordination.

Current ports:
- Frontend (Vite): 5173
- Backend (Express): 3000
- Database: 5432

To change ports:
1. Create RFC document in `/docs/rfcs/`
2. Get team approval (3+ reviewers)
3. Update all environments simultaneously
4. Notify team 48h in advance
```

### Casos Límite

| Escenario | Comportamiento |
|----------|----------|
| Agregar NUEVO servicio | OK (no rompe lo existente) |
| Cambiar puerto de entorno de test | OK (aislado de dev/prod) |
| Conflicto de puertos en la máquina | Pedir al usuario que resuelva localmente (.env.local) |

---

## Regla 2: Seguridad de Base de Datos

### El Problema

Eliminaciones accidentales en producción = pérdida de datos.

**Incidentes reales**:
- `DELETE FROM users WHERE id = 123` → Olvidaron el `WHERE` → Todos los usuarios eliminados
- `DROP TABLE sessions` durante limpieza → Tabla de producción eliminada
- Rollback de migración → Pérdida de datos porque no había respaldo

### La Regla

**Siempre respaldar antes de operaciones destructivas.**

Operaciones destructivas:
- `DELETE FROM` (sin `LIMIT 1`)
- `DROP TABLE`
- `TRUNCATE`
- `ALTER TABLE ... DROP COLUMN`
- Migraciones de base de datos que no pueden revertirse

### Implementación

**Opción A: Hook pre-tool con enforcement de respaldo**

```bash
# .claude/hooks/PreToolUse.sh
#!/bin/bash
INPUT=$(cat)
TOOL=$(echo "$INPUT" | jq -r '.tool.name')

if [[ "$TOOL" == "Bash" ]]; then
    COMMAND=$(echo "$INPUT" | jq -r '.tool.input.command')

    # Detectar operaciones destructivas de base de datos
    if [[ "$COMMAND" =~ (DROP TABLE|DELETE FROM|TRUNCATE|ALTER.*DROP) ]]; then
        echo "🚨 BLOCKED: Destructive database operation detected"
        echo ""
        echo "Required steps:"
        echo "1. Create backup: pg_dump -U user dbname > backup_\$(date +%Y%m%d_%H%M%S).sql"
        echo "2. Verify backup size is reasonable"
        echo "3. Re-run after backup confirmation"
        exit 2
    fi
fi

exit 0
```

**Opción B: Wrapper de seguridad para migraciones**

```bash
# scripts/safe-migrate.sh
#!/bin/bash
set -e

echo "🔍 Pre-migration checks..."

# 1. Verificar entorno
if [[ "$NODE_ENV" == "production" ]]; then
    echo "❌ BLOCKED: Use migration service for production"
    exit 1
fi

# 2. Crear respaldo
BACKUP_FILE="backups/pre-migration-$(date +%Y%m%d_%H%M%S).sql"
mkdir -p backups
pg_dump $DATABASE_URL > "$BACKUP_FILE"
echo "✅ Backup created: $BACKUP_FILE"

# 3. Ejecutar migración
echo "🚀 Running migration..."
npm run prisma:migrate:dev

# 4. Verificar
echo "🔍 Verifying database state..."
npm run prisma:validate

echo "✅ Migration complete. Backup: $BACKUP_FILE"
```

**Opción C: Protocolo en CLAUDE.md**

```markdown
## Database Operations

### Destructive Operations Protocol

**NEVER run these without backup**:
- DELETE, DROP, TRUNCATE, ALTER...DROP

**Required steps**:
1. Announce in #dev-ops Slack channel
2. Create backup: `./scripts/backup-db.sh`
3. Verify backup: `ls -lh backups/` (should be >0 bytes)
4. Execute in staging FIRST
5. Wait 24h for issues
6. Execute in production with on-call engineer present

**Emergency rollback**:
```bash
psql $DATABASE_URL < backups/[latest].sql
```
```

### Seguridad de Base de Datos con MCP

Si usas MCP database servers (Postgres, MySQL, etc.):

```json
{
  "mcpServers": {
    "database": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_URL": "postgres://readonly:***@dev-db.example.com:5432/appdb"
      },
      "comment": "READ-ONLY user for safety"
    }
  }
}
```

**Crítico**: Usa usuarios de base de datos de solo lectura para MCP. Consulta la [Guía de Privacidad de Datos](./data-privacy.md#risk-2-mcp-database-access).

---

## Regla 3: Completitud de Features

### El Problema

Claude Code a veces "hace las cosas a medias" cuando el contexto se agota:
- Elimina funcionalidad existente en lugar de corregir bugs
- Agrega comentarios `TODO` para features centrales
- Deja estados de error sin manejar
- Crea implementaciones mock

**Incidentes reales**:
- Validación de pago "arreglada" eliminando la validación por completo
- Manejo de errores "agregado" con `throw new Error("Not implemented")`
- Feature "completado" con `// TODO: Add actual logic here`

### La Regla

**Nunca enviar features a medio implementar. Si empiezas, terminas hasta un estado funcional.**

### Implementación

**Opción A: Restricción en CLAUDE.md**

```markdown
## Feature Implementation Standards

### NON-NEGOTIABLE

1. **No TODOs for core functionality**
   - TODOs allowed ONLY for future enhancements
   - Core features must be complete and working

2. **No mock implementations**
   - No `throw new Error("Not implemented")`
   - No fake data generators in production code paths

3. **Complete error handling**
   - Every async call has try/catch
   - Every user input is validated
   - Every API call has timeout and retry logic

4. **Downgrade = Delete the feature entirely**
   - If you can't fix properly, remove the feature
   - Document why in commit message
   - Create issue for proper implementation

### Validation

Before accepting changes, verify:
- [ ] No `TODO` in modified files (except future enhancements)
- [ ] No `throw new Error("Not implemented")`
- [ ] No commented-out code without explanation
- [ ] All new functions have error handling
```

**Opción B: Git hook pre-commit**

```bash
# .git/hooks/pre-commit
#!/bin/bash

# Verificar archivos staged por patrones de "hacer a medias"
STAGED=$(git diff --cached --name-only --diff-filter=ACM)

for FILE in $STAGED; do
    if [[ "$FILE" =~ \.(ts|tsx|js|jsx|py)$ ]]; then
        # Verificar TODOs en lógica central (no en tests)
        if ! [[ "$FILE" =~ test|spec ]]; then
            if git diff --cached "$FILE" | grep -E "^\+.*TODO.*implement|^\+.*Not implemented"; then
                echo "❌ COMMIT BLOCKED: TODO/Not implemented in $FILE"
                echo "   Complete the feature or remove it entirely."
                exit 1
            fi
        fi

        # Verificar placeholders mock
        if git diff --cached "$FILE" | grep -E "^\+.*(MOCK_DATA|fakeData|placeholder)"; then
            echo "⚠️ WARNING: Mock data detected in $FILE"
            echo "   Ensure this is intentional for staging/dev only."
        fi
    fi
done

exit 0
```

**Opción C: Comando evaluador de output**

```bash
# Antes de hacer commit
/validate-changes

# Esto ejecuta el agente output-evaluator (ver examples/agents/output-evaluator.md)
# que puntúa los cambios en:
# - Corrección (10/10)
# - Completitud (10/10)  ← Detecta implementaciones a medias
# - Seguridad (10/10)
```

---

## Regla 4: Bloqueo de Infraestructura

### El Problema

Claude podría modificar configuraciones de infraestructura sin entender las implicaciones en producción:
- Cambia volúmenes de Docker Compose → pérdida de datos
- Modifica `.env.example` → rompe la incorporación de nuevos miembros
- Actualiza Terraform → cambios de recursos no intencionados
- Ajusta manifiestos de Kubernetes → downtime

### La Regla

**Las modificaciones de infraestructura requieren permiso explícito del equipo.**

Archivos a proteger:
- `docker-compose.yml`, `Dockerfile`
- `.env.example` (templates, NO .env.local personal)
- `kubernetes/`, `k8s/`, `terraform/`, `helm/`
- Configuraciones de CI/CD (`.github/workflows/`, `.gitlab-ci.yml`)
- Esquemas de base de datos (requieren revisión de migración)

### Implementación

**Opción A: Permission deny**

```json
{
  "permissions": {
    "deny": [
      "Edit(docker-compose.yml)",
      "Edit(Dockerfile)",
      "Edit(.env.example)",
      "Edit(terraform/**)",
      "Edit(kubernetes/**)",
      "Edit(.github/workflows/**)",
      "Edit(prisma/schema.prisma)"
    ]
  }
}
```

**Opción B: Regla en CLAUDE.md**

```markdown
## Infrastructure Changes

You are **FORBIDDEN** from modifying these without explicit permission:

- `docker-compose.yml`, `Dockerfile`
- `.env.example` (template for new developers)
- `terraform/`, `kubernetes/` (infrastructure as code)
- `.github/workflows/` (CI/CD pipelines)
- `prisma/schema.prisma` (database schema)

**If infrastructure change is needed**:
1. Ask user: "This requires infrastructure change. Should I create an RFC?"
2. Create RFC document in `docs/rfcs/YYYYMMDD-<title>.md`
3. Do NOT modify files until RFC approved
```

**Nota**: Los archivos personales `.env.local` sí se pueden modificar (están en gitignore).

---

## Regla 5: Seguridad de Dependencias

### El Problema

Agregar dependencias sin aprobación del equipo:
- Aumenta el tamaño del bundle (rendimiento)
- Introduce vulnerabilidades de seguridad
- Crea problemas de cumplimiento de licencias
- Agrega carga de mantenimiento

**Incidentes reales**:
- Agregó `moment.js` (200KB) cuando `date-fns` (pequeño) ya estaba en el proyecto
- Instaló `lodash` cuando el proyecto usa `ramda`
- Agregó biblioteca GPL → violación de licencia para codebase propietario

### La Regla

**Sin nuevas dependencias sin aprobación explícita.**

### Implementación

**Opción A: Permission deny en gestores de paquetes**

```json
{
  "permissions": {
    "deny": [
      "Bash(npm install *)",
      "Bash(npm i *)",
      "Bash(pnpm add *)",
      "Bash(yarn add *)",
      "Bash(pip install *)",
      "Bash(poetry add *)"
    ],
    "allow": [
      "Bash(npm install)",
      "Bash(pnpm install)",
      "Bash(pip install -r requirements.txt)"
    ]
  }
}
```

**Opción B: Protocolo en CLAUDE.md**

```markdown
## Dependency Management

### Immutable Stack Rule

**You are FORBIDDEN from adding new dependencies** (`npm install <package>`).

**If new dependency is needed**:
1. Check if existing dependency solves it:
   - Date manipulation? Use existing `date-fns`
   - HTTP requests? Use existing `axios`
   - State management? Use existing `zustand`
2. If genuinely needed, ASK:
   - "I need [package] for [reason]. Existing alternatives: [X, Y]. Should I add it?"
3. Wait for explicit approval
4. User will run: `npm install <package>` manually

**Allowed without asking**:
- `npm install` (installs existing package.json deps)
- Dev dependencies for testing (`-D` flag after approval)
```

**Opción C: Hook pre-tool**

```bash
# .claude/hooks/PreToolUse.sh
if [[ "$TOOL" == "Bash" ]]; then
    COMMAND=$(echo "$INPUT" | jq -r '.tool.input.command')

    # Bloquear instalación de dependencias
    if [[ "$COMMAND" =~ (npm|pnpm|yarn)[[:space:]]+(install|add|i)[[:space:]]+[a-zA-Z] ]]; then
        echo "🚨 BLOCKED: New dependency installation"
        echo ""
        echo "Dependencies must be approved by team lead."
        echo "Create PR with RFC explaining:"
        echo "1. Why this dependency is needed"
        echo "2. Alternatives considered"
        echo "3. Bundle size impact"
        echo "4. License compatibility"
        exit 2
    fi

    # Permitir: npm install (sin args), npm install -g, pnpm install
    if [[ "$COMMAND" =~ ^(npm|pnpm|yarn)[[:space:]]+install$ ]]; then
        exit 0
    fi
fi
```

---

## Regla 6: Seguimiento de Patrones

### El Problema

Claude introduce nuevos patrones inconsistentes con el codebase:
- Usa componentes `class` cuando el proyecto es React funcional
- Importa `lodash` cuando el proyecto usa `ramda`
- Escribe endpoints REST cuando el proyecto es GraphQL
- Usa `fetch` cuando el proyecto estandarizó en `axios`

### La Regla

**Conformarse a las convenciones existentes del codebase. Verificar antes de implementar.**

### Implementación

**Opción A: Convenciones en CLAUDE.md**

```markdown
## Code Conventions

### Tech Stack (DO NOT DEVIATE)

**Frontend**:
- React 18 with **function components + hooks** (NO class components)
- State: Zustand (NOT Redux, Context)
- HTTP: axios (NOT fetch)
- Styling: Tailwind CSS (NOT styled-components, emotion)
- Forms: React Hook Form + Zod

**Backend**:
- Node.js + Express
- Database: Prisma ORM (NOT raw SQL, TypeORM)
- Auth: JWT via jose library
- Validation: Zod schemas

**Testing**:
- Unit: Vitest (NOT Jest)
- E2E: Playwright (NOT Cypress)

### Import Patterns

**Always use**:
```typescript
import { useState } from 'react'           // ✅ Named imports
import axios from 'axios'                  // ✅ Default import
```

**Never use**:
```typescript
import React from 'react'                  // ❌ Deprecated pattern
import * as axios from 'axios'             // ❌ Namespace import
```

### File Structure

```
src/
  features/          ← Group by feature (NOT by type)
    auth/
      components/
      hooks/
      api/
  shared/            ← Shared utilities
    components/
    hooks/
```

### Design System

UI changes MUST use existing design system:
- Check `src/shared/components/` for existing components
- Use Tailwind utility classes from `tailwind.config.js`
- Colors from `colors.ts` palette ONLY
- Typography from `typography.config.js`

**Before creating new component**:
1. Search: `rg "Button" src/shared/components/`
2. If exists, use it
3. If doesn't exist, ask: "Should I create new Button component or use existing primitive?"
```

**Opción B: Análisis pre-implementación**

```markdown
## Before Implementing

**ALWAYS** run these checks:

1. **Pattern check**:
```bash
# How does codebase handle X?
rg "import.*useState" src/  # Check React patterns
rg "axios\." src/           # Check HTTP patterns
rg "prisma\." src/          # Check DB patterns
```

2. **Existing components**:
```bash
# Does component already exist?
find src/shared/components -name "*Button*"
find src/shared/components -name "*Modal*"
```

3. **Ask user if unclear**:
   - "I see project uses [X]. Should I follow this pattern or use [Y]?"
```

**Opción C: Validación automatizada**

```bash
# .claude/hooks/PostToolUse.sh
#!/bin/bash
if [[ "$TOOL" == "Write" ]] || [[ "$TOOL" == "Edit" ]]; then
    FILE=$(echo "$INPUT" | jq -r '.tool.input.file_path')

    # Verificar violaciones de patrones
    if [[ "$FILE" =~ \.(tsx?)$ ]]; then
        CONTENT=$(cat "$FILE")

        # Violación: componentes class en React
        if echo "$CONTENT" | grep -q "class.*extends.*Component"; then
            echo "⚠️ WARNING: Class component detected in $FILE"
            echo "   Project uses function components. Consider refactoring."
        fi

        # Violación: biblioteca HTTP incorrecta
        if echo "$CONTENT" | grep -q "import.*fetch\|window.fetch"; then
            echo "⚠️ WARNING: fetch() detected in $FILE"
            echo "   Project uses axios. Use: import axios from 'axios'"
        fi
    fi
fi
```

---

## Regla 7: La Paradoja de la Verificación

### El Problema

Cuando la IA tiene éxito el 99% del tiempo, la verificación humana tradicional se vuelve frágil:

**La paradoja**: A medida que la confiabilidad de la IA aumenta, la calidad de la revisión humana disminuye.

- **Fatiga de vigilancia**: Los errores raros (1%) pasan desapercibidos cuando los humanos inconscientemente confían en patrones que generalmente funcionan
- **Comportamiento de confianza en patrones**: La revisión manual se degrada a medida que los revisores dejan de esperar errores
- **Falsa confianza**: "Funcionó las últimas 50 veces" crea puntos ciegos para el fallo número 51
- **Carga cognitiva**: Los humanos no están optimizados para detectar errores de 1 en 100 de forma consistente

**Incidentes reales**:
- Validación de pago evadida después de 200 transacciones exitosas → fraude en la transacción #201
- Verificación de seguridad omitida porque "la IA siempre maneja bien la autenticación" → credenciales filtradas
- Suite de tests pasando al 99% → bug en producción del 1% de casos que no fueron probados

**Fuente**: [Equipo de Ingeniería de Alan (Charles Gorintin, Maxime Le Bras), Feb 2026](https://www.linkedin.com/pulse/le-principe-de-la-tour-eiffel-et-ralph-wiggum-maxime-le-bras-psmxe/)

### La Regla

**Construir sistemas de seguridad automatizados en lugar de depender de la vigilancia humana.**

Cuando la confiabilidad de la IA cruza ~95%, cambia de revisión manual a controles automatizados.

### Anti-Patrones vs Mejores Enfoques

| Anti-Patrón | Mejor Enfoque |
|--------------|-----------------|
| Revisión manual para cada output de IA | Suites de tests automatizadas + revisión selectiva |
| Confiar porque "funcionó la última vez" | Contratos de verificación (tests, tipos, linters) |
| Humano como único detector de errores | Controles que fallan rápido (puertas CI/CD) |
| Estrategia de "revisión aleatoria" para operaciones de IA de alta frecuencia | Validación automatizada integral |
| Fatiga del revisor = estándares más bajos con el tiempo | Barras de calidad automatizadas consistentes |

### Implementación

**Opción A: Stack de Controles Automatizados**

```yaml
# .github/workflows/ai-safety.yml
name: AI Output Validation

on: [pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Type safety
        run: npm run typecheck      # Detectar errores de tipo que la IA no vio

      - name: Lint rules
        run: npm run lint            # Aplicar estándares de código

      - name: Unit tests
        run: npm run test            # Verificar contratos de comportamiento

      - name: E2E tests
        run: npm run test:e2e        # Detectar fallos de integración

      - name: Security audit
        run: npm audit               # Detectar dependencias vulnerables

      - name: Bundle analysis
        run: npm run analyze         # Detectar bloat/regresiones

      # Revisión humana SOLO después de que toda la automatización pase
```

**Opción B: Contratos de Verificación en CLAUDE.md**

```markdown
## Verification Protocol

### NEVER rely on human review alone

**Automated verification required**:
1. **Type safety**: `npm run typecheck` must pass (zero errors)
2. **Tests**: `npm run test` coverage ≥ 80% for new code
3. **Lint**: `npm run lint` must pass (zero warnings)
4. **Security**: `npm audit` must show zero high/critical vulnerabilities
5. **Performance**: Lighthouse score ≥ 90 for affected pages

**Human review is for**:
- Architecture decisions
- UX/design choices
- Business logic validation
- Edge cases automation can't catch

**Human review is NOT for**:
- Syntax errors (use linters)
- Type errors (use TypeScript)
- Performance regressions (use benchmarks)
- Security issues (use automated scanners)
```

**Opción C: Checklist pre-merge (automatizado)**

```bash
# .claude/hooks/PreCommit.sh
#!/bin/bash

echo "🔍 Running automated verification (Verification Paradox defense)..."

# 1. Seguridad de tipos
npm run typecheck || { echo "❌ Type errors detected"; exit 1; }

# 2. Lint
npm run lint || { echo "❌ Lint errors detected"; exit 1; }

# 3. Tests
npm run test || { echo "❌ Tests failing"; exit 1; }

# 4. Seguridad
npm audit --audit-level=high || { echo "❌ Security vulnerabilities detected"; exit 1; }

echo "✅ All automated checks passed"
echo "💡 Human review can now focus on architecture/UX/business logic"
```

### Casos Límite

| Escenario | Comportamiento |
|----------|----------|
| La IA escribe código perfecto el 99.9% | IGUAL ejecutar automatización (la paradoja aplica incluso al 99.9%) |
| Presión de tiempo, "solo despliega" | La automatización es no negociable (rápido no significa omitir seguridad) |
| Cambios triviales (corrección de typo) | Ejecutar automatización (los typos pueden romper producción) |
| Hotfix de emergencia | Automatización REQUERIDA (el estrés = mayor tasa de errores) |

### Por Qué Esto Importa

**Modelo antiguo (pre-IA)**:
- Calidad de código = experiencia humana + revisión cuidadosa
- Errores detectados por desarrolladores experimentados
- La calidad de revisión se mantiene consistente

**Modelo nuevo (asistido por IA)**:
- La IA produce código de alta calidad el 95%+ del tiempo
- Los humanos se vuelven complacientes ("la IA generalmente lo hace bien")
- La tasa de error del 5% pasa a través de la revisión fatigada

**Solución**: Automatizar la verificación aburrida (sintaxis, tipos, tests), reservar la atención humana para revisión creativa/estratégica.

### Integración con Otras Reglas

- **Regla 3 (Completitud de Features)**: Los tests automatizados verifican que las features estén realmente completas
- **Regla 2 (Seguridad de Base de Datos)**: Los tests de migración detectan operaciones destructivas
- **Regla 6 (Seguimiento de Patrones)**: Los linters aplican las convenciones del proyecto automáticamente

---

## Integración con Flujos de Trabajo Existentes

### Con Plan Mode

```bash
# Antes de cambios multi-archivo
/plan

# Claude entra en modo solo lectura, explora el codebase
# Identifica patrones, convenciones, implementaciones existentes
# Propone plan siguiendo las convenciones del proyecto
# Tú revisas antes de la ejecución
```

### Con Git Hooks

Estas reglas se integran con flujos de trabajo git existentes:

```bash
# .git/hooks/pre-commit
#!/bin/bash

# Ejecutar verificaciones de seguridad
./.claude/hooks/production-safety-check.sh

# Si se bloquea, el commit falla
exit $?
```

### Con CI/CD

Agrega paso de validación:

```yaml
# .github/workflows/pr-validation.yml
name: PR Validation
on: [pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Check for half-assing
        run: |
          if git diff origin/main...HEAD | grep -E "TODO.*implement|Not implemented"; then
            echo "❌ PR contains incomplete features"
            exit 1
          fi

      - name: Check for unauthorized deps
        run: |
          git diff origin/main...HEAD -- package.json | grep -E '^\+.*"[^"]+": "[^"]+"' || exit 0
          echo "⚠️ New dependencies detected. Review required."
```

---

## Solución de Problemas

### "Estas reglas son demasiado restrictivas"

**Solución**: Adapta según el tamaño de tu equipo y etapa.

| Tamaño del Equipo | Reglas Recomendadas |
|-----------|-------------------|
| 1-2 devs | Solo reglas 1, 3, 6 |
| 3-10 devs | Reglas 1, 3, 5, 6 |
| 10+ devs o producción | Las 6 reglas |

### "Claude sigue siendo bloqueado"

**Solución**: ¡Las reglas están funcionando! Opciones:

1. **Otorgar permiso temporal**:
   ```bash
   # En CLAUDE.md
   ## Temporary Override (expires 2026-01-25)
   For this feature only: infrastructure changes allowed.
   Reason: Setting up new microservice.
   ```

2. **Crear excepción**:
   ```json
   {
     "permissions": {
       "allow": ["Edit(docker-compose.dev.yml)"],
       "deny": ["Edit(docker-compose.prod.yml)"]
     }
   }
   ```

3. **Revisar si la regla es apropiada**:
   - ¿Dev solo bloqueándose a sí mismo? → Eliminar regla
   - ¿El equipo necesita flexibilidad? → Usar "ask" en lugar de "deny"

### "¿Cómo aplico las reglas en todo el equipo?"

**Solución**: Haz commit al repo, no a la configuración personal.

```bash
# Reglas compartidas del equipo
/project/.claude/settings.json        # Con commit
/project/CLAUDE.md                    # Con commit

# Overrides personales
/project/.claude/settings.local.json  # En gitignore
/project/.claude/CLAUDE.md            # En gitignore
```

La configuración del equipo tiene precedencia, pero los individuos pueden optar por reglas más estrictas.

---

## Ver También

- [Ultimate Guide §9.12 Mejores Prácticas de Git](./ultimate-guide.md#912-git-best-practices--workflows) — Flujo de trabajo de commits, patrón Plan → Act
- [Guía de Security Hardening](./security-hardening.md) — Seguridad MCP, protección de secrets, stack de hooks
- [Guía de Privacidad de Datos](./data-privacy.md) — Riesgos de base de datos MCP, políticas de retención
- [Enfoques de Adopción](./adoption-approaches.md) — Configuración del equipo, convenciones compartidas
- [Plan Mode](./ultimate-guide.md#25-plan-mode) — Exploración segura antes de la ejecución
- [Sistema de Permisos](./ultimate-guide.md#33-settings--permissions) — Reglas allow/deny, hooks

---

## Referencia Rápida

### Severidad de Reglas

| Regla | Severidad | Romper esto causa |
|------|----------|----------------------|
| 1. Estabilidad de Puertos | Crítica | Downtime del equipo, fallos de despliegue |
| 2. Seguridad de Base de Datos | Crítica | Pérdida de datos, impacto al cliente |
| 3. Completitud de Features | Alta | Bugs en producción, deuda técnica |
| 4. Bloqueo de Infraestructura | Alta | Downtime, problemas de seguridad |
| 5. Seguridad de Dependencias | Media | Bloat del bundle, problemas de licencia |
| 6. Seguimiento de Patrones | Baja | Inconsistencia de código, carga de mantenimiento |

### Métodos de Aplicación

| Método | Rigurosidad | Tiempo de Setup | Mejor Para |
|--------|------------|------------|----------|
| **Permission deny** | 100% (bloquea) | 2 min | Reglas críticas (1, 2, 4) |
| **Hooks pre-tool** | 100% (bloquea) | 10 min | Lógica personalizada, específica del equipo |
| **Reglas en CLAUDE.md** | ~70% (Claude las respeta) | 5 min | Convenciones, lineamientos |
| **Advertencias post-tool** | ~30% (solo advierte) | 5 min | Mejores prácticas, sugerencias |
| **Git hooks** | 100% (bloquea commits) | 15 min | Red de seguridad final antes del push |

### Patrones Comunes

**Permitir cambios en staging, bloquear producción**:
```json
{
  "permissions": {
    "allow": ["Edit(docker-compose.dev.yml)"],
    "deny": ["Edit(docker-compose.prod.yml)"]
  }
}
```

**Requerir confirmación para operaciones sensibles**:
```json
{
  "permissions": {
    "ask": ["Bash(rm -rf *)", "Bash(DROP TABLE *)"]
  }
}
```

**Override temporal con expiración**:
```markdown
## Temporary Override (expires 2026-02-01)
Infrastructure changes allowed for migration project.
After expiry: revert to standard rules.
```

---

**Versión**: 1.0.0
**Última Actualización**: 2026-01-21
**Changelog**: Versión inicial basada en patrones de producción validados por la comunidad
