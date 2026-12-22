# 0111. One state value per camera

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

A camera keeps its state in about twelve custom properties in Blender, such as `profile`, `lens`, `mode`, `zoom`, `target_mm` and `frame_offset_pct`, and a json string `frame` with a `view_width_mm` that only exists to notice a sensor changed by hand. The code that reads them is copied in `blender_side/camera.py`, `inspect.py` and `render.py`.

## Decision

A camera stores its state as one json custom property with two parts:
- its **settings**, the model of 0103, with the profile, capture, lens, zoom, frame, aim, roll and focus that made it;
- the **values last written** to Blender: lens, sensor and resolution, and the pose relative to its parent.

When syren reads a camera, it compares Blender's numbers with the values last written, with a small tolerance, because Blender rounds them. It does not work the settings out again to compare, because the result also changes when a target moves, or when a profile is edited, deleted or corrected in a release, and nobody touched the camera then. Optics and pose are compared apart:

| What happened | How the camera is read |
|---|---|
| Its parent moved | No difference, because the pose is relative to the parent. It is where the parent took it (0087) |
| Its target moved, or its profile changed | No difference. It stays as it is until its next edit, which works it out again |
| It was moved or turned by hand | With Blender's pose and without a target. It keeps its profile |
| Its lens or sensor was changed by hand | With own values from Blender and without a profile. It keeps its pose and target |

The result says which part no longer matched. An edit starts from where the camera is now, and not from the location in its settings, so changing only the zoom of a camera on a rig does not move it back.

A camera made in Blender without syren has no stored state and is read with own values and Blender's pose.

Storing only the settings was rejected for the reasons above. Always trusting Blender's pose was rejected, because syren could not tell that a camera was turned by hand, and its next edit would aim it back at the old target.

## Consequences

One reader and one writer replace the copies. A few numbers are stored that could be worked out. A camera edited by hand keeps working, and loses only what syren can no longer vouch for.
