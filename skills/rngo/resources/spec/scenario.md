# Scenario

A **scenario** is a named set of changes to the rest of the spec, applied when [`rngo eval`](/docs/cli/eval) is run with the matching `--scenario` flag. For example:

```yaml
prototypes:
  backfill:
    channel: db
    start: now - years(2)
    end: now
channels:
  db:
    transport:
      type: stream
      command: psql -q $DATABASE_URL
    format:
      type: sql
    hooks:
      truncate:
        phase: setup
        run:
          type: command
          command: ./scripts/truncate.sh
scenarios:
  ci:
    type: merge
    value:
      prototypes:
        backfill:
          start: now - months(2)
      channels:
        db:
          hooks:
            truncate: null
```

When the eval is run like this:

```bash
rngo eval --scenario ci
```

The `backfill` prototype starts two months ago instead of two years ago, and the `db` channel doesn't run its `truncate` hook. Everything else stays as written. Without `--scenario`, scenarios change nothing.

A scenario can also go in its own file, named after it. The `ci` scenario above would be `.rngo/scenarios/ci.yml`:

```yaml
type: merge
value:
  prototypes:
    backfill:
      start: now - months(2)
  channels:
    db:
      hooks:
        truncate: null
```

## Parameters

### `type` — required

How the scenario is applied to the spec. Must be `merge`, which [merges](#merging) `value` into it.

### `value` — required

The changes to make. Must be an object with the same shape as the [spec](/docs/spec#parameters), but every field is optional. It can change anything in the spec except `version` and `scenarios`: the `seed`, the top-level `start` and `end`, [prototypes](/docs/spec/prototype), [effects](/docs/spec/effect), [channels](/docs/spec/channel), [generators](/docs/spec/effect/generator) and [signals](/docs/spec/signal).

It can also add things that the spec doesn't have, such as a channel that's only used in CI.

## Merging

A `merge` scenario's `value` is merged into the spec by these rules:

- **Objects** merge key by key. Anything `value` doesn't mention keeps its value, so an empty object (`{}`) changes nothing.
- **Any other value**, including a list, replaces the original. There is no way to change a single item of a list.
- **`null`** removes a key. For example, `truncate: null` under a channel's `hooks` removes that hook, and `user.create: null` under `effects` removes that effect.
- **An object with a different `type`**, such as a transport or a generator, replaces the original object instead of merging with it.

That last rule means that changing a `type` leaves none of the old type's fields behind. For example, take this channel:

```yaml
channels:
  db:
    transport:
      type: batch
      command: ./scripts/load.sh
      size: 500
```

With this scenario, the transport is just `type: stdout`, with no `command` or `size`:

```yaml
scenarios:
  preview:
    type: merge
    value:
      channels:
        db:
          transport:
            type: stdout
```

The spec with every selected scenario applied is saved as `spec.rewritten.json` in the [eval's directory](/docs/cli/eval#capturing-outputs).

## Applying Several

`--scenario` can be passed more than once, so that independent choices, such as the amount of data and the environment, can each have their own scenario:

```yaml
scenarios:
  small:
    type: merge
    value:
      prototypes:
        backfill:
          start: now - months(2)
  ci:
    type: merge
    value:
      channels:
        db:
          hooks:
            truncate: null
```

CI can then use both, while a local run uses only `small`:

```bash
rngo eval --scenario small --scenario ci
```

Scenarios are applied in the order they're passed, each to the result of the one before. When two change the same field, the last one wins.

Passing the same scenario again has no further effect: it's applied once, at its last position. For example, `--scenario small --scenario ci --scenario small` applies `ci`, then `small`.

The scenarios that were applied are recorded in the [log](/docs/reference/log#metadata-types).

## Errors

Every scenario is checked on every eval, whether or not it's selected. It's an error if:

- its `type` or `value` is missing, or its `type` isn't `merge`
- it has an unknown field, such as a `prototypes` that isn't under `value`
- its `value` sets `version` or `scenarios`
- the spec is missing something required once it's applied, such as an added effect with no `generator`
- it adds a prototype that no effect uses, since that's probably a misspelled name

Each scenario is checked on its own, so it can't depend on another one. A combination is only checked when it's selected, and is an error if the scenarios don't work together, such as one that removes an effect followed by one that changes its `limit`.

Selecting a scenario that the spec doesn't define is also an error.

Fields that are specific to the `type` of a generator, transport, format or signal are only checked when the scenario is selected. To check one without running it:

```bash
rngo eval --dry-run --scenario ci
```
