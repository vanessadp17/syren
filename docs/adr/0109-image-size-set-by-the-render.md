# 0109. Image size set by the render

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

`resolution_px` in `optics` means two things: the pixels of a camera with own values, and a small preview through a real lens (0089). A camera of a profile writes the pixels of its capture (0104), so a preview cannot stay a property of the camera. Smaller images are wanted for two reasons: a quick look before a long render, and datasets for models that train at a small size, such as 640 pixels.

## Decision

The size of the saved image is a setting of the render, `longest_side_px`. The other side follows the shape of the frame after `portrait` and `crop`. Without it, the image has the size the camera writes. A size larger than the camera writes is refused, because enlarging adds no detail. One setting serves both reasons: the same number gives the same size for every device, which a percentage would not.

Where the camera uses a part of its sensor with fewer pixels than it writes (0093), the render is made with the smaller of those pixels and the asked size, and enlarged only when the sensor part has fewer pixels than the asked size.

The json of the render describes the image as saved: its size, and the intrinsics worked out for that size. Masks, depth, normals and boxes have the same size as the image.

A dataset does not change the contents of an image. It names, places and splits the files, writes the files that describe them, and may store an image in the image format it needs, such as jpeg. It never resizes or crops: a dataset format has no image size.

This replaces the preview through `resolution_px` in 0089.

## Consequences

A camera always describes the real device, and the size is chosen per render. A dataset can hold images of different sizes when the renders that filled it asked for them, which formats such as YOLO accept. Saving as jpeg changes pixels slightly, which a dataset format still may do, because the format it follows requires it.
