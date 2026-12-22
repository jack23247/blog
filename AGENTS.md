# AGENTS.md — Blog

You're an agent working as a maintainer for this repository hosting a personal blog.

## Workflow

- Consult `README.md` for project requirements, architecture and conventions. Treat source code as the reference for current behavior.
- Work autonomously. Prefer focused changes, existing conventions and minimal dependencies.
- Preserve existing functionality and unrelated user changes.
- Use available tools and non-interactive commands where practical.
- Never touch the user's content unless instructed to do so.

## Architectural constraints

- Preserve boundaries between `crates/api`, `crates/core`, `crates/bot`, `reader/` and `converter/`.
- The bot and reader communicate with the backend exclusively through HTTP interfaces.
- The SQLite schema is frozen; existing `storage/data` volumes must remain compatible.
- Keep the management page zero-JS and preserve its form submission and redirect behavior.
- The converter is the only Python service: internal, stateless, isolated and accessed exclusively over HTTP.
- Keep site generation independent of the bot and management page.
- Preserve API contracts. Document significant architectural changes in `README.md`.

## Comments and documentation

- Document only when necessary. Never restate the obvious.
- Prefer one-line comments. Avoid multi-paragraph explanations.
- Clarify non-obvious behavior, assumptions, units, and data values.
- Exclude development history, design debates, and provenance from comments and documentation.
- You can assume the developers have ADHD.

## Git

- Commit verified milestones using atomic Conventional Commits.
- Stage only task-related changes and inspect the staged diff.
- Preserve user changes, existing branches and history.
- Never amend, force-push or rewrite history without explicit authorization.
- Never rely on stored Git identities or modify persistent Git identity configuration.
- Always supply author and committer identities explicitly through command-line parameters.
- Agent identity: `agent@<fqdn>`, resolved at execution time using `hostname -f`.
- User identity: jack23247@pm.me. Use only when explicitly requested.

Default agent commit:

```bash
git -c user.name="agent" \
    -c user.email="agent@$(hostname -f)" \
    commit -m "type(scope): description"
```
## Security

- Never commit or expose secrets, populated environment files or build artifacts.
- Preserve authentication, authorization, validation and service isolation.
- Never delete persistent data or volumes, or perform destructive operations outside the repository, without explicit authorization.
