# CodexOps

## Database Design Document

### Autonomous AI Engineering Team

- Project: CodexOps
- Tagline: Autonomous AI Engineering Team
- Database Platform: Supabase PostgreSQL
- Primary Product Goal: Multi-agent AI software engineering workflow persistence
- Data Model Style: Relational, normalized for workflow integrity, augmented with event-driven auditability
- Status: Production-grade database design draft

---

## 1. Database Overview

CodexOps is an agentic software engineering platform that coordinates a team of specialized AI agents to plan, implement, review, test, document, and deploy software. The database is the operational backbone of that system. It must persist project state, user identity, task execution state, agent behavior traces, generated artifacts, reviews, logs, notifications, settings, sessions, API keys, and deployment metadata.

This database is not a simple application datastore. It is the system of record for the engineering workflow itself.

### Design objective

The database must support:

- robust multi-tenant project organization
- multi-user collaboration within projects
- task dependency modeling
- AI agent execution lifecycle recording
- conversation and message storage
- artifact provenance and versioning
- review, test, and deployment evidence
- secure access control through Supabase Row Level Security (RLS)
- long-term observability and auditability

### Database classification

This database is best classified as:

- OLTP for operational workflows
- event-oriented for execution tracking
- relational for integrity, ownership, and auditability
- append-heavy for logs and telemetry
- support-oriented for generated artifact metadata and file references

### Architectural expectation

The database is expected to support both the product’s immediate MVP needs and its eventual transition into a more complex enterprise-grade AI engineering platform. The design therefore balances:

- normalized consistency
- explicit foreign keys and ownership constraints
- durable event traceability
- useful denormalization where it improves query performance
- future partitioning readiness for growth-heavy tables like logs, events, and messages

---

## 2. Database Design Principles

The following principles define the data model for CodexOps.

### 2.1 Relational integrity first

The system’s core behavior depends on tracking relationships between users, organizations, projects, tasks, agents, conversations, and artifacts. A relational model is the most predictable way to maintain those relationships and enforce durable invariants.

### 2.2 Explicit workflow state

Tasks, executions, conversations, logs, and reviews must have forward-compatible states. Workflow state is not a loose string field; it should be represented using constrained status values and rich state metadata.

### 2.3 Auditability over convenience

The system will generate and persist a large amount of operational data. The database must preserve the history of actions and changes. In an agentic system, reproducibility and forensic ability matter as much as real-time convenience.

### 2.4 Ownership and authorization as a data concern

Every major entity must support ownership, membership, or role-based access. The database schema should reflect that model directly via foreign keys and RLS policies rather than hidden application assumptions.

### 2.5 Immutable evidence for outputs

Generated files, review decisions, test outcomes, and deployment records must be stored in a way that allows the system to explain what was generated, when, by whom or by which agent, and what version of the artifact is authoritative.

### 2.6 Controlled denormalization for performance

The design will be normalized for correctness, with selective denormalization where repeated read patterns justify it. For example, lightweight counters or summary fields can be added to `projects` or `tasks` if necessary.

### 2.7 Preparedness for growth

The system must be designed to handle growth in both user volume and operational telemetry. Tables such as `execution_logs`, `messages`, and `audit_logs` should be partition-friendly and designed with append-heavy access patterns in mind.

---

## 3. Why PostgreSQL

PostgreSQL is the correct storage engine for CodexOps because the product is fundamentally a workflow and collaboration system with strong relational dependencies.

### 3.1 Core reasons

#### Strong relational modeling

The product needs to model:

- users in organizations
- project-level ownership and membership
- task dependencies and execution history
- agent execution traces
- review decisions for artifacts
- deployment records per project

PostgreSQL handles these relations with clarity and durability.

#### Mature transaction support

A robust AI engineering workflow requires consistency when updating task state, output artifacts, and audit events. PostgreSQL transactions provide this foundation.

#### Rich indexing and query capabilities

CodexOps will require selective queries by user, project, task, status, execution ID, created time, and conversation thread. PostgreSQL supports this well with B-tree, hash, partial, and expression indexes.

#### JSONB support for flexible metadata

Although the system is primarily relational, some workflow metadata is naturally semi-structured. PostgreSQL’s `JSONB` support allows storing agent-specific metadata without forcing every future field into rigid schema design.

#### Reliable operational characteristics

PostgreSQL is widely understood by engineers, integrates with Supabase, and provides a stable operational base for a startup-quality product.

### 3.2 Why not MySQL

MySQL remains viable in many products, but PostgreSQL is more suitable here because of:

- better ANSI SQL compliance
- stronger transactional guarantees
- richer indexing and query features
- better fit for application-level auditability and data integrity
- a more mature ecosystem for relational analytics and future scaling discussions

### 3.3 Why not a document database

A document database would make certain artifact structures easier to store, but the workflow system has a large number of integrity requirements that a relational model serves better. Document databases are attractive for loose unstructured content, but CodexOps needs relationships and constraints.

---

## 4. Why Supabase

Supabase is the operating platform for this database design because it makes the implementation practical and production-friendly without requiring a large DevOps footprint.

### 4.1 Operational advantages

#### Managed Postgres

Supabase offers a managed PostgreSQL instance, reducing infrastructure and administration overhead during development and hackathon execution.

#### Row Level Security (RLS)

Supabase’s built-in RLS model aligns directly with the CodexOps auth and organization security needs. It allows the database itself to enforce access rules rather than relying entirely on application-level checks.

#### Auth integration

Supabase Auth integrates cleanly with Postgres and with the overall app architecture.

#### Storage integration

Supabase Storage complements the relational database by providing a managed file layer for generated assets and uploaded deliverables.

#### Developer experience

Supabase reduces setup complexity for a startup-grade product and keeps the engineering team focused on product behavior rather than database operations.

### 4.2 Why not a fully custom infrastructure stack

A fully custom Postgres deployment with custom auth and storage layers would offer maximum control, but it would also introduce unnecessary operational cost, slower iteration, and higher risk for a hackathon-focused build. Supabase provides the right balance of reliability and speed.

