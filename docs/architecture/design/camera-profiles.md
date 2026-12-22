# Design: camera profiles

The first service of Phase 3. It covers the profile file, how profiles are stored, the photo reader, and the operations that MCP and the CLI call. Storage itself is [named files](named-files.md), from the foundation. Decisions: [0104](../../adr/0104-lenses-and-captures-in-profiles.md), [0106](../../adr/0106-one-name-per-profile.md), [0114](../../adr/0114-whole-profiles-and-a-photo-reader.md), [0115](../../adr/0115-camera-profile-commands-with-the-users-editor.md).

Not in this service: turning a profile into optics (the optics service) and the editor flow of `create` and `edit` (the CLI service, which adds the operations it needs).

Conventions in these diagrams:
- «record» is a frozen pydantic model.
- «union» is a type alias over its subclasses, told apart before it is checked, so only the errors of that one are shown: by `kind` for captures, and by whether `focal_range` is there for lenses.
- «str type» is an `Annotated` `str` with a pattern, so pydantic refuses a name that breaks the rule.
- `Mapping` and `tuple` are used in models in place of `dict` and `list`, so that a frozen model cannot be changed from inside (0101).
- «module functions» frames plain functions; there is no class in the code.

## 1. Profile model

The package `camera/profile/`, one file per idea. Its `__init__.py` is empty: other modules import the file they need, such as `syren.camera.profile.camera_profile` (0102).

```
camera/profile/
  camera_profile.py    CameraProfile, ProfileSlug, CaptureName, and the text of a profile file (section 2)
  capture.py           Capture, PhotoCapture, VideoCapture, CaptureKind, CaptureLens
  zoom.py              ZoomMap, ZoomStep, ZoomOutOfRangeError
  lens.py              Lens, FixedLens, ZoomLens, FocalPoint, LensName
  profile_files.py     reads files (section 3)
  photo_reader.py      reads files (section 4)
```

Imports go one way: `camera_profile` → `capture` → `zoom` → `lens` → `syren.units`. `PixelResolution` is in `syren.units`, beside `Px`, because render and record also give image sizes with it. No file of the model imports `profile_files` or `photo_reader`.

```mermaid
classDiagram
direction LR

namespace syren.camera.profile.camera_profile {
  class CameraProfile {
    <<record>>
    +schema_url : str
    +maker : str
    +model : str
    +lenses : Mapping~LensName, Lens~
    +captures : Mapping~CaptureName, Capture~
    +default_capture : CaptureName
    +find_lens(name : LensName) Lens
    +find_capture(name : CaptureName) Capture
  }
  class ProfileSlug {
    <<str type>>
  }
  class CaptureName {
    <<str type>>
  }
}

namespace syren.camera.profile.capture {
  class Capture {
    <<union>>
    +kind : CaptureKind
    +lenses : Mapping~LensName, CaptureLens~
    +zoom : ZoomMap, optional
    +source : str
    +find_capture_lens(name : LensName) CaptureLens
  }
  class PhotoCapture {
    <<record>>
  }
  class VideoCapture {
    <<record>>
    +fps : float
    +stabilisation : bool
  }
  class CaptureKind {
    <<enumeration>>
    PHOTO
    VIDEO
  }
  class CaptureLens {
    <<record>>
    +output_px : PixelResolution
    +used_sensor_width_mm : float, optional
    +equivalent_focal_mm : float, optional
    +source : str, optional
  }
}

namespace syren.camera.profile.zoom {
  class ZoomMap {
    <<record>>
    +max_zoom : float
    +steps : tuple~ZoomStep~
    +find_step(zoom : float, lens : LensName, optional) ZoomStep
  }
  class ZoomStep {
    <<record>>
    +start_zoom : float
    +lens : LensName
    +used_sensor_width_mm : float, optional
    +output_px : PixelResolution, optional
    +source : str, optional
  }
  class ZoomOutOfRangeError {
    <<exception>>
    +zoom : float
    +start_zoom : float
    +max_zoom : float
  }
}

namespace syren.camera.profile.lens {
  class Lens {
    <<union>>
    +sensor_px : PixelResolution
    +sensor_width_mm : float, optional
    +source : str
  }
  class FixedLens {
    <<record>>
    +focal_length_mm : float
    +f_number : float
    +equivalent_focal_mm : float, optional
  }
  class ZoomLens {
    <<record>>
    +focal_range : tuple~FocalPoint~
    +find_f_number(focal_length_mm : float) float
  }
  class FocalPoint {
    <<record>>
    +focal_length_mm : float
    +f_number : float
  }
  class LensName {
    <<str type>>
  }
}

namespace syren.units {
  class PixelResolution {
    <<record>>
    +width_px : int
    +height_px : int
  }
}

CameraProfile *-- "1..*" Lens : lenses
CameraProfile *-- "1..*" Capture : captures
FixedLens --|> Lens
ZoomLens --|> Lens
ZoomLens *-- "2..*" FocalPoint : focal_range
PhotoCapture --|> Capture
VideoCapture --|> Capture
Capture --> CaptureKind : kind
Capture *-- "1..*" CaptureLens : lenses
Capture *-- "0..1" ZoomMap : zoom
ZoomMap *-- "1..*" ZoomStep : steps
ZoomMap ..> ZoomOutOfRangeError : throw

note for CameraProfile "R-PRF-01: default_capture names a capture.<br>R-PRF-02: every lens a capture or a zoom step<br>names is in lenses.<br>R-PRF-03: a lens missing from a capture means<br>the device cannot do it; find_capture_lens says so.<br>R-PRF-08: the part of the sensor a capture or a<br>zoom step uses is not wider than the lens's sensor,<br>with a margin of 1% because 35mm equivalents are rounded.<br>R-PRF-09: no zoom step names a ZoomLens, because<br>it zooms by focal length."
note for Lens "R-PRF-04: a FixedLens gives sensor_width_mm or<br>equivalent_focal_mm. A ZoomLens gives sensor_width_mm<br>and points that rise in focal length."
note for CaptureLens "R-PRF-07: gives at most one of<br>used_sensor_width_mm and equivalent_focal_mm.<br>Without either, the capture uses the whole sensor."
note for ZoomMap "R-PRF-05: steps rise by start_zoom, the first starts<br>at 1 or below, max_zoom is at least the last start.<br>find_step refuses a zoom outside first start to<br>max_zoom. With a lens it gives the highest step of<br>that lens at or below the zoom, and refuses a zoom<br>below where that lens starts."
note for Capture "R-PRF-10: every lens a zoom step names is<br>in the lenses of this capture."
note for ProfileSlug "R-PRF-06: follows the name rule of named files<br>(R-NF-01); it is the file name."
```

