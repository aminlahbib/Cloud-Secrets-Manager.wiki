# What It Does

## Core Capabilities

1. **Secret Management**
   - Store secrets with AES-256 encryption at rest
   - Retrieve secrets securely via REST API
   - Update secrets with automatic versioning
   - Delete secrets with complete audit trail
   - Version history tracking
   - Rollback to previous versions

2. **Authentication & Authorization**
   - Google Cloud Identity Platform integration
   - JWT-based authentication with access and refresh tokens
   - Role-based access control (RBAC) with USER and ADMIN roles
   - Fine-grained permissions (READ, WRITE, DELETE, SHARE, ROTATE)
   - Token refresh mechanism with automatic rotation
   - Permission-based access control

3. **Security Features**
   - AES-256 encryption (GCM mode)
   - Secrets never stored in plaintext
   - Secure key management
   - Google Identity Platform for user management
   - JWT token security
   - Input validation and sanitization

4. **Audit & Compliance**
   - Complete audit log of all operations
   - Track who accessed what and when
   - Separate audit service for isolation
   - Query audit logs by user, secret, or date range
   - Security event monitoring

5. **User Management**
   - Create users via Google Identity Platform
   - Admin endpoints for user management
   - Role and permission assignment
   - User lookup and information retrieval

6. **Versioning & History**
   - Automatic version creation on create/update
   - Complete version history
   - View all versions of a secret
   - Retrieve specific versions
   - Rollback to any previous version

7. **Infrastructure**
   - Docker containerization
   - Kubernetes deployment ready
   - Helm charts for easy deployment
   - CI/CD pipeline with GitHub Actions
   - Health checks and monitoring endpoints
   - Security scanning in CI/CD

8. **Planned Features**
   - Secret expiration and automatic cleanup
   - Scheduled secret rotation
   - Secret sharing between users/teams
   - Tag-based organization
   - Search and filtering
   - Token blacklisting (Redis-based)
   - Rate limiting
   - Vault/KMS integration

**Last Updated:** November 21, 2025

