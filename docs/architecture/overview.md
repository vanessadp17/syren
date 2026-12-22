# Architecture overview

How the code of `src/syren` is divided, and which part may use which. The reasons are in the ADRs named in brackets. This is the concept: the names of modules, classes and functions are settled in the design, and both may change as the design shows a better way.

## Levels

Every top-level package sits on one level. A module imports from its own level or from a lower one, never from a higher one, and only from the packages that the [list](#what-may-import-what) gives it (0100).

Packages are flat and named for their concept, as large Python libraries are: one or two levels deep, a module holds the related functions and models of one idea, and plain functions are the norm. Levels are a rule on imports, checked by a test, not folders: there is no `domain/` or `adapters/` folder. There are no interfaces, factories or service classes; a test passes a fake where code expects the real thing.

```mermaid
flowchart TB
    subgraph L4["Level 4: Ways in"]
        mcp["_mcp<br/>server and tools"]
        cli["_cli<br/>commands"]
        client["client<br/>fetches frames, later (0070)"]
        server["server<br/>makes frames available, later (0070)"]
    end
    subgraph L3["Level 3: Operations"]
        operations["operations<br/>camera_operations.py, render_operations.py, ..."]
    end
    subgraph L2["Level 2: Core"]
        render["render"]
        dataset["dataset"]
        record["record"]
        camera["camera"]
        scene["scene"]
        project["project"]
    end
    subgraph L1["Level 1: Engine"]
        engine["engine<br/>connection, Blender code"]
    end
    subgraph L0["Level 0: Foundation"]
        foundation["config, units, named files"]
        ring["ring<br/>frames in shared memory, later (0074)"]
    end

    mcp --> operations
    cli --> operations
    cli -. starts and registers .-> mcp
    client & server --> render & record & ring
    server -. can offer .-> mcp
    operations --> render & dataset & record & camera & scene & project
    operations --> engine
    render --> record & camera & scene
    dataset --> record
    engine --> ring
    L2 --> L0
    L1 --> L0
```

| Level | Package | Holds | Must not |
|---|---|---|---|
| 4 | `_mcp` | The MCP server and one module of tools per concept. A tool turns JSON into a typed request, calls one operation and returns its result, with the text that explains it to the AI | hold rules, talk to the engine |
| 4 | `_cli` | The commands, one module per thing (0115), and the steps shown in the terminal | hold rules, talk to the engine |
| 4 | `server` | Later: makes the frames of a run available to other machines (0070, 0102) | call an operation |
| 4 | `client` | Later: fetches frames, from the ring on the same machine or else from a server (0070, 0102) | call an operation, create anything or start a run |
| 3 | `operations` | What a caller can do, as plain functions such as `create_camera(engine, settings, request)` (0102), and `connect_engine(settings)`, which makes the connection for the ways in. Models turn into plain values for the engine here, and its answers back into models (0101). Each does the whole job: reads what it needs from the engine, uses the core, writes, reads back and checks | be imported by the core |
| 2 | `camera` | The camera settings and state, optics, frame, aim, pose, and the `profile` package with profiles and their files (see [camera.md](camera.md)). Only `profile/profile_files.py` and `profile/photo_reader.py` read files | import the engine; import `profile_files` or `photo_reader` from its pure modules |
| 2 | `scene` | Objects, shapes, materials and lights, imported models, labels | import the engine |
| 2 | `project` | A project: its folder, `.blend` and manifest | |
| 2 | `record` | The public record of an image and its truth, with a camera model of its own (0110) | import any other package of the core |
| 2 | `render` | The models of a render and of a frame, which are public. Render settings, image size and detail (0109), image formats, enlarging, label masks and boxes from the object mask, building a record from what the engine reports, and variations: the edits of a camera for each shot of a run (0107) | import dataset |
| 2 | `dataset` | Dataset formats (0108), writing a record into a dataset, splits, the lock, index and samples | import render |
| 1 | `engine` | The connection to Blender, the code that is sent to it, and finding and installing Blender and the add-on. `engine/blender_side/` stays self-contained, with only the standard library and `bpy` | import anything above it |
| 0 | `config`, `units`, `named_files` | Settings and folders; millimetres, pixels, percent and degrees, `PixelResolution` (width and height in pixels), and comparing numbers read back; finding built-in and custom files by name, with the rule for names and uniqueness (0106), and the check of project and dataset names | import anything of syren |
| 0 | `ring` | Later: the frames of a live run in shared memory, each with its record as bytes (0074, 0110). Internal, with only the standard library | import anything of syren |

Operations have a package of their own and are not placed inside the concepts, because one operation often needs several of them, such as rendering into a dataset. The four ways that were compared, with a diagram and an import test of each, are in [operations-placement.md](operations-placement.md).

Values travel as typed, frozen models from the way in to the engine, and turn into plain dicts only at the engine boundary, in `operations` (0101).

## What may import what

An import that is not on this list is refused, also when it goes down a level. *Foundation* is `config`, `units` and `named_files`.

| Package | May import |
|---|---|
| `config`, `units`, `named_files`, `ring` | nothing of syren |
| `engine` | foundation, `ring` |
| `camera`, `scene`, `project` | foundation |
| `record` | foundation |
| `render` | `record`, `camera`, `scene`, foundation |
| `dataset` | `record`, foundation |
| `operations` | the core, `engine`, foundation |
| `client` | `render`, `record`, `ring`, foundation |
| `server` | `render`, `record`, `ring`, foundation, and `_mcp` for its `mcp=True` (0070) |
| `_mcp` | `operations`, the models of the core, foundation |
| `_cli` | the same, and `_mcp` to start and register it |

`syren/__init__.py` holds only the version, which any module may read.

## What is public

Python lets a program import any module, so what may be used from outside is a list (0082). A name is public when it is in the `__all__` of one of these:

| Module | Public |
|---|---|
| `syren.operations` | The operations, under the same names: `from syren.operations import create_camera` is the function in `operations/camera_operations.py` (0102) |
| `syren.render` | The models of a render and of a frame, and the generators of variations (0102, 0107) |
| `syren.record` | The record of an image (0110) |
| `syren.dataset` | `Render` and `default_layout`, which dataset scripts use (0082) |
| `syren.server`, `syren.client` | Later: making frames available and fetching them (0070, 0102) |

`_mcp` and `_cli` are not public: they are ways in for people and the AI, and a program calls the operations instead. The underscore says so at every import, and editors leave them out of completion. The `syren` command, its subcommands and `python -m syren` do not change; only the entry point in `pyproject.toml` becomes `syren._cli:app`. Everything else can change in any release. Inside syren, a module imports the module it needs directly, such as `from syren.camera.aim import solve_aim_rotation`, and never through these lists.

## Nothing the AI can do is lost

Moving the jobs of the tools into `operations` changes where code lives, not what the AI can do. These rules hold:
- Every tool of today has an operation that does at least as much, as the table below shows. A tool that is removed is replaced by one that covers it.
- A tool passes every argument through and returns the whole result of its operation. It never narrows either.
- Errors keep their reasons. An operation raises an error that says what is wrong and how to fix it, and the tool passes it on unchanged.
- `execute_blender_code` stays: it runs any Python in Blender for whatever no tool covers.
- Asking the user stays in the tool, because only the way in can talk to them. When `new_project` or `open_project` would replace a scene with objects, the tool asks through MCP, as now, and passes the answer to the operation as an argument. The CLI asks in the terminal, and a program passes the answer itself.

| Tool now | Operation |
|---|---|
| `ping`, `blender_status`, `execute_blender_code` | `operations.engine_operations` |
| `list_objects`, `get_object`, `create_object`, `move_object`, `rotate_object`, `delete_object`, `clear_scene`, `import_model`, `set_material`, `add_light` | `operations.scene_operations` |
| `new_project`, `open_project`, `save_project` | `operations.project_operations` |
| `list_cameras`, `create_camera`, `edit_camera` | `operations.camera_operations` |
| `render_camera`, `render_shots`, `orbit_shots` | `operations.render_operations`: `render` with variations and `dry_run` (0107) |
| `list_profiles`, `save_profile`; `profile_from_photo`, `save_mode`, `copy_profile` | `operations.profile_operations`: `list_profiles`, `get_profile`, `save_profile`, `read_photo` (0114) |
| `list_layouts`, `preview_layout`, `save_layout` | `operations.dataset_operations`, renamed for dataset formats (0108) |

A unit test lists the tools of the server and fails when one has no operation behind it.

## Where time will join

Motion and video are not designed yet. When they are, they use one timeline (0117): the place in `camera` where a shot's pose is worked out takes a pose from a motion at a time, and the one function in `engine` that writes a pose also writes the poses around a frame for motion blur. The record already has `frame_index` and `time_s`.

## What moves where

| Now | Becomes |
|---|---|
| `optics.py`, `profiles.py`, `shots.py` | rebuilt in `camera` and `operations.camera_operations`, `operations.render_operations` |
| `rendering.py`, `formats.py` | `render` and `operations.render_operations` |
| `enlarge`, `add_label_mask`, `add_visible_boxes` and `remove_object_mask` in `dataset/dataset.py` | `render`, because they finish an image that was rendered |
| `_with_boxes` in `dataset/layout_writer.py` | removed: a render with an object mask always writes the boxes, and the dataset reads them from the record (0110) |
| `dataset/regions.py` (boxes from mask pixels) | `render`, because boxes are truth about the image (0109, 0110) |
| `dataset/*` | `dataset`, renamed for formats (0108); its three readings of the render json become `record` |
| `projects.py`, `tools/project.py` | `project` and `operations.project_operations` |
| `tools/objects.py`, `tools/look.py`, `tools/inspect.py` | rules into `scene` (such as the sRGB conversion in `tools/look.py`), the jobs into `operations.scene_operations`, the tool texts into `_mcp` |
| `tools/basic.py` | `operations.engine_operations` for status and running code, tools into `_mcp` |
| `tools/*` | `_mcp/tools/*`, thin |
| `mcp_server.py` | `_mcp/server.py`, without the imports of camera internals it has now |
| `cli.py`, `steps.py` | `_cli`, one module per thing |
| `setup.py` | finding and installing Blender into `engine`, registering with Claude Code into `_mcp`, the command into `_cli` |
| `bridge/client.py`, `bridge/snippets.py`, `blender_side/*` | `engine` |
| `config.py`; `Mm`, `Px`, `Pct`, `check_close` from `tools/__init__.py`; `PLAIN_NAME`, `find_files` from `profiles.py`; `check_name` from `projects.py` | `config`, `units`, `named_files`, where `check_name` of projects becomes `check_folder_name` |
| `builtin/`, `vendor/` | stay |

## Checked by a test

A unit test reads the imports of every module with `ast` and fails on one that is not on the [list](#what-may-import-what) (0100). The same test fails when any other module of `camera` imports `profile/profile_files.py` or `profile/photo_reader.py`. A second test keeps `engine/blender_side/` to the standard library and `bpy`, as now.