Sensor pixels and output pixels both use `PixelResolution`: width and height are named in the file, so their order is never a guess, and the name says a count of pixels, not their physical pitch. `CameraProfile`, `ZoomMap` and `ZoomLens` answer the questions the optics service asks, so that logic stays with the data it reads. R-PRF-02, R-PRF-08 and R-PRF-09 are checked by `CameraProfile`, the only model that sees both the lenses and the captures. R-PRF-10 is checked by `Capture`, because `ZoomMap` sees only its own steps.

## 2. Profile file format

In `camera/profile/camera_profile.py`, beside `CameraProfile`: turning text into a profile and back. Nothing here knows about folders.

```mermaid
classDiagram
direction LR

namespace syren.camera.profile.camera_profile {
  class ProfileJson {
    <<module functions>>
    +parse_profile_json(text : str) CameraProfile
    +format_profile_json(profile : CameraProfile) str
    +format_profile_schema() str
  }
  class CameraProfile {
    <<record>>
  }
}

namespace syren.named_files {
  class NamedFileFunctions {
    <<module functions>>
    +read_strict_json(text : str) object
  }
  class InvalidFileError {
    <<exception>>
    +problems : list~str~
    +path : Path, optional
  }
}

ProfileJson ..> NamedFileFunctions : use
ProfileJson ..> CameraProfile : create
ProfileJson ..> InvalidFileError : throw

note for ProfileJson "R-JSON-01: read_strict_json first, so a duplicate<br>key is a problem (R-NF-02).<br>R-JSON-02: every problem is reported at once,<br>each with its place, such as lenses.main.f_number.<br>Text that is not JSON gives its line and column."
```

## 3. Profile files

`camera/profile/profile_files.py`: one function that binds [named files](named-files.md) to profiles. It is one of the two files of the profile package that read files, and no file of the model imports it. Every storage rule (one name, built-in wins, `replace`, atomic writes) is in `NamedFiles`.

