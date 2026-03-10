---
name: landing-page-generator
description: Genera landing pages completas a partir de repositorios. Analiza README, funcionalidades y estructura para crear sitios estáticos siguiendo patrones establecidos. Usa para landing de nuevos proyectos, showcases open-source, portales de documentación.
tags: [landing-page, static-site, github-pages, marketing]
---

# Generador de Landing Pages

Genera una landing page completa, lista para deploy, a partir de cualquier repositorio analizando su documentación y estructura.

## Cuándo Usar Este Skill

- Crear una landing page para un repositorio de GitHub
- Generar sitios estáticos a partir de documentación existente
- Estandarizar landing pages entre múltiples proyectos
- Convertir contenido de README en páginas de marketing/showcase

## Qué Hace Este Skill

1. **Analizar Repositorio**: Leer README.md, CHANGELOG.md, package.json/VERSION, docs/, assets/
2. **Extraer Contenido**: Identificar título, tagline, funcionalidades, instalación, screenshots
3. **Mapear a Secciones**: Hero, Features, Install, FAQ, Footer (+ opcionales: Risk Banner, Pricing)
4. **Generar Landing**: Crear sitio estático completo (HTML + CSS + JS)
5. **Salida Lista para Deploy**: Incluir workflow de GitHub Actions para GitHub Pages

## Cómo Usar

### Uso Básico

```
/landing-page-generator from ~/path/to/repo
```

### Con Opciones

```
/landing-page-generator from ~/path/to/repo --risk-banner --pricing-table
```

### Opciones Disponibles

| Opción | Descripción | Por Defecto |
|--------|-------------|-------------|
| `--risk-banner` | Agregar banner prominente de advertencia/disclaimer arriba del fold | false |
| `--pricing-table` | Incluir sección de comparación de precios | false |
| `--screenshots <path>` | Ruta a la carpeta de screenshots | ./assets/ |
| `--theme [dark\|light]` | Variante de tema de color | dark |
| `--search` | Habilitar búsqueda Cmd+K | true |
| `--output <path>` | Directorio de salida | ./[repo-name]-landing/ |

## Flujo de Trabajo

### Paso 1: Análisis del Repositorio

Leer y analizar estos archivos del repo fuente:

```
README.md        → Fuente principal de contenido (título, tagline, funcionalidades, instalación)
CHANGELOG.md     → Información de versión, cambios recientes
package.json     → Número de versión, dependencias, metadatos
VERSION          → Fuente alternativa de versión
docs/            → Páginas de documentación adicional
assets/          → Screenshots, imágenes
LICENSE          → Tipo de licencia para badge
```

### Paso 2: Mapa de Extracción de Contenido

