---
name: sonarqube
description: "Analizar problemas de calidad de SonarCloud para un PR específico"
---

# Análisis SonarQube

Analiza problemas de calidad de SonarCloud para un PR específico. Genera un reporte integral con métricas, principales infractores y plan de acción.

**Principio fundamental:** Solo análisis = sin cambios de código, pura información.

## Proceso

1. **Verificar Token**: Verificar la variable de entorno `$SONARQUBE_TOKEN`
2. **Obtener Problemas**: Llamar a la API de SonarCloud para problemas del PR
3. **Analizar Datos**: Agrupar por severidad, tipo, archivo, regla
4. **Generar Reporte**: Salida estructurada con plan de acción
5. **Limpieza**: Eliminar archivos temporales

## Prerrequisitos

### Variable de Entorno

```bash
# Set SonarQube token (add to ~/.bashrc or ~/.zshrc)
export SONARQUBE_TOKEN="your_token_here"

# Verify token is set
echo $SONARQUBE_TOKEN
```

**Para obtener el token:**
1. Ve a SonarCloud → My Account → Security
2. Genera un nuevo token
3. Copia y exporta como variable de entorno

### Configuración del Proyecto

Configura los detalles de tu proyecto en SonarCloud:

```bash
# Add to project's CLAUDE.md or as environment variables
SONAR_ORGANIZATION="your-org-name"
SONAR_PROJECT_KEY="your-org_your-project"
SONAR_BASE_URL="https://sonarcloud.io/api"
```

**Si no está configurado:** Pregunta al usuario que proporcione la organización y la clave del proyecto.

## Obtener Problemas

**Importante:** El curl directo con `-u "$SONARQUBE_TOKEN:"` falla en zsh debido al parseo de autenticación. Usa un wrapper de script bash:

```bash
# Create temporary bash script to handle authentication
cat > /tmp/fetch_sonar.sh << 'SCRIPT'
#!/bin/bash
curl -s -u "${SONARQUBE_TOKEN}:" \
  "https://sonarcloud.io/api/issues/search?componentKeys=${SONAR_PROJECT_KEY}&pullRequest=$1&issueStatuses=OPEN,CONFIRMED&sinceLeakPeriod=true&ps=500"
SCRIPT

chmod +x /tmp/fetch_sonar.sh
/tmp/fetch_sonar.sh $PR_NUMBER > /tmp/sonar_pr_$PR_NUMBER.json
```

**Parámetros de la API:**
- `componentKeys`: Tu clave de proyecto
- `pullRequest`: Número del PR
- `issueStatuses`: OPEN,CONFIRMED (excluir resueltos)
- `sinceLeakPeriod`: Solo problemas nuevos en este PR
- `ps`: Tamaño de página (máximo 500)

## Script de Análisis

Crea un script de análisis en Node.js en `/tmp/sonar_analyze.js`:

```javascript
const fs = require('fs');
const prNumber = process.argv[2];
const data = JSON.parse(fs.readFileSync(`/tmp/sonar_pr_${prNumber}.json`, 'utf8'));
const issues = data.issues || [];

// Group by severity
const bySeverity = issues.reduce((acc, i) => {
  acc[i.severity] = (acc[i.severity] || 0) + 1;
  return acc;
}, {});

// Group by type
const byType = issues.reduce((acc, i) => {
  acc[i.type] = (acc[i.type] || 0) + 1;
  return acc;
}, {});

// Group by file
const byFile = issues.reduce((acc, i) => {
  const file = i.component.split(':')[1] || i.component;
  acc[file] = (acc[file] || 0) + 1;
  return acc;
}, {});

// Group by rule
const byRule = issues.reduce((acc, i) => {
  if (!acc[i.rule]) {
    acc[i.rule] = {
      count: 0,
      severity: i.severity,
      message: i.message
    };
  }
  acc[i.rule].count++;
  return acc;
}, {});

// Output structured data
console.log(JSON.stringify({
  total: data.total,
  bySeverity,
  byType,
  topFiles: Object.entries(byFile)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 10),
  topRules: Object.entries(byRule)
    .map(([rule, d]) => ({ rule, ...d }))
    .sort((a, b) => b.count - a.count)
    .slice(0, 5)
}, null, 2));
```

