---
title: Function Groups
type: docs
weight: 4
---

Some definitions do the same thing through different providers. For example, steps can come from
Apple Health or Garmin (`apple_health.walk_steps`) or from Oura (`oura.steps`), and tasks can be
finished in Todoist or Apple Reminders. Without a group, all of those definitions show up as
separate choices that look confusingly similar.

A **function group** is a creation-time menu over definitions that accomplish the same thing. The
user picks the group, then which option/provider inside it to use. Once the condition is created it
links to one function definition exactly like today: evaluation, installed checks, data-source
setup and commitment checks never look up groups.

## When to use a group

Use a group when several function definitions you ship in the same repository do the same thing but
are configured or backed differently. Do not create a group for definitions that are genuinely
different goals.

## The group file

Group metadata lives in `functions/groups/<id>.yaml`, listed in a new `function_groups` section of
`plugin-index.json`:

```json
{
  "plugins": {},
  "functions": {
    "todoist.complete_all": {"path": "functions/goals/todoist.complete_all"},
    "apple_reminders.no_overdue": {"path": "functions/goals/apple_reminders.no_overdue"}
  },
  "function_groups": {
    "tasks": {"path": "functions/groups/tasks"}
  }
}
```

```yaml
# functions/groups/tasks.yaml
name: Finish Tasks
shortDescription: Finish everything on your to-do list.
readme: |
  Pick the app you track your tasks in.
categories: []
question: Which one do you use?   # optional; hidden when omitted
icon:
  materialIcon: checklist
color:
  color: indigo
type: FUNCTION_TYPE_GOAL
```

- `name` is required.
- `type` is required and uses the `FunctionType` enum: `FUNCTION_TYPE_GOAL`,
  `FUNCTION_TYPE_RULE`, `FUNCTION_TYPE_SKIP_DAY` or `FUNCTION_TYPE_GOAL_PASS`. It is declared, not
  derived: members whose function type differs are ignored for this group and stay visible on their
  own unless another group claims them.
- `icon` and `color` are plain fields on the group (not `defaultIcon`/`defaultColor`); users never
  customize a group.
- `question` optionally adds a prompt above the option list; when omitted, no question is shown.
- The group has no member list. Its contents are whatever loaded definitions declare.

The index entry uses the same versioned path resolution as function definitions, including
`compatibility` entries.

## Membership and options

Each definition declares which groups it belongs to and the options it offers in each group:

```yaml
# functions/goals/todoist.complete_all.yaml
groups:
  tasks:
    options:
      - id: todoist
        name: Todoist
        description: Finish tasks tracked in Todoist.
        sort: 10
        icon:
          materialIcon: checklist
```

```yaml
# functions/goals/apple_reminders.no_overdue.yaml
groups:
  tasks:
    options:
      - id: apple_reminders
        name: Apple Reminders
        sort: 20
```

- Keys are **bare** group IDs of a group in the definition's own repository. Repo-qualified keys
  (for example `github.com/...:tasks`) are invalid.
- A definition may join multiple groups, with different options in each.
- Several options may point to the same definition (for example Apple Watch and Garmin both use
  `apple_health.walk_steps`). Options have no preset or override params.
- A membership with no `options` shows the definition itself as one option, using its name, short
  description and icon. That option's ID is empty.
- Options display in `sort` order (then name). Duplicate option IDs within one membership are an
  error; duplicate option IDs or names across members of one group produce warnings, as do members
  with different `paramSchema`s.

Membership is **closed to the repository**: a definition can only join a group defined in its own
repo. That prevents one repo from hiding another repo's definitions or placing itself inside another
repo's group under a misleading label. A third-party definition for the same task shows as its own
entry, or in a group its own repo defines.

## What users see

- A definition that names at least one loaded group is hidden from add-new lists (including the
  **More** list), and the group is shown instead. If all of its groups are unloaded (repo not
  installed, group removed), the definition appears on its own again.
- A group counts as installed if any member definition is installed. **More** lists groups rather
  than their members, and search matches the group name/description and option names (so searching
  "garmin" finds the steps group).
- If a group has more than one option, the user picks one (with the group's optional `question`
  above the list). A group with exactly one usable option skips the option page.
- Options whose definition doesn't run on this device are shown greyed out with the reason (and
  still count when deciding whether to ask which option). Deprecated definitions' options are
  hidden; a group with no usable options disappears.
- The saved-instance picker for a group combines saved instances across every member definition,
  including deprecated ones.
- The rule-action filter (block/allow) applies per option; a group shows when at least one option
  matches.
- Option rows show the plugin behind them and the usual "Will be installed" hint.

## `created_from`

When a condition is created from a group, the app stores which group and option it came from in
`Condition.created_from` (`{ group_id, option_id }`). Expressions and widgets can read it from the
instance:

```
self.instance.createdFrom?.optionId ?? ""
```

`created_from` **may be empty**. It is absent for migrated v1 conditions, conditions created
directly from a definition, and conditions rewritten by a 1.x client, and it is never backfilled.
Always use the safe `?.` form above, because protojson omits empty messages.

On creation, `created_from` is validated against the linked definition's declared membership: the
group must exist on the definition and, when the membership declares options, the option ID must be
one of them. Invalid values are a validation error. Editing a condition keeps the stored value
unless `link` changes (which clears it); a stored value that no longer resolves (option or group
removed later) never errors on edit.

## Inspecting groups

`dc-dev groups` prints every group with its options in resolved order and the definitions and
plugins behind them:

```text
github.com/digital-carrot-app/plugins:tasks: Finish Tasks [goal]
  todoist | Todoist → github.com/digital-carrot-app/plugins:todoist.complete_all (github.com/digital-carrot-app/plugins:todoist)
  apple_reminders | Apple Reminders → github.com/digital-carrot-app/plugins:apple_reminders.no_overdue (apple_reminders)
```

Deprecated members are listed as `(deprecated, hidden)`.

In the app, the group page shows the same list: description, readme and each option with its
plugin and "Will be installed" hint.
