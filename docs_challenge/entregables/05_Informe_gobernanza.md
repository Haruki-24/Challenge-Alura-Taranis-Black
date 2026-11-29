# **TARANIS BLACK**

## **Informe de Gobernanza, Ética y Cumplimiento de IA — *Ruta 4 (Finanzas y Operaciones)***

**Organización:** *Alura Latam*

**Proyecto:** *Challenge - ONE G11 | AI for Business*

**Auditor:** *Gonzalo Costela (<gonzalocostela@gmail.com>)*

**Fecha:** *28/11/2026*

**Estado:** *Documento de consultoría y auditoría (sujeto a validación jurídica y del comité)*

---

## 1. Resumen ejecutivo

Este informe establece el marco de **gobernanza, ética y cumplimiento normativo** para el uso de inteligencia artificial, automatización y gestión de datos en el flujo B2B y financiero de **Taranis Black** (aproximadamente el 70 % de los ingresos, unos USD 33,6 millones anuales, y 180–220 pedidos corporativos mensuales).

El rediseño del proceso busca superar el ciclo actual superior a 5 días hábiles y los +5 días de retraso en el cierre contable mensual, combinando reglas de negocio, automatización de flujos, asistencia con IA (clasificación, extracción y RAG) y supervisión humana (**Human-in-the-Loop**) en decisiones críticas o excepciones.

- **Política de IA responsable:** define límites explícitos entre lo permitido y lo prohibido, con control humano obligatorio en decisiones de crédito de alto riesgo, excepciones y cambios de límites o reglas.
- **Riesgos de sesgo y cumplimiento legal:** aborda sesgos históricos o de clasificación y contempla la **LFPDPPP (México)** como marco principal de referencia junto con consideraciones de la **LGPD (Brasil)** por el contexto simulado de la operación (CNPJ, Serasa, CD Joinville/SC).
- **Comité, auditoría y trazabilidad:** estructura un comité multidisciplinario de gobernanza, revisiones periódicas de logs y métricas, y trazabilidad alineada con `docs_agente/del_agente/historial_prompts.md`.

---

## 2. Alcance, enfoque de auditoría y fuentes

### 2.1 Alcance

El presente informe define los lineamientos de control, ética, privacidad y gobernanza aplicables a la propuesta de mejora del proceso B2B y financiero de Taranis Black.

- **Incluye:** política de IA responsable (permitido, prohibido y Human-in-the-Loop), gestión de riesgos de sesgo y cumplimiento normativo, estructura y operación del comité de gobernanza, minimización/seguridad de datos y trazabilidad de decisiones.
- **No incluye:** dictamen jurídico vinculante ni redacción legal definitiva; las disposiciones normativas deben validarse con el área legal competente.

### 2.2 Fuentes de referencia

| Fuente | Rol en el informe |
| --- | --- |
| `docs_agente/del_agente/04_gobernanza_etica_cumplimiento.md` | Base previa de gobernanza, ética y cumplimiento (Ruta 0, Etapa 3). |
| `docs_agente/del_agente/01_diagnostico_inicial_datos_y_flujo.md` | Diagnóstico inicial de datos, controles y flujo AS-IS. |
| `docs_agente/del_agente/02_plan_to_be.md` | Rediseño del proceso en 5 etapas y controles operativos. |
| `docs_agente/del_agente/03_matriz_esfuerzo_impacto_y_metricas.md` | Priorización de iniciativas y métricas objetivo. |
| `docs_challenge/taranis_black/05_Finanzas_Presupuesto_vs_Real.xlsx` | Contexto financiero y desvíos de costos/morosidad. |
| `docs_challenge/taranis_black/06_Descripcion_del_proceso_operativo_SIPOC.pdf` | Flujo operativo AS-IS, roles, SIPOC y causas raíz 6M. |
| `docs_challenge/Informe_Ruta_4_finanzas_ES.docx` | Estructura oficial del entregable del challenge. |

*Declaración de entorno y modelo (Beam Free): `docs_agente/del_agente/00_entorno_y_configuracion.md`.*

*Nota de trazabilidad: el caso presenta elementos de contexto simulado de operación en Brasil (CNPJ, Serasa, ICMS, CD Joinville/SC) con cifras expresadas en USD y marco de referencia LFPDPPP solicitado en el proyecto.*

---

## 3. Política de IA responsable

### 3.1 Usos permitidos (habilitadores bajo control)

- **Clasificación y extracción estructurada:** uso de IA generativa para clasificar entradas (correos/propuestas) y extraer campos clave hacia estructuras estandarizadas.
- **Automatización de flujos y resúmenes:** automatización de tareas repetitivas sobre datos estructurados y generación de resúmenes ejecutivos o de solicitudes.
- **Consulta de políticas mediante RAG:** uso de un agente RAG para recuperar y sintetizar políticas internas de crédito y procedimientos documentados.
- **Reglas de negocio y evaluación acotada:** aplicación de reglas definidas y modelos/algoritmos auditables para clasificación o auto-aprobación dentro de umbrales aprobados.
- **Detección de anomalías financieras:** identificación de desvíos, inconsistencias o patrones atípicos para revisión del analista o auditor.
- **Facturación y visibilidad operativa:** generación automatizada de documentos fiscales/comerciales a partir de datos ya validados y monitoreo en tableros de SLA y BI.

### 3.2 Usos prohibidos

- **Aprobación o rechazo de crédito de alto riesgo sin supervisión humana:** no se delegan decisiones de alto riesgo o fuera de política a una decisión autónoma sin revisión humana.
- **Tratamiento
