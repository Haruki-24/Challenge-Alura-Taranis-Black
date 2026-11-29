# **TARANIS BLACK**

## **Informe de Integración de Herramientas IA — *Ruta 4 (Finanzas y Operaciones)***

**Organización:** *Alura Latam*

**Proyecto:** *Challenge - ONE G11 | AI for Business*

**Auditor:** *Gonzalo Costela (<gonzalocostela@gmail.com>)*

**Fecha:** *27/11/2026*

## 1. Resumen ejecutivo

Este informe detalla la integración y uso de las herramientas de IA propuestas para automatizar el flujo B2B de Taranis Black: agente RAG (consulta de políticas), triaje (clasificación y priorización) y estandarización de email (extracción y validación de campos). La orquestación se realiza con n8n y la presentación con Streamlit.

* El flujo actual es manual (correo + 3 hojas + ERP legado) con ciclo >5 días y cierre +5 días.

* La propuesta automatiza la ingesta, triaje, validación R1-R9, consulta RAG y generación de correo estandarizado.

* Se incluyen 4 workflows n8n exportables y un simulador Streamlit para modo demo e integrado.

* La solución es viable localmente (n8n via Docker/npm, LLM cloud, Chroma/Pinecone) y desplegable en la nube.

## 2. Arquitectura de la solución

La arquitectura se compone de: fuente de entrada (correo/formulario/simulador), n8n como orquestador, servicios IA (LLM cloud + RAG con vector DB), validaciones R1-R9, almacenamiento (Staging/Excepciones) y presentación (Streamlit).

| **Componente** | **Rol** | **Tecnología** |
| --- | --- | --- |
| **Orquestador** | Flujos, webhooks, IMAP, llamadas a APIs | n8n (self-hosted o cloud) |
| **LLM** | Clasificación, extracción, RAG, redacción | API cloud (OpenAI / Anthropic) |
| **Base de conocimiento** | Políticas, catálogo, procedimientos | Vector DB (Pinecone / Qdrant / Chroma) |
| **Validaciones** | R1-R9 (CNPJ, IE, códigos, completitud) | n8n Code node / Python |
| **Almacenamiento** | Staging, excepciones, DQ | Excel (modelo) o base de datos |
| **Presentación** | Dashboard y simulador | Streamlit |

## 3. Diagrama de flujo completo

```mermaid
flowchart TD
    A["Entrada: Correo / Formulario / Simulador Streamlit"] --> B["WF-01 Ingesta: IMAP / Webhook + Extracción de texto"]
    B --> C["WF-02 Triaje: Clasificación y extracción JSON con LLM"]
    C --> D{"Validación R1–R9 (CNPJ, IE, catálogo, montos, campos obligatorios)"}

    D -- "No cumple / Incompleto" --> E["WF-04 Excepciones: Registro exc_* + Alerta a vendedor / Human-in-the-Loop"]
    E --> A

    D -- "Válido" --> F["WF-03 RAG + Respuesta: POST /rag/consultar (FastAPI + Vector DB)"]
    F --> G["Evaluación de políticas, crédito y matriz de alzada"]
    G --> H["Generación de correo estandarizado + Envío a Finanzas"]
    H --> I["Capa Staging / Validado / Conciliado y métricas DQ/SLA"]
    I --> J["Presentación: Streamlit / Tablero de control"]
```

*Diagrama 1: Flujo completo de automatización (ingesta → triaje → RAG → estandarización → excepciones → Staging).*

## 4. Integración del Agente RAG

El agente RAG consulta políticas internas y genera dictámenes de crédito estructurados.

### 4.1 Base de conocimiento

* Documentos indexados: SIPOC (06), catálogo (01), métricas (05), políticas (04), reglas R1-R9, matriz de alzada.

* Chunking: 500-1000 tokens por fragmento; embeddings con OpenAI text-embedding-3-small.

* Vector DB: Chroma (local) o Pinecone (cloud).

### 4.2 Integración con n8n

El agente se expone como servicio HTTP (FastAPI) en el endpoint POST /rag/consultar. n8n lo llama mediante un nodo HTTP Request. Input: {consulta, datos_cliente}. Output: {clasificación, recomendación, resumen, campos_faltantes, prioridad}.

