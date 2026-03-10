# Evaluación de Recurso: Claude Code Remote Control

**Fecha**: 2026-02-25
**Evaluador**: Claude (claude-sonnet-4-6)
**Estado**: Completado

---

## Metadatos

| Campo | Valor |
|-------|-------|
| **URL** | https://code.claude.com/docs/en/remote-control |
| **Tipo** | Documentación oficial de Anthropic + anuncio de feature |
| **Fecha** | 2026-02-25 |
| **Puntuación** | 4/5 |
| **Decisión** | Integrar esta semana |

---

## 1. Resumen del Contenido

Remote Control permite continuar una sesión local de Claude Code desde un teléfono, tablet o navegador web (claude.ai/code o la app móvil de Claude en iOS/Android).

**Dos modos de activación:**
- `claude remote-control` — nuevo subcomando CLI
- `/remote-control` o `/rc` — slash command desde una sesión activa

**Arquitectura clave:**
- La ejecución es 100% local — la terminal hace todo el trabajo
- La interfaz móvil/web es una ventana remota hacia la sesión local
- Solo HTTPS saliente, cero puertos entrantes, credenciales con alcance limitado y vida corta

**Disponibilidad:** Research Preview en planes Pro y Max. NO disponible en Team, Enterprise, ni API keys.

**Funcionalidades:** Código QR + URL de sesión para conexión rápida, auto-habilitación vía `/config`, comando `/mobile` para enlaces de descarga de la app.

**Limitaciones:** 1 sesión remota a la vez, la terminal debe permanecer abierta, ~10min de timeout por red.

---

## 2. Puntuación de Pertinencia

**Puntuación: 4/5 — Muy Pertinente (mejora significativa)**

| Puntuación | Significado |
|------------|-------------|
| 5 | Esencial — Brecha importante en la guía |
| **4** | **Muy pertinente — Mejora significativa** |
| 3 | Pertinente — Complemento útil |
| 2 | Marginal — Info secundaria |
| 1 | Fuera de alcance — No pertinente |

**Justificación:**
- Feature completamente nueva, cero cobertura en ultimate-guide.md
- Parcialmente rastreada en el tracker de releases (v2.1.51 y v2.1.53)
- Introduce un nuevo paradigma de acceso (ejecución local + UI remota)
- SIN EMBARGO: research preview (no GA), alcance limitado Pro/Max, API potencialmente inestable

---

## 3. Análisis de Brechas

| Aspecto | Doc oficial Anthropic | Nuestra guía |
|---------|----------------------|--------------|
| Feature Remote Control | Documentación detallada completa | Cero mención en ultimate-guide.md |
| Comando `claude remote-control` | Documentado con flags | Falta en el cheatsheet |
| Slash commands `/rc` y `/remote-control` | Documentados | Faltantes |
| Modelo de seguridad | Detallado (HTTPS saliente, credenciales) | No cubierto |
| Diferencia vs "Claude Code on the Web" | Tabla comparativa clara | No cubierto |
| Código QR + URL de sesión | Flujo de trabajo detallado | No cubierto |
| Auto-habilitación de config | Vía `/config` | No cubierto |
| Tracker de releases | v2.1.51 y v2.1.53 | Ya actualizado |
| Comando `/mobile` | Mencionado | Falta en la guía |

---

## 4. Recomendaciones de Integración

### Archivos a modificar

| Archivo | Acción | Prioridad |
|---------|--------|-----------|
| `guide/ultimate-guide.md` | Nueva sección 9.22 "Remote Control" | Alta |
| `guide/cheatsheet.md` | Agregar `/remote-control`, `/rc`, `/mobile` a la tabla de comandos | Alta |
| `machine-readable/reference.yaml` | Agregar entrada `remote-control` con línea destino | Alta |
| `guide/security-hardening.md` | Nota sobre implicaciones de seguridad del acceso remoto | Media |

### Contenido a documentar

