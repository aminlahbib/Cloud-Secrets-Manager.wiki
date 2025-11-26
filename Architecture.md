# Architecture

## 1. Architecture Philosophy

Cloud Secrets Manager uses **Resource-Scoped RBAC** instead of Global RBAC. This means:

- Users don't have global permissions like "can read all secrets"
- Permissions are scoped to **Projects**
- Users organize projects into personal **Workflows** (folders)
- Collaboration happens at the Project level, not the Workflow level

## 2. Layer Hierarchy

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

## 3. Microservices Design

The system follows **microservices architecture** principles:

- **Service Independence**: Each service can be deployed independently
- **Database per Service**: Separate databases for isolation
- **API Gateway Pattern**: Single entry point (via Ingress in K8s)
- **Event-Driven**: Audit events sent asynchronously
- **Stateless Services**: JWT tokens for stateless authentication

## 4. Data Model (ERD)

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│    User     │       │   Workflow  │       │   Project   │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ id (PK)     │──┐    │ id (PK)     │       │ id (PK)     │
│ firebaseUid │  │    │ userId (FK) │───────│ name        │
│ email       │  │    │ name        │       │ description │
│ displayName │  │    │ isDefault   │       │ createdBy   │
│ platformRole│  │    │ displayOrder│       │ deletedAt   │
│ createdAt   │  │    └─────────────┘       │ isArchived  │
└─────────────┘  │           │              └─────────────┘
                 │           │                     │
                 │           ▼                     │
                 │    ┌─────────────────┐          │
                 │    │ WorkflowProject │          │
                 │    ├─────────────────┤          │
                 │    │ workflowId (FK) │──────────┘
                 │    │ projectId (FK)  │
                 │    │ displayOrder    │
                 │    └─────────────────┘
                 │
                 │    ┌───────────────────┐
                 │    │ ProjectMembership │
                 │    ├───────────────────┤
                 │───▶│ userId (FK)       │
                      │ projectId (FK)    │───────┐
                      │ role              │       │
                      │ invitedBy         │       │
                      └───────────────────┘       │
                                                  │
                 ┌───────────────────┐            │
                 │ ProjectInvitation │            │
                 ├───────────────────┤            │
                 │ projectId (FK)    │────────────┤
                 │ email             │            │
                 │ role              │            │
                 │ token             │            │
                 │ status            │            │
                 └───────────────────┘            │
                                                  │
                      ┌─────────────┐             │
                      │   Secret    │             │
                      ├─────────────┤             │
                      │ id (PK)     │             │
                      │ projectId   │─────────────┘
                      │ secretKey   │
                      │ encryptedVal│───────┐
                      │ createdBy   │       │
                      │ expiresAt   │       │
                      └─────────────┘       │
                                            │
                      ┌───────────────┐     │
                      │ SecretVersion │     │
                      ├───────────────┤     │
                      │ secretId (FK) │─────┘
                      │ versionNumber │
                      │ encryptedValue│
                      │ changeNote    │
                      └───────────────┘
```

## 5. Security Layers

1. **Network Security**:
   - HTTPS/TLS encryption in transit
   - Network policies in Kubernetes
   - Service-to-service authentication

2. **Application Security**:
   - JWT authentication
   - **Resource-Scoped RBAC** (Owner, Admin, Member, Viewer)
   - Input validation
   - SQL injection prevention

3. **Data Security**:
   - Encryption at rest (AES-256)
   - Key management (Vault/KMS in production)
   - Secrets never logged
   - Secure key rotation

4. **Infrastructure Security**:
   - Container security scanning
   - Pod security policies
   - Secrets management (Kubernetes Sealed Secrets)
   - Least privilege access

**Last Updated:** November 2024

