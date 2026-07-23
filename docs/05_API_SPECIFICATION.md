# CodexOps

## API Specification Document

### Autonomous AI Engineering Team

- Project: CodexOps
- Tagline: Autonomous AI Engineering Team
- Backend: FastAPI
- Authentication: Supabase Auth + JWT
- Database: Supabase PostgreSQL
- Realtime: WebSockets
- AI Foundation: OpenAI Codex
- API Style: REST + WebSocket event streaming + async agent execution
- Status: Production-grade API specification draft

---

## 1. API Overview

CodexOps exposes a backend API designed to support an autonomous multi-agent software engineering platform. The API is the control plane for the system. It receives human intent, creates project workflows, dispatches specialized agents, persists execution state, returns status and artifacts, supports realtime visibility, and coordinates review, repair, deployment, and audit events.

The API is designed around a clear principle:

- the frontend is a control surface
- the backend is the execution and orchestration boundary
- the agent layer performs domain-specific reasoning
- the database is the durable source of truth
- OpenAI Codex is the reasoning engine

### API goals

The API must support:

- secure project creation and membership management
- robust orchestration and scheduling of engineering tasks
- run lifecycle management for agent execution
- approval and review checkpoints
- event streaming and human observability
- deployment guidance and artifact retrieval
- stable interface contracts for future integration growth

### API architectural posture

The API is structured as:

- RESTful endpoints for normal CRUD and orchestration flows
- WebSocket channels for live progress and status updates
- asynchronous agent execution endpoints that return immediate run metadata and then push progress events
- OpenAPI-generated schema documentation for design clarity and developer onboarding

### API boundary summary

| Boundary | Responsibility |
| --- | --- |
| Frontend client | UX, control, approval, realtime display |
| FastAPI backend | request validation, auth, orchestration, persistence, eventing |
| Agent execution layer | planner and execution tasks using Codex |
| Supabase Postgres | workflow data and relationships |
| WebSocket stream | runtime task and agent status updates |

---

## 2. REST API Principles

The REST API for CodexOps follows a strict engineering contract model.

### 2.1 Design principles

1. Resource-oriented design
   - Projects, tasks, executions, messages, files, and deployments are first-class resources.

2. Stateless request model
   - Each request carries the information needed to interpret it.

3. Predictable lifecycle states
   - Resources expose explicit states, not ambiguous outcomes.

4. Versioned contracts
   - All public interfaces are versioned through `/v1`.

5. Human-readable errors
   - Error payloads must be structured, actionable, and safe to expose.

6. Security by default
   - Authentication and authorization are required for any project-scoped operation.

7. Event-driven execution
   - Long-running tasks are represented by run records and event streams.

### 2.2 Standard resource conventions

| Resource | Example path |
| --- | --- |
| Organizations | `/v1/organizations` |
| Projects | `/v1/projects` |
| Tasks | `/v1/projects/{project_id}/tasks` |
| Executions | `/v1/projects/{project_id}/executions` |
| Conversations | `/v1/projects/{project_id}/conversations` |
| Messages | `/v1/projects/{project_id}/conversations/{conversation_id}/messages` |
| Files | `/v1/projects/{project_id}/files` |
| Deployments | `/v1/projects/{project_id}/deployments` |
| Notifications | `/v1/users/me/notifications` |

### 2.3 API behavior principles

- idempotent GET requests for safe retrieval
- POST for resource creation
- PATCH for targeted updates
- DELETE only for soft-deletion semantics when supported
- long-running operations return `202 Accepted` with a workflow identity

---

## 3. API Versioning Strategy

The API uses URI-based versioning.

### 3.1 Versioning policy

All API routes are served under:

- `/v1/...` for the current stable contract

### 3.2 Versioning rationale

Versioning is required because:

- agent execution contracts are expected to evolve
- model invocation payloads may change as quality patterns improve
- response shape flexibility is necessary for future runtime capabilities

### 3.3 Backward compatibility strategy

- new fields are additive
- deprecated fields remain readable for a grace period
- breaking changes require a new versioned route

### 3.4 Version metadata

The API response envelope includes the API version for visibility:

```json
{
  "api_version": "v1",
  "request_id": "aacf3d87-339d-42e5-a2c3-454a7d9a43e4",
  "status": "success"
}
```

---

## 4. Authentication Flow

CodexOps uses Supabase Auth as the identity provider and JWT-based authorization in the FastAPI backend.

### 4.1 High-level flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Next.js Frontend
    participant SA as Supabase Auth
    participant BE as FastAPI Backend
    participant DB as Supabase PostgreSQL

    U->>FE: Sign in
    FE->>SA: Request JWT token
    SA-->>FE: Access token + refresh token
    FE->>BE: API request with Authorization header
    BE->>SA: Validate JWT claims
    SA-->>BE: Valid token claims
    BE->>DB: Load authorized project context
    DB-->>BE: Authorized data
    BE-->>FE: Resource response
