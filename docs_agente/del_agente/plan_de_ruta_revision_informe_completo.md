# Plan de Ruta — Revisión de `Informe_Ruta_4_finanzas_COMPLETO.docx`

**Proyecto / Caso:** Challenge Taranis Black — Ruta 4 (Finanzas y Operaciones).  
**Archivo fuente:** `docs_agente/borradores/Informe_Ruta_4_finanzas_COMPLETO.docx`  
**Archivo de salida (futuro):** `docs_agente/del_agente/informe_completo_con_observaciones.md`  
**Fecha:** 2026-11-28  
**Estado:** Plan de Ruta — pendiente de revisión/edición del usuario antes de ejecutar.

---

## 1. Propósito

Generar un documento Markdown que contenga **íntegramente** el contenido del informe oficial (`Informe_Ruta_4_finanzas_COMPLETO.docx`) junto con **observaciones de auditoría** (qué modificar, qué agregar, qué faltantes existen), incluyendo una sección con los datos del repositorio en GitHub y el enlace de Google Drive.

El documento resultante servirá como base para la revisión final antes de la entrega oficial en la plataforma Alura.

## 2. Extracción íntegra del `.docx`

### 2.1 Método

Se utilizará `python-docx` (disponible en `.venv`) para leer el documento en orden de aparición (párrafos y tablas intercalados), preservando:

- Encabezados (Heading 1, Heading 2).
- Párrafos de texto.
- Tablas (con sus filas y columnas).
- Listas (bullets y numeradas).

### 2.2 Estructura del documento fuente (detectada)

El `.docx` contiene:

- **Portada / identificación:** nombre, correo, grupo, ruta elegida, contexto (público destinatario, problema por resolver).
- **Resumen ejecutivo:** tabla de 1 celda con el resumen (ya completado).
- **Parte 1 — Base estratégica (Ruta 0):**
  - Etapa 1 — AI Canvas e identificación de oportunidades (completada: 3 casos de uso, clasificación por tipo de IA, supervisión humana).
  - Etapa 2 — Priorización basada en datos y gestión del cambio (completada: matriz Esfuerzo×Impacto, métricas de éxito, plan de gestión del cambio).
  - Etapa 3 — Política de gobernanza, ética y cumplimiento (completada: política de IA, riesgos y protección de datos, comité y auditoría).
- **Parte 2 — Especialización: IA para Finanzas y Operaciones:**
  - Etapa 1 — Mapeo Lean y diagnóstico de cuellos de botella (SIPOC, Ishikawa, 3 causas principales, intervención prioritaria).
  - Etapa 2 — Panel inteligente y análisis predictivo (prompts, panel/informe, anomalías, proyección).
- **Anexo de evidencias:** tabla con 13+ entregables (entregable, descripción, enlace, captura, nota de uso).
- **Video de demostración:** enlace (opcional, a cargo del usuario).
- **Cómo entregar:** instrucciones de la guía oficial.

### 2.3 Formato de extracción en el `.md` final

Cada sección se transcribirá con:

