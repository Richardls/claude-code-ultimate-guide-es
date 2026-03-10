---
title: "Remotion + Claude Code Quickstart"
description: "Inicio rápido de 15 minutos para crear videos programáticos con Remotion y Claude Code"
tags: [tutorial, workflow, integration]
---

# Remotion + Claude Code Quickstart

**Objetivo**: Crear tu primer video programático con Remotion y Claude Code en 15 minutos.

**Nivel**: Principiante en React (conocimientos básicos suficientes)

---

## Prerrequisitos

| Requerido | Versión mínima | Verificación |
|--------|-----------------|--------------|
| **Node.js** | 18+ | `node --version` |
| **npm** | 8+ | `npm --version` |
| **Claude Code** | 2.1+ | `claude --version` |
| **Bases de React** | Sintaxis JSX | Conocer `<div>`, `props`, `useState` |

**Tiempo estimado**: 15-20 minutos (primera vez)

---

## Paso 1: Instalación de los Remotion Skills

### Opción A: Vía skills.sh (Recomendado)

```bash
# En una nueva carpeta de proyecto
mkdir my-remotion-test && cd my-remotion-test

# Instalar los skills de Remotion para Claude Code
npx skills add remotion-dev/skills
```

**Resultado esperado**:
```
✓ Skills added to .claude/skills/
  - remotion-best-practices
  - remotion-animations
  - remotion-audio
  [... 20+ skills instalados]
```

### Opción B: Manual (si skills.sh no está disponible)

```bash
# Clonar el repo de skills directamente
git clone https://github.com/remotion-dev/skills.git .claude/skills/remotion
```

---

## Paso 2: Crear tu primer proyecto Remotion

### Vía Claude Code (método recomendado)

Lanza Claude Code y usa este prompt:

```
Create a new Remotion project for a simple 5-second video with:
- A fade-in title "Hello Remotion"
- Background gradient (blue to purple)
- Smooth animation

Use npx create-video to scaffold the project.
```

**Lo que Claude va a hacer**:
1. Ejecutar `npx create-video@latest my-video`
2. Generar el boilerplate de Remotion
3. Crear un componente React para tu video
4. Configurar `remotion.config.ts`

### Resultado esperado

```
my-remotion-test/
├── src/
│   ├── Root.tsx           # Entry point
│   ├── HelloWorld.tsx     # Tu composición de video
│   └── ...
├── public/
├── package.json
└── remotion.config.ts
```

---

## Paso 3: Previsualizar tu video

### Lanzar el studio de Remotion

```bash
npm start
```

**Resultado**: Un servidor local se inicia en `http://localhost:3000`

**Interfaz del Studio**:
- Timeline interactivo (scrub para ver los frames)
- Vista previa en vivo de tu composición
- Controles de reproducción
- Panel de props (modificar los parámetros en tiempo real)

### Probar las modificaciones

En `src/HelloWorld.tsx`, modifica el texto:

```tsx
<h1 style={{fontSize: 100}}>Hello Remotion!</h1>
```

**Hot reload** -> Cambio visible inmediatamente en el studio.

---

## Paso 4: Renderizar tu video

### Comando básico

```bash
npm run build
```

**Lo que sucede**:
1. Remotion compila tu código React
2. Genera cada frame (30 fps x duración = 150 frames para 5s)
3. FFmpeg codifica los frames en MP4
4. Salida: `out/video.mp4`

### Opciones de renderizado avanzadas

```bash
# Alta calidad (1080p, 60fps)
npx remotion render src/index.ts HelloWorld out/video.mp4 \
  --width 1920 \
  --height 1080 \
  --fps 60

# Formato GIF
npx remotion render src/index.ts HelloWorld out/video.gif \
  --image-format png
```

---

## Paso 5: Iterar con Claude Code

### Prompts efectivos

**Ejemplo 1: Agregar una animación**
```
Add a smooth scale animation to the title:
- Start at scale 0.8
- End at scale 1.0
- Use spring physics with config {damping: 20}
```

**Ejemplo 2: Agregar audio**
```
Add background music to the video:
- Use a public domain track from /public/music.mp3
- Fade in over 1 second
- Volume at 0.5
```

