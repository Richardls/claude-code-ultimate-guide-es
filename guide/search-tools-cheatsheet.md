---
title: "Cheatsheet de herramientas de búsqueda"
description: "Referencia rápida para elegir entre rg, grepai, Serena y ast-grep"
tags: [cheatsheet, search, reference]
---

# Cheatsheet de herramientas de búsqueda (referencia de 1 página)

> **Referencia rápida para elegir entre rg, grepai, Serena & ast-grep**

---

## ⚡ Decisión rápida (5 segundos)

```
¿Sabes el texto exacto?       → rg
¿Sabes el nombre exacto?      → rg o Serena
¿Sabes el concepto?           → grepai
¿Sabes la estructura?         → ast-grep
¿Necesitas dependencias?      → grepai trace
```

---

## 📊 Velocidad vs Inteligencia

```
Rápido ←─────────────────────────────────→ Inteligente

rg        Serena       ast-grep      grepai
~20ms     ~100ms       ~200ms        ~500ms

Exacto    Símbolos     Estructura    Significado
```

---

## 🎯 Casos de uso (elige la herramienta correcta)

| Tarea | Herramienta | Comando |
|-------|-------------|---------|
| "Buscar comentarios TODO" | `rg` | `rg "TODO"` |
| "Buscar función login" | `rg`/`Serena` | `rg "login"` o `serena find_symbol` |
| "Buscar código de auth" | `grepai` | `grepai search "authentication"` |
| "¿Quién llama a login?" | `grepai` | `grepai trace callers "login"` |
| "Obtener estructura del archivo" | `Serena` | `serena get_symbols_overview` |
| "Async sin try/catch" | `ast-grep` | `ast-grep "async function $F"` |
| "React class → hooks" | `ast-grep` | Patrón de migración |
| "Recordar decisión" | `Serena` | `serena write_memory` |

---

## 🔍 Matriz de capacidades de herramientas

| Característica | rg | grepai | Serena | ast-grep |
|---------------|:--:|:------:|:------:|:--------:|
| **Coincidencia exacta** | ✅ | ❌ | ✅ | ✅ |
| **Semántica** | ❌ | ✅ | ❌ | ❌ |
| **Grafo de llamadas** | ❌ | ✅ | ❌ | ❌ |
| **Símbolos** | ❌ | ❌ | ✅ | ❌ |
| **Patrones AST** | ❌ | ❌ | ❌ | ✅ |
| **Memoria** | ❌ | ❌ | ✅ | ❌ |
| **Configuración** | ✅ | ⚠️ | ⚠️ | ⚠️ |

---

## 🚀 Flujo de trabajo combinado (5 pasos)

**Ejemplo: Refactorizar autenticación**

```bash
# 1. DESCUBRIR (grepai - semántico)
grepai search "authentication flow"

# 2. ESTRUCTURA (Serena - símbolos)
serena get_symbols_overview --file auth.service.ts

# 3. DEPENDENCIAS (grepai - grafo de llamadas)
grepai trace callers "login"

# 4. PATRONES (ast-grep - estructura)
ast-grep "async function login"

# 5. VERIFICAR (rg - exacto)
rg "validateSession" --type ts
```

---

## ⚠️ Errores comunes

| ❌ Incorrecto | ✅ Correcto |
|--------------|------------|
| `grepai search "createSession"` | `rg "createSession"` |
| `rg "auth.*login.*session"` | `grepai search "auth flow"` |
| `rg + sed` para refactorizar | `Serena find_symbol` |
| Refactorizar sin verificar callers | `grepai trace callers` primero |

---

## 📈 Cuándo escalar

```
Inicio: rg (90% de las búsquedas)
  ↓
  ¿Necesitas significado? → grepai
  ¿Necesitas símbolos? → Serena
  ¿Necesitas AST? → ast-grep
```

---

## 🎓 Guía completa

📖 [Dominio de herramientas de búsqueda](./workflows/search-tools-mastery.md) - Flujos de trabajo completos, escenarios, benchmarks

---

**Imprime esta página para referencia rápida** | Última actualización: Enero 2026