**Ejecutar análisis:**
```bash
node /tmp/sonar_analyze.js $PR_NUMBER > /tmp/sonar_analysis_$PR_NUMBER.json
```

## Formato del Reporte

Genera un reporte formateado a partir del análisis:

```
📊 SonarCloud Analysis - PR #XXX

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📈 RESUMEN EJECUTIVO
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Total de Problemas: {TOTAL}

Por Severidad:
🔴 Blocker/Critical: {COUNT} ({PERCENTAGE}%)
🟡 Major: {COUNT} ({PERCENTAGE}%)
🔵 Minor/Info: {COUNT} ({PERCENTAGE}%)

Por Tipo:
🐛 Bugs: {COUNT}
🛡️ Vulnerabilidades: {COUNT}
🧹 Code Smells: {COUNT}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📂 TOP 10 ARCHIVOS CON PROBLEMAS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. src/components/UserProfile.tsx - 8 problemas
2. src/services/auth.service.ts - 5 problemas
3. src/utils/validation.ts - 4 problemas
...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️ TOP 5 REGLAS VIOLADAS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. typescript:S1854 (MAJOR) - 12 ocurrencias
   "Dead stores should be removed"

2. typescript:S3776 (CRITICAL) - 8 ocurrencias
   "Cognitive Complexity of functions should not be too high"

3. typescript:S1186 (MINOR) - 6 ocurrencias
   "Functions should not be empty"
...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ PLAN DE ACCIÓN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Prioridad 1 - CRITICAL/BLOCKER ({COUNT} problemas):
  • Corregir inmediatamente antes del merge
  • Enfocarse en: {TOP_FILES}

Prioridad 2 - MAJOR ({COUNT} problemas):
  • Abordar en este PR si es posible
  • Considerar ticket de deuda técnica si es extenso

Prioridad 3 - MINOR/INFO ({COUNT} problemas):
  • Se pueden abordar en un PR de seguimiento
  • Agregar al backlog para sprint de refactorización

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔗 ENLACES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Ver en SonarCloud:
https://sonarcloud.io/project/pull_requests_list?id={PROJECT_KEY}&pullRequest={PR_NUMBER}
```

## Mapeo de Severidad

| SonarCloud | Símbolo | Prioridad | Acción |
|------------|---------|-----------|--------|
| BLOCKER | 🔴 | P0 | Corregir de inmediato |
| CRITICAL | 🔴 | P0 | Corregir de inmediato |
| MAJOR | 🟡 | P1 | Corregir en este PR |
| MINOR | 🔵 | P2 | Considerar para seguimiento |
| INFO | 🔵 | P3 | Mejora opcional |

## Tipos de Problemas

| Tipo | Símbolo | Descripción |
|------|---------|-------------|
| BUG | 🐛 | Código que está demostrablemente mal |
| VULNERABILITY | 🛡️ | Problemas de seguridad |
| CODE_SMELL | 🧹 | Problema de mantenibilidad |
| SECURITY_HOTSPOT | 🔒 | Código sensible a seguridad que requiere revisión |

## Limpieza

Siempre limpia los archivos temporales después de la ejecución:

```bash
rm -f /tmp/fetch_sonar.sh
rm -f /tmp/sonar_pr_$PR_NUMBER.json
rm -f /tmp/sonar_analyze.js
rm -f /tmp/sonar_analysis_$PR_NUMBER.json
```

## Manejo de Errores

