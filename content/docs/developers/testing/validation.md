---
title: Validation
type: docs
weight: 4
---

`dc-dev validate` checks a repository without running it. `dc-dev test` runs it first and stops on
errors.

```bash
dc-dev validate
dc-dev validate --format json
dc-dev validate --strict       # warnings count as errors
```

Output is `path:line: error: message`, or JSON with `--format json`. Exit code `1` means errors (or
warnings with `--strict`).

## Manifests

- Unknown fields are errors. Production loaders discard them, so a typo would otherwise vanish at
  runtime. The error carries the line and the field name.
- Every schema compiles, and every `ref: local://...` / `ref: plugin://...` resolves.
- Every `dataPlugin.exports` key, `publicApis` key, and `enforce` has a function of the same name
  in `plugin.js`. The script is loaded but the functions are not called.
- Every widget `expression` and `initState` parses as an expr expression.
- `checkEditCommitted` parses.
- `imports` declare a known capability type.
- Quickstarts produce a deprecation warning.

## Function definitions

- Unknown fields are errors.
- `expression`, `instanceNameTemplate`, `checkEditCommitted` and `uiConfig` widget expressions parse.
- `paramSchema` compiles.
- Each `requiredData` entry has exactly one of `plugin` or `customVariable`. A `plugin` entry points
  at an export that exists in this repository, a built-in, or the embedded main repository.
- `isOptional`, `expectedOutputSchema` and `allowMultipleSelect` belong under `customVariable`.
- `excludePlatforms` values are valid platforms.
- `quickstartMigration` points at an existing quickstart when the plugin still declares any.
  Quickstarts are deprecated, so a plugin with none only produces a warning if one is missing.

## Index and tests

- Every `plugin-index.json` entry exists (`<path>/manifest.yaml` and `plugin.js`, or `<path>.yaml`
  for functions).
- Unindexed plugins produce a warning.
- `compatibility` entries in a checkout that isn't a git repository produce a warning, because
  compatibility versions need git.
- Every `*.test.js` file compiles.
- A `tests/` directory inside a plugin folder produces a warning: tests belong in the repository's
  top-level `tests/`.
