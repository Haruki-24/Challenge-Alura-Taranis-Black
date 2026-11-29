# **TARANIS BLACK**

## **Informe de Análisis de Datos y Problemas de Negocio — *Ruta 4 (Finanzas y Operaciones)***

**Organizacion:** *Alura Latam*

**Proyecto:** *Challenge - ONE G11 | AI for Business*

**Auditor:** *Gonzalo Costela (<gonzalocostela@gmail.com>)*

**Fecha:** *27/11/2026*

## 1. Resumen ejecutivo

El flujo de Taranis Black (aprobación de crédito, facturación y expedición) resulta funcional en lo operativo básico, pero es estructuralmente frágil. Este canal concentra aproximadamente el 70 % de los ingresos (unos USD 33,6 millones anuales) y entre 180 y 220 pedidos corporativos al mes, frente a una meta definida para 2026 de un ciclo total $\le$ 24 horas hábiles. En su estado actual, el ciclo supera los 5 días hábiles y el cierre contable mensual acumula más de 5 días de retraso.

El análisis financiero evidencia que el deterioro de rentabilidad responde a costos operativos y de control, no a una caída comercial (los ingresos B2B apenas varían -1,2 %):

* Caída de EBITDA: El EBITDA anual real se ubica en USD 5,77 millones frente a USD 9,85 millones presupuestados (-41,4 %).

* Fugas críticas en costos y morosidad: Se verifican incrementos en fletes y logística (+57,1 %, hasta USD 3,74 millones), cancelaciones y devoluciones (+245 %, hasta USD 0,73 millones) y provisión por morosidad (+152 %, hasta USD 1,11 millones).
* Desvíos de calidad y cartera: La divergencia en boletas/facturación alcanza 6,8 % (frente a una meta < 0,5 %) y la morosidad B2B $>90$ días llega a 3,4 % (frente a 1,2 % previsto).

El diagnóstico identifica 7 problemas de proceso y control interno, concentrados principalmente en la decisión gerencial (Etapa 4, cerca del 40 % del tiempo del ciclo) y en la entrada de información no estandarizada (Etapa 1, cerca del 20 %). Si bien el levantamiento AS-IS es sólido en lo cualitativo, sus líneas base operativas corresponden a estimaciones pendientes de validación formal y el documento plantilla requiere completarse.

Como hoja de ruta de mejora, se plantea un rediseño TO-BE en 5 etapas respaldado por reglas de validación, matriz de alzada, repositorio único y tablero de SLA, priorizado mediante una matriz Esfuerzo $\times$ Impacto (iniciativas I1–I10) con foco inicial en las Etapas 1, 3 y 4 (ajustes organizativos y de proceso primero, apoyados en tecnología e IA como habilitadores). Las iniciativas de IA previstas —clasificación de correos, automatización de planillas y asistencia vía RAG— operarán bajo supervisión Human-in-the-Loop, integradas a un marco de IA responsable y gobernanza que contempla comité de auditoría, mitigación de sesgos y cumplimiento normativo de datos personales (LFPDPPP / LGPD según aplique).

## 2. Metodología y fuentes

Análisis de flujo AS-IS por etapas, con cruce de datos presupuesto vs. real, problemas por etapa (6M) y KPIs de línea base. Se distingue entre (a) Hecho/Evidencia en archivo, (b) Hallazgo/Cálculo verificado y (c) Recomendación de diseño.

| **Fuente** | **Uso en el informe** |
| --- | --- |
| **05_Finanzas_Presupuesto_vs_Real.xlsx** | Resultados trimestrales, ingresos por producto, cuellos de botella (datos reales verificados). |
| **06_Descripcion_del_proceso_operativo_SIPOC.pdf** | Proceso AS-IS (5 pasos), SIPOC, causas raíz 6M, contexto macro. |
| **01_Catalogo_de_productos_y_precios_Taranis_Black.pdf** | Líneas de producto, precios, CIF/FOB, NR-17, garantía. |
| **00_Indice_y_guia_del_kit_de_datos.md** | Índice y descripción del kit. |
| **Guia_oficial_informe_ES.pdf** | Estructura de entrega y etapas. |
| **Auditoria de proceso Taranis.docx** | Diagnóstico AS-IS base (v1.0). |
| **docs_agente/del_agente/ (00-05)** | Entorno, diagnóstico, TO-BE, matriz, gobernanza, carga/presentación. |

