---
title: Plugin Tests
type: docs
weight: 3
---

Plugin tests run the real `plugin.js` against the real app. External data is either mocked (data
plugins with mocked outputs) or replayed from cassettes (HTTP).

## Data plugins

```js
test("replayed_count", (t) => {
  t.useCassette("cassettes/count.yaml");
  t.configurePlugin("counter", {});

  const ds = t.createDataSource("counter", "count", {});

  t.deepEqual(ds.run(), { count: 7 });
});
```

- `t.configurePlugin(id, config)` installs the plugin (if needed) and saves its config. Values from
  the credentials file win over the ones in the test.
- `t.createDataSource(pluginId, exportName, params)` creates a data source. The name is generated
  from the export's `instanceNameTemplate`, like the UI.
- `ds.run()` evaluates and returns the export's output. It throws if the data source has errors.
- `ds.errors()` returns the data source's message errors (`[]` when there are none).
- `ds.state()` returns the serialized data source, including `name` and `params`.

## HTTP: replay, record, live

HTTP is mocked at the `http.RoundTripper` layer, so the real header templating, base URLs, JSON
parsing and OAuth token injection all run.

| Mode | Flag | Behaviour |
|------|------|-----------|
| replay | (default) | Serve requests from a cassette. A request with no matching recording fails the test and never reaches the network. |
| record | `--record` | Send requests to the real target, scrub secrets, and write the cassette named with `t.useCassette`. |
| live | `--live` | Send requests to the real target without recording. |

A test that makes an HTTP request without `t.useCassette` fails the same way as an unmatched
request. Recordings that were already used still match, so repeated evaluations of the same request
need only one recording.

### Cassettes

```yaml
interactions:
  - request:
      method: GET
      url: https://todoist.com/api/v1/tasks/filter?query=all
      headers:
        Authorization:
          - <REDACTED>
    response:
      status: 200
      headers:
        Content-Type:
          - application/json
      body: |
        {"results": [], "next_cursor": null}
```

- The query is matched without regard to parameter order.
- Only the listed request headers are matched. `<REDACTED>` matches any value.
- A `*` in the URL path matches anything, which covers values the test can't predict (such as the
  local IP address).
- `unordered: true` at the top of a cassette allows recordings to be matched in any order.

### Recording

```bash
dc-dev test --record --credentials ~/todoist.credentials.yaml --run plugins/todoist
```

Recording scrubs:

- the `Authorization`, `Cookie`, `Set-Cookie` and `Proxy-Authorization` headers;
- query parameters and JSON fields whose names look like secrets (`token`, `secret`, `api_key`,
  `password`, `sid`, `code_verifier`);
- every string value from the credentials file.

All of them become `<REDACTED>`, which replay treats as a wildcard. Review the diff of any cassette
you commit.

### Credentials

```yaml
plugins:
  todoist:
    config:
      login:
        access_token: "..."
```

Pass the file with `--credentials`. It never goes in the repository (the plugins repo ignores
`*.credentials.yaml` and `credentials/`).

- `t.requireCredentials(id)` skips the test when the file has no entry for the plugin and the mode
  isn't replay. In replay the cassette is the source of truth.
- Rotated tokens (for example a single-use refresh token) are written back to the file in
  `--record`/`--live` mode. `--no-write-back` turns that off.

## Public APIs

```js
const res = t.callApi("habits", "checkIn", { habit: "read" }, { dataSource: ds });
t.deepEqual(res.messageErrors, null);
t.equal(res.response.streak, 5);
```

The call goes through `PluginAPICallAPI`, so the input schema is validated before the function runs
and the output schema afterwards. Schema failures appear in `messageErrors`; the call does not
throw.

## Widgets

```js
t.matchSnapshot("streak_widget", t.renderWidget({ dataSource: ds, widget: "streak_card" }));
```

`t.renderWidget` compiles the plugin widget bound to a data source and renders it through
`RenderWidgetAPI`. Expression errors are thrown. Interaction tests are out of scope.

## Capability-backed plugins

The harness provides the HTTP, OAuth and location capabilities.

```js
t.configurePlugin("location", {});
t.addLocation("gym", { name: "Gym", lat: 40.0, lng: -105.0, radius: 100 });
t.addLocationRecord("gym", "enter", Date.now() - 60 * 60 * 1000);
```

Records can be added between evaluations; the next `ds.run()` sees them.

## Enforcement plugins

```js
t.configurePlugin("pihole", { url: "http://pi.hole", password: "...", group_name: "digital_carrot" });
t.createBlock({ name: "Social media", carrots: { pihole: { wildcard: ["reddit.com"] } } });
t.evaluate();

t.deepEqual(t.pluginErrors("pihole"), []);
const added = t.http.requests().filter((r) => r.method === "POST");
t.equal(added[0].json.domain, "(\\.|^)reddit\\.com$");
```

`t.evaluate()` runs an evaluation, which also runs every enforcement plugin (as `ConfigApi.Update`
does on the device). `t.pluginErrors(id)` returns the plugin's errors, including enforcement
errors. Assert on `t.http.requests()` to see what the plugin sent.

## Platform

`dc-dev test --platform ios` (or `t.setPlatform("ios")`) makes the app report another platform for
the run (or for the rest of the test with `t.setPlatform`). This changes `ctx.platform` in
expressions and `csync.GetCurrentPlatform()`. There is no runtime check for a function definition's
`excludePlatforms` today; `validate` only checks that the values are valid platforms.

## Timing

Enforcement and data source functions use the production VM timeout, so a slow real target fails as
it would on a device.
