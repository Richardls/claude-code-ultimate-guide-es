---
title: "Gestión de Instrucciones de IA para Equipos"
description: "Escala CLAUDE.md en un equipo multi-desarrollador usando Profile-Based Module Assembly"
tags: [workflow, team, claude-md, configuration]
---

# Gestión de Instrucciones de IA para Equipos

Gestiona instrucciones de IA (CLAUDE.md, .cursorrules) en un equipo sin fragmentación.

**Patrón**: Profile-Based Module Assembly — módulos compartidos + perfiles por desarrollador + ensamblador automatizado.

**Cuándo usar**: Equipo de 5+ desarrolladores, múltiples herramientas de IA (Claude Code + Cursor/Windsurf), OS mixto.
**Omite si**: Desarrollador solo, equipo homogéneo (misma herramienta, mismo OS), proyecto corto (<3 meses).

---

## El Problema: Fragmentación N x M x P

Cuando un equipo crece, las instrucciones de IA se fragmentan rápido:

| Factor | Valores | Ejemplo |
|--------|---------|---------|
| **N desarrolladores** | 5-20 | Alice, Bob, Charlie... |
| **M herramientas** | 2-4 | Claude Code, Cursor, Windsurf, Copilot |
| **P sistemas operativos** | 2-3 | macOS, Linux, WSL |

**Total de variantes**: N x M x P = 5 x 3 x 2 = **30 configuraciones posibles**.

Sin un sistema, esto es lo que pasa:

```
Semana 1: El equipo acuerda un CLAUDE.md compartido
Semana 3: Alice agrega reglas estrictas de TypeScript localmente
Semana 5: Bob copia el archivo de Alice, elimina la mitad de las reglas
Semana 8: El nuevo Charlie recibe la copia desactualizada de Bob
Semana 12: 5 desarrolladores, 5 archivos CLAUDE.md diferentes, nadie sabe cuál es el canónico
```

**Causa raíz**: CLAUDE.md se trata como un archivo monolítico en lugar de una configuración compuesta.

---

## Resumen de la Arquitectura

```
profiles/                    modules/
├── alice.yaml               ├── core-standards.md
├── bob.yaml                 ├── git-workflow.md
├── charlie.yaml             ├── typescript-rules.md
│                            ├── test-conventions.md
│                            ├── macos-paths.md
│                            ├── linux-paths.md
│                            ├── cursor-rules.md
│                            └── communication-verbose.md
│
├── skeleton/
│   └── claude-skeleton.md   ← Template con placeholders {{MODULE:name}}
│
└── sync-ai-instructions.ts  ← Lee perfil → inyecta módulos → escribe salida
        │
        ▼
output/
├── alice/CLAUDE.md          ← Generado (solo lectura)
├── bob/CLAUDE.md
└── charlie/CLAUDE.md
```

**Flujo**: Perfil (YAML) + Esqueleto (template) + Módulos (fragmentos) → Ensamblador → CLAUDE.md Generado

---

## Fase 1: Audita tu CLAUDE.md Actual

**Objetivo**: Clasifica cada línea como universal, condicional o personal.

```markdown
# Plantilla de auditoría

## Universal (todos los devs, todas las herramientas)
- Arquitectura: hexagonal
- Tests: deben pasar antes del PR
- Nombrado: kebab-case para archivos

## Condicional (depende de herramienta u OS)
- Cursor: usa sintaxis @filename → módulo: cursor-rules
- Rutas macOS: /opt/homebrew → módulo: macos-paths
- Rutas Linux: /usr/local → módulo: linux-paths

## Personal (preferencia individual)
- Estilo: explicaciones detalladas → preferencia de perfil
- Idioma: comentarios en francés → preferencia de perfil
```

**Comando para medir**:
```bash
wc -l CLAUDE.md  # Total de líneas antes de la modularización
# Etiqueta cada línea con [U]niversal, [C]ondicional, [P]ersonal
# Cuenta por categoría para estimar la división en módulos
```

**Resultado típico**: 60% universal, 25% condicional, 15% personal.

---

## Fase 2: Extraer Módulos

**Objetivo**: Un archivo `.md` por grupo temático.

**Estructura recomendada**:

