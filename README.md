# nexus-dev-env

A Claude Code skill plugin for managing the Nexus multi-repo development environment.

## What it does

Given a workstream identifier (Jira ticket, branch name, or PR number), the `/dev-env` skill will:

1. **Pull rebase** both `nexus` (backend) and `nexus-ui` (frontend) repos to latest main
2. **Find matching PRs** in both repos for the workstream
3. **Checkout** the correct feature branches
4. **Configure** the frontend to proxy API requests to the real backend (not the mock API)
5. **Clean the database** and start all backend services (PostgreSQL, Redis, Temporal, OPA, MCP)
6. **Start the API** dev server with auto-reload
7. **Install dependencies** and start the UI dev server

## Usage

```
/dev-env ANSTRAT-1900
/dev-env feature/ANSTRAT-1900
/dev-env 522
```

## Configuration

The skill auto-discovers the `nexus` and `nexus-ui` repos by searching the current directory, sibling directories, and parent directories for known project markers (`pyproject.toml`, `package.json`). If it can't find them, it will prompt you for the paths.

Optionally, copy `skills/dev-env/config.example.json` to `skills/dev-env/config.json` and edit it to skip discovery:

```json
{
  "nexus_dir": "~/ansible/nexus-system/nexus",
  "nexus_ui_dir": "~/ansible/nexus-system/nexus-ui",
  "nexus_repo": "automation-nexus/nexus",
  "nexus_ui_repo": "automation-nexus/nexus-ui"
}
```

The `nexus_repo` and `nexus_ui_repo` fields are also optional — the skill will detect them from the git remote if omitted.

## Installation

```bash
git clone git@github.com:matburt/nexus-dev-env.git
claude plugin marketplace add $(pwd)/nexus-dev-env
claude plugin install nexus-dev-env
```

## Service URLs

After running, the following services are available:

| Service      | URL                          |
|--------------|------------------------------|
| Nexus UI     | http://localhost:5173        |
| Nexus API    | http://localhost:8000        |
| API Docs     | http://localhost:8000/docs   |
| Temporal UI  | http://localhost:8081        |

## Prerequisites

- `gh` CLI authenticated with GitHub
- `uv` (Python package manager)
- `podman` and `podman-compose`
- `node` and `npm`
