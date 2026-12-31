---
name: rngo
description: Write and update a project's rngo spec (the .rngo/ directory) — infers channels and effects from whatever the codebase actually contains (any language, ORM, API framework, or datastore), and authors signals and custom generator types. Use this whenever the user asks to set up, infer, add to, fix, or regenerate anything under .rngo/, or mentions rngo channels, effects, signals, generators, or simulations, or asks to model/simulate an app's database or API traffic. Also use it after schema or API changes (new table, new column, new endpoint) to keep the spec in sync, even if the user just says something like "the spec is out of date" or "add rngo coverage for the new table."
---

# rngo Spec

rngo is a dynamic code analyzer. It simulates usage of a running system, records everything and audits
the results. It does that by evaluating a **spec**, which consists of:
- **effects**, which describe how to generate inputs
- **channels**, which route inputs to system interfaces and capture outputs
- **signals**, which aggregate and evaluate inputs, outputs and metadata

Effect inputs are described using **generators**, which define how to generate data.

The default location for a **spec** in a repository is `.rngo/`. Your job is to make `.rngo/` an accurate, exhaustive account of expected behavior
for whatever project you're currently in — never assume the stack; read the code to find out.

Read `resources/overview.md` first if you haven't worked with rngo before — it's a two-minute orientation.
Everything else in `resources/` is reference material to open as needed; don't read it all up front:

- `resources/guides/write-the-spec.md` — the general authoring methodology and file layout. Skim before
  writing your first effect, channel or signal in a session.
- `resources/concepts.md` — the platform's core concepts (simulation, audit).
- `resources/spec/{overview,channel,effect,prototype,scenario,signal,custom-generator}.md` — go deeper on any one part of the spec.
- `resources/spec/channel/{transport,format,hook}.md` — the parts of a channel, each with a directory of the
  same name holding one page per type (`transport/exec.md`, `format/sql.md`, `hook/run/wait.md`, ...).
- `resources/spec/effect/generator/*.md` — every field of the 10 generator primitives (`array`, `constant`,
  `context`, `function`, `merge`, `number`, `object`, `reference`, `select`, `string`). Open the relevant one
  whenever you're unsure what a field is called or does — don't guess.
- `resources/cli/**/*.md` — the `rngo` CLI itself, including `rngo audit export` (`cli/audit/export.md`).
- `resources/reference/*.md` — the log and expression syntax.

Trust `resources/` in this skill over anything else, including your own training data.

## Where things live

```
.rngo/
├── spec.yml              # version, key, seed, start, end, prototypes
├── channels/*.yml        # one file per channel
├── effects/*.yml         # one file per effect
├── effects/<prototype>/*.yml  # effects defaulting to that prototype (one level deep only)
├── scenarios/*.yml       # one file per scenario
├── signals/*.yml         # one file per signal
└── generators/*.yml      # named custom generator types, shared across effects
```

If `.rngo/` doesn't exist yet, run `rngo init --default` to scaffold `spec.yml` and gitignore `.rngo/evals`
and set up the defaults.

`version` in `spec.yml` is the spec format version, currently `1`. Keep the one already there. A spec using
`phases`, `schemas` or a channel `target` predates versioning: rename `schemas` to `generators`, replace
`phases` with `prototypes`, and move the fields under `target` into the channel's `transport`. A spec from
before rngo 0.43 also has `version: 1`, but needs two changes: move a channel's own `type`, `command`, `size` and
`split` under `transport` (leaving `format` where it is), and move any `scenarios` on a prototype to the top
level, with each one's `start` and `end` under `value.prototypes.<prototype>`. Unknown fields on effects,
triggers, scenarios, channels and custom generators are errors, so don't invent fields.

A spec from before rngo 0.45 may also need its times checked. A `start` or `end` that is a plain number is an
error: write epoch seconds as a date and time (`2024-01-01T00:00:00Z` for `1704067200`). One with a time but no
zone (`2024-01-01 10:00`) now starts at that time in UTC; it used to start at midnight, so remove the time to
keep that. `month` and `months(n)` count a month as 30 days, not 28.

## Step 1: Find every system-under-test

A **channel** is only worth defining for something the app actually persists to or communicates through.
Before writing anything, go find these, since they differ completely project to project:

- **Datastores** — grep for connection strings / env vars (`DATABASE_URL`, `REDIS_URL`, ...), ORM config
  (Drizzle, Prisma, TypeORM, SQLAlchemy, ActiveRecord, Django models, Ecto, GORM, ...), migration or
  schema files, `docker-compose.yml` service definitions. The schema/migration files are what you'll
  later read to infer effects — locate them now.
- **APIs** — route definitions (Express/Hono/FastAPI/Rails/Django/Flask routers), an OpenAPI/Swagger spec,
  a GraphQL SDL file, RPC/protobuf service definitions.
- **External services** — SDK imports or API calls to SaaS (Stripe, Resend, Slack, Sentry, S3, ...) that
  the app writes to or reads from.
