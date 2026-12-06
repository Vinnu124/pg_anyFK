[![CI](https://img.shields.io/github/actions/workflow/status/Vinnu124/pg_anyFK/ci.yml?branch=master&style=flat-square&label=CI&logo=github)](https://github.com/Vinnu124/pg_anyFK/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/Vinnu124/pg_anyFK?style=flat-square&label=release&color=black)](https://github.com/Vinnu124/pg_anyFK/releases)
[![license](https://img.shields.io/badge/license-Apache--2.0-black?style=flat-square)](LICENSE)

# pg_anyfk

Foreign keys for the elements of an array column.

![pg_anyfk demo](.github/demo.gif)

A `FOREIGN KEY` constrains a whole column, never the values inside an array. So
`tag_ids bigint[]` is a list of numbers that nothing checks: you can store a tag id
that does not exist, and deleting a tag leaves every array still holding it. Postgres
has no syntax for this.

```sql
CREATE TABLE tags  (id bigint PRIMARY KEY);
CREATE TABLE posts (id bigserial PRIMARY KEY, tag_ids bigint[] NOT NULL DEFAULT '{}');
CREATE INDEX ON posts USING gin (tag_ids);

SELECT anyfk.add('posts(tag_ids)', 'tags(id)');
```

That is the whole setup. From there a missing element is rejected on write, and a
referenced tag cannot be deleted, have its key updated, or be truncated away.

## Why not a junction table?

Usually you should use one. This is not for new schemas, it is for the ones that already have array columns, often for sound reasons: the list is short, it is read on the hot path, and the join is not worth it. 

## Install

Postgres 15, 16, 17 or 18. Rust 1.96+ and pgrx 0.19.3 to build.

```sh
cargo install --locked cargo-pgrx@0.19.3
cargo pgrx init --pg18 download
cd pg_anyfk/ext && cargo pgrx install --release
```

```sql
CREATE EXTENSION pg_anyfk;
```

No `shared_preload_libraries` and no restart, so it works on managed Postgres.

## API

| | |
|---|---|
| `anyfk.add(child, parent, on_delete, is_deferrable, validate, conname)` | Add a constraint. Returns its name. |
| `anyfk.violations(child, parent)` | Elements with no matching parent row, worst first. Reads only. |
| `anyfk.drop_constraint(conname)` | Remove a constraint and its triggers. |
| `anyfk.constraints` | What is registered. |

Both sides are written like a foreign key: `'posts(tag_ids)'`, `'public.tags(id)'`.

`add` checks the existing rows and refuses if any already violate the constraint. Pass
`validate => false` to adopt the data as it is, or look first:

```sql
SELECT * FROM anyfk.violations('posts(tag_ids)', 'tags(id)');
--  missing_element | child_rows
-- -----------------+------------
--  42              |          2
```

`is_deferrable => true` moves the check to commit time, so parent and child rows can be
inserted in any order within one transaction. `conname` overrides the generated name
`<table>_<column>_anyfk`, which is what appears in error messages.

## What it enforces

| Operation | |
|---|---|
| `INSERT` or `UPDATE` with an element that has no parent row | rejected |
| `DELETE` of a referenced parent row | depends on `on_delete` |
| `UPDATE` of a referenced key | rejected |
| `TRUNCATE` of the parent while any array is non-empty | rejected |

### `on_delete`

| Mode | |
|---|---|
| `restrict` (default) | Refuse the delete while the key is still referenced. |
| `scrub` | Remove the key from every array holding it, then allow the delete. |

```sql
SELECT anyfk.add('posts(tag_ids)', 'tags(id)', on_delete => 'scrub');
```

Under `scrub` a delete rewrites the arrays rather than refusing. An array holding
the deleted key loses that one element; the row itself is left alone.

There is no `cascade`. It would have to mean either "delete the referencing row" or
"remove the element", and for arrays those are wildly different: a post should not
disappear because one of its tags did. That ambiguity is what stalled the feature in
core, so the useful half is called `scrub` and the confusing word is not used.

Two things to know about `scrub`. It applies to `DELETE` only, so updating a
referenced key is still refused. And it runs as whoever ran the delete, so that role
needs `UPDATE` on the referencing table.

`NULL` arrays, empty arrays and `NULL` elements pass, matching `MATCH SIMPLE` on a
native foreign key. Duplicate elements are fine. `TRUNCATE parent, child` together is
allowed, as it is for a native foreign key.

Renaming a table or a column, and moving a table to another schema, are all handled.
Tables are stored as a `regclass` so they follow the OID, and an event trigger keeps
the stored column names in step with a rename.

Dropping either table, or the column with `CASCADE`, removes the constraint. A plain
`DROP COLUMN` is refused, because the constraint depends on the column.

## Requirements

- The referencing column must be an array, and its element type must equal the
  referenced column's type, as in `bigint[]` to `bigint`.
- The referenced column needs a single-column unique index, the same requirement a
  native foreign key has.
- You must own both tables, since a trigger is created on each.
- A GIN index on the array column, or every parent `DELETE` scans the child table.
  `add` warns when one is missing.

## Correctness

A trigger that only checks `NOT EXISTS (... WHERE id = ANY($1))` has a race: one
transaction inserts a reference to tag 5 while another deletes tag 5, both commit, and
you are left with a dangling reference and no error on either side.

`anyfk.check_child()` takes a `FOR KEY SHARE` lock on the referenced rows before
checking them, which is what a native foreign key does. `scripts/race_test.sh` proves
it with two live sessions, in both directions.

It is triggers rather than a real constraint, so nothing appears in `\d` or
`pg_constraint`, and `ALTER TABLE ... DISABLE TRIGGER` switches it off.

## Performance

Postgres 18.6 on an M1 Mac, stock configuration, single connection, warm cache.
10,000 parent rows and 5,000 child rows holding 5 elements each, so 25,000
references either way. The array column has a GIN index and the junction table has a
B-tree on its referencing column. Both designs hold the same data, and the database
was rebuilt from scratch for every measured run.

Writing all 5,000 child rows in one statement:

| | |
|---|---|
| array, no constraint | 19 ms |
| array + pg_anyfk | 711 ms |
| junction table + native foreign keys | 1969 ms |

Writing 1,000 of them one row at a time, which is the shape most applications have:

| | |
|---|---|
| array, no constraint | 34 ms |
| array + pg_anyfk | 180 ms |
| junction table + native foreign keys | 439 ms |

Deleting 1,000 unreferenced parent rows, so there is nothing to clean up and only
the check is being timed:

| | |
|---|---|
| no constraint | 2.4 ms |
| array + pg_anyfk, GIN | 129 ms |
| junction table + native foreign key, B-tree | 83 ms |

Reads, per lookup, averaged over 2,000:

| | array | junction |
|---|---|---|
| load one row's keys | 0.083 ms | 0.087 ms |
| load one row joined to its parent rows | 0.190 ms | 0.348 ms |
| find every row containing a given key | 0.106 ms | 0.089 ms |

The result splits, and it is worth being clear about why. On writes the array design
is roughly 2.5x quicker either way, but that is write volume rather than a faster
check: it stores 5,000 rows where the junction stores 30,000 and runs two foreign key
checks on each.

Parent deletes go the other way. There both designs do exactly one lookup, so nothing
masks the per-check difference, and a native foreign key is about 1.6x quicker, 0.083
ms against 0.129 ms. Part of that is the index, since a GIN containment lookup is
dearer than a B-tree equality lookup, and the rest is the catalog lookup this does on
every row to find the constraint, which a native foreign key keeps cached.

Among the reads, joining one row to its parents is about 1.8x faster with the array,
while the reverse lookup is about 1.2x faster with the junction's B-tree than with
GIN.

These are small arrays on one machine, so treat them as a starting point rather than
a general claim. The parent delete figure covers `restrict`, where the check stops at
the first referencing row. Under `scrub` a delete rewrites every array holding the
key, so its cost grows with how widely that key is used.

## Development

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test -p pg_anyfk_core   # parsing tests 
./scripts/race_test.sh 18        

cd ext
cargo pgrx test pg18             # in-Postgres tests; also pg15, pg16, pg17
cargo pgrx run pg18              # psql against a scratch instance
```

`cargo pgrx run` reuses its database and will not re-run `CREATE EXTENSION`, so after
changing `ext/sql/`: `DROP EXTENSION pg_anyfk CASCADE; CREATE EXTENSION pg_anyfk;`


