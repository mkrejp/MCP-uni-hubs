# Agent Guide

MCP Uni Hubs is a dependency-light Node.js ES-module app. Keep this entrypoint short and load only the task-specific reference.

## Start here

1. `README.md`
2. `docs/README.md`
3. One task-linked doc from the table below

## Route by task

| Task | Read next |
| --- | --- |
| Understand startup / request flow | `docs/architecture/runtime-flow.md` |
| Change data or config | `docs/architecture/data-models.md` |
| Change auth / ACL behavior | `docs/architecture/authorization.md` |
| Change a service or plugin boundary | `docs/architecture/components.md` |
| Configure secrets | `.github/skills/configure-secret-store/SKILL.md` |
| Add or modify a plugin | `.github/skills/plugin-development/SKILL.md` |
| Deploy or debug on Railway | `docs/platforms/railway.md` |

## Rules

- Run the project’s relevant tests after behavior changes.
- Keep secrets runtime-only; never commit usable credentials.
- `tmp/` and `logs/` are generated; do not include them in edits.
- Preserve unrelated work and avoid broad doc loading.
