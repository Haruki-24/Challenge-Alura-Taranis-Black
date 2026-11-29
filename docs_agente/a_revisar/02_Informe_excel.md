# **TARANIS BLACK**

## **Informe de Evaluación del Excel Actual vs. Propuesta de Nuevo Excel — *Ruta 4 (Finanzas y Operaciones)***

**Organización:** *Alura Latam*

**Proyecto:** *Challenge - ONE G11 | AI for Business*

**Auditor:** *Gonzalo Costela (<gonzalocostela@gmail.com>)*

**Fecha:** *27/11/2026*

## 1. Resumen ejecutivo

El archivo Excel actual del kit (05_Finanzas_Presupuesto_vs_Real.xlsx) es una planilla estática de referencia: no contiene fórmulas, validaciones ni controles. La propuesta implementada (Taranis_Black_Modelo_Gerencial.xlsx) convierte esos datos en un modelo dinámico y auditado con 7 pestañas consolidadas, separación de capas (staging/validado/conciliado/excepciones), validaciones R1-R9, controles de calidad de datos (DQ) y presentación ejecutiva con gráficos.

## 2. Metodología y alcance

Se inspeccionó el Excel actual mediante Python (openpyxl) para contar fórmulas, validaciones, formatos y estructura, y se contrastó con la propuesta documentada en docs_agente/del_agente/05_optimizacion_carga_y_presentacion.md y el archivo generado. Se aplicó el enfoque de auditoría y mejora de procesos (Hecho/Evidencia, Hallazgo, Recomendación).

| **Fuente** | **Uso** |
| --- | --- |
| **05_Finanzas_Presupuesto_vs_Real.xlsx** | Excel actual (3 hojas) inspeccionado (fórmulas, formatos, validaciones). |
| **01_Catalogo_de_productos_y_precios_Taranis_Black.pdf** | Dimensión de producto (precios, CIF/FOB, NR-17). |
| **docs_agente/del_agente/05_optimizacion_carga_y_presentacion.md** | Propuesta de carga, calidad y presentación. |
| **docs_challenge/entregables/Taranis_Black_Modelo_Gerencial.xlsx** | Propuesta implementada (7 pestañas). |
| **docs_agente/del_agente/01-04** | Diagnóstico, TO-BE, matriz, gobernanza. |

## 3. Diagnóstico del Excel actual (problemas técnicos y de control)

**Hallazgos verificados por inspección automatizada del archivo original:**

* Cero fórmulas: los 3 sheets no contienen ninguna fórmula (0). Las variaciones ($ y %) están tipadas como valores fijos.

* Sin validaciones de datos: no hay listas desplegables ni reglas de entrada (DataValidation = 0).

* Sin paneles inmovilizados (freeze panes = None) en ninguna hoja.

* Sin rangos combinados (merged cells = 0) y sin formato condicional.

* Formatos inconsistentes: Resultados e Ingresos por producto usan formato de moneda y porcentaje; Cuellos de botella usa solo formato General (costos sin formato de moneda).

* Sin gráficos nativos de Excel.

* Sin separación de capas (staging/validado/conciliado/excepciones): todo en una sola hoja de resultados.

* Riesgo de error humano: valores calculados manualmente (Var %) pueden desincronizarse si se altera un dato.

* Sin trazabilidad de origen ni documentación de reglas/criterios en el archivo.

* Sin controles de calidad de datos (DQ) ni monitoreo de excepciones.

### 3.1 Anexo - Inventario de la estructura actual

| **Hoja** | **Dimensiones** | **Fórmulas** | **Validaciones** | **Freeze panes** | **Formatos** |
| --- | --- | --- | --- | --- | --- |
| **Resultados_trimestrales** | A1:P24 | 0 | 0 | Ninguno | Moneda, % |
| **Ingresos_por_producto** | A1:H6 | 0 | 0 | Ninguno | Moneda, % |
| **Cuellos_de_botella_y_costos** | A1:F6 | 0 | 0 | Ninguno | General (sin moneda) |

*Los valores de variación (Var T1 %, etc.) y totales anuales están escritos como números fijos, no como fórmulas. Cualquier cambio en un dato no se propaga automáticamente.*

## 4. Propuesta del nuevo Excel a implementar

Arquitectura consolidada en 7 pestañas (Taranis_Black_Modelo_Gerencial.xlsx), con separación clara entre datos de entrada, catálogo maestro, cálculos dinámicos y salida ejecutiva.

| **Pestaña** | **Contenido** | **Características clave** |
| --- | --- | --- |
| **Resumen_Ejecutivo** | Panel de KPIs + gráfico | Fórmulas referenciando Finanzas_P&L y Base_Dados_Finanzas; semáforo. |
| **Finanzas_P&L** | DRE trimestral P vs R | Variaciones ($ y %) y totales por fórmula; formato condicional. |
| **Productos_y_Catalogo** | Ingresos/margen por línea + catálogo maestro | Fórmulas de variación; gráfico de margen; datos del catálogo 01. |
| **Carga_y_Excepciones** | Staging + Excepciones | Validaciones R1-R9 (listas), separación por capas, conteos dinámicos. |
| **Control_Calidad_DQ** | Monitoreo de calidad | Resumen dinámico referenciando Staging/Excepciones. |
| **Base_Dados_Finanzas** | Copia de referencia del kit 05 | Datos originales preservados para trazabilidad. |
| **Premisas_y_Auditoria** | Fuentes, reglas, criterios, limitaciones | Documentación de auditoría y trazabilidad. |

