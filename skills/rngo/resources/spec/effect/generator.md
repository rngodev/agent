# Generator

A **generator** defines all inputs that an [effect](/docs/spec/effect) could possibly emit. Consider the following example:

```yaml
type: object
properties:
  email:
    type: function
    expression: username + '@' + domain
    variables:
      username:
        type: string
        pattern: .{2,64}
      domain:
        type: select
        options:
          - generator:
              type: constant
              value: example.com
          - generator:
              type: constant
              value: example.org
  age:
    type: number
    scale: 0
    minimum: 0
    maximum: 120
```

It will endlessly generate values that look like this:

```json
{ "email": "kjandfa@example.com", "age": 16 }
{ "email": "9jsm348vk@example.org", "age": 77 }
{ "email": "111//??@example.org", "age": 58 }
```

## Primitive Types

A generator is represented as a [discriminated union](/docs/spec#discriminated-unions) of primitive types, and some are composites, i.e. they take other generators as parameters:

- [array](/docs/spec/effect/generator/array) - generates an array of values from an `items` generator
- [constant](/docs/spec/effect/generator/constant) - emits a literal value
- [context](/docs/spec/effect/generator/context) - emits a value from the simulation's dynamic context
- [function](/docs/spec/effect/generator/function) - evaluates a CEL expression over named sub-generators
- [merge](/docs/spec/effect/generator/merge) - combines the objects of several sub-generators into one
- [number](/docs/spec/effect/generator/number) - generates decimal or integer values
- [object](/docs/spec/effect/generator/object) - generates an object from named property generators
- [reference](/docs/spec/effect/generator/reference) - samples values emitted by another effect
- [select](/docs/spec/effect/generator/select) - selects one of several sub-generators at random
- [string](/docs/spec/effect/generator/string) - generates a string value

## Custom Types

A spec can also define its own generator types under `generators`, and use them by name like a primitive type. See [Custom Generator](/docs/spec/custom-generator).
