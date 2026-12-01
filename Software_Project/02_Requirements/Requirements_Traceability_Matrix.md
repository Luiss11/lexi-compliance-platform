# Matriz de trazabilidad de requisitos (RTM) — cierre

Reconstruida el 1-dic-2026 contra el código del commit `edd36a0`. Cada fila liga un requisito con su objetivo, caso de uso, componente que lo implementa y la prueba que lo verifica. Las pruebas están en `services/api/tests/` (218 funciones en 21 archivos).

Estado: ✅ implementado y verificado · 🟡 implementado, verificación manual o parcial · ⛔ pendiente

## 1. Requisitos funcionales
| Req. | Objetivo | Caso de uso | Implementación | Verificación | Estado |
|---|---|---|---|---|---|
| FR-001 Inicio de sesión con cookie HttpOnly | SO-06 | UC-001 | `routers/auth.py`, `auth_service.py`, `apps/web/.../login/actions.ts` | `test_auth_flow.py` (11) | ✅ |
| FR-002 Restricción por rol | SO-06 | UC-001 | `core/security.py` (`require_roles`), `apps/web/src/lib/rbac.ts`, `middleware.ts` | `test_tasks.py`, `test_users.py`, `test_documents.py` | ✅ |
| FR-003 Aislamiento por empresa (tenant del token) | SO-06 | UC-001 | Servicios filtran por `tenant_id` del token | `test_assistant.py`, `test_documents.py`, `test_tasks.py`, `test_obligations_load.py` | ✅ |
| FR-004 Cargar PDF con tipo | SO-01 | UC-002 | `routers/documents.py`, `document_service.py` | `test_documents.py` (13) | ✅ |
| FR-005 Rechazar documento duplicado | SO-01 | UC-002 | `document_service.py` (SHA-256) | `test_documents.py` | ✅ |
| FR-006 Extraer, fragmentar e indexar | SO-01 | UC-002 | `rag/parser.py`, `rag/chunker.py`, `rag/indexer.py` | `test_documents.py`; manual en producción (5 PDFs indexados) | ✅ |
| FR-007 Reindexar | SO-01 | UC-002 | `document_service.reindex_document` | `test_documents.py` (reintento) | ✅ |
| FR-008 Listar documentos con estado | SO-01 | UC-002 | `routers/documents.py` | `test_documents.py` | ✅ |
| FR-009 Preguntas en lenguaje natural | SO-02 | UC-003 | `routers/query.py`, `assistant_service.py` | `test_assistant.py` (7) | ✅ |
| FR-010 Responder solo con fragmentos y citar | SO-02 | UC-003 | `rag/answer.py` (`build_citations`) | `test_answer.py` (7) | ✅ |
| FR-011 Abstención bajo el umbral | SO-02 | UC-003 | `rag/guard.py` (`apply_cutoff`) | `test_guard.py` (3), `test_answer.py`; manual 2/2 abstenciones | ✅ |
| FR-012 Crear tarea | SO-03 | UC-004 | `routers/tasks.py`, `task_service.py` | `test_tasks.py` (22), `test_task_codes.py` (4) | ✅ |
| FR-013 Transiciones de un paso | SO-03 | UC-005 | `task_service.change_status` | `test_tasks.py` | ✅ |
| FR-014 Evidencia obligatoria para En revisión | SO-03 | UC-005 | `task_service.change_status` (BR-001) | `test_tasks.py`, `test_evidence.py` | ✅ |
| FR-015 Separación de funciones | SO-03 | UC-005 | `task_service.change_status` (BR-002) | `test_tasks.py` | ✅ |
| FR-016 Eliminar tareas salvo cerradas o con evidencia | SO-03 | UC-012 | `task_service.delete_task` (BR-003) | `test_tasks.py`, `test_task_codes.py` | ✅ |
| FR-017 Evidencia JPG/PNG/PDF ≤ 10 MB por contenido | SO-04 | UC-006 | `evidence_service.py` (`_detect`) | `test_evidence.py` (13) | ✅ |
| FR-018 SHA-256 inmutable | SO-04 | UC-006 | `evidence_service.py`, `hashing.py` | `test_evidence.py`, `test_hashing.py` (2) | ✅ |
| FR-019 Rechazar duplicado en la misma tarea | SO-04 | UC-006 | `evidence_service.py` | `test_evidence.py` | ✅ (sin restricción única en BD, H-07) |
| FR-020 Verificar integridad OK/TAMPERED/MISSING | SO-04 | UC-007 | `evidence_service.verify_evidence` | `test_evidence.py`; prueba de restauración verifica cada SHA-256 | ✅ |
| FR-021 Veredicto consultivo de la IA | SO-04 | UC-007 | `evidence_review_service.py` | `test_audit_review.py` (19) | ✅ |
| FR-022 Proponer hasta 8 tareas con cita | SO-03 | UC-008 | `gap_service.py`, `agents/supervisor.py` | `test_gaps.py` (23), `test_supervisor.py` | ✅ |
| FR-023 Aceptar propuestas | SO-03 | UC-008 | `gap_service.py` | `test_gaps.py` | ✅ |
| FR-024 Descartar sin volver a sugerir | SO-03 | UC-008 | `gap_service.py` (BR-009) | `test_gaps.py` | ✅ |
| FR-025 Puntaje explicable | SO-05 | UC-009 | `report_service.py` (BR-004, BR-005) | `test_reports.py` (12) | ✅ |
| FR-026 Alertas | SO-05 | UC-009 | `report_service.py` | `test_reports.py` | ✅ |
| FR-027 Expediente sellado | SO-05 | UC-010 | `report_service.py`, `tools/verify_dossier.py` | `test_reports.py` | ✅ |
| FR-028 Bitácora | SO-05 | UC-011 | `audit_service.py`, `routers/audit.py` | `test_audit_review.py` | ✅ (tabla creada por migración desde el 6-nov) |
| FR-029 Bloqueo por intentos fallidos | SO-06 | UC-001 | `core/limits.py`, `routers/auth.py` | `test_limits.py` (11) | ✅ |
| FR-030 Catálogo de obligaciones por giro | SO-03 | UC-004 | `obligations_catalog.py`, `obligations_service.py`, `data/obligations.json` | `test_obligations_catalog.py` (12), `test_obligations_load.py` (13) | ✅ |
| FR-031 Gestión de usuarios | SO-06 | — | `routers/users.py`, `users_service.py`, `tenant_service.py` | `test_users.py` (23), `test_tenant_service.py` (4) | ✅ |
| FR-032 Página pública | — | — | `apps/web/src/app/page.tsx`, `middleware.ts` | Manual (curl `/` 200; con sesión → `/panel`) | 🟡 |
| FR-033 Desactivar IA por empresa | SO-06 | — | — | — | ⛔ |