```
modules/
├── core-standards.md         # Arquitectura, nombrado, patrones (todos los devs)
├── git-workflow.md           # Convenciones de Git (todos los devs)
├── typescript-rules.md       # Config estricta de TS (si TypeScript)
├── test-conventions.md       # Patrones de testing (todos los devs)
├── macos-paths.md            # Rutas específicas de macOS (si macOS)
├── linux-paths.md            # Rutas de Linux (si Linux)
├── cursor-rules.md           # Reglas específicas de Cursor (si Cursor)
└── communication-verbose.md  # Estilo de explicación detallada (si se prefiere)
```

**Formato de módulo** (cada módulo es un fragmento Markdown independiente):

```markdown
<!-- modules/typescript-rules.md -->
## Reglas de TypeScript

- Usar modo estricto: `"strict": true` en tsconfig
- Preferir `type` sobre `interface` para uniones
- Nada de `any` — usar `unknown` + type guards
- Zod para validación en runtime en los límites
```

**Lineamientos**:
- Mantén los módulos auto-contenidos (sin referencias cruzadas entre módulos)
- 15-50 líneas por módulo es el punto ideal
- Nombra los módulos por su dominio, no por su audiencia
- Un módulo = una razón para cambiar

---

## Fase 3: Crear Perfiles de Desarrollador

**Objetivo**: Un YAML por desarrollador, listando sus módulos.

```yaml
# profiles/alice.yaml
name: "Alice"
os: "macos"
tools:
  - claude-code
  - cursor
communication_style: "concise"
modules:
  core:
    - core-standards
    - git-workflow
    - typescript-rules
    - test-conventions
  conditional:
    - macos-paths          # auto-incluido cuando os: macos
    - cursor-rules         # auto-incluido cuando cursor está en tools
preferences:
  language: "english"
```

**Reglas de perfil**:
- Módulos `core`: incluidos para todos los devs (estándares del equipo)
- Módulos `conditional`: incluidos según los campos `os` y `tools`
- `preferences`: configuraciones personales inyectadas en las variables del esqueleto

**Template para nuevos miembros del equipo**: Ver [profile-template.yaml](../../examples/team-config/profile-template.yaml)

---

## Fase 4: Escribir el Script Ensamblador

**Objetivo**: Script que lee el perfil, inyecta módulos, genera CLAUDE.md.

```typescript
// sync-ai-instructions.ts (simplificado ~30 líneas)
import { readFileSync, writeFileSync, mkdirSync } from 'fs';
import { parse } from 'yaml';
import { join } from 'path';

const profile = parse(readFileSync(`profiles/${process.argv[2]}.yaml`, 'utf8'));
let skeleton = readFileSync('skeleton/claude-skeleton.md', 'utf8');

// Recopilar módulos del perfil
const modules = [...profile.modules.core, ...profile.modules.conditional];

// Reemplazar cada placeholder con el contenido del módulo
for (const mod of modules) {
  const content = readFileSync(`modules/${mod}.md`, 'utf8');
  skeleton = skeleton.replace(`{{MODULE:${mod}}}`, content);
}

// Eliminar placeholders no usados
skeleton = skeleton.replace(/\{\{MODULE:\w+\}\}/g, '');

// Escribir salida
const outDir = `output/${process.argv[2]}`;
mkdirSync(outDir, { recursive: true });
writeFileSync(join(outDir, 'CLAUDE.md'), skeleton);
console.log(`Generated ${outDir}/CLAUDE.md (${modules.length} modules)`);
```

**Ejecución**:
```bash
npx ts-node sync-ai-instructions.ts alice   # Un solo dev
npx ts-node sync-ai-instructions.ts --all   # Generar todos los perfiles
npx ts-node sync-ai-instructions.ts --check # Verificar que no haya drift
```

Template completo: [sync-script.ts](../../examples/team-config/sync-script.ts)

---

## Fase 5: Detección de Drift en CI

**Objetivo**: Detectar cuando los archivos de salida están desincronizados con los perfiles/módulos.

