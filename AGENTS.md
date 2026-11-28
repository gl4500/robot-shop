# AGENTS.md: robot-shop

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
A fork of instana/robot-shop, a sample microservices shop (Node, Java, Python, Go, PHP, MongoDB, MySQL, Redis, RabbitMQ, Nginx) used for monitoring demos.

## Scope
- Work only inside this repository.
- Keep this fork close to upstream. Change only the services a task names.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | per service; Docker Compose |  |
| Dependencies | per-service `package.json` / `requirements.txt` |  |
| Tests | none at the root |  |
| Lint / SAST | none |  |
| Hooks | none |  |
| CI | `.github/workflows/push.yml`: `docker-compose build` on push to `master` | Builds only, no push |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `master`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first for behavior changes where tests exist: watch the new test fail, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator.
- Never skip hooks without operator authorization.

## Safety
- Never deploy: `K8s/` (Helm, Istio, autoscaling), `OpenShift/`, `DCOS/` and the Swarm scripts change real clusters. `docker-compose push` publishes images. All of these need operator authorization.
- Run the load generator (`load-gen/`, `docker-compose-load.yaml`) only when the task asks.
- The tracked `.env` holds only image registry and tag settings. Never add credentials to it; `INSTANA_AGENT_KEY` comes from the environment.
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator. Delete only by exact path.
- This repository is public. Put no local paths, machine names, credentials or private project details in tracked files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
`README.md`, `K8s/README.md`, `K8s/helm/README.md`, `OpenShift/README.md`, `load-gen/README.md`.
