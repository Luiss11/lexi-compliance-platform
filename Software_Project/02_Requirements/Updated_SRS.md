# SRS actualizado — Lexi Compliance Platform v1.1

**Versión 1.1 (1-dic-2026).** Este documento **no repite** el SRS v1.0 ([Original_SRS_v1.0.pdf](Original_SRS_v1.0.pdf)); registra los cambios aprobados al cierre. Todo lo que no se menciona aquí sigue vigente tal como está en la v1.0 (introducción, actores, supuestos, FR-002 a FR-028, BR-001 a BR-010, casos de uso UC-001 a UC-012).

## 1. Control de cambios
| Versión | Fecha | Autor | Cambio |
|---|---|---|---|
| 1.0 | 15-oct-2026 | Jonathan (QA), Luis (PM) | Versión inicial |
| 1.1 | 1-dic-2026 | Equipo | Corrige los 13 defectos de [SRS_Audit.md](SRS_Audit.md); agrega requisitos de lo entregado; métricas medidas |

## 2. Requisitos modificados
| ID | Texto v1.1 (sintaxis EARS) | Motivo |
|---|---|---|
| FR-001 | WHEN un usuario envía organización, correo y contraseña válidos, THE SYSTEM SHALL iniciar la sesión con un token en cookie `HttpOnly; Secure; SameSite=Lax` válida 60 minutos | Se agregan atributos de cookie y duración |
| FR-013 | WHEN el usuario autorizado mueve una tarea un solo paso entre Pendiente, En curso, En revisión y Hecho, THE SYSTEM SHALL aceptar el cambio; un Operator solo mueve sus tareas asignadas y no puede cerrar ni reabrir; IF el salto es de más de un estado, THEN THE SYSTEM SHALL devolver `INVALID_TRANSITION` | Defecto #5 (actor ambiguo) |
| FR-017 | THE SYSTEM SHALL aceptar evidencias JPG, PNG o PDF de hasta **10 MB**, decidiendo el tipo por el contenido; los PDF normativos (FR-004) aceptan hasta **25 MB** | Defecto #4 |
| AIR-002 | IF la similitud coseno máxima de los fragmentos recuperados es menor que `RAG_COSINE_CUTOFF` (**0.55**), THEN THE SYSTEM SHALL responder "No se encontró documento de soporte autorizado en la base de conocimiento" sin llamar al modelo | Defecto #1; calibrado el 26-nov con NOM reales: relevantes 0.63–0.78, ajenas ≤ 0.38 |
| NFR-001 | THE SYSTEM SHALL responder al asistente en ≤ 4 s en el percentil 90 con hasta 5 usuarios concurrentes | Defecto #2. **Medido el 1-dic**: mediana 1.95 s, p90 3.43 s, máximo 3.86 s (8 preguntas, 1 usuario) |
| NFR-010 | Toda regla de negocio crítica deberá tener una prueba automatizada; la suite debe incluir pruebas de integración contra PostgreSQL | Defecto #3. Hoy: 218 funciones de prueba en 21 archivos; integración con PostgreSQL **pendiente** |
| ASM-02 | IF un PDF no tiene capa de texto, THEN THE SYSTEM SHALL marcarlo "Requiere revisión" y no indexarlo | Defecto #13 |

