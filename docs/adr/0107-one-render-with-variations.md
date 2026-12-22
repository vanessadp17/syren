# 0107. One render with variations

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Three tools render through cameras. `render_camera` renders one image, `render_shots` renders a list of shots (0080), and `orbit_shots` only makes such a list (0083). An orbit at two heights with two lenses is four orbits joined by hand, and nothing shows how a list will frame its target before it renders.

## Decision

One operation, `render`, renders through one camera, either as the camera is or with variations of it:
- A **variation** is a `CameraEdit` (0103), with only the fields that change.
- A **generator** makes variations from a few numbers. `orbit` is the first, with the circle of 0083. Paths, grids and random variations with a seed can follow.
- Variations **combine**: a list joins them one after another, and a product gives every combination. Two parts of a product that set the same field are an error.

Each shot starts from the camera as it was before the render, with its own variation applied. A shot does not depend on the shot before it, so the order of the shots does not change what each one shows.

`dry_run` works out every shot and returns its camera state and framing, such as whether the target is fully in the frame, without rendering. The checks of 0080 stay: everything is checked before the first render, a fault renders nothing, and the camera is put back afterwards, also when a shot fails.

In Python, generators are plain functions that return lists of edits, and lists and products are built with the language. The MCP tool `render` takes the same in JSON, as `{"orbit": {...}}`, `{"product": [...]}` or a list. `render_camera`, `render_shots` and `orbit_shots` are removed.

This replaces the tools of 0080 and 0083, and the rule of 0080 that a shot starts where the shot before left the camera.

## Consequences

Many views come from one call, and a dry run shows their framing first. A product grows quickly, so the number of shots of one call is limited, as an orbit was. A list that should build on the shot before it has to give each shot in full.
