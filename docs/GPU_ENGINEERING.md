# GPU engineering

## Editable shaders without sacrificing the last good frame

The application compiles Metal Shading Language asynchronously. Compilation
requests carry generation and source-revision information; eligibility is
checked before activation at a draw boundary. Compiler errors, stale results,
and invalidated candidates must not replace the active last-good pipeline.

```mermaid
stateDiagram-v2
    [*] --> Active: Last-good pipeline
    Active --> Compiling: Edit and compile
    Compiling --> Candidate: Compilation succeeds
    Compiling --> Active: Error or invalidation
    Candidate --> Active: Current at draw boundary
    Candidate --> Active: Stale candidate rejected
```

## Resource lifetime

A GPU command buffer may still reference resources after the CPU schedules a
new frame. The renderer retains the pipeline and referenced scene, filament,
and bloom resources through command-buffer completion. Target replacements
therefore do not imply that earlier GPU work has finished.

Focused lifecycle tests exercise candidate rejection, frame-boundary
activation, and submitted-resource retention. Those tests are evidence for
the exercised paths, not a proof of every device, workload, or future change.

## Volumetric exploration

An offscreen experiment sampled a CPU-generated graph density texture and
attenuated filaments through one volume. A texture cache was tested for
replacement and GPU-completion lifetime. This path is **experimental**:
it is not a live general-purpose volume binding, does not correctly compose
arbitrary scene volumes and opaque objects, and does not provide complete
localized volumetric illumination.

Recorded profiling showed a meaningful cost difference between sample counts,
but measurements were tied to a particular test build and workload. They are
not a current interactive frame-rate benchmark.

## Open engineering questions

- Efficient invalidation and scheduling for graph-generated volumes.
- General depth-aware scene compositing and matter illumination.
- Repeated performance measurements across representative devices.
- Runtime stress tests for rapid edits and in-flight resizing.
