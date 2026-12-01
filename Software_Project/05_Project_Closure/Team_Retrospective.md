# Retrospectiva del equipo

| Dato | Valor |
|---|---|
| Proyecto | Lexi Compliance Platform |
| Fecha | 1 de diciembre de 2026 |
| Formato | Retrospectiva de cierre "Mantener / Mejorar / Dejar de hacer", 45 minutos |
| Facilitador | Jonathan Martin García Coronel (líder del equipo desde el 27 de octubre) |
| Participantes | Luis Angel Simental Gutiérrez, Jonathan Martin García Coronel, Yubel Mitzu Regalado Bailón, Yosvanni Bañuelos Flores |
| Insumos | Historial del repositorio, documentos entregados, auditoría del sistema, registro de incidentes de noviembre y métricas medidas en producción |

## 1. ¿Qué funcionó bien?
1. **Tener un producto funcionando desde octubre.** El prototipo completo nos permitió descubrir requisitos que no habríamos visto en papel; por ejemplo, que el agente de vacíos solo es útil si analiza normativa externa y no los documentos internos de la empresa.
2. **La auditoría del sistema como práctica de calidad.** El 17 de octubre revisamos nuestro propio código como lo haría un auditor externo. Los 12 hallazgos se convirtieron en trabajo concreto con identificador (H-01 a H-12), y los problemas graves de seguridad se corrigieron antes de publicar el sistema en internet.
3. **Roles claros con suplentes.** Cada área tenía titular y suplente desde el charter. Cuando simulamos la ausencia de Yubel (2 al 6 de noviembre), Yosvanni cubrió el backend con la guía de operación que ella dejó, y el proyecto no se detuvo.
4. **Llegar a producción real.** El sistema opera con HTTPS, respaldos que se prueban solos cada semana y una página pública. Esto nos permitió proponer un SLA con números medidos y no supuestos.
5. **Mantener la IA como asesora.** La regla "la IA sugiere, una persona decide" simplificó el diseño, redujo el riesgo legal y fue fácil de defender.

## 2. ¿Cuáles fueron los mayores retos?
1. **Integrar el trabajo de cuatro personas.** Sin un flujo de ramas y Pull Requests, el código se integró a través de una sola cuenta; eso creó un cuello de botella al final y hace difícil mostrar la contribución de cada quien en el repositorio.
2. **La inteligencia artificial en condiciones reales.** El umbral de similitud tuvo tres valores distintos en tres documentos; con normas reales el asistente dejaba de responder, y la clave de OpenAI quedó inválida días antes de la presentación.
3. **Mantener la documentación al día.** El sistema cambió más rápido que el SRS y la matriz de trazabilidad, que quedaron desfasados hasta el cierre.
4. **Tiempo disponible.** El esfuerzo estimado (488 h) superó en 17% la capacidad nominal del equipo (416 h); la diferencia se absorbió en las semanas de entrega, compitiendo con otras materias.
5. **Validación con usuarios.** Nunca encontramos el espacio para entrevistar a PYMEs; cada semana otra tarea parecía más urgente.

## 3. ¿Qué decisiones tuvieron mayor impacto?
| Decisión | Impacto | Valoración |
|---|---|---|
| Construir un prototipo completo antes de formalizar el SRS | Aprendimos rápido, pero la trazabilidad se armó después | Mixta |
| IA siempre consultiva | Menos riesgo legal; arquitectura más simple | Positiva |
| Auditoría de seguridad antes de producción | Evitó publicar un secreto por defecto y un sistema sin límites | Muy positiva |
| Un solo servidor con Docker y Caddy | Costo de 12 USD/mes a cambio de no tener alta disponibilidad | Positiva para la etapa actual |
| Qdrant autoalojado en lugar de la nube | Menos dependencias y respaldos más simples | Positiva |
| Posponer las entrevistas con PYMEs | Liberó tiempo, pero dejó el negocio sin validar | Negativa |
| Cambio de liderazgo a Jonathan | Reforzó seguimiento y QA en la etapa de cierre | Positiva |

## 4. ¿Qué haríamos diferente si empezáramos de nuevo?
1. Entrevistar al menos a 3 PYMEs en las dos primeras semanas y repetir con el prototipo.
2. Cargar normas reales (NOM, LFPDPPP) desde el primer día del asistente y medir con un conjunto de preguntas fijo.
3. Trabajar con ramas y Pull Requests revisados desde el primer commit.
4. Probar contra PostgreSQL real e instalar el sistema desde cero antes de cada entrega.
5. Escribir la documentación dentro del repositorio y actualizarla en el mismo cambio que el código.
6. Revisar el registro de riesgos en cada reunión semanal.

## 5. Prácticas de gestión
| Mantener | Mejorar | Dejar de hacer |
|---|---|---|
| Charter con responsable y suplente por área | Seguimiento semanal del registro de riesgos | Integrar código mediante archivos comprimidos |
| Auditorías con hallazgos numerados y seguimiento | Comparar estimado contra real al cerrar cada hito | Pegar claves o contraseñas en chats o terminales |
| Traspasos documentados con fechas | Reportes de estado con semáforo | Dejar la validación con usuarios sin fecha |
| Registro de decisiones técnicas (ADR) | Definición de "terminado" que incluya pruebas y documentación | Modificar archivos de configuración sin revisar el diff |

## 6. Organización y liderazgo
- **Primera etapa (Luis como PM, hasta el 26 de octubre).** El foco estuvo en construir el núcleo del sistema y el diseño; el avance técnico fue rápido, pero la coordinación y la integración se concentraron en una persona.
- **Segunda etapa (Jonathan como líder, desde el 27 de octubre).** Se reforzaron el seguimiento, la calidad y los requisitos; se coordinó la ausencia simulada de Yubel con matriz de reasignación, y se publicaron reportes de estado.
- **Lo que hizo funcionar el cambio:** reunión de traspaso, entrega por escrito del estado del tablero y de los riesgos, y un primer reporte revisado por el líder anterior.
- **Lo que limitó los resultados:** la integración técnica siguió dependiendo de una sola cuenta del repositorio, y nadie fue responsable explícito de la validación con usuarios.
- **Conclusión del equipo:** el liderazgo compartido funcionó porque los roles y las suplencias estaban escritos desde el inicio; la siguiente fase debe repartir también la integración del código.

## 7. Acciones acordadas
| Acción | Responsable | Fecha |
|---|---|---|
| Rotar la clave de OpenAI expuesta el 26 de noviembre | Luis | Al terminar la presentación |
| Decidir si el servidor se conserva para un piloto o se destruye | Todo el equipo | Al recibir la calificación |
| Descargar el último respaldo antes de destruir el servidor | Luis | Antes de destruirlo |
| Entregar las reflexiones individuales | Cada integrante | Con la entrega final |

## 8. Aprobación
| Integrante | Firma |
|---|---|
| Luis Angel Simental Gutiérrez | |
| Jonathan Martin García Coronel | |
| Yubel Mitzu Regalado Bailón | |
| Yosvanni Bañuelos Flores | |
