---
name: spacetimedb
description: >
  SpacetimeDB TypeScript Server SDK v2 reference. Use when writing SpacetimeDB
  modules, tables, reducers, procedures, CLI commands, or debugging SpacetimeDB
  issues. Covers schema patterns, context objects, HTTP API, error handling,
  deployment, and remote config management.
---

# SpacetimeDB TypeScript Server SDK v2 — Complete Reference

## Imports

```typescript
import { schema, table, t, SenderError, ScheduleAt, TimeDuration } from 'spacetimedb/server';
import type { ProcedureCtx, TransactionCtx } from 'spacetimedb/server';
```

---

## Schema & Tables

Tables are defined with `table()` and registered via `schema()`. The schema **must** be the default export.

```typescript
const users = table(
  { public: true },
  {
    identity: t.identity().primaryKey(),
    name: t.string(),
    email: t.string().unique(),
    score: t.u32().index('btree'),
    bio: t.string().optional(),
  }
);

const spacetimedb = schema({ users });
export default spacetimedb;
```

The object key in `schema({})` becomes the DB accessor: `ctx.db.users`.

### Table Options

| Option | Type | Description |
|---|---|---|
| `public` | `boolean` | Clients can subscribe/query. Default: `false` |
| `scheduled` | `() => reducer` | Links table to a scheduled reducer |

### Column Types

| Type | TypeScript | Notes |
|---|---|---|
| `t.bool()` | `boolean` | |
| `t.string()` | `string` | UTF-8 |
| `t.u8()` .. `t.u32()` | `number` | Unsigned integers |
| `t.u64()` .. `t.u256()` | `bigint` | Large unsigned |
| `t.i8()` .. `t.i32()` | `number` | Signed integers |
| `t.i64()` .. `t.i256()` | `bigint` | Large signed |
| `t.f32()`, `t.f64()` | `number` | Floats |
| `t.identity()` | `Identity` | Auth identity (unique per user) |
| `t.connectionId()` | `ConnectionId` | Client connection ref |
| `t.timestamp()` | `Timestamp` | Microseconds since epoch |
| `t.timeDuration()` | `TimeDuration` | Relative duration |
| `t.scheduleAt()` | `ScheduleAt` | For scheduled reducers |

### Structured Types

```typescript
t.object('Coords', { x: t.f64(), y: t.f64() })  // named object
t.enum('Status', { Active: t.unit(), Banned: t.string() })  // tagged union
t.array(t.u8())       // array
t.option(t.string())   // nullable (same as .optional())
t.unit()               // void return
```

### Column Constraints

| Constraint | Syntax | Effect |
|---|---|---|
| `primaryKey()` | `t.u32().primaryKey()` | Unique row ID. Enables `.find()`, `.update()`, `.delete()` |
| `unique()` | `t.string().unique()` | No duplicates. Enables `.find()`, `.delete()` |
| `autoInc()` | `t.u64().primaryKey().autoInc()` | Auto-generates values. Insert with `0` or `0n` |
| `index('btree')` | `t.string().index('btree')` | Fast lookups. Enables `.filter()` |
| `optional()` | `t.string().optional()` | Nullable column |

---

## DB Operations

All operations work in **reducers** (directly on `ctx.db`) and **procedures** (inside `ctx.withTx()`).

```typescript
// INSERT
ctx.db.users.insert({ identity: ctx.sender, name: 'Alice', email: 'a@b.com', score: 0 });

// FIND by primary key or unique column
const user = ctx.db.users.identity.find(ctx.sender);
const byEmail = ctx.db.users.email.find('a@b.com');

// FILTER by indexed column
for (const u of ctx.db.users.score.filter(100)) { /* ... */ }

// UPDATE (primary key accessor only)
ctx.db.users.identity.update({ ...user, name: 'Bob' });

// DELETE
ctx.db.users.identity.delete(ctx.sender);

// DELETE + RE-INSERT (for tables without .update())
ctx.db.users.delete(user);
ctx.db.users.insert({ ...user, name: 'Bob' });

// ITERATE all rows
for (const u of ctx.db.users.iter()) { /* ... */ }

// COUNT
const total = ctx.db.users.count();
```

---

## Reducers

Fire-and-forget mutations. Run atomically with ACID guarantees. **Cannot** do HTTP or I/O.

