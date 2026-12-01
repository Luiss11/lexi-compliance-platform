# Auditoría del SRS — revisión de cierre

Esta carpeta contiene tres auditorías complementarias:

| Documento | Qué audita | Fecha |
|---|---|---|
| [SRS_Audit_LLM_Package.pdf](SRS_Audit_LLM_Package.pdf) | Procedimiento de auditoría de requisitos con LLM (prompts A zero-shot, B few-shot, C chain-of-thought y prompt final con taxonomía y sintaxis EARS) | 15-oct-2026 |
| [System_Audit_2026-10-17.pdf](System_Audit_2026-10-17.pdf) | Auditoría del sistema construido: 12 hallazgos (H-01 a H-12) | 17-oct-2026 |
| Este documento | Auditoría del SRS v1.0 contra el sistema entregado, aplicando la taxonomía del prompt final | 1-dic-2026 |

## 1. Estado del paquete de auditoría con LLM
El paquete se entregó con los prompts y el formato completos, pero **sin resultados numéricos** (precisión, recall, F1, tasa de alucinación), porque dependían del conjunto de datos del profesor (*Software_Requirements_Audit_Exercise*) y de una auditoría manual de referencia que no estaba disponible. **Sigue pendiente** al cierre; el procedimiento de la sección 10 del paquete toma ~2 horas y se transfiere en el Handover.

## 2. Defectos encontrados en el SRS v1.0
Taxonomía del prompt final: AMBIGUITY, INCOMPLETENESS, CONTRADICTION, UNVERIFIABLE_METRIC, MISSING_ACTOR, MISSING_BUSINESS_RULE, MISSING_ERROR_HANDLING, MISSING_SECURITY, AI_GOVERNANCE_GAP.

| # | ID | Categoría | Evidencia (cita del SRS v1.0) | Impacto | Corrección (EARS) en el SRS actualizado |
|---|---|---|---|---|---|
| 1 | AIR-002 | CONTRADICTION | "umbral … hoy provisional en 0.30"; el SDD V1.1 y el código usan **0.75**; producción usa **0.55** | Tres valores distintos para el control principal contra alucinaciones; con 0.75 el asistente se abstenía ante normativa real | IF la similitud coseno máxima es menor que RAG_COSINE_CUTOFF (0.55, calibrado con NOM reales), THEN THE SYSTEM SHALL abstenerse |
| 2 | NFR-001 | UNVERIFIABLE_METRIC | "menos de 4 segundos en condiciones normales" | "Condiciones normales" no define carga ni percentil | THE SYSTEM SHALL responder al asistente en ≤ 4 s en el percentil 90 con hasta 5 usuarios concurrentes (medido: mediana 1.95 s, máximo 3.86 s) |
| 3 | NFR-010 | INCOMPLETENESS | "Suite de pruebas de la API (135 pasan al último corte)" | Dato desactualizado (hoy 218 funciones de prueba) y sin prueba de integración con PostgreSQL | Toda regla crítica con prueba automatizada; agregar suite de integración con PostgreSQL (hallazgo H-06) |
| 4 | FR-017 vs. plan | CONTRADICTION | FR-017: evidencia "hasta 10 MB"; TR-03 del SDD: "25 MB limit" | Límites distintos para cargas | Se aclara: evidencia ≤ 10 MB; PDF normativo ≤ 25 MB |
| 5 | FR-013 | MISSING_ACTOR | "Usuario autorizado" | No dice qué rol mueve cada transición | WHEN un Operator asignado mueve su tarea de Pendiente a En curso o de En curso a En revisión, THE SYSTEM SHALL aceptar el cambio; solo Admin o Compliance aprueban a Hecho |
| 6 | NFR-004 | UNVERIFIABLE_METRIC | "Disponibilidad parcial … seguir operando sin la IA" | No define disponibilidad del servicio completo | Se agrega NFR-012 de disponibilidad (99.0% mensual) alineado con el SLA |
| 7 | — | INCOMPLETENESS | No hay requisitos de respaldo ni recuperación | Pérdida de evidencias sin compromiso de recuperación | Se agrega NFR-013: respaldo diario con RPO 24 h y RTO 4 h |
| 8 | FR-001 | MISSING_SECURITY | No menciona bloqueo por intentos fallidos (quedó en "futuro") | Fuerza bruta posible (H-03) | Se agrega FR-029: bloqueo por cuenta (5 intentos) y por IP (20) durante 15 min |
| 9 | AIR-001 a AIR-006 | AI_GOVERNANCE_GAP | No hay límite de uso ni costo máximo de la IA | Gasto no acotado (H-04) | Se agrega AIR-007: tope de 30 llamadas/h por usuario y 200/día por organización |
| 10 | — | AI_GOVERNANCE_GAP | La opción para desactivar la IA por empresa está en "futuro" | Datos enviados a un tercero sin opción de rechazo | Se mantiene como requisito **pendiente** FR-033 (Should) |
| 11 | Sección 12 | INCOMPLETENESS | Varias filas de la matriz de trazabilidad con verificación "TBD" | No se puede demostrar que FR-001, FR-003, FR-004 están probados | Matriz reconstruida con archivos de prueba reales ([Requirements_Traceability_Matrix.md](Requirements_Traceability_Matrix.md)) |
| 12 | Sección 3.3 | INCOMPLETENESS | El catálogo por giro, la gestión de usuarios y el despliegue con HTTPS figuran como futuro | El SRS no describe lo que se entregó | Se agregan FR-030 a FR-032 |
| 13 | ASM-02 | MISSING_ERROR_HANDLING | "PDF con texto" sin comportamiento para PDFs escaneados | El usuario no sabe por qué falla la indexación | IF el PDF no tiene capa de texto, THEN THE SYSTEM SHALL marcarlo "Requiere revisión" sin indexarlo |

## 3. Hallazgos de la auditoría del sistema y su efecto en los requisitos
| Hallazgo | Requisito afectado | Resultado |
|---|---|---|
| H-01 secreto JWT por defecto | NFR-002 | Nuevo control de arranque; cerrado |
| H-02 modo desarrollo | NFR-002, NFR-008 | Pila de producción; cerrado |
| H-03 sin bloqueo de login | FR-001 → FR-029 | Cerrado |
| H-04 sin tope de IA | AIR → AIR-007 | Cerrado |
| H-05 código de tarea repetido | FR-012 | Cerrado (prueba `test_task_codes.py`) |
| H-06 pruebas sin PostgreSQL | NFR-010 | **Abierto**; en noviembre causó un error real (columna `role` declarada como texto) que las pruebas no detectaron |

## 4. Conclusión
El SRS v1.0 era sólido en reglas de negocio (BR-001 a BR-010 se cumplen y tienen prueba), pero quedó **desfasado del sistema**: describía como futuras funciones que se entregaron, tenía tres valores distintos para el umbral de la IA y una matriz de trazabilidad incompleta. El [Updated_SRS.md](Updated_SRS.md) corrige estos 13 defectos.
