---
title: CLI Reference
type: docs
weight: 5
---

Run the CLI with `go run ../digital-carrot/cmd/dc-dev` from a plugin repository, or install it.

## Common flags

| Flag | Used by | Meaning |
|------|---------|---------|
| `--repo DIR` | all | Path to the plugin repository. Defaults to the current directory. |
| `--repo-id ID` | all | Repository ID used in plugin IDs. Defaults to the origin URL, or `local.test/<dir>` when there is no origin. |

## `init-repo`

Creates `plugin-index.json` and a `tests/` directory with a README and `tests/dc-dev.d.ts`.

## `init-plugin <id>`

Scaffolds `<id>/manifest.yaml`, `<id>/plugin.js`, `<id>/README.md`, registers the plugin in
`plugin-index.json`, and writes `tests/plugins/<id>/<id>.test.js`.

## `validate`

| Flag | Meaning |
|------|---------|
| `--strict` | Treat warnings as errors. |
| `--format text\|json` | Output format. |

See [Validation](validation/).

## `test`

| Flag | Meaning |
|------|---------|
| `PATHS...` | Only run test files under these paths (relative to `tests/`). |
| `--run REGEX` | Only run tests whose ID (`<path>::<name>`) matches. |
| `--format text\|json\|junit` | Report format. JSON goes to stdout, logs to stderr. |
| `--output FILE` | Write the report to a file. |
| `--record` | Send HTTP requests to the real target and write cassettes. |
| `--live` | Send HTTP requests to the real target without recording. |
| `--credentials FILE` | Credentials key file for `--record`/`--live`. |
| `--no-write-back` | Don't write rotated tokens back to the credentials file. |
| `--platform ios\|android\|macos\|windows\|linux` | Report this platform instead of the host. |
| `--update-snapshots` | Rewrite snapshots instead of comparing them. |
| `--timeout DURATION` | Per-test timeout. Default `30s`. |
| `--verbose` | Print the app's debug logs and test console output. |

`--record` and `--live` cannot be used together.

JSON report shape:

```json
{
  "passed": 1,
  "failed": 0,
  "skipped": 0,
  "tests": [
    {"id": "functions/oura.steps.test.js::goal_met", "file": "functions/oura.steps.test.js",
     "name": "goal_met", "status": "pass", "durationMs": 21}
  ]
}
```

Exit codes:

| Code | Meaning |
|------|---------|
| `0` | Everything passed. |
| `1` | A test or validation failed. |
| `2` | Usage or setup error. |
