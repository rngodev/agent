# Run

A hook's **run** is what the [hook](/docs/spec/channel/hook) does. It sits under the hook's `run` field:

```yaml
channels:
  db:
    transport:
      type: stream
      command: psql -q $DATABASE_URL
    hooks:
      truncate:
        phase: setup
        run:
          type: command
          command: psql $DATABASE_URL -c 'TRUNCATE users CASCADE'
```

## Primitive Types

A run is represented as a [discriminated union](/docs/spec#discriminated-unions) of primitive types. Commands run in the same shell as [transport](/docs/spec/channel/transport) commands, so they can use the variables in the local `.env`.

- [command](/docs/spec/channel/hook/run/command) - runs a shell command to completion
- [service](/docs/spec/channel/hook/run/service) - starts a long-running command that stays up until the eval ends
- [wait](/docs/spec/channel/hook/run/wait) - retries a shell command until it passes