*Limitaciones: datos agregados por trimestre (sin series por pedido ni por etapa); baselines del diagnóstico AS-IS son estimaciones; contexto brasileño (CNPJ, Serasa, ICMS) con cifras en USD.*

## 3. Análisis de datos (verificado)

### 3.1 Resultados financieros — Presupuesto vs. Real (USD)

| **Concepto** | **T1 P/R** | **T2 P/R** | **T3 P/R** | **T4 P/R** | **Total P/R** | **Var. %** |
| --- | --- | --- | --- | --- | --- | --- |
| **Ingresos brutos** | 10,70/10,85 | 11,40/11,75 | 12,70/12,50 | 13,80/13,40 | 48,60/48,50 | -0,2% |
| **Ingreso B2B (70%)** | 7,50/7,75 | 8,00/8,20 | 8,90/8,60 | 9,60/9,05 | 34,00/33,60 | -1,2% |
| **Ingreso D2C (30%)** | 3,20/3,10 | 3,40/3,55 | 3,80/3,90 | 4,20/4,35 | 14,60/14,90 | +2,1% |
| **Ingresos operativos netos** | 8,76/8,81 | 9,33/9,51 | 10,39/10,00 | 11,29/10,70 | 39,78/39,02 | \-1,9% |
| **Utilidad bruta operacional** | 4,31/4,29 | 4,58/4,67 | 5,16/4,60 | 5,64/4,87 | 19,70/18,43 | -6,4% |
| **EBITDA** | 2,11/1,78 | 2,25/1,83 | 2,60/1,16 | 2,89/1,00 | 9,85/5,77 | -41,4% |
| **Utilidad neta** | 1,27/1,04 | 1,36/1,05 | 1,58/0,57 | 1,75/0,45 | 5,97/3,11 | -47,9% |

*Valores en millones de USD. P = Presupuestado, R = Real. Variación % anual.*

### 3.2 Ingresos y margen por línea de producto

| **Línea** | **Partic. %** | **Presup. (M)** | **Real (M)** | **Var. (M)** | **Var. %** | **Margen bruto** | **Cuello principal** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **ErgoPro (sillas)** | 48,5% | 23,50 | 23,85 | +0,35 | +1,5% | 44,2% | Fletes y descartes comprimen margen |
| **SmartDesk (mesas)** | 27,5% | 13,20 | 12,65 | \-0,55 | \-4,2% | 38,5% | Retrasos en homologación de crédito |
| **Silence (cabinas)** | 18,0% | 8,60 | 8,10 | \-0,50 | \-5,8% | 52,0% | Ciclo largo (90 días) y logística |
| **Accesorios** | 6,0% | 2,70 | 2,80 | +0,10 | +3,7% | 61,0% | Conciliación de boletas manuales |
| **Total** | 100% | 48,00 | 47,40 | \-0,60 | \-1,3% | 43,8% | Desvío consolidado de USD 600 mil |

### 3.3 Métricas operativas y SLA

| **Métrica** | **Meta/Benchmark** | **Real** | **Desvío** | **Costo/impacto anual** | **Causa raíz** |
| --- | --- | --- | --- | --- | --- |
| **Cierre contable mensual** | 2 días | 7 días | +5 días | USD 180.000 | Conciliación manual 3 hojas + ERP |
| **Homologación de crédito B2B** | Máx. 4 h | 48 h | +44 h | USD 1.250.000 | Serasa manual (40 min/pedido) + correo gerente |
| **Devoluciones y fletes expresos** | 0,8% fact. | 2,8% | +2,0 p.p. | USD 960.000 | Transposición manual propuesta → expedición |
| **Divergencia en boletas** | <0,5% NF-e | 6,8% | +6,3 p.p. | USD 390.000 | Tabla de precios vs. ERP desactualizado |
| **Morosidad B2B >90 d** | 1,2% receta | 3,4% | +2,2 p.p. | USD 1.110.000 | Cobranza no automatizada |

