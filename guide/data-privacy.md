---
title: "Guía de Privacidad de Datos y Retención"
description: "Qué datos envía Claude Code a los servidores de Anthropic y cómo proteger información sensible"
tags: [privacy, security, guide]
---

# Guía de Privacidad de Datos y Retención

> **Crítico**: Todo lo que compartes con Claude Code se envía a los servidores de Anthropic. Esta guía explica qué datos salen de tu máquina y cómo proteger información sensible.

## TL;DR - Resumen de Retención

| Configuración | Período de Retención | Entrenamiento | Cómo Habilitar |
|---------------|----------------------|---------------|-----------------|
| **Consumer (por defecto)** | 5 años | Sí | (estado por defecto) |
| **Consumer (opt-out)** | 30 días | No | [claude.ai/settings](https://claude.ai/settings/data-privacy-controls) |
| **Team / Enterprise / API** | 30 días | No (por defecto) | Usar plan Team, Enterprise o API keys |
| **ZDR (Zero Data Retention)** | 0 días del lado del servidor | No | API keys configuradas apropiadamente |

**Acción inmediata**: [Deshabilita el uso de datos para entrenamiento](https://claude.ai/settings/data-privacy-controls) para reducir la retención de 5 años a 30 días.

---

## 1. Entendiendo el Flujo de Datos

### Qué Sale de Tu Máquina

Cuando usas Claude Code, los siguientes datos se envían a Anthropic:

```
┌─────────────────────────────────────────────────────────────┐
│                      TU MÁQUINA LOCAL                        │
├─────────────────────────────────────────────────────────────┤
│  • Prompts que escribes                                      │
│  • Archivos que Claude lee (¡incluyendo .env si no se excluye!) │
│  • Resultados de servidores MCP (consultas SQL, respuestas de API) │
│  • Salidas de comandos Bash                                  │
│  • Mensajes de error y stack traces                          │
└───────────┬──────────────────┬──────────────┬───────────────┘
            │                  │              │
            ▼ HTTPS/TLS       ▼ HTTPS        ▼ HTTPS
┌───────────────────┐ ┌──────────────┐ ┌─────────────────────┐
│   ANTHROPIC API   │ │   STATSIG    │ │       SENTRY        │
├───────────────────┤ ├──────────────┤ ├─────────────────────┤
│ • Tus prompts     │ │ • Latencia,  │ │ • Logs de errores   │
│ • Respuestas del  │ │   fiabilidad │ │ • Sin código ni     │
│   modelo          │ │ • Sin código │ │   rutas de archivos │
│ • Retención según │ │   ni rutas   │ │                     │
│   tu tier         │ │              │ │                     │
└───────────────────┘ └──────────────┘ └─────────────────────┘
                       (opt-out:        (opt-out:
                       DISABLE_         DISABLE_ERROR_
                       TELEMETRY=1)     REPORTING=1)
```

### Qué Significa Esto en la Práctica

| Escenario | Datos Enviados a Anthropic |
|-----------|---------------------------|
| Le pides a Claude que lea `src/app.ts` | Contenido completo del archivo |
| Ejecutas `git status` via Claude | Salida del comando |
| MCP ejecuta `SELECT * FROM users` | Resultados de la consulta con datos de usuarios |
| Claude lee el archivo `.env` | API keys, contraseñas, secretos |
| Ocurre un error en tu código | Stack trace completo con rutas |

---

## 2. Políticas de Retención de Anthropic

### Tier 1: Consumer por Defecto (Entrenamiento Habilitado)

- **Retención**: 5 años
- **Uso**: Mejora del modelo, datos de entrenamiento
- **Aplica a**: Planes Free, Pro, Max con configuración de entrenamiento ACTIVADA

### Tier 2: Consumer Opt-Out (Entrenamiento Deshabilitado)

- **Retención**: 30 días
- **Uso**: Solo monitoreo de seguridad, prevención de abuso
- **Cómo habilitar**:
  1. Ve a https://claude.ai/settings/data-privacy-controls
  2. Deshabilita "Allow model training on your conversations"
  3. Los cambios se aplican inmediatamente

### Tier 3: Comercial (Team / Enterprise / API)

- **Retención**: 30 días
- **Uso**: Solo monitoreo de seguridad, prevención de abuso
- **Entrenamiento**: No se usa para entrenamiento por defecto (no necesita opt-out)
- **Aplica a**: Planes Team, planes Enterprise, usuarios de API, plataformas de terceros, Claude Gov

### Tier 4: Zero Data Retention (ZDR)

- **Retención**: 0 días del lado del servidor (la caché local del cliente puede persistir hasta 30 días)
- **Uso**: Nada se retiene en servidores de Anthropic
- **Requiere**: API keys configuradas apropiadamente (consulta la [documentación de Anthropic](https://www.anthropic.com/enterprise))
- **Casos de uso**: Cumplimiento HIPAA (requiere BAA separado), GDPR, PCI-DSS, contratos gubernamentales

> **Importante**: Los datos se cifran en tránsito via TLS pero **no se cifran en reposo** en los servidores de Anthropic. Ten esto en cuenta en tus evaluaciones de seguridad.

---

## 3. Riesgos Conocidos

### Riesgo 1: Lectura Automática de Archivos

Claude Code lee archivos para entender el contexto. Por defecto, esto incluye:

- Archivos `.env` y `.env.local` (API keys, contraseñas)
- `credentials.json`, `secrets.yaml` (cuentas de servicio)
- Llaves SSH si están en el alcance del workspace
- Cadenas de conexión a bases de datos

**Mitigación**: Configura `excludePatterns` (ver Sección 4).

### Riesgo 2: Acceso a Base de Datos via MCP

Cuando configuras servidores MCP de bases de datos (Neon, Supabase, PlanetScale):

```
Tu Consulta: "Show me recent orders"
            ↓
MCP Ejecuta: SELECT * FROM orders LIMIT 100
            ↓
Resultados Enviados: 100 filas con nombres, emails, direcciones de clientes
            ↓
Almacenado en Anthropic: Según tu tier de retención
```

**Mitigación**: Nunca conectes bases de datos de producción. Usa dev/staging con datos anonimizados.

### Riesgo 3: Salida de Comandos de Shell

Los comandos Bash y su salida se incluyen en el contexto:

```bash
# Esta salida va a Anthropic:
$ env | grep API
OPENAI_API_KEY=sk-abc123...
STRIPE_SECRET_KEY=sk_live_...
```

**Mitigación**: Usa hooks para filtrar salidas sensibles de comandos.

### Riesgo 4: El Comando `/bug` Envía Todo (Retenido 5 Años)

Cuando ejecutas `/bug` en Claude Code, tu **historial completo de conversación** (incluyendo todo el código, contenido de archivos y potencialmente secretos) se envía a Anthropic para triaje de bugs. Estos datos se retienen por **5 años**, independientemente de tu configuración de opt-out de entrenamiento.

Esto es independiente de tus preferencias de privacidad: incluso con entrenamiento deshabilitado y retención de 30 días, los reportes de bugs siguen su propia política de retención de 5 años.

**Mitigación**: Deshabilita el comando completamente si trabajas con bases de código sensibles:

```bash
export DISABLE_BUG_COMMAND=1
```

O agrégalo a tu perfil de shell (`~/.zshrc`, `~/.bashrc`) para hacerlo permanente.

### Riesgo 5: Incidentes Documentados de la Comunidad

| Incidente | Fuente |
|-----------|--------|
| Claude lee `.env` por defecto | r/ClaudeAI, GitHub issues |
| Intentos de DROP TABLE en MCP mal configurado | r/ClaudeAI |
| Credenciales expuestas via variables de entorno | GitHub issues |
| Inyección de prompt via servidores MCP maliciosos | r/programming |

---

## 4. Medidas de Protección

### Acciones Inmediatas

#### 4.1 Opt-Out de Entrenamiento

1. Visita https://claude.ai/settings/data-privacy-controls
2. Desactiva "Allow model training"
3. La retención se reduce de 5 años a 30 días

#### 4.2 Configurar Exclusiones de Archivos

En `.claude/settings.json`, usa `permissions.deny` para bloquear el acceso a archivos sensibles:

```json
{
  "permissions": {
    "deny": [
      "Read(./.env*)",
      "Edit(./.env*)",
      "Write(./.env*)",
      "Bash(cat .env*)",
      "Bash(head .env*)",
      "Read(./secrets/**)",
      "Read(./**/credentials*)",
      "Read(./**/*.pem)",
      "Read(./**/*.key)",
      "Read(./**/service-account*.json)"
    ]
  }
}
```

> **Nota**: Las configuraciones antiguas `excludePatterns` e `ignorePatterns` fueron deprecadas en octubre 2025. Usa `permissions.deny` en su lugar.

> **Advertencia**: `permissions.deny` tiene [limitaciones conocidas](./security-hardening.md#known-limitations-of-permissionsdeny). Para defensa en profundidad, combina con hooks de seguridad y gestión externa de secretos.

#### 4.3 Usar Hooks de Seguridad

Crea `.claude/hooks/PreToolUse.sh`:

```bash
#!/bin/bash
INPUT=$(cat)
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool.name')

if [[ "$TOOL_NAME" == "Read" ]]; then
    FILE_PATH=$(echo "$INPUT" | jq -r '.tool.input.file_path')

    # Block reading sensitive files
    if [[ "$FILE_PATH" =~ \.env|credentials|secrets|\.pem|\.key ]]; then
        echo "BLOCKED: Attempted to read sensitive file: $FILE_PATH" >&2
        exit 2  # Block the operation
    fi
fi
```

#### 4.4 Opt-Out de Telemetría y Reporte de Errores

Claude Code se conecta a servicios de terceros para métricas operativas (Statsig) y registro de errores (Sentry). Estos no incluyen tu código ni rutas de archivos, pero puedes deshabilitarlos completamente:

| Variable | Qué Deshabilita |
|----------|-----------------|
| `DISABLE_TELEMETRY=1` | Métricas operativas de Statsig (latencia, fiabilidad, patrones de uso) |
| `DISABLE_ERROR_REPORTING=1` | Registro de errores de Sentry |
| `DISABLE_BUG_COMMAND=1` | El comando `/bug` (previene envío del historial completo de conversación) |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` | Todo el tráfico de red no esencial de una vez |
| `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` | Encuestas de calidad de sesión (nota: las encuestas solo envían tu calificación numérica, nunca transcripciones) |

Agrega estos a tu perfil de shell para efecto permanente:

```bash
# En ~/.zshrc o ~/.bashrc
export DISABLE_TELEMETRY=1
export DISABLE_ERROR_REPORTING=1
export DISABLE_BUG_COMMAND=1
```

> **Nota**: Cuando usas proveedores Bedrock, Vertex o Foundry, todo el tráfico no esencial (telemetría, reporte de errores, comando bug, encuestas) se deshabilita por defecto.

### Mejores Prácticas para MCP

| Regla | Justificación |
|-------|---------------|
| **Nunca conectes bases de datos de producción** | Todos los resultados de consultas se envían a Anthropic |
| **Usa usuarios de base de datos de solo lectura** | Previene accidentes de DROP/DELETE/UPDATE |
| **Anonimiza datos de desarrollo** | Reduce el riesgo de exposición de PII |
| **Crea conjuntos de datos de prueba mínimos** | Menos datos = menos riesgo |
| **Audita las fuentes de servidores MCP** | MCPs de terceros pueden tener vulnerabilidades |

### Para Equipos

| Entorno | Recomendación |
|---------|---------------|
| **Desarrollo** | Opt-out + exclusiones + datos anonimizados |
| **Staging** | Considera Enterprise API si manejas datos reales |
| **Producción** | NUNCA conectes Claude Code directamente |

---

## 5. Comparación con Otras Herramientas

| Característica | Claude Code + MCP | Cursor | GitHub Copilot |
|----------------|-------------------|--------|----------------|
| Alcance de datos enviados | Resultados SQL completos, archivos | Fragmentos de código | Fragmentos de código |
| Acceso a BD de producción | Sí (via MCP) | Limitado | No diseñado para eso |
| Retención por defecto | 5 años | Variable | 30 días |
| Entrenamiento por defecto | Sí | Opt-in | Opt-in |

**Diferencia clave**: MCP crea una superficie de ataque única porque los servidores MCP son procesos separados con acceso independiente a la red/sistema de archivos.

---

## 6. Consideraciones Empresariales

### Cuándo Usar Enterprise API (ZDR)

- Manejo de PII (nombres, emails, direcciones)
- Industrias reguladas (HIPAA, GDPR, PCI-DSS)
- Procesamiento de datos de clientes
- Contratos gubernamentales
- Servicios financieros

### Lista de Verificación de Evaluación

- [ ] Existe una política de clasificación de datos para tu organización
- [ ] El tier de API coincide con los requisitos de sensibilidad de datos
- [ ] El equipo está capacitado en controles de privacidad
- [ ] Existe un plan de respuesta a incidentes para posible exposición de datos
- [ ] Se completó la revisión legal/de cumplimiento

---

## 7. Referencia Rápida

### Enlaces

| Recurso | URL |
|---------|-----|
| Configuración de privacidad | https://claude.ai/settings/data-privacy-controls |
| Política de uso de Anthropic | https://www.anthropic.com/policies |
| Información empresarial | https://www.anthropic.com/enterprise |
| Términos de servicio | https://www.anthropic.com/legal/consumer-terms |

### Comandos

```bash
# Verificar configuración actual de Claude
claude /config

# Verificar que las exclusiones estén cargadas
claude /status

# Ejecutar auditoría de privacidad
./examples/scripts/audit-scan.sh
```

### Lista de Verificación Rápida

- [ ] Opt-out de entrenamiento habilitado en claude.ai/settings
- [ ] Archivos `.env*` bloqueados via `permissions.deny` en settings.json
- [ ] Sin conexiones de bases de datos de producción via MCP
- [ ] Hooks de seguridad instalados para acceso a archivos sensibles
- [ ] El equipo está al tanto del flujo de datos hacia Anthropic

---

## 8. Consideraciones de Propiedad Intelectual

> **Descargo de responsabilidad**: Esto no es asesoría legal. Consulta a un abogado calificado para tu situación específica.

Cuando uses herramientas de generación de código con IA, discute estos puntos con tu equipo legal:

| Consideración | Qué Discutir |
|---------------|--------------|
| **Propiedad** | El estado de copyright del código generado por IA permanece legalmente indefinido en la mayoría de las jurisdicciones |
| **Contaminación de licencias** | Los datos de entrenamiento pueden incluir código open-source con licencias copyleft (GPL, AGPL) que podrían afectar tu base de código |
| **Indemnización del proveedor** | Algunos planes enterprise ofrecen protección legal (ej., Microsoft Copilot Enterprise incluye indemnización por PI) |
| **Cumplimiento sectorial** | Industrias reguladas (salud, finanzas, gobierno) pueden tener requisitos adicionales de PI |

Esta guía se enfoca en el uso de Claude Code — no en estrategia legal. Para orientación sobre PI, consulta recursos legales especializados o el área legal de tu organización.

---

## 9. Gobernanza y Valores de Claude

### Framework de Constitutional AI

Anthropic publicó la constitución de Claude en enero de 2026 (licencia CC0 - dominio público). Este documento define la jerarquía de valores que guía el comportamiento de Claude:

**Orden de Prioridad** (usado para resolver conflictos):

1. **Ampliamente seguro** - Nunca comprometer la supervisión y control humano
2. **Ampliamente ético** - Honestidad, evitar daños, buena conducta
3. **Cumplimiento con Anthropic** - Guías y políticas internas
4. **Genuinamente útil** - Utilidad real para usuarios y sociedad

### Qué Significa Esto para los Usuarios de Claude Code

| Escenario | Comportamiento Esperado |
|-----------|------------------------|
| Solicitudes sensibles en seguridad | Claude prioriza la seguridad sobre la utilidad (puede ser más conservador) |
| Biología/química en zona gris | Puede declinar o pedir contexto para evaluar implicaciones de seguridad |
| Conflictos éticos | Seguirá la jerarquía: seguridad > ética > cumplimiento > utilidad |

### Por Qué Esto Importa

- **Fuente de datos de entrenamiento**: La constitución se usa para generar ejemplos sintéticos de entrenamiento
- **Especificación de comportamiento**: Documento de referencia que explica salidas intencionales vs accidentales
- **Auditoría y gobernanza**: Proporciona fundamento legal/ético para revisiones de cumplimiento
- **Tus propios agentes**: La licencia CC0 permite reutilización/adaptación para modelos personalizados

### Recursos

- Texto completo de la constitución: https://www.anthropic.com/constitution
- Versión PDF: https://www-cdn.anthropic.com/.../claudes-constitution.pdf
- Anuncio: https://www.anthropic.com/news/claude-new-constitution
- Investigación de alineamiento: https://alignment.anthropic.com/

---

## Registro de Cambios

- 2026-02: Modelo de retención corregido (de 3 tiers a 4 tiers), agregada advertencia del comando /bug, variables de opt-out de telemetría, divulgación de cifrado en reposo, condiciones ZDR actualizadas
- 2026-01: Agregada sección de gobernanza de Claude y framework de constitutional AI
- 2026-01: Agregada sección de consideraciones de propiedad intelectual
- 2026-01: Versión inicial - documentando políticas de retención y medidas de protección