**Ejemplo 3: Secuencias múltiples**
```
Create a 3-scene video:
1. Intro (0-2s): Logo fade in
2. Main (2-8s): Product showcase with transitions
3. Outro (8-10s): Call to action text
```

### Patrón eficiente con Claude Code

```
1. Describe lo que quieres (lenguaje natural)
   └─ Claude genera el JSX + animaciones

2. Preview en el Studio
   └─ Verificar visualmente

3. Iterar con feedback específico
   └─ "Make the transition slower"
   └─ "Change color to #FF6B35"

4. Renderizar video final
   └─ npm run build
```

---

## Solución de Problemas

### Problema: "Command not found: remotion"

**Solución**:
```bash
# Instalar globalmente
npm install -g @remotion/cli

# O usar npx
npx remotion --version
```

### Problema: "React is not defined"

**Solución**: Verificar que `react` y `react-dom` estén en `package.json`:
```bash
npm install react react-dom
```

### Problema: Error de FFmpeg durante el renderizado

**Solución**: Instalar FFmpeg:
```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt-get install ffmpeg

# Windows
choco install ffmpeg
```

### Problema: Claude genera código que no compila

**Causa**: Skills no cargados correctamente.

**Solución**:
```bash
# Verificar que .claude/skills/ exista
ls -la .claude/skills/remotion

# Recargar los skills
claude --reload-skills
```

### Problema: Video renderizado pero pantalla negra

**Depuración**:
1. Verificar la consola del Studio (F12)
2. Buscar errores de TypeScript
3. Verificar que `<Composition>` tenga las props correctas:
   ```tsx
   <Composition
     id="HelloWorld"
     component={HelloWorld}
     durationInFrames={150}  // 5s × 30fps
     fps={30}
     width={1920}
     height={1080}
   />
   ```

---

## Métricas de Éxito

Después de este inicio rápido, deberías tener:

- Proyecto Remotion funcional (estructura scaffoldeada)
- Video de prueba renderizado (MP4 en `out/`)
- Comprender el flujo de trabajo Claude -> Preview -> Render
- 1-2 animaciones creadas vía prompts de Claude

**Tiempo de renderizado típico** (video de 5s, 1080p):
- MacBook Pro M1: ~10-15 segundos
- Intel i5: ~30-45 segundos
- Cloud (GitHub Actions): ~60-90 segundos

---

## Próximos Pasos

### Nivel intermedio

1. **Agregar assets**:
   ```
   Claude, import an image from /public/logo.png and animate it rotating 360°
   ```

2. **Videos basados en datos**:
   ```tsx
   // Generar 100 videos a partir de un dataset
   const data = [{name: "John", score: 95}, ...];
   npx remotion render --props='{"data": data}'
   ```

3. **Composiciones complejas**:
   ```
   Create a video with 3 scenes using <Sequence>:
   - Scene 1: Intro (0-30 frames)
   - Scene 2: Content (30-150 frames)
   - Scene 3: Outro (150-180 frames)
   ```

### Recursos

