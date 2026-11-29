# **TARANIS BLACK**

## **Informe de Auditoría Final — *Ruta 4 (Finanzas y Operaciones)***

**Organización:** *Alura Latam*

**Proyecto:** *Challenge - ONE G11 | AI for Business*

**Auditor:** *Gonzalo Costela (<gonzalocostela@gmail.com>)*

**Fecha:** *27/11/2026*

## 1. Resumen ejecutivo

El flujo B2B de Taranis Black (aprobación de crédito → facturación → expedición) representa ~70% de los ingresos (USD 33,6 M/año) y 180-220 pedidos/mes. El ciclo actual supera 5 días útiles (meta 24 h) y el cierre contable acumula +5 días. El EBITDA anual cae 41,4% (USD 9,85 M → 5,77 M) por costos de proceso, no por ventas.

* Fugas verificadas: fletes +57,1% (USD 3,74 M), cancelaciones +245% (USD 0,73 M), morosidad +152% (USD 1,11 M).

* Divergencia en boletas 6,8% vs. meta <0,5%; morosidad B2B 3,4% vs. 1,2%.

* Cuello de botella principal: decisión gerencial (Etapa 4) ~ 40% del ciclo; entrada no estandarizada (Etapa 1) ~ 20%.

* Palancas de mayor impacto: Etapas 1, 3 y 4 (organizacional/proceso primero; tecnología e IA como habilitadores).

* Propuesta: rediseño TO-BE en 5 etapas, motor de reglas, matriz de alzada, repositorio único, dashboard SLA y gobernanza.

## 2. Informe diagnóstico con hallazgos relevantes

### 2.1 Contexto y alcance

Flujo B2B (aprobación de crédito → facturación → expedición): 5 pasos manuales, dependiente de correo, 3 hojas locales no sincronizadas y ERP legado sin API. Crecimiento del 35%/año tensionó el modelo operativo.

### 2.2 Hallazgos por etapa

| **Etapa** | **Problema principal** | **Causa raíz (6M)** | **Impacto** |
| --- | --- | --- | --- |
| **1. Entrada** | Propuestas por correo sin validación previa (stock, crédito, CNPJ/IE); >40 correos en pico | Método / Material | ~20% del ciclo |
| **2. Crédito** | Triple consulta manual (ERP + Serasa + Excel); 40 min/propuesta | Máquina / Método | ~14% del ciclo |
| **3. Aprobación** | Sin motor de reglas; todo pedido requiere aprobación gerencial | Método | Alimenta el cuello |
| **4. Decisión** | Gerente único aprobador; 24-48 h de espera; sin SLA/escalamiento | Mano de obra / Método | ~40% del ciclo |
| **5. Facturación** | Digitación manual de NF; errores en códigos/IE; CIF/FOB no verificado | Máquina / Material | ~14% del ciclo |

### 2.3 Hallazgos financieros y operativos (verificados)

* EBITDA -41,4% pese a ingresos en meta: problema de margen/costos, no de ventas.

* Fletes +57,1%, cancelaciones +245%, morosidad +152%, divergencia de boletas 6,8%.

* SmartDesk (-4,2%) y Silence (-5,8%) son las líneas más afectadas; ErgoPro (+1,5%) vende bien pero con margen comprimido.

* Baselines del diagnóstico AS-IS son estimaciones no validadas; se recomienda adoptar las métricas de 05 como baseline oficial.

### 2.4 Hallazgos transversales

* El flujo no tiene un dueño único ni contratos de servicio entre etapas; cada área optimiza su parte.

* El tiempo de valor agregado es bajo y el tiempo de espera/retrabajo es alto (problema de flujo, no de esfuerzo individual).

* La calidad de entrada determina la calidad de salida; la Etapa 1 es la causa raíz silenciosa de errores en etapas 2, 3 y 5.

* La decisión está centralizada y sin reglas; la Etapa 4 es el mayor bloqueo y el más gobernable internamente.

* No hay medición en tiempo real; sin SLA ni dashboard, la organización no puede gestionar lo que no ve.

* Existen dependencias externas legítimas (inventario, buró, CD) que no deben rediseñarse, pero sí aislarse con poka-yoke y flujos paralelos.

## 3. Propuesta de optimización y mejoras

### 3.1 Principios de rediseño

* Estandarizar la entrada (poka-yoke) y validar temprano (CNPJ/IE/catálogo).

