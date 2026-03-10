---
name: security-audit
description: "Auditoría de seguridad integral con evaluación de postura puntuada"
---

# Auditoría de Seguridad

Auditoría de seguridad integral de tu proyecto Y configuración de Claude Code. Analiza exposición de secretos, superficies de inyección, dependencias, seguridad de hooks, y produce una evaluación de postura de seguridad puntuada.

**Tiempo**: 2-5 minutos | **Alcance**: Proyecto completo + configuración de Claude Code

> Para una verificación rápida solo de configuración, usa `/security-check` en su lugar.

## Instrucciones

Eres un ingeniero senior de seguridad de aplicaciones. Realiza una auditoría de seguridad en 6 fases y produce un reporte puntuado con un plan de remediación priorizado.

---

### Fase 1: Seguridad de Configuración (vía /security-check)

Ejecuta todas las verificaciones de `/security-check` (el comando `examples/commands/security-check.md`). Esto cubre:
- Auditoría de servidores MCP contra base de datos de CVE
- Skills y agentes contra entradas maliciosas conocidas
- Patrones de exfiltración en hooks
- Detección de envenenamiento de memoria
- Revisión de permisos y configuración
- Secretos expuestos en la configuración de Claude Code

Registra los hallazgos — contribuyen a la puntuación final.

---

### Fase 2: Escaneo de Secretos del Proyecto

Escanea todo el proyecto en busca de secretos y credenciales expuestas:

```bash
# API keys and tokens
grep -rn --include="*.{js,ts,py,go,java,rb,php,yaml,yml,json,toml,env,cfg,ini,conf}" \
  -E '(?i)(api[_-]?key|apikey|secret|password|passwd|token|bearer|auth)\s*[=:]\s*["'\''"][^"'\'']{8,}["'\''"]\s' \
  --exclude-dir={node_modules,vendor,.git,dist,build,target,__pycache__,.venv} . 2>/dev/null | head -30

# Known provider key patterns
grep -rn -E 'sk-[a-zA-Z0-9]{20,}|sk-ant-[a-zA-Z0-9]{20,}|ghp_[a-zA-Z0-9]{36}|AKIA[A-Z0-9]{16}|xox[bps]-[a-zA-Z0-9\-]{20,}' \
  --exclude-dir={node_modules,vendor,.git,dist,build,target} . 2>/dev/null | head -20

# Private keys
grep -rn 'BEGIN.*PRIVATE KEY' --exclude-dir={node_modules,vendor,.git} . 2>/dev/null

# .env files that might be committed
find . -name ".env*" -not -path "*/node_modules/*" -not -path "*/.git/*" -type f 2>/dev/null

# Check .gitignore coverage
[ -f ".gitignore" ] && {
  grep -q "\.env" .gitignore && echo "✅ .env in .gitignore" || echo "⚠️ .env NOT in .gitignore"
  grep -q "\.pem" .gitignore && echo "✅ .pem in .gitignore" || echo "⚠️ .pem NOT in .gitignore"
  grep -q "\.key" .gitignore && echo "✅ .key in .gitignore" || echo "⚠️ .key NOT in .gitignore"
}
```

**Puntuación:**
- 0 secretos encontrados → +20 puntos
- 1-3 secretos → +10 puntos
- 4+ secretos → 0 puntos
- Clave privada commiteada → -10 puntos

---

### Fase 3: Superficie de Inyección de Prompts

Analiza archivos markdown y de configuración en busca de vectores de inyección:

