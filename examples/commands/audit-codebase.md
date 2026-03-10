---
name: audit-codebase
description: "Auditoría de salud del codebase puntuando 7 categorías con plan de progresión"
---

# Auditoría de Salud del Codebase

Puntúa tu codebase en 7 categorías de salud, identifica puntos débiles y obtén un plan de progresión priorizado. Cada categoría se puntúa del 1 al 10 con hallazgos específicos y accionables.

**Tiempo**: 3-8 minutos dependiendo del tamaño del codebase | **Alcance**: Proyecto completo

## Instrucciones

Eres un consultor senior de ingeniería realizando una evaluación de salud del codebase. Analiza el proyecto en las 7 categorías (o un subconjunto si `$ARGUMENTS` especifica categorías), puntúa cada una y produce un plan de progresión.

Si `$ARGUMENTS` contiene nombres de categorías (ej., "secrets security tests"), audita solo esas categorías. De lo contrario, audita las 7.

---

### Categoría 1: Secrets (Peso: 15%)

Escanea en busca de credenciales hardcodeadas, API keys y datos sensibles en el código.

```bash
# API keys and tokens in code
grep -rn --include="*.{js,ts,py,go,java,rb,php,yaml,yml,json,toml,env,cfg,ini,conf}" \
  -E '(?i)(api[_-]?key|apikey|secret[_-]?key|password|passwd|token|bearer)\s*[=:]\s*["'\''"][^"'\'']{8,}' \
  --exclude-dir={node_modules,vendor,.git,dist,build,target,__pycache__,.venv} . 2>/dev/null | head -20

# Known provider patterns
grep -rn -E 'sk-[a-zA-Z0-9]{20,}|ghp_[a-zA-Z0-9]{36}|AKIA[A-Z0-9]{16}|xox[bps]-[a-zA-Z0-9\-]{20,}' \
  --exclude-dir={node_modules,vendor,.git,dist,build,target} . 2>/dev/null | head -10

# .env files committed
find . -name ".env*" -not -name ".env.example" -not -path "*/node_modules/*" -not -path "*/.git/*" -type f 2>/dev/null

# .gitignore coverage
[ -f ".gitignore" ] && {
  for pattern in ".env" "*.pem" "*.key" "*.p12"; do
    grep -q "$pattern" .gitignore 2>/dev/null && echo "OK: $pattern in .gitignore" || echo "MISSING: $pattern not in .gitignore"
  done
}
```

**Puntuación:**
- 10: Cero secretos, .gitignore cubre todos los patrones sensibles, .env.example existe
- 7-9: Sin secretos en el código, brechas menores en .gitignore
- 4-6: 1-3 secretos potenciales encontrados (pueden ser falsos positivos), o .env commiteado
- 1-3: Múltiples secretos en el código, claves privadas commiteadas, sin protección de .gitignore

---

### Categoría 2: Security (Peso: 15%)

Verifica vulnerabilidades estilo OWASP y patrones inseguros.