* Reglas antes que personas (matriz de alzada y auto-aprobación).

* Paralelizar la consulta de crédito; fuente única de verdad.

* Visibilidad en tiempo real (SLA por etapa y dashboard).

* IA como habilitador (clasificación/extracción, automatización, agente RAG).

* Human-in-the-Loop en excepciones.

### 3.2 Proceso TO-BE (5 etapas)

| **Etapa** | **Rediseño** | **Meta** |
| --- | --- | --- |
| **1. Captura** | Formulario + validaciones R1-R9 (CNPJ/IE/catálogo) | Completitud >= 95% |
| **2. Validación** | Consulta paralela ERP + Serasa + límites | <= 20 min (<= 5 min autom.) |
| **3. Crédito** | Motor de reglas + agente RAG | Auto-aprobación >= 50-60% |
| **4. Aprobación** | Matriz de alzada + delegación/escalamiento | <= 4 h |
| **5. Facturación** | NF automática + validación CIF/FOB | FPY >= 98% |

### 3.3 Optimización de datos y presentación

* Modelo de datos (ER ligero): DimTiempo, DimProducto, DimCliente, DimCanal, FactVentas, FactCredito, FactExpedicion, FactOperativo (SLA), FactCalidadDatos (DQ).

* Carga por capas: Staging -> Validado -> Conciliado -> Excepciones.

* Validaciones R1-R9 (poka-yoke) en la entrada.

* Controles DQ con umbrales (completitud >=95%, unicidad >=99%, consistencia >=98%, validez >=95%, oportunidad <=24 h, exactitud >=98%).

* Presentación en vistas: Ejecutiva, Financiera, Operativa, Calidad de Datos, Auditoría/Trazabilidad, Producto.

* Plantilla Excel consolidada en 7 pestañas con fórmulas dinámicas, validaciones, formato condicional y gráficos.

### 3.4 KPIs TO-BE (metas propuestas)

| **KPI** | **Baseline actual** | **Meta TO-BE** |
| --- | --- | --- |
| **Completitud de primera entrada** | ~50-60% (est.) | >= 95% |
| **Tiempo medio de análisis de crédito** | ~40 min | <= 20 min (<= 5 min autom.) |
| **% de solicitudes auto-aprobables** | No medido | >= 50-60% |
| **Tiempo medio de espera de aprobación** | 24-48 h | <= 4 h |
| **Tasa de error en NF (FPY)** | ~10-20% (est.) | >= 98% |
| **Divergencia CIF/FOB** | No medido | <= 2% |
| **Lead time total (firma -> expedición)** | > 5 días útiles | <= 24 h |
| **Cierre contable mensual** | 7 días | <= 2 días |
| **Morosidad B2B >90 d** | 3,4% | <= 1,2% |

## 4. Matriz de impacto (Esfuerzo x Impacto)

| **ID** | **Iniciativa** | **Esfuerzo** | **Impacto** | **Prioridad** |
| --- | --- | --- | --- | --- |
| **I1** | Estandarizar captura de propuesta | Medio | Alto | 1 - Quick win |
| **I4** | Motor de reglas + matriz de alzada | Medio | Alto | 2 - Quick win |
| **I9** | Detección de anomalías (IA) | Bajo-Medio | Medio | 3 |
| **I6** | Automatización de facturación (NF) | Medio | Alto | 4 |
| **I2** | Repositorio único de datos maestros | Alto | Alto | 5 - Fundacional |
| **I3** | Integración consulta de crédito | Medio-Alto | Alto | 6 - Fundacional |
| **I5** | Agente IA (RAG) clasificación/priorización | Medio | Medio-Alto | 7 |
| **I7** | Integración CD Joinville (CIF/FOB) | Medio-Alto | Medio | 8 |
| **I8** | Dashboard SLA/BI | Medio | Medio-Alto | 9 |
| **I10** | Capacitación y gestión del cambio | Medio | Medio | 10 - Continuo |

*Secuencia recomendada: I1 + I4 (quick wins), I9, I2 (fundacional), I3 + I5, I6 + I7, I8, I10 (continuo).*

### 4.1 Métricas de éxito (supuesto de diseño)

