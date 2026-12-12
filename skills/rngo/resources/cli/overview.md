# CLI

The rngo CLI manages project configurations, runs simulations and routes inputs to channels.

The source code can be found [in the `rngo` repository](https://github.com/rngodev/rngo/tree/main/crates/cli).

## Installation

You can install the rngo CLI on macOS and Linux using Homebrew:

```
brew install rngodev/tap/cli
```

Or, you can pull down a precompiled binary from [https://github.com/rngodev/rngo/releases/latest](https://github.com/rngodev/rngo/releases/latest)

Additionally, Rust users can build from source via:

```
cargo install rngo-cli
```

## Project Configuration

The configuration for a project lives in the local `.rngo` directory.

`.rngo/spec.yml` contains the base simulation spec, which may look something like this:

```yaml
version: 1
key: my-project
seed: 41
start: now - years(3)
end: now + hours(12)
```

### Schema

| Key       |          | Description                                                                               |
| --------- | -------- | ----------------------------------------------------------------------------------------- |
| `version` | optional | The spec format version. Defaults to `1`.                                                 |
| `key`     | optional | A unique identifier for the project. Also the namespace of each effect's qualified key.   |
| `seed`    | optional | The default seed for the simulation's RNG, ensuring reproducible runs.                    |
| `start`   | optional | The starting point in time for the simulation. Accepts expressions like `now - weeks(8)`. |
| `end`     | optional | The ending point in time for the simulation. Accepts expressions like `now + days(1)`.    |

Channels, effects, generators and signals each get their own files under `.rngo/channels/`, `.rngo/effects/`, `.rngo/generators/` and `.rngo/signals/`, e.g.:

```
> ls -l .rngo
.rngo/spec.yml
.rngo/channels/db.yml
.rngo/effects/user.create.yml
.rngo/effects/post.create.yml
.rngo/effects/comment.create.yml
.rngo/generators/email.yml
```

Effect files can also be grouped into subdirectories named after a [prototype](/docs/spec/prototype#effect-subdirectories), e.g. `.rngo/effects/backfill/user.create.yml`, which then default to that prototype.

See the [channel](/docs/spec/channel), [effect](/docs/spec/effect), and [generator](/docs/spec/generator) references to see how to customize.