```yaml
# .github/workflows/ai-instructions-check.yml
name: AI Instructions Drift Check
on:
  push:
    paths:
      - 'modules/**'
      - 'profiles/**'
      - 'skeleton/**'
  schedule:
    - cron: '0 9 * * 1-5'  # Días laborables a las 9am

jobs:
  check-drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npx ts-node sync-ai-instructions.ts --check
      - name: Fail if drift detected
        run: |
          if git diff --quiet output/; then
            echo "No drift detected"
          else
            echo "::error::AI instructions are out of sync!"
            git diff output/
            exit 1
          fi
```

**Qué detecta**:
- Un módulo fue editado pero el ensamblador no se volvió a ejecutar
- Un perfil fue agregado pero no existe el CLAUDE.md de salida
- Un dev editó manualmente su CLAUDE.md generado

**Política**: Los archivos generados son de solo lectura. Todos los cambios pasan por perfiles/módulos, luego se vuelve a ejecutar el ensamblador.

---

## Fase 6: Onboarding de Nuevos Desarrolladores

**Objetivo**: El nuevo dev obtiene su CLAUDE.md en menos de 5 minutos.

```bash
# 1. Clonar el repo
git clone <repo>

# 2. Copiar el template de perfil
cp examples/team-config/profile-template.yaml profiles/dave.yaml
# Editar: nombre, os, herramientas, módulos

# 3. Generar
npx ts-node sync-ai-instructions.ts dave

# 4. Instalar
cp output/dave/CLAUDE.md .claude/CLAUDE.md
```

**Recordatorio de ubicación de CLAUDE.md**:
- A nivel de proyecto: `project/CLAUDE.md` (commiteado, para convenciones del equipo)
- Overrides personales: `.claude/CLAUDE.md` (en gitignore, para preferencias individuales)

---

## Solución de Problemas

| Problema | Causa | Solución |
|----------|-------|----------|
| Archivo generado muy largo | Demasiados módulos incluidos | Revisa el perfil: elimina módulos poco usados |
| Módulo faltante en la salida | Typo en el placeholder del esqueleto | Verifica que `{{MODULE:name}}` coincida con el nombre del archivo |
| Alerta de drift en CI | La salida no se regeneró después de editar un módulo | Ejecuta `sync-ai-instructions.ts` y haz commit |
| Dev A tiene reglas que Dev B no | Esperado — ese es el punto | Verifica que el perfil sea correcto para ese dev |
| Salida desactualizada después del merge | El merge no disparó la regeneración | Ejecuta el ensamblador post-merge (agrega un git hook) |

---

## Umbrales de Escalado

| Tamaño del equipo | Enfoque |
|-------------------|---------|
| 1-2 devs | CLAUDE.md compartido + reglas de precedencia ([Sección 3.4](../ultimate-guide.md#34-precedence-rules)) |
| 3-5 devs, mismas herramientas | Opcional: solo módulos, sin perfiles |
| 5+ devs o multi-herramienta | Profile-Based Module Assembly (este flujo de trabajo) |
| 20+ devs | Considera un servidor de configuración de CLAUDE.md + cambios de módulos basados en PR |

---

## Resultados Medidos

De un equipo en producción (5 desarrolladores, 3 herramientas, 2 OS):

| Métrica | Antes | Después |
|---------|-------|---------|
| Líneas por CLAUDE.md | ~380 (monolítico) | ~185 (ensamblado) |
| Reducción de tokens | — | 59% menos contexto consumido |
| Módulos extraídos | 0 | 12 |
| Tiempo de onboarding | "copiar el archivo de alguien" | 5 min (template + generar) |
| Incidentes de drift | Semanalmente | 0 (CI los atrapa) |

---

## Relacionado

- [Sección 3.5 Configuración de Equipo a Escala](../ultimate-guide.md#35-team-configuration-at-scale) — Resumen del concepto y resultados medidos
- [Sección 3.4 Reglas de Precedencia](../ultimate-guide.md#34-precedence-rules) — Cómo Claude lee múltiples archivos CLAUDE.md
- [profile-template.yaml](../../examples/team-config/profile-template.yaml) — Template de perfil
- [claude-skeleton.md](../../examples/team-config/claude-skeleton.md) — Template de esqueleto
- [sync-script.ts](../../examples/team-config/sync-script.ts) — Script ensamblador completo
