# 0104. Lenses and captures in profiles

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

A lens of a profile has `modes` (0091), and `2x`, `48mp` and `video_4k30` are all modes, although one is a step of the zoom, one the size of a photo and one a way to record. They are stored in one place and therefore exclude each other. A phone has one list of zoom steps (0094), but may change lens at other zooms in video than in photos. Frame rate and stabilisation are only text in a name. The detail of a mode is taken from the sharpest photo mode of its lens, which is too sharp for a video with fewer pixels.

## Decision

A profile holds lenses and captures apart.

A **lens** holds only what the hardware is: its focal length, or a `range` (0092), the size of its sensor as `equivalent_focal_mm` or `sensor_width_mm` (0097), the pixels of its sensor as `sensor_px`, its f-number and its source.

A **capture** is a way the device records, such as `photo`, `48mp` or `video_4k30`:
- `kind` is `photo` or `video`, and a video has `fps` and `stabilisation`.
- `lenses` names each lens the capture can use, with the pixels it writes as `output_px` and the part of the sensor it uses when that is not all of it. A lens that is not listed cannot be used with that capture.
- `zoom` holds the steps of that capture: from which zoom it uses which lens, or which part of a lens, and its highest zoom.

The profile names its `default_capture`. The detail of an image is the number of sensor pixels in the part that is used, and never more than the capture writes.

Values are never guessed (0027): a capture or a zoom step exists only when it is sourced. A zoom without steps in the chosen capture is refused and names the lenses that can be chosen. A lens and a zoom given together use the highest step of that lens at or below the zoom, with the rest digital, such as 5x on the main lens; a zoom below where that lens starts is refused with the reason.

The file has no version field and no reading of older formats. This replaces modes in 0091 and the zoom of 0094, and the parts of 0097 about them.

## Consequences

4K video at 2x, a different lens change in video, and the real pixels of a video can all be written down. The built-in profiles are written again in this format. A capture used by several lenses lists them in one place, so its zoom steps are written once.
