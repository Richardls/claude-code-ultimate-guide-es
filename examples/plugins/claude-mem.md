---
title: "Plantilla del Plugin claude-mem"
description: "Plugin de memoria persistente automática que captura llamadas a herramientas y decisiones entre sesiones"
tags: [plugin, memory, integration]
---

# Plantilla del Plugin claude-mem

**Propósito**: Memoria persistente automática entre sesiones de Claude Code
**Repositorio**: https://github.com/thedotmack/claude-mem
**Tipo**: Plugin oficial (26.5k+ estrellas)
**Licencia**: AGPL-3.0 + PolyForm Noncommercial

---

## Qué Hace

claude-mem captura automáticamente **todo lo que Claude hace** durante tus sesiones de programación:
- Llamadas a herramientas (Read, Edit, Bash, Grep, etc.)
- Observaciones y descubrimientos
- Decisiones arquitectónicas
- Modificaciones de archivos

Luego **inyecta de manera inteligente** el contexto relevante cuando te reconectas al proyecto.

**Resultado**: No más "¿qué hicimos la última vez?" → Claude recuerda.

---

## Instalación

### Vía Plugin Marketplace (Recomendado)

```bash
# Agregar marketplace
/plugin marketplace add thedotmack/claude-mem

# Instalar plugin
/plugin install claude-mem

# Reiniciar Claude Code
exit
claude
```

### Instalación Manual

```bash
# Clonar repositorio
git clone https://github.com/thedotmack/claude-mem.git ~/.claude/plugins/claude-mem

# Instalar dependencias
cd ~/.claude/plugins/claude-mem
bun install

# Reiniciar Claude Code
```

---

## Configuración

### Configuración por Defecto

claude-mem funciona **directamente** con valores por defecto sensatos:

```json
{
  "worker": {
    "port": 37777,
    "host": "localhost"
  },
  "storage": {
    "location": "~/.claude-mem/claude-mem.db",
    "backend": "sqlite"
  },
  "indexation": {
    "provider": "chroma",
    "embeddings": "claude"
  },
  "privacy": {
    "excludeTags": ["<private>", "</private>"]
  }
}
```

### Configuración Personalizada

Crea `~/.claude-mem/config.json`:

```json
{
  "worker": {
    "port": 38888,
    "host": "localhost"
  },
  "compression": {
    "enabled": true,
    "summaryLength": "medium"
  },
  "privacy": {
    "excludeTags": ["<private>", "</private>", "<secret>", "</secret>"],
    "autoDetectSecrets": false
  },
  "storage": {
    "maxObservations": 10000,
    "retentionDays": 90
  }
}
```

**Opciones**:

| Opción | Valores | Descripción |
|--------|---------|-------------|
| `compression.enabled` | true/false | Habilitar compresión con IA (por defecto: true) |
| `compression.summaryLength` | short/medium/long | Verbosidad del resumen |
| `privacy.autoDetectSecrets` | true/false | Auto-detectar API keys (por defecto: false) |
| `storage.maxObservations` | número | Máximo de observaciones a almacenar |
| `storage.retentionDays` | número | Auto-eliminar después de N días |

---

## Uso

### Captura Automática (Comportamiento por Defecto)

**No se necesitan comandos** — claude-mem automáticamente:

1. **Captura** el uso de herramientas vía lifecycle hooks
2. **Comprime** las observaciones con resúmenes de IA
3. **Indexa** vía base de datos vectorial Chroma
4. **Inyecta** contexto relevante al inicio de sesión

**Ejemplo de Flujo de Sesión**:

```
Sesión 1 (Día 1):
User: "Explore auth module"
Claude: [Lee auth.service.ts, session.middleware.ts]
claude-mem: [Captura] "Exploración de auth: validación JWT, middleware de sesión"

Sesión 2 (Día 2):
Claude: [Auto-inyectado]
"Anteriormente: Exploró módulo de auth.
 Archivos: auth.service.ts, session.middleware.ts
 Hallazgo clave: Validación JWT en validateToken()"
User: "Refactor auth to use jose library"
Claude: [Ya tiene contexto, sin re-lectura]
```

---

### Búsqueda en Lenguaje Natural (Skill)

Busca en tu historial de sesiones usando lenguaje natural:

```bash
# Buscar temas específicos
"Search my memory for authentication decisions"
"What files did we modify for the payment bug?"
"Remind me why we chose Zod over Yup"
"Show me all sessions where we worked on the API"
```

El skill devuelve:
- Sesiones coincidentes con resúmenes
- Observaciones relevantes
- Historial de modificación de archivos
- Decisiones arquitectónicas

