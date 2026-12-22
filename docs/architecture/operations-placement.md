# Where operations live: four ways compared

Operations are what a caller can do, such as creating a camera or rendering into a dataset (0102). This compares four places for them, with a package diagram of each and a test of each.

**Decided: A**, a package of its own. The recommendation below also names D as the later face of `syren.client`; since then the client only fetches frames (0102), so D is no longer planned. The decision is in ADR 0100 and [overview.md](overview.md).

## The four ways

### A. A package of their own

```mermaid
flowchart TB
    subgraph ways["ways in"]
        mcp["mcp/tools/camera.py<br/>mcp/tools/render.py"]
        cli["cli/camera_profile.py"]
    end
    subgraph operations["operations"]
        op_camera["camera_operations.py"]
        op_render["render_operations.py"]
        op_profiles["profile_operations.py"]
    end
    subgraph core["core"]
        camera["camera"]
        render["render"]
        dataset["dataset"]
        record["record"]
        scene["scene"]
    end
    engine["engine"]

    mcp --> op_camera & op_render
    cli --> op_profiles
    op_camera --> camera & engine
    op_render --> camera & render & dataset & engine
    op_profiles --> camera
    render --> record
    dataset --> record
    record --> camera & scene
```

### B. Inside each concept

```mermaid
flowchart TB
    subgraph ways["ways in"]
        mcp["mcp/tools/camera.py<br/>mcp/tools/render.py"]
        cli["cli/camera_profile.py"]
    end
    subgraph camera["camera"]
        camera_core["models, maths"]
        camera_ops["operations.py"]
    end
    subgraph render["render"]
        render_core["settings, record builder"]
        render_ops["operations.py"]
    end
    dataset["dataset"]
    record["record"]
    engine["engine"]

    mcp --> camera_ops & render_ops
    cli --> camera_ops
    camera_ops --> camera_core & engine
    render_ops --> render_core & camera_core & dataset & engine
    render_core --> record
    dataset --> record
    record --> camera_core

    linkStyle 4,6,7,8 stroke:#c0392b
```

The red arrows break a rule of the core: the camera package imports the engine, and the render package imports camera, dataset and the engine.

### C. Vertical slices

```mermaid
flowchart TB
    server["mcp/server.py"]
    subgraph camera["camera"]
        camera_tools["mcp_tools.py"]
        camera_commands["commands.py"]
        camera_ops["operations.py"]
        camera_core["models, maths"]
    end
    subgraph render["render"]
        render_tools["mcp_tools.py"]
        render_ops["operations.py"]
        render_core["settings, record builder"]
    end
    dataset["dataset"]
    engine["engine"]
    libraries["MCP library, Typer"]

    server --> camera_tools & render_tools
    camera_tools --> camera_ops
    camera_commands --> camera_ops
    camera_ops --> camera_core & engine
    render_tools --> render_ops
    render_ops --> render_core & camera_core & dataset & engine
    camera_tools & camera_commands & render_tools --> libraries
```

Each concept holds everything about itself, from its models up to its MCP tools and commands.

### D. A facade on top of A

```mermaid
flowchart TB
    subgraph ways["ways in"]
        facade["client: Syren(engine)<br/>.cameras .render .profiles"]
        mcp["mcp/tools"]
        cli["cli"]
    end
    subgraph operations["operations"]
        op_camera["camera_operations.py"]
        op_render["render_operations.py"]
        op_profiles["profile_operations.py"]
    end
    core["core"]

    facade --> op_camera & op_render & op_profiles
    mcp --> op_camera & op_render
    cli --> op_profiles
    operations --> core
```

A facade is a way to present the operations to programs, such as `syren.cameras.create(...)`. It is not a place for them, so it needs A or B beneath it.

## The test

For each way a skeleton was built: empty modules that import only what each one needs for the same three jobs (create a camera, render into a dataset, save a profile). The import check planned in 0100 then read every file with `ast`. The skeletons were throwaway and are not in the repository.

| Measured | A | B | C | D |
|---|---|---|---|---|
| Imports that go up a level | 0 | 0 | 3, when checked by package | 0 |
| Core packages that import each other against the arrows | 0 | 2: render to camera, render to dataset | 2, the same | 0 |
| Packages that span more than one level | 0 | camera, render | camera, render | 0 |
| Core packages that import the engine | 0 | camera, render | camera, render | 0 |
| Core packages that cannot be imported without MCP or Typer | 0 | 0 | camera, render | 0 |
| Folders that hold camera code | 4: camera, operations, mcp, cli | 3 | 1 | 4 |
| The import rule can be checked by package name alone | yes | no, by file name | no, by file name | yes |

## What the test shows

- **Rendering into a dataset needs camera, render, dataset and the engine at once.** In A it sits above all of them. In B and C it has to live in one of them, so the render package imports the dataset, which breaks 0110, and imports the engine, which breaks 0100.
- **B and C keep the core pure only by a naming convention.** The check has to know which file names are operations or tools. A file put in the wrong place, or named differently, passes unnoticed.
- **C keeps everything about cameras in one folder**, which is its real strength, but the camera package can no longer be loaded without MCP and Typer, so a program that only wants the maths pulls in a server library.
- **A spreads camera code over four folders**, but each folder answers one question: what a camera is (`camera`), what can be done with one (`operations`), how the AI asks for it (`mcp`), and how a person does (`cli`).
- **D changes nothing in the structure.** It is how `syren.client` could look later, on top of A.

## Recommendation

A now, and D later as the face of `syren.client`.
