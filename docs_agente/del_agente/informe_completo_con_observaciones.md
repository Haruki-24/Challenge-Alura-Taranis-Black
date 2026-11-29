CHALLENGE ONE G11 — AI FOR BUSINESS

Informe ejecutivo — Taranis Black

## 📊  RUTA 4 — IA PARA FINANZAS Y OPERACIONES

## 📋  IDENTIFICACIÓN DEL ESTUDIANTE


| Nombre completo | Gonzalo Costela |
| --- | --- |
| Correo electrónico | gonzalocostela@gmail.com |
| Grupo / Cohorte | Grupo 11 |

Ruta de especialización elegida:
[ ]  Ruta 1 — IA para ventas y gestión comercial
[ ]  Ruta 2 — IA para marketing y contenidos
[ ]  Ruta 3 — IA para RR. HH. y People Analytics
[X ]  Ruta 4 — IA para finanzas y operaciones

## 🏢  TU CONTEXTO EN TARANIS BLACK — RUTA 4


| Público destinatario | Analistas financieros, controllers, gerentes de operaciones y analistas de procesos. |
| --- | --- |
| Problema por resolver | Toda la conciliación financiera se realiza copiando datos manualmente entre 3 hojas de cálculo y un ERP antiguo. Esto provoca un retraso de 5 días en el cierre mensual, errores de cobro y pedidos pendientes de aprobación. |

# Resumen ejecutivo

> **Observación de auditoría:** El resumen ejecutivo está completo y bien redactado. Verificar que las cifras coincidan con el diagnóstico (EBITDA -41,4%, fletes +57,1%, cancelaciones +245%, morosidad +152%).

Taranis Black procesa 180-220 pedidos corporativos/mes (70% de los ingresos, USD 33,6 M/ano) con un flujo B2B manual que genera un ciclo >5 dias utiles y +5 dias de retraso en el cierre contable.
El diagnostico identifica 7 problemas de control y proceso; el mayor cuello es la decision gerencial (~40% del ciclo).
El analisis financiero muestra EBITDA -41,4% (USD 9,85 M -> 5,77 M) por costos de proceso (fletes +57,1%, cancelaciones +245%, morosidad +152%).
Se propone un rediseño TO-BE en 5 etapas con motor de reglas, matriz de alzada, repositorio unico y dashboard SLA, priorizado por Esfuerzo x Impacto (I1-I10).
La gobernanza incluye politica de IA responsable, gestion de sesgo/LFPDPPP/LGPD y comite de auditoria.
Las iniciativas de IA (clasificacion de correos, automatizacion de planillas, agente RAG) se supervisan con Human-in-the-Loop.

## 🧭  PARTE 1 — BASE ESTRATÉGICA OBLIGATORIA (RUTA 0)
Todos los estudiantes deben completar esta sección.

## 💡  La Ruta 0 es la base del trabajo. Garantiza una visión ejecutiva antes de la especialización. Cada etapa dispone de hasta 2 páginas para su desarrollo.


| Etapa 1 — AI Canvas e identificación de oportunidades | ✅ OBLIGATORIA |
| --- | --- |
| Casos de uso (mín. 3) | Caso 1: Estandarizar correos, clasificar correos entrantes para extraer datos claves. /  / Caso 2: Automatización del flujo para completar planillas y así reducir errores y tiempos en rellenos de plantillas /  / Caso 3: Implementar un agente para clasificar,  pre-evaluar bajo reglas definidas y priorizar solicitudes para el gerente, agilizando el cuello de botella de aprobación. |
| Clasificación por tipo de IA | Caso 1: IA Generativa para interpretar texto de correos y estructurar campos o redactar respuestas sobre plantilla. /  / Caso 2: IA tradicional para automatización de flujos mover y rellenar datos estructurados en tablas con IA Generativa para redactar o resumir algún texto libre dentro del flujo.  /  / Caso 3: IA Generativa (RAG) para consultar políticas, clasificar o resumir casos, junto con IA Tradicional con reglas de negocio para aplicar prioridades definidas. |
| Supervisión humana | ¿Qué iniciativas requieren supervisión humana (Human-in-the-Loop)? ¿Por qué? /  / Falta de datos, correo fuera de formato o consultas del vendedor derivadas por el RAG: requieren intervención humana para solicitar aclaraciones, completar información faltante o resolver excepciones que el flujo automático no puede cerrar solo. /  / Consulta manual al buró de crédito: al tratarse de un portal externo sin flujo directo automatizado, se requiere participación humana para realizar la consulta y validar las aprobaciones correspondientes. /  / Validaciones sobre registros críticos o respuestas externas: se exige revisión humana cuando existan discrepancias o datos incompletos en las tablas, evitando errores de cobro, registros inconsistentes o envíos incorrectos hacia afuera. |

