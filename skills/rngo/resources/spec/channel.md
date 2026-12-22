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

Ambient outputs come from `stream` and `batch` transports, and from a channel's [hooks](#hooks). They may come from channels that take inputs, or from read-only channels.

## Fields

### `transport` — required

How the channel delivers inputs: a `type`, such as `exec`, `stream` or `batch`, plus that type's own fields. See the [transport reference](/docs/spec/transport).

### `format` — optional

Defines how it will transform an input prior to sending it to the system. If no format is specified, the input's JSON-encoded data will be sent.

See the [format reference](/docs/spec/format) for the supported types.

### `hooks` — optional

Commands, services and checks that [`rngo eval`](/docs/cli/eval) runs to prepare what the channel talks to before the eval sends it anything, and to clean up afterwards. See [Hooks](#hooks).

## Hooks

A channel's `hooks` define how to prepare it to receive inputs and how to clean up after it's finished. Hooks are not responsible for deploying the system - this should be done via a separate process - but may do any of the following:

- check that the system is ready
- truncate a database
- start an auxiliary service, e.g. a headless browser

`hooks` is a map of named hooks. Here are some examples:

```yaml
channels:
  db:
    transport:
      type: batch
      split: effect
      command: psql -X -v ON_ERROR_STOP=1 "$DATABASE_URL" -c "\copy $RNGO_BATCH_TABLE ($RNGO_BATCH_COLUMNS) FROM pstdin WITH (FORMAT csv)"
    format:
      type: csv
    hooks:
      truncate-db:
        phase: setup
        run:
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
    hooks:
      lightpanda:
        phase: setup
        run:
          type: service
          command: lightpanda serve --host 127.0.0.1 --port 9222
      lightpanda-available:
        phase: setup
        needs: [lightpanda]
        run:
          type: wait
          http: http://127.0.0.1:9222/json/version
      health:
        phase: setup
        run:
          type: wait
          http: ${API_BASE_URL}/api/health
```

Each hook has these fields:

- `phase` — required. `setup` hooks run before the eval sends its first input; `teardown` hooks run once it ends.
- `needs` — optional. The names of the channel's other hooks that must succeed before this one starts. A `teardown` hook can need `setup` hooks, but not the other way around.
- `run` — required. What the hook does: a [`command`](#command), [`service`](#service) or [`wait`](#wait).

A channel's hooks run only when the eval sends inputs to it: when an effect names the channel, or its [prototype](/docs/spec/prototype) does. Channels are set up one at a time, in order of their keys. Within a channel, a hook starts as soon as every hook it `needs` has succeeded, so hooks that don't need each other run at the same time. In the example above, `lightpanda` and `health` start together, and `lightpanda-available` starts once `lightpanda` has. The eval sends its first input only once every `setup` hook has succeeded. A `setup` hook that fails stops the eval, and so does a service that exits during setup.

Once the eval ends, however it ends (finished, failed or stopped with ctrl-c), rngo runs every channel's `teardown` hooks, then stops the services it started, last started first. Teardown runs before the services stop, so its hooks can still use them. A `teardown` hook that fails is logged as a warning, and the rest still run, except those that need it. A `teardown` hook is also skipped if a `setup` hook it needs didn't succeed, so cleanup that depends on a step of setup runs only if that step did.

rngo checks the hooks before running any: a `needs` that names a hook the channel doesn't have, hooks that need each other in a cycle, and a `setup` hook that needs a `teardown` hook are all errors.

Hook commands run in the same shell as [`exec`](/docs/spec/transport/exec), [`stream`](/docs/spec/transport/stream) and [`batch`](/docs/spec/transport/batch) transport commands, so they can use the variables in the local `.env`.

## Runs

A hook's `run` has a `type`, plus that type's fields.

### `command`

Runs a shell `command` to completion. The hook fails if the command exits with a non-zero code.

### `service`

Starts a long-running shell `command`, such as a headless browser or a local API, and keeps it running until the eval ends. The hook succeeds as soon as the command has started; to wait until the service is ready, add a [`wait`](#wait) hook that `needs` it. A service that exits on its own during the eval is logged as an error, and the eval exits with a code of 1 once it ends.

Only `setup` hooks can run a `service`.

### `wait`

Retries a check until it passes, or until its `timeout` runs out. It has exactly one of:

- `http` — a URL that must answer a GET with a 2xx status. `$VAR` and `${VAR}` in it are read from the environment, including the local `.env`.
- `command` — a shell command that must exit with code 0

And optionally:

- `timeout` — how long to keep checking, e.g. `90s` or `2m`. Defaults to `30s`.

## Hooks in Scenarios

Because hooks are named, a [scenario](/docs/spec/scenario) can remove one with `null`, for example where something else has already prepared the system:

```yaml
# .rngo/scenarios/ci.yml
channels:
  db:
    hooks:
      truncate-db: null
```

A scenario can also replace or add a hook, or clear all of a channel's hooks with `hooks: null`. Removing a hook that another hook `needs` is an error, so remove both.

## Hooks in the Log

Each line a hook's command prints is logged as an [output](#output) of its channel, with no `input_id`, and each hook writes a `hook` metadata row naming it, with its start and end times and its exit status, whether its check passed, or that it was skipped. See [the log reference](/docs/reference/log) for the details.
