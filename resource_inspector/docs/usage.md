# Usage

## Build

```sh
daomai install tigr_memprofile
daomai build cli/main.tg --path . --release -o resource-inspector
```

On Windows pass `-o resource-inspector.exe`.

## Run without building

```sh
daomai run --path . cli/main.tg -- compare before.tmprof after.tmprof
```

Everything after `--` is the resource-inspector argv.

## `compare BEFORE AFTER`

Diffs two snapshots by call site and prints the sites whose live bytes grew, ranked worst
first, then a one-line summary.

```
$ resource-inspector compare before.tmprof after.tmprof --top 5
  site   delta_bytes  delta_count   live_bytes  label
-----------------------------------------------------
     2         31488          246        32000  cache_put(): Node(...)
     4           300            3          300  new_site(): Buffer(...) (new)

4 site(s): 2 grew, 0 shrank, 2 unchanged, net 31788 byte(s)
```

`(new)` marks a call site that has no row in `before` (it started allocating after the first
snapshot was taken).

Options:

- `--top N`: show at most `N` rows (default: no limit).
- `--all`: show every site instead of only the ones that grew, including ones that shrank or
  stayed flat.

Exit status: `0` when nothing grew, `1` when at least one site grew (suitable as a CI leak
gate: run twice under load, `compare`, fail the build on a non-zero exit), `2` on a usage error
or a file that could not be read or parsed.

## `show FILE`

Prints one snapshot's sites ranked by live bytes, with no diff — a quick look at a single
snapshot without needing a second one.

```
$ resource-inspector show after.tmprof
  site   delta_bytes  delta_count   live_bytes  label
-----------------------------------------------------
     2         32000          250        32000  cache_put(): Node(...) (new)
     4           300            3          300  new_site(): Buffer(...) (new)
     1             0            0            0  app_frame(): list(...) (new)
     3             0            0            0  once(): {} (new)

4 site(s): 2 grew, 0 shrank, 2 unchanged, net 32300 byte(s)
```

Every row shows `(new)` and the "delta" columns equal the raw live values, because `show`
diffs against an empty baseline internally to reuse the same ranking/report code as `compare`.
Exit status is always `0`.

## Errors

A missing or unparseable file, or a bad `--top` value, prints a message and returns exit status
`2`. A malformed individual `SITE` line inside an otherwise valid file is reported but does not
fail the whole command (see `tigr_memprofile`'s file-format docs).