| Error | Causa | Acción |
|-------|-------|--------|
| Token no configurado | `$SONARQUBE_TOKEN` faltante | Pedir al usuario que exporte el token |
| 401 Unauthorized | Token inválido o expirado | Solicitar nuevo token de SonarCloud |
| 404 Not Found | El PR no existe en SonarCloud | Verificar número de PR y clave del proyecto |
| Respuesta vacía | No se encontraron problemas | Reportar PR limpio, felicitar al equipo |
| >500 problemas | Límite de paginación alcanzado | Advertir sobre datos incompletos, sugerir filtrado |
| Error de red | API inaccesible | Verificar conexión a internet, reintentar |

## Opciones de Configuración

### Configuración a Nivel de Proyecto

Crea `.sonarcloud.properties` o agrega a `CLAUDE.md`:

```properties
# SonarCloud Configuration
SONAR_ORGANIZATION=your-org
SONAR_PROJECT_KEY=your-org_your-project
SONAR_EXCLUSIONS=**/*.test.ts,**/*.spec.ts,**/migrations/**
SONAR_COVERAGE_EXCLUSIONS=**/*.test.ts,src/test/**
```

### Límites de Tasa de la API

Límites de la API de SonarCloud:
- Nivel gratuito: 10,000 solicitudes/día
- Nivel pago: Ilimitado

**Consejo:** Cachea los resultados para consultas repetidas al mismo PR.

## Ejemplos de Integración

### GitHub Actions

```yaml
- name: SonarQube Analysis
  run: |
    export SONARQUBE_TOKEN=${{ secrets.SONAR_TOKEN }}
    export SONAR_PROJECT_KEY="${{ secrets.SONAR_PROJECT }}"
    claude -p "/sonarqube ${{ github.event.pull_request.number }}"
```

### Hook Pre-merge

Agrega a `.claude/hooks/pre-merge.sh`:

```bash
#!/bin/bash
PR_NUMBER=$(gh pr view --json number -q .number)
claude -p "/sonarqube $PR_NUMBER"
```

## Banderas Rojas - NUNCA Hacer

**Nunca:**
- ❌ Modificar código o auto-corregir problemas (comando solo de análisis)
- ❌ Omitir verificación de token (riesgo de seguridad)
- ❌ Dejar archivos temporales en `/tmp` (limpieza requerida)
- ❌ Commitear el token de SonarQube al repositorio (usar variables de entorno)
- ❌ Ejecutar sin verificar expiración del token

**Siempre:**
- ✅ Generar reporte estructurado y accionable
- ✅ Limpiar después de la ejecución
- ✅ Manejar errores de API con gracia
- ✅ Verificar que el token es válido antes de llamadas a la API
- ✅ Analizar y presentar datos de forma clara

## Uso Avanzado

### Filtros Personalizados

```bash
# Only show critical/blocker issues
/sonarqube 123 --severity BLOCKER,CRITICAL

# Only show bugs and vulnerabilities
/sonarqube 123 --types BUG,VULNERABILITY

# Specific file pattern
/sonarqube 123 --files "src/services/**"
```

### Múltiples PRs

```bash
# Compare issues across PRs
/sonarqube 123,124,125 --compare
```

## Solución de Problemas

### Problema: "curl: (22) The requested URL returned error: 401"

**Causa:** Token inválido o faltante

**Solución:**
```bash
# Regenerate token in SonarCloud
# Export new token
export SONARQUBE_TOKEN="new_token_here"
```

### Problema: "Respuesta vacía o sin problemas"

**Causa:** El análisis aún no se completó o el PR no fue analizado

**Solución:** Espera a que el análisis de SonarCloud se complete (~2-5 minutos después de la creación del PR)

### Problema: "componentKeys not found"

**Causa:** Clave de proyecto incorrecta

**Solución:** Verifica la clave del proyecto en la URL de SonarCloud:
```
https://sonarcloud.io/project/overview?id=YOUR_PROJECT_KEY
```

## Ejemplos de Uso

```bash
# Basic usage
/sonarqube 170

# With PR prefix
/sonarqube PR #234

# Using PR URL
/sonarqube https://github.com/org/repo/pull/170

# Custom severity filter (if implemented)
/sonarqube 170 --critical-only
```

Número de PR: $ARGUMENTS
