# 0115. Camera profile commands with the user's editor

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

0098 gives commands as the thing, then the action, then the name, and 0099 plans a full-screen editor in the terminal for profiles, whose look is still to be chosen in rounds of mockups. Since then a profile is read and written whole (0114) and its model gives a JSON Schema (0101). Editors such as VS Code use a schema to complete fields, explain them and mark mistakes while the user types, which is most of what the planned editor was for.

## Decision

The order of 0098 and its long names stay: `camera-profile`, `project`, `dataset`, `dataset-format` (0108). `syren camera-profile` has these actions:

| Action | What it does |
|---|---|
| `list` | Every profile, built in and custom, with maker and model, and broken files with their errors |
| `show NAME` | Prints one profile as JSON |
| `check NAME or PATH` | Checks one profile or a file and prints each error with its place. `list` already shows every broken file |
| `create NAME [--from NAME]` | Writes a new profile, empty or a copy of another, and opens it in the user's editor |
| `edit NAME` | Opens one of the user's profiles in their editor. A built-in one is refused, with the `create --from` command to use instead |
| `delete NAME` | Removes one of the user's profiles after asking, as 0098 says |
| `dir` | Prints and opens the folder of the user's profiles, as 0098 says |
| `schema` | Writes the JSON Schema of a profile to `camera_profiles/`, one folder above the user's profiles |
| `from-photo PATH` | Prints what `read_photo` (0114) finds in a photo, ready to paste |

`create` and `edit` work on a draft copy. The editor is the one in `VISUAL` or `EDITOR`, else VS Code when it is installed, which is started so that the command waits for it to close. When it closes, the draft is checked: a valid draft replaces the profile, and an invalid one prints each error with its place and asks to open the editor again or to throw the draft away. The profile itself is never left broken. An editor that cannot be waited for leaves the draft and names the `check` command to run.

The place of an error is the name of the value, such as `lenses.main.f_number`. Text that is not JSON gives its line and column. A line for every error was rejected, because it needs another JSON parser, and an editor that reads the schema already marks most mistakes.

Every profile file starts with a `$schema` key that points to the schema, so an editor finds it without setup. The model accepts that key. The user's profiles are in `camera_profiles/custom/` and the schema is one folder up, because beside them it would be listed as a broken profile.

Names of profiles, projects and dataset formats complete with the Tab key in PowerShell, bash, zsh and fish, through the shell completion of Typer, which `syren setup` offers to install. A command that needs a name and runs in a terminal without one shows a list to pick from, as `syren setup` does. Without a terminal, a missing name is an error.

`syren version` becomes the flags `--version` and `-v`.

This replaces 0099 for now: its full-screen editor becomes a later choice, to be built only if people need more than their own editor.

## Consequences

A person makes a profile in the editor they know, with completion and checks while typing in editors that read JSON Schema. Others get the check when the editor closes. `project` and `dataset-format` get the same actions as they are built, and deleting a project waits for a decision on how to keep it safe (0098).
