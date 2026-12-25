# command

Runs a shell `command` to completion. The [hook](/docs/spec/channel/hook) fails if the command exits with a non-zero code, and its last lines of stderr are shown with the error.

Like [transport](/docs/spec/channel/transport) commands, the `command` can take advantage of shell features and reference environment variables in the local `.env`.

Each line it prints is recorded as an ambient [output](/docs/spec/channel#output) of the channel: stdout at `info`, stderr at `warning`.

## Parameters

### `command` — required

The command to run in a sub-shell.

## Examples

### Truncate PostgreSQL

Empty the tables a backfill loads, so every eval starts from the same state.

```yaml
truncate-db:
  phase: setup
  run:
    type: command
    command: psql -X -q -v ON_ERROR_STOP=1 "$DATABASE_URL" -c 'TRUNCATE posts, authors RESTART IDENTITY CASCADE'
```

`ON_ERROR_STOP=1` makes `psql` exit non-zero when the statement fails, so the hook does too.

### Reset SQLite

Recreate a SQLite database from its schema.

```yaml
reset-db:
  phase: setup
  run:
    type: command
    command: rm -f db.sqlite && sqlite3 db.sqlite < schema.sql
```

### Project Script

Reuse a script the project already has. Prefer this over rewriting its logic in the spec.

```yaml
truncate-db:
  phase: setup
  run:
    type: command
    command: pnpm -s db:truncate
```

### Clean Up

Remove files the eval left behind, once it ends.

```yaml
clean-uploads:
  phase: teardown
  run:
    type: command
    command: rm -rf tmp/uploads
```