---

### Dashboard Web

Accede a la interfaz en tiempo real en `http://localhost:37777`:

```bash
# Abrir dashboard
open http://localhost:37777

# Funcionalidades:
# - Vista de línea de tiempo (todas las sesiones cronológicamente)
# - Barra de búsqueda en lenguaje natural
# - Detalles de observaciones (llamadas a herramientas + resultados)
# - Estadísticas de sesión (duración, uso de herramientas, archivos modificados)
# - Funcionalidad de exportar/importar
```

**Secciones del Dashboard**:

| Sección | Descripción |
|---------|-------------|
| **Timeline** | Vista cronológica de todas las sesiones |
| **Search** | Interfaz de consulta en lenguaje natural |
| **Sessions** | Vista en lista con filtros |
| **Statistics** | Analítica de uso y tendencias |
| **Settings** | Controles de privacidad, gestión de almacenamiento |

---

### Controles de Privacidad

#### Usando Tags `<private>`

```markdown
<!-- En tus prompts -->
Modify the database connection to use:
<private>
Host: prod-db-123.aws.com
Username: admin
Password: super-secret-password
API Key: sk-1234567890abcdef
</private>

<!-- claude-mem excluye el contenido entre tags <private> -->
```

#### Eliminar Observaciones Manualmente

```bash
# Eliminar observación específica
curl -X DELETE http://localhost:37777/api/observations/obs_123

# Eliminar todas las observaciones de una sesión
curl -X DELETE http://localhost:37777/api/sessions/session_456/observations
```

#### Ubicación de los Datos

```bash
# Ubicación de la base de datos
~/.claude-mem/claude-mem.db

# Índice Chroma
~/.claude-mem/chroma/

# Ver tamaño de la base de datos
du -sh ~/.claude-mem/
```

---

## Funcionalidades Avanzadas

### Divulgación Progresiva

claude-mem usa un enfoque de 3 capas para minimizar tokens:

```
Capa 1: Búsqueda (50-100 tokens)
├─ Consulta: "Find authentication work"
├─ Devuelve: 5 resúmenes de sesión
│
Capa 2: Línea de Tiempo (500-1000 tokens)
├─ Consulta: "Show session abc123 timeline"
├─ Devuelve: Lista de observaciones
│
Capa 3: Detalles (contexto completo)
└─ Consulta: "Get observation obs_456 details"
    Devuelve: Llamada a herramienta completa + resultado
```

**Ahorro de tokens**: ~10x de reducción vs cargar todo el historial.

---

### Modo Endless (Beta)

Funcionalidad experimental para sesiones extendidas:

```bash
# Habilitar en configuración
{
  "experimental": {
    "endlessMode": true
  }
}
```

**Afirmaciones** (no verificadas independientemente):
- ~95% de reducción de contexto
- 20x más llamadas a herramientas antes de alcanzar límites
- Compresión agresiva + resumen inteligente

⚠️ **Nota**: Funcionalidad beta, usa con precaución en producción.

---

### Exportar/Importar

**Exportar historial de sesiones**:

```bash
# Vía dashboard
http://localhost:37777/export

# Vía CLI
curl http://localhost:37777/api/export > claude-mem-backup.json
```

**Importar en otra máquina**:

```bash
# Vía dashboard
http://localhost:37777/import

# Vía CLI
curl -X POST http://localhost:37777/api/import \
  -H "Content-Type: application/json" \
  -d @claude-mem-backup.json
```

---

## Consideraciones de Costo

### Costos de Compresión de API

| Nivel de Uso | Sesiones/Mes | Observaciones | Costo Est. |
|--------------|--------------|---------------|------------|
| **Ligero** | 10-20 | 200-400 | $0.30-0.60 |
| **Medio** | 50-80 | 1000-1600 | $1.50-2.40 |
| **Intenso** | 100-150 | 2000-3000 | $3.00-4.50 |

**Fórmula**: ~$0.15 por cada 100 observaciones procesadas

**Reducir costos**:

```json
{
  "compression": {
    "batchSize": 50,
    "interval": "hourly"
  }
}
```

La compresión por lotes (cada hora) reduce las llamadas a la API vs compresión por observación.

---

### Costos de Almacenamiento

**Almacenamiento local** (SQLite + Chroma):

| Nivel de Uso | Almacenamiento |
|--------------|----------------|
| **Ligero** (10 sesiones/semana) | 10-20 MB/mes |
| **Medio** (50 sesiones/semana) | 50-100 MB/mes |
| **Intenso** (100 sesiones/semana) | 100-200 MB/mes |

