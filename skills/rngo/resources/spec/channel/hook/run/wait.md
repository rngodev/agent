# wait

Retries a shell `command` until it exits with code 0, or until its `timeout` runs out. The [hook](/docs/spec/channel/hook) fails if the timeout runs out first, and the error shows why the last try failed.

Use it to wait for the subject, or for a [`service`](/docs/spec/channel/hook/run/service) that a hook started, to be ready.

## Parameters

### `command` — required

The command to retry, run in a sub-shell. A try still running when the `timeout` runs out is stopped.

### `timeout` — optional

How many seconds to keep trying. Defaults to `30`.

## Examples

### Health Endpoint

Wait for the app's health check to answer before sending any input.

```yaml
app-ready:
  phase: setup
  run:
    type: wait
    command: curl -fsS "$API_BASE_URL/api/health"
```

### PostgreSQL

Wait until PostgreSQL accepts connections.

```yaml
db-ready:
  phase: setup
  run:
    type: wait
    command: pg_isready -d "$DATABASE_URL"
```

### Slow Start

Give an app that runs migrations on startup longer than the default 30 seconds.

```yaml
app-ready:
  phase: setup
  run:
    type: wait
    command: curl -fsS "$API_BASE_URL/api/health"
    timeout: 120
```
