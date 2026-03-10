---
title: "Flujo de Trabajo de Proyectos Esqueleto"
description: "Usa repositorios existentes y probados como base para nuevos proyectos"
tags: [workflow, architecture, template]
---

# Flujo de Trabajo de Proyectos Esqueleto

Usa repositorios existentes y probados como base para nuevos proyectos en lugar de empezar desde cero.

---

## Cuándo Usar

- **Iniciar un nuevo proyecto** con stack tecnológico conocido
- **Estandarizar patrones del equipo** en múltiples servicios
- **Prototipado rápido** donde las decisiones de arquitectura ya están tomadas
- **Onboarding** de nuevos miembros del equipo mediante una referencia funcional

**No uses cuando**: Estás explorando tecnología desconocida (usa [Vibe Coding](../ultimate-guide.md#98-vibe-coding--skeleton-projects) en su lugar), o cuando los requisitos son demasiado únicos para templates existentes.

---

## Prerrequisitos

- Claude Code instalado y configurado
- Acceso Git a repositorios de referencia
- Comprensión clara de los requisitos del proyecto objetivo

---

## Guía Paso a Paso

### Fase 1: Encontrar y Evaluar un Esqueleto

No construyas desde cero. Encuentra un repositorio existente que coincida con tu arquitectura objetivo.

**Paso 1: Buscar candidatos**

```bash
# Pide a Claude que ayude a encontrar repos de referencia
claude -p "Necesito un esqueleto para una app Next.js 15 con:
- App Router
- Prisma ORM con PostgreSQL
- tRPC para API type-safe
- Tailwind CSS
- Jest + Playwright para testing

Busca en GitHub templates de inicio bien mantenidos.
Evalúa los 3 mejores por: fecha del último commit, estrellas, frescura de dependencias, cobertura de tests."
```

**Paso 2: Clonar y auditar**

```bash
git clone <candidate-repo> skeleton-eval
cd skeleton-eval
claude
```

```markdown
Usuario: Audita este repositorio como potencial esqueleto para nuestro proyecto:
1. Lista todas las dependencias y sus versiones (marca las desactualizadas)
2. Evalúa la calidad del código: patrones, consistencia, cobertura de tests
3. Identifica qué conservaríamos vs. qué eliminaríamos
4. Señala cualquier preocupación de seguridad (dependencias vulnerables, secretos expuestos)
5. Califica la idoneidad general (1-5) con justificación específica
```

**Paso 3: Evaluar con sub-agentes** (para análisis exhaustivo)

```markdown
Usuario: Ejecuta una evaluación multi-perspectiva de este esqueleto:

Agente 1 (Seguridad): Verifica vulnerabilidades, secretos hardcodeados, patrones inseguros
Agente 2 (Arquitectura): Evalúa modularidad, separación de responsabilidades, escalabilidad
Agente 3 (DX): Evalúa la experiencia del desarrollador - tiempo de setup, documentación, herramientas

Sintetiza los hallazgos en una recomendación de aprobación/rechazo.
```

### Fase 2: Fork y Personalización

**Paso 4: Crear tu proyecto desde el esqueleto**

```bash
# Crear nuevo repo desde el esqueleto
mkdir my-project
cp -r skeleton-eval/. my-project/
cd my-project
rm -rf .git
git init
```

**Paso 5: Eliminar y adaptar con Claude**

```markdown
Usuario: Personaliza este esqueleto para nuestro proyecto "Acme Dashboard":

1. Eliminar: rutas de ejemplo, datos de demostración, tests de muestra
2. Conservar: estructura de configuración, setup de auth, patrón de esquema de BD, pipeline de CI
3. Actualizar: package.json (nombre, descripción, versión 0.1.0)
4. Agregar: nuestro CLAUDE.md con las convenciones del proyecto
5. Verificar: `pnpm install && pnpm build && pnpm test` todo pasa después de los cambios

Importante: No rompas el esqueleto funcional. Cada eliminación debe ir
seguida de una verificación de build.
```

### Fase 3: Expandir del Esqueleto al MVP

**Paso 6: Construir la primera funcionalidad real**

```markdown
Usuario: Usando los patrones establecidos en este esqueleto, implementa nuestra primera funcionalidad:
Autenticación de Usuarios (login + registro + recuperación de contraseña)

Sigue los patrones existentes del esqueleto para:
- Estructura de rutas (sigue el patrón de las rutas de ejemplo)
- Capa de servicios (sigue el patrón de servicio existente)
- Estructura de tests (sigue el patrón de test de ejemplo)
- Manejo de errores (sigue el patrón de error existente)

Crea un plan de tareas antes de comenzar la implementación.
```

**Paso 7: Validar la integridad del esqueleto**

```markdown
Usuario: Ahora que tenemos una funcionalidad real, verifica que el esqueleto siga funcionando:
1. Ejecuta la suite completa de tests
2. Verifica que el pipeline de CI pase
3. Confirma que no se rompieron patrones del esqueleto
4. Confirma que el código nuevo sigue las convenciones del esqueleto consistentemente
```

### Fase 4: Documentar e Iterar

**Paso 8: Documentar decisiones en CLAUDE.md**

```markdown
Usuario: Actualiza CLAUDE.md con:
1. De qué esqueleto partimos (URL del repo, hash del commit)
2. Qué conservamos y por qué
3. Qué eliminamos y por qué
4. Cualquier desviación de patrones del esqueleto original
5. Convenciones que agregamos encima
```

---

## Línea de Tiempo de Expansión del Esqueleto

```
Esqueleto (Día 1)    →    MVP (Semana 1)     →    Producción (Mes 1)
──────────────────────────────────────────────────────────────────────
1 ruta de ejemplo    →    5 rutas reales     →    20+ rutas
1 test de ejemplo    →    30 tests           →    200+ tests
Config básica        →    Config por entorno →    Multi-env + secretos
SQLite/BD local      →    Docker PostgreSQL  →    BD gestionada + migraciones
Sin CI               →    CI básico          →    Pipeline CI/CD completo
Solo README          →    CLAUDE.md + ADRs   →    Documentación completa
```

---

## Ejemplo del Mundo Real: Microservicio desde Esqueleto

```bash
# 1. Clonar esqueleto probado
git clone https://github.com/example/express-prisma-starter skeleton
cd skeleton && claude

# 2. Auditar (2 minutos)
Usuario: "Audita este esqueleto. ¿Es adecuado para un microservicio de facturación?"
# Claude: Reporta dependencias, patrones, puntuación de idoneidad

# 3. Personalizar (5 minutos)
Usuario: "Elimina ejemplos, renombra a billing-service, agrega nuestro CLAUDE.md"
# Claude: Elimina código de demo, actualiza config, agrega contexto del proyecto

# 4. Primera funcionalidad (30 minutos)
Usuario: "Implementa endpoint de creación de facturas siguiendo los patrones del esqueleto"
# Claude: Crea ruta, servicio, repositorio, tests siguiendo las convenciones del esqueleto

# 5. Verificar (2 minutos)
Usuario: "Ejecuta todos los tests, verifica el build, confirma que los patrones del esqueleto se preservaron"
# Claude: Todo en verde, patrones consistentes
```

---

## Errores Comunes

| Error | Síntoma | Solución |
|-------|---------|----------|
| Esqueleto demasiado complejo | Gastas más tiempo eliminando que construyendo | Elige un esqueleto más simple, o construye uno mínimo tú mismo |
| Dependencias desactualizadas | Advertencias de seguridad al instalar | Verifica la fecha del último commit antes de clonar (< 6 meses ideal) |
| Romper patrones del esqueleto | El código nuevo diverge de las convenciones del esqueleto | Agrega los patrones del esqueleto al CLAUDE.md como restricciones |
| Conservar código muerto | Código de ejemplo sin usar ensuciando el proyecto | Elimina sin piedad en la Fase 2, verifica build después de cada eliminación |
| Sin documentación | Olvidar por qué se eligió el esqueleto | Documenta en CLAUDE.md inmediatamente (Fase 4) |

---

## Flujos de Trabajo Relacionados

- **[Vibe Coding](../ultimate-guide.md#98-vibe-coding--skeleton-projects)**: Explora antes de elegir un esqueleto
- **[Desarrollo Guiado por Plan](./plan-driven.md)**: Planifica la personalización del esqueleto antes de ejecutar
- **[TDD con Claude](./tdd-with-claude.md)**: Expansión test-first de funcionalidades del esqueleto
- **[Frameworks de Permutación](../ultimate-guide.md#919-permutation-frameworks)**: Prueba múltiples variantes de esqueleto antes de comprometerte

---

**Última actualización**: Enero 2026
