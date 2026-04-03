---
name: dev-env
description: Find backend and frontend PRs for a workstream (Jira ticket, branch, or PR number) and bring up the full Nexus dev environment with both repos checked out and configured.
allowed-tools: Read Grep Bash Glob AskUserQuestion
argument-hint: "<workstream> (e.g. ANSTRAT-1900, feature/ANSTRAT-1900, or PR number like 522)"
---

The user provides a workstream identifier — a Jira ticket ID (e.g. `ANSTRAT-1900`), a branch name (e.g. `feature/ANSTRAT-1900`), or a PR number (e.g. `522`).

User input: $ARGUMENTS

## Step 0. Locate the repositories

You need to find two git repositories: **nexus** (the Python/FastAPI backend) and **nexus-ui** (the TypeScript/Vite frontend).

### If `config.json` exists

Check for `${CLAUDE_SKILL_DIR}/config.json`. If it exists, read it for `nexus_dir`, `nexus_ui_dir`, `nexus_repo`, and `nexus_ui_repo`. Verify the directories actually exist before using them.

### If `config.json` is missing or incomplete

Try to auto-discover the repos. From the current working directory, search upward and in sibling directories for:

- A directory containing `pyproject.toml` with `name = "nexus"` — this is the backend.
- A directory containing `package.json` with `"name": "@ansible/nexus"` or a `packages/nexus-ui/` subdirectory — this is the frontend.

Common layouts to check:
```
.                          # current dir might be one of the repos
../nexus, ../nexus-ui      # sibling directories
../*/nexus, ../*/nexus-ui   # one level up
```

Also try running `git remote -v` in candidate directories to identify them by their GitHub remote URL.

### If auto-discovery fails

Ask the user for the paths:
- "Where is the nexus (backend) repo? (e.g. ~/projects/nexus)"
- "Where is the nexus-ui (frontend) repo? (e.g. ~/projects/nexus-ui)"

### Determine GitHub repo identifiers

For each repo, run `gh repo view --json nameWithOwner -q .nameWithOwner` to get the `owner/repo` identifier. This is needed for PR lookups.

## Step 1. Pull latest main on both repos

For each repo:
```
git checkout main
git pull --rebase
```

## Step 2. Find the workstream PRs

Using the user's input, search for matching PRs in **both** repos. Try these strategies:

- **PR number given**: Use `gh pr view <number>` in the relevant repo to get the branch name, then search the other repo for a PR on the same branch or with the same ticket ID.
- **Jira ticket ID given** (e.g. `ANSTRAT-1900`): Search both repos with `gh pr list --search "<ticket>"` for PRs matching the ticket in branch or title.
- **Branch name given**: Search both repos with `gh pr list --head "<branch>"`.

Report what you find: PR number, title, branch, and state for each repo. If no PR exists in one repo but a matching remote branch does, note that.

## Step 3. Checkout the workstream branches

Checkout the feature branch in each repo. If only one repo has a matching branch/PR, checkout that branch and leave the other on `main`.

## Step 4. Configure the frontend to use the real backend

The UI's Vite proxy defaults to the mock API (`localhost:3000`). Override it to use the real backend:

- Check if `<nexus-ui>/packages/nexus-ui/.env.local` exists with `VITE_API_URL=http://localhost:8000`.
- If not, create it. This file is gitignored and won't be committed.

Also check that `<nexus-ui>/packages/nexus-ui/vite.config.ts` has `allowedHosts: true` in the `server` config block so the UI is accessible from other machines on the network. If not present, add it after the `strictPort` line.

## Step 5. Clean and start the database

In the nexus repo:
1. Run `make db-clean` to wipe the database for a clean slate.
2. Run `make services-run` and wait for the "All services started" message.

## Step 6. Start the backend API

In the nexus repo, run `make dev` in the background. Wait for the server to be listening on port 8000 (check with `ss -tlnp | grep 8000`).

## Step 7. Install frontend dependencies and start the UI

In the nexus-ui repo:
1. Run `npm install` to ensure dependencies are current for the branch.
2. Kill any existing process on port 5173.
3. Run `npm run start:ui` in the background. Wait for Vite to report ready on port 5173.

## Step 8. Report the result

Summarize:
- Which branches are checked out in each repo
- Which PRs were found (with numbers, titles, and links)
- Service URLs:

| Service      | URL                          |
|--------------|------------------------------|
| Nexus UI     | http://localhost:5173        |
| Nexus API    | http://localhost:8000        |
| API Docs     | http://localhost:8000/docs   |
| Temporal UI  | http://localhost:8081        |
