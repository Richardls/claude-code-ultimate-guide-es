# Evaluación: "Claude Code built-in git worktree support" - LinkedIn Guillaume Moigneu

**Fecha de evaluación**: 2026-02-22
**Evaluador**: Claude Code (auto)
**Recurso**: Post de LinkedIn de Guillaume Moigneu

---

## Metadatos

| Campo | Valor |
|-------|-------|
| **Fuente** | Post de LinkedIn de Guillaume Moigneu, 2026-02-22 |
| **Autor** | Guillaume Moigneu — Solution Architecture/Advocacy @ Upsun, tech speaker |
| **Autoridad** | Practicante (no Anthropic) — Solution Architect con expertise en despliegue |
| **Categoría** | Productivity - Worktrees + Subagents |
| **Artículo vinculado** | https://lnkd.in/gCicQRHP (artículo personal sobre worktrees) |
| **Relación** | Complemento a [2026-02-22-boris-cherny-worktree-tips-reddit.md](./2026-02-22-boris-cherny-worktree-tips-reddit.md) |

---

## Resumen del Contenido

- **Subagent + worktree combinados**: Claude puede crear worktrees para sus propios subagentes — migraciones paralelas masivas sin conflictos de escritura
- **`isolation: worktree` declarativo** (v2.1.50): En las definiciones de agentes, ya no es necesario especificarlo en cada llamada
- **Hooks `WorktreeCreate`/`WorktreeRemove`**: Setup/teardown personalizado de VCS → **SCM no-git soportado** (Perforce, SVN, etc.)
- **Disponible en**: CLI (`--worktree`), app Desktop, IDE — no solo CLI
- **Artículo detallado**: Su propio artículo sobre worktrees (lnkd.in/gCicQRHP)

---

## Clarificación de Versiones

Guillaume atribuye todo a v2.1.50 — es ligeramente inexacto:

| Feature | Versión real |
|---------|-------------|
| Flag CLI `--worktree` / `-w` | **v2.1.49** (2026-02-20) |
| `isolation: "worktree"` para subagents | **v2.1.49** (2026-02-20) |
| Hooks `WorktreeCreate`/`WorktreeRemove` | **v2.1.50** (2026-02-21) |
| `isolation: worktree` declarativo en agent defs | **v2.1.50** (2026-02-21) |
| Soporte Desktop + IDE | **v2.1.50** (confirmado) |

---

## Puntuación de Relevancia

**Puntuación: 3/5** (complemento — no justifica integración independiente)

**Justificación**: El post no aporta contenido standalone suficiente para una sección dedicada. Su valor está en los **deltas** respecto a la evaluación principal:
1. Hooks `WorktreeCreate`/`WorktreeRemove` → SCM no-git (no cubierto en otro lugar)
2. `isolation: worktree` declarativo en agent defs (precisión v2.1.50 faltante)
3. Confirmación Desktop + IDE (vs solo CLI en la otra evaluación)
4. Artículo externo a referenciar

---

## Delta vs Evaluación Principal (Boris Cherny Reddit)

| Aspecto | Reddit/Tweet | LinkedIn Guillaume | En la guía |
|---------|-------------|-------------------|------------|
| `--worktree` CLI | ✅ | ✅ | ❌ guía principal |
| Subagents + worktrees | Mencionado | **Detallado (migraciones paralelas)** | ❌ |
| Hooks `WorktreeCreate`/`WorktreeRemove` | ❌ | **✅ SCM no-git** | ❌ |
| `isolation: worktree` declarativo | ❌ | **✅** | ❌ |
| Desktop + IDE (no solo CLI) | ❌ | **✅** | ❌ |
| Artículo de referencia externo | ❌ | **✅** | ❌ |

---

## Integración Recomendada

**Complementa la integración definida en la evaluación principal.** Agregar en la misma sección `guide/ultimate-guide.md:13408`:

```markdown
#### Subagents + Worktree Isolation

Claude can spin up worktrees for its own subagents. Declare isolation directly in agent definitions:

```yaml
# .claude/agents/migration-agent.md
---
isolation: worktree   # Each invocation gets its own worktree (v2.1.50+)
background: true
---
```

This enables write-safe parallel migrations: 4 agents refactoring different modules,
no merge conflicts because each works in its own copy.
```

**También**: Agregar una nota sobre los hooks `WorktreeCreate`/`WorktreeRemove` en la sección hooks de la guía (caso de uso SCM no-git).

---

## Verificación de Hechos

| Afirmación | Verificada | Fuente |
|-----------|-----------|--------|
| Hooks `WorktreeCreate`/`WorktreeRemove` en v2.1.50 | ✅ | `guide/claude-code-releases.md` línea 30-31 |
| `isolation: worktree` declarativo en v2.1.50 | ✅ | `guide/claude-code-releases.md` línea 32 |
| `--worktree` en v2.1.49 (no v2.1.50) | ✅ | `guide/claude-code-releases.md` línea 53 |
| Soporte Desktop + IDE | ✅ (implícito) | Notas de v2.1.50 |
| SCM no-git vía hooks | ✅ | Eventos de hook `WorktreeCreate`/`WorktreeRemove` |
| Artículo de Guillaume: lnkd.in/gCicQRHP | ⚠️ | URL acortada de LinkedIn — no verificado directamente |

---

## Decisión Final

- **Puntuación final**: 3/5
- **Acción**: **Integrar como complemento** — sin sección separada, enriquece la integración de la evaluación principal
- **Nuevos elementos a agregar a la guía**:
  1. `isolation: worktree` declarativo en agent defs (ejemplo YAML)
  2. Hooks `WorktreeCreate`/`WorktreeRemove` → sección hooks
  3. Mención de soporte Desktop + IDE
  4. Artículo de Guillaume como referencia externa
