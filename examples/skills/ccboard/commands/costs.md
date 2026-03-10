---
name: costs
description: Abrir pestaña de análisis de costos de ccboard
category: analytics
---

# Comando de Análisis de Costos

Inicia ccboard y salta directamente a la pestaña de seguimiento y análisis de costos.

## Características

- **3 Vistas**:
  - Resumen: Costos totales y desglose
  - Por Modelo: Costo por modelo de IA (Opus, Sonnet, Haiku)
  - Tendencia Diaria: Evolución de costos a lo largo del tiempo

- **Desglose de Tokens**:
  - Tokens de entrada (prompt)
  - Tokens de salida (generación)
  - Tokens de lectura de caché (reutilizados)
  - Tokens de escritura de caché (almacenados)

- **Precios**: Cálculo automático basado en tarifas de Anthropic 2024

## Uso

```bash
# Abrir pestaña de costos directamente
/costs

# Alternativa: ejecutar con argumento de pestaña
ccboard --tab costs
```

## Navegación de la Pestaña de Costos

- `1` : Vista de resumen
- `2` : Vista por modelo
- `3` : Vista de tendencia diaria
- `Tab` : Alternar entre vistas
- `↑/↓` : Desplazarse por los datos

## Ejemplo de Salida

```
Total Tokens: 17.32M
Total Cost: $9,145.20

Breakdown by Model:
- Opus 4.5:   76% ($7,828)  ████████████████
- Sonnet 4.5: 14% ($1,314)  ███
- Haiku 3.5:  10% ($3)      █

Token Distribution:
- Input:       10.70M (65%)
- Output:      4.58M  (28%)
- Cache Read:  1.01M  (6%)
- Cache Write: 1.04B  (1%)
```

## Requisitos

ccboard debe estar instalado. Ejecuta `/ccboard-install` si es necesario.

## Implementación

```bash
#!/bin/bash

# Verificar si ccboard está instalado
if ! command -v ccboard &> /dev/null; then
    echo "❌ ccboard no está instalado"
    echo "Ejecuta: /ccboard-install"
    exit 1
fi

# Iniciar ccboard con pestaña de Costos (índice de pestaña 5, accesible con tecla '6')
# Por ahora, se inicia y el usuario presiona '6'
exec ccboard
```

**Nota**: Actualmente inicia ccboard en la vista de dashboard. Presiona `6` para acceder a la pestaña de Costos.
Una versión futura soportará `ccboard --tab costs` para acceso directo.
