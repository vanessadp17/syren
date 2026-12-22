# 0105. Yaw, pitch and roll for cameras

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

An aimed camera is always level (0025). `rotation_deg` can tilt it, but it is the XYZ Euler angles that Blender stores, where 90 on x means level, and it drops the target. A camera cannot look at a table and be tilted 5 degrees, and the angles mean nothing outside Blender.

## Decision

A camera is turned with three angles in degrees that do not depend on the engine:
- `yaw_deg` is the heading, about the world's up axis.
- `pitch_deg` is 0 when the camera looks level and positive when it looks up.
- `roll_deg` turns the camera about the direction it looks. Positive is clockwise as the person behind the camera sees it, so the horizon in the image tilts counterclockwise.

`roll_deg` also goes with every aim at a target or a point. The target still lands at its `frame_offset_pct` in the final image. The camera keeps its roll when it moves or gets another target, and the json of a render records it. Without a roll a camera is level, as before.

The aim is worked out for a rolled camera by turning the frame offset on the sensor by the roll, solving the level aim for that offset, and then rolling the camera. Blender turns the other way about the axis of the camera, so the sign is changed where the pose is written to the engine, and nowhere else.

A camera that looks straight up or down has no heading of its own, so yaw and roll would mean nothing there. Such a camera keeps the heading it had, or `yaw_deg` when given, and yaw 0 for a new camera, and its roll turns from that heading. Shots from straight above, common in datasets, are therefore aimed like any other, and a target can be off centre wherever the roll allows it.

`portrait` (0090) stays a change of the shape of the sensor, and can be used with a roll.

This replaces `rotation_deg` in 0080 and 0089, and the zero roll of 0025.

## Consequences

A tilted camera can keep a target where it was asked to be. A frame offset that no roll can reach is still an error, and it says so. The direction of yaw 0 and the order of the angles in the json are settled in the design.
