---
title: "Archivo de Referencia de Diseño"
description: "Mantén brand-book.html y ui-kit.html en la raíz del proyecto como contexto permanente de Claude Code para generación consistente de UI"
tags: [design-system, frontend, web, ui, consistency, brand, color-palette, tailwind]
---

# Archivo de Referencia de Diseño — Patrón CLAUDE.md

Mantén `brand-book.html` y `ui-kit.html` en la raíz del proyecto como archivos de contexto permanente. Claude Code los lee antes de generar cualquier UI — cada nueva página hereda tu sistema de diseño automáticamente.

Inspirado por el flujo de trabajo de Boris Paillard (mixt.care, marzo 2026): una vez que el sistema de diseño está en su lugar, las nuevas páginas toman 5 minutos en lugar de 30.

## El Problema

Al construir un sitio web con Claude Code a lo largo de múltiples sesiones, cada nueva página corre el riesgo de desviarse del diseño — colores incorrectos, tipografía inconsistente, nuevas variantes de componentes. Repetir las restricciones de diseño en cada prompt es repetitivo y poco confiable.

## La Solución

Dos archivos HTML en la raíz del proyecto actúan como una memoria de diseño que Claude puede leer en cualquier momento:

- `brand-book.html` — paleta de colores con roles semánticos, fuentes, variables CSS, ratios de contraste WCAG
- `ui-kit.html` — componentes documentados (botones, formularios, barras de confianza, etiquetas de sección)

Una instrucción en CLAUDE.md hace que Claude los consulte antes de cada tarea de UI.

## Estructura del Proyecto

```
project/
├── brand-book.html     # Paleta de colores + tipografía + variables CSS (referencia permanente)
├── ui-kit.html         # Biblioteca de componentes documentada con Tailwind
├── CLAUDE.md           # Instrucción del sistema de diseño abajo
├── src/
│   ├── styles/
│   │   └── tokens.css  # Variables CSS extraídas de brand-book.html
│   └── components/
└── ...
```

## Fragmento de CLAUDE.md

Agrega esto a tu `CLAUDE.md` a nivel de proyecto:

```markdown
## Design System

Always read `brand-book.html` and `ui-kit.html` before generating any UI component, page, or layout.

Rules:
- Never hardcode colors or font sizes — use CSS variables from brand-book.html
- Reuse components from ui-kit.html before creating new variants
- New pages must use the same design tokens (--color-primary, --font-primary, etc.)
- If a requested design element is not in the UI kit, document it in ui-kit.html after creating it
```

## Paso 1 — Generar brand-book.html

```
Create a brand-book.html file at the project root.

For each color in my palette, display a card showing:
- Color swatch (120×80px block)
- Name, hex code, RGB values, HSL values
- CSS variable name (e.g. --color-primary)
- Semantic role: PRIMARY | DARK | LIGHT | ACCENT | NEUTRAL
- Usage rule in plain text (e.g. "CTAs, buttons, active links")
- WCAG contrast ratio vs white: X.X:1 — AA PASS/FAIL — AAA PASS/FAIL
- WCAG contrast ratio vs black: X.X:1 — AA PASS/FAIL — AAA PASS/FAIL

My palette:
[LIST YOUR COLORS AND ROLES HERE]

My fonts:
[LIST YOUR FONTS HERE]

Include a type scale section: 12px / 16px / 20px / 24px / 32px / 48px / 64px / 96px with rem equivalents.

At the bottom, output a copyable <style> block with all CSS variables (:root { ... }).

Style brand-book.html itself using these variables — it should demonstrate the design system.
```

## Paso 2 — Generar ui-kit.html

```
Build ui-kit.html documenting my base components using Tailwind and the CSS variables from brand-book.html.

Include:
- Buttons: primary/secondary/ghost variants, 3 sizes (sm/md/lg)
- Trust bars with vertical color separators
- Section labels with horizontal rules (uppercase, letter-spacing)
- Typography specimens: h1–h4, body, caption — using --font-primary and --font-secondary
- Color swatches grid with contrast ratios displayed
- Form elements: input, select, textarea in default/focus/error states

Each component should show: component name, usage notes, and the Tailwind classes used.
Reference CSS variables from brand-book.html — no hardcoded values.
```

