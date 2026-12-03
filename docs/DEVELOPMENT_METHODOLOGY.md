# Development methodology

## Human-led, AI-assisted engineering

The owner supplies creative direction, boundaries, and final approval. An AI
assistant supports research, implementation, controlled experimentation, and
analysis within that scope. Its output is reviewed against actual source,
tests, and native observations; neither generated code nor a polished image
is accepted as proof by itself.

```mermaid
flowchart LR
    A["Human creative intent"] --> B["Bounded hypothesis"]
    B --> C["Implementation / experiment"]
    C --> D["Tests + native observation"]
    D --> E{"Evidence review"}
    E -->|Revise| B
    E -->|Candidate| F["Human decision"]
```

## Reducing engineering friction

Creative iteration refines appearance, motion, and composition. Engineering
iteration addresses missing integration, mathematical defects, rendering
limitations, or unreliable workflows. Both are necessary; the objective is
to make the underlying tools dependable enough that artistic decisions are
not repeatedly interrupted by avoidable technical failures.

Controlled comparisons isolate individual layers and parameter changes.
Rejected candidates and limitations remain useful evidence. Where practical,
successful techniques are developed as reusable capabilities rather than
embedded in one effect.

## Review and provenance

- Distinguish an observed result from a proposed capability.
- Record environment, inputs, source identity, and test scope.
- Preserve the last-good result and protect owner-authored work.
- Treat offscreen experiments and live application behavior separately.
- Require human approval for public material and artistic baselines.

AI assistance does not replace security review, licensing review, independent
validation, or human responsibility for engineering decisions.
