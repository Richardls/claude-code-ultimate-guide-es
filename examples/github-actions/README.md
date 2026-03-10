---
title: "Workflows de GitHub Actions para Claude Code"
description: "Workflows de CI/CD listos para usar que integran Claude Code en GitHub Actions"
tags: [ci-cd, devops, template, workflows]
---

# Workflows de GitHub Actions para Claude Code

Workflows de GitHub Actions listos para usar que integran Claude Code en tu pipeline de CI/CD.

## Prerrequisitos

1. **Instala la Claude GitHub App** en tu organización/repositorio (requerido para que Actions comente en PRs/issues)
2. **Agrega el Secreto de API Key**: En tu repositorio, ve a Settings → Secrets and variables → Actions → New repository secret
   - Nombre: `ANTHROPIC_API_KEY`
   - Valor: Tu API key de Anthropic desde [console.anthropic.com](https://console.anthropic.com)
3. **Copia los Workflows**: Coloca estos archivos `.yml` en el directorio `.github/workflows/`
4. **Prueba**: Abre un PR o issue de prueba para verlos en acción

## Workflows Disponibles

### 1. Revisión de Código — Basada en Prompt (`claude-code-review.yml`) ⭐ Recomendado

**Patrón robusto** con prompt externalizado, protocolo anti-alucinación y disparador bajo demanda `/claude-review`.

La lógica de revisión vive en `.github/prompts/code-review.md`, así puedes iterar sobre los criterios sin tocar el YAML del workflow. El prompt impone un paso de verificación antes de cada hallazgo — Claude debe confirmar un problema con `Read`/`Grep` antes de reportarlo.

**Características:**
- Se activa al abrir/sincronizar/marcar como listo un PR **y** con el comentario `/claude-review`
- Prompt externalizado: edita `code-review.md` para ajustar los criterios a tu stack
- Protocolo anti-alucinación: no inventa números de línea ni afirmaciones sin verificar
- Salida estructurada: tabla `🔴 DEBE CORREGIRSE` / `🟡 DEBERÍA CORREGIRSE` / `🟢 PUEDE OMITIRSE` + comentarios en línea
- `allowed_tools` de solo lectura (sin acceso de escritura al repositorio)
- Soporte de token OAuth (no necesitas API key si la Claude GitHub App está instalada)

**Configuración:**
```bash
# Copia ambos archivos a tu repositorio
cp examples/github-actions/claude-code-review.yml .github/workflows/
mkdir -p .github/prompts
cp examples/github-actions/prompts/code-review.md .github/prompts/

# Agrega el secreto: CLAUDE_CODE_OAUTH_TOKEN (o ANTHROPIC_API_KEY)
# Instala la Claude GitHub App: https://github.com/apps/claude
```

**Personalización:**
Edita `.github/prompts/code-review.md` para agregar las convenciones de tu stack:
```markdown
## Stack Context
- TypeScript strict mode, no `any`
- React Server Components — no `useEffect` for data fetching
- All DB writes must go through the repository layer
- New API routes require integration tests
```

---

### 2. Revisión Automática de PR (`claude-pr-auto-review.yml`)

**Versión mejorada** con criterios de revisión exhaustivos y filtrado inteligente.

Crea una revisión estructurada con comentarios en línea tan pronto como un PR se abre o actualiza.

**Características:**
- Revisión automática de código al abrir/actualizar un PR
- 8 áreas de enfoque: Correctitud, Seguridad, Rendimiento, Legibilidad, Mantenibilidad, Testing, Buenas Prácticas, Cambios que Rompen Compatibilidad
- Feedback basado en prioridad: 🔴 Crítico, 🟡 Importante, 🟢 Sugerencia, 💡 Tip
- Filtrado inteligente de archivos (omite artefactos de build, archivos lock)
- Omite PRs en borrador para ahorrar costos
- Revisión resumida con evaluación de riesgo
- Manejo de errores y notificaciones de respaldo
- Comentarios en línea en líneas específicas

**Uso:**
```bash
# Copia el archivo del workflow
cp examples/github-actions/claude-pr-auto-review.yml .github/workflows/

# Abre un PR - Claude lo revisará automáticamente
```

**Personalización:**
Agrega contexto específico del proyecto descomentando la sección `append_system_prompt`:
```yaml
append_system_prompt: |
  Project conventions:
  - Use TypeScript strict mode
  - Follow functional programming patterns
  - All functions must have JSDoc comments
  - Test coverage must be >80%
```

---

### 2. Revisión de Seguridad (`claude-security-review.yml`)

Ejecuta un escaneo enfocado en seguridad y comenta los hallazgos directamente en el PR.

**Características:**
- Análisis enfocado en seguridad en cada PR
- Identifica vulnerabilidades potenciales
- Consideraciones del OWASP Top 10
- Publica hallazgos como comentarios en el PR

**Configuración:**
```yaml
# Parámetros opcionales en el archivo del workflow:
exclude-directories: "docs,examples"    # Omitir ciertos directorios
claudecode-timeout: "20"                # Timeout en minutos
claude-model: "claude-3-5-sonnet-20240620"  # Modelo a usar
```

**Uso:**
```bash
# Copia el archivo del workflow
cp examples/github-actions/claude-security-review.yml .github/workflows/

# Cada PR será escaneado automáticamente en busca de problemas de seguridad
```

---

### 3. Triaje de Issues (`claude-issue-triage.yml`)

Cuando se abre un nuevo issue, Claude propone etiquetas/severidad y publica un comentario de triaje ordenado.

**Características:**
- Clasificación automática de issues
- Sugerencias de etiquetas
- Evaluación de severidad (baja, media, alta, crítica)
- Detección de duplicados
- Comentario de triaje en Markdown

**Auto-aplicar Etiquetas (Opcional):**
Para aplicar automáticamente las etiquetas sugeridas, edita el archivo del workflow y cambia:
```yaml
- name: Apply labels (optional)
  if: ${{ false }}  # Cambia a true para auto-aplicar etiquetas
```

**Uso:**
```bash
# Copia el archivo del workflow
cp examples/github-actions/claude-issue-triage.yml .github/workflows/

# Abre un nuevo issue - Claude lo triará automáticamente
```

---

---

## Configuración de Revisión Multi-Modelo

Ejecutar Claude junto con otros revisores automatizados (Gemini, Greptile, CodeRabbit) detecta problemas que cualquier modelo individual pasa por alto. El patrón: cada servicio revisa independientemente, luego Claude sintetiza el consenso.

**¿Por qué multi-modelo?**
Cada modelo tiene puntos ciegos. Los hallazgos señalados por 2+ revisores independientes son de alta señal; las detecciones únicas de cada modelo agregan cobertura que de otra forma pasarías por alto.

### Stack recomendado ($30/mes fijo)

| Servicio | Costo | Fortaleza |
|----------|-------|-----------|
| **Claude Code Review** (este workflow) | Incluido en el plan de Anthropic | Razonamiento profundo, consciente del codebase |
| **Gemini Code Assist** | $0 (incluido en Google Workspace) | LLM independiente, datos de entrenamiento diferentes |
| **Greptile** | ~$30/mes fijo | Contexto entre archivos, grafos de dependencias |

**Alternativa**: CodeRabbit Pro ($15/dev/mes) agrega Q&A interactivo y diagramas de secuencia.

### Configuración

**Paso 1: Instalar Gemini Code Assist**

1. GitHub Marketplace → busca "Gemini Code Assist"
2. Instala y autoriza en tu repositorio
3. Gemini revisará automáticamente los nuevos PRs (publica como `gemini-code-assist[bot]`)
4. Configuración opcional vía `.gemini/config.yaml`:
   ```yaml
   code_review:
     comment_severity_threshold: MEDIUM
     max_comments_per_review: 20
   ```

**Paso 2: Instalar Greptile**

1. [greptile.com](https://greptile.com) → conecta tu cuenta de GitHub
2. Selecciona tu repositorio — Greptile indexa el codebase (~5 min)
3. Configura en el dashboard: ramas objetivo, rutas de enfoque
4. Las revisiones se publican como comentarios de `greptile[bot]` en los PRs

**Paso 3: Habilitar el trabajo de síntesis**

En `claude-code-review.yml`, elimina `false &&` de la condición del trabajo de síntesis:

```yaml
# Antes (deshabilitado):
if: |
  false &&
  (github.event_name == 'pull_request' ...

# Después (habilitado):
if: |
  (github.event_name == 'pull_request' ...
```

**Paso 4: Configurar CodeRabbit (opcional)**

Copia `.coderabbit.yaml` de este directorio a la raíz de tu repositorio. Edita `path_instructions` para que coincida con tu stack.

### Cómo funciona la síntesis

El trabajo `multi-reviewer-synthesis` en `claude-code-review.yml`:

1. Espera 5 minutos después de la revisión de Claude (los bots externos publican en 2-3 min)
2. Recopila todas las revisiones y comentarios vía la API de GitHub
3. Se omite silenciosamente si menos de 2 revisores han publicado
4. Claude identifica consenso (mismo hallazgo señalado por 2+ revisores) vs. detecciones únicas
5. Publica un comentario de síntesis estructurado en el PR

### Archivos en este directorio

```
examples/github-actions/
├── README.md                      # Este archivo
├── claude-code-review.yml         # Revisión principal + trabajo de síntesis opcional
├── .coderabbit.yaml               # Configuración de CodeRabbit (copiar a la raíz del repo)
├── claude-pr-auto-review.yml      # Auto-revisión con prompt en línea (alternativa)
├── claude-security-review.yml     # Escaneo enfocado en seguridad
├── claude-issue-triage.yml        # Workflow de triaje de issues
└── prompts/
    └── code-review.md             # Prompt de revisión externalizado (copiar a .github/prompts/)
```

---

## Personalización

### Selección de Modelo
Establece `CLAUDE_MODEL` o el parámetro `claude-model` en los workflows:
```yaml
env:
  CLAUDE_MODEL: claude-3-5-sonnet-20240620
```

### Permisos
Cada workflow declara los permisos mínimos requeridos:
- `pull-requests: write` para revisiones de PR
- `issues: write` para triaje de issues
- `contents: read` para leer el contenido del repositorio

Ajusta solo si tu organización requiere políticas más estrictas.

### Filtrado de Alcance
Usa filtros `paths:` para limitar cuándo se ejecutan los workflows:
```yaml
on:
  pull_request:
    paths:
      - 'src/**'
      - '!docs/**'
```

## Solución de Problemas

**No aparecen comentarios en los PRs:**
- Verifica que la Claude GitHub App esté instalada
- Revisa que el workflow tenga permiso `pull-requests: write`

**403 al aplicar etiquetas:**
- Asegúrate de que el job tenga permiso `issues: write`
- Verifica que `GITHUB_TOKEN` tenga acceso a este repositorio

**Errores de API de Anthropic:**
- Confirma que `ANTHROPIC_API_KEY` esté configurado a nivel de repositorio
- Revisa que la clave no haya expirado

**Errores de sintaxis YAML:**
- Valida el espaciado: dos espacios por nivel de anidación, sin tabs
- Usa un validador YAML: [yamllint.com](https://www.yamllint.com/)

## Uso Avanzado

### Combinando Workflows
Ejecuta múltiples workflows juntos para automatización integral:
- Revisión de PR + Revisión de Seguridad en cada PR
- Triaje de Issues + Auto-etiquetado para nuevos issues

### Prompts Personalizados
Edita la sección `direct_prompt` en los workflows para personalizar el enfoque de Claude:
```yaml
direct_prompt: |
  Review this PR focusing on:
  1. TypeScript type safety
  2. React performance patterns
  3. Accessibility compliance
  4. Test coverage
```

### Integración con Otras Actions
Combina con workflows existentes:
```yaml
jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - name: Run tests
        run: npm test

  claude-review:
    needs: tests  # Ejecutar después de que pasen los tests
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@main
        # ...
```

## Consideraciones de Costo

Estos workflows consumen créditos de API de Anthropic:
- **Revisión de PR**: ~$0.10-$0.50 por revisión (dependiendo del tamaño del diff)
- **Revisión de Seguridad**: ~$0.20-$0.80 por escaneo
- **Triaje de Issues**: ~$0.05-$0.20 por issue

**Tips para reducir costos:**
- Usa filtros `paths:` para omitir cambios en docs/configuración
- Establece condiciones: `if: github.event.pull_request.draft == false`
- Revisa los logs y ajusta la selección de modelo

## Ejemplos en Este Directorio

```
examples/github-actions/
├── README.md                        # Este archivo
├── claude-code-review.yml           # Revisión basada en prompt + trabajo de síntesis opcional
├── .coderabbit.yaml                 # Configuración de CodeRabbit (copiar a la raíz del repo)
├── claude-pr-auto-review.yml        # Auto-revisión con prompt en línea (alternativa)
├── claude-security-review.yml       # Workflow de escaneo de seguridad
├── claude-issue-triage.yml          # Workflow de triaje de issues
└── prompts/
    └── code-review.md               # Prompt de revisión externalizado (copiar a .github/prompts/)
```

## Recursos

- [Documentación de Claude Code](https://claude.ai/code)
- [Documentación de GitHub Actions](https://docs.github.com/en/actions)
- [Documentación de API de Anthropic](https://docs.anthropic.com/)
- [Claude GitHub App](https://github.com/apps/claude)

## Licencia

Estos workflows se proporcionan como ejemplos. Adáptalos a tus necesidades.
