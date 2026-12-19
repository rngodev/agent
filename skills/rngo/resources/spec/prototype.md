# Prototype

A **prototype** provides default values for effects. For example:

```yaml
prototypes:
  backfill:
    channel: db
    start: now - years(2)
    end: now
effects:
  user.create:
    prototype: backfill
    trigger: hz(5, hour)
    generator: ...
```

By referencing the `backfill` prototype, the `user.create` effect will use the prototype's `channel`, `start` and `end` attributes.

A [scenario](/docs/spec/scenario) can change a prototype for particular evals, e.g. to shorten a backfill in CI.

## Default

If an effect does not explicitly reference a named prototype, it uses the **default prototype**, which is defined by the `start` and `end` parameters at the [top level of the spec](/docs/spec#parameters).

## Parameters

### `channel` — optional

The key of the channel to which member effects will send inputs, by default.

An effect may override its prototype's channel. If neither specifies a channel, the inputs are logged but not sent anywhere.

### `start` — optional

When each member effect starts, by default.

May be expressed as either an [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) string, or a [time expression](/docs/reference/expressions#time).

An effect may override its prototype's start.

### `end` — optional

When each member effect ends, by default.

May be expressed as either an [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) string, or a [time expression](/docs/reference/expressions#time).

An effect may override its prototype's end.

### `limit` — optional

The maximum number of inputs each member effect emits, by default. Must be a positive integer.

An effect may override its prototype's limit.
