# Project Charter — Lexi Compliance Platform (v2.0, cierre)

| Campo | Valor |
|---|---|
| Proyecto | Lexi Compliance Platform |
| Curso | Gestión de Proyectos de Software, grupo 9B |
| Institución | Universidad Politécnica de Durango |
| Profesor (comité de stakeholders) | José Luis Bautista |
| Patrocinador académico | Profesor de la materia |
| Periodo | 3 de septiembre – 1 de diciembre de 2026 (13 semanas) |
| Repositorio oficial | https://github.com/Luiss11/lexi-compliance-platform |
| Sistema en producción | https://157-230-135-66.sslip.io |
| Versión | 2.0 — actualizada al cierre. La v1.0 (15-oct-2026) está en `Project_Charter_v1.0_original.pdf` |

## 1. Propósito del proyecto
Las PYMEs sin departamento legal incumplen normas por desconocimiento y desorden, y lo descubren cuando llega una multa o una clausura. Lexi Compliance es una plataforma web multiempresa que centraliza la normativa del negocio, responde preguntas citando documento, página y cláusula (o se abstiene si no hay sustento), convierte obligaciones en tareas con responsable y fecha, sella la evidencia con SHA-256 y genera un expediente de auditoría verificable.

## 2. Objetivos (SMART)
| ID | Objetivo | Indicador de éxito | Resultado al cierre |
|---|---|---|---|
| SO-01 | Centralizar y consultar en lenguaje natural la normativa de la empresa | PDFs cargados, indexados y consultables | **Cumplido**: 5 documentos indexados en producción (NOM-002-STPS, NOM-004-SSA3, NOM-003-SEGOB, LFPDPPP) |
| SO-02 | Responder con cita verificable o abstenerse | Respuestas con cita correcta; abstención ante preguntas fuera de los documentos | **Cumplido**: 3 de 4 preguntas legales con cita correcta y 2 de 2 preguntas trampa con abstención (prueba del 26-nov-2026) |
| SO-03 | Convertir obligaciones en tareas y gestionarlas | Tablero con reglas de transición | **Cumplido**: tablero de 4 estados, catálogo de 41 obligaciones por giro |
| SO-04 | Verificar y conservar la evidencia | SHA-256, detección de alteración | **Cumplido**: alteraciones detectadas como ALTERADA/TAMPERED |
| SO-05 | Demostrar el cumplimiento ante un auditor | Expediente sellado y verificable | **Cumplido**: expediente imprimible + JSON con sello verificable |
| SO-06 | Proteger la información de cada empresa | Aislamiento entre empresas | **Cumplido**: pruebas de aislamiento; HTTPS; puertos internos cerrados |

## 3. Alcance
- **Dentro**: acceso y roles, documentos, asistente legal (RAG), tareas, evidencias, agente de vacíos, catálogo de obligaciones, panel, expediente, bitácora, gestión de usuarios, despliegue con HTTPS y respaldos, página pública.
- **Fuera**: app móvil nativa, cobros y facturación, asesoría legal vinculante, trámites ante autoridades, notificaciones por correo.
- Detalle y cambios de alcance: [Scope_and_Objectives.md](Scope_and_Objectives.md).

## 4. Equipo y roles
| Integrante | Rol | Área del repositorio |
|---|---|---|
| Luis Angel Simental Gutiérrez | Project Manager y Scrum Master (líder hasta el 26-oct; de nuevo al cierre) | `docs/`, `.github/`, infraestructura |
| Jonathan Martin García Coronel | Analista de negocio y QA; líder del equipo desde el 27-oct (Team Alignment Update) | `qa/`, requisitos |
| Yubel Mitzu Regalado Bailón | IA / RAG y backend | `services/api/` |
| Yosvanni Bañuelos Flores | Full-stack, seguridad y respaldo de backend | `apps/web/`, Docker |

Matriz RACI y asignación de recursos: [Resource_Management_Plan.md](Resource_Management_Plan.md).

## 5. Restricciones y supuestos
- Equipo de 4 personas, un trimestre, sin presupuesto monetario.
- Gasto de IA en desarrollo ≈ 5 USD/mes (CON-02).
- Las claves de API nunca se guardan en el repositorio (CON-03).
- La empresa de cada solicitud sale del token, nunca del cuerpo (CON-04).

## 6. Hitos principales
| Hito | Fecha real |
|---|---|
| Inicio y repositorio | 3-sep-2026 |
| SDD v1 / SDD V1.1 | 30-sep / 12-oct-2026 |
| Núcleo funcional (H5–H7) | 12–13-oct-2026 |
| Charter, SRS, plan y auditoría LLM | 15-oct-2026 |
| Auditoría del sistema | 17-oct-2026 |
| Cambio de liderazgo | 27-oct-2026 |
| Seguridad pre-venta (H9) | 3–6-nov-2026 |
| Acta de aceptación v1 | 11-nov-2026 |
| Despliegue en producción | 18-nov-2026 |
| Calibración del asistente con normativa real (H8) | 26-nov-2026 |
| Cierre formal | 1-dic-2026 |

Cronograma completo: [Project_Schedule.md](Project_Schedule.md).

## 7. Cambios respecto a la v1.0
1. Liderazgo: Jonathan asume la coordinación el 27-oct-2026 para la simulación de cambio de equipo; Luis retoma la integración de cierre.
2. Alcance ampliado: catálogo de obligaciones, despliegue con HTTPS y respaldos, bloqueo de cuenta y límites de uso pasaron de "versiones futuras" a entregados.
3. El repositorio ahora contiene la documentación consolidada en `Software_Project/` (la v1.0 prometía `docs/`, pero `docs/project-charter.md` quedó vacío).

## 8. Aprobación
| Nombre | Rol | Firma | Fecha |
|---|---|---|---|
| Luis Angel Simental Gutiérrez | Project Manager | | |
| Jonathan Martin García Coronel | Analista de negocio y QA | | |
| Yubel Mitzu Regalado Bailón | IA y Backend | | |
| Yosvanni Bañuelos Flores | Full-stack y Seguridad | | |
| José Luis Bautista | Profesor | | |