> **Observación de auditoría:** Los 3 casos de uso están bien definidos. Considerar agregar métricas de éxito por caso.


| Etapa 2 — Priorización basada en datos y gestión del cambio | ✅ OBLIGATORIA |
| --- | --- |
| Matriz Esfuerzo × Impacto | Matriz Esfuerzo x Impacto (10 iniciativas): / I1 - Estandarizar captura de propuesta: Esfuerzo Medio, Impacto Alto (Quick win). / I4 - Motor de reglas + matriz de alzada: Esfuerzo Medio, Impacto Alto (Quick win). / I9 - Deteccion de anomalias (IA): Esfuerzo Bajo-Medio, Impacto Medio. / I6 - Automatizacion de facturacion (NF): Esfuerzo Medio, Impacto Alto. / I2 - Repositorio unico de datos maestros: Esfuerzo Alto, Impacto Alto (Fundacional). / I3 - Integracion consulta de credito: Esfuerzo Medio-Alto, Impacto Alto (Fundacional). / I5 - Agente IA (RAG) clasificacion/priorizacion: Esfuerzo Medio, Impacto Medio-Alto. / I7 - Integracion CD Joinville (CIF/FOB): Esfuerzo Medio-Alto, Impacto Medio. / I8 - Dashboard SLA/BI: Esfuerzo Medio, Impacto Medio-Alto. / I10 - Capacitacion y gestion del cambio: Esfuerzo Medio, Impacto Medio (Continuo). / Secuencia recomendada: I1+I4, I9, I2, I3+I5, I6+I7, I8, I10. |
| Métricas de éxito | Metricas de exito (supuesto de diseño): / I1+I4 (entrada+reglas): completitud >=95%, auto-aprobacion >=50-60%; 35-70 h/mes; hasta USD 1,25 M/ano (cancelaciones). / I3 (credito): tiempo medio <=20 min; ~110-130 h/mes; liberacion de capacidad. / I6+I7 (facturacion/expedicion): FPY NF >=98%, divergencia CIF/FOB <=2%; 15-40 h/mes; hasta USD 0,96 M (fletes) + 0,73 M (devoluciones). / I2+I8 (datos+visibilidad): divergencia <=2%, SLA >=90%; 15-30 h/mes; hasta USD 1,11 M (morosidad). / Transversales: lead time <=24 h, cierre <=2 dias, fletes 0,8%, morosidad <=1,2%, recuperacion de EBITDA. |
| Plan de gestión del cambio | Medidas para reducir la resistencia al cambio: / - Comunicacion del impacto en EBITDA/margen y beneficios por rol; involucrar a vendedores, asistentes, gerencia y CD. / - Capacitacion por rol sobre el nuevo formulario, reglas de credito y uso del dashboard; acompanamiento en los primeros ciclos. / - Piloto en una linea de producto (ej. SmartDesk) antes de escalar. / - Resistencia esperada: centralizacion de aprobaciones; mitigar con transparencia del motor de reglas y visibilidad. / - Medicion de adopcion: % de propuestas por formulario, % de auto-aprobaciones, uso del dashboard (meta >=80%). |

> **Observación de auditoría:** La matriz y métricas están completas. Verificar que las horas ahorradas sean consistentes con los KPIs.


