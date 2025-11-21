# How It Works

## System Architecture

The system is built as **two microservices** that work together:

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Application                       │
│              (curl, Postman, Web UI, CLI)                   │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        │ HTTPS / REST API
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               ▼
┌──────────────────┐          ┌──────────────────┐
│  Secret Service  │          │  Audit Service   │
│   (Port 8080)    │          │   (Port 8081)    │
│                  │          │                  │
│ • JWT Auth       │          │ • Audit Logger   │
│ • Encryption     │─────────▶│ • Query API      │
│ • CRUD Ops       │  REST    │ • Compliance     │
│ • RBAC           │          │                  │
└────────┬─────────┘          └────────┬─────────┘
         │                             │
         │                             │
         ▼                             ▼
┌──────────────────┐          ┌──────────────────┐
│   Secrets DB     │          │   Audit DB       │
│  (PostgreSQL)    │          │  (PostgreSQL)    │
│                  │          │                  │
│ • Encrypted      │          │ • Audit Logs     │
│   Secrets        │          │ • Events         │
│ • Metadata       │          │ • Timestamps     │
└──────────────────┘          └──────────────────┘
```

## Component Breakdown

### 1. Secret Service (Port 8080)

The primary service that handles all secret operations:

- **REST API Endpoints**:

  **Authentication:**
  - `POST /api/auth/login` - Authenticate with Google ID token and get JWT tokens
  - `POST /api/auth/refresh` - Refresh access token using refresh token

  **Secret Management:**
  - `POST /api/secrets` - Create a new secret
  - `GET /api/secrets/{key}` - Retrieve a secret
  - `PUT /api/secrets/{key}` - Update a secret
  - `DELETE /api/secrets/{key}` - Delete a secret

  **Secret Versioning:**
  - `GET /api/secrets/{key}/versions` - Get all versions of a secret
  - `GET /api/secrets/{key}/versions/{versionNumber}` - Get specific version
  - `POST /api/secrets/{key}/rollback/{versionNumber}` - Rollback to specific version

  **Admin Operations:**
  - `POST /api/admin/users` - Create a new user
  - `GET /api/admin/users/{email}` - Get user by email
  - `POST /api/admin/users/{uid}/roles` - Set user roles
  - `POST /api/admin/users/{uid}/permissions` - Set user permissions

  **Setup (Temporary):**
  - `POST /api/setup/create-admin` - Create initial admin user
  - `POST /api/setup/create-user` - Create test user

- **Responsibilities**:
  - JWT token generation and validation
  - Request authentication and authorization
  - Secret encryption before storage
  - Secret decryption on retrieval
  - RBAC permission checks
  - Sending audit events to Audit Service

### 2. Audit Service (Port 8081)

Handles all audit logging and compliance:

- **REST API Endpoints**:
  - `POST /api/audit/log` - Receive audit events (internal)
  - `GET /api/audit` - Query audit logs (admin)
  - `GET /api/audit/{username}` - Get user-specific logs
  - `GET /api/audit/{secretKey}` - Get secret-specific logs

- **Responsibilities**:
  - Receive and store audit events
  - Provide query endpoints for compliance
  - Generate audit reports
  - Monitor security events

### 3. Databases

- **Secrets Database**:
  - Stores encrypted secret values
  - Stores metadata (key, created_by, timestamps, tags)
  - Stores version history
  - Stores access policies

- **Audit Database**:
  - Stores all audit log entries
  - Tracks: username, action, secret_key, timestamp, IP address
  - Partitioned for performance (monthly partitions)

**Last Updated:** November 21, 2025

