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

## Function groups

Group files (`functions/groups/<id>.yaml`, listed under `function_groups` in `plugin-index.json`)
must parse with no unknown fields, declare a `name` and a `type` (`FunctionType` enum:
`FUNCTION_TYPE_GOAL`, `FUNCTION_TYPE_RULE`, `FUNCTION_TYPE_SKIP_DAY` or
`FUNCTION_TYPE_GOAL_PASS`).

Each definition's `groups` map is checked against the group files:

- **Errors**
  - a repo-qualified group key (keys must be bare IDs; membership is closed to the same repo);
  - a membership naming a group that doesn't exist in the repository;
  - a member whose function type differs from the group's declared type;
  - duplicate option IDs within one definition's membership;
  - an option with an empty ID;
  - a group with no members;
  - malformed group YAML (unknown fields, etc.);
  - an index path pointing at a missing group file.
- **Warnings**
  - duplicate option IDs across different members of the same group;
  - duplicate option names across different members of the same group;
  - members of the same group whose `paramSchema`s differ.

## Index and tests

- Every `plugin-index.json` entry exists (`<path>/manifest.yaml` and `plugin.js`, or `<path>.yaml`
  for functions and function groups).
- Unindexed plugins produce a warning.
- `compatibility` entries in a checkout that isn't a git repository produce a warning, because
  compatibility versions need git.
- Every `*.test.js` file compiles.
- A `tests/` directory inside a plugin folder produces a warning: tests belong in the repository's
  top-level `tests/`.
