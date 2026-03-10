---
name: commit
description: "Generar un mensaje de commit convencional para cambios en staging"
---

# Commit Convencional

Genera un mensaje de commit convencional para cambios en staging.

## Instrucciones

1. Ejecuta `git diff --cached` para ver los cambios en staging
2. Analiza la naturaleza de los cambios
3. Genera un mensaje de commit siguiendo el formato a continuación

## Formato de Commit

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

### Tipos
- `feat`: Nueva funcionalidad
- `fix`: Corrección de bug
- `docs`: Solo documentación
- `style`: Formato, punto y coma faltantes, etc.
- `refactor`: Cambio de código que no corrige ni agrega funcionalidad
- `perf`: Mejora de rendimiento
- `test`: Agregar tests faltantes
- `chore`: Tareas de mantenimiento

### Reglas
- Subject: modo imperativo, sin punto final, máximo 50 caracteres
- Body: explica QUÉ y POR QUÉ, no CÓMO
- Footer: breaking changes, referencias a issues

## Ejemplos

```
feat(auth): add password reset functionality

Implement password reset flow with email verification.
Users can now request a reset link and set new password.

Closes #123
```

```
fix(api): prevent race condition in order processing

Add mutex lock to ensure orders are processed sequentially.
This fixes duplicate charge issues reported by users.

Fixes #456
```

```
refactor(cart): extract pricing logic to separate module

No functional changes. Improves testability and
separates concerns for future discount feature.
```

## Ejecución

Después de analizar los cambios en staging, sugiere un mensaje de commit.
Pide confirmación antes de ejecutar `git commit -m "..."`.

$ARGUMENTS
