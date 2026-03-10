---
name: rtk-optimizer
description: Optimiza salidas de comandos con RTK (Rust Token Killer) para reducción del 70% de tokens
version: 1.0.0
tags: [optimization, tokens, efficiency, git]
---

# Skill RTK Optimizer

**Propósito**: Sugerir automáticamente wrappers de RTK para comandos de alta verbosidad para reducir el consumo de tokens.

## Cómo Funciona

1. **Detectar comandos de alta verbosidad** en las solicitudes del usuario
2. **Sugerir wrapper de RTK** si es aplicable
3. **Ejecutar con RTK** cuando el usuario confirme
4. **Rastrear ahorros** durante la sesión

## Comandos Soportados

### Git (>70% de reducción)
- `git log` → `rtk git log` (92.3% de reducción)
- `git status` → `rtk git status` (76.0% de reducción)
- `find` → `rtk find` (76.3% de reducción)

### Valor Medio (50-70% de reducción)
- `git diff` → `rtk git diff` (55.9% de reducción)
- `cat <large-file>` → `rtk read <file>` (62.5% de reducción)

### Stack JS/TS (70-90% de reducción)
- `pnpm list` → `rtk pnpm list` (82% de reducción)
- `pnpm test` / `vitest run` → `rtk vitest run` (90% de reducción)

### Toolchain de Rust (80-90% de reducción)
- `cargo test` → `rtk cargo test` (90% de reducción)
- `cargo build` → `rtk cargo build` (80% de reducción)
- `cargo clippy` → `rtk cargo clippy` (80% de reducción)

### Python y Go (90% de reducción)
- `pytest` → `rtk python pytest` (90% de reducción)
- `go test` → `rtk go test` (90% de reducción)

### GitHub CLI (79-87% de reducción)
- `gh pr view` → `rtk gh pr view` (87% de reducción)
- `gh pr checks` → `rtk gh pr checks` (79% de reducción)

### Operaciones de Archivo
- `ls` → `rtk ls` (salida condensada)
- `grep` → `rtk grep` (salida filtrada)

## Ejemplos de Activación

**Usuario**: "Muéstrame el historial de git"
**Skill**: Detecta `git log` → Sugiere `rtk git log` → Explica 92.3% de ahorro de tokens

**Usuario**: "Encuentra todos los archivos markdown"
**Skill**: Detecta `find` → Sugiere `rtk find "*.md" .` → Explica 76.3% de ahorro

## Verificación de Instalación

Antes del primer uso, verifica que RTK esté instalado:
```bash
rtk --version  # Debería mostrar: rtk 0.16.0+
```

Si no está instalado:
```bash
# Homebrew (macOS/Linux)
brew install rtk-ai/tap/rtk

# Cargo (todas las plataformas)
cargo install rtk
```

## Patrón de Uso

```markdown
# Cuando el usuario solicita un comando de alta verbosidad:

1. Reconocer la solicitud
2. Sugerir optimización con RTK:
   "Usaré `rtk git log` para reducir el uso de tokens en ~92%"
3. Ejecutar el comando con RTK
4. Rastrear ahorros (opcional):
   "Se ahorraron ~13K tokens (base: 14K, RTK: 1K)"
```

## Seguimiento de Sesión

Opcional: Rastrea ahorros acumulados durante la sesión:

```bash
# Al final de la sesión
rtk gain  # Muestra el ahorro total de tokens de la sesión (respaldado por SQLite)
```

## Casos Límite

- **Salidas pequeñas** (<100 caracteres): Omitir RTK (la sobrecarga no vale la pena)
- **Ya usando herramientas de Claude**: Las herramientas Grep/Read ya están optimizadas
- **Múltiples comandos**: Envolver con RTK una vez, no por comando

## Configuración

Habilitar vía CLAUDE.md:
```markdown
## Token Optimization

Use RTK (Rust Token Killer) for high-verbosity commands:
- git operations (log, status, diff)
- package managers (pnpm, npm)
- build tools (cargo, go)
- test frameworks (vitest, pytest)
- file finding and reading
```

## Métricas (Verificadas)

Basado en pruebas del mundo real:
- `git log`: 13,994 caracteres → 1,076 caracteres (92.3% de reducción)
- `git status`: 100 caracteres → 24 caracteres (76.0% de reducción)
- `find`: 780 caracteres → 185 caracteres (76.3% de reducción)
- `git diff`: 15,815 caracteres → 6,982 caracteres (55.9% de reducción)
- `read file`: 163,587 caracteres → 61,339 caracteres (62.5% de reducción)

**Promedio: 72.6% de reducción de tokens**

## Limitaciones

- 446 estrellas en GitHub, mantenido activamente (30 lanzamientos en 23 días)
- No adecuado para comandos interactivos
- Cadencia de desarrollo rápida (verificar cambios que rompen compatibilidad)

## Recomendación

**Usa RTK para**: flujos de trabajo con git, operaciones de archivos, frameworks de tests, herramientas de build, gestores de paquetes
**Omite RTK para**: salidas pequeñas, exploración rápida, comandos interactivos

## Referencias

- RTK GitHub: https://github.com/rtk-ai/rtk
- RTK Website: https://www.rtk-ai.app/
- Evaluación: `docs/resource-evaluations/rtk-evaluation.md`
- Plantilla CLAUDE.md: `examples/claude-md/rtk-optimized.md`
