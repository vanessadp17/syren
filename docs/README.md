# Camera rework: review package

This package holds the decisions, the architecture and the first designs for rebuilding syren's camera and splitting `src/syren` into packages. It is a snapshot of the work on the branch `refactor/camera-rework` as of 2026-12-22, after a review of the decisions and the profile design ([what changed](#review-of-2026-12-22)). The branch is pushed so that the drafts can be read, and no code has been written yet.

You are joining at the design phase. This page tells you what happened, in what order and why, so you can review without having been in the sessions.

## Read in this order

1. This page.
2. [architecture/overview.md](architecture/overview.md): the package levels and the import rule.
3. [architecture/camera.md](architecture/camera.md): the parts of the camera and how they depend on each other.
4. [architecture/design/camera-profiles.md](architecture/design/camera-profiles.md) and [architecture/design/named-files.md](architecture/design/named-files.md): the two designs that are up for review.
5. The draft ADRs 0100 to 0117 in [adr/](adr/), as you need them. [adr/README.md](adr/README.md) is the index.

The diagrams are Mermaid. GitHub and VS Code 1.134 or later draw them with nothing installed. Do not install the `bierner.markdown-mermaid` extension: in recent VS Code it draws empty boxes.

## Why the camera is being rebuilt

The camera grew one feature at a time (crop, portrait, modes, zoom, focal ranges). Each feature works, but together they refuse requests that make sense: 4K video at 2x, 5x on the main lens, changing only the zoom, an aimed camera that is tilted. The word `mode` means three different things. The code is hard to follow:
- loose `dict[str, Any]` values flow through `optics.py` and `shots.py`;
- a camera's state is spread over about 12 Blender custom properties;
- the frame reader is copied three times, and the aim maths runs only inside Blender;
- `pose_camera` takes 18 arguments;
- `orbit_shots` and `render_shots` overlap without adding up to more than either one.

The package itself is split by way in (`tools/`) and by where code runs (`blender_side/`), not by concept, so the camera alone is spread over 8 files in 3 folders.

The decision was to rebuild the camera **as if the current features never existed**, and to split the whole package by concept at the same time.

## How the work is run

- **Four phases, each approved before the next:** decide (ADRs) → concept architecture → design (UML in Mermaid) → build (test first). The order is a default path. When the design shows a better approach, we go back and change the architecture or a decision.
- **No GitHub tickets or PRs until most of the code is written.** Only the branch with the drafts is pushed. Then tickets are created, the ADRs are renumbered against `dev`, and ADRs and code go to `dev` one PR at a time. ADR numbers here are drafts.
- **Drafts are changed in place.** An accepted draft ADR can still be edited until it is on `dev`.
- **No backward compatibility.** syren is in beta: no migrations, converters, old-format detection or deprecation paths. Old custom files are simply invalid.
- **Explicit names.** Functions are a verb with its object (`resolve_optics`, `load_profile`). Values are nouns for what they hold (`sensor_width_mm`). Units go in names. Vague words are out: layout, form, mode, handle, manager, util, given, fields, real, info, data. Names stay short: two to four words, never a sentence. The names in the UML are the names in the code, so naming is reviewed at design time.
- **Out of scope, but shaping the design:** a movable object (name still open) that carries one or more cameras, maybe on a swivel joint with limits, later driven by a program and maybe Unreal. A camera is not that object; it is a sensor mounted on one. The camera works in world poses, so a mount or joint can go in later without changing it.

## Phase 1: decisions

The decisions were made in four groups. Each line gives the ADR, the decision and the main reason.

### Group 1: structure and the request

