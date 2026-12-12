# Stored data check

Load when the change reads or writes stored state: a model or column, a migration, raw SQL,
a JSON field, a cache key, or a queue or event message schema.

The code's type hint says what the code expects to find. The database holds whatever every
past write put there. Bugs in this class pass review and unit tests because the reviewer
and the test both start from the type hint.

## 1. List every shape the field can hold

For each field the change reads or writes, write down every value it can hold in
production today, not just the one the code expects. Include values written by:

- older versions of this code, before the current deploy
- other functions or services that write the same field
- earlier migrations and backfills
- partial or failed writes

A nullable JSON column can already hold five different shapes: SQL `NULL`, JSON `null`,
`{}`, `[]`, and a bare scalar. A nullable text column can hold `NULL`, `""`, and
whitespace.

## 2. One spelling for "empty"

If "nothing here" can be stored in two ways, the next reader that handles only one of them
breaks. Common pairs:

| Field type | Two spellings of empty |
| --- | --- |
| JSON / JSONB | SQL `NULL` and JSON `null` |
| Text | `NULL` and `""` |
| Arrays / lists | `NULL` and `[]` / `{}` |
| Numbers | `NULL` and `0` |

Pick one. Enforce it where values are written (column option, constraint, or a single
write helper). Make every reader accept both until old rows are gone.

## 3. Check SQL against every shape, not the expected one

Database functions and operators work on what is stored, not on what the application
means. Run each one the change uses against every shape from step 1:

- `COALESCE(x, default)` replaces only SQL `NULL`. A JSON `null`, `""` or `0` passes
  through unchanged.
- JSON concatenation (`||` in Postgres) merges two objects, but `'null'::jsonb || '{}'`
  and `'[]'::jsonb || '{}'` both produce an **array**.
- `->>` and `jsonb_set` on a non-object return `NULL` or raise.
- `x = NULL` is never true; `x NOT IN (…, NULL)` is never true.
- `SUM`, `MAX` and `AVG` over zero rows return `NULL`, not `0`.

When unsure, run the expression in the database on each shape. It takes a minute.

## 4. Library defaults that change what gets stored

ORMs and drivers make choices the code does not show. Check the ones the change relies on:

- JSON columns: whether Python `None` is saved as SQL `NULL` or JSON `null`
  (SQLAlchemy `JSON`/`JSONB` save JSON `null` unless `none_as_null=True`).
- Datetimes: whether timezone information is kept or silently dropped.
- Decimals: whether they come back as `Decimal` or as a lossy float.
- Enums: whether the stored value is the enum name or its value.
- Mutable JSON values: whether changing a nested dict in place is detected and saved.

## 5. Rows that are already wrong

If step 1 found a shape the new code cannot handle, either readers handle it or a migration
fixes it. The change must say which. A migration that rewrites production rows is a change
to production data: flag it for human review.

## 6. Loops over rows

A background job that catches an exception per row, logs it and continues will hit the
same broken row on every run, forever, and nothing pages. Check that a row that keeps
failing is counted, capped, or alerted on, not only logged.

## 7. Tests

Test code that writes, merges or reads stored data against the real database engine, not
only with mocks or in-memory objects: mocks never show the engine's own rules (step 3). Add
at least one test whose starting row holds each "empty" spelling from step 2, plus one for
any bad shape step 5 found.
