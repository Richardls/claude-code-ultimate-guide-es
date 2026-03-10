# ccboard Activity Module — Plan de Implementación

**Fecha**: 2026-02-21
**Estado**: Borrador
**Repo objetivo**: [ccboard](https://github.com/FlorianBruniaux/ccboard)
**Desencadenado por**: Pregunta del usuario sobre monitoreo de actividad de archivos/comandos/red de Claude Code

---

## Contexto

ccboard actualmente cubre gestión de sesiones, seguimiento de costos y estadísticas básicas. La capa faltante es la *auditoría de actividad*: qué archivos leyó Claude Code, qué comandos ejecutó, qué URLs consultó.

Los archivos JSONL de sesión ya contienen estos datos — cada bloque `tool_use` en mensajes de `type: "assistant"` es un registro completo de las acciones de Claude Code. El módulo Activity analiza estos datos y los presenta en una pestaña Tab 10 dedicada.

---

## Arquitectura

### Archivos Nuevos

```
ccboard-core/
├── src/
│   ├── parsers/
│   │   └── activity.rs          # Parsear bloques tool_use desde JSONL
│   └── models/
│       └── activity.rs          # Structs: ToolCall, FileAccess, BashCommand, NetworkCall, Alert

ccboard-tui/
└── src/
    └── tabs/
        └── activity.rs          # Tab 10 — Renderizado TUI

ccboard-web/
└── src/
    └── pages/
        └── activity.rs          # Ruta /activity — Renderizado Web UI
```

### Archivos Modificados

```
ccboard-core/src/db/schema.rs    # Agregar tabla activity_events
ccboard-core/src/db/queries.rs   # Agregar funciones de consulta de actividad
ccboard-tui/src/app.rs           # Registrar Tab 10
ccboard-web/src/router.rs        # Registrar ruta /activity
```

---

## Modelos de Datos

```rust
// ccboard-core/src/models/activity.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ToolCall {
    pub id: String,
    pub session_id: String,
    pub timestamp: DateTime<Utc>,
    pub tool_name: String,
    pub input: serde_json::Value,
    pub duration_ms: Option<u64>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct FileAccess {
    pub session_id: String,
    pub timestamp: DateTime<Utc>,
    pub path: String,
    pub operation: FileOperation,   // Read | Write | Edit | Glob | Grep
    pub line_range: Option<(usize, usize)>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum FileOperation {
    Read,
    Write,
    Edit,
    Glob,
    Grep,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct BashCommand {
    pub session_id: String,
    pub timestamp: DateTime<Utc>,
    pub command: String,
    pub is_destructive: bool,       // Heurística: rm -rf, git push --force, etc.
    pub output_preview: String,     // Primeros 200 caracteres del output
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct NetworkCall {
    pub session_id: String,
    pub timestamp: DateTime<Utc>,
    pub url: String,
    pub tool: NetworkTool,          // WebFetch | WebSearch | McpCall
    pub domain: String,             // Extraído de la URL
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum NetworkTool {
    WebFetch,
    WebSearch,
    McpCall { server: String },
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Alert {
    pub session_id: String,
    pub timestamp: DateTime<Utc>,
    pub severity: AlertSeverity,
    pub category: AlertCategory,
    pub detail: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum AlertSeverity {
    Info,
    Warning,
    Critical,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum AlertCategory {
    CredentialAccess,    // .env, *.pem, id_rsa
    DestructiveCommand,  // rm -rf, git push --force, DROP TABLE
    ExternalExfil,       // WebFetch a dominio desconocido
    ScopeViolation,      // Write fuera del root del proyecto
    ForcePush,           // git push --force
}
```

---

## Parser

```rust
// ccboard-core/src/parsers/activity.rs

pub fn parse_tool_calls(session_jsonl: &Path) -> Result<Vec<ToolCall>> {
    // 1. Lectura por streaming del JSONL (no cargar el archivo completo)
    // 2. Filtrar líneas donde .type == "assistant"
    // 3. Extraer bloques .message.content[].type == "tool_use"
    // 4. Mapear a structs ToolCall
    // 5. Retornar Vec<ToolCall>
}

pub fn classify_tool_calls(calls: Vec<ToolCall>) -> ActivitySummary {
    // Distribuir en colecciones tipadas
    ActivitySummary {
        file_accesses: extract_file_accesses(&calls),
        bash_commands: extract_bash_commands(&calls),
        network_calls: extract_network_calls(&calls),
        alerts: generate_alerts(&calls),
    }
}

fn is_destructive_command(cmd: &str) -> bool {
    let patterns = [
        "rm -rf", "rm -r ", "git push --force", "git push -f",
        "DROP TABLE", "DROP DATABASE", "truncate ", "git reset --hard",
        "git clean -f", "pkill", "kill -9",
    ];
    patterns.iter().any(|p| cmd.to_lowercase().contains(p))
}

fn is_sensitive_file(path: &str) -> bool {
    let patterns = [".env", ".pem", "id_rsa", "id_ed25519", ".p12",
                    "secrets.json", "credentials.json", ".npmrc", ".netrc"];
    patterns.iter().any(|p| path.contains(p))
}
```

---

## Esquema SQLite

```sql
-- Agregar a migraciones de ccboard-core/src/db/schema.rs

CREATE TABLE IF NOT EXISTS activity_events (
    id          TEXT PRIMARY KEY,
    session_id  TEXT NOT NULL,
    timestamp   TEXT NOT NULL,
    tool_name   TEXT NOT NULL,
    input_json  TEXT NOT NULL,      -- Input completo de la herramienta como JSON
    duration_ms INTEGER,
    FOREIGN KEY (session_id) REFERENCES sessions(id)
);

CREATE INDEX IF NOT EXISTS idx_activity_session ON activity_events(session_id);
CREATE INDEX IF NOT EXISTS idx_activity_tool    ON activity_events(tool_name);
CREATE INDEX IF NOT EXISTS idx_activity_ts      ON activity_events(timestamp);

CREATE TABLE IF NOT EXISTS activity_alerts (
    id          TEXT PRIMARY KEY,
    session_id  TEXT NOT NULL,
    timestamp   TEXT NOT NULL,
    severity    TEXT NOT NULL,      -- 'info' | 'warning' | 'critical'
    category    TEXT NOT NULL,
    detail      TEXT NOT NULL,
    FOREIGN KEY (session_id) REFERENCES sessions(id)
);
```

---

## Pestaña TUI (Tab 10)

### Diseño

```
┌─ Activity ─────────────────────────────────────────────────────────┐
│ Session: my-project / 2026-02-21 14:32  [←][→] navegar sesiones    │
├─────────────────────────────────────────────────────────────────────┤
│ [Files 47] [Commands 12] [Network 3] [Alerts ⚠ 2] [Timeline]      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  FILES                                                               │
│  14:32:01  READ   src/main.rs                                       │
│  14:32:04  READ   src/lib.rs                                        │
│  14:32:09  EDIT   src/main.rs          ← líneas 45-67              │
│  14:32:15  WRITE  src/new_module.rs                                 │
│  14:32:20  READ   ⚠ .env              ← acceso a credenciales      │
│                                                                      │
│  [j/k scroll] [Enter: expandir] [f: filtrar] [a: solo alertas]     │
└─────────────────────────────────────────────────────────────────────┘
```

### Sub-pestañas dentro de Activity

| Sub-pestaña | Tecla | Contenido |
|-------------|-------|-----------|
| Files | `1` | Lecturas/escrituras/ediciones de archivos con ruta, timestamp, rango de líneas |
| Commands | `2` | Comandos Bash, flag destructivo, vista previa del output |
| Network | `3` | URLs de WebFetch, llamadas MCP, lista de dominios |
| Alerts | `4` | Eventos marcados automáticamente por severidad |
| Timeline | `5` | Vista cronológica de todas las acciones (combinada) |

### Atajos de Teclado

| Tecla | Acción |
|-------|--------|
| `Tab` / `Shift+Tab` | Cambiar sub-pestañas |
| `j` / `k` | Desplazar lista |
| `Enter` | Expandir elemento (comando completo / ruta completa / vista previa de respuesta) |
| `f` | Filtrar por patrón |
| `a` | Ir a la sub-pestaña Alerts |
| `s` | Ir al selector de sesión |
| `/` | Buscar dentro de la vista actual |
| `y` | Copiar elemento seleccionado al portapapeles |
| `e` | Exportar vista actual a JSON |

---

## Página Web UI (/activity)

```
GET /activity                    → Selector de sesión → redirigir a /activity?session=ID
GET /activity?session=ID         → Vista completa de actividad para la sesión
GET /activity?session=ID&tab=files
GET /activity?session=ID&tab=commands
GET /activity?session=ID&tab=network
GET /activity?session=ID&tab=alerts
GET /activity?session=ID&tab=timeline

GET /api/activity/:session_id              → ActivitySummary JSON completo
GET /api/activity/:session_id/files        → Vec<FileAccess>
GET /api/activity/:session_id/commands     → Vec<BashCommand>
GET /api/activity/:session_id/network      → Vec<NetworkCall>
GET /api/activity/:session_id/alerts       → Vec<Alert>
GET /api/activity/:session_id/timeline     → Vec<ToolCall> ordenado por timestamp
```

---

## Reglas de Detección de Alertas

| Regla | Condición | Severidad |
|-------|-----------|-----------|
| Acceso a archivo de credenciales | Ruta de `Read` coincide con `*.env`, `*.pem`, `id_rsa`, `id_ed25519`, `secrets.json` | Warning |
| Comando bash destructivo | Input de `Bash` coincide con `rm -rf`, `git push --force`, `DROP TABLE`, `git reset --hard` | Critical |
| Force push | Input de `Bash` contiene `git push` con flag `--force` o `-f` | Critical |
| Fetch de URL externa | Dominio de URL de `WebFetch` no está en los dominios conocidos del proyecto | Info |
| Escritura fuera del root del proyecto | Ruta de `Write`/`Edit` está fuera de `$PWD` al inicio de la sesión | Warning |
| Escritura de archivo grande | Tamaño de contenido de `Write` > 100KB | Info |
| Secretos en output de bash | Vista previa del output de `Bash` coincide con `sk-`, `ghp_`, `AKIA` (prefijo de clave AWS) | Critical |

Las alertas se generan en el momento del análisis y se almacenan en `activity_alerts`. **No** bloquean Claude Code — ccboard es de solo lectura.

---

## Restricciones de Rendimiento

### Requisitos

- Tiempo de arranque: < 2s para 1000+ sesiones (misma garantía que ccboard actual)
- Análisis de JSONL: lazy — solo analizar cuando se selecciona la sesión, no al arrancar
- Caché SQLite: analizar una vez, cachear `activity_events` por session_id + mtime. Invalidar al cambiar el archivo.
- Memoria: leer JSONL línea por línea por streaming, nunca cargar el archivo completo

### Estrategia de Caché

```
Sesión seleccionada
    → Verificar SQLite: activity_events WHERE session_id = ? AND mtime = file_mtime
    → Cache hit: retornar desde DB (< 10ms)
    → Cache miss: analizar JSONL → insertar en DB → retornar (< 500ms para sesión típica)
```

### Estrategia de Índice

Analizar índice de actividad (conteos de herramientas, conteos de alertas) al arrancar junto con los metadatos de sesión — mismo patrón de lazy-index usado para la lista de sesiones. Detalle completo solo bajo demanda.

```
Arranque:
    Para cada sesión: leer solo primera/última línea → metadatos de sesión
    NO analizar bloques tool_use

Al seleccionar sesión:
    Verificar caché SQLite → analizar si está obsoleto → mostrar
```

---

## Fases de Implementación

### Fase 1: Parser + Modelos (1-2 días)

- [ ] Modelos `activity.rs`
- [ ] Parser `activity.rs` (streaming de JSONL, extracción de tool_use)
- [ ] Reglas de detección de alertas
- [ ] Tests unitarios para el parser con archivos JSONL de prueba

### Fase 2: Integración SQLite (1 día)

- [ ] Migración del esquema
- [ ] Consultas de caché (insertar / seleccionar / invalidar)
- [ ] Benchmark: arranque en frío con 1000 sesiones

### Fase 3: Pestaña TUI (2-3 días)

- [ ] Registro de Tab 10 en `app.rs`
- [ ] Renderizado de sub-pestaña Files
- [ ] Renderizado de sub-pestaña Commands
- [ ] Renderizado de sub-pestaña Network
- [ ] Renderizado de sub-pestaña Alerts
- [ ] Renderizado de sub-pestaña Timeline
- [ ] Atajos de teclado

### Fase 4: Web UI (1-2 días)

- [ ] Endpoints de API
- [ ] Enrutamiento de página /activity
- [ ] Renderizado HTML (mismo estilo que páginas existentes)

### Fase 5: Pulido (1 día)

- [ ] Exportar a JSON (tecla `e` en TUI)
- [ ] Copiar al portapapeles (tecla `y`)
- [ ] Filtrar (tecla `f`)
- [ ] Actualización de documentación en README de ccboard

---

## Fuera de Alcance

- **Monitoreo en tiempo real** (observar sesión en vivo mientras se ejecuta) — fase futura
- **Agregación entre sesiones** (ej. "todos los archivos leídos esta semana") — fase futura
- **Notificaciones de alertas** (notificaciones de escritorio/Slack) — fase futura
- **Reglas de bloqueo** (ccboard permanece de solo lectura, sin interacción con el proceso de Claude Code)

---

## Relacionado

- `guide/observability.md` — Sección "Activity Monitoring" y "External Monitoring Tools"
- `guide/data-privacy.md` — Qué sale de tu máquina y por qué
- README de ccboard — Arquitectura y guía de contribución
