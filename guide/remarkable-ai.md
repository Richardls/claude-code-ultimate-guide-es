---
title: "reMarkable 2 + AI: Hacks, herramientas y workflows"
description: "Mapa completo de las integraciones AI para reMarkable 2 — servidor MCP, OCR, pipelines Obsidian/Notion y automatizaciones"
tags: [mcp, integration, hardware, workflow, remarkable]
---

# reMarkable 2 + AI: Mapa completo de hacks, herramientas y workflows

> **Última verificación**: Febrero 2026

La reMarkable 2 es una tableta e-ink con Linux y acceso root completo. Su filosofía de cero distracciones la convierte en una herramienta de pensamiento, pero sus integraciones nativas son minimalistas. Esta página cubre todo lo que existe para potenciarla con AI — desde lo más simple hasta lo más técnico.

## Tabla de contenidos

1. [remarkable-mcp: El game-changer](#1-remarkable-mcp--el-game-changer)
2. [Ghostwriter: Interfaz Vision-LLM](#2-ghostwriter--interfaz-vision-llm)
3. [Sync reMarkable → Obsidian](#3-sync-remarkable--obsidian)
4. [Pipeline custom OCR + AI](#4-pipeline-custom-ocr--ai)
5. [Acceso SSH y herramientas comunitarias](#5-acceso-ssh-y-herramientas-comunitarias)
6. [Features nativas poco aprovechadas](#6-features-nativas-poco-aprovechadas)
7. [API y Developer Portal oficial](#7-api-y-developer-portal-oficial)
8. [Automatización con Zapier](#8-automatización-con-zapier)
9. [Read-it-later: Web → reMarkable](#9-read-it-later--web--remarkable)
10. [Notas de reunión → Resumen con AI](#10-notas-de-reunión--resumen-con-ai)
11. [Zotero → reMarkable (investigación)](#11-zotero--remarkable-investigación)
12. [Screen sharing como whiteboard asistido por AI](#12-screen-sharing-como-whiteboard-asistido-por-ai)
13. [Apps custom y hacks divertidos](#13-apps-custom-y-hacks-divertidos)
14. [Workflows AI-aumentados por construir](#14-workflows-ai-aumentados-por-construir)
15. [Por dónde empezar](#15-por-dónde-empezar)

---

## 1. remarkable-mcp: El game-changer

**ROI: máximo | Esfuerzo: medio | Conexión: SSH over USB (sin cloud)**

Sam Morrow creó un **servidor MCP** que conecta directamente la reMarkable con Claude Code, VS Code Copilot y cualquier asistente AI compatible con MCP.

| Atributo | Detalles |
|----------|---------|
| **Repo** | https://github.com/SamMorrowDrums/remarkable-mcp |
| **Blog** | https://sam-morrow.com/blog/building-an-mcp-server-for-remarkable |
| **Conexión** | SSH over USB — sin cloud, sin suscripción |
| **Lenguaje** | Python (FastMCP) |

### Lo que hace

- **Extracción nativa del texto tecleado** (Type Folio / teclado virtual) — instantáneo, sin OCR
- **OCR de escritura a mano** vía Google Cloud Vision (1000 consultas gratuitas/mes)
- **Búsqueda inteligente** en toda tu biblioteca
- **Extracción de texto** desde PDF y EPUB + anotaciones
- **Recorrido completo** de documentos

### Por qué es el #1

Puedes pedirle a Claude "¿qué anoté sobre X durante la reunión del 15 de enero?" — va a buscar en tus notas manuscritas. La reMarkable se convierte en un **segundo cerebro consultable**.

### Stack técnico

```
FastMCP + rmscene (parsing .rm nativo) + PyMuPDF (PDF)
+ Google Cloud Vision (OCR) + Paramiko (SSH)
```

### Instalación rápida

```bash
# 1. Activar SSH en la reMarkable
# Settings → Help → Copyrights and licenses → IP + contraseña root

# 2. Clonar el repo
git clone https://github.com/SamMorrowDrums/remarkable-mcp
cd remarkable-mcp && pip install -e .

# 3. Agregar a Claude Code
# En ~/.claude.json o vía "claude mcp add"
```

### Configuración en Claude Code

```json
{
  "mcpServers": {
    "remarkable": {
      "command": "python",
      "args": ["-m", "remarkable_mcp"],
      "env": {
        "REMARKABLE_HOST": "10.11.99.1",
        "REMARKABLE_PASSWORD": "<root-password>"
      }
    }
  }
}
```

---

## 2. Ghostwriter: Interfaz Vision-LLM

**ROI: experimental | Esfuerzo: bajo (un binary de Rust que copiar)**

| Atributo | Detalles |
|----------|---------|
| **Repo** | https://github.com/awwaiid/ghostwriter |
| **Modelo** | GPT-4o Vision |
| **Discusión HN** | https://news.ycombinator.com/item?id=42979986 |

### Concepto

Escribes un prompt a mano en la reMarkable. Un vision-LLM (GPT-4o) lee tu escritura + tus dibujos y responde **directamente en la tableta**.

### Instalación

```bash
# 1. Descargar el binary de Rust compilado
scp ghostwriter root@10.11.99.1:/home/root/

# 2. SSH + ejecutar
ssh root@10.11.99.1
chmod +x ghostwriter && ./ghostwriter
```

### Interacciones soportadas

- Reconocimiento de escritura a mano
- Análisis de bocetos (wireframes, esquemas)
- Pequeño lenguaje iconográfico
- Gestos

### Caso de uso concreto

Dibujas un esquema de arquitectura, escribes "optimiza esto" — el LLM analiza visualmente y responde. Un prototipo fascinante para la interacción humano-AI con el lápiz.

**Limitación honesta**: La app nativa de dibujo de la reMarkable es minimalista (sin posicionamiento libre de texto en la respuesta).

---

## 3. Sync reMarkable → Obsidian

**ROI: alto si usas Obsidian | Esfuerzo: bajo a medio**

### Opción A: Scrybble (el más completo)

| Atributo | Detalles |
|----------|---------|
| **Sitio** | scrybble.ink |
| **Plugin Obsidian** | Plugin comunitario (vault settings) |
| **Alojamiento** | Self-hosted o servidor Scrybble |
| **Discusión** | https://forum.obsidian.md/t/scrybble-sync-plugin/103194 |

**Lo que hace:**

- Sync de notebooks, PDFs, ePubs → vault Obsidian
- Extracción de highlights PDF/ePub en Markdown
- Extracción del texto tecleado en Markdown
- Renderizado completo de notebooks en PDF dentro del vault
- Organización por página con tags

**Caso de uso**: Investigación académica, toma de notas en reuniones con búsqueda en Obsidian detrás.

### Opción B: Plugin custom Cloud Sync

- **Demo**: https://www.youtube.com/watch?v=EsRdi8J9Cnc
- Comando "remarkable insert" → descarga archivos desde el cloud de reMarkable
- PDF en carpeta `rm/` → embed en notas de Obsidian
- Re-fetch automático cuando modificas en la tableta

---

## 4. Pipeline custom OCR + AI

**ROI: alto para un workflow personalizado | Esfuerzo: medio-alto**

### rmirror + Claude API (Patrón recomendado)

Fuente: https://news.ycombinator.com/item?id=47110872 (febrero 2026)

**Concepto**: Agente de fondo en macOS que:
1. Sincroniza los notebooks desde la reMarkable
2. OCR vía Claude API (mejor que Tesseract para manuscrito con contexto)
3. Sube las notas transcritas a Notion como páginas buscables

**Por qué Claude > Tesseract para OCR**: Claude entiende el contexto, corrige palabras mal formadas, estructura listas y tablas automáticamente.

### Pipeline DIY

```
reMarkable → SSH/USB
  → extraer archivos .rm
  → rmscene parse (texto nativo si Type Folio)
  → Claude Vision API (screenshot de las páginas para escritura a mano)
  → texto estructurado + tags automáticos
  → Notion/Obsidian/GitHub vía API
```

### Herramientas de parsing

| Herramienta | Uso | Enlace |
|-------------|-----|--------|
| **rmscene** | Parsing nativo de archivos .rm | https://github.com/ricklupton/rmscene |
| **rmc** | Convierte .rm → SVG/PNG | https://github.com/ricklupton/rmc |
| **rmapi** | Interfaz Cloud API en Go | https://github.com/juruen/rmapi |

---

## 5. Acceso SSH y herramientas comunitarias

**Base indispensable para todo lo demás**

### Activar SSH

```bash
# Desde la interfaz de la tableta:
# Settings → Help → Copyrights and licenses
# → Muestra: IP + contraseña root

# USB (conexión directa)
ssh root@10.11.99.1

# WiFi (después de activación)
rm-ssh-over-wlan on
# o vía "Simply Customize It"
```

### Herramientas esenciales

| Herramienta | Uso | Enlace |
|-------------|-----|--------|
| **RMHacks/xovi** | Framework de mods para rM1/2/Paper Pro | https://www.nilorea.net/2025/08/11/latest-rmhacks-with-xovi-for-remarkable-1-2-paper-pro/ |
| **Simply Customize It** | GUI para activar/desactivar features (WLAN SSH, etc.) | App de terceros |
| **ReMy** | GUI para explorar/previsualizar/exportar docs vía SSH (sin cloud) | https://github.com/bordaigorl/remy |
| **rmirro** | Sync de PDFs bidireccional tableta ↔ carpeta local | https://github.com/hersle/rmirro |
| **reStream** | Transmitir la pantalla de la reMarkable a Mac/PC | https://github.com/rien/reStream |
| **KOReader** | Lector alternativo (más formatos, personalizable) | Vía SSH |
| **reGitable** | Backup automático vía git | awesome-reMarkable |

### Templates custom

```bash
# Crear un template SVG → copiar vía SSH
scp mi-template.svg root@10.11.99.1:/usr/share/remarkable/templates/

# Editar templates.json para registrarlo
ssh root@10.11.99.1 'vi /usr/share/remarkable/templates/templates.json'
```

**Herramientas de generación**: ReCalendar.me, Remarkable Grid Generator, Remarkably Planner Builder

---

## 6. Features nativas poco aprovechadas

**Esfuerzo: cero | Incluido en Connect (~6€/mes)**

| Feature | Uso |
|---------|-----|
| **Conversión de escritura a mano** | Seleccionar → Convertir → Copiar/Pegar en cualquier app |
| **Cloud sync** | Google Drive, Dropbox, OneDrive |
| **Enviar a Slack** | Compartir notas de reunión directo en un canal |
| **Búsqueda de escritura a mano** (beta AI) | Búsqueda en tus notas manuscritas pasadas |
| **Screen sharing** | Compartir la pantalla en PC (presentaciones, reuniones) |
| **Enviar por email** | Enviar como PDF o PNG |

**Tip**: La conversión de escritura a mano → texto funciona bien para palabras aisladas pero menos bien para frases cursivas densas. Prefiere la letra de imprenta para la conversión.

---

## 7. API y Developer Portal oficial

| Recurso | Enlace |
|---------|--------|
| **Developer Portal** | https://developer.remarkable.com |
| **Cloud API docs** | https://github.com/splitbrain/ReMarkableAPI |
| **Guía comunitaria** | https://remarkable.guide/ |
| **rmfakecloud** | Cloud self-hosted (sin suscripción Connect) |

**SO**: Linux (Codex), acceso root SSH completo, compatible con GPL. El toolchain de cross-compiler permite desplegar apps custom nativas.

**rmfakecloud**: Alternativa open-source al cloud de reMarkable para alojar la sincronización y prescindir de la suscripción Connect.

---

## 8. Automatización con Zapier

**ROI: medio | Esfuerzo: bajo | Sin código necesario**

**Mecanismo**: reMarkable → email (my@remarkable.com) → Zapier intercepta → acción automática

### Destinos posibles

Google Drive, Asana, ClickUp, Trello, Slack, WordPress, Evernote, Notion

### Plan gratuito

- 100 tareas/mes
- Zaps de 2 pasos
- Verificación cada 15 min

### Workflows concretos

```
Notas de reunión → PDF auto-subido a Google Drive
Boceto → Archivo enviado a un canal de Slack
Action items → Tareas creadas en Asana/ClickUp
```

**Fuente**: https://myremarkable.substack.com/p/integrating-remarkable

---

## 9. Read-it-later: Web → reMarkable

**ROI: alto para lectura | Esfuerzo: casi nulo**

| Herramienta | Descripción |
|-------------|-------------|
| **Extensión Chrome "Read on reMarkable"** | Guarda cualquier página web → EPUB/PDF en la tableta (sin publicidad) |
| **Goosepaper** | Feeds RSS + noticias + Wikipedia diario → formateado para e-ink |
| **remarkable_news** | Noticias/comics/imágenes del día como pantalla de descanso |
| **Workaround con Instapaper** | Descargar artículos en EPUB → importar vía app de escritorio |

**Opción PDF**: Clic derecho en la extensión → "Read on reMarkable as PDF" (márgenes ajustables para anotar).

---

## 10. Notas de reunión → Resumen con AI

**ROI: alto | Esfuerzo: muy bajo**

### Workflow manual (sin MCP)

```
1. Notas manuscritas durante la reunión
2. Screenshot vía la app móvil de reMarkable (o sync con cloud)
3. Subir la imagen a Claude/ChatGPT
4. Prompt: "Resume estas notas, extrae los action items con deadlines y responsables"
```

### Workflow MCP (con remarkable-mcp instalado)

```
Claude, resume mis notas de la reunión de hoy
→ Claude obtiene los archivos vía SSH
→ OCR si es necesario
→ Resumen estructurado directamente
```

**Ventaja MCP**: Saltea los pasos de screenshot y subida. Funciona incluso sin suscripción Connect.

### Template recomendado

Paper Pro Move Meeting Notebook: 60 reuniones, 5 páginas interconectadas por reunión (overview + notas + action items + seguimiento).

---

## 11. Zotero → reMarkable (investigación)

**ROI: alto si lees papers | Esfuerzo: medio**

| Herramienta | Uso |
|-------------|-----|
| **Zotero2reMarkable Bridge** | Sync de PDFs desde Zotero con soporte de highlights |
| **KOReader + Toltec + plugin Zotero** | Mejor lectura de PDFs a 2 columnas, sync bidireccional |
| **sync_zotero_remarkable** | Alternativa más ligera |

**Limitación honesta**: reMarkable es un sistema cerrado. La integración con Zotero requiere workarounds. No es tan fluido como un e-reader Android con Zotero nativo. Funcional pero con fricción.

---

## 12. Screen sharing como whiteboard asistido por AI

**ROI: presentación/facilitación | Esfuerzo: nulo (feature nativa Connect)**

- **Screen Share**: Tu escritura en vivo aparece en la pantalla externa/reunión virtual
- **Laser pointer**: Lápiz cerca del borde superior de la pantalla → activa un puntero láser
- **Workflow combo**: Screen Share + un colega que envía tus notas a ChatGPT en tiempo real = whiteboard aumentado

**Precio**: Incluido en Connect (~30$/año US, ~6€/mes EU).

---

## 13. Apps custom y hacks divertidos

| App/Hack | Descripción |
|----------|-------------|
| **Ephemeris** | Agenda diaria generada desde tus calendarios (Python) |
| **Remarcal** | Sync de calendarios Google/Outlook/Apple → reMarkable |
| **reMarkable keywriter** | App de notas con teclado sin distracciones |
| **remarkable-wikipedia** | Lector de Wikipedia offline |
| **whiteboard-hypercard** | Colaboración en vivo, dibujo compartido |
| **NetSurf** | Navegador web minimalista (vía SSH) |
| **pdf2remarkable** | Subir PDFs al cloud desde la línea de comandos |
| **send-to-remarkable** | Subir docs por email (estilo send-to-Kindle) |
| **libreMarkable** | Framework para desarrollar apps nativas |
| **oxide/remux/draft** | Launchers para multitasking |
| **latex-yearly-planner** | Planner anual generado en LaTeX |

**Catálogo completo**: https://github.com/reHackable/awesome-reMarkable

---

## 14. Workflows AI-aumentados por construir

Workflows aún no empaquetados pero realizables con las piezas disponibles.

### A. Diario de bitácora analizado por AI

```
Cada noche → escribir 1 página de reflexión en la reMarkable
→ remarkable-mcp + Claude → análisis semanal de patrones, emociones, decisiones
→ Output: insights en Obsidian con grafo de conexiones
```

### B. Procesamiento de inbox asistido

```
Papers/artículos leídos y anotados en reMarkable
→ OCR vía Claude Vision → resúmenes estructurados
→ Tags automáticos + clasificación en Obsidian/Notion
```

### C. Sketch-to-code

```
Dibujar un wireframe UI en reMarkable
→ Screenshot → Claude Vision → código HTML/React
```

### D. Flashcards automáticas

```
Notas de cursos/lecturas en reMarkable
→ remarkable-mcp → Claude extrae los conceptos clave
→ Genera flashcards de Anki automáticamente
```

### E. Daily standup automatizado

```
TODOs escritos cada mañana (template custom)
→ OCR → Slack/email formateado automáticamente
→ Final del día: marcar los items, diff enviado
```

### F. Captura de brainstorm → Mind map

```
Ideas garabateadas libremente
→ Claude Vision analiza el layout espacial + el texto
→ Genera un mind map estructurado (Mermaid/Markmap)
```

---

## 15. Por dónde empezar

### Fase 1 — Este fin de semana (2h)

1. Activar SSH vía Settings → Help → Copyrights and licenses
2. Instalar **remarkable-mcp** y conectarlo a Claude Code
3. Prueba: pídele a Claude que busque en tus notas

### Fase 2 — La semana siguiente

4. Si usas Obsidian → instalar Scrybble
5. Probar **Ghostwriter** (10 min de instalación, diversión garantizada)

### Fase 3 — Cuando quieras ir más lejos

6. Montar un pipeline OCR custom con Claude Vision API
7. Explorar rmfakecloud para prescindir de la suscripción Connect

---

## Fuentes

**Proyectos GitHub**

- https://github.com/SamMorrowDrums/remarkable-mcp (servidor MCP, nov 2025)
- https://github.com/awwaiid/ghostwriter (interfaz Vision-LLM)
- https://github.com/reHackable/awesome-reMarkable (catálogo comunitario)
- https://github.com/hersle/rmirro (sync sin cloud)
- https://github.com/bordaigorl/remy (GUI SSH)
- https://github.com/rien/reStream (screen streaming)
- https://github.com/splitbrain/ReMarkableAPI (Cloud API docs)
- https://github.com/ricklupton/rmscene (parsing .rm nativo)

**Artículos y discusiones**

- https://sam-morrow.com/blog/building-an-mcp-server-for-remarkable
- https://news.ycombinator.com/item?id=47110872 (rmirror + Claude OCR, feb 2026)
- https://news.ycombinator.com/item?id=42979986 (Ghostwriter HN)
- https://news.ycombinator.com/item?id=46099997 (Hacking reMarkable 2, HN 2025)
- https://sgt.hootr.club/blog/hacking-on-the-remarkable-2/ (guía de hacking SSH)
- https://myremarkable.substack.com/p/integrating-remarkable (integración con Zapier)

**Obsidian**

- https://forum.obsidian.md/t/scrybble-sync-plugin/103194
- https://www.youtube.com/watch?v=EsRdi8J9Cnc (demo de Cloud sync)

**Oficial**

- https://developer.remarkable.com (Developer Portal, SDK, API)
- https://remarkable.guide/ (guía comunitaria)
