# Sink

A **sink** is how a [channel](/docs/spec/channel) delivers inputs to the [subject system](/docs/concepts#subject). Every channel has one, under its `sink` field:

```yaml
channels:
  db:
    sink:
      type: stream
      command: psql -q $DATABASE_URL
    format:
      type: sql
```

The channel's [format](/docs/spec/format) renders each input before the sink gets it.

## Primitive Types

A sink is represented as a [discriminated union](/docs/spec#discriminated-unions) of primitive types:

- [exec](/docs/spec/sink/exec) - runs each input as a command in a one-off sub-shell
- [stream](/docs/spec/sink/stream) - sends each input to the stdin of a command in a sub-shell
- [batch](/docs/spec/sink/batch) - appends inputs to files, and runs a command once per file
