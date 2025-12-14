# Architecture

## Overall Design

Cloud Secrets Manager follows a **microservices architecture** with three backend services, a React single-page application frontend, and supporting infrastructure services.

**Design Principles:**
- Separation of concerns — each service has a single responsibility
- Event-driven communication — loose coupling via asynchronous messaging
- Security by design — zero-trust with encryption at rest and in transit
- Observability first — built-in metrics, logging, and tracing

## Layer Hierarchy

```
┌─────────────────────────────────────────────────────────────────┐
│                        PLATFORM LAYER                           │
│  (Platform Admins - system-wide management, audit, compliance)  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        USER LAYER                               │
│  (Individual users with their own workflows)                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      WORKFLOW LAYER                             │
│  (Personal organization - like folders, NOT shared)             │
│  Example: "Work", "Personal", "Side Projects"                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       PROJECT LAYER                             │
│  (Collaborative - this is where sharing/permissions happen)     │
│  Example: "Backend Services", "Mobile App Config"               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        SECRET LAYER                             │
│  (Individual secrets within a project)                          │
│  Example: "API_KEY", "DB_PASSWORD", "JWT_SECRET"                │
└─────────────────────────────────────────────────────────────────┘
```

## System Components

### Frontend

**React SPA** — A TypeScript-based single-page application providing the user interface. Communicates with the backend exclusively via REST APIs with JWT authentication.

### Backend Services

**Secret Service (Port 8080)** — The core API handling all business logic:
- User authentication and session management
- Project and workflow CRUD operations
- Secret encryption, storage, and retrieval
- Access control enforcement
- Event publishing

**Audit Service (Port 8081)** — Dedicated logging service:
- Receives audit events from Secret Service
- Stores immutable audit records
- Provides query APIs for audit logs
- Generates compliance reports

**Notification Service (Port 8082)** — Handles user communications:
- Subscribes to event messages
- Sends email notifications
- Creates in-app notifications
- Manages notification preferences

### Data Stores

**PostgreSQL** — Primary relational database storing users, projects, secrets, and audit logs. Secrets are stored encrypted; the database never sees plaintext values.

**Redis** — In-memory store for session management and token blacklisting.

**Google Pub/Sub** — Message broker for asynchronous event communication between services.

---

## Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[React SPA]
    end
    
    subgraph "API Layer"
        GW[API Gateway / Ingress]
    end
    
    subgraph "Service Layer"
        SS[Secret Service]
        AS[Audit Service]
        NS[Notification Service]
    end
    
    subgraph "Data Layer"
        PG[(PostgreSQL)]
        REDIS[(Redis)]
        PUBSUB[Pub/Sub]
    end
    
    subgraph "External Services"
        FIREBASE[Firebase Auth]
        EMAIL[SendGrid]
    end
    
    WEB --> GW
    GW --> SS
    SS --> PG
    SS --> REDIS
    SS --> FIREBASE
    SS --> PUBSUB
    SS --> AS
    
    PUBSUB --> NS
    NS --> PG
    NS --> EMAIL
    
    AS --> PG
```

---

## Communication Patterns

### Synchronous (REST)

| From | To | Purpose |
|------|----|---------|
| Frontend | Secret Service | All user-initiated actions |
| Secret Service | Audit Service | Recording audit events |
| Secret Service | Firebase | Token validation |

**Protocol:** HTTPS with JSON payloads  
**Authentication:** JWT Bearer tokens

### Asynchronous (Pub/Sub)

| Publisher | Subscriber | Events |
|-----------|------------|--------|
| Secret Service | Notification Service | Secret events, invitations |

**Topics:**
- `secret-events` — Secret CRUD operations
- `notification-events` — Triggers for user notifications

---

## Security Architecture

### Authentication Flow

```mermaid
sequenceDiagram
    participant User as User
    participant UI as Frontend
    participant Firebase as Firebase Auth
    participant SecretSvc as Secret Service
    participant DB as Database
    participant Redis as Redis
    
    User->>UI: Sign in
    UI->>Firebase: OAuth flow
    Firebase-->>UI: ID token
    UI->>SecretSvc: POST /api/auth/login<br/>(ID token)
    SecretSvc->>Firebase: Verify ID token
    Firebase-->>SecretSvc: User verified
    SecretSvc->>DB: Find/create user
    SecretSvc->>SecretSvc: Generate JWT
    SecretSvc->>Redis: Store refresh token
    SecretSvc-->>UI: Access + Refresh tokens
    UI->>UI: Store tokens securely
