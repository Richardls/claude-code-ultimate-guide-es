---
title: "Roles de AI y trayectorias profesionales: El nuevo panorama de ingeniería"
description: "Mapa completo de los roles emergentes en AI — desde Prompt Engineer hasta Harness Engineer — con responsabilidades, habilidades requeridas y trayectorias profesionales"
tags: [roles, careers, ai-engineer, prompt-engineer, harness-engineer, context-engineer, guide]
---

# Roles de AI y trayectorias profesionales: El nuevo panorama de ingeniería

> **Última actualización**: Marzo 2026
>
> **Confianza**: Nivel 2 — Basado en datos del mercado laboral, publicaciones de la industria e investigación de campos emergentes
>
> **Tiempo de lectura**: ~20 minutos

La ola de AI no solo creó nuevas herramientas. Creó nuevos trabajos que no existían hace 3 años y está transformando lo que significan los roles existentes. Esta guía mapea el panorama completo: qué hace cada rol, qué habilidades requiere, cómo se relacionan entre sí y hacia dónde se dirige cada uno.

---

## Tabla de contenidos

1. [El panorama en una vista](#1-el-panorama-en-una-vista)
2. [Prompt Engineer](#2-prompt-engineer)
3. [Context Engineer](#3-context-engineer)
4. [AI Engineer](#4-ai-engineer)
5. [LLM Engineer](#5-llm-engineer)
6. [AI Agent Engineer](#6-ai-agent-engineer)
7. [Founding AI Engineer](#7-founding-ai-engineer)
8. [AI Architect](#8-ai-architect)
9. [Platform Engineer (contexto AI)](#9-platform-engineer-contexto-ai)
10. [Harness Engineer](#10-harness-engineer)
11. [AI Product Manager](#11-ai-product-manager)
12. [AI Safety & Eval Engineer](#12-ai-safety--eval-engineer)
13. [ML Engineer](#13-ml-engineer)
14. [Matriz de decisión de carrera](#14-matriz-de-decisión-de-carrera)
15. [Benchmarks salariales (2025-2026)](#15-benchmarks-salariales-2025-2026)
16. [Lo que aún no es un rol](#16-lo-que-aún-no-es-un-rol)
17. [Ofertas de empleo](#17-ofertas-de-empleo)

---

## 1. El panorama en una vista

Dos ejes estructuran este panorama: **proximidad al modelo** (¿lo estás entrenando, consultándolo o construyendo infraestructura a su alrededor?) y **proximidad a producción** (investigación vs. producto desplegado).

```
              ← Más cerca del modelo          Más cerca de infraestructura →

Investigación    ML Engineer ←────────────────────────── AI Architect
            AI Safety Engineer                       Platform Engineer
                  │                                        │
                  │                                        │
Producción   LLM Engineer ──── AI Engineer ──── AI Agent Engineer
             Context Engineer                    Harness Engineer
             Prompt Engineer                     Founding AI Engineer
                                                 AI Product Manager
```

La mayor demanda de nuevos empleos se encuentra en la **esquina inferior derecha**: construir sistemas de AI confiables que se despliegan y se mantienen confiables en producción. El cuadrante de "investigación pura" sigue siendo competitivo y especializado. El mayor crecimiento está en los roles aplicados orientados al producto.

---

## 2. Prompt Engineer

**Estado**: Primera ola (2022-2023), parcialmente comoditizado pero aún relevante en contextos especializados.

### Qué hacen

Diseñan y optimizan las instrucciones enviadas a modelos de AI para obtener salidas confiables y de alta calidad. El alcance va desde prompts de un solo intento hasta cadenas de prompts complejas de múltiples pasos para sistemas en producción.

### Responsabilidades

- Diseñar templates de prompts para casos de uso específicos (soporte al cliente, generación de código, análisis de documentos)
- Ejecutar pruebas A/B sistemáticas para medir el rendimiento de prompts
- Documentar bibliotecas de prompts y versionarlas
- Optimizar prompts para costo (menos tokens, misma calidad)
- Trabajar con expertos de dominio para codificar conocimiento en prompts

### Habilidades requeridas

| Técnicas | Blandas |
|----------|---------|
| Comprensión del comportamiento y modos de falla de LLMs | Comunicación con stakeholders no técnicos |
| Python básico (para automatización y testing) | Mentalidad de experimentación sistemática |
| Familiaridad con frameworks de evaluación | Atención a casos límite |
| Prácticas de versionado | Disciplina de documentación |

### Hacia dónde se dirige

El título de "prompt engineer" como rol independiente se está consolidando en roles más amplios de AI Engineer o Context Engineer. Donde persiste: empresas con dominios de prompts muy específicos y de alto riesgo (legal, médico, cumplimiento financiero). Si estás en este rol, capacítate hacia context engineering o AI engineering.

### Caminos de entrada

Technical writer, QA engineer, experto de dominio (derecho, medicina, finanzas), estratega de contenido.

---

## 3. Context Engineer

**Estado**: Emergente — una de las especializaciones de más rápido crecimiento en 2025.

### Qué hacen

Context engineering es la evolución del prompt engineering. Donde los prompt engineers diseñan instrucciones, los context engineers diseñan **sistemas** que dan a los modelos de AI la información correcta, en el momento correcto, en el formato correcto. Andrej Karpathy pasó explícitamente del enfoque de "vibe coding" a "context engineering" como la descripción más precisa de este trabajo.

> "Context Engineering es proporcionar la información y herramientas correctas, en el formato correcto, en el momento correcto." — Philipp Schmid, Google

### Responsabilidades

- Diseñar sistemas RAG (Retrieval-Augmented Generation) y bases de conocimiento
- Gestionar ventanas de contexto a través de interacciones multi-turno y tareas de horizonte largo
- Definir qué recuerdan, recuperan u olvidan los agentes durante la ejecución de tareas
- Estructurar jerarquías de información (system prompts, historial de conversación, documentos recuperados, definiciones de herramientas, restricciones de seguridad)
- Optimizar contexto para precisión y costo simultáneamente
- Medir la calidad del contexto a través de evaluaciones sistemáticas

### Habilidades requeridas

| Técnicas | Blandas |
|----------|---------|
| Python (automatización de pipelines de contexto) | Pensamiento sistémico |
| Bases de datos vectoriales (Pinecone, Chroma, Weaviate) | Instinto de arquitectura de información |
| SQL y NoSQL (recuperación de contexto) | Colaboración interfuncional |
| Plataformas cloud (AWS/Azure/GCP) | Curiosidad y aprendizaje continuo |
| Arquitecturas RAG, modelos de embeddings | Precisión en documentación |

### Relación con otros roles

Los context engineers trabajan antes que los AI engineers (definen qué contexto está disponible) y después de los expertos de dominio (codifican el conocimiento del dominio en estructuras recuperables). Estrechamente relacionados con los platform engineers en organizaciones grandes.

### Caminos de entrada

Data engineer, backend engineer, ML engineer, arquitecto de información.

---

## 4. AI Engineer

**Estado**: Mainstream — el rol generalista para construir productos potenciados por AI.

### Qué hacen

Construyen sistemas de AI de principio a fin. No son investigadores (no entrenan modelos desde cero), pero tampoco son solo integradores. Toman LLMs y frameworks de orquestación y construyen sistemas que se despliegan. Piensa en ellos como ingenieros de software que han agregado integración de LLMs, evaluaciones e intuición de producto AI a su stack.

### Responsabilidades

- Diseñar e implementar aplicaciones impulsadas por LLMs (chatbots, agentes, pipelines)
- Construir frameworks de evaluación para medir la calidad de salida del modelo
- Integrar capacidades de AI en sistemas de software existentes
- Monitorear sistemas de AI en producción (latencia, costo, degradación de calidad)
- Seleccionar modelos apropiados para tareas específicas (tradeoffs de capacidad vs. costo)
- Implementar fine-tuning o RAG cuando los modelos base no son suficientes

### Habilidades requeridas

| Técnicas | Blandas |
|----------|---------|
| Bases sólidas de ingeniería de software | Juicio de producto |
| Python (principal), JavaScript (frecuentemente necesario) | Pragmatismo sobre pureza de investigación |
| Familiaridad con APIs principales de LLMs (Anthropic, OpenAI, Gemini) | Mentalidad de iteración rápida |
| Diseño y medición de evaluaciones | Capacidad de trabajar con requerimientos ambiguos |
| Comprensión de embeddings, RAG, frameworks de agentes | Comunicación de limitaciones de AI a stakeholders |
| Fundamentos de MLOps (despliegue, monitoreo, versionado) | |

### La distinción crítica con ML Engineer

Los AI engineers trabajan con modelos existentes. Los ML engineers construyen y entrenan modelos. En la práctica, la mayoría de las empresas que contratan en 2025-2026 necesitan AI engineers (aplicar los modelos) no ML engineers (construir los modelos).

### Caminos de entrada

Software engineer (más común), backend engineer, data engineer, ML engineer en transición a trabajo aplicado.

---

## 5. LLM Engineer

**Estado**: Variante especializada de AI Engineer, prominente en empresas centradas en modelos.

### Qué hacen

Especialización profunda en la integración y optimización de modelos de lenguaje grandes. Donde los AI engineers son generalistas, los LLM engineers profundizan en la capa del modelo: fine-tuning, RLHF, selección de modelos, optimización de prompts a escala e infraestructura de evaluación.

### Responsabilidades

- Fine-tuning de modelos base para tareas específicas del dominio
- Diseñar y ejecutar evaluaciones sistemáticas de modelos (evals)
- Implementar RLHF o mecanismos de retroalimentación similares
- Benchmarking de rendimiento de modelos y testing de regresión
- Gestionar versiones de modelos y pruebas A/B de nuevas releases
- Construir herramientas para monitoreo de modelos y detección de drift

### Habilidades requeridas

| Técnicas | Blandas |
|----------|---------|
| Python (fluido) | Rigor científico |
| PyTorch o JAX | Pensamiento estadístico |
| Conocimiento de arquitectura Transformers | Paciencia con ciclos de retroalimentación lentos |
| Diseño de frameworks de evaluación | Documentación de experimentos |
| Fundamentos de entrenamiento distribuido | |

### Hacia dónde se dirige

Fuerte demanda en empresas de AI (Anthropic, OpenAI, scale-ups) y en grandes empresas construyendo modelos propietarios. Se distingue del AI engineer por su proximidad al modelo en sí. Se espera que este rol se bifurque: investigación pura en laboratorios vs. fine-tuning aplicado en empresas.

---

## 6. AI Agent Engineer

**Estado**: Alto crecimiento — uno de los roles especializados más demandados en 2025-2026.

### Qué hacen

Diseñan y construyen sistemas de agentes autónomos. Mientras los AI engineers construyen productos de AI generales, los agent engineers se especializan en sistemas que planifican, razonan, usan herramientas y ejecutan tareas de múltiples pasos sin intervención humana constante.

### Responsabilidades

- Diseñar arquitecturas multi-agente (orquestador + agentes especialistas)
- Construir sistemas de memoria de agentes (corto plazo, largo plazo, episódica)
- Implementar uso de herramientas e integraciones de API para agentes
- Diseñar guardrails y mecanismos de seguridad para sistemas autónomos
- Construir checkpoints human-in-the-loop para decisiones de alto riesgo
- Monitorear comportamiento de agentes en producción (confiabilidad, costo, detección de anomalías)
- Probar sistemas de agentes de forma sistemática (la evaluación de agentes es una disciplina distinta)

### Habilidades requeridas

| Técnicas | Blandas |
|----------|---------|
| Frameworks de agentes (LangChain, AutoGen, Claude Agent SDK, CrewAI) | Pensamiento sistémico |
| Patrones de orquestación | Juicio de riesgo (cuándo dejar que los agentes actúen autónomamente) |
| Integración de herramientas/APIs | Intuición de experiencia de usuario |
| Programación asíncrona | Paciencia para debugging (los agentes fallan de maneras no determinísticas) |
| Observabilidad y tracing (LangSmith, Langfuse, etc.) | |

### Desafío clave específico de este rol

No determinismo. Los sistemas de agentes fallan de maneras difíciles de reproducir. Las herramientas de observabilidad (rastreo de cada paso del agente) son tan críticas como el código del agente en sí. Los ingenieros que tratan el debugging de agentes como el debugging de código tradicional tienen dificultades.

---

## 7. Founding AI Engineer

**Estado**: Muy buscado en startups AI-native y empresas de etapa seed a Serie A.

### Qué hacen

Un rol híbrido único de empresas en etapa temprana: parte AI engineer, parte product engineer, parte cofundador técnico. Son dueños de la funcionalidad del producto core de principio a fin, desde decisiones de arquitectura hasta interacciones con clientes, mientras construyen sobre capacidades de AI.

> Típicamente busca ingenieros con 0-4 años de experiencia que estén cómodos con la ambigüedad, resuelvan cosas de forma independiente y ya usen herramientas de AI a diario en su flujo de trabajo.

### Responsabilidades

- Construir features completas del producto desde la arquitectura hasta el despliegue, no solo tickets asignados
- Tomar decisiones técnicas fundamentales que darán forma al stack de la empresa por años
- Trabajar directamente con los fundadores en estrategia y priorización de producto
- Usar herramientas de AI coding como multiplicadores de fuerza para entregar a velocidad de startup
- Interactuar directamente con clientes tempranos para entender problemas
- Definir la cultura de ingeniería antes de que se calcifique

### Qué hace diferente a este rol

Alcance de ownership y ambigüedad. Un ingeniero senior en una empresa grande trabaja dentro de sistemas definidos. Un founding engineer define los sistemas. La palanca es masiva en ambas direcciones: las buenas decisiones se componen, las malas se convierten en deuda técnica difícil de escapar.

### Perfil requerido

- Sesgo hacia la acción sobre la parálisis por análisis
- Comodidad entregando cosas imperfectas e iterando
- Intuición de producto junto con habilidades técnicas
- Ya fluido con herramientas de AI coding (Claude Code, Cursor, Copilot)
- Capaz de cambiar de contexto entre infra, producto e investigación de clientes en el mismo día

### Caminos de entrada

Ingenieros mid-level fuertes en empresas establecidas que quieren más ownership. Fuente común: ingenieros que han estado construyendo proyectos personales con herramientas de AI de forma silenciosa.

---

## 8. AI Architect

**Estado**: Nivel Senior/Staff — rol emergente en organizaciones más grandes.

### Qué hacen

Diseñan sistemas de AI empresariales a nivel de sistema. Donde los AI engineers entregan features, los AI architects definen los patrones, plataformas y frameworks de decisión que múltiples equipos utilizan. Toman las decisiones tecnológicas con las que otros conviven por años.

### Responsabilidades

- Definir estrategia de tecnología AI y decisiones de stack (qué modelos, qué frameworks, qué proveedores)
- Diseñar arquitecturas de referencia AI empresariales
- Establecer estándares para observabilidad, seguridad y gobernanza de sistemas AI
- Evaluar decisiones de build vs. buy para capacidades de AI
- Asegurar que los sistemas de AI sean escalables, costo-efectivos y auditables
- Hacer puente entre requerimientos de negocio e implementación técnica de AI

### Habilidades requeridas

- Experiencia profunda a través del stack AI/ML (modelos, infraestructura, MLOps)
- Fuertes habilidades de comunicación (presentar a ejecutivos, trabajar con legal/compliance)
- Comprensión de ofertas AI de proveedores cloud (AWS Bedrock, Azure OpenAI, Vertex AI)
- Conciencia de seguridad y cumplimiento (GDPR, AI Act, SOC2)
- Experiencia diseñando sistemas distribuidos a escala

### Caminos de entrada

AI engineer senior → Staff → Architect. Generalmente toma 5-8 años en roles adyacentes a AI. Alternativamente: cloud architect + fuerte autoestudio en AI.

---

## 9. Platform Engineer (contexto AI)

**Estado**: Rol establecido, significativamente transformado por AI.

### Qué hacen

Construyen y mantienen la plataforma interna de desarrolladores. Con AI, este rol se ha expandido para incluir el "golden path" para el desarrollo de AI: formas estandarizadas para que los equipos integren LLMs, infraestructura común de observabilidad, controles de costos y guardrails para que los equipos individuales no reinventen la rueda ni creen riesgos de seguridad.

### Responsabilidades específicas de AI agregadas al trabajo de plataforma tradicional

- Proporcionar patrones estandarizados de integración de LLMs (SDKs internos, proxies, abstracciones)
- Gestionar API keys, rate limits y asignación de costos entre equipos
- Construir infraestructura de observabilidad AI (tracing, logging, alerting)
- Aplicar políticas de seguridad para salidas de AI (filtrado de PII, validación de salidas)
- Mantener registros de modelos y sistemas de versionado
- Crear "caminos pavimentados" para patrones RAG, arquitecturas de agentes, pipelines de evaluación

### Por qué este rol importa más con AI

Cuando cada equipo construye sus propias integraciones de LLMs, obtienes: costos duplicados, seguridad inconsistente, sin observabilidad centralizada y sin aprendizajes compartidos. Los platform engineers que entienden AI previenen esta fragmentación. Son la razón por la que la inversión en AI de una empresa escala en lugar de dispersarse.

### Habilidades requeridas (adiciones AI)

Herramientas de MLOps, productos de gateway LLM (LiteLLM, Portkey), servicios AI cloud, patrones de optimización de costos, seguridad para AI (mitigación de prompt injection, filtrado de salidas).

---

## 10. Harness Engineer

**Estado**: Emergente — formalizado por Martin Fowler en 2025, aún no institucionalizado como título independiente.

### Qué hacen

Construyen la infraestructura que mantiene a los agentes de AI "bajo riendas" — bajo control. A medida que los sistemas de AI agénticos generan código, toman acciones y operan con creciente autonomía, los harness engineers construyen los sistemas que aseguran que se mantengan dentro de las restricciones arquitectónicas, produzcan salidas coherentes y no acumulen entropía con el tiempo.

> Fuente: [Martin Fowler — Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)

### Los tres pilares

**1. Context engineering (infraestructura de conocimiento)**
No prompts únicos, sino una base de conocimiento continuamente actualizada integrada en el codebase. Los agentes conocen tus convenciones, decisiones de arquitectura y contexto del dominio. Acceso dinámico a datos de observabilidad y documentación.

**2. Restricciones arquitectónicas (guardrails de agentes)**
- Agentes watchdog basados en LLM que revisan código generado
- Linters determinísticos personalizados que aplican tus patrones arquitectónicos específicos
- Tests estructurales (estilo ArchUnit) que se ejecutan automáticamente
- Pre-commit hooks que rechazan código que viola restricciones establecidas

**3. Gestión de entropía (prevención de drift)**
Agentes periódicos que escanean el codebase en busca de: documentación desactualizada, violaciones arquitectónicas que se escaparon, patrones abandonados que reaparecieron, inconsistencias introducidas por múltiples agentes trabajando en paralelo.

### La perspectiva central

Sin un harness, los agentes de AI producen código que individualmente se ve bien pero que colectivamente se aleja de tu arquitectura, tus patrones y tu documentación. El harness es lo que hace que "AI genera la mayor parte del código" sea sostenible a escala en lugar de un camino hacia sistemas inmantenibles.

### Impacto organizacional

Este rol empuja hacia la **convergencia tecnológica intencional**: las organizaciones con 2-3 stacks tecnológicos principales se benefician mucho más de harnesses estandarizados que las organizaciones con 10 stacks diferentes. Es un intercambio deliberado de libertad técnica por confiabilidad.

> "Ce n'est pas quelque chose dans lequel vous pouvez vous lancer pour des résultats rapides." — Martin Fowler

### Dónde emergerá este rol

Actualmente absorbido por: platform engineers, ingenieros staff/principal, guilds de arquitectura. Es probable que se convierta en un rol explícito en:
- Empresas que ejecutan agentes de coding autónomos a escala
- Grandes empresas con más de 50 ingenieros usando herramientas de AI coding
- Organizaciones que han experimentado "entropía AI" de primera mano (código que funciona pero que ya nadie entiende)

### Habilidades requeridas

Arquitectura de software, herramientas de linter/análisis estático, orquestación de LLMs, observabilidad, gestión de conocimiento del codebase, patrones de detección de entropía.

---

## 11. AI Product Manager

**Estado**: Mainstream y en crecimiento, con un premium significativo sobre roles de PM tradicionales.

### Qué hacen

Gestión de producto con fluencia profunda en AI. Entienden lo que AI puede y no puede hacer, gestionan los desafíos de producto únicos de los sistemas de AI (no determinismo, latencia, alucinaciones, costo) y traducen entre necesidades de negocio y capacidades de AI.

### Responsabilidades

- Definir requerimientos de producto para features de AI con restricciones técnicas en mente
- Trabajar con AI engineers en criterios de evaluación (¿cómo se ve "bueno"?)
- Gestionar los desafíos de UX únicos de AI: incertidumbre, latencia, manejo de errores
- Ser dueño de los tradeoffs de costo/calidad/velocidad para features de AI
- Comunicar limitaciones y riesgos de AI a stakeholders
- Ejecutar pruebas A/B en versiones de modelos, cambios de prompts, cambios de features

### Qué hace diferente a un AI PM de un PM tradicional

Un PM tradicional entrega features que se comportan de forma determinística. Los AI PMs entregan sistemas donde las salidas varían. Necesitan pensar probabilísticamente: no "¿va a funcionar?" sino "¿qué % del tiempo va a funcionar, y qué pasa en los otros casos?" La medición de calidad es continua, no binaria.

### Habilidades requeridas

Habilidades estándar de PM (roadmapping, priorización, investigación de usuarios) más: familiaridad con APIs de LLMs, diseño de evaluaciones, Python básico para ejecutar experimentos, comprensión de tradeoffs de modelos (precisión vs. costo vs. latencia), patrones de UX para AI.

### Contexto salarial

Nivel FAANG: $160K-$200K+ AI PM de entrada. Senior: $200K-$300K+ compensación total.

---

## 12. AI Safety & Eval Engineer

**Estado**: Especializado — principalmente en laboratorios de AI y empresas con despliegues de AI regulados.

### Qué hacen

Aseguran que los sistemas de AI se comporten de forma segura, confiable y alineada con los valores previstos. Dos especializaciones relacionadas pero distintas: **Eval Engineers** (construyen sistemas para medir el comportamiento del modelo) y **AI Safety Engineers** (identifican y mitigan riesgos en sistemas de AI).

### Responsabilidades del Eval Engineer

- Diseñar frameworks de evaluación (evals) para medir calidad, seguridad y capacidades del modelo
- Construir pipelines de evaluación automatizados que se ejecutan con cada cambio de versión del modelo
- Definir métricas que capturen rendimiento del mundo real (no solo gaming de benchmarks)
- Implementar flujos de evaluación humana para dimensiones subjetivas de calidad
- Detectar regresiones antes de que lleguen a producción

### Responsabilidades del AI Safety Engineer

- Red-team de sistemas de AI para encontrar modos de falla, jailbreaks y salidas dañinas
- Implementar filtrado de contenido, validación de salidas y sistemas de guardrails
- Diseñar checkpoints human-in-the-loop para decisiones de alto riesgo
- Monitorear sistemas en producción para salidas dañinas o comportamiento inesperado
- Trabajar con legal/compliance en gobernanza de AI

### Habilidades requeridas

Diseño experimental riguroso, estadística, Python, comprensión profunda de modos de falla de LLMs, habilidades de comunicación para reportes de riesgos.

### Dónde encontrar estos roles

Principalmente: Anthropic, OpenAI, Google DeepMind, Meta AI, Microsoft AI. En crecimiento en: salud, finanzas, legal tech — industrias reguladas donde los errores de AI tienen consecuencias serias.

---

## 13. ML Engineer

**Estado**: Establecido — el más tradicional de los roles de ingeniería de AI.

### Qué hacen

Desarrollan, entrenan, despliegan y mantienen modelos de machine learning. En la era de los LLMs, muchos ML engineers han pivotado hacia fine-tuning y trabajo de AI aplicada en lugar de construir modelos desde cero — ese trabajo está cada vez más concentrado en un pequeño número de laboratorios de frontera.

### Responsabilidades

- Desarrollo de pipelines de datos (recolección, limpieza, transformación)
- Entrenamiento y fine-tuning de modelos
- Feature engineering
- Serving y despliegue de modelos (MLOps)
- Optimización de rendimiento y compresión de modelos
- Monitoreo en producción para drift del modelo

### Cómo está evolucionando el rol

La ruta de "construir un modelo desde cero" es cada vez más rara fuera de los laboratorios de frontera. Los ML engineers en la mayoría de las empresas ahora trabajan en: fine-tuning de modelos existentes, construcción de sistemas RAG, despliegue y monitoreo de modelos en producción, y hacer puente entre AI engineers e infraestructura de datos. La superposición práctica con AI engineer es grande.

### Habilidades requeridas

Python (fluido), PyTorch o TensorFlow, computación distribuida, herramientas de pipelines de datos (Spark, Airflow, dbt), plataformas cloud de ML (SageMaker, Vertex AI, Azure ML), fundamentos estadísticos.

---

## 14. Matriz de decisión de carrera

¿Qué rol se ajusta a tu perfil y objetivos actuales?

| Tu perfil actual | Mejor próximo rol | Plazo |
|------------------|-------------------|-------|
| Software engineer (3+ años) que quiere trabajar con AI | AI Engineer | 3-6 meses de capacitación |
| Software engineer en startup temprana que quiere ownership | Founding AI Engineer | Ahora, si existe la oportunidad |
| Backend engineer interesado en infra + AI | Platform Engineer (AI) | 6-12 meses |
| Ingeniero senior que piensa en sistemas | AI Architect o Harness Engineer | 1-2 años de acumulación de experiencia |
| Ingeniero que le gusta la investigación y el rigor | LLM Engineer o AI Safety/Eval | +fundamentos de ML necesarios |
| No técnico que trabaja con AI a diario | Prompt Engineer → Context Engineer | 6-18 meses |
| PM que quiere seguir siendo PM pero ser más relevante | AI Product Manager | 3-6 meses de capacitación |
| Ingeniero obsesionado con confiabilidad y arquitectura | Harness Engineer (emergente) | Territorio de pioneros |

### El camino más rápido al empleo en AI en 2025-2026

1. Construye algo con APIs de AI (Claude, OpenAI) — un proyecto real, no un tutorial
2. Escribe sobre lo que construiste (blog post, README en GitHub, LinkedIn)
3. Agrega evaluación: mide la calidad de tu sistema, muestra los números
4. Postula a roles de AI Engineer — la barrera es haber construido algo demostrable, no credenciales

Nota: El 76% de los candidatos que afirman tener experiencia en AI carecen de experiencia de despliegue a nivel de producción (LangChain State of Agent Engineering 2025). La barrera es más baja de lo que parece si realmente has desplegado algo.

---

## 15. Benchmarks salariales (2025-2026)

> **Solo indicativo — aplica gran varianza.** Estas cifras son salarios base del mercado estadounidense (2025-2026). Europa está 30-50% por debajo, otros mercados 40-60% por debajo. La compensación total (equity, bonos, RSUs) puede exceder significativamente la base, especialmente en startups y FAANG. El nivel de experiencia, la ubicación dentro del país, la etapa de la empresa y la negociación crean gran varianza. Usa estos como orientación, no como anclas de negociación.

| Rol | Entrada | Mid | Senior | Notas |
|-----|---------|-----|--------|-------|
| Prompt Engineer | $80K-$110K | $110K-$150K | $150K-$180K | Mercado independiente en contracción |
| Context Engineer | $100K-$140K | $140K-$180K | $180K-$230K | Crecimiento rápido |
| AI Engineer | $120K-$160K | $160K-$220K | $220K-$300K | Mayor volumen de roles abiertos |
| LLM Engineer | $130K-$170K | $170K-$250K | $250K-$350K | Roles de laboratorio más altos |
| AI Agent Engineer | $130K-$170K | $170K-$240K | $240K-$320K | Fuerte demanda 2025-2026 |
| Founding AI Engineer | $100K-$150K + equity | — | — | Equity hace que la compensación total varíe ampliamente |
| AI Architect | — | $180K-$260K | $260K-$380K | Solo Senior/Staff |
| Platform Engineer (AI) | $110K-$150K | $150K-$210K | $210K-$280K | |
| Harness Engineer | Aún no estandarizado | — | — | Absorbido en otros roles |
| AI Product Manager | $130K-$170K | $170K-$230K | $230K-$350K | Premium FAANG significativo |
| AI Safety/Eval Engineer | $140K-$180K | $180K-$250K | $250K-$400K | Compensación de laboratorio más alta |
| ML Engineer | $100K-$140K | $140K-$200K | $200K-$280K | Menor demanda fuera de laboratorios |

> **Fuentes**: FinalRoundAI (2025), Alcor AI Salary Report (2025), RiseWorks AI Talent Report (2025), análisis de ofertas de empleo.

---

## 16. Lo que aún no es un rol

Algunos términos que escucharás que describen prácticas o metodologías, no títulos de trabajo:

**Vibe coder** — Una metodología (usar asistentes de AI coding para manejar la implementación mientras tú te enfocas en el diseño), no un trabajo. Andrej Karpathy acuñó el término y luego él mismo pivotó hacia "context engineering" como más preciso. Ninguna empresa seria tiene "Vibe Coder" en una descripción de puesto.

**AI-native engineer** — Describe una cualidad esperada cada vez más de todos los ingenieros, no un rol especializado. Significa: usas herramientas de AI con fluidez en tu flujo de trabajo diario. Es la barra, no el título.

**Orchestration engineer** — A veces usado para sistemas de agentes, se superpone significativamente con AI Agent Engineer. Aún no es una categoría distinta.

Estos términos vale la pena conocerlos (los encontrarás en descripciones de trabajo y artículos) pero no representan trayectorias profesionales distintas — aún.

---

## 17. Ofertas de empleo

> **Próximamente** — Listados curados para roles de AI en empresas que construyen seriamente con Claude Code y AI agéntica.

Si estás contratando para alguno de los roles descritos en esta guía, [contáctanos](https://florian.bruniaux.com) para discutir cómo destacar tu oportunidad aquí.

---

## Ver también

- [Aprender a programar con AI](./learning-with-ai.md) — desarrollo de habilidades para desarrolladores que usan AI
- [Ecosistema AI: Herramientas e integraciones](./ai-ecosystem.md) — qué herramientas usa cada rol
- [Metodologías](./methodologies.md) — Flujos de trabajo TDD, SDD, BDD relevantes para AI engineers
- [Arquitectura](./architecture.md) — cómo funciona Claude Code, relevante para AI agent engineers
- [Seguridad](./security-hardening.md) — lectura crítica para AI Safety engineers y Platform engineers
