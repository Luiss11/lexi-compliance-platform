# Documento de arquitectura — versión "as-built" (cierre)

El diseño aprobado es el **SDD V1.1** ([Architecture_SDD_v1.1_original.pdf](Architecture_SDD_v1.1_original.pdf), 12-oct-2026). Este documento describe la arquitectura **tal como quedó en producción** y registra cada diferencia con el SDD y su justificación. El detalle de componentes, API y seguridad está en el [Manual_Tecnico.pdf](Manual_Tecnico.pdf).

## 1. Vista general
Aplicación web multiempresa en tres capas, desplegada con Docker Compose en un solo servidor virtual:

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| Proxy | Caddy 2.8 | HTTPS automático (Let's Encrypt), redirección 80→443, cabeceras de seguridad, límite de 26 MB por petición |
| Presentación | Next.js 14 (App Router, TypeScript, Tailwind) | Interfaz por rol, sesión en cookie HttpOnly, server actions; el navegador **nunca** llama a la API |
| Servicios | FastAPI (Python 3.11, async) | Reglas de negocio, RBAC, aislamiento por empresa, IA, bitácora |
| Datos | PostgreSQL 16 (pgvector) | Datos transaccionales; esquema dueño: Prisma (ADR-0002) |
| Búsqueda | Qdrant 1.11 (autoalojado) | Vectores de los fragmentos, filtrados por empresa |
| Archivos | Volumen Docker `/data/storage` | PDFs normativos y evidencias, ruta `<empresa>/<tipo>/<id>.<ext>` |
| IA externa | OpenAI (gpt-4o-mini, text-embedding-3-small) | Redacción con citas, embeddings, revisión de evidencias |

Diagramas de componentes, despliegue, estados y secuencias: [UML_Diagrams.md](UML_Diagrams.md).

## 2. Decisiones técnicas
| ID | Decisión | Alternativas consideradas | Justificación |
|---|---|---|---|
| ADR-0001 | Monorepo `apps/web` + `services/api` | Repos separados | Equipo de 4, un solo CI y versiones sincronizadas |
| ADR-0002 | Prisma es dueño del esquema; la API lo mapea con SQLAlchemy | Alembic en la API | Una sola fuente de migraciones |
| AD-03 | Búsqueda híbrida: 0.7 × coseno + 0.3 × BM25 | Solo vectores | Las normas se buscan por números exactos ("NOM-004", "5.4"); BM25 los recupera mejor |
| AD-04 | Abstención por umbral sobre el coseno (no sobre el puntaje híbrido) | Umbral híbrido | BM25 no debe "rescatar" un fragmento irrelevante |
| AD-05 | La empresa sale del token, nunca del cuerpo de la petición | Parámetro en la URL | Evita fugas entre empresas (CON-04) |
| AD-06 | Evidencia sellada con SHA-256 al recibirla, archivo escrito en modo exclusivo | Firma digital | Detecta cualquier alteración sin infraestructura de llaves |
| AD-07 | Qdrant **autoalojado** en lugar de Qdrant Cloud | Qdrant Cloud free tier (SDD) | Elimina la dependencia TR-04 y permite respaldarlo junto con la base |
| AD-08 | Un solo servidor con Docker Compose + Caddy | Kubernetes, PaaS | Costo de 12 USD/mes; suficiente para ~25 PYMEs; operable por el equipo |
| AD-09 | Límites de uso en memoria del proceso | Redis | Una sola instancia; se documenta la migración a Redis si se escala |
| AD-10 | Revisión de arranque en producción | Validación manual | La API no arranca con secretos débiles o configuración incompleta |

## 3. Diferencias entre el SDD V1.1 y lo construido
| Tema | SDD V1.1 | Construido | Motivo |
|---|---|---|---|
| Umbral de similitud | 0.75 | **0.55** en producción (0.75 sigue como valor por defecto del código) | Calibrado con NOM reales el 26-nov |
| Buscador vectorial | Qdrant Cloud + fallback pgvector | Qdrant autoalojado | Menos dependencias externas |
| Endpoints | 24 rutas bajo `/rag`, `/agent`, `/audit-logs` | Rutas equivalentes: `/query`, `/compliance`, `/audit`, `/dashboard`, `/reports`, `/users` | Se reorganizaron por módulo al implementar |
| Transición de tareas | `POST /tasks/{id}/transition` | `PATCH /tasks/{id}/status` | Convención REST del equipo |
| Ingesta | PDF | PDF (DOCX descartado) | Igual que el SDD V1.1 |
| Catálogo de obligaciones | No existía | Módulo nuevo con 41 obligaciones | Cambio de alcance (ver Scope_and_Objectives) |
| Despliegue | Por definir | `docker-compose.prod.yml` + Caddy + respaldos | Hallazgo H-02 de la auditoría |
| Prisma en tiempo de ejecución | Web usa Prisma Client | La web solo usa Prisma para migraciones | Toda la lógica de datos vive en la API |

## 4. Seguridad
- **Autenticación**: JWT HS256 de 60 min en cookie `HttpOnly; Secure; SameSite=Lax`; contraseñas con bcrypt (costo 12).
- **Autorización**: 3 roles en la API (`require_roles`) y en la web (middleware).
- **Aislamiento**: `tenant_id` del token en cada consulta; un recurso de otra empresa responde 404.
- **Defensa en profundidad**: bloqueo de login, tope de IA, revisión de arranque, solo puertos 80/443, HSTS.
- Hallazgos de seguridad y su estado: [Risk_Register.md](../01_Project_Management/Risk_Register.md#4-hallazgos-de-la-auditoría-del-sistema-17-oct-2026).

## 5. Calidad y pruebas
- 218 funciones de prueba en 21 archivos (`services/api/tests`), ejecutadas con SQLite en memoria.
- Pendiente: pruebas de integración con PostgreSQL (hallazgo H-06) y pruebas automatizadas de la web.

## 6. Restricciones de la arquitectura actual
1. Un solo servidor: sin alta disponibilidad (punto único de falla).
2. Límites de uso en memoria: se reinician al reiniciar la API y no funcionan con varias réplicas.
3. Sin OCR: los PDFs escaneados no se indexan.
4. El parser no extrae bien tablas de los PDFs (afecta, por ejemplo, la tabla de colores de NOM-003-SEGOB).
