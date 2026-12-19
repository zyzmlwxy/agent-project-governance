<!-- APG-MANAGED: schema=1 version=1.2.6 -->
# APG bootstrap and resume

For a target project URL, follow [BOOTSTRAP.md](BOOTSTRAP.md). For an initialized project, follow its own root AGENTS.md, manifest, security and task-selection rules. Do not assume central repository permissions apply to target repositories.

# APG Agent Entry (v1.0)

## Mandatory startup
1. Read this file, `docs/AI_HANDOFF.md`, `docs/PROJECT_STATUS.md`, `.agent/WORKFLOW.md`, `.agent/SECURITY.md`.
2. Check Git status, main HEAD, open Issues, PRs and recent merged work; distinguish remote facts from local uncommitted changes.
3. Read `docs/LOCAL_PRIVATE.md` and check local private files without exposing their contents.
4. Before any implementation, search duplicate Issues/PRs and existing code.
5. Summarize confirmed state, uncertainty, current task, plan and permissions.

## Project language
Use **Rust** as the primary language for a new software project unless the user or approved project requirements explicitly specify another language. Record the choice and its basis in `docs/PROJECT_RULES.md`. On adoption or resume, preserve the existing project language and read that record before coding. Adding APG alone does not authorize scaffolding or migration.

## Source of truth
- **Mandatory**: follow `.agent/GIT_SOURCE_OF_TRUTH.md` throughout development. Every non-secret in-scope source file and deliverable must be committed, pushed and independently verified on the authorized project Git remote before being reported as delivered; local-only edits, commits, ZIPs or chat output are not durable delivery.
- GitHub Issues: tasks and acceptance criteria.
- Git history/PRs: code changes and reviews.
- Actual tests/deployment evidence: verified behavior.
- `docs/PROJECT_STATUS.md`: concise project snapshot; `docs/AI_HANDOFF.md`: resumable work checkpoint.
- When sources conflict, verify and report; never silently overwrite.

## Safety
- No secrets in Git, PR, Issue, logs or reports.
- No destructive operation, production deployment or privilege change without applicable authorization.
- Single active execution owner per task; handoff explicitly releases ownership.
- Follow `.agent/` rules and project-specific `docs/PROJECT_RULES.md`.

## Issue and instruction continuity (v1.2)
Read `.agent/ISSUE_LIFECYCLE.md` before recording, fixing or closing problems; read `.agent/DISPATCH_PROTOCOL.md` before issuing any new agent instruction or handoff. Keep unique dispatch IDs, preserve attempt history and verify real test evidence.

## Nontechnical issue register
Maintain `docs/ISSUE_REGISTER.md` alongside canonical GitHub Issues. Every problem needs a plain-language description, impact, confirmed or uncertain cause, handling progress, outcome and next step. Read `.agent/templates/ISSUE_PUBLIC.md` for the format. No code, commands, SHA or technical stack traces in the public-facing description.

## New problem discovery gate
After every execution, report newly discovered out-of-scope repair candidates as a simple temporary numbered list (1, 2, 3...). Wait for the user's explicit selection before creating/updating GitHub issue records and allocating permanent unique IDs. Follow `.agent/ISSUE_DISCOVERY.md`. Existing task evidence must still be recorded normally.

## Goal-first execution
Prioritize the current authorized objective. Minor-impact or demonstrably rare, bounded, nonblocking issues may be deferred and listed in the final numbered discovery report; serious, safety-critical or acceptance-blocking problems may not be silently skipped. Follow `.agent/GOAL_FIRST.md` and `.agent/ISSUE_DISCOVERY.md`.

## Environment incidents and prior-fix-first recovery
Before diagnosing connection, SSH/NAS, permission, tool or workspace failures, search `docs/ENVIRONMENT_INCIDENTS.md`, `docs/LOCAL_PRIVATE.md`, existing Issues/PRs and execution reports. Follow `.agent/ENVIRONMENT_RECOVERY.md`. For incidents within authorized work, record the encountering Agent, environment, sanitized symptoms, attempts and resolution in Git using authorized documentation writes. Local key file paths may be referenced subject to repository visibility and privacy; never commit key material, passphrases or tokens. New out-of-scope feature defects still require user confirmation.
