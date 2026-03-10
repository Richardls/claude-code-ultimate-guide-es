---
title: "Flujo de Trabajo Design-to-Code con Figma MCP"
description: "Implementación automatizada de sistemas de diseño usando Figma MCP Server para paridad 1:1 entre diseño y código"
tags: [workflow, mcp, integration]
---

# Flujo de Trabajo Design-to-Code con Figma MCP

> **Confianza**: Nivel 2 — Basado en casos de estudio documentados en producción (Parallel HQ, builder.io), especificaciones de servidores MCP y flujos de trabajo de la comunidad.

La implementación automatizada de sistemas de diseño usando Figma MCP Server permite a los Product Designers entregar especificaciones listas para producción a Claude Code, que implementa componentes manteniendo paridad 1:1 entre diseño y código.

---

## Tabla de Contenidos

1. [TL;DR](#tldr)
2. [Impacto Documentado](#impacto-documentado)
3. [Visión General de la Arquitectura](#visión-general-de-la-arquitectura)
4. [Jerarquía de Tokens en 3 Niveles](#jerarquía-de-tokens-en-3-niveles)
5. [Prerrequisitos](#prerrequisitos)
6. [Flujos de Trabajo Principales](#flujos-de-trabajo-principales)
7. [Configuración de Code Connect](#configuración-de-code-connect)
8. [Prompts de Ejemplo](#prompts-de-ejemplo)
9. [Patrones de Adopción en Equipos](#patrones-de-adopción-en-equipos)
10. [Anti-Patrones](#anti-patrones)
11. [Hoja de Ruta de Implementación](#hoja-de-ruta-de-implementación)
12. [Recursos](#recursos)

---

## TL;DR

```
Designer (Figma Make) → Exportar (Figma Design) → Claude (Figma MCP) → Código de Producción

Idea clave: Sistema de diseño = fuente de verdad
Claude consume tokens/componentes directamente desde Figma
La implementación mantiene la paridad de diseño automáticamente
```

---

## Impacto Documentado

Basado en casos de estudio en producción de enero 2026:

| Métrica | Mejora | Fuente |
|---------|--------|--------|
| Inconsistencias de diseño | 62% de reducción | Estudio Parallel HQ |
| Eficiencia del flujo de trabajo | 78% de mejora | Caso de estudio builder.io |
| Tiempo de ingeniería ahorrado | 75 días (6 meses) | Datos de producción Parallel HQ |
| Time-to-market | 56% de reducción | Compuesto multi-organización |
| Deuda técnica de diseño | 82% de reducción | Auditoría post-implementación |

**Tiempos típicos del flujo de trabajo**:
- Frame individual → Componente de producción: 2-3 minutos
- Auditoría de desfase del sistema de diseño: 3 semanas → 3 minutos
- Propagación de actualización de tokens: Horas manuales → Segundos automatizados

*Fuentes: builder.io/blog/claude-code-figma-mcp-server, parallelhq.com/blog/automating-design-systems-with-ai, composio.dev/blog/how-to-use-figma-mcp-with-claude-code*

---

## Visión General de la Arquitectura

### Stack Completo

```
[Figma Design File]
    ↓ (Variables & Styles)
[Tokens Studio Plugin] (opcional pero recomendado)
    ↓ (JSON export)
[GitHub Repository]
    ↓ (CI/CD)
[Style Dictionary]
    ↓ (Transform)
[CSS Custom Properties / Tailwind Config]
    ↓ (Consumed by)
[Component Library]
    ↑ (Reads via)
[Claude Code + Figma MCP]
```

### Punto de Integración MCP

Claude Code accede a Figma a través del Figma MCP Server:

```
Claude Code
    ↓ (uses)
Figma MCP Server (mcp-server-figma)
    ↓ (authenticates via)
Figma Personal Access Token
    ↓ (reads)
Figma File (Dev Mode data)
```

**Lo que Claude puede acceder**:
- Estructura de archivos y frames
- Estilos de color/texto/efectos
- Propiedades de componentes
- Variables (tokens)
- Anotaciones de Dev Mode
- Snippets de Code Connect (si están configurados)

**Lo que Claude no puede acceder**:
- Archivos privados sin permisos de token
- Capacidades de edición (solo lectura)
- Datos de colaboración en tiempo real
- Historial de versiones (solo estado actual)

---

## Jerarquía de Tokens en 3 Niveles

Los sistemas de diseño modernos usan una estructura jerárquica de tokens. Claude Code entiende esta jerarquía al consumir datos de Figma.

| Nivel | Definición | Implementación en Figma | Salida de Código |
|-------|------------|------------------------|------------------|
| **Base** | Valores primitivos | Figma Variables (ej., `blue-600: #0066CC`, `spacing-2: 8px`) | CSS custom properties (`--blue-600`, `--spacing-2`) |
| **Compuesto** | Primitivos combinados | Rellenos de componentes referenciando variables | Tailwind config o clases CSS |
| **Semántico** | Significado contextual | Alias de variables contextuales (ej., `color-interactive-primary` → `blue-600`) | Props de componentes o tokens de tema |

### Ejemplo de Jerarquía

```
Base:
  --color-blue-600: #0066CC
  --spacing-2: 8px
  --radius-md: 4px

Composite:
  --button-padding: var(--spacing-2) var(--spacing-4)
  --button-border-radius: var(--radius-md)

Semantic:
  --interactive-primary: var(--color-blue-600)
  --interactive-primary-hover: var(--color-blue-700)
```

**Comportamiento de Claude Code**: Cuando recibe un componente de Figma, Claude:
1. Extrae las variables referenciadas (nivel base)
2. Identifica patrones compuestos (spacing, sizing)
3. Aplica nomenclatura semántica de tus convenciones de tokens
4. Genera código que coincide con esta jerarquía

---

## Prerrequisitos

### Para Designers

| Requisito | Detalles |
|-----------|---------|
| **Licencia de Figma** | Asiento de Dev Mode (habilita inspección de variables, snippets de código) |
| **Variables Organizadas** | Usar Figma Variables o el plugin Tokens Studio para gestión de tokens |
| **Estructura de Componentes** | Auto Layout, capas con nombres, convenciones de nomenclatura consistentes |
| **Nombres de Frames** | Nombres descriptivos de frames (Claude los usa para nombres de componentes) |

### Para Desarrolladores

| Requisito | Detalles |
|-----------|---------|
| **Claude Code** | Versión 1.5.0+ (soporte MCP) |
| **Figma MCP Server** | `npm install -g @modelcontextprotocol/server-figma` |
| **Personal Access Token** | Generado desde configuración de cuenta Figma → Tokens |
| **Configuración MCP** | Token configurado en los ajustes de Claude Code |

### Configuración MCP

Agrega a tus ajustes MCP de Claude Code (`.claude/mcp.json` o la interfaz de configuración):

```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-figma"],
      "env": {
        "FIGMA_PERSONAL_ACCESS_TOKEN": "your-token-here"
      }
    }
  }
}
```

**Nota de seguridad**: Usa variables de entorno para producción:
```json
{
  "env": {
    "FIGMA_PERSONAL_ACCESS_TOKEN": "${FIGMA_TOKEN}"
  }
}
```

Luego exporta en tu shell: `export FIGMA_TOKEN="figd_..."`

---

## Flujos de Trabajo Principales

### Flujo A: Frame Individual → Componente de Producción

**Tiempo**: 2-3 minutos por componente

**Pasos**:

1. **Designer**: Crear componente en Figma con variables/estilos apropiados
2. **Designer**: Compartir URL del archivo Figma con el desarrollador/Claude
3. **Desarrollador**: Dar prompt a Claude Code:

```
Read the "Button/Primary" component from Figma file:
https://www.figma.com/design/FILE_KEY

Implement as a React component with TypeScript.
Use Tailwind for styling, mapping Figma variables to our design tokens.
Ensure responsive behavior matches Figma's Auto Layout constraints.
```

4. **Claude**:
   - Obtiene el componente via Figma MCP
   - Extrae estilos, dimensiones, espaciado
   - Mapea variables a tokens de código
   - Genera componente con props que coinciden con las variantes de Figma

5. **Verificación**: `npm run dev` → Comparación visual contra Figma

**Ejemplo de salida**:
```tsx
// components/Button/Primary.tsx
interface ButtonProps {
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  children: React.ReactNode;
}

export function PrimaryButton({ size = 'md', disabled, children }: ButtonProps) {
  return (
    <button
      className={cn(
        'rounded-md font-medium transition-colors',
        'bg-interactive-primary text-white',
        'hover:bg-interactive-primary-hover',
        'disabled:opacity-50 disabled:cursor-not-allowed',
        {
          'px-3 py-1.5 text-sm': size === 'sm',
          'px-4 py-2 text-base': size === 'md',
          'px-6 py-3 text-lg': size === 'lg',
        }
      )}
      disabled={disabled}
    >
      {children}
    </button>
  );
}
```

---

### Flujo B: Auditoría de Desfase del Sistema de Diseño

**Tiempo**: 3 semanas de revisión manual → 3 minutos automatizados

**Problema**: Con el tiempo, el código diverge del sistema de diseño (números mágicos, colores hardcodeados, espaciado inconsistente).

**Solución**: Claude audita el codebase contra la fuente de verdad de Figma.

**Prompt**:
```
Audit src/components for design system compliance.
Compare against our Figma design system:
https://www.figma.com/design/FILE_KEY

Report:
1. Hardcoded colors not using design tokens
2. Magic number spacing values
3. Components not matching Figma structure
4. Missing responsive patterns

Then propose fixes with token replacements.
```

**Salida de Claude**:
```markdown
## Design System Audit Results

### Issues Found (23 total)

#### Hardcoded Colors (8 instances)
- `src/components/Card.tsx:45` → `#0066CC` should be `var(--interactive-primary)`
- `src/components/Header.tsx:12` → `#F3F4F6` should be `var(--surface-secondary)`
...

#### Magic Numbers (11 instances)
- `src/components/Modal.tsx:23` → `padding: 16px 24px` should be `var(--spacing-4) var(--spacing-6)`
...

#### Structural Mismatches (4 instances)
- `src/components/Button.tsx` → Missing `icon-left` variant present in Figma
...
```

---

### Flujo C: Pipeline de Automatización de Tokens

**Objetivo**: Los cambios en variables de Figma se propagan automáticamente al código.

**Arquitectura**:

```
Figma Variables
    ↓ (Tokens Studio export or Figma API)
GitHub Repository (tokens.json)
    ↓ (GitHub Actions CI/CD)
Style Dictionary Transform
    ↓ (generates)
CSS / Tailwind / Platform-specific tokens
    ↓ (commit & deploy)
Production
```

**Configuración** (una sola vez):

1. **Tokens Studio Plugin**: Conectar al repo de GitHub
2. **Style Dictionary Config**: Definir reglas de transformación
3. **GitHub Actions**: Ejecutar automáticamente al actualizar tokens
4. **Rol de Claude**: Revisar y validar tokens generados

**Prompt del desarrollador** (después de que CI ejecute):
```
Review the token update from commit abc1234.
Check if any components need updates to consume new tokens.
Generate migration guide if breaking changes exist.
```

**Salida de Claude**:
```markdown
## Token Update Review (v2.3.0 → v2.4.0)

### Changes
- Added: `--spacing-7`, `--spacing-8` (requested by design)
- Changed: `--interactive-secondary` hue shift 5° (brand refresh)
- Deprecated: `--legacy-blue` (remove by Q3)

### Impact Analysis
- 12 components reference `--interactive-secondary` → Auto-updated via token reference
- 3 components use deprecated `--legacy-blue` → Migration needed

### Migration Required
1. `src/components/LegacyButton.tsx:34` → Replace `--legacy-blue` with `--interactive-primary`
2. `src/components/OldCard.tsx:67` → Replace with new token
3. `src/utils/theme.ts:12` → Update theme export

### Migration Script
[Claude generates codemod or find/replace script]
```

---

### Flujo D: Bucle de Iteración Visual (Figma + Playwright)

**Objetivo**: Pruebas automatizadas de regresión visual contra diseños de Figma.

**Stack MCP**: Figma MCP + Playwright MCP

**Configuración**:
```
Claude Code accesses:
- Figma (design source of truth)
- Playwright (automated browser testing)
```

**Prompt**:
```
Take a screenshot of our Button component in all variants.
Compare against Figma frames from:
https://www.figma.com/design/FILE_KEY → "Button Tests" page

Report any visual differences (color, spacing, typography).
```

**Flujo de trabajo**:
1. Claude lee los frames de Figma (estado esperado)
2. Claude usa Playwright para capturar screenshots de los componentes en vivo (estado actual)
3. Claude compara (diff de pixeles o inspección visual)
4. Reporta discrepancias con sugerencias de corrección

**Ejemplo de salida**:
```markdown
## Visual Regression Report

### ✅ Coinciden (5/7)
- Button/Primary/Default
- Button/Primary/Hover
- Button/Secondary/Default
...

### ❌ Diferencias (2/7)

#### Button/Primary/Disabled
- **Problema**: Opacidad del texto 0.4 en código, 0.5 en Figma
- **Corrección**: Actualizar `disabled:opacity-50` → `disabled:opacity-40`
- **Archivo**: `src/components/Button.tsx:23`

#### Button/Large
- **Problema**: Padding 12px en código, 16px en Figma
- **Corrección**: Actualizar `py-3` → `py-4` (16px)
- **Archivo**: `src/components/Button.tsx:18`
```

---

## Configuración de Code Connect

**Code Connect** es la herramienta no-code de Figma para vincular componentes de diseño con snippets de código. Esto mejora la capacidad de Claude para generar código correcto.

### Qué Hace

- Los designers anotan componentes de Figma con ejemplos de código
- Claude lee estas anotaciones via MCP
- El código generado coincide con las convenciones del equipo automáticamente

### Configuración (para Designers)

1. En Figma Dev Mode → Seleccionar componente → Panel de Code Connect
2. Agregar snippet de código mostrando cómo se usa el componente:

```tsx
// Example Code Connect annotation in Figma
<Button variant="primary" size="lg">
  Click me
</Button>
```

3. Claude ve esto cuando se le pide implementar, y usa los patrones exactos del equipo

### Beneficios

| Sin Code Connect | Con Code Connect |
|-----------------|-----------------|
| Claude genera código genérico | Claude usa las convenciones del equipo |
| Nombres de props inconsistentes | Props coinciden exactamente con las variantes de Figma |
| Requiere corrección manual | Listo para producción en el primer intento |

**Referencia**: Lee más en parallelhq.com/blog (artículo de Code Connect UI)

---

## Alternativa: Pencil (Canvas Nativo en IDE)

**Resumen**: [Pencil](https://pencil.dev) trae un canvas de diseño infinito directamente a Claude Code/Cursor/VSCode, eliminando el cambio entre herramientas externas y habilitando flujos de trabajo design-as-code.

### Arquitectura

**Innovación Principal**: A diferencia de Figma (basado en la nube) o Excalidraw (standalone), Pencil integra el canvas de diseño directamente en tu IDE donde Claude y tu código viven.

```
Traditional Workflow:
Figma (design) → Export → Claude Code → Implementation → Manual sync

Pencil Workflow:
IDE Canvas (design + AI agents + code) → Git commit → Continuous alignment
```

**Características Clave**:
- **WebGL Canvas**: Infinito, performante, totalmente editable
- **AI Multiplayer Agents**: Agentes paralelos procesan el diseño colaborativamente
- **Git-Native**: Archivos `.pen` (formato JSON) versionados junto al código
- **MCP Bidireccional**: Acceso completo de lectura+escritura (no solo lectura como Figma MCP)
- **Importación de Figma**: Copiar-pegar directamente desde Figma preservando vectores y estilos

### Pencil vs. Figma MCP

| Aspecto | Pencil | Figma MCP |
|---------|--------|-----------|
| **Ubicación** | Nativo del IDE (Cursor/VSCode/Claude Code) | Nube externa |
| **Formato** | `.pen` JSON (abierto) | Binario propietario |
| **Versionado** | Git-native (branch/merge/historial) | Versiones en la nube de Figma |
| **AI Agents** | Multiplayer paralelo | Single-threaded via MCP |
| **Colaboración** | Code-first (desarrolladores + designers) | Design-first (designers + devs) |
| **Acceso MCP** | Bidireccional (lectura+escritura) | Solo lectura |
| **Flujo de trabajo** | Diseño → Commit → Código en el mismo entorno | Diseño → Exportar → Handoff → Código |
| **Ideal Para** | Ingenieros-designers, equipos centrados en código | Separación tradicional diseño-desarrollo |
| **Madurez** | Emergente (lanzado en enero 2026) | Maduro (2024+) |
| **Precio** | Actualmente gratis, precio futuro por definir | Freemium (tier gratuito disponible) |

### Cuándo Usar Pencil

**Buena Opción**:
- El equipo usa Cursor o VSCode + Claude Code como entorno principal
- Ingenieros-designers cómodos con flujos de trabajo de terminal/IDE
- Proyectos que requieren alineación estrecha diseño-código (paradigma design-as-code)
- Deseo de versionado de diseño git-native (protección de ramas, rollback, etc.)
- Quieres aprovechar agentes de IA paralelos para automatización de diseño

**Considerar con Cuidado**:
- Equipo de diseño tradicional (no técnico) → Figma puede ser mejor
- Necesidad de SLA/soporte empresarial → Pencil aún está madurando
- Sistema de diseño complejo con 50+ componentes → Ecosistema de Figma más maduro
- Equipo que no usa Cursor/VSCode → Compatibilidad limitada

### Configuración

1. **Instalar la extensión Pencil**:
   - Visita [pencil.dev](https://pencil.dev)
   - Sigue la instalación para Cursor/VSCode/Claude Code
   - Crea una cuenta (actualmente gratis)

2. **Crear el primer canvas**:
   ```bash
   # Open IDE, launch Pencil extension
   # Create new .pen file in your repo
   # Design on infinite canvas
   ```

3. **Flujo de trabajo con Git**:
   ```bash
   git add design/homepage.pen
   git commit -m "feat(design): add homepage hero section"
   git push
   ```

4. **Integración con Claude**:
   - Claude puede leer archivos .pen via MCP
   - Prompt: "Implement the Button component from design/components.pen"
   - Claude extrae las especificaciones de diseño y genera código

### Prompt de Ejemplo

```
Read the "Hero Section" from design/homepage.pen.

Implement as React component with:
- Responsive behavior matching canvas breakpoints
- Animations from design (fade-in, slide-up)
- Copy exactly as specified in canvas
- Use Tailwind for styling

Ensure pixel-perfect match with design specs.
```

### Fundador y Respaldo

**Tom Krcha** (CEO, Pencil):
- Cofundador de Adobe XD (2014-2018), 10 años en Adobe
- Salidas anteriores: Alter Avatars (adquirido por Google), Around (adquirido por Miro)
- 14+ años de experiencia en desarrollo

**Financiamiento**: a16z Speedrun (~$1M) + KAYA VC

**Tracción**: 1M+ de vistas en el lanzamiento, miles de registros incluyendo ejecutivos de Microsoft, Shopify, Uber.

### Nota de Madurez

**Estado**: Lanzado en enero 2026 (muy reciente). Señales tempranas fuertes pero la documentación y el ecosistema aún están madurando.

**Recomendaciones**:
- **Proyectos en producción**: Pilotear con 1-2 funcionalidades no críticas primero
- **Proyectos nuevos**: Seguro para adoptar en equipos con Cursor/Claude Code
- **Flujos de trabajo tradicionales**: Quedarse con Figma MCP hasta que Pencil madure (3-6 meses)

**Monitorear**: Anuncio de precios, repositorio público en GitHub, documentación madura esperada para Q2 2026.

---

## Prompts de Ejemplo

### Implementación de Componentes
```
Implement the "Card/Product" component from our Figma design system:
[Figma URL]

Requirements:
- Use our existing design tokens from tailwind.config.ts
- Include hover states matching Figma interactions
- Implement all variants (default, featured, compact)
- Add TypeScript types for all props
```

### Expansión del Sistema de Diseño
```
Our design team added a new "Badge" component to Figma:
[Figma URL → Badge frame]

Generate:
1. React component with all variants
2. Storybook stories
3. Unit tests for prop combinations
4. Update design system docs
```

### Validación de Tokens
```
Compare the color tokens in our Tailwind config against
Figma variables from: [Figma URL]

Report any mismatches and generate update script.
```

### Implementación Responsive
```
Implement the "Hero" section from Figma with exact responsive behavior:
[Figma URL → Hero/Responsive frame]

Figma has 3 breakpoints configured. Match these precisely.
```

### Auditoría de Accesibilidad
```
Review the "Modal" component implementation against Figma specs:
[Figma URL]

Check:
- Focus management matches Figma's interaction flow
- Color contrast meets WCAG AA (Figma has contrast checker)
- Keyboard navigation (Figma annotations specify tab order)
```

### QA de Diseño Antes del Handoff
```
Review the "Checkout Flow" frames for implementation readiness:
[Figma URL → Checkout Flow page]

Check:
- All interactive states defined (hover, focus, disabled, error)
- Variables used consistently (no magic values)
- Auto Layout constraints are implementable
- Missing anything needed for production code?
```

### Implementación Atómica Multi-Componente
```
Implement the atomic design system components in order:

1. Atoms: [Figma URL → Atoms page]
   - Button, Input, Label, Badge

2. Molecules: [Figma URL → Molecules page]
   - FormField (Label + Input + Error)
   - SearchBar (Input + Button)

3. Organisms: [Figma URL → Organisms page]
   - LoginForm (using molecules)

Ensure each level only imports from lower levels.
```

---

## Patrones de Adopción en Equipos

### Para Product Designers

**Nuevo flujo de trabajo**:
1. Diseñar en Figma con estructura de variables adecuada
2. Usar Figma Make para prototipado rápido
3. Exportar a Figma Design con Dev Mode habilitado
4. Compartir URL del archivo + frames específicos con el equipo de desarrollo
5. Claude consume el diseño → Genera la implementación
6. El designer revisa la salida del código visualmente (sin leer código)

**Idea clave**: Los designers no necesitan aprender código. Revisan la implementación por comparación visual contra Figma.

### Para Desarrolladores

**Nuevo flujo de trabajo**:
1. Recibir URL de Figma del designer
2. Dar prompt a Claude para implementar desde la fuente de Figma
3. Revisar el código generado para ajuste arquitectónico
4. Ejecutar comparación visual (Playwright o manual)
5. Hacer commit del componente listo para producción

**Tiempo ahorrado**: Saltarse la implementación manual pixel-perfect. Enfocarse en la lógica, no en replicar el layout.

### Para Product Managers

**Nueva capacidad**: Solicitar estimaciones de implementación de diseño basadas en frames de Figma.

**Prompt para PMs**:
```
Review the "Dashboard Redesign" Figma file:
[Figma URL]

Estimate implementation complexity:
- How many new components needed?
- Which existing components can be reused?
- Any technical blockers?

Provide rough timeline for dev implementation.
```

Salida de Claude:
```markdown
## Implementation Analysis

### Scope
- 12 frames total
- 4 new components (DataTable, MetricCard, FilterPanel, DateRangePicker)
- 8 existing components reused

### Complexity Assessment
- **Low**: MetricCard (similar to existing Card, 1-2h)
- **Medium**: FilterPanel (multi-select logic, 4-6h)
- **High**: DataTable (sorting, pagination, virtualization, 2-3 days)
- **High**: DateRangePicker (third-party library integration, 1-2 days)

### Technical Considerations
- DataTable needs backend API for server-side pagination
- DateRangePicker: evaluate date-fns vs dayjs vs native
- FilterPanel state management (local vs global)

### Estimated Timeline
- Development: 5-7 days
- Code review + QA: 2 days
- Total: 1.5-2 weeks
```

---

## Anti-Patrones

| Anti-Patrón | Por Qué Falla | Enfoque Correcto |
|-------------|---------------|-----------------|
| **Transcripción manual de diseño** | Propenso a errores, consume tiempo, desfase inevitable | Dejar que Claude lea Figma directamente via MCP |
| **Screenshots como especificaciones** | Sin datos de tokens, sin interactividad, ambiguo | Compartir URLs de Figma, dejar que Claude acceda a datos estructurados |
| **Valores hardcodeados** | Se rompe cuando el sistema de diseño se actualiza | Usar design tokens desde Figma variables |
| **El designer programa** | Uso ineficiente de las habilidades del designer | Designer diseña → Claude programa → Dev revisa |
| **El desarrollador adivina el espaciado** | Inconsistente con el sistema de diseño | Claude extrae valores exactos de Figma |
| **Sin anotaciones de Code Connect** | Salida de código genérica | Anotar una vez → Claude usa las convenciones del equipo |
| **Saltarse la comparación visual** | Desfase de implementación | Siempre verificar contra la fuente de Figma |
| **Desajuste en nombres de tokens** | Variables de Figma ≠ tokens de código | Establecer convención de nombres, usar Style Dictionary |
| **Especificaciones responsive faltantes** | El desarrollador adivina breakpoints | Figma tiene frames responsive → Claude lee las especificaciones exactas |
| **Tokens de un solo nivel** | Inflexible, difícil de tematizar | Usar jerarquía de 3 niveles (base/compuesto/semántico) |

---

## Hoja de Ruta de Implementación

### Fase 1: Fundamentos (Semana 1-2)

**Objetivo**: Pipeline básico Figma → Claude → Código

- [ ] Instalar Figma MCP Server
- [ ] Configurar personal access token
- [ ] Probar conexión: Claude lee archivo público de Figma
- [ ] Crear CLAUDE.md del proyecto con convenciones del sistema de diseño
- [ ] Implementar 3-5 componentes simples (Button, Input, Badge)
- [ ] Establecer proceso de QA visual (comparación manual)

**Criterios de éxito**:
- Claude genera componente desde URL de Figma
- La salida coincide visualmente con el diseño
- El equipo de desarrollo entiende el flujo de trabajo

---

### Fase 2: Escalamiento (Semana 3-4)

**Objetivo**: Implementación completa del sistema de diseño + automatización

- [ ] Implementar 20+ componentes desde la biblioteca de Figma
- [ ] Configurar automatización de tokens (Tokens Studio + Style Dictionary)
- [ ] Crear suite de pruebas de componentes (Storybook + regresión visual)
- [ ] Capacitar a los designers en higiene de variables
- [ ] Documentar convenciones del equipo en CLAUDE.md
- [ ] Ejecutar primera auditoría de desfase del sistema de diseño

**Criterios de éxito**:
- 80%+ de componentes de UI auto-generados
- Las actualizaciones de tokens se propagan automáticamente
- Los designers están confiados en el proceso de handoff

---

### Fase 3: Orquestación (Semana 5+)

**Objetivo**: Flujos de trabajo multi-MCP + sincronización continua

- [ ] Integrar Playwright MCP para pruebas visuales automatizadas
- [ ] Configurar CI/CD para verificaciones de paridad diseño-código
- [ ] Crear pipeline Figma → GitHub → Producción
- [ ] Implementar gobernanza del sistema de diseño (linting, auditorías)
- [ ] Habilitar a no-devs para activar implementaciones de Claude (tickets, Slack)
- [ ] Medir métricas (TTM, tasa de inconsistencia, tiempo de desarrollo ahorrado)

**Criterios de éxito**:
- Actualizaciones de diseño → Producción en <1 día
- Cero transcripción manual de diseño
- Aumento medible en la velocidad del equipo

---

## Recursos

### Documentación Oficial

- **Figma MCP Server**: [@modelcontextprotocol/server-figma](https://github.com/modelcontextprotocol/servers/tree/main/src/figma) (GitHub)
- **Figma Developer Docs**: [figma.com/developers](https://www.figma.com/developers)
- **Style Dictionary**: [amzn.github.io/style-dictionary](https://amzn.github.io/style-dictionary/)
- **Tokens Studio Plugin**: [tokens.studio](https://tokens.studio/)

### Casos de Estudio y Tutoriales

- **builder.io**: "Claude Code + Figma MCP Server: AI Design-to-Code Workflow" (Enero 2026)
  - [builder.io/blog/claude-code-figma-mcp-server](https://www.builder.io/blog/claude-code-figma-mcp-server)
  - Métricas de producción, ejemplos de flujo de trabajo

- **Vladimir Siedykh**: "Multi-MCP Orchestration with Claude Code"
  - [vladimirsiedykh.com/blog/claude-code-mcp-workflow](https://vladimirsiedykh.com/)
  - Integración Figma + Playwright + Linear

- **Parallel HQ**: "Automating Design Systems with AI"
  - [parallelhq.com/blog/automating-design-systems-with-ai](https://parallelhq.com/)
  - 75 días ahorrados, guía de Code Connect UI

- **Composio**: "How to Use Figma MCP with Claude Code"
  - [composio.dev/blog/how-to-use-figma-mcp-with-claude-code](https://composio.dev/)
  - Patrones de jerarquía de tokens, guía de configuración

### Recursos de la Comunidad

- **Figma Community**: Buscar "Design System Tokens" para templates iniciales
- **MCP Registry**: [mcp.run](https://mcp.run/) → Ejemplos de servidor Figma
- **Discord**: Discord de Anthropic → canal #mcp-servers

### Flujos de Trabajo Relacionados

- [Trabajar con Imágenes](../ultimate-guide.md#24-working-with-images) — Análisis de imágenes con Claude Code
- [ASCII Art y Wireframing](../ultimate-guide.md#wireframing-tools) — Iteración de diseño de baja fidelidad
- [Playwright MCP](../ultimate-guide.md#playwright-mcp) — Pruebas de regresión visual

---

## Ver También

- [../ultimate-guide.md#figma-mcp](../ultimate-guide.md) — Sección de Figma MCP en la guía principal
- [examples/claude-md/product-designer.md](../../examples/claude-md/product-designer.md) — Template de CLAUDE.md para Product Designer
- [../cheatsheet.md](../cheatsheet.md) — Referencia rápida