```

### 4.2 Authentication model

- Frontend authenticates with Supabase Auth.
- Backend verifies the JWT token with Supabase and extracts claims.
- The backend maps claims into internal user identity and session context.
- Project-scoped permissions are enforced through the database and middleware.

### 4.3 Supported authentication methods

| Method | Usage |
| --- | --- |
| Supabase JWT | Standard user session authentication |
| Service token | Internal system-to-system calls |
| Session-scoped token | Short-lived frontend session access |

### 4.4 JWT strategy

JWTs should be:

- short-lived for user sessions
- validated on every protected route
- associated with a `sub` claim identifying the user
- enriched with project and role context where needed by middleware

### 4.5 JWT claims contract

```json
{
  "sub": "6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32",
  "email": "priya@codexops.ai",
  "role": "owner",
  "org_id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
  "exp": 1760000000,
  "iat": 1759990000
}
```

---

## 5. Authorization

Authorization in CodexOps is role-aware and project-scoped.

### 5.1 Authorization model

| Role | Typical capabilities |
| --- | --- |
| owner | full project control, invite/remove members, approve actions |
| admin | manage tasks, executions, settings, reviews |
| member | create and edit tasks, run agents, view project data |
| reviewer | review tasks and artifacts, approve or reject changes |
| viewer | read-only access |

### 5.2 Authorization enforcement points

- router-level permission checks
- service-layer ownership validation
- database-level RLS policies for sensitive resource access

### 5.3 Authorization strategy example

```python
# FastAPI middleware / dependency example
async def require_project_member(project_id: str, current_user: UserContext = Depends(get_current_user)):
    if not await project_service.is_member(project_id, current_user.user_id):
        raise HTTPException(status_code=403, detail="Forbidden")
```

---

## 6. JWT Strategy

### 6.1 JWT handling approach

- use short-lived access tokens issued by Supabase Auth
- validate them in the FastAPI middleware
- map the token identity to application-level user context
- use refresh flow externally to keep the session current

### 6.2 Security rules

- never store JWTs in plain local storage without careful handling
- use secure cookies or secure frontend storage patterns where possible
- reject expired or malformed JWTs with a structured 401 response
- do not put privileged project metadata in tokens unless it is needed and signed

### 6.3 JWT risk posture

JWTs are acceptable here because the identity backend is managed by Supabase and the API boundary is protected. For long-lived automation or internal service communication, a scoped service token is preferred.

---

## 7. Error Handling Standard

CodexOps uses a uniform error envelope for all API failures.

### 7.1 Error envelope

```json
{
  "error": {
    "code": "PROJECT_NOT_FOUND",
    "message": "The requested project could not be found.",
    "request_id": "aacf3d87-339d-42e5-a2c3-454a7d9a43e4",
    "details": {
      "project_id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4"
    }
  }
}
```

### 7.2 Error semantics

| HTTP status | Meaning |
| --- | --- |
| 400 | malformed request or validation failure |
| 401 | authentication missing or invalid |
| 403 | authenticated but unauthorized |
| 404 | resource not found |
| 409 | conflict, such as duplicate membership or running state |
| 422 | request schema invalid |
| 429 | rate limit exceeded |
| 500 | server internal failure |
| 503 | backend dependency currently unavailable |

### 7.3 Error handling policy

- do not leak stack traces to end users
- always include `request_id`
- keep error messages consistent and machine-readable
- distinguish client errors from upstream dependency failures

---

## 8. Response Format Standard

### 8.1 Success envelope

```json
{
  "api_version": "v1",
  "request_id": "aacf3d87-339d-42e5-a2c3-454a7d9a43e4",
  "status": "success",
  "data": {
    "project": {
      "id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
      "name": "CodexOps Demo Builder"
    }
  }
}
```

### 8.2 List response envelope

```json
{
  "api_version": "v1",
  "request_id": "6df2c5f7-5cc2-4ba8-b30c-2c7cd340a3ed",
  "status": "success",
  "data": {
    "items": [],
    "page": 1,
    "page_size": 20,
    "total": 0
  }
}
```

### 8.3 Async run response envelope

```json
{
  "api_version": "v1",
  "request_id": "8c15f9ec-628e-4d0d-bc4d-9d1ea0446cc8",
  "status": "accepted",
  "data": {
    "execution_id": "d44a8eab-8060-4927-a0f1-3f72bff1bf5c",
    "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
    "status": "queued"
  }
}
```

---

## 9. Pagination Strategy

Pagination is required for lists such as tasks, messages, logs, notifications, and files.

### 9.1 Query parameters

| Parameter | Meaning |
| --- | --- |
| `page` | 1-based page number |
| `page_size` | Number of rows per page |
| `sort_by` | Field to order by |
| `sort_order` | asc or desc |
| `cursor` | Optional cursor-based continuation token |

### 9.2 Example

```http
GET /v1/projects/2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4/tasks?page=1&page_size=20&sort_by=created_at&sort_order=desc
```

### 9.3 Response pagination format

```json
{
  "data": {
    "items": [
      {
        "id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
        "title": "Create FastAPI Auth Routes"
      }
    ],
    "page": 1,
    "page_size": 20,
    "total": 34,
    "has_next": true
  }
}
```

---

## 10. Rate Limiting

Rate limiting protects the API from abuse and heavy agent-induced request bursts.

### 10.1 Limits

| Endpoint class | Suggested limit |
| --- | --- |
| auth endpoints | low: 10 req/min per IP |
| general user endpoints | 60 req/min per user |
| AI execution endpoints | 5 req/min per project or per user |
| file upload endpoints | 10 req/min per project |

### 10.2 Rate limit headers

```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 52
X-RateLimit-Reset: 1717070600
```

### 10.3 Rate-limit behavior

When exceeded, the API returns `429 Too Many Requests` with a structured error payload.

---

## 11. API Security

### 11.1 Security posture

The API must enforce the following security controls:

- JWT validation on every protected route
- role-based authorization
- strict request schema validation
- no secret values in query strings
- environment-scoped configuration
- defensive logging without leaking secrets
- rate limiting on sensitive endpoints

### 11.2 Security response pattern

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please retry later.",
    "request_id": "4dc9ff65-b6c5-4d05-8d27-29cf36dd3716"
  }
}
```