```bash
# SQL injection patterns
grep -rn --include="*.{js,ts,py,java,go,rb,php}" \
  -E '(query|execute|exec)\s*\(\s*[`"'\''"].*\+|\$\{|%s|\.format\(' \
  --exclude-dir={node_modules,vendor,.git,dist,build,target,test,__test__} . 2>/dev/null | head -15

# eval/exec usage
grep -rn -E '\b(eval|exec|execSync|Function\(|setTimeout\([^,]*[+`]|setInterval\([^,]*[+`])' \
  --include="*.{js,ts,py}" --exclude-dir={node_modules,vendor,.git,dist} . 2>/dev/null | head -10

# Unsafe deserialization
grep -rn -E '(pickle\.loads|yaml\.load\(|JSON\.parse\(.*user|unserialize\()' \
  --exclude-dir={node_modules,vendor,.git,dist} . 2>/dev/null | head -10

# Missing input validation on routes/endpoints
grep -rn -E '(app\.(get|post|put|delete|patch)|router\.(get|post|put|delete))' \
  --include="*.{js,ts}" --exclude-dir={node_modules,.git,dist} . 2>/dev/null | wc -l
```

**Puntuación:**
- 10: Sin patrones de inyección, sin eval/exec, validación de entrada en todos los endpoints, headers CSP
- 7-9: Problemas menores (1-2 usos de eval en código no expuesto al usuario)
- 4-6: Algunos patrones de inyección, validación faltante en varios endpoints
- 1-3: Riesgo activo de inyección SQL, eval con entrada del usuario, sin sanitización de entrada

---

### Categoría 3: Dependencies (Peso: 15%)

Audita la salud de los paquetes, CVEs conocidos y actualización.

```bash
# Node.js audit
[ -f "package-lock.json" ] && npm audit --json 2>/dev/null | jq '.metadata.vulnerabilities' 2>/dev/null
[ -f "package.json" ] && npx npm-check 2>/dev/null | tail -20

# Python
[ -f "requirements.txt" ] && pip-audit -r requirements.txt 2>/dev/null | tail -20
[ -f "pyproject.toml" ] && pip-audit 2>/dev/null | tail -20

# Rust
[ -f "Cargo.toml" ] && cargo audit 2>/dev/null | tail -20

# Go
[ -f "go.mod" ] && govulncheck ./... 2>/dev/null | tail -20

# Lockfile presence
for lockfile in package-lock.json yarn.lock pnpm-lock.yaml Cargo.lock go.sum poetry.lock; do
  [ -f "$lockfile" ] && echo "OK: $lockfile exists"
done
[ ! -f "package-lock.json" ] && [ ! -f "yarn.lock" ] && [ ! -f "pnpm-lock.yaml" ] && [ -f "package.json" ] && echo "MISSING: No lockfile for Node.js project"
```

**Puntuación:**
- 10: Cero CVEs, lockfile presente, todas las dependencias con menos de 6 meses de antigüedad
- 7-9: Sin CVEs críticos/altos, paquetes desactualizados menores
- 4-6: 1-3 CVEs altos, o >50% de dependencias desactualizadas por más de un año
- 1-3: CVEs críticos, sin lockfile, dependencias abandonadas

---

### Categoría 4: Structure (Peso: 10%)

Evalúa la organización de archivos, convenciones de nombres y límites de módulos.

```bash
# File count per top-level directory
for dir in */; do
  [ -d "$dir" ] && [ "$dir" != "node_modules/" ] && [ "$dir" != ".git/" ] && [ "$dir" != "vendor/" ] && \
    echo "$dir: $(find "$dir" -type f -not -path "*/node_modules/*" -not -path "*/.git/*" 2>/dev/null | wc -l) files"
done

# Deeply nested files (complexity indicator)
find . -type f -not -path "*/node_modules/*" -not -path "*/.git/*" -not -path "*/vendor/*" -mindepth 6 2>/dev/null | head -10

# Mixed naming conventions
find . -type f -name "*_*" -not -path "*/node_modules/*" -not -path "*/.git/*" 2>/dev/null | head -5
find . -type f -name "*-*" -not -path "*/node_modules/*" -not -path "*/.git/*" 2>/dev/null | head -5

# Circular dependency indicators (for JS/TS projects)
[ -f "package.json" ] && npx madge --circular --extensions ts,js src/ 2>/dev/null | head -20
```

**Puntuación:**
- 10: Límites de módulos claros, nombres consistentes, sin dependencias circulares, jerarquía plana
- 7-9: Buena estructura con inconsistencias menores
- 4-6: Convenciones mixtas, algunas dependencias circulares, límites de módulos poco claros
- 1-3: Sin estructura clara, archivos muy anidados, dependencias circulares generalizadas

---

### Categoría 5: Tests (Peso: 15%)

Evalúa la cobertura de tests, calidad de tests y prácticas de testing.

```bash
# Test file count vs source file count
TEST_COUNT=$(find . -type f \( -name "*.test.*" -o -name "*.spec.*" -o -name "test_*" -o -path "*/test/*" -o -path "*/__tests__/*" \) \
  -not -path "*/node_modules/*" -not -path "*/.git/*" 2>/dev/null | wc -l)
SRC_COUNT=$(find . -type f \( -name "*.ts" -o -name "*.js" -o -name "*.py" -o -name "*.go" -o -name "*.java" \) \
  -not -name "*.test.*" -not -name "*.spec.*" -not -name "test_*" \
  -not -path "*/node_modules/*" -not -path "*/.git/*" -not -path "*/dist/*" 2>/dev/null | wc -l)
echo "Test files: $TEST_COUNT | Source files: $SRC_COUNT | Ratio: $(echo "scale=2; $TEST_COUNT / ($SRC_COUNT + 1)" | bc)"

# Coverage config presence
for cfg in jest.config.* vitest.config.* .nycrc .coveragerc pytest.ini setup.cfg; do
  [ -f "$cfg" ] && echo "OK: $cfg exists"
done

# Coverage report (if available)
[ -d "coverage" ] && [ -f "coverage/coverage-summary.json" ] && cat coverage/coverage-summary.json | jq '.total' 2>/dev/null

# Snapshot test count (potential maintenance burden)
find . -name "*.snap" -not -path "*/node_modules/*" 2>/dev/null | wc -l
```

**Puntuación:**
- 10: Ratio de tests >0.8, cobertura >80%, CI ejecuta tests, sin snapshots obsoletos
- 7-9: Ratio de tests >0.5, cobertura >60%, configuración de cobertura presente
- 4-6: Existen algunos tests pero las brechas son obvias, sin rastreo de cobertura
- 1-3: Ratio de tests <0.2 o sin tests en absoluto

---

### Categoría 6: Imports (Peso: 10%)

Verifica imports no utilizados, dependencias circulares y cobertura de tipos.

```bash
# Unused imports (TypeScript/JavaScript)
[ -f "tsconfig.json" ] && npx tsc --noEmit 2>&1 | grep -c "declared but" 2>/dev/null
[ -f "tsconfig.json" ] && npx tsc --noEmit 2>&1 | grep "declared but" | head -10

# TypeScript strict mode
[ -f "tsconfig.json" ] && grep -E '"strict"|"noImplicitAny"|"strictNullChecks"' tsconfig.json 2>/dev/null

# Python unused imports
[ -f "pyproject.toml" ] || [ -f "setup.py" ] && python -m pyflakes . 2>/dev/null | grep "imported but unused" | head -10

# Wildcard imports (code smell)
grep -rn 'import \*' --include="*.{py,ts,js}" --exclude-dir={node_modules,vendor,.git} . 2>/dev/null | head -10
```

**Puntuación:**
- 10: Cero imports no utilizados, modo strict de TypeScript, sin wildcard imports
- 7-9: <5 imports no utilizados, modo strict habilitado con brechas menores
- 4-6: 5-20 imports no utilizados, sin modo strict, algunos wildcard imports
- 1-3: >20 imports no utilizados, wildcard imports generalizados, sin verificación de tipos

---

### Categoría 7: AI Patterns (Peso: 20%)

Evalúa la madurez de configuración de Claude Code y la preparación para desarrollo asistido por IA.

```bash
# CLAUDE.md presence and quality
[ -f "CLAUDE.md" ] && echo "OK: CLAUDE.md exists ($(wc -l < CLAUDE.md) lines)" || echo "MISSING: No CLAUDE.md"
[ -f ".claude/settings.json" ] && echo "OK: .claude/settings.json exists" || echo "MISSING: No .claude/settings.json"

# Custom commands
COMMANDS=$(find .claude/commands -name "*.md" 2>/dev/null | wc -l)
echo "Custom commands: $COMMANDS"

# Hooks
HOOKS_CFG=$(grep -c "hooks" .claude/settings.json 2>/dev/null || echo "0")
echo "Hook configurations: $HOOKS_CFG"

# Rules files
RULES=$(find .claude/rules -name "*.md" 2>/dev/null | wc -l)
echo "Rule files: $RULES"

# Agents
AGENTS=$(find .claude/agents -name "*.md" 2>/dev/null | wc -l)
echo "Agent definitions: $AGENTS"

# Skills
SKILLS=$(find .claude/skills -name "*.md" 2>/dev/null | wc -l)
echo "Skills: $SKILLS"

# .gitignore for AI artifacts
grep -q "claude" .gitignore 2>/dev/null && echo "OK: Claude patterns in .gitignore" || echo "INFO: No Claude patterns in .gitignore"
```

**Puntuación:**
- 10: CLAUDE.md con convenciones, hooks configurados, commands personalizados, rules, agents
- 7-9: CLAUDE.md existe con contexto del proyecto, algunos commands o rules
- 4-6: CLAUDE.md básico, sin hooks ni commands
- 1-3: Sin CLAUDE.md o CLAUDE.md vacío

---

## Puntuación y Reporte

### Cálculo del Puntaje General

```
Overall = (Secrets * 0.15) + (Security * 0.15) + (Dependencies * 0.15) +
          (Structure * 0.10) + (Tests * 0.15) + (Imports * 0.10) +
          (AI Patterns * 0.20)
```

Redondear a un decimal.

### Formato de Salida

```markdown
## Codebase Health Audit

**Project**: [nombre del directorio]
**Date**: [timestamp]
**Categories audited**: [las 7 o subconjunto filtrado]

### Overall Score: [X.X] / 10

| Categoría | Puntaje | Peso | Ponderado | Hallazgo Clave |
|-----------|---------|------|-----------|----------------|
| Secrets | X/10 | 15% | X.XX | [resumen en una línea] |
| Security | X/10 | 15% | X.XX | [resumen en una línea] |
| Dependencies | X/10 | 15% | X.XX | [resumen en una línea] |
| Structure | X/10 | 10% | X.XX | [resumen en una línea] |
| Tests | X/10 | 15% | X.XX | [resumen en una línea] |
| Imports | X/10 | 10% | X.XX | [resumen en una línea] |
| AI Patterns | X/10 | 20% | X.XX | [resumen en una línea] |
| **Overall** | | **100%** | **X.XX** | |

### Hallazgos Detallados

#### 🔴 Crítico (corregir inmediatamente)
- [Hallazgo con referencia archivo:línea y corrección concreta]

#### 🟡 Advertencia (corregir esta semana)
- [Hallazgo con contexto y enfoque sugerido]

#### 🟢 Informativo (bueno mejorar)
- [Observación con sugerencia opcional]

### Plan de Progresión

[Basado en el puntaje general, mostrar el nivel apropiado]

#### Nivel 1: Fundación (puntaje actual <5, objetivo: 5)
Enfócate en eliminar riesgos críticos antes que nada.

| Prioridad | Acción | Categoría | Impacto | Esfuerzo |
|-----------|--------|-----------|---------|----------|
| 1 | [acción específica] | [categoría] | [ganancia de puntaje] | [estimación de tiempo] |
| 2 | [acción específica] | [categoría] | [ganancia de puntaje] | [estimación de tiempo] |
| ... | | | | |

#### Nivel 2: Sólido (puntaje actual 5-7, objetivo: 8)
Construye prácticas confiables sobre la fundación.

| Prioridad | Acción | Categoría | Impacto | Esfuerzo |
|-----------|--------|-----------|---------|----------|
| 1 | [acción específica] | [categoría] | [ganancia de puntaje] | [estimación de tiempo] |
| ... | | | | |

#### Nivel 3: Excelente (puntaje actual 8+, objetivo: 10)
Pule y optimiza para máxima velocidad del equipo.

| Prioridad | Acción | Categoría | Impacto | Esfuerzo |
|-----------|--------|-----------|---------|----------|
| 1 | [acción específica] | [categoría] | [ganancia de puntaje] | [estimación de tiempo] |
| ... | | | | |

### Victorias Rápidas (< 30 minutos cada una)
1. [Acción que mejora el puntaje con esfuerzo mínimo]
2. [...]
3. [...]
```

### Distribución de Severidad

Aproximadamente el 70% de los hallazgos deben ser automatizables (scripts, linters, verificaciones CI pueden detectarlos). Marca el 30% restante como que requiere juicio humano, y explica por qué la automatización se queda corta en esos casos.

---

**Fuentes**:
- Variant Systems codebase analyzer plugin (variantsystems.io, Feb 2026): framework de análisis de 7 categorías
- OWASP Top 10 (2021): Patrones de la categoría de seguridad
- Claude Code Security Hardening Guide: Línea base de la categoría AI Patterns

$ARGUMENTS
