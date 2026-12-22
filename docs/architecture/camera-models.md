# Camera design, round 1: the models

The data of the camera, with the names they will have in the code. Each model is a frozen pydantic model (0101). The rules under each diagram are the checks of that model: a file or a request that breaks one is refused with the reason. The parts are described in [camera.md](camera.md).

Conventions used throughout: millimetres and degrees (0020), the world's z axis points up, and `Point` is three numbers `(x, y, z)` in millimetres. A name such as a lens or capture name is lowercase letters, digits and underscores, up to 40 characters, and may start with a digit (`48mp`).

## 1. The profile file

Package `camera/profile/`, split by idea in [design/camera-profiles.md](design/camera-profiles.md). One file per profile in `camera_profiles/`, named for the profile (0106).

```mermaid
classDiagram
    direction LR
    class CameraProfile {
        schema_url: str, optional, written as $schema
        maker: str
        model: str
        lenses: dict of LensName to Lens
        captures: dict of CaptureName to Capture
        default_capture: CaptureName
    }
    class Lens {
        focal_length_mm: float, optional
        focal_range: list of FocalPoint, optional
        f_number: float, optional
        sensor_width_mm: float, optional
        equivalent_focal_mm: float, optional
        sensor_px: width and height
        source: str
    }
    class FocalPoint {
        focal_length_mm: float
        f_number: float
    }
    class Capture {
        kind: photo or video
        fps: float, optional
        stabilisation: str, optional
        lenses: dict of LensName to CaptureLens
        zoom: ZoomMap, optional
        source: str
    }
    class CaptureLens {
        output_px: width and height
        used_sensor_width_mm: float, optional
        equivalent_focal_mm: float, optional
        source: str, optional
    }
    class ZoomMap {
        max_zoom: float
        steps: list of ZoomStep
    }
    class ZoomStep {
        start_zoom: float
        lens: LensName
        used_sensor_width_mm: float, optional
        output_px: width and height, optional
        source: str, optional
    }
    CameraProfile *-- "1..*" Lens : lenses
    CameraProfile *-- "1..*" Capture : captures
    Lens *-- "0..*" FocalPoint : focal_range
    Capture *-- "1..*" CaptureLens : lenses
    Capture *-- "0..1" ZoomMap : zoom
    ZoomMap *-- "1..*" ZoomStep : steps
```

| Model | Rules |
|---|---|
| `CameraProfile` | At least one lens and one capture. `default_capture` names a capture. Every lens a capture or zoom step names exists. No name appears twice in one object of the file (0106) |
| `Lens` | Either `focal_length_mm` with `f_number`, or a `focal_range` of at least two points from the wide end to the long end (0092). Exactly one of `sensor_width_mm` and `equivalent_focal_mm` (0097); a `focal_range` needs `sensor_width_mm`, because an equivalent belongs to one focal length. `sensor_px` is the whole sensor |
| `Capture` | `kind: video` needs `fps`; `photo` takes neither `fps` nor `stabilisation`. At least one lens |
| `CaptureLens` | At most one of `used_sensor_width_mm` and `equivalent_focal_mm`; without either the capture uses the whole sensor. The part used is not wider than the sensor. `output_px` is what the device writes, such as 5712 x 4284 for a 24 MP photo from a 48 MP sensor. `source` overrides the capture's source for this lens |
| `ZoomMap` | Steps in rising `start_zoom`, no two at the same zoom, every step's lens in the capture, `max_zoom` not below the last step. A lens with a `focal_range` takes no step, because a zoom lens zooms by focal length |
| `ZoomStep` | From `start_zoom` on, the capture uses this lens, or part of its sensor, such as the middle of the main sensor at 2x. What it leaves out comes from the capture's `CaptureLens` |

Renamed from today: `range` is `focal_range`, `zoom_from` is `start_zoom`, a mode's `sensor_width_mm` is `used_sensor_width_mm`, and `name` became `maker` and `model`.