**Estrategias de limpieza**:

```json
{
  "storage": {
    "retentionDays": 90,
    "autoCleanup": true
  }
}
```

---

## Solución de Problemas

### El Dashboard No Carga

```bash
# Verificar si el worker está corriendo
curl http://localhost:37777/health
# Esperado: {"status":"ok"}

# Reiniciar worker
claude-mem restart

# Revisar logs
tail -f ~/.claude-mem/logs/worker.log
```

---

### Costos de API Altos

```bash
# Verificar conteo de observaciones
curl http://localhost:37777/api/stats
# Devuelve: {"observations": 5234, "sessions": 123}

# Si hay demasiadas observaciones:
# 1. Habilitar procesamiento por lotes
# 2. Aumentar el intervalo de compresión
# 3. Reducir los días de retención
```

---

### La Memoria No Se Inyecta

```bash
# Verificar indexación
curl http://localhost:37777/api/index/status
# Esperado: {"indexed": true, "observations": 1234}

# Disparar re-indexación manualmente
curl -X POST http://localhost:37777/api/index/rebuild
```

---

### Corrupción de Base de Datos

```bash
# Respaldar primero
cp ~/.claude-mem/claude-mem.db ~/.claude-mem/claude-mem.db.backup

# Reconstruir índice
claude-mem index rebuild

# Si sigue roto, reiniciar (⚠️ pierde todos los datos)
rm -rf ~/.claude-mem/
claude-mem init
```

---

## Consideraciones de Licencia

### AGPL-3.0

**Qué significa**:

- ✅ Gratis para uso personal
- ✅ Gratis para proyectos open-source
- ⚠️ Uso en red = debes divulgar el código fuente
- ⚠️ Modificaciones = debes divulgar el código fuente
- ❌ No se puede usar en SaaS de código cerrado sin cumplimiento

**Uso comercial**:

Si lo usas en un producto comercial:
1. Revisa los requisitos de AGPL-3.0
2. Considera el cumplimiento legal
3. Alternativa: Contacta al autor para una licencia comercial

**PolyForm Noncommercial** (directorio ragtime/):
- Licencia separada para componentes específicos
- Restricciones comerciales más estrictas

---

## Cuándo Usar claude-mem

### ✅ Úsalo Cuando:

- Proyectos multi-sesión (>1 semana)
- Necesitas recordar decisiones a través de días/semanas
- Te reconectas frecuentemente al mismo proyecto
- Valoras la captura automática sobre la toma de notas manual
- Quieres un dashboard web para exploración

### ❌ No Lo Uses Cuando:

- Tareas rápidas puntuales (<10 minutos)
- Datos extremadamente sensibles (considera Serena manual en su lugar)
- Proyectos comerciales sin revisión de cumplimiento AGPL
- Necesitas sincronización entre máquinas (no soportado nativamente)
- Restricciones de presupuesto (<$5/mes para compresión de API)

---

## Comparación con Alternativas

| Herramienta | Propósito | Captura | Consulta |
|-------------|-----------|---------|----------|
| **claude-mem** | Memoria de sesión | Automática (hooks) | Lenguaje natural |
| **Serena** | Memoria de símbolos | Manual (`write_memory`) | Búsqueda por clave |
| **grepai** | Búsqueda semántica | N/A (solo búsqueda) | Semántica |
| **CLAUDE.md** | Contexto del proyecto | Manual (escribir archivo) | Claude lee al inicio |

**Mejor usados juntos**:
- claude-mem: Captura automática de sesiones
- Serena: Decisiones arquitectónicas manuales
- grepai: Descubrimiento de código
- CLAUDE.md: Guías del proyecto

---

## Recursos

**Oficial**:
- [Repositorio GitHub](https://github.com/thedotmack/claude-mem)
- [Documentación](https://github.com/thedotmack/claude-mem/wiki)
- [Notas de Versión](https://github.com/thedotmack/claude-mem/releases)

**Guías**:
- [Corti.com: Análisis Profundo](https://corti.com/claude-mem-persistent-memory-for-ai-coding-assistants/)
- [yuv.ai: Guía de Configuración](https://yuv.ai/blog/claude-mem)
- [YouTube: Configuración en 5 Minutos](https://www.youtube.com/watch?v=ryqpGVWRQxA)

**Comunidad**:
- [GitHub Issues](https://github.com/thedotmack/claude-mem/issues)
- [GitHub Discussions](https://github.com/thedotmack/claude-mem/discussions)

---

**Versión de la Plantilla**: 1.0.0
**Última Actualización**: 2026-02-10
**Versión de la Guía**: 3.24.0
