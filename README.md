# Taranis Black — Consultoría de Procesos + IA Aplicada a Finanzas y Operaciones

> **Caso de portafolio**: rediseño del flujo B2B de una empresa industrial (sillas ergonómicas, escritorios elevables y cabinas acústicas), combinando auditoría de procesos, rediseño Lean, automatización con IA y gobernanza corporativa.

![Alura ONE G11](https://img.shields.io/badge/Alura-ONE%20G11-blue)
![Ruta 4](https://img.shields.io/badge/Ruta%204-Finanzas%20y%20Operaciones-green)
![OpenCode](https://img.shields.io/badge/Agent-OpenCode%20%2B%20VS%20Code-purple)
![n8n](https://img.shields.io/badge/Orchestration-n8n-orange)
![RAG](https://img.shields.io/badge/AI-RAG%20%2B%20LLM-red)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-ff4b4b)

**Índice**: [🇪🇸 Español](#-español) · [🇬🇧 English](#-english) · [Estructura](#-estructura-del-repositorio)

---

## 📌 Resumen ejecutivo

**Problema** — Conciliación financiera manual entre 3 hojas de cálculo + ERP heredado → **5 días de retraso** en el cierre mensual, **40 min** por pedido en consulta de crédito, **24–48 h** esperando aprobación gerencial, y **30–40 %** de propuestas rechazadas por datos incompletos.

**Solución** — Rediseño del proceso en 5 etapas + orquestación con IA (n8n, RAG, triaje y estandarización de correo), con **Human-in-the-Loop** en decisiones de crédito y gobernanza corporativa (LFPDPPP / LGPD).

**Mi diferencial** — No usé un chat genérico. Construí mi propio entorno de agente (**OpenCode + VS Code**) con reglas de gobernanza del proyecto, **Plan de Ruta obligatorio** antes de generar cada documento, y **trazabilidad completa de 20 interacciones**. Cada entregable pasó por mi revisión y decisión.

**Deliverables** — 9 documentos técnicos · 3 informes PDF/DOCX · Excel gerencial (7 pestañas, fórmulas, validaciones) · dashboard Streamlit · simulador de triaje · 4 workflows n8n · agente RAG diseñado.

---

## 🖼️ Evidencia visual

<table align="center" width="100%">
  <tr>
    <td width="40%" align="center" valign="top">
      <img src="assets/screenshots/01_dashboard_kpis.png" alt="Dashboard Financiero - KPIs Principales" width="100%">
    </td>
    <td width="40%" align="center" valign="top">
      <img src="assets/screenshots/03_simulador_triaje.png" alt="Simulador de Triaje - Entrada de Datos" width="100%">
    </td>
    <td rowspan="2" width="20%" align="center" valign="middle">
      <img src="assets/screenshots/05_workflow.png" alt="Workflow n8n - Triaje y Estandarización" width="100%">
    </td>
  </tr>
  <tr>
    <td width="40%" align="center" valign="top">
      <img src="assets/screenshots/02_dashboard_kpis.png" alt="Dashboard Financiero - Gráficos y Detalle" width="100%">
    </td>
    <td width="40%" align="center" valign="top">
      <img src="assets/screenshots/04_simulador_triaje.png" alt="Simulador de Triaje - Correo Estandarizado Generado" width="100%">
    </td>
  </tr>
</table>

---

## 🇪🇸 Español

### 1. El problema

Taranis Black es una empresa brasileña que vende sillas ergonómicas (ErgoPro), escritorios elevables (SmartDesk) y cabinas acústicas (Silence). El **70 % de sus ingresos** viene del canal B2B corporativo: **USD 33,6 M/año**, **180–220 pedidos/mes**.

El flujo de aprobación de crédito, facturación y despacho tiene 5 pasos manuales:

| Paso | Proceso actual | Dolor |
| ------ | ---------------- | ------- |
| 1 | Vendedor envía PDF por correo a `financiero@` | Sin validación previa. En picos, **+40 correos/día** sin prioridad. |
| 2 | Asistente consulta 3 pantallas (ERP + Serasa + Excel) | **40 min** por pedido. 3 hojas no sincronizadas. |
| 3 | Asistente redacta correo manual al Gerente | Sin motor de reglas. Incluso USD 8.000 de cliente viejo requiere aprobación. |
| 4 | Gerente aprueba (o no) | **24–48 h** de espera. |
| 5 | Facturación manual + envío al CD | Errores de captura en códigos de producto, IE, CIF/FOB. |

**Impacto medido (baseline del kit — hechos, no proyecciones)**:

- **5 días** de retraso en el cierre contable mensual.
- **USD 960.000** en fletes adicionales por emergencia.
- **Inadimplencia B2B** 3,4 % vs meta 1,2 %.
- **+245 %** en cancelaciones por retraso logístico.
- **EBITDA** 41,4 % por debajo del presupuesto.

### 2. Mi enfoque

No empecé por la herramienta. Empecé por entender el proceso.

**Secuencia de 5 etapas** (alineada a Ruta Cero + Ruta 4 del challenge):

1. **Diagnóstico** — lectura del kit, SIPOC, identificación de cuellos de botella → `01_diagnostico_inicial_datos_y_flujo.md`
2. **Rediseño TO-BE** — proceso en 5 etapas, controles y roles → `02_plan_to_be.md`
3. **Priorización** — matriz Esfuerzo×Impacto (10 iniciativas), métricas y plan de cambio → `03_matriz_esfuerzo_impacto_y_metricas.md`
4. **Gobernanza** — política corporativa de IA, ética, LFPDPPP/LGPD, comité y trazabilidad → `04_gobernanza_etica_cumplimiento.md`
5. **Implementación** — Excel gerencial, dashboard Streamlit, simulador de triaje, workflows n8n, agente RAG → `05–09` + `dashboard/` + `herramientas_ia/`

**Cómo usé la IA** — no como un ChatGPT que escribe documentos. **Como un agente dentro de un entorno gobernado**:

- **OpenCode + VS Code**, con un `AGENTS.md` que define rol, tono, límites y reglas operativas.
- **Plan de Ruta obligatorio**: el agente no puede generar un documento sin presentarme antes el plan y esperar mi aprobación.
- **Separación estricta**: cada número, causa o recomendación se clasifica como *(a) hecho/evidencia*, *(b) hallazgo verificado* o *(c) supuesto de diseño*.
- **Trazabilidad completa**: 20 interacciones documentadas en `historial_prompts.md` con fecha, herramienta, modelo, prompt y artefactos.

### 3. La solución

**Rediseño del proceso AS-IS → TO-BE** en 5 etapas, con IA aplicada en 3 capas:

#### Capa 1 — Datos y estructura

- Excel gerencial **`Taranis_Black_Modelo_Gerencial.xlsx`** (7 pestañas): Resumen_Ejecutivo, Finanzas_P&L, Productos_y_Catalogo, Carga_y_Excepciones, Control_Calidad_DQ, Base_Dados_Finanzas, Premisas_y_Auditoria.
- Fórmulas dinámicas, validaciones y formato condicional. **Cero valores hardcodeados en cálculos.**

#### Capa 2 — Orquestación y automatización

- **4 workflows n8n** (WF-01 a WF-04): ingesta → triaje → RAG+respuesta → excepciones.
- **Simulador Streamlit** para probar el flujo sin n8n (modo demo) o disparar webhook a n8n (modo integrado).
- **Validaciones R1-R9**: CNPJ, IE, razón social, dirección, código producto, cantidad/valor, condición pago, CIF/FOB, completitud.

#### Capa 3 — Inteligencia

- **Agente RAG** (FastAPI + Chroma/Pinecone + OpenAI/Anthropic embeddings) sobre políticas de crédito, catálogo, SIPOC y matriz de alzada.
- **Triaje y extracción** con LLM: clasifica propuesta, extrae campos JSON, detecta faltantes.
- **Matriz de alzada**: auto-aprobación si monto ≤ USD 10.000 **y** score ≥ 700 **y** sin inadimplencia **y** historial ≥ 2 pedidos.

### 4. Arquitectura

```
[Correo / Simulador]
        │
        ▼
[n8n — Orquestador] ─── WF-01 Ingesta
        │              WF-02 Triaje + R1-R9
        │              WF-03 RAG + Respuesta
        │              WF-04 Excepciones
        │
        ├──▶ [LLM cloud — GPT-4o-mini / Claude Haiku]
        │        │
        │        ▼
        │    [Agente RAG — FastAPI + Vector DB]
        │        │
        │        ▼
        │    [Respuesta estructurada JSON]
        │
        ▼
[Staging / Excepciones] ──▶ [Dashboard Streamlit]
```

### 5. Resultados y targets

> ⚠️ **Nota de honestidad metodológica**: los valores de *baseline* son hechos del kit de datos del challenge. Los valores *TO-BE* son **targets de diseño**, no mediciones productivas. El proyecto no se implementó en producción.

| Métrica | Baseline (hecho) | Target TO-BE (diseño) |
| --------- | ------------------ | ------------------------ |
| Cierre contable mensual | 5 días de retraso | **≤ 24 h** (meta directiva) / ≤ 2 días (intermedio) |
| Tiempo de análisis de crédito | ~40 min | **≤ 5 min** automatizado |
| Espera de aprobación gerencial | 24–48 h | **≤ 2 días** con motor de reglas |
| % auto-clasificación de propuestas | 0 % | **≥ 70–80 %** |
| Precisión de extracción | No medido | **≥ 90 %** |
| Detección de faltantes | No medido | **≥ 95 %** |
| Inadimplencia B2B >90 d | 3,4 % | **≤ 1,2 %** |
| Fletes (OPEX) | USD 3,74 M (+57,1 %) | Reducción progresiva a 0,8 % de facturación |

**Impacto económico estimado** — *techos de impacto observados en el kit, no proyecciones de ahorro total*:

- Retrabajo/cancelaciones: hasta **USD 1,25 M/año**.
- Fletes duplicados: hasta **USD 0,96 M/año**.
- Cancelaciones/reentregas: hasta **USD 0,73 M/año**.
- PDD/inadimplencia: hasta **USD 1,11 M/año**.

*(Base de cada estimación en `03_matriz_esfuerzo_impacto_y_metricas.md`, §4.2.)*

### 6. Stack

| Capa | Tecnologías |
| ------ | ------------- |
| **IA y orquestación** | n8n · OpenCode (SST) + VS Code · OpenAI / Anthropic APIs · RAG (Chroma / Pinecone) · FastAPI |
| **Datos y análisis** | Python 3.13 · Pandas · Plotly · openpyxl |
| **Presentación** | Streamlit · Excel gerencial (7 pestañas) |
| **Modelo declarado del agente** | `opencode/beam-free` (Beam Free) |

### 7. Detalle técnico

#### 7.1 Validaciones R1-R9 (triaje y estandarización)

| Regla | Campo | Validación | Acción si falla |
| ------- | ------- | ----------- | ----------------- |
| R1 | CNPJ | Formato y dígito verificador | Rechazar y solicitar corrección |
| R2 | IE | Formato por UF | Rechazar |
| R3 | Razón social | Coincidencia con tarjeta CNPJ | Devolver para aclaración |
| R4 | Dirección | Comprobante actualizado | Devolver |
| R5 | Código producto | Existencia en catálogo | Bloquear y alertar |
| R6 | Cantidad / valor | > 0 | Rechazar |
| R7 | Condición de pago | 30 / 60 / 90 días | Rechazar |
| R8 | CIF / FOB | Coherencia con catálogo | Alertar |
| R9 | Completitud | Todos los campos obligatorios | Devolver lista de faltantes |

#### 7.2 SLAs de triaje

| Prioridad | Criterio | SLA |
| ----------- | ---------- | ----- |
| Urgente | Cliente existente + > USD 50.000 + entrega próxima | ≤ 30 min |
| Alta | Cliente existente + > USD 10.000 | ≤ 1 h |
| Normal | Nuevo cliente o ≤ USD 10.000 | ≤ 4 h |
| Baja | Consulta o propuesta incompleta | ≤ 24 h |

#### 7.3 Matriz de alzada (motor de reglas)

- **Auto-aprobación**: monto ≤ USD 10.000 **y** score ≥ 700 **y** sin inadimplencia **y** historial ≥ 2 pedidos.
- **Alzada al Gerente Financiero**: fuera de umbral o excepción → revisión humana obligatoria.

#### 7.4 Priorización de iniciativas (Esfuerzo × Impacto)

10 iniciativas priorizadas. **Quick wins**: estandarización de entrada (I1), motor de reglas (I4), detección de anomalías (I9), automatización de facturación (I6). **Fundacionales**: repositorio único de datos maestros (I2), integración de consulta de crédito (I3). Orden lógico y dependencias completas en `03_matriz_esfuerzo_impacto_y_metricas.md`.

### 8. Gobernanza y ética

Documento completo: `04_gobernanza_etica_cumplimiento.md`. Extracto de la **política de IA responsable**:

#### Permitido (bajo control)

Clasificación y extracción · automatización de flujos estructurados · RAG para consultar políticas · motor de reglas con umbrales auditables · detección de anomalías · dashboards SLA/BI.

#### Prohibido

Decisiones de crédito de alto riesgo sin supervisión · uso de datos personales fuera de finalidad · modificar límites de crédito sin aprobación · enviar datos a terceros no autorizados · discriminar clientes por criterios no justificados · alterar logs de decisión.

#### Human-in-the-Loop (obligatorio)

Correos fuera de formato · consulta a buró de crédito · discrepancias en registros críticos · excepciones al motor de reglas.

#### Marco legal

**LFPDPPP (México)** como referencia principal + consideraciones de **LGPD (Brasil)** por el contexto simulado. Principios: finalidad, consentimiento, derechos ARCO, minimización, seguridad, retención y transferencia.

#### Comité de gobernanza

Gerente Financiero (presidencia) + Responsable de datos/procesos + Representante comercial + Representante del CD + Asesor legal. Reuniones mensuales y trimestrales.

### 9. Qué demuestra este proyecto

No es un tutorial. Es un **case study de consultoría con IA aplicada**, tratado con estándar profesional:

1. **Pensamiento estratégico** — empecé por el problema y el proceso, no por la herramienta.
2. **Disciplina de auditoría** — cada cifra se clasifica como hecho, hallazgo verificado o supuesto de diseño. Cero suposiciones no declaradas.
3. **Orquestación de IA** — construí un agente gobernado (OpenCode + VS Code + `AGENTS.md`), no "usé ChatGPT". Trazabilidad completa de 20 interacciones.
4. **De la estrategia al código** — Ruta Cero (Canvas AI, priorización, gobernanza) + Ruta 4 (Excel, Streamlit, n8n, RAG).
5. **Human-in-the-Loop real** — cada documento pasó por mi revisión y decisión. El agente asistía, no decidía.
6. **Honestidad metodológica** — distingo baseline real de target de diseño. Sin métricas inventadas.

---

## 🇬🇧 English

### 1. The problem

Taranis Black is a Brazilian company selling ergonomic chairs (ErgoPro), height-adjustable desks (SmartDesk) and acoustic booths (Silence). **70 % of its revenue** comes from the B2B corporate channel: **USD 33.6 M/year**, **180–220 orders/month**.

The credit approval, invoicing and dispatch flow has 5 manual steps:

| Step | Current process | Pain |
| ------ | ----------------- | ------ |
| 1 | Sales rep emails PDF to `financiero@` | No prior validation. Peak days: **+40 emails/day** with no priority order. |
| 2 | Assistant checks 3 screens (ERP + Serasa + Excel) | **40 min** per order. 3 unsynced spreadsheets. |
| 3 | Assistant manually drafts email to Manager | No rules engine. Even USD 8,000 from a long-time client needs approval. |
| 4 | Manager approves (or doesn't) | **24–48 h** wait. |
| 5 | Manual invoicing + dispatch to DC | Data-entry errors on product codes, IE, CIF/FOB. |

**Measured impact (kit baseline — facts, not projections)**:

- **5-day** delay in monthly accounting close.
- **USD 960,000** in emergency freight costs.
- **B2B delinquency** 3.4 % vs 1.2 % target.
- **+245 %** in logistics-delay cancellations.
- **EBITDA** 41.4 % below budget.

### 2. My approach

I didn't start with the tool. I started by understanding the process.

**Five-stage sequence** (aligned with Challenge Route Zero + Route 4):

1. **Diagnosis** — kit review, SIPOC, bottleneck identification.
2. **TO-BE redesign** — 5-stage process, controls, roles.
3. **Prioritization** — Effort×Impact matrix (10 initiatives), metrics and change plan.
4. **Governance** — corporate AI policy, ethics, LFPDPPP/LGPD, committee and traceability.
5. **Implementation** — managerial Excel, Streamlit dashboard, triage simulator, n8n workflows, RAG agent.

**How I used AI** — not as a ChatGPT that writes documents, but as **an agent inside a governed environment**:

- **OpenCode + VS Code**, with an `AGENTS.md` defining role, tone, limits and operating rules.
- **Mandatory route plan**: the agent cannot produce any document without first presenting a plan and waiting for my approval.
- **Strict separation**: every number, cause or recommendation is classified as *(a) fact/evidence*, *(b) verified finding* or *(c) design assumption*.
- **Full traceability**: 20 interactions logged in `historial_prompts.md` with date, tool, model, prompt and artifacts.

### 3. The solution

**AS-IS → TO-BE redesign** in 5 stages, with AI applied across 3 layers:

- **Data & structure** — managerial Excel (`Taranis_Black_Modelo_Gerencial.xlsx`, 7 tabs, dynamic formulas, validations, conditional formatting, no hardcoded values).
- **Orchestration & automation** — 4 n8n workflows (ingest → triage → RAG+response → exceptions), Streamlit simulator (demo or integrated webhook mode), R1-R9 validations.
- **Intelligence** — RAG agent (FastAPI + Chroma/Pinecone + LLM embeddings) over credit policies, catalog, SIPOC and escalation matrix; LLM-based triage and field extraction; auto-approval rules engine.

### 4. Architecture

```
[Email / Simulator]
        │
        ▼
[n8n — Orchestrator] ─── WF-01 Ingest
        │              WF-02 Triage + R1-R9
        │              WF-03 RAG + Response
        │              WF-04 Exceptions
        │
        ├──▶ [LLM cloud — GPT-4o-mini / Claude Haiku]
        │        │
        │        ▼
        │    [RAG Agent — FastAPI + Vector DB]
        │        │
        │        ▼
        │    [Structured JSON response]
        │
        ▼
[Staging / Exceptions] ──▶ [Streamlit Dashboard]
```

### 5. Results and targets

> ⚠️ **Methodological honesty note**: baseline values are facts from the challenge's data kit. TO-BE values are **design targets**, not production measurements. This project was not deployed to production.

| Metric | Baseline (fact) | TO-BE target (design) |
| -------- | ----------------- | ------------------------ |
| Monthly accounting close | 5-day delay | **≤ 24 h** (directive goal) / ≤ 2 days (intermediate) |
| Credit analysis time | ~40 min | **≤ 5 min** automated |
| Managerial approval wait | 24–48 h | **≤ 2 days** with rules engine |
| Auto-classification rate | 0 % | **≥ 70–80 %** |
| Extraction accuracy | Not measured | **≥ 90 %** |
| Missing-field detection | Not measured | **≥ 95 %** |
| B2B delinquency >90 d | 3.4 % | **≤ 1.2 %** |
| Freight (OPEX) | USD 3.74 M (+57.1 %) | Progressive reduction to 0.8 % of revenue |

**Estimated economic impact** — *observed impact ceilings from the kit, not total savings projections*: rework/cancellations up to **USD 1.25 M/year**; duplicate freight up to **USD 0.96 M/year**; cancellations/re-deliveries up to **USD 0.73 M/year**; allowance for doubtful accounts up to **USD 1.11 M/year**.

### 6. Stack

| Layer | Technologies |
| ------- | -------------- |
| **AI & orchestration** | n8n · OpenCode (SST) + VS Code · OpenAI / Anthropic APIs · RAG (Chroma / Pinecone) · FastAPI |
| **Data & analysis** | Python 3.13 · Pandas · Plotly · openpyxl |
| **Presentation** | Streamlit · managerial Excel (7 tabs) |
| **Declared agent model** | `opencode/beam-free` (Beam Free) |

### 7. Technical detail

#### R1-R9 validations (triage & standardization)

| Rule | Field | Validation | Action on failure |
| ------ | ------- | ----------- | ------------------- |
| R1 | CNPJ | Format & check digit | Reject and request correction |
| R2 | State registration (IE) | Format per state | Reject |
| R3 | Legal name | Match with CNPJ card | Return for clarification |
| R4 | Address | Updated proof | Return |
| R5 | Product code | Exists in catalog | Block and alert |
| R6 | Quantity / value | > 0 | Reject |
| R7 | Payment terms | 30 / 60 / 90 days | Reject |
| R8 | CIF / FOB | Consistent with catalog | Alert |
| R9 | Completeness | All required fields | Return list of missing fields |

#### Triage SLAs

| Priority | Criterion | SLA |
| ---------- | ----------- | ----- |
| Urgent | Existing client + > USD 50,000 + near due date | ≤ 30 min |
| High | Existing client + > USD 10,000 | ≤ 1 h |
| Normal | New client or ≤ USD 10,000 | ≤ 4 h |
| Low | Inquiry or incomplete proposal | ≤ 24 h |

#### Escalation matrix (rules engine)

- **Auto-approval**: amount ≤ USD 10,000 **and** score ≥ 700 **and** no delinquency **and** ≥ 2 prior orders.
- **Escalate to Financial Manager**: outside thresholds or exception → mandatory human review.

### 8. Governance & ethics

Full document: `04_gobernanza_etica_cumplimiento.md`. Extract from the **responsible AI policy**:

- **Allowed (under control)** — classification & extraction, automation of structured flows, RAG for querying internal policies, rules engine with auditable thresholds, anomaly detection, SLA/BI dashboards.
- **Forbidden** — high-risk credit decisions without human oversight, personal data use outside stated purpose, modifying credit limits without approval, sending data to unauthorized third parties, unjustified client discrimination, altering decision logs.
- **Human-in-the-Loop (mandatory)** — off-format emails, credit bureau inquiries, discrepancies in critical records, rules-engine exceptions.
- **Legal framework** — **LFPDPPP (Mexico)** as primary reference + **LGPD (Brazil)** considerations for the simulated context. Principles: purpose, consent, ARCO rights, minimization, security, retention, transfer.
- **Governance committee** — Financial Manager (chair) + Data/Process Lead + Commercial Representative + DC Representative + Legal Advisor. Monthly and quarterly meetings.

### 9. What this project demonstrates

Not a tutorial. A **consulting case study with applied AI**, treated to professional standards:

1. **Strategic thinking** — started from the problem and the process, not the tool.
2. **Audit discipline** — every figure classified as fact, verified finding or design assumption. Zero undeclared assumptions.
3. **AI orchestration** — built a governed agent (OpenCode + VS Code + `AGENTS.md`), not "used ChatGPT". Full traceability of 20 interactions.
4. **Strategy-to-code** — Route Zero (AI Canvas, prioritization, governance) + Route 4 (Excel, Streamlit, n8n, RAG).
5. **Real Human-in-the-Loop** — every document went through my review and decision. The agent assisted, it did not decide.
6. **Methodological honesty** — I distinguish real baseline from design target. No invented metrics.

---

## 📁 Estructura del repositorio

```
.
├── README.md                          ← este documento
├── AGENTS.md                          ← reglas del agente OpenCode
├── assets/
│   ├── screenshots/                   ← capturas del proyecto
│   └── diagrams/                      ← arquitectura y flujos
├── docs_agente/                       ← documentación generada y gobernada
│   ├── del_agente/                    ← versión final revisada
│   ├── dashboard/                     ← app.py Streamlit
│   └── herramientas_ia/               ← RAG, triaje, n8n, simulador
└── docs_challenge/                    ← kit oficial del challenge (intacto)
    ├── entregables/                   ← informes finales (Excel, PDF, DOCX)
    └── taranis_black/                 ← datos de entrada

```

---

## 📎 Referencias

- **Challenge**: Alura ONE G11 — AI for Business | Ruta 4 (Finanzas y Operaciones).
- **Kit de datos oficial**: `docs_challenge/taranis_black/`.
- **Guía oficial del informe**: `docs_challenge/Guia_oficial_informe_ES.pdf`.
- **Declaración de entorno y modelo**: `docs_agente/00_entorno_y_configuracion.md`.
- **Trazabilidad completa**: `docs_agente/historial_prompts.md`.

---

## 👤 Autor

**Gonzalo Costela** · [GitHub @Haruki-24](https://github.com/Haruki-24)