The iPhone 15 Pro in this format, with its values as they are sourced today. It has no zoom yet, because none is sourced (#210):

```json
{
  "$schema": "../camera_profile.schema.json",
  "maker": "Apple",
  "model": "iPhone 15 Pro",
  "lenses": {
    "main": {
      "focal_length_mm": 6.765, "f_number": 1.78, "equivalent_focal_mm": 24,
      "sensor_px": [8064, 6048], "source": "EXIF of ..."
    },
    "ultrawide": {
      "focal_length_mm": 2.22, "f_number": 2.2, "equivalent_focal_mm": 14,
      "sensor_px": [4032, 3024], "source": "EXIF of ..."
    },
    "tele": {
      "focal_length_mm": 9.0, "f_number": 2.8, "equivalent_focal_mm": 77,
      "sensor_px": [4032, 3024], "source": "EXIF of ..."
    }
  },
  "default_capture": "photo",
  "captures": {
    "photo": {
      "kind": "photo", "source": "EXIF of ...; 24 MP default per Apple",
      "lenses": {
        "main": {"output_px": [5712, 4284]},
        "ultrawide": {"output_px": [4032, 3024]},
        "tele": {"output_px": [4032, 3024]}
      }
    },
    "48mp": {
      "kind": "photo", "source": "EXIF of ...",
      "lenses": {"main": {"output_px": [8064, 6048]}}
    }
  }
}
```

## 2. The camera: settings and state

Module `camera/camera_settings.py`. `CameraSettings` is what a caller asks for and what a camera keeps (0103, 0111). It is always complete. An edit, and each shot of a render, is a `CameraEdit`: the same groups and fields, all optional, where a field left out keeps its value (0101). `apply_edit(settings, edit)` returns new, checked settings. A new yaw or pitch replaces the aim, a new aim replaces yaw and pitch, and in an edit `frame_offset_pct` can be given alone, to move the target the camera has.

```mermaid
classDiagram
    direction LR
    class CameraSettings {
        optics: OpticsSettings
        frame: FrameSettings
        pose: PoseSettings
        focus: FocusSettings
    }
    class OpticsSettings {
        profile: str, optional
        capture: CaptureName, optional
        lens: LensName, optional
        zoom: float, optional
        focal_length_mm: float, optional
        sensor_width_mm: float, optional
        sensor_px: width and height, optional
    }
    class FrameSettings {
        portrait: bool
        crop: AspectCrop or SizeCrop, optional
    }
    class AspectCrop {
        aspect_ratio: float or width and height
    }
    class SizeCrop {
        size_px: width and height
    }
    class PoseSettings {
        location_mm: Point
        aim: TargetAim or PointAim, optional
        yaw_deg: float, optional
        pitch_deg: float, optional
        roll_deg: float
        parent_name: str, optional
    }
    class TargetAim {
        target_name: str
        frame_offset_pct: x and y
    }
    class PointAim {
        target_point_mm: Point
        frame_offset_pct: x and y
    }
    class FocusSettings {
        f_number: float, optional
        focus_distance_mm: float, optional
    }
    CameraSettings *-- OpticsSettings
    CameraSettings *-- FrameSettings
    CameraSettings *-- PoseSettings
    CameraSettings *-- FocusSettings
    FrameSettings o-- AspectCrop
    FrameSettings o-- SizeCrop
    PoseSettings o-- TargetAim
    PoseSettings o-- PointAim
```

| Model | Rules |
|---|---|
| `OpticsSettings` | With `profile`: `capture` defaults to the profile's default, and the lens comes from `lens`, from `zoom`, or is `main`. `sensor_width_mm` and `sensor_px` are refused, because they are the device's. `focal_length_mm` only picks a place in a lens with a `focal_range`. Without `profile`: own values, a full-frame sensor (36 mm, 6000 x 4000) unless given, and `capture`, `lens` and `zoom` are refused, because they need a profile |
| `FrameSettings` | `portrait` is false by default. `crop` is one of the two forms; on an edit, `"none"` removes it (0088) |
| `PoseSettings` | `aim` or `yaw_deg` with `pitch_deg`, not both: an aim works out yaw and pitch itself. `roll_deg` is 0 by default and goes with either (0105). `frame_offset_pct` is `[0, 0]` by default. On an edit, an empty `parent_name` takes the camera off its parent (0087) |
| `FocusSettings` | `focus_distance_mm` needs `f_number`. Without `focus_distance_mm`, a camera with a target focuses on it |
| `CameraSettings` | To create a camera, `pose.location_mm` and either an aim or yaw and pitch are needed; the rest has defaults |

Renamed from today: `look_at_mm` is `target_point_mm`, `focus_mm` is `focus_distance_mm`, `resolution_px` of own values is `sensor_px`, and `rotation_deg` is replaced by `yaw_deg`, `pitch_deg` and `roll_deg`.

What a camera is once its settings are worked out. Module `camera/camera_state.py`. None of it is typed by a caller.

```mermaid
classDiagram
    direction LR
    class CameraState {
        name: str
        settings: CameraSettings
        optics: ResolvedOptics
        frame: ResolvedFrame
        pose: ResolvedPose
    }
    class ResolvedOptics {
        focal_length_mm: float
        sensor_width_mm: float
        f_number: float, optional
        output_px: width and height
        detail_width_px: int
        digital_zoom: float
    }
    class ResolvedFrame {
        sensor_width_mm: float
        sensor_height_mm: float
        image_px: width and height
    }
    class ResolvedPose {
        location_mm: Point
        yaw_deg: float
        pitch_deg: float
        roll_deg: float
        target_point_mm: Point, optional
    }
    CameraState *-- ResolvedOptics
    CameraState *-- ResolvedFrame
    CameraState *-- ResolvedPose
```

- `ResolvedOptics` is the device after capture, lens and zoom: the sensor part that is used (`sensor_width_mm`), the pixels it writes, its detail (0104) and the digital part of the zoom.
- `ResolvedFrame` is the image after `portrait` and `crop`, which is what Blender renders and what intrinsics describe.
- `ResolvedPose` is where the camera stands and how it is turned, in world values, and the point it aims at when it has a target.
- `settings` is stored on the camera with the values last written to Blender: lens, sensor and resolution, and the pose relative to its parent (0111). When the camera is read, Blender's numbers are compared with those values, optics and pose apart, to notice a hand edit. The settings are not worked out again for that.

## 3. The record of an image

Package `record`, module `record/image_record.py`, public (0110). The json beside every image is an `ImageRecord`.

```mermaid
classDiagram
    direction LR
    class ImageRecord {
        image_path: str
        frame_index: int
        time_s: float, optional
        seed: int, optional
        camera: CameraRecord
        objects: list of ObjectRecord
        labels: dict of label to id
        files: ImageFiles
        render: RenderSettingsRecord
    }
    class CameraRecord {
        name: str
        profile: str, optional
        capture: str, optional
        lens: str, optional
        zoom: float, optional
        focal_length_mm: float
        sensor_width_mm: float
        sensor_height_mm: float
        f_number: float, optional
        focus_distance_mm: float, optional
        location_mm: Point, optional
        yaw_deg: float, optional
        pitch_deg: float, optional
        roll_deg: float, optional
        target: TargetRecord, optional
        image_px: width and height
        rendered_px: width and height
        intrinsics_px: Intrinsics
        extrinsics_opencv: Extrinsics, optional
    }
    class TargetRecord {
        name: str, optional
        point_mm: Point
        frame_offset_pct: x and y
    }
    class Intrinsics {
        fx: float
        fy: float
        cx: float
        cy: float
    }
    class Extrinsics {
        convention: opencv
        rotation: 3 x 3
        translation_mm: x, y and z
    }
    class ObjectRecord {
        id: int
        name: str
        label: str, optional
        parent_id: int, optional
        box_px: Box, optional
        full_box_px: Box, optional
    }
    class ImageFiles {
        mask_path: str, optional
        object_mask_path: str, optional
        depth_path: str, optional
        depth_unit_mm: float, optional
        normals_path: str, optional
    }
    class RenderSettingsRecord {
        engine: str
        samples: int
        device: str
        longest_side_px: int, optional
        image_format: str
    }
    ImageRecord *-- CameraRecord
    ImageRecord *-- "0..*" ObjectRecord
    ImageRecord *-- ImageFiles
    ImageRecord *-- RenderSettingsRecord
    CameraRecord *-- Intrinsics
    CameraRecord *-- Extrinsics
    CameraRecord *-- "0..1" TargetRecord
```

- `CameraRecord` holds the facts of the image and not the `CameraSettings` that led to it, so the record imports nothing of `camera` (0110). A function in `render` fills it. The pose is empty for a photo of the user's own whose place is not known.
- `image_px` is the size of the saved image, and `rendered_px` the size Blender rendered before an enlargement (0093, 0109). The intrinsics describe the saved image.
- `box_px` is the visible part of an object, worked out from the object mask by the render (approved move from `dataset/regions.py`), and `full_box_px` the whole object projected, also where it is hidden.
- `seed` is set when random variations made the image (0116); `time_s` is empty for a still (0110).

## Open for this round

- `yaw_deg` 0: proposed as looking along +y, growing counterclockwise seen from above, which is the direction of the orbit's angle today (0083). `pitch_deg` positive looks up. The camera is turned by yaw, then pitch, then roll.
- The name `ImageRecord` and the package `record`.
