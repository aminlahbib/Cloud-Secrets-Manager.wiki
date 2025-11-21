# Architecture

## Microservices Design

The system follows **microservices architecture** principles:

- **Service Independence**: Each service can be deployed independently
- **Database per Service**: Separate databases for isolation
- **API Gateway Pattern**: Single entry point (via Ingress in K8s)
- **Event-Driven**: Audit events sent asynchronously
- **Stateless Services**: JWT tokens for stateless authentication

## Security Layers

1. **Network Security**:
   - HTTPS/TLS encryption in transit
   - Network policies in Kubernetes
   - Service-to-service authentication

2. **Application Security**:
   - JWT authentication
   - RBAC authorization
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

**Last Updated:** November 21, 2025