---

## 12. API Naming Convention

The API uses a clear resource-first naming convention.

### 12.1 Conventions

- nouns for resources: `projects`, `tasks`, `agents`
- lowercase kebab or snake conventions in route segments depending on implementation consistency
- plural nouns for collections
- verbs only in action-oriented endpoints where the resource is not naturally represented as a CRUD object

### 12.2 Examples

- `GET /v1/projects/{project_id}`
- `POST /v1/projects/{project_id}/tasks`
- `GET /v1/projects/{project_id}/tasks/{task_id}`
- `POST /v1/projects/{project_id}/agents/planner/plan`

---

## 13. Base URLs

### 13.1 Environments

| Environment | Base URL |
| --- | --- |
| Local | `http://localhost:8000/v1` |
| Dev | `https://codexops-dev-api.render.com/v1` |
| Production | `https://api.codexops.ai/v1` |

### 13.2 API host principles

- keep a single stable route root per environment
- expose the OpenAPI schema at `/openapi.json`
- expose docs at `/docs` and `/redoc`

---

## 14. Health APIs

### 14.1 GET /health

- Method: `GET`
- Description: Returns backend liveness and service readiness information.
- Headers: `Accept: application/json`
- Authentication: None
- Request Body: None
- Response Body: Standard health payload
- Example Request:

```http
GET /health
```

- Example Response:

```json
{
  "status": "ok",
  "service": "codexops-api",
  "version": "1.0.0",
  "timestamp": "2026-07-23T10:00:00Z"
}
```

- Error Responses:
  - `500 Internal Server Error`
- Status Codes:
  - `200 OK`

### 14.2 GET /v1/health

- Method: `GET`
- Description: Returns API readiness information, dependency status, and runtime metadata.
- Headers: `Accept: application/json`
- Authentication: None
- Request Body: None
- Response Body:

```json
{
  "service": "codexops-api",
  "status": "ready",
  "database": "ok",
  "auth_provider": "supabase",
  "ai_backend": "codex",
  "timestamp": "2026-07-23T10:00:00Z"
}
```

- Example Request:

```http
GET /v1/health
```

- Error Responses:
  - `503 Service Unavailable`
- Status Codes:
  - `200 OK`
  - `503 Service Unavailable`

---

## 15. Authentication APIs

### 15.1 POST /v1/auth/session

- Method: `POST`
- Description: Create a backend session context for a validated user.
- Headers:
  - `Content-Type: application/json`
  - `Authorization: Bearer {jwt}`
- Authentication: Supabase JWT required
- Request Body:

```json
{
  "provider": "supabase",
  "jwt": "<supabase-access-token>"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "session_id": "95ca9b4e-5ab8-4d6d-aba0-f67d50ee6ab2",
    "user": {
      "id": "6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32",
      "email": "priya@codexops.ai"
    }
  }
}
```

- Example Request:

```http
POST /v1/auth/session
Content-Type: application/json
Authorization: Bearer <token>

{
  "provider": "supabase",
  "jwt": "<supabase-access-token>"
}
```

- Error Responses:
  - `401 Unauthorized`
  - `422 Unprocessable Entity`
- Status Codes:
  - `200 OK`
  - `401 Unauthorized`

### 15.2 POST /v1/auth/logout

- Method: `POST`
- Description: Invalidate the current backend session.
- Headers:
  - `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "logged_out": true
  }
}
```

- Example Request:

```http
POST /v1/auth/logout
Authorization: Bearer <token>
```

- Error Responses:
  - `401 Unauthorized`
- Status Codes:
  - `200 OK`

---

## 16. User APIs

### 16.1 GET /v1/users/me

- Method: `GET`
- Description: Returns the authenticated user’s profile.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32",
    "full_name": "Priya Rao",
    "email": "priya@codexops.ai",
    "avatar_url": "https://cdn.example.com/u/priya.png",
    "email_verified": true,
    "is_active": true
  }
}
```

- Example Request:

```http
GET /v1/users/me
Authorization: Bearer <token>
```

- Error Responses:
  - `401 Unauthorized`
  - `404 Not Found`
- Status Codes:
  - `200 OK`

### 16.2 PATCH /v1/users/me

- Method: `PATCH`
- Description: Updates the current authenticated user’s profile settings.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "full_name": "Priya R. Rao",
  "avatar_url": "https://cdn.example.com/u/priya_v2.png"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32",
    "full_name": "Priya R. Rao"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `200 OK`

---

## 17. Organization APIs

### 17.1 POST /v1/organizations

- Method: `POST`
- Description: Creates a new organization workspace.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "name": "OpenAI Hackathon Team",
  "slug": "openai-hackathon-team"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
    "name": "OpenAI Hackathon Team",
    "slug": "openai-hackathon-team"
  }
}
```

- Example Request:

```http
POST /v1/organizations
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "OpenAI Hackathon Team",
  "slug": "openai-hackathon-team"
}
```

- Error Responses:
  - `400 Bad Request`
  - `409 Conflict`
  - `401 Unauthorized`
