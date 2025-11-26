# Key Features

See [README.md](../Cloud%20Secrets%20Manager/README.md) for a concise feature list, or continue reading for detailed feature documentation.

## Authentication & Authorization

- **Google Cloud Identity Platform Integration** - Enterprise-grade user authentication
  - Firebase Admin SDK integration
  - Google ID token validation
  - User management via Google Identity Platform
  - No local user database (all users in Google Cloud)

- **JWT Authentication** - Secure token-based authentication
  - Access tokens (15-minute expiration)
  - Refresh tokens (7-day expiration)
  - Token rotation on refresh
  - Stateless authentication

- **Resource-Scoped RBAC** - Fine-grained permissions per project
  - **Roles**: Owner, Admin, Member, Viewer
  - **Scope**: Permissions apply only to the specific project
  - **No Global Admins**: Access is determined by project membership
  - **Least Privilege**: Users only see what they are invited to

## Organization & Collaboration

- **Personal Workflows** - Organize projects your way
  - Create custom workflows (folders) like "Work", "Personal"
  - Private to each user
  - Does not affect how others see the project

- **Project-Based Collaboration** - Share secrets securely
  - Invite users to projects via email
  - Assign roles (Owner, Admin, Member, Viewer)
  - Revoke access instantly
  - Transfer ownership capabilities

## Secret Management

- **Secret CRUD Operations** - Complete secret lifecycle management
  - `POST /api/secrets` - Create a new secret
  - `GET /api/secrets/{key}` - Retrieve a secret
  - `PUT /api/secrets/{key}` - Update a secret
  - `DELETE /api/secrets/{key}` - Delete a secret

- **Secret Versioning** - Track all changes with complete version history
  - Automatic version creation on create/update
  - `GET /api/secrets/{key}/versions` - Get all versions
  - `GET /api/secrets/{key}/versions/{versionNumber}` - Get specific version
  - Version metadata (version number, created date, created by)

- **Secret Rollback** - Revert to previous secret versions
  - `POST /api/secrets/{key}/rollback/{versionNumber}` - Rollback to specific version
  - Creates new version for rollback (maintains history)
  - Full audit trail of rollback operations

- **AES-256 Encryption** - Encryption at rest for all secrets
  - AES/GCM/NoPadding mode
  - Secrets never stored in plaintext
  - Secure key management
  - Automatic encryption/decryption

## User & Admin Management

- **Admin Endpoints** - Complete user management API
  - `POST /api/admin/users` - Create new users
  - `GET /api/admin/users/{email}` - Get user by email
  - `POST /api/admin/users/{uid}/roles` - Set user roles
  - `POST /api/admin/users/{uid}/permissions` - Set user permissions

- **Setup Endpoints** - Initial setup and testing
  - `POST /api/setup/create-admin` - Create initial admin user
  - `POST /api/setup/create-user` - Create test users
  - Configurable enable/disable for security

## Audit & Compliance

- **Complete Audit Logging** - Full audit trail of all operations
  - All secret operations logged (CREATE, READ, UPDATE, DELETE)
  - User tracking (who did what)
  - Timestamp tracking (when it happened)
  - Secret key tracking (what was accessed)
  - IP address tracking

- **Audit Service** - Dedicated microservice for audit logs
  - `POST /api/audit/log` - Receive audit events (internal)
  - `GET /api/audit` - Query all audit logs (admin)
  - `GET /api/audit/{username}` - Get user-specific logs
  - `GET /api/audit/{secretKey}` - Get secret-specific logs
  - Separate audit database for isolation

## Infrastructure & DevOps

- **Docker Support** - Fully containerized application
  - Multi-stage Docker builds
  - Docker Compose for local development
  - Optimized image sizes

- **Kubernetes Deployment** - Production-ready K8s manifests
  - Deployments for both services
  - Services and Ingress configuration
  - Health probes (liveness & readiness)
  - Resource limits and requests

- **Helm Charts** - Package manager for Kubernetes
  - Complete Helm chart with templates
  - Configurable values
  - Easy deployment and updates

- **CI/CD Pipeline** - GitHub Actions automation
  - Automated builds and tests
  - Docker image building
  - Security scanning (Trivy)
  - Automated deployments

- **Health Checks** - Kubernetes liveness and readiness probes
  - Spring Boot Actuator integration
  - `/actuator/health` endpoints
  - Database connectivity checks

## API & Documentation

- **RESTful API** - Clean, RESTful API design
  - RESTful endpoints
  - JSON request/response format
  - Proper HTTP status codes
  - Error handling

- **OpenAPI/Swagger Documentation** - Interactive API documentation
  - Swagger UI at `/swagger-ui.html`
  - OpenAPI 3.0 specification
  - Endpoint documentation
  - Request/response schemas

- **Postman Collection** - Complete API testing collection
  - All endpoints documented
  - Environment variables
  - Pre-request scripts
  - Test scripts

## Testing

- **Comprehensive Test Suite** - 48 tests passing
  - **Unit Tests** (33 tests):
    - Encryption service tests
    - Secret service tests
    - JWT token provider tests
    - Refresh token service tests
    - Secret version service tests
    - Permission evaluator tests
  - **Integration Tests** (15 tests):
    - Controller integration tests
    - Full CRUD lifecycle tests
    - Versioning tests
    - Authentication tests
  - **Test Coverage**: ~60% (target: 80%+)
  - Testcontainers for integration testing
  - JaCoCo for coverage reporting

## Planned Features (Not Yet Implemented)

- **Secret Expiration** - Automatic expiration and cleanup
- **Automatic Rotation** - Scheduled secret rotation policies
- **Secret Sharing** - Share secrets between users/teams
- **Tagging & Search** - Organize and find secrets easily
- **Vault/KMS Integration** - Enterprise-grade key management (alternative to AES)
- **Token Blacklisting** - Revoke tokens instantly (Redis-based)
- **Rate Limiting** - Prevent brute force attacks
- **Advanced Monitoring** - Prometheus, Grafana, OpenTelemetry dashboards
- **Bulk Operations** - Batch create/update/delete secrets

**Last Updated:** November 21, 2025

