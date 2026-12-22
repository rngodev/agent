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

### `setup` and `teardown` — optional

Steps that [`rngo eval`](/docs/cli/eval) runs to prepare what the channel talks to before the eval sends it anything, and to clean up afterwards. See [Setup](#setup).

## Setup

A channel's `setup` defines how to prepare it to receive inputs, and its `teardown` how to clean up after it's finished. Setup is not responsible for deploying the system - this should be done via a separate process - but may do any of the following:

- check that the system is ready
- truncate a database
- start an auxiliary service, e.g. a headless browser

Each is a map of named steps, run one at a time in the order they're written. Here are some examples:

```yaml
channels:
  db:
    transport:
      type: batch
      split: effect
      command: psql -X -v ON_ERROR_STOP=1 "$DATABASE_URL" -c "\copy $RNGO_BATCH_TABLE ($RNGO_BATCH_COLUMNS) FROM pstdin WITH (FORMAT csv)"
    format:
      type: csv
    setup:
      truncate-db:
        type: command
        command: psql -X -q -v ON_ERROR_STOP=1 "$DATABASE_URL" -c 'TRUNCATE posts, authors RESTART IDENTITY CASCADE'
  browser:
    transport:
      type: exec
    format:
      type: template
      template: |
        node scripts/browse.mjs <<'RNGO_ACTION'
        {{json data}}
        RNGO_ACTION
    setup:
      lightpanda:
        type: service
        command: lightpanda serve --host 127.0.0.1 --port 9222
      lightpanda-available:
        type: wait
        http: http://127.0.0.1:9222/json/version
      health:
        type: wait
        http: ${API_BASE_URL}/api/health
```

A channel's setup runs only when the eval sends inputs to it: when an effect names the channel, or its [prototype](/docs/spec/prototype) does. Channels are set up one at a time, in order of their keys. Each step must finish before the next one starts, and the eval sends its first input only once every step has passed. A step that fails stops the eval, and so does a service that exits while a later setup step is running.

Once the eval ends, however it ends (finished, failed or stopped with ctrl-c), rngo runs every channel's `teardown` steps, then stops the services it started, last started first. Teardown runs before the services stop, so its steps can still use them. A teardown step that fails is logged as a warning, and the rest still run.

Setup commands run in the same shell as [`exec`](/docs/spec/transport/exec), [`stream`](/docs/spec/transport/stream) and [`batch`](/docs/spec/transport/batch) transport commands, so they can use the variables in the local `.env`.

## Steps

Each step has a `type`, plus that type's fields.

### `command`

Runs a shell `command` to completion. The step fails if the command exits with a non-zero code.

### `service`

Starts a long-running shell `command`, such as a headless browser or a local API, and keeps it running until the eval ends. The next step starts right away; to wait until the service is ready, add a [`wait`](#wait) step after it. A service that exits on its own during the eval is logged as an error, and the eval exits with a code of 1 once it ends.

`teardown` doesn't take `service` steps.

### `wait`

Retries a check until it passes, or until its `timeout` runs out. It has exactly one of:

- `http` — a URL that must answer a GET with a 2xx status. `$VAR` and `${VAR}` in it are read from the environment, including the local `.env`.
- `command` — a shell command that must exit with code 0

And optionally:

- `timeout` — how long to keep checking, e.g. `90s` or `2m`. Defaults to `30s`.

## Setup in Scenarios

Because steps are named, a [scenario](/docs/spec/scenario) can remove one with `null`, for example where something else has already prepared the system:

```yaml
# .rngo/scenarios/ci.yml
channels:
  db:
    setup:
      truncate-db: null
```

A scenario can also replace or add a step, or clear all of a channel's setup with `setup: null`.

## Setup in the Log

Each line a setup or teardown command prints is logged as an [output](#output) of its channel, with no `input_id`, and each step writes a `setup` metadata row naming it, with its start and end times and its exit status or whether its check passed. See [the log reference](/docs/reference/log) for the details.
