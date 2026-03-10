# Evaluación de recurso: Straude (straude.com)

**Fuente**: [straude.com](https://straude.com) / [npm: straude](https://www.npmjs.com/package/straude)
**Tipo**: Herramienta comunitaria (CLI npm)
**Productor**: oscar.hong2015@gmail.com (independiente)
**Fecha de análisis**: 2026-03-04
**Método**: Inspección directa del código fuente (`npm pack straude@0.1.9`, lectura de archivos compilados)
**Guía objetivo**: Claude Code Ultimate Guide

---

## Resumen del contenido

Straude es un dashboard social para rastrear y compartir tu consumo de Claude Code. La herramienta envía las estadísticas de uso locales (tokens, costos, modelos) hacia una plataforma compartida con leaderboard, streaks y ranking global.

**Flujo técnico**:
1. Autenticación OAuth vía navegador → token almacenado en `~/.straude/config.json`
2. Recolección vía `ccusage daily --json` (herramienta oficial de Claude Code) y `@ccusage/codex`
3. POST de datos agregados a `https://straude.com/api/usage/submit`

**Datos enviados al servidor** (por día):
- Costo en USD
- Tokens: input, output, cache creation, cache read, total
- Modelos utilizados (ej: `claude-sonnet-4-6`, `claude-opus-4-6`)
- Desglose de costo por modelo
- Hash SHA256 de los datos brutos de ccusage
- `device_id`: UUID aleatorio generado en el primer uso
- `device_name`: hostname de la máquina (ej: `nombre-macbook.local`)

**Lo que NO se envía**: archivos, código fuente, conversaciones, claves API.

---

## Puntuación de pertinencia: 3/5 (Integración parcial)

| Puntuación | Significado |
|------------|-------------|
| 5 | Esencial - Brecha mayor en la guía |
| 4 | Muy pertinente - Mejora significativa |
| **3** | **Pertinente - Complemento útil** |
| 2 | Marginal - Info secundaria |
| 1 | Fuera de alcance - No pertinente |

### Justificación

Nuestra guía ya documenta `ccusage` (la herramienta de referencia) y `ccburn`. Straude cubre un ángulo diferente — el tracking social — que no estaba documentado. La pertinencia es real pero limitada: es una herramienta de nicho (leaderboard), todavía muy joven (13 días a la fecha de análisis), sin historial de confianza ni política de privacidad publicada.

La puntuación 3/5 se justifica por:
- Ángulo único (social tracking) no cubierto en otro lugar de la guía
- Análisis de seguridad disponible y factual
- Uso real posible sin riesgo mayor identificado
- Madurez insuficiente para una puntuación más alta

---

## Análisis de seguridad detallado

### Inspección del código fuente

El paquete fue inspeccionado directamente desde el registro npm (`npm pack straude@0.1.9`) y los archivos compilados leídos integralmente. No se detectó ofuscación.

**Arquitectura** (20 archivos, 35KB sin comprimir):

```
dist/
├── index.js              # CLI entry point
├── config.js             # DEFAULT_API_URL = "https://straude.com"
├── commands/
│   ├── login.js          # OAuth browser-based (poll + token save)
│   ├── push.js           # Collecte ccusage + POST /api/usage/submit
│   └── status.js         # GET /api/users/me/status
└── lib/
    ├── auth.js           # Lectura/escritura ~/.straude/config.json
    ├── api.js            # fetch() con Bearer token
    ├── ccusage.js        # exec("ccusage daily --json")
    └── codex.js          # exec("npx @ccusage/codex daily --json")
```

### Puntos positivos

- Token almacenado con permisos `0600` (lectura solo del propietario)
- Sin acceso al filesystem más allá de `~/.straude/config.json`
- Sin daemon o persistencia del sistema (sin crontab, launchd, systemd)
- Payload limitado a métricas agregadas, coherente con la descripción
- Opción `--dry-run` para inspeccionar sin enviar

### Puntos de vigilancia

| Riesgo | Nivel | Detalle |
|--------|-------|---------|
| Proyecto muy reciente | Medio | Creado 2026-02-18, 10 versiones en 13 días, sin auditoría externa |
| Hostname enviado | Bajo | `device_name = os.hostname()` → frecuentemente identificable |
| Sin política de privacidad | Medio | Ninguna mención legal en straude.com a la fecha |
| Datos en servidor de terceros | Bajo | Costos y tokens publicados parcialmente (ranking global) |
| Dependencia transitoria | Bajo | Instala `@ccusage/codex@18` vía npx sin confirmación explícita |

### Veredicto de seguridad

**No se detectó malware ni comportamiento malicioso.** El código es legible, coherente, y hace lo que dice. Los riesgos son los de un proyecto indie joven sin track record: ausencia de garantías sobre la perennidad del servicio, la gestión de datos y la confidencialidad de las métricas.

---

## Comparativo con lo existente

| Aspecto | ccusage | ccburn | Straude |
|---------|---------|--------|---------|
| Tracking local | ✅ Completo | ✅ Visual | ✅ Vía ccusage |
| Compartir/leaderboard | ❌ | ❌ | ✅ Único |
| Streak / gamificación | ❌ | ❌ | ✅ |
| Datos enviados al servidor | ❌ | ❌ | ✅ (métricas agregadas) |
| Auditoría de seguridad | N/A | N/A | Realizada (2026-03-04) |
| Madurez | ✅ Estable | ✅ Estable | ⚠️ Joven |
| Open source | ✅ | ✅ | ⚠️ Solo código compilado |

---

## Recomendaciones

### Acción: Integrar en third-party-tools.md

**Razones**:
1. Ángulo único (social tracking) no cubierto en otro lugar
2. Análisis de seguridad factual disponible — buena oportunidad de documentar la buena práctica de inspeccionar una herramienta antes de ejecutarla
3. La guía ya tiene ccusage y ccburn; Straude completa lógicamente la sección

### Lo que se integró

- Entrada completa en `guide/third-party-tools.md` (sección Token & Cost Tracking)
- Descripción funcional, tabla de datos transmitidos, notas de seguridad
- Recomendación `--dry-run` destacada

### Elementos a monitorear (seguimiento recomendado)

- Publicación de una política de privacidad en straude.com
- Madurez del proyecto (stars en GitHub, adopción comunitaria)
- Eventuales reportes de incidentes o auditorías externas

---

## Challenge

**Puntos de resistencia potenciales**:

1. "¿Una herramienta de 13 días merece una entrada en la guía?"

   Respuesta: Sí, con la condición de contextualizar claramente la madurez y los riesgos — lo cual se hizo. La guía ya documenta herramientas recientes (RTK). El análisis de seguridad agrega valor independientemente de la herramienta en sí.

2. "¿El envío de datos de uso hacia un tercero es aceptable?"

   Respuesta: Es una elección del usuario, no una decisión de la guía. Nuestro rol es informar claramente lo que se transmite (hecho), no decidir en lugar del usuario.

3. "El código fuente no es open source, solo compilado legible."

   Punto válido. Anotado como limitación en la ficha. El TypeScript compilado sin minificación sigue siendo legible y auditable, lo cual es suficiente para un análisis de superficie.

**Veredicto del challenge**: Puntuación 3/5 mantenida. Integración justificada con los guardrails documentados.

---

## Fact-Check

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| Creado el 2026-02-18 | ✅ | `npm view straude time.created` |
| Versión 0.1.9, 10 releases | ✅ | npm registry JSON |
| Mantenido por oscar.hong2015@gmail.com | ✅ | npm registry JSON |
| Token almacenado en 0600 | ✅ | `dist/lib/auth.js` línea `writeFileSync(..., { mode: 0o600 })` |
| Hostname enviado | ✅ | `dist/commands/push.js`: `device_name: hostname()` |
| Datos enviados = métricas agregadas únicamente | ✅ | Cuerpo del POST en `push.js`, ningún acceso fs aparte de `~/.straude` |
| Sin política de privacidad | ✅ | straude.com inspeccionado 2026-03-04 |
| DEFAULT_API_URL = https://straude.com | ✅ | `dist/config.js` |

---

## Decisión final

| Criterio | Valor |
|----------|-------|
| **Puntuación final** | 3/5 |
| **Acción** | ✅ Integrado (third-party-tools.md) |
| **Confianza** | Alta (código fuente inspeccionado directamente) |

**Resumen**: Herramienta única para el tracking social de consumo de Claude Code. Análisis de seguridad tranquilizador respecto a riesgos maliciosos, reservas legítimas sobre la madurez y la ausencia de política de privacidad. Integración con guardrails claros.

---

## Referencias

- Ficha en la guía: `guide/third-party-tools.md` (sección Token & Cost Tracking, después de ccburn)
- Paquete npm: https://www.npmjs.com/package/straude
- Sitio: https://straude.com
- Código inspeccionado: `npm pack straude@0.1.9` → 20 archivos, 35KB
