# 0108. Dataset formats in place of layouts

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

A dataset layout (0046, 0057) sets the files and folders of a dataset, how its images are named and split, and what each file holds. The built-in ones are named after the conventions they follow, `yolo_detect` and `hf_flat`, which people call the YOLO format and the Hugging Face format. "Layout" says only where files go, which is a part of it. Schema was considered and rejected: a schema describes the shape data must have so it can be checked, not how files are named, split and filled, and JSON Schemas of profiles and tool arguments (0101) would give the word two meanings.

## Decision

A layout is called a **dataset format** everywhere: in code, files, folders, settings, tools, commands and documents. Because images have a format too (png, jpeg), the two are always written in full where both could be meant: `dataset_format` and `image_format`.

| Was | Becomes |
|---|---|
| `dataset_layouts/`, `builtin/dataset_layouts/` | `dataset_formats/`, `builtin/dataset_formats/` |
| settings `layout`, `layout_script` | `dataset_format`, `dataset_format_script` |
| tools `list_layouts`, `save_layout`, `preview_layout` | `list_dataset_formats`, `save_dataset_format`, `preview_dataset_format` |
| `syren dataset layouts`, the planned `syren dataset-layout` (0098) | `syren dataset-format` |
| public `default_layout` (0082) | `default_dataset_format` |
| `format` of a render | `image_format` |

Each name in the code is chosen by the rule of explicit names, so a module such as `layout_writer.py` gets a name for what it does with a format, and not only the word swapped. Nothing reads the old names.

## Consequences

The word matches what users ask for. Existing folders and settings of users are not read under the old names, so they are renamed by hand.