---

## 5. Entity Relationship Diagram (ERD)

The following ER diagram shows the most important relationships in the CodexOps data model.

```mermaid
erDiagram
    organizations ||--o{ users : has
    organizations ||--o{ projects : owns
    projects ||--o{ project_members : includes
    users ||--o{ project_members : participates_in
    users ||--o{ conversations : initiates
    conversations ||--o{ messages : contains
    projects ||--o{ tasks : contains
    agents ||--o{ agent_executions : runs
    tasks ||--o{ agent_executions : has
    tasks ||--o{ generated_files : produces
    tasks ||--o{ reviews : receives
    tasks ||--o{ test_results : has
    projects ||--o{ deployments : contains
    users ||--o{ notifications : receives
    users ||--o{ user_settings : configures
    users ||--o{ api_keys : manages
    users ||--o{ sessions : logs_in
    users ||--o{ audit_logs : performs
    projects ||--o{ audit_logs : records
    projects ||--o{ conversations : owns
    organizations ||--o{ api_keys : governs
```

### ERD interpretation

The relational model centers around the following durable concepts:

- organization → project → task → execution → artifact review
- user → project membership → access rights → activity traces
- conversation → message → task or project context
- execution → logs → review → deployment

This structure reflects the actual product workflow: a project is created, tasks are planned, agents execute, outputs are reviewed, tests run, and deployments become part of the project’s history.

---

## 6. Complete Database Schema

The database should be designed around the following logical domains:

1. Identity and organization
2. Project and collaboration
3. Task and execution workflow
4. AI and chat interaction
5. Artifact and review lifecycle
6. Deployment and notifications
7. Security and audit

### Schema philosophy

The schema should be:

- normalized where relationships matter
- flexible enough to handle metadata through `JSONB`
- explicit about ownership and status
- auditable by design

### Core high-level naming strategy

- singular logical entity names for tables
- consistent `id` as primary key pattern
- `*_at` timestamps for lifecycle traces
- `status` enums for workflow state
- `metadata` JSONB for extensible details

---

## 7. Tables Overview

| Table | Purpose |
| --- | --- |
| users | System identities for all authenticated people |
| organizations | Team or workspace-level owning entities |
| projects | Product or delivery workspaces |
| project_members | Membership, collaboration, and role assignment |
| tasks | Execution work items created through planning |
| ai_agents | Agent catalog and operational metadata |
| agent_executions | Individual execution runs of agents over tasks |
| conversations | Project or task conversation sessions |
| messages | User and agent conversation messages |
| execution_logs | Detailed runtime logs and traces |
| generated_files | Generated source, docs, config, and artifact references |
| reviews | Review decisions and quality outcomes |
| test_results | Test execution outcomes and metadata |
| deployments | Deployment records and release metadata |
| notifications | User activity and system alerts |
| user_settings | Per-user preferences and product settings |
| audit_logs | Critical action traceability |
| api_keys | Access tokens and authentication metadata |
| sessions | Session-level persistence for user activity |
| roles_permissions | Role definitions and permission mappings |

---

## 8. User Table

### Purpose

The `users` table stores the identities of humans who interact with the platform.

### Recommended schema

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    full_name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    avatar_url TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    email_verified BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_login_at TIMESTAMPTZ,
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Stable identity of the user |
| full_name | TEXT | Display name |
| email | TEXT | Unique email address |
| avatar_url | TEXT | Optional profile image |
| is_active | BOOLEAN | Enables account-level disable/enable behavior |
| email_verified | BOOLEAN | Trust signal for auth events |
| created_at | TIMESTAMPTZ | Account creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |
| last_login_at | TIMESTAMPTZ | Most recent authenticated session |
| metadata | JSONB | Flexible user profile attributes |

### Notes

The table is intentionally simple and durable. Additional identity information, such as role scopes or product preferences, should be modeled elsewhere when necessary.

### Example record

```sql
INSERT INTO users (
    id,
    full_name,
    email,
    avatar_url,
    is_active,
    email_verified,
    metadata
) VALUES (
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32',
    'Priya Rao',
    'priya@codexops.ai',
    'https://cdn.example.com/u/priya.png',
    TRUE,
    TRUE,
    '{"region": "India", "role": "founder"}'
);
```

---

## 9. Organization Table

### Purpose

The `organizations` table is the top-level workspace or team container for multiple projects and users.

### Recommended schema

