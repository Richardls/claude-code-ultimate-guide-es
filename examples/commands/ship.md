---
name: ship
description: "Verificación integral pre-despliegue para asegurar que el release está listo"
---

# Comando Ship - Checklist Pre-Despliegue

Verificación integral pre-despliegue para asegurar que el release está listo.

## Propósito

Ejecutar antes de cada despliegue a producción para verificar:
- Gates de calidad de código
- Cobertura de tests
- Verificaciones de seguridad
- Actualizaciones de documentación
- Preparación del entorno

## Checklist Pre-Despliegue

### 🔴 Bloqueadores (Deben Pasar)

```bash
# 1. All tests passing
npm test 2>/dev/null || pnpm test 2>/dev/null || yarn test 2>/dev/null
echo "Exit code: $?"

# 2. No TypeScript/lint errors
npm run typecheck 2>/dev/null || npx tsc --noEmit
npm run lint 2>/dev/null || npx eslint .

# 3. Build succeeds
npm run build 2>/dev/null || pnpm build 2>/dev/null

# 4. No secrets in code
grep -rn "API_KEY=\|SECRET=\|PASSWORD=" --include="*.{ts,js,json}" . 2>/dev/null | grep -v node_modules | grep -v ".env.example"
```

### 🟠 Prioridad Alta (Deberían Pasar)

```bash
# 5. Security audit
npm audit --audit-level=high 2>/dev/null || echo "Run manually: npm audit"

# 6. No console.log in production code
grep -rn "console\.log\|console\.debug" --include="*.{ts,js,tsx,jsx}" src/ 2>/dev/null | grep -v "// allowed" | head -10

# 7. No TODO/FIXME in critical paths
grep -rn "TODO\|FIXME\|XXX\|HACK" --include="*.{ts,js}" src/ 2>/dev/null | head -10

# 8. Database migrations ready
[ -d "prisma/migrations" ] && echo "Prisma migrations: $(ls prisma/migrations | wc -l) total"
[ -d "migrations" ] && echo "Migrations: $(ls migrations | wc -l) total"
```

### 🟡 Recomendado (Bueno Tenerlo)

```bash
# 9. Documentation updated
git diff --name-only HEAD~5 | grep -E "README|CHANGELOG|docs/" | head -10

# 10. Version bumped
cat package.json | jq -r '.version' 2>/dev/null || echo "Check version manually"

# 11. Environment variables documented
[ -f ".env.example" ] && echo "✅ .env.example exists" || echo "⚠️ Missing .env.example"
```

## Formato de Salida

---

### 🚀 Reporte de Preparación para Envío

**Rama**: [rama actual]
**Commit**: [hash corto de HEAD]
**Destino**: [producción/staging]
**Timestamp**: [fecha/hora]

### Bloqueadores (Deben Corregirse Antes del Despliegue)

| Verificación | Estado | Detalles |
|-------------|--------|----------|
| Tests | ✅/❌ | X pasaron, Y fallaron |
| TypeScript | ✅/❌ | X errores |
| Lint | ✅/❌ | X advertencias, Y errores |
| Build | ✅/❌ | Exitoso/Falló |
| Secretos | ✅/❌ | X posibles fugas |

### Prioridad Alta

| Verificación | Estado | Acción |
|-------------|--------|--------|
| Auditoría de Seguridad | ⚠️/✅ | X vulnerabilidades |
| Console Logs | ⚠️/✅ | X encontrados en src/ |
| TODOs | ⚠️/✅ | X TODOs críticos |
| Migraciones | ⚠️/✅ | X pendientes |

### Recomendado

| Verificación | Estado | Nota |
|-------------|--------|------|
| Docs Actualizados | ⚠️/✅ | CHANGELOG actualizado |
| Versión Incrementada | ⚠️/✅ | Actual: X.Y.Z |
| Env Documentado | ⚠️/✅ | .env.example presente |

### 📊 Resumen

```
🔴 Bloqueadores:    X/5 pasaron
🟠 Alta:            X/4 pasaron
🟡 Recomendado:     X/3 pasaron
─────────────────────────────
General:            [LISTO PARA ENVIAR / NO LISTO]
```

### 🎯 Elementos de Acción

1. [Corrección más crítica necesaria]
2. [Segunda prioridad]
3. [Tercera prioridad]

---

## Verificaciones Específicas por Entorno

### Despliegue a Producción

```bash
# Verify production env vars
[ -f ".env.production" ] && echo "Production env exists"

# Check for debug flags
grep -rn "DEBUG=true\|NODE_ENV=development" .env* 2>/dev/null

# Verify API endpoints point to production
grep -rn "localhost\|127\.0\.0\.1" --include="*.{ts,js,json}" src/ 2>/dev/null | grep -v test | head -5
```

### Despliegue a Staging

```bash
# Staging-specific checks
[ -f ".env.staging" ] && echo "Staging env exists"

# Feature flags for staging
grep -rn "FEATURE_FLAG\|ENABLE_" .env* 2>/dev/null
```

## Integración con CI/CD

Agrega a tu pipeline:

```yaml
# GitHub Actions example
ship-check:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - name: Run ship checklist
      run: |
        npm ci
        npm test
        npm run typecheck
        npm run lint
        npm run build
        npm audit --audit-level=high
```

## Verificación Post-Despliegue

Después del despliegue, verificar:

```bash
# 1. Health check
curl -s https://your-app.com/health | jq .

# 2. Version check
curl -s https://your-app.com/version | jq .

# 3. Smoke tests
npm run test:smoke 2>/dev/null || echo "Run smoke tests manually"
```

## Preparación de Rollback

Antes de enviar, asegúrate de poder hacer rollback:

```bash
# Note current production tag
git describe --tags --abbrev=0

# Verify rollback procedure exists
[ -f "docs/runbooks/rollback.md" ] && echo "✅ Rollback docs exist"

# Check database migration reversibility
# Prisma: prisma migrate diff
# Rails: rails db:rollback (dry-run)
```

## Uso

**Checklist completo:**
```
/ship
```

**Despliegue a producción:**
```
/ship --production
```

**Verificación rápida (solo bloqueadores):**
```
/ship --quick
```

**Con destino específico:**
```
/ship --target=staging
```

## Consejos

1. **Ejecuta temprano, ejecuta seguido**: No esperes hasta el día del despliegue
2. **Automatiza en CI**: Haz que los bloqueadores fallen el pipeline
3. **Acuerdo del equipo**: Define qué es un bloqueador vs advertencia
4. **Documenta excepciones**: Si omites una verificación, anota por qué
5. **Monitorea después del despliegue**: El envío no está completo hasta que el monitoreo confirme éxito

## Comandos Relacionados

- `/release-notes` - Generar changelog y anuncios
- `/validate-changes` - Revisión de código basada en LLM
- `/security` - Auditoría profunda de seguridad

$ARGUMENTS