| ADR | Decision | Why |
|---|---|---|
| [0100](adr/0100-packages-in-levels-that-import-one-way.md) | Flat packages by concept, on levels; a module imports only from its own level or lower, and only what an explicit list allows. Levels are an import rule, not folders | The ways in use operations, which use the core: one direction only. A test of imports enforces the list |
| [0101](adr/0101-typed-structs-from-input-to-engine.md) | Frozen pydantic models from input to engine; checked once, then trusted | Replaces loose dicts; plain dicts only at the Blender boundary, where `operations` converts them |
| [0102](adr/0102-operations-callable-without-mcp.md) | Every action is a plain function on the operations level, e.g. `create_camera(engine, settings, request)`, re-exported from `syren.operations` under the same name. `syren.server` makes frames available and `syren.client` only fetches them. `_mcp` and `_cli` are private | Scripts and the CLI call the same code as MCP. MCP only maps arguments; it does not hold logic, and the AI loses no ability |
| [0103](adr/0103-camera-request-grouped-like-its-state.md) | A camera request has four groups: optics, frame, pose, focus. `CameraSettings` is complete, `CameraEdit` has every field optional, and `apply_edit` joins them | One set of names for create, edit and stored state, and a schema that says what is required |
| [0104](adr/0104-lenses-and-captures-in-profiles.md) | Profiles hold lenses (hardware) and captures (photo, 48 MP, video: fps, stabilisation, output pixels and used sensor per lens, a zoom map per capture) apart | Ends `mode`. A lens missing from a capture means the device cannot do it |
| [0105](adr/0105-yaw-pitch-and-roll-for-cameras.md) | Yaw, pitch and roll in degrees, engine neutral. Roll is positive clockwise as seen from behind the camera, and goes with every aim. A camera looking straight up or down keeps its heading | Replaces Blender's XYZ Euler (where x=90 is level) and adds roll |
| [0106](adr/0106-one-name-per-profile.md) | The file name (slug) is a profile's only name, unique across built-in and custom. A custom file with a built-in slug is listed as broken. `maker` and `model` describe the hardware and may repeat. A key written twice in one JSON object is an error | Today the last duplicate key silently wins, and a custom file can hide a built-in |
| [0107](adr/0107-one-render-with-variations.md) | One `render` operation: a camera as it is, or with variations (lists, products, generators such as orbit). Each shot is the base camera plus its own edit. Dry run returns the framing of every shot | Orbit and shot lists become generators that combine, e.g. 12 orbit × 2 heights × 2 lenses = 48 |
| [0108](adr/0108-dataset-formats-in-place-of-layouts.md) | "Layout" becomes "dataset format" everywhere | Says what it is; `image_format` is always written in full beside it |
| [0109](adr/0109-image-size-set-by-the-render.md) | Image size is a render setting, `longest_side_px`; larger than the camera writes is refused | A dataset never changes the pixels |
| [0110](adr/0110-one-record-for-an-image-and-its-truth.md) | One public record of an image and its truth, in its own package below render and dataset, with a camera model of its own | Render and dataset never import each other; the dataset does not need to know what is in an image |

### Group 2: state, names, pose

| ADR | Decision | Why |
|---|---|---|
| [0110](adr/0110-one-record-for-an-image-and-its-truth.md), updated | A record is one instant: `frame_index` and `time_s`, empty for stills | Time-aware now, so video and motion can build on it |
| [0111](adr/0111-one-state-value-per-camera.md) | A camera stores one JSON state value: its settings and the values last written to Blender. Hand edits are found by comparing with those values, optics and pose apart | Replaces about 12 custom properties. A rig, a target or a profile that changes is not taken for a hand edit |
| [0112](adr/0112-taken-names-are-refused.md) | Creating any object with a taken name is an error | Blender silently makes `name.001` today |
| [0113](adr/0113-camera-pose-in-the-record.md) | The record gives yaw/pitch/roll for people and the OpenCV world-to-camera matrix for tools; no engine matrix | OpenCV is what dataset consumers expect; angles are readable |

### Group 3: profiles and the CLI

| ADR | Decision | Why |
|---|---|---|
| [0114](adr/0114-whole-profiles-and-a-photo-reader.md) | Profiles are read and written whole: `list_profiles`, `get_profile`, `save_profile` (an existing one only with `replace`), `delete_profile`. `read_photo` is read only: EXIF values, pixels, digital zoom and warnings. `profile_from_photo`, `save_mode` and `copy_profile` are removed | No partial saves, so no rules about what a save keeps |
| [0115](adr/0115-camera-profile-commands-with-the-users-editor.md) | `syren camera-profile list / show / check / create [--from] / edit / delete / dir / schema / from-photo`. `create` and `edit` open the user's editor on a draft that replaces the profile only when valid. Tab completion of names. `--version` and `-v` | JSON Schema and the user's editor first; the full-screen TUI of 0099 is deferred |

### Group 4: seeds and time

| ADR | Decision | Why |
|---|---|---|
| [0116](adr/0116-random-variations-from-a-seed.md) | Every random choice comes from a seed, recorded in every record | Same scene, request and seed give the same shots |
| [0117](adr/0117-one-timeline-for-motion-and-video.md) | Partly accepted: motion and video share one timeline, and a render picks times from it | The rest of the video and motion model is deliberately not decided yet |

**Superseded:** 0080 (by 0107), 0089 (by 0103), 0091 and 0094 (by 0104), 0099 (by 0115). Several other ADRs stay Accepted but are partly replaced (0025, 0026, 0027, 0033, 0057, 0082, 0083, 0086, 0097, 0098); each new ADR names what it replaces.

## Phase 2: concept architecture

Approved. See [overview.md](architecture/overview.md) and [camera.md](architecture/camera.md).

