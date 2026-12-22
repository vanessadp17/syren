# Design: named files

Foundation, level 0 (0100): `syren/named_files.py`. It stores things that live as one JSON file per name, in a built-in folder that ships with syren and a custom folder of the user's. Camera profiles use it now, and dataset formats will use it when that service is designed. Decisions: [0106](../../adr/0106-one-name-per-profile.md), [0114](../../adr/0114-whole-profiles-and-a-photo-reader.md).

It is built in two layers:
- **Functions** do one step each: check a name, find the files, read strict JSON, replace a file atomically.
- **`NamedFiles[T]`** is a thin class that runs those steps in the usual order for one kind of thing.

`check_folder_name` is the check of project and dataset names that is `check_name` in `projects.py` today. It is here because projects and datasets both need it and may not import each other (0100). Its rule stays as it is: those names are folders, so capitals and single spaces are allowed, unlike in R-NF-01.

The class takes no options for one kind. A kind whose rules differ (for example, a dataset format that cannot be deleted while a dataset uses it) checks its rule in its own operations before calling `save` or `delete`. A kind that does not fit at all calls the functions directly.

Conventions are the same as in [camera-profiles.md](camera-profiles.md).

## Classes

```mermaid
classDiagram
direction LR

namespace syren.named_files {
  class NamedFiles~T~ {
    +builtin_dir : Path
    +custom_dir : Path
    +kind : str
    -parse : Callable~str, T~
    -write : Callable~T, str~
    +list_entries() list~NamedFileEntry~
    +load(name : str) T
    +save(name : str, value : T, replace : bool) Path
    +delete(name : str) Path
    -find_location(name : str) NamedFileLocation
  }
  class NamedFileFunctions {
    <<module functions>>
    +check_name(name : str) None
    +check_folder_name(kind : str, name : str) None
    +find_named_files(builtin_dir : Path, custom_dir : Path) list~NamedFileLocation~
    +read_strict_json(text : str) object
    +replace_file_atomically(path : Path, text : str) None
  }
  class NamedFileLocation {
    <<record>>
    +name : str
    +origin : FileOrigin
    +path : Path
    +taken_by_builtin : bool
  }
  class NamedFileEntry {
    <<union>>
    +name : str
    +origin : FileOrigin
    +path : Path
  }
  class ValidEntry~T~ {
    <<record>>
    +value : T
  }
  class BrokenEntry {
    <<record>>
    +problems : tuple~str~
  }
  class FileOrigin {
    <<enumeration>>
    BUILTIN
    CUSTOM
  }
  class NamedFileError {
    <<exception>>
  }
  class InvalidNameError {
    <<exception>>
    +kind : str
    +name : str
  }
  class NameNotFoundError {
    <<exception>>
    +kind : str
    +name : str
    +known_names : list~str~
  }
  class BuiltinNameError {
    <<exception>>
    +kind : str
    +name : str
  }
  class NameExistsError {
    <<exception>>
    +kind : str
    +name : str
    +path : Path
  }
  class InvalidFileError {
    <<exception>>
    +problems : list~str~
    +path : Path, optional
  }
}

NamedFiles ..> NamedFileFunctions : use
NamedFiles ..> NamedFileEntry : create
NamedFileFunctions ..> NamedFileLocation : create
ValidEntry --|> NamedFileEntry
BrokenEntry --|> NamedFileEntry
NamedFileEntry --> FileOrigin : origin
NamedFileLocation --> FileOrigin : origin
InvalidNameError --|> NamedFileError
NameNotFoundError --|> NamedFileError
BuiltinNameError --|> NamedFileError
NameExistsError --|> NamedFileError
InvalidFileError --|> NamedFileError
NamedFiles ..> NameNotFoundError : throw
NamedFiles ..> BuiltinNameError : throw
NamedFiles ..> NameExistsError : throw
NamedFileFunctions ..> InvalidNameError : throw
NamedFileFunctions ..> InvalidFileError : throw

note for NamedFileFunctions "R-NF-01: a name is a lowercase letter, then up to<br>39 lowercase letters, digits or underscores; it is<br>the file name without .json.<br>R-NF-02: a key twice in one JSON object is a<br>problem: json.loads gets an object_pairs_hook,<br>since pydantic keeps the last of two keys.<br>R-NF-03: a write goes to a temporary file in the<br>same folder, which is then renamed over the old one."
note for NamedFiles "R-NF-04: a built-in file wins. A custom file with a<br>built-in name is never loaded, and list_entries<br>shows it as broken.<br>R-NF-05: save refuses a built-in name, and an existing<br>custom file unless replace is true.<br>R-NF-06: delete refuses a built-in.<br>R-NF-07: no options for one kind; per-kind rules<br>live in that kind's operations."
```

`parse` raises `InvalidFileError` with only its problems, since it sees text and not a file. `NamedFiles` raises it again with the path. Every other error carries `kind`, so a message reads "camera profile `pixel_9` not found" without an error class per kind.

## Behaviour

### Load

```mermaid
sequenceDiagram
  participant Caller
  participant Files as NamedFiles
  participant Functions as named_files functions
  participant Parse as parse (of the kind)
  Caller->>Files: load(name)
  Files->>Functions: check_name(name)
  Files->>Files: find_location(name)
  alt built-in file with that name
    Note over Files: a custom file with the same name is never read
  else custom file with that name
    Note over Files: custom file
  else neither
    Files-->>Caller: NameNotFoundError(kind, name, known_names)
  end
  Files->>Parse: parse(text)
  alt duplicate keys or a broken rule
    Parse-->>Files: InvalidFileError(problems)
    Files-->>Caller: InvalidFileError(problems, path)
  else valid
    Parse-->>Files: value
    Files-->>Caller: value
  end
```

### List

```mermaid
sequenceDiagram
  participant Caller
  participant Files as NamedFiles
  participant Functions as named_files functions
  participant Parse as parse (of the kind)
  Caller->>Files: list_entries()
  Files->>Functions: find_named_files(builtin_dir, custom_dir)
  Functions-->>Files: locations
  loop every location
    alt taken_by_builtin
      Files->>Files: BrokenEntry(problems = [name taken by a built-in])
    else
      Files->>Parse: parse(text)
      alt valid
        Files->>Files: ValidEntry(value)
      else InvalidFileError
        Files->>Files: BrokenEntry(problems)
      end
    end
  end
  Files-->>Caller: entries, sorted by name
```

### Save

```mermaid
sequenceDiagram
  participant Caller
  participant Files as NamedFiles
  participant Functions as named_files functions
  Caller->>Files: save(name, value, replace)
  Files->>Functions: check_name(name)
  alt built-in file with that name
    Files-->>Caller: BuiltinNameError(kind, name)
  else custom file with that name and not replace
    Files-->>Caller: NameExistsError(kind, name, path)
  end
  Files->>Files: write(value)
  Files->>Functions: replace_file_atomically(custom_dir / name.json, text)
  Files-->>Caller: path
```

`value` is already a checked `T`, so saving does not check its content again.