```typescript
export const createUser = spacetimedb.reducer(
  { email: t.string() },
  (ctx, { email }) => {
    const existing = ctx.db.users.identity.find(ctx.sender);
    if (existing) {
      ctx.db.users.delete(existing);
      ctx.db.users.insert({ ...existing, email, lastUpdated: new Date().toISOString() });
    } else {
      const now = new Date().toISOString();
      ctx.db.users.insert({
        identity: ctx.sender,
        email,
        credits: 60,
        createdAt: now,
        lastUpdated: now,
      });
    }
  }
);

// No-arg reducer
export const resetAll = spacetimedb.reducer((ctx) => {
  for (const u of ctx.db.users.iter()) {
    ctx.db.users.delete(u);
  }
});
```

---

## Procedures

Return values to the caller. **Can** make HTTP requests. Must use `ctx.withTx()` for DB access.

```typescript
export const getUser = spacetimedb.procedure(
  { refresh: t.string() },      // args (even if unused, need at least one)
  t.string(),                    // return type
  (ctx: ProcedureCtx<typeof spacetimedb.schemaType>, _args) => {
    return ctx.withTx((tx) => {
      const user = tx.db.users.identity.find(ctx.sender);
      if (!user) return JSON.stringify({ error: 'Not found' });
      return JSON.stringify({ email: user.email, credits: user.credits });
    });
  }
);
```

### ctx.withTx() Rules

- Changes **commit** when function returns normally
- Changes **rollback** if function throws
- Function **may be invoked multiple times** (must be idempotent)
- **Cannot** call `ctx.http.fetch` inside a transaction

### HTTP Requests in Procedures

```typescript
export const callExternalApi = spacetimedb.procedure(
  { prompt: t.string() },
  t.string(),
  (ctx: ProcedureCtx<typeof spacetimedb.schemaType>, { prompt }) => {
    // HTTP is synchronous (not async/await)
    const response = ctx.http.fetch('https://api.example.com/data', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer KEY' },
      body: JSON.stringify({ prompt }),
      timeout: TimeDuration.fromMillis(30000),
    });
    const data = JSON.parse(response.text());

    // Save result in DB (separate transaction)
    ctx.withTx((tx) => {
      tx.db.results.insert({ id: 0n, text: data.result, createdAt: new Date().toISOString() });
    });

    return data.result;
  }
);
```

**Note:** `ctx.http.fetch` is synchronous — no `await`. Returns immediately with status and body.

---

## Lifecycle Hooks

```typescript
// Runs once on first publish (seed defaults)
export const init = spacetimedb.init((ctx) => {
  ctx.db.appConfig.insert({ key: 'version', value: '1.0.0' });
});

// Client connects — auto-create user
export const onConnect = spacetimedb.clientConnected((ctx) => {
  const existing = ctx.db.users.identity.find(ctx.sender);
  if (!existing) {
    ctx.db.users.insert({ identity: ctx.sender, credits: 60, createdAt: new Date().toISOString() });
  }
});

// Client disconnects
export const onDisconnect = spacetimedb.clientDisconnected((_ctx) => {
  // cleanup if needed
});
```

Throw in `clientConnected` to reject and disconnect:

```typescript
throw new SenderError('You are banned');
```

---

## Error Handling

```typescript
import { SenderError } from 'spacetimedb/server';

// Expected errors (invalid input, business logic) — reported to caller
throw new SenderError('Insufficient credits');
throw new SenderError('User not found');

// Unexpected errors (bugs) — logged to dashboard
throw new Error('Unexpected null data');
```

Both types cause full transaction rollback.

---

## Scheduled Reducers

```typescript
const reminders = table(
  { scheduled: (): any => sendReminder },
  {
    id: t.u64().primaryKey().autoInc(),
    message: t.string(),
    scheduledAt: t.scheduleAt(),
  }
);

export const sendReminder = spacetimedb.reducer(
  { arg: reminders.rowType },
  (ctx, { arg }) => {
    console.log(`Reminder: ${arg.message}`);
  }
);

// Queue a one-time job
ctx.db.reminders.insert({
  id: 0n,
  message: 'Check in',
  scheduledAt: ScheduleAt.time(timestamp),
});

// Queue a repeating job (every 60000ms)
ctx.db.reminders.insert({
  id: 0n,
  message: 'Heartbeat',
  scheduledAt: ScheduleAt.interval(60000),
});

// Cancel by deleting the row
```

---

## Context Objects

| Context | Available In | DB Access | HTTP | Sender |
|---|---|---|---|---|
| `ReducerCtx` | Reducers, lifecycle hooks | `ctx.db` (read-write) | No | `ctx.sender` |
| `ProcedureCtx` | Procedures | Via `ctx.withTx()` | `ctx.http.fetch()` | `ctx.sender` |
| `TransactionCtx` | Inside `withTx()` callback | `tx.db` (read-write) | No | N/A |