| Fuente | Sección Destino | Método de Extracción |
|--------|----------------|---------------------|
| Título/badges del README | Hero | Primer H1 + líneas de badges de shield.io |
| TL;DR del README | Tagline del Hero | Primer párrafo o blockquote después del título |
| Funcionalidades del README | Grilla de Features | Secciones H2/H3 con listas de viñetas |
| Instalación del README | Quick Start | Bloques de código con comandos shell |
| Uso del README | Ejemplos | Bloques de código con ejemplos |
| FAQ del README | FAQ | Patrones details/summary o H3+P |
| CHANGELOG | Novedades | Últimas 1-3 releases |
| assets/*.png | Screenshots | Sección de galería |

### Paso 3: Generación de Secciones

Generar estas secciones en orden:

1. **Header** (sticky)
   - Logo/nombre del proyecto
   - Links de navegación: Features, Install, FAQ
   - Acciones: Búsqueda (Cmd+K), GitHub Star, CTA principal

2. **Risk Banner** (si `--risk-banner`)
   - Estilo naranja/advertencia arriba del fold
   - Texto de disclaimer claro y visible
   - Link a sección de disclosure detallada

3. **Sección Hero**
   - Título del H1 del README
   - Tagline del TL;DR/primer párrafo
   - Badges de estadísticas (versión, licencia, plataforma)
   - CTAs: "Quick Start" (primario), "View on GitHub" (secundario)

4. **Arquitectura/Resumen** (si hay diagrama en el README)
   - Diagrama ASCII convertido a bloque estilizado
   - O tarjetas de resumen

5. **Grilla de Features**
   - 4-6 tarjetas de funcionalidades del README
   - Patrón ícono + título + descripción

6. **Tabla de Precios** (si `--pricing-table`)
   - Tabla de comparación de planes
   - Tabla de multiplicadores/uso si está presente

7. **Galería de Screenshots** (si existen assets)
   - Galería basada en tabs o carrusel
   - Descripciones del texto alt

8. **Sección Quick Start**
   - Comando de instalación en una línea (bloque de código destacado)
   - Pasos de configuración
   - Primer ejemplo de uso

9. **Disclosure de Riesgo** (si `--risk-banner`)
   - Sección completa de disclaimer
   - Consideraciones de ToS
   - Recomendaciones

10. **Sección FAQ**
    - Generada del FAQ del README o preguntas comunes
    - Patrón de details colapsables

11. **Proyectos Relacionados** (si hay links en el README)
    - Tarjetas vinculando a dependencias/repos relacionados

12. **Footer**
    - Links rápidos
    - Badge de licencia
    - Información de versión
    - Links de autor/repo

### Paso 4: Estructura de Salida

```
[project-name]-landing/
├── index.html              # Landing page principal
├── styles.css              # Hoja de estilos completa
├── search.js               # Funcionalidad de búsqueda Cmd+K
├── search-data.js          # Índice de búsqueda (FAQ, features)
├── favicon.svg             # Generado o copiado
├── robots.txt              # SEO
├── CLAUDE.md               # Instrucciones del proyecto
├── README.md               # Documentación del repo landing
├── assets/                 # Screenshots copiados
│   └── [copiados de fuente]
└── .github/
    └── workflows/
        └── static.yml      # Deploy a GitHub Pages
```

## Stack Tecnológico

- **Sin paso de build**: HTML + CSS + JS puros
- **Búsqueda**: MiniSearch cargado de forma lazy desde CDN con fallback
- **Deploy**: GitHub Pages vía Actions
- **Estilos**: CSS custom properties, responsive, tema oscuro por defecto
- **Accesibilidad**: Skip links, etiquetas ARIA, navegación por teclado

## Patrones CSS (de landings establecidas)

### Clases de Componentes

```css
/* Buttons */
.btn, .btn-primary, .btn-secondary, .btn-github-star, .btn-outline

/* Cards */
.feature-card, .comparison-card, .path-card

/* Layout */
.container, .features-grid, .hero, .section

/* Utilities */
.visually-hidden, .skip-link
```

### Variables CSS

```css
:root {
  --color-bg: #0d1117;
  --color-surface: #161b22;
  --color-border: #30363d;
  --color-text: #c9d1d9;
  --color-text-muted: #8b949e;
  --color-primary: #58a6ff;
  --color-success: #3fb950;
  --color-warning: #d29922;
  --color-danger: #f85149;
  --space-xs: 0.25rem;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;
  --radius: 6px;
}
```

## Ejemplo

**Usuario**: `/landing-page-generator from ~/projects/my-project --risk-banner --pricing-table`

**Salida**:

Crea `~/projects/my-project-landing/` con:
- Landing page completa mostrando el router multi-proveedor
- Banner prominente de riesgo ToS (naranja, arriba del fold)
- Tarjetas de proveedores (Anthropic, Copilot, Ollama)
- Tablas de precios del README
- Galería de screenshots
- Deploy a GitHub Pages listo

## Tips

- Siempre incluye `--risk-banner` para proyectos con consideraciones legales/ToS
- Los screenshots mejoran significativamente la calidad del landing - asegúrate de que assets/ esté poblado
- El skill preserva el idioma del README (inglés/francés/español)
- Revisa el FAQ generado - puede necesitar personalización
- Prueba el diseño responsive después de generar

## Casos de Uso Relacionados

- Showcases de proyectos open-source
- Portales de documentación
- Landing pages de productos
- Sitios de marketing de herramientas/utilidades

## Referencias

Consulta `references/landing-pattern.md` para documentación detallada del patrón.
Consulta `assets/` para templates y snippets reutilizables.
