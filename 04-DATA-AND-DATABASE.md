# Data & Database Design

## Overview

The system uses PostgreSQL 16 as the primary data store. The schema follows a **Resource-Scoped RBAC** pattern where access control is defined at the project level.

**Key Design Decisions:**
- UUIDs for all primary keys (no sequential IDs exposed)
- Soft deletes with scheduled permanent deletion
- Encrypted values stored as text (encryption happens at application layer)
- Comprehensive indexing for query performance

---

## Main Entities

### Users

Represents authenticated users. Links Firebase authentication (external identity) to internal user records.

**Key attributes:**
- Firebase UID (external identifier)
- Email (unique)
- Platform role (USER or PLATFORM_ADMIN)
- Account status and timestamps

### Workflows

Personal organization containers. Each user has their own workflows to organize projects. Workflows are **not shared** between users.

**Key attributes:**
- Owner user reference
- Name (unique per user)
- Display order for UI sorting
- Optional icon and color

### Projects

The core collaboration unit. Multiple users can access the same project with different roles.

**Key attributes:**
- Name and description
- Creator reference
- Archive status and deletion schedule
- Timestamps

### Project Memberships

Defines user access to projects. The junction table that enables role-based access control.

**Key attributes:**
- Project and user references
- Role (OWNER, ADMIN, MEMBER, VIEWER)
- Inviter reference and join timestamp

### Secrets

Encrypted key-value pairs within projects. The secret key is unique within a project.

**Key attributes:**
- Project reference
- Secret key (unique within project)
- Encrypted value
- Description and metadata
- Expiration and rotation settings

### Secret Versions

Maintains history of secret values. Each update creates a new version.

**Key attributes:**
- Secret reference
- Version number (sequential per secret)
- Encrypted value snapshot
- Change note and creator

### Audit Logs

Immutable record of all system actions for compliance and security.

**Key attributes:**
- Action type and resource details
- Actor (user) reference
- Before/after state (JSONB)
- Request metadata (IP, user agent)
- Timestamp

---

## Entity Relationships

```mermaid
erDiagram
    USERS ||--o{ WORKFLOWS : owns
    USERS ||--o{ PROJECT_MEMBERSHIPS : has
    USERS ||--o{ SECRETS : creates
    USERS ||--o{ AUDIT_LOGS : generates
    
    WORKFLOWS ||--o{ WORKFLOW_PROJECTS : contains
    
    PROJECTS ||--o{ WORKFLOW_PROJECTS : "organized in"
    PROJECTS ||--o{ PROJECT_MEMBERSHIPS : has
    PROJECTS ||--o{ SECRETS : contains
    PROJECTS ||--o{ PROJECT_INVITATIONS : has
    
    SECRETS ||--o{ SECRET_VERSIONS : has
```

---

## Relationship Details

### User → Projects (Many-to-Many)

Users access projects through **project_memberships**. A user can be a member of many projects, and a project can have many members.

### User → Workflows (One-to-Many)

Each user has their own workflows. Workflows are personal and not shared.

### Workflow → Projects (Many-to-Many)

Projects can appear in multiple users' workflows through **workflow_projects**. Each user organizes the same project in their own way.

### Project → Secrets (One-to-Many)

Secrets belong to exactly one project. Deleting a project cascades to delete its secrets.

### Secret → Versions (One-to-Many)

Each secret maintains a version history. The current value is also stored on the secrets table for performance.

---

## Important Constraints

| Constraint | Purpose |
|------------|---------|
| Users email must be unique | Prevent duplicate accounts |
| Workflow name unique per user | Allow same name across users |
| Secret key unique per project | Allow same key in different projects |
| One project membership per user-project pair | Prevent duplicate memberships |

## Data Flow

Understanding how data flows through the Cloud Secrets Manager system.

### Request Flow Overview

Requests flow through the system in the following pattern:

1. **Client Request** → Frontend
2. **Frontend** → API Gateway (JWT validation)
3. **API Gateway** → Service
4. **Service** → Database/External Services
5. **Service** → Pub/Sub (events)
6. **Pub/Sub** → Other Services (async)
7. **Service** → Frontend (response)
8. **SSE** → Frontend (real-time updates)

### Creating a Secret

Complete flow for creating a new secret:

```mermaid
sequenceDiagram
    participant User as User
    participant UI as React UI
    participant SecretSvc as Secret Service
    participant Encrypt as Encryption Service
    participant DB as PostgreSQL
    participant PubSub as Google Pub/Sub
    participant AuditSvc as Audit Service
    participant NotifSvc as Notification Service
    participant Redis as Redis Cache
    
    User->>UI: Create secret form
    UI->>UI: Validate input
    UI->>SecretSvc: POST /api/secrets<br/>(JWT token)
    SecretSvc->>SecretSvc: Validate JWT
    SecretSvc->>SecretSvc: Check permissions
    SecretSvc->>Encrypt: Encrypt secret<br/>(AES-256-GCM)
    Encrypt-->>SecretSvc: Encrypted value
    SecretSvc->>DB: INSERT secret
    DB-->>SecretSvc: Secret saved
    SecretSvc->>PubSub: Publish SECRET_CREATED event
    SecretSvc->>Redis: Cache secret metadata
    SecretSvc-->>UI: 201 Created
    UI-->>User: Success message
    
    PubSub->>AuditSvc: SECRET_CREATED event
    AuditSvc->>DB: INSERT audit log
    AuditSvc->>AuditSvc: Update analytics
    
    PubSub->>NotifSvc: SECRET_CREATED event
    NotifSvc->>DB: INSERT notification
    NotifSvc->>NotifSvc: Check user preferences
    NotifSvc->>NotifSvc: Send email (if enabled)
    NotifSvc->>UI: SSE notification
    UI-->>User: Real-time notification
```

