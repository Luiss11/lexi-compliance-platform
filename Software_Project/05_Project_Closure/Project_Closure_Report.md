# Reporte de cierre formal del proyecto

| Campo | Valor |
|---|---|
| Proyecto | Lexi Compliance Platform |
| Curso | Gestión de Proyectos de Software, grupo 9B — Universidad Politécnica de Durango |
| Profesor / comité | José Luis Bautista |
| Periodo | 3-sep-2026 a 1-dic-2026 |
| Project Manager | Luis Angel Simental Gutiérrez (líder de equipo desde el 27-oct: Jonathan Martin García Coronel) |
| Equipo | Jonathan Martin García Coronel, Yubel Mitzu Regalado Bailón, Yosvanni Bañuelos Flores |
| Fecha de cierre | 1-dic-2026 |

## 1. Resumen del proyecto
Lexi Compliance es una plataforma web para que las PYMEs sin área legal sepan qué normas deben cumplir, las conviertan en tareas con responsable y fecha, guarden evidencia sellada y presenten un expediente verificable ante una inspección. La IA (RAG con citas, agente de vacíos y revisión de evidencias) solo asesora; las decisiones las toma una persona.

## 2. Resultados frente a la línea base
| Dimensión | Línea base (oct-2026) | Resultado (dic-2026) |
|---|---|---|
| Alcance | 9 módulos + 4 funciones "futuras" | 9 módulos + las 4 futuras + usuarios y página pública; DOCX descartado |
| Calendario | 10 hitos (H1–H10) | 10/10 cerrados; H8 con retraso y H3 sin métricas |
| Costo | Sin presupuesto; IA ≈ 5 USD/mes; hospedaje por cotizar | IA dentro de presupuesto; hospedaje 12 USD/mes cubierto por crédito |
| Calidad | 135 pruebas | 239 casos / 218 funciones de prueba; 87% de requisitos verificados |
| Seguridad | Sin auditar | 12 hallazgos; todos los altos y medios cerrados salvo H-06 |
| Operación | Sin despliegue | Producción con HTTPS, respaldos verificados, SLA propuesto |

## 3. Entregables del cierre
| Actividad | Entregable | Ubicación |
|---|---|---|
| 1. Revisión final | Final Project Documentation Review | [Final_Documentation_Review.md](Final_Documentation_Review.md) |
| 2. Costos | Cost Projection (Excel) y reporte de sostenibilidad | [Cost_Projection.xlsx](../01_Project_Management/Cost_Projection.xlsx), [Cost_Projection_Report.md](../01_Project_Management/Cost_Projection_Report.md) |
| 3. SLA | Proposed SLA | [SLA.md](../04_Service_Management/SLA.md) |
| 4. Desempeño | Performance Evaluation Report | [Performance_Evaluation.md](Performance_Evaluation.md) |
| 5. Lecciones | Lessons Learned Register y Team Retrospective | [Lessons_Learned.md](Lessons_Learned.md), [Team_Retrospective.md](Team_Retrospective.md) |
| 6. Transferencia | Handover Document y este reporte | [Handover_Document.md](Handover_Document.md) |
| Aceptación | Stakeholder Acceptance | [Stakeholder_Acceptance.md](Stakeholder_Acceptance.md) |
| Conclusiones | Conclusiones finales | [Final_Conclusions.md](Final_Conclusions.md) |
| Reflexiones | Reflexión de cada integrante | [Individual_Reflections/](Individual_Reflections/Reflexion_Luis_Simental.md) |

## 4. Situación financiera
- Gasto real durante el curso: uso de OpenAI (≈ 5 USD/mes) y servidor cubierto con el crédito de registro de DigitalOcean.
- Valor académico del desarrollo: $73,200 MXN (488 h).
- Para operar con clientes: inversión de $39,790 MXN y $4,147–$6,607 MXN/mes; equilibrio con 11 clientes que paguen $490/mes.

## 5. Lecciones principales
1. Validar con usuarios antes de construir de más.
2. Calibrar la IA con datos reales del dominio desde el primer prototipo.
3. Probar contra la misma base de datos que producción e instalar desde cero antes de cada entrega.
4. Auditar la seguridad antes de exponer el sistema.
5. Trabajo visible: ramas, Pull Requests y documentación en el repositorio.

Registro completo: [Lessons_Learned.md](Lessons_Learned.md).

## 6. Trabajo y riesgos que se transfieren
12 pendientes priorizados y 10 riesgos abiertos, con dueño sugerido y esfuerzo, en el [Handover_Document.md](Handover_Document.md). El primero es inmediato: rotar la clave de OpenAI.

## 7. Liberación de recursos
| Recurso | Acción al cierre |
|---|---|
| Servidor de producción | Se mantiene hasta la calificación. Después: respaldo descargado y droplet **destruido**, salvo que se apruebe el piloto |
| Clave de OpenAI | Rotar después de la presentación |
| Repositorio | Se mantiene público y accesible al profesor |
| Accesos de los integrantes | Se conservan hasta la calificación |

## 8. Solicitud de aceptación
El equipo declara concluida la fase académica del proyecto Lexi Compliance Platform con los entregables, resultados y limitaciones descritos, y solicita al comité de stakeholders:
1. Confirmar los criterios del [Stakeholder_Acceptance.md](Stakeholder_Acceptance.md).
2. Aceptar el cierre formal del proyecto.
3. Indicar si se autoriza continuar a una fase de piloto.

| Nombre | Rol | Firma | Fecha |
|---|---|---|---|
| José Luis Bautista | Comité de stakeholders | | |
| Luis Angel Simental Gutiérrez | Project Manager | | |
| Jonathan Martin García Coronel | Líder de equipo, BA y QA | | |
| Yubel Mitzu Regalado Bailón | IA y backend | | |
| Yosvanni Bañuelos Flores | Full-stack y seguridad | | |
