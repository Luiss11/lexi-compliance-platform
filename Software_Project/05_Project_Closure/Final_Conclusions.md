# Conclusiones finales del proyecto

**Lexi Compliance Platform** · Gestión de Proyectos de Software, grupo 9B · Universidad Politécnica de Durango · 1 de diciembre de 2026

## 1. Conclusión general
El proyecto cumplió su propósito: **demostrar que una PYME sin área legal puede saber qué normas le aplican, convertirlas en tareas, guardar evidencia verificable y presentar un expediente ordenado ante una inspección**, con apoyo de inteligencia artificial y sin sustituir el criterio de una persona.

Más allá del software, el proyecto queda **definido, planeado, evaluado y documentado** para que otro equipo lo pueda continuar: tiene requisitos trazados contra pruebas, una arquitectura descrita tal como quedó construida, costos proyectados con supuestos explícitos, un acuerdo de nivel de servicio con metas medidas y un plan de transferencia con pendientes priorizados. Ese era el objetivo de la actividad de cierre y se considera alcanzado.

## 2. Conclusiones por área

### 2.1 Producto y alcance
Los **seis objetivos del producto (SO-01 a SO-06) se cumplieron**. El alcance comprometido se entregó completo y se amplió con cinco funciones (catálogo de obligaciones, bloqueo de inicio de sesión y tope de IA, despliegue con HTTPS y respaldos, gestión de usuarios y página pública). La ampliación fue justificada: cada adición nació de un hallazgo concreto (auditoría del sistema o pruebas con documentos reales) y no de ocurrencias. La única reducción, quitar la carga de archivos Word, disminuyó el riesgo técnico sin afectar ningún objetivo.

### 2.2 Requisitos y calidad
De **55 requisitos, 48 están implementados y verificados (87%)**, 5 de forma parcial y 2 pendientes. Las reglas de negocio críticas —separación de funciones, evidencia obligatoria, inmutabilidad de la evidencia, aislamiento entre empresas— tienen pruebas automatizadas: **239 casos pasan**. La revisión final encontró que el SRS original se había quedado atrás del sistema (13 defectos, el más grave con tres valores distintos para el umbral de la IA); se corrigieron en la versión 1.1. La lección es clara: un documento de requisitos solo sirve si evoluciona junto con el código.

### 2.3 Inteligencia artificial
La IA aporta valor real **solo cuando está controlada**. El asistente responde con cita de documento, página y cláusula y **se abstiene cuando no tiene sustento**: en la evaluación final respondió correctamente 3 de 4 preguntas legales y se abstuvo correctamente en 2 de 2 preguntas ajenas, con un tiempo de respuesta de 3.43 segundos en el percentil 90. El mayor aprendizaje fue que **la calibración debe hacerse con los datos reales del usuario**: con normas mexicanas reales, el umbral de 0.75 hacía que el asistente casi nunca respondiera; medir la similitud de preguntas con y sin respuesta permitió fijarlo en 0.55 con un margen claro. El costo también quedó controlado: el tope de uso limita el gasto a un máximo de 68 pesos por organización al mes.

### 2.4 Arquitectura y operación
La arquitectura de **un solo servidor con Docker y Caddy** fue la decisión correcta para esta etapa: cuesta 12 dólares al mes, se instala desde cero en unos 45 minutos y soporta holgadamente a los primeros clientes (usa 780 MB de 2 GB). Su límite también está claro: no tiene alta disponibilidad, por lo que el SLA propuesto es de 99.0% y no de 99.9%. La operación es verificable: 13 de 13 respaldos nocturnos sin error, 2 de 2 pruebas semanales de restauración exitosas y una restauración real que toma unos 20 segundos. La instalación desde cero en el servidor reveló dos errores que las pruebas no detectaban, lo que confirma la importancia de probar contra la misma base de datos que producción.

### 2.5 Costos y sostenibilidad
El proyecto **es financieramente sostenible con condiciones**. La infraestructura y la IA cuestan menos de 500 pesos al mes; una sola clínica que pague 490 pesos las cubre. El costo dominante es el **soporte humano** (alrededor del 76% del costo mensual), por lo que el punto de equilibrio está en **11 clientes que paguen**. Con la rampa supuesta y tres meses de piloto gratuito por cliente, el primer año termina con pérdida, lo cual es normal para un servicio en etapa de piloto; la inversión inicial para operar con clientes reales se estima en 39,790 pesos, de los cuales la revisión legal del catálogo es la partida más importante fuera del trabajo del equipo.

### 2.6 Gestión del proyecto
Los **diez hitos del plan se cerraron**, dos con retraso o resultado parcial (la auditoría de requisitos con IA sin métricas numéricas y la calibración de la IA, resuelta al final). La gestión tuvo aciertos claros: la auditoría temprana del sistema, el traspaso de liderazgo y la cobertura de una ausencia sin detener el proyecto, y el control del costo de la IA. Sus debilidades también son claras: **no se validó el producto con PYMEs reales**, la integración del código dependió de una sola cuenta y el registro de riesgos no se revisó periódicamente, lo que permitió que dos riesgos previsibles se materializaran al final.

## 3. Respuesta a la pregunta central de la materia
> ¿El equipo entiende el ciclo completo de gestión de un proyecto de software y puede preparar el proyecto para su transición?

Sí. El proyecto recorrió **iniciación** (charter, factibilidad), **planeación** (alcance, requisitos, cronograma, recursos, riesgos), **ejecución** (diseño, construcción, auditoría), **monitoreo y control** (cambio de liderazgo, gestión de hallazgos, cambios de alcance) y **cierre** (revisión documental, costos, SLA, evaluación, lecciones y transferencia). Cada etapa dejó evidencia en el repositorio, y la transferencia indica qué hacer en la primera semana, el primer mes y los siguientes tres meses.

## 4. Recomendación final al comité
1. **Aceptar el cierre formal** de la fase académica con los entregables y limitaciones documentados.
2. Si se decide continuar, iniciar un **piloto gratuito de tres meses con tres PYMEs** (una clínica dental, un consultorio y un comercio), después de atender tres acciones inmediatas: rotar la clave de IA, activar una copia de respaldos fuera del servidor y activar el monitoreo externo.
3. **No invertir en alta disponibilidad ni en nuevas funciones antes de validar** que los clientes pagarían por el servicio: esa es la pregunta más importante que el proyecto deja abierta.

## 5. Cierre
Lexi Compliance pasó de una idea en septiembre a un sistema en producción en noviembre. Lo más valioso que deja el proyecto no es solo el software, sino la forma de trabajar que el equipo aprendió en el camino: medir antes de prometer, auditar antes de publicar, documentar al mismo ritmo que se construye y validar con el usuario antes de construir de más.