- Status Codes:
  - `201 Created`

### 17.2 GET /v1/organizations/{organization_id}

- Method: `GET`
- Description: Fetches organization metadata.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
    "name": "OpenAI Hackathon Team",
    "slug": "openai-hackathon-team",
    "plan": "starter"
  }
}
```

- Error Responses:
  - `403 Forbidden`
  - `404 Not Found`
- Status Codes:
  - `200 OK`

---

## 18. Project APIs

### 18.1 POST /v1/projects

- Method: `POST`
- Description: Creates a new project inside an organization.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "organization_id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
  "name": "CodexOps Demo Builder",
  "slug": "codexops-demo-builder",
  "description": "Agentic platform for generating product and engineering artifacts."
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
    "organization_id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
    "name": "CodexOps Demo Builder",
    "slug": "codexops-demo-builder",
    "status": "draft"
  }
}
```

- Example Request:

```http
POST /v1/projects
Authorization: Bearer <token>
Content-Type: application/json

{
  "organization_id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
  "name": "CodexOps Demo Builder",
  "slug": "codexops-demo-builder",
  "description": "Agentic platform for generating product and engineering artifacts."
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
  - `403 Forbidden`
  - `409 Conflict`
- Status Codes:
  - `201 Created`

### 18.2 GET /v1/projects/{project_id}

- Method: `GET`
- Description: Returns detailed metadata for a single project.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
    "organization_id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
    "name": "CodexOps Demo Builder",
    "status": "planning",
    "description": "Agentic platform for generating product and engineering artifacts.",
    "members_count": 3,
    "tasks_count": 8
  }
}
```

- Error Responses:
  - `404 Not Found`
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

### 18.3 PATCH /v1/projects/{project_id}

- Method: `PATCH`
- Description: Updates project metadata or workflow state.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "name": "CodexOps Builder",
  "status": "executing",
  "description": "Updated project description"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
    "name": "CodexOps Builder",
    "status": "executing"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

### 18.4 DELETE /v1/projects/{project_id}

- Method: `DELETE`
- Description: Soft deletes a project.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "deleted": true,
    "project_id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4"
  }
}
```

- Error Responses:
  - `403 Forbidden`
  - `404 Not Found`
- Status Codes:
  - `200 OK`

---

## 19. Task APIs

### 19.1 POST /v1/projects/{project_id}/tasks

- Method: `POST`
- Description: Creates a new task within a project.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "title": "Create FastAPI Auth Routes",
  "description": "Implement login and registration endpoints for the backend API.",
  "task_type": "backend",
  "priority": "high",
  "parent_task_id": null,
  "assigned_agent": "backend_agent"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
    "project_id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
    "title": "Create FastAPI Auth Routes",
    "status": "created"
  }
}
```

- Example Request:

```http
POST /v1/projects/2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4/tasks
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Create FastAPI Auth Routes",
  "description": "Implement login and registration endpoints for the backend API.",
  "task_type": "backend",
  "priority": "high",
  "parent_task_id": null,
  "assigned_agent": "backend_agent"
}
```

- Error Responses:
  - `400 Bad Request`
  - `403 Forbidden`
  - `409 Conflict`
- Status Codes:
  - `201 Created`

### 19.2 GET /v1/projects/{project_id}/tasks

- Method: `GET`
- Description: Lists tasks for a project with pagination and optional filtering.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "items": [
      {
        "id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
        "title": "Create FastAPI Auth Routes",
        "status": "queued",
        "priority": "high",
        "task_type": "backend"
      }
    ],
    "page": 1,
    "page_size": 20,
    "total": 1,
    "has_next": false
  }
}
```

- Example Request:

```http
GET /v1/projects/2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4/tasks?page=1&page_size=20
Authorization: Bearer <token>
```

- Error Responses:
  - `403 Forbidden`
  - `404 Not Found`
- Status Codes:
  - `200 OK`

### 19.3 GET /v1/projects/{project_id}/tasks/{task_id}

- Method: `GET`
- Description: Returns the full task state, metadata, and status history summary.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
    "project_id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
    "title": "Create FastAPI Auth Routes",
    "description": "Implement login and registration endpoints for the backend API.",
    "task_type": "backend",
    "status": "reviewing",
    "priority": "high",
    "assigned_agent": "backend_agent"
  }
}
```

- Error Responses:
  - `403 Forbidden`
  - `404 Not Found`
- Status Codes:
  - `200 OK`

### 19.4 PATCH /v1/projects/{project_id}/tasks/{task_id}

- Method: `PATCH`
- Description: Updates task properties, state, or assignment.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "status": "reviewing",
  "priority": "medium",
  "assigned_agent": "reviewer_agent"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
    "status": "reviewing"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 20. Planner Agent APIs

### 20.1 POST /v1/projects/{project_id}/agents/planner/plan

- Method: `POST`
- Description: Triggers the Planner Agent to create a structured implementation plan from a project description.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "project_id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
  "goal": "Build a multi-agent AI engineering platform for generating software artifacts.",
  "constraints": [
    "Use FastAPI backend",
    "Use Supabase Postgres",
    "Use Next.js frontend"
  ],
  "allow_parallelism": true
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "90f12065-79d7-4f66-8de5-5a435493a4db",
    "task_count": 8,
    "status": "queued",
    "agent": "planner_agent"
  }
}
```

- Example Request:

```http
POST /v1/projects/2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4/agents/planner/plan
Authorization: Bearer <token>
Content-Type: application/json