## Paso 3 — Auditoría de Color WCAG (opcional pero recomendado)

Ejecuta esto después de generar el brand book para detectar problemas de accesibilidad antes de construir:

```
Audit the color palette in brand-book.html for WCAG 2.1 compliance:

1. For all likely foreground/background combinations, calculate exact contrast ratios (2 decimal places)
2. Flag pairs that fail WCAG AA: 4.5:1 for normal text, 3:1 for large text and UI components
3. Simulate deuteranopia, protanopia, tritanopia — flag problematic combinations
4. For each failing pair, suggest the minimum hex adjustment to pass AA while staying within 10% hue deviation
5. Output: markdown table with columns: Combination | Ratio | AA Normal | AA Large | AAA | Color Blind Safe

External references:
- WebAIM Contrast Checker: https://webaim.org/resources/contrastchecker/
- ColorOracle (color blindness simulator): https://colororacle.org/
```

## Paso 4 — Animaciones de Scroll (opcional)

```
Add scroll animations to all cards and section titles using vanilla JS Intersection Observer.
Elements should fade in + slide up with 0.6s ease-out transitions, 100ms stagger between items.
Apply only to elements with [data-animate] attribute — opt-in, not global.
Do not use any animation library — vanilla JS only.
```

## Ejemplo — Paleta de Colores de mixt.care

Paleta bien estructurada con roles semánticos y variables CSS:

```css
:root {
  /* Colors */
  --color-primary: #5C1A2E;   /* Deep bordeaux — CTAs, buttons, active links */
  --color-dark: #3D2B1F;      /* Warm brown — body text, dark backgrounds */
  --color-accent: #B87333;    /* Copper — hover states, secondary highlights */
  --color-secondary: #6B5B8E; /* Soft violet — badges, illustrations */
  --color-light: #F5F0EA;     /* Cream — section backgrounds, cards */

  /* Typography */
  --font-primary: 'Geist', sans-serif;       /* Body text */
  --font-secondary: 'Newsreader', serif;     /* Emphasis, quotes */
  --font-display: 'Fraunces', serif;         /* Logo, display headings only */

  /* Type scale */
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.25rem;
  --text-xl: 1.5rem;
  --text-2xl: 2rem;
  --text-3xl: 3rem;
  --text-display: 6rem;        /* Desktop statement footer */
  --text-display-mobile: 3rem;
}
```

**Notas WCAG para esta paleta** (estimadas):
- Bordeaux sobre crema: ~8.2:1 — AA APROBADO
- Marrón sobre crema: ~9.1:1 — AA APROBADO
- Blanco sobre bordeaux: ~8.2:1 — AA APROBADO
- Cobre sobre blanco: ~3.1:1 — AA FALLA para texto normal (usar solo para componentes de UI u oscurecer a #9B5F20)
- Violeta sobre crema: ~4.8:1 — AA APROBADO

## Cuándo Usar Este Patrón

- Al construir un sitio de marketing, landing page o sitio web de producto con Claude Code
- Cuando necesitas diseño consistente a través de múltiples páginas generadas en diferentes sesiones
- Antes de comenzar trabajo de UI en cualquier proyecto con lineamientos de marca establecidos
- Para reemplazar documentación manual del sistema de diseño con una referencia interactiva y auto-demostrativa

## Limitaciones

- Efectivo para sitios estáticos/marketing y MVPs — bibliotecas de componentes complejas necesitan una herramienta de sistema de diseño apropiada (Storybook, Figma)
- El marco de tiempo de 2h asume que conoces tu intención de diseño antes de hacer prompts (colores, fuentes, dirección del layout)
- La auditoría WCAG de Claude es estimada — verifica pares críticos con WebAIM o una herramienta dedicada