### 4.1 Características de control y calidad

* Cero valores hardcodeados en cálculos: totales, variaciones, márgenes, KPIs y conteos por fórmula (SUM, COUNT, IF, referencias cruzadas).

* Validaciones de datos en Excel (DataValidation) para condición de pago, CIF/FOB y status.

* Separación por capas: Staging -> Validado -> Conciliado -> Excepciones.

* Controles de calidad de datos (DQ) con umbrales: completitud >=95%, unicidad >=99%, consistencia >=98%, validez >=95%, oportunidad <=24 h, exactitud >=98%.

* Formato condicional tipo semáforo en variaciones (rojo si < -5%, verde si > +5%).

* Gráficos nativos de Excel en vistas Ejecutiva y Financiera.

* Paneles inmovilizados, anchos ajustados, formatos de moneda/porcentaje consistentes.

* Pestaña final de Premisas, Reglas y Auditoría documentando fuentes, R1-R9, criterios y limitaciones.

## 5. Contexto de gobernanza y protección de datos

El análisis del Excel actual y la propuesta de nuevo modelo se realizan sobre la base simulada de Taranis Black (contexto brasileño: CNPJ, Serasa, ICMS, CD Joinville/SC), manteniendo intactas las cifras y referencias del kit. La gobernanza y protección de datos se plantean desde México bajo la LFPDPPP, con nota de contexto sobre la LGPD (Brasil) y validación con el área legal.

## 5. Tabla comparativa: Actual vs. Propuesto

| **Área** | **Excel actual (05)** | **Nuevo Excel propuesto** |
| --- | --- | --- |
| **Estructura** | 3 hojas sueltas, sin consolidación | 7 pestañas consolidadas y ordenadas |
| **Fórmulas** | 0 (valores fijos/hardcodeados) | Dinámicas (SUM, COUNT, IF, referencias cruzadas) |
| **Variaciones ($ y %)** | Tipadas como números fijos | Calculadas por fórmula |
| **Validaciones** | Ninguna | DataValidation (listas R1-R9) |
| **Formato** | Inconsistente (Cuellos en General) | Moneda/porcentaje consistente |
| **Paneles inmovilizados** | No | Sí (freeze panes) |
| **Formato condicional** | No | Semáforo en variaciones |
| **Gráficos** | No | Barras nativas (ingresos, margen) |
| **Separación de capas** | No (todo en una hoja) | Staging/Validado/Conciliado/Excepciones |
| **Calidad de datos (DQ)** | No | Monitoreo con umbrales y alertas |
| **Trazabilidad** | No | Pestaña de Premisas/Reglas/Auditoría |
| **Riesgo de error humano** | Alto (valores manuales) | Bajo (fórmulas + validaciones) |

## 6. Beneficios clave para auditoría y toma de decisiones

* Trazabilidad y auditabilidad: todos los cálculos son fórmulas verificables; datos de origen preservados en Base\_Dados\_Finanzas.

* Reducción de error humano: validaciones R1-R9 y separación por capas evitan propagación de errores.

* Visibilidad en tiempo real: paneles ejecutivos y DQ permiten monitorear SLA y calidad de datos.

* Consistencia: formatos y criterios estandarizados (moneda, porcentaje, umbrales DQ).

* Escalabilidad: estructura lista para operar con datos transaccionales cuando se instrumenten.

* Gobernanza: documentación de fuentes, reglas y limitaciones en la pestaña final.

Trazabilidad: prompts y decisiones registrados en `docs_agente/del_agente/historial_prompts.md`. Declaración de entorno y modelo (Beam Free) en `docs_agente/del_agente/00_entorno_y_configuracion.md`.

## 7. Plan de transición y migración

Fases sugeridas para la migración del Excel actual al nuevo modelo:

| **Fase** | **Actividad** | **Entregable** |
| --- | --- | --- |
| **1. Preparación** | Inventario de datos actuales, definición de estructura objetivo | Modelo de datos (ER ligero) |
| **2. Migración** | Carga de datos históricos al nuevo modelo (staging -> validado -> conciliado) | Base_Dados_Finanzas poblada |
| **3. Validación** | Verificación de fórmulas, controles DQ, pruebas de integridad | Reporte de validación |
| **4. Capacitación** | Capacitación por rol sobre el nuevo modelo y sus fórmulas | Material de capacitación |
| **5. Go-Live** | Puesta en producción, monitoreo inicial, ajustes | Modelo en producción |

## 8. Limitaciones y próximos pasos

* El Excel actual no tiene datos transaccionales por pedido; el nuevo modelo está listo para operar cuando se instrumenten.

* Los umbrales DQ y la matriz de alzada son supuestos de diseño a validar con datos reales.

* El ERP legado sin API puede requerir RPA o migración (viabilidad a validar).

* Contexto brasileño con estudiante en México; marco legal a definir con área jurídica.

* Costos de implementación no disponibles en el kit.

*Próximos pasos sugeridos: validar el modelo con el equipo, definir la instrumentación de SLA (time-study), prototipar las vistas en BI y formalizar la política de gobernanza.*

## 9. Conclusiones

El Excel actual es una planilla estática de referencia con alto riesgo de error humano. La propuesta convierte los datos en un modelo dinámico y auditado, con fórmulas verificables, validaciones, controles de calidad y presentación ejecutiva. La migración requiere validación y capacitación, pero los beneficios en trazabilidad y reducción de errores son significativos.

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