```sql
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    owner_user_id UUID NOT NULL REFERENCES users(id),
    plan TEXT NOT NULL DEFAULT 'starter',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Organization identifier |
| name | TEXT | Organization display name |
| slug | TEXT | URL-safe short identifier |
| owner_user_id | UUID | Organization owner |
| plan | TEXT | Subscription or usage plan |
| is_active | BOOLEAN | Soft activation status |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last modification timestamp |
| metadata | JSONB | Flexible usage or tenant metadata |

### Example record

```sql
INSERT INTO organizations (
    id,
    name,
    slug,
    owner_user_id,
    plan,
    metadata
) VALUES (
    'ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2',
    'OpenAI Hackathon Team',
    'openai-hackathon-team',
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32',
    'starter',
    '{"industry": "ai-software"}'
);
```

---

## 10. Projects Table

### Purpose

The `projects` table is the main product workspace. It represents a software delivery attempt, product space, or implementation initiative.

### Recommended schema

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name TEXT NOT NULL,
    slug TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL DEFAULT 'draft',
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    archived_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Project identifier |
| organization_id | UUID | Parent organization |
| name | TEXT | Project display name |
| slug | TEXT | Friendly URL-safe reference |
| description | TEXT | User-provided project description |
| status | TEXT | Project lifecycle state |
| created_by | UUID | User who created the project |
| created_at | TIMESTAMPTZ | Project creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |
| archived_at | TIMESTAMPTZ | Soft archival timestamp |
| deleted_at | TIMESTAMPTZ | Soft deletion timestamp |
| metadata | JSONB | Flexible project details |

### Example status values

- `draft`
- `planning`
- `executing`
- `reviewing`
- `completed`
- `archived`
- `deleted`

### Example record

```sql
INSERT INTO projects (
    id,
    organization_id,
    name,
    slug,
    description,
    status,
    created_by,
    metadata
) VALUES (
    '2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4',
    'ac4e6a0b-2792-4f31-90f8-9a7b3f8642b2',
    'CodexOps Demo Builder',
    'codexops-demo-builder',
    'Agentic platform for generating product and engineering artifacts.',
    'planning',
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32',
    '{"theme": "agentic-coding"}'
);
```

---

## 11. Project Members Table

### Purpose

The `project_members` table records collaboration membership between users and projects.

### Recommended schema

```sql
CREATE TABLE project_members (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role TEXT NOT NULL DEFAULT 'member',
    joined_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    invited_by UUID REFERENCES users(id),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
    UNIQUE(project_id, user_id)
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Membership identifier |
| project_id | UUID | Parent project |
| user_id | UUID | Participating user |
| role | TEXT | Access role for the project |
| joined_at | TIMESTAMPTZ | When the user joined |
| invited_by | UUID | Who invited the user |
| metadata | JSONB | Additional membership info |

### Role values

- `owner`
- `admin`
- `member`
- `viewer`
- `reviewer`

### Example record

```sql
INSERT INTO project_members (
    project_id,
    user_id,
    role,
    invited_by
) VALUES (
    '2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4',
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32',
    'owner',
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32'
);
```

---

## 12. Tasks Table

### Purpose

The `tasks` table stores work units derived from the project plan. Each task represents an executable engineering subtask.

### Recommended schema

```sql
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    parent_task_id UUID REFERENCES tasks(id),
    title TEXT NOT NULL,
    description TEXT,
    task_type TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'created',
    priority TEXT NOT NULL DEFAULT 'medium',
    assigned_agent_id UUID REFERENCES ai_agents(id),
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    due_at TIMESTAMPTZ,
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Task identifier |
| project_id | UUID | Associated project |
| parent_task_id | UUID | Optional parent task for task hierarchies |
| title | TEXT | Task summary |
| description | TEXT | Detailed work specification |
| task_type | TEXT | Domain category such as backend, frontend, test |
| status | TEXT | Current lifecycle state |
| priority | TEXT | Execution importance |
| assigned_agent_id | UUID | Target agent for execution |
| created_by | UUID | User or system actor who created the task |
| created_at | TIMESTAMPTZ | Task creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |
| started_at | TIMESTAMPTZ | When execution began |
| completed_at | TIMESTAMPTZ | When execution ended |
| due_at | TIMESTAMPTZ | Optional due date |
| metadata | JSONB | Additional task context or dependencies |

### Example task states

- `created`
- `queued`
- `running`
- `blocked`
- `reviewing`
- `completed`
- `failed`
- `cancelled`

### Example record

```sql
INSERT INTO tasks (
    id,
    project_id,
    title,
    description,
    task_type,
    status,
    priority,
    created_by,
    metadata
) VALUES (
    '8b4113ea-51d1-4f84-8a4f-844e5f937c2f',
    '2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4',
    'Create FastAPI Auth Routes',
    'Implement login and registration endpoints for the backend API.',
    'backend',
    'queued',
    'high',
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32',
    '{"depends_on": ["task-plan"]}'
);
```

---

## 13. AI Agents Table

### Purpose

The `ai_agents` table stores the catalog of specialized agents used by the platform.

### Recommended schema

```sql
CREATE TABLE ai_agents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL UNIQUE,
    role TEXT NOT NULL,
    description TEXT,
    system_prompt TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Agent identifier |
| name | TEXT | Unique agent name |
| role | TEXT | Specialized engineering role |
| description | TEXT | Human-readable summary |
| system_prompt | TEXT | Prompt or policy instruction source |
| is_active | BOOLEAN | Whether the agent is currently eligible for execution |
| created_at | TIMESTAMPTZ | Agent registration timestamp |
| updated_at | TIMESTAMPTZ | Last modification timestamp |
| metadata | JSONB | Capability configuration and routing data |

### Example agent records

```sql
INSERT INTO ai_agents (name, role, description, system_prompt, is_active) VALUES
('planner_agent', 'planner', 'Breaks product intent into structured engineering tasks.', 'Create subtasks and dependency order.', TRUE),
('backend_agent', 'backend', 'Generates backend APIs and services.', 'Build secure, typed backend artifacts.', TRUE),
('frontend_agent', 'frontend', 'Generates frontend UI and interaction logic.', 'Build polished client experiences.', TRUE),
('reviewer_agent', 'review', 'Checks quality and completeness.', 'Identify gaps, inconsistencies, and risk.', TRUE);
```

---

## 14. Agent Executions Table

### Purpose

The `agent_executions` table captures each execution run of an agent against a task or project context.

### Recommended schema

```sql
CREATE TABLE agent_executions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id UUID NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
    agent_id UUID NOT NULL REFERENCES ai_agents(id),
    status TEXT NOT NULL DEFAULT 'queued',
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    duration_ms BIGINT,
    retries INTEGER NOT NULL DEFAULT 0,
    input_context JSONB NOT NULL DEFAULT '{}'::jsonb,
    output_summary TEXT,
    error_message TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Execution run identifier |
| task_id | UUID | Task being executed |
| agent_id | UUID | Agent used |
| status | TEXT | Execution lifecycle state |
| started_at | TIMESTAMPTZ | When start happened |
| completed_at | TIMESTAMPTZ | When end happened |
| duration_ms | BIGINT | Total execution time |
| retries | INTEGER | Retry count |
| input_context | JSONB | Prompt context or structured input bundle |
| output_summary | TEXT | Summary of generated outcome |
| error_message | TEXT | Failure message if applicable |
| created_at | TIMESTAMPTZ | Execution record created |
| updated_at | TIMESTAMPTZ | Last update |
| metadata | JSONB | Additional execution attributes |

### Example record

```sql
INSERT INTO agent_executions (
    id,
    task_id,
    agent_id,
    status,
    started_at,
    duration_ms,
    input_context,
    output_summary
) VALUES (
    'd44a8eab-8060-4927-a0f1-3f72bff1bf5c',
    '8b4113ea-51d1-4f84-8a4f-844e5f937c2f',
    '4f22e9f5-a4e2-4502-8c48-1a1a3f29d21a',
    'running',
    NOW(),
    145000,
    '{"task_type": "backend", "prompt_version": "v1"}',
    'Generated auth route scaffolding and initial schema.'
);
```

---

## 15. Conversations Table

### Purpose

The `conversations` table stores conversational threads for human-agent interaction or agent coordination context.

### Recommended schema

```sql
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    task_id UUID REFERENCES tasks(id) ON DELETE SET NULL,
    conversation_type TEXT NOT NULL DEFAULT 'project',
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Conversation stream identifier |
| project_id | UUID | Related project |
| task_id | UUID | Optional conversation tied to a task |
| conversation_type | TEXT | Thread type such as project or review |
| created_by | UUID | Human initiator |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last activity timestamp |
| metadata | JSONB | Flexible metadata for context |

---

## 16. Messages Table

### Purpose

The `messages` table stores all messages in a conversation, including user prompts and agent responses.

### Recommended schema

```sql
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    sender_type TEXT NOT NULL,
    sender_id UUID,
    message_text TEXT NOT NULL,
    role TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Message identifier |
| conversation_id | UUID | Parent conversation |
| sender_type | TEXT | Whether sender is user, agent, or system |
| sender_id | UUID | Sender identity |
| message_text | TEXT | Message body |
| role | TEXT | Prompt or response role |
| created_at | TIMESTAMPTZ | Message timing |
| metadata | JSONB | Structured metadata like token usage or prompt version |

### Example message

```sql
INSERT INTO messages (
    conversation_id,
    sender_type,
    sender_id,
    message_text,
    role,
    metadata
) VALUES (
    'db1f26a8-2f5c-4c68-93df-4d4ca9e488a6',
    'user',
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32',
    'Build an auth-enabled FastAPI backend for a product workspace.',
    'user',
    '{"prompt_version": "v1"}'
);
```

---

## 17. Execution Logs Table

### Purpose

The `execution_logs` table captures detailed runtime events during task execution, including traceability and observability signals.

### Recommended schema

```sql
CREATE TABLE execution_logs (
    id BIGSERIAL PRIMARY KEY,
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    task_id UUID REFERENCES tasks(id) ON DELETE SET NULL,
    execution_id UUID REFERENCES agent_executions(id) ON DELETE CASCADE,
    level TEXT NOT NULL,
    message TEXT NOT NULL,
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | BIGSERIAL | Log sequence number |
| project_id | UUID | Project association |
| task_id | UUID | Related task |
| execution_id | UUID | Exact execution record |
| level | TEXT | INFO/WARN/ERROR trace level |
| message | TEXT | Runtime log message |
| metadata | JSONB | Additional structured context |
| created_at | TIMESTAMPTZ | Event time |

### Why this table matters

This is the operational telemetry table. It enables debugging, monitoring, replay, and quality analysis of the agentic system.

### Example record

```sql
INSERT INTO execution_logs (
    project_id,
    task_id,
    execution_id,
    level,
    message,
    metadata
) VALUES (
    '2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4',
    '8b4113ea-51d1-4f84-8a4f-844e5f937c2f',
    'd44a8eab-8060-4927-a0f1-3f72bff1bf5c',
    'INFO',
    'Agent output persisted successfully.',
    '{"artifact_type": "backend_route", "version": 1}'
);
```

---

## 18. Generated Files Table

### Purpose

The `generated_files` table captures the files and artifacts produced during engineering execution.

### Recommended schema

```sql
CREATE TABLE generated_files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    task_id UUID REFERENCES tasks(id) ON DELETE SET NULL,
    execution_id UUID REFERENCES agent_executions(id) ON DELETE CASCADE,
    file_name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    file_type TEXT NOT NULL,
    storage_bucket TEXT,
    storage_key TEXT,
    content_hash TEXT,
    version INTEGER NOT NULL DEFAULT 1,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | File artifact identifier |
| project_id | UUID | Related project |
| task_id | UUID | Related task |
| execution_id | UUID | Agent execution that produced it |
| file_name | TEXT | Artifact file name |
| file_path | TEXT | Logical path inside workspace |
| file_type | TEXT | Document, source, config, test, etc. |
| storage_bucket | TEXT | Supabase storage bucket if applicable |
| storage_key | TEXT | Key for object storage |
| content_hash | TEXT | Hash used for integrity or deduplication |
| version | INTEGER | Version number of file artifact |
| created_by | UUID | Creator identity |
| created_at | TIMESTAMPTZ | Artifact creation timestamp |
| metadata | JSONB | Flexible additional context |

### Why this table exists

Generated code and documentation need provenance. This table gives the platform an artifact ledger, which supports review, self-healing, and deployment guidance.

---

## 19. Reviews Table

### Purpose

The `reviews` table stores reviewer decisions and quality outcomes for generated artifacts or tasks.

### Recommended schema

```sql
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    task_id UUID REFERENCES tasks(id) ON DELETE SET NULL,
    execution_id UUID REFERENCES agent_executions(id) ON DELETE CASCADE,
    reviewer_user_id UUID REFERENCES users(id),
    review_type TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending',
    score NUMERIC(5,2),
    summary TEXT,
    feedback TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Review identifier |
| project_id | UUID | Parent project |
| task_id | UUID | Task under review |
| execution_id | UUID | Related run |
| reviewer_user_id | UUID | Reviewer identity |
| review_type | TEXT | Code, doc, security, test, and so on |
| status | TEXT | pending, approved, rejected, needs_changes |
| score | NUMERIC | Optional quality score |
| summary | TEXT | Short conclusion |
| feedback | TEXT | Reviewer guidance |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update |
| metadata | JSONB | Additional review metadata |

### Example record

```sql
INSERT INTO reviews (
    project_id,
    task_id,
    execution_id,
    reviewer_user_id,
    review_type,
    status,
    score,
    summary,
    feedback
) VALUES (
    '2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4',
    '8b4113ea-51d1-4f84-8a4f-844e5f937c2f',
    'd44a8eab-8060-4927-a0f1-3f72bff1bf5c',
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32',
    'code_review',
    'approved',
    9.20,
    'Backend endpoints are consistent and scoped correctly.',
    'Consider adding rate limiting before production rollout.'
);
```

---

## 20. Test Results Table

### Purpose

The `test_results` table stores the outcomes of automated or human-reviewed testing of generated code or project work.

### Recommended schema

```sql
CREATE TABLE test_results (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    task_id UUID REFERENCES tasks(id) ON DELETE SET NULL,
    execution_id UUID REFERENCES agent_executions(id) ON DELETE CASCADE,
    test_suite TEXT,
    test_name TEXT,
    result TEXT NOT NULL,
    pass BOOLEAN NOT NULL,
    duration_ms BIGINT,
    details TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Result identifier |
| project_id | UUID | Parent project |
| task_id | UUID | Related task |
| execution_id | UUID | Related execution run |
| test_suite | TEXT | Test group or suite |
| test_name | TEXT | Specific test case |
| result | TEXT | Pass, fail, skipped, error |
| pass | BOOLEAN | Success flag |
| duration_ms | BIGINT | Runtime duration |
| details | TEXT | Failure or summary details |
| created_at | TIMESTAMPTZ | Result time |
| metadata | JSONB | Additional diagnostics |

### Why this table matters

It is a core part of the quality gate story for CodexOps. A project is never considered complete without evidence that its outputs have been tested and reviewed.

---

## 21. Deployments Table

### Purpose

The `deployments` table stores deployment records and environment information for project outputs.

### Recommended schema

```sql
CREATE TABLE deployments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    task_id UUID REFERENCES tasks(id) ON DELETE SET NULL,
    environment TEXT NOT NULL,
    provider TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending',
    url TEXT,
    commit_sha TEXT,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Deployment record id |
| project_id | UUID | Related project |
| task_id | UUID | Related task |
| environment | TEXT | dev, staging, prod |
| provider | TEXT | Vercel, Render, or manual |
| status | TEXT | pending, success, failed |
| url | TEXT | Deployment endpoint |
| commit_sha | TEXT | Source revision reference |
| created_by | UUID | User or agent responsible |
| created_at | TIMESTAMPTZ | Deployment time |
| updated_at | TIMESTAMPTZ | Last update |
| metadata | JSONB | Additional deployment metadata |

### Example record

```sql
INSERT INTO deployments (
    project_id,
    task_id,
    environment,
    provider,
    status,
    url,
    commit_sha,
    created_by
) VALUES (
    '2f4c6d83-9c62-4a5f-9b6e-968eb2a5b0b4',
    '8b4113ea-51d1-4f84-8a4f-844e5f937c2f',
    'preview',
    'vercel',
    'success',
    'https://codexops-demo.vercel.app',
    'abc123ef',
    '6fe8c3fe-2e56-4b9f-a4ef-7e34f39f0c32'
);
```

---

## 22. Notifications Table

### Purpose

The `notifications` table delivers in-app activity signals and alerts to users.

### Recommended schema

```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    task_id UUID REFERENCES tasks(id) ON DELETE SET NULL,
    type TEXT NOT NULL,
    title TEXT NOT NULL,
    body TEXT,
    read_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Notification record id |
| user_id | UUID | Target user |
| project_id | UUID | Project context |
| task_id | UUID | Task context |
| type | TEXT | Alert category |
| title | TEXT | Notification headline |
| body | TEXT | Message body |
| read_at | TIMESTAMPTZ | Read acknowledgment |
| created_at | TIMESTAMPTZ | Notification time |
| metadata | JSONB | Additional payload |

---

## 23. User Settings Table

### Purpose

The `user_settings` table stores user preferences and interface personalization.

### Recommended schema

```sql
CREATE TABLE user_settings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    theme TEXT NOT NULL DEFAULT 'system',
    notifications_enabled BOOLEAN NOT NULL DEFAULT TRUE,
    default_project_role TEXT NOT NULL DEFAULT 'viewer',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Settings record id |
| user_id | UUID | User reference |
| theme | TEXT | UI theme choice |
| notifications_enabled | BOOLEAN | Notification preference |
| default_project_role | TEXT | Initial collaboration role |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update |
| metadata | JSONB | Additional preferences |

---

## 24. Audit Logs Table

### Purpose

The `audit_logs` table records any critical change affecting users, projects, tasks, roles, or administrative state.

### Recommended schema

```sql
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,
    actor_user_id UUID REFERENCES users(id),
    organization_id UUID REFERENCES organizations(id),
    project_id UUID REFERENCES projects(id),
    entity_type TEXT NOT NULL,
    entity_id UUID,
    action TEXT NOT NULL,
    old_value JSONB,
    new_value JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | BIGSERIAL | Audit sequence |
| actor_user_id | UUID | User who performed action |
| organization_id | UUID | Organization context |
| project_id | UUID | Project context |
| entity_type | TEXT | Type of entity changed |
| entity_id | UUID | Changed object identifier |
| action | TEXT | Action type |
| old_value | JSONB | Prior value |
| new_value | JSONB | New value |
| created_at | TIMESTAMPTZ | Event time |

### Why this table is critical

The system is intentionally agentic and stateful. Audit logs provide the essential accountability backbone for trust, observability, and recovery.

---

## 25. API Keys Table

### Purpose

The `api_keys` table stores non-user or system API credentials that could be used for integration or automation.

### Recommended schema

```sql
CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    key_hash TEXT NOT NULL UNIQUE,
    scopes TEXT[] NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    revoked_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Key record id |
| organization_id | UUID | Related organization |
| user_id | UUID | Owning user |
| name | TEXT | Friendly API key label |
| key_hash | TEXT | One-way hashed credential |
| scopes | TEXT[] | Allowed permissions |
| created_at | TIMESTAMPTZ | Creation time |
| revoked_at | TIMESTAMPTZ | Revocation time |
| expires_at | TIMESTAMPTZ | Expiration time |
| metadata | JSONB | Additional metadata |

### Security note

The system must store only hashed versions of secrets. Raw keys should never be stored in the database.

---

## 26. Sessions Table

### Purpose

The `sessions` table records active or historically relevant user sessions for authentication and operational traceability.

### Recommended schema

```sql
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    session_token_hash TEXT NOT NULL UNIQUE,
    device_info TEXT,
    ip_address TEXT,
    user_agent TEXT,
    started_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ended_at TIMESTAMPTZ,
    revoked_at TIMESTAMPTZ,
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

### Column explanation

| Column | Type | Description |
| --- | --- | --- |
| id | UUID | Session identifier |
| user_id | UUID | Logged-in user |
| session_token_hash | TEXT | Hashed session token |
| device_info | TEXT | Device description |
| ip_address | TEXT | Client IP address |
| user_agent | TEXT | Browsing or runtime agent |
| started_at | TIMESTAMPTZ | Session start |
| ended_at | TIMESTAMPTZ | Session end |
| revoked_at | TIMESTAMPTZ | Session revocation time |
| metadata | JSONB | Additional session context |

---

## 27. Roles & Permissions

CodexOps requires role-aware access because projects, tasks, and execution workflows are collaborative and often sensitive.

### 27.1 Role definitions

| Role | Description |
| --- | --- |
| owner | Full ownership and administrative rights |
| admin | Project administration and governance |
| member | Standard collaboration rights |
| reviewer | Quality review and approval rights |
| viewer | Read-only access |

### 27.2 Permission model

A practical implementation should store named permission entries in a dedicated table or derive them from the `project_members.role` field and a role-to-permission mapping.

### Recommended `roles_permissions` schema

```sql
CREATE TABLE roles_permissions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role TEXT NOT NULL,
    permission TEXT NOT NULL,
    UNIQUE(role, permission)
);
```

### Example permissions

- `project.read`
- `project.write`
- `task.create`
- `task.update`
- `task.review`
- `artifact.read`
- `artifact.create`
- `deployment.create`

---

## 28. Database Relationships

The core relationships are straightforward but important.

### Relationship summary

| Parent | Child | Cardinality |
| --- | --- | --- |
| users | organizations | one-to-many |
| organizations | projects | one-to-many |
| projects | project_members | one-to-many |
| users | project_members | one-to-many |
| projects | tasks | one-to-many |
| tasks | agent_executions | one-to-many |
| tasks | generated_files | one-to-many |
| tasks | reviews | one-to-many |
| tasks | test_results | one-to-many |
| projects | conversations | one-to-many |
| conversations | messages | one-to-many |
| projects | deployments | one-to-many |
| users | notifications | one-to-many |
| users | settings | one-to-one |

### Notes

- `tasks.parent_task_id` introduces a self-referential hierarchy for planning decomposition.
- `project_members` provides user-to-project role mapping and enables collaboration.
- `agent_executions` records the execution path of each specialized agent.
- `generated_files` gives each artifact a durable provenance record.

---

## 29. Foreign Keys

Foreign keys are one of the most important integrity mechanisms in this design.

### Representative examples

```sql
ALTER TABLE projects
    ADD CONSTRAINT fk_projects_organization
    FOREIGN KEY (organization_id) REFERENCES organizations(id);

ALTER TABLE tasks
    ADD CONSTRAINT fk_tasks_project
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;

ALTER TABLE tasks
    ADD CONSTRAINT fk_tasks_parent_task
    FOREIGN KEY (parent_task_id) REFERENCES tasks(id) ON DELETE SET NULL;

ALTER TABLE agent_executions
    ADD CONSTRAINT fk_agent_executions_task
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE;

ALTER TABLE reviews
    ADD CONSTRAINT fk_reviews_execution
    FOREIGN KEY (execution_id) REFERENCES agent_executions(id) ON DELETE CASCADE;
```

### Rationale

These constraints ensure that the system does not leave orphaned tasks, executions, artifacts, or review records behind.

---

## 30. Primary Keys

The default primary key pattern for nearly all mutable business entities is UUID.

### Why UUIDs

- globally unique within distributed or multi-system contexts
- safe for API clients and asynchronous workflows
- easy to generate at the application level
- useful for end-to-end traceability in agent execution systems

### Exceptions

Large append-only tables such as logs may use `BIGSERIAL` for sequence-based performance.

---

## 31. Composite Keys

Composite keys are used where necessary to model uniqueness across a relationship.

### Example

```sql
UNIQUE(project_id, user_id)
```

This is used in `project_members` to prevent duplicate membership records.

### Additional candidate composite keys

- `(role, permission)` in `roles_permissions`
- `(project_id, task_id, version)` in versioned artifact tables if needed in future iterations

---

## 32. Constraints

A production-grade database must apply constraints carefully.

### Recommended constraints

- `NOT NULL` on core business fields
- `UNIQUE` on email, slug, and key fields
- `CHECK` constraints on status fields and booleans where lifetime semantics are meaningful
- referential integrity via foreign keys
- soft-delete semantics using nullable deletion timestamps rather than hard deletes

### Example `CHECK` constraints

```sql
ALTER TABLE tasks
    ADD CONSTRAINT chk_task_status
    CHECK (status IN ('created', 'queued', 'running', 'blocked', 'reviewing', 'completed', 'failed', 'cancelled'));

ALTER TABLE deployments
    ADD CONSTRAINT chk_deployment_status
    CHECK (status IN ('pending', 'success', 'failed'));
```

---

## 33. Unique Indexes

Unique indexes ensure important business invariants remain valid.

### Examples

```sql
CREATE UNIQUE INDEX ux_users_email ON users(email);
CREATE UNIQUE INDEX ux_organizations_slug ON organizations(slug);
CREATE UNIQUE INDEX ux_project_members_project_user ON project_members(project_id, user_id);
CREATE UNIQUE INDEX ux_agents_name ON ai_agents(name);
CREATE UNIQUE INDEX ux_api_keys_hash ON api_keys(key_hash);
CREATE UNIQUE INDEX ux_sessions_token_hash ON sessions(session_token_hash);
```

### Why these matter

These indexes preserve canonical identity and prevent accidental duplicates in tasks, access, and identity records.

---

## 34. Performance Indexes

Performance matters because the product will run interactive workflows and frequent queries against stateful domain objects.

### Recommended indexes

```sql
CREATE INDEX ix_projects_organization_id ON projects(organization_id);
CREATE INDEX ix_tasks_project_id_status ON tasks(project_id, status);
CREATE INDEX ix_tasks_assigned_agent_id ON tasks(assigned_agent_id);
CREATE INDEX ix_agent_executions_task_id_status ON agent_executions(task_id, status);
CREATE INDEX ix_messages_conversation_id_created_at ON messages(conversation_id, created_at);
CREATE INDEX ix_execution_logs_project_id_created_at ON execution_logs(project_id, created_at);
CREATE INDEX ix_notifications_user_id_read_at ON notifications(user_id, read_at, created_at);
CREATE INDEX ix_audit_logs_project_id_created_at ON audit_logs(project_id, created_at);
```

### Why these indexes are necessary

CodexOps will repeatedly query by project and task, by execution status, and by conversation history. These indexes keep operational flow fast and predictable.

---

## 35. Full Text Search

Full-text search is not the central data pattern for CodexOps, but it is useful for conversational and document retrieval.

### Use cases

- searching across conversations
- finding task titles or descriptions
- retrieving generated documentation content
- searching project metadata for concepts or requirements

### PostgreSQL `tsvector` example

```sql
ALTER TABLE messages
    ADD COLUMN search_vector tsvector
    GENERATED ALWAYS AS (
        to_tsvector('english', coalesce(message_text, ''))
    ) STORED;

CREATE INDEX ix_messages_search_vector ON messages USING GIN(search_vector);
```

### Why this helps

It makes the system better at retrieving historical context and project memory when the user revisits a prior workflow.

---

## 36. Row Level Security (RLS)

Supabase RLS is fundamental to CodexOps because the platform has multiple collaborators, roles, and private workspaces.

### RLS objective

Every user should only access data they are authorized to see. RLS enforces this at the database layer rather than relying exclusively on application-only checks.

### Example policy pattern

```sql
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;

CREATE POLICY "project_members_can_read_projects"
ON projects
FOR SELECT
USING (
    EXISTS (
        SELECT 1
        FROM project_members pm
        WHERE pm.project_id = projects.id
          AND pm.user_id = auth.uid()
    )
);
```

### Why RLS matters here

Because the product is collaborative and potentially multi-tenant, RLS ensures a clean access boundary between organizations, projects, and sensitive workflow artifacts.

---

## 37. Authorization Policies

### Policy model

Authorization should be layered across:

- organization membership
- project membership
- task-level permissions
- review permissions
- deployment permissions

### Suggested policy compartmentalization

| Policy area | Enforcement level |
| --- | --- |
| organization access | organization member and role |
| project visibility | project membership |
| task mutations | assigned role + ownership |
| review actions | reviewer or owner permission |
| deployment actions | owner/admin role |
| API key usage | scope-limited access |

### Example policy

```sql
CREATE POLICY "only_owners_or_admins_can_update_project"
ON projects
FOR UPDATE
USING (
    EXISTS (
        SELECT 1
        FROM project_members pm
        WHERE pm.project_id = projects.id
          AND pm.user_id = auth.uid()
          AND pm.role IN ('owner', 'admin')
    )
);
```

---

## 38. Storage Strategy

The database itself stores structured workflow state, but generated files and large deliverables can be stored through Supabase Storage.

### Storage model

| Use case | Storage mechanism |
| --- | --- |
| project metadata, task state, logs | Supabase Postgres |
| generated source files | Supabase Storage or Git-backed references |
| images and uploaded attachments | Supabase Storage |
| binary or large transcripts | object storage with metadata references |

### Why split storage

The relational database should remain the authoritative system of record, while object storage handles large unstructured file payloads efficiently.

---

## 39. File Management

The `generated_files` table is the metadata ledger for file artifacts. The actual file content can live in Supabase Storage or be referenced by repository path.

### File lifecycle

1. agent generates file
2. file content is written or stored in object storage
3. metadata row is inserted into `generated_files`
4. review and test actions reference that file record
5. version increments when content changes

### File management principles

- store only structured metadata in the relational database
- store large or binary payloads externally
- always keep `content_hash` for integrity comparisons
- preserve previous versions with `version` fields or a dedicated version table

---

## 40. Soft Delete Strategy

CodexOps should favor soft delete semantics for key business entities.

### Why soft delete

Soft-deleting preserves:

- recovery capability
- audit continuity
- historical traceability
- user confidence in workflow integrity

### Pattern

Use `deleted_at` rather than physical delete across core business tables such as `projects`, `tasks`, `conversations`, and `notifications`.

### Example

```sql
ALTER TABLE projects ADD COLUMN deleted_at TIMESTAMPTZ;
```

### Query pattern

```sql
SELECT * FROM projects WHERE deleted_at IS NULL;
```

---

## 41. Versioning Strategy

CodexOps needs versioning for both data and generated artifacts.

### Versioning categories

- project artifact versioning
- task output versioning
- conversation or prompt context snapshotting
- deployment record versioning
- review versioning

### Recommendation

Store each artifact version in the metadata layer with an incrementing version number or a dedicated `artifact_versions` table for higher scale.

### Example

```sql
ALTER TABLE generated_files
    ADD COLUMN version INTEGER NOT NULL DEFAULT 1;
```

### Why this matters

The system is not static. Each run can produce new versions of files, tests, docs, and deployment guidance. Versioning ensures user trust and future debugging capability.

---

## 42. Backup Strategy

A production-grade database must be backed up systematically.

### Backup strategy

#### Automated daily backups

Use full or incremental Postgres snapshots on a predictable schedule.

#### Point-in-time recovery

Use Supabase-managed recovery features where supported to enable rollback after data corruption or unintended changes.

#### Critical data categories

- user and org records
- projects and tasks
- execution records and logs
- generated artifacts metadata
- audit logs

### Backup expectation

The platform should recover rapidly from any operational or accidental data problem without forcing users to re-enter all context.

---

## 43. Migration Strategy

CodexOps requires disciplined migrations because the data model will evolve as the product matures.

### Recommended toolchain

Use Postgres migration files with an explicit migration history table and apply them in order during deployment.

### Migration principles

- every schema change must be versioned
- reverse migration should be possible where feasible
- no destructive changes without review
- production data changes should use transactional DDL or carefully validated backfill steps

### Example migration file strategy

```sql
-- 001_create_users.sql
CREATE TABLE users (...);
```

### Why migration hygiene matters

The platform is expected to evolve from hackathon MVP to a larger AI engineering system; without disciplined migrations, schema drift becomes an operational risk.

---

## 44. Scaling Strategy

### Current MVP scale

The initial deployment can remain centralized with Supabase Postgres as the single reliable data source.

### Scaling dimensions

| Dimension | Scaling approach |
| --- | --- |
| Users | logical tenant + project-level scoping |
| Projects | encode ownership + membership patterns |
| Logs | partitioning and append-friendly structure |
| Concurrency | async workers and background execution |
| Artifacts | object storage externalization |

### Future scale pattern

As the system grows, the following upgrades are likely:

- partition `execution_logs` and `audit_logs` by time
- separate read replicas for analytics queries
- specialized worker services for long-running agent tasks
- connection pooling to support concurrency bursts

---

## 45. Performance Optimization

### Optimization strategy

The database should be optimized around the primary read patterns of the application.

### Core performance levers

- strong indexes on project, task, and execution queries
- use `TIMESTAMPTZ` for precise traces
- keep `metadata` JSONB usage bounded and structured
- avoid overly wide table reads for dashboard views
- use partial indexes where status filtering is dominant

### Example partial index

```sql
CREATE INDEX ix_tasks_open ON tasks(project_id, status)
WHERE status IN ('queued', 'running', 'blocked', 'reviewing');
```

---

## 46. Partition Strategy

Partitioning is important for long-lived append-heavy tables.

### Candidate partition tables

- `execution_logs`
- `audit_logs`
- `notifications`
- `messages` if conversation volume grows significantly

### Partitioning recommendation

Partition by `created_at` month or week to preserve query locality and simplify maintenance.

### Example pattern

```sql
CREATE TABLE execution_logs_2026_07
PARTITION OF execution_logs
FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');
```

---

## 47. Query Optimization

The most important queries in CodexOps include:

- all tasks for a project ordered by recent activity
- all executions for a task grouped by run status
- all messages in a conversation ordered by time
- latest generated artifacts for a task
- unread notifications for a user
- recent audit logs for a project

### Query patterns to optimize

- use indexes on project and task foreign keys
- order by `created_at` where timeline queries are frequent
- avoid scanning huge logs tables unless filtered by time or project
- aggregate and summarize repeated telemetry where possible

---

## 48. Security Best Practices

### Security recommendations

- use hashed API key values, never raw secrets
- store session token hashes, not tokens themselves
- restrict RLS usage to explicit project and org membership
- apply least-privilege access on services
- ensure encryption at rest and transit by using managed Postgres defaults
- avoid using wide-open unauthenticated data access in any table

### Recommended security posture

The database should be treated as the enforcement boundary for ownership, role scope, and access to sensitive agent execution context.

---

## 49. Database Monitoring

CodexOps needs database monitoring so that operational issues can be diagnosed quickly.

### Monitor for

- slow query count
- query latency spikes
- deadlocks or lock contention
- bloat in large append tables
- connection pool pressure
- index visibility and unused index growth

### What monitoring should surface

- which project or task runs are slow
- which tables are rising in size unexpectedly
- whether audit or log growth is out of line with expectations
- whether RLS or permissions are causing unexpected access errors

---

## 50. Future Database Improvements

The initial design is viable for hackathon scope, but the database should evolve intentionally.

### Future improvements

- partition large event and log tables
- add materialized views for analytics and delivery dashboards
- add a dedicated artifact version table for strong historical lineage
- add stricter role and permission policy tables for enterprise governance
- introduce denormalized summaries for dashboards, task counts, and activity feeds
- move large unstructured text or retrieval data to specialized search or vector-enabled storage if needed

### Migration direction

CodexOps should remain relational first. If future retrieval capabilities require semantic search or vector indexing, those capabilities can be layered onto the existing relational model rather than replacing it outright.

---

## Conclusion

The CodexOps database design is centered on a clear principle: the database must be the durable truth layer for an autonomous engineering workflow. It must support collaboration, execution, review, tracing, testing, artifact management, deployment readiness, and secure access across a multi-agent system.

Supabase PostgreSQL is the right foundation because it provides the relational integrity, managed operations, auth integration, and RLS model required for a serious, startup-quality AI engineering platform.

The schema described in this document reflects the full product lifecycle of CodexOps: users and organizations, projects and memberships, tasks and agents, executions and logs, conversations and messages, files and reviews, test outcomes and deployments, and finally audit and auth security controls.

This is a production-grade relational design intended to support the current MVP and future expansion into a more robust AI engineering platform.
