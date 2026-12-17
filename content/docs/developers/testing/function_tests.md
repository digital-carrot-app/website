---
title: Function Tests
type: docs
weight: 2
---

Function definitions are pure logic on top of data sources, so their tests use mocked data. Data
sources have a contract: at runtime the app guarantees that a plugin's output matches its export's
`outputSchema`. Function tests are written with that assumption.

## Mocking data

`t.mockData(pluginId, exportName, spec)` replaces a plugin's export for the rest of the test. The
output is validated against the export's `outputSchema` as soon as it is declared, so a typo in a
fixture fails where it is written.

```js
t.mockData("oura", "activity_summary", {
  output: { steps: 6000, active_calories: 0, distance: 0 },
});
```

Every property in the output schema must be present, just as at runtime. A property declared with
`allowNull: true` may be `null`.

Short IDs resolve against the repository's `plugin-index.json`; built-in IDs such as
`manual_goal` work as-is. A plugin you are not testing comes from the embedded main repository.

### The states valid data can still be in

| Spec | Behaviour |
|------|-----------|
| `{ output: {...} }` | The plugin returns the data. |
| `{ error: "message" }` | The data source reports the error; goal expressions see missing variables. |
| `{ noData: true }` | The data source produced nothing. There is no distinct `MissingData` status today: like a plugin error, the goal result carries errors instead of a status. |
| `{ match: {params}, output: {...} }` | The mock only applies when the data source params match. Multiple specs per export are allowed; a later spec with the same `match` replaces the earlier one. |

Calling `t.mockData` again with new data after an evaluation re-runs the goal with the new output.

## Creating instances

```js
const goal = t.createFunction("oura.steps", { params: { steps: 5000 }, name: undefined });
```

`createFunction` writes a function instance through `FunctionInstanceAPI` with a link to the
definition. The instance type (goal, rule, passes, skip-day) comes from the definition. Leave `name`
out to let `instanceNameTemplate` generate it.

To test an option-specific branch, pass the function group and option the instance came from:

```js
const goal = t.createFunction("oura.steps", {
  params: { steps: 5000 },
  createdFrom: { group: "steps", option: "oura" },
});
t.equal(goal.state().createdFrom.groupId, "local.test/myrepo:steps");
t.equal(goal.state().createdFrom.optionId, "oura");
```

`group` is a short or full group ID. `option` may be omitted for memberships that declare no
options. An invalid group or option fails the test with the serializer's `created_from` validation
error.

### Data sources

Required data sources are created automatically from the definition's `requiredData`:

```js
const ds = goal.dataSources().activity_summary;
t.equal(ds.pluginId, "github.com/digital-carrot-app/plugins:oura");
t.equal(ds.functionId, "activity_summary");
t.equal(ds.name, "Steps");
```

The map is keyed by the `requiredData` key, never by the generated data source ID (those have random
suffixes).

### Linked functions

Passes and skip-day functions are linked to a goal and evaluated through it:

```js
const pass = t.createFunction("pass_for_double", {});
const goal = t.createFunction("oura.steps", { params: { steps: 100 }, passes: [pass.id] });

const linked = goal.evaluate().linkedFunctions[pass.id];
t.deepEqual(Object.keys(linked.passes.earnedPass), ["2x-goal-multiplier"]);
```

`linkedFunctions` is keyed by the linked instance ID.

## Reading results

```js
const result = goal.evaluate();

result.goal.status        // Failed, Passed, Error, Skipped
result.goal.result        // boolean
result.progress.badge     // numerator / denominator, progress text
result.rule.isActive      // rules
result.rule.deactivateAt  // rules return a timestamp or false
result.skipDay.skipToday  // skip-day functions
result.passes.earnedPass  // passes functions
result.hooks              // setHook calls from the expression
result.messageErrors      // expression or data source errors
```

Other helpers: `goal.state()` (the whole instance), `goal.name()`, `goal.widgets()` (the compiled
`uiConfig`), `goal.analyze(expression)`, `goal.edit(params)`, `goal.delete()`.

A rule that returns a timestamp only sets `deactivateAt`; `activateAt` stays `null`.

## Commitment edits

`goal.checkEdit(params)` turns on commitment for the instance, dry-runs the edit and returns
`"allow"`, `"warn"` or `"challenge"`:

```js
test("fewer_passes_warns", (t) => {
  const passes = t.createFunction("passes_per_month", { params: { num_passes: 3 } });
  t.equal(passes.checkEdit({ num_passes: 2 }), "warn");
});
```

The harness creates a committed block that locks the instance (with a password unlock mechanism) and
then writes the edited instance. The dry run is not saved, so use one edit per test.

## Widgets

`goal.widgets()` returns the instance's compiled `uiConfig` widgets after evaluation. Compare it with
a snapshot:

```js
goal.evaluate();
t.matchSnapshot("ui_widgets", goal.widgets());
```

Interaction tests (click, change state, re-render) are out of scope: the actions run in Dart.

## Time

There is no injectable clock yet. Time-dependent functions are tested against the real clock, with
expectations computed in JavaScript:

```js
const MONTHS = ["January", ..., "December"];
const thisMonth = MONTHS[new Date().getMonth()];
```

Tests that depend on the current day or month can fail at a boundary. Keep the expectation
computation in the test file so it is obvious why.
