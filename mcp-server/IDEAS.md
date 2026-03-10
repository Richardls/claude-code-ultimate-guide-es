# Servidor MCP — Ideas Futuras

Ideas registradas que no llegaron a la versión actual. La complejidad de implementación varía; todas son técnicamente factibles con los datos existentes.

---

## Herramientas

### `get_quiz(topic?, count?)`

Quiz interactivo desde `machine-readable/questions.json` (274 preguntas, ya utilizado por el sitio landing).

- `topic` (string opcional): filtrar por tema (ej. "hooks", "agents", "mcp")
- `count` (número opcional, predeterminado 5, máximo 20): cantidad de preguntas a devolver
- Devuelve preguntas con opciones, respuesta correcta y explicación
- Útil para validación de aprendizaje, onboarding y flujos de enseñanza

**Datos**: `machine-readable/questions.json` — actualmente no incluido en el paquete; necesitaría empaquetado o descarga desde GitHub.

---

### `get_methodology(name)`

Flujos de trabajo paso a paso para TDD, SDD, BDD desde `guide/methodologies.md`.

- `name` (string): `tdd | sdd | bdd | all`
- Devuelve los pasos del flujo de trabajo, cuándo usarlo y comandos de ejemplo
- Útil para agentes que hacen desarrollo dirigido por pruebas o diseño dirigido por especificaciones

**Datos**: `guide/methodologies.md` — obtenido bajo demanda (ya está en la infraestructura de section-reader).

---

### `get_workflow(name)`

Flujos de trabajo paso a paso desde el directorio `guide/workflows/`.

- `name` (string): coincidencia parcial de nombre (ej. "code-review", "refactor", "debug")
- Devuelve el flujo de trabajo con pasos, disparadores y prompts de ejemplo
- Podría listar los flujos disponibles cuando no se proporciona nombre

**Datos**: `guide/workflows/*.md` — obtenido bajo demanda.

---

## Recursos

### `claude-code-guide://diff`

Muestra lo que cambió entre la versión del índice YAML incluido y la versión en vivo de GitHub.

- Obtiene el `machine-readable/reference.yaml` en vivo desde GitHub
- Compara contra la versión incluida (cantidad de entradas, nuevas claves, valores cambiados)
- Ayuda a los usuarios a saber cuándo el paquete está desactualizado respecto a la guía

**Complejidad**: Media — requiere handler de recursos asíncrono + comparación estructurada.

---

## Prompts

### `security-review`

Prompt de flujo de trabajo de auditoría de seguridad dedicado usando la base de datos de amenazas.

- Guía al modelo a través de: verificar CVEs → verificar autores → verificar skills → verificar técnicas
- Devuelve un reporte estructurado de postura de seguridad
- Reutiliza internamente las herramientas `list_threats` y `get_threat`

**Dependencia**: Requiere las herramientas de `threats.ts` (ya implementadas en v1.1.0).

---

## Notas

- Todas las ideas usan datos que ya están en el repositorio — no se necesitan nuevas fuentes de datos
- `get_quiz` requiere empaquetar `questions.json` (actualmente no está en el paquete npm)
- `get_methodology` y `get_workflow` son de bajo esfuerzo ya que section-reader ya maneja la obtención de archivos arbitrarios
