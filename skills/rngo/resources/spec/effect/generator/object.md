# object

Randomly generates an object based upon the provided `properties` keyword.

## Parameters

### `properties` — required

An object that maps object property names to [generator](/docs/spec/effect/generator) definitions.

## Examples

### Person

```yaml
type: object
properties:
  name:
    type: string
    pattern: "[A-Za-z ]{5,20}"
  age:
    type: number
```
