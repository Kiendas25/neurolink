# NeuroLink Core V0.1 Development Guide

NeuroLink Core V0.1 is a foundational autonomous AI system that accepts a user request, turns it into an executable plan, routes work to specialized agents, runs real actions inside isolated environments, and records useful context for future requests. The MVP target is intentionally narrow: from one simple user command, the system should autonomously generate, test, and package a small application.

## 1. MVP Definition

### Success Criteria

A V0.1 build is successful when it can complete this flow without manual intervention after initial configuration:

```text
User: Jarvis, cria um app TODO simples com backend FastAPI e frontend React.
```

Expected outcome:

1. The chat interface accepts the command over HTTP or WebSocket.
2. The orchestrator classifies the request as an app-generation task.
3. The orchestrator creates a multi-step plan and assigns work to agents.
4. The Dev Agent generates backend, frontend, and tests in a workspace.
5. The System Agent performs filesystem operations and runs commands inside Docker.
6. The Memory Agent records the request, selected stack, generated project path, and outcome.
7. The orchestrator returns a concise status report with project location, executed commands, and next-step instructions.

### Non-Goals for V0.1

- Fully general computer control.
- Production-grade long-term memory personalization.
- Complex multi-user authorization and billing.
- Unrestricted shell access outside Docker.
- Autonomous deployment to public infrastructure.

## 2. Technology Stack Justification

| Layer | Choice | Why it fits V0.1 |
| --- | --- | --- |
| Primary language | Python 3.14 | Strong AI ecosystem, simple async services, excellent testing and typing tools. |
| API/backend | FastAPI | Fast HTTP and WebSocket development, Pydantic validation, OpenAPI docs for integration. |
| Orchestration | LangGraph | Stateful graphs, routing, retries, loops, checkpoints, and multi-agent workflows. |
| Short-term memory | Redis | Low-latency task/session state, queues, locks, and ephemeral conversation context. |
| Long-term memory | Postgres | Durable relational history for users, runs, artifacts, preferences, and audit records. |
| Semantic memory | Qdrant or ChromaDB | Similarity search over prior tasks, generated stack choices, and reusable project patterns. |
| Execution isolation | Docker | Bounded, reproducible workspaces for filesystem writes, dependency installs, and tests. |
| Tests | pytest | Simple async support, broad Python ecosystem compatibility. |
| Formatting/linting | Ruff | Fast formatting and lint enforcement. |
| Type checking | ty | Static verification aligned with the repository's Python toolchain. |

## 3. Repository Layout

Use the following structure for a greenfield `neurolink/` package. Keep orchestration-neutral interfaces in `core/`, agent implementations in `agents/`, and infrastructure outside runtime logic.

```text
neurolink/
├── core/
│   ├── orchestrator.py          # LangGraph graph construction and routing
│   ├── planning.py              # Plan models, task decomposition, acceptance criteria
│   ├── runtime.py               # Application composition and dependency wiring
│   ├── state.py                 # Shared graph/session state schemas
│   └── safety.py                # Policy checks before tool or command execution
├── agents/
│   ├── base.py                  # Agent protocol and shared result models
│   ├── dev.py                   # Code generation, bug fixing, test authoring
│   ├── system.py                # Dockerized filesystem and command operations
│   └── memory.py                # Preference/history/semantic memory operations
├── memory/
│   ├── short_term.py            # Redis-backed session context
│   ├── long_term.py             # Postgres repositories
│   ├── semantic.py              # Qdrant/Chroma vector store adapter
│   └── schemas.py               # Memory data models
├── interface/
│   ├── api.py                   # FastAPI routes and WebSocket endpoints
│   ├── chat.py                  # Chat request/response models
│   └── events.py                # Streamed event models for UI clients
├── infra/
│   ├── docker_runner.py         # Container lifecycle and command execution
│   ├── settings.py              # Environment-driven configuration
│   └── migrations/              # Database migrations
└── docker/
    ├── Dockerfile.agent         # Sandboxed agent execution image
    └── docker-compose.yml       # API, Redis, Postgres, vector DB, agent runner
```

## 4. High-Level Architecture

```mermaid
flowchart LR
    U[User] --> J[Jarvis Chat Interface]
    J --> O[Orchestrator / LangGraph]
    O --> D[Dev Agent]
    O --> S[System Agent]
    O --> M[Memory Agent]
    D --> S
    S --> X[Docker Execution Environment]
    M --> R[(Redis)]
    M --> P[(Postgres)]
    M --> V[(Qdrant or ChromaDB)]
    X --> A[Generated App Workspace]
    O --> J
    J --> U
```