| Etapa 3 — Política de gobernanza, ética y cumplimiento | ✅ OBLIGATORIA |
| --- | --- |
| Política de IA responsable | Politica de IA responsable (permite / prohibe): / Se permite: clasificacion/extraccion de datos de correos (IA generativa); automatizacion de flujos (IA tradicional) y resumenes; agente RAG para politicas de credito; motor de reglas para auto-aprobacion; deteccion de anomalias; generacion automatica de NF; dashboards SLA/BI. / Se prohibe: decisiones de credito de alto riesgo sin supervision humana; uso de datos personales sin base legal; modificacion automatica de limites sin aprobacion; envio automatico a terceros no autorizados; uso de IA para discriminar; eliminacion/alteracion de logs sin auditoria. / Supervision humana (Human-in-the-Loop): correos fuera de formato o datos faltantes; consulta manual al buro (Serasa); discrepancias en registros criticos; excepciones al motor de reglas. |
| Riesgos y protección de datos | Riesgos de sesgo: historico en reglas de credito (revisar umbrales periodicamente), clasificacion de correos (Human-in-the-Loop), por linea de producto (revisar metricas por linea). / Riesgos de incumplimiento (LFPDPPP - Mexico como marco principal solicitado; LGPD - Brasil por contexto simulado): finalidad, aviso de privacidad, derechos ARCO, seguridad, transferencias, retencion. / Mitigacion: minimizacion de datos, acceso por rol, cifrado, auditoria de accesos, comite de gobernanza, revision periodica de reglas. / Transferencia internacional: documentar base legal (consentimiento, contrato, interes legitimo) si se tratan datos brasilenos. |
| Comité y auditoría | Comite de gobernanza: Gerente Financiero (presidencia), responsable de datos/procesos, representante comercial, representante de operaciones (CD), asesor legal (consultivo). / Frecuencia: reuniones mensuales (metricas, excepciones, incidentes) y trimestrales (reglas y umbrales). / Auditoria: revision periodica de logs de decisiones (auto-aprobaciones, alzadas, excepciones), calidad de datos y cumplimiento de la politica de IA. / Trazabilidad: registro de prompts, reglas y cambios (alineado con docs_agente/historial_prompts.md). |

> **Observación de auditoría:** La política de IA es completa. Verificar que se mencione la validación con el área legal (LFPDPPP/LGPD).

## 📊  PARTE 2 — ESPECIALIZACIÓN: IA PARA FINANZAS Y OPERACIONES
Completa las siguientes etapas de tu ruta.


| Etapa 1 — Mapeo Lean y diagnóstico de cuellos de botella (SIPOC e Ishikawa) | ✅ OBLIGATORIA |
| --- | --- |
| Matriz SIPOC | Matriz SIPOC del flujo "Aprobacion de pedidos, facturacion y despacho": / Proveedores: consultores B2B/SDRs, asistentes financieros, Gerente Financiero, buro (Serasa), facturacion/contabilidad, CD Joinville/transportadoras. / Entradas: propuesta comercial firmada (PDF), datos cadastrales (CNPJ, IE, direccion), buro (score/protestas), autorizacion por correo, tabla de fletes/rutas. / Proceso: 5 pasos (envio de propuesta, revision/consulta buro, solicitud de aprobacion, espera de decision, facturacion y envio al CD). / Salidas: orden de venta registrada, dictamen de credito, autorizacion formal, DANFE/XML y boletas 30/60/90, picking list y minuta de embarque. / Clientes: clientes corporativos (compradores B2B), CD Joinville y transportadoras. |
| Diagrama de Ishikawa | Diagrama de Ishikawa (6M) - causas de fondo de los retrasos: / 1. Metodo: sin POP documentado; flujo por correo informal; sin matriz de alzada; reglas CIF/FOB no verificadas. / 2. Maquina: ERP legado sin API; sin OCR/IA para PDF; 3 hojas locales no sincronizadas. / 3. Mano de obra: equipo sobrecargado con digitacion; burnout en cierres; centralizacion de aprobaciones. / 4. Material: propuestas con campos incompletos; divergencia de codigos; falta de comprobante de direccion. / 5. Medicion: sin SLA por etapa en tiempo real; visibilidad solo al cierre de mes. / 6. Medio ambiente: distancia/friccion SP-Joinville/SC; cultura reactiva de "apagar incendios". |
| Las 3 causas principales | Las 3 causas que mas contribuyen a los retrasos y a la repeticion de tareas: / 1. Centralizacion de la decision gerencial sin reglas (Etapa 4) - ~40% del ciclo. / 2. Entrada no estandarizada (Etapa 1) - ~20% del ciclo y fuente de propagacion del retrabajo. / 3. Conciliacion manual y fuentes no sincronizadas (Etapa 2) - ~14% del ciclo. |
| Intervención prioritaria recomendada | Intervencion prioritaria recomendada: Etapas 1, 3 y 4 (estandarizar la entrada, implementar motor de reglas y matriz de alzada). / Justificacion: mayor palanca de impacto y menor dependencia externa (inventario, buro, CD). La tecnologia e IA son habilitadores, no el punto de partida. |

