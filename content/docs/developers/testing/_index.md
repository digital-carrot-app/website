---
title: Testing Plugins and Functions
type: docs
weight: 3
next: writing_tests/
---

`dc-dev` runs a repository's tests against the real Digital Carrot app. The app is built with the
same constructor the integration tests use (`apitest.New`), so plugins and function definitions are
loaded from the working tree and every call goes through the normal `CarrotAPI` requests. The test
harness does not reimplement evaluation, data source creation or widget rendering.

## Layout

Everything a test needs lives under the repository's top-level `tests/` directory. Keeping tests in
one directory means a sparse clone can leave them out, and the plugin loader never reads them.

```
jsconfig.json                     # editor project: includes every .js and .d.ts
tests/
  dc-dev.d.ts                     # TypeScript declarations for the test API
  functions/oura.steps.test.js
  plugins/todoist/tasks.test.js
  plugins/todoist/cassettes/tasks_all.yaml
  plugins/todoist/fixtures/tasks.json
  __snapshots__/functions/oura.steps.test.js/widgets_render/ui_widgets.json
```

- A test file is any `*.test.js` file under `tests/`.
- The layout below `tests/` is a convention: `functions/` for function definitions and
  `plugins/<id>/` for plugins.
- A test's ID is `<path relative to tests/>::<test name>`, for example
  `plugins/todoist/tasks.test.js::counts_finished_and_pending_tasks`. `--run` matches it with a
  regular expression.
- `dc-dev init-repo` writes `plugin-index.json`, `jsconfig.json`, `tests/README.md` and
  `tests/dc-dev.d.ts`. The `jsconfig.json` puts every `.js` and `.d.ts` in one editor project, so
  editors show the test API and every plugin's generated hints without extra annotations.

## Running

From the repository root:

```bash
dc-dev validate
dc-dev test
dc-dev test --run plugins/todoist
dc-dev test --format junit --output /tmp/dc-dev.xml
```

`test` runs `validate` first and stops on errors. Exit codes:

| Code | Meaning |
|------|---------|
| `0` | Everything passed (skips count as success). |
| `1` | A test failed or validation found an error. |
| `2` | A usage or setup error, for example a missing repository. |

Tests run one at a time, in a fresh `ConfigApi` per test with its own storage directory and plugin
checkout. Mocks and cassettes are declared inside the test, so tests are independent.

## CI

Plain `dc-dev test` needs no network: HTTP is replayed from cassettes and function data is mocked.

```bash
cd path/to/plugins
go run ../digital-carrot/cmd/dc-dev validate
go run ../digital-carrot/cmd/dc-dev test --format junit --output dc-dev.xml
```

Do **not** run `--record` or `--live` on untrusted pull requests: the PR's `plugin.js` would run with
the credentials you pass and can make arbitrary HTTP requests.

## Next

- [Writing tests](writing_tests/) for the test VM, the `t` object, assertions, fixtures and
  snapshots.
- [Function tests](function_tests/) for mocked data, data sources, commitment edits and widgets.
- [Plugin tests](plugin_tests/) for cassettes, record/replay/live and enforcement plugins.
- [Validation](validation/) for the checks `dc-dev validate` runs.
- [CLI reference](cli_reference/).
