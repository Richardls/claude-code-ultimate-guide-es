---
title: "DevOps & SRE con Claude Code"
description: "Framework FIRE para diagnóstico de infraestructura y flujos de trabajo DevOps con Claude Code"
tags: [devops, guide, ci-cd, workflows]
---

# DevOps & SRE con Claude Code

**Tiempo de lectura**: 30 minutos
**Nivel de habilidad**: Intermedio (asume conocimientos básicos de DevOps)
**Prerrequisitos**: Conceptos básicos de Claude Code ([Secciones 1-2](./ultimate-guide.md#1-getting-started) de la guía principal)

---

> **El Framework FIRE**: Un enfoque sistemático para el diagnóstico de infraestructura con Claude Code.
>
> **F**irst Response → **I**nvestigate → **R**emediate → **E**valuate

---

## Tabla de Contenidos

1. [Inicio Rápido](#quick-start)
2. [Patrón: Diagnóstico de Infraestructura](#pattern-infrastructure-diagnosis)
3. [Patrón: Respuesta a Incidentes](#pattern-incident-response)
4. [Patrón: Infraestructura como Código](#pattern-infrastructure-as-code)
5. [Controles y Adopción](#guardrails--adoption)
6. [Referencia Rápida](#quick-reference)

---

# Inicio Rápido

**Objetivo**: Ser productivo con Claude Code para DevOps en 5 minutos.

## Autoevaluación Rápida

| Situación | Ir A |
|-----------|---------|
| Estoy en un incidente activo AHORA | [Emergencia: Troubleshooting K8s](#kubernetes-troubleshooting) |
| Primera vez usando Claude para DevOps | [Tutorial: Primer Diagnóstico](#your-first-infrastructure-diagnosis) |
| Quiero automatizar mis runbooks | [Patrón: Respuesta a Incidentes](#pattern-incident-response) |
| Evaluando para mi equipo | [Controles y Adopción](#guardrails--adoption) |
| Necesito prompts listos para usar | [Referencia Rápida](#quick-reference) |

## El Framework FIRE

Cada diagnóstico de infraestructura con Claude sigue este patrón:

```
F - First Response   → Dale a Claude el síntoma + contexto
I - Investigate      → Claude analiza logs, métricas, configuración
R - Remediate        → Claude propone la solución (con aprobación humana)
E - Evaluate         → Postmortem, documentación, prevención
```

### ¿Por Qué FIRE?

| Fase | Rol Humano | Rol de Claude |
|-------|------------|-------------|
| **F**irst Response | Describir síntoma, proporcionar contexto | Triaje, priorizar verificaciones |
| **I**nvestigate | Ejecutar comandos, pegar output | Analizar, correlacionar, formular hipótesis |
| **R**emediate | **Aprobar o rechazar** | Proponer solución, explicar impacto |
| **E**valuate | Revisar, compartir conocimiento | Generar postmortem, documentación |

**Crítico**: Claude propone, tú apruebas. Esto es especialmente importante para:
- Operaciones destructivas (eliminar, reducir escala, reiniciar)
- Entornos de producción
- Cambios sensibles en seguridad

## Tu Primer Diagnóstico de Infraestructura

### Ejemplo: Pod CrashLoopBackOff

```bash
# Paso 1: FIRST RESPONSE - Da contexto
claude "I have a pod in CrashLoopBackOff in the payment-service namespace.
Environment: production
Cluster: gke-prod-us-east1
Started: 10 minutes ago
What are the first 3 things I should check?"

# Paso 2: INVESTIGATE - Ejecuta los comandos sugeridos y comparte el output
kubectl describe pod payment-api-7d4b8c6f5-x2j9k -n payment-service
# Copia el output y pégalo en Claude

# Paso 3: REMEDIATE - Claude propone, tú apruebas
claude "Based on this describe output, what's the fix?
CONSTRAINT: Show me the exact command but don't execute anything."

# Paso 4: EVALUATE - Documenta el incidente
claude "Create a brief incident note for our wiki:
- What happened
- Root cause
- Fix applied
- Prevention recommendation"
```

### Lo Que Claude Devuelve (Ejemplo de First Response)

```markdown
## CrashLoopBackOff Triage (Priority Order)

1. **Check exit code and last logs**
   ```bash
   kubectl logs payment-api-7d4b8c6f5-x2j9k -n payment-service --previous
   ```
   Most common: OOM (exit 137), config errors (exit 1), dependency failures

2. **Check pod events and resource limits**
   ```bash
   kubectl describe pod payment-api-7d4b8c6f5-x2j9k -n payment-service
   ```
   Look for: OOMKilled, ImagePullBackOff, liveness probe failures

3. **Check recent deployment changes**
   ```bash
   kubectl rollout history deployment/payment-api -n payment-service
   ```
   If recent: consider rollback while investigating
```

---

# Patrón: Diagnóstico de Infraestructura

**Objetivo**: Troubleshooting sistemático para problemas comunes de infraestructura.

## Troubleshooting de Kubernetes

### Configuración del MCP Server de K8s

Para contexto persistente de K8s, instala el MCP server de K8s:

```json
// ~/.claude.json (or .mcp.json)
{
  "mcpServers": {
    "kubernetes": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-kubernetes"]
    }
  }
}
```

**Beneficios**: Claude puede consultar el estado del cluster directamente, reduciendo los ciclos de copiar y pegar.

**Sin MCP**: Vas a canalizar el output de kubectl a Claude manualmente (sigue siendo efectivo).

### Prompts por Síntoma

Copia y pega estos prompts, reemplazando los valores entre `<corchetes>`.

#### CrashLoopBackOff

```bash
kubectl describe pod <pod> -n <ns> | claude "Analyze this CrashLoopBackOff:
1. What's the exit code and what does it mean?
2. Check the last 5 restarts pattern (timing, consistent or escalating?)
3. Suggest 3 most likely root causes based on the events
4. Give me the exact commands to investigate each hypothesis"
```

**Causas Comunes que Claude Identificará**:
- Exit 137: OOMKilled (límite de memoria alcanzado)
- Exit 1: Error de aplicación (mala configuración, dependencia faltante)
- Exit 143: SIGTERM (timeout de apagado graceful)

#### OOMKilled

```bash
kubectl top pods -n <ns> && kubectl describe pod <pod> -n <ns> | claude "This pod was OOMKilled:
1. Compare requests vs limits vs actual usage
2. Is this a memory leak or under-provisioning?
3. If leak: what patterns in the container suggest investigation paths?
4. If under-provisioned: suggest optimal resource settings based on this data"
```

**Seguimiento para Memory Leaks**:
```bash
claude "The pod has been restarting every 2 hours with OOMKilled.
Memory grows linearly from 200Mi to 512Mi limit before crash.
Language: Node.js 18
What are the top 3 things to check for memory leaks in this stack?"
```

#### ImagePullBackOff

```bash
kubectl describe pod <pod> -n <ns> | claude "ImagePullBackOff diagnosis:
1. Is this an auth issue, network issue, or wrong image name?
2. What's the exact error message telling us?
3. Give me commands to verify the image exists and credentials work"
```

#### Pod Pendiente (No Programado)

```bash
kubectl describe pod <pod> -n <ns> && kubectl describe nodes | claude "Pod stuck in Pending:
1. Is this resource constraints, node selectors, or affinity rules?
2. Which nodes were considered and why rejected?
3. What's the quickest fix vs proper solution?"
```

#### Servicio No Alcanzable

```bash
kubectl get svc,endpoints -n <ns> && kubectl describe svc <svc> -n <ns> | claude "Service not reachable:
1. Are there healthy endpoints?
2. Is the selector matching pods correctly?
3. Is it a network policy blocking traffic?
Give me diagnostic commands for each possibility"
```

### Caso de Estudio: Root Cause de Caída en Producción

**Situación**: Plataforma de e-commerce, alerta a las 3 AM, servicio de checkout devolviendo 503s.

**FIRE en Acción**:

```bash
# F - First Response
claude "INCIDENT: checkout-service returning 503s, started 10 min ago.
Impact: 100% of checkout attempts failing.
Environment: AWS EKS production, us-east-1.
Recent changes: deployment 2 hours ago (new feature flag logic).
What's the fastest diagnostic path?"

# I - Investigate (Claude sugirió verificar los pods primero)
kubectl get pods -n checkout -l app=checkout-service
# Output: 3/5 pods in CrashLoopBackOff

kubectl logs checkout-service-xxx --previous | tail -50 | claude "Analyze crash logs"
# Claude identifica: panic: nil pointer dereference en código de feature flag

# R - Remediate
claude "Root cause identified: nil pointer in feature flag logic from recent deploy.
Options:
A) Rollback to previous version
B) Hotfix the nil check
Which is faster and safer at 3 AM?"
# Claude recomienda: Rollback (más rápido, estado probado, arreglar correctamente mañana)

kubectl rollout undo deployment/checkout-service -n checkout
# Servicio restaurado en 2 minutos

# E - Evaluate (al día siguiente)
claude "Create postmortem from this incident:
Timeline: 3:02 AM alert, 3:15 AM root cause found, 3:17 AM rollback, 3:19 AM resolved
Root cause: Feature flag nil pointer from commit abc123
Impact: 15 minutes checkout downtime
Format: Blameless, focused on prevention"
```

**Resultado**: 15 minutos de MTTR, postmortem claro, acciones de prevención identificadas.

## Análisis y Correlación de Logs

### Correlación de Logs Multi-Servicio

```bash
# Recolectar logs de servicios relacionados
kubectl logs -l app=api-gateway -n ingress --since=10m > gateway.log
kubectl logs -l app=auth-service -n auth --since=10m > auth.log
kubectl logs -l app=payment-service -n payment --since=10m > payment.log

# Analizar correlación
cat gateway.log auth.log payment.log | claude "Correlate these logs:
1. Find the request flow for failed transactions
2. Identify where the failure originates
3. Are there patterns in timing or specific endpoints?
4. Create a timeline of events"
```

### Detección de Patrones en Logs

```bash
# Encontrar anomalías en patrones de error
grep -E "ERROR|WARN|Exception" app.log | claude "Analyze error patterns:
1. Cluster similar errors (group by type, not timestamp)
2. What's the most frequent vs most severe?
3. Which errors are correlated (same root cause)?
4. Prioritize investigation order"
```

### Ayuda con Consultas Prometheus/Grafana

```bash
claude "I need a PromQL query to:
- Show p99 latency for the payment-service
- Group by endpoint
- Alert if > 500ms for 5 minutes
Include the alert rule YAML too"
```

## Lo que Claude NO PUEDE Hacer (Limitaciones)

Entender las limitaciones previene frustración y dependencia insegura.

| Limitación | Impacto | Alternativa |
|------------|--------|------------|
| **Sin estado del cluster en tiempo real** | No puede ver el estado actual de los pods | Usa MCP de K8s o pega output de kubectl |
| **Sin acceso directo a APIs** | No puede llamar APIs de AWS/GCP | Usa MCP servers o comparte output del CLI |
| **Límites de ventana de contexto** | ~100K tokens máximo | Enfócate en logs relevantes, no volcados completos |
| **Sin memoria persistente** | Olvida entre sesiones | Usa CLAUDE.md para contexto del proyecto |
| **Riesgo de alucinación** | Puede sugerir flags inválidos | Siempre verifica los comandos antes de ejecutarlos |
| **Sin métricas en tiempo real** | No puede ver gráficos actuales | Captura de pantalla de Grafana o pega valores de métricas |
| **Sin acceso a secrets** | No puede leer vault/secrets | ¡Bien! Nunca compartas secrets con ningún LLM |

### Cuándo NO Usar Claude

- **Decisiones críticas en menos de 30 segundos**: Tu memoria muscular es más rápida
- **Incidentes altamente confidenciales**: Investigación de brechas de datos (implicaciones legales)
- **Soluciones simples y obvias**: Si sabes la respuesta, simplemente hazlo
- **Entornos con restricciones de cumplimiento**: Verifica si las herramientas de IA están permitidas
- **Incidentes de seguridad específicos de IA**: Prompt injection detectado, MCP comprometido, agente exfiltrando datos → Ver [Security Hardening — Response](./security-hardening.md#part-3-response-when-things-go-wrong) para procedimientos dedicados (arquitectura de kill switch, niveles de contención, líneas de tiempo de incidentes)

### Cuándo Claude Destaca

- **Análisis complejo de causa raíz**: Múltiples sistemas interactuando
- **Generación de documentación**: Postmortems, runbooks, procedimientos
- **Aprendiendo nuevas herramientas**: Servicios cloud desconocidos, nuevas features de K8s
- **Segunda opinión**: Validar tu hipótesis
- **Operaciones masivas**: Generar configuraciones para múltiples entornos

---

# Patrón: Respuesta a Incidentes

**Objetivo**: Flujos de trabajo estructurados para la gestión de incidentes.

## Flujo de Trabajo de Incidentes en Solitario

**Realidad**: A las 3 AM, estás solo. Este flujo de trabajo está diseñado para una persona.

### FIRE en Acción: Incidente en Solitario

#### F - First Response (30 segundos)

```bash
claude "INCIDENT: [symptom - be specific]
Context: [service], [environment], [time started]
Recent changes: [deploys, infra changes, traffic spikes]
Current impact: [% users affected, revenue impact if known]
What are the 3 most critical things to check first?"
```

**Ejemplo**:
```bash
claude "INCIDENT: API returning 500 errors on /checkout endpoint
Context: checkout-service, production-us-east-1, started 5 min ago
Recent changes: deployed v2.3.4 at 2:45 AM, added new payment provider
Current impact: ~30% of checkout requests failing
What are the 3 most critical things to check first?"
```

#### I - Investigate (2-5 minutos)

Ejecuta los comandos sugeridos por Claude, comparte el output:

```bash
# Claude sugirió verificar la salud de los pods primero
kubectl get pods -n checkout | claude "Quick assessment of this pod list"

# Luego verificar los logs recientes
kubectl logs -l app=checkout --since=5m | head -100 | claude "Analyze for error patterns"

# Luego verificar el diff del deployment
kubectl rollout history deployment/checkout-service -n checkout | claude "What changed in the last deployment?"
```

**Tip profesional**: Mantén una terminal para ejecutar comandos, otra para la conversación con Claude.

#### R - Remediate (con aprobación)

```bash
claude "Based on investigation:
- Root cause: [your understanding]
- Evidence: [key findings]

Propose remediation options:
1. Quick mitigation (restore service)
2. Proper fix (address root cause)

CONSTRAINT: I need to approve before any action. Show exact commands."
```

**Ejemplo de Puerta de Aprobación**:
```
Claude: "Recommended: Rollback to v2.3.3
Command: kubectl rollout undo deployment/checkout-service -n checkout
Risk: Low - previous version was stable for 2 weeks
Alternative: Scale down the new payment provider feature flag

Which approach do you want to take?"

Tú: "Proceed with rollback"
```

#### E - Evaluate (post-incidente, no durante)

```bash
claude "Create incident postmortem:

Timeline:
- 2:45 AM: Deployed v2.3.4
- 3:00 AM: First alerts fired
- 3:05 AM: Incident declared
- 3:12 AM: Root cause identified (nil pointer in new payment provider code)
- 3:15 AM: Rollback initiated
- 3:17 AM: Service restored

Format: Blameless, focus on systems not people
Include: Action items with owners"
```

## Comunicación Durante Incidentes

### Generador de Actualizaciones para Stakeholders

```bash
claude "Generate incident update for stakeholders:

Incident: Checkout service degradation
Current status: Mitigated, monitoring
Impact: 15 minutes of 30% checkout failures
ETA to full resolution: 2 hours (proper fix in next deploy)

Audience: Non-technical executives
Tone: Professional, reassuring, factual
Length: 3 sentences max"
```

**Ejemplo de Output**:
> We experienced a 15-minute disruption to our checkout service affecting approximately 30% of transactions, which has now been resolved. The issue was caused by a software bug in a recent update and was quickly rolled back. We'll deploy a permanent fix during our next scheduled maintenance window with no expected customer impact.

### Prompt de Puente de Incidentes

Para canales de incidentes en tiempo real:

```bash
claude "I'm managing an incident bridge. Help me:
1. Maintain a running timeline of events
2. Suggest next investigation steps when we hit dead ends
3. Draft comms updates every 15 minutes
4. Flag when I should escalate

Current status: [paste latest update]
What should I communicate to the bridge now?"
```

## Patrón Multi-Agente: Análisis Post-Incidente

**Cuándo usar multi-agente**: No durante incidentes activos. Úsalo para análisis exhaustivo después.

```bash
# Agente 1: Reconstrucción de Línea de Tiempo
claude "You are an incident timeline analyst.
From these logs and Slack messages, reconstruct a precise timeline:
[paste logs and comms]
Output: Timestamped events, who did what when"

# Agente 2: Análisis de Causa Raíz
claude "You are a root cause analyst.
Given this timeline and system architecture, perform 5-whys analysis:
[paste timeline from Agent 1]
Output: Root cause chain, contributing factors"

# Agente 3: Recomendaciones de Prevención
claude "You are an SRE process improvement specialist.
Given this root cause analysis:
[paste RCA from Agent 2]
Output: Prioritized prevention measures, effort estimates, ownership suggestions"
```

### Caso de Estudio: Reducción de MTTR en OpsWorker.ai

**Contexto**: Equipo SRE gestionando 200+ microservicios, 5 ingenieros de guardia.

**Antes de Claude**:
- MTTR promedio: 45 minutos
- Postmortems: Frecuentemente retrasados o omitidos
- Silos de conocimiento: Cada ingeniero conocía diferentes servicios

**Integración de Claude**:
1. Framework FIRE adoptado para todos los incidentes
2. Claude genera borrador inicial de postmortem en 1 hora
3. Runbooks mejorados con troubleshooting asistido por Claude

**Después de 3 Meses**:
- MTTR promedio: 18 minutos (reducción del 60%)
- Finalización de postmortems: 95% dentro de 24 horas
- Compartición de conocimiento: Runbooks generados por Claude accesibles para todos

**Hallazgo Clave**: Las mayores ganancias no fueron la velocidad, sino la consistencia y la documentación.

---

# Patrón: Infraestructura como Código

**Objetivo**: Aprovechar Claude para flujos de trabajo con Terraform, Ansible y GitOps.

## Terraform con Claude

### Referencia: Terraform Skill de Anton Babenko

El skill de Terraform más completo para Claude Code:

**Repositorio**: [antonbabenko/terraform-skill](https://github.com/antonbabenko/terraform-skill)
**Autor**: Anton Babenko (creador de terraform-aws-modules, 1B+ descargas)

```bash
# Instalar
cd ~/.claude/skills/
git clone https://github.com/antonbabenko/terraform-skill.git terraform
```

**Lo que proporciona**:
- Mejores prácticas para estructura de módulos
- Patrones para AWS, GCP, Azure
- Guía de gestión de estado
- Patrones de integración CI/CD

### Prompts Comunes de Terraform

#### Revisión de Plan

```bash
terraform plan -out=plan.txt && cat plan.txt | claude "Review this Terraform plan:
1. Any dangerous changes? (data loss, downtime)
2. Are the changes what we expect?
3. Any missing changes we should add?
4. Cost implications if visible"
```

#### Generación de Módulos

```bash
claude "Generate a Terraform module for:
- AWS ECS Fargate service
- With ALB and target group
- Auto-scaling based on CPU
- Secrets from SSM Parameter Store

Follow these conventions:
- Use for_each over count
- All resources tagged with var.tags
- Output the service URL and ARN"
```

#### Asistente de Cirugía de Estado

```bash
claude "I need to move a resource to a different state file:
Current state: terraform-prod/terraform.tfstate
Resource: aws_s3_bucket.logs
Target state: terraform-shared/terraform.tfstate

What's the safest procedure? Include rollback steps."
```

### Flujo de Trabajo de Detección de Drift

```bash
# Detectar drift
terraform plan -detailed-exitcode 2>&1 | tee drift.txt

# Analizar con Claude
cat drift.txt | claude "Analyze this Terraform drift:
1. What changed outside of Terraform?
2. Is this drift expected (manual change) or concerning?
3. Should we import the changes or revert to Terraform state?
4. What's the safest remediation path?"
```

## Ansible con Claude

### Revisión de Playbook

```bash
cat playbook.yml | claude "Review this Ansible playbook:
1. Idempotency issues?
2. Security concerns?
3. Error handling gaps?
4. Performance optimizations?"
```

### Generación de Roles

```bash
claude "Generate an Ansible role for:
- Installing and configuring Nginx
- SSL certificates via Let's Encrypt (certbot)
- Hardened configuration (disable server tokens, etc.)
- Log rotation

Follow best practices:
- Use handlers for service restarts
- Variables in defaults/main.yml
- Include molecule tests structure"
```

## GitOps con Claude

### Revisión de Aplicación ArgoCD

```bash
cat application.yaml | claude "Review this ArgoCD Application:
1. Sync policy appropriate for the environment?
2. Resource health checks defined?
3. Any sync wave ordering issues?
4. Namespace and project permissions correct?"
```

### Generación de Helm Values

```bash
claude "Generate Helm values for deploying [application] to:
- Environment: staging
- Resources: Limited (cost-conscious)
- Replicas: 2
- Ingress: Internal only
- Secrets: From external-secrets operator

Base chart: [chart name]
Include comments explaining each value"
```

## Automatización de Revisión de Seguridad

### Escaneo de Seguridad de Infraestructura

```bash
# Ejecutar tfsec o checkov, analizar resultados
tfsec . --format=json | claude "Analyze these security findings:
1. Prioritize by severity and exploitability
2. Which are false positives in our context?
3. For real issues: what's the fix?
4. Which can we ignore with a documented reason?"
```

### Revisión de Políticas IAM

```bash
cat iam-policy.json | claude "Review this IAM policy:
1. Does it follow least privilege?
2. Any overly permissive actions? (*, admin, etc.)
3. Resource constraints appropriate?
4. Suggest a more restrictive version that still works"
```

---

# Controles y Adopción

**Objetivo**: Implementar Claude Code de forma segura y obtener aceptación del equipo.

## Conciencia de Costos

### Costos de Claude Code

| Modelo | Input (1M tokens) | Output (1M tokens) |
|-------|-------------------|-------------------|
| Sonnet 4 | $3 | $15 |
| Opus 4 | $15 | $75 |

**Sesión típica de DevOps**: 20K-50K tokens = $0.10-$0.50

**Estrategias de control de costos**:
1. Usa Sonnet para tareas rutinarias (predeterminado)
2. Reserva Opus para análisis complejos multi-sistema
3. Usa `/compact` para reducir contexto cuando la conversación se alarga
4. Evita pegar archivos de log completos; filtra las secciones relevantes primero con grep

### Costos de Infraestructura por Sugerencias de Claude

**Cuidado**: Claude no ve tu factura de la nube. Siempre pregunta:

```bash
claude "Before I apply these changes, estimate:
1. Monthly cost impact (compute, storage, network)
2. Any resources that could scale unbounded?
3. Cost optimization alternatives?"
```

## Límites de Seguridad

### Nunca Compartas con Claude

| Tipo de Dato | Por Qué No | Alternativa |
|-----------|---------|-------------|
| API keys, tokens | Podría ser cacheado/registrado | Usa placeholders: `<API_KEY>` |
| Secrets de producción | Riesgo de seguridad | Describe el tipo de secret, no el valor |
| PII de clientes | Privacidad/cumplimiento | Usa ejemplos anonimizados |
| Algoritmos propietarios | Protección de IP | Describe el comportamiento, no el código |
| Detalles de incidentes con PII | Responsabilidad legal | Sanitiza antes de compartir |

### Template de Prompts Seguros

```bash
claude "Debug this authentication issue:
- Service: auth-service
- Error: 401 Unauthorized for valid tokens
- Environment: staging (not production)
- Token format: JWT with claims [user_id, org_id, exp]
- NOTE: I've redacted all actual token values

Here's the sanitized log:
[paste log with secrets replaced]"
```

### Puertas de Aprobación para Producción

Siempre requiere aprobación humana para:

```yaml
# Ejemplo: Checklist de cambios en producción
approval_required:
  - kubectl delete
  - kubectl scale (down)
  - terraform destroy
  - DROP TABLE / DELETE FROM
  - rm -rf (outside tmp directories)
  - Any production database write
  - Any IAM policy change
  - Any security group modification
```

## Checklist de Despliegue en el Equipo

### Fase 1: Piloto (1-2 ingenieros, 2 semanas)

- [ ] Instalar Claude Code para usuarios piloto
- [ ] Crear CLAUDE.md del equipo con contexto común
- [ ] Documentar los primeros 5 casos de uso exitosos
- [ ] Identificar un flujo de trabajo para estandarizar
- [ ] Rastrear tiempo ahorrado (antes/después)

### Fase 2: Expandir (Equipo, 4 semanas)

- [ ] Compartir aprendizajes del piloto en reunión de equipo
- [ ] Crear biblioteca de prompts específicos del equipo
- [ ] Establecer lineamientos de seguridad (qué compartir/no compartir)
- [ ] Configurar repositorio compartido de skills/commands
- [ ] Definir cuándo usar Claude vs cuándo no

### Fase 3: Optimizar (Continuo)

- [ ] Revisión mensual de la biblioteca de prompts
- [ ] A/B test: asistido por Claude vs tradicional para incidentes similares
- [ ] Contribuir de vuelta a la comunidad (awesome-lists, esta guía)
- [ ] Rastrear MTTR, finalización de postmortems, calidad de documentación

### Errores de Adopción a Evitar

| Error | Por Qué Ocurre | Prevención |
|---------|---------------|------------|
| **Sobre-dependencia** | Claude es muy útil | Exige tiempo de aprendizaje, no solo resultados |
| **Confianza ciega** | Los comandos generalmente funcionan | Siempre revisa antes de ejecutar |
| **Volcado de contexto** | Esperar que Claude lo resuelva | Proporciona contexto enfocado, no todo |
| **Omitir verificación** | Presión de tiempo | Incluye la verificación en el flujo de trabajo |
| **Uso en las sombras** | Sin visibilidad del equipo | Comparte logros, normaliza el uso |

---

# Referencia Rápida

## Resumen del Framework FIRE

```
┌─────────────────────────────────────────────────────────────┐
│ F - FIRST RESPONSE                                          │
│   "INCIDENT: [symptom]. Context: [service, env, time].      │
│    Recent changes: [what]. Impact: [who affected].          │
│    What are the 3 most critical things to check?"           │
├─────────────────────────────────────────────────────────────┤
│ I - INVESTIGATE                                             │
│   Run Claude's suggested commands                           │
│   Share output: "[output] | claude 'Analyze this'"          │
│   Iterate until root cause identified                       │
├─────────────────────────────────────────────────────────────┤
│ R - REMEDIATE                                               │
│   "Based on [findings], propose remediation.                │
│    CONSTRAINT: I need to approve before any action."        │
│   APPROVE → Execute │ REJECT → More investigation           │
├─────────────────────────────────────────────────────────────┤
│ E - EVALUATE                                                │
│   "Create postmortem: Timeline, root cause, prevention.     │
│    Format: Blameless, action items with owners."            │
└─────────────────────────────────────────────────────────────┘
```

## Prompts por Síntoma

### Kubernetes

| Síntoma | Prompt |
|---------|--------|
| CrashLoopBackOff | `kubectl describe pod <pod> -n <ns> \| claude "Exit code meaning? 3 likely causes? Commands to investigate?"` |
| OOMKilled | `kubectl top pods && describe pod \| claude "Leak or under-provisioned? Optimal resources?"` |
| ImagePullBackOff | `kubectl describe pod \| claude "Auth, network, or wrong image? Verification commands?"` |
| Pending | `kubectl describe pod && describe nodes \| claude "Resource, selector, or affinity issue?"` |
| Servicio inalcanzable | `kubectl get svc,endpoints \| claude "Healthy endpoints? Selector matching? Network policy?"` |

### Cloud/Infraestructura

| Síntoma | Prompt |
|---------|--------|
| Alta latencia | `[metrics] \| claude "Bottleneck location? Is it compute, network, or dependency?"` |
| Disco lleno | `df -h && du -sh /* \| claude "What's consuming space? Safe to delete?"` |
| Conexión rechazada | `netstat -tlnp \| claude "Service listening? Port correct? Firewall rules?"` |
| Expiración de certificado SSL | `openssl s_client -connect host:443 \| claude "Days until expiry? Renewal steps?"` |
| Problemas de DNS | `dig +trace domain \| claude "Where does resolution fail?"` |

### Terraform

| Tarea | Prompt |
|------|--------|
| Revisión de plan | `terraform plan \| claude "Dangerous changes? Missing changes? Cost impact?"` |
| Análisis de drift | `terraform plan -detailed-exitcode \| claude "What drifted? Expected? Remediation?"` |
| Solicitud de módulo | `claude "Generate Terraform module for [resource] with [requirements]"` |

## MCP Servers para DevOps

| Server | Propósito | Instalación |
|--------|---------|---------|
| Kubernetes | Acceso directo al cluster | `npx -y @anthropic/mcp-kubernetes` |
| AWS | Acceso a API de AWS | `npx -y @anthropic/mcp-aws` |
| GCP | Acceso a API de GCP | `npx -y @anthropic/mcp-gcp` |
| Prometheus | Consultas directas de métricas | Comunidad: buscar awesome-mcp-servers |
| Terraform | Análisis de estado/plan | Comunidad: buscar awesome-mcp-servers |

**Ubicación de configuración**: `~/.claude.json` (campo `"mcpServers"`)

```json
{
  "mcpServers": {
    "kubernetes": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-kubernetes"]
    }
  }
}
```

## Recursos Externos

### Awesome Lists

- **[awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)** (8.1k estrellas): Personas de agentes incluyendo SRE
- **[awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills)** (4.6k estrellas): Skills incluyendo relacionados con infraestructura

### Recursos Oficiales

- **[terraform-skill](https://github.com/antonbabenko/terraform-skill)**: Skill de Terraform de nivel producción por Anton Babenko
- **[Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code)**: Documentación oficial

### Comunidad

- **Anthropic Discord**: canal #claude-code
- **Reddit**: r/ClaudeAI
- **GitHub**: Abre issues en los awesome-lists para solicitudes de features

---

## Ver También

- **[Agent Template](../examples/agents/devops-sre.md)**: Persona de agente DevOps/SRE para Claude
- **[CLAUDE.md Template](../examples/claude-md/devops-sre.md)**: Configuración de proyecto para equipos DevOps
- **[Guía de Security Hardening](./security-hardening.md)**: Prácticas adicionales de seguridad
- **[Guía de Arquitectura](./architecture.md)**: Cómo funciona Claude Code internamente

---

*¡Contribuciones bienvenidas! Si tienes prompts de DevOps que funcionan bien, considera agregarlos a los awesome-lists o enviar un PR a esta guía.*
