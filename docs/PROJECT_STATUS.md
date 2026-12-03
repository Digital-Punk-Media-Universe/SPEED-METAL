# Project status

This is a point-in-time engineering showcase, not a release announcement.
Categories describe different dimensions: implemented functionality may
still need broader validation, integration, or artistic approval.

| Area | Status | Qualification |
|:---|:---|:---|
| Native Metal viewport and editable MSL | **Implemented; previously validated in selected scenarios** | Compilation, diagnostics, and native output have focused evidence; this is not a complete release certification. |
| Pipeline and GPU resource lifecycle | **Implemented; focused tests recorded** | Live rapid-edit and resize stress testing remain incomplete. |
| Typed graph operations | **Implemented on Swift CPU** | Selected outputs reach rendering; no general GPU graph executor or complete node-authoring workflow is claimed. |
| Procedural filaments and particles | **Implemented with selected native visual evidence** | Existing filament geometry can remain fixed while brightness changes. |
| Graph-density volume and depth attenuation | **Experimental, offscreen** | Not a general live artist-facing volume system. |
| Aura and corona variations | **Creative experiments** | Captures are comparative candidates, not an accepted visual baseline. |
| Spontaneous lightning regeneration and whole-orb rotation | **Future objectives** | Not established by fixed-topology pulsing or still-image comparisons. |
| Public source examples and visual assets | **Awaiting approval** | No proprietary implementation, screenshots, or runnable examples are included here. |

## Evidence and review

See [testing and validation](TESTING_AND_VALIDATION.md) for historical test
scope and [GPU engineering](GPU_ENGINEERING.md) for the volume limitations.
The original implementation contains additional work in progress, so a
historical result should not be presented as a guarantee for all current
uncommitted changes.
