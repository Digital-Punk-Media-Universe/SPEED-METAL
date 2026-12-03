# Computational mathematics

The project treats mathematical operations as reusable building blocks for
visual composition. The examples below explain concepts; they are not copied
implementation code or a claim that every operation is exposed to artists.

## Coordinate spaces and transforms

A point in a child entity's local space can be mapped to world space by
composing the transforms along its parent chain:

$$
\mathbf{p}_{world} = M_{parent}\,M_{local}\,\mathbf{p}_{local}.
$$

Correctly distinguishing positions, directions, and coordinate spaces matters
for camera framing, procedural geometry, and field sampling. Selected
scene-composition and transform behaviors have focused tests; the pending
world-space framing refinement has not yet been claimed as live-app behavior.

## Fields and noise

A scalar field maps a position and time to a value:

$$
f : (\mathbf{p}, t) \mapsto \mathbb{R}.
$$

A vector field can describe a direction or influence at each sample point.
The Swift graph runtime includes typed scalar and vector field expressions,
explicit sampling contexts, and bounds on expression evaluation. Seeded noise
and domain warping provide spatial variation. A sampled force field alone is
not a physical fluid or particle solver.

## Procedural branches and energy

Seeded branching geometry builds connected segments with bounded generation
and capacity. Separating topology from energy response allows selected
electrical intensity mappings to affect emission without changing the branch
structure. Deterministic generation supports repeatable experiments; it does
not by itself produce spontaneous new strikes over time.

## Volume experiment

An isolated native Metal experiment used sampled graph-generated density and
depth-aware filament attenuation. The familiar transmittance model is:

$$
T(d) = \exp\left(-\int_0^d \sigma(s)\,ds\right).
$$

Here, extinction $\sigma$ controls how much light survives a path through a
medium. The experiment is not a general volumetric lighting solution or
complete scene compositing system. See [GPU engineering](GPU_ENGINEERING.md).

## Evidence boundary

Recorded tests cover selected geometry, typed fields, invalid inputs, and
graph-to-scene composition. CPU calculations should not be described as GPU
graph execution, nor should a mathematical test alone be treated as evidence
of a finished artistic effect.
