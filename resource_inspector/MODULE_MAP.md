# Module map

## Capabilities

Distribution `TigrResourceInspector` exposes `import resource_inspector` (the CLI's shared
core) and the executable entry point `cli/main.tg`.

| Capability | Public API | Verified targets |
| --- | --- | --- |
| CLI dispatch (`compare`, `show`, `--help`) | `main(argv: list[str]) -> int` | windows-x64 |

## Source ownership

| File | Owns |
| --- | --- |
| `resource_inspector/_cli.tg` | Argument parsing, command dispatch, exit status |
| `cli/main.tg` | The executable entry point (`sys.argv` -> `main` -> `sys.exit`) |

## Dependencies

- `tigr_memprofile` (`memprofile`): TMPROF parsing, diff, ranking, report text, growth-rate
  ranking/threshold filtering, JSON rendering. This project contains no allocation-record
  parsing or diffing logic of its own — it is a thin CLI shell over that library. Install it
  first: `daomai install tigr_memprofile`.
- `fs`, `sys` (standard library).
