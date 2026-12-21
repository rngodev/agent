# Channel

**Channels** are how the [proxy](/docs/concepts#proxy) sends inputs to and receives outputs from interfaces in the [subject system](/docs/concepts#subject). For example:

```yaml
channels:
  db:
    transport:
      type: stream
      command: psql -q $DATABASE_URL
    format:
      type: sql
  api:
    transport:
      type: exec
    format:
      type: template
      template: curl -sS -X {{data.method}} $API_BASE_URL{{{data.path}}}
  log:
    transport:
      type: stream
      command: tail -F logs/app.log
```

## Output

A channel _may_ produce outputs, which could be either:

- **interactive**, or explicitly caused by one input, e.g. a response to an HTTP request
- **ambient**, or having ambiguous causality, e.g. an application log line

In either case, every output is added to the log and may be included in a [signal](/docs/spec/signal).

Interactive outputs always include an `input_id` foreign key to the input that caused it. Currently, these will only come from channels with an `exec` transport.

Ambient outputs come from `stream` and `batch` transports, and from a channel's [setup](#setup). They may come from channels that take inputs, or from read-only channels.

## Fields

### `transport` — required

How the channel delivers inputs: a `type`, such as `exec`, `stream` or `batch`, plus that type's own fields. See the [transport reference](/docs/spec/transport).

### `format` — optional

Defines how it will transform an input prior to sending it to the system. If no format is specified, the input's JSON-encoded data will be sent.

See the [format reference](/docs/spec/format) for the supported types.

### `services`, `before`, `ready` and `after` — optional

Commands that [`rngo eval`](/docs/cli/eval) runs to prepare what the channel talks to before the eval sends it anything, and to clean up afterwards. See [Setup](#setup).

### `scenarios` — optional

Named overrides of the channel's fields, applied when `rngo eval` runs with the matching `--scenario`, like a [prototype's scenarios](/docs/spec/prototype). See [Scenarios](#scenarios).

## Setup

A channel's setup prepares the system it talks to, so `rngo eval` can be the whole command, with no wrapper script around it. It assumes the system itself (an app and its database, say) is already running; setup does the per-eval preparation, such as clearing a database or starting a headless browser. For example:

```yaml
channels:
  db:
    transport:
      type: batch
      split: effect
      command: psql -X -v ON_ERROR_STOP=1 "$DATABASE_URL" -c "\copy $RNGO_BATCH_TABLE ($RNGO_BATCH_COLUMNS) FROM pstdin WITH (FORMAT csv)"
    format:
      type: csv
    before:
      - psql -X -q -v ON_ERROR_STOP=1 "$DATABASE_URL" -c 'TRUNCATE posts, authors RESTART IDENTITY CASCADE'
  browser:
    transport:
      type: exec
    format:
      type: template
      template: |
        node scripts/browse.mjs <<'RNGO_ACTION'
        {{json data}}
        RNGO_ACTION
    services:
      lightpanda:
        command: lightpanda serve --host 127.0.0.1 --port 9222
        ready:
          http: http://127.0.0.1:9222/json/version
    ready:
      http: ${API_BASE_URL}/api/health
```

A channel's setup runs only when the eval sends inputs to it: when an effect names the channel, or its [prototype](/docs/spec/prototype) does. Channels are set up one at a time, in order of their keys, and each runs in this order:

1. its `services` start, each waited on until its `ready` check passes
2. its `before` steps run, in order, each to completion
3. its `ready` check must pass

Only then does the eval send its first input. Once the eval ends, however it ends (finished, failed or stopped with ctrl-c), rngo stops the services it started, last started first, then runs every channel's `after` steps.

Setup commands run in the same shell as [`exec`](/docs/spec/transport/exec), [`stream`](/docs/spec/transport/stream) and [`batch`](/docs/spec/transport/batch) transport commands, so they can use the variables in the local `.env`.

### `services` — optional

Long-running processes, by name, that rngo starts before the `before` steps and keeps running for the whole eval. Each has:

- `command` — the shell command that runs it
- `ready` — a [readiness check](#readiness-checks) that must pass before the service counts as started

A service that exits, or whose check doesn't pass in time, before it's ready stops the eval before any input is sent. A service that exits during the eval is reported as soon as the eval notices, and the eval carries on, but `rngo eval` exits with a code of 1 once it's done.

### `before` — optional

Shell commands run in order, each to completion, once the services are ready. One that exits non-zero stops the eval before any input is sent, and its last lines of output are printed. The `after` steps still run.

### `ready` — optional

A [readiness check](#readiness-checks) that must pass after the `before` steps. It needn't belong to a service: the `browser` channel above waits for an app that was started outside of rngo.

### `after` — optional

Shell commands run in order once the eval ends, however it ends. One that exits non-zero is reported as a warning, but doesn't change the exit code of `rngo eval`.

## Readiness Checks

A readiness check is retried until it passes, or until its `timeout` runs out. It has exactly one of:

- `http` — a URL that must answer a GET with a 2xx status. `$VAR` and `${VAR}` in it are read from the environment, including the local `.env`.
- `command` — a shell command that must exit with code 0

And optionally:

- `timeout` — how long to keep checking, e.g. `90s` or `2m`. Defaults to `30s`.

## Scenarios

A channel's `scenarios` override its fields when `rngo eval` runs with that `--scenario`. Each field a scenario sets replaces the channel's, and the rest stay as written. That can remove setup where something else has already prepared the system, by clearing `services` or `before` (`{}`, `[]`) or a `ready` check (`null`):

```yaml
channels:
  db:
    transport:
      type: batch
      # ...
    before:
      - pnpm -s db:truncate
    scenarios:
      ci:
        before: []
```

A scenario can also swap the `transport` or `format`. A scenario that a channel doesn't name leaves the channel as it is.

## Setup in the Log

Each line a setup command prints is logged as an [output](#output) of its channel, with no `input_id`, and each command writes a `setup` metadata row with its start and end times and exit status. See [the log reference](/docs/reference/log) for the details.
