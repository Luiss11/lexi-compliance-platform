# Alcance y objetivos — Lexi Compliance Platform

Versión de cierre (1-dic-2026). Fuente original: Project Planning & Requirements Package v1.0, secciones 5 y 9.

## 1. Problema de negocio
Las PYMEs de 5 a 50 empleados sin área legal (clínicas, consultorios, comercios, talleres) no saben qué normas les aplican, tienen sus documentos dispersos y no pueden demostrar lo que sí cumplen. Hoy las obligaciones se recuerdan de memoria, la evidencia vive en el celular de cada empleado y una inspección se atiende "a la carrera".

## 2. Solución propuesta
Aplicación web multiempresa que cubre el ciclo completo: **documento → consulta → tarea → evidencia → expediente**. La IA lee, busca y sugiere; una persona decide (ninguna evidencia se aprueba ni tarea se cierra sin un humano).

## 3. Objetivos del producto
| ID | Objetivo | Requisitos | Estado |
|---|---|---|---|
| SO-01 | Centralizar y consultar normativa y contratos | FR-004 a FR-008 | Cumplido |
| SO-02 | Respuestas con cita verificable o abstención | FR-009 a FR-011, AIR-001 a AIR-003 | Cumplido (umbral calibrado a 0.55) |
| SO-03 | Convertir obligaciones en tareas y gestionarlas | FR-012 a FR-016, FR-022 a FR-024 | Cumplido |
| SO-04 | Verificar y conservar evidencia | FR-017 a FR-021, AIR-004, AIR-005 | Cumplido |
| SO-05 | Demostrar cumplimiento ante un auditor | FR-025 a FR-028 | Cumplido |
| SO-06 | Proteger la información de cada empresa | FR-001 a FR-003, NFR-002, NFR-003 | Cumplido |

## 4. Objetivos del proyecto (gestión)
| Objetivo | Resultado |
|---|---|
| Entregar un producto funcional y documentado en el trimestre | Cumplido: sistema en producción con HTTPS desde el 18-nov-2026 |
| Validar el problema con PYMEs reales (entrevistas, cuestionario) | **No cumplido**: quedó pendiente todo el trimestre |
| Medir la calidad de la IA con métricas | Parcial: evaluación manual del asistente (5 preguntas); falta el conjunto de 20 preguntas y las métricas de la auditoría LLM |
| Mantener la documentación versionada en el repositorio | Cumplido al cierre con esta carpeta `Software_Project/` |

## 5. Alcance entregado
| Módulo | Entregado |
|---|---|
| Acceso y roles | Inicio de sesión por organización, 3 roles, aislamiento por empresa, cambio de contraseña, gestión de usuarios (alta, desactivación, restablecimiento) |
| Documentos | Carga de PDF, tipo de documento, indexación, reindexación, detección de duplicados |
| Asistente legal | Búsqueda híbrida (vectores + BM25), respuesta con cita, abstención, tope de uso |
| Obligaciones | Catálogo verificado de 41 obligaciones para 3 giros; carga como tareas sin duplicar |
| Tareas | Tablero de 4 estados, prioridades, fechas, responsables, reglas por rol |
| Evidencias | JPG/PNG/PDF hasta 10 MB, SHA-256, verificación de integridad, revisión consultiva con IA |
| Vacíos normativos | Agente que propone hasta 8 tareas con cita verificada; aceptar o descartar |
| Panel y expediente | Índice de cumplimiento ponderado, alertas, expediente sellado imprimible y JSON |
| Auditoría | Bitácora de acciones importantes con filtros |
| Operación | Producción con Docker + Caddy (HTTPS), respaldos nocturnos con prueba de restauración, revisión de arranque |
| Página pública | Landing en la raíz del sitio con plan piloto |

## 6. Fuera de alcance (sin cambios)
- Aplicación móvil nativa (la web funciona en el celular).
- Cobros, suscripciones y facturación.
- Asesoría legal vinculante: el sistema orienta, no sustituye a un abogado.
- Conexión con sistemas de autoridades o presentación de trámites.
- Notificaciones por correo o mensajería.

## 7. Cambios de alcance durante el proyecto
| # | Cambio | Fecha | Motivo | Impacto |
|---|---|---|---|---|
| 1 | Catálogo de obligaciones por giro pasa de "futuro" a entregado | 3-nov | El agente de vacíos solo con documentos del cliente proponía obligaciones irrelevantes | +16 h; mejora la demo y el valor para el usuario |
| 2 | Bloqueo de cuenta (H-03) y tope de IA (H-04) pasan de "futuro" a entregados | 3-nov | Hallazgos de la auditoría del sistema | +16 h; necesario antes de cualquier uso real |
| 3 | Despliegue con HTTPS y respaldos pasa de "futuro" a entregado | 6–18-nov | Requisito para la entrega final | +24 h; costo de servidor 12 USD/mes |
| 4 | Gestión de usuarios desde la web (nuevo) | 9-nov | Sin ella, el alta de personal requería acceso al servidor | +8 h |
| 5 | Página pública de presentación (nuevo) | 19-nov | Comunicar la propuesta de valor a posibles clientes | +4 h |
| 6 | Aceptación de DOCX eliminada; solo PDF en V1 | 12-oct (SDD V1.1) | Reducir riesgo del parser | Menos alcance, sin impacto en objetivos |
| 7 | Opción para desactivar la IA por empresa: se mantiene pendiente | — | Falta de tiempo | Riesgo de privacidad abierto (ver registro de riesgos) |

## 8. Criterios de éxito del proyecto
1. Sistema funcional accesible por HTTPS → **cumplido**.
2. Toda regla de negocio crítica con prueba automatizada → **cumplido** (218 funciones de prueba en la API).
3. Documentación completa y consistente → **cumplido con esta entrega**.
4. Validación con usuarios reales → **pendiente**, recomendado como primer paso de la siguiente fase.