### 3.4 Anomalías y cruces destacados

* EBITDA cae 41,4% pese a ingresos en meta: el problema es de margen/costos, no de ventas.

* Fletes de emergencia (+57,1%) son el mayor incremento de OPEX y se atribuyen a error en transposición manual de datos.

* Cancelaciones/devoluciones (+245%) son el mayor factor de retrabajo y se vinculan a divergencia de tabla de precios vs. ERP.

* Morosidad B2B (3,4% vs. 1,2%) impacta caja y se atribuye a cobranza manual.

* SmartDesk (-4,2%) y Silence (-5,8%) son las líneas más afectadas por procesos (crédito y ciclo largo).

* ErgoPro (+1,5%) vende bien pero con margen comprimido por fletes/descartes.

## 4. Problemas de negocio y de control interno detectados

| **ID** | **Problema / control interno** | **Impacto operativo-financiero** |
| --- | --- | --- |
| **P1** | Entrada no estandarizada: propuestas por correo sin validación previa (stock, crédito, CNPJ/IE); >40 correos en pico. | Retrabajo propagado a etapas 2, 3 y 5; ~20% del ciclo. |
| **P2** | Conciliación manual y fuentes no sincronizadas: triple consulta (ERP + Serasa + Excel); copia manual de datos. | 40 min/propuesta; errores de digitación; ~14% del ciclo. |
| **P3** | Ausencia de reglas de crédito: todo pedido requiere aprobación gerencial, sin umbral por monto/score/historial. | Aprobaciones innecesarias; saturación del aprobador. |
| **P4** | Centralización de la decisión: gerente único aprobador, sin delegación ni suplentes; 24-48 h de espera. | Cuello de botella principal ≈ 40% del ciclo. |
| **P5** | Facturación manual: digitación manual del espejo de NF; errores en códigos/IE; CIF/FOB no verificado. | NF rechazadas/corregidas; camión no liberado; ~14% del ciclo. |
| **P6** | Cobranza no automatizada: recordatorios manuales por correo; regla no definida. | Morosidad 3,4% vs. 1,2%; USD 1,11 M en PDD. |
| **P7** | Falta de medición en tiempo real: sin SLA por etapa ni dashboard; visibilidad solo al cierre de mes. | Retrasos descubiertos tarde; gestión reactiva. |

### 4.1 Controles propuestos (actual vs. propuesto)

| **Control actual** | **Control propuesto** | **Beneficio** |
| --- | --- | --- |
| **Validación manual de CNPJ/IE** | Validación automática (R1-R2) + poka-yoke | Elimina errores de digitación |
| **Consulta manual a Serasa** | Consulta automatizada/asistida + RAG | Reduce 40 min a ≤5 min |
| **Aprobación gerencial para todo** | Motor de reglas + matriz de alzada | Auto-aprobación ≥50-60% |
| **Facturación manual de NF** | Generación automática desde datos validados | FPY ≥98% |
| **Cobranza manual** | Recordatorios automatizados + dashboard | Morosidad ≤1,2% |
| **Sin medición de SLA** | Dashboard de SLA por etapa en tiempo real | Visibilidad inmediata |

## 5. Priorización y recomendaciones sugeridas

Iniciativas derivadas del TO-BE y la matriz Esfuerzo × Impacto, ordenadas por prioridad lógica. Las métricas de éxito se marcan como supuesto de diseño (sin costos reales en el kit).