1. **Qué es Remote Control** — definición, diferencia vs "Claude Code on the Web" y vs Teleportation
2. **Configuración** — requisitos (Pro/Max, /login, workspace trust)
3. **Dos flujos de trabajo** — `claude remote-control` (CLI) vs `/rc` (desde sesión)
4. **Conexión** — código QR, URL, app móvil, lista de sesiones
5. **Configuración** — auto-habilitación vía `/config`
6. **Seguridad** — modelo solo-saliente, credenciales con alcance limitado
7. **Limitaciones** — 1 sesión, terminal abierta, timeout 10min, **los slash commands no funcionan en la UI remota**
8. **Aviso** — Research Preview claramente indicado

---

## 5. Challenge (Revisión Técnica)

**Puntuación ajustada: 4/5** (rebajada desde 5)

**Razones de la rebaja:**
- Research preview, no GA → riesgo de documentar contenido que cambia
- Alcance restringido Pro/Max → la mayoría de usuarios pro (Team/Enterprise) no tienen acceso
- La documentación oficial de Anthropic ya es accesible → la guía no es la primera fuente para early adopters

**Puntos omitidos en la evaluación inicial:**
- Distinción entre flujo de trabajo CLI (`claude remote-control` con flags `--verbose`, `--sandbox`) vs slash command (`/rc` sin flags)
- Impacto para entornos enterprise con proxy/VPN/firewall restrictivo
- Comando `/mobile` para descargar la app de Claude (mencionado en la doc, no en nuestra guía)
- Comparación con alternativas existentes (SSH + terminal móvil, tmux, VS Code remote)

**Riesgos de no integración:**
- Corto plazo (1-2 semanas): bajo, los early adopters leen la doc de Anthropic
- Mediano plazo (1 mes): moderado si la feature pasa a GA
- Largo plazo: alto si remote-control se convierte en modo de interacción estándar

**Riesgo principal: sobre-documentar un preview inestable** → solución: documentar con aviso claro de "Research Preview"

---

## 6. Fact-Check

| Afirmación | Verificada | Fuente |
|------------|-----------|--------|
| Disponible en Pro y Max | ✅ | Doc oficial + Perplexity (múltiples fuentes) |
| Research preview | ✅ | Doc oficial ("research preview") |
| No en Team/Enterprise | ✅ | Doc oficial ("not available on Team or Enterprise") |
| Solo HTTPS saliente | ✅ | Doc oficial ("never opens inbound ports") |
| Timeout ~10 min | ✅ | Doc oficial ("more than roughly 10 minutes") |
| v2.1.51 primera mención | ✅ | claude-code-releases.yaml línea 47 |
| `/rc` alias de `/remote-control` | ✅ | Doc oficial |
| Código QR vía barra espaciadora | ✅ | Doc oficial ("press spacebar to show a QR code") |
| App de Claude iOS + Android | ✅ | Doc oficial (enlaces App Store + Play Store) |
| "$2.5B annualized revenue" (Perplexity) | No verificable | Afirmación de artículo MLQ.ai, no en doc oficial. Ignorado. |
| "29M daily VS Code installations" (Perplexity) | No verificable | Afirmación de artículo, no en doc oficial. Ignorado. |

---

## 7. Artículos de la Comunidad Encontrados

| Fuente | Título | Fecha | Tipo |
|--------|--------|-------|------|
| HelpNetSecurity | "Anthropic's Remote Control feature brings Claude Code to mobile" | 2026-02-25 | Artículo de prensa |
| TechRadar | "Anthropic reveals Remote Control, a mobile version of Claude Code" | 2026-02-25 | Artículo de prensa |
| MLQ.ai | "Anthropic Launches Remote Control Feature for Claude Code" | 2026-02-25 | Artículo tech |
| AwesomeAgents.ai | "Claude Code Gets Remote Control" | 2026-02-24 | Artículo tech |
| YouTube | "RIP OpenClaw!? This New Claude Code Feature is CRAZY!" | 2026-02-25 | Video |
| YouTube | "Claude Code Just Destroyed OpenClaw (new /remote-control)" | 2026-02-24 | Video |
| Binance Square | "Claude Code Introduces Remote Control Feature for Max Users" | 2026-02-25 | Noticias |

