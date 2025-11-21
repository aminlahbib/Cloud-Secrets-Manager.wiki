# Workflow

## 1. Authentication Flow

```
┌─────────┐                    ┌──────────────┐
│ Client  │                    │ Secret       │
│         │                    │ Service      │
└────┬────┘                    └──────┬───────┘
     │                                │
     │ 1. POST /auth/login            │
     │    {idToken}                   │
     ├───────────────────────────────▶│
     │                                │
     │                                │ 2. Validate Google ID token
     │                                │    (Firebase Admin SDK)
     │                                │
     │                                │ 3. Generate JWT tokens
     │                                │
     │ 4. Response: {accessToken,     │
     │              refreshToken}     │
     │◀───────────────────────────────┤
     │                                │
```

## 2. Create Secret Flow

```
┌─────────-┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Client   │    │ Secret       │    │ Secrets DB   │    │ Audit        │
│          │    │ Service      │    │              │    │ Service      │
└────┬──-──┘    └──────┬───────┘    └──────┬───────┘    └──────┬───────┘
     │                 │                   │                   │
     │ 1. POST /api/   │                   │                   │
     │    secrets      │                   │                   │
     │    + JWT        │                   │                   │
     ├───────────-────▶│                   │                   │
     │                 │                   │                   │
     │                 │ 2. Validate JWT   │                   │
     │                 │    & Check RBAC   │                   │
     │                 │                   │                   │
     │                 │ 3. Encrypt secret │                   │
     │                 │    (AES-256)      │                   │
     │                 │                   │                   │
     │                 │ 4. Store in DB    │                   │
     │                 ├──────────────────▶│                   │
     │                 │                   │                   │
     │                 │ 5. Send audit     │                   │
     │                 │    event          │                   │
     │                 ├──────────────────────────────────────▶│
     │                 │                   │                   │
     │                 │ 6. Response:      │                   │
     │                 │    Success        │                   │
     │◀────────────────┤                   │                   │
     │                 │                   │                   │
```

## 3. Retrieve Secret Flow

```
┌───────-──┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Client   │    │ Secret       │    │ Secrets DB   │    │ Audit        │
│          │    │ Service      │    │              │    │ Service      │
└────┬─-───┘    └──────┬───────┘    └──────┬───────┘    └──────┬───────┘
     │                 │                   │                   │
     │ 1. GET /api/    │                   │                   │
     │    secrets/key  │                   │                   │
     │    + JWT        │                   │                   │
     ├────────────-───▶│                   │                   │
     │                 │                   │                   │
     │                 │ 2. Validate JWT   │                   │
     │                 │    & Check READ   │                   │
     │                 │    permission     │                   │
     │                 │                   │                   │
     │                 │ 3. Fetch from DB  │                   │
     │                 ├──────────────────▶│                   │
     │                 │                   │                   │
     │                 │ 4. Decrypt secret │                   │
     │                 │    (AES-256)      │                   │
     │                 │                   │                   │
     │                 │ 5. Log audit      │                   │
     │                 │    event          │                   │
     │                 ├──────────────────────────────────────▶│
     │                 │                   │                   │
     │                 │ 6. Response:      │                   │
     │                 │    {key, value}   │                   │
     │◀────────────────┤                   │                   │
     │                 │                   │                   │
```

**Last Updated:** November 21, 2025

