---
title: Writing Tests
type: docs
weight: 1
---

A test file is plain JavaScript. It runs in its own sandboxed VM (a `goja` runtime) with no
`require`, no filesystem access and no network. The only globals are the test registration
functions, `console`, and the `t` object each test receives.

## Registering tests

```js
test("goal_met", (t) => {
  // ...
});

test.skip("not_supported_yet", (t) => {
  // reported as skipped
});

beforeEach((t) => {
  // runs before every test in the file
});

afterEach((t) => {
  // runs after every test, even after a failure
});
```

A thrown error or a failed assertion marks the test as failed with the message and the JavaScript
stack. Each test has a timeout (`--timeout`, 30s by default) that interrupts a hung test.

## The `t` object

### Assertions

| Method | Behaviour |
|--------|-----------|
| `t.equal(a, b, msg?)` | `a === b` |
| `t.notEqual(a, b, msg?)` | `a !== b` |
| `t.deepEqual(a, b, msg?)` | recursive object and array comparison |
| `t.ok(value, msg?)` / `t.notOk(value, msg?)` | truthiness |
| `t.throws(fn, /re/, msg?)` | the function must throw, and the message must match |
| `t.fail(msg?)` | fail immediately |
| `t.skip(msg?)` | mark the test as skipped and stop it |
| `t.matchSnapshot(name, value)` | compare with a saved snapshot |
| `t.fixture(path)` | read a JSON, YAML or text fixture |

Assertions are implemented in the test VM, so comparisons behave like JavaScript: numbers compare
by value whether they came from JSON or from a Go value.

### Asserting on values returned by the app

Values returned by the harness are protojson objects with lowerCamel field names and enums as
strings:

```js
const result = goal.evaluate();
t.equal(result.goal.status, "Passed");       // Failed, Passed, Error, Skipped
t.equal(result.rule.isActive, true);
t.equal(result.passes.earnedPass, {});       // note: the proto field is earned_pass
```

Fields that are unset are present with their zero value (`null`, `false`, `0`, `""`) because the
harness serializes with `EmitUnpopulated`.

## Fixtures

`t.fixture(path)` reads a file relative to the test file's directory. It must stay inside `tests/`;
paths that escape it (including through symlinks) are rejected. The file is parsed as JSON first,
then YAML, and returned as a string if neither parses.

```js
const tasks = t.fixture("fixtures/tasks.json");
```

## Snapshots

`t.matchSnapshot(name, value)` compares a value with
`tests/__snapshots__/<test file>/<test name>/<name>.json`. Use it for large, stable output such as a
compiled widget tree or a rendered plugin widget. Generated IDs (function instances and data
sources) are replaced with `<id>` so snapshots stay stable.

- The first run fails with "snapshot does not exist".
- `dc-dev test --update-snapshots` writes or rewrites snapshots. Review the diff before committing.

## Console output

`console.log` and friends write to stderr. `--verbose` also turns on the app's debug logs.

## Options are strict

Option objects passed to the harness are decoded into Go structs with unknown fields rejected. A
typo fails the test and names the key:

```js
t.createFunction("oura.steps", { bogus: true });   // fails: unknown field "bogus"
```

## Next

- [Function tests](function_tests/) - mocked data, data sources, commitment edits, widgets.
- [Plugin tests](plugin_tests/) - HTTP cassettes, credentials and enforcement plugins.