## 2. Requisitos de IA
| Req. | Implementación | Verificación | Estado |
|---|---|---|---|
| AIR-001 Respuesta solo con fragmentos | `rag/answer.py` | `test_answer.py` | ✅ |
| AIR-002 Abstención con umbral 0.55 | `rag/guard.py`, `RAG_COSINE_CUTOFF` | `test_guard.py`; calibración manual 26-nov | ✅ |
| AIR-003 El servidor verifica la cita | `rag/answer.build_citations` | `test_answer.py` | ✅ |
| AIR-004 Revisión de evidencia con IA | `evidence_review_service.py` | `test_audit_review.py` | ✅ |
| AIR-005 No revisar evidencia alterada | `evidence_review_service.py` | `test_audit_review.py` | ✅ |
| AIR-006 Agente solo propone obligaciones reales | `gap_service.py` | `test_gaps.py`; métrica con un profesional **pendiente** | 🟡 |
| AIR-007 Topes de uso de IA | `core/limits.py` | `test_limits.py` | ✅ |

## 3. Requisitos no funcionales
| Req. | Verificación | Resultado | Estado |
|---|---|---|---|
| NFR-001 Asistente ≤ 4 s (p90) | Medición en producción, 1-dic | Mediana 1.95 s, p90 3.43 s, máx. 3.86 s | ✅ (falta prueba con concurrencia) |
| NFR-002 Contraseñas con hash; token en cookie HttpOnly | Revisión de código; `test_auth_flow.py`; curl en producción | bcrypt costo 12; cookie `Secure; HttpOnly` | ✅ |
| NFR-003 Privacidad por empresa | Pruebas de aislamiento | Ver FR-003 | ✅ |
| NFR-004 Evidencia inmutable | `test_evidence.py`, `restore-test.sh` | Alteración detectada | ✅ |
| NFR-005 Trazabilidad en bitácora | `test_audit_review.py` | — | ✅ |
| NFR-006 Disponibilidad parcial sin IA | `test_assistant.py` (falla de IA); incidente real 26-nov | Sin IA, el resto siguió operando | ✅ |
| NFR-007 Evidencia en ≤ 4 clics | Manual de usuario, cap. 5 | Sin prueba con 3 usuarios | 🟡 |
| NFR-008 Sin claves en el repositorio | `.gitignore`, revisión del historial | Sin claves; la de OpenAI se expuso fuera del repo (riesgo OP-02) | 🟡 |
| NFR-009 Levantar con un comando | `docker compose up -d --build` | Probado en servidor limpio el 18-nov | ✅ |
| NFR-010 Pruebas automatizadas | `pytest` | 218 funciones; sin integración PostgreSQL | 🟡 |
| NFR-011 Expediente imprimible | Impresión a PDF | `Ejemplo_Expediente_Auditoria_2026-10-13.pdf` | ✅ |
| NFR-012 Disponibilidad ≥ 99.0% | Monitoreo externo | Monitoreo pendiente | ⛔ |
| NFR-013 Respaldos RPO 24 h / RTO 4 h | `backup.sh`, `restore-test.sh` (cron) | Restauración probada; restauración real en el servidor en ~20 s (18-nov) | ✅ |
| NFR-014 Revisión de arranque | `test_startup_check.py` (7) | — | ✅ |
| NFR-015 Solo puertos 80/443 | Escaneo externo | 5432, 6333, 8000 y 3000 cerrados | ✅ |

## 4. Resumen
| Tipo | Total | ✅ | 🟡 | ⛔ |
|---|---|---|---|---|
| Funcionales | 33 | 31 | 1 | 1 |
| IA | 7 | 6 | 1 | 0 |
| No funcionales | 15 | 11 | 3 | 1 |
| **Total** | **55** | **48 (87%)** | **5** | **2** |
