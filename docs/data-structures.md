# Core data structures

This note explains the main objects that keep the simulation running.  It focuses on *intent*—what each structure is trying to protect—and the simple touch points between them.

## Relationship cheat sheet

```
World
  ├── owns → Nevo[]   (creatures)
  │      └── plugs into → Net    (brain that turns senses into thrust)
  ├── owns → Meal[]   (energy on the map)
  └── collaborates → Generation  (decides how the next population is born)
```

Every frame the **World** asks each **Nevo** to *sense → think → act*.  When a Nevo eats a **Meal**, the World replaces it later to keep resources stable.  When the population ages out, the World asks the **Generation** helper to spawn children using the fitness of the existing Nevos and their **Nets**.

## `World`
Defined in [`world/world.js`](../world/world.js).

- **Intent.** Be the only place that mutates shared state.  Nothing else should juggle the global arrays.
- **What it protects.**
  - `nevos` / `meals`: the canonical list of active entities.
  - `lattice`: the loose spatial grid that keeps nearby lookups cheap.
  - `history`: rolling stats that power the HUD graphs.
  - `timeouts`: reminders to respawn meals or trigger deferred effects.
- **How it collaborates.**
  - *Spawning.* Use helpers such as `spawnMeal` and `addNevo` so that all new objects immediately register with the lattice.
  - *Simulation loop.* `update()` orders the steps: clean timeouts → let Nevos sense neighbors → collect actions → apply world-side consequences (removals, respawns).
  - *Rendering.* `draw()` simply reads state; rendering code never mutates entities directly.

## `Nevo`
Defined in [`world/nevo.js`](../world/nevo.js).

- **Intent.** Encapsulate each creature so that experiments on behavior never leak into global state.
- **What it protects.**
  - `pos`, `rot`, `linVel`, `angVel`: the physical footprint inside the world grid.
  - `life`, `maxLife`, `eaten`: the creature’s health and score keeping.
  - `brains.main`: the `Net` instance that translates perception into actions.
  - `view`: cached sensory slices (`[-π, π)` buckets) so the brain can reuse context within a frame.
- **How it collaborates.**
  - *Sensing.* During `world.update()` the Nevo receives a callback that iterates lattice neighbors.  It converts those objects into numeric inputs and pushes them into `Net.set(...)`.
  - *Acting.* After `Net.tick()` finishes, the Nevo applies thrust/rotation, updates life, and asks the World to remove meals it consumed.
  - *Lifecycle hooks.* The Nevo never mutates world arrays on its own; it requests removals via `world.remove` and deferred actions via `world.setTimeout`.

## `Meal`
Defined in [`world/meal.js`](../world/meal.js).

- **Intent.** Represent map resources without owning any control flow.
- **What it protects.** Spawn position, remaining `energy`, optional `poison`, and presentation details (`color`, `radius`) derived from age.
- **How it collaborates.** The World creates meals, registers them with the lattice, and later replaces them.  Meals themselves stay passive data holders.

## `Generation`
Defined in [`evolution/generation.js`](../evolution/generation.js).

- **Intent.** Provide a thin shell around the population so evolution logic stays out of the World.
- **What it protects.**
  - `population`: ordered list of Nevos from most to least fit.
  - Cached metrics (`best`, `average`) used for HUD overlays and reproduction decisions.
- **How it collaborates.**
  - The World hands it the current Nevos and pulls back a fresh array from `next()`.
  - Generation code clones top performers, mutates their brains, and asks parents to `reproduce()` until the population size is restored.

## `Net`
Defined in [`brain/brain.js`](../brain/brain.js).

- **Intent.** Be the adaptable “brain” shared by all Nevos.
- **What it protects.** Node definitions, connection weights, activation functions, and tuning parameters that describe the network.
- **How it collaborates.**
  - `set(id, value)`: Nevos prime each sensory input.
  - `tick()`: Runs the network topologically, collecting outputs for thrust/turning.
  - `clone()/mutate()`: Evolution code copies Nets when building children during `Generation.next()`.

## Supporting utilities

- [`utils/vec.js`](../utils/vec.js) keeps vector math consistent between Nevos and meals.
- [`utils/seq.js`](../utils/seq.js) and [`utils/distr.js`](../utils/distr.js) buffer data for HUD graphs without leaking mutable state elsewhere.
- [`utils/perlin.js`](../utils/perlin.js) offers deterministic noise for both world generation and creature mutation.

Together these structures form a loop: the World orchestrates, Nevos sense and act through Nets, meals top up energy, and the Generation helper reshapes the population between epochs.  Because each piece protects its own state and speaks to neighbors through narrow methods, contributors can adjust behavior without touching unrelated modules.
