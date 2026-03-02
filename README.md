# SpacetimeDB Skill for Claude Code

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) that gives Claude deep knowledge of the **SpacetimeDB TypeScript Server SDK v2** — schema patterns, reducers, procedures, CLI commands, HTTP API, error handling, and common gotchas.

> Built on the [Agent Skills](https://agentskills.io) open standard. Works with Claude Code, Cursor, Windsurf, and any editor that supports the standard.

## What It Does

When this skill is installed, Claude automatically knows how to:

- Define tables with correct column types and constraints
- Write reducers (atomic mutations) and procedures (return values + HTTP)
- Use `ctx.withTx()` for transactional DB access in procedures
- Make synchronous HTTP calls with `ctx.http.fetch()`
- Handle errors with `SenderError` vs `Error`
- Set up lifecycle hooks (`init`, `clientConnected`, `clientDisconnected`)
- Create scheduled reducers for background jobs
- Use the SpacetimeDB CLI (`build`, `publish`, `call`, `sql`, `logs`)
- Call the SpacetimeDB HTTP API from external clients
- Avoid common pitfalls (no global state, double-encoded JSON, `withTx` idempotency)

## Install

### Claude Code (personal — all projects)

```bash
mkdir -p ~/.claude/skills/spacetimedb
curl -o ~/.claude/skills/spacetimedb/SKILL.md \
  https://raw.githubusercontent.com/knightowl/spacetimedb-skill/main/SKILL.md
```

### Claude Code (project — this repo only)

```bash
mkdir -p .claude/skills/spacetimedb
curl -o .claude/skills/spacetimedb/SKILL.md \
  https://raw.githubusercontent.com/knightowl/spacetimedb-skill/main/SKILL.md
```

### Cursor / Windsurf

Copy `SKILL.md` into your project's rules directory or reference it in your editor's AI config.

### Manual

Just copy `SKILL.md` to wherever your editor looks for AI context files.

## Usage

Once installed, Claude uses the skill automatically when you're working on SpacetimeDB code. You can also invoke it directly:

```
/spacetimedb
```

### Example prompts that trigger the skill

- "Create a SpacetimeDB table for tracking orders"
- "Write a procedure that calls an external API and saves the result"
- "How do I publish my module to SpacetimeDB cloud?"
- "Add a scheduled reducer that runs every 5 minutes"
- "What's the CLI command to update a config value?"

## What's Covered

| Section | Topics |
|---|---|
| **Schema & Tables** | `table()`, `schema()`, column types, constraints, structured types |
| **DB Operations** | insert, find, filter, update, delete, iterate, count |
| **Reducers** | Atomic mutations, ACID guarantees, no I/O |
| **Procedures** | Return values, `ctx.withTx()`, `ctx.http.fetch()` |
| **Lifecycle Hooks** | `init`, `clientConnected`, `clientDisconnected` |
| **Error Handling** | `SenderError` vs `Error`, transaction rollback |
| **Scheduled Reducers** | One-time and repeating jobs, `ScheduleAt` |
| **Context Objects** | `ReducerCtx`, `ProcedureCtx`, `TransactionCtx` |
| **CLI Commands** | build, publish, call, sql, logs, dev, generate |
| **HTTP API** | REST endpoints, WebSocket subscribe, client examples |
| **Gotchas** | 8 common pitfalls with solutions |
| **Migration Rules** | What's allowed vs requires `--delete-data` |

## Updating

Pull the latest version:

```bash
curl -o ~/.claude/skills/spacetimedb/SKILL.md \
  https://raw.githubusercontent.com/knightowl/spacetimedb-skill/main/SKILL.md
```

## Contributing

PRs welcome! If the SpacetimeDB SDK adds new features or changes patterns, feel free to update `SKILL.md` and open a pull request.

### Guidelines

- Keep examples practical and copy-pasteable
- Include gotchas you've hit in real projects
- Test that Claude produces correct code with the updated skill

## License

[MIT](LICENSE)
