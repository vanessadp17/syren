# 0110. One record for an image and its truth

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Every render writes a json beside its image (0026) with the camera, its optics and pose, the objects, their labels and boxes, and the paths of masks and depth. Datasets read it back, and three places describe it in their own way: `dataset/dataset.py` reads it with `json.loads` and picks keys by hand, `dataset/samples.py` holds a hand-written copy of the camera part that still has `mode`, and `dataset/index.py` has a partial model that allows any other key. A change on the side that writes it breaks datasets without an error.

More code will make and read such records. Live runs (0036) put one in the header of each frame, a user adds a photo of their own with one beside it (0076), and another engine or a movable object that renders its cameras frame by frame would make them too. Dataset formats, `syren.client` and the server (0070), steering (0038), comparisons with real photos (#69, #70) and the AI read them.

## Decision

One typed model (0101) describes an image and what is true about it: the image and the files that belong to it, the camera, the scene objects with their labels and boxes, and where the image came from. It lives in a package of its own in the core (0100), below render and dataset, and imports only the foundation.

The camera in it is a model of its own, `CameraRecord`, with the facts of that image: the names of the profile, capture, lens and zoom, the focal length, sensor size, f-number and focus distance, the pose (0113), the size and intrinsics of the image, and the target. It does not hold the settings of 0103. Those say what was asked for and change as requests get better, while the record is a promise to programs that read it. One function in `render` makes it from the state of a camera.

Render, live runs and the engines produce it, and datasets read it. The ring of a live run (0074) carries it as bytes and does not know the model. Render and dataset do not import each other: the render operation (0102) is the only place that joins them. A dataset uses only the fields of the record, and the fields that a dataset format may name, such as the box of an object, are those of the record, so a format can be checked against them. A render that writes an object mask always writes the boxes too, so a dataset never works them out.

A record is one instant. It says where the image sits in time: `frame_index`, its number within the render that made it, and `time_s`, its time on the timeline, which is empty for a still image. Movement is a series of records, so a subsampled series keeps its exact place in time.

The json beside an image is this model written out, and it is read back through the model. The package is public in the sense of 0082, beside `syren.client`, because programs already read these files and their shape is a promise.

The name of the model and of its package is chosen in the design.

## Consequences

The three descriptions inside `dataset/` become one, and a field that is renamed shows as a type error. The record changes only with care, because it is public and datasets depend on it. A photo of the user's own needs a record that passes the model, which a small function can help write; what is not known about it, such as its pose, is left empty. The record does not hold the original request, such as `crop` or `portrait`, but the same view can be made again from its focal length, sensor size, image size and pose. Some fields are in both camera models, and a renamed one shows as a type error in the function that joins them.
