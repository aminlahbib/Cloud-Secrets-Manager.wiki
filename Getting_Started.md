# Getting Started

## Prerequisites

- **Java 21** or higher
- **Maven 3.9+**
- **Docker** and **Docker Compose**
- **Git**
- **PostgreSQL 16+** (optional, Docker Compose includes it)

## Quick Start with Docker Compose

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/cloud-secrets-manager.git
   cd cloud-secrets-manager
   ```

2. **Start all services**:
   ```bash
   docker-compose up --build
   ```

   This starts:
   - Secret Service on `http://localhost:8080`
   - Audit Service on `http://localhost:8081`
   - PostgreSQL databases for secrets and audit

3. **Test the API**:
   ```bash
   # 1. Authenticate (get Google ID token first)
   curl -X POST http://localhost:8080/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"idToken": "YOUR_GOOGLE_ID_TOKEN"}'
   
   # Response: {"accessToken": "...", "refreshToken": "..."}
   
   # 2. Create a secret
   curl -X POST http://localhost:8080/api/secrets \
     -H "Authorization: Bearer <ACCESS_TOKEN>" \
     -H "Content-Type: application/json" \
     -d '{"key": "db.password", "value": "mySecret123"}'
   
   # 3. Retrieve a secret
   curl -X GET http://localhost:8080/api/secrets/db.password \
     -H "Authorization: Bearer <ACCESS_TOKEN>"
   
   # 4. View audit logs
   curl -X GET http://localhost:8081/api/audit \
     -H "Authorization: Bearer <ACCESS_TOKEN>"
   ```

## Local Development Setup

**Important:** This project requires **Java 21**. If you have Java 24 installed, set JAVA_HOME:

```bash
export JAVA_HOME=/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
export PATH=$JAVA_HOME/bin:$PATH
```

1. **Build the services**:
   ```bash
   cd apps/backend/secret-service
   ./mvnw clean install
   
   cd ../audit-service
   ./mvnw clean install
   ```

2. **Configure environment variables**:
   ```bash
   # secret-service/.env
   SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/secrets
   SPRING_DATASOURCE_USERNAME=secret_user
   SPRING_DATASOURCE_PASSWORD=secret_pw
   JWT_SECRET=your-secret-key-here
   ENCRYPTION_KEY=your-encryption-key-here
   ```

3. **Start databases**:
   ```bash
   docker-compose up -d secrets-db audit-db
   ```

4. **Run services**:
   ```bash
   # Terminal 1: Secret Service
   cd apps/backend/secret-service
   ./mvnw spring-boot:run
   
   # Terminal 2: Audit Service
   cd apps/backend/audit-service
   ./mvnw spring-boot:run
   ```

**Last Updated:** November 21, 2025