```mermaid
%%{init: {"htmlLabels": false}}%%
classDiagram
direction LR

namespace syren.camera.profile.profile_files {
  class ProfileFiles {
    <<module functions>>
    +BUILTIN_PROFILE_DIR : Path
    +PROFILE_KIND : str
    +open_profile_files(custom_dir : Path) NamedFiles~CameraProfile~
  }
}

namespace syren.named_files {
  class NamedFiles~T~ {
    +load(name : str) T
    +save(name : str, value : T, replace : bool) Path
    +delete(name : str) Path
    +list_entries() list~NamedFileEntry~
  }
}

namespace syren.camera.profile.camera_profile {
  class ProfileJson {
    <<module functions>>
    +parse_profile_json(text : str) CameraProfile
    +format_profile_json(profile : CameraProfile) str
  }
}

ProfileFiles ..> NamedFiles : create
ProfileFiles ..> ProfileJson : parse and write
```

`PROFILE_KIND` is `"camera profile"`, the word errors use. `open_profile_files` takes the custom folder as an argument, so the camera core never reads `config`. It is `camera_profiles/custom/`. The JSON Schema is one folder up, in `camera_profiles/`, because in the custom folder it would be listed as a broken profile. Both the profile operations and the camera operations (which load the profile a camera names) call it.

## 4. Photo reader

`camera/profile/photo_reader.py`: reading a photo and comparing it with a profile are two functions. It is the other file of the profile package that reads files, so only operations import it.

```mermaid
classDiagram
direction LR

namespace syren.camera.profile.photo_reader {
  class PhotoReader {
    <<module functions>>
    +read_photo(photo_path : Path) PhotoFacts
    +match_photo_lens(facts : PhotoFacts, profile : CameraProfile) LensMatch
  }
  class PhotoFacts {
    <<record>>
    +maker : str, optional
    +model : str, optional
    +focal_length_mm : float, optional
    +equivalent_focal_mm : float, optional
    +f_number : float, optional
    +output_px : PixelResolution
    +digital_zoom : float, optional
    +warnings : tuple~PhotoWarning~
  }
  class LensMatch {
    <<record>>
    +lens : LensName, optional
    +warnings : tuple~PhotoWarning~
  }
  class PhotoWarning {
    <<enumeration>>
    DIGITAL_ZOOM
    UNUSUAL_SHAPE
    NO_MATCHING_LENS
    EQUIVALENT_FOCAL_MISMATCH
  }
  class PhotoReadError {
    <<exception>>
    +photo_path : Path
    +reason : str
  }
}

namespace syren.camera.profile.camera_profile {
  class CameraProfile {
    <<record>>
  }
}

PhotoReader ..> PhotoFacts : create
PhotoReader ..> LensMatch : create
PhotoReader ..> CameraProfile : reads
PhotoReader ..> PhotoReadError : throw
PhotoFacts --> PhotoWarning : warnings
LensMatch --> PhotoWarning : warnings

note for PhotoReader "R-PHO-01: never writes anything.<br>R-PHO-02: read_photo warns on DIGITAL_ZOOM, with<br>the amount in digital_zoom, and on<br>UNUSUAL_SHAPE (not 4:3 or 3:2).<br>R-PHO-03: match_photo_lens warns when the focal<br>length matches a lens but the 35mm value does not."
```

`PhotoReadError` covers a file that is not an image or has no EXIF.

## 5. Operations and ways in

The ways in call only the operations. No core class reaches MCP or the CLI except the records they return.

