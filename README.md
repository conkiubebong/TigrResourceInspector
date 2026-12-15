# tigr-resource-inspector

Tigr Resource Inspector: a standalone CLI application that diagnoses memory/resource leaks in
any Tigr program (UMDH-like), by comparing before/after allocation-record snapshots and
ranking the leaks by call site.

This application has no allocation-record logic of its own: it is a thin CLI shell over
[tigr_memprofile](https://github.com/conkiubebong/tigr_memprofile), which defines the TMPROF
snapshot file format and the diff/report logic. Install that module first.

## Install

```sh
daomai install tigr_memprofile
daomai install tigr_resource_inspector
```

## Build the CLI

```sh
daomai build cli/main.tg --path . --release -o resource-inspector
```

## Quick start

```sh
./resource-inspector compare before.tmprof after.tmprof --top 20
```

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
