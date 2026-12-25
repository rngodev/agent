# service

Starts a long-running shell `command`, such as a headless browser or a local API, and keeps it running until the eval ends. Only `setup` [hooks](/docs/spec/channel/hook) can run a `service`.

The hook succeeds as soon as the command has started, not once the service is ready. To wait until it's ready, add a [`wait`](/docs/spec/channel/hook/run/wait) hook that `needs` it.

Once the eval ends, rngo runs the `teardown` hooks, then stops the services, last started first. A service that exits on its own before then is logged as an `error` output, and the eval exits with a code of 1 once it ends. If it exits during setup, setup stops right away, and the error names the service.

Each line it prints is recorded as an ambient [output](/docs/spec/channel#output) of the channel: stdout at `info`, stderr at `warning`.

## Parameters

### `command` — required

The command to run in a sub-shell. rngo stops the command along with any processes it started.

## Examples

### Headless Browser

Start [Lightpanda](https://lightpanda.io) for a channel that drives a browser, and wait until it answers.

```yaml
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
```

### Mock API

Serve a mock of a third-party API from its OpenAPI document, with [Prism](https://stoplight.io/open-source/prism).

```yaml
payments-mock:
  phase: setup
  run:
    type: service
    command: npx prism mock openapi/payments.yaml --port 4010
payments-mock-ready:
  phase: setup
  needs: [payments-mock]
  run:
    type: wait
    command: curl -s -o /dev/null http://127.0.0.1:4010/
```

The mock only serves the paths in its document, so this check passes on any response rather than requiring a 2xx.

### Webhook Forwarding

Forward Stripe's test-mode webhooks to the app while the eval runs.

```yaml
stripe-webhooks:
  phase: setup
  run:
    type: service
    command: stripe listen --forward-to localhost:5173/api/webhooks/stripe
```
