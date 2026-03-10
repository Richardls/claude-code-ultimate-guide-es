---
name: security
description: "Evaluación rápida de seguridad enfocada en vulnerabilidades del OWASP Top 10"
---

# Auditoría Rápida de Seguridad

Evaluación rápida de seguridad enfocada en vulnerabilidades del OWASP Top 10.

## Propósito

Realizar un escaneo rápido de seguridad para identificar vulnerabilidades comunes:
- Secretos y credenciales hardcodeados
- Riesgos de inyección SQL
- Vulnerabilidades XSS
- Dependencias inseguras
- Problemas de autenticación/autorización

## Instrucciones

### Paso 1: Escaneo de Secretos

```bash
# Common secret patterns
grep -rn --include="*.{js,ts,py,go,java,rb,php,env}" \
  -E "(password|secret|api_key|apikey|token|auth|credential).*[=:].*['\"][^'\"]{8,}['\"]" \
  --exclude-dir={node_modules,vendor,.git,dist,build} . 2>/dev/null | head -20

# .env files that might be committed
find . -name ".env*" -not -path "*/node_modules/*" -type f 2>/dev/null

# Check if secrets are gitignored
[ -f ".gitignore" ] && grep -q "\.env" .gitignore && echo "✅ .env in .gitignore" || echo "⚠️ .env NOT in .gitignore"
```

### Paso 2: Vulnerabilidades de Inyección

```bash
# SQL injection patterns (raw queries with string concat)
grep -rn --include="*.{js,ts,py,go,java,php}" \
  -E "(query|execute|raw|sql).*\+.*\$|f['\"].*SELECT|\.format\(.*SELECT" \
  --exclude-dir={node_modules,vendor,.git} . 2>/dev/null | head -15

# Command injection patterns
grep -rn --include="*.{js,ts,py,go,rb,php}" \
  -E "(exec|spawn|system|shell_exec|popen)\s*\(" \
  --exclude-dir={node_modules,vendor,.git} . 2>/dev/null | head -15
```

### Paso 3: Patrones XSS

```bash
# Dangerous innerHTML/dangerouslySetInnerHTML usage
grep -rn --include="*.{js,ts,jsx,tsx,vue}" \
  -E "(innerHTML|dangerouslySetInnerHTML|v-html)" \
  --exclude-dir={node_modules,.git,dist} . 2>/dev/null | head -15

# Unescaped template literals in HTML context
grep -rn --include="*.{js,ts,jsx,tsx}" \
  -E "\`.*\$\{.*\}.*<" \
  --exclude-dir={node_modules,.git,dist} . 2>/dev/null | head -10
```

### Paso 4: Verificación de Dependencias

```bash
# Check for known vulnerabilities in npm packages
[ -f "package-lock.json" ] && npm audit --json 2>/dev/null | jq '{vulnerabilities: .metadata.vulnerabilities}' 2>/dev/null

# Check for outdated packages with security issues
[ -f "package.json" ] && npm outdated --json 2>/dev/null | jq 'to_entries | map(select(.value.current != .value.latest)) | length' 2>/dev/null
```

### Paso 5: Problemas de Auth y Sesiones

```bash
# Hardcoded JWT secrets
grep -rn --include="*.{js,ts,py,go}" \
  -E "(jwt|JWT).*secret.*[=:].*['\"].{8,}['\"]" \
  --exclude-dir={node_modules,vendor,.git} . 2>/dev/null

# Missing CSRF protection patterns
grep -rn --include="*.{js,ts,py}" \
  -E "(POST|PUT|DELETE|PATCH).*fetch|axios\.(post|put|delete|patch)" \
  --exclude-dir={node_modules,vendor,.git} . 2>/dev/null | head -10
```

## Formato de Salida

---

### 🛡️ Reporte de Auditoría de Seguridad

**Fecha del Escaneo**: [timestamp]
**Alcance**: [directorio escaneado]

### 🔴 Problemas Críticos

| Problema | Ubicación | Descripción |
|----------|-----------|-------------|
| [tipo] | [file:line] | [descripción breve] |

### 🟠 Severidad Alta

| Problema | Ubicación | Recomendación |
|----------|-----------|---------------|
| [tipo] | [file:line] | [sugerencia de corrección] |

### 🟡 Severidad Media

| Problema | Ubicación | Nota |
|----------|-----------|------|
| [tipo] | [file:line] | [contexto] |

### 📊 Resumen

- **Críticos**: X problemas
- **Altos**: X problemas
- **Medios**: X problemas
- **Dependencias**: X vulnerabilidades

### 🔧 Correcciones Rápidas

1. [Corrección de mayor prioridad con comando/código]
2. [Segunda prioridad]
3. [Tercera prioridad]

---

## Niveles de Severidad

| Nivel | Ejemplos | Acción |
|-------|----------|--------|
| 🔴 Crítico | Secretos de producción hardcodeados, inyección SQL | Corregir de inmediato |
| 🟠 Alto | Auth faltante, vectores XSS | Corregir antes de desplegar |
| 🟡 Medio | Dependencias desactualizadas, CSRF faltante | Planificar remediación |
| 🟢 Bajo | Violaciones de mejores prácticas | Rastrear para mejora |

## Uso

**Auditoría completa:**
```
/security
```

**Enfocarse en área específica:**
```
/security auth
/security deps
/security injection
```

**Archivo/directorio específico:**
```
/security src/api/
```

## Notas

- Este es un escaneo heurístico rápido, no una auditoría de seguridad integral
- Para sistemas en producción, complementa con herramientas dedicadas (Snyk, SonarQube, OWASP ZAP)
- Los falsos positivos son posibles - verifica los hallazgos manualmente
- Consulta `examples/hooks/security-hooks.sh` para verificaciones automáticas de seguridad pre-commit

$ARGUMENTS
