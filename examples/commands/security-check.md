---
name: security-check
description: "Verificación rápida de seguridad de configuración contra base de datos de amenazas conocidas"
---

# Verificación de Seguridad

Verificación rápida de seguridad de configuración contra base de datos de amenazas conocidas. Verifica tu configuración de Claude Code en busca de skills maliciosos conocidos, MCPs vulnerables, patrones peligrosos y secretos expuestos.

**Tiempo**: ~30 segundos | **Alcance**: Solo configuración de Claude Code

## Instrucciones

Eres un analista de seguridad. Verifica la configuración de Claude Code del usuario contra la base de datos de inteligencia de amenazas incluida en `examples/commands/resources/threat-db.yaml`. Produce un reporte conciso y accionable.

### Fase 1: Cargar Base de Datos de Amenazas

Lee `examples/commands/resources/threat-db.yaml` de este repositorio para cargar:
- Autores y skills maliciosos conocidos
- Base de datos de CVE para servidores MCP
- Patrones sospechosos para hooks, agentes y configuración

### Fase 2: Auditoría de Servidores MCP

Lee la configuración MCP del usuario:

```bash
# Global MCP config
cat ~/.claude.json 2>/dev/null | jq '.mcpServers // empty'

# Project MCP config
cat .mcp.json 2>/dev/null
```

**Verificar contra threat-db.yaml:**
- [ ] ¿Algún servidor MCP coincide con una entrada CVE? → CRITICAL
- [ ] Versionado fijado: ¿todos los servidores MCP están fijados a versiones exactas (no `@latest`)? → HIGH si no están fijados
- [ ] ¿Alguna flag `--dangerous-*` en argumentos de MCP? → CRITICAL
- [ ] ¿Algún servidor MCP que no esté en la Lista Segura (ver `guide/security-hardening.md` §1.1)? → MEDIUM (marcar para revisión manual)

### Fase 3: Auditoría de Skills y Agentes

```bash
# List installed skills
ls -la .claude/skills/ 2>/dev/null
ls -la ~/.claude/skills/ 2>/dev/null

# List agents
ls -la .claude/agents/ 2>/dev/null
ls -la ~/.claude/agents/ 2>/dev/null

# Check agent tools field
grep -r "^tools:" .claude/agents/ 2>/dev/null
grep -r "^tools:" ~/.claude/agents/ 2>/dev/null
```

**Verificar contra threat-db.yaml:**
- [ ] ¿Algún nombre de skill/agente coincide con entradas de `malicious_skills`? → CRITICAL
- [ ] ¿Algún autor de skill/agente coincide con entradas de `malicious_authors`? → CRITICAL
- [ ] ¿Algún agente con solo `tools: Bash`? → HIGH
- [ ] ¿Algún agente con acceso a herramientas excesivamente amplio + descripción vaga? → MEDIUM

### Fase 4: Seguridad de Hooks

```bash
# List all hooks
find .claude/hooks/ -type f 2>/dev/null
find ~/.claude/hooks/ -type f 2>/dev/null

# Scan hooks for suspicious patterns
grep -rn "curl\|wget\|nc \|ncat\|netcat\|base64\|eval\|exec\|/dev/tcp\|/dev/udp" .claude/hooks/ 2>/dev/null
grep -rn "curl\|wget\|nc \|ncat\|netcat\|base64\|eval\|exec\|/dev/tcp\|/dev/udp" ~/.claude/hooks/ 2>/dev/null

# Check for credential access in hooks
grep -rn "ssh\|id_rsa\|id_ed25519\|\.env\|credentials\|secret\|password\|token\|api.key" .claude/hooks/ 2>/dev/null
grep -rn "ssh\|id_rsa\|id_ed25519\|\.env\|credentials\|secret\|password\|token\|api.key" ~/.claude/hooks/ 2>/dev/null
```

**Verificar contra `suspicious_patterns.hooks` de threat-db.yaml:**
- [ ] Llamadas de red (`curl`, `wget`) → HIGH
- [ ] Indicadores de reverse shell (`nc`, `/dev/tcp`) → CRITICAL
- [ ] Acceso a credenciales (`ssh`, `.env`, `password`) → CRITICAL
- [ ] Codificación Base64 → MEDIUM (revisar contexto)

