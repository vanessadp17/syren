# 0102. Operations callable without MCP

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Cameras, scenes and renders can only be used through MCP. Several tools do the work themselves: `create_camera` in `tools/camera.py` reads the profile, builds the frame, writes the code for Blender and checks the result, and `tools/profiles.py` holds rules of its own in `_same_lens` and `_mode`. Only rendering was moved out (0076). A program that wants to move a camera, now from a script and later as a movable object that carries cameras, would have to copy that code.

## Decision

Everything a caller can do is a plain function on the operations level (0100), such as `create_camera(engine, settings, request) -> CameraReport`. It takes a connection to the engine and typed models (0101), does the whole job, checks what the engine reports, and returns a typed result. An operation that needs a folder of the user's takes `settings` as an argument and never reads the config itself. It imports nothing from MCP, Typer or the client.

An MCP tool and a command each turn their input into the request, call the operation and pass on its result or its error. They hold no rules. The text that explains a tool to the AI stays with the tool.

The engine is reached through one object that the operation receives, so a test can pass a fake one and another engine can be added later. `connect_engine(settings)`, also an operation, makes it, because the ways in may not import the engine (0100). No abstract interface is written for it until there is a second engine.

The operations are the public face of the package for programs that run beside Blender. `syren/operations/__init__.py` re-exports them under the same names, so `from syren.operations import create_camera` is the function in `operations/camera_operations.py`. `syren/__init__.py` holds only the version. Exporting the operations there was rejected: `syren.render` would be both a package and a function, and importing any module of the core would load every operation. A separate `syren.api` was rejected too, because it would only repeat `syren.operations`.

`syren.server` makes the frames of a run available, and `syren.client` fetches them. On the same machine the client reads them from the ring (0074) without a server. Neither calls an operation, so the client creates nothing and starts no run. A run is started on the machine of Blender, through an operation or by the AI (0036). This narrows the client of 0070. Starting a run from a client can be added once there is login and there are permissions, and how a client steers a camera (0038) is decided with live runs.

This adds `syren.operations`, and `syren.render` with the models of a render and of a frame, to the public modules of 0082. `_mcp` and `_cli` are not public, and their underscore says so (0100). Inside syren, modules import each other directly and never through the re-exports.

This extends 0076 from rendering to every operation.

## Consequences

A Python program can create and edit a camera by calling the function, without a server. Each operation is tested once, without MCP, and the tools only need a test that they pass arguments through. The texts of the tools and of the functions have to say the same thing, so the function documents what it does and the tool text explains it to the AI.