- **Observability sinks** worth asserting against — log files, a local log aggregator, anything an
  signal might later query.

For each one, figure out how to reach it *locally* rather than guessing — check `.env.example`,
`CLAUDE.md`/`README`, `docker-compose.yml`, or existing dev-server scripts for the actual connection
command. A wrong hostname or port makes the whole channel useless.

## Step 2: Define channels

One channel per interface found above, at `.rngo/channels/{name}.yml`. Two decisions per channel:

- **`transport.type`** — every channel has a `transport`, holding its `type` and that type's fields
  (`command`, ...). `stream` for something you pipe a long-lived connection into (a DB client,
  `tail -f` a log file); `exec` for a one-shot command per effect (a `curl` template hitting an API);
  `batch` to write inputs to files and run a command once per file (e.g. a bulk loader like
  `psql \copy`) — best when it's the only channel receiving inputs, since interleaving with other
  channels forces tiny batches. See `resources/spec/channel/transport/*.md`.
- **`format.type`** — on the channel, next to `transport`: `sql` if the interface accepts SQL insert
  statements (most relational DBs); `csv` for one CSV row per input (pairs with `batch` +
  `split: effect` for bulk loaders); `template` to build any other text, such as a `curl` command.
  Omit `format` to send the input's data as JSON. In a `template` for an `exec` command, pass generated
  values as arguments with `{{shell ...}}` (e.g. `node scripts/browse.mjs {{shell data}}`), which quotes a
  value as one argument whatever it contains, rather than hand-quoting `{{json data}}`.

Read `resources/spec/channel.md` and `resources/spec/channel/transport.md` for the full field reference, and the transport
pages for worked examples (Postgres, cURL, log tailing), before writing one from scratch.

Add **`hooks`** when the channel needs per-eval preparation that the project would otherwise script
around `rngo eval`. Each named hook has a `phase` (`setup`, or `teardown` if anything needs cleaning up),
a `run` with a `type`, and `needs` naming the hooks that must succeed first (map order means nothing):
a `command` hook that truncates the tables a backfill loads (look for an existing truncate/reset script
first), a `service` hook for a process only the eval uses (e.g. a headless browser) plus a `wait` hook
that `needs` it, until it answers, or a `wait` hook on an app the user starts themselves. Hooks don't
start the app or its database; leave that to the project's own dev script. If CI prepares the system
differently, add a scenario whose `value` removes the hook by name (e.g.
`channels.db.hooks.truncate-db: null`), along with any hook that `needs` it. See
`resources/spec/channel/hook.md`, `resources/spec/channel/hook/run/*.md` and `resources/spec/scenario.md`.

## Step 3: Define effects

One effect per meaningful write path — usually one per table/collection, plus one per API mutation worth
simulating in real time. Read the actual schema/migration/model file you located in Step 1; don't infer
column shapes from memory or convention. For each field, translate its real type and constraints — there
are only 10 generator primitives, so everything else is composed:

| What the field is | How to express it |
|---|---|
| free-form text | `string` with a `pattern` sized to something realistic for that field |
| id / uuid | `string` with a `pattern` matching the app's *actual* id format — grep how ids are generated (uuid, nanoid, cuid, auto-increment...); don't guess the length or alphabet |
| integer / decimal, with bounds | `number`, using `minimum`/`maximum`/`scale`/`step` as appropriate |
| boolean | `select` between `{type: constant, value: true}` and `{type: constant, value: false}` — weight it if the real-world split is skewed |
| enum | `select` of `constant` options, one per allowed value |
| nullable / optional field | `select` between the real generator and `{type: constant, value: null}` |
| foreign key / relation | `reference` to the referenced effect, usually wrapped in `function` to pull a specific field (e.g. `.id`) |
| value the system returned for an earlier input (a token, a server-assigned id) | `reference` with `output` (`parse: json` for a JSON response), wrapped in `function` to pull a field from its `.output`; the referenced effect's channel must use an `exec` transport, and only inputs whose command succeeded are sampled |
| timestamp defaulting to "now" | `context` with `path: ["clock", "now"]` |
| composed value (email, full name, money) | `function` combining `select`/`constant`/`string`/`number` variables — see `resources/spec/effect/generator/function.md`'s email example |

`string` patterns match against the whole value already — never add `^`/`$` anchors. The CLI rejects them
(`invalid pattern: anchor is not supported`) even though you may see anchored examples elsewhere. Write
`pattern: "[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-..."`, not `^[0-9a-fA-F]{8}-...$`.

Also avoid a bare `.` in patterns (e.g. `.{10,50}`), even though it shows up throughout the docs — it
generates unreadable garbage (private-use-area/surrogate codepoints), not plausible text. Use an explicit
character class instead, e.g. `[A-Za-z0-9 ]{10,50}` for a name or `[a-z]{5,10}` for an email local part.

In `function` expressions, use CEL's function-call form for conversions (`string(n)`) — never the
method-call form (`n.toString()`). The method form doesn't error, it just silently makes the effect emit
zero events, which is easy to miss unless you're watching event counts during validation.

