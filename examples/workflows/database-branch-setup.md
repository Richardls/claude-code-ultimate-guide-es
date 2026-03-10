---
title: "Configuración de Ramas de Base de Datos con Worktrees"
description: "Guía para desarrollo aislado de features usando ramas de base de datos con Neon o PlanetScale"
tags: [workflow, git, devops]
---

# Configuración de Ramas de Base de Datos con Worktrees

Guía completa para desarrollo aislado de features con ramas de base de datos.

**Fuente**: Inspirado en [Neon database branching](https://neon.tech/docs/guides/branching) y [PlanetScale branching workflows](https://planetscale.com/docs/concepts/branching).

---

## TL;DR (Caso de uso del 90%)

**Usando Neon:**
```bash
/git-worktree feature/auth
cd .worktrees/feature-auth
neonctl branches create --name feature-auth --parent main
# Copia DATABASE_URL de la salida a .env
pnpm prisma migrate dev
```

Listo. Salta a [ejemplos de flujo de trabajo](#ejemplos-de-flujo-de-trabajo).

---

## Configuración del Proveedor

### Neon (Recomendado)

**Instalar CLI:**
```bash
npm install -g neonctl
neonctl auth
```

**Crear rama:**
```bash
neonctl branches create --name <branch-name> --parent main
```

**Obtener cadena de conexión:**
```bash
neonctl connection-string --branch <branch-name>
```

**Actualizar .env en el worktree:**
```bash
echo "DATABASE_URL=<connection-string>" > .worktrees/<branch>/.env
```

**Eliminar al terminar:**
```bash
neonctl branches delete <branch-name>
```

**Fortalezas:**
- Creación instantánea de ramas (~1s)
- Verdadero copy-on-write (almacenamiento eficiente)
- Reinicio de ramas sin pérdida de datos
- Excelente CLI

**Limitaciones:**
- Se necesita configuración de connection pooling

---

### PlanetScale

**Instalar CLI:**
```bash
brew install pscale
pscale auth login
```

**Crear rama:**
```bash
pscale branch create <database-name> <branch-name>
```

**Conectar (genera un proxy local):**
```bash
pscale connect <database-name> <branch-name> --port 3309
```

**Actualizar .env para usar localhost:3309:**
```bash
echo "DATABASE_URL=mysql://root@127.0.0.1:3309/<database-name>" > .worktrees/<branch>/.env
```

**Eliminar al terminar:**
```bash
pscale branch delete <database-name> <branch-name>
```

**Fortalezas:**
- Flujo de trabajo tipo Git para schemas
- Diff de schema integrado
- Deploy requests seguros

**Limitaciones:**
- Cadena de conexión diferente por rama
- Requiere `pscale connect` para desarrollo local

---

### Local Postgres (Basado en Schema)

Para proyectos sin base de datos en la nube:

**Crear schema:**
```bash
psql $DATABASE_URL -c "CREATE SCHEMA <schema-name>;"
```

**Actualizar .env para usar el schema:**
```bash
DATABASE_URL="postgresql://user:pass@localhost:5432/db?schema=<schema-name>"
```

**Ejecutar migraciones en el schema:**
```bash
npx prisma migrate deploy
```

**Limpieza:**
```bash
psql $DATABASE_URL -c "DROP SCHEMA <schema-name> CASCADE;"
```

**Fortalezas:**
- Gratis
- Control total

**Limitaciones:**
- Configuración manual
- Sin copy-on-write automático

---

## Cuándo Usar Ramas de Base de Datos

### Árbol de Decisión

```
¿La feature toca el schema de la base de datos?
├─ No → Usa la base de datos compartida, omite la creación de rama
└─ Sí → Crea una rama de base de datos
    ├─ ¿Usas Neon/PlanetScale? → Usa branching nativo
    ├─ ¿Usas Postgres local? → Crea un schema dedicado
    └─ ¿Otro proveedor? → Considera Docker o BD compartida con precaución
```

### Tabla de Escenarios

| Escenario | ¿Usar rama de BD? | Justificación |
|----------|---------------|-----------|
| Agregar migraciones de base de datos | Si | Aislar cambios de schema |
| Refactorizar modelo de datos | Si | Seguro para experimentar |
| Pruebas de rendimiento | Si | Recursos dedicados |
| Bug fix (sin cambio de schema) | No | La BD compartida es suficiente |
| Feature con cambios de schema | Si | Evitar conflictos |
| Hotfix (urgente) | No | Velocidad sobre aislamiento |

---

## Ejemplos de Flujo de Trabajo

### Ejemplo 1: Feature de Migración de Schema

```bash
# 1. Crear worktree + rama de BD
/git-worktree feature/add-user-roles
cd .worktrees/feature-add-user-roles

# 2. Crear rama en Neon
neonctl branches create --name feature-add-user-roles --parent main

# 3. Actualizar .env con el nuevo DATABASE_URL
# (Copiar de la salida de neonctl)

# 4. Crear migración en pasos
npx prisma migrate dev --name step1_add_role_column
npx prisma migrate dev --name step2_migrate_existing_users
npx prisma migrate dev --name step3_add_constraints

# 5. Probar toda la secuencia de migración
pnpm prisma migrate reset --skip-seed
pnpm prisma migrate deploy
pnpm test

# 6. Si es exitoso, merge del PR
# 7. Aplicar a la BD principal después del deploy
```

---

### Ejemplo 2: Experimentación con Modelo de Datos

```bash
# Probar diferentes schemas sin compromiso
/git-worktree experiment/normalize-addresses
cd .worktrees/experiment-normalize-addresses

# Crear rama de BD
neonctl branches create --name experiment-normalize-addresses --parent main

# Remodelar datos completamente
# Probar con datos realistas
# Comparar rendimiento

# Si es mejor → merge
# Si es peor → eliminar rama (no se necesita limpieza)
```

---

### Ejemplo 3: Desarrollo Paralelo de Features

```bash
# Terminal 1
/git-worktree feature/payments
cd .worktrees/feature-payments
neonctl branches create --name feature-payments --parent main
# DATABASE_URL → rama feature-payments

# Terminal 2
/git-worktree feature/subscriptions
cd .worktrees/feature-subscriptions
neonctl branches create --name feature-subscriptions --parent main
# DATABASE_URL → rama feature-subscriptions

# Ambos pueden modificar el schema independientemente
# Sin conflictos hasta el merge
```

---

## Checklist

### Antes de empezar a trabajar en un worktree con cambios de BD:
- [ ] `.worktreeinclude` contiene `.env`
- [ ] Rama de base de datos creada (si el proveedor lo soporta)
- [ ] `.env` en el worktree actualizado con el nuevo `DATABASE_URL`
- [ ] Conexión probada (`npx prisma db execute --stdin <<< "SELECT 1;"`)
- [ ] Migraciones aplicadas (`npx prisma migrate dev`)

### Después del merge del PR:
- [ ] Git worktree eliminado
- [ ] Rama de base de datos eliminada
- [ ] Sin conexiones huérfanas

---

## Solución de Problemas

### Problema: "Database not found" en el worktree
**Solución:** Verifica que se copió `.env`, confirma la configuración de `.worktreeinclude`

### Problema: Las migraciones afectan la base de datos principal
**Solución:** Verifica que `DATABASE_URL` apunte a la rama, no a main

### Problema: No se puede crear rama en Neon - "not authenticated"
**Solución:** Ejecuta `neonctl auth` para iniciar sesión

### Problema: La rama de PlanetScale existe pero no se puede conectar
**Solución:** Usa el proxy `pscale connect`, no te conectes directamente

### Problema: "Branch already exists"
```bash
# Listar ramas existentes
neonctl branches list

# Eliminar si está obsoleta
neonctl branches delete <branch-name> --force
```

### Problema: La migración falló
```bash
# Reiniciar rama de BD a estado limpio
neonctl branches reset <branch-name> --parent main

# Re-aplicar migraciones
npx prisma migrate deploy
```

---

## Notas de Seguridad

**Recuerda:**
- Las ramas de base de datos NO están en `.gitignore` por defecto
- Agrega `.env` a `.worktreeinclude` para que las credenciales se copien
- Nunca hagas commit de `DATABASE_URL` con credenciales reales
- Usa credenciales diferentes por entorno

**Mejor práctica:**
```bash
# .worktreeinclude
.env
.env.local
.env.development

# Cada worktree recibe una copia de las credenciales
# Pero cada uno apunta a una rama de BD diferente
```

---

## Patrones Avanzados

### Patrón: Migración Progresiva de Schema

```bash
# 1. Crear worktree + rama de BD
/git-worktree migration/split-user-table
cd .worktrees/migration-split-user-table

# 2. Crear migración en pasos
npx prisma migrate dev --name step1_add_new_columns
npx prisma migrate dev --name step2_migrate_data
npx prisma migrate dev --name step3_drop_old_columns

# 3. Probar toda la secuencia de migración
pnpm prisma migrate reset --skip-seed
pnpm prisma migrate deploy

# 4. Si es exitoso, merge del PR
# 5. Aplicar a la BD principal después del deploy
```

### Patrón: Benchmarking de Rendimiento

```bash
# Crear worktree con BD aislada
/git-worktree perf/optimize-queries
cd .worktrees/perf-optimize-queries

# La rama de BD te permite:
# - Agregar índices sin afectar desarrollo
# - Ejecutar pruebas de carga de forma segura
# - Comparar métricas antes/después

# Hacer merge solo de las optimizaciones comprobadas
```

---

**Guías relacionadas:**
- [Git Worktree Command Reference](../commands/git-worktree.md)
- [Neon Branching Docs](https://neon.tech/docs/guides/branching)
- [PlanetScale Branching](https://planetscale.com/docs/concepts/branching)
