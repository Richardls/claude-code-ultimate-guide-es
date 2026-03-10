# Instrucciones de IA — {{DEVELOPER_NAME}}
<!-- Generado: {{GENERATED_DATE}} | SO: {{OS}} | Herramienta: {{TOOL}} -->
<!-- NO EDITAR MANUALMENTE — auto-generado desde perfil + módulos -->
<!-- Para actualizar: edita profiles/{{DEVELOPER_SLUG}}.yaml o modules/, luego ejecuta: -->
<!-- npx ts-node sync-ai-instructions.ts {{DEVELOPER_SLUG}} -->

---

## Contexto del Proyecto

{{MODULE:core-standards}}

---

## Flujo de Trabajo Git

{{MODULE:git-workflow}}

---

## Testing

{{MODULE:test-conventions}}

---

{{#if typescript}}
## Reglas de TypeScript

{{MODULE:typescript-rules}}

---
{{/if}}

{{#if python}}
## Reglas de Python

{{MODULE:python-rules}}

---
{{/if}}

## Entorno y Rutas

{{MODULE:{{OS}}-paths}}

---

{{#if cursor}}
## Instrucciones Específicas de Cursor

{{MODULE:cursor-rules}}

---
{{/if}}

{{#if windsurf}}
## Instrucciones Específicas de Windsurf

{{MODULE:windsurf-rules}}

---
{{/if}}

## Estilo de Comunicación

{{#if verbose}}
Proporciona explicaciones detalladas para cada decisión. Muestra las alternativas consideradas. Incluye el razonamiento.
{{/if}}
{{#if concise}}
Sé conciso. Una oración por punto. Omite los detalles obvios.
{{/if}}
{{#if terse}}
Salida mínima. Solo código cuando sea posible. Sin explicaciones a menos que se solicite.
{{/if}}