### 4.3 Pasos de implementación

  1. Indexar los documentos del kit y las políticas en el vector DB.
  2. Crear el servicio RAG con FastAPI + Chroma + OpenAI embeddings.
  3. Exponer el endpoint y probar con el simulador de Streamlit.
  4. Integrar con n8n mediante webhook.
  5. Validar con casos de prueba (propuestas completas e incompletas).

## 5. Integración de Triaje y Estandarización de Email

El triaje clasifica y prioriza correos/propuestas; la estandarización extrae campos y valida R1-R9, generando un correo estandarizado para el flujo de crédito.

### 5.1 Campos a extraer

| **Campo** | **Obligatorio** | **Regla** |
| --- | --- | --- |
| **cliente_cnpj** | Sí | R1: formato y dígito verificador |
| **cliente_razao** | Sí | R3: coincidencia con tarjeta CNPJ |
| **ie** | Sí | R2: formato por UF |
| **direccion** | Sí | R4: comprobante actualizado |
| **produto_codigo** | Sí | R5: existencia en catálogo |
| **quantidade** | Sí | R6: > 0 |
| **valor_unit** | Sí | R6: > 0 |
| **valor_total** | Sí | R6: cantidad x valor_unit |
| **condicao_pagamento** | Sí | R7: 30/60/90 |
| **cif_fob** | Sí | R8: coherencia con catálogo |
| **data_entrega** | No | Formato ISO 8601 |
| **vendedor** | Sí | Identificación del consultor B2B |

### 5.2 Implementación en n8n

  1. Nodo IMAP: monitorea la bandeja <financiero@taranisblack.com.br>.
  2. Nodo OCR: extrae texto del PDF (Tesseract o servicio cloud).
  3. Nodo LLM: envía el texto al LLM con prompt de extracción que devuelve JSON.
  4. Nodo Code (Python/JS): valida R1-R9 y clasifica prioridad.
  5. Nodo IF: si válido -> correo estandarizado; si inválido -> excepción y notificación al vendedor.
  6. Nodo Email: envía el correo estandarizado al asistente financiero.

## 6. Workflows n8n (WF-01 a WF-04)

| **Workflow** | **Trigger** | **Nodos principales** | **Salida** |
| --- | --- | --- | --- |
| **WF-01 Ingesta** | IMAP / Webhook | Extract Text, RAG Classify | Texto + clasificación inicial |
| **WF-02 Triaje** | Webhook | LLM Extract, Validar R1-R9, IF | Datos validados o excepción |
| **WF-03 RAG + Respuesta** | Webhook | RAG Consultar, LLM Email, Enviar Email | Correo estandarizado + registro Staging |
| **WF-04 Excepciones** | Webhook | Formatar Mensaje, Notificar Vendedor | Notificación + registro Excepciones |

*Plantillas JSON exportables en docs_agente/herramientas_ia/workflows/. Importar en n8n: Workflows -> Import from File.*

## 7. Modo demo vs. modo integrado

| **Modo** | **Descripción** | **Uso** |
| --- | --- | --- |
| **Demo (local)** | El simulador Streamlit ejecuta triaje y estandarización localmente (reglas R1-R9) sin n8n ni LLM. | Pruebas y demostración sin infraestructura. |
| **Integrado (webhook)** | El simulador envía el payload a un webhook de n8n real, que orquesta el flujo completo. | Integración real con n8n + LLM + RAG. |

> *El simulador se ejecuta con: streamlit run docs_agente/herramientas_ia/05_simulador_streamlit.py*

## 8. Requisitos de infraestructura y estimación de costos

| **Componente** | **Requisito** | **Costo estimado** |
| --- | --- | --- |
| **n8n (self-hosted)** | Docker o Node.js 18+ | Gratis (local) / USD 5-10/mes (cloud) |
| **LLM (OpenAI/Anthropic)** | API key, internet | < USD 5/mes (volumen challenge) |
| **Vector DB (Chroma)** | Python + pip | Gratis (local) |
| **Vector DB (Pinecone)** | Cuenta cloud | Gratis (plan starter) / USD 70+/mes (producción) |
| **Streamlit (simulador)** | Python + Streamlit | Gratis (local) / Gratis (Streamlit Cloud) |
| **Servicio RAG (FastAPI)** | Python + hosting | Gratis (local) / USD 5-10/mes (cloud) |

