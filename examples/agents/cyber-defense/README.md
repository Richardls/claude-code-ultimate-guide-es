# Equipo de Agentes de Ciberdefensa

Un pipeline de 4 agentes que detecta amenazas de seguridad en archivos de log. Construido nativamente con Claude Code Agent Teams.

**Este ejemplo existe para comparar dos enfoques**: LangGraph (el framework de Python) vs Claude Code Agent Teams (nativo). El mismo sistema, dos arquitecturas. La diferencia te indica cuándo usar cada uno.

---

## Arquitectura

```
log-ingestor (haiku)
      ↓
anomaly-detector (sonnet)
      ↓
risk-classifier (sonnet)
      ↓
threat-reporter (sonnet)
      ↓
cyber-defense-report.md
```

Cada agente tiene una responsabilidad única y pasa datos al siguiente a través de archivos JSON compartidos. El skill de orquestación (`/cyber-defense-team`) secuencia las invocaciones y reporta resultados.

**Uso**: `/cyber-defense-team /var/log/nginx/access.log`

---

## LangGraph vs Claude Code Agent Teams

El mismo sistema construido dos veces. Aquí la comparación completa.

### La Versión con LangGraph (~150 líneas de Python)

```python
from typing import TypedDict, List
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage
import json

# ─── State Definition ─────────────────────────────────────────────────────────
class DefenseState(TypedDict):
    raw_logs: str
    parsed_events: List[dict]
    anomalies: List[dict]
    risk_level: str      # LOW | MEDIUM | HIGH | CRITICAL
    report: str

# ─── Tools (Python functions the LLM can call) ────────────────────────────────
@tool
def detect_patterns(logs: str) -> List[dict]:
    """Extract structured events from raw log text."""
    events = []
    for line in logs.split("\n"):
        if any(k in line for k in ["ERROR", "FAILED", "UNAUTHORIZED"]):
            events.append({"type": "security_event", "raw": line})
        elif "WARNING" in line:
            events.append({"type": "warning", "raw": line})
    return events

@tool
def detect_anomalies(events: List[dict]) -> List[dict]:
    """Detect statistical anomalies in event patterns."""
    anomalies = []
    error_count = sum(1 for e in events if e["type"] == "security_event")
    if error_count > 5:
        anomalies.append({"type": "high_error_rate", "count": error_count, "severity": "HIGH"})
    return anomalies

@tool
def lookup_threat(event_type: str) -> dict:
    """Look up known threat signatures."""
    db = {
        "UNAUTHORIZED": {"description": "Auth bypass attempt"},
        "SQL_INJECTION": {"cve": "CVE-2021-1234", "description": "SQLi pattern"}
    }
    return db.get(event_type, {"description": "Unknown threat"})

# ─── LLM Setup ────────────────────────────────────────────────────────────────
llm = ChatOpenAI(model="gpt-4o-mini")
llm_with_tools = llm.bind_tools([detect_patterns, detect_anomalies, lookup_threat])

# ─── Nodes (one function per agent role) ──────────────────────────────────────
def ingest_node(state: DefenseState) -> DefenseState:
    events = detect_patterns.invoke(state["raw_logs"])
    return {**state, "parsed_events": events}

def detect_node(state: DefenseState) -> DefenseState:
    anomalies = detect_anomalies.invoke(state["parsed_events"])
    return {**state, "anomalies": anomalies}

def classify_node(state: DefenseState) -> DefenseState:
    result = llm_with_tools.invoke([
        SystemMessage("Classify risk as LOW/MEDIUM/HIGH/CRITICAL."),
        HumanMessage(f"Anomalies: {json.dumps(state['anomalies'])}")
    ])
    risk = "HIGH" if state["anomalies"] else "LOW"
    return {**state, "risk_level": risk}

def report_node(state: DefenseState) -> DefenseState:
    result = llm_with_tools.invoke([
        SystemMessage("You are a Senior Security Analyst. Write a Markdown incident report."),
        HumanMessage(f"Risk: {state['risk_level']}\nAnomalies: {json.dumps(state['anomalies'])}")
    ])
    return {**state, "report": result.content}

# ─── Conditional Edge ─────────────────────────────────────────────────────────
def should_report(state: DefenseState) -> str:
    return "report" if state["anomalies"] else END

# ─── Graph Assembly ───────────────────────────────────────────────────────────
builder = StateGraph(DefenseState)
builder.add_node("ingest", ingest_node)
builder.add_node("detect", detect_node)
builder.add_node("classify", classify_node)
builder.add_node("report", report_node)

builder.set_entry_point("ingest")
builder.add_edge("ingest", "detect")
builder.add_edge("detect", "classify")
builder.add_conditional_edges("classify", should_report)
builder.add_edge("report", END)

# ─── Memory ───────────────────────────────────────────────────────────────────
checkpointer = MemorySaver()
app = builder.compile(checkpointer=checkpointer)

# ─── Entry Point ──────────────────────────────────────────────────────────────
def analyze_logs(logs: str) -> str:
    config = {"configurable": {"thread_id": "security-session-1"}}
    result = app.invoke(
        {"raw_logs": logs, "parsed_events": [], "anomalies": [], "risk_level": "", "report": ""},
        config
    )
    return result.get("report", "No threats detected.")
```