{
  "project_id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
  "goal": "Build a multi-agent AI engineering platform for generating software artifacts.",
  "constraints": [
    "Use FastAPI backend",
    "Use Supabase Postgres",
    "Use Next.js frontend"
  ],
  "allow_parallelism": true
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
  - `409 Conflict`
- Status Codes:
  - `202 Accepted`

### 20.2 GET /v1/projects/{project_id}/agents/planner/plan/{execution_id}

- Method: `GET`
- Description: Fetches the output and status of a planner execution.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "execution_id": "90f12065-79d7-4f66-8de5-5a435493a4db",
    "status": "completed",
    "plan": {
      "phases": [
        "requirements",
        "backend",
        "frontend",
        "tests",
        "deployment"
      ]
    }
  }
}
```

- Error Responses:
  - `404 Not Found`
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 21. Backend Agent APIs

### 21.1 POST /v1/projects/{project_id}/agents/backend/run

- Method: `POST`
- Description: Executes the Backend Agent to generate or modify backend code artifacts.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
  "prompt": "Create authentication endpoints for signup, login, and logout with Pydantic validation.",
  "target_language": "python",
  "framework": "fastapi"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "f4c4d6c2-2b46-40f6-9474-b3cf09f8a2c2",
    "status": "queued",
    "agent": "backend_agent"
  }
}
```

- Example Request:

```http
POST /v1/projects/2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4/agents/backend/run
Authorization: Bearer <token>
Content-Type: application/json

{
  "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
  "prompt": "Create authentication endpoints for signup, login, and logout with Pydantic validation.",
  "target_language": "python",
  "framework": "fastapi"
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
  - `409 Conflict`
- Status Codes:
  - `202 Accepted`

---

## 22. Frontend Agent APIs

### 22.1 POST /v1/projects/{project_id}/agents/frontend/run

- Method: `POST`
- Description: Executes the Frontend Agent to generate interface artifacts.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "task_id": "9a30f38b-3777-45e8-a5d1-e8b5be6b8fdf",
  "prompt": "Build a project dashboard with a task timeline and realtime agent activity feed.",
  "framework": "nextjs",
  "ui_library": "shadcn"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "0f26d39a-35ea-4508-a58c-7fd0e9fb9a7e",
    "status": "queued",
    "agent": "frontend_agent"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `202 Accepted`

---

## 23. Database Agent APIs

### 23.1 POST /v1/projects/{project_id}/agents/database/run

- Method: `POST`
- Description: Runs the Database Agent to generate or revise the data model and schema.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "task_id": "4e56cf2b-7891-45c7-8a2b-0fd3d59a21f6",
  "prompt": "Design the schema for organizations, projects, tasks, executions, and reviews.",
  "database": "supabase_postgres"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "f26ec7c3-4e55-49d7-82a4-03b9959c1afc",
    "status": "queued",
    "agent": "database_agent"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `202 Accepted`

---

## 24. Testing APIs

### 24.1 POST /v1/projects/{project_id}/agents/testing/run

- Method: `POST`
- Description: Triggers the Testing Agent to generate or run test suites.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "task_id": "44f93a44-e0a0-4a02-b7b1-ff486debe7f8",
  "test_scope": "backend_api",
  "framework": "pytest",
  "prompt": "Generate unit and integration tests for the auth routes."
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "aa73f1cc-fb43-4dfa-8b83-1838df4eb29e",
    "status": "queued",
    "agent": "testing_agent"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `202 Accepted`

---

## 25. Reviewer APIs

### 25.1 POST /v1/projects/{project_id}/agents/reviewer/run

- Method: `POST`
- Description: Executes the Reviewer Agent to validate output completeness and quality.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
  "artifact_scope": "backend_code",
  "review_mode": "security_and_quality"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "9c0b0df0-edc1-4f37-81e6-81b9c9fbdf7b",
    "status": "queued",
    "agent": "reviewer_agent"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `202 Accepted`

---

## 26. Self-Healing APIs

### 26.1 POST /v1/projects/{project_id}/agents/self-healing/run

- Method: `POST`
- Description: Triggers the Self-Healing Agent to repair failed or low-quality outputs.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
  "failure_summary": "Auth route returns 500 during login test.",
  "repair_strategy": "patch_and_revalidate"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "d6e5ad2c-be86-4f3d-9ca0-b71b4c5650f6",
    "status": "queued",
    "agent": "self_healing_agent"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `202 Accepted`

---

## 27. Documentation APIs

### 27.1 POST /v1/projects/{project_id}/agents/documentation/run

- Method: `POST`
- Description: Creates or updates documentation artifacts for the project.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "task_id": "5b37f236-2c15-44f8-bdaf-0f7ef8313aa4",
  "doc_type": "technical_readme",
  "prompt": "Generate concise technical documentation for the generated backend and frontend flows."
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "becd51c6-10f3-4cb8-b10c-2545af7e1ff7",
    "status": "queued",
    "agent": "documentation_agent"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `202 Accepted`

---

## 28. Deployment APIs

### 28.1 POST /v1/projects/{project_id}/agents/deployment/run

- Method: `POST`
- Description: Generates deployment guidance and rollout recommendations.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "task_id": "e4e9d5e8-4d97-4dc7-822d-3db03d8ac063",
  "environment": "preview",
  "target": "vercel_render",
  "prompt": "Recommend deployment architecture for frontend and backend services."
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "08f3fffe-5c30-49ff-a51f-2fb23f7b485b",
    "status": "queued",
    "agent": "deployment_agent"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `202 Accepted`

### 28.2 POST /v1/projects/{project_id}/deployments

- Method: `POST`
- Description: Creates a deployment record linked to a project and environment.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "environment": "preview",
  "provider": "vercel",
  "url": "https://codexops-demo.vercel.app",
  "commit_sha": "abc123ef"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "d2c04f5b-8104-4f0a-9eac-1b5b17dfca9a",
    "status": "pending"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `403 Forbidden`
- Status Codes:
  - `201 Created`

---

## 29. Execution APIs

### 29.1 GET /v1/projects/{project_id}/executions/{execution_id}

- Method: `GET`
- Description: Fetches execution status, runtime metadata, and result summary.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "id": "d44a8eab-8060-4927-a0f1-3f72bff1bf5c",
    "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
    "agent_id": "4f22e9f5-a4e2-4502-8c48-1a1a3f29d21a",
    "status": "completed",
    "duration_ms": 145000,
    "output_summary": "Generated auth route scaffolding and initial schema."
  }
}
```

