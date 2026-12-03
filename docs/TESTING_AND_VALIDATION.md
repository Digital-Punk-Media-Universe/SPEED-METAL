# Testing and validation

Evidence is meaningful only with its scope. The following examples come from
recorded development results; the private implementation and evidence
artifacts are not distributed in this showcase.

| Recorded evidence | Result and scope | Does not establish |
|:---|:---|:---|
| Typed fields and graph-to-scene work, SM.M1.015 | Release suite recorded **123 tests, 0 failures, 4 optional capture skips**. A 128 x 128 native Metal test observed changed pixel-buffer bytes after a field binding. | GPU graph execution or manual workstation acceptance. |
| Native capture reproducibility | Two same-request, 128 x 128 offscreen Metal captures on an Apple M2 Max produced identical recorded PNG hashes. | Cross-device bit identity or live UI observation. |
| GPU lifecycle | Focused tests exercised stale/invalidated pipeline rejection and resource retention through command-buffer completion. | Exhaustive live rapid-edit or resize stress coverage. |
| Graph-density experiment | A focused selection recorded **59 tests, 0 failures, 4 expected capture skips**, including native pixel and texture-lifetime checks. | A production-ready live volumetric workflow. |
| Corona comparison | Twelve configured offscreen native captures and layer isolation identified prominent rigid spokes in one fixture's corona layer. | Continuous motion, spontaneous topology regeneration, or artistic approval. |

These are historical results, not tests run by this showcase repository.
Different changes or environments require their own validation.

## Validation strategy

1. Test mathematical contracts, finite inputs, boundaries, and failure paths.
2. Verify graph-to-scene data separately from its visual outcome.
3. Use native GPU readback or a live drawable capture when making native
   rendering claims; identify which path produced the image.
4. Preserve request parameters, revision or source identity, dimensions,
   device, and hashes alongside a capture.
5. Compare controlled candidates and include negative controls where useful.
6. Report skipped tests, unmeasured workloads, and unresolved limitations.

The visual appearance of an image is evidence of that particular capture, not
proof that an agent observed it, that it matches a reference, or that the
effect is ready for production.