- Encabezados Markdown (`#`, `##`, `###`).
- Tablas en formato Markdown (pipes).
- Listas con bullets (`-`).
- Código Mermaid en bloque ```mermaid (para el diagrama de flujo).
- Notas de auditoría insertadas como blockquotes (`> **Observación:** ...`) o secciones separadas.

## 3. Estructura del documento final (`.md`)

El archivo `informe_completo_con_observaciones.md` tendrá la siguiente estructura:

1. **Portada / identificación** (extraída del .docx).
2. **Resumen ejecutivo** (extraído + observaciones).
3. **Parte 1 — Base estratégica (Ruta 0)** (extraída + observaciones por etapa).
4. **Parte 2 — Especialización (Ruta 4)** (extraída + observaciones por etapa).
5. **Anexo de evidencias** (extraído + observaciones).
6. **Video de demostración** (placeholder para el usuario).
7. **Cómo entregar** (instrucciones de la guía).
8. **Observaciones de auditoría (consolidadas)** — sección final con:
   - **8.1 Qué modificar** (correcciones detectadas).
   - **8.2 Qué agregar** (contenidos faltantes sugeridos).
   - **8.3 Qué faltantes hay** (datos no disponibles, validaciones pendientes).
9. **Datos del repositorio GitHub** — sección con URL del repo, último commit, archivos clave y estructura.
10. **Enlace de Google Drive** — sección con instrucciones y placeholder para el enlace público.

## 4. Observaciones de auditoría (marco)

### 4.1 Qué modificar (correcciones detectadas)

- **Términos en portugués:** Reemplazar "inadimplencia" → "morosidad", "boletos" → "boletas", "reentregas" → "devoluciones" (ya corregido en `a_revisar/`, verificar que el .docx refleje los cambios).
- **Mojibake:** Verificar que no haya caracteres de reemplazo (�) en el texto extraído.
- **Rutas de trazabilidad:** Actualizar referencias de `docs_agente/` a `docs_agente/del_agente/` donde corresponda.
- **Contexto de gobernanza:** Asegurar que la nota de LFPDPPP (México) / LGPD (Brasil) esté presente en la sección de gobernanza.
- **Consistencia de cifras:** Verificar que EBITDA (-41,4%), fletes (+57,1%), cancelaciones (+245%), morosidad (+152%) sean consistentes en todas las secciones.
- **Baselines:** Distinguir claramente entre datos verificados del kit, estimaciones AS-IS y metas TO-BE.

### 4.2 Qué agregar (contenidos sugeridos)

- **Sección de "Controles propuestos (actual vs. propuesto)"** en la Etapa 1 de Ruta 4 (ya en 06, verificar que esté en el .docx).
- **Plan de transición/migración** en la Etapa 2 de Ruta 4 (ya en 07, verificar).
- **Hallazgos transversales** en el informe final (ya en 08, verificar).
- **Requisitos de infraestructura y costos** en el informe de integración (ya en 09, verificar).
- **Glosario de términos técnicos** (ya presente, verificar completitud).
- **Diagrama de flujo Mermaid** (ya en 03, verificar que se incluya en el .md final).

### 4.3 Qué faltantes hay (datos no disponibles, validaciones pendientes)

- **Datos transaccionales por pedido:** no disponibles en el kit; SLA por etapa requiere instrumentación (time-study).
- **Diccionario de datos y fecha de corte:** no documentados en el kit.
- **ERP legado sin API:** viabilidad de integración a validar (RPA o migración).
- **Costos de implementación y ROI neto:** no disponibles (marcados como supuesto de diseño).
- **Dim_Clientes:** sin base de clientes en el kit (solo estructura).
- **Baselines del diagnóstico AS-IS:** estimaciones no validadas contra datos reales.
- **Video de demostración:** opcional, a cargo del usuario.

## 5. Datos del repositorio GitHub

Se incluirá una sección con:

- **URL del repositorio:** `https://github.com/Haruki-24/Challenge-Alura-Taranis-Black.git`
- **Rama principal:** `main`
- **Último commit:** hash y mensaje (se obtendrá con `git log -1`).
- **Estructura de archivos clave:** listado de carpetas y archivos principales (docs_agente/, docs_challenge/, etc.).
- **Instrucción para el evaluador:** cómo clonar y acceder al repositorio.

## 6. Enlace de Google Drive

Se incluirá una sección con:

- **Instrucción:** compartir el documento de Google Docs con "Cualquier persona con el enlace" (Lector).
- **Placeholder:** `[PEGAR ENLACE DE GOOGLE DRIVE AQUÍ]` para que el usuario complete.
- **Lista de verificación:** pasos para probar el enlace en modo incógnito (según la guía oficial).

## 7. Respuestas del usuario (clarificaciones)

1. **Extensión:** Texto completo (todas las secciones del `.docx`).
2. **Observaciones:** Inline + consolidado (máxima trazabilidad).
3. **Google Drive:** Dejar placeholder (el usuario completa el enlace).
4. **Mermaid:** Incluir código Mermaid del diagrama de flujo.
5. **Profundidad:** Revisar con el nivel de detalle propuesto en el Plan de Ruta.

## 8. Próximos pasos (tras aprobación del usuario)

1. El usuario revisa y edita este Plan de Ruta.
2. El usuario otorga aprobación para generar el `.md` final.
3. Se genera `docs_agente/del_agente/informe_completo_con_observaciones.md` con el contenido completo y las observaciones.
4. Se registra la generación en `historial_prompts.md`.
5. Se hace commit y push (si el usuario lo solicita).

## 8. Próximos pasos (tras aprobación del usuario)

1. El usuario revisa y edita este Plan de Ruta.
2. El usuario otorga aprobación para generar el `.md` final.
3. Se genera `docs_agente/del_agente/informe_completo_con_observaciones.md` con el contenido completo y las observaciones.
4. Se registra la generación en `historial_prompts.md`.
5. Se hace commit y push (si el usuario lo solicita).

---

**Nota:** Este Plan de Ruta no modifica ningún archivo existente. La generación del `.md` final se realizará únicamente tras la aprobación del usuario.
"
