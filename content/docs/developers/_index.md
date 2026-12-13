---
title: Developer Guide

weight: 100
# prev: /
# next: docs/folder/
---
Digital Carrot plugins are very lightweight Javascript scripts that can fetch data to create goals, enforce goals by blocking apps or issue challenges that allow you to edit a commited configuration.

A basic plugin looks like this:

```
example/
├── manifest.yaml
├── plugin.js
└── README.md
```

## manifest.yaml

This is the heart of the plugin. It defines all of the plugin's metadata as well as the permissions that the plugin has on your system. A simple manifest looks like this:

```yaml
# Give the plugin a nice human readable name and description
name: Example Plugin
description: My exemplary example plugin

# Declare the minimum version of the app that this plugin can support
minimum_app_version: v1.2.0

# Imports is the a dictionary of things that will be imported into your plugin
# and will be accessible in your plugin.js. These are sort of like your standard
# programming language imports, but we put them in the manifest instead of the
# script to make it easier to review.
#
# By default plugin scripts are fully sandboxed. They have no filesystem access,
# no network access, no way to communicate to the ouside world. Nothing. Plugins
# must request permissions to do absolutely anything.
imports:
  # my_http_client is the key this import gets under input.imports in plugin.js.
  my_http_client:
    # httpClient corresponds to the http client capability.
    http_client:
      baseUrl: https://example.com

# data_plugin, enforcement_plugin and unlock_plugin define the type of plugin
# that we are creating. Only one of these is allowed

# Data plugins fetch data that you can use to create goals. A good example of this
# is the todoist plugin which fetches to-dos from the Todoist REST API.
data_plugin:
  # exports is a dictionary of function definitions that provide a set of data
  # for creating goals
  exports:
    example_function:
      name: My Example Function
      description: Multiplies two numbers together

      # param and output schema are keys to schemas in the "schemas" dict.

      # output_schema lets the app know what kind of data to expect from
      # the function
      output_schema: example_out

      # params_schema defines the parameters that the user must configure to
      # use the function
      params_schema: example_params

# Enforcement plugins let you block stuff. Usually apps and websites, but you can
# control anything with this.
# enforcement_plugin: {}

# Unlock plugins define a challenge that you need to complete in order to unlock
# your settings. A good example of this is entering a password.
# unlock_plugin: {}

# This corresponds to a schema in the "schemas" dict and defines the parameters
# that the user must configure for the plugin.
plugin_config_schema: my_config_schema

# This is a dictionary of JSON schemas.
schemas:
  my_config_schema:
    type_input: object
    properties:
      plugin_number:
        type_input: number
        title: A plugin wide number
        description: My plugin configuration
  example_params:
    type_input: object
    properties:
      function_number:
        type_input: number
        title: A function number
  example_out:
    type_input: object
    properties:
      multiplied:
        type_input: number
        title: Multiplied
        description: The plugin number multiplied by the function number
```

## plugin.js

Every function that the app calls receives a single `input` object:

```javascript
{
  context: {
    platform: "darwin",  // the platform running the plugin
  },
  config: {
    plugin: {},   // the plugin config (plugin_config_schema)
    local: {},    // this data source's config (the export's params_schema)
  },
  imports: {
    my_http_client: {},  // one entry per manifest import
  },
  args: {},       // extra arguments, e.g. blocks for enforcement
}
```

The javascript for this example plugin looks like this:

```javascript
// The function name (example_function) must match the key that we defined in
// data_plugin.exports.
//
// input.config.plugin corresponds to my_config_schema.
//
// input.config.local corresponds to example_params.
//
// input.imports.my_http_client is the http client declared in the manifest.
//
// This function MUST output an object that is valid according to its
// output_schema, in this case the "example_out" schema.
function example_function(input) {
  // We can use the http client declared in imports to make REST calls to
  // example.com. Note that the plugin can ONLY make API calls to the url
  // provided in the manifest.
  //
  // input.imports.my_http_client.get("/")

  return {
    multiplied:
      input.config.plugin.plugin_number * input.config.local.function_number,
  };
}
```

`context`, `config.plugin`, `config.local`, `imports` and `args` are always objects. Capabilities
are not globals: reach them only through `input.imports.<key>`. `console` is the only global; the
platform is on `input.context.platform`. See [capabilities](capabilties/) for what each import
provides.

| Function kind | `config.plugin` | `config.local` | `args` |
|---|---|---|---|
| Data export (`data_plugin.exports`) | plugin config | the data source params | `{}` |
| Public API (`public_apis`) | plugin config | the data source params, if called for one | the call's arguments |
| `enforce` (enforcement plugin) | plugin config | `{}` | `{ blocks: [...] }` |
| Custom save function | plugin config | `{}` | `{ data: ... }` |

### Type hints

`dc-dev generate-hints` reads `manifest.yaml` and its JSON schemas and writes a `hints.d.ts` next to
`plugin.js`, with types for every function, its inputs and its output. Reference it and annotate
each entry point:

```javascript
/// <reference path="./hints.d.ts" />

/** @type {ExampleFunctions["example_function"]} */
function example_function(input) { /* ... */ }
```

See [Type hints](write_a_plugin/type_hints/) for details.

## Schemas

We use a lightly modified version of [JSON Schema](https://json-schema.org/) to define
the outputs and parameters for functions in the app. Schemas are broadly used to do
two things:

**1. Define Forms**

This allows for plugins to request input from a user. A good example of this is the
schema we passed to `plugin_config_schema` above. The `plugin_config_schema` is used
to request configuration information when the plugin is installed. The schema we
defined in the example plugin will look like this:

![schema form example](/images/docs/developer/schema_example.png)

This type of schema is used for:

- Plugin settings
- Function settings
- Goal quickstart forms

**2. Define Goal Data**

The schema provided in the plugin manifest is used by the app to display variables
that are returned by our data source functions. The data from our example plugin
would look like this:

![schema data source example](/images/docs/developer/data_source_example.png)

## Testing your plugin

Every plugin repository can ship tests under `tests/`. `dc-dev` runs them against the real app: you
can mock data sources, replay HTTP from cassettes, and assert on goals, rules, passes, widgets and
enforcement requests.

```bash
dc-dev validate
dc-dev test
```

Start with [Testing plugins and functions](testing/), or jump straight to
[function tests](testing/function_tests/) and [plugin tests](testing/plugin_tests/).
