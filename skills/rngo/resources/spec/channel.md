# Channel

**Channels** are how the [proxy](/docs/concepts#proxy) delivers inputs to and captures outputs from the [subject](/docs/concepts#subject).

```yaml
transport:
  type: stream
  command: psql -q $DATABASE_URL
format:
  type: sql
hooks:
  truncate-db:
    phase: setup
    run:
      type: command
      command: ./scripts/truncate-db.sh
```

In this example, the channel first truncates the DB via a `setup` hook and then, for each input, it formats it as SQL and streams it into a `psql` process.

## Parameters

### `transport` — required

The [transport](/docs/spec/channel/transport) used to deliver inputs and capture outputs.

### `format` — optional

The [format](/docs/spec/channel/format) used to transform each input prior to sending it to the [transport](/docs/spec/channel/transport).

If no format is specified, the input's JSON representation will be sent.

### `hooks` — optional

A map of [hooks](/docs/spec/channel/hook) to run before the channel receives its first input, or after it receives its last.

## Output

A channel _may_ produce outputs which will be added to [the log](/docs/reference/log) and may be included in a [signal](/docs/spec/signal).

**Interactive** outputs always include an `input_id` foreign key to the input that caused it. Currently, these will only come from channels with an `exec` transport.

**Ambient** outputs come from `stream` and `batch` transports, and from a channel's [hooks](/docs/spec/channel/hook). They may come from channels that take inputs, or from read-only channels.

## Examples

### Postgres Batches

Upload inputs to Postgres in batches.

```yaml
transport:
  type: batch
  split: effect
  command: psql -X -v ON_ERROR_STOP=1 "$DATABASE_URL" -c "\copy $RNGO_BATCH_TABLE ($RNGO_BATCH_COLUMNS) FROM pstdin WITH (FORMAT csv)"
format:
  type: csv
```

### Headless Browser

Starts a [Lightpanda](https://lightpanda.io) server and waits for it to start, along with the application. Then drives the browser over CDP for each event.

```yaml
browser:
  transport:
    type: exec
  format:
    type: template
    template: |
      node scripts/cdp.mjs <<'RNGO_ACTION'
      {{json data}}
      RNGO_ACTION
  hooks:
    lightpanda:
      phase: setup
      run:
        type: service
        command: lightpanda serve --host 127.0.0.1 --port 9222
    lightpanda-ready:
      phase: setup
      needs: [lightpanda]
      run:
        type: wait
        command: curl -fsS http://127.0.0.1:9222/json/version
    app-ready:
      phase: setup
      run:
        type: wait
        command: curl -fsS "$APP_BASE_URL/api/health"
```
