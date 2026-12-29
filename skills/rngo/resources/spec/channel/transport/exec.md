# exec

Runs each input as a command in a sub-shell. It expects a string, and will record an error if it receives anything else. It will also record an error if the command has a non-zero exit.

Since the commands run in the shell, they can make use of features like quoting, expansions and pipes. Additionally the CLI will load the local `.env`, which means these commands can reference those environment variables.

The stdout and stderr of each command's sub-shell is recorded as an interactive [output](/docs/spec/channel#output), i.e. it includes the ID of the input that triggered it. How long each command took to run is recorded in the log's [`exec` metadata](/docs/reference/log#exec).

It takes no parameters. To build the command from structured input data, give the channel a [format](/docs/spec/channel/format), such as a [`template`](/docs/spec/channel/format/template).

## Examples

### cURL

Sends inputs to an API using curl.

```yaml
transport:
  type: exec
format:
  type: template
  template: curl -sS -X {{data.method}} ${API_BASE_URL:-http://localhost:5173}{{data.path}}
```

This uses a [`template`](/docs/spec/channel/format/template) format that expects the effect data to include `method` and `path` fields. The `API_BASE_URL` can be picked up either from the environment, or a local `.env`.

### Command Argument

Pass JSON to a helper script.

```yaml
transport:
  type: exec
format:
  type: template
  template: node ./scripts/browse.mjs {{shell data.actions}}
```

Instead of adding literal quotes, this uses the template's [`shell`](/docs/spec/channel/format/template#helpers) helper in case `data.actions` contains quotes or special characters.
