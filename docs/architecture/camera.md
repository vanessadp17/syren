# Camera architecture

The parts of the camera, what each one does and how they connect. Levels and their rules are in [overview.md](overview.md). This is the concept: the design turns each part into classes and functions with their final names, and may change it.

## Parts

```mermaid
flowchart TB
    subgraph ways["Ways in"]
        camera_tools["_mcp: camera tools"]
        render_tool["_mcp: render tool"]
        profile_tools["_mcp: profile tools"]
        profile_commands["_cli: camera-profile"]
    end
    subgraph ops["operations"]
        camera_ops["camera<br/>create, edit, list"]
        render_ops["render<br/>render with variations, dry run"]
        profile_ops["profiles<br/>list, get, save, delete, read photo"]
    end
    subgraph camera_core["camera"]
        subgraph profile_package["profile"]
            profile_model["profile model"]
            profile_files["profile files (reads files)"]
            photo_reader["photo reader (reads files)"]
        end
        request_state["settings and state"]
        optics_resolver["optics resolver"]
        frame_shaper["frame shaper"]
        aim_solver["aim solver"]
        pose_math["pose maths"]
        state_builder["state builder"]
    end
    subgraph render_core["render"]
        render_settings["settings, image size, boxes"]
        variations["variations"]
    end
    subgraph other_core["other core"]
        record["record"]
        scene["scene"]
    end
    subgraph foundation["foundation"]
        named_files["named files"]
    end
    subgraph engine_box["engine"]
        connection["connection"]
        blender_camera["blender_side: camera"]
        blender_render["blender_side: render"]
    end

    camera_tools --> camera_ops
    render_tool --> render_ops
    profile_tools --> profile_ops
    profile_commands --> profile_ops

    camera_ops --> state_builder & profile_files
    camera_ops --> connection
    render_ops --> variations & state_builder & render_settings
    render_ops --> connection
    profile_ops --> profile_files & photo_reader

    state_builder --> optics_resolver & frame_shaper & aim_solver & request_state
    optics_resolver --> profile_model
    profile_files --> named_files & profile_model
    profile_model --> named_files
    photo_reader --> profile_model
    aim_solver --> pose_math
    variations --> request_state
    render_settings --> record & request_state & pose_math & scene

    connection --> blender_camera & blender_render
```

### Core, in `camera`

One package with one module per part, and a `profile` package for everything about profiles. The module names are working names until the design of each part settles them. Only `profile/profile_files.py` and `profile/photo_reader.py` read files; every other module is pure and never imports those two, so it runs and is tested on numbers alone.

- **Profile model** (`profile/camera_profile.py`, `capture.py`, `zoom.py`, `lens.py`). What a profile file holds: maker and model, lenses with only hardware facts, captures with their lenses, pixels and zoom steps, and the default capture (0104). Its checks are the only checks of a profile, and its JSON Schema is what editors use (0101, 0115).
- **Profile files** (`profile/profile_files.py`). One function, `open_profile_files`, that binds `NamedFiles` from the foundation to the profile model. Every storage rule is in `named_files`, shared with dataset formats: one name per file, built-in wins, a name written twice in one file refused, `replace` to overwrite, atomic writes (0106, 0114). The optics resolver gets a loaded profile and never touches files.
- **Photo reader** (`profile/photo_reader.py`). Reads the EXIF of a jpeg and returns lens values, pixels and warnings. It writes nothing (0114).
- **Settings and state** (`camera_settings.py`, `camera_state.py`). The models of a camera, grouped as `optics`, `frame`, `pose` and `focus` (0103). `CameraSettings` is complete and creates a camera. `CameraEdit` has the same fields, all optional, and `apply_edit` turns settings and an edit into new settings. The state is what a camera keeps: its settings and the values last written to Blender (0111).
- **Optics resolver** (`optics.py`). Turns the `optics` group into physical numbers: focal length, sensor size, pixels, detail and f-number. With a profile it picks the capture, the lens and the zoom step, and the digital rest of the zoom (0104). A name that the profile does not have is found here, because the settings know only the name of the profile. Own values go through the same path. A request the device cannot do is refused here, with the reason.
- **Frame shaper** (`frame.py`). Turns the physical numbers and the `frame` group into the frame that is rendered: turned upright with `portrait`, then cut by `crop` (0088, 0090).
- **Aim solver** (`aim.py`). Finds the orientation that puts a target at its frame offset with the asked roll, including a camera that looks straight up or down (0105). Pure maths on numbers, so it runs and is tested without Blender.
- **Pose maths** (`pose.py`). Converts between yaw, pitch and roll and a rotation, and gives the OpenCV pose for the record (0113). One sign change for Blender's axes lives here and nowhere else.
- **State builder** (in `camera_state.py`). The one place where the next state of a camera is worked out: the current state, an edit, and facts read from the scene, such as the centre of a target. Create, edit and every shot use it, and it is the first seam for time (0117).

### Other core

- **Render.** Settings of a render, the size of the image and its detail (0109), boxes from masks, and building the record from what the engine reports. **Variations** (`render/variations.py`) are here too: lists of edits, products of them, and generators, orbit first and random later with a seed (0107, 0116). They describe a run of shots, not a camera, and only the render operation uses them.
- **Record.** The public record of an image (0110), with a camera model of its own, `CameraRecord`, its intrinsics and OpenCV pose (0113), the scene objects with their labels and boxes, `frame_index` and `time_s`.
- **Scene.** The objects a camera can aim at, and their labels.

### Operations

- **Camera.** `create_camera`, `edit_camera` and `list_cameras`. Create refuses a taken name (0112). Each reads the facts it needs from the engine, asks the state builder for the new state, has the engine write it, reads it back and checks it.
- **Render.** `render` takes a camera, optional variations and the render settings, works out every shot first and refuses a list with any fault, then renders, or with `dry_run` only reports the framing. It puts the camera back afterwards, and joins render and dataset when a dataset is given, the only place where they meet (0107, 0110).
- **Profiles.** `list_profiles`, `get_profile`, `save_profile`, `delete_profile` and `read_photo` (0114).

### Engine

- **Connection.** The one object operations are given to reach Blender (0102).
- **blender_side camera.** Writes a camera state into Blender, as one json property beside Blender's own lens, sensor and matrix, through one function that is the second seam for time (0111, 0117). Reads cameras back with Blender's numbers and the stored state, which operations compare (0111).
- **blender_side render.** Renders the frame and reports what it made.

## How a camera is created

```mermaid
sequenceDiagram
    participant Tool as mcp tool
    participant Op as camera_operations.create_camera
    participant Builder as state builder
    participant Engine as engine
    Tool->>Op: typed request
    Op->>Engine: read facts (target bounds, taken names)
    Engine-->>Op: facts
    Op->>Builder: no current state, request, facts
    Builder-->>Op: camera state (optics, frame, pose, focus)
    Op->>Engine: write state, refuse a taken name
    Engine-->>Op: camera as Blender holds it
    Op->>Op: check against the state
    Op-->>Tool: camera report
```

An edit is the same, with the current state read first. A render with variations runs the state builder once for each shot before anything is rendered.

## Open for the design

- The names of every part, module, class and function, reviewed against the rule of explicit names.
- The fields of each model, and the JSON Schema of a profile.
- Which way yaw 0 points, and the order of the angles in the record.
- What the engine object offers, and how the facts of the scene are asked for in one call.
- The name of the record and of its package.
