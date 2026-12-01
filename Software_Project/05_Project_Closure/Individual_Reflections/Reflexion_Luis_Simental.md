# Reflexión individual — Luis Angel Simental Gutiérrez

**Rol:** Project Manager y Scrum Master (líder hasta el 26 de octubre); integración, infraestructura y despliegue.

## 1. Mi rol y mis responsabilidades
Según el charter, me tocaba planear el proyecto, llevar el cronograma y los riesgos, coordinar las entregas al profesor y encargarme de la infraestructura (Docker, GitHub y, al final, el servidor de producción). A partir del 27 de octubre entregué la coordinación a Jonathan y me quedé con la documentación, el apoyo al líder, la integración del código y el despliegue.

## 2. Mi contribución concreta
- Redacté el charter del equipo, el paquete de planeación y requisitos, y participé en el diseño de la solución (SDD).
- Construí el panel de cumplimiento, el expediente de auditoría sellado y la bitácora (hito H6).
- Integré el código de todos en el repositorio y preparé la configuración de producción: HTTPS con Caddy, respaldos nocturnos con prueba de restauración y la revisión de arranque de la API.
- Desplegué el sistema en DigitalOcean el 18 de noviembre y consolidé la documentación de cierre.

## 3. Lo que mejor me salió
Llevar el sistema a producción de forma verificable. No me quedé en "ya está en internet": los respaldos se prueban solos cada semana y la restauración comprueba la huella SHA-256 de cada evidencia. Gracias a eso pudimos proponer un SLA con números medidos en lugar de promesas.

## 4. Mi mayor dificultad
Concentré demasiado la integración en mi cuenta. Todos los commits del repositorio están a mi nombre, lo que generó un cuello de botella al final y hace difícil mostrar lo que aportó cada compañero. También cometí errores de operación: sobrescribí por accidente el archivo de configuración de desarrollo y una clave de OpenAI quedó expuesta. Ambos se habrían evitado con revisión de cambios y una lista de verificación.

## 5. Lo que aprendí de gestión de proyectos
- **Los riesgos se gestionan, no solo se listan.** Teníamos registro de riesgos, pero no lo revisamos cada semana, y dos riesgos previsibles (la calibración de la IA y la clave) ocurrieron justo antes de la presentación.
- **La validación con el usuario es un hito.** Al dejar las entrevistas sin fecha, el proyecto terminó bien construido pero sin saber si las PYMEs pagarían por él.
- **Medir antes de comprometer.** La proyección de costos y el SLA solo fueron defendibles cuando medimos el servidor y el asistente reales.

## 6. Trabajo en equipo y liderazgo
El cambio de liderazgo me enseñó a soltar el control: preparar un traspaso por escrito, dar accesos y revisar el primer reporte del nuevo líder fue más útil que seguir coordinando todo. El equipo funcionó porque los roles y suplentes estaban escritos desde el inicio.

## 7. Autoevaluación
**4 de 5.** Cumplí la planeación, la integración y el despliegue, pero debí repartir la integración del código y dar seguimiento semanal a los riesgos.

---
*Versión redactada a partir del registro del proyecto. El integrante la revisa, la ajusta con sus propias palabras y la firma antes de entregarla.*

Firma: ______________________ Fecha: ____________
