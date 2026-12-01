# Guía de la presentación final

Duración sugerida: 20 minutos + 10 de preguntas. Participan los 4 integrantes. Sitio para la demo: https://157-230-135-66.sslip.io (presentar con **datos móviles**: la red de la escuela inspecciona HTTPS y muestra advertencia).

| # | Tema requerido | Quién | Min | Qué mostrar | Datos clave | Documento de respaldo |
|---|---|---|---|---|---|---|
| 1 | Problema de negocio y solución | Luis | 2 | Landing del sitio | PYMEs sin área legal; ciclo documento → tarea → evidencia → expediente | Scope_and_Objectives |
| 2 | Objetivos y alcance | Luis | 1.5 | Tabla SO-01 a SO-06 | 6/6 objetivos cumplidos; 5 cambios de alcance | Project_Charter, Scope_and_Objectives |
| 3 | Factibilidad y arquitectura técnica | Yosvanni | 2.5 | Diagrama de despliegue | Un servidor de 12 USD/mes; solo puertos 80/443; páginas en 0.13 s | Feasibility_Study, Architecture_Document, UML_Diagrams |
| 4 | Requisitos e integración de IA | Jonathan + Yubel | 4 | RTM + demo del asistente | 87% de requisitos verificados; umbral 0.55 calibrado; 75% de citas correctas, 100% de abstenciones | Updated_SRS, RTM, AI_Integration_Design |
| 5 | Planeación y recursos | Jonathan | 2 | Gantt real y RACI | 488 h estimadas vs. 416 h de capacidad; cambio de líder y ausencia de Yubel | Project_Schedule, Resource_Management_Plan |
| 6 | Costos y sostenibilidad | Luis | 2.5 | Hoja Resumen del Excel | Inversión $39,790; $4,147–6,607/mes; equilibrio 11 clientes; IA máx. $68/org | Cost_Projection.xlsx |
| 7 | SLA y compromisos operativos | Yosvanni | 2 | Tabla de SLI/SLO | 99.0%; asistente p90 ≤ 4 s (medido 3.43); RPO 24 h; RTO 4 h | SLA, Backup_and_Recovery_Strategy |
| 8 | Desempeño y lecciones | Jonathan | 2 | Éxitos y mejoras | 4 éxitos, 5 mejoras; LL-01 validación, LL-02 calibración | Performance_Evaluation, Lessons_Learned |
| 9 | Estado final y recomendaciones | Yubel | 1.5 | Semáforo del estado final | Pendientes 1–3 inmediatos; piloto con 3 PYMEs | Final_Status_Report, Handover_Document |

## Demo (dentro del tema 4, ~3 min)
1. Iniciar sesión como **Admin** → Panel.
2. **Asistente**: "¿Cada cuánto debemos hacer simulacros de incendio?" (cita NOM-002-STPS) y "¿Cuál es la tasa del IVA?" (abstención).
3. **Tareas** → una evidencia con su SHA-256.
4. **Expediente** con integridad verificada.

## Preguntas probables del comité y quién responde
| Pregunta | Respuesta corta | Quién |
|---|---|---|
| ¿Por qué 99.0% y no 99.9%? | Un solo servidor; 99.9% exige réplica y base administrada (+$486/mes), no justificable antes de 11 clientes | Yosvanni |
| ¿De dónde salen las horas y la tarifa? | Estimaciones del plan (H3–H10) y del PM; $150/h = desarrollador junior; todo editable en la hoja Supuestos | Luis |
| ¿Cómo evitan que la IA invente? | Solo responde con fragmentos recuperados, el servidor verifica la cita y se abstiene bajo 0.55 | Yubel |
| ¿Por qué el umbral es 0.55? | Medido: preguntas con respuesta 0.63–0.78, ajenas ≤ 0.38 | Yubel |
| ¿Qué pasa si se pierde el servidor? | Reinstalación ~45 min + restauración del respaldo; RTO 4 h; falta activar la copia externa | Yosvanni |
| ¿Validaron con clientes reales? | No: es nuestra principal mejora; propuesta de piloto con 3 PYMEs | Jonathan |
| ¿Es rentable? | Infraestructura e IA ≈ $460/mes; el costo real es el soporte; equilibrio con 11 clientes | Luis |