- Error Responses:
  - `403 Forbidden`
  - `404 Not Found`
- Status Codes:
  - `200 OK`

### 29.2 GET /v1/projects/{project_id}/executions

- Method: `GET`
- Description: Lists execution records for the project.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "items": [
      {
        "id": "d44a8eab-8060-4927-a0f1-3f72bff1bf5c",
        "agent": "backend_agent",
        "status": "completed"
      }
    ],
    "page": 1,
    "page_size": 20,
    "total": 1,
    "has_next": false
  }
}
```

- Error Responses:
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 30. Agent Status APIs

### 30.1 GET /v1/projects/{project_id}/agents/status

- Method: `GET`
- Description: Returns current operational status of registered agents for a project.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "agents": [
      {
        "name": "planner_agent",
        "status": "ready"
      },
      {
        "name": "backend_agent",
        "status": "busy"
      }
    ]
  }
}
```

- Error Responses:
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 31. Logs APIs

### 31.1 GET /v1/projects/{project_id}/logs

- Method: `GET`
- Description: Returns execution log entries for a project.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "items": [
      {
        "id": 1,
        "level": "INFO",
        "message": "Agent output persisted successfully.",
        "created_at": "2026-07-23T10:00:10Z"
      }
    ],
    "page": 1,
    "page_size": 20,
    "total": 12,
    "has_next": true
  }
}
```

- Error Responses:
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 32. Timeline APIs

### 32.1 GET /v1/projects/{project_id}/timeline

- Method: `GET`
- Description: Returns a chronological timeline of project actions.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "items": [
      {
        "timestamp": "2026-07-23T09:59:30Z",
        "event_type": "task_created",
        "entity_type": "task",
        "entity_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f"
      }
    ]
  }
}
```

- Error Responses:
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 33. Notification APIs

### 33.1 GET /v1/users/me/notifications

- Method: `GET`
- Description: Returns the currently authenticated user’s notifications.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "items": [
      {
        "id": "22c31c87-6d59-44f0-8aa3-21be2f9167f4",
        "type": "task_completed",
        "title": "Backend task completed",
        "read_at": null
      }
    ],
    "page": 1,
    "page_size": 20,
    "total": 1,
    "has_next": false
  }
}
```

- Error Responses:
  - `401 Unauthorized`
- Status Codes:
  - `200 OK`

### 33.2 PATCH /v1/users/me/notifications/{notification_id}/read

- Method: `PATCH`
- Description: Marks a notification as read.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "read": true
  }
}
```

- Error Responses:
  - `401 Unauthorized`
  - `404 Not Found`
- Status Codes:
  - `200 OK`

---

## 34. Settings APIs

### 34.1 GET /v1/users/me/settings

- Method: `GET`
- Description: Returns the authenticated user’s settings.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "theme": "system",
    "notifications_enabled": true,
    "default_project_role": "viewer"
  }
}
```

- Error Responses:
  - `401 Unauthorized`
- Status Codes:
  - `200 OK`

### 34.2 PATCH /v1/users/me/settings

- Method: `PATCH`
- Description: Updates user settings.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "theme": "dark",
  "notifications_enabled": true
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "theme": "dark",
    "notifications_enabled": true
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
- Status Codes:
  - `200 OK`

---

## 35. File Upload APIs

### 35.1 POST /v1/projects/{project_id}/files/upload

- Method: `POST`
- Description: Uploads a file to a project’s artifact storage area.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: multipart/form-data`
- Authentication: JWT required
- Request Body:

```text
file=<binary>
metadata={"file_type":"source","task_id":"8b4113ea-51d1-4f84-8a4f-844e5f937c2f"}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "file_id": "fe2f39cb-a3fe-4f5d-bcce-fd77886f7dd2",
    "storage_key": "projects/2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4/files/auth.py",
    "content_hash": "sha256:abc123"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
  - `413 Payload Too Large`
- Status Codes:
  - `201 Created`

### 35.2 GET /v1/projects/{project_id}/files

- Method: `GET`
- Description: Lists generated or uploaded files for a project.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "items": [
      {
        "id": "fe2f39cb-a3fe-4f5d-bcce-fd77886f7dd2",
        "file_name": "auth.py",
        "file_type": "source",
        "version": 1
      }
    ]
  }
}
```

