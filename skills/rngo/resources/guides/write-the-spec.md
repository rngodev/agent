# Write The Spec

A rngo [spec](/docs/spec) describes a system's behavior, and the [`rngo eval`](/docs/cli/eval) CLI command checks
if that descriptions holds for a running instance of that system.

In particular, the spec describes behavior in terms of:

- [effects](/docs/spec/effect), which model individual inputs to the system
- [signals](/docs/spec/signal), which aggregate and classify inputs, outputs and metadata
- [channels](/docs/spec/channel), which model system interfaces
- [generators](/docs/spec/effect/generator), which allow for shared data among effects

So, our goal is to write a spec for your system that has realistic effects and comprehensive signals.

## Layout

You should commit a system's spec into its repository at `.rngo/spec.yml`.

The entire spec could live in that file, but you can also break it out into sub-files at the following locations:

- `.rngo/effects/*.yml`
- `.rngo/signals/*.yml`
- `.rngo/channels/*.yml`
- `.rngo/generators/*.yml`

A spec can get large, so this approach makes it easier to manage. The [CLI](/docs/cli) expects this layout, and [`rngo init`](/docs/cli/init) will
(partially) set it up for you.

The base spec file at `.rngo/spec.yml` contains a few parameters that you may want to adjust:

- [`key`](/docs/spec) is a meaningful identifier for the spec
- [`seed`](/docs/spec) ensures the determinism of the simualation's RNG
- [`start` / `end`](/docs/spec) control the duration of the simulation

## Channels

You should define a [channel](/docs/spec/channel) for any system interface that takes inputs or produces outputs (or both).

For example, here's a channel for a Postgres DB that might live at `.rngo/channels/db.yml`:

```yaml
transport:
  type: stream
  command: psql -q $DATABASE_URL
format:
  type: sql
```

Every spec will include at least one _public_ channel, which may correspond to:

- REST API
- GraphQL API
- CLI

Additionally you may want to include _private_ channels in order to:

- apply historical effects (assuming public channels do not support backdating)
- set up or query state in SaaS sub-systems
- capture observability signals

These could correspond to:

- database - PostgreSQL, MySQL, SQLite, MongoDB, DynamoDB, DuckDB, etc.
- SaaS - Stripe, Better Auth, Resend, Shopify, Slack, etc.
- monitoring - Sentry, Datadog, Splunk, log files, etc.
- infrastructure - Cloudflare, AWS, GCP, Azure, etc.

## Effects

You should write an [effect](/docs/spec/effect) for any of the following reasons:

- to model a client interaction
- to simulate historical usage
- to query data to be referenced by other effects

For example, this effect creates a user and might live at `.rngo/effects/user.create.yml`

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

Effects can be inferred from API definitions, e.g. add an effect for every endpoint:

- OpenAPI operations
- GraphQL queries / mutations
- RPC service methods

Or from database schemas - add an effect to create a record for every table:

- PostgreSQL: `pg_dump --schema-only mydb`
- MySQL: `mysqldump --no-data mydb`
- SQLite: `sqlite3 mydb .schema`
- Drizzle ORM: `cat db/schema.ts`
- Rails: `cat db/migrate/*.rb`

For schemaless DBs, infer writes from the source code and write effects.

## Signals

You should write a [signal](/docs/spec/signal) for every behavorial pattern you expect to observe.

For example, this signal states that any attempt to create a user with an age less than 18
should result in an API error. It might live at `.rngo/signals/minor-users-rejected.yml`:

```yaml
type: sql
query: >
  SELECT count(*) 
  FROM outputs o
    JOIN view_inputs i ON o.input_id = i.id
  WHERE i.effect = 'user.post'
  AND i.data ->> '$.body.age' < 18
  AND o.data NOT LIKE '%422 Unprocessable Content%';
expect: result == 0
```

Ideally, you'll be able to derive signals from product and architectural documentation,
although in many cases the signals themselves will be the source of truth.

## Generators

You should avoid duplicating a [generator](/docs/spec/effect/generator) across multiple effects. Instead, add a
[custom generator type](/docs/spec/custom-generator) and reference it by name.

For example, if you add the following at `.rngo/generators/uuid.yml`:

```yaml
generator:
  type: string
  pattern: "[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}"
```

You can reference it at, e.g., `.rngo/effects/user.create.yml`:

```yaml
trigger: hz(1, hour)
channel: db
generator:
  type: object
  properties:
    id:
      type: uuid
    name:
      type: string
      pattern: "[A-Za-z ]{5,20}"
```