## 3. Requisitos nuevos
| ID | Requisito | Actor | Prioridad | Criterio de aceptación | Estado |
|---|---|---|---|---|---|
| FR-029 | IF hay 5 intentos fallidos para una cuenta o 20 desde una IP en 15 minutos, THEN THE SYSTEM SHALL bloquear nuevos intentos hasta que pase la ventana | Sistema | Must | La sexta contraseña incorrecta se rechaza aun si es correcta | Entregado (`test_limits.py`) |
| FR-030 | THE SYSTEM SHALL ofrecer un catálogo de obligaciones por giro (clínicas y consultorios, comercios) con norma y artículo, y permitir cargarlas como tareas sin duplicarlas | Gestor | Should | Cargar dos veces la misma obligación crea una sola tarea | Entregado: 41 obligaciones, 3 giros (`test_obligations_*.py`) |
| FR-031 | THE SYSTEM SHALL permitir al Admin crear, desactivar y restablecer la contraseña de usuarios de su organización, y a cada usuario cambiar su propia contraseña | Admin, Todos | Must | Un usuario desactivado no puede iniciar sesión | Entregado (`test_users.py`) |
| FR-032 | THE SYSTEM SHALL mostrar una página pública en la raíz del sitio que explique el servicio; WHEN un usuario con sesión la abre, THE SYSTEM SHALL redirigirlo a su panel | Visitante | Could | `/` responde 200 sin sesión y redirige a `/panel` con sesión | Entregado |
| FR-033 | WHERE la organización desactiva la IA, THE SYSTEM SHALL no enviar preguntas, fragmentos ni evidencias al proveedor de IA | Admin | Should | Con la IA desactivada no hay llamadas a OpenAI | **Pendiente** |
| AIR-007 | THE SYSTEM SHALL limitar el uso de IA a 30 llamadas por hora por usuario y 200 por día por organización | Sistema | Must | La llamada 31 en una hora se rechaza con un error claro | Entregado (`test_limits.py`) |
| NFR-012 | THE SYSTEM SHALL estar disponible ≥ 99.0% del tiempo mensual, excluyendo mantenimiento programado | Operación | Should | Monitoreo externo cada 5 min | Comprometido en el SLA; monitoreo **pendiente** |
| NFR-013 | THE SYSTEM SHALL respaldar diariamente base de datos, evidencias e índice, con RPO ≤ 24 h y RTO ≤ 4 h, y probar la restauración cada semana | Operación | Must | `restore-test.sh` termina con "RESTAURACIÓN PROBADA" | Entregado |
| NFR-014 | IF falta una variable crítica en producción (secreto JWT seguro, contraseña de base no de desarrollo, clave de IA, carpeta de evidencias escribible), THEN THE SYSTEM SHALL negarse a arrancar y listar qué falta | Sistema | Must | Arranque con `.env.prod` incompleto falla con mensaje | Entregado (`test_startup_check.py`) |
| NFR-015 | THE SYSTEM SHALL publicar únicamente los puertos 80 y 443; base de datos, buscador vectorial y API solo son accesibles en la red interna | Operación | Must | Escaneo externo de 5432, 6333, 8000 y 3000 los reporta cerrados | Entregado (verificado el 18-nov) |

## 4. Priorización vigente (MoSCoW)
- **Must**: FR-001 a FR-004, FR-006, FR-008 a FR-015, FR-017, FR-018, FR-020, FR-025, FR-027 a FR-029, FR-031, AIR-001 a AIR-003, AIR-005, AIR-007, NFR-002 a NFR-005, NFR-013 a NFR-015.
- **Should**: FR-005, FR-007, FR-016, FR-019, FR-021 a FR-024, FR-026, FR-030, FR-033, AIR-004, AIR-006, NFR-001, NFR-006 a NFR-012.
- **Could**: FR-032.
- **Won't (esta versión)**: app móvil nativa, cobros, notificaciones, trámites con autoridades, OCR.

## 5. Métricas de calidad de la IA (resultado de cierre)
Evaluación manual en producción, 26-nov-2026, 5 documentos indexados:
| Pregunta | Esperado | Resultado |
|---|---|---|
| Simulacros de incendio | Cita NOM-002-STPS-2010 | ✅ Respuesta correcta con cita (5.7) |
| Conservación del expediente clínico | Cita NOM-004-SSA3-2012 | ✅ "Mínimo 5 años" con cita (5.4) |
| Contenido del aviso de privacidad | Cita LFPDPPP art. 15/16 | ✅ Lista del art. 15 |
| Colores de señales de evacuación | Cita NOM-003-SEGOB-2011 | ❌ Abstención: la información está en una tabla que el parser no extrae bien |
| Tasa del IVA / receta del pozole | Abstención | ✅ Abstención correcta (2 de 2) |

Resultado: **75% de respuestas con cita correcta** (3/4) y **100% de abstenciones correctas** (2/2). La muestra es pequeña; el conjunto de 20 preguntas de NFR-001 sigue pendiente.
