# sql

Transforms an input into a SQL insert statement. Typically paired with a [`stream`](/docs/spec/channel/transport/stream) transport that pipes into a database client.

The table name is taken from the `table` field on the associated effect's [metadata](/docs/spec/effect#metadata). If that's not specified, it falls back to the effect's key.

## Parameters

None.

## Examples

### User Insert

Given an input from the `users` effect with the following data:

```json
{
  "id": 1,
  "name": "Alice",
  "admin": true
}
```

Produces the following SQL insert:

```sql
INSERT INTO users ("admin", "id", "name") VALUES (true, 1, 'Alice');
```
