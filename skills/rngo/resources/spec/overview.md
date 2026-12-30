# Spec

A **spec** describes the behavior of a system via a [simulation](/docs/concepts#simulation) and an [audit](/docs/concepts#audit). The simulation models realistic usage of the system while the audit sets expectations for observed behavior.

There are two ways of representing a spec:

1. via a [Rust DSL](https://crates.io/crates/rngo)
2. as a JSON (or YAML) object

This reference will focus on the JSON / YAML representation.

## Structure

Every part of a spec has a place in this tree, and a page of its own. `<name>` is a key you choose; a `|` separates the types a [discriminated union](#discriminated-unions) can take.

```tree
spec
├─ version, key, seed, start, end   [Parameters](#parameters)
├─ scenarios.<name>                 [Scenario](/docs/spec/scenario)
├─ prototypes.<name>                [Prototype](/docs/spec/prototype)
├─ effects.<name>                   [Effect](/docs/spec/effect)
│  └─ generator                     [Generator](/docs/spec/effect/generator): [array](/docs/spec/effect/generator/array) | [constant](/docs/spec/effect/generator/constant) | [context](/docs/spec/effect/generator/context) |
│                                              [function](/docs/spec/effect/generator/function) | [merge](/docs/spec/effect/generator/merge) | [number](/docs/spec/effect/generator/number) |
│                                              [object](/docs/spec/effect/generator/object) | [reference](/docs/spec/effect/generator/reference) | [select](/docs/spec/effect/generator/select) |
│                                              [string](/docs/spec/effect/generator/string)
├─ generators.<name>                [Custom Generator](/docs/spec/custom-generator)
├─ channels.<name>                  [Channel](/docs/spec/channel)
│  ├─ transport                     [Transport](/docs/spec/channel/transport): [exec](/docs/spec/channel/transport/exec) | [stream](/docs/spec/channel/transport/stream) | [batch](/docs/spec/channel/transport/batch)
│  ├─ format                        [Format](/docs/spec/channel/format): [csv](/docs/spec/channel/format/csv) | [sql](/docs/spec/channel/format/sql) | [template](/docs/spec/channel/format/template)
│  └─ hooks.<name>                  [Hook](/docs/spec/channel/hook)
│     └─ run                        [Run](/docs/spec/channel/hook/run): [command](/docs/spec/channel/hook/run/command) | [service](/docs/spec/channel/hook/run/service) | [wait](/docs/spec/channel/hook/run/wait)
└─ signals.<name>                   [Signal](/docs/spec/signal): [sql](/docs/spec/signal/sql)
```

A generator can contain other generators (an `object`'s `properties`, an `array`'s `items`, and so on), so that branch nests as deep as the data does.

## Example

```yaml
version: 1
key: my-service
seed: 41
start: now - years(5)
end: now + minutes(3)
channels:
  sqlite:
    transport:
      type: stream
      command: sqlite3 db.sqlite
    format:
      type: sql
effects:
  user.create:
    channel: sqlite
    metadata:
      table: USER
    generator:
      type: object
      properties:
        id:
          type: number
          minimum: 1
          scale: 0
          step: 1
        name:
          type: string
          pattern: .{0,36}
signals:
  no-errors:
    type: sql
    query: >
      select count(*) from outputs
      where level = 'error';
    expect: result == 0
```

The `signals` parameter configures the audit, while the other parameters configure the simulation.

The [`rngo eval`](/docs/cli/eval) CLI command evaluates whether a spec hold for a given deployment of a system by running the simulation against the system, logging all data and then auditing the log.

## Discriminated Unions

Several component types within a spec are represented as [discriminated unions](https://en.wikipedia.org/wiki/Tagged_union). This means that the component takes a `type` parameter, whose value is an enum that determines the schema of the other parameters.

The spec component types that are represented as discriminated unions are:

- [generator](/docs/spec/effect/generator)
- [transport](/docs/spec/channel/transport)
- [format](/docs/spec/channel/format)
- a hook's [run](/docs/spec/channel/hook/run)
- [signal](/docs/spec/signal)

You can see in the example above that each of these component types have a `type` parameter. In fact, the effect has a generator of type `object`, which has nested generators of types `number` and `string` - each has a different parameter schema.

## Parameters

### `version` — optional

The spec format version. Currently the only version is `1`, which is also the default.

`rngo` reports an error when a spec declares a format version that it doesn't support.

### `key` — optional

A unique, meaningful identifier and namespace for the spec.

`rngo init` will set this to the name of the project's directory by default.

### `seed` — optional

Makes the simulation's random number generator deterministic.

Must be a positive integer, and defaults to `1`.

Changing `seed` lets you get a fresh set of data for an otherwise identical simulation. You can do this on the fly in the CLI using [`rngo eval --seed`](/docs/cli/eval#flags).

### `prototypes` — optional

Shared attributes among effects.

Must be an object of named prototypes. See the [prototype reference](/docs/spec/prototype) for how to define one.

### `start` — optional

The default effect start time.

May be any time past or future, but must come before `end`. Defaults to `now - days(30)`.

May be a date, a date and time, or an expression. See [start and end](/docs/reference/expressions#start-and-end) for the accepted forms.

### `end` — optional

The default effect end time.

May be any time past or future, but must come after `start`. Defaults to `now`.

May be a date, a date and time, or an expression. See [start and end](/docs/reference/expressions#start-and-end) for the accepted forms.

### `channels` — optional

How to send inputs to and receive outputs from the system during the simulation

Must be an object of named channels. See the [channel reference](/docs/spec/channel) for how to define one.

### `effects` — required

How to generate inputs during the simulation.

Must be an object of named effects. See the [effect reference](/docs/spec/effect) for how to define one.

### `signals` — optional

What patterns to look for in the log during the audit.

Must be an object of named signals. See the [signal reference](/docs/spec/signal) for how to define one.

### `generators` — optional

Custom generator types that may be used within an effect.

Must be an object of named custom generator type. See the [custom generator types reference](/docs/spec/custom-generator) for how to define one.

### `scenarios` — optional

Named changes to the rest of the spec, applied by [`rngo eval --scenario`](/docs/cli/eval#scenario).

Must be an object of named scenarios. See the [scenario reference](/docs/spec/scenario) for how to define one.