Set `trigger` to reflect realistic *relative* volume across effects (some tables churn far faster than
others) — see `resources/spec/effect.md#trigger` for the `hz()` helper and the growth-over-time
pattern via `offset`. Effects that reference other effects need those to make sense as a dependency (file
order in `.rngo/effects/` doesn't matter, but a `posts.create` referencing `users.create` should exist
sensibly relative to it).

For an exact number of inputs, set `limit` and `end` and leave out `trigger`: the inputs are spread across the
effect's window. With a `trigger` as well, the effect ends at whichever of `limit` and `end` comes first.

When several effects share the same `channel`, `start` or `end`, define a **prototype** under the top-level
`prototypes:` key and reference it from each effect with `prototype:` instead of repeating those fields,
or put those effects' files in `.rngo/effects/<prototype>/`, which sets `prototype:` for every file there that
doesn't set its own. A subdirectory doesn't change the effect's name, so names must stay unique across them.
See `resources/spec/prototype.md`. Effects with no `prototype` use the spec's top-level `start`/`end` as the
default prototype. For the forms a `start` or `end` can take, see
`resources/reference/expressions.md#start-and-end`.

When some evals need a different spec (e.g. a shorter backfill window in CI), add a **scenario** at
`.rngo/scenarios/{name}.yml`, selected with `rngo eval --scenario <name>`. It takes a `type`, which must be
`merge`, and a `value` with the same shape as the spec, holding only what changes:

```yaml
type: merge
value:
  prototypes:
    backfill:
      start: now - days(5)
```

`null` removes a key, and a list replaces the original list whole. Prototypes and channels don't take
`scenarios` of their own. Keep independent choices, such as how much data to create and which environment it's
for, in separate scenarios and combine them: `rngo eval --scenario small --scenario ci` applies them in order,
and the last one to change a field wins. See `resources/spec/scenario.md`.

## Step 4: Factor out repeated shapes

When the same shape (an id pattern, a money amount, an email) shows up across multiple effects, define it
once as a custom generator type in `.rngo/generators/{name}.yml` (or inline under the top-level
`generators:` key) and use `type: {name}` in the effects. The file holds a single `generator` field:

```yaml
generator:
  type: string
  pattern: "[a-z]{5,10}"
```

When several effects share a set of *fields* (say every table's `id` and `created_at`), make the shared
fields a custom generator type that produces an object, and have each effect `merge` it with its own:

```yaml
generator:
  type: merge
  generators:
    - type: row
    - type: object
      properties:
        title: { type: string, pattern: "[A-Za-z ]{10,50}" }
```

A later generator's field wins, and the merge is shallow. See `resources/spec/custom-generator.md` and
`resources/spec/effect/generator/merge.md`.

## Step 5: Signals (only when asked, or clearly implied)

Write an signal when the user describes a behavioral guarantee, or when it's clearly documented in the
codebase (a comment, a `CLAUDE.md`, an obvious constraint like a unique index). Each signal is a SQL
query over the eval's log, and may include a CEL `expect` over `result` — see `resources/spec/signal.md` (and
`resources/spec/signal/sql.md`) for worked examples and `resources/reference/log.md` for the exact tables. To filter by
an effect's or channel's name, query `view_inputs` and `view_outputs`: `inputs` and `outputs` only have their ids.
For a guarantee about speed (a page loads within 2 seconds), the `execs` table records when each input to
an `exec` channel started and ended, in milliseconds, and its `exit_status` — see `resources/reference/log.md`. Don't invent signals nobody asked for and that aren't grounded in something real — a spec asserting the 
wrong things is worse than one asserting nothing, because it fails, or worse, silently passes, for reasons 
that don't matter.

## Step 6: Validate before calling it done

Run `rngo eval --dry-run`  to confirm the spec parses and run `rngo eval --stdout --limit 100` to check
that the generated events look like plausible real rows. A parse error looks like
``error: failed to parse `effects.x.generator.type`: missing generator type`` and names the path that's malformed. `--stdout` skips channel
routing entirely, so it's safe to run even against real infrastructure, before or after channels exist.

If you run a full eval, read its results with `rngo audit export` (JSON, or `--format markdown`): how it ended,
each signal's result, and which inputs and hooks failed and why. A passing eval can still have failed inputs, so
check `failures`. When CI runs the evals, use it for the job summary, or `--format junit` for test reports,
rather than writing SQL against the log. See `resources/cli/audit/export.md`. To run again without resetting
the system, `rngo eval --seed random` makes collisions with the last eval's data unlikely.

## When updating an existing spec

Prefer editing the specific file that owns whatever changed (one effect file per table) over regenerating
everything from scratch. If a schema gained a column, add that property to the existing effect file
rather than rewriting it. Check `.rngo/` before writing anything new — duplicated or conflicting
definitions across files are worse than pausing to ask.

In some cases, the files under `.rngo/` may be the only source for expected behavior, so ask before
deleting or update existing specifications.
