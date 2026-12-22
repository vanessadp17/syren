# 0100. Packages in levels that import one way

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Most modules lie side by side in `src/syren/`, and code is split by the way it is reached (`tools/`) and by where it runs (`blender_side/`), not by what it is about. The camera alone is spread over `optics.py`, `profiles.py`, `shots.py`, `tools/camera.py`, `tools/profiles.py`, `tools/shots.py`, `blender_side/camera.py` and parts of `inspect.py` and `render.py`.

Imports also go in every direction. `shots.py` and `rendering.py` are meant to be free of MCP (0076, 0080), but take `Mm`, `Pct` and `check_close` from `syren.tools`, the package of MCP tools. `dataset/layouts.py` and `dataset/layout_library.py` take `PLAIN_NAME` and `find_files` from `syren.profiles`, so datasets depend on camera profiles. `cli.py` takes a hint text from `tools/basic.py`. A change in one place can therefore break a place that should not know about it.

## Decision

Code is grouped by concept into packages, and the packages sit on levels. A module imports only from its own level or a lower one, never from a higher one.

| Level | Packages | Holds |
|---|---|---|
| 4. Ways in | `_mcp`, `_cli`, later `client` and `server` (0070) | `_mcp` and `_cli` turn outside input into typed requests, call an operation and return its result. `server` makes frames available and `client` fetches them (0102). No logic of their own |
| 3. Operations | `operations`, with one module per concept named for it, such as `operations/camera_operations.py` | What a caller can do: create a camera, render. Uses the core and the engine |
| 2. Core | `camera`, `scene`, `project`, `record`, `render`, `dataset` | Models and pure functions, and the few modules that read their files. No MCP, no Typer, no engine |
| 1. Engine | `engine` (bridge, and `blender_side` as before) | Sends code to Blender and reads answers. Knows no concept above it |
| 0. Foundation | `config`, `units` (`Mm`, `Px`, `check_close`), `named_files` (name rules and the file finder), later `ring` (0074) | Uses nothing of syren. All but `ring` are used by everything |

Each top-level package sits on exactly one level, so the rule can be checked by the first part of a module's name. The levels alone are not enough, because they allow every import that goes down: `camera` must not import `engine`, although the engine is lower. What each package may import is therefore an explicit list in `docs/architecture/overview.md`. It follows the levels, has no cycle, and an import that is not on it is refused. Something two packages of one level both need moves down a level instead: the name rule and the file finder that datasets take from profiles go to the foundation, and so does the check of project and dataset names that datasets take from projects. Ways in never import each other, except that `_cli` starts the MCP server and `server` can offer MCP beside its frames (0070). They do not import the engine either: operations have a function that makes the connection. The MCP server and the commands are private, so their packages start with an underscore, as `_pytest` does: no program has a reason to import them, since it calls the operations, and the underscore says so at every import. The client and the server are for programs, so they have none.

Packages are flat, as in large Python libraries: one or two levels deep, one module per idea with its functions and models, and no interfaces, factories or service classes until a second implementation needs one. Levels are not folders. Grouping by layer first, with folders such as `domain/` and `adapters/` and a concept inside each, was rejected: it is the habit of Java projects, it doubles the depth of every import, and a test on the first part of a module's name already keeps the levels.

`blender_side/` keeps its rule: each module is self-contained, with only the standard library and `bpy`, because it is sent to Blender as source.

A unit test reads the imports of every module with `ast` and fails on one that is not on the list. It needs no new dependency. `import-linter` checks the same rules from a contract in `pyproject.toml`, but cannot say that `blender_side` uses only the standard library and `bpy`, so a test of our own is needed anyway. It is worth another look if the rules outgrow one screen.

Operations have a package of their own, because they are not about one concept: rendering into a dataset needs camera, render, dataset and the engine at once, and is the one place where render and dataset meet (0110). Placing operations inside each concept was rejected, and so were vertical slices, in which each concept also holds its MCP tools and commands. A skeleton of each, checked by the import test, showed why. In both, the render package imports dataset and the engine, camera and render span two levels, and the rule can only be checked by the names of files. With slices the core also cannot be loaded without MCP and Typer. A facade that presents the operations to programs, such as `syren.cameras.create(...)`, is not a place for them, and could be added on top of this package. The comparison is in `docs/architecture/operations-placement.md`.

This replaces the placement of shared types in `tools/__init__.py` from 0033 and the rule of 0082 that everything else stays where it is. The public modules of 0082 stay.

## Consequences

Each concept is found in one package, and the import test shows a wrong dependency at once. A new dependency between packages is a change to the list, so it is made on purpose. Moving the modules changes many imports and the paths that tests patch, so the moves come first and change no logic. Branches that edit the moved files have to be rebased.
