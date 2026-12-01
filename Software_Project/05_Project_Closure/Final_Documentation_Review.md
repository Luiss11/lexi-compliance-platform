# Revisión final de la documentación del proyecto (Actividad 1)

Fecha: 1-dic-2026. Se revisaron los 17 documentos producidos durante el curso contra el sistema entregado (commit `edd36a0`) y el servidor de producción. Cada hallazgo indica qué se hizo en esta entrega.

## 1. Documentos revisados
| Documento | Fecha | Versión | Ubicación en esta entrega |
|---|---|---|---|
| README del repositorio | 3-sep | — | Raíz del repositorio |
| Estudio de factibilidad | 11-sep | 1.0 | Drive del equipo; actualizado en `01/Feasibility_Study.md` |
| SDD v1 | 30-sep | 1.0 | Superado por V1.1 |
| Technical Baseline & Kickoff Package | 6-oct | 1.0 | `01/Kickoff_Package_original.pdf` |
| SDD V1.1 | 12-oct | 1.1 | `03/Architecture_SDD_v1.1_original.pdf` |
| UI Mockups | 12-oct | — | `03/UI_Mockups.pdf` |
| Expediente de auditoría de ejemplo | 13-oct | — | `05/Ejemplo_Expediente_Auditoria_2026-10-13.pdf` |
| Project Team Charter | 15-oct | 1.0 | `01/Project_Charter_v1.0_original.pdf`; v2.0 en `01/Project_Charter.md` |
| Project Planning & Requirements Package | 15-oct | 1.0 | `01/Project_Planning_Package_v1.0_original.pdf` |
| SRS | 15-oct | 1.0 | `02/Original_SRS_v1.0.pdf`; v1.1 en `02/Updated_SRS.md` |
| LLM Requirements QA Audit Package | 15-oct | 1.0 | `02/SRS_Audit_LLM_Package.pdf` |
| Auditoría del sistema | 17-oct | 1.0 | `02/System_Audit_2026-10-17.pdf` |
| Diagrama entidad-relación | 19-oct | 1.0 | `03/Database_Design_ER_original.pdf`; actualizado en `03/Database_Design.md` |
| Team Alignment Update | 26-oct | 1.0 | `01/Team_Alignment_Update_original.pdf` |
| Acta de aceptación | 11-nov | 1.0 | `05/Acta_de_Aceptacion_v1_2026-11-11.pdf`; v2 en `05/Stakeholder_Acceptance.md` |
| Manual técnico, de usuario y de despliegue | 18-nov | 1.0 | `03/`, `05/` y `04/` |

## 2. Verificación por tema
| Tema | Estado | Observación |
|---|---|---|
| Objetivos y alcance | ⚠ Desactualizado | El alcance de octubre marcaba como "futuro" funciones que se entregaron (catálogo, despliegue, bloqueo de login). Corregido en `Scope_and_Objectives.md` |
| Estudio de factibilidad | ⚠ Incompleto | Hospedaje "por cotizar" y umbral de IA "a calibrar". Resuelto con datos en `Feasibility_Study.md` y `Cost_Projection.xlsx` |
| SRS original y auditado | ⚠ Inconsistente | 13 defectos (ver `02/SRS_Audit.md`); el más grave, tres valores distintos para el umbral de IA |
| Matriz de trazabilidad | ❌ Incompleta | Filas con verificación "TBD". Reconstruida contra pruebas reales: 87% verificado |
| Arquitectura y decisiones técnicas | ⚠ Desfasada | Endpoints renombrados, Qdrant autoalojado, umbral 0.55. Documentado en `Architecture_Document.md` |
| Propuesta de integración de IA | ⚠ Sin métricas | El plan definía métricas pero no resultados. Se agregan resultados de evaluación en `AI_Integration_Design.md` |
| Riesgos y mitigación | ⚠ Disperso | Riesgos en SDD, plan y auditoría, sin seguimiento. Consolidados con estado en `Risk_Register.md` |
| Recursos y planeación | ⚠ Sin fechas reales | Cronograma por hitos sin fechas. Reconstruido con el historial de Git en `Project_Schedule.md` |
| Costos | ❌ Faltante | No existía proyección de costos. Nuevo `Cost_Projection.xlsx` |
| SLA y operación | ❌ Faltante | No existía SLA. Nuevo `04/SLA.md` y estrategias |

## 3. Inconsistencias encontradas y resolución
| # | Inconsistencia | Documentos | Resolución |
|---|---|---|---|
| 1 | Umbral de similitud: 0.30 (SRS), 0.75 (SDD y código), 0.55 (producción) | SRS, SDD, `.env.prod` | Se adopta 0.55 calibrado; SRS v1.1 y `.env.prod.example` actualizados |
| 2 | Número de pruebas: 135 (SRS), 141 (auditoría), 225 (acta), 218 funciones (hoy) | SRS, auditoría, acta | El acta contaba casos parametrizados; 218 funciones de prueba es la cifra del código actual |
| 3 | Límite de archivo: 10 MB (FR-017) vs. 25 MB (TR-03) | SRS, SDD | 10 MB evidencias, 25 MB PDF normativos |
| 4 | Liderazgo: Luis (charter) vs. Jonathan (alineación) | Charter, Team Alignment | Charter v2.0 registra el cambio |
| 5 | `docs/project-charter.md` vacío en el repositorio | Repositorio | Documentación consolidada en `Software_Project/` |
| 6 | Acta de aceptación con campos en blanco y criterios "Pendiente" | Acta v1 | Acta v2 con resultados verificados el 1-dic |
| 7 | El SDD describe Qdrant Cloud | SDD | Qdrant autoalojado (AD-07) |
| 8 | Tablas `audit_logs` y `evidence_reviews` en el esquema sin migración | Esquema vs. migraciones | Migración `20261106120000_audit_tables` |
| 9 | `docker-compose.yml` de desarrollo sobrescrito con el de producción (9-nov) | Repositorio | Restaurado el 18-nov |

## 4. Información pendiente o sin resolver
| Pendiente | Responsable sugerido |
|---|---|
| Entrevistas y cuestionario con PYMEs reales | Jonathan |
| Resultados numéricos de la auditoría de requisitos con LLM (precisión, recall, F1) | Jonathan |
| Conjunto de 20 preguntas para medir el asistente | Yubel, Jonathan |
| Opción de desactivar la IA por empresa (FR-033) | Yubel |
| Pruebas de integración con PostgreSQL (H-06) | Yosvanni |
| Firmas del acta de aceptación | Profesor y equipo |
| Copia de respaldos fuera del servidor y monitoreo externo | Luis |

## 5. Conclusión
La documentación cubría bien el **qué** (requisitos, reglas, diseño) pero se quedó atrás del **cómo quedó** el sistema. Con esta revisión, cada documento original se conserva como evidencia histórica y tiene a su lado una versión de cierre consistente con el sistema en producción.