- Error Responses:
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 36. WebSocket Events

CodexOps uses WebSockets for realtime status updates and project visibility.

### 36.1 WebSocket endpoint

```text
wss://api.codexops.ai/ws
```

### 36.2 Client authentication

The client should present the JWT token or session token during the websocket handshake.

### 36.3 Event topics

| Topic | Purpose |
| --- | --- |
| `project:{project_id}` | project-wide events |
| `task:{task_id}` | task lifecycle updates |
| `execution:{execution_id}` | execution progress |
| `system` | global or platform-level events |

### 36.4 Example event payload

```json
{
  "event_type": "task.status.changed",
  "project_id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
  "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
  "status": "running",
  "timestamp": "2026-07-23T10:05:11Z"
}
```

### 36.5 Sequence diagram

```mermaid
sequenceDiagram
    participant FE as Next.js Frontend
    participant WS as WebSocket Gateway
    participant BE as FastAPI Backend
    participant EX as Execution Engine

    FE->>WS: Connect with JWT
    WS-->>FE: Connected
    EX-->>BE: Task status change
    BE-->>WS: Publish event
    WS-->>FE: Push realtime event
```

---

## 37. Streaming Responses

Some APIs may return streaming or chunked event content for status and model output viewing.

### 37.1 Streaming endpoint pattern

```http
GET /v1/projects/{project_id}/agents/{agent_name}/stream?execution_id={execution_id}
```

### 37.2 Streaming response usage

Use streaming for:

- model reasoning output previews
- live execution logs
- partial task progress summaries

### 37.3 Response behavior

The server returns a stream of incremental JSON or SSE-friendly payloads.

---

## 38. OpenAI Integration APIs

### 38.1 POST /v1/integrations/openai/codex/run

- Method: `POST`
- Description: Invokes the Codex-backed execution path for a prompt or structured agent command.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `Content-Type: application/json`
- Authentication: JWT required
- Request Body:

```json
{
  "project_id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4",
  "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
  "agent": "backend_agent",
  "prompt": "Generate a secure FastAPI auth module.",
  "model": "codex",
  "temperature": 0.2
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "accepted",
  "data": {
    "execution_id": "6a0bd82f-4c43-49ef-9bc2-a27fae0f6f78",
    "status": "queued"
  }
}
```

- Error Responses:
  - `400 Bad Request`
  - `401 Unauthorized`
  - `503 Service Unavailable`
- Status Codes:
  - `202 Accepted`

### 38.2 Why this endpoint exists

This is the API boundary where the product uses Codex as the runtime engine. It is not a generic model call endpoint; it is a direct orchestration call for software engineering tasks.

---

## 39. Internal APIs

Internal APIs are used between trusted backend services and workers.

### 39.1 POST /v1/internal/tasks/dispatch

- Method: `POST`
- Description: Dispatches a task to a worker pool or execution runtime.
- Headers:
  - `Authorization: Bearer {service-token}`
  - `Content-Type: application/json`
- Authentication: service token only
- Request Body:

```json
{
  "task_id": "8b4113ea-51d1-4f84-8a4f-844e5f937c2f",
  "agent": "backend_agent",
  "priority": "high"
}
```

- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "dispatched": true,
    "worker_id": "worker-04"
  }
}
```

- Error Responses:
  - `401 Unauthorized`
  - `503 Service Unavailable`
- Status Codes:
  - `200 OK`

---

## 40. Admin APIs

### 40.1 GET /v1/admin/organizations

- Method: `GET`
- Description: Lists all organizations for platform admins.
- Headers:
  - `Authorization: Bearer {jwt}`
  - `X-Admin-Access: true`
- Authentication: admin-only role
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "items": [
      {
        "id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
        "name": "OpenAI Hackathon Team"
      }
    ]
  }
}
```

- Error Responses:
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 41. Monitoring APIs

### 41.1 GET /v1/monitoring/health

- Method: `GET`
- Description: Returns monitoring health and dependency status.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "database": "healthy",
    "queue": "healthy",
    "realtime": "healthy"
  }
}
```

- Error Responses:
  - `503 Service Unavailable`
- Status Codes:
  - `200 OK`

---

## 42. Metrics APIs

### 42.1 GET /v1/metrics/runtime

- Method: `GET`
- Description: Returns runtime metrics relevant to API throughput and performance.
- Headers: `Authorization: Bearer {jwt}`
- Authentication: JWT required
- Request Body: None
- Response Body:

```json
{
  "api_version": "v1",
  "status": "success",
  "data": {
    "requests_per_minute": 120,
    "avg_response_time_ms": 182,
    "error_rate": 0.01,
    "active_projects": 12
  }
}
```

- Error Responses:
  - `403 Forbidden`
- Status Codes:
  - `200 OK`

---

## 43. API Gateway

The FastAPI backend acts as the application API gateway in the MVP. It receives requests, validates them, authorizes them, routes them to internal services, emits events, and returns structured responses.

### 43.1 Gateway responsibilities

- request normalization
- user auth and role enforcement
- routing to service modules
- response standardization
- event publishing
- observability and tracing

### 43.2 Gateway topology

```mermaid
flowchart LR
    A[Frontend] --> B[FastAPI Gateway]
    B --> C[Auth Middleware]
    B --> D[Project Service]
    B --> E[Task Service]
    B --> F[Execution Service]
    B --> G[Event Stream]
    F --> H[Codex Integration]
    F --> I[Postgres]