| **Iniciativa** | **KPI principal** | **Horas ahorradas (est.)** | **Impacto anual (USD)** |
| --- | --- | --- | --- |
| **I1 + I4 (entrada + reglas)** | Completitud / auto-aprobación | 35-70 h/mes | Hasta 1,25 M (cancelaciones) |
| **I3 (crédito)** | Tiempo medio de análisis | ~110-130 h/mes | Liberación de capacidad |
| **I6 + I7 (facturación/expedición)** | FPY NF / divergencia CIF/FOB | 15-40 h/mes | Hasta 0,96 M (fletes) + 0,73 M (devoluciones) |
| **I2 + I8 (datos + visibilidad)** | Divergencia de datos / SLA | 15-30 h/mes | Hasta 1,11 M (morosidad) |

## 5. Gobernanza y ética

### 5.1 Política de IA responsable

| **Se permite** | **Se prohíbe** |
| --- | --- |
| **Clasificación y extracción de datos de correos/propuestas (IA generativa).** | Decisiones de crédito de alto riesgo sin supervisión humana. |
| **Automatización de flujos de datos estructurados (IA tradicional) y resúmenes (IA generativa).** | Uso de datos personales sin base legal o fuera de la finalidad. |
| **Agente RAG para consultar políticas internas de crédito.** | Modificación automática de límites de crédito sin aprobación humana. |
| **Motor de reglas de negocio (IA tradicional) para auto-aprobación bajo umbrales.** | Envío automático de datos a terceros no autorizados. |
| **Detección de anomalías en datos financieros.** | Uso de IA para discriminar clientes por criterios no justificados. |
| **Generación automática de NF a partir de datos validados.** | Eliminación o alteración de logs de decisión sin auditoría. |
| **Dashboards de SLA y BI para visibilidad.** | - |

### 5.2 Riesgos de sesgo e incumplimiento

* Sesgo histórico en reglas de crédito: revisar umbrales periódicamente y auditar decisiones rechazadas.

* Sesgo en clasificación de correos: Human-in-the-Loop en excepciones; métricas de precisión.

* Protección de datos: LFPDPPP (México) como marco principal solicitado; LGPD (Brasil) por contexto simulado; transferencia internacional a documentar.

* Minimización de datos, acceso por rol, cifrado, retención y derechos ARCO.

### 5.3 Comité y auditoría

* Comité de gobernanza: Gerente Financiero (presidencia), responsable de datos/procesos, representante comercial, representante de operaciones (CD), asesor legal (consultivo).

* Reuniones mensuales (métricas, excepciones, incidentes) y trimestrales (reglas y umbrales).

* Auditoría periódica de logs de decisiones, calidad de datos y cumplimiento de la política de IA.

* Trazabilidad de decisiones y cambios de reglas (alineado con docs_agente/del_agente/historial_prompts.md).

## 6. Contexto de gobernanza y protección de datos

El diagnóstico, la propuesta de optimización y la matriz de impacto se realizan sobre la base simulada de Taranis Black (contexto brasileño: CNPJ, Serasa, ICMS, CD Joinville/SC), manteniendo intactas las cifras y referencias del kit. La gobernanza y protección de datos se plantean desde México bajo la LFPDPPP, con nota de contexto sobre la LGPD (Brasil) y validación con el área legal.

## 6. Limitaciones y próximos pasos

* Datos agregados por trimestre; sin series por pedido ni por etapa (SLA real requiere time-study).

* Baselines del diagnóstico AS-IS son estimaciones, no validados contra datos reales.

* Sin diccionario de datos ni fecha de corte documentada en el kit.

* ERP legado sin API; viabilidad de integración a validar (RPA o migración).

* Contexto brasileño con estudiante en México; marco legal a definir con área jurídica.

* Costos de implementación y ROI neto no disponibles (marcados como supuesto de diseño).

*Próximos pasos sugeridos: validar el modelo con el equipo, definir la instrumentación de SLA (time-study), prototipar las vistas en BI y formalizar la política de gobernanza.*

Trazabilidad: prompts y decisiones registrados en `docs_agente/del_agente/historial_prompts.md`. Declaración de entorno y modelo (Beam Free) en `docs_agente/del_agente/00_entorno_y_configuracion.md`.

## 7. Conclusiones

El proceso B2B de Taranis Black es operativamente funcional pero estructuralmente frágil. La mayor palanca de mejora es organizacional y de proceso (estandarización, reglas, delegación, visibilidad), con tecnología e IA como habilitadores. La propuesta TO-BE, la optimización de datos y la gobernanza establecen la base para reducir el ciclo a <= 24 h, el cierre a <= 2 días y recuperar el margen (EBITDA).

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
