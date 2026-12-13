---
title: Type Hints
type: docs
weight: 3
# prev: /
# next: docs/folder/
---

`dc-dev` can generate TypeScript declarations for your plugin. They give you autocompletion and
type checking in editors such as VS Code, and catch mistakes like reading the wrong config field or
returning the wrong output shape.

## Generate the hints

Run this from your plugin repository:

```bash
dc-dev generate-hints
```

It reads every plugin's `manifest.yaml` and JSON schemas and writes a `hints.d.ts` in each plugin
directory. Pass one or more plugin IDs to update only those plugins:

```bash
dc-dev generate-hints todoist oura
```

An ID that isn't listed in `plugin-index.json` still works when `<id>/manifest.yaml` exists, so a
template such as the `example` plugin can keep hints without being published in the plugin store.
`dc-dev generate-hints example` and `dc-dev generate-hints --check example` both work.

The hints file declares:

- `input.context`, the runtime platform,
- `input.config.plugin`, the plugin configuration schema,
- `input.config.local`, the data source's params schema,
- `input.imports`, with one typed entry per manifest import,
- `input.args`, for public APIs, `enforce` and custom save functions,
- the output, public API and save result types, and
- a `<Prefix>Functions` interface with one entry per function the app calls.

The hints only describe the input object and the functions declared in `manifest.yaml`; `dc-dev`
does not scan `plugin.js`. Plugin-internal state (such as a cached client) should stay local to the
function that uses it, or be declared with a plain `var` at module scope — a bare `var x;` is enough
for `tsc --checkJs`, no annotation is needed.

Regenerate the file whenever `manifest.yaml` or any of its schemas changes. `hints.d.ts` is
generated, so don't edit it by hand.

## Use the hints

Reference the file at the top of `plugin.js` and annotate each entry point with its function type:

```javascript
/// <reference path="./hints.d.ts" />

/** @type {TodoistFunctions["tasks"]} */
function tasks(input) {
  var http = input.imports.http;
  http.setOauth(input.imports.auth.auth(input.config.plugin.login));

  var res = http.get("/api/v1/tasks/filter?query=" + input.config.local.query);
  return {
    pending_tasks_count: res.body.json.results.filter((t) => !t.checked).length,
  };
}
```

The repository's `jsconfig.json` (written by `dc-dev init-repo`) includes every `*.js` and
`*.d.ts`, so editors apply `hints.d.ts` even without the reference line. Keep the line anyway: it
is what makes a one-file `tsc --allowJs --checkJs --noEmit plugin.js` see the hints.

With those two lines, `input.config.plugin.login` and `input.config.local.query` are typed from the
manifest, `input.imports.http` and `input.imports.auth` are typed from `imports`, and the return
value is checked against the export's `output_schema`. `<Prefix>` is the plugin ID in PascalCase:
`todoist` → `Todoist`, `my-plugin` → `MyPlugin`.

The annotations are ordinary JSDoc, so they work with `tsc --allowJs --checkJs --noEmit` too, for
example in CI:

```bash
tsc --allowJs --checkJs --noEmit --target es2021 todoist/plugin.js
```

### Exports that share a browser global name

TypeScript's DOM lib declares a few globals such as `location`, `name`, `status`, `open` and
`close`. A top-level `function location(input)` then reports "Duplicate identifier". Give the
function a non-global name, annotate it, and install it on `globalThis`:

```javascript
/** @type {LocationFunctions["location"]} */
function location_export(input) { /* ... */ }

globalThis["location"] = /** @type {any} */ (location_export);
```

The script still defines the `location` export at load time, so validation and the app find it.

## Check for stale hints in CI

`dc-dev generate-hints --check` writes nothing. It compares every checked-in `hints.d.ts` with the
manifest and exits `1` if one is missing or out of date, so a pull request can't forget to
regenerate it:

```bash
dc-dev generate-hints --check
```

It exits `0` when everything is up to date, `1` when a file is stale, and `2` for a bad plugin ID
or repository path.