### Reading a Secret

Flow for retrieving and decrypting a secret:

```mermaid
sequenceDiagram
    participant User as User
    participant UI as React UI
    participant SecretSvc as Secret Service
    participant Redis as Redis Cache
    participant DB as PostgreSQL
    participant Encrypt as Encryption Service
    
    User->>UI: Click "View Secret"
    UI->>SecretSvc: GET /api/secrets/{id}<br/>(JWT token)
    SecretSvc->>SecretSvc: Validate JWT
    SecretSvc->>SecretSvc: Check permissions
    SecretSvc->>Redis: Check cache
    alt Cache Hit
        Redis-->>SecretSvc: Cached metadata
    else Cache Miss
        SecretSvc->>DB: SELECT secret
        DB-->>SecretSvc: Encrypted secret
        SecretSvc->>Redis: Cache metadata
    end
    SecretSvc->>Encrypt: Decrypt secret
    Encrypt-->>SecretSvc: Decrypted value
    SecretSvc->>DB: INSERT audit log (access)
    SecretSvc->>PubSub: Publish SECRET_ACCESSED event
    SecretSvc-->>UI: Secret data
    UI-->>User: Display secret
```

### Authentication Flow

User authentication process:

```mermaid
sequenceDiagram
    participant User as User
    participant UI as React UI
    participant Firebase as Firebase Auth
    participant SecretSvc as Secret Service
    participant DB as PostgreSQL
    participant Redis as Redis Cache
    
    User->>UI: Click "Sign in with Google"
    UI->>Firebase: OAuth flow
    Firebase-->>UI: ID token
    UI->>SecretSvc: POST /api/auth/login<br/>(ID token)
    SecretSvc->>Firebase: Verify ID token
    Firebase-->>SecretSvc: User info
    SecretSvc->>DB: Find or create user
    SecretSvc->>SecretSvc: Generate JWT
    SecretSvc->>Redis: Store refresh token
    SecretSvc-->>UI: Access token + Refresh token
    UI->>UI: Store tokens
    UI-->>User: Redirect to dashboard
```

### Event Processing Flow

How events flow through the system:

```mermaid
graph LR
    subgraph Producer["Event Producer"]
        SecretSvc[Secret Service]
    end
    
    subgraph Bus["Event Bus"]
        Topic[Pub/Sub Topic<br/>notifications-events]
        Sub1[Subscription 1<br/>audit-service]
        Sub2[Subscription 2<br/>notification-service]
    end
    
    subgraph Consumers["Event Consumers"]
        AuditSvc[Audit Service]
        NotifSvc[Notification Service]
    end
    
    SecretSvc -->|Publish| Topic
    Topic -->|Deliver| Sub1
    Topic -->|Deliver| Sub2
    Sub1 -->|Consume| AuditSvc
    Sub2 -->|Consume| NotifSvc
```

### Real-Time Notification Flow

Server-Sent Events (SSE) for real-time updates:

```mermaid
sequenceDiagram
    participant User as User
    participant UI as React UI
    participant NotifSvc as Notification Service
    participant SSE as SSE Service
    participant PubSub as Google Pub/Sub
    
    User->>UI: Open notifications page
    UI->>NotifSvc: GET /api/notifications/stream<br/>(JWT token)
    NotifSvc->>SSE: Create SSE connection
    SSE-->>UI: SSE connection established
    
    PubSub->>NotifSvc: New notification event
    NotifSvc->>NotifSvc: Process notification
    NotifSvc->>SSE: Send notification
    SSE-->>UI: SSE event: notification
    UI->>UI: Update UI
    UI-->>User: Show notification
```

### Error Handling Flow

How errors are handled:

```mermaid
sequenceDiagram
    participant User as User
    participant UI as React UI
    participant Service as Backend Service
    participant Handler as Exception Handler
    participant Logger as Logger
    
    User->>UI: Make request
    UI->>Service: API call
    Service->>Service: Process request
    alt Error Occurs
        Service->>Handler: Throw exception
        Handler->>Logger: Log error
        Handler->>Handler: Format error response
        Handler-->>UI: Error response (4xx/5xx)
        UI->>UI: Handle error
        UI-->>User: Show error message
    else Success
        Service-->>UI: Success response
        UI-->>User: Show success
    end
```

### Database Transaction Flow

Transaction management for critical operations:

```mermaid
sequenceDiagram
    participant Service as Service
    participant TX as Transaction Manager
    participant DB as Database
    
    Service->>TX: Begin transaction
    TX->>DB: BEGIN
    Service->>DB: INSERT/UPDATE
    Service->>DB: INSERT/UPDATE
    alt All Operations Success
        Service->>TX: Commit
        TX->>DB: COMMIT
        DB-->>TX: Committed
        TX-->>Service: Success
    else Error Occurs
        Service->>TX: Rollback
        TX->>DB: ROLLBACK
        DB-->>TX: Rolled back
        TX-->>Service: Error
    end
```

### Caching Flow

How caching works:

```mermaid
sequenceDiagram
    participant Service as Service
    participant Redis as Redis Cache
    participant DB as Database
    
    Service->>Redis: GET key
    alt Cache Hit
        Redis-->>Service: Cached value
    else Cache Miss
        Service->>DB: Query database
        DB-->>Service: Data
        Service->>Redis: SET key (TTL)
        Service->>Service: Return data
    end
```

---

**Next:** [Request Flows →](./05-REQUEST-FLOWS.md)
