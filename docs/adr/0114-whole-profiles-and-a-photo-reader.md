# 0114. Whole profiles and a photo reader

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Profiles are changed through five tools: `profile_from_photo`, `save_profile` for a lens, `save_mode` for a mode, `copy_profile`, and `list_profiles` to read. Each tool that writes a part keeps the rest of the file with rules of its own, such as keeping a `zoom_from` unless another is given, or changing only the zoom when no values are given. Those rules are written beside the model of the file and can disagree with it. With lenses and captures (0104), parts would need more such rules.

## Decision

A profile is read and written whole, through operations (0102) that MCP, the commands and programs share:
- `list_profiles` lists every profile, built in and custom, with its maker and model, and lists a file that cannot be read with what is wrong in it.
- `get_profile` returns one whole profile.
- `save_profile` writes a whole profile under a name, checked by the same model that loads the file. A built-in name is refused (0106). An existing profile of the user's is replaced only when the call says `replace`, so a name chosen twice cannot silently throw away a profile tuned by hand.
- `delete_profile` removes one of the user's profiles. A built-in one is refused.

To change one value, a caller reads the profile, changes it and saves it with `replace`. To copy one, it reads it and saves it under another name. Nothing is merged, so there are no rules about what a save keeps.

Reading a photo writes nothing. `read_photo` returns what the EXIF of a jpeg says: the values of a lens, the pixels of the photo for its capture, the amount of digital zoom, and warnings, such as digital zoom, a shape that is not 4:3 or 3:2, or a focal length that matches a saved lens while its 35mm equivalent does not (0091). The caller puts the values where they belong and saves the profile.

`profile_from_photo`, `save_mode` and `copy_profile` are removed.

## Consequences

The file, its model and the tools cannot disagree, because there is one way to write a profile. A change to one value sends the whole profile, a few kilobytes. Comparing a photo with a saved lens is a warning to read and not a rule that decides what is saved.
