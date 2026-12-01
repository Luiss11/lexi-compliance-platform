# Reflexión individual — Yosvanni Bañuelos Flores

**Rol:** Full-stack y seguridad; respaldo del backend durante la ausencia de Yubel.

## 1. Mi rol y mis responsabilidades
Me tocaban las pantallas y flujos de usuario, la autenticación, el control de acceso por rol, el aislamiento entre empresas y el manejo de secretos. En noviembre, además, cubrí el backend mientras Yubel estuvo ausente.

## 2. Mi contribución concreta
- Desarrollé la interfaz web con Next.js: tablero de tareas, evidencias, asistente, documentos y pantallas por rol.
- Implementé el inicio de sesión con cookie protegida, los permisos por rol en la web y el aislamiento por empresa.
- Atendí los hallazgos de seguridad de la auditoría (hito H9): la API ya no arranca con un secreto débil, se bloquea la cuenta tras intentos fallidos y se limitó el uso de la IA.
- Cubrí el backend del 2 al 6 de noviembre con la guía de operación de Yubel y apoyé la configuración de producción.

## 3. Lo que mejor me salió
Cerrar los hallazgos de seguridad antes de publicar el sistema. La auditoría encontró que el secreto que firma las sesiones tenía un valor público por defecto; si el sistema hubiera salido así a internet, cualquiera habría podido fabricar una sesión de administrador. Hoy el servidor solo expone los puertos web y la sesión viaja únicamente por HTTPS.

## 4. Mi mayor dificultad
Cubrir un área que no era la mía. Tomar el backend durante una semana me obligó a entender código y decisiones de otra persona en poco tiempo. La guía de operación fue clave, y me di cuenta de que sin ella la ausencia habría bloqueado al equipo.

## 5. Lo que aprendí de gestión de proyectos
- **Auditar antes de producción.** Un hallazgo corregido antes de publicar cuesta horas; después de publicar puede costar los datos de los clientes.
- **Las suplencias se practican.** Tener un suplente en el papel no basta; hay que preparar el traspaso con tiempo.
- **Seguridad también es operación.** Rotar claves, cerrar puertos y no compartir secretos por chat son tareas continuas, no un paso único.

## 6. Trabajo en equipo y liderazgo
El cambio de liderazgo hizo que cada quien tuviera más claro su frente. Con Jonathan coordinando y Luis en infraestructura, pude concentrarme en seguridad y en la cobertura del backend sin cargar con la coordinación.

## 7. Autoevaluación
**4 de 5.** Cumplí con la interfaz, la seguridad y la cobertura del backend, pero quedaron pendientes las pruebas automatizadas de la web y negar por defecto las rutas no listadas.

---
*Versión redactada a partir del registro del proyecto. El integrante la revisa, la ajusta con sus propias palabras y la firma antes de entregarla.*

Firma: ______________________ Fecha: ____________