> **Observación de auditoría:** SIPOC, Ishikawa (6M), 3 causas principales e intervención prioritaria están bien documentados. Considerar incluir el diagrama de Ishikawa como imagen.


| Etapa 2 — Panel inteligente y análisis predictivo con Claude | 🔓 OPCIONAL |
| --- | --- |
| Prompts para procesar la hoja de cálculo financiera | Prompts utilizados para procesar la hoja de calculo financiera (Claude / IA): / - Caso 1: "Estandariza y clasifica los correos entrantes, extrae campos clave (CNPJ, IE, cantidad, valor, condiciones, CIF/FOB) y estructura en tabla." / - Caso 2: "Automatiza el flujo para completar planillas, validando codigos de producto contra el catalogo y reduciendo errores de digitacion." / - Caso 3: "Clasifica, pre-evalua bajo reglas definidas y prioriza solicitudes para el gerente, generando un resumen con score, monto y condicion." / - Prompts para limpiar/analizar datos: deteccion de anomalias en costos e ingresos, variaciones presupuesto vs. real, proyeccion del proximo trimestre. |
| Panel o informe generado | Panel o informe generado (prototipo / Live Artifact): / - Vista Ejecutiva: KPI cards (lead time, cierre contable, EBITDA, morosidad, fletes) con semaforo. / - Vista Financiera: P&L trimestral, variaciones, margen por linea de producto. / - Vista Operativa: SLA por etapa, pipeline de pedidos, fletes %, divergencia CIF/FOB. / - Vista de Calidad de Datos (DQ): completitud, unicidad, consistencia, validez, oportunidad, exactitud. / - Vista de Auditoria y Trazabilidad: historial de prompts, cambios de reglas, logs de decisiones. / Prototipo implementado en la plantilla Excel consolidada (7 pestañas) con formulas dinamicas y graficos nativos. |
| Anomalías identificadas | Anomalias identificadas por la IA en costos e ingresos: / - Fletes y logistica +57,1% sobre presupuesto (USD 3,74 M vs. 2,38 M). / - Cancelaciones/devoluciones +245% (USD 0,73 M vs. 0,21 M). / - Provisión por morosidad +152% (USD 1,11 M vs. 0,44 M). / - Divergencia en boletas 6,8% vs. meta <0,5%. / - SmartDesk -4,2% y Silence -5,8% (lineas mas afectadas por credito y ciclo largo). / - ErgoPro +1,5% con margen comprimido por fletes/descartes. / - EBITDA -41,4% pese a ingresos en meta (problema de margen/costos, no de ventas). |
| Proyección para el próximo trimestre | Proyeccion para el proximo trimestre (escenario base, valores en USD): / - Ingresos B2B en meta (~USD 8,5-9,0 M/trimestre) con crecimiento moderado. / - Reduccion de fletes de 2,8% a 0,8% de la facturacion (meta) mediante validacion CIF/FOB y automatizacion. / - Reduccion de morosidad de 3,4% a <=1,2% mediante cobranza automatizada. / - Recuperacion progresiva del EBITDA (meta: volver a ~USD 2,0-2,5 M/trimestre). / Supuestos: implementacion de las iniciativas I1, I4 e I6 en el primer trimestre; sin cambios en el ERP legado; dependencias externas (Serasa, CD) se mantienen. |

> **Observación de auditoría:** Sección opcional completa. Considerar agregar capturas del panel (Live Artifact).

## 📎  ANEXO DE EVIDENCIAS
Enumera todos los entregables que creaste durante el desafío.

> **Observación de auditoría:** La tabla de evidencias tiene 13+ filas con entregables. Verificar que los enlaces sean públicos y accesibles.

## 💡  Completa una fila por cada entregable (prompts, Gems, paneles, guías, análisis, etc.). La persona que evalúe tu trabajo debe poder acceder al enlace.


