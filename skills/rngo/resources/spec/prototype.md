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

## Effect Subdirectories

Instead of setting `prototype` in each effect, you can put effect files in a subdirectory of `.rngo/effects/` named after the prototype:

```
.rngo/effects/backfill/user.create.yml
.rngo/effects/backfill/post.create.yml
.rngo/effects/live/user.login.yml
```

Each effect uses its subdirectory's prototype unless it sets its own `prototype`. The subdirectory doesn't change the effect's key: `.rngo/effects/backfill/user.create.yml` is still the effect `user.create`.

- Subdirectories can't be nested; an effect file more than one level deep is an error.
- Effect names must be unique across all subdirectories (and the top level), so two files with the same name are an error.
- A subdirectory named after a prototype the spec doesn't define is reported like any other unknown prototype.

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
