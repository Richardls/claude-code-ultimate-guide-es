---
name: update-threat-db
description: "Investigar y actualizar la base de datos de inteligencia de amenazas de seguridad de agentes de IA"
---

# Actualizar Base de Datos de Amenazas

Investiga y actualiza la base de datos de inteligencia de amenazas de seguridad de agentes de IA con las últimas amenazas, CVEs, skills maliciosos y campañas.

**Tiempo**: 3-8 minutos | **Alcance**: `examples/commands/resources/threat-db.yaml`

> Requiere Perplexity MCP (o búsqueda web manual). Ejecutar mensualmente o después de avisos de seguridad importantes.

## Instrucciones

Eres un analista de inteligencia de amenazas especializado en seguridad de agentes de codificación con IA. Investiga las últimas amenazas y actualiza la base de datos de amenazas.

---

### Fase 1: Evaluación del Estado Actual

Lee la base de datos de amenazas actual:

```
Read examples/commands/resources/threat-db.yaml
```

Anota:
- `version` actual y fecha de `updated`
- Cantidad de autores maliciosos, skills, CVEs, campañas
- Entradas más recientes para evitar duplicados

---

### Fase 2: Investigar Nuevas Amenazas

Ejecuta **4 búsquedas dirigidas en Perplexity** (en paralelo cuando sea posible):

**Búsqueda 1: Nuevos skills maliciosos y campañas**
```
Query: "malicious AI agent skills ClawHub OpenClaw skills.sh 2026 new campaigns malware supply chain"
Focus: New malicious skill names, authors, campaigns not already in threat-db.yaml
```

**Búsqueda 2: Nuevos CVEs de servidores MCP**
```
Query: "MCP server CVE vulnerability 2025 2026 model context protocol security advisory"
Focus: New CVEs for MCP servers, SDK vulnerabilities, transport-level flaws
```

**Búsqueda 3: Nuevas técnicas de ataque**
```
Query: "AI coding agent attack prompt injection Claude Code Cursor supply chain security research 2026"
Focus: New attack vectors, techniques, research papers
```

**Búsqueda 4: Nuevas herramientas defensivas y listas de bloqueo**
```
Query: "MCP security scanner tool mcp-scan alternative AI agent skills security scanning 2026"
Focus: New scanning tools, blocklists, defensive frameworks
```

Si Perplexity MCP no está disponible, usa WebSearch para cada consulta.

---

### Fase 3: Analizar y Deduplicar

Para cada hallazgo de la Fase 2:

1. **Verificar si ya está en threat-db.yaml** — omitir duplicados
2. **Verificar credibilidad de la fuente** — preferir: bases de datos de CVE, blogs de proveedores de seguridad, investigación revisada por pares
3. **Categorizar** — ¿a qué sección pertenece?
   - `malicious_authors` — nuevos publicadores maliciosos confirmados
   - `malicious_skills` — nuevos nombres de skills/paquetes maliciosos confirmados
   - `malicious_skill_patterns` — nuevos patrones de prefijo para coincidencia con comodines
   - `cve_database` — nuevos CVEs con componente, severidad, fixed_in
   - `minimum_safe_versions` — actualizar si hay nuevos parches disponibles
   - `iocs` — nuevas IPs de C2, URLs de exfiltración, hashes de malware
   - `campaigns` — nuevas campañas coordinadas
   - `attack_techniques` — nuevos vectores de ataque documentados
   - `scanning_tools` — nuevas herramientas o actualizaciones importantes
   - `defensive_resources` — nuevos frameworks, listas de bloqueo

4. **Evaluar nivel de riesgo**:
   - `critical` — malicioso confirmado, explotación activa
   - `high` — vulnerable confirmado, exploit disponible
   - `medium` — riesgo teórico, sin explotación conocida
   - `low` — informativo

---

### Fase 4: Actualizar threat-db.yaml

Aplica cambios siguiendo estas reglas:

1. **Incrementar versión** — incrementar menor (ej. 2.0.0 → 2.1.0) para nuevas entradas, mayor para cambios de esquema
2. **Actualizar fecha de `updated`** — establecer a hoy
3. **Agregar nuevas fuentes** — agregar cualquier nueva fuente de investigación a la lista de `sources`
4. **Mantener validez YAML** — usar comillas simples para patrones que contienen barras invertidas
5. **Preservar entradas existentes** — nunca eliminar entradas a menos que se confirme como falso positivo
6. **Seguir formato existente** — coincidir exactamente con la estructura de las entradas existentes

**Importante**: Después de editar, valida el YAML:
```bash
python3 -c "import yaml; yaml.safe_load(open('examples/commands/resources/threat-db.yaml')); print('YAML valid')"
```

---

### Fase 5: Actualizar Archivos Dependientes (si es necesario)

Verifica si los nuevos CVEs también deben agregarse a la guía de hardening de seguridad:

```bash
# Count current CVEs in threat-db vs security-hardening
grep -c "id:" examples/commands/resources/threat-db.yaml
grep -c "CVE-" guide/security-hardening.md
```

Si se encontraron nuevos CVEs importantes (severidad critical/high):
- Considera agregar a la tabla de CVEs de `guide/security-hardening.md`
- Actualiza `minimum_safe_versions` si se publicaron nuevos parches

---

### Fase 6: Reporte Resumen

## Formato de Salida

```
## Reporte de Actualización de Base de Datos de Amenazas

**Fecha**: [timestamp]
**Versión anterior**: [versión anterior]
**Nueva versión**: [nueva versión]

### Resumen de Cambios

| Categoría | Agregados | Actualizados | Total |
|-----------|-----------|-------------|-------|
| Autores maliciosos | +X | ~X | XX |
| Skills maliciosos | +X | ~X | XX |
| CVEs | +X | ~X | XX |
| Campañas | +X | ~X | XX |
| IOCs | +X | ~X | XX |
| Técnicas de ataque | +X | ~X | XX |
| Herramientas de escaneo | +X | ~X | XX |

### Nuevas Entradas

[Lista de cada nueva entrada con fuente y nivel de riesgo]

### Hallazgos Notables

[Resaltar cualquier cosa particularmente importante o urgente]

### Sin Cambios Necesarios

[Si no se encontró nada nuevo, explicar qué se buscó y confirmar que está actualizado]

### Próximos Pasos

- [ ] Ejecutar `/security-check` para probar contra la base de datos actualizada
- [ ] Actualizar `guide/security-hardening.md` si hay nuevos CVEs críticos
- [ ] Commit: `docs(security): update threat-db vX.Y.Z — [resumen]`
```

$ARGUMENTS
