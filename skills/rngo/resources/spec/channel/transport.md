# Transport

A **transport** is how a [channel](/docs/spec/channel) delivers inputs to the [subject system](/docs/concepts#subject). Every channel has one, under its `transport` field:

```yaml
channels:
  db:
    transport:
      type: stream
      command: psql -q $DATABASE_URL
    format:
      type: sql
```

The channel's [format](/docs/spec/channel/format) renders each input before the transport gets it.

## Primitive Types

A transport is represented as a [discriminated union](/docs/spec#discriminated-unions) of primitive types:

- [exec](/docs/spec/channel/transport/exec) - runs each input as a command in a one-off sub-shell
- [stream](/docs/spec/channel/transport/stream) - sends each input to the stdin of a command in a sub-shell
- [batch](/docs/spec/channel/transport/batch) - appends inputs to files, and runs a command once per file
