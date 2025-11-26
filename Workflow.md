# Workflows (Personal Organization)

## 1. Concept

Workflows are **personal containers** for organizing projects. They are:

- **Per-user**: Each user has their own workflows
- **Not shared**: When you invite someone to a project, they don't see your workflow
- **Flexible**: Users can create, rename, reorder, and delete workflows
- **Auto-created**: Every user gets "My Workflow" on signup

## 2. Visualization

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW VISUALIZATION                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    User A's View                         │    │
│  │                                                          │    │
│  │  📁 My Workflow (auto-created, default)                  │    │
│  │      └── 📦 Personal API Keys                            │    │
│  │                                                          │    │
│  │  📁 Work                                                 │    │
│  │      ├── 📦 Backend Services (Owner)                     │    │
│  │      └── 📦 Frontend Config (Admin)                      │    │
│  │                                                          │    │
│  │  📁 Side Projects                                        │    │
│  │      └── 📦 Startup MVP (Owner)                          │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    User B's View                         │    │
│  │         (invited to "Backend Services" by User A)        │    │
│  │                                                          │    │
│  │  📁 My Workflow                                          │    │
│  │      └── 📦 My Personal Stuff                            │    │
│  │                                                          │    │
│  │  📁 Team Work                                            │    │
│  │      └── 📦 Backend Services (Member) ← Same project!    │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  KEY: Same project, different personal organization              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Projects vs Workflows

| Feature | Workflow | Project |
|---------|----------|---------|
| **Purpose** | Personal Organization | Collaboration & Secret Storage |
| **Shared?** | ❌ No (Private to user) | ✅ Yes (Shared with team) |
| **Contains** | Projects | Secrets |
| **Roles** | None (User owns their view) | Owner, Admin, Member, Viewer |
| **Example** | "Work", "Personal" | "Backend API", "iOS App" |

---

# Technical Workflows

## 1. Authentication Flow

```
┌─────────┐                    ┌──────────────┐
│ Client  │                    │ Secret       │
│         │                    │ Service      │
└────┬────┘                    └──────┬───────┘
     │                                │
     │ 1. POST /api/auth/login        │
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
     │    projects/    │                   │                   │
     │    {id}/secrets │                   │                   │
     │    + JWT        │                   │                   │
     ├───────────-────▶│                   │                   │
     │                 │                   │                   │
     │                 │ 2. Validate JWT   │                   │
     │                 │    & Check RBAC   │                   │
     │                 │    (Project Role) │                   │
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
     │    projects/    │                   │                   │
     │    {id}/secrets/│                   │                   │
     │    {key} + JWT  │                   │                   │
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

**Last Updated:** November 2025
