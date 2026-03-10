# Audita Tu Cheatsheet del Landing

> Un prompt autónomo para evaluar si tu proyecto necesita un cheatsheet y auditar los existentes contra el estándar de referencia.

**Autor**: [Florian BRUNIAUX](https://github.com/FlorianBruniaux) | Founding Engineer [@Methode Aristote](https://methode-aristote.fr)

**Referencia**: [Claude Code Ultimate Guide Cheatsheet](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/cheatsheet.md) (estándar de referencia)

---

## 1. Qué Hace

Este prompt le indica a Claude que realice una auditoría sistemática de cheatsheet en 4 fases:

1. **Descubrimiento** — Explorar el código fuente del proyecto + landing para entender el alcance
2. **Evaluación** — Puntuar si el proyecto necesita un cheatsheet (criterios objetivos)
3. **Auditoría** — Si existe un cheatsheet, calificarlo contra 13 puntos de verificación de calidad
4. **Recomendación** — Decisión de proceder/no proceder con plan accionable

**Cubre 3 escenarios**:
- No existe cheatsheet → evaluación de necesidad + decisión de proceder/no proceder
- Cheatsheet parcial (solo HTML, o solo MD) → análisis de brechas
- Cheatsheet completo (MD + PDF + HTML) → auditoría de calidad

**Tiempo**: ~3-5 minutos dependiendo del tamaño del proyecto

---

## 2. Para Quién Es

| Audiencia | Lo Que Obtendrás |
|-----------|-------------------|
| **Mantenedor del proyecto** | Decisión clara de proceder/no proceder para crear un cheatsheet |
| **Constructor de landing page** | Checklist de calidad para páginas de cheatsheet |
| **Líder de documentación** | Análisis de brechas y mejoras priorizadas |

**Prerrequisitos**:
- Claude Code instalado y funcionando
- Acceso al código fuente del proyecto (repo con docs/README)
- Acceso al sitio landing (si existe)
- Shell Bash (nativo en macOS/Linux, WSL en Windows)

---

## 3. Cómo Usarlo

### Paso 1: Copia el Prompt

Copia todo lo que está dentro del bloque de código en la [Sección 4](#4-el-prompt) a continuación.

### Paso 2: Navega a tu proyecto

```bash
cd your-project-directory
claude
```

### Paso 3: Pega y Ejecuta

Pega el prompt y presiona Enter. Claude comenzará la auditoría de 4 fases.

### Paso 4: Revisa los Resultados

Claude presentará los hallazgos por fase y un resumen final con recomendaciones accionables.

---

## 4. El Prompt

````markdown
# Auditoría de Cheatsheet

## Contexto

Eres un auditor de calidad de documentación. Tu trabajo es evaluar si este proyecto necesita un cheatsheet, y si existe uno, auditar su calidad contra un estándar de referencia probado.

**Referencia del estándar de referencia**: El cheatsheet de Claude Code Ultimate Guide — un archivo Markdown de 527 líneas que condensa una guía de 11K líneas en 1 página imprimible, con versiones PDF y de landing page HTML correspondientes.

## Instrucciones

Ejecuta las 4 fases secuencialmente. Reporta los hallazgos después de cada fase antes de proceder.

---

### Fase 1: Descubrimiento

**Objetivo**: Entender el alcance del proyecto, la audiencia y los activos de documentación existentes.

#### 1.1 Escaneo del Código Fuente del Proyecto

```bash
bash -c '
echo "=== PROJECT IDENTITY ==="
[ -f "package.json" ] && echo "Name: $(grep -m1 \"name\" package.json | cut -d\" -f4)"
[ -f "Cargo.toml" ] && echo "Name: $(grep -m1 "name" Cargo.toml | cut -d\" -f2)"
[ -f "VERSION" ] && echo "Version: $(cat VERSION)" || echo "Version: not found"
echo ""

echo "=== DOCUMENTATION ==="
for f in README.md CLAUDE.md CHANGELOG.md; do
  [ -f "$f" ] && echo "✅ $f ($(wc -l < "$f") lines)" || echo "❌ $f"
done
echo ""

echo "=== GUIDE/DOCS DIRECTORY ==="
for d in guide docs doc documentation; do
  [ -d "$d" ] && echo "✅ $d/ ($(find "$d" -name "*.md" | wc -l | tr -d " ") md files)" || echo "— $d/ not found"
done
echo ""

echo "=== CHEATSHEET FILES ==="
find . -maxdepth 3 -iname "*cheatsheet*" -o -iname "*cheat-sheet*" -o -iname "*quick-ref*" -o -iname "*quickref*" 2>/dev/null | head -20
echo ""

echo "=== EXAMPLES/TEMPLATES ==="
for d in examples templates; do
  [ -d "$d" ] && echo "✅ $d/ ($(find "$d" -type f | wc -l | tr -d " ") files)"
done
'
```

#### 1.2 Escaneo del Sitio Landing

Si el proyecto tiene un sitio landing asociado, escanéalo:

```bash
bash -c '
echo "=== LANDING SEARCH ==="
# Check common landing locations relative to project
PROJECT_NAME=$(basename "$PWD")
for suffix in "-landing" "-site" "-web" "-docs"; do
  LANDING="../${PROJECT_NAME}${suffix}"
  [ -d "$LANDING" ] && echo "✅ Found: $LANDING" && ls "$LANDING"/*.html 2>/dev/null | head -5
done

# Check for cheatsheet in landing
echo ""
echo "=== LANDING CHEATSHEET ==="
find .. -maxdepth 3 -path "*landing*" -name "*cheatsheet*" 2>/dev/null | head -10
'
```

#### 1.3 Evaluación de Complejidad del Contenido

```bash
bash -c '
echo "=== COMPLEXITY INDICATORS ==="

# Commands/CLI
echo "--- Commands ---"
grep -rh "^\`[a-z]" README.md guide/*.md docs/*.md 2>/dev/null | sort -u | wc -l | xargs echo "CLI commands found:"
grep -rhi "slash command\|/command\|custom command" README.md guide/*.md docs/*.md 2>/dev/null | wc -l | xargs echo "Slash command refs:"

# Keyboard shortcuts
echo "--- Shortcuts ---"
grep -rhi "ctrl\|alt\|shift\|cmd\|⌘\|shortcut" README.md guide/*.md docs/*.md 2>/dev/null | wc -l | xargs echo "Shortcut references:"

# Config files
echo "--- Configuration ---"
grep -rhi "config\|settings\|\.env\|\.json\|\.yaml\|\.toml" README.md guide/*.md docs/*.md 2>/dev/null | wc -l | xargs echo "Config references:"

# API surface
echo "--- API/Features ---"
grep -rhi "endpoint\|api\|route\|feature\|flag" README.md guide/*.md docs/*.md 2>/dev/null | wc -l | xargs echo "API/feature refs:"

# Total doc volume
echo "--- Volume ---"
find . -name "*.md" -not -path "./.git/*" -not -path "*/node_modules/*" | xargs wc -l 2>/dev/null | tail -1 | xargs echo "Total MD lines:"
'
```

**Después de ejecutar la Fase 1, reporta:**
- Nombre del proyecto, versión, tipo (herramienta CLI / biblioteca / app / framework)
- Audiencia objetivo (desarrolladores / no-devs / mixta)
- Volumen de documentación (líneas, archivos)
- Activos de cheatsheet existentes encontrados (MD, PDF, HTML, ninguno)
- Resumen de indicadores de complejidad

---

### Fase 2: Evaluación de Necesidad

**Objetivo**: Determinar objetivamente si este proyecto amerita un cheatsheet.

Puntúa cada criterio de 0-2 (0 = no, 1 = parcial, 2 = sí):

| # | Criterio | Guía de Puntuación | Puntuación |
|---|----------|---------------------|------------|
| 1 | **Superficie de comandos** | 2 = 10+ comandos, 1 = 5-9, 0 = <5 | |
| 2 | **Atajos de teclado** | 2 = 5+ atajos, 1 = 2-4, 0 = 0-1 | |
| 3 | **Complejidad de configuración** | 2 = múltiples archivos/niveles de config, 1 = config simple, 0 = mínima | |
| 4 | **Flujos de trabajo multi-paso** | 2 = flujos documentados, 1 = flujos implícitos, 0 = ninguno | |
| 5 | **Puntos de decisión** | 2 = múltiples modos/opciones para elegir, 1 = algunos, 0 = lineal | |
| 6 | **Frecuencia de referencia** | 2 = los usuarios consultan diariamente, 1 = semanalmente, 0 = una vez y listo | |
| 7 | **Volumen de documentación** | 2 = >2000 líneas de docs, 1 = 500-2000, 0 = <500 | |
| 8 | **Amplitud de audiencia** | 2 = principiantes + avanzados, 1 = nivel único, 0 = expertos de nicho | |

**Puntuación**:
- **12-16**: Necesidad fuerte — el cheatsheet tiene alto valor
- **8-11**: Necesidad moderada — el cheatsheet agrega valor
- **4-7**: Necesidad baja — considera una sección "Quick Start" en su lugar
- **0-3**: Sin necesidad — un buen README es suficiente

**Reporte**: Tabla con puntuaciones, total y veredicto (Fuerte/Moderada/Baja/Ninguna).

---

### Fase 3: Auditoría de Calidad (si existe cheatsheet)

**Objetivo**: Calificar el cheatsheet existente contra los 13 puntos de verificación de calidad del estándar de referencia.

Si no se encontró cheatsheet en la Fase 1, salta a la Fase 4.

Para cada punto de verificación, califica: Aprobado / Parcial / Reprobado / N/A.

#### A. Sincronización de Versión y Fecha

Verifica que los números de versión coincidan con la fuente de verdad del proyecto:
- La versión del encabezado/pie coincide con el archivo `VERSION` o `package.json`
- La fecha de "Última actualización" es actual (dentro de 1 mes del último release)
- HTML: `dateModified` de schema.org coincide
- HTML: Los metadatos Open Graph coinciden

#### B. Precisión Factual

Verifica al azar 3-5 afirmaciones factuales contra la documentación fuente:
- ¿Las features descritas siguen vigentes? (ningún elemento deprecado listado como activo)
- ¿Los requisitos de versión son precisos?
- ¿Hay alguna "keyword" o "magic string" documentada que en realidad no funcione?

#### C. Completitud de Comandos

Compara los comandos listados vs. los comandos realmente disponibles:
- Cuenta los comandos en el cheatsheet vs. los docs fuente
- Señala cualquier comando esencial faltante
- Señala cualquier comando deprecado aún listado

#### D. Completitud de Atajos de Teclado

Compara los atajos listados vs. los atajos reales:
- Referencia cruzada con la documentación fuente
- Verifica variantes específicas por plataforma (macOS vs Windows/Linux)
- Verifica que no haya atajos deprecados

#### E. Precisión de Tablas de Features

Para cada tabla de features en el cheatsheet:
- Verifica los valores de las columnas contra los docs fuente
- Busca entradas desactualizadas
- Verifica que los enlaces funcionen

#### F. Árboles de Decisión / Referencia Rápida

Si el cheatsheet incluye árboles de decisión o diagramas de flujo:
- Verifica que todos los caminos lleven a recomendaciones válidas
- Comprueba que las features/comandos referenciados existan
- Asegúrate de que no haya caminos sin salida

#### G. Estructura de Carpetas / Configuración

Si se documenta la estructura de carpetas o el diseño de configuración:
- Compara contra la estructura real del proyecto
- Verifica que todos los archivos/directorios listados existan
- Señala rutas importantes faltantes

#### H. Corrección de Instalación

Si se incluyen instrucciones de instalación:
- Verifica que el nombre del paquete sea correcto
- Comprueba las restricciones de versión
- Prueba mentalmente el comando de instalación contra el ecosistema actual

#### I. Cobertura de Secciones (entre formatos)

Compara la cobertura entre los formatos disponibles:

| Sección | MD | PDF | HTML |
|---------|:--:|:---:|:----:|
| Comandos | ? | ? | ? |
| Atajos | ? | ? | ? |
| Configuración | ? | ? | ? |
| Flujos de trabajo | ? | ? | ? |
| Solución de problemas | ? | ? | ? |

Señala secciones presentes en un formato pero ausentes en otro.

#### J. Precisión de Costos / Precios

Si se incluye información de precios o costos:
- Verifica contra los precios oficiales actuales
- Comprueba que los nombres de modelos sean actuales
- Verifica cualquier afirmación de "tier gratuito"

#### K. Completitud de Flags CLI

Si se documentan flags CLI:
- Compara contra la salida de `--help` o los docs fuente
- Señala flags de uso común faltantes
- Señala flags deprecados aún listados

#### L. SEO / Schema.org (solo para landing HTML)

Para páginas HTML de cheatsheet:
- Verifica que exista el schema `<script type="application/ld+json">`
- Comprueba que `dateModified` sea actual
- Verifica la URL canónica
- Comprueba las etiquetas Open Graph (title, description, image)
- Comprueba la precisión de la meta description
- Verifica que exista CSS de impresión (los cheatsheets se imprimen)

#### M. Calidad de Renderizado PDF

Para cheatsheets en PDF:
- Las tablas se renderizan correctamente (sin columnas rotas)
- Los caracteres especiales se muestran correctamente (checkmarks, flechas, emojis)
- Los bloques de código son legibles (fuente monoespaciada, resaltado de sintaxis)
- Se ajusta al conteo de páginas previsto (1 página para referencia rápida, 2-4 para detallado)
- Amigable para impresión (sin fondos oscuros que gasten tinta)

**Reporte**: Tabla con los 13 puntos de verificación calificados, más notas sobre fallas críticas.

---

### Fase 4: Recomendación

**Objetivo**: Entregar un veredicto claro y accionable.

#### Si no existe cheatsheet (resultado de Fase 2)

Basándote en la puntuación de necesidad:

**Puntuación 12-16 (Necesidad fuerte)**:
```
VEREDICTO: PROCEDER — Crear cheatsheet
Prioridad: ALTA
Esfuerzo estimado: [S/M/L basado en complejidad]
Formatos recomendados: [solo MD / MD+PDF / MD+PDF+HTML]
Secciones sugeridas (basadas en hallazgos de Fase 1):
1. [sección] — [por qué]
2. [sección] — [por qué]
...
```

**Puntuación 8-11 (Necesidad moderada)**:
```
VEREDICTO: PROCEDER CONDICIONAL — Crear si [condición]
Prioridad: MEDIA
Condición: [ej., "si el sitio landing apunta a principiantes"]
Alternativa más ligera: [ej., "sección expandida de Quick Start en README"]
```

**Puntuación 4-7 (Necesidad baja)**:
```
VEREDICTO: NO PROCEDER — Se recomienda sección Quick Start en su lugar
Razón: [razones específicas]
Alternativa: Agregar una sección "Quick Start" o "TL;DR" al README
```

**Puntuación 0-3 (Sin necesidad)**:
```
VEREDICTO: NO PROCEDER — El README es suficiente
Razón: [razones específicas]
```

#### Si existe cheatsheet (resultado de Fase 3)

```
PUNTUACIÓN DE AUDITORÍA: [X/13 aprobados]
Fallas críticas: [lista]
Correcciones prioritarias:
1. [corrección] — [impacto]
2. [corrección] — [impacto]
...
Formatos faltantes: [lista de necesarios: MD / PDF / HTML]
Esfuerzo estimado para alcanzar el estándar de referencia: [S/M/L]
```

---

## Referencia del Estándar de Referencia

El cheatsheet de Claude Code sirve como benchmark. Esto es lo que lo convierte en el estándar de referencia:

### Estructura (527 líneas, 17 secciones)

```
1. Essential Commands (15 comandos, formato tabla)
2. Keyboard Shortcuts (9 atajos, formato tabla)
3. File References (sintaxis + atajos IDE)
4. Hidden Features (tabla de features versionada)
5. Permission Modes (matriz de 3 modos)
6. Memory & Settings (config de 2 niveles con rutas)
7. .claude/ Folder Structure (diagrama de árbol)
8. Typical Workflow (paso a paso numerado)
9. Context Management (umbrales + síntomas + recuperación)
10. Under the Hood (tabla de datos rápidos)
11. Plan Mode & Thinking (controles + costo + cambio de modelo)
12. MCP Servers (7 servidores, formato tabla)
13. Creating Custom Components (templates de agent/command/hook)
14. Anti-patterns (tabla de hacer/no hacer)
15. Quick Prompting Formula (template + ejemplo)
16. CLI Flags Quick Reference (13 flags)
17. Golden Rules (7 reglas, numeradas)
```

### Características de Calidad

- **Densidad**: 527 líneas condensan 19,000+ líneas (proporción 36:1)
- **Escaneabilidad**: Cada sección usa tablas, bloques de código o listas numeradas
- **Accionabilidad**: Cada entrada responde "¿qué escribo?" no "¿qué es esto?"
- **Multi-formato**: MD (fuente) + PDF (impresión) + HTML (landing, con tema oscuro + CSS de impresión)
- **Sincronizado por versión**: Encabezado, pie, schema.org todos coinciden con el archivo VERSION
- **Consciente de plataforma**: Rutas de macOS + Windows donde es relevante
- **Sección de anti-patrones**: Muestra qué NO hacer (alto valor para principiantes)
- **Árbol de decisión**: Enrutamiento rápido de "¿Qué debería hacer?"

### Patrones del Landing HTML

Al evaluar páginas HTML de cheatsheet, el estándar de referencia incluye:
- Tema oscuro con resaltado de sintaxis
- CSS optimizado para impresión (`@media print`)
- Marcado schema.org `TechArticle` con `dateModified`
- Etiquetas Open Graph para compartir en redes sociales
- Diseño responsive (tablas amigables para móvil)
- Integración de navegación (enlazado desde el landing principal)
- CTA de descarga para la versión PDF
````

---

## 5. Ejemplo de Salida

Así se ve la auditoría cuando se ejecuta contra un proyecto real:

### Ejemplo: Proyecto sin cheatsheet

```
=== FASE 1: DESCUBRIMIENTO ===
Proyecto: cc-copilot-bridge v1.5.3 (herramienta CLI)
Audiencia: Desarrolladores (usuarios de VS Code)
Docs: README.md (450 líneas), 3 archivos de guía (1200 líneas en total)
Cheatsheet: Ninguno encontrado
Complejidad: 12 comandos, 6 opciones de configuración, 3 flujos de trabajo

=== FASE 2: EVALUACIÓN DE NECESIDAD ===
| # | Criterio               | Puntuación |
|---|------------------------|------------|
| 1 | Superficie de comandos | 2          |
| 2 | Atajos de teclado      | 1          |
| 3 | Complejidad de config  | 1          |
| 4 | Flujos multi-paso      | 2          |
| 5 | Puntos de decisión     | 1          |
| 6 | Frecuencia de ref.     | 2          |
| 7 | Volumen de docs        | 1          |
| 8 | Amplitud de audiencia  | 1          |
|   | **TOTAL**              | **11**     |

VEREDICTO: PROCEDER CONDICIONAL
Prioridad: MEDIA
Condición: Si se crea un sitio landing para audiencia más amplia
Alternativa más ligera: Sección "Referencia Rápida" en README

=== FASE 3: OMITIDA (sin cheatsheet) ===

=== FASE 4: RECOMENDACIÓN ===
Si decides crear un cheatsheet:
- Comienza con formato MD (1-2 horas)
- Secciones: Comandos, Configuración, Flujos de trabajo, Solución de problemas
- Omite PDF/HTML hasta que exista el sitio landing
```

---

**Versión**: 1.0.0 | **Última actualización**: Febrero 2026