| Level | Packages |
|---|---|
| 4: ways in | `_mcp`, `_cli`, later `client` and `server` |
| 3: operations | `operations`, one module per concept: `camera_operations.py`, `camera_profile_operations.py`, ... |
| 2: core | `camera`, `scene`, `project`, `record`, `render`, `dataset` |
| 1: engine | connection, `blender_side`, finding and installing Blender |
| 0: foundation | `config`, `units`, `named_files`, later `ring` |

Core arrows: render → record, camera and scene, dataset → record; render and dataset never import each other, and record imports only the foundation. The full list is in [overview.md](architecture/overview.md#what-may-import-what). `blender_side` keeps its constraint: self-contained modules, standard library and `bpy` only, sent to Blender as source. It loses all maths.

Where operations live was tested with throwaway skeletons and an import check: [operations-placement.md](architecture/operations-placement.md). Option A (operations as their own package) had no violations and was chosen. That file keeps the names of the time (`mcp`, `cli`) on purpose.

### Revisited during the design: Python-style packages

The `camera` package had grown to ten parts, and a layered package diagram in the Java and Spring style (layer folders, a context inside each, `I*Repository` interfaces) was put beside it for comparison. We compared it with what large Python libraries do (requests, httpx, pydantic, pytest, pandas, scikit-learn) and settled on:

| Decision | Why |
|---|---|
| Flat packages by concept, one or two levels deep; no `domain/` or `adapters/` folders | Layer folders double the depth of every import; the levels are already kept by the import test |
| No interfaces, factories or service classes; a `Protocol` only when a second implementation exists | Duck typing: a test passes a fake |
| Pure code and file reading kept apart by name: in `camera`, only `profile/profile_files.py` and `profile/photo_reader.py` read files, and the import test keeps every other module from importing them | "Functional core, imperative shell"; the mixing of the two, not the size, was the real problem |
| Variations moved from `camera` to `render` | They describe a run of shots, and only the render operation uses them |
| Re-exports only at the outer edge: `syren.operations`, `syren.render`, `syren.record` and `syren.dataset`, later `syren.client` and `syren.server`. `syren` itself holds only the version. Inside syren, modules import each other directly | Nothing inside depends on `__init__` lists. Exporting from `syren` would load every operation with any module, and make `syren.render` both a package and a function |
| `_mcp` and `_cli`, with an underscore | No program has a reason to import them (they call the operations), and the underscore says so at every import, as `_pytest` does. The command, `python -m syren` and `.mcp.json` do not change; the entry point becomes `syren._cli:app` |
| Our own `ast` import test, not `import-linter` | `blender_side` needs an allow-list test (stdlib and `bpy` only) that `import-linter` cannot express, so a test of our own exists anyway |
| Operations modules keep the suffix: `operations/camera_operations.py` | `operations/camera.py` beside the `camera` package would give two modules called `camera` |

## Phase 3: design (in progress)

The design is done **one service at a time**, each reviewed before the next. The class diagrams follow a UML style with:
- package frames named after the module;
- `+`, `-` visibility on fields and methods;
- stereotypes: «record», «union», «enumeration», «exception», «module functions»;
- multiplicities, and dashed create / use / throw dependencies;
- notes with rule ids (R-PRF-01, R-NF-04);
- tables per service for its MCP tools, CLI commands and how each error reaches the AI and the terminal.

### Service 1: camera profiles, with named files

[camera-profiles.md](architecture/design/camera-profiles.md) and [named-files.md](architecture/design/named-files.md). How they got to their current shape:

1. **First draft:** profile records, a profile library class, a photo reader, and the operations.
2. **Self-review, all ten points applied:**
   - wrong combinations made impossible (`FixedLens | ZoomLens`, `PhotoCapture | VideoCapture`);
   - typed names (`ProfileSlug`, `LensName`, `CaptureName`) and a pixel width-and-height type instead of tuples;
   - lookups on the model (`ZoomMap.find_step` and others);
   - the JSON format split from storage;
   - list entries as valid or broken;
   - photo reading split from lens matching, with warnings as an enumeration;
   - operations as the only entry for MCP and the CLI;
   - sequence diagrams, and atomic writes.
3. **Composite pattern considered:** not useful for profiles, because the tree has no uniform operation. It is planned for render variations, where a product of generators is a generator.
4. **Open questions settled:**
   - `save_profile` takes `replace: bool = False` and raises `NameExistsError`, because a whole save over a profile tuned by hand cannot be undone;
   - the AI may delete custom profiles;
   - `check` always takes a name or a path, since `list` already shows broken files.
5. **Storage naming:** "library" and then "repository" were rejected; repository suggests a database. Profile storage and dataset formats already share the same rules (`PLAIN_NAME`, `find_files`, `replace`, a built-in refused). The shared part moved to the foundation:
   - functions for each step;
   - a thin generic `NamedFiles[T]`, which takes no options for one kind;
   - a kind whose rules differ checks them in its own operations, or calls the functions directly.

   The camera package keeps one binding function, `open_profile_files`.
6. **A profile package, one file per idea.** The model was one file of about 15 types. It is now `camera/profile/` with `camera_profile.py`, `capture.py`, `zoom.py` and `lens.py`, plus the two files that read files. Imports go one way: `camera_profile` → `capture` → `zoom` → `lens` → `syren.units`. Its `__init__.py` is empty.
7. **Names and scope checked again:**
   - `PixelSize` became `PixelResolution` and moved to `syren.units`: "pixel size" means the physical pitch of a pixel, and render and record need the type too;
   - renaming `CaptureLens` (to `LensUse`) was proposed and rejected; it stays;
   - cutting the model to four types (no zoom map, no zoom lens, no video facts) was proposed and not taken. The zoom map is what lets "change only the zoom" switch lenses like the real phone, which is what the rework is for.

The dataset formats service will copy this shape: a model, a one-function binding to `NamedFiles`, operations, `_mcp` tools and `_cli dataset-format`. The Python script a format may name is loaded by the dataset code itself, outside `NamedFiles`.

Found along the way: today's `find_files` lets a custom file hide a built-in with the same name, against 0106. The new design fixes it.

### Review of 2026-12-22

The decisions and the profile design were reviewed against the code, and these changes were agreed:

1. **Camera state (0111):** the values last written are stored beside the settings.
2. **Create and edit (0101, 0103):** `CameraSettings` and `CameraEdit` are two models.
3. **Public modules (0102):** operations come from `syren.operations`. The server makes frames available and the client only fetches them.
4. **Imports (0100):** an explicit list, also for imports that go down a level. `record` imports only the foundation.
5. **Record (0110):** a camera model of its own.
6. **Profiles (0104, 0114, 0115):**
   - `find_step` takes a lens; `PhotoFacts` has `digital_zoom`; operations take `settings`;
   - names are checked by a pattern, the kind of lens is decided before its fields are checked, and collections are read-only;
   - rules R-PRF-07 to R-PRF-10 are new;
   - `format_profile_json` and `format_profile_schema` in place of `write_`;
   - the schema is one folder above the custom profiles, and errors give the name of the value in place of a line.

### Next services

Optics (a profile and a request turned into optics), frame, aim with roll, camera state and the Blender adapter, render with variations, the record, then a naming review.

[camera-models.md](architecture/camera-models.md) is an earlier draft of all the models in one page. Its profile part is replaced by the service design. Its settings, state and record parts are input for the next services.

## Deliberately not decided

- The video and motion model beyond 0117: a timeline at the capture's frame rate, rendering every Nth frame, and motion as segments with a duration or a speed, written to Blender as animation so motion blur works.
- Several cameras at one instant (stereo, a phone's three lenses). This comes with the movable object.
- Video facts in captures, such as rolling shutter readout.
- The name of the movable object.

## What we would like from you

- **Decisions:** anything in 0100 to 0117 you would decide differently, and why.
- **Architecture:** levels or arrows that will hurt later, especially around `record`, `operations` and the movable object.
- **Package layout:** does the Python-style layout above hold up, or does something still read as Java?
- **Profile design:**
  - Is the split of the profile package right, and is the model the right size?
  - Do the model rules R-PRF-01 to R-PRF-10 match how real phones behave?
  - Do the unions read clearly?
  - Is anything missing that the optics service will need?
- **`named_files`:**
  - Is the line between the generic mechanism and per-kind policy in the right place?
  - Are the short method names (`load`, `save`, `delete`, `list_entries`) acceptable under the naming rule?
- **Names:** anything vague, too long, or inconsistent.

Comments in the files or a list per file both work.

## Files

| Path | What |
|---|---|
| `architecture/overview.md` | Package levels, the import rule, where each current file goes |
| `architecture/camera.md` | The parts of the camera and their arrows |
| `architecture/operations-placement.md` | The comparison that placed operations in their own package |
| `architecture/camera-models.md` | Earlier all-in-one model draft; partly replaced |
| `architecture/design/camera-profiles.md` | Service 1 design, up for review |
| `architecture/design/named-files.md` | Foundation design used by service 1, up for review |
| `adr/0100-...` to `adr/0117-...` | The draft decisions |
| `adr/` (the rest) | Every earlier ADR, so links resolve and history is at hand |
