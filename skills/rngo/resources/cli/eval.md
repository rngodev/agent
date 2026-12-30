# `rngo eval`

Evaluates a [spec](/docs/spec). By default, it:

1. builds the spec based upon the `.rngo` directory
2. runs each channel's setup [hooks](/docs/spec/channel/hook)
3. runs the simulation locally
4. routes the inputs to the appropriate [channels](/docs/spec/channel)
5. runs the channels' teardown hooks
6. records all data in the local eval directory

## Building the Spec

`rngo eval` builds a spec based upon the contents of the local `.rngo` directory.

The base of the spec is the contents of `.rngo/spec.yml`. If this file doesn't exist, the base will be an empty spec with a seed of 1.

You can also pass the location of the project directory (i.e where to find the `.rngo` directory), or just a spec file itself as a positional argument:

```bash
rngo eval path/to/project
rngo eval spec.yml
```

From there, it will merge in each file under the `.rngo/effects` directory. For example, if there was a file at `.rngo/effects/user.create.yml` with the following value:

```yaml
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
      pattern: .{2,64}
```

It will be inserted into the simulation like this:

```yaml
seed: 1
effects:
  user.create:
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
          pattern: .{2,64}
```

If the key already exists in `.rngo/spec.yml`, the `.rngo/effects` file replaces it. The same process applies to the `.rngo/channels`, `.rngo/generators` and `.rngo/signals` directories.

### Effect Subdirectories

You can use a subdirectory of the `effects` folder to groups effects under a [prototype](/docs/spec/prototype), e.g:

```
.rngo/effects/backfill/user.create.yml
.rngo/effects/backfill/post.create.yml
.rngo/effects/live/user.login.yml
```

In this case, the spec would have `user.create` and `post.create` effects with `prototype: backfill` and a `user.login` effect with `prototype: live`.

Some notes:

- If an effect explicitly sets a prototype, it will be used instead of the subdirectory.
- Subdirectories can't be nested - an effect file more than one level deep is an error.
- Effect keys must be unique across all subdirectories, so two files with the same name are an error.
- A subdirectory that does not correspond to a prototype is reported like any other unknown prototype.

## Applying Inputs

`rngo eval` will run the simulation and route the stream of inputs to the appropriate [channels](/docs/spec/channel).

Consider the following excerpt from a spec:

```yaml
channels:
  db1:
    transport:
      type: stream
      command: sqlite3 db1.sqlite
    format:
      type: sql
effects:
  invoice.create:
    channel: db1
    generator:
      type: object
      # ...
```

In this case, all inputs from the `invoice.create` effect will be piped to the `sqlite3 db1.sqlite` command.

## Hooks

Before sending any input, `rngo eval` runs the `setup` [hooks](/docs/spec/channel/hook) of each channel it will send inputs to, each once the hooks it needs have succeeded: starting services, running commands and waiting on checks, printing each as it goes. When the eval ends, it runs their `teardown` hooks, then stops the services. A teardown hook that fails or is skipped is printed as a warning.

If a setup hook fails, the eval sends nothing and exits with a code of 1, printing what failed with its last lines of output. Hooks' output and timings are recorded in the eval's log either way.

## Capturing Outputs

Each eval gets its own directory, e.g. at:

```bash
.rngo/evals/01a005e6-1e8f-72b2-abfc-2da7a7a8dbdf/
```

This will contain:

- `spec.json`, which has the full resolved spec
- `spec.rewritten.json`, which has the spec that actually ran, if `--scenario`, `--seed` or `--stdout` changed it
- `log.sqlite`, which is a SQLite database containing every input, output and metadata

The last eval will be symlinked at

```bash
.rngo/evals/last
```

Use [`rngo audit export`](/docs/cli/audit/export) to get an eval's results as JSON or Markdown.

## Flags

### --dry-run

Check that the simulation can be built, and do nothing else. If it fails, a code of 1 will be returned. Channels' hooks are checked, but not run.

### --limit

Cap the number of inputs the eval produces.

### --realtime

Send each input to the system under test as close as possible to the input's timestamp.

The default behavior is to send inputs immediately. This flag will have no impact on backdated inputs, since their timestamps have already elapsed.

An input is only logged once it is due. Stopping with ctrl-c ends the wait, audits what ran, and exits with code 1; a second ctrl-c exits immediately.

Ctrl-c also stops setup: the first ends any setup hooks that are running, then runs teardown hooks and stops services as usual; a second kills the services and exits without running the rest of teardown.

### --scenario

Apply the named [scenario](/docs/spec/scenario) to the spec before running the eval. A scenario can change any part of the spec, most commonly the `start` and `end` of prototypes or the hooks of channels.

It can be passed more than once to [apply several scenarios](/docs/spec/scenario#applying-several) in order. When two change the same field, the last one wins:

```bash
rngo eval --scenario small --scenario ci
```

A name that the spec doesn't define is an error.

### --seed

Use this seed for the eval, instead of the [`seed`](/docs/spec#parameters) in the spec or a scenario. Must be a whole number, or `random` to pick a new one:

```bash
rngo eval --seed 42
rngo eval --seed random
```

A new seed gives each eval different data, so it can explore other values, or run again without resetting the system under test. That makes collisions unlikely, but doesn't rule them out: two seeds can still produce the same value for a field that must be unique.

The seed is printed to stderr as the eval starts, e.g. `seed: 2891336453`. Every eval also records its seed in the [log](/docs/reference/log#metadata-types), with or without this flag.

To repeat an eval, pass its seed back with the same spec and scenarios. It will make the same random choices, but some things can still differ:

- times relative to `now`, which is when the eval starts
- the system under test's responses, and any inputs built from them

### --stdout

Write inputs to stdout instead of sending them to their channels. Each channel's format still applies, and inputs from effects without a channel are not printed. No channel's hooks run.
