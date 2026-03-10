# Evaluación de Recurso: "AGENTS.md Outperforms Skills in Our Agent Evals"

**Fecha**: 2026-01-30
**Evaluador**: Claude (Opus 4.5)
**URL**: https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals
**Autor**: Jude Gao (Vercel)
**Fecha de Publicación**: 27 de enero de 2026

---

## Resumen

Publicación en el blog de Vercel que compara cuatro estrategias de documentación para agentes de coding en 19 tareas de Next.js 16 (APIs no incluidas en los datos de entrenamiento del modelo). Encuentra que un índice estático AGENTS.md de documentación logra una tasa de aprobación del 100% vs skills al 79% (con instrucciones explícitas) o 53% (sin ellas, igual al baseline). Hallazgo principal: las skills solo se invocaron automáticamente el 56% de las veces. Un índice comprimido de 8KB (reducido de ~40KB) mantuvo el rendimiento completo.

**Métricas clave**:

| Configuración | Tasa de Aprobación |
|---------------|-------------------|
| Baseline (sin docs) | 53% |
| Skills (por defecto) | 53% (+0pp) |
| Skills (con instrucciones) | 79% (+26pp) |
| Índice docs AGENTS.md | 100% (+47pp) |

**Desglose detallado** (Build / Lint / Test):
- AGENTS.md: 100% / 100% / 100%
- Skills + instrucciones: 95% / 100% / 84%
- Baseline: 84% / 95% / 63%

---

## Puntuación de Evaluación

| Criterio | Puntuación | Notas |
|----------|-----------|-------|
| **Relevancia** | 3/5 | Valida la arquitectura existente de CLAUDE.md; indirecto (Claude Code ≠ AGENTS.md) |
| **Originalidad** | 4/5 | Primer benchmark cuantificado de carga eager vs lazy de contexto en agentes de coding |
| **Autoridad** | 3/5 | Empleado de Vercel, metodología transparente, pero conflicto de interés (ver abajo) |
| **Precisión** | 5/5 | Las 13 afirmaciones verificadas y confirmadas contra la fuente |
| **Accionabilidad** | 3/5 | 3 inserciones quirúrgicas en secciones existentes de la guía |

**Puntuación General**: **3/5 (Pertinente)**

---

## Análisis de Brechas

### Ya Cubierto en la Guía

| Concepto del Artículo | Cobertura de la Guía | Ubicación |
|------------------------|---------------------|-----------|
| Archivos de contexto siempre cargados | Arquitectura de CLAUDE.md | ultimate-guide.md:4074-4080 |
| Tamaño de CLAUDE.md (4-8KB) | Directriz de tamaño | ultimate-guide.md:3527 |
| Skills como módulos de carga diferida | Comparación de Carga de Memoria | ultimate-guide.md:4074-4080 |
| Marketplace de skills.sh | Documentación completa | ultimate-guide.md:5606-5694 |

### Lo que es Nuevo

- **Tasa de invocación del 56%**: primeros datos cuantificados sobre la tasa de falla en auto-descubrimiento de skills
- **Benchmark de compresión a 8KB**: compresión 5x (40KB → 8KB) sin pérdida de rendimiento
- **Evidencia eager vs lazy**: primeros datos empíricos que respaldan el contexto siempre cargado sobre skills bajo demanda para instrucciones críticas

---

## Resultados de Verificación de Hechos

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| Autor: Jude Gao | ✅ | Firma del artículo |
| Fecha: 27 de enero de 2026 | ✅ | Metadata del artículo |
| AGENTS.md 100% tasa de aprobación | ✅ | Tabla del artículo |
| Skills + instrucciones: 79% | ✅ | Tabla del artículo |
| Baseline: 53% | ✅ | Tabla del artículo |
| Índice comprimido: 8KB | ✅ | Texto del artículo |
| Tamaño original: ~40KB | ✅ | Artículo ("around 40KB") |
| Skills invocadas 56% del tiempo | ✅ | Texto del artículo |
| APIs de Next.js 16 | ✅ | Artículo (múltiples referencias) |
| 12 APIs listadas | ✅ | Todas enumeradas en el artículo |
| Comando: npx @next/codemod@canary agents-md | ✅ | Bloque de código del artículo |
| Desglose Build/Lint/Test (todas las configs) | ✅ | Tabla detallada del artículo |
| Skills sin instrucciones = baseline | ✅ | Ambos al 53% |