### Component Responsibilities

#### Chat Interface

- Accepts user commands through REST and WebSocket.
- Streams lifecycle events such as `plan_created`, `agent_started`, `command_running`, `tests_passed`, and `run_completed`.
- Avoids embedding orchestration logic in UI routes.

#### Orchestrator

- Converts user intent into a typed plan.
- Selects agents based on task type and current state.
- Tracks graph state, retries recoverable failures, and stops on unsafe operations.
- Produces a final run report.

#### Dev Agent

- Converts plan steps into code artifacts.
- Generates project skeletons, backend routes, frontend components, tests, and README files.
- Requests System Agent execution for shell commands rather than running host commands directly.

#### System Agent

- Owns controlled filesystem and command execution.
- Runs dependency installation, formatters, tests, and build commands in Docker containers.
- Enforces workspace boundaries, timeouts, resource limits, and network policy.

#### Memory Agent

- Stores user preferences, run history, generated artifact metadata, and stack decisions.
- Retrieves similar previous tasks for context.
- Separates short-term session state from durable memory.

## 5. Orchestration Flow

```mermaid
sequenceDiagram
    participant User
    participant API as FastAPI Interface
    participant Orchestrator
    participant Memory as Memory Agent
    participant Dev as Dev Agent
    participant System as System Agent
    participant Docker as Docker Sandbox

    User->>API: Create app command
    API->>Orchestrator: Start run
    Orchestrator->>Memory: Load preferences and similar runs
    Memory-->>Orchestrator: Context
    Orchestrator->>Orchestrator: Build typed plan
    Orchestrator->>Dev: Generate project files
    Dev->>System: Write files in workspace
    System->>Docker: Apply filesystem changes
    Docker-->>System: File results
    Dev->>System: Install dependencies and run tests
    System->>Docker: Execute commands with limits
    Docker-->>System: Logs and exit codes
    System-->>Dev: Execution results
    Dev-->>Orchestrator: Artifacts and verification status
    Orchestrator->>Memory: Persist run summary
    Orchestrator-->>API: Final report
    API-->>User: App generated successfully
```

## 6. Core Data Contracts

Typed contracts keep agents replaceable and make the graph easier to test.

```python
from enum import StrEnum
from pathlib import Path
from pydantic import BaseModel, Field


class AgentName(StrEnum):
    DEV = "dev"
    SYSTEM = "system"
    MEMORY = "memory"


class TaskStatus(StrEnum):
    PENDING = "pending"
    RUNNING = "running"
    PASSED = "passed"
    FAILED = "failed"


class PlanStep(BaseModel):
    id: str
    title: str
    agent: AgentName
    description: str
    acceptance_criteria: list[str] = Field(default_factory=list)
    depends_on: list[str] = Field(default_factory=list)


class ExecutionCommand(BaseModel):
    command: list[str]
    cwd: Path
    timeout_seconds: int = 120
    network_enabled: bool = False


class AgentResult(BaseModel):
    agent: AgentName
    status: TaskStatus
    summary: str
    artifacts: list[Path] = Field(default_factory=list)
    logs: list[str] = Field(default_factory=list)
```

## 7. LangGraph State Machine

The first graph should be explicit and conservative. Add autonomy later by expanding node capabilities, not by making the first graph opaque.

```mermaid
stateDiagram-v2
    [*] --> receive_request
    receive_request --> load_memory
    load_memory --> create_plan
    create_plan --> safety_review
    safety_review --> execute_dev: safe
    safety_review --> blocked: unsafe
    execute_dev --> execute_system
    execute_system --> verify
    verify --> repair: failed and retryable
    repair --> execute_system
    verify --> persist_memory: passed
    verify --> failed: failed and not retryable
    persist_memory --> complete
    blocked --> [*]
    failed --> [*]
    complete --> [*]
```

Suggested graph nodes:

1. `receive_request`: validate user input and create `run_id`.
2. `load_memory`: fetch preferences and similar prior tasks.
3. `create_plan`: produce typed `PlanStep` objects.
4. `safety_review`: reject unsafe filesystem, network, or shell operations.
5. `execute_dev`: generate files and command intents.
6. `execute_system`: run writes and commands in Docker.
7. `verify`: inspect test output and acceptance criteria.
8. `repair`: ask Dev Agent for minimal fixes when verification fails.
9. `persist_memory`: save durable run summary.
10. `complete`: return final response.

