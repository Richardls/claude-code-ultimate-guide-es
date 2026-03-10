---
title: "Plantilla de Optimización de Tokens RTK"
description: "Configuración de CLAUDE.md para minimizar el consumo de tokens con el proxy CLI de RTK"
tags: [claude-md, template, performance]
---

# Optimización de Tokens RTK

**Contexto**: Uso de RTK (Rust Token Killer) para minimizar el consumo de tokens en las salidas de comandos.

## Comandos a Optimizar

Siempre usa el wrapper RTK para estos comandos de alta verbosidad:

### Operaciones Git (92.3% de reducción promedio)
- `rtk git log` en lugar de `git log`
- `rtk git status` en lugar de `git status`
- `rtk git diff` en lugar de `git diff`

### Operaciones de Archivos (69.4% de reducción promedio)
- `rtk find "*.md" .` en lugar de `find . -name "*.md"`
- `rtk read <file>` en lugar de `cat <file>` (para archivos grandes >10K líneas)
- `rtk ls .` en lugar de `ls -la`
- `rtk grep "pattern"` en lugar de `grep -r "pattern"`

### Stack JS/TS (70-90% de reducción)
- `rtk vitest run` en lugar de `pnpm test`
- `rtk pnpm list` en lugar de `pnpm list`
- `rtk pnpm outdated` en lugar de `pnpm outdated`
- `rtk prisma migrate status` en lugar de `pnpm prisma migrate status`

### Toolchain de Rust (80-90% de reducción)
- `rtk cargo test` en lugar de `cargo test`
- `rtk cargo build` en lugar de `cargo build`
- `rtk cargo clippy` en lugar de `cargo clippy`

### Python (90% de reducción)
- `rtk python pytest` en lugar de `pytest`

### Go (90% de reducción)
- `rtk go test` en lugar de `go test`

### GitHub CLI (79-87% de reducción)
- `rtk gh pr view <num>` en lugar de `gh pr view <num>`
- `rtk gh pr checks <num>` en lugar de `gh pr checks <num>`

## Objetivo de Ahorro de Tokens

**Línea base**: ~150K tokens por sesión de 30 min
**Con RTK**: ~45K tokens (70% de reducción)

## Instalación

```bash
# Homebrew (macOS/Linux)
brew install rtk-ai/tap/rtk

# Cargo (all platforms)
cargo install rtk

# Hook-first install
rtk init
```

## Verificación

Comprueba la disponibilidad de RTK:
```bash
rtk --version  # Should show: rtk 0.16.0+
```

## Cuándo NO usar RTK

- Exploración rápida (1-2 comandos): la sobrecarga no lo justifica
- Si ya usas herramientas como Grep/Read (las herramientas nativas de Claude están optimizadas)
- Salidas pequeñas (<100 caracteres): ganancia mínima

## Automatización

Usa RTK automáticamente mediante un hook (consulta `.claude/hooks/bash/rtk-wrapper.sh`) o `rtk init` para configuración basada en hooks.
