# Audita Tu Configuración de Claude Code

> Un prompt autónomo para analizar tu configuración de Claude Code contra las mejores prácticas.

**Autor**: [Florian BRUNIAUX](https://github.com/FlorianBruniaux) | Founding Engineer [@Méthode Aristote](https://methode-aristote.fr)

**Referencia**: [The Ultimate Claude Code Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md)

---

## 1. Qué Hace

Este prompt le indica a Claude que realice una auditoría integral de tu configuración de Claude Code mediante:

1. **Escaneo** de tus archivos de configuración globales y de proyecto usando comandos bash eficientes
2. **Evaluación** de cada elemento contra las mejores prácticas de la guía
3. **Generación** de un reporte priorizado con recomendaciones accionables
4. **Provisión** de templates listos para usar adaptados a tu stack tecnológico

**Rendimiento**: Usa bash/grep para un escaneo ~80% más rápido y 90% menos tokens comparado con la lectura de archivos.

**Importante**: Claude NO realizará ningún cambio sin tu aprobación explícita.

---

## 2. Para Quién Es

| Nivel | Lo Que Obtendrás |
|-------|-------------------|
| **Principiante** | Descubre lo que te falta y obtén templates iniciales |
| **Intermedio** | Identifica oportunidades de optimización y patrones avanzados |
| **Power User** | Valida tu configuración y encuentra casos extremos por pulir |

**Prerrequisitos**:
- Claude Code instalado y funcionando
- Un directorio de proyecto para analizar (o solo la configuración global)
- Shell Bash (nativo en macOS/Linux, WSL en Windows)

**Tiempo**: ~2-3 minutos (optimizado con escaneo bash)

---

## 3. Cómo Usarlo

### Paso 1: Copia el Prompt

Copia todo lo que está dentro del bloque de código en la [Sección 4](#4-el-prompt) a continuación.

### Paso 2: Ejecuta Claude Code

```bash
cd your-project-directory
claude
```

> **Nota**: Con Opus 4.6, el modo de pensamiento está habilitado por defecto a profundidad máxima. Usa Alt+T para alternar si es necesario.

### Paso 3: Pega y Ejecuta

Pega el prompt y presiona Enter. Claude comenzará la auditoría.

### Paso 4: Revisa los Resultados

Claude presentará los hallazgos y pedirá validación antes de realizar cualquier cambio.

### Nota de Plataforma

| Plataforma | Ruta de Configuración Global |
|------------|------------------------------|
| **macOS/Linux** | `~/.claude/` |
| **Windows** | `%USERPROFILE%\.claude\` |

---

## 4. El Prompt

```markdown
# Audita Mi Configuración de Claude Code

## Contexto

Realiza una auditoría integral de mi configuración de Claude Code contra las mejores prácticas de "The Ultimate Claude Code Guide":
https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md

## Instrucciones

### Fase 1: Descubrimiento (Escaneo Bash)

**IMPORTANTE**: Usa comandos bash eficientes. NO leas archivos innecesariamente.

#### 1.1 Escaneo Rápido de Configuración

**Ejecuta este comando bash para obtener todo el estado de configuración de una vez:**

```bash
bash -c '
echo "=== GLOBAL CONFIG ==="
for f in ~/.claude/CLAUDE.md ~/.claude/settings.json; do
  [ -f "$f" ] && echo "✅ $(basename $f)" || echo "❌ $(basename $f)"
done
# Note: MCP config is now in ~/.claude.json, not ~/.claude/mcp.json
[ -f ~/.claude.json ] && echo "✅ ~/.claude.json (contains MCP config)" || echo "❌ ~/.claude.json"

echo -e "\n=== PROJECT CONFIG ==="
for f in ./CLAUDE.md ./.claude/CLAUDE.md ./.claude/settings.json ./.claude/settings.local.json; do
  [ -f "$f" ] && echo "✅ $f" || echo "❌ $f"
done

echo -e "\n=== EXTENSIONS ==="
for d in agents commands skills hooks rules; do
  if [ -d "./.claude/$d" ]; then
    count=$(find "./.claude/$d" -maxdepth 1 -type f | wc -l | tr -d " ")
    echo "✅ $d: $count files"
  else
    echo "❌ $d/"
  fi
done

echo -e "\n=== TECH STACK ==="
[ -f package.json ] && echo "nodejs: $(grep -oP "\"name\":\s*\"\K[^\"]*" package.json 2>/dev/null || echo "detected")"
[ -f pyproject.toml ] && echo "python: $(grep "^name" pyproject.toml | head -1)"
[ -f requirements.txt ] && echo "python: requirements.txt"
[ -f go.mod ] && echo "go: $(head -1 go.mod)"
[ -f Cargo.toml ] && echo "rust: $(grep "^name" Cargo.toml | head -1)"
[ -f composer.json ] && echo "php: detected"
[ -f Gemfile ] && echo "ruby: detected"
'
```

**Almacena la salida** para la fase de evaluación.

#### 1.2 Verificaciones de Patrones de Calidad

**Ejecuta estos comandos grep dirigidos:**

```bash
bash -c '
# Security hooks
echo "=== SECURITY HOOKS ==="
if [ -d "./.claude/hooks" ]; then
  grep -l "PreToolUse" ./.claude/hooks/* 2>/dev/null || echo "❌ None found"
else
  echo "❌ No hooks directory"
fi

# MCP servers (check all locations)
echo -e "\n=== MCP SERVERS ==="
CURRENT_DIR=$(pwd)

# Check 1: Project-specific MCP in ~/.claude.json (most common)
if [ -f ~/.claude.json ] && command -v jq &> /dev/null; then
  MCP=$(jq -r --arg path "$CURRENT_DIR" ".projects[\$path].mcpServers // {} | keys[]" ~/.claude.json 2>/dev/null)
  if [ -n "$MCP" ]; then
    echo "Source: ~/.claude.json (project)"
    echo "$MCP"
  fi
fi

# Check 2: Project-level .claude/mcp.json
if [ -z "$MCP" ] && [ -f ./.claude/mcp.json ]; then
  echo "Source: .claude/mcp.json"
  if command -v jq &> /dev/null; then
    jq -r ".mcpServers // {} | keys[]" ./.claude/mcp.json 2>/dev/null
  else
    grep -oE "\"[a-zA-Z0-9_-]+\"[[:space:]]*:" ./.claude/mcp.json | sed "s/\"//g;s/://g"
  fi
fi

# Check 3: Legacy global ~/.claude/mcp.json
if [ -z "$MCP" ] && [ -f ~/.claude/mcp.json ]; then
  echo "Source: ~/.claude/mcp.json (global)"
  if command -v jq &> /dev/null; then
    jq -r ".mcpServers // {} | keys[]" ~/.claude/mcp.json 2>/dev/null
  else
    grep -oE "\"[a-zA-Z0-9_-]+\"[[:space:]]*:" ~/.claude/mcp.json | sed "s/\"//g;s/://g"
  fi
fi

[ -z "$MCP" ] && echo "❌ No MCP servers configured for this project"

# CLAUDE.md quality
echo -e "\n=== MEMORY FILE QUALITY ==="
if [ -f ./CLAUDE.md ]; then
  lines=$(wc -l < ./CLAUDE.md | tr -d " ")
  refs=$(grep -c "@" ./CLAUDE.md 2>/dev/null || echo 0)
  examples=$(grep -ci "example" ./CLAUDE.md 2>/dev/null || echo 0)
  echo "Lines: $lines"
  echo "@references: $refs"
  echo "Examples: $examples"
  [ $lines -gt 200 ] && echo "⚠️  Consider shortening (>200 lines)"
else
  echo "❌ No CLAUDE.md"
fi

# Single Source of Truth pattern
echo -e "\n=== SSOT PATTERN ==="
if [ -f ./CLAUDE.md ]; then
  grep -E "^@|/docs/|/conventions/" ./CLAUDE.md 2>/dev/null | head -5 || echo "❌ No @references found"
else
  echo "❌ No CLAUDE.md"
fi

# Documentation folders
echo -e "\n=== DOCUMENTATION ==="
for d in docs/ docs/conventions/ documentation/; do
  [ -d "$d" ] && echo "✅ $d exists"
done

# Privacy configuration
echo -e "\n=== PRIVACY CONFIGURATION ==="
if [ -f "./.claude/settings.json" ]; then
  if grep -q "\.env" ./.claude/settings.json 2>/dev/null; then
    echo "✅ .env excluded in settings"
  else
    echo "⚠️  .env NOT blocked in permissions.deny"
  fi
else
  echo "⚠️  No settings.json - .env files may be read"
fi

# Check for database MCP servers (privacy risk)
if command -v jq &> /dev/null && [ -f ~/.claude.json ]; then
  DB_MCP=$(jq -r --arg path "$CURRENT_DIR" ".projects[\$path].mcpServers // {} | keys[]" ~/.claude.json 2>/dev/null | grep -iE "postgres|neon|supabase|mysql|database" || true)
  if [ -n "$DB_MCP" ]; then
    echo "⚠️  Database MCP detected: $DB_MCP"
    echo "   → Ensure NOT connected to production data"
  fi
fi

echo "💡 Opt-out training: https://claude.ai/settings/data-privacy-controls"
'
```

**Almacena la salida** para la fase de evaluación.

#### 1.3 Opcional: Script Completo

Para un reporte JSON integral, usa el script de auditoría del repositorio:

```bash
# Download and run the official audit script
curl -sL https://raw.githubusercontent.com/FlorianBruniaux/claude-code-ultimate-guide/main/examples/scripts/audit-scan.sh | bash

# Or if you have the repo locally:
# ./examples/scripts/audit-scan.sh --json
```

### Fase 2: Evaluar y Reportar

**IMPORTANTE**: Usa las salidas del escaneo bash de la Fase 1 como tu fuente de datos principal. Solo lee archivos cuando necesites ejemplos de contenido específicos o generación de templates.

#### 2.1 Checklist de Evaluación

Para cada categoría, evalúa contra estos criterios basándote en los resultados del escaneo de la Fase 1:

**Archivos de Memoria (Sección 3.1 de la Guía)**
- [ ] Existe CLAUDE.md global con preferencias personales
- [ ] Existe CLAUDE.md de proyecto con convenciones del equipo
- [ ] Los archivos de memoria son concisos (no ensayos)
- [ ] Incluye ejemplos concretos
- [ ] Referencia documentos externos en lugar de duplicar

**Fuente Única de Verdad (Sección 3.1 de la Guía)**
- [ ] Convenciones documentadas en `/docs/conventions/` o similar
- [ ] CLAUDE.md referencia estos docs con `@path`
- [ ] Las mismas convenciones se usan entre herramientas (CodeRabbit, SonarQube, etc.)

**Estructura de Carpetas (Sección 3.2 de la Guía)**
- [ ] Carpeta `.claude/` correctamente organizada
- [ ] Gitignore apropiado (settings.local.json, CLAUDE.md local)

**Gestión de Contexto (Sección 2.2 de la Guía)**
- [ ] Conocimiento de las zonas de contexto (verde/amarillo/rojo)
- [ ] Estrategia de marcadores de cordura documentada
- [ ] Prevención de envenenamiento de contexto considerada

**Uso de Plan Mode (Sección 2.3 de la Guía)**
- [ ] Plan Mode mencionado para tareas complejas/riesgosas
- [ ] Auto Plan Mode configurado si es necesario

**Agentes (Sección 4 de la Guía)**
- [ ] Agentes personalizados para tareas especializadas repetitivas
- [ ] Los agentes tienen descripciones claras (principio de Tool SEO)
- [ ] Selección apropiada de modelo por agente (haiku/sonnet/opus)

**Skills (Sección 5 de la Guía)**
- [ ] Módulos de conocimiento reutilizable para dominios complejos
- [ ] Correctamente estructurados con frontmatter

**Commands (Sección 6 de la Guía)**
- [ ] Comandos personalizados para flujos de trabajo frecuentes
- [ ] Usan $ARGUMENTS para flexibilidad

**Hooks (Sección 7 de la Guía)**
- [ ] Hooks de seguridad (PreToolUse) para operaciones sensibles
- [ ] Hooks de auto-formateo (PostToolUse) si es necesario
- [ ] Enriquecimiento de contexto (UserPromptSubmit) si es útil

**Configuración de Privacidad (Sección 2.6 de la Guía)**
- [ ] Opt-out de entrenamiento verificado en claude.ai/settings
- [ ] `permissions.deny` bloquea `.env*`, `credentials*`, `*.pem`
- [ ] Servidores MCP de base de datos NO conectados a producción
- [ ] El equipo sabe que los datos se envían a Anthropic (5 años por defecto, 30 días con opt-out)

**Servidores MCP (Sección 8 de la Guía)**
- [ ] Serena configurado si el codebase es grande (indexación + memoria)
- [ ] Context7 configurado si se usan bibliotecas externas
- [ ] Otros MCPs relevantes para las necesidades del proyecto

**Modo de Pensamiento y Trinity (Sección 9.1 de la Guía)**
- [ ] Comprensión del modo de pensamiento (habilitado por defecto en Opus 4.6, Alt+T para alternar)
- [ ] Patrón Trinity documentado para flujos de trabajo complejos

**Integración CI/CD (Sección 9.3 de la Guía)**
- [ ] Patrón Verify Gate implementado (build → lint → test → typecheck)
- [ ] Bucle de reintentos autónomo considerado

**Mejora Continua (Sección 9.10 de la Guía)**
- [ ] Meta-reglas para arreglar el sistema, no solo el código
- [ ] Aprender de problemas repetidos

**Conciencia de Costos (Sección 2.2 de la Guía)**
- [ ] Comprensión del modelo de precios (costos de Sonnet/Opus/Haiku)
- [ ] Uso proactivo de /compact para gestionar costos
- [ ] Ser específico en consultas para reducir uso de tokens
- [ ] Seguimiento de costos via Anthropic Console

**Patrones de Migración (Sección 1.6 de la Guía)**
- [ ] Comprensión de diferencias vs Copilot/Cursor
- [ ] Flujo de trabajo híbrido definido (cuándo usar cuál herramienta)
- [ ] Transición exitosa desde herramientas de IA anteriores

**Automatización de Notas de Release (Sección 9.3 de la Guía)**
- [ ] Uso de Claude para generación de changelog
- [ ] Notas de release automatizadas en CI/CD
- [ ] Notas de release orientadas al usuario vs técnicas

**Procedimientos de Emergencia (Apéndice A.10 de la Guía)**
- [ ] Checklist de hotfix disponible para problemas de producción
- [ ] Uso de Plan Mode durante correcciones críticas
- [ ] Proceso post-mortem documentado

**Arqueología Git (Apéndice A.11 de la Guía)**
- [ ] Uso de git blame/log para comprensión de código
- [ ] Encontrar expertos de dominio via historial de git
- [ ] Comprensión de patrones de evolución de código

**Templates de Reglas (Sección 3.2 de la Guía)**
- [ ] Directorio `.claude/rules/` existe con archivos de reglas auto-cargados
- [ ] Las reglas cubren dominios relevantes (arquitectura, calidad de código, testing)
- [ ] Las reglas son concisas y accionables (no duplican contenido de CLAUDE.md)

**Sandbox y Permisos (Sección 1.4 de la Guía)**
- [ ] Comprensión de modos sandbox (contenedor Docker vs nivel de proceso nativo)
- [ ] Modos de permisos configurados apropiadamente para el proyecto
- [ ] Patrones de archivos sensibles bloqueados via `permissions.deny` (`.env*`, `*.pem`, `credentials*`)

**Comandos de Seguridad (Guía: security-hardening.md)**
- [ ] `/security-check` disponible para escaneos rápidos de configuración (~30s)
- [ ] `/security-audit` disponible para auditorías integrales (2-5min, puntuación /100)
- [ ] Conocimiento de la base de datos de amenazas (`threat-db.yaml`) para patrones de ataque conocidos

**Pipeline Plan-Validate-Execute (Guía: workflows/plan-pipeline.md)**
- [ ] Conocimiento del flujo de trabajo de pipeline para features complejas (power users)
- [ ] Comandos `/plan-start`, `/plan-validate`, `/plan-execute` instalados si aplica
- [ ] Bucle de aprendizaje ADR comprendido para acumular decisiones arquitectónicas

#### 2.2 Calcular Puntuación de Salud

**Fórmula**: `Puntuación = (puntos_obtenidos / puntos_máximos) × 100`

| Prioridad | Puntos por ✅ | Justificación del Peso |
|-----------|--------------|------------------------|
| 🔴 Alta | 3 puntos | Fundamentos, seguridad, productividad principal |
| 🟡 Media | 2 puntos | Mejores prácticas, patrones recomendados |
| 🟢 Baja | 1 punto | Pulido, optimización, nice-to-have |

**Reglas de Asignación de Prioridad**:
- 🔴 **Alta**: CLAUDE.md faltante (cualquiera), sin hooks de seguridad, sin configuración de permisos, sin conocimiento de gestión de contexto
- 🟡 **Media**: Sin agentes personalizados para tareas repetidas, configuración MCP incompleta, falta Fuente Única de Verdad, sin integración CI
- 🟢 **Baja**: Optimización de Tool SEO, skills opcionales, patrones avanzados como Trinity

#### 2.3 Generar Reporte

**Resumen Ejecutivo** (5-10 líneas):
- Puntuación de Salud: X/100 (con indicador de color)
- Top 3 Ganancias Rápidas (< 5 min cada una)
- Top 3 Brechas Importantes
- Stack tecnológico detectado

**Sección de Ganancias Rápidas**:
Lista 3-5 acciones de alto impacto que toman menos de 5 minutos:
```
⚡ Ganancia Rápida 1: [acción] → [impacto]
⚡ Ganancia Rápida 2: [acción] → [impacto]
⚡ Ganancia Rápida 3: [acción] → [impacto]
```

**Tabla de Hallazgos** (4 columnas):

| Prioridad | Elemento | Estado | Acción |
|-----------|---------|--------|--------|
| 🔴 | ... | ❌/⚠️/✅ | ... |

**Hallazgos Detallados** (expandible por elemento):
Para cada elemento ❌ o ⚠️, proporciona:
```
### [Nombre del Elemento]
**Estado Actual**: [qué existe o no]
**Por Qué Importa**: [impacto en el flujo de trabajo]
**Referencia de la Guía**: [Sección X.X](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/ultimate-guide.md#section-anchor)
```

**Búsqueda Eficiente de Referencias de la Guía**:
En lugar de leer toda la guía, usa estos rangos de líneas para extracción dirigida:

```bash
# Line numbers from reference.yaml (deep_dive keys) — verify with:
# grep "memory_files\|hooks\|mcp_servers\|context_management\|plan_mode" machine-readable/reference.yaml

# Memory Files best practices (deep_dive: memory_files)
sed -n '3054,3254p' guide/ultimate-guide.md

# Hooks section (deep_dive: hooks)
sed -n '8300,8800p' guide/ultimate-guide.md

# MCP Servers section (deep_dive: mcp_servers)
sed -n '9500,10000p' guide/ultimate-guide.md

# Context Management (deep_dive: context_management)
sed -n '1000,1500p' guide/ultimate-guide.md

# Plan Mode (deep_dive: plan_mode)
sed -n '1500,1700p' guide/ultimate-guide.md
```

**Templates Sugeridos**:
Para cada brecha de prioridad Alta/Media, proporciona un template ESPECÍFICO PARA EL STACK:
```
### Template: [Nombre del Elemento]

**Archivo**: `path/to/file`
**Stack**: [stack detectado]

**Contenido sugerido**:
\`\`\`
[contenido del template personalizado para el stack tecnológico detectado]
\`\`\`
```

### Fase 3: Esperar Validación

**CRÍTICO**: NO crees ni modifiques ningún archivo sin aprobación explícita.

Después de presentar el reporte, pregunta:

"¿Cuáles de estas sugerencias te gustaría que implemente?

Opciones:
- `all` - Implementar todos los templates
- `high` - Solo elementos de prioridad 🔴 Alta
- `1, 3, 5` - Elementos específicos por número
- `none` - Solo conservar el reporte como referencia

Por favor especifica tu elección:"

Espera la respuesta explícita del usuario antes de tomar cualquier acción.

## Formato de Salida

Estructura tu respuesta exactamente como:

1. **Resumen Ejecutivo** (puntuación de salud, ganancias rápidas, brechas, stack)
2. **Ganancias Rápidas** (3-5 acciones inmediatas)
3. **Tabla de Hallazgos** (resumen de 4 columnas)
4. **Hallazgos Detallados** (expandido por elemento)
5. **Templates Sugeridos** (específicos para el stack, listos para usar)
6. **Solicitud de Validación** (preguntar antes de implementar)
```

---

## 5. Qué Esperar

Aquí tienes un ejemplo de cómo se ve el reporte de auditoría:

### Ejemplo de Resumen Ejecutivo

```
## Resumen Ejecutivo

**Puntuación de Salud**: 45/100 🟡

**Stack Detectado**: TypeScript + Next.js + Prisma

**Ganancias Rápidas** (< 5 min cada una):
⚡ Crear CLAUDE.md de proyecto → Contexto inmediato para Claude
⚡ Agregar .claude/ a patrones de .gitignore → Prevenir commits accidentales
⚡ Habilitar Context7 MCP → Mejor documentación de bibliotecas

**Top 3 Brechas**:
1. 🔴 Sin CLAUDE.md de proyecto - Claude carece de contexto del proyecto
2. 🔴 Sin hooks de seguridad - Operaciones sensibles sin protección
3. 🟡 Sin agentes personalizados - Tareas repetitivas se hacen manualmente
```

### Ejemplo de Tabla de Hallazgos

| Prioridad | Elemento | Estado | Acción |
|-----------|---------|--------|--------|
| 🔴 Alta | CLAUDE.md de proyecto | ❌ Faltante | Crear con convenciones del stack |
| 🔴 Alta | Hooks de seguridad | ❌ Faltante | Agregar PreToolUse para secretos |
| 🟡 Media | Agentes personalizados | ❌ Faltante | Crear para revisión de código, testing |
| 🟡 Media | MCP Serena | ⚠️ Parcial | Agregar configuración de memoria |
| 🟢 Baja | Tool SEO | ⚠️ Parcial | Mejorar descripciones de agentes |

---

## 6. Entender los Resultados

### Glosario

| Término | Definición |
|---------|------------|
| **Memory Files** | Archivos CLAUDE.md que proporcionan contexto persistente a Claude entre sesiones |
| **Single Source of Truth** | Patrón donde las convenciones se documentan una vez y se referencian en todas partes |
| **Tool SEO** | Escribir descripciones de agentes/comandos para que Claude seleccione la herramienta correcta automáticamente |
| **MCP Servers** | Model Context Protocol - herramientas externas que extienden las capacidades de Claude. Configuración almacenada en `~/.claude.json` por proyecto, o `.claude/mcp.json` a nivel de proyecto |
| **Serena** | Servidor MCP para indexación de codebase y persistencia de memoria de sesión |
| **Context7** | Servidor MCP para búsqueda de documentación oficial de bibliotecas |
| **Hooks** | Scripts que se ejecutan automáticamente en eventos de Claude (PreToolUse, PostToolUse, etc.) |
| **PreToolUse** | Hook que se ejecuta ANTES de que Claude ejecute una herramienta - ideal para verificaciones de seguridad |
| **PostToolUse** | Hook que se ejecuta DESPUÉS de que Claude ejecute una herramienta - ideal para formateo |
| **Plan Mode** | Modo de exploración de solo lectura para análisis seguro antes de hacer cambios |
| **Thinking Mode** | Pensamiento extendido (Opus 4.6: ACTIVADO por defecto). Alternar con Alt+T, configurar en /config |
| **Trinity Pattern** | Combinar Plan Mode + Extended Thinking + MCP para tareas complejas |
| **Verify Gate** | Patrón CI/CD: build → lint → test → typecheck antes de merge |
| **Context Zones** | < 70% óptimo, 75% activación auto-compact, 85% handoff recomendado, 95% handoff forzado |
| **Data Retention** | Anthropic almacena conversaciones: 5 años (predeterminado), 30 días (opt-out), 0 días (Enterprise ZDR) |
| **permissions.deny** | Configuración para bloquear que Claude lea archivos sensibles como `.env`, credenciales |
| **Rules** | Archivos `.claude/rules/*.md` auto-cargados que proporcionan instrucciones contextuales en cada sesión |
| **Permission Modes** | Niveles de confianza para el acceso de herramientas de Claude: denegar por defecto, allowlist, o preguntar al usar |
| **Sandbox** | Aislamiento a nivel de OS (contenedor Docker o nivel de proceso nativo). Alternar con `/sandbox` |
| **Plugins** | Extensiones de la comunidad instalables via `/install-plugin owner/repo` |

### Niveles de Prioridad Explicados

| Nivel | Significado | Ejemplos |
|-------|-------------|----------|
| 🔴 **Alta** | Fundamentos faltantes, riesgos de seguridad, pérdida importante de productividad | Sin CLAUDE.md, sin hooks de seguridad |
| 🟡 **Media** | Mejores prácticas recomendadas, mejoras significativas | Sin agentes, MCP incompleto |
| 🟢 **Baja** | Optimizaciones nice-to-have, pulido | Tool SEO, patrones avanzados |

### Íconos de Estado

| Ícono | Significado |
|-------|-------------|
| ✅ | Bien - cumple con las mejores prácticas |
| ⚠️ | Parcial - existe pero necesita mejora |
| ❌ | Faltante - no existe o está roto |

---

## 7. Problemas Comunes

### "Claude no encontró mis archivos"

**Causa**: Directorio de trabajo incorrecto o diferencias de rutas por plataforma.

**Solución**:
- Asegúrate de ejecutar `claude` desde la raíz de tu proyecto
- En Windows, las rutas usan `%USERPROFILE%\.claude\` no `~/.claude/`

### "La puntuación de salud parece incorrecta"

**Causa**: La fórmula ponderada puede no coincidir con tus prioridades.

**Solución**: Enfócate en los hallazgos específicos en lugar de la puntuación. La puntuación es indicativa, no absoluta.

### "Los templates no coinciden con mi stack"

**Causa**: La detección de stack falló o el proyecto usa una configuración poco común.

**Solución**: Dile a Claude tu stack explícitamente: "Mi proyecto usa [X]. Regenera los templates para este stack."

### "Demasiadas recomendaciones"

**Causa**: Primera auditoría en un proyecto sin configuración de Claude Code.

**Solución**:
1. Comienza solo con las Ganancias Rápidas
2. Implementa los elementos de prioridad Alta primero
3. Agrega elementos Media/Baja incrementalmente

### "Claude hizo cambios sin preguntar"

**Causa**: Esto no debería pasar si usas el prompt correctamente.

**Solución**:
- Asegúrate de haber copiado todo el prompt incluyendo la Fase 3
- Usa Plan Mode (`Shift+Tab` dos veces) para seguridad extra
- Reporta esto como un bug si persiste

---

## 8. Recursos Relacionados

- [The Ultimate Claude Code Guide](../guide/ultimate-guide.md) - Referencia completa
- [Arquitectura e Internos](../guide/architecture.md) - Cómo funciona Claude Code
- [Cheatsheet](../guide/cheatsheet.md) - Referencia rápida diaria
- [Documentación Oficial de Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Documentación de Anthropic

---

*Última actualización: Marzo 2026 | Versión 3.0 - Actualizado para la guía v3.32.2 (Opus 4.6, nuevas categorías de checklist, glosario, zonas de contexto)*
