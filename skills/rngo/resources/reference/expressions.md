# Expressions

A spec may include [Common Expression Language (CEL)](https://github.com/google/cel-spec) **expressions** in a few locations.

rngo supplies functions and variables to access key values and improve readability.

## Clock

| Signature | Returns   | Description                                               | Example                              |
| --------- | --------- | --------------------------------------------------------- | ------------------------------------ |
| `now`     | timestamp | A fixed clock time from right when the simulation started | `now - days(30)`                     |
| `offset`  | number    | The number of seconds since the simulation started        | `hz(3, hour) * (1 + offset / 86400)` |

## Time

| Signature    | Returns  | Description                                                       | Example             |
| ------------ | -------- | ----------------------------------------------------------------- | ------------------- |
| `seconds(n)` | duration | A duration of `n` seconds                                         | `now + seconds(30)` |
| `second`     | duration | One second, equivalent to `seconds(1)`                            | `now - second`      |
| `minutes(n)` | duration | A duration of `n` minutes (`n * 60` seconds)                      | `now + minutes(3)`  |
| `minute`     | duration | One minute (60 seconds), equivalent to `minutes(1)`               | `now - minute`      |
| `hours(n)`   | duration | A duration of `n` hours (`n * 3,600` seconds)                     | `now - hours(6)`    |
| `hour`       | duration | One hour (3,600 seconds), equivalent to `hours(1)`                | `now - hour`        |
| `days(n)`    | duration | A duration of `n` days (`n * 86,400` seconds)                     | `now - days(30)`    |
| `day`        | duration | One day (86,400 seconds), equivalent to `days(1)`                 | `now - day`         |
| `weeks(n)`   | duration | A duration of `n` weeks (`n * 604,800` seconds)                   | `now - weeks(8)`    |
| `week`       | duration | One week (604,800 seconds), equivalent to `weeks(1)`              | `now - week`        |
| `months(n)`  | duration | A duration of `n` months (`n * 2,592,000` seconds, 30 days each)  | `now - months(6)`   |
| `month`      | duration | One month (2,592,000 seconds, 30 days), equivalent to `months(1)` | `now - month`       |
| `years(n)`   | duration | A duration of `n` years (`n * 31,536,000` seconds, 365 days each) | `now - years(5)`    |
| `year`       | duration | One year (31,536,000 seconds, 365 days), equivalent to `years(1)` | `now - year`        |

## Start and end

The `start` and `end` of a [spec](/docs/spec#parameters), [prototype](/docs/spec/prototype) or [effect](/docs/spec/effect) can be:

| Form                          | Example                              | Meaning                                                    |
| ----------------------------- | ------------------------------------ | ---------------------------------------------------------- |
| a date                        | `2024-01-31`                         | midnight UTC                                               |
| a date and time               | `2024-01-31T10:00:00Z`               | that time in UTC, or at an offset such as `+02:00`         |
| a date and time, with no zone | `2024-01-31 10:00`                   | that time in UTC                                           |
| a date and time in a zone     | `2024-01-31T10:00[America/New_York]` | that time in the named time zone                           |
| an expression                 | `now - days(30)`                     | the time it gives; a duration on its own is added to `now` |

Dates and times are in [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) format. A plain number, such as `1704067200`, is an error.

## Frequency

| Signature     | Returns   | Description                                                                                                   | Example         |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------- | --------------- |
| `hz(n, unit)` | frequency | A frequency of `n` per `unit`, where `n` can be a decimal and `unit` is a duration such as `minute` or `hour` | `hz(5, minute)` |

A trigger's [rate](/docs/spec/effect) can do arithmetic on frequencies, mixing whole numbers and decimals, e.g. `hz(3, hour) * 2` or `hz(3, hour) * 0.5`. Dividing whole numbers in a rate keeps the fraction, so `3 / 2` is 1.5. To round down, use `int(3 / 2)`.
