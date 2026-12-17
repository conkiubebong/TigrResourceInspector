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

## `inspect-log STDERR`

Inspect stderr captured from a Windows native DaoMai image built with the real
`compiler/native/win_trace.tg` path. Use all three probes when diagnosing a leak:

```sh
daomai build app.tg --release --mem-stats --profile-alloc --trace-ownership -o app.exe
app.exe 2> app.stderr
```

Then inspect it:

```sh
resource-inspector inspect-log app.stderr --top 20
```

The aggregate `mem: alloc=... free=... live=... peak=... bytes=...` line from
`--mem-stats` is preserved and printed as a runtime gate. `mem: site` rows become ordinary ranked site rows. The `win_trace.tg` `trace: ev` records are counted
as individual allocation/free events, and the command prints `trace: allocs=...`
with live, dropped and collision counts. Exit status `1` means aggregate mem live is
non-zero, trace events remain
live or the fixed trace buffer dropped/collided with events; status `2` means the log
could not be parsed.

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
- `--format text|json`: `text` (default) is the table above; `json` prints the same rows and
  summary as JSON instead, for a CI step that parses the result rather than grepping it.
- `--threshold BYTES`: only flag sites that grew by more than `BYTES` (default `0`, meaning any
  growth at all) — cuts noise from small growth that is probably not a real leak.
- `--threshold-rate BYTES_PER_SEC`: only flag sites growing at this many bytes/second or
  faster. Needs a `# captured: ...` timestamp in *both* snapshot files, in one of the shapes
  `tigr_memprofile`'s file-format docs recognize (a bare epoch-seconds integer, or
  `YYYY-MM-DDTHH:MM:SSZ`); with no usable timestamp on either side this flag has no effect
  (only `--threshold` filters). Combine both flags to filter on bytes AND rate at once.

Exit status with neither `--threshold` nor `--threshold-rate` set: `0` when nothing grew, `1`
when at least one site grew. With either flag set, the exit status instead reflects whether any
site crossed the threshold(s) — this is what makes the flags useful as a CI leak gate (run
twice under load, `compare --threshold ... --threshold-rate ...`, fail the build only on a real
suspect, not on noise). `--all` always reports every site regardless of thresholds and the exit
status then reflects any growth at all, same as with no thresholds. `2` on a usage error or a
file that could not be read or parsed, same as always.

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
`--top N` and `--format text|json` work the same as for `compare`. Exit status is always `0`.

## `--format json`

```
$ resource-inspector compare before.tmprof after.tmprof --format json --top 5
[{"site_id":2,"delta_bytes":31488,"delta_count":246,"live_bytes":32000,"label":"cache_put(): Node(...)","is_new":false},{"site_id":4,"delta_bytes":300,"delta_count":3,"live_bytes":300,"label":"new_site(): Buffer(...)","is_new":true}]
{"sites":4,"grown":2,"shrank":0,"unchanged":2,"net_bytes":31788}
```

Two lines: the row array (same rows `--top`/`--all` would print as a table), then the summary
object.

## Errors

A missing or unparseable file, or a bad `--top` value, prints a message and returns exit status
`2`. A malformed individual `SITE` line inside an otherwise valid file is reported but does not
fail the whole command (see `tigr_memprofile`'s file-format docs).