**Confianza**: Alta (13/13 afirmaciones verificadas directamente en el artículo fuente + verificación cruzada con Perplexity)

---

## Challenge del Technical Writer

El agente cuestionó la evaluación desde una perspectiva de documentación:

**Argumentos clave**:
1. **Puntuación correcta en 3, no 4**: el artículo confirma la guía existente en lugar de introducir nueva guía. Un usuario que lee nuestra guía ya está haciendo lo correcto.
2. **56% es el hallazgo real**: el titular entierra el dato principal. Las skills fallan porque los agentes no las descubren, no porque el contenido de las skills sea malo. Claude Code ya resolvió esto con CLAUDE.md siempre cargado.
3. **Muestra demasiado pequeña**: 19 tareas, ~4 tareas de diferencia entre 100% y 79%. No es estadísticamente robusto para conclusiones amplias.
4. **Narrativa auto-interesada**: Vercel opera skills.sh Y creó el codemod de AGENTS.md. Están depreciando un posicionamiento y vendiendo otro bajo el disfraz de transparencia.
5. **Alcance de integración correcto**: 3-5 líneas, no se necesita sección dedicada.

**Ajuste de puntuación**: Ninguno (3/5 confirmado)

---

## Challenge del System Architect

El agente cuestionó la evaluación desde una perspectiva arquitectónica:

**Argumentos clave**:
1. **Puntuación correcta, razonamiento equivocado**: "Valida nuestras decisiones" es un no-argumento. Lo que salva el 3/5 es el benchmark de compresión — el único dato accionable.
2. **Patrón arquitectónico faltante**: el artículo demuestra el trade-off de **carga eager vs invocación lazy**. La guía documenta esto factualmente (tabla de línea 4074-4080) pero nunca nombra el patrón ni proporciona evidencia empírica para ello.
3. **Plan sub-especificado**: el original "3-5 líneas, 2 secciones" es un placeholder. Plan correcto: **3 líneas, 3 ubicaciones específicas** (líneas 3527, 4082, 5641).
4. **Técnica de compresión faltante**: la guía dice "mantenlo conciso" pero nunca muestra *cómo* comprimir. La compresión 5x (40KB → 8KB) sin pérdida es guía accionable que la guía carece.
5. **Brecha en criterio de decisión**: la tabla de carga de la guía (línea 4074) carece de un **criterio de criticidad** — si las instrucciones son críticas, usa CLAUDE.md (eager, 100% cargado); si son complementarias, las skills son suficientes (lazy, 56% de invocación aceptable).

**Ajuste de puntuación**: Ninguno (3/5 confirmado), pero plan de integración mejorado a 3 ubicaciones precisas.

---

## Nota de Conflicto de Interés

Vercel opera skills.sh (el marketplace de skills) y creó la herramienta `npx @next/codemod@canary agents-md` evaluada en este artículo. El artículo concluye que su propia plataforma skills.sh tiene un rendimiento inferior comparado con AGENTS.md. Si bien esto parece intelectualmente honesto (argumentando contra su propio producto), Vercel está posicionando una herramienta diferente de Vercel como el reemplazo. La metodología es transparente y reproducible, por lo que esto se nota como contexto en lugar de descalificante.

---

## Plan de Integración

Tres inserciones quirúrgicas en secciones existentes:

### 1. Tamaño de CLAUDE.md (línea ~3527)
Agregar benchmark de compresión después del párrafo de directriz de tamaño.

### 2. Key Insight de Carga de Memoria (línea ~4082)
Agregar advertencia sobre fiabilidad de invocación de skills después del key insight existente.

### 3. Trade-offs de Skills (línea ~5652)
Agregar punto sobre fiabilidad de invocación.

---

## Decisión

| Aspecto | Veredicto |
|---------|-----------|
| **Puntuación** | 3/5 (unánime entre 2 agentes de challenge) |
| **Acción** | Integrar (3 líneas, 3 secciones) |
| **Confianza** | Alta (13/13 verificados + doble challenge) |
| **Prioridad** | Baja (confirma la arquitectura existente) |
| **Insights transferibles** | Tasa de invocación del 56%, benchmark de compresión a 8KB, evidencia eager vs lazy |