**Observaciones:** Interés significativo de la comunidad. Varios artículos comparan con OpenClaw (alternativa open-source que Remote Control podría volver obsoleta). Cobertura de prensa significativa para una feature en preview.

---

## 8. Feedback de la Comunidad (Slack FR, 2026-02-25)

Fuente: Discusión en Slack de desarrolladores francófonos (~15 mensajes, 7 participantes)

### Hallazgos de Campo (No en la Doc Oficial)

| Observación | Impacto en la guía |
|-------------|-------------------|
| Los permisos Bash/AskUserQuestion aparecen en el teléfono | Documentar: el móvil sirve como terminal de aprobación |
| Los slash commands (`/new`, `/compact`) NO FUNCIONAN en remoto — se tratan como texto plano | **Limitación importante que falta en la doc oficial** |
| Los Skills SÍ se cargan bajo demanda en remoto | Positivo: los skills funcionan |
| Funciona en VM remota (Clever Cloud) en tmux | Caso de uso avanzado a documentar |
| Solución multi-sesión: múltiples pestañas tmux, cada una con su propia sesión claude | Patrón a documentar (evita el límite de sesión única) |
| Configuración de servidor: 6-8 sesiones de Claude en tmux, sin interrupción al viajar | Arquitectura avanzada a documentar |
| happy.engineering = principal alternativa open-source ahora "obsoleta" | Mencionar en comparación |

### Preocupaciones de Seguridad (Devs Senior)

| Preocupación | Análisis |
|-------------|----------|
| "C'est une sacree RCE qu'ils introduisent là" (Frédéric C.) | Cierto: la URL de sesión = clave de acceso en vivo a la terminal local. Superficie de ataque real. |
| "Mon CISO va bientôt me challenger" (Mat F.) | Implicación enterprise: incluso con plan personal, si se usa en máquina corporativa |
| Los permisos por comando limitan el riesgo pero "un atacante diría sí a todo" | Matiz válido: la aprobación móvil protege contra acciones no intencionales, no contra un atacante activo |
| Sugerencia: usar en "estación de trabajo reforzada y confiable tipo Chromebook" | Buena práctica a documentar |

### Sentimiento General

- **Fuerte entusiasmo**: "KILLER FEATURE", "por fin", "aquí está"
- **Adopción inmediata**: varios lo probaron pocas horas después del anuncio
- **Alternativas vueltas obsoletas**: happy.engineering, hacks SSH/VPS, OpenClaw
- **Madurez percibida**: "bastante limitado por ahora" (Hubert), sesión única, sin slash commands
- **Puntuación de adopción**: 8/10 (entusiasmo) pero 5/10 (madurez actual)

---

## 9. Decisión Final

- **Puntuación final**: 4/5
- **Acción**: Integrar esta semana con aviso de "Research Preview"
- **Confianza**: Alta (doc oficial verificada, feedback de comunidad confirmado, múltiples fuentes de prensa)

### Valor Agregado vs Doc Oficial

Gracias al feedback de la comunidad, la guía puede ofrecer **contenido original** que no está en la doc de Anthropic:

1. **Limitación de slash commands en remoto** (`/new`, `/compact` tratados como texto) — no documentado
2. **Patrón multi-sesión con tmux** para evadir el límite de sesión única
3. **Arquitectura de servidor permanente**: tmux + VM remota + remote-control
4. **Análisis de seguridad de la comunidad**: superficie RCE, implicaciones CISO, buenas prácticas (estación reforzada)
5. **Comparación de alternativas**: happy.engineering, OpenClaw, túneles SSH, configuraciones VPS
