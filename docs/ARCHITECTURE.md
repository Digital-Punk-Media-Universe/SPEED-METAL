# Architecture

SPEED METAL separates editable scene state, computational evaluation, and
native rendering. This is a description of selected implemented paths, not a
claim that every planned product capability is complete.

```mermaid
flowchart TB
    subgraph Interaction["Workstation"]
        UI["macOS shell + WebKit interface"]
        Agent["Local agent command interface"]
    end
    subgraph Domain["Domain"]
        Commands["Scene / graph commands"]
        Scene["Scene, parameters, camera"]
        Graph["Typed graph executor<br/>Swift CPU"]
        Binding["Selected graph-to-scene<br/>and filament bindings"]
    end
    subgraph Render["Native Metal"]
        Frame["Render frame and GPU buffers"]
        Compiler["Async MSL compiler"]
        Pipeline["Eligible last-good pipeline"]
        View["MetalKit viewport + bloom"]
    end
    UI --> Commands
    Agent --> Commands
    Commands --> Scene
    Commands --> Graph
    Graph --> Binding
    Scene --> Binding
    Binding --> Frame
    Compiler --> Pipeline
    Frame --> View
    Pipeline --> View
```

## Boundaries that matter

- **Interaction is not rendering.** The interface combines a WebKit
  workstation with native macOS integration; the displayed GPU viewport is
  an `MTKView`, not a browser or WebGL rendering substitute.
- **Commands protect domain state.** Scene and graph changes are routed through
  domain operations. The local agent interface exposes a bounded command set
  with revision checks rather than arbitrary renderer access.
- **Graph evaluation is CPU-based.** Typed values and fields are evaluated in
  Swift. Selected scalar and filament bindings feed native rendering; this
  does not imply arbitrary nodes are GPU-executed or interactively composable.
- **GPU activation is conditional.** A compiler result must remain current
  before a candidate becomes active. Failed or stale results do not replace
  the last-good pipeline.

## A representative render path

Scene entities and applicable graph outputs are converted into render items
and filament segments. The renderer encodes the native scene and bloom passes,
then presents the MetalKit drawable. A native capture can record the viewport;
separate offscreen tests exercise native Metal without claiming to observe
the live application.

## Deliberate limitations

Graph-density textures have an offscreen experimental path, not a completed
artist-facing volumetric workflow. General scene-volume compositing and
localized filament-to-matter illumination remain open. The workstation's
timeline and several other panels include prototype-only functionality.
