# Diseño de base de datos

Diagrama entidad-relación original: [Database_Design_ER_original.pdf](Database_Design_ER_original.pdf) (19-oct-2026). Este documento lo actualiza con el esquema vigente en `apps/web/prisma/schema.prisma` (dueño del esquema según ADR-0002).

## 1. Motor y convenciones
- PostgreSQL 16 con la extensión pgvector disponible (imagen `pgvector/pgvector:pg16`).
- Migraciones solo con Prisma (`prisma migrate deploy`), ejecutadas por el contenedor `migrate` antes de arrancar la web.
- Identificadores `cuid()` (Prisma) o UUID (API). Fechas en `TIMESTAMP(3)`.
- Toda tabla de negocio tiene `tenantId` directa o indirectamente (evidencias a través de su tarea).

## 2. Diagrama ER vigente
```mermaid
erDiagram
  tenants ||--o{ users : tiene
  tenants ||--o{ documents : carga
  tenants ||--o{ tasks : gestiona
  documents |o--o{ tasks : fundamenta
  users |o--o{ tasks : "es responsable de"
  tasks ||--o{ evidence_files : "tiene"
  users ||--o{ evidence_files : sube
  evidence_files ||--o{ evidence_reviews : "revisada por IA"
  tenants ||--o{ audit_logs : registra
  tenants {
    string id PK
    string name
    string slug UK
    string sector
    datetime createdAt
  }
  users {
    string id PK
    string tenantId FK
    string name
    string email
    string passwordHash
    Role role
    bool active
  }
  documents {
    string id PK
    string tenantId FK
    string title
    string category
    DocumentStatus status
    int pages
    int chunks
    string sha256
    string storagePath
  }
  tasks {
    string id PK
    string code
    string tenantId FK
    string documentId FK
    string assigneeId FK
    string title
    TaskStatus status
    Priority priority
    datetime dueDate
    string citation
    bool suggestedByAi
  }
  evidence_files {
    string id PK
    string taskId FK
    string uploadedById FK
    string filename
    string mimeType
    int sizeBytes
    string sha256
    string aiVerdict
  }
  evidence_reviews {
    string id PK
    string evidenceId
    string tenantId
    string verdict
    text summary
    jsonb issues
    string model
  }
  audit_logs {
    string id PK
    string tenantId
    string actorId
    string action
    string entityType
    string entityId
    jsonb details
  }
```

## 3. Enumeraciones
| Enum | Valores |
|---|---|
| Role | ADMIN, COMPLIANCE, OPERATOR |
| DocumentStatus | UPLOADED, PROCESSING, INDEXED, NEEDS_REVIEW, ERROR |
| TaskStatus | BACKLOG, IN_PROGRESS, IN_REVIEW, DONE |
| Priority | ALTA, MEDIA, BAJA |

## 4. Restricciones e índices
| Tabla | Restricción / índice | Para qué |
|---|---|---|
| tenants | `slug` único | Identificador de inicio de sesión |
| users | único (`tenantId`, `email`) | El mismo correo puede existir en dos empresas |
| tasks | único (`tenantId`, `code`) | Códigos TSK-### sin repetir por empresa (H-05) |
| tasks | índice (`tenantId`, `status`) | Tablero y panel |
| documents | índice `tenantId` | Lista por empresa |
| evidence_files | índice `sha256` | Detección de duplicados |
| audit_logs | índice (`tenantId`, `createdAt`) | Bitácora paginada |
| evidence_reviews | índice `evidenceId` | Historial de revisiones |

## 5. Migraciones
| Migración | Fecha | Contenido |
|---|---|---|
| `20261013033143_init` | 13-oct | Tablas base: tenants, users, documents, tasks, evidence_files |
| `20261103190000_user_active` | 3-nov | Columna `users.active` (desactivar usuarios) |
| `20261106120000_audit_tables` | 6-nov | `audit_logs` y `evidence_reviews` con `IF NOT EXISTS` |

**Hallazgo de cierre**: `audit_logs` y `evidence_reviews` existían en `schema.prisma` pero ninguna migración los creaba; en las bases de desarrollo se habían creado a mano. En un servidor nuevo, la bitácora fallaba sin avisar. Se corrigió con la tercera migración antes del despliegue.

## 6. Datos fuera de PostgreSQL
| Dato | Dónde | Respaldo |
|---|---|---|
| Vectores de fragmentos (1536 dimensiones, coseno) | Qdrant, colección `lexi_chunks`, payload con `tenant_id`, documento, página, cláusula y texto | `qdrant.tar.gz` nocturno |
| PDFs normativos | `/data/storage/<empresa>/documents/<id>.pdf` | `storage.tar.gz` nocturno |
| Evidencias | `/data/storage/<empresa>/evidence/<id>.<ext>` | `storage.tar.gz` nocturno, verificado contra el SHA-256 de la base |

## 7. Retención y privacidad
- Evidencias y bitácora no se borran desde la aplicación (BR-006).
- Respaldos: 14 días en el servidor.
- Datos personales: nombre y correo de usuarios; los documentos y evidencias pueden contener datos de terceros (pacientes, empleados). Aplica la LFPDPPP; ver el SLA, sección 8.