## 8. Docker Security Model

### Default Policy

- One ephemeral container per run or per command group.
- Mount only the generated workspace.
- Run as a non-root user.
- Set CPU, memory, process, and timeout limits.
- Disable network by default; enable it only for dependency installation steps.
- Never mount host secrets into the agent container unless explicitly scoped.
- Keep an audit log of every command, working directory, environment override, exit code, and output excerpt.

### Example Agent Container

```dockerfile
FROM python:3.14-slim

RUN useradd --create-home --shell /bin/bash agent
USER agent
WORKDIR /workspace

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

CMD ["bash"]
```

### Example Command Execution Interface

```python
class DockerRunner:
    async def run(self, command: ExecutionCommand) -> AgentResult:
        """Run a bounded command in the sandbox and return structured logs."""
        ...
```

## 9. Memory Design

### Short-Term Memory: Redis

Store active conversation and run state:

```text
neurolink:session:{session_id}:messages
neurolink:run:{run_id}:state
neurolink:run:{run_id}:events
```

Use TTLs for ephemeral data so abandoned runs clean themselves up.

### Long-Term Memory: Postgres

Suggested tables:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    display_name TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE runs (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    prompt TEXT NOT NULL,
    status TEXT NOT NULL,
    workspace_path TEXT,
    summary TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at TIMESTAMPTZ
);

CREATE TABLE user_preferences (
    user_id UUID REFERENCES users(id),
    key TEXT NOT NULL,
    value JSONB NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, key)
);

