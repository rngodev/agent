# Effect

An **effect** generates inputs to a [channel](/docs/spec/channel). For example, the following effect generates user creation input roughly once per hour:

```yaml
trigger: hz(1, hour)
channel: db
metadata:
  table: USERS
generator:
  type: object
  properties:
    name:
      type: string
      pattern: .{10,50}
    age:
      type: number
      minimum: 18
      scale: 0
```

## Parameters

### `prototype` — optional

A [prototype](/docs/spec/prototype) provides default values for the following parameters:

- `start`
- `end`
- `limit`
- `channel`

If not specified, the [default prototype](/docs/spec/prototype#default) will be used.

### `trigger` — optional

An effect's **trigger** defines when it emits inputs. It can be based upon either a clock or another efffect.

A clock-based trigger may look like this:

```yaml
trigger:
  type: clock
  rate: hz(5, minute)
generator: ...
```

but is more commonly written in short-hand like this:

```yaml
trigger: hz(5, minute)
generator: ...
```

`rate` takes an [expression](/docs/reference/expressions) that should produce a value in Hertz - the above examples use the `hz` function, which is more readable than a raw number.

rngo builds in variance, so the observed rate over any sub-interval of the simulation may be higher or lower than the configured one.

You can also configure growth by referencing `offset`, the number of seconds since the simulation started. This effect starts at 3 inputs an hour, and adds another 3 an hour each day:

```yaml
trigger: hz(3, hour) * (1 + offset / 86400)
```

The expression is read repeatedly over the course of the simulation, at least every 10 minutes of simulated time, so the observed frequency will change in steps.

While the frequency is zero, the effect doesn't fire. It fires again once the frequency is positive, so a frequency can grow from zero or pause for a while. An effect with no `end` ends once it has gone 10 years without firing. If the expression returns a negative, infinite or non-numeric value, the eval fails with an error.

An effect-based trigger fires every time some other effect produces an output. For these, you must use the full object:

```yaml
trigger:
  type: effect
  key: user.create
generator: ...
```

Each of its inputs has the same timestamp as the input that triggered it. When several of the triggering effect's inputs share a timestamp, the effect will be triggered for each, in the same order. Skipped inputs don't trigger anything.

You can read the triggering input with the [`context`](/docs/spec/effect/generator/context#trigger-event) generator.

If no trigger is specified, but the effect has both an `end` and a `limit`, inputs will be spread across the time window. Otherwise, the effect is triggered roughly once per day.

### `start` — optional

When the effect starts. Defaults to the [prototype's](/docs/spec/prototype) `start`.

May be a date, a date and time, or an expression. See [start and end](/docs/reference/expressions#start-and-end) for the accepted forms.

### `end` — optional

When the effect ends. Defaults to the [prototype's](/docs/spec/prototype) `end`.

May be a date, a date and time, or an expression. See [start and end](/docs/reference/expressions#start-and-end) for the accepted forms.

### `limit` — optional

The maximum number of inputs the effect emits. Must be a positive integer. Defaults to the [prototype's](/docs/spec/prototype) `limit`.

If both `end` and `limit` are set along with a `trigger`, the effect ends at whichever comes first. Without a `trigger`, it emits exactly `limit` inputs, spread between its `start` and `end`. A window shorter than `limit` milliseconds gives several inputs the same timestamp.

### `channel` — optional

The key of the **channel** that receives the effect's inputs:

```yaml
channels:
  mydb:
    transport:
      type: stream
      command: sqlite3 db.sqlite
    format:
      type: sql
effects:
  users.create:
    channel: mydb
    metadata:
      table: USERS
    generator: ...
```

Defaults to the [prototype's](/docs/spec/prototype) `channel`.

If neither sets a channel, the effect's inputs are not sent anywhere, but they will still be captured in the [log](/docs/concepts#log).

### `metadata` — optional

An effect may specify **metadata**, which is an arbitrary map:

```yaml
effects:
  create.article:
    channel: mysql
    metadata:
      table: Article
    generator: ...
```

In this case, the effect's metadata is meaningful to its "mysql" channel. Assuming the channel uses the
"sql" format, it will use the `table` metadata field as the table name when formatting SQL statements.

### `generator` — required

Defines the structure and content of its inputs.

See the [generator reference](/docs/spec/effect/generator) for more details.

## Examples

### DB History

To backfill user creation history, write an effect stream that runs from simulation start until "now"
and route the events directly to the "db" channel.

```yaml
trigger: hz(10, hour)
end: now
channel: db
metadata:
  table: USERS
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
      pattern: .{10,50}
    age:
      type: number
      minimum: 18
      scale: 0
    created_at:
      type: context
      path: ["clock", "now"]
```

### API Calls

Route realtime effects - i.e. happening after "now" - to public channels, in this case the "api" channel.

```yaml
trigger: "hz(15, minute)"
start: now
end: now + minutes(3)
channel: api
generator:
  type: object
  properties:
    method:
      type: constant
      value: POST
    path:
      type: constant
      value: /articles
    body:
      type: object
      properties:
        authorId:
          type: function
          expression: "author.id"
          variables:
            author:
              type: reference
              effect: users.create
        title:
          type: string
          pattern: .{20,100}
        body:
          type: string
          pattern: .{100,1500}
```