### La Versión con Claude Code (~60 líneas de YAML/Markdown)

Cuatro archivos de agente, un archivo de skill. Sin ensamblaje de grafos, sin TypedDict, sin boilerplate.

```
examples/agents/cyber-defense/
├── log-ingestor.md       (~40 lines)
├── anomaly-detector.md   (~50 lines)
├── risk-classifier.md    (~55 lines)
└── threat-reporter.md    (~45 lines)

examples/skills/cyber-defense-team/
└── SKILL.md              (~70 lines)
```

Cada archivo de agente tiene un frontmatter YAML (nombre, modelo, herramientas) + un prompt de sistema en lenguaje natural que describe el rol, entradas, salidas y restricciones. El archivo de skill secuencia los agentes con llamadas a `Agent tool`.

---

## Comparación Lado a Lado

| Dimensión | LangGraph | Claude Code Agent Teams |
|-----------|-----------|------------------------|
| **Código total** | ~150 líneas de Python | ~60 líneas de YAML/Markdown |
| **Gestión de estado** | Definición explícita con `TypedDict` | Implícita — archivos JSON entre agentes |
| **Memoria** | Configuración manual de `MemorySaver` | Nativa (los archivos persisten por defecto) |
| **Definición de herramientas** | Funciones Python decoradas con `@tool` | Servidores MCP o herramientas integradas |
| **Lógica condicional** | `add_conditional_edges()` | Lenguaje natural en el skill ("si no hay anomalías, saltar al Paso 5") |
| **Selección de modelo** | Un modelo para todos los nodos | Por agente (haiku para parsing, sonnet para razonamiento) |
| **Depuración** | `print()` + LangSmith (de pago) | UI nativa de Claude Code |
| **Nuevo rol de agente** | Nueva función + `add_node()` + `add_edge()` | Nuevo archivo `.md` |
| **Onboarding** | Aprender la API de LangGraph | Leer un archivo Markdown |
| **Despliegue** | FastAPI o Gradio (~50 líneas más) | CLI `claude`, listo |
| **Dependencias** | `langgraph`, `langchain`, `langchain-openai` | Ninguna (integrado en Claude Code) |

---

## Cuándo Usar Cada Uno

**Usa Claude Code Agent Teams cuando:**
- Quieras avanzar rápido — de prototipo a sistema funcional en 30 minutos
- Tu equipo incluya personas no técnicas que puedan leer o editar prompts de agentes
- El pipeline sea herramientas internas (no un endpoint de API público)
- Necesites iterar frecuentemente en el comportamiento del agente (editar un archivo `.md`, listo)

**Usa LangGraph cuando:**
- Necesites integrar el sistema dentro de una aplicación Python más grande
- Quieras exponer el pipeline como una API REST para consumidores externos
- Necesites transiciones de estado determinísticas que deban ser testeadas con pruebas unitarias
- Tu equipo ya trabaje nativamente con Python y tenga experiencia con LangGraph

**La compensación honesta**: LangGraph te da más control programático y acceso al ecosistema Python. Claude Code Agent Teams te dan menos boilerplate, iteración más rápida y cero infraestructura que mantener. Para herramientas internas y pipelines de trabajo con conocimiento, el enfoque de Claude Code típicamente gana en costo total de propiedad.

---

## Archivos en Este Ejemplo

| Archivo | Rol del Agente | Modelo | Responsabilidad |
|------|-----------|-------|----------------|
| `log-ingestor.md` | Etapa 1 | haiku | Parsear logs crudos -> `cyber-defense-events.json` |
| `anomaly-detector.md` | Etapa 2 | sonnet | Detectar patrones -> `cyber-defense-anomalies.json` |
| `risk-classifier.md` | Etapa 3 | sonnet | Evaluar riesgo -> `cyber-defense-risk.json` |
| `threat-reporter.md` | Etapa 4 | sonnet | Generar -> `cyber-defense-report.md` |
| `../skills/cyber-defense-team/SKILL.md` | Orquestador | — | Secuenciar agentes, manejar errores, resumir |

---

**Inspirado en**: El framework SMART COMPASS de Maryam Miradi — mismo sistema, diferente stack.
