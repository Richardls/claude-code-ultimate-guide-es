# Evaluación: Diagramas UML para codebases OOP

**Fecha**: 2026-01-25
**Fuente**: Post de LinkedIn - Dennis Piskovatskov
**URL**: https://www.linkedin.com/posts/tigraff_uml-claude-wibecoding-activity-7420595633826258944-gGO5
**Puntuación**: 3/5 (Pertinente - Complemento útil)

## Resumen

Patrón sugerido: usar diagramas de arquitectura (UML/Mermaid) como contexto adicional para codebases OOP complejas, con el fin de compensar las limitaciones de los LLMs en el razonamiento sobre polimorfismo y dependencias.

## Validaciones

### ✅ Problema OOP confirmado

**Investigación ACM 2024**: [LLMs Still Can't Avoid Instanceof](https://dl.acm.org/doi/10.1145/3639474.3640052)
- Confirma que los LLMs tienen dificultades con el razonamiento polimórfico
- El chunking de archivos pierde las relaciones estructurales (jerarquías de clases, implementaciones de interfaces, dependencias cross-module)

### ✅ MCP Tools verificados

**Archy MCP** (phxdev1, abril 2025):
- URL: https://www.pulsemcp.com/servers/phxdev1-archy
- Auto-genera Mermaid desde repos de GitHub o descripciones textuales
- Soporta: flowcharts, diagramas de clases, diagramas de secuencia

**Mermaid MCP** (hustcc):
- 61.4K usuarios
- Temas personalizados, colores de fondo, renderizado en tiempo real

**Blueprint MCP** (ArcadeAI):
- Descripciones textuales → diagramas técnicos
- Gestión de jobs asíncronos

### ⚠️ Fuente original no verificable

**WibeCoding**: Mencionado en el post de LinkedIn pero no encontrado públicamente
**Contexto**: Patrón reportado en un proyecto Java/Spring
**Limitación**: No validado a gran escala

## Integración

### Enfoques identificados

| Enfoque | Mantenimiento | Costo de tokens | Mejor para |
|---------|--------------|----------------|------------|
| **Archy MCP** | Cero (auto-gen) | A demanda | Repos de GitHub con jerarquías de clases |
| **Inline Mermaid** | Manual | 200-500 tokens | Vistas arquitectónicas personalizadas |
| **PlantUML ref** | Manual | Mínimo | Integración empresarial/IDE |

### Workflow recomendado

1. **Probar Serena primero**: `get_symbols_overview` + `find_symbol` (cero mantenimiento)
2. **Si es insuficiente**: Usar **Archy MCP** para auto-generar diagramas de clases
3. **Último recurso**: Mermaid manual inline para vistas personalizadas

### Casos de uso

- Codebases OOP >20 módulos con herencia compleja
- Proyectos Java/Spring con polimorfismo profundo
- Cuando el overview de símbolos de Serena es insuficiente

## Conclusión clave

> "La estructura del contexto importa más que el tamaño del contexto" — Las relaciones explícitas mejoran el razonamiento de los LLMs sobre arquitecturas OOP.

## Compromisos

**Ventajas**:
- ✅ MCP tools con auto-generación (cero mantenimiento con Archy)
- ✅ Validación académica del problema (ACM 2024)
- ✅ Alternativa Serena disponible (cero mantenimiento también)

**Limitaciones**:
- ⚠️ Fuente original (WibeCoding) no encontrada públicamente
- ⚠️ Patrón no validado a gran escala
- ⚠️ Costo de tokens para Mermaid inline (200-500 tokens)

## Conclusión

**Decisión**: Integración con matices
- Sección agregada en `guide/ai-ecosystem.md` (Context Packing Tools)
- Advertencia clara sobre validación limitada
- Recomendación de workflow: Serena → Archy → Manual
- Referencia a MCP tools verificados públicamente

**Razón de la puntuación 3/5**: Patrón útil para casos específicos (OOP complejo), pero no una solución universal. La alternativa Serena + grepai puede alcanzar resultados similares con cero mantenimiento.