| **ID** | **Iniciativa** | **Esfuerzo** | **Impacto** | **Prioridad** |
| --- | --- | --- | --- | --- |
| **I1** | Estandarizar captura de propuesta (formulario + validaciones) | Medio | Alto | 1 - Quick win |
| **I4** | Motor de reglas de crédito + matriz de alzada | Medio | Alto | 2 - Quick win |
| **I9** | Detección de anomalías en datos (IA) | Bajo-Medio | Medio | 3 |
| **I6** | Automatización de facturación (NF) | Medio | Alto | 4 |
| **I2** | Repositorio único de datos maestros | Alto | Alto | 5 - Fundacional |
| **I3** | Integración/automatización de consulta de crédito | Medio-Alto | Alto | 6 - Fundacional |
| **I5** | Agente IA (RAG) para clasificación/priorización | Medio | Medio-Alto | 7 |
| **I7** | Integración con CD Joinville (CIF/FOB) | Medio-Alto | Medio | 8 |
| **I8** | Dashboard de SLA/BI (visibilidad) | Medio | Medio-Alto | 9 |
| **I10** | Capacitación y gestión del cambio | Medio | Medio | 10 - Continuo |

*Secuencia recomendada: I1 + I4 (quick wins), I9, I2 (fundacional), I3 + I5, I6 + I7, I8, I10 (continuo).*

### Recomendaciones clave

* Estandarizar la entrada (formulario + validaciones R1-R9) para eliminar la propagación de retrabajo.

* Implementar motor de reglas de crédito y matriz de alzada (auto-aprobación para casos de bajo riesgo).

* Migrar hojas locales a un repositorio único de datos maestros (clientes, catálogo, precios, límites).

* Automatizar la facturación (NF) a partir de datos validados y la transmisión al CD con validación CIF/FOB.

* Implementar dashboard de SLA por etapa y cierre contable en tiempo real.

* Desplegar detección de anomalías y BI para visibilidad financiera.

* Gestionar el cambio (comunicación, capacitación por rol, piloto en SmartDesk) y la gobernanza (comité, política de IA, auditoría).

## 6. Contexto de gobernanza y protección de datos

El análisis de datos y procesos se realiza sobre la base simulada de Taranis Black (contexto brasileño: CNPJ, Serasa, ICMS, CD Joinville/SC), manteniendo intactas las cifras y referencias del kit. La gobernanza y protección de datos se plantean desde México bajo la LFPDPPP, con nota de contexto sobre la LGPD (Brasil) y validación con el área legal.

## 6. Estado de datos

### 6.1 Limitaciones y datos faltantes

* Datos agregados por trimestre; sin series por pedido ni por etapa (SLA real requiere time-study).

* Baselines del diagnóstico AS-IS son estimaciones, no validados contra datos reales.

* Sin diccionario de datos ni fecha de corte documentada en el kit.

* ERP legado sin API; viabilidad de integración a validar (RPA o migración).

* Contexto brasileño (CNPJ, Serasa, ICMS) con cifras en USD; estudiante en México (marco legal a definir).

* Modelo/proveedor de IA no verificado en archivos (declarado: opencode/beam-free).

* Costos de implementación y ROI neto no disponibles (marcados como supuesto de diseño).

* Dim_Clientes sin base de clientes en el kit (solo estructura).

### 6.2 Tablas de datos verificados

Resumen de metricas operativas verificadas en 05 (detalle completo en el archivo Excel generado).

| Metrica | Meta | Real | Desvio | Costo/impacto anual |
| --- | --- | --- | --- | --- |
| Cierre contable mensual | 2 dias | 7 dias | +5 dias | USD 180.000 |
| Homologacion de credito B2B | Max. 4 h | 48 h | +44 h | USD 1.250.000 |
| Devoluciones y fletes expresos | 0,8% | 2,8% | +2,0 p.p. | USD 960.000 |
| Divergencia en boletas | <0,5% | 6,8% | +6,3 p.p. | USD 390.000 |
| Morosidad B2B >90 d | 1,2% | 3,4% | +2,2 p.p. | USD 1.110.000 |

Trazabilidad: prompts y decisiones registrados en `docs_agente/del_agente/historial_prompts.md`. Declaracion de entorno y modelo (Beam Free) en `docs_agente/del_agente/00_entorno_y_configuracion.md`.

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
| **DANFE** | Documento Auxiliar da Nota Fiscal Eletrônica. |
