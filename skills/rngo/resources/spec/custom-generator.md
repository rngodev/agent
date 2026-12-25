# Custom Generator

Ultimately, an [effect's](/docs/spec/effect) generator must be a composition of [primitive generator types](/docs/spec/effect/generator#primitive-types), but a spec may define custom generator types under the `generators` field that can be shared _across_ effects.

Here's how you'd define and use a custom `uuid` generator type:

```yaml
generators:
  uuid:
    generator:
      type: string
      pattern: "[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}"
effects:
  users.create:
    generator:
      type: object
      properties:
        id:
          type: uuid
        name:
          type: string
          pattern: "[A-Za-z ]{5,20}"
  posts.create:
    generator:
      type: object
      properties:
        id:
          type: uuid
        authorId:
          type: reference
          effect: users.create
```

This is effectively identical to the following spec, where the `uuid` generator has been inserted into the `id` properties:

```yaml
effects:
  users.create:
    generator:
      type: object
      properties:
        id:
          type: string
          pattern: "[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}"
        name:
          type: string
          pattern: "[A-Za-z ]{5,20}"
  posts.create:
    generator:
      type: object
      properties:
        id:
          type: string
          pattern: "[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}"
        authorId:
          type: reference
          effect: users.create
```

The only thing you need to define a custom generator type is a `generator` field, which defines the literal generator spec.
