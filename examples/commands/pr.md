---
name: pr
description: "Analizar cambios, detectar problemas de alcance y crear un PR bien estructurado"
---

# Crear Pull Request

Analiza cambios, detecta problemas de alcance y crea un PR bien estructurado siguiendo las convenciones del proyecto.

## Proceso

1. **Analizar Cambios**: Calcula el puntaje de complejidad a partir de archivos, commits y directorios
2. **Detectar Problemas de Alcance**: Advierte si el PR es muy grande o mezcla cambios no relacionados
3. **Sugerir División**: Si es necesario, agrupa commits por alcance y propone PRs separados
4. **Recopilar Info**: Pregunta por tipo, rama destino, estado de borrador, etiquetas
5. **Generar Contenido**: Crea TLDR + descripción + checklist
6. **Crear PR**: Ejecuta `gh pr create` con formato apropiado
7. **Recordar Seguimiento**: Muestra checklist post-PR (SonarQube, Claude Review)

## Puntaje de Complejidad

Calcula la complejidad del PR para detectar si se necesita dividir:

| Criterio | Peso | Descripción |
|----------|------|-------------|
| Archivos de código | x2 | `*.ts, *.tsx` (excluyendo tests) |
| Archivos de test | x0.5 | `*.test.ts, *.spec.ts` |
| Archivos de config | x1 | `*.json, *.yml, *.md` |
| Directorios | x3 | Directorios `src/*` distintos |
| Commits | x1 | Número de commits |

**Umbrales**: 0-15 ✅ Normal | 16-25 ⚠️ Grande | 26+ 🔴 Se recomienda dividir

## Coherencia del Alcance

| Patrón | Veredicto |
|--------|-----------|
| Alcance único | ✅ OK |
| Alcances relacionados (sessions + calendar) | ✅ OK |
| Alcances no relacionados (payments + auth) | 🔴 Dividir |
| feat + fix mismo alcance | ✅ OK |
| feat + fix alcances diferentes | 🔴 Dividir |

## Formato de Sugerencia de División

Cuando se recomienda dividir, mostrar:

```
🔴 Alcance demasiado grande (puntaje: 32)

Commits por alcance:
├── payments (5 commits, 8 archivos)
│   ├── feat(payments): add Stripe checkout
│   └── fix(payments): handle currency
│
└── notifications (3 commits, 6 archivos)
    └── feat(notifications): add email templates

💡 Sugerencia:
1. PR #1: feature/payments-stripe → Commits payments
2. PR #2: feature/notifications → Commits notifications

Opciones:
[A] Continuar con un solo PR (no recomendado)
[B] Dividir (semi-auto - comandos git proporcionados)
[C] Ver detalle de archivos
```

**División semi-auto** proporciona comandos para copiar y pegar:
```bash
git checkout develop
git checkout -b feature/payments-stripe
git cherry-pick abc1234 def5678
git push -u origin feature/payments-stripe
```

## Preguntas a Realizar

1. **Tipo**: feature | fix | tech | docs | security
2. **Rama Destino**: Mostrar ramas recientes (develop, main, otras)
3. **Borrador**: Sí (WIP) | No (listo para revisión)
4. **Etiquetas**: Basadas en tipo + opcionales (breaking-change, security)

## Formato del Título del PR

```
<type>(<scope>): <description>
```

Ejemplos:
- `feat(payments): add Stripe checkout integration`
- `fix(sessions): resolve timezone calculation bug`

## Plantilla del Cuerpo del PR

```markdown
## TLDR
<!-- 2 líneas máximo - Resumen ejecutivo -->

---

## Type
{Feature | Fix | Tech | Docs | Security}

## Description
{Contexto y cambios}

## Technical Changes
{Lista de principales modificaciones}

## Tests
- [ ] Tests unitarios agregados/pasando
- [ ] Pruebas manuales completadas

## Checklist
- [ ] El código sigue las convenciones
- [ ] No quedaron console.log
- [ ] Types OK (`pnpm typecheck`)

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>
```

## Etiquetas Disponibles

| Etiqueta | Color | Cuándo Usarla |
|----------|-------|---------------|
| `feature` | 🟢 | Nueva funcionalidad |
| `fix` | 🔴 | Corrección de bug |
| `tech` | 🔵 | Refactorización, deuda técnica |
| `docs` | 📘 | Solo documentación |
| `security` | 🟣 | Corrección de seguridad |
| `breaking-change` | ⚫ | Cambios que rompen compatibilidad |
| `WIP` | 🟡 | Trabajo en progreso (borrador) |

## Comandos a Ejecutar

```bash
# 1. Get base branch (usually develop)
BASE_BRANCH="develop"

# 2. Calculate complexity score
CODE=$(git diff --name-only $BASE_BRANCH..HEAD | grep -E '\.(ts|tsx)$' | grep -v test | wc -l)
TESTS=$(git diff --name-only $BASE_BRANCH..HEAD | grep -E '\.test\.|\.spec\.' | wc -l)
DIRS=$(git diff --name-only $BASE_BRANCH..HEAD | cut -d'/' -f1-2 | sort -u | wc -l)
COMMITS=$(git rev-list --count $BASE_BRANCH..HEAD)
SCORE=$((CODE * 2 + TESTS / 2 + DIRS * 3 + COMMITS))

# 3. Get scopes from commits
git log --oneline $BASE_BRANCH..HEAD --format="%s" | sed -n 's/^\w*(\([^)]*\)).*/\1/p' | sort | uniq -c

# 4. Recent branches for selection
git branch --sort=-committerdate --format='%(refname:short)' | head -5

# 5. Create PR
gh pr create \
  --title "<type>(<scope>): <description>" \
  --body "$BODY" \
  --base $BASE_BRANCH \
  --label "<label>" \
  --draft  # if WIP
```

## Salida Post-PR

Después de la creación del PR, SIEMPRE mostrar:

```
✅ PR creado: https://github.com/org/repo/pull/XXX

📋 Próximos pasos automáticos:
   • SonarQube analizará la calidad del código (bugs, vulnerabilidades, code smells)
   • Claude Code Review proporcionará feedback de IA sobre tu PR

⏳ Recuerda monitorear estos análisis en los próximos minutos.
   Si se detectan problemas, corrígelos antes de solicitar una revisión humana.
```

## Casos Límite

| Situación | Comportamiento |
|-----------|----------------|
| Sin scope en commits | Analizar por directorios |
| Commits no convencionales | Advertir + preguntar tipo manualmente |
| Sin commits (igual que base) | Error: "Sin cambios" |
| Un solo commit | Usar mensaje del commit como título |
| Merge commits | Ignorar (`--no-merges`) |

## Uso

```
/pr
/pr --base main
/pr --draft
```

Objetivo: $ARGUMENTS (opcional: --base, --draft)