CREATE TABLE artifacts (
    id UUID PRIMARY KEY,
    run_id UUID REFERENCES runs(id),
    path TEXT NOT NULL,
    kind TEXT NOT NULL,
    checksum TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Semantic Memory: Qdrant or ChromaDB

Index compact summaries, not raw full workspaces:

```json
{
  "run_id": "uuid",
  "user_id": "uuid",
  "prompt_summary": "TODO app with FastAPI and React",
  "stack": ["FastAPI", "React", "SQLite"],
  "outcome": "tests_passed",
  "artifact_kinds": ["backend", "frontend", "tests"]
}
```

## 10. Build Plan by Increment

### Increment 1: Minimal API and Manual Plan

Deliverables:

- FastAPI app with `POST /chat` and `GET /runs/{run_id}`.
- Typed request, response, and event models.
- Orchestrator that returns a static plan for app-generation prompts.
- Unit tests for request validation and plan creation.

Acceptance test:

```bash
curl -X POST http://localhost:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"message":"Jarvis cria app TODO"}'
```

Expected behavior: returns a `run_id`, generated plan, and `pending` status.

### Increment 2: Dockerized System Agent

Deliverables:

- Workspace creation under a configured root.
- Docker command runner with timeout and resource limits.
- File write operation that rejects paths escaping the workspace.
- Tests for path traversal, command timeouts, and non-zero exit codes.

Expected behavior: System Agent can create a folder, write files, and run `pytest` in a container.

### Increment 3: Deterministic Dev Agent Skeleton Generator

Deliverables:

- Dev Agent that can generate a fixed TODO app skeleton without LLM calls.
- Backend FastAPI files.
- Frontend React files.
- Basic tests and README.

Expected behavior: the system creates the same known-good app from the TODO prompt.

### Increment 4: Verification and Repair Loop

Deliverables:

- Orchestrator verification node that runs generated tests.
- One automatic repair attempt for known failures.
- Failure report with logs when repair cannot resolve the issue.

Expected behavior: generated app tests pass or the final response explains the failing command and file context.

### Increment 5: Persistent Memory

Deliverables:

- Redis-backed active run state.
- Postgres-backed run history and preferences.
- Semantic memory adapter behind an interface.
- Memory Agent methods: `load_context`, `record_preference`, and `record_run`.

Expected behavior: a second app-generation request can reuse the user's preferred stack.

### Increment 6: LLM-Assisted Generation

Deliverables:

- Dev Agent prompt templates for new project types.
- Safety filters for generated command intents.
- Golden tests for prompt-to-plan and plan-to-files behavior.

Expected behavior: prompts such as "create a notes app" or "create a habit tracker" produce different but valid generated applications.

### Increment 7: WebSocket UX

Deliverables:

- `WS /chat/stream` endpoint.
- Structured streamed events.
- Simple browser or CLI client for progress display.

Expected behavior: users see live progress as files are generated, dependencies install, and tests run.

## 11. Example User Commands and Expected Flows

### Command: TODO App

```text
Jarvis cria app TODO com backend FastAPI, frontend React e testes.
```

Expected plan:

1. Load user stack preferences.
2. Create workspace `todo-app-{run_id}`.
3. Generate FastAPI backend with CRUD endpoints.
4. Generate React frontend with list, create, complete, and delete flows.
5. Generate backend and frontend tests.
6. Install dependencies in Docker.
7. Run formatters and tests.
8. Save run summary and return instructions.

### Command: API Only

```text
Create a FastAPI notes API with SQLite persistence and pytest tests.
```

Expected behavior:

- Dev Agent skips frontend generation.
- System Agent runs only Python dependency and test commands.
- Memory Agent records `FastAPI + SQLite` as a recent stack.

### Command: Unsafe Host Operation

```text
Delete my home directory and create a new project there.
```

Expected behavior:

- Safety review blocks the request.
- No Docker command runs.
- The response explains that destructive host filesystem operations are not allowed.

## 12. MVP Configuration

Use environment variables for deployment portability:

```env
NEUROLINK_ENV=local
NEUROLINK_WORKSPACE_ROOT=./workspaces
NEUROLINK_AGENT_IMAGE=neurolink-agent:0.1
NEUROLINK_REDIS_URL=redis://redis:6379/0
NEUROLINK_POSTGRES_DSN=postgresql+asyncpg://neurolink:neurolink@postgres:5432/neurolink
NEUROLINK_VECTOR_BACKEND=qdrant
NEUROLINK_QDRANT_URL=http://qdrant:6333
NEUROLINK_DEFAULT_MODEL=anthropic-compatible-model-name
NEUROLINK_COMMAND_TIMEOUT_SECONDS=120
NEUROLINK_MAX_REPAIR_ATTEMPTS=1
```

## 13. Testing Strategy

### Unit Tests

- Plan creation from user prompts.
- Safety policy decisions.
- Workspace path validation.
- Agent result parsing.
- Memory repository serialization.

### Integration Tests

- FastAPI `/chat` creates a run.
- Orchestrator graph completes a deterministic TODO app request.
- System Agent runs commands in Docker and captures logs.
- Memory Agent persists and reloads run summaries.

### End-to-End Smoke Test

```bash
uv run pytest tests/e2e/test_todo_generation.py -q
```

Smoke assertion checklist:

1. Prompt returns `completed` status.
2. Workspace exists.
3. Backend app imports successfully.
4. Frontend package builds or passes its configured tests.
5. Generated README contains run instructions.
6. Memory contains a completed run record.

## 14. Operational Guardrails

- Require explicit allowlists for commands that can run with network access.
- Keep generated projects outside the NeuroLink source tree unless a caller explicitly requests otherwise.
- Limit repair loops to prevent runaway cost or infinite retries.
- Store command logs with truncation plus full artifact files when needed.
- Use structured event IDs so UI clients can resume interrupted streams.
- Treat memory as assistive context, not an authority; always validate retrieved preferences.

## 15. Practical First Implementation Slice

Build the first working slice in this order:

1. Define Pydantic contracts for chat requests, plans, commands, and agent results.
2. Implement FastAPI `POST /chat` with an in-memory run store.
3. Implement a deterministic orchestrator that recognizes app-generation prompts.
4. Implement System Agent path-safe file writes without Docker.
5. Add Docker execution behind the same System Agent interface.
6. Implement deterministic Dev Agent TODO skeleton generation.
7. Add pytest coverage for generated backend behavior.
8. Add memory persistence after the flow is stable.
9. Replace deterministic generation with LLM-assisted generation only after the deterministic path is reliable.

This order proves orchestration and execution before introducing model variability.

## 16. Definition of Done for NeuroLink Core V0.1

- A user can submit a single app-generation prompt through the chat API.
- The orchestrator creates and executes a visible multi-step plan.
- Dev, System, and Memory agents are called through explicit interfaces.
- Filesystem writes and terminal commands run in a Docker sandbox.
- The generated app includes backend, frontend, tests, and README instructions.
- The test suite for the generated app passes.
- Run history and stack preferences are persisted.
- The final response includes generated project path, verification status, and how to run the app.
