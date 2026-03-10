---
name: skill-creator
description: Crea nuevos skills de Claude Code con estructura adecuada, frontmatter YAML y recursos incluidos. Genera plantillas de skills siguiendo buenas prácticas para paquetes de capacidades modulares y autocontenidos.
tags: [meta, skill, generator, claude-code]
---

# Creador de Skills

Este skill te ayuda a crear nuevos skills de Claude Code con la estructura adecuada y buenas prácticas.

## Cuándo Usar Este Skill

- Creando un nuevo skill personalizado para tu proyecto
- Estandarizando la estructura de skills en tu equipo
- Generando plantillas de skills con scripts, referencias y recursos
- Empaquetando skills para distribución

## Estructura de un Skill

Un skill de Claude consiste en:

```
skill-name/
├── SKILL.md          # Requerido: Archivo principal del skill con frontmatter YAML
├── scripts/          # Opcional: Código ejecutable para tareas deterministas
├── references/       # Opcional: Documentación cargada contextualmente
└── assets/           # Opcional: Plantillas, imágenes, boilerplate (no se carga en el contexto)
```

## Formato de SKILL.md

Todo skill requiere un archivo `SKILL.md` con:

```markdown
---
name: skill-name
description: Descripción en una línea de lo que hace el skill y cuándo usarlo.
---

# Nombre del Skill

Breve introducción explicando el propósito del skill.

## Cuándo Usar Este Skill

- Condición de activación 1
- Condición de activación 2
- Condición de activación 3

## Qué Hace Este Skill

1. **Paso 1**: Descripción
2. **Paso 2**: Descripción
3. **Paso 3**: Descripción

## Cómo Usar

### Uso Básico
[Ejemplos de cómo invocar el skill]

### Con Opciones
[Patrones de uso avanzado]

## Ejemplo

**Usuario**: "Prompt de ejemplo"

**Salida**:
[Ejemplo de salida]

## Consejos

- Buena práctica 1
- Buena práctica 2

## Casos de Uso Relacionados

- Tarea relacionada 1
- Tarea relacionada 2
```

## Cómo Usar

### Crear un Nuevo Skill

```
Crea un nuevo skill llamado "my-skill-name" en ~/.claude/skills/
```

### Crear con Propósito Específico

```
Crea un skill para generar notas de release a partir de commits de git,
con plantillas para CHANGELOG.md y anuncios de Slack
```

### Inicializar Estructura del Skill

Ejecuta el script de inicialización:

```bash
python3 ~/.claude/skills/skill-creator/scripts/init_skill.py <skill-name> --path <output-directory>
```

### Empaquetar Skill para Distribución

```bash
python3 ~/.claude/skills/skill-creator/scripts/package_skill.py <path/to/skill-folder> [output-directory]
```

## Principios de Diseño

### Divulgación Progresiva

El contexto se carga jerárquicamente para optimizar el uso de tokens:
1. **Metadatos** (~100 palabras): Siempre presentes vía la descripción del skill
2. **SKILL.md** (<5k palabras): Se carga cuando el skill se activa
3. **Recursos incluidos**: Se cargan según sea necesario durante la ejecución

### Patrones de Organización

Elige el patrón que se ajuste a tu skill:

| Patrón | Mejor Para | Estructura |
|---------|----------|-----------|
| **Basado en Flujo de Trabajo** | Procedimientos secuenciales | Instrucciones paso a paso |
| **Basado en Tareas** | Múltiples operaciones | Colección de tareas |
| **Referencia/Directrices** | Estándares, especificaciones | Reglas y ejemplos |
| **Basado en Capacidades** | Funcionalidades interrelacionadas | Descripción de funcionalidades |

### Convenciones de Nombres

- Usa `kebab-case` para nombres de skills: `release-notes-generator`
- Usa nombres descriptivos que indiquen el propósito
- Mantén los nombres concisos pero significativos

## Recursos Incluidos

### scripts/

Código ejecutable para tareas deterministas y repetibles:
- `init_skill.py` - Inicializar nueva estructura de skill
- `package_skill.py` - Empaquetar skill para distribución

### references/

Documentación cargada contextualmente:
- Documentación de API
- Guías de estilo
- Conocimiento de dominio

### assets/

Plantillas y recursos (no se cargan automáticamente):
- Plantillas de salida
- Código boilerplate
- Imágenes y fuentes

## Ejemplo: Creando un Skill de Notas de Release

**Usuario**: "Crea un skill para generar notas de release con 3 formatos de salida: CHANGELOG.md, cuerpo de PR y mensaje de Slack"

**Pasos**:
1. Inicializar estructura: `init_skill.py release-notes-generator --path ~/.claude/skills/`
2. Agregar plantillas a `assets/`:
   - `changelog-template.md`
   - `pr-release-template.md`
   - `slack-template.md`
3. Agregar reglas de transformación a `references/`:
   - `tech-to-product-mappings.md`
4. Completar `SKILL.md` con instrucciones de uso
5. Empaquetar: `package_skill.py ~/.claude/skills/release-notes-generator`

## Consejos

- Mantén SKILL.md por debajo de 5000 palabras para uso eficiente del contexto
- Usa references/ para conocimiento de dominio que no cambie frecuentemente
- Coloca las plantillas en assets/ para que no se carguen automáticamente
- Prueba tu skill con casos de uso reales antes de empaquetar
- Incluye ejemplos concretos en tu SKILL.md

## Casos de Uso Relacionados

- Crear skills de automatización específicos para un proyecto
- Construir flujos de trabajo de desarrollo compartidos en equipo
- Empaquetar capacidades reutilizables de Claude
