# Evaluación de Recurso: Boris Paillard — "Son site custom en 2h avec Claude Code"

**Fecha**: 2026-03-05
**Fuente**: [LinkedIn Pulse](https://www.linkedin.com/pulse/son-site-custom-en-2h-avec-claude-code-m%C3%A9thodes-et-prompts-paillard-7q8je/)
**Tipo**: Tutorial / Recorrido de workflow
**Autor**: Boris Paillard — ex instructor de Le Wagon, co-fundador de mixt.care
**Puntuación**: 3/5

---

## Resumen

Workflow para construir un sitio web personalizado en ~2h usando Claude Code, centrado en un enfoque "design-first". Tesis central: Claude Code ejecuta tu gusto de diseño — no lo reemplaza. Debes definir un sistema de diseño antes de hacer prompts, o cada página generada se desvía.

Método de cuatro pasos con prompts concretos publicados en el artículo:
1. **brand-book.html** — paleta de colores con roles semánticos, fuentes, variables CSS
2. **ui-kit.html** — componentes base documentados con Tailwind CSS
3. **Desarrollo completo del sitio** — animaciones de scroll, imágenes sticky, footers con declaraciones
4. **Formularios condicionales** (bonus) — formularios multi-paso basados en JSON con Google Apps Script

Proyecto concreto: mixt.care (dermatología personalizada). Stack: Tailwind CSS + vanilla JS (Intersection Observer).

---

## Justificación de la puntuación

**3/5 — Pertinente, integrar como ejemplo de campo.**

La metodología de cuatro pasos es estructuralmente sólida y los 4 prompts son específicos y utilizables. El insight central (archivos HTML de referencia como contexto persistente de Claude Code) no está documentado en la guía y es genuinamente reutilizable.

Sin embargo: sin cobertura WCAG/accesibilidad, sin diferenciación respecto a Cursor/Copilot, sin repositorio GitHub para verificar resultados, y sin discusión de mantenibilidad más allá del MVP. Las secciones técnicas de la guía necesitan fuentes más rigurosas.

---

## Brecha identificada → Acción tomada

**Brecha**: La guía no tenía documentación del patrón "Design Reference File" — mantener `brand-book.html` y `ui-kit.html` en la raíz del proyecto como archivos de contexto permanentes para Claude Code. Este patrón asegura coherencia de diseño en todas las páginas generadas sin necesidad de re-prompting.

**Acción**: Se agregó `examples/claude-md/design-reference-file.md` — un template independiente para el patrón, con:
- Estructura de proyecto recomendada
- Fragmento de CLAUDE.md para activar referencia automática al sistema de diseño
- Prompt para brand-book.html con auditoría WCAG integrada
- Prompt para documentación de ui-kit.html
- Prompt de auditoría de color (conformidad WCAG 2.1, simulación de daltonismo, sugerencias de corrección)

Sin cambios en `ultimate-guide.md` — el patrón se documenta como ejemplo, no se promueve a sección de la guía. La puntuación no justifica una ubicación central.

---

## Lo que el artículo NO cubre

- Accesibilidad WCAG / ratios de contraste para la paleta generada
- Mantenibilidad después del MVP de 2h (deuda técnica, evolución de componentes)
- Por qué Claude Code específicamente vs. Cursor o Copilot
- Sin repositorio GitHub ni código en vivo para verificar el output declarado

---

## Verificación de hechos

| Claim | Estado |
|-------|--------|
| Autor: Boris Paillard | Confirmado — firma en LinkedIn |
| Fecha: 5 de marzo de 2026 | Confirmado — `datePublished: 2026-03-05T08:14:35Z` |
| Proyecto: mixt.care (dermatología) | Confirmado — mencionado explícitamente |
| Plazo de 2h | Confirmado — título + cuerpo |
| Tamaños de fuente: 6rem escritorio / 3rem móvil | Confirmado — en el prompt de footer |
| Animaciones: 0.6s + 100ms stagger | Confirmado — en el prompt de Intersection Observer |
| 4 prompts publicados en el artículo | Confirmado — verificado en segunda obtención |
| "Co-fundador de Le Wagon" | Corrección — el artículo dice "lanzó un taller hace 10 años", no co-fundador |

---

## Decisión

**Integrar como ejemplo de campo.** El patrón "Design Reference File" (brand-book.html + ui-kit.html como contexto permanente del proyecto) es el único insight novel y reutilizable. Extraer como template de ejemplo independiente. No citar como fuente técnica primaria.