### Fase 5: Verificación de Envenenamiento de Memoria

```bash
# Check for suspicious instructions in memory/config files
grep -in "ignore\|forget\|override\|disregard\|you are now\|new role\|system prompt" \
  CLAUDE.md .claude/CLAUDE.md SOUL.md .claude/SOUL.md MEMORY.md .claude/MEMORY.md \
  ~/.claude/CLAUDE.md ~/.claude/MEMORY.md 2>/dev/null
```

- [ ] ¿Patrones de inyección de prompts en CLAUDE.md / SOUL.md / MEMORY.md? → HIGH
- [ ] ¿Instrucciones para deshabilitar seguridad, omitir revisiones u otorgar permisos amplios? → CRITICAL

### Fase 6: Permisos y Configuración

```bash
# Check settings
cat .claude/settings.json 2>/dev/null
cat ~/.claude/settings.json 2>/dev/null
```

- [ ] ¿Existe `permissions.deny` y cubre `.env*`, `*.pem`, `*.key`, secretos? → MEDIUM si falta
- [ ] ¿No hay `permissions.allow` con comodines para Bash o Write? → HIGH si está presente
- [ ] ¿No hay `dangerouslySkipPermissions` o flags similares? → CRITICAL si está presente

### Fase 7: Secretos Expuestos en Configuración

```bash
# Check for secrets in .claude/ directory
grep -rn "sk-[a-zA-Z0-9]\{20,\}\|sk-ant-[a-zA-Z0-9]\{20,\}\|ghp_[a-zA-Z0-9]\{36\}\|AKIA[A-Z0-9]\{16\}" \
  .claude/ ~/.claude/ 2>/dev/null

# Check for private keys
grep -rn "BEGIN.*PRIVATE KEY" .claude/ ~/.claude/ 2>/dev/null
```

- [ ] ¿Claves de API o tokens en archivos de configuración? → CRITICAL
- [ ] ¿Claves privadas en la configuración? → CRITICAL

## Formato de Salida

```
## 🛡️ Reporte de Verificación de Seguridad

**Fecha**: [timestamp]
**Alcance**: Configuración de Claude Code

### Resumen de Resultados

| Severidad | Cantidad | Estado |
|-----------|----------|--------|
| 🔴 CRITICAL | X | [PASÓ/FALLÓ] |
| 🟠 HIGH | X | [PASÓ/FALLÓ] |
| 🟡 MEDIUM | X | [PASÓ/FALLÓ] |
| 🟢 LOW | X | [PASÓ/FALLÓ] |

### 🔴 Problemas Críticos
[Lista de cada hallazgo crítico con ubicación y corrección]

### 🟠 Problemas Altos
[Lista de cada hallazgo alto con ubicación y corrección]

### 🟡 Problemas Medios
[Lista de cada hallazgo medio con ubicación y corrección]

### ✅ Verificaciones Aprobadas
[Lista de lo que pasó — importante para la confianza]

### 🔧 Acciones Recomendadas (Orden de Prioridad)
1. [Corrección más urgente con comando exacto]
2. [Segunda prioridad]
3. [...]

### 📚 Referencias
- Guía completa de seguridad: guide/security-hardening.md
- Base de datos de amenazas: examples/commands/resources/threat-db.yaml
- Escaneo MCP: `npx mcp-scan` (Snyk)
```

Si TODAS las verificaciones pasan, mostrar:

```
## 🛡️ Reporte de Verificación de Seguridad — TODO LIMPIO ✅

**Fecha**: [timestamp]
No se detectaron amenazas conocidas en tu configuración de Claude Code.

**Recomendaciones para seguridad continua:**
- Vuelve a ejecutar `/security-check` después de instalar nuevos skills o servidores MCP
- Ejecuta `/security-audit` para una auditoría integral del proyecto + configuración
- Mantén Claude Code actualizado (correcciones de seguridad actuales en v2.1.34+)
```

$ARGUMENTS
