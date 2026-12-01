# Evaluación del desempeño de la gestión del proyecto

Evaluación basada en evidencia: documentos entregados, historial de Git (29 commits del 3-sep al 26-nov), fechas reales de hitos y resultados medidos en producción. Las conclusiones se discutieron en la retrospectiva del equipo (ver Team_Retrospective.md).

## 1. Cumplimiento de objetivos originales
| Objetivo | Meta | Resultado | Evaluación |
|---|---|---|---|
| SO-01 a SO-06 (producto) | Funcionalidad completa | 6/6 cumplidos | ✅ Excelente |
| Producto funcional y documentado | Entrega del trimestre | En producción con HTTPS desde el 18-nov | ✅ |
| Validar con negocios reales | Entrevistas y cuestionario a 10 negocios | No realizado | ❌ |
| Calibrar la IA con normativa real (H8) | Antes de la demo | Hecho el 26-nov, días antes de la presentación | ⚠ Tarde |
| Auditoría de requisitos con LLM con métricas | Precisión, recall, F1 | Procedimiento entregado sin resultados | ⚠ Parcial |

## 2. Cumplimiento de actividades e hitos
- **10 de 10 hitos** (H1–H10) cerrados; **2 con retraso o resultado parcial** (H3 sin métricas, H8 tardío).
- La construcción ocurrió antes que la documentación formal: el núcleo funcional se integró el 12–13 de octubre y el SRS, charter y plan se fecharon el 15 de octubre. Fue eficaz para descubrir requisitos, pero dejó la trazabilidad incompleta hasta el cierre.

## 3. Asignación de recursos y carga de trabajo
- Esfuerzo estimado de **488 h** contra una capacidad de **416 h** (+17%).
- Los roles estaban bien definidos (charter con responsable y suplente) y la suplencia se probó con éxito durante la ausencia simulada de Yubel.
- **Debilidad**: el 100% de los commits figura con la cuenta del PM. El trabajo de los demás se integró mediante archivos comprimidos y documentos en Drive, lo que impide medir la carga real de cada integrante desde el repositorio. En la retrospectiva el equipo reconoció que la integración técnica dependió de una sola persona y acordó repartirla en la siguiente fase.

## 4. Identificación y gestión de riesgos
- Se identificaron riesgos técnicos (TR-01 a TR-07) y de IA desde el SDD; la **auditoría del sistema** (17-oct) fue la práctica más valiosa: encontró 12 hallazgos y los 4 de severidad alta/media de seguridad se cerraron antes de producción.
- Debilidad: el registro de riesgos no tuvo seguimiento periódico. Dos riesgos previsibles se materializaron al final: el umbral de IA mal calibrado y la clave de OpenAI inválida/expuesta.

## 5. Comunicación y colaboración
- Canales definidos (mensajería diaria, reunión semanal, Meet) y un traspaso de liderazgo ordenado con reunión, entrega por escrito y reporte de estado.
- La documentación vivió en tres lugares (Drive, computadoras personales y repositorio) hasta el cierre. La reunión semanal de 30 minutos fue el mecanismo principal de seguimiento; las entregas se revisaron en conjunto antes de enviarlas al profesor.

## 6. Precisión de estimaciones y decisiones de planeación
| Elemento | Estimado | Real | Desviación |
|---|---|---|---|
| Núcleo funcional (H5) | 120 h | Integrado en ~2 semanas | En línea |
| Seguridad pre-venta (H9) | 16 h | 3–6-nov | En línea |
| Calibración (H8) | 24 h, antes de la demo | Resuelta en 1 sesión el 26-nov | Retraso de calendario, no de esfuerzo |
| Gasto de IA | 5 USD/mes | Dentro del presupuesto | ✅ |
| Hospedaje | "Por cotizar" | 12 USD/mes cubiertos con crédito | ✅ |
| Total de horas | 416 h de capacidad | 488 h estimadas | +17% |

## 7. Cambios de alcance y su impacto
5 adiciones (catálogo, bloqueo y topes, despliegue, usuarios, landing) y 1 reducción (DOCX). Las adiciones vinieron de hallazgos de auditoría y de pruebas con documentos reales, por lo que **mejoraron el producto**; su costo fue ~70 h extra concentradas en noviembre y el desplazamiento de las entrevistas con PYMEs.

## 8. Éxitos de gestión
1. **Auditoría temprana del sistema**: convirtió problemas de seguridad latentes en un plan concreto (H-01 a H-12) y se corrigieron los críticos antes de exponer el sistema a internet.
2. **Gestión del cambio de equipo**: el cambio de liderazgo y la ausencia de una integrante clave se planearon con matriz de reasignación, guía de operación y fechas, sin detener el proyecto.
3. **Entrega a producción real y verificable**: HTTPS, respaldos con prueba de restauración automática y revisión de arranque. Pocos proyectos académicos llegan a operar con un SLA medible.
4. **Control de costos de IA**: el tope de uso convirtió un riesgo abierto en un costo máximo conocido ($68 MXN por organización al mes).

## 9. Aspectos a mejorar
1. **Validar con usuarios antes de construir de más**: las entrevistas se pospusieron todo el trimestre; el producto está construido sobre supuestos no probados.
2. **Probar con datos reales desde el inicio**: el asistente se calibró con el documento de diseño del propio sistema, no con normas; se descubrió el problema días antes de la presentación.
3. **Documentar al ritmo del código**: SRS y trazabilidad llegaron después del código y quedaron desfasados.
4. **Trabajo visible en el repositorio**: ramas y Pull Requests por integrante para que la contribución y la revisión queden registradas.
5. **Seguimiento periódico de riesgos**: revisar el registro en cada reunión semanal; la clave de OpenAI expuesta y la configuración sobrescrita se habrían evitado con una lista de verificación.

## 10. Calificación global (autoevaluación propuesta)
| Dimensión | 1–5 |
|---|---|
| Alcance y calidad del producto | 5 |
| Calendario | 4 |
| Costos | 5 |
| Riesgos | 3 |
| Comunicación y colaboración | 4 |
| Validación con stakeholders | 2 |
