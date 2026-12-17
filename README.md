# TigrResourceInspector

Tigr Resource Inspector: a standalone CLI application that diagnoses memory/resource leaks in
any Tigr program (UMDH-like), by comparing before/after allocation-record snapshots and
ranking the leaks by call site.

This application has no allocation-record logic of its own: it is a thin CLI shell over
[tigr_memprofile](https://github.com/conkiubebong/tigr_memprofile), which defines the TMPROF
snapshot file format and the diff/report logic. Install that module first.

## Install

```sh
daomai install tigr_memprofile
daomai install tigrresourceinspector
```

## Build the CLI

```sh
daomai build cli/main.tg --path . --release -o resource-inspector
```

## Quick start

```sh
./resource-inspector compare before.tmprof after.tmprof --top 20
```

For a Windows native DaoMai program, the compiler's `compiler/native/win_trace.tg`
backend is the source of the ownership events. Build with the real native probes
`--mem-stats --profile-alloc --trace-ownership`, capture **stderr**, then inspect
the machine-readable totals and ownership events directly:

```sh
resource-inspector inspect-log app.stderr --top 20
```

`--mem-stats` contributes the aggregate `mem: alloc=... free=... live=... peak=... bytes=...`
line, while `--profile-alloc` contributes `mem: site` rows (allocation/free bytes by runtime
site). `--trace-ownership` enables `win_trace.tg` and contributes individual `trace: ev`
records plus dropped-event/collision counters. The command returns exit status `1` when
aggregate live blocks, outstanding trace events or incomplete trace data are detected.

```
  site   delta_bytes  delta_count   live_bytes  label
-----------------------------------------------------
     2         31488          246        32000  cache_put(): Node(...)
     4           300            3          300  new_site(): Buffer(...) (new)

4 site(s): 2 grew, 0 shrank, 2 unchanged, net 31788 byte(s)
```

Exit status `1` means at least one call site grew (a leak suspect) — usable as a CI gate.

See [resource_inspector/docs/README.md](resource_inspector/docs/README.md) for the full guide,
and [tigr_memprofile](https://github.com/conkiubebong/tigr_memprofile)'s docs for the snapshot
file format and where the numbers in it are expected to come from.

## Also usable as a library

`import resource_inspector` exposes `main(argv) -> int` if another Tigr program wants to embed
the same CLI dispatch instead of shelling out to the built executable.
