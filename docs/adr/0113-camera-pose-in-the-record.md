# 0113. Camera pose in the record

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

The json of a render holds the pose of the camera as Blender's world matrix, in which a camera looks along -Z and the image y axis points up. Its intrinsics, `fx`, `fy`, `cx` and `cy` in pixels, follow OpenCV, in which a camera looks along +Z and the image y axis points down. Tools for 3D work, such as COLMAP, NeRF and Gaussian splatting pipelines and pose estimation, expect OpenCV for both. Reading one convention as the other gives a camera that is mirrored or upside down, without an error.

## Decision

The record (0110) gives the pose of a camera in two forms, both worked out from the one pose of the camera:
- For people: `location_mm` with `yaw_deg`, `pitch_deg` and `roll_deg` as in 0105.
- For tools: the rotation and translation from world to camera in the OpenCV convention, with the translation in millimetres.

The intrinsics stay in the OpenCV convention, so the record uses one convention for the camera. No matrix of an engine is written, so a record from another engine is the same. The record states the convention by name, and `docs/architecture/` explains it with the axes of the world: z up, in millimetres (0020).

Yaw, pitch and roll alone were rejected, because every reader would turn them into a matrix and could get it wrong. Keeping Blender's matrix beside them was rejected, because two conventions side by side are the trap this removes.

## Consequences

A 3D tool can read the camera without converting, and a person can read where it stood and how it was held. Scripts that read `matrix_world` from the json change to the OpenCV pose.