## 9. Métricas de éxito

| **Métrica** | **Baseline** | **Meta** |
| --- | --- | --- |
| **Tiempo de triaje** | ~2-4 h | <= 1 h |
| **Tasa de rechazo por datos faltantes** | ~30-40% | <= 5% |
| **% de propuestas clasificadas automáticamente** | 0% | >= 80% |
| **Precisión de extracción de campos** | No medido | >= 90% |
| **Tiempo de análisis de crédito** | ~40 min | <= 5 min (automatizado) |
| **% de solicitudes auto-clasificadas** | 0% | >= 70% |

## 10. Contexto de gobernanza y protección de datos

Las herramientas de IA (RAG, triaje, estandarización) operan sobre la base simulada de Taranis Black (contexto brasileño: CNPJ, Serasa, ICMS, CD Joinville/SC), manteniendo intactas las cifras y referencias del kit. La gobernanza y protección de datos se plantean desde México bajo la LFPDPPP, con nota de contexto sobre la LGPD (Brasil) y validación con el área legal.

## 10. Limitaciones y próximos pasos

* El proyecto es ficticio: no hay buzón real; se simula con el simulador Streamlit.

* n8n y el servicio RAG requieren instalación y configuración (ver 04_flujo_n8n.md).

* Las API keys deben almacenarse en variables de entorno (nunca hardcodeadas).

* Human-in-the-Loop requerido para excepciones y consultas al buró (Serasa).

* Costos de LLM estimados en < USD 5/mes para el volumen del challenge.

*Próximos pasos: instalar n8n (Docker), importar workflows JSON, indexar la base de conocimiento, implementar el servicio RAG, probar en modo demo e integrado, y documentar capturas para la tabla de evidencias.*

Trazabilidad: prompts y decisiones registrados en `docs_agente/del_agente/historial_prompts.md`. Declaración de entorno y modelo (Beam Free) en `docs_agente/del_agente/00_entorno_y_configuracion.md`.

## 11. Conclusiones

La integración de herramientas de IA (n8n + LLM cloud + RAG + simulador Streamlit) establece una solución viable y demostrable para automatizar el flujo B2B de Taranis Black. La solución es escalable, auditable y alineada con la gobernanza definida, permitiendo reducir el ciclo a <= 24 h, el cierre a <= 2 días y recuperar el margen (EBITDA).

## Glosario de términos técnicos

| **Término** | **Definición** |
| --- | --- |
| **CNPJ** | Cadastro Nacional da Pessoa Jurídica — identificador fiscal de empresas en Brasil. |
| **IE** | Inscrição Estadual — registro estatal para fines fiscales. |
| **CIF** | Cost, Insurance and Freight — flete pagado por el vendedor. |
| **FOB** | Free on Board — flete pagado por el comprador. |
| **NR-17** | Norma Regulamentadora 17 — ergonomía en el trabajo (Brasil). |
| **Serasa** | Buró de crédito brasileño (Experian). |
| **ERP** | Enterprise Resource Planning — sistema de gestión empresarial. |
| **EBITDA** | Earnings Before Interest, Taxes, Depreciation and Amortization. |
| **DQ** | Data Quality — calidad de datos. |
| **RAG** | Retrieval-Augmented Generation — generación aumentada por recuperación. |
| **SLA** | Service Level Agreement — acuerdo de nivel de servicio. |
| **LFPDPPP** | Ley Federal de Protección de Datos Personales en Posesión de los Particulares (México). |
| **LGPD** | Lei Geral de Proteção de Dados (Brasil). |
| **PDD** | Provisión para Deudores Dudosos. |
| **NF-e** | Nota Fiscal eletrônica (factura electrónica brasileña). |
| **DANFE** | Documento Auxiliar da Nota Fiscal Eletrónica. |
