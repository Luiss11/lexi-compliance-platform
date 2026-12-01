# Retrospectiva del equipo

**Formato:** reunión de 45 minutos con los 4 integrantes. Este documento trae un **borrador basado en la evidencia del proyecto**; en la reunión cada integrante confirma, corrige o agrega en las secciones ✍. Al final, todos firman la sección 8.

| Dato | Valor |
|---|---|
| Fecha de la reunión | ✍ |
| Facilitador | ✍ (sugerido: Jonathan, líder desde el 27-oct) |
| Asistentes | Luis, Jonathan, Yubel, Yosvanni |

## 1. ¿Qué funcionó bien?
- Tener un **producto funcionando desde octubre**: permitió descubrir requisitos reales (por ejemplo, que el agente de vacíos necesitaba normativa externa).
- La **auditoría del sistema** como práctica de calidad: los hallazgos se convirtieron en trabajo concreto con identificadores (H-01 a H-12).
- **Roles claros con suplentes**: la ausencia simulada de Yubel se cubrió sin detener el backend.
- **Llegar a producción real** con HTTPS, respaldos verificados y una página pública.
- ✍ Agregar lo que cada integrante considere:

## 2. ¿Cuáles fueron los mayores retos?
- Integrar el trabajo de cuatro personas en un solo repositorio sin un flujo de ramas y Pull Requests.
- La IA: calibrar el umbral, controlar el costo y mantener la clave de OpenAI segura y vigente.
- Mantener la documentación al día mientras el sistema cambiaba rápido.
- Coordinar entregas con horarios de otras materias. ✍
- ✍ Agregar:

## 3. ¿Qué decisiones tuvieron más impacto?
| Decisión | Impacto |
|---|---|
| Construir un prototipo completo antes de formalizar el SRS | Positivo para aprender; negativo para la trazabilidad |
| Hacer la IA siempre consultiva (decide una persona) | Redujo el riesgo legal y simplificó la defensa del proyecto |
| Auditoría de seguridad antes de producción | Evitó exponer un secreto público y la falta de límites |
| Un solo servidor con Docker + Caddy | Costo bajo (12 USD/mes) a cambio de no tener alta disponibilidad |
| Posponer las entrevistas con PYMEs | Liberó tiempo, pero dejó el modelo de negocio sin validar |
| ✍ | |

## 4. ¿Qué haríamos diferente si empezáramos de nuevo?
1. Entrevistar a 3 PYMEs en las dos primeras semanas.
2. Cargar normas reales (NOM, LFPDPPP) desde el primer prototipo del asistente.
3. Trabajar con ramas y Pull Requests desde el primer día.
4. Pruebas contra PostgreSQL real y una instalación desde cero antes de cada entrega.
5. Documentación en el repositorio, actualizada en cada cambio.
6. ✍

## 5. Prácticas de gestión
| Mantener | Mejorar | Dejar de hacer |
|---|---|---|
| Charter con responsable y suplente | Seguimiento semanal del registro de riesgos | Integrar código mediante archivos .zip |
| Auditorías con hallazgos numerados | Estimaciones contrastadas con lo real al cerrar cada hito | Pegar secretos en chats o terminales |
| Traspasos documentados | Reportes de estado con semáforo | Dejar la validación con usuarios sin fecha |
| ADR para decisiones técnicas | Definición de "terminado" que incluya documentación | ✍ |

## 6. Organización y liderazgo
- Con Luis como PM (hasta el 26-oct) el foco estuvo en construir y documentar el diseño; con Jonathan (desde el 27-oct) se reforzaron seguimiento, QA y requisitos, y se coordinó la ausencia de Yubel.
- El cambio de liderazgo funcionó porque se planeó con reunión de traspaso, entrega por escrito del estado y un primer reporte revisado.
- Riesgo observado: la integración técnica siguió concentrada en una sola persona, lo que creó un cuello de botella al final.
- ✍ Opinión de cada integrante sobre el liderazgo:
  - Luis:
  - Jonathan:
  - Yubel:
  - Yosvanni:

## 7. Acciones
| Acción | Responsable | Fecha |
|---|---|---|
| Rotar la clave de OpenAI | Luis | Después de la presentación |
| Decidir si el servidor se conserva para el piloto o se destruye | Equipo | ✍ |
| Entregar reflexiones individuales | Cada integrante | ✍ |

## 8. Firmas
| Integrante | Firma |
|---|---|
| Luis Angel Simental Gutiérrez | |
| Jonathan Martin García Coronel | |
| Yubel Mitzu Regalado Bailón | |
| Yosvanni Bañuelos Flores | |