| Recurso | URL | Tipo |
|-----------|-----|------|
| **Remotion Docs** | [remotion.dev/docs](https://www.remotion.dev/docs/) | Documentación oficial |
| **Agent Skills Repo** | [github.com/remotion-dev/skills](https://github.com/remotion-dev/skills) | GitHub |
| **Discord Community** | [remotion.dev/discord](https://www.remotion.dev/discord) | Soporte de la comunidad (~1.5K miembros) |
| **Examples Gallery** | [remotion.dev/showcase](https://www.remotion.dev/showcase) | Inspiración |

---

## Casos de Uso Validados

| Caso de Uso | Ejemplo | Dificultad |
|----------|---------|------------|
| **Product demos** | Feature walkthrough con highlights | ⭐⭐ |
| **YouTube intros** | Logo animado + title card | ⭐ |
| **Data viz** | Gráficos animados, infografías | ⭐⭐⭐ |
| **Social media** | Instagram stories, templates de TikTok | ⭐⭐ |
| **Videos explicativos** | Tutoriales step-by-step animados | ⭐⭐⭐⭐ |

**Casos de éxito**: Icon.me ($5M ARR), Submagic ($8M ARR), Crayo ($500K/mes)

---

## Limitaciones Importantes

1. **Se requiere conocimiento de React**: Claude ayuda, pero entender JSX = esencial para depurar
2. **Curva de aprendizaje**: Primeros videos = 2-4h. Dominio = 2-4 semanas
3. **Costos**: Licencia comercial (>3 personas) + Claude API + cómputo para renderizado
4. **No es un reemplazo de After Effects**: Paradigma diferente (código vs timeline)

---

## Ejemplo Completo de Sesión

```bash
# 1. Setup
mkdir remotion-demo && cd remotion-demo
npx skills add remotion-dev/skills

# 2. Prompt en Claude Code
claude

> Create a 10-second countdown timer video:
> - Large numbers (1-10) centered
> - Each number appears for 1 second
> - Use spring animations for each transition
> - Background gradient that changes color per number
> - Add a "beep" sound effect on each number change

# Claude genera el código...

# 3. Preview
npm start
# Abrir http://localhost:3000

# 4. Ajustes
> Make the spring animation bouncier (increase damping to 40)
> Change gradient colors to warm tones (orange to red)

# 5. Renderizar final
npm run build

# Resultado: out/video.mp4 (10 segundos, 300 frames)
```

**Duración total de la sesión**: ~25 minutos (incluyendo iteraciones)

---

## Checklist antes de producción

- [ ] Probar el renderizado completo (no solo preview)
- [ ] Verificar el rendimiento (watch mode vs producción)
- [ ] Validar los assets (licencias, resolución, formatos)
- [ ] Prever los costos de renderizado (cloud vs local)
- [ ] Documentar los props dinámicos (para casos de uso basados en datos)
- [ ] Configurar CI/CD si hay generación automática (GitHub Actions + Remotion Lambda)

---

## Recursos Complementarios

### Top 3 Esenciales (Empieza Aquí)

| Recurso | Tipo | URL | Por qué |
|-----------|------|-----|----------|
| **Official Resources** | Hub central | [remotion.dev/docs/resources](https://www.remotion.dev/docs/resources) | 50+ templates, integraciones, efectos |
| **Fireship Tutorial** | Video (8min) | [This video was made with code](https://www.youtube.com/watch?v=deg8bOoziaE) | Intro ultra-rápida, 1M+ vistas |
| **Discord Community** | Soporte en vivo | [Remotion Discord](https://discord.com/servers/remotion-809501355504959528) | 5.6K+ miembros, bot IA integrado |

### Tutoriales Escritos Recomendados

| Artículo | Nivel | URL | Especialidad |
|---------|--------|-----|-----------|
| **ClipCat Beginner's Guide** | Principiante | [Create Videos Programmatically](https://www.clipcat.com/blog/create-videos-programmatically-using-react-a-beginners-guide-to-remotion/) | Instalación paso a paso |
| **Prismic Tutorial** | Principiante | [Learn to Create Videos](https://prismic.io/blog/create-videos-with-code-remotion-tutorial) | Fundamentos completos |
| **SitePoint Introduction** | Intermedio | [Remotion Tutorial](https://www.sitepoint.com/remotion-create-animated-videos-using-html-css-react/) | Data fetching, componentes |

### Tutoriales en Video por Objetivo

**Empezar rápidamente** (15 min):
- [Fireship - This video was made with code](https://www.youtube.com/watch?v=deg8bOoziaE) (8:41, 1M vistas)

**Aprender en profundidad** (1-2h):
- [CoderOne - Create Videos with React](https://www.youtube.com/watch?v=VOX98RoITMk) (1h, ejemplo completo de logo animado)

**Integración con Claude Code** (30 min):
- [Snapper AI - Generate Animated Videos](https://www.youtube.com/watch?v=EwKCAgt4aKI) (9:48, ene 2026)
- [chantastic - Making Remotion Videos](https://www.youtube.com/watch?v=z87bczUZ0uo) (30 min, ene 2026)

### Templates y Ejemplos

| Template | Uso | Enlace | Complejidad |
|----------|-------|------|-----------|
| **Hello World** | Primer proyecto | [Official Templates](https://www.remotion.dev/templates/) | Simple |
| **Audiogram** | Visualización de podcast | [Official Templates](https://www.remotion.dev/templates/) | Medio |
| **GitHub Unwrapped** | Caso real en producción | [github.com/remotion-dev/github-unwrapped](https://github.com/remotion-dev/github-unwrapped) | Avanzado |

**Página completa**: [remotion.dev/docs/resources](https://www.remotion.dev/docs/resources) (50+ templates mantenidos)

### Casos de Éxito (Inspiración)

Productos reales generando ingresos con Remotion:

- **Icon.me**: $5M ARR en 30 días (creador de anuncios)
- **Revid.ai**: $1M ARR en 15 meses (plataforma de video IA)
- **Typeframes**: Post-adquisición (videos de presentación de producto)

[Ver todos los showcases](https://www.remotion.dev/showcase)

### Dónde Hacer Preguntas

| Plataforma | URL | Mejor para | Actividad |
|------------|-----|---------------|----------|
| **Discord** | [Remotion Discord](https://discord.com/servers/remotion-809501355504959528) | Soporte rápido, bot IA | Muy alta |
| **GitHub Discussions** | [remotion-dev/discussions](https://github.com/orgs/remotion-dev/discussions) | Preguntas de arquitectura | Moderada |
| **Stack Overflow** | [#remotion tag](https://stackoverflow.com/questions/tagged/remotion) | Problemas específicos | Baja |

**Tip**: En Discord, etiqueta al bot CrawlChat AI para respuestas instantáneas con fuentes de la documentación.

### Recursos Avanzados

**Rendimiento y Optimización**:
- [Official Performance Docs](https://www.remotion.dev/docs/performance)
- [YouTube: Optimizing Remotion Lambda](https://www.youtube.com/results?search_query=optimizing+remotion+lambda+jonny+burger) (Jonny Burger, 17 min)

**Agent Skills e IA**:
- [Official AI Skills Docs](https://www.remotion.dev/docs/ai/skills)
- [AIbase Article](https://news.aibase.com/news/24827) (ene 2026, muy reciente)

**Despliegue**:
- [Railway Template](https://railway.com/deploy/remotion-on-rails) (deploy en 1 clic)
- [Lambda Docs](https://www.remotion.dev/docs/lambda) (renderizado serverless en AWS)

### Paquetes Útiles

| Paquete | Uso | Instalación |
|--------|-------|--------------|
| `@remotion/shapes` | Formas SVG (triángulos, estrellas) | `npm i @remotion/shapes` |
| `remotion-transition-series` | Transiciones entre escenas | `npm i remotion-transition-series` |
| `remotion-subtitle` | Subtítulos automáticos | `npm i remotion-subtitle` |
| `@remotion/tailwind` | Integración con Tailwind CSS | `npm i @remotion/tailwind` |

[Lista completa en la página de Resources](https://www.remotion.dev/docs/resources)

---

## Itinerario de Aprendizaje Sugerido

### Semana 1: Fundamentos (6-8h)
1. Leer la documentación oficial (2h)
2. Ver el tutorial de Fireship (15 min)
3. Hacer la guía de ClipCat - crear Hello World (2h)
4. Reproducir el ejemplo de CoderOne (2-3h)
5. Unirse a Discord, hacer preguntas

### Semana 2: Práctica (8-10h)
1. Crear 3 videos diferentes (intros, countdown, data viz)
2. Explorar el código fuente de GitHub Unwrapped
3. Probar la integración con Claude Code (Agent Skills)
4. Experimentar con paquetes (@remotion/shapes, transiciones)

### Semana 3: Producción (continuo)
1. Crear un proyecto real para un caso de uso específico
2. Optimizar rendimiento (Lambda si es necesario)
3. Configurar CI/CD (GitHub Actions)
4. Compartir en Discord para recibir feedback

---

**Creado**: 2026-01-23
**Actualizado**: 2026-01-24 (agregados recursos)
**Probado con**: Claude Code 2.1.17, Remotion 4.x, Node.js 20.x
**Duración promedio**: 15-20 min (primer video), 5-10 min (siguientes)
**Recursos verificados**: 2026-01-24 (Perplexity Pro, 50+ fuentes)
