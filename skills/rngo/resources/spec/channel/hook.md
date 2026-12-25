# Hook

A **hook** runs a shell command during a specific phase of a [channel's](/docs/spec/channel) lifecycle.

```yaml
ready:
  phase: setup
  run:
    type: wait
    command: curl -fsS "$APP_BASE_URL/api/health"
cleanup:
  phase: teardown
  run:
    type: command
    command: node ./scripts/cleanup.js
```

In this example, the channel waits for the `ready` hook before it accepts inputs. And it runs the `cleanup` hook once inputs are finished.

## Parameters

### `phase` — required

When the hook runs. May be either of:

- `setup` - before the channel receives its first input. If one fails, the [proxy](/docs/concepts#proxy) will error out.
- `teardown` - after the channel receives its last input. If one fails, a warning is logged.

During `setup`, if a hook fails, all other `setup` hooks are stopped or cancelled.

`teardown` hooks run before rngo stops the services started during `setup`.

### `run` — required

What the hook does. Must be one of:

- [command](/docs/spec/channel/hook/run/command) - runs a shell command to completion
- [service](/docs/spec/channel/hook/run/service) - starts a long-running command that stays up until the proxy is finished
- [wait](/docs/spec/channel/hook/run/wait) - retries a shell command until it passes

### `needs` — optional

The names of other hooks that must succeed before this one starts.

Some important details:

- a hook starts as soon as every hook it `needs` has succeeded
- independent hooks may run at the same time
- a `teardown` hook can need `setup` hooks, but not the other way around.
- `needs` among channels may not be cyclical
- a `teardown` hook may not run a `service`

## Log

A hook's command's outputs are logged as ambient outputs of the channel. Each hook also writes `hook` metadata records to [the log](/docs/reference/log).

## Examples

### Headless Browser

Start a headless browser's CDP server and wait for it to be available.

```yaml
browser:
  phase: setup
  run:
    type: service
    command: sh ./scripts/headless-browser.sh --port 9222
browser-ready:
  phase: setup
  needs: [browser]
  run:
    type: wait
    command: sh ./scripts/headless-browser.sh --check
```

### Prepare and Cleanup

Truncate the DB before inputs, and remove logs after.

```yaml
truncate-db:
  phase: setup
  run:
    type: command
    command: ./scripts/truncate-db.sh
remove-logs:
  phase: teardown
  run:
    type: command
    command: rm ./logs/*.jsonl
```