```

1. User authenticates via Firebase (Google OAuth)
2. Frontend receives Firebase ID token
3. Backend validates token with Firebase Admin SDK
4. Backend issues short-lived access token (15 minutes)
5. Refresh tokens extend sessions without re-authentication
---
### Authorization Model

- **Platform Roles** — USER or PLATFORM_ADMIN (system-wide)
- **Project Roles** — OWNER, ADMIN, MEMBER, VIEWER (per-project)
- **Custom Claims** — Stored in Firebase tokens for authorization decisions
### Authorization Architecture

**Permission Model:**

```mermaid
graph TB
    subgraph Roles["Roles"]
        Owner[Owner<br/>Full Control]
        Admin[Admin<br/>Manage Secrets & Members]
        Member[Member<br/>Create & Edit Secrets]
        Viewer[Viewer<br/>Read Only]
        Auditor[Auditor<br/>View + Audit Logs]
    end
    
    subgraph Resources["Resources"]
        Project[Project]
        Secret[Secret]
        Member[Team Member]
        Audit[Audit Log]
    end
    
    Owner -->|All| Project
    Owner -->|All| Secret
    Owner -->|All| Member
    Owner -->|All| Audit
    
    Admin -->|Read/Write| Project
    Admin -->|All| Secret
    Admin -->|Manage| Member
    Admin -->|Read| Audit
    
    Member -->|Read| Project
    Member -->|Create/Edit| Secret
    Member -->|Read| Member
    Member -->|None| Audit
    
    Viewer -->|Read| Project
    Viewer -->|Read| Secret
    Viewer -->|Read| Member
    Viewer -->|None| Audit
    
    Auditor -->|Read| Project
    Auditor -->|Read| Secret
    Auditor -->|Read| Member
    Auditor -->|Read| Audit
```
 --- 
### Encryption

- **At Rest** — AES-256-GCM for secret values
- **In Transit** — TLS 1.3 for all communications
- **Key Management** — Encryption keys stored in Google Secret Manager


#### Secret Encryption Flow

```mermaid
sequenceDiagram
    participant User as User
    participant Service as Secret Service
    participant Encrypt as Encryption Service
    participant KeyMgr as Key Manager
    participant DB as Database
    
    User->>Service: Create secret
    Service->>KeyMgr: Get encryption key
    KeyMgr-->>Service: Encryption key
    Service->>Encrypt: Encrypt secret<br/>(AES-256-GCM)
    Encrypt-->>Service: Encrypted value
    Service->>DB: Store encrypted secret
    DB-->>Service: Stored
    Service-->>User: Success
```

#### Key Management

- **Key Storage**: Google Secret Manager
- **Key Rotation**: Manual or automated
- **Key Access**: Service account with minimal permissions
- **Key Versioning**: Support for key rotation


## Access Control Flow

```mermaid
sequenceDiagram
    participant User as User
    participant UI as Frontend
    participant Service as Service
    participant Auth as Auth Service
    participant DB as Database
    
    User->>UI: Request resource
    UI->>Service: API call + JWT
    Service->>Auth: Validate JWT
    Auth-->>Service: User info
    Service->>DB: Check permissions
    DB-->>Service: User role
    alt Has Permission
        Service->>Service: Process request
        Service-->>UI: Success
    else No Permission
        Service-->>UI: 403 Forbidden
    end
```

---

## Scalability Considerations

**Horizontal Scaling:**
- All services are stateless and can run multiple replicas
- Kubernetes handles load balancing and auto-scaling
- PostgreSQL uses Cloud SQL with read replicas for scaling reads

**Event-Driven Decoupling:**
- Pub/Sub provides message buffering during traffic spikes
- Notification processing doesn't block API responses
- Services can be scaled independently based on load

---

**Next:** [Data & Database →](./04-DATA-AND-DATABASE.md)
