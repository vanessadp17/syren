# 0103. Camera request grouped like its state

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

`optics` has three forms that exclude each other (0089, 0094): a lens of a profile, a zoom, or own values. Real requests fall between them, such as 4K video at 2x or 5x on the main lens. The state of a camera is kept in about twelve custom properties with other names than the arguments, and the json of a render uses a third set.

## Decision

A camera is described by one model with four groups, and every field answers one question on its own:

| Group | Fields | Question |
|---|---|---|
| `optics` | `profile` or own values (`focal_length_mm`, `sensor_width_mm`, `sensor_px`), `capture`, `lens`, `zoom` | Which device, what it records, how far it reaches |
| `frame` | `portrait`, `crop` | How the image is shaped and cut |
| `pose` | `location_mm`, `aim` or an orientation, `roll_deg` | Where it stands and how it is held |
| `focus` | `f_number`, `focus_mm` | What is sharp |

Any combination is accepted unless the real device cannot do it, and then the error says why, such as a lens that the capture does not use. A camera without a profile has own values and goes through the same code; capture, lens and zoom then need a profile and say so.

Creating a camera takes the model, `CameraSettings`, which is always complete, and the camera stores it (0111). Editing a camera, and each shot, take `CameraEdit`: the same groups and names, with every field optional (0101). It is never stored. `apply_edit(settings, edit)` returns new settings, which are checked like any other, and holds every rule for joining the two:
- A field that is not given stays as it was.
- A new yaw or pitch replaces the aim, and a new aim replaces yaw and pitch.
- `frame_offset_pct` alone moves the target the camera already has.

The record of an image has a camera model of its own (0110).

This replaces the forms of `optics` in 0089 and 0094. The exact names of the fields are settled in the design of the camera (`docs/architecture/camera.md`).

## Consequences

One set of groups and names is learned once and used to create, edit and render through a camera. Rules that were written as forms that exclude each other become checks against the device, with errors that name the device.