| Entregable | Descripción | Enlace | Captura de pantalla | Nota de uso |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
| Declaracion de entorno | docs_agente/00_entorno_y_configuracion.md | Entorno y configuracion | Declaracion de herramienta, modelo, venv | Configuracion inicial |
| Diagnostico inicial | docs_agente/01_diagnostico_inicial_datos_y_flujo.md | Analisis de datos y flujo | Diagnostico AS-IS + analisis de datos | Etapa 1 Ruta 4 |
| Plan TO-BE | docs_agente/02_plan_to_be.md | Diseno de proceso | Rediseño TO-BE (5 etapas) | Etapa 1 Ruta 4 |
| Matriz Esfuerzo x Impacto | docs_agente/03_matriz_esfuerzo_impacto_y_metricas.md | Priorizacion | Matriz y metricas de exito | Ruta 0 Etapa 2 |
| Gobernanza y etica | docs_agente/04_gobernanza_etica_cumplimiento.md | Gobernanza | Politica de IA, riesgos, comite | Ruta 0 Etapa 3 |
| Optimizacion carga/presentacion | docs_agente/05_optimizacion_carga_y_presentacion.md | Datos y presentacion | Modelo de datos, DQ, vistas | Etapa 1 Ruta 4 |
| Plantilla Excel gerencial | docs_challenge/entregables/Taranis_Black_Modelo_Gerencial.xlsx | Plantilla auditada | 7 pestañas, formulas dinamicas | Etapa 1 Ruta 4 |
| Informe analisis de datos (PDF) | docs_challenge/entregables/06_informe_analise_dados_problemas_negocio.pdf | Informe PDF | Analisis de datos y problemas | Etapa 1 Ruta 4 |
| Informe Excel actual vs propuesto (PDF) | docs_challenge/entregables/07_informe_excel_atual_vs_proposto.pdf | Informe PDF | Evaluacion de Excel | Etapa 1 Ruta 4 |
| Informe auditoria final (PDF) | docs_challenge/entregables/08_informe_auditoria_final.pdf | Informe PDF | Auditoria final consolidada | Entrega final |
| Historial de prompts | docs_agente/historial_prompts.md | Trazabilidad | Registro acumulativo de prompts | Trazabilidad |
| Diagnostico AS-IS base | docs_challenge/entregables/Auditoria de proceso Taranis.docx | Diagnostico base | Diagnostico AS-IS (v1.0) | Etapa 1 Ruta 4 |
| AI Canvas | docs_challenge/entregables/canvas_ai_tarantis_black.pdf | Canvas de IA | Problema, soluciones, indicadores | Ruta 0 Etapa 1 |

## 🎬  VIDEO DE DEMOSTRACIÓN
Opcional. Puedes usar este campo para complementar tu entrega.

> **Observación de auditoría:** Enlace pendiente de generar por el usuario (opcional).

## 💡  Formatos aceptados: YouTube (no listado), Loom o Google Drive. Duración máxima de 5 minutos.


| Enlace del video |  |
| --- | --- |

## 📤  CÓMO ENTREGAR


| 1 | Comprueba que el documento esté compartido con la opción «Cualquier persona con el enlace» y el permiso de lectura. |
| --- | --- |
| 2 | Copia el enlace de este documento de Google Docs. |
| 3 | Entra en la plataforma de Alura, abre la actividad del desafío y pega el enlace en el campo de entrega. |
| 4 | Solo se acepta el enlace de Google Docs. Evita enviar archivos PDF, Word o imágenes por separado. |


## Diagrama de flujo completo (Mermaid)

```mermaid
flowchart TD
    A[Correo / Propuesta] --> B[IMAP Trigger / Webhook]
    B --> C[Extract Text / OCR]
    C --> D[LLM: Extraer campos JSON]
    D --> E{Validar R1-R9}
    E -->|Valido| F[HTTP: Agente RAG]
    E -->|Invalido| G[Formatar Excepcion]
    F --> H[LLM: Generar correo estandarizado]
    H --> I[Enviar Email al asistente]
    I --> J[Registrar en Staging]
    G --> K[Notificar vendedor]
    K --> L[Registrar en Excepciones]
    J --> M[Dashboard / Presentacion]
    L --> M
    style A fill:#1F3864,color:#fff
    style M fill:#548235,color:#fff
```

