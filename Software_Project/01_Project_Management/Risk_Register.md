# Registro de riesgos — estado al cierre

Consolida los riesgos técnicos del SDD V1.1 (TR-01 a TR-07), los riesgos de factibilidad e IA del Project Planning Package (sección 10), los hallazgos de la Auditoría del sistema (H-01 a H-12, 17-oct-2026) y los riesgos que aparecieron durante la operación.

Escala: Probabilidad e Impacto Alta / Media / Baja. Estado: **Cerrado** (mitigado y verificado), **Mitigado** (control en su lugar, riesgo residual aceptado), **Abierto** (sin control suficiente).

## 1. Riesgos de proyecto y negocio
| ID | Riesgo | Prob. | Impacto | Mitigación | Dueño | Estado |
|---|---|---|---|---|---|---|
| PR-01 | El producto no resuelve un problema por el que las PYMEs paguen (no hubo entrevistas) | Media | Alta | Piloto gratuito con 3 PYMEs y guía de entrevista ya redactada | Jonathan | **Abierto** |
| PR-02 | Ausencia de un integrante clave (simulada: Yubel, 2–6 nov) | Alta | Media | Traspaso documentado a Yosvanni; guía de operación del backend | Jonathan | Cerrado |
| PR-03 | Cambio de liderazgo a mitad del proyecto | Media | Media | Reunión de traspaso, reporte de estado semanal | Luis / Jonathan | Cerrado |
| PR-04 | Concentración del trabajo de código en una sola cuenta de Git | Alta | Media | Recomendado: ramas y PR por integrante en la siguiente fase | Luis | **Abierto** |
| PR-05 | Documentación dispersa entre Drive, Descargas y repositorio | Alta | Media | Consolidación en `Software_Project/` al cierre | Luis | Cerrado |

## 2. Riesgos técnicos (SDD V1.1)
| ID | Riesgo | Prob. | Impacto | Mitigación | Dueño | Estado |
|---|---|---|---|---|---|---|
| TR-01 | PDFs escaneados sin texto no se pueden indexar | Media | Alta | Se marcan "Requiere revisión"; OCR pendiente | Yubel | Mitigado |
| TR-02 | Límites de tasa del proveedor de IA con muchas consultas | Media | Media | Tope por usuario (30/h) y por organización (200/día) | Yosvanni | Mitigado |
| TR-03 | Cargas grandes que expiran en datos móviles | Baja | Media | Límite de 10 MB por evidencia y 25 MB por PDF | Luis | Mitigado |
| TR-04 | Caída de Qdrant Cloud | Media | Alta | Se reemplazó por Qdrant autoalojado en el mismo servidor + respaldo nocturno del índice | Yubel | Cerrado |
| TR-05 | Fuga de datos entre empresas por falta de filtro | Baja | Alta | tenant_id obligatorio en consultas; pruebas de aislamiento | Yosvanni | Mitigado |
| TR-06 | El parser no reconoce formatos locales de cláusulas ("Fracción II") | Alta | Media | Citas con página siempre; ampliar regex con PDFs reales | Jonathan | Abierto |
| TR-07 | El LLM cita un fragmento que no sostiene la frase | Media | Alta | El servidor verifica que la cita exista; abstención por umbral; muestreo manual | Jonathan | Mitigado |

## 3. Riesgos de IA
| ID | Riesgo | Prob. | Impacto | Mitigación | Estado |
|---|---|---|---|---|---|
| AI-01 | El modelo inventa un artículo | Media | Alta | Solo responde con fragmentos recuperados; abstención con umbral calibrado (0.55) | Mitigado |
| AI-02 | Umbral mal calibrado: el asistente no responde nada | **Ocurrió** (26-nov) | Alta | Calibrado con NOM reales; documentado en `.env.prod.example` | Cerrado |
| AI-03 | Propuestas irrelevantes del agente de vacíos | Media | Media | Solo documentos externos, verbo de obligación, descartes persistentes | Mitigado |
| AI-04 | Datos enviados a un tercero (OpenAI) | Alta | Media | Aviso de privacidad; opción por empresa para desactivar la IA **pendiente** | Abierto |
| AI-05 | Servicio de IA no disponible o clave inválida | **Ocurrió** (26-nov, clave revocada) | Media | El resto del sistema sigue operando; comando `lexi-set-openai-key` para rotar la clave | Mitigado |
| AI-06 | Gasto de IA sin control | Media | Media | Topes de uso; costo máximo conocido de $68 MXN/org/mes | Cerrado |

## 4. Hallazgos de la auditoría del sistema (17-oct-2026)
| ID | Severidad | Hallazgo | Estado al cierre |
|---|---|---|---|
| H-01 | Alta | Secreto JWT con valor público por defecto | **Cerrado**: la API no arranca con secreto débil (pruebas en `test_config_security.py`) |
| H-02 | Media | Contenedores en modo desarrollo; cookie sin `Secure` | **Cerrado**: `docker-compose.prod.yml` con compilación de producción y cookie `Secure; HttpOnly` |
| H-03 | Media | Sin límite de intentos de inicio de sesión | **Cerrado**: bloqueo por cuenta (5) y por IP (20) en 15 min |
| H-04 | Media | Sin tope de uso de IA | **Cerrado**: 30/h por usuario, 200/día por organización |
| H-05 | Media | Código de tarea repetido tras borrar una tarea | **Cerrado**: `test_task_codes.py` |
| H-06 | Media | Pruebas con SQLite no reflejan restricciones de PostgreSQL | **Abierto**: el error del enum `Role` (nov) lo confirmó; recomendadas pruebas de integración con PostgreSQL |
| H-07 | Baja | Duplicado de evidencia sin restricción única en la base | Abierto (bajo riesgo) |
| H-08 | Baja | Bitácora de mejor esfuerzo | Abierto (aceptado) |
| H-09 | Baja | Usuarios demo con contraseña conocida | **Cerrado en producción**: contraseñas nuevas generadas el 18-nov |
| H-10 | Baja | Puertos de PostgreSQL y Qdrant publicados | **Cerrado en producción**: solo 80/443 abiertos (verificado desde fuera) |
| H-11 | Baja | Rutas web no listadas permitidas por defecto | Abierto (la API sí valida permisos) |
| H-12 | Info | El sello del expediente no prueba autoría | Aceptado |

## 5. Riesgos operativos (nuevos)
| ID | Riesgo | Prob. | Impacto | Mitigación | Estado |
|---|---|---|---|---|---|
| OP-01 | Pérdida del único servidor | Baja | Alta | Respaldos nocturnos con prueba semanal; **falta copia fuera del servidor** | Abierto |
| OP-02 | Clave de OpenAI expuesta (se pegó en un chat y en la terminal el 26-nov) | **Ocurrió** | Media | Rotar la clave después de la entrega | Abierto |
| OP-03 | Red con inspección TLS (Fortinet) muestra el sitio como inseguro | Media | Baja | Presentar con datos móviles; no es falla del sistema | Aceptado |
| OP-04 | Sin monitoreo externo: una caída se detecta tarde | Media | Media | Activar UptimeRobot (gratuito) | Abierto |
| OP-05 | Configuración de desarrollo sobrescrita por error (`docker-compose.yml`, 9-nov) | Ocurrió | Media | Restaurado el 18-nov; revisión de cambios antes de integrar | Cerrado |

## 6. Riesgos abiertos que se transfieren
PR-01, PR-04, TR-06, AI-04, H-06, H-07, H-11, OP-01, OP-02 y OP-04. Cada uno tiene una acción en el [Handover_Document](../05_Project_Closure/Handover_Document.md).