```

### 43.3 Gateway decision

The gateway is intentionally simple in the MVP: a central FastAPI service that handles all application traffic. This keeps the architecture understandable and has excellent alignment with the hackathon’s implementation constraint.

---

## 44. Retry Strategy

Long-running AI execution workflows are inherently susceptible to transient failures.

### 44.1 Retry rules

| Scenario | Strategy |
| --- | --- |
| transient network failure | retry with exponential backoff |
| timeout from OpenAI integration | retry once with reduced prompt scope |
| dependency temporary outage | retry with input idempotency enforcement |
| validation failure | do not auto-retry; route to repair or user feedback |

### 44.2 Retry response handling

The API should return a run identifier immediately and track retries internally. The client should not need to know the internal backoff strategy.

---

## 45. Idempotency

Idempotency is critical for agent orchestration to avoid duplicate task launches.

### 45.1 Idempotency key

For POST requests that create task executions, the backend should accept an optional `Idempotency-Key` header.

```http
Idempotency-Key: 58d7a5da-4800-4f74-b164-91bb1135f3b9
```

### 45.2 Idempotency behavior

If the same request is replayed with the same key, the API should return the original execution result rather than launching duplicates.

### 45.3 Applicable endpoints

- planner task run endpoints
- backend frontend and testing execution endpoints
- deployment creation endpoints

---

## 46. API Lifecycle

CodexOps APIs follow a clear lifecycle model from design to deprecation.

### 46.1 Lifecycle phases

1. Design and contract alignment
2. Backend implementation and schema generation
3. Frontend integration and UX validation
4. Production observation and telemetry collection
5. Version evolution or deprecation management

### 46.2 Lifecycle expectation

The API must remain understandable and discoverable. Every endpoint should be testable via the OpenAPI specification and readable by both internal engineers and frontend developers.

---

## 47. API Examples

### 47.1 Example project creation flow

```http
POST /v1/projects
Authorization: Bearer <token>
Content-Type: application/json

{
  "organization_id": "ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2",
  "name": "CodexOps Demo Builder",
  "slug": "codexops-demo-builder"
}
```

### 47.2 Example planner run flow

```http
POST /v1/projects/2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4/agents/planner/plan
Authorization: Bearer <token>
Content-Type: application/json

{
  "goal": "Build a secure AI engineering workspace",
  "constraints": ["FastAPI", "Supabase", "Next.js"]
}
```

### 47.3 Example execution fetch flow

```http
GET /v1/projects/2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4/executions/d44a8eab-8060-4927-a0f1-3f72bff1bf5c
Authorization: Bearer <token>
```

---

## 48. HTTP Status Codes

### 48.1 Standard codes used by the API

| Status Code | Meaning |
| --- | --- |
| `200 OK` | successful GET or PATCH |
| `201 Created` | successful resource creation |
| `202 Accepted` | asynchronous execution accepted |
| `400 Bad Request` | malformed request |
| `401 Unauthorized` | invalid or missing authentication |
| `403 Forbidden` | authenticated but not permitted |
| `404 Not Found` | resource missing |
| `409 Conflict` | duplicate or invalid state transition |
| `413 Payload Too Large` | file upload too large |
| `422 Unprocessable Entity` | schema mismatch |
| `429 Too Many Requests` | rate limit violation |
| `500 Internal Server Error` | server-side failure |
| `503 Service Unavailable` | dependency issue |

---

## 49. Swagger/OpenAPI Documentation

FastAPI provides the OpenAPI schema generation for CodexOps.

### 49.1 Public schema endpoints

| Endpoint | Purpose |
| --- | --- |
| `/openapi.json` | machine-readable contract |
| `/docs` | interactive Swagger UI |
| `/redoc` | alternative API reference UI |

### 49.2 Documentation generation principles

- every endpoint must have a clear summary and description
- request and response models must be typed
- examples should be embedded in the schema where relevant
- status code semantics must remain explicit

### 49.3 FastAPI example

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel

app = FastAPI(title="CodexOps API", version="1.0.0")

class ProjectCreateRequest(BaseModel):
    organization_id: str
    name: str
    slug: str
    description: str | None = None

@app.post("/v1/projects", status_code=201)
async def create_project(payload: ProjectCreateRequest):
    return {"status": "success", "data": {"id": "2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4"}}
```

---

## 50. Future APIs

As the product evolves, the API will expand into a more robust platform contract.

### Future additions

- repository sync APIs
- CI/CD webhook APIs
- analytics and trend aggregation APIs
- sandbox execution APIs
- permission management APIs
- enterprise governance APIs
- multi-agent orchestration control APIs
- AI eval dashboards and benchmark APIs

### Future thinking

The API should remain stable enough that the frontend, orchestration services, and future enterprise platforms can continue to evolve without a redesign of the entire contract surface.

---

## Conclusion

CodexOps is a software delivery API for an autonomous AI engineering team. It must be secure, typed, observable, versioned, and engineered for asynchronous execution. This specification defines the system-level contract between the UI, the FastAPI backend, the database, and the AI execution layer.

The API is designed not merely to deliver CRUD endpoints, but to support an entire software engineering loop:

- create project context
- plan work
- dispatch agents
- collect artifacts
- review outputs
- repair failures
- create documentation
- recommend deployment

This is the operational API contract that makes the CodexOps product experience credible, monitorable, and extendable.
