# Web App Builder v3

Harness multi-agent Web application building plugin. **Command acts as
the Harness controller, orchestrating agents via `claude -p` independent
processes.** Fixed tech stack: Spring Boot 3 + SQLite (backend), React
18 + Vite (frontend), with no external dependencies.

------------------------------------------------------------------------

## Workflow

User triggers `/build-app <requirements>`

The Command initializes the project, then sequentially invokes: -
Requirement Planner - Architect - Task Decomposer - Developer → Reviewer
→ Playwright Test → Acceptance

The loop continues until all Sprints are completed.

------------------------------------------------------------------------

## Key Design: Command Executes Playwright Directly

-   Developer generates code and test files
-   Command runs `npx playwright test`
-   Real browser execution (not simulated)
-   Acceptance agent evaluates based on real test results

------------------------------------------------------------------------

## Agent Context Isolation

Each `claude -p` call runs in: - Independent process - Independent
context

Shared state exists only in the file system.

------------------------------------------------------------------------

## Quick Start

``` bash
# Install plugin
claude plugin marketplace add ./web-app-builder
claude plugin install web-app-builder
/reload-plugins

# Start building
/build-app Build a task management system supporting create/complete/delete todos

# Check progress
/build-status

# Resume after interruption
/build-resume
```

------------------------------------------------------------------------

## Tech Stack (Fixed)

Backend: Spring Boot 3 + SQLite (no MySQL/Redis/MQ) Frontend: React 18 +
Vite (no heavy libraries) Testing: Playwright (must cover all
UI/actions) Persistence: SQLite file (`./data/app.db`)

------------------------------------------------------------------------

## File Structure

.web-app-builder/ - build-state.json - product-spec.md -
architecture.md - feature_list.json - task-list.json - api-contract.md -
start-dev.sh - playwright.config.ts - package.json - tests/ - sprints/ -
logs/

backend/ (Spring Boot 3) frontend/ (React 18 + Vite)
