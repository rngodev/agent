# reference

Samples values from the log for the specified [effect](/docs/spec/effect).

## Parameters

### `effect` — required

The key of the effect whose emitted values should be sampled.

### `cursor` — optional

How successive values are emitted - could be either of:

- `random` - any value from the effect could be pulled at any time - this is the default
- `unique` - values are sampled randomly, but are never repeated

### `output` — optional

Also return what the system under test answered when the sampled input was sent: a session token from a sign-in, the ID the server gave a new record. With `output`, the reference samples only inputs that have an output it can read, and returns `{ input, output }`: `input` is the sampled input's data, and `output` is its output. Both come from the same sample, so they always belong together.

`output` is an object with two optional fields:

- `select` - which of the input's outputs to return: `first`, `last` (the default), or `all`, a list in the order they were logged
- `parse` - how to read each output: `json` parses it, so its fields can be read; without `parse`, an output is text

`output: {}` returns the input's last output as text.

Only outputs tied to the input count, and never `error`-level ones. An [`exec`](/docs/spec/channel/exec) channel logs each line its command prints as its own output, so a command whose output is read as JSON should print it on one line. With `parse: json`, an output that isn't JSON is passed over, and the log notes it as [`unparsed_output`](/docs/reference/log#schema) metadata.

While no input has such an output yet, the reference skips, as it does when its effect has no inputs. Under `rngo eval --stdout` no command runs, so there are no outputs and such inputs are always skipped. A spec is rejected when an `output` reference names an effect with no channel, or one on a `stdout`, `stream` or `batch` channel, which never tie outputs to inputs.

Adding `output` to a reference changes its value: a field read as `user.name` without it is `user.input.name` with it.

Because outputs come from the system under test, an eval using `output` isn't fully determined by its seed.

## Logged Samples

Each input a reference samples is recorded in the log's [`input_references`](/docs/reference/log#joining-references) table, so [signals](/docs/spec/signal) can join an input to the inputs it was built from. A reference that samples more than once for one input, such as an `array`'s `items`, gets a row per sample.

Each row names its reference by the reference's place in the effect's `generator`: the spec fields that lead to it, joined with `.`. A `take` variable of a [function](/docs/spec/effect/generator/function) is `variables.take`, and an `array` property's items are `properties.takes.items`. Inside a [custom generator type](/docs/spec/custom-generator), the name counts from where the type is used (`properties.author.properties.id`), so each use has its own name. A reference that is the effect's whole generator is the empty string. The name stays the same across evals of an unchanged spec.

## Examples

### Random Sample

```yaml
type: reference
effect: "users.create"
```

### Unique Sample

```yaml
type: reference
effect: "account.post"
cursor: unique
```

### Reusing a Sign-In

A `sign-in` effect whose command prints `{"session": "..."}` for the user it signs in, and a logged-in action that acts as one of those users with that user's session, without signing in again:

```yaml
type: function
expression: >-
  {'user': sign_in.input.user_id, 'session': sign_in.output.session}
variables:
  sign_in:
    type: reference
    effect: sign-in
    output:
      parse: json
```