> Diagrama 1: Flujo completo de automatización (ingesta → triaje → RAG → estandarización → excepciones → Staging).


# Observaciones de auditoría (consolidadas)

## 8.1 Qué modificar (correcciones detectadas)
- **Términos en portugués:** Reemplazar "inadimplencia" → "morosidad", "boletos" → "boletas", "reentregas" → "devoluciones" (ya corregido en `a_revisar/`, verificar que el .docx refleje los cambios).
- **Mojibake:** Verificar que no haya caracteres de reemplazo (?) en el texto extraído.
- **Rutas de trazabilidad:** Actualizar referencias de `docs_agente/` a `docs_agente/del_agente/` donde corresponda.
- **Contexto de gobernanza:** Asegurar que la nota de LFPDPPP (México) / LGPD (Brasil) esté presente en la sección de gobernanza.
- **Consistencia de cifras:** Verificar que EBITDA (-41,4%), fletes (+57,1%), cancelaciones (+245%), morosidad (+152%) sean consistentes en todas las secciones.
- **Baselines:** Distinguir claramente entre datos verificados del kit, estimaciones AS-IS y metas TO-BE.

## 8.2 Qué agregar (contenidos sugeridos)
- **Sección de "Controles propuestos (actual vs. propuesto)"** en la Etapa 1 de Ruta 4 (ya en 06, verificar que esté en el .docx).
- **Plan de transición/migración** en la Etapa 2 de Ruta 4 (ya en 07, verificar).
- **Hallazgos transversales** en el informe final (ya en 08, verificar).
- **Requisitos de infraestructura y costos** en el informe de integración (ya en 09, verificar).
- **Glosario de términos técnicos** (ya presente, verificar completitud).
- **Diagrama de flujo Mermaid** (ya en 03, verificar que se incluya en el .md final).

## 8.3 Qué faltantes hay (datos no disponibles, validaciones pendientes)
- **Datos transaccionales por pedido:** no disponibles en el kit; SLA por etapa requiere instrumentación (time-study).
- **Diccionario de datos y fecha de corte:** no documentados en el kit.
- **ERP legado sin API:** viabilidad de integración a validar (RPA o migración).
- **Costos de implementación y ROI neto:** no disponibles (marcados como supuesto de diseño).
- **Dim_Clientes:** sin base de clientes en el kit (solo estructura).
- **Baselines del diagnóstico AS-IS:** estimaciones no validadas contra datos reales.
- **Video de demostración:** opcional, a cargo del usuario.


# Datos del repositorio GitHub

- **URL del repositorio:** https://github.com/Haruki-24/Challenge-Alura-Taranis-Black.git
- **Rama principal:** main
- **Último commit:** be0107fa846a5c19c0dba4a53bc1fc21ce036a5e Reorganizacion de carpetas docs_agente (del_agente, borradores, a_revisar)

**Estructura de archivos clave:**

```
docs_agente/
├── del_agente/          # Documentos base (00-05), entorno, historial
├── a_revisar/           # Informes revisados (01-05)
├── borradores/          # Informes finales (.docx, .pdf)
├── dashboard/           # Dashboard Streamlit
├── herramientas_ia/     # Herramientas IA (n8n, RAG, triaje, simulador)
docs_challenge/
├── taranis_black/       # Kit de datos (01-06)
├── entregables/         # Entregables finales (PDFs, Excel)
└── Guia_oficial_informe_ES.pdf
```

**Instrucción para el evaluador:** Clonar el repositorio con `git clone https://github.com/Haruki-24/Challenge-Alura-Taranis-Black.git` y acceder a la carpeta `docs_agente/` para la documentación y `docs_challenge/entregables/` para los entregables finales.


# Enlace de Google Drive

**Instrucción (según guía oficial):** Compartir el documento de Google Docs con la opción "Cualquier persona con el enlace" y permiso de lectura (Lector).

**Lista de verificación antes de enviar:**
- [ ] Documento compartido con "Cualquier persona con el enlace" (Lector).
- [ ] Enlace probado en ventana incógnita (sin pedir inicio de sesión).
- [ ] Enlace pegado en la plataforma de Alura.

**Enlace de Google Drive:**

> [PEGAR ENLACE DE GOOGLE DRIVE AQUÍ]
