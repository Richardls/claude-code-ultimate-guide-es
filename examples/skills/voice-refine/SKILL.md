---
name: voice-refine
description: Transforma entrada de voz verbosa en prompts optimizados para Claude
allowed-tools: Read
context: inherit
agent: specialist
---

# Skill Voice Refine

Transforma dictados de voz verbosos, tipo flujo de conciencia, en prompts estructurados
y eficientes en tokens para Claude Code.

## Cuándo Usar

- Entrada de dictado de voz (Wispr Flow, Superwhisper, Dictado de macOS)
- Texto verboso >150 palabras
- Contiene muletillas, repeticiones o divagaciones
- Patrones de habla natural que necesitan estructura

## Pipeline de Transformación

```
1. DEDUPE    → Eliminar repeticiones y muletillas
2. EXTRACT   → Identificar requisitos principales y restricciones
3. STRUCTURE → Organizar en secciones estándar
4. COMPRESS  → Reducir a ~30% del original preservando la intención
```

## Formato de Salida

```markdown
## Contexte
[Contexto del proyecto, stack existente, archivos relevantes]

## Objectif
[Una sola oración: qué se necesita construir/cambiar]

## Contraintes
- [Restricción 1]
- [Restricción 2]
- [etc.]

## Output attendu
[Entregables esperados: archivos, formato, tests]
```

## Flags

| Flag | Efecto |
|------|--------|
| `--confirm` | Mostrar prompt refinado antes de enviarlo a Claude (por defecto) |
| `--direct` | Enviar prompt refinado directamente sin confirmación |
| `--verbose` | Mantener más detalle, menos compresión |
| `--en` | Salida en inglés (por defecto: coincide con el idioma de entrada) |

## Ejemplos de Uso

### Uso Básico

```
/voice-refine

Alors euh j'aimerais que tu m'aides à faire un truc, en fait j'ai une API
qui renvoie des données utilisateurs et je voudrais les afficher dans un
tableau React, mais attention il faut que ça soit paginé parce que y'a
beaucoup de données, genre des milliers d'utilisateurs, et aussi faudrait
pouvoir trier par nom ou par date d'inscription, ah et on utilise Tailwind
dans le projet donc faut que ça matche avec ça...
```

### Con Flags

```
/voice-refine --direct --en

[entrada de voz en cualquier idioma → envía prompt en inglés directamente]
```

## Métricas de Compresión

| Métrica | Objetivo |
|---------|----------|
| Reducción de tokens | 60-70% |
| Retención de información | >95% |
| Claridad de estructura | Alta |

## Integración con Herramientas de Voz

### Wispr Flow
1. Dicta con `Cmd+Shift+Space`
2. Pega en Claude Code
3. Ejecuta `/voice-refine`

### Superwhisper
1. Graba con hotkey
2. El texto aparece en la ventana activa
3. Ejecuta `/voice-refine` para estructurar

### Dictado de macOS
1. `Fn Fn` para iniciar
2. Habla naturalmente
3. Ejecuta `/voice-refine` para limpiar

## Qué Se Elimina

- Muletillas: "euh", "um", "like", "you know", "basically"
- Repeticiones: el mismo concepto expresado de varias formas
- Divagaciones: pensamientos fuera de tema
- Coberturas: "maybe", "I think", "probably" (a menos que sea relevante)
- Relleno de cortesía: "please", "could you", "I'd like"

## Qué Se Preserva

- Requisitos técnicos
- Restricciones y limitaciones
- Contexto sobre código existente
- Formato de salida esperado
- Casos límite mencionados
- Reglas de lógica de negocio

## Ver También

- `guide/ai-ecosystem.md` - Sección de Herramientas Voice-to-Text
- `examples/before-after.md` - Ejemplos completos de transformación
