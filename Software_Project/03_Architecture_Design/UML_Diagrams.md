# Diagramas UML

Diagramas en Mermaid (GitHub los dibuja directamente). Reflejan el sistema en producción al 1-dic-2026.

## 1. Casos de uso
```mermaid
flowchart LR
  Admin((Admin))
  Comp((Oficial de<br/>cumplimiento))
  Op((Operador))
  IA[[Servicio de IA]]
  subgraph Lexi Compliance
    UC1([UC-001 Iniciar sesión])
    UC2([UC-002 Cargar documento])
    UC3([UC-003 Consultar asistente])
    UC4([UC-004 Crear tarea / cargar catálogo])
    UC5([UC-005 Mover tarea])
    UC6([UC-006 Subir evidencia])
    UC7([UC-007 Revisar evidencia con IA])
    UC8([UC-008 Analizar vacíos])
    UC9([UC-009 Consultar panel])
    UC10([UC-010 Generar expediente])
    UC11([UC-011 Consultar bitácora])
    UC13([Gestionar usuarios])
  end
  Op --- UC1 & UC3 & UC5 & UC6 & UC9
  Comp --- UC1 & UC2 & UC3 & UC4 & UC5 & UC7 & UC8 & UC9 & UC10 & UC11
  Admin --- UC13
  Admin -.hereda.- Comp
  UC3 --- IA
  UC7 --- IA
  UC8 --- IA
```

## 2. Componentes
```mermaid
flowchart TB
  Browser[Navegador] -->|HTTPS 443| Caddy
  subgraph Servidor DigitalOcean
    Caddy[Caddy<br/>TLS + cabeceras] --> Web[Next.js<br/>páginas y server actions]
    Web -->|HTTP interno| API[FastAPI]
    API --> PG[(PostgreSQL 16)]
    API --> QD[(Qdrant)]
    API --> FS[/Volumen de archivos<br/>evidencias y PDFs/]
    Migrate[Contenedor migrate<br/>prisma migrate deploy] --> PG
  end
  API -->|HTTPS| OpenAI[(OpenAI API)]
  Cron[cron: backup.sh 03:00<br/>restore-test.sh domingos] -.-> PG & QD & FS
```

## 3. Despliegue
```mermaid
flowchart LR
  subgraph Internet
    U[Usuarios]
    LE[Let's Encrypt]
  end
  subgraph "Droplet ubuntu-s-1vcpu-2gb-sfo2 (157.230.135.66)"
    direction TB
    FW{{ufw: solo 22, 80, 443}}
    subgraph "Docker Compose: lexi-prod"
      C[caddy :80 :443]
      W[web :3000]
      A[api :8000]
      P[(postgres :5432)]
      Q[(qdrant :6333)]
    end
    B[/var/backups/lexi<br/>14 días/]
  end
  U --> FW --> C
  LE -. certificado .- C
  C --> W --> A --> P & Q
  A -. respaldos .-> B
```

## 4. Clases del dominio
```mermaid
classDiagram
  class Tenant {
    id
    name
    slug
    sector
  }
  class User {
    id
    name
    email
    passwordHash
    Role role
    active
  }
  class Document {
    id
    title
    category
    DocumentStatus status
    pages
    chunks
    sha256
    storagePath
  }
  class Task {
    id
    code
    title
    description
    Priority priority
    TaskStatus status
    dueDate
    citation
    suggestedByAi
  }
  class EvidenceFile {
    id
    filename
    mimeType
    sizeBytes
    sha256
    aiVerdict
  }
  class EvidenceReview {
    id
    verdict
    summary
    issues
    model
  }
  class AuditLog {
    id
    actorId
    action
    entityType
    entityId
    details
  }
  Tenant "1" --> "*" User
  Tenant "1" --> "*" Document
  Tenant "1" --> "*" Task
  Task "*" --> "0..1" Document : fundamento
  Task "*" --> "0..1" User : responsable
  Task "1" --> "*" EvidenceFile
  EvidenceFile "1" --> "*" EvidenceReview
  Tenant "1" --> "*" AuditLog
```

## 5. Estados de una tarea
```mermaid
stateDiagram-v2
  [*] --> Pendiente
  Pendiente --> EnCurso: responsable o gestor
  EnCurso --> Pendiente
  EnCurso --> EnRevision: requiere ≥1 evidencia (BR-001)
  EnRevision --> EnCurso: gestor rechaza
  EnRevision --> Hecha: gestor distinto de quien subió evidencia (BR-002)
  Hecha --> EnRevision: solo gestor
  Hecha --> [*]
  note right of Hecha: no se puede eliminar (BR-003)
```

## 6. Secuencia: pregunta al asistente
```mermaid
sequenceDiagram
  actor U as Usuario
  participant W as Web (server action)
  participant A as API /query
  participant Q as Qdrant
  participant O as OpenAI
  U->>W: Pregunta
  W->>A: POST /query (token en cabecera)
  A->>A: Tope de uso (30/h usuario, 200/día empresa)
  A->>O: Embedding de la pregunta
  A->>Q: Búsqueda filtrada por empresa (top 24)
  A->>A: Híbrido 0.7·coseno + 0.3·BM25
  alt Coseno máximo < 0.55
    A-->>W: "No se encontró documento de soporte" (sin llamar al LLM)
  else Hay sustento
    A->>O: Redactar solo con los fragmentos
    A->>A: Verificar que cada cita exista
    A-->>W: Respuesta + citas (documento, página, cláusula)
  end
  W-->>U: Respuesta
```

## 7. Secuencia: subir y verificar evidencia
```mermaid
sequenceDiagram
  actor Op as Operador
  participant A as API
  participant FS as Archivos
  participant DB as PostgreSQL
  Op->>A: Subir archivo a tarea En curso
  A->>A: Tipo por contenido (JPG/PNG/PDF), ≤ 10 MB
  A->>A: SHA-256 de los bytes
  A->>DB: ¿Mismo hash en la tarea? → 409 DUPLICATE_EVIDENCE
  A->>FS: Escribir en modo exclusivo
  A->>DB: EvidenceFile + AuditLog
  Note over A,DB: Más tarde, el expediente o el gestor verifica
  A->>FS: Leer archivo y recalcular SHA-256
  A-->>Op: OK / TAMPERED / MISSING
```
