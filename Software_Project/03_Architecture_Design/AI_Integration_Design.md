# Diseño de integración de IA

Actualiza la propuesta de integración de IA del Project Planning Package (sección 10) y la arquitectura de IA del SDD V1.1 (sección 9) con lo construido y medido.

## 1. Principio
**La IA lee, busca y sugiere; una persona decide.** Ninguna salida del modelo cambia el estado de una tarea ni aprueba una evidencia (BR-008).

## 2. Funciones de IA
| Función | Propósito | Entrada | Procesamiento | Salida | Control humano |
|---|---|---|---|---|---|
| Asistente legal (RAG) | Resolver dudas normativas sin inventar | Pregunta + fragmentos indexados de la empresa | Embedding → búsqueda en Qdrant filtrada por empresa → híbrido 0.7·coseno + 0.3·BM25 → abstención si coseno < 0.55 → el modelo redacta solo con los fragmentos → el servidor verifica cada cita | Respuesta con documento, página y cláusula, o abstención | El usuario abre el documento citado |
| Agente de vacíos normativos | Detectar obligaciones sin tarea | Documentos externos (ley, norma, reglamento, contrato) + tareas existentes | 6 búsquedas orientadas a obligaciones; el modelo propone en JSON; el servidor verifica cita literal, verbo de obligación y duplicados | Hasta 8 propuestas con prioridad y fecha (7–365 días) | El gestor acepta o descarta; lo descartado no vuelve |
| Revisión de evidencias | Detectar evidencia que no corresponde a la tarea | Foto o PDF + descripción de la tarea | Visión para imágenes, texto para PDF; rechaza archivos alterados | Veredicto válida / incompleta / inválida + resumen | Consultivo; el gestor aprueba |

## 3. Modelos y configuración
| Parámetro | Valor en producción | Variable |
|---|---|---|
| Modelo de lenguaje | gpt-4o-mini | `OPENAI_MODEL` |
| Embeddings | text-embedding-3-small (1536 dimensiones) | `EMBEDDING_MODEL` |
| Umbral de abstención | **0.55** | `RAG_COSINE_CUTOFF` |
| Fragmentos a recuperar | 8 | `RAG_TOP_K` |
| Tope por usuario | 30 llamadas/hora | `AI_USER_HOURLY_LIMIT` |
| Tope por organización | 200 llamadas/día | `AI_TENANT_DAILY_LIMIT` |
| Proveedor alterno | Ollama (local), sin costo por token | `LLM_PROVIDER=ollama` |

## 4. Calibración del umbral (26-nov-2026)
El SRS v1.0 lo dejó "provisional en 0.30" y el SDD V1.1 lo fijó en 0.75. Con normativa real cargada (NOM-002-STPS-2010, NOM-004-SSA3-2012, NOM-003-SEGOB-2011, LFPDPPP), el asistente se abstenía casi siempre. Se midió la similitud coseno del mejor fragmento:

| Pregunta | Mejor coseno | ¿Tiene respuesta en los documentos? |
|---|---|---|
| ¿Cada cuánto debemos hacer simulacros de incendio? | 0.777 | Sí |
| ¿Qué debe contener el aviso de privacidad? | 0.721 | Sí |
| ¿De qué color son las señales de ruta de evacuación? | 0.658 | Sí (en una tabla) |
| ¿Cuánto tiempo hay que conservar el expediente clínico? | 0.634 | Sí |
| ¿Cuál es la tasa del IVA en México? | 0.375 | No |
| ¿Cuál es la capital de Francia? | 0.194 | No |

Con 0.55 se separan los dos grupos con margen (0.63 contra 0.38). La herramienta `app.tools.calibrate` del repositorio usa como base el documento de diseño del sistema y **no** aplica a normativa legal; queda como deuda técnica actualizarla.

## 5. Resultados de evaluación
| Métrica | Meta | Resultado | Muestra |
|---|---|---|---|
| Respuestas con cita correcta | ≥ 80% | 75% (3/4) | 4 preguntas legales, 26-nov |
| Abstenciones correctas | 100% | 100% (2/2) | 2 preguntas fuera de dominio |
| Tiempo de respuesta p90 | ≤ 4 s | 3.43 s | 8 preguntas, 1-dic |
| Propuestas del agente consideradas obligaciones reales | ≥ 70% | Sin medir | Requiere revisión de un profesional |
| Falsos positivos de la revisión de evidencias | ≤ 10% | Sin medir | Requiere conjunto de ejemplos |

El fallo conocido (colores de señalización) viene del parser de PDF, que no extrae bien las tablas; no es una alucinación.

## 6. Riesgos y controles
| Riesgo | Control |
|---|---|
| El modelo inventa un artículo | Solo responde con fragmentos recuperados; cita verificada por el servidor; abstención por umbral |
| Propuestas irrelevantes | Solo documentos externos; verbo de obligación; descartes persistentes |
| Evidencia engañosa | Veredicto consultivo; SHA-256; revisión humana |
| Gasto sin control | Topes de uso: máximo $68 MXN por organización al mes |
| Datos a un tercero | Aviso de privacidad; opción de desactivar la IA por empresa **pendiente** (FR-033); alternativa Ollama local |
| Proveedor caído o clave inválida | Error claro; el resto del sistema sigue operando (ocurrió el 26-nov) |

## 7. Costo de la IA
| Acción | Costo (USD) |
|---|---|
| Una pregunta al asistente | 0.00063 |
| Una revisión de evidencia | 0.00035 |
| Un análisis de vacíos | 0.0024 |
| Uso típico por organización al mes | 0.156 (≈ $2.81 MXN) |

Detalle en la hoja *Costo_IA* de [Cost_Projection.xlsx](../01_Project_Management/Cost_Projection.xlsx).
