# Cronograma del proyecto — planeado vs. real

El plan original (Project Planning Package v1.0, sección 8) expresaba el cronograma como hitos con dependencias y esfuerzo estimado, porque las fechas las fijaba el profesor. Las fechas reales salen del historial del repositorio y de las fechas de los documentos entregados.

## 1. Hitos
| Hito | Depende de | Responsable | Esfuerzo est. (h) | Estado en oct-15 | Fecha real de cierre | Observación |
|---|---|---|---|---|---|---|
| H1. Equipo, charter y repositorio | — | Luis | 8 | Hecho | 3-sep (repo) / 15-oct (charter) | El charter formal llegó después del código |
| H2. Requisitos y alcance | H1 | Jonathan | 16 | En curso | 15-oct | SRS v1.0 |
| H3. Auditoría de requisitos con LLM | H2 | Jonathan | 30 | Pendiente | 15-oct (paquete) | Las métricas numéricas no se llenaron |
| H4. Diseño de la solución | H2 | Luis, Yubel | 24 | Hecho | 30-sep / 12-oct | SDD v1 y V1.1 |
| H5. Núcleo funcional | H4 | Yubel, Yosvanni | 120 | En curso | 13-oct | Login, documentos, asistente, tareas, evidencias |
| H6. Panel, expediente y auditoría | H5 | Luis | 40 | Hecho | 13-oct | |
| H7. Agente de vacíos y revisión con IA | H5 | Yubel | 40 | Hecho | 13-oct | |
| H8. Calibración con normativa real y catálogo | H7 | Todos | 24 | Pendiente | 3-nov (catálogo) / **26-nov (umbral)** | Retraso: el umbral se calibró solo cuando el asistente dejó de responder con NOM reales |
| H9. Seguridad pre-venta | H5 | Yosvanni | 16 | Pendiente | 3–6-nov | H-01, H-03, H-04 |
| H10. Pruebas, demo y presentación | H6, H8 | Todos | 24 | Pendiente | 18-nov (producción) / 1-dic (cierre) | |

Ruta crítica planeada: H2 → H4 → H5 → H7 → H8 → H10. **El retraso real estuvo en H8**: el catálogo se entregó a tiempo, pero la calibración con normativa real se pospuso y se resolvió hasta el 26-nov.

## 2. Línea de tiempo real
```mermaid
gantt
  title Lexi Compliance — ejecución real (2026)
  dateFormat YYYY-MM-DD
  axisFormat %d-%b
  section Inicio y diseño
  Repositorio y README            :done, 2026-09-03, 1d
  Estudio de factibilidad         :done, 2026-09-09, 3d
  SDD v1 y V1.1                   :done, 2026-09-20, 2026-10-12
  section Construcción
  Núcleo funcional (H5-H7)        :done, 2026-10-01, 2026-10-13
  Charter, SRS, plan, auditoría LLM :done, 2026-10-13, 2026-10-15
  Auditoría del sistema           :done, 2026-10-17, 1d
  section Ajustes
  Cambio de liderazgo y ausencia  :done, 2026-10-27, 2026-11-06
  Seguridad pre-venta (H9)        :done, 2026-11-03, 2026-11-06
  Usuarios y catálogo             :done, 2026-11-03, 2026-11-09
  section Producción y cierre
  Acta de aceptación v1           :milestone, 2026-11-11, 0d
  Despliegue en DigitalOcean      :done, 2026-11-18, 1d
  Landing                         :done, 2026-11-19, 1d
  Calibración del asistente (H8)  :crit, done, 2026-11-26, 1d
  Cierre formal                   :milestone, 2026-12-01, 0d
```

## 3. Desviaciones de calendario
| Desviación | Causa | Efecto | Lección |
|---|---|---|---|
| El código se construyó antes que el SRS formal | El prototipo se usó para descubrir requisitos | La trazabilidad se armó después; varias filas quedaron "TBD" | Documentar requisitos al mismo ritmo que el código |
| H3 sin métricas | Dependía del conjunto de datos del profesor | La auditoría LLM se entregó como procedimiento, sin resultados | Pedir insumos externos al inicio del hito |
| H8 calibración tardía | Las pruebas se hicieron con el SDD como documento de prueba, no con NOM reales | El asistente se abstenía con normativa real hasta el 26-nov | Probar con datos reales desde la primera iteración |
| Entrevistas con PYMEs nunca realizadas | Se pospusieron para liberar a Jonathan durante el cambio de liderazgo | Supuestos de negocio sin validar | Agendar la validación como hito con fecha, no como tarea flotante |
