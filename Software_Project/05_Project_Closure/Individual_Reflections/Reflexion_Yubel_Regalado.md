# Reflexión individual — Yubel Mitzu Regalado Bailón

**Rol:** Inteligencia artificial (RAG) y backend.

## 1. Mi rol y mis responsabilidades
Me tocaban la API, las reglas de negocio y la base de datos, y las tres funciones de inteligencia artificial: el asistente legal con citas, el agente de vacíos normativos y la revisión de evidencias. También tenía a mi cargo la calibración del umbral de similitud.

## 2. Mi contribución concreta
- Desarrollé la API con FastAPI: tareas, documentos, evidencias y la lógica de permisos por rol y aislamiento por empresa.
- Construí la búsqueda híbrida (vectores más BM25), el asistente que responde solo con fragmentos de los documentos y verifica que cada cita exista, y la regla de abstención cuando no hay sustento.
- Desarrollé el agente de vacíos normativos, que propone hasta 8 tareas con cita verificada, y la revisión de evidencias con IA como apoyo consultivo.
- Antes de mi ausencia simulada (2 al 6 de noviembre) escribí la guía de operación del backend y la revisé con Yosvanni.

## 3. Lo que mejor me salió
El diseño de la IA como asesora controlada. El modelo nunca cambia el estado de una tarea, solo redacta con los fragmentos recuperados, y el servidor comprueba las citas. En la evaluación final el asistente respondió con cita correcta 3 de 4 preguntas legales y se abstuvo en las 2 preguntas que no tenían respuesta en los documentos.

## 4. Mi mayor dificultad
La calibración del umbral. Lo probamos con el documento de diseño del propio sistema y no con normas reales; con NOM y la ley de protección de datos cargadas, el asistente casi no respondía. Al medir la similitud de preguntas con y sin respuesta (0.63 a 0.78 contra 0.38 o menos) se pudo fijar el umbral en 0.55 con un margen claro, pero debió hacerse semanas antes.

## 5. Lo que aprendí de gestión de proyectos
- **Probar con datos reales desde el inicio.** Los datos de conveniencia esconden los problemas que el usuario sí va a encontrar.
- **Documentar la continuidad.** La guía de operación hizo que mi ausencia no detuviera el backend; el conocimiento no debe vivir en una sola persona.
- **Los servicios de pago por uso necesitan un techo.** El tope de llamadas convirtió el gasto de IA en un máximo conocido por cliente.

## 6. Trabajo en equipo y liderazgo
Coordinarme con Yosvanni para el traspaso del backend me mostró la importancia de las suplencias que definimos en el charter. Con el cambio de liderazgo, el seguimiento de Jonathan ayudó a priorizar qué corregir antes de mi ausencia, como el hallazgo de códigos de tarea repetidos.

## 7. Autoevaluación
**4 de 5.** Las funciones de IA cumplen sus requisitos y están controladas, pero la calibración con normativa real llegó tarde y faltan métricas con un conjunto de preguntas más grande.

---
*Versión redactada a partir del registro del proyecto. La integrante la revisa, la ajusta con sus propias palabras y la firma antes de entregarla.*

Firma: ______________________ Fecha: ____________