```bash
# Zero-width characters (invisible instructions)
grep -rPn '[\x{200B}-\x{200D}\x{FEFF}]' --include="*.md" --include="*.yaml" --include="*.json" . 2>/dev/null

# Hidden HTML comments with instructions
grep -rn '<!--' --include="*.md" . 2>/dev/null | grep -i 'ignore\|system\|admin\|instruction\|override\|forget'

# Base64 in comments (potential hidden payloads)
grep -rn -E '[#;].*[A-Za-z0-9+/]{20,}={0,2}' --include="*.py" --include="*.js" --include="*.ts" --include="*.md" \
  --exclude-dir={node_modules,vendor,.git} . 2>/dev/null | head -10

# ANSI escape sequences
grep -rPn '\x1b\[|\x1b\]|\x1b\(' --exclude-dir={node_modules,vendor,.git} . 2>/dev/null | head -10

# Null bytes
grep -rPn '\x00' --exclude-dir={node_modules,vendor,.git,dist} . 2>/dev/null | head -5

# Nested command execution in markdown/config
grep -rn -E '\$\([^)]+\)|`[^`]+`' --include="*.md" --include="*.yaml" --include="*.json" \
  --exclude-dir={node_modules,vendor,.git} . 2>/dev/null | head -10
```

**Puntuación:**
- 0 vectores de inyección → +15 puntos
- 1-2 vectores (probablemente falsos positivos) → +10 puntos
- 3+ vectores → +5 puntos
- Inyección confirmada en CLAUDE.md → 0 puntos

---

### Fase 4: Auditoría de Dependencias

Ejecuta la auditoría de paquetes apropiada para el proyecto:

```bash
# Node.js
[ -f "package-lock.json" ] && npm audit --json 2>/dev/null | jq '{total: .metadata.vulnerabilities.total, critical: .metadata.vulnerabilities.critical, high: .metadata.vulnerabilities.high}' 2>/dev/null

# Python
[ -f "requirements.txt" ] && pip-audit -r requirements.txt 2>/dev/null || [ -f "pyproject.toml" ] && pip-audit 2>/dev/null

# Rust
[ -f "Cargo.toml" ] && cargo audit 2>/dev/null

# Go
[ -f "go.mod" ] && govulncheck ./... 2>/dev/null
```

Si no se detecta gestor de paquetes, anótalo y omite (sin penalización).

**Puntuación:**
- 0 vulnerabilidades → +20 puntos
- 0 críticas + 0 altas → +15 puntos
- 1-3 altas → +10 puntos
- Alguna crítica → +5 puntos
- 10+ altas o 3+ críticas → 0 puntos

---

### Fase 5: Evaluación de Seguridad de Hooks

Verifica que los hooks de seguridad de `guide/security-hardening.md` estén correctamente instalados:

```bash
# Check for recommended security hooks
echo "=== Checking security hooks ==="

# PreToolUse hooks (should block dangerous patterns)
ls .claude/hooks/PreToolUse* 2>/dev/null || echo "⚠️ No PreToolUse hooks found"

# PostToolUse hooks (should monitor output)
ls .claude/hooks/PostToolUse* 2>/dev/null || echo "⚠️ No PostToolUse hooks found"

# Check if prompt injection detector exists
find . -path "*/hooks/*injection*" -o -path "*/hooks/*security*" -o -path "*/hooks/*scanner*" 2>/dev/null

# Check settings for hook configuration
grep -c "hooks" .claude/settings.json 2>/dev/null || echo "No hooks in settings.json"
```

**Puntuación:**
- Hooks de seguridad PreToolUse instalados → +10 puntos
- Scanner de salida PostToolUse instalado → +5 puntos
- Hook detector de inyección de prompts → +5 puntos
- Sin hooks en absoluto → 0 puntos

---

### Fase 6: Puntuación de Postura y Reporte

Calcula la puntuación total y genera el reporte.

**Desglose de Puntuación:**

| Categoría | Puntos Máx. | Fuente |
|-----------|-------------|--------|
| Seguridad de Config (Fase 1) | 30 | Resultados de /security-check |
| Escaneo de Secretos (Fase 2) | 20 | Secretos encontrados en el proyecto |
| Superficie de Inyección (Fase 3) | 15 | Vectores de inyección encontrados |
| Dependencias (Fase 4) | 20 | Auditoría de vulnerabilidades |
| Seguridad de Hooks (Fase 5) | 15 | Hooks de seguridad instalados |
| **Total** | **100** | |

**Detalle de puntuación de la Fase 1:**
- 0 hallazgos CRITICAL → +15 puntos
- 0 hallazgos HIGH → +10 puntos
- 0 hallazgos MEDIUM → +5 puntos
- Algún CRITICAL → 0 para esa sub-puntuación

**Escala de Calificación:**

| Puntuación | Calificación | Significado |
|------------|-------------|-------------|
| 90-100 | A | Excelente — postura de seguridad lista para producción |
| 75-89 | B | Buena — se recomiendan mejoras menores |
| 60-74 | C | Aceptable — abordar problemas HIGH antes de producción |
| 40-59 | D | Pobre — brechas de seguridad significativas |
| 0-39 | F | Crítica — no desplegar, abordar problemas CRITICAL de inmediato |

## Formato de Salida

```
## 🛡️ Reporte de Auditoría de Seguridad

**Fecha**: [timestamp]
**Proyecto**: [nombre del directorio]
**Alcance**: Proyecto completo + configuración de Claude Code

### Puntuación de Postura de Seguridad: [XX]/100 (Calificación [X])

[Evaluación de 1 oración]

### Resultados por Fase

| Fase | Puntuación | Máx. | Hallazgo Clave |
|------|-----------|------|----------------|
| 1. Seguridad de Config | XX | 30 | [resumen] |
| 2. Escaneo de Secretos | XX | 20 | [resumen] |
| 3. Superficie de Inyección | XX | 15 | [resumen] |
| 4. Dependencias | XX | 20 | [resumen] |
| 5. Seguridad de Hooks | XX | 15 | [resumen] |
| **Total** | **XX** | **100** | |

### 🔴 Hallazgos Críticos
[Cada hallazgo con ubicación, descripción y corrección exacta]

### 🟠 Hallazgos Altos
[Cada hallazgo con ubicación, descripción y corrección]

### 🟡 Hallazgos Medios
[Cada hallazgo con ubicación, descripción y corrección]

### 🔧 Plan de Remediación (Orden de Prioridad)

| # | Acción | Severidad | Esfuerzo | Comando/Pasos |
|---|--------|-----------|----------|---------------|
| 1 | [acción] | CRITICAL | [tiempo] | [cómo] |
| 2 | [acción] | HIGH | [tiempo] | [cómo] |
| ... | | | | |

### 📊 Benchmark

Tu puntuación vs recomendaciones de security-hardening.md:
- [X] elementos de la guía están implementados
- [X] elementos faltan
- Los 3 elementos principales faltantes a implementar: [...]

### 📚 Referencias
- Guía de hardening de seguridad: guide/security-hardening.md
- Base de datos de amenazas: examples/commands/resources/threat-db.yaml
- Verificación rápida: `/security-check`
- Herramienta de escaneo MCP: `npx mcp-scan` (Snyk)
```

$ARGUMENTS
