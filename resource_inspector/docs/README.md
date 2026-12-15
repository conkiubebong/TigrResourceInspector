# tigr-resource-inspector documentation

- [Usage](usage.md): the `compare` and `show` commands, options, exit status, example output

## What this is

`tigr-resource-inspector` is a standalone Tigr CLI application: the UMDH-style "which call
site is leaking" workflow for any Tigr program. It compares two allocation-record snapshot
files (the [TMPROF format](https://github.com/conkiubebong/tigr_memprofile)) taken at
different points in a profiled run and reports which call sites grew.

All the file-format, diff and report logic lives in the `tigr_memprofile` library
(`import memprofile`); this project is the CLI shell on top of it — argument parsing, command
dispatch, exit status. It has no allocation-record parsing of its own.

## Where the snapshot files come from

Neither this project nor `tigr_memprofile` reads process memory or instruments an allocator —
see `tigr_memprofile`'s own `docs/file-format.md`. Until a debug-profile build of the Tigr
compiler exists that exports TMPROF files directly, build snapshots by hand (for testing, or
to validate the CLI itself):

```tigr
from memprofile import Snapshot, Site, write_file

s: Snapshot = Snapshot()
s.sites.append(Site(1, "app_frame(): list(...)", 120, 118, 15360, 15104))
write_file("before.tmprof", s)
```

## Testing

```sh
daomai run --path . tests/test_resource_inspector.tg
```

## Platforms

Verified on Windows x64.