---

## CLI Commands

```bash
# Project setup
spacetime init --lang typescript my-module

# Build
spacetime build

# Publish to cloud
spacetime publish

# Publish to local
spacetime publish --server local

# Publish with data reset (schema-breaking changes)
spacetime publish --delete-data

# Call a reducer
spacetime call <db> <reducer> -- '"arg1"' '"arg2"'

# Run SQL queries
spacetime sql <db> "SELECT * FROM users"
spacetime sql <db> --interactive

# View logs
spacetime logs <db>
spacetime logs <db> --follow --num-lines 100

# Generate client bindings
spacetime generate <db> --lang typescript --out-dir ./client

# Database info
spacetime describe <db> --json

# Dev mode (auto-rebuild + publish on file changes)
spacetime dev

# Server management
spacetime server add <name> <url>
spacetime server set-default <name>
spacetime server list

# Auth
spacetime login
```

### CLI Call Syntax

Arguments are passed as **separate quoted strings** after `--`:

```bash
# Two string args
spacetime call mydb setConfig -- '"app_version"' '"2.0.0"'

# Single string arg
spacetime call mydb getConfig -- '"app_version"'

# Empty/placeholder arg
spacetime call mydb getUser -- '"refresh"'
```

---

## HTTP API

### Call a Reducer/Procedure

```
POST /v1/database/{name}/call/{reducer_name}
Authorization: Bearer <token>
Content-Type: application/json

["arg1", "arg2"]
```

Response for procedures returns the result. Reducers return 200 on success.

### Run SQL

```
POST /v1/database/{name}/sql
Authorization: Bearer <token>
Content-Type: text/plain

SELECT * FROM users WHERE credits > 0
```

### Get Database Info

```
GET /v1/database/{name}
```

### WebSocket Subscribe

```
GET /v1/database/{name}/subscribe
Sec-WebSocket-Protocol: v1.bsatn.spacetimedb
Connection: Upgrade
Upgrade: websocket
```

### Calling from External Clients (e.g. Flutter/Dart)

```dart
final result = await http.post(
  Uri.parse('https://maincloud.spacetimedb.com/v1/database/mydb/call/getConfig'),
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer $token',
  },
  body: jsonEncode(['app_version']),
);
// Response is double-encoded: JSON string inside JSON response
final decoded = jsonDecode(result.body);  // outer
final data = jsonDecode(decoded) as Map<String, dynamic>;  // inner
```

---

## Project Structure

```
my-module/
├── src/
│   └── index.ts          # All tables, reducers, procedures
├── package.json           # spacetimedb dependency
├── tsconfig.json
├── spacetime.json         # { "module-path": ".", "server": "maincloud" }
├── spacetime.local.json   # { "database": "my-db" }  (gitignored)
└── .gitignore
```

### spacetime.json

```json
{ "module-path": ".", "server": "maincloud" }
```

### package.json

```json
{
  "dependencies": { "spacetimedb": "^2.0.2" },
  "devDependencies": { "typescript": "~5.6.2" },
  "scripts": { "build": "spacetime build", "publish": "spacetime publish" }
}
```

---

## Important Gotchas

1. **No global state** — module-level variables are undefined behavior between calls. All state must be in tables.
2. **Procedures return strings** — return `JSON.stringify(...)` and parse on the client. Responses are double-encoded JSON.
3. **Delete + re-insert for updates** — if a table lacks `.update()` on its accessor, delete the old row and insert a new one with spread: `ctx.db.t.delete(old); ctx.db.t.insert({ ...old, field: newVal });`
4. **`ctx.http.fetch` is synchronous** — no `await`, no `async`. Returns immediately.
5. **Cannot fetch HTTP inside `withTx()`** — do HTTP outside, then save results in a separate `withTx()`.
6. **`withTx()` callback may run multiple times** — must be idempotent.
7. **autoInc insert value** — use `0` for `u32`, `0n` for `u64`/bigint types.
8. **CLI arg format** — separate quoted strings after `--`, not a JSON object.

---

## Migration Rules

| Allowed | Requires `--delete-data` |
|---|---|
| Add new tables | Remove tables |
| Add indexes | Change column types |
| Make private tables public | Remove columns |
| Toggle auto-increment | Alter scheduling |
| Add new reducers/procedures | |
