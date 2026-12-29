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

Return the [interactive output](/docs/spec/channel#output) from when the sampled input was sent to the subject. `output` is an object with two optional fields:

- `select` - which of the input's outputs to return: `first`, `last` (the default), or `all`, a list in the order they were logged
- `parse` - `json` is the only supported value and causes the output to be parsed as JSON - if not specified, the raw output is returned as a string

When `output` is specified, the sampled value becomes an object with `input` and `output` fields. So, you would write something like `user.input.name` instead of `user.name`.

Error-level outputs are never returned, and an input to an [`exec`](/docs/spec/channel/transport/exec) channel that failed will not be sampled. If no input has a valid output yet, the generated value will be skipped.

`output` may not be set on a reference to an effect that has no channel, or has a `stdout`, `stream` or `batch` channel, which do not produce interactive outputs. So, you cannot run `rngo eval --stdout` on a spec with output references.

With `parse: json`, an output that cannot be parsed is passed over, and the log notes it as [`unparsed_output`](/docs/reference/log#schema) metadata.

Note that because outputs come from the subject, an eval using `output` isn't fully determined by its seed.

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
