# SPEED METAL

### A native computational graphics workstation in development

**Swift + Metal | Procedural geometry | Typed computation | Evidence-led engineering**

SPEED METAL explores how an artist and an engineering agent can shape complex
visual phenomena through reusable computation rather than a collection of
one-off effects. Its current creative benchmark is an electrical energy orb:
a way to test spatial math, procedural structures, material appearance, and
native GPU rendering together.

> **Portfolio showcase:** This repository describes selected engineering work.
> The application source and internal project materials are not included.
> The project is under active development, not a released production product.

---

## Engineering at a glance

| Area | Work demonstrated | Boundaries |
|:---|:---|:---|
| **Native rendering** | A MetalKit viewport renders procedural plasma, filaments, particles, atmosphere, and bloom. | The workstation interface uses WebKit alongside native macOS components; the viewport itself is Metal. |
| **GPU lifecycle** | Asynchronous MSL compilation, candidate eligibility checks, last-good pipeline retention, and command-buffer resource ownership. | Focused tests exist; some live interaction and resize stress scenarios remain unautomated. |
| **Computational graph** | Typed operations run on the Swift CPU; selected outputs can influence native rendering. | Not a general GPU graph executor or a complete visual graph-authoring system. |
| **Procedural systems** | Seeded branching geometry, spatial fields, noise, transforms, and energy-response experiments. | A fixed filament topology that pulses is not a spontaneously regenerating lightning strike. |
| **Validation** | Unit tests, native Metal pixel checks, resource-lifetime tests, and reproducible offscreen captures. | Evidence is scoped to its recorded build, machine, and test; it is not blanket production certification. |

## From computation to pixels

```mermaid
flowchart LR
    A["Artist / agent commands"] --> B["Scene and parameter state"]
    C["Typed graph<br/>Swift CPU evaluation"] --> D["Selected scene / render bindings"]
    B --> D
    D --> E["Native Metal renderer"]
    F["Editable MSL<br/>async compilation"] --> G["Eligible pipeline activation"]
    G --> E
    E --> H["MetalKit viewport"]
    E --> I["Native capture / tests"]
```

Graph bindings are deliberately narrow; the diagram does not imply that every
node executes on the GPU or is available through an interactive editor.

## Visual work

**Screenshots are awaiting owner and rights approval.** The visual direction
is a cinematic electrical orb with a luminous core, branching discharges, and
depth. Existing native captures include both live-viewport observations and
offscreen experiments; they must be labeled accurately when selected.

[Screenshot review checklist](screenshots/README.md)

## Explore the engineering

| | |
|:---|:---|
| [Architecture](docs/ARCHITECTURE.md) | State, graph execution, rendering, and boundaries |
| [Technology stack](docs/TECHNOLOGY_STACK.md) | Swift, macOS, Metal, MSL, and tooling |
| [Computational mathematics](docs/COMPUTATIONAL_MATHEMATICS.md) | Spatial fields, transforms, noise, and branching |
| [GPU engineering](docs/GPU_ENGINEERING.md) | Compilation, resource ownership, and experiments |
| [Testing and validation](docs/TESTING_AND_VALIDATION.md) | Recorded evidence and what it does not prove |
| [Development methodology](docs/DEVELOPMENT_METHODOLOGY.md) | Human direction and AI-assisted engineering |
| [Project status](docs/PROJECT_STATUS.md) | Implemented, validated, experimental, and planned |
| [Example proposals](examples/README.md) | Small independent examples for future review |

---

**Release note:** No application, executable examples, screenshots, or source
license are supplied here. Content and visual assets require owner review
before public release.
