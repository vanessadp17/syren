# 0101. Typed structs from input to engine

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Tool arguments arrive as pydantic models, such as `OwnOptics` and `Shot`, but are turned into `dict[str, Any]` at once by `with_profile`, `reframe` and `shot_pose`. From there on the type checker knows nothing: a misspelt key gives `None` instead of an error, and the same merge of old and new values is written by hand on the host and again in Blender.

## Decision

Values travel as frozen pydantic models from the moment outside input is read until the moment code is sent to the engine. A model is built from JSON with `model_validate_json` or from a dict with `model_validate`, which checks it once. Code after that trusts it and does not check again.

- Functions take and return models, not `dict[str, Any]`.
- A complete thing and a change to it are two models, such as `CameraSettings` and `CameraEdit` (0103). In the first, what is needed is required. In the second every field is optional, and one that is left out keeps its value. One function per concept applies the change and returns a new, checked model.
- Collections in a model are tuples and read-only mappings, because a frozen model does not stop a change to a list or dict inside it.
- Results are models too, so MCP, the client and the json of a render are written from them with the same names.
- Plain dicts exist only at the engine boundary, because code that runs in Blender may import only the standard library and `bpy`. One function turns a model into the arguments of that code, and one reads the answer back into a model, which is also where the result is checked. Both are in `operations`, because the engine may not import the models of the core (0100).

One model for a thing and for its change was rejected. Its schema cannot say what is required, a field that was not given reads as its default, and the type checker cannot see where code forgets to ask which fields were given.

Standard library dataclasses were rejected for values that come from outside, because they neither parse JSON nor check values. One kind of struct is used everywhere, so readers do not have to know two.

## Consequences

The fields of a camera are written in two models, and a test checks that their names agree. basedpyright checks every field, and the JSON Schema of every model comes for free for MCP, the client and profile files (0099). Callers of MCP write nested JSON, which the schema shows. Functions that only compute, such as the aim, take plain numbers where a model would add nothing.
