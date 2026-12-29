# merge

Combines the objects produced by a list of sub-generators into a single object. Its main use is sharing a set of fields across effects: define them once as a [custom generator](/docs/spec/custom-generator), then merge it into each effect's own fields.

## Parameters

### `generators` — required

A non-empty array of [generators](/docs/spec/effect/generator), each of which must produce an object.

## Behavior

- When two sub-generators produce the same field, the later one wins, so an effect can override a shared field.
- The merge is shallow: a field whose value is an object replaces the earlier one as a whole.
- Like any object, the merged one's fields are in alphabetical order, which is the column order for the [csv](/docs/spec/channel/format/csv) format.
- If any sub-generator skips, the input is skipped, as with an [object](/docs/spec/effect/generator/object) property that skips.
- If a sub-generator produces anything other than an object, including `null`, an error is recorded and the input is skipped.

## Examples

### Shared Table Fields

Every table has the same `id` and timestamps, so a `row` custom generator defines them once, and each effect merges them with its own fields:

```yaml
generators:
  row:
    generator:
      type: object
      properties:
        id:
          type: string
          pattern: "[a-zA-Z0-9]{32}"
        created_at:
          type: context
          path: [clock, now]
        updated_at:
          type: context
          path: [clock, now]
effects:
  posts.create:
    generator:
      type: merge
      generators:
        - type: row
        - type: object
          properties:
            title:
              type: string
              pattern: "[A-Za-z ]{10,50}"
```

Each `posts.create` input has `created_at`, `id`, `title` and `updated_at` fields.

### Overriding a Shared Field

Later sub-generators win, so an effect whose rows are never updated can override `updated_at`:

```yaml
type: merge
generators:
  - type: row
  - type: object
    properties:
      updated_at:
        type: constant
        value: null
```