```mermaid
%%{init: {"htmlLabels": false}}%%
classDiagram
direction LR

namespace syren._mcp.camera_profile_tools {
  class CameraProfileTools {
    <<MCP tools>>
    +list_profiles() list~ProfileSummary or BrokenEntry~
    +get_profile(slug : ProfileSlug) CameraProfile
    +save_profile(slug : ProfileSlug, profile : CameraProfile, replace : bool) Path
    +delete_profile(slug : ProfileSlug) Path
    +read_photo(photo_path : Path, slug : ProfileSlug, optional) PhotoReport
  }
}

namespace syren._cli.camera_profile_commands {
  class CameraProfileCommands {
    <<typer commands>>
    +list()
    +show(slug : ProfileSlug)
    +check(slug_or_path : str)
    +create(slug : ProfileSlug, from_slug : ProfileSlug, optional)
    +edit(slug : ProfileSlug)
    +delete(slug : ProfileSlug)
    +dir()
    +schema()
    +from_photo(photo_path : Path)
  }
}

namespace syren.operations.camera_profile_operations {
  class CameraProfileOperations {
    <<module functions>>
    +list_profiles(settings : Settings) list~ProfileSummary or BrokenEntry~
    +get_profile(settings : Settings, slug : ProfileSlug) CameraProfile
    +save_profile(settings : Settings, slug : ProfileSlug, profile : CameraProfile, replace : bool) Path
    +delete_profile(settings : Settings, slug : ProfileSlug) Path
    +read_photo(settings : Settings, photo_path : Path, slug : ProfileSlug, optional) PhotoReport
    +check_profile_file(path : Path) list~str~
    +find_custom_profile_dir(settings : Settings) Path
    +save_profile_schema(settings : Settings) Path
  }
  class ProfileSummary {
    <<record>>
    +slug : ProfileSlug
    +origin : FileOrigin
    +path : Path
    +maker : str
    +model : str
  }
  class PhotoReport {
    <<record>>
    +facts : PhotoFacts
    +lens_match : LensMatch, optional
  }
}

namespace syren.camera.profile {
  class ProfileFiles
  class PhotoReader
  class ProfileJson
}

CameraProfileTools ..> CameraProfileOperations : use
CameraProfileCommands ..> CameraProfileOperations : use
CameraProfileOperations ..> ProfileSummary : create
CameraProfileOperations ..> PhotoReport : create
CameraProfileOperations ..> ProfileFiles : use
CameraProfileOperations ..> PhotoReader : use
CameraProfileOperations ..> ProfileJson : use
```

The operations take `settings` as an argument and pass its custom folder to `open_profile_files`; none of them reads `config` itself. The MCP tools and commands get `settings` when they start, so it is not one of their arguments. These are the plain functions of 0102: a script calls `list_profiles(settings)` exactly as the MCP tool does. `list_profiles` turns each valid entry into a `ProfileSummary`, so a list does not carry whole profiles, and passes `BrokenEntry` through as it is.

| MCP tool | Does |
|---|---|
| `list_profiles` | Every profile, built-in and custom; broken files with each problem |
| `get_profile` | One whole profile |
| `save_profile` | Writes one whole profile as a custom file; an existing one only with `replace=true` |
| `delete_profile` | Deletes one custom profile; a built-in is refused |
| `read_photo` | EXIF facts and warnings from a photo; with `slug`, which lens of that profile it matches |

| CLI command | Does |
|---|---|
| `syren camera-profile list` | Same as the tool, as a table |
| `syren camera-profile show <slug>` | Prints the JSON |
| `syren camera-profile check <slug or path>` | Checks one profile or a file, prints each problem with its place; `list` already shows every broken file |
| `syren camera-profile create <slug> [--from <slug>]` | Opens a draft in the user's editor; saved only when valid |
| `syren camera-profile edit <slug>` | Same, starting from the current custom file |
| `syren camera-profile delete <slug>` | Deletes a custom file, after asking |
| `syren camera-profile dir` | Prints and opens the custom folder |
| `syren camera-profile schema` | Writes the JSON Schema, generated from `CameraProfile`, to `camera_profiles/` and prints its path |
| `syren camera-profile from-photo <photo>` | Prints `read_photo` |

| Error | MCP | CLI |
|---|---|---|
| `InvalidNameError` | tool error with the name rule | exit 1, same message |
| `NameNotFoundError` | tool error naming the slug and the known slugs | exit 1, same message |
| `InvalidFileError` | tool error with the path and every problem | exit 1, one line per problem |
| `BuiltinNameError` | tool error: built-in names are taken | exit 1, same message |
| `NameExistsError` | tool error naming the file; call again with `replace=true` once the user agrees | not raised: `edit` saves with `replace=True` after the user saw the draft |
| `PhotoReadError` | tool error with the path and the reason | exit 1, same message |

## 6. Behaviour

Loading, listing and saving are the sequences of [named files](named-files.md#behaviour), with `parse_profile_json` and `format_profile_json` as the kind's parse and write.

### Read a photo

```mermaid
sequenceDiagram
  participant Way as MCP or CLI
  participant Ops as camera_profile_operations
  participant Reader as photo_reader
  participant Files as NamedFiles of profiles
  Way->>Ops: read_photo(photo_path, slug)
  Ops->>Reader: read_photo(photo_path)
  Reader-->>Ops: PhotoFacts
  opt slug given
    Ops->>Files: load(slug)
    Files-->>Ops: CameraProfile
    Ops->>Reader: match_photo_lens(facts, profile)
    Reader-->>Ops: LensMatch
  end
  Ops-->>Way: PhotoReport(facts, lens_match)
```
